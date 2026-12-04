---
tier: epic
title: Bound the ToolRun store WAL and stop refused monitor starts from failing sessions
goal: 'The ToolRun store''s WAL stays bounded, so cold opens no longer run a long
  WAL recovery that exceeds store busy budgets. `sase monitor start` joins survive
  brief store contention. A monitor refused during its starter''s turn no longer reports
  the whole session as failed.

  '
phases:
- id: wal_bound
  title: Keep the ToolRun store WAL bounded (sase-core)
  depends_on: []
  size: medium
  description: 'wal_bound: In sase-core, add a best-effort post-commit wal_checkpoint(TRUNCATE)
    above a 16 MiB threshold with its own short busy allowance, plus journal_size_limit,
    and test that sequential open-write-close keeps the WAL bounded.'
- id: monitor_join_budget
  title: Give monitor-start ToolRun join operations a real busy budget (sase)
  depends_on: []
  size: small
  description: 'monitor_join_budget: Pass a 2 s busy budget to the monitor start,
    adopt, and cleanup ToolRun join, reserve, activate, and release calls, and add
    safe-retry guidance to store-busy refusals.'
- id: refused_monitor_lane
  title: A monitor refused during its starter's turn does not fail the session (sase)
  depends_on: []
  size: medium
  description: 'refused_monitor_lane: Stop a settled monitor whose starter was still
    running or stopped later from acting as the session lane''s headline member, keeping
    its own Failed row in the roster.'
proposed_by: bbugyi200.athena.1jw
proposed_with: claude/opus
create_time: 2026-12-04 07:11:32
status: done
bead_id: sase-1wi
---

- **PROMPT:** [prompts/202612/tool_run_store_wal_bound.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/tool_run_store_wal_bound.md)
- **BEAD:** [sase-1wi](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wi/README.md)

# Bound the ToolRun store WAL and stop failed monitor starts from failing their session

## Why

Agent session `1js` shows as failed even though its work succeeded. Its code turn
(`1js--code`) finished `just check` (exit 0) and committed `68077930a6`. The failure
came from a side path:

1. `1js--code` ran `sase tool run check`. After the inline wait, the run (`2081416c…`)
   detached and kept running.
2. The agent ran `sase monitor start` to join that run. The staged-join reservation
   failed after 3.5 s with
   `could not reserve join for tool run … (tool run store is busy: timed out waiting to enable WAL journal mode: database is locked); no monitor started`.
3. The prepare-path teardown left a monitor member `1js--mon` in `FAILED`/`TESTED`
   state. That member is the newest member of the session. The session lane therefore
   shows `Failed`, and `sase agent show 1js` resolves to the monitor instead of the code
   turn.
4. `1js--code` worked around the failure by polling `sase tool show` until the check
   passed. Its turn then completed normally about four minutes after the "failed"
   monitor.

### Root cause: the ToolRun store's WAL never resets

Measurements taken on the live store:

- `~/.sase/tools/runs.sqlite` is 1.1 GB and `runs.sqlite-wal` is 826 MB.
- The WAL index header shows `mxFrame` ≈ 200.6K frames, rising from 200612 to 200660
  within about 30 s.
- `nBackfill` keeps returning to 0 while `aReadMark[1] = mxFrame`. That is the state
  SQLite leaves right after WAL-index recovery.

Since sase-core `6d11122e` ("bound SQLite store contention at the connection boundary"),
the store's connections set `SQLITE_FCNTL_PERSIST_WAL` and
`SQLITE_DBCONFIG_NO_CKPT_ON_CLOSE` (`configure_wal_persistence` in
`crates/sase_core/src/tool_run/store/connection.rs`). Every operation opens its own
connection and closes it again. When no other connection is open, the next opener does
three things:

- It truncates `-shm` and runs WAL recovery over the entire WAL. Recovery resets
  `nBackfill` to 0.
- It writes one transaction and appends frames to the WAL.
- The commit's auto-checkpoint backfills the whole WAL.

Because each connection starts right after recovery, no writer ever begins on a
fully-backfilled WAL. SQLite therefore never restarts the log, and the WAL only grows.

Costs measured on a copy of the live store:

- WAL recovery of the 826 MB WAL took **0.284 s** on an idle host with a warm page
  cache. That is already above `TOOL_RUN_DEFAULT_BUSY_TIMEOUT` (250 ms). During
  recovery, concurrent openers get `SQLITE_BUSY`.
- The first write after each recovery runs a PASSIVE auto-checkpoint over the entire
  WAL, which multiplies write volume.

The doc comment on `TOOL_RUN_DEFAULT_BUSY_TIMEOUT`
(`crates/sase_core/src/tool_run/wire.rs`) justifies 250 ms as "~100× the measured
recovery window". That measurement was taken while the WAL was still small, and it no
longer holds.

### Reproduced in isolation

Python `sqlite3` 3.53.1 (`setconfig(SQLITE_DBCONFIG_NO_CKPT_ON_CLOSE)`) ran 3,000
sequential cycles, each one open → one `INSERT` → close:

- Without truncation, the WAL grew linearly to 6,031 frames (24.9 MB), and every frame
  was already backfilled.
- With an opportunistic `PRAGMA wal_checkpoint(TRUNCATE)` whenever the `-wal` file
  exceeded 4 MB, the WAL stayed at or below 2.8 MB for the same workload.

### Contributing factors in sase

- `sase monitor start` runs its ToolRun join operations without passing a busy budget.
  This covers `tool_run_reserve_staged_join` in `src/sase/monitor/start_prepare.py`, and
  the join, activate, and release calls in `start_launch.py`,
  `_start_stage_adopt_flow.py`, and `start_stage_cleanup.py`. They all run at the 250 ms
  core default. Each is a one-shot, agent-visible, fail-closed step, so a short busy
  spike aborts the monitor. The comparable `sase.tool.admission` path already uses 2,000
  ms.
- When the prepare step refuses a monitor, the failed member stays in the session as its
  final member. It paints the session `Failed` even though its starter turn received the
  error synchronously, kept running, and finished later. The lane's real state is the
  starter's.

## Governing decisions

- `decisions:rust-core-required`: store connection and WAL behavior is shared backend
  logic and is fixed in sase-core, not worked around in Python.
- `decisions:explicit-handoff-fails-closed`: a monitor's own ToolRun _reservation_ stays
  fail-open. _Joining_ an existing run cannot fall back to anything, so it stays
  fail-closed. This epic widens its busy budget and does not change that semantics.
- `decisions:global-install-is-human-only`: the running fleet only picks up the core fix
  after the editable sase-core rebuild. An agent proposes that rebuild through
  `/sase_gate` and does not run it.

## Phases

All three phases are independent and can run in parallel.

### Phase `wal_bound`: keep the ToolRun store WAL bounded (sase-core)

- **Repo:** linked `sase-core` (open it with `/sase_repo`).
- **Files:** `crates/sase_core/src/tool_run/store/connection.rs`,
  `crates/sase_core/src/tool_run/wire.rs`, and new tests under
  `crates/sase_core/src/tool_run/store/tests/`.

Keep the persist-WAL and no-checkpoint-on-close settings; they exist so that the
last-close checkpoint does not busy a concurrent read-only `show`. Add write-side WAL
maintenance:

1. **Post-commit truncation.** Run it in `with_write_store` after `operation` returns
   `Ok`, on the same `BusyConnection`:
   - Stat `<store>-wal`. If it is larger than a new constant
     `TOOL_RUN_WAL_TRUNCATE_THRESHOLD_BYTES` (16 MiB), run
     `PRAGMA wal_checkpoint(TRUNCATE)`.
   - Bound the checkpoint with its own short allowance, about 25 ms, capped by whatever
     operation budget remains. Do this by resetting the connection's boxed busy-handler
     deadline before the pragma. While a TRUNCATE checkpoint waits for readers it holds
     the WAL writer lock, so an unbounded wait would stall other writers.
   - The maintenance is best effort. A busy or failed checkpoint, or an `Ok` row whose
     busy flag is 1, is ignored. It must never change the operation's result or trigger
     a retry, because the operation has already committed.
   - Use frame size `page_size + 24` when reasoning about the threshold. A plain
     file-size check is sufficient because truncation brings the file back to zero.
2. **Cap the WAL file's high-water mark.** Set `PRAGMA journal_size_limit` to the same
   threshold on write connections, so ordinary WAL restarts also shrink the file.
3. **Update the doc comment** on `TOOL_RUN_DEFAULT_BUSY_TIMEOUT`. Record that recovery
   time scales with WAL length (about 0.34 ms/MB measured: 0.284 s for 826 MB), that the
   250 ms budget assumes the bounded WAL this phase adds, and why the store truncates.
4. **Tests**, all deterministic and using no wall-clock sleeps beyond the existing
   contention-test patterns:
   - **Regression.** Run many sequential write operations with no other connection held
     open, for example repeated `begin` calls through the public store API. The `-wal`
     file must stay at or below the threshold plus one operation's frames. Make the
     threshold injectable for tests (for example, an internal
     `with_write_store_inner(…, wal_limit)`) so the test runs fast. Before this change,
     the same loop grows without bound.
   - **Never fails or stalls the operation.** Keep a reader connection's read
     transaction open, which blocks TRUNCATE. A write still succeeds, its elapsed time
     stays within the allowance plus slack, and the WAL is not truncated. After the
     reader ends, the next write truncates it.
   - **Pre-existing oversized WAL.** Build a WAL far above the threshold, for example
     with auto-checkpoint disabled in a raw connection. One store write operation then
     leaves the `-wal` at or below the threshold.
   - **Concurrent read during truncation.** A read-only `show` that runs concurrently
     with a truncating write still succeeds within its budget. Mirror
     `tests/contention.rs`.
   - Existing `tests/contention.rs`, `wal_mode_probe_consumes_conversion_budget`, and
     the `sase_core_py` timeout tests must still pass.
5. Gate with `sase tool run check` in sase-core, which runs the full `just check`.
6. There is no binding or wire change, so sase's `sase-core-revision.txt` pin does not
   move. In your final reply, note that the live 826 MB WAL is truncated automatically
   by the first store write after the editable core is rebuilt. The first such write
   pays a one-time full backfill. Propose that rebuild through `/sase_gate`.

**Non-goals:**

- The footprint store uses the same persist-WAL pattern, but its WAL is healthy (417
  live frames), because fold runs several transactions per connection. Leave it
  unchanged.
- No change to retention day policy.

### Phase `monitor_join_budget`: give monitor-start join operations a real busy budget (sase)

- **Repo:** this sase repo.
- **Files:** `src/sase/monitor/start_prepare.py`, `src/sase/monitor/start_launch.py`,
  `src/sase/monitor/_start_stage_adopt_flow.py`,
  `src/sase/monitor/start_stage_cleanup.py`, and their tests.

1. Add one shared constant in the monitor package, for example
   `MONITOR_TOOL_RUN_BUSY_TIMEOUT_MS = 2_000`. Its comment cites
   `sase.tool.admission._BUSY_TIMEOUT_MS` as the precedent, and explains that these
   operations are one-shot, fail-closed, and agent-visible.
2. Pass `busy_timeout_ms=MONITOR_TOOL_RUN_BUSY_TIMEOUT_MS` to every synchronous ToolRun
   lifecycle call on the monitor start, adopt, and cleanup paths:
   - `tool_run_reserve_staged_join`
   - `tool_run_join`
   - `tool_run_release_join`
   - `tool_run_activate_staged_join`
   - both `tool_run_release_staged_join` call sites

   Leave `maybe_reserve_monitor_tool_run` alone. Its reservation is fail-open by
   decision and already falls back to wrapped execution.

3. When a join or reserve failure's message starts with `tool run store is busy`, add
   one line to the `MonitorError` text. It says the store was transiently contended,
   that no monitor started, and that rerunning the same `sase monitor start …` command
   is safe. The `1js--code` agent instead fell back to hand-polling for about three
   minutes. Keep the existing `(sase tool show <id>)` pointer.
4. **Tests:**
   - Monkeypatch the `sase.core.tool_run` adapters and assert that each call site passes
     the budget.
   - Assert that a raised busy error produces the retry guidance and still reports
     `no monitor started`, with the member torn down as today.
5. Read the `lint_and_test` reference memory, then gate with `sase tool run check`.

### Phase `refused_monitor_lane`: a monitor refused during its starter's turn does not fail the session (sase)

- **Repo:** this sase repo.
- **Files:** `src/sase/ace/tui/models/_agent_session_lanes.py`,
  `_agent_session_turns.py`, `_agent_session_status.py`, and the CLI session-name
  resolution if it follows the same newest-member rule. Read the `tui` reference memory
  first.

Rule: **a settled monitor member does not become a sequential session lane's final
(headline) member when its starter member was still running at the monitor's stop time,
or stopped later.** That combination only occurs when `sase monitor start` refused
synchronously inside the starter's turn and the starter received the error. In that case
the starter's state is the lane's real state.

- Identify the starter through the monitor row's `parent_timestamp`, which matches the
  starter member's timestamp (for `1js--mon` it is `20261204060201`). Compare the
  existing `Agent.stop_time` values. A starter with no `stop_time` that is still running
  counts as "later".
- Staged monitors adopted after their starter's turn ended stop after the starter, so
  they keep today's behavior. That includes ones whose adoption or launch fails: those
  remain real, actionable `Failed` lane states.
- The demoted monitor row stays visible in the SESSION TURNS roster with its own
  `Failed` bucket, so the diagnostics stay. The only change is that it no longer drives
  the session's effective bucket or headline status mirroring.
- Implement the rule once as a pure helper next to
  `agent_session_member_status_buckets`, for example a function that picks the lane's
  headline index. Use it from every place that currently treats the last member as the
  final member, including `concrete_agent_statuses` and the status mirroring in
  `_agent_status_apply.py`.
- If `sase agent show <session>` or `sase agent list` picks the session representative
  by newest-started member in Python, apply the same helper there.
- If the needed timestamps are not available on those rows without an agent-scan wire
  change in sase-core, do not widen this phase. Record a `PROPOSED FOLLOW-UP:` note
  instead.

**Tests**, as pure model tests:

- Session with a code member (Done, stopped at T2) and a monitor member (Failed, stopped
  at T1 < T2, `parent_timestamp` = the code member's timestamp): the session bucket is
  `Done`, and the monitor row's own bucket is still `Failed`.
- Same session while the code member is still running: the session bucket is `Running`.
- A monitor that failed after its starter stopped: the session is still `Failed`
  (regression guard).
- Ordinary plan → code → monitor chains: unchanged.

Gate with `sase tool run check`.

## Verification for the whole epic

- After `wal_bound` lands and the editable core is rebuilt:
  - `ls -la ~/.sase/tools/runs.sqlite-wal` stays at or below about 16 MiB once a write
    has happened.
  - A cold read-only open of the store completes in single-digit milliseconds, instead
    of the 284 ms measured today.
- A repeat of the `1js` sequence (detached `sase tool run check`, then
  `sase monitor start` joining it):
  - It joins successfully.
  - If it is forced to fail during prepare, the session keeps the starter's status, and
    the error names a safe retry.
