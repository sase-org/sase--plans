---
tier: tale
size: medium
title: Finish fast `,x` cleanups and land sase-29f.1
goal:
  On athena, a `,x` cleanup of a finished agent in the sase project takes under 10 s
  instead of 12 s or more per turn, an index `gc` cannot undo a kill or wipe, and
  sase-29f.1 and sase-29f are closed.
proposed_by: bbugyi200.athena.sase-29f.1.land
proposed_with: claude/opus
bead: sase-29f.1
status: done
---

- **PARENT:**
  [202612/fast_relaunch.md](https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md)
- **BEAD:**
  [sase-29f.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-29f/sase-29f.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-29f.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.1.land.md)
- **COMMITS:**
  - [8d18d79](https://github.com/sase-org/sase/commit/8d18d79d2050f22bca69f74e20647964c8c567e5)
    — perf(agents): stop cleanups from indexing a whole project per deleted agent

# Finish fast `,x` cleanups and land sase-29f.1

The land agent of `sase-29f.1` checked all six phases, their notes, the source and the
commits. The phases did what they reported, and every safety rule of the epic plan
(`plan:202612/fast_relaunch.md`) holds. One goal is not met in real use: cleanups of
finished agents still take far longer than 10 s. This plan fixes that, moves the last
callers onto what the epic added, and then closes the epic.

## What is still slow

Live cleanups on athena after commit `9da5c0c0bb`, from
`~/.sase/logs/tui_launch_timing.jsonl` on 2026-12-31:

| Cleanup                      | Total | `side_effects` |
| ---------------------------- | ----- | -------------- |
| single kill                  | 17 s  | 13 s           |
| bulk kill naming two agents  | 43 s  | 39 s           |
| bulk kill naming two agents  | 67 s  | 62 s           |
| 28 dismissals                | 211 s | 208 s          |
| bulk kill, number not logged | 433 s | 429 s          |

`delete_agent_artifacts` calls `_resolve_waiters_before_artifact_delete`
(`src/sase/ace/tui/actions/agents/_killing_utils.py`). When the agent completed, that
function builds `build_wait_dependency_index` for the agent's whole project before it
looks for a waiter. It does so for every deleted folder, even when nobody waits for the
agent. For `gh_sase-org__sase` (20,035 run folders) one build takes 6.4 to 6.8 s of CPU.
Listing the folders and looking for open waiters takes 0.3 s.

The benchmark of the `prove` phase did not show this, because `--copy-home` puts its
targets into the nearly empty `bench` project.

This cost is older than the epic. `sase-1vs` reported the slow cleanups in November
without a cause, and now has a +1 that names it.

## Step 1: build the wait index only for a waiter that needs it

In `_resolve_waiters_before_artifact_delete`:

- Build the index at the first open waiter that
  `_waiting_marker_references_deleted_dependency` matches, and only where it is used:
  for an armed follow target, and for `_ready_data_for_completed_dependency` after the
  success gate. Use one local helper for both. Reuse its result for the later waiters of
  the same deletion.
- Do not share an index between two deletions. The next one must see that the previous
  agent is gone, as it does today.
- Keep everything else: the order of the loop, the handling of a failed build, the
  memoized dependencies, the bead gates, and the deletion after the waiters.

Add to `tests/test_agent_dismiss_artifact_cleanup.py`: no build when no waiter names the
agent, no build when an unrelated waiter is open, exactly one build for two waiters that
name it, and both of those released. The existing waiter tests must pass unchanged.

## Step 2: move the last callers onto the small update

- `_persist_marked_agent_group_save` in `_marking.py`, the fallback for payloads without
  a known transaction in `src/sase/ops/commands/_agent_cleanup.py`, and the
  `publish_dismissal` branch of `persist_bulk_kill_side_effects` in
  `_kill_persistence.py` call `update_dismissed_agent_artifact_index(added=added)`. The
  identities are already on disk at that point, as the function requires. Keep each
  caller's error handling.
- Leave `auto_dismiss_completed_agent`, `_record_dismissal` in
  `src/sase/agent/running.py` and `_persist_dismissed_agent` as they are. The epic plan
  keeps their `added=` sync.
- Update the expected calls in `tests/test_agent_artifact_dismissed_save_audit.py` and
  correct its comment on `_remove_dismissed_index_entries`: the wipe uses the small
  update, and forces a full sync only when a removal is not proven. Move the mocks in
  `test_agent_group_revival_e2e.py`, `test_agent_marking_save.py`,
  `test_agent_kill_bulk.py` and `test_ops_commands_agent_persist.py`.

## Step 3: guard `sase agent index gc`

`_handle_agents_index_gc` in `src/sase/agents/cli_index.py` reads the identities, checks
every bundle for up to a minute, and then replaces the dismissed table without the
generation guard. A kill or wipe in between is undone. It also leaves no verified
starting table, so the next cleanup pays for one full sync.

- After the rebuild, call `sync_dismissed_agent_artifact_index_report` with the given
  index path, `force=True` and no active-tier maintenance. Drop the separate load,
  replace and reconcile calls of that path. The dry run stays as it is.
- Keep every key of the JSON output. Add what is missing to
  `DismissedProjectionSyncReport`: the number of identities, the skipped bundles, and
  the core's full reconcile counts. A forced sync rewrites the whole table, so
  `dismissed_rows_replaced` is the number of rows before it, from
  `agent_artifact_index_status`.
- When the sync fails, print why and exit with 1. Do not print a success line.
- This removes the last product caller of
  `replace_agent_artifact_index_dismissed_agents`. Delete the Python wrapper and its
  facade entry, and let the tests that use it call
  `update_agent_artifact_index_dismissals`. The core binding stays, so no core change
  and no pin move is needed.

Test with real stores: a dismissal and a wipe that land while `gc` verifies the bundles
both survive, and a small update right after `gc` runs no full sync. Follow
`test_paused_startup_sync_cannot_undo_a_cleanup_or_a_wipe` in
`tests/agent_artifact_index_lifecycle/test_small_updates.py`, which pauses a full sync
in the same way.

## Step 4: let the benchmark see this cost, and measure

- In `tests/perf/bench_agent_relaunch.py`, a copied home puts its targets into the
  copied project with the most run folders, and uses that project's copied spec file. A
  generated home keeps `bench`. The launch prompt stays without a project tag. Check
  that `refused_programs` is 0 and that nothing outside the copy is touched.
- Run it before and after with the same benchmark code. Take the "before" from a
  worktree of the commit this work starts on, through `--source-root`:

  ```bash
  just bench-agent-relaunch --copy-home ~/.sase --states warm \
    --kinds finished,session --at-once 1,4 --output <file>
  ```

  The copy needs about 3 GB and is deleted at the end. Never run a kill, wipe or rebuild
  against the live home.

- Goals: every cleanup under 10 s, launches under 30 s alone and 60 s for four. If a
  launch turns out slower with targets in a large project, find the stage. Fix it here
  if the cause is as small and local as step 1. Otherwise report it as described below.
- Update `docs/contribute/perf-runbook.md`: add these numbers, say that the earlier
  table used a small project, and explain what a long `side_effects` stage means now.
  Update `tests/perf/README.md` for the new target project.

## Checks

Run `just fix`, then `sase tool run check`. Do not run `just check-full`
(`decisions:check-full-is-explicit`). Run the new and changed test files on their own
first. Symvision needs the linked `sase-bob` checkout: open it with
`sase repo open sase-bob` before the check, or it reports pragmas that are fine.

## Step 5: land the epic

Do this in the same turn, after the check passes. Nothing here waits for this work's own
commit.

The follow-ups are already triaged in the notes of `sase-29f.1`. Do not file them again.

1. If a goal is still missed, say by how much in the notes below. A miss that needs more
   than this plan goes through `/sase_new_task`.
2. `sase-1vs`: close it with the measured numbers and the cause if a single warm cleanup
   takes 5 s or less, of which 2 to 3 s is the start of Python. Otherwise add a note
   with the numbers and leave it open. `sase-wy` already has its note and stays open.
3. Run `sase bead epic-symbols sase-29f.1`. It listed nothing on 2026-12-31. Resolve any
   entry that appears, or re-key it to a bead that is still open and needs it.
4. Record the return on the Bob bead before closing the epic:

   ```bash
   sase bead return sase-29f -o done \
     -s '<result with the measured cleanup and launch times>' \
     -v 'Restart the TUI, press ,x on a finished agent and submit, then compare the kill and launch procs in sase proc list.' \
     -e f6d73807d8 -e 9da5c0c0bb -e dcfe340eaf -e 8897c5522b
   ```

5. `sase bead close sase-29f.1 --note "<verification>"`. Say what steps 1 to 4 changed
   and measured, that all six phases were checked against the source, and that the notes
   of the epic hold the outcome of each follow-up. Never use `--force`.
6. Run `just symvision`.
7. Set `status: done` in the frontmatter of the epic's plan file.
   `sase bead read sase-29f.1` shows its path under EPIC PLAN.
8. Read `sase-29f`. It should have closed together with the epic. If it is still open,
   check that the return is recorded and close it with
   `sase bead close sase-29f --note "<what was verified>"`. It has no parent bead.
