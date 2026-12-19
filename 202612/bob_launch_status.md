---
tier: epic
title: Keep Bob launch status accurate while a SASE worker starts
goal: One approved request starts one worker, shows Queued during startup and Running
  once verified, and alerts only when launch remains uncertain.
phases:
- id: core
  title: Recognize live project workers and retain proof when retiring a grant
  size: medium
  depends_on: []
  description: 'core: fix the two Rust verdicts that misclassified the live worker
    and its reservation, with isolated tests.'
- id: host
  title: Pin the core fixes and expose the active task launch to Bob
  size: medium
  depends_on:
  - core
  description: 'host: advance the SASE core revision, verify the journal and session
    APIs, and expose a read-only check for the exact launch proc.'
- id: bridge
  title: Keep startup queued and reconcile stale Bob notes
  size: medium
  depends_on:
  - host
  description: 'bridge: use the host facts in sase-bob, preserve real uncertainty
    alerts, and replay the incident through harvest and the host APIs.'
proposed_by: bbugyi200.athena.1ok
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-19 08:42:18
status: done
bead_id: sase-20w
---

- **PROMPT:** [prompts/202612/bob_launch_status.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_launch_status.md)
- **BEAD:** [sase-20w](https://github.com/sase-org/sase--beads/blob/main/pages/sase-20w/README.md)

# Keep Bob launch status accurate while a SASE worker starts

## Incident and scope

The approved launch in `sase-1yx` worked. The Bob note and notification told a different
story. These observations are from 19 December 2026, Eastern time.

| Time              | Evidence for `sase-20v`                                                                                                |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 08:21:42          | Bead history records creation for a Bob plan request.                                                                  |
| 08:21:51          | The bridge granted launch. No launch gate was staged.                                                                  |
| 08:24:39          | TaskTriage reserved the request.                                                                                       |
| 08:24:41          | The API proc began `sase bead work sase-20v --yes-to-all`.                                                             |
| 08:25:01.966      | Bob recorded a `launch_unproven` notification during startup.                                                          |
| 08:25:50–08:25:58 | The bead became in progress and the named worker started.                                                              |
| 08:26:16          | The launch proc exited successfully.                                                                                   |
| 08:26:26          | Bob recorded `launched` with the same proc ID. Its note still said Held.                                               |
| 08:35             | `sase agent show` still showed Running while `bob agents show` showed Held · launch unproven with a fresh observation. |
| 08:36             | The worker reached epic approval. Bob moved straight from Held to Needs you, skipping Running entirely.                |

The bridge polls every 60 seconds. The five-minute TaskTriage cadence in
`plan:202612/bob_loop_epic3_enforcement.md` explains the 168 seconds from grant to
reservation. Preserve that cadence and the approved launch authority from
`plan:202612/bob_loop_umbrella.md`. TaskTriage remains the only automatic submitter.
Preserve the caps, pause, blocking dependencies, trip conditions, writer pin, generation
checks and human plan review. Never resubmit an uncertain launch.

The three phases separate a core change from its CI pin and the plugin that consumes the
resulting host API. Use `/sase_repo` for `sase-core` and `sase-bob`. Use synthetic data
and isolated homes throughout. Leave live requests, journals, notifications, vaults and
installs untouched. The worker's own note-mirroring task is separate.

## Phase `core`

Work in `sase-core`. Keep the shared verdicts in Rust per
`decisions:rust-core-required`. Preserve the existing binding contracts where possible.

1. In `crates/sase_core/src/agent_scan/host_completion.rs`, reproduce a full latest
   project `ace-run` with process identity and PID in `agent_meta`, no done, waiting or
   running marker, and a live owner. Both the direct scan and the session index returned
   this shape. The current verdict requires `latest.running` and returned `unknown` even
   though the named-agent lookup saw a live process. This also affected a live coding
   successor in another plan session.
2. Accept verified owner liveness for that shape. Reuse `host_liveness` and the existing
   identity checks, with injectable observations for tests. Require matching ownership
   and reject stale, stopped, dead, zombie, mismatched or unverifiable processes. A bare
   PID or workflow status is insufficient. Preserve latest-turn selection, existing home
   markers, gate/question and waiting precedence, incomplete history handling and all
   terminal/finalizer rules. Test a live project root and a successor after a gate, plus
   each negative case. Liveness only establishes Running.
3. In `crates/sase_core/src/bead/approved_launch.rs`, reproduce a submitted reservation
   with an in-progress bead and live proof. A read-only replay returned
   `retire / bead_not_open` where the same live proof on an open bead yielded
   `retire / launch_proven`. The first reason makes SASE release the reservation. The
   real grant was retired and the reservation reads `released`.
4. Keep non-open grants ineligible. When retiring a matching outstanding reservation for
   an in-progress bead, classify the start as proven, including when the live scan lags.
   Preserve actual live worker proof on retirement. Limit the change to settlement of
   existing reservations. Keep the normal predicate order for new admissions. Never
   infer proof from closure alone, a proc acknowledgement, or a different request or
   project. Preserve released reservations and retirement without proof. Test
   reserved/submitted, unreserved, released, canceled, ready, wrong identity and paused
   cases. Cover the Rust binding with the existing wire.

## Phase `host`

Work in SASE after the core commit is available. Advance `sase-core-revision.txt` with
`just ratchet-core-revision` if needed, check ancestry and rebuild the local binding
against the new revision. Keep the release version pins unchanged.

1. In `src/sase/scripts/_bead_task_triage_admission.py`, stop encoding bare CLOSED as a
   done marker in `_launch_proofs`. Keep genuine done markers and live workers distinct
   from mere closure. Ensure `_apply_retire_decisions` marks a proven reservation
   launched before retiring the grant. Preserve known pre-submit blocker release and the
   sticky lost-ack path. Leave historical releases alone.
2. Extend `tests/test_axe_chop_bead_task_triage_admission.py`, especially
   `test_in_progress_bead_proves_without_live_agent`, to assert the **reservation** as
   well as grant retirement. Exercise open → submitted → in progress, both with and
   without a live scan hit, and another tick. Require one proc, one debit, `launched`
   and `retired`. Cover closure without proof and lost acknowledgements. In
   `tests/test_host_completion.py` use the real verdict binding for a project record
   without `running.json` and a newer successor, with controlled process evidence. Keep
   the existing unknown-on-incomplete-history tests.
3. Provide a small read-only helper in `sase.bead.approved_launch` for the bridge to
   check a reservation's exact launch proc. Reuse `sase.procs.get_proc`,
   `ACTIVE_PROC_STATUSES` and the canonical task launch matcher in
   `sase.bead.task_launch`. Verify the proc ID, project, task launch tags and exact bead
   argument. The existing set of active bead IDs loses project and proc identity.
   Distinguish active, finished, and missing or unreadable evidence. Return only status,
   with no command text, task data or paths. Test cross-project collisions, unrelated
   commands, stale IDs, store failure and terminal procs.
4. Correct the reservation explanation in
   `docs/reference/work-units/bead-approved-launch.md` and document the read API.
   Consult `docs_writing.md` via `/sase_memory_read` before editing.

## Phase `bridge`

Work in `sase-bob`, using its source installation recipe with `SASE_PYTHON_PATH` and
`SASE_RUST_CORE_PATH` pointing at the corresponding checked-out sources. Extend the
admission adapter and fake in `src/bob_sase/sase_api.py`. In `src/bob_sase/harvest.py`,
separate a launch in flight from lost launch evidence.

| Observation in `_reconcile_grant`                                       | Effect                                                                                                                                                            |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Grant is waiting for TaskTriage                                         | Keep existing queue and genuine hold reasons.                                                                                                                     |
| Matching submitted launch proc is active, worker proof pending          | Keep Queued. No hold, notification, launch acknowledgement or retry.                                                                                              |
| Reservation just written, proc evidence not yet visible                 | Allow 60 seconds from the durable reservation time for the reserve-to-ack gap. This covers one normal Bob poll. Never restart this interval on a poll or restart. |
| Failed or finished proc without proof, or missing evidence past the gap | Use the existing safe hold and one deduplicated alert. Never count exit zero alone as proof.                                                                      |
| Core confirms launch or independent worker proof arrives                | Record proof once, clear any launch hold, then map current host facts in the same pass. Proof wins over proc state.                                               |

Keep the reservation sticky throughout. Guard against a stale active proc hiding a real
failure indefinitely using the host's reconciled proc state and a bounded fallback for
stale evidence. Missing APIs on an older host, invalid timestamps and unreadable data
must still reach the safe uncertainty path. Recheck proof before alerting if the proc
ended between reads. Preserve legacy gate-backed launches.

The old `_map_plan` falls through to `_write_checking` on an unknown verdict. That
function reissues the previous state and reason with a fresh `observed_at`. Avoid
renewing an obsolete hold or a false heartbeat. A previously proven grant-backed launch
must keep progressing through harvest even if the journal later shows a legacy release.
Repair existing `launched` rows with a stale `held / launch unproven` note on ordinary
harvest. Use Running on a verified live verdict and Needs you on a real pending gate. If
the first reliable worker status is pending, clear the obsolete launch hold to Queued
without claiming liveness. For a previous Running observation, allow its real timestamp
to age into Checking when facts go missing. Bob's `unknown` state is terminal. Never
write it for a temporary lookup gap. Keep gate IDs, returns, evidence and finalizer
checks intact. Use the normal writer-pinned Bob API, retain historical timeline entries,
and retry failed note writes from the durable facts without launching work.

Extend `tests/test_grant_harvest.py` and `tests/test_harvest.py`. Replay the table above
with a controlled clock, the approved plan path, actual host bindings and a disposable
ledger, proc store and fake Bob. Interrupt and reopen between submission and proof, and
between proof and note write. Require exactly one submission and no spurious
notification for the 95-second startup. Also exercise a lost ack, one genuine alert
across repeated polls, late proof, the old stale note, a pending plan gate followed by a
running coder, an approved child epic with a live phase, and unavailable status. Retain
direct and research coverage, genuine holds and no false Review. Update
`docs/dispatch.md` with the timing and the two different kinds of evidence.

## Verification and landing

Run focused tests first. Follow each repository's checks with `sase tool run check` from
each changed root per `decisions:guarded-recipes` and
`decisions:check-full-is-explicit`. Follow the Rust repo's `just test` instructions.
Report the tested core SHA and replay results at landing. Require one worker and a
converged journal and note, including after restarts. Keep host-owned finalization and
plan handoffs intact per `decisions:host-owned-completion` and
`decisions:handoffs-end-through-host-completion`. Deployment is separate under
`decisions:global-install-is-human-only`.
