---
tier: epic
title: Average daily commits (commit pace) in the Projects report
goal: '`sase stats project` and the Admin Center Statistics → Projects tab show the
  average number of commits per day over the selected range, backed by a daily sparkline.
  The number can be checked by hand, means the same thing in the CLI, TUI, Markdown,
  and JSON, and stays honest for all-time ranges, young projects, and sub-day ranges.

  '
decisions:
  narrow_table:
    ask: Should /DAY take AGE's place in the 80-column project table so every row
      shows its average?
    choices:
      demote_age: /DAY shows at every table width; at 60–99 columns AGE joins the
        wide-only detail columns
      wide_only: /DAY shows only at 100+ columns; the 80-column table keeps AGE and
        has no per-project average
    default: demote_age
    why: /DAY is range-scoped like the row; age is all-time and the card already shows
      it
    answer: demote_age
phases:
- id: core_pace
  title: Rust core computes a pace block on every Output
  depends_on: []
  size: medium
  description: 'core_pace: in the linked sase-core repo, add ProjectStatsPaceWire
    (effective window, commits_per_day, local-date daily counts) to ProjectStatsOutputWire
    and fill it for every repo, project, and portfolio Output, with invariants and
    tests.'
- id: report_pace
  title: Render pace in the CLI, TUI, Markdown, docs, and goldens
  depends_on:
  - core_pace
  size: medium
  description: 'report_pace: decode the pace block, add a card pace row with a zero-baseline
    sparkline, a /DAY table column, Markdown lines, legends, and docs, then regenerate
    the render goldens and Projects PNG snapshots and move the core pin.'
proposed_by: bbugyi200.athena.1j2
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-02 10:00:16
status: done
bead_id: sase-1we
---

- **PROMPT:** [prompts/202612/stats_project_commit_pace.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/stats_project_commit_pace.md)
- **BEAD:** [sase-1we](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1we/README.md)

# Plan: Average daily commits (commit pace) in the Projects report

## Why this design

The user asked for the average number of commits per day over the selected range,
designed to be intuitive, reliable, and beautiful. A bare number covers less than that
asks for:

- **Reliable** means the number has one definition, computed in one place, that a reader
  can check by hand. Commit counting already happens in the Rust core (`sase-core`
  `project_stats`), which also computes the derived `agent_share`. Under
  `decisions:rust-core-required`, the new metric belongs there too, and Python never
  computes it as a fallback.
- **Intuitive** means the average follows the rules readers already assume ("Last 7
  days" divides by 7). It must also handle the cases where a plain division gives
  nonsense: `-r all` (a start timestamp of `0` would divide by about 20,000 days),
  projects younger than the range, and ranges shorter than one day.
- **Beautiful** means the average appears with its shape: a small daily sparkline and
  the busiest day, set in the card's existing label/sub-row style.

## Metric definition (the contract both phases implement)

For each subject (repo, project, or portfolio) whose Output is measured:

1. **Window start** is the later of the request's `start_ts` and the start of the local
   day (SASE timezone, the request's `timezone`) of the subject's first commit. "First
   commit" is the minimum **committer** timestamp over all of the subject's unique
   history rows, because Output counts commits by committer time. If that local midnight
   falls in a DST gap, use the earliest valid instant on that date. Clamp the start to
   at most `end_ts`.
2. **Window end** is the request's `end_ts`.
3. **`window_days`** is `(window_end_ts - window_start_ts) / 86_400`, so each day is 24
   elapsed hours. This makes every relative preset exact (7d → 7.0, 30d → 30.0, 90d →
   90.0) even across DST changes. A calendar month that contains a DST change comes out
   about 1/24 day off, which is invisible at one decimal place. That trade is
   deliberate, because the relative presets are the defaults.
4. **`commits_per_day`** is `commits / max(window_days, 1.0)`. A window shorter than one
   day never extrapolates upward.
5. **`daily`** holds the Output commits per local calendar date. It runs from the local
   date of the window start through the local date of `window_end_ts - 1`, inclusive,
   with zero-filled gaps. `first_day` is the `YYYY-MM-DD` local date of `daily[0]`. An
   empty window (no history, or history that starts after the range ends) gives
   `daily = []`, `window_days = 0.0`, and `commits_per_day = 0.0`.
6. **Invariant:** `sum(daily) == commits`. Every in-range row has a committer time at or
   after the first commit's local midnight, so it always falls inside `daily`.

A worked example from the render fixtures: 412 commits over "Last 7 days" gives
`window_days = 7.0` and **58.9 commits/day**. `daily` has 8 entries (Oct 09 through Oct
16, matching the panel subtitle "Oct 09 – Oct 16"), and the two edge days are partial.

Pace is null exactly when Output is unavailable (`commits` is null). A measured empty
history is a zero, not a dash, which keeps the report's rule that a dash means
"unmeasured".

## Presentation (what the user sees)

The per-day surfaces appear only when the **query range is longer than 25 hours**, so
that a DST-lengthened single day still counts as one day. For `today`, `24h`, and a
single date, the average equals the commit count, and repeating it would only add noise.

**Card**: a new `pace` sub-row goes directly under OUTPUT, in the same dim-accent
lowercase label style as `by repo` and `by lang`:

```
│ OUTPUT   412 commits · 99% by agents · 61 plans committed (14 epic · 47 tale)       │
│ pace     58.9 commits/day  ▃▅▁▆▇█▆▅  peak 97 on Oct 14                              │
│ by repo  sase                                 380 ████████████████████████ 92%      │
```

- The number is bold, followed by ` commits/day`.
- The sparkline uses a **zero baseline**. A quiet day draws `▁` and any nonzero day
  draws at least `▂`. The level index is `ceil(value / max * 7)` into `▁▂▃▄▅▆▇█`, where
  index 0 means zero. Activity therefore reads correctly even without color. Cells use
  the card's accent (the project accent for one project, `STATS_ACCENT` for a
  portfolio). The ASCII fallback ramp is `_.:-=+*#`, with `_` for a quiet day.
- **Cell cap** depends on `ctx.width`: 32 at 100+ columns, 24 at 80+, 16 at 60+, and 12
  below that. **Binning** uses the first calendar unit whose bin count fits the cap:
  day, then ISO week (Monday start), then month, quarter, and year. Each cell shows the
  **average commits per day** over the bin's days inside the window, so partial edge
  bins are not penalized and the row keeps one unit. When the unit is not a day, its
  adjective (`weekly`, `monthly`, `quarterly`, `yearly`) comes before the peak.
- `peak N on Mon DD` always reports the busiest single day from the raw `daily`. Ties go
  to the most recent date. The year is added when it differs from the range end's year.
- When the window was clamped (`pace.window_start_ts > query.range.start_ts`, with a
  non-empty `daily`), the row appends `· since first commit Mon DD`.
- Zero commits in range shows a dim `0 commits/day` with no sparkline and no peak. A
  missing pace (older core, or Output unavailable) omits the row.

Examples:

```
pace     6.2 commits/day  ▃▅█▆▇  peak 11 on Oct 14 · since first commit Oct 12
pace     41.3 commits/day  ▂▃▅▆▇█▇▆▅▆  weekly · peak 131 on Jul 03
```

**Project table (Rich)**: a `/DAY` column goes immediately right of `COMMITS`, so the
header reads `COMMITS /DAY`. The total row uses the portfolio pace. Each project uses
its own window, so per-project values need not sum to the total, just like `AGENT`.

> [!decision] narrow_table = demote_age At 60–99 columns, AGE moves into the
> `show_detail_columns` set (100+ columns) whenever `/DAY` is visible, so the 80-column
> table keeps its width. AGE comes back when `/DAY` is hidden (ranges of a day or less).
> The one-project card's lifetime line still shows age.

> [!decision] narrow_table = wide_only `/DAY` is added only when
> `ctx.show_detail_columns` is true. The 80-column layout stays byte-identical, and the
> card's pace row is the only per-day surface at that width.

```
PROJECT                     COMMITS   /DAY   AGENT   PLANS   CODE LINES   TESTS    AGE   RUNS   SUCCESS   LAST COMMIT
■ sase                          412   58.9     99%      61    3,137,590     46%   8 mo    233       81%     4 min ago
■ bob-cli                        89   12.7     98%      16      349,231     38%   5 mo    170       88%       1 h ago

total                           501   71.6     99%      77    3,476,821     45%   8 mo    403       84%     4 min ago
```

- **Stacked cards (<60 columns)**: `412 commits (58.9/day) · 61 plans · 233 runs`.
- **Number format** (`format_per_day`): a dash for null, `0` for zero, `<0.1` for
  nonzero values below 0.05, one decimal below 100 (`58.9`, `7.0`), and a whole number
  with thousands separators at 100 or more (`142`, `1,204`).
- **Markdown**: the card gains
  `**PACE** 58.9 commits/day · peak 97 on Oct 14 · \`▃▅▁▆▇█▆▅\``, with the sparkline capped at 32 cells and following `ctx.unicode`. The `##
  By project`table gains a`Per day`column after`Commits`, including the total row.
- **Legends** (`PROJECT_REPORT_LEGENDS` in `src/sase/stats/registry.py`, which feeds
  both `sase stats project -h` and the TUI help modal through `VIEW_LEGENDS`):
  - `Per day`: commits ÷ days in range (24 h days); starts at the first commit's day
    when history begins later; never divides by less than one day
  - `Pace`: commits per calendar day in the SASE timezone; weekly/monthly cells average
    their days; peak = busiest single day

  The compact footer legend (Rich `_COMPACT_LEGEND_TERMS` and the Markdown
  `_legend_lines`) adds `Per day` only when the per-day surfaces are visible.

- **JSON**: no envelope change is needed because `project_stats_envelope` passes `data`
  through as-is. The new paths are `.data.projects[].output.pace`,
  `.data.portfolio.output.pace`, and `.data.projects[].repos[].output.pace`. The change
  is additive, so `metric_policy_version` stays at 1.
- **TUI**: the Projects tab already renders through `render_project_stats` with a
  body-width `RenderContext` (`statistics_pane_projects.py`), so the card row, column,
  and width ladder appear with no Textual changes. `merge_project_code_stats` keeps the
  primary Output, which includes pace, so a Code facet merged in later cannot drop it.

## Phase `core_pace`: Rust core computes a pace block on every Output

Open the linked core repo with `sase repo open sase-core` and work only in the printed
path. Read its `AGENTS.md` first. Phase details:

- **Wire** (`crates/sase_core/src/project_stats/wire/response.rs`): add
  `ProjectStatsPaceWire { window_start_ts: i64, window_end_ts: i64, window_days: f64, commits_per_day: f64, first_day: String, daily: Vec<u64> }`
  (`Debug, Clone, Default, PartialEq, Serialize, Deserialize`), with doc comments that
  state the definition above. Add
  `#[serde(default)] pub pace: Option<ProjectStatsPaceWire>` to
  `ProjectStatsOutputWire`. Re-export the new type through `wire.rs` and the
  `project_stats/mod.rs` facade, which holds only `mod` and `pub use` lines. Do not add
  it to the crate-root `pub use` list.
- **Computation**: add a new `crates/sase_core/src/project_stats/pace.rs` with
  `pub(crate) fn pace(history: &[&HistoryRow], in_range: &[&HistoryRow], start_ts: i64, end_ts: i64, timezone: &str) -> ProjectStatsPaceWire`,
  implementing steps 1–5 of the metric definition. Use `chrono_tz` as `aggregate.rs`
  does. A local-date helper for committer timestamps can share `local_author_date`'s
  approach. Keep the file well under 1,500 lines.
- **Wiring**: set `output.pace = Some(pace(...))` right after each
  `output_from_attributions` call, so all three subject levels carry it:
  - `output.rs` `measure_repo`, using the repo's `rows` and `in_range`
  - `output.rs` `project_from_code_rows`, using `unique_code` and `in_range`
  - `query.rs` `portfolio_from_rows`, using `unique` and `in_range`

  The single-code-repo `sole_code` shortcut reuses the repo Output, so its pace is
  already correct. `unavailable_output` keeps `pace: None`. Update the existing
  `ProjectStatsOutputWire { .. }` literals (`aggregate.rs`, `tests.rs`) for the new
  field.

- **Invariants**: extend `check_output_invariants`. Pace must be `None` when `commits`
  is `None`. When present: `sum(daily) == commits`, `window_start_ts <= window_end_ts`,
  `window_days >= 0`, `commits_per_day` equals `commits / max(window_days, 1)` within
  `1e-9`, and `daily` is empty exactly when the window is empty.
- **Versions**: do not bump `PROJECT_STATS_ENGINE_VERSION`,
  `PROJECT_STATS_METRIC_POLICY_VERSION`, or the wire schema version. The field is
  additive, it is computed per query from cached rows, and the history cache key would
  otherwise be invalidated for no reason.
- **Tests** go in `pace_tests.rs` beside the code, registered as `#[cfg(test)]` in
  `mod.rs`, plus end-to-end cases in the existing query tests:
  - A 7-day range on a project older than the range gives `window_days == 7.0`, 8 daily
    buckets, a zero-filled quiet day, and `sum == commits`.
  - Clamping: the first commit after the range start puts the window start at that
    date's local midnight (`America/New_York`), and `commits_per_day` uses the clamped
    days.
  - An all-time range (`start_ts = 0`) starts at the first commit's day, not 1970.
  - A sub-day window gives `commits_per_day == commits` (the one-day floor).
  - History that begins after the range ends gives an empty window, `daily = []`, and
    `0.0`.
  - An empty repository gives a measured zero pace, not `None`.
  - Rows whose committer time lands on a different local date than their author time are
    bucketed by committer date.
  - A multi-repo project with a commit shared across repos counts it once in `daily`.
  - The portfolio of two projects anchors to the earliest first commit.
  - Unavailable Output has `pace == None`.
  - Serde: a pre-pace Output JSON payload (no `pace` key) still deserializes.
- **Binding**: extend the existing round-trip test in
  `crates/sase_core_py/src/project_stats/tests.rs` to assert that the returned dict
  carries `output.pace` with `commits_per_day`, `window_days`, `first_day`, and `daily`.
  No new binding is needed.
- **Verify** with `sase tool run check` from the sase-core checkout. Never run bare
  `cargo`. Use a Conventional Commit subject such as
  `feat(project-stats): report commit pace per output`. Do not edit versions or
  changelogs.

## Phase `report_pace`: Render pace in the CLI, TUI, Markdown, docs, and goldens

Do this work in the sase repo. Before you start, open sase-core with
`sase repo open sase-core` and confirm that the `core_pace` commit is in its history, so
that the workspace venv builds `sase_core_rs` with pace (`just install-venv` rebuilds
from that checkout). If `sase-core-revision.txt` does not already contain that commit,
run `just ratchet-core-revision`. CI builds the core from that pin, and the real-binding
test below needs it. Read the `tui`, `tui_screenshot`, `docs_writing`, and
`lint_and_test` memory notes with your `/sase_memory_read` skill before you touch the
matching areas.

- **Model** (`src/sase/stats/project/models.py`): add a frozen, slotted
  `_ProjectStatsPace` with the wire's fields (`daily: tuple[int, ...] = ()`) and
  `pace: _ProjectStatsPace | None = None` on `_ProjectStatsOutput`. The existing
  `_decode` in `view.py` already handles nested dataclasses, tuples, and keys missing
  from older cores. Confirm this with a test.
- **Presentation module**: add a new `src/sase/stats/render/pace.py` that holds all pace
  presentation logic, with no Rich imports beyond `Text`:
  - `PACE_MIN_RANGE_SECONDS = 25 * 3600` and `pace_visible(view)`
  - `format_per_day(value)` and `per_day_cell(output)`
  - `pace_bins(pace, max_cells)`, which returns the unit and per-cell averages using the
    day → ISO week → month → quarter → year ladder
  - `peak_day(pace)`, with ties going to the most recent date
  - `render_pace_line(view, subject, ctx) -> Text | None` for the card
  - `pace_markdown_line(view, subject, ctx) -> str | None`

  Add the zero-baseline `commit_sparkline(values, *, style, ascii_fallback) -> Text` to
  `src/sase/stats/render/primitives.py`. Do not reuse
  `telemetry.render.sparkline_glyphs`: it scales min→max, so a quiet day would look like
  the slowest active day.

- **Card** (`src/sase/stats/render/card.py`): insert the pace row directly after the
  OUTPUT row for both the one-project and portfolio cards, labeled with
  `Text("pace", style=f"dim {accent}")`.
- **Tables** (`src/sase/stats/render/tables.py`): add the `/DAY` column after `COMMITS`
  in `render_project_table`, `_project_row`, and `_project_total_row`, applying the
  `narrow_table` decision. Add `(N/day)` to `_stacked_projects`. Pace does not affect
  the repo, model, and patch groupings.
- **Markdown**: add the `**PACE**` line in `markdown_card.py` after OUTPUT, the
  `Per day` column in `markdown_project.py`, and the conditional `Per day` term in
  `markdown.py`'s `_legend_lines`.
- **Legends**: add the `Per day` and `Pace` entries to `PROJECT_REPORT_LEGENDS` after
  `Commits`/`Agent share`, and the conditional compact term in `legend.py`.
- **CLI help** (`src/sase/main/parser_stats.py` `_project_epilog`): add the example
  `sase stats project -p sase -r 30d -j | jq '.data.projects[0].output.pace | {commits_per_day, window_days}'`.
  No new flags are needed.
- **Docs**: in `docs/reference/cli/stats.md`, under `sase stats project`, add a short
  pace subsection covering the definition (24-hour days, first-commit clamp, one-day
  floor, ranges of a day or less hide it), the sparkline encoding and binning, and the
  JSON path. Follow `docs_writing.md`.
- **Fixtures and goldens**:
  - Give `tests/stats/_project_render_base.py`'s `output()` builder a `pace` block. Its
    daily data must sum to the commits: for the 412-commit sase fixture, use
    `[18, 52, 0, 61, 70, 97, 66, 48]` from `first_day` `2026-10-09`; give bob-cli and
    the portfolio consistent blocks.
  - Add views for a clamped young project, a long range that forces weekly or monthly
    binning, a zero-commit range, a ≤1-day range (no pace surfaces), and a pace-less
    payload from an older core (row omitted, `/DAY` dashes).
  - Add unit tests for `format_per_day`, the binning ladder at each width cap, peak
    ties, the visibility threshold boundary (exactly 25 h is hidden), and the ASCII
    ramp.
  - Regenerate the render goldens with `SASE_UPDATE_PROJECT_RENDER_GOLDENS=1` on
    `tests/stats/test_render_project.py` and review every diff by eye. The only changes
    should be the pace row, the column, and the legend; no unrelated reflow.
- **Real binding**: in `tests/stats/test_project_binding.py`, assert that the decoded
  view's project Output has a pace whose `daily` sums to its commits.
- **TUI snapshots**: the Projects PNG tests in
  `tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_projects.py`
  reuse these fixtures. Regenerate them with targeted
  `just fix-tui-screenshots -- <selectors>`, and inspect the default, single, and narrow
  captures to confirm that the pace row and `/DAY` render cleanly at the pane's real
  widths.
- **Verify** with `sase tool run check`, following `decisions:check-full-is-explicit`
  (no `just check-full`). Then run `sase stats project -r 30d`,
  `sase stats project -p sase -r all`, `sase stats project -r today` (no pace surfaces),
  and `-f markdown` against the live core. Confirm one hand-computed average.

## Out of scope

- Per-day values in the repo, language, model, and patch groupings. The JSON carries
  repo pace for scripts, and a later view can surface it.
- Run pace (runs per day), plans per day, and weekday or hour-of-day heatmaps.
- New CLI flags. Pace is always on when the range spans more than a day.
