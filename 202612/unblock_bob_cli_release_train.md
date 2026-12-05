---
tier: tale
title: Unblock the bob-cli release train so bob-cli-uk.10's release gate can fire
goal:
  bob-cli's daily release train goes green on master and ships a version tag that
  contains commit 57511400. The `bob-cli-uk.10--mon` monitor can then exit and wake the
  backfill phase without anyone touching the monitor.
size: small
decisions:
  dispatch_release:
    ask:
      Once exact-SHA CI is green, dispatch the release train now instead of waiting for
      its next scheduled slot?
    default: false
    why: The scheduled slot ships within a day, and a crates.io version can't be undone
    answer: true
proposed_by: bbugyi200.apollo.hs
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-05 18:13:06
status: wip
---

# Plan: Make the meet_route tests pandoc-free so the release train ships again

## Why this plan exists (diagnosis)

`bob-cli-uk.10` (epic `bob-cli-uk`, phase "Backfill the vault's 82 choices") is stuck.
Its root turn ended on 2026-12-05 and left the monitor `bob-cli-uk.10--mon`
("bob-cli-uk.10 release gate"). That monitor runs `git fetch --tags` every 5 minutes and
exits only when a tag contains commit `57511400`. The monitor is healthy, but its exit
condition can't happen yet:

- The newest bob-cli tag is `v0.6.0` (2026-11-22). Since then, all 23 Release workflow
  runs (scheduled, twice a day) have failed or been cancelled. More than 450 commits on
  master have not been released.
- The failure that comes back every run is in the `ci / test (macos-latest)` job. The 15
  `native::highlights_ref::create::meet_route::tests::*` lib tests panic at
  `src/native/highlights_ref/create/meet_route.rs`
  (`file_meeting(...).expect("file meeting")`) with
  `pandoc command not found; install pandoc or set BOB_PANDOC_COMMAND`. The train's CI
  runs with `full: true`, but `.github/workflows/ci.yml` installs the full-test tools
  (pandoc, texlive, ...) only on Linux. macOS never has pandoc, so the train can't pass.
  The same 15 tests fail on every non-full push CI run on Ubuntu (for example, master
  `33ba75da`, run 47576109622).
- Other train failures (a `group_records` unused-import clippy error) are already fixed
  on master by `0ed29232`, and lint passes on `33ba75da`.
- Bead `bob-cli-sy` ("meet_route lib tests fail on CI: pandoc command not found", READY,
  small, task type `ci`) already tracks this root cause. Nobody has worked it in 3 days.
  This plan implements it.

Nothing about the monitor needs to change. When a release tag contains `57511400`, the
monitor exits 0 and the `bob-cli-uk.10` successor rechecks its other gates itself: every
host reports `album_choice_descriptions_v1`, and the Apollo plugin deployment is clean.
Those gates are out of scope here. Other beads that wait on a release also unblock (for
example, `bob-cli-tm` and `bob-cli-tj`).

## Where the work happens

All code changes go in the **bob-cli** repository, not sase. Open it first with the
`/sase_repo` skill (`sase repo open bob-cli -r "<reason>"`). Read its `AGENTS.md` and
work only in the printed path. Follow bob-cli's own conventions. Its release policy is
`decisions:bob-cli-releases-ride-a-daily-train` in bob-cli's decisions web. Read it with
`sase memory read` from the opened checkout. Never edit `Cargo.toml` versions or
`CHANGELOG.md`, and don't change the release train's design.

Read the bead first: `sase bead read bob-cli-sy -r "<reason>"` (and `bob-cli-ul`, which
is related).

## Implementation

1. **Give `RouteFixture` fake renderers.** The fixture is in
   `src/native/highlights_ref/create/meet_route.rs`, `mod tests`. `file_meeting` and
   `file_or_replace_meeting` call `crate::native::meetings::render_meeting_pdf`, which
   runs pandoc (Markdown to TeX) and then xelatex (TeX to PDF). Then
   `pdf_target::stamp_pdf_to_scratch` loads the result in-process with `lopdf` and
   reports a page count. The tests assert `pages > 0`. Point the fixture's existing
   `TestEnvGuard::set` at:
   - `BOB_PANDOC_COMMAND`: a fake executable. It writes a trivial `.tex` file to the
     path after `-o` and exits 0. Follow the existing fakes in
     `src/native/meetings/profile.rs` (the `fake-pandoc` test near the
     `BOB_PANDOC_COMMAND` guard) and in `note_snapshot/profile.rs`.
   - `BOB_XELATEX_COMMAND`: a fake executable. It writes `note.log` and a **valid**
     one-page `note.pdf` in its working directory. `lopdf` must load and stamp it, so
     the `printf 'fake pdf'` stub in `meetings/profile.rs` is not enough. Build the
     minimal one-page PDF once in the fixture with `lopdf` (already a dependency), save
     it under the fixture's tempdir, and have the fake `cp` it to `note.pdf`. Don't
     check in a binary fixture.
   - Keep the fakes inside the fixture's tempdir. Use `TestEnvGuard` for every
     environment change so tests stay isolated under the lib test harness's parallelism.

2. **Check how far stubbing reaches.** Find any other external tool on the
   `file_meeting` / `replace` paths that is absent on a bare macOS or Ubuntu runner (for
   example, `pdftotext` or `mutool`, if a filing step calls them rather than only the
   self-skipping profile tests). Stub it the same way, or show that the path doesn't
   need it. All 15 meet_route tests must pass with no pandoc, xelatex, or poppler on
   `PATH`. Check this locally by running the module's tests with a `PATH` that hides
   those tools (or with the env overrides set to the fakes). Also run them with the real
   tools present, to confirm the fakes override what's installed.

3. **Keep the real-renderer coverage where it already lives.** End-to-end rendering
   against real pandoc and xelatex stays in the self-skipping `meetings/profile.rs`
   tests (`skip_if_missing_renderer`) and in the full Linux CI leg. Don't add new
   self-skips to meet_route. The point is that these 15 routing and filing tests run
   everywhere.

4. **Verify.** Run bob-cli's required local check (`just check`, or whatever its
   `AGENTS.md` prescribes). The known Pandoc 3.1.3 `commonmark_x+alerts` failures
   tracked by `bob-cli-ul` may remain on hosts with old pandoc. Confirm that none of
   them is a meet_route test anymore. Record that subset as fixed in a note on
   `bob-cli-ul`.

5. **Land and watch the exact SHA.** Commit through the normal host flow. Use a
   Conventional Commit subject such as
   `test(highlights): stub pandoc and xelatex in meet_route fixtures`, with no `!`,
   because no contract changes. After the push, use `/sase_monitor` to watch the pushed
   SHA's `CI` run to completion. bob-cli's instructions require watching the macOS leg
   to green. If it goes green, close `bob-cli-sy` with a resolution that cites the
   commit and the green run.
   - If a _different_ test fails on the macOS or Ubuntu leg, triage it:
     - Fix a deterministic failure if it is small and clearly in scope (CI-only
       environment gaps).
     - Otherwise, file it as a task bead through `/sase_new_task`: `ci` for a
       deterministic failure, `flake` if it passes on rerun of the unchanged SHA. One
       candidate is `tests/cli`
       `albums_sync::edited_track_is_preserved_and_deleting_it_allows_regeneration`,
       which failed once on macOS in release run 47546550965 with git reporting "nothing
       to commit". Check whether it reproduces before filing.
   - The release train needs _every_ leg green, so report plainly whatever still blocks
     it.

6. **Confirm the train can ship.**

   > [!decision] dispatch_release = no

   Dispatch the Release workflow with `dry_run: true`
   (`gh workflow run release.yml -R bobs-org/bob-cli -f dry_run=true`). Watch it with
   `/sase_monitor` to confirm that `plan` and every `ci` leg pass on the landed SHA. A
   dry run never pushes, tags, or publishes. Then stop. The next scheduled slot (cron
   `17 8` / `47 10` UTC) does the real release.

   > [!decision] dispatch_release

   After the dry run passes, dispatch the real train
   (`gh workflow run release.yml -R bobs-org/bob-cli`) with no `override_reason`.
   Nothing has released today, so the daily ceiling doesn't apply. Watch it with
   `/sase_monitor` until a new `vX.Y.Z` tag exists. Then confirm that
   `git tag --contains 57511400` lists it.

## Out of scope

- Don't touch, kill, or restart `bob-cli-uk.10--mon`, and don't edit bead
  `bob-cli-uk.10`. Its successor owns the backfill and host gates.
- Don't fix `bob-cli-ul` (old host pandoc rejecting the `alerts` extension) beyond the
  note in step 4. Don't change the full-test tool installation or the macOS CI matrix in
  `ci.yml`. Don't upgrade athena's bob or redeploy Apollo's plugins.
- Don't change sase itself.

## Acceptance

- All 15 `meet_route` tests pass on a machine without pandoc, xelatex, or poppler.
- The exact-SHA `CI` run for the landed commit is green on lint, package, Ubuntu, and
  macOS. Any remaining non-meet_route failure is fixed or filed as a bead and named in
  the final report.
- `bob-cli-sy` is closed with evidence.
- A Release dry run passes on the landed SHA. Under `dispatch_release = yes`, a new tag
  contains `57511400`.
