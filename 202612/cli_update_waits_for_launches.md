---
tier: tale
title: sase update waits for launches and names what blocks it
size: medium
goal:
  Make `sase update` on athena wait out a running launch, name whatever is blocking it,
  and stop reporting a safe deferral as a failure.
decisions:
  cli_wait:
    ask: Should `sase update` wait for a running launch instead of giving up at once?
    choices:
      ten_minutes:
        It waits up to 10 minutes, showing what it waits for; Ctrl-C stops it with
        nothing changed
      fail_fast:
        It still gives up at once and exits 1; only the message and the panel improve
    default: ten_minutes
    why:
      Epic launches hold the lock for 4 to 7 minutes, so giving up at once still breaks
      your && chain
    answer: ten_minutes
proposed_by: bbugyi200.athena.sase-22n
proposed_with: claude/opus
bead: sase-22n
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 20:42:53
status: wip
---

- **BEAD:**
  [sase-22n](https://github.com/sase-org/sase--beads/blob/main/pages/sase-22n/README.md)

# Plan: `sase update` waits for launches and names what blocks it

Task bead: `sase-22n`.

## What happened

Bryan ran `sase update -y && sase agent index gc && ace` on athena at 18:33 EST on
2026-12-21. It stopped with:

```text
deferred: one or more active readers did not record their identity is running against
this checkout; re-run `sase update` when it finishes
```

**The cause is already fixed.** Agent `sase-22l.1--esc_ca5ff8d0` was a strand escalation
launched at 18:09 through the code-swap bootstrap. It ran until 18:48. `sase run` never
took over the lock descriptor that the bootstrap handed it, so the agent held the shared
code-swap lock for its whole run. Commit `db8f59fbe7ad0bc375db95fa0603ce3d8e59dd7f`
(bead `sase-22l.3`, 19:22 EST) makes `sase run` release the lock when the launch ends.

I matched that agent by its launch path and run times. It had exited before I could
inspect it, but bead `sase-22h` recorded the same leak on a live escalation agent
earlier that day.

State of athena at 20:32 EST:

- its sase checkout contains that commit;
- no process holds the lock;
- a swap completed in 6 seconds;
- the 19 lock-handoff regression tests pass.

**Three problems remain.** The first can still break the same command; the other two
make any deferral hard to read:

1. **The CLI gives up at once.** Real launches still hold the lock while they run. The 7
   epic launches in the athena proc history ran for a median of 257 s and at most 416 s.
   The TUI waits up to 30 minutes, but the CLI makes one attempt. The same failure hit a
   CLI update on 2026-10-20 during a normal `sase bead work`.
2. **The message does not name the blocker.** When no holder record exists, the text is
   ungrammatical and gives nothing to act on. It is also wrong when the blocker is
   another update, because the code only looks for readers.
3. **A safe deferral looks like a breakage.** The panel is red and says
   `Dev update failed · 2 failed`, and the checkout rows stay at `checking…`.

## Changes

### 1. The CLI waits, with a limit

> [!decision] cli_wait = ten_minutes Build this section. `sase update` passes a
> `CodeSwapWait` with a 10-minute limit.

> [!decision] cli_wait = fail_fast Skip this section and its tests, and leave
> "`sase update` stays fail-fast" in the docs. Build sections 2 and 3, and the parts of
> section 4 that describe them.

`execute_dev_update(..., wait=...)` in `src/sase/dev_update/execute.py` already does a
bounded, polling wait that holds nothing between attempts. The TUI uses it. Reuse it.

- **Policy.** Add a named 10-minute constant and a small factory for the CLI policy next
  to the live handler. Pass it from `_run_live_update`
  (`src/sase/main/update_handler_live.py`) through `call_execute_dev_update`
  (`src/sase/main/update_handler_support.py`). Forward `wait` only when the callable
  accepts it, like `clock` and `progress`, so existing test fakes keep working. Let
  tests inject the policy's clock and sleep so none of them really waits.
- **Show the wait.** Today the first wait happens before any step is declared, so a
  timeline would look frozen. With a wait policy, declare the plan steps and start the
  `Fast-forward checkouts` step first. While blocked, set its detail to
  `waiting for <holder>`. Clear that text once the lock is free. If the wait times out
  or is cancelled in this first phase, finish the step as `warned` with the reason, as
  the later lock phase already does. The caller's own `on_wait` must still run, because
  the TUI depends on it.
- **Output without a live timeline.** Plain, quiet, and JSON output do not show step
  details. In those modes print one line to stderr per distinct blocker:
  `sase: waiting up to 10m for <holder> to finish before updating`. JSON on stdout must
  stay a single valid document.
- **Ctrl-C while waiting** keeps today's behavior: exit 130 with nothing changed.
- **Another update may finish the job while this one waits.** The checks after a wait
  then report `already current` as a failure. After a wait, accept a clean checkout that
  is level with its upstream, let the fast-forward be a no-op, and still run the
  reconcile steps. Without a wait, keep the strict check. Apply this to both the first
  preflight and the recheck under the lock.
- **Scripted callers.** The chat-install worker
  (`src/sase/integrations/_chat_install_worker.py`) runs `sase update --json` with its
  own timeout, 900 seconds by default. A full 10-minute wait would leave only 5 minutes
  for the update, and the timeout could then kill it halfway through a Rust rebuild.
  Raise the `chat_install.timeout_seconds` default to 1800 in
  `src/sase/default_config.yml`, `_chat_install_config.py`, and
  `_chat_install_models.py`. A value the user has set stays as it is.

### 2. Name the blocker

- When a writer is refused, describe the blocker in this order:
  1. live blocking reader records, as today;
  2. a live writer record, so a second update is named as `sase dev update (pid N)`;
  3. on Linux, processes found through `/proc`;
  4. a fallback that reads well inside both existing sentences:
     `an unidentified process`.
- **The `/proc` lookup.** Find processes with an open descriptor on the lock file (match
  device and inode) whose `/proc/<pid>/fdinfo/<fd>` has a `lock:` line. The `lock:` line
  matters: a waiting update also has the file open but holds nothing. `/proc/locks` is
  not enough, because it credits the launcher that has already exited. I tested this on
  athena with a leaked descriptor: it found the right process and skipped the poller, in
  28 ms across 1,024 processes.
- **Use the agent's name when there is one.** Agent runners write `<pid>.advisory.json`
  with their agent name. If the process has that record, say
  `agent runner <agent name> (pid N)`. Otherwise give the pid and the base names of the
  program and its script only. Never print other arguments: `sase run <prompt>` would
  leak the prompt.
- Any error, a missing `/proc`, or macOS falls through to the fallback. The lookup must
  never raise, and it runs only when the lock was refused and no record explains it.
- Put this in a new module under `src/sase/dev_update/`. `code_swap_lock.py` is at 701
  lines, already past the 700-line warning. Import the module at the top of the file,
  since the update replaces the code it runs from.
- Do not use the lookup to kill a process or to bypass the lock.

### 3. Show a deferral as a deferral

- Add `deferred: bool = False` to `DevUpdateResult` and set it at the three places that
  build a `deferred:` reason. Do not detect it by matching text in the renderer.
- The human panel for a deferred result uses yellow, not red. Its summary reads
  `Dev update deferred · nothing changed`, and packages use a warning mark instead of
  `✗`. Quiet output uses the same summary.
- On a deferral, finish each checkout row as skipped with a final detail, so no row is
  left at `checking…`.
- **Keep the machine contract.** The exit code stays 1, package `status` stays `failed`,
  and reasons still start with `deferred:`. Add `deferred` to the `dev` object of the
  JSON payload; that is additive, so the schema version does not change.

### 4. Docs

Read the `docs_writing.md` reference memory first. Then update "The code-swap lock" in
`docs/reference/integrations/plugins-update.md`:

- replace "stops before touching anything" and "`sase update` stays fail-fast" with the
  bounded wait;
- show the new deferral text;
- say how an unrecorded holder is named on Linux.

Also correct the statement in the `code_swap_lock.py` module docstring that only the TUI
passes a wait. Add the wait to the `sase update` help text in
`src/sase/main/parser_update.py`, and regenerate whatever `just fix` owns.

## Tests

Use fake clocks and sleeps. Put new cases in new files where an existing file is near
700 lines.

- **CLI wait**
  - A reader that releases during the wait leads to exit 0 and a normal update.
  - A reader that never releases leads to exit 1 with `deferred` set, and no `git`
    command runs.
  - The wait is visible in the live, plain, quiet, and JSON modes, and JSON stdout still
    parses.
  - Ctrl-C during the wait returns 130.
  - A checkout that became current during a wait succeeds. The same state without a wait
    still fails as it does today.
- **Naming the blocker**
  - A real child process that inherits a locked descriptor is found by pid, and its
    advisory record supplies the agent name (Linux only).
  - Another process that has the file open without a lock is not reported.
  - A live writer is named as an update.
  - Extra command-line arguments never appear in the text.
  - Without `/proc`, the fallback text is used.
- **Rendering**
  - A deferred result shows the yellow summary, has no `✗`, and leaves no `checking…`
    row.
  - A real failure still renders as one.
- The existing no-wait test in `tests/dev_update/test_execute.py`, the TUI wait tests,
  and `tests/dev_update/test_sase_run_lock_handoff.py` still pass.

## Verification

- Read the `lint_and_test.md` reference memory, run `just fix`, then
  `sase tool run check`. Do not run `check-full`.
- Do not run a real `sase update` on athena as a test, because it would swap the code
  under live agents. Hold a fake reader against a temporary `SASE_HOME` instead.

## Closing the bead

After the checks pass, record the return and then close:

```bash
sase bead return sase-22n -o done \
  -s 'sase update no longer blocked by escalation agents; it now waits for launches and names the blocker' \
  -v 'Run `sase update -y` on athena while an epic is launching: it says what it waits for, then updates' \
  -e db8f59fbe7ad0bc375db95fa0603ce3d8e59dd7f
sase bead close sase-22n --note "<what you verified>"
```

If the reviewer chose `fail_fast`, change both lines so they do not claim that the
command waits. Never edit Bob vault files.

## Not in this plan

- **Closing inherited descriptors in the sase-core spawner.** It overlaps `sase-228`,
  and the bootstrap commands already restore close-on-exec.
- **Closing `sase-22h`.** The land agent of epic `sase-22l` owns that.
- **The failed Rust rebuild at 16:53 the same day.** That was `sase-1sp`, handled by
  `sase-22l.2`.
- **TUI behavior.** It keeps its 30-minute wait and gains only the better holder names.

I checked the decision records. None governs this change. The earlier plan
`plan:202611/tui_update_waits_for_epic_launch.md` kept the CLI fail-fast as out of
scope, without giving a reason against waiting, which is why the change is put to the
reviewer as `cli_wait`.
