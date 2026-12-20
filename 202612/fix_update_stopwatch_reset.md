---
tier: tale
title: Restart the updates-badge stopwatch at 0:00 for every new update
goal:
  Every new update's badge stopwatch starts at 0:00 instead of inheriting an earlier
  update's start time.
size: small
proposed_by: bbugyi200.athena.1p5
proposed_with: claude/opus
create_time: 2026-12-20 09:51:15
status: wip
---

# Fix: the updates-badge stopwatch must start at 0:00 for every new update

Bob task `^fix-update-indicator-stopwatch` ("Fix the update indicator stopwatch so it
always starts at 0!"). The attached screenshot shows `updates: ⚙ 23:19` right after a
`,U` update started.

## Evidence

`~/.sase/logs/update_runs.jsonl` on athena for 2026-12-20:

| stage | proc type              | started  | finished |
| ----- | ---------------------- | -------- | -------- |
| plan  | `update-preview`       | 09:20:40 | 09:21:02 |
| plan  | `update-preview`       | 09:43:44 | 09:43:53 |
| apply | `comprehensive-update` | 09:43:53 | 09:44:05 |

`09:44:00 − 09:20:41 ≈ 23:19`. The 09:43 update inherited the start time of the
unrelated, plan-only 09:20 preview from earlier in the same TUI session.

Reproduced against the current tree. An `UpdatesAvailableIndicator` with an injected
clock is given a preview at `1000`, then `set_running(())` at `1022`, then a new preview
at `2400` with the clock at `2400`. It renders `' ⚙  23:20 '`, and
`_stopwatch_view.started_at == 1000.0`.

## Root cause

`UpdatesAvailableIndicator._refresh_state`
(`src/sase/ace/tui/widgets/updates_indicator.py`) calls
`self._stopwatch.observe(self._running_runs, now)` only inside
`if self.gear_state == "updating":`. That gear is shown only while the run set is
non-empty. So when the update lane empties, `set_running(())` refreshes with a
non-updating gear, and the stopwatch never sees the empty set.

`UpdateStopwatch.observe` (`src/sase/ace/tui/update_stopwatch.py`) ends an episode only
in its empty-input branch. That branch clears `_runs`, `_episode_start` and `_held`, and
records `_idle_since`, `_last_stages` and `_last_episode_start`. The widget never
reaches it, so `_runs` keeps the finished rows. On the next update, `observe(new_runs)`
takes the "lane never went empty" path and keeps the old `_episode_start`. As a result,
every update after the first in a TUI session counts from the start of the first
episode.

The same missing transition causes two other bugs:

- **The plan→apply grace bridge never runs through the widget.** It only "works" by
  accident, because nothing is ever reset.
- **Held ETA deadlines carry across episodes.** `_held` is only pruned by identity, so a
  reused identity could inherit a stale deadline.

## Changes

1. **Feed every run-set change to the stopwatch**
   (`src/sase/ace/tui/widgets/updates_indicator.py`, `_refresh_state`).
   - Call `self._stopwatch.observe(self._running_runs, now)` on every refresh, whatever
     the gear state. Keep it wrapped in the existing `try/except`.
   - Still compute `view = self._stopwatch.view(now)` only when
     `self.gear_state == "updating"`, and leave `view` as `None` otherwise.
   - Effect: the moment `set_running(())` fires, the stopwatch goes idle. The next
     update then starts a fresh episode at its oldest row's `started_at`, so the first
     paint shows `0:00` (plus observer latency).
   - Repeated idle refreshes from `set_available`, `set_restart_pending` and
     `set_last_failure` stay harmless no-ops, because `observe(())` sets `_idle_since`
     only once and `_runs` is already empty.
   - Keep the existing `self._stopwatch.set_history(None)` reset in `set_running`
     unchanged. Keep the tick timer and its start/stop logic unchanged.
   - Optionally, update the `_refresh_state` docstring or add a one-line comment. It
     should say the stopwatch must observe the empty set too, or the next update
     inherits the old episode.

2. **Do not change `UpdateStopwatch` semantics.** Its contract is intended and pinned by
   `tests/ace/tui/test_update_stopwatch.py`, including
   `test_reused_proc_id_with_new_start_rekeys` and
   `test_plan_empty_apply_within_grace_bridges`:
   - An episode continues while the lane never empties.
   - A plan stage followed within `EPISODE_GRACE_SECONDS` (5 s) by an apply row shares
     one clock.

   So a `,U` run starts at `0:00` when its preview starts and keeps counting through its
   apply. That is the "always starts at 0" behavior this task asks for. Do not add
   identity- or time-gap heuristics to the model.

3. **Add regression tests** in `tests/test_updates_indicator.py`. Reuse the file's
   existing `_run(...)` helper, `_indicator_with_clock`, and the mutable-clock pattern
   from `test_stopwatch_overtime_renders_solid_pill`.
   - **`test_stopwatch_restarts_at_zero_for_next_update`** (the bug's exact shape):
     - Set a plan-stage `update-preview` run starting at `1000`.
     - Advance the clock to `1022`, then call `set_running(())`.
     - Advance the clock to `2400`, then set a new run (new identity) with
       `started_at=2400.0`.
     - Assert that the body contains `0:00`, that `_stopwatch_view.started_at` is
       `2400.0`, and that the tooltip says `Running 0s`.
     - Optionally, advance to `2407` and tick (`_on_stopwatch_tick()`), then assert
       `0:07`.
   - **`test_stopwatch_plan_then_apply_within_grace_shares_one_clock`** proves the
     bridge now works end to end through the widget:
     - Set a plan run at `1000`, then `set_running(())` at `1004`.
     - Then set an apply run (`comprehensive-update` profile) at `1005`.
     - Assert `_stopwatch_view.started_at == 1000.0`.
   - **`test_stopwatch_does_not_carry_estimate_into_next_update`**:
     - Start apply run A at `1000` and deliver history that makes a `~7m` target, using
       the same `UpdateRunHistory` as the existing on-track test.
     - Go idle, then start a new apply run B with the same profile at `5000`, with the
       clock at `5000`, and deliver the history again.
     - Assert the body shows `0:00 / ~7m` with no overtime state. The tooltip must not
       say `Taking longer than`.
     - Assert `_stopwatch_view.started_at == 5000.0`.

   Keep the existing tests green. In particular,
   `test_stopwatch_tooltip_per_state_lines` already clears and re-sets running, and it
   must still pass.

4. **Docs: no change.** `docs/reference/tui/updates-tab.md` already says the pill
   "counts up from the moment the update started", which matches the fixed behavior.

## Out of scope

- Rust core: the stopwatch is presentation-only TUI state, so no `sase-core` change.
- PNG visual goldens: a freshly constructed indicator paints the same as before. Do not
  regenerate goldens. If
  `tests/ace/tui/visual/test_ace_png_snapshots_updates_indicator.py` changes, stop and
  investigate instead.

## Verification

- `.venv/bin/python -m pytest tests/test_updates_indicator.py tests/ace/tui/test_update_stopwatch.py tests/ace/tui/test_update_attempt_state.py -q`
  passes. Each new test must fail on the pre-fix tree, so confirm this by temporarily
  stashing the widget change or by reasoning from the reproduction above.
- `sase tool run check` passes. Per `decisions:guarded-recipes`, run the wrapped form
  rather than a raw `just check`. Per `decisions:check-full-is-explicit`, do not run
  `just check-full`.
