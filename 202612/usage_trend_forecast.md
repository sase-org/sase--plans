---
tier: epic
title: Usage Trend charts that show what is left and whether it lasts
goal:
  "`sase stats usage` and Admin Center → Statistics → Usage draw each allowance as a
  wide chart of what is left over time, continued as a forecast to its next reset, and
  no chart is ever cropped at any supported width."
decisions:
  chart_level:
    ask: Should the charts draw the allowance as % left or % used?
    choices:
      left: Matches every number beside the chart, and running out falls to the floor
      used:
        Keeps today's direction, and the tallest shape is the plan closest to its limit
    default: left
    why: The labels, lows, and verdicts all already say "left"
    answer: left
  cards_below:
    ask: Should the four summary cards move below the charts?
    default: true
    why: About three full charts then fit at 120x40 before scrolling, up from under two
    answer: true
  burn_strip:
    ask: Should the Drilldown also get a "when did I burn it?" strip?
    default: true
    why: It answers a question the main chart cannot, and it lands last
    answer: true
  rename_trend:
    ask: Should the "Trend" column get a new name?
    default: false
    why: The name still fits a chart of past and forecast
    answer: false
  threshold_colors:
    ask: Should the warning thresholds also color the chart fill?
    default: false
    why: Red then keeps one meaning, which is empty or running out
    answer: false
phases:
  - id: false-reset
    title: Ignore readings the provider takes back
    depends_on: []
    size: medium
    description:
      "false-reset: in sase-core, drop short-lived readings whose reset time moves
      forward and then returns, so they no longer count as resets or burn (fixes
      sase-23c)."
  - id: overview
    title: Forecast charts in the Overview
    depends_on: []
    size: medium
    description:
      "overview: build the shared time axis and allowance chart, and rebuild the
      Overview table around them for the CLI and the Admin Center."
  - id: drilldown
    title: Large forecast chart and period bars in the Drilldown
    depends_on:
      - overview
    size: medium
    description:
      "drilldown: replace the hero chart with the large forecast chart, turn the reset
      ledger into period bars, and fix the Samples column."
  - id: report
    title: Markdown report, shared window selection, and docs
    depends_on:
      - drilldown
    size: small
    description:
      "report: switch the Markdown report to the chosen level, share one window
      selection helper across renderers, and update the reference docs."
  - id: burn-bins
    title: Burn per time bucket in the core
    depends_on:
      - false-reset
    size: medium
    description:
      "burn-bins: in sase-core, add burn per bucket to the usage bins so that the
      buckets add up to the range total."
  - id: burn-strip
    title: Burn strip in the Drilldown
    depends_on:
      - report
      - burn-bins
    size: small
    description:
      "burn-strip: move sase's core pin past the new field and draw burn per column
      under the Drilldown chart."
proposed_by: bbugyi200.athena.research.sase-23k.plan
proposed_with: claude/opus
parent_bead: sase-23k
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 20:34:56
status: wip
---

- **PROMPT:**
  [prompts/202612/usage_trend_forecast.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/usage_trend_forecast.md)

# Plan: Usage Trend charts that show what is left and whether it lasts

## Context

This plan implements the report
`research:202612/usage_trend_forecast_lanes/usage_trend_forecast_lanes__final.md` for
bead `sase-23k`. Its mock-ups sit beside it. **Look at them before any drawing work**:
open `sase--research` with `/sase_repo`, then view these files in
`202612/usage_trend_forecast_lanes/`:

- `usage_trend_forecast_lanes__final_overview_7d.png`
- `usage_trend_forecast_lanes__final_overview_24h.png`
- `usage_trend_forecast_lanes__final_drilldown.png`
- `usage_trend_forecast_lanes__final_percent_used.png`

### What is wrong today

I confirmed these in the code and on live data:

- **The chart hides the newest data.** `usage_overview.py` guesses a chart width
  (`_overview_trend_budget`), and the table then crops the cell. At 102 columns, the
  Admin Center's width in a 120-column terminal, 17 of 42 columns are visible.
- **Three heights only**, so every value from 1% to 33% looks the same.
- **Being empty and being reset draw the same red tick.** One Claude reset looks like
  nine.
- **No dates, no reset time, no forecast**, although the core already sends the last two
  in `window.burn.outlook`.

`test_overview_trend_does_not_crop_latest_buckets` misses the crop because it checks the
chart before the table squeezes it.

### Where this plan departs from the report

I ran the report's rules on live data in a throwaway prototype. It reproduced the 7-day
mock-up at 48 chart columns and exposed three gaps. The rules below already include the
fixes.

| Report                                                                        | What the live data shows                                                                                         | Rule in this plan                                                         |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Drawing a reset only where the level recovers "already hides agy's false one" | The core's reset cycle for that reading starts at 0% used, so the level does recover and the line is still drawn | The `false-reset` phase corrects the cycles at the source                 |
| Missing samples are dots                                                      | In `-r 1h` the buckets are 5 minutes and some providers are polled less often, so healthy charts get holes       | Holes of 15 minutes or less hold the last level                           |
| Forecast shows the lowest value in each column                                | The last column before empty rounds to blank, which leaves a gap before the hatching                             | Forecast columns use their midpoint and never drop below the shortest bar |

The report builds the core burn field only after everything else ships. Here `burn-bins`
may run earlier because nothing visible depends on it. The strip itself still lands
last.

## Shared design

Every phase follows these rules.

### Marks

| Mark                                          | Unicode | ASCII | Meaning                                           |
| --------------------------------------------- | ------- | ----- | ------------------------------------------------- |
| Solid fill, provider color                    | `▁`–`█` | `#`   | What was left                                     |
| Solid fill, darker green, amber, or red       | `▁`–`█` | `+`   | Forecast, in the color of the `Burn rate` verdict |
| Red hatching, full height                     | `░`     | `x`   | Empty: locked out                                 |
| Dashed line, full height                      | `┊`     | `:`   | A reset, past or upcoming                         |
| Bright line in the blank cells above the fill | `│`     | `\|`  | Now                                               |
| Dot on the floor                              | `·`     | `.`   | Missing samples                                   |
| Blank                                         |         |       | Before the first sample, or nothing is forecast   |

- **Heights.** Each chart row has eight levels, so four rows give 32. Round to the
  nearest level. Anything above zero gets at least `▁`.
- **The cap.** Draw a dim `▔` in blank top-row cells, as in the mock-up, so that a full
  allowance has a visible ceiling. Leave it out in ASCII.
- **Colors are fixed, not `dim`.** The palette's dim tint relies on the terminal and is
  not darker by itself. Use three forecast constants near the mock-up's muted green,
  amber, and red. For idle windows, darken the provider color with a new helper in
  `src/sase/integrations/provider_palette.py` that reuses its `_blend`.
- **"Now", axis text, and rules use the default foreground**, never a literal white, so
  they stay visible on light themes.
- **Without color** (`ctx.color` is false), draw full forecast cells as `▒` so that the
  forecast still differs from the past.
- Stay FiraCode-safe: no Braille and no `↻`. The existing test helper enforces this.

### Time axis

One axis serves the whole page.

- **Past start:** the later of the range start and the earliest `first_observed_at`
  among the shown windows.
- **Future end:** the latest `reset_ts` or `projected_exhaustion_ts` among the shown
  windows that falls within one range length after now. If there is none, the axis ends
  at now. For the all-time range, use the retained span as the range length.
- **Past ranges:** a page is live only when some shown window has a `burn.outlook`. The
  core omits the outlook for a range that ended in the past. Such a page has no future
  and no "now" line.
- **Columns:** all columns cover the same length of time, and a column edge falls
  exactly on now. Pick the smallest column length whose whole past columns plus whole
  future columns fit the width.
- **Labels:** two lines above the charts, dates and then a rule with ticks. Ticks fall
  on local calendar boundaries in `ctx.timezone` (hours, days, weeks, or months) and
  stay correct across a DST change. Pick the densest step whose labels keep two spaces
  between them. `now` is bold and wins any collision.

### What each column shows

Read `window["bins"]`, the full-resolution buckets. Ignore `bin_variants`.

Past columns, first match wins:

1. **Reset line:** a real reset falls in this column. A reset is real when a cycle in
   `cycles` starts at least 1 point below where the previous cycle ended. This hides the
   sliding resets of idle 5-hour windows, which go from 0% to 0%.
2. **The column just before now:** the live `current` reading, unless `reset_passed`.
3. **Hatching:** any overlapping bucket is exhausted or peaks at 100% used.
4. **Level:** the lowest value left in any overlapping bucket, so a short lockout never
   disappears.
5. **No samples:** blank before the window's first sample. After it, hold the last level
   across a hole of 15 minutes or less, and draw a dot for anything longer.

If a window has more than one real reset per eight past columns, draw none of its past
reset lines and print a count such as `23 resets` instead.

Future columns come only from the core's outlook:

| Outlook state     | Drawing                                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------------------- |
| `runs_out`        | A straight line from the live reading to zero at `projected_exhaustion_ts`, then hatching until `reset_ts` |
| `lasts`           | A straight line from the live reading to `100 - projected_used_at_reset` at `reset_ts`                     |
| `used_up`         | Hatching until `reset_ts`                                                                                  |
| `idle`, `unknown` | Blank until `reset_ts`                                                                                     |

The column containing `reset_ts` is always the reset line, and everything after it is
blank. If `reset_ts` is unknown, stop at the last thing the core projected. Never
compute a rate or a projection in Python (`decisions:rust-core-required`); joining two
points from the core is presentation.

> [!decision] chart_level = used Heights show the share used, and the forecast climbs
> toward the ceiling. Past columns use the highest value instead of the lowest.
> Hatching, reset lines, and all numbers beside the charts stay the same. Every caption,
> legend, and doc sentence says `% used`. Leave out the Drilldown's safe-pace line. See
> the fourth mock-up.

> [!decision] threshold_colors Color a past fill amber at `view.warn_percent` used and
> red at `view.critical_percent` used, in the solid tone. The darker forecast tones stay
> as they are.

## Phase `false-reset`: ignore readings the provider takes back

**Repo:** `sase-core`, in `crates/sase_core/src/provider_usage/history/`. Open it with
`/sase_repo` and read its `AGENTS.md`. Read bead `sase-23c` for the full report.

The agy collector sometimes records one reading of 0% used with a reset seven days out.
The next probe returns to the real level and reset time:

| Time (EST)     | Used  | Resets at   |
| -------------- | ----- | ----------- |
| 12-21 12:00:45 | 87.4% | 12-24 08:32 |
| 12-21 12:02:52 | 0.0%  | 12-28 12:02 |
| 12-21 12:08:11 | 88.0% | 12-24 08:32 |

A real reset never gives back its new reset time. In the 4.4 days retained on athena,
this rule matches only that one reading.

1. **Add one pure helper** that takes samples in time order and removes retracted
   readings. A run of readings is retracted when all of these hold:
   - The run's `resets_at` is later than the previous reading's by more than
     `RESET_TOLERANCE_SECONDS`.
   - The run's usage is below the previous reading's.
   - Within one hour, a later reading returns to the previous `resets_at`, within the
     same tolerance, and that reset time has not passed yet.
2. **Apply it when reading.** That corrects stored history without a migration. Cover
   every raw load in `query.rs`: the range, the prior samples, and the reconstructed
   cycles. A retracted run may straddle the range start or end, so load enough neighbors
   to recognize it.
3. **Repair stored cycles and events when reading.** The writer has already split the
   cycle at the bad reading. Merge a cycle with the one before it when the earlier one
   ended as `scheduled` and both have the same `expected_reset_ts` within tolerance.
   Drop the `reset_scheduled` and `spike_anomaly` events that the bad reading caused.
4. **Apply it in `compaction.rs`** before folding raw samples into hourly rollups, which
   would otherwise make the error permanent.
5. Leave the writer and the live snapshot alone. The newest reading cannot be judged
   until the next one arrives. Say so in a comment.

**Tests:** the table above; a multi-reading run; a run straddling each range edge; a
real early reset (Codex, 54% to 0% with a new reset time that stays); an early reset
that keeps its reset time; sliding resets at 0%; and compaction. Assert `burned_pp`,
`reset_count`, cycles, events, and rates.

**Done when** `sase tool run check` passes in `sase-core`. The commit is a `fix`. Do not
close `sase-23c`; the land agent does that.

## Phase `overview`: forecast charts in the Overview

**Repo:** `sase`, in `src/sase/stats/render/`. Read `sase/memory/ace.md`, `tui.md`, and
its two children through `/sase_memory_read` first.

1. **Add `usage_timeline.py`**, a pure model with no Rich output: the time axis, and one
   typed value per column (level, forecast, empty, reset, gap, or blank).
2. **Add the drawing functions to `usage_charts.py`:** the axis, and the chart for a
   given width and number of rows. The output is always exactly that size. The next
   phase reuses them at 10 rows, so take the row count as an argument.
3. **Rebuild the table in `usage_overview.py`** without box borders, as in the mock-up:

   | Column      | Content                                                                             | Width                                                                                    |
   | ----------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
   | `Allowance` | Provider with badge, marker, and `[disabled]`; window name; `resets Sat 19:00 · 4d` | Natural width, between 20 and a quarter of the page (at least 20); long names end in `…` |
   | `Trend`     | Axis, then a four-row chart per window                                              | Everything that remains                                                                  |
   | `Left`      | `53% left`, with a dim `low 0%` under it and any reset count under that             | Widest cell                                                                              |
   | `Burn rate` | `burn_cell`, unchanged                                                              | Widest cell                                                                              |
   - Measure the other columns first, give every column an explicit width, and draw the
     chart to exactly the remainder. Never crop a chart. Delete
     `_overview_trend_budget`.
   - Each row is five lines: four chart rows, plus one line that separates the charts.
     Low secondary windows use that fifth line instead of a table row of their own. When
     they do not all fit, end with `+2 more`.
   - At 102 columns the chart should get about 48 columns.

4. **Put the legend in the `Trend` header** when it fits (48 columns). Otherwise put it
   in the footer. Shorten the footer so that it repeats nothing the header says.
5. **Below 76 columns, stack each window:** one heading line, one line with the level,
   low, and verdict, the full-width chart, and then `burn_rates_line`.
6. **Order the page:** title, coverage line, charts, summary cards, footer.
7. **Handle no history.** With no samples at all, replace the axis and charts with one
   dim line saying that the chart starts with the next reading. Keep the live numbers.
   When only one window lacks history, draw its live reading and its reset line.
8. **Expose the forecast color from `usage_burn.py`,** so that the chart and the verdict
   can never disagree.
9. **Keep clicks working.** Every line of a row, charts included, carries the
   `usage_provider` metadata. `j`, `k`, `Enter`, and scroll restore stay the same.
10. **Update the wording** in `USAGE_REPORT_LEGENDS` (`src/sase/stats/registry.py`) and
    in `_statistics_help_modal_methodology.py`, which still says "peak % used".

The Drilldown keeps `usage_band_chart` until the next phase.

> [!decision] cards_below = no Keep the summary cards directly under the coverage line.

> [!decision] rename_trend Name the column `Allowance over time`, and use that name in
> the legends and docs.

**Tests**, in `tests/stats/`:

- Add realistic fixtures with 84 to 120 buckets, built from the real wire shape. The
  current ones have four buckets and mark the active cycle with an `active` key that the
  core does not send; the core uses `reset_kind: "active"`.
- Print the final page at every width from 56 to 262. Every chart must be complete and
  include the column before now. This replaces
  `test_overview_trend_does_not_crop_latest_buckets`. Keep the sweep to a few seconds,
  or split it so that it can run in parallel.
- Cover each state once: empty, reset, idle 0%-to-0% resets, short hole, long gap, no
  reset time, idle, used up, past range, 5-hour window with crowded resets, no history,
  one window without history, no color, and ASCII.
- Cover axis labels across a DST change and for ranges of 1h, 24h, 7d, 30d, and 90d.
- Click a chart cell, not only a name, and check that it opens that provider.

**Done when** `sase tool run check` passes, the Usage goldens are refreshed with
`just fix-tui-screenshots -- <selectors>` and inspected, and both a live
`sase stats usage` and a `sase screenshot` of the Admin Center match the 7-day mock-up
in layout. The help golden may already be stale (`sase-23d`), so check which of its
changes are yours.

## Phase `drilldown`: large forecast chart and period bars

**Repo:** `sase`, in `src/sase/stats/render/usage_drilldown.py`.

1. **Order the page:** header, chart, Windows table, periods, local activity. The chart
   is mostly below the fold today.
2. **"Will it last?"** Draw the shared chart at 10 rows with a `100% / 50% / 0%` gutter
   and the axis below it.
   - Label it directly: `now 53% left`, `empty Fri 00:25`, `reset Sat 19:00`. Labels sit
     in blank cells or over hatching. They never cover a level, a reset line, or each
     other. Drop a label that does not fit; the header already states all three.
   - When the outlook is `runs_out`, draw the safe pace as a thin line from the live
     level to zero at the reset, in blank cells only. When the allowance lasts, the line
     would be hidden inside the forecast, so leave it out.
3. **"Do I waste it or run out?"** Replace the reset ledger with a `Periods` table from
   `cycles`, newest first: the dates, a bar of the share used, the unused share, and how
   it ended (`active`, `ran out`, `reset`, or `reset early`).
   - Leave out periods with nothing used. List at most eight, then one line such as
     `+14 older or unused periods`.
   - Read the active period from `reset_kind`.
   - Keep the lowest reading as one line under the table, taken from `low_neighbours`.
4. **Fix `Samples`.** It prints `sampled_bins`; print `sample_count`.
5. **Delete `usage_band_chart`** and any helper only it used.

Window focus, `j`/`k`, and the `usage_window` click metadata stay the same.

**Tests:** the chart and labels at 56, 80, 102, 120, and 200 columns; label collisions;
each period ending; many unused 5-hour periods; and the `Samples` value. Refresh and
inspect the Drilldown golden.

**Done when** `sase tool run check` passes and a live screenshot matches the Drilldown
mock-up, except for the burn strip.

## Phase `report`: Markdown, shared selection, and docs

**Repo:** `sase`.

1. **Share one selection helper.** `usage_overview.py`, `usage_drilldown.py`, and
   `usage_markdown.py` each choose windows on their own, and Markdown shows one session
   window per provider where the terminal shows them all. Move the terminal's rules into
   one module that all three use.
2. **Switch `usage_sparkline` to the chosen level** and update the Markdown captions and
   legend. Drawn as % left, an empty bucket must stay visible, so print `░` for it. The
   fenced strips show the past only; the table already states the outlook.
3. **Remove leftovers:** `bin_variants` helpers that nothing uses and any remaining
   "peak % used" wording. JSON output must not change in this phase.
4. **Update the docs**, following the project's docs-writing rules (read them through
   `/sase_memory_read`):
   - `docs/reference/providers/usage.md`: a short section on how to read the chart,
     covering the marks, the axis, what is forecast, and what is not.
   - `docs/reference/tui/machines-and-tools.md`: the Usage paragraph, which describes
     the old charts, card order, and ledger.

**Done when** `sase tool run check` passes and live Markdown output for the weekly and
session groups lists the same windows as the terminal.

## Phase `burn-bins`: burn per time bucket in the core

**Repo:** `sase-core`, in `crates/sase_core/src/provider_usage/history/`.

Add `burned_percent: f64` to `UsageStatsBinWire`. It is the burn that landed in that
bucket, under the same rules as `burned_pp`.

- Derive it from the existing `cumulative_burn` points and per-hour rollup burn. Do not
  add a second set of burn rules. Assign each rise to the bucket of the later reading.
- Apply the existing correction for a refill that happened before the range began.
- `coarsen_bins` adds the values up.
- **Invariant:** for every window, the buckets of the canonical grid and of every
  variant add up to `range_stats.burned_pp`, within floating-point tolerance.

**Tests:** the invariant for raw samples only, rollups only, a mix, several series in
one window, a reset on a bucket edge, a refill before the range, and a retracted
reading. Also update the `sase_core_py` binding fixtures.

The wire types reject unknown fields, so this is a breaking change. Use
`feat(provider-usage)!:`, as commit `15db61c1` did.

**Done when** `sase tool run check` passes in `sase-core`.

> [!decision] burn_strip = no Change nothing in this phase. Finish with a
> `NO_COMMIT_REASON` that cites this decision.

## Phase `burn-strip`: burn strip in the Drilldown

**Repo:** `sase`.

1. Run `just ratchet-core-revision` so that `sase-core-revision.txt` includes the
   `burn-bins` commit.
2. Draw a three-row strip under the Drilldown chart on the same columns: the burn in
   each past column, in the provider color, with its own scale and the caption
   `burned per column`. Leave one blank row above it, which the mock-up lacks.
3. Split a bucket's burn across the columns it overlaps in proportion to time, so that
   the columns add up to the range's `Burned` value. Draw any burn above zero as at
   least `▁`.
4. Draw no strip when the field is missing or nothing was burned.
5. Add one sentence to `docs/reference/providers/usage.md`.

**Tests:** the columns add up to `Burned` with more and with fewer columns than buckets;
missing field; zero burn. Refresh and inspect the Drilldown golden.

**Done when** `sase tool run check` passes and a live screenshot matches the Drilldown
mock-up.

> [!decision] burn_strip = no Change nothing in this phase. Finish with a
> `NO_COMMIT_REASON` that cites this decision.

## Out of scope

- Other Statistics views. They have no allowance or reset, so this chart does not apply.
- A heatmap, which needs more history than exists today, and an option to switch between
  left and used.
- New flags, options, or settings. The feature needs none.
- Scrolling the selected provider into view when `j` or `k` moves past the fold. This
  gap exists today. If it still bothers during landing, the land agent files it.

## Landing

The land agent:

1. **Checks the result on live data** with `sase stats usage` at `-r 1h`, `24h`, `7d`,
   and `all`, for each `-g` group, at 80, 102, and 150 columns, and in the Admin Center.
   It also checks 30 and 90 days, which the research could not test on real history.
2. **Checks agy:** no false reset near 12-21 12:02, and `Burned` lower by about 88
   points on any range that includes that time. It then closes `sase-23c`, naming the
   fixing commit.
3. **Records the return for `sase-23k` before closing this epic:**

   ```bash
   sase bead return sase-23k -o done \
     -s "Usage Trend charts show what is left over time, with a forecast to each reset" \
     -v "Run sase stats usage and sase stats usage -p claude, then open Admin Center > Statistics > Usage: charts are complete, dated, and continue past now" \
     -e <this epic's plan ref or URL> \
     -e research:202612/usage_trend_forecast_lanes/usage_trend_forecast_lanes__final.md
   ```

4. **Closes this epic, then `sase-23k`.** A bead with an open descendant cannot close,
   and closing the epic does not close `sase-23k`.
