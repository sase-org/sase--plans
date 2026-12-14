---
tier: tale
title: Fix swarms launched by agents
goal:
  A swarm that an agent requests and Bryan approves starts every member at once and runs
  to completion, exactly like a swarm that Bryan launches directly.
size: medium
proposed_by: bbugyi200.athena.1mj.f0
proposed_with: claude/opus
create_time: 2026-12-14 07:37:27
status: wip
---

# Fix swarms launched by agents

Works the `^fix-agent-launched-research` task: an agent-launched research swarm showed 5
agents instead of 9.

## What went wrong

On 2026-12-14 an agent requested a nine-agent `#research_swarm`, and Bryan approved it.
Five researchers started. The lead crashed, and the image, linker, and planner agents
never started. The same macro with the same inputs works when Bryan launches it: all
nine members of `research.6n` were created within 11 seconds.

The two launches take different routes:

- **Bryan's launches** use the ordinary launcher. It treats the swarm as one batch,
  starts every agent, and lets each agent do its own waiting.
- **Approved agent requests** use _typed admission_, a background coordinator that
  starts each agent as a separate launch, and only once that agent's waits resolve.
  `_typed_plan_payload` in `src/sase/agent/launch_request.py` picks this route whenever
  each `---` segment starts exactly one agent, which is true of a research swarm.

Starting the members separately breaks a swarm in four ways:

1. **Missing rows.** A member that is still waiting has no agent, so it has no row. The
   clan also sat outside the `@research` tribe, because the lead's prompt declares it.
2. **The lead crashes.** Its `%clan(...)` may only create a clan, but the researchers
   had already created it. The lead died after 33 seconds with
   `ClanMembershipError: clan 'research.6o' already exists`. The ordinary launcher
   reserves the clan once for the whole batch.
3. **The rest wait forever.** The lead died before it recorded its name. The coordinator
   looks it up by name, finds nothing, and treats it as still running. Nothing reports
   this.
4. **The reports would be missing anyway.** Admission removes `%wait` from the prompt it
   sends, so `wait.artifacts` is empty. The lead's instructions say to stop when it
   cannot identify one report per researcher.

A prototype with process spawning stubbed out ran a four-agent swarm of the same shape
through both routes. Admission created 2 of 4 agents, with no shared clan and no waits.
The ordinary launcher created all 4, each with the shared clan and its waits.

## The fix

Send approved requests to the ordinary launcher unless they use something that only
admission can do. An approved swarm then behaves exactly like one Bryan launches. Last
night's `a7e4255880` already did this for prompts that fan out with `%{a | b}` or
`%repeat`; this finishes the job.

This is Python launch plumbing that picks between two existing routes. It needs no
`sase-core` change (`decisions:rust-core-required`) and no feature flag.

### 1. Choose the route by what the prompt needs

Decide from the fully expanded prompt, so a directive that comes from a macro counts.

| The expanded prompt has                              | Route                                                  |
| ---------------------------------------------------- | ------------------------------------------------------ |
| `%if` or `%proc`                                     | Admission, as today                                    |
| `%hold`                                              | Admission, as today: it arms the hold before any start |
| `%dispatch`, `%wait(proc=...)`, `%wait(unit=...)`    | Admission: the ordinary launcher ignores all three     |
| Anything else, including `%wait:<agent>` and `%clan` | Ordinary launcher                                      |

Details:

- **Single agents follow the same rule.** An approved `%wait:<agent>` request becomes a
  visible WAITING row instead of hiding in the coordinator.
- **Keep the early errors.** Agents learn about a wait cycle or a bad `target=` when
  they make the request, because the typed planner runs then. Keep running it as a check
  for prompts that take the ordinary route, inside `read_only_expansion()` so that it
  reserves no names and runs no commands. Discard its result.
- **Refuse what neither route can do.** Today `%dispatch:apollo %{%m:opus | %m:sonnet}`
  goes to the ordinary launcher, which would run both agents on this machine. When
  `%dispatch`, `%wait(proc=...)`, or `%wait(unit=...)` is combined with a fan-out, fail
  the request with an error that names the directive and says to request one agent per
  segment. `%hold` with a fan-out keeps working as it does today.
- **Requests already waiting for approval** carry a stored typed plan. They keep using
  admission.

Put the rule in one small function beside `prepare_typed_launch_plan` in
`launch_request_planning.py`.

### 2. Launch what was approved

Admission freezes the expanded swarm when the request is made. The ordinary route
expands the prompt again after approval, so editing a macro in between would launch
something that Bryan did not review. Keep the guarantee:

- Have `LaunchSlotPlan` keep the expanded segments that its preview came from, with each
  one's template group and swarm macros.
- Store them in the request as `launch_units`, in the shape that
  `parse_launch_units_payload` already reads.
- Pass them to `launch_agents_from_cwd(prompt, launch_units=...)` on approval.

Skip this when the slot plan is not `exact`. A `$(command)` then still has to run, so
the stored prompt is expanded at launch as it is today. Requests without the field also
behave as they do today. This covers fan-outs too, which lost the guarantee last night.

### 3. Stop waiting for an agent that died before it recorded its name

Prompts that stay on admission can still hit problem 3. In
`src/sase/agent/launch_producer_settlement.py`, `launched_agent_settlement` already
handles this case for agents launched without a name: once the process is gone, the wait
resolves as a failure. Do the same for named agents:

- If the launched run never recorded a name and its process has exited, settle it as
  failed, with the outcome from `done.json` or "agent exited without a result".
- While the process is alive, or once a name is recorded, change nothing.
- The launch evidence has no PID for a named agent. Record one, and fall back to the PID
  in `agent_meta.json` for launches that are already running.

Agents that waited on it then proceed the way they already do after any other failure.

### 4. Docs

Say which approved launches use admission, and that the rest start at once and wait as
ordinary WAITING agents:

- `docs/reference/macros/directive-launch.md`: the "In a typed launch plan (every
  agent-initiated launch approved through LaunchApproval ...)" paragraph.
- `docs/reference/macros/directive-syntax.md`: the "Agent-initiated launches" bullet
  under Typed launch units.
- `docs/reference/agents/agent-launches.md`: the "replans the stored prompt" sentence.
- `docs/reference/tui/agent-workflows.md`: Launch Approval.

The `/sase_run` skill already describes the ordinary behavior, so it needs no change. No
memory note describes this routing.

## Tests

- **The regression, through a real approval.** Request and approve a swarm whose members
  join `clan=research.{@1}`, whose third member declares the clan and waits on the first
  two, and whose fourth waits on the third. Stub only the spawn. Check that approval
  creates all four, that all four share one clan, that the last two keep their `%wait`,
  and that the resumed requester is not told the launch was "partial or uncertain".
- **Routing.** One case per table row, including a directive that comes from a macro,
  and each refused combination.
- **Early errors.** A wait cycle and a bad `target=` still fail the request, and
  checking them reserves no agent name.
- **Freezing.** Change the macro after the request: approval launches the reviewed
  version. A request without `launch_units` still launches.
- **Settlement.** A named agent that exits before it records a name releases its
  waiters. One that is still starting does not.
- **Existing tests.** Several assume that every approval has a typed plan.
  `test_one_agent_per_unit_still_uses_typed_admission` pins the bug, so reverse it. Give
  the tests that cover typed plans themselves a prompt that still needs one, in
  `test_launch_request_typed_plan.py`, `test_launch_request_staging.py`, and
  `test_launch_approval_queue_capacity.py`. The queue-capacity test should also keep
  proving that an ordinary approved launch preserves `%queue(capacity=...)`.

Finish with `sase tool run check`.

## Watch out for

`sase-1xx.7` is in progress and may change `launch_slots.py`. Start from current master,
and keep `test_count_is_the_number_of_agents_launched` passing.

## Not in this plan

- **Swarms that must stay on admission.** A swarm that also uses `%if`, `%proc`,
  `%dispatch`, or `%hold` still has problems 1, 2, and 4. Filed as `sase-1xy`.
- **`sase run` ignoring `%wait(proc=...)` and `%wait(unit=...)`** for Bryan's own
  launches. Filed as `sase-1xz`.
- **Today's `research.6o` swarm.** Bryan has already started an agent to finish it.

Leave the `^fix-agent-launched-research` task open. Bryan can close it after an
agent-launched swarm shows every member.
