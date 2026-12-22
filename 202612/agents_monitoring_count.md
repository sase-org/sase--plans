---
tier: tale
size: medium
title: Count monitoring agents separately from running agents
goal:
  TUI running counts derived from loaded agents distinguish running from monitoring
  using the same rule as the Monitoring group.
decisions:
  header_word:
    ask:
      Should the new header count read "monitoring" instead of the task's literal
      "monitors"?
    choices:
      monitoring:
        Header reads "3 running · 8 monitoring", the same word as the Monitoring group
      monitors:
        Header reads "3 running · 8 monitors"; group banners still say "monitoring"
    default: monitoring
    why: The number counts agents, not monitor turns, and it matches the group banner.
    answer: monitoring
proposed_by: bbugyi200.athena.sase-23f--review
proposed_with: codex/gpt-6.3-astra
bead: sase-23f
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 16:18:35
status: wip
---

- **BEAD:**
  [sase-23f](https://github.com/sase-org/sase--beads/blob/main/pages/sase-23f/README.md)

# Count monitoring agents separately from running agents

Task bead: `sase-23f` (Bob task). Bryan's screenshot shows a header that says
`11 running` when 8 of those agents are only waiting on a sase monitor (`WATCHING CI`).
The capacity chip beside it says `cap 3/8`, so the two numbers look contradictory.

## Result

`BY_STATUS` grouping already splits these rows into a `Monitoring` group. Apply that
split to every running count derived from loaded agents. Using the numbers from the
screenshot:

| Surface          | Before                                         | After                                                        |
| ---------------- | ---------------------------------------------- | ------------------------------------------------------------ |
| Header strip     | `101 [11 running · 4 queued · 24 waiting · …]` | `101 [3 running · 8 monitoring · 4 queued · 24 waiting · …]` |
| Panel title      | `@default · 13 [R2 D11]`                       | `@default · 13 [M2 D11]`                                     |
| Panel title      | `@epic · 63 [R8 W21 D34]`                      | `@epic · 63 [R2 M6 W21 D34]`                                 |
| Clan row         | `sase (WATCHING CI) [R1 W2 D1]`                | `sase (WATCHING CI) [M1 W2 D1]`                              |
| Group banner     | `28 agents · 6 running`                        | `28 agents · 6 monitoring`                                   |
| Cap chip tooltip | `11 running nodes · …`                         | `3 running nodes · 8 monitoring · …`                         |

Presentation rules:

- **Order:** monitoring always comes right after running, matching the `BY_STATUS` group
  order (Stopped, Failed, Running, Monitoring, Queued, …).
- **Color:** `MONITOR_GLYPH_COLOR` (`#FFAF5F`, bold), the amber already used by the `⚙`
  gear and the `Monitoring` banner. Do not introduce a new hue.
- **Letter:** `M` in compact chips. It is unused today.
- **Zero:** the count is omitted at zero, so a session with no live monitors renders
  exactly as it does today. The header keeps its always-visible `N running`, so an
  all-monitoring roster reads `0 running · 8 monitoring`.

> [!decision] header_word = monitors Use `1 monitor` or `N monitors` in the header strip
> only. Match that choice in header examples, tests, and verification instructions.

## Definition

An agent is **monitoring** when its effective bucket is `Running` and its row displays a
live monitor's start label. That is exactly the existing `Monitoring` group rule
(`status_bucket_for` using `row_displays_live_monitor`). Apply the rule to each counted
agent. The tree groups whole clans by their outer status, so a mixed clan can stay under
Running while its chip and banner each show both running and monitoring. Never count the
synthetic clan or its monitor turns as extra agents.

These stay **running**, as they do in the grouping today: `FINALIZING`, `RETRYING`, and
a monitor whose command finished but whose follow-up agent is still being launched.

Keep one definition so the counts and the group can never disagree. The split is a TUI
presentation refinement of the shared `Running` bucket, like the existing grouping-only
label, so it stays in Python and needs no `sase-core` change
(`decisions:rust-core-required`). It needs no feature flag: it is complete in one change
and adds no user choice.

## Implementation

### 1. One shared predicate

- Move `row_displays_live_monitor` from
  `src/sase/ace/tui/models/agent_groups/_buckets.py` to
  `src/sase/ace/tui/models/_agent_session_lanes.py`, next to the other monitor-row
  helpers. `_agent_clan.py` cannot import it from `agent_groups` because
  `agent_groups/_tree_summary.py` already imports `_agent_clan`.
- Add `row_is_monitoring(row, bucket)` there: `bucket == "Running"` and
  `row_displays_live_monitor(row)`. Callers pass the effective bucket they already
  computed.
- Make `status_bucket_for` call it. Keep `row_displays_live_monitor` exported from
  `agent_groups`, and export the new helper through the `agent_session_members` facade.
- Correct the `MONITORING_STATUS_GROUP` comment. It says counts keep reading these rows
  as running. Queries, wait tokens, and integrations still do; counts will not.

### 2. Count models

Add `monitoring: int = 0` and stop counting those rows in `running`:

- `_agent_clan.py`: `ClanStatusCounts`, `_AgentSummaryStatusCounts`,
  `clan_member_counts`, and `_status_counts_for_projections` (which feeds both
  `sase_agent_status_counts` and `agent_summary_status_counts`). Use the projection's
  effective bucket. Classify monitoring before the raw `agent_is_asking` and
  `DISMISSABLE_STATUSES` checks. A live monitor can use `QUESTION` or `DONE` as its
  start label with an explicit Running bucket. Today the summary misclassifies or drops
  those rows. Leave the existing rules for other rows, including `Starting`, intact.
- `agent_tribe_summary.py`: `TribeStatusCounts`, `_status_counts`, and
  `_lane_status_counts`. Preserve the two projections. The tribe header counts a session
  owner once. The nested clan roster counts concrete agent turns and may show completed
  predecessors while the owner shows `M1`. Never fabricate a concrete agent for the
  monitor.
- `_member_roster.py`: `MemberRosterStatusCounts`, and its construction in
  `_agent_display_tribe_roster.py`.
- `_display_panel_titles.py`: `AgentPanelCounts` and `agent_panel_counts`. The status
  metrics must still sum to `lane_count`.
- `agent_groups/_tree_summary.py`: `_BannerSummary`, `compute_banner_summary`, and
  `banner_summary_text`, with `N monitoring` directly after `N running`.

**Keep runner-slot behavior unchanged.** `_display_running_lane_count` in
`agent_runner_slots.py` uses `.running` to estimate occupied slots when no capacity
limit is configured. Capture that original tally as `in_flight` on
`_AgentSummaryStatusCounts` in the same pass and use it here. Normally this is
`running + monitoring`. Preserve the original eligibility checks even for the label
collisions above so correcting a display count cannot change queue behavior. Keep the
existing extra occupancy check in place.

### 3. Compact chips

Add `monitoring` / `M` to `AGENT_COUNT_CHIP_METRICS`, `AGENT_COUNT_CHIP_METRIC_STYLES`,
and `format_agent_count_chip`. Then pass it at every call site. A missed site would
silently drop agents from its chip, because `running` no longer includes them:

- `_agent_list_render_agent.py` (clan rows)
- `_display_panel_titles.py` (tribe panel titles)
- `_agent_display_clan_identity.py` (two sites) and `_identity_header_compact.py`
- `_agent_display_tribe_header.py` and `_member_roster.py`
- `agents_archive/_rows.py` (Inbox pulse; see step 4)

`modals/node_finder_preview.py` builds its clan chip by matching display-status words,
so an agent showing `WATCHING CI` is already missing from it. Replace the chip tally in
`_append_identity` with `clan_member_counts(agent)`. Keep the separate list of actual
display words in `_append_clan_members`.

Leave the amber and grey `⚙N` badges alone. They count monitor turns, including one
still running under a session that reads Done, which `M` deliberately excludes.

### 4. Header strip and Inbox pulse

- `_display_detail_info.py`: turn the nine-value tuple from `_agent_info_metrics` into a
  `NamedTuple` with `monitoring` appended last to preserve numeric indexes. Replace the
  fixed nine-value unpack in `_update_agents_info_panel_impl` with named reads. Keep the
  generation-based cache key constant-time. Pass `monitoring` through both the
  `update_state` path and the `update_agent_counts` compatibility path, which must keep
  checking the target's signature as it does for `named_procs`. If an older target
  cannot accept `monitoring`, give it the combined count in its single running slot.
- `widgets/agent_info_panel.py`: store the count in both update methods, include it in
  `new_stable`, `old_stable` and the assignment from `new_stable` in `update_state`, and
  render it right after `running` in `_append_status_strip`. Style the number amber and
  the word dim, like its neighbors.
- `ArchiveInboxPulse` and `_archive_controller_pulse.py`: add `monitoring` to the model.
  Read it explicitly in `_pulse_from_header_metrics` (the starred unpack would discard
  it). In `_pulse_from_roster`, use `sase_agent_status_counts` on loaded roots for the
  split. Matching literal status words misses custom labels and counting child turns
  would double-count sessions.

### 5. Capacity tooltip and inspector

The running-versus-cap line compares the header's visible agent counts with machine-wide
capacity. A monitoring agent may hold capacity or have zero weight. Never infer the
split from the number or weight of claims.

- Add an optional `monitoring_nodes: int | None = None` beside `running_nodes` through
  `capacity_view`, `project_capacity_view`, `assemble_capacity_view`, `_running_line`,
  `AgentLoadIndicator` (`update_load`, its no-change check, a property,
  `_agent_load_tooltip` and its fallback `_running_tooltip_line`),
  `CapacityInspectorModal` (initial projection and `update_capacity_report`),
  `axe_service.py`, and `_auto_refresh_capacity.py`.
- Insert ` · N monitoring` after `N running nodes` only when N is above zero. Otherwise
  the existing strings stay byte-identical.
- Carry both optional numbers on `MachineCapacityView`. In
  `modals/_capacity_inspector_render.py`, `render_facts` currently splits
  `view.running_line` at `" running"` and discards the rest. Build its compact
  `3 running · 8 monitoring · … charged · … at 0` from the numbers, retaining the
  existing width-based wrap and the provenance-only case. Keep CLI output and the
  machine report unchanged.

### 6. The clan `l` jump

The footer names the group that `l` jumps into, and that word would now contradict the
chip: `running member` beside `[M1 W2 D1]`.

- Keep `clan_running_members` equal to the `R` chip by excluding monitoring members, and
  add `clan_monitoring_members` for `M`.
- `_clan_jump_members` in `_folding_clans.py` tries failed, stopped, running, then
  monitoring, with the word `monitoring`.
- In a mixed clan prefer a running member before a monitoring one, matching chip order.
  Keep list order within each group and leave tree sorting alone. Stop at the member
  session as before. A second `l` can enter its lone running monitor. Update the
  docstrings and the `l` comment in `src/sase/default_config.yml`.

### 7. Repaint correctness

`banner_render_key` in `_agent_list_render_cache.py` keys on each row's status and
bucket but not on monitor state. A row can change between running and monitoring without
changing either, for example when an author names a monitor's start label `RUNNING`,
which would leave a stale banner. Add the monitor state and the start/stop labels to the
member signature, for rows and their `runtime_children`. Include each child's
`status_bucket` too. The clan list row's render key already contains the whole counts
object.

- A cache miss helps only if the banner is rendered. The incremental path in
  `_display_incremental.py` calls `_try_patch_agent_row` in `_display_panel_patches.py`,
  which updates the row and title but skips the banner. When the running/monitoring
  split changes under a stable group key, use the existing affected-panel refresh
  machinery to repaint the owning banners. Cover `STANDARD` and a folded mixed clan
  whose outer status stays Running. Compare the member breakdown for that case. Keep
  unrelated panels and ordinary badge-only updates on their fast paths.
- In `widgets/prompt_panel/_agent_display_hint_cache.py`, add
  `row_is_monitoring(member, bucket)` to `_member_status_signature` so an open clan
  detail with hints cannot reuse an obsolete chip.
- In `actions/agents/_fleet_projection.py`, include the monitor fields in
  `_fleet_row_signature`. Its unchanged-refresh path copies only volatile host fields
  and would miss a change confined to the monitor fields.

Everything here reads fields already on the row. Add no I/O and no new refresh path.

## Unchanged on purpose

- **Authoritative remote L0 banners in `BY_MACHINE`.** Keep the host's combined running
  number. `FleetLogicalAgentCountsWire` rejects unknown fields, so adding one would
  break older peers. The local banner, remote L0 fallback without host counts, status
  subgroups, tabs, panels, and clans all use the split wherever they show running counts
  derived from loaded rows.
- **`status:` queries, `WAITING ▶1 ✓3` dependency tokens, `sase agent list`,** and the
  shared status buckets.
- **The cleanup panel's running count,** which means killable processes.
- **Row status words and the grouping itself.**

## Docs and help

Read `docs_writing.md` through `/sase_memory_read` before editing docs.

- `docs/reference/tui/agents-tab-grouping.md`: replace the two statements that a
  monitoring row still counts as running, update the header strip example and the `l`
  order, and note the remote-banner exception.
- `docs/reference/tui/agents-tab-panels.md`: add `M` to the chip legend, explain how `M`
  differs from `⚙N`, and update the clan `l` order here and in
  `docs/reference/agents/agent-clans.md`.
- `docs/reference/runner-slots.md` and `docs/guides/unstick-queued-agent.md`: running is
  no longer every Running-bucket node.
- `docs/reference/tui/agent-row-glyphs.md`: the `[R/W/D]` chip mention, if it needs the
  new letter to stay accurate.
- Help popup (`help_modal/agents_reference_sections.py`): fix the `running` row in
  Capacity and add a `monitoring` row (`Agents waiting on a live monitor`). Update the
  `l` entry in `help_modal/agents_mode_sections.py` to `Clan → F, S, R, then M`. Keep
  descriptions within 32 characters.

## Tests

Extend the existing suites rather than adding parallel ones:

- **Agreement:** over a mixed roster, compare `monitoring` to the number of unique
  countable agent nodes for which `status_bucket_for` returns `Monitoring`. Include a
  session mirroring a nested monitor and a mixed clan before and after folding. Check
  the owner and concrete projections separately.
- **Boundaries:** settled, settling, held, missing `monitor_state`, a custom label pair,
  and a Done session with a live monitor beneath it.
- **Totals:** panel metrics still sum to `lane_count`, and `running + monitoring` equals
  the old running count for ordinary standalone agents, sessions, and clans. Separately
  verify that the custom labels `QUESTION` and `DONE` on a live Running-bucket owner
  yield `M1` with no stopped or done count.
- **Every chip surface** in step 3 shows `M`, including the node finder preview.
- **Header:** order, style, zero omission, `0 running · N monitoring`, and a repaint
  when only `monitoring` changes.
- **Archive:** both the cached metrics and roster fallback yield the same `R` and `M`
  for a session with a custom monitor label.
- **Runner slots:** with no snapshot or limit, a lane moving from running to monitoring
  keeps `slots_in_use` and the waiter's `parked` flag unchanged.
- **Capacity:** cover both tooltip paths and the inspector on open and refresh. Check
  unchanged text at zero or `None` and narrow-width wrapping above zero.
- **Clan jump:** monitoring-only, mixed with monitoring first in list order, and failed
  or stopped still winning. Verify the footer and the second `l`.
- **Refresh:** change monitor state with the same status word and bucket. Check the
  banner and hint cache keys, fleet refresh signature, and the actual banner after
  incremental refresh. Verify a remote L0 with host counts stays combined while its
  status subgroup and the no-host-count fallback split.
- Update expectations that encoded the old behavior, including the
  `_agent_info_metrics()` tuples in the visual tests.

Add one PNG snapshot showing running and monitoring agents together, in the header, a
panel title, a clan row, and a banner. Refresh goldens with `just fix-tui-screenshots`
and inspect every changed image, including the new footer and help text. Check that the
longer strip fits alongside the capacity chip at a narrow terminal width.

## Finish

1. Run `just fix`, then the guarded check via `sase tool run check` as
   `lint_and_test.md` describes, handing long commands to `/sase_monitor`
   (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
2. Compare a live screenshot of the Agents tab with the table above if live monitors
   exist; otherwise rely on the new PNG snapshot.
3. Record the Bob return, which the bead requires before a done close. Cite the landed
   commit if one exists, otherwise use `-n '<reason>'`:

   ```bash
   sase bead return sase-23f -o done \
     -s 'Agent counts now show monitoring separately from running' \
     -v 'Open the Agents tab with a live monitor: header shows "N running · M monitoring"; panel and clan chips show M' \
     -e <commit SHA>
   ```

4. Close it: `sase bead close sase-23f --note "<what you verified>"`. Never edit files
   in the Bob vault.
