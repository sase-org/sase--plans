---
tier: tale
title: Retire the copied path-containment helpers
goal:
  No module defines its own `is_relative_to`; callers use `Path.is_relative_to` or one
  resolving helper, and a lint gate keeps new copies out.
size: medium
decisions:
  followups:
    ask: Should the coder file task beads for the other duplicated helper families?
    choices:
      families: File the six beads in "Follow-up beads"
      families_and_clone_check:
        File those six plus one for a repo-wide structural-clone check
      none: File nothing; the research report stays the only record
    default: families
    why: You asked for other examples, and several of these copies have real bugs
    answer: families
  renamed_copies:
    ask: Should this also retire the copies that go by other names?
    choices:
      include: All 14 renamed copies go too, and the gate matches by shape
      exact_name_only:
        Only the 13 named `is_relative_to` (plus the test copy) go, and the gate matches
        by name
    default: include
    why: They are the same function, and a name-only gate invites more renamed copies
    answer: include
  disk_scan:
    ask: Should the disk-footprint scan switch to a prebuilt prefix test?
    choices:
      prefix: The stray scan gets faster and its helper is deleted
      keep:
        The `commonpath` helper stays under a new name, and the scan keeps hitting its
        5-second limit
    default: prefix
    why:
      A real home scan went from timing out at 5.0s to finishing in 0.8s with the same
      rows
    answer: prefix
  gate_memory_pointer:
    ask:
      Should the `lint_and_test` memory note also describe the new gate and path
      helpers?
    memory:
      - lint_and_test.md
    default: false
    answer: false
proposed_by: bbugyi200.athena.research.6p.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 18:11:05
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                  | Why                                                                                                            |
| ------------ | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/thirteen_is_relative_to_helpers/thirteen_is_relative_to_helpers__final.md | Verified the 13 copies, chose deletion over a shared library, and ranked the other duplicated helper families. |

<!-- sase:links:end -->

# Retire the copied path-containment helpers

## Context

Yes, sase has exactly 13 functions named `is_relative_to` or `_is_relative_to` under
`src/`. A 14th is in `tests/`, and 14 more copies go by other names. Ten of the 13
behave exactly like Python's own `Path.is_relative_to`, which 38 places in `src/`
already call directly. The other three differ: one uses `commonpath`, one resolves both
paths first, and one resolves only the root.

So this is a deletion, not a new library. A new package or a Rust port would add release
and pinning work around a one-line standard-library call, and
`decisions:rust-core-required` keeps host filesystem glue like this in Python. The only
new shared code is one small helper for callers that need symlinks resolved.

I checked the report's claims against the current code. They hold, except for these
points, where this plan follows the code:

- **The resolving helper must catch more than `OSError`.** On Python 3.12, our minimum
  version, `resolve()` raises `RuntimeError` on a symlink loop. A NUL byte raises
  `ValueError`, and an unknown `~user` raises `RuntimeError`, on every version.
- **The gate cannot reserve the renamed copies' names.** `_contains`, `_is_under`, and
  `_is_within` also name unrelated, legitimate helpers. The gate matches the function's
  shape instead.
- **The disk-scan prefix must be `os.path.join(root, "")`,** not `root + os.sep`, which
  breaks when the excluded root is `/`.
- **The gate must run on the project's Python and report files it cannot parse.** My
  trial skipped four files on an older Python, and one of them held a copy.
- **`_agent_commits.py` does not resolve paths.** The report lists its helper as a
  resolving copy, but it compares strings that may be `None`. It stays.

The report's open question about `macro_sources.py` is also settled. Its only caller
already resolves the source path, so resolving both sides changes nothing there.

## Step 1: Add the one shared helper

Add to `src/sase/core/paths.py`, next to `is_safe_path_component`:

```python
def is_under(path: Path, root: Path) -> bool:
    """Return whether *path* is *root* or below it, after resolving both.

    Follows symlinks. Use ``Path.is_relative_to`` when both paths are already
    normalized, or when checking many paths against one root (resolve the root
    once). An unresolvable path returns ``False``.
    """
    try:
        resolved_path = path.expanduser().resolve(strict=False)
        resolved_root = root.expanduser().resolve(strict=False)
    except (OSError, RuntimeError, ValueError):
        return False
    return resolved_path.is_relative_to(resolved_root)
```

Cover it in a new `tests/core/test_paths_containment.py`: the root itself, a missing
child, a sibling that shares a prefix (`/a/b` against `/a/bc`), a path reached through a
symlinked parent, a symlink that escapes the root, `..` segments, and each failure that
returns `False`.

## Step 2: Delete the plain copies

In each file below, delete the helper and call `path.is_relative_to(root)` where it was
used. Go site by site, not by search-and-replace: the sites marked **reversed** take
`(root, path)`, so a mechanical swap would invert the check.

**Named `is_relative_to` or `_is_relative_to`** (paths under `src/sase/` unless noted):

| File                                  | Notes                                                                                                                                 |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `bead/cli_work_from_plan_project.py`  | Both operands are already resolved, so the `_same_path(...) or` half of that condition goes too; `_same_path` keeps its other callers |
| `macro/_glossary_catalog_projects.py` |                                                                                                                                       |
| `macro/write_targets.py`              | Three call sites                                                                                                                      |
| `main/repo_handler_common.py`         | Used by `repo_handler_open.py`; also delete the import and `_is_relative_to` alias in `repo_handler.py`                               |
| `memory/_read_log_paths.py`           |                                                                                                                                       |
| `migration_kit/operations/util.py`    | Also remove it from `__all__`                                                                                                         |
| `plan_show/load.py`                   |                                                                                                                                       |
| `sdd/plan_archive.py`                 |                                                                                                                                       |
| `tool/observe.py`                     |                                                                                                                                       |
| `uv_tool/preflight.py`                | Keep its `_normalized_path` step, which deliberately avoids following symlinks                                                        |
| `tests/_test_selection_manifest.py`   |                                                                                                                                       |

**Plain copies under other names** (`renamed_copies`):

| File                                       | Helper             | Notes                                                                                            |
| ------------------------------------------ | ------------------ | ------------------------------------------------------------------------------------------------ |
| `core/artifact_capture_policy.py`          | `_is_within`       |                                                                                                  |
| `core/state_write_guard.py`                | `_is_at_or_below`  | Four uses; keep the cached `_raw_path_is_at_or_below` wrapper                                    |
| `doctor/_primary_sidecar_link_dirt.py`     | `_is_nested_under` | Keep the separate `clone == primary_root` check                                                  |
| `doctor/checks_config_artifact_refs.py`    | `_is_nested`       | Equal paths are already skipped just above                                                       |
| `memory/inventory_references.py`           | `_inside_root`     | **Reversed**                                                                                     |
| `workspace_provider/_ownership_types.py`   | `path_is_within`   | Seven uses in `_ownership_paths.py` and `_ownership_authorize.py`; also remove it from `__all__` |
| `workspace_provider/lookup.py`             | `_contains`        | **Reversed**, with string operands: `Path(target).is_relative_to(checkout)`                      |
| `agents_sync/prompt_archive/validation.py` | `_is_object_path`  | Keep the function, which names a real concept; its body becomes one `return`                     |
| `tests/pager/_rendered_link_tree.py`       | `_is_under`        | Keep resolving the root                                                                          |

No plugin repo imports any of these (checked in `sase-github`, `sase-telegram`,
`sase-research-artifacts`, and `sase-listen`).

Also drop the redundant equality half at the nine places that write
`x == y or x.is_relative_to(y)` or its negation, since `is_relative_to` already includes
equality: `agents/cli_prompts.py`, `agents_sync/_commit_publication_queue.py`,
`agents_sync/links.py`, `completion/install_targets.py`,
`core/artifact_file_reclaim.py`, `llm_provider/_codex_home.py`, `sdd/hosted_links.py`,
and the two `rescue_dir` checks in `workspace_provider/reset_replay.py`.

Leave the four checks that exclude the root on purpose: `_linked_repo_workspaces.py`,
`core/managed_tmp_roots.py`, `workspace_provider/_utils_checkout_clone.py`, and
`_validate_owned_paths` in `reset_replay.py`.

## Step 3: Move the resolving copies onto `is_under`

| File                                        | Helper                      | Notes                                                                                                                                                               |
| ------------------------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `doctor/checks_deep_macro_lsp.py`           | `_is_relative_to`           | Two call sites                                                                                                                                                      |
| `macro/macro_sources.py`                    | `_is_relative_to`           | Fix the test below                                                                                                                                                  |
| `agent/auto_restart/probe.py`               | `_is_under`                 | String operands; wrap in `Path`                                                                                                                                     |
| `axe/image_attachments.py`                  | `_is_relative_to_directory` |                                                                                                                                                                     |
| `monitor/start_lane.py`                     | `_path_contains`            | **Reversed**; keep `_same_path(...) or`, which still compares raw strings when resolving fails                                                                      |
| `sdd/_commit_store.py`                      | `_path_is_within`           | See the behavior change below                                                                                                                                       |
| `llm_provider/commit_finalizer_baseline.py` | `_path_is_inside`           | Keep it as a one-line wrapper, `return bool(child) and is_under(Path(child), Path(parent))`; without the guard, a blank path would resolve to the current directory |

The last five are renamed copies, so `renamed_copies` covers them as well.

**Test fix:** `test_home_markdown_definition_respects_chezmoi_setting` in
`tests/test_macro_sources.py` patches the private helper being deleted. Replace that
line with `monkeypatch.setenv("HOME", str(tmp_path / "home"))`, so the test runs the
real check. I tried this change together with the `macro_sources.py` one, and the file
passes.

**One behavior change:** `sdd/_commit_store.py` resolves the file but not the sidecar
root. If the root is reached through a symlink, its files are currently assigned to the
plans repo. With `is_under` they go to the repo that owns them. Add a test for it.

> [!decision] renamed_copies = exact_name_only Skip the second table in Step 2 and the
> last five rows here. `is_under` still serves the doctor and macro-sources callers. The
> gate in Step 5 keeps only its name rule.

## Step 4: Replace the disk-scan copy with a prefix test

`cargo_stray_rows` in `core/disk_footprint_inventory_strays.py` tests every visited
directory against every excluded root. Do **not** use `Path.is_relative_to` here: it
measured about 7 times slower than the current code, and no test would notice. Build the
lookup once, before the loop:

```python
excluded_paths = {os.fspath(normalize_path_no_follow(path)) for path in excludes}
# os.path.join(root, "") adds one trailing separator, and leaves "/" as "/".
excluded_prefixes = tuple(os.path.join(path, "") for path in excluded_paths)
```

Then skip a directory when its normalized string is in `excluded_paths` or starts with
`excluded_prefixes`. Add a short comment saying why this is not `Path.is_relative_to`.
Keep `normalize_path_no_follow`, so the scan still never follows symlinks.

Delete `is_relative_to` from `core/disk_footprint_utils.py` and its `__all__`. Also
delete the imports, the alias, and the patch-through assignments in
`core/disk_footprint.py`, `core/disk_footprint_inventory.py`, and the strays module. No
test patches them.

On a real home directory with 220 excluded roots, the current code ran out its 5-second
limit after 7,694 directories. The prefix version covered 10,187 in 0.8 seconds and
reported the same rows. Repeat that before-and-after timing with a size function that
returns 0, and report the numbers.

Add tests that an excluded root and its children are skipped, that a sibling sharing its
prefix is still reported, and that excluding `/` skips everything.

> [!decision] disk_scan = keep Change nothing in the scan. Rename the helper to
> `lexically_contains` so the gate passes, and keep its patch-through lines under the
> new name.

## Step 5: Add the lint gate

Add an executable `tools/check_shared_utilities`, modeled on
`tools/check_test_wait_helpers`. It scans `src/`, `tests/`, and the Python files in
`tools/`, including those without an extension, and reports:

- any function named `is_relative_to` or `_is_relative_to`; and
- any function whose whole body is the old idiom: a `try` that calls `.relative_to()`
  and discards the result, with handlers that only `return False`, followed by at most
  one `return`.

The error names the replacement: `Path.is_relative_to` for paths that are already
normalized, `sase.core.paths.is_under` when symlinks matter, and
`is_safe_path_component` for a single path component. An inline
`# sase-shared-utility: <reason>` on the `def` line allows an exception, and an empty
reason is itself an error. Keep the retired names in one small table, so later
consolidations can add theirs.

Only parse files whose text contains `relative_to`: that cut a trial run from 29 seconds
to about 2. Report a file that cannot be parsed as an error rather than skipping it. In
the trial, the two rules flagged 25 functions, all of which this plan removes or
rewrites.

Wire it in as `_lint-shared-utilities`, right after the test-waits stage in the `lint`,
`check`, and `check-full` recipes, and update the comment above `lint`. CI runs
`just lint`, so no workflow file changes. Extend `tests/test_justfile_lint_check.py` and
`tests/test_justfile_lint_lint.py` the way the test-waits stage does, and add
`tests/test_check_shared_utilities_tool.py` covering both rules, the pragma, functions
that only look similar, and a clean run on the real repo.

> [!decision] gate_memory_pointer Through `/sase_memory_write`, add one sentence to the
> "Gate-Specific Help" section of `sase/memory/lint_and_test.md` naming the gate,
> `Path.is_relative_to`, and `sase.core.paths.is_under`. The report suggested
> `gotchas.md` and advised waiting; that note is loaded on every turn, while this one is
> read only when needed.

## Follow-up beads

Under `followups`, file each row with `/sase_new_task`, which checks for duplicates
first. Every bead should cite the research report and add its retired names to the new
gate when it lands. The counts are the report's; I confirmed the named bugs except where
marked.

| Family                                                                  | Type      | Start with                                                                                                                                                                                                        |
| ----------------------------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Atomic file writes and directory fsync (41 writers, 18–19 fsync copies) | `bug`     | `sdd/_store_records.py` and `workflows/commit/checkpoint.py` use one fixed temp name, so two concurrent writers can collide; `finalizers/declaration_store.py` and `file_hooks/runner.py` use only the process ID |
| Process liveness and signaling (about 25–32 helpers)                    | `bug`     | `ace/hooks/processes.py:is_process_running` has no `pid <= 0` guard, so a corrupt PID of 0 always looks alive; `file_hooks/runner.py` treats a live process owned by another user as dead                         |
| JSON readers and value coercers (71 readers, about 300 coercers)        | `bug`     | `artifact_ref_wire.py:optional_int` turns `True` into 1; the report counts 27 like it. Merge by measured behavior, not by name                                                                                    |
| Path display, `same_path`, and normalizing (about 60 helpers)           | `bug`     | Both TUI tmux modals show `/home/bryan2/foo` as `~2/foo`                                                                                                                                                          |
| UTC timestamps, file hashing, and `run_git` wrappers                    | `feature` | Not rechecked: some parsers read times without a zone as UTC, against the `core/time.py` contract; 12 `run_git` copies have no timeout                                                                            |
| Identical small helpers, and duration/byte formatting                   | `feature` | The formatting half changes what users see, so it needs a house-style choice first                                                                                                                                |

Size each one `large`, so it gets its own plan. The structural-clone check, if chosen,
is a `feature` bead that should wait until this gate has run for a while.

## Out of scope

- **Inline checks.** About 40 places run the same `try` inside a larger function, and
  many raise or branch in the handler. They are not copied helpers, and rewriting them
  would touch dozens of files for little gain.
- **String-based lookalikes:** `_path_is_same_or_inside` in `_agent_commits.py`,
  `_is_under` in `main/init_memory/git_state.py`, and `_is_within` in
  `monitor/settlement_fresh_owner.py`. They compare strings under their own rules.
- **The blog note.** `ai_slop.md` stays as you wrote it. Once this lands, its `git grep`
  check will find nothing, so the post should use the past tense and pin commit
  `e563d84c4a`, where the count is 13.

## Verification

1. `git grep -nE 'def _?is_relative_to\(' -- src tests tools` prints nothing.
2. `tools/check_shared_utilities` exits 0. Temporarily adding a copy back makes it fail
   with the replacement named.
3. The focused tests pass for the helper, macro sources, commit store, workspace
   ownership and lookup, disk footprint, and the new tool.
4. `just fix`, then `sase tool run check`.
