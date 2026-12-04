---
tier: tale
title: Finish refused-monitor handling for fallback plan roots and land sase-1wi
goal:
  Refused monitors preserve fallback planner status, and sase-1wi is verified and
  closed.
size: small
proposed_by: bbugyi200.athena.sase-1wi.land
proposed_with: codex/gpt-6-astra
bead: sase-1wi
status: done
---

- **PARENT:**
  [202612/tool_run_store_wal_bound.md](https://github.com/sase-org/sase--plans/blob/main/202612/tool_run_store_wal_bound.md)
- **BEAD:**
  [sase-1wi](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wi/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1wi.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wi.land.md)
- **COMMITS:**
  - [dc4887d](https://github.com/sase-org/sase/commit/dc4887d32fbc40e18008b712354daf457bde077b)
    — fix(tui): preserve fallback plan-root status on refused monitor

# Finish refused-monitor handling for fallback plan roots and land sase-1wi

## Outcome

A refused monitor must not turn a successful or still-running planner session into
Failed when the concrete planner step is absent from the loaded model. Fix this one
remaining presentation case, verify it, and close epic `sase-1wi` in the same coding
turn. This tale has no land agent: its coder owns the complete closeout below.

## Evidence and completed scope

The land audit read epic `sase-1wi`, all three phase beads and every note, and
`plan:202612/tool_run_store_wal_bound.md`. The original plan has no `parent_bead`. Its
phases are closed. The audited implementation commits are:

- sase-core `9311bc4b1bff8dad8cc013484d2d988ae19ea163`: best-effort post-commit TRUNCATE
  above 16 MiB, a 25 ms allowance capped by remaining operation budget, journal-size
  limit, and four WAL regression tests. No binding or wire change; the approved plan
  deliberately leaves `sase-core-revision.txt` unchanged.
- sase `74494cc12cc2c4f369c992b5787d77e5f0b762c4`: 2 s busy budgets at all six monitor
  join/reserve/activate/release sites and safe-retry guidance.
- sase `a897cb00f06a781cd375b29247a52c54af8ca100`: headline selection excludes
  synchronously refused monitors and retains their own Failed diagnostic rows.

The 62 focused tests in the monitor busy-budget module and session member status,
current, and concrete model modules pass. The Rust phase reports its complete recorded
check passed. The only non-epic commit since epic creation was `0959db9015` (sudo
executable path handling and gate title constant cleanup); the lander read it and found
no integration conflict. Both remote tips matched the audited checkouts.
`sase bead epic-symbols sase-1wi` returned no entries. Recheck any drift since those
tips before closing.

The missed case is in `src/sase/ace/tui/models/_agent_status_apply.py`: the
`headline_rows` construction only includes the parent when `not is_plan_root`. A plan
root with no loaded main step therefore supplies a refused monitor but no starter to
`agent_session_member_headline_index`. Reproduction using
`tests/ace/tui/models/_agent_session_members_helpers.py`:

1. Build `root = make_plan_root()` with `status=DONE`, bucket Done, and stop time three
   minutes after its start. Leave the concrete main step absent.
2. Build a failed monitor with `make_monitor_member`, `parent_timestamp` pointing at
   `root.raw_suffix`, start at minute one and stop at minute two; set its status to
   TESTED and its own bucket to Failed.
3. Set `root.runtime_children = [monitor]` and call
   `apply_status_overrides([root, monitor])`.
4. The root incorrectly becomes TESTED/Failed. The same case with a RUNNING root and no
   stop time also becomes Failed. Both variants work when a concrete main planner step
   is present.

## Governing decisions

- `decisions:rust-core-required`: this repair stays in the existing pure TUI projection.
  Do not reimplement Rust-owned named-agent selection in Python.
- `decisions:explicit-handoff-fails-closed`: preserve join refusal, monitor diagnostics,
  and fail-open reservation behavior.
- `decisions:global-install-is-human-only`: propose the editable core rebuild through
  `/sase_gate`; never execute it directly in an agent or monitor.
- `decisions:check-full-is-explicit`: use `sase tool run check` (the recorded
  `just check` recipe). Do not run `just check-full`.
- `decisions:handoffs-end-through-host-completion`: stage any required handoff, wait for
  the staging command to exit, and finish through `/sase_final`.

## Implementation

1. Read the `ace`, `tui`, `tui_perf`, and `lint_and_test` reference memories. Reproduce
   the fallback-root cases above in the existing model test modules. Ensure the actual
   planner starter is available to the shared headline selector when the root is the
   compatibility representative. Reuse the existing session-root/concrete-planner rules;
   do not insert the aggregate container as a second concrete starter when a real
   planner step is loaded. Cover active selection as well as terminal selection: merely
   changing the final `headline_rows` guard must not leave the running fallback broken.
   Preserve chronological tie behavior, held handoffs, normal post-starter monitor
   failures, and later real continuation selection. The monitor keeps its own Failed
   bucket and remains in the session-turn roster.

2. Add focused regressions for fallback-root Done and Running, the corresponding
   loaded-main-step cases, and a monitor that fails after its starter stops. Assert the
   projected root and diagnostic monitor buckets, and verify repeated status
   normalization does not reintroduce the false failure. Run the relevant existing
   monitor/session model tests, then format and run `sase tool run check`. Follow the
   repository's targeted screenshot policy for the affected visible session status
   output; read `tui_screenshot` before selecting and inspecting any relevant captures.
   Use `/sase_monitor` if verification needs a handoff, with an explicit continuation
   that completes step 3; do not end with a live subprocess. Existing GC flakes are
   recorded below, not product work. Treat genuinely new failures as this repair's
   responsibility.

## Final step: close out sase-1wi

3. Complete this entire closeout; do not leave it to another land agent and do not make
   it depend on this tale's commit SHA, push, or CI result.
   - Re-read `sase-1wi` and its three closed phases with `sase bead read`, review new
     notes, and recheck descendant and linked-plan readiness. Inspect any new sase/core
     commits since the audited tips for integration conflicts.
   - Preserve these completed follow-up dispositions in the close note: phase
     `sase-1wi.2` note 1 proposed warmup and countdown GC flakes; `sase-1wi.3` note 1
     proposed the same warmup flake. Existing exact-node tasks `sase-1v2` and `sase-1vx`
     received attributed notes. Duplicate tasks and +1s were declined because the lander
     did not independently reproduce them and phase .3 triage already named `sase-1v2`
     as KNOWN. The separate CLI `agent show` problem is ready large bug task `sase-1wj`,
     related to phase .3: the Rust named-selection hit/observation wire lacks
     monitor-role and stop-time information. The approved original plan explicitly
     permits this deferral when a wire change would be required. Do not implement that
     task here. The fallback-root bug is repaired as remaining epic work.
   - Prepare the original plan's owed editable-core rebuild proposal using `/sase_gate`.
     The phase .1 note mentioned the rebuild but the land audit found no gate for that
     phase. Check for a newer existing request before duplicating it. Prepare a concrete
     reviewed command through the supported update/rebuild mechanism that will include
     the already-landed core commit `9311bc4b`; do not execute the global rebuild. The
     gate should explain that the live oversized WAL is expected to truncate on a
     successful maintenance write after activation, with a one-time backfill, and
     arrange verification of WAL size and cold-open latency after approval. Do not claim
     live acceptance before it has happened. Stage the prepared gate only after the
     following closeout mutations, immediately before `/sase_final`, so it cannot
     interrupt this tale's required source landing.
   - Run `sase bead epic-symbols sase-1wi`. Resolve every listed symbol by wiring it up,
     privatizing it, using a justified non-test pragma, or deleting it per the
     `symvision` memory. Re-key an exemption only to a still-open later bead that
     demonstrably needs it. Run the query again until none remain.
   - Close normally with `sase bead close sase-1wi --note "<verification>"`. Include the
     three implementation commits, repaired fallback-root behavior, validation results,
     post-start integration audit, all follow-up outcomes above, and the separately
     gated activation status. If symbols prevent closing, clean them and retry. If a
     named phase is incomplete, finish or reopen it. Never force a successful nested
     landing or force merely to make this command succeed; cancellation/supersession
     requires a deliberate reason and the corresponding non-done resolution.
   - Run `just symvision` after closing. Open the plans repository with `/sase_repo` and
     use
     `sase artifact read plan:202612/tool_run_store_wal_bound.md "Need the final plan status"`
     for its audited content, then set `status: done` in that plan's frontmatter at
     `202612/tool_run_store_wal_bound.md` under the printed plans checkout. Preserve
     every other field. Include the plans change in `/sase_final`.
   - Run `sase bead read sase-1wi -r "Need the parent link"` after closing. The audited
     epic has no parent, so no ancestor close is expected. If a parent link was added in
     the meantime, stop and record the changed scope instead of guessing an ancestor's
     readiness.
   - Stage the prepared rebuild gate, wait until its command exits and reports Staged,
     then finish through `/sase_final` with commit decisions for every changed
     repository. Do not wait for gate approval, the gate's verification, or this turn's
     own host-created commit. The final response must distinguish the closed source epic
     from the pending human-approved runtime activation.
