---
tier: tale
size: medium
title: Finish and close seamless reboots
goal:
  A cut-off command that was handed over is always reported as handed over, sase reboot
  no longer asks about an agent that is just starting, the reboot tests stop failing at
  random, and epic sase-252.1 and its task are closed.
proposed_by: bbugyi200.athena.sase-252.1.land
proposed_with: claude/opus
bead: sase-252.1
status: done
---

- **PARENT:**
  [202612/seamless_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)
- **BEAD:**
  [sase-252.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-252/sase-252.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-252.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md)
- **COMMITS:**
  - [2432ea3](https://github.com/sase-org/sase/commit/2432ea3cb2c1d895ddc6417cd8be90f8b9b8aafe)
    — fix(reboot): report delivered hand-overs and wait for starting agents

# Plan: Finish and close seamless reboots

This finishes the landing of `sase-252.1` (`plan:202612/seamless_reboots.md`). The land
agent checked all phases, triaged every proposed follow-up, wrote the decision record,
and applied the `reboot` alias on athena. Its last note on `sase-252.1` has the details.
Six defects that the epic caused and one wording from later work are left. Fix them,
then close the epic and its task.

Repository: `sase` only. No `sase-core` change and no memory edit is needed.

Governing decisions: `decisions:stop-needs-a-request`, `decisions:rust-core-required`,
`decisions:single-turn-agents`, `decisions:hold-pull-fail-open`.

## 1. Report a delivered hand-over as delivered

**Problem.** `hand_over_command` in `src/sase/reboot/handover.py` saves `agent_starting`
and only later writes a delivery receipt. If a second recovery pass runs
`settle_hand_overs` in between, it finds no evidence, says "never started" and puts the
row back to `pending`. The first pass then loses its `save_fate`, and the next tick sees
a finished command and records `left_alone`. The agent starts exactly once, but the
status and the summary do not say so. This also fails
`tests/test_reboot_commands.py::test_two_recoveries_at_once_start_one_agent` in the
Master Gate now and then.

**Fix.** Use one lock per host for hand-overs, as `src/sase/reboot/successor.py` does
for paused turns with `file_lock(..., timeout=0)`.

- Put the lock file beside the store's own, for example
  `store.path.with_suffix(".hand-over.lock")`. The recovery job watches only `*.json`
  there, so it starts no extra ticks. A process that dies releases the lock.
- `hand_over_command` holds it from before it reads the state until `save_fate` is done.
- `settle_hand_overs` holds it for its whole pass, and reads the state after it has the
  lock.
- If the lock is busy, do not wait and do not change a row. `hand_over_command` returns
  what the record says about the row, with the note that another process does it.
  `settle_hand_overs` returns nothing, and the next tick settles what is left.
- Only a busy lock (`GateError` with code `lock_timeout`) counts as busy. Any other
  error goes on as today.
- Never take the lock inside `store.change`.

**Tests** in `tests/test_reboot_commands.py`: call `settle_hand_overs` from inside
`_start_agent`, which reproduces the bug every time. Expect one launch, the row
`starting` in the meantime, and `back` at the end. Also cover a pass that dies while it
holds the lock, followed by a normal tick.

## 2. Give a starting agent a moment before asking about it

**Problem.** An agent that leaves the queue right before the hold on new launches has no
workspace claim for some seconds. The core rightly judges it as `needs_user` with reason
`no_workspace`, so `sase reboot` asks about something that settles by itself. Without a
terminal it cancels the reboot.

**Fix**, in `src/sase/reboot/_operation_watch.py` and `src/sase/reboot/operation.py`:

- `Watch` remembers when it first saw each exact turn with reason `no_workspace` that
  the person has not accepted yet. For up to 10 seconds it reports these turns as
  settling, in the same way as `leaving()` reports runners that are exiting.
- `_Operation._next` returns a `wait` with these turns and the time left while there are
  any. Check this before it asks the core, so that a run without a terminal waits too
  and is not canceled.
- After 10 seconds, or if the reason is another one, everything goes on as today. Turns
  that the person agreed to in the preview never cause a wait.
- Canceling, losing the helper and renewing the hold keep working during the wait. The
  existing `_sleep` does that.

**Tests** in `tests/test_reboot_operation.py`: an agent that gets its workspace after 3
seconds is paused without a question, with and without a terminal; one that never gets
one is asked about after about 10 seconds; one from the preview causes no wait; a cancel
during the wait. `other(..., "risk")` in `tests/_reboot_operation_helpers.py` uses
`no_workspace`, so the expected clock in `test_nobody_can_answer` and the questions in
`test_only_new_risks_need_an_answer` change by that wait.

Add one sentence about the wait to `docs/reference/automation/reboot-recovery.md`, where
it describes the questions.

## 3. Never call a reboot pause a hijack

`6467804bd9` landed after the epic's own work. When a launch wants the bead of a parked
agent, `_held_by_live_agent` in `src/sase/bead/takeover_messages.py` now says that the
agent "was hijacked", also if a restart paused it. The epic promised never to show a
reboot pause that way. If `agent_hijack_provenance(record)["held_by"]` is `reboot`, say
that a restart paused the agent and that it is parked with its work, and name
`sase reboot resume <name>` to continue it. Keep the dismiss line, because
`sase agent recover` works for both. Add a test beside the ones for a person's hijack in
`tests/test_bead_takeover_launch.py`.

## 4. Tests that fail for reasons of their own

- **`test_the_launcher_dies` and `test_the_machine_goes_down_while_it_launches`**
  (`tests/_reboot_replay_helpers.py`). The launcher dies after it created a process.
  That process is refused and exits, but `assert_runs_once` can look before it is gone.
  In `assert_runs_once`, wait with `wait_until_gone` for every created process except
  the one in the metadata, then assert as before. A second agent that really runs still
  fails there. Keep the checks that only one began.
- **`test_a_pinned_claim_stays_and_stays_pinned`**
  (`tests/test_reboot_claims_cleanup.py`). It fails on every machine that is up for more
  than 14 days, because `stale_running_sweep` reads the real boot time. Let `Machine` in
  `tests/_reboot_helpers.py` also set
  `sase.ace.scheduler.stale_running_sweep.current_boot_time_utc` to its own boot time.
  `test_a_claim_is_held_from_the_restart_and_not_forever` sets that name itself
  afterwards and must keep doing so. Prove it with a run in which the real boot time is
  15 days ago: it fails before the change and passes after it.
- **`tests/test_reboot_terminal.py` can hang the whole suite.** Most of its tests answer
  the prompt from a daemon thread, and `_read_until` in that thread gives up after 5
  seconds. If the preview takes longer on a busy host, the thread dies, nobody answers,
  and `sase reboot` rightly waits for a person forever. That held up one full run for
  almost three hours in `test_non_y_replies_decline_without_effects`. Use one helper for
  all of these threads. It waits for the prompt with `LOAD_TOLERANT_TIMEOUT`, and if the
  prompt still does not come it hangs up the terminal (closes the master side), so that
  the prompt ends and the test fails with the reason. A thread that failed must always
  fail its test. Check `tests/fakey/test_reboot_command_e2e.py` for the same pattern.
  Prove it with a preview that is slower than 5 seconds: it hangs before the change and
  passes after it. The prompt itself keeps waiting without a limit.
- **The simulated boot** (`_rename_boot` in `tests/fakey/_reboot_harness.py`) replaces
  the boot ID in every file, also in the `-wal` and `-shm` files of SQLite databases.
  That breaks their checksums, and SQLite drops committed rows. Skip both kinds of
  files, because `_rename_in_database` already changes the rows through SQLite. Add a
  small test: commit rows into a WAL database from a process that then dies, rename the
  boot, and expect every row, with the new boot ID.

Apart from the wait for the prompt, do not add retries, longer timeouts or a quarantine.

## 5. Verify

Run these side by side, at most three at a time:

- `tests/test_reboot_*.py` and `tests/test_axe_chop_reboot_recovery.py`, with a time
  limit, because a prompt that nobody answers hangs
- `tests/fakey/test_reboot_*.py`
- `tests/ace/tui/test_reboot_*.py` and `tests/test_bead_takeover_*.py`

Then run `tests/test_reboot_replay.py` and `tests/test_reboot_commands.py` five times
with several workers. Finish with `just fix` and `sase tool run check`. Do not run
`just check-full`, `sudo` or a real reboot.

## 6. Close the epic and its task

Do this in the same turn as the final code, before the commit. It must not wait for this
work's own commit.

1. Read `sase bead read sase-252.1 -r "Check for new notes before closing"`. Settle any
   note that came after the land agent's.
2. Run `sase bead epic-symbols sase-252.1`. It was empty. Resolve any new entry, or
   re-key it only to a bead that is still open and needs it.
3. Record the return on the sponsoring task:

   ```bash
   sase bead return sase-252 -o done \
     -s "SASE brings agents back after any restart, and sase reboot pauses and continues them" \
     -v "Run sase reboot -n for the preview, then sase reboot on athena with agents running. Afterwards sase reboot status lists every agent as back, paused or needing you" \
     -e plan:202612/seamless_reboots.md \
     -e research:202612/seamless_reboots/seamless_reboots__final.md
   ```

4. Close the epic with `sase bead close sase-252.1 --note "<what you verified>"`. Name
   the fixes and the test results, and that the TUI work of `sase-252.1.9.1` is on
   master (`0b69c87006`), which the land agent was still waiting for. Its note already
   has the triage. Never use `--force`.
5. Run `just symvision`.
6. Set `status: done` in the frontmatter of `202612/seamless_reboots.md` in the plans
   sidecar (the EPIC PLAN path in `sase bead read sase-252.1`).
7. Read `sase-252` again. If closing the epic did not close it, check that its Bob task
   is delivered and close it with
   `sase bead close sase-252 --note "<what you verified>"`. If that is refused, leave it
   open, add a note with the reason, and report it.

In the final answer, tell Bryan: recovery is active on athena now, but agents launched
before the update have no saved start file, so the first reboot covers them less well;
`sudo reboot` still works if SASE is broken; and the VM proof runs about ten times
faster if he adds himself to the `kvm` group (`sudo usermod -aG kvm bryan`).
