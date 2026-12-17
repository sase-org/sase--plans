---
tier: epic
title: Hand Bob dispatch from launch gates to approved launch
goal: Give each request one launch authority across cutover, crashes and rollback
  while harvest keeps running.
parent_bead: sase-1yx.6.1.10
phases:
- id: ledger-report
  title: Store launch authority and report the source on each tick
  depends_on: []
  size: medium
  description: 'ledger-report: append ledger v4 in sase-bob, add the injectable admission
    adapter and report intake and review backlog under both authorities with isolated
    migration and tick tests.'
- id: grant-harvest
  title: Grant claimed requests and reconcile launch proof
  depends_on:
  - ledger-report
  size: medium
  description: 'grant-harvest: route approved claims through core, refuse legacy gate
    commands, and reconcile holds, launch proof, revocation and triage across restarts
    without changing legacy harvest.'
- id: handoff
  title: Switch authority under the writer lock and document rollback
  depends_on:
  - grant-harvest
  size: medium
  description: 'handoff: ship the counts-only sase bob dispatch handoff command, verify
    drain and rollback against gate and journal replays, and add the rollout runbook
    in sase-bob.'
- id: consumers
  title: Verify both plugin consumers from SASE
  depends_on:
  - grant-harvest
  size: small
  description: 'consumers: verify the real consumers on sase-bob main, replace the
    two temporary Justfile entries for sase-1yx.6.1.10 with external consumer references
    and check SASE.'
proposed_by: bbugyi200.athena.sase-1yx.6.1.10
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-16 21:50:32
status: done
bead_id: sase-1yx.6.1.10.1
---

- **PROMPT:** [prompts/202612/bob_dispatch_authority.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_dispatch_authority.md)
- **PARENT:** [202612/bob_loop_epic3_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic3_enforcement.md)
- **BEAD:** [sase-1yx.6.1.10.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.6.1.10.1.md)

# Hand Bob dispatch from launch gates to approved launch

This implements `bridge-authority` from `plan:202612/bob_loop_epic3_enforcement.md`.
Leave `gate` as the default. Rollout-3 alone enables approved launch. A request that may
already have launched must never be submitted by another path.

## Starting point and boundaries

The phase had no earlier implementation notes. At planning time `sase-bob` main
`03ae631` had ledger v3, per-generation enforcement and host-completion harvest. It
still sent every claim through `LaunchDesk`. SASE `a7c1daa680` includes the
approved-launch adapter from `3b07b83a02` and pins core `744ecb78`. Recheck these
contracts at current heads. The first two phases share the ledger and tick. The last two
can proceed independently once the production calls are on plugin main.

- Work in the SASE checkout and open `sase-bob` through `/sase_repo` with a reason. Use
  only the printed path, including for read-only dependencies such as `sase-core`. Read
  any repo instructions first. Paths below are relative to `sase-bob` unless marked
  SASE.
- Use synthetic tasks, temporary ledgers, journals and vaults, and fake submitters.
  Never launch a worker, route to `+dev`, run `sase bob bind`, touch the live vault,
  install globally, sync plugins, flip live flags, change operator config or edit
  memory. No task text, paths, raw exceptions or feedback in reports, grant provenance,
  logs, output or notes. Show display names where needed. Leave card actions, redo and
  the real-binary proof to the next outer phases.
- Keep TaskTriage as the only approved submitter. Use the existing
  `sase.bead.approved_launch` API and Rust evaluator. No direct journal SQL, new core
  policy, additional scheduler, flag or pin change. The host journal owns grants and
  reservations. The bridge ledger owns routing and recovery.

## Phase `ledger-report`

1. In `src/bob_sase/ledger/` append v4 to `schema.py`. Seed `meta.launch_authority` with
   `gate`, add nullable `requests.grant_state` and `granted_at`, and expose them through
   `rows.Request` and guarded store writes. Preserve earlier migrations, identities, UTC
   timestamp conventions, gate facts, budgets and `enforced`. An invalid authority must
   disable launch decisions. Use the existing writer lock and transactional
   compare-and-set operations. Keep the authority setter internal until the handoff
   phase.
2. Add a lazy, injectable adapter alongside the protocols in `sase_api.py`. Use the
   persisted destination key, full bead ID, request UUID and generation for identity.
   Wrap the real source report, grant, status, reservation, revoke and read-only
   evaluation calls with typed, sanitized failures. Check
   `current_flags().enabled(FeatureFlag.approved_launch)` for the flag state. Only the
   ledger selects the launch path. Flag changes alone must never transfer authority or
   send a waiting grant back through a gate. Respect SASE writer refusals. Keep plugin
   import and help cheap. Supply a stateful fake with the real return shapes and refusal
   rules.
3. In `tick.py` report once per real tick that acquired the lock, including quiet,
   disabled and tripped ticks under either authority. Use
   `report_source("bob-tag", intake=mode, unreviewed=count)` with the same `review` and
   `review_thin` count from `bob agents list` as intake. A trip (including pause) takes
   precedence over `dispatch.enabled`. Report before issuing grants. A trip raised by
   harvest must be reported by the next tick. A dry run or busy tick has no effects.
4. On an unreadable backlog, report an inhibiting mode such as `off` if possible,
   preserving `tripped`. Never publish a healthy zero by guessing. Skip new grants on
   failed observation or report. Surface sanitized failure counts and continue harvest.
   A previous successful report can remain valid until core's freshness limit if writing
   fails. Keep the existing gate path, stage order and output compatible when the
   feature is off or unavailable.
5. Test fresh and populated v3 migrations, reopen, invalid authority, CAS conflicts and
   migration rollback. Update the test-only next-version cases in
   `tests/test_ledger.py`. Test exact report calls, count boundaries, pause, resume,
   trips, missing API, writer refusal, stage failure and dry/busy ticks. Isolate legacy
   tests from the real journal in `tests/conftest.py`.

## Phase `grant-harvest`

1. Read authority under the same `open_ledger` lock in the tick and `launch_gate.py`
   answer path. In gate mode retain staging, batching, repair, launch, Drop and
   follow-through. In approved mode skip every gate creation, restage and direct submit,
   including deferred gate submissions. Before changing any row, a replay of either gate
   option must exit 0 and emit exactly this object.

   ```json
   {
     "status": "refused",
     "detail": "launch authority moved to approved launch; nothing changed"
   }
   ```

2. Process eligible `claimed` generations after claim, including crash retries. Reuse
   the existing generation, bead, open task, route, exposure, writer and drift checks.
   If a transient pause or backlog clears, retry eligible claims without requiring a new
   tag. Keep intake caps intact and let core evaluate admission caps and dependencies.
   Never grant a submitted, launched, terminal or unresolved gate request. Persist grant
   intent before calling
   `grant(project, bead_id, request_id=..., generation=..., via="bob-tag", by="bridge:bob_sase")`.
   Verify the returned identity, provenance and state. Record the journal's timestamp
   before writing Queued. Recover a lost reply by the same key. Exact retries can return
   an admitted, retired or revoked row. Reconcile it without creating another grant.
   Queue-note failure retries just the note.
3. Keep grant-pending and granted work distinguishable from gate-approved `launching`
   rows. For example, keep it `claimed` with grant facts until held or proven. Extend
   `ledger/states.py` and store transitions narrowly for proven launches and held
   recovery. Guard `_stage_new`, `_launch_approved`, `_revoke_due`, `desired_note` and
   harvest so none can undo those facts. Preserve gate-era submitted rows through a
   switch and select return handling by the generation's `enforced` stamp throughout.
4. In `harvest.py`, reconcile grant-backed generations on every tick, including paused
   ticks, before generic closed-task or gate acknowledgement logic. Use
   `reservation(project, request_id)` and check the bead identity. For waiting grants
   use a batched read-only core evaluation with current project facts, proofs, reports
   and daily counts. Reuse the SASE admission input assembly and `evaluate`. Keep CLI
   formatting out of the tick. Proof must match this bead and generation, such as an
   in-progress bead or the matching live or finished worker. A closed task by itself
   proves no launch.

   | Evidence                                             | Bridge action                                                                                                                                                                          |
   | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | Active grant, no reservation                         | Keep Queued on admit/defer. Reflect a core hold with its short reason and preserve the first continuous hold time. Clear a transient hold when core clears it.                         |
   | Reserved or submitted without proof                  | Show Held · launch unproven, dedupe notification and keep checking. A proc acknowledgement alone does not prove a running worker.                                                      |
   | Launched or independently proven for this generation | Persist launch facts once and pass to existing running, waiting and completion mapping. Never fabricate Review.                                                                        |
   | Released or retired                                  | Check actual run evidence before deciding disposition. TaskTriage can release a reservation when the bead has already progressed. Never treat release alone as permission to resubmit. |
   | Missing, conflicting or unavailable facts            | Defer safely, retain recovery state and continue processing other rows.                                                                                                                |

5. After a continuous hold reaches `held_revoke_hours`, revoke the grant before
   recording `revoked`, writing Held · handed to triage and moving an open bead to
   `ready` via existing follow-through. Also withdraw launch eligibility before dropping
   a closed task or acting on detected drift. If reserve won the race, core refuses
   revoke. Keep checking proof, never release a reservation automatically, and never
   hand a possibly running worker to triage. Resume unfinished side effects after
   restart.
6. Test both authorities with the existing fake vault, gates, beads, agents and host
   completion. Interrupt before and after grant, ledger update, Queued, proof, revoke
   and triage. Cover repeated ticks, lost acknowledgements, collisions, changing holds,
   timeout, closed tasks and later proof. Assert no direct submit or gate creation in
   approved mode and unchanged legacy harvest.

## Phase `handoff`

Read `cli_rules.md` and `docs_writing.md` through `/sase_memory_read`. Add
`sase bob dispatch handoff` in `cli.py` and `commands.py` with mutually exclusive
`-a/--apply`, `-c/--check` (default) and `-r/--revert`. Keep bare dispatch as status.
Give concise help. All operational outcomes, including busy locks and unavailable
dependencies, exit 0 with one JSON line. Handle config failures inside this boundary.
Include `status`, `detail`, `authority`, `pending_gates`, `unsubmitted`, `flag_enabled`,
`core_reachable` and `core_paused`. Report the committed authority after a mutation. Use
null for unknown facts. No tracebacks, identities or journal dumps.

- **Check** observes under the ledger writer lock. Count distinct pending gate IDs
  including batches and all `launching` rows lacking `launch_submitted_at`. Account for
  answered-but-still-gated rows awaiting repair so no request is stranded. Show drain
  counts even with the flag off.
- **Apply** recomputes the checks while holding that same lock. Return `busy` without
  mutation if the gates have not drained, unsubmitted approvals remain, the flag is off
  or unknown, or core status is unreachable, unknown or paused. Otherwise commit one
  authority change to `approved`. Do no grant or launch work in the command. Repeating a
  completed switch is a safe no-op.
- **Revert** keeps authority approved while draining all outstanding grants owned by
  this bridge. Include journal writes whose ledger acknowledgement was lost. Filter by
  source and writer and validate identities. Never revoke a human's or another source's
  grant. Record rollback progress durably so a crash or partial failure cannot mint
  fresh grants between retries. For an unresolved reservation or failed revoke, report
  `busy` with progress and leave gate launch disabled. Let proven workers finish through
  harvest. SASE core refuses revocation for any non-released reservation. Distinguish
  consumed launches from grants still awaiting admission. An already revoked row counts
  as progress on retry. Re-read status before the final commit. Confirm no eligible
  grants remain, make safely revoked, unsubmitted claims eligible for gate processing
  exactly once, and commit the switch to `gate` with cleanup of rollback state. Do not
  require the flag to be on for recovery.
- **Replay tests** use a real temporary ledger and injected failures. Exercise each
  precondition, lock contention with a tick and an answer, batches, crash on each side
  of the apply commit, replay of Launch and Drop after apply, duplicate commands,
  partial revocation and reservation races. Prove that a gate submission just before
  cutover is never granted again. Exercise the real core evaluator with synthetic
  live-agent and existing reservation facts for that same request and assert zero
  additional admits. Verify the full sequence from busy to drained to approved to gate
  across ledger reopen, including a crash after a journal revoke but before its local
  acknowledgement. Check one-line JSON, exit status and privacy sentinels on success and
  failure.
- **Runbook** in `docs/dispatch.md` under “Authority handoff” must revise the gate-only
  claims, schema and transitions. Document the JSON fields and give the exact rollout-3
  sequence on the writer. Use `/sase_monitor` for the drain inside the rollout gate
  command. Inspect `handoff --check` until both counts are zero, enable
  `approved_launch`, run `handoff --apply`, verify `ok` and `approved`, then run
  `sase bead approved-launch dry-run`. Check JSON values even on exit 0. Explain the
  five-minute TaskTriage cadence and report expiry. Cross-check today's New York count
  in `sase bead approved-launch status --json` because the current dry-run CLI drops
  daily counts. For rollback run `sase bob dispatch pause`, confirm the inhibiting
  report, run `sase bob dispatch handoff --revert`, verify gate authority, then disable
  the flag and related rollout switches. Explain how to drain or resolve stuck
  reservations with evidence before retrying. Preserve the ledger, journal and notes.
  Test the commands only on fixtures.

## Phase `consumers`

Read `symvision.md` and `lint_and_test.md`. Confirm production calls to `report_source`
and `reservation` are on `sase-bob` origin/main. SASE CI checks the published repo.
Remove just the two `sase-1yx.6.1.10` rows and their obsolete comment in SASE's
`Justfile`. For each function still used only externally, place
`# symvision: https://github.com/bobs-org/sase-bob.git` directly above its definition in
`src/sase/bead/approved_launch.py`. Check the URI against the opened checkout with
`SYMVISION_EXTERNAL_REPO_PATHS` and `just _lint-symvision`, then verify SASE. Leave
unrelated entries intact. If an external reference genuinely cannot be verified yet,
re-key only the affected line to the still-open outer epic `sase-1yx.6.1` and record the
reason and cleanup as a proposed follow-up.

## Verification and landing

Each worker runs targeted tests and `sase tool run check` from its changed repo. For the
plugin use source SASE master and matching core in the isolated test environment
(`SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH` from the workspace and the opened core
repo). Use `/sase_monitor` for long commands. Resolve new failures. Record identical
clean-base failures with evidence and any existing tracker as `PROPOSED FOLLOW-UP:` on
the assigned bead and proceed. Create no beads. Check epic symbols before closing only
the assigned phase.

The child land agent verifies all four phase landings, reruns both checks and the
fixture replay cases, and confirms the default is still gate. Run
`sase bead epic-symbols sase-1yx.6.1.10` after the Justfile change lands. Both local and
upstream must be clear for this ID. Roll up verification and proposed follow-ups to
`sase-1yx.6.1.10`. Close the child epic through its normal land flow and verify
delegated completion of `sase-1yx.6.1.10`. Leave `sase-1yx.6.1`, `sase-1yx.6`,
`sase-1yx` and other outer phases to their owners.

## Governing decisions

- `decisions:rust-core-required` keeps admission in Rust. Approved launch fails closed
  on uncertainty. The scheduling courtesy in `decisions:hold-pull-fail-open` has a
  different failure policy.
- `decisions:plugin-commands` keeps the CLI mounted in the plugin.
  `decisions:project-labels-never-keys` governs visible labels.
  `decisions:corpus-before-mechanism` limits this work to the existing contract.
- `decisions:global-install-is-human-only` reserves activation for rollout.
  `decisions:gates-never-block`, `decisions:host-owned-completion`,
  `decisions:handoffs-end-through-host-completion` and
  `decisions:helpers-return-roots-declare` govern handoffs and completion.
- `decisions:size-alias-effort-ladder` governs worker routing.
  `decisions:guarded-recipes` and `decisions:check-full-is-explicit` require the wrapped
  default check for this work.
