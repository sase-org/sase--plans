---
tier: tale
title: Show the frozen release in dev version labels
goal:
  A dev install names the release its checkout declares, such as 0.20.0+73, even when
  that release's tag is on a branch that is never merged.
size: small
proposed_by: bbugyi200.athena.sase-27h--review
proposed_with: codex/gpt-6.3-astra
bead: sase-27h
create_time: 2026-12-29 12:56:43
status: wip
---

- **BEAD:**
  [sase-27h](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27h/README.md)

# Show the frozen release in dev version labels

Works on bead `sase-27h`, which fixes `sase-27g`.

## Problem

A dev install on `master` calls itself `0.19.0+1064.g095228b07`, although
`pyproject.toml` and `sase.__version__` both say 0.20.0. The TUI title, `sase version`,
`sase doctor` and the update screens all show this label. It also makes the mode-switch
preview miss that going from dev to 0.20.0 is a step down.

`probe_git_metadata_at_ref` in `src/sase/version/_git.py` asks `git describe` for the
nearest release tag. `git describe` only sees tags in the ref's own history. Since
0.20.0, a release tag sits on a `release/vX.Y.Z` branch that is never merged
(`decisions:frozen-commit-releases`), so `master` can never see it. Without a fix, the
label stays on 0.19.0 after every later release too.

## Result

| Commit                                             | Today         | After       |
| -------------------------------------------------- | ------------- | ----------- |
| `master` at 095228b070                             | `0.19.0+1064` | `0.20.0+73` |
| `7c4c9e074f`, where the 0.20.0 version came back   | `0.19.0+1046` | `0.20.0+55` |
| its parent, which still declares 0.19.0            | `0.19.0+1045` | same        |
| `62c0c245fc`, on the release branch before the tag | `0.19.0+994`  | same        |
| `v0.20.0` itself                                   | `0.20.0`      | same        |

The `.g<commit>` and `.dirty` parts stay as they are.

A dry run over 795 first-parent commits on `master` changed only the two sampled at or
after the 0.20.0 copy-back.

## The rule

1. Find the nearest merged tag with `git describe`, as today.
2. Read `[project].version` from the root `pyproject.toml` **at the ref being probed**,
   with `git show <ref>:pyproject.toml`. The upstream ref used for the "latest" label
   can declare a newer version than the working tree.
3. Consider `v<declared>` only if `version_from_tag` accepts it and either there is no
   merged tag or `is_newer` says the declared version is newer.
4. Run `git rev-list --count refs/tags/v<declared>..<ref> --` for that candidate. This
   checks the local tag and counts commits in one call. Only a positive count selects
   the candidate. Return the short tag name (`v<declared>`) and that count.
5. Otherwise keep the original tag and compute its own distance as today. If there was
   no tag, keep the untagged result.

The positive count matters on the release branch. The commits before `v0.20.0` already
declare 0.20.0 and have distance zero from that tag. Using it would label them as the
exact release. At the tag itself, `git describe` already returns the right answer.

Taking the highest tag would mislabel old checkouts. Merging the release into `master`
would drop commits from the next release notes.

## Changes

**`src/sase/version/_git.py`**

- Move the tag choice out of `probe_git_metadata_at_ref` into a small private helper
  that returns `(tag, distance)`. Add private helpers for the declared tag and for the
  commit count.
- Skip the candidate count when the versions match. This costs just one extra
  `git show`.
- Silently fall back for missing, invalid or undecodable TOML, no static version, a
  missing tag, or a failed or timed-out candidate probe. If counting from the original
  tag fails, keep its distance `None` so the label shows `+unknown`.
- Explain in a short comment why `git describe` is not enough.

**`src/sase/version/_sources.py`**

- Split the `[project].version` lookup out of `python_source_version`, so the file
  reader and the git reader share it. Its behavior does not change.

**`src/sase/version/_utils.py` and `src/sase/plugins/latest.py`**

- Move `is_newer` into `_utils.py` unchanged, including its lazy `packaging` import, and
  import it back into `plugins/latest.py` so every current caller keeps working.
  `_git.py` can't import it from `plugins/latest.py`, because that module already
  imports `sase.version`.

**Docs**

- Under `sase version` in `docs/reference/diagnostics.md`, explain when a newer local
  tag for the committed version takes precedence over the nearest merged tag. Mention
  that the checkout must have commits outside the release.
- In step 5 ("Copy back") of `docs/contribute/release-train.md`, say that the dev label
  moves to the new release once the checkout has both the copy-back commit and the tag.

`_display.py` and its callers need no change. The Git probe reads local metadata for the
running Python install (`decisions:rust-core-required`). No memory note describes the
label, so none needs an update.

## Tests

Add `tests/test_version_git_release_tags.py`. Build real temporary git repos with hooks
and both commit and tag signing off.

1. **Frozen release.** Tag `v1.0.0` on main, then make one shared commit before
   branching. On the release branch bump to 1.1.0, add a repair commit and tag it
   `v1.1.0`. Make one more commit on main, then copy the version back in its own commit.
   - Before the copy-back, main reads `1.0.0+2.g<sha>`.
   - After it, assert tag `v1.1.0`, distance 2 and label `1.1.0+2.g<sha>`. Counting from
     the old tag would give 3.
   - `mode_switch.plan.compare_versions(label, "1.1.0")` is `-1`, so the preview says
     "down".
2. **The ref decides.** With an older commit checked out, probing the newer branch gives
   1.1.0 while `HEAD` still gives 1.0.0. An uncommitted version edit does not change the
   tag.
3. **Release branch.** The bump commit keeps `1.0.0+2.g<sha>`. The tagged repair commit
   reads exactly `1.1.0`.
4. **Tag not fetched.** Delete tag `v1.1.0` and leave a branch named `v1.1.0` at the
   repair commit. Main must fall back to `1.0.0+3.g<sha>`.
5. **Merged tag is newer.** A checkout that declares an older version keeps the merged
   tag.
6. **First release was frozen.** With no merged tag, main uses the declared tag.
7. **Unusable `pyproject.toml`.** Invalid TOML and a missing static version both keep
   the merged tag and give no warning.

In `tests/dev_update/test_git_helpers.py`, have the fake runner return version 0.5.0 for
`show origin/main:pyproject.toml`. Assert that call occurs once and the only count is
from the merged tag. Also simulate a candidate count timeout and check the fallback.

The existing tests for ordinary tags, untagged repos and `is_newer` must pass unedited.

## Verify

1. Run the new tests with `tests/test_version_inventory_*.py`, `tests/dev_update`,
   `tests/mode_switch` and `tests/test_plugin_latest.py`.
2. Run `.venv/bin/sase version -j` in the checkout, fetching tags first if needed. For
   `sase`, check that `git.tag` matches the committed version (0.20.0 or newer) and
   `git.distance` matches `git rev-list --count <tag>..HEAD`. Expect
   `<version>+<distance>.g<short_commit>.dirty` in `display_version` before the commit.
3. Run `just fix`, then `sase tool run check` (`decisions:guarded-recipes`). Don't run
   `just check-full` (`decisions:check-full-is-explicit`) or reinstall the global `sase`
   (`decisions:global-install-is-human-only`).

No TUI code changes and the screenshot tests pin their version text, so no screenshots
need updating.

## Finish

After verification, record the return and close only `sase-27h`. SASE closes `sase-27g`
when `sase-27h` closes with a `done` return.

```bash
sase bead return sase-27h -o done \
  -s 'Dev version labels now count from the frozen release that master declares' \
  -v 'On an updated dev checkout with tags fetched, run sase version -j. The sase display_version starts with the declared release (0.20.0 or newer). The TUI title matches.' \
  -n 'The host commits this change after the turn ends'
sase bead close sase-27h --note "<what you verified>"
```
