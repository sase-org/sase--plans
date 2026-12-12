---
tier: tale
title: Second proofread of the SASE blog Conclusion
goal:
  The Conclusion in ~/bob/sase_blog_contents.md carries the second proofread's edits,
  with the five riskiest ones set by reviewer decisions
size: small
decisions:
  closing_line:
    ask: What should the post's last line be?
    choices:
      next_title:
        '"...and I''ll be just as proud of whatever they call us next." Hopeful; accepts
        a new title'
      build_factory:
        '"...Whatever we call it next, someone still has to build the factory." Ends on
        the thesis'
      not_done:
        '"The title may change. I''m not done building." Drops the callback to the intro'
      minimal:
        '"I''m still proud to call myself a Software Engineer." Same line, no forecast'
      keep_current: '"...even if I''m one of the last." Stays as written'
    default: next_title
    why:
      Mirrors the post's first line and fixes the title contradiction the friend flagged
    answer: next_title
  thesis_strength:
    ask: Should the bold thesis soften from "is the ONLY job" to "may be the ONLY job"?
    choices:
      hedge: Change only "is the" to "may be the", as the friend suggested
      hedge_clean: Same change, and cut "I think" from the lead-in so it hedges once
      keep_strong: Leave the claim at full strength
    default: hedge
    why:
      The section's own evidence is still in progress ("is turning into", "not there
      yet")
    answer: hedge
  section_split:
    ask:
      Should the factory argument become its own section ahead of a shorter Conclusion?
    choices:
      question_heading:
        'Two sections: "6. What''s left for Software Engineers?" then "7. Conclusion"'
      final_thoughts:
        'Two sections: "6. Final Thoughts" (the friend''s name) then "7. Conclusion"'
      no_split: One section, "6. Conclusion", as now
    default: question_heading
    why: '"Final Thoughts" right before "Conclusion" reads like the same heading twice'
    answer: question_heading
  self_hosting:
    ask: What should happen to "SASE already works this way" and its commit stat?
    choices:
      reframe: Claim "a small version of this" instead; the stat and its footnote stay
      remove:
        Cut the sentence and footnote; leave a TODO in section 1 so the stat is not lost
      keep_as_is: The claim stays; only "last summer" becomes "June 2026"
    default: reframe
    why:
      SASE never built its own v2, but the 96% agent-commit stat is the post's best
      evidence
    answer: reframe
  jelly_metaphor:
    ask: What should the jelly stand for in the tree-shaker paragraph?
    choices:
      reader_jelly:
        Whatever readers make from the ideas; SASE and the post are not jelly
      tree_shaker: Something Bryan is fine not making; the paragraph ends on the fruit
      post_jelly: This post, with the "SASE isn't ready" contradiction fixed
      keep_current:
        The paragraph stays as written, including "Take whichever ones you like."
    default: reader_jelly
    why: Fixes the contradiction and still invites readers to borrow the ideas
    answer: reader_jelly
proposed_by: bbugyi200.apollo.research.94.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-12 11:59:23
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                              | Why                                                                                        |
| ------------ | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| derives-from | research:202612/sase_blog_conclusion_proofread_round2/sase_blog_conclusion_proofread_round2__final.md | Supplies the adjudicated edit list, branch texts, and decision defaults this plan executes |

<!-- sase:links:end -->

# Second proofread of the SASE blog Conclusion

The friend's 15 annotations hold up, and the second proofread adds a handful of new
fixes. This plan applies 15 fixed edits and puts the five riskiest changes in decisions.
Every decision includes a choice that leaves the text essentially as it is. No code
changes.

The full adjudication, including why each annotation was accepted or adjusted, is in
`research:202612/sase_blog_conclusion_proofread_round2/sase_blog_conclusion_proofread_round2__final.md`.

## Worth a look before approving

Three fixed edits are judgment calls that did not get a decision slot (plans are capped
at five). Send feedback to change any of them.

- **Job ask (edit 10).** The introduction request moves into the end of the status
  paragraph. The friend suggested a footnote, but the ask is the one thing this section
  wants readers to act on, and few readers open footnotes. Alternatives: an italic
  `P.S.` after the last line, or the friend's footnote on "job search".
- **Silver lining (edit 5).** This adds a bridge sentence and changes "outgrows you" to
  "can outgrow you". Bryan tried "can outgrow you" on the morning of 2026-12-12, in a
  longer rewrite of that sentence, and reverted it a minute later. The friend has now
  suggested the phrase independently.
- **Opening clause (edit 1).** This removes "In my search for control and meaning",
  which Bryan added that same morning. The friend asked to remove it, and the intro
  already covers control and identity.

## Target and ground rules

- Edit `~/bob/sase_blog_contents.md` in place. It is the live vault note the request
  names, so do not work from a clone. At planning time, the section was
  `## 6. Conclusion`, lines 155–186, and the file's SHA-256 was
  `ae6b5530d1fd481b02c4c2734d68b671dcd1840bae85218eeccf5086f378826d`.
- Re-hash the file right before editing. Bryan edits it from other machines, and the
  vault syncs on its own. If the hash differs, match by text instead of line number and
  keep the newer wording. If an edit's find text is gone, skip that edit and report it.
- Save a copy of the original outside the vault first, for the final diff.
- Do not run Git commands that change the vault. `bob vault-sync` commits the note.
- Do not touch the annotation note, the `~/bob/sase_blog_zettel/` files, or anything
  outside the Conclusion. The one exception is the TODO comment that
  `self_hosting = remove` adds to section 1.

## Fixed edits

Each find string occurs exactly once in the planning-time file. Match and replace it
exactly, including straight quotes and em dashes.

1. **Opening sentence** (friend's note 2).
   - Find:
     `In my search for control and meaning, what I got after about a year of building SASE is a somewhat depressing conclusion.`
   - Replace:
     `After about a year of building SASE, I've come to a somewhat depressing conclusion.`
2. **Scope of "only"** (note 4). This also removes the "mean… mean" and "the jobs… the
   jobs" echoes.
   - Find:
     `Let me clarify what I mean by "only". I mean the jobs a Software Engineer was once uniquely needed for — the jobs a Product Manager was traditionally never assigned.`
   - Replace:
     `By "only", I mean the jobs a Software Engineer was once uniquely needed for — the ones a Product Manager was traditionally never assigned.`
3. **Market clause** (note 5). Edit 8 keeps the users, product, and market point.
   - Delete: `, and knowing your market still matters as much as it ever did`
4. **Emphasis** (note 6).
   - Find: `used to need _us_ is`
   - Replace: `used to need us is`
5. **Silver lining and "can outgrow"** (notes 7 and 8). Keep the paragraph where it is.
   Moving it would break "Follow that chain" two paragraphs later.
   - Find: `The first thing building a factory taught me is how fast it outgrows you.`
   - Replace:
     `There's a silver lining, though: the job we have left is a big one. The first thing building a factory taught me is how fast it can outgrow you.`
6. **Anthropic team sentence** (new). This fixes "The team… they" and replaces "admits",
   which implies a reluctance the source does not show. Change only these two fragments
   and leave the link between them alone.
   - Find: `The team of seven that [built`
   - Replace: `The seven people who [built`
   - Find: `in five months admits that Claude`
   - Replace: `in five months say that Claude`
7. **What SASE is for** (note 10). Keep the RSI joke and its emoji.
   - Find:
     `If I'm honest about what SASE is for, it's this: SASE's purpose is to build the next SASE`
   - Replace, when `self_hosting` is `reframe`:
     `Taken further, that's really what SASE is for: building the next SASE`
   - Replace, otherwise: `That's really what SASE is for: building the next SASE`
8. **Plugins and domain knowledge** (note 11).
   - Find: `may be whatever goes into the plugins: knowing`
   - Replace:
     `may be the domain knowledge encoded in the plugins that hook into it: knowing`
9. **"Seems" echo** (new).
   - Find: `That seems honest enough`
   - Replace: `That feels honest enough`
10. **Job ask** (note 14). Delete the standalone paragraph that starts
    `If this post rang true` and the blank line it leaves. Then append this to the end
    of the status paragraph, after
    `[open an issue](https://github.com/sase-org/sase/issues/new/choose).` and a space:
    - `And if this post rang true and your company could use help building its software factory, I'd be grateful for an introduction (my email is on [my GitHub profile](https://github.com/bbugyi200)).`
11. **Jesse Jackson** (new). He died on 2026-02-17.
    - Find: `the Reverend Jesse Jackson`
    - Replace: `the late Reverend Jesse Jackson`
12. **`[^jackson]` overclaim** (new). Two examples do not prove "whenever".
    - Find: `Beck credits Jackson whenever he repeats`
    - Replace: `Beck credits Jackson when he repeats`
13. **`[^scale]` missing link** (new).
    - Find: `Anthropic's source control team agrees:`
    - Replace:
      `[Anthropic's source control team](https://www.anthropic.com/research/redesigning-source-control) agrees:`
14. **`[^gill]` disclosure** (new). Readers should know that Gill sells AI code review.
    - Find: `Harjot Gill on The Pragmatic Engineer:`
    - Replace:
      `Harjot Gill, CEO of CodeRabbit (an AI code-review company), on _The Pragmatic Engineer_:`
15. **`[^jackson]` italics** (new), to match `_Still Burning_`.
    - Find: `[The Pragmatic Engineer](`
    - Replace: `[_The Pragmatic Engineer_](`

## Decision branches

Apply the fixed edits first, then the chosen branches.

### Last line: `closing_line`

Replace the whole line
`I'm still proud to call myself a Software Engineer, even if I'm one of the last.`

> [!decision] closing_line = next_title
> `I'm still proud to call myself a Software Engineer, and I'll be just as proud of whatever they call us next.`

> [!decision] closing_line = build_factory
> `I'm still proud to call myself a Software Engineer, even if the title doesn't last. Whatever we call it next, someone still has to build the factory.`

> [!decision] closing_line = not_done `The title may change. I'm not done building.`

> [!decision] closing_line = minimal
> `I'm still proud to call myself a Software Engineer.`

> [!decision] closing_line = keep_current No change.

### Bold thesis: `thesis_strength`

> [!decision] thesis_strength = hedge Inside the bold sentence, change `is the ONLY job`
> to `may be the ONLY job`.

> [!decision] thesis_strength = hedge_clean Make the `hedge` change, and change
> `I think it's more than that:` to `It's more than that:`.

> [!decision] thesis_strength = keep_strong No change.

### Section split: `section_split`

The split falls just before the Kent Beck paragraph, which matches the box in the
friend's screenshot.

> [!decision] section_split = question_heading Rename `## 6. Conclusion` to
> `## 6. What's left for Software Engineers?` and insert `## 7. Conclusion` before the
> Kent Beck paragraph.

> [!decision] section_split = final_thoughts Rename `## 6. Conclusion` to
> `## 6. Final Thoughts` and insert `## 7. Conclusion` before the Kent Beck paragraph.

> [!decision] section_split = no_split Leave the heading, footnotes, and zettel links
> where they are.

For either split, footnotes and zettel links follow the text that uses them:

- **Section 6** ends with `[^gill]`, `[^scale]`, and `[^self]` (if kept), then the
  `SWEs Only Build Factories Now` link and its two indented children.
- **Section 7** ends with `[^jackson]`, then the `Tree Shaker Not a Jelly Maker` and
  `Out of Tokens` links.

### Self-hosting claim: `self_hosting`

The sentence to change is
`SASE already works this way: nearly every commit it has received since last summer was made by an agent that SASE launched.[^self]`
Leave the compiler sentence before it alone. Never change the numbers in `[^self]` or
its publish-day TODO.

> [!decision] self_hosting = reframe Replace it with
> `SASE already does a small version of this: nearly every commit it has received since June 2026 was made by an agent that SASE launched.[^self]`

> [!decision] self_hosting = remove Delete the sentence and the `[^self]` definition.
> Under `## 1. What is SASE?`, add this on its own line after the `TODO`, with a blank
> line on each side:
> `<!-- TODO: Consider citing the agent-commit stat here (96% of commits since 2026-06-27 carry SASE_AGENT=). The old [^self] footnote is in this note's git history. -->`

> [!decision] self_hosting = keep_as_is Change only `since last summer` to
> `since June 2026`. "Last summer" becomes ambiguous if the post goes up in January, and
> June 2026 matches the footnote.

### Tree shaker and jelly: `jelly_metaphor`

Keep the paragraph's first two sentences, with "the late" from edit 11. Replace
everything from `I've spent the last year shaking this tree` to the end of the
paragraph. Every branch except `keep_current` also drops "Take whichever ones you like.
You don't need SASE to use them." (note 13).

> [!decision] jelly_metaphor = reader_jelly
> `I've spent the last year shaking this tree, and SASE still isn't jelly. But this post was never about SASE being ready. It was about the interesting things that fell out of the tree. I hope you found a few worth making jelly out of.`

> [!decision] jelly_metaphor = tree_shaker
> `I've spent the last year shaking this tree, and I'm okay with not being the one who makes the jelly. This post was never about SASE being ready. It was about the interesting things that fell out of the tree.`

> [!decision] jelly_metaphor = post_jelly
> `I've spent the last year shaking this tree, and SASE still isn't jelly. This post is the closest I've come to making some, so I hope it tasted good. It was never about SASE being ready. It was about the interesting things that fell out of the tree.`

> [!decision] jelly_metaphor = keep_current No change beyond "the late".

## How it reads with every default

Use this to review the prose. It is not a paste source: the approved decisions win
wherever they differ. Footnotes and zettel links are omitted.

> **6. What's left for Software Engineers?**
>
> After about a year of building SASE, I've come to a somewhat depressing conclusion. It
> is not enough to say that understanding how to build software factories is crucial for
> modern Software Engineers. I think it's more than that: **Building the software
> factory may be the ONLY job we have left.**
>
> By "only", I mean the jobs a Software Engineer was once uniquely needed for — the ones
> a Product Manager was traditionally never assigned. Writing the code. Reviewing it.
> Debugging it. Shepherding it into production. Talking to users was never one of those
> jobs (a good PM was always doing it too). But the work that used to need us is turning
> into parts of the factory. Code review, for example, is already drifting away from
> reading diffs line by line and towards checking plans and outputs.
>
> There's a silver lining, though: the job we have left is a big one. The first thing
> building a factory taught me is how fast it can outgrow you. When agents write the
> code, even a one-person project runs into monorepo problems in months. Small teams are
> about to need the kind of tooling that companies like Netflix and Facebook once built
> for thousands of engineers, and building it still takes Software Engineers. The seven
> people who built Anthropic's in-house replacement for git in five months say that
> Claude writes better code than they do, but it was still their job to understand the
> whole system and, very often, to tell Claude "no".
>
> So where does this end? I don't think anyone sits down and designs the master factory.
> I think it gets bootstrapped, the way a compiler eventually compiles itself, with each
> factory's most important product being a slightly better factory. SASE already does a
> small version of this: nearly every commit it has received since June 2026 was made by
> an agent that SASE launched. Taken further, that's really what SASE is for: building
> the next SASE (RSI = Recursive SASE Improvement 😄).
>
> Follow that chain far enough and you reach the master factory. Once it exists, the
> only expertise that keeps its value may be the domain knowledge encoded in the plugins
> that hook into it: knowing your users, your product, and your market. That sounds a
> lot more like product management than engineering to me. But we're not there yet.
> Until then, the industry seems to have taken a liking to the title "Product Engineer".
> That feels honest enough from my perspective, while keeping my ego intact (I'm still
> an engineer! 🎉). I bet it sticks.
>
> **7. Conclusion**
>
> Kent Beck likes to describe himself with a line he borrowed from the late Reverend
> Jesse Jackson: "I'm a tree shaker, not a jelly maker." Some people knock the fruit
> loose; others turn it into something that keeps. I've spent the last year shaking this
> tree, and SASE still isn't jelly. But this post was never about SASE being ready. It
> was about the interesting things that fell out of the tree. I hope you found a few
> worth making jelly out of.
>
> I'm running too low on time, money, and tokens to keep working on SASE at the pace I
> have been. To be clear, I'm not winding it down — it's still how I write software
> every day — but a week or two after this post goes up, most of my time will shift
> towards my job search. If you hit a bug or have a question, open an issue. And if this
> post rang true and your company could use help building its software factory, I'd be
> grateful for an introduction (my email is on my GitHub profile).
>
> I'm still proud to call myself a Software Engineer, and I'll be just as proud of
> whatever they call us next.

## Leave alone

Quote style, the "Writing the code. Reviewing it." fragments, "I bet it sticks.", both
emojis, the "I'm not winding it down" sentence, "a week or two after this post goes up",
both Gill quotes, Beck's 2:22:33 timestamp, and every existing URL.

## Where this differs from the report

- The report's decision text was too long for the plan schema, so labels and reasons are
  shortened here. The full branch wording is above.
- `closing_line` and `jelly_metaphor` gained a `keep_current` choice, so every decision
  can be declined.
- Edit 5 says "the job we have left", not "the one job we have left". The report's
  version reasserts the claim that `thesis_strength = hedge` softens and repeats "one…
  one".
- Git history puts the "can outgrow" revert on 2026-12-12, not 2026-12-11.
- The report's optional TODO comment about email visibility is not added to the prose.
  It goes in the closing message instead.

## Verification

Planning dry-ran every combination of decisions on a scratch copy. Each find string
matched exactly once and no footnote was orphaned. With every default,
`bob prose format` had nothing to change.

1. Diff the edited note against the saved copy. Every hunk must map to a fixed edit or a
   chosen branch.
2. Confirm each footnote reference has exactly one definition and no definition is
   unused. Check `[^self]` in particular when `self_hosting = remove`.
3. Run `bob prose format -d sase_blog_contents` (a dry run) and expect no changes and no
   findings. Run `bob prose outline sase_blog_contents` and check that the headings
   number in order.
4. No files in the sase repo change, so `just check` does not apply.

## Closing message

Show the focused diff and name the branch applied for each decision. Then list the
publish-day items this plan leaves alone:

- GitHub hides a profile's email from logged-out visitors. Put the address somewhere
  public, or point the parenthetical at a contact route that works without a login.
- Re-derive the `[^self]` numbers if the footnote stays, and confirm that "a week or
  two" still holds.
- Check the issue chooser from an account that is not a collaborator.
- The Conclusion says "the master factory" and "the plugins" as if they were already
  introduced, but the current intro mentions neither. The `^define-master-factory` task
  in `sase_blog_v1_draft` already covers the first; plugins need an earlier mention too.
- The heading `## 4. Why SASE is still NOT ready?` needs "Why is SASE still NOT ready?"
  or no question mark.
- Beck's 2:22:33 timestamp in `[^jackson]` was not checked against the audio.
