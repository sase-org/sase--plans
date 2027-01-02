---
tier: epic
title: Live view for the tools the header counts
goal: "Clicking any `tools:` chip opens a Live view with one row for every item the
  header counts. Each row says what is running, for which agent, why, how long it has
  run and how much longer it usually takes, and one more key opens its proc. Red in the
  header means something needs a look.

  "
research:
  - ref: research:202701/tools_live_view/tools_live_view__final.md
    why:
      Sets the Live view in the existing Tools tab, the fix-the-header-first order, the
      5th-95th percentile time range, the remind-then-require reason policy and
      enter-to-proc
decisions:
  reason_policy:
    ask: What should happen when an agent runs a tool without giving a reason?
    choices:
      remind: The run starts, and one line shows the agent the form with a reason
      require:
        The run is refused with the corrected command; callers that pass none break at
        first
    default: remind
    why: Callers can adapt first; requiring it is a follow-up once 90% of runs have one
    answer: remind
  overdue_is_red:
    ask: Should a run that takes longer than usual turn red and count as needing a look?
    default: false
    why: About one run in five ends outside its range, so red would cry wolf again
    answer: false
  history_enter:
    ask:
      Should enter open the proc or agent in History too, instead of focusing the
      details?
    default: true
    why: One key then means the same thing in both lists of runs
    answer: true
  queue_start_guess:
    ask: Should a queued run also show a guess of when it will start?
    default: false
    why: Nobody has tested that guess; its place in line and the slot holders are facts
    answer: false
  teach_reason_flag:
    ask: Add the reason flag to the `sase tool run check` guidance in lint_and_test.md?
    memory:
      - lint_and_test.md
    default: false
    answer: true
phases:
  - id: honest-header
    title: Header counts and the current Tools pane tell the truth
    depends_on: []
    size: medium
    description:
      "honest-header: one shared grouping rule for live runs, a calm queued chip,
      elapsed time from the real start, and the cursor, details and stop key of the
      Tools pane fixed to follow the highlighted run."
  - id: core-facts
    title: Reason, command and time range on every live run
    depends_on: []
    size: medium
    description:
      "core-facts: sase-core stores a reason per run and publishes reason, command, real
      start and time range on the live list; the silent limit becomes 3 minutes; stored
      commands get stronger secret redaction; sase mirrors the fields and moves the pin."
  - id: never-started
    title: Settle runs whose staged monitor was replaced
    depends_on: []
    size: small
    description:
      "never-started: a staged monitor that its starter replaced stops counting as a
      pending owner, so its reserved run settles as never run instead of staying live
      forever."
  - id: reasons
    title: Agents say why they run a tool
    depends_on:
      - core-facts
    size: medium
    description:
      "reasons: add `sase tool run -r/--reason`, carry it through every way a run
      starts, copy monitor reasons, remind agents that give none, and show the reason in
      the CLI and the Runs card."
  - id: proc-jump
    title: Enter goes to where a run runs, and never fails silently
    depends_on:
      - honest-header
    size: medium
    description:
      "proc-jump: one rule picks a run's proc or agent; Procs widens its scope for the
      jump, says so and restores it; a missing proc is reported; History uses enter for
      it."
  - id: live-view
    title: The Live view
    depends_on:
      - honest-header
      - core-facts
      - proc-jump
    size: medium
    description:
      "live-view: add Live as the first view of the Tools tab, with grouped two-line
      rows above a details panel, drawn from memory, and with screenshot tests for every
      state."
  - id: live-entry
    title: Chip clicks, leader key, docs and proof
    depends_on:
      - live-view
      - reasons
    size: small
    description:
      "live-entry: make each header chip its own click target, add `,t`, finish help and
      docs, check speed, and capture real screenshots as evidence."
proposed_by: bbugyi200.apollo.sase-2bf.plan
proposed_with: claude/opus
parent_bead: sase-2bf
decided_by: reviewer
decided_via: tui
create_time: 2027-01-02 07:05:25
status: wip
---

- **PROMPT:**
  [prompts/202701/tools_live_view.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202701/tools_live_view.md)

# Plan: Live view for the tools the header counts

Sponsoring bead: `sase-2bf`. Report:
`research:202701/tools_live_view/tools_live_view__final.md`. Its two mocks,
`tools_live_view__final_live.png` and `tools_live_view__final_jump.png`, sit beside it
in the research sidecar and are the visual target. Open that sidecar with
`sase repo open sase--research`, because `sase artifact read` does not serve PNGs.

## What you will see

Click a `tools:` chip, or press `,t`. Admin Center › Tools opens on **Live**:

```
 Live 7   History   Failures   Catalog                          athena · all projects

NEEDS A LOOK 1 ───────────────────────────────────────────────────────────────────────
 ⚒⚠ set -u; WS=/home/bryan/…            dev-1f.land--1   11d               never started
    no reason given
RUNNING 1 ────────────────────────────────────────────────────────────────────────────
▌⚒  check › test (scoped) 22/22         sase-2ax.1.3     54m  ━━━━━━━●━━   2–19m left
▌   Prove the modal split is safe before this phase is declared done
QUEUED 1  both check slots are in use ─────────────────────────────────────────────────
 ⚒◷ check  next in line                 dev-66.1.2        8m               then 3–23m
    Check the config-layer rename in sase-core
MONITORS 1  waiting on something other than a tool ────────────────────────────────────
 ⚙  waiting for 66.1.4 + 1.6            sase-2b9.1      3h03m              no estimate
    Resume this phase when both dependencies close
───────────────────────────────────────────────────────────────────────────────────────
 WHY  WHO  COMMAND  TIME  PROC   (the selected row in full)
 ⏎ its proc   a agent   v log   s stop   y copy id   / filter   [ ] view
```

(Shortened example; the real header would count what is listed.)

- `enter` opens the exact proc. `enter` there returns to the run.
- A run with no proc opens its agent instead, and the hint says `⏎ its agent`.

## Where the code or data disagrees with the report

The report's design stands. These points change how it is built:

1. **Only the header's count is wrong about queued runs.** The row chips, the header
   chip of a selected agent and the Runs list already check for a queued run before
   calling it silent. `top_bar.py` does not.
2. **Never-started runs need a different fix.** The report places it with the run
   reconciler. That code works. On athena the 11-day-old run belongs to a _staged_
   monitor that its starter later replaced with another handoff. The old launch file
   still exists, so `_pending_staged_monitor_owner` answers "pending" forever. The rule
   to fix is `evaluate_staged_owner_liveness`.
3. **A 3-minute limit alone would still turn healthy runs red.** A monitor's run is
   reserved before the agent's turn ends. In 30 days on athena, 31 of 479 such runs took
   over 3 minutes to start, and 6 took over 30. They need their own rule (below).
4. **Stored commands are not safe to show yet.** The redactor misses `GITHUB_TOKEN=…`,
   `AWS_SECRET_ACCESS_KEY=…`, the token after `Authorization: Bearer`, and passwords in
   URLs. Live would put them on screen all day.
5. **The Tools pane reads the database on the UI thread** when the cursor moves, when
   the filter changes and when stop is pressed.
6. **A failed proc jump also leaves its target behind**, so a later visit to Procs could
   jump to it.
7. **Shell commands get no time range.** The mock shows one, but past runs are matched
   by named tool, and the report tested named tools only. They show `no estimate`.

## Shared rules

**One grouping rule.** The header counts and the Live rows come from the same pure
function, so they cannot disagree. It folds a live child into its live parent, as the
header does today, then uses the first match:

| Order | Condition                                             | Group        | Words                               |
| ----- | ----------------------------------------------------- | ------------ | ----------------------------------- |
| 1     | Waiting for a slot                                    | Queued       | `next in line` / `N ahead`          |
| 2     | Created, owned by a monitor, under 30 minutes old     | Queued       | `starts when the agent's turn ends` |
| 3     | Created, anything else, younger than the silent limit | Running      | `starting`                          |
| 4     | Created, older than that                              | Needs a look | `never started`                     |
| 5     | No heartbeat for the silent limit                     | Needs a look | `lost contact 4m ago`               |
| 6     | Everything else                                       | Running      | its stage, or `stopping`            |

A plain monitor (the `⚙` chip) is a fourth group and comes from the same proc lanes the
chip counts.

> [!decision] overdue_is_red A run past every earlier run also matches Needs a look,
> with the words `longer than usual`, and counts in `⚒⚠`.

> [!decision] overdue_is_red = no It stays in Running, with `longer than usual` in amber
> where the time left would be.

**Elapsed time** starts when the command really started: the admission time if the run
queued, otherwise its running time. A queued row shows how long it has waited.

**Time range.** Take the last 30 finished runs of the same tool and definition from the
past 30 days (the rows `typical_duration_for` already selects). Keep those that lasted
longer than this run so far, and take their 5th and 95th percentiles.

- Needs at least 8 past runs, with 5 still in play. Otherwise `no estimate`.
- Past every earlier run: `longer than usual`.
- Words are always "usually" or a range, never a countdown to one number. Nothing acts
  on the estimate (`decisions:record-before-admit`).

**No feature flag.** No phase leaves half a feature visible: Live appears complete in
`live-view`, and each earlier phase improves what exists.

## Phase: honest-header

Repo: sase. This phase alone fixes the false red counts.

1. Add the grouping rule as a pure module under `src/sase/ace/tui/tool_runs/`. Return
   ordered groups of typed entries (run or monitor row, group, words, started time).
   `top_bar_tools_model` derives its counts and tooltip from it.
2. Add the queued chip `⚒◷ N` between `⚒` and `⚒⚠` in `ToolsIndicator`. Give the
   shared `waiting` style a calm slate hue instead of amber, so every surface agrees.
3. Replace the five copies of the elapsed calculation (`top_bar`, `header_chip`,
   `row_chip`, `links_suffixes`, `deck`) with one helper in
   `src/sase/tool/view_vocabulary.py`. Replace the scattered `60` fallbacks in the TUI
   with one constant of 180. The real limit still comes from the core.
4. Fix `_selected_identity()`. `OptionList.highlighted` is an index, so it always
   returns `None` today. Details, stop, log, copy, agent jump, the Failures list and the
   Catalog's run key must all follow the highlighted row.
5. Lay the live facts over the stored ones in the details and pass the current time.
   This is `sase-1yp`.
6. Move the pane's database reads off the UI thread: details load in the background
   behind `DetailPanelDebouncer`, filtering works on rows in memory, the 2-second file
   check runs in a worker, and stop loads its run in a worker. Re-check the highlighted
   run after each await. Stop acts on the run that was highlighted when the key was
   pressed, and names it.

Tests: every row of the grouping table, including both sides of each time limit; chip
counts against the group sizes; a queued run after an hour is never red; in a mounted
pane, move the cursor and check details, stop and copy each follow it. Update the
`tool_runs_header_*`, `tool_runs_rows_*` and `tool_runs_admin_*` goldens.

`sase-1ih.4` and `sase-1ih.5` are still open and add silent counts to tribe and clan
titles. Check their state first. If either landed, move it to the shared rule. Otherwise
leave a note on that bead naming the rule. Do not wait for them.

## Phase: core-facts

Repos: sase-core first, then sase in the same declaration so `sase-core-revision.txt`
moves past the sase-core commit (`decisions:rust-core-required`).

**In sase-core (`tool_run`):**

1. Add a nullable `reason` column through the existing additive-column path, without a
   schema version change. Accept it on begin. A nested run with no reason copies its
   parent's.
2. Publish on the live list: `reason`, `command`, `started_ts_ms` and `forecast`. Add
   `reason` to briefs and details. Old stores read as no reason.
   - `command` is the display argv as one line, at most 500 characters. For `sh -c CMD`,
     `bash -lc CMD` and similar it is `CMD`.
   - `forecast` has a status (`range`, `none`, `longer_than_usual`), low and high as
     total durations, the number of past runs, how many are in play, and the longest. A
     queued run is computed from zero.
3. Put the range rule in its own pure, tested function. Load each tool's durations once
   per call, as the typical time does.
4. Raise `TOOL_RUN_SILENT_AFTER_SECONDS` from 60 to 180.
5. Add to the stats report: direct agent runs, and how many have a reason. "Direct"
   means an agent started it with no parent run and no enclosing monitor or proc.

> [!decision] queue_start_guess Also publish a start range for queued runs. Sort the
> slot holders' ranges by low and by high, and take the entry matching the run's place
> in line. Publish nothing when any needed holder has no range, or when the place
> exceeds the number of slots.

**In sase:** mirror the fields on `ToolRunGlance`, `ToolRunBrief` and the detail views,
with the limit's default at 180. Strengthen `_redact_display_argv` to catch the four
cases above, any variable whose name ends in a secret word, and several secrets in one
argument. Use fake secrets in the tests. Apply it again when a command is shown, because
stored rows were redacted by the old rule.

Tests: column added to an old store; read of an unmigrated store; inheritance; range
edges (7 and 8 past runs, 4 and 5 in play, past the longest, queued); a binding round
trip; the command forms.

## Phase: never-started

Repos: sase-core (`staged_handoff/monitor_lifecycle.rs`), then sase
(`src/sase/tool/owner.py`), pin moved. If `core-facts` moved the pin first, use the
newer sase-core commit.

1. Give `evaluate_staged_owner_liveness` one more optional fact: the stage id that the
   starter's current stage or adoption receipt names. If that evidence is valid and
   names a different stage, the owner is not pending, with reason `stage_superseded`.
   Missing or malformed evidence keeps today's answer.
2. Observe that fact in `_pending_staged_monitor_owner`. The existing reconciler then
   sees a missing owner and a dead launcher, and settles the run as `launch_failed`,
   "command was not run". Clear the matching index row after the run settles.
3. First confirm from `sase agent readopt`'s code that a replaced stage cannot be
   readopted. If it can, keep such a stage pending and say so on the bead.

Tests: a replaced stage settles; a current stage, a held stage and unreadable evidence
stay pending; a second pass changes nothing. Do not edit athena's store by hand. The
next tool start there settles the old run.

## Phase: reasons

Repo: sase.

1. Add `-r/--reason TEXT` to `sase tool run`, in alphabetical order in the help.
   Collapse it to one line and redact it. Blank is a usage error. Cut it at 200
   characters. Describe it as what you want to learn, for example
   `-r "check the rename in sase-core"`, not `"run check"`.
2. Carry it through every way a run starts: foreground, `-H`, `-d`, the automatic
   detached path and its inline fallback, a monitor's reserved run, and a command that a
   monitor wraps (through a `SASE_TOOL_RUN_REASON` variable that agent launches clear
   like the other `SASE_TOOL_*` ones).
3. Copy a monitor's reason only when someone wrote it. Defaults such as `run command`
   and `finish check (joined run)` are not reasons. A joined run keeps its own.
4. Recording stays fail-open: a problem with the reason may lose the reason, never the
   record or the run. Send the field only when there is one.
5. Never ask a person. The Catalog's run key asks nothing.
6. Show the reason in `sase tool show`, `sase tool runs -j` and the Runs card, and the
   share of runs with one in `sase tool stats`.
7. Update the commands SASE itself prints or runs: the guard script
   `tools/require_tool_run` and its sase-core copy, escalation and refusal texts, and
   the inline examples in the `sase_monitor`, `sase_final` and `split_file` macro
   sources. The guard must stay plain `sh` with no dependencies
   (`decisions:guarded-recipes`).

> [!decision] reason_policy = remind A direct agent run without a reason starts normally
> and prints one line on stderr with the corrected command. Requiring a reason becomes a
> follow-up once `sase tool stats` shows 90% for a week.

> [!decision] reason_policy = require A direct agent run without a reason is refused
> before anything starts: exit 2, with the corrected command. Fix all of SASE's own
> callers in the same change, and let `SASE_TOOL_BYPASS` through. Read `sase_flags.md`
> first and put the refusal behind a `sunset` flag, so the old behavior stays reachable.

> [!decision] teach_reason_flag Add the flag to the "Run Verification Through
> `sase tool run`" section of `sase/memory/lint_and_test.md`, in one sentence and its
> example, then run `sase memory init`.

The memory note stays correct without that change, and the reminder teaches agents at
the moment they need it. That is why it is off by default.

Tests: each start path stores the reason; defaults are not stored; the reminder appears
once for a direct agent run and never for a person, a nested run or a monitor.

## Phase: proc-jump

Repo: sase.

1. Add one pure rule that picks where a run runs:
   - owned by a proc or monitor that Procs still lists, in any session: that proc;
   - otherwise its agent, through `reveal_tool_run_block`;
   - otherwise nothing, with the reason ("started by hand in a terminal").

   When the owner proc is gone from Procs, say so and point to `v` for the log.

2. Fix `ProcsPane.focus_proc_target`. Today it searches only the current session and
   fails silently. If the proc belongs to another session, or the filter hides it, lift
   that for the jump and show `widened to show this proc · resets when you leave`. Keep
   the saved scope and filter unchanged, and restore them when Procs is left. Pressing
   `a` or editing the filter makes the current state the user's own.
3. If the proc is not there, say so and drop the pending target.
4. `enter` on a run's proc returns to that same run, selected. Bare monitors and Command
   Line procs keep their current `enter`.
5. Change the hint line with the target: `⏎ its proc` or `⏎ its agent`.

> [!decision] history_enter `enter` in the Runs list uses this rule. Add `ctrl+d` /
> `ctrl+u` to scroll the details from the list, in `default_config.yml` and the keymap
> class. Failures and Catalog keep `enter` for focusing details.

> [!decision] history_enter = no The Runs list keeps `enter` for focusing details. Only
> Live uses the new rule.

Tests: a proc in this session, in another session, behind a filter, and pruned; a run
with no proc; scope and filter restored on leaving; no leftover target; the round trip
selects the same run.

## Phase: live-view

Repo: sase. New code goes in focused modules beside `tool_runs_pane_*.py`.

**Structure**

- Live is the first view and the default. Relabel Runs as **History**, and keep its
  internal id `runs` so saved state and links keep working.
- Live puts its list above its details, full width. The other views keep their layout.
- Live always covers the whole machine, so it shows no `A` key. `/` filters the rows in
  memory, shows `2 of 7`, and starts empty each time Live is opened from the header.
- A link to a run opens Live if the run is live, otherwise History.

**Rows**

- Groups in order: Needs a look, Running, Queued, Monitors. Empty groups are hidden.
  Needs a look, Running and Monitors are oldest first; Queued is in line order.
- Line 1: mark, tool and stage (or the real command for a shell run), agent, elapsed,
  bar, time left. Line 2: the reason.
- No agent shows `started by hand`. No reason shows a dim `no reason given`.
- The bar runs from zero to the high end of the range, with a dot for now and a second
  color for the likely finish. No estimate means no bar.
- As width shrinks, drop the bar first, then the stage count, then move the agent to
  line 2. Time left, elapsed and the words never drop. Color never carries meaning
  alone.

**Details**

| Line    | Shows                                                                                       |
| ------- | ------------------------------------------------------------------------------------------- |
| WHY     | The full reason                                                                             |
| WHO     | The agent (clickable), workspace, bead and project                                          |
| COMMAND | The full redacted command and the current stage                                             |
| TIME    | `9 in 10 of the last 30 runs took 4m–1h06m`, time spent queued, or why there is no estimate |
| PROC    | The proc (clickable), last heartbeat, and any monitor following the run (clickable)         |
| QUEUE   | Queued runs only: place in line, and who holds the slots and for how long                   |

A run in Needs a look gets one sentence that says what happened and what to do next.

**Behavior**

- Draw the first frame from the in-memory live list and proc lanes. A click or cursor
  move never waits for the database.
- Once a second, and only while Live is visible, update the rows whose text changed.
  Rebuild only when rows appear, leave or change group.
- Keep the selection by run or proc id. If the selected row leaves, select the row now
  in its place.
- A mouse click selects a row, and clicking the selected row opens it.
- `s` on a plain monitor says to stop it from its proc.
- Before the first load show `Loading…`. When nothing is live, say so and name the key
  for History. When the store is unavailable or the list is stale, or cut at 200, say
  that.

> [!decision] queue_start_guess A queued row shows `starts in about 5–40m` before its
> usual run time, and the QUEUE line calls it a guess.

Tests: rows equal the sum of the header chips for mixed, empty, nested, stale and
cut-off lists; selection survives a refresh and a finish; a hidden view does no work; an
open, a cursor move and a tick make no database call on the UI thread. Add goldens at
120×40 for mixed, queued selected, needs a look, no estimate, one run and empty, and for
the mixed state at 80 and 60 columns. Look at each one beside the report's mock.

## Phase: live-entry

Repo: sase.

1. Make each chip its own click target by tagging its text with its group. A click opens
   Live on the first row of that group. A click on the label opens the first row. It
   must also work in the compact header.
2. Add `,t` for Live: `LeaderModeKeymaps`, `default_config.yml`, dispatch, the command
   palette, and the `?` help. `,T` stays as it is.
3. Update the tooltip, the help popup, and the Tools section of
   `docs/reference/tui/machines-and-tools.md`, plus `procs-tab.md`, `tools.md` and the
   generated CLI and keymap pages (`just fix`). Explain what red means, what the range
   means and how often it misses.
4. Measure the open and the cursor move with the existing TUI performance tools. The
   target is a cursor move under 16 ms at the 95th percentile with 50 rows.
5. Capture real screenshots with `sase screenshot`: the header with its chips, Live, the
   proc after `enter`, and the return. Register them with `/sase_artifact` for the
   bead's evidence. If the machine has no queued or stuck run then, use a seeded test
   store and label the image that way.

## Verification, every phase

Run `just install-venv`, then `just fix`, targeted tests, and `sase tool run check`. In
sase-core also run `sase tool run check` from that checkout. When rendering changed, run
`just fix-tui-screenshots -- <selectors>` and inspect every changed image before
finishing. Phase workers record discoveries as `PROPOSED FOLLOW-UP:` notes.

## Landing

The land agent checks the result on athena. If athena does not run the landed code yet,
it offers Bryan one `/sase_gate` for the update. Then it checks:

- The header's chips add up to the Live rows.
- A queued check stays calm for its whole wait.
- The old `dev-1f.land--1` run has settled as never run.
- A chip click and `enter` land on the right proc, including one from another session.
- A new agent run shows its reason.

It deploys the changed skills from the merged tree (`sase skill init --force`, then
`chezmoi apply` if it was skipped), closes `sase-1yp` with the commit that fixed it, and
triages the follow-up notes.

Before it closes this epic, it records the return for the sponsoring bead:

```bash
sase bead return sase-2bf -o done \
  -s "Clicking a tools: chip opens Live: what runs, for which agent, why, how long and how much longer; enter opens its proc." \
  -v "Update sase, open a fresh TUI and click a tools: chip. Rows match the chips, queued runs are not red, and enter opens the proc." \
  -e <this plan's plan: ref> \
  -e research:202701/tools_live_view/tools_live_view__final.md
```

It adds the real screenshots as further `-e` evidence when they have a SASE reference.
If `sase-2bf` is still open after the return, it closes it with a note on what was
checked. If a phase stopped early, it returns `partial` and says what is missing.

## Later, as separate work

- Requiring a reason, if `remind` is chosen. The land agent files it with the 90% rule.
- Time ranges for shell commands, and ranges based on the current stage. The report
  found that stage-based ranges miss more often.
- `sase-1yq`, the elapsed time printed twice in one chip, stays its own bead.

## Main risks

| Risk                                       | What limits it                                                                      |
| ------------------------------------------ | ----------------------------------------------------------------------------------- |
| The header and Live drift apart            | Both use one grouping function, and a test compares them                            |
| A secret appears on screen                 | Stronger redaction lands before Live, and is applied again when shown               |
| A range is taken as a promise              | The words say "usually", the details say how many past runs, and nothing acts on it |
| A slow agent turn makes its run look stuck | Monitor runs get 30 minutes to start; about 1 in 80 took longer                     |
| A pending stage is settled by mistake      | Only valid evidence of a different stage counts; anything unclear stays pending     |
| Two phases move the sase-core pin          | The later one takes the newer commit                                                |
