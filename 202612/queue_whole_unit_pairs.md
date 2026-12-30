---
tier: tale
title: Count `<N>x` capacities as whole units in the queued breakdown
goal:
  The Agents header groups queued agents by the whole number of units they wait on, so
  an agent on `0.5x` at a machine limit of 32 is counted under `c16` with the agents
  that set 16.
size: small
proposed_by: bbugyi200.athena.sase-29a--review
proposed_with: codex/gpt-6.3-astra
bead: sase-29a
create_time: 2026-12-30 18:02:43
status: wip
---

- **BEAD:**
  [sase-29a](https://github.com/sase-org/sase--beads/blob/main/pages/sase-29a/README.md)

# Plan: Count `<N>x` capacities as whole units in the queued breakdown

## Problem

The earlier run on this task (`sase-27u`, commit `d2ed199bf5`) landed. The header now
starts its breakdown with the agents on the machine limit: `8 queued (2 c8, 1 c7, ...)`.

Agents that set a multiplier are still counted apart. Six queued agents at a machine
limit of 32 (two with no capacity, then `1x`, `0.6x`, `0.5x` and `16`) give:

```
6 queued (2 c32, 1 c1x=32, 1 c0.6x=19.2, 1 c0.5x=16, 1 c16)
```

`1x` is the machine limit, and `0.5x` is 16. The header should count them there:

```
6 queued (3 c32, 1 c19, 2 c16)
```

We can and should fix this. `capacity_queue_lanes` groups by authored budget label.
Today `_header_queue_lanes` only merges an explicit label with the default group when it
matches the machine limit exactly. A multiplier already carries its units when the
effective limit is known, including during a temporary override.

## What the user will see

These examples use the full breakdown and default weights.

| Machine limit | Queued agents                 | Header today                               | New header                             |
| ------------- | ----------------------------- | ------------------------------------------ | -------------------------------------- |
| 32            | none set, none set, `1x`      | `3 queued (2 c32, 1 c1x=32)`               | `3 queued (3 c32)`                     |
| 32            | `0.5x`, `16`                  | `2 queued (1 c0.5x=16, 1 c16)`             | `2 queued (2 c16)`                     |
| 32            | `20`, `0.6x`, `19`            | `3 queued (1 c20, 1 c0.6x=19.2, 1 c19)`    | `3 queued (1 c20, 2 c19)`              |
| 20            | `0.6x`, `0.6x`, `3`           | `3 queued (2 c0.6x=12, 1 c3)`              | `3 queued (2 c12, 1 c3)`               |
| 8             | none set, `1.5x`, `12`        | `3 queued (1 c8, 1 c1.5x=12, 1 c12)`       | `3 queued (1 c8, 2 c12)`, `12` in gold |
| 8             | `0.1x`, `1`                   | `2 queued (1 c0.1x=0.8, 1 c1)`             | `2 queued (2 c1)`                      |
| 8             | `6`, `5`, `0.6x`, `0.5x`, `3` | `5 queued (1 c6, 1 c5, 1 c0.6x=4.8, 2 c*)` | `5 queued (1 c6, 1 c5, 2 c4, 1 c3)`    |
| unknown (0)   | `0.6x`, `3`                   | `2 queued (1 c3, 1 c0.6x)`                 | `2 queued (1 c3, 1 c0.6x)`             |

Joining can eliminate a `c*` pool. In the five-agent example, 4.8 and 4 both count under
`c4`, so all four labels fit. The total stays the same. When the limit is unknown, the
header still omits default waiters from the pairs but counts them in the total.

## Design choices

- **Round down.** The core gives 19.2 units for `0.6x` of 32. Agents that weigh whole
  units can fill 19 of those and never 20, so `c19` describes the wait and `c20` would
  overstate it. The core already rounds to two decimals, so 12 never arrives as 11.99.
- **Never below `c1`.** A product under 1 counts as `c1`. `c0` already means a legacy
  drain capacity, which is a different thing.
- **Only the header converts.** It is a one-line summary. Rows and the queue ladder keep
  `c0.6x=19.2`, and so do the cap chip tooltip and the inspector heading, which open
  from the same row. They already keep `default` apart from an explicit `c8`, so they
  stay the place to see what was written.
- **Gold follows the number drawn.** A converted pair is gold when its whole number is
  above the machine limit. `1.05x` of 8 is 8.4, draws as `c8`, and is not gold.
- **Use the product before any increase for weight.** A `%q:1` agent of weight 4 is
  counted as `c1` today, and a multiplier is treated the same way.
- **No `sase-core` change.** Rust still computes the units. This only decides how one
  line is drawn, which fits `decisions:rust-core-required`. No admission or ordering
  changes.

## Changes

Before editing, read `ace.md`, `tui.md`, `tui_perf.md`, `tui_screenshot.md`,
`docs_writing.md` and `lint_and_test.md` with `/sase_memory_read`.

### 1. Give multiplier groups the machine limit

In `src/sase/core/runner_slots/_capacity_queue_lanes.py`, set `CapacityQueueLane.limit`
on multiplier groups as well as the default group. Integer groups keep `None`. The
header needs it to decide gold when nobody is on the default. Update the docstring.
Grouping, `units` and order stay as they are, because the tooltip and inspector use
them.

### 2. Convert and join in the header

In `src/sase/ace/tui/widgets/_queue_lanes.py`, in `_header_queue_lanes`:

- For each explicit multiplier with resolved `units` and `limit`, use
  `str(max(1, math.floor(units)))` as its header label. Clear `units` on the header copy
  and recompute `over_limit` by comparing the whole number to `limit`. An unresolved
  multiplier keeps its original label and color.
- Merge all explicit groups with the same resulting label, even when separated. Add
  counts and combine the recomputed gold flags with OR. Keep the first position for each
  label. The input sorts by maximum admission limit, which can include a weight
  increase, so equal displayed budgets need not be adjacent.
- Keep the existing machine pair first only when there are default waiters and a known
  limit. Absorb any matching explicit count there. Without default waiters, a converted
  `1x` participates in folding like an explicit integer.
- Call `fold_queue_lanes` on the remaining merged groups. Leave that function and
  `append_queue_lanes` unchanged so the inspector and tooltip keep authored labels.

`queue_breakdown_text` is cached by `AgentInfoPanel`, and `units` and `limit` take part
in equality, so a changed limit still redraws the header. No other file needs an edit.

### 3. Docs

- `docs/reference/tui/agents-tab-grouping.md`, the paragraph on the queued split: a
  multiplier counts under its whole number of units, rounded down and at least 1. Use
  `0.5x` joining `c16` at a limit of 32 as the example. Replace "Labels and colors match
  the row badges" with the header's gold rule. Explain that pooling counts distinct
  labels left after joining and that the cap chip tooltip and the inspector keep the
  written form.
- `docs/reference/tui/agent-row-glyphs.md`, `cN` row: in the header's queued count, a
  multiplier appears as a plain `cN`.
- The help popup stays true (`3 c6`, "Queued agents with that budget").

## Tests

- `tests/ace/tui/widgets/test_queue_lanes.py`:
  - Use snapshot waiters with real `admission_limit` values (see `_waiters` in
    `tests/test_capacity_queue_lanes.py`). Check each table row through
    `capacity_queue_lanes` and the header in full and folded modes. The pairs sum to the
    total in these examples. The five-agent case folds to `5 queued (5 c*)`.
  - At 8, give `0.25x` weight 7 and queue it with `6` and `2` at normal weight. Expect
    `3 queued (2 c2, 1 c6)`. This catches both grouping by the raised admission limit
    and joining only adjacent labels.
  - Check gold for `1.5x` at 8, and not for `1.05x` at 8, with and without an agent on
    the default. With just `1.05x` and `7`, the star in the folded `2 c*` changes from
    gold to blue because neither displayed number exceeds 8.
  - `0.1x` beside a legacy `c0` stays a separate `c1`.
  - Supply both limit and units in the redraw test. Changing the limit from 20 to 10
    redraws `2 c12` as `2 c6`.
  - Give `_MULTIPLIER` and the `1x` case their units and limit. Header assertions use
    `c12` and a merged `3 c8`. The shared `_MULTIPLIER` fixture also feeds the direct
    folding tests, where it must render as `c1.5x=12`. The row parity test exercises
    `append_queue_lanes`, so clarify its docstring and keep that parity. Tooltip and
    inspector text stays unchanged.
- `tests/test_capacity_queue_lanes.py`: multiplier groups carry the limit, integer
  groups do not. Update the comment that says `c1x` and `c6` keep separate labels: that
  is still true here, and the header joins them.
- `tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py`: the header
  assertion becomes ` (1 c12)`. The ladder still says `c1.5x=12`.
- Snapshot assertions: `(1 c8, 1 c12, 3 c6, 2 c5, 2 c*)` in
  `test_ace_png_snapshots_launch_context_bar.py` (give that hand-built group
  `limit=8.0`), and `3 queued (2 c12, 1 c3)` in `test_ace_png_snapshots_agents.py`. The
  row and ladder assertions there stay `c0.6x=12`.

## Verification

1. Run the three targeted test files above, plus `tests/ace/tui/test_queue_lanes_row.py`
   and `tests/test_capacity_snapshot_parity.py`. They are independent, so run them at
   the same time.
2. Run `just fix-tui-screenshots --` for
   `test_launch_context_bar_queue_lanes_png_snapshot` and
   `test_multiplier_capacity_units_png_snapshot`. Expect two changed images,
   `launch_context_bar_queue_lanes_180x40` and
   `agents_multiplier_capacity_units_180x40`, with changes only in the status row.
   Inspect the report and both changes. The launch-context selector also covers
   `launch_context_bar_queue_lanes_folded_120x40`, which should still show
   `(1 c8, 8 c*)` with a gold star. Run the same selectors with `--check` twice, once
   with `TZ=UTC`, and require no unstable nodes.
3. Run `just fmt`, then `sase tool run check` (`decisions:guarded-recipes`). Do not run
   `just check-full` (`decisions:check-full-is-explicit`).
4. For a live check, run
   `.venv/bin/sase screenshot -s 240x50 -w 'cap [0-9?][0-9.]*/[0-9]' -- -t agents` and
   compare it with `.venv/bin/sase agent load -j`. The live queue may hold no
   multipliers. If so, say that in the closing note and rely on the snapshots. Do not
   launch agents to fill the queue.

## Finish the bead

1. Record the return, with the landed commit or this plan's ref as evidence:

   ```bash
   sase bead return sase-29a -o done \
     -s 'The header counts <N>x capacities as whole units, so 0.5x at a limit of 32 joins c16 and 1x joins the machine-limit pair.' \
     -v 'At a limit of 32, restart the TUI and look for queued agents with %q:0.5x and %q:16. In the full breakdown both count under c16, and the pairs add up to the total.' \
     -e <commit SHA or SASE ref>
   ```

2. Close it: `sase bead close sase-29a --note "<what you verified>"`. If SASE says the
   bead changed, read it first.
