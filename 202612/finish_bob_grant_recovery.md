---
tier: tale
title: Recover Bob grants and finish the dispatch landing
goal:
  Keep one launch authority through lost replies, holds and interrupted rollback, then
  close the epic and its parent phase.
size: medium
proposed_by: bbugyi200.athena.sase-1yx.6.1.10.1.land
proposed_with: codex/gpt-6.3-astra
bead: sase-1yx.6.1.10.1
status: done
---

- **PARENT:**
  [202612/bob_dispatch_authority.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_dispatch_authority.md)
- **BEAD:**
  [sase-1yx.6.1.10.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.6.1.10.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1yx.6.1.10.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.10.1.land.md)
- **COMMITS:**
  - [c6887e6](https://github.com/bobs-org/sase-bob/commit/c6887e6d4620941004a1533b11e9f81033040d74)
    — fix(dispatch): recover owned grants and make handoff replayable

# Recover Bob grants across interrupted ticks and finish the dispatch landing

Finish epic `sase-1yx.6.1.10.1` and its parent phase `sase-1yx.6.1.10`. One coder can
repair the existing bridge using the v4 ledger and current journal API. The invariant is
one launch authority per generation, even between a journal write and local
acknowledgement.

## Starting point

The lander audited the four closed phases, their notes and commits. Bob's ledger and
reports (`deb912b`), grants and harvest (`32ebd0f`), handoff and runbook (`3186296`) and
the two SASE external consumers (`e515f0cfcc`) are on their default branches. The new
SASE documentation and test changes since `a7c1daa680` need no adaptation. No other Bob
changes landed in that interval. Core is pinned at `744ecb78`. The existing Bob suite
passed, but the following additional fixture replays failed on that tree.

Use `/sase_repo` to open `sase-bob` and `sase-core` with reasons. Follow their
instructions and work only in the printed checkouts. Paths below are relative to
`sase-bob`. Read the epic's landing note and use `sase artifact read` for
`plan:202612/bob_dispatch_authority.md` and the bridge-authority section of
`plan:202612/bob_loop_epic3_enforcement.md`. Keep the default `gate`, the v4 schema, the
existing writer lock and the per-generation enforcement stamp. Use temporary ledgers,
synthetic vaults and fake launchers only. Never run a worker, use the live vault or
journal, route to `+dev`, run `sase bob bind`, install globally, sync plugins, change
flags or edit operator config. Keep output counts-only and private text out of logs and
notes. Leave card actions, real-binary proof and rollout to their owners.

## Repair and prove the remaining cases

1. **Reconcile intent before acting on a claim.** In `tests/test_grant_harvest.py` wrap
   `FakeAdmission.grant` to store the row and then raise `SaseApiError` once. The
   existing `fail_next` case throws before the write. Reopen the ledger and vary the
   next observation. A closed task currently becomes dropped with a live grant, a pause
   lasting 24 hours sends a still-granted bead to ready, and a launched reservation plus
   an in-progress bead gets stuck as held intent. In `src/bob_sase/launch_gate.py` and
   `harvest.py`, recover the owned journal row before rechecking eligibility, hold
   timeout, generic close or triage. Use the existing admission adapter and share
   validation with `handoff.py` where practical. Match project, full bead, request,
   generation, source and writer. Persist state and timestamp by guarded update.
   Reconcile existing grants even on pause, report failure, or rollback. Only retry
   creation for a confirmed absent, eligible intent under approved authority with no
   fence. Defer conflicting, malformed or unavailable evidence without changing another
   owner's grant or preventing other rows from progressing. Preserve real launch proof
   through subsequent ticks and completion. A proc acknowledgement alone remains
   unproven.
2. **Use current facts for waiting grants.** Changing the stored bead generation after a
   grant leaves it queued and grantable. Reuse the bridge's generation, route, exposure
   and writer checks for waiting work. Before acting on confirmed drift, closure or
   timeout, withdraw the matching eligibility and verify the result. A reservation that
   wins keeps the request under proof reconciliation. Never auto-release, regrant,
   triage or gate a possible launch. Keep the original continuous hold time and make
   revoke, note and ready side effects resumable. Test drift, a lost revoke
   acknowledgement, proof arriving during a hold and a failure before triage. Preserve
   the legacy submitted and enforced return paths.

   `_evaluate_waiting_grants` currently hardcodes empty dependencies and only sends the
   waiting beads. A synthetic open blocker changed the real Rust decision from approved
   to blocked when supplied. Use the existing injectable bead-store adapter in
   `sase_api.py` to collect current project issues once per affected project, including
   dependency edges and blocker statuses. Reuse SASE's `issue_to_evaluator_dict`,
   `build_evaluation_input` and `evaluate` with the journal reports, daily counts and
   launch proofs. Keep the fake injectable. Test an active dependency, its clearance,
   and an unavailable project alongside a healthy one. Display the actual core hold and
   clear it on recovery.

3. **Make handoff replayable.** In `handoff.py` count distinct pending gate IDs even
   after a row leaves gated but before cancellation completes. Include answered rows
   still gated. A gated to revoked transition followed by an interruption before cleanup
   currently lets apply pass with a pending gate. Keep apply busy until drained.

   Reproduce a two-grant revert in `tests/test_handoff.py`. The first reservation is
   released, the second reserved. Revert revokes the first and returns busy. After
   evidence-based release of the second in the fixture, retries currently reject the
   first row because its grant fields were cleared too soon. Keep rollback progress
   recoverable through a restart. Prefer deferring local claim cleanup until the final
   fenced ledger transaction, and handle the existing partially cleared case only with
   matching revoked ownership and safe reservation facts. A launched reservation with a
   lost grant reply currently counts as consumed but leaves local intent stranded after
   revert. Restore the journal facts so harvest can finish it in gate mode. Check
   released and retired rows for actual launch evidence. A release alone never permits
   another submission. Keep conflicts busy and leave human grants untouched. Test across
   reopen and repeat the command and tick to prove exactly one gate for eligible revoked
   claims and none for launched work.

   Retain fixture regressions for a crash on either side of apply, a gate submit
   immediately before cutover followed by no grant, and both stale gate answers. Assert
   one source report with the review and review_thin count per acquired tick under both
   authorities, pause and resume, unreadable backlog, writer refusal, and no reports for
   dry or busy ticks. Report failures must inhibit new grants while harvest continues.

## Verification and closeout

Run focused ledger, tick, grant, harvest, gate and handoff tests, including the real
Rust evaluator on synthetic facts. Run `sase tool run check` in Bob with source SASE
master and matching core in its isolated venv (`SASE_PYTHON_PATH` and
`SASE_RUST_CORE_PATH`). Run the same wrapped check from SASE with
`SYMVISION_EXTERNAL_REPO_PATHS` pointing at the opened Bob checkout. Use `/sase_monitor`
for long commands and keep these closeout instructions in any handoff. Resolve new
failures. Check drift since the heads above and verify the four children remain done. Do
not wait for this work's commit, push or CI.

Finish the landing yourself in the same turn as the verified fix. There is no subsequent
land agent for this tale.

1. Run `sase bead epic-symbols sase-1yx.6.1.10.1` and
   `sase bead epic-symbols sase-1yx.6.1.10`. Both were clear at audit. Resolve every
   local and upstream entry per `symvision.md`, re-keying only if a specific open later
   bead still needs it. Leave unrelated outer entries intact.
2. Run `sase bead close sase-1yx.6.1.10.1 --note "<verification>"`. Replace the
   placeholder with the four-commit review, drift check, recovery and replay results,
   both checks and symbol audit. Include the triage already recorded by the lander. No
   child proposed follow-ups or no-commit notes. Parent phase note 2 was the planning
   handoff, fulfilled by the four commits. Note 1 on the CLI daily count was reproduced
   and attached to active epic `sase-1yx.6.1`, which introduced it in phase 6. No
   duplicate task. Keep the runbook's JSON cross-check.
3. Run `just symvision` in SASE. Use `/sase_repo` to open `plans` and set only
   `status: done` in the frontmatter of `202612/bob_dispatch_authority.md` in that
   checkout. Verify through the audited artifact command.
4. Run `sase bead read sase-1yx.6.1.10.1 -r "Need the parent link"` and read phase
   `sase-1yx.6.1.10`. Verify its bridge-authority requirements against the final code
   and runbook. Run `sase bead close sase-1yx.6.1.10 --note "<verification>"` with
   concrete results and the follow-up disposition. Never force either close. Resolve any
   stale symbols or unfinished work before retrying. Leave containing epic
   `sase-1yx.6.1` and higher ancestors to their owners. End through `/sase_final`.

## Governing decisions

- `decisions:rust-core-required` keeps admission policy in Rust. Use the existing
  journal API, no SQL, policy fork or pin change. Unknown authority fails closed.
  `decisions:hold-pull-fail-open` applies to scheduling courtesy only.
- `decisions:plugin-commands`, `decisions:project-labels-never-keys` and
  `decisions:corpus-before-mechanism` keep the work in the existing bridge and its safe
  output contract. TaskTriage remains the sole approved submitter.
- `decisions:global-install-is-human-only`, `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit` govern isolated setup and wrapped default checks.
- `decisions:size-alias-effort-ladder`, `decisions:gates-never-block`,
  `decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion`
  and `decisions:helpers-return-roots-declare` govern routing and completion.
