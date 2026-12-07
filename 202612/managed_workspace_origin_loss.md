---
tier: epic
title: Managed workspaces survive a lost origin without stranding or destroying work
goal: 'A managed checkout whose origin was removed self-heals on next use, one bad
  slot never blocks claims or leases, a run can never finish with unpushed commits
  it cannot see, and no SASE path deletes or resets away local-only commits without
  a durable copy.

  '
phases:
- id: origin-restore
  title: Restore a missing origin on managed checkouts
  depends_on: []
  size: medium
  description: 'origin-restore: teach the sase-core managed-origin decision and the
    Python executor to re-add a missing origin from the primary''s URL instead of
    failing; bump the core pin.'
- id: claim-skip-failed-slot
  title: Skip slots that fail materialization
  depends_on: []
  size: small
  description: 'claim-skip-failed-slot: exclude a slot that failed materialization
    from later attempts in the deferred claim loop and the operational lease allocator;
    report per-slot errors.'
- id: preserve-before-replace
  title: Preserve local-only commits before replacing or resetting a checkout
  depends_on: []
  size: medium
  description: 'preserve-before-replace: find how ws 13 was replaced, and bundle local-only
    commits outside the pool before any corrupt-replacement, re-clone, or prep reset.'
- id: unpushed-backstop
  title: Fail closed when a managed checkout has no remote baseline
  depends_on:
  - origin-restore
  size: medium
  description: 'unpushed-backstop: make the commit finalizer restore or fail on a
    missing remote baseline, see SASE-tooling commits, and change memory-init commit
    behavior in agent runs.'
decisions:
  memory_init_in_agent:
    ask: Should memory init stop committing inside agent runs and leave edits to the
      host commit finalizer?
    choices:
      defer: Agent runs only regenerate files; the host commit finalizer commits and
        pushes them
      fail_closed: Agent runs still commit, with agent provenance, and fail when they
        cannot push
    default: defer
    why: decisions:host-owned-completion says agents never commit directly
    answer: defer
proposed_by: bbugyi200.athena.1ko
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 15:09:43
status: done
bead_id: sase-1wq
---

- **PROMPT:** [prompts/202612/managed_workspace_origin_loss.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/managed_workspace_origin_loss.md)
- **BEAD:** [sase-1wq](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wq/README.md)

# Managed workspaces must survive a lost `origin` without stranding or destroying work

## Incident (why this plan exists)

`bob-cli-ux.land` (project `gh_bobs-org__bob-cli`) failed at 14:23 on 2026-12-06 with
`SystemExit: 1` from `claim_deferred_workspace`
(`src/sase/axe/run_agent_phases.py:147`). The causal chain:

1. **Origin stripped.** Phase agent `bob-cli-ux.9` (Grok) ran one compound Bash command:
   `git clone --local ~/bob /tmp/…` (failed: cross-device link), then `cd "$CLONE"`
   (failed), then `for r in $(git remote); do git remote remove "$r"; done`. That last
   command ran in its own managed workspace `bob-cli_13`, which removed `origin` and the
   branch's upstream (14:05:13).
2. **Silent stranding.** The agent later ran the memory-init CLI with `--message`. That
   committed `78d9c3a2 docs(memory): …` directly, printed
   `init memory: no upstream configured; skipping pull/push`, and exited 0. The commit
   finalizer reported `success` with `trigger: not_triggered`. Three gaps let this
   through:
   - `git_unpushed_commit_records`
     (`src/sase/llm_provider/commit_finalizer_git_status.py`) returns `()` when no
     remote-tracking ref resolves, so "no remote" looks the same as "nothing unpushed".
   - The memory-init fold commit carries only `SASE_TYPE=memory` with no `SASE_AGENT=`
     (`build_fold_commit_message` → `apply_auto_commit_type_tag`). The raw-commit
     absorber (`commit_finalizer_raw_commits.py`) skips such commits as "SASE tooling
     run outside any agent".
   - `skip_pull_push_without_upstream` (`src/sase/main/_init_chezmoi_deploy.py:154`)
     treats a missing upstream as a benign skip, even inside a managed agent workspace.

   - Before that commit, the dirty memory edits were already invisible:
     `_get_changed_files_for_commit` swallows `VCSProviderNotFoundError` (no `origin`)
     and reports a clean tree, which is why the agent committed by hand.

   `bob-cli-ux.9` ended DONE with its main deliverable unpushed.

3. **Pool poisoning.** `bob-cli_13` was the lowest free slot, so every lease and claim
   chose it. The Rust decision `decide_managed_origin_reconciliation`
   (`sase-core: crates/sase_core/src/managed_origin.rs`) returns `fail` when the origin
   cannot be read. The deferred claim loop (`_claim_next_deferred_workspace`) released
   the slot and re-claimed **the same slot** 6 times. `epic_liveness` recovery,
   `bead_claim_checks`, `external_issue_mirror`, and an `epic-launch` lease all failed
   on ws 13 every minute from 14:23 to 14:46. The error text also misleads: it says
   "Could not read primary workspace origin URL" about a non-primary checkout, and "axe
   workspaces may all be claimed or racing".
4. **Work destroyed.** At 14:47:05 an `epic_recovery_claim` lease re-materialized ws 13
   as a **fresh clone** (its reflog starts with `clone: from …/bob-cli`). The old
   checkout, including the only copy of `78d9c3a2`, was deleted. The investigation could
   not determine what sent materialization down the replace path; with today's code only
   `_remove_corrupt_checkout` (`src/sase/workspace_provider/_utils_checkout_clone.py`,
   reached when `git status` fails) or an external deletion explains it. Either way,
   nothing checked for local-only commits before the checkout was trashed.

Restoring the lost bob-cli content is an operational step handled outside this plan.

Governing decisions: `decisions:rust-core-required` (the origin decision change lives in
sase-core with no Python fallback) and `decisions:host-owned-completion` (agents never
commit directly; this drives the `memory_init_in_agent` decision).

## Phase graph

- `origin-restore`, `claim-skip-failed-slot`, and `preserve-before-replace` are
  independent and can run in parallel.
- `unpushed-backstop` depends on `origin-restore` because it reuses the restore helper.

## Phases

### origin-restore

Restore a missing `origin` on an identity-verified managed checkout instead of failing.

- **sase-core** (`sase repo open sase-core`), `crates/sase_core/src/managed_origin.rs`:
  - Add `origin_missing: bool` (`#[serde(default)]`) to
    `ManagedOriginReconciliationRequestWire`.
  - When `managed && identity_verified && origin_missing`, the canonical URL is present,
    and `!canonical_remote_points_at_primary`, return a new action `restore` (constant
    `MANAGED_ORIGIN_ACTION_RESTORE`) with `rewrite_origin_url = canonical` and a
    diagnostic naming the checkout.
  - An origin that is unreadable but **not** missing (any other read error) keeps
    returning `fail`. A missing origin with an unavailable or primary-pointing canonical
    keeps returning `fail`.
  - Add unit tests for each branch. Keep the wire schema version unless the repo's
    wire-compat rules require a bump.
- **sase**:
  - `_build_managed_origin_request` (`src/sase/workspace_provider/_utils_origin.py`)
    computes `origin_missing` from evidence: `git config --get remote.origin.url` exits
    1 and `git remote` does not list `origin`. A git failure for any other reason is not
    "missing".
  - `reconcile_managed_checkout_origin` handles `restore` by running
    `git remote add origin <url>` through `run_with_git_lock_retry` with
    `require_worktree_root`. Add a `add_origin_remote` helper in `_utils_git.py`.
  - It then runs a best-effort `git fetch origin` so `origin/<default>` exists again,
    and reuses `_assert_origin_no_longer_points_at_primary` for verification.
  - Log at WARNING and print one stderr line:
    `Restored missing origin for managed checkout <dir> (was removed)`.
  - It must **not** reset, check out, or clean anything; the normal preparation flow
    owns that.
  - `heal_clone_origin_if_needed` (unmanaged path) currently runs `git remote set-url`,
    which fails when origin is absent. It should add the origin when absent.
  - Fix `origin_read_error` (`_utils_git.py:100`): it prefixes every message with "Could
    not read primary workspace origin URL" even for managed checkouts. Name the primary
    only when the cwd is the primary.
- Move sase's `sase-core-revision.txt` pin past the sase-core commit and follow
  `docs/rust_backend.md` for the binding/version window.
- **Tests:**
  - A managed clone with `origin` removed (keep a local-only commit on `master`) passes
    `ensure_workspace_checkout` / `materialize_leased_checkout`.
  - It ends with `origin` equal to the primary's origin, and the local-only commit still
    reachable from `master`.
  - A checkout whose origin is unreadable for another reason still fails.

### claim-skip-failed-slot

One unusable slot must not exhaust a claim loop or block every lease.

- `claim_next_axe_workspace` (`src/sase/running_field/_claim.py`) accepts an optional
  `exclude_workspaces: Iterable[int]` merged into the request's `skip_workspaces`.
- `_claim_next_deferred_workspace` (`src/sase/axe/run_agent_phases.py:199`) records each
  slot whose materialization failed and excludes it on later attempts.
- The operational lease allocator (`src/sase/workspace_provider/lease.py` /
  `_lease_checkout.py`) retries on another slot after a materialization failure, bounded
  (the same attempt limit or 3), with the failed slots excluded.
- When the loop gives up, print every failed slot with its error instead of "axe
  workspaces may all be claimed or racing", which is only true when the allocator itself
  ran out of slots.
- When a slot fails materialization, emit one deduplicated notification per (project,
  slot, error class) per hour, naming the slot and error. Use the existing notification
  helpers.
- Do not add durable quarantine. The `slot_refusal` store stays scoped to nested
  preservation.
- **Tests:** with slot 10 materialization stubbed to fail, the deferred claim returns
  slot 11 and the lease path returns slot 11. The final error message lists the per-slot
  failures.

### preserve-before-replace

Never delete or reset away a managed checkout's local-only commits without a durable
copy outside the workspace pool.

- First establish how ws 13 was replaced at 14:47:05. Build a managed clone with
  `origin` removed and a local-only commit, then run the `epic_recovery_claim` lease
  materialization (`sase.bead.recovery` → `materialize_leased_checkout` →
  `ensure_workspace_checkout` → `ensure_git_clone_at`).
  - Determine whether any SASE code path removes it today: `git status` failure →
    `_remove_corrupt_checkout`, or a `reclone_eligible` preparation error leading to a
    re-clone (grep `reclone_eligible` consumers).
  - Record the finding on the phase bead. Fix any path that removes a checkout which is
    not actually corrupt.
- `_remove_corrupt_checkout` and every re-clone path must preserve local-only commits
  before moving the checkout to `*.sase-corrupt-trash-*`:
  - Run
    `git bundle create <preservation-dir>/<project>-ws<N>-<ts>.bundle --branches --tags --not --remotes`,
    or `--branches --tags` when the repo has no remotes. Skip when the rev list is
    empty.
  - Store bundles under the existing preservation root used by
    `preserve_nested_repositories` / `format_preservation_locations`, and print the
    location like "Verified nested preservation".
  - If bundling fails because the repo is too broken for `git bundle`, move the checkout
    aside to the preservation root, not background deletion, and say so.
- Workspace preparation (`src/sase/axe/runner_workspace_prepare.py`) currently protects
  unpushed **sidecar** commits (`protect_unpushed_sidecar_commits`) but not the main
  checkout's. Before `provider.checkout(update_target)` moves the branch, bundle
  `HEAD --not --remotes` commits when they exist, using the same preservation helper,
  and print the location. Don't block the launch; preservation is the guarantee.
- **Tests:** corrupt-replacement and preparation-reset of a checkout holding a
  local-only commit each leave a bundle from which `git fetch <bundle>` recovers the
  commit. A checkout with no local-only commits writes nothing.

### unpushed-backstop

A managed checkout with no resolvable remote baseline must never let a run finish as
"nothing to push".

- In the commit finalizer, before unpushed and raw-commit detection on an in-scope repo
  that is a managed checkout: when `_git_remote_tracking_ref` resolves nothing, call the
  `origin-restore` reconciliation for that checkout, then retry.
- If it still resolves nothing, fail the `commit` instance with a typed diagnostic
  (`remote_baseline_missing`, naming the repo path). The run must not end in success.
- Change `git_unpushed_commit_records` (or wrap it) so callers can tell "no remote" from
  "nothing ahead". Audit its callers (`workflows/commit/workflow_resume.py`,
  `finalizers/commit_repair_conflict.py`) so "no remote" stops reading as empty.
- **Raw-commit absorber**: during an agent run, count a commit created by SASE tooling
  invoked from that run (a `SASE_TYPE=` footer with no `SASE_AGENT=`, created after the
  run's baseline head) as this run's work for push purposes. It was invisible today.
  Prefer stamping provenance at creation over guessing: SASE tooling commits made inside
  an agent run (memory init's fold commit, `apply_auto_commit_type_tag` callers) should
  use `apply_auto_commit_tags_with_runtime` so they carry `SASE_AGENT=`.
- **Memory-init CLI** (`src/sase/main/init_memory/project_deploy.py`), per the
  `memory_init_in_agent` decision:

  > [!decision] memory_init_in_agent = defer Inside a SASE agent run (agent identity
  > present), memory init never commits or pushes the project repo; it regenerates files
  > and prints that the host commit finalizer will commit them. `--message` is accepted
  > but ignored, with a one-line notice. The non-TTY "no commit message" error must no
  > longer tell agents to re-run with `--message`. Human (non-agent) runs are unchanged.

  > [!decision] memory_init_in_agent = fail_closed Inside agent runs, the fold commit
  > carries runtime provenance (`apply_auto_commit_tags_with_runtime`).
  > `skip_pull_push_without_upstream` returns an error (exit 1, message naming the
  > missing upstream) instead of a silent skip when the repo is a managed workspace
  > checkout.

- **Dirty work is invisible without origin (confirmed root cause of `not_triggered`).**
  At 19:18:57 UTC `bob-cli-ux.9` ran `sase final context -f json` with three modified
  tracked files under `sase/memory/` and got `trigger: not_triggered` with
  `repository_evidence: []`. Reproduced in a scratch repo:
  - With no `origin`, `get_vcs_provider` raises
    `VCSProviderNotFoundError: No remote 'origin' configured`.
  - `_get_changed_files_for_commit` (`src/sase/commit_instructions.py:188`) swallows
    that exception and returns `(False, [])`. The main repo therefore looks clean, and
    the commit finalizer has no obligation. The same repo with `origin` reports the
    file.
  - Fix: in the finalizer's dirty scan (`collect_dirty_state` →
    `_build_commit_details`), a managed checkout whose provider cannot be resolved first
    gets the `origin-restore` reconciliation, then a rescan.
  - If the provider still cannot be resolved, fall back to a provider-independent
    `git status --porcelain` listing so dirty paths still become obligations. Never
    report "no changes" because provider resolution failed. Add a regression test for
    the origin-less managed checkout.
- **Tests:**
  - A managed checkout with origin removed plus a local-only commit made via memory init
    in an agent env: the finalizer restores origin and pushes (or, under `defer`, the
    edit stays dirty and the finalizer commits and pushes it).
  - The same with an unrestorable origin: the `commit` instance fails with
    `remote_baseline_missing`.

## Verification (every phase)

Run `just check` in sase and the sase-core repo's documented check for Rust changes. The
`origin-restore` phase also needs the binding pin flow from `docs/rust_backend.md`.
