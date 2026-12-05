---
tier: tale
title: Day-aware compact durations
goal:
  Compact durations of 24h or more render as `<D>d<H>h<M>m` on TUI and CLI surfaces;
  sub-day output is unchanged.
size: medium
decisions:
  hour_padding:
    ask:
      Should the hour count after a day be zero-padded where the formatter already
      zero-pads minutes?
    choices:
      pad: Rows read `2d04h05m`, keeping the row column's `1h05m` rhythm
      bare: Rows read `2d4h05m`, matching the header usage chips' `3d1h`
    default: pad
    why: the agent-row column already pads every unit after the first (`1h05m`)
    answer: pad
  spaced_formats:
    ask: Should the space-separated `Xh Ym Zs` formatters also gain a leading day unit?
    choices:
      include:
        Also add `<D>d` to axe uptime, monitor/proc budgets, shell durations,
        provider-disable text
      skip: Leave the spaced formats alone; only the compact `<H>h<M>m` family changes
    default: skip
    why: the request names the compact `<H>h<M>m` form; the spaced forms carry seconds
    answer: skip
proposed_by: bbugyi200.athena.1k7
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-05 09:38:22
status: wip
---

# Plan: Day-aware compact durations (`<D>d<H>h<M>m`)

## Goal

Long-running agents currently read as `44h34m` in the agent-list runtime column and as
`52h51m` in the clan header. Once a compact duration reaches 24 hours, render it as
`<D>d<H>h<M>m` instead (`44h34m` → `1d20h34m`, `52h51m` → `2d04h51m`). Every duration
shorter than 24 hours must render byte-for-byte the same as it does today.

The header usage and override chips (`3d1h`, `16d13h`) and the runner-slot capacity view
already show days. They are intentionally two-unit countdowns and do not change.

## Governing decisions

- `decisions:rust-core-required`: these are presentation-only string formatters over a
  number of seconds that Python already owns. Rust returns seconds, for example
  `aggregate_clan_runtime`. No Rust operation is being ported or duplicated, so the
  change stays in Python and needs no `sase-core` change and no binding pin bump.
- `decisions:check-full-is-explicit`: verify with `sase tool run check`, not
  `just check-full`.

## Design

### 1. One shared helper

Add a new module, `src/sase/duration_presentation.py`. Put it at the top level, next to
`bead_time_presentation.py`, so CLI modules under `sase.agent` and `sase.tool` can
import it without depending on `sase.ace.tui`. It exposes:

```python
SECONDS_PER_DAY = 86_400

def format_day_hour_minute(total_seconds: int, *, pad: bool = False, trim_zero: bool = False) -> str:
    """Render a duration of at least one day as ``<D>d<H>h<M>m``."""
```

- `days, rem = divmod(total_seconds, 86_400)`, `hours, rem = divmod(rem, 3_600)`,
  `minutes = rem // 60`. Seconds are dropped. Day-scale displays already tick once a
  minute.
- `pad=True` zero-pads minutes to two digits. Under `hour_padding=pad` it also zero-pads
  hours (`2d04h05m`). Under `hour_padding=bare`, hours are never padded (`2d4h05m`).
- With `pad=False`, nothing is padded: `2d4h5m`.
- With `trim_zero=True`, a zero minute unit is dropped (`2d04h`). If hours are also
  zero, the hour unit is dropped too (`2d`). A zero hour between days and a non-zero
  minute stays (`2d00h05m` / `2d0h5m`), so the string always reads in D→H→M order.
- With `trim_zero=False`, all three units always appear (`1d00h00m` / `1d0h0m`).
- The helper is only meant for `total_seconds >= SECONDS_PER_DAY`. Callers check the
  boundary themselves.

### 2. Wire every compact `<H>h<M>m` formatter through it

In each formatter below, add an early
`if total >= SECONDS_PER_DAY: return format_day_hour_minute(total, pad=..., trim_zero=...)`
branch before the existing hours branch. Use the same clamped integer total the function
already computes. The `pad` and `trim_zero` flags must match what that formatter does
today for hours, so its day form follows its own conventions. Leave every other branch
untouched.

| Formatter                                                                                                                                                                                                                                           | Today at ≥1h                       | `pad` | `trim_zero` |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- | ----- | ----------- |
| `src/sase/ace/tui/models/_agent_time_wait.py::format_compact_duration` (agent-row runtime column, clan/tribe header span, lowest-lane runtime, archive rows, wait countdowns, holds, queued-for, fleet cache ages, finalizer receipts, node finder) | `1h05m` / `2h`                     | True  | True        |
| `src/sase/ace/tui/models/agent.py::Agent.duration_display` (metadata pager / header "Runtime", completion candidates, run-log modal)                                                                                                                | `1h5m`                             | False | False       |
| `src/sase/ace/tui/models/workflow.py::Workflow.duration_display`                                                                                                                                                                                    | `1h5m`                             | False | False       |
| `src/sase/ace/tui/modals/runners_modal.py::_format_duration`                                                                                                                                                                                        | `1h5m`                             | False | False       |
| `src/sase/ace/tui/modals/alias_history_rendering.py::_format_run_duration`                                                                                                                                                                          | `1h5m`                             | False | False       |
| `src/sase/ace/tui/modals/models_panel_duration.py::format_remaining` (also drives `format_duration_chosen`)                                                                                                                                         | `1h30m` / `1h`, zero units dropped | False | True        |
| `src/sase/agent/_running_listing_common.py::format_duration` (`sase agent list` running/done rows)                                                                                                                                                  | `1h5m`                             | False | False       |
| `src/sase/agent/_restart_preview.py::_elapsed_label` (inline hours branch)                                                                                                                                                                          | `1h5m`                             | False | False       |
| `src/sase/tool/receipt_report.py::_format_age` and `::_format_duration_ms` (the latter after converting ms→s)                                                                                                                                       | `1h05m`                            | True  | False       |
| `src/sase/tool/receipt_query.py::_format_age`                                                                                                                                                                                                       | `1h05m`                            | True  | False       |
| `src/sase/tool/routing.py::_format_elapsed`                                                                                                                                                                                                         | `2h5m` / `2h`                      | False | True        |

Before editing, re-grep for compact hour/minute f-strings (`}h{` patterns) in
`src/sase`. If you find another formatter whose ≥1h output is exactly unspaced
`<H>h<M>m`, with optional zero-padding or zero-minute elision, and that renders an
elapsed, age, or remaining duration, include it the same way and mention it in your
final summary.

Update docstrings that list examples. Do this at least for `format_compact_duration` and
for the `_display_bucket` docstring in
`src/sase/ace/tui/models/_agent_time_aggregate.py` (the hour-plus example), adding a day
example such as `1d02h05m`. The minute tick quantum in `_display_bucket` stays correct
because the day form still shows minutes. Do not change that logic.

### 3. Deliberately out of scope (do not change)

- `src/sase/ace/hooks/timestamps.py::format_duration` (`1h2m3s`): its output is
  persisted in ChangeSpec chat/hook lines. `src/sase/ace/display.py` and
  `src/sase/ace/tui/widgets/stitches_builder.py` parse it back with `\d+[hms]+`, and
  `tests/test_hypothesis_property.py` round-trips it. A `d` unit would break that
  parsing.
- `src/sase/ace/tui/modals/wait_modal_values.py::_format_duration_token`: it emits
  `%wait` directive tokens, and `src/sase/macro/_directive_time.py` parses them with no
  day unit.
- Seconds-bearing or clock formats: `src/sase/agents/_wait_render_plain.py`,
  `src/sase/agents/_wait_live_rows.py`, `src/sase/output.py`, and
  `src/sase/ace/tui/widgets/prompt_panel/_agent_questions_render.py::_short_duration`.
- Single-unit or relative-age vocabularies (`71h`, `3h ago`, `5d ago`), for example
  `src/sase/tool/view_vocabulary.py`.
- Formatters that already show days: `_usage_indicator_format.py`, `_override_pill.py`,
  `core/runner_slots/_capacity_view.py`, and `telemetry/render/axis.py`.

> [!decision] spaced_formats = include Also give these space-separated formatters a
> leading day unit once the total reaches 86 400 s, keeping each one's existing spacing
> and seconds: `<D>d <H>h <M>m <S>s`, or `<D>d <H>h <M>m` for the provider one:
> `src/sase/ace/tui/widgets/_axe_dashboard_render.py::format_uptime`,
> `src/sase/monitor/_supervise_shared.py::format_duration`,
> `src/sase/monitor/_proc_adapter_artifacts.py::_format_duration`,
> `src/sase/procs/supervisor.py::_format_duration`,
> `src/sase/turns/prompt.py::format_shell_duration`, and
> `src/sase/llm_provider/_registry_routing.py::_format_duration`. Add a small sibling
> helper to `duration_presentation.py` rather than duplicating the arithmetic, and add
> one ≥1-day test per formatter. Under `skip`, leave all of these untouched.

## Tests

- New `tests/test_duration_presentation.py` for the helper:
  - The 86 399 / 86 400 boundary (the caller-side check is exercised through
    `format_compact_duration`).
  - Every `pad` × `trim_zero` combination, including `1d`, `2d04h`, `2d00h05m`, and
    `1d00h00m` (or their `bare` / unpadded equivalents, per `hour_padding`).
  - Multi-digit days (`12d03h07m`).
  - The screenshot values: 160 440 s → `1d20h34m` and 190 260 s → `2d04h51m` (`2d4h51m`
    under `bare`).
- `tests/test_agent_model.py`: add `test_format_compact_duration_days`, which also
  asserts that `86_399` still renders `23h59m`, and a day case for
  `Agent.duration_display`.
- Add one ≥1-day case per migrated formatter in that formatter's existing test module,
  creating a test only where none exists:
  - `tests/test_models_panel_duration.py`
  - `tests/test_alias_history_rendering.py`
  - `tests/tool/test_routing.py`
  - `tests/tool/test_receipt_report.py` / `tests/tool/test_receipts.py`
  - the running-listing tests (for example `tests/test_running_agents_snapshot.py`, or a
    focused new test of `sase.agent._running_listing_common.format_duration`)
- Do not edit `tests/test_hooks_core.py`'s `24h0m0s` / `24h0m` expectations. They cover
  the out-of-scope hooks formatter and must keep passing unchanged.

## Docs

Update `docs/reference/tui/agent-row-glyphs.md`, in the runtime-suffix paragraph that
starts "The right-hand edge of each row carries a runtime suffix". Add one sentence
stating the elapsed format: `45s`, `4m32s`, `2h05m`, and from 24 hours on `1d20h34m`,
with the example spelled per `hour_padding`. This is a behavior change to an existing
feature, so it belongs on its Reference page. Read the `docs_writing.md` reference
memory first, and touch no other docs page. Do not hand-edit `CHANGELOG.md`, which is
generated by release-please.

## Verification

1. `just fmt`, then `sase tool run check`. Fix anything it reports, including symvision.
   The new helper must be imported by its callers, not left unused.
2. Visual goldens: no PNG fixture is known to render a ≥24h duration, but this is
   unconfirmed. Run `just test-visual` (check-only) through `/sase_monitor` with the
   `TESTING` / `TESTED` pair.
   - If it reports drift, inspect the report. Drift should appear only on runtime or age
     text that crosses 24h. If so, regenerate those goldens with
     `just fix-tui-screenshots -- <selectors>` and inspect them.
   - Any other drift is a regression to fix, not a golden to accept.
3. Optionally sanity-check one live surface by rendering
   `format_compact_duration(160_440)` in a Python one-liner. Do not reinstall globally.

## Acceptance criteria

- The agent-list runtime column, the clan header span, and `sase agent list` render
  `1d20h34m` / `2d04h51m` style durations at ≥24h. Spelling follows `hour_padding`.
- Every in-scope formatter's output for totals below 86 400 s is unchanged, and existing
  sub-day tests pass untouched.
- The hooks/ChangeSpec duration, the `%wait` token formatter, and the already-day-aware
  chips are unchanged. Under `spaced_formats=skip`, so are the spaced formatters.
- `sase tool run check` passes, and any visual-golden drift is limited to ≥24h duration
  text and has been inspected.
