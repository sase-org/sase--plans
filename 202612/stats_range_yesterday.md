---
tier: tale
size: small
title: Accept yesterday as a --range value
goal:
  "`-r yesterday` works in `sase stats project`, `sase stats usage`, and `sase footprint
  list/show`, and always means the whole previous local day."
decisions:
  tui_cycle:
    ask: Should Yesterday also be a stop in the TUI Statistics `t`/`T` range cycle?
    choices:
      cycle: Sits between Today and 24h, so passing it takes one more key press
      typed: The cycle stays as it is; `yesterday` works only when typed after `c`
    default: cycle
    why: The CLI and TUI share one preset list, and every other preset is in the cycle
    answer: cycle
proposed_by: bbugyi200.athena.sase-2a8--review
proposed_with: codex/gpt-6.3-astra
bead: sase-2a8
decided_by: reviewer
decided_via: tui
create_time: 2026-12-31 13:26:08
status: wip
---

- **BEAD:**
  [sase-2a8](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2a8/README.md)

# Accept `yesterday` as a `--range` value

## Result

`sase stats project -r yesterday` reports the whole previous local day, midnight to
midnight in the configured SASE timezone. Today it exits 2 with
`Invalid statistics range: 'yesterday'`.

It returns the same window and numbers as naming that date (`-r 2026-12-30`), but the
report says **Yesterday**:

```text
╰──────── Yesterday · 2026-12-30 00:00 EST – 2026-12-30 23:59 EST ─╯
```

In JSON, `.query.range` carries `"preset": "yesterday"`, `"label": "Yesterday"`, and the
exact start and end timestamps.

## Which `--range` options change

SASE has five `--range` options:

| Option                                 | Change                                                            |
| -------------------------------------- | ----------------------------------------------------------------- |
| `sase stats project -r`                | Accepts `yesterday`                                               |
| `sase stats usage -r`                  | Accepts `yesterday` (same parser)                                 |
| `sase footprint list -r` and `show -r` | Accept `yesterday`, plus `today`, which would be odd to leave out |
| `sase monitor show -R`                 | None: this is a byte range (`START:END`), not a time range        |

The TUI's custom range box (`c` in Statistics) uses the stats parser, so it accepts
`yesterday` too.

## The attached note

The task's attachment says "Think hard about how to make these fields stand out." This
task has no fields. The note fits the Bob task created in the same minute,
`^custom-daily-stats`, which adds commit, plan, and bead totals to each daily file. This
plan does not act on it. If it was meant for this task, say so in the plan feedback.

## Steps

### 1. Stats parser — `src/sase/stats/ranges.py`

- Add `"yesterday"` to `PresetKey`, and `RangePreset("yesterday", "Yesterday")` to
  `PRESETS` between `today` and `24h`.
- In `resolve_preset`, call `_parse_single_day` with the previous local date in ISO
  format and `now=current` so both calculations use the same clock reading. Replace only
  `display_label` with `Yesterday`. Subtract one day from the **date** so 23-hour and
  25-hour days stay whole.
- Replace `_ACCEPTED_RANGE_FORMS` with one public constant built from `PRESET_ORDER`,
  and use it in the error text and both `-r` help strings in
  `src/sase/main/parser_stats.py`. The list is currently written out three times. Keep
  each help string's own default suffix: `(default: 7d, the TUI default)` and
  `(default: 7d)`.
- Add a `sase stats project -r yesterday` example to the project help epilog.

The stats handlers need no change. They already pass any `PRESET_ORDER` value through as
the JSON `preset`.

This stays in Python under `decisions:rust-core-required`: the range grammar already
lives here, and sase-core only receives the resolved timestamps.

### 2. TUI range cycle — `src/sase/ace/tui/modals/statistics_pane_actions_views.py`

> [!decision] tui_cycle = cycle `_cycle_range` needs no logic change, because it walks
> `PRESET_ORDER`. Update the two action docstrings that list the stops.

> [!decision] tui_cycle = typed Have `_cycle_range` walk a `PRESET_ORDER` without
> `yesterday`. When the current preset is not in that list, enter the cycle the way a
> custom range does: `t` goes to Today and `T` goes to All time.

Either way, add `yesterday` to the custom range box's placeholder in
`statistics_pane_layout.py`.

### 3. One day must count as one day in the TUI Footprint view

The view turns a range into whole days by rounding elapsed time up. On the 25-hour day
when clocks go back, a one-day range becomes two days: `2026-11-01` gives
`window_days = 2`. `yesterday` would hit this every November.

- The conversion is duplicated in `src/sase/stats/loader.py` and in
  `_footprint_card_window` (`statistics_pane_actions_footprint.py`). Move it to one
  helper in `ranges.py` that returns the day count and the last day as an ISO date
  string, and call it from both.
- Keep the existing last day, the configured local date of `end_ts - 1` because the end
  is exclusive. All time keeps `window_days = None`. For other ranges, round elapsed
  seconds up to 24-hour days, cap that count at the number of local dates touched
  (`(last_day - start_day).days + 1`), and keep a minimum of 1.
- This counts the 25-hour calendar day once and preserves `24h` as 1 and `7d` as 7
  across either clock change. A rolling `25h` from noon to noon across fall-back still
  covers two dates. Rounding wall-clock duration alone would drop the first.

### 4. Footprint CLI

Files: `src/sase/footprint/query.py`, `src/sase/main/footprint_handler.py`,
`src/sase/main/parser_footprint.py`, `src/sase/footprint/render/_report.py`.

- Replace `parse_range_days` with a parser that returns both the day count and the
  window's last day. `yesterday` is 1 day ending yesterday. `today` is 1 day ending
  today, the same as `1d`. Everything else ends today, as now. Read `date.today()` once,
  matching Footprint's CLI and TUI hit stamps. This is the host date, which can differ
  from the configured Statistics date.
- Pass the count and ISO date string from `list` and `show` into the existing
  `window_days` and `today` request fields. sase-core supports an earlier end date (the
  TUI uses it), so no sase-core change or revision-pin change is needed. `show` must use
  the same parsed window for its card and its header. If the header query fails, put the
  parsed last day in the fallback header's `window_end` so the area card can still
  identify yesterday.
- The report header and the area card say `last 1d`, which would be wrong for yesterday.
  For a one-day window, show the header's `window_end` date instead, such as
  `FOOTPRINT · you · 2026-12-30 · …`. Keep `last 1d` when `window_end` is missing.
- Update the help and the error text to `today, yesterday, Nd, Nw, or all`.

### 5. Docs

- `docs/contribute/telemetry.md`: add `yesterday` to the custom range list, and to the
  `t`/`T` row if `tui_cycle` is `cycle`.
- `docs/reference/footprint.md`: update the `-r/--range` values and explain the host
  date. Local daily rows are filtered to that day. Imported packs retain the existing
  overlapping-week merge, so their contributions cannot be isolated to one day.
- Run `just fix` to regenerate the CLI reference pages.

## Tests

- `tests/stats/test_ranges.py`
  - `yesterday` equals the bare date's window, with the label `Yesterday`.
  - It is a whole day on the day after each clock change (23 and 25 hours), across a
    year boundary, and just after midnight.
  - The preset order and the error text include it.
  - The day-count helper returns 1 for a 25-hour day, 1 for `24h`, 7 for `7d` across
    both clock changes, 30 for November, and `None` for All time. In `America/New_York`,
    `25h` ending at noon on 2026-11-01 still returns 2.
- `tests/stats/test_cli.py`: for both commands, have the mocked loaders return fixture
  views with the actual query substituted. Assert that `-r yesterday -j` yields the
  expected preset, label and timestamps in `.query.range`.
- `tests/stats/test_footprint_loader.py` and
  `tests/ace/tui/test_statistics_footprint.py`: patch the timezone where the new helper
  reads it. Verify that the report and card both request `window_days=1` and
  `today="2026-11-01"` for the 25-hour day.
- `tests/footprint/test_report.py`
  - The parser handles `today`, `yesterday`, and the existing forms.
  - Freeze the date at the parser in the three list/show render tests. Remove their
    hard-coded `today=TODAY` from the request wrappers, since the handlers will now pass
    `today` through `**kwargs` and supplying it twice raises `TypeError`.
  - With distinct local uses yesterday and today, exercise both handlers. Check
    yesterday's report bounds, counts and card daily series to catch any use of today.
  - One-day report headers and area cards show the date, including when the card
    succeeds but its header query fails.
- `tests/ace/tui/test_statistics_pane_filters.py`: update the reverse-cycle test for the
  chosen `tui_cycle`. Check both `t` and `T` after typing `yesterday`, since the input
  sets a preset key even when the cycle excludes it.
- Help goldens: update both `tests/stats/golden/cli/project_help.txt` and
  `project_help_py313.txt`. A single Python version only checks one of them.

## Check it for real

Use the checkout's CLI for checks 1–4 so an older global install cannot mask the change.

1. `sase stats project -p sase -N -r yesterday -j` and the same command with yesterday's
   date give the same commit, plan, and run totals. Run them back to back.
2. `sase stats usage -r yesterday` shows `Yesterday` in its title.
3. `sase footprint list -l hot -r yesterday` shows yesterday's date in the header.
4. `sase stats project -r nope` exits 2 and lists `yesterday` as accepted.
5. Run `just fix`, then `just fix-tui-screenshots -- -k config_center_statistics` and
   inspect the report and any changed goldens. The default screen should stay unchanged.
   Finish with `sase tool run check` per `decisions:guarded-recipes` and
   `decisions:check-full-is-explicit`.

## Finish the bead

Record the return before closing `sase-2a8`; a close without one is refused.

```bash
sase bead return sase-2a8 -o done \
  -s '`-r yesterday` works in sase stats project, stats usage, and footprint list/show' \
  -v 'Run `sase stats project -r yesterday` and compare it with `-r <yesterday as YYYY-MM-DD>`' \
  -e <commit SHA, or this plan's SASE ref if the host has not committed yet>
sase bead close sase-2a8 --note "<what you verified>"
```
