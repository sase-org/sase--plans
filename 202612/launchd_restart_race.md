---
tier: tale
size: medium
title: Make the macOS service host survive the restart after an update
goal:
  A `,E` update on a Mac restarts the SASE service host every time, so Gateway and
  Scheduler come back without anyone pressing `!x`.
proposed_by: bbugyi200.athena.sase-25q--review
proposed_with: codex/gpt-6.3-astra
bead: sase-25q
create_time: 2026-12-27 10:31:26
status: wip
---

- **BEAD:**
  [sase-25q](https://github.com/sase-org/sase--beads/blob/main/pages/sase-25q/README.md)

# Make the macOS service host survive the restart after an update

Work for task bead `sase-25q`. Bryan's report: after updating with `,E` on the MacBook,
the Services tab shows the host stopped, Gateway "exited", and Scheduler "exited with
code 0".

## What goes wrong

The update itself succeeds. The restart after it fails, and leaves the host down.

After an update the TUI re-execs with `--restart-service`. In
`src/sase/ace/tui/actions/axe_display/_refresh_full.py`, startup calls
`restart_service_host()` if the host appears to be running. If it appears down and
auto-start is enabled and allowed, startup calls `start_service_host()` instead. With
the LaunchAgent installed, the restart reaches `control_installed_service("restart")` in
`src/sase/service/platform_definition.py`, which runs `launchctl bootout` and then
`launchctl bootstrap` with nothing between them. `bootout` only _asks_ launchd to stop
the job and returns at once. The host needs a few seconds to stop its children, and
until it has gone launchd refuses the `bootstrap`. The old host then exits, and nothing
starts a new one.

The saved TUI toasts (`~/.sase/logs/tui_toasts.jsonl`, converted from UTC) and launchd's
log show both failures on 2026-12-27 in Mac local time (EST).

| Update | TUI toast "Service host restart failed: launchctl bootstrap … 5: Input/output error" | launchd log "removing service: sh.sase.service" |
| ------ | ------------------------------------------------------------------------------------ | ----------------------------------------------- |
| First  | 07:44:12                                                                             | 07:44:13.657                                    |
| Second | 10:09:44                                                                             | 10:09:47.397                                    |

The following measurements used throwaway launchd jobs on the same Mac (macOS 26.5).
Older macOS releases were not tested.

| Situation                                   | Result                                                                              |
| ------------------------------------------- | ----------------------------------------------------------------------------------- |
| `bootout`, job needs 3s to stop             | Returns 0 immediately; `launchctl print` returns 0 with `state = SIGTERMed`         |
| `bootstrap` while the job is stopping       | Exit 5, `Bootstrap failed: 5: Input/output error`                                   |
| `print` after removal, then `bootstrap`     | `print` returns 113, `Could not find service`. The subsequent `bootstrap` succeeds. |
| `bootstrap` on a job that is already loaded | Also exit 5 with the same text, whether the job is running or idle                  |
| `kickstart` (no `-k`) on a running job      | Exit 0, no change                                                                   |
| `kickstart` on a loaded job that has exited | Exit 0, job starts; the call blocked 9s on launchd's throttle                       |
| `kickstart` while the job is stopping       | Exit 0, but the job never comes back                                                |
| `bootout` on a job that is not loaded       | Exit 3, `No such process`                                                           |
| Job needs 12s to stop, no `ExitTimeOut` key | launchd sends SIGKILL after 5s                                                      |
| Job needs 8s to stop, `ExitTimeOut` of 30   | Stops cleanly after 8s                                                              |

Two more defects follow from the table, and both sit on this same path:

- **Start fails when the job is already loaded.** `darwin_bootstrap` forgives an
  "already bootstrapped" message, but the measured failures returned the generic exit 5
  message. On this Mac, `sase service start` therefore reports an error against a
  running host and fails to revive a loaded host that has exited.
- **launchd killed the slow test job after 5s.** Our plist sets no `ExitTimeOut`. In
  `host_spawn.py`, the host stops children sequentially, allowing each its configured
  `stop_timeout_seconds` plus up to 5s after SIGKILL. `sase-197` records stops of 2–14s
  on Linux. Killing the host mid-shutdown could leave children running in their own
  sessions (`start_new_session=True`, plist `AbandonProcessGroup`). That could interfere
  with the next host's launches. This risk is inferred from the code. No duplicate
  Scheduler or Gateway was observed, and `handover_scheduler()` in `host_support.py`
  checks for an existing Scheduler before launching another. The longer timeout gives
  the host a chance to finish cleanup.

## The change

All of it is process handling around `launchctl`, so it stays in Python
(`decisions:rust-core-required` keeps process side effects there). Linux behavior does
not change.

### 1. Wait for launchd to finish the stop

Use one monotonic deadline per Darwin lifecycle action. In `control_installed_service`
(`platform_definition.py`), start the `SERVICE_HOST_LIFECYCLE_TIMEOUT_SECONDS` budget
(120s) before the first command and share it across both halves of restart. Today the
default runner gets a fresh 120s **per command**. Cap each Darwin subprocess timeout and
sleep by the remaining time and issue no further commands after expiry. Keep the
one-argument `CommandRunner` interface for injected runners. Give standalone calls from
init and uninstall a deadline too, preserving their existing shorter command timeouts.

In `src/sase/service/platform_managers.py`:

- Add a small lifecycle helper for `launchctl print <service-target>`. A zero exit means
  loaded. Read the first job-level `state = …` line, ignoring nested coalition states.
  Treat a `SIG` prefix as a stopping heuristic. Only `SIGTERMed` was observed, and
  `launchctl` warns that the output format may change. Other or missing states count as
  loaded without a known stop in progress.
- Only a recognizable service-not-found result from `print` (exit 113 on this Mac or an
  explicit `Could not find service` diagnostic) confirms absence. Surface other probe
  errors through `require_ok` so they cannot authorize a bootstrap or plist removal.
  Leave `darwin_unit_active` and its user-disabled inspection behavior intact.
- On every lifecycle command, propagate runner failures through `require_ok`
  immediately, before probing or retrying (124 timed out, 125 blocked under pytest, 127
  could not run).
- After a successful `bootout`, poll every 0.1s until confirmed absence, regardless of
  state text. On a failed `bootout`, probe once. Succeed on confirmed absence (the
  observed exit 3 from `bootout`), wait for a stopping job, and raise the original
  bootout error for any other loaded job. If the job stays loaded until the deadline,
  raise `RuntimeError` naming the label and the timeout.

Poll rather than use `launchctl bootout --wait`: Apple documents that flag as able to
block indefinitely, and older macOS releases may not have it.

`stop`, `restart`, and `sase service uninstall --yes` all call `darwin_bootout`. An
unconfirmed stop must prevent both restart's bootstrap and uninstall's plist unlink.

### 2. Make start work from any state

`darwin_bootstrap` becomes "make sure the job is loaded and started", within the same
time limit:

- **Stopping:** wait until it is absent, then bootstrap. Never kickstart here; the table
  shows that is a false success.
- **Absent:** bootstrap. Success uses the plist's `RunAtLoad`. On a launchctl failure,
  recheck and follow the stopping or loaded branch if the state changed. While still
  absent, space retries by 0.1s for up to 5s from the first failure, within the overall
  deadline. Preserve launchctl's error on exhaustion.
- **Loaded:** `launchctl kickstart <target>` without `-k`. It does nothing to a running
  host and starts one that has exited. Check its result with `require_ok`.

Remove the "already bootstrapped" text match. `apply_service_init` keeps skipping this
call for a user-disabled or already active job.

### 3. Give the host time to stop

- Add an integer 90s stop-limit constant to `src/sase/service/platform_models.py`, next
  to `SERVICE_HOST_LIFECYCLE_TIMEOUT_SECONDS`, and extend the comment there to say how
  the two relate: the stop limit must stay below the lifecycle limit.
- Emit it as `ExitTimeOut` in `render_launchd_plist` (`platform_units.py`). 90s matches
  the systemd default that Linux hosts already get. The cost is that a wedged host could
  delay a macOS logout by that long instead of 5s.

An installed plist does not pick this up by itself. `sase service init --check` and
`sase doctor` will report the plist as out of date, `sase service init --yes` rewrites
it, and the next restart loads it. The old job still stops under its original timeout
during that restart. The first `,E` that installs this change already uses the new wait
and retry logic, even with the old plist.

### 4. Tests

- Make `_DarwinManager` in `tests/service/service_platform_helpers.py` behave like the
  table: a configurable number of `print` calls that report `state = SIGTERMed` after a
  bootout, exit 5 for a bootstrap on a loaded or stopping job, exits 113 and 3
  respectively for `print` and `bootout` on an absent job, a loaded but idle state, and
  `kickstart` with its false success while stopping.
- Add cases to `tests/service/test_service_platform_darwin.py`:
  - A restart with a slow stop succeeds, and no bootstrap is sent before the job is gone
    (this must fail on today's code with the error from the toast).
  - Stop waits for removal even if `print` has no state line, and succeeds if already
    absent.
  - A failed bootout with a still-running job surfaces its error immediately.
  - An unexpected `print` error prevents bootstrap on restart and leaves the plist in
    place on uninstall.
  - Start on running and idle jobs uses plain `kickstart` and propagates errors. Start
    on an absent job bootstraps. A stopping job with a later nested `state = active`
    must reach absence before bootstrap, with no intervening kickstart.
  - A transient bootstrap failure is retried, and a lasting one reports launchctl's
    message. If a failed bootstrap finds a loaded job on recheck, follow the loaded
    branch.
  - A job that never goes away fails at the limit with a clear message.
  - Runner failures (124, 125, 127) fail immediately without retries.
  - The parsed plist carries `ExitTimeOut` as the integer 90, below the lifecycle limit.
- In `test_darwin_uninstall_and_start_use_native_manager`, check only the calls made by
  `start`. Today the earlier init bootstrap alone satisfies the assertion.
- `test_darwin_lifecycle_uses_budget_timeout_without_injected_runner` uses a fake that
  answers 0 to everything, so `print` would report the job as loaded forever. Back it
  with the improved fake. With a controlled clock, assert that the first command gets
  120s and that elapsed stop time reduces the timeout available to bootstrap.
- Patch the clock and sleep in these tests, so none of them waits in real time.
- Extend the manual Darwin checklist in that test file with one line:
  `sase service restart` brings the host back with a new pid.

### 5. Docs

In `docs/reference/agents/service-host.md`, where `start`, `stop`, and `restart` are
described, add two or three sentences: on macOS `stop` and `restart` wait for launchd to
finish stopping the host, `start` is safe on a host that is already running, and a plist
installed before this change needs `sase service init --yes` and then
`sase service restart` to get the longer stop limit.

## Verification

1. `just install-venv` if the checkout needs it, then the Darwin and Linux platform
   tests and `tests/ace/tui/test_axe_startup_host_lifecycle.py`.
2. Run `sase tool run check` (`decisions:guarded-recipes`). Skip `just check-full`
   (`decisions:check-full-is-explicit`).
3. If an authorized, isolated macOS test environment is available, exercise the changed
   Darwin helpers directly with a `NativeServiceDefinition` using a unique throwaway
   label, a temporary plist and a script that takes about 3s to stop.
   `control_installed_service` resolves the installed unit itself, so avoid that entry
   point for this live test. Confirm a new pid after bootout and bootstrap, unchanged
   pid on start while running, a new pid on start from idle, and absence after stop.
   Clean up the test job and temporary directory even on failure. Record a skip and the
   reason if this environment is unavailable.

Keep `ssh mac` read-only. Do not copy files to the laptop, create jobs there, or start,
restart, stop, reinstall, or re-initialize Bryan's `sh.sase.service`. The manual
checklist is for the operator. `sase service init --yes` captures the calling shell's
environment, and global installs are for people only
(`decisions:global-install-is-human-only`).

## Finishing the bead

Before closing `sase-25q`, record the return that its description requires. In `-v`,
tell Bryan how to check it: press `,E` on the Mac and see Gateway and Scheduler running
afterwards; and, once, run `sase service init --yes` and `sase service restart` from a
normal Mac terminal for the longer stop limit. Then close the bead with a note saying
what was verified, including whether the real launchd check ran.

## Out of scope

- Why the host's stop takes several seconds. `sase-197` already tracks that.
- Restarting only the changed service procs instead of the whole host after an update.
