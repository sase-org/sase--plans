---
tier: tale
title: Restore Grok subscription usage-window eligibility
goal:
  Keep Grok eligible for subscription usage collection and display after sase-1zt
  removed Grok from shipped size aliases and personal custom aliases.
size: small
decisions:
  scope:
    ask: How should Grok stay eligible for subscription usage windows after sase-1zt?
    choices:
      auth_evidence:
        Count local CLI credential files in SASE so logged-in Grok stays eligible for
        all users
      chezmoi_only:
        Keep SASE's rule unchanged and enable grok usage collection in chezmoi sase.yml
        only
    default: auth_evidence
    why:
      Fixes Grok for all logged-in users without probing unrelated grok binaries or
      editing chezmoi
    answer: auth_evidence
proposed_by: bbugyi200.athena.1nw
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-17 14:02:15
status: wip
---

# Restore Grok subscription usage-window eligibility

## Context and root cause

Task `~/bob/sase.md#^fix-grok-usage-window` ("Grok should still have its usage window
configured!", referencing epic `sase-1zt`) was triggered immediately after `sase-1zt`
("Route size aliases through Gemini and trial Carbon on research leads") landed on
2026-12-17:

1. `eligible_usage_providers()` in `src/sase/llm_provider/usage/_refresh_eligibility.py`
   selects a registered, non-hidden, probe-capable, CLI-ready provider only when
   `settings.provider_enabled(name)` is true **and** the provider is either in
   `_referenced_provider_ids()` (default model, epic landers, effective built-in
   aliases, or custom aliases) or explicitly enabled via
   `llm_provider.usage_metrics.providers.<name>.enabled: true`.
2. Before `sase-1zt`, Grok appeared in four shipped size aliases (`@small`..`@xlarge` in
   `src/sase/llm_provider/models.yml`) and in two personal custom aliases
   (`astra_or_grok`, `opus_or_grok` in `chezmoi/home/dot_config/sase/sase.yml`), so
   `"grok"` was always in `_referenced_provider_ids()`.
3. `sase-1zt` Phase 2 (`b6790783a9`) removed Grok from all five shipped size aliases
   while keeping Grok catalogued and selectable by name (`%m:grok/...`,
   `#research_swarm(grok=true)`). Phase 3 (`sase-research-artifacts` `b9aecfc`) added
   `@xxl` and updated `@image` without Grok. Phase 4 (`chezmoi` `48a5a91a`) deleted
   `astra_or_grok` and `opus_or_grok`.
4. With zero references left in merged config and no explicit
   `usage_metrics.providers.grok.enabled` override, `_referenced_provider_ids()` dropped
   `"grok"` (`['agy', 'claude', 'codex', 'muse']`), making Grok the **only**
   probe-capable provider in SASE absent from shipped aliases.
5. Every consumer of `eligible_usage_providers()` immediately dropped Grok:
   - Background refresh (`axe` 60s `usage` routine, TUI auto-refresh, and
     `sase usage refresh` without `-p`) stopped probing Grok, leaving its cached
     observation stale (`freshness=unknown`, `summary=null`).
   - The TUI header `ProviderUsageIndicator` (`peek.py` →
     `provider_usage_project_indicator`) dropped Grok's `included_weekly` anchor badge.
   - Telegram `/usage` (`sase.integrations.usage_windows.usage_windows_report`) dropped
     Grok from `configured_providers`.
   - The TUI Refresh panel (`r` → `u`), Providers · Usage live-attach, and
     `sase doctor -C llm.usage` (`eligible_providers`) dropped `"grok"`.
   - `usage_limit.honor_usage_windows` lost fresh corroborated reset data for explicit
     Grok runs.

## Architecture and boundary

Under `decisions:rust-core-required`, no Rust or wire change is needed.
`eligible_usage_providers()` belongs in Python because it inspects the Python plugin
registry, local `PATH`/executable resolution, merged Python config, and local filesystem
state, then passes the resulting `eligible_providers` list into `sase-core`'s unchanged
`provider_usage_project_indicator` binding. `sase-core` already classifies Grok's
`included_weekly` window under `weekly_all` (`provider_usage/indicator.rs`), so once
`"grok"` re-enters `eligible_usage_providers()`, the TUI header badge, background
refreshes, Telegram `/usage`, and `sase doctor -C llm.usage` all recover automatically.

## Implementation (`scope = auth_evidence`, default)

1. **Extract a shared offline auth-evidence path helper
   (`src/sase/llm_provider/auth_evidence.py`):**
   - Move the offline `$VAR`/`${VAR}` and `~` expansion plus metadata normalization out
     of `src/sase/doctor/checks_providers_auth.py` into a small public module
     `src/sase/llm_provider/auth_evidence.py` exposing:
     - `normalize_auth_evidence_metadata(value: object) -> dict[str, Any]`
     - `expand_evidence_path(pattern: str, *, env: Mapping[str, str], cwd: Path | None = None) -> Path | None`
       — returns `None` when any referenced env var is unset, expands `~`/`~/` against
       `env.get("HOME")` or `os.path.expanduser`, and skips relative paths when
       `cwd is None` so machine-global eligibility never depends on the current working
       directory.
     - `has_credential_path_evidence(metadata: Mapping[str, Any], *, env: Mapping[str, str] | None = None) -> bool`
       — inspects **only** `auth_evidence.credential_paths` (with `cwd=None`), returning
       `True` when at least one expanded absolute path is an existing regular file (or
       symlink to a file, guarded against `OSError`). Deliberately ignores
       `api_key_env_vars` (API-key auth is `not_applicable` for subscription usage) and
       `auth_not_required` (test/mock providers).
   - Update `src/sase/doctor/checks_providers_auth.py` to reuse
     `normalize_auth_evidence_metadata` and `expand_evidence_path(..., cwd=context.cwd)`
     while preserving exact existing `llm.auth` behavior (including `path.exists()`).

2. **Add `$GROK_HOME/auth.json` parity in `src/sase/llm_provider/_grok_provider.py`:**
   - Update `GrokProvider.llm_auth_evidence()` `credential_paths` from
     `["~/.grok/auth.json"]` to `["$GROK_HOME/auth.json", "~/.grok/auth.json"]`,
     matching `_grok_subprocess._grok_home()` as well as `CodexProvider`
     (`$CODEX_HOME/auth.json`) and `MuseProvider` (`$MUSE_AUTH_PATH`).
   - Update the exact-equality assertion in
     `tests/llm_provider/test_grok_provider_metadata.py`.

3. **Honor local CLI credential evidence in
   `src/sase/llm_provider/usage/_refresh_eligibility.py`:**
   - Keep all existing gates in `eligible_usage_providers()`: hidden-provider filter,
     `usage_capabilities.probe is True`, `_provider_cli_ready(name, metadata)`, and
     `settings.provider_enabled(name)` (so global `enabled: false` and per-provider
     `providers.<name>.enabled: false` always win).
   - Allow a provider that passes those gates when **any** of the following holds:
     - `name in referenced` (`_referenced_provider_ids()`),
     - `settings.providers.get(name) is True` (explicit enablement), or
     - `has_credential_path_evidence(metadata)` (local CLI login credential file
       exists).
   - Because Homebrew's unrelated `grok` regex tool does not create `~/.grok/auth.json`,
     hosts with only that binary will not be probed; hosts where the user logs out of
     Grok Build drop out automatically without stale `unauthenticated` noise.

4. **Tests:**
   - Extend `tests/llm_provider/test_usage_eligibility.py` with focused unit and
     integration cases covering:
     - Unreferenced probe-capable provider with CLI ready and existing
       `~/.grok/auth.json` (and separately `$GROK_HOME/auth.json`) is eligible.
     - Unreferenced provider with CLI ready and no credential file (e.g. unrelated
       `grok` binary) stays excluded.
     - Unreferenced provider with only `api_key_env_vars` set (`XAI_API_KEY`) or
       `auth_not_required: True` stays excluded.
     - Relative-only credential path in `cwd` stays excluded.
     - Missing CLI with existing credential file stays excluded.
     - Explicit `providers.<name>.enabled: false` and global `enabled: false` still
       exclude a provider that has local credential files.
     - End-to-end case using real `GrokProvider` metadata and
       `real_model_alias_defaults` (no Grok in shipped size aliases) verifying `"grok"`
       is eligible with CLI plus `~/.grok/auth.json` and excluded once
       `~/.grok/auth.json` is removed.
   - Update `tests/llm_provider/test_grok_provider_metadata.py` for
     `$GROK_HOME/auth.json`.
   - Keep `tests/doctor/test_checks_providers_auth.py` passing unchanged.

5. **Documentation (read `docs_writing.md` via `/sase_memory_read` first):**
   - `docs/reference/providers/usage.md`: update the background-eligibility paragraph to
     list local CLI credential-file evidence alongside model-config references and
     explicit `llm_provider.usage_metrics.providers.<name>.enabled: true` (noting that
     `enabled: false` still opts out).
   - `docs/reference/providers/grok.md`: add a short note under Selection explaining
     that Grok's subscription usage window stays automatically collected while Grok
     Build is installed and logged in (`$GROK_HOME/auth.json` / `~/.grok/auth.json`),
     and can be toggled explicitly with
     `llm_provider.usage_metrics.providers.grok.enabled`.
   - `docs/contribute/integration-apis.md` and
     `docs/reference/config/llm-provider-behavior.md`: keep the brief summaries of
     `eligible_usage_providers()` in sync with the updated rule.

> [!decision] scope = chezmoi_only Skip all Python code changes in
> `src/sase/llm_provider/` and `src/sase/doctor/` (leave `eligible_usage_providers()`,
> `GrokProvider.llm_auth_evidence()`, and `checks_providers_auth.py` untouched).
> Instead:
>
> 1. Open the linked `chezmoi` repo with `sase repo open chezmoi -r "..."` and read its
>    `AGENTS.md`.
> 2. Edit `home/dot_config/sase/sase.yml` under `llm_provider:` to add:
>
>    ```yaml
>    llm_provider:
>      default_effort: xhigh
>      usage_metrics:
>        providers:
>          grok:
>            enabled: true
>    ```
>
>    Hosts without a `grok` binary on `PATH` still skip Grok cleanly because
>    `_provider_cli_ready()` runs before `explicit_enable`, and the entry can be removed
>    when `^drop-grok-upgrade-goog` cancels the Grok subscription.
>
> 3. In `sase` (reading `docs_writing.md` first), add a brief note in
>    `docs/reference/providers/grok.md` under Selection explaining that because shipped
>    size aliases no longer include Grok, users who want automatic Grok usage windows
>    should set `llm_provider.usage_metrics.providers.grok.enabled: true` (or reference
>    Grok in a custom alias).
> 4. Verify merged YAML loading in an isolated environment so
>    `get_usage_metrics_settings().providers["grok"] is True` and `"grok"` appears in
>    `eligible_usage_providers()` when `grok` CLI is resolvable.
> 5. Declare `commit` for both `sase` and the opened `chezmoi` checkout through
>    `/sase_final` per `decisions:handoffs-end-through-host-completion`. After the
>    `chezmoi` commit lands on origin, apply it on active hosts with
>    `chezmoi update -a --force` (per `chezmoi`'s `AGENTS.md`).

## Verification and rollout

- Read `lint_and_test.md` and `docs_writing.md` via `/sase_memory_read` before
  finishing.
- Run `just fix` and focused pytest suites:
  - Under `scope = auth_evidence`:
    `pytest tests/llm_provider/test_usage_eligibility.py tests/llm_provider/test_grok_provider_metadata.py tests/doctor/test_checks_providers_auth.py tests/doctor/test_checks_providers_usage.py tests/llm_provider/test_usage_peek.py tests/test_integrations_usage_windows.py`
  - Under `scope = chezmoi_only`: YAML + isolated merged-config verification for
    `chezmoi/home/dot_config/sase/sase.yml` plus doc checks in `sase`.
- Run `sase tool run check` in `sase` per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit` (never raw `just check` or `just check-full`).
- Do not run global `just install` / `just install-dev` inside the agent per
  `decisions:global-install-is-human-only`.
- Post-landing live confirmation (human step after host update or
  `chezmoi update -a --force`): verify `sase doctor -C llm.usage --json` includes
  `"grok"` in `eligible_providers`, and confirm the next 60s AXE `usage` routine tick
  (or `sase usage refresh -p grok`) refreshes Grok and restores its TUI header badge and
  Telegram `/usage` entry.
