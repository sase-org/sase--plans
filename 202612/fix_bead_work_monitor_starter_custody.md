---
tier: tale
title: Fix sase bead work forced-reuse cleanup on monitor starters
goal:
  sase bead work -Y and other forced reuse succeed for agent sessions whose agents
  started monitors.
size: small
decisions:
  collapse_batch_errors:
    ask:
      Should forced-reuse batch errors list each distinct failure once, naming all
      affected agents?
    choices:
      collapse:
        One line per distinct failure naming every affected agent; remaining-targets
        list unchanged
      keep: Leave per-name error lines as-is; only monitor discovery changes
    default: collapse
    why: A single shared batch failure was printed 15 times, burying the one real cause.
    answer: collapse
proposed_by: bbugyi200.athena.1ow
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 07:38:33
status: wip
---

# Plan: Fix `sase bead work -Y` forced-reuse cleanup on monitor starters

## Problem

`sase bead work sase-1zz.6.4 -Y` fails during forced-reuse cleanup, after about 34 s,
with:

```
Error: forced reuse cleanup batch failed: agent name 'sase-1zz.6.4.2--plan' reported errors:
forced reuse cleanup failed: cannot verify monitor proc yfn5qrg57h30 owns
.../ace-run/202612/19/20261219151020; agent name 'sase-1zz.6.4.2--mon' reported errors: <same> ...
```

The same message is repeated for all 15 cleanup targets. Nothing is mutated: the failure
happens in `discover_monitors()` before any stop or removal. Any forced reuse of an
agent session containing an agent that once ran `sase monitor start` now fails the same
way. That covers `sase bead work -Y`, forced name reuse, and `sase agent name wipe`,
since all of them go through `execute_wipe_plan()`.

## Root cause (verified against the real artifacts)

- `src/sase/axe/run_agent_exec_monitor.py::capture_monitor_handoff` writes `monitor_id`
  and `monitor_member_agent_name` into the **starter** agent's `agent_meta.json`, not
  only the monitor member's. Real evidence: `20261219151020/agent_meta.json`
  (`sase-1zz.6.4.2--plan`, `agent_session_role: root`, `role_suffix: --plan`) carries
  `monitor_id: yfn5qrg57h30` and `monitor_member_agent_name: sase-1zz.6.4.2--mon`. The
  real owner of that proc is the member dir `20261219151857`
  (`agent_session_role: monitor`, `proc_id == monitor_id`).
- `src/sase/agent/names/_wipe_monitors.py::_target()`, added in commit 4d2ad9de2a
  ("prevent deleted members from reappearing after relaunch"), merges every `monitor_id`
  it finds in `agent_meta.json`/`done.json` into the directory's owner ids. So it treats
  the starter dir as a monitor member. `_owner_paths(proc)` then resolves to the member
  dir, which is not the starter dir, and `_target` raises
  `cannot verify monitor proc … owns <starter dir>`. `discover_monitors()` walks
  `sorted(plan.artifact_dirs)`, so the oldest starter (`--plan`) aborts the whole batch.
- The codebase already documents this trap. `sase.monitor_state.is_monitor_member_role`
  says "`monitor_id` is written to both the monitor member and the agent that started
  it, so it cannot classify a row on its own." `_target` ignores that rule.
- Second effect of the same bug: a starter misclassified as a monitor would also be
  skipped by `_live_artifact_target` and by `_release_artifact_workspace`, because both
  use `plan.artifact_dirs - monitors.keys()`.

A read-only probe on the real batch showed what the fix does. It built a `WipePlan` of
the 15 artifact dirs, called `discover_monitors()`, then `_verify()`, with starters
excluded via `is_monitor_member_role`. Discovery then returns exactly the 6 real monitor
members (`--mon`, `--mon-0` … `--mon-4`), and every one passes `_verify()`. So this one
classification fix is what unblocks the command.

## Changes

### 1. Classify starter dirs correctly in `_wipe_monitors._target`

In `src/sase/agent/names/_wipe_monitors.py`:

- Record whether the proc-store snapshot claimed the path _before_ merging marker ids
  (`claimed = bool(ids)` on entry). `discover_monitors` passes snapshot owners and
  `_fresh` passes `{target.monitor_id}`, so both callers already give this signal.
- Add a small private helper (for example `_is_monitor_starter(meta)`). It returns
  `True` only on **positive** non-member evidence in `agent_meta.json`:
  - `agent_session_role_value(meta)` (from `sase.plan_chain`) is a non-empty role other
    than the monitor role, or
  - there is no explicit role, but `agent_session_role_for_suffix(meta["role_suffix"])`
    resolves to a known non-monitor role, or
  - `meta["monitor_member_agent_name"]` is a non-empty string different from
    `meta["name"]`. Only `capture_monitor_handoff` writes this, and only on starters.

  Reuse `is_monitor_member_role` and `MONITOR_AGENT_SESSION_ROLE` from
  `sase.monitor_state` rather than hard-coding `"monitor"`.

- In `_target`: if `not claimed` and `meta` is non-empty and
  `_is_monitor_starter(meta)`, return `None`. The starter's marker `monitor_id` (and any
  `done.json` `monitor_id`) then never counts as an ownership claim. The dir goes
  through the normal artifact path: live-PID stop through `_live_artifact_target`,
  workspace release, and removal.
- Keep every other path strict and fail-closed:
  - a directory the snapshot claims is never downgraded, whatever its role metadata;
  - a member that lost `agent_meta.json` still resolves from `done.json` or the
    snapshot;
  - legacy metadata with no role, no known suffix, and no member name keeps today's
    behaviour, so an unprovable owner still blocks the batch.
- Update the module or function docstring with one sentence on why starter markers are
  excluded.

### 2. (decision `collapse_batch_errors` = `collapse`) De-duplicate per-name batch errors

`_wipe.py` merges all plans into one `execute_wipe_plan` call and copies its single
error onto every name's result. `_forced_reuse.wipe_force_reuse_owners` (around the
`f"agent name '{name}' reported errors: "` line) then prints that error once per name,
and so does the matching block in `_session_owners.py` (around line 409). In both
places, group names whose `result.errors` tuples are identical and emit one line per
group, in first-seen order: `agent name 'a' reported errors: …` for one name, or
`agent names 'a', 'b', 'c' reported errors: …` for several. Do not change
`raise_forced_reuse_batch_errors`' `completed`/`remaining` bookkeeping or the
`ForcedReuseCleanupBatchError` fields. Callers use those for retries.

> [!decision] collapse_batch_errors = keep Skip section 2 entirely and its test.
> Sections 1 and 3 stand alone.

### 3. Regression tests

Add a new test module, `tests/test_agent_name_wipe_monitor_starters.py`, so the existing
`tests/test_agent_name_wipe_monitors.py` does not grow. Reuse its sandbox pattern:
`SASE_HOME` under `tmp_path`, `_wipe_monitors._WAIT_SECONDS` patched down, and
`request_user_kill` patched to fail on any raw monitor kill. Reuse
`tests.monitor._ghost_fixtures.seed_monitor`, `MONITOR_ID`, and
`tests.monitor._fixtures.make_starter_agent` / `DEAD_PID`. Cases:

1. **Starter and member wiped together succeed.** Build a member with `seed_monitor`
   (parametrize `status` over `success` and `running`) and a starter dir in the same
   project and session (`acme--plan`, a different timestamp, `pid=DEAD_PID`,
   `monitor_id=MONITOR_ID`, plus a `done.json`). Parametrize the starter's identifying
   metadata:
   - explicit `agent_session_role="root"`, `role_suffix="--plan"`;
   - no role, `role_suffix="--plan"`;
   - no role or suffix, `monitor_member_agent_name="acme--mon"`.

   Assert that `discover_monitors(plan)` keys are exactly `{member}`, that
   `execute_wipe_plan` returns no errors, and that both dirs are removed. For `running`,
   also assert the proc ends `killed` with `stop_requested_by == "force_reuse_cleanup"`.

2. **The starter's workspace is released.** In the combined case, spy on
   `_wipe_execute._release_artifact_workspace` and assert it was called for the starter
   path and not for the member path.
3. **A starter-only wipe never touches a monitor it does not own.** The plan holds only
   the starter dir, and the member is `running`. Expect no errors, the starter removed,
   the member dir still present, and the proc still `running` with no
   `stop_requested_at`.
4. **Unprovable legacy owners still fail closed.** A dir whose meta has
   `monitor_id=MONITOR_ID` but no role, no known suffix, and no member name (`name` e.g.
   `acme`) should keep today's behaviour: the plan is blocked with the
   `cannot verify monitor proc` error and nothing is removed.
5. (`collapse_batch_errors = collapse` only) Make two names share one failing execution,
   for example through the existing helpers in `tests/_agent_name_wipe_helpers.py` or by
   stubbing `execute_wipe_plan` to return one error. Assert the raised
   `ForcedReuseCleanupBatchError` message contains the shared error text exactly once
   and names both agents, and that `remaining_names` still lists both.

The existing tests in `tests/test_agent_name_wipe_monitors.py`,
`tests/test_agent_names_forced_reuse.py`, `tests/test_agent_name_wipe*.py` and
`tests/monitor/test_monitor_member_loss.py` must keep passing unchanged.

## Verification

- Read `lint_and_test.md` with `/sase_memory_read` before finishing, then run
  `just check`. Do not run `just check-full`; it is not requested here
  (`decisions:check-full-is-explicit`).
- Optional read-only sanity check on this host's real data, if it exists: build a
  `WipePlan` over the 15
  `~/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202612/19/` dirs from the error.
  The stamps are 20261219002832, 002833, 152648, 162832, 164854, 170507, 172347, 184845,
  151857, 153843, 163956, 165924, 171810, 173253 and 151020. Call only
  `discover_monitors()` and `_verify()`. Both should succeed with 6 monitor targets. Do
  **not** call `execute_wipe_plan`, `stop_monitors`, or `verify_monitors` on real data.
  Do **not** run `sase bead work sase-1zz.6.4 -Y`: it kills the epic's WAITING agents
  and relaunches them, which is the user's call.

## Rollout note for the final report

After this lands, the user's global `sase` must be reinstalled before rerunning
`sase bead work sase-1zz.6.4 -Y`. Agents must not run `just install` themselves
(`decisions:global-install-is-human-only`). If the reinstall is needed, propose it
through `/sase_gate`. Otherwise just tell the user.

## Non-goals

- Moving forced-reuse monitor custody into `sase-core`. This bug is a misclassification
  inside existing Python code, and the fix keeps that code where it is. A future
  migration would follow `decisions:rust-core-required` and the Rust core boundary note,
  but it is out of scope here.
- Changing what `capture_monitor_handoff` writes to starter metadata. Other readers use
  `monitor_id` on starters, for example `instructions/_readout_classify.py` handoff
  classification and the agent listing's starter/member split.
- The ~34 s `force_reuse_cleanup` slow-launch stage.
