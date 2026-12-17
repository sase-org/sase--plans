---
tier: epic
title:
  Fix release train, steward, and CI blockers and publish the next sase release to PyPI
goal:
  "Every blocking Master Gate and Full CI / qualification failure is fixed, the five
  release-train and steward defects across sase and sase-core are repaired, the burned
  v0.19.0 draft is abandoned by the live steward, sase-core publishes a complete release
  covering sase's pinned revision, release PR #327 (0.19.1) passes a full release.yml
  rehearsal and merges, the live steward train publishes and confirms the release on
  PyPI, and the published artifacts are independently verified and archived."
decisions:
  core_cut:
    ask: How should sase-core's release-plz cut run once core CI is green?
    choices:
      dispatch:
        Trigger release-plz immediately once core CI passes without waiting for 07:41
        UTC
      daily:
        Wait via zero-weight monitor for sase-core's scheduled 07:41 UTC daily cron cut
    default: dispatch
    why:
      Today's 07:41 UTC cut failed on a macOS runner cancel; one dispatch clears both
      lag and red
    answer: dispatch
  merge_approval:
    ask: How should the releasable release PR be merged once rehearsal passes?
    choices:
      gate: Pause for one /sase_gate approval running the steward's exact merge argv
      direct:
        Run the steward's exact merge argv directly once releasable and rehearsal is
        green
    default: gate
    why:
      Matches prior release epic sase-1s7 with one human confirmation before an
      irreversible PyPI tag
    answer: gate
phases:
  - id: steward-core-fix
    title: Abandon unrecoverable sealed candidates in sase-core's release steward policy
    depends_on: []
    size: medium
    description:
      "steward-core-fix: update sase-core's release_steward::policy::handle_active_train
      so an unpublishable sealed candidate with zero PyPI files and a completed
      release.yml run whose retained assets are missing or workflow is broken at tag
      proposes abandon_candidate instead of wedging in Waiting forever, with Rust unit
      tests."
  - id: ci-fixes
    title: Fix deterministic Master Gate and recurring Full CI / qualification failures
    depends_on: []
    size: medium
    description:
      "ci-fixes: split tests/llm_provider/test_agy_completion_guard.py below the toobig
      limit, provide SASE_AGY_PATH in test_provider_disable_smoke.py, and fix the
      recurring Full CI failures in test_refresh_warmup_gc.py,
      test_countdown_tick_gc.py, test_question_copy_panel.py, and
      test_swap_repro_native.py without weakening assertions."
  - id: train-and-steward-fixes
    title:
      Repair release.yml, steward draft/merge-commit handling, and bump sase-core pin
    depends_on:
      - steward-core-fix
    size: medium
    description:
      "train-and-steward-fixes: fix release.yml stash directory upload and missing
      contents:write permissions on exercise and confirm-install, fix
      _release_watch_actions.py draft lookup and _release_watch_facts.py
      merge_commit_sha handling, bump sase-core-revision.txt to include
      steward-core-fix, and add contract and end-to-end steward tests."
  - id: core-release-and-rehearse
    title: Publish sase-core, abandon burned v0.19.0, refresh PR
    depends_on:
      - ci-fixes
      - train-and-steward-fixes
    size: medium
    expect_commit: false
    description:
      "core-release-and-rehearse: orchestration and verification only (no repo commits
      expected); verify Master Gate and sase-core CI are green, cut or wait for the
      sase-core-rs PyPI release covering sase-core-revision.txt, confirm the live
      steward abandons burned v0.19.0, verify install-smoke, refresh PR #327 via
      publish.yml, and pass a full rehearse-mode release.yml run on the release branch."
  - id: publish-and-verify
    title: Merge release PR, publish through the steward train, and verify sase on PyPI
    depends_on:
      - core-release-and-rehearse
    size: medium
    expect_commit: false
    description:
      "publish-and-verify: release execution, verification, and artifact registration
      only (no repo commits expected); confirm the steward reports PR #327 releasable
      (waiting for the 09:00 UTC daily cadence window if needed), merge via the approved
      path, monitor release_watch --until-released to PyPI confirmation, verify digests,
      provenance, GitHub release state, and clean isolated install, and register
      evidence artifacts."
proposed_by: bbugyi200.athena.1o2
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-17 16:41:23
status: wip
---

- **PROMPT:**
  [prompts/202612/publish_next_sase_release.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/publish_next_sase_release.md)

# Publish the Next `sase` Release to PyPI

## Governing Decisions

This plan obeys the following SASE architectural decisions:

- `decisions:ci-two-speed-split` — Master pushes run `Master Gate` (fast per-SHA gate
  with lint + 8 test shards), while exhaustive `ci.yml` (`lint`, `test (3.12)`,
  `test (3.13)`, `test (3.14)`, plus advisory jobs) runs on schedule as `Full CI` and
  inside `release.yml`'s `qualify-ci` against the published `sase-core-rs`.
- `decisions:check-full-is-explicit` — Agents default to `sase tool run check` and never
  run `just check-full` unless explicitly instructed.
- `decisions:guarded-recipes` — Agents invoke `sase tool run check` in both `sase` and
  `sase-core`, never raw `just check`.
- `decisions:rust-core-required` — Shared release-steward policy lives in `sase-core`
  with no Python fallback; steward policy fixes land in `sase-core` first, `sase`'s
  `sase-core-revision.txt` moves past that commit, and `sase-core-rs` publishes to PyPI
  before `sase` releases.
- `decisions:host-owned-completion` and `decisions:handoffs-end-through-host-completion`
  — Agents never run raw `git commit`/`git push`; edits land via `/sase_final` commit
  declarations, and every turn-ending monitor or gate handoff is staged before
  declaring.

## Root-Cause Diagnosis (Live State on 2026-12-17)

PyPI currently serves `sase==0.18.1` (latest) and `sase-core-rs==0.46.8`. Release PR
**#327** (`chore(master): release 0.19.1`) is open on
`release-please--branches--master`, while an unpublished draft release **`v0.19.0`**
from 2026-11-12 remains open with zero PyPI files. Investigation across live GitHub
Actions logs, APIs, and code identified every blocker preventing publication:

### 1. Five Release-Train & Steward Defects (would burn `v0.19.1` or wedge the steward)

1. **`release.yml` `stash` crashes on `candidate/dist` directory** (line 331): In
   `v0.19.0` run `43224322324` (`stash` job `131204532836`),
   `gh release upload "${TAG}" candidate/* --clobber` failed with
   `read candidate/dist: is a directory`, uploading only `candidate-manifest.json` and
   `core-files.json` while never stashing the `.whl` or `.tar.gz`. Furthermore,
   `publish` does not list `stash` in `needs`, so `release` mode can proceed even when
   `stash` fails.
2. **`release.yml` `exercise` lacks `permissions: contents: write`** (lines 484–558): In
   `v0.19.0` run `43224322324` (`exercise` job `131205684663`), all 4 exercise legs
   passed (`4/4 legs green`), then `gh release upload "${TAG}" ...` failed with
   `release not found` because a `GITHUB_TOKEN` with read-only `contents` cannot see or
   mutate draft releases. That caused `publish` to reject with
   `exercise: required evidence missing: no exercise observation`.
3. **`release.yml` `confirm-install` lacks `permissions: contents: write`** (lines
   1164–1191): `confirm-install` downloads `candidate-manifest.json` from the
   still-draft release via `gh release download "${TAG}"` before `confirm` un-drafts it,
   yet declares no `permissions:` block — guaranteeing a `release not found` failure
   right after PyPI upload and preventing `confirm` from ever un-drafting the release.
4. **`tools/_release_watch_facts.py` compares tag peeled SHA to PR `head.sha` instead of
   `merge_commit_sha`**: `tools/_release_watch_actions.py` merges release PRs with
   `--merge`, creating a merge commit whose SHA differs from `head.sha` (verified on PR
   #322: `head.sha` = `c366d452...`, `merge_commit_sha` = `671ff5bd...`, tag `v0.19.0` =
   `671ff5bd...`). `_release_pr_context` ignores `merge_commit_sha`, so after merging a
   release PR and cutting the tag/draft, `collect_train_snapshot` passes `head.sha` as
   `merged_head_sha` and `_train_context` fails closed with `watcher_broken`
   (`tag/manifest mismatch for unsealed:...`) instead of starting `release.yml`.
5. **Zombie `v0.19.0` draft wedges the steward forever, and `_release_for_tag` 404s on
   drafts**:
   - In `sase-core` (`crates/sase_core/src/release_steward/policy.rs`,
     `handle_active_train`), `v0.19.0` is selected as the active train with
     `publishable = false`, `retained_asset_missing = true`, `qualify_red = None`, and
     `exercise_red = None` (because `_release_watch_facts.py` only sets `exercise_red`
     on `"exercise red:..."`, whereas missing exercise evidence reads
     `"required evidence missing: no exercise observation"`). `handle_active_train`
     ignores `retained_asset_missing` and `workflow_broken_at_tag` outside
     `red_train_action` and falls through to
     `Waiting("active train is not yet publishable")` with no action forever (which
     `attach_install` then masks as `install_broken`).
   - In `tools/_release_watch_actions.py` (`_release_for_tag`, line 554), abandonment
     fetches `repos/{repo}/releases/tags/{tag}`. Live verification confirms GitHub REST
     API always returns HTTP 404 for draft releases on that endpoint; draft releases are
     only returned by listing `repos/{repo}/releases`.
   - Per the tag-frozen workflow rule (`docs/contribute/release-train.md`), `v0.19.0` is
     permanently broken by its own `release.yml` and has zero PyPI files, so it must be
     burned via the canonical abandonment path rather than patched in place.

### 2. Master Gate & Full CI / Qualification Failures

1. **Master Gate `lint` (`toobig`)** — deterministic red on `19997650f1` (run
   `50148874143`): `tests/llm_provider/test_agy_completion_guard.py` is 1014 lines
   (limit: 1000).
2. **Master Gate `test (1)`** — deterministic CI red on `19997650f1` (run
   `50148874143`):
   `tests/llm_provider/test_provider_disable_smoke.py::test_provider_disable_fresh_process_smoke_matrix`
   asserts `out["xlarge"][0] == "agy"` after commit `b6790783a9`, but sets fake
   executables only for `SASE_CLAUDE_PATH`, `SASE_CODEX_PATH`, and `SASE_GROK_PATH` —
   not `SASE_AGY_PATH`. On CI runners without `agy` on `PATH`, `@xlarge` falls back to
   `codex`.
3. **Full CI / `qualify-ci` blocking jobs (`test (3.12)`, `test (3.13)`,
   `test (3.14)`)**: Every one of the last 4 Full CI runs failed in blocking `test (*)`
   jobs:
   - `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`
     failed in two consecutive `test (3.12)` runs (`50010792285`, `50103532771`) with
     `pump-free tasks still running: {<Task pending name='sase-agents-session-previews' ...>}`
     because `_stub_refresh_side_effects` does not stub
     `warm_agent_session_plan_previews` (or fleet refresh; see bead `sase-1zq`), so 100
     synthetic agents trigger unstubbed disk/plan scans under coverage overhead.
   - `tests/ace/tui/test_countdown_tick_gc.py::test_countdown_tick_repaint_leaves_no_strip_or_fifocache_garbage`
     failed in two of four `test (3.12)` runs (`49878357157`, `50103532771`) with the
     exact same signature `assert 74 == 0` (`37` dicts, `74` tuples, `148` lists, `74`
     `Strip`, `518` `FIFOCache` — 37 rows hitting unguarded `Strip` cache self-cycles).
   - `tests/ace/tui/test_question_copy_panel.py::test_panel_copy_flashes_and_checks_matching_shelf_card`
     failed in `test (3.13)` (`50103532771`) because `_FLASH_S = 0.8s` expired during
     `await pilot.pause()` under CI load before `assert "-flash" in card.classes`.
   - `tests/dev_update/test_swap_repro_native.py::test_dev_install_over_a_regular_wheel_never_hides_the_module`
     failed in `test (3.14)` (`50103532771`, tracked by `sase-1xu`) with
     `AttributeError: module 'sase_core_rs' has no attribute 'PAYLOAD'` during the
     regular-wheel-to-editable replacement window.
   - Note: `full / visual-test` failure on `test_model_picker_usage_hints_png_snapshot`
     in `50103532771` was already fixed by commit `205c40cfd7`; check Statistics visual
     snapshots after recent Statistics picker commits (`e98a9feb1e`, `6628e7a1d7`,
     `19997650f1`).

### 3. Upstream `sase-core` Lag, Failed Core Cut, and Install Canary

- `sase/sase-core-revision.txt` pins `4d19cad6a719fb38593b529cf1419023824707b3`, which
  is ahead of PyPI's `sase-core-rs==0.46.8`. `publish.yml` (`sync-release-metadata`)
  exits 3 with `CORE_LAG`, leaving PR #327 pinned at `sase-core-rs==0.44.2` (missing 92
  of 1020 bindings in `release-core-floor-smoke`).
- Today's scheduled `sase-core` `Release-plz` run `50077398659` failed in
  `Merge release PR` (`CORE_CUT_RED check=cargo_fmt_+_clippy_+_test_(macos-latest)`
  after a transient macOS runner cancellation), which will cause the steward to report
  `core_cut_red` once `v0.19.0` is abandoned until a fresh merge-capable core cut
  succeeds. `sase-core` PR #357 (`chore: release v0.46.9`) is open and green, and
  `pypi-headroom.yml` is green.
- `Install smoke` run `50076013992` cancelled `macos-latest` during the same runner
  outage, opening issue #335 (`[install-canary]`) and steward issue #336
  (`install_broken`). `install_broken` never blocks a qualified release (`policy.rs`
  `attach_install`), and dispatching `install-smoke.yml -f alert=true` confirms install
  health and closes #335.

## Shared Rules For Every Phase

- **Read required memory first** through `/sase_memory_read`:
  - always `lint_and_test.md` and `sase_beads.md`;
  - `tools.md` before changing files under `tools/`;
  - `sase_artifacts.md` before creating or linking evidence artifacts.
- **Open linked repos properly**: use `sase repo open sase-core -r "<why>"` before
  reading or modifying files in `sase-core`, and read its `AGENTS.md`.
- **Re-inventory first**: run `git fetch origin` before starting work; other epics land
  continuously on `master`.
- **Do not touch overlapping active epics/beads**: never close, reopen, edit, reassign,
  or relaunch `sase-1s7*`, `sase-1n6*`, `sase-1zu`, `sase-1zw`, `sase-1zq`, `sase-1zr`,
  or `sase-1xu` (cross-notes on `sase-1n6.11.4` and `sase-1s7` in `publish-and-verify`
  are explicitly allowed). Do not merge or close unrelated bot/external PRs (#300, #301,
  #319, #320, #323, #326, #328, #330).
- **Fix root causes, never weaken checks**: do not raise production timeouts/budgets,
  add assertion retry loops, skip/xfail failing tests, or delete assertions.
- **Verification discipline**: run `just fix` (or `just fmt` in `sase-core`) then
  `sase tool run check`. Never run `just check-full`.
- **Hand all external waits to `/sase_monitor`**: pure waits (`gh run watch`,
  `release_watch --until-released`, `sleep` to cadence window) use `-w 0` with standard
  status pairs (`WATCHING CI` / `WATCHED CI`, `WATCHING RELEASE` / `WATCHED RELEASE`,
  `SLEEPING FOR <n>s` / `SLEPT FOR <n>s`) and explicit deadlines so we wait as long as
  needed and no longer. Never end a turn promising to resume later.
- **No new beads from phases**: record any discovered follow-up as
  `PROPOSED FOLLOW-UP: <summary — detail>` on your own phase bead.
- **Never manually dispatch `release.yml -f mode=release` or `mode=resume`**, and never
  modify `RELEASE_STEWARD_MERGE_ENABLED` or branch protection.

---

## Phase `steward-core-fix`

**Repo:** `sase-core` (open with `sase repo open sase-core`).

### Scope

Repair `crates/sase_core/src/release_steward/policy.rs` (`handle_active_train`) so the
steward cannot wedge indefinitely on a broken sealed candidate like `v0.19.0`:

1. Read `crates/sase_core/src/release_steward/policy.rs` (`handle_active_train`,
   `red_train_action`, `abandon_action`), `facts.rs` (`CandidateEvalWire`), and
   `checks.rs` (`matching_release_run`).
2. After checking `eval.qualify_red` and `eval.exercise_red` (and before the
   `eval.publishable` / fallback `Waiting` branches), inspect the matching `release.yml`
   run (`matching_release_run(&workflows.release_yml, &train.tag, &train.sha)`):
   - If `!eval.publishable` AND `!matching.is_some_and(|run| run.status.is_in_flight())`
     AND
     `(eval.retained_asset_missing || eval.workflow_broken_at_tag || (matching.is_some_and(|run| run.status == RunStatusWire::Completed) && !eval.rerun_eligible))`:
     - If `!version_has_pypi_files(train)`: return a `Waiting` draft explaining that the
       sealed candidate completed without required retained assets/evidence and is
       burned, attaching `abandon_action(eval)`.
     - If `version_has_pypi_files(train)`: never propose abandonment; preserve the
       public candidate with an explicit detail message.
   - Keep the existing invariant intact: if a matching `release.yml` run is still in
     flight, never propose abandonment even if dists or observations have not uploaded
     yet.
3. Keep wire schema version unchanged (`CandidateEvalWire` already carries
   `retained_asset_missing` and `workflow_broken_at_tag`).
4. Add focused unit tests in `crates/sase_core/src/release_steward/tests/`:
   - Sealed generation-1 candidate with `qualify_red = None`, `exercise_red = None`,
     `publishable = false`, `retained_asset_missing = true`, completed `release.yml`
     run, and zero PyPI files -> proposes `TrainActionKindWire::AbandonCandidate`
     (matching live `v0.19.0`).
   - Same candidate while the matching `release.yml` run is `in_progress` -> stays
     `Waiting` with `train_action = None`.
   - Same candidate with `py_files_present > 0` -> never proposes abandonment.
   - Sealed candidate with completed `release.yml` run,
     `retained_asset_missing = false`, missing exercise/qualification observation
     (`publishable = false`, `rerun_eligible = false`), and zero PyPI files -> proposes
     `AbandonCandidate`.

### Verification

- Run `just fmt` then `sase tool run check` inside the opened `sase-core` checkout (give
  it >=10m or hand to a `verify` monitor if needed).
- Land via `/sase_final` with a `commit` decision for `sase-core`.

---

## Phase `ci-fixes`

**Repo:** `sase`. Read `lint_and_test.md` and `sase_beads.md`.

### Scope

Fix every deterministic Master Gate red and the recurring Full CI / `qualify-ci`
failures:

1. **Master Gate `lint` (`toobig`)**:
   - Split `tests/llm_provider/test_agy_completion_guard.py` (currently 1014 lines) into
     focused test modules (for example moving the stream-error tests
     `test_agy_stream_error_*` and shared fixtures/helpers into a companion helper or
     `tests/llm_provider/test_agy_stream_error.py`) so every resulting file is well
     under the 700-line info threshold.
   - Verify `just toobig` exits 0 with zero violations.
2. **Master Gate `test (1)` (`test_provider_disable_smoke.py`)**:
   - In `tests/llm_provider/test_provider_disable_smoke.py`
     (`test_provider_disable_fresh_process_smoke_matrix`), add
     `"SASE_AGY_PATH": str(_fake_executable(bin_dir / "agy"))` alongside the existing
     `SASE_CLAUDE_PATH`, `SASE_CODEX_PATH`, and `SASE_GROK_PATH` fakes.
   - Also isolate/verify that the test passes when `PATH` has no real provider binaries
     (e.g., running pytest with a stripped `PATH` containing only standard POSIX tools
     and Python), proving it passes identically on GitHub Actions Ubuntu runners.
3. **Full CI `test (3.12)` (`test_refresh_warmup_gc.py`)**:
   - In `tests/ace/tui/test_refresh_warmup_gc.py` (`_stub_refresh_side_effects`), stub
     `sase.ace.tui.actions.agents._loading_agent_session_previews.warm_agent_session_plan_previews`
     (and verify whether `_run_agents_fleet_refresh` / fleet refresh scheduling should
     also be stubbed per `sase-1zq` while keeping all auto-refresh merge, live-hint, and
     bead-warmup payload-release paths under real exercise).
   - Confirm `test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`
     leaves zero unstubbed `sase-agents-session-previews` tasks pending and passes
     cleanly under repeated parallel runs.
4. **Full CI `test (3.12)` (`test_countdown_tick_gc.py`)**:
   - Reproduce and root-cause the `assert 74 == 0` (`74` `Strip`, `518` `FIFOCache`,
     `37` `dict`) failure seen on Python 3.12 `test-cov` (`49878357157`, `50103532771`).
   - Test with Python 3.12 (`uv` has `cpython-3.12` installed) +
     `--cov=sase --cov-branch` and inspect:
     - `src/sase/ace/tui/util/textual_cycle_guards.py` (including edge cases such as
       `crop_extend` with `start < 0` or `end == cell_length`, `divide` cut lists, and
       whether `_DIVIDE_DECIDED` / `Strip.divide` can be left unpatched in a worker);
     - `tests/ace/tui/test_textual_cycle_guards.py` and
       `tests/ace/tui/test_countdown_tick_gc.py` running together in every order under
       xdist.
   - Fix the verified root cause in production or test isolation (never weaken the
     `counts.get(_STRIP, 0) == 0` or `counts.get(_FIFO, 0) == 0` assertions) and add a
     targeted regression test covering the triggering condition.
5. **Full CI `test (3.13)` (`test_question_copy_panel.py`)**:
   - In `tests/ace/tui/test_question_copy_panel.py`
     (`test_panel_copy_flashes_and_checks_matching_shelf_card`), remove the wall-clock
     race against `_FLASH_S = 0.8s` by controlling/capturing the flash timer callback
     deterministically (without increasing `_FLASH_S` in production) so the test
     reliably asserts `-copied` and `-flash` are applied on copy and `-flash` clears
     when the timer callback fires.
6. **Full CI `test (3.14)` (`test_swap_repro_native.py` / `sase-1xu`)**:
   - Inspect `Justfile` (`rust-dev-install`), `tools/` native-install helpers, and
     `tests/dev_update/test_swap_repro_native.py`
     (`test_dev_install_over_a_regular_wheel_never_hides_the_module`) to root-cause the
     `AttributeError: module 'sase_core_rs' has no attribute 'PAYLOAD'` empty-namespace
     window when replacing a regular wheel with an editable install.
   - Fix the actual install-order window so concurrent importers never observe a
     directory-without-`__init__.py` shadow, and verify with repeated runs (e.g., 10
     consecutive runs) under load.
7. **Targeted visual snapshot check**:
   - Run targeted `TZ=UTC just fix-tui-screenshots --check` on
     `tests/ace/tui/visual/test_ace_png_snapshots_model_picker_usage.py` and any
     Statistics visual snapshot test files to confirm recent commits (`e98a9feb1e`,
     `6628e7a1d7`, `19997650f1`) left no golden drift. If any Statistics golden drifted
     deterministically, update and visually inspect the diff report before keeping it.

### Verification

- Run `just fix`, `just toobig`, and `sase tool run check` (or prepared verification
  monitor per `/sase_final`).
- Land via `/sase_final`.

---

## Phase `train-and-steward-fixes`

**Repo:** `sase` (plus read-only lookup of `sase-core` via `sase repo open sase-core`).
Read `lint_and_test.md`, `sase_beads.md`, and `tools.md`.

### Scope

Repair the remaining four live release-train/steward defects in `sase` and advance
`sase-core-revision.txt` to include `steward-core-fix`:

1. **`.github/workflows/release.yml` — `stash` upload fix & `publish` dependency**:
   - In job `stash`, stop running `gh release upload "${TAG}" candidate/* --clobber`
     (which fails on `candidate/dist: is a directory`). Explicitly verify
     `candidate/dist/*.whl` (1 file) and `candidate/dist/*.tar.gz` (1 file) exist and
     upload:
     `gh release upload "${TAG}" candidate/candidate-manifest.json candidate/core-files.json candidate/dist/*.whl candidate/dist/*.tar.gz --clobber`.
   - Include `stash` in `publish.needs` (`[identity, build, stash, qualify, exercise]`)
     and in `publish` fail early when `inputs.mode == 'release'` and
     `needs.stash.result != 'success'` (keeping `resume` and `rehearse` working when
     `stash` is skipped).
2. **`.github/workflows/release.yml` — draft-release permissions & empty-upload guard**:
   - Add `permissions: { contents: write }` to job `exercise` (needed for
     `gh release upload "${TAG}" ...` on the draft release).
   - Add `permissions: { contents: write }` to job `confirm-install` (needed for
     `gh release download "${TAG}"` on the still-draft release).
   - In job `publish`, guard the `pypa/gh-action-pypi-publish@release/v1` step with an
     output check from `Copy only the planned uploads` so a `resume` run where all files
     are already on PyPI skips the upload action cleanly instead of passing an empty
     directory, while still recording the `publication` observation and running
     `confirm`.
3. **`tools/_release_watch_actions.py` — draft-safe `_release_for_tag`**:
   - Replace `self.github.json(f"repos/{self.repo}/releases/tags/{tag}")` in
     `_release_for_tag` with paginated release listing
     (`self.github.pages(f"repos/{self.repo}/releases")`, flattening pages the same way
     `ReleaseFactsReader._release_rows()` does) and matching
     `item.get("tag_name") == tag`.
   - Fail closed if zero or multiple releases match `tag` or if `draft` is not `True`.
4. **`tools/_release_watch_facts.py` — merged PR `merge_commit_sha` handling**:
   - In `_release_pr_context`, when the selected PR is merged (`merged_at` is set), read
     `merge_commit_sha` from `selected` (validating it with `_SHA_RE` when present,
     falling back to `head.sha` only when `merge_commit_sha` is absent or null).
   - Use that merged commit SHA for `merged_head_sha` (passed into `_train_context` so
     `fresh` accepts `tag_fact["peeled_sha"] == merged_head_sha` after a normal
     `--merge` commit!) and for `release_pr["head_sha"]` when `pr.merged` is true (so
     `policy.rs` `has_tag` and `matching_publish_run` match the actual commit on
     `master`).
   - Keep open PRs using `head.sha` verbatim (unchanged for `--match-head-commit`).
5. **Bump `sase-core-revision.txt`**:
   - Open `sase-core` (`sase repo open sase-core`), fetch `origin/master`, verify
     `steward-core-fix`'s commit is on `origin/master`, and update
     `sase-core-revision.txt` to `origin/master`'s full 40-hex SHA.
   - Rebuild the workspace `.venv`'s `sase_core_rs` (`just rust-dev-install`) so local
     tests execute the new Rust policy.
6. **Tests**:
   - Update `tests/test_github_actions_release.py` to assert:
     - `stash` does not pass `candidate/*` and explicitly uploads
       `candidate/candidate-manifest.json`, `candidate/core-files.json`, and
       `candidate/dist/*.whl` / `candidate/dist/*.tar.gz`;
     - `exercise` and `confirm-install` both declare
       `permissions == {"contents": "write"}`;
     - `publish` lists `stash` in `needs` and enforces `stash` success in `release`
       mode.
   - Update `tests/test_release_watch_actions.py` and
     `tests/test_release_watch_train_start_abandonment.py` so `MemoryGithub` serves
     `repos/{REPO}/releases` via `pages()` and fails if `/releases/tags/` is called for
     a draft release.
   - Add tests in `tests/test_release_watch_train_start_fresh.py` and
     `tests/_release_watch_facts_contract_cases.py` proving a non-fast-forward merged
     release PR (`head.sha != merge_commit_sha`) with tag
     `peeled_sha == merge_commit_sha` is accepted as `fresh` (not `manifest_mismatch`)
     and still fails closed when `peeled_sha` matches neither.
   - Add an end-to-end steward decision test (`tests/test_release_watch_decide.py` or
     sibling) verifying that a sealed candidate with `retained_asset_missing = True`,
     missing exercise observation, completed `release.yml` run, and zero PyPI files
     produces `abandon_candidate`.

### Verification

- Run `just fix` and `sase tool run check` (or prepared verification monitor).
- Land via `/sase_final`.

---

## Phase `core-release-and-rehearse`

**Repos:** `sase-core`, `sase` (workflow orchestration & verification only;
`expect_commit: false`). Read `lint_and_test.md` and `sase_beads.md`.

### Scope

Bring `sase` Master Gate, `sase-core` PyPI release, live steward abandonment of
`v0.19.0`, `install-smoke`, PR #327 metadata, and a full `release.yml` rehearsal to 100%
green:

1. **Verify `master` CI on both repos**:
   - Fetch `origin/master` in `sase` and `sase-core` and confirm `steward-core-fix`,
     `ci-fixes`, and `train-and-steward-fixes` have all landed.
   - Check the newest `Master Gate` run on `sase` `origin/master` HEAD and `CI` run on
     `sase-core` `origin/master` HEAD. If either is in progress, hand `gh run watch` to
     a zero-weight `/sase_monitor` (`WATCHING CI` / `WATCHED CI`).
   - Confirm every job in both runs concluded `success`. If a blocking defect persists,
     record exact logs as `PROPOSED FOLLOW-UP:` and close `-R canceled`.
2. **Publish `sase-core-rs` covering `sase-core-revision.txt`**:

> [!decision] core_cut = dispatch Once `sase-core` master CI is green, dispatch
> `gh workflow run release-plz.yml -R sase-org/sase-core -f dry_run=false`. Hand a
> zero-weight `/sase_monitor` (`WATCHING RELEASE` / `WATCHED RELEASE`, timeout `6h`) to
> wait until the cut completes and the subsequent push/publish run uploads all 5
> distributions (`manylinux_2_28_x86_64.whl`, `manylinux_2_28_aarch64.whl`,
> `universal2.whl`, `win_amd64.whl`, `.tar.gz`) to PyPI.

> [!decision] core_cut = daily Do not dispatch `release-plz.yml` manually. Start a
> zero-weight `/sase_monitor` (`WATCHING RELEASE` / `WATCHED RELEASE`, timeout `26h`)
> polling until `sase-core`'s scheduled `41 7 * * *` (07:41 UTC) cut completes and
> publishes all 5 distributions of a version whose tag contains `sase-core-revision.txt`
> to PyPI.

- Verify with `.venv/bin/python tools/ratchet_core_pin --check --ref origin/master` (or
  PyPI JSON + `git merge-base --is-ancestor` against the new `sase-core` tag) that the
  published `sase-core-rs` release is complete (all 5 unyanked dists) and contains
  `sase`'s `sase-core-revision.txt`, and that `sase-core`'s newest merge-capable cut
  succeeded (clearing `core_cut_red`).

3. **Confirm live steward abandons burned `v0.19.0`**:
   - Wait for the next scheduled 15-minute `release-steward.yml` tick on the updated
     `master` (or dispatch
     `gh workflow run release-steward.yml -R sase-org/sase -f live=true` and watch it
     with a zero-weight monitor).
   - Verify `gh release view v0.19.0 --json name,isDraft,assets` shows `isDraft: true`,
     title `[ABANDONED] v0.19.0`, and an attached
     `candidate-gen1-abandoned-run*-attempt*.json` asset, and verify `sase` `0.19.0`
     still has zero files on PyPI.
4. **Verify `install-smoke.yml` canary**:
   - Dispatch `gh workflow run install-smoke.yml -R sase-org/sase -f alert=true` and
     watch via zero-weight monitor until both `ubuntu-latest` and `macos-latest` legs
     succeed and issue #335 closes cleanly. (Note: `release_watch` reads scheduled
     `install-smoke` runs, so `install_broken` may remain a non-blocking secondary
     finding until the next 07:26 UTC cron.)
5. **Refresh PR #327 (`chore(master): release 0.19.1`) metadata**:
   - Dispatch bare `gh workflow run publish.yml -R sase-org/sase` and watch via
     zero-weight monitor (`WATCHING CI` / `WATCHED CI`).
   - Confirm `sync-release-metadata` succeeds and pushes the updated `pyproject.toml`
     (`sase-core-rs==<published_core>`), `uv.lock`, and
     `docs/overrides/generated/release_announce.html` to
     `release-please--branches--master`.
   - Wait for PR #327's checks on the new head SHA and verify all 3 merge-gate checks
     (`Conventional PR title`, `prepare`, `release-core-floor-smoke`) conclude
     `success`.
6. **Run and accept a full `rehearse`-mode `release.yml` on
   `release-please--branches--master`**:
   - Dispatch:
     `gh workflow run release.yml -R sase-org/sase --ref release-please--branches--master -f mode=rehearse`
   - Watch via zero-weight `/sase_monitor` (`WATCHING RELEASE` / `WATCHED RELEASE`,
     timeout `3h`).
   - Inspect EVERY job in the completed run:
     - `identity`, `build`, all 4 `exercise-legs` (`ubuntu-latest`/`macos-latest` x
       `wheel`/`sdist`), `exercise`, `qualify-prepare`, `qualify-ci / lint`,
       `qualify-ci / test (3.12)`, `qualify-ci / test (3.13)`,
       `qualify-ci / test (3.14)`, `qualify`, and `publish` (verify-only plan) must all
       conclude `success`!
     - Also inspect advisory jobs (`visual-test`, `perf-floors`, `tutorial-tests`,
       `ace-page-group-isolation`) and record their status in the close note.
   - If a blocking test job fails on attempt 1 with a single transient flake, at most
     one `gh run rerun <run_id> --failed` is allowed (matching qualification policy). If
     a blocking check fails deterministically, record the exact failing job/test as
     `PROPOSED FOLLOW-UP:` and close `-R canceled`.

### Done When

- `Master Gate` on `sase` HEAD and `CI` on `sase-core` HEAD are green.
- Published `sase-core-rs` is complete on PyPI and contains `sase-core-revision.txt`.
- `v0.19.0` draft is abandoned by the live steward (`[ABANDONED] v0.19.0` +
  observation).
- PR #327 has synced metadata and green merge-gate checks.
- One `rehearse`-mode `release.yml` run on `release-please--branches--master` has every
  blocking job and verify-only `publish` green.
- Close `-R done` with all run URLs, the published `sase-core-rs` version, and PR #327's
  head SHA.

---

## Phase `publish-and-verify`

**Repo:** `sase` (release execution, PyPI verification, and artifact registration only;
`expect_commit: false`). Read `lint_and_test.md`, `sase_beads.md`, and
`sase_artifacts.md`.

### Scope

Merge the releasable release PR, watch the live steward train publish to PyPI, verify
every PyPI and install invariant, and record durable SASE evidence artifacts:

1. **Preflight and daily cadence check**:
   - Run `.venv/bin/python tools/release_watch --once --json` (ensure local `.venv` has
     current `sase_core_rs` via `just rust-dev-install` if needed, without editing
     tracked files).
   - If the steward reports `waiting` solely because the current UTC time is before the
     daily `09:00 UTC` merge window, compute the exact seconds until `09:02 UTC` and
     start a zero-weight `/sase_monitor` (`SLEEPING FOR <n>s` / `SLEPT FOR <n>s`,
     `-w 0`) waiting only that long, then re-run `tools/release_watch --once --json`.
   - Confirm `primary.kind == "releasable"` with PR number (expected `#327`), version
     (expected `0.19.1`), and exact `head_sha`. (Any secondary `install_broken` finding
     from a prior scheduled canary does not block promotion.) If the steward reports any
     red state instead of `releasable`, record the JSON output as `PROPOSED FOLLOW-UP:`
     and close `-R canceled`.
2. **Merge the release PR**:

> [!decision] merge_approval = gate Create one `/sase_gate` approval titled
> `Merge sase release PR #<n> (<version>)` whose approve action runs the steward's exact
> merge argv: `gh pr merge <n> -R sase-org/sase --merge --match-head-commit <head_sha>`.
> Include links to the steward JSON state, green Master Gate run, published
> `sase-core-rs` version, and accepted rehearsal run. Provide a second branch if the
> owner merged manually or enabled `RELEASE_STEWARD_MERGE_ENABLED=true`. If
> `--match-head-commit` refuses because release-please moved the head, re-read the
> steward action and raise the gate at most once more. Never merge outside the approved
> gate and never set `RELEASE_STEWARD_MERGE_ENABLED`.

> [!decision] merge_approval = direct Run the steward's exact merge argv directly:
> `gh pr merge <n> -R sase-org/sase --merge --match-head-commit <head_sha>`. If
> `--match-head-commit` refuses because release-please moved the head, re-confirm
> `tools/release_watch --once --json` reports `releasable` on the refreshed head and
> retry at most once. Never set `RELEASE_STEWARD_MERGE_ENABLED`.

3. **Monitor the live steward train to PyPI confirmation**:
   - Once PR #327 is merged, start a zero-weight `/sase_monitor` (`WATCHING RELEASE` /
     `WATCHED RELEASE`, `-w 0`, timeout `13h`) running:
     `.venv/bin/python tools/release_watch --until-released <version> --poll 5m --deadline 12h`
   - Let the live scheduled `release-steward.yml` (15-minute ticks) own every train
     step: dispatching `publish.yml` to cut tag `v<version>` + draft release,
     dispatching `release.yml --ref v<version> -f mode=release`, and handling any
     eligible rerun or resume. Never manually dispatch `release.yml -f mode=release` or
     `mode=resume`.
   - `--until-released` exits `0` immediately on the first poll after `<version>` is
     confirmed and un-drafted (waiting no longer than needed).
   - If the train ends abandoned, `publish_conflict`, `vetoed`, or red past deadline,
     record the full steward output and `release.yml` run URL as `PROPOSED FOLLOW-UP:`
     and close `-R canceled`; never start a second release cycle.
4. **Independent PyPI & Clean-Install Verification (every check mandatory)**:
   - Confirm the `release.yml` run at `v<version>` concluded `success` with `identity`,
     `build`, `stash`, `exercise`, `qualify`, `publish`, `confirm-install` (both
     `ubuntu-latest` and `macos-latest`), and `confirm` all `success`.
   - Confirm `tools/release_watch --once --json` reports `v<version>` confirmed / no
     active unfinished train.
   - Fetch `https://pypi.org/pypi/sase/<version>/json`:
     - Verify HTTP 200 and non-yanked status.
     - Download `candidate-manifest.json` from GitHub release `v<version>` and prove the
       PyPI file list matches the manifest's sealed wheel and sdist **exactly**
       (filenames, sizes, SHA-256 digests, zero missing, zero extra).
   - Verify PyPI provenance at
     `https://pypi.org/integrity/sase/<version>/<filename>/provenance` for both wheel
     and sdist, confirming issuer `sase-org/sase` and workflow `release.yml`.
   - Confirm `gh release view v<version> --json isDraft,isLatest,assets` reports
     `isDraft: false`, `isLatest: true`, and attached
     `candidate-gen1-confirmation-*.json`.
   - **Clean isolated install from public PyPI**: in a fresh temp directory outside
     every repository, with isolated `HOME`, `SASE_HOME`, `XDG_*`, `UV_TOOL_DIR`,
     `UV_TOOL_BIN_DIR`, `UV_NO_CACHE=1`, and ambient `SASE_*` scrubbed:
     1. `uv tool install --python 3.12 --refresh "sase==<version>"`
     2. `sase version -j` reports `sase` `<version>` and the manifest's exact
        `sase-core-rs` version
     3. `sase core health --json` succeeds
5. **Register Durable Evidence Artifacts**:
   - Write in a fresh temp dir outside every repository:
     - `sase-<version>-pypi-release-evidence.md` (version, PyPI URL, GitHub release URL,
       merge commit & peeled tag SHA, `release.yml` run URL + per-job conclusions,
       PyPI-vs-manifest SHA-256 table, provenance summary, clean-install transcript,
       rehearsal URL, `sase-core-rs` PyPI version, and steward confirmation).
     - `pypi-sase-<version>.json` (raw PyPI JSON).
     - `install-check-sase-<version>.txt` (raw clean-install transcript).
   - Register each with `sase artifact create -p <file> -l "<label>" --bead <phase-id>`
     and verify with `sase artifact show <ref>`.
   - Append a brief informational note with the artifact refs and PyPI URL on
     `sase-1n6.11.4` and `sase-1s7` (change no statuses).

### Done When

Every check in step 4 passes on live PyPI and all three evidence artifacts are
registered. Close `-R done` with the PyPI URL, GitHub release URL, `release.yml` run
URL, and artifact refs.

---

## Landing

The epic land agent verifies that:

- all five phases closed `done` (or escalates cleanly if any phase closed `canceled`);
- `sase-core` and `sase` commits from `steward-core-fix`, `ci-fixes`, and
  `train-and-steward-fixes` are on `origin/master` with no leftover epic symbols;
- `sase` `<version>` is live and verified on PyPI with registered evidence artifacts;
- any `PROPOSED FOLLOW-UP:` notes are triaged through `/sase_new_task`.

The final summary reports the published `sase` version, PyPI URL, `sase-core-rs`
version, GitHub release URL, `release.yml` run URL, rehearsal URL, and evidence artifact
refs, and notes that unrelated open bot/external PRs (#300, #301, #319, #320, #323,
#326, #328, #330) were left untouched.
