---
tier: tale
title: Stop leftover service procs from crash-looping their replacements
goal:
  After one `,E` update that installs the fix on the MacBook, exactly one gateway and
  one Telegram receiver run. A new host cleans up daemons it can identify, and a child
  whose row was already settled cannot freeze supervision.
size: medium
proposed_by: bbugyi200.athena.sase-26r--review
proposed_with: codex/gpt-6.3-astra
bead: sase-26r
create_time: 2026-12-28 14:32:23
status: wip
---

- **BEAD:**
  [sase-26r](https://github.com/sase-org/sase--beads/blob/main/pages/sase-26r/README.md)

# Stop leftover service procs from crash-looping their replacements

Work for task bead `sase-26r`. Bryan's screenshot shows Gateway crash-looping on the
MacBook with `Address already in use` on `127.0.0.1:7629`, and the host error
`invalid proc "tqf05jmkhtg9": cannot begin settlement for terminal status "error"`.

## What goes wrong

These are two separate faults. Both were confirmed on the live Mac with read-only
commands on 2026-12-28 (times are EST).

### Fault 1: a gateway from an earlier host still owns the port

| Time     | What the Mac's proc rows and process list show                                            |
| -------- | ----------------------------------------------------------------------------------------- |
| 09:23:50 | Host 46042 starts gateway pid 87376                                                       |
| 13:59:28 | An update restarts the host. It stops `telegram_receiver` first, then starts on scheduler |
| 13:59:41 | A new host (30218) is up. Gateway 87376 was never signalled and still runs, parent pid 1  |
| 13:59:43 | The new gateway exits with code 1 because the port is taken, and the loop begins          |
| 14:08:09 | After the next restart, a second `telegram_receiver` runs beside leftover pid 30620       |

- `_stop_all_children` in `src/sase/service/host_spawn.py` stops children one at a time.
  Each one may take its full 10s stop timeout.
- `launchctl print` reports `exit timeout = 5` for the Mac's job, so launchd sends
  SIGKILL to the host after 5s. The children run in their own sessions and survive.
- `sase-25q` added `ExitTimeOut` (90s) to the plist yesterday, but an installed plist
  only gets it from a manual `sase service init --yes`. The Mac's plist is still the one
  from Nov 7.
- A new host never looks for daemon children of a dead host. Only the scheduler has a
  handover (`handover_scheduler`).

The leftover receiver does harm too: the Mac's receiver log holds 58
`Conflict: terminated by other getUpdates request` errors.

### Fault 2: the host freezes when another process settles its child's row

`reconcile_running_procs` runs in the TUI, in `sase proc`, and in a scheduler job. When
one of them sees a crashed child before the host's 1s tick does, it settles the row as
`supervisor exited without reporting`. The host's own `begin_proc_settlement` then
raises, because the row is already terminal. In `_settle_exit` that happens before the
restart decision, and in `_observe_exits` before the child is dropped. So every later
tick fails at the same place. The gateway is never relaunched, and start and restart
requests are never read.

This reproduces on Linux in a throwaway `SASE_HOME`: launch a child that exits 1, call
`reconcile_running_procs()`, then call `_reconcile_once()` four times. All four ticks
fail and the child stays in `_children`.

## The change

Keep process and file operations in Python and use the existing store and restart policy
bindings. No `sase-core` change or pin move is needed (`decisions:rust-core-required`).

### 1. Bookkeeping errors never stop supervision

In `host_exits.py`, move the `begin_proc_settlement` + `finish_proc` pair into one
helper that never raises:

- If the store refuses and the row is already terminal (or gone), that is fine. Continue
  silently.
- For any other error, including a failed `get_proc` while checking the row, print one
  line to stderr and continue. Leave any result already recorded intact.

Use it in `_settle_exit` and in `_finish_spawn_failure`. The restart decision, backoff,
and notifications then always run, based on the exit code the host saw itself.

In `host_spawn.py`, handle launch failures per entry so the next entry still runs. If
setup or `reserve_proc` fails, record a spawn failure without starting a child. If
`claim_proc_supervisor` raises or returns no matching row after `Popen`, kill the new
child's own group, reap the child with a bounded wait and close the unused output pipe.
Do the same if the output thread fails to start before `_children` records the child.
Keep track of a child that has yet to exit so it cannot get a second copy.

`_finish_spawn_failure` itself calls `claim_proc_supervisor` before settling a failed
`Popen`. Guard that claim too. Never depend on a second claim succeeding after a claim
failure. Try to finish the row if possible and call `_record_spawn_failure` exactly once
even if the store stays down.

In `host_reconcile.py`, keep the reset of old backoff **before** an explicit request
launch. Remove the `_pending.pop` just **after** `_launch` in
`_consume_one_proc_request`. It discards a new failure's backoff and lets the final
launch loop retry in the same tick.

### 2. Ask every child to stop before waiting for any of them

Split `_stop_child` into "send the stop signal" and "wait, SIGKILL if needed, settle".
`_stop_all_children` signals every live child first. Poll them together so each gets its
own `stop_timeout_seconds` from the signal, even if a child with a longer timeout comes
first. Bound the wait after SIGKILL across the batch too. Check `Popen.poll()` before
signalling, since a previous poll may already have reaped the child and freed its pid.
Keep the single-child behavior of `_stop_child` and catch errors per child in both
stages.

This keeps a slow child from using up launchd's entire stop window before the other
children even get their signals.

### 3. A starting host stops what a dead host left behind

Add `src/sase/service/host_orphans.py` and call it from `run_host` in
`host_lifecycle.py`, once after the first heartbeat and before the first reconcile. At
that point the account check has allowed startup and the host holds the per-home lock.
Keeping the heartbeat first matters because detached start waits only 15s and the
earlier boot check can already take 10s. If shutdown arrives during cleanup, skip the
first reconcile. Catch errors both when listing rows and per row so a bad row cannot
skip the next one or prevent startup.

Read active rows in this home with origin `service-host`, mode `daemon` and
`reserved_by` of the form `service-host:<other host pid>`. Check all earlier hosts,
including daemons that are no longer configured. Only a `running` row with a matching
`supervisor_id` of `<reserved_by>:<proc id>` can authorize a signal. Never signal for an
unclaimed reservation or a row already settling. Preserve any frozen result.

| Process at the row's pid                           | Action                                                      |
| -------------------------------------------------- | ----------------------------------------------------------- |
| Gone, or the row is from an earlier boot           | Settle as lost without signalling                           |
| Alive and proven to be the same process            | Stop its group and confirm exit before settling as `killed` |
| Alive but a different process (the pid was reused) | Settle as lost and send **no** signal                       |
| Evidence missing or ambiguous, or stop unconfirmed | Leave the row active and warn with the proc name and pid    |

- **Identity.** Require a pid above 1, outside the host's own pid and group. The process
  must lead its session and group (`sid == pgid == pid == row.pgid`), as
  `Popen(start_new_session=True)` sets up. Its start must fall between `created_at` and
  `supervisor_claimed_at` allowing for whole-second timestamps. Also match the
  `SASE_SERVICE_PROC` and `SASE_SERVICE_PROC_DIR` values set by `host_support.entry_env`
  to the row's name and this home's service proc directory. A group leader started in
  the same second could otherwise pass. Match exact entries in Linux
  `/proc/<pid>/environ` or in the environment portion of bounded macOS
  `ps eww -p PID -o command=` output. Strip the command shown by `ps -ww` first so
  arguments cannot supply the markers. Never log the environment. Both markers and start
  times were verified read-only for 87376 and 30620.
- **Start time.** Move the token-to-epoch helper in
  `src/sase/notification_gates/execution_owner.py` to
  `src/sase/core/process_identity.py` and use it from both places. Compare `created_at`
  with `current_boot_time_utc()` for earlier boots. The service supervisor id carries no
  boot or start token, and `process_identity_matches` accepts missing evidence. Skip
  signals when either timestamp is invalid or the boot or start time cannot be verified.
- **Stopping.** Send SIGTERM to all verified groups before waiting, with one 10s
  deadline. Immediately before each signal, including SIGKILL for stragglers, check that
  the row is still running and unchanged and the leader still has the same nonempty
  process identity token, group and service markers. Never signal a cached group after
  the leader disappears. Allow a short bounded wait for exit after SIGKILL. These are no
  longer our children, so check liveness, including zombies.
- **Settling.** Call `settle_named_proc` directly. Lost means status `error` with reason
  `supervisor-loss` or `reboot`. Use reason `stop` for a confirmed kill. Name the dead
  host in the message, for example `stopped: left running by service host 46042`, and
  print it to the host log. In `src/sase/procs/submission.py`, let outside
  reconciliation settle dead `service-host` rows but skip its unchecked
  `_signal_leftover_group` for them. Otherwise a racing reader can still signal a
  recycled group. Leave other origins alone.

Leave `handover_scheduler` as it is. It still covers a scheduler with no service row.

### 4. Restarting the host updates an old launchd plist

In the macOS branch of `control_installed_service` (`platform_definition.py`), refresh
the installed plist just before `darwin_bootstrap`, for both `start` and `restart`:

- On restart, wait for `darwin_bootout` to confirm the old job is gone. A failed bootout
  must still prevent both the write and the bootstrap. Keep the existing lifecycle
  deadline and test guard.
- Parse the plist with `plistlib`. Check the expected label and a valid
  `[executable, "service", "run"]` before writing. Render with the **installed**
  executable, including for an alternate home. `installed_native_definition()` passes a
  null resolver, so its rendered command would fall back to bare `sase`.
- Merge the rendered keys over the installed ones, merging `EnvironmentVariables`
  separately so extra entries survive too. Compare the merged and installed dictionaries
  before writing. Formatting alone should never cause a rewrite.
- Write atomically with `write_text_atomic`. If the shape is unexpected or the plist
  cannot be read, parsed or written, leave it alone, warn and still try the normal
  launchd action.
- Never touch the captured environment file. That still needs `sase service init --yes`
  from a login shell.

On `start` an already loaded job gets only `kickstart`. The new limit takes effect when
launchd next loads the plist. Leave the Linux unit unchanged.

### 5. Tests

In `tests/service/`, following the existing scenario helpers:

- **Fault 2 regression:** a child exits 1, `reconcile_running_procs()` settles its row
  first, and the next tick drops the child, schedules the restart, and records no host
  error. A pending restart request is then consumed. This must fail on today's code.
- **Store failures:** fail settlement and the follow-up read, then verify supervision
  continues. Fail claims persistently, including on a failed `Popen`. A spawned child is
  reaped, a restart request reports failure, backoff survives the tick and another proc
  still launches.
- **Stop order:** every live child gets its signal before any wait. Check unequal
  timeouts, a child that ignores SIGTERM and a child already reaped.
- **Leftover procs:** one case per row of the table in section 3, using real sleeper
  processes in their own sessions. Include a same-second unrelated leader, identity
  changing before SIGKILL, a failed first row followed by a good one, and an outside
  reconciler that must not signal the group. Leave oneshots and this host's rows alone.
- **Port case end to end:** drive `run_host` with leftovers from two old hosts, one
  holding a local port and one like the receiver. Check cleanup under the lock after the
  heartbeat and before any launch. The first replacement binds and stays up, and only
  one receiver runs. A refused host must never start cleanup.
- **Plist refresh:** use `_DarwinManager` to check the old file until confirmed removal
  and `ExitTimeOut = 90` at bootstrap. Keep the executable, extra keys, extra
  environment entries and captured file. Check no write when current or after failed
  bootout, continued bootstrap on read or write failure, and the loaded and absent paths
  for `start`.
- **Identity helpers:** Linux and macOS token forms and simulated macOS `ps` output,
  including markers appearing only in arguments.

Update the signal sender list in `tests/test_stop_senders.py` for the split stop logic,
failed claims and orphan cleanup. It counts signal calls per function.

### 6. Docs

In `docs/reference/agents/service-host.md`, replace the sentence that tells macOS users
to run `sase service init --yes` to get the longer stop limit. Explain when launchd
loads the refreshed file and how a starting host handles leftover service procs.

## Not in this change

- **Outside settling stays.** Other processes may still settle a crashed child's row
  first. The host now copes, but that row's message stays
  `supervisor exited without reporting` instead of the exit code.
- **A port held by something SASE did not start** still crash-loops, with the bind error
  in the log. SASE should not kill a process it cannot identify.
- **Slow stops (`sase-197`)** stay open. Section 2 removes the one-at-a-time part, but
  not whatever makes a single child slow. Add a note to that bead saying so.

## Verification and closing

1. Run `just fmt`, the service, proc, process identity and stop sender tests, then
   `sase tool run check` (`decisions:guarded-recipes`).
2. Keep the Mac read-only. Do not install, restart services or kill processes there
   (`decisions:global-install-is-human-only`). Check the path for one `,E` update that
   picks up the fix. A no-op update skips restart.
   - With changed code and working bindings, `src/sase/ace/tui/actions/update_run.py`
     requests a restart. `src/sase/main/ace_handler.py` reopens the TUI with
     `--restart-service`. The Mac's host reports `running` even with the settlement
     error, so `actions/axe_display/_refresh_full.py` calls `restart_service_host` in
     the updated code. This goes through launchd without needing a reply from the old
     host.
   - The old host may be killed at 5s once more, since launchd still has the old limit
     loaded.
   - The restart then writes the new plist. The new host checks all old rows, including
     gateway 87376 and receiver 30620 if still present. Neither pid is a fixed target.
     No manual `service init` or process cleanup is needed.
3. Record `sase bead return sase-26r` with the outcome, summary, check and evidence
   required by the bead's Description before closing it. Bryan's check is to press `,E`
   once on the Mac to install the fix. Services should show Gateway running with no host
   error. `pgrep -fl 'sase_gateway|tg_inbound'` should list one of each and
   `launchctl print gui/$UID/sh.sase.service` should show `exit timeout = 90`.
