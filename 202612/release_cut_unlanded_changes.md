---
tier: tale
title: Refuse a release that holds code master does not have
goal:
  release_cut plan, freeze and tag refuse a candidate with a change that is neither on
  master nor returned by copy-back
size: small
proposed_by: bbugyi200.athena.sase-27v--review
proposed_with: codex/gpt-6.3-astra
bead: sase-27v
create_time: 2026-12-30 00:31:43
status: wip
---

- **BEAD:**
  [sase-27v](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27v/README.md)

# Refuse a release that holds code master does not have

Work bead: `sase-27v`. It asks for the fix that `sase-27o` describes.

## Problem

`build_candidate` in `tools/_release_cut_facts.py` compares the candidate with `master`
in one direction only: `left_out` lists commits that `master` has and the candidate
lacks. Nothing looks the other way.

So `--pick <sha>` refuses a repair that is not on `master`, but `--commit <sha>` accepts
one. `copy-back` then returns only the six `VERSION_FILES`. The repair would reach PyPI
and be missing from `master` and from every later release. This breaks what
`decisions:frozen-commit-releases` promises: only the version bump has to come back.

It has not happened yet. `sase-274`, the next release, is the first one to go through
`release_cut`, so this should land before it.

## The rule

Check each commit reachable from the final candidate but absent from the fetched
`master` history. Allow a commit that changes only `VERSION_FILES`. For a repair outside
those paths, require a clean replay of a commit from `master` that produces the exact
candidate commit's tree. For merges, check what the merge itself added as well as
walking both sides of the history.

The bead's suggested `git cherry` comparison alone has three gaps.

- **Good picks would be refused.** `git cherry` compares patches, and a patch includes
  the lines around the change. If one of those lines differs in the older candidate, a
  clean pick gets another patch ID and looks as if it were not on `master`. Of the first
  80 commits made after v0.20.0 was frozen, 18 pick cleanly onto it, and 2 of those 18
  (`7c4c9e074f`, `bbffb521de`) hit this. `freeze --pick` would then say "land it on
  master first" about a repair that is already there. Replaying proved both commits.
- **Different repairs can look identical.** Git strips whitespace for patch comparison.
  Replacing the same line with `return "a b"` or `return "ab"` gives the same patch ID
  despite the different string values. Even a `-` from `git cherry` needs verification.
- **Merges would be missed.** `git cherry` skips merge commits, so code added inside a
  merge would pass. `git show --remerge-diff` compares a two-parent merge with Git's
  automatic merge. For three or more parents it warns and skips the comparison.

The "cherry picked from commit" line in a message only suggests what to replay. It
cannot excuse extra edits or establish that the original is on `master`.

## Changes

### 1. `tools/_release_cut_git.py`

Leave `Repo.missing_commits` and its existing callers alone. Add two Git helpers.

1. `own_files(commit)` uses
   `git show --format= --name-only --no-renames --remerge-diff -z <commit>`. Keep both
   sides of a rename. Split `Repo.run(...).stdout` on NUL, discard empty entries and
   decode with `os.fsdecode`. `Repo.lines` strips whitespace and could turn a distinct
   name such as `"CHANGELOG.md "` into an allowed path.
2. `is_clean_pick(commit, parent, master, path)` checks a one-parent commit. Use the
   tree-producing part of `Repo.pick` for replay. Extract its parent check, existing
   `merge-tree` call and conflict handling into a shared helper returning the tree ID.
   Keep the deterministic `commit-tree` step in `pick` alone so searching for a match
   creates no speculative commits.
   - Try the full SHAs in `(cherry picked from commit <sha>)` lines first. Resolve each
     one and require `is_ancestor(original, master)` before replaying it.
   - Ordinary `git cherry-pick` can omit that line. If no hint proves the pick, try
     untried originals from
     `git rev-list --full-history --no-merges <parent>..<master> -- :(literal)<path>`,
     passing the pathspec as one argument. Use one affected non-version path to narrow
     the search. This also finds a repair landed independently on `master`.
   - For each original, replay onto **this commit's parent**. Accept only when the
     resulting tree ID equals `git rev-parse <commit>^{tree}`. Compare the whole tree
     even when the search used one path. A `CutRefused` from replay rules out that
     original. Let `CutError` propagate. Stop on the first exact match.

### 2. `tools/_release_cut_facts.py`

Import `VERSION_FILES`. In `build_candidate`, add
`problems += _unlanded_problems(repo, sha, master)` right after `start_problem` is
handled. Use the final `sha` so the check includes picked repairs. Walk
`git rev-list --reverse --parents <master>..<sha>` once, with no patch filtering.

- For three or more parents, report the commit and explain that Git cannot verify this
  merge with `--remerge-diff`. Advise rebuilding from the PR head with `--pick`. An
  empty diff here proves nothing.
- Otherwise remove the exact `VERSION_FILES` paths from `own_files`. Skip an empty list,
  including a clean two-parent merge. For a one-parent commit with remaining paths, also
  skip it if `is_clean_pick` succeeds. A two-parent merge that introduces its own
  non-version edits must block even if its message claims a pick.
- Append one problem per offending commit. Use `repo.subjects([commit])[0]` for the
  short SHA and subject. Name all remaining paths, explain that `copy-back` would omit
  them and say to land the repair on `master` first, then use `--pick`.

`plan`, `freeze` and `tag` all call `build_candidate` and refuse on `problems`, so
`tools/release_cut` itself needs no change.

### 3. `tests/test_release_cut.py`

Add these to the existing file. `tests/contract_manifest.txt` is at its entry budget, so
do not add a test file. The existing `pr` branch in the test world is the release PR
head.

- **Only on the release branch: refused.** Check out `pr` before reading its
  `CHANGELOG.md`. Keep the 1.1.0 section so `tag` can read the notes. Commit a new
  `src/sase/repair.py` plus a changelog edit. `plan --commit <repair>` reports exactly
  one problem naming the repair's short SHA, subject and `src/sase/repair.py`. Check
  that it omits `CHANGELOG.md`, says to land on `master` first and suggests `--pick`.
  Add a version-only commit on top and check that `plan --commit <tip>` still identifies
  the earlier repair. Push the tip to the test remote's
  `release-please--branches--master` and assert default `plan` agrees.
  `freeze --commit <tip> --expect <tip> --execute` exits 2 and pushes no release branch.
  Push the tip to `BRANCH` in the fixture, add a green rehearsal for that SHA and assert
  `tag --commit <tip> --execute` exits 2, pushes no tag and makes no GitHub write. Check
  stderr for the same blocker on both execute paths so an unrelated refusal cannot pass
  the test.
- **Plain release PR head: accepted** with `plan --commit <release>`.
- **Repair on `master`: accepted.** Build it with `plan --pick`, then pass the resulting
  SHA to `plan --commit`. Also exercise a plain `git cherry-pick` on `pr` without `-x`
  to prove that the message hint is optional.
- **Different string value: refused.** Replace the line in `feature.txt` with
  `return "a b"` on `master` and `return "ab"` on `pr`. Assert
  `git cherry origin/master <tip>` marks the latter `- <tip>` and `plan --commit` still
  names it as a blocker.
- **Exact paths.** A new file named `"CHANGELOG.md "` (trailing space) on `pr` is
  outside the allowlist and must block.
- **Clean pick with another patch ID: accepted.** Land a 30-line file, propose the
  release, land a change to line 13, then land the repair on line 16. Assert that
  `git cherry origin/master <sha>` lists `+ <sha>`, so the test keeps covering this
  case. Both `plan --pick` and `plan --commit` report no problem.
- **False "cherry picked from" line: refused.** Amend that pick with an extra file and
  keep its message. Also check the converse by amending only the message of a
  branch-only repair to claim its pre-amend SHA. That original would replay exactly but
  fails the ancestry check.
- **Merge of `master` into the release branch:** a clean merge is accepted, and one with
  an extra file is refused. Also use `git commit-tree` to make a three-parent merge
  whose tree alone adds a file. Assert the specific unsupported-merge problem.

### 4. `docs/contribute/release-train.md`

Add this to the list under "What blocks a release", after the item about the version
files:

```markdown
- the candidate holds a change that is not on `master`, outside the six version files
  that `copy-back` returns. Land it on `master` first, then add it with `--pick`. A
  repair rewritten by hand must still match a clean pick. If `--pick` reports conflicts,
  also pick what the repair builds on, or start from a newer release PR head. For a
  merge with three or more parents, Git skips the comparison. Rebuild the candidate from
  the PR head with `--pick`.
```

## What changes for Bryan

There is no override. A hand-edited repair that differs from a clean pick is refused.
The way out is to pick what it builds on or to cut from a newer release PR head. The
check also refuses candidate-only merges with three or more parents, even clean ones,
because `--remerge-diff` cannot distinguish them from merges with extra edits.

## Out of scope

- `left_out` can still list a picked repair whose patch ID changed. It only informs and
  blocks nothing.
- `sase-275`, the temp directory leak in the same tests, is already fixed on `master`.
- No memory note becomes false, so none changes.

## Verification

1. Run `tests/test_release_cut.py` and `tests/test_release_cut_finish.py`. They take
   about 10 seconds each and do not depend on each other, so run them at the same time.
   The planner's prototype passed the original draft tests. Run all the cases above
   against the revised check, including whitespace, unmarked picks and merges.
2. Check the new helper against the fetched release PR head and `v0.20.0` with the
   fetched `master`. Neither should have an unlanded repair. Check the helper separately
   from version availability because v0.20.0 is already published. Run
   `.venv/bin/python tools/release_cut plan` for the current PR. It is read-only for
   GitHub. Other problems, such as the core pin or `uv.lock`, belong to `sase-274`.
3. Run `just fix`, then `sase tool run check` per `decisions:check-full-is-explicit`.

## Finish

1. Record the return, then close the work bead:

   ```bash
   sase bead return sase-27v -o done \
     -s 'release_cut refuses a candidate that holds a change master does not have' \
     -v 'Run tests/test_release_cut.py, and read "What blocks a release" in docs/contribute/release-train.md' \
     -e <this plan's ref>
   sase bead close sase-27v --note "<what you verified>"
   ```

   The host makes the commit after the turn ends, so there is no SHA to cite yet. If the
   plan's ref is not at hand, replace `-e …` with `-n` and that reason.

2. Do not close `sase-27o`. SASE closes it when `sase-27v` closes with a `done` return.
   If something is left undone, return `partial` and say what.
