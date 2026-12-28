---
tier: epic
title: Make sase reboot safe to start and safe to cancel
goal:
  Let a person preview and restart this Linux machine while preserving working agents,
  including when the command dies or the reboot fails.
phases:
  - id: rules
    title: Keep failed saves attached to their reboot and decide when to proceed
    depends_on: []
    size: medium
    description:
      "rules: complete the planned restart rules in sase-core and its bindings, then
      integrate the unsaved hold checkpoint and thin facade in sase."
  - id: preview
    title: Preview live work and check whether the machine can restart
    depends_on: []
    size: medium
    description:
      "preview: build a read-only local inventory, before-restart judgments and boot
      readiness checks, and expose the grouped preview through sase reboot -n."
  - id: helper
    title: Authenticate once and wait for an explicit reboot order
    depends_on: []
    size: medium
    description:
      "helper: implement and isolate the fixed sudo helper, its ready and go protocol,
      safe cancellation and the unconditional pytest guard."
  - id: rollback
    title: Recover paused work when a reboot is called off or abandoned
    depends_on:
      - rules
    size: medium
    description:
      "rollback: coordinate ownership and bounded launch holds, reconcile interrupted
      pauses and continue the right agents once on the same boot from the caller or
      recovery job."
  - id: engine
    title: Wait for commits, pause working agents and order the reboot
    depends_on:
      - rules
      - preview
      - helper
      - rollback
    size: medium
    description:
      "engine: implement the shared typed interaction and progress API, durable planned
      restart, bounded waits, parallel pauses, rescan, order and failure handling."
  - id: cli
    title: Drive the shared reboot operation from a terminal
    depends_on:
      - engine
    size: medium
    description:
      "cli: wire the bare command, wait and yes flags, progress, terminal cancellation,
      noninteractive behavior, completion and reference documentation."
  - id: integration
    title: Prove shutdown ordering and recovery with real agent processes
    depends_on:
      - cli
    size: medium
    description:
      "integration: use the isolated fakey harness and a harmless substitute helper to
      test the complete command, process death, cancellation races and simulated boot."
proposed_by: bbugyi200.athena.sase-252.1.8
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-252.1.8
create_time: 2026-12-28 07:58:01
status: wip
---

- **PROMPT:**
  [prompts/202612/planned_reboot.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/planned_reboot.md)
- **PARENT:**
  [202612/seamless_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

# Start a careful reboot from the terminal

This is the `reboot` phase of `plan:202612/seamless_reboots.md` for `sase-252.1.8`. A
person sees what will happen on this machine before anything stops. An authentication
failure costs no work. Until the final order the person can cancel, and losing the
caller has the same effect. After a real boot the existing recovery job takes over.

## Scope and what has landed

The working tree already has the restart record, boot scan, waiter replay, monitor
handover, verified pause and continuation. In particular, `32c964c542`, `15a1e04f50`,
`42c41c9c43`, `eeb8468b9c` and `9579dbb591` delivered the pause path through transcript
and goal preservation. `sase reboot status [-j]` and `resume NAME | -a` work. A bare
invocation still prints help. Tests that arrange a planned restart by hand are useful
fixtures, but production has no caller of `begin_planned_restart`. The current recovery
scan returns immediately when there are no ended boots to process.

Use the parent decisions as approved. Unexpected restarts wait for the person by
default. Watched commands retain their existing handover rules. Never commit on an
unknown command result. Leave the TUI, VM proof, reboot alias, guide, skill deployment
and memory work to the parent phases. No memory edits in this epic. Do not reboot the
development machine, run the real privileged helper, change its unit or linger settings,
install globally or pause any person's actual agents.

Keep the implementation in `sase` except for the missing shared rules below. The narrow
core change is needed because the record currently cannot accept a failed snapshot with
proven custody before reboot. Python owns OS operations, terminal interaction and
persistence. Follow `decisions:rust-core-required`. Use one path through the core from
the CLI and the later TUI.

## Phase `rules`

Open the linked `sase-core` through the repository skill. Start with
`crates/sase_core/src/machine_restart/{before,transition,hold,after}.rs` and the
existing `machine_restart_*` Python bindings.

1. Preserve the difference between a failed stop and a failed save. `pause_turn` can
   prove that the writer stopped and the workspace is held yet return
   `custody=True, work_saved=False`. Today this leaves `pausing`. `agent_paused`
   requires a verified save, `agent_pause_failed` drops the link to the pause, and
   `reboot_ordered` rejects a transfer in progress. Add a narrow event for the matching
   held but unsaved turn while pausing or canceling. Use the fresh hold observation and
   existing core checks for the restart, turn, pinned claim, ledger and revision.
   Preserve the exact hold and warning as a completed pause without `continue_agreed`.
   Keep the existing saved checkpoint strict. A mere failed stop, changed owner or
   missing proof never qualifies. Preserve readability of existing records.
2. In `src/sase/reboot/pause.py` keep the original transfer retryable while the person
   decides. On retry, recheck the save under the existing protocol. On accepting an
   unsaved exception, publish the new event under the same locks as the verified
   checkpoint, checking the exact revision the person saw. After boot the existing scan
   must derive a reviewable hold, even with unplanned continuation enabled. On rollback
   also repair a crash before the answer. Recheck any unfinished save and continue every
   verified, authorized pause in place. As specified in
   `plan:202612/reboot_paused_agents.md`, work that still cannot be verified needs
   explicit consent. Keep the workspace, show the warning and offer manual resume.
   Neither canceling nor accepting a reboot grants that consent.
3. Give the shared engine a small deterministic core decision for the next action from
   the current before-verdicts, wait budgets, exact exceptions already confirmed,
   cancellation and pause outcomes. Distinguish wait, ask about finishers, pause
   targets, ask about failures, rescan, cancel and ready to order. Use the contract in
   `engine` below. Accept observations and elapsed times from Python. Keep the selection
   and consent rules out of both frontends. Reuse existing before/after judgments and
   restart events. A still-partial transfer can never be ready to order.

Cover legal and illegal transitions, wrong evidence, lost consent on changed revision, a
second boot, manual resume, time boundaries, new identities, cancel priority and
unattended answers. Exercise Rust, the PyO3 registration and round trip, and
`src/sase/core/machine_restart_facade.py` against the real binding. Test the actual
failing snapshot path in Python. Use the coordinated commit and revision pin procedure
in `docs/contribute/rust-backend.md`. Verify the resulting `sase-core-revision.txt`
contains the core change before landing this epic.

## Phase `preview`

Provide a reusable, read-only preview in `src/sase/reboot/` including host, boot
identity, readiness problems and per-turn rows. Keep exact `Turn` values and verdicts
for the engine separate from display fields. Use the same inventory for every fresh
look.

- Find local active turns across projects, including claimless work, lean waiters,
  queued agents, session members, monitors and pending approvals. Reuse the active
  artifact projection, claim and proc evidence, and the grouping in `search.py` and
  `facts.py`. The cut-off search filters for earlier boots, so it cannot serve as the
  live list unchanged. Join a process's original launch to its current member with
  `group_by_process` and `turn_of_process`. Match supervisor identities for commands.
  Avoid duplicate container rows and historical casualties.
- Share the fact reader, including cancellation, stop intent, finish boundary, saved
  start, monitor policy and original unpinned claim. Supply question facts for pending
  gates. Batch through `judge_before_restart`. Show the machine name, counts for
  working, waiting, finishing and command handover, unchanged approvals, and each
  exception by name and plain reason under “Needs you afterwards”. Explain who stays
  stopped and any recovery setting that affects the promise. Show empty results and
  unreadable facts honestly. Sanitize diagnostics and never print private turn data. A
  whole source that cannot be read must not look like an empty machine.
- Refuse the planned command inside agents and monitors via
  `sase.agent.identity.agent_marker_present`, pointing to `/sase_gate`, with no bypass.
  Require Linux, a known boot, readable restart state, no active restart, and evidence
  that this SASE home's service host starts at boot. Use
  `service/platform_definition.py` and `platform_managers.py` with bounded probes. Check
  the installed unit, persistent systemd user enablement and positive linger. The
  existing enabled helper also accepts merely linked units. Distinguish these from
  enabled ones. A running detached host alone proves nothing. Give actionable refusal
  messages. Leave status and resume on their own paths.
- Wire `-n/--dry-run` to print the preview and stop. Use `RebootStore.read` and an
  in-memory current boot for absent history. No observing a boot, creating locks or
  records, arming holds, repairing indexes, contacting providers, signaling, prompting
  or starting sudo in preview. Keep bare reboot harmless until `cli` lands. Regenerate
  the CLI and completion outputs for this increment.

Test all verdicts, a same-process session with earlier members, duplicate names,
outdated launch data, a stale index, incomplete observations, no agents, missing
history, every refusal, and byte-for-byte absence of changes on preview. Keep polling
cheap for machines with long histories.

## Phase `helper`

Isolate one production process factory in `src/sase/reboot/`. Its only operation is this
machine's reboot. Give the engine an injectable interface for starting, waiting for
readiness, checking liveness, ordering once, closing and reaping. No public command,
config or environment override for the helper or its payload.

- Invoke one fixed absolute sudo argv with a fixed minimal program and fixed absolute
  reboot executable. No shell interpolation, user-controlled arguments, writable
  scripts, project imports or PATH lookup as root. Let sudo authenticate directly on the
  controlling terminal. Without one use `sudo -n`. Never capture a password or send it
  down the control pipe.
- The privileged side acknowledges readiness only after authentication, then reads a
  private pipe. Only the exact complete `go\n` frame authorizes a single reboot. Require
  an exact match including length, rejecting empty EOF, partial input, extra bytes and
  malformed input. Close the writer after sending. Bound the handshake and detect
  refusal, early exit or loss of the reader throughout. Only the caller owns the write
  end. Prevent descriptor inheritance by workers, children and the helper. Closing it on
  cancellation, terminal loss or caller death must disarm the helper. Clean up children
  without leaving a privileged process behind.
- At the real spawn boundary refuse agents, monitors and pytest unconditionally. Use
  `pytest_context_detected()`, also cover pytest in-process and inherited subprocess
  markers. Service lifecycle test overrides never apply. Do not resolve the real command
  as a fallback when an injected helper fails.

Test the protocol with an unprivileged child and a harmless recorder in place of the
reboot effect. Cover wrong password, noninteractive denial, bad acknowledgment,
malformed frames, EOF, parent death, no leaked writer, broken pipe, one order and
nonzero exit. Put a fail-on-spawn spy behind the actual production guard and prove that
pytest cannot reach sudo even with the other refusal conditions satisfied. Never invoke
real sudo in these tests.

## Phase `rollback`

Give the caller and `src/sase/reboot/recovery.py` one idempotent cancellation path. Only
the foreground operation may ever issue a reboot.

- Use a separate per-host advisory owner lock, acquired nonblocking and held across the
  operation. The short `RebootStore.change` lock still protects individual changes. Keep
  the owner descriptor out of children. Recheck boot, restart ID and state after
  acquiring either lock. The job must leave a live owner alone even during a long wait.
  A second invocation refuses. Never infer abandonment from a slow step or PID alone.
- Arm a short host-scoped agent hold for pending and future admission through
  `core/agent_hold_facade.py`. Bind the armer to the operation's own process with
  `pid_override`. Preserve any unrelated hold. Record enough ownership in host
  bookkeeping to release only this hold across crashes, including a crash during arming.
  Renew for long waits within configured limits and release before continuations.
  Preserve existing boot history, notices and outstanding holds. Follow
  `decisions:hold-pull-fail-open`.
- After `observe_boot`, route a planned record still on its original boot through an
  ownership check in the recovery job, even with no unhandled boots. If abandoned in
  `preparing` or `pausing`, start cancellation. Continue an unfinished `canceling` pass.
  For `rebooting`, allow the full 60-second shutdown window from the durable order
  before treating a lost caller as a failed reboot. A changed boot always follows normal
  recovery. No retry of the privileged action. Keep startup bounded and launch-free.
- Persist `cancel_began` with a safe reason. Stop scheduling pauses, collect in-flight
  results, and reconcile the recorded original turns. If the caller died just after
  `agent_pausing`, distinguish an untouched live agent from a stop already in progress
  using the deterministic hijack ID, ledger, intent and claim. Do not initiate a fresh
  stop during cancellation. Repair partial custody via the existing pause machinery,
  preserving the pre-pin claim. Never drop an unresolved transfer or disturb someone
  else's hijack.
- Use `successor.continue_turn` for each eligible pause from this restart outside store
  locks. Reconcile prior attempts and let subsequent job passes retry deferred work
  through normal readiness and admission. Never replay a waiting agent or a command
  during rollback. Respect a real stop, cancellation, changed owner and earlier manual
  hold. Recheck the live bead at admission and preserve host goal binding per
  `decisions:live-bead-not-snapshot` and `decisions:goals-host-binds`. Finish with
  `canceled` only when the core accepts it. Surface deferred work and any need for
  intervention in status, including the next action. A canceled restart's untouched
  listed agents kept running.

Exercise abandonment at each durable boundary with a fresh store reader, including
immediately before and after marking the order, partial and failed saves, a slow owner,
two recovery passes, a concurrent manual resume, deferred admission, a changed boot and
a second cancel. Extend the same-boot case in `tests/test_reboot_successor.py` through
the actual job and final record.

## Phase `engine`

Build one synchronous, UI-independent operation under `src/sase/reboot/`. Expose a typed
preview, progress steps, choices, cancellation input and final result. A future TUI
worker must be able to present the same decisions and suspend for authentication without
parsing text. Keep the clock, waits, inventory and helper injectable. Emit events on the
coordinator thread. Provide an explicit boundary for the caller to regain its terminal
after authentication. The sequence is as follows.

1. Check readiness and present the preview. Proceed only on affirmative confirmation or
   `-y`. With no confirmation channel and no `-y`, stop. Recheck ownership and
   preconditions under the operation lock. Authenticate and wait for the positive ready
   reply before any agent, hold or restart mutation. A wrong password leaves the record
   unchanged.
2. Revalidate the boot and active record. When necessary note the first boot, without
   silently skipping a pending recovery. In a short store transaction call
   `begin_planned_restart` with a fresh ID and the locked previous record, then
   `begin_restart` and `agent_listed` with exact turns. Remove
   `sase-252.1.8(begin_planned_restart)` and its obsolete comment from the Justfile in
   this commit. Arm the bounded hold. Re-read live work.
3. Wait for finishing turns, including host commits and handoffs, up to three minutes.
   With `-w DURATION` give working agents that much time to finish naturally, ending
   early if they do. Use monotonic deadlines. Waiting for workers must not shorten a new
   finisher's grace period. Poll cancellation and helper health while waiting. On a
   finisher timeout name it and offer another interval, leave it for review after
   reboot, or cancel. No terminal means cancel. An exception applies only to the exact
   finisher observed. Never signal it. Respect `decisions:host-owned-completion` and
   `decisions:handoffs-end-through-host-completion`.
4. Refresh listed rows and start `pausing_began`. Use a bounded worker pool for
   `pause_turn(store, restart_id, turn)` on the selected working turns, outside store
   locks. Preserve its identity and finish checks. Count only verified saves. Leave
   waiters, queued turns, monitors, gates, remote work and personal hijacks alone.
   Report progress by name. On a failed save offer retry, proceed with that named held
   workspace requiring review, or cancel. A failed stop needs a fresh look. Never waive
   uncertain custody. When nobody can answer, cancel even with `-y`.
5. List again after pausing. Handle entrants, changed members, new finishers and newly
   exposed risks through the same rules. Only refresh untouched rows. A late working
   turn gets its own identity and checkpoint. Show material changes before proceeding
   and seek a decision for new risks. Bound repeated churn with a retry or cancellation
   choice. Neither a disappearing hold nor a stale preview may authorize an order.
6. Recheck cancellation, helper, readiness, restart ownership and results. Persist
   `reboot_ordered` via the atomic store and ensure the file and directory are flushed
   before issuing the sole go message. The generic writer fsyncs the file but directory
   sync is best effort. Surface a failed final durable flush and withhold go. Honor
   cancellation up to the order, including the interval between persistence and
   transmission. Never send twice. Detect helper failure immediately and roll back if
   still on the same boot after 60 seconds, even if the helper exited zero. After go, do
   not treat terminal loss during actual shutdown as a cancel.

All pre-order exits disarm the helper first. After creating a record route every
cancellation or failure through `rollback`, including exceptions, terminal loss and
interruption while a worker is finishing. A failure to complete rollback must leave
recoverable evidence. Never wait on a person, child, project lock, network or snapshot
while holding the store lock. Use `decisions:single-turn-agents` and
`decisions:canceled-bead-stops-agents` for all continuations.

Test with scripted answers and clocks, real core transitions and recording effects.
Assert exact ordering, no effects on refusal, helper death at each stage, cancellation
at every step, overlapping workers, finishing during selection, stale claims, late
arrivals, an empty host, failed writes, same-boot timeout and changed-boot success.
Include concurrent invocation.

## Phase `cli`

Finish `src/sase/main/parser_reboot.py` and `reboot_handler.py` through the same API
used by preview. Keep `status [-j]`, `resume NAME`, `resume -a`, help and their existing
completion behavior independent of the reboot action.

| Invocation              | Behavior                                                                       |
| ----------------------- | ------------------------------------------------------------------------------ |
| `sase reboot`           | Grouped preview, machine-specific confirmation defaulting to no, then progress |
| `-n`, `--dry-run`       | Preview only, including in combination with other action flags                 |
| `-w`, `--wait DURATION` | Give workers time to finish, for example `30m`                                 |
| `-y`, `--yes`           | Skip only the initial confirmation                                             |

Use the shared `parse_cli_duration` and reject invalid or nonfinite values. Disable
long-option abbreviation on the action. Reject action flags mixed with status or resume.
Render plain reasons and clear counts through password, committing, pausing, saved and
rebooting. Make cancellation and partial recovery distinguishable from success. Only
affirmative `y` confirms. Never consume piped input as confirmation. Use the controlling
terminal when available. Support Esc and Ctrl-C until the order, including during waits
and pauses. Give sudo exclusive password input, honor aborted authentication, and
restore the terminal and handlers on all exits. Without a terminal only a deliberate
`-y` can reach noninteractive authentication.

Follow `cli_rules.md` and `docs_writing.md`. Regenerate `docs/reference/cli/reboot.md`,
indexes and completion specs with `just fix`. Check the command spec's foreground and
write classifications in `src/sase/completion/run_policy.py` and extend
`tests/completion/test_build.py`. Explain cancellation, exceptions, prerequisites and
recovery behavior in the existing automation reference as needed. Update the obsolete
`test_bare_reboot_only_prints_help` while retaining help and subcommand coverage. Test
full and lazy parsing, terminal and redirected sessions, keypress cancellation, restored
terminal settings, exit codes, no bypass, and actual completion candidates for the flags
and subcommands.

## Phase `integration`

Extend `tests/fakey/_reboot_harness.py` and companion tests to drive the new command or
its injected entry point in an isolated home. Use real runner and supervisor processes
and a harmless pipe peer. Prove this path does not call the real privileged factory. The
existing `agree_to_pause` fixture bypasses the operation and cannot establish its
ordering.

- On the happy path check the helper observes a durable reboot order only after verified
  pauses. Simulate the boot through the harness. Assert one new turn with work intact,
  waiter identity and queue position preserved, correct monitor outcome, and no
  duplicate starts across repeated ticks.
- Interrupt before authentication, during hold and waits, during a parallel pause, after
  one save, during rollback and around the final order. Kill only isolated test
  processes. Exercise EOF, failed reboot and abandoned owner recovery. Race the job with
  the caller and agents arriving late.
- Check that unchanged work was never signaled, each eligible paused agent continues
  once, stopped or canceled work stays down, earlier holds remain intact, and a failed
  save is visible with its recovery action. Assert no leaked helper, hold or active
  restart after settlement. Use deterministic synchronization at the relevant
  transitions.

## Verification and landing

Each phase adds focused tests with its implementation and checks its own epic symbols
before closure. For an API awaiting a production consumer, use the still-open consuming
phase's ID only when necessary and remove the entry in that consumer. Follow
`lint_and_test.md`, `decisions:guarded-recipes` and `decisions:check-full-is-explicit`.
Run `just fix` and `sase tool run check` in sase, and the linked checkout's documented
checks including `sase tool run check` when changing the core. Run the focused reboot,
recovery job, CLI and fakey tests explicitly where the scoped lane does not exercise
them. Inspect any marker or signal audit changes.

The child epic land agent verifies the complete parent phase contract, records test
results, checks `sase bead epic-symbols sase-252.1.8` again and ensures there are no
leftovers before the host rolls completion up to `sase-252.1.8`. Leave `sase-252.1` and
`sase-252` alone. Record discovered work as `PROPOSED FOLLOW-UP:` notes on the assigned
phase. For a failure verified identical on the clean base, record the evidence and
existing task ID if known and proceed with closure under the launch instructions.
