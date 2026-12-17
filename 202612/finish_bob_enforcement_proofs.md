---
tier: tale
title: Finish the Bob enforcement proofs and land the delegated phase
goal:
  Deliver failure notifications and prove launch replay, finalizer outcomes and privacy
  on real fixture data before closing the proof epic and its parent phase.
size: medium
proposed_by: bbugyi200.athena.sase-1yx.6.1.12.1.land
proposed_with: codex/gpt-6.3-astra
bead: sase-1yx.6.1.12.1
status: done
---

- **BEAD:**
  [sase-1yx.6.1.12.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.6.1.12.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1yx.6.1.12.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.1.land.md)
- **COMMITS:**
  - [689f612](https://github.com/bobs-org/sase-bob/commit/689f612f3990a125332d7dc27d7868bf06207242)
    — test(e2e): harden Bob enforcement proofs for failure, replay and privacy
  - [e46f9dd](https://github.com/bobs-org/sase-bob/commit/e46f9dd7b08063dd13bac2a4dddba02e06e4dcc2)
    — test(e2e): correct proof assertions for grants, interrupts, and note feedback

# Finish the Bob enforcement proofs and land the delegated phase

Complete the interrupted landing of `sase-1yx.6.1.12.1` and its parent phase
`sase-1yx.6.1.12`. One coder can extend the existing isolated scenarios in
`sase-bob/tests/e2e` and fix one bridge adapter. The six phases, underlying Rust
verdict, alias conversion, close policy, redo lineage repair and card tests have landed.
Keep those changes. The lander reviewed every child and all 12 commits and recorded
follow-up triage on the epic.

Read `sase_beads.md` and `sase_artifacts.md` through `/sase_memory_read`, the epic and
parent with `sase bead read`, and
`sase artifact read plan:202612/bob_enforcement_exit_proofs.md "Check the original proof contracts"`.
Use `/sase_repo` to open `sase-bob`, `sase-core`, `bob-cli` and `plans`. Check for drift
from SASE a83f10217f, core 4d19cad6, sase-bob f15230d and bob-cli 8fa4f09c. The lander
verified bob-plugins ff0edb9b with 22 Agent Card tests, `npm test` and
`npm run docs:check`. Leave it alone unless relevant code changed.

## Make the finalizer failure observable

1. Reproduce the failure in `real_sase_completion.py`. The current 36-test suite passes
   with a claimed `launch_failed` key in the bridge ledger and zero corresponding
   notifications in the real store. Only the Launch gate notices exist. `_notifications`
   also masks read errors. Assert delivery by sender and exact request key after two
   ticks, once, with the safe failure reason. Fail if reading the store fails. Inspect
   the ledger's entire `trips` history for false Review, including cleared trips.
2. In `src/bob_sase/sase_api.py`, `SaseNotifier.notify` supplies a dedup key without
   `plus_one_note`. The real Rust store refuses even the first write with
   `dedup_key requires plus_one_note`. Keep the key and supply a safe nonempty note
   using the existing upsert API. A direct isolated probe with a safe note created one
   row and a second upsert added a +1. Update the one-argument spy in
   `tests/test_sase_api.py` and cover this contract. Keep the normal test lane's
   notification guard intact.
3. Build failed instance IDs from the persisted plan entries. The fixture currently
   fails a made-up `lint` instance while the plan names `commit`. Keep real named
   lookup, digest and Rust evaluation. Inspect every recorded Bob update for the failing
   bead and its final `show_agent` state, reason and timeline. Reject any Review or thin
   Review, even if followed by Failed. Remove the missing-note fallback and substring
   checks. Require the settled control's exact return summary, verify text and evidence.
   In the legacy switch case, reopen in a fresh driver after the config change, verify
   both stored stamps and explicitly assert the fresh close refusal. Exercise real
   admission before pickup of the fresh approved worker. Preserve one legacy submit and
   its best-effort Review without a return.

## Prove one launch per request through replay

Extend `real_sase_authority.py` and its tests in the same isolated driver. Keep the
recorder at `submit_task_launch_for_project` as the sole simulated service. It must
record every attempt without starting workers. Keep all flag changes in the fixture with
its stopped-scheduler and path checks.

- Assert the actual check, apply and revert JSON and exit codes. Expect one pending gate
  to block apply, zero pending and zero unsubmitted after the answer, then an ok check
  after flag enable. Confirm repeated apply and a refused stale gate still yield only
  one submission. Assert the exact ordered attempts by project and bead mapped to
  request IDs in both interrupted continuations. They currently only check that a grant
  exists.
- In `scenario_grant_admission`, preserve the one fresh owned grant assertion for the
  second request. Exercise a real grant replay for the first, gate-launched request with
  its in-progress worker proof via `SaseAdmission.grant`. Setting the bead status alone
  never exercises that collision. Assert a nonempty matching dry-run decision and fresh
  report. Check the second submission's persisted proc acknowledgement and submitted
  reservation, then provide worker proof and run real bridge and TaskTriage passes
  again. Require launched proof and no extra submits. Also replay after lost-ack
  resolution, and verify the consumed launch survives rollback.
- Cross-check the nonzero New York daily count in `status --json` against journal status
  **after** admission. Use the admission time for the day. The old comparison only saw
  two empty counts. The known CLI dry-run cap issue belongs to `sase-1yx.6.1` and is
  separate from this check.

## Check actual private output fields

In `real_sase_privacy.py`, move status and dry-run after a real grant, then admit and
inspect a persisted reservation and replay. Require nonempty grant, report, decision,
reservation, worker-read and notification evidence. Inspect both generations through the
CLI. Use captured argv, stdout, stderr, admission diagnostics, logs and both SQLite
stores. Include the real failure notice from the completion case in the scans. Keep
private content out of failure messages and reports.

In `privacy.py` and the harness, replace whole-note and entire Bob payload exceptions
and suffix-only rules with exact allowed destinations. Only the source change-request
feedback field and its Bob readback, and the quoted Requested changes block of the
successor, may carry feedback. Preserve the original clean snapshot allowances only in
their intended fields and fences. Keep the epic 2 exclusions. Scan stderr even on Bob
input reads. Add focused negative tests that poison captured copies. The current scanner
accepted feedback in an unrelated note line, `bob[1].payload.error.message`, and after a
closed feedback fence, and snapshot text in an unrelated CLI title. Require each leak to
fail with just its surface and marker ID. Keep the valid inputs and destinations as
positive controls.

## Verify in isolation

Use only synthetic data. Never access a live vault, launch a worker, change host flags,
sync plugins, install globally, deploy, or run a rollout. Preserve the distinct display
name and key, process isolation and write guards. Check the venv CLI, loaded source
paths and native binding against the chosen core and fail early with setup help for
missing enforcement bindings. Build `cargo build --locked --bin bob` in bob-cli and use
its absolute debug binary as `BOB_E2E_BIN` only for e2e. From sase-bob set absolute
`SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH` to the source checkouts and use
`just install-venv` as needed. Run focused regressions and the complete `just e2e`. With
`BOB_E2E_BIN` unset run `sase tool run check`. Use `/sase_monitor` for long commands.
Never run `just check-full`.

The lander reproduced the ordinary coverage regression at the earlier bridge-actions
commit b77e738 (89.29%, down from 90.76% at c6887e6). At f15230d lint and 782 tests
passed, 36 skipped and coverage was 89.32%. It is already assigned to the enclosing
epic. Keep the 90% threshold. Verify any remaining failure against the clean baseline
and fix any new failure or coverage regression. The documented pre-existing failure
alone does not block this child. Recheck any other edited repo with its guarded check.
Keep domain decisions in Rust and production edits limited to demonstrated mismatches.

Governing decisions are `decisions:rust-core-required`, `decisions:plugin-commands`,
`decisions:project-labels-never-keys`, `decisions:hold-pull-fail-open` (scheduling holds
only, launch needs proof), `decisions:host-owned-completion`,
`decisions:handoffs-end-through-host-completion`, `decisions:gates-never-block`,
`decisions:helpers-return-roots-declare`, `decisions:global-install-is-human-only`,
`decisions:guarded-recipes`, `decisions:check-full-is-explicit`,
`decisions:corpus-before-mechanism` and `decisions:size-alias-effort-ladder`.

## Finish the landing in this turn

The tale coder owns closeout. No land agent resumes this tale. Do not wait for this
work's commit, SHA, push or CI. Never use force for a successful nested landing.

1. Recheck all six children are done, the linked plan and new notes, and any intervening
   commits. Run `sase bead epic-symbols sase-1yx.6.1.12.1`. It was empty. Resolve every
   entry or re-key only for a still-open later owner under the Symvision policy. Repeat
   if close reports leftovers.
2. Run `sase bead close sase-1yx.6.1.12.1 --note "<verification>"` with actual
   revisions, checks, drift and evidence for close before and after return, Failed
   versus Review, authority counts and replay, preserved redo history, compatibility and
   privacy. Include triage from the landing note. The two tick.py reports (.1 and .3)
   were fixed by 9c7c999, both coverage reports (.3 and .6) went to active owner
   sase-1yx.6.1, and the Bob CLI build report (.6) was fixed by 8fa4f09c. Record the
   notifier resolution against the finding reported to sase-1yx. No duplicate tasks are
   needed.
3. Run `just symvision` in SASE and set `status: done` in the frontmatter of
   `202612/bob_enforcement_exit_proofs.md` in the opened plans repo. Verify the update.
   Re-read `sase bead read sase-1yx.6.1.12.1 -r "Need the parent link"` and
   `sase bead read sase-1yx.6.1.12 -r "Verify the delegated prove phase"`. Confirm the
   child fulfills the parent phase. Its planning-only NO COMMIT note is accounted for by
   the approved child epic and phase commits. Run
   `sase bead close sase-1yx.6.1.12 --note "<what you verified>"` with the proof and
   triage results. Leave `sase-1yx.6.1` and all higher ancestors to their owners. If a
   real parent blocker remains, note it there and report it. Finish through
   `/sase_final`.
