---
tier: epic
title: Canceling a bead stops its agents
goal: "When a person cancels a bead, in SASE or by canceling its Obsidian task, every
  agent launched for that bead stops with its unfinished work saved, nothing new starts
  for it, and both SASE and Obsidian show what happened.

  "
decisions:
  merge_stops_agent:
    ask: Should merging a task into another task stop the merged task's agent?
    default: true
    why: Otherwise two agents can end up doing the same work.
    answer: true
  project_stops_agents:
    ask: Should canceling a project stop the agents on all of its open tasks?
    default: true
    why: Bob already cancels each of those tasks along with the project.
    answer: true
  superseded_stops_agents:
    ask: Should closing a bead as superseded stop its agents too?
    default: false
    why: Superseded usually means the work moved, so its agents may still be useful.
    answer: false
  decision_record:
    ask:
      Add a decision record for this rule and mark live-bead-not-snapshot partly
      superseded?
    default: false
    memory:
      - decisions
    answer: true
  beads_note:
    ask: Add to sase_beads.md that a person's cancel stops the bead's agents?
    default: false
    memory:
      - sase_beads.md
    answer: true
phases:
  - id: facts
    title: Know which agents a cancel covers
    depends_on: []
    size: medium
    description:
      "facts: record the launch bead on every agent, store the keep-agents choice on the
      close event, and add the sase-core rule that names the agents a cancel stops."
  - id: guard
    title: Start nothing new for a canceled bead
    depends_on:
      - facts
    size: medium
    description:
      "guard: ask the core rule before every automatic start, behind a config field that
      stays off until the stop is wired up."
  - id: stop
    title: Stop the agents and save their work
    depends_on:
      - facts
      - guard
    size: large
    description:
      "stop: build the engine that stops each covered agent according to its state,
      saves unfinished work, proves the process is dead and repeats until nothing is
      left."
  - id: wire
    title: Connect every way to cancel a bead
    depends_on:
      - stop
    size: medium
    description:
      "wire: call the engine from the CLI and the TUI, add the 10-second job, the
      replies, --keep-agents, notifications and docs, then turn the rule on."
  - id: bob
    title: Cancel the bead when its Obsidian task is canceled
    depends_on:
      - wire
    size: medium
    description:
      "bob: in sase-bob, close the bead once a canceled task stays canceled across a
      vault sync, and mark the agent note Dropped only when no agent is left."
  - id: show
    title: Show the stop in Obsidian
    depends_on:
      - bob
    size: medium
    description:
      'show: in bob-plugins, add the "Also stops" line to the cancel step, the stopping
      chip, and the merge and project previews.'
proposed_by: bbugyi200.athena.research.sase-249.plan
proposed_with: claude/opus
parent_bead: sase-249
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-23 19:13:50
status: wip
---

- **PROMPT:**
  [prompts/202612/canceled_bead_stops_agents.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/canceled_bead_stops_agents.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                             | Why                                                                                      |
| ------------ | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| derives-from | [research:202612/canceled_task_stops_agents/canceled_task_stops_agents__final.md][1] | Its recommended design, requirement changes and open questions are this plan's baseline. |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/canceled_task_stops_agents/canceled_task_stops_agents__final.md

<!-- sase:links:end -->

# Plan: Canceling a bead stops its agents

This plan delivers `sase-249`. It follows the lead report
`research:202612/canceled_task_stops_agents/canceled_task_stops_agents__final.md`
(snapshot `file:explicit:1263368c26df3445ebe62a22`).

## The rule

> When a person cancels a bead, every agent launched for that bead stops, and nothing
> new starts for it.

Obsidian only turns a canceled task into a canceled bead. SASE does the stopping, so a
cancel from the terminal or the Agents app works the same way.

The canceled bead is the only stop order. It is closed first and the agents are stopped
second, so any later check can finish a stop that crashed halfway. There is no separate
record of what to stop.

### What changes from the original request

| You asked for                       | This plan does                                                                                                      | Why                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Canceling the task cancels the bead | Yes, once the task is still canceled after a later vault sync                                                       | The status keys pass through `[-]` on the way to other states                    |
| Canceling the bead kills its agents | Only when a person cancels it, in SASE or through Bob                                                               | Agents close beads as canceled all the time, and that must not stop other agents |
| Kill                                | Stop, but an agent that is already finishing may finish                                                             | Interrupting a commit can leave repositories half updated                        |
| The corresponding agents            | Everything launched for the bead: swarm members, later turns, monitors, gates, waiting agents and child-epic agents | Anything left over would carry on or start the next turn                         |
| _Added_                             | Unfinished work is saved before its workspace is released                                                           | A mistaken cancel should cost time, not work                                     |
| _Added_                             | A canceled bead blocks every automatic start                                                                        | Otherwise the work comes back                                                    |
| _Added_                             | The task's child epic is canceled with it                                                                           | SASE refuses to close a bead that has open children                              |

Unchanged: marking a task done lets its agent finish. Removing `#agent` during a run
does nothing. A task that moved or can't be found is never treated as canceled.
Canceling a bead in SASE never edits the Obsidian task.

### Governing decisions

- `decisions:rust-core-required`: the rule that picks the agents lives in `sase-core`.
- `decisions:live-bead-not-snapshot`: an agent normally reads a cancel before it
  finishes. For a person's cancel, stopping the agent replaces that.
- `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`: finishing turns are left to the
  host, and only their handoffs are refused.
- `decisions:gates-never-block`: a waiting gate is canceled through its own API.

### What the code check added to the report

- The TUI closes beads through its own code, not the CLI handler, so both need the call.
- "Cancel but keep the agents" must be saved on the close event. Otherwise the repeating
  job would stop them ten seconds later.
- A child epic can be created just after its sponsor was canceled. The rule therefore
  covers a canceled bead's descendants, not only beads the close itself swept.
- An agent that takes a task through `sase bob claim` was not launched for that bead,
  but its card belongs to the task. The claim records the bead, so canceling stops it
  too.

## Phase `facts`

Repositories: `sase-core`, then `sase`.

**In `sase`,** write two new fields to `agent_meta.json`:

- `launch_bead_id`: the bead this agent was launched for. It is separate from `bead_id`,
  which means "assigned to this bead" and drives claims and reminders.
- `launch_bead_close_event`: the ID of that bead's latest close event at launch, if any.
  A deliberate launch on an already canceled bead is then left alone.

Set them through a launch environment variable in `src/sase/bead/work_env.py`: every
member of a research swarm (today only the bound member knows the bead), direct task
workers, phase agents (their phase bead) and land agents (the epic bead). Pass them on
to every later turn of the same session: in-process and spawned follow-ups, monitor and
gate members, retries, restarts and recovery successors. Agents that an agent launches
for other work must not inherit them.

**In `sase-core`:**

- Expose both fields in the agent scan wire and its index, so agents can be found by
  launch bead.
- Add an optional `keep_agents` flag to the close event. Stores without it must read as
  before, and older readers must still load a store that has it.
- Add one pure rule, with a Python binding, that takes bead facts and agent facts and
  returns a verdict for each agent: stop, let finish, leave alone (with the reason), or
  not covered.

The rule treats a bead as canceled by a person when all of these hold:

- It, or one of its ancestors, is closed as `canceled`.
- That close event's origin is `human` or `bridge`. An event with no recorded origin
  does not count.
- The close does not carry `keep_agents`.
- The close event is newer than the agent's launch, compared by event ID and never by
  clock.

> [!decision] superseded_stops_agents
>
> A person's `superseded` close counts the same as `canceled`.

Agents that were already running when this ships have no `launch_bead_id`. Match them by
the clan and clan generation of a member whose `bead_id` is the canceled bead. Hijacked
agents are always left alone.

Move `sase-core-revision.txt` past the `sase-core` commit.

**Tests:** every swarm member and later turn carries the launch bead. The rule covers
each origin, a reopened bead, a launch after the cancel, `keep_agents`, a canceled
ancestor, the clan fallback, a hijacked agent, and an unrelated agent with a similar
name.

## Phase `guard`

Repository: `sase`.

Add the config field `bead.cancel.stops_agents`. It is a permanent setting, not a
feature flag. It starts as `false` so that no half-built behavior reaches Bryan; `wire`
turns it on.

Add one helper that answers "was this agent's launch bead canceled by a person?" and
call it before each automatic start:

| Start                                     | Where to check                                                                                        |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Spawned agents                            | Beside the hijack check in `src/sase/agent/launch_spawn.py`                                           |
| Follow-up launches                        | `src/sase/turns/followup_launch.py`, `src/sase/monitor/followup.py`, `src/sase/gate_turn/followup.py` |
| Staged handoffs and in-process successors | The places that call `src/sase/agent/hijack/runner_boundaries.py`                                     |
| Retries                                   | `src/sase/axe/run_agent_exec_retry.py`, `src/sase/axe/run_agent_retry_spawn.py`                       |
| Released waits and queued launches        | The runner's step from waiting to running, and launch admission                                       |
| Recovery                                  | Auto-restart, escalation recovery, `epic_rearm` and `epic_liveness`                                   |
| Epic launches                             | Before a child epic is created under a canceled sponsor                                               |
| The extra "read this change" turn         | `src/sase/finalizers/bead_change_recovery.py`                                                         |

This table lists the starts found while planning. First search for any other caller that
can start a turn, and record the full list on the phase bead.

- A refused start ends as canceled, with the bead named in the reason. It must not look
  like a failure, and must not trigger a retry, an escalation or a fallback workspace.
- If the bead store can't be read, allow the start. The repeating job will catch it.
- A launch that a person makes on purpose after the cancel is allowed.
- Waits on a bead still release when it closes. A waiting agent is refused because its
  own launch bead was canceled, so unrelated waiters behave as they do today.

**Tests:** one per row, plus an unreadable store and the setting turned off. Canceling
an epic wakes none of its waiting agents.

## Phase `stop`

Repository: `sase`.

Build one entry point that takes a project and bead IDs and returns a typed result. It
gathers the agents, asks the core rule, acts, and looks again until nothing is left to
stop. Only one pass may run per bead at a time, and running it twice must be harmless.

| The agent is…        | Do this                                                                     | Reuse                                                         |
| -------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Waiting or queued    | Cancel the launch                                                           | The kill path for waiting agents                              |
| Waiting on a gate    | Cancel the gate. If an answer is already being carried out, let that finish | `cancel_gate_turn`                                            |
| Waiting on a monitor | Stop that exact monitor and skip its follow-up                              | `stop_exact_monitor`                                          |
| Launching an epic    | Let the launch finish, then stop the epic's agents and close its beads      | The epic-launch check in `src/sase/bead/changes/interrupt.py` |
| Working              | Save its changes, stop it, confirm it is dead, release the workspace        | `request_user_kill`, the hijack snapshot code                 |
| Finishing            | Leave it alone. `guard` stops anything after it                             | The finishing check in `sase-core`'s hijack rules             |

These points decide whether it is reliable:

- **Exact targets.** Act on the artifacts directory and process identity from the rule,
  never on an agent name, which may have been reused.
- **Finishing race.** Check again right before the signal, under the lock hijack uses,
  so an agent that has just begun to commit is not interrupted.
- **Saved work.** Snapshot every changed repository the agent opened, including linked
  and sidecar checkouts. Snapshot again after the process dies if files changed in
  between. If saving fails, still stop the agent, but keep its workspace.
- **Honest results.** "Stopped" means the process is proven dead. Survivors are reported
  as still running and keep their workspace.
- **Late child epics.** Beads created under a canceled sponsor are closed as canceled,
  marked as SASE's own bookkeeping.
- **Reopened beads.** Ask the rule again before each agent. If the bead was reopened,
  stop there.

The result lists the agents stopped, left to finish, left alone and still running, with
the snapshots taken and any commits that landed. `wire` and `bob` both use it. It also
needs a cheap read-only form that says whether anything is left.

**Tests:** one per state, plus a commit that starts during the stop, a failed snapshot,
a process that survives, a crash after each step followed by a second pass, a reused
agent name, a reopened bead, and an eight-member swarm.

## Phase `wire`

Repository: `sase`.

**Closing a bead.** Call the engine after the close is saved, from `sase bead close`,
from `sase bead update` when it closes a bead, and from the TUI's bead close. Stop
agents in parallel and cap how long the command waits; the job finishes the rest. Closes
made through gates need no call, because the job sees them within seconds.

```text
$ sase bead close sase-249 -R canceled -r "Not needed"
✓ Closed   sase-249 — Canceling an Obsidian task…
  Stopped 7 agents. sase-249--code was already finishing, so it was left to finish.
```

- This replaces the "Its agent will see this after its next sase command" line for these
  closes. Name agents that were left alone and say why. Say so when some are still
  stopping or run on another machine.
- `-k/--keep-agents` closes the bead and keeps its agents. The TUI's close dialog gets
  the same choice, and shows how many agents would stop.

**The repeating job.** Add a job to the 10-second `waits` routine on every machine. It
covers crashes, races, gate closes and agents on other machines. Use the same trigger as
`bead_claim_checks`, with a quiet limit of at most 60 seconds, and make sure a close and
a bead sync both fire it. A pass with nothing to do must not load whole bead stores. On
its first run it notes where each store stands, so beads canceled before this shipped
stop nobody.

**Notifications.** Send one only when something needs Bryan: an agent that would not
stop, or work that could not be saved. Repeated passes must not repeat it.

**Turn it on.** Set `bead.cancel.stops_agents` to `true` in
`src/sase/default_config.yml` and its schema. Update the docs on closing beads, agent
sessions, the `waits` routine, notification types and the config reference.

> [!decision] decision_record
>
> Add the record to the decisions web. Mark `live-bead-not-snapshot` superseded in part,
> for a person's cancel only, and note that it also reverses `sase-23l`'s choice to
> leave a canceled bead's monitor running. Then run `sase memory init`.

> [!decision] beads_note
>
> Add one bullet to the "Closing" section of `sase/memory/sase_beads.md` that covers the
> rule and `--keep-agents`. Then run `sase memory init`.

**Tests:** CLI and TUI closes, an agent's own cancel stopping nobody, `--keep-agents`
holding across job passes, a crash between the close and the stop, a cancel that arrives
by bead sync, the first-run cutoff, and one notification per problem. Refresh any TUI
snapshots that change.

## Phase `bob`

Repository: `sase-bob`.

1. **Read the task each minute** for every unfinished request, through the agent note's
   `task:` link, which Bob updates when a task moves. A task that is missing, moved or
   unreadable is not canceled.
2. **Wait for the cancel to settle.** The task must still be `[-]` after a vault sync
   that finished at least 60 seconds after the first sighting. Save the first sighting
   in the ledger, clear it if the task reopens, and take the sync time from
   `last_success_at` in `bob vault-sync status --json`. If that can't be read, keep
   waiting. Launch nothing while waiting. Use the same rule before launch, where one
   `[-]` drops the request today.
3. **Close the bead and its child epic** with a forced `canceled` close inside
   `bead_event_origin("bridge")`. Scheduler jobs otherwise hand down `host`, and the
   cancel would not count as a person's.
4. **Use the fixed reason "task canceled in Bob".** Never copy Cancel Log text, because
   the bead store is public.
5. **Mark the note Dropped only when SASE says nothing is left.** Until then the request
   stays open, so a crash resumes here. The reason reads `task canceled`, or
   `1 commit landed` when work landed first.
6. **Fix three outcomes** that would show a red Failed card after a cancel: a killed
   agent, a canceled research swarm and a canceled child epic.
7. **Record claims.** `sase bob claim` sets the claiming agent's launch bead through a
   small helper in `sase`.

If the installed SASE lacks the stop, the bridge keeps today's behavior. Otherwise it
would call work canceled while agents keep running.

> [!decision] merge_stops_agent = no
>
> Skip tasks whose relations say `merged into`, and leave their agents running.

> [!decision] project_stops_agents = no
>
> Skip tasks that were canceled along with their project, and leave their agents
> running.

**Tests:** a pass through `[-]` that a sync catches, two sightings of the same stale
copy, a reopen before and after the cancel settles, a crash at each step, a canceled
swarm, a canceled child epic, a commit that landed first, `[x]` stopping nothing, and an
older SASE. Update `docs/dispatch.md`.

## Phase `show`

Repository: `gh:bobs-org/bob-plugins`. Edit the `src/` fragments and rebuild. This phase
writes no new vault fields.

**The cancel step** in `bob-navigation-hotkeys` gains one line when the task has an
unfinished dispatched agent. That step already asks for Enter or Esc, so it needs no new
dialog.

```text
Cancel task
  Also stops 🤖 sase-249 · running 12m

  Reason (optional)
                        ↵ Cancel task    esc Keep open
```

**The chip** in `bob-ledger-tools` shows `◌ stopping` on a canceled line while its agent
note is unfinished. Closed lines show no chip today, which is why a canceled task looks
settled while its agents run on. The chip appears at once and goes away when the note
says Dropped. Work it out from the line and the note, in both the editor and Reading
view. A finished note, a manual bind and an `[x]` line still show nothing.

**The Agent Card** reads `⊘ Dropped · task canceled` or `⊘ Dropped · 1 commit landed`.

> [!decision] merge_stops_agent
>
> The merge preview says which agent the merge will stop.

> [!decision] project_stops_agents
>
> The project cancel step shows how many agents it will stop.

**Tests:** each line and chip state, including several tasks at once and an unreadable
note. Follow the repository's own rules for building and running `bob plugins sync`.

## Not in this epic

- **Stop now** on the Agent Card, for when the wait after an Obsidian cancel is too
  long. Until then, canceling the bead in SASE is the fast way.
- **Drop on a running agent,** to stop the run but keep the task open. It can reuse all
  of this.

## Landing

Check the whole chain, not only the phases:

- Canceling a research swarm's bead stops every member, not just the planner.
- Canceling a bead with a child epic stops its phase and land agents, and wakes none of
  the waiting ones.
- An agent that cancels a bead stops nobody.
- A finishing agent completes its commit, and nothing starts after it.
- A crash between the close and the stop repairs itself.
- An agent on another machine stops after that machine syncs its beads.
- No surviving process is ever reported as stopped.

Agents must not install SASE globally (`decisions:global-install-is-human-only`). Tell
Bryan that the Obsidian half starts working once `sase` and `sase-bob` are updated on
the machines that run agents.

Before closing this epic, record the return on the sponsoring bead:

```bash
sase bead return sase-249 -o done \
  -s "Canceling a task or bead now stops every agent launched for it" \
  -v "Cancel a running #agent task in Obsidian: its chip shows stopping, then the Agent Card reads Dropped and sase agent list no longer shows its agents" \
  -e <this plan's ref or URL> \
  -e research:202612/canceled_task_stops_agents/canceled_task_stops_agents__final.md
```

Closing the epic does not replace that return.
