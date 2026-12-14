---
tier: tale
title: Fix the two page 9 annotations on the not-ready report
goal:
  §4 has its new heading, §1 and §4 no longer contradict each other on quality, and each
  of the eight records shows one up-to-date cue card.
size: medium
decisions:
  heading:
    ask: Should §4 take the heading you proposed on page 9?
    choices:
      falls_short:
        '"Why SASE falls short of the master factory"; the intro must define the term
        before you publish'
      falls_short_question:
        The same words ending in "?", as you typed it; it reads as a statement with a
        question mark
      still_not_ready:
        '"Why SASE still isn''t ready"; plainer, and nothing in §4 waits on the intro'
    default: falls_short
    why: It's your idea, and it gives the master factory a job between the intro and §5.
    answer: falls_short
  quality_claim:
    ask: How should the §1 claim stop contradicting §4?
    choices:
      admit_the_slop:
        Keep "code quality", then say it's a priority, not a guarantee, and that SASE
        still has slop
      per_change_rigor:
        Say "operator control and per-change rigor" and never promise quality at all
    default: admit_the_slop
    why:
      It keeps your wording, and admitting the slop in §1 makes §4 read as the answer.
    answer: admit_the_slop
  timing:
    ask:
      When should this run, given the bob-cli-xs epic is about to migrate the same
      album?
    choices:
      next_safe_gap:
        As soon as neither migration phase is active; probably within a day, maybe
        before the migration
      after_epic:
        Only after the whole epic closes; no overlap, but you may wait days for the new
        cards
    default: next_safe_gap
    why:
      The writes take seconds, and a note on the bead tells the migration to wait for
      them.
    answer: next_safe_gap
  summary_line:
    ask: Should the post's summary line use the new heading's wording too?
    choices:
      keep: Stays "why it still isn't ready", so link previews keep the plain warning
      match:
        Becomes "why it falls short of the master factory", which means nothing before
        the post is read
    default: keep
    why: Link previews reach people who haven't met the term yet.
    answer: keep
proposed_by: bbugyi200.athena.research.6n.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-13 23:14:19
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                                      | Why                                                                                                                                      |
| ------------ | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/sase_blog_page9_heading_and_contradiction/sase_blog_page9_heading_and_contradiction__final.md | Recommends the new heading, the two-sided fix for the quality contradiction, and the card and claim text this plan corrects and applies. |

<!-- sase:links:end -->

# Plan: Fix the two page 9 annotations on the not-ready report

You were right: page 9 has the only two annotations that need work. This plan handles
both, all in `~/bob`. **No file in the sase repo changes.**

- **Heading.** §4 becomes "Why SASE falls short of the master factory", in the post and
  in the album's section label. The opener still says "isn't ready" in those words,
  because the Conclusion points back to them.
- **Contradiction.** Both sections are true, at different scales. SASE checks one change
  at a time, and slop builds up between changes. The §1 claim now admits that, and the
  AI Slop card opens with it. The proof is your own example: the 13 copies of
  `is_relative_to` arrived in 13 separate commits.

Fixing those two well touches eight records: all six in `not_ready`, plus one in `what`
and one in `intro`. Seven get a new `claim:`, all eight get one fresh cue card, and 11
older notes get `#hide`. The page 8 highlights had no comments, but they shaped two
cards: Too Complex answers the "of course it's messy" objection again, and Fighting Slop
now leads with something readers can steal.

This follows
`research:202612/sase_blog_page9_heading_and_contradiction/sase_blog_page9_heading_and_contradiction__final.md`,
which said to build it. You haven't reviewed that report; it was written after you
launched this.

## Where this plan differs from the report

I checked the report against the vault and the sase repo, then rehearsed the whole pass
on a throwaway copy of the vault. The rehearsal ended with one visible card per record
and 0 errors, both before and after the album is bound to the post.

1. **Three `Job:` lines were too long.** The report said all eight fit in 140
   characters, the limit for the field the migration copies them into. Three were 147,
   160 and 208. All eight now fit.
2. **"Every copy passed checks the day it landed" can't be shown.** What I could confirm
   is that 13 commits each added one copy, 5 more only moved one, and nothing in SASE
   checks for duplicates. The card says that instead.
3. **"These tools look at the whole codebase" isn't true of all four.** It fits
   `symvision` and Footprint, but not feature flags or bead triage. What they share is
   that they keep working after a change lands, so the card says that.
4. **The §1 claim read oddly.** "That's a priority, not a guarantee" seemed to mean the
   waiting. It now says "Quality is the priority, not a guarantee".
5. **Your task stays open.** The report ticks off `^address-actionable`. This plan
   leaves it for you, as the Future Work merge did.
6. **The migration gets a real check.** The report said not to overlap with it. Step 1
   looks at both machines and leaves a note on the bead.

## The report's other open questions

Four are decisions above. The rest use the report's default; say so in feedback to
change one.

| Question                                   | Answer                                                             |
| ------------------------------------------ | ------------------------------------------------------------------ |
| Who does it?                               | One agent in one sitting, through `bob`.                           |
| Mark anything `placed`?                    | No. §4 is still a `TODO`.                                          |
| Add _The Master Algorithm_ to the library? | Not now. Do it before you write the intro paragraph that cites it. |
| Put the report's figure in the vault?      | No. The cards say the same thing in words.                         |
| Aim for a hidden-note count?               | No. The test is one visible card per record.                       |

## Rules

- Change records and the album only through `bob`, with a dry run (`-d`) before each
  write. The one exception is adding `#hide`, which has no command.
- Never write a card into a file by hand, because that skips the agent signature. Pass
  each card as one argument from a script (`subprocess.run([...])`), since the text has
  backticks and quotes.
- Leave `status:`, `section:`, `role:`, `host:` and `order:` alone, and don't edit
  anything under `sase_blog_zettel/tracks/`.
- Write no prose in the post.
- Keep scratch files in a temp directory. To rehearse on a vault copy, point `BOB_DIR`,
  `BOB_VAULT_SYNC_LOCK_FILE` and `BOB_VAULT_SYNC_STATE_FILE` at it, and give it its own
  Git remote. Otherwise `bob` refuses, or writes to the live sync status.

## Step 1: Check that it's safe

Two phases of the `bob-cli-xs` epic edit this same album and post: `.12` migrates the
records, and `.13` removes the arrow lines. This work must never overlap with either.

Run `bob vault-sync`, then gather:

- `sase bead read` for `bob-cli-xs.12` and `bob-cli-xs.13`. Only `CLOSED` means
  anything; both have said `IN_PROGRESS` since launch.
- `sase agent list -j` on athena **and** apollo, one of them over SSH. Look for agents
  whose names start with `bob-cli-xs.12` or `bob-cli-xs.13`.
- `grep '^prose:' ~/bob/sase_blog_zettel.md`

| What you find                                         | What to do                                        |
| ----------------------------------------------------- | ------------------------------------------------- |
| No `prose:` line, and both phases are still `WAITING` | Go. Put the hold note on `.12`.                   |
| `.12` is closed and `.13` is still `WAITING`          | Go, and set `placement` too. Hold note on `.13`.  |
| Both are closed                                       | Go, and set `placement` too. No hold note needed. |
| Either has started but isn't closed                   | Wait                                              |
| A machine can't be reached, or the evidence disagrees | Wait                                              |

**To wait,** change nothing and use `/sase_monitor` to poll every 10 minutes for up to
24 hours, resuming at this step. If it times out, stop and tell Bryan what's blocking.

> [!decision] timing = after_epic Use only the "Both are closed" row, and treat every
> other row as "Wait". If the 24 hours run out, report that the epic isn't finished.

**Then check the vault is as expected:**

- The eight records, the §4 heading and the album label should be unchanged since
  2026-12-13 19:46, apart from what the migration did. If Bryan has edited a claim, keep
  his wording and say so at the end. If someone added a note, work it into the card or
  leave it visible and say so.
- `bob albums sync -d` should be current. Save the output of `bob albums check` and
  `bob records check` to compare against later.

**Last, place the hold.** Save the vault's commit SHA. Add the hold note with
`sase bead note <full id>`, then check once more that the phase is still `WAITING`:

> IN PROGRESS: updating eight sase_blog_zettel records, the not_ready label and the §4
> heading, per the plan not_ready_page9_fixes. Please don't touch the album or the post
> until this note says DONE.

Run steps 2–4 from one script, back to back. The rehearsal took about 10 seconds.

## Step 2: Change the heading and label

Do both together, since the bound album matches labels to headings by their words.

1. **Album.** `bob albums update sase_blog_zettel -i <file>`, with `expect` taken from
   `schema_fingerprint` in `bob albums list -f json`. Leaving out `emoji` keeps the 🛑.

   ```json
   {
     "schema_version": 1,
     "expect": "sha256:…",
     "ops": [
       {
         "op": "choice.set",
         "field": "section",
         "value": "not_ready",
         "set": {
           "label": "Why SASE falls short of the master factory",
           "description": "Honest limits: the complexity and slop that keep SASE short of the master factory, and why it isn't ready."
         }
       }
     ]
   }
   ```

2. **Post.** In `~/bob/sase_blog_contents.md`, replace the one line
   `## 4. Why SASE is still NOT ready?` with
   `## 4. Why SASE falls short of the master factory`. Match the text, not the line
   number, and change nothing else.

3. **Your definition task.** In `~/bob/sase_blog_v1_draft.md`, add one sub-bullet to
   `^define-master-factory`, after its `LINKED FROM` line:

   ```text
   	- The §4 heading "Why SASE falls short of the master factory" needs this in the intro before the post goes up. What to say: [[sase_blog_zettel/swes_build_the_software_factory|SWEs Build the Software Factory]]
   ```

> [!decision] heading = falls_short_question Add "?" to the end of the heading, the
> label, and both places the heading is quoted (the sub-bullet above and the **Needed
> by** line of the `swes_build_the_software_factory` card).

> [!decision] heading = still_not_ready Use `Why SASE still isn't ready` for the heading
> and label, leave the album description as it is, and skip item 3. In the cards:
>
> - `sase_is_too_complex`: start **Open with** at "SASE **isn't ready**.", dropping the
>   master factory sentences, and remove "the intro defines "master factory";" from the
>   verify list.
> - `swes_build_the_software_factory`: the **Needed by** line becomes "What's left for
>   Software Engineers?, which uses "master factory" without explaining it. Moving the
>   commit and line counts to SASE is Too Complex makes the room." Keep its link.

> [!decision] summary_line = match In the post's frontmatter `summary:`, replace "why it
> still isn't ready" with "why it falls short of the master factory". In the
> `sase_is_too_complex` card, "because the post's summary and the Conclusion's … both
> point back to them" becomes "because the Conclusion's … points back to them".

## Step 3: Update the eight records

For each record, set the claim and add the card in one command, dry run first:

```bash
bob records update sase_blog_zettel <stem> -s 'claim=<claim>' -n '<card>'
```

If step 1 said to set `placement`, add `-s 'placement=<text>'` with the card's `Job:`
text, word for word.

### `sase_is_too_complex`

Claim:

```text
My biggest failure in building SASE was never designing a policy for saying no to a feature. The `toobig_split` routine keeps my files small, but nothing kept the number of features small.
```

Card:

```text
⚓ Anchor · Not-ready beat 1 of 2, the opener and the diagnosis · Carries: [[sase_blog_zettel/breadth_and_depth|Breadth and Depth]], [[sase_blog_zettel/delete_stuff|Delete Stuff]]. — **Job:** tell someone thinking of depending on SASE that it isn't ready, then own the one failure that explains the rest.
  - **Open with:** what a master factory is, in half a sentence (the intro has the full definition). SASE isn't one. More to the point, SASE **isn't ready**. Use those words, because the post's summary and the Conclusion's "this post was never about SASE being ready" both point back to them. Then the warning, said once: it's alpha software with ~1 user, nobody has audited its security, it launches agents with their permission prompts turned off, and it may never be ready.
  - **Move here from the intro:** the commit and line counts and their footnote, next to "~1 user" (your to-do in [[sase_blog_v1_draft#^v1-why-sase-not-ready]]). That leaves room in the intro for the master factory definition.
  - **Say:** name the obvious objection and answer it. Of course a year-old solo tool is messy, but what's missing isn't a weekend of cleanup. It's a policy for saying no to a _feature_. You capped file size early (19 days after the first prototype commit), and `toobig_split` still enforces that cap, so the files stayed small while the feature list kept growing. SASE takes care of each piece and loses track of the whole; [[sase_blog_zettel/ai_slop|AI Slop]] picks that thread up. Give one dated number: you used about 239 of the 3,755 features in SASE's own catalog from Oct 27 to Dec 12. Then Breadth and Depth as the cause, and Delete Stuff as the fix already under way.
  - **If you want a number that's harder to argue with:** SASE has 570 commands, and 241 of them were never run in those 46 days, by you or by any agent.
  - **Skip:** _The Master Algorithm_ (the intro credits it), the bigger master factory argument and monorepos (What's left for Software Engineers? owns both), whether Fable 5.2 could be the architect, and any promise to clean up.
  - **Length:** ~200–280 words with both folds. **[VERIFY on publish]:** the intro defines "master factory"; both usage numbers (research:202612/sase_footprint_two_machines); the commit and line counts; still no security audit; and the cap's history (first prototype commit 2025-10-20, `pylimit` added 2025-11-08, both in your dotfiles repo).
```

### `breadth_and_depth`

Claim:

```text
I have taken a breadth-first approach with SASE, exploring whichever areas of agentic development that I had use for at the time, and a little attention goes a long way nowadays.
```

Card:

```text
📎 Fold → [[sase_blog_zettel/sase_is_too_complex|SASE is Too Complex]] · Not-ready beat 1 of 2, 1–2 sentences right after the failure — **Job:** explain how one person ends up with this much software, without apologizing for exploring.
  - **Say:** you went breadth-first, building in whichever areas you had a use for at the time, and with agents a little attention is enough to grow a whole subsystem.
  - **Skip:** a second tour of those areas (SASE's Abstractions owns it), bragging about output, and the 824 of 3,732 figure in the hidden 2026-12-07 Rec. It's out of date; the anchor has the current number.
```

### `delete_stuff`

Claim:

```text
I should delete before I build: SASE already built and then removed two ways for agents to recall old context once it was clear nothing needed them, and more features deserve the same fate.
```

Card:

```text
📎 Fold → [[sase_blog_zettel/sase_is_too_complex|SASE is Too Complex]] · Not-ready beat 1 of 2, its last 2–3 sentences — **Job:** end the complexity beat on something you already did, not a promise.
  - **Say:** delete before you build. You built two ways for agents to recall old context, then removed both because nothing you had needed them. Notes loaded by keyword lasted about seven weeks; episode recall lasted about three, and removing it took out about 20,000 lines.
  - **What readers can steal:** wait until you have the material before you build the machinery that searches it.
  - **Skip:** agent hijacking (you kept it; [[sase_blog_zettel/agents_are_single_turn|Agents Are Single-Turn]] carries it), the terms "corpus" and "dynamic memory", and naming what you'll delete next. Tell this story only here: the "every wrong way possible" joke in [[sase_blog_zettel/memory|AGENTS.md Files are Not Enough]] sets it up.
  - **[VERIFY on publish]:** `e8c2f14bb6` (keyword notes, 2026-04-12 to 05-31) and `37973b8b3f` (episode recall, 2026-05-26 to 06-15; 20,653 lines deleted, tests included). The reasoning is in decisions:corpus-before-mechanism.
```

### `ai_slop`

Claim:

```text
I've noticed four kinds of AI slop (backward-compatibility cruft, unused features, duplicated logic, and prompt debt), and SASE has fallen victim to every one of them.
```

Card:

```text
⚓ Anchor · Not-ready beat 2 of 2, the evidence · Carries: [[sase_blog_zettel/fighting_slop|Fighting Slop]], [[sase_blog_zettel/mentors|Mentors]]. — **Job:** answer "if SASE picks quality over speed, why is its own code sloppy?", then show four kinds of slop, one example each.
  - **Open with:** the contradiction, before a reader finds it. Earlier you said SASE picks quality over speed, and it does, one change at a time. Slop builds up _between_ changes, where few of SASE's checks look. Say what AI slop is in the same breath. Write "earlier", not a section number, because publishing strips the numbers.
  - **Say:** the four kinds from your 2026-12-04 note, one example each. Start with the one that proves the point:
    - **Duplicated logic:** 13 copies of one small helper, `is_relative_to`, which Python's standard library already has. They arrived in 13 separate commits from May to October 2026. Each one looked harmless on its own, and nothing in SASE checks for duplicates.
    - **Backward-compatibility cruft:** the import half of agent syncing. Two generations of it were kept working for no remaining users until you deleted it on 2026-09-05 (about 15,000 lines).
    - **Prompt debt:** explain the term first (stale instructions that agents keep obeying). Your best example is this post: one task you finished by dictating in June became a "dictation is non-negotiable" rule that research agents kept repeating for months ([[ref/chat/why_agents_say_dictate|Why research agents keep telling you to dictate]]).
    - **Unused features:** Mentors, saved for last.
  - **Skip:** "SASE's quality is for _other_ projects". Agents launched by SASE make nearly every commit to SASE, as What's left for Software Engineers? says, so that line makes the contradiction worse. Also skip arguing complexity again (beat 1 owns it), other people's slop, and how any tool works (SASE's Abstractions owns that).
  - **Pairs with:** [[sase_blog_zettel/optimal_experience_not_optimal_performance|Optimal Experience, Not Optimal Performance]], which now admits the slop in one sentence, so this beat reads as the answer.
  - **Length:** ~200–280 words with both folds. **[VERIFY on publish]:** the importer deletion (`b5b3a984f2`; 15,439 lines, tests included), the 13 copies (`git grep -nE 'def _?is_relative_to\(' -- src` in sase), and their history (`git log -G'def _?is_relative_to\(' -- src`; 13 commits add a copy and 5 more only move one).
```

### `fighting_slop`

Claim:

```text
Feature flags, custom linters (e.g. `symvision`), bead triage, and feature usage tracking (e.g. `sase footprint`) are useful tools in our "slop fighting" arsenal.
```

Card:

```text
📎 Fold → [[sase_blog_zettel/ai_slop|AI Slop]] · Not-ready beat 2 of 2, 2–4 sentences woven into the examples, before Mentors — **Job:** answer "so what are you doing about it?" without sounding like it's handled.
  - **What readers can steal:** a check that only sees the diff misses slop that builds up between changes, so use tools that keep looking after a change lands.
  - **Say:** pair each tool with the slop it catches, then admit the gap:
    - **Feature flags → compatibility cruft.** Every flag comes with a task to delete the old path. 72 of 79 are closed, including the one behind the old importer.
    - **Bead triage → prompt debt.** Agents have filed 63 reports of out-of-date instructions, and about half are closed. (This is your 2026-12-04 "Mention bead triage!" note.)
    - **`symvision` → unused code.** It fails the check when nothing uses a public function. One pass in September flagged 26.
    - **`sase footprint` → unused features.** So far it only tracks them; its first deletion list is due Dec 26. Claim tracking, not results.
    - **The gap:** nothing you've built looks for duplicated logic, which is how 13 copies got in.
  - **Skip:** `toobig_split` (beat 1 uses it), a list of tools with no catches, and how beads work (How I use SASE and SASE's Abstractions own that).
  - **[VERIFY on publish]:** flag and report counts (`sase bead list -T flag -s all -n 0`, then `-T memory`), `47e281b7a0` for the 26, and whether Footprint has led to a deletion by then.
```

### `mentors`

Claim:

```text
Mentors are SASE's automated code reviewers: background agents that review a commit and leave comments for me to accept or reject one by one. They are fully built, and I don't recommend them.
```

Card:

```text
📎 Fold → [[sase_blog_zettel/ai_slop|AI Slop]] · Not-ready beat 2 of 2, the 2–3 sentences that end the section — **Job:** the post's one "don't use this": a feature you finished, stopped using, and don't recommend.
  - **Say:** what mentors are, in half a sentence (background agents that review a commit and leave comments for you to accept or reject one by one). Then that they're fully built, that you deleted your last mentor profiles in August 2026, and that you don't recommend them. The warning is the point (your 2026-12-08 annotation). The reason is noise: an agent fixes every nit a reviewer raises, and each fix means another commit and another review.
  - **Credit:** the noise argument is Addy Osmani's, so quote or footnote [[ref/blogs/solving_code_review_at_anthropic#^h-dcac62073a6d|How the Claude Code team does code review]]. Your part is your 2026-10-23 comment on it: "This feels like the problem I was having with mentors."
  - **Skip:** the usage receipts (kept in a hidden note above), calling mentors a plugin (they're core code), and Anthropic's fixes for the noise, which SASE doesn't have.
  - **Before the post goes up:** SASE's own guide, `docs/guides/get-automated-code-review.md`, still recommends mentors with no warning. Add one.
  - **[VERIFY on publish]:** there are still no mentor profiles in your config, and `21da671e2b` (2026-08-09) is still the commit that removed the last two.
```

### `optimal_experience_not_optimal_performance` (section `what`)

Claim:

```text
SASE deliberately trades speed, both of implementation and of response, for code quality, scalability, and token efficiency, and I pay for that trade in waiting. Quality is the priority, not a guarantee: SASE's own code still has slop in it.
```

Card:

```text
📎 Fold → [[sase_blog_zettel/mayor_vs_cockpit|Mayor vs Cockpit]] · one named design trade, 2–3 sentences — **Job:** state the speed-for-quality trade and what it costs you, and admit that SASE's own code still has slop.
  - **Why the claim changed:** "SASE explicitly chooses code quality" contradicted [[sase_blog_zettel/ai_slop|AI Slop]] (your 2026-12-13 comment, [[ref/chat/sase_blog_why_not_ready#^h-455c4955415b|page 9]]). Both are true at different scales. SASE's checks work on one change at a time, and slop builds up between changes.
  - **Say:** the trade, the waiting, and one sentence admitting the slop. Stop there; AI Slop explains why.
  - **Skip:** "what SASE gives _other_ projects". SASE is mostly built by SASE, so that excuse doesn't hold.
  - **If What is SASE? runs long:** this is an easy one to cut. Its triage vote was split (2F 2C 1L), and Mayor vs Cockpit stands without it.
```

> [!decision] quality_claim = per_change_rigor Use this claim instead:
>
> ```text
> SASE deliberately trades speed, both of implementation and of response, for operator control, per-change rigor, scalability, and token efficiency, and I pay for that trade in waiting.
> ```
>
> Then make these replacements in the cards:
>
> - `optimal_experience_not_optimal_performance`: the `Job:` becomes "state what SASE
>   trades speed for, and what that trade costs you." **Say** becomes "the trade and the
>   waiting. Stop there; AI Slop explains where rigor on each change runs out."
> - `ai_slop`: in the `Job:`, "if SASE picks quality over speed" → "if SASE is strict
>   about every change". In **Open with**, "Earlier you said SASE picks quality over
>   speed, and it does, one change at a time." → "Earlier you said SASE trades speed for
>   rigor on every change." **Pairs with** ends "which promises rigor on each change,
>   not quality overall."

### `swes_build_the_software_factory` (section `intro`)

No claim change. Card:

```text
📎 Fold → intro frame of [[sase_blog_contents]] · both factory definitions, stated once — **Job:** define "software factory" and "master factory" once, so the rest of the post can use both terms.
  - **Software factory:** takes intent and domain knowledge in, and puts working software out.
  - **Master factory:** one factory that any company could plug into. What you bring (your users, your product, your market) arrives as **plugins**, which is the idea What's left for Software Engineers? ends on. Nobody has built one, SASE included. Credit Pedro Domingos's _The Master Algorithm_ as the inspiration.
  - **Needed by:** the heading "Why SASE falls short of the master factory". Don't publish it until this definition is in the intro ([[sase_blog_v1_draft#^define-master-factory]]). Moving the commit and line counts to [[sase_blog_zettel/sase_is_too_complex|SASE is Too Complex]] makes the room.
  - **Skip:** a summary of the book, any quote from it until you've saved it with `bob ref create` and checked the wording, presenting the master factory as a sure thing, and defining it as "has every feature" or "needs no people".
  - **Alt:** the opening bridge of [[sase_blog_zettel/sase_is_a_meta_harness|SASE Is a Meta-Harness]], if the intro gets too long.
```

## Step 4: Hide the older notes and sync

Add ` #hide` to the end of the first line of each note below. Match each by its date and
opening words, require exactly one match, and change nothing else. Sub-bullets are
hidden with their parent.

| Record                                       | Notes to hide                                                    | Count |
| -------------------------------------------- | ---------------------------------------------------------------- | ----: |
| `sase_is_too_complex`                        | 2026-12-12 13:00 card; 2026-12-13 19:46 "The 2026-12-12 cue's…"  |     2 |
| `breadth_and_depth`                          | 2026-12-12 13:00 card                                            |     1 |
| `delete_stuff`                               | 2026-12-12 13:00 card                                            |     1 |
| `ai_slop`                                    | 2026-12-12 13:00 card                                            |     1 |
| `fighting_slop`                              | 2026-12-12 13:00 card; 2026-12-13 19:46 "The 2026-12-12 cue's…"  |     2 |
| `mentors`                                    | 2026-12-12 13:00 card                                            |     1 |
| `optimal_experience_not_optimal_performance` | 2026-12-08 19:17 "📎 Fold →"; 2026-12-08 19:17 "PROPOSED CLAIM:" |     2 |
| `swes_build_the_software_factory`            | 2026-12-08 19:17 "📎 Fold →"                                     |     1 |

Then run `bob albums sync` and `bob vault-sync`.

## Step 5: Check it

- Each of the eight records shows exactly one visible note: the new signed card, with
  its indents and links intact. On today's vault, `tracks/section/not_ready.md` should
  report 6 zettels and 31 hidden notes.
- Compared with the saved SHA, the records differ only in `claim:`, the new card and the
  `#hide` tags, plus `placement` if step 1 called for it. The post differs by one line,
  or two with `summary_line = match`.
- `bob prose outline sase_blog_contents` lists the new §4 heading, and nothing outside
  old reports, captures and hidden notes still uses the old one. Leave the title of your
  `^v1-why-sase-not-ready` task as it is.
- `bob albums sync -d` is current, and both checks show 0 errors and nothing new
  compared with step 1. If the album is bound, `not_ready` must show as `matched` in
  `bob albums list -f json`.
- `_conflicts/sync_conflicts.md` has no new entry from this run.

**If a check fails and the fix isn't obvious,** restore only the files this plan touched
from the saved SHA, as long as nobody else has changed them since. Run `bob vault-sync`,
update the hold note, and report.

## Step 6: Release the hold

Rewrite the hold note with `sase bead note <id> -e <N>`, whether this worked or was
rolled back. Re-read the bead first, since note numbers can shift. On success it says:

- DONE, with the vault commit. Re-read the vault before taking a baseline.
- The new §4 heading and the matching `not_ready` label.
- The eight record names. Take each one's `placement` from its newest `Job:` line; all
  are under 140 characters.
- Nothing else moved: sections, roles, hosts, story order and arrow lines are the same.

Tell Bryan what changed, anything kept from his own edits, and that
`^address-actionable` is ready for him to close.

## Not part of this

- Writing §4 or the intro definition, or moving the counts. The cards say where each
  goes.
- The security audit (`^exhaustive-security`), which is real engineering work with its
  own task.
- Adding a warning to the mentors guide in the sase docs. The Mentors card keeps that
  reminder for before the post goes up.
- A fresh PDF of the section. `bob ref create` can make one after this lands.
