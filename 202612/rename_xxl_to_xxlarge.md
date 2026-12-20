---
tier: tale
title: Rename the @xxl model alias to @xxlarge
goal:
  The research lead pool is named @xxlarge everywhere it is defined, documented, tested,
  and used, with no @xxl left.
size: small
decisions:
  memory_sase_sizes:
    ask:
      Should the generated sase_sizes.md note cite "@xxlarge" instead of the deleted
      "@xxl" flagship pool?
    default: true
    memory:
      - sase_sizes.md
    corrects:
      (`"@large"`, `"@xlarge"`, `"@xxl"`), or a concrete coder (`claude/opus@xhigh`),
      keep
    answer: true
proposed_by: bbugyi200.athena.1oy
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 07:50:15
status: wip
---

# Rename the `@xxl` model alias to `@xxlarge`

## Context

`@xxl` is a **custom** model alias shipped by the `sase-research-artifacts` plugin in
`src/sase_research_artifacts/default_config.yml` (added in that repo's commit `b9aecfc`,
2026-12-17). It is the opt-in consolidating lead pool for
`#research_swarm(lead_model=@xxl)`:
`(claude/claude-fable-5@xhigh | agy/gemini-4-carbon-high) || codex/gpt-6.3-astra@xhigh`,
bucket `researchers`. Rename it to `@xxlarge` so it reads like the built-in size aliases
it extends (`@xsmall` … `@xlarge`).

Facts that shape the plan:

- **Never released.** The plugin's newest tag is `v0.3.1` (2026-10-14), older than
  `b9aecfc` (`git tag --contains b9aecfc` is empty). So this is a clean rename: no
  deprecated `xxl` compatibility alias and no `BREAKING CHANGE` footer. The plugin's
  0.3.0 rename of `research_a` to `sol_or_grok` also shipped without a shim.
- **Goes live on sync.** The global `sase` tool loads this plugin as an editable install
  of its primary checkout. The rename takes effect as soon as that checkout picks up the
  commit.
- **No name collision.** `xxlarge` does not appear in any repo yet. Built-in size
  aliases are matched by exact membership in the five names (`BUILTIN_MODEL_ALIAS_NAMES`
  in `src/sase/llm_provider/model_alias_policy.py`), and no code pattern-matches
  size-like names. `xxlarge` stays a plugin custom alias. It does not become a sixth
  built-in, and its pool members and efforts do not change. So
  `decisions:size-alias-effort-ladder` (which governs the built-in ladder) is
  unaffected.
- **A stale `@xxl` fails visibly but late.** An unknown `@alias` resolves to its bare
  name (`xxl`), and the launch then fails at the provider. That is why the user's
  snipstop `rsa` snippet must move in the same change.

Open every repo other than the primary `sase` checkout with your `/sase_repo` skill
(`sase repo open <name> -r "<why>"`). Edit only under the path it prints, and read that
repo's `AGENTS.md` first. The host commits each opened repo you change. Suggested commit
subject for each repo: `feat(<scope>): rename the @xxl alias to @xxlarge`. Use `feat`
(not `refactor`) in sase-research-artifacts so release-please's next changelog shows the
final name next to the unreleased `b9aecfc` entry.

## 1. sase-research-artifacts: the definition

- `src/sase_research_artifacts/default_config.yml`
  - Rename the `llm_provider.model_aliases.custom.xxl` key to `xxlarge`. Keep `model`,
    `description`, and `bucket` unchanged.
  - Bucket `researchers` description: change "the @xxl consolidating lead" to "the
    @xxlarge consolidating lead".
- `tests/test_default_config.py`
  - Change every `"xxl"` alias key or name to `"xxlarge"`. This includes the
    `select_model_alias_pool_member("xxl", …)` arguments, the
    `("xxl", "image", "audio")` tuple, and the `test_xxl_*` function names (rename them
    `test_xxlarge_*`).
  - Add one assertion that `"xxl"` is no longer among the custom aliases, so the removal
    is locked.
- `tests/test_macro_loading.py`
  - Rename `test_research_swarm_xxl_lead_reaches_only_final_with_expanded_roles` to
    `test_research_swarm_xxlarge_lead_…`.
  - Change `{"lead_model": "@xxl"}` and every `"%m:@xxl"` to `@xxlarge`. Every
    occurrence matters: `"%m:@xxl"` is a substring of `"%m:@xxlarge"`, so a partial
    rename would silently weaken the `not in` assertions.
- Docs. Rename the alias in prose and in examples (`lead_model=@xxl`, "this plugin's
  `xxl` alias"):
  - `README.md` (Defaults section, about lines 217 and 224)
  - `docs/configuration.md` (about lines 98, 105, and 126)
  - `docs/macros.md` (the `lead_model` table row at about line 290, and lines 392 and
    569). Re-pad the table row if `just fmt` or the lint expects aligned cells.
- Leave `CHANGELOG.md` alone because release-please manages it. `AGENTS.md` does not
  mention the alias.
- Verify from that checkout: `just fmt`, then `sase tool run check`.

## 2. chezmoi: the user's snippet

- `home/dot_config/snipstop/snippets.yml`, `rsa` snippet: change `lead_model=@xxl` to
  `lead_model=@xxlarge`. Ignore the `plan.txt` match, which is a coincidental base64
  byte run.
- Verify the YAML still parses:
  `python3 -c 'import sys, yaml; yaml.safe_load(open(sys.argv[1]))' home/dot_config/snipstop/snippets.yml`.
- chezmoi's `AGENTS.md` requires `chezmoi update -a --force` after a commit lands. The
  commit is host-owned and lands after your turn, so propose that command through your
  `/sase_gate` skill. If that is not possible, name it as a required human follow-up in
  your final response. Until it runs, the deployed `rsa` snippet still expands to
  `@xxl`.

## 3. sase (primary checkout): example text, generated memory, and fixtures

- `src/sase/main/plan_explain.py` (about line 60): in the stronger-coder guidance,
  change the example pool list from `"@xxl"` to `"@xxlarge"`.

> [!decision] memory_sase_sizes

- Memory (skip this bullet when `memory_sase_sizes` is `false`):
  - `sase/memory/sase_sizes.md` is generated by `sase memory init` and refuses direct
    edits. Change its source,
    `src/sase/main/init_memory/templates/memory-sase-sizes.template.md` (about line 28),
    from `"@xxl"` to `"@xxlarge"`. Reflow the paragraph if it now exceeds the template's
    line width.
  - Regenerate with **this workspace's** venv: `.venv/bin/sase memory init`, after
    `just install-venv` if the venv is stale. The global `sase` is an editable install
    of the primary checkout and would render the old template.
  - Expect the only memory diff to be that token (plus any reflow) in
    `sase/memory/sase_sizes.md`. `AGENTS.md` and `CLAUDE.md` should not change, because
    the note is reference memory. If anything else regenerates, stop and investigate
    before committing.
- Test fixtures that use `@xxl` as sample prompt text. Their behavior does not depend on
  the name; rename them so the codebase stays grep-clean and the fixtures keep matching
  the real `rsa` snippet:
  - `tests/ace/tui/util/test_artifact_ref_syntax.py` (about line 117)
  - `tests/ace/tui/widgets/test_prompt_macro_highlight.py` (about lines 160, 170, 183,
    and 192), including the `("@xxl", "macro.arg_value")` expectations
  - `tests/macro/test_highlight.py` (about lines 221 and 225)
  - `tests/test_escalation_facade.py` (about lines 70, 71, 131, and 132),
    `"alias"`/`"alias_trail"` values. This fixture models an off-ladder alias serving
    the top models, which is exactly what `@xxlarge` is.
- Do not touch the binary PNG goldens that `git grep` flags. Those are coincidental byte
  matches.
- Verify: `just fmt`, then `sase tool run check`.

## 4. sase-core: Rust test fixtures only

- `crates/sase_core/src/artifact_ref/scanner.rs`:
  - In `rejects_at_tokens_without_a_valid_kind_prefix` (about lines 1602, 1603, and
    1610), change `@xxl` to `@xxlarge`. Leave the unrelated `@xl` row.
  - In `compact_macro_arguments_and_file_colons_keep_exact_boundaries` (about line
    1619), make the same change.
- `crates/sase_core/src/editor/at_reference.rs`, in
  `context_ignores_model_aliases_and_detects_empty_payload_boundaries` (about lines
  1113–1115): rename the token and keep the cursor at its end. Replace the
  `find("@xxl").unwrap() + 4` offset with
  `find("@xxlarge").unwrap() + "@xxlarge".len()`.
- These are test-only changes. No wire or API change, no binding change, and no
  `sase-core-revision.txt` pin bump.
- Verify from that checkout: `sase tool run check`. It is long; route it through
  `/sase_monitor` if it will not fit your synchronous limit.

## Out of scope

- Historical records keep naming `@xxl`: `sase--research` reports, chat transcripts,
  beads, and archived plans.
- The Bob vault (`~/bob`): do not edit it. The user closes the `^rename-xxl-xxlarge`
  task.
- Pool composition, efforts, bucket, and the `#research_swarm` default (`lead_model`
  stays `@xlarge`).
- Any deprecated `xxl` alias or migration diagnostic, since the alias never shipped.

## Acceptance

- In sase-research-artifacts, sase, and sase-core, `git grep -nI -E 'xxl($|[^a])'`
  prints nothing. In chezmoi it prints only the binary or base64 `plan.txt` noise, or
  nothing.
- The plugin tests prove `custom["xxlarge"]` has the unchanged pool, bucket, and
  description, and that `"xxl"` is absent.
- `sase tool run check` passes in sase-research-artifacts, sase, and sase-core. The
  chezmoi snippet YAML parses.
- When `memory_sase_sizes` is `true`, `sase/memory/sase_sizes.md` matches the template
  re-rendered by the workspace venv, and the only change is the alias token.
- Your final response lists the human follow-ups: run `chezmoi update -a --force` once
  the chezmoi commit lands (unless a `/sase_gate` was proposed for it), and let the
  plugin's primary checkout sync so the editable global install serves `@xxlarge`. Until
  both happen, a stale `@xxl` in a queued prompt or the deployed snippet fails at
  launch.
