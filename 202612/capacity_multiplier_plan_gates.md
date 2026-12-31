---
tier: tale
title: Accept <N>x capacity multipliers in plan gates
goal:
  When Bryan approves a tale, epic or legend, he can set its capacity to `0.6x`. The
  coder or the bead work agents then get 0.6 times the machine's limit, worked out again
  while they wait.
size: medium
proposed_by: bbugyi200.athena.sase-29o
proposed_with: claude/opus
bead: sase-29o
create_time: 2026-12-30 20:07:16
status: wip
---

- **BEAD:**
  [sase-29o](https://github.com/sase-org/sase--beads/blob/main/pages/sase-29o/README.md)

# Plan: Accept `<N>x` capacity in plan gates

## Problem

`%q:0.6x` and `sase bead work -c 0.6x` both give an agent 0.6 times the machine's
`max_running_agents` limit. A plan gate does not accept it. In the approval dialog,
pressing `c` twice opens the capacity editor, and typing `0.6x` there gives an error.
The gate's own schema also allows only an integer, so
`sase gate answer -s capacity=0.6x` fails too.

The hard parts already exist. The Rust core parses, formats and admits multipliers.
sase-298 added `QueueCapacityMultiplier` and `validate_queue_capacity_or_multiplier`,
and its epic launch command already carries a multiplier. What is left is the Python
code between the reviewer's answer and either the epic launch or the coder's prompt.

Task bead sase-29e, filed as a follow-up to sase-298, asks for the same change. This
plan finishes both.

## What the user will see

These examples assume a machine limit of 32.

| Where                                       | Today        | New                                                                 |
| ------------------------------------------- | ------------ | ------------------------------------------------------------------- |
| Capacity editor, `3` or blank               | works        | unchanged                                                           |
| Capacity editor, `0.6x`, `.6x`, `0.60x`     | error        | accepted, and always shown as `0.6x`                                |
| Capacity row in Custom Approval             | `3`          | `0.6x (19.2 units now)`, or just `0.6x` if the limit cannot be read |
| Capacity editor, `0x`, `1.5`, `150%`        | error        | still an error, now with the Rust message that explains `<M>x`      |
| Approve a tale with `0.6x`                  | not possible | the coder's prompt starts with `%queue(capacity=0.6x)`              |
| Approve an epic or legend with `0.6x`       | not possible | the launch runs `sase bead work … --capacity 0.6x`                  |
| `sase gate answer … -s capacity=0.6x`       | error        | works, and `-s capacity=3` still sends the integer `3`              |
| `0.6x` on a gate created before this change | error        | a clear refusal, and the gate stays pending                         |

## Design choices

- **One `capacity` field that holds `3` or `"0.6x"`.** This applies to the gate's input,
  its stored result and the approval response. A reviewer types the same thing as in
  `%q` and `-c`, and two fields cannot disagree. The launch summary from
  `sase bead work --json` keeps its separate `capacity_multiplier` key. That is output,
  and this is input.
- **Typed in Python, plain in JSON.** Function arguments and dataclasses carry
  `QueueCapacity` (`int | QueueCapacityMultiplier`). Every dict that becomes JSON holds
  the integer or the string. `QueueCapacityMultiplier` is not JSON-serializable, so a
  missed conversion fails loudly.
- **The multiplier stays a multiplier.** It is never turned into units before admission,
  so a changed limit takes effect while an agent waits. Admission already lifts a small
  budget to the agent's weight.
- **Rust decides what is valid.** The schema's string pattern checks only the rough
  shape, and `validate_queue_capacity_or_multiplier` does the rest
  (`decisions:rust-core-required`). No `sase-core` change is needed.
- **Bad values are refused while the gate is still pending**, for epics as well as
  tales.

## Changes

Read `ace.md`, `tui.md`, `tui_perf.md`, `docs_writing.md` and `lint_and_test.md` with
`/sase_memory_read` before editing.

### 1. Gate schema and shared helpers

- `src/sase/_plan_gate_shared.py`
  - Change `PLAN_GATE_CAPACITY_SCHEMA` to `"type": ["integer", "string"]`. Keep
    `minimum` and `maximum`, which apply only to numbers, and add a `pattern`, which
    applies only to strings: digits and dots, then `x`, then the end of the input. End
    it with `(?![\s\S])` instead of `$`, for the reason given in
    `notification_gates/model_inputs.py`. A string such as `"3"` must not match.
    `_TALE_CAPACITY_SCHEMA` in `plan_gate.py` builds on this and needs no other change.
  - `plan_gate_optional_capacity` uses `validate_queue_capacity_or_multiplier` and
    returns `QueueCapacity | None`.
  - Add one helper that turns a `QueueCapacity` into its JSON value (`3` or `"0.6x"`).
  - Add one helper that reads a stored value back. An integer comes back as it is, and a
    multiplier string comes back as `QueueCapacityMultiplier`. Anything else gives
    `None`, including `True`, `1.0` and `"1"`, as today.

### 2. Gate answer path

- `src/sase/_plan_gate_command.py` and `src/sase/_plan_approval_protocol.py`: widen the
  types. `_add_optional_queue_fields` writes the JSON value.
- `src/sase/_plan_gate_envelope.py`: replace `_capacity_from_approve_result` with the
  shared reader. Delete the later block that sets `translated["capacity"]` a second
  time. `_add_optional_queue_fields` has already set it, and a typed value would break
  the JSON.
- `src/sase/_plan_approval_response.py`: put the JSON value in `input_data`. Widen the
  types here, in `plan_approval_actions.py` and in `_plan_approval_epic.py`.
- `src/sase/notification_gates/adapter_plan.py`
  - Replace `_capacity_from_launch_result` with the shared reader.
  - In `preflight_plan_queue`, check the capacity before the early return for epics.
    Today a bad epic capacity can pass the schema and fail only after the decision is
    accepted. An epic capacity of `-1` is still refused before the gate is used, but its
    error code changes from `schema_validation_failed` to `invalid_request`, which tales
    already use.
  - Refuse a multiplier when the gate's stored schema allows only an integer. The
    message says that this gate was created before `<N>x` was supported, and to use a
    whole number or create the gate again. `GateAdapter.preflight_decision` already
    receives the envelope that holds the schema.
- `src/sase/notification_gates/cli_answer_inputs.py`: `-s` turns text into a number only
  when the property has one type. For a property that allows both an integer and a
  string, keep the text if the schema accepts it. Otherwise, send a whole number as an
  integer. Other gates that allow both types keep their current behavior.

### 3. Coder prompt

- `src/sase/llm_provider/_plan_utils.py`: read `capacity` with the shared reader and
  widen the field.
- `set_prompt_queue_capacity` in `src/sase/macro/_directive_edit_wait.py`: accept a
  `QueueCapacity`. Pass a multiplier on as `capacity_multiplier`, and skip
  `raise_capacity_to_weight` for it. It replaces any budget in **Additional prompt** and
  keeps the priority and weight, the same as an integer.
  `_run_agent_exec_plan_accept_coder.py` needs no logic change.

### 4. Approval dialog

- `src/sase/ace/tui/modals/approve_options_modal.py`
  - The capacity editor, `_canonical_capacity` and the result types accept a
    `QueueCapacity`. Reopening the editor shows `0.6x`.
  - New editor hint: "Units, such as 3, or a multiple of this machine's limit, such as
    0.6x. A budget of 1 runs weights of 1 or more alone. Blank keeps queue defaults."
  - Show the current units in the Capacity row, using `queue_multiplier_units`. Read
    `get_max_running_agents()` in the worker thread that already loads the weight
    defaults, never while drawing. If it cannot be read, show just `0.6x`.
- Widen the types in `plan_approval_results.py`, `plan_approval_decisions.py`,
  `plan_approval_modal_controls.py`, `actions/agents/_types.py` and
  `actions/agents/_notification_modals.py`.
- `_notification_plan_gate_submit.py` and `_notification_plan_response.py`: write the
  JSON value into the submitted input and the legacy response.

### 5. Docs

- `docs/reference/tui/agent-workflows.md`, **Capacity** entry: both forms, and the units
  shown in the row.
- `docs/reference/work-units/bead-tui.md`: replace "A positive integer sets
  `--capacity N`" with both forms.

## Tests

Existing integer tests keep their expectations, apart from the exact-schema test in
`tests/test_plan_gates.py` and the epic `-1` error code described above.

- **Gate command and schema** (`test_plan_gate_capacity.py`, `test_plan_gates.py`): for
  a tale, an epic and a legend, `0.6x` reaches the input, the stored result and the
  translated response as the string `0.6x`. `0.60x` is stored in the result as `0.6x`.
- **Refused before the gate is used**, for a tale and an epic: `0x`, `1.125x`, `1.5`,
  `1.5X`, `150%`, `"3"` as a JSON string, `True` and `1.0`. The gate stays pending with
  no receipt.
- **Older gate**: with an integer-only schema, `0.6x` gets the new message and the gate
  stays pending, while `3` still works.
- **`sase gate answer -s`**: `capacity=0.6x` and `capacity=3` work. A custom gate
  property that allows both types without a pattern still receives `"007"` as text.
- **Epic launch** (`test_plan_approval_actions_epic.py`): the launch command and both
  resume hints say `--capacity 0.6x`.
- **Coder prompt** (`test_directive_edit_wait.py`,
  `test_axe_run_agent_exec_plan_followup_coder_prompt.py`): `0.6x` gives exactly one
  `%queue(`, replaces `%q:7` and `%q(1.5x)`, keeps priority and weight, and is not
  raised for a heavy coder.
- **Admission** (`test_capacity_gate_to_admission.py`): a tale and an epic gate answered
  with `0.6x` reach admission with a budget of 12 at a limit of 20, and 6 at a limit
  of 10.
- **Dialog** (`test_approve_options_modal_state.py`, `test_notification_plan_gate.py`):
  `0.6x` can be entered and submitted for all four choices. It survives reopening the
  editor and the edit-prompt round trip. The row shows `0.6x (19.2 units now)` with the
  limit patched to 32, and `0.6x` when reading it fails. The submitted request survives
  `json.dumps`, with and without plan decisions.
- **Legacy response** (`test_tui_plan_epic_approval.py`,
  `test_plan_approval_responses.py`): `0.6x` is written as a string and read back as a
  multiplier.
- **Snapshot**: add a `("c", "c")` case to the custom approval test in
  `test_ace_png_snapshots_plan_gate.py`, so the new hint is checked at its real width.

## Verification

1. Run the targeted test files, with independent files at the same time.
2. Run `just fix-tui-screenshots` for the custom approval snapshots only. Expect one new
   image and no changes to the two existing ones. Look at the new image.
3. Run `just fix`, then `sase tool run check`. Do not run `just check-full`
   (`decisions:check-full-is-explicit`).
4. Record the return with
   `sase bead return sase-29o -o done -s '…' -v '…' -e <evidence>`. Bryan's check:
   restart the TUI, open a newly created plan gate, press `c` twice, enter `0.6x`, and
   approve. The coder's prompt then starts with `%queue(capacity=0.6x)`.
5. Close sase-29o with `sase bead close sase-29o --note "…"`.
6. Read sase-29e again. If it still asks only for this change and nobody has started it,
   close it with a note that names sase-29o. Otherwise, add a note saying what is done.

## Out of scope

- A `--capacity` option for `sase plan approve`. It has no capacity or weight option
  today.
- Showing when a multiplier will be lifted to the agent's weight. The dialog does not
  show that for whole numbers either.
- What `%q` accepts, and how admission works out a multiplier.
