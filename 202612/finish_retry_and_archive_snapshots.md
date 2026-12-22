---
tier: tale
title: Finish the retry and Archive screenshots and land sase-21t
goal:
  Capture a settled retry session and the updated Archive help, verify both locally and
  close sase-21t with its plan marked done.
size: small
proposed_by: bbugyi200.athena.sase-21t.land
proposed_with: codex/gpt-6.3-astra
bead: sase-21t
status: done
---

- **PARENT:**
  [202612/repair_master_ci_and_answer_qualification_gate.md](https://github.com/sase-org/sase--plans/blob/main/202612/repair_master_ci_and_answer_qualification_gate.md)
- **BEAD:**
  [sase-21t](https://github.com/sase-org/sase--beads/blob/main/pages/sase-21t/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-21t.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21t.land.md)
- **COMMITS:**
  - [3247772](https://github.com/sase-org/sase/commit/3247772d76da4cb81902ae3e949f44b179427f5a)
    — test(ace): capture a settled retry session and current Archive help

# Finish the retry and Archive screenshots and land sase-21t

Finish two visual checks left by the landing audit, then close the original epic in this
same coding turn. The remaining changes belong in the visual test and its PNG baselines.
Recheck the fetched tip first in case either repair has already landed.

## What the landing audit established

Read
`sase bead read sase-21t -r "Check the landing audit, proposal outcomes and parent"` and
`sase artifact read plan:202612/repair_master_ci_and_answer_qualification_gate.md "Check the original closeout scope"`.
Read `ace.md`, `tui.md`, `tui_screenshot.md`, `tui_perf.md`, `lint_and_test.md` and
`sase_beads.md` through the memory skill.

- `sase-21t.1` landed as `ad4fc94acb`. It kept the 55 compiler/CLI cases, corrected the
  macro markers, guarded the cached header against stat and lstat and deferred commit
  recovery and publication. `sase-21t.2` landed as `ff4ca2e262`. It repaired both
  indicator waits, corrected named-proc detail painting and refreshed 69 PNGs. Both are
  ancestors of master. The audit through `03b6b8beb7` found 285 focused tests passing
  and first paint at 11,890,072 bytes under the unchanged 11,896,376 cap.
- The reviewer chose `full_ci_wait = full_ci`. Master Gate
  [50720541770](https://github.com/sase-org/sase/actions/runs/50720541770) and scheduled
  Full CI [50737905028](https://github.com/sase-org/sase/actions/runs/50737905028)
  succeeded on `ff4ca2e262` on their second attempts. These are historical results. The
  owner independently chose Recheck on 2026-12-22 at 15:34:49 UTC. Gate
  `custom-e5fb73ab-8088-4474-84d2-5a41f70d08d1` launched `sase-1zz.6.4.2--3`. The
  original plan explicitly requires stopping on an existing answer. The
  verification-only `sase-21t.3` closed superseded. Leave fresh CI and PR 327 to
  `sase-1zz.6.4.2`. Do not answer again, dispatch, rerun, promote or merge anything.
  Preserve the two independent qualification checks under
  `decisions:ci-two-speed-split`.
- The next commit `76402da3e1` changed Usage statistics and left the measured startup
  footprint unchanged. Review `git log 76402da3e1..origin/master` for newer overlapping
  work. The landing agent recorded all follow-ups in epic notes 3–5 and closed
  `sase-20k` and `sase-1ye` after all 28 named images matched. The independent nested
  coverage failure in Full CI 51102059476 belongs to `bob-cli-125.1`. Master Gate
  51115231614 on `03b6b8beb7` passed lint and seven shards. The remaining cleanup
  timeout passed locally on the same SHA and is tracked by `sase-1us`.

## 1. Capture the settled retry session

In `tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py`, focus on
`test_real_loader_plan_agent_session_retry_countdown_png_snapshot`. The test stubs
`should_refresh_detail_header_summary` to false. Since `981597b3f1` the first paint
produces an incomplete summary. The PNG accepted by `ff4ca2e262` therefore freezes
SKILLS and WORKSPACES on “resolving…” and shows “loading agents...” in the roster. The
test also timed out waiting for Reply in Full CI 50625022743, job 156216372342.

Keep the real session loader, fake clock, PID fixture, retrying status, 9-second
countdown, 2/3 count and Reply selection checks. Give the selected session a
deterministic complete summary before capturing. Use the existing
`cache_detail_header_summary` and
`DetailHeaderSummary(ready_lanes=ALL_DETAIL_CONTEXT_LANES)` pattern from
`test_ace_png_snapshots_tool_runs_header.py` with the selected row and prompt panel,
then refresh the detail for that same subject. Keep background work isolated and the
cache stable through the debounced paint. Check that `_agents_roster_complete_query_key`
matches the current query as in `_display_detail_info.py` and wait for the current Main
document and Reply selection together. Assert the settled frame has no unresolved lanes
or loading banner before capture. Preserve natural selection and the zero-I/O render
path under `decisions:project-labels-never-keys`. Avoid sleeps, timeout increases,
forced card selection or production changes to make the test pass.

## 2. Integrate the later help row

In `test_ace_png_snapshots_agents_archive_states.py::test_archive_help_png_snapshot`,
the Archive heading must remain visible after paging. Commit `e78bbdc1be` split the Clan
and Session help entries in `agents_mode_sections.py` after the epic refreshed
`agents_archive_help_120x40.png`. Full CI 51102059476
[job 157811725423](https://github.com/sase-org/sase/actions/runs/51102059476/job/157811725423)
and three local UTC captures at `03b6b8beb7` showed the same drift of 51,477 pixels. The
first visible entry in the right column becomes “monitor / named proc” and the bottom “l
/ h” row moves below the viewport. Compare the new image with that evidence and the
source. Retain the intended help text and the Archive visibility assertions.

## 3. Verify both fixes

Run the targeted update, inspect both images and the report under
`.pytest_cache/sase-visual/`, then repeat check-only locally and in UTC.

```sh
base=tests/ace/tui/visual/test_ace_png_snapshots_agents
retry="${base}_retry_e2e.py::test_real_loader_plan_agent_session_retry_countdown_png_snapshot"
archive="${base}_archive_states.py::test_archive_help_png_snapshot"
just fix-tui-screenshots -- "$retry" "$archive"
just fix-tui-screenshots --check -- "$retry" "$archive"
TZ=UTC just fix-tui-screenshots --check -- "$retry" "$archive"
```

Require exact matches and no unstable or skipped captures. Check the diff for only
intended changes. Run `just fix`, `git diff --check` and `sase tool run check` (the
guarded `just check`). Use `sase repo open sase-bob` with a reason if the external
Symvision references need a current checkout. Follow `decisions:guarded-recipes`,
`decisions:check-full-is-explicit` and
`decisions:triage-annotates-does-not-change-exit-codes`. Do not run the exhaustive
recipe. If a monitor is needed, its follow-up must inspect the output and perform
closeout. Follow `decisions:handoffs-end-through-host-completion`.

## 4. Finish the landing yourself

There is no later land agent for this tale. Once local verification passes, complete
these steps in the same turn, before the host commits. No SHA, push or CI run for your
own change is a prerequisite (`decisions:host-owned-completion`).

1. Check that all three phases remain closed, and reread the audit note for the triage
   outcomes. Run `sase bead epic-symbols sase-21t`. It was empty at audit. Resolve each
   entry by wiring it up, privatizing it, using a justified non-test pragma or deleting
   dead code per `symvision.md`. Re-key a Justfile entry only if an identified,
   still-open later bead needs that exemption. Recheck until empty.
2. Run `sase bead close sase-21t --note "<verification>"`. Replace the placeholder with
   the two repair SHAs, historical green pair, owner Recheck and supersession, both
   snapshot fixes and check results, later drift review and the proposal outcomes in
   epic notes 3–5, including the reasons for avoiding duplicate tasks. Distinguish the
   independent release wait. Resolve any rejected symbol or unfinished phase and retry
   normally. Never use `--force` to make the close succeed or to advance a successful
   nested landing.
3. Run `just symvision` after closing. Use `sase repo open plans` with a reason and
   change only the frontmatter status to `done` in
   `202612/repair_master_ci_and_answer_qualification_gate.md` there. Verify the diff.
   Run `sase bead read sase-21t -r "Need the parent link"`. The audited epic has no
   parent. Leave the separate qualifier open. Finish through `/sase_final` for the code
   and plans repositories.
