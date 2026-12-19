---
tier: epic
title: Fast, Stable Plans and Decisions on the ACE Main Deck
goal:
  Deliver proposed plans, Plan Decisions, QUESTIONS, and pending gate callouts in ACE
  Main Context in 0 ms warm / <100 ms cold without UI-thread I/O, and keep them visible
  at row 0 across SPREAD and PAGED layout settlement.
decisions:
  jk_context_landing:
    ask:
      Apply non-sticky Context landing on j/k when selecting an unsettled stopped row?
    choices:
      non_sticky:
        Land on Context for unsettled stopped rows without changing sticky
        preferred_card; ,J stays sticky
      sticky_only:
        Follow sticky preferred_card strictly on j/k; only ,J forces a Context landing
    default: non_sticky
    why:
      Shows stopped plans and decisions on j/k without clobbering sticky Reply on
      running or done rows
    answer: non_sticky
  pending_gate_callout:
    ask:
      Which unsettled --gate turns should render a compact PENDING GATE callout at the
      top of Context?
    choices:
      custom_only:
        Show only non-question, non-plan gates (custom, sudo, launch); PLAN and
        QUESTIONS own the rest
      all_unsettled:
        Show every unsettled non-question gate turn, including plan-approval gates
    default: custom_only
    why:
      Surfaces custom gates at top of Context without duplicating PLAN and footer review
      hints
    answer: custom_only
  collapse_secondary_context:
    ask:
      Collapse AGENT PROMPT and secondary SASE CONTEXT lanes by default on session
      containers?
    choices:
      keep_expanded:
        Keep AGENT_SESSION_FOLD_SCALE (EXPANDED) and AGENT PROMPT visible for ,/ deck
        search
      collapse_defaults:
        Collapse AGENT PROMPT (when detached) and secondary lanes to one-line counts by
        default
    default: keep_expanded
    why:
      Preserves ,/ deck search over prompt words; PLAN already renders above AGENT
      PROMPT
    answer: keep_expanded
  batch2_sase_core_followup:
    ask:
      Record a PROPOSED FOLLOW-UP for indexing Batch 2 multi-MB audit logs in sase-core?
    choices:
      record_followup:
        Keep epic pure-Python and append a Phase 1 PROPOSED FOLLOW-UP note for a
        sase-core task
      defer_until_measured:
        Keep epic pure-Python and wait for post-landing traces before proposing
        sase-core indexing
    default: record_followup
    why:
      Fast-Lane isolates PLAN in Python now while keeping the sase-core Batch 2 track
      visible
    answer: record_followup
phases:
  - id: fast-enrichment
    title: Zero-I/O first paint, Fast/Slow enrichment isolation, and cache integrity
    depends_on: []
    size: medium
    description:
      "fast-enrichment: Keep `immediate_detail_header_summary` through the 150 ms full
      render, unify session-container plan-target selection with a bounded zero-I/O peek
      cache, carry `PlanDecisionSheetSnapshot` in `DetailHeaderSummary`, split
      `_AgentDetailHeaderEnrichmentService` into independent Fast-Lane and Slow-Lane
      executors with semantic deduplication, per-lane TTL timestamps, and direct
      Fast-Lane repaints, and add unit tests."
  - id: session-presentation
    title: Session-container responsive sections and pending-gate callout
    size: small
    depends_on:
      - fast-enrichment
    description:
      "session-presentation: Preserve `ResponsivePlanSection`, `ResponsiveBeadSection`,
      and `ResponsiveBeadTouchesSection` in `responsive_ranges` on expanded session
      containers while keeping fold anchors intact, fix missing trailing decision
      newlines in logical text, add the compact zero-I/O `PENDING GATE` callout in
      `Context`, apply the decided secondary-context fold policy, and add rendering unit
      tests."
  - id: viewport-landing
    title:
      Main viewport Context protection, non-sticky j/k landing, and Pilot verification
    size: medium
    depends_on:
      - fast-enrichment
      - session-presentation
    description:
      "viewport-landing: Fix `spread_block_card` fallthrough while keeping explicit
      block navigation working, keep `_MainContextLanding` armed until `plan-bead` and
      `questions` settle, add non-sticky `Context` landing on `j`/`k` for unsettled
      stopped rows across initial delivery and mode redecisions, update
      `docs/reference/tui/agents-main-deck.md`, add headless `_DetailApp` settlement and
      perf guardrail tests, and verify visual snapshots."
proposed_by: bbugyi200.athena.research.7b.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 15:01:57
status: wip
---

- **PROMPT:**
  [prompts/202612/main_deck_fast_plans_and_decisions.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/main_deck_fast_plans_and_decisions.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                             | Why                                                                                                                                                         |
| ------------ | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__final.md][1] | Research report diagnosing ^fix-main-deck root causes and recommending the pure-Python fast-enrichment, session-presentation, and viewport-landing solution |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__final.md

<!-- sase:links:end -->

# Fast, Stable Plans and Decisions on the ACE Main Deck (`^fix-main-deck`)

## Context & Governing Decisions

- **Origin:** `~/bob/sase.md#^fix-main-deck` — _"Fix main deck so plans and decisions
  are shown as quickly as possible!"_
- **Research baseline:**
  `research:202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__final.md`
  (verdict: **BUILD** pure-Python fix in `sase`).
- **Governing decisions:**
  - `decisions:rust-core-required` — TUI scheduling, caching, Rich layout, and viewport
    transitions stay in `sase`; multi-MB Batch 2 audit-log indexing belongs in
    `sase-core` as a non-blocking follow-up rather than duplicating store indexing in
    Python or blocking this fix on a two-repo `sase-core-revision.txt` release ratchet.
  - `decisions:check-full-is-explicit` — `just check` is the verification gate for every
    phase; run targeted `just fix-tui-screenshots` only when visual snapshot output
    changes, per `sase/memory/tui.md` and `sase/memory/tui_screenshot.md`.
  - `decisions:handoffs-end-through-host-completion` — staged handoffs complete through
    host-owned finalizers; plans are reviewed at stopped gate turns rather than
    streaming pre-propose drafts.
- **TUI performance & conventions:** `sase/memory/tui_perf.md` (zero UI-thread
  `stat`/`open`, keep `j`/`k` p95 `< 16 ms`, respect `NavigationGate`, keep 30 s
  settled-lane TTL, idle ticks open zero plan files), `sase/memory/ace.md`,
  `sase/memory/docs_writing.md`, `docs/reference/tui/agents-main-deck.md`.

### Baseline Requirement Adjustments (from Research Report)

1. **Decision-ready summaries in `Main -> Context`:** Surface `PLAN` (header, goal,
   size, path, phases) + **Plan Decisions** sheet + **`QUESTIONS`** + compact zero-I/O
   **`PENDING GATE`** callout; keep full Markdown prose and interactive editing in
   `Files` and `<enter>`.
2. **Speed without sync UI I/O:** Target `0 ms` warm (first frame) and `< 100–200 ms`
   cold with zero `Path.stat`/`open` on UI render or keystroke paths and unchanged 30 s
   settled-lane TTL.
3. **"Shown" means painted early AND staying at row 0:** Fix both temporal delivery
   latency and spatial viewport displacement across `SPREAD` and `PAGED` transitions
   while preserving explicit user scroll/card/block actions.
4. **Freshness coupled to speed:** Carry frozen `PlanDecisionSheetSnapshot` + revision
   signatures in `DetailHeaderSummary`, track per-lane cache timestamps, and resolve
   sequential session containers against their active plan-bearing member.
5. **Pure-Python Fast-Lane isolation now; `sase-core` Batch 2 indexing deferred:**
   Decouple Batch 1 (`2–17 ms`) from Batch 2 (`1.8–3.6 s`) via dual single-flight
   executors in `sase`.

### Code-Verification Refinements vs. Research Report

Verifying every load-bearing claim against the current `sase` tree surfaced five
concrete refinements that this plan follows directly:

1. **`PlanDecisionSheetSnapshot` placement:** In
   `src/sase/ace/tui/models/_agent_associated_plan_types.py`, `AssociatedPlanSummary` is
   a type alias for `sase.sdd.plan_display.PlanDisplay` (shared with CLI
   `sase plan show`), and `tests/ace/tui/test_plan_decision_ace_stale.py` exercises
   `_ASSOCIATED_PLAN_SHEET_CACHE` and `_load_plan_sheet` directly. Attach
   `plan_decision_sheet: PlanDecisionSheetSnapshot | None = None` to
   `AgentPlanEnrichment` and `DetailHeaderSummary` (inside `_LANE_FIELDS["plan-bead"]`),
   pass it into `ResponsivePlanSection`, and keep `associated_plan_sheet_for` as
   fallback when `decision_sheet is None`. Clear the new peek cache in
   `tests/_conftest_runtime.py`.
2. **Guard `publish_opened_workspaces_cache` on 150 ms render:** In
   `src/sase/ace/tui/widgets/prompt_panel/_agent_display_render_main.py`, replacing
   `get_cached_detail_header_summary` with `immediate_detail_header_summary` makes
   `summary` always non-`None`. Guard
   `publish_opened_workspaces_cache(self, agent, summary.opened_workspaces)` with
   `if "workspaces" in summary.ready_lanes:` so an unresolved immediate summary never
   overwrites cached opened-workspace state with `()`.
3. **All callers of `spread_block_card`:** `spread_block_card` in
   `src/sase/ace/tui/widgets/decks/card_documents.py` is called by initial/transition
   landing (`document_blocks.py:land_document_spread_on_blocks`), same-subject streaming
   follow (`panel_navigation.py`, `panel_blocks.py`), cold-anchor view queries
   (`panel_view_queries.py`), AND explicit block navigation/sync
   (`cycle_document_spread_block`, `select_document_spread_block`,
   `document_rail.py:sync_document_spread_block_cursor`). Add
   `fallback_to_any: bool = False` so initial landing/follow stops falling through from
   blockless `Context` to `Reply`, while explicit `(` / `)` stepping, direct block
   jumps, and scroll-derived cursor sync pass `fallback_to_any=True`.
4. **Transient `j`/`k` override must cover `_preferred_document_card`:**
   `document_transitions_apply.py:_refresh_document_mode_for_shown` re-reads the panel's
   preferred card via `panel_transitions.py:_preferred_card_from_area()` (bypassing
   `_deliver_main_document`'s `preferred_card` argument). The non-sticky `Context`
   override must therefore be consulted in `_deliver_main_document`, `show_deck`, AND
   `_preferred_card_from_area()` so post-layout `SPREAD -> PAGED` and resize refreshes
   do not flip back to sticky `Reply`.
5. **All three responsive context lanes + logical-text newline + bead follow-up rule:**
   `_agent_context.py:254-289` bypasses `responsive_ranges` for `PLAN`, `BEAD`, and
   `ARTIFACTS`'s `BEAD_TOUCHES_SECTION_ID`, and
   `src/sase/sdd/_plan_display_rendering.py:plan_logical_text` appends decision text
   without ensuring a trailing `"\n"`. Fixing all three ranges via body-only responsive
   sections (keeping `append_fold_anchor` metadata in the prefix) plus ensuring a
   trailing newline fixes both rendering and logical text. Additionally, per
   `sase/memory/sase_beads.md`, epic phase workers never create task beads directly;
   Phase 1 records a `PROPOSED FOLLOW-UP:` note on its own bead when
   `batch2_sase_core_followup = record_followup`.

---

## Phase 1: `fast-enrichment` — Zero-I/O First Paint, Fast/Slow Enrichment Isolation & Cache Integrity

### Scope & Files

- `src/sase/ace/tui/models/_agent_associated_plan_types.py`
- `src/sase/ace/tui/models/_agent_associated_plan_summary.py`
- `src/sase/ace/tui/models/_agent_associated_plan_cache.py`
- `src/sase/ace/tui/models/_agent_associated_plan_phase.py`
- `src/sase/ace/tui/models/agent_associated_plan.py`
- `src/sase/ace/tui/models/agent_session_preview_cache.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_display_state.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_summary_cache.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_summary.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_worker.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_display_render_main.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_display_async.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_display_async_agent.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_context.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_plan_section.py`
- `src/sase/ace/tui/widgets/prompt_panel_messages.py`
- `src/sase/ace/tui/actions/agents/_display_detail_render.py`
- `tests/_conftest_runtime.py`

### Detailed Design

1. **Immutable `PlanDecisionSheetSnapshot` (`_agent_associated_plan_types.py`,
   `_agent_associated_plan_summary.py`, `_agent_associated_plan_phase.py`,
   `_agent_display_state.py`, `_agent_plan_section.py`):**
   - Define `@dataclass(frozen=True, slots=True) class PlanDecisionSheetSnapshot`
     carrying `sheet: dict[str, Any] | None`, `decided_by: str | None`,
     `decided_via: str | None`, `plan_sig: PlanFileSignature | None`, and
     `sibling_sig: PlanFileSignature | None`.
   - Add `plan_decision_sheet: PlanDecisionSheetSnapshot | None = None` to
     `AgentPlanEnrichment` and `DetailHeaderSummary`, and include
     `"plan_decision_sheet"` in `_LANE_FIELDS["plan-bead"]`
     (`("associated_plan", "phase_bead", "plan_decision_sheet")`).
   - Update `_cache_associated_plan_sheet` in `_agent_associated_plan_summary.py` to
     return the resolved `PlanDecisionSheetSnapshot | None` (still maintaining
     `_ASSOCIATED_PLAN_SHEET_CACHE` and `_ASSOCIATED_PLAN_SHEET_SIGNATURES` for legacy
     direct lookup). Return/attach the snapshot from `build_associated_plan_summary` /
     `resolve_authored_plan` into every `AgentPlanEnrichment` constructed by
     `resolve_agent_plan_enrichment`, `_task_plan_enrichment`, and
     `resolve_phase_plan_enrichment`.
   - Update `ResponsivePlanSection` to accept
     `decision_sheet: PlanDecisionSheetSnapshot | None = None` (passed from
     `append_header_context_sections` via `summary.plan_decision_sheet`). When
     `decision_sheet is not None`, read
     `(decision_sheet.sheet, decision_sheet.decided_by, decision_sheet.decided_via)`
     directly; otherwise fall back to `_load_plan_sheet(self.summary)`.

2. **Unified Session-Container Plan Target & Zero-I/O Peek Cache
   (`agent_associated_plan.py`, `_agent_associated_plan_cache.py`,
   `agent_session_preview_cache.py`, `tests/_conftest_runtime.py`):**
   - Extract a pure-in-memory helper `select_session_plan_target(agent: Agent) -> Agent`
     (no I/O, no mutation of `agent` fields so `_agent_status_agent_session_planner.py`
     question-first normalization stays intact):
     - For `agent.is_agent_session_container_row`, scan
       `reversed(concrete_agent_session_member_rows(agent))` for the newest concrete
       member where `is_plan_chain_agent_session_member(member)` is True and
       `_direct_plan_reference(member)` is non-empty (excluding references matching a
       phase container's `epic_plan_ref` so a phase worker's parent epic is never
       borrowed as an authored plan). Fall back to `agent` when none matches.
   - Update `associated_plan_cache_key(agent)` to key on the selected target's plan
     fields (and for a phase-worker container with a distinct plan-bearing child,
     include both container bead fields and child plan fields so neither `BEAD` nor
     `PLAN` goes stale).
   - Update `resolve_agent_plan_enrichment(agent, ...)` so sequential session containers
     resolve plans against the selected plan-bearing member (handling question-first
     `2 --plan` continuations and `--2` feedback revisions). If the container itself is
     a phase row (`phase_bead_id` set or `agent_session_role == "phase"`) and a child
     authored a distinct plan, retain the container's `phase_bead` alongside the child's
     authored `associated_plan`, `plan_decision_sheet`, and combined
     `resolved_plan_paths`.
   - Add a lock-protected, bounded in-memory LRU (`max_entries=256`) in
     `_agent_associated_plan_cache.py` exposed via
     `peek_cached_agent_plan_enrichment(agent: Agent) -> AgentPlanEnrichment | None` and
     `clear_agent_plan_enrichment_peek_cache()` with **zero `Path.stat` / `open`
     calls**. Populate it whenever `resolve_agent_plan_enrichment` returns (so both
     `warm_agent_session_plan_previews` and detail enrichment warm the exact key read by
     `peek_cached_agent_plan_enrichment`), and clear it in `tests/_conftest_runtime.py`.

3. **Keep `SASE CONTEXT` Alive Through the 150 ms Render
   (`_agent_display_header_summary_cache.py`, `_agent_display_render_main.py`):**
   - Update `immediate_detail_header_summary(widget, agent)`:
     - Start from `get_cached_detail_header_summary(widget, agent)` or
       `DetailHeaderSummary(ready_lanes=frozenset())`.
     - If `"plan-bead"` is not in `base.ready_lanes`, call
       `peek_cached_agent_plan_enrichment(agent)`. On a hit, merge `associated_plan`,
       `phase_bead`, and `plan_decision_sheet` and include `"plan-bead"` in the returned
       transient summary's `ready_lanes` (never written back into the widget's TTL cache
       so off-thread signature revalidation runs once). On a cold miss, leave
       `"plan-bead"` absent from `ready_lanes` so `SASE CONTEXT` renders
       `PLAN · resolving…`.
     - Preserve the existing immediate `"artifacts"` commit-only behavior without
       writing back to the widget cache.
   - In `_agent_display_render_main.py`: replace
     `summary = get_cached_detail_header_summary(self, agent)` with
     `summary = immediate_detail_header_summary(self, agent)`, and guard
     `publish_opened_workspaces_cache(self, agent, summary.opened_workspaces)` with
     `if "workspaces" in summary.ready_lanes:`.

4. **Dual-Slot Fast/Slow Worker Split, Semantic Dedupe, Per-Lane TTL & Error Logging
   (`_agent_display_header_worker.py`, `_agent_display_header_summary_cache.py`,
   `_agent_display_header_summary.py`, `_agent_display_async.py`,
   `_agent_display_async_agent.py`):**
   - Export `FAST_DETAIL_CONTEXT_LANES = LANE_RESOLUTION_BATCHES[0]` and
     `SLOW_DETAIL_CONTEXT_LANES = LANE_RESOLUTION_BATCHES[1] | LANE_RESOLUTION_BATCHES[2]`.
   - Refactor `_AgentDetailHeaderEnrichmentService` to hold two independent
     single-flight slots:
     - **Fast slot**
       (`ThreadPoolExecutor(max_workers=1, thread_name_prefix="sase-detail-header-fast")`):
       runs `request.lanes & FAST_DETAIL_CONTEXT_LANES`.
     - **Slow slot**
       (`ThreadPoolExecutor(max_workers=1, thread_name_prefix="sase-detail-header-slow")`):
       runs `request.lanes & SLOW_DETAIL_CONTEXT_LANES`.
     - Preserve `is_running`, `cancel(panel, keep_identity=...)`, non-blocking
       `shutdown()`, and `drain(timeout=...)` across both slots/futures (retaining any
       unexited future on timeout and only forgetting the live service when closed and
       both futures have exited).
   - Fix both cancellation bugs inside each slot's `submit()`:
     - Replace `active.request.agent is request.agent` and
       `active.lanes == request.lanes` with semantic identity matching:
       `active.panel is panel`,
       `active.request.agent_identity == request.agent_identity`, matching
       `associated_plan_cache_key`, matching `questions_cache_key`, matching
       `attempt_view_mode` and `attempt_pinned_number`, and **subset coverage
       (`slot_lanes <= active.lanes`)**.
     - Apply the same semantic matching to `pending` (merging
       `pending.lanes | slot_lanes` if a new request for the same semantic identity asks
       for additional lanes in the same slot).
     - Before starting `pending` in `_finish_on_ui`, re-check
       `panel._should_refresh_detail_header_summary(pending.request.agent)` (when
       available) intersected with the slot's lane set; drop `pending` if no stale lanes
       remain for that slot.
   - In `_agent_display_header_summary.py`: when `"artifacts" in lanes` and
     `"plan-bead" not in lanes`, check `peek_cached_agent_plan_enrichment(agent)` first
     for `resolved_plan_paths` before falling back to
     `resolve_agent_plan_enrichment(agent)`.
   - In `_agent_display_header_summary_cache.py`: add
     `lane_cached_monotonic: Mapping[DetailContextLane, float]` to
     `DetailHeaderSummaryCacheEntry`. Update timestamps only for newly resolved lanes in
     `cache_detail_header_summary`, and evaluate each lane's TTL against its own
     timestamp in `should_refresh_detail_header_summary` so 5 s `slow-tools` merges
     never reset 30 s `plan-bead` freshness. Return `content_changed: bool` (True iff
     `content_token` advanced) from `cache_detail_header_summary` (or a dedicated
     helper).
   - In `_agent_display_async_agent.py`: log worker exceptions via
     `log.warning(..., exc_info=error)` in `_finish_detail_header_summary` instead of
     dropping them silently.

5. **Direct Fast-Lane Repaint & Projected-Record Fast-Lane Kickoff
   (`prompt_panel_messages.py`, `_agent_display_async_agent.py`,
   `actions/agents/_display_detail_render.py`):**
   - Extend
     `AgentDetailHeaderEnriched.__init__(self, agent_identity, *, fast_lane: bool = False, content_changed: bool = True)`.
     Stamp `fast_lane = bool(summary.ready_lanes & FAST_DETAIL_CONTEXT_LANES)` and
     `content_changed` when posting from `_publish_detail_header_summary`,
     `_finish_detail_header_summary`, and `_publish_partial_detail_header_summary`.
   - In `on_agent_detail_header_enriched`:
     - In hint mode, keep the existing immediate hint-render path (still allowing
       completion repaints when `detail_header_summary_complete` flips True).
     - In normal mode, if `not message.content_changed`, stop without repainting. If
       `message.fast_lane` and `NavigationGate` is not mid-burst
       (`not is_navigating()`), schedule one coalesced next-turn UI repaint
       (`call_after_refresh` guarded by a boolean flag) that applies
       `_apply_agent_detail_update` directly instead of paying a second 150 ms
       `DetailPanelDebouncer` wait; keep `schedule_owned_inbox_detail_update(self)` for
       Slow-Lane arrivals or active navigation bursts.
   - In `_hydrate_projected_record_detail`: after `apply_projected_agent_record`
     succeeds for the still-selected Inbox row, trigger immediate Fast-Lane enrichment
     (or immediate detail paint + Fast-Lane) so projected rows do not wait another 150
     ms before Fast-Lane begins.

6. **Follow-up Tracking:**

> [!decision] batch2_sase_core_followup = record_followup After Phase 1 unit tests pass,
> append a `PROPOSED FOLLOW-UP:` note to the Phase 1 bead via `sase bead note` capturing
> Batch 2 multi-MB audit-log indexing (`agent_bead_touches.json`, `memory_reads.jsonl`,
> `artifact_reads.jsonl`, `index.jsonl`) in `sase-core` per
> `decisions:rust-core-required` and `sase/memory/sase_beads.md`.

> [!decision] batch2_sase_core_followup = defer_until_measured Do not append a
> `PROPOSED FOLLOW-UP:` note for `sase-core` Batch 2 indexing; leave it out of scope
> until post-landing traces show Batch 2 latency still impacts workflows.

### Phase 1 Verification

- Unit tests asserting:
  - `immediate_detail_header_summary` performs zero `os.stat`/`Path.stat`/`open` calls
    (using `forbid_sync_file_io`) on both peek hit (returns warm `associated_plan` +
    `PlanDecisionSheetSnapshot`) and cold miss (keeps `"plan-bead"` pending so
    `PLAN · resolving…` renders), and `_update_display_impl` retains `SASE CONTEXT`
    while uncached without clobbering `opened_workspaces`.
  - Fast-Lane finishes in `< 100 ms` while a simulated Slow-Lane barrier blocks Batch 2;
    subset `lanes` (`12 -> 5`) and fresh `Agent` instances with equal `agent_identity` +
    semantic keys do not self-cancel; `_finish_on_ui` re-checks freshness before running
    `_pending`; `shutdown()` / `drain()` cleanly cover both slots; worker errors emit
    `log.warning`.
  - Settling `.plan-decisions.json` at the same plan path updates
    `PlanDecisionSheetSnapshot`, bumps `lane_content_tokens["plan-bead"]` and
    `content_token`, and triggers repaint; 5 s `slow-tools` merges do not reset
    `plan-bead`'s 30 s freshness clock.
  - Native plan-chain session containers resolve plans authored in question-first
    continuations (`2 --plan`) and revised `--2` feedback rounds without mutating parent
    fields, and phase-worker session containers retain their `BEAD` lane alongside any
    distinct authored `PLAN`.
  - Fast-Lane `AgentDetailHeaderEnriched(fast_lane=True, content_changed=True)` repaints
    on the next UI turn without a second 150 ms debounce while Slow-Lane arrivals keep
    debounced coalescing.
- Run `just check` and confirm all tests and lints pass.

---

## Phase 2: `session-presentation` — Session-Container Responsive Sections & Pending-Gate Callout

### Scope & Files

- `src/sase/ace/tui/widgets/prompt_panel/_agent_context.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_plan_section.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_bead_section.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_context.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_display_header.py`
- `src/sase/ace/tui/widgets/prompt_panel/_agent_display_agent_session_render.py` (only
  if `collapse_secondary_context = collapse_defaults`)
- `src/sase/sdd/_plan_display_rendering.py`
- Optional small helper module under `src/sase/ace/tui/widgets/prompt_panel/` for the
  zero-I/O `PENDING GATE` callout

### Detailed Design

1. **Preserve Responsive Sections on Session Containers (`_agent_context.py`,
   `_agent_plan_section.py`, `_agent_bead_section.py`, `_plan_display_rendering.py`):**
   - Add `include_header: bool = True` to `ResponsivePlanSection` and
     `ResponsiveBeadSection`. When `include_header=False`, `__rich_console__` omits
     `yield self._lane_header()` and yields only the responsive body (`Table.grid`, Plan
     Decisions, and phases).
   - Ensure `plan_logical_text` in `src/sase/sdd/_plan_display_rendering.py` appends
     `"\n"` after `_plan_decisions_logical_text(...)` when the decision text is
     non-empty and does not already end with `"\n"`, eliminating missing-newline
     collisions before `ARTIFACTS` or phases in logical text.
   - In `ResponsivePlanSection.__rich_console__`, render `decisions` indented beneath
     the `PLAN` lane (2-space left padding matching the `  Title:` field gutter) with
     clean separation before phases or subsequent lanes.
   - In `append_agent_context_section` (`_agent_context.py:254-289`), when
     `agent_session_lane_levels is not None` and `lane_level != FoldLevel.COLLAPSED` and
     `line_end < len(lane)`:
     - Keep `append_fold_anchor(text, heading, section_id=section_id)` directly in
       `text` so `SECTION_MARKER_META_KEY` and `SECTION_FOLD_ONLY_META_KEY` stay intact
       for `za`/`zA`.
     - Capture `body_start = len(text)` right after `append_fold_anchor`, append
       `lane[line_end + 1 :]`, and register responsive body ranges when
       `responsive_ranges is not None`:
       - For `"PLAN"` when `plan_section is not None` and `"plan-bead"` is ready (not
         the `"resolving…"` placeholder): set `plan_section.include_header = False`,
         store `responsive_ranges["PLAN"] = (body_start, len(text))`, and record
         `plan_range = (lane_start, len(text))`.
       - For `"BEAD"` when `bead_section is not None` and `"plan-bead"` is ready: set
         `bead_section.include_header = False` and store
         `responsive_ranges["BEAD"] = (body_start, len(text))`.
       - For `"ARTIFACTS"` when `captured_beads_range` is non-empty: translate
         `(relative_start, relative_end)` by `body_start - (line_end + 1)` and store
         `responsive_ranges[BEAD_TOUCHES_SECTION_ID]`.
     - When `lane_level == FoldLevel.COLLAPSED`, do not append the body and do not
       register any responsive range for that lane.

2. **Compact Zero-I/O `PENDING GATE` Callout (`_agent_display_header.py`):**
   - Using the already-loaded `session_turn_rows` (for session containers) — or `agent`
     itself when an unsettled gate row is selected directly if appropriate, keeping
     existing single-gate `GATE` view free of duplication — collect unsettled gate turns
     (`turn.is_gate and not gate_row_is_settled(turn)`) with **zero disk I/O**.
   - Render a compact `PENDING GATE` callout in `Context` ahead of `SASE CONTEXT` from
     in-memory fields (`gate_label` / `gate_kind` / `gate_id`, `gate_kind`,
     `gate_state`, and optional in-memory `gate_reason`), using fold-aware section
     heading (`section_id="pending-gate"`) on session containers.

> [!decision] pending_gate_callout = custom_only Filter unsettled session gate turns to
> those where `turn.gate_kind` is neither `"question"` nor in `{"plan", "epic_plan"}`,
> so `QUESTIONS` owns question gates and `SASE CONTEXT -> PLAN` + footer
> `<enter> review <tier> plan` own plan-approval gates while custom, sudo, and launch
> gates surface at the top of `Context`.

> [!decision] pending_gate_callout = all_unsettled Include every unsettled session gate
> turn whose `turn.gate_kind != "question"` (including `"plan"` and `"epic_plan"` gates
> alongside custom, sudo, and launch gates) in the top-of-`Context` `PENDING GATE`
> callout.

3. **Secondary Context & `AGENT PROMPT` Default Fold Policy:**

> [!decision] collapse_secondary_context = keep_expanded Preserve the existing
> `AGENT_SESSION_FOLD_SCALE` (`EXPANDED` default) for all `SASE CONTEXT` lanes and keep
> `AGENT PROMPT` expanded on session containers so `,/` deck search over prompt words
> continues working unchanged.

> [!decision] collapse_secondary_context = collapse_defaults On session containers,
> default secondary `SASE CONTEXT` lanes (`ARTIFACTS`, `MEMORY`, `GLOSSARY`, `SKILLS`,
> `WORKSPACES`) to `FoldLevel.COLLAPSED` (1-line header/count) unless overridden in
> `section_fold_overrides` (`za`/`zA`/`zz`), and collapse `AGENT PROMPT` by default in
> `_agent_display_agent_session_render.py` when `RAW PROMPT` is detached into the
> identity header (keeping `AGENT PROMPT` expandable via `za`/`zz`).

### Phase 2 Verification

- Unit tests in `tests/ace/tui/widgets/` verifying:
  - Session-container rendering retains `responsive_ranges["PLAN"]`,
    `responsive_ranges["BEAD"]`, and `responsive_ranges[BEAD_TOUCHES_SECTION_ID]` when
    expanded, omits them when collapsed, preserves fold-anchor metadata for `za`/`zA`,
    wraps `Goal:` with `Table.grid`, indents `Plan Decisions`, and ends with a clean
    newline before `ARTIFACTS`.
  - Compact `PENDING GATE` callout renders ahead of `SASE CONTEXT` with zero filesystem
    I/O for matching unsettled gate turns and disappears once the gate settles.
  - Secondary-context fold behavior matches the chosen `collapse_secondary_context`
    decision.
- Run `just check` and inspect any visual test impacts (full visual golden
  reconciliation runs after Phase 3 so goldens are updated once on the final layout).

---

## Phase 3: `viewport-landing` — Main Viewport Context Protection, Non-Sticky `j`/`k` Landing & Pilot Verification

### Scope & Files

- `src/sase/ace/tui/widgets/decks/card_documents.py`
- `src/sase/ace/tui/widgets/decks/document_blocks.py`
- `src/sase/ace/tui/widgets/decks/document_rail.py`
- `src/sase/ace/tui/widgets/decks/document_transitions_apply.py`
- `src/sase/ace/tui/widgets/decks/panel_transitions.py`
- `src/sase/ace/tui/widgets/decks/panel_navigation.py`
- `src/sase/ace/tui/widgets/_agent_detail_context_landing.py`
- `src/sase/ace/tui/widgets/_agent_detail_deck_source.py`
- `src/sase/ace/tui/widgets/_agent_detail_deck_show.py`
- `src/sase/ace/tui/widgets/_agent_detail_deck_refresh.py`
- `src/sase/ace/tui/widgets/_agent_detail_display.py`
- `src/sase/ace/tui/actions/agents/_display_refresh.py`
- `src/sase/ace/tui/actions/navigation/_basic.py`
- `docs/reference/tui/agents-main-deck.md`
- `tests/ace/tui/widgets/decks/` (new Pilot settlement suite + existing
  `test_deck_context_landing.py` and `_deck_view_main_policy_tests.py`)

### Detailed Design

1. **Fix `SPREAD` Block-Landing Fallthrough (`card_documents.py`, `document_blocks.py`,
   `document_rail.py`):**
   - Update
     `spread_block_card(document: Any, preferred: str | None = None, *, fallback_to_any: bool = False) -> Any | None`:
     - If `preferred is not None` and `document.card(preferred)` exists in `document`:
       return that card if `bool(card.has_block_navigation)` is True; otherwise, if
       `not fallback_to_any`, return `None` (never fall through from an explicit
       blockless `Context` preference to `Reply`).
     - When `preferred is None`, `document.card(preferred)` is absent, or
       `fallback_to_any=True`, keep the existing scan for the first block-navigable
       card.
   - Pass `fallback_to_any=True` in:
     - `document_blocks.py:cycle_document_spread_block` (preserves deliberate `(` / `)`
       block stepping from `Context` in `SPREAD` mode),
     - `document_blocks.py:select_document_spread_block` (preserves direct block jumps),
     - `document_rail.py:sync_document_spread_block_cursor` (preserves scroll-derived
       block cursor sync when scrolling into `Reply`).
   - Leave `fallback_to_any=False` for `land_document_spread_on_blocks`, same-subject
     streaming follow (`panel_navigation.py`, `panel_blocks.py`), and cold-anchor
     `_view_anchor_card` (`panel_view_queries.py`).

2. **Keep `_MainContextLanding` Armed Until Review Lanes Settle
   (`_agent_detail_context_landing.py`, `_agent_detail_deck_show.py`,
   `_agent_detail_deck_refresh.py`, `actions/navigation/_basic.py`):**
   - Extend `_MainContextLanding` to stay armed across initial partial and un-enriched
     document deliveries until both `"plan-bead"` and `"questions"` are in the current
     subject's cached `DetailHeaderSummary.ready_lanes` (calling
     `panel.land_main_card_top(card_id)` whenever a fresh complete document arrives
     while still armed and matching the current subject). Keep synthetic/headless direct
     `_deliver_main_document` calls (where no prompt-panel enrichment is running)
     working cleanly with `test_deck_context_landing.py`.
   - Clear `_main_context_landing` immediately on any explicit user action:
     - user detail scrolling (`action_scroll_detail_down`, `action_scroll_detail_up`,
       `action_scroll_to_top`, `action_scroll_to_bottom` on Agents tab, and explicit
       user scroll moves outside a delivery hold),
     - `cycle_focused_deck_card`, `cycle_focused_card_block`,
       `select_focused_card_block`,
     - switching the target pane away from `DeckId.MAIN` (`show_deck`),
     - pinning a prior attempt (`attempt_number is not None`),
     - changing the selected subject or entering empty/tribe/record view.

3. **Non-Sticky `j`/`k` Context Landing on Unsettled Stopped Rows
   (`_agent_detail_context_landing.py`, `_agent_detail_deck_source.py`,
   `_agent_detail_deck_show.py`, `panel_transitions.py`, `_display_refresh.py`):**
   - Keep `,J` (`request_main_context_landing`) sticky exactly as specified in
     `docs/reference/tui/agents-main-deck.md` and tested by
     `test_deck_context_landing.py`.

> [!decision] jk_context_landing = non_sticky
>
> - Add a pure in-memory predicate
>   `agent_prefers_transient_context_landing(agent: Agent) -> bool`: True when
>   `is_stopped_agent(agent)` is True (excluding clan, named proc, and archive read-only
>   rows) AND any of: `is_pending_plan_review_status(agent.status)`, an unsettled
>   question gate (`agent.status == "QUESTION"`,
>   `agent.is_gate and agent.gate_kind == "question" and not gate_row_is_settled(agent)`,
>   or a session container with an unsettled question gate turn), or an unsettled
>   custom/other gate (`agent.is_gate and not gate_row_is_settled(agent)` or a session
>   container with an unsettled gate turn).
> - Add
>   `AgentDetail.request_transient_main_context_landing(identity: tuple[object, ...]) -> None`:
>   arms a non-sticky `_MainContextLanding(..., sticky=False)` for visible `DeckId.MAIN`
>   panes without changing focus, switching decks, or mutating
>   `DeckPanelState.preferred_cards` / `ace_agents_deck_state.json`.
> - Expose `effective_main_preferred_card(panel_index, persisted_preferred)` returning
>   `CONTEXT_CARD_ID` while a non-sticky landing is active for the current subject, and
>   consult it in `_deliver_main_document`, `show_deck` (for `DeckId.MAIN`), AND
>   `panel_transitions.py:_preferred_card_from_area()` so post-layout `SPREAD -> PAGED`
>   and resize transitions preserve `Context` until the user explicitly moves away or
>   selects another row.
> - Trigger `request_transient_main_context_landing(agent.identity)` only on **new Inbox
>   selection transitions** (when `j`/`k` moves to a different agent identity,
>   `attempt_number is None`, and no sticky `,J` landing is already armed for that
>   identity) — never on periodic `refresh: 2s` ticks of the same already-selected row.
>   Moving `j`/`k` onto a running or completed row clears the transient landing and
>   resumes the user's sticky `preferred_card` (e.g. `"reply"`).

> [!decision] jk_context_landing = sticky_only Do not add automatic `Context` landing on
> `j`/`k` selection; keep `j`/`k` strictly honoring persisted `preferred_card` while
> retaining the `spread_block_card` fix and `_MainContextLanding` settlement protection
> for `,J` and sticky-`Context` users.

4. **Reference Documentation (`docs/reference/tui/agents-main-deck.md`):**
   - Update the Agents Tab Main Deck reference entry to document the settled behavior
     (the non-sticky `Context` landing for unsettled stopped rows on `j`/`k` if
     `jk_context_landing = non_sticky`, the compact `PENDING GATE` callout behavior
     matching `pending_gate_callout`, and any default fold adjustment if
     `collapse_secondary_context = collapse_defaults`). Keep `,J`'s sticky contract
     documented verbatim.

### Phase 3 Verification

1. **Headless Pilot & Viewport Settlement Tests (`tests/ace/tui/widgets/decks/`):**
   - Drive `_DetailApp` across a two-turn stopped `TALE` session container (`--plan` +
     `--gate`) with sticky `preferred_card = "reply"` under:
     - early-plan arrival (warm peek cache at 0 ms) and late-plan arrival (Fast-Lane
       arriving after initial render),
     - `SPREAD` mode and `SPREAD -> PAGED` overflow transition when `SASE CONTEXT`
       expands,
     - split panes (`Main` + `Files` / `Main` + `Main`),
     - rapid `A -> B -> A` traversal across stopped and running/done rows,
     - verifying `PLAN` title + first decision remain visible and **`scroll_y == 0`**
       after all refresh callbacks settle, explicit `(` / `)` block stepping still works
       from `Context` in `SPREAD`, explicit `Ctrl+J` / scroll releases landing
       protection, and moving back to a running/done row resumes sticky `"reply"`.
   - Confirm `tests/ace/tui/widgets/decks/test_deck_context_landing.py` and
     `tests/ace/tui/widgets/decks/_deck_view_main_policy_tests.py` pass unchanged.
2. **Performance & Startup Guardrails:**
   - Verify `test_tui_app_import_stays_under_startup_budget` stays green,
     `SASE_TUI_PERF=1` (`j`/`k` p95 `< 16 ms`) and `SASE_TUI_TRACE=1`
     (`refresh.auto_tick` idle ticks open zero plan files per `tui_perf.md` Rule 14)
     remain healthy.
3. **Visual Snapshots & Final Gate:**
   - Run targeted `just fix-tui-screenshots --check` on affected Agents/SASE-CONTEXT
     snapshot tests (and if any goldens legitimately change due to session-container
     `ResponsivePlanSection` indentation or `PENDING GATE` callout, regenerate with
     targeted `just fix-tui-screenshots`, visually inspect every diff, and verify
     host-independence with two `--check` runs including `TZ=UTC` per
     `sase/memory/tui_screenshot.md`).
   - Run `just check` (`decisions:check-full-is-explicit`) and ensure everything passes
     cleanly.

---

## Out-of-Scope Follow-Ups

- **`sase-core` Batch 2 audit-log indexing (`decisions:rust-core-required`):** Indexing
  multi-MB `agent_bead_touches.json`, `memory_reads.jsonl`, `artifact_reads.jsonl`, and
  `index.jsonl` stores in `sase-core` so Slow-Lane cold loads drop from `1.8–3.6 s` to
  `< 100 ms`. Tracked via Phase 1's `PROPOSED FOLLOW-UP:` note when
  `batch2_sase_core_followup = record_followup`.
- **Pre-propose live draft streaming (`live_plan.json`):** Explicitly rejected by the
  research report for `^fix-main-deck` because unproposed drafts have no actionable gate
  and leave stopped-review latency and viewport bugs unfixed.
