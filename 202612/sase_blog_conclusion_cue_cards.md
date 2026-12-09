---
tier: epic
title: Conclusion cue cards — one visible guidance bullet per Conclusion record
goal: Each of the five SASE Blog Zettel Conclusion records shows exactly one visible
  agent note on the close track, a cue card that says how the record fits the Conclusion
decisions:
  human_notes:
    ask: Should Bryan's two own notes be absorbed into the cue cards and then hidden?
    choices:
      absorb_and_hide: Cards carry both notes' content; every record shows exactly
        one visible note
      keep_visible: Bryan's two notes stay visible; Monorepo and Recursive show two
        visible notes each
    default: absorb_and_hide
    why: Reaches the one-visible-note end state without losing Bryan's references
      or open question
    answer: absorb_and_hide
  close_order:
    ask: Should the cue cards keep the spine's order (factory thesis, Tree Shaker,
      Out of Tokens)?
    choices:
      spine_order: Factories is beat 1, Tree Shaker beat 2, Out of Tokens beat 3,
        matching the spine
      shaker_first: Tree Shaker opens as the look-back; cards disagree with the spine
        until Bryan reorders it
    default: spine_order
    why: Opening on self-deprecation spends the reader's last attention on an apology,
      not the thesis
    answer: spine_order
  rewrite_mode:
    ask: Should each cue card be appended as a new dated bullet, with the old verdict
      bullet hidden?
    choices:
      append_and_hide: 'Card goes in through bob records update -n; raw edits only
        append #hide tokens'
      edit_in_place: Old verdict bullet is raw-rewritten into the card and keeps its
        Dec 8 timestamp
    default: append_and_hide
    why: New text uses bob's guarded write, timestamps stay honest, and the old verdict
      stays readable
    answer: append_and_hide
phases:
- id: guidance
  title: Write the five Conclusion cue cards and hide superseded notes
  depends_on: []
  size: medium
  model: '@xlarge'
  description: 'Follow the plan''s "Phase 1 — guidance" section. Verify every fact
    a card cites, append one cue-card bullet to each of the five close records with
    `bob records update sase_blog_zettel <stem> -n` (dry-run first), then append `
    #hide` to each superseded note root with a guarded raw edit, then `bob albums
    sync` and the vault checks. Vault-only work: no sase-repo changes, no claim/status/section/spine/task
    edits.'
- id: review
  title: Independently review the regenerated close track and fix the cards
  depends_on:
  - guidance
  size: medium
  model: claude/claude-fable-5
  description: Follow the plan's "Phase 2 — review" section. Read only the regenerated
    `~/bob/sase_blog_zettel/tracks/section/close.md` first, the way Bryan will at
    the sitting, and score each card against the seven-point rubric. Fix failing cards
    in place (card bullet text only), re-sync, and prove the acceptance table.
proposed_by: bbugyi200.apollo.research.8v.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 16:54:11
status: done
bead_id: sase-1x0
---

- **PROMPT:** [prompts/202612/sase_blog_conclusion_cue_cards.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/sase_blog_conclusion_cue_cards.md)
- **BEAD:** [sase-1x0](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1x0/README.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                | Why                                                                                                                                                           |
| ------------ | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/sase_blog_conclusion_cue_cards/sase_blog_conclusion_cue_cards__final.md | The lead's consolidated report recommends this two-phase cue-card epic, its adjusted requirements (A1–A8), the five starting cue cards, and the review rubric |

<!-- sase:links:end -->

# Conclusion cue cards: one visible guidance bullet per Conclusion record

This epic serves `^enrich-conclusion` in `~/bob/sase_blog_v1_draft.md` ("Enrich
conclusion records with a single non-hidden bullet!"). It cleans up the generated track
`~/bob/sase_blog_zettel/tracks/section/close.md`, which Bryan reads at the Conclusion
dictation sitting (scheduled Thu Dec 10). Each of the five `close` records gets one new
visible **cue card**: a bullet saying how the record fits the Conclusion. Every older
note root gets `#hide`, so it is hidden but never deleted.

It derives from the research lead's consolidated report
`research:202612/sase_blog_conclusion_cue_cards/sase_blog_conclusion_cue_cards__final.md`.
That report's verdict was "build, with two load-bearing adjustments." This plan adopts
its recommended solution and its adjusted requirements A1–A8. The report's section-level
writing brief ("Writing the Conclusion") answers the request's last bullet. That brief
stays in the report and is not copied into the vault.

## Verified ground state (planner re-check, 2026-12-09)

- The `close` section has five records: three anchors (`swes_only_build_factories_now`,
  `tree_shaker_not_a_jelly_maker`, `out_of_tokens`) and two folds whose host is the
  factory anchor (`monorepo_tools_are_trending`, `recursive_sase_improvement`).
- The records have 21 note roots: 16 visible and 5 hidden (the Dec 7 `🤖 **Rec:`
  bullets, already `#hide`). Visible roots per record: Monorepo 5 (including Bryan's
  2026-11-21 note), Out of Tokens 4, Recursive 2 (including Bryan's 2026-11-22
  question), Factories 2, Tree Shaker 3. The track lede currently reads
  `5 hidden notes`.
- `bob records update -n` can only **append** a dated bullet. In this album
  (`dated_notes: true`), bob stamps it `*YYYY-MM-DD HH:MM* — <text>` at write time. The
  guarded `-i` envelope supports only `field.set`/`field.unset`. No CLI can tag an
  existing bullet, so `#hide` is a raw edit. The five existing hidden Recs were hidden
  the same way and committed by vault sync (`vault(apollo): …`, commit `565e90dc7`).
- bob-cli `docs/records.md` § Hidden notes defines the hide rule. The tag is the exact
  lowercase whole token `#hide` on the bullet's marker line. The root and its whole
  indented subtree hide together, and each hidden root counts once. Checkbox items and
  `#task` lines are never hidden. Matching skips wikilink interiors. None of the five
  records contains a checkbox or `#task` line today.
- **New, not in the report:** stored tracks order records by **title**, not by spine
  order. The close track lists Monorepo, Out of Tokens, Recursive, SWEs, then Tree
  Shaker. On the page Bryan reads, the card's beat label is the only signal of the
  Conclusion's order, so every card must state its beat position.
- No bob-cli source or album configuration parses the `⚓ Anchor`, `📎 Fold →`, or
  `Carries:` text. Card wording is free, but keep the leading mark as the human
  convention.
- `bob albums sync` regenerates every track that embeds these record bodies:
  `tracks/section/close.md`, `tracks/status/anchor.md`, and `tracks/status/fold.md`.
- In `~/bob/sase_blog_contents.md`, spine `## 6. Conclusion` is `TODO`. Its link tree
  orders factories (+ monorepo, + recursive), then tree shaker, then out of tokens.
- `sase-org/sase` is public, has issues on, and has Discussions off (`gh repo view`,
  2026-12-09). `^polls-preview` in `~/bob/sase_blog_launch.md` is `[?]`
  `#prj_is_blocked` and still says "Create the conclusion's polls as type:poll GitHub
  issues."
- Bryan's 2026-11-21 Monorepo note points at
  `done/sase_blog_done#^monorepo-tools-zettel`. That done task links
  `[[software_factories_and_code_reviews_with_harjot_gill]]` and
  `[[sase_post_blog#^cyan]]`, which are "the references" the note means.
- The intro says "~19K commits, ~4.2 million lines of Python and Rust code, and ~1
  user." Cards point back to these figures and never re-quote them.

## Where this plan departs from or sharpens the report

1. **Phase size is my call, not a reviewer decision (A1).** Both phases are
   `size: medium` on the `@xlarge` model, as in the Dec 8 anchor-fold-cut epic. Plan
   decisions cannot change frozen phase fields. Literal `size: xlarge` would add nested
   planning gates for a five-file note edit and would likely miss the Dec 10 sitting.
   The model is what "xlarge" buys (`decisions:size-alias-effort-ladder`). If you want
   literal `xlarge` phases or a single tale anyway, send feedback and I will replan.
2. **The reviewer's model is pinned concretely.** `@xlarge` resolves to the ordered
   chain `claude/opus@xhigh || codex/gpt-6.1-sol@xhigh || grok/grok-4.7@xhigh`, so
   `guidance` will almost certainly run on Claude. "A different provider than phase 1's
   actual model" cannot be chosen at launch time. `review` is therefore pinned to the
   chain's non-Claude remainder. If `guidance` fell back to Codex, the reviewer records
   the shared provider as a phase note and does not relaunch.
3. **Beat labels are mandatory because tracks sort by title** (verified above). This is
   rubric item 1.
4. **"Absorb Bryan's note" means naming the references.** The Monorepo card names the
   two references the 2026-11-21 note points at, not just the done-task block.
5. **Follow-ups become `PROPOSED FOLLOW-UP:` phase notes.** Epic phase workers do not
   create beads. The report's three follow-ups are listed at the end for Bryan.

## Conventions every phase follows

- **Scope.** Only the five record files under `~/bob/sase_blog_zettel/` plus the
  projections that `bob albums sync` regenerates. **Out of scope (A8):** `status`,
  `section`, and `claim:` frontmatter; `~/bob/sase_blog_contents.md`; article prose and
  `## Draft` sections; hand edits to any `tracks/` page; `^enrich-conclusion` and every
  other task line (Bryan closes the task after reading the track);
  `~/bob/sase_blog_launch.md`; bob-cli; every other section's records. Verdicts
  (anchor/fold, hosts, sections) are accepted inputs. Record any disagreement as a phase
  note for Bryan and never re-triage.
- **Write paths.** New text goes in only through
  `bob records update sase_blog_zettel <stem> -n "<card>"`, dry-run first with `-d`.
  Build each card in a temp file outside the workspace and pass it as `"$(cat file)"`,
  because cards contain apostrophes and `|` wikilinks. Raw edits are limited to:
  appending ` #hide` to an existing root marker line; the `review` phase's fixes to
  same-day card text; and, only under `rewrite_mode = edit_in_place`, rewriting the
  verdict bullet's text.
- **Guarded raw edits.** Use a small script kept in a temp dir outside the workspace.
  Read bob-cli's `docs/records.md` lock and commit sections first (open bob-cli with
  `/sase_repo`). Re-read each file immediately before editing. Every target must match
  one **full** marker line exactly once; timestamps alone are ambiguous because Monorepo
  has four `2026-12-08 20:05` roots. If any guard fails, abort without writing. Never
  delete a bullet. Never hand-run `git commit` in `~/bob`: raw edits are committed by
  bob's own sync path (`bob vault-sync`, or the pre-sync step of `bob albums sync`).
- **Order inside a pass.** All CLI appends first, then raw edits, then sync. On a lock
  or stale failure, re-read and retry; never force.
- **No sase-repo changes.** The deliverables are vault commits. Scratch files go in a
  temp dir outside the workspace so the host finalizer has nothing to commit.
- **Verify before asserting.** Check every fact on a card first: Discussions off and
  issues on, the decision-record count and that it is public, the intro's wording and
  figures, the `^polls-preview` text, and what each linked reference is. Use the vault,
  `gh repo view`, or this repo (`sase memory read roster:decisions` for the count).
- **No agent provenance on cards.** Banned on a card: "Per the accepted Rec", plan
  decision IDs, "whole-read", "demotion dial", "survives dictation", "integration
  phase", "stale carry", "triage", "reconciled".

## The cue card format (A4, A5)

A card is **one top-level bullet**: inline bold labels, no child bullets, and no stamp
in the text (bob adds it). Shape:

`<mark> · Conclusion beat <N> of 3, <role> · <Carries clause, anchors only> — **Job:** … **Say:** … **Skip:** … [**Decide first:** …]`

- **Mark.** Anchors use `⚓ Anchor`. Folds use
  `📎 Fold → [[sase_blog_zettel/<host>|<Host Title>]]`.
- **Carries (anchors only).** `Carries:` lists wikilinks to every fold whose own
  `📎 Fold →` verdict names this anchor, or reads `Carries: none.` when no fold does
  (A4). Factories carries Monorepo and Recursive; Tree Shaker and Out of Tokens carry
  none.
- **Content.** Give the record's job in the arc, the 2–3 moves to make, what to skip
  because the intro, §4, or §5 owns it, any decision to make first, and a target length
  for the beat.
- **Length.** At most 120 words, not counting the mark and the Carries clause.
- **PROPOSED CLAIMs.** If the record has a `PROPOSED CLAIM`, the card carries its
  operative wording (quoted or tightly paraphrased) and tells Bryan to use it over the
  quoted `claim:` at the top of the track entry. `claim:` itself is not touched.
- **Bryan's notes.** Under `human_notes = absorb_and_hide`, the card carries their
  content: the references, and the open rename question.

### Starting drafts (from the report, spine order)

Phase 1 starts from these drafts. It verifies every fact, tightens each to the cap, and
adapts them to the decisions. They are drafts, not final text.

**`swes_only_build_factories_now`, beat 1, the landing:**

> ⚓ Anchor · Conclusion beat 1 of 3, the landing · Carries:
> [[sase_blog_zettel/monorepo_tools_are_trending|Monorepo Tools are Trending]],
> [[sase_blog_zettel/recursive_sase_improvement|Recursive SASE Improvement]] — **Job:**
> the post's thesis and the answer to the intro's pride paragraph: the job you were
> proud of has narrowed to building the factory. **Say:** the strong claim once
> ("Building the software factory is the ONLY job left for us"), its honest cost
> immediately, one sentence answering the obvious objection (someone still reviews,
> debugs, and talks to users — those become parts of the factory), then the monorepo
> fold as lived cost and the recursive fold as the kicker. **Skip:** redefining the
> factory (the intro owns it), feature lists, speedup multipliers, any Not-ready recap.
> ~200–280 words, folds included.

**`monorepo_tools_are_trending`, a fold inside beat 1:**

> 📎 Fold →
> [[sase_blog_zettel/swes_only_build_factories_now|SWEs Only Build Factories Now]] ·
> Conclusion beat 1 of 3, 2–3 sentences right after the thesis — **Job:** give the
> thesis its cost with first-person proof, not a tools forecast. **Say:** agent-written
> code took a one-person project to monorepo scale in under a year, so build
> VCS-agnostic and plan for scale from day one (your 2026-12-08 annotation). Point back
> to the intro's commit/line counts instead of re-quoting figures; the hidden receipts
> are `wc -l` counts — re-measure with a real LOC tool before quoting any number.
> References your 2026-11-21 note asks to link:
> [[software_factories_and_code_reviews_with_harjot_gill|Software factories and code reviews with Harjot Gill]],
> [[sase_post_blog#^cyan]]. **Skip:** the market forecast and §4's complexity
> confession.

**`recursive_sase_improvement`, the kicker ending beat 1:**

> 📎 Fold →
> [[sase_blog_zettel/swes_only_build_factories_now|SWEs Only Build Factories Now]] ·
> Conclusion beat 1 of 3, its last sentence, handing off to the closing ask — **Job:**
> one aphorism tied to an outward outcome. **Say:** "SASE's purpose is to build the next
> SASE." Cut it while dictating if no outward outcome survives. **Decide first:** your
> open 2026-11-22 question ("With a different name than SASE?") — if you tease a rename
> or rewrite, do it here or in §4's opener, not both. **Skip:** the phrase "recursive
> self-improvement" (readers will hear an AI-takeoff claim).

**`tree_shaker_not_a_jelly_maker`, beat 2, the tone card:**

> ⚓ Anchor · Conclusion beat 2 of 3, the palate cleanser between thesis and ask ·
> Carries: none. — **Job:** permission to borrow: a year of tree-shaking, here's some
> jelly, take the ideas without adopting the tool. **Say:** the jelly metaphor in your
> voice with a half-sentence gloss (it isn't a common idiom), in the past tense — the
> reader has just eaten it. Use the reworded claim that drops "(or even individual
> use)": you use SASE daily and the intro says "~1 user". **Skip:** re-arguing readiness
> (§4 owns "might never be ready") and any second apology — be humble about the product,
> confident about the ideas. ~80–150 words.

**`out_of_tokens`, beat 3, the last words:**

> ⚓ Anchor · Conclusion beat 3 of 3, the post's last words · Carries: none. — **Job:**
> one ask a reader can act on in a minute, then a final line that answers the intro.
> **Decide first:** the ask's venue — `type:poll` issues are not a GitHub feature and
> Discussions is off on sase-org/sase; recommended: one GitHub issue naming the design
> decision you think I got most wrong (consider aiming it at the 32 public decision
> records). **Say:** what "out of time, money, and tokens" means now (paused?
> maintenance-only? still your daily driver?) so the post doesn't read as abandoned;
> keep break / steal the ideas / shape v2 as color. **Skip:** dollar figures and
> re-listing Future Work. [VERIFY on publish: repo public, issues on; update > > >
> `^polls-preview` in sase_blog_launch so plan and post agree.]

> [!decision] close_order = shaker_first Tree Shaker becomes beat 1 of 3, "the
> look-back," and its Skip clause adds "don't state the thesis here." Factories becomes
> beat 2 of 3, "the landing," and adds one sentence: "The spine's link tree still lists
> this first; reorder it when you dictate." The Monorepo and Recursive cards say beat 2.
> Out of Tokens stays beat 3. The spine is not edited.

> [!decision] human_notes = keep_visible Bryan's 2026-11-21 and 2026-11-22 notes keep no
> `#hide`. The Monorepo card drops its References sentence, and the Recursive card's
> Decide-first clause points at "your note above" instead of quoting it.

> [!decision] rewrite_mode = edit_in_place Skip the `-n` appends. In each record,
> raw-rewrite the latest `⚓ Anchor`/`📎 Fold →` verdict bullet's text (after its
> timestamp) into the card, keeping that bullet's timestamp. Then hide every other root.
> These are the 2026-12-08 19:17 bullets for Out of Tokens, Recursive, Factories, and
> Tree Shaker, and the 2026-12-08 20:05 `📎 Fold` bullet for Monorepo.

## Phase 1 — guidance (`guidance`)

1. **Baseline.** Run `bob albums sync -d` and `git -C ~/bob status --short`. Record any
   pending, unrelated projection diff or dirty file as a phase note, so it is not later
   blamed on this pass. If the five record files are dirty, stop and report.
2. **Inputs.** Read the five record files, the close track,
   `~/bob/sase_blog_contents.md` (intro, §4, §5, §6), the two references behind
   `done/sase_blog_done#^monorepo-tools-zettel`, and `^polls-preview`. The report itself
   is optional context (`sase artifact read` on the research label above). This plan
   embeds everything required from it.
3. **Verify, then finalize the five cards** from the starting drafts, applying the
   accepted decisions. Fix any draft fact that is wrong. Keep the "Decide first" clauses
   open: polls and venue, the rename tease, and what "out of tokens" means are Bryan's
   to settle at the sitting.
4. **Append** each card with
   `bob records update sase_blog_zettel <stem> -n "$(cat <card file>)" -d`. Review the
   dry run, then write. (Under `edit_in_place`, do the guarded rewrite instead.)
5. **Hide.** In one guarded script run, append ` #hide` to each root below (under the
   default decisions). Tag the root marker line only; children ride along (A6).

   | Record        | Roots to hide (stamp — opening words)                                                                                                                                                                          |
   | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | Monorepo      | 2026-11-21 00:00 — "Link to references…" (Bryan; absorbed) · 12-08 20:05 — "📎 Fold →…" · 12-08 20:05 — "Receipts, re-measured…" · 12-08 20:05 — "VCS-agnostic in practice…" · 12-08 20:05 — "PROPOSED CLAIM…" |
   | Out of Tokens | 12-08 19:17 — "⚓ Anchor…" · 12-08 19:17 — "PROPOSED CLAIM…" · 12-08 19:17 — "Stale carry…" · 12-08 20:22 — "Carries: none…"                                                                                   |
   | Recursive     | 2026-11-22 00:00 — "With a different name than SASE?" (Bryan; absorbed) · 12-08 19:17 — "📎 Fold →…"                                                                                                           |
   | Factories     | 12-08 19:17 — "⚓ Anchor…" · 12-08 20:22 — "Carries:…"                                                                                                                                                         |
   | Tree Shaker   | 12-08 19:17 — "⚓ Anchor…" · 12-08 19:17 — "PROPOSED CLAIM…" · 12-09 11:54 — "Carries: none…"                                                                                                                  |

   Receipts and VCS audits stay on disk, hidden: they are `[VERIFY on publish]` material
   for the fact-check pass, not sitting material.

6. **Sync and check.** Commit the raw edits through bob's sync path. Run
   `bob albums sync -d` and confirm the diff touches only `tracks/section/close.md`,
   `tracks/status/anchor.md`, and `tracks/status/fold.md`, beyond any baseline diff from
   step 1. Then run `bob albums sync`, `bob albums check`, `bob records check`, and a
   second `bob albums sync -d`, which must plan no change. Finish with a clean
   `git -C ~/bob status`.
7. **Phase notes.** Record the model that ran this phase, the final card texts, the
   acceptance numbers observed, and any `PROPOSED FOLLOW-UP:` notes.

## Phase 2 — review (`review`)

1. Read **only** the regenerated `tracks/section/close.md` first, as Bryan will at the
   sitting. Write down your first-read impression of each card before opening anything
   else.
2. Score each card against the rubric:
   1. It states its beat position (N of 3) and role. The track sorts by title, so this
      is the only order signal.
   2. Its links are correct: each fold names its host, and each anchor's Carries clause
      matches the folds' own verdicts in both directions.
   3. Its Skip clause prevents overlap with the intro, §4, and §5.
   4. Any open decision is stated, not resolved by the agent.
   5. It is at most 120 words, excluding the mark and Carries clause.
   6. It contains no agent-provenance jargon (the banned list above).
   7. Every cited fact checks out against the vault, `gh repo view`, or this repo.
3. For each card that fails, fix the card bullet's text in place with a guarded raw
   edit, keeping its timestamp. Never append a second card, because that breaks the
   one-visible-note end state. Then re-run step 6 of phase 1.
4. Prove the acceptance table below and record it, with per-card rubric results, as
   phase notes. If `guidance` ran on the same provider as this phase, note it.

## Acceptance (default decisions)

| Check                   | Expected                                                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Visible note roots      | Exactly 1 per record (the cue card), with 0 visible children                                                                          |
| Per-record hidden count | Monorepo 6 · Out of Tokens 5 · Recursive 3 · Factories 3 · Tree Shaker 4                                                              |
| Track lede              | `· 21 hidden notes`; 5 visible note bullets on the page                                                                               |
| Links                   | Fold → host and anchor Carries agree both ways; Tree Shaker and Out of Tokens say `Carries: none.`                                    |
| Never hidden            | No checkbox or `#task` line carries `#hide`                                                                                           |
| Blast radius            | Only the 5 records and the `close`, `anchor`, and `fold` track pages changed; `claim:`/`status`/`section` and the spine are unchanged |
| Health                  | `bob albums check` and `bob records check` are clean; a repeat `bob albums sync -d` plans nothing; `git -C ~/bob status` is clean     |
| Recoverable             | No bullet deleted; every hidden root is still on its record                                                                           |

Totals under the other decisions: `keep_visible` gives 19 hidden / 7 visible (Monorepo
5, Recursive 2). `edit_in_place` gives 16 hidden / 5 visible. Both together give 14
hidden / 7 visible.

## Follow-ups (for Bryan; not filed as beads by this epic)

1. Update or cancel the `^polls-preview` rider in `~/bob/sase_blog_launch.md`, so the
   launch plan and the post agree. The Out of Tokens card surfaces the choice; Bryan
   makes it.
2. After the Dec 10 sitting, decide whether to roll the cue-card format out to the other
   section tracks (`not_ready.md` is sitting 2 and shows the same clutter). Also decide
   whether to add a "one live agent bullet per record; hide what you supersede" rule to
   the album note (A7, `decisions:corpus-before-mechanism`).
3. Only if rollout happens, consider a `bob records update --hide-note <stamp>` verb, so
   later passes need no raw edits. Sixteen `#hide` tokens today do not justify new CLI
   surface.
