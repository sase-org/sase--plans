---
tier: tale
title: Capacity field for tale approvals
goal:
  Custom Approval lets the reviewer set a capacity for Approve and Tale, and the coder
  it launches starts with that `%queue(capacity=N)` budget.
size: medium
decisions:
  cli_flag:
    ask: Should `sase plan approve` also get a `-c/--capacity N` option?
    default: false
    why:
      The request is the TUI field. `sase plan approve` already accepts `%q:N` via
      `--prompt`.
    answer: false
proposed_by: bbugyi200.athena.sase-27x--review
proposed_with: codex/gpt-6.3-astra
bead: sase-27x
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 16:26:36
status: wip
---

- **BEAD:**
  [sase-27x](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27x/README.md)

# Plan: Capacity field for tale approvals

Sponsoring bead: `sase-27x`.

## Problem

In Custom Approval, `c` opens the capacity editor only for Epic and Legend. For Approve
and Tale the row reads `n/a (epic only)`, and pressing `c` shows "Capacity applies only
to Epic or Legend approval".

The tale gate's schema rejects capacity, the approval code filters it out, and the
runner's approval result has no capacity field. `Wait for` already travels the whole way
to the coder prompt, so capacity can follow the same path.

One workaround exists today: a literal `%q:N` typed into **Additional prompt** reaches
the coder's launch prompt. Nothing in the dialog says so.

## Behavior after this change

- The Capacity row works the same for all four choices: `Default`, `1 (run alone)`, or
  `N`. The value stays when the reviewer switches between choices, and what is shown is
  what is submitted.
- Approve and Tale put `%queue(capacity=N)` in the coder's prompt. A blank value leaves
  the prompt byte-identical to today's.
- A commit-only approval launches nothing, so it drops the capacity, as it drops `wait`.
- The field wins over a capacity written as a literal `%q` in Additional prompt. A
  priority or weight written there is kept.
- A coder inherits its session's queue weight unless Additional prompt sets one,
  including `w=0`. When the effective weight exceeds `N`, raise the budget to
  `ceil(weight)`. Otherwise the coder could never be admitted. Epic launches already do
  this (`max(N, ceil(weight))` in `src/sase/bead/work_queue_capacity.py`).
- The value stays a positive integer, as for epics. `1.5x` multipliers stay out of
  scope.

## Changes

### 1. Gate contract

- `src/sase/plan_gate.py`: for tales, add `capacity` to the input schema of both
  `approve` and `commit`, because both receive the shared input. Add it to the tale
  result schema too. Use a copy of `PLAN_GATE_CAPACITY_SCHEMA` with `minimum: 1` for
  tales. The shared minimum of zero would allow a decision the queue parser rejects.
  Reject and feedback stay without it.
- In `GateAdapter.preflight_decision` in `src/sase/notification_gates/adapter.py`, check
  supplied tale capacities with `plan_gate_optional_capacity` before acceptance. JSON
  Schema also accepts `1.0` as an integer, which the parser rejects. When `approve` has
  both capacity and a coder prompt, use the helper below to check its literal queue
  fields. Surface errors as `GateError` while the reviewer can still correct them. The
  final prompt is built only after acceptance and any requested archive.
- `src/sase/_plan_gate_command.py`: parse `capacity` for tale `approve` and `commit` as
  well as for epic and legend.
- `src/sase/_plan_approval_protocol.py`: `_add_optional_capacity_field` keeps the value
  whenever the response launches work: an epic, a legend, or an `approve` with
  `run_coder` true. This one rule serves `plan_response_json` and
  `plan_response_json_for_selection`.
- `src/sase/_plan_approval_response.py`: forward `capacity` with `coder_prompt` and
  `coder_model` for a tale selection that includes `approve`.
- `src/sase/_plan_gate_shared.py`: correct the "epic-approve" comment on the schema.
- `src/sase/_plan_gate_envelope.py` already translates `capacity` for any tier.

A tale gate created before the upgrade has no `capacity` in its stored schema. Answering
it with a capacity fails schema validation with the ordinary error and leaves the gate
pending. Epic capacity was rolled out the same way, so add no compatibility code.

### 2. Coder prompt

- `src/sase/macro/_directive_edit_wait.py`: add
  `set_prompt_queue_capacity(prompt, capacity, *, inherited_weight=None)` and export it
  from `directive_edit.py`. Read the priority and weight with `collect_queue_fields` on
  the protected prompt's queue occurrences, as in `_existing_queue_weight`. Take the
  authored weight, else `inherited_weight`, else `1.0`, and call `set_prompt_queue` with
  `max(capacity, ceil(weight))` and the existing priority. Passing the priority matters:
  `set_prompt_queue(priority=None)` deletes an existing `p=`. Do not write an inherited
  weight into the directive. A malformed `%q` raises `DirectiveError`, as
  `set_prompt_queue` does today.
- `src/sase/llm_provider/_plan_utils.py`: add `capacity: int | None = None` to the
  runner's `PlanApprovalResult`. Read it from the translated response, accepting only a
  real integer (not a boolean).
- `src/sase/axe/_run_agent_exec_plan_accept_coder.py`: in
  `build_coder_successor_request`, after the `%wait` block, apply the helper when
  `capacity` is set. Unpack `weight, _ = inheritable_queue_weight(seeded_meta)` and pass
  just `weight` as `inherited_weight`. The gate turn launches the coder with the prompt
  this function returns.

Parsing, validation and formatting stay in the existing Rust-backed queue functions
(`decisions:rust-core-required`), so `sase-core` does not change. The Telegram plugin
does not collect capacity for any tier and does not change either.

### 3. TUI

- `src/sase/ace/tui/modals/approve_options_modal.py`: remove the epic-only branches:
  `n/a (epic only)`, the warning toast, the `disabled` class handling, and
  `_submitted_capacity`. Submit `self._capacity` directly. Fix the "epic capacity"
  docstrings.
- `src/sase/ace/tui/styles.tcss`: delete the `.disabled` rules for the capacity label
  and display, which nothing uses any more. Keep the model rules.
- `src/sase/ace/tui/modals/plan_approval_results.py` and `plan_approval_decisions.py`:
  keep `capacity` whenever the result runs a coder or launches bead work.
- `src/sase/ace/tui/actions/agents/_notification_plan_gate_submit.py`: add `capacity` to
  the shared input for a tale selection that includes `approve`.
- `src/sase/ace/tui/actions/agents/_notification_plan_response.py`: apply the same rule
  as the wait fields for legacy responses.

The prompt-edit round trip (`p`) already carries capacity through `ApprovePromptContext`
and `PendingApproveState`.

### 4. Docs

In `docs/reference/tui/agent-workflows.md`, under Custom Approval, change the `c` row to
"Edit capacity" and rewrite the **Capacity** bullet. It should say that Approve and Tale
set the coder's budget, that Epic and Legend set the budget of each launched agent, that
blank keeps the queue defaults, that `1` runs a default-weight agent alone, and that a
heavier agent's budget is raised to fit its weight.

### 5. `sase plan approve --capacity`

> [!decision] cli_flag Add `-c/--capacity N` in `src/sase/main/parser_plan.py`,
> validated with `validate_queue_capacity` like the option on `sase bead work`. Refuse
> it with `--kind commit`.
>
> - Live gates: pass it through `plan_approve_cli.py` and `plan_approve_pending.py` to
>   `execute_plan_approval_response`, which already accepts `capacity`.
> - Plans without a live gate: add `capacity` to `DirectApprovalRequest` and to
>   `compose_coder_prompt`, and pass it at every call site so the preview, the launch,
>   the standalone fallback and coder recovery agree. Use `set_prompt_queue_capacity`
>   there too, with the planner's inheritable weight for a session placement.
> - Test live approval and invalid or commit-only usage in the `test_plan_approve_cli*`
>   suites. In `test_plan_direct_approval*`, check that the preview and actual prompts
>   carry the capacity, including fallback and recovery.
> - Update the help text and examples, then run `just fix` to regenerate the CLI docs.

> [!decision] cli_flag = no Leave the CLI alone. `sase gate answer … -s capacity=N`
> works for tale gates through the new schema.

## Tests

- `tests/test_directive_edit_wait.py`: the helper adds a capacity, replaces an existing
  integer or multiplier, keeps `p=` and `w=`, and leaves fenced and disabled text alone.
  With capacity 1, `w=1.25` gives budget 2. With inherited weight 3, `%q(p=0, w=0)`
  keeps both zeros and budget 1. Invalid queue fields raise `DirectiveError`.
- `tests/test_axe_run_agent_exec_plan_followup_coder_prompt.py`: no capacity leaves the
  prompt byte-identical; a capacity adds one `%queue`; it combines with waits and with
  `%q(p=20)` in the additional prompt. A session weight of 2 with capacity 1 gives
  `%queue(capacity=2)` without an explicit weight.
- `tests/test_plan_gate_capacity.py`: replace the test that expects tales to reject
  capacity. Cover approve, approve plus commit, commit-only (dropped), a pre-upgrade
  tale gate, and the path from gate answer to coder prompt, following
  `test_tale_gate_wait_stamps_coder_successor_prompt` in `tests/test_plan_gate_wait.py`.
  Check that zero, a JSON float like `1.0`, or a valid capacity with duplicate `p=`
  fields leaves the gate pending without an acceptance receipt or archive.
- `tests/test_capacity_gate_to_admission.py`: a tale capacity reaches weighted
  admission.
- `tests/test_plan_gates.py`, `tests/test_plan_approval_actions.py` and
  `tests/test_plan_approval_responses.py`: update the tale schema and response
  expectations.
- `tests/test_approve_options_modal_state.py`: `c` opens the editor for Approve and
  Tale, the value is submitted, and it survives switching choices. These replace the
  "disabled for tale" and "stale capacity" tests.
- `tests/ace/tui/test_notification_plan_gate.py`: drive a Tale submission through Custom
  Approval so the test covers the parent modal's dismissal callback. Check
  `_DurablePlanApp`'s submitted request, both shared `input_data` without decisions and
  `option_inputs` for both selected options with decisions. Check the saved gate
  response separately with `_TrackedPlanApp`, which uses the fallback path. Cover the
  legacy `build_plan_approval_response` encoder for coder and commit-only results too.

## Finish

1. Run `just fix`, then `sase tool run check` (`decisions:guarded-recipes`,
   `decisions:check-full-is-explicit`). Run
   `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_plan_gate.py`
   and inspect the report. The goldens cover plan review, so verify Custom Approval
   itself with the modal tests.
2. After verification, record
   `sase bead return sase-27x -o done -s '…' -v '…' -e <existing SASE evidence ref>`.
   The host creates the commit after the turn, so its SHA is unavailable here. For `-v`,
   open a default-weight tale review, press `c` twice, enter `1` and approve. Check the
   coder's launch prompt for `%queue(capacity=1)`. In the summary, mention the existing
   `%q:N` workaround in Additional prompt or `sase plan approve --prompt`.
3. Use `/sase_final` with `bead_action: close` for the assigned bead and the message
   `feat(tui): set the coder's capacity when approving a tale` so the host closes it
   after committing (`decisions:host-owned-completion`,
   `decisions:handoffs-end-through-host-completion`). Do not edit the changelog or
   versions.
