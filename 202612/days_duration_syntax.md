---
tier: tale
size: small
title: Accept day units in every TUI custom duration prompt
goal:
  Typing a day duration such as `30d` or `1d12h` works in every sase TUI prompt that
  takes a custom duration, and the prompts' hints, errors, and toasts say so.
proposed_by: bbugyi200.athena.1me
proposed_with: claude/opus
create_time: 2026-12-13 14:59:18
status: wip
---

# Accept day units in every TUI custom duration prompt

## Context

This completes the `^days-syntax-for-duration` task in Bryan's `sase.md` note: "Add
support for `<N>d` syntax to custom duration prompt(s) in TUI!"

The recording attached to the task shows the problem in Launch Control's **Override
Duration** modal for `@large`. Bryan presses `c`, types `30d`, and gets
`Invalid duration: invalid duration: '30d'`. Retyping it as `720h` works, and the toast
then says the override lasts "for 30d". The TUI prints day units that it refuses to
read.

There are four custom duration inputs in the TUI, and three reject days today (confirmed
by running each parser on `30d` and `1d12h`):

| Prompt                                                                                                                       | Parser                                                         | `30d` today |
| ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- | ----------- |
| `DurationPickerModal`: alias override, default effort, runner limit, provider disable (hard and soft), and provider priority | `parse_override_duration` in `llm_provider/temporary_override` | rejected    |
| `SnoozeDurationModal`: single and bulk notification snooze                                                                   | `parse_duration` in `macro/_directive_time`                    | rejected    |
| Wait modal, **Time** field                                                                                                   | `parse_duration` in `macro/_directive_time`                    | rejected    |
| `BeadSnoozeModal`                                                                                                            | `bead/snooze_time`, which strips a leading `<N>d` itself       | accepted    |

## Approach

Widen the two existing parsers instead of adding a third. One day is always 86,400
seconds. Everything accepted today keeps its meaning, including bare integers as minutes
in the override prompts.

### `%wait(time=2d)` becomes valid too

This reaches slightly past the TUI, and it is deliberate. The Wait modal writes its Time
token verbatim into the agent's prompt as `%wait(time=<token>)` and relaunches the
agent. If only the modal accepted `2d`, the relaunch would fail on the directive. The
field and the directive must therefore share one grammar, so `%wait(time=2d)` and
`#t:2d` start working as well. Both are errors today, so no working prompt changes
meaning. `parse_duration` is only ever given `time=` values and snooze text, never
something that could be an agent name.

### No `sase-core` change

The Rust core passes `%wait(time=...)` through as an unvalidated string, and the two
parsers being widened already live in Python. This adds a unit to existing grammars and
does not move or duplicate a core operation, so it stays within
`decisions:rust-core-required`.

## Changes

### 1. Parsers

- `src/sase/llm_provider/temporary_override.py`: add `d` to `_DURATION_UNITS` and to
  both duration regexes, and update the `parse_override_duration` docstring.
- `src/sase/macro/_directive_time.py`: add an optional leading day group to
  `_DURATION_RE` and to the total in `parse_duration`. Units stay in strict
  `d > h > m > s` order, each used at most once. Update the docstrings.
- `src/sase/bead/snooze_time.py`: delete `_LEADING_DAYS_RE` and the manual day stripping
  in `_parse_snooze_duration`, because the shared parser now covers it. Correct the
  module docstring, which says this module widens the shared vocabulary with days.
  Accepted bead snooze input does not change. `0d` is still refused, now with the more
  accurate "must be positive" message.

### 2. Prompt text

`DurationChoiceModal` rows have 48 usable columns in the narrowest container, and the
current hint fills all 48. Use the wording below, which fits. Simply inserting "days, "
into the current sentence would wrap it.

- `duration_choice_modal.py`: change the custom row hint to
  `Enter minutes, hours, days, or a mix.`
- `models_panel_duration.py`: change the default placeholder to
  `e.g., 30m, 2h, 1d12h, until cleared`.
- `models_panel_provider_rendering.py`: delete the three `custom_placeholder=` arguments
  that repeat the old default, so the text lives in one place.
- `snooze_duration_modal.py`: change the placeholder to `e.g., 30m, 2h, 1d12h`.
- Use `Invalid duration - try '30m', '2h', '1d12h'.` as the error in both
  `_parse_snooze_custom` and `_parse_override_custom`. This also removes the doubled
  "Invalid duration: invalid duration:" prefix seen in the recording.
- `wait_modal.py` and `wait_modal_values.py`: add `2d` to the Time placeholder and to
  the empty-field example line.
- `src/sase/macros/t.md`: add `2d` to the duration examples in the input description.

### 3. Output that should match what was typed

- `_format_delta` in `notification_modal_snooze_actions.py` would report a `3d` snooze
  as "Snoozed for 72h". For totals of at least one day, use
  `format_day_hour_minute(..., trim_zero=True)` from `sase.duration_presentation`, as
  the override toast already does.
- `_format_duration_token` in `wait_modal_values.py` refills the Wait modal's Time field
  from stored seconds, so a saved `2d` would come back as `48h`. Emit a day part here.
  It must stay lossless and parseable, seconds included (`86405` becomes `1d5s`), so do
  not use the presentation helper, which drops seconds.

### 4. Docs

Update existing Reference pages only:

- `docs/reference/providers/routing.md`, "Duration Parsing": add `d` with an example.
- `docs/reference/tui/launch-control-overrides.md`: add a day example to the custom
  duration list.
- `docs/reference/macros/directive-launch.md`: the `time=` format becomes `XdYhZmWs`,
  with a `%wait(time=2d)` example.
- `docs/reference/automation/notifications.md`, "Mute and Snooze": mention the custom
  duration choice, which the page omits today, with a day example.

## Tests

- `tests/llm_provider/test_temporary_override.py`: `1d` is currently listed as
  **invalid**, so move it to the valid cases. Add `30d`, `1d12h`, and `1d 12h`. Add
  `0d`, `1.5d`, `d`, and `2w` as invalid.
- `tests/test_directives_time_parsing.py`: add `2d`, `1d12h`, `1d2h3m4s`, and `0d`
  (zero). Wrong order (`12h1d`) and a repeated unit (`1d1d`) return `None`.
- `tests/test_directives_time.py`: `%wait(time=2d)` sets `wait_duration` to `172800.0`.
- `tests/test_models_panel_duration.py`: a pilot test that replays the recording. Press
  `c`, type `30d`, press Enter, and expect `RelativeOverrideDuration(2592000.0)`. A
  second case submits bad text and expects the new inline error with the modal still
  open.
- `tests/test_notification_snooze_modal.py`: custom `3d` dismisses with
  `timedelta(days=3)`, and the toast text for three days reads `3d`. Sub-day toast text
  is unchanged.
- `tests/ace/tui/test_wait_modal.py`: `2d` validates, stored seconds refill as `2d`,
  `1d12h`, and `1d5s`, and each refilled token parses back to the same number of
  seconds.
- `tests/test_bead/test_snooze_time.py`: add `0d` to the unusable inputs. The existing
  cases must pass unmodified, which shows the bead refactor changed nothing else.

## Verification

1. Run `just install-venv` if the virtualenv is stale, then `just fix`, which also
   regenerates any docs derived from `t.md`.
2. Run the test files listed above.
3. Run `just fix-tui-screenshots` with selectors for
   `test_ace_png_snapshots_models_panel_modals_duration.py` and the two Wait modal tests
   in `test_ace_png_snapshots_agents_modals.py`. Expect five goldens to change: the four
   duration pickers (the hint row) and `wait_modal_beads_focused_100x32` (the empty Time
   field's examples). `wait_modal_100x32` has `5m` filled in and should stay identical.
   Inspect the report and every changed image, and confirm that only the hint text
   differs and that nothing wraps or clips.
4. Run `sase tool run check`.

## Out of scope

- Week units, and fractional values such as `1.5d`.
- Duration grammars that no TUI prompt uses: the CLI's `-t`-style flags, `%proc`
  timeouts, and `%hold(ttl=)`, which is capped at 12 hours anyway.
- The existing overflow error on absurd values such as `9999999999999h`.
- Editing the Obsidian note. Bryan closes the task himself.
