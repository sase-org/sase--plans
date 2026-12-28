---
tier: tale
title: Stop one stray Git ref from failing every agent in a workspace
goal:
  Save dirty checkouts with stray remote refs and skip workspaces with persistent
  snapshot refusals.
size: medium
proposed_by: bbugyi200.athena.sase-26o--review
proposed_with: codex/gpt-6.3-astra
bead: sase-26o
create_time: 2026-12-28 12:03:03
status: wip
---

- **BEAD:**
  [sase-26o](https://github.com/sase-org/sase--beads/blob/main/pages/sase-26o/README.md)

# Stop one stray Git ref from failing every agent in a workspace

## What went wrong

On 2026-12-28 at 11:21 on athena, `sase-260.1.4` and `sase-252.1.8.1.4` failed before
their models started. Both were assigned the same workspace and logged this error.

```
verified preservation failed: remote-tracking refs have no matching configured remote: refs/remotes/pr/327
```

An agent fetched PR 327 into that ref on Dec 26. No remote is named `pr`. A clean
checkout skips capture, so the problem surfaced only after a reset left three untracked
files. A throwaway repo reproduced the failure with both the stray ref and untracked
files. Either alone worked. The runner released the workspace after each failure, making
it available to the next agent.

## Changes

### 1. Keep unpublished work in the snapshot

In `base_commit_objects()` in
`src/sase/workspace_provider/_snapshot_capture_payload_objects.py`, use
`_remote_name_for_ref()` to keep only refs matching configured remotes. Leave the source
refs untouched. If none match, use the existing `self-contained` mode.

Otherwise list only the matching refs in `base.remote_tracking_refs` and keep their
fetch URLs. Replace `--not --remotes` in both `git rev-list` calls (`--objects` and
`--boundary`) with the same exclusions from that list. Use `--stdin` with one `^<sha>`
per distinct tip. This keeps both walks consistent even if a ref moves between them.
Remove the unmatched-ref error.

A bare `--remotes` could exclude an unpushed commit on the way to `HEAD` just because
the stray ref points at it. Pack that commit. Unrelated ref tips are outside the
checkout snapshot. Restore still depends on the recorded remotes supplying the boundary
commits.

### 2. Skip a workspace when its contents prevent a snapshot

Every snapshot failure must still stop cleanup or re-creation and leave the work intact.
Only record a lasting refusal for a known problem with the checkout contents, such as
exceeding the snapshot size limit or finding unsupported nested repo content. A timeout,
disk error, change during capture or unknown failure should leave the slot available for
a later attempt. The refusal store checks for a dirty checkout and cannot tell when a
temporary failure has passed.

- Mark those content errors with a `PreservationError` subtype where they arise. Let the
  runner receive it through `run_sase_hg_clean()` in
  `src/sase/workflows/commit_utils/workspace.py`, keeping the default `(success, error)`
  result for other callers. The current message flattens every exception.
  `require_verified_snapshot()` and `recreate_managed_workspace()` already chain the
  cause.
- Record once in `prepare_workspace_with_reclone()` for `workspace_num > 1`. Cover both
  calls to `prepare()` and the main snapshot before re-creation. Launch and retry share
  this wrapper. Keep linked and nested repo handling separate.
- Expose and reuse `_quarantine_preparation_error()` from
  `runner_workspace_protection.py`. Pass the main checkout as the affected repo, include
  its dirty paths and preserve the failed step.
- Use `project_spec_basename(project_file)` for the record and the explicit pin check,
  falling back to the runner's project key if the file is absent. This matches the
  allocator in `running_field/_claim.py`, including archive specs. Use the display name
  in messages (`decisions:project-labels-never-keys`).
- Generalize the nested-only wording in `slot_refusal.py`, the repair output and
  `--clear-refusal` help. Update the maintenance section in
  `docs/reference/agents/workspaces.md`. Let `just fix` regenerate the CLI reference.

Keep the stored fields, one notification per record and existing clearing rules. A clean
or missing checkout clears the record, as does
`sase workspace repair -C <num> -p <project>`. This connects Git and runner errors to
the existing store. The shared policy move to Rust stays with `sase-1qv`
(`decisions:rust-core-required`).

### 3. Point the unfinished phase to its saved work

At the start of implementation, read `sase-260.1.4`. If it is still active, its commit
has not landed and the rescue is still unmentioned, add one `sase bead note` with these
details.

- The first run's edits are in
  `~/.sase/rescue/202612/20261228T153935Z-ws13-lease-checkout-1b9b6369/` on base
  `4622c67d39`.
- `git apply --check` for `worktree.patch` passed on `3bf7d2135b` with both `Justfile`
  and `.env` excluded. Review `Justfile` separately and omit the `.env` deletion.

## Tests and verification

- Add cases in `tests/workspace_provider/test_rescue/_snapshot_capture_tests.py` and
  re-export them from `test_snapshot.py` for collection. Restore a clone with an
  untracked file and a fetched `refs/remotes/pr/327` into an empty destination. Only
  `origin` refs should appear in the manifest. Point the stray ref at an unpushed commit
  on the path to `HEAD`. Verify the pack contains it, the boundary is the pushed tip and
  a fresh clone restores the same HEAD, index and files. Check that moving a tracking
  ref between walks cannot change the result. With only stray refs, verify a
  self-contained restore.
- In `tests/workspace_provider/test_slot_refusal.py`, trigger a real size refusal on a
  dirty main checkout with different project key and display name. Verify one
  notification, automatic allocation elsewhere, refusal of an explicit pin, and reuse
  after cleaning. Exercise the wrapper on both preparation passes and before
  re-creation. Verify a temporary snapshot error, a failed fetch and a primary checkout
  leave no record.
- In `tests/test_axe_runner_workspace_self_heal.py`, keep the check that failed
  preservation stops cleanup and re-creation without losing edits.
- Update the repair message assertions in
  `tests/main/test_workspace_handler_cleanup_repair.py`. Run the focused suites above,
  including `test_snapshot.py`, and `tests/test_axe_runner_workspace_reclone.py`. Run
  `just fix`, then `sase tool run check` (`decisions:guarded-recipes`,
  `decisions:check-full-is-explicit`).

## Out of scope

Leave the separate 10:38 import failure to `sase-26p`. Keep legacy rescue bundles
unchanged. Only later launches skip a refused slot. No manual ref deletion is needed.
