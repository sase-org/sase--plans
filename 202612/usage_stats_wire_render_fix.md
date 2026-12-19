---
tier: tale
title: Fix Usage Statistics wire integration, chart rendering, and close sase-203
goal:
  Align sase Usage Statistics loaders, renderers, visual snapshots, and docs with
  sase-core's real wire contracts and complete the landing closeout of epic sase-203.
size: medium
proposed_by: bbugyi200.athena.sase-203.land
proposed_with: agy/gemini-4-neon-xhigh
bead: sase-203
status: done
---

- **PARENT:**
  [202612/usage_stats_view.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_stats_view.md)
- **BEAD:**
  [sase-203](https://github.com/sase-org/sase--beads/blob/main/pages/sase-203/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-203.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-203.land.md)
- **COMMITS:**
  - [ce16d62](https://github.com/sase-org/sase/commit/ce16d622e314a08198f23c8659d254dc5c85a551)
    — fix(stats): align usage wire/render/telemetry with sase-core contracts

# Fix Usage Statistics Wire Integration, Chart Rendering, and Close `sase-203`

## 1. Context & Remaining Scope

Landing verification of epic `sase-203` (`plan:202612/usage_stats_view.md`) confirmed
that all five phases (`sase-203.1` through `sase-203.5`) landed cleanly in `sase-core`
and `sase`, `sase-core`'s Rust history store, read-only query reducer, additive
`AgentRunStatsRequestWire.provider` filter, and PyO3 bindings match the plan and all
five reviewer `DECISIONS`, and no post-start commits conflict. However, live end-to-end
verification against real `provider_usage_stats_query` output exposed unresolved
epic-caused wire-contract and rendering defects in `sase` (masked because existing
Python renderer/visual tests used hand-crafted mock dicts rather than Rust's actual wire
shape).

No `sase-core` edits are required. This tale fixes those remaining `sase` defects, adds
real end-to-end Rust-to-renderer test coverage, refreshes the Usage visual snapshots and
Admin Center reference doc, and closes `sase-203`.

### Governing Decisions & Domain Contracts

- **`decisions:rust-core-required`**: Consume `sase-core`'s real wire contracts directly
  (`UsageStatsWindowWire.bin_variants`, `UsageStatsPaceWire.state`,
  `UsageStatsProviderWire.headline_window_key`, `UsageStatsObservationPointWire`,
  `TelemetryRangeQueryResultWire.series`) with no Python fallback.
- **`decisions:corpus-before-mechanism`**: Keep all metrics deterministic.
- **`decisions:project-labels-never-keys`**: Preserve
  `ProjectDisplaySnapshot.label_for(...)` for project names in Drilldown local activity.
- **`decisions:check-full-is-explicit`**: Verify with `just fix`, targeted pytest,
  `just fix-tui-screenshots` (local + `TZ=UTC` `--check` on Usage visual snapshots), and
  `sase tool run check` (never `just check-full`).
- **`glossary:usage-window`**: Never merge or sum percentages across distinct windows.
- **Final `sase-203` DECISIONS (do not reopen)**: `chart_y_axis = used_percent`,
  `overview_default_lens = weekly`, `drilldown_local_activity = include`,
  `raw_retention_days = days_90`, `view_glyph = square_meter` (`▣`).

## 2. Implementation Steps

### 2.1 Fix Wire-Contract & Telemetry Integration in `src/sase/stats/usage/`

1. **`src/sase/stats/usage/models.py` & `src/sase/stats/usage/loader.py`**:
   - Carry configured `warn_percent: float = 75.0` and `critical_percent: float = 90.0`
     on `UsageStatsView` (populated from `settings.warn_percent` /
     `settings.critical_percent` in `load_usage_stats`) so chart renderers honor
     non-default configured thresholds instead of looking for non-existent fields on
     `UsageStatsWindowWire`.
   - Fix `_load_token_totals` in `src/sase/stats/usage/loader.py` to match `sase-core`'s
     `TelemetryRangeQueryResultWire` contract (mirroring
     `src/sase/stats/perf_query.py`):
     - Pass `kind="counter"`, `aggregation="sum"`, and
       `step_seconds=max(1, end_ts - start_ts)` to `query_range(...)`.
     - Sum numeric `point["value"]` entries across `payload.get("series", [])`
       (`series[].points[].value`), not the non-existent `payload.get("values")` key.
   - In `_load_drilldown_local_activity`:
     - Pass `resolved_machine` (from `machine` / `get_local_machine_name()`) instead of
       calling raw `socket.gethostname()`.
     - Resolve effective bounds from `range_info` (`effective_start_ts`,
       `effective_end_ts`) when `query.range.start_ts <= 0` (`-r all`) so telemetry
       token queries cover the effective history span rather than `0..now`.

### 2.2 Fix Chart Alignment, Bin Variants, and Cropping in `src/sase/stats/render/usage_charts.py`

1. **Unwrap Rust `UsageStatsBinVariantWire` dicts in `_bins(...)`**:
   - Rust emits `window["bin_variants"][variant]` as a mapping
     `{"step_seconds": ..., "sampled_bins": ..., "total_bins": ..., "bins": [...]}`.
   - When `selected` is a `Mapping`, extract `selected.get("bins")` (still accepting a
     bare list only if passed directly) before falling back to `window.get("bins")`.
2. **Prevent right-edge cropping by choosing a variant that fits the chart width**:
   - Accept an optional `max_width: int | None = None` (or `variant: str | None`) on
     `usage_band_chart` and `usage_sparkline`.
   - When `max_width` is provided (or derived from `ctx.width`), choose the widest
     available pre-binned variant in `("120", "60", "30", "15")` whose `len(bins)` fits
     within the target width (falling back to `"15"`), so Overview's `Trend` column and
     Drilldown's hero panel never drop the rightmost (most recent) time buckets via
     `overflow="crop"`.
3. **Fix band-chart row-0 shear and X-axis reset ticks**:
   - In `usage_band_chart`, align row 0 identically with rows `1..N` and the axis (when
     `selected` is `False`, emit no stray 2-space indent on rows `1..N` or axis; when
     `selected` is `True`, prefix row 0 with `▸ ` / `> ` and subsequent rows with
     `"  "`).
   - Render the X-axis cleanly with `FiraCode`-native glyphs (`─`, `╵`/`┴`, `└`, ASCII
     `-`, `^`, `+`) marking reset/exhausted buckets specifically instead of painting a
     solid comb of `╵` under every column, while keeping the reset/cap-hit bar semantics
     intact and honoring `warn_percent` / `critical_percent` passed from
     `UsageStatsView`.

### 2.3 Fix Overview, Drilldown, and Markdown Renderers

1. **`src/sase/stats/render/usage_overview.py`**:
   - Read `pace.get("state")` first (Rust's `UsageStatsPaceWire.state`) instead of
     `classification`/`kind`, so Overview renders `"depleting · 25.2 pp/d"` instead of
     `" · 25.2 pp/d"` or `"history only"`.
   - Size the `Trend` column chart using a `max_width` budget appropriate for the
     Overview table cell at `ctx.width` (wide/medium/narrow) so the entire time range
     including the latest buckets renders without right-edge cropping.
   - Pass `view.warn_percent` / `view.critical_percent` to `usage_band_chart`.
   - When `_secondary_chips` triggers on a low secondary window (`low < 20`), include
     the low indicator (e.g. `low 0%`) when the window has since recovered above 20%
     left so the reason the chip surfaced is explicit.
   - Show a dim `[history only]` badge on rows whose `provider_id` is in
     `view.history_only_providers` when `-D / --include-disabled` includes them.
2. **`src/sase/stats/render/usage_drilldown.py`**:
   - Read `pace.get("state")` first so the `Pace:` line renders on real Rust output.
   - Pass `provider.get("headline_window_key")` into `_focus_window(...)` and pick the
     lowest in-range `Low` window breaking ties via `headline_window_key` when neither
     `focused_window` nor `-w` is specified.
   - Format `Low in range` in the header and `Low` in the Windows table with
     `usage_left_text(100.0 - low)` (preserving `<1%` vs `0%` instead of rounding `0.4%`
     to `0%`).
   - Format numeric Unix timestamps (`observed_at`, `disable["expires_at"]`,
     `pace["projected_exhaustion_ts"]`, `low_neighbours[].observed_at`,
     `cycles[].cycle_start_ts`) into human-readable timestamps in `ctx.timezone` (e.g.
     `YYYY-MM-DD HH:MM TZ`) rather than printing raw Unix floats (`1769996400.0`).
   - Populate `Reset Cycles & Low Incidents` detail for Rust
     `UsageStatsObservationPointWire` rows from `roles` / `source` / `remaining_percent`
     when `"note"` is absent.
   - Fix token telemetry labels in `_local_activity` using an explicit map
     (`sase_llm_input_tokens_total` → `input`, `sase_llm_output_tokens_total` →
     `output`, `sase_llm_cache_read_tokens_total` → `cache read`) instead of
     `key.rsplit("_", 2)[-2]` (which produced `"tokens"` for every metric).
   - Size the 8-row hero chart `max_width` to the Panel's inner width
     (`max(15, ctx.width - 6)`) and pass `view.warn_percent` / `view.critical_percent`.
3. **`src/sase/stats/render/usage_markdown.py`**:
   - Read `pace.get("state")` first in Overview.
   - Pass `provider.get("headline_window_key")` into `_focus(...)` in Drilldown.
   - Format numeric Unix timestamps in `ctx.timezone` in Reset Cycles & Low Incidents.
   - Format `used_percent` / `peak_used_percent` with 1-decimal precision (matching Rich
     Drilldown) so `99.6%` used does not round to `100%` and mimic a cap hit.
   - Use readable token labels (`input`, `output`, `cache read`) in Local Activity.

### 2.4 Update Reference Docs, Tests, and Visual Snapshots

1. **Docs (`docs/reference/tui/admin-center.md`)**:
   - Update the Statistics tab section to describe all ten views (noting Usage as the
     10th view reached via picker search or `[` / `]`, keeping `1`–`9` shortcuts
     unchanged), note that both Perf and Usage mark the Project chip **not applied**,
     list Usage under `g` lens cycling, and link
     [`sase stats usage`](../cli/stats.md#sase-stats-usage) alongside
     `sase stats project`.
2. **Unit & End-to-End Tests**:
   - Update `tests/stats/_usage_render_fixtures.py` and
     `tests/stats/test_render_usage.py` to use Rust's real wire shape (`bin_variants` as
     dicts with `bins`, `pace.state`, `headline_window_key`, `reset_kind`, numeric
     timestamps) and assert row-0 chart alignment, non-cropped Overview trends, `<1%`
     Low formatting in Drilldown, human-formatted timestamps, and readable token labels.
   - Update `tests/stats/test_usage_loader.py` to test `_load_token_totals` against real
     `TelemetryRangeQueryResultWire`
     (`{"series": [{"points": [{"ts": ..., "value": ...}]}]}`) and `-r all` Drilldown
     bounds.
   - Add a real end-to-end Rust-to-Python test (in `tests/stats/test_usage_loader.py` or
     `tests/stats/test_render_usage.py`) that records observations via
     `record_provider_usage_observation` into a temporary `sase_home`, loads via
     `load_usage_stats` (Overview + Drilldown), and renders through
     `render_usage_stats`, `render_usage_stats_markdown`, and `usage_stats_envelope`,
     asserting real `pace.state`, unwrapped `bin_variants`, `<1%` vs `0%` fidelity,
     non-raw timestamps, and `FiraCode`-safe output.
3. **Visual Snapshots (`tests/ace/tui/visual/`)**:
   - Update `_usage_window` and `_populated_usage_stats` in
     `tests/ace/tui/visual/_ace_config_center_statistics_views.py` to use Rust's real
     wire shape (`bin_variants` dicts, `pace.state`, numeric timestamps formatted via
     `ctx.timezone`) AND make `cold_start=True` produce a genuine cold-start payload
     (live `Now` values, `store_exists=False`, empty historical bins, zero historical
     burn/resets).
   - Regenerate the three Usage PNG goldens via:
     `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py`
   - Visually inspect all three updated PNG goldens (confirming clean row-0 chart
     alignment, non-cropped Overview trends, readable timestamps, and honest cold-start
     KPIs).
   - Verify host-independence by running
     `just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py`
     twice (once with `TZ=UTC`) with zero `unstable` nodes.

### 2.5 Verify & Close Out Epic `sase-203`

Run these closeout steps in this same turn (do not wait for a commit SHA, push, or CI):

1. Run `just fix` and then `sase tool run check` (never `just check-full`). Confirm all
   lint, mypy, symvision, docs, and scoped test gates pass cleanly.
2. Run `sase bead epic-symbols sase-203`. Confirm zero `--epic-symbol` entries remain
   for `sase-203` (if any exist, resolve or re-key them per `symvision.md` before
   closing).
3. Close epic `sase-203` normally (never `--force`) with:
   `sase bead close sase-203 --note "<summary of wire/render/telemetry/visual/doc fixes, end-to-end Rust-to-renderer verification, visual snapshot TZ=UTC check, and sase tool run check pass>"`
4. Run `just symvision` after closing to confirm the Symvision whitelist is clean.
5. Open the `plans` sidecar repository via
   `sase repo open plans -r "Mark sase-203 plan status done after closing epic"` and set
   `status: done` in the frontmatter of
   `<printed-plans-path>/202612/usage_stats_view.md`.
6. Note: `sase-203` has no `parent_bead`, so no parent bead closeout is required. Commit
   both the primary `sase` repo and the opened `plans` repo in `/sase_final`.
