---
tier: tale
title: Make Gemini 4 Carbon the @xlarge fallback
goal:
  Shipped @xlarge stops rotating Gemini as a primary and uses agy/gemini-4-carbon-high
  only as its fallback, with policy, tests, and docs in step.
size: medium
decisions:
  xlarge_shape:
    ask: Which @xlarge shape should make Gemini 4 Carbon its fallback?
    choices:
      pool:
        (Opus | Astra) || Carbon; Opus and Astra split the work; @large's Astra drops to
        @high
      chain:
        Opus || Astra || Carbon; Opus takes all work while up; Carbon is the second
        fallback
      carbon_first:
        Opus || Carbon || Astra; Opus takes all work while up; Carbon is the first
        fallback
    default: pool
    why:
      Swaps Gemini and the Astra tail in place, keeping a two-provider primary rotation
    answer: chain
proposed_by: bbugyi200.athena.1ox
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 07:43:36
status: wip
---

# Make Gemini 4 Carbon The `@xlarge` Fallback

## Goal

Take Gemini out of the primary rotation of the shipped `@xlarge` size alias and make
`agy/gemini-4-carbon-high` its fallback. Carbon then serves `@xlarge` work only when the
Claude and Codex members cannot. This is the Bob task `sase:carbon-fallback` ("Make
Carbon the fallback model for the `@xlarge` model alias!"). It supersedes the canceled
`sase:disable-gemini` ("Disable Gemini and make Carbon fallback.").

## Current State (verified while planning)

- The shipped aliases are defined only in `src/sase/llm_provider/models.yml` (`aliases:`
  section). User config (`~/.config/sase/sase.yml`) does not override
  `llm_provider.model_aliases.builtin.xlarge`, and the installed sase ships the same
  value.
- Shipped `@xlarge` today:
  `(claude/opus@xhigh | agy/gemini-4-neon-xhigh) || codex/gpt-6.3-astra@xhigh`. The
  Gemini member in the primary pool is **Neon**, not Carbon (the task note guessed
  Carbon). Carbon is not referenced by any shipped alias.
- Shipped `@large` today:
  `claude/opus@high | codex/gpt-6.3-astra@xhigh | agy/gemini-4-neon-high`.
- Carbon has no `-xhigh` slug (`gemini-4-carbon-high|medium|low` only). The policy
  checker `src/sase/llm_provider/model_policy.py` requires every model's first _primary_
  appearance to start at xhigh. So Carbon can only appear in a size alias as a
  non-primary candidate: an ordered-fallback member after the first, or a `(A | B) || C`
  tail. That is exactly the role this task gives it, and it consumes no rung.
- `escalation.top_models` already contains `agy/gemini-4-carbon-high`
  (`src/sase/default_config.yml`, `src/sase/config/escalation.py`). That is unchanged
  here.

## Governing Decision

`decisions:size-alias-effort-ladder`. Primary appearances descend one effort rung per
appearance from `@xlarge` down, and non-primary fallback and tail candidates consume no
rung. Every alias must reach at least two providers. The record's stated cost applies
here: replacing one `@xlarge` member forces edits in `@large`.

Forced consequence, applies to every choice: once Neon leaves `@xlarge`, Neon's first
primary appearance becomes `@large`, so `@large`'s Gemini member must become
`agy/gemini-4-neon-xhigh`. With only `@xlarge` changed, the checker fails with "first
primary appearance must start at '@xhigh'". While planning, I checked every choice below
against `validate_manifest_policy` on an in-memory manifest. Each passed with zero
violations when paired with its listed `@large` value.

## Changes

### 1. `src/sase/llm_provider/models.yml` (the single edit point)

Set `aliases.xlarge.target` and `aliases.large.target` per the decision below. Keep both
`description`s unchanged. Add a short YAML comment above `xlarge` saying that Carbon has
no `-xhigh` slug, so it serves only as a non-primary fallback.

> [!decision] xlarge_shape = pool
>
> - `xlarge`:
>   `(claude/opus@xhigh | codex/gpt-6.3-astra@xhigh) || agy/gemini-4-carbon-high`
> - `large`: `claude/opus@high | codex/gpt-6.3-astra@high | agy/gemini-4-neon-xhigh`.
>   Astra is now an `@xlarge` primary at xhigh, so its `@large` appearance must drop to
>   high.
> - Runtime: Opus and Astra round-robin. Carbon is picked only when both pool members
>   are unavailable (disabled, usage-limited, or CLI missing), without reading the pool
>   cursor.

> [!decision] xlarge_shape = chain
>
> - `xlarge`:
>   `claude/opus@xhigh || codex/gpt-6.3-astra@xhigh || agy/gemini-4-carbon-high`
> - `large`: `claude/opus@high | codex/gpt-6.3-astra@xhigh | agy/gemini-4-neon-xhigh`.
>   Astra is non-primary in `@xlarge`, so it keeps xhigh in `@large`.
> - Runtime: always Opus while it is available, then Astra, then Carbon. No rotation.

> [!decision] xlarge_shape = carbon_first
>
> - `xlarge`:
>   `claude/opus@xhigh || agy/gemini-4-carbon-high || codex/gpt-6.3-astra@xhigh`
> - `large`: same as `chain`.
> - Runtime: always Opus while it is available, then Carbon, then Astra.

### 2. Tests pinning the old shipped values

Update each assertion to the chosen shape. Rename any test whose name describes the old
routing, such as `..._rotates_opus_and_neon_then_falls_back_to_astra` or
`..._exposes_xlarge_astra_tail`. Derive expectations from the shipped selector wherever
the test already does that, and keep literal pins only where a test exists to pin them.
Known sites:

- `tests/llm_provider/test_load_balanced_alias_defaults.py`
  - `_SHIPPED_BALANCED_MEMBERS` (`@xlarge` and `@large` rows).
  - The `@xlarge` rotation, peek, consume, one-eligible-primary, and
    unavailable-primaries-select-tail tests.
  - `test_shipped_large_codex_only_selects_astra`: the expected Astra effort becomes
    `high` under `pool`.
  - For `chain`/`carbon_first`, the `@xlarge` selector mode becomes `fallback`, with
    empty `fallback_members`. Replace the rotation and cursor assertions with
    ordered-fallback assertions: all available → Opus; only codex → Astra; only agy →
    Carbon. Keep the "tail is chosen without touching the load-balancing cursor"
    coverage for whichever candidate is last.
- `tests/llm_provider/test_ordered_fallback_aliases.py`
  - `test_shipped_xlarge_is_a_pool_with_last_resort_astra`.
- `tests/llm_provider/test_provider_priority_routing.py`
  - `test_shipped_large_and_xlarge_honor_priority_and_soft_disable`. It derives members
    via `_shipped_member`. Re-check which provider each priority context now resolves
    to, and adjust the `agy` and `codex` expectations.
- `tests/llm_provider/test_provider_disable_smoke.py`
  - With claude and grok disabled, `out["xlarge"][0]` becomes `codex` under
    `pool`/`chain` and stays `agy` under `carbon_first`.
- `tests/test_agent_hijack_core_escalation.py`
  - The `@xlarge` candidates must contain `codex/gpt-6.3-astra...` and
    `agy/gemini-4-carbon-high`, and no longer contain `agy/gemini-4-neon...`.
  - `@large` candidates contain `agy/gemini-4-neon-xhigh`.
- `tests/test_escalation_facade.py`
  - Run the shipped-candidate tests (`_shipped_alias_candidates`). Under `pool`,
    `test_large_astra_xhigh_avoids_spurious_provider_switch` feeds Astra
    `effort: "xhigh"` with `alias: "@large"`. Update the facts to Astra's new `@large`
    effort (`high`) so the test keeps exercising the same `@large`-member scenario.
  - Add one test that builds `capability_rank`/`escalation_decision` input from the
    shipped `@large` and `@xlarge` candidates. It asserts that a non-aliased
    `agy/gemini-4-neon-xhigh` run now ranks at `@large`, not `@xlarge`, and that
    `agy/gemini-4-carbon-high` still ranks at `@xlarge`. Confirm the exact rank/verdict
    fields against the facade before asserting.
- `tests/test_llm_provider_usage_limit_disable_enforcement.py`: also check this and any
  other test that `just check` flags. The commit that introduced the current pools
  (`b6790783a9`) edited it.

`tests/llm_provider/test_model_policy.py` uses synthetic manifests. It should need no
change, but its shipped-manifest policy test must pass.

### 3. Docs

Follow `docs_writing.md` (read it with `/sase_memory_read`). Generated tables regenerate
from `models.yml`, and prose gets updated only where it states the old routing.

- Run `just fix` to regenerate the `model-alias-defaults` table in
  `docs/reference/providers/models.md`.
- `docs/reference/providers/models.md`, the prose right after that table (currently
  "`@xlarge` is a `(Opus | Neon) || Astra` last-resort ..."). Describe the new `@xlarge`
  shape, `@large` now carrying Neon xhigh (and Astra high under `pool`), and the fact
  that an access error on a paid Gemini member does not rotate.
- `docs/reference/providers/agy.md`
  - The "five shipped size aliases now route Gemini through Neon on `@xlarge` and
    `@large`" paragraph becomes: Carbon is the `@xlarge` fallback, Neon xhigh is on
    `@large`, Hydrogen is below that.
  - The "A Neon (or Carbon) access error ... the Astra last-resort tail" paragraph.
  - The Hydrogen override YAML example: mirror the new shipped `@large` value, with only
    the Gemini member swapped.
- `docs/reference/providers/routing.md` (about line 42) and
  `docs/reference/tui/launch-control-overrides.md` (about line 206): replace "rotate
  across equally eligible Opus and Neon, with Astra as last resort" with the new
  behavior.
- Leave `src/sase/default_config.yml`'s commented `model_aliases` example alone. It is
  documented as grammar examples only, not shipped defaults.

## Verification

Read `lint_and_test.md` with `/sase_memory_read` first.

1. `python -m sase.llm_provider.model_policy --check`. It must print "shipped size-alias
   policy is valid."
2. `just fix`, then `sase tool run check`. Fix every failure that this change caused.
3. Smoke-test the resolved alias in this checkout's venv. Use
   `sase.llm_provider.model_alias_policy.implicit_alias_targets()["xlarge"]` and
   `["large"]`. Confirm both match the chosen strings.

## Out of Scope

- Changing Gemini membership of `@medium`, `@small`, `@xsmall`, or removing Neon from
  `@large`. Only the policy-forced Neon slug bump is in scope.
- Custom aliases in the user's chezmoi config (for example `image`, `#m_swarm`) and
  `escalation.top_models`.
- `sase-core`: alias defaults live only in this repo's `models.yml`. The previous pool
  retune landed without a sase-core change.
- Bob vault files: never edit `~/bob` by hand.
