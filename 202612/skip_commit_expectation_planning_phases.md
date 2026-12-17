---
tier: tale
title: Skip commit expectation on large and xlarge planning phases
goal:
  'Only direct-implementation (xsmall, small, medium) epic phases are stamped for
  commits at launch, eliminating false "no commit: unexplained" outcomes on large/xlarge
  planning phases while preserving commit expectations on any approved tale coder they
  spawn.'
size: medium
decisions:
  skip_large_task_beads:
    ask:
      Also leave large/xlarge task beads unstamped until a proposed tale launches a
      coder?
    default: true
    why:
      "large/xlarge task beads also add #plan and hit the same false unexplained outcome
      on epics"
    answer: true
proposed_by: bbugyi200.athena.1o1
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-17 15:56:43
status: wip
---

# Plan: Skip commit expectation on `large` and `xlarge` planning phases

Implements Bob task `^fix-bad-no-commit` and fixes a false-positive defect in the
expected-commit policy (`sase-1yu`, `plan:202612/expected_commit_policy.md`).

Governing decisions: `decisions:host-owned-completion`,
`decisions:handoffs-end-through-host-completion`, `decisions:rust-core-required`,
`decisions:check-full-is-explicit`.

## Problem (verified)

Per `sase/memory/sase_sizes.md`, only `xsmall`, `small`, and `medium` epic phases (and
legacy sizeless phases, which normalize to `small`) implement directly. `large` and
`xlarge` phases receive `#plan` via `phase_requires_plan(assignment.size)` in
`src/sase/bead/work_prompt.py` and launch as planners whose job is to propose a `tale`
or a child `epic`.

However, `epic_work_segment_env` in `src/sase/bead/work_env.py` currently stamps
`SASE_COMMIT_EXPECTATION` (`mode: required`, `source: tag:work_phase_bead`, or
`mode: optional` on `expect_commit: false`) onto **every** phase segment regardless of
`assignment.size`. In live runs (`sase-1yx.6` and `sase-1yx.8`, both `size: xlarge`):

1. When the `--plan` turn proposes a child epic under `%auto`, it finishes with
   `loop_outcome="epic_approved"`, which `commit_expectation_settlement.py` settles as
   `NO COMMIT (unexplained): no qualifying commit and no NO_COMMIT_REASON`, firing a
   loud notification and appending a spurious `NO COMMIT (unexplained)` note onto the
   phase bead.
2. The `EpicApproval` `--gate` and `--mon` (`sase bead work <child-epic>`) turns inherit
   that stamp; when `--mon` completes (`EPIC CREATED ✓`) with no `--next`,
   `_monitor_terminal` classifies it as `dead_chain` and settles
   `NO COMMIT (unexplained): ended at --mon completed (no --next)`, rendering a loud
   amber `⊘ no commit: unexplained` chip on every `EPIC CREATED ✓` row.
3. When a `large`/`xlarge` phase proposes a **tale**, a rejected `PlanApproval` gate
   falsely settles `unexplained`, and an approved tale carrying `expect_commit: false`
   has its opt-out overridden to `required` because `inherited` outranks `request` in
   `apply_followup_commit_expectation` and `apply_launch_commit_expectation`.

The same root cause affects `task_work_segment_env` in `src/sase/bead/work_env.py`:
`render_task_prompt` appends `#plan` when `phase_requires_plan(issue.size)` is true (the
default size for newly created task beads is `large`), yet `task_work_segment_env`
stamps `SOURCE_WORK_TASK_BEAD` unconditionally.

## Why leaving planning launches unstamped (not `mode: optional`) is required

Leaving `large` and `xlarge` launches **unstamped** (no `SASE_COMMIT_EXPECTATION` env
var, matching `land_epic` and standalone `#plan` agents) is strictly superior to
stamping `mode: optional`:

- **Child epic path:** `--plan`, `--gate`, and `--mon` (`EPIC CREATED ✓`) stay
  completely unstamped — no `commit_expectation_status.json`, no dim
  `⊘ no commit: optional` chip, no spurious bead note, and no notification. Each
  `xsmall`/`small`/`medium` phase of the child epic gets its own stamp at launch.
- **Tale path:** `--plan` and `--gate` stay unstamped (so feedback and rejections never
  fire `NO COMMIT (unexplained)`). When the tale is approved and launches its coder
  follow-up (`role: code`) — via in-process accepted plan (`create_followup_artifacts`),
  out-of-process `PlanApproval` gate (`gate_turn/followup.py`), or direct approval
  (`plan_direct_approval_launch.py`) — `inherited` is `None`, so the coder starts a
  fresh assignment stamped `{mode: "required", source: "role:code"}` by default, or
  `{mode: "optional", source: "plan:<tale_ref>"}` if the approved tale itself declares
  `expect_commit: false`. Live precedent confirms unstamped planners (such as
  `sase-1zt.land--plan`) already transition cleanly to stamped `role:code` tale coders
  with their bead association preserved.
- Even if a `large`/`xlarge` phase bead carries `expect_commit=False` (from an older
  plan or after resizing), `epic_work_segment_env` must still leave it unstamped so it
  neither shows an `optional` chip on `EPIC CREATED ✓` nor downgrades an approved
  committing tale's coder to `optional`.

## Changes

### 1. Skip commit-expectation stamps for planning-sized launches (`sase`)

1. **`src/sase/bead/work_env.py` — `epic_work_segment_env`:**
   - Import `phase_requires_plan` from `sase.bead.work_prompt`.
   - Call `phase_commit_expectation_env(...)` and merge it into `env` **only** when
     `not phase_requires_plan(assignment.size)` (i.e. `xsmall`, `small`, `medium`, or
     legacy `None`).
   - When `phase_requires_plan(assignment.size)` is true (`large` or `xlarge`), omit
     `SASE_COMMIT_EXPECTATION` from `env` regardless of `assignment.expect_commit`.
   - Update `epic_work_segment_env`'s docstring to state this explicitly.

2. **`src/sase/bead/cli_work_handler_publish.py` — `_opted_out_phase_plan_ids`:**
   - Import `phase_requires_plan` from `sase.bead.work`.
   - Skip phases where `phase_requires_plan(assignment.size)` is true (alongside
     `assignment.expect_commit or assignment.agent_name not in launch_names`), since
     planning phases are never stamped and do not need plan-phase-ID lookup.

> [!decision] skip_large_task_beads 3. **`src/sase/bead/work_env.py` —
> `task_work_segment_env` & `src/sase/bead/cli_work_task.py`:**
>
> - Add keyword-only `size: PhaseSize | str | None = None` to
>   `task_work_segment_env(bead_id: str, *, size: PhaseSize | str | None = None)`.
> - Include `**commit_expectation_launch_env(SOURCE_WORK_TASK_BEAD)` only when
>   `not phase_requires_plan(size)` (`xsmall`, `small`, `medium`, or omitted/`None` for
>   legacy callers and sizeless tasks). Omit `SASE_COMMIT_EXPECTATION` when `size` is
>   `large` or `xlarge`.
> - Update `launch_task_bead_work` in `src/sase/bead/cli_work_task.py` to pass
>   `size=issue.size` to `task_work_segment_env(task_id, size=issue.size)`.
> - Update `task_work_segment_env`'s docstring accordingly.

> [!decision] skip_large_task_beads = no 3. Leave `task_work_segment_env(bead_id)` and
> `src/sase/bead/cli_work_task.py` unchanged so all task-bead launches keep stamping
> `SOURCE_WORK_TASK_BEAD`.

### 2. Core plan-validation schema description and inert-field warning (`sase-core`)

Open the linked `sase-core` checkout with `sase repo open sase-core -r "..."` and read
its `AGENTS.md` before editing (`decisions:rust-core-required`).

1. **`crates/sase_core/src/plan/validate.rs`:**
   - Update `PHASE_EXPECT_COMMIT_DESCRIPTION` to state that `expect_commit` applies only
     to `xsmall`, `small`, and `medium` phases because `large` and `xlarge` phases
     launch with `#plan` to propose a tale or child epic and are not stamped for
     commits. Keep the existing guidance (default `true`, set `false` only when the
     phase only runs commands or verifies state, explain why in `description`, never use
     it to excuse work that might turn out unnecessary because agents report that with a
     typed `NO_COMMIT_REASON`).
   - In `Validator::validate_phases`, right after validating `size` and `expect_commit`,
     when `mapping_value(phase, "expect_commit").and_then(YamlValue::as_bool).is_some()`
     and `matches!(size.as_str(), "large" | "xlarge")`, push a non-fatal warning (all
     `PlanValidationMode` variants so archived/launch plans stay valid):
     - `severity`: `"warning"`
     - `code`: `"phase-expect-commit-ignored"`
     - `field_path`: `format!("{phase_path}.expect_commit")`
     - `message`:
       ``"`expect_commit` has no effect on `large` and `xlarge` phases because they launch with `#plan` to propose a tale or child epic; omit it here and set `expect_commit` on the proposed tale or its `xsmall`/`small`/`medium` child phases instead"``
   - Do not emit `phase-expect-commit-ignored` when `expect_commit` has an invalid
     non-boolean type (`expect-commit-invalid` stays the sole diagnostic).
   - Keep `IssueWire::validate()` (`crates/sase_core/src/bead/wire.rs`) and
     `PhaseAssignmentWire.expect_commit` (`crates/sase_core/src/bead/work.rs`)
     unchanged: phase beads can be resized with `sase bead update --size`, historical
     beads must remain valid, and `PhaseAssignmentWire.expect_commit` continues to carry
     the bead's persisted opt-out flag faithfully while launch stamping decides planning
     vs direct execution from `size`.
   - Add Rust unit tests in `crates/sase_core/src/plan/validate.rs` covering:
     - `expect_commit: false` on `xsmall`/`small`/`medium` produces no
       `phase-expect-commit-ignored` warning.
     - `expect_commit: false` and `expect_commit: true` on `large` and `xlarge` keep
       `ok == true` and emit
       `("warning", "phase-expect-commit-ignored", "phases[N].expect_commit")` across
       `authoring`, `launch`, and `archived` modes.
     - `expect_commit: 'no'` on `large` emits only `expect-commit-invalid` (no ignored
       warning).
     - `plan_frontmatter_schema("epic")` `phases[].expect_commit` description states
       that it applies to `xsmall`/`small`/`medium` phases and that `large`/`xlarge`
       phases run `#plan`.

### 3. Docstrings, `--explain`, skill template, and reference docs (`sase`)

Read `sase/memory/docs_writing.md` and `sase/memory/generated_skills.md` before editing
docs or skill templates. No `sase/memory/` note states anything false about this
behavior, so no memory files are modified.

1. **`src/sase/axe/commit_expectation_stamp.py` &
   `src/sase/axe/commit_expectation_plan.py`:**
   - Update module docstrings so they no longer claim `"size ... never decide it"` and
     accurately document that only direct-implementation (`xsmall`, `small`, `medium`,
     or legacy sizeless) `work_phase_bead` launches — and `work_task_bead` launches
     under `skip_large_task_beads` — are stamped, while `large`/`xlarge` launches run
     `#plan` as unstamped planners whose approved tale coders receive `role:code` (or
     the tale's own `expect_commit: false`).
2. **`src/sase/main/plan_explain.py`:**
   - Update `EPIC_PLAN_EXPLANATION` so it states that every `xsmall`, `small`, and
     `medium` phase agent is expected to land a commit (`large` and `xlarge` phases
     launch with `#plan` to propose a tale or child epic and are not stamped for
     commits; any tale or child epic they propose carries its own expectations), and
     that `expect_commit: false` applies only to `xsmall`, `small`, or `medium` phases.
   - Preserve the existing assertion tokens tested by `tests/test_plan_validate.py`
     (`expect_commit: false`, `runs commands`, `verifies state`, `NO_COMMIT_REASON`,
     `say why in its\n\`description\``).
3. **`src/sase/macros/skills/sase_plan.md`:**
   - Update the commit-expectation bullet to clarify that only tale coders and
     `xsmall`/`small`/`medium` epic phase agents are expected to land a commit (`large`
     and `xlarge` phases launch with `#plan` to propose a tale or child epic and are not
     stamped for commits), and set `expect_commit: false` only on tales or
     `xsmall`/`small`/`medium` phases.
   - Preserve the exact phrases checked by
     `test_sase_plan_skill_teaches_the_commit_opt_out` in
     `tests/main/test_init_skills_source_content.py` and add an assertion for the size
     scoping.
   - Edit only the source template; do **not** run `sase skill init` or touch chezmoi
     files from an unlanded tree (`sase/memory/generated_skills.md`).
4. **`docs/reference/work-units/plan-format.md` &
   `docs/reference/agents/output-variables.md`:**
   - Update the commit-expectation paragraph in `plan-format.md` to state that only tale
     coders and `xsmall`/`small`/`medium` epic phases are expected to land a commit
     (`large`/`xlarge` phases launch with `#plan` to propose a tale or child epic and
     ignore `expect_commit` with a validation warning).
   - Update the `NO_COMMIT_REASON` section in `output-variables.md` to reflect that
     direct-implementation (`xsmall`/`small`/`medium`) phase workers (and direct task
     workers under `skip_large_task_beads`) plus tale coders are stamped, while
     `large`/`xlarge` planning phases (and tasks under `skip_large_task_beads`) are
     unstamped until an approved tale launches a coder.

### 4. Tests (`sase`)

1. **`tests/test_commit_expectation_launch_entry_points.py`:**
   - Replace the old test asserting `e1.2` (`PhaseSize.LARGE`) is stamped with full
     size-matrix coverage for `epic_work_segment_env`:
     - `XSMALL`, `SMALL`, `MEDIUM`, and legacy `None` are stamped with
       `SOURCE_WORK_PHASE_BEAD`.
     - `LARGE`, `XLARGE` (including when `expect_commit=False` and when targeted via
       `launch_names`), and `e1.land` have no `SASE_COMMIT_EXPECTATION_ENV`.
   - Under `skip_large_task_beads`: parametrize `task_work_segment_env` across `None`,
     `XSMALL`, `SMALL`, `MEDIUM` (stamped `SOURCE_WORK_TASK_BEAD`) and `LARGE`, `XLARGE`
     (unstamped); update `tests/test_bead/test_cli_work_task.py`
     (`test_task_work_launch_query_includes_plan_for_large_tasks`) to assert the
     captured segment env omits `SASE_COMMIT_EXPECTATION_ENV` for `LARGE`/`XLARGE` tasks
     and includes it for `SMALL` tasks.
2. **`tests/test_commit_expectation_plan_optout.py` &
   `tests/test_bead/test_epic_from_plan_expect_commit.py`:**
   - Verify `epic_work_segment_env` leaves `large` and `xlarge` phases unstamped even
     when `expect_commit=False`.
   - Extend `OPTED_OUT_PLAN` in `test_epic_from_plan_expect_commit.py` to include a
     `large` or `xlarge` phase alongside `small` and opted-out `xsmall` phases,
     verifying the end-to-end `create_and_launch_epic_from_plan` flow stamps `small` as
     `required`, opted-out `xsmall` as `optional`, and leaves `large`/`xlarge` and the
     lander unstamped (`None`).
3. **`tests/test_commit_expectation_acceptance.py`:**
   - Add cross-phase regression anchors:
     - **`xlarge` phase proposing a child epic (`sase-1yx.6` / `sase-1yx.8`
       regression):** `epic_work_segment_env` produces no stamp; `--plan` finalizing
       with `epic_approved` and `--mon` settling `completed` with no `--next` write no
       `commit_expectation_status.json`, produce
       `load_agent_commit_expectation(...) is None`, send zero notifications, and append
       zero bead notes.
     - **`large` phase proposing a committing tale:** `--plan` is unstamped; approved
       tale coder follow-up (`role="code"`) gets
       `{mode: "required", source: "role:code"}`, preserves `phase_bead_id`, settles
       `met` when it commits, and settles loud `unexplained` (with bead note on the
       phase bead) if it finishes clean.
     - **`large` phase proposing an opted-out tale (`expect_commit: false`):** `--plan`
       is unstamped; approved tale coder follow-up receives
       `{mode: "optional", source: "plan:<tale_ref>"}` (no longer overridden by a
       planner stamp) and settles quietly as `optional_none`.
     - **`large` phase whose `PlanApproval` gate is rejected with no follow-up:**
       unstamped `--plan` and `--gate` write no `commit_expectation_status.json`,
       notification, or bead note.
     - Under `skip_large_task_beads`: **`large` task bead** launched with
       `task_work_segment_env("sase-42", size=PhaseSize.LARGE)` is unstamped and
       produces no spurious `unexplained` status/note/notification when proposing an
       epic.
4. **`tests/test_plan_validate.py` & `tests/main/test_init_skills_source_content.py`:**
   - Update `test_facade_rehydrates_the_phase_and_tale_commit_opt_out` to use a `medium`
     phase for the warning-free `expect_commit: false` check and add assertions that
     `expect_commit: false` on a `large`/`xlarge` phase stays `ok=True` with a
     `phase-expect-commit-ignored` warning.
   - Assert that `EPIC_PLAN_EXPLANATION`, `plan_frontmatter_schema("epic")`'s
     `phases[].expect_commit` description, and `sase_plan.md` state that commit
     expectations apply only to `xsmall`/`small`/`medium` phases (`large`/`xlarge`
     phases launch with `#plan`).

## Verification and landing

1. In the linked `sase-core` checkout:
   - Run `just fmt` and `sase tool run check` (`decisions:check-full-is-explicit`,
     `sase-core/AGENTS.md`).
2. In `sase`:
   - Read `sase/memory/lint_and_test.md`, then run `just fix` and `just check` (which
     rebuilds `sase_core_rs` automatically from the modified linked `sase-core` checkout
     and runs lint, typecheck, docs checks, and scoped tests, plus targeted `pytest`
     runs on all modified commit-expectation, bead-work, skill-content, and
     plan-validation test files).
3. Submit commits for both `sase-core` and `sase` through `/sase_final`
   (`decisions:host-owned-completion`); the host commits `sase-core` first and
   automatically updates `sase-core-revision.txt` with its pushed SHA before committing
   `sase`.
