---
tier: tale
title: Finish managed-workspace preservation and land sase-1wq
goal:
  Required backups cover every threatened commit, known managed linked clones fail
  closed without a remote baseline, and sase-1wq closes with verified evidence.
size: medium
proposed_by: bbugyi200.athena.sase-1wq.land
proposed_with: codex/gpt-6-astra
bead: sase-1wq
status: done
---

- **PARENT:**
  [202612/managed_workspace_origin_loss.md](https://github.com/sase-org/sase--plans/blob/main/202612/managed_workspace_origin_loss.md)
- **BEAD:**
  [sase-1wq](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wq/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1wq.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wq.land.md)
- **COMMITS:**
  - [db3fc67](https://github.com/sase-org/sase/commit/db3fc674f93fee3d139125ec43eb88ff70275059)
    — fix(workspaces): preserve history during managed repair

# Finish managed-workspace preservation and land sase-1wq

Complete the remaining safety gaps in epic `sase-1wq`, then finish its landing in this
same coding turn. This is bounded work for one agent; it does not need another epic or a
waiting land agent.

## Context and verified work

Read `sase bead read sase-1wq -r "Need the landing findings and closeout scope"` and
`sase artifact read plan:202612/managed_workspace_origin_loss.md "Need the approved epic contract"`.
The original plan's selected decision is `memory_init_in_agent = defer`: agent memory
initialization leaves project changes for the host finalizer. Keep that branch.

The landing audit reviewed every note on all four closed phases and their commits:

- `54b6b0b643` (`sase-1wq.2`): failed-slot exclusion and per-slot diagnostics.
- `8c836e29fd` (`sase-1wq.3`): required local-commit preservation before replacement and
  preparation.
- `916f8cd1a3` (`sase-1wq.1`): missing-origin restoration, pinned to the matching
  sase-core commit `0a0f93414f97c48ce9c7c59115b5eecb4dd92a5f`.
- `1b704fa41f` (`sase-1wq.4`): finalizer remote-baseline backstop, raw-tooling commit
  detection, provider-independent dirty scans, and agent memory-init deferral.

At audit time, HEAD and freshly fetched `origin/master` both pointed to `1b704fa41f`.
The non-epic commits since the first epic commit were `ff35c784ee`, `6f34cbc354`, and
`08c03e8d80`: blog publishing, documentation checks, and author metadata, with no
workspace/finalizer behavior requiring integration. Check again for newer changes before
closeout.

The existing targeted suite passed **159 tests** across origin restoration, allocation,
deferred claims, leases, recloning, finalizer baseline/raw commits, memory
initialization, and resume/conflict repair. Its coverage misses the cases below. The
phase-3 note describing the old reconciliation failure is historical; the combined
implementation now restores origin. Do not restore the obsolete failure behavior to
match that note.

Audited reproduction source: `file:explicit:faa57b2aa47b15390dc014a6` contains the
tag-only, detached-HEAD/target-branch, malformed-refs, and direct linked dirty
replacement cases. Read it with `sase artifact read` before reuse. Its assertions
describe the current broken behavior; convert them into recovery assertions in
regression tests. `file:explicit:420fcdba7996185fe33a2341` contains the actual
materialized linked clone missing-baseline case and the sidecar replacement that loses a
local commit. Both scripts use disposable local repositories; neither touches production
work.

Governing decisions:

- `decisions:rust-core-required`: retain the Rust origin decision and its binding. Reuse
  existing authoritative repository identity APIs. Git/filesystem execution can remain
  in Python; any new shared deterministic policy belongs in sase-core, with binding
  tests and the sase pin advanced if needed.
- `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`: finish through `/sase_final`; never
  hand-commit. Closeout does not depend on this turn's eventual commit SHA, push, or CI
  result.
- `decisions:check-full-is-explicit`: run `sase tool run check` (`just check`), not
  `just check-full`.

## 1. Make required preservation prove the complete threatened commit set

Fix `src/sase/workspace_provider/_rescue_git.py` and its preparation callers.

1. **Tag-only commits are omitted.** On a clone with a published main branch, make a
   local commit, tag it `only-copy`, and reset main to `origin/main`.
   `git rev-list --tags --not --remotes` contains the commit, but
   `preserve_local_commits(..., require_git_repo=True)` returns `None`. Its reuse of
   `_collect_work_refs` / `_anchors_need_bundle` inherits the older best-effort rescue
   policy that tags never initiate rescue. Required preservation before deleting a
   checkout must include local-only commits reachable from tags, branches, detached
   HEAD, recovery refs, and stashes. Keep the older best-effort rescue policy separate
   if its existing callers still need it; do not weaken their tests to change that
   policy incidentally.
2. **Read failures look like empty history.** Make a local commit, pack refs, then
   append `invalid packed refs line` to `.git/packed-refs`. The required helper returns
   `None`, because ref enumeration and related probes swallow Git errors. Distinguish a
   proven empty/unborn repository from unreadable refs or HEAD. Required inspection must
   raise on uncertainty so existing callers quarantine the complete checkout or refuse
   the destructive operation. Test real malformed refs and injected probe/bundle
   failures; no reset or deletion may occur without a verified recoverable copy.
3. **The reset target can differ from HEAD.** Commit local work on main, detach HEAD at
   `origin/main`, then call `_lease_git.prepare_from_primary_remote`. It runs
   `checkout --force -B main origin/main`, erasing main's local branch tip, while its
   `head_only=True` scan writes zero bundles. Preserve every ref the selected operation
   can overwrite, including the target branch. Audit the analogous `head_only=True` call
   in `axe/runner_workspace_prepare.py` and its provider checkout/healing paths.
   Preserving all local-only refs before these resets is acceptable if it avoids an
   incomplete target-specific policy.

Use real Git regression tests that recover each threatened commit by fetching the bundle
into a fresh clone. Checking that the original reflog still holds an object is
insufficient. Fully published healthy checkouts should create no preservation entry.

## 2. Cover replacement paths and retain worktree protection

In `src/sase/_linked_repo_workspaces.py`, `_materialize_remote_identified_sidecar` still
removes a clean checkout through `_remove_path` when its origin is missing or differs
from the expected URL. A clean worktree does not prove published history. The audit made
an unpushed commit, removed origin, and called this function with the correct expected
remote: the old commit was absent from the new clone and no preservation manifest
existed.

For a proven managed checkout whose only problem is missing origin, use its
authoritative expected remote to restore it without discarding HEAD. For a genuine
remote replacement, preserve local commits before removal and quarantine/refuse on
preservation failure. Audit the other reachable reclone/removal callers for the same
omission, using existing nested-preservation guards rather than inventing a second
storage system. Add real Git coverage for missing origin and a changed expected remote,
with an unpushed commit in each.

Also repair the protection regression in
`axe/run_agent_runner_setup_linked_repos.py::_recreate_linked_repo_clone`: `8c836e29fd`
replaced `rescue_git_repo(include_worktree=True)` with a commit-only helper. A direct
call on a dirty clone now sends it to the deletion destination without creating a
worktree backup. Normal launch preparation may already have captured an earlier
snapshot; either verify and reuse that evidence explicitly or create a verified snapshot
at the replacement boundary. Preserve staged, unstaged, and untracked work, including a
dirty clone with no unpushed commits. Demonstrate recovery after removal, and
refuse/quarantine when required protection fails.

## 3. Apply the finalizer baseline guard to known managed linked clones

`llm_provider/commit_finalizer_remote_baseline.py::_is_managed_checkout` recognizes only
a checkout-local `.sase/checkout.json`. Normal
`materialize_linked_repo_workspace(..., workspace_num=7)` creates a managed linked clone
without that marker. Removing origin and calling `ensure_managed_remote_baseline`
returns `None`, does not restore origin, and does not raise `RemoteBaselineMissing`.

Use authoritative in-scope repository/opened-repository/host-workspace metadata to
recognize these clones and identify their canonical remote or primary. Do not infer
ownership from a directory suffix or treat arbitrary unmanaged Git repos as managed.
Reuse the Rust reconciliation decision/executor with verified identity, then resolve the
remote baseline again. If repair cannot establish it, return the typed
`remote_baseline_missing` finalizer failure for that repository. Keep truly unmanaged
local repos without origin working as before.

Test a materialized, opened linked clone through the finalizer entry path, both
restorable and unrestorable, with a local-only tooling commit and with dirty work.
Verify that restoration makes work enter the normal commit/push obligations and that
missing-baseline failure cannot be bypassed by a clean/not-triggered outcome. Carry the
same managed identity evidence through resume/conflict-repair callers where needed;
avoid adding a parallel repository registry.

## 4. Verify the combined result and finish this epic's landing

Run focused regressions for the cases above and the 159-test audit selection:

```sh
.venv/bin/python -m pytest -q \
  tests/workspace_provider/test_origin_restore.py \
  tests/workspace_provider/test_workspace_lease_acquire.py \
  tests/test_axe_run_agent_runner_deferred_workspace_claim.py \
  tests/test_running_field_allocation.py \
  tests/test_axe_runner_workspace_reclone.py \
  tests/llm_provider/test_commit_finalizer_remote_baseline.py \
  tests/llm_provider/test_commit_finalizer_git_status.py \
  tests/llm_provider/test_commit_finalizer_raw_commits.py \
  tests/main/test_init_memory_commit.py \
  tests/test_commit_workflow_resume.py \
  tests/test_commit_dispatch_conflict_repair_resume.py
```

Run `sase tool run check` after the code changes. If Rust is changed, run its documented
checks in the checkout opened with `/sase_repo`. Follow `/sase_monitor` for a long
command and give its continuation this same complete closeout duty; never wait for this
turn's own commit or CI before closing.

Re-read `sase-1wq` and every descendant and note, audit newer non-epic/base-branch
commits, and verify the original plan plus these repaired cases. Follow-up triage was
completed by this lander: `sase-1wq.2` note #1 duplicates existing flake task
`sase-1vm`; the phase evidence was recorded there as a supplementary note, with no new
task or unsupported independent +1. No proposal was discarded. Include this outcome in
the epic close note. The preservation and baseline defects above are unfinished epic
scope, not out-of-scope follow-ups.

The final step is **sase-1wq closeout**, performed by this tale's coder:

1. Once this tale's implementation and verification are complete, close its own assigned
   plan bead normally if it is an open descendant that would otherwise block its parent.
   Recheck all descendants and linked plans; never force a successful nested landing. Do
   not wait for the code commit to exist.
2. Run `sase bead epic-symbols sase-1wq`. The audit found no entries, but recheck.
   Resolve every listed symbol by wiring it, making it private, deleting it, or adding a
   justified non-test pragma under the Symvision policy. Re-key a Justfile exemption
   only to a still-open later bead that actually needs it.
3. Close normally with
   `sase bead close sase-1wq --note "<verification of original phases, preservation repairs, linked baseline handling, intervening commits, checks, and sase-1vm follow-up outcome>"`.
   If symbols or unfinished named phases reject the close, finish that work and retry.
   Never use `--force` merely to succeed or to advance a successful nested landing.
   Cancellation/supersession requires a real deliberate outcome and the corresponding
   reason/resolution.
4. After closing, run `just symvision` to confirm the whitelist is clean. Open the plans
   sidecar with `/sase_repo`, use `sase artifact read` for the original plan, and set
   `status: done` in the frontmatter of `plan:202612/managed_workspace_origin_loss.md`
   (the PLAN path printed by the epic read). Mark this tale done as required by its
   normal completion flow.
5. Run `sase bead read sase-1wq -r "Need the parent link"`. At audit time it had **no
   parent bead**, so no ancestor close was needed. If a parent was attached later, obey
   the user's parent rules: verify and close only a parent phase; for a parent plan
   re-audit its prior landing note, all descendants/notes, linked plan, and drift,
   retire its symbols, close normally, run symvision, and mark its plan done. Repeat
   only through fully complete directly parented plans; otherwise note the blocker and
   stop ancestor closure.
6. Finish through `/sase_final`, declaring all changed repositories for host commit.
   This closes the epic in the same turn as its final code; no other land agent is
   expected to resume it.
