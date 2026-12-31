---
tier: tale
size: small
title: Show the whole session's runtime in Telegram
goal:
  Telegram completion and plan review messages show how long the whole agent session has
  worked, matching the session's row in the Agents tab.
proposed_by: bbugyi200.athena.sase-2aa--review
proposed_with: codex/gpt-6.3-astra
bead: sase-2aa
create_time: 2026-12-31 15:02:11
status: wip
---

- **BEAD:**
  [sase-2aa](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2aa/README.md)

# Show the whole session's runtime in Telegram

## Problem

Telegram's completion message names the whole agent session (`@bob-cli-1br`) but prints
the runtime of its last turn only (`4m28s` in the bead's screenshot). The `Runtime:`
line in plan review messages has the same fault.

The number is wrong before it reaches Telegram. sase writes it into the notification's
`action_data["runtime"]`, and sase-telegram prints that string unchanged. sase gets it
from `format_agent_run_runtime` in `src/sase/axe/run_agent_runtime.py`, which subtracts
one turn's `run_started_at` from its completion time.

The Telegram values come from stored notifications on athena. The completion totals come
from looking up those sessions and running core aggregation on their artifacts. The plan
review total is a hand estimate from turn timestamps. Loading the full Agents tab timed
out, so the comparison with its rules is based on code.

| Session    | Message     | Telegram showed | Whole session |
| ---------- | ----------- | --------------- | ------------- |
| `sase-29a` | Complete    | `1h08m`         | `4h23m`       |
| `sase-29d` | Complete    | `1h35m`         | `4h01m`       |
| `sase-29d` | Plan Review | `5m13s`         | about `13m`   |

## What the number will mean

`Runtime:` becomes the time the session was working, by the same rules as the session's
row in the Agents tab:

- Agent turns and monitor turns count.
- Gate turns do not count, because they measure how long a person took to decide.
- Time between turns does not count, such as waiting for a runner slot.
- Turns that overlap are counted once.

An agent with no session keeps today's number.

## Changes

All code changes are in the sase repo. sase-telegram already prints the string it is
given, and sase-core already has every operation needed, so neither repo changes and the
core pin stays put. This keeps the interval arithmetic in Rust
(`decisions:rust-core-required`); the new Python only gathers inputs for it.

### 1. Add `src/sase/agent/session_runtime.py`

Add one public function that returns seconds, or `None` when the turn's session cannot
be found:

```python
def agent_session_runtime_seconds(
    artifacts_dir: str | Path,
    *,
    run_started_at: str | None,
    completion_time: datetime,
) -> float | None:
```

`artifacts_dir` is the directory of the turn that is finishing.

1. Find the session with `find_agent_session_by_member_artifact_dir(artifacts_dir)` from
   `sase.agent.names`. It returns the exact generation and matching member, so an older
   session that reused the name is left out. The pointer lookup can see a new turn on
   disk before the indexed group includes it. In that case the lookup raises
   `AgentArtifactGroupLookupUnavailable`. Treat it as an unavailable total, just like a
   `None` result. Never substitute the latest generation by name.
2. Read the members' records with `scan_agent_artifact_dirs` from
   `sase.core.agent_scan_facade`, with prompt steps and prompt snippets turned off. It
   reads the marker files themselves. Do not use the indexed rows here: they can be
   older than the stop time the runner has just written. Match records by resolved
   artifact directory, since the scanner sorts them. If a selected directory or its
   metadata is missing from the scan, return `None` to avoid a partial total.
3. Drop gate turns with `is_gate_turn_member_record` from `sase.gate_turn.models`. Do
   not test `agent_session_turn.kind == "gate"` alone. An agent turn that led to a gate
   carries that kind too (`sase-29a--review` does), and it must count.
4. Turn each remaining record into a `ClanRuntimeMemberWire`, using the same fields as
   `ClanRuntimeMemberWire::from_record` in sase-core's `agent_runtime.rs`. That includes
   `terminal_is_synthesized` for an `abandoned` outcome and the plan, feedback, and
   question timestamps, so core can leave out human waits inside a turn.
5. Choose each turn's start and end before aggregation.
   - **The finishing turn.** Set `stopped_at` to `completion_time` and ignore any other
     end marker. If its record has no `run_started_at`, use the argument.
   - **Earlier terminal turns.** Match `row_runtime_terminal_time` in
     `_agent_time_intervals.py` and `_build_member_wires` in `_agent_time_aggregate.py`.
     An approved planner ends at its own plan submission, even with a later stop. A
     feedback row ends at the submission resolved by the latest feedback. Ignore
     inherited submissions before the turn started. For an ordinary turn prefer its
     recorded stop. When supplying the row's end, clear `finished_at` because Rust takes
     the earlier of the two. For a historical terminal row missing `run_started_at`, use
     that member's own launch time in the configured timezone.
   - **Another turn with no recorded end.** Only consider it open-ended if it has
     neither `stopped_at` nor a done marker. Require a run start and a positive
     `sase.agent.names.is_process_alive(meta_dict, member.artifacts_dir)` check. A
     `--plan` turn can share the live runner with its `--review` successor. Counting a
     dead runner through completion could add hours. A done marker with an unusable or
     synthesized finish must never reopen the turn.
6. Return `aggregate_clan_runtime(wires, now=completion_time).wall_clock_seconds`.

Import the lookup modules inside the function so runner startup does not pay for them.

### 2. Add `format_agent_session_runtime` to `src/sase/axe/run_agent_runtime.py`

It takes the arguments of `format_agent_run_runtime` plus `artifacts_dir`, and returns
the string to display:

- If the turn's `agent_meta.json` names no session (`agent_session_value`), or
  `artifacts_dir` is missing, return `format_agent_run_runtime(...)`. This path must not
  touch the artifact index.
- Otherwise format the session's seconds with `format_compact_duration`.
- If the session's total cannot be worked out, log a warning and return `None`. Both
  Telegram messages already leave the line out when there is no value. Do not fall back
  to the turn's own time, because that is the wrong number this task is fixing.

It must never raise. `_record_completion` runs before the runner's shutdown steps, and a
display string must not fail a run that finished.

### 3. Use it in the three places that produce the value

| File                                         | Function               | `artifacts_dir`               |
| -------------------------------------------- | ---------------------- | ----------------------------- |
| `src/sase/axe/run_agent_runner.py`           | `_record_completion`   | `state.current_artifacts_dir` |
| `src/sase/axe/run_agent_exec_plan.py`        | `_handle_plan_handoff` | `state.current_artifacts_dir` |
| `src/sase/agent/_staged_handoff_approval.py` | `_creator_context`     | `artifacts_dir`               |

`_creator_context` freezes the plan review value when the host first adopts the staged
handoff (`decisions:handoffs-end-through-host-completion`). In `_handle_plan_handoff`,
use a frozen `creator["agent_runtime"]` string directly to avoid a second lookup.
Compute the value when it is absent. For a republished plan from an already finished
turn, use the original request or stop time if available, otherwise omit the runtime.
Counting through the retry would include the time the agent was idle.

In `_record_completion`, keep the call after `record_completion_metrics`, which writes
the stop time. Leave `state.duration` and the run metrics alone: they describe the one
run on purpose.

## Tests

Add `tests/test_agent_session_runtime.py`. Build real artifact directories and an index
the way `tests/test_agent_names_group_indexed_lookup.py` does. Cover:

- Agent turn, monitor turn, agent turn: the total includes all three and leaves out the
  gaps between them.
- A gate turn is left out, while an agent turn carrying `gate` turn metadata is counted.
- Two overlapping turns from one runner process are counted once.
- The finishing turn ends at `completion_time` both with no stop on disk and with an
  earlier `done.finished_at`.
- Another turn with no recorded end counts to `completion_time` when its process is
  alive, and adds nothing when it is dead. A done marker with only an abandoned finish
  adds nothing even if the PID is live.
- An older generation with the same session name is left out.
- Compare the formatted total with the elapsed string from
  `compute_row_runtime(session_row, now=completion_time)[1]` for the same `Agent` rows.
  A planner that starts at minute 0, submits at minute 2 and stops at minute 7 after
  approval, followed by a coder working from minute 8 to 9, should show `3m`. Also cover
  a terminal member missing its run start and one whose `done.finished_at` precedes its
  recorded stop.

Extend `tests/test_agent_runtime.py` for `format_agent_session_runtime`:

- An agent with no session gets its own turn's time without an index lookup.
- A lookup that raises, or finds no session, gives `None` and a warning.
- Build the index before creating the finishing member, as in
  `test_unindexed_explicit_member_cannot_become_a_standalone_target`. Verify the
  formatter warns and omits the runtime. Check the same outcome for a partial scan.

Update the tests that patch or assert `format_agent_run_runtime` at the call sites:

- `tests/test_axe_run_agent_runner_started_at.py`
- `tests/test_axe_run_agent_exec_plan_followup_metadata.py`
- `tests/plan_chain_golden/test_marker_and_loop_golden.py`
- `tests/test_run_agent_runner_wait_queue.py`
- `tests/test_run_agent_runner_bootstrap_errors.py`
- `tests/_test_run_agent_runner_bootstrap_baseline_capture.py`

In `tests/agent/test_staged_handoff_approval.py`, assert that the frozen creator context
carries the session's runtime across retries. Test that the plan gate receives that
string without recomputing it and that republication cannot add idle time.

## Verification

1. Run the changed test files, then `sase tool run check`, following the
   `lint_and_test.md` memory note.
2. Call `agent_session_runtime_seconds` read-only on the last turns of `sase-29a` and
   `sase-29d` on athena, passing each turn's recorded stop time as `completion_time`.
   Expect about `4h23m` and `4h01m`. Skip a session whose artifacts have been cleaned
   up, and say so.

## Rollout

The runner works out the value on the machine where the agent runs. Each machine shows
the corrected runtime once its sase is updated and a new agent starts there. Messages
already sent do not change. sase-telegram needs no release.

## Out of scope

Telegram's agent list and show commands print one row per turn, with that turn's own
time. That is correct for those rows, so they stay as they are.

## Closing the bead

`sase-2aa` is a Bob task, so record its return before closing it:

1. `sase bead return sase-2aa -o done -s '<what changed>' -v '<how to check>' -e <ref>`.
   For the check, tell Bryan to compare the `Runtime:` line in a multi-turn agent's
   completion message with that session's row in the Agents tab.
2. `sase bead close sase-2aa --note "<what you verified>"`.
