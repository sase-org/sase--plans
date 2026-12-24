---
tier: epic
title: Carry a Bob task's links onto its bead
goal: "Every `bob` bead shows the tasks its Bob task is linked to, in Bob's own words. A
  linked task with a bead becomes a working bead link, one without a bead is copied when
  it has more than a title, and links added later still arrive.

  "
decisions:
  public_titles:
    ask: May a public bead show linked tasks that have no public bead of their own?
    default: true
    why:
      Most bob beads are public, and each linked task must first pass the privacy rule
    answer: true
  snapshot_rule:
    ask: When should a linked task without a bead get its own file?
    choices:
      with_content:
        Only when it has more than a title; otherwise its line says everything
      always:
        Every such task gets a file, as first written; most would only repeat the title
    default: with_content
    why: 14 of the 19 linked tasks without a bead are only a title
    answer: with_content
  label_field:
    ask: Should SASE links also store Bob's label in a field of its own?
    default: false
    why:
      No labelled link joins two beads today, and the link's reason already shows the
      label
    answer: false
  interrupt_agent:
    ask: Should a linked task added mid-run make the running agent stop and read it?
    default: false
    why:
      A linked task is context, and a bead note still reaches the agent when it matters
    answer: false
phases:
  - id: page-links
    title: Bead pages and link checks understand other projects' beads
    depends_on: []
    size: medium
    description:
      "page-links: in sase, link another project's bead to that project's page, and stop
      the link health check calling such links dangling."
  - id: bob-json
    title: Bob reports link labels and reads archived tasks
    depends_on: []
    size: medium
    description:
      "bob-json: in bob-cli, add each link's label, sentence, and mention marker to the
      request JSON, and read and link archived tasks without making them writable."
  - id: bead-links
    title: Linked tasks with beads become bead links
    depends_on:
      - page-links
    size: medium
    description:
      "bead-links: in sase-bob, gather linked tasks, apply the privacy rule, and write
      bead links that work across projects and never replace an existing one."
  - id: section
    title: The Linked Tasks section
    depends_on:
      - bob-json
      - bead-links
    size: medium
    description:
      "section: in sase-bob, replace the Related block with a Linked Tasks section, show
      task titles instead of note names, and preview both in sase bob mirror."
  - id: snapshots
    title: Copies of linked tasks that have no bead
    depends_on:
      - section
    size: medium
    description:
      "snapshots: in sase-bob, attach a Markdown copy of each linked task that has no
      bead and more than a title, without ever holding a dispatch."
  - id: late-links
    title: Links that arrive after dispatch
    depends_on:
      - bob-json
      - snapshots
    size: medium
    description:
      "late-links: in sase-bob, check tracked tasks hourly for new links until three
      days after the run ends, and report the check in sase bob doctor."
proposed_by: bbugyi200.athena.research.sase-24k.plan
proposed_with: claude/opus
parent_bead: sase-24k
decided_by: reviewer
decided_via: tui
create_time: 2026-12-24 10:21:56
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_task_link_mirroring.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_task_link_mirroring.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                       | Why                                                                             |
| ------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| derives-from | [research:202612/bob_task_link_mirroring/bob_task_link_mirroring__final.md][1] | The lead report whose design, requirement changes, and phasing this plan adopts |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/bob_task_link_mirroring/bob_task_link_mirroring__final.md

<!-- sase:links:end -->

# Plan: Carry a Bob task's links onto its bead

## What this delivers

A `bob` bead gains a **Linked Tasks** section and real bead links. The first row below
is `sase-24k` itself. The others are invented.

```text
LINKED TASKS
  Other tasks, for context. They are not part of this one.

  this task — mentions → “Start requiring that all task relation labels have a description!”
    in progress · bead:bob-cli-15m

  “Show label sentences on hover” — implemented by → this task
    The other task does everything it asked for.
    done

  “Group links by label” — extended by → this task
    Its own work is done; the other task takes it further.
    ready · snapshot: linked-group-links.md

  1 more linked task is private and is not shown.

LINKS (1)
  ↔ related · bead:bob-cli-15m
    sase-24k — mentions → bob-cli-15m
```

This follows the lead report,
`research:202612/bob_task_link_mirroring/bob_task_link_mirroring__final.md`.

## Changes to the original request

| You asked for                                 | This plan                                                                                                |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Better SASE relation labels, if necessary     | No new relations. Bob's label and its sentence are shown as text. `label_field` adds a field if you want |
| A snapshot file for every task without a bead | One line for every linked task, and a file when it has more than a title (`snapshot_rule`)               |
| Not mentioned                                 | New links are picked up until 3 days after the run ends. 17 of 26 links arrived after dispatch           |
| Not mentioned                                 | Links inside the title, requirements, and notes count too. Your own example is one                       |
| Not mentioned                                 | A linked task shows only where it could have been dispatched itself                                      |
| Not mentioned                                 | A linked task can never hold or fail a dispatch                                                          |
| Not mentioned                                 | Links are followed one step only                                                                         |

**Approving this plan changes a written privacy rule.** `bob-contracts.md` in sase-bob
says a linked task's title never reaches the bead. It will, when the task passes the
[privacy rule](#privacy-rule).

## Where the code differs from the report

1. **Bob reports a link to an archived task as `missing`.** That was 9 of the 31 managed
   link targets on the bead tasks Bob can read today. Reading an archived task directly
   is not enough, so `bob-json` also resolves links into `done/`.
2. **The ledger's address goes stale when a task is archived.** The agent note's `task`
   field is kept up to date by Bob, so the late check reads that instead.
3. **Two recovery checks reject a bead that gained a file, not one.** Besides
   `draft_manifest_matches`, `verify_recovered` in `store.py` fails for a text-only
   task.
4. **The snapshot note can be written in the same commit as the bead.** `draft_in_store`
   already creates the bead and its links in one mutation. That removes the crash window
   the report worried about.
5. **A copied task does not list its own links by title.** Those tasks are a second step
   away, and nothing would have checked them against the privacy rule.
6. **Bob does not need to send the inverse label.** Every row reads from the side that
   holds the link, so nothing would use it.
7. **The report's one large phase is split in two**, so no phase needs its own planning
   round.

Confirmed as reported: `_draft_links` passes `bead:<id>` to `project.show`, which
accepts only `<id>`, and the error is swallowed. The redo path calls the mirror without
the ledger. Labels never reach Bob's JSON.

## Shared contract

Every phase uses these names and rules.

### What Bob adds

All fields are additive and left out when empty. `schema_version` stays 3.

| Field               | Where                                     | Meaning                                                                                     |
| ------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------- |
| `label`             | `relations[].targets[]`                   | The label as stored. On `linked-from` it is the other task's label, read from its side      |
| `label_description` | `relations[].targets[]`                   | The label's one sentence, when it has one                                                   |
| `mention`           | `relations[].targets[]`                   | `true` for a generated `💬 mentions` entry, which never has a `label`                       |
| `archived`          | any link target, and a targeted `request` | `true` when the task is in a `done/` archive. Such a `request` always has `eligible: false` |

sase-bob must work without any of these. It then names the kind of link and shows no
label.

### How a link reads

The task that holds the link is always on the left.

| Bob has                                       | Row                                     |
| --------------------------------------------- | --------------------------------------- |
| Links with a label, or without one            | `this — <label> → other`, or `links to` |
| Linked From with a label, or without one      | `other — <label> → this`, or `links to` |
| Depends On                                    | `this — depends on → other`             |
| Blocks                                        | `other — depends on → this`             |
| A link in the title, a requirement, or a note | `this — mentions → other`               |
| Linked From marked as a mention               | `other — mentions → this`               |

Each linked task gets one row. When several links join the same pair, a labelled link
wins, then a dependency, then a plain link, then a mention. A link to the task itself is
skipped. Only links to tasks count. A managed line that names a whole note keeps a plain
row with the note's name, under today's rules.

### Bead link rules

- **Relation.** `A — implemented by → B` is stored as `B implements A`, and
  `A — superseded by → B` as `B supersedes A`. Everything else, including dependencies,
  is `related`.
- **Directed links need the source bead's store.** When `B` is in another project, `A`'s
  side stores `related` with the same words, and `B`'s own check stores the directed
  link.
- **Reason.** `<left bead> — <label> → <right bead>`, then the label's sentence. It
  names both beads because SASE shows one reason on both. Cut the sentence, never the
  IDs, to fit 240 characters.
- **Origin** stays `derived`.
- **Never touch an existing link.** `related` has one stored copy per pair in a store,
  and a second write replaces its reason and origin. If either bead already links the
  other with any curated relation, write nothing. For a bead in another store, only this
  bead's own links are checked.
- **Write only to the bead's own store.** Each bead's own check records its own side.
- `derives-from` and `sase bead dep` are not used. The first is redo history, and Bob
  already decides when a task is blocked.

### Privacy rule

A linked task appears on a bead only if it could have been dispatched to that bead's
project itself. Read the linked task with `request_for_task`, then:

1. Run `scan.qualify_exposure` on it with the bead's own route and saved visibility.
2. On a public bead, also run `scan.route_request`. Hide the task unless it routes to
   one project whose bead store is public.
3. On a public bead, hide a linked bead whose agent note does not say
   `visibility: public`.

The rule covers the row, the bead link, the copy, and any title or bead ID shown inside
the task's own text. Hidden tasks are counted and never named. A task that cannot be
read is counted as unreadable.

> [!decision] public_titles = no A public bead shows only linked tasks that have a
> public bead. It counts the others as not shown and gets no copies of them.

**Raw links stop all intake.** Harvest scans every prose field with `leaks_links`, and
one match trips intake off. Run `leaks_links` on every row, reason, and file before
using it. Leave out and count anything that fails.

### Never in the way

Gathering linked tasks may fail, time out, or be refused at any step. The bead is still
drafted without that part. No linked task adds a hold reason, and no failure names vault
text.

### Off switch

`bob_sase.linked_tasks.enabled`, on by default. Off means no bead links from Bob, no
section, no copies, no late check, and link text as Bob displays it. `bead-links` adds
the switch, and each later phase puts its own part behind it.

## Phase: page-links (`sase`)

- `HostedArtifactLinks._resolve` in `src/sase/sdd/hosted_artifact_links.py` sends every
  bead to the current project's page. Find the owning project from the ID's prefix with
  `sase.bead.cross_project`, and use that project's beads repository. Look each project
  up once per resolver, so a full page refresh still runs git a constant number of
  times.
- When the owner is unknown, disabled, or has no hosted beads repository, show the bead
  ID as plain text. A wrong link is worse than none.
- Pages must come out the same on every machine. Use only recorded project facts, never
  whether a clone happens to exist locally.
- `dangling_refs` in `src/sase/artifact_cli/_link_health_refs.py` checks a bead only
  against the local store. Check another project's bead against that project's store,
  and skip it when that store cannot be read. A missing bead in the local store is still
  dangling.
- Tests: a local bead, another project's bead, an unknown prefix, an unreadable store,
  and a page whose local links are byte-for-byte unchanged.

> [!decision] label_field = yes Also add an optional `label` to bead links in
> `sase-core` (stored link, event, and binding), pass it through `BeadProject.add_link`,
> and show it in place of `related` in the CLI, bead pages, and TUI. An older sase must
> still load the bead. Move the `sase-core-revision.txt` pin past that commit.
> `bead-links` then fills the field when the installed sase has it.

## Phase: bob-json (`bob-cli`)

- **Labels.** `Vault::relations` in `src/native/agents/requests/targets.rs` reads only
  the links on a managed line. Take each entry's label and mention kind from
  `task_relations::parse`. Take the sentence from the label journal (`relation_labels`),
  without scanning the vault for the label catalog. A malformed line keeps today's
  output.
- **Archived tasks.** When no live note matches, `requests --task` and link targets also
  look in the `done/` archives. A live note always wins. List the archives at most once
  per command, and only after a live lookup misses.
- **Still read-only.** `requests` without `--task` never lists archived tasks. `anchor`,
  `bind`, `refuse`, and every other writer refuse them exactly as today.
- Digests must not change for any live task.
- Epic `bob-cli-15m.1` is still writing label sentences. Build on what is on master.
- Update `docs/agents.md` and `docs/reference/json-outputs.md`. Run
  `sase memory read -p bob-cli docs.md cli_rules.md` first. Never edit the version or
  changelog (bob-cli `decisions:bob-cli-releases-ride-a-daily-train`).
- Tests: labels in both directions, a label without a sentence, a mention, a malformed
  line, an archived task by path and by note name, a link to an archived task, the same
  block ID live and archived, and each writer refusing an archived task.

## Phase: bead-links (`sase-bob`)

- Add one module, for example `src/bob_sase/linked_tasks.py`, that gathers the linked
  tasks for one request: collect targets from the managed lines and inline parts, find
  beads, read each task, apply the privacy rule, and return plain data. Rendering stays
  free of IO.
- **Find beads with `bob agents list`.** Match a target's `agent_stems` to notes that
  have a `bead`, on any machine. With several, use the newest generation (`next` is
  empty). Fall back to the local ledger for a bead drafted moments ago. One list call
  per pass is enough.
- **Fix the lookup.** `_ensure_related_link` must handle `bead:<id>`, tell "not in this
  store" apart from a real error, and still write a link to a bead in another project.
- Use the gathered beads for `(bead:<id>)` in the task text, in place of
  `bound_beads_from_ledger`. Pass them on the redo path in `reactions.py`, in
  `claim.py`, and in `sase bob mirror`.
- Handle at most 20 linked tasks per bead.
- Tests must build links with `_draft_links`, so they cannot pass on a shape production
  never sends. Cover both directions of `implemented by` and `superseded by`, a
  hand-made `related` link that keeps its reason from either side, another project's
  bead, a redo of a bead that has `implements` links, a private linked task on a public
  bead, and a failing `bob agents list`.
- Update the link rules in `docs/bob-contracts.md`, plus the config docs and
  `default_config.yml`.

This phase is useful alone: the bead links start working.

## Phase: section (`sase-bob`)

- Add a `linked_tasks` section field to `task_type_spec`, labelled **Linked Tasks**,
  after Instructions, with `quoted_data`. Add it to `PROSE_FIELDS` so harvest scans it.
  Leave it out when there is nothing to show.
- Render rows as in [What this delivers](#what-this-delivers): the link, the label's
  sentence when there is one, then the lane and the bead. Render the title through the
  existing bead renderer, never from the raw `title`. End with the counts of tasks that
  are private, unreadable, or over the limit.
- Remove the `Related:` block from the task text.
- In the task's own text, a link that Bob labels only with its note's name shows the
  linked task's title instead, if that task passes the privacy rule. An alias Bryan
  wrote still wins.
- Keep linked tasks out of the mirror digest: compute it from the text with plain link
  names. Digests stored before this release will differ once. Only `sase bob mirror`
  shows them.
- The worker instructions gain one line: linked tasks are context, not scope, so open
  one when it bears on the work. An older sase without sections gets the rows quoted in
  the description, as the other sections do.
- `sase bob mirror` prints the section, and adds `linked_tasks` to its JSON.
- Tests: every row of the wording table, titles with `[[`, `http://`, and backticks,
  each count, a bead without links that is byte-for-byte what it was apart from
  `Related:`, and an older bob without the new fields.
- Rewrite the Related rules in `docs/bob-contracts.md` and `docs/dispatch.md`.

## Phase: snapshots (`sase-bob`)

- Copy a linked task when it has no bead and has rows or media. Name the file
  `linked-<block-id>.md`, with a number added when two share an ID.
- The file starts with “Context only. This is a copy of another task and may be out of
  date.” The existing bead renderer writes the rest. Name media as not copied, keep link
  text as Bob displays it, and leave out the task's own managed lines. The linked task's
  holds are ignored.
- Upload and confirm the files before the bead is created. Name a file in its row only
  once it is confirmed. Files take the bead's own audience.
- Add the files as a second note, in the same store commit as the bead, starting with a
  fixed first line. On a text-only task it is the bead's first note, so recovery must
  recognise that line: `draft_manifest_matches` and `verify_recovered` compare only the
  task's own attachments and ignore this note.
- Limits: 8 files per bead and 32 KB per file. Past either one, the row stays and says
  the task was not copied.
- Dispatch, redo, and `sase bob claim` all get this. `sase bob mirror` lists the planned
  files and uploads nothing.
- Tests: a crash after the commit, a linked task that changes before the retry, a
  refused or failed upload, both limits, a redo of a bead with copies, and a task that
  has both its own image and a copied link.

> [!decision] snapshot_rule = always A linked task that is only a title gets a file too.

## Phase: late-links (`sase-bob`)

- At the end of harvest, at most once an hour, re-read every request with a bead, from
  dispatch until 3 days after its run ended. Use the agent note's `task` and `ended_at`.
  Skip dropped requests. It runs whether intake is on or off.
- Only add. Never edit or remove a link, row, or file.

| New link           | While the agent is running | Otherwise                                            |
| ------------------ | -------------------------- | ---------------------------------------------------- |
| Target has a bead  | Add the bead link          | Add the bead link                                    |
| Target has no bead | Wait                       | Add one “Linked since dispatch” note, with any files |

- Bead links never make an agent read anything, but a note does
  (`decisions:live-bead-not-snapshot`). Write the note under
  `bead_event_origin("bridge")`.
- When a target gets a bead later, add the link and keep the earlier copy.
- Remember what each bead already has in a new ledger table (schema v13), without
  titles. The same task must match after archiving, which changes its path but normally
  keeps its block ID. Drafts record their targets there too.
- A bead drafted before this phase gets bead links only, so the release does not add a
  note to every old bead.
- Open a bead store only when there is something to write. Stop after 30 seconds and
  continue on the next tick, because the tick holds the ledger lock.
- `sase bob doctor` reports the last check, the beads watched, and the links and notes
  added or failed.
- Tests: each cell of the table, a second pass that writes nothing, the 3-day edge, an
  archived source and an archived target, a run past the time limit, and a failed write
  that is retried.

> [!decision] interrupt_agent = yes Add the note at once, even while the agent runs. The
> agent must then read it before it can finish.

## Checks

- In sase, read `lint_and_test.md` and run `just check` through `sase tool run check`.
  In sase-bob and bob-cli, run `sase tool run check`.
- From `section` on, also run sase-bob's `just e2e` with a debug `bob` built from
  bob-cli master.
- No phase edits the vault or installs anything globally.

## Landing

The land agent checks the whole feature on current master in all three repositories:

1. `sase bob mirror 'sase_bob.md#^bob-task-link-mirroring'` shows the linked task's
   title and `bead:bob-cli-15m`.
2. A public bead whose task links to a private or email task shows only the count.
3. A linked title containing `[[` does not turn intake off.
4. A linked task that is missing, too large, or fails to upload still lets the bead
   dispatch.
5. A hand-made `related` link keeps its reason after both beads are checked twice.
6. The two project pages for a cross-project link each open the other bead.

If the dispatch host already runs the new code, also confirm that `sase-24k` gained its
link to `bob-cli-15m` with no manual step. If not, say so and leave that check to Bryan
in the return.

Then, **before closing this epic**, record the sponsoring bead's return:

```bash
sase bead return sase-24k -o done -s "<concise summary>" -v "<verification>" \
  -e <plan-ref-or-URL> \
  -e research:202612/bob_task_link_mirroring/bob_task_link_mirroring__final.md
```

Close this epic next. SASE normally closes `sase-24k` with it, because the bead has
`close_on_delegated_child`. If it is still open, run
`sase bead close sase-24k --note "<what was verified>"`.

## Not in this plan

- New SASE relations. An older sase refuses to load a bead whose history has an unknown
  one, so each would need every machine upgraded first. Revisit once about ten labelled
  links join two beads.
- Writing to the other project's bead store, or creating beads for linked tasks.
- Linked tasks in `#bob(...)` prompts, which already show each link's address.
