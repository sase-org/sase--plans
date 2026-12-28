---
tier: tale
title: Show the c<C> queue budget on agent clan rows
goal:
  A clan row on the Agents tab shows the queue budget its members share, so a collapsed
  clan tells you what its member rows would.
size: medium
proposed_by: bbugyi200.athena.sase-26a--review
proposed_with: codex/gpt-6.3-astra
bead: sase-26a
create_time: 2026-12-28 06:45:45
status: wip
---

- **BEAD:**
  [sase-26a](https://github.com/sase-org/sase--beads/blob/main/pages/sase-26a/README.md)

# Plan: Show the `c<C>` queue budget on agent clan rows

## Problem

An agent row shows `c5` when its author set a queue budget with `%queue(capacity=5)`. A
clan row shows nothing, even when all of its members have `c5`. In the screenshot on
`sase-26a`, eight members of `sase-260.1` show `c5` and the clan row above them does
not. When that clan is collapsed, the budget is invisible.

`append_agent_queue_badges` in `src/sase/ace/tui/widgets/_queue_weight_badge.py` returns
early for clan containers, so the badge is never drawn for them.

## What the user will see

The badge takes the same place and the same colors as on an agent row: after the project
name, before the status.

```
sase c5 (QUEUED #1/3) [Q1 W7] ◐○○○○○ ∎ sase-260.1
```

| Members that count              | Clan row | Why                                       |
| ------------------------------- | -------- | ----------------------------------------- |
| All have the same budget        | `c5`     | Same badge as every member row            |
| All have the same multiplier    | `c1.5x`  | Same badge as every member row            |
| Budgets differ, or some are set | `c*`     | A budget exists, but no single value fits |
| None has a budget               | nothing  | Same as an agent row without one          |

- **Which members count.** Use unfinished members while any remain. Both `Done` and
  `Failed` are terminal buckets. A member paused for input (`Stopped`) still counts. A
  finished or failed `c5` attempt alongside a queued `c9` retry therefore gives `c9`.
  Once every member is terminal, count them all.
- **Gold.** The value or `*` is gold if any counted badge is gold. This happens for an
  integer above that member's known effective limit or a multiplier above `1x`.
  Otherwise the value is the usual quiet blue.
- **The card explains the badge.** The CLAN card gets a `Capacity:` line after
  `Status:`:
  - `Capacity: 5 capacity units per member`. "Per member" matters: the budget is not a
    pool that the clan shares.
  - `Capacity: 1.5x budget per member`
  - `Capacity: varies by member · 5 ×6 · 9 ×1 · not set ×1`
- **`▰N` stays.** `c5` is the budget the author set and `▰1` is what the clan is charged
  now. A running clan can show both.

When the summary excludes finished members, qualify the line with “unfinished only” so
the breakdown still makes sense beside the full roster. Each counted member contributes
the value shown on its own row.

## Design choices

- `c*` instead of a range such as `c5–9`. A range cannot describe a clan where some
  members have no budget, or one that mixes `5` with `1.5x`. One form covers every mixed
  case, and the card gives the exact values.
- An empty badge slot means no counted member shows a budget. A mix of set and unset
  budgets therefore needs `c*`.
- This stays in Python. It summarizes badges that the TUI already draws from loaded
  rows, next to `clan_member_counts` and `clan_project_labels`. Admission does not
  change and no other frontend draws clan rows, so `decisions:rust-core-required` does
  not call for a `sase-core` change.

## Changes

### 1. One source for a member's badge

In `_queue_weight_badge.py`, extract the budget half of `append_agent_queue_badges` into
`agent_queue_budget_badge(agent)`. It returns a small frozen value (label and over-limit
flag), or `None` when the row shows no budget. Preserve the current row guards,
including the `agent_session_parallel` exception for child rows. Read
`wait_display_agent(agent)`, preferring `queue_capacity` over `wait_runners`. Pass the
existing combined explicit flag and multiplier to `format_queue_capacity_badge_value`
and `queue_capacity_badge_number_style`. An implicit integer is hidden, but a valid
multiplier can display even when the explicit flag is false.

Have `append_agent_queue_badges` use the helper. Preserve its short circuit when a
budget is drawn on an ordinary agent row, so the refactor does not also append an
occupancy mark there. Clan occupancy still renders separately after the count chip.

### 2. The clan summary

Add `src/sase/ace/tui/widgets/_clan_queue_budget.py`, modeled on
`_clan_project_label.py`:

- `ClanQueueBudget`, a frozen dataclass with counts by displayed label, a flag for
  whether any members were excluded, and a `badge` property for the row. Group by label
  alone and combine over-limit flags with `any`. Two `c5` badges with different colors
  give one gold `c5` and a single count of two. Sort by descending count, then label,
  with "not set" last. Return no badge for an empty or all-unset group.
- `clan_queue_budget(agent)` takes the first occurrence of each identity from
  `clan_members(agent)`, as `clan_member_counts` does. Select unfinished members by
  `agent_status_bucket(member)` before looking up badges, falling back to all unique
  members only if none are unfinished. An unfinished member with no budget still counts.
  Call `agent_queue_budget_badge` on each selected direct member, including each session
  root once. The clan's own `wait_display_source` supplies queue rank and can represent
  only one member. Return an empty summary for a non-clan row.
- `append_clan_queue_budget_badge(text, budget)`, with the `c` prefix and number styles
  that agent rows use. Add the leading space only when the text does not already end in
  one, because a clan without a project label has a prefix that ends in a space.

It is pure and does no I/O. A prototype took about 55 µs for a clan of 15 members.

### 3. The clan row

In `_agent_list_render_agent.py`, draw the badge for clan containers between
`append_agent_row_prefix` and `append_agent_row_status`. Compute the summary once in
`_derive_agent_option_inputs` and pass it to both `agent_render_key` and
`format_agent_option`, as `clan_counts` is passed today. For direct callers, `None`
means "not supplied, compute it". Pass the summary through
`_agent_option_key_from_derived` so both cache lookups use the same inputs. Include
`budget.badge` (label and gold flag) in `_agent_list_render_agent_key.py`.

No new refresh code is needed. `Agent` equality includes `runtime_children`, so a
changed member already marks its clan container as changed.

### 4. The CLAN card

In `prompt_panel/_agent_display_clan_identity.py`, add the `Capacity:` line to
`append_clan_identity_fields`, after `Status:`. Omit it when no counted member has a
budget. A persisted legacy zero reads `legacy 0 per member`. Leave
`build_clan_compact_lines` alone, because the compact agent header shows no budget
either.

In `_agent_display_hint_cache.py`, include the full summary in the clan digest of
`agent_hint_render_cache_key`. A change from `5 ×1 · 7 ×1` to `5 ×1 · 8 ×1` can leave
the same blue `c*` on the row while changing the card.

Also include each row's `wait_runners`, `queue_capacity` and `queue_capacity_multiplier`
in `_member_status_signature` for the existing `clan_section_member_rows` traversal. The
expanded roster draws individual wait annotations from
`_agent_clan_sections._waiting_digest`, including nested turns. Swapping two members'
budgets preserves the entire summary but changes both annotations. Read the live fields
when checking the key, since the cached snapshot can still hold the previous values.

### 5. Help and docs

- Help popup, "Capacity" section in `agents_reference_sections.py`: add `cN` ("Budget
  from %queue(capacity=N)") and `c*` ("Clan members' budgets differ"). Descriptions are
  cut at 32 characters.
- `docs/reference/tui/agent-row-glyphs.md`: add `cN` and `c*` to the glyph table. Under
  "Capacity marks", say how `cN` and `▰N` differ on a clan row. That section also says
  the charged `Capacity:` line appears for clans. The CLAN card has never drawn it, so
  correct the sentence to describe the budget line.
- `docs/reference/tui/agents-tab-grouping.md`: extend the "Authored capacity renders as
  a quiet `cN` badge" passage with the clan rule.

## Tests

Extend existing files where one fits.

- **Summary** — Cover the table, repeated identities, a session whose queued turn
  supplies the fields, legacy zero, an implicit integer, a multiplier with
  `explicit=False`, and `5` mixed with `1.5x`. Two members with the same value and
  different colors must give a single gold value.
- **Membership** — A done or failed `c5` beside a waiting `c9` gives `c9`. Clear the
  waiter's budget and the badge disappears. A stopped `c5` beside a queued `c9` gives
  `c*`. Test all-terminal clans with one and with several values, including a mix of
  `Done` and `Failed`. Check the card's qualifier when some members are omitted.
- **Row:** the badge sits between the project label and the status; no double space
  without a project label; gold and blue styles; `c5` and `▰1` together; no badge when
  nothing is set.
- **Agreement** — In a uniform clan, compare the row's value with every counted member's
  own badge. Also check that an ordinary running agent with both an authored budget and
  a charge still renders only the budget beside its status.
- **Row cache** — Warm the cache with two `c5` members. Change only a member that is not
  the clan's wait source to `c9`. Check that `peek_cached_agent_option` misses and
  `cached_format_agent_option` draws `c*`. Separately cross the effective limit with the
  label fixed and check that the cached color changes.
- **Hint cache** — With the same identities and statuses, change the breakdown while
  keeping `c*`, then swap the two values. Each time, check that
  `hint_document_is_current` becomes false and the refreshed expanded document matches a
  fresh render for both the capacity line and individual wait annotations.
- **Remote clan:** a projected remote clan shows the budget its owner reported.
- **Card:** the three `Capacity:` forms, and no line when nothing is set.
- **Agent rows:** the existing badge tests pass without edits.

**PNG goldens.** Add one snapshot, `agents_clan_queue_budget_120x40`, with the machine
limit pinned at 8: an expanded `c5` clan with its members, a running clan with a gold
`c9` and `▰1`, and a `c*` clan. `agents_queued_clan_counts_120x40` changes to `c*`,
because its fixture mixes an explicit zero with an unset budget. The help golden that
shows the "Capacity" section may change as well. Any other changed golden is a
regression until explained.

## Verification

1. Run the touched widget, model and fleet tests with targeted `pytest`.
2. Run `just fix-tui-screenshots` with selectors for the clan and help snapshot files.
   Read its report and look at each changed image. Then run the same selectors with
   `--check` twice, once with `TZ=UTC` exported, and require no `unstable` node.
3. Take a live `sase screenshot` from this checkout with a clan whose members have a
   budget, and compare the clan row with its expanded members.
4. Run `just fix`, then `sase tool run check`. Do not run `just check-full`
   (`decisions:check-full-is-explicit`).

## Out of scope

- A `wN` weight badge on clan rows. The request is for `c`, and `▰N` already shows what
  a clan is charged.
- `sase agent list -j` reports `queue_capacity_explicit: false` for dependency waiters.
  That is a separate defect, filed as `sase-26i`. The TUI does not read that path.

## Finishing the bead

This plan delivers `sase-26a`, which refuses a `done` close until a return is recorded.
After verification passes:

```bash
sase bead return sase-26a -o done \
  -s 'Clan rows on the Agents tab now show the queue budget their members share' \
  -v 'Restart the TUI and collapse a clan launched with a capacity: its row shows c<N>; c* means the budgets differ' \
  -e <ref for this plan or the commit>
sase bead close sase-26a --note "<what you verified>"
```

Never edit files in the Bob vault.
