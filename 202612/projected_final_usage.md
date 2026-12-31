---
tier: tale
title: Show the projected final balance in sase stats usage
goal:
  Replace the "lasts to reset" outlook with how much of the allowance will be left when
  the window ends.
size: small
proposed_by: bbugyi200.athena.sase-29m--review
proposed_with: codex/gpt-6.3-astra
bead: sase-29m
create_time: 2026-12-30 19:35:59
status: wip
---

- **BEAD:**
  [sase-29m](https://github.com/sase-org/sase--beads/blob/main/pages/sase-29m/README.md)

# Show The Projected Final Balance In `sase stats usage`

Task bead: `sase-29m`.

## Goal

When a window's allowance will last, `sase stats usage` says only `lasts to reset`. It
should say how much will be left when the window ends. The new text replaces
`lasts to reset`:

```text
      Left  Burn rate                      Left  Burn rate
  37% left  lasts to reset             37% left  ends 18% left
    low 6%  1h     ~4%/day     →         low 6%  1h     ~4%/day
            6h     34%/day                       6h     34%/day
            24h    35%/day                       24h    35%/day
            7d    9.2%/day                       7d    9.2%/day
```

## Design

**Wording: `ends 18% left`.** It reads as a set with the other outlooks (`used up`,
`idle 8h`, `empty in 3.4d`).

- **"Left", not "used".** The task says "usage percentage", but the charts, `Left`,
  `low`, and the Drilldown outlook all report `% left`. A lone "used" number beside them
  would be misread. Show the same projected balance the green forecast targets, even
  when the reset is beyond the chart's time axis.
- **It replaces the old text.** The verdict stays green whenever the allowance lasts
  until the reset. That includes `ends 0% left` when it runs out exactly at the reset.
- **It fits the current column.** `lasts to reset` is 14 characters wide, and so is the
  widest usual new verdict, `ends ~18% left`. The more literal `18% left at reset` was
  prototyped and rejected. At the Admin Center's 102 columns it narrows the charts from
  48 to 45 columns, pushes the legend off the chart heading, and hides a low-window
  note. `18% at reset` fits, but does not say whether 18% is used or left.

**A rough rate gives a rough forecast.** The report already marks a rate measured from
under 2% of burn with `~`. When the rate behind the projection has that mark, the
projected balance gets it too: `ends ~91% left`.

**What does not change:**

- `empty in 3.4d`, `idle 8h`, `used up`, and `—` keep their wording. A window that runs
  out ends at 0%, so when it runs out is more useful. An idle window is burning nothing,
  so `Left` already shows its balance.
- Column widths, chart drawing, colors, and the JSON output.
- `sase-core`. It already sends `projected_used_at_reset` with every `lasts` outlook,
  and the forecast chart and the Drilldown sentence already use it. Under
  `decisions:rust-core-required`, Python must only word that number, never compute its
  own projection.

## Changes

### 1. `src/sase/stats/render/usage_burn.py`

This module owns all outlook wording, so the wide and stacked Overview, the Markdown
`Outlook` column, and the Admin Center's Usage view all pick up the change from here.

- Add one private helper that returns the projected balance as text, or `None` without a
  projection. It formats `outlook.projected_used_at_reset` with `usage_left_text` and
  prefixes `~` when `_basis_rate(burn)` is `coarse`.
- In `_verdict`, return `ends {balance}` in `_GREEN` for `lasts`. Guard it like
  `runs_out`: a missing projection falls through to the unknown marker. The core never
  sends `lasts` without one.
- In `_outlook_sentence`, use the same helper, so the Drilldown and the Overview always
  show the same number and the same `~`. The rest of the sentence stays:
  `at the 24h rate, 18% left at the reset (…)`.
- Keep `_CELL_WIDTH = 14` and correct its comment, which names `lasts to reset` as the
  longest verdict.

### 2. Explain the new word where it appears

- `src/sase/stats/render/usage_overview.py`, `_legend`: add `ends: % left at the reset`
  before `amber or red empties before reset`.
- `src/sase/stats/render/usage_markdown.py`: say the same in the Overview's `Legend:`
  line.
- `src/sase/stats/registry.py`, `Outlook` legend (shown in `--help` and the TUI help):
  replace `or lasts to reset` with wording for "ends with N% left at the reset". Reword
  the sentence so that it reads well.

### 3. `docs/reference/providers/usage.md`, "Burn Rates And Outlook"

- Replace the `lasts to reset` table row with `ends 18% left`: the projected rate leaves
  this much at the reset.
- In the `~` bullet, add that a balance projected from a rough rate has the same mark.

Regenerate generated docs with `just fix`; do not edit them by hand.

### 4. Tests

In `tests/stats/test_usage_burn.py`:

- Change the expected `lasts` verdict to `ends 43% left` (the fixture projects 57%
  used).
- Add a parametrized test of the verdict text for projected use and a coarse or normal
  basis rate. Cover a normal value, a coarse value (`ends ~43% left`), under 1% left
  (`ends <1% left`), and exactly 100% used (`ends 0% left`). Assert that each is green
  and at most 14 characters wide.
- Check the other rounding boundary too. A coarse projection of 0.1% used gives
  `ends ~99% left` because the shared formatter reserves `100% left` for zero use. Test
  zero projected use separately from a missing projection, which should give the dim
  unknown marker (`—` or ASCII `-`) in the verdict.
- Use a fixture where the 1h and 24h rates disagree on `coarse`. Vary which one is
  `basis_period_seconds` and check that only the chosen rate controls `~`. Check the
  same balance and mark in the wide and stacked Overview, the Markdown `Outlook` cell,
  and the Drilldown sentence.

Leave the layout tests in `tests/stats/test_render_usage_overview.py` unedited. They
prove that the charts, heading legend, and low-window notes keep their room. With a
prototype of the wording change, only the old `lasts` expectation failed in the usage
tests.

### 5. Screenshots

The Admin Center's Usage view shares this renderer. Read `tui.md` and
`tui_screenshot.md` first. Then run `just fix-tui-screenshots -- <selector>` for
`tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py` and for
the Statistics help snapshot. Check the report for skipped captures even on exit 0.
Inspect every changed image. The Codex weekly fixture projects 78% used, so its Overview
row should read `ends 22% left`. Only the verdict text, the footer legend, and the help
text should differ, and no chart may move. Before committing changed images, run the
same selectors with `just fix-tui-screenshots --check -- <selector>` twice, once with
`TZ=UTC`, and check that both runs are stable.

## Verification

1. Run the usage tests under `tests/stats/`, plus
   `tests/ace/tui/test_statistics_usage.py` and `tests/main/test_parser_stats.py`.
2. Run `sase stats usage -r 7d` from this checkout's virtualenv at 60, 76, 102, and
   about 200 columns. Check that every window that lasts shows `ends N% left` in green,
   that the rates stay aligned, and that nothing is cut.
3. Pick a provider and window showing `ends`. Compare its Overview row with
   `sase stats usage -f markdown` and `sase stats usage -p <provider> -w <window-key>`.
   Use the key from `sase stats usage -j` since Drilldown otherwise opens the window
   with the lowest reading in range. The balances and any `~` must agree up to live
   refreshes.
4. Run `just fix`, then `sase tool run check` (`decisions:guarded-recipes`). Do not run
   `just check-full` (`decisions:check-full-is-explicit`).

## Finishing The Bead

Record the return before closing `sase-29m`, because a close without one is refused:

```bash
sase bead return sase-29m -o done \
  -s 'sase stats usage shows the projected balance at the reset, e.g. "ends 18% left"' \
  -v 'Check that "ends N% left" in `sase stats usage` matches the Outlook line for the same window in `sase stats usage -p <provider> -w <window-key>`' \
  -e <commit SHA or SASE ref>
sase bead close sase-29m --note "<what you verified>"
```

If there is no commit or ref to cite yet, use `-n '<reason>'` instead of `-e`. Never
edit Bob vault files.
