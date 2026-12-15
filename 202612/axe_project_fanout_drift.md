---
tier: tale
title:
  Re-expand AXE project fan-out on project changes; degrade mirror jobs on missing
  workspaces
goal:
  Running routines follow project add/disable/rename/move without a scheduler restart,
  and mirror jobs never crash with a traceback on a missing or non-VCS workspace.
size: medium
decisions:
  missing_workspace:
    ask:
      Should a mirror job for an enabled project with a missing workspace report an
      error every pass?
    choices:
      quiet:
        Quiet no-op plus a warning log line; doctor and project show still flag the
        project
      error:
        One-line check_error (no traceback) every pass until the project is fixed or
        disabled
    default: quiet
    why:
      Mirror jobs already keep local-setup problems quiet; doctor flags non-launchable
      projects
    answer: quiet
proposed_by: bbugyi200.athena.1n3
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 13:27:14
status: wip
---

# Re-expand project fan-out when projects change, and degrade mirror jobs cleanly on a missing workspace

## Problem

An AXE error digest reported 8 failures from two `external_mirror` jobs,
`external_issue_mirror[bob-sase]` and `external_pr_mirror[bob-sase]`. Each one was a raw
`VCSProviderNotFoundError` traceback for the `bobs-org/bob-sase/` workspace, which no
longer exists.

Timeline, reconstructed from the routine's `status.json`, the project specs, and the
per-run `*.context.json` files:

- The repo was renamed from `bobs-org/bob-sase` to `bobs-org/sase-bob`. The
  `external_mirror` routine process started at 10:59:32. At that point `bob-sase` was
  still enabled, but its workspace was already gone (the run context shows
  `enabled: true, launchable: false`). The routine therefore expanded
  `external_*_mirror[bob-sase]`.
- At about 11:02 the `bob-sase` project was explicitly disabled and the `sase-bob`
  project was created.
- The routine kept running the `[bob-sase]` instances every 15 minutes (still failing at
  13:02). It never gained `[sase-bob]` instances, so the renamed project is not mirrored
  at all.

### Root cause 1: project fan-out is frozen for a routine's lifetime

`for_each: {source: projects}` is expanded once. `sase axe routine run <name>` calls
`load_axe_config()`, which calls `parse_lumberjacks()` and then sase-core's
`expand_chop_targets()`. `Lumberjack` keeps the resulting `LumberjackConfig` for its
whole life: `_lumberjack_tick.py::_run_tick` iterates `self.config.chops`. The
orchestrator respawns a routine only when it exits.

The 30-second cache in `_config_targets.py::project_target_rows()` only helps
short-lived callers such as the TUI inventory and `sase axe job list`. Those already
show the current fan-out, but the running routine does not. As a result, disabling,
enabling, adding, renaming, or moving a project has no effect on running routines until
the scheduler is restarted.

### Root cause 2: mirror jobs crash on an unresolvable workspace

`external_mirror/issues.py::run_issue_mirror_for_project()` calls
`supports_issue_listing()`. The PR job (`scripts/sase_chop_external_pr_mirror.py`) calls
`get_vcs_provider()` directly, and `pr_sync.py::sync_external_pull_requests()` then
probes again with `supports_pull_requests()`. All of these raise
`VCSProviderNotFoundError` for a workspace directory that does not exist or has no VCS,
so the job exits 1 with a traceback instead of returning a classified result.
`sase bead sync-external` shares `run_issue_mirror_for_project()` and crashes the same
way. `sase patch sync-external` (`main/patch_sync.py`) already catches per-project
exceptions.

### Governing decisions

- `decisions:project-labels-never-keys`: long-lived processes revalidate project state
  at worker or tick boundaries. Routines already call
  `refresh_project_display_snapshot()` at tick start, but that revalidation never
  covered their job fan-out. This plan extends the same tick-boundary rule to fan-out.
- `decisions:rust-core-required`: target expansion stays in sase-core
  (`axe_chop/targets.rs`, `expand_chop_targets`). This plan only re-runs the existing
  expansion. It needs no sase-core change and no `sase-core-revision.txt` bump.

## Approach

### 1. Restart a routine when its project targets drift

Use a clean process restart, not an in-process config swap. The restart path re-runs the
full startup that is already tested: config load, expansion, the status file, metrics,
and persisted cadence. The orchestrator already supports a clean restart with no backoff
through exit code 75 (`ROUTINE_SWAP_RESTART_EXIT_CODE`, used for code swaps). Project
lifecycle changes are rare, so the restart costs almost nothing. An in-process swap
would have to reconcile interval changes, the `schedule` job, status and metrics, and
all the state keyed by job name.

- **Record the expansion baseline at parse time.** In `src/sase/axe/_config_targets.py`,
  make `parse_lumberjacks()` call the project-row loader at most once per call. Today it
  calls the loader once per project-sourced job, and those calls happen to hit the same
  cache. Add a pure helper, `project_targets_fingerprint(rows) -> str`: canonical JSON
  with sorted keys, rows sorted by `project`, optionally hashed.
- **Store the baseline on the routine config.** Add a field to `LumberjackConfig` in
  `_config_types.py`, for example `project_targets_fingerprint: str | None = None`. Set
  it to the fingerprint of the rows that produced that routine's expansion, or `None`
  when the routine has no enabled job with `for_each.source == "projects"`. Include
  every row field. Per sase-core `project_spec.rs`, `launchable` depends only on
  enablement and whether the workspace directory exists, not on RUNNING churn, so the
  fingerprint stays stable between real changes.
- **Check for drift at the tick boundary.** Add a helper next to `_held_for_code_swap()`
  in `_lumberjack_core.py`, for example `_restart_for_project_target_drift() -> bool`.
  Call it at the very top of `_lumberjack_tick.py::_run_tick`, right after the code-swap
  hold.
  - It must run before batch recovery, job dispatch, and `write_last_tick_at`. That way
    the skipped tick does not advance `cadence.json`, and `first_tick_delay` makes the
    restarted routine tick at once.
  - When `self.config.project_targets_fingerprint` is not `None`, load the current rows
    through `project_target_rows()` (the 30-second cache is fine) and compare
    fingerprints.
  - On drift, log one line that names the added, removed, and changed project names, for
    example
    `Project targets changed (added: sase-bob; removed: bob-sase); restarting to re-expand jobs`.
    Then request a clean restart, stop the loop, and return without running jobs.
  - If loading the rows fails, log a warning and run the tick on the current expansion.
    A transient read error must never crash the routine or cause a restart loop.
  - Routines without project-sourced jobs must never call the loader.
- **Make the clean-restart signal carry a reason.** Today `swap_restart_requested` (in
  the `_lumberjack_core.py` init, the `_lumberjack_shared.py` protocol, and
  `axe/cli.py::handle_axe_lumberjack_run`) together with
  `orchestrator._restart_after_code_swap()` hard-code the code-swap story.
  - Replace the flag with a reason-carrying request and keep exit code 75.
  - Make the orchestrator's stderr line reason-neutral, for example
    `Routine 'X' requested a clean restart; restarting it`. The routine's own log line
    records the specific reason.
  - Code-swap behavior and its existing tests must stay unchanged. Rename symbols only
    if every reference moves together and symvision stays clean. Read the `symvision`
    reference memory if it reports anything.

### 2. Classify unresolvable workspaces in the mirror jobs

- **Issue mirror.** In
  `src/sase/external_mirror/issues.py::run_issue_mirror_for_project()`, before the
  capability probe:
  - If the workspace directory does not exist (after `~` expansion), return a
    `MirrorReport` with `degraded="workspace_not_found"`. Set `degraded_detail` to name
    the path and the fix: correct `WORKSPACE_DIR`, or run
    `sase project disable <project name>`.
  - Wrap `supports_issue_listing()` so that `VCSProviderNotFoundError` becomes the
    existing `degraded="unsupported_provider"`, with the error text as the detail.
  - In both cases, record the tracker probe with the existing `unsupported` outcome plus
    the detail. Add a new probe outcome only if the doctor's external-mirror rendering
    needs one.
  - Leave backoff state alone in both cases. These are local setup problems, not tracker
    failures.
- **PR mirror.** In `src/sase/scripts/sase_chop_external_pr_mirror.py`, apply the same
  workspace-exists check before resolving the provider. Catch `VCSProviderNotFoundError`
  from `get_vcs_provider()` and map it to the existing `pull_requests_unsupported` no-op
  reason. Also make `sync_external_pull_requests()` catch the error from its own
  `supports_pull_requests()` probe, so the shared function never raises for this case.
  Its CLI caller already tolerates exceptions.
- **Reason names.** Keep `workspace_not_found` distinct from the existing
  `missing_target_workspace` (a blank target value) and from the `missing_workspace`
  used by `patch_sync.py` (a blank `WORKSPACE_DIR`).

> [!decision] missing_workspace = quiet `workspace_not_found` is a quiet degraded no-op.
> The issue job logs it as a warning (leave it out of `_CHECK_ERROR_REASONS`), and the
> PR job returns it as a no-op reason with status `no_op`.

> [!decision] missing_workspace = error Add `workspace_not_found` to the issue job's
> `_CHECK_ERROR_REASONS`, and give the PR job the same `check_error` status through its
> `_check_error()` helper. The error text is the one-line detail, never a traceback.
> `unsupported_provider` and `pull_requests_unsupported` stay quiet either way.

## Tests

- `tests/test_axe_lumberjack_config_parsing.py`: the fingerprint is `None` without
  project-sourced jobs and set with them. It is stable when rows are reordered. It
  changes when a project is disabled, a project is added, or a project's `workspace_dir`
  or `launchable` changes. The row loader is called once per `parse_lumberjacks()` call.
- `tests/test_axe_lumberjack.py`, alongside the code-swap hold tests:
  - When rows have drifted, a tick requests a clean restart with a reason, stops the
    loop, runs no jobs, and leaves `cadence.json` unwritten.
  - When rows are unchanged, the tick runs normally.
  - When the loader raises, the routine logs a warning and ticks normally.
  - A routine whose fingerprint is `None` never calls the loader.
- `tests/test_axe_cli_lumberjack.py` and `tests/test_axe_orchestrator.py`: a drift
  restart exits 75, and the orchestrator respawns the routine with no backoff and no
  failure record. Existing code-swap cases still pass.
- `tests/test_axe_chop_external_issue_mirror.py`,
  `tests/test_bead_sync_external_cli.py`, and
  `tests/test_axe_chop_external_pr_mirror.py`:
  - A nonexistent workspace directory raises no exception, returns the
    `workspace_not_found` reason, and gets the status the decision selects.
  - An existing directory with no VCS returns the unsupported reason.
  - Backoff state is untouched.

## Docs

Read the `docs_writing` reference memory before editing anything under `docs/`.

- `docs/reference/automation/scheduler-jobs.md`:
  - In the `for_each` bullet (around "accepts literal target rows or
    `source: projects`"), state that a running routine re-checks its project-sourced
    fan-out every tick, and that a change (a project added, disabled, renamed, or moved)
    restarts the routine to re-expand its jobs.
  - In the "Builtin `external_pr_mirror`" section and the matching issue-mirror text,
    document `workspace_not_found` and how it is reported.
- `docs/reference/automation/scheduler.md`: extend the "Persisted cadence" bullet to say
  that a project-target restart, like a code-swap restart, does not skip a due tick.

## Out of scope

- General hot-reload of edited `sase.yml` routine config. That still needs a scheduler
  restart.
- Pruning per-instance state directories left by removed targets, such as
  `chops/external_issue_mirror[bob-sase]/`. They are harmless history.
- Changing sase-core's `for_each` expansion to skip non-launchable projects.

## Verification

Read the `lint_and_test` reference memory and run the verification it prescribes before
finishing.
