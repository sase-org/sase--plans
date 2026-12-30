---
tier: tale
size: medium
title: Keep one stuck agent from stopping `sase bead work`
goal:
  "`sase bead work` saves the unfinished work of an earlier agent and relaunches its
  phase, starts every other phase it can when one stays stuck, and says exactly what was
  in the way."
proposed_by: bbugyi200.athena.sase-297--review
proposed_with: codex/gpt-6.3-astra
bead: sase-297
status: done
---

- **BEAD:**
  [sase-297](https://github.com/sase-org/sase--beads/blob/main/pages/sase-297/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-297](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-297.md)
- **COMMITS:**
  - [8c17c67](https://github.com/sase-org/sase/commit/8c17c6782f7b817333cb35bfb5f2a1a0468b1b7f)
    — feat(bead): keep one stuck agent from stopping sase bead work

# Keep one stuck agent from stopping `sase bead work`

## What happened

`sase bead work bob-cli-1ax.1 -Y` on apollo ended with
`cleanup target 'bob-cli-1ax.1.2--mon-2' … did not report a verified stop (error)` and
started nothing. I ran the cleanup's own checks on apollo without changing anything, and
this is the cause:

1. The `just check` monitor of phase `.2` was stopped (exit -9) while workspace #10 held
   at least 30 uncommitted files. SASE pinned the workspace claim to protect them
   (`policy_reason: session_owned_dirt`). That part is right.
2. The relaunch has to delete that monitor turn. `_has_remaining_claim` in
   `src/sase/agent/names/_wipe_monitors.py` refuses when the claim is pinned:
   `monitor workspace is protected by a retained claim`. Nothing on this path saves the
   work and lets go of the claim, so every retry fails the same way.
3. `_terminate_live_artifacts` prints the barrier's generic `errors` and drops the
   reason in `unresolved`.
4. One refusal blocked removal of all 12 cleanup targets. In this case the monitor error
   also prevented the stop requests for the ordinary waiters.

The monitor had stopped long before. The message was wrong as well as vague. Relaunching
the phase from the TUI had failed earlier that morning with the same error, because both
paths share this cleanup. The fix therefore belongs in the shared cleanup, with more
resilience on top in `sase bead work`.

## Result

The same command now prints something like this and starts the five missing agents:

```text
Saved the unfinished work of bob-cli-1ax.1.2--mon-2 (workspace #10).
  Noted on bob-cli-1ax.1.2: ~/.sase/projects/…/rescue/202612/20261230T…-ws10-…/
✓ Launched 5 agents for epic bob-cli-1ax.1 — … (workspace 10; preserved 2 existing)
```

If a phase really cannot be cleared, the others start anyway and the command exits 1:

```text
Error: 2 agents were not started.
  bob-cli-1ax.1.2: workspace #10 holds unfinished work of bob-cli-1ax.1.2--mon-2 that
    could not be saved: <reason>
  bob-cli-1ax.1.land: waits for bob-cli-1ax.1.2
Fix the first one, then run: sase bead work bob-cli-1ax.1
```

## 1. Save the work, then release the workspace

Change the shared cleanup in `src/sase/agent/names/`. Put the new code in its own
module, for example `_wipe_held_work.py`, and keep its imports inside functions: this
package is in the TUI's startup imports.

Keep both monitor checks. `stop_monitors` calls `_verify` before the stop barrier, then
`verify_monitors` checks again under the lane locks. Let a retained claim pass the first
check and replace the latter's `settle_missing_member_claim` loop with the save and
release below. Keep the identity, stage, terminal state, custody and successor checks.
Hold the lane locks through final verification and removal.

For numbered claims whose owner directory is in the wipe plan, check custody before
stopping anyone and again before release. A runner can release its own claim on SIGTERM.
Only inspect a checkout while the same turn still owns it.

- Read claims with `ProjectMarkers` and turns with `read_turn` in
  `agent/bead_stop/turn_facts.py`. `get_claimed_workspaces` hides read failures as an
  empty list. Match the resolved owner directory and the full claim (project, workspace,
  workflow, patch, PID and timestamp) with `claim_owner` and `current_claim` in
  `turns/stop_hold.py`. A PID or timestamp alone cannot authorize a release.
- Find the repositories with `turn_checkouts` (`agent/bead_stop/checkouts.py`) and save
  each one with `refresh_repo_snapshot` (`workspace_provider/repo_snapshot.py`). Do not
  use `bead_stop/preserve.py` itself, because its record means "a canceled bead stopped
  this turn".
- Handle discovery errors explicitly. `turn_checkouts` reports a missing baseline for a
  turn with `run_started_at` even when a monitor inherited its checkout. For this wipe,
  accept an absent monitor baseline when the same-workspace starter supplies a valid
  one. Keep checking the whole checkout and nested repos. Never ignore a broken
  inventory or assume an unknown or inaccessible checkout is gone. Only verified absence
  of the checkout leaves nothing there to save.
- Record snapshots as they are made, keyed by turn, claim and repository. Recheck the
  source and read back cached payloads before trusting them on retry (reuse the checks
  in `workspace_provider/snapshot_readback.py`). A matching fingerprint alone cannot
  detect a corrupt pack. Refresh changed work and report each saved location.
- After every writer is confirmed dead and all required saves succeed, release through
  `settle_saved_workspace` with the discovered checkout and repos. Check its disposition
  and verify the exact claim is gone before removing directories. Abort on uncertain
  ownership or failed release. Keep marker and placeholder cleanup, but do not run
  `_release_artifact_workspace`'s unchecked release on these slots afterward. It could
  release a new occupant.

Two kinds of turn differ when a save fails:

- **Monitor or already protected turn:** keep the claim and turn directory. Pass save
  errors to `settle_saved_workspace` to retain even an initially unpinned monitor,
  verify the pin, and report this owner as stuck. Remove no directories in this batch.
- **Ordinary unpinned turn:** keep today's release with a warning only for a known
  checkout where workspace preparation will snapshot or refuse the unsaved work. Use
  `release_workspace` with the full claim, including `expected_pid` and
  `artifacts_timestamp`, and verify release. Passing an empty error list to
  `settle_saved_workspace` here would falsely certify that the save succeeded. That
  fallback cannot protect a separately opened repository outside the checkout. If
  coverage is uncertain, retain the claim as above.

A pin alone no longer refuses, but these still do, each with its own reason:

- the turn or its session is under active hijack custody, or a gate still owns the
  workspace and has not settled
- a restart will still bring the turn back (`RestartClaims`), including a monitor
  reserving the workspace for recovery (`restart_loss.followup_starter`)
- an interrupted command may still be running (`unconfirmed_stop_error`)
- a cancel is still saving the same work (`read_stop_hold`). Serialize with the cancel's
  `bead_stop.saved_work.saving` lock and recheck the hold under it
- a supervisor, child or joined tool run can still write. Use the read-only checks from
  `bead_stop/preserve.py` (`surviving_agent_processes`, `leftover_pids` and
  `joined_run_error(..., stop=False)`) even after the supervisor exits
- a follow-up agent runs outside the wipe plan
- a monitor claim cannot be tied to a verified monitor, even when `discover_monitors`
  missed it because both markers were lost, or a pinned owner has unreadable metadata

Every caller learns what was saved, also when a later step fails. `sase bead work` puts
it in a bead note (step 4). Other callers, such as a TUI relaunch, send the existing
`workspace-rescue` notification.

## 2. Say who is stuck and why

- Give each failure a structure: agent name, artifacts directory, reason. Carry it from
  `execute_wipe_plan` through `AgentNameWipeResult` to `ForcedReuseCleanupBatchError`.
  Track stops, releases, entry into removal and saved locations for the whole attempt,
  including successful earlier batches, session cleanup and residual retries in
  `_forced_reuse.py` and `_session_owners.py`. Preserve this information through
  `cli_work_cleanup_apply.py` even when `completed_names` is nonempty. That field counts
  missing names as completed and can miss partial removal on a shared error.
- Build the text from the barrier decision's `unresolved` items. They already contain
  the `detail` that Rust's `errors` strings leave out, so sase-core needs no change for
  this. When `detail` is empty, retain the stop status and the observation's
  `alive_after_stop` explanation. A missing or invalid decision still blocks the batch.
- Errors that `discover_monitors`, `discard_unstarted_stages` and `verify_monitors`
  raise for one turn must name that turn in the structure too. An error that belongs to
  no single turn keeps failing the whole batch.
- Print each reason once. When nothing was removed, say that instead of listing every
  untouched agent as a "remaining cleanup target". Report any agents already stopped
  even if their directories remain.

## 3. Try again, then go on without the stuck phase

Put the cleanup loop in a new module next to `cli_work_cleanup_apply.py`. Epic and task
launches both use it in place of their own revalidate-and-prepare code.

**Stale preview.** Give retryable changes before a wipe their own exception class.
Reread the assignees, take a fresh preview and revalidate, at most twice. Keep the
original launch close events so a concurrent cancel still wins. Unless `--yes-to-all` is
in effect, ask again for any newly destructive action or change in the confirmed owner,
generation, directory or bundle. `--yes` alone never authorizes cleanup. Keep task
ownership and clan generation changes as hard refusals even with `--yes-to-all`. Recheck
former owners, running retries and `joins_clan` on every pass.

**Stuck owner.** For an identified owner failure before release or removal, wait about
two seconds and retry once with fresh selection and verification. Never replay a
partially removed batch or treat a release, removal, registry or unscoped failure as
permission to skip a phase. Keep the existing recovery diagnostics in those cases.

**Still stuck, epic launched by bead ID.** Leave out the stuck phase and every phase or
land agent that waits for it, directly or through others. Go on with the rest:

- Match each failure to one logical `slot_id` by artifacts directory, then by session
  name. Fail the batch on ambiguous or missing matches. Both the legacy epic name and
  `.land` belong to the same land slot.
- Use the existing `EpicWorkPlan` waves, `waits_on`, `blocker_bead_ids` and land waits.
  Follow dependencies through preserved slots while keeping their owners. Drop only
  affected replacements. Keep all wait directives on the other segments. Handle
  `BLOCKED` rows before confirmation and on revalidation. `--dry-run` shows the blockers
  and the filtered prompt, does no cleanup and still exits 0.
- Protect existing waiters **before** sending stop requests. Today
  `_terminate_live_artifacts` stops all ordinary targets before `verify_monitors` or a
  save can fail. Verify all targets up front, then use dependency order for stop and
  save checks, deferring dependent stops until their prerequisites pass. Recheck each
  waiter just before stopping it in case it started running. Keep one final batch
  barrier and removal. If a late failure follows a stop, report that effect instead of
  claiming the waiter is untouched.
- Narrow slots, targets and launch names together, render the prompt again and repeat
  cleanup. Never reintroduce a dropped slot on a rescan. Bound the actual wipe to the
  confirmed paths in the remaining selection via `approved_dirs`, including stale
  container releases and retries. Today only tasks set `listed_only`, and a wipe follows
  parent and retry links beyond the selected names. Refuse any closure that would reach
  a skipped, preserved or unreviewed turn.
- Each narrowing must drop at least one slot. If nothing is left to launch because of
  blockers, fail and list the reasons even if some agents were preserved. Otherwise
  preflight names, preclaim and build segment environments only for the final launch
  set. Leave skipped assignments alone.

**Everything else keeps its current failure handling.** Never skip a blocked task
member. A same-swarm retry can still preserve running members and launch the rest. Keep
plan-file rollback and checkpoint rules intact. Make skipping an explicit, default-off
argument of `launch_epic_bead_work` that `cli_work_entry.py` enables only for epic IDs
without a `recovery_guard`. Scheduler recovery uses this entry point too and relies on a
guarded launch.

**Reporting.** `EpicWorkResult` gains the agents that were not started, with bead and
reason. Carry them through `normalize_epic_launch_result`. Keep `launch_state` as
`launched` when the selected subset starts. Report the skips and exit 1 at the CLI
boundary, outside the spawn rollback path. Real runs with skips print one `--json`
object with `ok: false`, `error` and `not_started`, retaining `launched` and the
launched and preserved names even when no one started. Distinguish this from a
successful dry run or an entirely preserved launch. A rerun keeps running agents.

## 4. Tell the next agent about the saved work

Capture the mapping from each approved turn directory to its slot's `expected_bead_id`
before cleanup removes the markers. A monitor may have no bead field of its own. Collect
saves on success and failure, deduplicating by manifest across overlapping wipe plans
and retries. Use `proj.append_note` under `bead_event_origin("host")` on the open launch
store. Identify partial saves as such and never claim a replacement started before it
did. If the bead is uncertain, report the location directly.

Include the note in the launch checkpoint. If a launch stops earlier, save the note on
the existing bead without committing provisional graph or assignment changes. Respect
plan-file rollback and `--no-push`. If the bead goes away on rollback or the note cannot
be saved, print the location on stderr (`--json` captures stdout).

```text
SAVED WORK: bob-cli-1ax.1.2--mon-2 left unfinished changes in workspace #10 on apollo.
SASE saved them during cleanup. Look at them before you redo that work.

In a checkout of bob-cli on apollo:
    git fetch origin && git unpack-objects -q < <dir>/snapshot.pack
    git diff --binary <base> <worktree_tree> | git apply --3way

<dir>/manifest.json describes the snapshot. SASE deletes it after 30 days.
```

- `<base>` is the manifest's only boundary commit. With none or several, name the
  manifest and leave the commands out. Shell-quote the pack path. Use the example with a
  clean checkout and the matching origin. A worktree diff omits staged-only content if
  the worktree differs from the index. For a distinct index, conflicts or operation
  state, point to `restore_git_snapshot` in a **disposable** checkout for full recovery.
  It replaces HEAD, the index and the worktree.
- Add one block per saved repository.
- I tested these commands on a snapshot with an edited file, a binary file, an untracked
  file and an unpushed commit, applied on top of a branch that had moved on.
- A note that cannot be written never stops the launch. Keep the normal launch
  checkpoint and publication requirements.

The default phase and task macros already ask for `sase bead read`, so the new agent
sees the note without a prompt change. SASE does not apply the changes by itself: files
that are dirty when an agent starts count as somebody else's and would not be committed.

## Decisions this keeps

- `decisions:rust-core-required`: sase-core still decides whether a workspace is
  released or kept, and whether the stop barrier opens. Python saves files, attaches
  reasons to agents and picks which agents to launch, as it does today.
- `decisions:stop-needs-a-request`: no new code sends a signal. The existing senders
  keep saving their request first.
- `decisions:canceled-bead-stops-agents`: a cancel that is still saving work keeps its
  workspace, and a canceled bead still starts nothing.

## 5. Tests

Extend the existing suites, with real Git repositories for everything that saves work.

- **The incident, end to end** (`tests/test_bead/`): an epic with two running phases,
  one phase whose session ends in a stopped monitor with a pinned, dirty workspace, and
  three waiting phases and a waiting land agent. Include `run_started_at` and a baseline
  on the starter only. Use a clone with a remote and one boundary commit so the note
  includes the commands. Expect the five launches, the released claim, the committed
  phase note, and that the note's commands restore the files.
- **Shared cleanup:** pinned and dirty, pinned and clean, checkout gone, a failed save
  of a monitor turn and of an ordinary turn, reuse of a snapshot on the second attempt,
  and each condition that must still refuse. Include a changed claim, an unreadable
  inventory, a corrupt cached pack, and a dead supervisor with a live child or joined
  run. Cover the TUI path through `wipe_names_for_forced_reuse` with its notification.
- **Going on:** a stuck phase next to an independent one, a stuck land agent, everything
  stuck, a second attempt that succeeds, and a stale preview with and without
  `--yes-to-all`. Check exit codes, JSON, selected preclaims and segment environments.
  Verify a failed prerequisite save leaves a live transitive waiter untouched, including
  when a retry link would pull it into the wipe. Test late refusal after partial removal
  (no retry, saved locations still reported), note failure under `--json`, and unchanged
  task, plan-file and guarded recovery behavior.
- **Existing tests that change on purpose:** the `retained` case and the `dirty` case in
  `tests/test_agent_name_wipe_monitors.py`, the land-agent case in
  `test_cli_work_epic_launch_cleanup_abort.py`, and assertions on the old error text.

## 6. Finish

- Document the behavior in `docs/reference/work-units/bead-work.md`: what happens to an
  earlier agent's unfinished work, which agents are skipped, the exit code and the JSON
  fields.
- Through `/sase_new_task`, file the slow name-registry rebuild if no bead covers it. It
  took 122 seconds of this launch on apollo and 65 seconds of one on athena. It delays a
  launch but does not break it, so it is not part of this plan.
- Run `sase tool run check`. After verification, record
  `sase bead return sase-297 -o done -s "<summary>" -v "<how to check>" -e "<commit SHA, SASE ref or https URL>"`
  (use `-n "<reason>"` instead of `-e` if no evidence is available), then close the bead
  with `sase bead close sase-297 --note "<what you verified>"`.

Leave apollo alone. Relaunching `bob-cli-1ax.1.2` there is `sase-296`.
