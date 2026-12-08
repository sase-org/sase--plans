---
tier: tale
title: Fix Muse Code updates reporting a no-op "already current"
goal:
  SASE offers a Muse Code update only when the channel is truly newer, and every update
  run reports what actually happened.
size: medium
decisions:
  quiet_probes:
    ask:
      Should SASE's `muse --version` status probes stop starting Muse's background
      self-update?
    choices:
      quiet:
        Muse changes only via SASE updates or your shell runs; inventory stays in sync
      keep: Status probes keep starting hourly ~470 MB background updates that race SASE
    default: quiet
    why:
      Every other SASE Muse launch already sets MUSE_NO_AUTO_UPDATE=1; these probes
      caused the drift
    answer: quiet
proposed_by: bbugyi200.athena.1lf
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 14:28:54
status: wip
---

# Fix Muse Code updates

Task: `^fix-muse-code-updates` in `~/bob/sase.md`. The attached screenshot shows an ACE
comprehensive-update toast at 14:11 reading **Update complete → Agent CLIs → Muse Code:
already current**, after the Updates inventory had offered a Muse update.

## Diagnosis (already established, do not re-investigate)

Evidence gathered on athena on 2026-12-08:

- `~/.local/bin/.muse-version` is `1.4.28-R10562.1`, written at 11:44:18 by the Muse
  launcher's **background auto-update**. `~/.local/bin/.muse-update-checked-at` is
  14:11:46, which is SASE's `MUSE_SYNC_UPDATE=1 muse --version` update run.
- `~/.sase/agent_clis/latest_cache.json` held the Muse channel latest as
  `1.4.25-R9361.1`, fetched at 08:24:04. At 14:11 it was still inside the 6 h
  `LATEST_TTL_SECONDS`, so it was used as "latest".
- `~/.sase/logs/agent_cli_updates.jsonl` has the same signature on 2026-11-17: SASE ran
  `muse --version` as an update, and old and new were both `1.4.23-R8977.1`, so the
  result was `already_current`.

Root causes, all in `src/sase/agent_clis/`, `src/sase/updates/cache.py`, and
`src/sase/llm_provider/muse_provider.py`:

1. **The `exact` comparator cannot order versions.** Muse declares
   `version_compare: "exact"`. In that mode `operations._update_available` reports an
   update whenever installed ≠ latest. Installed `1.4.28` ≠ cached `1.4.25` was
   therefore offered as an "update" to an _older_ release. The update planned
   `MUSE_SYNC_UPDATE=1 muse --version`. The launcher found the channel's real version
   already installed and did nothing. The reprobe was unchanged, so the result was
   `ALREADY_CURRENT`. Until the TTL expires, the inventory keeps offering the same fake
   update.
2. **SASE's own probes cause the drift.** `detect.probe_version` runs `muse --version`
   with no `MUSE_NO_AUTO_UPDATE=1`. So do the shadow-install probes, the post-update
   reprobe, the post-install probe in `install.py`, and
   `instruction_delivery.probe_provider_cli_version`. Each time, the launcher forks a
   background update, at most hourly. That is how Muse moved to 1.4.28 without SASE
   knowing. Also, the launcher's update lock (`acquire_lock … || return 0`) makes a
   concurrent `MUSE_SYNC_UPDATE=1` run exit 0 without updating. That is a second path to
   a false "already current".
3. **An update that did not land is reported as success.** `execute_agent_cli_updates`
   maps every unchanged post-update version to `ALREADY_CURRENT`, even when the planned
   latest is still newer than what is installed.
4. **Revalidation ignores the provider comparator.**
   `updates/cache.py::revalidate_provider_candidates` uses PEP 440 `is_newer`, which
   returns `False` for every Muse release id
   (`is_newer("1.4.28-R10562.1", "1.4.25-R9361.1")` is `False`). So a _real_ Muse update
   candidate is always dropped from the durable Updates inventory when it is
   revalidated.
5. **An inherited no-auto-update env silently cancels the update.** Muse's
   `self_update_env` sets only `MUSE_SYNC_UPDATE=1`. The launcher skips updating
   whenever `MUSE_NO_AUTO_UPDATE` is `1`. Every SASE-launched Muse agent exports that to
   its children, so `sase agent-cli update muse` run from inside one silently does
   nothing. `docs/reference/environment-variables.md` already says the two variables
   "must never be set together".

## Governing decisions

- `decisions:rust-core-required` — the fix stays in Python because agent-CLI detection,
  latest lookup, and update planning have no `sase-core` surface. A grep of the linked
  `sase-core` checkout found no agent-CLI or version-compare code. The CLI
  (`sase agent-cli`) and ACE already share the single `sase.agent_clis` planner, so
  there is no cross-frontend divergence to guard against. This is a fix to an unported
  module, not a Python reimplementation of a ported operation.
- `decisions:check-full-is-explicit` — verify with `sase tool run check` only.

## Goals

- A Muse install that is newer than, or equal to, the cached channel latest is never
  offered as an update, and never produces a no-op "already current" update.
- A real pending Muse update survives inventory revalidation.
- An update command that exits 0 but leaves an older-than-latest version is reported as
  `failed`, with an explanation. It is no longer reported as "already current".
- `sase agent-cli update muse` works even when the caller inherited
  `MUSE_NO_AUTO_UPDATE=1`.
- (`quiet_probes = quiet`) SASE's version probes never start Muse's background update.

## Non-goals

- No changes to the latest-version TTL or cache refresh policy. Once versions are
  ordered, a stale-older cache is harmless.
- Leave the generic `--version` probe in `sase doctor --deep`
  (`doctor/checks_deep_providers.py`) unchanged. It is a rare, user-initiated
  diagnostic.
- No changes to ACE toast/preview presentation. `_update_provider_toast_lines.py`
  already renders `failed` with its reason.
- Keep `VersionCompare.EXACT`, since plugins may still declare it. Only Muse moves off
  it.

## Implementation

### 1. Orderable `natural` comparator (root cause 1)

- `src/sase/agent_clis/models.py`: add `VersionCompare.NATURAL = "natural"`.
- New module `src/sase/agent_clis/version_compare.py`. It keeps `operations.py` small
  and is importable from `updates/cache.py` without a cycle.
  - `natural_version_key(version: str) -> tuple[...] | None`: tokenize with
    `re.findall(r"\d+|[A-Za-z]+", version)`. Map digit runs to `(0, int(token))` and
    letter runs to `(1, token.casefold())` so that mixed tokens still compare totally.
    Return `None` when there are no tokens.
  - `is_update_available(latest, installed, compare, *, pep440_newer=is_newer) -> bool`:
    - return `False` if either version is `None` or empty;
    - `PEP440`: `pep440_newer(latest, installed)`;
    - `EXACT`: `latest != installed` (today's behavior, unchanged);
    - `NATURAL`: `natural_version_key(latest) > natural_version_key(installed)`. Fall
      back to `latest != installed` when either key is `None`.
- `src/sase/agent_clis/detect.py::_version_compare`: accept `"natural"` as well as
  `"exact"`. Unknown values still fall back to `PEP440`.
- `src/sase/agent_clis/operations.py::_update_available`: delegate to
  `is_update_available(latest_version, status.installed_version, status.version_compare)`.
  Keep the function name, because tests call it. Update its docstring.
- `src/sase/llm_provider/muse_provider.py::llm_install_metadata`: set
  `"version_compare": "natural"` and rewrite the comment. Explain that the launcher can
  advance past SASE's cached channel latest, so the comparator must order releases.
  `exact` reported installs that were _newer_ than the cache as updates.
- Update the `llm_install_metadata` docstring in `src/sase/llm_provider/_hookspec.py` to
  list `natural`.

### 2. Revalidation honors the provider comparator (root cause 4)

`src/sase/updates/cache.py::revalidate_provider_candidates`: replace
`is_newer_fn(candidate.latest_version, live.installed_version)` with
`is_update_available(candidate.latest_version, live.installed_version, live.version_compare, pep440_newer=is_newer_fn)`.
Keep the `is_newer_fn` parameter so the existing PEP 440 test seams still work.

### 3. Side-effect-free version probes (root cause 2)

> [!decision] quiet_probes = keep
>
> Skip this whole section. Adding unused plumbing would only trip Symvision. Sections 1,
> 2, 4, and 5 still fix the reported bug.

- New provider install-metadata key `version_env`: an env overlay applied to version
  probes.
  - `src/sase/llm_provider/_registry_metadata.py`: add `"version_env"` to the
    `("self_update_env", "install_env")` normalization tuple.
  - `_hookspec.py` docstring: document `version_env`.
  - `models.AgentCliStatus`: add the field `version_env: EnvOverlay = ()`.
  - `detect.py`: populate it with `_string_map(install.get("version_env"))`.
- `detect.probe_version`: add `env_overlay: Mapping[str, str] | EnvOverlay = ()`. Pass
  `env_overlay=dict(env_overlay)` to `run_fn` **only when the overlay is non-empty**, so
  that existing test fakes without that kwarg keep working.
- Pass the overlay at every probe site:
  - the detection probe in `detect.py`, plus `_probe_shadow_installs` (thread
    `version_env` through its signature);
  - the post-update reprobe in `operations.execute_agent_cli_updates`
    (`status.version_env`);
  - the post-install probe in `install.py` (`status.version_env`);
  - `instruction_delivery.probe_provider_cli_version`: read
    `install_map.get("version_env")`, keep only string keys and values, and pass the
    result.
- `muse_provider.py`: declare `"version_env": {MUSE_NO_AUTO_UPDATE_ENV: "1"}`, with a
  comment that a status probe must not fork the launcher's background update.

### 4. Muse update env hardening (root cause 5)

In `muse_provider.py`, set
`"self_update_env": {"MUSE_SYNC_UPDATE": "1", MUSE_NO_AUTO_UPDATE_ENV: "0"}`. The
launcher only skips on the literal `1` (`[[ "${MUSE_NO_AUTO_UPDATE:-0}" != 1 ]]`), so
`0` overrides an inherited `1`. `run_command` applies the overlay after copying
`os.environ`, so the override wins. Comment why.

### 5. Honest post-update result (root cause 3)

In `operations.execute_agent_cli_updates`, on the zero-exit path, after a successful
reprobe:

- when `new_version == status.installed_version`, `status.latest_version` is known, and
  `is_update_available(status.latest_version, new_version, status.version_compare)` is
  true:
  - set the result to `UpdateResultStatus.FAILED`;
  - set
    `reason=reason_with_docs(f"update command exited 0 but {display_name} is still {new_version} (latest {latest}); another update may still be running, or PATH resolves to a different install", docs_url)`;
  - keep `command`, `elapsed`, and `output_tail`.
- otherwise keep today's behavior: unchanged → `ALREADY_CURRENT`, changed → `UPDATED`,
  and a reprobe error still yields `UPDATED` with the "post-update version probe failed"
  reason.

`FAILED` is already journaled by `history.should_record_run`. The CLI and the ACE toast
already render `failed — <reason>`.

### 6. Docs

Read the `docs_writing.md` reference memory (`/sase_memory_read`) before editing
`docs/`.

- `docs/reference/providers/agent-clis.md`, `## Muse Code` → `### Update`:
  - replace "versions compare exactly" with natural release ordering
    (`1.4.28-R10562.1` > `1.4.25-R9361.1`), and explain why: a stale cached latest must
    never be offered as a downgrade;
  - say that SASE's version probes run with `MUSE_NO_AUTO_UPDATE=1` (`quiet` only);
  - say that the update forces `MUSE_NO_AUTO_UPDATE=0`;
  - say that a run which leaves the version unchanged while the channel is newer is
    reported as failed.
- `docs/contribute/plugin-api.md` install-metadata table: the `version_compare` row
  becomes `pep440` (default), `natural`, or `exact`. Recommend `natural` for orderable
  non-PEP 440 release ids, and keep `exact` only for unorderable ids. Add a
  `version_env` row (`quiet` only).
- `docs/reference/environment-variables.md`, the Muse paragraph after the Muse table:
  mention the probe env (`quiet` only), and that the update overlay forces
  `MUSE_NO_AUTO_UPDATE=0`, so the two are never both `1`.
- `docs/reference/providers/muse.md`, the `MUSE_NO_AUTO_UPDATE=1` bullet: add that
  SASE's version probes use it too (`quiet` only).

## Tests

- `tests/agent_clis/test_operations.py`:
  - Natural ordering:
    - `is_update_available("1.4.28-R10562.1", "1.4.25-R9361.1", NATURAL)` is true;
    - the reverse is false;
    - equal versions are false;
    - `…R10562.2` vs `…R10562.1` is true;
    - `None` on either side is false;
    - an untokenizable value falls back to inequality.
  - Keep the existing `EXACT` test.
  - **Incident regression:** a SELF_MANAGED Muse-shaped status with installed
    `1.4.28-R10562.1`, `NATURAL`, latest `1.4.25-R9361.1`, `self_update_argv`, and
    `self_update_env`:
    - `_update_available` is false;
    - `plan_agent_cli_status` returns strategy `NONE` with "already up to date";
    - `execute_agent_cli_updates` returns `ALREADY_CURRENT` and runs no command (a fake
      `run_fn` asserts it is never called).
  - Execute with a fake `run_fn` (exit 0, reprobe returns the old version):
    - latest newer → `FAILED` with the new reason;
    - latest equal or unknown → `ALREADY_CURRENT`.
  - (`quiet`) The reprobe call receives `env_overlay` equal to the status's
    `version_env`.
- `tests/agent_clis/test_detect.py`:
  - `"version_compare": "natural"` parses to `NATURAL`;
  - (`quiet`) `version_env` metadata is normalized onto the status and passed to both
    the main probe and the shadow-install probe;
  - a provider with no `version_env` calls `run_fn` without an `env_overlay` kwarg.
- `tests/test_update_status_revalidation.py`: a Muse-shaped candidate (latest
  `1.4.28-R10562.1`) whose live status is `NATURAL`:
  - kept when live installed is `1.4.25-R9361.1`;
  - dropped when live installed is `1.4.28-R10562.1` or newer.
- `tests/llm_provider/test_muse_provider_identity.py`:
  - `version_compare == "natural"`;
  - `self_update_env` contains both keys with values `"1"` and `"0"`;
  - (`quiet`) `version_env == {"MUSE_NO_AUTO_UPDATE": "1"}`.
- (`quiet`) `tests/test_llm_provider_registry.py`: `version_env` survives metadata
  normalization.
- (`quiet`) The post-install probe in `tests/agent_clis/test_install_execute.py` and the
  `probe_provider_cli_version` path (see
  `tests/llm_provider/test_claude_instruction_delivery.py` for its existing seam) pass
  the probe env. Add a focused test wherever a seam exists.

## Verification

1. `sase tool run check` must pass (`decisions:check-full-is-explicit`; never run
   `check-full`).
2. Smoke the incident shape with no network and no real update. Construct a Muse status
   with installed `1.4.28-R10562.1` and cached latest `1.4.25-R9361.1`. Call
   `plan_agent_cli_status` and confirm strategy `NONE`. A unit test is enough; do not
   run `sase agent-cli update muse` for real.
3. (`quiet`) Optional read-only check: note the mtime of
   `~/.local/bin/.muse-update-checked-at`, run `sase agent-cli list`, and confirm the
   mtime did not change.

## Risks

- With natural ordering, a channel rollback (latest older than installed) is no longer
  offered as an "update". This is acceptable: rollbacks are rare, and a downgrade via
  update is not what users expect.
- With `quiet`, Muse stops updating as a side effect of SASE status checks, so updates
  happen when the user takes SASE's update action (the daily comprehensive update
  already includes Muse once revalidation stops dropping it).
