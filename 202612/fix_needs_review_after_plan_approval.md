---
tier: epic
title: Update Obsidian agent status reliably when plans are approved or answered
goal: On the first harvest with reliable evidence, retire the answered plan's reason
  and notification ID. Show current work, a new human decision or a terminal result.
decisions:
  post_approval_wait:
    ask: Show Queued until a post-approval coder, monitor, or epic phase is verified
      live?
    choices:
      queued: Show Queued during startup or dependency waits and Running once live
      running: Switch straight to Running on approval even while the coder or epic
        phases are waiting
    default: queued
    why: Matches the startup rule in sase-20w and distinguishes waiting from verified
      execution
    answer: queued
  commit_only_plan:
    ask: Settle a Commit-only tale approval (no coder launched) quietly as Declined?
    choices:
      declined: Show Declined with the reason and keep Drop and Redo available without
        an alert
      failed: Settle as Failed ("plan committed without coder") and post a failure
        notification
    default: declined
    why: Committing the plan alone is an intentional choice and needs no failure alert
    answer: declined
phases:
- id: core
  title: Classify settled gate turns and monitor turns accurately in host completion
  size: medium
  depends_on: []
  description: 'core: distinguish actionable gates from settlement, terminal decisions
    and monitor handoffs in host_completion, preserving verified liveness and finalizer
    checks. Expose the pending gate kind.'
- id: host
  title: Pin the core revision and expose pending_gate_kind in SASE host_completion
  size: medium
  depends_on:
  - core
  description: 'host: advance sase-core-revision.txt past phase core, thread additive
    pending_gate_kind through sase.agent.host_completion, and prove real gate-turn
    and monitor-turn shapes with the compiled Rust binding.'
- id: bridge
  title: Clear Needs you after plan approval across all plan, epic, and direct flows
    in sase-bob
  size: medium
  depends_on:
  - host
  description: 'bridge: use the host verdict and child epic to update plan and enforced
    direct requests on the next harvest, retire stale approval IDs, retry failed note
    writes and verify transitions against real Bob notes in isolation.'
proposed_by: bbugyi200.athena.1om--review
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 10:10:56
status: done
bead_id: sase-21g
---

- **PROMPT:** [prompts/202612/fix_needs_review_after_plan_approval.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/fix_needs_review_after_plan_approval.md)
- **BEAD:** [sase-21g](https://github.com/sase-org/sase--beads/blob/main/pages/sase-21g/README.md)

# Update Obsidian agent status reliably when plans are approved or answered

## What remains after `sase-20w`

The `^fix-needs-review` screenshot in `sase.md` shows two approved requests, `sase-20s`
and `sase-20v`, still in Needs you. At review time the tale had reached Review after its
coder finished. The epic still showed `needs_you / plan approval` with a fresh
observation and no progress. Treat `gate_id` as optional. The stale state alone puts the
note in Needs you even when gateway publishing is off.

`plan:202612/bob_launch_status.md` (`sase-20w`) covers the live-worker part of both
incidents. Its core phase landed at `2ac03224`. For a project `ace-run` without
`running.json`, a verified owner can now prove Running. A waiting marker still takes
precedence over that check. The same phase fixed reservation retirement. The host and
bridge phases cover the pin, launch-proc evidence, startup holds, missing heartbeats and
replays of a live coder and a live epic phase. These phases were still in progress at
review. An approved plan or a created child alone proves neither worker liveness nor
delivery.

Five gaps remain in the reviewed sources. Replaying synthetic records against the CLI's
`sase-core-rs` 0.46.12 reproduced the first two. The diff through `2ac03224` only adds
the liveness path to this verdict function. The last three follow from `sase-bob`
harvest at `c77a257` and were reproduced with in-memory lookups.

1. `host_completion.rs::pending_gate` accepts `done.outcome = gated` or a stored
   `gate_id` even after settlement. An answered gate can stay latest between turns or
   indefinitely after rejection, cancellation, timeout, commit-only or a failed handoff.
   It still reports NeedsYou and can republish the old notification.
2. A monitor before supervisor startup, a completed epic launch before child sync and a
   failed launch can all return `unknown` with `waiting=false`.
3. `SaseAgents.lookup` folds `waiting.json` into `pending_gate`. `_map_plan` trusts it
   ahead of the session verdict, then mislabels other waits as human input.
   `named_selection.rs` can skip an unfinished, non-exact match with `parent_timestamp`.
   An older named record can thus hide the latest coder.
4. Without a live phase or gate, an open child epic with queued workers or no indexed
   workers falls through to `_write_checking`. It reissues the prior state and reason.
   Child creation can also precede a launch failure.
5. `_map_enforced` only tries `_escalate_direct_to_plan` for a settled direct worker
   lacking a return on an open bead. A monitor remains `monitored`, and the parent can
   even close before the next poll.

## Scope and coordination

- Fix the common observation path for approvals from ACE, CLI, Telegram, the gateway and
  automation. Keep existing gate execution, host adoption, polling cadence and launch
  authority per `decisions:gates-never-block`, `decisions:single-turn-agents`,
  `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`. Harvest never answers a gate,
  relaunches a worker, closes a bead or invents a return.
- Keep shared session classification in Rust per `decisions:rust-core-required`. Python
  transports it and Bob maps it to note states. Use `/sase_repo` for linked and external
  checkouts. Use disposable homes, indexes, stores and vaults. Bob already supports
  these states, clearing the reason and dropping `gate_id` on exit from `needs_you`.
  Leave Bob CLI, plugins and live data untouched.
- Before work in each repo, check the current `sase-20w` phases and commits. Build on
  their changes and reuse their tests. Leave reservation, admission and hold repair to
  that epic. If work overlaps, reconcile the pin and harvest changes against the landed
  versions and rerun the combined cases before landing. Preserve generation, writer,
  duplicate, privacy, drop and launch-proof checks.

## Phase `core`

Work in `sase-core` under `crates/sase_core/src/agent_scan/`. Keep the existing verdict
enum and input wires. In `host_completion.rs`, initialize a serde-defaulted
`pending_gate_kind: Option<String>` to `None` in both `HostCompletionWire` constructors.
Return the current kind only for `NeedsYou`. Take it from `turn.gate.kind` with the
existing metadata fallback pattern. An unambiguous standalone `pending_question` can
report `question` without IDs. Keep `pending_gate_identity` restricted to real gate
turns. Every other verdict must clear all three pending fields.

### Evidence and precedence

1. Preserve latest-turn ordering, full-record guards, history completeness, existing
   running and waiting markers, verified owner checks and ordinary done/finalizer
   validation. A newer coder, replanner, gate or monitor supersedes prior turns. Never
   derive `Settled` from a handoff, a label or a bead.
2. Classify an actual gate turn with a known state **before** the legacy pending check.
   Use the scanner's `agent_meta.agent_session_turn` and the matching
   `done.agent_session_turn` for missing fields. Fall back to the same member's flat
   `gate_state` if its nested state is absent. Prefer current metadata for follow-up
   disposition. Settlement publishes a done marker before finishing the metadata update
   and may update follow-up fields again. Match turn kind and nonconflicting identity.
   Keep unreadable, contradictory or unsupported evidence unknown without IDs. A
   partially written snapshot must never prove final failure or delivery.
3. `scanner.rs` folds flat `gate_*` and `monitor_*` fields into turns. Even a creator's
   `gate_id` can yield a gate-shaped projection. Retain `pending_gate()` for stateless
   legacy records, creator markers, `.sase_gate_pending` and inherited `gated` outcomes,
   including the existing monitor-shaped fixture. Keep `pending_question` precedence for
   ordinary workers. Never let residual markers override a known settled member.
4. `gate_turn/member.py` seeds the stop label **before** anyone decides. Interpret plan
   branches only after terminal settlement and only for kinds `plan` or `epic_plan`
   (includes legends). Use the resolved `turn.stop_status` or matching
   `done.status_label`, the key emitted by `gate_turn/_settlement_support.py`. If needed
   for disambiguation, read `gate_selected_option_ids` from the same artifact's metadata
   or done marker in Rust. It is absent from the turn wire. Compare the exact selection
   as a set. Avoid extra reads on ordinary scans and avoid reading mutable notification
   state or parsing rendered text.
5. Follow `turns/settlement.py` and Rust `gate_followup`. Both `launched` and
   `launched-degraded` are positive launch receipts. A nonblank follow-up agent with no
   conflicting disposition also indicates handoff. A confirmed launch beats a leftover
   diagnostic. Honor `not-launchable`, `failed`, a failed attempt or nonblank follow-up
   error without launch proof. `suppressed` alone proves neither launch nor failure.
   Never treat a configured next action as a receipt.

### Gate verdicts

Apply the following rows in order within each state. “Waiting” means `Unknown` with
`waiting=true` and no pending identity. All other rows have `waiting=false`. Preserve
the recorded outcome unless the table gives a normalized one. Normalization applies only
to the observation, never to stored markers.

| Gate state                             | Evidence                                                                                           | Verdict and outcome                                                   |
| -------------------------------------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `pending`                              | Unanswered, including recoverable execution failure                                                | `NeedsYou`                                                            |
| `settling`                             | Still actionable due to a recorded execution failure                                               | `NeedsYou`                                                            |
| `settling`                             | Active gate execution, no actionable failure                                                       | `Running` for the gate operation itself                               |
| `failed`, `timeout`, `stopped`, `lost` | Confirmed recovery launch                                                                          | Waiting for successor                                                 |
| Same terminal states                   | No recovery launch                                                                                 | `Failed` with `failed`, `timeout`, `cancelled` or `lost` respectively |
| `answered`, `completed`                | Confirmed follow-up launch                                                                         | Waiting for successor                                                 |
| `answered`, `completed`                | Failed handoff or terminal plan failure projection (`PLAN FAILED`, `EPIC FAILED`, `LEGEND FAILED`) | `Failed / followup_failed`                                            |
| `answered`, `completed`                | Plan rejection (`reject` alone or matching rejection status)                                       | `Failed / plan_rejected`                                              |
| `answered`, `completed`                | Tale commit alone with successful `PLAN COMMITTED` projection and no successor or next action      | `Unknown / plan_committed`                                            |
| `answered`, `completed`                | Suppressed follow-up, e.g. live creator                                                            | `Unknown / gate_answered`                                             |
| `answered`, `completed`                | Plan approval or feedback awaiting transfer, or another gate with a requested continuation         | Waiting for successor                                                 |
| `answered`, `completed`                | Known answer with no continuation                                                                  | `Unknown / gate_answered`                                             |

Keep the `settling` execution bucket in `gate_turn/state.py` separate from post-answer
waiting. It says nothing about whether the successor has started. `approve` and
`approve+commit` both request a coder for a tale. A selection alone cannot prove archive
success. `feedback` requests a replanner. An epic or legend approval can have no
`gate_next_action` because `notification_gates/adapter_plan.py` publishes the terminal
gate before submitting the monitor or leased proc. Treat this interval as awaiting the
next observation even when the launch is external or skipped. Never infer that a monitor
or child already exists. A later terminal failure projection takes priority over an
earlier approval label in the done file.

### Monitor verdicts

- Respect the existing pending marker paths and ordinary done outcomes. Handle
  `turn.kind == "monitor"` with no done marker or `done.outcome == "monitored"`.
  Preserve existing fail-closed behavior for prepared monitors. When `completion_ref` or
  `host_completion_status` identifies one, bypass the new terminal monitor rules. Never
  promote a prepared result to success here.
- Without done, preserve explicit waits and verified execution. A staged launch or a
  `running` monitor awaiting its first supervisor PID is waiting. A projected `held`
  stage, dead or mismatched owner or terminal metadata mid-write is insufficient to
  claim running or a fresh queue observation. In particular, `supervise_finish.py`
  writes terminal metadata before follow-up and done.
- For monitored terminal records, check actual state before the configured stop label. A
  failed launch can still carry `EPIC CREATED`. Confirmed follow-up launches, including
  recovery after timeout or failure, wait for the successor. Without such a launch,
  classify `failed`, `timeout`, `stopped` and `lost` as `Failed` using the gate state
  mapping above. A failed follow-up to an otherwise completed monitor yields
  `Failed / followup_failed`.
- A completed launch with `EPIC CREATED` or `LEGEND CREATED` and no follow-up error is
  waiting for child visibility, retaining `outcome=monitored`. Preserve ordinary unknown
  behavior for unrelated completed monitors with no successor. No monitor may resurrect
  an older approval.

### Tests

Add focused Rust tests beside `host_completion.rs` for each row and pending-field
invariant. Include a seeded approval label while pending, stale markers, a recoverable
execution failure, a terminal failure overriding an approval, both orders of
`approve+commit`, a custom gate named `reject` or `commit`, suppressed and degraded
launches, `not-launchable`, mismatched records, held and pre-PID monitors, a failed
monitor labelled `EPIC CREATED`, recovery and prepared monitors. Retain
`host_completion_liveness_tests.rs` and legacy identity tests. Extend
`crates/sase_core_py/src/agent_scan/tests.rs` to check the serialized verdicts, IDs,
kind, waiting flag and normalized outcomes. Run `just test -p sase_core` and
`just test -p sase_core_py`, then `sase tool run check` in `sase-core`.

## Phase `host`

Work in `sase` after phase `core` commits.

1. **Advance the core pin.**
   - Check ancestry of the current pin, `2ac03224` and the new core commit. Use
     `just ratchet-core-revision` if needed. Require the new pin to contain all three
     and never lower a newer pin. Rebuild the workspace `sase_core_rs` binding at that
     revision, leaving release version pins unchanged.

2. **Expose additive `pending_gate_kind` in `src/sase/agent/host_completion.py`.**
   - Add `pending_gate_kind: str | None = None` to `HostCompletion` (default `None` so
     all existing positional/keyword callers stay compatible).
   - In `_verdict_from_records`, populate
     `pending_gate_kind = _optional_str(payload.get("pending_gate_kind")) if verdict == "needs_you" else None`.

3. **Add real-binding tests in `tests/test_host_completion.py`.**
   - Preserve the `sase-20w.2` liveness and incomplete-history tests. Exercise
     `host_completion.lookup` through real scan/index conversion and the compiled
     `host_completion_verdict` binding in a disposable project. Use flat metadata and
     done files as emitted by SASE, distinct timestamps, session and parent links,
     differing gate and notification IDs and repeated reads of the same gate directory
     across settlement. Verify the following transitions.
     - Pending `PlanApproval` / `EpicApproval` gate turn -> `needs_you` with
       `pending_gate_id`, `pending_notification_id`, and `pending_gate_kind` (`"plan"` /
       `"epic_plan"`).
     - Answered tale gate turn (`gate_state: "answered"`, `done.outcome: "gated"`,
       `gate_stop_status: "TALE APPROVED"`) before `--code` appears -> `unknown` with
       `waiting=True` and all `pending_*` fields `None`.
     - A queued child with `waiting.json` and `parent_timestamp` wins over an older
       named turn and returns `unknown` with `waiting=True`. A subsequent question
       returns `needs_you` with its own identity and kind.
     - Answered tale gate turn followed by a live `--code` turn (no `running.json`,
       verified claim) -> `running`.
     - Rejected plan gate turn (`gate_selected_option_ids: ["reject"]`,
       `gate_stop_status: "PLAN REJECTED"`) -> `failed` (`outcome == "plan_rejected"`).
     - Commit-only plan gate turn (`gate_selected_option_ids: ["commit"]`,
       `gate_stop_status: "PLAN COMMITTED"`) -> `unknown` (`waiting=False`,
       `outcome == "plan_committed"`).
     - Cancelled / timed-out / failed gate turn -> `failed`.
     - Epic approval followed by `--mon` (`monitor_state: "completed"`,
       `monitor_stop_status: "EPIC CREATED"`, `done.outcome: "monitored"`) -> `unknown`
       (`waiting=True`), and failed `--mon` (`monitor_state: "failed"`) -> `failed`.
   - Also test old payloads missing the kind, failed and suppressed follow-ups, monitor
     startup, stale pending fields on non-pending verdicts and incomplete or unreadable
     history. Missing data stays unknown with no invented waiting, success or identity.
     Never add a Python classifier.
   - Run targeted pytest on `tests/test_host_completion.py`, then `sase tool run check`.

## Phase `bridge`

Work in `sase-bob`, using `just install-venv` with `SASE_PYTHON_PATH` and
`SASE_RUST_CORE_PATH` set to the tested sources. Preserve `sase-20w.3` changes in
`_reconcile_grant` and `_write_checking`. Exercise both grant-backed and gate-launched
requests through normal harvest.

### Adapter and presentation

In `src/bob_sase/sase_api.py` append `pending_gate_kind: str | None = None` to
`HostCompletionRecord`. Copy with `getattr` and optional text normalization in
`_copy_host_completion`. Keep older hosts readable. Separate `has_wait_marker`
(`waiting.json`) from `has_pending_gate` (`pending_question.json` or
`.sase_gate_pending`) on `NamedAgentRecord`. Set `AgentLookup.pending_gate` only from
human markers. Keep the legacy `waiting` property for unenforced callers.

> [!decision] post_approval_wait = queued Use `"queued"` as the post-approval waiting
> note state (clearing `reason` and `gate_id`, keeping ledger state `S.LAUNCHED`, and
> preserving `Epic · k/n` progress when a child epic exists).

> [!decision] post_approval_wait = running Use `"running"` as the post-approval waiting
> note state (clearing `reason` and `gate_id`, keeping ledger state `S.LAUNCHED`, and
> preserving `Epic · k/n` progress when a child epic exists).

> [!decision] commit_only_plan = declined For `plan_committed` without a closed-done
> bead and return, transition the note and ledger to `"declined"` with reason
> `"plan committed without coder"` (no failure notification).

> [!decision] commit_only_plan = failed For `plan_committed` without a closed-done bead
> and return, transition the note and ledger to `"failed"` with reason
> `"plan committed without coder"` and post the failure notification.

Apply the selected presentation to post-answer waits. Change only the displayed state. A
wait never proves execution, submission, completion or a new launch. Keep the existing
Running display for all phases done with a waiting lander. Commit-only settles the
dispatch request without creating return evidence or changing bead state.

### Map the current observation in `src/bob_sase/harvest.py`

**Plan before child creation.** Keep `_map_plan` capability, generation and issue-tree
checks. Use `_worker_agent_for(request)`. The session observation outranks named markers
even when the named match is older. Map it as follows.

| Observation                           | Note action                                                                                                                                                                                                                           |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `needs_you`                           | Use `plan approval` for `plan` or `epic_plan`, `waiting` for a question or other gate. Keep the old plan label for missing kind unless a current question is known.                                                                   |
| `running`                             | Show Running and clear the old reason and ID.                                                                                                                                                                                         |
| `unknown` with `waiting=true`         | Show the chosen waiting state for a handoff, dependency, runner slot or pending child sync.                                                                                                                                           |
| `unknown / gate_answered`             | The human decision is over. Retire a stale Needs you once using the waiting display while awaiting the next observation. Do not claim a detached launch or keep refreshing this answer.                                               |
| `unknown / plan_committed`            | Apply the commit-only choice. If the bead is already closed done with a return, retire the approval as for `gate_answered` and require actual settled proof before Review.                                                            |
| `failed` or `finalizer_failed`        | Show Failed with `plan rejected`, `plan cancelled`, `plan timed out`, `followup failed`, `finalizer failed` or `run failed` matching the outcome. Keep legacy `rejected` and `stopped` aliases.                                       |
| `settled`                             | Keep current close, return and evidence requirements and missing-return failure.                                                                                                                                                      |
| No session match (`None`)             | Only here use current named markers. A pending question means Needs you with `waiting`, a generic pending gate retains the plan fallback, and a wait marker alone uses the wait display. Ignore obsolete markers on finished records. |
| Bare `unknown` or an unavailable read | Preserve uncertainty. Never infer an answer from missing data or fall back to a stale marker.                                                                                                                                         |

An unavailable or inconclusive lookup must not renew `observed_at` or reissue an old
approval. Aging alone cannot remove Needs you. Bob documents Checking for stale Running
observations. A confirmed transition needs an explicit note write, and Bob's terminal
`unknown` state is never a temporary fallback.

**Child epic.** Retain newest parented plan selection, `_epic_progress`, cancellation
and supersession handling. Track `Epic · k/n` across all states, including a first
observation after the approval and monitor were both missed.

- For an open child check active phases and `.land`. Preserve the order of current human
  gates, live workers, all phases done with a waiting lander, then phase or land
  failures. A phase question keeps Needs you with `waiting` and its own notification.
  Keep the existing unique-ID rule across workers.
- Before the queue fallback, honor a confirmed parent launch failure when the graph was
  published but no child execution took over. Graph publication precedes launch in
  `cli_work_from_plan`. Test an open child with no workers after a failed launch, plus
  an active child that supersedes the parent. Do not mistake an older parent failure for
  failure of a live or delivered epic.
- Handle explicit phase or land waits with the selected display. When the child first
  appears with no worker directories, clear the old plan approval and write progress
  even if a preceding tick already moved the note to Queued or Running. A visible child
  proves the parent approval ended. Missing or unreadable observations alone never
  dismiss a later genuine phase question. Avoid repeated fresh heartbeats based only on
  unchanged graph presence.
- With a closed-done child, continue to consult `.land`. Apply the waiting display to a
  recorded wait. If the first child observation is already closed and land is
  unavailable, still clear a superseded parent approval once and show progress. Require
  settled land finalizers, the parent closed done and a recorded return for Review or
  Review Thin. Preserve existing missing-return failures. Never infer delivery from the
  monitor or graph.

**Enforced direct requests.** In `_map_enforced` retain the existing settled, open-bead,
no-return escalation. Also check for a child when the latest direct session reports a
gate or monitor handoff, including a wait, a completed `monitored` outcome or a failed
launch with a published graph. Do this before generic failure or checking returns and
even if the parent closed between polls. Do not require harvest to have seen Needs you.
Use `_escalate_direct_to_plan` only with plan support, a validated matching child and
the same guarded `ledger.upgrade_mode` transition. Reuse the validated tree for mapping
where possible. Preserve the request, worker and generation. A missing or invalid tree
cannot prove escalation.

Without a child keep direct mode. Handle a confirmed post-answer wait, a suppressed
answer, rejection, cancellation, commit-only and launch failure before generic direct
mapping can leave the note unchanged. Share the plan mapping for these outcomes. Retain
ordinary direct delivery, missing-return, research and unenforced behavior. A generic
wait or question alone never changes the request mode.

### Publish and recover safely

- Reuse the writer-pinned `dispatch_update`. Clear the stale reason on active non-human
  states, replace it on failures and clear progress outside epics. On every successful
  exit from Needs you, clear cached `note_gate_id` too. Keep `--gate-id`
  capability-gated. When enabled, send the empty value to clear an ID or publish only
  the current opaque `pending_notification_id`. A newly pending worker gate without a
  usable notification must clear the old ID even on a Needs you → Needs you transition.
  Avoid falling back to the spent launch notification on these paths. Keep launch-gate
  behavior intact.
- Pass the target state into `_completion_facts` or filter at the shared write boundary.
  Active writes (`queued`, `running`, `needs_you`) omit `ended_at`, `host_outcome`,
  `host_commits` and `host_artifacts` from intermediate turns. Preserve existing
  terminal evidence. Omitting these fields prevents premature writes and leaves
  previously stored timestamps untouched.
- `Harvest.run` skips terminal ledger rows. Today `_write_plan_note` and `_map_enforced`
  can transition first, then `_write_note` defers a failed Bob update forever. Keep
  these terminal writes retryable. For example, return a success/deferred result from
  the writer and finalize the ledger only after an acknowledged note write for this
  generation. Preserve intentional no-note handling, writer refusal, compare-and-set
  guards, drop protection and existing deduplication. Replay idempotently after a crash
  between write and transition. Never resubmit work or notify twice.

### Regression tests and docs

1. In `tests/test_sase_api.py` and `tests/test_harvest.py` replace the plan-only
   `test_plan_waiting_worker_stays_needs_you` assumption. Test the actual
   `SaseAgents.lookup` adapter, host kind copying with old and new payloads, wait-only
   and human markers, stale named evidence against newer session facts, and a bare
   unknown without a fresh timestamp. Keep legacy unenforced coverage. Use different
   gate, launch and notification IDs. Assert the note, ledger, sparse progress, reason
   and ID after each tick with publishing on and off, including two concurrent phase
   notifications and a new question.
2. Replay approval → queued coder → verified live → new question → answer → delivery.
   Include feedback → replanner → fresh approval, rejection, timeout, cancellation,
   failed handoff, suppressed creator and the chosen commit-only behavior. Assert active
   writes omit terminal facts. Inject a transient Bob error and restart during a
   terminal write, then check convergence, a single failure alert where required, and no
   stale-generation writes or relaunch.
3. Replay approval → monitor → graph with absent workers → all waiting → live phase →
   phase gate → waiting lander → settled delivery. Test failed monitors before and after
   graph publication, a child appearing between polls and a direct request first
   observed after parent closure. Include an attached worker whose name differs from the
   bead, mismatched runs, unavailable trees, plan mode off and no-child direct controls.
   Keep the `sase-20w` grant replay.
4. Extend `tests/e2e/real_sase_plans.py` and its pytest driver. Tick immediately after
   settling a real gate, before inserting any successor. The existing helper uses
   `creator_live=True`, which suppresses the detached tale handoff. Cover it separately
   from normal settlement with only provider spawn intercepted. Prove rejection directly
   from the settled gate **without** the synthetic newer `plan_rejected` worker.
   Exercise real project claims without synthetic `running.json`, queued follow-ups and
   child sync. A fixture using `epic_launch_mode=skip` cannot by itself exercise a
   monitor. Include indexed monitor records and verify persisted Bob frontmatter via
   `bob agents show`, without substituting the ledger for missing note values.
5. In `tests/e2e/real_sase_gateway.py` check the persisted note immediately after the
   real answer and before materializing the running successor. Check the next question
   replaces the earlier notification and clears on answer. Update `docs/dispatch.md`
   with the mapping, polling boundary, commit-only choice and distinction between
   enforced waits and human action.
6. Run focused pytest and the explicit source-backed suites following
   `tests/e2e/README.md`. Use `/sase_repo` for test dependencies, an absolute debug
   `BOB_E2E_BIN` and the gateway and plugin fixtures for the gateway case. Run
   `just e2e tests/e2e/test_real_sase_plans.py` and
   `just e2e tests/e2e/test_real_sase_gateway.py` with those inputs. Report any skips
   separately. The normal check can skip the real-binary tests.

## Verification and landing

Run `sase tool run check` in each changed root after focused tests per
`decisions:guarded-recipes` and `decisions:check-full-is-explicit`. At landing record
the tested revisions, verify pin ancestry and replay both `sase-20w` live-worker cases
plus the handoff gaps. Require the first harvest with authoritative evidence to retire
the old approval, no duplicate launch, no false Review and no disruption to a new
pending gate. Older hosts must load safely without the new field. Correct verdicts
require the upgraded core and host. Deployment on Athena remains a separate
human-approved step per `decisions:global-install-is-human-only`.
