---
tier: tale
title: Stop Bob's dispatch tick from running into its 3-minute limit
goal:
  A dispatch tick on athena no longer gets killed at 180 s while the short lane runs,
  and a tick that runs long stops by itself and goes on in the next one.
size: medium
proposed_by: bbugyi200.athena.sase-2bc--review
proposed_with: codex/gpt-6.3-astra
bead: sase-2bc
create_time: 2027-01-01 19:57:14
status: wip
---

- **BEAD:**
  [sase-2bc](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2bc/README.md)

# Stop Bob's dispatch tick from running into its 3-minute limit

## Problem

The digest `digest_20270101_192541_dddfe884.txt` on athena holds one error:
`bob_dispatch/dispatch_tick`, killed after 180 s on 2027-01-01 at 18:54, with no output.
The digest before it has the same error at 15:00. The routine's log shows 7 such kills
since 2026-12-27.

The next tick starts over. Cards that the killed tick had yet to reach can wait 3
minutes or more, a write can be cut off halfway, and each kill says nothing about its
cause.

All of the code is in the linked repo `sase-bob` (`sase repo open sase-bob`). Nothing in
`sase`, `sase-core` or the chezmoi configuration has to change.

## Cause

A normal tick takes about 28 s. Every one of the 7 kills happened while the short lane
(`bob_dispatch_lane`) ran 3 or 4 times in a row beside the tick. Three things add up:

1. **A lane pass can make harvest discard reads for unchanged requests.** Harvest lends
   out the ledger lock between two agents. When it gets the lock back, `Ledger.lent`
   compares whole request rows to see what others changed. For each eligible intake
   request with a matching journal grant, the gates stage's `_recover_grant_backed`
   calls `persist_owned_grant`, which always calls `Ledger.annotate`, and that always
   moves `updated_at`. A one-minute watch of the live ledger showed 13 requests
   rewritten like this, with no other column changed. Harvest then forgets those
   requests' agents and their projects' beads.
2. **It then reads the agents one at a time.** The first index read batches the agents
   the run expects to need. Each forgotten agent costs a separate read on its next
   lookup. One read took 2 to 8 s, whether for 1 agent or for 12. Of the 1,679 ticks
   since 2026-12-31, 67 read the index 7 times or more. Every one of those overlapped a
   lane run.
3. **The lane's cancels stage became about 20 times slower on 2026-12-28.** Since
   `9b63322`, `CancelDesk._named_cancel` looks up each run bead it checks, even for a
   launched run with no named bead. This can open every active project's store. The
   median went from about 0.5 s to about 10 s per pass. Harvest can spend that time
   waiting for the lock.

Nothing limits the tick as a whole. Some stages have their own limits (60 s for cancels,
30 s each for live updates, reach and late links). Harvest waits up to 60 s for the lock
each time it lends it.

## Changes

### 1. Only real changes count as changes

- In `src/bob_sase/launch_gate.py`, have `persist_owned_grant` skip the write when the
  current row already has the journal state and any supplied `granted_at`. Keep the
  expected-state check. Use the existing `_granted_at` conversion before comparing. A
  missing or null time leaves the stored time alone, even when the state changes. This
  covers grant recovery in both gates and harvest.
- In `src/bob_sase/ledger/store.py`, leave `updated_at` out of the `Ledger.lent`
  comparison. A new request and a change to any other column still count. Keep the
  exception local to `lent`. Harvest deliberately calls `annotate` to record a quiet
  agent's heartbeat even when its note stays the same. Leave that write, request
  equality, the gate grace period, logged-run timing and the rest digest alone.

### 2. Read forgotten agents together

- In `src/bob_sase/sase_api.py`, have `RunReads` collect the keys `forget_agent` and
  `forget_swarm` actually evict, including a cached `None` for a missing swarm. Merge
  them into the next `_observe` once, with the existing fallback for older SASE
  versions. A later lookup can now see that batch's snapshot. A fresh check before
  closing a dropped card or declaring a launch unproven must still evict and read again,
  even if an earlier batch just read the same name.

### 3. Keep the lane from opening every store

The lane can be the first to see a cancel in SASE while handling an unrelated vault
edit. A full tick's `CancelDesk.run` can also run out of its 60 s before it reaches that
request. Keep checking linked runs in both jobs
(`decisions:canceled-bead-stops-agents`).

- Use the one fact that cannot change. A run gets its `works_on` link at creation
  (`decisions:run-links-to-its-bead`). During the full tick's normal named-bead checks,
  remember which launched runs have **no** link. Require a SASE version that understands
  `works_on`, a successful read and a matching run ID and `external_ref`. An absent
  `for_bead` on the Bob note proves nothing.
- Keep just those request, project and run IDs in one ledger `meta` entry. Replace the
  set on each full scan, writing only if it differs. Never cache a cancel decision.
- Pass a lane-only option from `_Lane._pass` through `run_pass` to `CancelDesk`. Skip
  only `_named_cancel` for a matching `launched` request with no pending or ongoing
  stop. On missing or unreadable metadata, a new generation, a linked run, a pre-launch
  request or a stop in progress, make the usual check. Always keep the vault task check,
  the original stop reason on retries and the logged-run handling.

### 4. Give the tick a time limit of its own

In `src/bob_sase/tick.py`, make one `Deadline(TICK_SECONDS, time.monotonic)` at entry to
`run_tick`, with `TICK_SECONDS = 140.0`. Use `Deadline` from `late_links.py`. The
initial lock wait and earlier stages count. Pass it through `run_pass`, `TickContext`
and `run_harvest` to `Harvest`. The lane and direct callers default to no deadline.

- Check before starting another stage, between harvest's setup steps (including
  `read_ahead`), before checking each request and again after getting the lock back.
  When time runs out with work left, count one deferral and call
  `keep_awake("out_of_time")` so the next tick runs in full. Finish a request already
  started. Give the first eligible request a turn as soon as there is time and the lock
  is held. Even the first must wait if setup or the lock wait used up the budget.
- In `Ledger.lent`, compute the wait **when taking the lock back**. The body can spend
  seconds reading the index or refreshing bound agents. Let `Harvest._others_may_write`
  supply a callable for the wait, keeping fixed waits for existing callers. Cap it at
  `min(LOCK_BACK_SECONDS, max(1.0, deadline.remaining))`. Keep the existing
  `LedgerBusyError` path with no further writes if the lock does not come back.
- In `harvest.py`, save the next request ID and the last ID of the round in ledger
  `meta`. Use the order of `Ledger.requests()` **before** filtering. Resume at that
  position even if the saved row no longer needs work. At the saved end, wrap to the
  head and take a new end for the next round. That way a stream of new rows cannot keep
  earlier requests waiting forever. Visit each ID at most once per tick. Clear the
  marker after a complete pass and fall back to normal order if the marker is missing or
  invalid. Only the budgeted tick uses it.
- Save the first unattempted position while still holding the lock, including **before**
  lending it for that request. On return, keep the existing `_fresh` and `_is_followed`
  checks. Advance past a row only once it no longer qualifies or `_harvest_one` has been
  tried, including a recoverable failure. A lock timeout leaves the same request first
  in line. A failing request gets another turn next round.
- Check the budget inside the late-contributions loop too, and before refreshing bound
  agents. Preserve trip notification. Start or resume the hourly late-link pass only
  with at least `CHECK_SECONDS` left. Leave due work and its existing progress intact
  for the next tick with room. In `late_links.py`, cap the check's own deadline at the
  tick deadline even if listing the notes took time. Recheck in `_Pass.run` after each
  lock wait. A wait that uses up the budget leaves the pass unfinished and the
  unexamined bead unmarked.

This is a limit between steps. A stage or call already in progress can still reach 180
s, and step 5 is for that case. Raising `job_timeout` instead would only make the gaps
longer.

### 5. Make a kill explain itself

- In `src/bob_sase/dispatch_tick.py`, `_run_job` serves both jobs. Arm
  `faulthandler.dump_traceback_later(165)` on real stderr only for a non-dry-run
  `dispatch_tick`. Cancel the timer in `finally` if armed, including on exceptions.
  Without a usable stderr the job runs as before. axe merges stderr into the run log, so
  a slow tick leaves a stack showing where it was at 165 s, without local values or
  vault text. Keep the structured result and summary unchanged.

### 6. Documentation

In `docs/dispatch.md`, update the description of the tick, "Quiet agents", "Sharing the
lock" and "The short lane". Explain which changes force fresh reads, when a deferred
card gets its next heartbeat, where the next tick resumes and which lane checks can be
skipped. Mention the diagnostic stack in the run log.

## Tests

Extend the existing coverage in `test_ledger.py`, `test_launch_gate.py`,
`test_grant_harvest.py`, `test_run_reads.py`, `test_cancel.py`, `test_lane.py`,
`test_harvest.py`, `test_late_links.py` and `test_tick.py`.

- A second gates pass with the same journal writes no request row. A real grant change
  still writes, including a changed timestamp alone. An omitted time preserves the old
  one. Keep the quiet heartbeat assertion in `test_quiet_heartbeats.py` green.
- `lent` ignores a timestamp-only heartbeat and reports a new request or a change to any
  other field.
- **The regression test** needs more than `_five_live` in `test_run_reads.py`. It
  creates launched rows without grants. Seed matching owned journal and ledger grants
  for those five requests in two projects. After the first index read, advance the
  ledger clock and run an unchanged lane pass through a second writer while harvest
  lends the lock. Assert the tick alone opens two stores, reads the index once and
  updates all five cards. This must fail on today's code.
- Forget two agents and a swarm together, then look them up. One more index read
  supplies all three. Forget one again and verify a later change is visible.
- With only quiet launched runs known to have no link, the lane needs no store for
  cancels. Check cold and invalid metadata, a new generation, a pre-launch cancel, a
  launched linked run canceled between tick and lane, and a two-pass stop that keeps its
  reason. A vault cancellation still settles on the fast path.
- With a fake monotonic clock, allow one request per tick. Cover wraparound with new
  arrivals, a saved row that became ineligible, a recoverable failure and a lost lock.
  Verify the order, no duplicate attempts in one tick, a cleared marker after a full
  pass, and no rest after a deferral. Spend the budget before harvest and during a loan,
  checking the actual wait cap and that no further request starts. Confirm a deferred
  late-link check resumes without skipping a bead.
- `TICK_SECONDS` is below the stack dump's time, and that is below `job_timeout` in
  `default_config.yml`. Stub the timer to check cleanup on success and error, unusable
  stderr, dry runs and the lane without sleeping.

Run `just check` in `sase-bob` the way its guard asks for, and the lane and harvest
parts of the e2e suite if a debug `bob` is at hand.

## After the code is done

- **`sase-237`** reports that ticks slow down by about 15 s per request in flight, and
  asks for one shared index read and a time limit for harvest. The shared read landed in
  `affac28`: the median gap between ticks is now 84 s with 1 request and 89 s with 8,
  where it was 83 s and 176 s. The limit is step 4. Add a note with these numbers, and
  close it as done by this work.
- **This bead (`sase-2bc`)** needs its return before it is closed, as its description
  says. For Bryan's check: no new `dispatch_tick` timeout in
  `~/.sase/axe/error_digests/` a day after athena has the change.
- athena runs `sase-bob` from its primary checkout, which merges `origin/main` by itself
  every few hours. Nothing has to be installed or restarted for the jobs, because each
  run is a new process. Do not touch that checkout.

## Not in this plan

- A quiet tick still takes about 28 s, 12 s of it to open 4 bead stores. That is far
  from the limit.
- The run log named in a digest is gone after about 15 minutes, because axe keeps only
  the latest runs. The digest has a copy of the output, and step 5 gives that copy
  something to say.
- Two other errors from nearby digests have other causes: `artifact_link_backfill`,
  which timed out once on 2026-12-31, and `release_watch`, which reported that it could
  not tell yet.
