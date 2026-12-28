---
tier: epic
title: Cut SASE's idle CPU use on the MacBook
goal: "SASE uses 60% of one core or less on the idle MacBook, down from about 90%, and
  every SASE feature that works there today still works.

  "
decisions:
  epic_recovery:
    ask: Check for stranded epics on the Mac every five minutes instead of every minute?
    default: true
    why: It is a fallback path, and the Mac runs at most two agents.
    answer: true
  tmux_refresh:
    ask: Refresh the Mac's tmux status line every 10 seconds instead of every 2?
    default: true
    why:
      It costs about as much CPU as the TUI. The timer and load figures update less
      often.
    answer: true
  process_checks:
    ask: Where should the new macOS process checks live?
    choices:
      python: Small change to the existing helpers; ships without a new core build
      rust: Shared with other frontends, but needs a new core binding and a pin move
    default: python
    why: The current checks are in Python, and the stored format does not change.
    answer: python
  agent_limit:
    ask: Lower the Mac's agent limit from two to one as well?
    default: false
    why: It has little effect on idle CPU.
    answer: false
phases:
  - id: cache
    title: Let an old bead cache rebuild itself
    depends_on: []
    size: medium
    description:
      "cache: make sase-core rebuild a bead cache from an older schema instead of
      failing on it, and move the core pin in sase."
  - id: process-checks
    title: Check processes on macOS without starting ps
    depends_on: []
    size: medium
    description:
      "process-checks: read process state, start time and boot time through macOS system
      calls, keeping the commands as a fallback."
  - id: check-order
    title: Do the cheap check first
    depends_on: []
    size: small
    description:
      "check-order: skip workspace lookups for Patches that need no check, and skip a
      second Git cleanup when nothing changed."
  - id: mac-recipe
    title: Measure SASE's CPU and memory on macOS
    depends_on: []
    size: small
    description:
      "mac-recipe: add a macOS measurement recipe to the performance runbook and record
      the Mac's numbers before any fix."
  - id: cleanup-trigger
    title: Start the cleanup job only when a process has died
    depends_on:
      - cache
      - process-checks
    size: medium
    description:
      "cleanup-trigger: add a process_exit job trigger so stale_running_cleanup stops
      starting every five seconds for nothing."
  - id: mac-settings
    title: Mac settings
    depends_on:
      - mac-recipe
    size: small
    description:
      "mac-settings: turn off one Linux-only job on the Mac, slow three others, and
      apply the reviewer's tmux and agent limit choices."
  - id: mac-rollout
    title: Update the Mac, measure and check it
    depends_on:
      - cache
      - process-checks
      - check-order
      - mac-recipe
      - cleanup-trigger
      - mac-settings
    size: medium
    description:
      "mac-rollout: put the changes on the Mac after approval, measure again, check that
      its features work, and record the result."
proposed_by: bbugyi200.athena.sase-26s.plan
proposed_with: claude/opus
parent_bead: sase-26s
decided_by: reviewer
decided_via: tui
create_time: 2026-12-28 15:53:10
status: wip
---

- **PROMPT:**
  [prompts/202612/mac_cpu_diet.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/mac_cpu_diet.md)

# Plan: Cut SASE's idle CPU use on the MacBook

Delivers `sase-26s`. It follows the recommendation in
`research:202612/macbook_sase_cpu_diet/macbook_sase_cpu_diet__final.md` (registered as
`file:explicit:b00f77c12bce3ee4f7851aad`): fix the waste first, and change Mac settings
last. Bryan has not reviewed that report.

## What we know

SASE uses about 90% of one core on the idle Mac. Its own budget for an idle host is 40%.
The report expects these changes to reach 55–60%, so this epic aims for 60% or less. The
40% budget stays the goal for a later round.

| Cause                                                               | Fixed in          | Expected saving (points) |
| ------------------------------------------------------------------- | ----------------- | -----------------------: |
| Bead cache stuck on an old version, so each read replays all events | `cache`           |                      4–5 |
| TUI starts `ps` and `sysctl` several times a second                 | `process-checks`  |                  up to 9 |
| `stale_running_cleanup` starts every 5 seconds for nothing          | `cleanup-trigger` |                      5–6 |
| Patch checks look up workspaces before the Patch status             | `check-order`     |                      3–4 |
| Jobs that run more often than the Mac needs                         | `mac-settings`    |                  about 7 |
| Leftover gateway and Telegram receiver, failing host loop           | `sase-26r`        |                      3–5 |

I checked the main claims against the code, athena and the live Mac (read-only):

- **Cache.** `heal_schema_in_place` and `invalidate_cache_in_place` both apply the new
  schema before anything looks at the version. All eight bead caches I found on athena
  are still at version 3 and have no `works_on` column.
- **Process checks.** The direct call took 0.002 ms against 4.4 ms for one `ps`, and
  returned the same start time. Two details are missing from the report: zombies are
  only visible when the call's `arg` is 1, and processes owned by root return `EPERM`.
- **Cleanup job.** It does more than release dead claims, so a plain "is anything dead?"
  check is not enough. See [`cleanup-trigger`](#cleanup-trigger).
- **CPU counters.** macOS reports each process's own CPU and that of its finished
  children, so two snapshots are enough to measure every routine.

## Differences from the report

- **Two measurements instead of three.** The report wants a new baseline after the cache
  fix and `sase-26r`. Each fix here affects a different process, so one measurement
  before and one after, split by process, still shows what each did. It also saves an
  extra Mac update.
- **Two of the report's open questions are settled here.** This epic owns the cache fix,
  because no phase of `sase-26h.1` covers it. Nobody deletes the old cache files by
  hand: the store's own rules forbid removing a cache that a running process may have
  open, and the fix rebuilds them.

## Rules for every phase

- `sase-26r` owns the leftover gateway and receiver, the failing host loop, the shutdown
  order and the outdated launchd file. Do not touch those. It also moves a helper into
  `src/sase/core/process_identity.py`, so work from the latest `master`.
- Shared rules belong in `sase-core`; reading the machine stays in Python
  (`decisions:rust-core-required`).
- No feature flag: each phase is complete on its own and has no old branch to keep.
- No memory note changes.
- Verify with `sase tool run check` in each repo you change
  (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).

## Phases

### cache

First check that nobody has fixed this on `sase-core` `master` or under `sase-26h.1`. If
so, only confirm the tests below exist and that the pin includes the fix.

Work in `sase-core`, `crates/sase_core/src/bead/read_model/store.rs`:

1. Before applying `CACHE_SCHEMA_DDL` to an existing file, read `schema_version` from
   its `meta` table. If it is older than `READ_MODEL_SCHEMA_VERSION`, drop and recreate
   the tables with the logic in `recreate_cache_tables_in_place`. Do this in both
   `heal_schema_in_place` and `invalidate_cache_in_place`.
2. Decide and recreate inside one write transaction. When two processes race, the second
   must see the new version and leave the tables alone.
3. Keep today's additive healing for a file with no tables or no version.
4. Extend `newer_cache_version_reason` to the schema and reducer versions. It compares
   only the crate version, which was 0.47.4 both before and after the change that caused
   this. Without it, an old process still running can downgrade a cache that a newer one
   just built.

Never delete or replace the live file.

Tests, next to `tests_version.rs`:

- A cache with the real version 3 tables (no `works_on`) and rows upgrades on the first
  snapshot read, the first indexed read and the first mutation. Afterwards it matches a
  full replay, and the next read is served from the cache.
- Several readers that start together on a version 3 file end with one healthy version 4
  cache.
- A cache with a newer schema or reducer version is left untouched, and the read
  replays.

Commit both repos in one declaration so the host moves `sase-core-revision.txt`. Then
note the fix on `sase-26h.1`, which has the open report of this bug.

### process-checks

Change `src/sase/core/process_identity.py` and `src/sase/ace/hooks/processes.py`. The
code paths for Linux stay as they are.

- Add one small helper module that loads the system libraries on first use, on macOS
  only. It offers the boot time (`sysctlbyname("kern.boottime")`) and, for a pid, the
  start time and zombie state (`proc_pidinfo`, flavor `PROC_PIDTBSDINFO`, with `arg` set
  to 1).
- Use it for the boot ID, the start time and the zombie check.

| Result of the call                             | What to do                                    |
| ---------------------------------------------- | --------------------------------------------- |
| Full record                                    | Use it; status 5 is a zombie                  |
| `ESRCH`                                        | The process is gone; do not start `ps`        |
| `EPERM`, a short record, or no library to load | Fall back to today's `ps` or `sysctl` command |

- Identity strings must not change: `darwin-<boot seconds>:<start seconds>`. Records
  written before the update must still match.
- Do not cache the boot time. macOS can shift it when the clock is corrected, and a
  stale copy could make live agents look dead.

> [!decision] process_checks = rust Put the two system calls in a small `sase_core`
> module with a binding, and call it from the same two Python files with the same
> fallback. Commit both repos together, and rebase on the `cache` phase if both move the
> pin.

Tests: fake the library calls to cover each row of the table, on Linux too. Add tests
that run only on macOS and compare the direct result with `ps` for a live, a zombie, an
exited and a root-owned process. Add one that polls live sessions (`live_sessions()`,
which the TUI calls twice a second) and fails if anything starts a process. Then run the
macOS tests on the Mac over SSH from a temporary copy, without touching its installed
SASE. If the Mac is offline, leave that to `mac-rollout` and say so on the bead.

### check-order

In `src/sase/axe/check_cycles.py`, call `get_workspace_directory` last:

- `_start_comment_checks`: first require status `Mailed`, no pending check, and a
  comment entry that allows a start.
- `_start_cl_submitted_check`: first apply the cache throttle, the pending check, the
  parent status and the PR URL. Keep updating the throttle in the same cases as today.

In `src/sase/agents_sync/_publication_state_repair_service.py`, `_apply_project_locked`
cleans the clone at the start and again at the end. Skip the second cleanup only when
all of these hold: the pull succeeded, the report has no error, nothing was changed or
committed, and one `git status --porcelain --ignored --untracked-files=all` over the
payload paths prints nothing. Leftover publication scratch files must still be swept. In
every other case, clean up as today.

Tests: a Patch that is not `Mailed` causes no workspace lookup; the checks that start
are the same as before; an unchanged window runs one cleanup; a leftover ignored file, a
changed window and a failed window each still run two.

### mac-recipe

Add a macOS section to the idle-host part of `docs/contribute/perf-runbook.md`. The
current recipe reads `/proc`, so it works only on Linux.

- **CPU.** Take two snapshots 30 minutes apart with `proc_pid_rusage`. For the TUI, the
  service host, the scheduler, each routine, the Telegram receiver and the gateway,
  report the process's own CPU and that of its finished children, as a percentage of one
  core. Do not poll in between. Convert the counters with `mach_timebase_info`: on the
  M1 they are not nanoseconds.
- **Memory.** Report each process's physical footprint and the total.
- **Job starts.** Report starts per minute and the share that did nothing, from the
  routine `metrics.json` files.
- **tmux.** Report what the tmux server and its children use on a separate line, outside
  SASE's total.
- Flag any process that started or ended during the window, so a restart does not go
  unnoticed.

Run it on the Mac before the other phases are deployed there, and add the result as the
"before" column of a table. Note the SASE commit, whether the TUI was open, and any
agents that ran. Use `/sase_monitor` for the wait. If the Mac is offline, use the
report's table as "before" and say so.

### cleanup-trigger

`stale_running_cleanup` runs every five seconds because a process can die without
touching a file. Add a job trigger that notices this inside the `hooks` routine, so the
job starts only when there is something to do.

**The trigger.** `process_exit`, with a required `max_quiet`, next to `always`,
`git.commits_since` and `fs`:

```yaml
trigger:
  provider: process_exit
  max_quiet: "60s"
```

- **In `sase-core`** (`axe_chop`): config validation, the request field and the
  decision. Python sends a token for the dead owners it found, whether work is still
  settling, or an error. The job runs on an error, on settling work, on a changed token,
  or after `max_quiet`. Otherwise it is skipped.
- **In `sase`** (`chop_policy_snapshots.py` and its callers): gather the observation.
  Also update the config schema and `_TRIGGER_PROVIDERS`.

**What it must watch.** Everything the job acts on:

| Input                                                           | How it counts                        |
| --------------------------------------------------------------- | ------------------------------------ |
| Workspace claims in every project, also disabled ones           | Dead owners go in the token          |
| Active proc rows, including monitor supervisors                 | Dead owners go in the token          |
| Notes about agents that were cut off, queued settlement repairs | Settling work: run on every tick     |
| Hijack records still being resolved                             | Settling work: run on every tick     |
| Records that can stay for days, such as latched hijacks         | In the token, never as settling work |

- An owner that died in the last two minutes also counts as settling work. Some claims
  are released only after a grace period, and those retries must stay as fast as they
  are now.
- Dead claims that are kept on purpose (athena had 11) must not start the job on every
  tick. They are why the token exists.
- If any input cannot be read, run the job.
- Keep the check cheap: cache parsed files by their identity, do not decode the agent
  index, and start no processes. Aim for under 5 ms per tick on athena.

Use the trigger for the `hooks` copy in `src/sase/default_config.yml`. The five-minute
copy in `checks` keeps running unconditionally as a backstop. This changes every
machine, not only the Mac.

Tests:

- An idle tick starts no job.
- A process that dies without touching a file is cleaned up on the next tick.
- A claim in its grace period is retried on every tick and released on time.
- A dead claim that is kept on purpose starts the job once, then only every `max_quiet`.
- Each input in the table can start the job by itself, and an unreadable one starts it
  too.
- The import budget tests for routine processes still pass.

Update the text about this job and the trigger list in `perf-runbook.md`,
`scheduler-jobs.md`, `scheduler-default-routines.md` and the scheduler config reference.

### mac-settings

In the `chezmoi` repo, edit `home/dot_config/sase/sase_kellys_mbp.yml`, with a short
comment on each change that says why it is there:

| Job or routine                          | Change          | What you give up                                      |
| --------------------------------------- | --------------- | ----------------------------------------------------- |
| `checks` / `orphan_agent_scope_reap`    | Off             | Nothing; it works only on Linux                       |
| `usage`                                 | Every 5 minutes | Usage figures up to five minutes old, instead of two  |
| `waits` / `epic_liveness`, `epic_rearm` | `run_every: 5m` | Stranded epics are recovered up to four minutes later |

> [!decision] epic_recovery = no Leave `epic_liveness` and `epic_rearm` at one minute.
> Change only the other two.

> [!decision] agent_limit Set `max_running_agents: 1` and update the comment above it. A
> limit saved in the TUI wins over this, so mention that on the bead.

Turn nothing else off. `external_pr_mirror`, `agent_state_refresh`, `comments`,
`bead_task_triage`, `bob_dispatch`, `bob_dispatch_lane`, `external_issue_mirror` and the
Telegram jobs (`decisions:one-telegram-bot-per-machine`) all do work for the Mac itself
or cost under two points.

> [!decision] tmux_refresh In `home/dot_config/tmux/tmux.conf`, set `status-interval` to
> 10 on macOS and keep 2 on Linux. Correct the comments in the `tmux_*` scripts that
> name the two-second interval, and extend `tests/bash/tmux_conf_portability_test.sh`.

Compare the merged configuration before and after, and confirm that only these fields
changed. Follow the repo's rule to run `chezmoi update -a --force` after the commit
lands.

### mac-rollout

1. **Get ready.** Check that the Mac is awake and on AC power, that no agent is running
   there, and that the phases above are on `master`. If `sase-26r` has not landed, go on
   and label the numbers as measured without it.
2. **Ask.** Create one `/sase_gate` that covers updating SASE on the Mac
   (`sase update`), applying the dotfiles and restarting its SASE service and TUI.
   Agents do not replace a global install on their own
   (`decisions:global-install-is-human-only`). The Mac also updates itself overnight, so
   first check whether it already has everything.
3. **Check the settings.** `sase axe job list` on the Mac must show the new values. The
   report's comparison left out the Bob plugin's settings, so look at those jobs too.
4. **Check the cache.** After one read, each bead cache on the Mac is at version 4, and
   `sase bead doctor --verify-cache` finds no difference.
5. **Measure.** Run the `mac-recipe` recipe for 30 minutes with the TUI open and idle.
6. **Check that the Mac still works.** Confirm from logs and state: jobs run without new
   errors, no `ps` or `sysctl` comes from the idle TUI, one Telegram receiver runs, and
   a local agent and a waiting agent finish. Never edit the Bob vault. List what only
   Bryan can try: start a `mac` Bob task, answer a gate from Obsidian, and reply in
   Telegram.
7. **Record.** Add the "after" column to the runbook table and compare it with the
   target: 60% of a core or less, 25 job starts a minute or fewer, and memory before and
   after.

If something broke, undo that change and say which. If the total is above 60%, record
the real number and the largest remaining costs. Do not switch off more jobs to reach
it.

Add `PROPOSED FOLLOW-UP:` notes for what the numbers support. Likely ones are
`sidecar_sync`, `bob_dispatch`, `bead_task_triage`, a TUI file watcher for macOS, and
running the 14 routines in fewer processes to save memory. The last needs its own plan,
because it makes routines less isolated from each other.

## Out of scope

- Remote Rust builds on the Mac. They caused the worst of the load in the screenshot,
  but they are not SASE's own CPU use.
- The larger bead-store changes in the earlier reports. They work around a cache that
  this epic repairs.

## Landing

The land agent checks the phase results and turns supported follow-ups into task beads.
**Before it closes this epic**, it records the return for the sponsoring bead, with the
measured numbers filled in:

```bash
sase bead return sase-26s -o done \
  -s "SASE on the idle Mac now uses <after>% of a core, down from <before>%; no Mac features removed" \
  -v "Run the macOS recipe in docs/contribute/perf-runbook.md, then try a mac Bob task, an Obsidian gate and a Telegram reply" \
  -e plan:202612/mac_cpu_diet.md \
  -e research:202612/macbook_sase_cpu_diet/macbook_sase_cpu_diet__final.md
```

If a label does not resolve, use this plan's ref from `sase bead read`, and
`file:explicit:b00f77c12bce3ee4f7851aad` for the report. If the 60% target was missed,
say so in the summary.
