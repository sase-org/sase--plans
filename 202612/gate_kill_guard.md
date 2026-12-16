---
tier: epic
title: Gate kill guard · killing an agent row never kills a live gate turn
goal: No kill of an agent, session, clan, group, panel, or marked set signals a gate
  turn's decision run, its option command, or the follow-up it launched; a running
  gate decision stops only through its own gate row
phases:
- id: process-guard
  title: Gate-owned processes are immune to non-gate kills
  depends_on: []
  size: medium
  description: 'process-guard: gate members stop inheriting the creator''s scratch
    key, decision runs and option commands carry a gate marker instead, and request_user_kill
    plus terminate_agent_processes never signal a gate-owned process (or anything
    below it) unless the kill targets that gate; sase agent kill of a gate member
    never signals the creator.'
- id: row-guard
  title: TUI kill selection never targets a live gate decision
  depends_on: []
  size: medium
  description: 'row-guard: a live ace-gate claim no longer becomes a hidden killable
    STARTING row, and focused, panel, group, clan, marked, tribe, custom, and kill-all
    selections skip gates with a running decision the way they skip active named procs,
    without aborting the rest of the batch; pending gates still cancel.'
- id: exit-proof
  title: End-to-end proof, docs sweep, and DEV-CLOSE for dev-f
  depends_on:
  - process-guard
  - row-guard
  size: small
  description: 'exit-proof: one real-process test kills the creator by every path
    while a fixture decision run, its option command, and a parented follow-up are
    live, and all three survive; then record DEV-CLOSE: dev-f on sase-1yx.2.'
proposed_by: bbugyi200.athena.sase-1yx.2.1.4
proposed_with: claude/opus
parent_bead: sase-1yx.2.1.4
create_time: 2026-12-15 20:09:07
status: done
bead_id: sase-1yx.2.1.4.1
---

- **PROMPT:** [prompts/202612/gate_kill_guard.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/gate_kill_guard.md)
- **PARENT:** [202612/rails_reboot_and_gate_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md)
- **BEAD:** [sase-1yx.2.1.4.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.2.1.4.1.md)

# Gate kill guard · killing an agent row never kills a live gate turn

This child epic implements phase `sase-1yx.2.1.4` (gate-kill-guard, dev-f half a) of the
rails epic `sase-1yx.2.1` (`plan:202612/rails_reboot_and_gate_fixes.md`). Landing this
epic triggers the upward close cascade, which closes `sase-1yx.2.1.4`. No agent in this
epic closes `sase-1yx.2.1.4`, `sase-1yx.2.1`, `sase-1yx.2`, `sase-1yx`, or any other
ancestor.

Governing decisions: `decisions:rust-core-required`, `decisions:guarded-recipes`,
`decisions:check-full-is-explicit`, `decisions:global-install-is-human-only`.

## Contract

1. No kill of a non-gate row signals a gate turn's decision run, its option command, or
   the follow-up it launched. This covers `sase agent kill` by agent name and by session
   name, and the TUI focused, panel, group, clan, marked, tribe, custom-selection, and
   kill-all paths, including the durable cleanup proc's process-tree sweep.
2. Gate rows with a running decision are excluded from bulk cleanup, as active named
   procs already are.
3. A running gate decision stops only through the gate's own row: the gate's cancel
   path, or an explicit kill that targets the gate member itself
   (`sase agent kill <session>--gate`). The TUI's focused-kill guard on a settling gate
   ("Gate is waiting for a decision") stays exactly as it is.
4. The decision run never carries the creator's scratch key or identity.
5. Interpretation, stated so no phase re-litigates it: selecting the follow-up agent's
   own row (by name, mark, group, or clan) is an explicit kill of that agent and is
   allowed. The contract forbids reaching the follow-up _through_ the creator or the
   gate, for example as a ppid descendant of a decision run.
6. Out of scope: an auto-resolved gate whose decision runs inline inside a live
   creator's own `sase` CLI call (`service_creation.py` `_resolve_auto_gate`,
   `creator_live=True`). That decision process is the creator's own process and dies
   with it. Its option command still carries the gate marker (phase `process-guard`), so
   the approved command itself is not signalled.

## Why there is no sase-core change

`decisions:rust-core-required` puts shared deterministic logic in sase-core and leaves
filesystem and process side effects in Python. Planning found:

- **Named-agent selection is already safe.** In sase-core
  `crates/sase_core/src/agent_scan/index/named_selection.rs`, the
  `if !exact && hit.parent_timestamp.is_some() { continue; }` rule (about lines 87-89)
  means a non-exact (session or workflow-name) lookup never resolves to a live session
  member. A gate member is created with `workflow_name=<session>` and a
  `parent_timestamp`, so `sase agent kill <session>` cannot pick a live gate. Only the
  exact `<session>--gate` name can, and that is the explicit gate kill the contract
  allows.
- **`plan_agent_cleanup` never sees a correctly labeled live gate.** The planner has no
  gate or named-proc concept. The TUI partitions gates and named procs before planning.
  The rows that slip through are mislabeled:
  - the claim-derived STARTING row, which has no gate identity
  - the folded session root, which copies `gate_state` but not `is_gate`

  Those get fixed at their Python source (phase `row-guard`). The process guard sits at
  the signalling layer that every frontend goes through (phase `process-guard`).

If a phase disproves either point, follow the parent epic's fence: change sase-core
through `sase repo open sase-core`, cover it in its Python callers, and move
`sase-core-revision.txt` past the commit (see `docs/contribute/rust-backend.md`, "pin"
section).

## What planning verified (2026-12-15)

Re-verify each item before building on it. These are leads, not guarantees.

- **The gate member inherits the creator's scratch key.** `turns/member.py`
  `create_agent_session_turn_member` calls `create_followup_artifacts` with
  `stamp_creating_process=False`. Its `copy_runner_boot_meta(base_meta, followup_meta)`
  copies `launch_scratch_key` (`axe/runner_boot_meta.py` `RUNNER_BOOT_META_KEYS`). Any
  termination whose `artifacts_dir` is the gate's therefore sweeps every process
  carrying the creator's key (`agent/_user_kill_tree.py` `terminate_agent_processes` →
  `read_recorded_scratch_key`).
- **Decision-run environments keep the caller's scratch key.**
  - Detached `sase gate answer` becomes a proc
    (`notification_gates/cli_answer_submit.py`, `procs/spawn.py`,
    `procs/supervisor.py`). Env hygiene (`agent/env_hygiene.py`) strips `SASE_AGENT*`,
    `SASE_CHOP_*`/`SASE_JOB_*`, and `SASE_PROC_*`, but not `SASE_LAUNCH_SCRATCH_KEY`. An
    answer submitted by an agent, or a proc started from an agent's environment, carries
    that agent's key.
  - The option command copies `os.environ` (`notification_gates/command_runner.py`,
    about line 75). It sets `SASE_GATE_COMMAND=1` and starts no new session, so it
    shares the decision run's group, session, and key.
  - Decision runs also happen inline:
    - in the TUI, through worker threads for plan and launch approvals and durable
      `sase gate answer --no-detach` procs
    - in the mobile bridge (`integrations/_mobile_notification_actions.py`)
    - in the handoff-reconcile auto-resume proc (`gate_turn/_handoff_reconcile.py`)
    - in the reclaim chop (`gate_turn/_reclaim_pending.py`, failed-branch launch)

    Every turn-backed execution binds `gate_turn/log.py`
    `bind_gate_turn_execution_callbacks`.

- **Pid stamping.**
  - `_claim_gate_turn_execution_capacity` (`gate_turn/log.py`) stamps the settling
    process's `os.getpid()` into the gate's `pid`/`process_identity` and sets
    `gate_state="settling"`.
  - `on_process_state` then overwrites `pid` with the option command's pid, so the
    decision-run pid is lost from meta except as `gate_claim_holder_pid`.
  - `gate_turn/start_claim.py` `hold_gate_turn_claim_for_settlement` moves the
    `ace-gate` RUNNING claim onto the settling pid. While the gate is pending, that
    claim's pid is the creator pid (`move_gate_turn_claim` transfers creator → creator).
- **The kill-tree sweep protects nothing gate-owned.** `_TreeTermination.discover`
  (`agent/_user_kill_tree.py`) excludes only `shielded_pids` (self, ancestors, and the
  caller's `protected_pids`) from the strong members: runner, group, session, and
  scratch key. `agent/process_registry.py` protects other running agents only from the
  weak (ppid-descendant) step.
  - A scratch-key match on a non-TUI proc's pid or pgid is routed to `kill_proc`, which
    stops a detached `sase gate answer` proc on purpose.
  - The follow-up runner has its own key and session (`agent/launch_spawn.py`) but stays
    ppid-parented to the decision run. It is therefore reachable as a weak descendant
    until `list_running_agents` lists it.
- **Immediate signal.** `request_user_kill(wait=False)` → `_signal_immediately`
  (`agent/_user_kill_request.py`) does `killpg(pid)` after an identity check.
  `process_identity_matches(pid, None)` is true, so a row with no artifacts dir is
  signalled unconditionally.
- **CLI.** `agent/running.py` `kill_located_agent` has no gate branch.
  - For a non-home agent it takes the pid from the RUNNING claim whose
    `artifacts_timestamp` matches. For a gate member, that is the `ace-gate` claim: the
    creator pid while pending, the decision run while settling.
  - So `sase agent kill <session>--gate` on a pending gate signals the creator, and with
    the inherited key it sweeps the creator's processes.
- **Live `ace-gate` claim → hidden killable row.**
  - `ace/tui/models/_loaders/_running_loaders.py` `resolve_running_field_claims` skips a
    _dead_ `ace-gate` claim ("the gate-turn member renders from its own artifact
    record"), but turns a _live_ one into an ordinary RUNNING row with:
    - `status="STARTING"`
    - `cl_name` = the creator's cl_name
    - `pid` = the holder (the decision run)
    - `raw_suffix` = the gate timestamp
  - `get_artifacts_dir` maps that row to a nonexistent `ace-gate/<ts>` dir, so it gets
    no gate fields and no `process_identity`. `_dedup.py` does not merge it into the
    gate member row.
  - STARTING rows are hidden from panels but stay in `_agents`, so the `_agents`-wide
    paths include them: kill-all, and group kills built from `_agents`.
- **TUI bulk paths.**
  - `_kill_all_actions.py` `_kill_and_dismiss_agents_from` has no gate check:
    `killable = [a for a in others if a.pid is not None and a.status not in DISMISSABLE_STATUSES]`.
  - The bulk modal (`_marking_kill.py`, around `partition_named_procs` and
    `gate_is_waiting`) routes every non-terminal gate, settling ones included, to
    `gate_cancels`. `cancel_gate_turn` (`gate_turn/cancel.py`) returns the record
    unchanged while an accepted decision executes. `_execute_member_stop_intents` then
    raises `MemberStopError` before `terminate_agents` in `_kill_transactions.py`
    `persist_bulk_kill_transaction`, so the rest of the batch skips durable termination
    after the TUI's immediate SIGTERM already went out.
  - The folded session root copies `gate_state`/`gate_execution_active` from its gate
    member (`ace/tui/models/_agent_status_apply.py`) but not the role or `gate_id`, so
    `is_gate` is false. Its focused kill plans against the root's own (creator) pid and
    scratch key.
  - The focused guard (`_kill_action_flow.py`,
    `agent.gate_state == "settling" or agent.gate_execution_active` → warn) is correct
    and stays.
  - Named-proc exclusion lives in the TUI (`_named_proc_dismiss.py`
    `partition_named_procs`, `_kill_cleanup_panel.py`, `_kill_cleanup_selection.py`),
    not in the planner.
- **Gate cancel never signals.** `gate_turn/cancel.py` → `executor_cancellation.py`
  writes `cancellation.json` and refuses once an accepted receipt exists. It is the
  pending-gate stop path, and it must keep working.

## Rules every phase follows

These are the parent epic's rules, restated:

- **Fence:** sase and sase-core only.
- **Reproduce first.** Write the failing test before the fix, and record in a phase note
  that it failed before the fix and passes after.
- **Verify through `sase tool run`.** Run `just check` through `sase tool run`. Run
  `just check-full` only when explicitly told to.
- **No global installs.** Never run `just install`, `just install-dev`, or
  `sase update`.
- **Never kill an agent row.** Tests spawn their own throwaway processes (`sleep`, small
  Python children) under `tmp_path` homes and fixture stores. Never signal a real agent,
  proc, or gate on the host.
- **No SASE memory edits.** Record `PROPOSED FOLLOW-UP: [memory] <note> · <correction>`
  on your own phase bead instead.
- **Leave the dev bead store alone.** Run no `sase bead` command that names `dev-N`
  until `tailnet-34.2` is closed.
- **Involve Bryan only through gates.** Never use `/sase_questions`.
- **Public by default.** Use fixture data only.
- **Docs.** Read the `docs_writing.md` memory before any `docs/` edit, and update the
  pages your change makes stale in the same phase.
- **Discovered work.** Record it as `PROPOSED FOLLOW-UP:` notes on your own phase bead.
  Do not create beads.

## Phase process-guard: gate-owned processes are immune to non-gate kills

**Goal:** whatever row a kill starts from, the signalling layer refuses to touch a
gate's decision run, its option command, or anything below them, unless the kill
explicitly targets that gate member.

1. **Reproduce** with real fixture processes. Extend `tests/test_agent_user_kill.py` and
   `tests/test_kill_durable_termination.py`, or add a `tests/gate_turn/` module.
   - **Process tree.** A "creator" root process carries `SASE_LAUNCH_SCRATCH_KEY=<k>`. A
     separate "decision run" process, started with `start_new_session=True`, also
     carries `<k>` and runs a child "option command" (`sleep 120`) plus a parented child
     standing in for the follow-up runner (its own session and key). Show that
     `terminate_agent_processes(creator_pid, artifacts_dir=<creator>)` kills all three
     today.
   - **Gate-dir sweep.** A gate member created by `create_agent_session_turn_member`
     whose base meta has `launch_scratch_key=<k>` records `<k>`. Terminating with the
     gate's artifacts dir sweeps the creator's processes.
   - **CLI.** `kill_named_agent("<session>--gate")` on a pending gate with a live
     creator-pid `ace-gate` claim signals the creator. Use the
     `tests/test_kill_named_agent_*.py` fixtures.
2. **Stop inheriting the creator's identity.**
   - A gate member's `agent_meta.json` no longer carries the creator's
     `launch_scratch_key`. Drop it for `agent_session_role == "gate"` in the turn-member
     path. Monitors are out of scope; if the same inheritance bites them, record a
     follow-up.
   - Termination ignores a `launch_scratch_key` recorded on a gate member, because
     in-flight legacy gate metas still hold the creator's.
3. **Mark gate-owned processes.**
   - Add one env contract constant in `env_contracts.py`, for example
     `SASE_GATE_RUN_ID=<gate_id>`.
   - Set it, and remove any inherited `SASE_LAUNCH_SCRATCH_KEY`, on:
     - every decision-run launch env that SASE spawns: the detached `sase gate answer`
       proc, the TUI's `sase gate answer --no-detach` proc submissions, and the
       handoff-reconcile auto-resume proc
     - the option command env in `command_runner.py` whenever the execution is
       turn-backed
   - Strip the marker in the agent-launch env hygiene (`agent/env_hygiene.py` and
     `launch_spawn.py`), so a follow-up agent or any `sase run` launch is never itself
     marked gate-owned.
   - Record a durable decision-run identity on the gate meta that `on_process_state`
     never overwrites (for example `gate_decision_pid` and `gate_decision_identity`). A
     reader then knows the decision run even after the option command's pid replaced
     `pid`.
4. **Guard the signalling layer.** Use one predicate, for example
   `sase.agent.gate_kill_guard`, consulted by both `_signal_immediately` /
   `request_user_kill` and `_TreeTermination` / `terminate_agent_processes`. A live
   process is gate-owned when either holds:
   - its start environ carries the gate marker
   - it is the live holder pid of an `ace-gate` RUNNING claim that is not the gate's
     recorded creator pid, or a gate meta's recorded decision identity that still
     verifies

   Its ppid descendants inherit that protection. That covers the option command's
   children and a follow-up still parented to its decision run.
   - Gate-owned pids join the shielded set for strong members too, not only the weak
     step, so group signalling is suppressed when one shares the root's group. They are
     never bound to a `kill_proc` supervisor stop.
   - If the root pid itself is gate-owned and the kill's target is not that gate, refuse
     with a distinct result status (for example `gate_protected`) and signal nothing.
     The CLI and the TUI completion must report it as a skip, not as a failure.
   - **Exemption:** when the kill's target artifacts dir is a gate member and the marker
     or recorded decision identity matches that gate, the guard does not apply. That is
     the explicit gate kill.
   - Read `/proc/<pid>/environ` once per process, as the scratch-key match already does.
     Fail closed toward _not signalling_ a process whose environ is unreadable only when
     it is also a recorded decision identity.

5. **CLI gate-member kill** (`agent/running.py` `kill_located_agent`). For a gate
   member:
   - Never take the pid from the `ace-gate` claim's creator pid.
   - A pending gate (no live decision) goes through `cancel_gate_turn`, the same
     function the TUI uses, with the outcome echoed.
   - A live decision is terminated only through the gate's own recorded decision
     identity, under the exemption above.
   - Add a Python regression test that `sase agent kill <session>` never resolves to a
     live gate member (`tests/test_agent_names_indexed_lookup.py`).
6. **Tests.**
   - The reproductions above now pass.
   - The creator kill leaves the decision run, option command, and parented follow-up
     alive, through both `request_user_kill(wait=False)` and `wait=True`.
   - A row whose pid is a gate holder returns `gate_protected`.
   - The explicit gate-member kill terminates the decision-run tree and nothing of the
     creator's.
   - The follow-up agent's own explicit kill still works, because the marker was
     stripped.
   - A pending-gate CLI kill cancels the gate and signals nothing.
   - The sweep for an unrelated agent is unchanged (existing kill-tree tests stay
     green).
7. **Docs.** Update `docs/reference/cli/agent.md` (`agent kill` on gate members, and
   gate-owned processes being skipped), plus the decision-run section of
   `docs/reference/automation/notification-gates.md`.

**Exit:** with a live fixture decision run carrying the creator's original scratch key,
every termination rooted at the creator leaves the decision run, option command, and
parented follow-up running. The explicit gate kill still stops them.

## Phase row-guard: TUI kill selection never targets a live gate decision

**Goal:** no TUI selection hands the kill machinery a row whose pid belongs to a gate
decision. A settling gate inside a bulk selection is skipped cleanly instead of aborting
the batch.

1. **Reproduce.** Extend `tests/ace/tui/test_agent_member_scope_kill.py`. Its `_gate()`
   fixture needs a `pid`, and settling and `gate_execution_active` variants. Show:
   - **Kill-all** over `[creator, settling gate, claim-derived STARTING row]` signals
     the holder pid (`tests/test_agent_kill_phase2_kill_all.py`).
   - **Clan, group, panel, and marked kills** with a settling gate route it to
     `gate_cancels`, and the durable transaction raises `MemberStopError` before
     `terminate_agents`.
   - **Loader.** A live `ace-gate` claim produces a STARTING row with the creator's
     cl_name and the holder pid (`tests/test_agent_loader_running_field.py`).
2. **Loader.** A live `ace-gate` claim contributes no row, as a dead one already
   doesn't; the gate member renders from its own artifact record. Confirm that nothing
   reads that row first: `gate_execution_active` comes from `_meta_enrichment_gate.py`,
   not claims. Also check workspace-occupancy displays and the
   `_loading_compute_merge.py` claim provenance. If something does depend on the row,
   keep it, but give it the gate identity and exclude it from every kill selection
   instead.
3. **One predicate.** Add `gate_decision_is_live(agent)` next to `gate_is_waiting`:
   `is_gate and (gate_state == "settling" or gate_execution_active)`, the same test the
   focused guard uses. Make the focused guard call it, with unchanged behavior and
   message.
4. **Bulk exclusion, the way active named procs are excluded.**
   - Partition live-decision gates out of every bulk selection:
     - the bulk modal (`_marking_kill.py`), which covers marked, group, clan, and panel
     - kill-panel and kill-all (`_kill_all_actions.py`)
     - planner-backed candidate collection (`_kill_cleanup_panel.py`
       `_agent_cleanup_targets_from_candidates`, `_kill_cleanup_selection.py`)
     - the kill-and-edit / last-launch bulk path (`_kill_last_launch.py`)
   - They are neither cancelled nor killed nor dismissed nor resurfaced as errors, and
     the confirm modal says so in one line (for example "Skipping 1 gate with a running
     decision").
   - Pending gates keep going to `gate_cancels`, and terminal gates keep their dismiss
     behavior.
   - A selection that contains only live-decision gates notifies a warning and pushes no
     modal.
5. **Folded session root.** A focused kill on a folded session root whose newest member
   is a live-decision gate never expands to the gate member and never passes the gate's
   pid. Assert this explicitly. The root's own kill is legitimate, and phase
   `process-guard` protects the decision run below it.
6. **Tests.**
   - Every reproduction now passes.
   - Pending-gate cancel still works on the focused, clan, and marked paths
     (`test_focused_x_on_pending_gate_removes_row_in_one_step` and the clan test stay
     green).
   - The settling focused guard is unchanged
     (`test_focused_x_on_settling_gate_keeps_warning`).
   - A batch mixing a settling gate with ordinary killable rows terminates the ordinary
     rows durably and leaves the gate untouched.
   - Kill-all never includes a row derived from an `ace-gate` claim.
7. **Docs.** Update the kill section of `docs/reference/tui/agents-tab.md`: bulk kills
   skip gates with a running decision, and a focused kill of such a gate warns.

**Exit:** with a settling gate present, every TUI kill path (focused, panel, group,
clan, marked, tribe, custom, kill-all) neither signals its pid nor fails the batch.

## Phase exit-proof: end-to-end proof, docs sweep, and DEV-CLOSE for dev-f

**Goal:** prove the parent phase's exit with real processes and close out dev-f.

1. **One integration test module**, for example
   `tests/gate_turn/test_kill_guard_exit.py`.
   - **Fixture:**
     - a fixture project and an agent session whose creator turn staged a gate
     - the gate answered, with a real decision-run process started through the same
       launch-env helper the production detached path uses (marker set, creator key
       scrubbed)
     - an option command `sleep 120`, and a parented stand-in follow-up
   - **Kill the creator by every path**, asserting after each that all three processes
     survive:
     - `kill_named_agent` by agent name and by session name
     - the durable cleanup payloads the TUI builds for the focused, marked, group, clan,
       panel, and kill-all paths, through `apply_cleanup_payload_for_result`, with the
       TUI immediate signal included
   - **Then the gate's own paths:**
     - a pending sibling gate cancels through `cancel_gate_turn`
     - the explicit gate-member kill stops the decision run
   - Clean up every spawned process in a fixture finalizer.
2. **Docs sweep.** Make sure the pages the two earlier phases touched agree with each
   other, and with `docs/reference/agents/agent-sessions.md` wherever it describes
   killing a session with a gate member.
3. **Close dev-f.**
   - Read the `sase-1yx.2.1.3` notes (dev-f half b evidence:
     `tests/gate_turn/test_failed_branch.py` and the conformance test), and this epic's
     phase notes.
   - Record
     `DEV-CLOSE: dev-f · <half a evidence: test names and the check run id> · <half b evidence>`
     as a note on `sase-1yx.2`.
4. **Follow-ups.** Record these on your own phase bead, unless an earlier phase already
   resolved one:
   - `PROPOSED FOLLOW-UP: gate cancel never interrupts an executing decision — the log.py docstring says sase gate can interrupt a runaway command, but cancel refuses once accepted`
   - `PROPOSED FOLLOW-UP: move bulk-cleanup gate and named-proc exclusion into the sase-core cleanup planner wire (rust-core-required litmus)`
   - `PROPOSED FOLLOW-UP: monitor members inherit the creator launch_scratch_key`, if
     phase `process-guard` confirmed it

**Exit:** with the decision run live, killing the creator by every path leaves the
decision run, its option command, and its follow-up running, and `DEV-CLOSE: dev-f` is
recorded on `sase-1yx.2`.
