---
tier: epic
title: Bring waiting agents back in place after a reboot
goal: "A local agent that was waiting or queued comes back once, under its original name
  with its place and claims intact. If a safe start cannot be proved, the user sees the
  reason and what to do.

  "
phases:
  - id: capture
    title: Save the inputs for one runner
    size: medium
    depends_on: []
    description:
      "capture: persist a private, validated start file for each launch and preserve
      one-shot inputs across loss of temporary storage."
  - id: clocks
    title: Keep the original wait and queue position
    size: medium
    depends_on: []
    description:
      "clocks: persist timer bounds and preserve releases, dependencies and queue fields
      when a waiting runner boots again."
  - id: store
    title: Remember which boots the service has handled
    size: medium
    depends_on: []
    description:
      "store: serialize restart updates, boot history and interrupted scans using the
      existing core state machine."
  - id: inventory
    title: Find and classify interrupted turns
    size: medium
    depends_on:
      - capture
      - store
    description:
      "inventory: gather local facts from exact turns, ask the core for verdicts and
      checkpoint a bounded startup scan."
  - id: claims
    title: Keep each claim under one owner
    size: medium
    depends_on:
      - inventory
    description:
      "claims: protect returning agents from cleanup and competing launches, including
      the legacy epic recovery path."
  - id: replay
    title: Start the same runner exactly once
    size: medium
    depends_on:
      - capture
      - clocks
      - inventory
      - claims
    description:
      "replay: transfer ownership to a detached runner, require proof of identity and
      reconcile each interrupted launch."
  - id: service
    title: Recover at startup and on scheduler ticks
    size: medium
    depends_on:
      - store
      - inventory
      - claims
      - replay
    description:
      "service: connect the startup hook and waits job, check readiness, honor the off
      switch and send one settlement notice."
  - id: exercise
    title: Prove recovery across process failures and document it
    size: medium
    depends_on:
      - service
    description:
      "exercise: test the whole path with real local processes and simulated boots, then
      update scheduler and notification references."
proposed_by: bbugyi200.athena.sase-252.1.5
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-252.1.5
create_time: 2026-12-26 17:03:40
status: wip
---

- **PROMPT:**
  [prompts/202612/recover_waiting_agents.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/recover_waiting_agents.md)
- **PARENT:**
  [202612/seamless_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

# Bring waiting agents back in place after a reboot

This is the `waiters` phase of `plan:202612/seamless_reboots.md` for `sase-252.1.5`.
Recover an interrupted wait after a planned restart, ordinary reboot or loss of power.
Success means the original turn can wait again or pass through ordinary admission
exactly once. The runner gets a new process identity. Its name, artifacts, session,
clan, goal, bead, pins, time limits and queue position stay with it.

The stop requests, shutdown evidence, hijack protection and Rust restart rules already
landed in `fe7f2fae5e`, `6e73fa58e3`, `c2f4440d23` and `35f95fcafb`. There are no
production callers of the restart facade yet. Keep automatic launching disconnected
until the protections and recovery executor are ready. Source paths below are relative
to `src/sase/` unless they include a repository directory. The first three phases can
proceed independently.

## Boundaries

- Only a core `start` verdict for a proven, untouched local agent permits automatic
  replay. After an unplanned restart the approved answer for working agents is **ask**.
  Until the parent epic's `pause` phase, list them under “Needs you” with a safe manual
  command. Call out a possibly unfinished commit. Never replay their prompt
  automatically or claim to have saved their work.
- Leave approvals, questions, commands and plain monitor sleeps with their current
  owners. The approved command handover, work snapshots, reboot command, UI, VM proof,
  alias and memory changes belong to other phases. Make no memory edits here. Never
  reboot a real machine or contact a real provider in tests.
- Under `decisions:rust-core-required`, Python collects facts, persists files, performs
  I/O and presents results. Use `src/sase/core/machine_restart_facade.py` for all
  verdicts and transitions. If additional shared rules are needed, add them to
  `sase_core::machine_restart` or the owning Rust module via `/sase_repo`, with wire,
  PyO3, facade and round-trip tests. Keep existing records readable. Declare both repos
  together for the host's `sase-core-revision.txt` update.
- Preserve the bound goal and original launch attribution
  (`decisions:goals-host-binds`). Respect `decisions:single-turn-agents`,
  `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`. An interrupted wait precedes
  provider execution. Never revive a provider process, adopt a staged handoff, run a
  commit or manufacture a new turn here.

## 1. capture

In `agent/launch_spawn.py` capture the prepared positional runner arguments before
`detach_scope` wraps them. Save one versioned `runner_start.json` beside
`agent_meta.json`, using the same project and launch timestamp as
`setup_artifacts_directory`. Use `core.atomic_json` with mode 0600 and directory sync.
Make partial launches, failed claims and rollbacks ineligible. Finish the record before
the first wait, once bootstrap has the durable prompt, resolved identity and local
macros. Preserve it over lean and code-refresh execs.

Save a typed allowlist of necessary SASE launch values from the explicit delta. Exclude
ambient variables, credentials, inherited service or job context, stale PIDs, wrapper
argv and disposable paths. Recreate scratch, linked-repo and SDD environment from
current configuration with the existing spawn hygiene. Keep required temporary macro,
swarm and handoff inputs privately in durable storage or reconstruct them from preserved
metadata. Keep the file local and out of published artifacts, diagnostics and logs.

Stamp support in the runner's preserved boot metadata so the reader distinguishes a
legacy launch with no file from a broken new launch, even if the file goes missing.
Check schema, ownership, path containment, argument types, workspace, project, timestamp
and matching submitted prompt. Resolve the current trusted interpreter and runner. Never
execute a saved shell command. Missing or invalid required inputs make automatic replay
unsafe. Test ordinary, deferred, home, session and multi-agent launches, sentinel
secrets, deleted temp trees, malformed or mismatched files and interrupted publication.

## 2. clocks

In `axe/run_agent_wait.py` and its marker helpers, save an absolute deadline when a
duration begins. Today the duration-only branch starts again from the full interval. For
a dependency plus a duration, start the clock at dependency release and persist that
transition once. Reuse the saved deadline on either side of a lean-wait handoff. Count
downtime and release an expired wait at once. Keep an absolute `wait_until` intact.

Resume from validated on-disk progress before rebuilding any marker. Honor
`wait_completed_at`, `ready.json`, withdrawals, pinned turns, partial dependency
resolution and epic follows. Keep a queue marker through a completed dependency wait.
Preserve `slot_requested_at`, `eligible_since`, edited priority, weight and capacity or
multiplier. Continue using `run_agent_wait_slots.py` and its lock. Keep existing
semantics for fresh launches and ordinary refreshes.

Use a controlled clock to test both sides of each deadline, mixed waits before and after
release, a ready marker at shutdown, lean handoff, a completed wait followed by
queueing, and a queue edited while parked.

## 3. store

Create a small shared package under `src/sase/reboot/`. Own one private, versioned store
per SASE home and host. Use an interprocess lock and atomic, fsynced updates. Keep a
bounded list of observed kernel boots, the latest Rust record even after settlement, the
unhandled source boot IDs, scan progress, exact turn and epic associations, and pending
notice delivery. Keep host I/O metadata outside the Rust wire. Expose one read/update
API for startup, the job and the later planned-restart phases.

Read `current_boot_id` and `current_boot_time_utc` from `core/process_identity.py`.
First observation seeds history only. Subsequent observations can recover only listed,
unhandled prior boots. Assign a stable restart ID before scanning. Call
`open_restart_for_boot` with the previous record, honor `unchanged` and `came_back`, and
save any superseded record before publishing its replacement. Preserve unresolved
identities across an interrupted recovery. Never infer a boot from an old agent
directory or evict outstanding work to meet a size cap.

Use `advance_restart` for event batches and `restart_is_active` for ownership. Reread
under the lock and check the expected boot, restart and attempt before writing. No
network, child waits or project locks inside a store transaction. Never reset unreadable
state to an empty permission to launch. Test concurrent openers, service restarts in one
boot, first boot, planned return, supersession, the ten-minute repeat rule, store errors
and crash recovery between writes. Remove the three corresponding `sase-252.1.5`
Justfile exemptions as these functions gain production consumers.

## 4. inventory

Build a resumable local scan, callable at startup and from the job. Start with the
artifact index, RUNNING claims and `agent/cut_off.py` notes, with bounded reconciliation
against disk for incomplete index data. Power loss leaves no signal note. The
pending-only scan in `scripts/_epic_rearm_scan.py` also omits ready waiters. Include
queued, released, lean and home runners, prelisted turns and interrupted working turns.
Deduplicate by canonical turn directory and retain the original process token. Never
identify a turn by name or PID alone.

Collect the `RestartAgentFactsWire` inputs from the exact current owner, boot and
process identity, result and stop markers, hijack ledger, launch bead, workspace,
lifecycle and finalizer history, saved start and wait progress. Distinguish absence from
a read error. Require positive pre-admission evidence for a waiter. A `run_started_at`
stamp, running work, retry after execution or finishing evidence rules out blind replay.
Inspect the running turn as well as the launch directory for in-process follow-ups.

Use `agent.bead_cancel.covering_cancels` with original launch facts and local bead
stores. The ordinary spawn helper can silently allow a failed read. Preserve the
existing cancel exceptions and ancestor semantics under
`decisions:canceled-bead-stops-agents` and `decisions:live-bead-not-snapshot`. Do no
remote refresh here. Unknowable required facts go to the core as unknown.

Batch `judge_after_restart` using the recorded boot set, core `repeated` flag and
`continue_after_unplanned=False`. Persist `agent_decided` with name and verdict, plus
the lookup data needed to recheck it. Never overwrite an in-flight or finished attempt
on rescan. Keep incomplete scans distinct from empty ones. Only retire a source boot
once all its candidates are durably accounted for. Remove the `judge_after_restart`
exemption and tidy the Justfile comment while preserving the later reboot phase's
entries.

Test old casualties, same-boot deaths, remote and live owners, reused PIDs, stops,
cancellations, hijacks, working and finishing turns, missing facts, unreadable stores,
duplicate observations and resuming an interrupted scan.

## 5. claims

Publish protection for unhandled boots before scanning. Narrow it to exact turns as
classification finishes. A timed-out pass must leave a cheap local lookup that cleanup
and re-arm can consult. Keep each returning runner's workspace and bead through deferral
and launch. Reuse the existing previous-boot protection in `agent/cut_off.py`, the
stale-running sweep and exact-owner RUNNING helpers. Check both release selection and
tombstoning in `scripts/sase_chop_bead_claim_checks.py`. Guard manual bead-work cleanup
in `bead/cli_work_cleanup_targets.py` against removing a recovering slot. Preserve
applicable armer holds without renewing their TTL or creating dependencies
(`decisions:hold-pull-fail-open`). A recovery reservation is independent of these
scheduling holds.

Keep the full project, workflow, workspace, Patch, launch timestamp and process identity
together. Guard deferred shared slot zero separately from numbered claims. Record any
recovery-owned pin so only that protection is removed at transfer, cancellation or a
terminal disposition. Never take another owner's claim, unpin a human hold or leave old
casualties reserved indefinitely. A changed owner blocks launch. Keep existing same-boot
cleanup working.

Coordinate `epic_rearm` at selection, submission and the final
`bead.epic_rearm.check_rearm_guard` check. Use one decision for the whole project and
epic, including phase, session and land members.

| Evidence                                              | Automatic action                                                                                     |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Incomplete scan or active restart owns an epic member | Defer whole-epic re-arm without spending its claim.                                                  |
| All waiters have saved starts                         | Bring eligible waiters back individually, even beside a working or held phase.                       |
| Saved and legacy waiters coexist                      | Recover safe individual turns and list the remainder under “Needs you” with `sase bead work <epic>`. |
| Only genuine legacy waiters                           | Leave eligible work to the existing guarded fallback after restart ownership ends.                   |

Persist the distinction past settlement so a later tick cannot relaunch mixed, held,
corrupt, stopped, canceled or previously handled work. Preserve legacy cutoff,
live-owner and same-boot crash handling. A repeated reboot or the off switch must not
permit an automatic start via the fallback. Test competing cleanup, manual work and
delayed re-arm procs before and after settlement, including a changed owner and several
slot-zero waiters.

## 6. replay

Implement a single-turn recovery executor for the job. Recreate the environment through
the launch helpers and use `run_agent_runner_refresh.py` and
`run_agent_runner_bootstrap.py` for same-directory bootstrap. Restore local macros,
exact reserved name, session, clan generation, model, goal, original submission time,
wait bindings and bead ownership. Skip consumed one-shot effects. Give
`read_prompt_file` a fresh disposable copy of `submitted_prompt.md` since it unlinks its
argument. Preserve prior output when reopening logs since the normal detached spawner
truncates its target. Do not run `sase agent restart`, allocate a timestamp, fan out a
swarm or force-reuse a name.

1. Re-read the exact turn, owner, stop and cancel evidence, config and current verdict
   immediately before launch. Only a pending `how=start` may proceed. Atomically save
   `agent_starting` with a unique launch ID first. A competing worker must reconcile
   that attempt. Separate the durable reservation from the permission to run. A job that
   dies before granting permission must leave the child unable to start work.
2. Spawn through the detached runner path. Pass a one-use recovery identity to the
   child. Require it to verify the reservation before writing bootstrap metadata or
   doing work. The existing Rust spawn callback runs **after** process creation. Gate
   the child until the matching claim has transferred under the project lock with
   `expected_from` and the new occupant is recorded. Check for ambiguous slot-zero
   matches before transfer. If the old PID and Patch match more than one row, require
   exact timestamp matching in the mutation itself. Handle home runs without inventing a
   claim. Keep rollback stop evidence if transfer fails. Never clear a stop to make a
   replay succeed.
3. Have the runner durably acknowledge the attempt, directory, new PID and current
   boot/start token. Refresh workflow state, metadata and index. Keep cancellation
   checks across dependency and slot admission, including a fresh check before work.
   Mark `agent_back` on verified live ownership. If the runner has already finished,
   accept a matching acknowledgment and durable result as proof it ran. Never start that
   turn twice.
4. On interruption, inspect that same attempt before any new spawn. Reconcile a matching
   live runner or proven completion once. Allow `agent_not_started` and retry only on
   proof that nothing could have started. Bound the wait for an outstanding
   acknowledgment. Use `agent_unclear` with a reason for unresolved evidence. A missing
   PID or acknowledgment alone proves nothing. Prevent a late child of a superseded
   attempt from proceeding. Test that a recovered runner can itself wait through another
   reboot without reusing the previous attempt's acknowledgment.

Test concurrent workers and interruption before and after the starting write, spawn,
transfer, acknowledgment and back write. Include wrong tokens, immediate completion,
changed claims, late cancels, failed writes and reboots during recovery. Count actual
child and provider starts.

## 7. service

Wire the startup pass into `service/host_lifecycle.py:run_host` under the service lock
after registration and before the first reconciliation starts children. Use a short
monotonic budget and bounded lock acquisition. Limit blocking I/O as well as loop
iterations. On timeout or error, report the failure and keep the host running. The job
resumes unfinished startup safely. Do not launch or wait on the network on the host
startup path.

Register `reboot_recovery` as a builtin job in the `waits` routine, with its
`sase_job_reboot_recovery` entry point in `pyproject.toml`, script, timeout, description
and structured counters. Add `reboot.recover_agents: true` to
`src/sase/default_config.yml` as a permanent setting. Check it at startup, on ticks and
at dispatch. With recovery disabled, start nothing automatically, account for skipped
boots so enabling it will not replay a backlog, and unwind only recovery-owned
reservations. Never lose track of an already spawned child.

Use bounded, fair passes. Reconcile outstanding attempts first. Before a fresh start,
probe connectivity, Git authentication in the service environment
(`service.ssh_agent.probe_git_remote_auth`) and the actual selected provider's
availability and authentication. Use noninteractive, time-limited checks, sharing
results within a pass. Unknown connectivity or locked credentials must defer with a
useful `agent_deferred` reason, without spending a launch. Recheck on later ticks.
Refresh the relevant bead view before dispatch so a cancel while offline is observed.
Keep readiness reusable for later continuations and commits. Leave provider capacity to
ordinary slot admission. Dry runs must have no recovery side effects.

Settle through the core only after scanning and all automatic work finish. Send one
summary keyed by host and restart ID. Persist pending delivery and check even dismissed
notifications when retrying a failed or interrupted post. Include counts, names,
reasons, and actionable manual commands. Use `sase agent restart NAME` only where
supported, and the epic command for epic work. Warn about work that may already have
run. Surface repeated-restart holds and legacy gaps. Keep the record useful to the later
status command.

Test host ordering and timeout, job discovery and dry run, offline and locked Git,
unavailable provider, recovery after login, a concurrent cancellation, disabled
recovery, fair progress around a blocked agent, repeated restarts and duplicate or
interrupted notification delivery.

## 8. exercise

Use isolated temporary SASE homes, simulated boot facts, the real Rust binding, real
detached subprocesses and a local fake provider. Extend the cut-off runner fixtures
where useful. Include a path through actual launch and bootstrap, which
`tests/_cut_off_runner_helpers.py` normally replaces. Remove temporary launch files
between boots. Run startup, cleanup and at least two job ticks.

Verify one ordinary waiter, a research swarm with local macros, a queued agent under a
full limit, a timer expiring offline and an epic with a working phase, waiting siblings
and a waiting land agent. Assert stable identities and claims, no duplicate work, no
early release, fresh process tokens and one summary. Run the failure and concurrency
cases from the earlier phases through the integrated path. Include a power cut without
notes, an old casualty and a bead canceled while down. Fix integration issues here.

Follow `docs_writing.md` for `docs/reference/automation/scheduler-default-routines.md`
and `notification-types.md`. Correct statements about exclusive recovery by
`epic_rearm`. Cover first-run behavior, the setting, readiness retry, fallback, summary
and manual recovery. Regenerate affected configuration references.

## Verification and landing

Each phase adds focused tests and follows applicable project memory, including `ace.md`
before edits under `src/sase/ace/`, `macros.md` for directive behavior, `symvision.md`
for temporary exports and `lint_and_test.md` for verification. Use `sase tool run check`
in each changed repo per `decisions:guarded-recipes` and
`decisions:check-full-is-explicit`. Keep any temporary symbol exemptions keyed to their
actual open consumer and remove them as soon as used. Record independent failures
reproduced on the clean base and discovered follow-ups as `PROPOSED FOLLOW-UP:` notes on
the assigned phase.

Each child worker closes only its own assigned bead. The child epic's land agent
verifies the integrated results, the four production facade consumers and a clean
`sase bead epic-symbols sase-252.1.5` result. After the child epic has landed, close the
sponsoring phase `sase-252.1.5` with that evidence under the land workflow. Leave
`sase-252.1`, its remaining phases and `sase-252` to their respective owners.
