---
tier: tale
title: Clear multi-period burn rates in Usage statistics
goal:
  '`sase stats usage` and the Admin Center Usage view show, for each allowance window, a
  plain-language outlook plus accurate projected %/day burn rates over several recent
  periods chosen from the selected range, with no "pp" jargon left in either surface.'
size: medium
proposed_by: bbugyi200.athena.sase-232--review
proposed_with: codex/gpt-6.3-astra
bead: sase-232
create_time: 2026-12-22 10:34:30
status: wip
---

- **BEAD:**
  [sase-232](https://github.com/sase-org/sase--beads/blob/main/pages/sase-232/README.md)

# Plan: Clear multi-period burn rates in Usage statistics

## Problem

The `Pace / status` column prints text such as `depleting · 41.3 pp/d`. It has three
faults:

1. **It is jargon.** `pp/d` means "percentage points per day", and `depleting` says only
   that usage is going up.
2. **It hides the shape of the burn.** One number averages the whole reset cycle. On the
   live data, grok reads `10.6 pp/d` although it burned 33% in the last 24 hours.
3. **It can be wrong.** Claude is sampled by two sources that alternate between 35% and
   36%. The reducer adds up every upward step, so each flicker counts as new burn. The
   current cycle reports 109 points burned while the window is 36% used, which makes the
   displayed pace about three times too high. agy is inflated the same way (206 against
   148 points over the retained history).

Fault 3 must be fixed with the other two: a 1-hour rate built on the present arithmetic
would be mostly noise.

## Design

### What the user sees

The column becomes `Burn rate`. Each cell leads with the verdict, then lists one rate
per period. This mock uses live data from 2026-12-22 with 4 days of retained history:

```text
┃ Provider             ┃ Left now ┃ Trend … ┃      Low ┃ Burn rate      ┃
│ 🎭 claude [disabled] │ 64% left │         │  0% left │ empty in 3.4d  │
│                      │          │         │          │ 1h    ~24%/day │
│                      │          │         │          │ 6h     16%/day │
│                      │          │         │          │ 24h    19%/day │
│                      │          │         │          │ 4d    9.1%/day │
│ 🤖 codex             │ 67% left │         │ 46% left │ lasts to reset │
│                      │          │         │          │ 1h      0%/day │
│                      │          │         │          │ 6h    8.0%/day │
│                      │          │         │          │ 24h    11%/day │
│                      │          │         │          │ 4d     13%/day │
│ 🚀 grok              │ 49% left │         │ 49% left │ idle 8h        │
```

The trend chart already makes every row five lines tall, so one verdict and up to four
rates add no height. The cell needs 14 characters (15 or 16 for rates of 1,000% and up)
and never wraps; the layout was tried at 80, 106, 120, and 160 columns.

`N%/day` means "at the average rate of this period, N% of the whole allowance is used
per day".

### Which periods are shown

The ladder is 1h, 6h, 24h, 7d, 30d, topped by the selected range itself:

- Keep each standard period that is at most two thirds of the range, then add the range.
  The two-thirds rule stops near-duplicates such as `24h` beside `25h`.
- Keep the longest four.
- Shorten the range to the available raw history of the chosen series **before**
  applying the ladder. Move the start forward only for the beginning of retained
  history. Keep the requested endpoint (capped at now) even if samples are missing. That
  is why the mock ends in `4d` under `-r 7d`.
- No raw samples or under 30 minutes of available history gives no rates.
- A range that ended in the past shows only its own average and no outlook, because "the
  last hour" of a finished month is arbitrary.

| `-r`  | Periods         | `-r`      | Periods           |
| ----- | --------------- | --------- | ----------------- |
| `1h`  | 1h              | `8d`      | 1h, 6h, 24h, 8d   |
| `12h` | 1h, 6h, 12h     | `14d`     | 6h, 24h, 7d, 14d  |
| `24h` | 1h, 6h, 24h     | `30d`     | 6h, 24h, 7d, 30d  |
| `3d`  | 1h, 6h, 24h, 3d | `90d`     | 24h, 7d, 30d, 90d |
| `7d`  | 1h, 6h, 24h, 7d | `2026-11` | 30d               |

### How a rate is measured

- **Burn is the rise of the running peak** inside a reset cycle. Flicker below the peak
  adds nothing.
- Start with the first reading as baseline. Count the next reading in full when the pair
  straddles the old reset time (`previous_ts < reset <= current_ts`), even if a gap
  hides the drop, or when a scheduled reset jump coincides with a drop. Start a new peak
  at that reading. A revised reset time or period start alone preserves the peak and
  counts only any new rise.
- A drop of 15 points or more with no scheduled reset counts its landing value only when
  that value is below 15. Both cases re-base the peak. Landing at 15 or above is a
  provider correction and adds no burn.
- Use the latest raw reading before the exclusive end and the nearest raw reading to the
  period start. Each must be within a quarter of the period of its endpoint. Subtract
  cumulative burn at the baseline from cumulative burn at the end, then multiply by
  `86400 / observed_seconds`. Without two distinct qualifying readings keep the period
  with a null rate, shown as `—`.
- Positive burn under 2 points is flagged as coarse and shown with `~`. Measured zero
  stays `0%/day`. Most providers report whole percentages, so a single step in 1 hour
  already projects to 24%/day.
- Rates use raw samples only, so "available history" ends where raw retention does
  (`history_days`, 90 days by default). Hourly rollups feed only the range totals.
- Compute rates from the newest series **as of the range end**. For past ranges,
  `usage_series.last_observed_ts` can refer to a later account. Continue summing
  independently computed series burns for each window's range total. Never merge
  distinct windows (`glossary:usage-window`).

### Verdict and color

| State    | Text             | When                                               |
| -------- | ---------------- | -------------------------------------------------- |
| used up  | `used up`        | 100% used, or the provider rejects requests        |
| idle     | `idle 8h`        | no burn for 6h (1h for windows shorter than a day) |
| runs out | `empty in 3.4d`  | the basis rate empties the window before its reset |
| lasts    | `lasts to reset` | the basis rate does not                            |
| unknown  | `—`              | no supported verdict                               |

- For a current range, use the same remaining balance as `Left now` and project from the
  query clock. Suppress projections and budget colors for a missing or expired balance
  (`reset_passed`). A pre-reset rejection or 100% reading cannot establish current
  exhaustion.
- States are tested in that order. If the whole range is shorter than the idle
  threshold, the range is the threshold. Check that interval even when absent from the
  ladder, using the same endpoint coverage rule. Silence alone cannot establish idle.
  Measure idle time from the last rise (or first baseline) through the last observation.
- The basis is the longest shown period up to 36h (normally 24h, which averages day and
  night). Windows shorter than a day use the shortest shown period.
- If the chosen period is unknown, omit the projection. With no known reset time, a
  positive basis rate gives `empty in …`. Zero implies no depletion and cannot promise
  `lasts to reset` without a reset time.
- Idle comes before the projection on purpose. agy has 10% left, burned 92% in 24 hours,
  and then stopped 11 hours ago; "empty in 2.6h" would be a false alarm.

The **sustainable rate** is what is left divided by the days until reset. A rate is
green up to the sustainable rate, amber up to 1.5 times it, and red above that. Zero and
unknown are dim, and a window without a reset time stays uncolored. Color only
reinforces the verdict text, so plain and ASCII output lose nothing.

### Drilldown

The header replaces `Pace: …` with the focused window's full story:

```text
Burn rate: 1h ~24%/day · 6h 16%/day · 24h 19%/day · 4d 9.1%/day
Outlook: at the 24h rate, empty in 3.4d (2026-12-25 19:10 EST), before the reset (2026-12-26 19:00 EST)
Sustainable: up to 14%/day lasts until the reset
```

An idle window with a positive basis says `idle for 8h; if the 24h rate resumes, …`. A
lasting window gives the percentage left at the reset. A used-up window gives the reset
time when known. Round an “up to” limit down so the displayed rate is safe.

### Remaining jargon

Every `pp` in the Usage view goes too: `Fastest Burn` reads `250% burned` (the "2.50
windows" figure repeats the same number and is dropped), the Drilldown `Burn` column
becomes `Burned` with `135%`, and the ledger says `36% burned`.

## Implementation

### 1. Rust core (`sase-core`, `crates/sase_core/src/provider_usage/history/`)

Every rule above except wording and color belongs here, so any frontend agrees
(`decisions:rust-core-required`). Open the repo through `/sase_repo` and read its
`AGENTS.md` first.

- **One burn helper.** Add a function that turns ordered samples into cumulative burn
  under the rules above. `reduce_window` uses it for `range_stats.burned_pp`, and the
  new rates use it too. Leave `detect_reset`, reset counts, and cycle boundaries
  unchanged. Preserve the range-entry guard for a reset that occurred before the range
  started.
- **Seed the peak.** In `load_series_range_input`, find the highest raw value since the
  last burn reset or correction strictly before the range. A stored cycle boundary can
  be a time revision, so a cycle-based `MAX` can lose the peak. Walk the series index
  backwards from `prev_before_range` until that boundary or the start of raw history.
  Carry the peak through all period baselines.
- **Rollups.** For range totals carry the peak across reset-free hours and into raw
  samples. Keep the existing estimate for buckets containing resets and resume from
  `used_last` there. Hourly summaries omit the order of peaks and resets.
- **Cycle burn** is `peak_used_percent - start_used_percent`, floored at 0. Derive it in
  `decode_cycle_row` and `reconstruct_cycle_up_to`, which corrects stored rows without a
  migration. Store the same value in both writer update paths, including
  `insert_active_cycle` on conflict. Preserve adjacent jumps for `max_jump_pp`. Ledger
  rows measure growth since their first sample. Range burn also counts post-reset
  landings. Keep the existing `pace` formula where it uses end usage.
- **Range clock.** Pass the query's resolved `now` to reduction, including cold start.
  Account for `StatsRange` rounding the exclusive end up to an integer second and the
  loader reading the clock separately. Keep live ranges live across that delay and
  preserve exact ladder cutoffs (e.g. `-r 9h` includes `6h` before and after the
  fractional-second clamp).
- **New wire data.** Add a `burn` object to `UsageStatsWindowWire`:
  - `rates[]`: `period_seconds`, `observed_seconds`, `burned_percent`,
    `percent_per_day`, `coarse`, `budget_ratio` (rate ÷ sustainable rate)
  - `sustainable_percent_per_day`
  - `outlook`: `state` (`used_up`, `idle`, `runs_out`, `lasts`, `unknown`),
    `basis_period_seconds`, `projected_exhaustion_ts`, `projected_used_at_reset`,
    `reset_ts`, `idle_seconds`

  An idle outlook still carries any valid projection so Drilldown can state it. Use null
  for unavailable values, including the budget ratio when the sustainable rate is absent
  or zero. Past ranges have no outlook, sustainable rate or ratios.

- **Compatibility.** Keep request schema version 1 and its fields unchanged. Older cores
  reject unknown request fields. Keep `pace` for JSON consumers and make `burn` optional
  on deserialization so the new Rust reader accepts old responses. Python consumes
  dictionaries and tolerates extra keys. An old Rust `UsageStatsWindowWire` reader
  rejects extra fields (`deny_unknown_fields`), so follow the core repo's
  breaking-change commit guidance for that direction.
- Put the ladder, rate, and outlook logic in a new `burn.rs` with its own tests, since
  `reduce.rs` is already over 1,100 lines.

### 2. Shared presentation (`src/sase/stats/render/`)

- Add `usage_burn.py`, the only place that formats this data: period labels, rate text,
  verdict, table cell, one-line form, and Drilldown sentences. The Overview, Drilldown,
  and Markdown renderers call it, and the TUI follows because it uses those renderers.
- **Labels:** `45m`, `1h`, `25h` up to 48h, then `4d` or `3.4d`.
- **Rates:** whole numbers from 10 up and for coarse values; one decimal below 10;
  `<0.1%` and `~<1%` for smaller non-zero values; thousands separators.
- `usage_overview.py`: replace the column (`no_wrap`), keep the row's click metadata on
  the cell, and extend the footer legend with
  `Burn rate: share of the allowance used per day at each period's average · ~ rough (under 2% seen) · amber or red empties before reset`.
  Keep `history only` and `live only` when there are no rates.
- `usage_drilldown.py`: the header lines, the `Burned` column, and the ledger wording.
- `usage_markdown.py`: columns `Burned`, `Burn rate` (one-line form), and `Outlook`,
  plus the Drilldown lines.
- A window without `burn` (an older core) renders `—` and must not fail.

### 3. Definitions and docs

- `src/sase/stats/registry.py`: reword the `Burn` legend without "percentage points" and
  replace `Pace` with `Burn rate` and `Outlook`. These feed `-h` and the TUI help modal.
- `docs/reference/providers/usage.md`: under Allowance History, add how rates, periods,
  `~`, and the outlook work.
- `docs/reference/tui/machines-and-tools.md`: mention the column and the Drilldown lines
  in the Usage paragraph, linking to the page above instead of repeating it.
- Run `just fix` for generated pages.

## Tests

**Rust**

- 35/36 flicker over many samples yields only the true rise in range, cycle, pace, and
  rates. Check the stored writer value directly, then inflate it and verify both a full
  read and a historical read ending before the final peak.
- Before the range, record `36 → 35 → 35`, moving a future reset forward by an hour at
  the last 35, five minutes before the range. For a 1h range with `35 → 36 → 39` at
  minutes 3, 30 and 57, assert 3 points burned over 54 minutes and 80%/day. Repeat for
  the 1h rate inside a longer range.
- Burn across a scheduled reset, a reset hidden in a sampling gap, a revised reset time
  with no drop, a low-landing early reset, and a high-landing correction. The existing
  120-point expectation in `jitter_resets_burned_pp_silences_and_low_neighbours` holds.
  Check `20 → 25` burns 25 across the old reset and 5 on a revision before it. Without a
  scheduled reset `80 → 40 → 45` burns 5. Cover flicker across the rollup/raw boundary
  and a rollup-only range with no rates.
- Every row of the period table, plus the exact two-thirds cutoff, shorter history,
  under 30 minutes and a historical range before a series change.
- Test the quarter-period tolerance at and just beyond both limits. A stale tail or
  missing baseline yields null. A covered flat interval yields zero without `~`. The
  coarse flag flips at 2 points.
- Assert the basis and timestamps, including a 24h projection retained while idle, used
  up taking priority over idle, the shortest shown session rate, a missing basis, a
  missing or expired reset and exhaustion exactly at reset (`lasts`). A past range must
  ignore today's live status. Deserialize a response without `burn`.

**Python**

- Update `tests/stats/_usage_render_fixtures.py`,
  `tests/ace/tui/test_statistics_usage.py`, and the visual fixture
  `_ace_config_center_statistics_usage.py` with `burn` data that covers every verdict.
- Unit-test the `usage_burn.py` formatting, including unknown, coarse, sub-1%, and over
  1,000%.
- At widths 80, 106, 120, and 160, assert that no ladder line wraps or is cut. Cover
  ASCII, no-color, and a window without `burn`.
- Assert that no Usage output (Rich, Markdown, or `-h` legend) matches `\bpp\b`.
- Replace the `depleting` assertions in `tests/stats/test_render_usage.py` (keep its
  56-column coverage) and update the legend-term assertion in `test_usage_loader.py`. In
  `test_usage_end_to_end_rust_to_renderer` set the exclusive end and injected `now` just
  after the last sample for both loads. Assert a numeric rate and verdict in the wire
  and rendered output, retaining `pace` only in the JSON assertions. Verify changing the
  focused TUI window changes the displayed rates.

## Verification

1. Run `sase tool run check` in `sase-core`, then build that core into this checkout's
   virtualenv (`just rust-install`) and run `sase tool run check` here
   (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
2. Run `just fix-tui-screenshots` for the three `config_center_statistics_usage_*`
   goldens. Inspect each image, then re-run with `--check` twice, once under `TZ=UTC`.
3. Use the newly built environment to run `sase stats usage` on live data with `-r 1h`,
   `24h`, `7d`, `30d`, and one past date, plus `-p claude`, `-f markdown`, and `-j`. For
   one raw series without a reset or correction, confirm that burn equals the increase
   in the running peak, even when the final reading dips.
4. Capture the Usage view with `sase screenshot` and compare it with the CLI output.

## Delivery

- Commit both repos in one final declaration (`decisions:host-owned-completion`). The
  host commits `sase-core` first and moves `sase-core-revision.txt` itself.
- The work belongs to task bead `sase-232`. Before closing it, record
  `sase bead return sase-232 -o done -s '<summary>' -v '<how to check>'` with
  `-e <ref>`, or `-n '<reason>'` if there is no commit to cite yet. Then run
  `sase bead close sase-232 --note "<what you verified>"`. Do not edit the Bob vault.

## Out of scope

- The `exceeded by Npp` text in the Models panel, which is a different surface.
- Adding burn rates to the top-bar usage badge or `sase usage`.
- Rewriting stored history; reads correct old rows.
