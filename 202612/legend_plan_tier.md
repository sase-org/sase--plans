---
tier: epic
title: "Legend Plan Tier (tier: legend)"
goal:
  "Ship a research-backed, human-gated tier: legend for multi-epic programs (2+ xlarge
  phases) layered cleanly over BeadTier.EPIC and EpicApproval across sase-core, sase
  host, TUI, CLI, stats, and /sase_plan."
decisions:
  research_locators:
    ask: Which locator forms should the legend research field accept?
    choices:
      refs_and_paths:
        Accept non-plan artifact refs and safe repo-relative file paths; reject URLs
      refs_only:
        Require canonical non-plan artifact refs only; reject bare paths and URLs
      allow_urls:
        Accept non-plan artifact refs, safe repo-relative paths, and http(s) URLs
    default: refs_and_paths
    why:
      Supports zero-plugin repos via repo paths while keeping host verification offline
    answer: refs_and_paths
  research_enforcement:
    ask: How strictly should sase plan propose enforce pre-existing research?
    choices:
      strict:
        Error on same-turn created or dirty research and require an audited read in
        agent turns
      no_self_create:
        Error on same-turn created or dirty research; skip the agent audited-read check
      advisory:
        Warn on same-turn research edits or unread refs instead of blocking proposal
    default: strict
    why:
      Mechanically enforces pre-existing known research in agent turns without blocking
      CLI runs
    answer: strict
  non_xl_child_epic:
    ask: How should a non-xlarge legend phase proposing a child epic be handled?
    choices:
      park_review:
        Allow nested under the phase outside XL epic counts, and always park for human
        review
      auto_allowed:
        Allow nested under the phase and follow the configured epic_phase autonomy role
      reject:
        Reject child epic proposals from non-xlarge legend phases; permit tale plans
        only
    default: park_review
    why:
      Preserves supporting-phase flexibility without silent scope growth or shifting
      epic counts
    answer: park_review
  modal_research_preview:
    ask:
      Include the R quick-preview shortcut for research artifacts in PlanApprovalModal?
    default: true
    why:
      Reuses PreviewPanelModal so reviewers inspect research without losing scroll or
      drafts
    answer: true
  update_plan_memory:
    ask: "Update sase_sizes.md and sase_beads.md to document tier: legend?"
    default: false
    memory:
      - sase_sizes.md
      - sase_beads.md
    answer: true
phases:
  - id: core-plan-schema
    title: Add PlanTier::Legend validation and plan discovery in sase-core
    depends_on: []
    size: medium
    description:
      "core-plan-schema: add PlanTier::Legend, research: field validation, >=2 xlarge
      phases rule, required phase descriptions, plan_frontmatter_schema('legend'), and
      plan_kind_from_tier recognition in sase-core."
  - id: core-policy-runtime
    title:
      Add legend autonomy, @xlarge floor, phase Done-close guard, status buckets, and
      stats in sase-core
    depends_on: []
    size: medium
    description:
      "core-policy-runtime: add legend_plan privileged autonomy,
      EscalationTrigger::LegendPlan, Phase Done-only delegated auto-close guard, LEGEND*
      status/cleanup/fleet support, and plans_legend stats with cache v4 in sase-core."
  - id: host-tier-foundation
    title:
      Ratchet sase-core pin and add Python legend tier, presentation, config, and
      display primitives
    depends_on:
      - core-plan-schema
      - core-policy-runtime
    size: medium
    description:
      "host-tier-foundation: ratchet sase-core-revision.txt, add is_multi_phase_tier(),
      #FF8700/✵ presentation, plan_summary/plan_validate/plan_archive/committed-plan
      legend support, escalation.floors.legend_plan config + catalog sync, and LEGEND*
      status buckets."
  - id: proposal-gates-autonomy
    title:
      Wire host research guards, nesting ban, @xlarge escalation, and EpicApproval
      legend gate transport
    depends_on:
      - host-tier-foundation
    size: medium
    description:
      "proposal-gates-autonomy: implement Layer-2 research resolution and
      anti-self-creation checks, legend nesting ban, legend_plan escalation and
      human-only autonomy routing, non-XL child-epic policy, and authored_tier-pinned
      EpicApproval gates."
  - id: beads-archive-links
    title:
      Preserve legend tier through bead launch, derives-from research links, bead read,
      and clan summary
    depends_on:
      - host-tier-foundation
    size: medium
    description:
      "beads-archive-links: preserve tier: legend during archive and bead launch, derive
      plan->research links via the machine outbox, show RESEARCH in sase bead read, add
      legend phase prompt guidance, and render promised-epic progress in
      sase_clan_summary_epic."
  - id: tui-review-and-panes
    title:
      Implement Legend Review modal, R research preview, inbox badges, and
      Plans/Beads/Agents TUI surfaces
    depends_on:
      - host-tier-foundation
    size: medium
    description:
      "tui-review-and-panes: build ✵ Legend Review modal with research subheader and R
      quick-preview, 📜 [legend] inbox/toast styling, Plans/Beads/Agents legend
      projection and tier:legend filtering, and help modal updates."
  - id: cli-stats-skills-docs
    title:
      Add legend CLI support, stats rendering, /sase_plan skill guidance, and opt-in
      memory updates
    depends_on:
      - host-tier-foundation
    size: small
    description:
      "cli-stats-skills-docs: update sase plan validate/list/show/search/approve CLI,
      render Legend counts in sase stats and TUI Statistics, update
      src/sase/macros/skills/sase_plan.md, and apply update_plan_memory if accepted."
  - id: e2e-integration-snapshots
    title: Add sase-1yx-shaped end-to-end legend tests and verify TUI visual snapshots
    depends_on:
      - proposal-gates-autonomy
      - beads-archive-links
      - tui-review-and-panes
      - cli-stats-skills-docs
    size: small
    description:
      "e2e-integration-snapshots: add end-to-end integration tests across proposal, gate
      review, archive, bead launch, clan summary, and CLI, and verify host-independent
      TUI visual snapshots."
proposed_by: bbugyi200.athena.research.78.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 10:25:07
status: wip
---

- **PROMPT:**
  [prompts/202612/legend_plan_tier.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/legend_plan_tier.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                         | Why                                                                                 |
| ------------ | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| derives-from | [research:202612/legend_plan_tier/legend_plan_tier__final.md][1] | Consolidated critique, architecture, and UX design report recommending tier: legend |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/legend_plan_tier/legend_plan_tier__final.md

<!-- sase:links:end -->

# Legend Plan Tier (`tier: legend`)

## Context & Baseline

This plan implements the design recommended by
`research:202612/legend_plan_tier/legend_plan_tier__final.md` (with requirement
adjustments A1–A6 adopted as baseline):

- **`tier: legend`** is a high-threshold, research-backed third plan-file tier
  (`tale | epic | legend`) layered over SASE's existing `IssueType.PLAN` +
  `BeadTier.EPIC` DAG execution engine and `EpicApproval` / `epic_plan` gate transport
  (`decisions:corpus-before-mechanism`, `decisions:rust-core-required`).
- **No resurrected legend runtime:** Do **not** add `BeadTierWire::Legend`, a `legends/`
  directory, `legend_bead_id`, or `epic_count`. Plans stay under `plans/YYYYMM/`, bead
  storage stays `BeadTier.EPIC` (100% multi-host safe across `athena`/`apollo`/`mac`),
  and gate transport reuses `EpicApproval` (`payload.authored_tier = "legend"`,
  `action_data.plan_tier = "legend"`) so Telegram and mobile gateway clients work on day
  1 without lockstep upgrades.
- **Core guardrails (A1–A6):**
  1. Require `>= 2` phases declaring `size: xlarge` (error in `authoring`/`archived`;
     warning in `launch`).
  2. Upgrade `phases[].description` to required error on all phases of a legend
     (`<id>: <scope>` convention); add no redundant fields (`summary`, `phases[].plans`,
     `repos`, `tracks`).
  3. Require `research:` (scalar string or 1–5 unique list) pointing to pre-existing,
     non-plan research while keeping `sase-research-artifacts` 100% optional.
  4. Make legends human-review-only in autonomy (`"legend_plan"` in `PRIVILEGED_KINDS`)
     with `escalation.floors.legend_plan: "@xlarge"` (`decisions:escalation-floors`,
     `decisions:below-floor-strands-escalate`, `decisions:size-alias-effort-ladder`).
  5. Forbid nested legends: reject `sase plan propose` for `tier: legend` when the
     proposing agent's active bead is a `phase` or `plan` bead (allow top-level or
     `task`-bead parent).
  6. Guard `IssueTypeWire::Phase` delegated auto-close in `sase-core` with
     `BeadResolutionWire::Done` so a `Canceled` or `Superseded` child epic never closes
     its parent phase as `Done`.
- **Visual identity:** Accent `#FF8700` (mythic orange, xterm 208; AAA 7.22∶1 on
  `#1a1a1a`), row glyph `✵` (U+2735, 1 cell, zero codebase collisions), inbox icon/badge
  `📜` `[legend]`, and promised-vs-supporting progress separation
  (`X/Y epics landed · A/B support done`).

### Governing Decisions

`decisions:rust-core-required`, `decisions:corpus-before-mechanism`,
`decisions:size-alias-effort-ladder`, `decisions:escalation-floors`,
`decisions:below-floor-strands-escalate`,
`decisions:handoffs-end-through-host-completion`, `decisions:gates-never-block`,
`decisions:host-owned-completion`, `decisions:goal-ledger`,
`decisions:goals-host-binds`, `decisions:project-labels-never-keys`,
`decisions:machine-link-writes-off-primary`.

### Codebase Verification Notes

Checking the live `sase-core` and `sase` repositories surfaced additional files beyond
the report's summary that must stay in lockstep:

- `sase-core` `crates/sase_core/src/fleet_owner_facts.rs` defines its own
  `normalize_plan_tier` (line 129) and `plan_status` (line 345) for remote fleet rows;
  `crates/sase_core/src/agent_cleanup/planner.rs` maintains `DISMISSABLE_STATUSES` (line
  41); `crates/sase_core/src/escalation_incident/transition.rs` exhaustively matches
  `EscalationTrigger` (line 368); and `crates/sase_core/src/capability_rung/decision.rs`
  computes `capability_policy_digest` (line 62). All are covered in
  `core-policy-runtime`.
- In `sase-core`, `crates/sase_core/src/artifact_ref/kinds.rs` maps `attachment:` to
  `ArtifactRefKindWire::Document { role: "attachment" }`, confirming that matching
  `File` plus non-forbidden `Document { role }` natively allows `research:`, custom
  `<doc>:`, and `attachment:`.
- In `sase`, adding `escalation.floors.legend_plan` to `src/sase/default_config.yml`
  requires updating `src/sase/config/escalation.py`, `src/sase/config/sase.schema.json`,
  and regenerating `src/sase/footprint/catalog.jsonl` via
  `tools/sync_footprint_catalog`.
- Exact module paths verified in `sase`: `src/sase/plan_style.py`,
  `src/sase/plan_approval_choices.py`, `src/sase/bead/plan_archive_doctor.py`,
  `src/sase/scripts/validate_committed_plans.py`,
  `src/sase/agent_session_plan_preview.py`, `src/sase/_plan_archive_approval.py`,
  `src/sase/ace/tui/modals/approve_options_modal.py`,
  `src/sase/ace/tui/modals/bead_preview_render.py`,
  `src/sase/ace/tui/widgets/artifacts/beads_rendering.py`, and
  `src/sase/ace/tui/models/_agent_associated_plan_summary.py`.
- All `epic_plan` gate helpers (`_plan_gate_envelope.py`, `_plan_approval_response.py`,
  `_plan_gate_command.py`, `plan_gate_turn/create.py`,
  `notification_gates/approval_projection.py`,
  `notification_gates/kind_validation/plan.py`, `notification_gates/adapter_plan.py`,
  and `_notification_plan_gate_load.py`) currently infer `tier` from
  `kind == "epic_plan"` and must instead read `payload["authored_tier"]` /
  `action_data["plan_tier"]` with `"epic"` fallback for legacy bundles.

---

## Phase 1: `core-plan-schema`

Open the linked `sase-core` repository via
`sase repo open sase-core -r "Implement PlanTier::Legend validation and plan discovery"`.
Read its `AGENTS.md` before editing. Never add names to `crates/sase_core/src/lib.rs`
root `pub use` or `crates/sase_core_py/src/prelude.rs`.

### 1.1 `crates/sase_core/src/plan/validate.rs`

1. **Tier enum & field tables:**
   - Extend `PlanTier` with `Legend` (`"legend"`), update `PlanTier::parse` error text
     (`tale`, `epic`, or `legend`), and add `fn is_multi_phase(self) -> bool`
     (`matches!(self, Self::Epic | Self::Legend)`). Replace binary
     `self.tier == PlanTier::Epic` behavioral checks with `self.tier.is_multi_phase()`.
   - Add
     `const LEGEND_FIELDS: &[&str] = &["phases", "research", "patch", "changespec", "bug_id", "parent_bead"];`
     and allow `research` as an inert warning field (`research-inert-field`) on `tale`
     and `epic` so downgrading a draft legend to an epic is frictionless.
   - Keep `size` and `expect_commit` forbidden at top level on `legend`
     (`legend-inert-field`). Unknown keys (`epic_count`, `legend_bead_id`, etc.) remain
     hard errors (`unknown-key`).
2. **Additive `ValidatedPlanWire.research`:**
   - Add
     `#[serde(default, skip_serializing_if = "Vec::is_empty")] pub research: Vec<String>`
     to `ValidatedPlanWire`. Because non-legend plans omit the key when empty,
     `PLAN_WIRE_SCHEMA_VERSION` remains `3`.
3. **Frontmatter schema metadata (`plan_frontmatter_schema`):**
   - Update `tier` field type to `"tale | epic | legend"`.
   - Accept `"legend"`, emitting `research` (required, string or 1–5 list), `phases`
     (required, >= 2 `xlarge` phases), `phases[].description` (required on legend), and
     multi-phase metadata (`patch`, `bug_id`, `parent_bead`, `model`, `decisions`,
     `links`).
4. **Legend phase rules:**
   - Count phases whose normalized `size == "xlarge"`. If `< 2`, emit
     `legend-too-few-xlarge-phases` (_"found N xlarge phase(s); legend plans coordinate
     at least 2 child epics — use `tier: epic` or declare >= 2 `xlarge` phases"_) with
     severity `error` in `Authoring` and `Archived` modes, `warning` in `Launch` mode.
   - Require a non-empty `phases[].description` on every phase of a legend
     (`legend-phase-description-missing`), `error` in `Authoring`/`Archived`, `warning`
     in `Launch`.
5. **Layer-1 deterministic offline `research:` syntax & kind validation (zero plugin
   coupling):**
   - Require `research` on `PlanTier::Legend` (`required-missing` if absent). Accept
     either a non-empty string scalar or a list of 1–5 unique non-empty strings
     (`research-empty`, `research-too-many`, `research-duplicate`), normalized into
     `Vec<String>`.
   - Reject leading `@` (`research-at-prefix`), placeholder tokens (`TBD`, `TODO`,
     `none`, `n/a`, `<...>`, `research-placeholder`), fragments on unsupported kinds,
     and absolute paths, `~/`, or `..` segments (`research-unsafe-path`).
   - For entries containing `:` (excluding URLs if permitted below), parse via
     `crate::artifact_ref::parse_artifact_ref`:
     - Accept `ArtifactRefKindWire::File` and `ArtifactRefKindWire::Document { role }`
       when `canonical_role` is **not** in `{"plan", "plans", "chop", "job"}` (this
       natively permits `research:`, custom `<doc>:`, and `attachment:` without naming
       any plugin).
     - Reject `plan:`/`plans:`, `chop:`/`job:`, and all operational kinds (`bead:`,
       `stitch:`, `commit:`, `patch:`, `goal:`, `agent:`, `tool:`, `chat:`, `bug:`) with
       `research-kind-not-allowed`.

> [!decision] research_locators = refs_and_paths In `validate.rs`, accept entries
> without `:` as clean repo-relative file paths (no leading `/`, no `~/`, no `..`,
> non-empty relative path such as `docs/research/foo.md`). Reject `http://` and
> `https://` URLs with `research-url-not-allowed` (_"cite a resolvable artifact
> reference or repo-relative file path; place external URLs in the plan body"_).

> [!decision] research_locators = refs_only In `validate.rs`, require every `research:`
> entry to parse as a canonical non-plan artifact ref (`<kind>:<arg>`); reject bare file
> paths (`research-path-not-allowed`) and `http(s)://` URLs
> (`research-url-not-allowed`).

> [!decision] research_locators = allow_urls In `validate.rs`, accept clean
> repo-relative file paths (no leading `/`, `~/`, or `..`) and well-formed `http://` or
> `https://` URLs alongside canonical non-plan artifact refs.

### 1.2 `crates/sase_core/src/plan/read.rs` & Bindings

- Update `plan_kind_from_tier` (line 302) to match
  `Some(tier) if tier == "tale" || tier == "epic" || tier == "legend" => tier`, so
  `read_plans` and `search_plans(..., kinds=Some(&["legend"]))` classify and filter
  legend plans natively.
- Add unit tests in `crates/sase_core/src/plan/validate.rs` and `read.rs`, plus PyO3
  round-trip tests in `crates/sase_core_py/src/plans/` covering valid legend plans
  (scalar and list `research:`, mixed `xlarge` + support phases), every new diagnostic
  code, `research-inert-field` on `tale`/`epic`, `plan_frontmatter_schema("legend")`,
  and `read_plans` / `search_plans` with `kind = "legend"`.
- Verify with `sase tool run check` in `sase-core` (never bare `cargo`).

---

## Phase 2: `core-policy-runtime`

Open the linked `sase-core` repository via
`sase repo open sase-core -r "Implement legend autonomy, escalation floor, phase close guard, statuses, and stats"`.
Read its `AGENTS.md` before editing. Zero file overlap with `core-plan-schema`.

### 2.1 Autonomy (`crates/sase_core/src/autonomy/`)

- `evaluate.rs`: Add `"legend_plan"` to `PRIVILEGED_KINDS` so `evaluate()` always
  returns `outcome: "ask", rule: "not_auto_allowable"` without changing
  `canonical_policy_json` digests. In `fleet_auto_approved`, map
  `Some("legend") => "legend_plan"` (so `fleet_auto_approved` always returns `false` for
  legend plans regardless of legacy `approve`/`action` flags).
- `sentences.rs`: Add `"legend_plan" => "legend"` in `auto_subject` and
  `"legend_plan" => "legend plan"` in `ask_subject`.

### 2.2 Capability Rung & Escalation Floor (`crates/sase_core/src/capability_rung/` & `escalation_incident/`)

- `capability_rung/wire.rs`: Add `EscalationTrigger::LegendPlan` (`"legend_plan"`) and
  `#[serde(default)] pub legend_plan: Option<String>` on `CapabilityFloorsWire`
  (additive, keeping `CAPABILITY_RUNG_WIRE_SCHEMA_VERSION = 1`).
- `capability_rung/decision.rs`: Map
  `EscalationTrigger::LegendPlan => policy.floors.legend_plan.as_deref()` in
  `floor_for`, and include `:l:{}` in `capability_policy_digest`
  (`floors=q:{}:t:{}:e:{}:l:{}:s:{}:v:{}`) so legend floor changes deterministically
  alter the digest.
- `escalation_incident/transition.rs`: Add `EscalationTrigger::LegendPlan` to the
  `EscalationTriggerClass::SessionBoundary` arm of `escalation_trigger_class`.

### 2.3 Phase Delegated Auto-Close `Done` Guard (`crates/sase_core/src/bead/mutation/close_remove.rs`)

- In `close_one_and_delegated_parent` (lines 688–712), remove the
  `delegated_task_parent &&` condition on both the `!delegated_child_done` early return
  (line 695) and the
  `children.iter().any(|c| c.issue_type == IssueTypeWire::Plan && c.resolution == Some(BeadResolutionWire::Done))`
  check (line 705). Both `IssueTypeWire::Phase` and `delegated_task_parent` now
  auto-close as `Done` (`"delegated work landed"`) **only** when the closing child
  `Plan` resolves `Done` and at least one child `Plan` resolved `Done`. Closing a child
  epic as `Canceled` or `Superseded` leaves its parent `Phase` open.
- Check existing `close_remove` tests and add explicit unit tests confirming `Canceled`
  and `Superseded` child epics do not close their parent `Phase`, while `Done` child
  epics still auto-close it.

### 2.4 Agent Statuses, Cleanup, & Fleet Owner Facts

- `crates/sase_core/src/agent_archive/status.rs`: Add `"LEGEND CREATED"` to `"Done"`,
  `"LEGEND"` to `"Stopped"`, `"LEGEND APPROVED"` to `"Running"`, and
  `canonical_status == "LEGEND FAILED"` to `"Failed"`.
- `crates/sase_core/src/agent_cleanup/planner.rs`: Add `"LEGEND CREATED"` to
  `DISMISSABLE_STATUSES`.
- `crates/sase_core/src/fleet_owner_facts.rs`:
  - Update `normalize_plan_tier` (line 129) to accept `"tale" | "epic" | "legend"`.
  - Update `plan_status` (line 345): map `plan_tier == Some("legend")` to `"LEGEND"`
    when pending review (`plan_submitted && !auto_approved`), `"LEGEND APPROVED"` when
    approved with `plan_action == Some("epic")`, and `"LEGEND FAILED"` when
    `plan_action == Some("epic_failed") | Some("legend_failed")` and
    `plan_tier == Some("legend")`.

### 2.5 Project Stats (`crates/sase_core/src/project_stats/`)

- `wire/response.rs`: Add `#[serde(default)] pub plans_legend: Option<u64>` to
  `ProjectStatsOutputWire`, `ProjectStatsPlanCountsWire`, and `ProjectStatsModelWire`
  (keeping `PROJECT_STATS_WIRE_SCHEMA_VERSION = 1`).
- `plans.rs`: Bump `PLANS_CACHE_SCHEMA_VERSION` from `3` to `4`; add `PlanTier::Legend`;
  count `"legend"` separately in `measure()` and `combine()` instead of falling into the
  `_ => Tale` wildcard.
- `aggregate.rs`: Add `legend: u64` to attribution buckets, populate `plans_legend` on
  output/model rows, and include `plans_legend` in total-consistency checks
  (`plans_committed == plans_epic + plans_tale + plans_legend`).
- Add unit tests across `autonomy`, `capability_rung`, `escalation_incident`,
  `close_remove`, `agent_archive/status`, `agent_cleanup`, `fleet_owner_facts`,
  `project_stats`, and `sase_core_py`.
- Verify with `sase tool run check` in `sase-core`.

---

## Phase 3: `host-tier-foundation`

Runs in `sase` after both `sase-core` phases land. Establishes the shared Python tier,
presentation, validation, archiving, config, and status foundation so all four Wave 3
slices execute in parallel with zero file overlap.

1. **Ratchet `sase-core` pin:**
   - Run `just ratchet-core-revision` (updating `sase-core-revision.txt`) and ensure the
     local editable `sase_core_rs` wheel is rebuilt against the landed `sase-core`
     commits per `docs/contribute/rust-backend.md`.
2. **Tier & presentation primitives:**
   - `src/sase/sdd/plan_tiers.py`: Set `PLAN_TIERS = ("tale", "epic", "legend")`; add
     `is_multi_phase_tier(tier: object) -> bool` returning
     `normalize_plan_tier(tier) in {"epic", "legend"}`.
   - `src/sase/plan_tier_presentation.py`: Widen
     `PlanTierValue = Literal["tale", "epic", "legend"]`; add
     `"legend": _PlanTierPresentation(label="Legend", accent_color="#FF8700")` plus a
     shared glyph property/constant (`"✵"` for legend, `"▤"` for tale/epic).
   - `src/sase/plan_style.py`: Add `"legend": "#FF8700"` to `KIND_STYLES`.
   - `src/sase/plan_approval_choices.py`: Widen
     `PlanApprovalTier = Literal["tale", "epic", "legend"]`,
     `PlanApprovalModalChoice = Literal["approve", "tale", "epic", "legend"]`, and
     `PlanApprovalCliKind = Literal["approve", "commit", "epic", "legend", "tale"]`.
3. **Validation, summary, properties, archive, & committed-plan CI:**
   - `src/sase/sdd/plan_validate.py`: Add `research: tuple[str, ...] = ()` to
     `_ValidatedPlan` (rehydrated from `payload.get("research") or ()`); update
     docstrings/validation callers for `"legend"`.
   - `src/sase/sdd/plan_summary.py`: Replace `tier != "epic"` with
     `not is_multi_phase_tier(tier)`. Add `epic_phase_count: int = 0`
     (`size == "xlarge"`) and `support_phase_count: int = 0` (`size != "xlarge"`) plus
     `primary_research: str | None = None` / `research_count: int = 0` on
     `_PlanCountsSummary`, and encode/decode additive `action_data` keys
     `plan_epic_phase_count` and `plan_research` (total/non-raising decoding preserved
     for render paths).
   - `src/sase/sdd/plan_properties.py`: Insert `"research"` directly after `"goal"` in
     `PLAN_PROPERTY_ORDER`.
   - `src/sase/sdd/plan_archive.py`: Widen
     `PlanTier = Literal["tale", "epic", "legend"]` and preserve `"legend"` (never
     coerce to `"epic"`).
   - `src/sase/sdd/committed_plan_validation.py` &
     `src/sase/scripts/validate_committed_plans.py`: Accept `"legend"` in offline
     Layer-1 `mode="archived"` validation (never invoke plugin or live sidecar
     resolution in CI); update pre-cutover error text to list
     `'tale', 'epic', or 'legend'`.
   - Migrate binary `tier == "epic"` checks in `src/sase/sdd/_plan_display_models.py`,
     `_plan_display_loading.py`, `_plan_display_rendering.py`,
     `plan_decision_handoff.py`, and `src/sase/_plan_archive_approval.py` to
     `is_multi_phase_tier(...)`. In `_plan_display_rendering.py`, render the `research`
     metadata row and prefix `xlarge` epic-seed phases with `✵` (in `#FF8700`) and
     non-`xlarge` support phases with `◆` on legend plans.
4. **Escalation config, schema, & footprint catalog:**
   - `src/sase/default_config.yml`: Add `legend_plan: "@xlarge"` under
     `escalation.floors:`.
   - `src/sase/config/escalation.py`: Add `legend_plan: str | None = "@xlarge"` to
     `EscalationFloors`, config loader, and wire serializer.
   - `src/sase/config/sase.schema.json`: Add `legend_plan` property under
     `escalation.floors`.
   - Run `tools/sync_footprint_catalog` to update `src/sase/footprint/catalog.jsonl`
     cleanly.
5. **Shared agent status buckets:**
   - `src/sase/agent/status_buckets.py`: Add `PENDING_LEGEND_STATUS = "LEGEND"`,
     `LEGEND_APPROVED_STATUS = "LEGEND APPROVED"`,
     `LEGEND_FAILED_STATUS = "LEGEND FAILED"`; set
     `PENDING_PLAN_REVIEW_STATUSES = (PENDING_LEGEND_STATUS, PENDING_EPIC_STATUS, PENDING_TALE_STATUS, PENDING_PLAN_STATUS)`;
     add `LEGEND_FAILED_STATUS` to `PLAN_EXECUTION_FAILED_STATUSES` and
     `LEGEND_APPROVED_STATUS` to `HANDOFF_SETTLED_STATUSES`,
     `RUNNING_DISPLAY_ALIAS_STATUSES`, and `ACTIVE_AGENT_STATUSES`.
   - `src/sase/core/agent_cleanup_wire.py`: Add `"LEGEND CREATED"` to the dismissable
     status mirror.
6. **Tests:** Add unit tests covering `plan_tiers`, `plan_tier_presentation`,
   `plan_validate` (`sase-1yx`-shaped legend fixture), `plan_summary` codec round-trips,
   `committed_plan_validation` offline CI mode, `escalation` config defaults, and
   `status_buckets`. Run `sase tool run check` (`just check`).

---

## Phase 4: `proposal-gates-autonomy`

Owns proposal-time host validation, anti-self-creation, nesting ban, `@xlarge`
escalation routing, shared `EpicApproval` gate transport, and human-only autonomy
enforcement.

### 4.1 Layer-2 Host `research:` Resolution & Anti-Self-Creation (`src/sase/sdd/plan_research_host.py`)

Create `src/sase/sdd/plan_research_host.py` and wire it into
`src/sase/main/_plan_propose_validation.py::validate_plan_text` (runs only in
authoring/`sase plan propose`, **never** in CI `mode="archived"`):

- **Existence & readability:**
  - For `<kind>:<arg>` artifact refs, verify `<kind>` is registered in
    `parsable_artifact_ref_kinds()` (`legend-research-unknown-kind`) and
    `resolve_cli_reference(entry)` resolves to a readable non-empty UTF-8 document with
    `status in {"exact", "drifted", "vcs_backed"}` (`legend-research-unresolved`).
  - For repo-relative paths (when allowed by `research_locators`), verify
    `(workspace_root / entry).is_file()` and non-empty UTF-8
    (`legend-research-missing-file`).
  - For `http(s)://` URLs (only if `research_locators = allow_urls`), skip offline
    filesystem resolution.
- **Anti-self-creation & audited-read guard:**
  - Inspect dirty/untracked paths in the primary workspace and any repos opened in the
    current agent run (via `sase repo log` / git status), plus same-turn
    `file:explicit:` snapshots created by the proposing agent.
  - When running inside an agent turn (`SASE_ARTIFACTS_DIR` / `SASE_AGENT` present),
    also check the session/handoff chain's recorded `ArtifactReadEvent`s for each
    artifact-ref `research:` entry (skip the read-log check for direct human CLI runs).

> [!decision] research_enforcement = strict Emit hard errors
> `legend-research-self-created` (_"Legend plans require pre-existing research; do not
> create or modify the research artifact in the planning turn"_) and, for unread
> artifact refs in agent turns, `legend-research-unread` (_"Read the research artifact
> with `sase artifact read <ref> \"<reason>\"` before proposing a legend"_).

> [!decision] research_enforcement = no_self_create Emit hard error
> `legend-research-self-created` on same-turn created or modified research
> files/snapshots, and omit the agent-turn `ArtifactReadEvent` check.

> [!decision] research_enforcement = advisory Emit `warning`-severity diagnostics
> (`legend-research-self-created`, `legend-research-unread`) instead of blocking
> `sase plan propose`.

### 4.2 Nesting Ban & Escalation Floor Routing

- In `src/sase/main/plan_propose_handler.py`:
  - Reject `tier: legend` when the proposing agent's active bead resolves to a `phase`
    or `plan` bead (`legend-nested-not-allowed`, allowing top-level or `task`-bead
    parents only). Also reject explicit frontmatter `parent_bead` pointing to a `phase`
    or `plan` bead.
  - Map `target_tier == "legend"` to `plan_trigger = "legend_plan"` when calling
    `stage_plan_handoff(...)`.
- Update all plan escalation trigger lists to include `"legend_plan"`:
  - `src/sase/agent/_escalation_stage_plans.py` (`PLAN_TRIGGERS`, label
    `"legend plan"`),
  - `src/sase/agent/escalation_adopt.py` (`PLAN_ESCALATION_TRIGGERS`),
  - `src/sase/agent/_escalation_publish_orchestrator.py` (`_PLAN_TRIGGERS`),
  - `src/sase/scripts/sase_chop_escalation_chop.py`,
  - `src/sase/ace/tui/models/agent_escalation_presentation.py` (`_BOUNDARY_TRIGGERS` and
    trigger check).

### 4.3 Shared `EpicApproval` Gate Transport, Strict `authored_tier` Pinning, & Autonomy

- `src/sase/_plan_gate_shared.py` & `src/sase/_plan_gate_metadata.py`:
  - Widen `PlanGateTier = Literal["tale", "epic", "legend"]`.
  - Fix `recorded_auto_covers_plan` (line 136): explicitly return `False` when
    `tier == "legend"` (never fall into the unknown-tier `return True` fallback).
  - In `plan_auto_covers_tier`, route `tier == "legend"` to `kind = "legend_plan"`
    (always `False` even on fallback).
  - Update `plan_gate_query`, `plan_gate_option_ids` (use `is_multi_phase_tier`),
    `plan_gate_edit_operation` (`"Edit legend plan"` for legend),
    `plan_gate_option_label` (`"Legend"` for approve on legend), and
    `plan_gate_option_icon` (`"✵"` for approve on legend).
- `src/sase/plan_gate.py`:
  - Accept `"legend"` in `build_plan_approval_gate_spec`. Keep `"kind": "epic_plan"`,
    set `payload["authored_tier"] = "legend"`, add `"legend"` tag /
    `"Legend ready for review: ..."` note, include `plan_tier = "legend"`,
    `plan_research`, and `plan_epic_phase_count` in `action_data` via
    `encode_plan_counts`, and set `primary_branch = [PLAN_APPROVE_OPTION_ID]`,
    `groups = []`.
- Update `authored_tier` extraction (reading `payload.get("authored_tier")` with
  `"epic"` fallback for legacy `epic_plan` envelopes) in:
  - `src/sase/_plan_gate_envelope.py`, `src/sase/_plan_gate_command.py`,
    `src/sase/_plan_approval_response.py`,
  - `src/sase/notification_gates/kind_validation/plan.py` (accept
    `authored_tier in {"epic", "legend"}` on `epic_plan`, and pin options, groups, edit
    op, gate turn, and decisions strictly to `authored_tier`),
  - `src/sase/notification_gates/adapter_plan.py` (`validate_plan_edited_resource` reads
    `payload["authored_tier"]` from `request.json` so `e` edits cannot downgrade or drop
    `research:` / `< 2` `xlarge` phases),
  - `src/sase/notification_gates/approval_projection.py` (`LEGEND REJECTED`,
    `LEGEND FAILED`, etc.),
  - `src/sase/plan_gate_turn/create.py`: read `authored_tier` from `spec["payload"]` /
    `meta`, and add the `"legend"` branch to `plan_gate_turn_block`
    (`pending_status: "LEGEND"`, `settled_status: "LEGEND APPROVED"`,
    `accent: "#FF8700"`, and terminal branches `LEGEND REJECTED`, `LEGEND TIMED OUT`,
    `LEGEND CANCELLED`, `LEGEND FAILED`).
- `src/sase/notification_gates/service_evaluation.py` & `src/sase/autonomy/cli_log.py`:
  - When `adapter.kind == "epic_plan"` and
    `spec.payload.get("authored_tier") == "legend"`, evaluate and log autonomy under
    `gate_kind = "legend_plan"`.
  - Add `"legend_plan"` to `LOG_KIND_CHOICES` in `src/sase/autonomy/cli_log.py`.

### 4.4 Non-`xlarge` Legend Phase Proposing a Child `epic`

Resolve the proposing agent's active phase bead and parent plan tier (via
`cached_plan_tier` on the parent epic plan):

> [!decision] non_xl_child_epic = park_review When a non-`xlarge` phase bead whose
> parent plan has `tier: legend` proposes `tier: epic`, allow the proposal (nested under
> that supporting phase, keeping it outside the legend's promised `xlarge` epic
> denominator) and force human review by declining auto-execution in `adapter_plan.py` /
> `service_evaluation.py` (recording a clear policy note that unplanned legend expansion
> requires human approval, even under `epic_phase: standard`).

> [!decision] non_xl_child_epic = auto_allowed Allow `tier: epic` proposals from
> non-`xlarge` legend phases nested under that phase and evaluate them under the normal
> configured `autonomy.roles.epic_phase` profile without forcing human review.

> [!decision] non_xl_child_epic = reject Reject `tier: epic` proposals in
> `plan_propose_handler.py` when the proposing agent's active bead is a non-`xlarge`
> phase of a `tier: legend` plan (`legend-non-xlarge-child-epic-forbidden`), instructing
> the worker to propose a `tier: tale` or escalate scope.

- Add thorough unit tests for all guardrails, escalation staging, gate validation/edits,
  autonomy evaluation, and non-XL child-epic handling. Run `sase tool run check`.

---

## Phase 5: `beads-archive-links`

Owns archiving/launch preservation, automatic `derives-from` research links,
`sase bead read` research display, legend phase prompts, and `sase_clan_summary_epic.py`
live progress breakdown.

1. **Preserve `tier: legend` through archiving and bead launch (Landmine 1):**
   - Audit and update `src/sase/bead/cli_work_from_plan.py` (line 106),
     `cli_work_from_plan_helpers.py` (line 77), `_cli_work_from_plan_transaction.py`,
     `cli_work_from_plan_render.py`, `epic_from_plan.py` (line 102), and
     `src/sase/bead/plan_archive_doctor.py`: read the file's actual authored tier via
     `read_plan_tier(source_path)` (validating multi-phase tier `"epic"` or `"legend"`,
     passing that tier to `validate_plan_file(..., mode="launch")` and
     `archive_plan_file(..., tier=authored_tier)`), while continuing to materialize
     `IssueType.PLAN` + `BeadTier.EPIC` beads unchanged.
   - Update `src/sase/bead/epic_launch.py` (line 229) so the launch monitor sets
     `stop_status = "LEGEND CREATED"` when launching a `tier: legend` plan (and
     `"EPIC CREATED"` for `"epic"`).
2. **Automatic `derives-from` research lineage
   (`decisions:machine-link-writes-off-primary`):**
   - Add `src/sase/artifact_links/derive/_plan_research.py` (mirroring
     `_plan_implements.py`) and register it in
     `src/sase/artifact_links/derive/_entry.py`.
   - For every plan document whose frontmatter has `research:` (scalar or list), emit
     `DerivedLinkCandidate(source_ref=document.ref, relation="derives-from", target_ref=canonical_ref, description="derived from the plan's `research:` frontmatter field")`
     for each canonicalizable `<kind>:<arg>` entry (skipping bare repo-relative file
     paths or URLs without canonical artifact refs, and deduplicating against explicit
     `links:` entries). Writes flow through the existing hidden-clone machine write
     lane.
3. **`sase bead read` `RESEARCH` section (`src/sase/bead/cli_detail_sections.py`):**
   - When an epic bead's linked plan has `tier: legend`, render
     `Tier: epic (legend plan)` in metadata and add a `RESEARCH` section listing its
     `research:` references.
   - On every child `phase` bead whose parent epic's plan has `tier: legend`, render the
     same `RESEARCH` section directly beneath `EPIC PLAN` so every `xlarge` child-epic
     planner sees the governing research ref on its first `sase bead read`.
4. **Legend phase prompt guidance (`src/sase/bead/work_prompt.py`):**
   - Keep `autonomy.roles.epic_phase` and `autonomy.roles.epic_land` strictly
     authoritative (never override a stricter user profile like `manual`).
   - In `render_multi_prompt`, when the parent plan has `tier: legend`, add one concise
     tier-aware guidance line on `xlarge` phase segments noting that the phase owns one
     commissioned child epic of a legend (pointing to `RESEARCH` in `sase bead read`),
     while permitting a `tale` fallback if earlier phases already covered most of the
     scope.
5. **Clan summary (`src/sase/scripts/sase_clan_summary_epic.py`):**
   - Detect `authored_tier == "legend"` from the loaded plan display or linked epic plan
     file.
   - Switch header to `✵ LEGEND · <bead-id>` in `bold #FF8700`, display the `Research:`
     row beneath the goal, and render the live breakdown
     **`X/Y epics landed · A/B support done`** above the phase/child-epic rollup:
     - `Y` = direct phases of the legend whose `size == PhaseSize.XLARGE`; `X` = those
       `xlarge` phases closed with `resolution == Done`.
     - `B` = direct non-`xlarge` phases of the legend; `A` = those support phases closed
       with `resolution == Done`.
     - Incidental child epics created under non-`xlarge` supporting phases (e.g., a
       `large` `Rails` phase) render nested under their supporting phase without
       inflating `Y`.
6. **Tests:** Add unit tests covering `archive_plan_file` + `work_from_plan_file` tier
   preservation, `_plan_research.py` derivation & dedup, `sase bead read` on legend +
   child phase beads, `work_prompt` legend guidance, and `sase_clan_summary_epic` with a
   `sase-1yx`-shaped fixture (4 `xlarge` + 7 support + 1 incidental sub-epic under a
   `large` support phase). Run `sase tool run check`.

---

## Phase 6: `tui-review-and-panes`

Owns all TUI surfaces for `tier: legend`. Follow `tui_perf.md` strictly (no synchronous
disk I/O or subprocesses on the UI thread or Textual's serial pump; cache disk reads by
mtime off-thread) and `ace.md` (`BOX_WIDTH = 57` / `CONTENT_WIDTH = 50` for help modal
boxes; conditional footer keybinding rules).

### 6.1 `✵ Legend Review` Modal (`PlanApprovalModal` & `ApproveOptionsModal`)

- `src/sase/ace/tui/actions/agents/_notification_plan_gate_load.py`: Detect
  `authored_tier == "legend"` from `payload` / `action_data["plan_tier"]` and pass
  `default_choice="legend"` plus legend summary metadata (research refs, `xlarge` count,
  support count, wave count, effective `autonomy.roles.epic_phase` policy label) into
  `PlanApprovalModal`.
- `src/sase/ace/tui/modals/plan_approval_modal.py`, `plan_approval_modal_view.py`,
  `plan_approval_modal_controls.py`, `plan_approval_footer.py`,
  `plan_approval_results.py`, `approve_options_modal.py`:
  - Switch modal header from `Epic Review` to **`✵ Legend Review`** in `bold #FF8700` +
    provider badge.
  - Render a compact subheader showing `∴ Research: <primary_ref>` (`+N more` when
    multiple), **`N epics (XL) · M support phases · W waves`**, and
    **`Child epics: auto (<profile>)`** vs **`Child epics: ask (<profile>)`** read from
    `autonomy.roles.epic_phase`.
  - Render verdict summary `→ Launch legend · N epics (XL) + M support phases · ...` and
    primary button `[Enter: ✵ Legend]`.

> [!decision] modal_research_preview = yes Add a conditional `R` binding (`R: Research`)
> on `PlanApprovalModal` active only when the plan declares `research:`. Pressing `R`
> resolves and loads the research artifact off-thread (`asyncio.to_thread` / pump-free
> worker, using the generic artifact-ref resolver or workspace-relative path) and pushes
> `PreviewPanelModal` over `PlanApprovalModal`; closing with `Esc`/`q` returns to the
> exact scroll offset and in-progress decision draft.

> [!decision] modal_research_preview = no Omit the `R` keybinding and
> `PreviewPanelModal` integration in `PlanApprovalModal`; show the `∴ Research:`
> reference as read-only text in the subheader.

### 6.2 Notification Inbox & Toasts

- `src/sase/ace/tui/modals/notification_modal_constants.py`: Update
  `notification_icon_for_action_data` and `notification_action_badge` to inspect
  `action == "EpicApproval" and action_data.get("plan_tier") == "legend"` and return
  `"📜"` and `"[legend]"` styled in `bold #FF8700` (using high-contrast selection
  foreground on highlighted blue `#205EA6` rows and explicit text so `NO_COLOR` remains
  clear).
- `src/sase/ace/tui/actions/agents/_toasts.py` & `_agent_enter_labels.py`: Render
  `Legend ready for @<agent>: <filename>` with `N epics (XL) · M support · W waves` in
  toasts/desktop alerts, and `"Review legend plan"` for Enter labels when
  `plan_tier == "legend"`.

### 6.3 `Artifacts ▸ Plans` Pane

- `src/sase/ace/tui/widgets/artifacts/plans_rendering.py`, `plans_detail.py`,
  `plan_filter_bar.py`, `plans_filtering.py`, `plans_data*.py`:
  - Style tier labels across all three tiers using
    `plan_tier_presentation(tier).rich_style` (`tale` gold `#FFD75F`, `epic` purple
    `#AF87FF`, `legend` mythic orange `#FF8700`).
  - Prefix active/archived legend rows with `✵ ` in `bold #FF8700`; on narrow panes
    (`< 80` cells), shed wave count and age before eliding the title; on highlighted
    selection rows (`#205EA6`), use the selection's high-contrast foreground token while
    keeping `✵` and `legend` explicit.
  - Add `"legend"` to `tier:` filter completions (`tier:legend`) and `by_kind` grouping
    (`Proposals ▸ Legend`, `Active plans ▸ Legend`, `Archive ▸ Legend`).

### 6.4 `Artifacts ▸ Beads` Pane, Bead Preview, & Agents Tab

- `src/sase/ace/tui/widgets/artifacts/bead_plan_links.py`: Add
  `plan_tier: str | None = None` to `BeadPlanLink`, populated off-thread inside
  `build_bead_plan_links` via `cached_plan_tier(resolved.path)` (zero UI-thread disk
  I/O).
- `src/sase/ace/tui/widgets/artifacts/beads_rendering.py` &
  `src/sase/ace/tui/modals/bead_preview_render.py` (`models/bead_preview.py`): Render
  `✵ legend` on legend-backed epic rows in the Beads list and `✵ LEGEND` + `Research:`
  in Bead Preview and detail views.
- Agents tab & status rendering: Update
  `src/sase/ace/tui/models/{agent_status,_agent_loader_normalization,_agent_status_apply,_agent_associated_plan_summary}.py`,
  `src/sase/ace/tui/models/_loaders/_meta_enrichment_status.py`,
  `src/sase/ace/tui/actions/agents/{_loading_helpers,_revive_artifacts}.py`,
  `src/sase/ace/tui/widgets/prompt_panel/_workflow_render.py`,
  `src/sase/core/dismissed_agent_completion.py`, and
  `src/sase/agent_session_plan_preview.py` to recognize `LEGEND`, `LEGEND APPROVED`,
  `LEGEND CREATED`, and `LEGEND FAILED` (styling legend statuses with `#FF8700` /
  `#5FD7AF` / `#FF5F5F` symmetrically with `EPIC*`).
- Help modal (`src/sase/ace/tui/modals/help_modal/`): Document `tier:legend` (and `R`
  research preview if `modal_research_preview = yes`) respecting `BOX_WIDTH = 57` /
  `CONTENT_WIDTH = 50` (`ace.md`).
- Add targeted TUI unit tests for modal rendering, `R` preview (when enabled), inbox
  icons/badges, Plans pane filtering/grouping, `BeadPlanLink.plan_tier`, and Agents
  status styling. Run `sase tool run check`.

---

## Phase 7: `cli-stats-skills-docs`

Owns `sase plan` CLI commands, `sase stats` + TUI Statistics tab, `/sase_plan` skill
source template, and the opt-in memory updates. Follow `cli_rules.md` (sorted
options/subcommands, short aliases for every public long option, clear colored output)
and `generated_skills.md` (commit skill templates first; do not deploy chezmoi from an
unlanded tree).

1. **`sase plan` CLI subcommands:**
   - `src/sase/main/plan_explain.py`: Add `LEGEND_PLAN_EXPLANATION` documenting
     `tier: legend`, required `research:`, `>= 2` `xlarge` phases, required
     `phases[].description`, human-only review, and a minimal valid example; wire into
     `sase plan validate --explain`.
   - `src/sase/main/parser_plan.py`: Add `"legend"` to `sase plan list -t/--tier`
     choices (`("tale", "epic", "legend")`), update `sase plan approve -k/--kind`,
     `sase plan search -k/--kind`, and `sase plan list` help/examples.
   - `src/sase/main/plan_list_handler.py`, `plan_show_render.py`,
     `plan_search_render.py`, `plan_validate_handler.py`, `plan_approve_cli.py`,
     `plan_approve_pending.py`, `plan_direct_approval.py`: Support `"legend"` across
     `list`, `show` (rendering `Research:` and legend counts/styling via `plan_style`),
     `search --kind legend`, `validate`, and `approve --kind legend` (requiring explicit
     `--kind legend` for legend plans just as epic plans require explicit kind).
2. **Statistics (`sase stats` & TUI Statistics tab):**
   - `src/sase/stats/project/{models,view}.py`,
     `src/sase/stats/{_view_models,_view_builders}.py`,
     `src/sase/stats/render/{tables,card,_text,markdown_card,markdown_models}.py`, and
     `src/sase/ace/tui/modals/statistics_pane_rendering.py`: Wire `plans_legend` /
     `legend_plans` from `sase-core` through view models and render `Legend` counts
     cleanly alongside `epic` and `tale` (showing legend counts whenever measured,
     keeping layout compact when `0`).
3. **Bundled `/sase_plan` skill template (`src/sase/macros/skills/sase_plan.md`):**
   - Document `tier: legend` in step 2 & step 3:
     - When warranted: an upfront, pre-existing research artifact already justifies
       coordinating `>= 2` child epics (`size: xlarge` phases) under one shared goal.
     - Explicit anti-inflation rule: _"Choose the smallest tier that fits; if one epic
       suffices or no fitting pre-existing research exists, write `tier: epic`."_
     - Required fields: `research:` (non-plan artifact ref or permitted locator; never
       create or modify the research file during the planning turn), `>= 2` `xlarge`
       phases, and `phases[].description` on every phase.
   - Preview with `sase skill init --diff` / `--dry-run`; do **not** run
     `sase skill init` to deploy chezmoi from an unlanded branch (`generated_skills.md`
     — deploy only from canonical master after landing).
4. **Opt-in memory updates:**

> [!decision] update_plan_memory = yes Update `sase/memory/sase_sizes.md` (documenting
> `tier: legend` and `xlarge` phases as child-epic seeds in legends) and
> `sase/memory/sase_beads.md` (noting that `tier: legend` plans compile onto
> `IssueType.PLAN` + `BeadTier.EPIC` with `RESEARCH` surfaced in `sase bead read`), then
> run `sase memory init` to regenerate `AGENTS.md`, `CLAUDE.md`, and
> `sase/memory/README.md`.

> [!decision] update_plan_memory = no Do not modify `sase/memory/sase_sizes.md` or
> `sase/memory/sase_beads.md`. If no human reviewed this plan, record a
> `PROPOSED FOLLOW-UP:` note on this phase bead per `/sase_memory_write`; if a human
> reviewer explicitly declined it, file nothing.

- Add unit tests for CLI help/parsing/rendering, `sase stats` legend aggregation, and
  `/sase_plan` skill template generation. Run `sase tool run check`.

---

## Phase 8: `e2e-integration-snapshots`

Runs after all four Wave 3 slices land to verify cross-slice integration and TUI visual
goldens.

1. **End-to-end `sase-1yx`-shaped integration test suite:**
   - Build a fixture modeled on `sase-1yx` (4 `xlarge` build-epic phases, 1 `large`
     supporting `Rails` phase, 6 prep/pilot/go-live phases, 6 waves, pre-existing
     research ref, and an incidental child epic nested under the `large` phase).
   - Exercise end-to-end:
     - `sase plan validate` (authoring + archived offline mode),
     - `sase plan propose` guardrails (rejects `< 2` `xlarge`,
       missing/self-created/unread research, phase-nested legend; escalates
       below-`@xlarge` model to `@xlarge`; parks at human-only `EpicApproval` with
       `authored_tier = "legend"` even under `%auto` / `standard`),
     - `PlanApprovalModal` rendering (`✵ Legend Review`, subheader breakdown, `R`
       preview when enabled, strict `e` edit validation),
     - Approval & archive preserving `tier: legend` + `BeadTier.EPIC` creation +
       `derives-from` research link + `RESEARCH` section in `sase bead read`,
     - Canceled child epic leaving parent `Phase` open (verifying `close_remove.rs`
       guard end-to-end),
     - `sase_clan_summary_epic.py` showing `X/4 epics landed · A/7 support done` without
       inflating the denominator when the `large` support phase spawns a child epic,
     - `sase plan list --tier legend`, `sase plan show`,
       `sase plan search --kind legend`, and `sase stats` legend count.
2. **TUI visual snapshot verification (`tui_screenshot.md`):**
   - Run targeted `just fix-tui-screenshots --check` (and regenerate + inspect any
     affected goldens if styling touched existing plan/notification/bead snapshots,
     proving host-independence by running `just fix-tui-screenshots --check` twice
     including once with `TZ=UTC` exported and verifying zero `unstable` nodes).
3. **Final verification:** Run `sase tool run check` (`just check`) and verify green
   across the integrated tree.

---

## Independent Follow-Ups (Outside This Epic)

The following optional plugin enhancements live in separate repositories and require no
core lockstep (day-1 compatibility is preserved via generic pluggy ref resolution and
`EpicApproval` transport); the epic's land agent should file follow-up task beads for
them after landing:

1. **`sase-research-artifacts`:** Update
   `src/sase_research_artifacts/xprompts/research_plan.md` (rule 7) so `#research/plan`
   can propose `tier: legend` when a research report justifies `>= 2` upfront child
   epics (instead of forcing "plan the first independently landable epic and list the
   rest as follow-ups").
2. **`sase-telegram`:** Inspect `action_data.get("plan_tier") == "legend"` in
   `src/sase_telegram/formatting.py`, `decision_keyboard.py`, `decision_receipt.py`, and
   `gate_completions.py` to render `📜 Legend Review` wording (already works safely via
   `EpicApproval` before this lands).
3. **Post-land generated skills deploy:** After the epic lands on `sase` master, run
   `sase skill init --force` (and `chezmoi apply` if skipped) from a clean merged tree
   per `generated_skills.md` so provider `SKILL.md` files receive the updated
   `/sase_plan` instructions.
