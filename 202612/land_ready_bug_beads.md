---
tier: tale
title: Finish and close the ten-bug epic (sase-1xe)
goal:
  Four gaps left by epic sase-1xe are fixed and tested, its ten task beads are closed,
  and the epic is closed.
size: medium
proposed_by: bbugyi200.athena.sase-1xe.land
proposed_with: claude/opus
bead: sase-1xe
status: done
---

- **PARENT:**
  [202612/ready_bug_beads_sequential_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)
- **BEAD:**
  [sase-1xe](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xe/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md)
- **COMMITS:**
  - [4d8d982](https://github.com/sase-org/sase/commit/4d8d9822f1abcae5c7eabcff69d2fe4c57ac2c1a)
    — fix(sase-1xe): close four landing gaps across sudo, TUI restart, done-markers, and
    hold admission

# Plan: Finish and Close the Ten-Bug Epic (sase-1xe)

## Context

Epic `sase-1xe` fixed ten bug beads in nine phases. All nine phase beads are closed. The
landing review read the code of every phase and ran 2,004 focused tests. Phases 1, 2, 4,
5, and 7 are complete. Phases 3, 6, 8, and 9 each left one gap, described below. Each
gap was reproduced on master `1471ad454f`.

| Gap | Phase | What is wrong                                                                             |
| --- | ----: | ----------------------------------------------------------------------------------------- |
| 1   |     6 | A test that lists done-marker writers fails on every master run                           |
| 2   |     8 | A sudo run with a large output can still fail to settle after its commands ran            |
| 3   |     9 | A cancelled update restart leaves a stale badge; the docs and three tests are out of date |
| 4   |     3 | `%hold(future)` plus a wait on a sibling unit stalls both until the hold expires          |

Follow-up triage is finished and recorded in a note on `sase-1xe`. Do not file those
follow-ups again.

Governing decisions: `decisions:hold-pull-fail-open` (gap 4),
`decisions:rust-core-required` (no fix here needs a sase-core change), and
`decisions:check-full-is-explicit` (do not run `just check-full`).

Write each regression test first and confirm that it fails on the current code. Gap 1
already has its failing test.

## 1. Update the done-marker writer list

`tests/turns/test_turns_substrate.py::test_shell_done_marker_writers_stamp_finished_at_through_shared_helper`
fails since `f712a4c775`. That commit moved the writer from
`src/sase/monitor/reconcile.py` to `src/sase/monitor/settlement_recovery.py`, which does
stamp `finished_at` through the shared helper.

In `_KNOWN_SHELL_DONE_WRITERS`, replace the `reconcile.py` entry with
`settlement_recovery.py`. Change nothing else in the test.

## 2. Keep redacted sudo receipts inside the core limits

**Defect.** `_sanitize_sudo_receipt` (`src/sase/sudo/receipt.py`) replaces short values
with `[REDACTED]`, so the text can grow. sase-core rejects an `output_tail` over 65,536
bytes and a `diagnostic` over 2,048 bytes, and `fit_ledger` runs that check before it
trims anything. A request with `output_to_agent: full` can fill the whole 65,536 bytes.
One `token=abc` in such a tail then raises `invalid_sudo_ledger`, and the gate stays
pending after the privileged commands ran. That is the failure `sase-1nl` reported.

**Fix.** When redaction makes a field longer than its limit, trim the redacted text back
to the limit:

- `output_tail`: keep the end, as the runner does.
- `diagnostic`: keep the beginning.

Measure UTF-8 bytes and never split a character. Trim only text that redaction made too
long. A field that was already over the limit must still be refused. Keep the two limits
as named constants that point to `SUDO_MAX_OUTPUT_TAIL_BYTES` and
`SUDO_MAX_DIAGNOSTIC_BYTES` in sase-core.

**Tests** (`tests/test_sudo_ledger_settlement.py`). The existing truncation-boundary
test uses `_IdentitySudoCore`, a fake that enforces no limits, which is why it passed.
Use the real core binding for these cases:

- a tail of exactly 65,536 bytes that ends in `token=abc`;
- a tail of that size made of many short matches;
- a tail with multi-byte characters at the cut;
- a `runner_error` ledger whose 2,048-byte diagnostic contains a match;
- a second sanitize, fit, and validate pass over the result still passes;
- a tail that was over the limit before redaction is still refused.

Each settling case must show that the original value is absent from the result. No docs
change is needed.

## 3. Finish the cancelled TUI restart

**Code.** `restart_after_update_when_ready` (`src/sase/ace/tui/update_restart.py`) used
to be able to assume that `_restart_tui` always exits, so it never clears the published
pending record. Phase 9 made the restart cancellable. After a queued update restart is
cancelled, the top bar keeps showing that a restart is queued.

- Make `_restart_tui` (`src/sase/ace/tui/actions/axe_quit.py`) return `False` when it
  cancels and `True` when it requests the exit.
- When it returns `False` and `track_pending` is set, call
  `_clear_pending_restart(app)`. Compare with `is False`, because existing test doubles
  return `None`.
- Do not retry automatically.

**Tests.** The epic plan asked for these and they are missing:

- Both restart options, with and without the service host, cancel on a failed save.
- A failed save followed by a working one: the second restart proceeds, and
  `_quit_draft_stash_attempted` stayed clear in between.
- A restart with no draft proceeds and shows no draft message.
- A queued update restart whose save fails clears the pending record, schedules no new
  timer, and still allows a later manual restart. Put it in
  `tests/ace/tui/_update_restart_queue.py` and add it to the import list in
  `tests/ace/tui/test_update_restart.py`, which is how those cases are collected.
- Rename `test_stash_prompt_bar_before_restart_swallows_write_failure` in
  `tests/ace/tui/test_restart_prompt_stash.py`; the failure is now reported, not
  swallowed.

**Docs.** In the Quit / Restart Menu section of `docs/reference/tui/global-controls.md`,
replace "When it fails, the restart still exits and the draft is not written." Say that
a failed save cancels the restart, the TUI stays open with the draft, and the error is
the same one quit shows. Mention that this also applies to the automatic restart after
an update.

Read the `ace`, `tui`, and `docs_writing` memories first.

## 4. Arm a hold only after its unit's sibling waits settle

**Defect.** Admission arms every `%hold` in a launch plan before any unit starts. When
unit B has `%hold(future)` and waits on unit A from the same plan, B's hold blocks A,
and B never starts because A never finishes. Nothing moves until the hold expires, two
hours by default. Agent producers became exposed in phase 3: before it, B started as
soon as A launched, so B's hold ended when B did. Proc producers already had the
problem.

**Fix** in `src/sase/agent/launch_hold.py` and
`src/sase/agent/launch_admission_engine.py`:

- `pre_arm_typed_plan_holds` skips a unit that waits on another unit of the same plan (a
  `logical` wait target whose id is in the plan). Every other unit is armed up front, as
  today.
- The engine arms a skipped unit's hold when its waits have resolved: when it applies
  the unit's `check` or `eligible` action, before it journals that phase. This is before
  dispatch, so `LAUNCH_HOLD_KEY_ENV` and the runner rebind keep working unchanged.
- Move the body of the pre-arm loop into one helper that both paths use. Keep its
  `<unit>.hold.json` marker check, so a replay or a coordinator restart never arms
  twice.
- If arming fails at that point, only this unit fails: journal `launch_error` with the
  `%hold:` message. A failure during up-front arming still rejects the whole request.
- A unit that is skipped, cancelled, or fails before its waits resolve has nothing to
  release. `release_unit_hold_if_terminal` must stay quiet in that case.

This delays the hold instead of exempting the units B waits on. An exemption would need
a new hold field and candidate identity in sase-core, and it would also have to follow
everything A itself waits on.

**Tests.** Add them beside the existing hold tests
(`tests/test_launch_admission_dispatch_hold_lifecycle.py`,
`tests/test_launch_admission_dispatch_proc_holds.py`), and use the helpers in
`tests/_launch_admission_helpers.py`:

- For an agent producer and for a proc producer: no hold exists while A runs, A is not
  blocked, and B's hold is armed once A settles and before B is dispatched.
- A chain where B waits on A and A waits on C: C is not blocked.
- A coordinator restart while B waits, then A settles: exactly one hold is armed.
- B has an `%if` condition that skips it: its hold is released.
- Arming fails after the waits resolve: B records `launch_error`, and other units
  continue.
- A unit with only a time wait or an external wait is still armed up front.
  `test_typed_hold_prearm_is_idempotent_while_waiting` covers the time wait and must
  pass unchanged.

**Docs.** In the Hold Directive section of `docs/reference/macros/directive-launch.md`,
say that a unit which waits on another unit of the same launch arms its hold when that
wait settles, so `pending` and `future` are measured from then.

## 5. Verify

1. Run the focused tests for the four areas.
2. Read the `lint_and_test` memory, then run `just fmt` and `sase tool run check`.

These tests fail on master for reasons outside this epic. Do not fix them here:

- `tests/test_contention_shards.py::test_a_real_sharded_xdist_run_imports_and_runs_every_file_exactly_once`
  (`sase-1xs`)
- `tests/test_agent_escalate_cli.py::test_escalate_help_documents_sorted_options`
  (`sase-1xt`)
- `tests/test_bead/test_beads_db_single_owner.py::test_coordinated_writers_keep_unique_child_ids`
  (recorded on epic `sase-1tc`)
- `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`
  (`sase-1v2`)

## 6. Close the beads and the epic

Do this in the same turn, after the check passes. Do not wait for this work's own
commit, push, or CI result.

1. Close the ten task beads, each with `sase bead close <id> --note "<evidence>"`. Skip
   any that is already closed.

   | Bead       | Evidence for the note                                                                                                                                       |
   | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | `sase-1wz` | Phase 1, `4420f8a9ff` and sase-core `eb22ee7b`: captures publish only to a verified private sidecar or when already public; both commit barriers enforce it |
   | `sase-1ud` | Phase 2, `46a9b8ebdd`: source builds rename the extension into place; 0 failures in 8,005 concurrent imports, against 228 SIGBUS exits in 4,048 before      |
   | `sase-11k` | Phase 3, `40490f4b33` and sase-core `10fc781f`, plus gap 4 here: same-plan waits resolve at settlement and no longer deadlock with a sibling hold           |
   | `sase-1t4` | Phase 4, `cfd151bd45` and sase-core `31721671`: provenance ids stay within 160 bytes, and ids that already fit are unchanged                                |
   | `sase-1x5` | Phase 5, `e12a3b14ea`: all five reported commands are denied for helpers                                                                                    |
   | `sase-1ub` | Phase 6, `f712a4c775`: a terminal but unsettled monitor settles once, with at most one follow-up                                                            |
   | `sase-1so` | Phase 6, `f712a4c775`: a PID-less running monitor settles as `lost`; confirming `gvw2ee77qc5a` waits for the install                                        |
   | `sase-1j7` | Phase 7, `38f74f2e59`: managed workspaces find the registered project's attachment stores                                                                   |
   | `sase-1nl` | Phase 8, `335ada5f52`, plus gap 2 here: credential-shaped output is redacted and the receipt still fits                                                     |
   | `sase-1cg` | Phase 9, `1471ad454f`, plus gap 3 here: a failed save cancels the restart and keeps the draft                                                               |

2. Run `sase bead epic-symbols sase-1xe`. It listed nothing during the review. If an
   entry has appeared, resolve it, or re-key its Justfile line to an open bead that
   still needs it.
3. Close the epic with `sase bead close sase-1xe --note "<verification>"`. The note says
   that all nine phases were verified, names the four gaps fixed here, reports the
   result of `sase tool run check`, and points to the triage note on the epic. Never use
   `--force`. If the close is refused, fix the reason it gives.
4. Run `just symvision` and confirm that it is clean.
5. Set `status: done` in the frontmatter of the epic's plan file,
   `plan:202612/ready_bug_beads_sequential_fix.md`. Its path is on the PLAN line of
   `sase bead read sase-1xe -r "<why>"`.
6. `sase-1xe` has no parent bead, so nothing else needs closing.

## 7. Tell the user

Repeat these in the final response. None of them blocks the close.

- **Install pending.** During the review, athena still ran sase `79ade3e406`, which
  predates the epic. Until sase is updated, the capture privacy fix is not active there,
  and mac and apollo need the update too. The install is the user's step.
- **Checks after the install.** `sase monitor list` should settle monitor `gvw2ee77qc5a`
  as `lost` with no new agent. `tools/swap_overlap_census` should show no new SIGBUS or
  missing-module rows.
- **Published captures.** Phase 1's audit on athena found at most 5 files already in the
  public agents sidecars that are not known to be public elsewhere. The lists are in
  `~/.sase/private/agents-capture-audit/`. Nothing was deleted. Removing one needs a
  history rewrite, which is the user's decision. Do not copy file names or paths from
  those reports into any bead, commit, or published text.

## Out of scope

- The follow-up beads `sase-1xi` through `sase-1xt`.
- Any sase-core change.
- Rewriting the agents sidecar history.
