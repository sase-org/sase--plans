---
tier: tale
size: xsmall
title: Apply Bryan's two v2 review notes to the SASE blog draft
goal:
  The two sentences Bryan marked in the 2026-12-13 v2 review of the SASE blog draft read
  as the notes ask, and nothing else in the draft changes.
proposed_by: bbugyi200.athena.1mf
proposed_with: claude/opus
create_time: 2026-12-13 15:19:15
status: wip
---

# Apply Bryan's two v2 review notes to the SASE blog draft

## Verdict

Apply both notes from `~/bob/ref/notes/sase_blog_contents_261213__v2.md`, worded as
written. Both edits land in `~/bob/sase_blog_contents.md`.

| #   | Note                                                 | Where                             | Verdict |
| --- | ---------------------------------------------------- | --------------------------------- | ------- |
| 1   | Put "All jokes aside, " before "I'm" (page 4)        | Last prose paragraph of section 6 | Apply   |
| 2   | Replace "question," with "question, please" (page 5) | Second paragraph of section 7     | Apply   |

**Note 1.** The highlight covers only the word "I'm". Its position in the review PDF
matches the line that starts "I'm still proud to call myself a Software Engineer". The
paragraph above that line ends on a joke, "(still an engineer! 🎉). I bet it sticks."
The new opener tells the reader that the pride line is sincere. It also separates "still
an engineer" from "I'm still proud", which now sit close together.

This is not the "Besides, " opener that the earlier review rejected. That one was for a
different sentence, "I'm running too low on time…", where it read as an excuse.

**Note 2.** The sentence asks readers for a favor, and "please" makes it sound like one.
The next sentence already promises Bryan's best effort in return. The word appears
nowhere else in the draft, so it does not repeat.

## Edits

Make exactly these two replacements. Each "before" string appears once in the draft.
Both use straight apostrophes, so keep them straight.

1. Section 6, "What's left for Software Engineers?":

   ```text
   before: I'm still proud to call myself a Software Engineer, and I'll be just as proud of whatever they call us next.
   after:  All jokes aside, I'm still proud to call myself a Software Engineer, and I'll be just as proud of whatever they call us next.
   ```

2. Section 7, "Conclusion". "please" goes outside the link, so the link text stays "open
   an issue":

   ```text
   before: If you hit a bug or have a question, [open an issue](
   after:  If you hit a bug or have a question, please [open an issue](
   ```

## Out of scope

- All other prose, headings, footnotes, TODOs, and `→ [[sase_blog_zettel/…]]` lines in
  the draft.
- The review note, its highlights, and its reading task in `sase_blog_v1_draft.md`.
  Bryan closes that task himself.
- The `out_of_tokens` zettel, whose claim holds an older version of the Conclusion
  wording.
- The sase repo. This plan changes no tracked file there, and no SASE decision record
  governs blog prose.

## Steps

1. Read `~/bob/AGENTS.md`, then run `git status` in `~/bob`. Leave any unrelated changes
   alone.
2. Check that each "before" string still appears exactly once in the draft. If one does
   not, Bryan has edited that sentence since this plan. Keep his new wording, apply the
   note only if it still fits, and report what you found.
3. Make the two edits in place.
4. Do not commit. `bob vault-sync` commits and pushes vault edits on its own.

## Verification

- A word diff of the draft against its pre-edit text shows only two insertions: "All
  jokes aside, " and "please ".
- `bob prose format --check sase_blog_contents.md` exits 0, as it does today. Keep
  `--check`, because the command writes by default.
