---
tier: tale
title: Fix bead_task_triage timeouts caused by wasted approved-launch scans
goal:
  bead_task_triage finishes in about 10s per tick and admission passes stay well inside
  the 2m timeout.
size: medium
decisions:
  admission_budget:
    ask:
      Should an admission pass stop starting new launches once it has spent 45 seconds?
    choices:
      budget:
        Add a 45s pass budget; admit-ready grants past it wait for the next pass as
        admission_deferred
      unbounded:
        No budget; scoped scans only, so a loaded host can still SIGKILL a pass
        mid-submit
    default: budget
    why:
      a SIGKILL between reserve and submit wedges the grant until a human runs resolve
    answer: budget
proposed_by: bbugyi200.athena.1pd--review
proposed_with: codex/gpt-6.3-astra
bead: sase-21u
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 17:51:58
status: wip
---

- **BEAD:**
  [sase-21u](https://github.com/sase-org/sase--beads/blob/main/pages/sase-21u/README.md)

# Fix `bead_task_triage` timeouts: stop wasted approved-launch agent scans

Tracking Bob task bead: `sase-21u` (Bob task `^fix-bead-task-triage`).

## Diagnosis (measured on athena, 2026-12-20)

- The axe error digest records `checks/bead_task_triage` killed at its `2m` timeout
  (exit `-9`, no output) at 16:55. The ten retained runs took 34–44s until 16:34, then
  84s, 99s, and finally 120s (timeout) while host load climbed (load average ~23–26 on
  64 cores, ~25 GB swap in use).
- Every reconciliation phase of the pass was timed in isolation under that load and
  totals about 6–7s: project inventory 0.4s, gateable reads plus `blocked` for every
  store ~2s, 1,200 presentation fingerprints 0.2s, 682 `gate_state` / notification-id /
  dismissal lookups under 0.3s, notification index 0.15s, index-backed
  `bead_work_in_flight` 3.4s, `find_pending_bead_gates` 0.1s, settled-bundle reap scan
  0.4s.
- The rest of the time is `run_approved_launch_admission` in
  `src/sase/scripts/_bead_task_triage_admission.py`. The `approved_launch` flag is on on
  athena. The journal holds 4 grants, all `retired`, and 4 reservations, all terminal
  (`launched` / `released`). The guard `if not grants and not reservations: return {}`
  never fires because terminal reservations stay in the journal forever. So every
  5-minute tick runs `_read_project_beads`, then `_live_agent_beads()`
  (`beads_with_live_agents(use_index=False)`: a full `ace-run` walk of all ~29k artifact
  records, 12–28s), then `_done_marker_beads()`
  (`scan_agent_artifacts(sase_projects_dir())` with default options: every project, plus
  prompt markers, raw snippets, workflow state, and waiting markers, 16–21s). The loop's
  first iteration then recomputes `grants`, finds none, and returns
  `_counters(0, 0, 0, 0) == {}`, so those facts are never used.
- There is a latent version of the same timeout when active grants do exist. The loop
  re-reads all three facts before every admit, up to `len(grants) + 1` times, so a pass
  that confirms one grant normally pays for these scans at least twice and risks a
  timeout under load. A SIGKILL between `_reserve` and `_submit_task_launch` leaves a
  `reserved` reservation. That reservation holds the grant with `launch unproven` until
  a human runs `sase bead approved-launch resolve`.
- Alternatives measured under the same load:
  - A single lean walk scoped to one project (`only_projects=("gh_sase-org__sase",)`,
    `include_done_markers=True`, every other optional payload off, all workflow dirs
    kept) took ~6.9s. It returned exactly the same done-marker `(project, bead_id)` set
    as the default-options scan of that project (459 pairs).
  - The bob-cli project alone took ~4s.
  - A full-history artifact-index query (~9s) was not faster. The index has no `bead_id`
    candidate filter, so moving done-marker lookups to the index would need sase-core
    work and is out of scope.

## Goal

`bead_task_triage` finishes in roughly 6–10s on a normal tick. Aim to keep ticks with
approved launches well inside the `2m` timeout under load. Preserve the evaluator's
verdicts, fail-closed behavior and fresh facts for every evaluation. The optional budget
can defer an otherwise eligible launch to a later tick.

## Changes

### 1. Skip admission facts when no grant is active (root cause)

In `run_approved_launch_admission`, replace
`if not grants and not reservations: return {}` with `if not grants: return {}` and
remove the now-unused local `reservations` list. Add a comment explaining why: terminal
reservations stay in the journal forever, and this loop never acts on a reservation
unless its grant is active. This is exactly behavior-preserving, because the loop
already returns `{}` when it finds no active grants.

`collect_dry_run_input` (used by `sase bead approved-launch dry-run`) must also skip the
agent walk when there are no active grants. It still reads project beads and still
builds the evaluator input, with an empty proofs list.

### 2. One lean, grant-scoped artifact walk for launch proofs

- Select active grants (`granted` and `admitted`) from the current snapshot **before**
  reading facts. The loop currently recomputes grants _after_ refreshing facts, and
  dry-run reads `status()` after the scans. Use the same snapshot for project selection,
  `_launch_proofs` and `build_evaluation_input`. If a refresh leaves no active grants,
  skip both store and artifact reads and return `_counters(admitted, 0, 0, retired)`.
  Scope only the artifact walk to `sorted({str(g.get("project")) for g in grants})`.
  Keep reading all inventory stores when building evaluator input.
- Replace the two whole-host scans with one walk per fact refresh:
  `scan_agent_artifacts(sase_projects_dir(), AgentArtifactScanOptionsWire(only_projects=tuple(projects), include_done_markers=False, include_prompt_step_markers=False, include_raw_prompt_snippets=False, include_workflow_state=False, include_waiting=False))`.
  The wire preserves `has_done_marker` with payload parsing disabled, as tested in
  `tests/test_core_agent_scan_options.py`. Neither proof needs the parsed `done` field.
  Do **not** set `only_workflow_dirs`. Keeping every workflow dir leaves the done-marker
  set identical to today's, and the live-owner logic filters to `ace-run` itself.
- **Gotcha:** in the scan wire, `only_projects=()` means _every project_. Never pass an
  empty tuple. When there are no grant projects, return empty facts without walking.
- In `src/sase/bead/work_liveness.py`, move the record-to-owner logic of
  `beads_with_live_agents` (newest record per `(project, agent name)`, `ace-run` only,
  `agent_record_is_alive`, newest timestamp wins per bead) into a public helper, for
  example `live_bead_owners(records)`. It still checks process liveness. Give it all
  records for the selected projects so a newer record for another bead can supersede an
  older one for the same agent. `beads_with_live_agents` keeps its current signature and
  calls the helper, so the triage and claim-check callers see no change. Admission
  derives `live` from the shared records through that helper. It derives `done` from
  every record with `has_done_marker`, non-null `agent_meta` and a nonempty
  `agent_meta.bead_id`, keyed by `(record.project_name, bead_id)` as today.
- Admission proofs stay a filesystem walk rather than the artifact index. That matches
  today's deliberate `use_index=False` choice for authoritative launch proof, and the
  walk is cheap once it is scoped.
- Wrap the walk and both proof derivations in the same fail-closed handling. Surface
  failures as `RuntimeError` in dry-run. In the tick, warn and stop further submissions,
  retaining counters already earned. Never reuse facts across evaluations.
- Restructure the module seams as needed, for example a `_launch_fact_records(projects)`
  walker plus the derived live and done mappings. `collect_dry_run_input` must use the
  same helper. Update the `_admission_stubs` fixture and the parametrized scan-failure
  tests in `tests/test_axe_chop_bead_task_triage_admission.py` so tests can still inject
  live and done pairs and simulate a failed walk. In that file, seed an active grant in
  `test_dry_run_surfaces_failed_fact_scan` so it reaches the walk, and match the new
  error. Update both old scan stubs in `tests/test_bead/test_cli_approved_launch.py`
  (`test_dry_run_uses_current_day_counts_and_project_labels`) to use the shared seam.

### 3. Admission pass budget

> [!decision] admission_budget = budget

Add a module constant `_ADMISSION_PASS_BUDGET_SECONDS = 45.0` and record a monotonic
start time when admission begins. The clock read must go through a module-level seam
that tests can monkeypatch.

Check the budget after `_first_admit` finds a target and **before** `attempted.add(key)`
and `_apply_admit`, so the target still counts as waiting and no reservation is made. If
the elapsed time has reached the budget, the pass:

- stops starting new admissions;
- logs one info line:
  `[bead_task_triage] approved launch: pass budget (45s) spent; remaining grants wait for the next pass`;
- preserves admitted and retired totals and the held and deferred counts from
  `_count_waiting`. Add one to `admission_deferred` per remaining eligible request,
  including the target, using the same admit, unattempted and unreserved checks as
  `_first_admit`.

This cutoff limits new starts. Scans, retirements and a reserve → submit →
acknowledgement sequence already in progress can still run past it. Keep dry-run
read-only and independent of this scheduler budget.

> [!decision] admission_budget = unbounded

Skip this section and its tests and docs sentence.

### 4. Docs

First run
`sase memory read docs_writing.md -r "Update approved-launch latency guidance"`. Then
update the "Latency" section of `docs/reference/work-units/bead-approved-launch.md` to
say:

- admission reads agent artifacts only while an active grant exists, and only for the
  grants' projects;
- (budget choice only) a pass starts no new admissions after 45 seconds, and the
  remaining admit-ready grants wait for the next pass, reported as `admission_deferred`.

Also check `docs/reference/automation/scheduler-default-routines.md` (around the
approved-launch paragraph near line 419) and keep it consistent.

## Tests

1. Flag on, no active grants, only terminal (`launched` / `released`) reservations:
   reach that state with the same API flow as
   `test_proven_launch_marks_launched_and_retires_grant`. Spy on admission store reads
   and walks and assert zero calls on the next tick. A raised exception alone can be
   swallowed by the tick. Expect no admission counters and an unchanged triage summary.
   Dry-run still reads stores, returns `launch_proofs=[]` and skips the walk.
2. Scoping: with active grants only in project A, the walker receives exactly `("A",)`.
   Start a separate case with grants in A and B, retire A, then retire B. Assert one
   walk per nonempty evaluation with the current projects and lean options, no final
   walk and preserved retirement counts. A failed second walk must prevent a second
   reservation without losing the first confirmed admission.
3. The extracted live-owner helper keeps the newest-record-per-agent semantics, and
   existing `work_liveness` / bead-claim-check tests still pass unchanged.
4. Live and done proofs from one walk drive the existing proof cases unchanged: proven
   launch, in-progress proof, closed bead with a live worker, and lost-ack settlement.
   Exercise the real proof derivation with a non-`ace-run` record,
   `has_done_marker=True` and `done=None`. It proves an open bead's submitted
   reservation without a live owner or resubmission. Ignore markers without agent
   metadata and markers for the same bead ID in a different project.
5. Budget (budget choice only): with a fake clock already past the budget before the
   first admit, there is no reserve and no submit, the grant stays `granted`, and
   counters report it as deferred. The next pass with a normal clock admits it. Also
   reach exactly 45s during the first of two eligible launches with room under both
   caps. Verify the first acknowledgement completes, only the second launch is deferred
   by the budget, and the latest hold/defer counts are preserved.
6. All tests in `tests/test_axe_chop_bead_task_triage_*.py` and
   `tests/test_bead/test_cli_approved_launch.py` pass.

## Verification

- Run `sase tool run check` per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`.
- For read-only before/after timing on athena, call `collect_dry_run_input` directly
  against the real stores, verifying the imported module comes from the checkout. The
  global CLI can still run the old code before reinstall. With no active grants
  admission must do no agent walk. Only the bead-store reads remain, about 1–2s.
- Deployment: the scheduler imports the global install. Under
  `decisions:global-install-is-human-only`, do not run `just install`. After landing,
  propose the global reinstall through `/sase_gate`. Once it is installed, the newest
  `~/.sase/axe/lumberjacks/checks/chops/bead_task_triage/runs/*.json` files should show
  `duration_ms` falling from 35–120s to about 10s.

## Governing decisions

- `decisions:rust-core-required`: the admission evaluator stays in sase-core. Python
  collects facts through the existing Rust scan binding and controls when the scheduler
  starts a submission. No Python fallback or new evaluator verdict is needed.
- `decisions:guarded-recipes`
- `decisions:check-full-is-explicit`
- `decisions:global-install-is-human-only`

## Out of scope

- Raising the `2m` chop timeout. With the root cause fixed, about 6–10s of reconcile
  work remains.
- A `bead_id` candidate filter in the sase-core artifact index.
- Pruning terminal grants or reservations from the approved-launch journal.
- Relaxing the per-iteration fact re-read invariant.
- The second `rust_beads.blocked` read per store in the reconcile loop, which costs well
  under 1s in total.
