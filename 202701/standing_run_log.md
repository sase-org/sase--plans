---
tier: epic
title: A log for standing tasks
goal: "Every standing task has one log of its runs. It says what each run worked on,
  which agents did the work, how it ended, and why if it wasn't fixed. The CLI, the TUI
  and the bead page show the same log, and agents can read it as JSON.

  "
research:
  - ref: research:202701/standing_task_run_log/standing_task_run_log__final.md
    why:
      Makes the log a list of runs, fixes the stored record before showing it, and sets
      the periods, the surfaces and their order
decisions:
  placement:
    ask: Where should standing tasks live in the TUI?
    choices:
      section: At the top of the Beads pane, above Tasks
      tab: In a fourth top-level tab; more room, but a whole tab for seven rows
    default: section
    why: Seven rows don't fill a tab. Both use the same log, so a tab can come later.
    answer: section
  crash_retry:
    ask:
      Should a run whose agent crashed before its first reply stop counting as a miss?
    default: true
    why:
      Three SASE crashes count as misses today, and two of them set bob-cli's docs
      aside.
    answer: true
  list_layout:
    ask: May `sase standing` get a shorter layout and new states such as `set_aside`?
    default: true
    why: A stuck task shows as `open` today. The JSON keeps every field it has.
    answer: true
  absorb_beads:
    ask: Should this epic also fix sase-2az, sase-2b0 and dev-5v?
    default: true
    why: Without these fixes, the log would repeat their wrong results.
    answer: true
phases:
  - id: core-record
    title: Room in the bead store for causes and reviewed verdicts
    depends_on: []
    size: medium
    description:
      "core-record: in sase-core, add an optional cause to contributions, store a
      reviewed run's verdict in its bead's type fields, call a run fixed whenever its
      items are gone, and return when each set-aside ends."
  - id: endings
    title: Save how each agent ended on its run
    depends_on:
      - core-record
    size: medium
    description:
      "endings: save every run agent's ending as a contribution when it ends, keep a
      small marker when an agent is dismissed, and judge runs from what was saved."
  - id: causes
    title: Say why a run was not fixed
    depends_on:
      - endings
    size: medium
    description:
      "causes: name the cause of every ending that is not done, give a crash before the
      first reply a free retry, publish reviewed verdicts, and fill in the runs that
      exist already."
  - id: core-log
    title: One log function in sase-core
    depends_on:
      - core-record
    size: medium
    description:
      "core-log: add standing_log, which returns each task's state and what needs a
      person, plus runs, pauses and set-asides grouped by recency, with counts and a
      cursor."
  - id: cli
    title: sase standing log
    depends_on:
      - core-log
      - causes
    size: medium
    description:
      "cli: add sase standing log in text and JSON, shorten sase standing, and show an
      AGENTS section on every run."
  - id: tui-section
    title: A Standing section in the Beads pane
    depends_on:
      - cli
    size: medium
    description:
      "tui-section: list standing tasks first, with a state, a reason and marks for the
      last ten runs, and let runs unfold to agents that Enter opens."
  - id: tui-log
    title: The log in the TUI details
    depends_on:
      - tui-section
    size: medium
    description:
      "tui-log: replace a standing task's property table with its log, and show the
      agents and the cause on a run."
  - id: pages
    title: Published pages that stay true
    depends_on:
      - cli
    size: medium
    description:
      "pages: refresh a run's page and its standing task's page whenever the run
      changes, keep finished runs in bulk refreshes, and render the page from the same
      log."
proposed_by: bbugyi200.athena.sase-2ax.plan
proposed_with: claude/opus
parent_bead: sase-2ax
decided_by: reviewer
decided_via: tui
create_time: 2027-01-01 15:06:00
status: wip
---

- **PROMPT:**
  [prompts/202701/standing_run_log.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202701/standing_run_log.md)

# Plan: A log for standing tasks

A **standing task** is a bead whose title should stay true, such as "Python files stay
within 700 lines". A **run** is one attempt to make it true again. This plan gives every
standing task a log of its runs, with the agents, commits and beads inside each run.

The record comes first. SASE stores every run today, but not which agents worked on it
or why it failed, and some results are wrong. A nicer view of that data would mislead
you.

The design comes from the lead report,
`research:202701/standing_task_run_log/standing_task_run_log__final.md` (snapshot
`file:explicit:d450786d58b69fb20d0bdbaf`). It delivers bead `sase-2ax`.

**Two things only you can do:**

- **Before January 12, run `sase update` on athena once `causes` has landed.** The
  scheduler then fills in the agents and causes of the 13 finished runs. Agents' files
  are deleted after 14 days, so a later update can miss some of them.
- **Whenever you like, run `sase standing resume bob-cli-1b5`.** bob-cli's docs are set
  aside until January 8 because SASE crashed twice. They can crash again until
  `sase-26p` is fixed.

## What changes from your requirements

| You asked for                      | This plan                                        | Why                                                                    |
| ---------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------- |
| A log of all agents and task beads | **A log of runs**, with agents and beads inside  | A flat list of agents can't say whether the problem is gone            |
| Detail by recency                  | Recency, **but an unsolved problem never folds** | A stuck item from last week matters more than this morning's success   |
| One standing task's log            | **Also one log across all of them**              | It answers "what ran overnight?"                                       |
| _(not mentioned)_                  | **A cause on every run that wasn't fixed**       | It is the biggest gap in the real data                                 |
| _(not mentioned)_                  | **A `set aside` state with its end date**        | bob-cli's docs are stuck for a week, but show as `open`                |
| _(not mentioned)_                  | **Nothing new in Obsidian**                      | Runs you review already have a Bob task; the rest would fill the vault |

## Where the code changed the report's design

- **No new record for a reviewed verdict.** An older sase-core can't read a store that
  holds an event kind it doesn't know. So the verdict goes into the bead's type fields,
  as the pause state already does. Every version can read those.
- **The cause must not raise the contribution's schema version.** Readers refuse any
  version but 1. They ignore an extra optional field.
- **Dismissing leaves a marker.** `try_delete_agent_artifacts`
  (`src/sase/core/agent_cleanup_execution.py`) already saves clan facts just before it
  deletes an agent's files. The ending is saved in the same place, so a quick dismissal
  can't win a race against the worker that publishes it.
- **A reviewed run's agent owns its bead.** Contributions are for followers today. The
  FOLLOWERS list, which sase-bob also reads, must leave the owner out.
- **Agents' turns aren't counted.** The report's mock-up says "3 turns". Nothing stores
  that number, so the log shows how long the agent took.

## What you will see

The IDs and causes are real, and the lists are shortened.

```text
$ sase standing
Standing tasks · 7 open · 1 needs you

  ⊘ set aside until Jan 8  bob-cli  Docs match the code                     bob-cli-1b5  ◐◐
      SASE crashed in both tries · sase standing resume bob-cli-1b5
  ● running 25m            sase     Python files stay within 700 lines      sase-29k     ✗✓✗◐✓✗✓✓✓●
  ○ not due                actstat  Docs match the code                     actstat-1
      57 commits observed; threshold is 100
  ✓ true · checked 13:46   bob-cli  bob-cli's daily release keeps landing   bob-cli-1bi  ◐✓
```

```text
$ sase standing log sase-29k
⟳ Python files stay within 700 lines                                            sase-29k
  ● running 25m · 23 items still found · 5 of 12 runs today · checked 14:26 on athena

NOW
● 14:27  running      test_agent_artifact_marker_path_passing_audit.py  708 lines   sase-2b4
         toobig-eq    opus 25m    working

TODAY  4 runs · 3 fixed · 1 interrupted
✓ 11:08  fixed        test_artifacts_beads_loading.py   710 lines → ok              sase-2aw
         toobig-ep    opus 1h51m  19a7254  split the Artifacts Beads loading tests…
✗ 04:54  interrupted  test_agent_queue_field.py         1029 lines → ok             sase-2al
         toobig-em    opus 37m    383e8c0  split the agent queue field tests…
         The fix landed, but its agent was dismissed before the check

YESTERDAY  3 runs · 1 fixed · 1 missed · 1 interrupted
◐ 09:21  missed       cli_work_task.py  2nd try         888 → 892 lines             sase-29x
         toobig-ek    opus 35s    SASE crashed before the agent replied

EARLIER THIS WEEK  2 runs · 1 fixed · 1 interrupted
✓ Dec 30  fixed        _loading_delta_scaled.py          810 lines → ok              sase-29s
✗ Dec 30  interrupted  plan_research_host.py             No agent started            sase-29r

Older runs: sase standing log sase-29k -b <run>
```

| Level        | Where                                        | Question                 |
| ------------ | -------------------------------------------- | ------------------------ |
| 1. All tasks | `sase standing`, or the TUI section          | Does anything need me?   |
| 2. One task  | `sase standing log <id>`, or the TUI details | What has it been doing?  |
| 3. One run   | `sase bead show <run>`, with **AGENTS**      | What happened this time? |
| 4. One agent | The Agents tab, or the agent's page          | What exactly did it do?  |

### How detail fades with age

| Part                    | Shows                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------- |
| **Now**                 | The open run, its agents and what it waits for, and requests that wait for your approval    |
| **Unsolved**            | Older runs that would fold, if the last check still finds their item                        |
| **Today and yesterday** | A line per run and per agent, plus the cause. The newest three runs always get this detail. |
| **Earlier this week**   | The five days before yesterday, one line per run                                            |
| **Older**               | One line per month: runs, fixed, missed, interrupted                                        |

- A run belongs to the day it started, in local time.
- Pauses, resumes and set-asides are entries too, because they explain the quiet times.
- A check that finds nothing gets no entry. The header says when the last one ran.
- "Unsolved" needs the last check, not only the history. `plan_research_host.py` failed
  on December 30 and was never retried, but it is no longer over the limit.

## Rules for every worker

- `sase-2ax` came from a Bob task whose instructions say: make sure you explore the
  sase, bob-cli and sase-bob repos. Look at the parts your phase touches before you
  change them.
- Never edit files in Bryan's Bob vault. Read-only `bob query` is fine.
- Open every other repo with `/sase_repo` and read its `AGENTS.md` first.
- Shared rules belong in sase-core (`decisions:rust-core-required`). A sase phase that
  calls a new binding also moves `sase-core-revision.txt` past the commit that adds it.
- Add no bead event kind, and no value that an older reader refuses.
- Show projects by name, never by directory key (`decisions:project-labels-never-keys`).
  Docs runs have the key `gh_bobs-org__bob-cli` as their item and title today.
- Causes can end up in a public bead store. Save one cleaned line, never a traceback, a
  prompt or a full path.
- Recorded verdicts stay as they are. Add the cause beside them.
- Words, glyphs and colors for runs live in one module that every surface uses. Extend
  `src/sase/bead/run_presentation.py` and `STANDING_STATE_STYLES`; don't add copies.
- Update `docs/reference/work-units/standing-tasks.md` with what your phase changes,
  after reading `docs_writing.md`. Read `lint_and_test.md` before you finish in sase,
  and run `sase tool run check` in every repo that has it.
- Epic workers don't create beads. Write a `PROPOSED FOLLOW-UP:` note on your phase
  bead.

> [!decision] absorb_beads Read `sase-2az`, `sase-2b0` and `dev-5v`
> (`sase bead read -P dev dev-5v -r "<why>"`) before the phase that fixes each. If
> someone launched one first, build on what it landed.

> [!decision] absorb_beads = no Leave the verdict rule to `sase-2az`, the retry rule to
> `sase-2b0`, and both page repairs to `dev-5v`. `endings` and `causes` still save
> endings and causes, and `pages` only changes how the Runs section looks.

## Phases

### core-record: Room in the bead store for causes and reviewed verdicts

Work in `crates/sase_core/src/` of sase-core, with bindings in `sase_core_py`.

- **Cause.** Add an optional `cause` with a `kind` and a `text` to
  `BeadContributionWire` and its request. Keep `kind` as text, so a later value still
  loads and survives a rewrite. `text` is one line of at most 160 characters. Clean it
  on write: keep only the last part of an absolute or home path, and refuse line breaks.
  Keep the schema version at 1.
- **Fixed means gone.** In `decide_standing_verdict` (`axe_chop/standing.rs`), a run
  whose items no longer appear in the check is `fixed`, also when an agent was
  interrupted (`sase-2az`). An interrupted run whose item remains keeps today's rules,
  and a run nobody started stays `already_true`.
- **Reviewed verdicts.** Add one operation that stores the verdict on a closed bead that
  works on a standing task and isn't a `run` bead. It writes the type fields
  `run_verdict`, `run_item`, `run_missed_items` and `run_verdict_closed_at` through an
  ordinary `issue_updated` event. Only the host may call it, the given close time must
  be the bead's current one, and repeating it changes nothing. Ordinary updates can't
  change these fields. A verdict whose close time doesn't match counts as none.
- **Set-aside ends.** The start decision also returns when each set-aside item comes
  back.
- **Tests:** both store backings; a cause with a path, a line break and an unknown kind;
  each verdict case; a bead that was reopened and closed again; and an update that keeps
  the verdict fields unchanged, as sase-bob's text update does.
- **Prove old readers work:** read a store with both additions using the released
  `sase-core-rs` that sase's `pyproject.toml` names. Put the result on your phase bead.

### endings: Save how each agent ended on its run

An agent of a run has only a launch bead, so `save_after_exit`
(`src/sase/bead/contributions.py`) skips it today.

- **One collector.** Given a run bead, return one contribution per agent that has ended:
  its full name, outcome, model, start, end, tries, commits, and one sentence. The
  sentence is the agent's own if it left one, and else the subject of its first commit.
  Build it on the turns that `look_at_agents` finds, so later turns after a monitor,
  gate or restart belong to the same agent. It covers `run` beads and the beads of
  reviewed runs.
- **When an agent ends,** the existing detached worker saves its contribution. It acts
  only when the launch bead is a run on a standing task and the agent is over for good.
- **When an agent is dismissed or killed,** write a small ending marker in its directory
  just before its files are deleted. Do it only for agents with a launch bead. It must
  be a quick local write, and a failure must never stop the deletion.
- **On every tick,** `tend_open_runs` saves what is missing, and settling a run saves
  the rest in the same store lease. Saving twice changes nothing.
- **Judge from what was saved.** `_endings` in `src/sase/axe/standing_agents.py` reads
  `done.json`, then the marker, then the contribution. Only an agent that none of them
  knows is interrupted.
- **Owners aren't followers.** Leave a bead's owner out of FOLLOWERS and out of
  `load_followers(...).to_wire()`, also on a machine that has none of its files. Check
  `src/bob_sase/contributions.py` in sase-bob: an Agent Card must not count one agent
  twice.
- **Tests:** dismiss a finished agent before the run is judged, and the run is `fixed`;
  dismiss the first of two agents while the second works; kill an agent in the queue; a
  worker that never ran; an agent that continues after a monitor; and an owner seen from
  a second machine.

### causes: Say why a run was not fixed

- **Causes of an ending.** Save one of these kinds, with a cleaned detail where there is
  one:

  | Kind                   | When                                                | Shown as                              |
  | ---------------------- | --------------------------------------------------- | ------------------------------------- |
  | `crashed_before_reply` | The runner failed and the provider produced nothing | SASE crashed before the agent replied |
  | `never_started`        | It was stopped or dismissed before it got a slot    | Dismissed while still in the queue    |
  | `stopped`              | Somebody stopped it while it worked                 | Stopped by a person                   |
  | `failed`               | It replied and then failed                          | The agent failed: _detail_            |
  | `vanished`             | Its process is gone and nobody asked for that       | The agent vanished                    |

- **"Produced nothing"** means no reply text and no tool calls, in the turn or in an
  archived try. All three crashes so far left an `error_report.md` and no
  `live_reply.md`. If the error didn't come from SASE itself, such as a provider that
  refused to start, say "The agent failed before it replied" instead.
- **A free retry.** An agent that failed before its first reply makes the run
  `interrupted`, not `missed` (`sase-2b0`). The core still counts a second interruption
  in a row on the same item as a miss, so nothing retries forever.
- **Publish reviewed verdicts.** `_judge` in `src/sase/axe/standing_settle.py` also
  stores the verdict on the bead. Later decisions read it there first and use the local
  file only as a fallback. Copy verdicts from the local file to beads that lack one.
- **Fill in existing runs.** Once per run, the tick looks at finished runs of the last
  14 days that have no saved agents. It uses the files that are left and the dismissed
  bundle. When those can't tell how an agent ended, save nothing. Remember each run that
  was looked at, so that a tick stays cheap.
- **Tests:** rebuild the 13 finished runs of `sase-29k`, `bob-cli-1b5` and `bob-cli-1bi`
  as fixtures without private text. Their causes must come out as 7 fixed, 2 without an
  agent, 1 where the agent fell short, and 3 crashes. `sase-2al` counts as fixed there,
  although its recorded verdict stays `interrupted`. `core-log`, `cli`, `tui-log` and
  `pages` use the same cases.

> [!decision] crash_retry = no Save and show the cause, but keep counting the run as a
> miss.

### core-log: One log function in sase-core

Add `standing_log` beside `bead/standing.rs`, and bind it. It has no clock and no access
to scheduler files: the host passes those facts in.

- **In:** the time and time zone, a limit, an optional cursor, and one source per
  standing task. A source holds the store path, task ID, project key and name, the daily
  limit, the last check, and what the host knows about the open run. The last check has
  its time, machine, answer (`true`, `false` with items, `not_due` or `unknown`) and
  reason.
- **Out, per task:** the state and its reason, when it was checked and where, set-aside
  items with their end, the last ten results, totals, today's count, and what needs a
  person with the command to run.
- **States,** first match wins: `closed`, `paused`, `error`, `in_review`, `checking`,
  `waiting`, `running`, `set_aside`, `true`, `open`. `checking` means that the agents
  are done but the result isn't in, and `in_review` that a person has to finish the
  review. `set_aside` means that every item the last check found is set aside. `missing`
  and `unavailable` stay with the host, which alone can see them.
- **Needs you:** paused, error, set aside, a request or review that waits for a person,
  and a run without a verdict after the time at which SASE sends its notice.
- **Out, as a log:** the periods from the table above, each with counts, entries and how
  many it leaves out, plus the cursor for older runs. The cursor is a run ID. Several
  sources give one log across tasks with only now, unsolved, today and yesterday.
- **A run entry** has its state, times, items, which try it is since the item was last
  fixed, whether a person reviews it, the evidence before and after, its agents, and its
  cause.
- **Causes of a run** come from its agents. When all of them finished, a miss says "The
  agent said done, but the check still failed". An old `interrupted` whose items are
  gone says "The fix landed, but its agent was dismissed before the check".
- **"ok" or "agents finished".** A job that names no items only proves that its agents
  finished. Return that as a flag, so no surface calls such a run "ok".
- **Pauses and resumes** come from the task's event history. Set-asides come from
  replaying the verdicts, so nothing new is stored for them.
- **A page mode** leaves out everything that changes with the clock or the machine: the
  newest 20 runs with absolute dates, then months.
- **Tests:** the 13 cases; a quarterly job with one old run; midnight and the yearly
  clock changes; a second machine that knows no check; paging to the oldest run without
  a gap or a repeat; and 5,000 runs in at most 300 ms in a release build. Record the
  measured time.

### cli: sase standing log

- **The command.** `sase standing log [ID]` takes a bead ID or a job name, as `check`
  does. Without one it covers today and yesterday for every standing task, and counts
  the tasks without a run.

  | Option            | Meaning                                      |
  | ----------------- | -------------------------------------------- |
  | `-b`, `--before`  | Only runs older than this run                |
  | `-f`, `--format`  | `text` or `json`                             |
  | `-n`, `--limit`   | The most runs to list one by one; default 40 |
  | `-P`, `--project` | Project to use when a job checks several     |

- **JSON** is the core's answer with exact times, full IDs, agents' full names, counts
  for folded periods, and the cursor. An agent sees the whole shape without loading
  every run.
- **One adapter** gathers the host's facts for all surfaces. Put it beside
  `standing_detail.py`. "The last check" must be the newest scheduled one that gave an
  answer; a tick that an open run held back is not one.
- **Replace the old state rules.** `standing_state`, `checked_state` and the facts in
  `standing_detail.py` give way to the core's answer, so that there is one set of rules.
- **`sase standing`** becomes one line per task, as shown above, with what needs you
  first and a second line only where there is a reason. `-f json` keeps its array and
  every field, and adds the new ones.
- **AGENTS on a run.** `sase bead show` and `sase bead read` list a run's agents with
  outcome, model, duration, commits and cause, and the JSON has the same. It replaces
  FOLLOWERS there. While a run is open, this machine adds the agents that still work.
- **Lead people there.** The RUNS section of a standing task ends with the `log`
  command. The help and the notices name it, too.
- Lines must stay readable at 80 columns, without color, and when piped. Long paths lose
  their start, not their file name.
- **Tests:** text and JSON for the 13 cases, both widths, no runs, a paused task, a
  request, a review, a closed task, an unknown ID, and a machine without the job.

> [!decision] list_layout = no Leave the text, the states and the order of
> `sase standing` as they are. Only the `log` command shows the new states.

### tui-section: A Standing section in the Beads pane

Read `ace.md`, `tui.md` and `tui_perf.md` first.

- **The section** comes before Tasks and says how many tasks need you. Standing tasks no
  longer appear under Tasks or in its count. Each one has two lines: the title with its
  project, then the state, the reason and the marks for its last ten runs. Tasks that
  need you come first.
- **Folding.** `l` on a task shows its runs, and `l` on a run shows its agents. `h`
  folds one level. The newest 20 runs and the count of older ones stay as they are.
- **Enter** on an agent goes to it through `_follow_agent_ref_to_agents_tab`, which also
  finds archived agents. On a task or run it opens the preview, as today. `z` still
  pauses and resumes.
- **Filters** apply to the section as they do to Tasks. A filter that matches a run or
  an agent shows it under its task. Without standing tasks there is no section.
- **Keep it fast.** Ask for all summaries in one call in the snapshot worker, never on
  the event loop. Compare pane load and `j`/`k` latency before and after with the steps
  in `tui_perf.md`.
- Update the help popup and footer, `bead-tui.md` and the standing screenshots. Look at
  every changed screenshot, in a narrow and a wide window.

> [!decision] placement = tab Build the same rows and folds as a top-level Standing tab
> with the log beside them, and leave only a pointer to it in the Beads pane. Give the
> tab its own key, footer and help.

### tui-log: The log in the TUI details

- **A standing task** shows its log where the property table is now: the header, then
  the periods as in the CLI, in color. The ID, dates and other properties move below it
  under "Details". Show what is known at once and fill in the rest when the worker
  returns, as `BeadDeliveryLoader` does now, without moving the scroll position.
- **A run** shows what it worked on, the evidence before and after, its agents and its
  cause before the properties.
- **The preview reader and the prompt's bead card** use the same log.
- An open run updates while you watch. The state in the list and in the details must
  never disagree, so both come from the same answer.
- **Tests:** the 13 cases, a change of selection while a load runs, a narrow pane, and
  screenshots of a running, a set-aside and a true task.

> [!decision] placement = tab Show the log in the new tab. The Beads pane keeps its
> property table.

### pages: Published pages that stay true

`dev-5v` has two causes, and refreshing alone doesn't fix the second.

- **Refresh when a run changes.** When the scheduler records or settles a run or saves
  an agent's ending, render the pages of that run and its standing task into the store
  it has leased, in the same commit. Don't write to the clone under the primary
  checkout. A page that can't be rendered must never fail the run.
- **Keep finished runs.** `IssueDetailIndex.resolve`
  (`src/sase/bead/cli_detail_resolution.py`) never fills in the run history, so a bulk
  refresh drops every finished run. Build it from the issues it already holds.
- **Repair old pages.** The same refresh also renders any of the task's newest 20 runs
  whose page still says `open`.
- **The page** shows the log in page mode: the newest 20 runs with agents, causes and
  links, then one line per month. It says nothing about the last check, which changes
  without a commit.
- Measure what a refresh adds to a tick on the real sase store, and keep it to a few
  seconds.
- **Tests:** a run from start to verdict, with both pages checked after each step; a
  bulk refresh before and after that changes nothing; a failed render; and one test that
  compares the run IDs, results and causes of the CLI, the TUI and the page for the same
  task.

## Landing

The land agent first checks that athena runs the landed code. If it doesn't, it offers
Bryan one `/sase_gate` for the update. Then it checks on athena:

- `sase standing log` gives the right cause for all 13 finished runs.
- `bob-cli-1bj` says `missed` and `bob-cli-1bs` says `fixed`, also on a second machine.
  That machine says that it can't know the last check.
- `sase standing` shows a set-aside task with its end date. If none is set aside by
  then, a test store will do.
- The page of `sase-29k` lists its runs, and no finished run's page says `open`.

It triages the workers' `PROPOSED FOLLOW-UP:` notes. For each of `sase-2az`, `sase-2b0`
and `dev-5v` that this epic fixed, it records the return with the commit and closes the
bead.

Before it closes this epic, it records the return for the sponsoring bead:

```bash
sase bead return sase-2ax -o done \
  -s "<one line: every standing task has a log of its runs, with agents and causes>" \
  -v "Run sase standing log sase-29k, then open Artifacts > Beads in the TUI: both show the same runs, agents and causes." \
  -e <this plan's plan: ref> \
  -e research:202701/standing_task_run_log/standing_task_run_log__final.md
```

If a phase stopped early, return `partial` and say what is missing. The CLI phase is the
smallest useful version, so everything up to it must work without the TUI and the pages.

## Later, as separate work

- **`sase-26p`** is the cause of the crashes, and **`sase-2a2`** is why a landed fix can
  wait hours for its verdict. Both are filed and stay separate.
- Starting a run from the TUI, cost per run, summaries written by AI, the verdict in
  Obsidian, and a pointer to the log in agents' prompts. In the one retry after a real
  miss, the agent found the earlier run by itself.

## Main risks

| Risk                                          | What limits it                                                                          |
| --------------------------------------------- | --------------------------------------------------------------------------------------- |
| Evidence about old runs expires               | `causes` comes before every view, and the update is due by January 12                   |
| A crash message reveals something private     | The core cleans every cause, and only one line is stored                                |
| An older SASE can't read the store            | No new event kind and no new schema version, checked with the released version          |
| A free retry hides an agent that always fails | Two interruptions in a row on an item count as a miss, and the cause is shown each time |
| The log slows down the TUI or the scheduler   | Time limits in `core-log`, `tui-section` and `pages`                                    |
