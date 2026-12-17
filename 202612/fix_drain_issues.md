---
tier: tale
title: Fix agent wait displays and show provider drain progress
goal:
  Make agent show agree with list on live status and blockers, and show timed restarts
  and confirmed replacement state in Procs while preserving one JSON result.
size: medium
proposed_by: bbugyi200.athena.1nk
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-17 07:46:49
status: wip
---

# Show why an agent is waiting and where a provider drain spends time

## Incident and scope

Bob task `sase.md#^fix-drain-issues` points to “Athena moved sase-1yx.10 from Claude to
Codex” (17 December 2026). Drain Proc `3s63w4nzgn7e` moved all five agents successfully.
Roughly 14 of its 18 minutes fell between saving recovery and submitting replacements.
The evidence cannot apportion that time between stopping runners, releasing names and
launching. Measure those operations separately. Keep selection, routing, order, limits,
dependency and capacity rules, disable behavior and recovery unchanged. Leave the live
agents and Bob notes alone.

At `a83f10217f`, the two views disagreed for the same PIDs. `sase agent show` printed
`RUNNING` while `sase agent list -j` printed `WAITING`. The later `sase-1yx.10` had
`sase-1yx.8` in both `waiting_for` and `wait_for_beads`. The later `sase-1yx.8` had only
`wait_for_beads = ["sase-1yx.6"]`. Those same-name runs came from a separate launch. The
original fourth replacement took about 74 seconds after submission to publish its wait,
by which time the fifth move was underway. A one-time name lookup can miss or
misattribute it.

## Use the list view's live state

1. Keep `find_named_agent` in `src/sase/agents/cli_show.py` as the identity authority,
   including workflow aliases and dismissed archives. Replace the unfinished branch's
   unconditional `RUNNING` with the matching live `AgentListEntry` from
   `integrations/agent_list_entries.py`. Match the exact artifact directory, never just
   the supplied name. Preserve completed outcome and hijack/recovery rendering,
   missing-name exit 2, prompt, model, project, autonomy, commit expectation and tail
   details.
2. Factor a small reusable entry lookup for show and drain observations. Reuse the
   existing running record adapter, list entry builder and wait projection. For exact
   reads use the Rust-backed `scan_agent_artifact_dirs` with only the requested
   directories. Where slot context matters, use the contextualized
   `agent_list_entries()` view once per batch. A one-row snapshot cannot rank a global
   queue. Preserve the list's starting, question, plan and monitor statuses too. If a
   row vanishes, check for completion in that directory, otherwise show state
   unavailable. Avoid broad archive walks and subprocess calls to the CLI.
3. Share a small presentation helper between the detail panel and drain text. Show
   current `WAITING` targets from `entry.wait`, including agent, bead, hood, epic and
   time waits when present. Group identical targets once in compact text and preserve
   their types in detail. For `QUEUED` show available rank, hold owner or capacity
   blocker. After release suppress stale dependency text even if metadata still contains
   the authored wait. Leave list JSON intact. Use the existing display names and status
   styling.

## Measure every attempted restart

- In `agent/_drain_execute.py` enumerate the actual `plan.moves` from 1 through
  `len(plan.moves)`, excluding skips. Keep one sequential restart per move. Add an
  optional structured observer alongside the existing three-argument `ProgressFn`.
  Preserve that callback and standalone restart and auto-restart behavior. Keep Rich and
  Proc writes outside the restart engine.
- In `agent/_restart_execute.py` bracket `prepare_recovery`, kill or dismiss,
  `apply_force_reuse_launch` and the launch block with explicit start and finish events.
  Measure with an injectable monotonic clock at the call boundaries. Recovery currently
  emits only on warning, and rename warnings can follow successful name release. Parsing
  the old progress text would lose both facts. Record integer milliseconds and success,
  warning or failure for each attempted step, including early returns. Preserve
  recovery-before-stop, inline recovery on save failure, rename details and ordered
  `kill_failed`, `wipe_failed`, `partial` and `ok` results. Continue after failed moves.
- Keep per-move measurements and post-launch observations on the drain outcome, aligned
  by move index. Add optional `steps` and `observation` fields to each executed result
  in `agents/_drain_render.py`. Include step names, durations, outcomes and a compact
  readable observation summary alongside the observed provider, status and blocker data.
  Keep all existing v1 fields and counts. The final result should explain delays even
  after Procs has advanced.

## Report progress while the drain runs

Both `ace/tui/actions/agent_durable.py` and `llm_provider/usage_limit_disable.py` submit
`agent.drain` with `--yes --json`. The supervisor merges stderr into stdout. Keep one
final JSON object in stdout, the combined log and the typed operation's payload. Send no
progress to either stream in JSON mode.

- In `ops/commands/agent.py` connect `agents/cli_drain.py` to a best-effort
  `sase.procs.store.update_proc(proc_id, phase=...)` sink only for the current
  `AGENT_DRAIN` operation with a valid supervisor Proc ID. Cover manual hard disable and
  usage-limit requests, which use different payload flags. `proc_observer.py` already
  tracks phase changes and `procs_pane_render.py` displays them in the row and header.
  No new TUI polling or log format.
- Identify trigger settlement when applicable, planning, then the current position,
  presented name, step and elapsed time. Carry completed step durations forward so rapid
  transitions remain legible. Use the same event data for human CLI progress. Keep
  updates short, single-line and free of prompts and raw errors. Coalesce repeated ticks
  since each phase update rewrites the store. Finish with a summary or clear the working
  phase on every exit. Preserve automatic no-op handling, exit codes, toasts and the
  single usage-limit notification.
- On successful submission track the returned `launched_artifacts_dir` and
  `launched_pid`, honoring `renamed_to`. Show submission pending confirmation first. Use
  one drain-scoped observer to batch exact reads of pending launches every few seconds
  while the serial loop continues. Use absolute paths because launch temporarily changes
  the process working directory. Keep checking past `STARTING`. Accept only matching
  runner evidence. Use the observed `llm_provider` for routing and the shared status and
  wait data for state. A planned route or a PID alone proves neither a wait nor model
  invocation. A waiter can have no `exec_llm_provider`.
- Keep the latest confirmation visible alongside the current move. For the incident,
  show `4/5 · .10 relaunched on Codex · waiting for .8` with the shared `sase-1yx`
  prefix in context. Use full names where ambiguous. Preserve each first confirmed
  observation in its result, including early completion when observed. Record time to
  observation separately from launch time. Do a final bounded sweep with at most two
  seconds of grace for the whole batch. Leave missing, malformed, mismatched or late
  evidence explicitly unconfirmed. Never wait for dependency release, admission or
  provider work. Shut down observation before final output, also on exceptions. Read or
  progress-write failures and later child failures cannot change move success.

## Verification and documentation

- In an isolated SASE home, exercise real list JSON and captured show output against the
  same sharded runs before and after marker removal and run start. Reproduce both cases
  above. Cover a queue or hold between wait and run, retained metadata, missing data,
  same-name directories, done and hijacked rows. Check the displayed blocker separately
  from the raw prompt.
- Extend `tests/test_agent_restart_execute.py`, `test_agent_provider_drain_execute.py`
  and `test_agent_drain_cli.py` with fake time and controlled operations. Assert start
  visibility before a slow call returns, distinct durations, warning and failure paths,
  no timings for skipped work and stable ordering. Simulate the fourth move confirming
  during the fifth, a different PID reusing a name, an unconfirmed last move and a
  failed observer. Verify bounded shutdown without real sleeps.
- In `tests/main/test_ops_commands_agent_drain.py` exercise both automatic sources,
  direct JSON and unrelated Proc contexts. Verify phase-only changes reach the existing
  Procs row/header. Extend the isolated `tests/fakey/test_provider_drain_e2e.py` drill
  to parse the entire combined log with one JSON decode and compare it to the typed
  result payload. Keep success, partial failure, dry-run, refusal, no-op and
  notification coverage. Never drain a real provider for testing.
- Document live phase versus retained timings and launch versus observed state in
  `docs/reference/providers/usage.md` and the automatic drain section of
  `docs/reference/tui/launch-control.md`. Explain show/list parity beside the queue
  description in `docs/reference/agents/agent-sessions.md`.
- Follow `decisions:rust-core-required` by using existing Rust scans, identity, capacity
  and Proc store bindings. This work is Python I/O and presentation. Respect
  `decisions:hold-pull-fail-open` and `decisions:project-labels-never-keys`. Run focused
  tests, `just fix`, applicable targeted Procs screenshots per `tui_screenshot.md`, then
  `sase tool run check` per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`.
