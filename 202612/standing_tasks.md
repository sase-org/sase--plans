---
tier: epic
title: Standing tasks for every scheduled agent
goal:
  "A scheduled job starts agents only through an open standing task: a bead whose title
  should stay true. Every run is recorded, checked again afterwards, and stopped after
  repeated misses. File splits, docs refreshes and bob-cli release repairs run this way."
decisions:
  land_unreviewed:
    ask:
      May file splits and docs refreshes keep landing without an Obsidian task for each
      run?
    default: true
    why: They land without your review today; you would gain a record and an alert.
    answer: true
  splits_per_day:
    ask: How many file splits may start in one day?
    choices:
      twelve: In a 30-day replay the backlog peaked at 18 files and then cleared
      forty: Close to no limit; the busiest day so far landed 31
    default: twelve
    why: It stops a runaway loop and still clears the backlog.
    answer: twelve
  bob_cli_repairs:
    ask:
      May a failing bob-cli release start its own repair, which you review in Obsidian?
    default: true
    why: Releases have failed since December 16 while the known fix waited for a launch.
    answer: true
  glossary_entries:
    ask:
      Turn on the two Standing Task glossary entries you asked for in requirement 1
      (sase and bob-cli)?
    default: false
    memory:
      - glossary:standing-task
    answer: true
  beads_note:
    ask: Correct the +1 rule in the beads note, which will not hold for standing tasks?
    default: true
    memory:
      - sase_beads.md
    corrects:
      Adding the first valid +1 to an `open` task atomically promotes it to `ready`.
    answer: true
phases:
  - id: docs-queue
    title: Let the docs refresh start again
    depends_on: []
    size: small
    description:
      "docs-queue: raise the docs refresh queue limit from 1 to 5 in the athena config,
      and offer a gate that replaces the pair stuck since December 26."
  - id: core-beads
    title: Standing task and run rules in the bead store
    depends_on: []
    size: medium
    description:
      "core-beads: in sase-core, add the rules for standing tasks and runs: one open
      run, who may close, pause or resume, +1 without triage, starting, settling, and
      finding runs by index."
  - id: core-jobs
    title: Job config, findings and the start decision
    depends_on: []
    size: medium
    description:
      "core-jobs: in sase-core, accept the standing and runs job keys, let a job result
      list findings, and add the pure function that decides whether a run may start."
  - id: beads-cli
    title: Task types and the sase standing command
    depends_on:
      - core-beads
    size: medium
    description:
      "beads-cli: add the standing and run task types, sase standing list, new, pause
      and resume, folded runs in bead output, the reference page, and the sase memory
      edits."
  - id: record
    title: Record a run, then launch its agents
    depends_on:
      - beads-cli
      - core-jobs
    size: medium
    description:
      "record: make the scheduler record a run before it launches agents, tie every
      agent to that run, survive crashes without a second copy, and honor cancels while
      agents wait in the queue."
  - id: brakes
    title: Check again, settle the run, and apply the brakes
    depends_on:
      - record
    size: medium
    description:
      "brakes: after the last agent ends, run the check again and settle the run; set
      items aside, pause after three misses, report stuck runs, and add observe mode."
  - id: start
    title: Check or start a standing task on request
    depends_on:
      - brakes
    size: medium
    description:
      "start: add sase standing check and start; a person's start runs now, and an
      agent's start becomes a ready run that the existing triage gate asks about."
  - id: tui
    title: Standing tasks in the TUI
    depends_on:
      - beads-cli
    size: medium
    description:
      "tui: fold runs under their standing task in the Beads list, show its state and
      newest runs in the detail and preview panes, and update the screenshots."
  - id: bob-review
    title: Runs you review in Obsidian
    depends_on:
      - brakes
    size: medium
    description:
      "bob-review: add the plugin hook behind review each, implement it in sase-bob with
      its add command, and add the bob-cli glossary entry."
  - id: observe
    title: Compare both jobs without changing them
    depends_on:
      - docs-queue
      - brakes
    size: small
    description:
      "observe: make toobig_split report every oversized file as a finding, then turn on
      observe mode for toobig_split and refresh_docs on athena."
  - id: switch
    title: Move both jobs to standing tasks
    depends_on:
      - observe
      - start
      - bob-review
    size: medium
    description:
      "switch: after one full day of comparison with every difference explained, ask
      Bryan through one gate, create the six standing tasks, and move both jobs."
  - id: bob-release
    title: Keep bob-cli's daily release landing
    depends_on:
      - switch
      - bob-review
    size: medium
    description:
      "bob-release: add a check that notices when bob-cli's daily release stops landing,
      and a standing task whose runs Bryan reviews in Obsidian."
  - id: require
    title: Refuse scheduled agents without a standing task
    depends_on:
      - switch
    size: small
    description:
      "require: refuse agents proposed by a scheduled job that names no standing task,
      behind a sunset flag that keeps the old behavior reachable."
proposed_by: bbugyi200.athena.sase-26h.plan
proposed_with: claude/opus
parent_bead: sase-26h
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-27 23:41:57
status: wip
---

- **PROMPT:**
  [prompts/202612/standing_tasks.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/standing_tasks.md)

# Plan: Standing tasks for every scheduled agent

A **standing task** is a task bead whose title is a statement that should stay true,
such as "Python files stay within 700 lines". It stays open until you close it. A
scheduled job checks the statement. When it is false, SASE records a **run**, starts the
agents, and checks again when they end.

Your routines keep doing the checking. They lose the right to start agents on their own.

The design comes from the lead report,
`research:202612/standing_tasks_for_scheduled_work/standing_tasks_for_scheduled_work__final.md`
(snapshot `file:explicit:e3e166ac7977c18d4dd0c681`). It delivers bead `sase-26h`.

**One switch to turn on in this review:** the glossary entries. You asked for them, but
SASE can only verify a request that you typed into a prompt, and this one arrived
through Bob. So that decision has to start as no.

**One thing to do yourself today:** launch `bob-cli-14e`. It is the Mac-only test
failure that has blocked bob-cli releases since December 16. It is ready, and nothing
here needs to land first.

## What changes from your requirements

| You asked for                   | This plan                                                       | Why                                                                                                             |
| ------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| The name "recurring task"       | **Standing task**, with **runs** below it                       | A Bob recurring task makes its next copy when you finish it. This one does nothing while its statement is true. |
| 1. Glossary entries             | One in each repo, once you turn that decision on                | See the note above.                                                                                             |
| 2. Four first uses              | File size and docs now; summaries later                         | Recent summaries all exist already.                                                                             |
| 3. A command for agents         | `sase standing start`                                           | An agent's call becomes a request that you approve.                                                             |
| 4. Executable "gates"           | Today's job scripts, called **checks**                          | In SASE, a gate means that a person decides.                                                                    |
| 5. Public releases              | Repair bob-cli's daily release now; a weekly sase release later | bob-cli already has a release job. The sase one waits for `sase-264.1`.                                         |
| 6. Required attachments         | Left out                                                        | No first use needs a file from you.                                                                             |
| 7. Release train support        | The later weekly sase release                                   | One path to publish is safer than two.                                                                          |
| Children nested under the bead  | Linked, and shown as nested                                     | The store rejects a task inside a task.                                                                         |
| Every child is an Obsidian task | Only runs you want to review                                    | Splits landed 125 commits in 30 days.                                                                           |

## Where the code changed the report's design

- **Canceling a queued split.** The report ties each agent to its run through the launch
  bead. That works once an agent boots. But `toobig_split` prompts carry `%if`, so they
  wait in typed admission, which only checks beads that a unit is _assigned_ to
  (`record_unit_launch_beads` in `src/sase/agent/launch_admission_beads.py`). The
  `record` phase extends that record.
- **A landed fix can look like a miss.** Both checks read the project's main checkout,
  which can lag behind what an agent just pushed. The recheck therefore waits until that
  checkout contains the run's commits.
- **Pausing adds no new event kind.** An older sase-core cannot read a store that holds
  an event it doesn't know. The paused state lives in the bead's type fields, which
  older versions already read.
- **Finished runs drop their dependency.** `decisions:run-links-to-its-bead` gives the
  named bead a dependency on its run. Open runs keep that. Ended runs release it,
  because a standing task would otherwise collect well over a thousand a year. Views
  find ended runs through an index on `works_on`.
- **How a set-aside item comes back.** The report doesn't say. Here it returns after
  seven days or when you resume the task.

## The design

### Configuration

```yaml
toobig_split:
  script: bugyi_chop_toobig_split
  run_every: 10m
  standing: file-size # the key of this project's standing task
  runs: # optional
    per_day: 12 # default 12, counted per calendar day
    review: misses # default; or: each
    observe: false # true: record decisions, change nothing
```

The bead is the on/off switch for one project. The check, schedule and prompts stay in
config. The bead never holds a command to run.

### What is stored

| Fact                                 | Where                                                                                                   |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| The key                              | The standing bead's `external_ref`, `standing:<key>`. The store already keeps these unique per project. |
| Paused, why, and last resumed        | Type fields on the standing bead: `paused_at`, `paused_reason`, `resumed_at`                            |
| Which standing task a run belongs to | The run's `works_on`, always with `close: never`                                                        |
| Which job run started it             | The run's `external_ref`, `job-run:<routine>/<job>/<run id>`                                            |
| What was false, and the proof        | Type fields on the run: `item` (one per line) and `evidence`                                            |
| How it went                          | Type field `verdict`: `fixed`, `missed`, `interrupted` or `already_true`, plus an ordinary bead return  |

### Rules

1. **One open run** per standing task. A request that waits for approval doesn't count.
2. **Record first, launch second.** After a crash, SASE finds the run by its job run ID
   and continues. It never starts a second copy.
3. **One run covers the whole launch.** The docs update and polish agents share a run.
4. **SASE closes the run, not the agent.** Agents get only the launch bead
   (`SASE_LAUNCH_BEAD_ID`), never an assignment.
5. **"Can't tell" starts nothing** and settles nothing.
6. **Two misses on one item set it aside.** The other items continue. **Three misses in
   a row pause the task** and tell you once.
7. **A crash or reboot isn't a miss.** The item gets one free retry. A second
   interruption in a row on the same item counts as a miss.
8. **Waiting is visible.** A run with no started agent after six hours sends one notice
   that names what it waits for.
9. **Only a person closes or resumes a standing task.** SASE may pause one by rule 6.
   Agents can do none of the three.

### What you will see

IDs and activity are made up.

```text
$ sase standing
Standing tasks · 4 open                                             1 needs you

  ‖ paused   bob-cli's daily release keeps landing     bob-cli-s1  3 misses in a row
  ○ waiting  sase docs match the code                  sase-s2     queued 7h, machine is full
  ● running  sase Python files stay within 700 lines   sase-s1     4 of 12 runs today
  ✓ true     fleet docs match the code                 fleet-s1    checked 40m ago

  No standing task: refresh_docs for actstat. It will not start agents.
  Resume: sase standing resume bob-cli-s1
```

```text
$ sase bead show sase-s1
⟳ sase Python files stay within 700 lines              standing · open since Dec 28

RUNS · 57 total, newest 20 shown
  ● sase-r57   test_axe_chop_doctor.py       737 lines         running 12m
  ✓ sase-r56   bead_preview_render.py        715 → 402 lines   today 21:40
  ◐ sase-r55   test_github_actions_release   still 739 lines   today 19:02
```

## Rules for every worker

- `sase-26h` came from a Bob task whose instructions say: make sure you explore the
  sase, bob-cli and sase-bob repos. Look at the parts your phase touches before you
  change them.
- Never edit files in Bryan's Bob vault. Read-only `bob query` is fine.
- Open every other repo with `/sase_repo` and read its `AGENTS.md` first.
- Shared rules belong in sase-core (`decisions:rust-core-required`). A sase phase that
  calls a new binding also moves `sase-core-revision.txt` past the sase-core commit that
  adds it.
- Epic workers don't create beads. Write a `PROPOSED FOLLOW-UP:` note on your phase
  bead. The named exceptions are `sase flag new` in `require` and the gated commands in
  `switch` and `bob-release`.
- Read `lint_and_test.md` before finishing in sase, and run `sase tool run check` in
  every repo that has it.
- Don't leave a half-built path reachable. Until a job sets `standing:`, nothing about
  that job may change.

## Phases

### docs-queue: Let the docs refresh start again

The `refresh_docs` routine sets `wait_runners: 1`, so its agents start only when nothing
else runs. The sase pair has been queued since December 26 at 13:32.

- In the chezmoi repo, change `wait_runners` from 1 to 5 for the `refresh_docs` routine
  in `home/dot_config/sase/sase_athena.yml`. This matches the split job. Then follow
  that repo's rule to run `chezmoi update -a --force`.
- The waiting pair keeps the limit it was launched with. If it is still queued, offer
  Bryan one `/sase_gate` that stops both agents. The checkpoint only advances on
  success, so the job proposes a new pair at its next tick. Don't stop them without that
  approval.
- **Done when** the loaded config shows 5, and either the old pair is gone or Bryan
  declined the gate.

### core-beads: Standing task and run rules in the bead store

Work in `crates/sase_core/src/bead/` of sase-core, with bindings in `sase_core_py`. Add
a `standing` module for the shared names and predicates, beside `works_on.rs`.

- **Predicates.** Recognize the `standing` and `run` task types, as `is_flag_task` does.
- **Protect the standing bead.** Only a human or bridge origin may close, reopen or
  resume it; the mutation origin is already available through `current_mutation_origin`.
  A host origin may also pause it. An agent origin can't close a `run` either. Refuse
  claims, snoozes, `ready`, and any other status change, and leave it out of the ready
  list.
- **+1.** Record the evidence and leave the status alone, in both the mutation and the
  event replay (`task_plus_one_reopen_decision`).
- **Naming a standing task in `works_on`.** Refuse it when the task is closed or paused,
  when `close` isn't `never`, or when another run on it is neither ended nor `ready`.
  The check runs inside the locked create, so two starts at once cannot both win. The
  refusal text names the other run or the resume command. The delivery close must also
  skip a standing bead, as a second guard.
- **Start a run.** One operation creates a run, returns the existing one for the same
  job run ID, or promotes a `ready` request. It checks the same limits for all three. A
  request may be created while a run is open.
- **Hold and release.** Publishing can renumber a new bead, so the dependency from the
  standing bead to its run is a second step after publishing, as sase-bob does it. Make
  that step safe to repeat.
- **Settle a run.** One atomic operation writes the verdict, records the return, closes
  the run, drops the dependency, and pauses the standing task when told to. `fixed`
  returns `done`. `missed` returns `partial`. `interrupted` and `already_true` close as
  `canceled` with a reason, because no work was delivered.
- **Find runs.** Index `works_on` in the read model, bump its version, and return a
  bead's newest runs with a limit and a total.
- **Tests:** both store backings; an older-style store that has no standing beads;
  replay of a +1 on a standing task; concurrent starts; each refusal by origin; a
  renumbered run; and a settle that is repeated.

### core-jobs: Job config, findings and the start decision

Work in `crates/sase_core/src/axe_chop/` of sase-core. Unknown keys are rejected there
today.

- **Config.** Accept `standing` (a short slug) and `runs` with `per_day` (at least 1),
  `review` (`misses` or `each`) and `observe`. `runs` without `standing` is an error,
  and so is `standing` on a job that has no project target. Target overrides may change
  both.
- **Findings.** A job result may list `findings`, each with `item`, `evidence` and an
  optional `title`. It lists everything that is false now, even what the job won't
  propose yet. A proposal may name its `item`. Both are optional, so existing results
  stay valid.
- **The start decision.** A pure function takes the recent runs, the findings, the
  limits, the pause state and the time. It returns whether a run may start, for which
  items, which items are set aside, and a one-line reason. A second one returns the
  verdict and whether to pause, given a run that ended and a fresh check. Rules 5 to 7
  above live here. Misses from before `resumed_at` don't count, and a set-aside ends
  after seven days.
- **Tests:** a table of cases for every rule, including day boundaries in the configured
  time zone and runs canceled by a person, which count as neither hit nor miss.

### beads-cli: Task types and the sase standing command

- **Types.** Add `standing` and `run` in `src/sase/task_types/_builtin.py`, neither
  creatable by agents, with the fields listed above and no triage threshold.
- **Commands.** Add `sase standing` with `list` (the bare default), `new`, `pause` and
  `resume`, following `cli_rules.md`. `list` covers every enabled project, puts what
  needs you first, names jobs that have no standing task, and takes `-f json`.
  Last-check facts come from this machine's scheduler records. A machine that doesn't
  run the job says so instead of guessing.
- `new` picks a configured job and project, and shows what the last check said before it
  asks. If that key was closed earlier, it offers to reopen that bead.
- `new`, `pause` and `resume` refuse inside an agent and say to ask through
  `/sase_gate`.
- **Bead output.** `sase bead show` heads RUNS with the total and shows the newest 20
  through the new index. `sase bead list` folds runs under their standing task. An open
  run makes the task read as `running`, not blocked. `sase bead work` refuses a standing
  task and points to `sase standing start`.
- **Keep other sweeps away.** Check stale cleanup, task triage, bead doctor, the
  external mirror and stranded-work recovery against both types.
- **Docs.** Add a reference page for standing tasks and update the ones it affects,
  following `docs_writing.md`.

> [!decision] glossary_entries Add this strand to the sase glossary through
> `/sase_memory_write`, with the aliases "standing bug" and "standing bead": _A task
> bead whose title is a statement that should stay true, such as "Docs match the code".
> It stays open until a person closes it. When its check finds the statement false, SASE
> records a run, starts agents, and checks again. A scheduled job can start agents only
> through an open standing task._ The last sentence is true only once `require` lands,
> so add it there.

> [!decision] beads_note `sase_beads.md` is generated, so change
> `src/sase/main/init_memory/templates/memory-sase-beads.template.md` and run
> `sase memory init`. Say that a +1 on a standing task is recorded without changing its
> status. Change nothing else in the note.

### record: Record a run, then launch its agents

The launch happens in `src/sase/axe/chop_runner_script_result_launch.py` and
`_chop_proposal_launch_runner.py`. Use `writable_bead_store_for_machine` for bead
writes, never the primary checkout.

- Parse `standing` and `runs` into the job config and its schema, with descriptions.
  Give the job script the list of set-aside items through its run context, and add
  `findings` and `item` to the job SDK's result builder.
- For a job that names a standing task, ask the core decision first. If it says no,
  record the reason as the job run's result and launch nothing. If the bead store can't
  be read, that is "can't tell".
- Otherwise record the run, publish it, hold the standing task, and only then launch.
  Repair a missing hold on the next tick.
- Give every agent in the launch `launch_bead_env(<run id>)`. Cover all three paths:
  plain proposals, clans, and typed admission. For typed admission, also store the
  launch bead in the unit's record so that a cancel stops a unit that is still queued.
- Batch recovery after a crash must find the same run and finish the same launch.
- If launching fails before any agent starts, settle the run as `interrupted`.
- If a person cancels the run, its agents stop through
  `decisions:canceled-bead-stops-agents`. If a person cancels the standing task, cancel
  its open run on that person's behalf. Closing the standing task as done lets the open
  run finish.
- **Warn early.** `sase axe job doctor` and the job's output say when a scheduled job
  launches agents without naming a standing task, and that a later version will refuse
  it.
- **Tests, on a real temporary bead store:** a crash after recording and before
  launching, a crash halfway through a two-agent launch, a cancel while queued and while
  running, two ticks at once, and a job without `standing:` that behaves exactly as
  before.

### brakes: Check again, settle the run, and apply the brakes

Extend `src/sase/axe/_chop_lifecycle_runner.py`, after it knows that every agent has
ended and has finalized the checkpoint.

- **The recheck.** Evaluate the job's trigger as a scheduled tick would. If it fires,
  run the script as a dry run and read its findings. A trigger that doesn't fire, or no
  findings, means the statement is true. A job without findings support counts as one
  finding for the project.
- **Wait for the code.** Don't judge until the checkout that the check reads contains
  every commit the run landed. A recheck that errors leaves the run open and tries again
  next tick. After six hours without an answer, send one notice.
- **Settle** through the core operation, with a short summary such as `715 → 402 lines`
  and the landed commits as evidence.
- **Know a crash from a failure.** An agent that vanished, was cut off by a restart, or
  never booted was interrupted. An agent that finished and reported failure is a miss if
  the item is still false. An agent that reboot recovery brings back still belongs to
  its run, so the run waits for it.
- **Tell Bryan once** when an item is set aside, the task pauses, or a run is stuck in
  the queue. Use ordinary notifications with stable keys. Each one names the bead and
  the next command.
- **Observe mode.** With `runs.observe: true`, the job launches exactly as it does today
  and needs no standing bead. SASE writes one line per tick with what the new path would
  have done and why, and one per ended launch with the verdict it would have given.
  `sase standing check --observed` arrives in `start`; here, write the records and a
  function that lists the differences.
- **Honest limit to document:** a docs refresh advances its own checkpoint, so its
  recheck proves that both agents finished, not that the docs are right.
- **Tests:** each verdict, a lagging checkout, a restart during a run, a second
  interruption, a pause that lands while a run is open, and notices that are not
  repeated.

### start: Check or start a standing task on request

- `sase standing check <id>` runs the check now, prints what is false, and starts
  nothing. `-o/--observed` prints the comparison records and the differences.
- `sase standing start <id> -w "<why>"` starts a run for a person. It skips the
  schedule, the trigger's threshold and the daily limit. It never skips the open-run
  rule, and a paused task prints its resume command.
- **For an agent, the same command creates a `ready` run** and returns at once with its
  ID. The agent's turn goes on. The existing TaskTriage gate asks Bryan and shows the
  reason and what the check said. This follows `decisions:gates-never-block`.
- Approving that gate ends in `sase bead work <run id>`. For a run, that must go through
  the scheduler's launch path: check again, close the run as `already_true` if there is
  nothing left to do, otherwise promote it and launch. If another run is open, the
  request keeps waiting and says why. Declining cancels the run.
- Refuse a second open request from the same agent for the same standing task.
- Document both commands on the reference page.
- **Tests:** a person's start and an agent's request end to end, approval after the
  statement became true, approval while another run is open, and decline.

### tui: Standing tasks in the TUI

Read `ace.md`, `tui.md` and both notes it links before you start.

- In the Beads list, show a standing task with its own glyph and state, and fold its
  runs under it. Unfolding shows the newest 20 and a count of the rest.
- In the detail and preview panes, show the statement, the state, the last check,
  today's count against the limit, set-aside items, and RUNS with the same marks as the
  CLI.
- A run's row in the Agents tab links to its run bead as other launch beads do.
- Offer pause and resume from the selected standing task. Update the footer, the help
  popup and `src/sase/default_config.yml` for any new key.
- Read runs off the UI thread and only for what is on screen.
- Finish with `just fix-tui-screenshots` and look at the changed images.

### bob-review: Runs you review in Obsidian

- **In sase,** add a small plugin hook for `runs.review: each`. It receives the standing
  bead, a title, the evidence and the recipe, and answers with the task it made or
  found. sase itself must not mention Bob. If no plugin provides the hook, the job
  reports an error and launches nothing. It never falls back to an unreviewed run.
- **In sase-bob,** implement the hook on `src/bob_sase/add.py`: the same steps as
  `sase bob add <bead> "<title>" --keep --agent --recipe <text>`. An open task, a draft
  and one awaiting review all count as existing, so the next run waits until Bryan
  finishes the review. Support a variant without `#agent`.
- Bob's own bead is the run, and Bob's flow closes it. SASE then judges it at the next
  check. If the item is still false, it counts as a miss. Keep that fact in the job's
  local state and pass it to the core decision.
- Show the core refusals for paused and closed standing tasks as clear rows in Bob's
  preview.
- Check early that a scheduler job can create such a task, since nobody has tried it
  yet. Use the repo's end-to-end fakes, not Bryan's vault.

> [!decision] glossary_entries Add this strand to the bob-cli glossary web, following
> its own format: _A SASE bead that keeps a statement true by starting agents when it
> becomes false. It isn't a recurring task, which belongs to you and makes its next copy
> when you finish it. A Bob task can be one run of a standing task. Finishing it leaves
> the standing task open._

### observe: Compare both jobs without changing them

- In the `gh:bbugyi200/bugyi-chops` repo, make `toobig_split` list every file over the
  limit as a finding, with its line count as evidence, and name the item on its
  proposal. Include files that its own cooldown skips. When an item is set aside,
  propose the next file. Keep working with a sase whose SDK has no findings.
- Confirm that athena runs a sase, sase-core and bugyi-chops that contain this work. If
  not, propose the update through `/sase_gate`. Agents don't install globally
  (`decisions:global-install-is-human-only`).
- In chezmoi, add `standing: file-size` to `toobig_split` and `standing: docs` to
  `refresh_docs`, both with `runs.observe: true`. Don't change scripts, prompts or
  schedules.
- **Done when** both jobs have written observe records and still launch as before. Note
  the time the comparison started on the phase bead.

### switch: Move both jobs to standing tasks

- Wait through `/sase_monitor` until the comparison has covered one full day. That gives
  about 144 split decisions. Docs may not come due that day, so replay its saved job
  results as well.
- List every difference and its cause. Expected causes are the daily limit, a set-aside
  item, and one open run at a time. Anything else is a bug: fix it and compare again. If
  it can't be fixed here, leave both jobs as they are and don't close this phase as
  done.
- Propose one `/sase_gate` with the comparison and the exact commands. It creates
  "Python files stay within 700 lines" in sase and "Docs match the code" in actstat,
  bob-cli, fleet, sase and sase-spotify.
- After approval, remove `runs.observe` from both jobs. Schedules and prompts stay the
  same. Removing the `standing:` lines is the undo until `require` lands. After that,
  the sunset flag must be off as well.
- **Prove it live:** one split run recorded, launched and settled; one docs run
  recorded; pause and resume tried on `file-size`; and one item checked by hand against
  its verdict. Put the evidence on the phase bead.

> [!decision] splits_per_day = twelve Set `runs.per_day: 12` on `toobig_split`.

> [!decision] splits_per_day = forty Set `runs.per_day: 40` on `toobig_split`.

> [!decision] land_unreviewed = no Set `runs.review: each` on both jobs, and show in the
> gate how many Obsidian tasks a day that would have meant. The docs update and polish
> steps then become one recipe for one task.

### bob-release: Keep bob-cli's daily release landing

- Add a `bugyi_chop_release_watch` check to bugyi-chops. The finding is: unreleased
  commits exist, and the scheduled `release.yml` attempts since the last release have
  failed or been cancelled for more than one New York day. The evidence names the
  failing job, the attempt count and the waiting commits. A paused train starts nothing;
  bob-cli counts it as paused unless `RELEASES_PAUSED` is exactly `false`. An
  unreachable GitHub is "can't tell".
- Configure it in chezmoi for bob-cli with `standing: release`, `runs.review: each` and
  a `run_every` of a few hours, so that a failed second attempt is noticed the same
  morning.
- The recipe first looks for an existing bead about the failure and works on that one.
  It follows `decisions:bob-cli-releases-ride-a-daily-train` in bob-cli: repair the
  cause and let the train publish. It never edits versions, tags or publishes by hand.
- Create "bob-cli's daily release keeps landing" in bob-cli through one `/sase_gate`.
- **Prove it** by replaying the attempts since December 16, which must produce one
  finding, and a day with a good release, which must produce none.

> [!decision] bob_cli_repairs = no Create the Obsidian task without `#agent`, so that
> nothing starts until Bryan tags it.

### require: Refuse scheduled agents without a standing task

- A scheduled job run whose result proposes agents, but which names no standing task,
  launches nothing. The job run records a clear error with the two steps that fix it:
  add `standing:` and run `sase standing new`. Tell Bryan once per job, not on every
  tick.
- Create the sunset flag with `sase flag new`. On, the default, refuses. Off launches as
  before, with the warning from `record`. Test both states.
- The rule covers only `proposed_launches` from scheduled jobs. A person's
  `sase axe job run`, mentors, hooks, Bob dispatch and recovery agents don't change.
- Check first that no enabled job on athena, apollo or the Mac would be refused.
- Update the scheduler pages. If the glossary decision is yes, add the strand's last
  sentence.

## Landing

The land agent checks the whole path once more on athena: `sase standing` lists every
standing task with a true state, a finished run shows its proof, and no scheduled job
launches agents without one. It triages the workers' `PROPOSED FOLLOW-UP:` notes.

Before it closes this epic, it records the return for the sponsoring bead:

```bash
sase bead return sase-26h -o done \
  -s "<one line: scheduled agents now start only through standing tasks>" \
  -v "Run sase standing, then sase bead show on the file-size task: runs show what was fixed." \
  -e <this plan's plan: ref> \
  -e research:202612/standing_tasks_for_scheduled_work/standing_tasks_for_scheduled_work__final.md
```

If a phase stopped early, return `partial` and say what is missing.

## Later, as separate work

- **"A sase release reaches PyPI every week"**, once `sase-264.1` lands. The run
  prepares the release and stops for your approval.
- **"Past days and weeks have summaries"**, for new notes only.
- **"Main branches pass CI"**, building on `ci_watch`.
- **"Delete the 3 largest unused features"** needs a different shape. A quota never
  becomes true, so it would never stop. A weekly list to pick from would fit.

Out of scope: required attachments, a new gate type, a second launch path, and
team-level bugs. Nothing on the standing bead is specific to Bob, which keeps team-level
bugs possible.

## Main risks

| Risk                                     | What limits it                                                                                          |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Moving two live jobs breaks them         | Observe mode, one compared day, a gate, and an undo in config                                           |
| A run that never settles blocks its task | Notices after six hours, and a person can cancel the run                                                |
| Machines on different versions           | No new event kinds. Update all three machines before `switch`; an older one still sends a +1 to triage. |
| Two machines run the same job            | Not supported, as today. Keep each job on one machine.                                                  |
