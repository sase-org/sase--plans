---
tier: tale
title: Show what an `<N>x` capacity comes to, as `c0.6x=12`
goal:
  Bryan can read the authored budget in units wherever a multiplier badge has a known
  machine limit, see any raise to weight in the detail pane, and trust that cached scans
  give the same queue order as fresh scans.
size: medium
proposed_by: bbugyi200.athena.sase-292--review
proposed_with: codex/gpt-6.3-astra
bead: sase-292
create_time: 2026-12-30 08:58:47
status: wip
---

- **BEAD:**
  [sase-292](https://github.com/sase-org/sase--beads/blob/main/pages/sase-292/README.md)

# Plan: Show what an `<N>x` capacity comes to, as `c0.6x=12`

## Problem

An agent launched with `%q:0.6x` shows `c0.6x` on its row. The agent beside it shows
`c3`. To compare them you have to know the machine's limit and multiply.

The screenshot on the bead also shows a second problem. On a machine with a limit of 20,
`0.6x` is 12 units. The TUI says 20 in three places:

- the detail pane says `capacity budget 0.6x (20.0)`
- the queue ladder says `4.0 free`, when 16 units are in use and only 12 are allowed
- the header says `3 queued (2 c20, 1 c3)`, so it counts both `0.6x` agents as having no
  capacity of their own

A badge added on top of that would read `c0.6x=20`. The number has to be fixed first.

## Cause of the wrong number

`resolve_authored_queue_capacity_multiplier` in `src/sase/macro/queue_directive.py`
ignores the multiplier when the record _has a key_ named `queue_capacity` or
`wait_runners`, even if its value is null. The shared scan cache
(`~/.sase/runner_slots.scan.json`) writes both integer fields as null for a multiplier.
The multiplier is lost when a reader reconstructs the records from JSON. The writer can
reuse its original records in memory and miss the bug. The Rust core already treats null
as absent and resolves 0.6 × 20 to 12.

This affects more than the display, because admission reads the same cache. I reproduced
it with a limit of 20, 16 units in use, a `0.6x` agent queued first and a default agent
queued second:

| Records             | `0.6x` agent                 | Default agent            |
| ------------------- | ---------------------------- | ------------------------ |
| Fresh scan          | limit 12, parked             | can start                |
| Read from the cache | limit 20, "can start", first | blocked by `queue-order` |

The `0.6x` agent knows its own limit and keeps waiting. The default agent waits behind
it, although it has room. Treating null as absent makes both rows of the table agree.

## What the user will see

These examples assume a machine limit of 20.

| Place                             | Today                               | New                                          |
| --------------------------------- | ----------------------------------- | -------------------------------------------- |
| Agent row                         | `c0.6x (QUEUED #1/3)`               | `c0.6x=12 (QUEUED #1/3)`                     |
| Agent row, above the limit (gold) | `c1.5x`                             | `c1.5x=30`                                   |
| Agent row, plain number           | `c3`                                | unchanged                                    |
| Clan row, all members on `0.6x`   | `c0.6x`                             | `c0.6x=12`                                   |
| Clan row, mixed capacities        | `c*`                                | unchanged                                    |
| Queue ladder in the detail pane   | `c0.6x`                             | `c0.6x=12`, columns still aligned            |
| Member lists in the detail pane   | `c0.6x`                             | `c0.6x=12`                                   |
| Header                            | `3 queued (2 c20, 1 c3)`            | `3 queued (2 c0.6x=12, 1 c3)`                |
| Inspector heading                 | `3 waiting · 2 default, 1 c3`       | `3 waiting · 2 c0.6x=12, 1 c3`               |
| Cap tooltip                       | `3 queued: 2 default, 1 c3`         | `3 queued: 2 c0.6x=12, 1 c3`                 |
| Detail pane, `Capacity:`          | `0.6x budget (20.0 capacity units)` | `0.6x budget (12.0 capacity units)`          |
| Detail pane, wait lane            | `capacity budget 0.6x (20.0)`       | `capacity budget 0.6x (12.0)`                |
| CLAN card                         | `0.6x budget per member`            | `0.6x budget per member (12 capacity units)` |
| CLAN card, mixed                  | `0.6x ×2 · 3 ×1`                    | `0.6x=12 ×2 · 3 ×1`                          |
| Row from another machine          | `c0.6x`                             | unchanged                                    |

## Design choices

- **`=` is plain arithmetic.** The number is the multiplier times the machine limit,
  rounded to two decimals by the Rust core, e.g. `c0.6x=12` at 20 or `c1.15x=3.45` at 3.
  At 20, `c0.6x=12` means the same thing as a plain `c12`. No trailing `.0`.
- **A raise to the agent's weight is not folded in.** Admission raises a capacity that
  is smaller than the agent's own weight. A plain `c1` on a weight-4 agent still shows
  `c1`, and the detail pane says `raised to 4.0`. At a machine limit of 4 the multiplier
  badge says `c0.5x=2`, and the detail pane says
  `0.5x budget (2.0 capacity units, raised to 4.0)`. Today the pane shows only the
  raised number, which would contradict the badge.
- **It uses the limit in effect now,** including a temporary override, like the cap
  chip. When the limit changes, every badge follows. This holds for running and finished
  rows too, so a row never changes shape when its status changes.
- **No guessing.** If the limit is unknown or not above zero, the badge stays `c0.6x`.
  Rows from other machines do not report their limit, so they stay `c0.6x` and never use
  this machine's limit.
- **One badge everywhere.** The header, ladder, clan row and agent row already share a
  badge. They keep sharing it, so they cannot disagree.
- **Quiet styling.** `c` and `=` are dim. `0.6x` and `12` use the badge color: blue, or
  gold above the machine limit. The two numbers stand out and the punctuation recedes.
- **Grouping stays by what was written.** Agents are grouped under `0.6x`, not under
  `0.6x=12`, so a row that has not learned the limit yet cannot turn a clan badge into
  `c*`. `0.6x=12` and a plain `12` stay separate groups, as today.
- **No `sase-core` change.** `resolve_queue_capacity_multiplier` is already bound and in
  the pinned core. Python only calls it, which follows `decisions:rust-core-required`.

## Changes

Read `macros.md`, `ace.md`, `tui.md`, `tui_perf.md`, `tui_screenshot.md`,
`docs_writing.md` and `lint_and_test.md` with `/sase_memory_read` before editing.

### 1. Keep the multiplier through the scan cache

In `resolve_authored_queue_capacity_multiplier`, change only the initial conflict check.
Suppress the multiplier if either `data.get("queue_capacity")` or
`data.get("wait_runners")` is non-null, including zero and invalid values. Keep the
existing multiplier validation. Update the docstring to say that null means absent.
Leave `resolve_authored_queue_capacity` alone.

No cache version bump is needed. The cached JSON already holds the multiplier, and only
the reader was wrong.

### 2. One helper for the number

- In `src/sase/macro/queue_directive.py`, add
  `queue_multiplier_units(multiplier, effective_limit) -> float | None`. It calls the
  Rust binding `resolve_queue_capacity_multiplier`. It returns `None` for a missing,
  boolean or invalid multiplier, and for a limit that is missing, not finite, or not
  above zero.
- In `src/sase/ace/tui/models/_agent_runner_slot_types.py`, add a small formatter that
  returns `0.6x=12`, or `0.6x` when the units are unknown, or `None` for an invalid
  multiplier. It uses `format_capacity_value(units, minimum_decimal=False)`. The two
  member-list digests use it (`_waiting_digest` in `_agent_clan_sections.py` and in
  `_member_roster_digest.py`), with `runner_effective_limit`. Delete the duplicate
  `_authored_multiplier_label` in both files.

### 3. The badge

In `src/sase/ace/tui/widgets/_queue_weight_badge.py`:

- `QueueBudgetBadge` gains `units: float | None = None` as its last field. `label` stays
  the authored text (`0.6x`).
- `append_to` draws dim `c`, the label, and, when `units` is set, dim `=` and the
  number. Add a property for the plain text so widths come from the same code that
  draws.
- `_queue_budget_badge` fills `units` for a multiplier badge only, never for an integer.

In `_apply_runner_capacity_snapshot` in `models/agent_runner_slots.py`, when the Rust
waiter itself carries a multiplier, give its `RunnerQueueEntry` a `None` threshold.
`_restore_waiter_thresholds` can put an implicit integer back beside that multiplier.
The header already honors the multiplier, but the ladder would hide it or draw the
integer. Apply this only to the projected waiter. Keep integer precedence on persisted
input and when only the agent fallback supplies a multiplier.

In `prompt_panel/_agent_queue_section.py`, pass `selection.effective_limit` to
`_queue_entry_capacity_badge_width` and measure the same badge text that
`_append_queue_entry` draws. Otherwise the ladder's columns drift.

### 4. Clan rows and cards

In `_clan_queue_budget.py`, keep `counts` keyed by label. Add a field that maps each
label to its units. A label gets units only when its members agree on one known value.
The clan badge carries the units when all counted members share one label; `c*` never
does.

In `_agent_display_clan_identity.py`, `_append_clan_capacity` adds `(12 capacity units)`
to the shared case and uses `0.6x=12` in the breakdown.

### 5. Header, inspector and tooltip

- `CapacityQueueLane` in `src/sase/core/runner_slots/_capacity_queue_lanes.py` gains
  `units: float | None = None` as its last field. `capacity_queue_lanes` sets it on
  multiplier lanes with the same helper. It takes part in equality, so a changed limit
  redraws the header without new plumbing.
- `append_queue_lanes` in `_queue_lanes.py` passes `units` to the badge.
- The row already measures the drawn text to decide between the full, pooled and hidden
  forms. A multiplier lane is a few cells wider, so a narrow row pools slightly sooner.

### 6. Detail pane

In `_append_capacity_fields` (`_agent_display_header_metadata_identity.py`) and the
`capacity` lane (`_agent_wait_section.py`), show the multiplier's units, then
`, raised to N` when `authored_admission_limit` is higher. If the units are unknown but
the admission limit is known, keep showing the admission limit as today.

### 7. Redraw when the limit changes

The row render key and the capacity row updates already include
`runner_effective_limit`. In `_agent_display_hint_cache.py`, add it to
`_member_status_signature` for clans. Include the member's capacity fields and effective
limit in `session_member_states` too. A selected turn can show a sibling's badge, and
that key currently omits the sibling's budget.

In `_apply_agents_capacity_row_updates` in `actions/agents/_loading_filter.py`, a
capacity-only refresh patches rows and updates the info bar but leaves open detail
untouched. When the limit changes for multiplier badges, request one debounced
`_refresh_agent_focus_detail(render_immediate=False)` on the Agents tab after the batch.
If a wider badge makes a visible row patch fail, use the existing
`_refresh_affected_panel_widgets` fallback for the affected panels. Keep unchanged
refreshes cheap.

### 8. Help and docs

- Help popup, "Capacity" section: add `c0.6x=12` beside `cN`, with a description of at
  most 32 characters, such as `0.6x of this machine's cap`.
- `docs/reference/tui/agent-row-glyphs.md`, `cN` row: a multiplier appears as
  `c0.6x=12`, meaning 0.6 times a machine limit of 20 gives a budget of 12 units.
- `docs/reference/tui/agents-tab-grouping.md`: describe the form where authored capacity
  is explained, say that it follows the current limit, and say that rows from other
  machines show `c0.6x` alone.
- `docs/reference/runner-slots.md`: mention the badge next to the `1.5x` example, using
  the same numbers (`c1.5x=7.5` at a limit of 5), and note the raise to weight.
- `docs/guides/unstick-queued-agent.md`: use `c1.5x=12` for the guide's `cap 5/8`.

## Tests

- **Cache round trip** (`tests/test_core_agent_scan_wire_queue.py`,
  `tests/test_runner_slots.py`): a multiplier survives serialize, JSON and rehydrate, in
  both `agent_meta` and `waiting`. Do this through the real cache file with the
  in-process parsed copy cleared, because that copy hides the bug. Use an isolated
  `SASE_HOME` and fail if the second read rescans. Test both integer keys with null,
  zero, a positive integer and an invalid non-null value. Only null allows the
  multiplier.
- **Admission from the cache**: the table under "Cause of the wrong number". After a
  round trip the `0.6x` agent has limit 12 and is parked, and the default agent can
  start. Check the default agent as the admission `candidate` as well. This test must
  fail before the fix.
- **Helper**: 0.6 × 20 = 12, 1.15 × 3 = 3.45, 1.5 × 5 = 7.5, and `None` for a zero,
  negative, missing or infinite limit and for an invalid multiplier.
- **Badge** (`test_queue_capacity_multiplier_display.py`): exact text and styles, blue
  and gold, a limit that is unknown or zero, an integer that never gets `=`, a weight-4
  agent on `0.5x` showing `=2` with `raised to 4.0` in the detail pane, a remote row
  showing `c0.6x`, and a changed limit changing the render key and the text. Update the
  existing expectations.
- **Ladder**: compare the next column on two unselected rows (`c0.6x=12` and `c3`). The
  highlighted rank already starts two cells farther left. Project the restored zero case
  from `test_capacity_queue_lanes.py` through `refresh_runner_slot_context` and check
  that the ladder and header both show `c1.5x=12` at 8, even with the agent's explicit
  flag false.
- **Refresh**: in `test_capacity_roster_refresh_queued_status.py`, change only the limit
  from 20 to 10. Check the row and selected detail update from 12 to 6 without
  navigating. Cover a declined width patch and verify an unchanged refresh does no extra
  work. In the hint-cache tests, change only a nested clan member's or sibling turn's
  limit and verify the cached member list is replaced.
- **Clans** (`test_clan_queue_budget.py`): shared units, mixed breakdown, one member
  with an unknown limit still giving `c0.6x=12`, and members that disagree giving
  `c0.6x`.
- **Header** (`test_queue_lanes.py`, `test_capacity_queue_lanes.py`): the row and header
  agreement test keeps passing with units. Changing only the limit redraws. Check the
  inspector heading and the tooltip.
- **Snapshots**: give the `1.5x` lane in the `launch_context_bar_queue_lanes` case its
  units (12 at a limit of 8). Add one case modelled on the bead's screenshot: a selected
  queued `0.6x` agent beside a `c3` agent with 16 of 20 units occupied. Use a width that
  shows the row, full header and ladder together. Assert the multiplier row is parked
  with `0.0 free` and all three surfaces show `c0.6x=12`.

## Verification

1. Run the targeted tests above. Independent files can run at the same time.
2. Run `just fix-tui-screenshots` for the affected cases, then inspect every changed
   image and check the report for skipped cases. Recheck those cases with
   `just fix-tui-screenshots --check` twice, once with `TZ=UTC`, with no unstable
   captures. Allow for the new help entry and the wider badges when reviewing layout.
3. Run `just fmt`, then `sase tool run check`. Do not run `just check-full`
   (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
4. Before closing the bead, record its return with
   `sase bead return sase-292 -o done -s '…' -v '…' -e <evidence>`. Cite the coding
   agent's SASE ref if the implementation SHA is still pending host finalization
   (`decisions:host-owned-completion`). The check for Bryan: restart the TUI, queue an
   agent with `%q:0.6x`, and compare the number after `=` with 0.6 times the limit on
   the cap chip. Then run `sase bead close sase-292 --note "…"`.

## Rollout note

The admission fix lives in each waiting agent's own process. Agents already queued when
this is installed keep the old behavior until they start or are relaunched. New launches
get it at once, and the TUI and service host get it on restart. Say this in the closing
note.

## Out of scope

- Reporting each machine's limit to the others, so that remote rows could show units.
- Any change to what `%q` accepts or how a capacity is resolved.
