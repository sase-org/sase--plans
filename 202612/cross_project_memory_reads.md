---
tier: epic
title: Audited, visible reads of other projects' memory
goal: "An agent can read all of another project's memory, core notes included, with the
  `sase memory read -p` command it already knows. Each read is recorded once, under the
  agent that made it, and every SASE screen that shows memory reads says whose memory it
  was.

  "
decisions:
  view_name:
    ask: How should agents ask for another project's core memory?
    choices:
      agents_md:
        "`-p X AGENTS.md`: the name agents already reach for, but it prints less than
        the file"
      bare:
        "`-p X` with no selector: no filename to misread, but one more special form to
        learn"
    default: agents_md
    why: It batches with other selectors, and for sase-core it is literally the file
    answer: agents_md
  full_view:
    ask: Add a `-F/--full` option that prints another project's untrimmed AGENTS.md?
    default: false
    why: The file is on disk, and the view names everything it left out
    answer: false
  claude_autoload:
    ask: Stop Claude from auto-loading an opened repo's CLAUDE.md?
    default: false
    why: That load is the only safety net when an agent skips the audited read
    answer: false
  stray_logs:
    ask: File a task bead to clean up stray log folders such as `bryan` and `dotfiles`?
    default: true
    why: This epic stops new ones; deleting old audit logs deserves its own review
    answer: true
  reader_record:
    ask: Add the decision record "audit rows belong to the reader" to the decisions web?
    memory:
      - decisions:audit-rows-belong-to-the-reader
    default: false
    answer: true
phases:
  - id: core
    title: Carry and query the target of a memory read in sase-core
    depends_on: []
    size: medium
    description:
      "core: add the optional target fields to the memory-read wire, a query that
      returns every read of one project's memory, and the owning project on memory
      statistics."
  - id: quiet
    title: Stop the idle git rechecks in the MEMORY lane (sase-277)
    depends_on: []
    size: medium
    description:
      "quiet: recheck a note's history only when HEAD or the note file changed, so rows
      from a second repo do not add idle git processes; closes sase-277."
  - id: target
    title: Resolve which project and checkout `-p` means
    depends_on: []
    size: medium
    description:
      "target: make `-p` accept opened checkouts and `+name`, allow foreign core notes,
      refuse home notes with a working command, and put `-p` in every printed hint."
  - id: readers
    title: Teach the CLI and shared code to read targeted rows
    depends_on:
      - core
    size: medium
    description:
      "readers: parse the target fields, credit each read to the memory's owner, and
      update `sase memory log`, read reports and version lookups before any such row
      exists."
  - id: lanes
    title: Show whose memory was read in the TUI
    depends_on:
      - readers
    size: medium
    description:
      "lanes: add the `+project` chip to the MEMORY lane, clan view, Memory panel and
      Statistics, and pick the agent's log by its launch project."
  - id: record
    title: File each read once, under the reader
    depends_on:
      - quiet
      - target
      - lanes
    size: small
    description:
      "record: switch the write path so every row lands in the reading agent's log and
      names its target, with home notes credited to home."
  - id: view
    title: Print another project's rules through an audited, trimmed view
    depends_on:
      - record
    size: medium
    description:
      "view: let `sase memory read -p` print a project's own rules without the SASE text
      the agent already has, and record exactly what was printed."
  - id: prompt
    title: Ask for the read at the right moment and show misses
    depends_on:
      - view
    size: medium
    description:
      'prompt: make `sase repo open` suggest one audited command, show "memory not read"
      in the WORKSPACES lane, and update both skills.'
proposed_by: bbugyi200.athena.sase-27k.plan
proposed_with: claude/opus
parent_bead: sase-27k
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-29 13:13:37
status: wip
---

- **PROMPT:**
  [prompts/202612/cross_project_memory_reads.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/cross_project_memory_reads.md)

# Plan: Audited, visible reads of other projects' memory

## Outcome

`sase memory read -p <project>` already exists, is already audited, and agents used it
909 times across projects in December. This plan adds no new command. It fixes three
things around the existing one:

- **The read is filed where nobody looks.** The row goes to the log of the project that
  owns the note, so it never appears on the agent that made it.
- **The most important read is refused.** Another project's core notes and `AGENTS.md`
  cannot be read through the command, so agents `cat` the file and leave no record.
- **That `cat` repeats SASE text** the agent already has: about 45% of bob-cli's
  `AGENTS.md` and 83% of fleet's.

After this epic, an agent in `dev` sees this:

```console
$ sase repo open bob-cli -r "Change the capture queue"
bob-cli has project memory. Before reading or editing its files, run:
  sase memory read -p bob-cli AGENTS.md -r "<why>"
/…/sase/repos/external/projects/bob-cli
```

Bryan sees this on that agent. Times and counts are invented.

```text
MEMORY   3 reads · 4 files · 1 other project
  12:41:52  ◇ [1] +bob-cli  docs.md                          ≡ now
            ↳ The plan edits bob-cli docs
  12:41:07  ◇ [2] +bob-cli  AGENTS.md, roster:decisions      ≡ now
            ↳ Change the capture queue from a dev plan
  12:39:10  ◇ [3] cli_rules.md                               v7 ⟲ 1 newer
            ↳ Check short flags for the new option

WORKSPACES   2 opens
  12:40:58  ◆ +bob-cli   memory read 12:41
  12:44:20  ◆ +fleet     memory not read
```

## Rules every phase follows

1. **One row per read, in the reader's log.** The reader is the project the agent was
   launched for, never the current directory.
2. **The row stays readable by old code.** `schema_version` stays 3, and `kind` keeps
   its three values. Both parsers drop rows with an unknown version or kind, so a TUI
   that has not restarted would lose every new read, local ones included.
3. **Another project's memory wears its `+project` chip. Your own memory looks exactly
   as it does today.** Chips use the project's accent colour and its display name, never
   the directory key (`decisions:project-labels-never-keys`). No colour carries meaning
   alone.
4. **Every command SASE prints must work when pasted unchanged**, and must stay in the
   project it was printed for.
5. **No copies.** No copied notes, second log, second instruction bundle or index file.
6. **Shared rules live in sase-core** (`decisions:rust-core-required`): which reads
   belong to a project is decided there. Python keeps launch-environment lookups and
   rendering.

The row gains three optional fields, left out of the JSON when unset, as
`artifact_reads.jsonl` already does with `target_project`:

| Field              | Meaning                                                                                                                          |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| `project` (exists) | The reader's project name                                                                                                        |
| `target_project`   | Set only when the memory belongs to another project: its directory key, or the opened name for a repo that is not a SASE project |
| `target_kind`      | `project`, `linked` or `external`                                                                                                |
| `target_root`      | The checkout that was actually read                                                                                              |

### Why this order

The report files rows first and updates the screens with them. This plan teaches every
reader about targeted rows first (`core`, `readers`, `lanes`) and only then writes them
(`record`). No landed step shows a foreign note without its chip, checks its version in
the wrong repo, or drops reads from the owner's Memory panel. So the epic needs no
feature flag.

### Where the code adds to the report

The report's main claims hold. I reproduced the refusals and the hint that loses its
project, and recounted 1,286 cross-project rows. The code adds five things:

- The Agents tab picks its log from the agent's _workspace folder name_. For agents run
  from the home directory that is `bryan`, not `home`. The loader has to change with the
  writer, or those agents lose their reads.
- "Memory not read" would be false for every run made before this epic, because their
  reads sit in other logs. The marker therefore depends on a fact recorded at open time.
- The Memory panel has no read count today, only "Last audited read". The count is new.
- `-p <your own project>` reads the registered checkout today, not the agent's own. It
  should behave as if `-p` were left out.
- Web descriptors on disk hold their full roster even when the web loads it on demand. A
  view built straight from disk would print all 181 bob-cli decisions.

This plan builds the solution recommended by
`research:202612/cross_project_memory_reads/cross_project_memory_reads__final.md`. It
passes `decisions:corpus-before-mechanism`: the reads came first, and the machinery is
sized to them.

## Phase `core`: carry and query the target of a memory read in sase-core

All work is in the `sase-core` linked repo.

- In `crates/sase_core/src/audit_query.rs`, add `target_project`, `target_kind` and
  `target_root` to `MemoryReadWire` as optional fields that are skipped when empty, and
  read them in `memory_row_from_mapping`. Today that function drops unknown fields.
  Accept any `target_kind` string, so a later kind never hides a read. Keep
  `MEMORY_AUDIT_QUERY_WIRE_SCHEMA_VERSION` at 1, because Python requires an exact match.
- Add a query, bound as `memory_target_reads_query` beside `memory_audit_query`, that
  takes the projects directory, the target's keys and a `home` switch. It returns every
  read of that memory, newest first, once per id:
  - rows in the target's own log folders that name no other target
  - rows in any other log whose `target_project` is one of the keys
  - with `home` on, rows in any log whose `scope_origin` marks a requested target as
    home

  Accept several keys, because a renamed project has rows under its old folder too
  (fleet and tailnet). Check the raw bytes of the other logs before parsing any JSON.

- In `agent_stats/activity.rs`, group memory reads by owner and path, and return the
  owner key as an optional field on `AgentActivityCountWire`. The owner is
  `target_project` when set, home for a home note, and otherwise the log's project. The
  request's project filter keeps meaning "reads made by this project's agents".

Tests cover rows from schema 1 to 3 without the new fields, malformed fields, two keys,
a missing log, home rows, duplicate ids and the Python round trip.

## Phase `quiet`: stop the idle git rechecks in the MEMORY lane (sase-277)

The MEMORY lane rechecks each listed note with git every two seconds
(`_TIMELINE_STALE_S` in `src/sase/ace/tui/_memory_history_timelines.py`). Foreign rows
would add notes from a second repo and make that worse.

Read `sase-277` first and follow its fix direction: recheck only when a stat shows that
HEAD or the note file changed. Cover packed refs and linked worktrees when deciding
whether HEAD moved. A test must show that an unchanged repo starts no git process after
the first answer, and that a new commit or an edited note still updates the chip. Then
close `sase-277` with a note that names this work. If someone has already fixed it,
report that and change nothing.

## Phase `target`: resolve which project and checkout `-p` means

Add one resolver for `sase memory read` and `show` under `src/sase/memory/`. It returns
the target's key, display name, kind, checkout path, and whether this run opened that
checkout. Leave `resolve_memory_cli_project` alone for its other callers.

**The reader.** Add a function that returns the project the agent was launched for:
first from the run's artifacts path, then `SASE_AGENT_PROJECT_FILE`, then the current
directory. `resolve_finalizer_project_key` already uses this order, so share the logic.

**What `-p` accepts**, with or without a leading `+`:

1. Your own project behaves as if `-p` were left out.
2. A repo this run opened, by the name used to open it or any alias of that project. Use
   the checkout recorded in the run's own markers. Consult the read-only (observed)
   markers only when the run's own markers do not have it. If several observed checkouts
   still match, fail and list their paths.
3. Any other enabled project, from its registered checkout.
4. A linked repo that was not opened fails with the exact `sase repo open` command.

**What it prints.**

- A foreign core note can be read by name. The refusal stays for your own project.
- `-p` no longer falls back to home memory. The error names the note as a home note and
  prints the command that works, which has no `-p`. Few reads used this fallback.
- One helper builds every suggested command, so `-p <name>` appears in the on-demand web
  errors (`selector.py`), the descriptor errors (`_read_log_paths.py`), roster footers
  (`selector_render.py`), and the Children and Linked References sections. A link to a
  home note prints without `-p`. Foreign core notes are no longer described as "already
  in your context".
- For another project, the first line names it and says which checkout was used: the one
  you opened, or the registered one.

Until `record` lands, `read` refuses a target that is not a registered project, so that
no stray log folder appears. `show` accepts it. `record` removes that check.

Tests run every printed command back through the parser and resolver. They also cover
different text in the opened and registered checkouts, and the
`(cd <path> && sase memory read …)` form, which keeps working.

## Phase `readers`: teach the CLI and shared code to read targeted rows

Move `sase-core-revision.txt` past the `core` commit first
(`just ratchet-core-revision`).

- Add the three fields to `MemoryReadEvent` and to both parsers (`_read_log_events.py`
  and `_read_log_query_facade.py`). Leave empty fields out when writing. Nothing sets
  them yet.
- Add small shared helpers for "who owns this target" and "is this read foreign", so
  that no screen works it out for itself.
- Wrap the new core query. Pass every known key of a project, old folders included.
- Extend the per-path summary with the number of reads from other projects, a count per
  reading project, and the last reader's project. Credit home notes to home.
- Switch `_read_summaries_for` in `memory_panel_catalog.py` to the target query. Loading
  must be no slower than today on the real sase log (about 30,000 rows). Measure it.
- **`sase memory log`** gains `-p/--project`. It shows reads of that project's memory by
  any agent. When the project's own agents read other projects, a second table, "Reads
  of other projects", follows. `--id` finds rows in either table. The JSON output only
  gains keys.
- **Read reports** (`memory_read_report.py`) resolve from `target_root`, then
  `target_project`. The replay command keeps `-p` with the target's name.
- **Version lookups** (`scope_for_event`) use the same order, and home scope for home
  notes.

Tests use hand-written targeted rows. Rows without the new fields must render exactly as
today.

## Phase `lanes`: show whose memory was read in the TUI

Read `tui.md` and its performance note first. Build one chip helper and use it
everywhere. It takes the accent from the in-memory project catalog and never touches
disk. A linked or external repo that is not a SASE project keeps its `▣` or `◆` mark
beside its name.

| Surface                  | Change                                                                                                                                                                                                    |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Log choice               | `ace/tui/memory_reads.py` and `_audit_log_paths` use the agent's launch project. When the old folder-name rule points to a different log that exists, read that one too, so older agents keep their rows. |
| MEMORY lane              | The chip goes before the selector. When space is short, shorten the path and never the chip. The header adds `1 other project` when there is one, and counts same-named files in two projects separately. |
| Clan view                | Group by owner and path, so two projects' `cli_rules.md` stay apart.                                                                                                                                      |
| Memory panel cards       | Add a `Reads` row: `57 · 15 from other projects (+dev 9, +sase 6)`. Put the reader's chip on "Last audited read". Apply both to note, web and `AGENTS.md` cards.                                          |
| Statistics, top memories | Name the owner on every row in the all-projects view, and only on other projects' rows in a single project's view.                                                                                        |

Add PNG snapshots for a lane with mixed rows, a narrow lane, a clan with two same-named
notes, and a card with foreign reads. Update goldens with targeted
`just fix-tui-screenshots -- <selectors>` runs and inspect the differences. Existing
goldens without foreign reads must not change, except for the new `Reads` row and the
Statistics labels. Update `docs/reference/tui/agents-main-deck.md`.

## Phase `record`: file each read once, under the reader

- `build_memory_read_event_for_view` and `append_memory_read_event` take the reader from
  the new function. `project` keeps holding the project name, as today. The log is
  chosen by the reader's key.
- Set the three target fields when the target is not the reader's project. Set
  `scope_origin` for flat notes too, so a home note is credited to home.
- Keep the order: record first, then print. If the row cannot be written, print nothing.
- Remove the temporary check from `target`.
- The Memory panel's strand preview uses the same builder without an agent environment.
  It must still file under the panel's own project.
- Do not migrate old rows. The owner still sees them. They stay missing from old agents.

Tests:

- A `dev` agent reading `-p bob-cli docs.md` adds one row to dev's log and none to
  bob-cli's. The row appears in that agent's lane and on bob-cli's note card.
- The same read from the workspace root, from inside the opened checkout and from the
  home directory files under `dev` each time. No new project folder appears.
- A failed write prints nothing.

Update `docs/reference/memory/memory.md`.

> [!decision] reader_record
>
> Add the strand `decisions:audit-rows-belong-to-the-reader` with `/sase_memory_write`,
> then run `sase memory init`. It states the claim, the rejected alternatives (the
> target's log plus an index for the reader, and two rows), the cost (owners need a
> lookup across logs) and what would reopen it.

> [!decision] reader_record = no
>
> Make no memory change.

## Phase `view`: print another project's rules through an audited, trimmed view

> [!decision] view_name = agents_md
>
> `sase memory read -p bob-cli AGENTS.md -r "<why>"` prints the view, and `AGENTS.md`
> batches with any other selector.

> [!decision] view_name = bare
>
> `sase memory read -p bob-cli -r "<why>"` with no selector prints the view. `selectors`
> becomes optional only together with `-p`. Use this form in every hint, skill and
> screen below. The audit row still records `AGENTS.md`.

**What it prints**, in this order, with every command carrying `-p`:

1. A line naming the project and checkout, then a line listing what was left out.
2. The project's own linked repos.
3. Its core notes, in full.
4. Its reference notes, as an index with their "read when" text.
5. Its webs, as that project's own agents get them at launch: the descriptor, plus the
   roster or its on-demand pointer (`decisions:rosters-load-on-demand`).
6. Its custom task types, if any.

**What it leaves out** is decided by origin, never by comparing text: the notes listed
by `generated_memory_note_relative_paths`, and the standard task types. The result is
then the same for every reader. If a project overrides the template for its generated
`sase.md`, that note counts as authored and prints in full.

Build it from `collect_memory_root_units` and the helpers `instructions/compile.py`
uses, reading only the target checkout. It is a view and not an instruction bundle, so
`decisions:instructions-per-invocation` and `decisions:readable-agents-md` are
unaffected.

- A repo without `sase/memory/`, such as `sase-core`, prints its `AGENTS.md` unchanged.
- For your own project, `read` refuses ("already in your instructions") and `show`
  works.
- JSON and rich formats work.
- The row uses `kind: "note"` and `canonical_path: "AGENTS.md"`. It records the blob ID
  of the file and of every note printed.

> [!decision] full_view
>
> Add `-F/--full` to `read` and `show`. It prints the file unchanged and is valid only
> with the view. The "left out" line names it.

> [!decision] full_view = no
>
> Add no option. The "left out" line is enough.

A fixture project proves that every authored core note, reference entry, web, linked
repo and custom task type appears, and that no generated note does. The bob-cli view
should be about 8 KB, down from 14.6 KB.

## Phase `prompt`: ask for the read at the right moment and show misses

**`sase repo open`.** Replace today's two stderr instructions with the one command shown
under Outcome. Stdout stays exactly the path.

- Say nothing when the repo has neither authored memory nor an `AGENTS.md`.
- For a repo opened by provider ref that is not a SASE project, add that its `AGENTS.md`
  is reference material about that repo and does not override the agent's own
  instructions.
- Outside an agent run, `sase memory read` is not available. Keep naming the file there.

**WORKSPACES lane.** Record in the open marker, for owned and read-only opens, that the
agent was given that command. Show the marker only on opens that carry this fact. Older
runs, inherited opens and repos without memory then stay silent.

- Show `memory read 12:41` when any of the run's loaded reads, not just the five visible
  ones, came from that checkout or project. Otherwise show `memory not read`.
- Turn it amber only when the run also changed that repo.
- If the read list is full (50) and has no match, show nothing rather than guess.

This only displays. Nothing blocks the agent.

**Skills.** Edit the sources in `src/sase/macros/skills/`:

- `sase_memory_read.md`: mention other projects in the description, so the skill also
  triggers for questions about a project nobody opened. Explain the view and foreign
  core notes. Drop the `cd` form and the claim that core memory cannot be read.
- `sase_repo.md`: replace "read that file" with the one command.

Update `docs/reference/agents/workspaces.md` and `docs/reference/memory/memory.md`, and
add PNG snapshots for the three marker states.

> [!decision] claude_autoload
>
> Also have the Claude adapter pass `claudeMdExcludes` for instruction files under
> opened repos. Confirm on the installed Claude CLI that the opened repo's file no
> longer loads and that the agent's own instructions still do.

> [!decision] claude_autoload = no
>
> Leave Claude's loading as it is.

## Verification

Each sase phase finishes with `sase tool run check`, and `core` runs the same command
inside `sase-core`. TUI phases also run their targeted snapshots. Regenerate the CLI
reference with `just fix`. Do not run `just check-full`.

## Landing

The land agent:

1. Runs one real pass: open bob-cli from another project, read the view and one note,
   then check the agent's MEMORY and WORKSPACES lanes, bob-cli's Memory panel and
   `sase memory log -p bob-cli`. Also read `sase-core` through the view.
2. Deploys the two skills from the landed tree with `sase skill init --force`.
3. Files a task bead through `/sase_new_task` to measure the result two weeks after
   release. Count direct opens only.

   | Measure                                                        | Now |    Target |
   | -------------------------------------------------------------- | --: | --------: |
   | Runs that commit in another project with an audited read of it | 80% |       95% |
   | Runs that open its `AGENTS.md` by hand                         | 31% | under 10% |

   If the first target is missed, the next step is a one-line reminder before the final
   turn.

4. Records the return for `sase-27k` **before** closing this epic, then closes
   `sase-27k`:

   ```bash
   sase bead return sase-27k -o done \
     -s "Reads of other projects' memory are audited under the reader and shown with a +project chip" \
     -v "Open an agent that used another project: its MEMORY lane shows +project rows; sase memory log -p bob-cli lists the readers" \
     -e <this plan's plan: ref> \
     -e research:202612/cross_project_memory_reads/cross_project_memory_reads__final.md
   ```

> [!decision] stray_logs
>
> The land agent also files a task bead for the leftover log folders (`bryan`, `bob`,
> `bob-mac-capture`, `bob-plugins`, `dotfiles`, `project`). It should merge or archive
> their rows, not just delete them.

> [!decision] stray_logs = no
>
> File nothing. The folders stay as they are.

## Out of scope

- A new command, open IDs, or one call that spans several projects.
- Blocking agents that skip the read.
- Hints when an agent reads another project's bead or artifact.
- Moving old rows to the reader's log.
- `sase-1mw`, which covers read reports that show current text instead of the text read.
