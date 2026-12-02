---
tier: epic
title: 'Capacity inspector: show each row''s model'
goal: 'Every concrete agent row in the TUI capacity inspector, `sase agent load` (table
  and `-j`), the inspector''s `y` copy, and the cap-chip tooltip shows the agent''s
  recorded launch model, or its non-LLM role. Effort appears only when the provider
  honours it, unknown models read as unknown, and monitors and gates never show an
  inherited model. The feature adds no new I/O and changes nothing in sase-core.

  '
phases:
- id: effort
  title: Honoured-effort provider capability
  depends_on: []
  size: small
  description: 'effort: add an optional provider hook and registry accessor for honoured
    reasoning-effort levels, then stop model labels and the TUI restart directive
    from reporting effort the provider never applied (fixes sase-1wa).'
- id: identity
  title: Model identity in the capacity report and shared view
  depends_on:
  - effort
  size: medium
  description: 'identity: carry recorded model facts through MachineCapacityRecordInputs
    and the JSON report onto every capacity_view row with the truth rules applied,
    fix _holding_kind (sase-1wb), and add the shared Textual-free model formatters.'
- id: inspector
  title: Unified Model/Role column in the TUI capacity inspector
  depends_on:
  - identity
  size: medium
  description: 'inspector: replace the fixed-width kind column with a data-driven
    column plan and a unified Model/Role cell (fixes sase-1w9), extend the detail
    strip, keep provider hues readable under selection, recapture goldens, and update
    TUI docs.'
- id: load
  title: Model column in sase agent load and the cap-chip tooltip
  depends_on:
  - identity
  size: small
  description: 'load: add a colored MODEL column and model tokens to the sase agent
    load output, add holder models to the AgentLoadIndicator tooltip, and document
    the new output and JSON keys.'
proposed_by: bbugyi200.athena.1iy
proposed_with: claude/opus
create_time: 2026-12-02 07:08:38
status: done
bead_id: sase-1wd
---

- **PROMPT:** [prompts/202612/capacity_row_models.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/capacity_row_models.md)
- **BEAD:** [sase-1wd](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wd/README.md)

# Plan: Capacity inspector — show each row's model

## Context

The capacity inspector (Agents tab → `,l` or a click on the cap chip) answers "what is
holding my units?" It does not say which model each holder runs, and that is the cost
and speed signal you need when deciding what to kill, hold, or jump to on a full
machine. Consolidated research endorses building it as a **truthfulness** feature, not a
cosmetic one:
`research:202612/capacity_inspector_row_models/capacity_inspector_row_models.md`. Read
it with `sase artifact read` before starting any phase. This plan adopts the research's
requirement adjustments A1–A7. It splits the research's single "column end to end" phase
into a data phase and two independent presentation phases that can run in parallel.

Code facts were re-verified while planning, against sase `4da0e5908a` and the linked
sase-core checkout:

- The capacity-only scan (`RUNNER_SLOT_SCAN_OPTIONS`,
  `src/sase/core/runner_slots/_scan.py`) fully hydrates each retained record through
  `scan_artifact_dir` (sase-core `agent_scan/scanner.rs:hydrate_capacity_candidate`). So
  `AgentMetaWire.model / llm_provider / reasoning_effort / model_alias` and
  `RunningMarkerWire.model / llm_provider` already reach Python. `_record_inputs()` in
  `src/sase/core/runner_slots/_machine_capacity.py` then drops them.
- `MachineCapacityRecordInputs` is a frozen dataclass. The TUI's
  `_capacity_report_visible_signature` freezes `record_inputs` through `repr`, so new
  fields automatically change the signature.
- The report is built off the UI thread (`asyncio.to_thread` in
  `src/sase/ace/tui/actions/event_refresh/_auto_refresh_capacity.py`). `capacity_view()`
  runs on the UI thread and must stay a pure in-memory projection. `_capacity_view.py`
  is documented as stdlib-only.
- The `sase_llm` entry points register every built-in provider as a pluggy plugin.
  `_registry_metadata.provider_metadata` normalizes optional `llm_*` hooks.
  `model_policy._PROVIDER_SUPPORTED_EFFORTS` is a provider-import-free mirror of each
  adapter's `_EFFORT_CLI_ARGS` keys, guarded by
  `tests/llm_provider/test_model_policy.py::test_supported_efforts_match_provider_cli_mechanics`.
  agy and qwen pass `supported={}`.
- `_holding_kind` (`src/sase/core/runner_slots/_capacity_view_rows.py`) returns
  `"wait monitor"` for any `explicit_zero` record before it checks `turn_kind`.
- `render_capacity_row` (`src/sase/ace/tui/modals/_capacity_inspector_render.py`) uses
  fixed widths (`mark_width = 4`, `kind_width = 16`, `name_cap = 40`, 96-cell
  breakpoint). Its overflow guard flattens the whole row to one style.

Related beads: `sase-1wa` (unhonoured recorded effort), `sase-1wb` (`_holding_kind`
explicit-zero), and `sase-1w9` (fractional-weight row overflow) are fixed by phases
`effort`, `identity`, and `inspector`. `sase-1st` (agy explicit effort passthrough) is
adjacent: once it lands, agy's hook simply returns levels and rows start showing
`@effort` without any capacity-code change. `sase-1qb` tracks pre-existing flakiness in
the capacity inspector PNG goldens.

## Requirements (adopted from the research, A1–A7)

- **A1 — every concrete agent row.** This covers holders, queued waiters, zero-weight
  holders, riders, Needs-attention members, and expanded Not-running members. Collapsed
  group rows (`▸ 34 waiting to start`) stay counts and show no model.
- **A2 — never show a non-LLM turn's inherited model.** Verify/wait monitors and gates
  copy their starter's model into their own `agent_meta.json` only so follow-ups can
  inherit it (`src/sase/axe/run_agent_helpers_artifacts.py`). Such rows show their role
  label instead.
- **A3 — recorded launch identity only.** Never re-resolve an alias, read session
  history, use the header launch-default pill, or call `short_model_name()`. Queued rows
  show the **planned** identity, styled recessively, and their detail says the selection
  may change before admission.
- **A4 — unknown is first-class.** An LLM row with no usable model shows a dim `—`,
  never a blank and never a guess. JSON carries `null`.
- **A5 — `@effort` only when honoured.** Show the effort only if the provider's
  honoured-effort capability includes the level. A provider with no declared capability
  counts as unknown, and its recorded effort is shown.
- **A6 — CLI/JSON parity.** The TUI, `sase agent load`, `-j`, and `y` copy all read the
  same report and view. JSON changes are additive only.
- **A7 — fix the row grid while touching it.** This means data-driven clamped column
  widths and per-segment truncation (`sase-1w9`), plus the `_holding_kind` fix
  (`sase-1wb`).

Non-goals for this epic: model sorting, filtering, or grouping; per-model capacity
totals; recoloring the headroom gauge by provider; usage-window correlation; Agents-tab
list slugs; a provider-mix header chip (deferred by the research); and retry-fallback
identity hardening for named multi-step workflows (see Follow-ups).

## Truth rules

These rules apply in every phase.

| Case                                                | Row shows                                                                   | Detail strip                                                       |
| --------------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Running LLM worker                                  | `model[@effort]` in provider hue, `@effort` dim                             | `PROVIDER(model) @ effort ← @alias`                                |
| Verify/wait monitor, gate                           | role label (`verify monitor`, `wait monitor`, `gate`) in cyan, **no model** | `<role> · no model — this turn runs a command`                     |
| `%q(w=0)` LLM worker                                | its real model (kind `worker`, not `wait monitor`)                          | as a running worker                                                |
| Queued waiter                                       | planned model, recessive styling throughout                                 | `planned PROVIDER(model) …; selection may change before admission` |
| Rider                                               | the rider's **own** model, never the holder's                               | own label; holder detail line 3 lists rider models                 |
| No-effort provider (agy, qwen)                      | model only, no `@effort`                                                    | no `@ effort`                                                      |
| Same slug under two providers in one view           | `provider/model`                                                            | unchanged                                                          |
| Warning-severity model advisory                     | trailing `⚠` (info advisories stay off rows)                                | existing advisory marker                                           |
| Missing, empty, or `@`-prefixed model on an LLM row | dim `—`                                                                     | `model unknown`                                                    |
| Legacy packed `claude/opus`-style values            | passed through as recorded                                                  | passed through                                                     |
| Collapsed Not-running group                         | nothing                                                                     | unchanged                                                          |

## Architecture and boundary

Data flows `agent_meta.json` → capacity-only scan (unchanged) →
`MachineCapacityRecordInputs` (new fields, derived off-thread) → `capacity_view` rows
(new `CapacityModelIdentity`) → TUI inspector, `sase agent load`, and the cap-chip
tooltip. The Rust admission snapshot and its `#[serde(deny_unknown_fields)]` wire stay
untouched, and admission never reads models.

**Rust boundary (`decisions:rust-core-required`).** This epic makes no sase-core change
and does not move the `sase-core-revision.txt` pin. The capacity view projection already
lives in Python and is shared by CLI and TUI. The new code adds presentation fields and
two thin display guards: empty or `@`-prefixed models become unknown, and monitor/gate
turns are suppressed. Recorded strings otherwise pass through untouched. The private
Rust `recorded_identity()` normalization in `agent_models.rs` is **not** ported. Effort
capability is provider-adapter metadata, which is Python plugin territory by nature.
**Reopen trigger:** if legacy packed values visibly surface in rows, or a non-Python
frontend needs the capacity view, expose a public batched recorded-identity projection
from sase-core (a sibling of `summarize_agent_models`) and move the pin. Do not port the
rules.

Other governing decisions: `decisions:size-alias-effort-ladder` (agy expresses effort
through the slug and carries no `@effort`) and `decisions:project-labels-never-keys`
(detail-strip project labels keep flowing through `project_display_name_for`).

**Performance.** All registry lookups (effort capability, advisory severity) happen in
the off-thread report builder and land on the report as plain data. Render paths do no
I/O and never call resolvers, config, or plugin discovery. Provider palette lookups must
stay memory-only. Do not weaken `DISPLAY_RESCAN_INTERVAL_SECONDS` and do not add per-row
reads. Follow the `tui_perf.md` memory note (read it with `/sase_memory_read`).

## Phase effort — Honoured-effort provider capability (small)

Fixes `sase-1wa`.

1. Add an optional hookspec `llm_supported_reasoning_efforts() -> list[str]`
   (`firstresult`) in `src/sase/llm_provider/_hookspec.py`. Implement it on every
   built-in adapter by returning the keys of that adapter's existing effort map:
   - claude: `_EFFORT_CLI_ARGS`
   - codex: `EFFORT_CLI_ARGS`
   - grok: `_grok_invocation._EFFORT_CLI_ARGS`
   - muse: `MUSE_EFFORT_CLI_ARGS`
   - opencode: `_EFFORT_CLI_ARGS`
   - fakey: `_EFFORT_CLI_ARGS`
   - agy and qwen: `[]`
2. Normalize the hook in `_registry_metadata.provider_metadata` as
   `supported_reasoning_efforts: list[str] | None`, with `None` when the hook is absent.
3. In `src/sase/llm_provider/registry.py`, add two accessors:
   - `provider_supported_reasoning_efforts(provider) -> frozenset[str] | None`
   - `reasoning_effort_is_honoured(provider, effort) -> bool`. It returns `True` when
     the provider is empty or unknown, or its capability is `None` ("unknown → show").
     It returns `False` only when a declared capability excludes the level.

   Both accessors must use the existing in-memory registry metadata cache. A registry
   failure degrades to `None` / `True`, never raises.

4. `src/sase/llm_provider/model_label.model_value_text`: after provider resolution, drop
   the `@ <effort>` suffix when the effort is not honoured. Every surface that uses it
   gets the fix: the agent detail panel, `sase agent show`, the restart preview, and the
   metadata pager.
5. `src/sase/ace/tui/models/artifact_files._restart_model_directive`: never emit an
   `@effort` the provider cannot honour. An agy record with `reasoning_effort="xhigh"`
   must restart as `%model:agy/gemini-3.8-flash-high`.
6. Readers only: keep recording launch metadata as it is today. Existing records already
   carry the unhonoured default, so readers must suppress it either way.
7. Tests:
   - Hook output equals `model_policy._PROVIDER_SUPPORTED_EFFORTS` for every built-in.
     Extend the existing sync test or add a sibling module.
   - Accessor semantics: unknown provider, missing hook, honoured level, and unhonoured
     level.
   - `model_value_text`: agy with `xhigh` shows no suffix; claude keeps `@ xhigh`.
   - Restart directive: agy omits the effort; claude keeps it.
8. Docs: add the hook to `docs/contribute/plugin-api.md`. Read the `docs_writing.md`
   memory note first.
9. After `sase tool run check` passes, close `sase-1wa` with
   `sase bead close sase-1wa --note "<what you verified>"`.

## Phase identity — Model identity in the capacity report and shared view (medium)

Fixes `sase-1wb`. This phase adds data and formatters only. It changes no visible TUI or
CLI output except the `_holding_kind` label fix.

1. **Record inputs** (`_machine_capacity.py`).
   - Add the following fields to `MachineCapacityRecordInputs`, each defaulting to
     `None` so existing test doubles keep working: `model`, `llm_provider`,
     `reasoning_effort`, `model_alias`, and `model_advisory_severity`.
   - Fill them in `_record_inputs()`:
     - Read from `agent_meta`. When `agent_meta.model` is empty, fall back to the
       running marker's `model` / `llm_provider`; effort and alias still come from
       `agent_meta`.
     - Strip values. An empty or `@`-prefixed model makes the whole identity `None`.
     - When `turn_kind == "monitor"` or `turn_role == "gate"`, set every model field to
       `None` (A2).
     - Set `reasoning_effort` to `None` when `reasoning_effort_is_honoured(...)` is
       `False` (A5).
     - Set `model_advisory_severity` from `model_advisory_for(model)`.
   - Import registry code lazily inside the builder and memoize lookups per distinct
     provider or model within one build. Any registry failure degrades to "capability
     unknown, no advisory" and never breaks the report.
   - Serialize the new keys additively in `machine_capacity_report_to_json_dict`
     `record_inputs` entries. This is what `sase agent load -j` and the inspector's `y`
     copy emit.
2. **View model** (`_capacity_view.py`, `_capacity_view_rows.py`; stays stdlib-only).
   - Add a frozen `CapacityModelIdentity` with fields `model`, `provider`, `effort`,
     `alias`, `advisory_severity`, `qualified=False`, and `planned=False`. Give it a
     `slug` property that returns `provider/model` when `qualified` is set.
   - Add `model: CapacityModelIdentity | None = None` and `role: str | None = None` to
     `CapacityHoldingRow`, `CapacityRiderRow`, and `CapacityQueuedRow`.
   - Add `member_models` and `member_roles` tuples to `CapacityIdleGroup`, parallel to
     `members` and `member_artifact_dirs`.
   - Set `role` to `"verify monitor"`, `"wait monitor"`, or `"gate"` for non-LLM turns
     and to `None` for LLM turns. On an LLM row, `model is None` means unknown.
   - Mark queued identities `planned=True`.
   - Add a final collision pass over every identity in the view: a slug recorded under
     two or more distinct providers gets `qualified=True`.
   - Export the new type through the lazy map in `sase/core/runner_slots/__init__.py`.
3. **`_holding_kind` fix (`sase-1wb`).** Check the turn before the weight:
   - a monitor turn is `wait monitor` when its weight source is `explicit_zero` and
     `verify monitor` otherwise;
   - then `gate`, then `parallel member`, then `worker`.

   An explicit-zero LLM worker is now `worker`. Share one turn-role helper between
   `kind` and the new `role` field. If an existing fixture or golden models a `-w 0`
   wait monitor without a monitor turn, fix the fixture (`turn_kind="monitor"`) rather
   than recapturing goldens in this phase.

4. **Shared Textual-free Rich formatters.** Extend
   `src/sase/llm_provider/model_label.py`, or add a sibling module if that would exceed
   size limits.
   - `recorded_model_value_text(model, provider, effort, alias, advisory_severity)`
     renders the existing `PROVIDER(model) @ effort ← @alias` grammar as a **pure
     formatter** over recorded facts, with no alias or provider resolution.
     `model_value_text` resolves first and then delegates to it, so the grammar stays
     single-sourced.
   - `compact_model_token(identity, *, show_effort=True, max_cells=None, planned=False, dark=True)`:
     - Render the slug in `provider_text_palette(provider).subject_style` and `@effort`
       in its `detail_style`, the same two-tone recipe as `build_calm_default_pill`.
     - Add a trailing ` ⚠` only for `warning` severity.
     - Middle-truncate the slug to `max_cells` while always keeping `@effort` and `⚠`.
     - `planned` uses recessive styling throughout.
     - `dark=False` picks light-theme-safe hues (the `secondary_style` tier of
       `provider_style_for`).
     - No provider emoji.
   - Move `middle_truncate` from the TUI renderer to a Textual-free location if the
     formatter needs it, and keep the old import working.
5. **Tests.** `tests/test_capacity_view.py` is already 563 lines, so add a new module,
   for example `tests/test_capacity_view_models.py`. Cover:
   - record-input derivation: monitor and gate suppression, empty and `@`-prefixed
     models, running-marker fallback, agy effort gating, advisory severity, and
     registry-failure tolerance;
   - additive JSON keys;
   - a changed visible signature when only a model changes;
   - projection onto holder, rider, queued, attention, and expanded-member rows;
   - collision qualification;
   - both `_holding_kind` cases;
   - formatters: truncation keeps `@effort` and `⚠`, planned styling, qualified slugs,
     the light-theme branch, and `model_value_text` parity.
6. After `sase tool run check` passes, close `sase-1wb` with `sase bead close`.

## Phase inspector — Unified Model/Role column in the TUI capacity inspector (medium)

Fixes `sase-1w9`.

1. **Column plan.** Add a new sibling module, for example
   `src/sase/ace/tui/modals/_capacity_inspector_columns.py`, to keep files under the
   size limit. Compute one plan per `build_capacity_options()` pass across **all** agent
   rows, including folded group members, so expanding a group never shifts the rails:
   - The mark column is content-fit to the widest mark (`▰0.25`, `#10`), which fixes
     `sase-1w9`.
   - Name is clamped to about 14..34 cells, with middle truncation.
   - Model/Role is clamped to about 10..34 cells.
   - Age stays 8 cells, right-aligned.
   - Note gets the remainder, with a **16-cell floor**.
   - When space runs short, shrink name first, then model, then switch to the narrow
     caps.
   - Keep the 96-cell wide/narrow breakpoint.
2. **Row rendering.** `render_capacity_row` takes the plan and a pre-styled Model/Role
   cell instead of `kind`. The overflow guard truncates per segment and never flattens
   styles. Cell content by row:
   - LLM row: `compact_model_token`.
   - Non-LLM row: the role label in the existing cyan.
   - LLM row with unknown model: dim `—`.
   - Collapsed group row: blank.
   - Parallel member: its model in the column, with `parallel` prepended to the note.
   - Queued row: the planned token.
   - Rider: its own model.
   - Attention member and expanded Not-running member: the member's model or role.

   The cyan `kind` column goes away at every width; kind stays in the detail strip.

3. **Narrow layout (< 96 cells).** Every row keeps a compact model token, but `@effort`
   is dropped for **all** rows at once. Decide this per plan, never per row, because a
   per-row drop would falsely imply "no effort". Queued rows keep their model, and
   blockers truncate with `…`.
4. **Detail strip** (`render_detail`).
   - Line 1 appends `recorded_model_value_text`, for example
     `… · worker · bob-cli · CODEX(gpt-6-astra) @ xhigh ← @large`.
   - Queued rows read `planned CODEX(…) …; selection may change before admission`.
   - Monitor and gate rows state the role and `no model — this turn runs a command`.
   - A holder's line 3 lists rider models when riders exist.
   - Member rows show the member's model.
   - An unknown model reads `model unknown`.
5. **Selection and theme.**
   - In `styles.tcss`, give
     `CapacityInspectorModal #capacity-inspector-options > .option-list--option-highlighted`
     the same translucent highlight `#agents-list` uses (currently
     `background: #0062FF 30%`), so provider hues survive the highlight bar.
   - Thread `dark` from the screen's `_current_dark_theme()` into the options builder
     and token renderer, and rebuild on theme change.
   - Planned, unknown, and no-model states must differ in text, not color alone.
6. **Render-path hygiene.** Confirm that `provider_cli_status_color_map()` and the
   palette lookups are memory-only on the render path. If one can trigger discovery when
   cold, warm it in the off-thread report builder instead.
7. **Tests.**
   - Column-plan units, including the `sase-1w9` repro: a `▰0.25` row keeps all spans
     and its full `11m` age.
   - Cell rendering for each truth-rule row.
   - The narrow all-rows effort drop.
   - Detail-strip lines.
   - The light-theme branch.
   - `build_capacity_options` integration in `tests/ace/tui/modals/`.
8. **Goldens.**
   - Extend the capacity-inspector visual fixtures
     (`tests/ace/tui/_machine_capacity_report_feed_helpers.py` and
     `tests/ace/tui/visual/test_ace_png_snapshots_capacity_inspector.py`) with mixed
     providers. Include claude, codex, grok, agy (no effort), and a muse contributor
     model with a warning advisory, plus a verify monitor, a queued planned row, a
     fractional-weight holder, and a rider.
   - Recapture with
     `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_capacity_inspector.py`
     through `/sase_monitor`, and inspect every created or updated group in the report.
     Also confirm that the Agents-tab capacity goldens did not drift.
   - Do not relax pixels or raise timeouts. An `unstable` capture matches `sase-1qb`;
     note it on your phase bead instead.
9. **Docs.** Update the Capacity inspector section of
   `docs/reference/tui/agents-tab-grouping.md` (read the `docs_writing.md` memory note
   first).
10. After verification, close `sase-1w9` with `sase bead close`.

## Phase load — Model column in sase agent load and the cap-chip tooltip (small)

1. **`src/sase/agents/cli_load.py`.**
   - Add a colored `MODEL` column right after `NAME` in the Using-capacity table and the
     Queued table. Keep `KIND` for compatibility; Rich auto-sizes the columns.
   - The zero-weight, rider, and Needs-attention lines also gain the token.
   - Use the shared `compact_model_token` with full effort and no truncation, so the CLI
     color rule (`cli_rules.md`) is met.
   - Non-LLM rows leave `MODEL` empty because `KIND` already names the role. LLM rows
     with an unknown model show a dim `—`. Queued rows use the planned styling.
2. **`src/sase/ace/tui/widgets/agent_load_indicator.py`.** In `_view_holder_lines`, the
   parenthetical becomes the model slug with honoured effort for LLM holders, for
   example `• sase-1w8.3 (opus@xhigh): 1`. Non-LLM holders keep the role or kind, and
   unknown models fall back to the kind. The tooltip stays plain text.
3. **Tests.**
   - `tests/test_agent_load_cli.py`: table output for mixed providers, a monitor, a
     queued row, and an unknown model.
   - The `-j` payload carries the new `record_inputs` keys.
   - `tests/ace/tui/widgets/test_agent_load_indicator.py`: tooltip lines.
4. **Docs.** Read the `docs_writing.md` memory note first.
   - In the "What holds capacity" section of `docs/reference/runner-slots.md`, cover the
     MODEL column and the truth rules: monitors and gates never show an inherited model,
     queued rows are planned, `—` means unknown, and effort appears only when honoured.
   - Document the boundary that a named multi-step workflow's in-process retry fallback
     shows the launch model until finalize. Anonymous workflows reconcile at the retry
     invocation.
   - In `docs/reference/cli/agent.md`, cover `sase agent load` output and the additive
     JSON keys. Regenerate any generated CLI docs with `just fix`.

## Verification (every phase)

- Run `sase tool run check` (`decisions:check-full-is-explicit`; never `check-full`
  unless explicitly told). Run `just fix` first. Read the `lint_and_test.md` memory
  note.
- Phase `inspector` also runs the targeted PNG capture above and inspects the report.
  The other phases must not change goldens. If one does, explain why on the phase bead.
- Each phase leaves the tree green on its own. Phases `inspector` and `load` touch
  disjoint files (TUI modal, CSS, and TUI docs vs. CLI, tooltip widget, and
  runner-slots/CLI docs), so they can run in parallel.

## Out of scope and follow-ups

- No sase-core change and no pin move (see the reopen trigger above).
- No sase memory file changes are planned. None of the notes describe this area.
- **Retry-fallback identity hardening.** Write the fallback model identity into
  `agent_meta` at the switch in `run_agent_exec_retry.py` so named multi-step workflows
  stop showing the launch model until finalize. This is a separate change to the axe
  runner's metadata writes, so it is excluded here. Phase `load` documents the boundary
  and appends a `PROPOSED FOLLOW-UP:` note for it on its phase bead.
- Provider-mix header chip, model sort/filter, column pinning to stop width jitter, and
  dimming `⚠` if it reads loud: revisit only if real use shows the need.
