---
tier: tale
title: Put all queue information in one clear Queue field
goal:
  Bryan can select any agent and read one `Queue:` field that says where it is in line,
  why it has not started, and how many units it needs or holds, in plain words and with
  no contradicting or repeated lines.
size: medium
proposed_by: bbugyi200.athena.sase-299--review
proposed_with: codex/gpt-6.3-astra
bead: sase-299
create_time: 2026-12-30 18:01:05
status: wip
---

- **BEAD:**
  [sase-299](https://github.com/sase-org/sase--beads/blob/main/pages/sase-299/README.md)

# Put all queue information in one clear Queue field

Task bead: `sase-299` (Bob task `sase.md#^queue-header-field`).

## What is wrong today

The deck header spreads queue facts over up to five lines in three places. This is a
real queued agent today:

```
Weight: 4.0 capacity units
Capacity: 16 capacity units
Capacity: queued (queued)
...
Queue: #5 of 5 · 4 ahead · 2h49m in queue
Wait: [capacity] needs 4.0 · 0.0 free · capacity budget 16 · queue #5 of 5
```

The original planner rendered the header for every loaded agent on athena and found the
following problems.

1. **`Capacity: ? (no accounting entry)` is on 171 of 212 agent rows**, nearly all of
   them finished. Finished records are left out of the capacity scan on purpose, so this
   is normal, but it reads like a fault.
2. **Live sessions show it too, and there it is a real bug.** A session row looks up its
   charge under its first turn's artifact directory. Once that turn is done, the lookup
   finds nothing, even while a later turn holds units. `sase-26h.1.11` was `TESTING`
   with a monitor holding 1 unit, yet its session row said `? (no accounting entry)` and
   drew `▱?` in the list. Bryan's screenshot shows the queued form of the same bug.
3. **`Capacity:` means two things**: the limit the agent was launched with, and the
   units it holds now. Both lines can show at once.
4. **The position is printed twice, and `4 ahead` only restates `#5`.** `ahead` comes
   from the list index while `#5` comes from the Rust position, so the two can also
   disagree when a waiter has no loaded row. The ladder renumbers the remaining entries
   and reports only their count, so even the highlighted rank can be wrong.
5. **`0.0 free` misleads.** It is measured against the agent's own limit, so it can say
   0 while the machine has 9 units free. Nothing says what has to change.
6. Smaller text faults: `1 capacity units`, `queued (queued)`, `4.0` beside a `w4`
   badge, and the undefined words "exact-weight drain budget", "runs alone",
   "accounting", and "parked".

The wrong `16.0 free` on the `c0.6x` row in the screenshot was a lost multiplier.
Commits `b71b8f12ca` and `ed03b2f9e3` already fixed that, so it is not part of this
plan.

## The design

One field, labelled `Queue:` like its neighbours (`Workspace:`, `Models:`). Capital
`QUEUE` stays the heading of the ladder in the Context card. The field sits right after
`Name:` and `Owner:`, where `Weight:` and `Capacity:` are now, and also shows for an
unnamed agent. `Weight:`, `Capacity:`, and the `[capacity]` lane of `Wait:` go away.

Queued agents get their place on the first line and the reason on the second when known.
Every other agent gets one line, or none when there is nothing to say.

```
Queue: #5 of 5 · 2h49m in queue
       waiting for 11 units to free up (needs 4, 23 in use, own limit 16)
```

The number to watch comes first, and the arithmetic behind it follows in dim text (23 +
4 − 16 = 11).

### Words

Use the same terms in the field and ladder.

- Agents need and hold **units**. Match the number (`1 unit`, `4 units`).
- The **machine limit** is the effective `max_running_agents`, including any temporary
  override.
- The agent's **own limit** comes from `%queue` (the `cN` badge). It replaces the
  machine limit for that launch's admission and can exceed it.

Numbers drop a trailing `.0`, so the field shows the same `4` as the `w4` badge.

### Queued rows

Line 1 is `#P of N · <age> in queue`, plus `· priority N` when it was set explicitly.
Keep `#P` alone if only the total is missing. Show priority just once. Without a known
place it is `in line, place not known yet`, or `in line on <machine>` for a remote row.
Leave out the age when it is unknown.

Line 2 is the reason, from the blockers Rust already returns:

| Rust says                         | Line 2                                                          | Short form                 |
| --------------------------------- | --------------------------------------------------------------- | -------------------------- |
| `insufficient-capacity`           | `waiting for 11 units to free up (…)`                           | `waiting for 11 units`     |
| same, all current use must drain  | `waiting for all 23 units in use to free up (…)`                | `waiting for all 23 units` |
| same, weight 0 and positive limit | `waiting for use to fall below 16 units (…)`                    | `needs load below 16`      |
| `eligible: true` and no blockers  | `ready to start (…)`                                            | `ready to start`           |
| `queue-order`                     | `fits now, waiting its turn (…)`                                | `waiting its turn`         |
| `deference-window`                | `fits now, briefly yielding to higher priority (…)`             | `yielding to priority`     |
| `hold-barrier`                    | `held by <name> (expires in 2h)`, the Rust message              | same text                  |
| `weight-exceeds-limit`            | `cannot start: needs 8 units, but the machine limit is 5`       | `cannot start`             |
| `invalid-request-weight`          | `cannot start: its weight is not valid`                         | `cannot start`             |
| `invalid-capacity-limit`          | `cannot start: the machine limit is not valid`                  | `cannot start`             |
| `capacity-overflow`               | `cannot start because the total load is too large to calculate` | `cannot start`             |
| `capacity-snapshot-invalid`       | `waiting: this machine's load cannot be counted right now`      | `load unknown`             |
| anything else                     | the Rust message without its final period                       | same text                  |

- `(…)` is `(needs 4, 23 in use, own limit 16)`, or `machine limit 32` without an own
  limit. Use the waiter's admission limit and name the limit that actually applies. Keep
  known settings on hold-only rows too. Omit unknown or already stated facts.
- Use the below-limit wording for weight zero with a positive limit, even when Rust
  reports zero shortfall. A legacy zero budget requires all use to drain, including at
  weight zero. For positive weight say `all` when the shortfall covers all current use.
  Only quote a numeric shortfall for `insufficient-capacity`. If the amount is missing
  or unusable, say `waiting for units to free up` and show the known facts. Never show
  `waiting for 0 units`.
- Several blockers: "cannot start" first, then holds, then capacity, then the rest,
  joined with `·` and without duplicates. `capacity-condition` stays silent, as today.
  Suppress any calculation that relies on an invalid snapshot or weight. Rust can report
  other blockers alongside the error using partial load or a default weight.
- Eligibility is a snapshot. Never promise who will start next or infer readiness from a
  missing blocker. A current Rust evaluation takes precedence over the previous poll's
  `held_by` marker (`decisions:hold-pull-fail-open`). Use that marker only as a fallback
  when no evaluation is available and the hold has not expired.
- Keep reported blockers even if other data is missing. Without a known reason or
  affirmative eligibility show the settings (next section) as line 2, or omit it if they
  are all default.

### All other rows

| State                                    | Field                                               |
| ---------------------------------------- | --------------------------------------------------- |
| Waiting on dependencies or time          | `needs 4 units · own limit 16`                      |
| Holding units                            | `holds 4 of the machine's 32 units · own limit 100` |
| Holding with weight 0                    | `holds no units (weight 0)`                         |
| Riding another turn's claim              | `shares units held by <turn>`                       |
| Paused on a question                     | `holds no units while it waits for an answer`       |
| Paused on a gate                         | `holds no units while its gate is open`             |
| Running, other `not_holding` reasons     | `holds no units`                                    |
| Running, charge unknown, on this machine | `units not known: <reason>`                         |
| Running on another machine               | `requested 4 units · own limit 16`                  |
| Finished                                 | `needed 4 units · own limit 16`                     |

- **Settings appear only when they were set**, matching the row badges: units for a
  non-default weight, a valid own limit, an explicit priority. If nothing was set, a
  waiting, finished, or non-queued remote row has no `Queue:` line. Use settings alone
  for starting rows without a charge and for rows before the first snapshot
  (`capacity_state is None`). Never apply this machine's load or limit to remote rows.
- Use the charge and reason from the report for live rows. Only
  `not_holding/pending_question` and `not_holding/pending_gate` get the pause text.
  Other `not_holding` reasons like `not_started` warrant no guess about dependencies.
  For Done and Failed rows show only historical settings, even with a stale charge.
- Say `holds 4 units` without a known machine limit and
  `holds 4 units · machine limit 3` if the charge exceeds it. Keep a different
  non-default request visible (`requested 4 units · holds 2 units`), without repeating a
  matching weight.
- The unknown reasons are `not in the latest scan`,
  `this machine's load could not be read`, `no process recorded`, and
  `its weight is not valid`. They explain the `▱?` mark, so show them only for local
  rows in the Running bucket. Fall back to `units unknown` for missing charge data. No
  row says "accounting" again.
- Own limit forms: `own limit 16`; `own limit 19.2 = 0.6x of 32`;
  `own limit 0.6x of the machine limit` when the limit is unknown;
  `own limit 4, raised from 2 to fit its weight`;
  `own limit 4, raised from 0.1x of 32 to fit its weight`; and for a legacy zero,
  `own limit 0, so it starts only when nothing is in use`. Leave the "raised" part off
  finished rows and show their original multiplier without projecting it against today's
  machine limit.
- Serial child turns, monitors and gates keep hiding standalone authored settings, but
  still show their place, reason, or charge. Keep the numbers that explain a queued
  turn's wait. Named procs and workflow steps have no field.

### Clans

The CLAN card's `Capacity:` line becomes the same field, so the label means one thing in
every header:

```
Queue: holds 8 of the machine's 32 units · own limit 5 per member
Queue: own limits vary: 5 ×7 · 0.6x=19.2 ×1 · not set ×3
```

`holds …` uses the clan's summed charge, which today only the `▰8` mark shows. Show it
even without a budget badge. Keep the `(unfinished only)` note and the rule that members
with known limits must agree on a multiplier's units.

When the clan mirrors a lone queued member, move that member's rank, priority and hold
from the header's `Status:` into `Queue:`, even without a budget. Keep the status and
count chip in place. Several queued members have no single rank. Leave the Agents list's
clan row unchanged.

### Look

- Label in the standard field blue. Place, age, and the reason in the queued blue
  (`QUEUED_STATUS_COLOR`). "cannot start" in amber `#FFAF5F`. Separators and arithmetic
  dim.
- The units number uses the `w` badge colour and the limit number uses the `c` badge
  colour, gold when it is above the machine limit. The field then works as the legend
  for the row's badges.
- Long text wraps under the value column, never under the label, like `Wait:` and
  `Turns:`.

### Collapsed header and ladder

- Collapsed header: one chip, `Queue #5/5 · waiting for 11 units`. It replaces the queue
  chip and the separate `⏳ needs 4.0 · …` chip. Put it before the macro chips on the
  truncating second row so a long macro name cannot hide the rank.
- Ladder rows end with the same short form in place of `needs 4.0 · 0.0 free`, and every
  row gets one when its reason is known. The heading becomes
  `❖ QUEUE · 5 waiting · 5 blocked · 23 of 32 units in use`. The order, window, badges,
  and colours stay the same. Count all waiters, including those without loaded rows. Use
  Rust's `parked` flag for the blocked count, excluding ordinary queue order and
  priority deference. Omit the count when unknown or zero, and omit the load when
  invalid or unknown.

## Implementation

1. **Carry Rust's waiter facts.** Add optional `capacity_shortfall` and `queue_position`
   to `RunnerQueueEntry` in `models/_agent_runner_slot_types.py`. It already has
   `eligible`. Add `runner_capacity_shortfall` and `runner_eligible` to
   `models/_agent_state_queue.py`. Set and clear them with `runner_admission_limit` on
   every path in `models/agent_runner_slots.py`, including the fallback. Preserve zero.
   Missing data must never imply eligibility. Prefer Rust's `parked` flag, as
   `snapshot_waiter_is_parked` currently counts deference too. Compute the blocked count
   before skipping unmatched rows and carry it on `RunnerCapacitySnapshot`. Leave
   admission and shortfall calculation in Rust (`decisions:rust-core-required`). No
   sase-core change is needed.

   Pass the full `queued_count` through `runner_queue_selection` (fall back to
   `len(queue)` for the no-limit path). In `_queue_window` and `_append_queue_entry` use
   loaded indices for windowing and highlighting, snapshot positions for displayed ranks
   and gaps. Never recover an index by subtracting one from a possibly sparse rank.
   Account for missing rows in the existing `… +N more` lines.

2. **Fix the session charge** in `models/agent_runner_slots.py`. After the clan
   aggregates run, give each sequential session container its turns' charge using
   `concrete_agent_session_turn_rows` plus the container's own entry.
   - For holders, reuse the clan code to sum distinct `capacity_claim_owner_key` values,
     including zero charges.
   - Otherwise prefer the queued `wait_display_source`, then a riding turn, then a
     paused one, then the current live turn's idle state or unknown reason. Fall back to
     the container's own entry.

   Copy the reason and holder fields together and clear stale ones on transitions. A
   root can itself be a concrete turn. Use fresh per-record data so a previous aggregate
   never counts as its own claim. Parallel members are separate claims counted by the
   clan and are excluded by `concrete_agent_session_turn_rows`. Keep the clan pass first
   so totals do not change.

3. **Refresh the open header too.** Add the new row fields to the copied `fields` in
   `actions/agents/_loading_filter.py`, `_slot_signature` in `_loading_delta_scaled.py`,
   and the wait-source key in `_agent_list_render_agent_key.py`. Include all charge
   fields in `_slot_signature`. Check `_slot_write_candidate` and
   `_delta_changes_capacity` as well. A turn can change weight or yield its claim
   without changing PID, and a session can mirror a monitor label such as `TESTING`.
   Keep affected containers linked to the updated turns, including a changed
   `wait_display_source`, without mutating live rows on the worker.

   The roster refresh currently schedules a detail repaint only for a changed multiplier
   limit. Reuse the debounced refresh in `_capacity_budget_refresh.py` once when the
   selected field or its ladder changes, including changes to a folded child. Keep
   unchanged refreshes quiet. Ensure `_agents_capacity_refresh_input_key` distinguishes
   changed waiter and charge data even under the same scan token, and that the
   empty-roster report installation in `actions/event_refresh/_auto_refresh_capacity.py`
   cannot leave the ladder empty after a skipped apply. Include the clan charge and lone
   waiter's displayed facts in `_agent_display_hint_cache.py`.

4. **One source for the words.** Add `prompt_panel/_queue_reason.py` with a frozen input
   (weight, limits, units in use, shortfall, blockers, eligibility) and long and short
   renderings. Prefer the matched Rust waiter's facts for all three views, including
   requested weight, admission limit and request time. Fall back to the wait-source row
   for missing facts. In the no-limit path populate entries from the row so the default
   weight cannot replace a real request. Use the same render time for both ages. Keep
   the compact reason to the first blocker in display order.

5. **The field.** Add `prompt_panel/_agent_queue_field.py` with the state rules, own
   limit text, and a `ResponsiveQueueSection` modelled on `ResponsiveWaitSection`.
   Register it in `responsive_ranges`, the `ResponsiveHeaderSection` union and
   `_assemble_responsive_sections`. Pass it from `append_identity_fields` through
   `_AgentMetadataFields`, `build_header_text` and `finish_header_text` for both inline
   and detached identity. Send the same short form to `_identity_header_compact.py`. Use
   `wait_display_agent` to identify the waiter, and the selected row for the charge. For
   a running session, do not attribute the starter's settings to a different turn
   holding the units. Use that turn's settings when unambiguous. Import both new modules
   at the point of use so the startup import budget holds.

   Share one queued-state check across all views and wait suppression. A `WAITING` row
   with an actual queue rank can be at admission too. A request timestamp alone does not
   prove it. Use `row_shows_settled_gate_label` and `row_displays_live_monitor` to
   exclude display labels that only read `QUEUED` or `WAITING`. Preserve the real
   dependency and time lanes for pre-queue waits.

6. **Remove the old output.** Delete `_append_capacity_fields`,
   `_append_charged_capacity_field` and their label tables. Remove the `Queue:` block
   from `append_wait_field`, the `[capacity]` lane and its helpers from
   `_agent_wait_section.py`, and `prompt_panel/_multiplier_budget.py`. Retire
   `_queue_entry_capacity_detail` and its helpers, `ahead_count` and the
   `runner_queue_ahead_count` parameters. Move `authored_admission_limit` into the new
   field module. Queued rows still hide their satisfied dependency lanes so they have no
   `Wait:` block at all.

7. **Clan line.** Rename `_clan_capacity_line.py` to `_clan_queue_line.py` and move the
   queued extras from `_agent_display_clan_identity.py` into that field.
   `_agent_display_clan.py` bypasses the regular header builder. Carry the responsive
   range there too, in the detached identity or alongside the inline variable ranges.

8. **Docs.** Read `docs_writing.md` in memory first. Update the `Queue:` line,
   `N ahead`, `N parked`, and `[capacity]` text in `docs/reference/runner-slots.md`.
   Cover the Capacity marks section of `docs/reference/tui/agent-row-glyphs.md`, the
   `Weight:`, `Capacity:` and lone queued member's `Status:` text in
   `docs/reference/tui/agents-tab-grouping.md`, and the wait lanes in
   `docs/reference/tui/agents-main-deck.md`. Put the three terms and the
   `23 + 4 − 16 = 11` example in `runner-slots.md`, and link to it from the others.

## Tests

- Test every reason, multiple blockers, a released hold, singular `1 unit`, float noise
  (`0.8`, never `0.7999…`), absent shortfall and absent eligibility. Cover weight zero
  at and above a positive limit and with legacy zero capacity.
- Cover the field states for root, serial child, parallel member, session, monitor,
  gate, clan, remote and unnamed rows. Include a settled gate labelled `QUEUED` and a
  real ranked `WAITING` row. Test one and multiple queued clan members.
- Across status × capacity state × reason, rendered metadata has at most one `Queue:`
  label and no `Weight:`, `Capacity:`, `[capacity]`, `accounting` or `(queued)`. Scope
  assertions to generated fields so user text cannot trip them.
- Exercise a finished starter with a holding monitor, a queued `--code` turn (the
  screenshot), a shared claim, parallel clan members and all turns finished. Compare
  full, scoped delta and roster refreshes. Clan totals stay the same.
- Select the second of four waiters with the first absent from both loaded rosters. The
  header, chip and highlighted ladder entry still show rank 2 and agree on the reason.
  The total remains four. Verify both ages and the blocked count.
- With focus fixed on a folded session, change only the shortfall under the same scan
  token. Then test the turn acquiring and releasing a claim. Check that the open detail
  updates once per change and the session mark follows the charge.
- Check hanging indents at 56 and 110 columns for agent and clan fields, including
  detached identity. A long macro name must leave the compact queue rank visible.
- Update the existing tests that pin the old text, chiefly
  `test_agent_queue_section.py`, `test_agent_capacity_marks.py`,
  `test_agent_list_runner_slot_status.py`, `test_agent_wait_section.py`,
  `test_queue_capacity_multiplier_display.py`, `test_clan_queue_budget.py`,
  `test_agent_display_clan_hints_render.py`, `test_fleet_agents_projection_capacity.py`,
  `test_agent_display_wait_bead_statuses.py`, `test_agent_display_clan.py`,
  `test_capacity_roster_refresh_queued_status.py`,
  `test_agents_tab_delta_integration.py`, `test_run_agent_runner_slot_scan_capacity.py`,
  and `test_capacity_snapshot_parity.py`. Update the assertions in
  `test_ace_png_snapshots_agents.py` and `test_ace_png_snapshots_agents_clans.py` before
  regenerating images.

## Verification

1. Read `ace.md`, `tui.md`, `tui_perf.md`, `tui_screenshot.md` and `lint_and_test.md` in
   memory before coding. Add a deterministic scene for a session whose `--code` turn is
   queued. Capture and inspect live examples with `sase screenshot` for queued, running
   and finished agents where available.
2. Run `just fix-tui-screenshots` for the affected visual tests, including runner-slot,
   weighted, multiplier, capacity-accent, clan and fleet scenes. Inspect the report,
   resolve skipped captures and review each changed image. Check targeted goldens with
   `just fix-tui-screenshots --check` twice, once with `TZ=UTC`, with no drift or
   unstable captures.
3. Run `sase tool run check` on the final changes (`decisions:guarded-recipes`,
   `decisions:check-full-is-explicit`).
4. Record the bead return with that evidence, then close `sase-299`.

## Out of scope

- The capacity inspector, `sase agent load`, and `sase agent show`, which have their own
  layouts.
- Row badges (`w4`, `c16`, `▰4`), admission rules, and queue order.
