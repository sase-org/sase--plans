---
tier: epic
title: Usage Statistics view and sase stats usage
goal: "Add durable forward-only subscription-allowance history and query reduction in
  sase-core, a shared offline loader and FiraCode-safe renderers in sase, the sase stats
  usage CLI, and the tenth Admin Center Statistics view (Usage).

  "
decisions:
  chart_y_axis:
    ask:
      Should usage trend charts plot peak percent used rather than minimum percent
      remaining?
    choices:
      used_percent:
        Plot peak % used (0–100%) so idle plans stay quiet and cap hits spike red;
        badges stay % left
      remaining_percent:
        Plot min % left (0–100%) matching the TUI header, marking exact 0% cap hits with
        red ×
    default: used_percent
    why: Idle 99% plans stay quiet at baseline while badges keep familiar % left terms
    answer: used_percent
  overview_default_lens:
    ask:
      Should Overview default to one weekly headline lane per provider with
      secondary-window chips?
    choices:
      weekly:
        Show one 3-row weekly lane per provider with low/0% secondary chips; g/-g
        switches lenses
      all:
        Show one lane per retained (provider, window) by default; g/-g narrows to weekly
        or session
    default: weekly
    why: Fits five providers in one viewport without hiding intraday 5h exhaustions
    answer: weekly
  drilldown_local_activity:
    ask:
      Should single-provider Drilldown include a local machine activity correlation
      card?
    choices:
      include:
        Show local runs, models, projects, and optional tokens in Drilldown only
        (labeled correlation)
      omit:
        Keep Usage strictly subscription-allowance data everywhere, omitting local runs
        and tokens
    default: include
    why: Explains burn spikes inside Drilldown without coupling Overview to telemetry
    answer: include
  raw_retention_days:
    ask:
      How long should raw allowance samples be retained before folding into hourly
      rollups?
    choices:
      days_90:
        Keep 90 days of exact raw timestamps (~20–35 MiB) before folding into 2-year
        rollups
      days_14:
        Keep 14 days of raw samples (~5 MiB) and use 2-year hourly rollups beyond two
        weeks
    default: days_90
    why: Matches SASE's longest 90d preset so forensic low timestamps stay exact
    answer: days_90
  view_glyph:
    ask:
      Which FiraCode-native glyph should identify the Usage view in the picker and
      header?
    choices:
      square_meter:
        Use ▣ (U+25A3) for a distinct meter silhouette that never blurs with Perf or
        Footprint
      half_circle: Use ◒ (U+25D2) for a half-filled gauge silhouette echoing Perf's ◔
    default: square_meter
    why:
      ▣ stays visually distinct from every existing Statistics glyph at exact cell width
    answer: square_meter
phases:
  - id: core-history-store
    title: Add sase-core allowance history SQLite store and write hook
    size: medium
    depends_on: []
    description:
      "core-history-store: Implement the dedicated WAL-mode SQLite allowance history
      store (~/.sase/provider_usage_history.sqlite), extract per-window merge_window
      winners in sase_core::provider_usage::store, persist observations/cycles/events
      fail-open after releasing llm_provider_usage.lock, add opportunistic compaction
      with a 128 MiB cap and explicit prune helper, and pass sase tool run check in
      sase-core."
  - id: core-stats-query-bindings
    title:
      Add sase-core read-only usage stats reducer, provider run filter, and PyO3
      bindings
    size: medium
    depends_on:
      - core-history-store
    description:
      "core-stats-query-bindings: Implement the strict SQLITE_OPEN_READ_ONLY usage stats
      query reducer (uniform bins with 120/60/30/15 width variants, jitter-tolerant
      reset detection, burned_pp, noise-guarded single-cycle pace, cycle ledger, and
      low-incident neighbours), add an additive optional provider filter to
      AgentRunStatsRequestWire, expose and register PyO3 bindings with round-trip tests,
      and pass sase tool run check in sase-core."
  - id: usage-config-loader
    title:
      Ratchet sase-core pin and add usage history config, shared loader, and envelope
    size: medium
    depends_on:
      - core-stats-query-bindings
    description:
      'usage-config-loader: Ratchet sase-core-revision.txt and update
      tools/validate_sase_core_rs, add llm_provider.usage_metrics.history_days to config
      and sase.schema.json, wire Python usage/stats facades, build the Textual-free
      src/sase/stats/usage/ loader and usage_stats_envelope, add Usage grouping/legend
      constants to stats/registry.py, branch view == "usage" early in stats/loader.py,
      and add unit tests.'
  - id: usage-renderers-and-cli
    title: Add shared Rich/Markdown usage renderers and sase stats usage CLI
    size: medium
    depends_on:
      - usage-config-loader
    description:
      "usage-renderers-and-cli: Implement FiraCode-safe Rich Overview, Rich Drilldown,
      and Markdown renderers in src/sase/stats/render/usage_*.py with
      wide/medium/narrow/ASCII breakpoints, wire sase stats usage in
      src/sase/main/{parser_stats,stats_handler, stats_handler_usage}.py, add renderer
      and CLI tests, and run just fix and sase tool run check."
  - id: tui-statistics-usage-and-docs
    title: Integrate Usage into Admin Center StatisticsPane, visual snapshots, and docs
    size: medium
    depends_on:
      - usage-renderers-and-cli
    description:
      "tui-statistics-usage-and-docs: Append usage as the 10th view in
      STATISTICS_VIEW_SPECS (keeping digit shortcuts strictly 1-9), wire StatisticsPane
      painting, Project not-applied styling, in-memory
      j/k/g/Enter/Backspace/click/resize interactions, and StatisticsHelpModal Usage
      help; update 9-view tests and Statistics PNG goldens plus new Usage visual
      snapshots; update reference docs; and run just fix and sase tool run check."
proposed_by: bbugyi200.athena.research.76.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 08:42:15
status: wip
---

- **PROMPT:**
  [prompts/202612/usage_stats_view.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/usage_stats_view.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                         | Why                                                                                                                                 |
| ------------ | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/usage_stats_view/usage_stats_view__final.md][1] | Consolidated research design, storage architecture, visual mockups, and acceptance matrix for Statistics Usage and sase stats usage |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/usage_stats_view/usage_stats_view__final.md

<!-- sase:links:end -->

# Usage Statistics View & `sase stats usage` Implementation Plan

## 1. Goal & Research Lineage

Implement **Admin Center `Statistics → Usage`** (the 10th Statistics view) and its
shared CLI counterpart **`sase stats usage`**, backed by a forward-only
subscription-allowance history store and deterministic query reducer in `sase-core`.

This plan derives from the consolidated research report
`research:202612/usage_stats_view/usage_stats_view__final.md` (verdict: **BUILD**). It
adopts the report's recommended architecture and all eight requirement adjustments as
the baseline, reconciled against direct codebase verification in `sase` and the linked
`sase-core` repository.

### Governing Decisions & Domain Contracts

- **`decisions:rust-core-required`**: All allowance history storage, compaction,
  time-bin reduction, reset/cycle detection, pace math, and low-incident neighbour
  extraction live in `sase-core` (`crates/sase_core/src/provider_usage/`) exposed via
  `sase_core_py`, with no Python fallback and with `sase-core-revision.txt` ratcheted
  before `sase` consumes the bindings.
- **`decisions:corpus-before-mechanism`**: All metrics stay deterministic (observed
  peaks/lows, cumulative burn, in-cycle linear pace); ML forecasting, cross-machine
  allowance sync, and automated alias routing remain out of scope.
- **`decisions:project-labels-never-keys`**: Any project names shown in the Drilldown
  local-activity correlation card resolve through
  `ProjectDisplaySnapshot.label_for(...)` (`PROJECT_NAME`), never raw directory keys.
- **`glossary:usage-window`**: Overlapping usage windows are independent percentages;
  never sum, average, or merge percentages across distinct window keys in Rust, JSON,
  CLI, or TUI layers.

## 2. Verified Codebase Findings & Requirement Adjustments

Direct verification against `sase` and `sase-core` confirmed the report's core audit
(`store.rs` lines 302–364 and 1155–1314, `telemetry/store.rs` `enable_wal_mode` retry
helper, bundled `rusqlite 0.32`, `STATISTICS_VIEW_DIGIT_MAP` `1`–`9`,
`provider_style_for`, `provider_emoji_badge`, `usage_percent_color`) and surfaced five
concrete implementation details that this plan explicitly addresses:

1. **`AgentRunStatsRequestWire` lacks a `provider` filter today**: In
   `crates/sase_core/src/agent_stats/wire.rs`, `AgentRunStatsRequestWire` accepts
   `project` and `macro_focus` but not `provider`, so `query_run_stats` cannot return
   per-provider run totals (`runs`, `completed`, `failed`) and per-provider
   `work.projects` for the Drilldown local-activity card. Phase 2 adds an additive
   `#[serde(default)] pub provider: Option<String>` field to `AgentRunStatsRequestWire`
   (backward-compatible, no schema bump) and filters rows in
   `crates/sase_core/src/agent_stats/run/query.rs` using the same `provider_key`
   resolution as `Statistics → Providers`.
2. **`sase-core-revision.txt` cannot be ratcheted in the same turn that edits
   `sase-core`**: `tools/ratchet_core_revision` pins to `sase-core`'s remote HEAD, which
   only advances after `/sase_final` commits and pushes the `sase-core` phases.
   Therefore Phases 1–2 land purely in `sase-core`, and Phase 3 ratchets
   `sase-core-revision.txt` and updates `tools/validate_sase_core_rs` once Phases 1–2
   have landed.
3. **`sase.schema.json` must change in lockstep with `default_config.yml`**:
   `tests/test_config_schema.py` validates `src/sase/default_config.yml` against
   `src/sase/config/sase.schema.json`, and `tools/render_config` (invoked by `just fix`)
   generates config reference docs from `sase.schema.json`. Adding
   `llm_provider.usage_metrics.history_days` requires updating both files.
4. **`k` navigation on Usage requires explicit routing around Footprint's
   `keep_feature`**: `src/sase/default_config.yml` binds
   `statistics.prev_row: "up,ctrl+p"` and `statistics.keep_feature: "k"`. Returning
   `False` from `check_action("keep_feature", ...)` on `usage` does not automatically
   dispatch `k` to `action_prev_row`. Phase 5 routes `k` to `action_prev_row` when
   `self._view == "usage"` and `#statistics-custom-range` is unfocused (without breaking
   Footprint's `k` → `keep_feature` or custom user rebinds).
5. **Four KPI cards in `#statistics-body` and wider 9-view test/golden blast radius**:
   `StatisticsPane`'s `#statistics-tiles` row holds five fixed `_StatTile` widgets,
   whereas Usage Overview uses four responsive KPI cards shared with `sase stats usage`.
   Keep `#statistics-tiles` hidden on `usage` (matching `projects`) and paint the entire
   Usage Overview and Drilldown inside `#statistics-body`. Appending the 10th view also
   updates additional 9-view assertions in `test_statistics_view_picker_modal.py`,
   `test_statistics_view_picker_burst.py`, `test_statistics_pane_filters.py`,
   `test_statistics_legends_states.py`, `test_statistics_help_modal.py`, and existing
   Statistics/picker PNG goldens showing `N/9`.

### Baseline Adjustments Adopted from Research

- Scope `Usage` strictly to **subscription allowance windows over time**; local
  runs/tokens appear only inside Drilldown when `drilldown_local_activity = include`.
- Capture allowance history **forward-only** in a sibling WAL SQLite store
  (`~/.sase/provider_usage_history.sqlite`) with zero extra provider CLI/API probes;
  cold start renders live `Now` values with an honest coverage banner
  (`"History starts with the next observation"`).
- Default provider scope to `eligible_usage_providers()` (including routing-disabled
  providers with a `[disabled]` badge, ignoring header `indicator` hiding), plus a
  `History only` group / `-D / --include-disabled` for non-eligible providers with
  retained samples in range.
- Keep `Project` scope chip visible and dimmed (`· not applied`) like `Perf`, preserving
  the user's filter for other views; bind `sase stats usage -p/--provider` to provider
  IDs (`-p sase` exits `2`).
- Keep both TUI (`r`) and CLI strictly **offline and read-only**
  (`SQLITE_OPEN_READ_ONLY` never creates, migrates, or prunes the database).
- Keep `STATISTICS_VIEW_DIGIT_MAP` strictly `1`–`9` (never map `"usage": "0"`), and use
  only `FiraCode`-native chart glyphs (`▁..█`, `─│╵┼┴`, `·`, `×`, never Braille or `↻`).

## 3. Architecture & Contracts

### 3.1 Storage Schema & Write-Hook Contract (`sase-core`)

Store location: `~/.sase/provider_usage_history.sqlite` (`0600` file mode, `0700` parent
directory), WAL mode (`PRAGMA journal_mode = WAL` using a retry loop modeled on
`crates/sase_core/src/telemetry/store.rs::enable_wal_mode`,
`PRAGMA synchronous = NORMAL`, `busy_timeout = 250 ms`).

Tables:

- `meta (key TEXT PRIMARY KEY, value TEXT)`: `schema_version` (`1`), `storage_epoch`,
  `earliest_sample_ts`, `last_compacted_ts`, `truncated_before_ts`.
- `usage_series`:
  `(series_id INTEGER PRIMARY KEY, provider TEXT, context_id TEXT, account_generation INTEGER, storage_epoch INTEGER, window_key TEXT, window_label TEXT, period_kind TEXT, scope_kind TEXT, scope_label TEXT, weekly_all INTEGER, first_observed_ts REAL, last_observed_ts REAL)`
  with unique index on
  `(provider, context_id, account_generation, storage_epoch, window_key, period_kind, scope_kind, scope_label)`.
- `usage_samples` (Tier 0, `WITHOUT ROWID`, `PRIMARY KEY (series_id, observed_at)`):
  `used_percent REAL`, `resets_at REAL NULL`, `period_start REAL NULL`,
  `duration_seconds REAL NULL`, `vendor_state INTEGER`, `source INTEGER`,
  `ordering_token REAL`, `received_at REAL`.
- `usage_rollup_1h` (Tier 1, `WITHOUT ROWID`, `PRIMARY KEY (series_id, bucket_ts)`):
  `sample_count`, `used_min`, `used_max`, `used_first`, `used_last`, `resets_at_last`,
  `reset_count`, `exhausted_count`, `rejected_count` (730-day retention).
- `usage_cycles` (Tier 2, `PRIMARY KEY (series_id, cycle_start_ts)`):
  `expected_reset_ts`, `actual_reset_ts`, `first_observed_ts`, `last_observed_ts`,
  `sample_count`, `start_used_percent`, `peak_used_percent`, `end_used_percent`,
  `burned_pp`, `first_exhausted_ts`, `max_jump_pp`, `reset_kind` (`active` | `scheduled`
  | `early_reset` | `inferred_drop`) (730-day retention).
- `usage_events` (Tier 3, indexed on `(provider, ts)`): `exhausted`, `reset_scheduled`,
  `reset_early` (`Δused <= -15 pp` without crossing `resets_at`), `spike_anomaly`
  (`Δused >= +25 pp` within `<= 15m`), `collector_error_start`, `collector_recovered`,
  `inventory_removed`, and `account_generation_changed` (365-day retention).

Write-hook invariants in `crates/sase_core/src/provider_usage/store.rs`:

1. Extract winning per-window observations directly inside `merge_window` (never from
   raw incoming envelopes or full post-merge `record.windows` maps), skipping expired
   observations (`resets_at <= observed_at`) or readings timestamped before
   `period_start`.
2. Emit sparse transition events for `UsageCollectionOutcome::Error`
   (`collector_error_start`, and `collector_recovered` on the next `Ok`), complete
   inventory removals (`reconcile_complete_inventory` / `authoritative_empty`), and
   `account_generation` / `storage_epoch` advances — never synthesize a `0%` window
   sample.
3. Commit `~/.sase/llm_provider_usage.json` under `llm_provider_usage.lock` first,
   release the lock, then write the extracted history batch fail-open when
   `history_retention_days > 0`.
4. Conditionally upsert on `(series_id, observed_at)` only when the incoming
   `(ordering_token, received_at)` wins over any existing row at that timestamp.
5. Swallow SQLite failures (lock timeout, read-only FS, corrupt DB, newer
   `schema_version`) into a sanitized non-fatal diagnostic without failing
   `record_provider_usage_observation`, touching routing disables, or triggering
   retries.
6. Run opportunistic compaction at most once per hour during writes: fold
   `usage_samples` older than `history_retention_days` into `usage_rollup_1h` (never
   averaging away `used_max` peaks), evict expired rollups/cycles/events, and enforce a
   `128 MiB` size cap via bounded oldest-first batch eviction updating
   `meta.truncated_before_ts`.

> [!decision] raw_retention_days = days_90 Default
> `llm_provider.usage_metrics.history_days` to `90` in `sase-core`'s default retention
> constant, `src/sase/default_config.yml`, `src/sase/config/sase.schema.json`, and
> `src/sase/llm_provider/usage/config.py`.

> [!decision] raw_retention_days = days_14 Default
> `llm_provider.usage_metrics.history_days` to `14` in `sase-core`'s default retention
> constant, `src/sase/default_config.yml`, `src/sase/config/sase.schema.json`, and
> `src/sase/llm_provider/usage/config.py`, keeping raw samples for two weeks while
> retaining 2-year `usage_rollup_1h` and `usage_cycles` rows identically.

### 3.2 Query Reducer & Wire Contract (`sase-core`)

`query_provider_usage_stats` (`provider_usage_stats_query` PyO3 binding,
`PROVIDER_USAGE_STATS_WIRE_SCHEMA_VERSION = 1`):

- Strict read-only: if `provider_usage_history.sqlite` does not exist, return
  `store_exists: false` merged with the live snapshot from
  `load_provider_usage_store_with_floors` without creating any file. When present, open
  with `OpenFlags::SQLITE_OPEN_READ_ONLY` and fail cleanly if `schema_version > 1`.
- Half-open `[start_ts, end_ts)`, clamping `end_ts <= now`. For `start_ts <= 0`
  (`-r all`), anchor `start_ts` at the earliest sample among selected providers (never
  1970). For explicit ranges, preserve the requested X-axis and mark pre-history bins
  (`pre_history: true`) distinctly from mid-range gaps.
- Choose the smallest uniform step in
  `(5m, 10m, 15m, 30m, 1h, 2h, 3h, 6h, 12h, 24h, 48h, 72h, 7d, 14d, 30d)` yielding
  `<= 120` canonical bins, and precompute coarsened variants for `60`, `30`, and `15`
  cells (`bin_variants: {"120": ..., "60": ..., "30": ..., "15": ...}`) so TUI resizes
  never re-query SQLite.
- Each sampled bin carries `start_ts`, `end_ts`, `sample_count`, `peak_used_percent`,
  `low_remaining_percent` (`100 - peak_used_percent`), `min_used_percent`,
  `last_used_percent`, `reset_count`, `exhausted`, `pre_history`; unsampled bins emit
  `null` percentages (never `0`).
- Reset detection between consecutive samples `(prev, curr)` of one series:
  - `curr.resets_at - prev.resets_at > 300s`, OR
  - `curr.period_start - prev.period_start > 300s`, OR
  - `prev.observed_at < prev.resets_at <= curr.observed_at` with
    `curr.used_percent < prev.used_percent`, OR
  - `curr.used_percent <= prev.used_percent - 15.0` without crossing `resets_at`
    (`early_reset`).
- Metrics per window: `low_remaining_percent`, `low_observed_at`, `peak_used_percent`,
  `last_remaining_percent`, `last_observed_at`, `burned_pp` (sum of positive in-cycle
  increments plus each post-reset cycle's initial usage), `window_equivalents`
  (`burned_pp / 100.0`), `reset_count`, `cap_hit_count`, `anomaly_count`,
  `sampled_bins`, `total_bins`, `longest_silence_seconds`.
- Single-cycle pace (active reset cycle only; never spans a reset; requires
  `elapsed >= 30m` and `sample_count >= 2`): uses reported `duration_seconds` or nominal
  classified period (`604,800s` weekly, `18,000s` 5h session, with
  `nominal_duration: true` when inferred); classifies `idle` (`burned_pp < 2.0`),
  `flat`, `depleting` (`pace_ratio`, `pp_per_day`, `projected_exhaustion_ts` when
  `pace_ratio > 1.0`), `exhausted`, or `insufficient`.
- Low-incident forensic neighbours (`low_neighbours`): preceding observation, most
  recent occurrence of the range low, first observation after recovery/reset, and final
  observation in range.
- Never emit any combined multi-window percentage field.

### 3.3 Shared Loader, Renderers, CLI, and TUI (`sase`)

> [!decision] chart_y_axis = used_percent Render Overview 3-row lanes and Drilldown
> 8-row hero charts on a `0–100% used` Y-axis using each bucket's `peak_used_percent`
> (`used_max`), shifting cells at or above `critical_percent` (default `90%`) to
> `#FF5F5F`, while displaying `Left` (now) and `Low` (min remaining in range) badges in
> `% left` using `usage_percent_color`. Legend copy explains
> `% used (0% floor → 100% cap)`.

> [!decision] chart_y_axis = remaining_percent Render Overview 3-row lanes and Drilldown
> 8-row hero charts on a `0–100% left` Y-axis using each bucket's
> `low_remaining_percent` (`remaining_min`), painting an explicit critical red `×` on
> the baseline whenever `low_remaining_percent == 0` so exhausted buckets never vanish,
> and shifting threshold lines in Drilldown to `100 - warn_percent` (`25%`) and
> `100 - critical_percent` (`10%`). Legend copy explains
> `% left (100% full → 0% cap hit ×)`.

> [!decision] overview_default_lens = weekly Set
> `DEFAULT_USAGE_GROUP_BY: UsageGroupBy = "weekly"` for both `StatisticsPane` and
> `sase stats usage`. On the `weekly` lens, render one 3-row headline lane per provider
> plus inline secondary-window chips highlighting any secondary window `< 20% left` or
> `0% low` in range; `g` / `-g` cycles `weekly` → `session` → `all` in-memory.

> [!decision] overview_default_lens = all Set
> `DEFAULT_USAGE_GROUP_BY: UsageGroupBy = "all"` for both `StatisticsPane` and
> `sase stats usage`, rendering one lane per retained `(provider, window_key)` by
> default while keeping `g` / `-g` cycling `all` → `weekly` → `session` in-memory (with
> inline secondary-window chips shown when on `weekly`).

> [!decision] drilldown_local_activity = include In Phase 2, add the additive
> `provider: Option<String>` filter to `AgentRunStatsRequestWire` in `sase-core`. In
> Phase 3, query `query_run_stats(..., provider=provider_id)` plus optional telemetry
> token totals (`sase_llm_input_tokens_total`, `sase_llm_output_tokens_total`,
> `sase_llm_cache_read_tokens_total`, silently omitted if telemetry is
> disabled/unavailable) only when loading single-provider Drilldown, resolving project
> labels through `ProjectDisplaySnapshot`. In Phase 4–5, render the
> `"Local activity on <machine> (correlation, not billing)"` panel beside (wide `>= 108`
> cols) or below (`< 108` cols) the Reset Cycles & Low Incidents panel in Drilldown and
> expose `local_activity` on that provider in JSON.

> [!decision] drilldown_local_activity = omit Still omit local runs and telemetry
> queries from both Overview and Drilldown in `src/sase/stats/usage/loader.py` (set
> `local_activity: null` in JSON and skip `query_run_stats`/telemetry calls), rendering
> the Reset Cycles & Low Incidents panel full-width in Drilldown. Phase 2's additive
> `AgentRunStatsRequestWire.provider` filter may be skipped when this choice is
> selected.

> [!decision] view_glyph = square_meter Set `glyph="▣"` (`U+25A3`) on the `usage` entry
> in `STATISTICS_VIEW_SPECS`.

> [!decision] view_glyph = half_circle Set `glyph="◒"` (`U+25D2`) on the `usage` entry
> in `STATISTICS_VIEW_SPECS`.

## 4. Phased Implementation Plan

### Phase 1: `core-history-store` (`sase-core`)

Open the linked repository with `sase repo open sase-core` and read its `AGENTS.md`
before editing.

1. **Create `crates/sase_core/src/provider_usage/history/`**:
   - `mod.rs`: facade with `mod` / `pub use` only (per `sase-core/AGENTS.md`), exporting
     schema constants
     (`PROVIDER_USAGE_HISTORY_FILENAME = "provider_usage_history.sqlite"`,
     `PROVIDER_USAGE_HISTORY_SCHEMA_VERSION = 1`, `DEFAULT_USAGE_HISTORY_DAYS = 90` or
     `14` per `raw_retention_days`, `MAX_USAGE_HISTORY_BYTES = 128 * 1024 * 1024`),
     writer/compaction types, and `prune_provider_usage_history`.
   - `schema.rs`: SQLite open/init with `0700` parent dir, `0600` DB permissions on
     Unix, `enable_wal_mode` retry loop (`busy_timeout = 250ms`),
     `PRAGMA synchronous = NORMAL`, DDL for `meta`, `usage_series`, `usage_samples`
     (`WITHOUT ROWID`), `usage_rollup_1h` (`WITHOUT ROWID`), `usage_cycles`, and
     `usage_events`, plus `schema_version` guard rejecting newer schemas.
   - `writer.rs`: `HistoryBatch` type holding winning per-window observations, sparse
     transition events, and account-context/storage-epoch metadata; conditional upsert
     on `(series_id, observed_at)` winning on `(ordering_token, received_at)`;
     incremental maintenance of `usage_cycles` and `usage_events` (exhausted,
     `reset_scheduled`, `reset_early`, `spike_anomaly`, collector transitions, inventory
     removals, generation advances); fail-open wrapper returning a sanitized optional
     diagnostic without propagating SQLite errors.
   - `compaction.rs`: opportunistic hourly compaction folding raw `usage_samples` older
     than `history_retention_days` into `usage_rollup_1h` (preserving `used_min`,
     `used_max`, `used_first`, `used_last`, `resets_at_last`, `reset_count`,
     `exhausted_count`, `rejected_count`), pruning `usage_rollup_1h` / `usage_cycles` >
     730d and `usage_events` > 365d, enforcing the `128 MiB` safety cap via oldest-first
     bounded batch eviction updating `meta.truncated_before_ts`, and
     `prune_provider_usage_history(sase_home, retention_days, now)`.
2. **Hook `crates/sase_core/src/provider_usage/store.rs`**:
   - Thread a `HistoryCollector` through `merge_observation_into_record`,
     `merge_ok_observation`, `merge_window`, and `reconcile_complete_inventory` so only
     per-window `merge_window` winners (excluding expired or pre-`period_start`
     readings) and explicit state-transition events are captured.
   - Track `storage_epoch` when `llm_provider_usage.json` is freshly created at
     generation `1` while the history DB already contains prior series.
   - Add
     `record_provider_usage_observation_with_history(sase_home, observation, now, history_retention_days: Option<u32>)`
     (preserving `record_provider_usage_observation` calling it with `None`, which uses
     the default retention days; `Some(0)` disables history writes).
   - Release `llm_provider_usage.lock` BEFORE invoking the fail-open history writer so
     `llm_provider_usage.json` latency and lock contention stay completely untouched.
3. **Tests & verification**:
   - Add `crates/sase_core/src/provider_usage/history/tests.rs` covering: partial Claude
     stream updates, late out-of-order multi-window batches where window A loses and
     window B wins, `Unchanged` replays, `Error` probes (`collector_error_start` /
     `collector_recovered`, zero `0%` samples), `authoritative_empty` / inventory
     removal events, expired/pre-`period_start` filtering, lock timeout / read-only FS /
     corrupt SQLite / newer `schema_version` fail-open isolation,
     `history_retention_days = Some(0)`, hourly compaction preserving `100%` peaks
     before resets, and `128 MiB` cap eviction.
   - Run `sase tool run check` in `sase-core`.

### Phase 2: `core-stats-query-bindings` (`sase-core`)

Open `sase-core` with `sase repo open sase-core`.

1. **Read-only query reducer (`crates/sase_core/src/provider_usage/history/query.rs` &
   `wire.rs`)**:
   - Define `PROVIDER_USAGE_STATS_WIRE_SCHEMA_VERSION = 1` and serde `*Wire`
     request/response structs (`ProviderUsageStatsQueryRequestWire`,
     `ProviderUsageStatsQueryResponseWire`, coverage/diagnostics,
     provider/window/bin/cycle/event/pace/low-neighbour wires) exported from
     `sase_core::provider_usage`.
   - Implement `query_provider_usage_stats`:
     - Read live snapshot via `load_provider_usage_store_with_floors` (honoring
       `cadence_seconds`, `warn_percent`, `critical_percent`, `provider_min_intervals`).
     - If `provider_usage_history.sqlite` is absent, return `store_exists: false` merged
       with live snapshot windows and zero file creation.
     - If present, open strictly with `OpenFlags::SQLITE_OPEN_READ_ONLY`, verify
       `schema_version <= PROVIDER_USAGE_HISTORY_SCHEMA_VERSION`, query `usage_samples`
       (and `usage_rollup_1h` for portions older than raw coverage), `usage_cycles`, and
       `usage_events`.
     - Implement uniform bin sizing (`<= 120` canonical bins + precomputed `60`, `30`,
       `15` cell variants), `-r all` anchoring at `earliest_sample_ts`, pre-history vs
       mid-range gap markers (`null` percentages on empty buckets), jitter-tolerant
       reset detection (`300s` tolerance + `<= -15 pp` `early_reset`), `burned_pp` &
       `window_equivalents`, noise-guarded single-cycle `pace` (with nominal duration
       flags), `longest_silence_seconds`, headline window selection, and
       `low_neighbours` forensic points.
     - Enforce `glossary:usage-window`: zero summed/merged window percentage fields.
2. **Provider run filter in `crates/sase_core/src/agent_stats/`** (when
   `drilldown_local_activity = include`):
   - Add `#[serde(default)] pub provider: Option<String>` to `AgentRunStatsRequestWire`
     in `crates/sase_core/src/agent_stats/wire.rs` (additive, backward-compatible).
   - Filter in-window rows in `crates/sase_core/src/agent_stats/run/query.rs` against
     the normalized `provider_key(&record, &row).provider` when `request.provider` is
     `Some(...)`, plus unit test in
     `crates/sase_core/src/agent_stats/run/tests/query.rs`.
3. **PyO3 bindings (`crates/sase_core_py/src/provider_policy/`)**:
   - Add `provider_usage_stats_wire_schema_version`, `provider_usage_stats_query`
     (releasing GIL via `py.allow_threads`), and `provider_usage_history_prune`
     (releasing GIL).
   - Extend `provider_usage_record_observation` signature additively with
     `history_retention_days = None`
     (`#[pyo3(signature = (sase_home, observation, now, history_retention_days = None))]`)
     so existing 3-argument callers stay backward-compatible.
   - Register every new function in `register_provider_policy` in
     `crates/sase_core_py/src/provider_policy/mod.rs` (import directly from
     `sase_core::provider_usage`, not `prelude.rs`, per `sase-core/AGENTS.md`).
   - Add PyO3 round-trip tests in `crates/sase_core_py/src/provider_policy/tests.rs`
     (and `agent_stats` binding test if `provider` filter is added).
4. **Verify**: Run `sase tool run check` in `sase-core`.

### Phase 3: `usage-config-loader` (`sase`)

1. **Ratchet `sase-core` pin and validate bindings**:
   - Run `just ratchet-core-revision` so `sase-core-revision.txt` advances past Phases
     1–2.
   - Register `provider_usage_stats_wire_schema_version`, `provider_usage_stats_query`,
     and `provider_usage_history_prune` in `tools/validate_sase_core_rs`
     (`REQUIRED_BINDINGS`, `EXPECTED_PROVIDER_USAGE_STATS_WIRE_SCHEMA_VERSION = 1`, and
     a lightweight read-only cold-start smoke probe).
2. **Config, JSON Schema, and Facades**:
   - Add `history_days: 90` (or `14` per `raw_retention_days`) to
     `llm_provider.usage_metrics` in `src/sase/default_config.yml` and
     `src/sase/config/sase.schema.json` (integer `>= 0`, `0` disables history writes).
   - Add `history_days: int` to `UsageMetricsSettings` and
     `get_usage_metrics_settings()` in `src/sase/llm_provider/usage/config.py` (with
     validation falling back to default on negative/non-int values).
   - Update `src/sase/llm_provider/usage/_facade.py::record_provider_usage_observation`
     to pass `history_retention_days` (defaulting to
     `get_usage_metrics_settings().history_days`), and add
     `query_provider_usage_stats(...)` and `prune_provider_usage_history(...)` facades
     (re-exported in `store.py` / `__init__.py` as appropriate).
   - Add optional `provider: str | None = None` parameter to
     `src/sase/stats/query.py::query_run_stats` (when
     `drilldown_local_activity = include`).
3. **Shared Textual-Free Loader, View Model, Registry Constants, & Envelope**:
   - Add `UsageGroupBy = Literal["weekly", "session", "all"]`, `DEFAULT_USAGE_GROUP_BY`
     (per `overview_default_lens`), `USAGE_REPORT_GROUPINGS`, `USAGE_GROUP_ORDER`, and
     `USAGE_REPORT_LEGENDS` to `src/sase/stats/registry.py` (do **not** append `"usage"`
     to `STATISTICS_VIEW_SPECS` yet — Phase 5 wires the TUI view so Phase 3 stays 100%
     green).
   - Create `src/sase/stats/usage/` (`__init__.py`, `models.py`, `query.py`,
     `loader.py`, `view.py`):
     - `UsageStatsQuery` (`range`, `preset`, `providers`, `windows`, `group_by`,
       `include_disabled`, `drilldown_provider`).
     - Offline loader combining `eligible_usage_providers()`,
       `get_usage_metrics_settings()`, `peek_active_provider_disables(now=...)`, and
       Rust `provider_usage_stats_query(...)`.
     - Validate explicit provider IDs against eligible + registered + retained-history
       provider IDs, raising `UsageStatsUsageError` (CLI exit `2`) on unknown names
       (e.g. project name `sase`) while listing valid provider IDs.
     - On single-provider Drilldown only (when `drilldown_local_activity = include`),
       call `query_run_stats(..., provider=provider_id)` + optional telemetry token
       totals (`sase_llm_{input,output,cache_read}_tokens_total` via
       `sase.telemetry.query.query_range`, silently skipped when
       `not telemetry_config.enabled` or on error), resolving project labels through
       `load_project_display_snapshot()` (`decisions:project-labels-never-keys`).
     - Compute KPI summary models (`tightest_now`, `lowest_in_range`, `fastest_burn`,
       `coverage_and_events`) without ever merging percentages across distinct windows.
   - Add `usage_stats: UsageStatsView | None = None` on `StatisticsViewData` and an
     early branch for `view == "usage"` in
     `src/sase/stats/loader.py::load_statistics_view` (ignoring `project_filter`,
     skipping generic run/activity scans on Overview).
   - Add `USAGE_STATS_SCHEMA = "sase.stats.usage"` and `usage_stats_envelope(view)` to
     `src/sase/stats/envelope.py` (`project_filter_applied: false`, missing bucket
     values `null`, no merged multi-window percentage field).
4. **Tests & verification**:
   - Add unit tests in `tests/stats/test_usage_loader.py` and
     `tests/stats/test_envelope.py` (cold start, multi-window `agy`/`claude`/`muse`,
     routing-disabled provider inclusion, `-D` history-only providers, unknown provider
     error, project-filter invariance, `history_days = 0`, Drilldown local activity with
     `ProjectDisplaySnapshot` labels).
   - Update `tests/test_config_schema.py` / usage config tests for `history_days`, run
     `just fix` and `sase tool run check`.

### Phase 4: `usage-renderers-and-cli` (`sase`)

1. **Pure Rich & Markdown Renderers (`src/sase/stats/render/usage_*.py`)**:
   - `usage_charts.py`: `FiraCode`-safe aligned band-chart renderer (`▁▂▃▄▅▆▇█`, 3 rows
     Overview / 8 rows Drilldown with warn/crit dashed rules `┄`, dim `·` gaps, native
     `╵` / `│` X-axis reset ticks, optional active-disable ceiling band `═`, ASCII
     `_.:-=+*#` / `.` / `^` / `x` fallback when `not ctx.unicode`), selecting Rust's
     pre-binned variant (`120`/`60`/`30`/`15`) purely from `ctx.width`. Honors
     `chart_y_axis` (`used_percent` vs `remaining_percent`).
   - `usage_overview.py`: renders the 4 KPI cards (`Tightest Now`, `Low in Range`,
     `Fastest Burn`, `Coverage & Events` — 4-up `>= 100`, 2×2 `76–99`, stacked `< 76`),
     aligned small-multiples trend lanes for the active `UsageGroupBy` lens (honoring
     `overview_default_lens`, inline secondary-window chips on `weekly`, `[disabled]`
     badges), Eligible providers summary table (plus `History only` group when present),
     selection marker (`▸`) for TUI highlight, coverage/cold-start banner, and metric
     legend line. Reuses `provider_style_for`, `provider_emoji_badge`,
     `usage_percent_color`, `usage_neutral_color`, `usage_zero_value_style`, and
     `provider_usage_format_remaining_text` (`<1%` formatting).
   - `usage_drilldown.py`: renders provider status header (plan, active disable
     mode/expiry, freshness, collector health, pace summary, sample evidence), 8-row
     hero chart for focused window, Windows summary table (with focused-window marker
     `▸`), Reset Cycles & Low Incidents forensic ledger (active cycle,
     preceding/low/recovery/latest observations, completed cycles with early exhaustion
     or unused quota), and — when `drilldown_local_activity = include` — the
     side-by-side (`>= 108` cols) or stacked (`< 108` cols)
     `"Local activity on <machine> (correlation, not billing)"` panel.
   - `usage_markdown.py`: GFM tables + fenced aligned trend strips matching the
     Overview/Drilldown/filtered-provider semantics.
   - Export entry points (`render_usage_stats`, `render_usage_stats_markdown`) from
     `src/sase/stats/render/compose.py` and `src/sase/stats/render/__init__.py`.
2. **`sase stats usage` CLI
   (`src/sase/main/{parser_stats,stats_handler,stats_handler_usage}.py`)**:
   - Update `register_stats_parser` in `src/sase/main/parser_stats.py`: change
     `metavar="{project,usage}"`, register `usage` subcommand with alphabetical options
     and short aliases per `cli_rules.md`:
     - `-D` / `--include-disabled`
     - `-f` / `--format {json,markdown,rich}`
     - `-g` / `--group-by {all,session,weekly}`
     - `-h` / `--help` (epilog from `USAGE_REPORT_LEGENDS` plus `jq` examples)
     - `-j` / `--json`
     - `-p` / `--provider PROVIDER` (repeatable, `ValueKind.PROVIDER` completion)
     - `-r` / `--range RANGE`
     - `-w` / `--window WINDOW` (repeatable)
   - Update `src/sase/main/stats_handler.py` to dispatch `"usage"` and update the
     unknown-view message (`Implemented views: project, usage.`).
   - Create `src/sase/main/stats_handler_usage.py`: strictly offline, exit `0` on valid
     report (including cold start), `2` on invalid range / unknown provider (e.g.
     `-p sase`) / conflicting `-f rich -j`, `1` on store/binding failure (`stderr`
     only). Omitted `-p` renders Overview; single `-p` renders Provider Drilldown; 2+
     `-p` renders filtered Overview (or per-provider detail blocks with `-w`).
3. **Tests & verification**:
   - Add `tests/stats/test_render_usage.py` (wide `120`, medium `80`, narrow `56`, ASCII
     fallback, `<1%` vs `0%` vs `100%`, `0% left` dip + reset in one 6h bin, `FiraCode`
     glyph guard asserting zero Braille/`↻`, Markdown output) and expand
     `tests/stats/test_cli.py` (help text, alphabetical options, JSON envelope,
     `-p claude` drilldown, `-p sase` exit `2`, `-f rich -j` exit `2`, cold start exit
     `0`).
   - Run `just fix` (regenerates `docs/reference/cli/stats.md` and
     `src/sase/footprint/catalog.jsonl`) and `sase tool run check`.

### Phase 5: `tui-statistics-usage-and-docs` (`sase`)

1. **Register the 10th Statistics View**:
   - Add `"usage"` to `StatisticsView` and append
     `StatisticsViewSpec("usage", "Usage", ...)` (glyph per `view_glyph`,
     `cli_name="usage"`, groupings `Weekly Windows` / `Session Windows` / `All Windows`,
     search keywords
     `("allowance", "quota", "limits", "windows", "capacity", "subscription", "burn", "depletion", "resets", "remaining")`,
     `USAGE_REPORT_LEGENDS`) to `STATISTICS_VIEW_SPECS` in `src/sase/stats/registry.py`.
   - Re-export `UsageGroupBy`, `USAGE_GROUP_ORDER` in
     `src/sase/ace/tui/modals/statistics_pane_data.py`.
   - Keep `STATISTICS_VIEW_DIGIT_MAP` in
     `src/sase/ace/tui/modals/statistics_view_picker_model.py` strictly `1`–`9` (never
     map `"usage": "0"`).
2. **`StatisticsPane` Usage Integration**:
   - Add `src/sase/ace/tui/modals/statistics_pane_usage.py` (mirroring
     `statistics_pane_projects.py`) and wire it into `StatisticsViewsRenderingMixin`,
     `StatisticsPane`, `StatisticsPanePresentationBase`,
     `StatisticsPaneActionsViewsMixin`, and `StatisticsPaneActionsFootprintMixin`:
     - Hide `#statistics-tiles` on `usage` (render complete Overview/Drilldown inside
       `#statistics-body`).
     - Style `#statistics-scope-project` identically to `perf` (`dim` + `· not applied`)
       and keep `usage` loads invariant to `self._project_filter` while preserving
       `self._project_filter` for other views.
     - Show `Usage · <lens>` in `#statistics-scope-group` on Overview (`g` cycles
       `weekly` → `session` → `all` in-memory, zero reload), and show the active
       drilldown badge (`Backspace Provider <badge> <provider>`) when drilled in.
     - State fields: `_usage_group_by`, `_usage_selected_provider: str | None`,
       `_usage_drilldown_provider: str | None`, `_usage_focused_window: str | None`,
       `_usage_overview_scroll_y: float`.
     - In-memory actions (zero SQLite reload, `< 16 ms` p95 per `tui_perf.md`):
       - `next_row` (`j`/`Down`/`Ctrl+N`) and `prev_row` (`Up`/`Ctrl+P`, plus `k` routed
         on `self._view == "usage"` when `#statistics-custom-range` is unfocused without
         breaking Footprint's `keep_feature: "k"` or custom user rebinds) move selection
         by stable provider ID on Overview or window key on Drilldown.
       - `open_row` (`Enter`) drills into the selected provider (defaulting focused
         window to the window with lowest in-range `Low`, or headline window on ties)
         and triggers off-thread reload when Drilldown needs single-provider correlation
         data (`drilldown_local_activity = include`) or paints immediately from cached
         provider data.
       - `drill_up` (`Backspace`) returns to Overview restoring the selected provider
         and scroll offset.
       - Clicks on provider/window rows select and open the clicked item.
       - `on_resize` repaints `usage` in-memory from Rust's pre-binned variants.
     - Update `_result_paints_view`, `_result_matches_selection`, `_selection_identity`,
       `_current_view_is_empty` (Usage renders its own cold-start/empty state),
       `_hints_text` (Usage Overview & Drilldown hints), and `StatisticsHelpModal` (add
       Usage controls, Usage methodology section, and 10th-view picker guidance).
3. **Tests & Visual PNG Snapshots**:
   - Update 9-view assertions in: `tests/stats/test_registry.py`,
     `tests/ace/tui/test_statistics_scope_header.py`,
     `tests/ace/tui/test_statistics_view_picker_model.py`,
     `tests/ace/tui/test_statistics_view_picker_modal.py`,
     `tests/ace/tui/test_statistics_view_picker_burst.py`,
     `tests/ace/tui/test_statistics_pane_view_navigation.py`,
     `tests/ace/tui/test_statistics_pane_filters.py`,
     `tests/ace/tui/test_statistics_legends_states.py`,
     `tests/ace/tui/test_statistics_help_modal.py`.
   - Add `tests/ace/tui/test_statistics_usage.py` covering `v u Enter`, `[`, `]`,
     `v0`/`0`/`1`–`9` preservation, `j`/`k`/`g`/`Enter`/`Backspace`/resize in-memory
     execution (verifying zero extra loader calls on `j`/`k`/`g`/resize),
     `Project · not applied` invariance, routing-disabled provider badge, and cold-start
     display.
   - Add deterministic visual snapshot tests in
     `tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py`
     (Overview 120×40, Drilldown 120×40, Narrow/cold-start 90×30) with pinned clock,
     timezone, hostname, and fixture data; run `just fix-tui-screenshots` on the
     Statistics/picker visual suites, inspect every created/updated golden, and prove
     host-independence by running `just fix-tui-screenshots --check` twice (once with
     `TZ=UTC`) with zero `unstable` nodes.
4. **Reference Docs & Verification**:
   - Update `docs/reference/providers/usage.md` (history SQLite store,
     `llm_provider.usage_metrics.history_days`, `sase stats usage`,
     `Statistics → Usage`) and `docs/reference/tui/machines-and-tools.md` (10th
     Statistics view `Usage`, picker/keybindings) per `docs_writing.md`.
   - Run `just fix` (regenerates `docs/reference/cli/stats.md`, config reference, and
     `src/sase/footprint/catalog.jsonl`) and `sase tool run check`.

## 5. Acceptance Matrix

| Verification Case                                                                                                                                                                | Required Outcome                                                                                                                                                                                 |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Partial Claude stream updates, late out-of-order multi-window batches, `Unchanged` replays, `Error` probes, and `authoritative_empty` removals                                   | Only winning per-window `merge_window` observations persist; zero stale lows, duplicate timestamps, or fabricated `0%` points; `llm_provider_usage.json` hot path and lock untouched.            |
| Simulated history DB lock timeout, read-only FS, corrupt SQLite, newer `schema_version`, or missing DB (Day-1 cold start)                                                        | Snapshot write and routing disables succeed without retry probes; cold start renders live `Now` values + `"History starts with the next observation"` (`SQLITE_OPEN_READ_ONLY` creates nothing). |
| Multi-window providers (`agy` 4 windows, `claude` weekly + Fable, `muse` hidden `session`) + `0%`, `0.3%` (`<1%`), `100%`, and a `0% left` dip followed by a reset in one 6h bin | Zero summed/merged window percentages; `muse/session` visible; 6h bin preserves the `0% left` / `100% used` cap hit while `Left` shows recovered `% left` and `Low` shows `0%`.                  |
| Routing-disabled provider (`claude` hard-disabled in `llm_provider_disables.json`) and active project filter (`p` set to `sase`)                                                 | `claude` stays visible in Overview with `[disabled]` badge; `Project` chip shows `not applied` and payload is invariant to project filter; `sase stats usage -p sase` exits `2`.                 |
| Picker & TUI navigation (`v0`, `0`, `1`–`9`, `v u Enter`, `[`, `j`/`k`, `g`, `Enter`, `Backspace`, resize `120` → `80` → `56` cols)                                              | `1`–`9` unchanged; empty-picker `0` stays a no-op; `j`/`k`/`g`/resize mutate in-memory without blocking Textual's pump or re-querying SQLite; all chart glyphs native to `FiraCode-Regular`.     |

## 6. Out-of-Scope Follow-Ups

Per `decisions:corpus-before-mechanism` and `docs_writing.md`, the following remain
deferred until real allowance-history corpus evidence justifies them:

- Cross-machine allowance history federation/aggregation.
- Predictive ML burn forecasting or automated alias routing driven by burn pace.
- A dedicated User Guide page for capacity planning with `Statistics → Usage`
  (guide-page candidate after adoption).
