---
tier: tale
title: Let forced reuse discard a held, never-started staged monitor
goal:
  sase bead work -Y (and kill-and-edit) completes forced-reuse cleanup when a family
  holds a never-adopted staged monitor.
size: medium
decisions:
  starter_outside_plan:
    ask:
      Discard a held stage even when its dead starter is outside the forced-reuse
      cleanup?
    choices:
      refuse:
        Fail closed naming the starter; its held stage stays available to `sase agent
        readopt`
      discard:
        Discard the stage and the starter's staged record; reusing the member name is
        enough authority
    default: refuse
    why:
      bead work wipes starter and member together; refusing only limits rare
      single-member reuse
    answer: refuse
proposed_by: bbugyi200.athena.1pb
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 16:16:41
status: wip
---

# Let forced reuse discard a held, never-started staged monitor

## Problem

`sase bead work tailnet-3a.4.1 -Y` aborts before launching anything:

```
Error: forced reuse cleanup batch failed: agent names 'tailnet-3a.4.1.3--plan', 'tailnet-3a.4.1.3--mon', ... reported errors:
forced reuse cleanup failed: monitor 3t3gwb6mswfq has no confirmed proc owner; remaining cleanup targets: ...
```

Every retry fails the same way. The Agents-tab kill-and-edit path uses the same
`execute_wipe_plan()` barrier, so it fails too.

### Root cause (verified read-only against the real artifacts)

- The root turn `tailnet-3a.4.1.3--plan` ran `sase monitor start just install-venv`.
  That staged a monitor member `tailnet-3a.4.1.3--mon`, whose `agent_meta.json` has
  `monitor_id`/`proc_id` `3t3gwb6mswfq`, `monitor_state: "staged"`,
  `monitor_stage_held: true`, `pid: null` and `monitor_settled: false`. The member also
  has a `staged_monitor_launch.json`, but no `done.json`.
- The starter's commit finalizer failed (`stale_commit_declaration`). Under
  `decisions:handoffs-end-through-host-completion`, adoption is fail-closed: a failed
  finalizer holds the handoff instead of activating it. Held cleanup then set
  `monitor_stage_held`. The starter turn ended interrupted, and its runner pid is dead.
  No proc row was ever submitted for `3t3gwb6mswfq`, and the staged-owner index row is
  already gone. The starter directory still holds `.sase_handoff_staged.json` (kind
  `monitor`, naming that member and staged id).
- The Rust inactive-stage policy (`evaluate_inactive_staged_handoff`) reports
  `origin_outcome: unknown` and returns
  `pending_owner: true, settlement_eligible: false, reason: origin_not_failed`. So the
  automatic inactive-stage reconciler will never settle this stage. Only an explicit
  `sase agent readopt` could revive it.
- `_target()` in `src/sase/agent/names/_wipe_monitors.py` refuses this member twice. If
  there is no proc row, the meta has a `proc_id`, there is no `done.json`, and the
  member is not settled, it raises "has no confirmed proc owner". Past that, it raises
  "start is staged or held". Running `_target()` read-only over the whole tailnet-3a.4.1
  family confirms that this member is the only one that raises.
- The earlier failure on the same task
  (`cannot verify monitor proc … owns <starter dir>`, from sase-1zz.6.4) was fixed by
  `2a6841dc8c` (monitor starters are now excluded from monitor custody). That family has
  since been wiped successfully. This bug is the next layer: a held stage that never
  started.

Forced reuse is an explicit, user-confirmed destruction of a whole family, and that
includes the starter directory holding the staged record. A held stage that never
launched has no writer to stop. It is a resource to discard. The fix classifies such a
member explicitly, discards its stage under the same locks adoption uses, and then lets
the existing verification and removal run unchanged.

## Design

### 1. Classify "unstarted stage" members in `_target()`

In `src/sase/agent/names/_wipe_monitors.py`, add a field `unstarted_stage: bool = False`
to `MonitorTarget`, plus `starter_dir: Path | None = None`. Classify the member as an
unstarted stage **before** the "no confirmed proc owner" raise, only when **all** of
these hold:

- `proc is None` (no row for `monitor_id` in the snapshot or fresh read);
- there is no `done.json` and `meta["monitor_settled"]` is falsy;
- `meta["monitor_state"] == "staged"` (with or without `monitor_stage_held`), and the
  marker `record` is `None` or has `record.monitor_state == "staged"`;
- `meta.get("pid") is None` (no supervisor was ever started).

For such a member, return the target with `unstarted_stage=True` instead of raising
either error. Resolve `starter_dir` from `meta["monitor_starter_artifacts_dir"]`. If
that is missing, fall back to the `starter.artifacts_dir` block of the member's frozen
launch payload (`sase.monitor.staged_owner.launch_payload_path`).

Every other combination keeps today's errors verbatim. That includes staged or held
members **with** a proc row, a non-null pid, and members with a `proc_id` that are not
staged. The existing "staged" and "held" parametrizations in
`tests/test_agent_name_wipe_monitors.py` seed a proc row, so they must still fail
closed.

### 2. `stop_monitors()` does not stop unstarted stages

For `unstarted_stage` targets, skip `_stop()`/`_verify()` and append an observation with
`stop_status: "already_stopped"` and `was_live: False`. If `target.alive()` is
unexpectedly true, append an error observation instead. The observation wire shape sent
to `decide_force_reuse_stop_barrier` (sase_core_rs) does not change.

### 3. New `discard_unstarted_stages(targets, plan)` step

Add the step to `_wipe_monitors.py`. Call it from `execute_wipe_plan()` in
`src/sase/agent/names/_wipe_execute.py` after `_terminate_live_artifacts()` returns no
errors, and **before** `locks.enter_context(lock_monitor_lanes(monitors))`. The ordering
matters for two reasons:

- Live starter runners in the plan have already been stopped.
- `acquire_adoption_lock()` documents that the adoption (handoff) lock is the outermost
  staged lock and must be taken before any monitor-lane lock.

For each `unstarted_stage` target:

1. **Starter custody.** If `starter_dir` exists, it must be in `plan.artifact_dirs`
   (compare resolved paths). Otherwise, follow the `starter_outside_plan` decision:

   > [!decision] starter_outside_plan = refuse Raise a `ValueError` naming the member
   > and the starter agent; nothing is mutated.

   > [!decision] starter_outside_plan = discard Proceed with the same lock, re-check and
   > discard steps below. The starter directory survives without its staged record.
   - In every case, the starter must have no live runner: use the same rule as
     `_live_artifact_target()`, i.e. `is_process_alive(meta, path)` unless `done.json`
     exists. If it is alive, raise.
   - A missing starter directory means no adopter can exist, so proceed.

2. **Locks.** Use
   `with acquire_adoption_lock(starter_dir, blocking=False) as acquired:`, skipped when
   the starter is missing. If the lock is not acquired, raise "staged adoption of
   monitor X is in progress". Inside it, use `with lock_monitor_lanes({path: target}):`,
   which is sequential with the later batch lane lock, not nested.
3. **Fresh re-check under both locks.**
   - `get_proc(monitor_id)` with no snapshot must be `None`.
   - `_target(path, {monitor_id})` must still be an unstarted stage with the same
     `monitor_id` and `monitor_staged_id`.
   - `read_staged_handoff(starter_dir)` must be absent, or kind `monitor` with
     `payload.monitor_id == monitor_id` and `staged_id == meta["monitor_staged_id"]`.
   - Any mismatch raises "monitor X owner changed during forced reuse".
4. **Discard.** Call
   `cleanup_staged_monitor(str(path), held=False, starter_artifacts_dir=str(starter_dir) if starter_dir else None, handoff_lock_held=True)`.
   This uses the existing explicit-discard path:
   - it settles the reserved ToolRun as never run;
   - it clears the staged-owner index;
   - it rolls back and releases any prepared intent;
   - it removes the starter's staged record;
   - it marks the member `failed`, settled, and gives it a `done.json`.
5. **Re-target.** Set `targets[path] = _fresh(target)`. The result must now be a settled
   failed member, no longer an unstarted stage.

### 4. Locked discard support (prevents a self-deadlock)

`acquire_handoff_locks()` in `src/sase/agent/_staged_handoff_store.py` takes
`_HANDOFF_THREAD_LOCK`, which is a non-reentrant `threading.Lock`. Calling
`discard_staged_handoff()` while holding the adoption lock would therefore deadlock the
thread.

- In `_staged_handoff_store.py`, add `discard_staged_handoff_locked(root: Path)`: the
  unlink loop for the staged record, response and staging reservation. Have
  `discard_staged_handoff()` call it under its lock. Export it through
  `sase.agent.staged_handoff`.
- In `src/sase/monitor/start_stage_cleanup.py`, give `cleanup_staged_monitor()` a
  keyword-only `handoff_lock_held: bool = False` that selects the locked variant in the
  non-held branch. Callers that do not pass it are unaffected.
- In the same non-held (discard) branch, remove `monitor_stage_held` from the member
  meta after `teardown_failed_member()`. Use
  `update_meta_fields(..., remove_keys=("monitor_stage_held",))`. A discarded member is
  failed, not held. Without this, `_target()` re-reads it as held, and the TUI
  projection keeps showing held.
- Confirm that the other helpers this branch calls take no handoff or lane locks. A
  first read shows none in `rollback_prepared_completion`, `release_prepared_intent`,
  `finish_tool_run`, `clear_staged_owner_index` or `teardown_failed_member`.

### 5. Verification path after discard

- `_verify()` must accept the discarded member: proc `None`, and the marker record
  terminal and settled (or `done.json` `monitor_state` terminal).
  `_has_remaining_claim()` returns `False` because the pid is `None`. Confirm
  `read_monitor_marker()` projects `failed` and `settled` after teardown.
- `verify_monitors()` re-discovery must still succeed. `_target(path, set())` returns a
  non-`None` target for the discarded member, and its path is already in `targets`, so
  the key-set check holds.
- `_release_artifact_workspace()` stays skipped for monitor paths, exactly as today. The
  starter's workspace claim is released through its normal artifact path.

### 6. Error messages

When a staged member is refused, the error names the member agent name and the starter
agent, so the user knows what to resolve. The refusal cases are: starter outside the
plan, adoption busy, proc row appeared, live pid, or staged record mismatch. Keep the
identical-error batch collapse format from `2a6841dc8c`.

## Non-goals

- Do not change the Rust inactive-stage policy or the automatic reconciler. Interrupted
  origins stay recoverable through `sase agent readopt` everywhere except an explicit
  forced reuse.
- Do not address the `slow_launch_stage` timings in the same output (index_maintenance
  about 31s, force_reuse_cleanup about 50s). That is a separate performance concern.
- Do not run `sase bead work` or relaunch the tailnet epic. Do not run `just install`
  (`decisions:global-install-is-human-only`).
- Rust boundary (`decisions:rust-core-required`): forced-reuse monitor custody is
  already Python-owned in `_wipe_monitors.py`. sase_core_rs only validates the
  stop-barrier observations, and their wire shape stays the same. No sase-core change or
  `sase-core-revision.txt` move is needed. Porting custody into sase-core is out of
  scope.

## Tests

Add a new module, `tests/test_agent_name_wipe_staged_monitors.py`. Reuse
`tests/monitor/_fixtures.py`, `tests/monitor/_ghost_fixtures.py`, and the sandbox and
starter-helper pattern in `tests/test_agent_name_wipe_monitor_starters.py`. Write the
starter's staged record through the real staged-handoff store API, or a fixture already
used by `tests/monitor/test_monitor_start_stage_*.py`, so `validate_staged_handoff`
accepts it.

Base shape, mirroring the incident:

- Starter `acme--plan`: role `root`, suffix `--plan`, `DEAD_PID`, no `done.json`, and a
  monitor-kind staged record naming the member and staged id.
- Member `acme--mon`: `monitor_state: staged`, `monitor_stage_held: true`,
  `monitor_id`/`proc_id` set, `pid: null`, `monitor_starter_artifacts_dir` set, and a
  `staged_monitor_launch.json` with a starter block and a reserved `tool_run_id`.
- No proc row.
- `request_user_kill` is patched to fail if called.

Cases:

1. Starter and member both in the plan. `execute_wipe_plan()` reports no errors,
   `killed_processes == 0`, and both directories are removed. The staged record is gone,
   the staged-owner index is absent, and the reserved ToolRun is settled as not run (or
   untouched if it was already settled; settling must be idempotent).
2. Same, with only `monitor_state: staged` and no held flag.
3. Starter outside the plan but still present, under the default `refuse`. The batch is
   blocked with nothing mutated: the member is still staged and held, and the starter's
   staged record is intact. The error names `acme--plan`.
4. Adoption lock held elsewhere (simulate a busy non-blocking acquire). The batch is
   blocked with nothing mutated.
5. A proc row appears after discovery but before the discard (submit a row or patch the
   fresh read). The batch is blocked with nothing mutated.
6. Member `pid` is set and alive. The batch is still refused.
7. Starter directory already missing. The member is discarded and removed.
8. Staged record in the starter names a different `monitor_id` or `staged_id`. The batch
   is blocked.

Also add a unit test showing that
`cleanup_staged_monitor(..., held=False, handoff_lock_held=True)` completes while the
caller holds `acquire_adoption_lock()` on the starter, with no self-deadlock. Guard it
with a timeout or thread join.

These existing tests must pass unchanged:

- `tests/test_agent_name_wipe_monitors.py`, including the proc-backed "staged" and
  "held" cases;
- `tests/test_agent_name_wipe_monitor_starters.py`;
- `tests/monitor/test_monitor_stage_held_flag.py`;
- `tests/monitor/test_monitor_start_stage_cleanup.py`;
- the staged-handoff store tests.

## Docs

In `docs/reference/agents/agent-sessions.md`, section "Forced Session-Name Reuse",
extend the monitor paragraph with these points:

- A monitor start that was staged but never launched (for example, because its starter's
  finalizer failed and the handoff is held) is discarded together with its starter when
  both are part of the cleanup.
- Doing so gives up `sase agent readopt` for that stage.
- If the starter is outside the selected session or adoption is in progress, cleanup
  preserves the records.

Read the `docs_writing` reference memory first.

## Verification

- Run targeted pytest on the new and existing modules listed above.
- Follow the `lint_and_test` reference memory (read it before finishing), including
  `sase tool run check`.
- Do a read-only real-data spot check, only if the member directory still exists:
  `~/.sase/projects/gh_bbugyi200__tailnet/artifacts/ace-run/202612/20/20261220132215`.
  Using this checkout's code, call `_target(path, set(), read_proc_snapshot())` and
  confirm it returns an `unstarted_stage` target instead of raising. Never call
  `execute_wipe_plan()` or `discard_unstarted_stages()` on real data.
- For the user, after this lands: rerun `sase bead work tailnet-3a.4.1 -Y` to restart
  the remaining tailnet-3a.4.1 phases.
