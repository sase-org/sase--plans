---
tier: epic
title: Repair master CI and answer the SASE 0.19.1 qualification gate
goal:
  Master Gate and the scheduled Full CI are green on a master tip that contains the
  repairs, and the sase-1zz.6.4.2 qualification gate has been answered with Recheck and
  verifiable evidence so qualification of PR 327 can resume.
phases:
  - id: gate-fixes
    title: Repair the four deterministic Master Gate failures
    depends_on: []
    size: small
    description:
      "gate-fixes: land one commit that clears the lint, shard 1, shard 4 (Python 3.12)
      and shard 7 failures of Master Gate run 50658521779 on master 76a9dce932: split
      tests/test_bead/test_work_sase_block.py under 1000 lines, use the canonical
      %macros_enabled directive in tests/test_directive_edit.py, make the pending-gate
      zero-I/O header test hermetic and version-independent, and defer the
      sase.workflows.commit.workflow_resume import so the TUI first-paint footprint is
      strictly under its unchanged cap."
  - id: visual-repair
    title: Make the scheduled Full CI visual-test job green
    depends_on:
      - gate-fixes
    size: medium
    description:
      "visual-repair: start from the landed gate fixes, fix the two updates-indicator
      PNG tests that time out (restart-pending, stopwatch-overtime) and refresh every
      intentionally drifted ACE/pager PNG golden with just fix-tui-screenshots,
      inspecting each creation and update group before committing, so Full CI
      visual-test passes."
  - id: reply-gate
    title: Verify green CI on the repaired master tip and answer the qualification gate
    size: small
    depends_on:
      - gate-fixes
      - visual-repair
    expect_commit: false
    description:
      "reply-gate: verification and gate answer only, so no commit is expected. Confirm
      both repair commits are on fetched origin/master, follow Master Gate (and, per the
      full_ci_wait decision, the next scheduled Full CI) on a tip containing them, then
      answer CustomGate custom-e5fb73ab-8088-4474-84d2-5a41f70d08d1 for sase-1zz.6.4.2
      with the recheck option and evidence feedback."
decisions:
  full_ci_wait:
    ask:
      Should reply-gate also wait for a green scheduled Full CI on the repaired tip
      before answering?
    choices:
      full_ci:
        Answer after both checks pass, allowing several hours for the next scheduled
        Full CI
      gate_only:
        Answer once Master Gate is green; the qualifier follows the pending Full CI
        itself
    default: full_ci
    why:
      The qualifier requires a fresh green Full CI; answering early risks another owner
      gate
    answer: full_ci
proposed_by: bbugyi200.athena.1pc--review
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 16:49:43
status: wip
---

- **PROMPT:**
  [prompts/202612/repair_master_ci_and_answer_qualification_gate.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/repair_master_ci_and_answer_qualification_gate.md)

# Repair master CI and answer the SASE 0.19.1 qualification gate

## Context

Qualification phase `sase-1zz.6.4.2` (epic `sase-1zz.6.4`, plan
`plan:202612/qualify_and_ship_sase_0_19_1.md`) is verification-only. Its agent
`sase-1zz.6.4.2--2` raised CustomGate `custom-e5fb73ab-8088-4474-84d2-5a41f70d08d1`
("Coordinate SASE 0.19.1 CI repairs before rechecking PR 327") with two options:
`recheck` (feedback optional) and `track` (feedback required). Both relaunch the
qualifier, which re-verifies Master Gate on the exact tip, a fresh green scheduled Full
CI, core coverage, and PR 327 before any core cut, metadata refresh, or rehearsal. Bead
notes 52–55 hold the evidence.

On master `76a9dce932` (current tip at planning time):

- **Master Gate** run 50658521779 failed `lint`, `test (1)`, `test (4)`, and `test (7)`.
- **Full CI** run 50663338232 failed `lint`, `test (3.12/3.13/3.14)` (same causes), and
  `visual-test`. **Every scheduled Full CI since 2026-12-11 has failed**, and
  `visual-test` failed in each of the last five. Without the visual repair, the
  qualifier can never see a green Full CI.
- **sase-core** master `de84c0a697` CI and PR 362 head `e458adb75a` CI are green. The
  qualifier holds a core cut until SASE CI is green, and its approved plan owns that
  cut. This epic does not touch sase-core.

Governing decisions:

- `decisions:check-full-is-explicit`: phases verify with `sase tool run check`, not
  `just check-full`. Visual goldens are refreshed explicitly with
  `just fix-tui-screenshots`, which `lint_and_test.md` assigns to the changing agent.
- `decisions:guarded-recipes`: run the guarded `check` recipe through `sase tool run`.
- `decisions:ci-two-speed-split`: the gate needs both the per-SHA Master Gate and the
  scheduled Full CI.
- `decisions:triage-annotates-does-not-change-exit-codes`: an UNKNOWN failure counts as
  ours.
- `decisions:handoffs-end-through-host-completion`: waits go through staged
  `sase monitor start`, never an in-turn sleep.
- `decisions:project-labels-never-keys`: workers refresh project labels so render-time
  lookups stay in memory.

`visual-repair` depends on `gate-fixes` because even the scoped check includes
`tests/test_macro_terminology.py` via `tests/contract_manifest.txt`. A parallel visual
worker on the original tip would inherit the shard 1 failure. `reply-gate` depends on
both. Under `decisions:host-owned-completion`, the host creates commits after the worker
finishes. Record verification evidence in phase notes and resolve the landed SHAs from
fetched history in `reply-gate`.

## gate-fixes

Every root cause below was reproduced locally at `76a9dce932`. Re-fetch and rebase
first. If master moved, re-run the specific failing tests before editing.

1. **toobig lint**
   (`ERROR: VIOLATION: tests/test_bead/test_work_sase_block.py has 1016 lines (limit: 1000)`,
   from `3f42b610a8`). Split the file without dropping or weakening any test.
   - Move the shared helpers (`_catalog`, `_sample_prompts`, `_to_macro`, the body of
     the autouse `_pinned_compiler_catalogs` fixture, `_bob_task`, `_vcs`) into a new
     non-test helper module `tests/test_bead/work_sase_block_helpers.py`. Follow the
     existing `cli_work_helpers.py` naming and expose the fixture body as a plain
     function (for example `install_pinned_compiler_catalogs(monkeypatch)`).
   - Move the two CLI tests (`test_cli_refuses_rejected_blocks_before_any_mutation` with
     its parametrize, and
     `test_cli_routes_sase_block_preserves_legacy_research_and_no_mutation_on_error`)
     into a new `tests/test_bead/test_work_sase_block_cli.py`.
   - Each test module defines its own small autouse fixture that calls the shared
     installer. Do not import a fixture object across modules.
   - `pytest --collect-only -q` over the two files must report exactly the original 55
     tests. Every resulting file must be well under 1000 lines.
2. **Shard 1, `test_macro_string_literals_avoid_xprompt_terms`**. The only finding is
   `tests/test_directive_edit.py:302`, in
   `test_set_prompt_clan_summary_preserves_prompt_and_ignored_regions` (from
   `f0970fc596`). Change that test's marker pair to the canonical
   `%macros_enabled:false` / `%macros_enabled:true`. `%xprompts_enabled` is only the
   accepted legacy alias per `src/sase/macro/_disabled_regions.py`.
   - Do not add an allowlist entry.
   - Leave the other `%xprompts_enabled` literals alone: they are allowlisted and still
     exercise the alias.
3. **Shard 4 (3.12 only),
   `test_pending_gate_callout_renders_ahead_of_sase_context_without_io`** (from
   `b4fe4a28b5`).
   - `build_header_text(cheap=True)` reaches `humanize_cl_name` in
     `_agent_display_header_metadata_identity.py:332`. On a cold display cache that
     calls `cached_project_display_snapshot` → `sase_home()` →
     `state_write_guard._resolve_path` → `Path.resolve()`. On Python 3.12 that calls
     `Path.stat()`; on 3.13+ it calls `os.lstat`, which the test does not forbid.
   - Production contract: `_project_display_cache` says UI workers warm the snapshot and
     render paths never cold-load it. The fix is therefore in the test.
   - In that test, monkeypatch
     `sase._project_display_labels.cached_project_display_snapshot` to return an empty
     mapping, as `tests/ace/tui/widgets/test_agent_display_raw_prompt.py` does.
   - Add `"os.lstat"` to the module's `_ZERO_IO_TARGETS` so the guard fails on every
     Python version.
   - Verified during planning with a scratch pytest plugin on 3.14:
     - Forbidding `os.lstat` alone reproduces the failure:
       `ForbiddenFileIO ... os.lstat('/home') from sase/core/state_write_guard.py:240 in _resolve_path`.
     - Adding the stub makes all 9 module tests pass.
   - Before committing, confirm the unfixed test fails locally with only the `os.lstat`
     addition, then passes with the stub.
4. **Shard 7, `test_tui_app_import_stays_under_startup_budget`**: 11,907,433 bytes vs
   the 11,896,376 strict cap.
   - `tools/tui_import_closure --diff 96ed677a28` attributes +10,895 bytes to edits
     inside modules already on first paint. `96ed677a28` itself was already 162 bytes
     over. Largest contributors: `workflow_resume` +2,964, `updates_indicator` +2,067,
     `_directive_edit_identity` +1,790.
   - `sase.workflows.commit.workflow_resume` (17,307 bytes) reaches first paint only via
     `sase.workflows.commit.workflow` line 48, through the chain `tool_runs.header_chip`
     → `sase.tool.view_vocabulary` → `sase.finalizers` → `commit_repair_*` →
     `sase.workflows.commit`.
   - Move `from sase.workflows.commit.workflow_resume import resume_commit_workflow`
     into `CommitWorkflow.resume` as a use-site import. Its only call site is that
     method, and no test patches
     `sase.workflows.commit.workflow.resume_commit_workflow`.
   - Add `"sase.workflows.commit.workflow_resume"` to `_DEFERRED_MODULES` in
     `tests/ace/tui/test_app_import_budget.py` with a one-line comment.
   - Planning measurement with this exact edit: 2,763 modules, 11,890,126 bytes, 6,250
     under the cap.
   - Never touch the baseline, allowance, cap, or `<` (the ratchet-policy comment
     forbids it).
   - Re-measure on the rebased tip with `.venv/bin/python tools/tui_import_closure`.
     Concurrent landings (for example the in-flight forced-reuse work in
     `sase.agent.names._forced_reuse`) may consume headroom. If still at or over the
     cap, attribute with `--diff` and defer more first-paint-irrelevant edges the same
     way.

Verification:

- Run inline:
  - the targeted tests: `tests/test_macro_terminology.py`,
    `tests/ace/tui/widgets/test_agent_session_presentation.py`,
    `tests/ace/tui/test_app_import_budget.py`, both `test_work_sase_block*.py` files,
    `tests/test_directive_edit.py`, and the commit-workflow resume tests
    (`tests/test_commit_workflow_resume.py`,
    `tests/test_commit_workflow_resume_recovery.py`,
    `tests/test_commit_checkpoint_recovery_return.py`);
  - `just toobig` (not part of `just check`; it is the failing gate);
  - `just fix`.
- Then run `sase tool run check`.
- Record the measured footprint and test count in the phase note.

## visual-repair

`visual-test` (Full CI job 156337278548 on `76a9dce932`) runs
`just fix-tui-screenshots --check`. It failed on two timeouts plus drift: 2 new and 68
changed goldens, 1,141 unchanged. Both reproduce locally:
`TZ=UTC .venv/bin/python -m pytest -m visual tests/ace/tui/visual/test_ace_png_snapshots_updates_indicator.py`
gives 6 failed, 7 passed.

1. **Timeouts.** `test_updates_indicator_restart_pending_png_snapshot` waits for
   `indicator.render().plain == "updates:  ⚙  0:07  ⬆ 3 "`, and
   `test_updates_indicator_stopwatch_overtime_png_snapshot` waits for its overtime text.
   Both exceed 15s.
   - `60403aa4b1` changed the restart expectation and added the overtime test. Both
     failures reproduce at the widget level on `76a9dce932`. Fix the tests while
     preserving the widget behavior covered by `tests/test_updates_indicator.py`.
   - Restore the restart predicate to `"updates:  ⚙  ⬆ 3 "` and check that
     `indicator.gear_state == "restart_pending"`. Only a running update shows elapsed
     time. Adding a running update would change the gear under test.
   - Mirror `test_stopwatch_overtime_renders_solid_pill`. Set the fake clock to 1100
     before loading the run (start 1000) and its 20 samples of 372 seconds. Establish
     the `~7m` estimate, advance to 1500 and call `indicator._on_stopwatch_tick()`.
     Starting at 1500 filters out all samples (`too_few`). Keep the existing
     `8:20 / ~7m` expectation and verify overtime.
   - Recheck the indicator module on the tip containing `gate-fixes`. Expect an
     additional new overtime PNG once its wait succeeds. Inspect all creations and
     removals, even if the totals differ from the failed run.
2. **Drift.** Run `just fix-tui-screenshots` (the update form) through `/sase_monitor`
   with the `TESTING` / `TESTED` pair and a generous timeout. Follow the PNG snapshot
   rules in `lint_and_test.md` and read `tui.md` first.
   - Generation is not approval. Inspect the report under `.pytest_cache/sase-visual/`
     and the golden diff: every creation, and every update group (representative plus
     members).
   - Tie each group to the source commit that changed that rendering. Known groups:
     - `notification_*` and `tool_runs_notification` (~0.75–0.78% pixels)
     - `artifacts_split_selected_*` (~1.1–1.3%)
     - `models_panel_*` and `prompt_model_*` (~0.013–0.027%; these are the 8 goldens of
       ready task `sase-20k`)
     - `question_copy_panel_*`
     - `snippet_save_confirm_diff`
     - `updates_indicator_*`
     - any others the report lists
   - Commit only goldens whose change is intended.
   - A `partial` status means skipped goldens are not known to be current. Resolve them
     before committing.
   - A group that looks like a regression gets a code fix, or a `PROPOSED FOLLOW-UP:`
     note on this phase bead if it is out of scope. Never commit a regression golden.
3. **Verify.** After the refresh, run `just test-visual` (check-only) through a monitor
   and require exit 0. Then run `just fix` and `sase tool run check`.
   - In the phase note, record the per-group attribution and whether `sase-20k`'s 8
     goldens are now current. If they are, add `PROPOSED FOLLOW-UP: close sase-20k`.

## reply-gate

Verification and gate answer only (`expect_commit: false`). Make no repository edits and
never merge.

1. Read the `gate-fixes` and `visual-repair` phase notes. Fetch origin and identify the
   landed SHAs by matching the phase bead IDs in `SASE_BEAD` trailers and checking the
   diffs. Confirm both are ancestors of `origin/master`. Run
   `sase gate show -k custom -i custom-e5fb73ab-8088-4474-84d2-5a41f70d08d1 -j`. Require
   the expected `sase-1zz.6.4.2--gate` member, pending status, no existing acceptance or
   execution failure, and the same `recheck` option.
   - If someone already answered it, record that and stop. If already accepted,
     cancelled, failed or otherwise changed, report the state without resubmitting.
2. Find the Master Gate push run for the current `origin/master` tip (it must contain
   both commits).
   - If the run has yet to appear or finish, stage a bounded zero-weight `/sase_monitor`
     (about 1h) to follow it and finish through `/sase_final`.
   - Require `success` on that exact SHA.
   - Check prior attempts. Allow at most one failed-jobs rerun per run, only for a
     single confirmed transient, such as the `sase-20o` / `sase-20p` signatures or a
     runner/cache infrastructure error.
     > [!decision] full_ci_wait = full_ci Also require that the latest **scheduled**
     > Full CI (`full.yml`, `event=schedule`) on master is fresh, contains both commits
     > and completed with `success`. The cron requests a run every two hours, but the
     > December 20 starts at 05:09, 12:27 and 18:29 UTC were over six hours apart. If a
     > qualifying run has yet to appear or finish, stage a bounded zero-weight
     > `/sase_monitor` (allow about 10h) to follow it to completion. Do not dispatch
     > Full CI manually.

> [!decision] full_ci_wait = gate_only Do not wait for Full CI. Mention the latest
> scheduled Full CI status and URL in the feedback, and let the qualifier follow it.

3. After either monitor, repeat from step 1 without restarting an expired wait. If the
   wait expires without evidence, a required check stays red, or a new deterministic
   failure appears on a repaired tip, leave the gate pending and this phase open. Record
   a `PROPOSED FOLLOW-UP:` with the SHA, available run and job URLs, failing test, error
   and suspected source commit or the outstanding wait. Avoid an unbounded chain of
   retries.
4. Immediately before answering, fetch again and recheck the gate and latest run
   attempts. If master moved, repeat the checks for the new tip. When the required
   checks are green, answer once with
   `sase gate answer --no-detach -j -i custom-e5fb73ab-8088-4474-84d2-5a41f70d08d1 -k custom -o recheck -f "<feedback>"`.
   Keep the feedback factual and short:
   - the two repair commit SHAs and what each fixed;
   - the verified master tip;
   - the Master Gate run URL and conclusion;
   - the scheduled Full CI run URL, head SHA, status and conclusion if complete.
     Identify any pre-repair run explicitly under `gate_only`.
   - the actual current sase-core master and PR 362 CI status. Match each current head
     SHA to the latest `CI` attempt and link it. Report any change since planning.

   Do not approve or imply a merge. Do not run the core cut, a metadata refresh, or a
   rehearsal: the relaunched qualifier owns them under its approved plan.

5. Gate turns default to detached submission. The inline answer above must exit 0 with
   `status: answered` and `selected_option_ids: ["recheck"]`. Recheck `sase gate show`
   as in step 1 for answered status and confirm the qualifier launched via
   `gate_turn.followup_outcome` and `followup_agent`. If execution or launch is
   uncertain or needs attention, record that evidence and keep the phase open without
   answering again. Otherwise record the answer, CI evidence and relaunched turn in a
   phase note and close this phase.
