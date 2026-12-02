---
tier: tale
title: Pin runner plugin discovery across sase dev update swaps
goal:
  A runner that outlives a sase dev update still resolves its VCS, workspace, and LLM
  plugins after its turn.
size: small
decisions:
  supervisor_snapshot:
    ask: Should monitor supervisors also snapshot `sase_vcs` plugins at boot?
    default: true
    why:
      Supervisors settle the same commit finalizers that failed here; one plugin group
      is cheap
    answer: true
proposed_by: bbugyi200.athena.1iu
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-02 03:41:21
status: wip
---

# Keep long-lived runners' plugin discovery stable across `sase dev update`

## Problem

On apollo, audit `~/.sase/file_hooks/audit/8207301232c6441f91cfe082.json` recorded a
`producer_error` from the `finalizer` file-hook producer:

```
VCSProviderNotFoundError: No VCS plugin found for 'bare_git'. Install the plugin package
that provides a 'bare_git' entry point in the 'sase_vcs' group.
```

Evidence gathered while investigating:

- The run was agent `bob-cli-sr.5.1.2` (project `bob-cli`, a GitHub repo), commit
  `cb610dd7`. Its runner process booted at 20:32 UTC. At boot it called
  `preload_post_gate_modules()` and resolved the VCS provider as GitHub.
- At 22:24:51 UTC a fresh `sase stitch create --resume` process created the commit. Its
  `commit`-producer audit (`9ce4a788…`) succeeded with `no_match`: 16 events, project
  resolved.
- At 22:27:02 UTC the runner called
  `finalizers/commit_validation.reconcile_commit_file_hooks` in-process. That runs
  `file_hooks/commit.dispatch_commit_file_hook_events`, then
  `vcs_provider.get_vcs_provider`, which failed.
- A `sase dev update` ran from 22:24:17 to 22:38:08 UTC (code-swap stamp generation 69).
  Its `uv tool install` rebuilt the uv-tool venv: the new `site-packages` was born at
  22:24:26. After that, `just rust-dev-install-uv-tool` rebuilt sase-core-rs for 13.5
  minutes.
- Inside the runner, `importlib.metadata.entry_points(group="sase_vcs")` found neither
  sase's own `bare_git` nor sase-github's `github`. Classification therefore fell back
  to the URL heuristic, which picked `bare_git` for a GitHub repo, and
  `_find_plugin_class("bare_git")` then found nothing. Fresh processes during the same
  window saw both entry points.
- This is 1 of 14,478 file-hook audits on apollo. No hook was skipped, because the
  commit producer had already settled `no_match`. The only harm was a false
  `❌ file-hook producer failed` notification. However, the VCS and LLM registries
  re-read entry-point metadata on every call. Every in-runner VCS or LLM lookup after a
  turn therefore depends on metadata that a mid-run swap can hide. That includes commit,
  push, PR, and notification work, not just this redundant reconciliation.

The exact stdlib sequence was not reproduced. `importlib.metadata` caches each
`sys.path` directory listing keyed by the directory's mtime. On coarse-timestamp kernels
(apollo runs Linux 6.8 on ext4), a listing taken in the middle of a change can stay
stale until `importlib.invalidate_caches()` runs. A local probe reproduced this in 9 of
200 iterations. The apollo timeline does not fully fit that mechanism alone, though, so
the fix must not depend on the mechanism.

## Approach

Snapshot the post-gate plugin groups when the runner boots, at the moment `source_skew`
already imports them. Route the three plugin registries through a discovery helper with
three steps:

1. Use live metadata while it still shows every plugin from the boot snapshot.
2. If boot plugins are missing, call `importlib.invalidate_caches()` and rescan once.
3. If plugins are still missing, fall back to the boot-time plugin objects.

The healthy path is unchanged. Processes with no snapshot, such as ordinary CLI calls,
keep today's behavior, apart from one extra rescan before reporting a by-name miss.

This matches the existing `source_skew` design: a runner that outlives a swap should
keep running the code it booted with. It should not mix post-swap plugin code into
modules cached from before the swap. This is Python plugin glue, not shared backend
logic, so it stays in this repo (see the Rust-core boundary note in core memory). Commit
finalization stays host-owned (`decisions:host-owned-completion`). This change only
keeps the host finalizer's VCS lookup working.

### 1. New helper: `src/sase/plugins/entry_point_snapshot.py`

- `SnapshotEntryPoint`: a frozen dataclass with `group`, `name`, `value`, `module`, and
  the loaded object. Its `load()` returns the cached object. It duck-types only the
  `EntryPoint` surface the registries use: `.name`, `.value`, `.module`, `.load()`.
- `record_entry_point_snapshot(group: str) -> int`: lists live entry points for `group`,
  then calls `ep.load()` on each one (best-effort; log failures at debug level and skip
  them). Stores the snapshot in a module-level dict in live order and returns the number
  loaded. Recording is first-wins per group: a later call never overwrites the boot-time
  view, the same rule `snapshot_source_revision` follows.
- `resilient_entry_points(group: str, *, expect: str | None = None) -> list[...]`:
  1. `live = list(importlib.metadata.entry_points(group=group))`.
  2. The view is healthy when every snapshot name appears in `live` (or no snapshot
     exists for the group), and `expect` is either `None` or present in `live`. If
     healthy, return `live`.
  3. Otherwise call `importlib.invalidate_caches()`, rescan, and return the rescan if it
     is healthy.
  4. If the rescan is still unhealthy and a snapshot exists, log a single WARNING per
     group per process. Name the missing entry points and say the process is using the
     plugins it booted with, probably because an install was swapped under a live
     process. Return the snapshot entries in boot order, followed by any live-only names
     (plugins installed later).
  5. With no snapshot, return the rescan. The caller then raises its normal error.
- A test-only reset hook. Follow existing repo conventions for that, and read the
  `symvision` reference memory if the linter flags it.

### 2. Record snapshots at boot (`src/sase/axe/source_skew.py`)

- In `_preload_entry_point_groups()`, replace the per-group `entry_points(...)` plus
  `_import_best_effort(entry_point.module)` loop with
  `record_entry_point_snapshot(group)` for each group in `_PRELOAD_ENTRY_POINT_GROUPS`
  (`sase_workspace`, `sase_vcs`, `sase_llm`). `ep.load()` imports a superset of what the
  module-only import did. Keep the returned `loaded` count meaningful, and keep the
  per-group exception isolation.
- `SASE_DISABLE_IMPORT_PRELOAD=1` must still skip everything, which also means no
  snapshot is recorded.
- Update the module docstring: preloading now also pins the plugin set.

> [!decision] supervisor_snapshot `preload_host_completion_modules()` also records the
> `sase_vcs` snapshot. Do this with a narrow parameter or a separate tuple on `_preload`
> rather than turning on `include_entry_point_groups`, which would also import the
> workspace and LLM groups. Update its docstring.

> [!decision] supervisor_snapshot = no Leave `preload_host_completion_modules()`
> unchanged.

### 3. Adopt the helper in the registries

- `src/sase/vcs_provider/_registry.py`: `_build_classification_pm` iterates
  `resilient_entry_points("sase_vcs")`. `_find_plugin_class(vcs_name)` uses
  `resilient_entry_points("sase_vcs", expect=vcs_name)`. Keep the
  `VCSProviderNotFoundError` message unchanged for real misses.
- `src/sase/llm_provider/_registry_plugins.py`: `build_llm_plugin_manager`,
  `_find_plugin_class` (with `expect=name`), and the `available` list in
  `create_provider`. Keep `pm.register(..., name=ep.name)`.
- `src/sase/workspace_provider/_registry.py::_get_manager`: swap the iteration only. The
  process-singleton caching stays as it is.
- Out of scope, so leave these `entry_points` callers alone: dispatch provider
  inventory, the pager history provider, instruction/tmux caches, doctor checks, plugin
  command discovery, and `instructions/facts.py`. None of them sits on the post-turn
  host-completion path that failed here.

### 4. Docs

In `docs/reference/integrations/plugins-update.md`, under "The code-swap lock" →
**Advisory readers**, add one or two sentences. They should say that a runner pins the
workspace, VCS, and LLM plugin set it booted with, so a swap that briefly hides plugin
metadata does not break its post-turn VCS or LLM lookups. When this happens the runner
logs a warning naming the missing plugins. Read the `docs_writing` reference memory
first.

## Tests

- New `tests/plugins/test_entry_point_snapshot.py` (create `tests/plugins/` with an
  `__init__.py` if the layout requires it; otherwise put the file next to other plugin
  tests). Monkeypatch `importlib.metadata.entry_points` and
  `importlib.invalidate_caches` with fakes:
  - Healthy: live has every snapshot name, so live objects come back and invalidate is
    not called.
  - Recovers: the first scan is missing names and the rescan is complete, so the rescan
    comes back and invalidate is called exactly once.
  - Degraded: both scans are missing names, so snapshot entries come back in boot order
    plus live-only extras, `load()` returns the boot object, and the warning is logged
    once across two calls.
  - No snapshot with `expect` missing: one invalidate and rescan, then the rescan comes
    back with no fallback.
  - Recording is first-wins and tolerates an `ep.load()` that raises.
- `tests/test_vcs_provider.py` regression: record a snapshot holding fake `bare_git` and
  `github` plugin classes, with `github` classifying any repo as `"github"`. Then make
  live `sase_vcs` discovery return `[]`. `get_vcs_provider` on a temp git repo with an
  origin must return a provider built from the snapshot `github` class instead of
  raising. Without a snapshot, the existing not-found behavior and message hold.
- `tests/axe/test_source_skew.py`: the post-gate preload records snapshots for all three
  groups; the kill switch records none. When `supervisor_snapshot` is on, the
  host-completion preload records `sase_vcs` only.
- Reset snapshot state between tests so module-level state does not leak.

## Verification

Read the `lint_and_test` reference memory and run what it prescribes, which is
`just check` through the SASE tool runner. Do not run `just check-full`
(`decisions:check-full-is-explicit`).

## Non-goals

- Do not make file-hook reconciliation skip work after the commit producer settles.
  Hooks may filter on `filters.producers: [finalizer]`, so the finalizer pass can
  legitimately match hooks that the commit pass did not.
- Do not make `sase dev update` block on live runners. Advisory readers are deliberately
  non-blocking.
- Do not change the producer-error notification text.
