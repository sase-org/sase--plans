---
tier: epic
title: Preserve current decisions and worker evidence after plan approval
goal: Retire answered approvals on reliable evidence while preserving real questions
  and reporting only verified work.
phases:
- id: evidence
  title: Validate gate snapshots and distinguish monitor startup from owner evidence
  size: medium
  depends_on: []
  description: 'evidence: fix the reproduced verdict errors in sase-core and test
    the Rust and PyO3 paths.'
- id: harvest
  title: Respect session evidence and preserve current child questions in Bob
  size: medium
  depends_on: []
  description: 'harvest: correct plan and enforced direct mapping, including fallback
    IDs, first graph observations and gaps after child activity. Add isolated regression
    tests and correct the dispatch guide.'
- id: binding
  title: Advance the host pin and replay the corrected verdicts through the real index
  size: small
  depends_on:
  - evidence
  description: 'binding: pin a revision containing the Rust repair and exercise the
    compiled lookup with real flat records.'
- id: replay
  title: Prove the repaired transitions with persisted Bob notes
  size: medium
  depends_on:
  - harvest
  - binding
  description: 'replay: close the remaining coverage gaps in the source-backed Bob
    plan tests and rerun plan, gateway and grant replays with the repaired binding.'
proposed_by: bbugyi200.athena.sase-21g.land
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-21g
create_time: 2026-12-19 13:44:34
status: done
bead_id: sase-21g.4
---

- **PROMPT:** [prompts/202612/repair_approval_observations.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/repair_approval_observations.md)
- **PARENT:** [202612/fix_needs_review_after_plan_approval.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_needs_review_after_plan_approval.md)
- **BEAD:** [sase-21g.4](https://github.com/sase-org/sase--beads/blob/main/pages/sase-21g/sase-21g.4.md)

# Preserve current decisions and worker evidence after plan approval

## Scope

The landing audit of `sase-21g` found these gaps on SASE `58138de7af`, `sase-core`
`76866ad8` and `sase-bob` `8f0f5f2`. Build on core `98356c9e`, host `8d1bda49e1` and Bob
`e58116d`. The existing host tests passed (31) and Bob reported 1,210 passes and 73
skips. Add failing replays for the gaps below before changing the corresponding logic.
Keep the public fields, gate execution, grant admission, launch authority and polling
cadence. The parent decisions are final.

- **Queued** covers the gap after an answer until execution is verified. A wait alone
  cannot prove launch or completion. Keep the existing Running display for an open epic
  with every phase done and a waiting lander.
- **Declined** with reason `plan committed without coder` quietly settles a proven
  commit-only tale. A closed-done parent with a return still needs settled host evidence
  before Review.

Use `/sase_repo` to open the required checkouts. Shared classification belongs in Rust
per `decisions:rust-core-required`. A separate host phase needs the committed core
revision to update the CI pin. Bob can fix its mapping against the unchanged verdict
contract in parallel. Integration tests need both. Follow
`decisions:single-turn-agents`, `decisions:gates-never-block`,
`decisions:host-owned-completion` and `decisions:handoffs-end-through-host-completion`.
Harvest only observes. Keep tests in disposable projects, indexes, homes, ledgers and
vaults. Leave global installs and live data alone per
`decisions:global-install-is-human-only`. After focused tests run `sase tool run check`
in each changed root per `decisions:guarded-recipes` and
`decisions:check-full-is-explicit`.

## Evidence

Work in `sase-core`, primarily `crates/sase_core/src/agent_scan/host_completion.rs`.
Reproduce with the existing gate fixtures and injectable liveness probes. Add coverage
beside `host_completion_gate_tests.rs` and in the PyO3 agent scan tests.

1. `classify_monitor_without_done` currently uses the absence of `monitor_pgid` and
   `monitor_supervisor_identity` as a substitute for the absence of a PID. SASE's
   `monitor/member.py` initializes `pid` to null and `_start_stage_adopt_proc.py` writes
   it independently of optional identity. For a running monitor with neither optional
   field, a live PID with a matching project claim and a dead PID both returned
   `unknown, waiting=true`. Consult the actual owner evidence. Preserve the existing
   running marker and explicit wait paths and use `verified_owner_is_live` for a claimed
   process. A dead or mismatched owner without an explicit wait must stay unknown
   without a fresh queue signal. Keep genuine pre-PID startup and unheld staged launches
   waiting. Retain held, prepared, terminal mid-write and ordinary worker safeguards.
2. Resolve the same gate member across metadata and done before publishing an ID or
   terminal verdict. Checking the outer turn kind and ID alone misses conflicting gate
   kinds, answers and states. With matching IDs, pending meta plus an answered done
   marker republished the spent notification. Lost meta plus an answered marker reported
   failure. Plan meta and custom done could prove rejection. Return unknown without
   waiting or pending fields for contradictions. Allow missing fields, the real
   settling-to-terminal write order in `gate_turn/_settlement_publish.py`, and later
   metadata updates to follow-up disposition or a plan failure projection. Retain
   recoverable execution failures and stateless legacy behavior.
3. Validate selections as whole sets from the same member. The current string filter
   turns `["reject", null]` into rejection and `["commit", 42]` with `PLAN COMMITTED`
   into commit-only. Distinguish absent evidence from invalid data, reject conflicts
   across sources and avoid subset matches. Scope plan labels to plan kinds. A custom
   answered gate with label `PLAN FAILED` and no handoff failure currently returns
   `followup_failed`. An epic cannot prove a commit-only tale. Keep both orders of
   approve plus commit, feedback, rejection, legitimate failure labels, suppression,
   actual launch receipts and recovery. Exercise pending-field clearing on every
   non-human verdict.

## Harvest

In `sase-bob/src/bob_sase/harvest.py` reproduce these tick sequences with
`tests/test_harvest.py`'s Harness, clock, fake vault and host lookups. Assert the note,
ledger, progress, notification ID and timestamp at each boundary. Cover gateway
publishing on and off, plan requests and enforced direct requests.

1. In both `_map_plan` and `_map_enforced`, a current `unknown / gate_answered` plus an
   older named live record produced Running and renewed `observed_at` on every tick.
   Give the session priority. Queue the answer once, clear reason and old ID, and wait
   for new evidence. Keep the active write free of terminal facts. A recycled attached
   name with a different run and bead also renewed the old approval via `_harvest_one`
   and `_write_checking`. Leave the old observation untouched on a mismatch. In the
   recycled-name test seed an initial timestamp and compare it after advancing the
   clock. Checking for a nonempty timestamp alone misses the unwanted write. Preserve
   privacy, duplicate and launch-proof checks and the existing repair for a proven stale
   grant hold.
2. With no session match, a current named question without an ID reused
   `request.gate_notification_id` from the spent launch gate. Use an explicit empty set
   of worker notification IDs on marker fallback through `_write_plan_note`. Keep
   genuine launch-gate publishing intact. A question on the same unfinished member
   should say `waiting` even if an older host omitted the kind. Preserve the plan
   fallback when the kind is genuinely unknown. Never let an older marker override a
   different current turn. Cover a plan gate on an enforced direct request with the
   explicit host kind. Use the plan approval reason while retaining direct mode until a
   validated child exists. Keep ordinary direct questions labeled `waiting`.
3. In the child branch distinguish the first graph observation from a temporary gap
   after proven child activity. A previous Running planner followed by a new child with
   one ready phase and no workers stayed Running without progress, even with parent
   `failed / followup_failed`. Show Queued with `Epic · 0/1` on normal startup and
   Failed with progress on a confirmed launch failure before child execution takes over.
   A wait by itself is no proof of execution. Preserve the existing precedence of
   current child gates, verified activity, the all-done lander exception and child
   failures. Keep the `sase-20w` no-heartbeat behavior on a gap after verified child
   activity.
4. An open phase question followed by a missing lookup erased its ID and switched to
   Queued. The same happened after a closed child's land question followed by bare
   unknown. Retain a known child question through absence or inconclusive reads without
   refreshing its timestamp. A real answer, current replacement gate, recorded wait for
   that worker or other superseding evidence must still take effect. Distinguish this
   from the first visible child superseding a parent approval, including a child first
   seen closed. Use existing request progress and worker facts where sufficient. If
   needed, persist minimal per-generation child or question identity across restart.
   Keep the unique notification rule across concurrent workers.
5. Retain the guarded direct-to-plan transition for a validated matching child,
   including after parent closure. Test ordinary direct delivery, disabled plan support,
   invalid trees and older hosts. Preserve the request and worker binding. Prove
   terminal write retries across ledger reopen, including an interruption after Bob
   writes and before transition, stale generation refusal, one failure alert, no
   duplicate launch and no false Review. Keep intentional no-note, drop and writer
   protections. Correct the legacy table in `docs/dispatch.md` where it now says
   unenforced waits are Queued. Document the enforced behavior and observation gaps.

## Binding

Use `just ratchet-core-revision` as needed to advance `sase-core-revision.txt` after the
evidence phase. Check ancestry of the previous pin, `2ac03224`, `98356c9e` and the
repair. Keep any newer covering pin. Rebuild the local binding and leave release
versions alone. Extend `tests/test_host_completion_gates.py` using
`tests/_host_completion_real.py` with disposable flat metadata, real claims and separate
gate and notification IDs. Exercise the conflicting and malformed cases above, the
actual done-marker shape with `status_label`, and the no-PID, dead, wrong-claim and
verified monitor cases without `running.json`. Prove an ordinary pending gate still
exposes its identity and a later legitimate settlement clears it. Run both
host-completion test modules, retaining old-payload, history and live-coder coverage.

## Replay

Work in `sase-bob` with the corrected host and core. Follow `tests/e2e/README.md` and
use the absolute debug Bob, source Python and Rust, gateway binary and built plugin
fixtures. Keep the optional research provider installed for the normal suite. Its
absence is tracked separately in `sase-20u`.

- In `tests/e2e/real_sase_plans.py` and its driver remove the ledger reason fallback in
  `_note_snapshot`. Assert persisted values through `bob agents show` and note
  frontmatter as needed. Verify actual detached tale settlement captures exactly one
  coder launch at the intercepted spawn boundary. Exercise the live-creator suppressed
  tale separately, then feedback, replanning and a fresh approval. Poll before a
  successor is visible.
- Exercise an indexed monitor with real `monitor_id`, `monitor_state` and `monitored`
  done data. The current placeholder only writes a generic wait. Cover the graph
  appearing after Running, a failed launch with no worker, a queued coder, live project
  claims without synthetic running markers, and a phase question surviving an
  inconclusive poll before its answer. Keep rejection from the real settled gate and the
  distinct gateway question.
- Run the harvest, grant and adapter suites including
  `test_real_bindings_approved_plan_incident_replay`, then
  `just e2e tests/e2e/test_real_sase_plans.py` and
  `just e2e tests/e2e/test_real_sase_gateway.py`. Record tested revisions, passes and
  any skips separately. Verify old approval removal on the first reliable observation,
  no fresh timestamps on inconclusive polls, and Review only with settled finalizers, a
  closed-done parent and its return.
