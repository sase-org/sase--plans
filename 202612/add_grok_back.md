---
tier: tale
title: Restore Grok models to shipped size-alias pools
goal:
  Shipped size-alias pools include Grok alongside Gemini with valid effort descent,
  refreshed docs, and passing policy and routing tests.
size: small
decisions:
  grok_models:
    ask: Which Grok models should return to the shipped size-alias pools?
    choices:
      both:
        Restore grok-4.7 (@large, @xlarge tail) and grok-4.6 (@medium/@small);
        same-provider escalation
      grok46_only:
        Add only grok-4.6 to @medium (@xhigh) and @small (@high); escalating Grok
        crosses providers
    default: both
    why:
      Matches plural 'Grok models' and grok-4.7 -> grok-4.6 ladder; avoids
      cross-provider escalation
    answer: grok46_only
proposed_by: bbugyi200.athena.1o7
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-18 06:29:56
status: wip
---

# Restore Grok models to shipped size-alias pools

Add Grok back to SASE's shipped size-alias pools in `src/sase/llm_provider/models.yml`
while keeping every Gemini Neon, Hydrogen, and Carbon change landed by epic `sase-1zt`
(see `plan:202612/gem_over_grok.md`). Keep Muse Contributor membership, `@xsmall`,
provider tier defaults, Antigravity advisories, and the executable policy rules in
`src/sase/llm_provider/model_policy.py` intact.

This is a manifest, documentation, and test retune in `sase` only. Runtime selection,
multi-candidate last-resort fallback (`(A | B) || C || D`), `supersedes` effort descent,
and `sase-core` capability-rung escalation already support these selectors without
production Python or Rust changes, respecting `decisions:rust-core-required` and
`decisions:size-alias-effort-ladder`.

## 1. Update `src/sase/llm_provider/models.yml`

Edit `aliases.*.target` and the `providers.grok` comment in
`src/sase/llm_provider/models.yml`. Keep descriptions, Gemini members, Muse Contributor
members, `providers.grok.supersedes: {grok-4.7: grok-4.6}`, and all tier defaults
unchanged.

Under `grok_models = both`:

```yaml
aliases:
  xsmall:
    target:
      "claude/claude-haiku-5-5@xhigh | codex/gpt-6-luna@medium |
      agy/gemini-4-hydrogen-medium | muse/muse-spark-1.3-contributor@medium"
  small:
    target:
      "claude/sonnet@high | codex/gpt-6-luna@high | agy/gemini-4-hydrogen-high |
      grok/grok-4.6@medium | muse/muse-spark-1.3-contributor@high"
  medium:
    target:
      "claude/sonnet@xhigh | codex/gpt-6-luna@xhigh | agy/gemini-4-hydrogen-xhigh |
      grok/grok-4.6@high | muse/muse-spark-1.3-contributor@xhigh"
  large:
    target:
      "claude/opus@high | codex/gpt-6.3-astra@xhigh | agy/gemini-4-neon-high |
      grok/grok-4.7@xhigh"
  xlarge:
    target:
      "(claude/opus@xhigh | agy/gemini-4-neon-xhigh) || codex/gpt-6.3-astra@xhigh ||
      grok/grok-4.7@xhigh"
```

Keeping Claude at index 0 and Codex at index 1 in `@large` preserves existing
bootstrap/soft-disable ordering expectations. Placing `grok/grok-4.7@xhigh` as the
second last-resort candidate on `@xlarge` leaves the Opus/Neon primary pool and Astra
first fallback untouched while keeping `@xlarge` reachable on Grok-only setups and
preventing spurious provider switches during `@large` -> `@xlarge` escalation under
`decisions:escalation-floors` and `decisions:below-floor-strands-escalate`. Because
non-primary last-resort tails do not consume a rung under
`decisions:size-alias-effort-ladder`, `grok-4.7` starts at `@xhigh` on `@large`, and
`grok-4.6` continues its lineage descent via `supersedes` at `@high` on `@medium` and
`@medium` on `@small`. Refresh the comment above `providers.grok.supersedes` to reflect
that `grok-4.7` occupies `@large` (and `@xlarge`'s last-resort tail) while `grok-4.6`
continues descent on `@medium` and `@small`.

> [!decision] grok_models = grok46_only Leave `aliases.xlarge.target` and
> `aliases.large.target` unchanged. Add `grok/grok-4.6@xhigh` to `aliases.medium.target`
> and `grok/grok-4.6@high` to `aliases.small.target` (before
> `muse/muse-spark-1.3-contributor`). Because `grok-4.7` has no primary appearance,
> `decisions:size-alias-effort-ladder` and `model_policy.py` require `grok-4.6`'s first
> primary appearance on `@medium` to start at `@xhigh` and descend to `@high` on
> `@small`. Keep the conditional `providers.grok.supersedes` comment intact and note
> that `grok-4.6` starts at `@xhigh` on `@medium` while `@large` has no Grok member.

## 2. Regenerate and refresh documentation

Read `docs_writing.md` via `/sase_memory_read` before editing docs. Run `just fix` to
regenerate the `<!-- BEGIN GENERATED: model-alias-defaults -->` table in
`docs/reference/providers/models.md` directly from `models.yml`.

Update the handwritten prose that `sase-1zt` changed to say Grok left the shipped pools:

- `docs/reference/providers/models.md`: update the paragraph below the generated
  `model-alias-defaults` table. State that Gemini Flash is no longer a shipped pool
  member while Grok is included alongside Gemini: `@xlarge` rotates Opus and Neon with
  Astra then Grok 4.7 as last resort; `@large` includes Opus, Astra, Neon High, and Grok
  4.7; `@medium` and `@small` include Hydrogen and Grok 4.6 alongside Sonnet, Luna, and
  Muse Contributor; `@xsmall` stays on Haiku, Luna, Hydrogen Medium, and Muse
  Contributor. Keep the Neon paid-access override note, invocation-error note, and
  whole-selector temporary-override note intact.
- `INSTALL.md`: in the Required `One coding-agent CLI` row, restore Grok's wording to
  match Muse
  (`never auto-detected — select it with a provider/model directive, though shipped size aliases may route to it`).
- `README.md` and `docs/contribute/llm-invocation.md`: replace the wording saying Grok
  needs `%model:grok/<model>` or a custom size route with the shared Muse/Grok wording
  that whichever shipped size aliases currently target Grok or Muse can select that
  provider whenever its executable is available (linking the generated table).
- `docs/reference/macros/directive-syntax.md`: restore line 37 to
  `%model:grok/grok-4.7         # xAI Grok Build — never auto-detected; also in alias selectors`.
- `docs/reference/providers/agent-clis.md` and `docs/reference/providers/grok.md`:
  replace "shipped size aliases no longer include a Grok member" with wording that
  whichever shipped size aliases currently target Grok can select it whenever a `grok`
  executable is available, linking the generated table. Keep the credential-based Grok
  usage-window paragraph in `grok.md` untouched.
- `docs/reference/providers/agy.md`: adjust the sentence about Neon invocation errors
  failing to rotate to the last-resort tail so it does not imply Astra is the sole tail
  member; keep the Gemini tier summary, Hydrogen override example, and `@effort` note
  intact.
- `docs/reference/providers/routing.md` and
  `docs/reference/tui/launch-control-overrides.md`: update the two `@xlarge`
  descriptions from "with Astra as last resort" to "with Astra, then Grok 4.7, as last
  resort", keeping links to the generated table.

> [!decision] grok_models = grok46_only In `docs/reference/providers/models.md`, state
> that `@xlarge` and `@large` stay on Claude, Codex, and Gemini Neon (no Grok), while
> `@medium` and `@small` include Grok 4.6 alongside Hydrogen and Muse Contributor. Leave
> `docs/reference/providers/agy.md`, `docs/reference/providers/routing.md`, and
> `docs/reference/tui/launch-control-overrides.md` unchanged because `@xlarge` is
> unchanged. Still update `INSTALL.md`, `README.md`,
> `docs/contribute/llm-invocation.md`, `docs/reference/macros/directive-syntax.md`,
> `docs/reference/providers/agent-clis.md`, and `docs/reference/providers/grok.md`
> because shipped size aliases (`@medium`, `@small`) route to Grok again.

## 3. Update tests

Keep `tests/_model_alias_defaults_fixture.py` unchanged; update only tests that assert
against `real_model_alias_defaults` or the updated doc wording:

- `tests/llm_provider/test_load_balanced_alias_defaults.py`:
  - Update `_SHIPPED_BALANCED_MEMBERS` to include the restored Grok members in exact
    order and effort rung.
  - Update `test_shipped_size_aliases_use_balanced_gemini_pools`: drop the
    `not any(member.startswith("grok/") ...)` check and assert Grok appears on `@small`,
    `@medium`, `@large`, and `@xlarge` (absent on `@xsmall`), while keeping the
    no-Flash, Gemini-present, no-`@effort`-on-`agy`, and multi-provider assertions.
  - Update `test_shipped_xlarge_rotates_opus_and_neon_then_falls_back_to_astra`: assert
    `selector.fallback_members == ("codex/gpt-6.3-astra@xhigh", "grok/grok-4.7@xhigh")`,
    add `("grok/", "grok/grok-4.7", "xhigh")` to the single-provider loop, and verify
    Codex+Grok availability selects Astra before Grok 4.7.
  - Extend tail cursor-isolation coverage to prove Grok-only availability on `@xlarge`
    selects `grok/grok-4.7@xhigh` without touching `llm_lb.json`, and add a Grok-only
    `@large` selection test mirroring `test_shipped_large_codex_only_selects_astra`.
  - Keep `test_shipped_size_aliases_follow_the_effort_ladder` passing with both Gemini
    slug descent and `continued_from = {"grok/grok-4.6": "grok/grok-4.7"}`.
- `tests/llm_provider/test_ordered_fallback_aliases.py`: update
  `test_shipped_xlarge_is_a_pool_with_last_resort_astra` to expect both tail candidates
  (`codex/gpt-6.3-astra@xhigh`, `grok/grok-4.7@xhigh`) and verify Astra precedes Grok
  when both are available while Grok-only availability selects `grok/grok-4.7@xhigh`.
- `tests/llm_provider/test_provider_priority_routing.py`: include `"grok"` in the mocked
  `registered_provider_names` in
  `test_shipped_large_and_xlarge_honor_priority_and_soft_disable`. Keep the `agy`
  priority + Claude soft-disable checks; add checks that `grok` priority picks
  `grok/grok-4.7@xhigh` on `@large` without preempting `@xlarge`'s primary pool, that
  hard-disabling `claude` and `agy` selects Astra on `@xlarge` (even with `codex`
  soft-disabled), and that hard-disabling `claude`, `agy`, and `codex` selects
  `grok/grok-4.7@xhigh` on both `@large` and `@xlarge`.
- `tests/test_agent_hijack_core_escalation.py`: extend
  `test_build_alias_candidates_exposes_xlarge_astra_tail` to verify
  `grok/grok-4.7@xhigh` appears in `@large` and `@xlarge` candidates (after Astra in
  `@xlarge`).
- `tests/test_escalation_facade.py`: add tests proving `grok/grok-4.6@high` on `@medium`
  escalates same-provider to `grok/grok-4.7@xhigh` on `@large`, and that
  `grok/grok-4.7@xhigh` on `@large` avoids a spurious provider switch on `tale_plan`,
  `epic_plan`, `question`, and `strand` triggers.
- `tests/test_docs_getting_started_providers.py`: update the expected Grok comment in
  `test_macro_model_comments_avoid_overloaded_explicit_only_wording` to match
  `docs/reference/macros/directive-syntax.md`.
- `tests/test_llm_provider_usage_limit_disable_enforcement.py`: keep
  `test_codex_captured_failure_disables_small_pool_member` and restore
  `test_grok_captured_failure_disables_small_pool_member` exercising
  `_GROK_USAGE_BALANCE_EXHAUSTED` against `@small`'s Grok member.

> [!decision] grok_models = grok46_only In `test_load_balanced_alias_defaults.py`,
> update only `@medium` (`grok/grok-4.6@xhigh`) and `@small` (`grok/grok-4.6@high`) in
> `_SHIPPED_BALANCED_MEMBERS`, assert Grok appears only on `@medium` and `@small`, and
> leave the `@xlarge` and `@large` tail/fallback tests in
> `test_load_balanced_alias_defaults.py`, `test_ordered_fallback_aliases.py`, and
> `test_agent_hijack_core_escalation.py` unchanged. In
> `test_provider_priority_routing.py`, keep `@large`/`@xlarge` checks unchanged and add
> a focused check that `grok` priority selects `grok/grok-4.6@xhigh` on `@medium` and
> `grok/grok-4.6@high` on `@small`. In `test_escalation_facade.py`, verify that
> `grok/grok-4.6@xhigh` on `@medium` escalates cleanly to `@large` via
> `floor_alias_fallback` (cross-provider). Still update
> `test_docs_getting_started_providers.py` and add the Grok `@small` usage-limit disable
> test in `test_llm_provider_usage_limit_disable_enforcement.py`.

## 4. Verification

Read `lint_and_test.md` via `/sase_memory_read`. No TUI visual PNG snapshot tests use
`real_model_alias_defaults`, so no visual snapshot run is expected.

1. Run `just fix` to regenerate `docs/reference/providers/models.md` and format changed
   files.
2. Run `just model-policy-check` and confirm zero policy violations.
3. Run the focused pytest suite covering every touched and dependent test file:
   `tests/llm_provider/test_load_balanced_alias_defaults.py`,
   `tests/llm_provider/test_model_policy.py`,
   `tests/llm_provider/test_model_alias_defaults.py`,
   `tests/llm_provider/test_ordered_fallback_aliases.py`,
   `tests/llm_provider/test_provider_disable_smoke.py`,
   `tests/llm_provider/test_provider_priority_routing.py`,
   `tests/test_agent_hijack_core_escalation.py`, `tests/test_escalation_facade.py`,
   `tests/test_docs_getting_started_providers.py`,
   `tests/test_llm_provider_usage_limit_disable_enforcement.py`,
   `tests/test_pooled_alias_single_consumption_soft_disable.py`,
   `tests/test_render_model_docs.py`,
   `tests/doctor/test_checks_providers_model_policy.py`, and
   `tests/test_manifest_synthetic_exercise.py`.
4. Run `sase tool run check` (or finish through prepared monitor completion under
   `decisions:guarded-recipes`, `decisions:check-full-is-explicit`, and
   `decisions:handoffs-end-through-host-completion`) and declare the `sase` commit
   through `/sase_final`.

## Out of scope

- `sase-research-artifacts` (`@xxl`, `@image`, `research_swarm.md` optional `grok=false`
  / `grok_model: grok/grok-4.7@xhigh`) and `chezmoi` (`ace.snippets.rsa`) are left
  unchanged because this task targets SASE's shipped size model alias pools.
- No memory note edits are required: `decisions:size-alias-effort-ladder` already
  documents `grok-4.7` on `@large` and `grok-4.6` on `@medium`/`@small`, and
  `sase_sizes.md` names only `@xsmall` through `@xlarge`.
