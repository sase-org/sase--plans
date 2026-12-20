---
tier: tale
title: "Updates stopwatch: elapsed clock and history-based ETA on the updates badge"
goal:
  While SASE updates, the top-bar updates badge shows how long the update has run and,
  once this machine's own update history supports it, about how long it will take in
  total.
size: medium
decisions:
  eta_form:
    ask: Once an estimate exists, what should the stopwatch pair its elapsed time with?
    choices:
      total: Show `2:14 / ~7m` so the fill completes at the printed total
      remaining: Show `2:14 · ~5m left` for a wider countdown that changes width
      clock: Show `2:14 → 14:33` for the local finish time without a duration to compare
    default: total
    why:
      The total matches the fill and the tooltip gives both time left and local finish
      time
    answer: total
  progress_fill:
    ask:
      Should the stopwatch pill fill with the gear's lime as the update approaches its
      estimate?
    choices:
      fill:
        Lime grows out of the green gear through the pill and goes solid at the usual
        finish
      plain: Keep lime text on moss and turn the estimate caution orange in overtime
    default: fill
    why:
      Reuses the badge's two tones, adds no hue, and reads by lightness under color
      blindness
    answer: fill
proposed_by: bbugyi200.athena.1oz--review
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 08:09:26
status: wip
---

# Updates stopwatch: elapsed clock and history-based ETA on the `updates:` badge

## Goal

While SASE is updating, the top-bar `updates:` badge shows only a green `⚙` gear inset,
so the user cannot tell how long they have been waiting or how much longer it will take.
Add a stopwatch to the right of the green gear that:

1. counts up from the moment the user's update started (`0:07`, `2:14`, `1:02:03`), and
2. once this machine's own update history can predict this kind of run, shows the
   expected total (`2:14 / ~7m`) and fills with lime as the run approaches it.

The feature has to be intuitive (explained by its own tooltip), reliable (never shows a
guess that history does not support, never jitters the top bar, never resets in the
middle of what the user sees as one update), and beautiful (it reuses the badge's own
two-tone language).

## Evidence that shaped the design

On athena, `~/.sase/logs/dev_update.jsonl.1` and `dev_update.jsonl` contained 142
successful updates and one failure from Nov 28 through Dec 20, 2026 at 07:52 local. The
86 Rust prebuild hits took a median 5.5 s (p90 13 s). The 56 misses took a median 366 s
(p90 541 s, max 1447 s). The core package was already current for 24 misses (23 commit
mismatches and one rustc mismatch). A single average or the `core` tag alone would be a
poor guide.

The backtest replayed successes in file order as one profile, using the preceding 20
durations and 0.5 s ticks from t=0. Of 122 trials, 31 lasted over 60 s. The proposed p75
gave 29 of those an ETA, first shown a median 16.5 s in. Among those 29 the median
actual/target was 0.83 and p90 was 1.34. Ten shorter runs also received minutes-long
estimates before finishing quickly. This is calibration on the dev-update leg alone. The
badge learns from its own apply runs.

Across the 122 trials, p75 had zero target changes and eight finishes past the final
target. A median target gave three changes and twelve late finishes. **Gate before
rounding.** Rounding first let short estimates pass as `~10s` at t=0 and produced ten
target changes.

## Governing decisions

- `decisions:rust-core-required`: the update lane is ACE-local (session workers and
  durable procs observed by one TUI), and its existing attempt journal
  (`src/sase/ace/update_attempts.py`) is Python. No CLI, web, or editor frontend shows
  this ETA, so the history and estimator stay in Python beside that journal. **Reopen**
  and move both into `sase-core` if `sase update` or another frontend starts showing
  update ETAs.
- Follow the recording precedent of `decisions:record-before-admit`. The badge uses only
  recorded local samples and the estimate is advisory. ToolRun admission is unchanged.
- Follow `decisions:check-full-is-explicit` and `decisions:guarded-recipes` for
  verification.

## UX specification

All colors come from `src/sase/ace/tui/widgets/update_accents.py`: moss surface
`UPDATES_SURFACE` `#244A14`, lime `UPDATES_ACCENT` `#AFFF87`, dark ink `#1a1a1a`. No new
hue is introduced.

Anatomy while the gear is green (`gear_state == "updating"`):

```
updates: [ ⚙ ][ 2:14 / ~7m ][ ⬆ 3 ][ core ][ CLI ⬆ 1 ]
          gear   clock pill   (existing segments, unchanged)
```

- **Gear inset**: unchanged (`⚙`, bold dark ink on lime).
- **Clock pill**: immediately after the gear. Text is `{elapsed}` or
  `{elapsed} / ~{target}`, bold lime ink on the moss surface. With
  `progress_fill = fill`, the first `floor(f × cells)` cells of the pill (f =
  `min(1, episode_elapsed / episode_target)`) render bold dark ink on lime, the same
  style as the gear, so the lime visibly grows out of the gear. When `f ≥ 1` every cell
  is filled.
- **Elapsed format** uses `m:ss` below one hour and `h:mm:ss` from one hour. Mirror the
  integer-second formatting of `format_span` in `src/sase/update_progress/styles.py`.
  The TUI startup budget explicitly defers the `sase.update_progress` package.
- **Target format** rounds up in 5 s steps below 60 s (`~45s`), whole minutes below 1 h
  (`~7m`) and 5 min steps thereafter (`~1h05m`). Choose the display unit after rounding
  so 59 s reads `~1m`.

> [!decision] eta_form = total The pill reads `2:14 / ~7m`. With `remaining`, the pill
> reads `2:14 · ~5m left` (remaining = target − elapsed, rounded up with the same rules)
> and overtime reads `8:20 · past ~8m`. With `clock`, the pill reads `2:14 → 14:33`
> (local `%H:%M`) and overtime keeps that text. The fill fraction is the same in every
> form.

> [!decision] progress_fill = fill With `plain`, skip the fill entirely. Overtime then
> renders the target text in `UPDATE_CAUTION_ACCENT` ink instead of the full lime fill.
> Everything else is unchanged.

States (one "episode" = what the user experiences as one update, defined below):

| State                                          | Pill                       | Tooltip third line (guidance; polish the copy)                            |
| ---------------------------------------------- | -------------------------- | ------------------------------------------------------------------------- |
| planning (any running row is the `plan` stage) | `0:03`, no fill            | `Planning the update. An estimate may appear during installation.`        |
| loading (history not delivered yet)            | `0:01`, no fill            | `Loading this machine's update history…`                                  |
| too few (< 3 usable samples)                   | `0:07`, no fill            | `Only 1 similar install here ran longer than 7s. Need 3 to estimate.`     |
| too varied (spread gate fails)                 | `0:07`, no fill            | `Similar updates here vary too much to predict.`                          |
| soon (raw p75 leaves < 10 s)                   | `0:02`, no fill            | `Similar installs here usually finish within another ~10s.`               |
| on track                                       | `2:14 / ~7m`, partial fill | `~5m left · around 14:33 · based on 12 similar installs on this machine.` |
| overtime (target passed, no new estimate)      | `8:20 / ~8m`, solid lime   | `Taking longer than the ~8m estimate.`                                    |

The count is the conditional pool size at estimation, with singular/plural wording.
Compare against install elapsed time even when the episode includes planning. For
`soon`, round the raw time left up to 5 s steps for the tooltip only. While updating,
keep the existing first line (`Update in progress: <label>` or
`N updates in progress: …`), add `Running 2m14s · since 14:26:03` as the second line,
the state line third, then the existing `Click to watch it in the Procs tab.` plus the
availability sentence. Yellow and red gears and the not-updating badge are unchanged and
show no stopwatch.

## Estimator model (pure, deterministic)

Named constants (module-level, documented):

- `HISTORY_WINDOW = 20`: most recent successful `apply`-stage runs per profile.
- `MIN_SAMPLES = 3`: minimum size of the conditional pool.
- `SPREAD_LIMIT = 2.0`: the pool's p75 must be ≤ 2 × its p25 (nearest-rank quantiles).
- `TARGET_QUANTILE = 0.75`: the target is "usually done by", not a coin flip.
- `MIN_USEFUL_REMAINING_SECONDS = 10.0` applies to unrounded remaining time.
- `EPISODE_GRACE_SECONDS = 5.0` and `TICK_SECONDS = 0.5` (see below).

**Profile key**: `update_run_profile(proc_type, cl_name, label) -> str` =
`f"{proc_type}|{cl_name or label}"`. For example
`comprehensive-update|sase + agent CLIs` (the `,U` everything scope),
`comprehensive-update|sase`, `update-preview|everything`. Reuse the existing stage rule
(`update-preview` → `plan`, everything else → `apply`) by extracting it from
`new_update_attempt` into a shared helper.

**Estimate** for one running apply-stage run with elapsed
`t = max(0, now − run.started_at)`. Nearest rank uses sorted index `ceil(q × n) − 1`.

1. `pool = [d for d in samples(profile) if d > t]` keeps only installs that outlasted
   the current elapsed time. This lets the fast mode fall out of the estimate.
2. `len(pool) < MIN_SAMPLES` → `too_few`.
3. `p75 > SPREAD_LIMIT × p25` → `too_varied`.
4. `p75 − t < MIN_USEFUL_REMAINING_SECONDS` → `soon`. Carry the raw p75 for the tooltip
   only. None of these three states adopts a target.
5. Return the raw p75 and pool size. The stopwatch adds the time already spent before
   this install started, then rounds **once** to the displayed episode total
   `round_up_target(run.started_at − episode_started_at + p75)`. For example, 3 s of
   planning and a 372 s p75 give a 420 s total. The fill, countdown and local finish all
   use that same deadline, `episode_started_at + 420`.

**Hold rule**. Hold each run's deadline and sample count through `now ≤ deadline`.
Evaluate unestimated and expired runs once per tick. After expiry, adopt a later
deadline only if all gates pass. Otherwise retain the previous deadline and count and
mark the run `overtime`, including when the new result is `soon`.

**Episode continuity**. Start at the oldest active row's `started_at`. Keep this origin
while the lane stays active. On transition to empty, hide the pill, clear run targets
and stamp `idle_since` once. Bridge a gap of at most 5 s only from preview to the
corresponding comprehensive apply. Start fresh for unrelated runs, retries or longer
gaps. Clear `idle_since` on resumption. Clamp negative elapsed to zero.

`,U` opens the panel. `,E` or an uppercase scope choice auto-approves a runnable
preview, while lowercase choices wait for confirmation. In both cases
`_on_session_worker_completed` removes the preview and refreshes the badge before
`_on_update_preview_complete` can submit the install. Match the scope pairs in
`plugins_browser_comprehensive_update_execution.py` (`everything` → `sase + agent CLIs`,
`sase` → `sase`, `providers` → `agent CLIs`).

**Concurrent runs**. Planning takes precedence, then loading. Show a combined target
only when every active apply has one. Use the latest held deadline and its sample count.
The episode is overtime only after **that** deadline, so an earlier overdue install
cannot turn a partial fill into an overtime display. If a target is missing, keep
elapsed alone and explain the blocker (`too_few`, then `too_varied`, then `soon`). Scope
that explanation to the affected install, especially when another may run longer.

## Implementation

### 1. Pure model: `src/sase/ace/_update_runs_model.py` (new, stdlib only)

Mirror the existing `_update_attempts_model.py` / `update_attempts.py` split:

- `update_run_profile(...)` and the constants above. Keep the shared
  `update_stage_for(proc_type)` beside `UpdateStage` in `_update_attempts_model.py` so
  the existing journal need not import the estimator at startup.
- `UpdateRunRecord` (frozen): `attempt_id`, `profile`, `proc_type`, `label`, `stage`,
  `started_at`, `finished_at`, `duration_seconds`, `outcome` (`"success" | "failed"`),
  plus a JSON codec (`schema: 1`). Ignore unknown keys. Reject malformed lines, foreign
  schemas, non-finite numbers and durations outside `0 < seconds ≤ 86400` on read as
  well as write, so a damaged row cannot poison quantiles or crash rounding.
- `UpdateRunHistory` (frozen): successful apply-stage durations per profile, newest
  first, capped at `HISTORY_WINDOW`; `samples(profile)`; `from_records(records)`.
- `nearest_rank(values, q)`, `round_up_target(seconds)`, `format_target(seconds)`, and
  `estimate_run(samples, elapsed) -> RunEstimate` (raw p75 for `soon` or `ok`, otherwise
  `None`, plus `sample_count` and a reason in `too_few | too_varied | soon | ok`).

### 2. History I/O: `src/sase/ace/update_runs.py` (new; blocking, worker threads only)

- `update_runs_path()` = `sase_subdir("logs") / "update_runs.jsonl"`, with a module
  override for tests like `DEV_UPDATE_JOURNAL`.
- `record_update_run(attempt, *, success, finished_at)`: appends one record through
  `sase.logs._bounded.append_jsonl_record` (`max_bytes = 512 KiB`, one rotated `.1`
  segment). Use a short, finite outer `log_file_lock(path, timeout=...)` from that
  module. Its nested append reuses the lock. A busy lock must never stall completion
  indefinitely. Treat errors as best effort and log at debug.
- `load_update_run_history() -> UpdateRunHistory` snapshots `.1` then the current
  segment under the same short lock to avoid racing rotation. A missing segment is
  normal, especially before the first rotation. Read the other segment independently.
  Parse after releasing the lock, skipping bad lines. Return empty on other I/O errors.
  Select the newest 20 successful applies per profile by finish time, since concurrent
  workers can append out of order.
- Call `record_update_run` from `settle_update_attempt` in
  `src/sase/ace/update_attempts.py`, after the journal write, with the same `now`. Both
  settle paths go through it: the session-worker body
  (`settle_update_attempt_for_result`) and the durable/worker-error path
  (`_schedule_update_attempt_settle`). Collisions already skip settle and must stay
  unrecorded. Import `update_runs` lazily after `_apply_atomically` releases its lock.
  Guard the import and append so a history failure still returns the original journal
  view and never prevents the session worker's completion or restart.
- Add `profile: str = ""` to the in-memory `UpdateAttempt` (not to the persisted
  `_InFlightUpdate` marker or the `update_attempts.json` codec) and a `profile=` keyword
  to `new_update_attempt`. `update_attempt_for` in
  `src/sase/ace/tui/update_attempt_tracking.py` fills it from the row. An empty profile
  falls back to `update_run_profile(proc_type, "", label)`.

### 3. Stopwatch state: `src/sase/ace/tui/update_stopwatch.py` (new)

- `RunningUpdate` (frozen) carries `identity` (proc id), `label`, `profile`, `stage` and
  `started_at` (epoch seconds). Key held estimates by identity, start and profile.
  Session worker proc ids can be reused and a pending durable row can change profile
  when the store row replaces it.
- `UpdateStopwatch` (small mutable holder owned by the badge): `observe(runs, now)`
  (episode + grace bookkeeping, prunes held targets of finished runs),
  `set_history(history | None)`, `view(now) -> StopwatchView | None`. Applies the
  estimate/hold rules from the model.
- `StopwatchView` (frozen): `started_at`, `elapsed`, `target` (`float | None`),
  `expected_finish_at`, `fraction`, `overtime`, `reason`
  (`planning | loading | too_few | too_varied | soon | ok | overtime`), `sample_count`,
  the affected run's label and install elapsed time for explanations, and the `soon`
  hint. Express `target` in episode seconds and `expected_finish_at` in epoch seconds.
  With no target, use zero fill.
- `build_clock_pill(view, *, eta_form, progress_fill) -> Text` and
  `stopwatch_tooltip_lines(view) -> tuple[str, str]` (the "Running …" line and the state
  line, using `sase.core.time.format_local` for clock times).
- Keep the module I/O-free. Use type-only imports and defer the stopwatch and the
  estimator until there is an update row. An empty observer snapshot and the badge
  constructor must stay cheap. Resolve formatting dependencies before the first tick.

### 4. Badge: `src/sase/ace/tui/widgets/updates_indicator.py`

- Replace `set_running(labels)` with `set_running(runs: Sequence[RunningUpdate])`. It
  still no-ops on an equal tuple, and `running_count` and the label list derive from the
  runs. Update the one production caller and the tests.
- Add `set_run_history(history)` and an injectable clock defaulting to `time.time`. The
  mounted PNG harness must be able to pin the badge's clock before setting runs. Clear
  history on transition to idle so the next install cannot adopt and hold an old
  estimate while fresh history is loading. Keep the episode grace state separate.
- `_build_content` inserts the clock pill right after the gear only when the gear is
  `updating`. `_build_tooltip` adds the two stopwatch lines after the first line.
- Start one `set_interval(TICK_SECONDS, …)` timer on entering `updating` while mounted
  or mounting with runs already set. Stop on leaving `updating` and on unmount. Make
  start/stop idempotent, following `widgets/decks/tool_runs/widget_live.py`. Keep the
  callback thin and synchronous (`tui_perf.md` rule 2). In `_refresh_state` sample the
  clock once and share one view between body and tooltip. Delayed ticks catch up from
  timestamps. Never count ticks. Keep the existing body and tooltip equality checks.
- Same-width repaints must skip the layout pass: in
  `src/sase/ace/tui/widgets/top_bar_group.py`, give `_store_content` a `layout` flag and
  have `_set_body` pass `layout=False` when visibility and both cell widths are
  unchanged (Textual 8's `Static.update(content, layout=False)`). Keep the unmounted
  storage path and default to `layout=True` for density changes.

### 5. Top-bar refit on width change: `src/sase/ace/tui/widgets/top_bar.py`

`TopBarIndicators.sync_top_bar_groups` caches on `(visible, density)` only, so a group
that widens while it stays visible never triggers a density refit. That is today's
latent bug for `⬆ 9 → ⬆ 10`, and it affects the pill when the ETA appears or clears.
Include the cluster's `full_cells` and `compact_cells` in the cache key. Refit on growth
and shrinkage, including digit changes, and skip refits for same-width ticks.

### 6. App wiring

- `ProcObserverActionsMixin._update_proc_indicator`
  (`src/sase/ace/tui/actions/_proc_action_observer.py`): build `RunningUpdate`s from
  `lanes.update_rows` with a pure helper `running_update_for(row)` next to
  `update_attempt_for` in `update_attempt_tracking.py`, using
  `row.durable_proc_id or row.proc_id` and the profile/stage helpers. Pass them to
  `set_running`. Schedule one history load on each idle→running transition, independent
  of repeated observer snapshots.
- Share the start conversion between `running_update_for` and `update_attempt_for`. Both
  session workers (`local_now()`) and durable rows (`_proc_observer_store.py`) use naive
  configured wall time. Use `sase.core.time.parse_local(row.started_at)` to obtain an
  aware datetime before calling `.timestamp()`. A direct naive conversion uses the host
  zone and can shift both the clock and saved durations by hours.
- In `UpdateAttemptStateMixin` (`src/sase/ace/tui/actions/_update_attempt_state.py`),
  add `_schedule_update_run_history_load()`. Lazily import and call
  `load_update_run_history` in a `thread=True` worker. Deliver via `call_from_thread` to
  a UI callback that updates the current badge with `set_run_history`. Keep all
  scheduling state and widget mutations on the UI thread (`tui_perf.md` rules 1–2).
- Allow one load in flight. Invalidate its result on idle. If a new run starts in the
  meantime, coalesce requests into one pending refresh for the latest active run.
  Discard stale deliveries before applying history. Release the guard on completion or
  failed spawn and use empty history on read or spawn failure so an active badge leaves
  `loading`.

### 7. Docs

Before editing, read the `docs_writing.md` reference memory with `/sase_memory_read`.
Then extend the top-bar badge paragraph in `docs/reference/tui/updates-tab.md` with the
chosen pill format and fill, the tooltip, and when no estimate appears. At least three
similar successful installs here must have outlasted the current install, with limited
spread and at least 10 s predicted to go. State that history lives in
`~/.sase/logs/update_runs.jsonl`.

## Tests

- **Model** (`tests/ace/test_update_runs_model.py`): profile and stage helpers; codec
  round trip, malformed lines, and foreign schema. Quantiles and the rounding/format
  table (`44 s → ~45s`, `372 s → ~7m`, `3700 s → ~1h05m`). Every estimate reason. A
  bimodal fixture with 14 runs of 4–13 s and `[300, 330, 360, 420, 480, 540]` gives
  `too_varied` at t=0 and p75=480 at t=13. Check the exact sample, spread and time
  boundaries. At t=0, `[6, 7, 8]` gives `soon` even though 8 rounds to 10, while
  `[6, 7, 10]` passes. A run that outlasts most samples reports the surviving count.
- **Stopwatch** (`tests/ace/tui/test_update_stopwatch.py`): the hold rule (the target
  does not move until passed), escalation versus overtime including `soon` after expiry,
  and plan→empty→apply within the grace. Verify the 3 + 372 s example, an unrelated
  retry inside the grace, a longer gap and a reused proc id. Check `planning`,
  `loading`, mixed runs with a missing target, and an earlier run overdue while the
  latest deadline is still ahead. Check the chosen format and fill at 0 %, about 40 %
  and ≥ 100 %.
- **History I/O** (`tests/ace/test_update_runs.py`, tmp sase home): settling an attempt
  appends exactly one record, collisions append none, and failed and plan-stage records
  are written but excluded from samples. Cover current-only history, rotation, malformed
  and non-finite data among valid lines, the newest 20 per profile even with
  out-of-order appends, and a busy or unwritable log preserving the journal view.
- **Badge** (`tests/test_updates_indicator.py`): migrate the `set_running` tests to
  `RunningUpdate`; exact `render().plain` for planning, on-track and overtime; per-state
  tooltip lines, unchanged gear precedence and clicks. Cover mounting already running,
  delayed ticks, stopping and unmounting. Extend the no-I/O test to ticks and guard
  history access too. Exercise the partial fill in
  `tests/ace/tui/test_top_bar_palette.py` for contrast and non-dim ink.
- **Top bar** (`tests/ace/tui/test_top_bar_indicators.py`). At fixed terminal width
  cross full→compact→full as a visible badge gains and loses its clock. Same-width ticks
  must repaint with `layout=False` without a host refit.
- **Wiring**. Migrate `_FakeUpdatesIndicator` and its label assertions in
  `tests/ace/tui/test_proc_actions_session_workers_indicators.py`. Assert id, profile,
  stage, start and one load per transition. In
  `tests/ace/tui/test_update_attempt_tracking.py` replace the naive timestamp
  expectation and test both paths against a known epoch using `tz_divergence`. In
  `tests/ace/tui/test_update_attempt_state.py` simulate a delayed result spanning
  idle→running, a coalesced reload and spawn/read failures.
- **PNG snapshots** (`tests/ace/tui/visual/test_ace_png_snapshots_updates_indicator.py`,
  fixed clock and zone). Freeze observer updates while driving the badge as in
  `test_top_bar_indicators.py`. Add `updates_indicator_stopwatch_estimating`,
  `updates_indicator_stopwatch_progress` (about 40 % fill with `⬆ 3` beside it) and
  `updates_indicator_stopwatch_overtime`. Update both existing `updating` fixtures and
  their exact text waits before regenerating. Inspect each changed PNG for continuous
  gear-to-pill fill when selected, legibility and stable neighbors across equal widths.

## Verification

Read `ace.md`, `tui.md`, `tui_perf.md` and `tui_screenshot.md` before implementation.
Run `just fix-tui-screenshots` with selectors after `--` for the updates-indicator and
top-bar snapshot modules. Inspect the report, any skipped nodes and the PNGs. Repeat the
targeted run with `--check` twice, once with `TZ=UTC`, requiring no unstable nodes. Use
controlled fixtures for installation states. Opening `,U` alone shows the panel.

Follow `lint_and_test.md` and run `sase tool run check` for `just check`. Verify
`tests/ace/tui/test_app_import_budget.py`. If necessary attribute growth with
`tools/tui_import_closure --diff $(git merge-base HEAD origin/master)` and defer
imports. `just sync-footprint-catalog` handles only catalog drift.

## Non-goals and rejected alternatives

- **Seeding from `dev_update.jsonl`**: it times only the SASE dev-update leg. It misses
  the provider leg and other work in the apply proc. Preview time is measured live. Time
  to a usable estimate depends on successful runs of the same profile.
- **Conditioning on the badge's `core` flag** would overlook rebuilds on current
  checkouts. Survival conditioning works without coupling to build-step names.
- **Per-proc stopwatch**: it would reset to `0:00` between `plan update` and the apply
  proc in the `,U` flow, which is one wait from the user's point of view.
- **Out of scope**. No Rust-core changes or new config knob. Preserve
  `ace.updates.indicator` behavior. It controls availability counts independently of the
  running gear. No stopwatch on the yellow restart-pending or red failure gears or in
  Procs-tab rows.
