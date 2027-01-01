---
tier: epic
title: Queue settings for one role, with %queue(role=...)
goal: 'One line such as %q(0.5x, role=worker) sets the capacity, priority and weight
  of every worker that a piece of work starts, in the session, in the epic it creates
  and in epics inside that epic, and never touches a planner that asks for the worker
  role.

  '
research:
- ref: research:202612/queue_role_kwarg/queue_role_kwarg__final.md
  why: Sets the given-not-borrowed role rule, the lookup order, the reach into swarms
    and nested epics, the display, and the eight risks to fix
decisions:
  typed_reach:
    ask: Should a capacity or weight typed for an epic also reach the coders started
      inside it?
    default: true
    why: It is your later choice, and those coders ignore it today.
    answer: true
  share_waits:
    ask: Should a typed share of 1x or less wait while the machine limit is below
      the agent's weight?
    default: false
    why: Every typed limit keeps working the way it does now.
    answer: false
  macros_note:
    ask: Add role= to the %queue row and rules in the macros memory note?
    memory:
    - macros.md
    default: false
    answer: true
phases:
- id: line
  title: The role line works in a session
  depends_on: []
  size: medium
  description: 'line: parse role= in sase-core, look it up for each turn between the
    prompt and the roles config, save it for every later turn, and obey it wherever
    a turn asks for units.'
- id: reach
  title: Swarms, edits and restarts keep the line
  depends_on:
  - line
  size: medium
  description: 'reach: copy role lines to every swarm member, keep them through queue
    edits, restarts, retries and hijacks, and make clearing a queued agent''s limit
    stick (sase-25u).'
- id: epics
  title: The line reaches epics and the approval panel
  depends_on:
  - line
  size: medium
  description: 'epics: write the line into every phase and lander prompt, add -q/--queue
    to sase bead work, keep it through recovery, and show it in the approval panel.'
- id: show
  title: Show the line in the Queue field
  depends_on:
  - line
  size: small
  description: 'show: add one worker-turns line to the Queue field, hide it while
    a turn borrows the role, and cover it with snapshots.'
proposed_by: bbugyi200.athena.sase-2a0.plan
proposed_with: claude/opus
parent_bead: sase-2a0
decided_by: reviewer
decided_via: tui
create_time: 2026-12-31 11:19:12
status: done
bead_id: sase-2a0.1
---

- **PROMPT:** [prompts/202612/queue_role_kwarg.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/queue_role_kwarg.md)
- **BEAD:** [sase-2a0.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2a0/sase-2a0.1.md)

# Plan: Queue settings for one role, with `%queue(role=...)`

Sponsoring bead: `sase-2a0`. This builds the solution recommended in
`research:202612/queue_role_kwarg/queue_role_kwarg__final.md`.

## Before you approve

This needs `sase-29t.1.2` (`%role`) and `sase-29t.1.3` (role requests). Both are still
in progress, and `sase-29t.1.4` edits the same panel. **Set the approval panel's Wait to
`bead=sase-29t.1.4`.** That phase waits for the other two, so it covers all three.

## What changes for you

Read the line as "when this work needs a worker, use these queue settings."

| You write                                  | You get                                                         |
| ------------------------------------------ | --------------------------------------------------------------- |
| `%q(6, role=worker) #plan`                 | The planner starts as usual. Its coder or its epic waits for 6. |
| `%q:10 %q(20, role=worker)`                | 10 for this launch, 20 for its workers                          |
| `%q(0.5x, p=20, role=worker)`              | Workers wait for half the machine and let others go first       |
| `%q(1.5x, role=worker)`                    | Workers may pass the machine's limit, like any typed limit      |
| `%q(20, role=worker) %q(p=5, role=worker)` | The two combine                                                 |
| `%q(20, role=worker) %q(30, role=worker)`  | Refused: the same value is set twice                            |
| `%q(role=worker)`                          | Refused: nothing to set. It points to `%role:worker`.           |
| `%q(20, role=wroker)`                      | Refused, with the project's roles listed                        |
| A role line on a `%proc`                   | Refused: a proc has no role                                     |

**A planner that asks for `worker` is not affected.** The line matches the role a turn
was given, never one it borrowed. The request still gets 4 units, the whole machine as
its limit, and normal priority.

### Changes to your requirements

These come from the report.

1. One line covers the session and its epic. There is no `scope=`.
2. It also reaches epics created inside that epic.
3. A request ignores the whole line, including its weight and priority.
4. It works for any role, and for capacity, priority and weight.
5. A role line before a swarm reaches every member.
6. A value typed at approval wins (decision `typed_reach`).

### Where the code changed the report's plan

1. **Automatic epic recovery would lose the line.** It reruns
   `sase bead work <epic> --yes-to-all` with no queue flags
   (`src/sase/bead/_recovery_submit_rearm.py`), so it drops `-c` and `-W` today too.
   Phase `epics` fixes all three.
2. **There is one place to apply the limit, not two.** The first turn, an in-process
   coder and a gate all start through `_try_claim_runner_slot`, which already looks up
   the role.
3. **An older core is already safe.** It refuses `role=` as an unknown keyword, so no
   extra support check is needed.

### Two limits to document

- An agent launched without a plan has the role `default`. There,
  `%q(20, role=worker) fix the typo` does nothing unless that session later gets a
  coder. Use `%q:20` instead.
- Where workers weigh 1, a coder keeps its planner's slot and never queues, so a limit
  can't affect it. The configured `0.75x` already works this way.

## Rules every phase follows

- **Lookup order,** for capacity, priority and weight separately. First match wins:
  1. an edit of the queued agent, or the approval panel
  2. a plain `%queue` in the turn's own prompt
  3. **the role line**
  4. `roles:` in config
  5. the default

  A turn with the same role as the turn before it still keeps that turn's weight.

- **Match role names exactly.** A `role=default` line never reaches another role.
- **Never store a looked-up value in the plain keys** (`queue_capacity`,
  `wait_priority`). Continuations copy those keys, so the value would leak to other
  roles.
- Shared rules go in `sase-core` (`decisions:rust-core-required`). Open it with
  `/sase_repo` and read its `AGENTS.md`. Declare both repos in the same turn. The host
  moves `sase-core-revision.txt`.
- No feature flag is needed. `role=` is refused today, so nothing old changes.
- Read `docs_writing.md` before editing docs. Each phase documents what it adds.
- Finish with `sase tool run check` in each changed repo (`decisions:guarded-recipes`,
  `decisions:check-full-is-explicit`).

## Phase `line`

**Check first.** Confirm that `sase-29t.1.2` and `sase-29t.1.3` have landed. If they
have not, wait with `/sase_monitor`. Do not build around them. Then test this case: a
planner is granted `worker`, the grant ends, and a coder starts. The planner's record
must again say `planner` with its old weight. If it says `worker`, the coder looks like
the same role and skips both the queue and the line, so fix that here.

### Parse it (`sase-core`)

- In `queue_directive.rs`, accept `role=` in the parenthesized form. Return the plain
  fields as today, plus one set of fields per role. The duplicate check runs per role.
- `format_queue_directive` can write a role line, with `role=` last.
- Carry the sets on the agent launch record in `agent_launch`. Refuse them on a `%proc`.
- Check the name against the launch project's roles with the check that `%role` uses.
- Add `role=` to the editor's keyword list, and complete it with the role names.
- Update the "Use capacity=, …" error texts and the Python side: `queue_directive.py`,
  `PromptDirectives` and `_directive_extract.py`.

### Look it up (`sase-core`)

- Add the step to `runner_capacity/role_weight.rs`. The answer gives capacity, priority
  and weight, and says where each came from, with a new source for the role line.
- Skip the step for a turn that has a `role_grant`. That covers a request granted in the
  turn and the queued next turn.
- Keep the line apart from `roles:`. A limit from `roles:` is capped at the machine's,
  and a typed one is not.

### Save it and use it

- Save the sets in `agent_meta.json`:

  ```json
  "queue_roles": { "worker": { "queue_capacity_multiplier": 0.5, "priority": 20 } }
  ```

- Every later turn of the session starts with the sets of the turn before it. A role
  line in its own prompt wins, value by value. The paths are
  `create_followup_artifacts`, a turn that attaches to the session (`build_agent_meta`),
  monitor and gate members, the monitor follow-up prefix (`queue_launch_prefix`), and a
  runner that restarts itself (`preserved_agent_metadata`).
- Use the capacity and priority in `_try_claim_runner_slot`. Treat them as typed values,
  so they never set `queue_capacity_from_role`. The line's priority beats the implied
  priority of an agent that holds others.
- A weight from the line may take its own claim, as a weight from `roles:` does.
- Add `queue_roles` to the scan records and the fleet rows, for phase `show`.

> [!decision] share_waits In `normalize_persisted_queue_capacity_with_multiplier`, stop
> raising a share of `1x` or less above the machine limit. A weight-4 worker with `0.5x`
> then stays queued while the machine is turned down to 2. This applies to every
> `%queue` line, not only role lines.

> [!decision] macros_note Add `role=` to the `%queue` row of `sase/memory/macros.md`,
> and say that each value may occur once per role. Then run `sase memory init`.

**Docs:** `directive-launch.md` (the `role=` form and the two limits) and
`runner-slots.md` (the lookup order).

### Tests that block release

1. A planner with `%q(0.5x, p=20, w=2, role=worker)` asks for `worker`. It gets 4 units,
   the machine's limit and normal priority, both at once and after waiting.
2. That planner's coder then queues with `0.5x`, priority 20 and weight 2.
3. The line survives a question, a monitor and a gate.

Also cover every row of the first table, each lookup step per value, and `1.5x` passing
the machine limit.

## Phase `reach`

Build one helper that takes the role lines out of a text and one that adds them back.
Every item below uses them.

- **Swarms.** Copy the role lines before a swarm to each of its members, and copy
  nothing else. Do it for all three expansions in `src/sase/agent/macro_swarm.py`
  (alone, embedded, and several in one prompt) and for Bob tasks in
  `src/sase/bead/work_sase_swarm.py`. Each member gets a line once, even when swarms
  nest. If a member sets the same value for the same role, the launch is refused, as for
  any value set twice.
- **Prompt edits.** `set_prompt_queue`, `set_prompt_wait_and_queue` and
  `set_prompt_queue_capacity` rewrite every `%queue` line today. Rewrite only the plain
  ones and keep role lines. In the edit of a queued agent (`w`), also stop a capacity
  change from dropping a typed priority: `%q:10 %q(p=5)` set to 3 loses `p=5` today.
- **An edited worker.** The edit panel opens with the value from the line. Saving a new
  one changes only this agent. Its later turns still follow the line.
- **Restarts, retries, edited relaunches and hijacks.** A coder's own prompt has no
  line. Wherever `relaunch_queue_weight_role_env` hands on the role, hand on the saved
  lines too, unless the prompt already has them. The prompt you type to continue a
  hijacked agent refuses `%queue` limits today, and refuses role lines too.
- **Clearing a limit (`sase-25u`).** In `marker_runner_condition_state`, a saved
  `queue_capacity_explicit: false` is an edit and wins over the launch's value. A
  missing key still means nobody edited it. After a clear, neither the prompt's limit
  nor the line comes back. The role's configured limit still applies. A marker written
  by a poll must not look like a clear. Close `sase-25u` when this lands.

**Tests that block release**

1. A role line before `#research_swarm(plan=true)`, and one in a Bob task, both reach
   the planner's coder. A plain `%q:7` there still reaches only the first member.
2. The line survives a restart, a retry, a hijack, and a `w` edit of a planner and of a
   worker.
3. A cleared limit stays cleared after two polls, for a typed limit and for a line.

## Phase `epics`

- **Write the line into every phase and lander prompt** (`work_prompt.py`). Each turn
  then checks its own role: small phases and the lander use it at once, and a large
  phase only when it codes. Later coders and nested epics get it the same way.
- **`sase bead work -q/--queue SPEC`.** SPEC is the text inside the parentheses, as in
  `-q '0.5x, role=worker'`. It can repeat. Without `role=`, refuse it and point to `-c`
  and `-W`. Refuse it for task beads, as those flags are. Check the role name before any
  bead is reserved. Print one summary line per role, use a weight from the line when the
  summary reports a raised limit, and add `queue_roles` to `--json`. Read `cli_rules.md`
  first.
- **Take the lines from the planner's live record** when its epic is approved, by hand
  or by `%auto`. Pass them as `-q`, so the saved launch command and every printed resume
  command have them. That includes the fallback commands that are rebuilt from the plan
  file alone.
- **Recovery.** Take `-c`, `-W` and `-q` from the saved launch command of the turn that
  created the epic. If it can't be read, take the lines from the epic's newest agent. If
  neither works, log it and go on.
- **Approval panel.** With a line, the Capacity and Weight rows show its values as the
  defaults and name the source: `Default · 0.5x = 16 units (role line)`. This holds for
  a tale and for an epic. Without a line, the panel looks exactly as it does today.

> [!decision] typed_reach When `sase bead work` gets `-c` or `-W`, also write that value
> into the `worker` line of every prompt, over the line's own value. The panel uses the
> same flags, so both act alike. The line's other values stay.

> [!decision] typed_reach = no Write `-c` and `-W` only as plain values. Coders started
> inside the epic keep the line, or the configured limit when there is none.

**Docs:** `bead-work.md`, including that `-W` now covers the coders of large phases if
`typed_reach` is on.

**Tests that block release**

1. In one epic, a small phase and the lander use the line. A large phase uses it only
   when it codes. An epic created by a phase uses it too.
2. The saved command, the printed resume command and a recovery run all keep the line.
3. `-c 12` over a line with `0.5x, p=20`: phases get 12, and a nested coder gets 12 with
   priority 20. Cover the other branch if you chose it.

## Phase `show`

Read `ace.md` and `tui.md` first. The rows need no new file reads.

| Agent                                  | `Queue:` field                                                      |
| -------------------------------------- | ------------------------------------------------------------------- |
| Planner with a line                    | extra line: `worker turns: own limit 16 = 0.5x of 32 · priority 20` |
| The same planner while it borrows      | no `worker turns:` line                                             |
| Queued or running coder using the line | `own limit 16 = 0.5x of 32`, as for a typed limit                   |
| Agent with no line                     | exactly as today                                                    |

- The planner's line confirms the setting before any worker exists. It also shows on a
  plain agent, which makes the first limit above easy to spot.
- List only the values that were set. Use the role's own name for other roles. Leave the
  line out once the session is finished.
- A session's main row follows its current turn. Rows from another machine show the line
  when that machine sends the field.
- Add no badge, status or notification. Add the line to the Queue field section of
  `runner-slots.md`.

**Tests:** one PNG snapshot each for the planner, the borrowing planner and the queued
coder, plus a narrow terminal. Snapshots of agents without a line must not change.

## Landing

1. Run the first table against real launches with `--dry-run` or previews where they
   exist, and in one real session: a planner with a role line whose coder then queues
   under it.
2. Read back the changed docs against the real commands.
3. Before closing this epic, record the return:

   ```bash
   sase bead return sase-2a0 -o done \
     -s "%queue takes role=, so one line sets the queue values of a session's and its epic's workers" \
     -v "Launch %q(0.5x, role=worker) #plan, check the worker turns line on the Agents tab, then approve and watch the coder's own limit" \
     -e <plan ref or commit URL> \
     -e research:202612/queue_role_kwarg/queue_role_kwarg__final.md
   ```

   Then close `sase-2a0`.

## Left out on purpose

- **Carrying plain limits to later turns** (`sase-11g`). A fix there must stop when the
  role changes. Otherwise a planner's `1.5x` would let its whole epic pass the machine's
  limit.
- **`scope=`, an `r=` alias, several roles in one line, and priority in `roles:`.** None
  is needed yet.
- **Making a coder queue again when its weight did not change.** Role settings don't do
  this either. Change both together or neither.
