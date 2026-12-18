---
tier: epic
title: Fix Antigravity unhonored reasoning-effort persistence and follow-up re-emission
goal: Unhonored non-explicit reasoning_effort is never persisted on no-effort or mismatched
  providers (such as Antigravity) and never re-emitted as an explicit failing directive
  by monitor, gate, hijack, escalation, or TUI surfaces, while explicit unsupported
  effort requests continue to raise LLMInvocationError.
phases:
- id: core-policy
  title: Stop continuation policy from leaking inherited effort onto overridden models
  size: small
  depends_on: []
  description: 'core-policy: in sase-core''s continuation/policy.rs, ensure apply_model_and_effort
    only inherits inherited_effort when the branch uses the inherited model, and let
    cli_model replace any prior policy-branch effort unless cli_effort is explicit.'
- id: honoured-effort-writers
  title: Add honoured_reasoning_effort helper and stop persisting unhonored defaults
  size: medium
  depends_on: []
  description: 'honoured-effort-writers: add honoured_reasoning_effort in the provider
    registry and clear unhonored non-explicit default effort across launch selection,
    runner metadata persistence, prompt step markers, accepted-plan follow-ups, and
    follow-up artifact inheritance while preserving explicit unsupported-effort errors.'
- id: followup-and-recovery-readers
  title: Guard continuation, hijack, escalation, and TUI readers against unhonored
    effort
  size: medium
  depends_on:
  - core-policy
  - honoured-effort-writers
  description: 'followup-and-recovery-readers: ratchet sase-core-revision.txt if needed,
    filter unhonored inherited effort across monitor outcome policy, monitor and gate
    follow-up prompts, turn_routing_prefix, hijack custody/recovery, escalation facts,
    and remaining TUI/history displays, and add end-to-end regressions.'
proposed_by: bbugyi200.athena.1nx
proposed_with: agy/gemini-4-neon-xhigh
create_time: 2026-12-17 14:08:53
status: done
bead_id: sase-1zy
---

- **PROMPT:** [prompts/202612/fix_antigravity_effort.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/fix_antigravity_effort.md)
- **BEAD:** [sase-1zy](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1zy/README.md)

# Fix Antigravity Reasoning-Effort Error (`^fix-antigravity-effort`)

## Problem Statement

When a user configures `llm_provider.default_effort` (for example `xhigh`) or an active
temporary default effort override and launches an agent routed to Antigravity (`agy`),
such as `@xlarge` or `@large` picking `agy/gemini-4-neon-xhigh` or
`agy/gemini-4-neon-high`:

1. **First turn succeeds, but persists unhonored effort.** `resolve_launch_selection()`
   calls `resolve_effective_effort(directives, alias_effort)`, which returns
   `("xhigh", explicit=False)`. At invocation time, `AgyInvocationMixin.invoke()` calls
   `effort_cli_args(..., explicit=False, supported={})`, which logs a warning and skips
   the effort so the turn succeeds. However, `LaunchSelection.reasoning_effort` keeps
   `"xhigh"`, so `agent_meta.json`, `prompt_step_*.json`, `model_alias_reservation`, and
   inherited child metadata all record `"reasoning_effort": "xhigh"` for
   `llm_provider: "agy"`.
2. **Follow-up turns promote the unhonored default into an explicit failing directive.**
   When that agent starts a monitor, `inherited_route_from_meta()` reads
   `("gemini-4-neon-xhigh", "xhigh")` and freezes both into the monitor's continuation
   policy. On settlement, `apply_frozen_branch()` combines them into
   `monitor_next_model = "gemini-4-neon-xhigh@xhigh"`, and the follow-up agent launches
   with `%model:gemini-4-neon-xhigh@xhigh` (or, on the non-frozen monitor and gate
   paths, `%model:gemini-4-neon-xhigh` + `%effort:xhigh`). That directive parses as
   `explicit=True`, so `AgyProvider` immediately fails with:

   ```text
   LLMInvocationError: Antigravity (agy) does not support reasoning-effort level 'xhigh' (supported: (none)).
   ```

3. **The same failure class hits sibling paths and cross-provider monitors:**
   - **Gate turns** (`src/sase/gate_turn/followup.py`) and **`turn_routing_prefix()`**
     (`src/sase/turns/prompt.py`) emit `%effort:xhigh` for inherited `agy`/`qwen` turns.
   - **Hijack custody, preview, and recovery** (`_stop_target.py`,
     `hijack_settlement.py`, `recover_common.py`, `_preview_values.py`,
     `_preview_recovery.py`, `run_agent_runner_bootstrap.py`) capture and re-emit
     `agy/gemini-4-neon-xhigh@xhigh` as `concrete_target` (or fail recovery bootstrap
     validation if effort differs).
   - **Escalation facts** (`src/sase/agent/escalation_facts.py`) and **remaining TUI /
     alias-history readers** (`alias_history.py`, `_hijack_recovery_panel_impl.py`,
     `_agent_completion_candidates.py`, `decks/record/facts.py`) still consume raw
     `reasoning_effort` on historical `agy`/`qwen` records.
   - **Cross-provider monitors in `sase-core`**:
     `crates/sase_core/src/continuation/policy.rs::apply_model_and_effort()` applies
     `request.inherited_effort` whenever `branch.effort.is_none()`, even when
     `cli_model`, `policy_model`, or `shared_model` explicitly replaced
     `inherited_model`. Starting `sase monitor start --model agy/gemini-4-hydrogen-high`
     (or `--model @small`) from a `claude/opus@xhigh` starter therefore leaks `xhigh`
     onto the Antigravity model and crashes the follow-up.
   - **Generalization across all providers**: The same bug affects `qwen` (no effort
     support) and any provider/level mismatch under a global default (for example
     `default_effort: max` on `codex` or `grok`, or `default_effort: none` on `claude`).

## Governing Decisions

- `decisions:size-alias-effort-ladder`: Antigravity expresses effort via fixed-effort
  model slugs (`-xhigh`, `-high`, `-medium`, `-low`) and carries no `@effort` suffix.
  **Explicit** `@effort` / `%effort` directives targeting an unsupported provider/level
  MUST continue to raise `LLMInvocationError` at invoke time; only best-effort
  non-explicit defaults (`explicit=False`) and inherited metadata are filtered.
- `decisions:rust-core-required`: Deterministic continuation policy belongs in
  `sase-core` (`crates/sase_core/src/continuation/policy.rs`) with no Python fallback,
  while provider capability lookup (`llm_supported_reasoning_efforts`) stays in Python's
  plugin registry layer.
- `decisions:below-floor-strands-escalate`: Escalation-floor facts gathered in Python
  (`src/sase/agent/escalation_facts.py`) must feed accurate, provider-honored effort
  into `sase-core`'s capability-rung ranker.
- `decisions:check-full-is-explicit`: Phases verify with `sase tool run check` /
  `just check` (never `just check-full`).

## Non-Goals & Related Beads

- **Out of scope — `sase-1st`**
  (`Support Antigravity explicit effort with per-model levels and CLI compatibility`):
  Passing `--effort` to `agy` with base slugs and revising
  `decisions:size-alias-effort-ladder` is a separate feature tracked by `sase-1st`. Even
  after `sase-1st`, `qwen`, Carbon/Argon on `xhigh`, `codex` on `max`, and `claude` on
  `none`/`minimal` still require this fix, and `honoured_reasoning_effort` will
  automatically reflect any future `agy` capability hook updates.
- **Out of scope — `sase-1zx`**
  (`Reject incompatible explicit effort before consuming a model pool slot or writing a launch reservation`):
  Pre-consumption rejection of user-typed explicit overlays like `%m:@xlarge@medium`
  stays separate; this plan preserves `effort_explicit=True` so explicit unsupported
  directives still fail loudly.
- **No memory edits required**: Existing memory notes and decision records remain
  accurate.

## Architecture & Invariants

1. **Single capability helper (`honoured_reasoning_effort`)**: In
   `src/sase/llm_provider/_registry_maps.py` (re-exported from
   `src/sase/llm_provider/registry.py`), add:

   ```python
   def honoured_reasoning_effort(
       provider: str | None,
       effort: str | None,
       *,
       model: str | None = None,
   ) -> str | None:
   ```

   Behavior:
   - Normalize `effort` (`effort.strip()` when `isinstance(effort, str)`, else `None`);
     return `None` if empty.
   - Determine the capability provider:
     1. If `model` is a non-empty string not starting with `@`, strip any trailing
        canonical `@<effort>` via `split_model_effort(model.strip())`. If `"/"` is in
        the stripped model and the prefix before `"/"` is a key in
        `cached_metadata_payload().get("providers")` (so OpenCode nested IDs like
        `anthropic/claude-sonnet-4-5` are not misread as provider `"anthropic"`), use
        that explicit prefix first.
     2. Otherwise, use the explicit non-empty `provider` argument if given.
     3. Otherwise, if `model` is a non-empty non-alias string, look up the stripped
        model in `model_to_provider_map()`.
   - Call `reasoning_effort_is_honoured(resolved_provider, cleaned_effort)`: return
     `cleaned_effort` if `True`, else `None`.
   - Unknown/legacy providers and registry errors fail open (return `cleaned_effort`),
     matching `reasoning_effort_is_honoured()`.

2. **Writer truth invariant**:
   - When `effort_explicit` is `False` (config default, temporary effort override, or
     alias effort) and `honoured_reasoning_effort(provider, effort, model=model)` is
     `None`, drop `reasoning_effort` to `None` before returning `LaunchSelection` or
     persisting `agent_meta.json`, `prompt_step_*.json`, `model_alias_reservation`, or
     follow-up artifacts.
   - When `effort_explicit` is `True`, preserve `reasoning_effort` and
     `effort_explicit=True` untouched so `effort_cli_args()` still raises
     `LLMInvocationError`.

3. **Reader & legacy-record defense-in-depth invariant**:
   - Every continuation, follow-up, hijack, escalation, and display reader filters
     inherited/recorded `reasoning_effort` through `honoured_reasoning_effort(...)`.
   - This heals already-running agents, in-flight pre-fix monitors, and historical
     hijack/artifact records on disk without weakening explicit `--model ...@effort` or
     `-P/--policy` error handling.

4. **Rust continuation policy invariant (`sase-core`)**:
   - In `crates/sase_core/src/continuation/policy.rs::apply_model_and_effort()`, when
     `cli_model`, `policy_model`, or `shared_model` replaces the model, do NOT inherit
     `request.inherited_effort`.
   - When `cli_model` overrides a policy branch's model, replace `branch.effort` with
     the effort parsed from `cli_model` (so a stale policy-branch effort is not left
     attached to the new CLI model); an explicit `request.cli_effort` still overrides at
     the end.

---

## Phase Details

### Phase 1: `core-policy` (`size: small`, `depends_on: []`)

**Repository:** `sase-core` (open with `sase repo open sase-core -r "..."` and follow
`sase-core`'s `AGENTS.md`).

**Changes:**

- `crates/sase_core/src/continuation/policy.rs`:
  - Update `apply_model_and_effort()` to track `let mut model_overridden = false;`:
    - `if let Some(cli_model) = &request.cli_model`: split via
      `split_owned_model(cli_model)`, set `branch.model = Some(model)`, set
      `branch.effort = effort` (replacing any effort from `explicit_policy`), and set
      `model_overridden = true`.
    - `else if let Some(policy_model) = branch.model.clone()`: split via
      `split_owned_model(&policy_model)`, set `branch.model = Some(model)`, set
      `branch.effort = effort` if `branch.effort.is_none()`, and set
      `model_overridden = true`.
    - `else if let Some(shared_model) = &request.shared_model`: split via
      `split_owned_model(shared_model)`, set `branch.model = Some(model)`, set
      `branch.effort = effort` if `branch.effort.is_none()`, and set
      `model_overridden = true`.
    - `else if let Some(inherited_model) = &request.inherited_model`: split via
      `split_owned_model(inherited_model)`, set `branch.model = Some(model)`, set
      `branch.effort = effort` if `branch.effort.is_none()` (`model_overridden` stays
      `false`).
    - Finally:
      ```rust
      if let Some(effort) = &request.cli_effort {
          branch.effort = Some(effort.clone());
      } else if branch.effort.is_none() && !model_overridden {
          branch.effort = request.inherited_effort.clone();
      }
      ```
  - Add unit tests in `crates/sase_core/src/continuation/policy.rs`:
    - `cli_model` (`agy/gemini-4-hydrogen-high`) with `inherited_model` (`opus`) and
      `inherited_effort` (`xhigh`) produces `model = Some("agy/gemini-4-hydrogen-high")`
      and `effort = None`.
    - `cli_model` (`agy/gemini-4-hydrogen-high`) overriding an explicit policy branch
      with `effort = Some("low")` clears `effort` to `None` (unless `cli_effort` is
      set).
    - `explicit_policy` branch `model = Some("@small")` with
      `inherited_effort = Some("high")` produces `effort = None` (verify
      `freeze_persists_all_branches_and_content_fingerprint` as well).
    - `shared_model` (`agy/gemini-4-neon-xhigh`) with `inherited_effort = Some("high")`
      produces `effort = None`.
    - Explicit `cli_effort` still overrides even when `model_overridden` is `true`.
    - No model override (`inherited_model` only) continues to inherit
      `inherited_effort`.

**Verification:**

- Run `sase tool run check` inside the opened `sase-core` checkout (must pass fmt,
  features, clippy `-D warnings`, and all Rust + PyO3 binding tests).

---

### Phase 2: `honoured-effort-writers` (`size: medium`, `depends_on: []`)

**Repository:** `sase` (primary workspace checkout).

**Changes:**

1. **Shared registry helper**:
   - `src/sase/llm_provider/_registry_maps.py`: add `honoured_reasoning_effort()` as
     specified in Architecture & Invariants (using `cached_metadata_payload()`,
     `model_to_provider_map()`, `split_model_effort()`, and
     `reasoning_effort_is_honoured()`).
   - `src/sase/llm_provider/registry.py`: import and export `honoured_reasoning_effort`
     in `__all__`.

2. **Launch selection & reservation redemption**:
   - `src/sase/llm_provider/launch_selection.py`:
     - In `resolve_launch_selection()`: after
       `effective_effort, effort_explicit = resolve_effective_effort(directives, alias_effort)`,
       if `not effort_explicit and effective_effort is not None`, replace
       `effective_effort = honoured_reasoning_effort(provider_name, effective_effort, model=model_override)`.
     - In `launch_selection_from_reservation()`: when `not current.effort_explicit` and
       `effort is not None`, sanitize
       `effort = honoured_reasoning_effort(provider, effort, model=model)` so pre-fix
       reservations already on disk do not leak unhonored effort on redemption.

3. **Runner metadata, workflow prompt steps, accepted plans, and follow-up artifacts**:
   - `src/sase/axe/run_agent_directives_flow.py`:
     - In `resolve_launch_model_selection()`'s preserved-metadata branch (runner
       re-exec), when `not getattr(directives, "reasoning_effort", None)`, sanitize
       `agent_reasoning_effort = honoured_reasoning_effort(agent_llm_provider, agent_reasoning_effort, model=agent_model)`.
   - `src/sase/macro/workflow_executor_steps_prompt_launch.py`:
     - In `_launch_selection_from_agent_meta()`: sanitize `effort` via
       `honoured_reasoning_effort(provider, effort, model=model)` (this path always sets
       `effort_explicit=False`).
     - In `update_root_agent_meta_from_launch()`: when
       `launch_selection.reasoning_effort` is `None`, add `"reasoning_effort"` to
       `remove_keys` so stale unhonored effort from pre-fix metadata is cleared when the
       authoritative launch selection reconciles `agent_meta.json`.
   - `src/sase/macro/workflow_executor.py`:
     - In `_save_prompt_step_marker()`: when `reasoning_effort` is preserved from
       `existing_marker` (i.e. caller passed `reasoning_effort=None`), sanitize it with
       `honoured_reasoning_effort(llm_provider, reasoning_effort, model=model)` so stale
       markers do not keep unhonored effort.
   - `src/sase/axe/run_agent_exec_plan_accept.py`:
     - In `_write_followup_effort_meta()`: capture
       `(resolved_provider, resolved_model, alias_effort)` from
       `resolve_model_provider_with_effort()` when `result.directives.model` is set
       (otherwise fall back to `llm_provider`/`model` already written in
       `state.current_artifacts_dir/agent_meta.json`), capture
       `reasoning_effort, effort_explicit = resolve_effective_effort(result.directives, alias_effort)`,
       and when `not effort_explicit and reasoning_effort is not None`, filter through
       `honoured_reasoning_effort(resolved_provider, reasoning_effort, model=resolved_model)`.
   - `src/sase/axe/run_agent_helpers_artifacts.py`:
     - In `create_followup_artifacts()`: gate the copied `"reasoning_effort"` from
       `base_meta` through
       `honoured_reasoning_effort(base_meta.get("llm_provider"), base_meta.get("reasoning_effort"), model=base_meta.get("model"))`.

4. **Tests**:
   - `tests/llm_provider/test_reasoning_effort_capabilities.py`: unit tests for
     `honoured_reasoning_effort()` covering explicit provider, `provider/model` prefix,
     bare catalogued `agy` slug (`gemini-4-neon-xhigh`), OpenCode nested slug
     (`anthropic/claude-sonnet-4-5`), `@alias` skip, `qwen`, `codex` on `max`, `claude`
     on `none`, unknown/legacy fail-open, and registry failure fail-open.
   - `tests/test_reasoning_effort_metadata_persistence.py`: regressions verifying:
     - Launching `%model:agy/gemini-4-neon-xhigh` or rotating `@xlarge` onto
       `agy/gemini-4-neon-xhigh` with `default_effort="xhigh"` omits `reasoning_effort`
       from `agent_meta.json` and records `reservation["effort"] is None`.
     - Launching `%model:agy/gemini-4-neon-xhigh@xhigh` or
       `%model:agy/gemini-4-neon-xhigh %effort:xhigh` preserves `effort_explicit=True`
       and still raises `LLMInvocationError` in `AgyProvider.invoke()`.
     - Runner re-exec with pre-fix `agent_meta.json` (`llm_provider="agy"`,
       `reasoning_effort="xhigh"`) and `update_root_agent_meta_from_launch()` clear the
       unhonored effort.
   - `tests/test_axe_run_agent_exec_plan_followup_approval_effort.py` &
     `tests/test_axe_run_agent_helpers_artifacts.py`: regressions verifying
     accepted-plan follow-ups on `agy` and `create_followup_artifacts()` from pre-fix
     `agy` `base_meta` do not write unhonored `reasoning_effort` (while honoring
     `claude`/`codex` effort).

**Verification:**

- Run targeted pytest on the touched test files, then `just fix` and `just check` (or
  `sase tool run check` / prepared verification monitor).

---

### Phase 3: `followup-and-recovery-readers` (`size: medium`, `depends_on: [core-policy, honoured-effort-writers]`)

**Repository:** `sase` (and verify `sase-core-revision.txt` includes `core-policy`).

**Changes:**

1. **Pin & local core parity**:
   - Ensure `sase-core-revision.txt` is at or past `core-policy`'s commit (run
     `just ratchet-core-revision` if pending) and ensure the local `sase_core_rs` build
     reflects `core-policy` so Python tests exercise the updated Rust
     `freeze_continuation_policy`.

2. **Monitor, gate, and turn routing readers**:
   - `src/sase/monitor/outcome_policy.py`:
     - `inherited_route_from_meta(meta)`: filter `meta.get("reasoning_effort")` through
       `honoured_reasoning_effort(_optional_text(meta.get("llm_provider")), ..., model=model)`.
     - `_legacy_decision(meta, outcome)`: filter `meta.get("reasoning_effort")` through
       `honoured_reasoning_effort(...)`.
     - `apply_frozen_branch(artifacts_dir, meta, decision)` & `_followup_model(...)`:
       detect when a settled decision's `effort` was inherited rather than explicitly
       authored (no `explicit_policy` branch model/effort on the frozen policy, and any
       pre-existing `meta.get("monitor_next_model")` carries no explicit `@<effort>` via
       `split_model_effort()`). When inherited, filter `decision.get("effort")` through
       `honoured_reasoning_effort(provider, effort, model=model)` — passing
       `provider = _optional_text(meta.get("llm_provider"))` only when `model` matches
       `_optional_text(meta.get("model"))` and `None` otherwise so cross-provider
       follow-up models infer their own provider from `model` — before combining
       `f"{model}@{effort}"`. This heals in-flight monitors started before the fix while
       keeping explicit `sase monitor start -m agy/...@xhigh` failing loudly.
   - `src/sase/monitor/followup.py`:
     - Pass
       `honoured_reasoning_effort(_clean_str(meta.get("llm_provider")), _clean_str(meta.get("reasoning_effort")), model=_clean_str(meta.get("model")))`
       for `"reasoning_effort"` in `prompt_kwargs`.
   - `src/sase/gate_turn/followup.py`:
     - Pass
       `honoured_reasoning_effort(_clean_str(meta.get("llm_provider")), _clean_str(meta.get("reasoning_effort")), model=_clean_str(meta.get("model")))`
       for `"reasoning_effort"` in `_base_prompt_kwargs()`.
   - `src/sase/turns/prompt.py`:
     - In `turn_routing_prefix()`: on the inherited `else:` branch (no explicit
       `next_model`), filter `reasoning_effort` via
       `honoured_reasoning_effort(None, reasoning_effort, model=model)` before emitting
       `%effort:<level>`. Keep the explicit `if selected:` (`next_model`) branch
       verbatim.

3. **Hijack custody, recovery, and escalation readers**:
   - `src/sase/agent/hijack/_stop_target.py`: gate captured `effort` through
     `honoured_reasoning_effort(provider, raw_effort, model=model)`.
   - `src/sase/monitor/hijack_settlement.py`: gate `HijackTarget.effort` through
     `honoured_reasoning_effort(provider, raw_effort, model=model)`.
   - `src/sase/agent/hijack/recover_common.py` (`predecessor_concrete_target`),
     `src/sase/agent/hijack/_preview_values.py` (`concrete_model_target`), and
     `src/sase/agent/hijack/_preview_recovery.py` (`_model_facts_for_preview` and
     `_model_display`): gate `record.get("effort")` through
     `honoured_reasoning_effort(provider, effort, model=model)` so pre-fix hijack ledger
     records for `agy`/`qwen` never produce `agy/gemini-4-neon-xhigh@xhigh`.
   - `src/sase/axe/run_agent_runner_bootstrap.py`: gate `meta.get("reasoning_effort")`
     passed to `collect_bootstrap_observation()` via
     `honoured_reasoning_effort(info.llm_provider, raw_effort, model=info.model)` so
     recovery bootstrap parity holds cleanly for `agy`/`qwen` targets.
   - `src/sase/agent/escalation_facts.py`: gate `meta.get("reasoning_effort")` via
     `honoured_reasoning_effort(provider, raw_effort, model=model)` in
     `gather_escalation_facts()`.

4. **Remaining TUI and history display readers**:
   - `src/sase/llm_provider/alias_history.py`: normalize `run.reasoning_effort` through
     `honoured_reasoning_effort(run.llm_provider, run.reasoning_effort, model=run.model)`
     when constructing `AliasHistoryRun` (which fixes both `alias_history_usage.py`
     aggregation and `alias_history_rendering.py` / `alias_history_usage_rendering.py`
     rendering).
   - `src/sase/ace/tui/actions/agents/_hijack_recovery_panel_impl.py`: gate `effort` in
     `_header_from_record()` through
     `honoured_reasoning_effort(provider, effort, model=model)`.
   - `src/sase/ace/tui/_agent_completion_candidates.py`: gate `agent.reasoning_effort`
     in `_model_label()` through
     `honoured_reasoning_effort(agent.llm_provider, agent.reasoning_effort, model=agent.model)`.
   - `src/sase/ace/tui/widgets/decks/record/facts.py`: gate the fallback `Effort` row
     when `subject.model` is absent through
     `honoured_reasoning_effort(subject.llm_provider, subject.reasoning_effort)`.
   - `src/sase/ace/tui/models/artifact_files.py`: simplify `_restart_model_directive()`
     to call `honoured_reasoning_effort(provider, effort, model=model)` instead of
     duplicating the provider-prefix and capability check.

5. **End-to-end & unit regression tests**:
   - Monitor outcome policy & follow-up (`tests/monitor/test_monitor_outcome_policy.py`,
     `tests/monitor/test_monitor_followup_prompt_routing.py`):
     - Repro of the exact `^fix-antigravity-effort` crash: `agy/gemini-4-neon-xhigh`
       starter with pre-fix `reasoning_effort="xhigh"` -> `inherited_route_from_meta()`
       returns `("gemini-4-neon-xhigh", None)`; `apply_frozen_branch()` on a pre-fix
       frozen policy with `model="gemini-4-neon-xhigh", effort="xhigh"` writes
       `monitor_next_model="gemini-4-neon-xhigh"` (no `@xhigh`); follow-up prompt omits
       `@xhigh` and `%effort:xhigh` and resolves with `effort_explicit=False` so
       `AgyProvider.invocation_option_args()` returns `[]`.
     - Explicit `sase monitor start --model agy/gemini-4-neon-xhigh@xhigh` preserves
       `@xhigh` through settlement so `AgyProvider` still rejects it with
       `LLMInvocationError`.
     - Cross-provider monitor: `claude/opus@xhigh` starter with
       `--model agy/gemini-4-hydrogen-high` produces `effort=None` and
       `monitor_next_model="agy/gemini-4-hydrogen-high"` (exercising `core-policy`
       through `freeze_continuation_policy`).
     - `turn_routing_prefix()` omits `%effort:xhigh` for bare `gemini-4-neon-xhigh` and
       `agy/gemini-4-neon-xhigh`, omits `%effort:max` for `codex/gpt-6.3-astra`, and
       preserves `%effort:high` for `claude/opus` and unknown test models.
   - Gate follow-up (`tests/gate_turn/`): `agy` starter with legacy
     `reasoning_effort="xhigh"` produces a gate follow-up prompt without
     `%effort:xhigh`.
   - Hijack & escalation (`tests/test_agent_hijack_*` /
     `tests/test_escalation_facade.py`): pre-fix `agy` ledger record with
     `effort="xhigh"` produces `concrete_target="agy/gemini-4-neon-xhigh"` in preview,
     `predecessor_concrete_target`, recovery panel header, and
     `gather_escalation_facts()` (`effort=None`).
   - Display/history (`tests/`): alias history run/usage and completion candidates omit
     unhonored `agy`/`qwen` effort while preserving honored `claude`/`codex` effort.

**Verification:**

- Run targeted pytest suites across monitor, gate_turn, hijack, escalation,
  alias_history, and ACE TUI tests.
- Run `just fix` and `sase tool run check` (or prepared verification monitor) until all
  checks pass (including visual snapshot checks if any TUI test touches snapshots).
