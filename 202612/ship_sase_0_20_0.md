---
tier: epic
title: Repair master CI, settle the CI REPAIRS gate, and get sase 0.20.0 onto PyPI
goal: 'Master Gate is green on a commit holding the CI repairs, the CI REPAIRS gate
  is answered with that evidence, the existing release phases publish sase 0.20.0
  to PyPI with Bryan''s separate merge approval, and sase-23j closes only on that
  public proof.

  '
decisions:
  quiet_window:
    ask: How should landings be kept off sase master while PR 327 is rehearsed and
      merged?
    choices:
      hold_all: Pause pending and new sase work on athena, including yours, except
        the release clan
      splits_only: Pause only sase scheduler agents on athena and risk restarting
        the 90-minute rehearsal
      natural_gap: Leave launches alone and retry if master moves during the rehearsal
    default: hold_all
    why: It covers the most landings, expires on its own and changes no config
    answer: natural_gap
  live_ticks:
    ask: Should the publish phase dispatch live steward ticks after you approve the
      merge?
    default: true
    why: The tag and release can each wait hours for a scheduled tick
    answer: true
phases:
- id: green-master
  title: Land the CI repairs and prove them locally
  depends_on: []
  size: medium
  description: 'green-master: take finalizer execution off the TUI startup path, fix
    the Python 3.12 worker crash and the config-token test race, recheck the two Statistics
    goldens, and land it as one release-visible fix commit.'
- id: answer-repairs-gate
  title: Prove the landed commit and answer the CI REPAIRS gate
  depends_on:
  - green-master
  size: small
  expect_commit: false
  description: 'answer-repairs-gate: require a green Master Gate, start Full CI, close
    sase-23d and sase-1vf, hand the window rules to the release phases, and answer
    recheck. No commit is expected because it only verifies CI and updates beads and
    one gate.'
- id: carry-release
  title: Keep the window quiet and confirm the publication
  depends_on:
  - answer-repairs-gate
  size: medium
  expect_commit: false
  description: 'carry-release: coordinate the chosen pause across qualification and
    publication, undo it and record independent PyPI proof on sase-23j. No commit
    is expected because this phase only coordinates and verifies.'
- id: core-timing-test
  title: Make the sase-core revalidate timing test robust
  depends_on:
  - carry-release
  size: small
  description: 'core-timing-test: compare best-of-several warm and cold samples in
    the sase-1vv test after 0.20.0 is public, keeping every existing assertion.'
proposed_by: bbugyi200.athena.sase-23j--review
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-23j
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 20:28:10
status: wip
bead_id: sase-23j.1
---

- **PROMPT:** [prompts/202612/ship_sase_0_20_0.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/ship_sase_0_20_0.md)
- **BEAD:** [sase-23j.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-23j/sase-23j.1.md)

# Ship sase 0.20.0 and settle the CI REPAIRS gate

This epic delivers task bead `sase-23j`. Read
`research:202612/ship_sase_0_20_0_ci_repairs.md` for the investigation.

Keep the existing release path in `plan:202612/qualify_and_ship_sase_0_19_1.md`. Per
Bryan's note 2 on `sase-1zz.6.4`, use 0.20.0 throughout. `sase-1zz.6.4.2` (qualify) owns
the core cut, PR 327 refresh and rehearsal. `sase-1zz.6.4.3` (publish) owns the human
merge gate and PyPI proof. Only the [release window](#release-window) below amends their
instructions.

## What changed since the report

Checked through 00:30 UTC on 2026-12-23.

- [Master Gate 51204925892](https://github.com/sase-org/sase/actions/runs/51204925892)
  failed only on shard 7 at `448bf2ebc8`, a tests-only split. TUI startup measured
  11,904,411 bytes against a strict 11,896,376 cap.
- `007e664bcf` refreshed **both** Statistics images. The two targeted files passed on
  that master tip with all 10 images unchanged. No image work remains.
- [Core PR 363](https://github.com/sase-org/sase-core/pull/363) is open at `020798e1`.
  [All four CI jobs](https://github.com/sase-org/sase-core/actions/runs/51196760149)
  passed, including macOS. Core master CI is green at `c93dba56`. PyPI's latest
  `sase-core-rs` is 0.46.14. The steward reports `core_lag` for pin `15db61c1de`.
- [PR 327](https://github.com/sase-org/sase/pull/327) is open at `c62fcfa604`, 11
  commits behind, with core 0.44.2 and red `release-core-floor-smoke`. Neither core
  0.47.0 nor sase 0.20.0 is on PyPI. CI REPAIRS is pending, publish waits for qualify,
  and no independent repair owner surfaced on athena or apollo.

## Rules for every phase

- Fetch origin and recheck dependencies, agents and related beads before acting. For
  overlap, coordinate by note on the other bead and verify what lands. Never duplicate
  work or count a cancelled or failed prerequisite as success.
- For sase edits run `just fix`, then `sase tool run check`. Never run `just check-full`
  (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`). Read
  `lint_and_test.md` and `sase_beads.md` via `/sase_memory_read` before edits.
- Leave commits to the host. Use `/sase_monitor` with zero weight and deadlines for
  waits. Stage gates or monitors, then finish via `/sase_final`
  (`decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion`,
  `decisions:gates-never-block`, `decisions:single-turn-agents`).
- Keep Master Gate and Full CI distinct (`decisions:ci-two-speed-split`). Allow at most
  one failed-jobs rerun per run including automated attempts, only for confirmed
  intermittent failures. Record persistent blockers with SHA, error, owner and URL.
- Open sase-core via `/sase_repo`. Keep policy in the Rust steward
  (`decisions:rust-core-required`). Never dispatch `release.yml` directly in `release`
  or `resume` mode, change `RELEASE_STEWARD_MERGE_ENABLED`, edit metadata by hand, or
  merge PR 327 without Bryan's approval of its exact head. Keep PR 319 unmerged until
  `release.yml` runs for `v0.20.0`. Report only 0.20.0.

## green-master

Land all of this as one commit in `sase`. Its subject must be a `fix(...)` type, for
example `fix(ace): keep finalizer execution off the TUI startup path`. A `test` or
`refactor` subject would stay out of the changelog and could leave PR 327 stale. Read
`ace.md`, `tui.md` and `tui_perf.md` first.

**Startup budget (the only failure keeping Master Gate red).**

1. Make `src/sase/finalizers/__init__.py` lazy with the existing helpers in
   `src/sase/_lazy_exports.py`. `src/sase/llm_provider/__init__.py` shows the pattern,
   including `TYPE_CHECKING` imports. Keep every public name and `__all__`. Keep
   `sase.finalizers.run_finalizers` patchable. Tests patch it in 20 places and
   `llm_provider/_invoke.py` and `_invoke_errors.py` import it from the package. Add a
   case to `tests/test_lazy_facades.py` for deferred controller and plan imports and
   cached access to `run_finalizers`.
2. In `src/sase/ace/tui/opened_workspaces.py`, import `OBSERVED_REPOS_FILENAME` and
   `observed_repo_records` where they are used, and keep `ObservedRepoRecord` under
   `TYPE_CHECKING`. The report found this alone still 2,333 bytes over.
3. In `tests/ace/tui/test_app_import_budget.py`, add `sase.finalizers.controller` to
   `_DEFERRED_MODULES`. Lower `_FOOTPRINT_BASELINE_BYTES` to the size measured on the
   final tree (the report measured 11,362,321), update both literal cap assertions and
   explain the drop in the calibration comment. Keep the 4,096-byte allowance and the
   strict comparison. Never raise the cap.

**Python 3.12 crash.** In `tests/agents_sync/test_rendering.py`,
`test_relative_page_url_normalized_paths_match_posixpath_without_abspath` patches
`posixpath.abspath` for the whole process. Replace only `rendering_markdown.posixpath`
with an object that raises on any attribute access. Compute the expected values first,
as now.

**Config-token race (`sase-1vf`).** In `tests/test_config_cache_token.py`, make
`test_getter_never_starts_thread_after_warmup` block its refresher thread on an event
the test controls after initial computation. Keep the five identity checks and
thread-start assertions. Release the refresher before `_wait_for_config_token` and in
`finally`, as in the neighbouring tests.

**Statistics (`sase-23d`).** Confirm `007e664bcf` is present. Use only
`just fix-tui-screenshots --check -- <file>` on
`test_ace_png_snapshots_config_center_statistics_overview.py` and
`test_ace_png_snapshots_statistics_view_picker.py` under `tests/ace/tui/visual/`. Record
any new drift separately.

**Prove it.** Run the changed tests, `tests/ace/tui/test_opened_workspaces_loader.py`,
`tests/test_llm_provider_invoke.py`, `tests/test_finalizers_foundation.py` and
`tests/test_final_prepare.py`. Run the rendering file under Python 3.12 with coverage
and xdist before and after. If the worker crash doesn't recur locally, use the
[original traceback](https://github.com/sase-org/sase/actions/runs/51174790459/job/158066825077)
and exercise `realpath` during the patch to verify isolation. Require a clean fixed run.
Repeat the config-token test at least 200 times. Record results, measured bytes and
standard checks on the phase bead.

## answer-repairs-gate

1. Find the host commit on `origin/master`. Require every Master Gate job green on that
   SHA or a descendant containing all fixes. On a persistent failure leave the gate
   pending and record the blocker on `sase-23j`.
2. Start one Full CI on the repaired tip per “Waiting for one commit” in
   `docs/contribute/release-train.md`, or reuse a covering run. Check its actual SHA.
   Qualify waits for blocking results. If one is already red, leave the gate pending.
3. Close `sase-23d` with `007e664bcf` and the clean targeted check, and `sase-1vf` with
   the repair SHA, repeat count and green run. Note the timing fix's deferral on
   `sase-1vv`. Append evidence if another owner already closed a bead.
4. Note this plan's ref, both approved choices and each role's instructions on
   `sase-1zz.6.4.2`, `sase-1zz.6.4.3` and `sase-1zz.6.4`. Publish already waits with its
   old prompt. Spell out the hold handover, merge guard and tick rules in its note.
5. Bryan authorised the **CI REPAIRS** answer only. Recheck the gate is pending, then
   select **`recheck`** to resume qualify. It still owns the core cut.

   ```bash
   sase gate answer -k custom -i custom-07231080-fcce-436c-b323-d36e6bc6b99e \
     -o recheck -f "<text>"
   ```

   The text gives the repair SHA and what it fixes, the green Master Gate URL, the Full
   CI URL and its state, and `007e664bcf` for the goldens. It says the target is 0.20.0
   only, points to the note from step 4, and asks for new blockers as notes on
   `sase-23j` instead of another repair gate. It grants no merge authority. Leave
   literal hash, percent and at signs out, because the text reaches another prompt.

6. Verify settlement with `sase gate show` and the follow-up with `sase agent list -j`.
   If already answered or cancelled, note the evidence and check for a live owner.
   Report a missing successor as blocked. Never open a duplicate gate or release path.

## Release window

### Before opening it (qualify phase)

- **Core first.** Require green PR and core master CI before a cut. If the pin still
  needs a cut and none is underway, use the one approved dispatch
  `gh workflow run release-plz.yml -R sase-org/sase-core -f dry_run=false`. Require a
  containing tag and complete unyanked PyPI files as in the approved plan. Expect
  0.47.0. `tools/ratchet_core_pin` selects the newest complete core containing
  `sase-core-revision.txt`. The Rust steward requires that exact version. If a later cut
  overtakes us, verify and use the new pick throughout.
- Avoid a second cut during rehearsal. Wait out pending publication and check for an
  open release PR. If one could still merge on today's 07:41 UTC schedule, wait for the
  actual run to finish. It can start hours late.
- **Full CI** must pass lint and Python 3.12, 3.13 and 3.14 on a commit containing the
  repairs. In `.github/release-qualification.json`, the other blocking check,
  `release-exercise`, runs in `release.yml` during rehearsal and again at the tag.
  Record advisory jobs including `visual-test` separately.
- **Timing.** The steward allows one non-abandoned merge per UTC day from 09:00 UTC. Fit
  refresh through merge in one day. The first successful release-please update after
  midnight changes the changelog date in PR 327's body and rewrites its head even on
  unchanged master. Open by 18:00 UTC or wait for the next day.

### Keeping master quiet

Every new master commit makes the PR stale and invalidates the 90-minute rehearsal.
Holds only affect admission on athena. Running work, other hosts and direct pushes can
still land. Reads fail open (`decisions:hold-pull-fail-open`). No config changes. The
selectors and clan exemption were checked against code, without a live hold.

> [!decision] quiet_window = hold_all Once ready, qualify signals `carry-release` by
> bead note. Wait for its confirmed `chop` hold and running monitor **before** arming
> the project hold below. This keeps automatic splits and docs refreshes waiting across
> the handover.
>
> Qualify runs `sase agent hold create -f -p -s project -T 12h`. Publish does the same
> first on takeover. This covers pending and future sase launches, including Bryan's,
> and future undispatched procs. Verify the armer and both release agents share clan
> `sase-1zz.6.4`, which exempts them. Other work can slip through between holds. The
> broad hold can queue a new `carry-release` turn, so never wait for that turn while
> holding it.

> [!decision] quiet_window = splits_only Signal `carry-release` when ready and confirm
> its `chop` hold. Skip the project holds.

> [!decision] quiet_window = natural_gap Arm no holds. Wait for a gap with no pending
> sase landings.

On each turn and before handover, verify the selected holds, keys and expiry with
`sase agent hold list -j`. Re-arm on each new turn while needed. A hold can disappear
when its owner's session ends or its successor queues for a runner slot. If the
scheduler hold needs replacing, release the broad hold first so `carry-release` can run.
After any gap and at takeover repeat the drain and freshness checks.

Drain running writers for up to two hours. Check athena and apollo, including other
projects with sase checkouts. Fetch again and require green Master Gate at the exact
tip.

Release **all keys from this window** with `sase agent hold release -k <key>` when
`release.yml` runs at the verified `v0.20.0` tag, or on rejection, abort, timeout or a
wait for another day. Confirm cleanup. Do not leave a hold in place to wait for a commit
or a repair.

### Refresh and rehearse (qualify phase)

1. Reuse a current PR or in-flight refresh. Otherwise dispatch `publish.yml` once.
   Require successful metadata sync, tip ancestry, version 0.20.0, generated
   announcement and the chosen core in both `pyproject.toml` and `uv.lock`. Require the
   branch pin check and all three PR checks in the approved plan to pass.
2. Release-please skips a push when the generated PR body is unchanged (“remained the
   same”). Ordinary `refactor`, `test`, `ci` and `chore` commits are hidden. If still
   stale, release holds and retry after a visible commit or the next UTC date.
3. Rehearse that exact head per the existing plan, inspecting every failed job. Record
   master SHA, PR head, core pick and run URLs on both phase beads.
4. Recheck all three identities after rehearsal and again at takeover. If any changed,
   repeat prerequisites, refresh and rehearsal once. On further drift release holds,
   record the blocker on `sase-23j` and stop. Never promote an older rehearsal.

### Merge and start the train (publish phase)

1. After takeover checks require the read-only steward's `primary.kind == releasable`
   for PR 327 and the rehearsed SHA. Verify version 0.20.0 separately. Raise the
   existing human gate for **Bryan's approval of this exact head**. Expire it before UTC
   rollover, any hold expiry or the 36-hour deadline. Respect rejection.
2. In the approval command recheck master, PR head, core pick and UTC window.
   Immediately before executing the steward's exact
   `gh pr merge 327 --merge --match-head-commit <head>` with `GH_REPO=sase-org/sase`,
   require `gh api repos/sase-org/sase/compare/<head>...master --jq .status` to return
   `identical` or `behind`. The head guard alone misses master movement. Fail closed on
   drift or unreadable state. Requalify and ask again at most once.
3. Verify the real merge SHA and parents against the approved head and tested master. On
   mismatch stop and alert Bryan. Keep master quiet until the tag points to the merge
   and its train starts. A red Master Gate or core lag can block tagging. Then release
   holds and complete the approved public proof.

For **either** choice, if the steward proposes `abandon_candidate`, **stop and ask
Bryan**. Never advance a version it would burn. Scheduled ticks remain independent.

> [!decision] live_ticks Only after the verified merge, publish may run
> `gh workflow run release-steward.yml -R sase-org/sase --ref master -f live=true`.
> Normally one tick requests the tag and draft via `publish.yml`, another starts
> `release.yml`. Dispatch at most four, one at a time, stopping when the train starts.
>
> Before each dispatch require no steward, publish or release run in flight and a fresh
> `.venv/bin/python tools/release_watch --once --json` with
> `train_action.disposition == proposed`. Allow only `train_action.action.kind`
> `dispatch_publish_metadata` for the merged PR, `dispatch_release` for its tag and SHA,
> or `rerun_failed_jobs` for a matching confirmed flake within the one-rerun limit. Wait
> on suppressed or absent actions. The workflow decides again when it runs and can also
> update issues. Check its actual result before proceeding.

> [!decision] live_ticks = no Follow scheduled ticks only. Renew holds as needed within
> the monitoring deadline.

## carry-release

1. Watch both release beads and PR 327. For either pause, on qualify's ready signal run
   `sase agent hold create -t chop -s project -T 12h`, verify the key and expiry, and
   note them and the 36-hour deadline on both beads. The `chop` tribe includes automatic
   `toobig` splits and docs refreshes. Use one monitor across handover until train
   start, abort or a deadline before expiry. Coordinate renewal before a fresh window.
   Never dispatch or merge for the release agents.
2. Confirm cleanup at train start or abort. If still unmerged after 36 hours from phase
   start, end the window and record the blocker. Leave stalled work open.
3. After publish succeeds, independently require HTTP 200 at
   `https://pypi.org/pypi/sase/0.20.0/json` with exactly one wheel and one sdist, both
   unyanked, matching `candidate-manifest.json` by name, size and SHA-256. Read the
   three evidence artifacts via `sase artifact read` and confirm provenance and a clean
   public install. Record the refs, PyPI and GitHub release URLs, approved head, merge
   SHA, rehearsal and publication runs and hold cleanup on `sase-23j`.

## core-timing-test

Run last. A core commit now could refresh green PR 363 and restart CI. After 0.47.0,
another cut could change the required pin mid-rehearsal. If `sase-1vv` blocks the cut,
count `release_plz_merge.py`'s automatic retry toward the one allowed rerun. If it
persists, stop and replan the dependency on `sase-23j`.

Only after `carry-release` confirms public 0.20.0, fix
`identical_revalidate_is_cheaper_than_cold_decode` in sase-core
(`crates/sase_core/src/agent_scan/index/tests/query_cache.rs`). Load can invert a single
pair. Time several pairs, each with a fresh index path built outside the timed section.
Assert 40 decodes cold then zero warm for **each** pair, and require the best warm time
to beat the best cold time. Repeat under load via
`just test -p sase_core identical_revalidate_is_cheaper_than_cold_decode`, then
`just fmt` and `sase tool run check` in sase-core.

## Out of scope

- **`sase-1zf`**, the most frequent Master Gate flake. Its cause is unknown and it is
  sized `large`, so it could delay the release without a clear end. The one-rerun rule
  covers it. Add a +1 if it fails again.
- Older release beads (`sase-126`, `sase-10w`, `sase-1jz`, `sase-1i5.9.1.2.1`) and
  permanent changes to the release train or the `toobig` routine.

## Landing

The epic's land agent owns these steps. Keep `sase-23j` open until PyPI proves the
release.

1. Recheck `https://pypi.org/pypi/sase/0.20.0/json` for HTTP 200, version 0.20.0 and the
   two unyanked files matching the sealed manifest. Verify the gate outcome, approved
   head, merge, publication run, provenance and clean install evidence. Leave both epic
   and task open if proof or any phase is incomplete.
2. Confirm `sase-23d` and `sase-1vf` closed with evidence and no hold left from this
   work. Close `sase-1vv` with the core commit and green CI URL, or append that evidence
   if already closed.
3. Record the task return **before closing the epic**, filling in the actual evidence.

   ```bash
   sase bead return sase-23j -o done \
     -s 'Repaired master CI, settled the CI REPAIRS gate, and published sase 0.20.0 to PyPI' \
     -v 'Check the wheel and sdist at https://pypi.org/pypi/sase/0.20.0/json against candidate-manifest.json' \
     -e https://pypi.org/pypi/sase/0.20.0/json \
     -e https://github.com/sase-org/sase/releases/tag/v0.20.0 \
     -e "$release_run_url" -e "$repair_sha" -e "$pypi_evidence_ref"
   ```

4. Close the epic, then run `sase bead close sase-23j --note "<what was verified>"`.
   Name the public files and digests, the head Bryan approved, resulting merge SHA,
   clean install result and CI REPAIRS answer.
