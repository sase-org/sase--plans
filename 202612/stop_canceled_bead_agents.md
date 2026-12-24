---
tier: epic
title: Stop a canceled bead's agents and preserve unfinished work
goal:
  Give SASE and Bob one retryable way to stop the right turns, save their work and tell
  when they have actually stopped.
phases:
  - id: targets
    title: Find exact turns and explain what remains
    depends_on: []
    size: medium
    description:
      "targets: define the typed result, gather project and descendant turn identities,
      and share a bounded read-only inspection and fresh per-target Rust verdict with
      all stop paths. Test coverage and incomplete scans."
  - id: preserve
    title: Keep the workspace safe until every changed checkout is saved
    depends_on:
      - targets
    size: medium
    description:
      "preserve: protect the exact owner against early release, reuse and verify
      recovery snapshots across all opened repositories, and make interrupted cleanup
      resumable. Test capture failures and changed ownership."
  - id: queue
    title: Cancel individual queued launches and close the gap before boot
    depends_on:
      - targets
    size: medium
    description:
      "queue: inspect and cancel covered admission units through the journal even while
      blocked. Carry the original launch facts through dispatch and automatic strand
      recovery. Test mixed requests and a cancel before boot."
  - id: runners
    title: Stop working and waiting runners without interrupting a commit
    depends_on:
      - targets
      - preserve
    size: medium
    description:
      "runners: serialize the final check and first signal with hijack and the start of
      host finalization, withdraw waits and runner slots, verify tree death, and settle
      saved work. Test both race orders and survivors."
  - id: members
    title: Cancel pending gates and stop exact monitors
    depends_on:
      - targets
      - preserve
    size: medium
    description:
      "members: apply the gate and monitor APIs to exact turns, preserve inherited work
      and defer accepted answers and epic launches. Verify suppression of follow-ups,
      identity changes and settlement races."
  - id: reconcile
    title: Repeat the stop safely and clean up late child epics
    depends_on:
      - targets
      - preserve
      - queue
      - runners
      - members
    size: medium
    description:
      "reconcile: assemble the public stop and inspection APIs, serialize overlapping
      passes, repair late child epics, and test retries, concurrency, reopening and an
      eight-member swarm. Publish the API contract for wire and bob."
proposed_by: bbugyi200.athena.sase-249.1.3
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-249.1.3
create_time: 2026-12-24 03:56:10
status: wip
---

- **PROMPT:**
  [prompts/202612/stop_canceled_bead_agents.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/stop_canceled_bead_agents.md)
- **PARENT:**
  [202612/canceled_bead_stops_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/canceled_bead_stops_agents.md)

# Stop a canceled bead's agents and preserve unfinished work

This is the `stop` phase of `plan:202612/canceled_bead_stops_agents.md`, assigned to
`sase-249.1.3`. The research snapshot is `file:explicit:1263368c26df3445ebe62a22`. Work
in `sase`.

A person cancels a bead while eight agents are working on it. Seven stop. One has
started a commit, so it finishes. The result must tell the caller which seven stopped,
what was saved, and eventually which commit landed. Killing the caller halfway through
must leave enough evidence for the next pass to finish safely.

## Scope and governing decisions

- The canceled bead is the only stop order. Read its **current** close event before
  acting. A reopen ends further stops. A fresh cancel has its own event. Preserve the
  existing change-reading rules outside this case (`decisions:live-bead-not-snapshot`).
- `d81b3cf652` recorded launch facts. The current core pin `1f8ebdab` includes the rule
  from `d40e5658`. `f13ceb0560` guarded automatic starts. Keep that guard and use the
  same Rust rule through `sase.agent.bead_cancel` for batches
  (`decisions:rust-core-required`). Python owns collecting live facts, locking, calling
  existing services and reporting their effects. Keep the guard's allow-on-read-error
  behavior for starts. An uncertain read during a stop authorizes no action and cannot
  prove completion.
- The parent decisions are final. Human and bridge cancels count, including merged tasks
  and project cancellations from Bob. `superseded`, `done`, agent, host and
  unknown-origin closes, `keep_agents`, deliberate later launches and hijacked agents
  remain exempt as determined by core. Keep `bead.cancel.stops_agents` **off by
  default**. Report disabled distinctly.
- The host owns completion and staged handoffs (`decisions:host-owned-completion`,
  `decisions:handoffs-end-through-host-completion`, `decisions:single-turn-agents`).
  Leave commits and accepted gate commands in progress. A person's stop must never cause
  a retry or escalation (`decisions:below-floor-strands-escalate`). Use the gate API
  (`decisions:gates-never-block`).
- Leave CLI and TUI integration, default enablement, sync triggers, rollout cutoff,
  scheduling, notifications, docs and the two authorized memory edits to `wire`. Leave
  the bridge and Obsidian UI to their respective phases. This child epic edits no
  memory.

## 1. Find exact turns (`targets`)

Build a small package under `src/sase/agent/bead_stop/`. Agree on these public calls for
the two consumers and implement the read path first.

- `inspect_bead_agents(project, bead_ids)` returns a cheap, read-only view of matching
  turns, pending work and whether the answer is complete.
- `stop_bead_agents(project, bead_ids, *, deadline=None, max_workers=...)` returns a
  typed report with the same current view plus actions taken. Use a monotonic deadline
  so the interactive caller can bound its wait. Allow the caller to supply the exact
  store or operation context it just published when the default readable checkout may
  lag. Keep both calls independent of CLI, scheduler and Bob imports. The two parallel
  pairs of phases add their own adapters in separate modules. Leave registration in the
  shared package and the final cross-state scan to `reconcile`.

Give each result a stable key, display name, project, launch and cancel bead, close
event, state, reason and outcome. Separate stopped, left to finish, left alone and still
running. Include outstanding queue or launch work, foreign-machine evidence, survivor
PIDs, snapshot references by repo, save errors, retained workspaces and confirmed
commits. Deduplicate by exact turn and by repository and commit SHA. Use the host's
`commit_results.json` evidence (see `finalizers/commit_expectation_facts.py`), including
settled members, so a later call can recover a commit that won the race. Exclude failed
attempts, superseded results and bookkeeping. Avoid counting the same commit twice
through a mirrored root marker.

Expose a single `remaining` answer. A finishing turn, accepted decision, unsettled
launch, surviving process, incomplete observation or interrupted cleanup prevents an
all-clear. A proven stop with a deliberately retained workspace reports the save problem
separately. A permanent exemption does not require another stop. Distinguish foreign
ownership from local proof. No signal may cross a machine or project boundary.

Use `core/agent_scan_facade.py` and the project store locator. Batch known full IDs and
their real descendants via parent links, including closed and late children. The
`launch_bead` filter in `tests/test_launch_bead.py` is only one source. Include active
hidden, waiting and queued turns, monitors, gates, later session members, exact claims
with pending cleanup, and legacy rows. Load settled witnesses for an older clan **in the
same generation**, even outside the recent-history window. Pass the whole group on
rechecks too. Avoid full history or whole-store reads on the ordinary idle path. Respect
index completeness. Use a scoped source check for missing or stale rows or return
incomplete. A stale empty index cannot clear a cancel.

Extend the current binding adapter with `bead_cancel_facts` and `bead_cancel_verdicts`
batch access. Supply the artifacts directory as `key`, launch ID and known close,
assigned and epic IDs, clan and generation, hijack, settlement, `lifecycle_phase` and
`finalizer_status.phase` from fresh markers. See `agent/hijack/_facts_resolve.py`. Scope
the result to the requested roots and covered descendants even when the batch finds a
different cancellation. Keep witnesses out of the action list. Match the actual
occupying turn, including in-process successors sharing a PID. Capture timestamp,
process identity, claim tuple and gate or monitor ID. Expose a recheck that refreshes
the exact target and returns a new core verdict. A replaced occupant requires
rediscovery. Never retarget by name.

Test direct, descendant and legacy coverage with real core bindings, a settled clan
witness, another generation, two projects with the same ID, reused names, a stale index,
unreadable state and the disabled setting. Prove inspection sends no signals, writes no
markers or claims, and takes no snapshots.

## 2. Preserve unfinished work (`preserve`)

Give runner and member adapters common prepare, finish and repair operations. Use
`turns/workspace_retention.py` for exact-owner pending evidence and `running_field` for
checked holds and releases. Preserve the prior pin state. Bind progress to the artifact
generation, close event and owner. Reuse the turn's retention, kill and result evidence.
Never enqueue a second stop order or create a hijack. A pending record can protect files
and resume cleanup but cannot authorize a signal.

1. Confirm the project file, workspace, workflow, Patch, timestamp and owner PID still
   agree. Write pending retention before pinning the matching claim. Guard both
   `axe/run_agent_runner_signals.py` and `axe/_run_agent_runner_shutdown_finalize.py`
   against early release or occupant cleanup during this operation. A pin by itself does
   not guard the runner's explicit SIGTERM release. Provide the same check to member
   settlement. Handle home and claimless turns without manufacturing claims.
2. Use `discover_workspace_retention_repos`, the opened-repo inventory and inherited
   baseline to cover the primary, linked, external and sidecar checkouts owned by this
   turn. Extract the reusable capture and fingerprint logic from
   `agent/hijack/_release_snapshot.py`. Use verified `snapshot_git_repo` captures,
   including staged, unstaged and untracked work. Preserve successes when another repo
   fails. Treat missing evidence or a failed probe as an error. Keep successful cancel
   snapshots quiet (the existing capture path calls `notify_rescue`). Preserve other
   callers' notification behavior.
3. After verified death, rediscover repositories and recheck fingerprints. Capture new
   or changed work again. Persist references and final evidence before releasing only
   the exact owner with both PID and timestamp checks. If saving fails, still attempt
   the stop and **keep the workspace**. Keep it on uncertain death, a live survivor or
   uncertain ownership too. Never clear an unrelated preexisting pin. If finishing or
   reopening wins before the signal, undo only this attempt's temporary hold.
4. A retry must find a pending owner even after `done.json` appears or the runner
   disappears. Reuse verified snapshots, repair interrupted cleanup, and never release a
   replacement owner. Exercise crashes between these steps with temporary Git repos and
   real claim files. Check that a second save restores the last write and a failed save
   leaves recoverable work.

## 3. Cancel queued units (`queue`)

Handle pre-run admission separately from a runner with `waiting.json`. Use the direct
typed and gate-approved launch bundles, `launch_beads.json`, request ID, plan digest,
logical unit and dispatch fingerprint. Expose pending units to inspection. Keep reads
bounded to relevant launches.

`AdmissionEngine` currently checks `canceled_unit` at dispatch. Reconcile covered units
before waiting on dependencies, holds or capacity as well. Reuse per-unit journal
cancellation, hold release and receipt logic in `launch_admission_engine.py`. The active
coordinator owns its bundle lock during the loop. Let it observe the persisted cancel,
and use the same locked reconciliation for an abandoned bundle. Return pending on
contention. Never cancel a mixed request wholesale, write a competing journal entry or
dispatch another unit while cleaning up. An uncertain dispatch stays pending until a
receipt or exact runner resolves it.

Close the dispatch-to-boot race recorded in `sase-249.1.2` note 2. Pass the original
launch facts through `launch_admission_runtime.py` and the automatic
`strand_escalation_launch.py` path to bootstrap. Preserve a known-empty close at
submission. Re-reading the close at boot can accidentally exempt an automatic launch.
Keep the deliberate launch exception and existing environment scrubbing. Test a blocked
mixed request, coordinator loss, a cancel between dispatch and boot on both paths, and a
deliberate relaunch.

## 4. Stop a runner (`runners`)

For a waiting or slot-queued runner, withdraw only its own wait and ready markers under
the directive and slot locks in `axe/run_agent_wait_markers.py`. Ensure a late ready
writer and the runner's direct fallback cannot revive it. Leave unrelated agents waiting
**on** the canceled bead to normal wait semantics. A processless waiter needs proof of
withdrawal. A waiter with a live process or inherited work takes the matching stop and
save steps.

For a working turn, prepare its snapshots, then recheck the cancel event, exact owner,
live token, hijack, terminal state and Rust verdict just before the first signal under
hijack's `target_index` lock. Respect `agent/hijack/locks.py` ordering. No snapshot,
process wait or retry loop belongs under that global lock.

The target lock currently protects hijack admission. The host writes `provider_done` in
`llm_provider/_invoke.py` and finalizer status separately. Make both sides participate
in one short exclusion boundary for the finish transition and stop intent plus first
signal. Use the locked, generation-bound intent to prevent a losing runner from starting
a commit. Cover deferred finalizers too. If finishing wins, return `let_finish` and
allow host completion with the existing follow-up guard. Never rely solely on a
best-effort lifecycle breadcrumb.

Use `live_verified_agent_pid` and the exact `request_user_kill` path, with a
cancellation source and the bead in the reason. Split initial signal from
`terminate_agent_processes` verification as needed. Keep gate protection, registered
supervisors and descendant verification intact. The immediate `killed` response, a bare
PID, an identity mismatch or a generic success flag cannot prove death. Recheck after
escalation. Keep survivors and unknowns pending with their claims. Record a verified
cancellation using the existing stopped outcome, reason and index update path. Preserve
a real completion that won first. Avoid `kill_located_agent`'s name-based monitor
lookup.

Test each runner state, late ready publication, deterministic barriers on both sides of
finalization, a hijack race, PID reuse, permission failure, a surviving child and a real
disposable process tree. Check runner shutdown cannot release a claim between signal and
verification.

## 5. Stop gates and monitors (`members`)

- Re-read the gate by artifacts directory and gate ID. Call
  `gate_turn.cancel.cancel_gate_turn` on a pending gate. Reconcile its actual return.
  Creation in progress stays pending. An accepted command finishes under its owner.
  Preserve an answer that won. Never signal the creator's claim PID or the decision
  process.
- Build `monitor.exact_stop.ExactMonitor` with the durable ID, project, artifacts,
  timestamp, PID and supervisor token. Use `stop_exact_monitor` and verify terminal
  state and supervisor exit. Preserve the normal suppressed follow-up result, including
  for legacy clan matches. Reuse the staged handoff guard for a monitor that has yet to
  start. Respect prepared host completion already executing.
- Share `bead.epic_launch.is_epic_launch_execution` with the note interrupt path. Defer
  a running epic launch, including its leased proc fallback, until its transaction
  finishes. Report it as outstanding and rescan its children. Never interrupt a
  partially created graph.
- Coordinate inherited workspace retention with the existing gate and monitor settlement
  APIs. Avoid re-entering lane locks. Test pending, creating, accepted and answered
  gates, stale and recycled monitor identities, staged and running monitors, a blocked
  stop, epic launch, dirty carried work and no follow-up after cancellation.

## 6. Reconcile and verify (`reconcile`)

Assemble the public calls. Acquire bounded cross-process locks scoped by project and
bead in stable order. Coalesce duplicates and overlapping ancestor and descendant
requests, and serialize attempts on the same exact turn. Recompute scope after acquiring
locks. Contention or a caller deadline returns pending work. Give independent targets
bounded parallelism without letting executor shutdown defeat a deadline. Keep the
existing close as the retry source.

Recheck immediately before each effect. Stop scheduling new work on a reopen, including
fresh signals. Still finish safeguarding files for processes already stopped. Rescan
after progress, including new session members, commits and children. Stop when a fresh
scan proves nothing remains or further progress needs a later pass. Report that
difference. Never spin on a survivor or a finishing agent. Merge observations by stable
identity so the second pass cannot erase a stop, double-count it or mistake a prior
failure for a live process.

After an epic launch clears, find open descendants even if no process ever started. Use
`epic_plan_launch_lock` before the short store lock. Follow
`writable_bead_store_for_machine` and the commit and publish pattern in
`scripts/sase_chop_bead_claim_checks.py`. Revalidate sponsorship and the same active
close in the writable store under lock. Ask the core rule for the child's coverage even
when it has no agents, using its ID as the launch bead. Skip exempt sponsors and
preserve evidence of a deliberate relaunch that already knew the close. Close only late
open children as canceled via `BeadProject.close` with a fixed reason, using
`force=True` for an open subtree and `bead_event_origin("host")`. Preserve existing
resolutions. A failed publication remains pending. Never mutate the read-only locator or
re-close the sponsor. Rescan for its agents.

Run integration tests with isolated stores, real Rust verdicts and controlled processes.
Cancel an eight-member swarm, a nested epic with waiting phase and land agents, and a
late child with no agent. Exercise a reopen between two targets, two concurrent callers,
partial failure and a bounded return. Inject a crash after each durable effect from hold
through release and child close through publication. Repeat from disk and assert no lost
work, duplicate effects, false stops, leaked temporary pins or new starts. Verify the
inspection result agrees after each pass, including a commit that lands first.

## Verification and handoff

Each phase runs its focused tests plus `just fix` and `sase tool run check`
(`decisions:guarded-recipes`, `decisions:check-full-is-explicit`). Use isolated fixtures
throughout. No global install (`decisions:global-install-is-human-only`). Keep temporary
Symvision entries keyed to an open consumer and remove them as callers land. Record
unrelated failures reproduced on the clean base as `PROPOSED FOLLOW-UP:` notes with the
evidence. Check existing reports such as `sase-22r` before attributing a failure.

The child epic's land agent verifies the combined suite and records the import paths,
result fields, examples and check evidence for `wire` and `bob` on `sase-249.1.3`. Child
phase workers close only their assigned beads. The child epic's land agent owns
completion of `sase-249.1.3` after the child work lands. Re-read any changed bead, run
`sase bead epic-symbols sase-249.1.3`, resolve leftovers and use
`sase bead close sase-249.1.3 --note "<what was verified>"` for that phase. Leave
`sase-249.1` and `sase-249` to their owners.
