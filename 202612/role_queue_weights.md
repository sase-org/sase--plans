---
tier: epic
title: Let coders, phases, and landers weigh more than planners
goal: 'One setting makes every coder, epic phase, and lander claim 4 capacity units,
  the approval panel can override it per launch, and Bryan''s machines run on 4x limits
  with today''s heavy-agent concurrency under the new role weights and default budgets.

  '
phases:
- id: admission
  title: A budget below an agent's weight means "run alone"
  depends_on: []
  size: small
  description: 'admission: in sase-core, lift a per-launch budget to the agent''s
    own weight so it can start on an idle machine, expose the role weight rule, and
    reserve the plan-decision id `weight`.'
- id: roles
  title: Role weights from config, kept for the whole session
  depends_on:
  - admission
  size: medium
  description: 'roles: add `queue.role_weights`, apply it when a session first becomes
    a coder, phase agent, or lander, and make later turns keep that weight and claim.'
- id: panel
  title: Weight row in Custom Approval and `sase bead work --weight`
  depends_on:
  - roles
  size: medium
  description: 'panel: let the reviewer override the weight of a coder or a whole
    epic, and show the default that applies when the field is blank.'
- id: switch
  title: Switch athena, apollo, and the Mac to 4x units
  depends_on:
  - panel
  size: medium
  description: 'switch: change every number that is written in capacity units, then
    switch the three machines through one gate after old agents drain.'
decisions:
  switch_machines:
    ask: Should the last phase also switch your three machines, once you approve a
      gate?
    default: true
    why: The gate waits until you have installed the new sase, and checks each machine
      first
    answer: true
  swarm_budget:
    ask: What should happen to the 1.5x budget in research_swarm and the repr snippet?
    choices:
      drop: Removed; on the Mac, research then waits while a coder runs
      keep: Kept at 1.5x; research can still start beside a coder on the Mac
    default: drop
    why: Removing the need for this syntax is one of your stated goals
    answer: drop
  macros_note:
    ask: Correct the budget rule in the macros memory note?
    memory:
    - macros.md
    default: true
    corrects: must fit within the resolved budget
    answer: true
proposed_by: bbugyi200.athena.sase-286--review
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-286
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 18:30:40
status: done
bead_id: sase-286.1
---

- **PROMPT:** [prompts/202612/role_queue_weights.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/role_queue_weights.md)
- **BEAD:** [sase-286.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-286/sase-286.1.md)

# Plan: Let coders, phases, and landers weigh more than planners

Sponsoring bead: `sase-286`. It implements the design in
`research:202612/role_weighted_queue_capacity.md`.

## What changes for you

```yaml
queue:
  role_weights: { coder: 4, epic_phase: 4, epic_land: 4 }
```

| Machine | Limit  | Coders at once | Planners or researchers at once |
| ------- | :----: | :------------: | :-----------------------------: |
| mac     | 1 → 4  |     1 → 1      |              1 → 4              |
| apollo  | 5 → 20 |     5 → 5      |             5 → 20              |
| athena  | 8 → 32 |     8 → 8      |             8 → 32              |

A turn takes the first weight that applies:

| Order | Weight from                                                                     |
| :---: | ------------------------------------------------------------------------------- |
|   1   | the Weight field in Custom Approval (new)                                       |
|   2   | `%q(w=...)` in this turn's own prompt                                           |
|   3   | the role weight, when the session first becomes a coder, phase, or lander (new) |
|   4   | the turn before it                                                              |
|   5   | `1`                                                                             |

- A phase agent that plans first weighs 4 throughout, and so does its coder.
- A planner's own `%q(w=...)` no longer reaches its coder once `coder` is set.
- With no role weights or overrides, the default weight stays at 1.

## What the research did not catch

I ran sase's real admission engine (`sase_core_rs.runner_capacity_snapshot`) on
synthetic sessions and read the launch code. Four things need handling:

1. **A coder's later turns drop back to 1.** A new session member attaches to the
   session's first turn, the planner, and takes its weight and claim from there. After a
   question or a custom gate, a coder of weight 4 would continue at 1. Only monitor
   follow-ups carry the weight today.
2. **A coder can be rejected at launch.** A coder that asks for 4 while its approval
   gate still holds the planner's claim of 1 gets `active-claim-weight-conflict`.
3. **Running agents keep the old unit.** At the switch, athena's 8 running coders would
   count as 8 of 32, leaving room for 6 more.
4. **Old installs would get the limit without the weights.** A machine that has not
   installed this version ignores `queue`, and would then admit 32 coders.

## Phase `admission`

In the linked `sase-core` repo (`decisions:rust-core-required`):

- Remove the `queue-weight-exceeds-capacity` rejection in
  `validate_queue_budget_fields`. Otherwise `%q(1,w=4)` and `%q:1 %q(w=4)` fail before
  admission. Keep rejecting malformed or duplicate fields and authored zero capacity.
  Replace `weight_over_capacity_is_rejected_unconditionally` with both successful
  parses.
- In `normalize_persisted_queue_capacity_with_multiplier`
  (`crates/sase_core/src/queue_directive.rs`), use `max(budget, effective_weight)` as
  the `admission_limit` of an authored integer or `<M>x` budget. A persisted `0` already
  uses the exact weight. With `%q:1`, weights of at least 1 wait for occupied load to
  drain. Smaller weights can share that budget. Later launches still use their own
  budgets.
- Leave `authored_capacity`, `reauthor_capacity`, and the multiplier fields alone, so
  badges and follow-up prompts keep the number the person typed.
- Without an authored budget, leave the machine limit alone. An agent heavier than
  `max_running_agents` then stays `weight-exceeds-limit`. An authored budget replaces
  the machine limit for that launch, as it does today.
- Put the precedence table and the decision to reuse or acquire a claim (see `roles`) in
  one pure Rust resolver. Expose it through `sase_core_rs` with tests for the table,
  explicit zero, equal and changed weights, and a binding round trip.
- Add `weight` to `RESERVED_IDS` in `crates/sase_core/src/plan/decisions/grammar.rs`,
  beside `capacity`, and to its test in `plan/decisions/tests.rs`. The `panel` phase
  adds a gate field with that name.

Tests: update the over-limit multiplier case in `runner_capacity/tests/waiters.rs`. Add
weight 4 with budget 1 (admitted on an idle machine, blocked by 0.25 in use) and with
`0.5x` of 4. Keep `oversized_and_invalid_request_weights_are_blocked` as it is.

In sase, change the budget rule in `docs/reference/runner-slots.md` and
`docs/reference/macros/directive-launch.md`. Add `weight` to the reserved list in
`src/sase/main/plan_explain.py`. Declare both repos together. The host writes the pushed
core revision into `sase-core-revision.txt` via `revision_pin` in `sase/sase.yml`.

> [!decision] macros_note In `sase/memory/macros.md`, say that an authored budget below
> the launch's own weight is lifted to that weight, and that `%q:1` waits for zero
> occupied load for weights of at least 1. Then run `sase memory init`.

## Phase `roles`

First verify that `sase-core-revision.txt` includes the `admission` commit. Use
`just ratchet-core-revision` only if the pin is behind.

**Setting.** Add `queue.role_weights` with the keys `coder`, `epic_phase`, and
`epic_land` to `src/sase/default_config.yml` and `src/sase/config/sase.schema.json`.
Each is a finite positive number or `null`. All default to `null`, which means "no role
weight" and keeps today's behavior. The accessor falls back to `null` with a warning for
anything else (zero, negative, boolean, text), as `src/sase/autonomy/roles.py` does for
an unknown profile.

**One rule.** Wrap the new Rust resolver beside `inheritable_queue_weight` in
`src/sase/core/runner_slots/_queue_weight.py`. Call it from the two places that already
stamp the commit expectation:

- `build_agent_meta` (`src/sase/axe/run_agent_directive_metadata_build.py`), for a turn
  in its own process.
- `create_followup_artifacts` (`src/sase/axe/run_agent_helpers_artifacts.py`), for a
  turn that continues in the same process.

**Which role a turn has.** A new epic worker with a phase bead id is `epic_phase`. With
only an epic bead id it is `epic_land`. On re-exec use the preserved ids too.
`epic_work_metadata_from_env` consumes the launch variables on the first pass. Do not
treat bead ids copied to a continuation as a new epic launch.

The session role `code` identifies a coder. Carry coder identity through the standalone
fallback in `launch_coder_once` too. The commit request alone is insufficient because
`expect_commit: false` replaces `role:code` with a plan reference.

**Remembering it.** Store `queue_weight_role` in `agent_meta.json` when a turn that
starts a role takes its weight from the setting, the panel, or its prompt. A turn starts
a role only when the turn before it has no `queue_weight_role` and is not itself a
coder. Copy the field wherever `queue_weight` is copied: follow-up artifacts, gate
members, monitor members, and `preserved_agent_metadata`.

**Later turns.** For a host-composed member, take the weight, `queue_weight_role`, and
`runner_claim_owner_key` from the predecessor turn (`_host_composed_predecessor_dir`),
and from the attach parent only when that record is unreadable. All three must come from
the same record. When `queue_weight_role` is set, stamp the weight as explicit: core
otherwise prefers the weight of the session's first turn.

For an in-process successor read the current predecessor via `prev_artifacts_dir` when
available. The loop's launch metadata can still describe the planner. Pass any weight
from the successor's own prompt through `continue_as_inprocess_successor` to artifact
creation, which otherwise sees no prompt. Preserve an explicit 0 even though the generic
relationship copy skips falsy numbers. Keep the monitor's temporary zero override local
to the monitor via `inheritable_queue_weight`.

**Own claim.** When a host-composed turn in its own process changes weight, including an
override on a later turn, set `runner_claim_owner_key` to its own artifact timestamp.
Pass that timestamp into metadata construction and preserve the key across re-exec. The
coder then never collides with a gate that is still closing. With an equal weight, keep
the shared claim so the slot still transfers.

**Same-process coders.** A phase or lander continuing at the same weight keeps its
claim. For an increase, release the predecessor's capacity and use the existing locked
slot admission for the successor before starting the provider. Defer the successor's
`run_started_at` stamp in `create_followup_artifacts` until admitted. Waiting while
holding the old claim can deadlock. Growing it unconditionally can oversubscribe the
machine by 3 units for _each_ simultaneous 1 → 4 auto-approval.

**Epics already in flight.** Phases are stamped at launch but can wait for days. If a
role turn has neither an authored weight nor a `queue_weight_role` when it reaches
`_admit_and_launch` (`src/sase/axe/_run_agent_runner_admission.py`), re-read the setting
before its first slot request. Save the result to disk and `bootstrap.agent_meta`, and
pass the resolved weight and explicitness to `wait_for_runner_slot`. The frozen
`bootstrap.info` still holds the old values. Respect an existing `slot_requested_at`
marker, whose weight wins on retries. Already queued runners must drain at the switch.

**Budget display.** In `_agent_wait_section.py` and
`_agent_display_header_metadata_identity.py`, keep the authored badge and show the
waiter's `runner_admission_limit` for resolved units. Both currently recompute the raw
multiplier. When no snapshot value is available, use the Rust normalization with the
weight and live limit. Cover `0.5x` of 4 with weight 4 in
`tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py`. Both views should
show 4 units, and a lifted integer should also distinguish requested from effective.

**Generated budgets.** In `build_coder_successor_request`, use the resolver for the
weight passed to `set_prompt_queue_capacity`. Otherwise a planner weighing 8 inflates a
coder's budget of 1 to 8 even when the coder weighs 4. Test that the coder waits for
zero load in that case. In that helper and `work_queue_capacity.py`, avoid rounding a
fractional floor up to a larger budget. Leave the requested integer in the directive in
that case and let Rust lift it exactly. Update the fractional tests and the epic launch
summary. Weight 1.25 with budget 1 must wait behind 0.25 in use.

**Tests.** Add `tests/test_queue_role_weights.py` for the setting and the precedence
table. Extend `tests/test_run_agent_directive_metadata.py` and
`tests/test_run_agent_runner_slot_capacity_weights.py`. Drive the real admission engine
for these cases:

- With no role weights or overrides, default launches keep their weights and claims.
- A coder of a weight-1 planner is admitted at 4 while its gate still holds 1 if 5 units
  fit. With only 4 it queues until the gate releases. Cover standalone fallback with
  `expect_commit: false` too.
- The coder's question, gate, pipe, and monitor follow-ups stay at 4 and reuse its
  claim.
- `%q(w=2)` in the coder's prompt gives 2, and its follow-ups stay at 2.
- A phase at 4 gives its coder 4 in the same process, with the claim still counted once.
- Two simultaneous in-process 1 → 4 approvals under limit 4 start one coder at a time,
  with no stranded planner claims.
- A phase launched before the setting existed takes 4 when it asks for capacity, with
  and without a refresh re-exec. Check the actual slot request and parked marker.
- A coder of weight 4 with `%q:1` starts on an idle machine.

**Docs.** Add the setting to `docs/reference/config/agents-and-runners.md`. Put the
precedence table in `docs/reference/runner-slots.md`, correct its paragraph that says
phase and lander macros always claim `1.0`, and update the `ceil(weight)` rule there and
in `docs/reference/work-units/bead-work.md`.

## Phase `panel`

### Custom Approval

A **Weight** row sits under **Capacity**, and `W` edits it. A blank field always names
the weight that will apply:

| State                  | Approve / Tale                  | Epic / Legend                                                        |
| ---------------------- | ------------------------------- | -------------------------------------------------------------------- |
| Blank, role weight set | `Default · 4 (coder)`           | `Default · 4 (phases and lander)`, or `Default · phases 4, lander 2` |
| Blank, no role weight  | `Default · same as the planner` | `Default · 1`                                                        |
| Set                    | `2`                             | `2`                                                                  |
| Set to zero            | `0 (adds no load)`              | `0 (adds no load)`                                                   |

- For a blank Weight field, include a literal weight from Additional prompt and any
  existing phase weight in the same precedence order as launch. Refresh the preview on
  return from `p`. Only label capacity 1 "run alone" for weights of at least 1.
- Handle `W` in `ApproveOptionsModal.on_key` as well as `BINDINGS`. The handler swallows
  unhandled printable keys. Keep lowercase `w` for Wait.
- The editor copies the capacity editor's layout and keys. Its hint reads: "Units this
  launch holds while it runs. A planner weighs 1. Blank uses the default; 0 adds no
  load." Errors show inline.
- The value survives switching between choices and the `p` prompt round trip, as
  capacity does. Styles reuse the capacity row's.
- After the switch, a running coder's row would read `w4 ▰4`. Drop `wN` when the row's
  `▰N` already shows the same number. Queued rows and rows with a `cN` budget keep it.

### Carrying the value

Send `weight` beside `capacity` at every step `capacity` takes for tales, epics, and
legends: gate schemas, `preflight_decision`, `_plan_gate_command.py`,
`_plan_approval_protocol.py`, `_plan_approval_response.py`, `_plan_gate_envelope.py`,
`HOST_COLLECTED_PROPERTIES`, the TUI result and context types, and `PlanApprovalResult`.
Following `grep -rn capacity` through these files finds the rest.

- The schema is a number of at least 0. Add `validate_queue_weight` to
  `src/sase/macro/queue_directive.py`, modeled on `validate_queue_capacity`, so the Rust
  parser stays the judge. Reject booleans and non-finite values before acceptance for
  both gate kinds. `preflight_decision` currently returns early for `epic_plan`.
- In `notification_gates/cli_answer_inputs.py`, handle raw-schema `number` values in
  `_coerce_schema_scalar`. It only converts integers today, so `sase gate answer` would
  send `-s weight=0.25` as text. Test that case and `weight=0`.
- A commit-only approval launches nothing, so it drops the weight.
- **Tale:** extend `set_prompt_queue_capacity` to handle weight alone as well as both
  fields. Resolve the panel weight before any capacity floor. It wins over a `%q(w=...)`
  in Additional prompt and keeps the priority and any unedited integer or multiplier.
  With both fields blank the prompt stays byte-identical. Use the same edit for
  `preflight_tale_capacity` in `notification_gates/adapter_plan.py` and final prompt
  construction, including when only weight is supplied.
- **Epic:** add `-W/--weight W` to `sase bead work`, for epic targets only. Render it in
  the same `%queue(...)` line as the capacity, on every phase and on the lander. Thread
  it through `build_epic_launch_argv`, the epic launch monitor, the plan-file path, the
  JSON payload, and the resume commands. If an overridden macro already authors a
  weight, fail before launch and name the agent and macro, as `--capacity` does. Run the
  probe in `work_queue_capacity.py` even without `--capacity` when `--weight` is
  present, including zero. Check authored weight presence before the default of 1 is
  filled in. Leave the epic launch monitor's own zero-weight override alone.

A gate created before the upgrade has no `weight` in its stored schema, so answering it
with one fails with the ordinary schema error and leaves it pending. Epic capacity
rolled out the same way.

### Tests and docs

- Add weight cases beside the capacity ones in `tests/test_plan_gate_capacity.py`,
  `tests/test_capacity_gate_to_admission.py`,
  `tests/test_approve_options_modal_state.py`,
  `tests/ace/tui/test_notification_plan_gate.py`, and the `sase bead work` and epic
  launch suites. Cover every cell of the table above.
- End to end: with `coder: 4`, approving a tale at weight 2 gives a coder that claims 2,
  and its follow-up also claims 2. Test weight alone, zero, and capacity 1 with weight 4
  through the parser and real admission for both tales and epics.
- Update Custom Approval in `docs/reference/tui/agent-workflows.md` and the options in
  `docs/reference/work-units/bead-work.md`, then run `just fix`.
- Run `just fix-tui-screenshots` for the plan-gate and Agents-row suites and look at the
  images.

## Phase `switch`

### Numbers that change unit

| Where                                                              | Now              | New                    |
| ------------------------------------------------------------------ | ---------------- | ---------------------- |
| chezmoi `sase.yml`                                                 | —                | the three role weights |
| `sase_athena.yml`, `sase_apollo.yml`, `sase_kellys_mbp.yml` limits | `8`, `10`, `1`   | `32`, `20`, `4`        |
| `sase_athena.yml`, both `wait_runners`                             | `5`              | `20`                   |
| `repr` in `snipstop/snippets.yml`                                  | `%q(1.5x,w=0.3)` | see below              |
| `research_swarm.md` in `sase-research-artifacts`                   | `1.5x, w=0.25`   | see below              |

- Search both repos again for other fixed numbers before editing. Update the comments
  beside the limits. The Mac's must say that its limit cannot go below 4, because a
  coder using the default budget would never start, and that a slow Mac should launch
  planners with `%q(w=2)`.
- In `sase-research-artifacts`, the swarm's `_queue` and `_plan_queue` become identical,
  so keep one. Keep its `runners` and `priority` inputs. Update its tests, README, and
  docs.
- Do not edit the Bob vault. In the closing reply, give Bryan a `bob query --tasks`
  command that lists his open tasks with a fixed `%q:N`, and say to multiply each by 4.

> [!decision] swarm_budget = drop Remove `1.5x` and the weight from both. The swarm
> emits `%q(...)` only when `runners` or `priority` is given, and the snippet has no
> `%q`.

> [!decision] swarm_budget = keep Remove only the weights. Keep `1.5x` as the default
> and let an explicit `runners` replace it.

### The switch

> [!decision] switch_machines Stage one `/sase_gate` and declare both repos for commit
> through `/sase_final` in the same turn
> (`decisions:handoffs-end-through-host-completion`, `decisions:host-owned-completion`).
> The gate shows each machine's installed version, current limit, and running and queued
> agents. Ask Bryan to install the new sase, core and research plugin on all three
> machines first, restart long-lived SASE processes, pause new launches and let old work
> drain before approving (`decisions:global-install-is-human-only`). Defer
> `chezmoi update` to the gate.
>
> Approving runs one script that is safe to run again. Run these steps for each machine
> over the tailnet (`tailnet.md`).
>
> 1. Use `runtime.python_executable` from that host's installed `sase version -j`. In
>    that interpreter check the `default` layer of
>    `sase.config.core.load_config_layers()` for all three keys in
>    `layer.data["queue"]["role_weights"]` and probe the new Rust resolver. A merged
>    config can contain the user's keys even on an old install. Skip and report an
>    unreachable or unsupported host without changing it.
> 2. Check `sase agent load -r -j` for current, valid accounting, claims, waiters and
>    the actual override. Check `sase agent list -j` for old dependency waits too. Stop
>    before applying if old work is still running, queued or able to resume at the old
>    weight. Exclude the switch gate itself and its dependent lander, verifying the
>    latter will recheck its weight. A timer cannot prove that old work drained.
> 3. Skip an already verified switch. Stop on unexpected limits, overrides or unrelated
>    local changes that a forced apply would overwrite. Keep the old effective limit
>    through the update with `set_runner_limit_override(limit, None, source=...)` where
>    needed. Reuse apollo's existing indefinite 5. Recognize the script's own hold on
>    retry.
> 4. Run `chezmoi update -a --force`. Verify the configured limit and all three
>    effective weights with `sase agent load -r -j` and `sase config show -k queue`.
>    Only then clear the unchanged rollout override or apollo's verified old 5 with
>    `clear_runner_limit_override()` and recheck the effective limit. On failure leave
>    the hold in place and report how to retry before resuming launches.
>
> The follow-up turn reports each machine, and checks in `sase agent load` that a new
> coder or phase agent shows 4 units. If none has started, say so.

> [!decision] switch_machines = no Commit only the `sase-research-artifacts` change.
> Leave chezmoi alone, and put the table and the steps above in the closing reply as a
> checklist.

## Landing

1. Check the first table with synthetic sessions on the real engine: 8 coders or 32
   planners fit in 32 units, and a ninth coder waits.
2. Add a note to `sase-11g`: weight and claim now follow the predecessor turn, while
   capacity and priority still do not.
3. Before closing the epic, record
   `sase bead return sase-286 -o done -s '…' -v '…' -e <commit SHA>` and close
   `sase-286`. For `-v`: approve a tale and check that `sase agent load` shows its coder
   at 4 units. If the switch was declined, set Weight to 4 for that check on a host with
   room. If a machine has not switched yet, name it in the summary.

Each phase runs `sase tool run check` in every repo it changes
(`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).

## Left out on purpose

- Capacity and priority still do not carry across a session (`sase-11g`).
- Task agents that code without a plan keep weight 1. Only 9 of 102 such sessions did
  heavy work.
- `sase plan approve` gets no weight option. A literal `%q(w=...)` in its `--prompt`
  works.
- Weights are not learned from measured use.
