---
tier: tale
size: medium
title: Make `sase stats project` count confirmed commits and show its runtime
goal:
  Every plain commit count in `sase stats project` is confirmed against origin with no
  prompt, any count that could not be confirmed is visibly marked, and the report ends
  with how long it took.
decisions:
  network_default:
    ask:
      Should a plain `sase stats project` contact every repo's origin on each run,
      including runs by agents?
    choices:
      always: Check on every run, about half a second; `-N` skips it
      opt_in:
        Stay offline unless `-F` is given; plain runs say the counts were not checked
    default: always
    why:
      The complaint is that the default output is wrong, so the default run has to be
      the correct one.
    answer: always
  tui_check:
    ask: Should the TUI Projects tab also check origin in the background when it opens?
    default: false
    why:
      The tab already gets the main fix, and the check should settle in the CLI first.
    answer: false
  disabled_projects:
    ask:
      Should the check cover disabled projects that have a clone, even when the report
      hides them?
    choices:
      check_all: Check them all, but name and count only repos the report shows
      shown_only:
        Check only projects certain to be shown; a disabled project that appears is
        marked unconfirmed
    default: check_all
    why:
      Core picks which disabled projects appear only after counting; skipping them marks
      good rows.
    answer: check_all
  no_origin:
    ask: How should a repo with no `origin` remote be counted?
    choices:
      plain: Count its local branch, unmarked, and leave it out of "repos checked"
      marked: Count its local branch and mark it as unconfirmed
    default: plain
    why: There is nothing to compare against, so a permanent warning would be noise.
    answer: plain
  markdown_closing:
    ask: Should Markdown output repeat the status and runtime lines?
    default: true
    why: A saved report should carry its own evidence that the counts were confirmed.
    answer: true
proposed_by: bbugyi200.athena.research.sase-255.plan
proposed_with: claude/opus
bead: sase-255
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 17:53:32
status: wip
---

- **BEAD:**
  [sase-255](https://github.com/sase-org/sase--beads/blob/main/pages/sase-255/README.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                                   | Why                                                                                           |
| ------------ | ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/stats_project_confirmed_commit_counts/stats_project_confirmed_commit_counts__final.md][1] | Supplies the root cause, the no-prompt design, and the measured timings this plan implements. |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/stats_project_confirmed_commit_counts/stats_project_confirmed_commit_counts__final.md

<!-- sase:links:end -->

# Make `sase stats project` count confirmed commits and show its runtime

Delivers `sase-255`. Based on the lead's report,
`research:202612/stats_project_confirmed_commit_counts/stats_project_confirmed_commit_counts__final.md`
(registered as `file:explicit:997d469e18176c461388e038`).

## What is wrong

`_repo_spec` in `src/sase/stats/project/request.py` offers core two refs:
`refs/remotes/origin/HEAD`, then `HEAD`. Many clones lack that `origin/HEAD` alias, so
core counts the checked-out branch and ignores newer commits git has already downloaded.
`-F` does not help: it moves `origin/<branch>`, and the count still reads `HEAD`. The
footer then says "refs fetched just now", because `fetched_at()` takes the newest fetch
across every repo, sidecars included.

I reproduced this in scratch repos: with the alias missing and the checkout one commit
behind, `HEAD` counted 1 commit and the remote branch counted 2.

## What changes from the original request

- **No prompt.** The check takes about as long as deciding whether to ask, and the
  answer would always be yes. It never touches files, branches, or the checkout.
- **"Always true" becomes "confirmed against origin, or visibly marked".** Nothing can
  be confirmed offline.
- **The runtime shows its parts**, so a slow run says what was slow. It also appears in
  Markdown and JSON.
- **Added:** `-N/--no-fetch`, the same flag `sase stitch list` has.
- **Unchanged:** "commits" means all commits on the remote's default branch, by any
  author.

No feature flag is needed: `-N` is a permanent user choice. No sase-core change is
needed either. Core already accepts an ordered `ref_candidates` list and returns the
commit it measured, so all counting stays in core (`decisions:rust-core-required`).
Network fetching already lives in Python for `sase stitch list`.

## What you will see

Numbers are illustrative. These lines come last, below the legend and the `Issues:`
paragraph.

```text
✓ Commits match origin · 23 repos checked · new commits in sase, fleet
Took 8.4s · setup 2.6s · check 1.1s · measure 4.7s
```

```text
│ OUTPUT   ≥776 commits · 98% by agents · …

⚠ Commit counts may be low · fleet not checked (timed out) · last checked 9 h ago
  Run again, or use -F to wait longer
Took 12.6s · setup 2.6s · check 5.3s · measure 4.7s
```

```text
⚠ Offline · counts come from local copies, last checked 9 h ago
Not checked (-N) · counts come from local copies, last checked 9 h ago
```

## Steps

### 1. Count the right branch (the main fix)

In `request.py`, make the default candidates `refs/remotes/origin/HEAD`,
`refs/remotes/origin/master`, `refs/remotes/origin/main`, `HEAD`. This is the order
`get_default_branch` already uses. The TUI gets this fix through the shared request.
Update `tests/stats/golden/project_request.json` and add the regression test: no alias,
checkout behind the remote branch, count comes from the remote branch.

### 2. Check and fetch, in a new `src/sase/stats/project/refresh.py`

No UI code here. It takes a prepared request and a mode (`check`, `fetch`, or `skip`)
and works once per distinct clone path among the `code_repos`, in parallel, at most 24
at a time. Paths that are not directories are left to the existing `not_cloned` issue.

For each clone:

1. **Ask.** Run `git ls-remote --symref origin HEAD`. Take the branch from the `ref:`
   line and the commit from the line whose name is exactly `HEAD`. Limit: 5 s, or 30 s
   in `fetch` mode.
2. **Compare.** If `refs/remotes/origin/<branch>` equals or contains that commit, skip
   the fetch (except in `fetch` mode).
3. **Fetch only that branch.** Limit: 30 s.

   ```sh
   git fetch --quiet --no-tags --no-write-fetch-head --no-auto-maintenance --no-recurse-submodules \
     origin +refs/heads/<branch>:refs/remotes/origin/<branch>
   ```

   Exit 129 means an older git rejected an option: retry without the three
   `--no-write-fetch-head`, `--no-auto-maintenance`, and `--no-recurse-submodules`
   options. For any other failure, look for the commit first and retry once only if it
   is absent. **Never treat the exit code as the verdict:** background jobs fetch these
   clones all day, so a fetch can lose a lock race while the branch is already correct.

4. **Pin the ref.** Put `refs/remotes/origin/<branch>` first in that repo's
   `ref_candidates`, ahead of the step 1 order.

**Refinement of the report:** it says to make the pinned ref the only candidate. Core
rejects some legal branch names (for example, ones containing `+`), and the ref may not
exist after a failed first fetch. Either case would lose the count entirely. Keeping the
fallbacks is safe because the next step confirms by commit, not by ref name.

**Confirm after measuring.** A repo is confirmed when the commit core reports
(`repo.ref.commit`) equals the commit from "Ask", or contains it
(`git merge-base --is-ancestor`). Everything else is unconfirmed: no answer, commit
absent, or repo not measured. A repo with no `origin` follows the decision below; look
for a missing `origin` only after "Ask" fails.

Running git:

- Reuse `run_noninteractive`, which already kills the whole process group on timeout, so
  a hung `ssh` cannot linger.
- Reuse the scrubbed environment now in `_fetch_env` (move it here) and add `LC_ALL=C`,
  so failure text is stable.
- `run_noninteractive` starts a new session, so Ctrl-C will not reach git. Use daemon
  worker threads fed from a queue, not `ThreadPoolExecutor`, whose exit hook would hold
  the command open until the limits expire.
- Sort failures into short reasons: `timed out`, `unreachable`, `access denied`,
  `fetch timed out`, `fetch failed`, `no default branch`, `check failed`. Raw git output
  never reaches the report.

> [!decision] no_origin = marked Treat a missing `origin` as an unconfirmed repo with
> the reason `no origin`.

> [!decision] disabled_projects = shown_only Skip clones that belong only to projects
> whose request `selection` is `if_runs`. If core then shows one, mark it unconfirmed
> with the reason `not checked`.

### 3. One setup pass, and an honest age

- `load_project_stats` accepts an optional prepared request, so setup runs once. Today
  `-F` runs it twice.
- Remove `ProjectStatsQuery.fetch`. The mode is a CLI preflight choice and goes straight
  to the refresh step. Update `src/sase/stats/loader.py` and the tests and fixtures that
  pass or assert it.
- Add `freshness` and per-repo check times to `ProjectStatsView`, both empty by default,
  with the dataclasses in `models.py`. Carry both through `merge_project_code_stats`,
  which rebuilds the view field by field.
- **The age trap:** the fetch leaves `FETCH_HEAD` alone, and the current age is read
  from that file. So record each confirmed check in `src/sase/vcs_log/fetch_cache.py`,
  stamped with the time origin answered. Add a bulk writer there; the current helper
  rewrites the whole file per entry. Write two entries per clone: `origin/HEAD`, which
  the age lookup uses, and `origin/<branch>`, which lets `sase stitch list` skip a
  redundant fetch.
- The loader, never the renderer, works out each code repo's last check: the newest of
  its cache entries and its `FETCH_HEAD` time. A displayed age is the **oldest** among
  the repos it describes.

### 4. Closing lines and `≥`

Add `src/sase/stats/render/closing.py` for the status and runtime lines, in Rich and
plain text. Only the CLI calls it; `render_project_stats` stays shared with the TUI.

- **Status:** green `✓`, amber `⚠`, dim for `-N`. The words carry the meaning without
  color. ASCII fallbacks are `OK`, `!`, and `>=`.
- **Names:** at most three, then `+N more`. For several failures:
  `3 repos not checked: fleet (timed out), roost (access denied), …`. Show the `-F` hint
  only when something timed out and `-F` was not used. "Repos checked" counts distinct
  clones shown in the report.
- **Offline** needs every check to fail with `timed out` or `unreachable`. A single repo
  that merely timed out gets the "may be low" wording instead.
- **`≥`** goes on every commit total that includes an unconfirmed repo: the card
  headline, project rows and stacked cards, repo rows, the card's by-repo rows, and the
  project, repo, and model table totals, in Rich and Markdown. Offline marks them all;
  `-N` marks none. Per-model rows, shares, and pace stay plain.
- Use one shared helper for the mark. Pass the render context to `repo_commits_cell`, so
  the existing partial-history `≥` gets the ASCII fallback too. Extend the "By repo"
  legend in `registry.py` with the new meaning.
- **Footer:** drop `refs fetched … (-F to refresh)` from `legend.py` and `markdown.py`,
  and delete `fetched_at()`. When a view has no freshness (the TUI), the commits line
  ends with `· local copies, last checked 9 h ago`, or just `· local copies` when no age
  is known.
- Fetch failures no longer become `Issues:` entries, because the status line names them.

> [!decision] markdown_closing = no Leave the closing lines out of
> `render_project_stats_markdown`. Keep `≥` there.

### 5. Flags, progress, timer, and JSON

**Flags** (`parser_stats.py`): `-F/--fetch` and a new `-N/--no-fetch` in a mutually
exclusive group, keeping short options sorted. `-F` fetches every repo even if it looks
current and waits up to 30 s for each answer. Rewrite the description to say that plain
runs check origin. Add `-N` to `PROJECT_REPORT_CLI_ONLY_OPTIONS`. A failed check still
exits 0.

> [!decision] network_default = opt_in A plain run uses `skip` mode and its status line
> reads
> `Not checked · counts come from local copies, last checked 9 h ago · -F to check`.
> `-F` then means the normal check, with 30 s limits. Drop the `-N` flag.

**Spinner:** keep the 1.5 s delay, stderr only, silent when stderr is not a terminal.
Let its text change as work moves: `Finding projects and repos`,
`Checking 23 repos · 17 done`, `Measuring 13 projects`.

**Timer:** start from the launch stamp the CLI already takes (`CliHit.started_ns`),
exposed through a small accessor in `src/sase/footprint/_cli.py`. About 0.65 s passes
before the handler runs, and the user waits for that too. The handler takes the start
time as an optional argument, so tests never read a stamp left by another test. Setup is
everything before the check; measure is everything after it. For the terminal, print the
report first and then the closing lines, so rendering time is included.

`format_duration` prints `13s` above ten seconds, not the report's `12.6s`. So use one
decimal below a minute and `format_duration` from there up. Round the running stamps to
tenths and subtract, so the printed parts add up to the total. Under 80 columns, print
only `Took 8.4s`; the status line is never shortened away. `-N` omits the `check` part.

**JSON** (`envelope.py`): add `freshness` and `timing` beside `data`, never inside it.
Counts stay plain integers and the schema version stays 1, because the change only adds
keys.

```json
"freshness": {
  "status": "confirmed",
  "repos": [
    {"repo": "fleet", "projects": ["…"], "branch": "main", "status": "updated",
     "remote_commit": "35e3b60…", "counted_commit": "35e3b60…",
     "last_checked_at": 1798325100, "reason": null}
  ]
},
"timing": {"total_seconds": 8.4, "setup_seconds": 2.6, "check_seconds": 1.1, "measure_seconds": 4.7}
```

The overall status is `confirmed`, `partial`, `offline`, or `skipped`. A repo's status
is `current`, `updated`, `unconfirmed`, `no_origin`, or `skipped`. There is one entry
per clone shown in the report.

> [!decision] tui_check = yes In the Projects worker, paint from local copies as now.
> Then run the check off the UI thread in `check` mode, reload once if any repo was
> updated, and drop the result if the range, project filter, or tab changed meanwhile.
> Read `tui_perf.md` first and add worker tests for the reload, the no-change case, and
> the stale result.

### 6. Tests

Tests must never reach the network. Use local bare repos as `origin`, and stub the
request builder in handler tests, which would otherwise read the real inventory. Put new
tests in new files, such as `tests/stats/test_project_refresh.py` and
`tests/stats/test_render_closing.py`.

1. The step 1 regression, measured through the real binding.
2. Remote ahead of the clone: one fetch, correct count, repo named as having new
   commits.
3. The fetch exits 1 but the commit is present: confirmed.
4. One remote hangs: the run ends within the limit, `≥` appears, and the other repos
   stay confirmed.
5. Every remote fails: one offline line, exit 0.
6. `HEAD`, local branches, tags, index, dirty files, and `FETCH_HEAD` are unchanged
   after a fetch.
7. `-N` and the TUI loader start no network command.
8. `-j` prints one valid JSON object, and `data` still equals the TUI payload.
9. Branch names containing `/` and `+` both produce a count.
10. Two projects sharing a clone cause one check and one JSON entry.
11. After a confirmed run, `-N` reports a fresh age, not the old `FETCH_HEAD` age.
12. Printed parts add up to the printed total, including above ten seconds.
13. `-F -N` is a usage error with exit 2.

### 7. Generated files, docs, and verification

- Regenerate render and help goldens with `SASE_UPDATE_PROJECT_RENDER_GOLDENS=1`, then
  read the diff. Nearly every render golden contains the old footer, so expect wide
  churn. In existing goldens only the footer and legend wording should change. Add
  goldens for the confirmed, partial, offline, and `-N` endings, one ASCII and one under
  80 columns.
- The two help goldens are per Python version. Hand-edit the one the local Python does
  not generate.
- Update the Projects paragraph in `docs/reference/tui/machines-and-tools.md`: the CLI
  confirms counts against origin, the tab reads local copies and shows their age.
- Run `just fix`, which regenerates `docs/reference/cli/stats.md`, the Footprint
  catalog, and the completion spec.
- Run `just fix-tui-screenshots` for the `config_center_statistics_projects_*` snapshots
  and inspect each image.
- Run `sase tool run check`.
- Try the real command: plain, `-N`, `-F`, `-j`, `-f markdown`, and `-p sase` in a
  terminal under 80 columns. Compare a fixed range with git directly:

  ```sh
  sase stats project -p bob-cli -r 2026-12-20..2026-12-25 -g repo
  git -C ~/projects/github/bobs-org/bob-plugins log --oneline \
    --since='2026-12-20 00:00:00' --until='2026-12-25 23:59:59' origin/master | wc -l
  ```

### 8. Deliver `sase-255`

Once verification passes, record the return, then close the bead through `/sase_final`
with `bead_action: "close"`:

```sh
sase bead return sase-255 -o done \
  -s "sase stats project confirms commit counts against origin, marks any it cannot, and shows its runtime" \
  -v "Push a commit from another machine, run sase stats project: it is counted with no prompt, and the last line is the runtime" \
  -e <plan-ref-or-URL> \
  -e research:202612/stats_project_confirmed_commit_counts/stats_project_confirmed_commit_counts__final.md
```

If the `research:` label does not resolve, use `file:explicit:997d469e18176c461388e038`
for that evidence. Never edit Bob vault files.

## Out of scope

- **sase-256:** core discards cached results whenever `FETCH_HEAD` is touched. It is the
  likely cause of the 25–40 s runs and the best next step for speed. The new runtime
  line will show whether it worked.
- **sase-257:** plan counts have the same stale-branch bug inside sase-core. The closing
  line therefore says "Commits match origin", not "everything".
- **sase-258:** most of the `Issues:` paragraph is false alarms.
- Partial (shallow) history keeps its current marking, on repo rows only.
