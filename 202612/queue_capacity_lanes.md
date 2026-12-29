---
tier: tale
title: Show how many queued agents wait on each explicit capacity
goal:
  Bryan can read from the Agents header how many queued agents wait on each capacity set
  with %q.
size: medium
proposed_by: bbugyi200.athena.sase-26u--review
proposed_with: codex/gpt-6.3-astra
bead: sase-26u
create_time: 2026-12-29 06:23:10
status: wip
---

- **BEAD:**
  [sase-26u](https://github.com/sase-org/sase--beads/blob/main/pages/sase-26u/README.md)

# Plan: Show how many queued agents wait on each explicit capacity

## Problem

The Agents header says `6 queued`. It does not say that three of those agents were
launched with `%q:6` and two with `%q:5`. To find out, you have to look for `c6` and
`c5` badges row by row, across tribe panels and inside collapsed clans.

At a load of 6 out of 8 units, a default-weight agent with `c6` still needs one unit to
free up. Its own budget is 6 even though the machine has two units free. The breakdown
shows which budgets are in use. The inspector explains each actual blocker.

## What the user will see

The breakdown sits beside the queued count. These examples assume a machine limit of 8.

```
112 [6 running · 3 monitoring · 6 queued (3 c6, 2 c5) · 32 waiting · 1 unread · 64 done]
```

It reads as "6 queued, 3 of them at c6 and 2 at c5". The sixth agent has no capacity of
its own, so it is part of the 6 and not in the parentheses.

| Queue                                  | Header                                 |
| -------------------------------------- | -------------------------------------- |
| Nobody set a capacity                  | `6 queued` (exactly as today)          |
| One or more capacities                 | `6 queued (3 c6, 2 c5)`                |
| A multiplier                           | `3 queued (1 c1.5x, 2 c6)`             |
| Five or more different capacities      | `9 queued (1 c1.5x, 3 c6, 2 c5, 2 c*)` |
| Not enough room for the full breakdown | `6 queued (5 c*)`                      |

- **Same words as the rows.** `c6` is the exact badge the agent rows show. `c*` already
  means "different budgets" on clan rows. Count first, then label, is how the rest of
  the strip reads.
- **Same colors.** The counts are the bold cornflower blue of the queued total, so the
  parts visibly belong to it. The budget number is the quiet blue of the row badge, or
  gold when the budget is above the machine limit. `c`, commas and parentheses are dim.
- **Order.** Highest resolved budget first, independent of counts. Actual admission also
  depends on weight, holds, priority and queue order.
- **Totals.** The parentheses count only agents with an explicit budget. Up to four
  groups are named. With five or more, the first three are named and the rest are pooled
  as `N c*`. A single group always keeps its own label.

Once the machine report arrives, two places also show the default count when present.

- **Click the queued part of the header** to open the capacity inspector on its first
  queued row. The inspector's Queued heading becomes
  `6 waiting · 1 default, 3 c6, 2 c5`. The heading can fold when space is tight.
- **Hover the cap chip** at the top right. Its tooltip gains
  `6 queued: 1 default, 3 c6, 2 c5` and lists every budget even when the header folds.

Both keep their current text when nobody set a capacity.

## Design choices

- **Next to the queued count, not in the cap chip.** The numbers are parts of the queued
  total, and a breakdown reads best beside its total. The cap chip shows load against
  the machine limit. Its tooltip covers people who look there first.
- **`3 c6`, not `c6×3`.** I rendered both. `c6×3` runs two numbers together, and a
  multiplier turns into `c1.5x×1`.
- **Count each waiter once.** Use the same local machine queue as the queued total,
  regardless of the selected tab, filters, folds or which rows have loaded. Include
  eligible and held waiters with their authored budgets. A hold can keep a waiter queued
  even with spare capacity (`decisions:hold-pull-fail-open`).
- **No `sase-core` change.** Rust already decides which capacities are authored, each
  waiter's admission limit and the queue. This plan only adds up those facts for
  display, beside the shared `capacity_view` projection. That fits
  `decisions:rust-core-required`.

Out of scope: `sase agent load` text output, tribe panel titles, group headings and the
queue ladder in the agent detail pane.

## Changes

### 1. Keep the "authored" fact on each waiter

Rust emits at most one authored capacity field per waiter. An explicit integer wins,
including legacy zero. A valid multiplier counts by presence even when the input
explicit flag is false. See `runner_capacity/{records,waiters,wire}.rs` in `sase-core`.

In `_restore_waiter_thresholds` in `src/sase/core/runner_slots/_admission_snapshot.py`,
set `waiter["queue_capacity_explicit"]` for every waiter dict **before** the early
`continue` or any restoration. Check for a non-null `queue_capacity`, legacy
`wait_runners` or `queue_capacity_multiplier`. A truthiness check loses `0`. This output
flag covers either authored form and is additive in `sase agent load -j`.

Preserve threshold restoration. It can add an implicit integer (often `0`, sometimes an
older limit) even to a waiter carrying a Rust multiplier. In that case the multiplier is
the authored label. Never infer authorship from the restored number.

### 2. Group the queue

Add `src/sase/core/runner_slots/_capacity_queue_lanes.py` and export it from the
package:

- A frozen `CapacityQueueLane` holds `label` (`"6"`, `"1.5x"`, `"0"`, or `None` for
  default), `count` and `over_limit`.
- `capacity_queue_lanes(waiters, *, effective_limit)` returns a tuple grouped by badge
  label. A missing or false output flag goes to `None`. For explicit waiters use
  `format_queue_capacity_multiplier` on a multiplier, otherwise read `queue_capacity` or
  its legacy alias. Keep equal-budget labels such as `c6` and `c1x` distinct.
- Set aside the default group and place it first when included. Sort authored groups by
  descending Rust `admission_limit`, then label. Put legacy `c0` last as one drain
  group. Its admission limit is each waiter's own weight, so it has no single limit.
- Match `queue_capacity_badge_number_style` in `_queue_weight_badge.py` without
  importing TUI code into the core projection. Gold means an authored integer above the
  effective limit or a multiplier above `1x`. A heavy `c0` waiter stays blue even when
  its weight exceeds the machine limit.

Count from the raw waiters, not from `RunnerCapacitySnapshot.queue`. That tuple skips a
waiter whose row has not loaded yet, and the parts would then not match `queued_count`.

Use it in two places:

- In `src/sase/ace/tui/models/agent_runner_slots.py`, `_apply_runner_capacity_snapshot`
  uses the same ordered waiters as `queued_count` for both estimates and reports. Append
  `queue_lanes` with default `()` to `RunnerCapacitySnapshot` in
  `_agent_runner_slot_types.py` to preserve positional callers and the neutral fallback.
- Append `queue_lanes` with default `()` to `MachineCapacityView` in
  `_capacity_view.py`. Set it in `assemble_capacity_view` in `_capacity_view_text.py`
  from `report.waiters` and `report.effective_limit`. The projected `CapacityQueuedRow`
  has already lost the authored fields. Keep CLI text unchanged.

### 3. Draw the breakdown

Add `src/sase/ace/tui/widgets/_queue_lanes.py` with two pure functions:

- One folds only the authored groups. For a given prefix length, pool the remaining
  groups into `*` only if at least two would be pooled. The header uses 3 when there is
  room and 0 when there is not. Sum the pooled counts and use gold if any pooled group
  is gold. Keep the original tuple available for the full breakdown.
- One appends `3 c6, 2 c5` to a `Text`. It draws labels with the existing
  `QueueBudgetBadge.append_to`, so rows and header cannot drift apart. An option
  includes the `None` lane as `N default` for the inspector and tooltip.

In `agent_info_panel.py`:

- `update_state` takes `queue_lanes`, passed alongside `runner_queue_count` from
  `_display_detail_info.py`. Initialize to `()` and update `new_stable`, `old_stable`
  and the tuple assignment that unpacks `new_stable`. A change of budget or color must
  redraw even when the queued total stays the same.
- `update_runner_queue_count` takes optional lanes and clears them when omitted.
- `_append_status_strip` draws ` (…)` after `queued` when a lane is authored.
- Lanes change only with a new snapshot. The per-second countdown keeps patching its
  cached text and does no grouping.

### 4. Fit narrow terminals

`AgentInfoRow.fit_launch_context_bar` in `launch_context_bar.py` already picks full or
compact labels from the free cells. Compare the space left after panel padding and
`_MIN_GAP_CELLS` with the combined widths of the cap chip and launch bar at each
density.

1. Everything in full.
2. The right-hand cluster goes compact, as today.
3. If even that does not fit, keep the cluster compact and fold multiple budgets to
   `N c*`. If the queued segment itself would be cut mid-breakdown, keep just the
   original queued total. The inspector and tooltip still provide the detail.

Always decide from the cell width of the uncompressed panel (including the usual
four-group cap), independent of what is showing. Keep `content_width` accurate for the
rendered text. For the breakdown decision reserve the full interval's countdown width so
`10s` becoming `9s` cannot flip it. Leave the existing fit unchanged without authored
groups and skip the new decision until the row has width.

`_note_content_width` currently calls the parent fit synchronously **before** both
render paths call `update`. If that fit redraws a folded panel the outer update will
overwrite it. Publish the text and its cached template before requesting a refit, and
redraw only when the chosen mode changes. Measure without mutating click spans or the
template. Clear `_countdown_text_span` before the loading and Archive early returns so
ticks cannot patch an old countdown into those views.

### 5. Click, inspector and tooltip

- Clear the queued click span at the start of `_build_display_text`, before the loading
  and Archive returns. Record the half-open cell range of the rendered
  `6 queued (3 c6, 2 c5)` or `6 queued` in `_append_status_strip`. Use
  `event.get_content_offset(self)` for this hit test because the panel has one cell of
  left padding. Stop a matching left click, open the inspector and call
  `note_picker_command(app, "leader.capacity_inspector")` as the cap chip does.
- Pass an optional starting section from `action_show_capacity_inspector` in
  `actions/axe_service.py` to `CapacityInspectorModal` in
  `capacity_inspector_screen.py`. A click can come from a roster estimate while the
  modal has no report. Keep the request through that loading state. In
  `_refresh_widgets`, after `_build_options` for the first report, consume it once and
  prefer the first ID in `_section_option_ids["queued"]` if present. Fall back to normal
  selection for an empty queue or unavailable accounting. Reuse `set_highlight_silently`
  and existing refresh logic so later reports and resizes respect navigation. The cap
  chip, `,l` and command palette keep their current behavior.
- In `capacity_inspector_options.py` build the Queued summary from `view.queue_lanes`.
  Let its `_add_header` helper pass styled `Text` as well as string summaries to
  `render_section_header` in `_capacity_inspector_render.py`. Use `Text.cell_len` and
  `append_text` to preserve styles. Reserve the title, two spaces and at least one rule
  cell. Try all groups first, then the header folds, keeping default separate. Fall back
  to `N waiting` if the summary still overflows.
- In `agent_load_indicator.py`, `_agent_load_tooltip` returns a string. Use the full
  breakdown's `.plain` when the report view has authored groups. Keep the existing
  estimate and unavailable messages until a report arrives.

### 6. Help and docs

- Help popup, "Capacity" section of `agents_reference_sections.py`: add `3 c6` ("Queued
  agents with that budget") and change `c*` to "Budgets differ (clan or queue)". Both
  fit the 32-character limit.
- `docs/reference/tui/agents-tab-grouping.md`: the breakdown, its order, `c*`, the click
  and the inspector heading.
- `docs/reference/tui/agent-row-glyphs.md`: `c*` in the header.
- `docs/reference/runner-slots.md`: `queue_capacity_explicit` on waiters in
  `sase agent load -j`.
- Qualify the raise-the-cap step in `docs/guides/unstick-queued-agent.md` and link to
  Runner slots. A higher machine limit changes default and multiplier budgets but leaves
  fixed budgets such as `c6` unchanged.

Before editing, use `/sase_memory_read` for `ace.md`, `tui.md`, `tui_perf.md`,
`tui_screenshot.md`, `docs_writing.md` and `lint_and_test.md`.

## Tests

- **Adapter.** Check the flag in the snapshot and serialized report. Authored integers,
  legacy explicit `0` and multipliers (even with a false input flag) count. Implicit
  `0`, older implicit integers and weight- or priority-only requests stay default. Cover
  a Rust multiplier with a restored integer and the `wait_runners` alias.
- **Parity.** Extend `tests/test_capacity_snapshot_parity.py` to compare the estimate, a
  report applied with an empty display roster, and `capacity_view(report)`. All give the
  same groups and their counts sum to the raw waiter count. Include a held waiter and
  verify filters and folds leave the machine breakdown intact.
- **Grouping and folding.** Test an empty queue, equal labels, `default`, `c1x` and `c6`
  at limit 6, and two legacy zeroes with different weights. Check order and gold against
  the row badges, including after a limit change. Fold 0, 1, 2, 3, 4 and 5 authored
  groups at both prefix lengths. Check pooled sums and gold, exclude defaults from the
  pool and never pool a single group.
- **Header.** Check exact text and styles for each row of the table above. With no
  authored capacity the text is identical to today's. Changing `c6` to `c5` with the
  same queued count redraws. A countdown tick keeps the breakdown and does not rebuild
  it.
- **Fit.** Resize a mounted row from wide through compact and folded to too narrow for a
  complete breakdown, then back. Check the actual rendered text after an in-place queue
  change and the next countdown tick. At the exact boundary a tick from `10s` to `9s`
  leaves the fit unchanged.
- **Click and inspector.** Click the first and last cells and just outside the padded
  panel's queued segment. Check non-left clicks, an emptied queue, loading and Archive.
  Test opening before and after the first report, empty-queue fallback, selection after
  navigation and refresh, and unchanged existing openers. Check heading widths and
  styles with and without defaults, including a folded heading.
- **Tooltip.** Test no report, all default and a queue with more than four budgets. Only
  the last adds a line and it names every budget.
- **Existing snapshots.** The runner-slot visual test expects
  `3 [0 running · 2 queued · 1 waiting]`. Its `drain-barrier` agent has an authored
  legacy zero, so the queued segment becomes `2 queued (1 c0)`. The inspector's
  `busy_report()` fixture has two explicit `c8` waiters, one held. Expect
  `2 waiting · 2 c8`.

Add deterministic mixed-queue PNG snapshots at a wide size and a width that folds. Run
`just fix-tui-screenshots --` with selectors for affected Agents, clan, launch-context,
capacity-inspector and help tests. Inspect the report and every changed image, resolving
any relevant skips on a `partial` run. Expect changes only in the status row (including
the cluster's density), Queued heading and help popup. Run the same selectors with
`just fix-tui-screenshots --check --` twice, once with `TZ=UTC`, with no unstable nodes.

Run `just fmt`, then `sase tool run check` (`decisions:guarded-recipes`,
`decisions:check-full-is-explicit`). For a live check use the edited checkout's
`.venv/bin/sase screenshot -s 240x50 -w 'cap [0-9?][0-9.]*/[0-9]' -- -t agents` to wait
past the `~` estimate. Inspect the PNG and compare against
`.venv/bin/sase agent load -j` on a stable queue. If no explicit waiters are live, check
the unchanged header and rely on the mixed fixtures for the breakdown.

## Finish the bead

1. Record the return, with the landed commit or this plan's ref as evidence:

   ```bash
   sase bead return sase-26u -o done \
     -s 'The Agents header breaks the queued count down by explicit capacity, e.g. 6 queued (3 c6, 2 c5).' \
     -v 'Restart the TUI with agents queued under %q:5 or %q:6 and read the header. Click the queued count to open the inspector on its Queued rows.' \
     -e <commit SHA or SASE ref>
   ```

2. Close it: `sase bead close sase-26u --note "<what you verified>"`. If SASE says the
   bead changed, read it first.
