---
tier: tale
title: Release session waits after a readopted monitor succeeds
goal:
  A successful readopted monitor with no follow-up due releases session waiters and lets
  the CLI report success while the failed starter keeps its original verdict.
size: medium
proposed_by: bbugyi200.athena.sase-21w
proposed_with: codex/gpt-6.3-astra
bead: sase-21w
create_time: 2026-12-21 08:19:38
status: wip
---

- **BEAD:**
  [sase-21w](https://github.com/sase-org/sase--beads/blob/main/pages/sase-21w/README.md)

# Release session waits after a readopted monitor succeeds

Fix sase-21w in one coordinated change to sase-core and sase. When the host recovers a
failed turn's staged monitor and that monitor finishes successfully with no successor
required, a wait on the session should succeed if all other work succeeded. Preserve the
original failure for anyone inspecting or waiting on the exact turn. This must work for
already recorded recoveries without another readoption, a marker rewrite, or a manual
release of waiters.

## Evidence and scope

On the planning checkout at `02541b8b7a`, the installed
`sase agent wait sase-21s.3 -j -t 3` returned exit 1 and `settled=failed`. The plan and
first monitor succeeded, turn `--1` failed during handoff, and `--mon-0` succeeded.
`sase monitor show qvdaxehx0rj2 -f json -l 1` confirmed the starter was `sase-21s.3--1`,
the monitor was settled and completed with exit 0, and next action, completion ref,
follow-up agent and outcome were null. The bead reports six dependent agents stuck for
over 13 hours.

Two paths need the same decision. Under `src/sase/core/wait_dependency_resolution/`,
`_index_entities.py` supersedes a failed agent via a parented monitor or gate only if a
successful launch has a present successor. Separately,
`src/sase/agent/wait_watch/_classify.py` aggregates the raw generation for
`sase agent wait` and any failed member wins. Changing the dependency index alone would
leave the CLI reproduction failing.

Keep existing launch, retry, gate, hijack and in-flight handling intact. The ordinary
two-monitor retry discrepancy is tracked separately in sase-21x. The TUI session and
clan rollup port in sase-1v3 is independent. Leave live agents, scheduler state, CI and
historical files untouched.

## Implementation

1. Start with a failing local regression using the four members above. Use the staged
   record and receipt shapes in `src/sase/monitor/start_stage_persist.py` and
   `adopt_monitor_detached_locked` in
   `src/sase/axe/run_agent_exec_staged_recovery_adopt.py`. The latter reuses the
   original monitor directory. `write_adopted_locked` replaces the held receipt with an
   adopted receipt containing `refs.staged_id`, `monitor_id` and `member_artifacts_dir`.
   Launch clears `monitor_stage_held`. Neither the old receipt nor a held flag survives
   as proof. A crash can also leave the original receipt absent. Do not infer recovery
   from a suffix, a green bead, error text, or the absence of a follow-up alone.

2. Follow `decisions:rust-core-required`. Use the sase_repo skill to open `sase-core`
   and read its AGENTS.md. Add a small pure decision with typed observations in
   `crates/sase_core/src/staged_handoff/`, reuse existing stage validation and receipt
   authorization, export it through the module facade and register and test a binding in
   `crates/sase_core_py/src/staged_handoff/`. Call it through `require_rust_binding` in
   `src/sase/core/staged_handoff.py`. Keep the policy in Rust and the file reads in a
   shared Python adapter.

   Require all of the following to exclude a starter from a session verdict.
   - A local agent turn has a real failed done marker. Its own staged monitor and
     adopted receipt match by stage ID and identify this exact monitor by ID and
     artifact directory. Match the parent timestamp, project and session within the
     selected generation. Reject conflicting starter or member identity. Compare
     canonical paths on both sides. Never follow a path supplied by a receipt to
     discover members.
   - Prove recovery after the failed turn using the existing record chronology. Compare
     parsed RFC3339 stage creation and adoption times with the starter's Unix
     `finished_at` so the stage predates the failure and adoption follows it. A normal
     adoption before a later starter failure cannot clear it. Use the saved stage
     response and its partial flag to distinguish a completed provider reply from a
     failed provider's recovery fallback. Missing, malformed or contradictory proof
     leaves the failure in place.
   - Require the actual terminal `monitored` marker, raw state `completed`, settled
     metadata and exit 0. Check that no next action or prepared completion is owed and
     no follow-up outcome, agent or error is present. Inspect the original fields, since
     `effective_done_outcome` maps a stopped monitor to success and the existing handoff
     helper drops unsuccessful launch names. Leave all existing successor paths in
     charge when a follow-up was requested or recorded.

   This respects `decisions:handoffs-end-through-host-completion` and
   `decisions:host-owned-completion`. The host still authorizes recovery. The read side
   only uses completed recovery evidence and never fabricates a launch, reruns a command
   or changes an individual verdict.

3. In sase, adapt both flat markers and nested scan records via
   `agent_session_turn_from_mapping`. Carry the necessary original facts in
   `ArtifactCandidate` from `_index.py` or an equivalent compact projection. At session
   query time pair only plausible failed starters and their local monitor children. Read
   the starter's evidence through the existing `sase.agent.staged_handoff` readers.
   Avoid new reads per scanned artifact, remote probes, and persistent caching of
   missing receipts. A refresh must see a receipt even if it arrived after the monitor's
   done marker.

   Use the shared result in `_agent_session_members_after_shell_handoffs` for both named
   and root-bound session queries. Keep the monitor effective, drop only the proven
   failed starter, and retain all unrelated blockers. Check the launched-monitor
   shortcut in
   `_index_candidate_queries.py:terminal_blocking_artifacts_for_session_root` so
   recovered roots do not produce stale alerts. In `classify_wait_target`, apply the
   same result only to the aggregate for `WaitTargetKind.AGENT_SESSION`. Keep the
   original member outcomes available in JSON for diagnosis. Preserve exact and pinned
   turn, workflow and clan semantics and existing generation selection. After reading
   `docs_writing.md`, explain the session versus exact-turn behavior briefly under
   handoff recovery in `docs/reference/agents/agent-sessions.md`.

## Verification and completion

- Cover the decision table and PyO3 round trip. Exercise a held or missing receipt
  replaced by successful detached adoption using `tests/test_staged_recovery_service.py`
  as a fixture guide. Simulate only the external launch. Confirm the historical receipt
  format suffices.
- Extend `tests/test_wait_dependency_failed_handoff_turn_supersession.py` or a focused
  sibling. Prove the named dependency resolves, the bound root settles successfully,
  terminal blockers clear and `run_wait_checks` writes `ready.json` for a waiting
  dependent. Test both a failed root and a failed non-root, disk and scan inputs, and a
  repeated query across late receipt publication. In the wait watcher and CLI tests
  exercise `handle_agents_wait` with a nested snapshot and assert session JSON succeeds
  with exit 0 while the starter stays failed on disk and an exact wait still fails.
- Test still-held and running monitors, failed, lost, timed-out and stopped terminals,
  nonzero exit, ordinary unrelated success, invalid or mismatched evidence, an
  outstanding or failed follow-up, another generation, and an independent failed member.
  None may make a blocked session succeed. Rerun existing monitor handoff, retry,
  live-receipt and turn-binding tests.
- In sase-core use `just fmt`, targeted `just test -p sase_core staged_handoff` and
  `just test -p sase_core_py staged_handoff`. In sase use `just test` for the focused
  Python suites with the rebuilt linked binding and run `just fix`. Run
  `sase tool run check` in both repositories per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`. Route long checks through sase_monitor with a
  continuation to inspect results. Where the incident is still available, compare the
  read-only wait result using the updated workspace CLI.
- Once verified, run `sase bead close sase-21w --note "<what you verified>"` with the
  actual results. Declare both repos through sase_final together. Host completion
  commits the linked repo first and updates `sase-core-revision.txt` to the pushed SHA
  before committing sase, as described in `docs/contribute/rust-backend.md`.
