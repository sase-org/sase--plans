---
tier: tale
title: Merge "Future Work" into "How I use SASE" in the v1 blog draft
goal:
  The Bob Task Events beat and its three folds close section 2 of the post, section 5 is
  gone, every check passes, and the bob-cli-xs migration knows its new baseline. No
  prose is written.
size: medium
decisions:
  timing:
    ask: When should the merge happen, relative to the bob-cli-xs migration?
    choices:
      now: As soon as this is approved, unless a migration phase is already running
      after_epic: Only after bob-cli-xs.13 closes, through the new prose-album commands
    default: now
    why: The migration reads the arrow lines, so it simply picks up the new layout.
    answer: now
  presentation:
    ask: How should the writing cue tell you to format this beat?
    choices:
      prose: Ordinary closing paragraphs; a box is the backup if it reads badly
      callout: One open note box; you can't draft it until sase-1xw is fixed
    default: prose
    why:
      This beat is the point of the example, and a box tells readers they can skip it.
    answer: prose
  goals_fold:
    ask: Keep Goals in this beat, as one clause that is first to go if it runs long?
    default: true
    why:
      It's an honest admission that costs one clause. Cutting it now also changes the
      counts.
    answer: true
  cancel_review_task:
    ask:
      Cancel the sase_pre_blog task "Review all post-blog tasks for the Future Work
      section"?
    default: true
    why: The section it feeds will no longer exist.
    answer: true
  launch_stat:
    ask: What should the cue say about the share of launches that point at a Bob task?
    choices:
      remeasure: Use it only after re-measuring on both apollo and athena
      drop: Leave the number out of the post entirely
    default: remeasure
    why: The trend is a good receipt, but it was measured on one machine only.
    answer: remeasure
proposed_by: bbugyi200.apollo.research.98.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-13 19:41:45
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                    | Why                                                                                                 |
| ------------ | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/future_work_merge_into_how_i_use/future_work_merge_into_how_i_use__final.md | Lead research report whose "build now" recommendation and requirement changes this plan implements. |

<!-- sase:links:end -->

# Plan: Merge "Future Work" into "How I use SASE"

This does `^merge-future-into-how-i-use` in `~/bob/sase_blog_v1_draft.md`. The four
Future Work records move to the end of section 2, after the worked example. The empty
`## 5. Future work` section goes away, and the last two sections become §5 and §6.

It's a structural change only. Section 2 keeps its `TODO`, and Bryan writes the beat
himself.

The research report
(`research:202612/future_work_merge_into_how_i_use/future_work_merge_into_how_i_use__final.md`)
said to build this now, and this plan follows it except where noted below.

## Where this differs from the task as written

These come from the report:

1. **Only one beat moves.** `bob_task_events` stays the anchor and keeps its three
   folds. No record changes role or host.
2. **At most one callout, not one per item.** See the `presentation` decision.
3. **"In parallel with bob-cli-xs" has a limit.** Phases 1–11 only change code, so
   overlap is fine. Phases `.12` and `.13` edit this same album and post, so this work
   must never overlap with them.
4. **The earlier decision is replaced on the record.** On Dec 8 you chose
   `future_work_shape = promote_in_future`. The new notes say so and say how to undo it.
5. **A few stale cues get fixed along the way** (step 5).

## Where the live state corrects the report

- **The epic is running, on athena.** The report saw no `bob-cli-xs` agents because
  `sase agent list` only shows the local machine. On athena, `.1` was running, `.2` was
  closed, and `.12` was queued behind `.3`–`.6`. The safe window could close within
  hours of 2026-12-13 evening, so the check must cover both machines.
- **There is a second safe window.** `.13` also waits on slower plugin phases. Between
  `.12` closing and `.13` starting, the merge is safe by Route B below.
- **The migration will copy our notes.** It fills each record's new `placement` field
  from the record's `Job:` line or "to …" phrase. The current phrases say "the Future
  Work beat", so each new note needs a fresh `Job:` line of at most 140 characters.
- **There is no "sitting 9" to drop.** That schedule isn't in the vault, so this plan
  has nothing to edit. Skip any Dec 19 Future Work dictation session you had planned.
- **`sase bead note` has no `-P` flag.** Use the full bead ID; it finds the right
  project.

I rehearsed Route A on a scratch copy of the vault, then deleted the copy. It ended with
75 records, 71 arrow lines, 14 sections and 0 errors. The post's diff was only the moved
lines, the removed section and two renumbered headings.

## Rules

- Change records and the album only through `bob`. Do a dry run (`-d`) before each
  write.
- Edit `sase_blog_contents.md` by hand only for step 4. Don't write or reword any prose.
- Don't change any `claim:`, and don't mark any record `placed`.
- Make the writes in steps 2–4 back to back. Other phases run live checks on this album.
- Nothing in the sase repo changes. Keep scratch files in a temp directory.

## Step 1: Check that it's safe

Run `bob vault-sync`, then check all of these:

- `grep '^prose:' ~/bob/sase_blog_zettel.md`
- `sase agent list -j` here, **and** `ssh athena 'zsh -lc "sase agent list -j"'`. Look
  at every agent whose name starts with `bob-cli-xs.12` or `bob-cli-xs.13`.
- `sase bead read` for both beads. Only `CLOSED` means anything; they have shown
  `IN_PROGRESS` since launch.
- `bob albums sync -d` reports everything current, and `bob albums check` and
  `bob records check` report 0 errors.

| What you find                                                  | What to do                    |
| -------------------------------------------------------------- | ----------------------------- |
| No `prose:` line, and `.12` and `.13` are both still `WAITING` | Route A                       |
| `.12` is closed and `.13` is still `WAITING`                   | Route B                       |
| `.13` is closed                                                | Route B; arrow lines are gone |
| `.12` or `.13` is past `WAITING` but not closed                | Wait                          |
| athena can't be reached, or the evidence disagrees             | Wait                          |

**To wait,** change nothing and use `/sase_monitor` to poll every 10 minutes, for up to
24 hours, until the table gives a route. Its follow-up resumes this plan at step 1. If
it times out, stop and tell Bryan what is blocking.

> [!decision] timing = after_epic Use only the "`.13` is closed" row. Treat every other
> row as "Wait", and if the 24 hours run out, report that the epic isn't finished.

**Before the first write,** save the vault's current commit SHA. Unless `.12` is already
closed, add a short note to `bob-cli-xs.12` saying this merge is in progress and the
migration should wait for that note to be updated. Step 6 rewrites the same note.

## Step 2: Move the four records

**Route A.** For each record, anchor first, run:

```bash
bob records update zettel <stem> -s section=how_i_use_sase -n "$(cat <note file>)"
```

Multi-line notes with indented sub-bullets work. Use the notes in "Note text" below.

**Route B.** The album is now bound to the post, so moving the anchor alone is refused.
Move all four in one `bob records update -i` batch, then add the notes with `-n`. Read
`docs/records.md` in the `bob-cli` repo for the batch format as it shipped. The anchor
must come after `example_bob_project_cancellation_fix`, with the folds in their current
order. Each `placement` must match its new `Job:` line.

> [!decision] goals_fold = no Also set `goals` to `status=cut`. Its note says
> `✂️ Cut — dropped when Future Work merged into How I use SASE.` instead of the fold
> note below. Remove it from the anchor's "Carries" list, and delete its arrow line in
> step 4. The expected counts become 50 folds, 4 cut and 70 arrow lines.

## Step 3: Update the album

Apply one `bob albums update sase_blog_zettel -i <file>`. Take the `expect` fingerprint
from `bob albums list -f json` after step 2.

```json
{
  "schema_version": 1,
  "expect": "sha256:…",
  "ops": [
    { "op": "choice.remove", "field": "section", "value": "future" },
    {
      "op": "choice.set",
      "field": "section",
      "value": "how_i_use_sase",
      "set": {
        "description": "My own workflow: research swarms, one real epic, and the step I still do by hand."
      }
    }
  ]
}
```

The old description mentions "the kinds of tokens I spend", a record cut on Dec 8. Then
run `bob albums sync`. It should delete `tracks/section/future.md` and update the
neighboring pages.

## Step 4: Edit the post

In `~/bob/sase_blog_contents.md`:

1. Move the four arrow lines, unchanged, to just after the
   `example_bob_project_cancellation_fix` line, with one blank line between. Keep the
   indentation, because it records which beat each fold belongs to.
2. Delete `## 5. Future work` and its `TODO`.
3. Run `bob prose format sase_blog_contents`, which renumbers the last two headings.
4. Run `bob vault-sync` to commit and push.

If the arrow lines are already gone (Route B), do only 2–4. Re-read the file right
before editing. If Bryan has added prose to §2 or §5 since, keep it, and ask with
`/sase_questions` if it's unclear where it belongs.

## Step 5: Fix what the move makes stale

- **`fighting_slop`:** add the note "The 2026-12-12 cue's '§3 and §5 own that' now means
  §3 and §2. Future Work merged into How I use SASE."
- **`sase_is_too_complex`:** add the note "The 2026-12-12 cue's 'monorepos (§6 owns
  them)' now means §5, What's left for Software Engineers?"

> [!decision] cancel_review_task In `~/bob/sase_pre_blog.md`, change that task's `[?]`
> to `[-]` and add `[cancelled:: <today>]`. Add a sub-bullet saying why: Future Work
> merged into How I use SASE, per `[[sase_blog_v1_draft#^merge-future-into-how-i-use]]`.
> Then run `bob vault-sync`.

> [!decision] cancel_review_task = no Leave the task alone and mention it in the final
> message.

Leave `^merge-future-into-how-i-use` itself open for Bryan to close.

## Step 6: Tell the epic

Use `sase bead note <full id>`.

- **`bob-cli-xs.12`:** rewrite the step 1 note (`-e <N>`) with everything below. Skip
  this on Route B, where `.12` is already closed.
- **`bob-cli-xs.13`:** say that the four arrow lines belong under "How I use SASE", that
  there is no Future work section, and how the headings were renumbered. Skip if closed.
- **`bob-cli-xs`:** two sentences with the vault commit, pointing at the phase notes.

The `.12` note must say:

- The merge is done, in vault commit `<sha>`. Re-read the vault before taking a
  baseline.
- `section` now has 14 choices, because `future` is gone. Adding the Software Engineers
  choice makes it 15 again.
- `bob_task_events`, `bead_lifecycle`, `files_not_tracked_by_a_vcs` and `goals` are now
  in `how_i_use_sase`. Their roles and hosts are unchanged.
- The inventory is the same: 20 anchors, 51 folds, 3 cut, 1 seed, 71 arrow lines, and no
  host conflicts.
- The epic plan's "§6" records are now under §5, and its "§7" records are under §6.
  Match them by record name: `swes_only_build_factories_now`,
  `monorepo_tools_are_trending` and `recursive_sase_improvement`, then
  `tree_shaker_not_a_jelly_maker` and `out_of_tokens`.
- For these four records, take `placement` from the newest note's `Job:` line. The older
  "to …" phrases still describe a Future Work beat.
- Section 2 is still a `TODO`, so these four are `to_write`, not `placed`.

## Step 7: Verify

- `bob albums sync -d` is current; `bob albums check` and `bob records check` show 0
  errors.
- `bob prose outline sase_blog_contents` shows 14 sections, ending with "5. What's left
  for Software Engineers?" and "6. Conclusion".
- The post's diff from the saved SHA shows only the moved lines, the removed section and
  the two renumbered headings.
- The counts match step 6, and nothing in the album or its tracks still uses `future`.
- `_conflicts/sync_conflicts.md` has no new entry from this run.
- athena's `~/bob` contains the final commit. Check over SSH for up to 10 minutes; if it
  hasn't arrived, say so in the `.12` note.

**If a check fails and the fix isn't obvious,** restore only the files this plan touched
from the saved SHA, as long as nobody else has changed them since. Run `bob vault-sync`,
update the `.12` note, and report.

## Note text

Each note is one dated entry. Before writing, re-check the facts against the sase repo
and fix anything that has changed. The text below assumes the default decisions.

**`bob_task_events`**

```markdown
⚓ Anchor · How I use SASE, closing beat, right after the worked example · Carries:
[[sase_blog_zettel/bead_lifecycle|Bead Lifecycle]],
[[sase_blog_zettel/files_not_tracked_by_a_vcs|Files Not Tracked by a VCS]],
[[sase_blog_zettel/goals|Goals]]. — **Job:** after the worked example, admit what I
still do by hand: carry work from Obsidian into SASE and back.

- **Moved:** from Future Work, which no longer has its own section. This replaces the
  2026-12-08 decision future_work_shape = promote_in_future. The role and folds are
  unchanged. Why: research:202612/future_work_merge_into_how_i_use. If it drags once
  section 2 has prose, move it to the Conclusion, or bring Future Work back.
- **Open with:** the example you just told began with you typing a prompt that pointed
  at an Obsidian task. Say in the first sentence that the rest is what you want next,
  not what SASE does today.
- **Say:** SASE can already turn GitHub issues into tasks. It knows nothing about
  Obsidian. You want to tag a task there, have an agent pick it up, and see the evidence
  come back on that same task.
- **Format:** ordinary closing paragraphs, no box. If that reads badly aloud, try one
  open `[!note]` titled something like "Where I'm still the glue", after sase-1xw is
  fixed, and check it with `just blog-preview`. A PDF proof won't show the bug.
- **Skip:** bead states, gate names, command names and `@file:`. Section 3 hasn't
  introduced them yet. Also skip a list of wishes, and don't present bob-cli-xs as the
  Obsidian integration. The Conclusion shouldn't repeat any of this.
- **Length:** about 130–180 words with all three folds, 200 at most.
- **[VERIFY on publish]:** Obsidian is still missing from SASE's code and docs. The
  share of launches that point at a Bob task rose from about 0% in October to 41% in the
  week before 2026-12-13, but that was apollo only, by text match. Re-measure it with
  athena before using any number.
```

> [!decision] presentation = callout Replace the **Format** line with: "one open
> `[!note]` box titled something like "Where I'm still the glue", holding the whole
> beat. Never one box per wish, never collapsed. Keep footnotes and arrow lines outside
> it. Wait for sase-1xw to be fixed, then check it with `just blog-preview`; a PDF proof
> won't show the bug."

> [!decision] launch_stat = drop End **[VERIFY on publish]** after the first sentence,
> and add to **Skip**: "any number for how many launches point at a Bob task".

**`bead_lifecycle`**

```markdown
📎 Fold → [[sase_blog_zettel/bob_task_events|Bob Task Events]] · How I use SASE, closing
beat, one sentence — **Job:** say why importing a task isn't enough: SASE has no rule
for which tasks may start an agent without me.

- **Moved:** from Future Work, along with its anchor.
- **Say:** every imported task still waits for my Launch click.
- **Skip:** the names of the states a task moves through.
```

**`files_not_tracked_by_a_vcs`**

```markdown
📎 Fold → [[sase_blog_zettel/bob_task_events|Bob Task Events]] · How I use SASE, closing
beat, one sentence — **Job:** say agents should keep a copy of the private notes they
read, with control over who can see it.

- **Moved:** from Future Work, along with its anchor.
- **Update to the 2026-12-08 privacy hedge:** the `@file:` leak is fixed on master
  (sase-1wz, commit 4420f8a9ff, 2026-12-12), but no tagged release has it yet. sase-1xi
  and sase-1xj are still open.
- **Still missing:** copies made automatically when an agent reads a file mid-run. SASE
  can already save files on purpose, so don't say it can't.
- **[VERIFY on publish]:** a release includes the fix.
```

**`goals`**

```markdown
📎 Fold → [[sase_blog_zettel/bob_task_events|Bob Task Events]] · How I use SASE, closing
beat, one clause, first to cut if it runs long — **Job:** admit I built goal tracking
and don't use it, because my real goals already live in Obsidian.

- **Moved:** from Future Work, along with its anchor.
- **Skip:** saying goals aren't built. They are; agents just aren't tied to them yet.
- **[VERIFY on publish]:** still 0 goals across all projects
  (`sase goal list -s all -a`).
```

## Settled without asking

- **`bead_lifecycle` stays with this anchor.** Moving it to the Gates beat would make
  the heaviest anchor heavier and change a host just before the migration checks hosts.
- **Dated notes are enough to replace the Dec 8 decision.** It doesn't need its own
  plan.

## Not in this plan

- Writing the beat.
- **`sase-1xw`**, the bug that publishes callouts as literal `!!! note` text. It's
  already filed and ready. It only matters before you draft a callout.
- Memory notes. Nothing here makes one wrong.
