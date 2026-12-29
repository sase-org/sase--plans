---
tier: tale
size: medium
title: Let a reboot wait until SASE has finished its own work
goal:
  sase reboot waits for a watched check that is committing and for runners that are
  still closing down, and the epic sase-252.1.8.1 is closed.
proposed_by: bbugyi200.athena.sase-252.1.8.1.land
proposed_with: claude/opus
bead: sase-252.1.8.1
status: done
---

- **PARENT:**
  [202612/planned_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/planned_reboot.md)
- **BEAD:**
  [sase-252.1.8.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-252/sase-252.1.8.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-252.1.8.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.1.land.md)
- **COMMITS:**
  - [81c9918](https://github.com/sase-org/sase/commit/81c991868a17f2efcddc31a783ed20230a834e25)
    — fix(reboot): wait for settling monitors and exiting runners before ordering

# Let a reboot wait until SASE has finished its own work

This finishes the landing of `sase-252.1.8.1` (`plan:202612/planned_reboot.md`). The
landing check found the epic complete except for two gaps in one promise: before it
reboots, `sase reboot` waits up to three minutes for work that SASE itself is finishing.
Fix both, then close the epic. The last section has the closing steps.

## What is wrong

**1. A watched check that is committing blocks the reboot.** A verify monitor can carry
a prepared completion. When its check passes, the monitor's supervisor makes the host
commit, which can take minutes. During that time the saved `monitor_state` is already
`completed`, but the proc is still active and its supervisor is alive.

- `TurnRecords.is_command` accepts only `running` and `lost`, so `_live_groups` in
  `src/sase/reboot/inventory.py` skips the turn.
- `_read_inventory` then finds an active proc without a turn and reports "Cannot match a
  watched command to its turn. Check sase monitor list."
- So the preview refuses to restart. If a check passes while a reboot is already
  waiting, the operation gives up after five looks and rolls back.

I reproduced the refusal with the fixtures of `tests/test_reboot_preview.py`, using a
monitor with `monitor_state` `completed` and a proc that is `running`. The same happens
while a finished monitor starts its ordinary follow-up agent. No commit is cut off, but
the person gets a refusal and wrong advice instead of a wait. `_monitor_state` in
`src/sase/agent/bead_stop/turn_facts.py` already treats such a monitor as finishing.

**2. The order can overtake a runner that is closing down.** A turn leaves the inventory
as soon as `done.json` exists. Its runner still has to release the workspace and send
the completion notice. In three measured runs of the end-to-end test, the order went out
0.1 to 0.4 seconds after `done.json`, and the runner exited after about 0.65 seconds. A
runner that gets the shutdown signal in between skips the notice, and nothing sends it
later. So the user may never hear about the agent that the reboot just waited for.

## Changes

Keep both changes in the Python code. The core already has the rule for a finishing
turn, and every frontend goes through the same `run_reboot`. This follows
`decisions:rust-core-required`. No core change or pin move is needed.

### A settling monitor counts as finishing

1. In `src/sase/reboot/records.py`, add a property for a monitor whose command has ended
   but whose settlement has not: `monitor_state_is_terminal` is true, the state is not
   `lost`, and the turn has neither `stopped_at` nor a result. `_finish_member` in
   `src/sase/monitor/supervise_finish.py` writes in that order. Read its process
   identity from `monitor_supervisor_identity`, as for a running command. Leave
   `is_command` and `has_other_owner` alone, because the scan after a boot depends on
   them.
2. In `src/sase/reboot/inventory.py`, keep such a turn if its supervisor belongs to this
   boot, and count its proc as matched.
3. In `Reader.look_at` (`src/sase/reboot/_facts_reader.py`), only for the live
   inventory, describe it as a started agent turn in the phase `finalizing`, with the
   supervisor's liveness. The core then answers `finish_first`. A supervisor that is
   dead is not waited for.

The rest already works: the wait of three minutes, the question after it, and leaving an
exact turn for review. A follow-up agent that starts meanwhile is held back by the
reboot's own launch hold. The supervisor waits at most 60 seconds for it to start, so
this fits in the three minutes.

### Give a finished runner a moment to exit

4. In `src/sase/reboot/_operation_watch.py`, remember the process of each turn that was
   seen working or finishing. If the turn is gone from the newest look, but that exact
   process (PID and identity) is still alive and did not come back with a later turn, it
   is leaving. Give it at most 30 seconds from then on.
5. In `_Operation._next` (`src/sase/reboot/operation.py`), if the core says
   `ready_to_order` while somebody is leaving, wait instead. `_order` calls `_next` once
   more right before the order, so this covers both looks. Show the names in the waiting
   step. Cancel, helper loss and the launch hold are checked as in every other wait.
6. After the 30 seconds, go on without a question, also when nobody can answer. The
   turn's result is saved by then, and a runner that hangs must not stop a reboot. This
   only ever delays an order that the core allowed.

Runners that had already saved their result before the command started stay out of
scope.

### Documentation

7. In `docs/reference/automation/reboot-recovery.md`, say that finishing work includes a
   watched check that is committing, and that SASE gives finished agents up to 30
   seconds to exit. Read `docs_writing.md` first.

## Tests

- `tests/test_reboot_preview.py`: a settling monitor is listed as finishing, for
  `completed`, `failed` and `timeout`, with no problem reported and no file changed.
  With a dead supervisor or a settled monitor nothing is listed. The case of a proc that
  really has no turn still reports its problem.
- `tests/test_reboot_operation.py`: the order waits for a leaving runner; a runner that
  hangs delays it by 30 seconds and asks nothing, with and without a person; a cancel
  and a lost helper still work during that wait; a process that comes back with its next
  turn is judged as that turn.
- A settling monitor that the person leaves behind is given to the user after the boot
  and is never started again.
- `tests/fakey/test_reboot_command_e2e.py`: extend
  `test_a_commit_ends_before_the_reboot` so that the finisher's process is gone from the
  order's `pids` and its completion notice is stored by then. Add a case where a monitor
  makes a prepared commit, held in the `pre-push` hook. `BeadChangeHarness.prepare` has
  the script for the agent. The reboot waits, the commit is pushed once, and nothing
  runs twice after the boot.

No test may run `sudo`, reboot, or pause a real agent.

## Verification

Open the linked `sase-bob` checkout first, because Symvision needs it. Run `just fix`,
then `sase tool run check`. Do not run `just check-full`. Also run the reboot tests
(`tests/test_reboot_*.py`, `tests/test_axe_chop_reboot_recovery.py`) and
`tests/fakey/test_reboot_*.py`. They can run side by side in separate commands.

Known failures that are not yours: `test_the_launcher_dies` in
`tests/test_reboot_replay.py` (`sase-252.1`, note 3), a busy `.git/config` lock when two
agents launch at once (`sase-270`), and `tests/project_onboarding/test_configured.py`
with an old `sase-github` (`sase-260.1`).

## Close the epic

The landing check is done, and every proposed follow-up is filed. Both are recorded in
the notes of `sase-252.1.8.1`. Do these steps in the same turn as the code. None of them
needs this work's commit, push or CI result.

1. Run `sase bead epic-symbols sase-252.1.8.1` and
   `sase bead epic-symbols sase-252.1.8`. Both lists were empty at the landing check. If
   an entry is there now, wire the symbol up, make it private or delete it. Re-key it
   only if a later open bead needs it.
2. Close the epic with `sase bead close sase-252.1.8.1 --note "<what you verified>"`.
   Name both fixes and the test results, and point to the landing notes on the bead.
   Never use `--force`.
3. Run `just symvision`.
4. Set `status: done` in the frontmatter of the epic's plan file.
   `sase bead read sase-252.1.8.1 -r "<why>"` prints its path under EPIC PLAN.
5. The parent `sase-252.1.8` is a phase bead. Compare the result with the `reboot` phase
   of `plan:202612/seamless_reboots.md`, then close it with
   `sase bead close sase-252.1.8 --note "<what you verified>"`.
6. Leave `sase-252.1` and `sase-252` open. The land agent of `sase-252.1` is waiting for
   its other phases.
