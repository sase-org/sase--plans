---
tier: tale
title: Stop false chop batch interrupted/resumed notices
goal:
  A chop launch batch sends interrupted and resumed notices only for real interruptions,
  so a healthy batch waiting on its own chain sends none, and a dead launch coordinator
  is respawned instead of being announced on every routine tick.
size: medium
proposed_by: bbugyi200.athena.1m8
proposed_with: claude/opus
create_time: 2026-12-13 07:43:33
status: wip
---

# Stop false "chop batch interrupted / resumed" notices

## Problem

The notification inbox gets two new rows every minute for one healthy job run:

- `Chop launch batch interrupted: run_every/toobig_split[sase] run 20261213T072524_677925.`
- `Chop launch batch resumed: ...` (same run, same second, same "1 launched, 2
  remaining")

Nothing was interrupted and nothing was resumed. The batch has three members that run
one after another (`%wait` plus `%if`). Member 1 is running. A detached launch-admission
coordinator process is alive and is waiting for member 1 to settle before it checks and
launches member 2. That can take hours, so this is about 120 false rows an hour, plus
two lines a minute in the job's run log.

## Root cause

`recover_typed_batch` (`src/sase/axe/_chop_batch_recovery_resume_typed.py`) runs on
every routine tick. It treats "some members launched, some pending" as proof of an
interruption. It emits `interrupted` and prepares `resumed` **before** it calls
`resume_typed_chop_batch`, which is the code that discovers the live coordinator and
returns `waiting=True`. It then emits `resumed` regardless. The episode is now closed,
so the next tick opens a new one.

The bug has been there since the notices landed (`3c6e3a06c0`, Nov 18). It became
visible after `40490f4b33` (Dec 12) made same-plan waits hold until the producer
settles. Before that, a coordinator finished within seconds, so a tick rarely saw one
alive.

Two neighbouring paths make the same false claim. Both were confirmed by reproduction in
a scratch `SASE_HOME`:

| Path                                                          | Observed over 5 ticks                                     |
| ------------------------------------------------------------- | --------------------------------------------------------- |
| Typed batch, live coordinator (the reported case)             | 5 interrupted, 5 resumed                                  |
| Ordinary batch whose open members are held by a name conflict | 5 interrupted, 5 resumed, 1 hold                          |
| Ordinary batch whose launcher keeps failing                   | 5 interrupted, 5 resumed, 5 hold; each `resumed` is false |

There is also a coordinator defect that would keep the typed path noisy after the first
fix. `start_detached_coordinator` decides "already running" from `sidecar.json`, but
that file holds the pid of the process that _dispatched_ the plan, not the coordinator.
`dispatch_typed_launch_request` writes its own pid there just before the call. So once
`started.json` exists, the check always sees the caller itself and never respawns a dead
coordinator (reproduced: returned its own pid, spawned 0 processes). After a reboot or a
coordinator crash, the batch would advance only during routine ticks, and every tick
would announce another interruption.

## Intended behavior

An episode describes a real transition:

- **interrupted**: sent once, when recovery finds unfinished work that no live executor
  or coordinator owns and that it can act on.
- **resumed**: sent once per episode, only after recovery moved at least one member
  forward, or after a live coordinator owns the batch again.
- **hold**: unchanged. It already reports conflicts, disabled jobs, maintenance, and
  launch failures, and it already dedupes on its reason.

A batch that is only waiting on its own `%wait` chain sends nothing.

## Changes

### 1. One correct coordinator-liveness check

In `src/sase/agent/launch_admission_store.py`, add a helper that returns the live
coordinator's pid or `None`. It reads `started.json`, optionally requires a matching
`request_id` and `plan_digest`, and requires the pid to be running. It also checks a new
`process_identity` field with `process_identity_matches` from
`sase.core.process_identity`. `run_coordinator_in_bundle` records that field. A marker
without the field keeps today's pid-only behavior, so coordinators already running
across the upgrade stay recognized. Import `is_process_running` from
`sase.ace.hooks.processes` at call time, since existing tests patch it there. Identity
matters more now: after a reboot, a reused pid would otherwise make a dead batch look
healthy, and it would now be silent too.

Use the helper at every place that asks "is the coordinator alive":

- `start_detached_coordinator` in `launch_admission_coordinator.py`. Remove
  `_coordinator_alive` and `_sidecar_pid`.
- The inline check in `resume_typed_chop_batch` (`_chop_typed_admission_batch.py`).
- `_coordinator_live` in `_chop_lifecycle_typed_admission.py`. With the dispatcher's
  pid, a restarted routine reads a live coordinator as dead and redispatches. That call
  then blocks the tick on the admission lock the coordinator holds for its whole life.
- `stop_launch_admission` in `launch_admission.py`. It has no production caller today,
  but as written it would signal the routine or TUI that dispatched the plan.

Also fix the startup acknowledgement. `_wait_for_start_ack` accepts any existing
`started.json`, so a respawn would be "acknowledged" by the dead coordinator's marker.
Read the marker before spawning and accept only one that differs from it.

### 2. Typed recovery announces only real interruptions

In `recover_typed_batch`, check coordinator liveness before touching notices:

- **Coordinator alive, no open episode:** no notice. Still call
  `resume_typed_chop_batch`, because that is what mirrors new receipt outcomes into the
  outer batch.
- **Coordinator alive, episode still open:** send `resumed` once to close it.
- **Coordinator not alive:** open an episode if there is recovery evidence, then resume.
  Send `resumed` if members moved forward or a coordinator is now live. If the resume
  raises, leave the episode open; the existing hold notice reports the reason.

The returned `kind="blocked"` and its "recovery is waiting" reason stay the same, so the
routine still holds new runs of that job while the batch is unfinished.

### 3. Ordinary recovery follows the same rule

In `recover_ordinary_batch`:

- Do not open an episode when every open member is held (`foreign_conflict` or
  `live_owner`) and the batch is not paused. The hold notice already covers it.
- Send `resumed` only when the pass moved a member forward. Folding a spawn that was
  proven but never acknowledged counts as progress.

### 4. Keep crash safety without false delivery

Both paths store a `resumed` intent in the outbox before replay so a crash cannot lose
it. Today the next tick delivers that intent even if the pass achieved nothing. Record
the progress baseline on the intent (launched plus skipped members when the pass
started, read from the stored manifest before any folding).
`deliver_pending_batch_notices` then:

- delivers the intent, with refreshed counts, if the stored batch is past the baseline;
- otherwise leaves it undelivered, so `pending_interruption_episode` keeps returning the
  same open episode instead of starting a new one.

Emitting `resumed` for real clears the baseline. Saved intents without a baseline are
delivered as they are today. Put the progress comparison in
`_chop_batch_recovery_shared.py` so both paths share it. A blocked member is not
progress.

## Tests

Add to `tests/axe/test_axe_chop_batch_recovery_notices.py`, or to a sibling module if
that file gets too long:

- Typed batch with a live coordinator: five ticks send zero notices, and a receipt
  outcome that appears midway is still mirrored into the batch.
- Typed batch with a dead coordinator: exactly one `interrupted` and one `resumed`, then
  silence on later ticks while the new coordinator lives.
- Typed resume that raises: one `interrupted`, no `resumed`, episode still open. A later
  successful tick closes the same episode.
- Ordinary batch with all open members in conflict: one hold and nothing else over five
  ticks. With one launchable member: one `interrupted`, one `resumed`, one hold.
- Ordinary launcher that always fails: one `interrupted` and no `resumed`.
- Prepared intent with no progress is not delivered; with progress it is delivered once.

Coordinator tests, next to the existing launch-admission tests:

- A stale `started.json` with a dead pid leads to a real spawn, and the stale marker
  does not count as its acknowledgement.
- A live marker prevents a second spawn.
- A recorded identity that does not match the running pid reads as dead.
- Lifecycle reconciliation reports waiting when the sidecar pid is dead but the
  coordinator is alive.
- Update `tests/test_launch_admission_stop.py` to write `started.json`, and assert that
  a sidecar-only bundle signals nothing.

The existing subprocess scenarios must pass unchanged. `two-episodes` covers the
crash-safe intent, `typed-race` covers silence during a first run, and the SIGTERM and
SIGKILL scenarios cover real episodes.

Finish with `just fmt` and `sase tool run check` (`decisions:check-full-is-explicit`).

## Scope notes

- All changes are in Python. The notice outbox, process liveness, and coordinator spawn
  are host-side effects that already live there. The batch state rules in `sase-core`
  are correct and unchanged, so there is no core pin move
  (`decisions:rust-core-required`).
- No feature flag: this is a bug fix with no old behavior worth keeping reachable.
- Rows already in the inbox are not removed. They can be dismissed normally, and they
  stop accumulating once the routine restarts on the fixed code.
- A coordinator that truly crashes on every start would still send one pair per restart.
  Those are real interruptions, so they stay visible.
