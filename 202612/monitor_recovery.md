---
tier: tale
title: Dead monitors always settle exactly once
goal:
  A monitor whose supervisor dies mid-settlement, or that never reported a PID, settles
  exactly once with at most one follow-up and no stale relaunch.
size: medium
proposed_by: bbugyi200.athena.sase-1xe.6
proposed_with: claude/opus
bead: sase-1xe.6
status: done
---

- **PARENT:**
  [202612/ready_bug_beads_sequential_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)
- **BEAD:**
  [sase-1xe.6](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xe/sase-1xe.6.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1xe.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.6.md)
- **COMMITS:**
  - [f712a4c](https://github.com/sase-org/sase/commit/f712a4c77533de8482ce9d25de68fe3632971df4)
    — fix(monitor): settle dead monitors exactly once

# Plan: Dead Monitors Always Settle Exactly Once

Implements phase bead `sase-1xe.6` of `plan:202612/ready_bug_beads_sequential_fix.md`.
It fixes `sase-1ub` and `sase-1so`.

## The two defects

Both come from `should_reconcile_dead_supervisor` in `src/sase/monitor/reconcile.py`,
which only accepts a record that is `running` and has a PID.

- **sase-1ub.** `finish_monitor` writes the final state first, launches the follow-up
  second, and marks the monitor settled last. If the supervisor dies in between, the
  record is no longer `running`, so nothing ever finishes it.
- **sase-1so.** A monitor whose proc died before reporting a PID stays `running`
  forever.

## What the code and athena's live data add

Checked 2026-12-12 at sase `e12a3b14ea` and sase-core `31721671`. These findings shape
the fix:

1. **A missing `done.json` does not mean unsettled.** Over 3,000 settled monitors on
   athena have no `done.json`, because dismissing an agent deletes it. Treating that as
   "unfinished" would resettle all of them.
2. **The last steps can also be lost.** `finish_monitor` writes `monitor_settled`, then
   `done.json`, then closes `workflow_state.json`. Monitor `18tx7ty20h8w` died in that
   tail in August: it is settled, but its workflow state still says `running`. An open
   workflow state is the reliable sign of an unfinished tail. Dismissed monitors have no
   workflow state file at all.
3. **The background sweep cannot see `gvw2ee77qc5a`.** The sweep reads the 1,000
   highest-priority active rows across _all_ agents, then keeps the monitors. That
   record ranks about 11,000th. `sase monitor list` does load it, but does not reconcile
   what it loaded. Fixing only the predicate would leave the epic's own example stuck.
4. **A dispatched follow-up can be reported without existing.** Before spawning, SASE
   moves the delivery record to `dispatching`. If the supervisor dies there, the next
   settler sees `dispatching`, does not spawn, and records `launched`. At most one
   follow-up runs, but possibly none, and nobody is told.
5. **`finish_monitor` is now the older path.** New monitors run as named procs and
   settle through `settle_monitor_followup`. Their checkpoints already resume after a
   crash, but they share finding 4.
6. athena has one PID-less `running` record, four staged or held ones, and no record
   that is terminal but unsettled. Nothing there will launch a surprise follow-up on
   install.

## Governing decisions

- `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`: the host settles; agents never do.
- `decisions:rust-core-required`: delivery transitions stay in Rust. This change uses
  existing transitions only, so it needs **no sase-core change** and no pin move.
  Process control and settlement side effects already live in Python.
- `decisions:check-full-is-explicit`: verify with `sase tool run check`.

## Design

### 1. Who gets reconciled

Rewrite the predicate as below. "Owned" means a named-proc row for this monitor that is
still `pending`, `running`, or `settling`; the proc layer settles those.

| Record                                   | Reconcile when                                                        |
| ---------------------------------------- | --------------------------------------------------------------------- |
| Settled, workflow state closed or absent | Never. Rejected first, with no I/O                                    |
| `staged`, `held`, or an unknown state    | Never                                                                 |
| `running` with a PID                     | Unchanged from today, including its existing proc-row check           |
| `running` with no PID                    | It started before this boot or is past the startup grace, and unowned |
| Terminal but unsettled                   | Its supervisor is gone, and unowned                                   |
| Settled, workflow state still open       | Its supervisor is gone, and unowned                                   |

- **Supervisor gone**, with a PID: the recorded identity is from an earlier boot, or
  `supervisor_is_alive` is false. Without a PID: the same start-time rule as a PID-less
  running record.
- **Startup grace**: three times `MONITOR_START_ACK_TIMEOUT_SECONDS` (60 seconds),
  derived so it can never drop below the acknowledgement timeout.
- **Start time**: `run_started_at`, or else the artifact timestamp through
  `parse_local`. If neither parses, leave the record alone. Judge the boot with the
  existing `current_boot_time_utc()`.
- Check state, start time, and liveness before any proc-store read.

Add two fields to `MonitorRecord`: `started_at`, and `workflow_open` (a workflow state
exists and is not terminal). Fill both in `from_record`, and confirm that neither leaks
into the CLI's JSON.

`read_monitor_marker` overlays proc state, which can make an unsettled record look
settled. Move its file-reading half into a small module that `reconcile.py` can import,
and make the decision under the lane lock from that raw view. `read_monitor_marker`
keeps its behavior and still supplies the returned record.

The lane lock is what makes this safe. A start holds it from creating the member until
the PID is recorded, and a reconciler holds it for the whole settlement. The re-check
after taking the lock therefore never sees a start or another recovery halfway through.

### 2. PID-less running monitors settle as `lost`

Reuse the existing running-record settlement with the state forced to `lost`, so the old
follow-up is not launched. Use an error that says the supervisor never reported a
process id and the outcome is unknown. Do not signal any process. Keep the guard in
`release_monitor_claim` that refuses to release a claim without a PID.

One sibling case would still relaunch stale work. If the machine rebooted after the proc
row was reserved but before a supervisor claimed it, `_reconcile_named_proc`
(`src/sase/procs/submission.py`) reports `launch-failure`. The monitor becomes `failed`
and launches its follow-up. When such a row was created before this boot, report
`reboot` instead, which already maps to `lost`. Same-boot launch failures stay as they
are.

### 3. Terminal but unsettled monitors get finished

Put this in a new module, `src/sase/monitor/settlement_recovery.py`. It runs under the
lane lock and keeps the recorded state, exit code, and timeout kind.

1. **Hijack pending:** return the record untouched. The hijack code settles it. This
   replaces the hijack block in `_reconcile_dead_supervisor_locked` that today's early
   returns make almost unreachable.
2. **Already settled, tail unfinished:** write `done.json` only if it is missing, then
   go to step 6. Do not touch the claim or the follow-up.
3. **Recover the facts.** Take the end time and elapsed time from the frozen monitor
   result. Without one, use the output log's last write time. Do not publish a second
   monitor result, because the follow-up's delivery key depends on the first.
4. **Decide the follow-up** (first match wins):

   | Evidence                                                         | Action                                                               |
   | ---------------------------------------------------------------- | -------------------------------------------------------------------- |
   | An outcome is recorded                                           | Keep it                                                              |
   | A follow-up was launched (section 4)                             | Record it as launched                                                |
   | A launch may still be starting                                   | Change nothing; a later pass decides                                 |
   | The monitor is from an earlier boot and would launch or complete | Record `not-launchable` with the reason, and close any open delivery |
   | A pre-records monitor with a next action                         | Record `not-launchable`; nothing can prove whether one was launched  |
   | Otherwise                                                        | Call `settle_claim_and_followup` as today                            |

   The first two rows also call `release_monitor_claim`, which is a no-op when the claim
   has already moved to the follow-up. If the launch raises, record `not-launchable`
   with the error, so one bad record cannot fail every later sweep. Reuse
   `_blocked_followup_error` wording so each refusal names a `sase monitor resume`
   command that works. Share the "record a refusal, release the claim" steps with the
   existing blocked-capture branch instead of copying them.

5. **Mark it settled.** Save the chat history, then write `monitor_settled` and
   `stopped_at`, then `done.json`. Set `error` only when the command has no recorded
   exit code; a successful command must not read as an error.
6. **Close out:** close the workflow state, touch the refresh pulse, and publish any
   deferred epic completion.

Move the marker-writing tail of `_reconcile_dead_supervisor_locked` into one helper that
both paths call. A crash inside recovery leaves a record that the next pass accepts, so
recovery is itself recoverable.

### 4. Closing the gap between launching and recording

Nothing relaunches a delivery that reached `dispatching`. Instead, work out what
happened:

- **Launched** if any of these hold: the delivery is `acknowledged` or `settled`; a
  launch receipt or workspace is recorded on it; or an agent with the reserved name
  exists in the lane. Look the name up with the lane-scoped index query, because a full
  project query takes seconds on athena.
- **Still starting** if it is `dispatching` with no such evidence, the dispatch is from
  this boot, and it is less than 60 seconds old.
- **Not proven** otherwise. Re-check under the delivery lock, then move it to
  `needs_attention`. The receiver must claim its delivery before calling a provider, so
  a late child that was in fact spawned is refused. The follow-up is recorded as
  `not-launchable`, with the resume command.

This gives one follow-up whenever a launch can be proven or had not begun. In the
remaining window of a few seconds it gives none, and says so. It never gives two.

Call the same check from `settle_monitor_followup` when no outcome is recorded, so the
path that real monitors use gets the fix too. That path cannot defer, so it waits out
the rest of the 60 seconds. A first settlement has no delivery record and returns at
once.

### 5. Callers

- **`list_monitors`** also reconciles the records it just loaded, and swaps the results
  in without a second index query. This is what reaches `gvw2ee77qc5a`. The extra scan
  costs about 4 ms for athena's 4,119 monitors.
- **`reconcile_dead_supervisors_for_records`** returns a record only when that pass
  finished settling it. Otherwise a deferred or hijacked record would make the TUI
  refresh on every sweep.
- **`monitor_blocking_start_for_lane`, `active_monitor_for_lane`, and `stop_monitor`**
  need no new logic once the predicate and the locked re-check are right. Cover each
  with a test. A monitor settled as `lost` during a start still blocks that one start,
  as pre-reboot monitors do today.
- Leave the sweep's query and its 1,000-row limit alone; existing tests pin them.

## Tests

Write one failing regression test per bead before changing behavior.

**Fault injection** (new `tests/monitor/test_monitor_settlement_recovery.py`). Call
`finish_monitor` in-process and raise a `BaseException` right after each write below,
then mark the supervisor dead. Run every boundary for a successful, a failed, and a
timed-out command. Reconcile from two readers, the sweep and a lane helper, then once
more.

| Supervisor dies after                        | Spawns | Result                                    |
| -------------------------------------------- | -----: | ----------------------------------------- |
| Nothing written yet                          |      1 | Unchanged: `failed` through today's path  |
| Final state written; chat saved              |      1 | Recorded state kept, follow-up launched   |
| Delivery reserved                            |      1 | Same reserved name                        |
| Delivery dispatching, before the spawn       |      0 | `not-launchable`, delivery fenced         |
| Spawned, not recorded, child has registered  |      1 | `launched`                                |
| Spawned, not recorded, child never registers |      1 | Deferred, then fenced; child cannot adopt |
| Receipt or agent name recorded, no outcome   |      1 | `launched`                                |
| Outcome recorded, waiting for the child      |      1 | `launched`                                |
| `monitor_settled` written, no `done.json`    |      1 | `done.json` written                       |
| `done.json` written, workflow state open     |      1 | Workflow state closed, `done.json` kept   |

Every row asserts one settlement: one state, one `done.json`, and no second spawn. Also
cover:

- a real subprocess killed with SIGKILL while waiting for its follow-up to start, which
  is the window the bead reports;
- two threads reconciling at once;
- a crash inside recovery itself, followed by another pass;
- a live supervisor still waiting on its follow-up, which is left alone;
- an earlier-boot record, with and without a recorded launch. The first pass decides,
  and a later `sase monitor list` must not flip it to `launched`;
- fire-and-forget, host-completion, and `stopped` monitors;
- a pending hijack, left byte-for-byte unchanged;
- a settled record with no `done.json` and no workflow state, left alone.

**PID-less records** (new `tests/monitor/test_monitor_pidless_reconcile.py`):

- fresh, past grace, earlier boot, live proc, terminal proc row, staged, held, and an
  unreadable start time;
- nothing launched, and the recorded workspace claim untouched;
- settled through `sase monitor list` when the sweep does not return the record;
- a pre-boot pending proc row settling its monitor as `lost`.

Patch the clock and boot time, so no test depends on the host's uptime.

**Proc-backed path:** a supervisor that dies between `dispatching` and the spawn settles
as `not-launchable`; one that dies after the spawn settles as `launched` with one spawn.

**Existing tests.** Update
`test_should_reconcile_dead_supervisor_skips_proc_lookup_for_terminal_record`: settled
and fresh PID-less records must still be rejected before any proc lookup. Some fixtures
build a "healthy running" monitor with no PID and an old timestamp, and will now
correctly settle as `lost`. Give those fixtures a live PID. Do not weaken their
assertions.

## Docs

Read the `docs_writing` memory first. Update the dead-supervisor paragraph in
`docs/reference/automation/monitor-operations.md` to cover finishing an interrupted
settlement, PID-less monitors settling as `lost`, no launch after a reboot, and what a
fenced follow-up looks like and how to resume it. Change nothing else.

## Verification and finish

1. Run the new tests, then `tests/monitor`, `tests/main` monitor tests, the proc service
   tests, `tests/test_hook_jobs.py`, and
   `tests/ace/tui/test_monitor_reconcile_off_read_path.py`.
2. Read the `lint_and_test` memory, then run `sase tool run check`. Compare any failure
   with the epic's known red baseline. Do not run `just check-full`.
3. Do not reconcile or edit live monitors from the checkout. The lander confirms
   `gvw2ee77qc5a` after install; tell them to run `sase monitor list`, because the sweep
   alone will not reach it.
4. Add notes to `sase-1xe.6`:
   - `TASK RESOLVED: sase-1ub — <evidence>`
   - `TASK RESOLVED: sase-1so — <evidence>`
   - `PROPOSED FOLLOW-UP:` the sweep applies its 1,000-row limit before filtering to
     monitors. athena has about 23,000 active rows, so older or dismissed monitors are
     only reconciled by `sase monitor list`, a lane start, or a stop.
5. Run `sase bead epic-symbols sase-1xe.6` (it reports none today), then close only
   `sase-1xe.6`.

## Out of scope

- Relaunching follow-ups after a reboot, which belongs to `sase-1ra.11`.
- Relaunching automatically after a fenced dispatch.
- Changing the sweep's index query.
- Removing the older supervisor path.
