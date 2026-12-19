---
tier: epic
title: Clear Master Gate, qualify PR 327 and verify the public sase 0.19.1 release
goal: 'Master Gate passes on the repaired tip, a fresh rehearsal qualifies PR 327
  at its reviewed head, and the human-approved merge leads to a confirmed sase 0.19.1
  release with independent public PyPI and install evidence.

  '
phases:
- id: unblock-master
  title: Repair the two reproducible Master Gate failures
  size: medium
  depends_on: []
  description: 'unblock-master: integrate any outstanding test splits and snippet
    worker inventory correction with the existing owners and verify the affected tests
    and lint locally before host completion.'
- id: qualify-head
  title: Verify the landed fixes and rehearse the current release PR
  size: medium
  depends_on:
  - unblock-master
  expect_commit: false
  description: 'qualify-head: verify hosted Master Gate and core coverage after the
    fixes land, reconcile release metadata if stale, and qualify the exact PR head
    with a full rehearsal. Workflow operations and verification only, with no repository
    edits.'
- id: publish-and-prove
  title: Obtain merge approval and prove publication from public PyPI
  size: medium
  depends_on:
  - qualify-head
  expect_commit: false
  description: 'publish-and-prove: gate the merge on the reviewed SHA, follow the
    live steward through confirmation, check provenance and an isolated install, then
    register three evidence artifacts. Release operations and external evidence only,
    with no repository edits.'
proposed_by: bbugyi200.athena.sase-1zz.6.land
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-1zz.6
create_time: 2026-12-19 00:26:54
status: wip
bead_id: sase-1zz.6.4
---

- **PROMPT:** [prompts/202612/qualify_and_ship_sase_0_19_1.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/qualify_and_ship_sase_0_19_1.md)
- **PARENT:** [202612/finish_sase_0_19_1_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/finish_sase_0_19_1_release.md)
- **BEAD:** [sase-1zz.6.4](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1zz/sase-1zz.6.4.md)

# Qualify and ship sase 0.19.1

This continues the unfulfilled work of `sase-1zz.6.2` and `sase-1zz.6.3`, both canceled
before release. The first phase needs a host commit on master before the second can test
that SHA in GitHub Actions. Only a qualified head can go to the merge gate. Record the
verification for each handoff on the phase bead.

## Starting evidence and decisions

- `6342cebaf4` already landed the stash and empty-upload guards and the two Rust-backed
  abandonment cases. All 35 focused tests passed. The relaunch fix in `1016dc08c4`
  cleared the old blocker. All 38 tests across the three previously failing ACE modules
  passed. Preserve these changes.
- [Master Gate 50441916346](https://github.com/sase-org/sase/actions/runs/50441916346)
  failed on `cf62396637`. Read the four job excerpts via
  `sase artifact read file:explicit:73cf1614a5fa1760f3e1fc5f "Check the same-SHA CI and local evidence"`.
- Core tag `v0.46.10` at `6a8504b4` contains the new pin `c362cb16`. Core CI 50440665744
  and publication 50440665650 passed. PyPI has all five files.
  [Metadata run 50447622038](https://github.com/sase-org/sase/actions/runs/50447622038)
  updated [PR 327](https://github.com/sase-org/sase/pull/327) to `747498ce94` with that
  core. All three required PR checks passed. The steward then reported `gate_red` on
  master at 05:23 UTC on December 19. A failed-jobs rerun cannot repair static
  violations. Rehearsal 50231485257 predates the guards. Neither head is approval for a
  new merge.
- The final choices on `sase-1zz` remain `core_cut = dispatch` if fresh lag requires it
  and `merge_approval = gate` for the exact matching head. Follow
  `decisions:ci-two-speed-split` for the per-SHA Master Gate and scheduled Full CI. Use
  the release workflow's own blocking qualification verdict. Preserve the Rust steward
  under `decisions:rust-core-required`.
- For source changes follow `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`. Run `just fix` and `sase tool run check`. Never
  run `just check-full`. Follow `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`. Use `/sase_monitor` with weight 0
  and explicit deadlines for external waits. Stage each gate or monitor, then finish via
  `/sase_final`. Leave commits and pushes to the host.
- Each phase reads `sase_beads.md` and `lint_and_test.md` via `/sase_memory_read`,
  fetches origin and checks for concurrent changes. Use `/sase_repo` for other
  checkouts. Use `sase bead read` to check dependencies and outcomes. If a prerequisite
  failed, record the actual blocker. Do not treat a canceled dependency as success. Keep
  the release scoped to 0.19.1. Leave unrelated PRs and work assignments alone.

## unblock-master

1. Check current master, `sase-20n`, `dev-q.3.1` and `dev-q.3.1.4` for intervening
   repairs. Record ownership on the relevant beads before editing. If a fix is underway,
   coordinate through the bead, follow the active work with a bounded monitor, then
   verify the resulting diff. Avoid duplicate changes. The split maintenance waiter has
   its own report `sase-20m`. This release does not require repairing that scheduler or
   stopping agents.
2. Reproduce `just toobig`. For outstanding violations split
   `tests/ace/tui/test_legend_tui_review_and_panes.py` (1100 lines) by modal and pane
   coverage and `tests/agents_sync/test_publication_replay_recovery.py` (1430 lines) by
   local replay and research layout coverage. Use private helper modules for shared
   fixtures and explicit imports. Preserve test collection, parametrization, marks and
   isolation. Compare collected test names and counts before and after and run all
   affected modules. Keep each file below 1000 lines and leave the limit intact. Before
   the split, the two modules and the snippet actions module below passed 46 tests
   together at `cf62396637`.
3. Read `ace.md` and `tui.md` before TUI changes. If still absent, register
   `SnippetsPanelActionsMixin._submit_apply_retry` from
   `src/sase/ace/tui/modals/snippets_panel_actions.py` next to `snippet.write` in
   `src/sase/ace/tui/_proc_producer_sites_actions.py`. Match the `session_worker` type
   `snippet-apply-retry`, UI-only lifecycle, completion and
   `snippet-apply-retry:{apply_target}` scope and deduplication. Assert its ID and
   adjust the reviewed producer count (63 to 64 on this baseline) in
   `tests/ace/tui/test_proc_producer_inventory.py`. Keep the AST comparison. Run that
   entire file and `tests/ace/tui/modals/test_snippets_panel_actions.py`.
4. Prove `just toobig` and the focused suites pass. Run the standard checks above for
   edits. Include test results and what landed elsewhere in the note. If all fixes
   already landed, document the verifying commits and use an accurate typed no-commit
   reason. End at host completion. The next phase owns checks requiring the resulting
   SHA.

## qualify-head

1. Confirm the first phase fixes and `6342cebaf4` are on fetched `origin/master`.
   Require the Master Gate run for that precise tip to succeed. Check the latest Full CI
   for new qualification failures. For a single confirmed transient allow at most one
   failed-jobs rerun per run. Distinguish the waiting-header and Macro garbage failures
   in `sase-20o` and `sase-20p` from deterministic failures. If a blocking failure
   persists, identify the source and coordinate a repair with its owner before
   restarting qualification on the fixed tip. Keep any unresolved blocking job visible
   with its URL, failing SHA, error and owner. Never bypass lint, change protection or
   promote a red candidate.
2. Open `sase-core` via `/sase_repo`, fetch origin, verify green core CI, and check
   containment of the current `sase-core-revision.txt` in the published tag. Run
   `.venv/bin/python tools/ratchet_core_pin --check --ref origin/master` and
   `.venv/bin/python tools/release_watch --once --json`. Exit 2 with PINNED and a
   pending metadata change is expected on master before the release branch sync. If
   fresh CORE_LAG or core_cut_red requires another cut, use the approved
   `gh workflow run release-plz.yml -R sase-org/sase-core -f dry_run=false` once after
   green CI. Follow the cut and publication for up to 6h. Verify four unyanked wheels
   (Linux x86_64 and aarch64, macOS universal2 and Windows amd64), sdist and no
   remaining core cut blocker. Reuse 0.46.10 when it still covers the pin.
3. Check current PR state before dispatch. If the release branch lacks today's green
   master or correct metadata, check for an in-flight refresh and otherwise run
   `gh workflow run publish.yml -R sase-org/sase` once. Verify successful
   sync-release-metadata. Fetch again. Check ancestry, 0.19.1 version, exact core in
   pyproject.toml and uv.lock, and generated release announcement. Require exit 0 from
   the same pin check with `--ref origin/release-please--branches--master`. Require
   green Conventional PR title, prepare and release-core-floor-smoke at the resulting PR
   head. Never apply or push generated metadata manually.
4. Run
   `gh workflow run release.yml -R sase-org/sase --ref release-please--branches--master -f mode=rehearse`
   and follow the matching run for up to 3h. Check its head SHA and inspect all
   attempts. Require successful identity, build, all four exercise legs, exercise,
   qualify-prepare, qualification preparation and core build, lint, Python 3.12 through
   3.14 tests, qualify verdict and verify-only publish. Record all advisory results
   separately. Preserve the exact tested master and PR SHAs, core version and all
   workflow URLs in the phase note. If a deterministic blocker persists, stop promotion
   and record the evidence for repair. Never accept an old rehearsal after a head
   change.

## publish-and-prove

1. Read `sase_artifacts.md` before handling evidence. Recheck PR, master, core,
   qualifying run and the read-only steward JSON. If only the daily cadence remains,
   monitor until 09:02 UTC, then recheck. If master or the head changed, repeat the
   relevant green checks, sync and rehearsal from qualify-head for the new identity.
   Require `primary.kind == "releasable"` for PR 327, 0.19.1 and the qualified head.
   Secondary install_broken alone does not block. On a red preflight, record the JSON
   and halt promotion.
2. Use `/sase_gate` for human approval titled `Merge sase release PR #327 (0.19.1)`.
   Include the steward JSON, SHA, Master Gate, complete core and rehearsal links. Run
   only the steward's exact merge argv on approval, targeting `GH_REPO=sase-org/sase`
   through the gate environment and preserving
   `gh pr merge 327 --merge --match-head-commit <head_sha>`. Include a branch to verify
   an owner-managed merge if already performed or enabled. Respect rejection. On a
   stale-head refusal requalify and ask at most once more. Never reuse an earlier
   approval, directly merge, set RELEASE_STEWARD_MERGE_ENABLED or dispatch release or
   resume mode.
3. Verify the actual merged commit. If already merged, check its approval and
   qualification history and continue from the real train state. Follow the scheduled
   steward with a 13h zero-weight release monitor for
   `.venv/bin/python tools/release_watch --until-released 0.19.1 --poll 5m --deadline 12h`.
   Preserve the JSON and workflow URL if abandoned, conflicted, vetoed or red at
   deadline. Never start a second cycle. Require proof of successful identity, build,
   stash, exercise, qualify, publish, Ubuntu and macOS confirm-install and confirm at
   v0.19.1. Verify steward confirmation and no unfinished train. Bind tag, merge SHA and
   candidate manifest.
4. Independently verify HTTP 200 at `https://pypi.org/pypi/sase/0.19.1/json`. Require
   exactly the sealed wheel and sdist, both unyanked, with identical names, sizes and
   SHA-256 digests to candidate-manifest.json on the release. For each file check
   `https://pypi.org/integrity/sase/0.19.1/<filename>/provenance` for sase-org/sase and
   release.yml. Verify non-draft, non-prerelease and matching
   candidate-gen1-confirmation-\*.json via `gh release view`. Verify latest by comparing
   its release ID and tag with `gh api repos/sase-org/sase/releases/latest` (local gh
   lacks isLatest).
5. Use an empty temporary directory outside all checkouts for the isolated public
   install. Scrub inherited SASE, Python, project and index overrides. Give HOME,
   SASE_HOME, XDG directories, UV_TOOL_DIR and UV_TOOL_BIN_DIR private locations and set
   UV_NO_CACHE=1. Run `uv tool install --python 3.12 --refresh "sase==0.19.1"` against
   public PyPI. Invoke the newly installed binary by absolute path. Require
   `sase version -j` to show 0.19.1 and the manifest's exact core, and
   `sase core health --json` to pass.
6. Save `sase-0.19.1-pypi-release-evidence.md`, `pypi-sase-0.19.1.json` and
   `install-check-sase-0.19.1.txt` with the SHAs, workflow and gate evidence, digest and
   provenance comparison, steward and release status and sanitized command results.
   Register each via
   `sase artifact create -p <file> -l "<label>" --bead <this-phase-id>` and verify each
   ref with `sase artifact show`. Record all refs and the PyPI, GitHub release,
   rehearsal and publication URLs in the phase note. Add the informational PyPI URL and
   refs on `sase-1n6.11.4` and `sase-1s7` only, leaving their statuses alone. Report
   success only after all independent checks and registration succeed.
