---
tier: tale
title: Prevent unknown (MONITORED) rows after forced name reuse
goal:
  Stop monitor members safely during kill-and-edit and forced reuse. Finish interrupted
  proc settlement without recreating a deleted member or publishing an anonymous
  failure.
size: medium
proposed_by: bbugyi200.athena.1ot--review
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-19 15:51:33
status: wip
---

# Prevent ghost `[agent] unknown (MONITORED)` rows

## Reproduction and scope

The reported row appeared under **✗ Failed** with no prompt or assigned agent. The
original investigation associated it with a sequential session relaunched via `,x` while
a descendant monitor was active. The following code paths explain the symptom.

1. `src/sase/ace/tui/actions/agent_workflow/_entry_relaunch.py` calls
   `_do_kill_agent(current, on_settled=settle)` without a cleanup plan. A dismissible or
   PID-less root takes `_dismiss_done_agent` directly. That path plans with
   `CLEANUP_MODE_DISMISS_COMPLETED`, which omits live monitor descendants. Focused owner
   cleanup in `src/sase/ace/tui/actions/agents/_kill_action_flow.py` uses
   `CLEANUP_MODE_KILL_AND_DISMISS`. A probe with a DONE, PID-less root, an intermediate
   member and a running monitor confirmed that the focused kill plan carries the nested
   stop intent and the dismissal plan has none.
2. In `src/sase/agent/names/_wipe_execute.py`, `_terminate_live_artifacts` skips
   directories with `done.json` and targets other live PIDs via `request_user_kill`.
   After a shared one-second grace period it can escalate to SIGKILL. The supervisor can
   die during settlement or finish writing markers before `finish_proc` publishes the
   terminal row. PID checks alone then allow `shutil.rmtree` too early.
3. In an isolated `SASE_HOME`, resuming a dead `settling` monitor with the member
   directory absent reproduced the ghost for **both** frozen `killed/stop` and
   `success/success` results. In `src/sase/procs/settlement.py`, the artifact adapter
   returns without metadata, then `_settle_artifacts` recreates the directory through
   `write_json_atomic`. The follow-up adapter accepts empty metadata and publishes
   `agent_meta.json` and `done.json` with null names, a failed state and the default
   `MONITORED` label. The compact and snapshot done loaders use
   `done.cl_name or "unknown"`.

Keep this one medium tale. One implementation can test the same lifecycle across
settlement, forced reuse and the existing TUI cleanup transaction. Prevent new ghosts at
their source. Leave historical records, loader visibility rules, keybindings and staged
handoff ownership unchanged. Use isolated fixtures for every test.

## Governing decisions

- `decisions:rust-core-required` keeps cleanup planning, the stop barrier, frozen
  outcomes and workspace retention policy in Rust. Reuse the current Python facades and
  `sase_core_rs` bindings. The pinned revision already exposes `plan_agent_cleanup` and
  `decide_force_reuse_stop_barrier` through the `agent_custody` bindings. Keep the wire
  and revision pin unchanged.
- `decisions:handoffs-end-through-host-completion` governs staged starts and host
  completion. Preserve their adoption and settlement paths. A wipe must never
  manufacture a successor, replay a handoff or take over a staged launch.
- `decisions:check-full-is-explicit` and `decisions:guarded-recipes` govern
  verification. Run the normal check through `sase tool run check`.

## 1. Separate proc completion from member publication

Paths below are relative to `src/sase/` unless stated otherwise.

- In `procs/settlement.py`, preserve the settlement lock, frozen observation, checkpoint
  order, runtime sidecar, result envelope, hold release and `finish_proc`. A missing
  member must still reach a terminal proc row. Keep routing through
  `_looks_like_monitor_settlement` using the durable `followup.kind == "monitor"` even
  if the markers are gone. Do not infer that every proc with a missing directory is a
  monitor. Preserve ordinary proc follow-ups and typed operation results.
- In `_close_output_checkpoint`, flush/fsync an existing regular log without opening it
  with creation flags (for example `os.open` with `O_WRONLY | O_APPEND` and no
  `O_CREAT`). Keep best-effort error handling. A preceding `is_file()` check alone still
  races with unlink when using `"ab"`.
- Share a small disk-identity check between `monitor/_proc_adapter_artifacts.py` and
  `monitor/_proc_adapter_followup.py`. Require a current member directory and a nonblank
  on-disk `monitor_id` matching the settling `proc_id` when supplied. Reject conflicting
  IDs, including a replacement at the same path. Inspect disk **before** merging
  matching cached `state["monitor_meta"]`. A stale cache cannot authorize a write or
  launch. Preserve live follow-up evidence on replay. Distinguish a vanished or foreign
  member from a read failure that needs retry. The existing `read_meta` returns `{}` for
  every `OSError`.
- In `_settle_artifacts`, skip the monitor marker for missing or invalid ownership,
  including an existing directory with no `monitor_id`. Recheck after the adapter. For a
  monitor, publish `.proc_settled.json` only in an existing directory via
  `core.atomic_json.write_json_marker_atomic(..., mkdir_parents=False)`. Leave unrelated
  submissions and the parent creation in
  `procs/runtime.py::write_json_atomic(path, payload)` for runtime sidecars intact.
  Monitor submission sets no separate `result_path` under the member.
- Suppress new dispatch on ownership loss in `settle_monitor_followup`. Check again
  after waiting for launch evidence, inside the existing lane lock before dispatch, and
  before terminal publication. Set `state["followup_outcome"] = "suppressed"` for an
  unlaunched orphan. Preserve already recorded launch, hijack or host completion
  outcomes. Never retry a dispatch because a later marker write lost the directory. Skip
  local workflow, index and completion publication for the missing member. Continue the
  independent cleanup in section 2.
- For a valid member, prefer a terminal `state["monitor_state"]`, then a terminal
  metadata value (`monitor/models.py::TERMINAL_MONITOR_STATES`). Otherwise reuse
  `_monitor_state_from_reason(reason, *, status)`, moved to
  `monitor/_proc_adapter_helpers.py` as `monitor_state_from_reason`. Preserve the reboot
  sleep override, timeouts and loss handling. A stale `running` value must not override
  a stopped or completed command.

## 2. Finish cleanup even if the member vanished

- Factor the existing pre-dispatch cleanup in `monitor/_proc_adapter_followup.py` so
  valid and suppressed paths share it. Retain matching cleanup facts from the first
  valid read, including when deletion interrupts the artifact checkpoint before chat
  history is saved. For loss **before** that read, use the durable request and proc row.
  In `monitor/start_launch.py::launch_monitor`, carry the starter artifact path and
  workspace directory as optional cleanup facts in the monitor follow-up mapping.
  `procs/request.py::request_sidecar_payload` already persists that mapping. Old
  requests may lack these fields.
- Use `_cleanup_starter_cargo_target(meta)` with the recorded starter path and existing
  liveness/hold checks. Never guess a scratch key or reap joined work. Call
  `sase.tool.settlement.settle_monitor_tool_run(run_id, monitor_id, state)` only for
  this monitor's owned run. When the cache is missing, monitor proc tags written by
  `tool/handoff.py` distinguish `tool-run:<id>` (owner) from `tool-run-join:<id>`
  (joiner). Honor joined evidence even with incomplete metadata. Preserve best-effort,
  idempotent cleanup and skip unproven ownership.
- `_settle_workspace_claim` deliberately skips ordinary monitor claims. Its checkpoint
  can already be marked complete. The normal disposition runs later through
  `monitor/_settlement_followup.py` and `monitor/_settlement_retention.py`. Provide a
  cleanup-only route there for suppressed members. Reuse the exact-owner checks and
  Rust-backed `settle_stranded_workspace`. Add an explicit way to skip local publication
  for a lost member in `turns/_workspace_retention/settle.py`. Use matching cached facts
  or the request's `workspace_claim` (project file, workspace number, `ace-monitor`
  workflow and Patch), member timestamp and the actual supervisor PID from the proc row.
  The launch request does **not** store `workspace_claim.supervisor_pid`.
- Keep moved, missing and hijacked claims safe. Release provably clean exact claims and
  protect dirty or uncertain ones through the existing guarded retention policy.
  Incomplete evidence must never authorize a broad release. Record unresolved cleanup in
  the proc sidecar when present. Avoid calling `release_monitor_claim` unchanged on a
  wiped path. Its pending facts, retention records and worktree snapshots can create
  directories. Skip those local writes while preserving guarded claim effects. Leave
  operational leases and failed-start claim rollback with their existing owners.

## 3. Make the writes safe against removal

- Add an opt-in keyword-only `create_parents: bool = True` to
  `axe/agent_meta.py::write_agent_meta_atomic` and
  `axe/run_agent_exec_markers.py::write_done_marker_and_update_index`. For settlement,
  pass `False` to skip the metadata mkdir and forward `mkdir_parents=False` to the done
  writer. Preserve other callers' defaults, atomic replacement and index updates after
  successful publication only. Apply the same discipline to read-modify-write metadata
  updates used by settlement in `axe/run_agent_helpers_artifacts.py`.
- Guard the **first** write as well as the last. In `monitor/diagnostics.py`,
  `assemble_diagnostic_manifest` and `freeze_retained_log_metadata` currently create
  parents. Create `diagnostics` then `retained_logs` one level at a time below an
  existing member and disable recursive mkdir on the JSON writes. Apply the same rule to
  monitor result publication in `continuation_capture/_monitor_result.py` and
  `continuation_capture/_storage.py`, including the journal, record subdirectories,
  portable locators and capture-error fallback. `update_meta=False` alone still writes
  files. Keep unrelated capture behavior intact.
- Use the stop and removal ordering in section 4 to exclude competing SASE writers
  during deletion, including lane-locked recovery and delivery. Handle a lost path
  during mkdir, temporary-file creation, copy or replace as a skipped local write only
  when the member is demonstrably gone or replaced. Propagate unrelated storage failures
  for normal checkpoint retry. In particular, handle `FileNotFoundError` narrowly,
  leaving a missing input on a valid member subject to the existing error policy.
- Cover both metadata writes and the done write in
  `monitor/supervise_finish.py::finish_monitor`. Check ownership before diagnostics and
  follow-up and retain guarded claim cleanup on early exit. Keep the same boundary for
  recovery marker writes in `monitor/reconcile.py` and `monitor/settlement_recovery.py`.
  In `monitor/start_runtime.py::teardown_failed_member`, handle a missing
  `agent_meta.json` at `read_start_meta` itself. For an intact failed start, include the
  available `name`, `cl_name`, `workspace_dir`, `workspace_num` (including zero) and
  `monitor_id` in `done.json`.
- Adapt test doubles that intercept the new keyword, especially
  `_write_done_marker_without_index` in
  `tests/ace/tui/test_agent_session_status_convergence_repro.py` and `count_write` in
  `tests/monitor/test_monitor_settlement_recovery.py`. Forward the keyword where the
  double calls the real writer and preserve the assertions.

## 4. Verify monitor stops before forced reuse

In `agent/names/_wipe_execute.py`, partition the merged wipe plan before ordinary PID
termination. Put monitor-specific I/O in a focused sibling such as
`agent/names/_wipe_monitors.py`, using lazy imports. Stop and verify monitors first, so
ordinary process-tree escalation cannot sweep a still-settling supervisor.

- Identify concrete members using `monitor_id` in metadata or the done marker.
  `monitor/member.py` stamps `proc_id == monitor_id`. A role alone can be a historical
  false positive. For a named owner, verify monitor origin and check the request
  artifact path or artifact-owned log path against the planned directory. Use those
  paths to find active owners even when both markers are gone. Use a shared proc
  snapshot for discovery and fresh reads for verification. Never signal an unrelated
  proc by name, prefix or bare PID. Reject conflicting ownership. Resolve the project
  with `monitor.settlement.project_name_from_artifacts_dir(str(path))` and read
  `monitor.store.read_monitor_marker(project_name, str(path))` when possible. Exclude
  all identified monitor paths from `_live_artifact_target`, including on stop failure.
  Do not skip the barrier when the batch contains only monitors.
- Check `get_proc` and `procs.settlement.is_named_proc_row` independently of projected
  monitor state. `overlay_proc_on_monitor` can preserve a settled marker on an active
  row. `is_process_alive` short-circuits on `stopped_at`. Neither `done.json` nor the
  absence of a live marker PID proves that settlement has finished. Use
  `ACTIVE_PROC_STATUSES` and `TERMINAL_PROC_STATUSES` from `procs.models`.

| Current owner                 | Action before removal                                                                                                                                                                                                                                                             |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pending named proc            | Allow an in-flight start to finish its acknowledgement under the start lock. Re-read the row. Stop a confirmed abandoned reservation through the proc service even with no PID. Block deletion if ownership is still in flux.                                                     |
| Running named proc            | Use `stop_monitor(record, wait_for_supervisor_exit=True, requested_by="force_reuse_cleanup")` with a matching record. For a proven proc without a record, use `stop_named_proc(proc, requested_by="force_reuse_cleanup")` and separately wait for exit. Include dead supervisors. |
| Settling named proc           | Give a live supervisor a bounded wait to finish. For a dead supervisor resume with `reconcile_named_procs(match=...)` scoped to that exact ID. Preserve frozen outcomes. Never request a fresh stop for an already settling command.                                              |
| Terminal named proc           | Verify supervisor exit even if the done marker exists. A remaining live writer blocks deletion.                                                                                                                                                                                   |
| Legacy monitor without a proc | Use `stop_monitor(record, wait_for_supervisor_exit=True)` for a running member and verify the result. A finishing supervisor must exit too. Keep staged, held or unresolved starts out of both signal paths and refuse removal while ownership is unresolved.                     |

- In `monitor/store.py` add optional keyword-only `requested_by: str | None = None` to
  `stop_monitor` and pass it through to `procs.submission.stop_named_proc` for
  attributed stops. Keep the default call compatible. Preserve identity checks. The wait
  loop can return a still-running record on timeout or after attempted reconciliation. A
  successful return alone cannot open the wipe barrier.
- Handle the running-to-settling race in `procs/submission.py`. Re-read before
  signalling or escalating. A late stop must not interrupt a known settlement. In
  `_reconcile_named_proc`, if a stop request raced a frozen result, resume with that
  result or the existing loss fallback accepted by Rust. Preserve sidecar adoption. An
  isolated `stop_named_proc` on a dead settling success recorded `stop_requested_at`,
  then proposed `killed/stop`. Rust rejected this as an inconsistent settlement
  observation and left the row settling. Cover that exact regression, including the
  cleanup worker calling `stop_monitor` on a projected running record. Keep normal stop
  semantics for commands still executing.
- Before any destructive effects, re-read the same identities, require terminal status
  for every observed named owner, and verify exit with
  `procs.identity.supervisor_is_alive(pid, supervisor_id)` or the legacy
  `monitor.identity` equivalent. Use bounded waits. Refuse changed ownership, missing
  proof, timeouts and stop errors. If settlement launched a successor outside the
  original wipe set, refuse a stale wipe and require fresh resolution. Coordinate the
  final recheck and removal with the existing monitor lane lock
  (`monitor/transaction.py::monitor_lane_lock_path` and `log_file_lock`) to exclude
  start and dead-supervisor recovery. Acquire multiple lanes in stable order. Never hold
  a lane lock while waiting for stop or reconciliation, which can need that same lock.
- Feed monitor observations alongside ordinary targets to
  `core.force_reuse_stop_barrier.decide_force_reuse_stop_barrier(targets)`. Include
  `name`, `artifacts_dir`, `pid`, `was_live`, `stop_status`, `alive_after_stop` and
  useful `detail`. The Rust wire accepts `pid=None` with `was_live=False`. Use
  `already_stopped` for verified non-live targets, `killed` for verified live stops and
  `error` for unresolved stops, even without a PID. Count only actual live-to-dead stops
  in Python's `killed_processes`. On verification failure, return errors before
  wipe-driven claim release, directory, bundle or index removal and registry mutation
  for the entire batch. Canonical stops may already have settled. Preserve ordinary
  agent termination and session-root refusal behavior. Guard any remaining monitor claim
  release in `_release_artifact_workspace` by expected PID and artifact timestamp. Honor
  guarded retention and hijack custody if an exact claim remains protected.

## 5. Pass the focused plan through kill-and-edit

- In `ace/tui/actions/agent_workflow/_entry_relaunch.py::_finish_kill_and_edit_agent`,
  compute `_plan_focused_agent_cleanup(agent)` before choosing the dismissal shortcut.
  Use the full cached `_agents_with_children` through that existing method. Take the
  existing fast path for a dismissible or PID-less row only when there are no kill
  items. Confirm live descendants even for a DONE root. Omit the PID line when absent.
- After confirmation, re-resolve the identity, repeat the gate guard and replan against
  the current roster **before** opening the barrier or acquiring holds. Abort cleanly on
  planning failure or newly targeted unconfirmed members. If all kills disappeared, use
  the valid dismiss-only path or abort a stale selection. Use
  `_do_kill_agent(current, cleanup_plan, on_settled=settle)` for the confirmed kill.
  Preserve the existing call `_do_kill_agent(current, on_settled=settle)` for narrow
  test adapters lacking the planner, detected with `getattr`. Do not catch a real
  planner or kill failure and retry without the plan.
- In `ace/tui/actions/agents/_kill_transactions.py`, `single_kill_targets` always
  includes the focused row. When the planner lists that root for dismissal and only
  descendants for killing, exclude the root from generic signals in both the optimistic
  and durable stages. Keep its dismissal effects. The test app recorded a signal to a
  DONE root with a lingering PID despite the planner selecting only its monitor for
  termination. Check the partial failure branch in
  `ace/tui/actions/agents/_kill_flow.py` that currently passes `cleanup_plan=None` to
  bulk persistence. Preserve successful monitor intents without applying destructive
  effects to failed targets.
- Verify the serialized `single_kill` payload in `ace/tui/actions/agents/_kill_procs.py`
  carries `cleanup_plan.side_effects.monitor_stop_requests`. The worker in
  `ops/commands/_agent_cleanup.py` runs
  `monitor/cleanup.py::execute_monitor_stop_intents` before applying other effects.
  Leave blocking I/O and waits off the Textual loop. Keep immediate prompt mounting,
  `on_initiated`, hold rollback, cancellation and the existing barrier on the pending
  **launch**. The barrier settles on cleanup completion or rejection. Forced reuse must
  independently enforce section 4.

## Regression tests and completion

Use a temporary `SASE_HOME`, real Rust-backed stores and planner where practical, and
deterministic checkpoint hooks or events for races. Put substantial new cases in focused
test modules.

1. Seed a named monitor with a request sidecar containing `artifacts_dir` and
   `followup={"kind": "monitor"}`. Claim it, freeze `killed/stop` and `success/success`
   in separate cases via `begin_proc_settlement`, remove the directory and run targeted
   reconciliation twice. Assert the original terminal status and exit code, completed
   checkpoints, `proc.result["followup"] == "suppressed"`, no dispatch, no re-indexed
   row and no directory. Cover existing directories with missing, empty and different
   IDs. Assert replacement files stay byte-for-byte intact. Keep ordinary proc
   result/marker tests in `tests/test_procs_service_submit.py`.
2. Delete between artifact and follow-up checkpoints with cached metadata, during
   diagnostics or continuation publication, and immediately before marker replace.
   Verify no recreated log, diagnostics, continuation, metadata, settlement or done
   files. Test unrelated storage failure and retry, intact stopped/completed state
   fallback, legacy finish, and failed-start identity including workspace zero. Check
   owned versus joined ToolRuns with and without cache, starter-only scratch cleanup,
   and clean, dirty, transferred and missing claims. No double launch, stolen claim,
   lost hold or recreated retention directory.
3. In `tests/test_agent_name_wipe_monitors.py`, cover the ownership table, an
   already-written done marker, an unreported PID, a recycled PID, a blocked supervisor,
   a changed row and mixed batches. Assert no raw monitor kill, no inflated kill count,
   and no deletion before terminal status **and** exit. Exercise a real running monitor
   through wipe, then reconcile and refresh the artifact index. Keep existing live-agent
   and explicit-owner cleanup tests green.
4. Extend `tests/ace/tui/test_agent_cleanup_live_monitor_kill.py` or a sibling using its
   real mixins and payload recorder. Test `,x` on a collapsed root with a nested running
   monitor, with and without a root PID. Assert confirmation, exact stop intent, no
   generic signal to the monitor, immediate editing and a held launch. Cover cancel,
   roster changes, partial signal failure, rejection and ordinary dismissal. Keep
   existing narrow relaunch stubs passing.
5. Run targeted pytest for `tests/monitor/`, `tests/test_procs_*.py`,
   `tests/test_agent_name_wipe*.py`, `tests/test_agent_names_forced_reuse.py`,
   `tests/test_monitor_cleanup_persist.py` and the following under `tests/ace/tui/` —
   `test_agent_cleanup_live_monitor_kill.py`, `test_kill_and_edit*.py`,
   `test_agent_session_member_relaunch.py`, `test_relaunch_bead_hold_lifecycle.py`,
   `test_agent_session_status_convergence_repro.py` and any new modules. Run `just fix`,
   `just toobig` and `sase tool run check`. The Justfile uses 700 informational, 850
   warning and 1000 hard limits. Aim to keep touched modules below 700. At review,
   `_entry_relaunch.py` has 665 lines, `start_launch.py` 659, `reconcile.py` 676,
   `procs/settlement.py` 615 and `test_agent_names_forced_reuse.py` 691. Extract focused
   helpers as needed.

The fix is complete when the reproduced cases settle without an anonymous TUI row, a
verified wipe stays deleted after reconciliation, and an unverified wipe preserves the
affected batch for retry. Valid monitor history and ordinary relaunches must continue to
work.
