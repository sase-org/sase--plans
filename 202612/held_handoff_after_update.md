---
tier: tale
title: Keep a sase update from stranding an agent's monitor handoff
goal:
  A turn spanning a sase update still starts its monitor. A broken handoff is visible
  and can resume without repeating the coding turn.
size: medium
decisions:
  auto_readopt:
    ask:
      Should SASE start a broken handoff again by itself when a sase update caused the
      break?
    default: true
    why: Only the handoff repeats, preserving the finished turn and any uncommitted work
    answer: true
  restart_two:
    ask: Should the coder start the two stalled apollo agents again as its first step?
    default: true
    why: Both beads are still in progress and their finished work is waiting
    answer: true
proposed_by: bbugyi200.athena.sase-25m--review
proposed_with: codex/gpt-6.3-astra
bead: sase-25m
decided_by: reviewer
decided_via: tui
create_time: 2026-12-27 07:53:45
status: wip
---

- **BEAD:**
  [sase-25m](https://github.com/sase-org/sase--beads/blob/main/pages/sase-25m/README.md)

# Keep a sase update from stranding an agent's monitor handoff

Bead: `sase-25m` (Bob task). The two agents are `bob-cli-181` and `bob-cli-189` on
apollo.

## What happened

Both agents finished their coding turn and handed off to a monitor. Neither monitor ever
started. The TUI kept showing both as `RUNNING`, for 14 and 17 hours.

|                              | `bob-cli-189--code` | `bob-cli-181--code` |
| ---------------------------- | ------------------- | ------------------- |
| Runner booted on sase commit | `667e4b5f02`        | `35f95fcafb`        |
| Handoff failed (UTC)         | 2026-12-26 23:58:36 | 2026-12-27 02:40:44 |
| Monitor that never started   | `fthym5h4fer5`      | `2xptpga29f0v`      |

Four defects combined:

1. **The handoff broke.** While both turns ran, apollo's sase checkout moved past
   `6e73fa58e3`, which added `cut_off_age_seconds` to `sase.procs.runtime`. Each runner
   already had the old `sase.procs.runtime` in memory. It then imported
   `sase.procs.submission` for the first time, from the new source, and failed with
   `ImportError: cannot import name 'cut_off_age_seconds'`.
   `preload_post_gate_modules()` in `src/sase/axe/source_skew.py` exists to prevent
   this, but it does not cover the modules that start a handoff. Its list predates
   staged handoffs.
2. **The failure was hidden.** `cleanup_staged_monitor_handoff()` marks the monitor with
   `monitor_stage_held`, and the TUI then shows `NOT ADOPTED`. That function imports
   `sase.monitor.start_stage`, which hit the same `ImportError`, and the error was
   swallowed. Neither monitor has the flag. Two older stuck monitors on apollo do have
   it.
3. **Nothing retried it.** The auto-restart healer saw both failures and declined with
   "holding a question, plan, or gate marker". The recovery policy in sase-core also
   refuses to retry a held handoff automatically. The notification then advised `,x`,
   which would redo the whole turn. The right command is `sase agent readopt`.
4. **The monitor lost its script.** The `bob-cli-189` drill script is gone from the
   starter's scratch directory. Both runner-exit cleanup and the dead-launch reaper can
   remove it.

For both handoffs, recovery observed settled finalizers, a dead runner and an absent
destination. Only the "held needs explicit re-adoption" rule blocked adoption. The
destination check alone cannot tell whether a monitor proc was submitted.

## Steps

### 1. Start the two stalled agents again

> [!decision] restart_two

Do this first with the existing CLI.

1. Recheck each starter on apollo just before acting. Match its held receipt and staged
   monitor to the ID above. Confirm the runner is dead, finalizers settled, no monitor
   proc has started and the bead is still in progress. Explicit recovery permits a live
   runner. Skip and report any changed or uncertain case, including an earlier recovery.
2. Run only the applicable commands and read each JSON result:

   ```bash
   ssh apollo 'zsh -lc "sase agent readopt bob-cli-181--code -j"'
   ssh apollo 'zsh -lc "sase agent readopt bob-cli-189--code -j"'
   ```

3. Check `adopted`, `already_adopted` and the destination ID. Report holds or refusals
   without forcing a retry. Verify that each adopted monitor left `staged` and check the
   follow-up when it ends. Report a still-running monitor as such.

If the script is still gone, expect `bob-cli-189` to fail at once. Its follow-up agent
still has the uncommitted install fix in its workspace and can write the drill again.
Say so in the final report. Change nothing else on apollo.

> [!decision] restart_two = no

Skip this step and put the two commands in the final report.

### 2. Load the handoff code before the turn starts

In `src/sase/axe/source_skew.py`, extend what `preload_post_gate_modules()` loads:

- The packages `sase.procs`, `sase.monitor`, `sase.turns`, `sase.continuation_capture`,
  `sase.gate_turn`, `sase.gate_shell`, `sase.plan_shell`, `sase.question_gate_turn` and
  `sase.question_shell`.
- Every `sase.axe.run_agent*` module, found by name prefix so that there is no list to
  maintain.
- `sase.agent._agent_session_promotion` and `sase.agent.escalation_adopt`. The package
  walks above leave these lazy imports in `run_agent_exec_staged_adopters.py` unloaded.

Exclude `sase.procs.supervisor_bootstrap` and `sase.monitor.supervisor_bootstrap`
**before** importing them. Both install process-wide signal handlers at import time.
Preserve best-effort loading, `SASE_DISABLE_IMPORT_PRELOAD` and the narrow
`preload_host_completion_modules()`. The measured increase was about 0.13 s and 10 MB on
top of today's 0.6 s.

### 3. Never hide a held handoff

- In `src/sase/axe/run_agent_exec_staged_monitor.py`, import `cleanup_staged_monitor`
  directly from `sase.monitor.start_stage_cleanup` to avoid pulling in launch code via
  `start_stage`.
- If held cleanup raises, log it and use a preloaded helper to mark `monitor_stage_held`
  only on an existing, still-staged member with matching `monitor_id` and
  `monitor_staged_id`. Never recreate a discarded member. Protect the cleanup inside
  `monitor/_start_stage_adopt_flow.py` too, so a second exception cannot replace the
  original failure or traceback.
- Make `sase monitor list` and `sase monitor show` report a held stage as `NOT ADOPTED`
  in the Failed bucket, through the existing `project_monitor_turn_state()` binding. In
  JSON, keep `monitor_state` as `staged` and add `stage_held`. Handle both the scanner's
  projected `held` and raw `staged` plus the flag, which `monitor/marker_files.py`
  currently drops. Carry the distinction through `MonitorRecord` and
  `main/monitor_render.py`. Keep the member nonterminal, visible by default and eligible
  for adoption. Ignore stale flags once it leaves `staged`.

### 4. Keep the files a held monitor needs

Pass the failing turn's artifacts directory from the runner into
`run_agent_runner_scratch.py`, including when adoption raises before the execution loop
returns its outcome. Skip runner-exit cleanup and log why for a monitor stage with a
matching `handoff_not_adopted` receipt. The member flag can be missing, as it was here.
Preserve normal failure and shell handoff handling and correct the comment. Keep the
existing `dead_launch` backstop. Its default two-hour grace is measured from the last
write, so this protects a prompt retry without guaranteeing overnight storage.

### 5. Start a broken handoff again

> [!decision] auto_readopt

The policy belongs in sase-core (`decisions:rust-core-required`). Finalizers must still
have settled before any adoption (`decisions:handoffs-end-through-host-completion`), and
a canceled bead still starts nothing (`decisions:canceled-bead-stops-agents`).

**sase-core**

- In `staged_handoff/recovery.rs` add `repaired` for the healer. Allow fresh adoption
  only for a matching held receipt. Retain the automatic safeguards, including proof of
  a dead runner for both adoption and pending delivery. An existing matching success
  wins. Leave `automatic` and `explicit` unchanged.
- Add `has_readoptable_handoff` (default false) and verdict `readopt` to
  `agent_auto_restart`. Require a managed update signature from this adoption failure,
  no pending question, (W1 or W2) and a successful fresh-interpreter probe (W4).
  Ordinary tier rules differ, so enforce this combination specifically for `readopt`.
  Keep all vetoes and the annotate-only verdict for signature-mismatch `TypeError`s.
  Return `defer/probe_pending` when the probe is needed. A failed or empty probe cannot
  authorize recovery.

**sase**

1. Mirror the context field, serializer and verdict constant in
   `core/agent_auto_restart_wire.py`. In `auto_restart/inputs.py` and
   `_healer_common.py` share the evidence check behind `_can_readopt_staged_handoff()`
   with `staged_handoff_notifications.py`. Require a matching `handoff_not_adopted`
   receipt for the current stage. Plan, pipe and question delivery also require a
   recorded successor. Keep `has_pending_handoff` true. Bypass only the early skip for
   this stage, preserving pending questions, legacy markers and all other exclusions.
2. In `healer_flow.py` let `readopt` through both verdict checks, retaining quiescence,
   probe, storm and dry-run handling. Use the bounded deferral path for live or unknown
   runners before spending the attempt. Never fall through to `relaunch_claimed`, which
   would wipe the starter and repeat its prompt.
3. Persist the action and `staged_id` with `begin_launch`. Carry the updated ledger
   record through subsequent writes (`_store_verdict` currently drops the returned
   record, and `ledger.py` filters extra fields). Call `recover_staged_handoff` with
   `mode="repaired"` and the expected stage ID. Recheck identity, receipt and
   eligibility under the adoption lock. Keep locking nonblocking through
   `run_agent_exec_staged_recovery.py`, `run_agent_exec_staged_recovery_deliver.py` and
   `run_agent_successor_delivery.py`. Preserve the held receipt on a hold and skip
   inactive-stage settlement.
4. On success, persist `launched` together with the verified `member_artifacts_dir` for
   a monitor or gate, or `successor_artifacts_dir` for delivery. Never leave a launched
   record without a trackable destination. In `healer_claim.py` reconcile interrupted
   attempts from the matching success receipt and destination. The staged member can
   predate the claim, so name and creation time cannot prove a launch. Reuse a
   concurrent manual adoption without duplicating its effects or announcing a second
   launch.
5. Keep the starter's failed outcome and mark recovery `readopted` on success. Report
   the adoption once. A failed attempt, exception or unresolved crash settles failed
   with a reason and ends the starter's recovery as `declined`. Clear the doorbell and
   enforce one attempt per lineage on every exit from the attempt.

**Settlement and reporting**

- A monitor writes `done.json` with `outcome: monitored` even on exit 7. Gates write
  `gated`. Both `sweep._settle_launched_records` and
  `_notify_report._replacement_outcome` currently count either as success. Share the
  terminal interpretation using `monitor_state` or `gate_state` and follow-up errors.
  Report the actual disposition, including failed or lost monitors, without a second
  retry. Preserve ordinary replacement handling.
- Cover `readopt` in `agents/cli_auto_restart.py` scan counts, styles and action output,
  and distinguish resumed handoffs from same-name relaunches in `_notifications.py` and
  `_notify_report.py`, including mixed episodes. Keep `readopted` out of the in-flight
  states used by listings and waits. Exclude these records from `forward.py` replacement
  lookup because the original member still exists.

> [!decision] auto_readopt = no

Skip the sase-core change and the healer flow. Do only the wording below. The user then
runs `sase agent readopt NAME`.

**Wording, for either choice.** Reuse the staged handoff remedy in healer escalations
and when the sweep resurfaces failures while paused or disabled. Name
`sase agent readopt NAME` for a recoverable hold, preserve salvage guidance for unusable
evidence and keep cancellations quiet. Never recommend `,x` for a held handoff.

### 6. Docs

Read `docs_writing.md`. Document the held CLI output and manual remedy in
`docs/reference/automation/monitors.md` and `docs/reference/agent-auto-restart.md`. If
automatic retry is approved, update the phases, skips and ledger there and the
manual-only claims in the monitor docs and `docs/reference/agents/agent-sessions.md`.

## Tests

- **Preload.** In a fresh interpreter assert that `sase.procs.submission`,
  `sase.monitor.start_stage` and `sase.gate_turn.publisher` load, both bootstraps stay
  unloaded and SIGTERM, SIGINT and SIGHUP handlers are unchanged. Block new first-party
  imports after preload and check the staged adopters' and cleanup's lazy imports from
  source, including the implementations behind `start_stage`. Confirm the regression
  fails on the old preload.
- **Hidden failure.** Force a launch `ImportError`, then repeat with cleanup also
  raising. Check original error, held receipt, flag, TUI row and list/show text and JSON
  via indexed and raw reads. Cover a mismatched member, discard and successful adoption
  clearing the flag.
- **Scratch and remedy.** Exercise runner exit after an adoption exception with no
  member flag. Keep the script only for a matching monitor hold. Test ordinary failures,
  mismatched receipts and the retry versus salvage messages, including when the healer
  is paused or disabled.
- **If automatic retry is approved**, table-test Rust policy across receipt, runner,
  settlement, kill and destination states and the full witness rule. Round-trip through
  the Python binding. Replay the incident through the healer. Cover live and unknown
  runners, cancellation, pending questions, missing successors, failed probes, dry run,
  stage replacement, concurrent manual recovery, interruption around adoption and a
  second failure in the same lineage.
- **End to end with automatic retry.** Verify one launch, no repeated prompt, and a
  monitor that survives healer proc exit using the existing detached supervisor. Check
  successful and failing member `done.json` records through sweep and report, plus gate
  and delivered successor fixtures. Check mixed scan counts, notifications and
  exact-member versus session waits.

Read `lint_and_test.md` before verification. If changing both repos, rebuild the binding
from the linked checkout with `SASE_CORE_DIR` set before Python tests. Run affected
tests and `sase tool run check` in each changed repo (`decisions:guarded-recipes`).
Declare both changes together when applicable. The host commits sase-core first and
updates `sase-core-revision.txt` automatically, as described in
`docs/contribute/rust-backend.md`.

## Related beads

- `sase-1ra.8` and `sase-1ra.10` planned parts of steps 2 and 3, but have had no commits
  since early November. After the work lands, add a note to each, and to `sase-1jd`,
  saying what this plan covered. The wider import ratchet in `sase-1jd` stays open.
  Close none of them.
- `sase-25n`, filed during this diagnosis: the housekeeping job that recovers handoffs
  from dead runners takes about a week to reach a new one on apollo. It did not cause
  this stall and is not part of this plan.

## Finish

Record the Bob return with available evidence (a SASE reference works before the host
commits), then close the bead:

```bash
sase bead return sase-25m -o done -s '<what was fixed>' -v '<how Bryan checks it>' -e '<evidence>'
sase bead close sase-25m --note '<what was verified>'
```
