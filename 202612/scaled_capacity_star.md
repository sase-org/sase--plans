---
tier: tale
title: Show a scaled capacity as `c24*` and explain it in the `Queue:` field
goal:
  Bryan can read a scaled capacity as one starred number when the machine limit is known
  and see how it was calculated in the deck header's `Queue:` field.
size: medium
proposed_by: bbugyi200.athena.sase-29z--review
proposed_with: codex/gpt-6.3-astra
bead: sase-29z
status: done
---

- **BEAD:**
  [sase-29z](https://github.com/sase-org/sase--beads/blob/main/pages/sase-29z/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-29z](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29z.md)
- **COMMITS:**
  - [b25e0b4](https://github.com/sase-org/sase/commit/b25e0b4049e21947f5522c4b322f6cbd6fa1d525)
    — feat(tui): show a scaled capacity as c24\* and explain it in the Queue field

# Plan: Show a scaled capacity as `c24*` and explain it in the `Queue:` field

Task bead: `sase-29z` (Bob task `sase.md#^no-cap-perc-in-nodes`).

## Problem

An agent launched with `%q:0.75x` on a machine with a limit of 32 shows `c0.75x=24` on
its row. The row only needs the 24. The rest is long, and it is the reader who has to
work out what it means.

The `Queue:` field already explains the share for a hold alone or when no reason is
available. A capacity wait takes a different path. Its arithmetic omits the calculation.

```
Queue: #1 of 3 · 2m19s in queue
       waiting for 9 units to free up (needs 4, 29 in use, own limit 24)
```

In the bead screenshot, the session is 41m07s old. Its queued turn has waited 2m19s.

## What the user will see

The row shows the number and a star. The star means "worked out from the machine limit".

```
sase w4 c24* (QUEUED #1/3) ×8 ◆ sase-29w
```

```
Queue: #1 of 3 · 2m19s in queue
       waiting for 9 units to free up (needs 4, 29 in use, own limit 24*)
       24* = 0.75x of the machine limit 32
```

Press `d` to see that calculation in the expanded header. Keep the collapsed chip
`Queue #1/3 · waiting for 9 units` and the ladder's short reason as they are.

### Agent rows

Known limits in these examples are 32. The held agent has weight 4.

| Agent                             | Row      | What the `Queue:` field says about the limit                                                   |
| --------------------------------- | -------- | ---------------------------------------------------------------------------------------------- |
| `%q:24`                           | `c24`    | `own limit 24` (unchanged)                                                                     |
| `%q:0.75x`, queued                | `c24*`   | `(…, own limit 24*)`, then a line `24* = 0.75x of the machine limit 32`                        |
| `%q:0.75x`, held                  | `c24*`   | `held by … · needs 4 units · own limit 24* = 0.75x of the machine limit 32`                    |
| `%q:0.75x`, waiting or running    | `c24*`   | `… · own limit 24* = 0.75x of the machine limit 32`                                            |
| `%q:0.75x`, finished              | `c24*`   | `own limit 0.75x of the machine limit (24* at the current limit of 32)`                        |
| `%q:5/8`                          | `c20*`   | `20* = 5/8 of the machine limit 32`                                                            |
| `%q:0.6x`                         | `c19.2*` | `19.2* = 0.6x of the machine limit 32`                                                         |
| `%q:1.5x`                         | `c48*`   | `48* = 1.5x of the machine limit 32`, number and star in gold                                  |
| `%q(0.1x, w=4)`, capacity wait    | `c3.2*`  | `(…, own limit 4)`, then `3.2* = 0.1x of the machine limit 32 · raised to 4 to fit its weight` |
| `%q(0.1x, w=4)`, live settings    | `c3.2*`  | `own limit 4, raised from 3.2* to fit its weight · 3.2* = 0.1x of the machine limit 32`        |
| `%q:0.75x` on another machine     | `c?`     | `own limit 0.75x of apollo's machine limit`                                                    |
| `%q:0.75x`, local limit not known | `c?`     | `own limit 0.75x of the machine limit`                                                         |
| `%q:0.1x`, only admission known   | `c?`     | `own limit 4 · share 0.1x of the machine limit`                                                |

### Clans

A clan row shows `c24*` for a shared budget that resolves to 24, `c?` for a shared
fraction or multiplier with no agreed value, and `c*` for differing budgets. The CLAN
card gives the calculation on its own line.

```
Queue: own limit 12* per member
       12* = 0.6x of the machine limit 20
```

```
Queue: own limits vary: 12* ×2 · 5* ×1 · 3 ×1
       12* = 0.6x · 5* = 0.25x of the machine limit 20
```

### Everything else that draws the badge

The queue ladder, the member lists in the deck (`wait c24*`), the cap chip tooltip and
the capacity inspector heading all show the same text. The Agents header
(`3 queued (2 c12, 1 c3)`) already shows plain whole numbers and stays as it is, except
that a share with no known limit reads `c?`.

`<N>x` stays where it is the point: in the `Queue:` field's explanation, and in the wait
and approval dialogs, where you type it.

## Design choices

- **`*` as the mark.** The task suggests a star. I rendered `*`, `⋆`, `★`, `ˣ` and `∗`
  with the project's PNG renderer. `★` already means EPIC CREATED on these rows, and `⋆`
  and `ˣ` are too faint. `*` is the footnote sign, it is in every font, and the cap chip
  beside it already uses it for "not the configured number" (`29/32*`). `c*` keeps its
  meaning: no number, so the budgets differ.
- **The star has the number's color** (blue, or gold above the machine limit). In the
  dim color it disappears next to the number.
- **`c?` when the limit is not known.** Another machine does not report its limit, so
  there is no number to show. `?` already means "not known" in `▱?`. The field still
  names the share. The alternative is to keep `c0.75x` on those rows, which is the
  syntax this task removes.
- **The row shows the share before any raise to the agent's weight,** as it does today,
  and as `c2` does for an integer. The field explains the raise and stars the row's
  number, so `c3.2*` and `own limit 4` can be matched.
- **No extra rounding on rows.** Show the units Rust returns, including its rounding to
  hundredths. For example, `%q:1/3` at 32 reads `c10.67*`. Only the Agents header groups
  resolved shares by whole units.
- **The explanation gets its own line after queue arithmetic.** Inside the brackets it
  would make the longest line in the field longer, and the raised case would not fit.
- **No `sase-core` change.** Rust still does the multiplication, rounding, and raise to
  weight. This only changes how known values are drawn (`decisions:rust-core-required`).
  Admission and queue order do not change.

## Changes

Before editing, read `ace.md`, `tui.md`, `tui_perf.md`, `tui_screenshot.md`,
`docs_writing.md`, and `lint_and_test.md` with `/sase_memory_read`. Run
`just install-venv` first. Older `sase_core_rs` builds can miss fractions and the raise
to weight.

### 1. One formatter for a scaled number

- In `src/sase/ace/tui/models/_agent_runner_slot_types.py`, beside
  `format_capacity_value`, add `format_scaled_capacity(units: float | None) -> str`. It
  returns `24*`, or `?` for `None`. Re-export it from `agent_runner_slots.py` like its
  neighbor. This module already loads at startup, so the import budget does not change.
- In `src/sase/ace/tui/models/_multiplier_budget.py`, make `format_multiplier_budget`
  return that text for a valid share, preserving `None` for invalid input. Keep
  `format_queue_capacity_multiplier` for canonical labels and `queue_multiplier_units`
  for the product. Remove `format_budget_units` once the clan card stops using it.
- Apply the same source rules to badges, both member lists (`_member_roster_digest.py`
  and `_agent_clan_sections.py`) and the field. A remote agent or wait source always has
  an unknown machine limit here, even if a local `runner_effective_limit` is populated.
  An explicit integer, including legacy zero, still wins. An implicit threshold restored
  beside a valid multiplier must let the share through, as the ladder already does for a
  Rust waiter. Keep these display rules local to the TUI and preserve persisted data.

### 2. The badge

In `src/sase/ace/tui/widgets/_queue_weight_badge.py`:

- `QueueBudgetBadge` keeps the canonical `label`, `over_limit`, and `units`. The clan
  counts and underlying lanes still group by `label`, and equality still sees a change
  in units.
- Recognize a share by its canonical multiplier or fraction syntax (`x` suffix or `/`).
  Reuse this check in `_clan_queue_line.py`. A numeric machine label and pooled `*` are
  never shares.
- For a share, `_segments` returns a dim `c` and then `format_scaled_capacity(units)` in
  the number's color. Every other badge is unchanged. `plain` follows, so ladder columns
  stay aligned.
- For a session waiting on a turn, use `wait_display_agent` and that turn's limit. For
  live sequential sessions with a scaled budget on the starter or active turn, share the
  field's `_settings_row` selection with the badge. A starter at `0.75x` whose sole
  holder uses `0.5x` at 32 must show `c16*` alongside the explanation for 16. If no
  single holder explains the charge, suppress a misleading starter share. Keep serial
  child, monitor and gate badge suppression. Resolve the share against the same machine
  limit on both surfaces. Put shared selection in a lightweight helper so the row path
  need not import the prompt panel.

In `_queue_lanes.py`, join identical displayed badges **before** folding. Otherwise two
`c?` lanes can turn into `c*` or consume separate slots. Sum counts at the first
position and keep gold if any joined lane was gold. For the Agents header, do this after
its existing whole-unit conversion. For the tooltip and inspector, keep `c24` and `c24*`
separate. Apply the same grouping to the full and folded choices in
`modals/capacity_inspector_options.py::_queued_summary`. Preserve default lanes and the
underlying `CapacityQueueLane` records.

### 3. The `Queue:` field

- In `src/sase/ace/tui/widgets/prompt_panel/_queue_reason.py`, add the optional
  canonical share and its units to `QueueReasonFacts`. Use its existing `machine_limit`.
  Build one set of facts in `_waiter_facts` and carry them through `_QueuedPlace` even
  when `queue_reason` returns `None`.
- For an evaluated local selection use `entry_reason_facts` with the ladder's limit,
  share, weight and admission result throughout. Today `_queued_section` goes back to
  the row for settings. That can leave a held agent showing 24 while the ladder
  shows 12. Use the same facts for inline settings, arithmetic and any extra line.
  Without an evaluation keep the row and recorded-hold fallback. Never fill a missing
  scaled admission result with one from a different limit or share. Use the existing
  Rust `queue_admission_limit` fallback only with consistent, valid inputs.
- `_append_arithmetic` adds the star after `own limit N` when N is the share's own
  number. A raised limit gets no star there.
- Share the builder for `24* = 0.75x of the machine limit 32` across the queued line,
  inline settings, raised form and clan card. Without a usable machine limit, name the
  share alone. Keep any known local admission amount separate and unstarred since it may
  include a raise. Never infer the product or the base from admission.
- In `_agent_queue_field.py`, `_queued_section` adds the explanation as a last line when
  the limit is a share and the field does not already explain it. In practice:
  - No reason or `reason.needs_settings` (such as a hold alone) uses inline settings. A
    hold plus a shortfall uses the arithmetic path and gets one explanation.
  - Keep `cannot start` warnings intact. For a visible scaled budget explain the share
    once without inventing admission arithmetic from an invalid weight or limit.
  - A serial session turn hides its settings. It still gets the line when its sentence
    contains a starred or raised own limit, and never otherwise.
- `_own_limit_text` uses the new wording. For Done and Failed rows, show the share at
  the explicitly labelled current limit when known. The field has no historical limit to
  quote. Skip any stale charge, admission or raise. A remote row names its machine,
  including when only the container carries the alias.
- `_agent_queue_field.py` is 596 lines. Move the own-limit helpers (`_authored_limit`,
  `_authored_admission_limit`, `_own_limit_text`, and the new builder) to a new private
  module beside it, imported at the point of use like the rest.
- In `_clan_queue_line.py`, draw `12*` for a known share and keep
  `0.6x of the machine limit` for an unknown one. In `_clan_queue_budget.py` collect the
  matching limits per authored share in the existing member pass. Keep the rule that
  missing values do not veto agreeing known values. Conflicting limits for the same
  share give `c?` and no numeric equation. Share the suffix across equations only when
  all use the same base. Otherwise give each known share its own base. Keep counts and
  equations in matching order, even for equal rounded products.

### 4. Refresh the displayed values together

`queue_detail_signature` already compares the rendered lines and spans. Check the inputs
to `_agent_list_render_agent_key.py` and `_agent_display_hint_cache.py` too. Include the
chosen turn's budget, limit and machine alias wherever missing, including the member and
field signatures. A change of share can change the explanation even when the rounded
badge stays the same.

Keep the existing targeted row patches and debounced detail refresh. Check the session
and clan rows that depend on a folded turn, including the width-change fallback in
`_capacity_budget_refresh.py` (`_shows_budget_units` currently checks only the wait
source outside clans). No I/O or full-list rebuild on the render path.

### 5. Words around it

- Help popup, `agents_reference_sections.py`: replace the `c0.6x=12` and `c5/8=20` rows
  with `c24*` "Share of this machine's limit" and `c?` "A share, machine limit unknown".
- Update examples in `_capacity_budget_refresh.py`, `_queue_weight_badge.py` and
  `_multiplier_budget.py`. Correct the `CapacityQueueLane` docstring in
  `src/sase/core/runner_slots/_capacity_queue_lanes.py` where it equates the stored
  label with the rendered badge. Leave its logic alone.
- Docs. Update what is there and add no new page:
  - `docs/reference/runner-slots.md` covers the ladder, the `c1.5x=7.5` example and the
    Queue field. Include the expanded example above, rounding to hundredths and the
    finished and raised forms.
  - `docs/reference/tui/agent-row-glyphs.md`: the `cN` row, plus new `cN*` and `c?`
    rows.
  - `docs/reference/tui/agents-tab-grouping.md`: the `cN` badge paragraph, and the
    sentence that says the tooltip and inspector "keep the written form".
  - `docs/reference/integrations/remote-dispatch.md`: remote shares show `c?`.
  - `docs/reference/macros/directive-launch.md`: "Badges and generated prompts use exact
    multipliers" is now true of generated prompts and the `Queue:` field, not badges.
  - `docs/guides/unstick-queued-agent.md`: `c1.5x=12` becomes `c12*`.

## Tests

- In `test_queue_capacity_multiplier_display.py` check the table's badges and spans,
  including gold for `1.5x`, `c10.67*` for `1/3`, `c?` for unusable limits and unstarred
  integers. Keep the ladder alignment and render-key tests. Extend the
  restored-threshold case to the row and both rosters, testing implicit 0 and 5
  alongside a multiplier. Give a remote row a stray local limit and verify `c?` on all
  three surfaces.
- In `test_agent_queue_field.py` cover the table and compare starred numbers directly
  with the corresponding row for fractions and raised shares as well as exact products.
  - Pin the session's queued turn to the three-line example. Check the compact chip
    separately and extend the detached and inline wrapping checks at 56 and 110 cells.
  - Check hold only, hold plus shortfall, no reason and `cannot start`. Each visible
    share gets one calculation. A serial turn with arithmetic gets the explanation while
    a held serial turn keeps its settings hidden.
  - Use a selection at 16 and a stale row at 32, including a hold. The field and ladder
    must both use 12 for `0.75x`. Cover a missing admission result too.
  - Test a running session with distinct starter and holder shares, then ambiguous
    holders. Check Done and Failed with a changed limit and stale admission data.
- In `test_queue_reason.py` check matched and raised limits, unchanged short reasons and
  no star on machine limits. Keep the zero-weight and mixed-blocker cases.
- In `test_clan_queue_budget.py` cover uniform and mixed shares, differing and unknown
  limits, and a queued session whose turn supplies the limit.
- In `test_queue_lanes.py` check the tooltip and inspector (`2 c12*, 1 c3`), separate
  `c24` and `c24*`, and the whole-unit header. Exercise joining before folding with
  unknown shares and equal rounded products (`1/999` and `1/1000` both give `0.03*` at
  32). Assert counts, order and gold when a joined lane exceeds the limit.
- In `test_agent_display_clan_hints_render.py` distinguish an explicit integer from the
  existing implicit 5 beside a share. In `test_agent_display_hint_cache.py` check
  invalidation for a changed share with the same rounded units. Update the help
  assertions in `test_agent_load_indicator.py`.
- In `test_capacity_roster_refresh_queued_status.py` keep the same selection and check
  the painted row, ladder and expanded calculation together as 20 becomes 10 (`c12*` to
  `c6*`). In `test_queue_field_refresh.py` verify one debounced repaint for a changed
  folded turn and none for a repeat report.

## Verification

1. Run the nonvisual tests above. In `test_ace_png_snapshots_agents.py` update
   `test_multiplier_capacity_units_png_snapshot` to check the compact chip first, then
   press `d` and wait for visual idle as in `test_queued_session_turn_png_snapshot`.
   Assert the visible calculation `12* = 0.6x of the machine limit 20` before capturing
   the PNG. The current snapshot leaves the header collapsed, even though the test can
   read the full text.
2. Run `just fix-tui-screenshots --` for `test_multiplier_capacity_units_png_snapshot`,
   `test_clan_queue_budget_png_snapshot`, `test_ace_png_snapshots_help_panel.py`, and
   `test_launch_context_bar_queue_lanes_png_snapshot`. Expect
   `agents_multiplier_capacity_units_180x40` to change in the row, ladder, and `Queue:`
   field. The others should stay the same. Inspect the report and every changed image.
   Resolve any skipped target, then run the same selectors with `--check` twice, once
   with `TZ=UTC`, and require stable captures.
3. Run `just fmt`, then `sase tool run check` (`decisions:guarded-recipes`). Do not run
   `just check-full` (`decisions:check-full-is-explicit`).
4. Take a live screenshot of the Agents tab with `.venv/bin/sase screenshot`, with a
   `%q:<N>x` agent selected and its header expanded with `d`. `sase agent load -j` lists
   such agents under `waiters` with a `queue_capacity_multiplier`. One was queued while
   this plan was written. If none is queued, say so in the closing note and rely on the
   snapshots. Do not launch agents to fill the queue.

## Not included

- Resolving a scaled number on rows from other machines. The machine that owns the agent
  would have to report its limit, which needs a `sase-core` change.
- Changing how raised integer budgets appear. Inline settings already explain a raise,
  and queue arithmetic continues to show the admission limit.

## Finish the bead

1. After verification, record the return using a real SASE evidence reference for the
   work or an already landed commit. The host creates the implementation commit after
   the turn ends (`decisions:host-owned-completion`).

   ```bash
   sase bead return sase-29z -o done \
     -s 'Rows show a scaled capacity as c24* instead of c0.75x=24, and the Queue field shows the calculation.' \
     -v 'With a machine limit of 32, select a queued %q:0.75x agent in a fresh TUI and press d. Look for c24* and the calculation 24* = 0.75x of the machine limit 32.' \
     -e <commit SHA or SASE ref>
   ```

2. Close it with `sase bead close sase-29z --note "<what you verified>"`. If SASE says
   the bead changed, read it first.
