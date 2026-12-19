---
tier: epic
title: Explicit tale coder model routing, validation, and visibility
goal: 'Honor optional top-level `model` on approved tale plans across `%auto`, live
  approval gates, and direct `sase plan approve` while keeping tale `size` restricted
  to `xsmall | small | medium`, guarding cross-tier epic-to-tale conversions, validating
  authored `model` fields against the live catalog, and surfacing tale coder models
  across TUI and CLI review views.

  '
phases:
- id: routing
  title: Tale model routing, cross-tier guard, and directive formatting
  depends_on: []
  size: medium
  description: 'routing: wire `plan.model` in tale follow-up routing, strip epic land
    `model` on epic-to-tale downgrade, remove the direct-approval `@medium` fallback
    swallow, extract shared `%model` directive formatting, and fix `@effort` handling
    in `format_model_directive_value`.'
- id: validation
  title: Host-side authoring and approval-preflight model validation
  depends_on:
  - routing
  size: small
  description: 'validation: validate `plan.model` and `phases[].model` via `classify_model_value`
    during `sase plan validate`, `sase plan propose`, live-gate preflight, and direct
    approval while leaving archived-mode committed-plan sweeps untouched.'
- id: surfaces
  title: TUI and CLI visibility for top-level plan models
  depends_on:
  - routing
  - validation
  size: medium
  description: 'surfaces: display top-level `model` in `PlanDisplay`, `sase plan show`,
    `PlanApprovalModal`, `ApproveOptionsModal` (with `@effort` splitting), and live-gate
    `sase plan approve --dry-run`.'
- id: docs
  title: Authoring guidance, reference docs, and optional skill/memory updates
  depends_on:
  - validation
  size: small
  description: 'docs: update `sase plan validate --explain` tale guidance and five
    reference docs, plus the decision-gated `/sase_plan` skill template and `sase_sizes.md`
    memory template updates.'
decisions:
  update_sase_plan_skill:
    ask: Add tale model routing guidance to the /sase_plan skill template?
    default: false
    why: Keep agent skill instructions unchanged unless requested; --explain covers
      authoring
    answer: true
  update_sase_sizes_memory:
    ask: Add tale model routing guidance to sase_sizes.md?
    default: false
    memory:
    - sase_sizes.md
    answer: true
proposed_by: bbugyi200.athena.research.77.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 08:46:53
status: done
bead_id: sase-204
---

- **PROMPT:** [prompts/202612/tale_explicit_model_routing.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/tale_explicit_model_routing.md)
- **BEAD:** [sase-204](https://github.com/sase-org/sase--beads/blob/main/pages/sase-204/README.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                             | Why                                                                                                                                     |
| ------------ | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/tale_coder_model_routing_and_sizes/tale_coder_model_routing_and_sizes__final.md][1] | Consolidated research report recommending Option A (explicit tale model routing, validation, and visibility) for ^allow-l-and-xl-tales. |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/tale_coder_model_routing_and_sizes/tale_coder_model_routing_and_sizes__final.md

<!-- sase:links:end -->

# Plan: Explicit Tale Coder Model Routing, Validation, and Visibility

## Context and Baseline

This epic implements **Option A** recommended by
`research:202612/tale_coder_model_routing_and_sizes/tale_coder_model_routing_and_sizes__final.md`
for `^allow-l-and-xl-tales`:

- **Keep tale `size` restricted to `xsmall | small | medium`** so `size` keeps one
  universal meaning across tasks, epic phases, and tales (`xsmall | small | medium` =
  single direct-coding turn with commit expectation and no `#plan`; `large | xlarge` =
  plan-first with `#plan`), and express user-requested flagship or pool coders through
  optional top-level `model:` (for example `model: claude/opus@xhigh`,
  `model: "@large"`, `model: "@xlarge"`, or `model: "@xxl"`).
- **Wire, validate, and surface top-level `model:`** in `sase` only. `sase-core` already
  defines, validates, and serializes optional top-level `model` on tales
  (`ValidatedPlanWire.model` -> `_ValidatedPlan.model`), so this epic needs no
  `sase-core` change, wheel release, or `sase-core-revision.txt` bump
  (`decisions:rust-core-required`).
- **Four-tier coder model precedence:**
  1. Explicit `%model`/`%m` embedded in custom coder prompt (`-p`).
  2. Explicit approval-time override (`-m` / TUI picker, excluding `"worker"` sentinel).
  3. Non-converted tale frontmatter `plan.model`.
  4. Size-derived `@<plan.size>` (`@xsmall | @small | @medium`, with missing legacy size
     normalizing to `@medium` in launch mode).
- **Explicit non-goals:** Never auto-inherit the planner's model onto the coder, never
  inject `#plan` or drop `expect_commit` on a tale coder, and add no mechanical
  `model_requested:` quote gate or feature flag (`decisions:corpus-before-mechanism`).

### Governing Decisions Consulted

- `decisions:size-alias-effort-ladder` — flagship models live in `@large` and `@xlarge`
  rather than `@medium`; explicit `model:` lets approved tales target either a specific
  flagship model or a higher-tier pool without collapsing size tiers.
- `decisions:below-floor-strands-escalate` and `decisions:escalation-floors` — generated
  coder `%model` prefixes come from non-typed follow-up prompts, so `policy.pinned`
  remains false (`src/sase/agent/escalation_facts.py:129-132`) and `@xlarge`
  strand-recovery semantics require no escalation-floor changes.
- `decisions:rust-core-required` — Option A stays inside `sase` using the existing
  `sase_core_rs` `plan_validate` and `classify_model_value` bindings.
- `decisions:handoffs-end-through-host-completion` — approval preflight runs before gate
  acceptance and host-owned archive/launch completion.
- `decisions:corpus-before-mechanism` — rejects speculative quote-matching gates where
  optional `model:` already avoids inflation.

### Codebase Verification Notes (Deviations from the Research Report)

Verifying the report's claims against the target repository uncovered four discrepancies
where this plan follows the actual codebase:

1. **Inline `|` / `||` selectors are not executable in `%model` directives.** The report
   proposed accepting `parse_model_alias_selector` compound expressions in host
   validation and quoting them as `%model("...")`. In the actual runtime,
   `normalize_model_directive()` (`src/sase/macro/_directive_values.py:208-224`) peels a
   trailing `@<effort>` with `split_model_effort` (`rfind("@")`), and
   `resolve_model_alias_with_effort()`
   (`src/sase/llm_provider/model_alias_resolution_resolve.py:169-313`) +
   `resolve_launch_selection()` (`src/sase/llm_provider/launch_selection.py:308-335`)
   only invoke `parse_model_alias_selector` on configured alias targets and launch
   settings — never on raw `%model` arguments. Passing
   `%model("claude/opus@xhigh || codex/gpt-6.3-astra@xhigh")` produces
   `LaunchSelection(provider='claude', model='opus@xhigh || codex/gpt-6.3-astra', ...)`
   and fails at invoke time. Consistent with
   `docs/reference/work-units/plan-format.md:28` (_"same syntax as `%model`"_), host
   validation in Phase 2 rejects internal whitespace and inline `|` / `||` selectors
   with an actionable message pointing authors to a configured `@alias` (such as
   `"@xlarge"`) or a single `[provider/]model[@effort]` token. Phase 1 still extracts
   shared `%model(...)` quoting as defense-in-depth for delimiter characters.
2. **`sase plan validate` handler module.** The report named
   `src/sase/main/plan_command_handler.py` (which is only the subcommand dispatcher);
   the actual validate handler is `src/sase/main/plan_validate_handler.py`
   (`handle_plan_validate_command`).
3. **`GateAdapter.preflight_decision` signature.** Today
   `GateAdapter.preflight_decision(self, *, selected_option_ids: Sequence[str])` in
   `src/sase/notification_gates/adapter.py:78` receives only `selected_option_ids` from
   `src/sase/notification_gates/executor.py:232`. Phase 2 extends it with optional
   keyword arguments (`envelope`, `bundle_path`, `input_data`, `option_inputs`) so
   existing direct callers keep working unchanged.
4. **`sase_sizes.md` memory decision default.** Under Option A, the existing sentence in
   `sase/memory/sase_sizes.md` (_"A tale is single-agent direct implementation work, so
   `large` and `xlarge` are invalid tale sizes; work that large belongs in an epic."_)
   remains true, and `sase_sizes.md` already states that an explicit `model` takes
   precedence. Adding guidance for user-requested flagship tale coders is new guidance
   rather than a factual correction, so `update_sase_sizes_memory` defaults to `false`
   with no `corrects:` quote per `/sase_memory_write` and the research-plan memory
   carve-out.

---

## Phase 1 (`routing`): Tale Model Routing, Cross-Tier Guard, and Directive Formatting

### 1.1 Wire `plan.model` in `src/sase/tale_followup_routing.py`

- Introduce a frozen dataclass
  `TaleFollowupModelRoute(directive: str, explicit_model: bool)` and two public helpers
  alongside `validated_tale_followup_model_directive`:
  - `tale_followup_model_route_from_plan(plan: _ValidatedPlan, *, plan_label: str = "plan") -> TaleFollowupModelRoute`:
    validates `plan.size` is non-empty, passes `plan.model` to
    `phase_model_directive_value(plan.model, size=plan.size)` (from
    `sase.bead.work_prompt`), and sets `explicit_model=bool(plan.model)`.
  - `validated_tale_followup_model_route(plan_file: str | Path) -> TaleFollowupModelRoute`:
    runs `require_plan_approval_validation(Path(plan_file).expanduser(), "tale")` and
    delegates to `tale_followup_model_route_from_plan`.
  - Keep `validated_tale_followup_model_directive(plan_file: str | Path) -> str`
    returning `validated_tale_followup_model_route(plan_file).directive`.
- Update module and function docstrings in `src/sase/tale_followup_routing.py` and
  `src/sase/axe/run_agent_exec_plan_accept_models.py` to document `plan.model` taking
  precedence over `@<plan.size>`.

### 1.2 Guard Cross-Tier Epic-to-Tale Conversion

On `tier: epic`, top-level `model` specifies the epic **land agent**
(`src/sase/bead/work_prompt.py:231-235`). When a reviewer downgrades an epic to a tale,
that land model must not leak into the tale coder:

- `src/sase/_plan_approval_protocol.py` (`_validate_plan_for_approval`): when
  `authored_tier == "epic"` and `tier == "tale"`, keep the existing regex-based `tier:`
  replacement (preserving diagnostic line numbers), and when
  `validation.plan is not None` return
  `dataclasses.replace(validation, plan=dataclasses.replace(validation.plan, model=None))`.
  Leave the original source file untouched.
- `src/sase/sdd/plan_archive.py` (`archive_plan_file`, around lines 118-124): when
  `tier == "tale" and authored_tier == "epic"`, strip top-level `model` with
  `remove_frontmatter_fields(content, ("model",))` before
  `validate_plan_for_commit(...)`.
- `src/sase/bead/plan_archive_doctor.py` (`_archive_validation_detail`, around lines
  473-479): mirror the same `remove_frontmatter_fields(content, ("model",))`
  normalization when `tier == "tale" and authored_tier == "epic"` so archive health
  checks match `archive_plan_file`.

### 1.3 Direct-Approval Fail-Closed Routing Reuse

- `src/sase/main/plan_direct_approval_placement.py`:
  - Accept an optional `validation: PlanValidationResult | None = None` keyword
    parameter on
    `resolve_model_directive(source_path, coder_model, coder_prompt, *, validation=None)`
    so existing 3-arg calls stay compatible.
  - Replace `_size_directive(source_path)`'s broad `except Exception: return "@medium"`
    swallow with `_tale_model_directive(source_path, validation=validation)`: when
    `validation is not None and validation.plan is not None`, call
    `tale_followup_model_route_from_plan(validation.plan, plan_label=str(source_path)).directive`;
    otherwise call `validated_tale_followup_model_directive(source_path)` without
    swallowing errors into `@medium`.
- `src/sase/main/plan_direct_approval_resolve.py`: pass `validation=validation` into
  `resolve_model_directive(...)` in both `resolve_direct_approval` (line 181) and
  `_resolve_recovery` (line 261, threading `validation` into `_resolve_recovery`).

### 1.4 Shared Safe `%model` Directive Formatting and `@effort` Alias Fix

- `src/sase/macro/_directive_edit_model.py`: extract
  `format_model_directive(model: str, *, short: bool = False) -> str`:
  - Uses `prefix = "%m" if short else "%model"`.
  - Returns `f"{prefix}({format_directive_arg(model)})"` whenever
    `any(ch.isspace() or ch in ",()=" for ch in model)`, else `f"{prefix}:{model}"`.
  - Reuse it in `set_prompt_model(...)` and export it for callers.
- Apply `format_model_directive(...)` in:
  - `src/sase/axe/run_agent_exec_plan_accept_models.py` (lines 49 and 73, building
    `f"{format_model_directive(directive)}\n"`).
  - `src/sase/main/plan_direct_approval_prompt.py` (line 30,
    `format_model_directive(model_directive) if model_directive else ""`).
  - `src/sase/bead/work_prompt.py` (lines 94 with `short=True`, 196, and 235).
- `src/sase/llm_provider/model_alias_config.py` (`format_model_directive_value`, lines
  256-261): split trailing effort with `clean_value, effort = split_model_effort(value)`
  before `bare_value = strip_model_alias_prefix(clean_value)`. When
  `bare_value in model_alias_names()`, return `f"@{bare_value}@{effort}"` if `effort`
  else `f"@{bare_value}"`; otherwise return `value`.

### 1.5 Phase 1 Verification

Add and run focused tests covering:

- Medium tale with `model: claude/opus@xhigh` from an Opus planner emits
  `%model:claude/opus@xhigh`, clears `model_alias` (`None`) and sets
  `ALIAS_ORIGIN_NONE`, strips inherited planner `reasoning_effort` via
  `plan_followup_base_meta`, preserves `expect_commit`, and injects no `#plan`.
- Small/medium tale with `model: "@xlarge"` or `model: "@xlarge@high"` emits
  `%model:@xlarge` / `%model:@xlarge@high`, retains `model_alias="xlarge"` and
  `ALIAS_ORIGIN_DIRECTIVE`, and does not consume pool cursors during routing or metadata
  construction.
- Full 4-tier precedence (`custom %model` > picker/`-m` > `plan.model` >
  `@<plan.size>`), including `coder_model="worker"` falling through to `plan.model` (or
  `@<plan.size>` when unset).
- Cross-tier epic with top-level land `model` approved or archived as `tale` drops the
  land model, routes via `@medium` unless reviewer supplies `-m`, and leaves the
  original epic source file untouched.
- `format_model_directive_value("xlarge@high") == "@xlarge@high"` and
  `format_model_directive(...)` quoting for delimiter/whitespace inputs.
- Direct-approval `_tale_model_directive` fails closed instead of silently returning
  `@medium` on invalid tale validation.
- Run `just check`.

---

## Phase 2 (`validation`): Host-Side Authoring and Approval-Preflight Model Validation

### 2.1 Shared Plan Model Validator (`src/sase/sdd/plan_model_validation.py`)

Create a focused host-side validator module with no TUI or cursor side effects:

- `validate_plan_model_value(value: str, *, field_path: str, line: int | None = None) -> list[PlanDiagnostic]`:
  1. Reject inline compound selectors (`"|" in value`) with
     `code="model-selector-unsupported"` explaining that inline `|` / `||` selectors are
     not supported in plan frontmatter `model` and directing the author to a configured
     `@alias` (such as `"@xlarge"`) or a single `[provider/]model[@effort]` token.
  2. Reject internal whitespace (`any(ch.isspace() for ch in value)`) with
     `code="model-whitespace"` before invoking `classify_model_value` (which otherwise
     accepts opaque `known_provider/<rest>` strings containing spaces).
  3. Call
     `require_rust_binding("classify_model_value")({"name": field_path, "value": value, "snapshot": model_validity_snapshot()})`.
     On `not result.get("ok", False)`, emit `PlanDiagnostic` with
     `severity=PlanDiagnosticSeverity.ERROR`, `code="model-invalid"`,
     `field_path=field_path`, `message=str(result.get("message") or ...)`, and
     `line=line` (preserving Rust's `@alias` and fuzzy provider/model suggestions
     without touching load-balance cursors).
- `validate_plan_models(content: str, validation: PlanValidationResult) -> list[PlanDiagnostic]`:
  - Returns `[]` when `validation.plan is None`.
  - Validates `validation.plan.model` (`field_path="model"`) and every `phase.model` in
    `validation.plan.phases` (`field_path=f"phases[{idx}].model"`) with best-effort
    1-based YAML frontmatter line numbers.
- `preflight_tale_plan_model(plan_file: Path, *, coder_model: str | None = None, coder_prompt: str | None = None, validation: PlanValidationResult | None = None) -> PlanDiagnostic | None`:
  - Returns `None` if `coder_prompt` carries a custom `%model` directive
    (`custom_coder_prompt_model(coder_prompt) is not None`) or `coder_model` is
    non-empty and `coder_model.strip() != "worker"`.
  - Otherwise inspects `validation.plan.model` (computing
    `require_plan_approval_validation(plan_file, "tale")` if `validation` was not
    supplied; note cross-tier epic-to-tale plans already have `plan.model is None`).
  - If `plan.model` is set, runs
    `validate_plan_model_value(plan.model, field_path="model")` and returns the first
    error diagnostic (or `None` when valid).

### 2.2 Authoring CLI Integration

- `src/sase/main/_plan_propose_validation.py` (`validate_plan_text`):
  - Always run `validate_plan_models(text, validation)` when
    `validation.plan is not None`, even when the plan has no `decisions:`.
  - Aggregate model diagnostics together with decision host-check diagnostics so
    `sase plan propose` reports every problem in one pass before clearing `plan=None`
    and setting `ok=False`.
- `src/sase/main/plan_validate_handler.py` (`handle_plan_validate_command`):
  - Run `validate_plan_models(raw_content, validation)` unconditionally when
    `validation.plan is not None` — both inside and outside agent context, and in both
    human and `--json` output — alongside `_apply_decision_host_checks` so every
    authoring problem is reported in one pass.
- **Do not modify `src/sase/sdd/committed_plan_validation.py`** (`mode="archived"`):
  committed historical plans such as `plan:202608/simplify_ci_watch.md`
  (`codex/gpt-5.6-sol`) must remain valid regardless of catalog changes.

### 2.3 Approval-Preflight Integration

- `src/sase/notification_gates/adapter.py` (`GateAdapter.preflight_decision`) and
  `src/sase/notification_gates/executor.py` (line 232):
  - Extend `preflight_decision` with optional keyword args:
    `envelope: Mapping[str, Any] | None = None`, `bundle_path: Path | None = None`,
    `input_data: Mapping[str, Any] | None = None`,
    `option_inputs: Mapping[str, object] | None = None`, and pass them from
    `executor.py` before `accept_gate_decision`.
  - For `self.kind == "plan"` when `"approve"` is in `selected_option_ids` and
    `bundle_path is not None`: extract `coder_model` and `coder_prompt` from the
    effective `"approve"` option inputs (falling back to `input_data`), locate
    `bundle_path / "plan.md"`, and call `preflight_tale_plan_model(...)`. On failure,
    raise `GateError("invalid_model", "model", f"{diag.message}. Pass `-m
    <model>` or pick a model in Custom Approval to override.")` so the gate stays
    pending without mutating state.
- `src/sase/main/plan_direct_approval_resolve.py`:
  - In `resolve_direct_approval` (when `kind in ("tale", "approve")`, after epic guards
    and before returning `DirectApprovalPlan`) and in `_resolve_recovery`: run
    `preflight_tale_plan_model(source_path, coder_model=request.coder_model, coder_prompt=request.coder_prompt, validation=validation)`.
    When an error diagnostic is returned, return a `DirectApprovalRefusal` with
    `code="invalid_model"`, a clear header/detail containing `diag.message`, and hint
    `f"sase plan approve {request.selector.strip()} -m <model>"`.
- `src/sase/main/plan_approve_pending.py` (`approve_pending_plan` dry-run path, lines
  67-81):
  - When `dry_run` is true and `selected_kind in ("tale", "approve")`, run
    `preflight_tale_plan_model(Path(notification.files[0]), coder_model=coder_model, coder_prompt=coder_prompt)`
    and raise `PlanApprovalActionError("invalid_model", "model", ...)` on failure so
    `-n` matches live execution.

### 2.4 Phase 2 Verification

Add and run tests covering:

- `sase plan validate` (human + `--json`, inside and outside agent context) and
  `sase plan propose` reject `"@missing"`, `"xlarge"` (with `@xlarge` suggestion),
  `"claude/opus high"`, `"opus@turbo"`, `"cluade/opus"`, and inline selectors like
  `"claude/opus@xhigh || codex/gpt-6.3-astra@xhigh"` on both tale `model:` and epic
  `phases[].model`, while accepting `"claude/opus@xhigh"`, `"@xlarge"`, and
  `"@xlarge@high"` without advancing any pool cursor.
- Live-gate `preflight_decision`, live-gate `--dry-run`, and direct `sase plan approve`
  (normal + recovery + `--dry-run`) refuse an invalid winning `plan.model` before
  acceptance/archive/launch, while allowing `commit`-only approval, `-m <valid>` /
  picker override, or custom prompt `%model:` to rescue the draft cleanly.
- Cross-tier epic→tale approval ignores the epic's top-level land `model` during
  preflight.
- `inspect_committed_plan` / `validate_plan_for_commit` (`mode="archived"`) still pass
  `codex/gpt-5.6-sol` without live-catalog errors.
- Run `just check`.

---

## Phase 3 (`surfaces`): TUI and CLI Visibility for Top-Level Plan Models

### 3.1 `PlanDisplay` and `sase plan show`

- `src/sase/sdd/_plan_display_models.py`: add `model: str | None = None` to both
  `PlanFileMetadata` and `PlanDisplay`.
- `src/sase/sdd/_plan_display_loading.py`:
  - Read `model = _normalized_optional_text(frontmatter.get("model"))` in
    `plan_file_metadata_from_content`, update it from
    `_normalized_optional_text(validation.plan.model)` when `validation_ok` is true, and
    pass `model=metadata.model` into `PlanDisplay(...)` in `load_plan_display`.
- `src/sase/sdd/_plan_display_rendering.py` and `src/sase/sdd/plan_display.py`:
  - Define and re-export `PLAN_MODEL_ROW_LABEL = "  Model: "` (9 cells, matching
    `PLAN_FIELD_LABEL_WIDTH`).
  - In `_size_value(summary)`: when `summary.model` is set on a tale, append
    `" · model "` (`COLOR_PLAN_SUMMARY`) + `summary.model` (`PLAN_PHASE_MODEL_STYLE`),
    matching `plan_phase_metadata` (`lines 208-210`).
  - In `plan_field_rows(summary, ...)`: when `summary.authored_tier == "epic"` and
    `summary.model` is set, include
    `(PLAN_MODEL_ROW_LABEL, Text(summary.model, style=PLAN_PHASE_MODEL_STYLE))` before
    `Path:`.
- `src/sase/main/plan_show_render.py`:
  - Do **not** modify `src/sase/plan_show/model.py` (`SHOW_SCHEMA_VERSION = 1` JSON
    schema stays unchanged; `PlanShowPlan.frontmatter` already holds raw frontmatter).
  - In `_plan_display(record)`: extract top-level `model` from
    `plan.frontmatter.get("model")` (trimmed non-empty string) and pass `model=...` into
    `PlanDisplay(...)`.
  - In `_properties(record)`: tale rows automatically show `· model <value>` on the
    `size` row via `plan_field_rows`; for epics with `PLAN_MODEL_ROW_LABEL` present in
    `field_values`, add
    `table.add_row("", "model", field_values[PLAN_MODEL_ROW_LABEL])`.

### 3.2 `ApproveOptionsModal` (`@effort` Splitting and Plan-Model Label)

- `src/sase/ace/tui/modals/approve_options_modal.py`:
  - Update `_tale_followup_lane(plan_file)` to call
    `validated_tale_followup_model_route(plan_file)` (returning provider, clean model,
    optional effort, and `explicit_model: bool`). Split `@effort` with
    `split_model_effort(directive)` before calling
    `resolve_model_provider(clean_directive)` so values like `opus@xhigh` or
    `claude/opus@xhigh` resolve to `("claude", "opus")` with effort `"xhigh"` instead of
    `(None, "opus@xhigh")`.
  - Format labels with a helper
    `_format_provider_model_with_effort(provider, model, effort)`: returns
    `f"{base} @ {effort}"` when `effort` is present (matching
    `src/sase/llm_provider/model_label.py`), else `base`.
  - In `_model_display_label(...)`:
    - When `coder_model is None` and `choice != "epic"`: use `f"Plan model — {label}"`
      when `explicit_model` is true, and keep `f"Follow-up — {label}"` when size-derived
      (preserving existing test expectations).
    - When `coder_model` is explicitly set: split `@effort` with
      `split_model_effort(coder_model)` before `resolve_model_provider(...)` and format
      with `_format_provider_model_with_effort(...)`.

### 3.3 `PlanApprovalModal` Coder-Model Visibility (Zero Keypress I/O)

- `src/sase/ace/tui/modals/plan_approval_modal.py` and
  `src/sase/ace/tui/modals/plan_approval_modal_view.py`:
  - Cache the tale's effective coder route
    (`_cached_tale_coder_route: TaleFollowupModelRoute | None`) keyed on the reviewed
    plan content (`_tale_coder_route_content`), computed once from
    `validate_plan(content, "tale", mode="launch")` +
    `tale_followup_model_route_from_plan` on first paint and recomputed only in
    `render_reviewed_content(content)` — never reading disk or re-validating on
    keypresses (per `tui_perf.md` Rule 8). Guard `getattr(self, ...)` so
    `__new__`-constructed unit tests remain safe.
  - When `self._default_choice != "epic"` and `Launch coder` is selected in
    `_verdict_summary_text(...)`, append the effective coder model after the verdict
    text (preserving existing `"→ coder + commit"` substring assertions):
    - Append `" · model "` (`dim`) plus `route.directive` styled with
      `PLAN_PHASE_MODEL_STYLE` when `route.explicit_model` is true, or `dim` when
      size-derived.
    - Omit the suffix when `Launch coder` is toggled off or the document has no valid
      tale frontmatter (e.g., minimal test stubs like `"# Plan\n"`).
  - In `render_reviewed_content(content)`: refresh the cached route and update
    `#plan-verdict-summary` so in-gate edits to `model:` appear immediately.

### 3.4 Live-Gate `sase plan approve --dry-run` Alignment

- `src/sase/main/plan_approve_pending.py` (`approve_pending_plan` dry-run):
  - When `selected_kind in ("tale", "approve")`, compute the effective `model_directive`
    using
    `resolve_model_directive(Path(notification.files[0]), coder_model, coder_prompt)`
    and pass `model_directive=model_directive` to `render_gate_approval_dry_run(...)`.
- `src/sase/main/plan_approve_render.py` (`render_gate_approval_dry_run`):
  - Accept optional `model_directive: str | None = None`.
  - When `model_directive is not None`, print
    `f"  [dim]coder[/dim]   {format_model_directive(model_directive) if model_directive else '%model:custom'}"`
    (aligning with direct-approval dry-run output while preserving existing 1-to-2-arg
    callers and decision-card short-circuiting).

### 3.5 Phase 3 Verification

Add and run tests covering:

- `PlanDisplay` loading and rendering (`tests/test_plan_display.py`) and
  `sase plan show` (`tests/main/test_plan_show_render.py`) for tales with `model:`
  (`Size: medium · model claude/opus@xhigh`), epics with top-level land `model:`
  (`Model: ...`), and JSON output schema invariance (`SHOW_SCHEMA_VERSION == 1`).
- `ApproveOptionsModal` (`tests/test_approve_options_modal_model.py`) with tale
  `model: claude/opus@xhigh` (`Plan model — CLAUDE(opus) @ xhigh`), explicit picker
  `coder_model="opus@xhigh"` (`CLAUDE(opus) @ xhigh`), and size-only tales
  (`Follow-up — ...`).
- `PlanApprovalModal` (`tests/test_plan_approval_modal_title.py` / verdict tests)
  displaying explicit `plan.model` and size-derived model in `#plan-verdict-summary`,
  hiding it when `Launch coder` is untoggled, and updating live on
  `render_reviewed_content(...)` without extra file reads.
- Live-gate `sase plan approve --dry-run` (`tests/test_plan_approve_render_gate.py` and
  pending dry-run tests) displaying effective `plan.model`, `-m` override, and
  custom-prompt `%model` as `%model:custom`.
- Run `just check`.

---

## Phase 4 (`docs`): Authoring Guidance, Reference Docs, and Optional Skill/Memory Updates

### 4.1 Always-On Runtime Guidance and Reference Docs

- `src/sase/main/plan_explain.py` (`TALE_PLAN_EXPLANATION`):
  - Explain clearly that tales always use `size: xsmall | small | medium`, and when the
    user asks for a stronger coder, a `large`/`xlarge` tale, a pool alias (such as
    `"@large"`, `"@xlarge"`, `"@xxl"`, quoted in YAML), or a concrete model (such as
    `claude/opus@xhigh`), the planner keeps `size: xsmall | small | medium` and sets
    top-level `model:`.
  - State explicitly: never copy the planner's own model onto `model:` unasked, and note
    that `model:` accepts a single `@alias[@effort]` or `[provider/]model[@effort]`
    token (not inline `|` / `||` selectors).
- Update these five existing Reference pages (keeping edits concise per
  `docs_writing.md` budget rules; do not move pages or add narrative guides):
  - `docs/reference/work-units/plan-format.md`: document top-level tale `model:` routing
    precedence, YAML-quoting `@alias`, single-token `%model` host validation at
    authoring/preflight (skipped in `archived` mode), and epic-to-tale land `model`
    stripping.
  - `docs/reference/macros/directive-composition.md`: update accepted tale follow-up
    routing text (around line 61) to include the 4-tier precedence with `plan.model`
    ahead of `@<size>`.
  - `docs/reference/providers/models.md`: update coder follow-up routing entries (around
    lines 271 and 659-707) to note that tale frontmatter `model:` takes precedence over
    `@<size>`.
  - `docs/reference/config/llm-provider-behavior.md`: update line 105 to note that tale
    frontmatter `model:` wins over `@<size>` when no approval-time override is supplied.
  - `docs/reference/tui/agent-workflows.md`: update custom-approval and Plan Review
    modal notes (around lines 152-182 and 284-285) to mention tale `model:` display and
    `Plan model — ...` default labeling.

### 4.2 Decision-Gated `/sase_plan` Skill Template Update

> [!decision] update_sase_plan_skill Update `src/sase/macros/skills/sase_plan.md` to
> state that when the user asks for a `large`/`xlarge` tale or a specific coder
> model/pool, keep `size: xsmall | small | medium` and set top-level `model:` (never
> copying the planner's own model unasked). Update
> `tests/main/test_init_skills_sources.py` with matching assertions, and preview with
> `sase skill init --diff` only (do not run `sase skill init` from an unmerged workspace
> checkout per `generated_skills.md`).

> [!decision] update_sase_plan_skill = no Leave `src/sase/macros/skills/sase_plan.md`
> and `tests/main/test_init_skills_sources.py` unchanged; `sase plan validate --explain`
> carries the updated authoring guidance.

### 4.3 Decision-Gated `sase_sizes.md` Memory Update

> [!decision] update_sase_sizes_memory Update
> `src/sase/main/init_memory/templates/memory-sase-sizes.template.md` to clarify that
> when a user asks for a `large`/`xlarge` tale, a flagship pool (`"@large"`,
> `"@xlarge"`, `"@xxl"`), or a concrete coder (`claude/opus@xhigh`), planners keep
> `size: xsmall | small | medium` and set top-level `model:`, and never copy the
> planner's own model onto the tale unasked. Then run `sase memory init` to regenerate
> `sase/memory/sase_sizes.md` and its generated projections (`AGENTS.md`, `CLAUDE.md`,
> memory README).

> [!decision] update_sase_sizes_memory = no Do not edit
> `src/sase/main/init_memory/templates/memory-sase-sizes.template.md` or
> `sase/memory/sase_sizes.md`. If the decisions block shows no human reviewed this plan
> (auto-approved), record a `PROPOSED FOLLOW-UP:` note on the `docs` phase bead per
> `/sase_memory_write`; if a human reviewer kept this decision off, record nothing.

### 4.4 Phase 4 Verification

- Update or add tests for `TALE_PLAN_EXPLANATION` (`tests/test_plan_validate*.py`) and,
  when `update_sase_plan_skill` is enabled, `tests/main/test_init_skills_sources.py`
  plus read-only `sase skill init --diff`.
- Run `just check` (including docs/memory freshness checks).

---

## Follow-Up (Out of Scope for This Epic)

- **Option B (`size: large | xlarge` on tales):** If literal `size: large` or
  `size: xlarge` on tales is still desired after using explicit `model:`, track it as a
  separate coordinated cross-repo epic: update `validate_tale_size` in `sase-core`
  (`crates/sase_core/src/plan/validate.rs`), release and advance
  `sase-core-revision.txt` + `sase-core-rs` pin, widen `_AUTHORED_TALE_SIZES` in
  `src/sase/main/plan_show_render.py`, and flip oversized-tale downgrade tests and docs.
