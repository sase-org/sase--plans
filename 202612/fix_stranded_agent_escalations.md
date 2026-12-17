---
tier: tale
title: Fix stranded agent escalations
goal:
  Stranded-work escalations and TUI Continue launches claim in-progress beads cleanly
  and execute.
size: medium
decisions:
  placement:
    ask:
      Should stranded escalations attach to the stranded bead's agent session when
      available?
    choices:
      session:
        Attach as <session>--esc_<short> in the bead's session, clan, and tab; fall back
        if unattachable
      standalone:
        Launch a separate escalation-<id> fork using ledger-verified bead takeover and
        the prior tab
    default: session
    why: Keeps epic phase recoveries in their clan/tab and avoids bead-assignee churn.
    answer: session
proposed_by: bbugyi200.athena.1nu
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-17 13:00:50
status: wip
---

# Fix Stranded Agent Escalations

## Problem

Stranded-work escalations fail immediately before invoking the model whenever the
stranded bead is `in_progress` — which is the common case for stranded epic phases, epic
land beads, and task beads.

Observed production failure on an escalated epic phase (`bob-cli-109.6.1.3`):

```text
RuntimeError: Failed to claim bead 'bob-cli-109.6.1.3' for agent 'escalation-8496cbbc-f125-4ba4-8fe6-0f4a8420ee84': bead 'bob-cli-109.6.1.3' is already in_progress and assigned to 'bob-cli-109.6.1.3'
```

### Root Cause

1. **Unconditional cross-agent rejection at launch promotion**:
   - `src/sase/agent/strand_escalation_launch.py` launches stranded-work recoveries with
     `%id(escalation-<incident_id>, bead=<leaf_id>)` (no force-reuse `!` marker).
   - At post-admission launch promotion
     (`src/sase/axe/run_agent_runner_launch.py:_promote_bead_claim` →
     `src/sase/axe/run_agent_runner_bead.py:claim_bead_for_agent_launch`), the guard
     `issue_is_in_progress_for_another_agent(current_issue, agent_name=agent_name)`
     rejects any launch whose `agent_name` differs from `current_issue.assignee` unless
     a TUI force-reuse replacement marker matched the exact prior owner.
   - Because stranded beads remain `status=in_progress` with `assignee=<session_root>`,
     100% of automatic chop escalations and manual TUI `Escalate` launches on
     `in_progress` beads crash at `_promote_bead_claim`.
2. **Same failure in TUI Stranded Resolve → Continue**:
   - `src/sase/ace/tui/actions/_stranded_resolve_actions.py:_continue_stranded_leaf`
     calls `stranded_continue_prompt(...)`, emitting
     `%id(bead=<leaf_id>) #fork:<last_turn>`. That prompt auto-names the new agent to
     `<last_turn>.f0`, which differs from `bead.assignee` and hits the exact same
     `RuntimeError` in `claim_bead_for_agent_launch`.
3. **Orphaned presentation and session detachment**:
   - Launching standalone `escalation-<incident_id>` without session attachment detaches
     the recovery from the stranded bead's agent session, clan (e.g. `bob-cli-109.6.1`),
     and tab (`@epic`), leaving the escalation card in `@default` while the stranded
     phase stays frozen under `@epic`.
4. **Latent pinned-workspace fallback gaps** (relevant when attaching to a dead parent's
   session):
   - `src/sase/agent/launch_executor_workspace.py:is_pinned_workspace_fallback_requested(env)`
     ignores `os.environ` whenever `env` is a non-`None` mapping (which is always true
     after `prepare_agent_session_attach_launch` populates `SASE_AGENT_SESSION_ATTACH`),
     and `src/sase/main/query_handler/_launch.py` does not forward
     `SASE_AGENT_PINNED_WORKSPACE_FALLBACK` past `launch_spawn.py`'s
     `scrub_agent_identity_env` into deferred-workspace runners.
   - `spawn_slot_with_workspace_retry` calls
     `raise_if_workspace_quarantined(project, pinned_num)` _before_ its retry/relocation
     loop, so a quarantined dead parent workspace raises `WorkspaceClaimError` even when
     pool relocation was requested.

## Governing Decisions

- `decisions:below-floor-strands-escalate`: Every below-floor turn that strands a bead
  must receive one at-floor recovery attempt; this fix restores that invariant for
  `in_progress` beads.
- `decisions:escalation-floors`: Preserves the single incident ledger, one-attempt
  episode budget, deterministic replay-safe successor identity, and failure boundary
  publication.
- `decisions:handoffs-end-through-host-completion`: Preserves runner lifecycle
  boundaries and boot-metadata survival across runner code-refresh re-execs
  (`RUNNER_BOOT_META_KEYS`).
- `decisions:rust-core-required`: No changes are needed in the linked `sase-core`
  repository. `sase_core::bead::mutation::claims::claim_for_agent_launch` already
  supports both idempotent retain and reassigning `InProgress` beads;
  `sase_core::escalation_incident::transition` already accepts any non-empty `successor`
  on `launch`; `sase_core::stranded_work::classify` already matches session members
  (`agent_session == assignee || name == assignee`), treats
  queued/running/monitoring/gating members as `owned`, and chooses the newest agent
  turn; `sase_core::agent_identity::validate_agent_name` already validates single
  terminal `--<role>` suffixes; and `sase_core::wait_target` already supports
  `target=turn`. All required changes live in Python host orchestration, runner
  bead-claim enforcement, workspace fallback propagation, TUI continue prompt
  construction, and docs.

## Architecture & Implementation Plan

### 1. Same-session bead ownership retention and ledger-verified strand takeover

Fix runner bead-claim enforcement so legitimate continuations and strand recoveries are
admitted cleanly while ordinary cross-agent collisions on `in_progress` beads remain
blocked.

1. **`src/sase/bead/force_reuse.py`**:
   - Add `issue_retains_session_owner(issue: Issue, *, session_owner: str) -> bool`,
     returning `True` when `issue.status is Status.IN_PROGRESS`, `issue.assignee` is
     non-empty, and `same_current_owner_agent_name(issue.assignee, session_owner)` is
     `True`.
   - Export `issue_retains_session_owner` in `__all__`.

2. **`src/sase/bead/claims.py`**:
   - Add
     `retain_in_progress_bead_for_session(*, project_name: str, bead_id: str, agent_name: str, session_owner: str) -> bool`
     mirroring `retain_in_progress_bead_for_replacement`:
     - Opens the machine bead store under `bead_store_write_lock` and reads
       `issue = project.show(bead_id)`.
     - Returns `True` when `issue.status in {Status.CLAIMED, Status.IN_PROGRESS}`,
       `bool(issue.assignee)`, and
       `same_current_owner_agent_name(issue.assignee, session_owner)` is `True`.
     - Logs a concise retention line and fails advisory-safe (`False`) on errors,
       matching `retain_in_progress_bead_for_replacement`.
   - Export `retain_in_progress_bead_for_session` in `__all__`.

3. **`src/sase/axe/run_agent_runner_bootstrap.py`**:
   - In `_claim_bead_before_wait(state, info, *, force_reuse_bead_association)`:
     - Read `session_owner = agent_session_value(info.meta)` (from `sase.plan_chain`,
       normalized to non-empty `str | None`).
     - When `session_owner` is set:
       - First call `retain_in_progress_bead_for_session(...)`. If it returns `True`,
         return early without mutating the bead and without writing `bead_claim.json`
         (so shutdown/cancellation of this turn never releases the session's existing
         bead claim).
       - Otherwise (e.g., an `open` bead with `completion_failure` claimed while
         queued), call `claim_bead_for_waiting_agent(..., agent_name=session_owner)` and
         record `session_owner` in `state.held_bead_claim` and
         `write_bead_claim_marker(...)` so waiting claims stay keyed to the session
         root.

4. **`src/sase/axe/run_agent_runner_launch.py`**:
   - In `_promote_bead_claim(state, bootstrap)`:
     - Extract `session_owner` from `agent_session_value(bootstrap.agent_meta)`
       (refresh-safe because `SASE_AGENT_SESSION_ATTACH` persists in the runner
       environment and `_add_agent_session_metadata` writes `agent_session`).
     - Extract `strand_escalation_incident_id` from
       `bootstrap.agent_meta.get("escalation_lineage")` when it is a mapping with
       `trigger == "strand"` and non-empty `incident_id` (refresh-safe because
       `escalation_lineage` is in `RUNNER_BOOT_META_KEYS` in
       `src/sase/axe/runner_boot_meta.py`).
     - Pass `session_owner=session_owner` and
       `strand_escalation_incident_id=strand_escalation_incident_id` to
       `claim_bead_for_agent_launch(...)`.

5. **`src/sase/axe/run_agent_runner_bead.py`**:
   - Extend `claim_bead_for_agent_launch(...)` with keyword-only parameters
     `session_owner: str | None = None` and
     `strand_escalation_incident_id: str | None = None`.
   - Add helper
     `_strand_escalation_may_take_over_bead(*, incident_id: str | None, bead_id: str, agent_name: str, current_assignee: str | None) -> bool`:
     - Returns `False` when `incident_id` or `current_assignee` is missing.
     - Loads `incident = incident_by_id(incident_id)` from
       `sase.agent.escalation_ledger`.
     - Requires:
       - `incident is not None`
       - `incident.get("trigger") == "strand"`
       - `incident.get("state") in {"reserved", "launched"}`
       - `payload = incident.get("payload")` is a `dict` with
         `payload.get("bead_id") == bead_id`
       - `agent_name` matches
         `incident.get("successor") or planned_strand_successor_name(incident)` under
         `same_current_owner_agent_name`
       - `current_assignee` matches the recorded stranded owner under
         `same_current_owner_agent_name`: `payload.get("stranded_assignee")` when
         present, or for pre-fix legacy incidents lacking `stranded_assignee`,
         `agent_session_base(predecessor) or predecessor`.
     - Any mismatch (stale takeover after a third agent took the bead while queued,
       terminal incident, wrong bead/agent) returns `False` so the guard still raises
       `RuntimeError`.
   - Inside `_claim_locked_span()`:
     1. Keep existing `force_reuse_prior_owner` retention check first.
     2. Next, if `session_owner` is non-empty and
        `issue_retains_session_owner(current_issue, session_owner=session_owner)` is
        `True`: retain `current_issue` with `mutated = False` (no SDD commit/push;
        `assignee` stays `<session>`).
     3. Otherwise, compute
        `claim_assignee = session_owner if (session_owner and current_issue.status is not Status.CLOSED) else agent_name`
        (keeping concrete `agent_name` for `CLOSED-BEAD LAUNCH:` audit notes on
        already-closed beads, while assigning `open`/`claimed` beads to `session_owner`
        when launched inside a session).
     4. If
        `issue_is_in_progress_for_another_agent(current_issue, agent_name=claim_assignee)`
        is `True` and not `_strand_escalation_may_take_over_bead(...)`: raise the
        existing `RuntimeError`.
     5. Call
        `project.claim_for_agent_launch(bead_id, claim_assignee, submitted_at=submitted_at, run_id=run_id)`
        and use `claim_assignee` in the SDD commit message and
        `publish_bead_claim(...)`.

### 2. Pinned-workspace pool fallback propagation and quarantined-slot relocation

Ensure session-attached strand escalations never stall or crash if the dead parent's
pinned workspace was later claimed by another agent or quarantined.

1. **`src/sase/agent/launch_executor_workspace.py`**:
   - Update
     `is_pinned_workspace_fallback_requested(env: Mapping[str, str] | None = None) -> bool`:
     - If `isinstance(env, Mapping)` and `SASE_AGENT_PINNED_WORKSPACE_FALLBACK` is in
       `env`, use `env[SASE_AGENT_PINNED_WORKSPACE_FALLBACK]`.
     - If `env is None` or the key is absent from `env`, fall back to
       `os.environ.get(SASE_AGENT_PINNED_WORKSPACE_FALLBACK)`.
   - In `spawn_slot_with_workspace_retry`:
     - Wrap the pre-loop `raise_if_workspace_quarantined(project, pinned_num)` call in
       `try ... except WorkspaceClaimError`: when `fallback_requested` is `True`, set
       `relocated = True` and `relocation_occupant = f"quarantine ({exc})"` (rather than
       failing before the retry loop) so the first loop iteration allocates a fresh pool
       slot and rewrites the attach env via `_relocated_session_attach_env`.
     - When `fallback_requested` is `True` and `context.deferred_workspace` is `True`,
       include `{SASE_AGENT_PINNED_WORKSPACE_FALLBACK: PINNED_WORKSPACE_FALLBACK_POOL}`
       in `request_env` so `spawn_agent_subprocess`'s `scrub_agent_identity_env` does
       not strip the opt-in before `claim_deferred_workspace` checks
       `_pinned_fallback_requested()`.

2. **`src/sase/main/query_handler/_launch.py`**:
   - When `is_pinned_workspace_fallback_requested(os.environ)` is `True`, forward
     `{SASE_AGENT_PINNED_WORKSPACE_FALLBACK: PINNED_WORKSPACE_FALLBACK_POOL}` as
     `extra_env` to `launch_agents_from_cwd(...)` (merging alongside `segment_extra_env`
     when force-reuse is active). This ensures `sase run` invocations submitted via
     `ProcSubmitRequest` preserve the pool-fallback opt-in across spawn env hygiene.

### 3. Strand escalation placement, reservation, launch, and reconciliation

> [!decision] placement = session Attach strand escalations to the stranded bead's agent
> session whenever a local session is attachable, falling back to standalone
> `escalation-<incident-id>` only when no local session can be attached (for example,
> dismissed/missing parent artifacts, foreign-machine assignee, `open` bead with no
> session, or legacy `reserved` incidents lacking `attach_session`).
>
> 1. **`src/sase/agent/strand_escalation_launch.py`**:
>    - Add `strand_session_suffix(incident_id: str) -> str`: deterministic token
>      matching `^[A-Za-z0-9_]+$` — `f"esc_{parsed.hex[:8]}"` when `incident_id` parses
>      as a UUID, else `f"esc_{sanitized}"` (with bounded length plus short sha256
>      suffix if over 24 chars). Using `esc_<short>` instead of bare `esc` avoids
>      collisions with question/plan/voluntary `--esc` members while staying
>      deterministic for replay discovery.
>    - Add `planned_strand_successor_name(incident: Mapping[str, Any]) -> str`: returns
>      `f"{attach_session}--{attach_suffix}"` when `incident["payload"]` has non-empty
>      `attach_session` and `attach_suffix`, else `strand_successor_name(incident_id)`.
>    - Add
>      `_resolve_attachable_strand_session(*, project: str, candidate_session: str | None, suffix: str) -> tuple[str, str] | None`:
>      - Returns `None` when `candidate_session` is empty or foreign-machine-owned
>        (`foreign_agent_owner_root(candidate_session) is not None`).
>      - Probes
>        `resolve_agent_session_attach_plan(AgentSessionAttachDirective(parent=candidate_session, suffix=suffix), project_name=project)`.
>      - Returns `(plan.parent_base, suffix)` on success; catches
>        `AgentSessionAttachError` (or missing parent) and returns `None` to trigger
>        clean standalone fallback.
>    - Add
>      `_strand_launch_vcs_tag(project: str, last_turn_artifact_dir: str | None) -> str`:
>      reads `last_turn_artifact_dir/agent_meta.json` via
>      `sase.turns.followup_launch.vcs_ref_from_meta` when available and formats
>      `#<vcs_type>:<ref>` if it is a launchable workspace tag
>      (`normalize_default_vcs_workflow` leaves it untouched), otherwise falls back to
>      `_strand_project_tag(project)` so patch-branch work stays on its patch instead of
>      drifting to `+<project>`.
>    - Update `reserve_strand_escalation_incident(...)` to accept optional
>      `stranded_assignee: str | None = None` and `session: str | None = None`:
>      - Always store `"stranded_assignee": stranded_assignee` in `payload` when
>        non-empty.
>      - Compute `suffix = strand_session_suffix(incident_id)` and probe
>        `_resolve_attachable_strand_session(project=project, candidate_session=session or stranded_assignee, suffix=suffix)`.
>        When attachable, persist `"attach_session": parent_base` and
>        `"attach_suffix": suffix` in `payload`.
>    - Update `_build_strand_escalation_prompt(...)`:
>      - Use `_strand_launch_vcs_tag(project, last_turn_artifact_dir)` for `vcs_tag`.
>      - Always use `fork_target="turn"` (`#fork(<last_turn>, target=turn)`). When
>        `<last_turn>` is an unpromoted solo session root, `target=turn` pins the exact
>        turn `artifact_dir` before solo-parent promotion renames it to `<session>--0`
>        and avoids adding a self-session wait on `<session>` (preventing a self-session
>        deadlock).
>      - When `attach_session` and `attach_suffix` are present in `payload`, pass
>        `agent_name=attach_suffix` and `session_name=attach_session` to
>        `stranded_continue_prompt(...)`, producing
>        `%model:<concrete> <vcs_tag> %id(<attach_suffix>, session=<attach_session>, bead=<leaf_id>) #fork(<last_turn>, target=turn) <stub>`
>        (with no `%tab:` because session attach inherits and validates the root tab).
>      - When absent (standalone fallback), emit
>        `%model:<concrete> <vcs_tag> [%tab:<predecessor_tab> ]%id(escalation-<incident_id>, bead=<leaf_id>) #fork(<last_turn>, target=turn) <stub>`,
>        preserving the predecessor's stored `agent_tab` when readable from
>        `last_turn_artifact_dir/agent_meta.json`.
>    - Update `launch_strand_escalation(...)`:
>      - Pass `SASE_AGENT_PINNED_WORKSPACE_FALLBACK: PINNED_WORKSPACE_FALLBACK_POOL` in
>        `ProcSubmitRequest.env` alongside `ESCALATION_LINEAGE_ENV`,
>        `PROMPT_ORIGIN_ENV`, and `PROMPT_SOURCE_SURFACE_ENV`.
>    - Update `submit_reserved_strand_escalation(...)` to record
>      `successor=planned_strand_successor_name(incident)` in `launch_incident(...)`.
> 2. **`src/sase/scripts/_escalation_chop_transitions.py`**:
>    - In `launch_reserved(...)`, pass
>      `successor=planned_strand_successor_name(incident)` to `launch_incident(...)`.
> 3. **`src/sase/scripts/_escalation_chop_reconcile.py`**:
>    - In `_reconcile_one(...)` for `trigger == "strand"`, compute
>      `successor_name = str(incident.get("successor") or planned_strand_successor_name(incident))`
>      so replay discovery of `reserved` incidents finds `<session>--<suffix>` as well
>      as legacy `escalation-<incident_id>` runs.
> 4. **`src/sase/scripts/_escalation_chop_strand.py` &
>    `src/sase/agent/strand_escalation_manual.py`**:
>    - Pass `stranded_assignee=verdict.owner` and `session=verdict.session` into
>      `reserve_strand_escalation_incident(...)`.

> [!decision] placement = standalone Keep strand escalations as separate
> `escalation-<incident-id>` forks while fixing the `in_progress` bead-claim crash via
> Step 1's ledger-verified takeover and preserving the predecessor's tab and VCS ref.
>
> 1. **`src/sase/agent/strand_escalation_launch.py`**:
>    - Keep `planned_strand_successor_name(incident)` returning
>      `strand_successor_name(incident_id)`.
>    - Add
>      `_strand_launch_vcs_tag(project: str, last_turn_artifact_dir: str | None) -> str`
>      (using `sase.turns.followup_launch.vcs_ref_from_meta`, falling back to
>      `_strand_project_tag(project)`).
>    - Update `reserve_strand_escalation_incident(...)` to accept optional
>      `stranded_assignee: str | None = None` and `session: str | None = None`,
>      persisting `"stranded_assignee": stranded_assignee` in `payload` (required by
>      Step 1's ledger-verified takeover check) and persisting `"predecessor_tab"` when
>      `last_turn_artifact_dir/agent_meta.json` records a non-empty `agent_tab`.
>    - Update `_build_strand_escalation_prompt(...)` to pass `tab_name=predecessor_tab`,
>      `vcs_tag=f"{tag} "`, and `fork_target="turn"` to `stranded_continue_prompt(...)`,
>      producing
>      `%model:<concrete> <vcs_tag> [%tab:<tab> ]%id(escalation-<incident_id>, bead=<leaf_id>) #fork(<last_turn>, target=turn) <stub>`.
>    - `submit_reserved_strand_escalation(...)`,
>      `_escalation_chop_transitions.py:launch_reserved`, and
>      `_escalation_chop_reconcile.py:_reconcile_one` continue resolving
>      `escalation-<incident_id>` as `successor`.
> 2. **`src/sase/scripts/_escalation_chop_strand.py` &
>    `src/sase/agent/strand_escalation_manual.py`**:
>    - Pass `stranded_assignee=verdict.owner` and `session=verdict.session` into
>      `reserve_strand_escalation_incident(...)`.

### 4. TUI Stranded Resolve → Continue fix

Regardless of `placement`, human-triggered TUI **Continue** does not create an
escalation incident in the ledger, so attaching Continue to the stranded bead's local
session is what fixes its `claim_bead_for_agent_launch` crash cleanly through Step 1's
same-session ownership retention.

1. **`src/sase/ace/tui/models/stranded_resolve.py`**:
   - Add `session: str | None = None` to `_StrandedResolveLeaf` and populate it from
     `verdict.session` in `_leaf_from_verdict(...)` (memory-only from the warm cache;
     zero disk I/O).
   - Extend `stranded_continue_prompt(...)` with optional
     `session_name: str | None = None` and `fork_target: str | None = None`:
     - When `session_name` is non-empty: render identity as
       `%id(<agent_name or '@'>, session=<session_name>, bead=<leaf_id>)` and omit
       `%tab:` (session attach inherits the session root's tab and rejects conflicting
       `%tab:` directives).
     - When `fork_target` is non-empty: render
       `#fork(<last_turn>, target=<fork_target>)` instead of `#fork:<last_turn>`.
     - Preserve existing standalone rendering when `session_name` and `fork_target` are
       `None`.

2. **`src/sase/ace/tui/actions/_stranded_resolve_actions.py`**:
   - In `_continue_stranded_leaf`: check whether `leaf.session` is non-empty and local
     (`foreign_agent_owner_root(leaf.session) is None`).
   - When local: pass `session_name=leaf.session`, `tab_name=None`, and
     `fork_target="turn"` to `_open_continue_prompt(...)` →
     `stranded_continue_prompt(...)`, producing
     `%id(@, session=<session>, bead=<leaf_id>) #fork(<last_turn>, target=turn) <stub>`.
   - When `leaf.session` is absent or foreign-owned: preserve existing standalone
     `%tab:... %id(bead=<leaf_id>) #fork:<last_turn>` behavior.

### 5. Reference documentation

> [!decision] placement = session Read `sase/memory/docs_writing.md` via
> `/sase_memory_read` before editing docs.
>
> - Update `docs/reference/agents/agent-sessions.md` (lines 88–91) so the `--esc`
>   paragraph accurately states that stranded-work escalations attach to the stranded
>   bead's session as `--esc_<short>` when locally attachable and fall back to a
>   standalone `escalation-<incident-id>` fork otherwise.
> - Check `docs/reference/agents/escalation-outcomes.md` for any standalone-only strand
>   naming note and align it if present.

> [!decision] placement = standalone No reference-doc wording change is required because
> `docs/reference/agents/agent-sessions.md` already documents standalone
> `escalation-<incident-id>` forks for stranded work.

### 6. Tests & Verification

Add focused unit and integration tests covering all new paths and failure guards:

1. **Runner bead-claim tests** (`tests/_run_agent_runner_bead_claim_cases.py` and/or
   dedicated test module):
   - Same-session launch (`session_owner=<session>`) retains an `in_progress` bead
     assigned to `<session>` (both bare and machine-qualified spellings) without
     mutating or committing the bead store.
   - Same-session launch on an `open` bead claims it under `<session>`; on a `closed`
     bead preserves `CLOSED-BEAD LAUNCH:` note attribution under the concrete member
     `agent_name` without reopening.
   - Pre-wait `_claim_bead_before_wait` for a same-session child retains an
     `in_progress` bead without creating a `bead_claim.json` marker, and claims an
     `open` bead under `<session>`.
   - Ledger-verified strand takeover allows a `reserved` or `launched` strand escalation
     to take over an `in_progress` bead assigned to its recorded `stranded_assignee`
     (plus legacy fallback when `stranded_assignee` is absent).
   - Stale takeover is rejected when a third agent already claimed the bead while
     queued, when the incident is in a terminal state or non-`strand` trigger, or when
     `bead_id`/`successor` mismatches.
   - Runner code-refresh re-exec preserves both `agent_session` and
     `escalation_lineage`, allowing `_promote_bead_claim` to succeed after refresh.

2. **Pinned-workspace fallback & propagation tests**
   (`tests/test_agent_launch_executor.py`,
   `tests/test_axe_run_agent_runner_deferred_workspace_claim.py`, and `sase run`
   query-handler launch tests):
   - `is_pinned_workspace_fallback_requested(env)` falls back to `os.environ` when the
     key is absent from `env` and honors explicit empty override in `env`.
   - `spawn_slot_with_workspace_retry` relocates to a pool workspace when the pinned
     slot is quarantined and `fallback_requested=True`, while still raising
     `WorkspaceClaimError` when `fallback_requested=False`.
   - `SASE_AGENT_PINNED_WORKSPACE_FALLBACK=pool` propagates through
     `query_handler/_launch.py` and `spawn_slot_with_workspace_retry` past
     `scrub_agent_identity_env` into deferred-workspace runners.

3. **Strand escalation launch, manual escalate, and chop reconciliation tests**
   (`tests/test_strand_escalation_launch.py`,
   `tests/test_axe_chop_escalation_strand.py`, `tests/test_escalation_chop_chain.py`):
   - Under `placement = session`: session-attached prompt formatting
     (`%id(esc_<short>, session=<session>, bead=<leaf_id>) #fork(<last_turn>, target=turn)`),
     solo-root promotion + `#fork(<root>, target=turn)` with no self-session wait
     deadlock, patch `vcs_ref` preservation, `SASE_AGENT_PINNED_WORKSPACE_FALLBACK=pool`
     in `ProcSubmitRequest.env`, standalone fallback when the session is
     dismissed/missing/foreign, and chop reconciliation of both `reserved` and
     `launched` session-attached incidents (including re-stranding forwarding and
     bead-close resolution).
   - Under `placement = standalone`: `stranded_assignee` and `predecessor_tab` recorded
     at reservation, `%tab:<tab>` and patch `vcs_ref` preserved in prompt,
     `#fork(<last_turn>, target=turn)` emitted, and ledger-verified takeover succeeding
     end-to-end.

4. **TUI Stranded Resolve tests** (`tests/ace/tui/models/test_stranded_resolve.py`,
   `tests/ace/tui/test_stranded_resolve_actions.py`):
   - `_StrandedResolveLeaf.session` carries `verdict.session`.
   - `_continue_stranded_leaf` emits
     `%id(@, session=<session>, bead=<leaf_id>) #fork(<last_turn>, target=turn)` without
     `%tab:` for local sessions, and keeps standalone fallback when `session` is `None`
     or foreign-machine-owned.

5. **Repo validation**:
   - Read `sase/memory/lint_and_test.md` via `/sase_memory_read` before finishing
     implementation.
   - Run targeted `pytest` suites covering all modified modules, then run `just check`
     (following `decisions:check-full-is-explicit`; no `sase-core` build or
     `sase-core-revision.txt` update is needed).

## Out of Scope

- Changes to the linked `sase-core` Rust crate (already supports all required claim,
  identity, wait-target, stranded-classification, and incident-transition behaviors).
- Retroactive repair or replay of past `failed` strand incidents already recorded in
  `~/.local/state/sase/escalation_incidents/ledger.json`.
- Changes to question, plan, or voluntary escalation flows.

## Acceptance Criteria

- Automatic escalation chop and manual TUI `Escalate` runs for stranded `in_progress`
  beads (epic phases, epic land beads, and task beads) pass `_promote_bead_claim` and
  execute the at-floor model instead of crashing with
  `already in_progress and assigned to ...`.
- Ordinary non-session, non-escalation, non-force-reuse launches targeting an
  `in_progress` bead owned by another agent still fail closed with `RuntimeError`.
- Under `placement = session`, locally attachable strand escalations launch inside the
  stranded bead's session, clan, and tab without mutating `bead.assignee`, relocate to a
  pool workspace if the dead parent's slot is occupied or quarantined, and fall back
  cleanly to standalone ledger-verified takeover when no local session is attachable.
- TUI `StrandedResolveModal` → **Continue** launches into the stranded bead's local
  session with `#fork(<last_turn>, target=turn)` and passes `_promote_bead_claim`.
- All targeted tests and `just check` pass cleanly.
