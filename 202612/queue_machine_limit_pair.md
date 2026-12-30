---
tier: tale
title: Show queued agents on the machine limit as the first capacity pair
goal:
  Bryan can read from the Agents header how many queued agents wait on the machine
  limit, next to the counts for each explicit capacity.
size: small
proposed_by: bbugyi200.athena.sase-27u
proposed_with: claude/opus
bead: sase-27u
create_time: 2026-12-30 00:31:15
status: wip
---

- **BEAD:**
  [sase-27u](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27u/README.md)

# Plan: Show queued agents on the machine limit as the first capacity pair

## Problem

The Agents header splits the queued count by explicit capacity:
`8 queued (1 c7, 3 c6, 2 c5)`. Those pairs add up to 6. The other two agents set no
capacity of their own, so they wait on the machine limit of 8, and the header never says
so. The reader has to subtract to find them.

## What the user will see

The first pair counts the agents waiting on the machine limit. On the screenshot's
queue:

```
108 [7 running · 1 monitoring · 8 queued (2 c8, 1 c7, 3 c6, 2 c5) · 18 waiting · 74 done]
```

These examples assume a machine limit of 8.

| Queue                                         | Header today                           | New header                                   |
| --------------------------------------------- | -------------------------------------- | -------------------------------------------- |
| Nobody set a capacity                         | `6 queued`                             | unchanged                                    |
| Every queued agent set one                    | `5 queued (3 c6, 2 c5)`                | unchanged                                    |
| Some set one                                  | `8 queued (1 c7, 3 c6, 2 c5)`          | `8 queued (2 c8, 1 c7, 3 c6, 2 c5)`          |
| Two on the machine limit, one that set `%q:8` | `3 queued (1 c8)`                      | `3 queued (3 c8)`                            |
| Five or more explicit capacities              | `9 queued (1 c1.5x, 3 c6, 2 c5, 2 c*)` | `9 queued (1 c8, 1 c1.5x, 3 c6, 2 c5, 2 c*)` |
| Not enough room for the full breakdown        | `9 queued (8 c*)`                      | `9 queued (1 c8, 8 c*)`                      |

Whenever the breakdown shows, its pairs now add up to the queued total.

## Design choices

- **Use the limit in effect now.** That is the number the cap chip shows (`cap 8/8`) and
  the one these agents are admitted against. With a temporary `max_running_agents`
  override active, the pair shows the override, and it follows a later change.
- **The machine pair is always first,** even when someone set a higher capacity such as
  `c9`. Explicit capacities keep their current order, highest first.
- **One pair per budget.** An agent that set `%q:8` on a machine limited to 8 waits on
  the same budget as the others, so they share one pair. `2 c8, 1 c8` would look like a
  bug. This only applies when some agents are on the machine limit. A multiplier such as
  `c1x` keeps its own label, as it does today.
- **Same styling as the other pairs.** The count is bold cornflower blue, `c` is dim and
  the number is the quiet badge blue. It is never gold, because it cannot exceed the
  limit.
- **The machine pair is not pooled into `c*`.** Pooling everything would only repeat the
  total. The narrow form is 6 or so cells wider than today, so on a very narrow row the
  breakdown disappears slightly sooner. The queued total always stays.
- **The inspector heading and cap chip tooltip keep saying `default`.** They have room
  for the word, and they remain the place that separates `2 default` from an explicit
  `1 c8`.
- **No `sase-core` change.** Rust already decides which capacities are explicit and what
  limit applies. This is display only, which fits `decisions:rust-core-required`.

## Changes

### 1. Carry the limit on the default group

In `src/sase/core/runner_slots/_capacity_queue_lanes.py`, add
`limit: float | None = None` to `CapacityQueueLane`. `capacity_queue_lanes` sets it to
`effective_limit` on the default group (`label is None`) when that limit is above zero,
and leaves it `None` on explicit groups. Update the docstring.

The limit takes part in equality on purpose. `AgentInfoPanel.update_state` compares the
groups to decide whether to redraw, so a changed machine limit redraws the header with
no new plumbing through the panel or `_display_detail_info.py`.

### 2. Draw the pair

In `src/sase/ace/tui/widgets/_queue_lanes.py`:

- `queue_breakdown_text` builds the header's groups first: the default group relabelled
  with its limit, using `format_capacity_value(limit, minimum_decimal=False)`, plus the
  count of any explicit group with that same label. The remaining explicit groups follow
  through `fold_queue_lanes`, unchanged. If the limit is unknown, leave the default
  group out, as today.
- `append_queue_lanes` no longer needs `include_default`, since the header stops passing
  it an unlabelled group. Remove the flag and always draw such a group as `N default`.
  Update its two other callers, in `capacity_inspector_options.py` and
  `agent_load_indicator.py`. Their output does not change.

`AgentInfoPanel` still builds a breakdown only when some group is explicit. The row fit
in `launch_context_bar.py` measures the drawn text, so neither file needs an edit.

### 3. Docs

- `docs/reference/tui/agents-tab-grouping.md`: rewrite the paragraph about the split.
  Use `8 queued (2 c8, 1 c7, 3 c6, 2 c5)` as the example. Say that the first pair is
  agents with no budget of their own, that its number is the limit on the cap chip, and
  that it includes agents that set that same number. Change the narrow example to
  `(2 c8, 6 c*)`.
- `docs/reference/tui/agent-row-glyphs.md`, `cN` row: in the header's queued count, `cN`
  also stands for the machine limit.
- The help popup needs no change. Its `3 c6` entry, "Queued agents with that budget",
  stays true.

Read `ace.md`, `tui.md`, `tui_perf.md`, `tui_screenshot.md`, `docs_writing.md` and
`lint_and_test.md` with `/sase_memory_read` before editing.

## Tests

- **Grouping** (`tests/test_capacity_queue_lanes.py`,
  `tests/test_capacity_snapshot_parity.py`): the default group carries the limit and
  explicit groups do not. A zero limit gives `None`. The estimate, the report and the
  view still agree. Update the expected default groups.
- **Header** (`tests/ace/tui/widgets/test_queue_lanes.py`): exact text for every row of
  the table above, plus an explicit `c9` listed after the machine pair and an unknown
  limit. Pairs sum to the queued total at both fold levels. The machine pair uses the
  same styles as `3 c6`. Changing only the limit from 8 to 10 redraws `c8` as `c10`. The
  tooltip and inspector text stay as they are.
- **Row fit and clicks** (`tests/ace/tui/test_queue_lanes_row.py`): give the shared
  default group a limit and update the expected strings. The compact, fold and hide
  steps, the exact boundaries and the click range must still pass.
- **Snapshot assertions:** `2 queued (1 c0)` becomes `2 queued (1 c10, 1 c0)` in
  `test_ace_png_snapshots_agents.py` and `test_ace_png_snapshots_agents_clans.py`. The
  two `launch_context_bar_queue_lanes` cases expect `(1 c8, 1 c1.5x, 3 c6, 2 c5, 2 c*)`
  and `(1 c8, 8 c*)`; their hand-built default group needs `limit=8.0`.

Run `just fix-tui-screenshots --` with selectors for the affected Agents, clan and
launch-context tests. Only the status row should change. Inspect every changed image and
resolve any skip on a `partial` run. Then run the same selectors with
`just fix-tui-screenshots --check --` twice, once with `TZ=UTC`, and require no unstable
nodes.

Run `just fmt`, then `sase tool run check` (`decisions:guarded-recipes`,
`decisions:check-full-is-explicit`).

For a live check, run
`.venv/bin/sase screenshot -s 240x50 -w 'cap [0-9?][0-9.]*/[0-9]' -- -t agents`, inspect
the PNG and compare it with `.venv/bin/sase agent load -j`. The pair appears only when
the live queue mixes agents with and without a capacity. If it does not, say so in the
closing note and rely on the snapshots. Do not launch agents just to fill the queue.

## Finish the bead

1. Record the return, with the landed commit or this plan's ref as evidence:

   ```bash
   sase bead return sase-27u -o done \
     -s 'The Agents header now starts the queued breakdown with agents on the machine limit, e.g. 8 queued (2 c8, 1 c7, 3 c6, 2 c5).' \
     -v 'Restart the TUI with some agents queued under %q:6 and some with no capacity. The first pair shows the number from the cap chip, and the pairs add up to the queued total.' \
     -e <commit SHA or SASE ref>
   ```

2. Close it: `sase bead close sase-27u --note "<what you verified>"`. If SASE says the
   bead changed, read it first.
