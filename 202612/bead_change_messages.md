---
tier: epic
title: Talk to a running agent through its bead
goal: "When someone changes a bead, the agent working on it finds out at its next sase
  command, must read the change before it can finish, and can have its running monitor
  stopped on request so it starts again with the note.

  "
decisions:
  obsidian_interrupt:
    ask: How should you interrupt a monitor from Obsidian?
    choices:
      card_button:
        Nothing in this epic; a later bead-card button runs `sase bead note -i`
      text_marker:
        Also treat a new note whose first line is `INTERRUPT:` as an interrupt
    default: card_button
    why: Pasted or synced text should not be able to kill a process.
    answer: card_button
  enforcement:
    ask:
      What should happen at first when an agent still ignores a change after its one
      retry?
    choices:
      observe: Log it and let the run finish; you turn on failing after a week of logs
      enforce: Fail the run, hold its work and keep the bead open from day one
    default: observe
    why: A wrong failure holds good work, and nobody has measured false alarms yet.
    answer: observe
  other_agents:
    ask: Must an agent also read notes that other agents leave on its bead?
    default: true
    why: They are rare and often report breakage in the same work.
    answer: true
  cancel_stops_monitor:
    ask: Should canceling a bead also stop its agent's running monitor?
    default: false
    why: The reminder already says CANCELED, and Hijack stops agents today.
    answer: false
  decision_record:
    ask:
      Add a decision record that a running agent follows its live bead, not the launch
      snapshot?
    memory:
      - decisions
    default: false
    answer: true
phases:
  - id: events
    title: Record who made each change and work out what is unread
    size: medium
    depends_on: []
    description:
      "events: in sase-core, add an optional origin to bead events and return the
      unread, must-read changes for a set of seen event IDs."
  - id: ledger
    title: Store what each agent session has seen
    size: medium
    depends_on: []
    description:
      "ledger: in sase-core, add the per-bead signal file and per-session record with
      locked, atomic updates and pruning."
  - id: wiring
    title: Track changes and reads in every bead command
    size: medium
    depends_on:
      - events
      - ledger
    description:
      "wiring: stamp origins, publish signals, seed and inherit session records, record
      reads, and show what changed in sase bead read."
  - id: reminder
    title: Remind the agent at its next sase command
    size: medium
    depends_on:
      - wiring
    description:
      "reminder: print the change notice after any sase command, in monitor follow-ups,
      and teach it in the worker prompts."
  - id: gates
    title: Refuse to finish while changes are unread
    size: medium
    depends_on:
      - wiring
    description:
      "gates: refuse close, declare, monitor and plan commands until changes are read,
      and stop prepared completions from skipping them."
  - id: status
    title: Tell the author whether the change was seen
    size: medium
    depends_on:
      - reminder
    description:
      "status: make edit replies say what happens next and show Saved, Shown, Read or
      Too late on the bead in the CLI and TUI."
  - id: recovery
    title: Give an agent one retry, then log or fail the run
    size: medium
    depends_on:
      - gates
    description:
      "recovery: add the single bead-change recovery turn, the finishing cutoff, and the
      observe and enforce outcomes."
  - id: hook
    title: Remind Claude agents after any tool call
    size: small
    depends_on:
      - reminder
    description:
      "hook: add a PostToolUse hook that shows the same notice to root Claude agents
      between sase commands."
  - id: interrupt
    title: Stop a monitor and restart its agent with the note
    size: medium
    depends_on:
      - reminder
      - recovery
    description:
      "interrupt: add sase bead note -i, a durable interrupt request, a confirmed kill,
      and exactly one follow-up."
  - id: interrupt_tui
    title: Interrupt from the Add note dialog
    size: small
    depends_on:
      - status
      - interrupt
    description:
      "interrupt_tui: add the stop-the-monitor checkbox and the INTERRUPTED label to the
      TUI."
  - id: prove
    title: Prove the whole flow and document it
    size: medium
    depends_on:
      - hook
      - interrupt_tui
    description:
      "prove: run the end-to-end and race tests against real processes, check the
      reminder's cost, and update the docs."
proposed_by: bbugyi200.athena.research.sase-23i.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 19:12:32
status: wip
---

- **PROMPT:**
  [prompts/202612/bead_change_messages.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bead_change_messages.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                                       | Why                                                                                                  |
| ------------ | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/talking_to_running_agents_through_beads/talking_to_running_agents_through_beads__final.md][1] | The lead report sets the reminder, read tracking, enforcement and interrupt design this epic builds. |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/talking_to_running_agents_through_beads/talking_to_running_agents_through_beads__final.md

<!-- sase:links:end -->

# Talk to a running agent through its bead

Add a note to a bead and the agent working on it sees a notice after its next `sase`
command. It has to read the change before it can close the bead or finish. If it is
waiting on a monitor and you don't want to wait, `sase bead note -i` stops the monitor
and starts the agent again with your note.

```text
$ sase bead note sase-23i "Keep the existing JSON shape."
Noted on sase-23i. Its agent is waiting on a monitor (just check, 8m so far)
and will see this when the check finishes.
To stop the check now, add -i to a note.

$ sase bead note -i sase-23i "Stop. Use tests/fixtures/new."
Noted on sase-23i. Stopped just check after 8m 14s.
The agent is starting again with your note.
```

The agent sees this on stderr, after the command's own output:

```text
◈ BEAD CHANGED · sase-23i · 2 unread changes
  + note from the user       18:12
  ~ description edited       18:14
  Read them before you continue:
    sase bead read sase-23i -r "Review bead changes"
```

This plan builds the solution in the `research.sase-23i.final` report, including its
changes to the original requirements. Editing the task in Obsidian still won't reach the
agent when this lands. That is the separate vault task
`^bob-task-changes-trigger-bead-changes`, which is blocked on this one.

## What I checked, and where this plan differs from the report

The report's main claims hold in the code: old readers keep a new event field through a
merge (`conflict_resolver_raw_events.py` restores the raw lines), event IDs change only
when a bead itself is renumbered, `sase monitor stop` records its follow-up as
`suppressed`, and prepared completions can commit with no agent.

This plan differs in these places:

- **Eleven smaller phases instead of five.** The report sized four phases `large`, and
  each of those would need its own plan and review. The contracts below are specific
  enough to build from directly.
- **A stopped monitor can leave a child process running.** `SupervisorTermination` in
  `monitor/supervise_proc.py` force-kills the process group only while the group's
  leader is alive. If the leader exits and a child ignores the signal, the child
  survives and the monitor still reads as stopped. `interrupt` has to close this gap.
- **`observe` still refuses and retries.** Only the final failure is held back. Refusals
  and the retry are cheap, and reading the bead always clears them.
- **Turns that hand off are not failed.** If a change arrives after an agent has staged
  a monitor or plan, the next turn in the session inherits it as unread.
- **JSON reads count, but not silently.** A status poll through `jq` would otherwise
  clear a change nobody saw, so a JSON read that clears changes also lists them on
  stderr.
- **Notes on an epic reach only the agent assigned to the epic bead,** usually its land
  agent. Phase agents follow their own phase beads.

## Shared rules

Every phase follows these. They come from `decisions:rust-core-required`,
`decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion`,
`decisions:single-turn-agents` and `decisions:helpers-return-roots-declare`.

**What must be read.** Compare sets of event IDs, never timestamps. Unread means the
must-read events on the bead, minus those this session has seen, minus its own.

| Must be read                                          | Never notifies                                     |
| ----------------------------------------------------- | -------------------------------------------------- |
| Note added, edited or removed                         | Links, references, dependencies                    |
| Title, description, design, or task-type field edited | Assignee, claim, size, model, tier, ready marks    |
| Closed, canceled or reopened by someone else          | +1s, snoozes, returns, anything with origin `host` |

> [!decision] other_agents = yes
>
> Events from other agents follow the same table.

> [!decision] other_agents = no
>
> Events with origin `agent` never notify, whoever wrote them.

**Origin.** Each new event records `human`, `agent`, `bridge` or `host`. Events without
one count as `agent` when the actor is a valid agent name and `human` otherwise. Resolve
it in this order: an explicit scope, then an agent identity, then `human`. Do not infer
`host` from `SASE_SERVICE_PROC`: agents launched by the scheduler inherit it.

**Session.** Key records on the durable agent session plus the bead ID. Do not key on
`SASE_AGENT_ROOT_TIMESTAMP`, which `run_agent_exec.py` sets for each run. The bead is
whatever `resolve_assigned_bead_id()` returns.

**Failure of the tracking itself never hurts a run.** If the store, signal or record
can't be read, log it and carry on. Only a change SASE has confirmed as unread may
refuse a command, use the retry or fail a run.

**Privacy.** Signals, records, notices and logs hold event IDs, kinds, origins, actors
and times. They never hold note or field text. The text appears only in the audited
read, quoted as data.

**People.** A person at a terminal, a monitored command, a process inside
`sase tool run`, and a background job never see the notice.

## 1. Origins and unread changes (`events`, sase-core)

1. Add `origin: Option<BeadEventOriginWire>` to `BeadEventRecordWire` in
   `bead/events/wire.rs`, omitted when absent. Keep `BEAD_EVENT_SCHEMA_VERSION` at 1 and
   leave the origin out of `mint_bead_event_id`, so existing IDs don't change.
2. Every mutation already goes through `MutationView::stage_event`. Carry the origin on
   the view and stamp it there. Give each mutating binding, including
   `bead_cli_execute`, an optional `origin` argument that defaults to absent.
3. Add a `bead/changes/` module that classifies events by the table above and returns
   the unread changes for `(beads_dir, bead_id, seen_ids, session_members)`. Each change
   carries its event ID, kind, field names, origin, actor and time. Match the session's
   own events with the member matching already in `touch_member_query.rs`. Take the
   `other_agents` answer as an input rather than fixing it in core.
4. Read through the same single-bead path `bead_history` uses, so the check does not
   parse the whole store.

Test each table row, a bead closed by its own agent, an event merged in late with an old
timestamp, events with no origin, and a round trip showing that `origin` survives a
merge by a reader that doesn't know the field.

## 2. Session records and signals (`ledger`, sase-core)

Add a separate `bead/change_ledger/` module so this can be built alongside `events`. All
files live under `~/.sase/bead_changes/`, and Python passes the root in.

- **Signal, one per bead:** the last 50 must-read events, without text. Any local write
  or sync appends to it.
- **Session record, one per session and bead:** the starting event IDs, the IDs shown,
  read and written by the session, the finishing cutoff, and a time for each step.
- Update both under a file lock with an atomic replace. Repeated and out-of-order
  updates must give the same result. A damaged file counts as missing.
- Keep the format simple enough for a standard-library Python script to compare the two
  files. The `reminder` and `hook` phases depend on that.
- Prune signals and records untouched for 30 days.

Test two processes writing at once, a crash between write and rename, a damaged file,
and pruning that leaves live records alone.

## 3. Wire tracking into bead commands (`wiring`)

Move `sase-core-revision.txt` past both core commits first. Put the new code in
`src/sase/bead/changes/`.

1. **Origins.** Resolve the origin once and pass it from `core/bead_mutation_facade.py`
   and the fast path in `main/bead_fast_path.py`. Mark finalizers, scheduled jobs,
   claims, link upkeep, sync repair and migrations as `host` with an explicit scope. A
   gate action that applies a person's answer stays `human`. Offer the same scope to
   plugins so sase-bob can use `bridge` later.
2. **Signals.** Publish after the write has been committed and its push attempted.
   Publish again after a sync brings in new events, next to
   `_refresh_touch_index_after_sync`, for beads that have a live session record.
3. **Starting point.** Create the record when the runner builds the first prompt. Later
   turns in the session reuse it.
4. **Reads.** A full or JSON `sase bead read` counts, and only for the events in the
   snapshot it rendered. Record it after the output is written, and not at all if the
   write failed. Leave the existing audit row where it is. `compact` does not count.
5. **Stale clones.** If the signal names an event the local clone lacks, refresh first,
   for at most 30 seconds. If it is still missing, say so and leave it unread.
6. **Display.** Put **Changed since your last read** at the top of an agent's full read,
   and add `changes_since_last_read` to the JSON. Build one shared renderer for change
   lines, since the next two phases use it.

Test that an agent's own notes, returns and closes never become unread, that a note
landing between render and record stays unread, and that finalizer notes stay quiet.

## 4. The reminder (`reminder`)

1. In `main/entry.py`, check once after the command finishes, whatever its outcome,
   including the fast paths and plugin commands. Print the notice last, on stderr. Never
   change the exit code or stdout.
2. Only the outermost `sase` process in an agent's turn prints. Stay quiet when
   `SASE_MONITOR_ID` or `SASE_TOOL_RUN_ID` is set. `sase tool run` itself does print.
3. With nothing new, the check reads two small files and does not load the Rust module
   or touch git. Keep the added time under 5 ms.
4. Show the full notice once per set of changes and a one-line version after that. The
   heading reads **BEAD CANCELED** when someone canceled the bead. Mark the changes as
   shown only once the notice has been written.
5. Put unread changes at the top of a monitor's follow-up prompt, in
   `monitor/followup_prompt.py`.
6. Add one sentence to `bd/work_phase_bead`, `bd/work_task` and the epic land prompt in
   `default_config.yml`: if SASE says your bead changed, read it before you continue.
   The notice carries the exact command, so no skill changes are needed.

Test JSON output piped to a parser, a failing command, a nested `sase` call, a helper
agent, and a terminal with no agent.

## 5. Refusals and prepared completions (`gates`)

1. `sase final context` lists unread changes and every change read this turn, so a
   parent can see what a helper read.
2. While changes are unread, `sase final submit`, `sase final prepare`,
   `sase monitor start` and `sase plan propose` refuse. So does `sase bead close` on the
   agent's own assigned bead. Each refusal prints the shared notice, changes nothing and
   exits non-zero. People are never refused.
3. In `monitor/host_completion_run.py`, check after refreshing the store. Check again in
   `host_completion_execute.py` just before the first commit, next to the existing
   `no_new` check. If anything is unread, use `recover_host_completion` with reason
   `unread_bead_changes`, which starts the follow-up agent.

Test each refusal, the refusal clearing after a read, a change landing between the two
prepared-completion checks, and an unreadable store letting everything through.

## 6. One retry, then the outcome (`recovery`)

1. When finishing starts, refresh once with a short limit and save the set of unread
   events as the cutoff. Later changes are **Too late** and never fail the run. Do this
   in `finalizers/controller_run.py`, before the declaration check and before the early
   exit for a plan with no finalizers.
2. Skip the check when the turn has a staged handoff or the run was hijacked.
3. If anything in the cutoff is unread, run one recovery turn modeled on
   `declaration_recovery.py`. Unlike that prompt, this one lets the agent edit files. It
   asks the agent to read the changes, do any work they need, verify it, and declare
   again. If the declaration was missing too, this turn covers both and uses up both
   retries. Add `bead_change_recovery` to the valid invocation purposes.
4. Add the setting `bead.changes.enforcement`, either `observe` or `enforce`. This is a
   lasting choice, so it is a config field and not a feature flag.
   - `observe`: log a `would_fail` entry with the run, bead and event IDs, show it in
     `sase final status`, and let the run finish.
   - `enforce`: raise a controller error with code `bead_changes_unread`. Commit
     nothing, keep the bead open and notify the user. The existing failed-run recovery
     snapshots uncommitted work.

> [!decision] enforcement = observe
>
> Ship with `observe`. The land agent files a task bead to review a week of `would_fail`
> entries and then change the default to `enforce`.

> [!decision] enforcement = enforce
>
> Ship with `enforce`. No review task is needed.

Test both settings, an agent that ignores everything (exactly one extra turn), a
combined missing declaration, a change during the recovery turn, and that a run failed
this way is not restarted automatically.

## 7. What the author sees (`status`)

1. After a person's `note`, `update`, `close` or `open`, say what happens next: the
   agent will see it at its next command, it is waiting on a named monitor, it has
   already finished, it runs on another machine, or no agent is running. Print this only
   for changes an agent must read. Leave out the line about `-i`; `interrupt` adds it.
2. Show the furthest step on each note or edit in `sase bead show` and the TUI bead
   detail: **Saved**, **Shown**, **Read 18:26** or **Too late**. With several agents on
   one bead, show one line per agent. "Read" means SASE displayed it, not that the agent
   agreed, and the help text should say so.
3. Use the same wording for the TUI's Add note message. Load the state off the event
   loop.

Records are local, so a bead worked on another machine shows only **Saved**.

## 8. Faster notices for Claude (`hook`)

Add a standard-library-only `PostToolUse` script beside `_claude_helper_guard.py`, and
register it in `helper_channel_settings_json()`. It compares the signal and record files
and returns the notice as added context. It stays silent for helpers (`agent_id`
present), on any error, and once a set of changes has been shown. Test the script
directly with sample payloads, including malformed ones. Then confirm once with a real
headless Claude run that the message reaches the model.

## 9. Interrupting a monitor (`interrupt`)

`-i` / `--interrupt` works with a new note only. Add the reply line that offers it. Keep
`sase monitor stop` exactly as it is.

1. **Order.** Save the note, write a durable interrupt request naming the exact monitor
   and note event, then signal.
2. **Who and what.** People only, on the machine running the monitor. Stop only the
   monitor of the agent assigned to the bead. For SASE's own epic-launch monitors, keep
   the note, don't stop the monitor, and say why.
3. **Stop.** Move the identity checks from `agent/hijack/_stop_monitor.py` into a helper
   that both features call. For an interrupt, the supervisor also checks the whole
   process group after the leader exits, force-kills what is left after 5 seconds, and
   records that the group is empty.
4. **If that can't be confirmed,** say so, keep the workspace claimed and start no
   agent.
5. **Follow-up.** Keep the monitor state `stopped` and record the interrupt separately.
   In `monitor/_settlement_followup.py`, handle a matching request right after the
   Hijack check and before the prepared-completion branch. Start one follow-up in the
   same workspace. It leads with the change, then warns that the partial output proves
   nothing. With no recorded next step, use "read the change, then continue". Never run
   the prepared completion.
6. **Races.** If the monitor finished first, its normal follow-up carries the notice. If
   its command has not started, skip the command and go straight to the follow-up. If
   the supervisor dies partway, the existing dead-supervisor recovery finishes the job
   from the saved request.

> [!decision] obsidian_interrupt = text_marker
>
> A new note from origin `human` or `bridge` whose first line is exactly `INTERRUPT:` is
> handled as if `-i` were given, with the same limits. Edits and notes from agents never
> qualify.

> [!decision] cancel_stops_monitor = yes
>
> A person canceling a bead also writes an interrupt request. The follow-up leads with
> **BEAD CANCELED**.

Test a command that ignores the polite stop, a leader that exits while its child ignores
it, a stop that races a normal finish, two interrupts at once, a monitor with no next
step, and one with a prepared completion. Each must end with exactly one follow-up, or
none when the stop could not be confirmed.

## 10. Interrupting from the TUI (`interrupt_tui`)

Add a checkbox to `BeadNoteModal`: "Stop `just check` now (8m so far)". It is off by
default and appears only when there is a monitor to stop. Give it a configurable key in
`default_config.yml` and the help modal. Submitting calls the same code as `-i`, off the
event loop, and shows the same reply. Label such monitors **INTERRUPTED** in the agent
list and monitor section. Update the visual snapshots.

## 11. Proof and docs (`prove`)

Run these end to end with the `fakey` provider and real monitor processes. Fix what
fails.

- An agent's own notes, returns and closes never trigger a notice.
- A change merged in late with an old timestamp still shows as unread.
- A change during a turn, a monitor or a prepared completion reaches an agent before the
  bead closes. A change after finishing starts shows as **Too late**.
- An agent that ignores everything gets one recovery turn. Under `enforce`, its work is
  then held and its bead stays open. Under `observe`, the entry is logged.
- An interrupt that races a finishing monitor starts one follow-up, never zero or two.
- A process that survives a stop is never reported as stopped.
- `sase monitor stop` behaves as it did before.
- With no changes, the notice check adds less than 5 ms to a fast `sase bead` command.

Then update the bead, monitor, finalizer and configuration pages under `docs/`. Cover
what each delivery step means, how to interrupt, and how to turn on enforcement.

> [!decision] decision_record = yes
>
> Add a decision strand saying that a running agent is judged against its live bead,
> which replaces the delegation design's use of the launch snapshot.

## Checks for every phase

Run `sase tool run check` in each repository you changed. Phases that only change
sase-core land there first. sase picks them up when `wiring` moves the pin.

## Not in this epic

- Sending Obsidian edits to the bead (`^bob-task-changes-trigger-bead-changes`). Do this
  next. Its privacy checks matter because this project's bead store is public.
- Controlling agents from an Obsidian card (`^bead-card`).
- Interrupting a monitor on another machine.
- Telling phase agents about changes to their parent epic.
- Requiring agents to read new dependencies.
- Hooks for providers other than Claude.
