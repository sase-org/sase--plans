---
tier: tale
title: Carry mid-turn bead bindings to gate-launched plan coders
goal:
  A Bob task claimed with `sase bob claim` that escalates through `/sase_plan` and is
  approved manually ends with its coder recording the bead return and closing the bead,
  so Bob dispatch harvests it as review instead of "ended without a return".
size: medium
decisions:
  bob_plan_step:
    ask:
      Should sase-bob also tell claimed planners to end their plan with a
      return-and-close step?
    choices:
      both: Also edit the sase-bob claim instructions and bob_claim skill (second repo)
      sase_only:
        Land only the sase fix; coders learn of the return via /sase_final alone
    default: both
    why: The two Bob plan runs that succeeded did so only because the plan had that step
    answer: both
proposed_by: bbugyi200.athena.1pe
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 07:35:02
status: wip
---

# Carry Mid-Turn Bead Bindings To Gate-Launched Plan Coders

## Problem

Three Bob dispatch requests flipped to `failed · ended without a return` on 2026-12-21
between 07:12 and 07:14 (TUI notifications "Launch of sase-21u failed", "Launch of
bob-cli-11e failed", plus sase-21q). All three were `sase bob claim` runs
(`claim_source=cli`, `mode=direct`). Each claiming agent escalated through `/sase_plan`
and kept its Bob bead open, as the claim instructions say. The human then approved the
PlanApproval gate, and the `--code` coder implemented the plan and landed a commit
(`Commit expectation: met · 1 commit`). Nobody recorded `sase bead return` or closed the
bead, so the beads are still OPEN. sase-bob harvest is behaving correctly: a settled run
whose bead is open with no return maps to "ended without a return".

## Root Cause

The coder never knows it owns the Bob bead, because its `agent_meta.json` has no
`bead_id`:

| session | turns (bead_id on each)                                                              |
| ------- | ------------------------------------------------------------------------------------ |
| 1pd     | `--plan` sase-21u → pipe `--review` sase-21u → `--gate` sase-21u → `--code` **none** |
| 1p0     | `--plan` sase-21q → pipe `--review` sase-21q → `--gate` sase-21q → `--code` **none** |
| 1p9     | `--plan` bob-cli-11e → `--gate` bob-cli-11e → `--code` **none**                      |

By contrast, every `.land--code` coder in the same window kept its `bead_id`. Those
beads were bound at launch, and their auto-approved plans created the coder in process.

Mechanics:

- `sase bob claim` binds the bead mid-turn through `bind_turn_bead`
  (`src/sase/agent/bead_binding.py`). That writes only the on-disk `agent_meta.json`.
- In-process successors (pipe, gate member, auto-approved coder) inherit it through
  `create_followup_artifacts` (`src/sase/axe/run_agent_helpers_artifacts.py`). That
  function copies `bead_id`/`phase_bead_id`/`epic_bead_id` from `base_meta` and falls
  back to the live `bead_id` in `prev_artifacts_dir`.
- A manually approved plan is settled by the PlanApproval gate turn.
  `launch_gate_followup_agent` (`src/sase/gate_turn/followup.py`) calls
  `spawn_turn_agent_session_successor`, which spawns the coder as a detached,
  host-composed agent-session attach child. That child's boot builds its metadata in
  `build_agent_meta` (`src/sase/axe/run_agent_directive_metadata_build.py`). For
  host-composed attach children it already inherits the predecessor's autonomy record
  and commit expectation (`_apply_commit_expectation`), but it never inherits the bead
  association.
- As a result, `resolve_assigned_bead_id()` (`src/sase/bead/assigned_bead.py`) returns
  `None` for the coder. Its `/sase_final` context has no `assigned_bead`, no
  `bead_action` is demanded, and the Rust bead-action policy's
  `return_required`/`return_present` check (`src/sase/workflows/commit/bead_hooks.py`)
  never runs.
- The two earlier Bob plan runs that "worked" (sase-20s, bob-cli-115) also had coders
  with no `bead_id`. They succeeded only because the planner happened to write a "record
  `sase bead return` and close" step into the plan text.

Governing decisions:

- `decisions:handoffs-end-through-host-completion`: the coder is a host-adopted
  successor of a staged handoff. The host, not the prompt, must carry the turn's bead
  binding across that boundary.
- `decisions:rust-core-required`: the bead-action and return policy stays in sase-core.
  This change only feeds that policy the correct assigned bead and reimplements nothing
  in Python.

## Changes

### 1. sase: host-composed attach children inherit the predecessor's bead association

In `build_agent_meta` (`src/sase/axe/run_agent_directive_metadata_build.py`), add a
helper (for example `_inherit_predecessor_bead_association(agent_meta, plan)`). Call it
after every launch-time input has been applied (`inputs.bead_id`, `inputs.epic_work`,
`inputs.preserved`) and before the function returns. Use the same predecessor resolution
as `_apply_commit_expectation`.

- Run only when `agent_session_attach_plan` is not `None` and `host_composed` is true.
  This is the same trust boundary as autonomy inheritance: a human
  `%id(..., session=...)` launch (host_composed false) does not inherit.
- Do nothing if `agent_meta` already has any non-empty `bead_id`, `phase_bead_id`, or
  `epic_bead_id`. Launch-time associations from `SASE_BEAD_ID`, `SASE_PHASE_BEAD_ID`,
  `SASE_EPIC_BEAD_ID`, directives, or preserved re-exec metadata always win, and
  associations are never mixed across sources.
- Read `predecessor_artifacts_dir` first with the existing `_read_agent_meta`. If that
  meta has no bead association, fall back to `parent_artifacts_dir`.
- Copy each of `bead_id`, `phase_bead_id`, `epic_bead_id` that is a non-empty string
  (stripped). This is the same key set the in-process `create_followup_artifacts`
  carries. Ignore blank or non-string values, and treat missing or corrupt predecessor
  metadata as "nothing to inherit", never as an error.
- Do not check whether the bead is still open. The in-process path doesn't either, and
  the finalizer already treats an already-closed assigned bead as `close_idempotent` or
  `keep`.
- Check that nothing earlier in the boot path (identity allocation, index publication)
  writes or publishes metadata that should already include the inherited `bead_id`. If
  something does, place the helper so the first persisted `agent_meta.json` carries it.

### 2. sase-bob: claim instructions name the return step for plan escalation

> [!decision] bob_plan_step = sase_only Skip this whole section; land only section 1.

Open the linked repo with `sase repo open sase-bob` and work in the printed path. Read
its `AGENTS.md` if the command names one.

- `src/bob_sase/claim.py`, `_delivery_instructions`, direct-mode branch: replace the
  sentence "If escalating to `/sase_plan`, keep {bead_id} open (`bead_action: "keep"`)."
  with one that keeps the bead open while proposing. It must also tell the planner to
  make the plan's final step record `sase bead return {bead_id} -o … -s … -v … -e …` and
  close {bead_id} through the coder's `/sase_final` with `bead_action: "close"`, noting
  that the approved coder inherits the bead.
- `src/bob_sase/skills/bob_claim.md`, "Plan escalation (`/sase_plan`)" bullet: same
  guidance. Before editing a skill source, check how sase-bob deploys its skills, and
  read the `generated_skills.md` reference memory if it applies.
- `tests/test_claim.py`: assert that the direct-mode delivery instructions mention the
  return step for `/sase_plan` escalation.
- Run sase-bob's own checks (see its `Justfile`).

## Tests (sase)

Add focused tests under `tests/axe/` and reuse the harness pattern from
`tests/axe/test_commit_expectation_stamp.py` (`_attach_plan(...)` +
`build_agent_meta(...)`):

1. Host-composed `code` attach child whose predecessor `agent_meta.json` has
   `{"bead_id": "sase-21q"}` (as `bind_turn_bead` writes it), with no launch bead: the
   child meta has `bead_id == "sase-21q"`, and
   `resolve_assigned_bead_id(env={}, artifacts_dir=<child dir>)` returns it.
2. A launch-time `inputs.bead_id` is kept unchanged and the predecessor is ignored.
3. A launch-time `phase_bead_id` (via `epic_work`) blocks inheritance, so no `bead_id`
   is added.
4. `host_composed=False` means no inheritance.
5. The predecessor has no association but the parent does, so the child inherits from
   the parent.
6. `phase_bead_id`/`epic_bead_id` are copied; blank or non-string values are ignored;
   missing or corrupt predecessor metadata leaves the meta unchanged without raising.

Add a gate-level assertion in `tests/gate_turn/test_followup_launch.py` only if it is
cheap. For example, confirm that a plan-gate follow-up spawn passes a
`predecessor_artifacts_dir` whose meta carries the bead. Do not build a new end-to-end
harness for it.

## Verification

- Read the `lint_and_test.md` reference memory, then run the required checks through
  `sase tool run` (`just check`).
- Post-deploy smoke check (for Bryan, not this coder turn): run the next `/bob_claim`
  task that escalates to `/sase_plan` and is approved manually. Its `--code`
  `agent_meta.json` should have `bead_id`, its `/sase_final` context should list
  `assigned_bead`, the bead should close with a recorded return, and the dispatch ledger
  row should move to `review`.

## Out Of Scope

- The three existing failed requests (sase-21u, sase-21q, bob-cli-11e). Their ledger
  state is terminal (`failed` can only move to `dropped`), and their beads are still
  open. Whether to record returns, close those beads, or mark the Bob tasks done is
  Bryan's call. Do not touch them.
- Why harvest surfaced the failures 13–17 hours after the coders ended. The host
  completion lookup returned a non-settled verdict until 07:12; that is a separate
  investigation.
- `plan_gate_turn_agent_meta` still snapshots launch-time `ctx.agent_meta`. Boot
  inheritance reads the live predecessor metadata, so that snapshot does not need to
  change for this fix.
