---
tier: epic
title:
  Finish escalation floors - exactly-once boundaries, truthful outcomes, and working
  strand recovery
goal: "Every withheld question or plan boundary from epic sase-1x4 reaches the human
  exactly once as an actionable gate when its escalation fails, stops, or is never
  adopted. Strand escalations launched by the chop or the stranded-resolve modal are
  tracked by their real successor and recorded truthfully. Incident outcomes (resolved,
  forwarded, failed, cancelled) mean what the outcomes report claims.

  "
parent_bead: sase-1x4
decisions:
  memory_decision_metadata:
    ask:
      Add the missing accepted-status metadata to the escalation-floors decision record?
    memory:
      - decisions:escalation-floors
    default: false
    answer: false
phases:
  - id: boundary-publisher
    title: Shared exactly-once withheld-boundary publisher
    depends_on: []
    size: medium
    description:
      "boundary-publisher: one non-TUI publisher that turns a failed, stopped, or
      never-adopted escalation back into the original actionable question or plan gate
      exactly once, used by the adoption fallback, Ask now, and the chop; replay-safe
      fallback and voluntary payload routing."
  - id: outcome-recording
    title: Truthful incident outcomes and complete adoption delivery
    depends_on:
      - boundary-publisher
    size: medium
    description:
      "outcome-recording: resolve only through lineage, forward only after a
      human-facing handoff is written, persist lineage on detached delivery, keep pipe
      depth on reserved replays, never fall back after a successor launched, and record
      the decision that actually applied on gate records."
  - id: incident-reconciliation
    title:
      Chop reconciliation of reserved, lost, and chained question and plan incidents
    depends_on:
      - boundary-publisher
    size: medium
    description:
      "incident-reconciliation: the escalation chop settles never-adopted reserved
      incidents, lost successors, and crashes further down a successor chain, counts
      outcomes apart from chop errors, and reconciles fairly with a cursor."
  - id: strand-recovery-fixes
    title: Working strand escalation identity, failure handling, and re-strand semantics
    depends_on:
      - incident-reconciliation
    size: medium
    description:
      "strand-recovery-fixes: give strand successors a discoverable identity, reuse the
      stranded continue prompt, fail manual launches cleanly, resolve or forward strand
      incidents from bead state, and make episode reservation atomic."
  - id: surfaces-and-records
    title: Agents tab chip and ledger reads, voluntary routes, esc suffix, and records
    depends_on:
      - outcome-recording
      - strand-recovery-fixes
    size: medium
    description:
      "surfaces-and-records: show the escalation chip on the compact load path, read the
      ledger without a per-load lock, surface voluntary incidents, register the --esc
      suffix in sase-core and the TUI, list sase_escalate in the helper template, and
      update docs."
proposed_by: bbugyi200.athena.sase-1x4.land
proposed_with: claude/opus
decided_by: auto
create_time: 2026-12-12 03:52:17
status: wip
---

- **PROMPT:**
  [prompts/202612/escalation_floors_landing_fixes.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/escalation_floors_landing_fixes.md)
- **PARENT:**
  [202612/escalation_floors.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors.md)

# Plan: Finish escalation floors (landing fixes for sase-1x4)

Epic `sase-1x4` ("Escalation floors for questions, plan proposals, and stranded work",
plan `plan:202612/escalation_floors.md`) landed all ten phases. Its land agent then
reviewed the code against that plan and found defects that lose, duplicate, or misrecord
human boundaries. This child epic fixes them. Its `parent_bead` link hands the landing
back to the `sase-1x4` land agent afterward. Do **not** close `sase-1x4`, and do not
edit its plan file.

Read the parent plan before starting any phase:
`sase artifact read plan:202612/escalation_floors.md "<why>"`. Its reviewer decisions
still hold: `pinned_exemption = yes`, `cross_provider = floor_alias_fallback`, and
`epic_plan_floor = large`.

Governing decisions: `decisions:escalation-floors`,
`decisions:handoffs-end-through-host-completion`, `decisions:gates-never-block`,
`decisions:rust-core-required`, `decisions:helpers-return-roots-declare`, and
`decisions:check-full-is-explicit`. The successor is still an ordinary staged handoff,
and policy stays in sase-core.

## Terms

- **incident**: an escalation ledger entry. The ledger is
  `src/sase/agent/escalation_ledger.py`; its transitions come from sase-core
  `escalation_incident`.
- **withheld boundary**: the original questions JSON or plan draft that an incident
  holds back from the human.
- **publish**: make that boundary visible to the human.

## Phase boundary-publisher — Shared exactly-once withheld-boundary publisher

**Problem.** Three code paths publish a withheld boundary, and they disagree:

1. **Adoption fallback.** In `src/sase/agent/escalation_adopt.py`,
   `adopt_escalation_questions_fallback` and `adopt_escalation_plan_fallback` call
   `handle_staged_questions_marker` / `handle_staged_plan_marker` without the frozen
   approval context that normal adoption passes. Its tests mock both handlers.
2. **TUI "Ask now".** `_publish_withheld_gate` in
   `src/sase/ace/tui/actions/agents/_escalation_actions.py` builds gates by hand:
   - it passes `base_prompt=""`, `prior_rounds=[]`, and the predecessor's agent
     directory as `parent_artifacts_dir`, which is meant to be the previous question
     round's gate directory;
   - it records no asker rank;
   - it publishes the plan draft without archiving it.
3. **Chop.** `_publish_boundary` in `src/sase/scripts/sase_chop_escalation_chop.py` only
   writes an inbox `Notification`:
   - it lists question text with no options;
   - it ignores `payload["plan_draft"]`;
   - it reads only `questions_json`, while voluntary incidents store `questions`.

   So after a question or plan successor crashes or is stopped, nothing lets the human
   answer the question or approve the plan.

None of the first two calls `mark_boundary_published`. The chop's always-on pass
therefore publishes a second boundary for every `failed` or `cancelled` incident.

**Work.**

1. Add the non-TUI module `src/sase/agent/escalation_publish.py` with
   `publish_withheld_boundary(incident, *, headline, now)`. It handles each incident
   kind:
   - **`question`, or `voluntary` carrying questions:** publish the original question
     gate the way real questions adoption builds it
     (`src/sase/axe/run_agent_exec_questions.py`):
     - full options and copy metadata;
     - the predecessor's session;
     - correct parent-round semantics;
     - asker rank;
     - the headline (`escalation failed: <reason>` or `escalation stopped`) in the same
       payload field the fail-open banner reads, so the gate card shows it.
   - **`tale_plan` / `epic_plan`, or `voluntary` carrying a plan:** archive the carried
     draft exactly as `_archive_fallback_plan_draft` does (move that helper into the new
     module), then publish the plan approval gate with its tier turn block and the
     headline.
   - **`strand`:** keep the inbox notification. Its human path is the stranded alert,
     which `wait_checks` restores.
   - **`voluntary` with no payload:** an inbox notification that states the reason.
2. **Exactly once.** Across the adoption fallback, Ask now, the chop, and any replay, at
   most one human-visible boundary may exist per incident, and a crash part-way through
   must not lose it. Recommended shape:
   - record a `publishing` claim and a deterministic gate identity (for example, a uuid5
     of the incident id) under the ledger lock;
   - create the gate idempotently by that identity, checking for an existing gate first
     if the gate store is not idempotent;
   - then mark it published.

   Keep `published_boundaries` readable for incidents already in it.

3. Route all three paths through the new publisher:
   - delete Ask now's `_publish_questions` / `_publish_plan`;
   - when the adoption fallback has the frozen approval context that normal adoption
     uses, pass it through.
4. **Fallback replay safety.**
   - Write the fallback intent before publishing. It holds the incident id, the
     deterministic gate identity, and the archived plan path when there is one.
   - A replay reads that intent; it does not re-read a draft that `move_plan_to_sase`
     already moved.
   - A question replay reuses the deterministic session or gate identity, so it never
     creates a second question gate.
5. **Voluntary routing.** `PLAN_ESCALATION_TRIGGERS` (`escalation_adopt.py`, and the
   check in `run_agent_exec_staged_adopters.py` `_escalation_fallback`) sends every
   `voluntary` incident to the questions fallback. That fallback raises
   `StagedHandoffError` when there are no questions, which leaves the incident
   `reserved`. Choose the path by payload instead:
   - plan → plan fallback;
   - questions → questions fallback;
   - no payload → fail the incident and publish a notification.
6. **Tests.**
   - End to end through the real `handle_staged_questions_marker` /
     `handle_staged_plan_marker` under a temporary `SASE_HOME`, not mocks.
   - Exactly one boundary for fallback followed by a chop pass, and for Ask now followed
     by a chop pass.
   - A crash between claim and publish, then a replay, for both questions and plans.
   - Voluntary `-p` fallback and voluntary empty-payload fallback.
   - Chop publication of a failed question incident produces an answerable gate.

## Phase outcome-recording — Truthful incident outcomes and complete adoption delivery

1. **No premature `resolved`.** `maybe_resolve_escalation_incident`
   (`src/sase/agent/escalation_stage.py`) falls back to
   `launched_incident_for_session(session_id)` when the finishing agent has no lineage.
   That lets any other member of the session resolve the incident, after which the real
   successor's later `-F` forward is skipped. Remove the fallback: only an agent whose
   `escalation_lineage` names the incident resolves it. Skip `strand` incidents here;
   phase `strand-recovery-fixes` owns them.
2. **Detached delivery carries lineage.** Only inline adoption
   (`run_agent_exec_pipe_handoff.py`, `persist_pipe_escalation_launch`) writes the
   successor's `escalation_lineage` and moves the incident to `launched`. Do the same in
   the detached recovery path (`deliver_staged_successor_detached` and
   `complete_pending_delivery` in `run_agent_exec_staged_recovery_deliver.py` and
   `run_agent_successor.py`), idempotently.
3. **Reserved-incident replay.** `_reuse_reserved_pipe` and `_reuse_reserved_plan_pipe`
   (`escalation_stage.py`) run before the floor policy and hardcode `pipe_depth=0`.
   - Store the original pipe depth on the incident payload at reserve time and reuse it.
   - Never stage another escalation from a lineage-bearing agent, or from an agent at or
     above the floor, through the reuse path.
4. **Forward only what reaches a human.** `_forward_lineage_plan` runs inside
   `stage_plan_handoff`. That is before `%auto` is evaluated in
   `src/sase/main/plan_propose_handler.py`, and before the staged record is written.
   - Move the plan forward transition to after `_write_staged_handoff` succeeds.
   - Skip it when `%auto` covers the tier: auto-approval is not human-facing, so the
     lineage chain later resolves.
   - Apply the same post-write ordering to `sase questions` forwarding.
5. **No fallback after launch.** `_adopt_pipe` (`run_agent_exec_staged_adopters.py`)
   catches every exception and falls back. Fall back only when no successor was
   launched. If `continue_as_successor` already launched, record the launch and leave
   later failure to the chop. Also make sure a prepared successor identity left behind
   by a launch-error fallback cannot be delivered later by staged reconciliation (check
   `adopted_stage_needs_delivery`). Verify both behaviours with tests.
6. **Asker rank shows the decision that applied.** `asker_rank_fields` re-gathers facts
   with `incidents_used=0` and trigger `question`, so a "budget spent" fail-open gate
   carries a digest that says the budget was unused. Thread the trigger, budget used,
   pipe depth, and policy digest that actually applied into question and plan gate
   records on every path: at-floor, fail-open, fallback, and forward.
7. **Tests.**
   - A non-lineage session member never resolves the incident.
   - Detached delivery writes lineage and launches the incident.
   - A replay keeps its pipe depth.
   - A `%auto`-approved re-proposal is not forwarded and later resolves.
   - A failed handoff write leaves the incident unforwarded.
   - A post-launch error does not publish a gate.
   - The asker digest matches the decision.

## Phase incident-reconciliation — Chop reconciliation of reserved, lost, and chained question and plan incidents

All changes are in `src/sase/scripts/sase_chop_escalation_chop.py` and its state module
`_escalation_chop_state.py`, unless noted. Publication goes through the
`boundary-publisher` module.

1. **Reserved question and plan incidents.** `_reconcile_one` returns early for every
   reserved incident whose trigger is not `strand`. Today such an incident stays
   reserved forever, keeps spending the session budget, and its boundary is lost. That
   happens after a user kill discards the staged pipe (`run_agent_exec.py`), after a TUI
   Stop, or when `write_staged_handoff` fails after the reservation.
   - Act only after the settle grace, and only when all of these hold: the predecessor's
     turn has ended, no staged record still carries this incident id, and no successor
     exists.
   - Then cancel the incident if the record was discarded, or fail it with
     `escalation never adopted`, and publish.
   - Store the predecessor artifacts dir on the incident at reserve time if it is not
     there already.
2. **TUI Stop on a reserved incident.** `stop_escalation` / `_abort_reserved` in
   `_escalation_actions.py` discard the staged pipe but leave the incident reserved.
   - Cancel the incident there too, so the chop publishes `escalation stopped`.
   - Keep the panel text in `_escalation_panel.py` truthful.
   - Update the test that asserts the old behaviour
     (`tests/ace/tui/test_agent_escalation_actions.py`).
3. **Lost successors.** `find_named_agent(..., include_dead=True)` returns a dead,
   not-done record (`is_done=False`), so the chop's `if not successor.is_done` waits
   forever. Treat a successor whose process is gone past the grace, with no `done.json`,
   as `lost`: fail the incident and publish. Fix the test that mocks
   `is_done=True, outcome="lost"`, a state that never occurs.
4. **Chains.** When the first `--esc` successor handed off (pipe, monitor, or gate),
   follow the lineage-bearing chain to its newest member and reconcile on that member's
   state. A crash further down the chain must not leave the incident `launched` forever.
5. **Counting.** A reconciled successor failure or cancellation is an outcome, not a
   chop error. Keep `status = "check_error"` for reconciliation exceptions only.
6. **Fairness.** Filter out terminal incidents before any proc or agent lookup:
   `resolved`, `forwarded`, `fail_open`, and `failed`/`cancelled` incidents already
   published. Persist a reconciliation cursor so the 30 s pass deadline cannot starve
   newer incidents as the ledger grows.
7. **Tests**, at chop level: reserved never-adopted (cancel and fail variants),
   Stop-on-reserved, a lost successor, a crash further down a chain, failure counting,
   and cursor progress.

## Phase strand-recovery-fixes — Working strand escalation identity, failure handling, and re-strand semantics

1. **Successor identity (blocking defect).** `launch_strand_escalation`
   (`src/sase/agent/strand_escalation_launch.py`) puts
   `SASE_AGENT_PLANNED_NAME=escalation-<incident_id>` in the proc env. The spawn path
   removes every `SASE_AGENT_*` variable (`scrub_agent_identity_env`,
   `src/sase/agent/launch_spawn.py`). The prompt's `%id(bead=<leaf>)` then
   auto-allocates a name, so the chop's `find_named_agent("escalation-<id>")` never
   finds the successor. As a result, every chop-launched and every manual-Escalate
   successor is marked `failed: successor disappeared` about two minutes after launch.
   - Make the real name deterministic, for example with
     `%id(escalation-<incident_id>, bead=<leaf>)`; first verify that `%id` accepts an
     explicit id together with `bead=`.
   - Or have the runner bootstrap record the real name on the incident. That is
     `src/sase/axe/run_agent_runner_bootstrap.py`, where it consumes
     `SASE_ESCALATION_LINEAGE_JSON`.
   - Test with real prompt parsing and identity resolution, not mocks.
2. **Prompt.** The parent plan required reusing `stranded_continue_prompt`
   (`src/sase/ace/tui/models/stranded_resolve.py`) with the concrete floor model and
   verified workspace custody. `_build_strand_escalation_prompt` hand-builds a prompt
   with no VCS/workspace tag. Reuse the continue prompt, or factor out its shared
   pieces, so the successor starts where the TUI's Continue would.
3. **Manual launch failure.** When submission raises, `execute_manual_strand_escalation`
   (`src/sase/agent/strand_escalation_manual.py`) leaves the incident `reserved`, and
   the chop's reconciliation later resubmits it even with `strand_chop_enabled: false`.
   - Fail the incident on submission failure, which restores the stranded alert.
   - In the chop, when the strand chop is disabled, fail a reserved strand incident that
     has no proc instead of submitting it.
4. **Strand outcomes from bead state.** At finalize a strand incident is moved to
   `resolved` even when the bead stays open, so `_forward_restranded`, which requires
   `launched`, never fires. Once `outcome-recording` skips strand incidents at finalize,
   decide the outcome in the chop instead:
   - a launched strand incident whose successor finished becomes `resolved` once the
     leaf is closed or no longer stranded;
   - if the same leaf strands again after the successor's turn, it becomes
     `forwarded(stranded)`.

   The modal's "already escalated to `<rung>`" note stays.

5. **Atomic reservation.** The episode check is not atomic with the reservation:
   - the chop checks against a ledger snapshot taken at pass start;
   - the modal checks in `strand_escalation_manual.py` before it reserves;
   - neither the Rust `reserve` nor `apply_incident_event` re-checks under the lock.

   Make the reserve path in `apply_incident_event` re-check the episode against the
   freshly read ledger, under the lock, through the core budget function. The re-check
   covers session-keyed question and plan episodes too.

6. **Chop tests the parent plan asked for and that are missing:**
   - arming the cutoff without a launch;
   - one submission per pass;
   - a replay that never double-launches;
   - a disabled chop that submits nothing but still reconciles;
   - discovering the real-name successor;
   - forwarding a re-strand;
   - concurrent reservation by the chop and the modal.

## Phase surfaces-and-records — Agents tab chip and ledger reads, voluntary routes, esc suffix, and records

1. **Chip on the compact path.** Only filesystem enrichment copies `escalation_lineage`
   onto rows (`_meta_enrichment_filesystem_impl.py`). The default compact loader
   (`load_compact_agents_from_all_sources`, used by `_agent_loader_tiered.py`) never
   sets it, so finished and strand successors lose the `⇧ ESCALATED → <rung>` chip.
   - Carry lineage through compact enrichment from already-loaded metadata, with no new
     hot-path disk I/O.
   - If the compact rows come from the sase-core agent scan, add the field to the scan
     wire in sase-core (see "Rust Core Backend Boundary").
2. **Ledger reads.** `list_active_boundary_incidents` takes `file_lock` with no timeout
   and parses the whole ledger on every full, tiered, and delta load. Writes use
   `atomic_write_json`, so read without the lock through a cache keyed on mtime and
   size. A ledger writer that hangs must never stall the Agents loader.
3. **Voluntary incidents in the TUI.** `_BOUNDARY_TRIGGERS` in `escalation_ledger.py`
   leaves out `voluntary`, so voluntary escalations get no panel and no Stop or Ask now.
   Include them, presenting a questions payload, a plan payload, or no payload.
4. **The `--esc` suffix everywhere `--mon` and `--gate` are canonical:**
   - sase-core `PLAN_CHAIN_SUFFIXES` in
     `crates/sase_core/src/agent_scan/index/lookup_identity.rs` (open with
     `sase repo open sase-core`, and follow its `AGENTS.md`);
   - the two `{"code", "plan", "mon", "gate"}` sets in
     `src/sase/ace/tui/models/agent_live_query.py`.

   Land the core change, then move `sase-core-revision.txt` past it per
   `docs/rust_backend.md`.

5. **Helper template.** Add `sase_escalate` to the root-only skill list in
   `src/sase/llm_provider/templates/claude_helper_instructions.md`. The guard already
   denies it.
6. **Docs.** Update `docs/reference/agents/escalation-outcomes.md` and the affected
   CLI/agents docs for the semantics this epic changed:
   - boundaries republished as real gates;
   - reserved and lost reconciliation;
   - strand `resolved` / `forwarded(stranded)` read from bead state;
   - voluntary routes.

   Follow `docs_writing.md`.

7. Memory, below.

## Memory

> [!decision] memory_decision_metadata In `surfaces-and-records`, add
> `metadata: {status: accepted, decided: 2026-12-12}` to
> `sase/memory/decisions/escalation-floors.md` through `/sase_memory_write`, then run
> `sase memory init`. Change nothing else in the record.

## Out of scope

- The Claude helper guard's wrapper-prefix bypass (`timeout`/`env`/`nice`/`bash -c`)
  predates this work and is tracked as `sase-1x5`.
- The GC flakes `sase-1v2` and `sase-1vx` are tracked separately.
- The parent plan's follow-ups stay deferred: a completion-time strand intercept,
  crash-type strand recovery, a `human_only` fast path, and mobile/Telegram rendering.

## Verification

Each phase runs `just check` through `sase tool run check` in every repo it changes
(`decisions:check-full-is-explicit`). Its tests must exercise the real ledger and the
real sase-core binding wherever the defect lived in the integration; the original mocked
tests are what let these defects through. Any phase that consumes a newer sase-core
binding moves `sase-core-revision.txt` past that commit.
