---
tier: tale
title:
  Respect live monitor follow-up launch receipts in wait, stranded, and escalation
  checks
goal:
  Eliminate false ExpireWaiters alerts, premature fork releases, false stranded-bead
  verdicts, and premature escalation reconciliation while a spawned monitor follow-up is
  still booting.
size: medium
proposed_by: bbugyi200.athena.1of--review
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-18 14:11:52
status: wip
---

# Respect Live Monitor Follow-Up Launch Receipts in Wait, Stranded-Work, and Escalation Checks

## Problem & Root Cause

For a new ordinary continuation spawn with delivery records enabled,
`src/sase/monitor/followup.py` calls `mark_receiver_spawned()` in
`src/sase/monitor/delivery_receipts.py` before marking the delivery workspace. This
best-effort atomic write under `<monitor_dir>/continuation/delivery/receivers/*.json`
records the delivery key, reserved `identity`, `pid`, `process_identity`
(`<boot_id>:<start_ticks>` when available), and optional `receiver_artifacts_dir`.

Ordinary supervisor and proc settlement wait up to 60 seconds for `run_started_at` via
`wait_for_followup_started` in `src/sase/turns/followup_starter.py`. They can then
publish `done.json` with `outcome="monitored"`, `monitor_state="failed"` and
`monitor_followup_outcome="launched"` before the child publishes its identity. Currently
the monitor's own `agent_meta.json` carries `monitor_followup_agent` during ordinary
settlement. A successful `sase monitor resume` can update an existing done marker with
both fields via `record_successful_resume` in `resume_delivery_state.py`.

In two production incidents on `apollo`, the spawned follow-up took longer than 60
seconds to publish its `name`/`agent_session` into `agent_meta.json`:

1. During a **slow bootstrap**, `bob-cli-10s.4--mon` (`20261218125839`) spawned
   `bob-cli-10s.4--1` (`20261218131649`), which wrote only bootstrap
   `pid`/`process_identity`/`booted_at` metadata and spent 61 seconds before writing
   `name`/`agent_session`. Monitor `done.json` landed 6 seconds earlier. `wait_checks`
   scanned the index, saw the failed monitor with no indexed `bob-cli-10s.4--1` member,
   and emitted a false `wait_checks:terminal-blocker` (`ExpireWaiters`) notification
   threatening downstream waiters `bob-cli-10s.5` and `bob-cli-10s.land`.
2. During a **pre-boot code swap**, `bob-cli-10s.1--mon-6` (`20261218101406`) spawned
   `bob-cli-10s.1--8` (`20261218103107`), which deferred in
   `_defer_start_across_code_swap()` for ~5 minutes and then spent 47 seconds reaching
   the metadata write that published its identity. Because the gap exceeded both the 60s
   wait and the 120s stranded-work settle grace, `wait_checks` emitted **both** a false
   `ExpireWaiters` alert (threatening 4 downstream waiters) **and** a false
   `wait_checks:stranded-bead` alert.

Commit `ef00c50971` introduced `delivery_receipts.py` to close this exact spawn-to-boot
visibility gap for `list_monitors()` / `reconcile_terminal_delivery()`, preventing
booting receivers from being falsely fenced to `needs_attention`. Wait-dependency
evaluation, stranded-work fact collection, and escalation chain reconciliation do not
yet consult those same spawn-time launch receipts.

### Why Not Increase `wait_for_followup_started` or Seed `name` During Bootstrap?

- `_defer_start_across_code_swap()` runs **before** `bootstrap_agent_run()` (Incident 2
  waited ~5 minutes pre-boot), so neither a slightly longer supervisor wait nor
  bootstrap-time metadata seeding closes that window, and holding the monitor supervisor
  alive longer stalls monitor completion without fixing the underlying visibility gap.
- `_write_bootstrap_agent_meta` in `src/sase/axe/run_agent_runner_bootstrap.py` already
  calls `write_agent_meta` for process metadata. The later
  `extract_directives_and_write_meta` call publishes the name. Keep name reservation and
  metadata inheritance intact. `preserved_agent_metadata` in
  `src/sase/axe/run_agent_directive_metadata_preserved.py` preserves clan fields across
  a rebuild.
- Consult the existing receipt only during the gap. Missing evidence (including disabled
  records or a failed receipt write) retains existing behavior. Once indexed, a queued,
  running or terminal successor is governed by its own state.

## Governing Decisions

- `decisions:rust-core-required` keeps deterministic stranded-work classification in
  Rust. Python gathers local filesystem and process facts for the existing
  `WaitDependencyIndex` (see `91e6c64572`) and stranded-work collector. The pinned
  `crates/sase_core/src/stranded_work/classify.rs` already consumes `handoff_inflight`
  through `owner_kind`. Preserve its retention, finalization and inactive-stage
  precedence. No Rust or wire change is needed.
- `decisions:below-floor-strands-escalate`: Keeping stranded-work ordering in Rust while
  reporting live booting monitor follow-ups via `handoff_inflight` prevents false
  `stranded` verdicts and unwanted `@xlarge` escalation launches while preserving
  fail-closed escalation when a receiver actually dies.
- `decisions:handoffs-end-through-host-completion`: Monitor follow-up handoffs are
  mechanical continuation launches whose spawn-time liveness evidence is owned by
  `src/sase/monitor/delivery_receipts.py`.

## Design & Implementation Plan

### 1. Receiver Launch Receipt Lookup Helpers (`src/sase/monitor/delivery_receipts.py`)

**Keep the identity and outcome together.** The wait scan can read monitor metadata
before launch and `done.json` after launch. Copy the recorded `monitor_followup_agent`
alongside `monitor_followup_outcome` into the done marker in
`src/sase/monitor/supervise_finish.py`, `_proc_adapter_followup.py` and
`settlement_recovery.py` (`_DONE_MARKER_META_FIELDS`), as successful resume already
does. Keep `_artifact_state.turn_followup_handoff_agent` reading both marker shapes,
including historical meta-only identities. Never infer an absent name from an arbitrary
receipt or change settlement timing.

Add tolerant, read-only queries. Keep the existing key-based reader, delivery records,
adoption and fencing behavior intact.

- `load_receiver_launches(artifacts_dir: str | Path) -> list[dict[str, Any]]`: list
  `sorted((Path(artifacts_dir) / "continuation" / DELIVERY_DIRNAME / RECEIVER_RECEIPT_DIRNAME).glob("*.json"))`;
  return `[]` when missing or unreadable; skip corrupt or non-dict JSON payloads; never
  raise.
- `receiver_launches_for_identity(artifacts_dir: str | Path, identity: str | None) -> list[dict[str, Any]]`:
  return receipts from `load_receiver_launches(artifacts_dir)` whose
  `receipt.get("identity") == identity` (empty list if `not identity`).
- `live_receiver_launch_for_identity(artifacts_dir: str | Path, identity: str | None) -> dict[str, Any] | None`
  returns the first matching receipt with verified process liveness, else `None`. Export
  the queries in `__all__`.
- Share a strict liveness check across all three consumers. Today
  `receiver_launch_alive` delegates to `supervisor_is_alive` in
  `src/sase/monitor/identity.py`, which deliberately permits a bare PID if either token
  is unavailable. Preserve existing callers' defaults. For these new queries require a
  valid positive non-bool PID, a live non-zombie process and a verifiable recorded token
  with boot ID (`identity_boot_id` in `sase.core.process_identity`) equal in full to the
  current `process_identity(pid)`. Treat missing, unreadable, recycled or foreign
  identities and probe errors (including `OverflowError` from an oversized PID) as no
  live proof. Validate the receipt schema and key against
  `RECEIVER_RECEIPT_SCHEMA_VERSION` and `delivery_record_filename` before trusting
  scanned files.
- For any disk recheck below, use only a nonempty absolute `receiver_artifacts_dir` for
  a different, newer local run under the monitor's own project and `ace-run` tree.
  Support both flat and day-sharded layouts via
  `sase.core.agent_artifact_paths.parse_agent_artifact_path` with the appropriate
  projects root. Reject invalid paths, escapes, malformed metadata and foreign records
  without raising. A missing receiver path still permits verified live process evidence.

### 2. Wait-Dependency Index: In-Flight Monitor Follow-Up Detection (`src/sase/core/wait_dependency_resolution/`)

Preserve three invariants strictly:

1. **Zero scan-time I/O overhead:** Do **not** probe `continuation/delivery/receivers/`
   during `WaitDependencyIndex._add_prepared()` (which indexes 10k+ historical
   artifacts). Probe lazily at query time only for a monitor candidate with
   `turn_followup_outcome in SUCCESSFUL_TURN_FOLLOWUP_OUTCOMES` and
   `turn_followup_agent` absent from `members`, using a lazy import of
   `sase.monitor.delivery_receipts` inside the helper (avoiding import-budget
   regressions and circular imports).
2. **Direct waits on a monitor turn stay unchanged:** `%wait(<session>--mon)` resolves
   through `_named_entity` and must still report `<session>--mon` as a terminal blocker
   even when its follow-up is booting or present (preserving
   `tests/test_monitor_wait_dependency_handoff.py`). Only aggregate entities
   (`_agent_session_entity`, `_clan_entity`, `_workflow_entity`, `_hood_entity`) follow
   the monitor's booting successor.
3. **Waiters stay waiting (`is_resolved == False`):** An in-flight monitor follow-up
   suppresses premature terminal-blocker / failure reporting, never early resolution.

**Collect the evidence once per aggregate query.** In `_types.py` add a defaulted
`remote` flag to `ArtifactCandidate`. Populate it in `_index.py` from `source_machine`
or `imported_source_owner` on either meta or done data, following
`_stranded_facts_members._is_remote`. This requires no filesystem access. Cache only
receipt payloads per index by `(member.artifact_dir, identity)` using a dataclass field
excluded from init, repr and comparison. Declare the cache type on the consuming query
mixin too. Clear it in `_invalidate_query_caches()`. Recheck liveness on each query.

In `_index_entities.py`, carry a default-empty `inflight_monitor_dirs: frozenset[str]`
on `WaitEntity`. Leave it empty for `_named_entity`. Compute it for the selected
aggregate members with one shared helper, keeping the filesystem work in a small sibling
module if helpful. Reuse the same helper for explicit clan generations and root-scoped
blocker checks below.

1. Consider only local `turn_member_kind == "monitor"` members with
   `turn_followup_outcome in SUCCESSFUL_TURN_FOLLOWUP_OUTCOMES` (`launched` and
   `launched-degraded`) and a nonblank `turn_followup_agent`. Precompute the member
   names. Skip already present successors and the waiter itself, including
   `_excluded_present_names(exclude_artifact_dir)`. Respect the existing hood launch
   cutoff and queued-member exclusions.
2. Lazily load `receiver_launches_for_identity`. Before using either form of evidence,
   skip a receipt pointing to the excluded waiter, a receiver after a hood cutoff or a
   receiver already indexed under that name at that path, even if filtered from this
   aggregate. Use `_artifact_candidate_for_dir` for canonical lookup and
   `same_artifact_dir` for exclusions. A bootstrap row with no published name still
   qualifies. This prevents a still-live PID from overriding an indexed failure or
   making the follow-up wait for itself.
3. Include the monitor directory if a surviving receipt proves a live receiver. Never
   synthesize a successful member, drop the monitor from the generation, or count a
   receipt as a present successor in `_agent_session_handoff_state`.
4. **Stale snapshot.** A child can publish its identity and exit between the scan and
   the query. After the PID check, reread just the receipt's validated `agent_meta.json`
   outside the scan cache. Use `read_json_dict` with invalid encoding/path handling and
   `artifact_row_identity` from `_scope.py`. Require the exact name and verify that a
   fresh view would actually include this row. Defer the stale view only in that case. A
   bare name on disk cannot prove a live process.
   - For a session, match `row_id.indexed_agent_session_name` and, for rooted chains, a
     string `parent_timestamp` in the **raw** selected generation from
     `_agent_session_chain`. A filtered-out starter can still be the attach parent.
   - For a clan, match `row_id.clan_name` and the selected generation using the same
     string checks and fallback as `_add_prepared` (explicit generation, parent
     timestamp, directory timestamp). Apply this even if the monitor also belongs to a
     session.
   - For a workflow or hood, use that query's real membership rules (workflow name and
     root/direct child or latest rootless member, hood membership and launch cutoff).
     Reject a conflicting session. Preserve the existing exclusions, including a queued
     row excluded from a workflow. Do not keep deferring an out-of-scope row.

**Consume the evidence consistently.**

- For an aggregate with in-flight evidence require `is_resolved=False`. Sessions already
  require `handoffs_present`, but `_clan_entity`, `_workflow_entity` and `_hood_entity`
  can otherwise resolve when every indexed member succeeded and the monitor launched a
  follow-up. This also protects the success path in `_fork_name_fallback_status`. Leave
  individual done flags, generation selection and ordinary successful monitors without a
  launch unchanged.
- In `_index_candidate_queries.py` pass the set from
  `terminal_blocking_artifacts_for_name` and `terminal_blocking_artifacts_for_hood` to
  `_terminal_blocker_members`. Preserve newest-failure selection. Skip a failed monitor
  in the set and count a newer member in the set alongside
  `_member_may_still_run(other)`. This covers a failed starter followed by a completed
  monitor. Preserve the existing indexed-successor rule. These queries also serve live
  warnings in `src/sase/agents/_wait_live_rows.py` and land-failure notices in
  `src/sase/scripts/_chop_wait_checks_run_waiters.py`.
- In `agent_session_candidate` and `clan_candidate`, exclude from `is_failed` only the
  in-flight monitor and a failed agent that actually spawned it
  (`monitor.parent_timestamp == candidate.timestamp`, same project and session where
  known). Match the parent constraint in `_is_superseded_failed_handoff_turn_member`. A
  newer unrelated handoff must leave a sibling failure visible.
- **Root identity waits take a separate path.** In
  `src/sase/scripts/_chop_wait_checks_terminal.py`, `terminal_blockers` directly tests
  the pinned candidate for `wait_for_artifacts`, bypassing name and hood queries. For a
  non-turn identity that would alert on a failed session root, expose a narrow index
  query using that pinned root's raw generation and the same exclusions as
  `agent_session_candidate_for_root`. If the root's own monitor launched a still-booting
  receiver, suppress the alert. Once that handoff has an indexed successor, reuse
  `_agent_session_handoff_state` and `_terminal_blocker_members` on the effective
  generation so a running child stays quiet and a failed child becomes the blocker.
  Otherwise the false root alert returns on the first tick after boot. Preserve the
  dependency label and `recovery_in_flight` check on each actual blocker. Keep the
  original path for missing proof, unrelated roots and `target="turn"`. Never substitute
  a newer namesake. Keep `agent_session_candidate_for_root` settlement logic unchanged.
  Its `handoffs_present` check already keeps root identity waits and root-pinned session
  forks waiting while a declared successor is absent.

### 3. `#fork` Queries (`src/sase/core/wait_dependency_resolution/_index_fork_queries.py`)

- In `_fork_agent_session_name_status` and the unpinned branch of `_fork_clan_status`,
  make `_entity_terminal_for_fork` return false when the entity has any in-flight
  monitor. Both failed and completed monitors satisfy the existing per-member terminal
  check.
- The explicit-generation branch of `_fork_clan_status` calls
  `all(_candidate_terminal_for_fork(...))` directly. Expose the shared aggregate helper
  on `_ForkQueryIndex` and apply it to that exact generation, respecting
  `exclude_artifact_dir`. Preserve the empty-members behavior.
- Keep `_candidate_terminal_for_fork` unchanged for pinned turns (`kind="agent"`,
  `target="turn"`) and preserve proc forks. Retain existing behavior when launch
  evidence is absent or disproved.

### 4. Stranded-Work Collector (`src/sase/bead/_stranded_facts_beads.py`)

- In `_bead_facts`, run `attach_live_monitor_followup_handoffs` for candidate beads
  after `member_facts` and before `attach_declared_bead_action` so any refreshed agent
  also contributes its finalizer action. Pass the issue's
  `_session_keys_for_issue(issue)`. Compute the original member names and directories
  once.
- Only consider local monitor members with a successful launch outcome, a nonempty
  `artifact_dir`, a recorded `followup_agent` absent from the members, and no existing
  `handoff_inflight`. Use `SUCCESSFUL_TURN_FOLLOWUP_OUTCOMES` from
  `sase.core.wait_dependency_resolution._types` as in `_stranded_facts_members.py`.
  Lazily fetch matching receipts. Set `member["handoff_inflight"] = True` for verified
  live launches. Preserve existing handoff markers. Never write a synthetic marker to
  disk.
- **Stale snapshot.** If the process is gone, a matching name on disk could belong to a
  long-dead run omitted from the index. Avoid claiming indefinite ownership. For a
  missing receiver, use `scan_agent_artifact_dirs` from `sase.core.agent_scan_facade` on
  just the validated receipt path, as in `read_chain_member_facts`. Require an exact
  local receiver name and the collector's actual session/name match from
  `_stranded_facts_snapshot.py` (share `_record_matches_assignee` within the package).
  `agent_session_base_from_meta` can infer a session from a workflow that this collector
  will never select. Deduplicate by directory, handle a bootstrap-only row at the same
  path, and feed the fresh `member_facts` into this payload only. No recursion or
  project rescan. Missing, mismatched or unreadable evidence leaves existing facts
  unchanged.
- Rust `reduce_stranded_work` remains responsible for owner selection, grace and
  stranded causes. Once the receiver joins the snapshot its own lifecycle governs. A
  dead receiver with no published identity confers no ownership.

### 5. Escalation Chain Reconciliation (`src/sase/scripts/_escalation_chop_successor.py`)

Keep an incident open while its settled monitor head has a live receiver that has yet to
appear in the lineage scan.

- In `chain_member_is_live(facts)`, check whether a local monitor
  (`facts.get("turn_kind") == "monitor"` and `not facts.get("remote")`) has
  `followup_outcome in SUCCESSFUL_TURN_FOLLOWUP_OUTCOMES`, non-empty `followup_agent`
  and `artifact_dir`, and
  `live_receiver_launch_for_identity(artifact_dir, followup_agent) is not None` (lazy
  import).
- Keep the existing active, remote, recovery and gate checks. A live head returns early
  from `_reconcile_one` in `_escalation_chop_reconcile.py` without incrementing
  `counts.deferred`. Once `resolve_chain_head` finds a newer named member with the
  incident's lineage, that member governs. A dead receiver with no such successor uses
  normal reconciliation. Do not treat a receipt alone as lineage or route a live launch
  through the time-limited pending-follow-up branch.
- Cover publication during chain lookup. If the process has exited and the receipt path
  now names the expected newer receiver with matching `read_escalation_lineage`, recheck
  the head before acting on the stale monitor. Reuse `resolve_chain_head` once and defer
  to the next sweep if the head changed. Avoid an extra global scan on the ordinary
  path.

## Test Plan

1. **`tests/monitor/test_monitor_resume_receipts.py`:**
   - Unit tests for `load_receiver_launches`, `receiver_launches_for_identity`, and
     `live_receiver_launch_for_identity`: multiple receipt files, matching vs
     non-matching identity, live PID vs reaped/dead PID, corrupt/non-dict JSON
     tolerated, missing directory returns `[]`/`None`.
   - Check strict liveness with a missing, malformed or unreadable token, recycled PID,
     foreign boot ID, invalid schema/key and overflowing PID. Keep
     `tests/monitor/test_monitor_identity.py` passing for default callers. Use real
     receipt filenames and deterministic process probes where host support varies.
   - Assert that successful settlement copies the reserved name into `done.json` in
     `tests/monitor/test_monitor_supervise_followup.py`,
     `tests/monitor/test_monitor_proc_settlement.py` and
     `tests/monitor/test_monitor_settlement_recovery.py`.
2. **`tests/test_monitor_wait_dependency_live_receipt.py`** (new focused test module)
   - Start from `monitor_handoff_agent_session(..., successor_outcome=None)` in
     `tests/_monitor_wait_dependency_helpers.py`. For clan cases set `agent_clan` and
     `agent_clan_generation` explicitly as in
     `tests/test_monitor_wait_dependency_supersession.py`. Cover both `launched` and
     `launched-degraded`, identity from meta only, older monitor meta with identity in
     done, and nested `agent_session_turn` via `add_scan_record`.
   - Failed monitor with `monitor_followup_outcome="launched"`, absent follow-up, and
     live receiver launch receipt:
     - `is_resolved("monitor-lane")` stays `False`.
     - `terminal_blocking_artifacts_for_name("monitor-lane") == ()` and
       `terminal_blocking_artifacts_for_hood(...) == ()`.
     - `agent_session_candidate("monitor-lane")` has `is_failed == False`,
       `is_resolved == False`.
     - `clan_candidate("monitor-lane")` has `is_failed == False`; verify a multi-member
       clan with an unrelated failed sibling still reports `is_failed == True`.
     - `#fork` status on session by name and on clan (both pinned generation and
       unpinned) stays `"waiting"`.
     - Direct wait on `monitor-lane--mon`
       (`terminal_blocking_artifacts_for_name("monitor-lane--mon")`) still returns
       `(monitor_candidate,)`.
   - A failed starter with its own completed monitor and live receipt has no terminal
     blocker and `agent_session_candidate.is_failed == False`. A monitor parented to
     another turn leaves the unrelated failure visible in the candidate. Also test
     all-success indexed members with a booting successor. Session, distinct clan,
     workflow and in-scope hood waits stay unresolved, as do name-based and
     generation-specific forks.
   - Pin a session fork to its root, a turn fork to the monitor and a fallback fork to
     the name. Confirm the session and fallback wait while the pinned terminal turn
     releases. Verify self-exclusion, a hood cutoff before the receiver, and an
     unrelated clan generation. Keep gate behavior unchanged.
   - With no materialized successor, a dead or recycled PID, wrong receipt identity,
     absent receipt, remote monitor or missing follow-up name leaves a failed monitor
     reportable and `is_failed == True`. Verify name-only session and clan forks retain
     terminal behavior without proof. Assert no receiver probes during index
     construction or for remote, unrelated and already present members. Check one
     receipt scan across repeated queries, a live-to-dead change on the same index, and
     cache invalidation after additions.
   - Build a stale view with the receiver directory missing **from the index** or
     indexed with bootstrap-only metadata. Publish matching metadata at the receipt path
     and reap the child. The stale query suppresses the false alert. A missing path,
     wrong project, session, parent or clan generation, malformed metadata, or a
     receiver already indexed by name outside the selected entity must not suppress it.
     Include the case of a superseded root filtered from the effective generation.
   - Indexed failed successor: once the follow-up is indexed with `outcome="failed"`,
     `terminal_blocking_artifacts_for_name` reports the successor (receipt on the
     monitor never masks an indexed failure).
   - End-to-end `run_wait_checks` test reproducing `20261218125839`: failed `--mon` +
     live receipt + bootstrap-only `--1` artifact dir (no `name`/`agent_session`)
     produces zero `wait_checks:terminal-blocker` notifications and no `ready.json`;
     repeating with a dead PID emits the `ExpireWaiters` notification.
   - Use `make_waiting_agent` and `run_wait_checks` from
     `tests/_axe_chop_wait_checks_helpers.py` for the separate `wait_for_artifacts`
     path. Pin a failed root with a completed child monitor and compare the session
     target with an explicit turn target. Verify the session stays quiet through boot
     and a running successor, then reports the failed successor if it fails. With no
     proof and no successor, the original failed root still alerts. The direct turn
     retains its blocker. Also exercise an actual fork waiter and assert no early
     `ready.json`.
3. **`tests/test_stranded_collector.py`**
   - Use `record` and `wire_collector` from `tests/_stranded_collector_helpers.py` with
     `turn_kind="monitor"`, a nested `AgentSessionTurnWire`, and
     `DoneMarkerWire(outcome="monitored", ...)` past the 120s grace. Record a follow-up
     name but omit its member. With a live receipt and no bootstrap metadata, assert
     `handoff_inflight=True` and a `reduce_stranded_work` verdict of `state="owned"`,
     `reason="handoff"`. Without a live PID or receiver, expect `state="stranded"`.
     Verify remote records skip PID probes and an independent handoff marker survives.
   - Test a stale snapshot with a dead PID and a just-finished matching receiver. Its
     actual lifecycle and finish time drive grace and failure. A workflow-only match,
     wrong session or foreign path cannot claim ownership. Once indexed, the successor
     governs without duplicates or receipt probes.
   - Reproduce the pre-boot incident in
     `tests/test_axe_chop_wait_checks_stranded_beads_notify.py` using its targeted
     collector fixtures. Check the absence of a `wait_checks:stranded-bead` row while
     live and its return after death with no successor.
4. **`tests/test_axe_chop_escalation_reconcile.py` and
   `tests/test_escalation_chop_chain.py`**
   - Test a settled local monitor and a live receipt beyond settlement grace. Assert the
     incident stays `launched` and no transition or boundary occurs. Check dead/remote
     controls, advancement to a named failed successor with matching lineage, and
     publication between head lookup and the liveness probe. Use the real ledger and
     monitor fixture pattern from
     `test_running_monitor_head_keeps_the_incident_launched`.

## Verification

- Before finishing implementation, read `sase/memory/lint_and_test.md` via
  `/sase_memory_read`.
- Run the targeted pytest modules above plus the existing monitor handoff, supersession,
  queued-session, hood, turn-target, release-confirmation and scoped-view regressions.
  Include `tests/test_agent_monitor_import_boundary.py` and
  `tests/test_chop_import_budget.py::test_wait_checks_job_imports_no_scheduler_tui_or_agents_sync`.
- Run `sase tool run check` for the guarded `just check` recipe (lint and diff-scoped
  tests per `decisions:check-full-is-explicit`).
