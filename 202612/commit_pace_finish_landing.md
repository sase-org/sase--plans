---
tier: tale
size: medium
title: Finish commit pace calendar boundaries and bounded sparklines
goal:
  Commit pace honors exact local-day starts and every sparkline cell cap, and sase-1we
  is verified and closed.
proposed_by: bbugyi200.athena.sase-1we.land
proposed_with: codex/gpt-6-astra
bead: sase-1we
status: done
---

- **PARENT:**
  [202612/stats_project_commit_pace.md](https://github.com/sase-org/sase--plans/blob/main/202612/stats_project_commit_pace.md)
- **BEAD:**
  [sase-1we](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1we/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1we.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1we.land.md)
- **COMMITS:**
  - [616c5d5](https://github.com/sase-org/sase-core/commit/616c5d5644fcc7bfd0c3070f2f15866bb0a8dc9a)
    — fix(project-stats): resolve exact local-day start at DST gaps

# Finish and land sase-1we

Fix the two reproduced contract gaps below, verify them, and finish the landing of epic
`sase-1we` in this coding turn. This is one bounded implementation across `sase-core`
and `sase`; it needs no further phases or land agent.

## Context and decisions

Read `sase bead read sase-1we -r "Need the landing audit and follow-up outcomes"` and
the original plan with
`sase artifact read plan:202612/stats_project_commit_pace.md "Need the accepted pace contract"`.
Both phases (`sase-1we.1`, `sase-1we.2`) are closed. Their implementation commits are
core `72a1479593172d01951085990bee03c85ef92fb6` and sase `69671d7b23`. The accepted
`narrow_table = demote_age` decision remains final: `/DAY` replaces AGE at 60–99 columns
when pace is visible; AGE returns for short ranges.

Governing decisions:

- `decisions:rust-core-required`: keep the effective window and rate in Rust; Python
  formats the returned data without a fallback calculation.
- `decisions:check-full-is-explicit`: verify changed files with the guarded
  `sase tool run check` (which executes `just check`), never `just check-full`.
- `decisions:project-labels-never-keys`: retain the existing project display labels.
- `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`: declare both repositories for host
  finalization; do not wait for this turn's own SHA, push, or CI before closing.

The lander read every phase note and the actual implementation, ran 50 focused
binding/loader/pace/render tests successfully, and inspected the default, single, and
narrow Projects PNGs. The wire, deduplication, portfolio anchor, zero/unavailable cases,
short-range suppression, table decision, and Code-facet merge are implemented. The
same-turn core pin is already supported: `sase/sase.yml` configures
`revision_pin: sase-core-revision.txt` for `sase-core`, and
`src/sase/finalizers/commit_revision_pin.py` commits the linked core first and writes
its pushed SHA into the primary pin before the primary commit. Use this mechanism.

Integration audit: both freshly fetched default branches equaled the reviewed tips. The
only non-epic sase commits since the epic's creation were `2ce260f14d`, `7e1664dd68`,
`9c3ca52d9b`, and `ff65ce0fbc` (capacity/model reporting and a memory-only
provider-palette lookup). None duplicates or conflicts with pace. Core had no outside
post-start commit. Recheck subsequent drift before closeout.

Follow-up triage is complete and recorded on `sase-1we`: phase `.1` note #1 became large
flake task `sase-1wg` for the 100 ms GIL assertion in
`telemetry::timeout_tests::tool_run_show_releases_gil_while_waiting`; it is distinct
from the closed SQLite contention task `sase-1p6`. Phase `.2` note #1 is the existing
warmup GC flake `sase-1v2`; the phase's ToolRun and isolated pass were appended there,
without a duplicate task or redundant +1. These unrelated flakes are not pace work.

## 1. Resolve the exact start of a local date in Rust

Open `sase-core` with `/sase_repo` and read its `AGENTS.md`. Work only in the path
printed by
`sase repo open sase-core -r "Finish sase-1we local-day boundary correctness"`.

`crates/sase_core/src/project_stats/pace.rs::start_of_local_day` currently probes whole
hours when midnight does not exist. It can skip the true first valid instant on that
date, contradicting the approved contract and its wire documentation.

Reproduced through the actual Python binding with an isolated Git repository:

- timezone `Asia/Kathmandu`;
- one commit with author and committer timestamp `1986-01-01T00:20:00+05:45`;
- request `start_ts = 0`, `end_ts = now_ts = 505073700` (`1986-01-03T00:00:00+05:45`),
  facets `["output"]`;
- midnight is nonexistent on Jan 1; the first valid time is `00:15`, timestamp
  `504901800`;
- repo, project, and portfolio all incorrectly return start `504904500` (`01:00`),
  `window_days = 1.9583333333333333`, and rate `0.5106382978723405`;
- expected window days are `171900 / 86400`, rate `0.5026178010471204`, and daily counts
  `[1, 0]`.

Replace whole-hour sampling with a bounded exact resolution of the first valid local
instant, including transitions at non-hour and non-minute boundaries. Reuse an
appropriate existing core/chrono helper if one exists. For ambiguous midnight choose the
earlier instant, as today. Preserve the elapsed-24-hour denominator, one-day floor,
ordinary and empty windows, and additive wire versions. Do not change the history cache
version or add Python domain logic.

Add regressions at the core helper/query boundary and a real-binding regression using
the fixture above. Assert start/end, elapsed days, rate, daily sum, and all three
subject levels. Cover a nonexistent midnight ending at a non-minute boundary (for
example `Africa/Monrovia` on 1972-01-07, whose first valid time is `00:44:30`) and an
ambiguous midnight using the checked-in timezone library. Tests should fail against the
current whole-hour implementation.

## 2. Enforce the sparkline cap for every finite supported history

`src/sase/stats/render/pace.py::_pace_bins` claims year bins always fit, then returns
them even when they exceed the cap. The following current input returns 27 cells for
caps 12, 16, and 24:

```python
pace = ProjectStatsPace(first_day="2000-01-01", daily=(1,) * 9862)
unit, values = _pace_bins(pace, 12)
```

Keep the existing day → ISO week → month → quarter → year selection unchanged when it
fits. When year bins exceed the cap, group adjacent calendar years into the smallest
uniform integer-year span that fits, anchored to the first represented calendar year.
Compute each cell from the sum of its raw daily counts divided by its represented day
count, including quiet days and partial edge years; never average already-averaged years
equally and never truncate the history.

Give these bins an honest shared label such as `3-year averages` in Rich/TUI and
Markdown. The rate still comes from Rust, and peak still comes from the raw daily series
with recent-date tie breaking. Preserve ASCII and Unicode ramps and every existing width
cap (12/16/24/32). Avoid exposing internal helper names in product copy. Update the
shared Pace legend and CLI description to explain the multi-year fallback; regenerate
their generated docs/help goldens via the repository's existing workflow after reading
`docs_writing.md`.

Add meaningful regression cases spanning more years than each cap, including leap years
and partial first/last years with unequal activity. Check cap, full coverage,
day-weighted averages, label, and unchanged peak through public Rich/Markdown rendering
as well as the helper. Existing shorter-history outputs should stay stable.

## 3. Verify the finished change

Read the applicable `lint_and_test.md`, `tui.md`, `tui_screenshot.md`, and
`docs_writing.md` memories before their work. Rebuild this checkout's binding from the
edited linked core using the repository-supported setup command. Follow core's `just`
recipes (never bare cargo), run focused project_stats/core binding tests, then
`sase tool run check` in core and in sase. Run `just fix` before the sase gate. Use
`/sase_monitor` for a long command when needed and make its continuation finish this
plan, including closeout; do not lose the final closeout to a no-successor prepared
completion that only commits code.

Run the focused Python suite:

```sh
.venv/bin/python -m pytest tests/stats/test_render_pace.py tests/stats/test_project_binding.py tests/stats/test_project_loader.py tests/stats/test_render_project.py -q
```

Inspect changed render/help goldens. Since pace presentation changes, perform the
targeted Projects PNG verification/update with `just fix-tui-screenshots --` and the
Projects selectors, then inspect the report and affected captures. Include a long
history render proving the cap. Exercise CLI `30d`, `all`, `today`, JSON, and Markdown
against the rebuilt binding and hand-check one returned rate. Keep the two existing
follow-up dispositions; assess a new failure by evidence rather than weakening
assertions or treating unrelated flakes as product work.

## 4. Finish sase-1we's closeout in this coding turn

This tale has no later land agent. After verification, close the epic before ending the
turn, even though the host has not committed this turn's code yet. No step here depends
on this turn's eventual commit SHA, push, or CI result.

1. Re-read `sase-1we`, both children and their notes, and its original linked plan;
   confirm all descendants remain closed and both reproduced defects are fixed. Review
   any commits landed since the audit tips above and integrate relevant drift.
2. Run `sase bead epic-symbols sase-1we`. It was empty at the audit. Resolve every
   current entry by wiring, privatizing, a justified non-test pragma, or deletion;
   re-key an exemption only to a still-open later bead that actually needs it.
3. Close normally with
   `sase bead close sase-1we --note "<verification of both original phases, the two repairs, integration drift, tests, whitelist cleanup, and both follow-up dispositions>"`.
   If the close reports stale epic symbols, clean them and retry. If it reports
   unfinished descendants, finish them. Never use `--force` merely to make the command
   succeed, and never force a successful nested landing.
4. Run `just symvision` after the close and resolve any new stale-whitelist result.
5. Open the plans repo with `/sase_repo`, use the audited artifact read for content, and
   set `status: done` in the YAML frontmatter of the original epic plan,
   `202612/stats_project_commit_pace.md`, under the opened plans checkout. Use the PLAN
   path returned by `sase bead read` mapped to that checkout.
6. Recheck `sase bead read sase-1we -r "Need the parent link"`. This epic has no
   `parent_bead` at the audit, so no ancestor close is required. If a parent was
   attached subsequently, stop and record that changed relationship rather than guessing
   an ancestor closeout.
7. Finish through `/sase_final` with commit decisions for every edited repo, including
   core, primary, and plans. The host's configured revision-pin following makes the
   primary pin contain the same-turn core repair. Report the verified epic closure and
   the separate follow-up tasks.
