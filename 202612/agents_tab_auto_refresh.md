---
tier: epic
title: Agents tab auto-refresh converges without `rr`
goal:
  Every loader-visible change to a visible local Agents row appears on its own within
  the freshness target, so `rr` fixes nothing. Quiet ticks still do O(1) stats with zero
  loads, and exact deltas stay O(changed rows).
decisions:
  cursor_now:
    ask:
      Ship the Phase 2 index change cursor in this epic, with no observation window
      after Phase 1?
    choices:
      now: core-cursor runs alongside Phase 1; cursor-adapter starts once Phase 1 lands
      defer:
        Cursor phases end with NO_COMMIT_REASON and a follow-up; live-verify judges
        Phase 1 alone
    default: now
    why:
      Telemetry shows a row missed past the 300 s floor; the witness checks the fix, not
      gates it
    answer: now
  freshness_slo:
    ask:
      Which freshness target should tests and benches enforce for visible local Agents
      rows?
    choices:
      p95_3s:
        p95 <= 3 s, max <= 15 s; the 1 s countdown tick is enough; churn is reported,
        not gated
      p95_2s:
        p95 <= 2 s, max <= 15 s; needs a 0.5 s coalesced flush armed by the watcher
    default: p95_3s
    why:
      3 s is the safer target and needs no cadence faster than the existing 1 s
      countdown
    answer: p95_3s
  prompt_deltas:
    ask: Keep applying bounded exact deltas while the prompt composer is open?
    choices:
      bounded:
        Pump-free deltas within the fast-path row cap apply while typing; broad loads
        wait
      catch_up_only:
        All refresh waits while typing; closing the prompt catches up at once
    default: bounded
    why:
      The tab matters most right after composing; tui_perf rules 2 and 13 still protect
      typing
    answer: bounded
  terminal_grace:
    ask: How long after stop_time should a finished row keep its inotify watch?
    choices:
      ten_min:
        10 minutes; covers finalizer, publication, and plan-handoff writes within the
        256 cap
      thirty_min:
        30 minutes; catches slower post-turn writers but spends more of the 256-watch
        cap
    default: ten_min
    why: Post-terminal writes cluster right after a turn ends (report open question 5)
    answer: ten_min
  claim_routing:
    ask: Route .sase RUNNING-claim changes to the Agents surface in this epic?
    choices:
      defer:
        Recorded as a follow-up; the epic stays focused on artifact-index convergence
      include:
        self-heal enqueues known dirs for claim changes seen in already-watched spec
        writes
    default: defer
    why: The report marks it optional (Phase 1.5) and secondary to the index change feed
    answer: defer
phases:
  - id: rr-witness
    title: Record every row a manual refresh fixes
    depends_on: []
    size: medium
    description:
      'rr-witness: log one refresh.manual_fixed JSONL event per visible row that a
      manual "This tab" refresh changes, with root-cause attribution fields, and add
      rows_changed / max_staleness_ms to the refresh.auto_tick span and its bench.'
  - id: delta-fastpath
    title: Bring back the delta-scaled fast path under a large dismissed snapshot
    depends_on:
      - rr-witness
    size: medium
    description:
      "delta-fastpath: replace the dismissed-bundle bailout in _loading_delta_scaled.py
      with a cached dismissed-lookup index so 1-16 row exact deltas skip full-corpus
      prep; target p95 < 150 ms with an 80k-identity snapshot."
  - id: scheduler-ownership
    title: Give every piece of pending refresh work a runner
    depends_on:
      - rr-witness
    size: medium
    description:
      "scheduler-ownership: run the auto broad load through guarded completion and drain
      on every exit path, keep delta dirs that arrive during a load, and acknowledge
      dirty flags and tokens only after a covering apply succeeds."
  - id: watcher-integrity
    title: Make watcher death visible and the token probe see WAL commits
    depends_on:
      - rr-witness
    size: medium
    description:
      "watcher-integrity: base _watcher_active() on thread liveness, keep callback
      errors from killing the watcher silently, add IN_CLOEXEC, stat the index -wal
      file, stop poisoning deltas on day-shard creation, and add marker allowlist
      parity."
  - id: delta-latency
    title: Apply queued exact deltas within seconds, including while composing a prompt
    depends_on:
      - delta-fastpath
      - scheduler-ownership
    size: medium
    description:
      "delta-latency: apply queued exact deltas from the 1 s countdown, drain when
      loading releases, catch up when the prompt closes, and allow bounded deltas while
      composing; add a mounted Textual freshness test with real timers."
  - id: watch-coverage
    title: Watch all live, waiting, and recently finished rows
    depends_on:
      - delta-latency
    size: medium
    description:
      "watch-coverage: widen the watch-prune predicate to _LIVE_FILE_REFRESH_STATUSES
      with a post-stop_time grace for terminal rows, and add a bounded rotating stat
      batch of visible terminal dirs to the in-flight poll."
  - id: self-heal
    title: Turn capacity drift and project pulses into exact deltas
    depends_on:
      - watch-coverage
    size: medium
    description:
      "self-heal: feed capacity_drift's missing and stale dirs into rate-limited exact
      deltas, bridge project refresh pulses to bounded exact deltas, and dedup
      notification-burst delta dirs against in-flight work."
  - id: core-cursor
    title: Add a content-only change cursor to the agent artifact index (sase-core)
    depends_on: []
    size: medium
    description:
      "core-cursor: in the linked sase-core repo, add change_seq, tombstones, a
      monotonic head, and an index_epoch to the agent artifact index (bumped only on
      content changes, in the writer's transaction), plus a read-only changes_since
      binding."
  - id: cursor-adapter
    title: Turn index drift into exact deltas through the change cursor
    depends_on:
      - watcher-integrity
      - self-heal
      - core-cursor
    size: medium
    description:
      'cursor-adapter: move the core revision pin, add a thin changes_since facade, and
      change the Agents token rule from "index drift means skip" to "index drift means a
      cursor query, then exact deltas"; overflow re-anchors with one Tier-1 load.'
  - id: live-verify
    title: Measure the epic against R1 and R3 and record follow-ups
    depends_on:
      - cursor-adapter
    size: small
    expect_commit: false
    description:
      "live-verify: verification only, so no commit is expected. Run the trace, j/k, and
      delta-prep benches against R1/R3, report any absolute misses, write the user's
      post-restart checklist (R7), and record the epic's follow-ups as PROPOSED
      FOLLOW-UP notes."
proposed_by: bbugyi200.athena.research.7g.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 08:51:58
status: wip
---

- **PROMPT:**
  [prompts/202612/agents_tab_auto_refresh.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/agents_tab_auto_refresh.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                       | Why                                                                                                                                                                                       |
| ------------ | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/agents_tab_auto_refresh/agents_tab_auto_refresh__final.md][1] | Lead-consolidated research for the Bob task sase.md#^fix-auto-refresh-issue; its verified root causes, requirement adjustments R1-R7, and phased recommendation are this epic's baseline. |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/agents_tab_auto_refresh/agents_tab_auto_refresh__final.md

<!-- sase:links:end -->

# Agents tab auto-refresh converges without `rr`

This plan works the Bob task `sase.md#^fix-auto-refresh-issue`: the user wants the
Agents tab to stay fresh without `rr`, and without hurting performance. It follows the
lead-consolidated research report
`research:202612/agents_tab_auto_refresh/agents_tab_auto_refresh__final.md` (read from
its snapshot ref because the label did not resolve from this project). The report's
verdict is to build this at high priority, in phases: measure first, fix the mechanical
bugs that were verified in sase, then make the agent artifact index the TUI's change
feed through a content-only cursor in sase-core. The final simplification phase waits on
witness data, so it is a follow-up and not part of this epic.

## Why `rr` works and auto-refresh does not

`rr` → Refresh panel → "This tab" (`src/sase/ace/tui/actions/refresh_panel.py`) runs
`_schedule_agents_async_refresh(source="manual")`. That is a Tier-1 cached load that
reads `~/.sase/agent_artifact_index.sqlite` and bypasses every gate. About 51 non-TUI
writers upsert that index synchronously after their marker writes
(`update_agent_artifact_index_for_marker_mutation`).

The auto path treats index-only and pulse-only token drift as "skip" whenever the
watcher looks active. This is the `kinds <= {"index", "pulse"}` rule in
`src/sase/ace/tui/actions/event_refresh/_surface_tokens/_compare.py`. Change detection
is then rebuilt from inotify heuristics. Whatever `rr` fixes was already in the index,
and the heuristic layer missed it.

## Verified against this repo (planner check at `7291e039ce`)

I confirmed each claim below in source before planning:

- **C12, the dead fast path.** `try_scoped_worker_boundary` in
  `src/sase/ace/tui/actions/agents/_loading_delta_scaled.py` returns `None` whenever
  `len(dismissed_bundle_snapshot) > 0`.
- **A3, silent watcher death.** `src/sase/ace/tui/util/_fs_watcher_core.py` catches
  `RuntimeError` from `_schedule_callback`, sets `_stop_event`, and logs nothing.
  `_watcher_active()` (`src/sase/ace/tui/actions/event_refresh/_watcher.py`) is only
  `getattr(self, "_fs_watcher", None) is not None`.
- **A4, WAL-blind probe.** `_probe_agents_token` (`.../_surface_tokens/_probe.py`) stats
  the index file but not its `-wal` file. The tool-runs probe in the same module stats
  both.
- **A2, pruning.** `_row_needs_live_watch`
  (`src/sase/ace/tui/actions/agents/_live_watch_coverage.py`) keeps only
  `agent_row_is_in_flight` rows and unsettled gates. `ACTIVE_AGENT_STATUSES`
  (`src/sase/agent/status_buckets.py`) leaves out WAITING, QUEUED, QUESTION, and
  plan-review. The wider `_LIVE_FILE_REFRESH_STATUSES` set
  (`src/sase/ace/tui/actions/event_refresh/_constants.py`) includes them.
- **B8, B9, B11, the scheduler.** The auto broad load in
  `src/sase/ace/tui/actions/event_refresh/_auto_refresh_surface_agents.py` sets
  `_agents_loading` and awaits `_load_agents_async` directly. Its `finally:` calls
  `_clear_agent_artifact_delta_state()` unconditionally and never reaches
  `_drain_pending_agents_refresh_work()`, which only the scheduled path in
  `src/sase/ace/tui/actions/agents/_loading_refresh.py` calls. `_on_auto_refresh`
  (`.../event_refresh/_auto_refresh.py`) returns at once when `_prompt_input_active()`
  is true.
- **Phase 2 feasibility.** The index schema lives in
  `sase-core/crates/sase_core/src/agent_scan/index/storage.rs` (schema version 39 in
  `index_wire.rs`). It already migrates additively through
  `ensure_agent_artifacts_column`. Upserts go through `upsert_record` (`maintenance.rs`,
  `INSERT … ON CONFLICT(artifact_dir) DO UPDATE`), and deletes sit in the same file.

### Where this plan departs from the report

- **No binding-absent fallback in cursor-adapter.** The report says "older cores lack
  the binding, so the adapter falls back to today's behavior". This repo forbids that.
  `decisions:rust-core-required` rules out feature-detection fallbacks and dual paths.
  CI's "Check pinned core bindings" step (`tools/check_sase_core_rs_bindings`) fails
  when sase calls a binding the pinned revision lacks. Source checkouts build
  `sase_core_rs` from `../sase-core`. So the adapter calls the binding directly and
  moves `sase-core-revision.txt`. The only degraded path is the cursor's own overflow,
  which does one Tier-1 re-anchor. Agents never edit the exact `sase-core-rs==X.Y.Z` pin
  in `pyproject.toml`; the release lane owns it.
- **Phase order is the planner's call.** core-cursor only adds storage in a separate
  repo and changes no TUI behavior, so it has no dependencies and runs alongside
  Phase 1. cursor-adapter, the phase that does change TUI behavior, still waits for all
  of Phase 1, which matches the report's ordering. The report's Phase 1 fix 5 is split
  into watch-coverage and self-heal. Phases that edit the same tick and queue files are
  chained so they don't run in parallel on the same code.

## Requirements (adopted from the report; not relitigated)

- **R1 Freshness.** On the Agents tab (idle, no prompt open), a loader-visible change to
  a visible local row must appear within the `freshness_slo` target. Pressing `rr` on a
  quiet source must change no visible row.
- **R2.** Every `rr` that changes rows is a recorded defect (rr-witness).
- **R3 Performance budget.**
  - A quiet tick does O(1) stats, zero loads, and zero SQLite queries.
  - Exact-delta prep is p95 < 150 ms with an 80k-identity dismissed snapshot.
  - No new broad loads or fleet calls at idle.
  - j/k p95 < 16 ms, and idle CPU no worse than the baseline after the Nov-22 change.
- **R4.** The prompt composer defers work and never drops it (`prompt_deltas`).
- **R5.** The delta-prep cliff (C12) is in scope and comes first.
- **R6.** Remote fleet rows and stand-alone named-proc rows are out of scope and become
  follow-ups. Neither may be met with a Tier-1 load.
- **R7.** Done means verified live after a TUI restart, because an editable-install TUI
  keeps running the code it imported (`tui_perf.md` rule 15). Agents judge nothing from
  the user's open TUI.

Do **not**:

- revert the Nov-22 idle-CPU diet (`3a9eb9d96f`, `5675607a8b`);
- shorten the 10 s tick or the 300 s sanity floor;
- run the manual refresh on a timer.

### The report's other open questions, settled here

The plan schema allows five reviewer decisions. The five above are the questions that
change the most. The plan fixes the report's other five open questions at the report's
own recommended defaults:

- **Q3, remote fleet rows:** out of scope per R6, recorded as a follow-up.
- **Q4, named-proc rows:** out of scope per R6, recorded as a follow-up.
- **Q6, sanity floor:** keep 300 s unchanged through this epic. All four researchers
  agree. Stretching it is a follow-up only once the witness shows zero remaining misses.
- **Q8, cursor tuning:** keep tombstones for about 10,000 seqs, use a query limit of
  257, and on overflow do one Tier-1 load and re-anchor. At about 12 content changes a
  minute on a busy host, that is more than 13 hours of history.
- **Q9, Rust batch index upsert:** deferred. It becomes a follow-up only if burst
  benches after Phase 1 show per-dir upserts dominating.

A Tier-1 broad load costs about 4.2 s live, so putting one on a schedule would bring
back the CPU problem the current design exists to solve.

## Rules for every phase

- **Required reading.** Before editing, read `tui_perf.md` (through
  `sase memory read tui_perf.md`). Rules 2, 5, 6, 10, and 13–15 bind:
  - Timer and pump callbacks stay thin and synchronous; slow bodies go through
    `spawn_pump_free_task()`.
  - Keep the coalescing guards (scheduled / running / pending).
  - Add no new refresh code paths: feed the existing exact-delta queue and
    `_schedule_agents_async_refresh`.
  - Quiet ticks reload nothing (`refresh.auto_tick` `surfaces_reloaded=0`).
- **Config.** A new tunable (grace window, batch size, flush cadence) goes in
  `src/sase/default_config.yml` if it is exposed as config. Otherwise keep it a named
  module constant.
- **Docs.** Read `docs_writing.md` before editing anything under `docs/`.
- **Verification.** Run `sase tool run check` in each repo you touched
  (`decisions:check-full-is-explicit`; never `just check-full` unless told). CI enforces
  the `toobig` line limits. If a refresh module would grow past them, split it into a
  sibling module rather than inflating it.
- **Global installs.** Never run `just install` or `just install-dev`
  (`decisions:global-install-is-human-only`). Propose any needed reinstall through
  `/sase_gate`.

## Phase rr-witness

The goal is to make every `rr` that changes rows a labeled defect, at zero cost when
`rr` isn't pressed.

1. **Capture before.** In the manual "This tab" path, before scheduling the
   `source="manual"` load, capture a cheap in-memory projection of the visible rows:
   identity → presented status plus the presented fields that matter. This reads the
   roster in memory only; render paths never stat.
2. **Diff after.** When the manual apply lands, diff against the projection taken after
   the apply. Off the pump (worker thread), write one `refresh.manual_fixed` JSONL event
   per added, removed, or changed visible row through the existing TUI agent-load
   telemetry writer (the one behind `~/.sase/logs/tui_agent_loads.jsonl`). Each event
   carries:
   - identity, change kind, and old → new presented status;
   - staleness age (newest relevant marker mtime → now, stat'ed off-thread);
   - whether the dir was watched or poll-eligible at the time;
   - whether a prompt was mounted since the change;
   - whether the watcher thread was alive;
   - the last auto-tick outcome.
3. **Trace fields.** Add `rows_changed` and `max_staleness_ms` to the
   `refresh.auto_tick` trace span, and make `tests/perf/bench_tui_trace.py` report them
   so R1 can be benchmarked.
4. **Tests.**
   - A manual load that changes rows emits events with every attribution field.
   - A manual load that changes nothing emits nothing.
   - The event write never runs on the pump.
5. **Runbook.** Add a short "reading the rr witness" note (a `jq` one-liner) to
   `docs/contribute/perf-runbook.md`.

## Phase delta-fastpath

1. **Replace the bailout.** In `try_scoped_worker_boundary`, replace the
   `len(dismissed_bundle_snapshot) > 0` bailout with a cached, immutable
   dismissed-lookup index (identities and suffixes) keyed by snapshot identity. Build it
   once per snapshot, off the pump. Check only the incoming rows (at most
   `_SCALAR_ONLY_MAX_INCOMING`) against it, and bail only when an incoming row really is
   dismissed or recovered. Review the `dismissed_from_loader` bailout the same way.
2. **Skip the full search rebuild.** Stop rebuilding the full content-search index on
   scalar deltas; patch only the affected rows.
3. **Keep the label refresh.** Keep the worker-boundary ProjectSpec label refresh
   (`decisions:project-labels-never-keys`).
4. **Tests.**
   - The scoped path is taken with an 80k-identity dismissed snapshot.
   - A genuinely dismissed incoming row still falls back.
   - For the same inputs, the scoped result equals the full-pipeline result.
5. **Bench.** Add a slow-marked bench showing exact-delta prep p95 < 150 ms on that
   snapshot. Record before and after numbers in the commit message.

## Phase scheduler-ownership

1. **One owner per run.** The auto broad load in `_auto_refresh_surface_agents.py` must
   go through `_schedule_agents_async_refresh` or a shared guarded-completion helper.
   Then exactly one place owns `_agents_loading`, coalescing, and completion, and
   `_drain_pending_agents_refresh_work()` runs on every exit path (success, exception,
   stale-viewport rejection, empty apply).
2. **Stop the wipe.** Snapshot the dirty delta batch before awaiting. In `finally:`,
   remove only the entries that were consumed, instead of the unconditional
   `_clear_agent_artifact_delta_state()`. Dirs that arrive during a 4–8 s load must
   survive it.
3. **Late acknowledgment.** Accept dirty flags and surface tokens only after an apply
   succeeds and covers the work. An exact delta for A must never clear unrelated drift
   B, and a failed or empty apply stays dirty.
4. **Invariant.** Outstanding work always has a running owner, an armed retry, or a
   recorded gate with a wake-up. Add a test helper that asserts it.
5. **Tests.** Extend the replay harness in
   `tests/ace/tui/test_agents_refresh_coalescing.py` and
   `tests/ace/tui/_event_handlers_dirty_flags_helpers.py`:
   - pending work drains on every exit path;
   - delta dirs survive a concurrent broad load;
   - acknowledgment happens only on a covering apply;
   - the stale-viewport rejection case that left work with no runner.

## Phase watcher-integrity

1. **Liveness.** `_watcher_active()` returns true only while the watcher thread is alive
   and not stopped.
2. **Separate failure from shutdown** in `_fs_watcher_core.py`:
   - Exceptions raised by the dispatched callback are logged with `log.exception` and
     never stop the thread.
   - A `RuntimeError` from `call_from_thread` sets the stop event only when the app is
     really exiting.
   - Any stop that wasn't requested logs a warning and emits one telemetry event, so the
     next intermittent death can be traced.
3. **Close-on-exec.** Open the inotify fd with `IN_CLOEXEC`.
4. **WAL stat.** `_probe_agents_token` also stats `agent_artifact_index.sqlite-wal`
   (kind `index`), the same way `probe_tool_runs_token` stats both files.
5. **Day shards.** Creating a pure month/day shard container (`ace-run/YYYYMM/DD`) arms
   watches but no longer sets `fallback_reason="unknown_watcher_path"`.
6. **Allowlist parity.** Sync the watcher's marker allowlist (`_constants.py`) with the
   set of files the Rust scanner reads (finalizer, gate-bundle, and macro files). Add a
   parity test that takes that set from `sase_core_rs` if the binding already exposes
   it. Otherwise, pin the list in the test with a comment naming the Rust source file,
   and record a PROPOSED FOLLOW-UP to expose it from core.
7. **Tests.**
   - A dead watcher flips `_watcher_active()` to false, which re-enables the token
     fallback.
   - A callback exception doesn't kill the thread.
   - A commit that only lands in the WAL drifts the token.
   - Day-shard creation doesn't poison off-tab deltas.
   - Allowlist parity.

## Phase delta-latency

1. **Apply from the countdown.** Apply queued exact deltas from the 1 s countdown tick,
   honoring `NavigationGate`. The 5 s floor stays, but only for broad loads.

   > [!decision] freshness_slo = p95_2s Use a 0.5 s coalesced flush armed by the watcher
   > callback instead of the countdown tick, and assert p95 <= 2 s in the mounted test
   > and the bench.

2. **Drain on release.** When `_agents_loading` releases, drain pending exact deltas at
   once instead of waiting for the next 10 s tick.
3. **Prompt composer.** On prompt close, run a catch-up tick at once.

   > [!decision] prompt_deltas = bounded Bounded exact deltas also apply while composing
   > (pump-free, capped by the fast-path row limit), and broad loads stay deferred.

   > [!decision] prompt_deltas = catch_up_only Nothing refreshes while composing; only
   > the catch-up on close is added.

4. **Leave alone.** The 10 s tick and the 300 s sanity floor stay unchanged.
5. **Tests.**
   - Add a mounted Textual test with real, shortened timers. It mutates a marker after a
     tick and asserts the painted row within the SLO, then presses `rr` and asserts that
     nothing else changes. The existing freshness fixtures record "visible" at schedule
     time and call the tick by hand, so they can't prove an untouched tab repaints.
   - Prompt-open and prompt-close behavior.
   - Drain on release.

## Phase watch-coverage

1. **Wider prune predicate.** In `_live_watch_coverage.py`, widen
   `_row_needs_live_watch` from `agent_row_is_in_flight` to
   `_LIVE_FILE_REFRESH_STATUSES`. Keep the unsettled-gate rule, and add a
   post-`stop_time` grace for terminal rows (`terminal_grace`). Respect
   `MAX_LIVE_AGENT_WATCHES`, and when the cap is hit, keep in-flight rows first.
2. **Rotating batch.** Extend the existing in-flight poll
   (`src/sase/ace/tui/actions/agents/_loading_refresh_polling.py`) with a small rotating
   batch (about 32 dirs per tick, a fixed bound) of visible terminal dirs and session
   ancestors, starting at the selected row. The batch is stat-only, runs off the pump,
   and turns any drift into an exact delta. This covers run dirs that already existed at
   startup and never got a watch (A1).
3. **Tests.**
   - The predicate keeps WAITING, QUEUED, QUESTION, plan-review, and unsettled-gate
     rows.
   - A terminal row is kept during the grace and pruned after it.
   - The rotation starts at the selection and wraps.
   - The cap is respected.
   - A quiet tick still reloads nothing.

## Phase self-heal

1. **Capacity drift.** `_observe_machine_capacity_drift`
   (`.../event_refresh/_auto_refresh_capacity.py`) already computes the missing and
   stale dirs. Turn them into a rate-limited exact-delta enqueue (bounded dirs per
   enqueue and a minimum interval) instead of discarding them.
2. **Pulse bridge.** Replace "pulse-only drift → skip" with a bounded exact delta over
   that project's in-memory candidates (non-terminal rows plus rows inside the terminal
   grace). The pulse comes from `touch_turn_refresh_pulse` in
   `src/sase/turns/settlement.py`. This bridge is retired in the Phase 3 follow-up once
   the cursor carries correctness.
3. **Notification dedup.** Dedup notification-burst delta dirs against in-flight and
   pending work, so one settled member no longer re-expands whole session chains (D16).
4. **Tests.** Cover each self-heal source, its rate limit, and the dedup.

> [!decision] claim_routing = include Also enqueue roster-known dirs for RUNNING-claim
> changes seen in an already-watched `.sase` spec write. Resolve the claims off-thread,
> never rescan specs per tick, and never use a Tier-1 load. Add a test for it.

## Phase core-cursor (linked `sase-core` repo)

Open sase-core with `sase repo open sase-core`, read its `AGENTS.md`, and work only in
the printed path.

> [!decision] cursor_now = defer Make no changes. End with a typed `NO_COMMIT_REASON`,
> plus a PROPOSED FOLLOW-UP to revisit the cursor after about a week of witness data.

1. **Schema (version 40)** in `crates/sase_core/src/agent_scan/index/storage.rs`, using
   the existing additive migration pattern with no full rebuild (`tui_perf.md` rule 9):
   - a `change_seq INTEGER` column on `agent_artifacts`, with a B-tree index;
   - a tombstone table for deletions and dismissal changes;
   - a monotonic head in `meta`;
   - an `index_epoch` UUID in `meta`, minted on first open at v40 and reset by every
     full rebuild or clear in `maintenance.rs`. Existing rows may keep `change_seq` NULL
     or 0. Consumers anchor at the head after a load.
2. **Bump on content only.** Assign the next `change_seq` only when consumed content
   changes: signature columns, status, hidden, record_json, or dismissal. Do it in the
   same transaction as the write (`upsert_record`'s `ON CONFLICT DO UPDATE`, the delete
   paths, and `dismissal.rs`). Never bump on an `indexed_at`-only touch. In 90 s live,
   there were 19 real changes against 247 touches that changed only `indexed_at`.
3. **Binding.** Add a read-only `changes_since(index_path, epoch, seq, limit)` in
   `crates/sase_core_py/src/agent_scan/`. It returns
   `{epoch, head, artifact_dirs, deleted_dirs, dismissed_changed, overflow}` and has its
   own wire schema version constant. It reports overflow on an epoch mismatch, a seq
   below the tombstone floor, or more rows than `limit`. Keep tombstones for about
   10,000 seqs and use a query limit of 257 (Q8). Don't add a batched upsert (Q9).
4. **Rust tests.**
   - Monotonicity.
   - No bump on an upsert that only changes `indexed_at`.
   - A bump for each content class.
   - Delete → tombstone.
   - Dismissal → `dismissed_changed`.
   - Epoch reset on rebuild.
   - Each overflow condition.
   - The seq is assigned inside the writer's transaction.
5. **Verify.** Run `sase tool run check` in the sase-core checkout. Don't change sase's
   Python callers here; cursor-adapter does that.

## Phase cursor-adapter

> [!decision] cursor_now = defer Make no changes and end with a typed
> `NO_COMMIT_REASON`.

1. **Pin.** Move `sase-core-revision.txt` past core-cursor's landed commit with
   `just ratchet-core-revision`. Agents bump it by hand when a sase change needs a core
   commit that has already landed (`docs/contribute/rust-backend.md`, "The CI source
   revision pin"). Leave the `pyproject.toml` exact pin alone.
2. **Facade.** Add a thin facade under `src/sase/core/` that calls `changes_since` and
   checks its wire schema version, like the other core adapters. There is no
   binding-absent fallback (see "Where this plan departs from the report").
3. **Flip the token rule.** Index drift (index file or `-wal`) now triggers a cursor
   query that runs off-thread and pump-free, and its rows go into the existing
   exact-delta queue.
   - Advance the stored cursor to the head **before** scheduling the load, so concurrent
     writes are seen again.
   - An overflow or epoch change triggers one ordinary Tier-1 load and then a re-anchor.
   - A quiet tick still runs zero SQLite queries; the query runs only on drift.
   - The pulse bridge from self-heal stays in place as the net for pulse-only writers.
   - The 300 s sanity floor stays (Q6).
4. **No feedback loop.** The TUI's own delta loads also upsert the index. Content-only
   bumps keep that from looping; at worst it causes one redundant delta, which the
   existing short-circuit for unchanged projections absorbs. Add a test for this.
5. **Tests.**
   - An index-only change with no inotify event becomes an exact delta.
   - The cursor advances before the load.
   - Overflow triggers exactly one Tier-1 load.
   - Extend the mounted real-timer freshness test with a writer that changes only the
     index.
6. **Docs.** Add the binding to the binding list in `docs/contribute/rust-backend.md`.
   Update the idle-host section of `docs/contribute/perf-runbook.md` wherever it
   describes index-only drift as a skip.

## Phase live-verify

This phase only runs commands and checks state, so ending without a commit is the
expected outcome.

1. **Benches.** Run `pytest -s -m slow tests/perf/bench_tui_trace.py`,
   `pytest -s -m slow tests/ace/tui/bench_tui_jk.py`, the delta-prep bench, and the
   mounted freshness test. Compare each against R1 and R3, and report absolute misses
   next to the comparisons.
2. **Live checks are the user's.** Don't start a second interactive TUI against the live
   `~/.sase`. Write the user's post-restart checklist (R7):
   - Restart the TUI, reinstalling through `/sase_gate` first if the core extension
     needs a rebuild.
   - With `SASE_TUI_TRACE=1`, quiet ticks show `surfaces_reloaded=0`, and a marker
     rewrite lands as an `artifact_delta_load` within the SLO.
   - `refresh.manual_fixed` events trend toward about 0 a day.
   - The footprint `agents_refresh` rate falls back toward 3 or fewer per 1,000 actions.
   - j/k p95 stays < 16 ms (`SASE_TUI_PERF=1`), and idle CPU matches the perf-runbook
     idle-host recipe.
3. **Follow-ups.** Record each one below as a PROPOSED FOLLOW-UP note.

## Follow-ups (not in this epic)

1. **Phase 3 simplification**, gated on the witness showing that `rr` fixes nothing:
   - Demote inotify to a latency nudge (a handful of static watches).
   - Retire the pulse bridge, the allowlist upkeep, and possibly the 1 s in-flight poll.
   - Add a writer-audit invariant test: every marker mutation outside the TUI must call
     `update_agent_artifact_index_for_marker_mutation`.
   - Close the 45–69 s gap between run-dir creation and marker writes by indexing a
     STARTING row when the dir is created.
2. **Remote fleet row freshness** (D15). It needs its own feed and latency budget, and
   maybe a fleet check throttled to about 30 s that runs apart from local applies; never
   a Tier-1 load.
3. **Named-proc row refresh**: patch proc rows when the procs token drifts.
4. **Exact-delta prep profiling** beyond the dismissed-bundle fix: profile
   `prepare_loaded_agents_worker_boundary` during a 23-row notification-delta storm.
5. **Rust batch index upsert**, only if burst benches show per-dir upserts dominating
   (Q9).
6. **`.sase` RUNNING-claim routing**, if `claim_routing = defer`.
7. **A longer sanity floor**, only if the benches and witness data show zero remaining
   misses (Q6).
8. **The Phase 2 cursor itself**, if `cursor_now = defer`.

## Governing decisions

- `decisions:rust-core-required`: the cursor lives in sase-core behind a thin adapter,
  with no fallback. Textual scheduling and presentation stay in Python.
- `decisions:project-labels-never-keys`: the worker-boundary label refresh is kept on
  the scoped delta path.
- `decisions:check-full-is-explicit`: verify with `sase tool run check` and the focused
  suites above.
- `decisions:global-install-is-human-only`: live verification needs a restart and maybe
  a reinstall, and the user does both.
