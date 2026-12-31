---
tier: tale
title: Round queue capacity shares up to a whole unit
goal:
  A share of the machine limit, such as `%q(5/8)` or `%q:0.6x`, always comes to a whole
  number of units, rounded up. Admission and nodes use that same share budget before any
  lift to the agent's weight or cap on a role budget.
size: small
decisions:
  macros_memory:
    ask: Correct the rounding rule in the macros memory note?
    default: true
    memory:
      - macros.md
    corrects: rounds to hundredths of a unit (minimum 0.01 for a positive limit)
    answer: true
proposed_by: bbugyi200.athena.sase-2ae--review
proposed_with: codex/gpt-6.3-astra
bead: sase-2ae
decided_by: reviewer
decided_via: tui
create_time: 2026-12-31 18:57:29
status: wip
---

- **BEAD:**
  [sase-2ae](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2ae/README.md)

# Plan: Round queue capacity shares up to a whole unit

Task bead: `sase-2ae`.

## What happens today

A queue budget can be a share of the machine's `max_running_agents` limit: a multiplier
(`0.6x`) or a fraction (`5/8`). The Rust function `resolve_queue_capacity_multiplier`
turns the share into units and rounds to **hundredths**, not down. The result looks like
a floor in two places:

- **Admission.** A budget of 17.5 admits only 17 one-unit agents.
- **The Agents header.** `_queue_lanes.py` applies its own `floor`, so 17.5 shows as
  `c17`.

Nodes show the result in hundredths. The bead's memory of `19.2` is right: `0.6x` at a
limit of 32 shows as `c0.6x=19.2` on the row and `own limit 19.2 = 0.6x of 32` in the
detail pane.

The bead's example does not quite add up: `5/8` of 20 is 12.5, not 17.5. The rule is the
same either way, and the tests cover all three readings:

| Share | Limit | Exact | Today, one-unit agents | After |
| ----- | ----- | ----- | ---------------------- | ----- |
| `5/8` | 20    | 12.5  | 12                     | 13    |
| `7/8` | 20    | 17.5  | 17                     | 18    |
| `5/8` | 28    | 17.5  | 17                     | 18    |

## Design

**Change the one Rust function.** Shared behavior belongs in sase-core
(`decisions:rust-core-required`), and everything already gets its number there:

- agent admission, proc dispatch and the `runner_admission_limit` in
  `sase agent list -j`
- row, clan and queue-ladder badges
- the detail pane's `Queue:` field
- the wait and approval dialogs
- the `sase bead work` summary
- `sase role list`

Python must not round a share again, so the header's own `floor` goes away.

**Take the ceiling of the exact ratio.** `0.28 * 25` is `7.000000000000001` in floating
point, and a plain ceiling would turn it into 8. Even multiplying the recovered
numerator by the limit first can lose a remainder in `f64` once the product exceeds
`2^53`. The resolver already has a `u128` path for whole limits. Use it for decimal
multipliers as well as fractions. The product of a `u32` numerator and a `u64` limit
fits in `u128`. Keep the existing `f64` interface, whose inputs and outputs cannot
distinguish every integer above `2^53`.

**What stays the same:**

- **Stored and displayed shares.** `5/8` is still stored as `0.625` and still follows
  the live limit on each poll. Only the resolved units change.
- **The lift to an agent's weight.** A budget smaller than the agent's weight still
  rises to exactly that weight, even a fractional one. Rounding that up would let
  `%q(1, w=1.25)` start beside other work, although a budget of 1 means "run alone".
- **The cap on role budgets.** They still stop at the machine limit.
- **`default_agent_room`.** It counts whole agents that fit in the free space, so it
  must keep rounding down.

A share of a positive limit now comes to at least 1 unit. The old minimum was 0.01.

## Steps

### 1. sase-core

Open the linked repo with `sase repo open sase-core` and read its `AGENTS.md` view
first.

In `crates/sase_core/src/queue_directive.rs`, simplify
`resolve_queue_capacity_multiplier`:

- Keep returning `None` for an invalid share and for a negative or non-finite limit.
- Keep the zero-limit return of 0 for a valid share. For whole limits below
  `u64::MAX as f64`, drop the `denominator != 100` restriction. Compute
  `(u128::from(numerator) * effective_limit as u128).div_ceil(u128::from(denominator))`
  and only then cast to `f64`. Remove all scaling and rounding of the result to
  hundredths.
- For fractional or larger limits keep a floating-point fallback. Multiply by the
  numerator, divide by the denominator, reject non-finite results and take the ceiling
  with a minimum of 1 for a positive limit.
- Update the doc comment and explain why the integer path matters.

Update the tests that pin the old numbers:

- `queue_directive.rs`:
  - `fractions_survive_json_and_float_drift` expects `(n * 20).div_ceil(d) as f64`. Give
    `n` an unsigned type such as `u32` so Rust can resolve the method.
  - `fraction_budgets_round_after_applying_the_live_limit` gets whole numbers. Add rows
    for the table above, `0.28x` of 25 = 7 and `500/999` of 2 = 2 (rounding to
    hundredths first would give 1). The separate `0.625` × `2.5` assertion becomes 2.
    Use a weight of 3.25 in the lift case so it still exceeds the new budget of 3.
  - Check `40000000.01x` of `2_500_001` = `100_000_040_025_001`. Both the limit and
    answer fit exactly in `f64`, but floating-point multiplication loses the final
    hundredth and gives one unit too few.
  - `capacity_multiplier_helpers_validate_format_and_resolve` and
    `persisted_multiplier_resolves_at_admission_and_reauthors` change 7.5 to 8, 2.5 to 3
    and 3.45 to 4.
- `runner_capacity/tests/waiters.rs`:
  `multiplier_capacity_resolves_for_waiters_and_preserves_legacy_behavior` gets the same
  new values. Use weight 8.25 for its heavy waiter. The rounded budget is now 8, so
  checking admission at 8.25 on idle and refusal with 0.25 occupied verifies that
  admission still lifts to the exact fractional weight.
- `sase_core_py/src/editor_completion/tests/surfaces.rs`: two 7.5 assertions become 8.

### 2. sase code

- `src/sase/ace/tui/widgets/_queue_lanes.py` keeps unresolved lanes unchanged. For a
  resolved share, `_header_explicit_lane` uses the full whole-unit count as the label,
  keeps the count and `over_limit`, and clears `units` so the header draws `c13` only
  once. Use the same integer spelling as fixed budgets when merging lanes.
  `format_capacity_value` abbreviates values from a billion to six significant digits,
  which would merge distinct budgets. Keep the original lanes for tooltips and the
  inspector.
- `src/sase/macro/queue_units.py`: the `queue_multiplier_units` docstring says the
  product is rounded up to a whole unit.
- `src/sase/ace/tui/widgets/prompt_panel/_agent_queue_field.py`: the `_own_limit_text`
  docstring example becomes `own limit 20 = 0.6x of 32`.

### 3. sase tests

These tests pin old numbers:

| File                                                              | Change                                                                                 |
| ----------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `tests/test_queue_directive.py`                                   | Unit and admission tables; add the three rows above and `0.28` of 25                   |
| `tests/test_runner_slots.py`                                      | 7.5 becomes 8. In the fraction test, 12.5 becomes 13 and the waiter now fits           |
| `tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py` | Known limit of 5 gives `c1.5x=8` and `own limit 8`. Change `c1.15x=3.45` to `c1.15x=4` |
| `tests/ace/tui/widgets/test_agent_queue_field.py`                 | `own limit 19.2` becomes `own limit 20`                                                |
| `tests/ace/tui/widgets/test_queue_lanes.py`                       | Header counts: `0.6x` of 32 joins `c20`, `0.6x` of 8 joins `c5`                        |
| `tests/test_approve_options_modal_state.py`                       | `19.2 units now` becomes `20 units now`                                                |
| `tests/test_bead/test_cli_work_epic_dry_run.py`                   | `3.2 units now` becomes `4 units now`                                                  |
| `tests/test_bead/test_work_queue_capacity.py`                     | `19.2 units now` becomes `20 units now`                                                |

Keep these cases covered as the numbers change.

- At a limit of 32, `0.1x` now gives 4 units. A weight of 4 needs no lift. In
  `test_agent_queue_field.py`, expect `needs 4 units · own limit 4 = 0.1x of 32`. In
  `test_cli_work_epic_dry_run.py`, check that weight 4 produces no raise lines and keep
  the summary ordering and per-segment raise checks with weight 5. In
  `test_work_queue_capacity.py`, use a limit of 24 for
  `test_a_multiplier_reports_a_raise_without_writing_it` so the role and macro cases
  still lift a budget of 3 to 4.
- Keep a blocked case in
  `test_fraction_waiter_tracks_live_limit_without_rewriting_the_budget`. At a limit of
  19 the budget is 12, so a one-unit waiter behind 12 occupied units still waits. At 20
  it fits exactly.
- In `test_queue_lanes.py`, two tests describe a floored share that stops being gold
  (`test_header_gold_follows_displayed_whole_units` and
  `test_folded_star_turns_blue_when_floored_multiplier_no_longer_exceeds_limit`). That
  case no longer exists. Make them assert the new behavior: `1.05x` of 8 is a gold `c9`,
  and a folded pool that contains it is gold. Check that two distinct large unit counts
  such as `1000000001` and `1000000002` stay separate in the header.
- In `test_queue_capacity_multiplier_display.py`, add the bead's case: a queued row with
  `5/8` at a limit of 20 shows `c5/8=13`, and its detail pane shows
  `own limit 13 = 5/8 of 20`. Keep the unknown-machine-limit test's explicit
  `runner_admission_limit=7.5` unchanged. It displays a supplied snapshot verbatim.
- In `tests/test_capacity_gate_to_admission.py`, add `(32, 20.0)` to the limits in
  `test_gate_multiplier_admits_against_the_live_limit`. It proves that real admission
  uses the rounded budget.

### 4. Docs

Change these Reference passages in place. Do not touch blog posts.

- `docs/reference/macros/directive-launch.md`: this is the main statement of the rule.
  Each poll multiplies the limit by the exact share and rounds up to a whole unit.
  `20/32` gives 20 units at a limit of 32, and 13 at a limit of 20, enough for thirteen
  one-unit agents.
- `docs/reference/runner-slots.md`: `7.5` becomes `8`, `c1.5x=7.5` becomes `c1.5x=8`,
  and `own limit 19.2` becomes `own limit 20`. Where it says "the product", say it is
  rounded up.
- `docs/reference/config/agents-and-runners.md`: at a limit of 5, `%q:1.5x` allows 8
  units and `%q(3/4)` allows 4.
- `docs/reference/tui/agent-workflows.md`: `19.2 units now` becomes `20 units now`.
- `docs/reference/tui/agents-tab-grouping.md`: the header paragraph no longer says
  "rounded down and at least 1", and the badge paragraph no longer says "plain product".

### 5. Memory

> [!decision] macros_memory In `sase/memory/macros.md`, replace the sentence about
> rounding to hundredths with: each poll applies the exact share to the live
> `max_running_agents` limit, then rounds up to a whole unit. Follow
> `/sase_memory_write`, then run `sase memory init`.

### 6. Verify

1. In sase-core, run `just fmt`, then `sase tool run check`.
2. In sase, let the setup step rebuild `sase_core_rs` from the changed sase-core
   checkout. Then run `just fix` and the test files listed above.
3. Search both repos for leftover old numbers and wording including `19.2`, `7.5`,
   `12.5`, `3.45`, `3.2 units now`, `hundredths` and `rounded down`. The input
   multiplier still supports hundredths.
4. Run
   `just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_agents.py`.
   The share fixtures already come to whole units, so no golden should change. Treat a
   difference as a bug, not as a golden to update.
5. In sase, run `sase tool run check`.

Declare both repos in the same final declaration. The host commits sase-core first and
writes its SHA into `sase-core-revision.txt`, so do not edit that file by hand.

### 7. Close the bead

Record the return first, because the close is refused without one:

```bash
sase bead return sase-2ae -o done -s '<what changed>' -v '<how Bryan checks it>' -e <ref>
sase bead close sase-2ae --note "<what you verified>"
```

If no commit exists yet to cite, use `-n '<reason>'` in place of `-e`. For the check,
point Bryan at a queued agent with `%q(5/8)`: at a limit of 20 its row reads `c5/8=13`.
The summary should mention that `5/8` of 20 is 12.5, not 17.5.

## Rollout

Each waiting agent checks admission in its own process. An existing waiter may still use
the old rule while a newer process considers it eligible and defers to it in queue
order. Use a newly launched waiter to verify the change. The TUI and service host pick
up the new rule when they restart with the updated core.
