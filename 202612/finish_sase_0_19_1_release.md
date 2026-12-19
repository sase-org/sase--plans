---
tier: epic
parent_bead: sase-1zz
title: Finish release.yml gaps, cut sase-core, and publish sase 0.19.1 to PyPI
goal: 'The omitted release.yml publish empty-upload guard, explicit stash wheel/sdist
  check, and Python steward abandonment E2E test are landed on master, a complete
  sase-core-rs release covering sase-core-revision.txt is published to PyPI, release
  PR #327 (0.19.1) passes a fresh release.yml rehearsal and merges through a human-approved
  gate, the live steward train publishes and confirms sase 0.19.1 on PyPI, and independent
  PyPI and clean-install evidence artifacts are registered.'
phases:
- id: release-yml-and-lint-readiness
  title: Finish remaining sase-1zz.3 release.yml guards and steward E2E test
  description: 'release-yml-and-lint-readiness: add the missed empty-upload guard
    to publish and explicit wheel/sdist checks to stash in .github/workflows/release.yml,
    add the Python end-to-end abandon_candidate steward decision test, and verify
    just toobig cleanliness on master without conflicting with an active sase-209
    worker.'
  size: small
  depends_on: []
- id: core-cut-and-rehearse
  title: Cut sase-core release, verify Master Gate, refresh PR
  description: 'core-cut-and-rehearse: orchestration and verification only (no repo
    commits expected); verify sase Master Gate and sase-core CI are green, dispatch
    sase-core''s release-plz cut so a complete sase-core-rs release covers sase-core-revision.txt
    and clears core_cut_red, refresh PR #327 via publish.yml, and pass a full rehearse-mode
    release.yml run on release-please--branches--master.'
  size: medium
  expect_commit: false
  depends_on:
  - release-yml-and-lint-readiness
- id: publish-and-verify
  title: Merge release PR
  description: 'publish-and-verify: release execution, PyPI verification, and evidence
    artifact registration only (no repo commits expected); confirm the steward reports
    PR #327 releasable (waiting for the 09:00 UTC daily cadence window if needed),
    merge via the human-approved gate, monitor release_watch --until-released to PyPI
    confirmation, verify digests, provenance, GitHub release state, and clean isolated
    install, and register durable evidence artifacts.'
  size: medium
  expect_commit: false
  depends_on:
  - core-cut-and-rehearse
proposed_by: bbugyi200.athena.sase-1zz.land
proposed_with: agy/gemini-4-neon-xhigh
create_time: 2026-12-18 20:56:22
status: wip
bead_id: sase-1zz.6
---

- **PROMPT:** [prompts/202612/finish_sase_0_19_1_release.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/finish_sase_0_19_1_release.md)
- **PARENT:** [202612/publish_next_sase_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)
- **BEAD:** [sase-1zz.6](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1zz/sase-1zz.6.md)

# Finish `release.yml` Gaps, Cut `sase-core`, and Publish `sase` `0.19.1` to PyPI

## Governing Decisions

This child epic of `sase-1zz` obeys the following SASE architectural decisions:

- `decisions:ci-two-speed-split` — Master pushes run `Master Gate`, while exhaustive
  `ci.yml` runs on schedule as `Full CI` and inside `release.yml`'s `qualify-ci` against
  the published `sase-core-rs`.
- `decisions:check-full-is-explicit` — Agents default to `sase tool run check` and never
  run `just check-full` unless explicitly instructed.
- `decisions:guarded-recipes` — Agents invoke `sase tool run check`, never raw
  `just check`.
- `decisions:rust-core-required` — Shared release-steward policy lives in `sase-core`
  with no Python fallback; `sase-core-rs` must publish a complete PyPI release covering
  `sase-core-revision.txt` before `sase` publishes.
- `decisions:host-owned-completion` and `decisions:handoffs-end-through-host-completion`
  — Agents never run raw `git commit`/`git push`; edits land via `/sase_final`, and
  turn-ending monitors or gates are staged before declaring.

Parent epic `sase-1zz`'s final reviewer decisions apply verbatim and are not re-asked:

- `core_cut = dispatch` — Dispatch `release-plz.yml -f dry_run=false` in `sase-core`
  once core CI is green.
- `merge_approval = gate` — Merge release PR `#327` only through a human-approved
  `/sase_gate` running the steward's exact `--match-head-commit` merge argv.

## Remaining Work Summary

Parent epic `sase-1zz` already completed phases `sase-1zz.1` (`steward-core-fix`,
`sase-core` `fbd166f6`), `sase-1zz.2` (`ci-fixes`, `sase` `d611a69e`), `sase-1zz.3`
(`train-and-steward-fixes`, `sase` `a5e4b812`), and `sase-1zz.4`
(`core-release-and-rehearse`, publishing `sase-core-rs==0.46.9`, abandoning burned
`v0.19.0`, passing `install-smoke`, passing `release.yml` rehearsal `50231485257`, and
fixing 4 additional release/test bugs in `1b0e21d8c8`, `473691b10a`, `27fb4546e3`, and
`5854e7dcd1`).

Landing verification of `sase-1zz` uncovered two remaining gaps preventing closeout:

1. **Three small omitted spec items from `sase-1zz.3`**:
   - `.github/workflows/release.yml` job `publish` does not emit an output from
     `Copy only the planned uploads` or guard `pypa/gh-action-pypi-publish@release/v1`
     when `publish-work/upload-only/` is empty during a `resume` run where all sealed
     files are already on PyPI.
   - `.github/workflows/release.yml` job `stash` passes `candidate/dist/*` without
     explicitly asserting exactly 1 `.whl` and 1 `.tar.gz` exist before uploading.
   - No Python end-to-end steward decision test covers the
     `retained_asset_missing = True` -> `abandon_candidate` path through `sase_core_rs`.
2. **`sase-1zz.5` (`publish-and-verify`) closed `canceled`, so `sase` `0.19.1` is still
   unpublished on PyPI** (`0.18.1` remains latest; PR `#327` remains open):
   - Between `sase-1zz.5` raising merge gate `custom-5e15854f` (09:18 UTC 2026-12-18)
     and resuming (01:35 UTC 2026-12-19), `sase-core` advanced past `0.46.9` and its
     scheduled cut `50314169496` failed on the known `sase-1vv` timing flake, putting
     the steward into `core_cut_red` while `sase-core-revision.txt` moved to `941b4303`
     (`CORE_LAG`). `sase-core` PR `#358` (`chore: release v0.46.10`) is already open
     with all checks green.
   - Meanwhile, active epic `sase-209` introduced `src/sase/bead/relaunch_hold.py` at
     1192 lines (breaking Master Gate `lint` `toobig`; `DISCOVERED ISSUE` recorded on
     `sase-209`) and deferred-kill test failures that `sase-209.land` is actively
     fixing.

## Shared Rules For Every Phase

- **Read required memory first** through `/sase_memory_read`:
  - always `lint_and_test.md` and `sase_beads.md`;
  - `sase_artifacts.md` before creating or linking evidence artifacts.
- **Re-inventory first**: run `git fetch origin` before starting work.
- **Do not touch unrelated active epics or PRs**: never close, reopen, edit, reassign,
  or relaunch `sase-1s7*`, `sase-1n6*`, `sase-209`, or unrelated open bot/external PRs
  (`#300`, `#301`, `#319`, `#320`, `#323`, `#326`, `#328`, `#330`). Cross-notes on
  `sase-1n6.11.4` and `sase-1s7` in `publish-and-verify` are explicitly allowed.
- **Verification discipline**: run `just fix` then `sase tool run check` for code
  commits. Never run `just check-full`.
- **Hand all external waits to `/sase_monitor`**: pure waits (`gh run watch`,
  `release_watch --until-released`, `sleep` to cadence window) use `-w 0` with standard
  status pairs (`WATCHING CI` / `WATCHED CI`, `WATCHING RELEASE` / `WATCHED RELEASE`,
  `SLEEPING FOR <n>s` / `SLEPT FOR <n>s`) and explicit deadlines.
- **No new beads from phases**: record any discovered follow-up as
  `PROPOSED FOLLOW-UP: <summary — detail>` on your own phase bead.
- **Never manually dispatch `release.yml -f mode=release` or `mode=resume`**, and never
  modify `RELEASE_STEWARD_MERGE_ENABLED` or branch protection.

---

## Phase `release-yml-and-lint-readiness`

**Repo:** `sase`. Read `lint_and_test.md` and `sase_beads.md`.

### Scope

1. **`.github/workflows/release.yml` — `publish` empty-upload guard**:
   - Give step `Copy only the planned uploads` `id: copy`.
   - When `publish-work/upload-only` is empty, write `has_uploads=false` to
     `"$GITHUB_OUTPUT"`; otherwise write `has_uploads=true`.
   - Update step `Publish the missing files to PyPI`
     (`pypa/gh-action-pypi-publish@release/v1`) `if:` condition to:
     `if: ${{ (inputs.mode == 'release' || inputs.mode == 'resume') && steps.copy.outputs.has_uploads == 'true' }}`
     so a `resume` run where all sealed files are already on PyPI skips the upload
     action cleanly while still recording the `publication` observation and running
     `confirm`.
2. **`.github/workflows/release.yml` — explicit wheel/sdist validation in `stash`**:
   - Before calling `gh release upload`, verify `candidate/dist/*.whl` matches exactly 1
     file and `candidate/dist/*.tar.gz` matches exactly 1 file (failing closed with a
     clear `::error::` otherwise), and explicitly pass
     `candidate/candidate-manifest.json candidate/core-files.json candidate/dist/*.whl candidate/dist/*.tar.gz --clobber`.
3. **Tests**:
   - Update `tests/test_github_actions_release.py` to assert:
     - `Copy only the planned uploads` has `id == "copy"` and emits `has_uploads`;
     - `Publish the missing files to PyPI` gates on
       `steps.copy.outputs.has_uploads == 'true'`;
     - `stash` explicitly verifies and uploads `candidate/dist/*.whl` and
       `candidate/dist/*.tar.gz` alongside `candidate/candidate-manifest.json` and
       `candidate/core-files.json`.
   - Add an end-to-end Python steward decision test (in
     `tests/test_release_watch_train_start_abandonment.py` or
     `tests/test_release_watch_train_start_walk.py`) exercising `sase_core_rs` through
     `_release_watch_decide.decide(...)` and proving that a sealed generation-1
     candidate with `retained_asset_missing = True`, `publishable = False`,
     `qualify_red = None`, `exercise_red = None`, a completed `release.yml` run, and
     zero PyPI files produces `train_action.action.kind == "abandon_candidate"`, while
     an in-flight `release.yml` run stays waiting with `train_action = None`.
4. **Check `just toobig` cleanliness on `origin/master`**:
   - Run `just toobig` and check
     `sase bead read sase-209 -r "Check if sase-209 closed without splitting relaunch_hold.py"`.
   - If `just toobig` exits 0, no further edit is needed.
   - If `src/sase/bead/relaunch_hold.py` still exceeds 1000 lines AND `sase-209` is
     already `closed`, split `src/sase/bead/relaunch_hold.py` into private helper
     submodule(s) below 1000 lines while keeping all existing public imports and
     behavior intact.
   - If `sase-209` is still `in_progress`, do NOT edit `relaunch_hold.py` (avoid
     conflicting with `sase-209.land`); note the status and let Phase 2 verify Master
     Gate once `sase-209` lands.

### Verification

- Run `just fix` and `sase tool run check` (or prepared verification monitor per
  `/sase_final`).
- Land via `/sase_final`.

---

## Phase `core-cut-and-rehearse`

**Repos:** `sase-core`, `sase` (workflow orchestration & verification only;
`expect_commit: false`). Read `lint_and_test.md` and `sase_beads.md`.

### Scope

1. **Verify `master` CI on both repos**:
   - Fetch `origin/master` in `sase` and (via `sase repo open sase-core`) `sase-core`,
     confirming Phase 1's commit is on `sase` `origin/master`.
   - Inspect the newest `CI` run on `sase-core` `origin/master` HEAD and `Master Gate`
     run on `sase` `origin/master` HEAD. Watch any in-flight run via zero-weight
     `/sase_monitor` (`WATCHING CI` / `WATCHED CI`).
   - If `sase` `Master Gate` is still red solely because active epic `sase-209` has not
     finished landing `relaunch_hold.py` / deferred-kill fixes, check
     `sase bead read sase-209` and wait up to 2h for `sase-209.land` to land and trigger
     a fresh green `Master Gate`; if a single known flake fails one shard, allow at most
     one `gh run rerun <id> --failed` per qualification policy. If a deterministic
     blocker persists with no active fix in flight, record exact logs as
     `PROPOSED FOLLOW-UP:` and close `-R canceled`.
2. **Publish `sase-core-rs` covering `sase-core-revision.txt` (`core_cut = dispatch`)**:
   - Run `.venv/bin/python tools/ratchet_core_pin --check --ref origin/master` and
     `.venv/bin/python tools/release_watch --once --json`.
   - If `CORE_LAG` or `core_cut_red` holds, dispatch:
     `gh workflow run release-plz.yml -R sase-org/sase-core -f dry_run=false`
   - Monitor via zero-weight `/sase_monitor` (`WATCHING RELEASE` / `WATCHED RELEASE`,
     timeout `6h`) until the cut merges the core release PR (expected `#358` `v0.46.10`)
     and publishes all 5 unyanked dists (`manylinux_2_28_x86_64.whl`,
     `manylinux_2_28_aarch64.whl`, `universal2.whl`, `win_amd64.whl`, `.tar.gz`) to
     PyPI.
   - Verify `.venv/bin/python tools/ratchet_core_pin --check --ref origin/master` exits
     0 and `core_cut_red` is cleared.
3. **Refresh release PR `#327` (`chore(master): release 0.19.1`) metadata**:
   - Dispatch bare `gh workflow run publish.yml -R sase-org/sase` and watch via
     zero-weight monitor (`WATCHING CI` / `WATCHED CI`).
   - Confirm `sync-release-metadata` succeeds and updates `pyproject.toml`
     (`sase-core-rs==<published_core>`), `uv.lock`, and
     `docs/overrides/generated/release_announce.html` on
     `release-please--branches--master`.
   - Wait for PR `#327`'s checks on the new head SHA and verify all 3 merge-gate checks
     (`Conventional PR title`, `prepare`, `release-core-floor-smoke`) conclude
     `success`.
4. **Run and accept a fresh `rehearse`-mode `release.yml`**:
   - Dispatch:
     `gh workflow run release.yml -R sase-org/sase --ref release-please--branches--master -f mode=rehearse`
   - Watch via zero-weight `/sase_monitor` (`WATCHING RELEASE` / `WATCHED RELEASE`,
     timeout `3h`).
   - Confirm EVERY blocking job (`identity`, `build`, all 4 `exercise-legs`, `exercise`,
     `qualify-prepare`, `qualify-ci / lint`, `qualify-ci / test (3.12)`,
     `qualify-ci / test (3.13)`, `qualify-ci / test (3.14)`, `qualify`, and verify-only
     `publish`) concludes `success` (at most one `gh run rerun <id> --failed` for a
     single transient flake). Record advisory job conclusions in the close note.
   - If a blocking check fails deterministically, record exact logs as
     `PROPOSED FOLLOW-UP:` and close `-R canceled`.

### Done When

- `Master Gate` on `sase` HEAD and `CI` on `sase-core` HEAD are green.
- Published `sase-core-rs` is complete on PyPI, contains `sase-core-revision.txt`, and
  `core_cut_red` is cleared.
- PR `#327` has synced metadata and green merge-gate checks.
- One fresh `rehearse`-mode `release.yml` run on `release-please--branches--master`
  (covering Phase 1's workflow fix) has every blocking job and verify-only `publish`
  green.
- Close `-R done` with all run URLs, the published `sase-core-rs` version, and PR
  `#327`'s head SHA.

---

## Phase `publish-and-verify`

**Repo:** `sase` (release execution, PyPI verification, and artifact registration only;
`expect_commit: false`). Read `lint_and_test.md`, `sase_beads.md`, and
`sase_artifacts.md`.

### Scope

1. **Preflight and daily cadence check**:
   - Run `.venv/bin/python tools/release_watch --once --json` (refreshing `.venv`'s
     `sase_core_rs` via `just rust-dev-install` if needed, without editing tracked
     files).
   - If the steward reports `waiting` solely because `master` moved after Phase 2's
     refresh (stale head, green Master Gate, and no core lag), dispatch bare
     `publish.yml` once to refresh PR `#327`, wait for its 3 merge-gate checks, and
     re-run `release_watch --once --json`.
   - If the steward reports `waiting` solely because UTC time is before the daily
     `09:00 UTC` merge window, compute exact seconds until `09:02 UTC` and start a
     zero-weight `/sase_monitor` (`SLEEPING FOR <n>s` / `SLEPT FOR <n>s`, `-w 0`), then
     re-run `release_watch --once --json`.
   - Confirm `primary.kind == "releasable"` with PR number (expected `#327`), version
     (expected `0.19.1`), and exact `head_sha`. (Secondary `install_broken` does not
     block.) If any red state blocks promotion, record the full steward JSON as
     `PROPOSED FOLLOW-UP:` and close `-R canceled`.
2. **Merge the release PR (`merge_approval = gate`)**:
   - Create one `/sase_gate` approval titled `Merge sase release PR #<n> (<version>)`
     whose approve action runs the steward's exact merge argv:
     `gh pr merge <n> -R sase-org/sase --merge --match-head-commit <head_sha>`.
   - Include links to the steward JSON state, green Master Gate run, published
     `sase-core-rs` version, and accepted rehearsal run, plus a second branch if the
     owner merged manually or enabled `RELEASE_STEWARD_MERGE_ENABLED=true`.
   - If `--match-head-commit` refuses because release-please moved the head, re-confirm
     `releasable` on the refreshed head and raise the gate at most once more. Never
     merge outside the approved gate and never set `RELEASE_STEWARD_MERGE_ENABLED`.
3. **Monitor the live steward train to PyPI confirmation**:
   - Once PR `#327` is merged, start a zero-weight `/sase_monitor` (`WATCHING RELEASE` /
     `WATCHED RELEASE`, `-w 0`, timeout `13h`) running:
     `.venv/bin/python tools/release_watch --until-released <version> --poll 5m --deadline 12h`
   - Let scheduled `release-steward.yml` own every train step; never manually dispatch
     `release.yml -f mode=release` or `mode=resume`.
   - If the train ends abandoned, `publish_conflict`, `vetoed`, or red past deadline,
     record the full steward output and `release.yml` run URL as `PROPOSED FOLLOW-UP:`
     and close `-R canceled`; never start a second release cycle.
4. **Independent PyPI & Clean-Install Verification (every check mandatory)**:
   - Confirm the `release.yml` run at `v<version>` concluded `success` across
     `identity`, `build`, `stash`, `exercise`, `qualify`, `publish`, `confirm-install`
     (both `ubuntu-latest` and `macos-latest`), and `confirm`.
   - Confirm `tools/release_watch --once --json` reports `v<version>` confirmed / no
     active unfinished train.
   - Fetch `https://pypi.org/pypi/sase/<version>/json`: verify HTTP 200, non-yanked, and
     prove the PyPI file list matches `candidate-manifest.json` from GitHub release
     `v<version>` **exactly** (filenames, sizes, SHA-256 digests, zero missing, zero
     extra).
   - Verify PyPI provenance at
     `https://pypi.org/integrity/sase/<version>/<filename>/provenance` for both wheel
     and sdist, confirming issuer `sase-org/sase` and workflow `release.yml`.
   - Confirm `gh release view v<version> --json isDraft,isLatest,assets` reports
     `isDraft: false`, `isLatest: true`, and attached
     `candidate-gen1-confirmation-*.json`.
   - Clean isolated install from public PyPI in a fresh temp directory outside every
     repository, with isolated `HOME`, `SASE_HOME`, `XDG_*`, `UV_TOOL_DIR`,
     `UV_TOOL_BIN_DIR`, `UV_NO_CACHE=1`, and ambient `SASE_*` scrubbed:
     1. `uv tool install --python 3.12 --refresh "sase==<version>"`
     2. `sase version -j` reports `sase` `<version>` and the manifest's exact
        `sase-core-rs` version
     3. `sase core health --json` succeeds
5. **Register Durable Evidence Artifacts**:
   - Write in a fresh temp dir outside every repository:
     - `sase-<version>-pypi-release-evidence.md`
     - `pypi-sase-<version>.json`
     - `install-check-sase-<version>.txt`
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

The child epic's land agent verifies all three child phases closed `done`, confirms
Phase 1's commit is on `origin/master` with no leftover epic symbols, confirms `sase`
`<version>` is live and verified on PyPI with registered evidence artifacts, triages any
new `PROPOSED FOLLOW-UP:` notes through `/sase_new_task`, and then follows the
`parent_bead: sase-1zz` handoff to resume and close parent epic `sase-1zz` (confirming
all `sase-1zz` commits and no leftover epic symbols, running `just symvision`, and
marking `plan:202612/publish_next_sase_release.md` `status: done`).
