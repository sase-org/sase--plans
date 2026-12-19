---
tier: epic
title: Suppress stranded-bead notifications during ,x kill-and-edit
goal: 'Bead-linked agents killed and relaunched with ,x (and ,X) never trigger false-positive
  stranded-bead notifications, ACE toasts, escalation launches, or zombie .land relaunches
  while the user edits and submits the replacement, and genuinely abandoned or failed
  relaunches still surface truthfully.

  '
decisions:
  cancel_release:
    ask: When should cancelling a ,x prompt release its stranded-bead hold?
    choices:
      immediate: Drop the hold on Esc, stash, or empty editor so abandoned kills alert
        on the next wait_checks tick
      grace: Keep a 120-second settling window after cancel so reopening from prompt
        history avoids an alert
    default: immediate
    why: An abandoned ,x leaves the bead unowned, and immediate release keeps wait_checks
      truthful
    answer: immediate
  include_wait_relaunch:
    ask: Should the relaunch hold also protect w wait-relaunch on running bead agents?
    default: true
    why: w runs the same kill-and-relaunch barrier on bead agents and hits the same
      zero-grace window
    answer: true
phases:
- id: core-relaunch-ownership
  title: Add relaunch_in_flight ownership to sase-core
  depends_on: []
  size: small
  description: 'core-relaunch-ownership: add additive relaunch_in_flight wire fields
    and owned/relaunch classification to sase-core stranded-work and zombie-plan evaluators.'
- id: relaunch-hold-store-and-collectors
  title: Durable relaunch hold store, collectors, and cache invalidation
  depends_on:
  - core-relaunch-ownership
  size: medium
  description: 'relaunch-hold-store-and-collectors: ratchet sase-core-revision.txt,
    add lock-free per-operation hold files, wire relaunch_in_flight into collectors,
    and invalidate stranded/zombie caches.'
- id: tui-relaunch-hold-lifecycle
  title: Wire TUI relaunch hold lifecycle and update docs
  depends_on:
  - relaunch-hold-store-and-collectors
  size: medium
  description: 'tui-relaunch-hold-lifecycle: wire acquire, transition, rollback, and
    cleanup across TUI ,x/,X/w relaunch flows and update bead-lifecycle and notification
    reference docs.'
proposed_by: bbugyi200.athena.1od
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-18 11:28:09
status: done
bead_id: sase-209
---

- **PROMPT:** [prompts/202612/suppress_stranded_on_kill_and_edit.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/suppress_stranded_on_kill_and_edit.md)
- **BEAD:** [sase-209](https://github.com/sase-org/sase--beads/blob/main/pages/sase-209/README.md)

# Suppress Stranded-Bead Notifications During `,x` Kill-and-Edit

## Problem

Using `,x` (kill-and-edit, and `,X` kill-and-edit-last-launch) on a bead-linked agent
(epic phase, epic `.land`, task bead, or serial session member) triggers false-positive
stranded-bead alerts while the user is actively editing and relaunching the replacement
prompt.

All stranded-bead surfaces share one Rust classifier
(`sase_core::stranded_work::reduce_stranded_work`, also delegated to by
`sase_core::bead::evaluate_zombie_plans`):

1. **`wait_checks` inbox / Telegram / mobile alerts**
   (`src/sase/scripts/_chop_wait_checks_run.py` -> `_process_stranded_bead_waits` ->
   `upsert_stranded_bead_wait_notification`) fire
   `wait_checks:stranded-bead:<project>:<bead_id>` whenever a bead with live waiters
   transitions to `stranded`.
2. **ACE TUI stranded toasts** (`src/sase/ace/tui/actions/agents/_stranded_toasts.py` ->
   `announce_stranded_transitions`) toast `⚐ <bead_id> is stranded: ...` when the warm
   report transitions a bead to `stranded`.
3. **Side-effecting chops** (`src/sase/scripts/sase_chop_escalation_chop.py` and
   `src/sase/scripts/sase_chop_epic_liveness.py`) can race an active `,x`,
   auto-launching `@xlarge` recovery agents, posting `escalation:boundary` alerts, or
   auto-relaunching epic `.land` agents.

Four interlocking defects produce the false positives:

1. **Zero-grace instant stranding on running/waiting `AgentType.RUNNING` kills**:
   `_finish_kill_and_edit_agent` kills via `_do_kill_agent` with `cleanup_plan=None`.
   `run_agent_runner.py` exits on user kill without writing `done.json`, and
   `_persist_running_kill` leaves `artifacts_dir` in `agent_artifact_index`. Because
   `_stranded_facts_snapshot.py` queries with `include_hidden=True`, `classify_bead`
   sees a dead member with `ended_at=None`, `process_live=False`, and
   `lifecycle="running"|"waiting"|"unknown"`. `activity_since` falls back to
   `started_at`; once the agent is at least 120 seconds old, `settle_grace_seconds` is
   already expired (0s grace), classifying the bead `stranded` (`reason="lost"`) on the
   very next 2-second `wait_checks` tick. Epic launches preassign all phase beads as
   `in_progress`, so even `,x` on a `WAITING` phase triggers this.
2. **Zero-grace instant stranding on multi-turn session deletion**: When `,x` dismisses
   a terminal agent, kills an `AgentType.WORKFLOW` agent, or runs marked bulk `,x`
   (`cleanup_plan` with `artifact_delete_paths`), the killed turn's artifacts are
   deleted. If an earlier turn in the same session remains in the index (`ended_at` >
   120s ago), `activity_since` falls back to that older turn and classifies the bead
   immediately `stranded` (`kept`/`unclosed`), triggering both `wait_checks` alerts and
   `escalation_chop`.
3. **Unowned edit, barrier, and launch boot window**: Editing in the prompt bar or
   `Ctrl+G` `$EDITOR`, waiting behind `relaunch_cleanup_barrier` / `%hold` / provider
   guards, running the durable `sase run` proc (which wipes the old name via
   `apply_force_reuse_launch`), and waiting for `run_agent_runner.py` to start and index
   `agent_meta.json` all span an unowned gap longer than settle grace.
4. **Stale 60-second report caches**: `wait_checks_stranded_reports.json`
   (`src/sase/scripts/_chop_wait_checks_stranded.py`) and ACE's `_StrandedReportCache` /
   `_ZombieReportCache` key only on the bead-store fingerprint, which `,x` does not
   change when retaining an `in_progress` bead for replacement.

## Governing Decisions and Architecture

- **`decisions:rust-core-required`**: Stranded-work and zombie-plan ownership
  classification belongs in `sase_core` (`sase-core`), not in Python or
  `wait_checks`-only suppression filters. Every frontend, CLI, chop, and TUI consumer
  sees the exact same verdict.
- **`decisions:below-floor-strands-escalate`** and **`decisions:escalation-floors`**:
  User-initiated `,x` is active user ownership (not an unowned strand), so classifying
  held beads as `owned` (`reason="relaunch"`) keeps `escalation_chop` from racing `,x`
  without weakening below-floor recovery once a bead is genuinely abandoned or fails.

### End-to-End Design

1. **Shared Rust ownership rule (`sase-core`)**: Add an additive
   `#[serde(default)] pub relaunch_in_flight: bool` field to `StrandedWorkBeadFactsWire`
   (schema v2) and `ZombiePlanOwnerFactsWire` (schema v1). In `classify_bead`,
   immediately after `bead_owner(&bead.members)` (so a live replacement member always
   takes precedence as soon as it boots), if `bead.relaunch_in_flight` is true, return
   `state = "owned"`, `reason = Some("relaunch")`, `owner = bead.assignee.clone()`. This
   handles empty `members`, dead `RUNNING` kills, older session turns,
   `workspace_retention`, and reopened `completion_failure` beads uniformly, suppresses
   parent `blocked` propagation, and causes `_process_stranded_bead_waits` to reversibly
   auto-dismiss any pre-existing stranded notification for that bead (resurfacing it
   automatically if `,x` is cancelled or fails).
2. **Durable lock-free per-operation hold files (`sase`)**: Store active relaunch holds
   as one atomic JSON file per `RelaunchOperation.operation_id` under
   `sase_home() / "relaunch_bead_holds" / f"{operation_id}.json"` (written via sibling
   temp file + `os.replace`, deleted via `unlink(missing_ok=True)`).
   - **Why not artifact-dir markers**: `,x` dismiss, workflow kill, bulk kill, and
     `apply_force_reuse_launch` delete `artifacts_dir`.
   - **Why per-operation files**: Zero shared-lock contention across TUIs and chops,
     safe on the ACE UI thread (obeying `tui_perf.md`), fast zero-parse path when the
     directory is missing or empty, and strict write-before-kill ordering mirroring
     `write_user_kill_intent`.
   - **Why not alter `run_agent_runner.py` kill `done.json`**: Writing `done.json` on
     user kill would risk resurrecting killed rows in ACE and altering kill semantics.
3. **Fail-open reader liveness & pruning**:
   - `"editing"` targets (30m TTL) and proc-less `"launching"` targets (5m TTL) are
     active only while unexpired AND the owning TUI `(tui_pid, tui_process_identity)` is
     live (`sase.core.process_identity`). A crashed TUI fails open immediately.
   - `"launching"` targets with durable `launch_proc_ids` stay active while any proc is
     in `ACTIVE_PROC_STATUSES` (capped by `expires_at`), transition to a 90s
     `"settling"` boot grace from proc `finished_at` if completed (even if the user
     closed ACE right after submitting!), and expire immediately if all procs
     failed/cancelled/killed.
   - `"settling"` targets stay active until `expires_at`.
   - Readers opportunistically unlink fully inactive or unreadable hold files.
4. **Cache invalidation**: Include the project's sorted active relaunch-held bead IDs in
   the cache keys/fingerprints of `_chop_wait_checks_stranded.py`,
   `_agent_stranded_cache.py`, and `_zombie_report_cache.py` (without altering
   `project_store_fingerprint`, which non-stranded caches also import).

---

## Phases

### Phase 1: Add `relaunch_in_flight` ownership to `sase-core`

- **id**: `core-relaunch-ownership`
- **size**: `small`
- **depends_on**: `[]`

#### Goal

Extend the shared Rust stranded-work and zombie-plan classifiers in the linked
`sase-core` repository so beads with an active relaunch hold classify as `owned`
(`reason = "relaunch"`) across every consumer.

#### Scope and Implementation

Open the linked `sase-core` checkout with `sase repo open sase-core` and make all
Rust/PyO3 edits in that checkout:

1. **`crates/sase_core/src/stranded_work/wire.rs`**:
   - Add `pub const STRANDED_OWNER_RELAUNCH: &str = "relaunch";`.
   - Add `#[serde(default)] pub relaunch_in_flight: bool` to `StrandedWorkBeadFactsWire`
     (additive on `STRANDED_WORK_WIRE_SCHEMA_VERSION = 2`; omitted field deserializes as
     `false`).
2. **`crates/sase_core/src/stranded_work/classify.rs`**:
   - In `classify_bead`, immediately after the
     `if let Some((owner, kind)) = bead_owner(&bead.members)` early return:
     ```rust
     if bead.relaunch_in_flight {
         verdict.state = STRANDED_STATE_OWNED.to_string();
         verdict.reason = Some(STRANDED_OWNER_RELAUNCH.to_string());
         verdict.owner = bead.assignee.clone();
         return verdict;
     }
     ```
   - Verify ordering guarantees:
     - A live replacement member in `bead.members` still wins through `bead_owner`,
       reporting the real live owner and lifecycle reason.
     - When no live member owns the bead, `relaunch_in_flight` overrides dead `RUNNING`
       kills (`lost`), older terminal session turns (`kept`/`unclosed`),
       `workspace_retention`, empty `members`, and reopened `completion_failure` beads.
     - `apply_stranded_propagation` sees `owned` and never marks parent epics as
       `blocked`.
3. **`crates/sase_core/src/bead/zombie_plan.rs`**:
   - Add `#[serde(default)] pub relaunch_in_flight: bool` to `ZombiePlanOwnerFactsWire`
     (additive on `ZOMBIE_PLAN_WIRE_SCHEMA_VERSION = 1`).
   - In `evaluate_zombie_plans`, populate
     `relaunch_in_flight: owner_facts.is_some_and(|facts| facts.relaunch_in_flight)`
     when constructing `StrandedWorkBeadFactsWire` so in-progress plans whose `.land`
     agent is being `,x`'d classify as `state = "owned"`,
     `ownership_reason = Some("relaunch")`, `zombie = false`,
     `recovery_eligible = false`.
4. **Tests**:
   - `crates/sase_core/src/stranded_work/tests.rs`: test `relaunch_in_flight: true` for
     (a) dead `RUNNING` member past 120s settle grace, (b) older terminal turn past
     settle grace, (c) empty `members` with `completion_failure`, (d) live replacement
     member precedence over `relaunch_in_flight`, (e) parent epic not marked `blocked`,
     and (f) omitted `relaunch_in_flight` defaulting to `false`.
   - `crates/sase_core/src/bead/zombie_plan/tests.rs` (or the test module in
     `zombie_plan.rs`): test `relaunch_in_flight: true` yielding `state = "owned"`,
     `ownership_reason = Some("relaunch")`, `zombie = false`, and omitted field
     defaulting to `false`.
   - `crates/sase_core_py/src/stranded_work/tests.rs` (and zombie PyO3 test module if
     present): verify Python dict round-trip with `relaunch_in_flight: True` and omitted
     key.

#### Verification

- Run `just check` (or the full Rust test + lint suite documented in `sase-core`'s
  `AGENTS.md`) inside the linked `sase-core` checkout and verify zero failures or
  warnings.

---

### Phase 2: Durable relaunch hold store, collectors, and cache invalidation

- **id**: `relaunch-hold-store-and-collectors`
- **size**: `medium`
- **depends_on**: `["core-relaunch-ownership"]`

#### Goal

Advance `sase`'s `sase-core-revision.txt` pin past Phase 1, implement the durable
lock-free per-operation relaunch hold store, wire `relaunch_in_flight` into the
stranded-work and zombie-plan collectors, and invalidate the report caches whenever
active holds change.

#### Scope and Implementation

1. **Pin ratchet**:
   - Run `just ratchet-core-revision` (see `docs/contribute/rust-backend.md`) so
     `sase-core-revision.txt` points at or past Phase 1's landed `sase-core` commit
     (ensuring CI builds `sase_core_rs` accepting `relaunch_in_flight` under
     `#[serde(deny_unknown_fields)]`), and ensure the local dev `sase_core_rs` extension
     includes Phase 1's change.
2. **Hold store module (`src/sase/bead/relaunch_hold.py`)**:
   - Directory: `sase_home() / "relaunch_bead_holds"`, file per operation
     `f"{operation_id}.json"`, atomic writes via sibling temporary file + `os.replace`,
     deletes via `unlink(missing_ok=True)`.
   - Constants:
     - `RELAUNCH_HOLD_SCHEMA_VERSION = 1`
     - `EDIT_HOLD_TTL_SECONDS = 1800.0` (30 minutes for prompt-bar or `Ctrl+G` `$EDITOR`
       editing)
     - `LAUNCH_HOLD_TTL_SECONDS = 300.0` (matches
       `RELAUNCH_CLEANUP_BARRIER_MAX_WAIT_SECONDS`)
     - `SETTLE_HOLD_TTL_SECONDS = 90.0` (boot + artifact-index grace after durable
       launch proc completes)
     - `CANCEL_GRACE_TTL_SECONDS = 120.0` (used if `cancel_release = grace`)
   - Schema (`RelaunchHoldRecord` / `RelaunchHoldTarget`):
     - `schema_version`, `operation_id`, `tui_pid`, `tui_process_identity` (captured via
       `sase.core.process_identity.process_identity_token(os.getpid())`), `created_at`,
       `updated_at`, `targets: tuple[RelaunchHoldTarget, ...]`.
     - Each target carries `project`, `bead_id`,
       `phase: Literal["editing", "launching", "settling"]`, `expires_at: float`,
       `launch_id: str | None`, `launch_proc_ids: tuple[str, ...]`.
   - Mutation helpers (best-effort, lock-free per-operation RMW, never raising into TUI
     callers; no-op when no bead targets apply):
     - `acquire_relaunch_bead_holds(operation_id, targets, *, phase="editing", ttl_seconds=EDIT_HOLD_TTL_SECONDS, now=None) -> bool`
       (deduplicates `(project, bead_id)`, merges/refreshes existing targets on the same
       `operation_id`, returns `False` without writing when `targets` is empty).
     - `transition_relaunch_holds_to_launching(operation_id, *, launch_id, bead_ids=None, ttl_seconds=LAUNCH_HOLD_TTL_SECONDS, now=None)`
       (when `bead_ids` is provided, transitions only matching `"editing"` targets; when
       `None`, transitions all `"editing"` targets for `operation_id`).
     - `attach_relaunch_hold_procs(operation_id, *, launch_id, proc_ids, ttl_seconds=LAUNCH_HOLD_TTL_SECONDS, now=None)`.
     - `rename_relaunch_hold_proc_id(old_proc_id, new_proc_id, *, now=None)` (updates
       the operation file referencing `old_proc_id` when `submit_agent_launch` swaps a
       placeholder proc ID for its durable proc ID).
     - `restore_relaunch_holds_to_editing(operation_id, *, launch_id=None, proc_ids=(), ttl_seconds=EDIT_HOLD_TTL_SECONDS, now=None)`
       (moves matching targets back to `"editing"`, clearing
       `launch_id`/`launch_proc_ids`).
     - `settle_relaunch_holds_for_proc(proc_id, *, succeeded, settle_ttl_seconds=SETTLE_HOLD_TTL_SECONDS, now=None)`
       (acts only on targets currently in `phase == "launching"` containing `proc_id`:
       transitions to `"settling"` for `settle_ttl_seconds` on success, or removes
       immediately on failure; never clobbers targets already restored to `"editing"`).
     - `release_relaunch_holds(operation_id, *, phase_filter=None, bead_ids=None, launch_id=None, settle_ttl_seconds=None, now=None)`
       (removes matching targets — or transitions them to `"settling"` when
       `settle_ttl_seconds` is supplied — and unlinks the file if no targets remain).
     - `release_tui_relaunch_holds(*, tui_pid=None, tui_process_identity=None)`
       (releases `"editing"` targets and proc-less `"launching"` targets owned by this
       TUI process while preserving targets that already have durable `launch_proc_ids`
       or are `"settling"`).
   - Read & prune helper:
     - `active_relaunch_held_beads(project: str, *, now: float | None = None, prune: bool = True) -> frozenset[str]`.
     - Fast path: returns `frozenset()` with zero JSON parsing when the directory does
       not exist or has no `.json` entries.
     - Liveness rules:
       - `"editing"` or proc-less `"launching"`: active iff `now < target.expires_at`
         AND `process_is_running(tui_pid)` AND
         `process_identity_matches(tui_pid, tui_process_identity)` (fail-open to
         inactive on missing identity or dead/reused PID).
       - `"launching"` with `launch_proc_ids`: inspect each `proc_id` via
         `sase.procs.store.get_proc`: active while any proc is in `ACTIVE_PROC_STATUSES`
         and `now < target.expires_at`; if any proc completed without active procs,
         active until
         `min(target.expires_at, finished_epoch + SETTLE_HOLD_TTL_SECONDS)`; if all
         procs failed/cancelled/killed/missing, inactive immediately.
       - `"settling"`: active iff `now < target.expires_at`.
     - Opportunistically unlinks files whose targets are all inactive or whose JSON is
       corrupt (`prune=True`, swallowing `OSError`).
   - Target extraction helpers (pure, shared with Phase 3):
     - `extract_relaunch_bead_ids_from_prompt(prompt: str) -> frozenset[str]`: splits
       `---` segments (`split_prompt_segments`), parses directives
       (`extract_prompt_directives`), collects explicit `directives.bead_id` and
       `derive_agent_bead_id_from_name(directives.name)`.
     - `relaunch_hold_target_for_agent(agent: object, prepared_prompt: str | None = None) -> tuple[str, str] | None`:
       derives `project` from `agent.project_file` (`Path(project_file).parent.name`,
       matching `stranded_project_key_for_agent`) and `bead_id` in order:
       `agent.phase_bead_id`, single bead ID from
       `extract_relaunch_bead_ids_from_prompt(prepared_prompt)`, then
       `derive_agent_bead_id_from_name(presented_agent_name or agent_name or agent_session)`.
3. **Collector wiring**:
   - `src/sase/bead/_stranded_facts_beads.py`: in
     `payload_for_snapshot(project, moment, candidates, context)`, load
     `held_beads = active_relaunch_held_beads(project, now=moment)` once per snapshot
     and set `"relaunch_in_flight": True` on candidate bead fact dicts where
     `issue.id in held_beads` (omit key when `False`).
   - `src/sase/bead/zombie.py`: forward `moment` from `load_zombie_report` into
     `_collect_zombie_report_input` / `_owner_facts`, load
     `held_beads = active_relaunch_held_beads(project, now=moment)`, and set
     `"relaunch_in_flight": True` on owner fact dicts where `bead["id"] in held_beads`
     (omit key when `False`).
4. **Cache invalidation**:
   - `src/sase/scripts/_chop_wait_checks_stranded.py`: include
     `sorted(active_relaunch_held_beads(project, now=now) & set(requested))` in
     `_cache_key` so `wait_checks_stranded_reports.json` invalidates immediately when a
     hold is acquired or released without mutating the bead store.
   - `src/sase/ace/tui/models/_agent_stranded_cache.py`: keep
     `project_store_fingerprint(project_key)` unchanged for non-stranded callers
     (`agent_epic_follow_progress.py`, `agent_wait_beads.py`), and compose
     `_stranded_cache_fingerprint(project_key)` from `_project_fingerprint(project_key)`
     plus `sorted(active_relaunch_held_beads(project_key))` inside
     `warm_stranded_work_reports`.
   - `src/sase/ace/tui/models/_zombie_report_cache.py`: compose the zombie cache
     fingerprint from `project_store_fingerprint(project_key)` plus
     `sorted(active_relaunch_held_beads(project_key))` so ACE's zombie cache invalidates
     immediately when `.land` enters or leaves `,x`.
5. **Tests**:
   - New `tests/test_relaunch_bead_hold.py` covering every hold-store operation, target
     extraction (phase bead, `.land` agent, `%id(..., bead=...)`, multi-pane `---`),
     phase transitions, proc-ID attach/rename, dead-TUI PID/identity fail-open pruning,
     TTL expiry, durable proc active/completed/failed states (including after TUI exit),
     and corrupt-file pruning.
   - End-to-end collector and consumer tests verifying:
     - `wait_checks` (`collect_targeted_stranded_report` +
       `_process_stranded_bead_waits`): held bead suppresses new
       `wait_checks:stranded-bead` notifications even when a dead `RUNNING` agent is
       past 120s settle grace; pre-existing stranded notification is auto-dismissed
       while held and resurfaces once released without a replacement; 60s cache
       invalidates immediately on hold acquire and release.
     - `escalation_chop`: held `kept`/`unclosed` bead does not auto-launch recovery or
       post `escalation:boundary`.
     - `load_zombie_report`: held in-progress epic `.land` reports `state == "owned"`,
       `ownership_reason == "relaunch"`, `zombie == False`.
     - `_agent_stranded_cache` + `_stranded_toasts`: warm refresh invalidates cache on
       hold change and emits no `⚐ <bead_id> is stranded` toast while held.

#### Verification

- Run `just check` (targeted pytest suites + full lint/typecheck/tests per
  `sase/memory/lint_and_test.md`).

---

### Phase 3: Wire TUI `,x` / `,X` / `w` relaunch hold lifecycle and update docs

- **id**: `tui-relaunch-hold-lifecycle`
- **size**: `medium`
- **depends_on**: `["relaunch-hold-store-and-collectors"]`

#### Goal

Acquire, transition, roll back, and release relaunch bead holds across every ACE TUI
kill-and-edit and relaunch path (single `,x`, marked bulk `,x`, `,X`
single/multi/preparing/in-flight, and optionally `w` wait-relaunch), verify strict
write-before-kill ordering and clean teardown on cancel/failure/quit, and update
user-facing reference documentation.

#### Scope and Implementation

1. **Single `,x`** (`src/sase/ace/tui/actions/agent_workflow/_entry_relaunch.py`):
   - In `_finish_kill_and_edit_agent`, ensure `relaunch_operation` is non-None
     (defensive fallback if called directly without `_kill_and_edit_agent`), compute
     `target = relaunch_hold_target_for_agent(agent, raw_prompt)`, and acquire
     `phase="editing"` on `relaunch_operation.operation_id` **strictly before**
     `_dismiss_done_agent` (dismissable branch) or `_do_kill_agent` (confirmed kill
     branch).
   - If `_dismiss_done_agent` or `_do_kill_agent` returns `False`, immediately call
     `release_relaunch_holds(relaunch_operation.operation_id)` before returning.
2. **Marked bulk `,x`** (`src/sase/ace/tui/actions/agents/_marking_kill.py`):
   - In `_bulk_kill_marked_agents_and_edit` (`on_confirm`), extract targets for every
     `(agent, prompt)` pair in `zip(exact_agents, exact_prompts)`, acquire
     `phase="editing"` holds on `operation.operation_id` **strictly before**
     `_do_bulk_kill_agents`, and roll back if bulk kill fails/aborts without mounting
     the prompt bar.
3. **`,X` last-launch kill-and-edit**
   (`src/sase/ace/tui/actions/agent_workflow/_kill_last_launch.py` and
   `_kill_last_launch_deferred.py`):
   - Single resolved target delegates to
     `_kill_and_edit_agent(..., relaunch_operation=operation)` and is covered by (1).
   - Multi-target resolved set (`_kill_and_edit_last_launch_set`): acquire holds for all
     matched `(agent, prompt)` pairs on `operation.operation_id` **strictly before**
     killing/dismissing, releasing if kill/dismiss fails.
   - In-flight `,X` (`_begin_inflight_deferred_kill`): after
     `_mount_inflight_launch_prompt(record, relaunch_operation=operation)` (so
     unmounting any prior bar cannot release the new hold) and **before**
     `_register_pending_launch_kill` runs `_execute_deferred_kill_for_results`, call
     `restore_relaunch_holds_to_editing(operation.operation_id, proc_ids=record.proc_ids)`
     and acquire any `(project, bead_id)` targets derived from `record.context` +
     `record.prompt` / `record.submitted_prompts`. In
     `_execute_deferred_kill_for_results`, also ensure any concrete
     `AgentLaunchResult`'s bead target is held before killing it.
   - Preparing `,X` (`_cancel_preparing_launch`): pairs
     `cancel_pending_launch(..., preserve_relaunch_hold=True)` with
     `restore_pending_launch_prompt(..., explicit=True)` (handled in step 6).
4. **`w` wait-relaunch** (`src/sase/ace/tui/actions/agents/_wait_relaunch.py`):
   > [!decision] include_wait_relaunch In `_confirm_wait_relaunch`, acquire a
   > `phase="editing"` hold for `relaunch_hold_target_for_agent(current, new_prompt)` on
   > `operation.operation_id` strictly before
   > `_do_kill_agent(current, on_settled=settle)`, releasing immediately if
   > `_do_kill_agent` returns `False`.
   > `_setup_home_prompt_context(..., relaunch_operation=operation)` followed by
   > `_finish_agent_launch(new_prompt, ...)` then transitions the hold straight into
   > `"launching"` through `begin_pending_launch`.
   >
   > [!decision] include_wait_relaunch = no Leave
   > `src/sase/ace/tui/actions/agents/_wait_relaunch.py` unchanged so relaunch holds
   > apply strictly to `,x` and `,X`.
5. **Prompt session invalidation & per-pane cancel**
   (`src/sase/ace/tui/actions/agent_workflow/_types.py`, `_prompt_bar_submit.py`):
   - In `invalidate_prompt_session` (`_types.py`): capture the outgoing `_PromptSession`
     before clearing `app._prompt_session`. If `session.relaunch_operation` is present,
     release its remaining `"editing"` targets (leaving already-submitted `"launching"`
     / `"settling"` targets intact!). Because `_accept_resolved_launch` runs
     `begin_pending_launch` before `invalidate_prompt_session`, normal submission never
     releases a submitted hold, while `Esc`, empty submit, stash
     (`_prompt_bar_stash.py`), empty external editor return (`_editor.py`), and
     replacing the bar with another prompt all funnel through this single hook. Verify
     `Ctrl+G` external editor suspension does NOT call `invalidate_prompt_session`,
     keeping the `"editing"` hold active throughout `$EDITOR`.
   - In `on_prompt_input_bar_cancelled` (`_prompt_bar_submit.py`) when `event.keep_bar`
     is `True` (per-pane cancel in a multi-pane bulk `,x`): extract bead IDs from
     `event.cancelled_text` via `extract_relaunch_bead_ids_from_prompt` and release only
     those `"editing"` targets for `session.relaunch_operation.operation_id`.
     > [!decision] cancel_release = immediate Both `invalidate_prompt_session` and
     > per-pane `keep_bar=True` cancel call
     > `release_relaunch_holds(..., phase_filter=("editing",))` with
     > `settle_ttl_seconds=None`, deleting those `"editing"` targets immediately.
     >
     > [!decision] cancel_release = grace Both `invalidate_prompt_session` and per-pane
     > `keep_bar=True` cancel call
     > `release_relaunch_holds(..., phase_filter=("editing",), settle_ttl_seconds=CANCEL_GRACE_TTL_SECONDS)`
     > so cancelled targets downgrade to a 120-second `"settling"` window before
     > expiring.
6. **Pending launch, durable proc handoff, and completion** (`_pending_launch.py`,
   `_launch_submission.py`, `_launch_bulk.py`, `_launch_hold_guard.py`,
   `_launch_provider_guard.py`, `_launch_procs.py`):
   - `begin_pending_launch` (`_pending_launch.py`): when `relaunch_operation` is
     present, transition `"editing"` targets to `"launching"` bound to
     `launch.launch_id`:
     - If `keep_bar=True`: extract
       `matched = extract_relaunch_bead_ids_from_prompt(prompt)` and transition only
       `bead_ids=matched` (if non-empty) so remaining open panes stay in `"editing"`.
     - If `keep_bar=False`: transition all remaining `"editing"` targets for
       `relaunch_operation.operation_id` (`bead_ids=None`).
   - `finish_pending_launch` (`_pending_launch.py`): when `launch.relaunch_operation` is
     present and `proc_ids` is non-empty, call
     `attach_relaunch_hold_procs(op.operation_id, launch_id=launch.launch_id, proc_ids=proc_ids)`.
   - `cancel_pending_launch` (`_pending_launch.py`): add
     `preserve_relaunch_hold: bool = False`. When `not preserve_relaunch_hold` and
     `launch.relaunch_operation` is present, call
     `release_relaunch_holds(op.operation_id, launch_id=launch.launch_id)` (covers
     `flush_pending_launch_stashes` on quit). Update the callers paired with
     `restore_pending_launch_prompt` (`_kill_last_launch.py`, `_launch_submission.py`,
     `_launch_bulk.py`, `_launch_hold_guard.py`, `_launch_provider_guard.py`) to pass
     `preserve_relaunch_hold=True`.
   - `restore_pending_launch_prompt` (`_pending_launch.py`): when
     `launch.relaunch_operation` is present:
     - If restored into a prompt bar (`True`): call
       `restore_relaunch_holds_to_editing(op.operation_id, launch_id=launch.launch_id)`
       **after** `edit_and_relaunch(...)` returns (so the bar mount's
       `_unmount_prompt_bar` never wipes the restored hold).
     - If stashed instead (`False`): call
       `release_relaunch_holds(op.operation_id, launch_id=launch.launch_id)`.
   - `_submit_launch_proc` (`_launch_procs.py`): inside
     `on_handle(old_proc_id, new_proc_id)`, call
     `rename_relaunch_hold_proc_id(old_proc_id, new_proc_id)`.
   - `_on_launch_proc_complete` (`_launch_procs.py`): after
     `apply_deferred_launch_kill_on_completion(...)` (so `,X` deferred kills that
     restored targets to `"editing"` stay `"editing"`), call
     `settle_relaunch_holds_for_proc(proc_id, succeeded=succeeded)` where
     `succeeded = (outcome.success if outcome is not None else completion.success)`.
7. **TUI quit / unmount cleanup** (`src/sase/ace/tui/actions/lifecycle.py`):
   - Call `release_tui_relaunch_holds()` in `_do_quit` and `on_unmount` (best-effort,
     idempotent), releasing `"editing"` and proc-less `"launching"` holds for this TUI
     process while preserving targets already backed by durable `launch_proc_ids` or
     `"settling"`.
8. **Reference documentation** (per `sase/memory/docs_writing.md`):
   - `docs/reference/work-units/bead-lifecycles.md`: document `"relaunch"` under the
     `owned` verdict state for beads undergoing `,x` / `,X` (and `w` when
     `include_wait_relaunch` is enabled).
   - `docs/reference/automation/notification-types.md`: note under
     `wait_checks:stranded-bead` that beads with an active `,x` relaunch hold classify
     as `owned` (`relaunch`), suppressing new alerts and reversibly auto-dismissing
     existing ones until the relaunch lands or is cancelled/fails.
9. **Tests**:
   - Add TUI lifecycle tests (e.g. `tests/ace/tui/test_relaunch_bead_hold_lifecycle.py`)
     covering:
     - Single `,x` on a running bead agent and a dismissable failed bead agent: hold
       acquired strictly before `_do_kill_agent` / `_dismiss_done_agent`, rolled back if
       kill/dismiss returns `False`, kept across `Ctrl+G` editor suspension,
       transitioned through `begin_pending_launch` -> `finish_pending_launch` ->
       `on_handle` proc rename -> `_on_launch_proc_complete` (`settling` on success,
       released on failure).
     - Marked bulk `,x` with 2 bead agents: partial per-pane submit (`keep_bar=True`)
       moves only the submitted bead to `"launching"`, partial per-pane cancel releases
       only the cancelled bead (respecting `cancel_release`), and whole-bar cancel
       releases remaining `"editing"` beads without touching already-submitted
       `"launching"` beads.
     - `,X` preparing cancel (guard/explicit restore back to `"editing"` vs stash
       release) and `,X` in-flight deferred kill (hold restored to `"editing"` before
       `_execute_deferred_kill_for_results` kills the spawned agent, and stale launch
       completion does not clobber `"editing"`).
     - `Esc` / stash / empty-editor cancel behavior matching the chosen `cancel_release`
       branch.
     - `w` wait-relaunch hold acquire/transition/rollback when `include_wait_relaunch`
       is enabled.
     - TUI quit/unmount releasing `"editing"` and proc-less `"launching"` holds while
       keeping holds backed by durable `launch_proc_ids`.

#### Verification

- Read `sase/memory/lint_and_test.md` and run the full `just check` gate (lint,
  typecheck, docs build if changed, and pytest suites) cleanly with zero failures.
