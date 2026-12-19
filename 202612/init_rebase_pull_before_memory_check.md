---
tier: tale
title: Rebase/pull before checking memory drift in sase init
goal:
  Ensure sase init and memory init rebase/pull target repositories before checking
  whether memory files need updating so stale checkouts never cause false drift or
  rebase conflicts.
size: medium
decisions:
  check_mode_sync:
    ask: Should bare sase init --check also rebase/pull before checking drift?
    choices:
      apply_only:
        Keep --check read-only and offline everywhere; only mutating init runs pull
        first
      bare_init_check:
        Pull on bare sase init --check too (including TUI preview); keep subcommand
        --check offline
    default: apply_only
    why:
      Preserves the read-only/offline --check contract while syncing every mutating init
      run
    answer: apply_only
proposed_by: bbugyi200.athena.sase-20s
proposed_with: agy/gemini-4-neon-high
bead: sase-20s
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 08:13:36
status: wip
---

- **BEAD:**
  [sase-20s](https://github.com/sase-org/sase--beads/blob/main/pages/sase-20s/README.md)

# Rebase/Pull Before Checking Memory Drift in `sase init`

## Context & Problem

Today, bare `sase init` (including `--yes`, `--all`, and `-p/--project`) and
`sase init memory` / `sase memory init` only run `git pull --rebase` **after** checking
memory drift, writing generated files, and committing
(`src/sase/main/init_memory/project_deploy.py` and
`src/sase/main/_init_chezmoi_deploy.py`).

When a local checkout (or the chezmoi repo when `use_chezmoi: true`) is behind its
upstream:

1. **False drift + rebase conflicts**: Another machine or landed PR already updated
   `AGENTS.md`, `CLAUDE.md`, or `sase/memory/sase.md`. `plan_init_memory()` compares
   against stale local files, reports drift, regenerates and commits stale output, and
   then `git pull --rebase` conflicts.
2. **Missed drift / stale generation**: Upstream added or edited memory notes or
   `sase/sase.yml` without regenerating `AGENTS.md` (or alongside newer templates).
   Checking before pulling either reports "current" falsely or regenerates `AGENTS.md`
   missing the remote changes.

### Governing Decisions

- `decisions:readable-agents-md`: `AGENTS.md` and `CLAUDE.md` are committed projections
  checked in CI via `sase validate` (`sase init memory --check`). Subcommand `--check`,
  `sase validate`, and `sase doctor` must remain strictly read-only and offline.
- `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`: Inside SASE agent/monitor runs, git
  synchronization and commits are host-owned (`agent_marker_present()`). Agent runs must
  not rebase/pull the workspace or shared chezmoi repo mid-turn.
- `decisions:check-full-is-explicit`: Final verification uses `just check`.

## Design

### 1. Shared Pre-Check Git Sync Module: `src/sase/main/_init_git_sync.py`

Create a small, dedicated module `src/sase/main/_init_git_sync.py` (keeping
`_init_chezmoi_deploy.py` and `project_deploy.py` well under the 500-line cap) with:

- `GitSyncResult` (frozen dataclass):
  - `status: Literal["synced", "skipped", "failed"]`
  - `git_root: Path | None = None`
  - `summary: str | None = None`
  - `error: str | None = None`
- `rebase_pull_repo(repo_path: Path, *, command_label: str) -> GitSyncResult`:
  1. Run `git -C <repo_path> rev-parse --show-toplevel` via `run_with_git_lock_retry`.
     If `git` is missing (`FileNotFoundError`), `returncode != 0`, or stdout is blank,
     return `GitSyncResult("skipped", summary="not a git repository")`.
  2. Resolve `git_root = Path(stdout.strip()).resolve(strict=False)`.
  3. Check upstream tracking via
     `git -C <git_root> rev-parse --abbrev-ref --symbolic-full-name @{u}`. If
     `returncode != 0` (detached HEAD or local branch without upstream), return
     `GitSyncResult("skipped", git_root=git_root, summary="no upstream configured")`.
  4. Run `git -C <git_root> pull --rebase --autostash` via `run_with_git_lock_retry`.
     - Using `--autostash` is essential: on clean worktrees it behaves identically to
       `git pull --rebase` (no stash created), while on dirty worktrees it preserves
       SASE's supported fold-commit workflow (e.g., local edits to `sase/memory/*.md` or
       `AGENTS.md`) across the rebase. If the rebase or stash-pop conflicts, git exits
       non-zero and preserves the stash safely.
  5. If `returncode != 0`, build a concise error from
     `stderr.strip() or stdout.strip() or "git pull --rebase failed"` and return
     `GitSyncResult("failed", git_root=git_root, error=f"{command_label}: pull failed in {git_root}: {detail}")`.
  6. If `returncode == 0`, invalidate process-level config/registry caches
     (`clear_config_cache()`, `reset_repo_identity_caches()`,
     `reset_task_type_registry_cache()`) so newly pulled `sase/sase.yml`,
     `dot_config/sase/sase.yml`, or `sase/task_types.json` are immediately visible to
     planning, and return
     `GitSyncResult("synced", git_root=git_root, summary=first_stdout_line)`.
- `sync_init_repos(...) -> tuple[GitSyncResult, ...]`:
  - Parameters:
    - `args: argparse.Namespace`
    - `command_label: str`
    - `include_project: bool = True`
    - `include_chezmoi: bool = True`
    - `project_root: Path | None = None`
    - `chezmoi_home: Path | None = None`
  - **Per-invocation deduplication**: Track already-synced resolved `git_root` paths in
    a `set[Path]` stored on `args._init_onboarding_context.synced_git_roots` (when
    present) or `args._init_synced_git_roots` (created lazily for standalone
    invocations).
    - Prevents double-pulling when bare `sase init` syncs before `plan_specs()` and
      later invokes `run_init_memory(apply_args)`.
    - Prevents pulling the shared chezmoi repo more than once across `sase init --all` /
      `sase init -p ...`.
    - Prevents double-pulling when `cwd` is itself inside the chezmoi repository.
  - **Agent / monitor boundaries**:
    - Skip project repo sync when `agent_marker_present()` is True.
    - Skip chezmoi repo sync when `not get_use_chezmoi()` or
      `not home_memory_deploy_allowed()` (extract/reuse `_home_memory_deploy_allowed`
      cleanly without circular imports).
  - **Project repo**: When `include_project`, not in an agent run, and
    `is_project_directory(effective_project_root)`, call
    `rebase_pull_repo(effective_project_root, command_label=command_label)` (skipping if
    its resolved `git_root` is already in `synced_git_roots`, and recording it on
    `"synced"` or `"skipped"`).
  - **Chezmoi repo**: When `include_chezmoi`, `get_use_chezmoi()`, and
    `home_memory_deploy_allowed()`, resolve
    `chezmoi_git_root = (chezmoi_home or CHEZMOI_HOME).parent`. Skip if already synced;
    otherwise acquire `chezmoi_deploy_lock(chezmoi_git_root, command_label)` (reentrant
    with `defer_chezmoi_deploy()`) around
    `rebase_pull_repo(chezmoi_git_root, command_label=command_label)`. Catch
    `LockTimeoutError` and return a `"failed"` `GitSyncResult` with the standard timeout
    message.
  - **Output discipline**: Do not write directly to `stdout` inside `_init_git_sync.py`
    so `--check --json` output is never corrupted; callers render errors/status via
    their own console/stderr handling.

### 2. Wire Pre-Check Sync into Bare `sase init` (`src/sase/main/init_onboarding.py` & Batch Helpers)

1. **`src/sase/main/_init_onboarding_batch.py`**:
   - Add `synced_git_roots: set[Path] = field(default_factory=set)` to
     `InitOnboardingBatchContext`.
2. **`src/sase/main/_init_onboarding_types.py`** and
   **`src/sase/main/init_check_json.py`**:
   - Add optional `error: str | None = None` to `InitRunResult` and
     `cwd_check_row(..., error: str | None = None)`, and pass `error=result.error` to
     `target_check_row` / `cwd_check_row` when `result.error` is set so JSON mode
     surfaces sync failures cleanly.
3. **`src/sase/main/init_onboarding.py`**:
   - Decide whether to run pre-check sync in `_run_init_onboarding_result` and
     `run_init_onboarding_all`:

> [!decision] check_mode_sync = apply_only Run pre-check sync only when
> `not getattr(args, "check", False)`. `sase init --check`, `--all --check`,
> `-p --check`, and `--check --json` stay strictly read-only and offline, matching
> existing CLI help and docs.

> [!decision] check_mode_sync = bare_init_check Run pre-check sync for bare `sase init`
> in both apply mode and `--check` mode (including `--all --check`, `-p --check`, and
> TUI `i`/`I` preview). Keep `run_init_check` (used by `sase init memory --check`,
> `sase memory init --check`, `sase validate`, and `sase doctor`) strictly read-only and
> offline with no git sync.

- In `_run_init_onboarding_result`:
  - Ensure `args._init_onboarding_context` is initialized before sync.
  - Compute `active_specs = _active_onboarding_specs(specs)` and keep the early return
    for empty `active_specs`.
  - **Before** `prepare_project_memory_opt_in(args)` (so `-M` does not dirty
    `sase/sase.yml` before pulling) and **before** `plan_specs(args, active_specs)`:
    - Call
      `sync_init_repos(args, command_label="init", include_project=any(spec.scope == "project" for spec in active_specs), include_chezmoi=manage_chezmoi_deploy)`.
    - If any result has `status == "failed"`:
      - Print each error in red when `should_render` (or to `stderr` when not rendering
        and not `json_mode`).
      - Build `result = InitRunResult(1, "failed", error="; ".join(errors))`.
      - Emit JSON when `json_mode`, and return `result` without running `plan_specs` or
        writes (fail closed).
- In `run_init_onboarding_all`:
  - Inside `with defer_chezmoi_deploy() as deferred_chezmoi:` and **before** iterating
    `for target in selected:`:
    - When pre-check sync is enabled for this invocation, call
      `sync_init_repos(project_args(args, batch_context), command_label=scope, include_project=False, include_chezmoi=True)`.
    - If chezmoi sync fails: report the error (human or JSON) and return `1` before
      checking projects.
  - Inside the per-project loop (`with working_directory(target.workspace_dir):`),
    `_run_init_onboarding_result(..., manage_chezmoi_deploy=False)` syncs that project's
    primary workspace before `plan_specs()`. If a project's pull fails,
    `_run_init_onboarding_result` returns `InitRunResult(1, "failed", error=...)`, which
    `run_init_onboarding_all` tallies under `failed` while isolating the failure and
    continuing to remaining projects.

### 3. Wire Pre-Check Sync into Direct `sase init memory` / `sase memory init` (`src/sase/main/_init_memory_apply.py`)

In `run_init_memory(args)`:

1. Keep the `-M --check` rejection intact: if `getattr(args, "check", False)` is True,
   run `prepare_project_memory_opt_in(args)` (which rejects `-M --check` without
   writing) and delegate to `run_init_check(...)` — **never** run git sync on
   `sase memory init --check` or `sase init memory --check` (protecting `sase validate`
   and CI).
2. When `not getattr(args, "check", False)`:
   - **Before** `prepare_project_memory_opt_in(args)` and **before**
     `load_memory_inputs(args)` / `memory_root_plans(inputs)`:
     - Call
       `sync_init_repos(args, command_label=COMMAND_LABEL, include_project=True, include_chezmoi=True)`.
     - If bare `sase init` already synced those roots in this invocation, deduplication
       makes this a no-op.
     - If any result has `status == "failed"`, print each `result.error` to `sys.stderr`
       and return `1` (fail closed before writing or modifying `sase/sase.yml`).

### 4. Documentation Updates

Consult `docs_writing.md` via `/sase_memory_read` before modifying documentation, then
update:

- `docs/reference/agents/initialization.md`: Document that `sase init` rebases/pulls
  (`git pull --rebase --autostash`) the target project repo (and chezmoi repo when
  `use_chezmoi: true`, outside agent runs) before checking memory/initialization drift,
  fails closed on pull failure, skips repos without an upstream, and isolates
  per-project pull failures in `--all`/`-p`.
  - Under `check_mode_sync = apply_only`, keep `--check` documented as strictly
    read-only and offline.
  - Under `check_mode_sync = bare_init_check`, document that bare `sase init --check`
    pulls before checking while `sase init memory --check`, `sase validate`, and
    `sase doctor` remain strictly read-only and offline.
- `docs/reference/agents/memory-initialization.md`: Document that `sase memory init` /
  `sase init memory` (apply mode, outside agent runs) runs
  `git pull --rebase --autostash` before checking/regenerating memory files, while
  `--check` stays read-only and offline.

### 5. Test Isolation & Verification Plan

1. **Suite checkout guard (`tests/_conftest_environment.py`)**:
   - Add an autouse fixture modeled after `_forbid_bare_git_sdd_init_in_repo_checkout`
     that wraps `sase.main._init_git_sync.rebase_pull_repo`: if `repo_path` resolves
     inside the live suite checkout (`_is_repo_checkout_workspace`), record the hit,
     skip the real pull, and fail the test in teardown. This guarantees no test can ever
     accidentally run `git pull --rebase` against a developer or agent checkout.
   - Update any existing tests in `tests/main/test_init_onboarding_*.py` (and
     `tests/main/test_repo_init_handler.py` / `tests/main/test_init_skills_apply.py`)
     that call `run_init_onboarding` without `monkeypatch.chdir(tmp_path)` so they chdir
     to an isolated `tmp_path` instead of running in the suite checkout.
2. **New test suite (`tests/main/test_init_git_sync.py`)**:
   - **Real git integration tests** using local bare remotes and two clones in
     `tmp_path`:
     - Clone A updates and pushes `sase/memory/sase.md` / `AGENTS.md` / `CLAUDE.md`;
       stale Clone B runs bare `sase init --yes` and `sase memory init` -> pulls first,
       reports current with zero spurious commits or rebase conflicts.
     - Clone A pushes a new core memory note without updating `AGENTS.md`; stale Clone B
       runs bare `sase init --yes` -> pulls first, detects drift including the remote
       note, regenerates `AGENTS.md` + `CLAUDE.md`, commits, and pushes cleanly.
     - Clone B has uncommitted local edits to `sase/memory/custom.md` while Clone A
       pushed a non-conflicting commit -> `git pull --rebase --autostash` preserves
       local edits, pulls remote commits, and fold-commits cleanly.
     - Conflicting remote commit / broken upstream -> fails closed with non-zero exit
       and clear error before planning or writing files; in `sase init --all`, isolates
       failure to the broken project while still succeeding on healthy projects.
     - Chezmoi bare remote + stale chezmoi clone (`use_chezmoi: true`):
       `sase init --all --yes` syncs chezmoi once before the project loop and does not
       re-pull inside `run_init_memory`.
   - **Unit / boundary tests**:
     - Non-git directory and local branch with no upstream skip cleanly.
     - Deduplication prevents redundant second pull when bare `sase init` runs
       `run_init_memory`.
     - Agent run (`SASE_AGENT_NAME` set) skips both project and chezmoi pre-check pulls.
     - `sase init memory --check`, `sase memory init --check`, `sase validate`, and
       `sase doctor` never invoke `rebase_pull_repo`.
     - Bare `sase init --check` / `--all --check` / `--check --json` matches the chosen
       `check_mode_sync` decision (no pull under `apply_only`; pulls quietly without
       corrupting JSON under `bare_init_check`).
     - Config/repo/task-type caches are cleared after a successful pull so updated
       `sase/sase.yml` is seen immediately.
3. **Final checks & Bob bead return**:
   - Read `sase/memory/lint_and_test.md` via `sase memory read` and run `just check`
     (via `sase tool run` / prepared monitor completion as appropriate) until green.
   - Before closing `sase-20s`, record its Bob return via
     `sase bead return sase-20s -o done -s '<concise summary>' -v '<how Bryan verifies>' -e <evidence-ref>`
     (or `-n` if no external ref exists yet) and close `sase-20s` (via
     `bead_action: "close"` in `/sase_final` or
     `sase bead close sase-20s --note "<what you verified>"`).
