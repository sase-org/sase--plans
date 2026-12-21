---
tier: tale
goal:
  sase axe batch cancel never signals its own process and reports the real coordinator
  PID, toobig_split dry runs never write the cooldown ledger, the runner reaper is
  private, and epic sase-221 is closed with its plan marked done.
size: small
title:
  Finish the sase-221 landing - stop batch cancel from killing itself, keep dry runs out
  of the toobig_split cooldown ledger, privatize the runner reaper, then close sase-221
proposed_by: bbugyi200.athena.sase-221.land
proposed_with: claude/opus
bead: sase-221
status: done
---

- **PARENT:**
  [202612/toobig_split_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)
- **BEAD:**
  [sase-221](https://github.com/sase-org/sase--beads/blob/main/pages/sase-221/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-221.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-221.land.md)
- **COMMITS:**
  - [b1f2fd8](https://github.com/sase-org/sase/commit/b1f2fd86fdc84416c6547ff4908b05031f2086ee)
    — fix(axe): stop batch cancel from signaling itself, privatize runner reaper

# Plan: Finish landing epic `sase-221`

## Context

The land agent for epic `sase-221` ("Unwedge toobig_split with fail-fast waits,
swap-safe coordinators, and a single-file worst-first queue") verified all six phases
against the code. It found three remaining defects that the epic itself caused. This
tale fixes them and then performs the epic's closeout. Nothing resumes this landing
after the tale, so the tale must close the epic itself (step 5).

Follow-up triage is already done and recorded on `sase-221` as a `LANDING TRIAGE` note:
`sase-228` was filed, `sase-21y` corroborated, and a `DISCOVERED ISSUE` was noted on
`sase-21z`. Do not repeat it, and do not create task beads for the items it declined.

Governing decisions: `decisions:guarded-recipes` (run `just check` only through
`sase tool run check`), `decisions:check-full-is-explicit` (never run
`just check-full`), `decisions:global-install-is-human-only` (do not reinstall or deploy
anything globally), and `decisions:rust-core-required` (the sase-core double-fork is
tracked in `sase-228` and is out of scope here). The epic's reviewer decisions stay
final. In particular, `max_proposals = one` and `retry_cooldown = yes` must not change.

Read the `lint_and_test.md` and `symvision.md` reference memories (through
`/sase_memory_read`) before finishing the sase-repo changes.

## Step 1 - sase: `sase axe batch cancel` must never signal itself

**Root cause (verified):**

- `handle_axe_batch_cancel` in `src/sase/axe/batch_cli.py` calls
  `cancel_chop_batches_for_clan`.
- That function (`src/sase/axe/_chop_batch_recovery_cancel.py`) calls
  `cancel_typed_launch_request` (`src/sase/agent/launch_admission.py`), which drains the
  bundle by running `run_coordinator_in_bundle` **in-process**. That rewrites the
  bundle's `started.json` with the CLI's own `os.getpid()` and process identity.
- `_report_cancelled` then calls `live_coordinator_pid(bundle_dir)`, gets the CLI's own
  PID back, and calls `stop_launch_admission`. `_escalate_pid` then sends SIGTERM to its
  own process.

On athena this made the real cutover command exit `-15` after it had already persisted
the cancellation (`sase-221.6` note #2). It also means the report never names the
original coordinator PID.

Fix:

1. In `_escalate_pid` (`src/sase/agent/launch_admission.py`), return immediately when
   `pid == os.getpid()`. A coordinator stop must never signal its caller. This protects
   every `stop_launch_admission` caller, not only the batch CLI.
2. In `batch_cli.py`, record each target's live coordinator PID
   (`live_coordinator_pid(bundle_dir)`) **before** calling
   `cancel_chop_batches_for_clan` and carry it on the target dict. Do this in both the
   `--clan` and the routine/job paths.
3. Rework `_report_cancelled` so that:
   - a live PID equal to `os.getpid()` after the cancel counts as "no live coordinator"
     (the in-process drain owned the bundle and has finished);
   - it calls `stop_launch_admission` only when the live PID belongs to another process;
   - it reports the pre-cancel coordinator PID and whether it exited (for example
     `coordinator pid 3451766 exited`), keeping `coordinator: none linked` and the
     no-live-coordinator lines for the other cases.

   Keep the existing exit codes and the persisted-cancellation-first ordering.

4. Tests in `tests/test_axe_batch_cli.py`:
   - a cancel whose bundle `started.json` names the test process itself (or whose
     `live_coordinator_pid` is monkeypatched to return `os.getpid()` after the cancel)
     exits `0`, sends no signal to the test process (assert through a monkeypatched
     `os.kill` or `stop_launch_admission`), and prints that no live coordinator remains;
   - a pre-cancel live coordinator PID that differs from the CLI's own PID is reported
     by number and stopped through `stop_launch_admission`;
   - a unit test that `stop_launch_admission`/`_escalate_pid` never signals
     `os.getpid()`.
5. If `docs/reference/cli/axe.md` describes the cancel output, update it to match (read
   the `docs_writing.md` reference memory first).

## Step 2 - sase: privatize `reap_spawned_runner_pids`

Symvision reports `reap_spawned_runner_pids` in
`src/sase/agent/launch_admission_engine.py` as an unused public symbol. It was added by
`sase-221.2` and is recorded as note #1 on `sase-221`. Only its own module and tests use
it.

- Rename it to `_reap_spawned_runner_pids`.
- Remove it from `__all__`.
- Update the import and call in `tests/test_launch_admission_coordinator_swap.py`. Tests
  may import private names.

Do not add a pragma or an `--epic-symbol` row for it.

## Step 3 - bugyi-chops: dry runs never write the cooldown ledger

Open the checkout first with
`sase repo open gh:bbugyi200/bugyi-chops -r "Finish sase-221 landing: dry-run cooldown ledger fix"`.
Read its `AGENTS.md` if present. The host commits the opened checkout.

**Root cause (verified):** `build_result` in `src/bugyi_chops/toobig_split.py` calls
`_write_ledger(...)` whenever `cooldown_hours > 0 and selected`, including during
`sase axe job run -n` dry runs. Two cutover verification dry runs recorded
`src/sase/ace/tui/modals/statistics_pane_rendering.py` twice at the same hash. The first
live tick then treated the worst file as cooled and skipped it (`sase-221.6` note #3).

Fix:

1. Add a small `_is_dry_run(invocation)` helper:
   - return `True` when `getattr(invocation.context, "dry_run", False)` is truthy (the
     sase chop context carries `dry_run`);
   - otherwise fall back to a truthy `SASE_JOB_DRY_RUN` or `SASE_CHOP_DRY_RUN`, using
     the same falsy set `{"0", "false", "no", "off"}` that `ci_watch._dry_run_mode`
     uses.
2. Skip `_record_proposals` and `_write_ledger` when `_is_dry_run(invocation)`. Dry runs
   still **read** the ledger and mark cooled files, so a dry run shows what a live scan
   would do.
3. Tests in `tests/test_toobig_split.py`, next to the existing cooldown tests:
   - two dry-run scans leave the ledger file absent or unchanged, and a following live
     scan still proposes the worst file;
   - a dry run over a ledger that already has a cooled entry still marks that file
     cooled and selects the next file.

   Use the existing `run_chop_main` / `_scan_listed` helpers. Set dry-run mode however
   the fixture's context supports it, or through the env variables.

4. In the README cooldown section (around "A `(path, sha256 of file bytes)` cooldown
   ledger"), add one sentence saying dry runs never record proposals.
5. Run the repo's `just check` in its own local `.venv` with `BUGYI_CHOPS_VENV_BIN`
   unset. Also run
   `PYTHONPATH=src <sase dev venv>/bin/python -m pytest tests/test_toobig_split.py`
   against the sase workspace venv.

Do not deploy: no `git pull` in the primary bugyi-chops checkout and no reinstall. The
live ledger entry that the bug already wrote expires on its own after 24 hours.

## Step 4 - verify the sase repo

- Run `sase tool run check` from the sase workspace. If `_lint-symvision` fails because
  `sase/repos/linked/sase-bob` is missing, run
  `sase repo open sase-bob -r "Resolve Symvision external URI pragmas"` and rerun.
- Symvision on master is currently red for reasons outside `sase-221`, and those
  findings may stop `just check` before its test lane:
  - a private `_row_needs_live_watch` import in
    `src/sase/ace/tui/actions/event_refresh/_auto_refresh_self_heal.py` (sase-21z.7);
  - unused public `AgentArtifactIndexChanges`, `DismissedLookupIndex`, and
    `dismissed_lookup_for_snapshot` (sase-21z);
  - unused public `projected_detail_row_version` and `provider_badge_markup` (sase-21y);
  - unused public `EvidenceResolver`, `default_tracking_tip`, and `path_at_tip` (from
    commit 0e140835f4).

  Do not fix them here. Confirm that none of the remaining findings name a symbol this
  tale or `sase-221` touched. If symvision stops the check early, run the focused tests
  directly: `tests/test_axe_batch_cli.py`,
  `tests/test_launch_admission_coordinator_swap.py`,
  `tests/test_launch_admission_coordinator.py`, and the
  `tests/test_axe_chop_proposal_launch_clan_dispatch_*.py` files.

  To see the unused-public pass past the private-import error, run the `_lint-symvision`
  command with an extra
  `--exclude-file src/sase/ace/tui/actions/event_refresh/_auto_refresh_self_heal.py`.
  Then confirm `reap_spawned_runner_pids` is gone from its output.

## Step 5 - close epic `sase-221` (final step)

`sase-221` has no `parent_bead`, so no parent handling is needed.

1. Run `sase bead epic-symbols sase-221`. For every listed entry, either resolve the
   symbol (wire it up, privatize it, add a non-test pragma, or delete it per the
   Symvision epic-whitelist policy) or, only if a still-open later bead needs the
   exemption, re-key its Justfile line to that bead. At planning time it printed
   `No --epic-symbol entries for sase-221.`
2. Close the epic:

   ```bash
   sase bead close sase-221 --note "<verification>"
   ```

   The note should state, filled in with real results:
   - all six phases were verified against commits a024bf1e32, 1e0a539e6d, 36def9cf36,
     f533b0bd82, ab5dfd5793, bugyi-chops ede093f, and chezmoi 7d0a4f79 (live athena
     config: run_every 10m, max_proposals 1);
   - the reviewer decisions were honored (fail_fast, one, fyi_700, cooldown yes,
     operator);
   - folded beads `sase-20m` and `sase-1gn` are closed;
   - no non-epic commit since the epic started needed integration;
   - the landing triage outcomes, citing the `LANDING TRIAGE` note on `sase-221`;
   - what this tale fixed (batch cancel self-SIGTERM, dry-run ledger writes,
     `_reap_spawned_runner_pids`), with the check and test results;
   - the operator deploy still owed: the global sase reinstall and a `git pull` of the
     primary bugyi-chops checkout, both human-only.

   Never use `--force` merely to make the close succeed. If the close is rejected for
   leftover `--epic-symbol` entries, finish that cleanup and close again.

3. Run `just symvision`. Expect only the unrelated findings listed in step 4, and
   confirm none of them names a `sase-221` symbol.
4. Set `status: done` in the YAML frontmatter of the epic's plan file
   `plan:202612/toobig_split_unwedge.md`. Use the PLAN path that
   `sase bead read sase-221 -r "Need the plan path for closeout"` prints, and change
   only the `status:` value from `wip` to `done`.
