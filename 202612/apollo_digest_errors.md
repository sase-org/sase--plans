---
tier: tale
title: Fix the epic recovery and link backfill errors in apollo's digest
goal:
  Clear the fleet activation errors on both hosts, let automatic recovery launch a land
  agent, tell Bryan once per failed attempt, and defer full link reconciles that would
  overrun the remaining budget.
size: medium
decisions:
  restart_w6:
    ask: Should the rollout restart the landing of `bob-cli-w6` on apollo?
    default: true
    why:
      It has been stuck since 9 December, and it proves the fix on the epic that failed
    answer: true
proposed_by: bbugyi200.athena.sase-24w--review
proposed_with: codex/gpt-6.3-astra
bead: sase-24w
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 06:04:24
status: wip
---

- **BEAD:**
  [sase-24w](https://github.com/sase-org/sase--beads/blob/main/pages/sase-24w/README.md)

# Fix the epic recovery and link backfill errors in apollo's digest

Work for `sase-24w`. Yes, both causes in the digest are real defects and worth fixing.

## What is wrong

The digest lists 58 `epic_liveness` errors and one `artifact_link_backfill` timeout.
Both hosts ran `d8810836ff` when checked on 2026-12-26.

**1. `epic_liveness` fails every minute because of a project rename.** Since 2026-12-25
07:44 EST the job has failed on both hosts. The rename of `tailnet` to `fleet`
(`bob-cli-15w`) left `recovery/activation.json` in the `fleet--beads` repo naming the
old project key. The core rejects that record, so neither `epic_liveness` nor
`epic_rearm` can recover any fleet epic. This is the only thing behind `failed=1`. The
`nut` and `bob-cli-w6` lines in the digest are warnings.

**2. Automatic recovery refuses its own launch.** The original investigation found 29
failed procs (23 on athena, 6 on apollo). Apollo's `bob-cli-w6` log gives the reason.

> recovery close-token guard is set but the project identity is unknown; refusing the
> launch instead of running unguarded

- The proc runs `sase bead work <epic>` in a leased checkout of the epic's own project.
- A local hit in `resolve_operation_context_for_targets` leaves `project_key` empty.
  `_owner_launch_context` in `cli_work_entry.py` then returns `None`, so
  `recovery_guard_from_env` refuses before checking the token.
- Cross-project routing supplies the key. The earlier cross-project dry run with
  `bob-cli-w6`'s real token planned one land agent.
- `epic_rearm` procs take the same path and would fail the same way.
- The tests call `launch_epic_bead_work` with a ready-made guard, so they miss it.

Once launched, agents would inherit `SASE_RECOVERY_*`. Their own `sase bead work` calls
for other epics could then fail the inherited guard.

**3. A spent recovery is silent.** While the terminal proc row remains, the job logs the
same warning every minute and tells nobody (`bob-cli-17l`). Finished rows are pruned by
count (`procs.history_limit`). The same claim can then run again.

**4. `artifact_link_backfill` trusts a stale "nothing changed" record.** The five apollo
timeouts since 21 December follow one pattern. The sweep or drain spends 130–170 s
publishing `bob-cli` links, then a full reconcile starts with too little time and is
killed at 300 s.

`run_project` assumes a cheap pass until the saved fingerprint ages out. A publish can
invalidate it in the same tick. The full reconcile then skips both the time check and
the in-flight marker. The cursor can still start there after a kill, but the job may
spend the budget publishing again.

## Changes

### 1. Repair the fleet record

1. On both hosts, require a successful fleet report with no zombies from
   `sase bead zombies -a --format json`.
2. On one host, use `writable_bead_store_for_machine("gh_bbugyi200__fleet", ...)` as in
   `_arm_project` and call `refresh_bead_store`. Leave the primary clone alone.
3. Under `bead_store_write_lock`, require a clean store and validate the old key with
   `inspect_recovery_activation`. Atomically change only `project_id` in
   `recovery/activation.json` from `gh_bbugyi200__tailnet` to `gh_bbugyi200__fleet`.
   Inspect again with the new key. Require enabled recovery, unchanged `armed_at` and
   `generation`. Stop on unexpected data.
4. Still locked, call `commit_recovery_records` with `already_locked` from the lock and
   `operation_context=store.context`. Check the one-field diff, unlock, then call
   `push_bead_work_launch`. Confirm publication before
   `schedule_beads_sidecar_convergence`.

Leave the two old files in `recovery/claims/` alone. The core reports them as malformed
with empty epic IDs and tokens, so neither matches a candidate.

### 2. Let recovery procs pass their own guard

In `src/sase/bead/recovery_submit.py`, set `SASE_RECOVERY_PROJECT` to the claim's key in
`_recovery_proc_request` and `_rearm_proc_request`. For guarded runs,
`recovery_guard_from_env` accepts that key or the routed key. Refuse if neither exists
or they disagree. On local hits also reject a conflict with the checkout when
`infer_project_name_from_cwd` can identify it. Keep the rules for both guards set or
neither set.

The guard reads the primary store, but `launch_epic_bead_work` builds the plan from the
leased store. If a zombie recovery's plan has phase waves, refuse before cleanup. Re-arm
can still launch waiters. Keep eligibility in Rust (`decisions:rust-core-required`,
`decisions:canceled-bead-stops-agents`).

In `src/sase/agent/env_hygiene.py`, drop every `SASE_RECOVERY_*` variable in
`scrub_executor_ownership_env`. Direct spawn and the admission coordinator both call it.
Keep the variables on the proc's own `sase bead work` command.

### 3. Tell Bryan once when a recovery is spent

For a settled zombie on the claim's host, handle both the claim lookup and
`OUTCOME_CONSUMED` in `sase_chop_epic_liveness.py`. Keep counting `consumed`. Only a
terminal proc warrants a notice. Active procs and `OUTCOME_REPLAYED` stay quiet.

- Name the epic and distinguish a failed proc from a successful one that left it open.
  Include the last non-empty log line if available, the machine, and
  `sase bead work <epic> --yes-to-all`. Jump by land agent name with a nonempty
  `cl_name` (fall back to the project).
- Share the helper in `_epic_rearm_notices.py`. Use sender `epic_liveness` and key each
  attempt by proc ID and `created_at`. Check that sender and key even on dismissed rows.
  Preserve re-arm senders, text, tags and keys.
- Cache the key in `_epic_liveness_state.py` after posting or finding it in the inbox,
  so later passes skip the lookup. Load old cursors with an empty cache. Warn only on a
  new post or a posting error. Leave errors uncached for retry.

### 4. Check the time before a full reconcile

Move the estimate check from `run_project` in `_artifact_link_backfill_jobs.py` into the
full branch of `reconcile_and_repair_artifact_links` in
`src/sase/sdd/artifact_link_backfill.py`. Drop `skip_plausible`.

- Keep the real fingerprint check, daily full pass and existing deadlines. Only a full
  pass needs the optional minimum time. Compare `estimate * 1.5` with the time left
  after checking inputs. If short, return an explicit budget deferral before the
  aggregate. Count it, log “needs ~Xs, Ys left”, mark priority and keep the estimate.
- Persist the in-flight marker at `progress("aggregate")`. Clear it in `finally` after a
  return or exception. A kill leaves it for the next run.
- Only when the first project has reconcile priority, omit the minimum. Otherwise an
  estimate over 160 s can block it forever under the 240 s budget. Log and skip the
  sweep and drain on that turn. Keep queued rows and the stale-check timestamp.
- In `sase_chop_artifact_link_backfill.py`, respect the first deferred project's place
  in line. Give an interrupted full pass priority, but persist when that retry is spent.
  Even if it fails, times out or is killed, advance the cursor and let that project
  drain normally on its next visit.

Keep link writes on machine-owned stores (`decisions:machine-link-writes-off-primary`).

## Tests

- Exercise the local CLI with each proc's actual environment and stub the final spawn.
  Expect only the land agent for a zombie and eligible waiters for re-arm. Reject a
  mismatched or unknown project and a reopened phase in the leased zombie plan. Check
  the final child environments for leaked `SASE_RECOVERY_*`.
- Test both notice paths, active and replayed procs, retries after errors, old cursors,
  a crash after posting but before saving, dismissal, and a new attempt with the same
  ID.
- Test stale, matching and daily-due fingerprints on a tight budget. Across ticks,
  simulate a kill at aggregate, an oversized estimate and a failed priority retry.
  Verify the next project runs and the skipped drain resumes.

Existing coverage is in `tests/test_bead/test_recovery_submission*.py`,
`tests/test_bead/test_epic_rearm_submission.py`,
`tests/test_axe_chop_epic_{liveness,rearm}*.py`, `tests/test_agent_env_hygiene.py`,
`tests/test_axe_chop_artifact_link_backfill_*.py`, and
`tests/sdd/test_artifact_link_reconcile_incremental.py`. Run `sase tool run check`
(`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).

## Docs

- `docs/reference/work-units/bead-work.md`: the project variable beside the two guards.
- Describe the notice in `docs/reference/automation/scheduler-default-routines.md`,
  `notification-types.md` and the `epic_liveness` entry in
  `src/sase/default_config.yml`.
- `docs/reference/automation/scheduler-housekeeping.md`: the time check and the skipped
  drain.

## Rollout

Stage a `/sase_monitor` wait with `-w 0 --timeout 24h`. Pass the checks and `restart_w6`
answer to its follow-up. Explicitly declare the code commit and keep `sase-24w` open
through `/sase_final` so the host commits before the wait starts
(`decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion`).
Wait for both installed versions to include the commit. On apollo add `~/.local/bin` to
the SSH command's PATH. If either host lags after 24 hours, propose its `sase update`
through `/sase_gate` (`decisions:global-install-is-human-only`).

1. Check ten consecutive post-update `epic_liveness` runs on each host for `failed=0`
   and no fleet warning. Check three consecutive hourly backfills on apollo for
   completion and report deferrals. Use a monitor for any remaining wait.
2. On apollo, check for one notice per spent `bob-cli-w6` attempt still eligible after
   rollout. If Bryan or the scheduler already restarted it, report that outcome and skip
   any duplicate launch.
3. If still stranded, confirm apollo owns the published claim and record the proc ID and
   `created_at`. In `bob-cli` run `sase bead work bob-cli-w6 --dry-run --yes-to-all`
   with `SASE_RECOVERY_PROJECT=gh_bobs-org__bob-cli` and `SASE_RECOVERY_CLOSE_TOKEN`
   from that claim. Require only `bob-cli-w6.land`, with no blocked or live targets.

> [!decision] restart_w6 Recheck that same terminal proc, eligibility and absence of
> live work immediately before launch. Only if all hold, run step 3 once without
> `--dry-run` on apollo. Keep the same guards. Never retry an uncertain launch. Verify
> `bob-cli-w6.land` started without `SASE_RECOVERY_*`. Close `bob-cli-17l` only after
> verifying the notice and restart. Otherwise record what remains.

> [!decision] restart_w6 = no Launch nothing. The scheduler may retry after proc
> pruning, with no fixed date. Note the current state on `bob-cli-17l` and keep it open.

After verification, record `sase bead return sase-24w` with outcome, summary, how to
check and the commit before closing it. Never edit Bryan's Bob vault.

Tell Bryan about `tailnet-3a.4.1`. Its 11 phases are closed, its recovery on 21 December
failed too, and the job now rates it "unknown" because its agent records stayed with the
old project. It needs a manual decision.

## Out of scope

- Moving a renamed project's agent pages, link events, and recovery claims to the new
  key: `bob-cli-16j`. Fleet's links stay unpublished until then.
- The slow publish itself: `sase-1vo` covers part of it.
- Other timeouts on athena, such as `dispatch_tick` and `artifact_run_prune`.
