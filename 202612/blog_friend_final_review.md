---
tier: tale
title: Apply the friend's final blog review
size: small
goal:
  The "What's left for Software Engineers?" and "Conclusion" sections of the SASE blog
  draft carry every approved or modified comment from the friend's 2026-12-13 review,
  plus the report's objective proofread fixes, with nothing else in the note changed.
decisions:
  pride_line:
    ask: Should the "I'm still proud" line move to the end of section 6?
    choices:
      end_of_6: Section 6 ends on the pride line and the post ends on the job ask
      end_of_7: The pride line stays the last line of the post, after the job ask
    default: end_of_6
    why:
      '"Whatever they call us next" lands right after the "Product Engineer" title it
      answers'
    answer: end_of_6
  email_route:
    ask: How should logged-out readers reach you about a job?
    choices:
      fix_profile: Keep the sentence; you make your email public before publishing
      add_linkedin: Add your LinkedIn link beside the GitHub profile link
    default: fix_profile
    why: One profile edit makes the existing sentence true for everyone
    answer: add_linkedin
  response_wording:
    ask: How should the post promise to handle issues and PRs?
    choices:
      best_effort:
        I'll do my best to respond to issues and PRs, but I can't promise a timeline.
      as_i_can:
        I'll respond to issues and PRs as soon as I can, but I can't commit to a
        timeline.
    default: best_effort
    why: It sets expectations without promising speed just as your time runs out
    answer: best_effort
  emphasize_us:
    ask: Should "us" in "the work that used to need us" go back to italics?
    choices:
      italic: Restores the italics that the 2026-12-12 review had you remove
      plain: Leaves the word unstyled, as it is now
    default: italic
    why:
      His newest read asks for it, and the stress carries the us-versus-factory contrast
    answer: italic
  meantime:
    ask:
      Should "Until then, the industry seems" become "In the meantime, the industry
      seems"?
    choices:
      in_the_meantime: Fits something that has already happened
      until_then: Keeps the current wording
    default: in_the_meantime
    why: '"Until then" points forward, but "seems to have taken a liking" looks back'
    answer: in_the_meantime
proposed_by: bbugyi200.apollo.research.96.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-13 14:48:50
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                            | Why                                                                                             |
| ------------ | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| derives-from | research:202612/sase_blog_friend_review_adjudication/sase_blog_friend_review_adjudication__final.md | Rules on each of the friend's nine comments and supplies the proofread fixes this plan applies. |

<!-- sase:links:end -->

# Apply the friend's final blog review

Of the friend's nine comments, this plan applies four as written, modifies two, and
rejects four (comment 8 makes two requests, so there are ten rulings). It also adds the
report's proofread fixes. Every change is in sections 6 and 7 of the draft, and no code
changes.

## Rulings on the friend's comments

| #   | Comment                                                     | Ruling  | Reason                                                                                    |
| --- | ----------------------------------------------------------- | ------- | ----------------------------------------------------------------------------------------- |
| 1   | Emphasize "us"                                              | Approve | See `emphasize_us`                                                                        |
| 2   | Remove ", though"                                           | Approve | "Silver lining" already marks the turn                                                    |
| 3   | Move the Anthropic sentence to a footnote                   | Reject  | It is the only concrete evidence that building the factory still takes engineers          |
| 4   | Should "June 2026" be March or April?                       | Modify  | June is right. The footnote was the problem, so edit 4 fixes that                         |
| 5   | Reword to "SASE was built to support RSI"                   | Reject  | It contradicts the intro, which says SASE had no grand vision, and it spoils the RSI joke |
| 6   | Delete "knowing your users, your product, and your market"  | Reject  | The next sentence, "That sounds a lot more like product management", depends on it        |
| 7   | Prepend "Besides, " to "I'm running too low"                | Reject  | It makes a plain status update sound like an excuse                                       |
| 8a  | Say you'll respond to issues and PRs ASAP, with no timeline | Modify  | Added without "ASAP", which fights "no timeline"                                          |
| 8b  | Start the last paragraph with "Thanks for reading!"         | Approve | Separates SASE users from people who might hire you                                       |
| 9   | Move the pride line to the end of section 6                 | Approve | See `pride_line`                                                                          |

To overturn a rejection, say so in feedback on this plan.

**Checking June.** The first commit that records an agent is from 2026-05-24. Since
2026-06-01, 9,498 of 9,931 commits (96%) record one. No March or April commit does, so
an earlier month could not be backed up. The old footnote counted only the newer
`SASE_AGENT=` spelling, which starts on 2026-06-27.

## Target and ground rules

- Edit `~/bob/sase_blog_contents.md` in place. It is the live vault note the request
  names, so do not work from a clone. At planning time its SHA-256 was
  `e500e20e41becceaf098551ccddad453b5b04a175f2a7d42c9a12af6be90f444`.
- Read `~/bob/AGENTS.md` first, then check `git status` and
  `bob vault-sync status --json` in the vault.
- Save a copy of the original outside the vault for the final diff. Build the whole
  result on a scratch copy, then write the note once, so a sync cannot commit a
  half-edited draft.
- Re-hash the note right before writing. If the hash changed, reapply the edits to the
  new text and keep Bryan's newer wording. If an edit's find text is gone, skip that
  edit and report it.
- Do not run Git commands that change the vault, and do not use `/sase_git_commit`
  there. `bob vault-sync` commits the note.
- Do not touch the friend's note, the `sase_blog_zettel/` files, any heading, any `→`
  link line, or any other section.

## Fixed edits

Each find string occurs exactly once in the planning-time file. Match it exactly,
including straight quotes and en dashes.

1. **Silver lining** (comment 2).
   - Find: `There's a silver lining, though: the job`
   - Replace: `There's a silver lining: the job`
2. **Response note and final paragraph** (comments 8a and 8b). Split the status
   paragraph in two.
   - Find: `/issues/new/choose). And if this post rang true`
   - Replace: `/issues/new/choose). `, then the `response_wording` sentence, then a
     blank line, then a new paragraph that starts
     `Thanks for reading! If this post rang true`. The rest of the old sentence follows
     unchanged.
3. **`[^jackson]` citations** (proofread). The quote runs to 37:24 in the publisher's
   transcript. Nobody could confirm the 2:22:33 timestamp, so it goes and the link
   stays.
   - Find: `repeats the line: at 37:14–37:20 of`
   - Replace: `repeats the line, at 37:14–37:24 of`
   - Find: ` and around 2:22:33 of [_The Pragmatic Engineer_]`
   - Replace: `. He also describes himself the same way on [_The Pragmatic Engineer_]`
4. **`[^self]` footnote** (comment 4). Replace the whole definition line with the text
   below. Use these numbers as they are, because the TODO already covers the publish-day
   recount. "June 2026" in the body does not change.

   ```markdown
   [^self]:
       TODO: Re-derive on publish day, counting commits with a line that starts with
       `AGENT=` or `SASE_AGENT=`! Last measured 2026-12-13 at sase revision
       `db1149c40e`: 9,498 of the 9,931 commits since 2026-06-01 (96%) carry an agent
       provenance marker, including 757 of the 760 since 2026-11-01. The markers record
       agent provenance, not the absence of human direction.
   ```

5. **Publish-day TODO** (proofread). Add this line to section 7 between the `[^jackson]`
   definition and the `Tree Shaker Not a Jelly Maker` link, with a blank line on each
   side. It cannot ship by accident: `just blog-publish` refuses any note that still
   contains `TODO`.

   ```markdown
   <!-- TODO (publish day): make my email visible to logged-out visitors on github.com/bbugyi200 (profile bio or profile README), and reply to PR #301 before publishing the response-expectation sentence. -->
   ```

## Decision branches

### `pride_line`

The line is
`I'm still proud to call myself a Software Engineer, and I'll be just as proud of whatever they call us next.`
It must appear exactly once in the result.

> [!decision] pride_line = end_of_6 Delete the line from section 7, along with the extra
> blank line it leaves. Add it as its own paragraph in section 6, after the paragraph
> that ends `I bet it sticks.` and before `[^gill]`. Then change
> `(I'm still an engineer! 🎉)` to `(still an engineer! 🎉)`, so that two nearby
> sentences don't both say "I'm still".

> [!decision] pride_line = end_of_7 Leave the line where it is. It now follows the
> "Thanks for reading!" paragraph. Keep `(I'm still an engineer! 🎉)` as it is.

### `email_route`

> [!decision] email_route = fix_profile No prose change. Edit 5 carries the reminder.

> [!decision] email_route = add_linkedin Replace
> `(my email is on [my GitHub profile](https://github.com/bbugyi200))` with
> `(message me on [LinkedIn](https://www.linkedin.com/in/bryan-bugyi/) or find my email on [my GitHub profile](https://github.com/bbugyi200))`.
> Keep the TODO from edit 5, because the sentence still mentions the email.

### `response_wording`

Insert the chosen label's sentence, word for word, in edit 2.

### `emphasize_us`

> [!decision] emphasize_us = italic Change `used to need us is` to
> `used to need _us_ is`.

> [!decision] emphasize_us = plain No change.

### `meantime`

> [!decision] meantime = in_the_meantime Change `Until then, the industry` to
> `In the meantime, the industry`.

> [!decision] meantime = until_then No change.

## How the endings read with every default

This is for review, not a paste source. Footnotes and links are omitted.

> **End of section 6**
>
> … But we're not there yet. In the meantime, the industry seems to have taken a liking
> to the title "Product Engineer". That feels honest enough from my perspective, while
> keeping my ego intact (still an engineer! 🎉). I bet it sticks.
>
> I'm still proud to call myself a Software Engineer, and I'll be just as proud of
> whatever they call us next.
>
> **End of section 7**
>
> … If you hit a bug or have a question, open an issue. I'll do my best to respond to
> issues and PRs, but I can't promise a timeline.
>
> Thanks for reading! If this post rang true and your company could use help building
> its software factory, I'd be grateful for an introduction (my email is on my GitHub
> profile).

## Where this differs from the report

- The report's summary says three rejections but lists four (comments 3, 5, 6, and 7).
  The individual rulings are what this plan follows.
- The report approves italics on "us" without noting that the 2026-12-12 review asked to
  "deemphasize" the same word, and that the draft dropped the italics that day. That
  history is why `emphasize_us` is a decision.
- The report writes `*us*`. This plan writes `_us_`, which renders the same and matches
  the draft's other italics.

Everything on the report's "explicitly rejected" list stays out. That includes "Google",
which Bryan added to the tooling sentence after the friend's snapshot.

## Verification

Planning dry-ran all 32 combinations of decisions on a scratch copy. Every find string
matched once and no footnote was orphaned. `bob prose format` had nothing to change on
the two copies tested: every default, and every alternative.

1. Diff the edited note against the saved copy. Every hunk must map to a fixed edit or a
   chosen branch, and all of them must fall in sections 6 and 7.
2. Confirm that `[^gill]`, `[^scale]`, `[^self]`, and `[^jackson]` each have exactly one
   reference and one definition, and that the pride line appears once.
3. Run `bob prose format -d sase_blog_contents` (a dry run) and expect no changes.
4. Render sections 6 and 7 with `pandoc -f markdown -t html` and check the italics and
   the new paragraph breaks.
5. No files in the sase repo change, so `just check` does not apply.

## Closing message

Show the focused diff, name the branch applied for each decision, and list the ruling on
each of the friend's comments. Then remind Bryan of what only he can do before
publishing:

- Make the email address visible on the GitHub profile. GitHub hides it from logged-out
  visitors today.
- Reply to PR #301. It is an outside contribution that has been open since 2026-09-20
  with no comments, so anyone who checks the new promise will find it first.
- Recount the `[^self]` numbers, and check that "a week or two after this post goes up"
  is still true.
