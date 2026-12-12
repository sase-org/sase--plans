---
tier: tale
title: One cue card per not-ready zettel
goal:
  "Each of the six not_ready zettels shows exactly one visible note, a cue card Bryan
  can write from, and every older note on those records is hidden with #hide."
size: small
decisions:
  section_end:
    ask: Which fold should end the "Why SASE is still NOT ready?" section?
    choices:
      mentors:
        End on the "don't use this" warning; matches the link order already in the
        article
      fighting_slop:
        End on what you're doing about slop; also swaps two link lines in the article
    default: mentors
    why: It's the section's most memorable honest moment, and the article needs no edit.
    answer: mentors
  bryan_notes:
    ask: Should I also hide the three short notes you wrote yourself?
    choices:
      hide: One visible note per record; each of your notes is carried into a card
      keep: Your three notes stay visible next to the new cards
    default: hide
    why:
      You asked for one consolidated note, and the Conclusion pass hid your own notes
      the same way.
    answer: hide
  album_rule:
    ask: Should I also write the one-card-per-record rule into the album note?
    choices:
      later: Leave the album note alone until this section is written
      now: Add one line to the album note so agents do this in every section
    default: later
    why:
      The format has been used for one finished section so far; try it on this one
      first.
    answer: later
proposed_by: bbugyi200.apollo.research.95.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-12 12:57:40
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                       | Why                                                                                       |
| ------------ | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| derives-from | [research:202612/sase_blog_why_not_ready/sase_blog_why_not_ready__final.md][1] | Lead report whose six cue cards, hide list, and mechanics this plan corrects and applies. |

[1]:
  https://github.com/sase-org/sase--research/blob/main/202612/sase_blog_why_not_ready/sase_blog_why_not_ready__final.md

<!-- sase:links:end -->

# One cue card per not-ready zettel

## Goal

Bryan is about to write §4 of the blog post, "Why SASE is still NOT ready?". The six
records behind it show 17 visible notes between them: verdicts, proposed claims, carry
lists, and receipts. When this is done, each record shows one cue card with its
fold/anchor heading, its links, what to say, the recommended claim change, what to skip,
and what to verify. Everything older is hidden, not deleted.

This follows the pass already done for the Conclusion (`close`) records. The work is all
in the Obsidian vault at `~/bob`. **No file in the sase repo changes.**

## What I checked

I read the six records, the Conclusion precedent, the article, and the `bob` commands,
then rehearsed this exact pass on a throwaway copy of the vault. Result: 6 visible
cards, 23 hidden notes (17 new plus the 6 already hidden), and 0 errors from
`bob records check` and `bob albums check`. No `not_ready` record has changed since the
report was written.

I also checked the facts on the cards against the repos. The report's recommendation
stands, but its card text needed these fixes, which are already in the cards below:

- **The file-size cap is older than the report says.** It dates it to the sase repo's
  second day (2026-02-15). The cap was actually added on 2025-11-08, 19 days after the
  first commit of the prototype that became SASE. That makes the case for dropping
  "up-front" from the claim stronger.
- **No more "dictate".** The report's cards say "at dictation" throughout. Bryan has
  already read a report (`why_agents_say_dictate`) that traced that advice to one June
  task and recommended typing. The cards now just say what to write, and use that story
  as the prompt-debt example.
- **Proposed claims are spelled out.** The report's cards say "adopt the PROPOSED
  CLAIM", but this pass hides those notes. Each card now includes the wording.
- **Monorepos belong to §6**, not the Conclusion. The article was split since the cards
  were planned.
- **One wrong detail about mentors is gone.** Pressing `Space` only marks a comment as
  accepted; `a` or `A` applies it.
- **The fighting-slop card pairs each tool with one kind of slop**, so beat 2 has a
  structure to write from instead of two separate lists.

One format difference from the Conclusion cards: these use short sub-bullets instead of
a single paragraph, because they carry more. Each is still one note, and adding `#hide`
to its first line later would hide all of it.

## Steps

1. **Sync and re-check.** Run `bob vault-sync`, then re-read the six records in
   `~/bob/sase_blog_zettel/`. Stop and report if any already has a "Not-ready beat"
   note. If a record has a note that isn't in the hide list below or already hidden,
   leave it visible and say so at the end. Also look at
   `~/bob/ref/notes/sase_blog_zettel_section_not_ready_261212.md`: Bryan captured this
   section there for annotating, and it had no highlights when this plan was written. If
   it has some now, work them into the matching cards and list what changed.
2. **Append the six cards.** Save each card below to a scratch file exactly as written,
   including the two-space indents. For each one, pass the whole text as a single `-n`
   argument from a script (`subprocess.run([...])`, not a shell string, because the
   cards contain backticks and quotes): first
   `bob records update sase_blog_zettel <stem> -n <card> -d` to preview, then the same
   command without `-d`. `bob` adds the date and the agent signature. Never type a card
   into the file by hand.
3. **Hide the older notes.** Add ` #hide` to the end of the first line of each note in
   the hide list. There is no `bob` command for this; the Conclusion pass edited the
   files directly too. Match each line by its date and opening words, require exactly
   one match, and change nothing else on it. Sub-bullets are hidden along with their
   parent.
4. **Regenerate and check.** Run `bob albums sync`, then `bob records check` and
   `bob albums check`.

Leave `claim:`, `status:`, and `section:` alone. The cards recommend claim changes;
Bryan makes them once the section is written. Nothing becomes `placed` yet, because that
status means the article already covers it. Don't hand-edit the generated pages under
`sase_blog_zettel/tracks/`.

## The cards

### `sase_is_too_complex`

```text
⚓ Anchor · Not-ready beat 1 of 2, the opener and the diagnosis · Carries: [[sase_blog_zettel/breadth_and_depth|Breadth and Depth]], [[sase_blog_zettel/delete_stuff|Delete Stuff]]. — **Job:** answer the heading for someone deciding whether to install SASE, then own the one failure that explains the rest.
  - **Open with:** the warning, said once: SASE is alpha software with ~1 user, nobody has audited its security, it launches agents with their permission prompts turned off, and it may never be ready. That's the only hedge the section needs.
  - **Say:** you capped file size early (19 days after the first prototype commit), and `toobig_split` still enforces that cap. But you never had a policy for saying no to a _feature_, so the files stayed small while the feature list kept growing. Give one dated number: you used about 239 of the 3,755 features in SASE's own catalog from Oct 27 to Dec 12. Then Breadth and Depth as the cause, and Delete Stuff as the fix already under way.
  - **Recommended change:** drop "up-front" from the claim, because the early file-size cap disproves it. Try: "My biggest failure in building SASE was never designing a policy for saying no to a feature. The `toobig_split` routine keeps my files small, but nothing kept the number of features small."
  - **If you want a number that's harder to argue with:** SASE has 570 commands, and 241 of them were never run in those 46 days, by you or by any agent. (The 3,755 counts every setting and command option, and a few keys weren't recorded.)
  - **Skip:** whether Fable 5.2 could be the architect (your 2026-11-18 question; a stronger model still needs someone to say no), the intro's commit and line totals, monorepos (§6 owns them), and any promise to clean up.
  - **Length:** ~200–280 words with both folds. **[VERIFY on publish]:** both usage numbers (research:202612/sase_footprint_two_machines), still no security audit, and the cap's history (first prototype commit 2025-10-20, `pylimit` added 2025-11-08, both in your dotfiles repo).
```

### `breadth_and_depth`

```text
📎 Fold → [[sase_blog_zettel/sase_is_too_complex|SASE is Too Complex]] · Not-ready beat 1 of 2, 1–2 sentences right after the failure — **Job:** explain how one person ends up with this much software, without apologizing for exploring.
  - **Say:** you went breadth-first, building in whichever areas you had a use for at the time, and with agents a little attention is enough to grow a whole subsystem.
  - **Recommended change:** two small fixes to the claim: "but a little attention" → "and a little attention" (it's the cause, not a contrast), and "a long ways" → "a long way".
  - **Skip:** a second tour of those areas (§3 owns it), bragging about output, and the 824 of 3,732 figure in the hidden 2026-12-07 Rec. It's out of date; the anchor has the current number.
```

### `delete_stuff`

```text
📎 Fold → [[sase_blog_zettel/sase_is_too_complex|SASE is Too Complex]] · Not-ready beat 1 of 2, its last 2–3 sentences — **Job:** end the complexity beat on something you already did, not a promise.
  - **Say:** delete before you build. You built two ways for agents to recall old context, then removed both because nothing you had needed them. Notes loaded by keyword lasted about seven weeks; episode recall lasted about three, and removing it took out about 20,000 lines. The part readers can steal: wait until you have the material before you build the machinery that searches it.
  - **Recommended change:** replace the claim. It names agent hijacking, which is a feature you kept ([[sase_blog_zettel/agents_are_single_turn|Agents Are Single-Turn]] carries it). Try: "I should delete before I build: SASE already built and then removed two ways for agents to recall old context once it was clear nothing needed them, and more features deserve the same fate."
  - **Skip:** the terms "corpus" and "dynamic memory", and naming what you'll delete next. Tell this story only here: §3's "every wrong way possible" joke ([[sase_blog_zettel/memory|AGENTS.md Files are Not Enough]]) sets it up.
  - **[VERIFY on publish]:** `e8c2f14bb6` (keyword notes, 2026-04-12 to 05-31) and `37973b8b3f` (episode recall, 2026-05-26 to 06-15; 20,653 lines deleted, tests included). The reasoning is in decisions:corpus-before-mechanism.
```

### `ai_slop`

```text
⚓ Anchor · Not-ready beat 2 of 2, the evidence · Carries: [[sase_blog_zettel/fighting_slop|Fighting Slop]], [[sase_blog_zettel/mentors|Mentors]]. — **Job:** make "not ready" concrete: define AI slop in one sentence, then name four kinds, each with one example you caught in SASE.
  - **Say:** the four kinds from your 2026-12-04 note, one example each:
    - **Backward-compatibility cruft:** the import half of agent syncing. Two generations of it were kept working for no remaining users until you deleted it on 2026-09-05 (about 15,000 lines).
    - **Duplicated logic:** 13 copies of one small helper, `is_relative_to`, which Python's standard library already has.
    - **Prompt debt:** explain the term first (stale instructions that agents keep obeying). Your best example is this post: one task you finished by dictating in June became a "dictation is non-negotiable" rule that research agents kept repeating for months ([[ref/chat/why_agents_say_dictate|Why research agents keep telling you to dictate]]).
    - **Unused features:** Mentors, saved for last.
  - **Recommended change:** name the four kinds in the claim. Try: "I've noticed four kinds of AI slop (backward-compatibility cruft, unused features, duplicated logic, and prompt debt), and SASE has fallen victim to every one of them."
  - **Skip:** arguing complexity again (beat 1 owns it), other people's slop, and how any tool works (§3 owns that).
  - **Length:** ~200–280 words with both folds. **[VERIFY on publish]:** the importer deletion (`b5b3a984f2`; 15,439 lines, tests included) and the 13 copies (`git grep -nE 'def _?is_relative_to\(' -- src` in sase).
```

### `fighting_slop`

```text
📎 Fold → [[sase_blog_zettel/ai_slop|AI Slop]] · Not-ready beat 2 of 2, 2–4 sentences woven into the examples, before Mentors — **Job:** answer "so what are you doing about it?" without sounding like it's handled.
  - **Say:** pair each tool with the slop it catches, then admit the gap:
    - **Feature flags → compatibility cruft.** Every flag comes with a task to delete the old path. 72 of 79 are closed, including the one behind the old importer.
    - **Bead triage → prompt debt.** Agents have filed 63 reports of out-of-date instructions, and about half are closed. (This is your 2026-12-04 "Mention bead triage!" note.)
    - **`symvision` → unused code.** It fails the check when nothing uses a public function. One pass in September flagged 26.
    - **`sase footprint` → unused features.** So far it only tracks them; its first deletion list is due Dec 26. Claim tracking, not results.
    - **The gap:** nothing you've built catches duplicated logic.
  - **Recommended change:** in the claim, swap `toobig_split` (beat 1 uses it) for bead triage. Try: "Feature flags, custom linters (e.g. `symvision`), bead triage, and feature usage tracking (e.g. `sase footprint`) are useful tools in our “slop fighting” arsenal."
  - **Skip:** a list of tools with no catches, and how beads work (§3 and §5 own that).
  - **[VERIFY on publish]:** flag and report counts (`sase bead list -T flag -s all -n 0`, then `-T memory`), `47e281b7a0` for the 26, and whether Footprint has led to a deletion by then.
```

### `mentors`

```text
📎 Fold → [[sase_blog_zettel/ai_slop|AI Slop]] · Not-ready beat 2 of 2, the 2–3 sentences that end the section — **Job:** the post's one "don't use this": a feature you finished, stopped using, and don't recommend. The warning is the point (your 2026-12-08 annotation).
  - **Say:** what mentors are, in half a sentence (background agents that review a commit and leave comments for you to accept or reject one by one). Then that they're fully built, that you deleted your last mentor profiles in August 2026, and that you don't recommend them. The reason is noise: an agent fixes every nit a reviewer raises, and each fix means another commit and another review.
  - **Credit:** the noise argument is Addy Osmani's, so quote or footnote [[ref/blogs/solving_code_review_at_anthropic#^h-dcac62073a6d|How the Claude Code team does code review]]. Your part is your 2026-10-23 comment on it: "This feels like the problem I was having with mentors."
  - **Recommended change:** replace the claim, which reads like an ad. Try: "Mentors are SASE's automated code reviewers: background agents that review a commit and leave comments for me to accept or reject one by one. They are fully built, and I don't recommend them."
  - **Skip:** the usage receipts (kept in a hidden note above), calling mentors a plugin (they're core code), and Anthropic's fixes for the noise, which SASE doesn't have.
  - **Before the post goes up:** SASE's own guide, `docs/guides/get-automated-code-review.md`, still recommends mentors with no warning. Add one.
  - **[VERIFY on publish]:** there are still no mentor profiles in your config, and `21da671e2b` (2026-08-09) is still the commit that removed the last two.
```

> [!decision] section_end = fighting_slop Make these replacements in the cards before
> appending them, then swap the order of the indented Fighting Slop and Mentors links
> under "AI Slop" in §4 of `~/bob/sase_blog_contents.md`:
>
> - `mentors`: "the 2–3 sentences that end the section" → "2–3 sentences, the
>   unused-features example, before Fighting Slop"
> - `fighting_slop`: "2–4 sentences woven into the examples, before Mentors" → "the 2–4
>   sentences that end the section"
> - `ai_slop`: "Mentors, saved for last." → "Mentors, the last of the four." Also list
>   Mentors before Fighting Slop after "Carries:".

## Hide list

| Record                | Notes to hide                                                                                                                                              | Count |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ----: |
| `sase_is_too_complex` | 2026-11-18 "Maybe Fable 5.2 is ready…" †; 2026-12-08 19:17 "⚓ Anchor — the Not-ready section's…"; 2026-12-09 11:54 "Carries:"                             |     3 |
| `breadth_and_depth`   | 2026-12-08 19:17 "📎 Fold →"                                                                                                                               |     1 |
| `delete_stuff`        | 2026-12-08 19:17 "📎 Fold →"; 2026-12-08 19:17 "PROPOSED CLAIM:"                                                                                           |     2 |
| `ai_slop`             | 2026-12-04 08:08 "Categories:" †; 2026-12-08 19:17 "⚓ Anchor — the Not-ready section's…"; 2026-12-08 19:17 "PROPOSED CLAIM:"; 2026-12-08 20:22 "Carries:" |     4 |
| `fighting_slop`       | 2026-12-04 06:54 "Mention bead triage!" †; 2026-12-08 19:17 "📎 Fold →"                                                                                    |     2 |
| `mentors`             | 2026-12-08 19:54, all five: "📎 Fold →", "Receipts, re-measured…", "My own diagnosis…", "PROPOSED CLAIM:", "Alternative not taken:"                        |     5 |

† Bryan's own note.

> [!decision] bryan_notes = keep Skip the three notes marked †. That hides 14 notes
> instead of 17, so the section page should report 20 hidden notes, and
> `sase_is_too_complex`, `ai_slop`, and `fighting_slop` each show two notes.

> [!decision] album_rule = now Add this bullet to the end of the short list above
> `## Records` in `~/bob/sase_blog_zettel.md`, before running `bob albums sync`: "- Keep
> one visible agent note per record. When a new note replaces older ones, add `#hide` to
> the older ones."

## Done when

- Each of the six records has exactly one new visible note, signed by the agent, with
  the card's headings, links, and indents intact.
- `~/bob/sase_blog_zettel/tracks/section/not_ready.md` reports 6 zettels and 23 hidden
  notes, with one note under each zettel.
- In the records' diffs, the only changes are the new cards and the added ` #hide` tags.
- `bob records check` and `bob albums check` both report 0 errors and 0 warnings.

The final reply should point Bryan to the report for how to write the section, with two
corrections: type it rather than dictate it, and leave monorepos to §6.

## Not part of this

- Writing any of §4, or changing records in other sections.
- **The mentors guide.** `docs/guides/get-automated-code-review.md` in sase still
  recommends mentors with no warning. The Mentors card says to fix that before the post
  goes up.
- **The "dictate" wording in the album note.** Its Anchor description still says
  "dictate it in the spine", which is one way agents keep picking the advice up.
  Changing it to "write it" is a one-word fix if Bryan wants it.
- **A new PDF of the section.** The one captured today shows the old notes. Bryan can
  make a fresh one with `bob ref create` after this lands.
