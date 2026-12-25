---
tier: tale
size: medium
title: Finish and close the epic that stops a canceled bead's agents
goal:
  An agent that a person edits and relaunches still stops when its bead is canceled, the
  epic's tests pass on every Python SASE runs on, the bob-cli docs describe the stopping
  chip, and epic sase-249.1 and its task sase-249 are closed.
proposed_by: bbugyi200.athena.sase-249.1.land
proposed_with: claude/opus
bead: sase-249.1
status: done
---

- **BEAD:**
  [sase-249.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-249/sase-249.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-249.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-249.1.land.md)
- **COMMITS:**
  - [87312d3](https://github.com/sase-org/sase/commit/87312d38169c699d415a46d2402b379aa03813a6)
    — fix(bead): stop an agent that a person relaunched when its bead is canceled

# Plan: Finish and close epic sase-249.1

The land agent of `sase-249.1` checked all six phases, the child epic `sase-249.1.3.1`
and their notes against the code. The feature works and is on master. Three small gaps
that the epic caused are left. This plan fixes them and then closes the epic, because
nothing else resumes the landing.

Bead for all commits: `sase-249.1`. Governing decisions:
`decisions:canceled-bead-stops-agents`, `decisions:rust-core-required` (the rule in
`sase-core` stays as it is; this only records the right input for it) and
`decisions:global-install-is-human-only`. No memory note changes.

## 1. Keep the launch bead when a person edits and relaunches an agent

**The gap** (proposed by `sase-249.1.1`, note 2). Every member of a research swarm
records `launch_bead_id`, but only one names the bead in its prompt. When a person
relaunches another member from the TUI, the new agent records no launch bead. The core
rule then finds nothing for it, because its clan fallback ignores clans whose members
record launch beads. Canceling the bead leaves that agent running.

Two TUI actions do this, and both reach `sase run` with `allow_force_reuse` in the
payload:

| Action                                               | Name in the new prompt     | Agent it stands for |
| ---------------------------------------------------- | -------------------------- | ------------------- |
| Kill and edit (one or several agents), wait relaunch | `%id(!name, …)`            | `name`              |
| Retry and edit (`_retry_edit_agent`)                 | `%id(<base>.r<N>, …)`, new | `<base>`            |

`sase agent restart`, automatic retries, the hijack start-over and `sase bead work`
already keep the launch bead. Do not change them, and make sure that they do not get it
twice: `plan_force_reuse_launch` is shared with restart and hijack.

**The fix.** In the `allow_force_reuse` branch of
`src/sase/main/query_handler/_launch.py`, before `apply_force_reuse_launch` wipes any
name, work out one environment per prompt segment:

1. Take the segment's explicit `%id` name. Find the agent it stands for as in the table,
   with `find_named_agent(..., include_dead=True)`. Split `.r<N>` with a helper next to
   `src/sase/agent/names/_retry.py`, which owns that spelling.
2. Read its live `agent_meta.json` and pass it to `relaunched_launch_bead_env` in
   `src/sase/agent/launch_bead.py`. That function already treats a person's relaunch as
   a launch on purpose, so relaunching after a cancel is still allowed.
3. Merge the result into that segment's `segment_extra_env`. A retry has no force-reuse
   plan, so the list has to be built for it too.

Add nothing for a segment when:

- its prompt names a bead (`bead=`), because the runner records that one itself
- the agent is not found, or it recorded no launch bead
- the agent was in a clan and the segment names another clan, or none

A lookup that fails must never fail the launch. Log it and go on without the launch
bead. Keep the lookup in a small module of its own under `src/sase/agent/`, imported on
use, so that TUI startup does not grow (`tests/ace/tui/test_app_import_budget.py`).

**Tests**, in `tests/agent/test_force_reuse_launch.py` or a new file beside it:

- a killed swarm member relaunched under its own name
- several members relaunched from one prompt with several segments, each with its own
  bead
- a retry named `<base>.r1`, and a retry of that retry
- a relaunch after the bead was canceled, which must run
- a prompt with `bead=`, another clan, an unknown agent, and a lookup that raises
- one test through the core rule: cancel the bead after the relaunch, and the verdict
  for the relaunched member is `stop`

Also add one sentence to "Canceling a bead" in
`docs/reference/work-units/bead-lifecycles.md`: an agent that a person edits and
relaunches from the TUI keeps the bead of the agent it replaces.

## 2. Make one test pass on every Python

`test_what_survived_a_kill_is_named` in `tests/test_bead_stop_runner_trees.py` reads
`signal.pidfd_send_signal` directly. It fails with `AttributeError` on a Python built
without that function, such as apollo's (epic note 1). The code under test is fine:
`_pidfd_signal` in `src/sase/agent/_user_kill_tree.py` falls back to `kill`.

Run the test in both ways that a kill can be refused:

- **pidfd:** today's version, skipped when `signal.pidfd_send_signal` or `os.pidfd_open`
  is missing.
- **kill:** pass `terminate_agent_processes` a `kill=` that raises `PermissionError` for
  the child. An injected `kill` skips pidfd, so this runs everywhere.

To check it on this host, run the file once more with a throwaway pytest plugin outside
the repository that deletes `signal.pidfd_send_signal`. Today that gives exactly one
failure. Afterwards it must give none, with the pidfd case skipped.

## 3. Correct the bob-cli docs

Open `bob-cli` with `/sase_repo`, and read its `AGENTS.md` and its `docs.md` memory note
first. In `docs/agents.md`, section "Agent chip", this is no longer true:

> A closed owner line (`[x]` or `[-]`) shows no chip; its link stays.

It should say that a done line (`[x]`) shows no chip, and that a canceled line (`[-]`)
shows `◌ stopping` while its dispatch run is unfinished and no chip after that. Link to
bob-plugins' `docs/agent-stops.md` the way the section links to `agent-chips.md`. Run
that repository's docs check.

## 4. Verify

- Run the tests from parts 1 and 2, all `tests/test_bead_stop_*.py` and
  `tests/test_bead_cancel_*.py`, `tests/test_launch_bead.py`, the restart and hijack
  start-over tests, and `tests/ace/tui/test_app_import_budget.py`. They do not depend on
  each other, so split them into groups that run side by side.
- Then run `just fix` and `sase tool run check`.

Failures that are known and not from this work:

- `tests/test_gate_staged_adoption.py` and
  `tests/test_escalation_adoption_clan_member.py` cannot import `_continuation`, which
  also breaks `tests/test_contract_manifest.py`. Commit `8861fd5378` caused it and
  `sase-23j` owns the repair. Do not fix it here.
- Three tests in `tests/core/test_disk_footprint_inventory.py` fail while
  `XDG_CACHE_HOME` is set (`sase-22r`).
- symvision rejects five `sase-bob` pragmas until `sase repo open sase-bob` has been run
  in the workspace (`sase-20b`).

## 5. Close the epic

Do this in the same turn as the code. It does not wait for a commit SHA, a push or CI.
Never use `--force`. The land agent has already filed or declined every
`PROPOSED FOLLOW-UP:` note and recorded that on the epic, so create no further tasks for
them.

1. Read `sase-249.1` and `sase-249` again. If either has a new note, deal with it first.
2. `sase bead epic-symbols sase-249.1` listed nothing on 2026-12-25. If it lists
   something now, wire the symbol up, make it private or delete it, and remove its
   `Justfile` line.
3. Record the return on the sponsoring task. It has to come before the close, because
   `sase-249` requires a return and closes together with this epic:

   ```bash
   sase bead return sase-249 -o done \
     -s "Canceling a task or bead now stops every agent launched for it" \
     -v "Cancel a running #agent task in Obsidian: its chip shows stopping, then the Agent Card reads Dropped and sase agent list no longer shows its agents" \
     -e plan:202612/canceled_bead_stops_agents.md \
     -e research:202612/canceled_task_stops_agents/canceled_task_stops_agents__final.md
   ```

4. Close the epic. The note should name what this plan fixed, its test results, and
   these results of the land agent on `7ee70b9fa2`:
   - All six phases and the child epic match the plan and the reviewer's decisions, and
     no phase left a `NO COMMIT` note.
   - 640 tests of the epic in `sase`, its 78 cancel tests in `sase-bob` and 78 tests in
     `bob-plugins` pass. The Master Gate on `89d09add89`, which has every commit of the
     epic, passed completely.
   - The 45 other commits since the epic began need nothing from it. Most only split
     test files.
   - `bead_cancel_checks` runs on athena without errors. No person has canceled a bead
     there since the update, so no real agent has been stopped by it yet.

   ```bash
   sase bead close sase-249.1 --note "<the points above>"
   ```

5. Run `just symvision`.
6. Set `status: done` (now `wip`) in the frontmatter of
   `plan:202612/canceled_bead_stops_agents.md`. Open the plans sidecar with
   `/sase_repo`.
7. Read `sase-249`. The epic's close should have closed it. If it is still open, check
   that its return is recorded and close it with
   `sase bead close sase-249 --note "<what was verified>"`. It has no parent, so the
   landing ends there.

Tell Bryan at the end:

- Canceling a bead or a Bob task already stops its agents on athena and apollo, where
  the installed `sase` and `sase-bob` contain the feature. The relaunch fix from part 1
  needs one more `sase update` there.
- The Mac's `sase` is older than the feature (`a1c6dd9a2`), so its agents do not stop
  until it is updated. Agents must not install SASE globally.
- The first real cancel is worth watching, because no real agent has been stopped yet.
