---
tier: tale
title: Accept <N>x multipliers in sase bead work --capacity
goal:
  Bryan can run `sase bead work <epic> -c 0.6x`, and every phase and the lander get 0.6
  times the machine's limit as their capacity, worked out again while they wait.
size: medium
proposed_by: bbugyi200.athena.sase-298
proposed_with: claude/opus
bead: sase-298
create_time: 2026-12-30 10:39:30
status: wip
---

- **BEAD:**
  [sase-298](https://github.com/sase-org/sase--beads/blob/main/pages/sase-298/README.md)

# Plan: Accept `<N>x` in `sase bead work --capacity`

## Problem

`%q:0.6x` gives an agent 0.6 times the machine's `max_running_agents` limit. The CLI
option for the same setting takes whole numbers only:

```text
$ sase bead work <epic> -c 0.6x
sase bead work: error: argument -c/--capacity: %queue(capacity=...) requires a positive integer.
```

`sase bead work` is the only command with `-c/--capacity`. The Rust core already parses,
formats and admits multipliers, and `format_queue_directive` can already write one. Only
the Python code between the option and the prompt is limited to `int`.

## What the user will see

These examples assume a machine limit of 32.

| Command or output                | Today           | New                                                                                 |
| -------------------------------- | --------------- | ----------------------------------------------------------------------------------- |
| `-c 3`                           | works           | unchanged, including all output                                                     |
| `-c 0.6x`, `-c .6x`, `-c 0.60x`  | error           | every segment gets `%queue(capacity=0.6x)`                                          |
| `-c 0.6x -W 2`                   | error           | `%queue(capacity=0.6x, weight=2)`                                                   |
| Launch summary                   | —               | `Capacity: 0.6x of this machine's limit (32) = 19.2 units now`                      |
| Summary when an agent is heavier | —               | also `Capacity: requested 0.1x · <agent> raised to 4 (queue weight 4.0)`            |
| `--json`                         | `"capacity": 3` | `"capacity_multiplier": 0.6`, with no `capacity` key; a plain number is unchanged   |
| "Resume with" command            | `--capacity 3`  | `--capacity 0.6x`                                                                   |
| `-c 1.5`, `-c 150%`, `-c 0x`     | error, exit 2   | still an error with exit 2, now with the Rust message that explains the `<M>x` form |
| `-c 0.6x` on a task bead         | error           | the existing "only applies to epic plan bead or plan-file targets" error            |

## Design choices

- **The multiplier stays a multiplier.** It is written into each prompt as `0.6x`, never
  as the number it comes to at launch. Admission then follows a changed limit while an
  agent waits, the same as `%q:0.6x`.
- **No integer raise is written for a multiplier.** Admission already lifts a small
  capacity to the agent's weight on every poll. A number written at launch would go
  stale. The summary still reports the raise.
- **One value type instead of a second argument.** The capacity passes through about 14
  modules. A small `QueueCapacityMultiplier` type that prints as `0.6x` lets the
  existing parameter carry both forms, and mypy finds any place that still assumes an
  integer.
- **`capacity` in JSON stays an integer.** The multiplier gets its own key, matching the
  `queue_capacity` / `queue_capacity_multiplier` pair already stored for agents.
- **`<N>x` only, no percent form.** `%` and `p` suffixes stay errors.
- **No `sase-core` change.** Parsing, formatting and arithmetic all use existing Rust
  bindings, which follows `decisions:rust-core-required`.

## Changes

Read `cli_rules.md`, `macros.md`, `docs_writing.md` and `lint_and_test.md` with
`/sase_memory_read` before editing.

### 1. The value type (`src/sase/macro/queue_directive.py`)

- Add a frozen dataclass `QueueCapacityMultiplier(value: float)`. It rejects a value
  that `format_queue_capacity_multiplier` does not accept, and `str()` returns the
  canonical form (`0.6x`). Add `type QueueCapacity = int | QueueCapacityMultiplier`.
- Add `validate_queue_capacity_or_multiplier(value) -> QueueCapacity`. It returns an
  existing `QueueCapacityMultiplier` unchanged, because the value is validated more than
  once on its way through. It sends strings through `parse_queue_capacity_value`, so
  errors come from Rust. It passes everything else to `validate_queue_capacity`.
- Leave `validate_queue_capacity` integer-only. The approval dialog and gate depend on
  it.
- Let `format_queue_directive(capacity=...)` take either form. Keep its
  `capacity_multiplier` argument for current callers.
- Add a helper that returns the JSON fields for a capacity: `{"capacity": 3}`,
  `{"capacity_multiplier": 0.6}`, or `{}` when omitted.
- Use `queue_multiplier_units(multiplier, effective_limit) -> float | None` for the
  arithmetic. The approved plan for sase-292 adds this helper to the same file. If it is
  on master, use it. If not, add it with that name and contract: it calls the Rust
  binding `resolve_queue_capacity_multiplier`, and returns `None` for an invalid
  multiplier or for a limit that is missing, not finite or not above zero.

### 2. The option

- `src/sase/main/parser_bead_lifecycle_work.py`: parse with the new validator. Set the
  metavar to `N|Mx`, without angle brackets, because the generated docs would treat
  `<M>` as an HTML tag. Say in the help that `N` is a number of units of at least 1, and
  that `Mx` (for example `0.6x`) scales this machine's `max_running_agents` limit and is
  worked out again while an agent waits. Keep the notes about running alone. Add
  `sase bead work sase-64 --capacity 0.6x --yes` to the examples.
- `_validate_queue_args` in `src/sase/bead/cli_work_entry.py`: use the new validator.
- `src/sase/completion/kinds.py`: move the `capacity` hint from `int` to `text`. Only
  this option uses that name.

### 3. Pass it through the launch

- Widen `capacity: int | None` to `QueueCapacity | None` in the `src/sase/bead/`
  modules: `epic_launch.py`, `work_prompt.py`, `cli_work_handler_launch.py`,
  `cli_work_handler_publish.py`, `_cli_work_handler_shared.py`, and the
  `cli_work_from_plan*.py` and `_cli_work_from_plan*.py` files that carry it. Widen
  `segment_capacity` to `Mapping[str, QueueCapacity]` too.
- `build_epic_launch_argv` in `epic_launch.py`: validate with the new validator. `str()`
  already gives the right argument.
- The two "Resume with" builders already format the value with an f-string, so they need
  only the type.
- Use the JSON helper in the two places that write `capacity`: `to_json` in
  `cli_work_from_plan_types.py` and the success payload in `cli_work_entry.py`.
- Leave the approval modules (`_plan_approval_*.py`, `_plan_gate_*.py`, `plan_gate.py`)
  alone. They keep passing integers.

### 4. Preflight and summary (`src/sase/bead/work_queue_capacity.py`)

- Call `raise_capacity_to_weight` only for an integer. Author a multiplier as given.
- For a multiplier, read the current limit once with `get_max_running_agents()` and work
  out its units. Report an agent as raised when its weight is above those units. If the
  limit cannot be read, still launch: leave out the units and the raised lines.
  Admission handles an unreadable limit itself.
- Print the new `Capacity: 0.6x of this machine's limit (32) = 19.2 units now` line
  above any raised lines. Without a limit, print only
  `Capacity: 0.6x of this machine's limit`. Integers print nothing new.
- Fix the conflict check for macros. `_authored_fields` reads only an integer, so a
  macro that sets `%q:1.5x` is reported today as
  `Duplicate %queue capacity assignment is not allowed`. Read the multiplier as well, so
  the error is the normal one:
  `authors %queue(capacity=1.5x) which conflicts with --capacity 2`.
- Update the module docstring.

### 5. Docs and generated files

- `docs/reference/work-units/bead-work.md`: describe both forms next to the current `-c`
  text, with the `0.6x` example, the summary line and the JSON key.
- `docs/reference/runner-slots.md` and `docs/reference/config/agents-and-runners.md`:
  where each names `--capacity N`, say that it also takes `<M>x`.
- `docs/reference/work-units/bead-tui.md` stays as it is. The approval dialog still
  takes a positive integer.
- Run `just fix` for `docs/reference/cli/bead.md`, and
  `tools/sync_completion_spec --write` for the completion snapshot. Do not edit either
  by hand.

## Tests

- **Validator** (`tests/test_queue_directive.py`): `0.6x`, `.6x`, `0.60x`, `2x` and `3`
  parse. An already parsed value comes back unchanged. `0x`, `1.125x`, `1.5`, `1.5X`,
  `150%`, `x`, `0`, an empty string, `True` and a bare float are rejected. `str()` is
  canonical. `validate_queue_capacity("1.5x")` still fails.
- **Parser**: `-c 0.6x` and `-c .6x` parse through `create_parser()`, and a bad value
  exits 2 before the code-swap lock.
- **Every segment** (`test_cli_work_epic_launch.py`): add `0.6x` alone, with weight 4
  and with weight 0.25 to the stamping test. Check that each segment has exactly one
  `%queue(`, that it keeps `0.6x`, and that the JSON has `capacity_multiplier` and no
  `capacity`.
- **Preflight** (`test_work_queue_capacity.py`), with the limit patched: `0.6x` at 32
  raises nothing. `0.1x` with a phase weight of 4 is reported as raised to 4 while the
  segment still says `0.1x`. An unreadable limit still resolves. The conflict message is
  right for a macro multiplier against an integer option, and for a macro integer
  against a multiplier option.
- **Plan files and retries**: `0.6x` survives in `build_epic_launch_argv`, in both
  "Resume with" builders, in the failure notification from `finish_epic_launch`, and in
  the plan-file JSON. Feed the argv back through the real parser and check that it gives
  the same value.
- **Task target**: `0.6x` on a standalone task gives the existing error.
- **Admission**: extend `tests/test_capacity_gate_to_admission.py` with one case that
  takes a rendered `0.6x` segment through directive parsing to the admission limit. It
  must give 12 at a limit of 20 and 6 when the limit drops to 10.
- Existing integer tests must pass with no changed expectations.

## Verification

1. Run the targeted test files, with independent files at the same time.
2. Pick an open epic and run `sase bead work <epic> -c 0.6x --dry-run` with this
   checkout's build. Check the `Capacity:` line against the real limit. Use `--dry-run`
   only, so nothing launches.
3. Run `just fix`, then `sase tool run check`. Do not run `just check-full`
   (`decisions:check-full-is-explicit`).
4. Use `/sase_new_task` to file the follow-up under "Out of scope".
5. Record the return with
   `sase bead return sase-298 -o done -s '…' -v '…' -e <evidence>`. Bryan's check is the
   dry run in step 2. Then run `sase bead close sase-298 --note "…"`.

## Out of scope

- **The approval dialog's capacity field.** It launches epics with the same option but
  still takes whole numbers. It has its own integer-only gate schema, and it also sets
  the capacity of tale coders. File this as a feature task bead.
- How multipliers look in the TUI, which sase-292 covers.
- What `%q` accepts, and how admission resolves a multiplier.
