---
tier: tale
title: Preserve the right worker's question across Bob harvests
goal:
  Keep current questions through gaps, retire superseded ones, and finish the landings
  of sase-21g.4 and sase-21g.
size: medium
proposed_by: bbugyi200.athena.sase-21g.4.land
proposed_with: codex/gpt-6.3-astra
bead: sase-21g.4
status: done
---

- **PARENT:**
  [202612/repair_approval_observations.md](https://github.com/sase-org/sase--plans/blob/main/202612/repair_approval_observations.md)
- **BEAD:**
  [sase-21g.4](https://github.com/sase-org/sase--beads/blob/main/pages/sase-21g/sase-21g.4.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-21g.4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.4.land.md)
- **COMMITS:**
  - [7072cfc](https://github.com/bobs-org/sase-bob/commit/7072cfc6acbb49535b182dc98f36db8dbf20feb7)
    — fix(bob-harvest): preserve worker questions across gaps with v9 retention

# Preserve the right worker's question across Bob harvests

Finish the landing of `sase-21g.4` and then its parent `sase-21g` in this coding turn.
The remaining work is in `sase-bob`. Use `/sase_repo` for linked checkouts. Read the two
epic beads and their plans with audited reads. The reviewer selected Queued after
approval until verified live work, and quiet Declined with reason
`plan committed without coder` for a proven commit-only tale. Keep both choices.

The landing audit verified SASE `981597b3f1` with core pin `b8e25f7b` and Bob `d22efce`.
The 34 compiled host tests and 300 Bob harvest, grant, adapter and gateway tests pass.
Bob's source-backed check passed 1,272 tests with 77 skips (run
`9b66ee30d2f22949c1892defb6913310`). The cases below still fail in
`tests/test_harvest.py`'s `Harness`. Leave shared host classification in Rust per
`decisions:rust-core-required`. This change concerns how Bob remembers the observations
it received. Harvest must remain an observer under `decisions:single-turn-agents`,
`decisions:gates-never-block`, `decisions:host-owned-completion` and
`decisions:handoffs-end-through-host-completion`. Keep polling, launch authority, gate
execution and return requirements unchanged.

## Reproduce the misses and repair the mapping

Add failing tests first. Use `h.to_launching(h.claim_plan(), acked=True)`,
`_seed_plan_epic`, `_seed_plan_phase`, the fake clock and disposable ledger. Exercise
gateway publishing on and off and reopen the ledger between observations. Check the
persisted note, ledger state, progress, ID, alerts and `observed_at`.

1. In `src/bob_sase/harvest.py`, `_map_plan` currently relies on equal progress and an
   inconclusive result for **every** worker. Keep track of which selected child and
   which phase or land worker actually asked. With two active phases, seed A as
   `needs_you` with notification `n-a`. After 30 seconds make A missing or unknown. A
   waiting B currently changes the note to Queued, a live B to Running, and closing B
   clears the question as progress changes to 1/2. An older parent
   `failed / followup_failed` can even make the request terminal. Preserve A's question
   through these gaps, including a contradictory `unknown / gated` with no wait. Keep
   progress current without refreshing the question's timestamp. Avoid a write on an
   unchanged gap. Keep the same protections for a missing land observation and for
   gateway-disabled requests.
2. Resolve evidence for each worker before aggregating. A real answer, explicit wait,
   replacement gate, resumed execution, terminal result or closure of that phase
   supersedes its question. An open epic with unfinished phases and a land question
   followed by the **lander's own** wait currently stays in Needs you. It must clear the
   question. A passive lander wait alone must still leave a missing phase's question
   alone. Keep the existing all-phases-done and waiting-lander Running exception.
   Preserve the unique opaque notification rule across workers. Test two different
   questions, one inconclusive lookup, then a confirmed answer. While A is unresolved, a
   missed lookup for A cannot establish that B's ID is unique. Never substitute the
   spent launch notification.
3. Bind retained observations to the request generation and child ID. In a replay after
   ledger reopen a newer child `.2` with the same `Epic · 0/1` inherited `.1`'s pending
   ID. A new child must start with its own evidence even if first seen closed. Use
   minimal local persistence, for example a nullable request column in the next
   migration after v8 in `ledger/schema.py`, decoded in `ledger/rows.py` and allowed by
   `ledger/store.py`. Store only the IDs and facts needed for these decisions. Handle
   existing rows conservatively. Keep this state consistent with successful note writes,
   including changes of owner with unchanged visible text. Respect writer and
   stale-generation refusals. Test migration, restart and replacement without leaking
   facts across requests. Preserve independent child tracking on recycled attached names
   from `7555289` and canceled sponsor handling from `d99086d`.
4. Separate a wait from proof that execution took over. On first sight of a graph with
   one phase reporting `unknown, waiting=True` and a parent reporting
   `failed / followup_failed`, the current `child_execution` check masks the launch
   failure. Expect Failed with progress and one alert. Without a failure expect Queued.
   Once the child has demonstrably taken over, an old launch failure must not reappear
   on a gap or wait. Preserve priority for real child questions, live work, child
   failures and settled delivery. Keep the `sase-20w` rule against renewing a stale
   Running observation. Exercise the validated direct-to-plan upgrade as well.
5. Before a child exists, a kindless `needs_you` on an older host currently says
   `plan approval` even when the same unfinished named member has
   `pending_question.json`. Use `waiting` for that proven question. In the replay
   `latest_turn` matches the named record and `launched_at` matches the artifact
   directory timestamp. Check member identity and generation before consulting the
   marker. Keep the plan fallback when uncertain, and let an explicit kind or a
   different current turn win. Preserve ordinary direct questions, explicit direct plan
   gates and the no-session marker fallback.

## Verify

Use the source-backed setup in Bob's `tests/e2e/README.md`, with the host source,
matching Rust binding and research provider. Use disposable homes, indexes, ledgers and
vaults. Leave global installs and live data alone per
`decisions:global-install-is-human-only`.

- Run Bob's ledger, harvest, grant, adapter and gateway tests. Include
  `test_real_bindings_approved_plan_incident_replay` for the live coder and phase.
  Recheck the write boundary on ledger reopen. The landing audit injected a stale
  request then interrupted `ledger.transition` after Bob acknowledged the update. Plan
  and enforced direct failure, commit-only and settled return all recovered. Preserve
  one alert on failure, no relaunch, and Review only with settled finalizers, a
  closed-done sponsor and a recorded return.
- Extend the persisted epic replay in `tests/e2e/real_sase_plans.py` and its driver with
  a waiting sibling during the inconclusive phase poll. Assert the question, ID and
  timestamp survive and clear on answer using the real note. Run
  `just e2e tests/e2e/test_real_sase_plans.py` and
  `just e2e tests/e2e/test_real_sase_gateway.py` using an absolute debug `BOB_E2E_BIN`,
  `SASE_PYTHON_PATH`, `SASE_RUST_CORE_PATH`, `SASE_GATEWAY_BIN` and built
  `BOB_PLUGINS_SOURCE`. Record revisions, counts and skips separately. Phase
  `sase-21g.4.4` last passed 10 plan and 6 gateway cases on Bob CLI `0fd86da8` and Bob
  plugins `9c9f9a50`.
- Run `sase tool run check` for each changed code checkout per
  `decisions:guarded-recipes` and `decisions:check-full-is-explicit`. Use only
  `just check` for file-change verification. Recheck intervening changes in SASE, core
  and Bob against the observations above.

## Finish both landings in this turn

Do this on verified working trees before host finalization. Do not wait for this work's
commit, push or CI. Never force a successful close. Resolve any reported unfinished work
or stale exemptions and retry normally.

1. From SASE, run
   `sase bead read sase-21g.4.. -r "Recheck the repair phases and landing notes"` and
   `sase plan links validate`. Check the four phases are closed done and the plan link
   is intact. Run `sase bead epic-symbols sase-21g.4`. Resolve every listed entry or
   re-key it only to an open later bead that still needs it. Both lists were empty at
   audit. Run `sase bead close sase-21g.4 --note "<verification>"` with the actual
   evidence for core `b8e25f7b`, host `bddc624aa0`, Bob `d65aeda` and `d22efce`, these
   repairs, integration and checks. Include the recorded `sase-21g.4.2` proposal
   outcome, a +1 on dependency-floor duplicate `sase-219` for six reproduced SASE 0.18.1
   errors. The seventh vanished after `960159a`. No new task or NO COMMIT case. Run
   `just symvision`. Open `plans` with `/sase_repo`, use `sase artifact read` for
   context, and set only frontmatter `status: done` in
   `202612/repair_approval_observations.md`.
2. Run `sase bead read sase-21g.4 -r "Need the parent link"`. Its parent `sase-21g` is a
   plan. Re-read `sase-21g..` and `sase-21g.4..` with `sase bead read` and a reason,
   including all descendant notes and both prior landing notes. Re-read
   `sase artifact read plan:202612/fix_needs_review_after_plan_approval.md "Verify parent acceptance and decisions"`.
   Recheck post-child drift, the original core `98356c9e`, SASE `8d1bda49e1` and Bob
   `e58116d`, pin ancestry including `2ac03224`, both decisions, closed descendants and
   completed child plan. Rerun `sase plan links validate`. If incomplete or ambiguous,
   leave the parent open, record the blocker with `sase bead note sase-21g` and report
   it. Otherwise retire any entries from `sase bead epic-symbols sase-21g` under the
   same rule and run `sase bead close sase-21g --note "<what you rechecked>"`. Include
   the prior `sase-21g.3` follow-ups already corroborated on `sase-20u` and the
   attachment fixture fixed at `8f0f5f2` on `sase-20v.1`. Run `just symvision` again,
   set frontmatter `status: done` in `202612/fix_needs_review_after_plan_approval.md` in
   the plans checkout and confirm there is no further parent. Finish through
   `/sase_final` covering Bob and the plans checkout.
