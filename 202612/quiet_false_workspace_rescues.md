---
tier: tale
title: Stop false workspace-rescue notifications from in-place workspace preparation
goal:
  A workspace-rescue notification and rescue entry from in-place workspace preparation
  exist only when preparation actually removed local-only commits from the checkout,
  while every path that can drop commits still makes a verified bundle first.
size: medium
proposed_by: bbugyi200.athena.1m5
proposed_with: claude/opus
create_time: 2026-12-12 09:24:40
status: wip
---

# Stop false workspace-rescue notifications

This plan covers the `^fix-recovered-notifications` task in `~/bob/sase.md`: "Fix
whatever issue or false positive is causing these frequent notifications!"

## Diagnosis

The notifications are false positives. Nothing was being lost.

Before an in-place checkout or reset, `preserve_local_commits()` in
`src/sase/workspace_provider/_rescue_git.py` bundles **every** local ref that is not on
a remote: all branches, all tags, `refs/sase/recovery/*`, and all stashes. It then sends
a `workspace-rescue` notification. An in-place checkout does not touch stashes, tags,
recovery refs, or other branches. They are still there the next time the same pooled
workspace is prepared, so the same refs are bundled and announced again, every time.

The regression arrived in two commits on 2026-12-06:

- `8c836e29fd` added required preservation to both in-place callers with
  `head_only=True`. That was quiet, but it missed a target branch that differs from
  HEAD.
- `db3fc674f9` fixed that gap by dropping `head_only=True` and preserving the full ref
  set. Its plan accepted this: "Preserving all local-only refs before these resets is
  acceptable if it avoids an incomplete target-specific policy."

Evidence from `~/.sase/rescue/202612` on athena:

| Measure                                                | Value            |
| ------------------------------------------------------ | ---------------- |
| Rescue entries per day before the change               | 1 to 11          |
| Rescue entries per day since 2026-12-07                | about 190 to 280 |
| Bundles from in-place preparation since 2026-12-07     | about 1,480      |
| Distinct payloads among them                           | 21               |
| Most repeats of one payload (one stash, `dev` slot 10) | 523              |
| Bundles holding a branch or detached HEAD              | 1                |
| Bundles whose commits actually left the checkout       | 0                |

The entry the task cites (`20261212T140321Z-ws10-checkout-2f539199`) is that one branch
case, and it is also a false positive. Slot 10 of the `home` project held four
unpublished commits on `master`. Preparation ran `git checkout master` while already on
`master` and then a no-op rebase. HEAD stayed at `9f8de952c5`, and the commits were
pushed 17 seconds later. So narrowing the ref set alone is not enough: the notification
must depend on whether commits really left.

The notification pane also shows "Could not read file." because `notify_rescue()`
attaches the rescue **directory** rather than a file.

## Design

Keep the safety contract from epic `sase-1wq`: no SASE path deletes or resets away
local-only commits without a durable copy. Change two things for in-place preparation.

1. **Protect only what an in-place checkout can move.** That is a detached HEAD, the
   currently checked-out branch, and the target branch being checked out or reset.
2. **Announce only a real loss.** Bundle first and stay silent. After the checkout
   finishes or fails, ask Git whether the protected commits are still reachable:
   `git rev-list -1 <protected shas> --not --all`.
   - Empty output: every commit is still held by a ref in the checkout. Delete the entry
     this call created and send nothing.
   - Any output: the commits left. Keep the entry and send the notification.
   - Probe failure: treat it as a loss. Keep the entry and notify.

This makes repeats impossible by construction. Commits that survive never leave an
entry, and commits that are dropped are no longer there to be rescued again. No payload
index or extra dedup key is needed.

Callers that delete or replace the whole checkout keep the complete ref set and the
immediate notification, because there everything really does go away. They are
`recreate_managed_workspace`, `_remove_corrupt_checkout`, the sidecar replacement in
`_linked_repo_workspaces.py`, and `_recreate_linked_repo_clone`.

This is local Git and filesystem execution around existing Python helpers, with no new
policy another frontend needs, so it stays in this repo under
`decisions:rust-core-required`. No feature flag is needed for this regression fix.

## Changes

### 1. Scoped, silent preservation

In `src/sase/workspace_provider/`:

- Replace the now-unused `head_only` option in `_rescue_git.py` with an in-place scope
  that takes the target branch name. Remove `head_only` everywhere; no caller or test
  passes it.
- In the in-place scope, `_inspect_required_preservation_set` selects
  `refs/heads/<current>` and `refs/heads/<target>` when they exist, plus a detached HEAD
  through the existing temporary ref. Keep full `refs/...` names so the manifest's
  `refs/*:refs/sase/rescued/<stamp>/*` restore command still works. Leave out stashes,
  tags, recovery refs, and other branches.
- Keep it fail-closed. Unreadable refs, an unreadable HEAD, and a failed or unverifiable
  bundle still raise before anything is moved. A target ref that does not exist yet is
  fine: there is nothing to overwrite.
- Let `_rescue_git_repo_body` skip its notification for this scope.
- Put the new pair of operations (preserve before the move, settle after it) in a new
  private module exported through `rescue.py`. `_rescue_git.py` is already 693 lines,
  near the 700-line `toobig` tier. The preserve step returns the record plus the
  protected SHAs, label, reason, and workspace dir that the settle step needs. The
  settle step does nothing when there was no record.

Settlement rules:

- It runs on success and on every raised failure, never raises, and never masks the
  original exception.
- It deletes only the rescue directory created by its own preserve call.
- Temporary `refs/sase/rescue-tmp/*` refs must already be gone when it runs, or they
  would make lost commits look reachable. `preserve_local_commits` already clears them
  in its `finally`; keep that order.

If the process is killed between the two steps, the entry stays in the store and its
path is in the run log, but no notification is sent. That is acceptable, because no
commit is lost.

### 2. Use it in both in-place callers

- `_lease_git.py::prepare_from_primary_remote`: compute `local_branch` before
  preserving, pass it as the target, and settle after `checkout --force -B`, including
  when that command fails. Keep mapping a preservation failure to
  `OperationalLeaseError("preparation", ...)`. Leave `_maybe_rescue_dirty_checkout`
  alone.
- `runner_workspace_prepare.py::_prepare_workspace_locked`: pass `expected_branch` as
  the target and settle after the whole checkout, sync, and verify section. Keep the
  `local-commit-preservation` step error and its `reclone_eligible` value. The self-heal
  rungs keep their own snapshots and rescues. A conflicting rebase pins a
  `refs/sase/recovery/` ref, so settlement correctly finds those commits reachable and
  does not add a second row for them.

A clean rebase that rewrites unpublished commits will still notify, because the original
commits did leave the branch. That is rare: it did not happen once in the 1,480 bundles.
Do not add patch-equivalence logic for it.

### 3. Attach a readable file

In `_rescue_store.py::notify_rescue`, attach `record.manifest_path` instead of
`record.rescue_dir`. The notification pane then previews the manifest with its restore
commands. The note text keeps naming the rescue directory. `report_sidecar_may_be_lost`
has no manifest, so leave it as is.

### 4. Docs

Read `docs_writing.md` with `/sase_memory_read` first, then update:

- `docs/reference/agents/workspaces.md`: the closing paragraph of the preparation
  section, which says required preservation checks all refs, tags, and stashes before
  any reset. Split it into the in-place rule (scoped, announced only when commits left)
  and the replacement rule (complete set, always announced).
- `docs/reference/automation/notification-types.md`: the `workspace-rescue` row.

## Tests

Use real Git repositories and the existing helpers in
`tests/_axe_runner_workspace_reclone_git_helpers.py` and
`tests/workspace_provider/test_origin_restore.py`. Write the first two before the fix
and confirm they fail on current code.

1. **Lease repeat.** A checkout with a published target branch plus an unpublished
   stash, tag, `refs/sase/recovery/*` ref, and side branch. Run
   `prepare_from_primary_remote` twice: no rescue entries, no notifications, and all
   four refs are unchanged.
2. **Launch repeat.** The same checkout through `prepare_workspace` with the real Git
   provider, twice, with and without `self_heal`: the same expectations.
3. **The cited case.** Unpublished commits on the target branch and a checkout that does
   not move it: HEAD is unchanged, no entry remains, and no notification is sent.
4. **Real loss, lease.** Unpublished commits on the branch that `-B` resets: exactly one
   entry and one notification, and the commit is recoverable from the bundle in a fresh
   clone. A second lease adds nothing.
5. **Real loss, launch.** A detached HEAD holding orphan commits is bundled, announced,
   and recoverable.
6. **Failure paths.** A checkout that drops commits and then fails still notifies and
   raises the original error. A checkout that fails without dropping anything leaves no
   entry. An injected settlement probe failure keeps the entry and notifies.
7. **Attachment.** The notification attaches the manifest file. Update the existing
   directory assertions in `test_rescue/test_bundles.py`,
   `test_rescue/test_notifications.py`, and
   `tests/test_bead/test_workspace_sidecar_eviction_plans.py`.

Existing recovery tests must keep passing with their meaning intact: the tag-only,
malformed-refs, detached-HEAD target-branch, injected probe and bundle failure, sidecar
replacement, and re-creation cases. The fixtures that stub
`sase.workspace_provider.rescue.preserve_local_commits` in
`tests/test_axe_runner_utils_workspace.py` and
`tests/workspace_provider/_workspace_lease_prepare_helpers.py` need to stub the new
entry point too.

## Verification

- Run the focused tests: `tests/workspace_provider/`,
  `tests/test_axe_runner_workspace_self_heal.py`,
  `tests/test_axe_runner_workspace_reclone.py`,
  `tests/test_axe_runner_utils_workspace.py`, and the sidecar eviction tests in
  `tests/test_bead/`.
- Prove it on real data. Copy one affected pooled checkout (for example slot 10 of the
  `dev` project) to a scratch directory, point `SASE_HOME` at another scratch directory,
  and run `prepare_from_primary_remote` on the copy twice. Expect zero rescue entries,
  where current code writes one per run. Never run it on the original checkout.
- Run `sase tool run check`, not `just check-full` (`decisions:check-full-is-explicit`).

## Rollout and leftovers

- The service host, TUI, and agents import the globally installed `sase`, so false
  notifications continue until Bryan updates it and the service restarts. The
  implementing agent must not reinstall it (`decisions:global-install-is-human-only`),
  and should say this in its final report.
- The current `workspace-rescue` inbox rows can simply be dismissed. Leave the redundant
  rescue entries alone: the store already deletes entries after 30 days. Do not
  bulk-delete them, since older entries may be real.
- Do not edit `~/bob/sase.md`. Bryan closes that task.

## Out of scope

- Reaping old stashes and recovery refs from pooled workspaces. They cause no noise once
  this lands.
- The rescue store always falling back to `~/.sase/rescue`, already tracked as
  `sase-1md`.
