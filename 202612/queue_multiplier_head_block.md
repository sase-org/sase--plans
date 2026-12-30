---
tier: tale
title: Stop a waiting `<N>x` agent from blocking everyone behind it
goal:
  An agent that has room starts, even when an agent ahead of it is waiting under a
  smaller `<N>x` capacity.
size: small
proposed_by: bbugyi200.athena.sase-29d--review
proposed_with: codex/gpt-6.3-astra
bead: sase-29d
create_time: 2026-12-30 13:10:02
status: wip
---

- **BEAD:**
  [sase-29d](https://github.com/sase-org/sase--beads/blob/main/pages/sase-29d/README.md)

# Plan: Stop a waiting `<N>x` agent from blocking everyone behind it

## Answer

Yes, we can and should fix this. `sase-29b` and `sase-29c` had room to start. They were
stuck behind `sase-299` and `sase-29a`, which had been given a `0.5x` capacity.

## What went wrong

The machine limit was 32 and 20 units were in use.

| Agent                    | Its real budget | How the other agents saw it          |
| ------------------------ | --------------- | ------------------------------------ |
| `sase-299` (`0.5x`)      | 16, must wait   | 32, "can start", first in line       |
| `sase-29b` (no capacity) | 32, can start   | blocked: "an earlier agent is ahead" |

`sase-299` knew its own budget and kept waiting. Every agent behind it read the wrong
budget, decided `sase-299` was about to start, and waited for it. They would have stayed
there until usage fell to 15 units, low enough for `sase-299` itself.

The timeline agrees. `sase-29a` was withdrawn at 12:09:13 and `sase-299` at 12:09:17.
`dev-48.1.5` and `dev-48.1.4`, which had waited for an hour, started at 12:09:21 and
12:09:24.

**Cause.** `resolve_authored_queue_capacity_multiplier` in
`src/sase/macro/queue_directive.py` drops the multiplier when the record _has a key_
named `queue_capacity` or `wait_runners`, even when its value is null. The Rust scanner
returns this for a `0.5x` agent:

```json
{
  "queue_capacity": null,
  "queue_capacity_explicit": false,
  "queue_capacity_multiplier": 0.5
}
```

So the multiplier is lost each time a scan is turned into Python records. I reproduced
it with real marker files and the real scanner, on both a fresh scan and the shared scan
cache. Treating null as absent fixed both: the `0.5x` agent got limit 16 and parked, and
the default agent could start.

## Overlap with other work

- **`sase-292`** covers the same null check (section 1) and cache tests in
  `plan:202612/capacity_multiplier_units.md`. The fix was still missing from
  `origin/master` at `eebc94df25`. Keep the real scanner test whichever lands first.
- **`sase-295`** (editing a queued agent from `3` to `0.6x`) blocks the queue the same
  way. With real marker files, the null fix cures that block too. A stale number is
  still sent beside the multiplier, and step 2 removes it.

## Changes

Read `macros.md` and `lint_and_test.md` with `/sase_memory_read` before editing.

### 1. Null means absent

Recheck `origin/master` and the code in hand. Reuse any equivalent fix and tests from
`sase-292`. If the null check is already fixed, go to step 2.

Otherwise, in `resolve_authored_queue_capacity_multiplier`, change only the first
condition: return `None` when `data.get("queue_capacity")` or `data.get("wait_runners")`
is not null. Zero and invalid non-null values still suppress the multiplier. Say in the
docstring that null means absent. Leave `resolve_authored_queue_capacity` alone. Keep
the edit this small so it merges easily with `sase-292`.

### 2. Take a record's capacity from one place

In `src/sase/core/runner_slots/_admission_capacity_records.py`, the number, the
multiplier and the "set by the author" flag are each looked up separately. After an edit
they can come from two different files.

Use one private helper to read all three from one source. For a parked agent
(`slot_requested_at`), follow `marker_runner_condition_state` and
`marker_queue_capacity_multiplier_state` in `src/sase/axe/run_agent_wait_slot_state.py`.

- A valid explicit integer (including zero) or a valid multiplier in the marker wins. A
  multiplier needs no explicit flag.
- Otherwise use the authored budget in `agent_meta`, including its flag. An implicit
  marker zero is a default. With a launch limit of `3`, the agent still uses `3`.
- Preserve implicit defaults when neither source has a budget and keep existing
  precedence for records without a slot request.

Within one source, `queue_capacity` still wins over `wait_runners`, and a non-null
integer field still suppresses a multiplier.

## Tests

Run each new regression before its fix. Leave any landed `sase-292` fix in place.

- **The bug itself**, in `tests/test_run_agent_runner_slot_scan_capacity.py`, which
  already runs the real scanner. With a limit of 32 and a weight-20 agent running, park
  a `0.5x` agent through `_try_claim_runner_slot`. Make the next claim scan the new
  marker. The first agent stays parked at 16 and the default agent starts.
- **Every reader agrees.** Compare the agent's `admission_limit` in the `waiters` list
  from two `runner_capacity_snapshot` calls. Use it as the candidate (raw marker and
  launch directive) in one and as a scanned waiter in the other. At 32, expect limits of
  32, 3, 16, 48 and 16 for default, `3`, `0.5x`, `1.5x` and `3` edited to `0.5x`. Check
  a fresh scan and a disk cache read in an isolated `SASE_HOME`. Clear the parsed copy
  and fail if the second read rescans.
- **Fallback.** With launch and metadata set to `3`, an empty capacity or implicit zero
  in the slot marker keeps limit 3. An explicit zero gives a weight-1 agent limit 1.
  Cover the legacy `wait_runners` spelling too.
- **Null, zero, a positive number and an invalid value** for both integer keys, in
  `tests/test_core_agent_scan_wire_queue.py`. Only null lets the multiplier through.
  Skip any case `sase-292` has already added.
- **Edited budget** (`sase-295`). With a `0.6x` marker and stale explicit `3` in
  `agent_meta`, assert `capacity_record_from_scan` sends both integer keys as null,
  multiplier `0.6` and the marker's false flag. The limit alone misses the stale `3`.

## Verification

1. Run `tests/test_runner_slots*.py`, `tests/test_run_agent_runner_slot*.py`,
   `tests/test_queue_directive.py`, `tests/test_core_agent_scan_wire_queue.py` and
   `tests/test_queue_capacity_multiplier_edits.py`. Independent groups can run at the
   same time.
2. Run `just fmt`, then `sase tool run check`. Do not run `just check-full`
   (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
3. Close `sase-295` with a note that names the tests covering it.
4. Record the return, then close this bead:
   `sase bead return sase-29d -o done -s '…' -v '…' -e <evidence>`, then
   `sase bead close sase-29d --note "…"`. Bryan can check with 20 of 32 units in use.
   Queue a `%q:0.5x` agent and then a plain one. The plain one starts.

## Rollout

Each waiting agent runs the admission code it started with. Agents already queued when
this is installed keep the old behavior until they are relaunched, so say this in the
closing note. Until then, a plain number such as `%q:16` in place of `0.5x` avoids the
problem.

## Out of scope

- **No `sase-core` change.** The core already treats null as absent and applies the
  multiplier correctly when it receives one (`decisions:rust-core-required`). Omitting
  nulls there would not help readers of existing cache files.
- **No timeout that skips a first-in-line agent that never starts.** It would limit the
  damage from a future mismatch, but it changes the queue's fairness rules and needs its
  own design. The "every reader agrees" test guards against the mismatch instead.
- **`sase-25u`** (clearing a queued agent's capacity) is a separate fault in how an
  agent reads its own marker.
- **`sase-26i`** (`sase agent list -j` reports the wrong flag) is display only.
