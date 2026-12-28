---
tier: epic
title: Ship sase 0.20.0 from a frozen commit, then script the release train
goal:
  sase 0.20.0 (or 0.20.1 if 0.20.0 burns) is on PyPI with proof attached to sase-264,
  and `tools/release_cut` can repeat the same frozen-commit release.
decisions:
  pypi_publisher:
    ask: Have you already checked that PyPI accepts sase uploads from release.yml?
    choices:
      not_yet: The first gate asks you to check before anything is frozen
      confirmed: You checked it, so the first gate leaves that step out
    default: not_yet
    why:
      Only you can see the setting, and all 31 published versions came from publish.yml
    answer: not_yet
  newest_commits:
    ask: May 0.20.0 leave out the newest commits on master?
    choices:
      leave_out:
        Freeze today's release PR head plus the repair if no newer head qualifies
      wait: Wait until a release PR head that contains the repair has a published core
    default: leave_out
    why:
      Master needs a sase-core that is not on PyPI yet, and waiting is how releases
      stalled
    answer: leave_out
  weekly_cadence:
    ask: Is one sase release a week enough for now?
    choices:
      weekly: The runbook says weekly until PyPI grants more sase-core storage
      daily: The runbook keeps the daily target and uses up core storage faster
    default: weekly
    why: Each release pins a core version that can never be deleted, and space is short
    answer: weekly
  close_old_phase:
    ask: Should this release's evidence close sase-1n6.11.4 ("First steward release")?
    choices:
      close: Closed with a note that a person, not the steward, shipped it
      keep: Stays open with the evidence added as a note
    default: close
    why: It has waited since November for a first real release
    answer: close
  frozen_commit_record:
    ask: Add a decision record saying that sase releases ship a frozen commit?
    memory:
      - decisions:frozen-commit-releases
    default: false
    answer: true
phases:
  - id: confirm-repair
    title: Make the PyPI confirm jobs able to pass
    depends_on: []
    size: medium
    description:
      "confirm-repair: in one commit, fix the crashing install check, the family check,
      the skipped-job conditions, and the late isolation variables in release.yml, with
      tests that run the check."
  - id: rehearse
    title: Freeze the 0.20.0 candidate and rehearse it
    depends_on:
      - confirm-repair
    size: medium
    expect_commit: false
    description:
      "rehearse: pick the commit, gate the steward pause and branch push, then rehearse
      until qualify and exercise are green. No commit: the approved gate pushes the
      branch and the rest is CI."
  - id: publish
    title: Tag, publish, and prove 0.20.0
    depends_on:
      - rehearse
    size: medium
    expect_commit: false
    description:
      "publish: gate the tag and publish, watch release.yml through confirm, attach the
      PyPI proof to sase-264, and gate the steward restart. No commit: it only runs and
      verifies the release."
  - id: version-back
    title: Copy the version bump to master
    depends_on:
      - publish
    size: small
    description:
      "version-back: apply the six version files to master and set last-release-sha to
      the frozen base, so the next release notes start in the right place."
  - id: release-cut
    title: Script the frozen-commit release
    depends_on:
      - version-back
    size: medium
    description:
      "release-cut: add tools/release_cut (plan, freeze, tag, copy-back, proof), prove
      it by replaying 0.20.0 in a scratch clone, and rewrite the release train docs
      around it."
proposed_by: bbugyi200.athena.sase-264.plan
proposed_with: claude/opus
parent_bead: sase-264
decided_by: reviewer
decided_via: tui
create_time: 2026-12-27 19:04:13
status: wip
---

- **PROMPT:**
  [prompts/202612/release_train_frozen_commit.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/release_train_frozen_commit.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                         | Why                                                                                                                |
| ------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| derives-from | [research:202612/sase_release_train_frozen_commit/sase_release_train_frozen_commit__final.md][1] | Recommends freezing one commit, repairing the confirm step first, and scripting only after one release has shipped |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/sase_release_train_frozen_commit/sase_release_train_frozen_commit__final.md

<!-- sase:links:end -->

# Plan: Ship sase 0.20.0 from a frozen commit, then script the release train

## Context

This plan implements the report
`research:202612/sase_release_train_frozen_commit/sase_release_train_frozen_commit__final.md`
for bead `sase-264`. Phase agents should read it with `sase artifact read`.

The train was built in October (`sase-1n6`) and has never published. PyPI is still on
0.18.1. The train ships `master`, and `master` moves faster than a release can be
tested. So we freeze one commit, test exactly that, and publish exactly that.

```text
repair ─▶ freeze ─▶ rehearse ─▶ [Bryan approves] ─▶ tag + publish + confirm ─▶ proof
                       │ red: no tag, nothing used up            │
                       └─▶ fix master, freeze again              └─▶ copy version to master
```

`master` stays open the whole time.

### What I checked

| Claim in the report                         | Result                                                                                                                                        |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| The install check crashes                   | Confirmed. `confirm-install` calls `.get()` on `packages`, which is a list                                                                    |
| The family check always fails               | Confirmed. `confirm` installs only `sase`, but `check_family_install` also requires three plugins                                             |
| A red screenshot test can skip confirmation | The conditions have the flaw. `visual-test` was red in all three December rehearsals, so expect it                                            |
| The rest of the train works                 | The [Dec 18 rehearsal](https://github.com/sase-org/sase/actions/runs/50231485257) passed `qualify`, `exercise`, and the verify-only `publish` |
| The steward may act on a new tag            | Confirmed. While PR 327 is open, any new `v*` tag with a draft release looks fresh to it                                                      |
| `11db3e2829` has a published core           | Confirmed. Its core pin is inside `v0.47.4`. Master's pin is not in any release yet                                                           |
| A frozen candidate can wait                 | Confirmed. Core cleanup is run by a person and protects the newest 30 versions and every tag's pin                                            |

**One addition.** A failed test after tagging does not use up the version number.
`rebuild: true` makes a new candidate at the same tag, and old evidence cannot leak into
it because the candidate ID includes the build run. A version burns only if
`release.yml` itself is broken at that tag, or if PyPI holds files that do not match.

### Changes to your request

1. "Implement the train" becomes "ship once, then script it".
2. The confirm repair is in scope, because a tag keeps its own copy of the workflow.
3. 0.20.0 leaves out the newest commits.
4. If 0.20.0 burns, 0.20.1 on PyPI counts as done.
5. You approve a publish, not a merge. **PR 327 is never merged.**
6. PR-only mode and the nightly agent are out of scope. See Follow-ups.

## Rules for every phase

- **Branches, tags, releases, and repository settings change only through a `/sase_gate`
  that Bryan approves** (`decisions:host-owned-completion`). Never enable `auto`.
- Agents may start or rerun a **rehearsal** themselves, because it cannot publish.
- Waits on GitHub or PyPI use `/sase_monitor` with `-w 0`.
- Never move a tag, never merge PR 327, and never set `RELEASE_STEWARD_MERGE_ENABLED`.
- Record the frozen SHA, its base, run URLs, and gate outcomes as notes on the phase
  bead. Later phases read them there.

## Phase: confirm-repair

Everything goes in **one commit**, because the next phase may cherry-pick it. Touch only
`.github/workflows/release.yml` and its tests.

1. **Install check.** In `confirm-install`, build a name-to-`distribution_version` map
   from the `packages` list and compare `sase-core-rs` with the manifest.
   `read_installed_versions` in `tools/check_family_install` already reads that shape.
2. **Isolation.** Export `HOME`, `SASE_HOME`, the `XDG_*` folders, `UV_TOOL_DIR`,
   `UV_TOOL_BIN_DIR`, and `UV_NO_CACHE` inside the install step itself. Keep writing
   them to `GITHUB_ENV` for later steps.
3. **Family check.** In `confirm`, install `sase==<version>` with `sase-github`,
   `sase-telegram`, and `sase-research-artifacts`.
4. **Job conditions.** Make each job depend only on the jobs right before it:
   - `confirm-install`: `!cancelled()`, mode is `release` or `resume`, and
     `needs.publish.result == 'success'`
   - `confirm`: the same, plus `needs.confirm-install.result == 'success'`

**Tests** (`tests/test_github_actions_release.py`):

- Extract the embedded check from the workflow and **run** it with a fake `sase` that
  prints a recorded `sase version -j` payload. Cover a matching core, a wrong core, and
  a missing core.
- Assert that the plugins `confirm` installs equal `LOAD_PROOF_PLUGINS`.
- Assert both new conditions, and that neither job can run in `rehearse`.

**Live proof.** Run the repaired install check and family check against public
`sase==0.18.1` in a throwaway home. Put the output on the phase bead.

**Done when** both checks pass on the public install and `sase tool run check` passes.

## Phase: rehearse

### 1. Pick the commit

Fetch first, then take the first option that fits:

1. **The current PR 327 head**, if it contains the repair and
   `tools/release_candidate containment` passes for its core pin.
2. **`11db3e2829` plus the repair**, cherry-picked in a scratch clone. Run
   `tests/test_github_actions_release.py` there before asking for anything.

> [!decision] newest_commits = wait Skip option 2. Monitor PR 327 until option 1 fits.

The **frozen base** is `git merge-base <frozen commit> origin/master`. For option 2 that
is `314a642d83d7a2948a15c458220be87be8a093cd`.

### 2. Gate: freeze 0.20.0

The approved command:

1. disables the `release-steward.yml` workflow. It only watches today, but it could
   start its own release when the tag appears;
2. builds the frozen commit in a temporary clone and pushes it as `release/v0.20.0`;
3. returns the full SHA.

> [!decision] pypi_publisher = not_yet The gate also asks Bryan to check PyPI → `sase` →
> Publishing for owner `sase-org`, repository `sase`, workflow `release.yml`,
> environment `pypi`.

### 3. Rehearse

Run `release.yml` with `mode=rehearse` on `release/v0.20.0`. Recent runs took 86 to 119
minutes. **Judge the `qualify` and `exercise` jobs, not the overall color**, because the
advisory screenshot test turns the run red.

| Result                                      | Next step                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------ |
| Both green                                  | Record the run and SHA. Done                                                         |
| Only tests failed, first attempt            | `gh run rerun --failed`, once                                                        |
| Failed again, and the test is a known flake | Start a new rehearsal on the same commit                                             |
| A real bug                                  | Fix it on `master` through a normal commit, then freeze again as `release/v0.20.0-2` |

Only about a third of Full CI runs since Dec 18 passed every blocking check, so expect a
retry.

**Done when** `qualify` and `exercise` are green for the exact frozen SHA.

## Phase: publish

### 1. Gate: publish 0.20.0

Show Bryan the frozen SHA, the green rehearsal, the core version, and the number of
commits left out. The approved command first refuses unless the branch still points at
that SHA, the steward is disabled with no run in progress, and neither the tag nor the
PyPI version exists. It then:

1. pushes tag `v0.20.0` at the frozen SHA. A draft release does not create a tag;
2. creates the **draft** release with `--verify-tag`. The text comes from the changelog
   and says that the notes are incomplete: about 990 commits landed since 0.19.0 and
   release-please reads only 500;
3. runs `release.yml` with `mode=release` on the tag.

**The gate text must say that approval also covers retries at this tag**, so a flaky
test does not need a second approval.

### 2. Watch it

| Result                                                    | Next step                                                                                          |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Green through `confirm`                                   | Collect the proof                                                                                  |
| Tests failed, nothing uploaded                            | Rerun failed jobs once, then `mode=release` with `rebuild: true`                                   |
| PyPI refused the upload                                   | Ask Bryan to correct the publisher setting, then `mode=resume`                                     |
| Uploaded, but `confirm` failed                            | `mode=resume`. If the workflow itself is at fault, collect the proof by hand and gate the un-draft |
| `release.yml` broken before upload, or `PUBLISH_CONFLICT` | 0.20.0 is burned. Keep the tag and tell Bryan                                                      |

**If 0.20.0 burns:** land the workflow fix and the `version-back` steps for 0.20.0, then
repeat `rehearse` and `publish` for 0.20.1 from this phase, with new gates.

### 3. Collect the proof

Write one file, `sase-0.20.0-pypi-proof.md`, with the commands and their raw output.
Attach it with `sase bead attach sase-264`.

1. PyPI's JSON lists one wheel and one source archive, neither yanked.
2. Both SHA-256 values match `candidate-manifest.json` on the GitHub release.
3. PyPI's provenance for both files names `release.yml`.
4. The release run is green through `confirm`, including the Linux and macOS installs.
5. Outside any checkout, this reports 0.20.0:
   `uv tool run --refresh --from sase==0.20.0 sase version -j`.

A rehearsal, a tag, or a draft release is **not** proof.

### 4. Gate: turn the steward back on

First run `tools/release_watch --once` and confirm that it reads v0.20.0 as released and
proposes no action. If it does not, leave the steward off and put the reason in the
gate. The gate offers two options, both selected:

- enable `release-steward.yml`
- add a tag ruleset that blocks moving or deleting `v*` tags. Creating tags stays
  allowed

**Done when** the proof is attached and the last gate is settled.

## Phase: version-back

One ordinary commit on `master`. **Copy the version bump, do not merge it.** Merging
drops every commit made before the bump from the next release notes.

1. Apply the frozen commit's changes to these six files with a three-way apply:
   `.release-please-manifest.json`, `CHANGELOG.md`, `pyproject.toml`,
   `src/sase/__init__.py`, `uv.lock`, and
   `docs/overrides/generated/release_announce.html`.
2. Keep anything `master` changed in `pyproject.toml` since the freeze. Then rerun
   `uv lock` and `tools/render_applicability` instead of resolving those files by hand.
3. Set `last-release-sha` in `release-please-config.json` to the frozen base.

After it lands, wait for the next `publish.yml` run (every three hours). PR 327 should
then propose the version after 0.20.0, with notes that start right after the frozen
base.

**Done when** `sase tool run check` passes. The land agent checks PR 327.

## Phase: release-cut

### The tool

`tools/release_cut` is a Python script that reuses `tools/_release_core.py` and
`tools/release_candidate`. **Every command only prints its plan unless `--execute` is
given**, and `--execute` belongs inside a gate.

| Command     | What it does                                                                      |
| ----------- | --------------------------------------------------------------------------------- |
| `plan`      | Picks the candidate by the rule above. Shows its base, core, and commits left out |
| `freeze`    | Pushes `release/vX.Y.Z`                                                           |
| `tag`       | Pushes the tag, creates the draft release, and starts `mode=release`              |
| `copy-back` | Applies the six files and `last-release-sha` to the working tree. Never commits   |
| `proof`     | Writes the evidence file                                                          |

It refuses to continue when:

- more than 500 commits are unreleased, because the notes would be incomplete
- the core pin is not in a published core
- `tag` finds no green rehearsal for that exact SHA
- `tag` finds the steward enabled or running
- the tag or PyPI version already exists

Fold in whatever the first release taught us. Read the notes on the earlier phase beads
first.

**Tests** use small local bare repositories and recorded API payloads. They need no
network and no full git history. Cover every refusal above.

**Live proof.** Replay 0.20.0 once in a scratch clone: `copy-back` on the commit before
`version-back` must produce the same seven files that `version-back` landed. Put the
result on the phase bead.

### The docs

Update `docs/contribute/release-train.md` (read `docs_writing.md` first) and the header
of `release.yml`:

- describe the frozen-commit flow, and rehearsing on `release/vX.Y.Z` instead of
  `master`
- say that the release PR is a source of version files and is never merged
- say that `last-release-sha` must move with every release
- describe the steward as a watcher until two releases have shipped
- add the retry table, including `rebuild: true`

> [!decision] weekly_cadence = weekly State a weekly cadence, and why. Leave the
> steward's daily rule in `sase-core` alone, because its merge switch is off.

> [!decision] frozen_commit_record Use `/sase_memory_write` to add one strand,
> `frozen-commit-releases`, to the `decisions` web: sase releases ship a frozen commit,
> and the version bump is copied back.

**Done when** the replay matches, `sase tool run check` passes, and `release_cut plan`
prints a sensible candidate for the next version.

## Landing

The land agent:

1. Checks PyPI itself, and that the proof is attached to `sase-264`.
2. Checks that the steward is enabled, or that a note says why not.
3. Checks PR 327: next version, and notes that start after the frozen base.
4. Handles `sase-1n6.11.4` as `close_old_phase` says. Its note must say that the steward
   did not ship this release, and whether a decision record was written. Look at what
   depends on that bead first, since closing it may start another land agent. Add the
   evidence as a note to `sase-1q2.9.4` and `sase-1oe.4`, but do not close them.
5. Files one follow-up task with `/sase_new_task` for the second release (below).
6. **Before closing this epic**, records the return on `sase-264`:

   ```bash
   sase bead return sase-264 -o done \
     -s "sase 0.20.0 is on PyPI, shipped from a frozen commit; tools/release_cut repeats it" \
     -v "Open the PyPI link, then run: uv tool run --refresh --from sase==0.20.0 sase version -j. The proof file is attached to sase-264." \
     -e https://pypi.org/project/sase/0.20.0/ \
     -e research:202612/sase_release_train_frozen_commit/sase_release_train_frozen_commit__final.md
   ```

   Use 0.20.1 throughout if that is what shipped. If nothing reached PyPI, do not record
   `done`.

7. Closes this epic. If `sase-264` does not close with it, closes that too.

## Follow-ups, not in this epic

1. **Second release with `release_cut`**, about a week later. Check that the notes list
   every new commit exactly once. It is separate so that `sase-264` does not wait a
   week.
2. **Nightly release agent**, the report you liked. It would call `release_cut`, copy
   the bump back, and prove that the tag points at the frozen commit. It should wait for
   the second release. Whether it may publish without asking you is a question for then;
   every publish in this epic asks.
3. **Publish the rehearsal's own files** instead of rebuilding at the tag. That would
   save about 90 minutes per release. Consider it after two good releases.

## Risks

- **Upload and confirm have never succeeded.** A rehearsal does not test them. The first
  release is supervised for this reason, and `resume` covers most failures.
- **The candidate goes stale.** `rehearse` picks again on the day instead of trusting
  the SHA in this plan.
- **The steward stays off if work stops halfway.** Its merge switch is already off, so
  only its reports are missing. Landing checks it.
