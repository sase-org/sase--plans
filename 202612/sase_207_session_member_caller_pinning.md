---
tier: tale
title: Fix session-member caller pinning and phase SASE_AGENT_NAME alignment
goal:
  Keep SASE_AGENT_NAME aligned with the active in-process turn, clear stale
  monitor-delivery env across turn transitions, and allow _pinned_caller_record to
  recognize same-session sibling callers so sase monitor start and sase gate resolve the
  active turn on the fast path.
size: medium
proposed_by: bbugyi200.athena.1ob
proposed_with: agy/gemini-4-neon-xhigh
create_time: 2026-12-18 09:58:23
status: wip
---

# Fix `sase-207`: Align Caller Pinning and Phase Environment for In-Process Successors of Suffixed Session Members

## Problem Statement

When a turn launched as a suffixed member of an existing agent session (for example, a
monitor follow-up `<session>--1` or a plan coder `<session>--code`) transitions
in-process to a successor turn (such as `<session>--code`, `<session>--plan1`, or
`<session>--2`), `sase monitor start` and `sase gate` fail with:

```
pending handoff already exists: .sase_handoff_staged.json
```

after spending ~12 seconds in a full-project artifact scan.

### Root Cause

1. `src/sase/axe/run_agent_exec.py` exports
   `os.environ["SASE_AGENT_NAME"] = ctx.agent_name` once before the execution loop. For
   a turn launched into an existing session, `ctx.agent_name` is the suffixed launch
   member name (e.g., `sase-1yx.8.1.8.1.land--1`), not the bare session container.
2. When that turn transitions in-process (`continue_as_inprocess_successor`,
   `restore_staged_pipe_successor`, or `restore_staged_successor_in_loop`) into a new
   turn in the same session (`agent_meta.name = "<session>--code"`,
   `agent_meta.agent_session = "<session>"`), `publish_phase_env()`
   (`src/sase/axe/run_agent_exec_markers.py`) updates `SASE_ARTIFACTS_DIR` and
   `SASE_AGENT_TIMESTAMP`, leaving `SASE_AGENT_NAME` stale at `"<session>--1"` (the
   completed predecessor turn) and leaving Turn 1's monitor-continuation delivery env
   vars (`SASE_MONITOR_CONTINUATION`, `SASE_MONITOR_DELIVERY_*`) in `os.environ`.
3. `src/sase/monitor/store_lane.py:_pinned_caller_record()` only accepts
   `SASE_ARTIFACTS_DIR` when `meta.name == caller`, `meta.agent_session == caller`, or
   `agent_session_base(meta.name) == caller`. None of those match when `caller` is a
   sibling suffixed member (`<session>--1`) and `meta` is `<session>--code` in
   `<session>`, so the caller's own `SASE_ARTIFACTS_DIR` is rejected as foreign.
4. `resolve_caller_agent()` falls through to a full-project scan and matches exact
   `meta.name == "<session>--1"`, returning the **predecessor** turn's artifacts
   directory, which still holds its adopted `.sase_handoff_staged.json`.
5. `stage_monitor()` (`src/sase/monitor/start_stage_persist.py`) and `resolve_creator()`
   (`src/sase/gate_turn/_transaction_creator.py`) then attempt to reserve/stage in the
   predecessor's directory and fail with
   `pending handoff already exists: .sase_handoff_staged.json`.

## Governing Decisions

- `decisions:handoffs-end-through-host-completion`: Staged monitor and gate handoffs
  persist `.sase_handoff_staged.json` in the calling turn's own artifacts directory and
  are adopted by the host epilogue after finalizers settle. Resolving an in-process
  successor back to its predecessor's directory collides with the predecessor's
  already-adopted staged handoff record.
- `decisions:single-turn-agents`: Each concrete turn owns its own mechanical handoffs
  and per-turn lifecycle boundaries. Keeping `SASE_AGENT_NAME` aligned with the active
  concrete turn and clearing Turn-1-only monitor delivery env vars on in-process
  transitions prevents predecessor state from leaking into successor turns.
- `decisions:gates-never-block`: Gate turn creation (`resolve_creator`) depends on
  `resolve_caller_agent()` to identify the active turn's directory and durable session
  lane cleanly.
- `decisions:rust-core-required`: Session-member name parsing in
  `_pinned_caller_record()` delegates to the Rust-backed
  `sase.core.agent_identity_facade.parse_agent_session_name` (and
  `current_owner_agent_name_key` when owner-qualified spellings are present) instead of
  reimplementing member parsing in Python. Local process-environment and artifact-dir
  pinning stays in Python; no `sase-core` changes are required.
- `decisions:check-full-is-explicit`: Verification runs targeted pytest suites plus
  `just fix` and `just check` (never unrequested `just check-full`).

## Design & Consumer Audit

Both halves of the contract should be aligned together:

### Half 1: Recognize Same-Session Sibling Callers in `_pinned_caller_record()`

Even when a caller's `SASE_AGENT_NAME` carries an earlier sibling member of the same
session (`<session>--1`) while `SASE_ARTIFACTS_DIR` points to the active turn
(`<session>--code` with `agent_session = "<session>"`), `_pinned_caller_record()` must
accept the pinned record on the O(1) direct-dir fast path without triggering a
full-project scan.

Strict foreign-pin rejection invariants to preserve:

- **Exact match first**: `meta.name == caller` still matches immediately.
- **Non-agent turns excluded from session/sibling pins**: Monitor members
  (`is_monitor_member_record(record)`) and gate turns
  (`meta.agent_session_role == "gate"` or `meta.turn_kind == "gate"`) must never be
  pinned via session-container or sibling-member matching (only an exact
  `meta.name == caller` match may select them).
- **Authoritative `meta.agent_session`**: When `meta.agent_session` is populated
  (non-empty after strip), use it as the record's session; do not fall back to
  `meta.name` if `meta.agent_session` names a different session. Only when
  `meta.agent_session` is absent should `meta.name` be parsed for a `--<role>` session
  member.
- **No bare-solo pinning for suffixed callers**: A suffixed caller (`acme--1`) must
  never pin an unpromoted bare solo agent (`meta.name == "acme"`,
  `meta.agent_session is None`).
- **No clan-member false positives**: Dotted clan members (`research.6h.plan`,
  `sase-m6.6.1.5`) have no `--` separator; parsing `caller` via
  `parse_agent_session_name(..., AgentIdentitySnapshot.unconfigured())` returns `SOLO`
  and never collapses them. For legacy dotted `meta.name` records with no
  `agent_session`, pass `agent_clan=meta.agent_clan` to `agent_session_base()`.
- **Owner-qualified compatibility without hot-path I/O**: Compare session strings with
  exact equality first (`left == right`, zero config/registry I/O). Only when unequal
  and `"."` appears in either string, lazily compare
  `current_owner_agent_name_key(left) == current_owner_agent_name_key(right)` (matching
  `src/sase/axe/run_agent_exec_names.py`). Foreign-machine owners are not stripped and
  remain rejected.

### Half 2: Keep `SASE_AGENT_NAME` Aligned With the Current Concrete Turn and Clear Stale Turn-1 Monitor-Delivery Env

Auditing all consumers of `SASE_AGENT_NAME` confirms that updating `SASE_AGENT_NAME` to
the current turn's concrete name (`<session>--code`) on in-process transitions aligns
with the canonical contract (`src/sase/sase_agent.py`: _"`SASE_AGENT_NAME` identifies
the concrete agent turn"_) and fixes secondary misattribution bugs without breaking any
consumer:

- **`sase.agent.identity`**: `discover_agent_identity()` and
  `resolve_local_agent_name()` now agree on `<session>--code` instead of attributing
  Turn 2's bead mutations, memory reads, artifact reads, and repo opens to the completed
  predecessor `--1`.
- **`sase.ace.tui._bead_touches_loader` & `sase.ace.tui.tool_runs.attribution`**: Both
  match concrete member names first (fixing missing live ToolRun chips and misattributed
  bead touches on `--code`) while still aggregating members onto the session container
  row.
- **`sase.monitor.start_lane`, `sase.monitor.start_launch`, `sase.monitor.join`,
  `sase.tool.starter`, `sase.tool.routing`, `sase.tool.detach_cleanup`**: Turn 1's
  `invoke_agent()` `finally` runs `stop_unjoined_detached_runs()` before the loop
  advances to Turn 2, while `SASE_AGENT_NAME` is still Turn 1's name (and joining a run
  to a monitor ends the loop). Inside Turn 2, `resolve_starter()`, `is_joinable()`,
  `join_caller_agent()`, `resolve_lane_start().join_starter_agent`,
  `_record_monitor_join()`, and Turn 2's `stop_unjoined_detached_runs()` all read Turn
  2's concrete `SASE_AGENT_NAME` consistently. Existing unit tests
  (`tests/tool/test_starter.py`, `tests/monitor/test_monitor_start_stage_adopt.py`)
  explicitly construct env fixtures with `SASE_AGENT_NAME="acme"` and test
  `starter_agent_name()`'s direct env-reading contract, which stays unchanged.
- **`sase.gate_turn._transaction_creator` & `sase.gate_turn.staged_contract`**:
  `resolve_creator()` and `collect_staged_gate_creator()` now produce matching
  `agent == target == "<session>--code"` and `durable_lane == "<session>"`.
- **`sase.axe.run_agent_exec_staged_adopters`**: `_is_current_in_process_member()` and
  `_adopt_monitor()` read `ctx.agent_name` and `state.current_role_suffix` rather than
  `os.environ["SASE_AGENT_NAME"]`, so staged adoption of Turn 2's handoffs is
  unaffected.
- **`/sase_run` (`$SASE_AGENT_NAME`)**: `%wait:$SASE_AGENT_NAME` inside `--code` now
  waits on `--code` instead of unblocking immediately on the already-completed
  predecessor `--1`.
- **Critical env interaction — `sase.monitor.continuation_delivery`**:
  - A monitor follow-up (`<session>--1`) is launched with 4 Turn-1-specific env vars
    from `continuation_delivery_env()`: `SASE_MONITOR_CONTINUATION`,
    `SASE_MONITOR_DELIVERY_ARTIFACTS_DIR`, `SASE_MONITOR_DELIVERY_KEY`, and
    `SASE_MONITOR_DELIVERY_IDENTITY`.
  - `prepare_provider_invocation()` (`src/sase/llm_provider/_invoke_provider_setup.py`)
    calls `adopt_ordinary_continuation_delivery()` on every provider turn while
    `SASE_MONITOR_DELIVERY_KEY` is set, comparing `os.environ["SASE_AGENT_NAME"]`
    against the delivery record's `reserved_identity` (`<session>--1`).
  - If `SASE_AGENT_NAME` updates to `<session>--code` on Turn 2 while
    `SASE_MONITOR_DELIVERY_KEY` stays in `os.environ`, Turn 2 would raise
    `_ContinuationDeliveryFencedError` before invoking the provider.
  - Leaving those 4 env vars set across an in-process transition is itself a bug: Turn 1
    already adopted and finished that monitor delivery (out-of-process launches drop
    `SASE_MONITOR_*` via `scrub_executor_ownership_env`), whereas Turn 2 is a new
    plan/pipe/question successor that must not re-adopt Turn 1's delivery, trip Turn 1's
    monitor-continuation budget refusal, or inherit Turn 1's one-hop prior-refusal
    repeat guard (`src/sase/finalizers/_prepare_completion.py:_collect_prior_refusals`).
  - **Retry preservation**: In-process retries of Turn 1 (`handle_workflow_error`
    returning `"continue"`) keep `state.current_artifacts_dir` unchanged and MUST keep
    both `SASE_AGENT_NAME` and the 4 monitor-delivery env vars intact. Only when
    `state.current_artifacts_dir` actually transitions to a different turn directory are
    those 4 env vars cleared.

## Implementation Steps

### 1. Harden `_pinned_caller_record()` in `src/sase/monitor/store_lane.py`

- Import `AgentMetaWire` from `sase.core.agent_scan_wire`, `AGENT_SESSION_SEPARATOR`
  from `sase.plan_chain`, and `AgentIdentitySnapshot`, `AgentSessionNameKind`,
  `parse_agent_session_name` from `sase.core.agent_identity_facade`.
- Add focused module-private helpers:
  - `_caller_session_name(caller: str) -> str | None`: returns `None` unless
    `AGENT_SESSION_SEPARATOR in caller`; parses via
    `parse_agent_session_name(caller, AgentIdentitySnapshot.unconfigured())` and returns
    `parsed.agent_session_name` iff `parsed.kind is AgentSessionNameKind.MEMBER`.
  - `_record_session_name(meta: AgentMetaWire) -> str | None`: returns
    `meta.agent_session.strip()` when non-empty; else if `meta.name` contains
    `AGENT_SESSION_SEPARATOR`, parses via
    `parse_agent_session_name(meta.name, AgentIdentitySnapshot.unconfigured())` and
    returns `parsed.agent_session_name` iff `MEMBER`; else returns `None`.
  - `_sessions_match(left: str, right: str) -> bool`: fast-path `left == right`; if
    `"."` appears in either side, lazily compares
    `current_owner_agent_name_key(left) == current_owner_agent_name_key(right)`.
  - `_is_non_agent_session_turn(record: AgentArtifactRecordWire) -> bool`: returns
    `True` when `is_monitor_member_record(record)` or (`record.agent_meta is not None`
    and (`record.agent_meta.agent_session_role == "gate"` or
    `record.agent_meta.turn_kind == "gate"`)).
- Update `_pinned_caller_record(records, caller, artifacts_dir)`:
  - Match `meta.name == caller` first.
  - Otherwise reject `_is_non_agent_session_turn(record)`.
  - Compute `record_session = _record_session_name(meta)`.
  - Accept when
    `record_session is not None and _sessions_match(caller, record_session)`.
  - Preserve legacy dotted fallback only when `(meta.agent_session or "").strip()` is
    empty: `agent_session_base(meta.name, agent_clan=meta.agent_clan) == caller`.
  - Accept sibling session member when `caller_session = _caller_session_name(caller)`
    is non-`None`, `record_session is not None`, and
    `_sessions_match(caller_session, record_session)`.
  - Return `None` for all other records.
- Update the docstrings on `resolve_caller_agent()` and `_pinned_caller_record()` to
  document sibling-member pinning and non-agent-turn exclusion.

### 2. Add `clear_monitor_continuation_env()` in `src/sase/monitor/continuation_delivery.py`

- Add
  `clear_monitor_continuation_env(env: MutableMapping[str, str] | None = None) -> None`
  (and export it in `__all__`) beside `continuation_delivery_env()`:
  - Removes `MONITOR_CONTINUATION_ENV`, `DELIVERY_ARTIFACTS_ENV`, `DELIVERY_KEY_ENV`,
    and `DELIVERY_IDENTITY_ENV` from `os.environ if env is None else env`.

### 3. Sync `SASE_AGENT_NAME` in `publish_phase_env()` (`src/sase/axe/run_agent_exec_markers.py`)

- Add `_read_phase_agent_name(artifacts_dir: str) -> str | None` to read
  `Path(artifacts_dir) / "agent_meta.json"` and return stripped `name` when it is a
  non-empty string (`None` on missing/unreadable/malformed file or missing key).
- Extend
  `publish_phase_env(artifacts_dir: str, *, agent_name: str | None = None) -> None`:
  - Keep existing `SASE_ARTIFACTS_DIR` and `SASE_AGENT_TIMESTAMP` updates (leaving
    `SASE_AGENT_ROOT_TIMESTAMP` untouched).
  - Resolve `phase_agent_name = _read_phase_agent_name(artifacts_dir)`; if `None` and
    `isinstance(agent_name, str)` and `agent_name.strip()`, use `agent_name.strip()`.
  - If `phase_agent_name is not None`, set
    `os.environ["SASE_AGENT_NAME"] = phase_agent_name`.
  - Leave `SASE_AGENT_NAME` untouched when neither `agent_meta.json["name"]` nor
    `agent_name` is present (preserving standalone review runners such as
    `publish_review_agent_env()` and minimal unit tests).

### 4. Clear Stale Monitor Delivery Env & Pass Current Turn Name in `src/sase/axe/run_agent_exec.py`

- In `_run_execution_loop_bound()`:
  - Track `previous_artifacts_dir = state.current_artifacts_dir` before the
    `while True:` loop.
  - At the top of each iteration, when
    `state.current_artifacts_dir != previous_artifacts_dir`:
    - Call `clear_monitor_continuation_env()` (from
      `sase.monitor.continuation_delivery`) so Turn 1's monitor-delivery env never leaks
      into Turn 2+ (while in-process retries of Turn 1 leave
      `state.current_artifacts_dir` unchanged and preserve those env vars).
    - Update `previous_artifacts_dir = state.current_artifacts_dir`.
  - Pass
    `agent_name=(exec_turn_name(ctx, state) if state.current_role_suffix else ctx.agent_name)`
    to `_publish_phase_env(state.current_artifacts_dir, ...)` (using `exec_turn_name`
    from `sase.axe.run_agent_exec_names`).
  - Keep the pre-loop
    `if ctx.agent_name: os.environ["SASE_AGENT_NAME"] = ctx.agent_name` intact so
    pre-loop setup continues to see the launch name.

### 5. Add Regression Tests

1. **`tests/monitor/test_monitor_store.py`**:
   - Suffixed sibling caller (`sase-1yx.8.1.8.1.land--1`) with `artifacts_dir` pointing
     to in-process successor (`sase-1yx.8.1.8.1.land--code`,
     `agent_session="sase-1yx.8.1.8.1.land"`) resolves to the successor record instead
     of the predecessor.
   - Foreign-session sibling (`other--1` pinning `acme--code`), mismatched
     `agent_session` metadata (`name="acme--code"`, `agent_session="other"`), bare solo
     agent (`name="acme"`, `agent_session=None` with `caller="acme--1"`), monitor member
     (`acme--mon` with `caller="acme--1"`), gate turn (`acme--gate` with
     `caller="acme--1"`), and clan member (`research.6h.plan` with
     `agent_clan="research.6h"`, `caller="research.6h"`) are all rejected by
     `_pinned_caller_record()`.
2. **`tests/monitor/test_monitor_start_fast_path.py`**:
   - `resolve_caller_agent()` with `caller="sase-1yx.8.1.8.1.land--1"` and
     `artifacts_dir=code_dir` hits the direct-dir fast path with `scans.calls == []`.
   - End-to-end `stage_monitor()` from an in-process successor of a suffixed member
     (`SASE_AGENT_NAME="<session>--1"`, `SASE_ARTIFACTS_DIR=code_dir`) while the
     predecessor `<session>--1` directory already contains `.sase_handoff_staged.json`:
     succeeds with `scans.full_scans == []`, writes `.sase_handoff_staged.json` in
     `code_dir`, sets `record.lane == "<session>"` and
     `starter_agent == "<session>--code"`.
   - `resolve_creator()` (`sase.gate_turn._transaction_creator`) under the same env
     resolves `code_dir` with `target_name == "<session>--code"` and
     `durable_lane == "<session>"`.
3. **`tests/test_axe_run_agent_exec_phase_env.py`**:
   - `publish_phase_env()` sets `SASE_AGENT_NAME` from `agent_meta.json["name"]`, falls
     back to `agent_name=` when metadata omits `name`, and leaves `SASE_AGENT_NAME`
     untouched when neither is present.
   - `run_execution_loop()` preserves `SASE_AGENT_NAME` and monitor-continuation
     delivery env vars across an in-process retry of Turn 1, and updates
     `SASE_AGENT_NAME` while clearing all 4 `SASE_MONITOR_*` continuation delivery env
     vars upon transitioning to a new in-process successor directory.
4. **`tests/axe/test_session_member_successor_names.py`**:
   - In-process successor transition of a suffixed monitor follow-up (`<session>--1` ->
     `<session>--code`) inside `run_execution_loop()` with a real acknowledged monitor
     delivery record:
     - Turn 2 observes `SASE_AGENT_NAME == "<session>--code"` and
       `SASE_ARTIFACTS_DIR == <code_dir>`.
     - `adopt_ordinary_continuation_delivery()` returns `None` during Turn 2 (no
       `_ContinuationDeliveryFencedError`).
     - `resolve_caller_agent()` and `stage_monitor()` succeed during Turn 2 even though
       Turn 1's directory still holds `.sase_handoff_staged.json`.

## Verification

1. Run targeted pytest tests:
   ```bash
   .venv/bin/pytest \
     tests/monitor/test_monitor_store.py \
     tests/monitor/test_monitor_start_fast_path.py \
     tests/monitor/test_monitor_start_lane_pinning.py \
     tests/monitor/test_monitor_start_stage_adopt.py \
     tests/monitor/test_continuation_delivery_adoption.py \
     tests/gate_turn/test_creator_origin_retention.py \
     tests/tool/test_starter.py \
     tests/test_axe_run_agent_exec_phase_env.py \
     tests/axe/test_session_member_successor_names.py \
     tests/fakey/test_pipe_e2e.py
   ```
2. Run `just fix` and `just check` (per `decisions:check-full-is-explicit` and
   `sase/memory/lint_and_test.md`) and verify all lint, typecheck, symvision, and test
   checks pass cleanly.
