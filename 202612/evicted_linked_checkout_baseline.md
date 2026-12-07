---
tier: tale
title: Stop Evicted Linked Checkouts From Failing The Commit Finalizer
goal:
  A linked or external clone that launch preparation evicts from sase/repos no longer
  appears in the run-start baseline. It never yields a zero-path repository obligation
  or a remote_baseline_missing commit failure. Real managed checkouts whose origin
  cannot be restored still fail closed.
size: small
proposed_by: bbugyi200.athena.1l0
proposed_with: claude/opus
create_time: 2026-12-07 07:41:08
status: wip
---

# Stop Evicted Linked Checkouts From Failing The Commit Finalizer

## Problem

Since the `sase-1wq.4` remote-baseline fail-closed change, which landed on 2026-12-06,
two agents have failed in commit finalization even though they never touched the repo
named in the error:

- `1ky` (bob-cli) failed with
  `remote baseline missing for managed checkout <ws>/sase/repos/linked/bob-plugins`.
- `1ks` (tailnet) failed with the same error for `<ws>/sase/repos/linked/chezmoi`.

The failure happens in four steps:

1. **The bootstrap baseline records a leftover clone.** The run-start baseline capture
   in `src/sase/axe/run_agent_runner_bootstrap.py` (`_capture_commit_finalizer_baseline`
   → `capture_dirty_baseline`) runs **before** workspace preparation. Its
   `_baseline_workspace_repo_checkouts`
   (`src/sase/llm_provider/commit_finalizer_state/_baseline_repos.py`) walks
   `<ws>/sase/repos`. It records a linked clone left behind by an earlier run in the
   same numbered workspace as a `kind: "external"`, `scope: "run_start"` record
   (`name: "linked/bob-plugins"`, with that old clone's head).
2. **Launch prep evicts the clone, but the baseline keeps it.**
   `prepare_launch_workspace_repos` (`src/sase/axe/runner_workspace_protection.py`)
   calls `clear_workspace_repos`. That moves the whole `sase/repos` tree to trash, after
   verified nested preservation. Linked repos with `auto_clone: false` are not
   re-cloned. After that, `launch_agent_run` calls
   `bind_run_start_baseline_to_workspace`. For a fresh run whose main record already
   matches, it returns early (`if main_matches and not inherited: return` in
   `src/sase/llm_provider/commit_finalizer_baseline.py`). The stale record for a
   checkout that no longer exists therefore survives.
3. **Finalization invents a zero-path obligation.** `_in_scope_repo_paths`
   (`src/sase/llm_provider/commit_finalizer_remote_baseline.py`) returns every
   main/sibling/linked/external baseline path without checking that it exists.
   `_identity_from_linked_repo_environment` matches the planned linked `workspace_dir`
   from `SASE_LINKED_REPOS_JSON`, so the vanished path counts as "managed". There is no
   worktree, so origin restore fails and the path is reported as missing.
   `_declaration_context.py` then injects a `DirtyRepo(changed_files=())`. The agent
   gets a `sibling:bob-plugins` repository obligation with `paths: []` and trigger
   `dirty_repository`.
4. **The agent can't satisfy the obligation, and the gate fails anyway.**
   - Deferral needs nonblank paths drawn from the obligation's paths, which is an empty
     list (`declaration_manifest_commit.py`). So the agent is forced to declare
     `commit`.
   - `raise_if_remote_baseline_missing` (`src/sase/finalizers/commit_validation.py`)
     then fails the commit instance. It runs before decisions are read, so it would have
     failed no matter what the agent declared.
   - Failed-close recovery then errors as well, because `git rev-parse` cannot run in
     the missing directory.

There is a second hazard from the same stale record:
`capture_opened_repo_dirty_baseline` treats any existing record at the same path as
already captured. If the agent later runs `sase repo open bob-plugins`, the fresh clone
is never recorded as an `opened_repo` baseline. The leftover clone's stale `head` stands
in for it.

## Governing Decisions

- `decisions:host-owned-completion`: host finalizers verify postconditions independently
  and refusal normally fails the run.
  - This fix keeps fail-closed behavior for real managed checkouts whose origin can't be
    restored. The existing test
    `test_unrestorable_opened_linked_clone_cannot_be_clean_not_triggered` must keep
    passing unchanged.
  - It stops the host from inventing an obligation for a checkout that SASE's own launch
    prep deleted. Nothing in that case can be committed or pushed.
- `decisions:rust-core-required`: no Rust change is needed. The run-start baseline, the
  in-scope path resolution, and the remote-baseline gate are host-side Python finalizer
  state. The only `sase.core` calls on this path are context validation and wire types,
  and their shapes stay the same.

## Changes

### 1. Root cause: make the bound run-start baseline match the prepared workspace

In `src/sase/llm_provider/commit_finalizer_baseline.py`,
`_bind_run_start_baseline_to_workspace` runs after launch preparation, so it can see
what prep evicted.

- Add a small helper that drops baseline records under the project's `sase/repos` tree
  whose checkout no longer has a `.git` entry.
  - Use the existing `_path_is_inside` helper and the same `.git`-exists test that
    `_has_git_entry` uses in `_baseline_repos.py`.
  - Never drop the `main` record, or any record outside `<project>/sase/repos`. Launch
    prep only evicts that tree.
- Apply the helper in all three branches:
  - **Fresh, main matches** (today an early `return`): prune evicted records and rewrite
    the payload **only if** something was dropped. A baseline with nothing evicted must
    stay byte-identical, so `test_bind_is_noop_when_main_already_matches` keeps passing.
  - **Inherited, main matches:** prune before computing `known_paths`, so a checkout
    that prep re-materialized at the same path gets a fresh run-start record instead of
    the predecessor's stale one. Launch prep has already run verified nested
    preservation and rescue before eviction, so a record for a vanished checkout can
    never be satisfied by this run.
  - **Main does not match** (deferred or placeholder rebuild): also apply the helper to
    `kept_opened`.
- Keep the function best-effort (it must never raise). Update its docstring and the
  public `bind_run_start_baseline_to_workspace` docstring: fresh baselines are left
  unchanged _except_ that records for checkouts evicted by launch preparation are
  pruned.

### 2. Defense in depth: a missing checkout has no remote baseline to miss

In `src/sase/llm_provider/commit_finalizer_remote_baseline.py`:

- In `_in_scope_repo_paths`, skip baseline-record paths (not the project dir itself)
  that have no `.git` entry. Log the skipped path at debug level. This one filter covers
  both `restore_in_scope_managed_origins`, which feeds the zero-path injection in
  `src/sase/finalizers/_declaration_context.py`, and `raise_if_remote_baseline_missing`.
- In `ensure_managed_remote_baseline`, return `None` early when `repo_dir` has no `.git`
  entry. Add this to its docstring: with no checkout there are no unpushed commits a
  missing origin could hide. This keeps the direct callers (`commit_repair_conflict.py`,
  `workflows/commit/workflow_resume.py`) consistent.
- Do **not** weaken the existing-checkout path. A real checkout whose origin can't be
  restored must still raise `RemoteBaselineMissing` and still be injected as an
  obligation.

The dirty-state collectors already treat a missing directory as clean
(`git_changed_files` returns `[]`), so no other finalizer path needs to change.

## Tests

The existing test files are near the `toobig` line budget. Put new tests in a new
sibling module if adding them would push a file over the limit.

1. **Bind prune, fresh run.** In or next to
   `tests/llm_provider/_commit_finalizer_baseline_bind_tests.py`:
   - Create a workspace repo with a leftover git checkout at `sase/repos/linked/foo` and
     capture the baseline. It should contain an `external` / `linked/foo` record.
   - Evict the tree with the real
     `clear_workspace_repos(ws, 2, nested_already_preserved=True)`
     (`sase.linked_repos`), then call
     `bind_run_start_baseline_to_workspace(..., inherited=False)`.
   - Assert that the `linked/foo` record is gone and every other record is unchanged.
2. **Bind prune, inherited.** Same setup with `inherited=True`. Assert the vanished
   record is dropped and the surviving records follow the existing inherited semantics.
3. **1ky regression, finalizer level, without bind.** In or next to
   `tests/llm_provider/test_commit_finalizer_remote_baseline.py`:
   - Clean primary, artifacts with a persisted default plan.
   - A baseline record (`kind: "external"`, `scope: "run_start"`) pointing at
     `<primary>/sase/repos/linked/core`, which does not exist.
   - `SASE_LINKED_REPOS_JSON` naming that path with `kind: "linked"`,
     `workspace_num > 1`, and `auto_clone: false`. Do **not** call
     `record_opened_linked_repo`, which matches 1ky: the repo was never opened.

   Assert that `publish_final_context()` produces no repository obligation for that path
   and requires no submission, and that `raise_if_remote_baseline_missing` does not
   raise.

4. **`ensure_managed_remote_baseline` on a nonexistent path** returns `None`, even when
   linked-repo env metadata claims the path is managed.
5. The existing fail-closed tests in `test_commit_finalizer_remote_baseline.py` pass
   unchanged, especially
   `test_unrestorable_opened_linked_clone_cannot_be_clean_not_triggered`,
   `test_ensure_managed_remote_baseline_raises_when_unrestorable` and
   `test_raise_if_remote_baseline_missing_fails_commit_instance`.

## Verification

- Run `just check` (lint gates plus diff-scoped tests). Do not run `just check-full`.
- Before landing, run the focused suites directly and confirm they pass:
  `tests/llm_provider/test_commit_finalizer_remote_baseline.py`,
  `tests/llm_provider/test_commit_finalizer_baseline.py`, and
  `tests/test_linked_repo_workspaces.py`.

## Non-Goals

- Changing the deferral rules for zero-path obligations. After this fix, a zero-path
  obligation only appears for a real checkout whose origin can't be restored, and that
  case is meant to fail closed.
- Moving baseline capture after workspace preparation. The bind step already exists for
  post-prep rebinding, so this plan fixes the problem there.
- Recovering the failed runs. `1ky`'s held workspace is clean and its daily-note summary
  was already written, so dismissing it in the TUI releases the workspace.
