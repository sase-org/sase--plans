---
tier: tale
size: small
title: Rewrite the SASE blog Conclusion from Bryan's ten annotations
goal:
  The Conclusion section of Bryan's SASE blog note reads as the revised draft his ten
  annotations asked for, with sourced footnotes and nothing else in the note changed.
decisions:
  close_order:
    ask: Should the post end on the pride line instead of the job ask?
    choices:
      ask_last:
        The job ask stays the final sentence, and "even if I'm one of the last" lands
        just before it
      pride_last:
        The job ask moves up, and "even if I'm one of the last" becomes the final line
        as its own paragraph
    default: ask_last
    why:
      Your 2026-12-11 cue made the job ask the closer, and your annotation did not
      reorder it.
    answer: pride_last
  hopeful_bridge:
    ask: Should a hopeful line come right before the job ask?
    choices:
      omit:
        Nothing sits between the pride line and the ask, so the close stays short and a
        little bleak
      add:
        Adds "The good news is that there are plenty of factories left to build." before
        the ask
    default: omit
    why: You did not ask for it, and extra cheer dilutes "one of the last".
    answer: omit
  length:
    ask: Should the section be cut slightly?
    choices:
      full: Keeps the full draft, about 640 words against about 150 today
      trim:
        Drops "Some people knock the fruit loose; others turn it into something that
        keeps."
    default: full
    why: That sentence explains the jelly metaphor, which is not a common idiom.
    answer: full
  scion_name:
    ask: Should the body name Anthropic's tool "Scion"?
    choices:
      unnamed:
        Says "Anthropic's in-house replacement for git" and leaves the codename to the
        linked post
      named: Says "Scion (Anthropic's in-house replacement for git)"
    default: unnamed
    why: The description tells most readers more than the codename does.
    answer: unnamed
  laugh_emoji:
    ask: Should the RSI joke use the softer grin emoji?
    choices:
      tears: Uses 😂, the literal laugh
      grin: Uses 😄, a milder smile
    default: tears
    why: You wrote "laugh_emoji", and 😂 is the literal match.
    answer: grin
proposed_by: bbugyi200.athena.research.6g.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-12 08:21:22
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                              | Why                                                                                                        |
| ------------ | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/sase_blog_conclusion_annotation_merge/sase_blog_conclusion_annotation_merge__final.md | The lead research report resolves all ten annotations and supplies the replacement text this plan applies. |

<!-- sase:links:end -->

# Rewrite the SASE blog Conclusion from Bryan's ten annotations

## Outcome

`~/bob/sase_blog_contents.md` gets a new `## 6. Conclusion`: eight prose paragraphs and
four footnotes replace today's two paragraphs. The text below is the lead report's
consolidated draft. All ten of Bryan's annotations are accepted and none is disobeyed.
Nothing else in the note changes.

This is a vault edit only. It touches no file in the sase repo, no album record under
`sase_blog_zettel/`, and no task. No accepted SASE decision governs blog prose.

## What changed since the report

Two facts differ from the report. Follow this plan where they disagree.

1. **The baseline hash moved.** While checking the report, the planning agent ran
   `bob prose format sase_blog_contents` on the live note, believing it was a preview.
   That command writes by default. It added the missing newline at the end of the file
   and changed no words. The vault auto-sync committed and pushed that as `6de2ab9bb`.
   - Report's baseline SHA-256:
     `4e84642ac8a57addb3a4ade55dc98202ea6d693880da7a7d8c5012ebc40db54f`
   - Current baseline SHA-256:
     `4025ff3ac07c6ec6e84536884fbdb61f9704e1c9dd021570ab9ca3fd3bcc6d16`
   - Do not revert it. The formatter's canonical form includes that newline.
2. **The commit total was wrong.** The report's `[^self]` footnote says 8,308 commits
   since 2026-06-27. Git reads a bare `--since=2026-06-27` as that date at the current
   time of day, so the total drifts with the clock. Pinned to midnight at revision
   `bb33511081`, the total is 8,331. The 7,980 marked commits and the 96% both hold, as
   do the 725 of 728 since 2026-11-01. The text below already has the corrected number.

The planning agent also confirmed these against their sources:

- Every footnote and body URL loads. The issue chooser redirects to login, as expected.
- The Anthropic facts match the live post: seven people, five months, "tell Claude
  'no'", better at writing code, and "six to 12 months".
- The Gill quotes match the vault's machine-generated transcript at 18:44 and 25:15.
- Beck's credit to Jackson is in the Still Burning transcript at 37:14–37:20.

## Steps

### 1. Re-read the live note

Run `sha256sum ~/bob/sase_blog_contents.md` and read the note.

- **Hash matches the current baseline:** the prose to replace is lines 157 and 159, and
  the links are lines 161–167.
- **Hash differs, but §6 still holds the same two paragraphs** (they open "It is not
  enough to say that" and "That sounds a lot more like product management"): continue,
  and locate everything by heading and text instead of line number.
- **The §6 prose itself has changed:** Bryan has edited it since this plan. Do not
  overwrite the new wording. Ask with `/sase_questions`.

Note the latest commit that touches the file. Step 3 diffs against it:
`git -C ~/bob log -1 --format=%h -- sase_blog_contents.md`.

### 2. Replace the prose

Replace everything between the `## 6. Conclusion` heading and the first link line
(`→ [[sase_blog_zettel/swes_only_build_factories_now|…]]`) with the block below. Keep
one blank line on each side.

Keep the heading and all five `→ [[sase_blog_zettel/…]]` lines exactly as they are. The
footnotes go after the prose and before the links, which is how the introduction lays
them out. Make the change in one write, because the vault auto-sync can commit at any
moment.

This block is the text when every decision keeps its default:

```markdown
What I got, after about a year of building SASE, is a somewhat depressing conclusion. It
is not enough to say that understanding how to build software factories is crucial for
modern Software Engineers. I think it's more than that: **Building the software factory
is the ONLY job we have left.**

Let me clarify what I mean by "only". I mean the jobs a Software Engineer was once
uniquely needed for — the jobs a Product Manager was traditionally never assigned.
Writing the code. Reviewing it. Debugging it. Shepherding it into production. Talking to
users was never one of those jobs (a good PM was always doing it too), and knowing your
market still matters as much as it ever did. But the work that used to need _us_ is
turning into parts of the factory. Code review, for example, is already drifting away
from reading diffs line by line and towards checking plans and outputs.[^gill]

The first thing building a factory taught me is how fast it outgrows you. When agents
write the code, even a one-person project runs into monorepo problems in months. Small
teams are about to need the kind of tooling that companies like Netflix and Facebook
once built for thousands of engineers,[^scale] and building it still takes Software
Engineers. The team of seven that
[built Anthropic's in-house replacement for git](https://www.anthropic.com/research/redesigning-source-control)
in five months admits that Claude writes better code than they do, but it was still
their job to understand the whole system and, very often, to tell Claude "no".

So where does this end? I don't think anyone sits down and designs the master factory. I
think it gets bootstrapped, the way a compiler eventually compiles itself, with each
factory's most important product being a slightly better factory. SASE already works
this way: nearly every commit it has received since last summer was made by an agent
that SASE launched.[^self] If I'm honest about what SASE is for, it's this: SASE's
purpose is to build the next SASE (RSI = Recursive SASE Improvement 😂).

Follow that chain far enough and you reach the master factory. Once it exists, the only
expertise that keeps its value may be whatever goes into the plugins: knowing your
users, your product, and your market. That sounds a lot more like product management
than engineering to me. But we're not there yet. Until then, the industry seems to have
taken a liking to the title "Product Engineer". That seems honest enough from my
perspective, while keeping my ego intact (I'm still an engineer! 🎉). I bet it sticks.

Kent Beck likes to describe himself with a line he borrowed from the Reverend Jesse
Jackson: "I'm a tree shaker, not a jelly maker."[^jackson] Some people knock the fruit
loose; others turn it into something that keeps. I've spent the last year shaking this
tree, and this post was my attempt at making some jelly anyway. I hope it tasted good
but, if not, I'm okay with that. This post was never about SASE being ready. It was
about the interesting things that fell out of the tree. Take whichever ones you like.
You don't need SASE to use them.

I'm running too low on time, money, and tokens to keep working on SASE at the pace I
have been. To be clear, I'm not winding it down — it's still how I write software every
day — but a week or two after this post goes up, most of my time will shift towards my
job search. If you hit a bug or have a question,
[open an issue](https://github.com/sase-org/sase/issues/new/choose).

I'm still proud to call myself a Software Engineer, even if I'm one of the last. If this
post rang true and your company could use help building its software factory, I'd be
grateful for an introduction (my email is on
[my GitHub profile](https://github.com/bbugyi200)).

[^gill]:
    Harjot Gill on The Pragmatic Engineer:
    [Software factories and code reviews](https://newsletter.pragmaticengineer.com/p/software-factories-and-code-reviews)
    (2026-11-18). His short version (around 25:15): "human code review is dead, but the
    human review is not dead."

[^scale]:
    Harjot Gill again, around 18:44 in the same episode: the tooling Netflix and
    Facebook needed to ship at scale "is something that small teams are going to need
    now with AI." Anthropic's source control team agrees: "we anticipate that this class
    of problems will become more commonplace over the next six to 12 months."

[^self]:
    TODO: Re-derive on publish day! Last measured 2026-12-12 at sase revision
    `bb33511081`: 7,980 of the 8,331 commits since 2026-06-27 (96%) carry a
    `SASE_AGENT=` marker, including 725 of the 728 since 2026-11-01. The markers record
    agent provenance, not the absence of human direction.

[^jackson]:
    Beck credits Jackson whenever he repeats the line: at 37:14–37:20 of
    [_Still Burning_ S1E1 "Nobody Knows"](https://stillburningpodcast.com/episodes/nobody-knows.html)
    ([publisher transcript](https://share.transistor.fm/s/32f34c78/transcript.txt)) and
    around 2:22:33 of
    [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-kent-beck-shapes-the-software).
```

Apply any non-default decision on top of that block. The edits do not overlap, so they
combine in any order.

> [!decision] close_order = pride_last Split the last prose paragraph in two. The ask
> comes first, starting "If this post rang true". The pride line follows as the final
> prose paragraph: "I'm still proud to call myself a Software Engineer, even if I'm one
> of the last."

> [!decision] hopeful_bridge = add Insert "The good news is that there are plenty of
> factories left to build." directly before "If this post rang true".

> [!decision] length = trim Delete "Some people knock the fruit loose; others turn it
> into something that keeps." from the Kent Beck paragraph.

> [!decision] scion_name = named Change the link text so the sentence reads "The team of
> seven that [built Scion (Anthropic's in-house replacement for git)](…) in five months
> admits". Keep the URL.

> [!decision] laugh_emoji = grin Use 😄 in place of 😂. Leave the 🎉 alone.

### 3. Verify

1. `bob prose format --check sase_blog_contents` exits 0. Always pass `--check` or
   `--dry-run`, because the bare command writes to the note. The default text already
   passed this check in a scratch vault.
2. `git -C ~/bob diff <commit from step 1> -- sase_blog_contents.md` shows changes only
   inside `## 6. Conclusion`. Diff against that commit rather than `HEAD`, since
   auto-sync may have committed the edit already.
3. Each of `[^gill]`, `[^scale]`, `[^self]` and `[^jackson]` has exactly one reference
   and one definition in the note.
4. None of the text Bryan dropped or replaced is left: "I opened this post by
   admitting", "What I got instead", "roughly one user", "If I were starting over",
   "attempt at some jelly", and "the job turned out to be building the factory".
5. Read the whole section once, start to finish, as a reader would. Check that the last
   paragraph follows from the one before it.
6. `bob vault-sync status --json` shows `last_error` as null and no conflicts.

Do not commit or push in `~/bob`; the vault auto-sync does that. `just check` is not
needed, because no file in the sase repo changes.

## How each annotation is handled

| #   | Bryan's annotation                                                                                                  | What the new text does                                                                                                |
| --- | ------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| 1   | "I opened this post by admitting…" isn't great                                                                      | Dropped                                                                                                               |
| 2   | "What I got instead…" is okay                                                                                       | Kept, minus "instead", which pointed at the dropped sentence                                                          |
| 3   | Bold the "ONLY job" line                                                                                            | Bolded                                                                                                                |
| 4   | Keep the "only" paragraph through the code review example; drop the rest                                            | Cut after "plans and outputs."                                                                                        |
| 5   | Drop the "roughly one user" line                                                                                    | Dropped                                                                                                               |
| 6   | Drop the "starting over" sentences; cite Scion or the podcast; show that engineers are still needed for these tools | Cites both. Gill supports small teams needing big-company tooling, and Anthropic supports engineers still building it |
| 7   | Append the RSI joke                                                                                                 | Appended inside the sentence, with 😂                                                                                 |
| 8   | "attempt at some" → "attempt at making some"                                                                        | Changed as written                                                                                                    |
| 9   | Replace "the job turned out to be building the factory"                                                             | Uses Bryan's "even if I'm one of the last", which answers the post's opening line                                     |
| 10  | Link the GitHub profile                                                                                             | Linked; the parentheses stay, since the annotation asked only for the link                                            |

Gill is cited only for the tooling claim. At 43:00 he says distributed systems are "now
far easier to build", so he cannot support the claim that building them still takes
engineers.

## Left for Bryan before publishing

The implementer makes none of these changes. List them in the final message.

- **The email is hidden from logged-out visitors.** The GitHub profile page shows no
  email without a login, so "my email is on my GitHub profile" fails for some
  recruiters. Adding it to the profile README would fix that.
- **"Master factory" is not defined yet.** The new text assumes the introduction defines
  it, which is the open `^define-master-factory` task. That definition needs to mention
  plugins, or "whatever goes into the plugins" will not land.
- **The commit counts need a publish-day refresh.** The `[^self]` TODO says so. Use
  `--since=2026-06-27T00:00:00`, with the time, to get a stable total.
- **The podcast timestamps need one listen.** The Gill times come from a
  machine-generated transcript. The 2:22:33 Beck time comes from Bryan's own notes and
  was not re-checked.
- **Beck says "the late Reverend Jesse Jackson"** in the cited episode. The draft leaves
  out "late"; Bryan may want it.
