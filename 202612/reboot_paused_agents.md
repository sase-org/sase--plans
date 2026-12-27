---
tier: epic
title: Pause working agents across a reboot
goal:
  Keep each interrupted agent's workspace safe and continue it exactly once when the
  restart policy or the user says to.
phases:
  - id: origin
    title: Distinguish a reboot from a personal hijack
    size: medium
    depends_on: []
    description:
      "origin: carry reboot provenance through the Rust ledger, recovery markers, scan
      wires and continuation prompt, with compatible Python adapters."
  - id: readback
    title: Verify the saved work in every checkout
    size: medium
    depends_on: []
    description:
      "readback: read back each local rescue snapshot, compare it with the source, and
      return proof or an explicit failure for the whole workspace."
  - id: rules
    title: Decide when a pause can continue
    size: medium
    depends_on:
      - origin
    description:
      "rules: extend the Rust restart and hijack rules for exact custody, consent,
      explicit resume, expiry warnings and replay after a crash."
  - id: labels
    title: Show paused agents everywhere
    size: medium
    depends_on:
      - rules
    description:
      "labels: project the reboot label through agent list, TUI rows, mobile and fleet
      while preserving the existing recovery actions and stopped grouping."
  - id: hold
    title: Take custody before releasing restart protection
    size: medium
    depends_on:
      - rules
      - readback
    description:
      "hold: provide an idempotent pause operation for a running turn or one from an
      ended boot, using hijack settlement and verified snapshots."
  - id: expiry
    title: Warn before a paused workspace expires
    size: small
    depends_on:
      - hold
    description:
      "expiry: post and remember a warning ahead of the configured deadline and keep
      expiry safe on a missed tick, failed notification or failed snapshot."
  - id: successor
    title: Continue in the same workspace once
    size: medium
    depends_on:
      - hold
    description:
      "successor: connect restart launch records to the hijack continue transaction and
      reconcile both records across races and crashes."
  - id: cli
    title: Inspect a restart and resume paused agents
    size: medium
    depends_on:
      - successor
    description:
      "cli: expose status, JSON and single or bulk resume through the shared recovery
      service, update the settlement notice and keep bare reboot help-only."
  - id: startup
    title: Recover working turns after boot
    size: medium
    depends_on:
      - cli
      - expiry
      - labels
    description:
      "startup: connect the bounded boot scan and recovery job to pause and
      continuation, wire the unplanned setting and keep waiting agents independent."
  - id: exercise
    title: Prove that a pause preserves work
    size: medium
    depends_on:
      - startup
    description:
      "exercise: extend the isolated runner tests through two simulated boots,
      concurrent resumes, an interrupted finalizer and a mixed epic."
proposed_by: bbugyi200.athena.sase-252.1.7
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-252.1.7
create_time: 2026-12-27 15:08:01
status: wip
---

- **PROMPT:**
  [prompts/202612/reboot_paused_agents.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/reboot_paused_agents.md)
- **PARENT:**
  [202612/seamless_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

# Pause working agents across a reboot

This child epic implements the `pause` phase of `plan:202612/seamless_reboots.md` for
`sase-252.1.7`. The restart store, boot scan, waiter replay, claim protection and epic
guards have landed. Keep them. The missing link is between a restart's decision about a
working turn and the hijack ledger that keeps its workspace and launches its successor.

## What the user gets

| Before interruption                                                       | What happens next                                                                                                                |
| ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Working in a numbered workspace, paused for an agreed restart             | Verify all changed checkouts and continue in place as a new turn when ready.                                                     |
| Working during a plain reboot or crash                                    | Keep the workspace and ask. The approved `unplanned_restart = ask` sets `reboot.continue_after_unplanned` to `false` by default. |
| Finishing when cut off                                                    | Keep the workspace and say a commit may be half done. Only an explicit continuation can proceed.                                 |
| Could not verify a snapshot                                               | Keep the workspace, report **not saved** with the reason, and block automatic continuation.                                      |
| Already stopped by a person, dismissed, or covered by a bead cancellation | Leave stopped. Never convert a personal hijack to a reboot hold.                                                                 |
| No dedicated workspace or ambiguous facts                                 | Show what needs attention without starting anything.                                                                             |

Preserve repeated-restart protection, the recovery off switch and existing waiter
behavior. A user can resume a paused agent days later. A later boot must still respect a
previous decision to wait for that person.

The outer epic owns watched-command delivery, the privileged reboot workflow, preview,
cancel orchestration, the TUI menu and return line, VM proof, guide and shell alias.
Make no memory edits. Keep the other approved decisions intact.

## Implementation boundaries

- Under `decisions:rust-core-required`, shared judgments and wire contracts belong in
  linked `sase-core`. Python gathers facts, performs effects and renders views. Use
  `sase repo open sase-core`, read its instructions and test the PyO3 round trips. Land
  each binding before its caller or in the same host completion. Verify
  `sase-core-revision.txt` includes all consumed changes. Host completion pins a
  coordinated change automatically. Ratchet for an already landed dependency.
- Follow `decisions:single-turn-agents`, `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`. Never revive a process, interrupt a
  live finalizer, adopt a staged handoff early or replay the original launch.
- Recheck the live bead and cancellation at admission per
  `decisions:live-bead-not-snapshot` and `decisions:canceled-bead-stops-agents`.
  Preserve host binding under `decisions:goals-host-binds`. Admission holds are advisory
  under `decisions:hold-pull-fail-open`. Exact claims, ledger revisions and launch
  identities protect the work.

## Phase `origin`

Extend `crates/sase_core/src/agent_hijack/{wire,ledger,continuation}.rs` and the
corresponding PyO3 contracts. Record `origin` (`person` by default, including old
records, or `reboot`) and the originating `restart_id`. Require a nonempty binding for
new reboot holds. Preserve the original turn and finishing evidence, verified snapshot
references and save result, including an explicit failure reason. Keep unknown or
inconsistent provenance ineligible for automatic action.

In `src/sase/agent/hijack`, thread these facts through record creation, revisioned
updates, stop intent and both runner and fallback marker writers. Keep the durable
`outcome=hijacked` and recovery identity so waits and epic cleanup still recognize
custody. Carry origin and restart identity through `AgentRecoveryWire`, scanner parsing,
compact list projection and Python decoding. Check settlement repair and rewrites.

Pass provenance through `_preview_prompt.py`. The Rust continuation frame should explain
the restart and tell the successor to inspect changes and check any push, message or
command before repeating it. Include the partial-commit warning if applicable. Keep
transcript handling, launch directive stripping and the original task. Test old and new
wire round trips, both marker writers, transitions and prompt modes. A personal hijack
keeps its current wording.

## Phase `readback`

Add a local verifier alongside `workspace_provider/repo_snapshot.py`. Reuse the Git
capture, manifest, pack and source-fingerprint helpers. The current
`RepoSnapshot.as_record()` drops the manifest path, and a matching cached fingerprint
alone cannot prove the saved bytes are still readable.

1. Combine the workspace root, opened-repo inventory, linked and sidecar checkouts,
   nested discovery and recorded roots. Deduplicate by real repository root. Surface
   discovery errors and missing expected roots. Distinguish a proven clean checkout from
   a read failure.
2. Once the writer has stopped, capture changes and retain a durable locator for each
   manifest. Reopen the published manifest and payloads. Verify identity, required
   objects and index and worktree contents against the checkout, including staged,
   unstaged, untracked and deleted paths. Use isolated local Git storage for readback.
   The restore helper can fetch published bases, so keep network access out of this
   path.
3. Recheck source fingerprints and inventory after verification. Any mismatch, missing
   or corrupt payload, moving checkout or incomplete inventory fails the whole save.
   Preserve successful evidence for a retry. Leave the source and its claim untouched.

Test with real temporary Git repositories, a clean root with dirty siblings, mixed
changes, stale evidence, a corrupt pack, an unreadable manifest and an edit during
verification. Keep ordinary hijacks' best-effort stop behavior.

## Phase `rules`

Build on `machine_restart/{after,claims,record,transition}.rs` and `agent_hijack`. Most
verdicts already exist. Keep the existing `pause=restart`, `work_saved`,
`continue_agreed`, `left_to_user`, `how=continue` and `agent_resumed` vocabulary.

- Distinguish a turn that still needs custody from a verified hold. A cut-off `continue`
  verdict still requires a pause and a second judgment. Today `claims.rs` can return
  `Nobody` for a held continuation. Keep restart protection until durable hijack custody
  exists. Allow the scan to checkpoint an unfinished transfer and resume it before
  retiring a boot or reporting settlement.
- Guard processless pause by proof of the exact local working turn, ended boot and
  numbered claim. Existing processless eligibility covers pre-provider cases. Add a
  narrow reboot rule without widening interactive eligibility or bypassing a live
  finalizer. Give stop, cancellation, real completion and conflicting custody priority.
- Bind planned consent to the specific recorded pause. Explicit resume authorizes one
  eligible held turn even after settlement. Preserve that intent through a deferred
  retry without treating all `pending` rows as user consent. Restrict bulk resume to
  actual reboot holds. Unknown launch outcomes require investigation. A stale request
  cannot authorize a different hold, stopped agent or superseded turn.
- Use the existing restart events wherever legal. Cover an independently resolved,
  dismissed or expired hold and an interrupted launch carried through another boot.
  Expose eligibility, reasons and the expiry-warning decision through Rust bindings and
  thin adapters in `sase.core.machine_restart_facade` and `sase.agent.hijack.core`.

Test the table, old records, every new rejected transition, stale IDs, repeated boots,
an explicit resume followed by rejudgment, and the claim owner at each checkpoint.

## Phase `labels`

Give a pending reboot hold the visible label **⏻ PAUSED · reboot**. Keep the internal
hijack recovery behavior and the stopped bucket. Carry a distinct presentation through
the shared Rust status and fleet projections (`agent_hijack/status.rs`,
`fleet_owner_facts.rs`, `fleet_contract/projection.rs`) and the gateway. Ensure a dead
PID or old error cannot overwrite it with a failure. Keep resolved, dismissed and
expired outcomes accurate and personal holds unchanged.

Cover Python's running and done listings, `agents/cli_list.py`, mobile
`integrations/_mobile_agent_summary.py` and the ACE filesystem, compact, snapshot and
fleet row paths. Preserve the field through deduplication, session or clan rollup and
render caching. Render the exact label in human views and expose the distinction in
machine output. Avoid per-row ledger reads on the UI thread. Check that Enter still
opens recovery, waiting dependencies remain parked and no paused turn becomes killable.
Use `decisions:project-labels-never-keys` for project labels.

Test identical fixtures across listing, mobile and fleet, plus session rows and ordinary
hijacks. Read the ACE and TUI performance and visual notes. Run targeted
`just fix-tui-screenshots` and inspect the changed goldens.

## Phase `hold`

Supply one reusable Python pause operation under `src/sase/reboot/` for both the planned
caller and startup. Support returning the hold to the same continuation service if a
planned restart is canceled in the same boot, with an accurate prompt. Accept the
restart ID and exact `Turn` including launch and current directories, process identity
and expected claim. Return the durable hijack ID, revision, custody and verification
result with a reason. Let the later reboot command use this operation without owning a
second stop protocol.

1. Record the pause attempt before effects. Revalidate the owner and match the exact
   member, even with a gate or monitor in the same session. Reuse the target slot and
   ledger compare-and-swap in `_stop_orchestrator_transaction.py`. Repeated requests
   converge on the same hold. A conflicting personal hijack stays personal.
2. For a live agent, persist intent and pin the claim before any signal. Leave live
   finalizers and handoffs to their owner. For an ended boot use the processless adapter
   and never signal the old PID, even if it is in use again. Preserve a real result that
   won the race. Keep the session, bead and exact numbered workspace.
3. Reuse `_stop_claim.py` and `_stop_evidence.py`. Confirm the ledger, claim and marker
   on disk. Run readback outside the store lock, then validate the same revision and
   claim before publishing success. Only a verified planned pause earns `agent_paused`.
   Report a failed save separately from a failed stop. Retain custody on verification
   failure and leave enough evidence to repair partial writes.

Test injected exits between reservation, intent, pin, stop, marker, evidence and
publication. Retry with a fresh process. Exercise a changed claim, reused PID, prior
pin, caller collision, finished-first race and an unrelated member of the same session.

## Phase `expiry`

Integrate with `ace/scheduler/_stale_running_hijack.py` and `agent/hijack/custody.py`.
Use `workspace.held_claim_ttl_days`, including disabled expiry. Warn once per reboot
hold one day before expiry, or at the halfway point for a one-day hold. Include the
name, deadline, save problem if any and resume command. Record successful delivery
durably with a stable deduplication key. Retry failed delivery. If the machine missed
the warning window, warn before releasing and give the user a chance to act on a later
sweep. Check the same hold is still active before expiry and make failed warnings
visible in status.

Keep the existing verified-release conditions and require fresh readback for a reboot
hold before expiry can free the workspace. Reflect expiry in recovery status. Test with
a controlled clock, missed and repeated sweeps, failed notification, failed capture, a
concurrent resume, disabled expiry and an unaffected personal hijack.

## Phase `successor`

Expose one bounded continuation and reconciliation service under `src/sase/reboot/` for
both the CLI and recovery job. Use
`recover_hijacked_agent(action="continue", expected_hijack_id=..., expected_revision=...)`
and its normal admission, reserved successor, inheritance acknowledgment and repair
path. Reuse the transcript, goal, bead, session, concrete model and workspace. Do not
call the waiter spawner or `sase agent restart` for work that already began.

- Recheck the live hold, claim, durable consent, stop and bead cancellation, provider,
  Git and network readiness. A continuation may have no saved waiter start file. Defer
  transient blockers with their reasons and keep normal concurrency limits.
- Save `agent_starting` before dispatch and bind its launch ID to one hijack resolution
  attempt. Preserve enough identity to recognize an already reserved or dispatched
  successor after either ledger write. Keep slow effects outside the restart lock.
- `replay.settle_launches` currently treats every `starting` row as a waiter launch.
  Dispatch settlement by `how`, including carried rows. Consult hijack reconciliation
  and admission evidence before retrying. A queued or resolving successor remains in
  flight. Mark back only on confirmed takeover. Retry only a proven nonlaunch. Keep an
  uncertain outcome visible and prevent blind redispatch. Reconcile actions from the
  regular recovery panel too, including dismissal and expiry.

Race a job, two resumes and ordinary recovery against one hold. Interrupt each durable
step, then rerun with fresh state and assert one successor at most. Check queued,
confirmed, failed and ambiguous launches, cancellation during downtime and a canceled
restart in the same boot and a second boot during resolution. Preserve waiter and
watched-command ownership.

## Phase `cli`

Register the built-in command in `src/sase/main/` following the CLI rules. A bare
`sase reboot` prints help and has no effects until the outer reboot phase lands.

| Invocation                                          | Behavior                                                                                                                                                              |
| --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sase reboot status` with optional `-j` or `--json` | Read the latest restart and outstanding holds, including a settled restart. Show who is back, starting, paused, stopped or needs help, with reasons and next actions. |
| `sase reboot resume NAME`                           | Resolve one unambiguous local reboot hold and request its continuation.                                                                                               |
| `sase reboot resume -a` or `--all`                  | Take a snapshot of eligible holds, request each once and report individual outcomes, including skips or failures.                                                     |

Status is read-only. Avoid observing a new boot or repairing records. Give JSON stable
machine fields for status, restart, name, reason, save state, expiry and available
action. Handle no history, unreadable data, a carried hold and a partially complete
scan. Use the shared projection for the later TUI. Never print prompts, credentials or
raw ledger dumps.

Require exactly one target form. Under the restart lock revalidate the exact hold and
record explicit consent via the Rust transition. Run the shared bounded service after
releasing the lock. Distinguish continued, queued, deferred and refused. Preserve the
warning for interrupted commits and unverified work. An explicit keep-work continuation
retains the workspace. It never discards a snapshot or starts the original prompt over.
Exclude personal, unrelated, expired, dismissed and ambiguous records from bulk action.
Use the same identity and admission checks for both commands.

Update `reboot/notice.py` to direct actual pauses to `sase reboot resume`. Retain the
existing relaunch advice for genuinely missing legacy waiters in mixed epics. Test
parser help and errors, status text and JSON, stale and duplicate names, manual resume
after settlement, mixed results, retry and races. Use fixture holds before startup
creates them. Keep the current advice for rows without an actual reboot hold.

## Phase `startup`

Wire the effects into `reboot/{facts,scan,recovery}.py`. Today `_pause` treats any
hijack as personal, `judge_turns` hardcodes the setting, and `due_agents` only returns
waiters. Match a reboot hold by turn, project, hijack and original restart identity,
including a carried entry. Session membership alone cannot confer consent. Feed the core
the actual save and consent facts, retaining the pre-stop finishing phase.

1. In the bounded startup look, durably protect each identified working or finishing
   turn, acquire the processless hold and verify the snapshot. Rejudge with those facts.
   Leave a resumable checkpoint if the time budget runs out. Do not bury incomplete
   custody behind the scan's existing once-only decision filter.
2. Have the job finish incomplete work and dispatch due continuations alongside waiter
   replay. Keep startup offline and launch-free. Preserve scan progress, fairness,
   readiness deferrals, the one settlement notice and a read-only dry run. A paused
   phase cannot delay sibling waiters or let `epic_rearm` duplicate the phase.
3. Add the boolean setting to `default_config.yml`, schema, config exports and
   applicable generated configuration inventory. Default missing or invalid values to
   false. Pass an explicit opt-in through the existing Rust rule only. A finishing turn
   always waits for the user. Update job descriptions and assertions affected by
   activation, including `tests/fakey/test_reboot_e2e.py`'s old epic relaunch step.

Test bounded retries, the stale sweep between checkpoints, planned and plain boots,
power loss, carried pauses, a second restart within ten minutes, opt-in, disabled
recovery, missing claims, offline Git and a canceled bead. Prove the host starts even
when capture fails.

## Phase `exercise` and acceptance

Extend `tests/fakey/_reboot_harness.py` and the real-runner reboot scenarios in isolated
homes. Simulate boot identities and shutdown or power loss without ever invoking a
system reboot. Use the planned pause API directly for the agreed case.

- Change staged, unstaged and untracked files in the main checkout, a linked repo and a
  sidecar. Check readback and the actual files, slot, transcript, goal, bead, model and
  new turn identity after continuation. Corrupt one snapshot and prove the claim stays
  held, the error is visible and there is no automatic launch.
- Crash during pause and again during successor admission. Run overlapping recovery and
  resume passes. Prove at most one admitted successor and one summary, including
  repeated restart, dismissal and cancellation before admission.
- Exercise an interrupted finalizer, a session with monitor or gate members, and an epic
  with one paused phase and waiting siblings. Check no old PID was signaled, no partial
  commit repeated, no unrelated member resumed and no phase duplicated.

Each implementation phase runs focused tests and `sase tool run check` in every changed
checkout per `decisions:guarded-recipes` and `decisions:check-full-is-explicit`. Use
local builds per `decisions:global-install-is-human-only`. At landing verify the core
pin, end-to-end evidence and the callable pause and resume interfaces needed by the next
outer phase. Record the evidence for `sase-252.1.7`. Leave closure of that phase to the
child epic's land process. Phase workers close only their own assigned bead after
checking its epic symbols. Record discovered work as `PROPOSED FOLLOW-UP:` notes on the
assigned phase. Leave the outer epic and sponsoring task alone.
