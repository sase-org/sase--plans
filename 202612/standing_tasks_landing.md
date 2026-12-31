---
tier: tale
size: medium
title: Finish and land standing tasks
goal:
  Routines no longer crash on startup while a run is open, `sase standing` says when a
  run still waits for its first agent, and epic sase-26h.1 is closed.
proposed_by: bbugyi200.athena.sase-26h.1.land
proposed_with: claude/opus
bead: sase-26h.1
status: done
---

- **PARENT:**
  [202612/standing_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)
- **BEAD:**
  [sase-26h.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-26h/sase-26h.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-26h.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.land.md)
- **COMMITS:**
  - [234b2ad](https://github.com/sase-org/sase/commit/234b2ad03eeffd4200f269749a85e0e85b6f89b7)
    — fix(axe): load the standing modules before job threads start

# Plan: Finish and land standing tasks

Epic `sase-26h.1` works on athena. The land agent checked all 13 phases, the commits in
every repo, and the live runs. Two gaps are left. This plan closes them and then lands
the epic.

You don't need to repeat that verification. The follow-up notes of the phases are
triaged already, and the outcomes are in the last note on `sase-26h.1`.

## 1. Load the standing modules before the jobs run in threads

**The bug.** A routine runs its jobs in a `ThreadPoolExecutor`
(`src/sase/axe/_lumberjack_tick.py`, `_run_tick`). The standing modules are imported
inside functions, to keep them off the TUI's startup path. So after a restart, one
thread imports `standing_settle` for a job with an open run while another imports
`standing_launch`. Their imports form a cycle through `sase.task_types`, and Python
raises `_DeadlockError`. The error leaves the tick and ends the routine.

It happened five times on athena: `refresh_docs` on December 30 at 09:50 and 09:51, and
`run_every` on December 31 at 07:38, 07:39 and 07:40. Every `sase update` restarts the
routines, so it will come back.

Importing both modules at once in a fresh process fails in 9 of 12 tries. With both
loaded first, 12 of 12 pass. But the helpers they import later have the same problem:
`sase.agent.bead_stop.report` against `sase.agent.bead_stop.turn_facts` failed in 12 of
12 tries, even then.

**The fix.**

- Add a small module, such as `src/sase/axe/standing_preload.py`, with one function that
  imports `standing_launch`, `standing_settle`, `standing_observe` and
  `standing_refusal`, and every `sase` module that the `standing_*` modules import
  inside a function. Look at `_import_best_effort` in `src/sase/axe/source_skew.py`
  first and reuse it if it fits. One module that can't be imported must not stop the
  routine.
- Call it in `_run_tick` on the main thread, right before the thread pool starts. That
  is after the check for a running code swap, so nothing is imported in the middle of an
  update. Later ticks find everything loaded.
- Import the new module inside the function. `_lumberjack_tick` must not pull standing
  modules into anything that loads it. Add the new module and
  `sase.axe.standing_refusal` to the deferred list in
  `tests/ace/tui/test_app_import_budget.py`. Don't raise the cap.

**Tests.**

- In a subprocess: load `sase.axe.lumberjack`, call the function, then import the
  formerly lazy modules from several threads behind a barrier. No thread may fail.
- A guard that reads the source of the `standing_*` modules and fails when a
  function-level `sase` import is missing from the preload. Without it, the list goes
  stale with the next import.
- `_run_tick` calls the preload before it submits a job.

## 2. Say when a run still waits for its first agent

The epic's plan shows a `waiting` state ("queued 7h, machine is full") and asks that
`sase standing` show true states. Today a run whose agents are all in the queue reads as
`running`. On December 31 this was so for both open runs on athena, for two hours.

- Add `waiting` to `STANDING_STATE_STYLES` in `src/sase/bead/standing.py`, with its own
  glyph (`◌`) and yellow.
- Put one helper beside `checked_state` in `src/sase/axe/standing_inventory.py`. For a
  task in state `running` with a job on this machine, it finds the open run with
  `open_runs(routine, instance)`. If that run isn't a reviewed one and has not
  `seen_started`, call `look_at_agents`. If no agent has started, the state is
  `waiting`, and the reason names the run, how long it has waited, and `agents.waits`,
  or `queued_launches` when that is empty. In every other case, including a `gap` or an
  error, the state stays `running`. Import `standing_agents` inside the function.
- Use the helper in `_project_rows` and in `load_standing_detail`
  (`src/sase/axe/standing_detail.py`), so the CLI list, the TUI details and the preview
  agree. `load_standing_detail` already runs off the UI thread. A lookup takes 0.1 to
  1.3 seconds, so make it only for a run that is open and hasn't been seen to start.
- `standing_state_property` in `src/sase/ace/tui/widgets/artifacts/beads_standing.py`
  takes the detail's state only for `open`. Let it do so for `running` too.
- This stays in Python (`decisions:rust-core-required`): the state comes from this
  machine's scheduler files and live processes, like `checked_state` today.
- In `standing_rows`, sort `waiting` right before `running`.
- The folded Beads list and `sase bead show` keep saying `running`. The epic asked for
  that, and they have no scheduler facts.

A failed check has a similar gap. `sase standing` puts `bob-cli-1bi` on top as
`check_error · check_failed`, but the script had said "cannot tell yet: no release
attempt has tried bob-cli-1bj". In `last_scheduled_check`, when a run ended as
`check_error` and its result has a report, use the text of the report's first `headline`
block as the summary. Keep the state `error`.

**Tests.** Extend `tests/test_bead/test_standing.py` and
`tests/ace/tui/test_standing_tasks.py`. `AgentWorld.queue` in
`tests/_standing_agents_helpers.py` makes an agent look queued. Cover: all agents
queued, one agent started, a lookup with a gap, a reviewed run, and the headline of a
failed check.

**Docs.** In `docs/reference/work-units/standing-tasks.md`, add `waiting` to the state
table ("Details only") and to the paragraph that says an active run reads as `running`.
Read `docs_writing.md` first. Read `ace.md` and `tui.md` before you change the TUI file.
Run `just fix-tui-screenshots` for
`tests/ace/tui/visual/test_ace_png_snapshots_artifacts_standing.py` and look at any
image that changes.

## 3. Check and land

1. Run `sase tool run check`. If the venv has an old Rust core, run `just install-venv`
   first. With a core older than the pinned revision, three tests in
   `tests/test_axe_standing_launch.py` fail for that reason alone.
2. Run `.venv/bin/sase standing` against the live state and compare its rows with
   `sase agent list`.
3. Run `sase bead epic-symbols sase-26h.1`. It listed nothing when this plan was
   written. Resolve anything it lists now, or move it to a later bead that is still
   open.
4. Record the return for the sponsoring bead. It must come before the epic closes:

   ```bash
   sase bead return sase-26h -o done \
     -s "Scheduled agents now start only through standing tasks, with a record and a second check for every run" \
     -v "Run sase standing, then sase bead show sase-29k: its runs show what was fixed. Refusing jobs without a standing task starts with the next sase update." \
     -e plan:202612/standing_tasks.md \
     -e research:202612/standing_tasks_for_scheduled_work/standing_tasks_for_scheduled_work__final.md
   ```

5. Close the epic with `sase bead close sase-26h.1 --note "<verification>"`. The note
   says what you verified here and points to the lander's note for the 13 phases, the
   integration review and the follow-ups. Never use `--force`.
6. Run `just symvision`.
7. Set `status: done` in the frontmatter of `202612/standing_tasks.md` in the plans
   sidecar. `sase bead read sase-26h.1` prints its path.
8. Look at `sase-26h`. If it did not close together with the epic, close it with
   `sase bead close sase-26h --note "<what you verified>"`. It has no parent of its own.

Closing doesn't wait for this work's commit, its push or CI.

## Not part of this

- **A landed fix waits for `sase update`.** A run gets its verdict only when the primary
  checkout has its commits, as the epic's plan chose. Overnight that took over seven
  hours. `sase-2a2` tracks it.
- **The refusal of jobs without a standing task is not live yet.** It landed in
  308499974a and starts on athena with the next `sase update`, which only Bryan runs
  (`decisions:global-install-is-human-only`). All three jobs that launch agents name a
  standing task already, so nothing will be refused.
