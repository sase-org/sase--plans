---
tier: epic
title: Seamless reboots
goal: "After any restart of a machine, SASE brings back the agents that were cut off
  without losing their work, and `sase reboot` (terminal or TUI) shows what will happen,
  pauses working agents safely, reboots, and continues them.

  "
decisions:
  unplanned_restart:
    ask: After a crash or a plain reboot, what should agents that were working do?
    choices:
      ask: They stay paused with their work, and one key continues all of them
      continue: They continue without asking, which can repeat a push or a message
    default: ask
    why: Nobody agreed to it, and a cut-off agent may have been halfway through a push.
    answer: ask
  cut_off_commands:
    ask: Should a watched command cut off by a restart be handed to its follow-up agent?
    default: true
    why: The agent is told the result is unknown and checks. Nothing is rerun blindly.
    answer: true
  reboot_alias:
    ask: Should typing `reboot` on athena run `sase reboot`?
    default: true
    why: It is your habit already, and `sudo reboot` still works if SASE is broken.
    answer: true
  monitor_note:
    ask:
      Correct the monitor glossary entry, which says lost monitors never launch a
      follow-up?
    default: true
    memory:
      - glossary:sase-monitor
    corrects: only the first three launch the follow-up agent
    answer: true
  stop_record:
    ask: Add a decision record for "believe a stop only when someone asked for it"?
    default: false
    memory:
      - decisions
    answer: true
phases:
  - id: stops
    title: Every deliberate stop says so
    depends_on: []
    size: medium
    description:
      "stops: find every place that stops an agent or watched command on purpose, make
      each one record the request first, and add a test that catches new ones."
  - id: rules
    title: One rule for what comes back
    depends_on: []
    size: medium
    description:
      "rules: add the pure sase-core rule that decides what happens to each agent before
      and after a restart, plus the restart record, with Python bindings."
  - id: epics
    title: Never launch a paused phase twice
    depends_on: []
    size: small
    description:
      "epics: make bead work preserve a phase whose agent is held for recovery, where
      today it deletes that agent and launches the phase again."
  - id: records
    title: A shutdown stops erasing the evidence
    depends_on:
      - stops
    size: medium
    description:
      "records: when an agent or watched command is told to exit and nobody asked for
      it, leave its record in place so the next boot can tell it was cut off."
  - id: waiters
    title: Bring back everything that was waiting
    depends_on:
      - rules
      - epics
      - records
    size: large
    description:
      "waiters: add the startup step and recovery job, and start agents that had not
      begun work again under the same name, in the same place, exactly once."
  - id: commands
    title: Hand over commands that were cut off
    depends_on:
      - waiters
    size: medium
    description:
      "commands: start the follow-up agent of a watched command lost to a restart and
      tell it the result is unknown, without ever committing on an unknown result."
  - id: pause
    title: Pause working agents and continue them
    depends_on:
      - waiters
    size: large
    description:
      "pause: add a reboot-labelled hijack hold with a verified snapshot, hold agents
      cut off while working, continue them in place, and add sase reboot status and
      resume."
  - id: reboot
    title: The sase reboot command
    depends_on:
      - pause
      - commands
    size: large
    description:
      "reboot: add the preview, confirmation, password-first step, commit wait, pausing,
      cancel and rollback, and finally the real reboot."
  - id: tui
    title: Reboot from the TUI
    depends_on:
      - reboot
    size: large
    description:
      "tui: add Reboot to the Q menu and command palette, the preview and live
      checklist, the return line above the agent list, and the one-key continue."
  - id: proof
    title: Prove it with real shutdowns
    depends_on:
      - reboot
    size: medium
    description:
      "proof: build a disposable virtual machine test that runs sase reboot, a plain
      reboot and a forced power-off against an agent in every state, and fix what it
      finds."
  - id: switch
    title: Guide and the reboot alias
    depends_on:
      - tui
      - proof
    size: small
    description:
      "switch: write the rebooting guide in the docs and point the reboot alias on
      athena at sase reboot."
proposed_by: bbugyi200.athena.research.sase-252.plan
proposed_with: claude/opus
parent_bead: sase-252
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 11:37:02
status: wip
---

- **PROMPT:**
  [prompts/202612/seamless_reboots.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/seamless_reboots.md)

# Plan: Seamless reboots

This plan delivers `sase-252`. It follows the lead report
`research:202612/seamless_reboots/seamless_reboots__final.md` (snapshot
`file:explicit:d030b36a7993286ee407b338`), which has the mockups, the evidence and the
reasoning.

## The promise

> SASE brings your agents back after any restart. `sase reboot` is the careful way to
> start one.

| Agent was…                                   | After `sase reboot`                                          | After a plain `reboot`, crash or power cut  |
| -------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------- |
| Stopped by someone, or its bead was canceled | Stays stopped                                                | Stays stopped                               |
| Waiting or queued                            | Starts by itself: same name, same place                      | The same                                    |
| Working                                      | Continues by itself: same workspace, new turn                | Paused with its work. One key continues all |
| Committing or finishing                      | Finishes first, up to 3 minutes, then SASE asks              | Paused with its work                        |
| Watching a command                           | Its follow-up agent starts and is told the result is unknown | The same                                    |
| Watching a check that commits when it passes | Paused for you. Never commits on an unknown result           | The same                                    |
| Waiting on an approval or question           | Unchanged. No process is running                             | Unchanged                                   |
| Working without a workspace of its own       | Listed under "Needs you afterwards"                          | The same                                    |

### What changes from the original request

The request was to kill running agents and restart them after the reboot. The report
changes that, and this plan adopts its changes:

- **Pause, not kill. Continue, not restart.** A restart begins the prompt again, loses
  the work so far, and can repeat a push.
- **Everything unfinished comes back,** not only running agents.
- **It works without the button.** Recovery also runs after a plain `reboot` or a crash,
  so it is built first.
- **The password comes first,** so a typo costs nothing.
- **Agents that are committing finish first.**
- **Only a person can reboot.** An agent has to ask.

### Where the code changed the report's design

1. **Waiting agents are started again in place, epics included.** The report leaves
   epics to the `epic_rearm` job and holds an epic's relaunch until its paused phases
   continue. That would strand most epics. The job launches nothing while any agent of
   the epic is alive (`LiveOwner` in `sase-core`'s `bead/epic_rearm.rs`), and a
   continued phase is alive. An epic with one phase working and the rest waiting is the
   normal case. Starting each waiting agent again in its own artifacts directory touches
   no other phase, so the problem goes away. `epic_rearm` stays as the fallback.
2. **The duplicate-phase risk is real, and it exists today.** A paused phase has a
   `done.json` with outcome `hijacked`. `src/sase/bead/cli_work_cleanup_targets.py`
   treats that as finished, picks `REMOVE`, and launches the phase again. Phase `epics`
   fixes this on its own.
3. **Old casualties must stay down.** Agents that died in earlier reboots also have "an
   earlier boot and no stop request". Without a limit, the first run would bring back
   months of them. See the boot list in `waiters`.

One claim checked out: a waiting agent that gets a normal stop signal deletes
`waiting.json` on both exit paths and writes no `done.json`, so nothing can find it.

### Governing decisions

- `decisions:rust-core-required`: the rules live in `sase-core`, so the terminal, TUI
  and phone agree.
- `decisions:single-turn-agents`: a paused agent continues as a new turn. Its process is
  never revived.
- `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`: committing agents are left to
  finish.
- `decisions:canceled-bead-stops-agents`: every start asks about the bead first, so a
  bead canceled while the machine is down stays stopped.
- `decisions:hold-pull-fail-open`: the hold on new launches is a courtesy, so
  `sase reboot` lists the agents again after pausing.

## Phase `stops`

Repository: `sase`.

The rest of this plan believes a stop only when someone asked for it. A deliberate stop
that records nothing would therefore bring its agent back, so this comes first.

- Search for every sender of `SIGTERM` or `SIGKILL` that can reach an agent runner or a
  watched command's supervisor. Record the full list on the phase bead, with how each
  one records its request.
- Make each one record the request **before** the signal: `write_user_kill_intent` for
  agents, `request_proc_stop` for watched commands. If the request can't be saved, a
  person's stop still goes ahead and says so. Hijack keeps its own rule, which is to
  stop nothing.
- Two are known to record nothing, both undoing a launch that partly failed:
  `src/sase/agent/partial_launch.py` and `src/sase/bead/cli_work_cleanup.py`. Look
  closely at launch admission and failed proc starts too.
- Add a test that lists every signal call site under `src/sase` with its category and
  fails on a new, unlisted one.

**Tests:** each repaired sender leaves a readable request, including when the target has
already exited.

## Phase `rules`

Repository: `sase-core`, then `sase` for the bindings, a thin facade and the
`sase-core-revision.txt` pin.

Add one module with no I/O. Python collects facts and carries out verdicts.

- **Before a restart:** for each agent, say whether it will be paused, keep its place,
  finish first, be handed over, or need the user afterwards, with a plain reason. The
  preview groups by this.
- **After a restart:** for each agent, say whether it stays stopped, starts again,
  continues, is held, is handed over, or needs the user. This implements the table
  above.
- **The restart record:** a versioned record with a state machine for the whole restart
  and one for each agent. It allows one active restart per machine, and an agent is
  marked "starting" before it is launched.
- **Repeated restarts:** if the machine restarts again within 10 minutes of a recovery,
  hold everything and ask.

Missing or unreadable facts never lead to a start. They lead to "needs you".

**Tests:** every row of the table for planned, plain and crash restarts, plus a canceled
bead, a remote agent, unreadable facts, a repeated restart, and every illegal state
change.

## Phase `epics`

Repository: `sase`.

In `src/sase/bead/cli_work_cleanup_targets.py`, treat an agent with an active hijack
record (requested, latched, stopping, stop-blocked, held or resolving) as `PRESERVE`: do
not delete it and do not launch its slot. Use the hijack ledger, not the status text.
The preview says that the phase is held for recovery and how to continue it. Resolved
and dismissed records behave as they do today.

**Tests:** an epic with one held phase and several dead waiting agents launches only the
waiting ones, both by hand and through `epic_rearm`. Also cover a hold resolved during
the launch, a held land agent, and a held session member.

## Phase `records`

Repository: `sase`.

When a runner or supervisor gets a stop signal, it checks for a recorded request. If
there is one, nothing changes from today. If there is none, it leaves its record alone.

**Agents.** With no recorded request, the runner must not do any of these:

| Do not…                                 | Where it happens today                                                                            |
| --------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Delete `waiting.json` or `ready.json`   | `run_agent_wait.py`, and `_restore_killed_lean_wait_state` in `run_agent_runner.py`               |
| Release the workspace claim             | The signal handler in `run_agent_runner_signals.py`, and `_run_agent_runner_shutdown_finalize.py` |
| Release its bead claim                  | `_run_agent_runner_shutdown_finalize.py`                                                          |
| Stamp `stopped_at` or write `done.json` | `run_agent_exec.py` and `run_agent_runner_finalize.py`                                            |

All of these are in `src/sase/axe/`. Both waiting forms matter, because an agent that
has waited for 30 seconds runs as the lean waiter.

**Watched commands.** In `src/sase/procs/supervisor.py`, a signal with no
`stop_requested_at` on the proc row must not settle the row as `stopped`. Pass the
signal to the command and exit, leaving the row active. The existing reconcile code then
calls it lost to a restart. A result saved before the signal still stands. Do no store
I/O inside the signal handler.

**In the same boot.** An out-of-memory kill or a manual `kill` also has no request. The
agent must still end as killed from outside, with its claim released, within about a
minute. The stale-running sweep writes that result now, not the dying runner. The sweep
must leave agents from an earlier boot alone until recovery has looked at them. Until
`pause` lands, working agents from an earlier boot settle as they do today.

**The misleading notice.** Remove the `sase monitor resume` hint from the "lost to a
reboot" notice in both places that build it
(`src/sase/monitor/_proc_adapter_followup.py` and `src/sase/monitor/reconcile.py`),
because that command refuses these monitors. Name `sase monitor show` until `commands`
lands.

This phase alone makes `epic_rearm` work after an ordinary reboot.

**Tests:** send a real signal to real runner, lean waiter and supervisor processes, with
and without a recorded request. Check every item in the table, and run `epic_rearm`'s
scan on the result.

## Phase `waiters`

Repository: `sase`, with small `sase-core` additions if the rule needs more facts.

**Save how to start it.** At launch, write a private file next to `agent_meta.json` with
the runner's arguments and the variables SASE itself set. Do not copy the whole
environment. The prompt is already saved as `submitted_prompt.md`, which matters because
the original prompt file is temporary and `/tmp` is lost in a reboot.

**Start it again in place.** Launch the runner on the same artifacts directory, as the
lean waiter already does when it hands back to the runner. The agent keeps its name,
clan, session, waits, holds and bead claim, and gets a new process identity. A wait that
had already completed is not repeated, and a time limit counts from its original start.
This applies only to agents that never reached their model. `sase agent restart` is not
an option, because it refuses prompts that define several agents.

**The startup step.** In `src/sase/service/host_lifecycle.py`, before any service proc
starts:

1. Note the current boot in a small list of boots this host has seen. The first run only
   writes the list and recovers nothing. After that, only agents from a listed boot that
   has not been handled are considered.
2. Ask the core rule about each cut-off agent and write the restart record. Create one
   if the restart was not planned.
3. Protect the claims of agents that will return, so nothing else takes their workspace.

This step has a short time limit, and a failure never stops the service host.

**The recovery job.** Add a job to the `waits` routine that does the launching, so a
slow network never delays startup. For each agent:

- Check that its bead was not canceled.
- Before its first launch or commit, check that the network, the Git login and its
  provider are ready. If not, it stays paused with that reason and is tried again. Git
  can stay locked on athena until Bryan logs in.
- Mark it "starting", launch it, confirm it is alive, then mark it "back". After an
  interrupted run, look for that agent before trying again. If the result is unclear,
  mark it "needs you".
- Respect the normal limit on running agents.

`epic_rearm` skips any epic whose agents are still in an active restart record. It
handles agents launched before this ships, which have no saved start file. If an epic
has both kinds, name `sase bead work <epic>` under "needs you".

Until `pause` lands, agents that were working are listed under "needs you", with the
command that relaunches them.

Send one notification when recovery settles. Add `reboot.recover_agents` (default
`true`) as a permanent off switch, and update the scheduler and notification docs.

**Tests:** a single agent, a research swarm, an epic with a working phase, a timed wait
that expired while the machine was down, a queued agent, a canceled bead, a crash after
each step followed by a second run, two runs at once, an old casualty that must stay
down, and no network.

## Phase `commands`

Repository: `sase`, plus `sase-core` if the outcome policy needs it.

> [!decision] cut_off_commands = no
>
> Keep today's behavior: a lost command starts nothing. This phase then only makes the
> restart record list each lost command under "needs you" and fixes the notice wording.
> Skip the rest of this section and the glossary correction.

When a watched command is lost to a restart and has a recorded follow-up, start that
follow-up once, through the existing delivery receipts.

- **Tell it the truth.** The prompt says that the machine restarted, the result is
  unknown, the command may have partly run, and it should check before running it again.
  Include the saved output.
- **Never commit on an unknown result.** A monitor with a prepared completion stays held
  and is listed under "needs you".
- **Leave the rest alone.** Plain `sleep` waits keep their current behavior. A command
  that someone stopped starts nothing. An outcome policy that names its own `lost`
  action keeps it. A command lost while the machine stayed up stays lost.
- Let `sase monitor resume` accept a command lost to a restart, using the same prompt,
  and point the notice at it.
- Update `docs/reference/automation/monitors.md`, `monitor-operations.md`, and the skill
  source `src/sase/macros/skills/sase_monitor.md`, which all say otherwise.

> [!decision] monitor_note
>
> Correct `sase/memory/glossary/sase-monitor.md` to say that a monitor lost to a restart
> also launches its follow-up, then run `sase memory init`.

**Tests:** lost with and without a follow-up, a prepared completion, a custom policy, a
stop by a person just before the reboot, and a second recovery run.

## Phase `pause`

Repositories: `sase-core`, then `sase`.

**A pause is a hijack hold with its own label.** Add an origin (`person` or `reboot`)
and the restart ID to the hijack record. Old records read as `person`. A `reboot` hold
shows as `⏻ PAUSED · reboot`, never `HIJACKED`, `FAILED` or `KILLED`, in
`sase agent list`, the TUI rows and the mobile and fleet views.

**Saved means checked.** Hijack's snapshot is best effort today. For a pause, read each
snapshot back and compare it with the workspace before the agent counts as saved. Cover
every changed repository, including linked and sidecar checkouts. If a check fails, keep
the workspace and report the agent as "not saved".

**Agents cut off while working.** After a plain reboot or crash, the startup step puts
them on the same hold, using hijack's path for turns without a process. An agent that
was finishing is held too, with a note that its commit may be half done.

> [!decision] unplanned_restart = ask
>
> They stay paused until the user continues them. `reboot.continue_after_unplanned`
> defaults to `false`.

> [!decision] unplanned_restart = continue
>
> The recovery job continues them, except agents that were committing or finishing.
> `reboot.continue_after_unplanned` defaults to `true`.

Hijack holds expire after a set number of days, and that still applies. Notify the user
before a paused agent expires, so its hold never ends silently.

**Continuing.** The recovery job uses hijack's existing continue action, which launches
exactly once and carries over the transcript, goal, bead and model. The new turn is told
that the machine restarted and that it should check the state of any push, message or
command it had started.

**Two commands arrive here:**

```text
sase reboot status          What came back, what is paused, and why
sase reboot resume NAME     Continue one paused agent
sase reboot resume -a       Continue all of them
```

`status` takes `-j/--json`. Until `reboot` lands, a bare `sase reboot` prints this help.

**Tests:** pause and continue with changes in several repositories, a failed snapshot, a
hold from before the new fields, a crash during each step, a double resume, a dismissed
agent, a monitor or gate in the same session, and an epic with a paused phase whose
waiting phases still return.

## Phase `reboot`

Repository: `sase`.

```text
sase reboot               Preview, confirm, pause agents, reboot
sase reboot -n            Preview only
sase reboot -w 30m        Give agents up to 30 minutes to finish first
sase reboot -y            Skip the confirmation
```

Build one engine that the CLI and TUI both use and that reports progress as typed steps.

1. **Preview.** Group agents by what will happen to them and name everything that won't
   come back by itself. `y` confirms, and the default is no.
2. **Password.** Start the privileged helper before touching any agent. It is one fixed
   `sudo` command that waits on a pipe. It reboots only when it reads the exact "go"
   message. If the pipe closes, it exits without rebooting. That covers a cancel, a
   crash and a closed terminal. `sudo` asks for the password on the terminal. With no
   terminal, use `sudo -n` and stop here if it is refused.
3. **Hold new launches,** using an agent hold with a short time limit.
4. **Let commits finish,** for up to 3 minutes. Then ask: wait longer, leave that agent
   to be held after the restart, or cancel. Without a terminal, cancel. `-w` also waits
   for working agents.
5. **Pause working agents** in parallel, then list again to catch new ones. If one can't
   be saved, ask. Waiting agents and watched commands are left alone, because recovery
   already handles them.
6. **Reboot.** Flush the record to disk, then send "go".

`esc` or Ctrl-C cancels until step 6 and continues everyone in place. The same happens
if the helper fails or the machine is still up a minute later. If `sase reboot` itself
dies partway, the recovery job sees an abandoned record in the same boot and continues
everyone.

**Refuse, before changing anything:** inside a SASE agent or monitor, with no bypass
(the message says to ask the user through `/sase_gate`); on macOS; when the service host
is not set to start at boot; and when another restart is already active.

**Safety in tests.** The helper command is injected, and the real one can't be reached
under pytest. Add a test that proves it.

Follow the CLI rules, document the command in `docs/reference/cli/`, and add completion.

**Tests:** cancel and crash at every step, a wrong password with no agent touched, a
failed reboot, a commit that takes too long, an agent launched during the pause, no
terminal, and each refusal.

## Phase `tui`

Repository: `sase`.

- **Entry points:** a fourth choice in the `Q` menu and a "Reboot <machine>…" command in
  the palette. Both open the same preview, so neither can reboot by accident. There is
  no new top-level key.
- **The preview** follows the report's mockup: `●` working, `◌` waiting, `◆` committing,
  `▲` needs you. The keys are `y` to reboot, `w` to let agents finish, and `esc` to
  cancel. The machine's name is in the title and on the button.
- **The checklist** replaces the preview after `y`: password, committing, pausing,
  saved, rebooting. Suspend the TUI for the password prompt, as other terminal steps do.
  Save an unsent prompt draft first.
- **The return line** sits above the agent list until everything settles:

  ```text
  ⏻ athena restarted 10:37 · 12 of 14 back · 1 starting · 1 needs you   ↵ Details
  ```

  Details lists each agent with its reason and jumps to it.

- **One key continues all** paused agents. It appears in the footer only when there are
  some. Enter on one paused agent opens the existing recovery panel, worded for a
  reboot.

Read the restart record off the UI thread and only when it changes. Update the help
popup, `default_config.yml` for any new key, the keymap and status docs, and the PNG
snapshots with `just fix-tui-screenshots`.

**Tests:** every preview group, an empty machine, long names in a narrow terminal,
cancel at each checklist step, the return line from start to settled, and snapshots of
each view.

## Phase `proof`

Repository: `sase`.

`epic_rearm` ran for ten days and then failed its first real reboot, so mocks are not
enough. Add an opt-in test under `tools/` that boots a disposable QEMU virtual machine
with systemd, a SASE service that starts at boot, and a fake provider that needs no
account or network.

Run three restarts: `sase reboot`, a plain `reboot`, and a forced power-off. Before
each, put an agent in every state in the promise table, plus an epic with one working
phase and several waiting ones. After each, compare the result with the table. Also
cancel one bead while the machine is down, and restart twice within 10 minutes.

- It must refuse to run anywhere but inside its own virtual machine, and it is never
  part of `just check`.
- Record each run's results on the phase bead. Fix small problems here. File bigger ones
  as `PROPOSED FOLLOW-UP:` notes, and say plainly which rows failed.

## Phase `switch`

Repositories: `sase`, then the linked `chezmoi` repo.

Write one short guide, "Rebooting a machine", in `docs/guides/`. It covers what comes
back, what to do with paused agents, the two settings, and what to do when SASE is
broken. Link it from the service host and monitor pages.

> [!decision] reboot_alias
>
> In `home/dot_config/aliases.sh`, make `reboot` run `sase reboot` on athena only. Other
> machines keep `sudo reboot`. Do this only if `proof` passed all three restarts.

## Not in this epic

- Rebooting another machine from the Machines tab
- macOS
- Scheduled reboots
- Reopening the TUI after a reboot
- Resuming the provider's own conversation in place of hijack's transcript. The report
  tested this and calls it a good later upgrade.

## Landing

Check the whole chain, not only the phases:

- After a plain reboot, every waiting agent returns with no action, epics included, and
  no phase runs twice.
- After `sase reboot`, working agents continue with their unsaved changes intact.
- An agent that someone stopped, or whose bead was canceled, never comes back.
- Agents that died in reboots before this shipped stay down.
- Canceling at any step before the reboot leaves every agent running.
- No automated test can reach the real reboot command.
- Nothing is dropped silently. Every agent is back, paused with a reason, or listed
  under "needs you".

> [!decision] stop_record
>
> Add the record to the decisions web: SASE believes a stop only when someone asked for
> it, so an exit with no request counts as cut off. Then run `sase memory init`.

After the skill source change is on the main branch, deploy it with
`sase skill init --force`. Agents must not install SASE globally
(`decisions:global-install-is-human-only`). Tell Bryan that recovery starts working once
SASE is updated on athena and the service host has been restarted. Agents launched
before that update have no saved start file, so the first reboot covers them less well.

Before closing this epic, record the return on the sponsoring bead:

```bash
sase bead return sase-252 -o done \
  -s "SASE brings agents back after any restart, and sase reboot pauses and continues them" \
  -v "Run sase reboot -n for the preview, then sase reboot on athena with agents running. Afterwards sase reboot status lists every agent as back, paused or needing you" \
  -e <this plan's ref or URL> \
  -e research:202612/seamless_reboots/seamless_reboots__final.md
```

Closing the epic does not replace that return.
