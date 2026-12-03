---
tier: tale
title:
  Serialize stitch rebases with SDD integration and reattach clean detached sidecars
goal:
  A stitch commit/push can never race a bead-sync or SDD integration rebase in the same
  checkout, and machine-managed recovery reattaches a clean, contained detached HEAD
  instead of refusing, so no unpublished sidecar commits are stranded.
size: medium
decisions:
  republish_stranded:
    ask:
      Also republish the four stranded bob-cli plan commits from the rescue quarantine?
    default: true
    why: They are small approved frontmatter edits, and upstream is wrong without them
    answer: true
  lock_scope:
    ask: Which checkouts should stitch commit/push lock with the SDD store write lock?
    choices:
      all_repos:
        Every git checkout; in-repo bead stores are covered for one cheap flock per
        commit
      sdd_only:
        Only detected SDD stores; needs a detection helper and leaves in-repo stores
        exposed
    default: all_repos
    why:
      Any repo the bead-sync worker rebases has this race, and an uncontended flock is
      cheap
    answer: all_repos
proposed_by: bbugyi200.athena.1jp
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-03 18:19:09
status: wip
---

# Serialize Stitch Rebases With SDD Integration and Reattach Clean Detached Sidecars

## Problem

The axe error digest reported one `sdd-sidecar/workspace_sdd_clone_recovery` failure:

```
SDD repository …/bob-cli_10/sase/repos/plans is not safe to write: detached HEAD. …
machine-managed recovery failed: automatic recovery refuses a detached HEAD
```

The investigation reconstructed the incident (2026-12-03, bob-cli workspace 10, plans
sidecar) from `~/.sase/logs/tui_git_ops.jsonl`, the bead-sync log under
`~/.sase/bead_push_logs/`, and the quarantined clone at
`~/.sase/rescue/202612/20261203T215627Z-ws10-plans-1519e74d/quarantined-clone`:

1. At 16:52–16:53 the `bob-cli-tv.land` host flow made three SDD commits to
   `202612/gap_note_follow_finish.md`. Each commit spawned a managed bead-sync worker
   (`src/sase/bead/_sync_worker_run.py`).
2. At 16:53:05 a `sase stitch create` commit
   (`8c7940ff docs(plans): mark gap_notes_follow_their_stretch done`,
   `SASE_TYPE=stitch`) landed in the same clone. Its push was rejected because upstream
   had moved. Then `push_current_branch_with_rebase_retry` →
   `_rebase_onto_origin_default` (`src/sase/vcs_provider/plugins/_git_commit_sync.py`)
   ran `git rebase --autostash origin/main` **without the SDD store write lock**. The
   quarantined clone's reflog tip is `rebase (start): checkout origin/main`.
3. At the same moment the bead-sync worker, holding the store write lock, ran
   `git rebase @{upstream}` (`src/sase/sdd/_repository_integration_transaction.py`). It
   hit the stitch rebase's `index.lock` and failed with `could not detach HEAD`. Git's
   sequencer then calls `sequencer_remove_state`, which deletes `.git/rebase-merge/`,
   the directory the other rebase was also using. The stitch rebase lost its
   `head-name`, so it finished with HEAD **detached at origin/main** and no rebase
   markers. `refs/heads/main` was left at the four unpublished commits.
4. The `git_lock_retry` retry of the worker's rebase then failed with
   `HEAD does not point to a branch`. Machine-managed clone recovery refused the
   detached HEAD (the digest error). At 16:56 the next workspace claim quarantined the
   "damaged" clone and re-cloned it.

The race was reproduced locally with git 2.47.3. Two concurrent `git rebase @{upstream}`
runs in one clone left HEAD detached at upstream with no markers in 13 of 60 trials,
sometimes with the same `could not detach HEAD` error.

**Impact.** Four plan commits (`7baa8b16`, `b60a5a74`, `22279216`, `8c7940ff`) were
never published. Upstream `bobs-org/bob-cli--plans` still shows `status: wip` for both
`202612/gap_notes_follow_their_stretch.md` and `202612/gap_note_follow_finish.md`. The
commits survive only in the quarantine.

**Root cause.** The stitch commit/push path is a non-cooperating writer. It mutates
HEAD, the index, and `.git/rebase-*` state without the cooperative SDD store write lock
(`store_git_write_lock`, `src/sase/sdd/_git_contention.py`) that every SDD integration,
recovery, and bead-sync writer uses. Git rebase is not safe against a concurrent rebase
in the same repository.

**Secondary gap.** Machine-managed recovery refuses every detached HEAD, even a clean
one whose commit is already contained in the branch or its upstream. Reattaching that
HEAD loses nothing. Recovery would then have rebased and kept the four commits instead
of stranding them.

## Governing decisions

- `decisions:host-owned-completion`: stitch commits in sidecars are host-owned finalizer
  work, so the host-side commit path must cooperate with the host's own SDD writers.
  Agents are not the fix point.
- `decisions:rust-core-required`: not triggered. SDD repository integration, recovery,
  the store write lock, and the git VCS plugin are all pure Python in this repo today,
  and no `sase_core_rs` binding covers them. The change stays in Python.
- `decisions:check-full-is-explicit`: verify with `just check` (through
  `sase tool run`), not `just check-full`.

## Part 1: Stitch commit/push takes the SDD store write lock (root-cause fix)

Files: `src/sase/vcs_provider/plugins/_git_commit_sync.py` and
`src/sase/vcs_provider/plugins/_git_commit_dispatch.py`, plus any helper module they
need.

1. Add one small helper, for example `_store_write_lock_for(cwd, op)`, that returns a
   context manager:
   - When `store_write_lock_is_held(repo_root)` is already true in this context, it
     yields `True` without re-acquiring. `store_git_write_lock` raises
     `_StoreWriteLockUsageError` on re-entry, and a caller that already holds the lock
     must keep working.
   - Otherwise it enters
     `store_git_write_lock(repo_root, op=op, mutates_worktree=True)`.
   - > [!decision] lock_scope = all_repos Apply it to every git checkout the plugin
     > commits in.
   - > [!decision] lock_scope = sdd_only Apply it only when the checkout is an SDD
     > store. Detect that with an existing SDD/bead resolution helper (look in
     > `src/sase/sdd/_store_resolution.py` and
     > `sase.bead.conflict_resolver_paths.resolve_beads_dir`); do not invent a new
     > marker. Otherwise use a no-op context.
2. Hold that lock around every **local** git mutation that can race with a bead-sync or
   SDD integration rebase:
   - In `vcs_create_commit` (and `vcs_create_pull_request` if it commits in place):
     staging (`_stage_*`), `git commit`, and `_amend_bead_changes`. Without the lock, a
     stitch commit can land on a HEAD that a concurrent worker rebase has temporarily
     detached.
   - In `push_current_branch_with_rebase_retry`: each `_rebase_onto_origin_default`
     call, including `_continue_rebase_resolving_semantic_conflicts`
     (`rebase --continue`), the autostash, and any abort or conflict-stash step that
     touches `.git/rebase-*`.
3. Do **not** hold the lock across network `git fetch` / `git push`, or across long
   rebase-gate check work (`run_pending_rebase_gate`, `complete_rebase_gate_check`), if
   those run checks rather than git mutations. Read those functions to decide. Fetch
   stays outside the lock, as in `integrate_sdd_repository_transaction`. Release and
   re-acquire per retry attempt rather than holding across the push.
4. When the lock cannot be acquired (yields `False` after the 180s worktree-mutation
   timeout), treat it as a failure. Do not proceed unlocked:
   - Before commit: return
     `(False, "<repo> store write lock is busy; retry after the active writer finishes")`.
   - Before a rebase retry: return the same failure through the existing unpushed-commit
     path (`record_unpushed_commit_marker` / `_format_unpushed_commit_failure`). The
     commit then stays local and visible, as with any other push failure.
5. Use distinct `op` names, for example `vcs.commit.create` and
   `vcs.commit.push_rebase`. The store-lock wait telemetry and the fail-open warning
   then name the caller.
6. Check for a self-deadlock. The SDD commit path and the stitch path must not hold this
   lock while synchronously waiting on a bead-sync worker, which takes the same lock.
   Background worker spawns are fine. If any such wait exists, release the lock before
   it.

## Part 2: Machine-managed recovery reattaches a clean, contained detached HEAD

Files: `src/sase/sdd/_repository_recovery.py`,
`src/sase/sdd/_repository_recovery_git.py`, and
`src/sase/sdd/_repository_transaction.py` (`integrate_machine_managed_sdd_repository`).

1. In `recover_machine_managed_sdd_repository`, under the existing store write lock and
   **before** `_managed_recovery_branch(starting)`, add a reattach step for a detached
   checkout. All of the following must hold:
   - `starting.valid_worktree`, no `operation_markers`, `unmerged_error is None`, no
     `unmerged_paths`, and an empty `status_porcelain` (clean index and worktree).
   - `starting.branch is None` (detached).
   - There is exactly one candidate branch: `expected_branch` when given. Otherwise it
     is the only local branch under `refs/heads/` with a configured upstream
     (`branch.<b>.remote` and `branch.<b>.merge`). If there are zero or several
     candidates, refuse.
   - The detached HEAD commit is already contained:
     `git merge-base --is-ancestor HEAD <branch>` or
     `git merge-base --is-ancestor HEAD <branch>@{upstream}` succeeds. A HEAD holding
     commits that no branch or upstream contains keeps today's refusal message.
2. Reattach with `git switch <branch>` (or `git checkout <branch>`), using the existing
   runner and `op=f"{op_prefix}.recovery.reattach"`. Then re-inspect and verify:
   attached to `<branch>`, clean, and HEAD equal to the branch tip. On any failure,
   return the existing `managed_recovery_failure(...)` shape with a precise detail. Fail
   closed and do not continue to reset.
3. After a successful reattach, do **not** fall through to the destructive
   snapshot-and-reset recovery. Return an outcome that makes
   `integrate_machine_managed_sdd_repository` run the ordinary
   `integrate_sdd_repository` once more. That rebases the branch's unpublished commits
   onto upstream with semantic repair and keeps them. Only if that second integration
   fails does the existing recovery ladder apply, unchanged.
   - Use a distinct status (for example `SddIntegrationStatus.REATTACHED`, counted as
     succeeded once re-integration succeeds) or an equivalent explicit flag. Then
     `pull_sdd_clone` (`src/sase/sdd/_store_integration.py`) logs
     `Reattached detached HEAD of workspace SDD clone %s to %s` at warning level and
     clears the failed-integration marker. A reattach is not reported as an axe error.
   - Audit every `match` and `in {...}` over `SddIntegrationStatus`, including
     `_records_failed_integration_cooldown`, `succeeded`, recovery signatures, and
     bead-sync status logging, so the new value is handled deliberately.
4. Leave `managed_recovery_branch`'s refusal text for the still-unsafe detached cases
   unchanged. Operators and digests rely on it.

## Part 3: Republish the stranded bob-cli plan commits (operational)

> [!decision] republish_stranded Do this step.
>
> 1. Open the bob-cli plans repository with your `/sase_repo` skill. It is a sidecar of
>    another SASE project (`bobs-org/bob-cli`); open it the way the skill directs for
>    another project's repo, and work only in the printed path.
> 2. Fetch the stranded branch from the quarantine without modifying the quarantine:
>    `git fetch ~/.sase/rescue/202612/20261203T215627Z-ws10-plans-1519e74d/quarantined-clone main:refs/sase/rescued/ws10-plans-20261203`.
> 3. Confirm that `git log --oneline e785ac41..refs/sase/rescued/ws10-plans-20261203`
>    lists exactly `7baa8b16`, `b60a5a74`, `22279216`, and `8c7940ff`. Confirm that
>    their combined diff touches only `202612/gap_note_follow_finish.md` and
>    `202612/gap_notes_follow_their_stretch.md`.
> 4. Cherry-pick those four commits in order onto the current `origin/main` (keep their
>    messages and trailers) and push. If any cherry-pick conflicts, stop, abort, delete
>    the temporary ref, and report the conflict. Do not resolve it by hand.
> 5. Verify that both files read `status: done` on `origin/main`, then delete
>    `refs/sase/rescued/ws10-plans-20261203`. Leave the quarantine directory in place.

> [!decision] republish_stranded = no Skip this part, and say in the final response that
> the commits remain only in the quarantine.

## Tests

Add focused tests. Use real temporary git repos for the git-behavior cases, following
the fixtures in `tests/sdd_store/test_repository_recovery_snapshots.py` and
`tests/sdd_store/test_repository_transaction_failures.py`.

- Part 1, next to `tests/test_rebase_gate_publication.py` or in a new
  `tests/vcs_provider/` test module:
  - The `git rebase` in `_rebase_onto_origin_default` and the `git commit` in
    `vcs_create_commit` run while `store_write_lock_is_held(repo)` is true. Assert from
    inside a fake or recording runner.
  - `git fetch` / `git push` run while the lock is **not** held.
  - When the lock cannot be acquired (inject a lock factory or a zero timeout while a
    separate process holds the flock), no rebase runs, the result is a failure, and the
    commit stays local with the unpushed marker.
  - When the caller already holds the store lock, commit/push still works and does not
    raise `_StoreWriteLockUsageError`.
- Part 2, in a new module such as
  `tests/sdd_store/test_repository_recovery_reattach.py`:
  - **Incident shape:** upstream advanced; local `main` has unpublished commits; HEAD is
    detached at the upstream tip; the tree is clean with no markers. Machine-managed
    integration reattaches `main`, rebases the local commits onto upstream, succeeds,
    creates no recovery ref, and does not reset. The local commits are still on `main`.
  - Detached HEAD holding a commit that no branch or upstream contains: still
    `UNRECOVERABLE` with `automatic recovery refuses a detached HEAD`.
  - Detached with tracked changes: refuses.
  - Two local branches with upstreams and no `expected_branch`: refuses.
  - `expected_branch` given but HEAD not contained in it or its upstream: refuses.
- Do not add a timing-based concurrency test that races two real rebases. It would be
  flaky. The lock-held assertions cover the invariant.

## Docs

`docs/reference/vcs/providers.md` and `docs/reference/agents/workspaces.md` may describe
the stitch push-with-rebase retry or sidecar clone recovery. If either describes
behavior this plan changes, update it. Read the `docs_writing` reference memory first.

## Verification

- Run the new and touched test modules, then `just check` through `sase tool run` per
  the `lint_and_test` reference memory.
- Read the `lint_and_test` and `symvision` reference memories before finishing. A new
  status enum value and new helpers must not trip unused-symbol or private-misuse lint.
