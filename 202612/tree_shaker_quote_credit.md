---
tier: tale
size: small
title: Credit the tree-shaker quote on its zettel record
goal:
  The tree_shaker_not_a_jelly_maker zettel record carries one visible bullet that
  credits Rev. Jesse Jackson, as quoted by Kent Beck, and links to the swarm's research
  ref task.
decisions:
  credit_names:
    ask: Which people should the bullet's bold credit name?
    choices:
      both: "'Rev. Jesse Jackson, quoted by Kent Beck', keeping the software thread"
      jackson_only: "'Rev. Jesse Jackson' only; drop the Beck/Still Burning clause"
    default: both
    why: Beck credits Jackson himself and is the task's "old SWE"
    answer: both
  beck_source:
    ask: Which Kent Beck appearance should the bullet cite?
    choices:
      still_burning: Still Burning S1E1 with its publisher transcript at 37:14-37:20
      pragmatic_engineer:
        The Pragmatic Engineer episode (~2:22:33); only third-party transcripts
      both: Still Burning first, then 'also on The Pragmatic Engineer'; longer bullet
    default: still_burning
    why:
      The only publisher-hosted, timestamped transcript; the heard episode is unprovable
    answer: pragmatic_engineer
  date_claim:
    ask: How should the bullet date Jackson's use of the line?
    choices:
      press_1987: "'in US press by 1987', the earliest dated attestation"
      early_1980s: "'since the early 1980s', resting on one undated recollection"
    default: press_1987
    why: No source dates his first use; the report says claim only "in print by 1987"
    answer: press_1987
  note_jam_variant:
    ask: Should the bullet add '(also reported as "jam-maker")' after the quoted line?
    default: false
    why:
      The 1987-88 press attributes the jelly form to Jackson, matching Beck and the
      claim
    answer: false
  note_1981_sermon:
    ask:
      Should the bullet note that the pairing was in church print by 1981, before
      Jackson?
    default: false
    why: The linked research ref task already holds the pre-Jackson history
    answer: false
proposed_by: bbugyi200.apollo.research.8z.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-11 09:02:29
status: wip
---

# Credit the "tree-shaker, not a jelly-maker" quote on its zettel record

## Goal

Append exactly one visible bullet to the Bob vault record
`~/bob/sase_blog_zettel/tree_shaker_not_a_jelly_maker.md` (album `sase_blog_zettel`,
stem `tree_shaker_not_a_jelly_maker`). The bullet credits the quote's origin and links
to the research ref task that the research swarm's linker agent (`research.8z.linker`)
creates when it publishes the report. This closes the loop on the `^find-quote-old` task
in `~/bob/sase_blog_v1_draft.md` ("Find 'tree-shaker' quote from old SWE!").

The research is finished. Do no new research. The report is
`research:202612/tree_shaker_quote_attribution/tree_shaker_quote_attribution__final.md`
(snapshot `file:explicit:5fa8c2bf0bc112cd3adb184d`). It concludes:

- **Rev. Jesse Jackson** used "I'm a tree-shaker, not a jelly-maker" as his own stock
  self-description. It is in US press by 1987, where it was already called "his favorite
  retort."
- The "old SWE" is **Kent Beck**. He has used the line since at least 2016 and always
  credits Jackson. The cleanest citation is Beck's podcast _Still Burning_, S1E1 "Nobody
  Knows" (2026-03-25). The publisher's transcript reads, at 00:37:14, "in the words of
  the late Reverend Jesse Jackson," and at 00:37:20, "I'm a tree shaker, not a jelly
  maker."

## Verified repository facts (checked while planning)

- The target record exists, and its `## Notes` list ends with the 2026-12-09 17:01
  anchor bullet. Every earlier bullet is `#hide`. The sibling record
  `sase_blog_zettel/teach_to_learn_quote.md` holds the precedent: one short, visible,
  link-bearing credit bullet. The new bullet must **not** carry `#hide`.
- `bob records update sase_blog_zettel tree_shaker_not_a_jelly_maker -n '<text>'`
  appends one timestamped bullet (`- *YYYY-MM-DD HH:MM* — <text>`) as the last note and
  changes nothing else. A `-d` dry run during planning confirmed this; it wrote nothing.
- **Correction to the report:** the report's placeholder,
  `[[sase_blog_v1_draft#^<linker-ref-anchor>]]`, assumes the ref task lands in
  `sase_blog_v1_draft.md`. It probably does not. The linker's publish fires the
  `research-highlights` file hook. That hook runs `bob_research_capture`, which calls
  `bob ref create <report> --include-id -N tree_shaker_quote_attribution -P <project>`,
  so the ref task usually lands in the project note, for example `~/bob/sase.md`. Bryan
  sometimes moves it later. Never guess the file or the anchor. Read the exact link from
  `bob ref show` (step 2).
- When this plan was written, `research.8z.linker` was still WAITING on
  `research.8z.image`, and the vault had no `tree_shaker_quote_attribution` ref.

## Implementation steps

### 1. Wait for the linker if needed

Run `bob ref show tree_shaker_quote_attribution -f json`. If it already returns a ref
whose `task.link` is non-null, go to step 2.

If it does not, check the linker with `sase agent list -a -j` (entry
`name == "research.8z.linker"`):

- **Still WAITING or RUNNING:** wait with `sase agent wait research.8z.linker -t 3h`.
  Hand that command to `/sase_monitor` rather than blocking or ending the turn. Then
  rerun the `bob ref show` check.
- **DONE:** the capture hook can trail the linker's finalizer. Wait briefly, for example
  by monitoring `sleep 300` through `/sase_monitor`, and check again.
- **FAILED, or DONE with still no ref after the retry:** stop. Write nothing to the
  vault. Report that the research ref task is missing and include the `bob ref show`
  output. Do not run `bob_research_capture` or `bob ref create` yourself: a second
  capture could create a duplicate ref.

### 2. Resolve the task link

From `bob ref show tree_shaker_quote_attribution -f json`, take `refs[0].task.link`
verbatim. Its form is `[[<task-file-stem>#^<block_id>]]`, for example
`[[sase#^ref-tree-shaker-quote-attribution]]`. If `refs` has more than one entry, use
the live one (`superseded_by == null`). If that is ambiguous, stop and report. Confirm
that `^<block_id>` appears in `~/bob/<task.path>`.

### 3. Append the bullet

Under the plan's default decisions, the bullet text is the following, with `<TASK_LINK>`
replaced by the link from step 2:

```text
Quote credit: **Rev. Jesse Jackson, quoted by Kent Beck** — Jackson's self-description ("I'm a tree-shaker, not a jelly-maker", in US press by 1987); Beck names Jackson at 37:14 and gives the line at 37:20 in [*Still Burning: Nobody Knows*](https://stillburningpodcast.com/episodes/nobody-knows.html) ([transcript](https://share.transistor.fm/s/32f34c78/transcript.txt)). See <TASK_LINK>
```

Adjust the text for any non-default decision:

- `credit_names = jackson_only`: the bold credit becomes `**Rev. Jesse Jackson**`.
  Delete the clause from "Beck names Jackson…" through the transcript link, and keep
  `See <TASK_LINK>`.
- `beck_source = pragmatic_engineer`: replace the Still Burning clause with
  `Beck repeats it, crediting Jackson, at about 2:22:33 of [*The Pragmatic Engineer*: How Kent Beck shapes the software engineering industry](https://newsletter.pragmaticengineer.com/p/how-kent-beck-shapes-the-software)`.
- `beck_source = both`: keep the Still Burning clause and add
  `; also on [*The Pragmatic Engineer*](https://newsletter.pragmaticengineer.com/p/how-kent-beck-shapes-the-software) (about 2:22:33)`
  before `. See`.
- `note_jam_variant = true`: add ` (also reported as "jam-maker")` right after the
  closing quotation mark of the quoted line.
- `date_claim = early_1980s`: replace `in US press by 1987` with
  `since the early 1980s`.
- `note_1981_sermon = true`: add `; the pairing was in church print by 1981` after the
  date clause, inside the parentheses.

First dry-run the exact text, then write it once:

```bash
bob records update sase_blog_zettel tree_shaker_not_a_jelly_maker -d -n '<final text>'
bob records update sase_blog_zettel tree_shaker_not_a_jelly_maker -n '<final text>'
```

Pass the text as a single argument. It contains `"` and `'`, so use a heredoc or a
variable rather than hand-escaping. Do not add `#hide`, and do not change any other
bullet, frontmatter field, or file.

## Out of scope

- Writing or editing the blog's Conclusion prose (the half-sentence gloss). That belongs
  to Bryan's drafting pass, and the record's existing cue-card bullet already asks for
  it.
- Marking `^find-quote-old` (or any task) done, editing `sase_blog_v1_draft.md`, or
  changing the record's `claim`/`status`.
- Adding the report's primary sources (NYT 1987, the ADS-L thread, American RadioWorks,
  the LA Times obituary) to Bryan's ref library with `bob ref create`. This is the
  report's open question 6, and its default is no. The request asked for one bullet, and
  Bryan can add sources from the report himself.
- Any sase repo code, memory, or agent-instruction change. The report proposes none.
- Committing vault changes by hand. `bob vault-sync` picks up the edit automatically.

## Verification

1. `git -C ~/bob diff -- sase_blog_zettel/tree_shaker_not_a_jelly_maker.md` shows
   exactly one added line, the new last bullet under `## Notes`, and no removed lines.
   If vault-sync has already committed it, check
   `git -C ~/bob log -p -1 -- sase_blog_zettel/tree_shaker_not_a_jelly_maker.md`
   instead.
2. The added line contains the exact `task.link` from step 2, the bold credit, and no
   `#hide`.
3. `grep -n '\^<block_id>' ~/bob/<task.path>` finds the research ref task, so the link
   resolves.
4. `git -C ~/bob status --short` shows no other files touched by this work (other hosts'
   sync noise aside).

There is no sase-repo lint or test step, because this plan changes no file tracked in
the sase repo.
