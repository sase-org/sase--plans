---
tier: tale
title: Finish cross-project memory reads and close epic sase-27k.1
goal: 'An agent that read bob-cli''s memory shows those reads in its MEMORY lane instead
  of hanging on "resolving…", every command in another project''s AGENTS.md view reads
  that project, and epic sase-27k.1 and its task sase-27k are closed.

  '
size: medium
proposed_by: bbugyi200.athena.sase-27k.1.land
proposed_with: claude/opus
bead: sase-27k.1
status: done
---

- **PARENT:**
  [202612/cross_project_memory_reads.md](https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md)
- **BEAD:**
  [sase-27k.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27k/sase-27k.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-27k.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27k.1.land.md)
- **COMMITS:**
  - [1dc9c9d](https://github.com/sase-org/sase-core/commit/1dc9c9d8a7dc1214b8345f0926f82ca9b21c43f5)
    — fix(history): stop batched git readers from deadlocking on long histories

# Plan: Finish cross-project memory reads and close epic sase-27k.1

## Where the epic stands

The land agent for `sase-27k.1` checked all eight phases on sase `f943d8a048` with
sase-core `5307ec6b`. The epic plan is `plan:202612/cross_project_memory_reads.md`. Its
reviewer decisions are honored.

These work, tried on real data: the `sase repo open` prompt, the trimmed bob-cli view
(8.6 KB against 14.7 KB), the raw sase-core view, one audit row per read in the reader's
log, no new project folders, the refusals, `sase memory log -p bob-cli`, and the Memory
panel's `Reads` row. 1,056 targeted tests, 6 PNG snapshots and the startup import budget
pass. Later commits on master need no integration work.

Two things keep the epic from doing what it promises. Both show up with bob-cli, the
project the epic plan uses as its example.

1. **The MEMORY lane hangs.** Select an agent that read bob-cli's memory, and MEMORY,
   GLOSSARY and SKILLS say "resolving…" until the TUI is restarted. To show note
   versions, sase-core sends every blob ID to `git cat-file --batch` before it reads any
   output. bob-cli has 1,774 memory blobs, both pipes fill, and both sides wait forever.
   The bug is older than the epic (`sase-1mb`), but the epic brings it to every agent
   that reads bob-cli. sase itself is at 1,295 blobs, and the limit is about 1,600.
2. **The view prints commands for the wrong project.** bob-cli's own web descriptors
   contain `sase memory read roster:decisions …` and
   `sase memory read glossary:<term> …` without `-p bob-cli`. An agent in sase that
   pastes them gets sase's decisions and terms. The epic plan requires `-p` on every
   command in the view. The test for that passes only because its fixture has no
   commands in authored text.

## Step 1: stop the deadlock in sase-core

Open the repo with `/sase_repo` (`sase-core`). Follow `sase-1mb`, which names both call
sites:

- `read_blobs` in `crates/sase_core/src/file_history/blobs.rs`
- `batched_diff_tree` in `crates/sase_core/src/memory_history/causes.rs`

Move both to `run_git_unchecked_with_stdin` in `file_history/runner.rs`, which already
writes and drains at the same time and kills git at the deadline.

- Keep the results of `read_blobs` the same: input order, `None` for missing, oversize,
  malformed and non-blob objects, and the framing checks.
- Send IDs in chunks of at most 500 so that one call never holds a whole history's
  output twice. All chunks share one deadline.
- A truncated or timed-out chunk is an error. Never return a short list as if it were
  complete.
- `batched_diff_tree` keeps its 30-second limit and 16 MiB cap. Decide explicitly what
  truncation does there. Today it silently drops the tail.

Tests, for each function: a request larger than the pipe buffer in both directions
returns every result, and a git that never finishes returns an error near the deadline.
Give each test a hard time limit, so that a regression fails instead of hanging the
suite.

No binding changes. Run `sase tool run check` in `sase-core`. The host commits sase-core
first and writes its SHA into `sase-core-revision.txt` by itself, so do not edit that
file and do not wait for it.

## Step 2: qualify commands in the view's authored text

In `src/sase/memory/agents_view.py`, when the view shows another project, qualify the
`sase memory read` and `sase memory show` commands inside authored text: core notes, web
descriptors, reference and linked-repo descriptions, and task type text.

- Add the same `-p <ref>` that `MemoryCommands` uses. When a target has no working `-p`
  value, use its `(cd <checkout> && …)` form instead.
- Leave a command alone when it already has `-p` or `--project`, already sits in a
  `(cd …)` form, or names only home notes or home webs.
- Handle a command that wraps onto the next line inside its backticks.
- Do it once, when the view is built, so that Markdown, JSON and rich output agree. The
  recorded blob IDs stay those of the files on disk.
- `show AGENTS.md` for your own project stays unchanged, and so do raw views of repos
  without `sase/memory/`.

Notes read by name, such as `-p bob-cli docs.md`, still print their text as written.
Changing those is out of scope.

Keep the new code in `agents_view.py`. `commands.py` loads when the TUI starts, and the
startup footprint is only about 3.9 KB under its limit.

Extend the fixture in `tests/memory/test_memory_agents_view.py` with authored commands:
one plain, one wrapped, one that already has `-p`, and one for a home note. The existing
loop that pastes every printed command back must cover them. Add one sentence about this
to the `AGENTS.md` paragraph in `docs/reference/memory/memory.md`.

## Step 3: verify

- Run `just install-venv` so that the workspace uses the fixed core. Then time
  `HistoryService().timeline(...)` for `docs.md`, `decisions.md` and `AGENTS.md` in an
  opened bob-cli checkout, each under a 60-second limit. Every one must return. Reading
  the same blobs with a working drain takes 0.15 seconds.
- Read the bob-cli view once with `.venv/bin/sase memory read -p bob-cli AGENTS.md`. No
  command in it may lack `-p bob-cli`.
- Start the workspace TUI with `.venv/bin/sase screenshot`, select an agent that read
  bob-cli's memory (your own run after the read above, or `sase-27k.1.land`), and look
  at the picture. MEMORY must show `+bob-cli` rows, and WORKSPACES must show
  `memory read`. The Agents filter is saved between TUI runs, so clear it before you
  close the window.
- Run `sase tool run check` in sase. Do not run `just check-full`.

## Step 4: close the epic

Do this in the same turn as the code. Nothing here waits for a commit SHA, a push or CI.
Follow-up triage is finished and recorded in a note on `sase-27k.1`; do not repeat it.

1. Close the deadlock bead:
   `sase bead close sase-1mb --note "<what you changed and measured>"`.
2. Deploy the two changed skills only if the global `sase` can already run what they
   teach: `sase memory read -p bob-cli AGENTS.md -r "<why>"` must work with the `sase`
   on `PATH`, not with the workspace one.
   - If it works, run `sase skill init --dry-run` with that global `sase`, check that
     nothing is listed as `delete:`, then run `sase skill init --force`. Never deploy
     from the workspace `.venv`: it deletes three plugin skills (`sase-25l`).
   - If it does not work, skip the deploy and say so in the close note. `sase-1zg`
     already records what to deploy and when.
3. Run `sase bead epic-symbols sase-27k.1`. It listed nothing at planning time. Resolve
   anything that appears.
4. Record the return on the parent task **before** closing the epic, because `sase-27k`
   requires one:

   ```bash
   sase bead return sase-27k -o done \
     -s "Reads of other projects' memory are audited under the reader and shown with a +project chip" \
     -v "Open an agent that used another project: its MEMORY lane shows +project rows; sase memory log -p bob-cli lists the readers" \
     -e plan:202612/cross_project_memory_reads.md \
     -e research:202612/cross_project_memory_reads/cross_project_memory_reads__final.md
   ```

5. Close the epic:
   `sase bead close sase-27k.1 --note "<what you verified, plus the land agent's findings above>"`.
   Never use `--force`.
6. Run `just symvision`.
7. Set `status: done` in the frontmatter of the epic's plan file, at the PLAN path that
   `sase bead read sase-27k.1` prints.
8. Read `sase-27k`. It should have closed together with the epic. If it is still open,
   close it with `sase bead close sase-27k --note "<what you verified>"`. It has no
   parent, so the landing ends there.
