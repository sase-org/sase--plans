---
tier: tale
title: Triage the two remaining SASE blog seeds into folds
goal:
  Both remaining seed records in the sase_blog_zettel album become to_write folds with
  every needed field, a story position, and a new cue card, while the album check stays
  clean.
size: small
decisions:
  fix_quote:
    ask:
      Fix the quote in the teach_to_learn_quote claim to "You teach best what you most
      need to learn."?
    choices:
      fix:
        Claim reads "You … most need" with matched quotes; the card keeps a
        VERIFY-on-publish
      keep:
        Claim keeps "We" and its mismatched quote marks; only the card carries the
        correction
    default: fix
    why:
      '"We" is Keep-capture drift; every transcription of Burkeman, the credited source,
      reads "You"'
    answer: fix
  companion_cards:
    ask:
      Append refreshed cue cards to ai_slop and mentors that account for the new SASE v2
      Rewrite fold?
    choices:
      refresh:
        Two more notes keep the not_ready track accurate for the ^v1-why-sase-not-ready
        sitting
      skip:
        Only the seeds change; ai_slop and mentors still claim Mentors ends the section
    default: refresh
    why: Both current cards become false the moment the rewrite fold lands after Mentors
    answer: refresh
  hide_superseded:
    ask:
      'Append " #hide" to each superseded note lead line, per the album''s
      one-visible-card precedent?'
    choices:
      hide:
        Raw one-token edits on 2-4 note lead lines; each touched record shows one
        current card
      keep_visible: No raw record edits; old and new notes stay visible side by side
    default: hide
    why:
      Every earlier superseded card in this album, including Bryan's own notes, was
      hidden this way
    answer: hide
  narrow_topics:
    ask:
      Narrow the claim's "any of the topics discussed in this post" to "building
      software factories"?
    choices:
      keep:
        Blanket disclaimer stays; Card 1 suggests narrowing and leaves the call to Bryan
      narrow:
        Claim disclaims only software-factory expertise, protecting the Conclusion's ask
    default: keep
    why:
      A voice and positioning call, not a factual fix, so the card suggests it instead
    answer: narrow
  close_task:
    ask:
      Mark ^triage-seed-records done in sase_blog_v1_draft.md once verification passes?
    choices:
      close:
        Task becomes [x] with a completion date, matching the file's done-task
        convention
      leave_open: Task stays [/] for Bryan to close after reading the new cards
    default: close
    why: The task's acceptance criteria are fully checkable once step 6 passes
    answer: leave_open
proposed_by: bbugyi200.apollo.research.9a.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 19:08:47
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                | Why                                                                                                                                                          |
| ------------ | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| derives-from | research:202612/sase_blog_seed_triage_verdicts/sase_blog_seed_triage_verdicts__final.md | Lead research report that settled each seed's role, host, placement, order, claim fix, and new cue card; this plan applies its verdicts through the bob CLI. |

<!-- sase:links:end -->

# Triage the two remaining SASE blog seeds into folds

## Goal

Work the `^triage-seed-records` task in `~/bob/sase_blog_v1_draft.md`: every 🌱 Seed
record in the `sase_blog_zettel` album gets a status, a role (anchor or fold), every
frontmatter field that role needs, a story position, and one new cue-card note. Exactly
two records are still `seed` (`teach_to_learn_quote` and `sase_v2_rewrite`). Both become
**📎 folds** with `status: to_write`.

This is content-only work in Bryan's Bob vault (`~/bob`) through the `bob` CLI. No file
in the SASE repo, no article prose (`~/bob/sase_blog_contents.md`), no album schema, and
no SASE memory changes. The verdicts come from research report
`research:202612/sase_blog_seed_triage_verdicts/sase_blog_seed_triage_verdicts__final.md`;
this plan adopts them as settled.

## Target end state

|           | `teach_to_learn_quote`                                                                 | `sase_v2_rewrite`                                                                                        |
| --------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| status    | `to_write`                                                                             | `to_write`                                                                                               |
| section   | `intro` (unchanged)                                                                    | `not_ready` (unchanged)                                                                                  |
| role      | `fold`                                                                                 | `fold`                                                                                                   |
| host      | **unset** (the intro has no anchor; its other two cards are hostless folds)            | `[[sase_blog_zettel/ai_slop]]`                                                                           |
| claim     | fixed quote (decision `fix_quote`)                                                     | unchanged                                                                                                |
| placement | `close the intro on curiosity, not authority: no expert pose, just learning in public` | `close the slop beat honestly: starting clean may beat digging out a year of slop, without promising v2` |
| order     | last intro fold, after `swes_build_the_software_factory` (bob writes 30)               | last fold under AI Slop, after `mentors` (bob writes 30)                                                 |
| new note  | Card 1 below                                                                           | Card 2 below                                                                                             |

Album tally afterwards: 76 records · 0 seed · 68 to_write · 5 placed · 0 later · 3 cut;
roles 20 anchor / 53 fold.

## Facts checked against the live vault while planning (2026-12-14)

- Both records are still `seed`, and `role`, `host`, `placement`, and `order` are all
  empty. Each has exactly one note: `teach_to_learn_quote` has
  `- *2026-12-11 08:27* — Give credit to [[book_four_thousand_weeks#^ch-01]] for this quote!`,
  and `sase_v2_rewrite` has
  `- *2026-12-14 18:23* — "legacy cruft" is a reference to [[sase_blog_zettel/ai_slop|AI Slop]]`.
- The `teach_to_learn_quote` claim currently ends
  `“We teach best what we most need to learn.\"`, pairing a curly opening quote with a
  straight closing quote.
- Intro siblings: `inspired_by_the_sase_paper` (hostless fold, order 10) and
  `swes_build_the_software_factory` (hostless fold, order 20). Folds under `ai_slop`:
  `fighting_slop` (10) and `mentors` (20). `delete_stuff` (fold under
  `sase_is_too_complex`) carries the cue "end the complexity beat on something you
  already did, not a promise".
- `bob records check zettel -f json` reports 0 errors, 0 warnings, and one pre-existing
  INFO (`album_prose_placement_missing`, 14 of 71 beats). That INFO is out of scope.
- `sase_blog_contents.md` does not contain the Bach quote yet, so `to_write` (not
  `placed`) is correct for both records.
- The latest visible cards on `ai_slop` and `mentors` are the
  `*2026-12-13 23:25 · 🤖 athena.research.6n.plan--code*` notes. The `ai_slop` card
  lists "Carries: Fighting Slop, Mentors" and "~200–280 words with both folds". The
  `mentors` card calls itself "the 2–3 sentences that end the section". Both go stale
  once the rewrite fold lands.
- Earlier superseded cards on both records end in ` #hide`, including Bryan's own
  2026-12-04 category note on `ai_slop`.
- Placement lengths: 84 and 102 characters, under the 140-character limit. The report
  says 85 and 103; the small difference doesn't matter.
- The bob CLI has no command for hiding notes or closing tasks, so steps 5 and 7 below
  are the only raw Markdown edits. Neither touches frontmatter.
- **Differs from the report:** the report says to use researcher gem's "drop-in
  companion cards", but this plan uses only the lead report and doesn't copy gem's text.
  Step 4 instead gives exact minimal edits of the live 2026-12-13 cards, which yields
  the changes the report describes: Carries gains SASE v2 Rewrite, Length becomes
  ~220–300 words with all three folds, and Mentors becomes the final slop exhibit right
  before SASE v2 Rewrite closes the section.

## Rules for the implementer

- Write to the vault only through `bob` commands, except the raw edits in steps 5 and 7.
  Never hand-edit record frontmatter. Never set `order` with `-s`. Never pass `host=`
  (leave it unset).
- Notes go in only through `bob records update -n`. bob stamps the date and the agent
  signature, so don't type either one yourself. Don't add ` #hide` to the new cards.
- Preview every mutating command with `-d` (add `-f json` when useful) before running it
  for real. Require `warnings: []` and confirm the diff touches only the intended fields
  and note.
- Pass each card as **one** argv element with its embedded newlines. Write the card text
  to a file in a temp directory outside the vault using a quoted heredoc (`<<'EOF'`),
  then pass `-n "$(cat "$tmp/card1.md")"`. Children are indented with two spaces,
  grandchildren with four. In the `-d` preview, check that the nested bullets render the
  same way as the existing cards.
- Do not `git push`, commit, or run `bob vault-sync` in the vault
  (`bob-vault-sync.service` owns sync; bob commits its own writes). Don't regenerate
  PDFs or create `bob ref` entries.
- The vault is live and was changing while the research ran. If preflight finds that
  either record was already triaged or has gained notes, stop. Reconcile with what's
  there rather than adding a duplicate card, and report it.

## Steps

### 1. Preflight (read-only)

```bash
bob records check zettel -f json
bob records show zettel teach_to_learn_quote -f json
bob records show zettel sase_v2_rewrite -f json
grep -n -i 'teach best' ~/bob/sase_blog_contents.md   # expect no match
```

Confirm every fact in "Facts checked" above still holds, including the two 2026-12-13
23:25 cards on `ai_slop` and `mentors` (needed by steps 4 and 5).

### 2. Update `teach_to_learn_quote`, then move it last in the intro

```bash
bob records update zettel teach_to_learn_quote \
  -s status=to_write \
  -s role=fold \
  -s 'placement=close the intro on curiosity, not authority: no expert pose, just learning in public' \
  -s 'claim=I do not claim to be an expert on any of the topics discussed in this post but, as Richard Bach once wrote, "You teach best what you most need to learn."' \
  -n "$(cat "$tmp/card1.md")"            # run with -d first
bob records reorder zettel teach_to_learn_quote --after swes_build_the_software_factory   # -d first
```

> [!decision] fix_quote = keep Drop the `-s 'claim=…'` argument. In Card 1, replace the
> `**Claim fixed:**` child with:
> `  - **Claim check:** your claim says "We teach best what we most need to learn" and pairs a curly opening quote with a straight closing one. The "We" came from your Keep capture, which had already drifted once ("seek" → "need"), and every transcription of Burkeman's reproduction reads "You … most need". Fix both before writing the sentence.`

> [!decision] narrow_topics = narrow Set the claim to
> `I do not claim to be an expert on building software factories but, as Richard Bach once wrote, "You teach best what you most need to learn."`
> (use "We" and the original quote marks if `fix_quote = keep`). Replace Card 1's
> `**Consider:**` child with:
> `  - **Claim narrowed:** "any of the topics" became "building software factories", so the disclaimer no longer undercuts the Conclusion's ask for an introduction to a company that needs help building one.`

The reorder must run after the update; it refuses with `order_move_no_role` until `role`
is set. Expect bob to write `order: 30`.

### 3. Update `sase_v2_rewrite`, then move it after Mentors

```bash
bob records update zettel sase_v2_rewrite \
  -s status=to_write \
  -s role=fold \
  -s 'host=[[sase_blog_zettel/ai_slop]]' \
  -s 'placement=close the slop beat honestly: starting clean may beat digging out a year of slop, without promising v2' \
  -n "$(cat "$tmp/card2.md")"            # run with -d first
bob records reorder zettel sase_v2_rewrite --after mentors   # -d first
```

Keep the claim exactly as it is. Expect `order: 30`.

**Mechanics (decided by this plan, not a reviewer choice):** use the per-record update
followed by a reorder shown above. That is the report's default, and three researchers
verified it end to end. The report's alternative, one guarded `-i` envelope with
`field.set` plus `order.move` ops, buys atomicity this two-record pass doesn't need, and
notes would still need separate `-n` writes.

### 4. Refresh the `ai_slop` and `mentors` cue cards (decision `companion_cards`)

For each record, build the new note from the live
`*2026-12-13 23:25 · 🤖 athena.research.6n.plan--code*` note: its root text after the
signature's `— `, plus all its indented child lines. Apply only the edits below, then
append it with `bob records update zettel <stem> -n "$(cat …)"` (`-d` first).

**`ai_slop`:**

- Replace the root text with:
  `⚓ Anchor · Not-ready beat 2 of 2, the evidence · Carries: [[sase_blog_zettel/fighting_slop|Fighting Slop]], [[sase_blog_zettel/mentors|Mentors]], [[sase_blog_zettel/sase_v2_rewrite|SASE v2 Rewrite]]. — **Job:** answer "if SASE picks quality over speed, why is its own code sloppy?", then show four kinds of slop, one example each.`
- Replace the grandchild `    - **Unused features:** Mentors, saved for last.` with
  `    - **Unused features:** Mentors, saved for last; then [[sase_blog_zettel/sase_v2_rewrite|SASE v2 Rewrite]] steps back from all four kinds and closes the beat.`
- In the `**Length:**` child, replace `~200–280 words with both folds.` with
  `~220–300 words with all three folds.` and keep the rest of that line (the
  `[VERIFY on publish]` receipts) unchanged.

**`mentors`:**

- Replace the root text with:
  `📎 Fold → [[sase_blog_zettel/ai_slop|AI Slop]] · Not-ready beat 2 of 2, the final slop exhibit, right before [[sase_blog_zettel/sase_v2_rewrite|SASE v2 Rewrite]] closes the section — **Job:** the post's one "don't use this": a feature you finished, stopped using, and don't recommend.`
- Keep every child unchanged, then add this last child:
  `  - **Hands into:** [[sase_blog_zettel/sase_v2_rewrite|SASE v2 Rewrite]], which steps back from all four kinds of slop. End Mentors on the warning; don't soften it into a fix.`

> [!decision] companion_cards = skip Skip this step and do not hide the 2026-12-13 cards
> in step 5.

### 5. Hide superseded notes (decision `hide_superseded`)

Append exactly ` #hide` (one leading space, lowercase) to the end of each lead line
below. Change nothing else; children are hidden along with their lead line. Use a small
script that matches each line by its exact prefix, asserts exactly one match per file,
and appends the token. Then re-read each file and confirm the only change is the token.

- `sase_blog_zettel/teach_to_learn_quote.md`: the
  `- *2026-12-11 08:27* — Give credit to …` line (its credit is now in Card 1).
- `sase_blog_zettel/sase_v2_rewrite.md`: the
  `- *2026-12-14 18:23* — "legacy cruft" is a reference to …` line (its point is now in
  Card 2).
- Only if step 4 ran: the `- *2026-12-13 23:25 · 🤖 athena.research.6n.plan--code* — …`
  lead line in `ai_slop.md` and in `mentors.md`.

> [!decision] hide_superseded = keep_visible Skip this step. Old and new notes stay
> visible together.

### 6. Sync and verify

```bash
bob albums sync -d && bob albums sync
bob records check zettel -f json        # 0 errors, 0 warnings; only the pre-existing placement INFO (still 14 beats missing)
bob albums check -f json                # no errors
bob prose cues sase_blog_contents -f json
bob records show zettel teach_to_learn_quote -f json
bob records show zettel sase_v2_rewrite -f json
```

Expect:

- The status counts in `bob records show` are 0 seed, 68 to_write, 5 placed, 0 later,
  and 3 cut. Roles are 20 anchor and 53 fold.
- Intro cues in order: `inspired_by_the_sase_paper`, `swes_build_the_software_factory`,
  `teach_to_learn_quote` (all hostless folds, the last showing its placement line).
- Not-ready cues: `sase_v2_rewrite` nested under AI Slop after `fighting_slop` and
  `mentors`. `attention` is empty.
- Both records show the new card as their only visible note (or alongside the old note
  under `keep_visible`). The `-d` previews showed that the nested bullets render
  correctly.
- `~/bob/sase_blog_contents.md` is unchanged by this pass, and the seed track
  (`tracks/status/seed.md` in the album) lists no records.

### 7. Close the task (decision `close_task`)

Only after step 6 passes, edit the `^triage-seed-records` line in
`~/bob/sase_blog_v1_draft.md`: change `- [/]` to `- [x]`, and insert
`  [completion:: <today's date, YYYY-MM-DD>]` (two leading spaces) right before
` ^triage-seed-records`. This matches the file's done-task convention, e.g.
`… [created::2026-12-14]  [completion:: 2026-12-14] ^not-ready-rewrite-record`. Leave
the `[fresh::]`/`[created::]` fields, the child bullets, and the work log alone. Do not
mark `^v1-why-sase-not-ready` or `^define-master-factory` done, because those tasks
still have to write the prose that this triage only sets up.

> [!decision] close_task = leave_open Skip this step; leave the task `[/]`.

## Card 1 — new note for `teach_to_learn_quote` (`fix_quote = fix`, `narrow_topics = keep`)

```text
📎 Fold → intro frame of [[sase_blog_contents]] · the intro's last 1–2 sentences, right before What is SASE? · no host, because the intro has no anchor — **Job:** close the intro on curiosity, not authority: no expert pose, just learning in public.
  - **Say:** after the pride paragraph and the namesake + factory definitions, one plain disclaimer of expertise, then the Bach line once: "You teach best what you most need to learn." Keep it last — "the topics discussed in this post" only means something once the intro has named them.
  - **Claim fixed:** "We teach best what we most need to learn" → "You teach best what you most need to learn" (and matched the quote marks). The "We" came from your Keep capture, which had already drifted once ("seek" → "need"); every transcription of Burkeman's reproduction reads "You … most need".
  - **Credit:** one footnote with the chain — Richard Bach, _Illusions: The Adventures of a Reluctant Messiah_ (1977), quoted by Oliver Burkeman in [[book_four_thousand_weeks#^ch-01|Four Thousand Weeks]] (your 2026-12-11 note). Don't echo Burkeman's own setup line ("I wrote this book for myself…") without crediting it.
  - **Consider:** narrowing "any of the topics" to building software factories — the Conclusion asks for an introduction to a company that needs help building one, and a blanket disclaimer weakens that ask. Your call; the claim otherwise keeps your wording.
  - **Skip:** a second confession (the pride paragraph has one), summarizing Burkeman, and "SASE isn't ready" ([[sase_blog_zettel/sase_is_too_complex|SASE is Too Complex]] owns it).
  - **Alt:** the opening bridge of [[sase_blog_zettel/sase_is_a_meta_harness|SASE Is a Meta-Harness]] if the intro overflows once the factory definitions land; Cut before forcing it.
  - **[VERIFY on publish]:** exact wording and location against your Audible edition — sources disagree whether Burkeman's line ends the Introduction or opens ch. 1, and Goodreads carries a "We" variant for _Illusions_, though Burkeman transcriptions are unanimous on "You".
```

## Card 2 — new note for `sase_v2_rewrite`

```text
📎 Fold → [[sase_blog_zettel/ai_slop|AI Slop]] · Not-ready beat 2 of 2, the closing 1–3 sentences after Mentors — **Job:** close the slop beat honestly: starting clean may beat digging out a year of slop, without promising v2.
  - **Say:** step back from the four slop kinds and the unused 10K-line Mentors subsystem: at this point, starting over with what you've learned might yield better results than digging all of this slop out. Say "all of this slop", not "legacy cruft" — your 2026-12-14 note says cruft here means [[sase_blog_zettel/ai_slop|AI Slop]], and "cruft" alone names only one of the four kinds.
  - **What readers can steal:** a rewrite fixes the code, not the missing policy for saying no to features — without one, the next SASE grows the same slop. Saying this first disarms the obvious objection.
  - **Expect the objection:** Joel Spolsky's "never rewrite from scratch". Half his case is the market you'd hand to competitors, and you have ~1 user; the other half — bug fixes buried in old code — still counts. One clause is plenty.
  - **Skip:** "v2", a date, or a roadmap ([[sase_blog_zettel/out_of_tokens|Out of Tokens]] owns "not winding down", and "shape v2" was already cut from it), any promise to clean up ([[sase_blog_zettel/delete_stuff|Delete Stuff]] owns "already did, not a promise"), any hint SASE was rewritten before (your 2026-12-12 comment: it never has been), and re-arguing the Rust core split.
  - **Hands into:** What's left for Software Engineers? ("SASE's purpose is to build the next SASE") — this fold is the one place the post tees that up.
  - **Alt:** ⚓ a third not-ready anchor if a whole-read later needs a closer — rejected now (only one of the four anchor tests clearly passes, and the album already has 20 anchors against a 15–20 budget). Cut if ending on Mentors' warning reads sharper aloud.
  - **Needed by:** [[sase_blog_v1_draft#^v1-why-sase-not-ready]]. After this lands, Mentors is penultimate, not the section closer.
```

## Out of scope

- Writing any prose in `sase_blog_contents.md`, or the TODO sections it still has.
- The pre-existing `album_prose_placement_missing` INFO (14 other beats with no
  placement).
- Re-adding `→ [[…]]` link lines to `sase_blog_contents.md`, because beat fields are now
  the only source of story order.
- Any SASE repo, album schema, bob-cli, or SASE memory change. The report proposes none.
- Measuring SASE code churn or citing receipts in the cards (the report keeps those in
  research notes).

## Done when

Step 6's expectations all hold, `bob records check zettel` still reports 0 errors and 0
warnings, and (under `close_task = close`) `^triage-seed-records` is `[x]` with a
completion date. The final response lists each command run, the final frontmatter of
both records, and any preflight discrepancy found and how it was reconciled.
