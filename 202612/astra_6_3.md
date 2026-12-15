---
tier: tale
title: Make SASE use GPT-6.3-Astra
goal:
  Route sase's, the research swarm's, and the user's chezmoi flagship Codex work to
  gpt-6.3-astra.
size: medium
decisions:
  size_aliases:
    ask:
      Should @large, @xlarge, and the bare `codex` default run Codex on GPT-6.3-Astra?
    choices:
      both:
        "@large, @xlarge, and the Codex `large` tier all move from gpt-6.1-sol to
        gpt-6.3-astra"
      xlarge_only:
        Only @xlarge's Codex fallback moves; @large and the bare `codex` default stay on
        gpt-6.1-sol
    default: both
    why:
      The task wants 6.3 Astra as the Codex flagship; Codex now calls gpt-6.1-sol
      previous-gen.
    answer: both
  astra_alias:
    ask: Should the `astra` short alias move to gpt-6.3-astra?
    choices:
      move: "`astra` means gpt-6.3-astra, and gpt-6-astra becomes `gpt6astra`"
      keep: "`astra` stays on gpt-6-astra, and gpt-6.3-astra gets `gpt63astra`"
    default: move
    why:
      "`astra` should reach the current Astra; versioned names match the other Codex
      aliases."
    answer: move
  research_defaults:
    ask: Should the research-swarm plugin's Codex defaults move to GPT-6.3-Astra?
    choices:
      all:
        codex_model, the @image alias, and the @audio alias all use gpt-6.3-astra at
        their current efforts
      codex_only: Only the codex_model default moves; @image and @audio keep gpt-6.1-sol
      none: The plugin is untouched; only your chezmoi `rsa` macro switches to 6.3 Astra
    default: all
    why:
      Your own `rsa` macro already overrides both the Codex researcher and the image
      agent to Astra.
    answer: all
  sol_alias:
    ask:
      Should the chezmoi `sol_or_grok` custom alias be renamed `astra_or_grok` as its
      Codex member moves to gpt-6.3-astra?
    choices:
      rename:
        Becomes astra_or_grok on codex/gpt-6.3-astra@xhigh; @sol_or_grok stops resolving
      update:
        Keeps the sol_or_grok name on codex/gpt-6.3-astra@xhigh, so the name stops
        matching
      delete: Removes the unreferenced sol_or_grok and opus_or_grok aliases
    default: rename
    why:
      Nothing references the alias, so renaming it costs nothing and keeps the name
      accurate.
    answer: rename
proposed_by: bbugyi200.athena.1mr
proposed_with: claude/opus
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-14 21:35:57
status: wip
---

# Plan: Make SASE Use GPT-6.3-Astra

## Goal

Make sase, its research-swarm plugin, and the user's chezmoi-managed SASE and Codex
configuration route their flagship Codex work to **GPT-6.3-Astra** (`gpt-6.3-astra`).
Codex now ranks this model first: "Our most capable and intuitive model."

## What exploration found

The task note says "use Astra 6.3 in place of Astra 6.2". However, **nothing in sase,
its linked repos, or chezmoi references GPT-6.2-Astra**. The stale Codex references are
these:

| Where                                                                                   | Today                                                                               | Notes                                                            |
| --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| sase `src/sase/llm_provider/models.yml` Codex catalog                                   | `gpt-6-astra` (short alias `astra`), `gpt-6.1-sol`, …                               | `gpt-6.3-astra` is missing from the catalog                      |
| sase `models.yml` Codex `tiers.large`                                                   | `gpt-6.1-sol`                                                                       | The bare `codex` default                                         |
| sase `models.yml` `aliases.large` / `aliases.xlarge`                                    | `codex/gpt-6.1-sol@xhigh`                                                           | The Codex member of the shipped size aliases                     |
| sase `sase/macros/reads.md` (the `cdx` agent)                                           | `%model:codex/gpt-6.1-sol`                                                          |                                                                  |
| sase-research-artifacts `research_swarm.md`, `default_config.yml` (`@image` / `@audio`) | `codex/gpt-6.1-sol@xhigh` / `@high`                                                 |                                                                  |
| chezmoi `home/dot_config/sase/sase.yml`                                                 | `rsa` macro: `image_model=gpt-6-astra,codex_model=gpt-6-astra`                      | The only real "Astra" usage                                      |
| chezmoi `sase.yml`                                                                      | `codex: "gpt-5.6-sol"` macro; `sol_or_grok` custom alias: `codex/gpt-5.6-sol@xhigh` | The `codex` macro feeds `m_codex`, `m_opus_codex`, and `m_swarm` |
| chezmoi `home/dot_codex/config.toml`                                                    | `model = "gpt-5.6-sol"`                                                             | The interactive Codex default model                              |

The local Codex CLI (v0.177.4) model cache (`~/.codex/models_cache.json`, fetched
2026-12-15) confirms these facts:

- The slug is `gpt-6.3-astra`. It is listed at priority 1 and supports `xhigh`.
- `gpt-5.6-sol` and `gpt-5.6-terra` are hidden and **retire on 2026-12-23**. Every
  chezmoi `gpt-5.6-sol` reference must therefore change soon regardless of this task.

Shipped size aliases have never used Astra: sase moved Codex from Astra to Sol in
`682089c845`. Making 6.3 Astra the Codex flagship is therefore a deliberate routing
change, recorded as the `size_aliases` decision. sase always passes `--model` to
`codex exec`, so the Codex `config.toml` default only affects interactive Codex
sessions, not SASE agents.

sase-core holds no shipped model data; its `gpt-*` strings are test fixtures. sase-nvim,
sase-telegram, sase-github, and sase-listen have no model IDs. No sase memory note names
a Codex model, so no memory change is needed.

## Governing decisions

- `decisions:size-alias-effort-ladder`: governs how the new model enters the size
  aliases. `gpt-6.3-astra`'s first ladder appearance is as the `@large` pool member, at
  `xhigh`. The `@xlarge` Codex entry is a non-primary `||` candidate and consumes no
  rung. No lower alias uses another Astra or Sol model (the lower aliases use
  `gpt-6-luna`), so no `supersedes` entry is needed. Under `xlarge_only`,
  `gpt-6.3-astra` appears only as a non-primary fallback and the ladder is unchanged.
- `decisions:global-install-is-human-only`: never reinstall sase or the plugin globally.
  Changes to shipped defaults reach the user's runtime only after the user updates their
  install, so say this in the final report.
- `decisions:check-full-is-explicit`: verify with `check` only.

## Changes

### A. sase (this repo)

1. **`src/sase/llm_provider/models.yml`**, Codex provider:
   - Insert `gpt-6.3-astra` as the **first** `models` entry; Codex's own picker ranks it
     first. Keep `gpt-6-astra` and `gpt-6.1-sol`, which are still live models.
   - Short aliases. Manifest load rejects duplicate aliases, so keep them unique.

     > [!decision] astra_alias = move Set `gpt-6.3-astra: astra` and change
     > `gpt-6-astra: astra` to `gpt-6-astra: gpt6astra`.

     > [!decision] astra_alias = keep Add `gpt-6.3-astra: gpt63astra` and leave
     > `gpt-6-astra: astra` alone.

   - `size_aliases = both`:
     - Change `tiers.large` from `gpt-6.1-sol` to `gpt-6.3-astra`.
     - Replace the Codex member of **both** `aliases.large.target` and
       `aliases.xlarge.target` with `codex/gpt-6.3-astra@xhigh`. Leave the Claude and
       Grok members untouched.
   - `size_aliases = xlarge_only`: change only the Codex member of
     `aliases.xlarge.target`. Leave `tiers.large` and `aliases.large` alone.
   - `src/sase/llm_provider/model_policy.py` requires every alias member to name a
     catalogued model, so make the catalog insert in the same edit.

2. **`src/sase/default_config.yml`**: update the commented
   `llm_provider.model_aliases.builtin` example (the `large` and `xlarge` lines near
   line 2040) to show the same Codex member as the shipped aliases. The project gotchas
   note says this file stays in step with config value changes.
3. **`sase/macros/reads.md`**: change the `cdx` agent's `%model:codex/gpt-6.1-sol` to
   `%model:codex/gpt-6.3-astra`. In `tests/test_macro_swarm_local_helpers.py`, assert
   that the new string is present and that `codex/gpt-6.1-sol` is absent.
4. **Generated docs**: read the `docs_writing` reference memory first. Then run
   `just fix` to regenerate the generated model tables:
   - in `docs/reference/providers/models.md`: the catalog, short-alias, size-alias, and
     tier tables
   - in `docs/reference/providers/codex.md`: the `model-tiers-codex` block

   Do **not** rewrite hand-written examples that mention `gpt-6.1-sol` (CLI help
   placeholders, directive examples). They are still valid model IDs.

5. **Tests that pin shipped values**. Update them to the chosen decision branches:
   - `tests/test_llm_provider_codex_basic.py`:
     - the tier-default `resolve_model_name()` / `resolve_model_name("large")`
       assertions
     - the default-invocation `--model` assertions near lines 156 and 256
     - under `size_aliases = both` only, `gpt-6.1-sol` becomes `gpt-6.3-astra`
     - leave the explicit legacy `gpt-5.6-sol` override test alone
   - `tests/test_llm_provider_core.py::test_model_short_alias_map_contains_codex_entries`:
     add the `gpt-6.3-astra` entry, and adjust the `gpt-6-astra` entry per
     `astra_alias`.
   - `tests/test_model_picker_options.py`: assert that `gpt-6.3-astra` is among the
     Codex option ids.
   - Leave tests that only use `gpt-6.1-sol` or `gpt-6-astra` as arbitrary fixture data
     unchanged. This covers the capacity inspector, hijack panel, stats goldens, and
     visual fixtures, which pin their own data. If a PNG snapshot fails, investigate it;
     do not regenerate it blindly.
6. Read the `lint_and_test` reference memory, then run `sase tool run check` until it
   passes.

### B. sase-research-artifacts (linked repo)

Skip this section entirely when `research_defaults = none`. Open the repo with
`sase repo open sase-research-artifacts` and read its `AGENTS.md`.

1. `src/sase_research_artifacts/xprompts/research_swarm.md`: change the `codex_model`
   default from `codex/gpt-6.1-sol@xhigh` to `codex/gpt-6.3-astra@xhigh`.
2. `research_defaults = all` only: in `src/sase_research_artifacts/default_config.yml`,
   update two members:
   - the `image` alias's first member becomes `codex/gpt-6.3-astra@xhigh`
   - the `audio` alias's Codex member becomes `codex/gpt-6.3-astra@high`

   Keep each alias's other members and order.

3. Update the prose that states these defaults:
   - `README.md` (the defaults list near line 174)
   - `docs/macros.md` (the `codex_model` row near line 285 and the `<clan>.cdx` line
     near line 366)
   - `docs/configuration.md` (near lines 99 and 110; under `codex_only`, only the
     `codex_model` mentions change)
4. Update the tests:
   - `tests/test_default_config.py` (the `image` and `audio` targets)
   - `tests/test_macro_loading.py`: the `codex_model` default assertion near line 715,
     plus the `%m:codex/gpt-6.1-sol@xhigh` presence and absence assertions near lines
     959, 996, 1074, 1103, and 1106. Read each one's intent before changing the ID.
5. Never edit `CHANGELOG.md`; it is release-managed. Use a Conventional Commit subject,
   e.g. `feat(research-swarm): default Codex roles to GPT-6.3-Astra`.
6. Run `sase tool run check` in that repo until it passes.

### C. chezmoi (linked repo)

Open the repo with `sase repo open chezmoi` and read its `AGENTS.md`.

1. **`home/dot_config/sase/sase.yml`**:
   - In the `rsa` macro, change `image_model=gpt-6-astra,codex_model=gpt-6-astra` to
     `image_model=codex/gpt-6.3-astra,codex_model=codex/gpt-6.3-astra`.
   - Change the `codex` macro from `"gpt-5.6-sol"` to `"codex/gpt-6.3-astra"`. It feeds
     `m_codex`, `m_opus_codex`, and `m_swarm`.
   - Use **provider-qualified** IDs in both edits, on purpose:
     - The sase-core model classifier accepts any `codex/<model>`, but it accepts a bare
       model name only when that model is catalogued.
     - `resolve_model_provider` routes an unknown bare name to the default provider
       (Claude).
     - So a bare `gpt-6.3-astra` would break or misroute until the user's installed sase
       carries the new catalog.
   - `llm_provider.model_aliases.custom.sol_or_grok`:

     > [!decision] sol_alias = rename Rename the key to `astra_or_grok` and set its
     > model to `codex/gpt-6.3-astra@xhigh || grok/grok-4.6@xhigh`. Keep its description
     > and `bucket: researchers`.

     > [!decision] sol_alias = update Keep the `sol_or_grok` key and set its model to
     > `codex/gpt-6.3-astra@xhigh || grok/grok-4.6@xhigh`.

     > [!decision] sol_alias = delete Remove `sol_or_grok` and `opus_or_grok`, and
     > remove the `researchers` bucket entry if nothing else in the file uses it. First
     > grep the whole chezmoi tree for `sol_or_grok` and `opus_or_grok` to confirm
     > nothing references them.

2. **`home/dot_codex/config.toml`**: change `model = "gpt-5.6-sol"` to
   `model = "gpt-6.3-astra"`.
   - Codex rewrites this file at runtime, and the live `~/.codex/config.toml` has
     drifted from the chezmoi source. The live copy has:
     - an extra `[tui] screen_reader_detection_done`
     - a different `trusted_hash` for the first stop hook
     - an added `[notice.model_migrations]` table
     - an extra `model_availability_nux` entry
   - `chezmoi update -a --force` overwrites the live file, which would discard the hook
     trust hash Codex computed.
   - So rebuild the source from the **live file's current content** and change only the
     `model` line.
3. Run `just fmt-check lint` in the chezmoi checkout. Also confirm that
   `home/dot_config/sase/sase.yml` still parses as YAML.
4. The chezmoi gotcha requires `chezmoi update -a --force` after the commit lands.
   Commits are host-owned and land after your turn. As your last action before
   `/sase_final`, stage `chezmoi update -a --force` with `/sase_monitor`; it starts
   after finalizers settle. If a monitor is not suitable, say plainly in the final
   report that the apply is still pending.

## Verification

- sase `sase tool run check` passes. This includes:
  - the model-policy gate (catalogued members, effort ladder, at least two providers per
    alias)
  - the generated-docs freshness check
- sase-research-artifacts `sase tool run check` passes (unless
  `research_defaults = none`).
- chezmoi `just fmt-check lint` passes.
- A spot check in the sase checkout through `uv run python`:
  - `model_short_alias_map()` maps `gpt-6.3-astra` to the chosen alias.
  - `provider_tier_model("codex", "large")` returns the expected model for the
    `size_aliases` branch.
- Optional live check: `codex exec -m gpt-6.3-astra "reply ok"`. This proves the account
  can reach the model.

## Final report must say

- Shipped-default changes (A and B) take effect only after the user updates their
  installed sase and sase-research-artifacts. Agents must not reinstall them
  (`decisions:global-install-is-human-only`). The chezmoi edits use provider-qualified
  IDs, so they work immediately after `chezmoi update -a --force`.
- Nothing actually referenced GPT-6.2-Astra. Name the real stale IDs that were replaced.

## Out of scope: file as one follow-up task bead

Use `/sase_new_task` to file one task bead for a broader **Codex catalog refresh**.
Codex currently lists `gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6.1-terra`, and `gpt-6-sol`,
none of which sase catalogs. `gpt-5.6-sol` and `gpt-5.6-terra` retire on 2026-12-23,
with Codex upgrade targets `gpt-6.2-sol` and `gpt-6.1-terra`. sase still catalogs both
retiring models and uses them in test fixtures and examples.
