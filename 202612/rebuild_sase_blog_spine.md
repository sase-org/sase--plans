---
tier: tale
title: Rebuild the SASE essay spine to match the triaged album
goal:
  The Bob-vault spine mirrors the album's anchor/fold triage, and the blog meter reports
  only TODO blockers.
size: small
decisions:
  how_i_use_early:
    ask:
      Should "How I use SASE" move up to become section 2, right after "What is SASE?"?
    choices:
      early:
        Order is What, How I use, Abstractions, …; What's closing bridge fold then
        precedes How I use
      after_tour:
        Keeps today's order (What, Abstractions, How I use, …); the bridge fold leads
        into the tour
    default: early
    why:
      Concrete before abstract, as sase_blog_from_album_to_v1 and the next-steps guide
      recommend.
    answer: early
  title:
    ask:
      Which working title should the spine's frontmatter carry (the slug is
      why-i-built-sase either way)?
    choices:
      short: '"Why I built SASE", matching the summary''s first words and the slug'
      arc:
        '"Why I built SASE, and why it still isn''t ready", naming the essay''s honest
        turn up front'
    default: short
    why:
      Shortest honest title; the HN title gets its own drafting pass in rehearsal week.
    answer: short
  letter_notes:
    ask:
      Should the (a) and (b) author notes become real footnotes with markers in the
      intro?
    choices:
      footnotes:
        Adds [^a] after "three others" and [^b] after "Rust code"; both notes render as
        footnotes
      todo_lines:
        Intro stays byte-identical; the notes become "TODO (a)/(b)" author lines that
        never render
    default: footnotes
    why:
      The publish task calls (b) "the footnote stats"; (a)'s links fit the full provider
      list.
    answer: footnotes
proposed_by: bbugyi200.apollo.ig
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 12:58:53
status: wip
---

# Rebuild the SASE essay spine to match the triaged album

## Goal

Rebuild `~/bob/sase_blog_contents.md`, the "spine": the Bob-vault prose note Bryan
dictates the SASE essay into. It must mirror the finished anchor/fold/cut triage of the
`~/bob/sase_blog_zettel.md` album. This is Step 2 of the research guide
`research:202612/sase_blog_next_steps/sase_blog_next_steps.md` (read it with
`sase artifact read`).

The job is **prose-free**. Do not draft, reword, reorder, or delete any of Bryan's
sentences. The only text changes are the marker conversions and frontmatter lines listed
below.

**Done when:**

- every live album record (status `anchor` or `fold`) appears exactly once as a
  `→ [[…]]` line under its host's heading;
- no cut record appears; and
- `just blog-preview ~/bob/sase_blog_contents.md --build-only` exits 0 and reports only
  `TODO` publish blockers (18 expected, down from 24).

## Current state (checked 2026-12-09)

- **Album.** 74 records: 20 anchors, 51 folds, and 3 cuts (`interfaces`,
  `implemented_before_the_codex_app`, `types_of_tokens`). No seeds remain.
- **Spine outline.** It has 66 `→` links, sorted alphabetically under a stale outline:
  - the abstraction tour sits as 1.1–1.8 under "What is SASE?";
  - a "1.2 Agent CLIs" heading remains for a section the album no longer has;
  - there is no TUI heading.
- **Misplaced links.** Many links sit under the wrong heading. For example,
  `breadth_and_depth`, `recursive_sase_improvement`, and `why_a_tui` are under What,
  `mentors` is under Plugins, and `what_came_before` is in the preamble.
- **Cut and missing records.** Two cut records are still linked
  (`implemented_before_the_codex_app` and `types_of_tokens`). Seven live records are
  missing: `a_gate_is_an_or_of_ands`, `gate_answers_carry_inputs`,
  `plan_gates_have_five_outcomes`, `the_auto_directive`, `decks_cards_and_blocks`,
  `areas_of_responsibility`, and `example_bob_project_cancellation_fix`.
- **Converter dry run.** It reports 24 publish blockers: missing `title`, missing
  `slug`, 5 pseudo-footnote lines (`SASE[1]` / `meta-harness[2]`, and `(1):` through
  `(b):`), and 17 `TODO`s.
- **Prototype check.** A prototype of the target below, with the default decisions, was
  checked three ways:
  - the converter in publish mode with prettier on found 18 `TODO` blockers and nothing
    else, and the word-token invariant held;
  - `bob prose format sase_blog_contents --stdin` reported it unchanged, with zero
    findings;
  - `just blog-preview <prototype> --build-only` exited 0, and its strict build passed.

## Sources of truth

1. **Which records are live, and their section and title.** Use the frontmatter of
   `~/bob/sase_blog_zettel/<slug>.md` (`status`, `section`, and `title`). Do not use the
   album index or `tracks/` pages, which are generated.
2. **Carry lists (which folds an anchor hosts, in order).** Use each anchor's latest
   dated note of the form `- *YYYY-MM-DD HH:MM* — Carries: …`.
   - Older `🤖 Rec` "Where:" lines are superseded.
   - Parse only the list itself: the text after `Carries:` up to the first `. `. Later
     sentences in the same note name other records that are not carries. For example,
     `host_owned_completion`'s note mentions `bob_task_events`, and `out_of_tokens`'s
     note mentions `glossary_and_decisions_memory_webs`.
   - `Carries: none.` means the anchor has no folds.
3. **Cross-check.** Each fold's latest `📎 Fold → …` verdict note must name the same
   host. The two intro folds name "intro frame of [[sase_blog_contents]]" instead of an
   anchor.
   - On 2026-12-09 all 51 folds agreed: 49 are carried by anchors and 2 by the intro.
   - If any fold disagrees at implementation time, stop and report the disagreement. Do
     not choose a host yourself.
4. **Album drift.** If the album changed after this plan was written (a record
   re-triaged, a carry list updated), the album wins over the skeleton below. Apply the
   same rules, and report the difference.

## Target spine

### Frontmatter

Insert two lines directly after `type: "[[prose]]"`. Leave every other frontmatter line
byte-identical.

```yaml
title: "Why I built SASE"
slug: why-i-built-sase
```

> [!decision] title = arc Use `title: "Why I built SASE, and why it still isn't ready"`.
> The slug stays `why-i-built-sase`.

### Preamble

- Keep both intro paragraphs exactly as they are, apart from the footnote markers below.
- Apply these marker conversions:
  - `SASE[1]` → `SASE[^1]`
  - `meta-harness[2]` → `meta-harness[^2]`
  - at the start of each note line, `(1): ` → `[^1]: ` and `(2): ` → `[^2]: `
  - the rest of each note line stays byte-identical

> [!decision] letter_notes = footnotes
>
> - In the second intro paragraph, change `and three others)` to
>   `and three others[^a])`.
> - Change `Python and Rust code,` to `Python and Rust code[^b],`.
> - Turn the note prefixes `(a): ` and `(b): ` into `[^a]: ` and `[^b]: `.
> - Keep all four definitions as consecutive lines, where they are today.

> [!decision] letter_notes = todo_lines
>
> - Leave both intro paragraphs byte-identical except `[^1]` and `[^2]`.
> - Rewrite `(a): TODO: Add links!` as `TODO (a): Add links!`.
> - Rewrite the `(b): TODO: Re-derive …` line as `TODO (b): Re-derive …`. Keep the rest
>   of the line byte-identical.
> - Put one blank line between the `[^2]:` definition and these two lines. Without it,
>   Markdown would absorb them into footnote 2 as a lazy continuation.

Under the footnote block, keep only the two intro folds, unindented, in this order:

```text
→ [[sase_blog_zettel/inspired_by_the_sase_paper|Inspired by the SASE Paper]]
→ [[sase_blog_zettel/swes_build_the_software_factory|SWEs Build the Software Factory]]
```

`what_came_before` leaves the preamble. It now folds under `research_swarms`.

### Body outline

> [!decision] how_i_use_early = early The skeleton below.

```text
## 1. What is SASE?

TODO

→ [[sase_blog_zettel/sase_is_a_meta_harness|SASE Is a Meta-Harness]]
  → [[sase_blog_zettel/auto_retry_agent_failure|Auto-Retry Agent Failure]]
  → [[sase_blog_zettel/agent_cli_installs_and_updates|Installs and Updates]]
  → [[sase_blog_zettel/microsoft_ceo_thinks_model_agnostic_architecture_is_good|Microsoft CEO thinks model-agnostic architecture is good]]
  → [[sase_blog_zettel/model_alias_pools|Model Alias Pools]]
  → [[sase_blog_zettel/usage_limits_and_api_costs|Usage Limits and API Costs]]

→ [[sase_blog_zettel/mayor_vs_cockpit|Mayor vs Cockpit]]
  → [[sase_blog_zettel/jobs_are_deterministic|Jobs are Deterministic]]
  → [[sase_blog_zettel/optimal_experience_not_optimal_performance|Optimal Experience, Not Optimal Performance]]
  → [[sase_blog_zettel/sase_is_many_abstractions|SASE is many abstractions]]

## 2. How I use SASE

TODO

→ [[sase_blog_zettel/research_swarms|Research Swarms]]
  → [[sase_blog_zettel/areas_of_responsibility|Areas of Responsibility]]
  → [[sase_blog_zettel/multi_provider_swarms|Multi-provider Swarms]]
  → [[sase_blog_zettel/what_came_before|What Came Before]]

→ [[sase_blog_zettel/example_bob_project_cancellation_fix|Example: Bob Project Cancellation Fix]]

## 3. SASE's Abstractions

TODO

### 3.1 Prompt language (macros)

TODO

→ [[sase_blog_zettel/agent_control_flow|Agent Control Flow]]
  → [[sase_blog_zettel/alternations|Alternations]]
  → [[sase_blog_zettel/the_wait_directive|The Wait Directive]]
  → [[sase_blog_zettel/layers_of_prompt_management|Layers of Prompt Management]]
  → [[sase_blog_zettel/evals|Evals]]

### 3.2 Memory

TODO

→ [[sase_blog_zettel/glossary_and_decisions_memory_webs|Glossary and Decisions Memory Webs]]
  → [[sase_blog_zettel/memory|AGENTS.md Files are Not Enough]]
  → [[sase_blog_zettel/skills_should_be_procedural_memories|Skills should be Procedural Memories]]
  → [[sase_blog_zettel/audited_artifact_reads|Audited Artifact Reads]]
  → [[sase_blog_zettel/memory_and_docs_are_the_same|Memory and Docs are the Same]]

### 3.3 Turn < Session < Clan < Tribe

TODO

→ [[sase_blog_zettel/agents_are_single_turn|Agents Are Single-Turn]]
  → [[sase_blog_zettel/turn_session_clan_tribe|Turn, Session, Clan, Tribe]]
  → [[sase_blog_zettel/the_fork_macro|The Fork Macro]]
  → [[sase_blog_zettel/subagents_are_not_enough|Subagents Are Not Enough]]
  → [[sase_blog_zettel/agent_hijack|Agent Hijack]]
  → [[sase_blog_zettel/agent_archive|Agent Archive]]
  → [[sase_blog_zettel/agents_launch_agents|Agents Launch Agents]]

### 3.4 Gates

TODO

→ [[sase_blog_zettel/plan_mode_is_a_gate|Plan Mode is a Gate]]
  → [[sase_blog_zettel/a_gate_is_an_or_of_ands|A Gate Is an OR of ANDs]]
  → [[sase_blog_zettel/a_gate_never_blocks_an_agent|A Gate Never Blocks an Agent]]
  → [[sase_blog_zettel/gate_answers_carry_inputs|Gate Answers Carry Inputs]]
  → [[sase_blog_zettel/plan_gates_have_five_outcomes|Plan Gates Have Five Outcomes]]
  → [[sase_blog_zettel/plans_that_scale|Plans That Scale]]
  → [[sase_blog_zettel/beads_and_birds|Beads and Birds]]
  → [[sase_blog_zettel/the_auto_directive|The `%auto` Directive]]

### 3.5 Artifacts

TODO

→ [[sase_blog_zettel/artifact_links|Artifact Links]]
  → [[sase_blog_zettel/repos_vs_directories|Repos vs Directories]]

### 3.6 Agent Workbench

TODO

→ [[sase_blog_zettel/host_owned_completion|Host-owned Completion]]
  → [[sase_blog_zettel/commit_tags|Commit Tags]]
  → [[sase_blog_zettel/finalizers|Finalizers]]

→ [[sase_blog_zettel/the_machine_is_the_bottleneck|The Machine Is the Bottleneck]]
  → [[sase_blog_zettel/every_command_is_a_record|Every Command Is a Record]]
  → [[sase_blog_zettel/one_workspace_per_agent|One Workspace Per Agent]]
  → [[sase_blog_zettel/remote_machines|Remote Machines]]

### 3.7 Config, Plugins, and Services

TODO

→ [[sase_blog_zettel/everything_is_a_plugin|Everything is a Plugin]]
  → [[sase_blog_zettel/five_layers_of_yaml|Five Layers of YAML]]

### 3.8 TUI and Telegram

TODO

→ [[sase_blog_zettel/why_a_tui|Why a TUI?]]
  → [[sase_blog_zettel/decks_cards_and_blocks|Decks, Cards, and Blocks]]

→ [[sase_blog_zettel/the_prompt_composer|The Prompt Composer]]

## 4. Why SASE is still NOT ready?

<the existing two-line "TODO: Potential first line: …" note, verbatim, line break kept>

→ [[sase_blog_zettel/sase_is_too_complex|SASE is Too Complex]]
  → [[sase_blog_zettel/breadth_and_depth|Breadth and Depth]]
  → [[sase_blog_zettel/delete_stuff|Delete Stuff]]

→ [[sase_blog_zettel/ai_slop|AI Slop]]
  → [[sase_blog_zettel/fighting_slop|Fighting Slop]]
  → [[sase_blog_zettel/mentors|Mentors]]

## 5. Future Work

TODO

→ [[sase_blog_zettel/bob_task_events|Bob Task Events]]
  → [[sase_blog_zettel/bead_lifecycle|Bead Lifecycle]]
  → [[sase_blog_zettel/files_not_tracked_by_a_vcs|Files Not Tracked by a VCS]]
  → [[sase_blog_zettel/goals|Goals]]

## 6. Conclusion

TODO

→ [[sase_blog_zettel/swes_only_build_factories_now|SWEs Only Build Factories Now]]
  → [[sase_blog_zettel/monorepo_tools_are_trending|Monorepo Tools are Trending]]
  → [[sase_blog_zettel/recursive_sase_improvement|Recursive SASE Improvement]]

→ [[sase_blog_zettel/tree_shaker_not_a_jelly_maker|Tree Shaker Not a Jelly Maker]]

→ [[sase_blog_zettel/out_of_tokens|Out of Tokens]]
```

> [!decision] how_i_use_early = after_tour Use the same groups and lines, but order the
> top-level sections as follows:
>
> - `## 1. What is SASE?`
> - `## 2. SASE's Abstractions`, with its subsections renumbered 2.1–2.8
> - `## 3. How I use SASE`
> - `## 4. Why SASE is still NOT ready?`
> - `## 5. Future Work`
> - `## 6. Conclusion`
>
> The blocker count is still 18.

### Layout rules

- **Section layout.** Each heading line is followed by:
  - one blank line;
  - the section's existing non-link content (normally a lone `TODO`);
  - one blank line;
  - the anchor groups.
- **Anchor groups.** An anchor's `→` line sits at column 0. Its folds follow directly
  beneath it, each indented by exactly two spaces, in carry order, with no blank lines
  inside the group. One blank line separates groups.
- **Why two spaces.**
  - The converter's scaffolding regex (`ZETTEL_RE` in `tools/blog_import`) strips `→`
    lines at any indentation.
  - `bob prose format` leaves leading whitespace alone.
  - Two spaces can never turn into an indented code block.
- **Link form.** Write each link as `→ [[sase_blog_zettel/<slug>|<title>]]`, where
  `<title>` is copied from the record's `title:` frontmatter. Keep the backticks in
  ``The `%auto` Directive``.
- **Anchor order.** Within a heading, anchors follow the order of the album section's
  own description. For example, What is "a meta-harness …, the Mayor-vs-Cockpit bet",
  Not ready is "complexity, slop", and Conclusion is "software factories, tree shaking,
  and an open call". Where a description does not settle it, use the guide's
  sitting-table order. This order is provisional: the Dec 14 whole-read checkpoint may
  reorder anchors.
- **Heading wording.** Keep each existing heading's wording; only its number changes.
  For example, `Turn < Session < Clan < Tribe` stays, even though the album label reads
  "Turn, Session, Clan, Tribe". The two new headings use the album labels without their
  emoji: `SASE's Abstractions` and `TUI and Telegram`. Each gets a lone `TODO` line.

### Content preservation and the heading map

Every non-heading, non-`→` line of the current body survives verbatim, in its original
order, under the mapped heading. The marker conversions above are the only exceptions.
Today these lines are:

- the two intro paragraphs;
- the four `(x):` notes;
- the lone `TODO` lines;
- the two-line "Potential first line" `TODO` under "Why SASE is still NOT ready?".

If Bryan has already dictated prose into any section by implementation time, keep it in
place, above that section's link groups, and report it.

| Old heading                       | New heading (`early`)                        |
| --------------------------------- | -------------------------------------------- |
| Preamble                          | Preamble                                     |
| 1. What is SASE?                  | 1. What is SASE?                             |
| 1.1 Prompt language (macros)      | 3.1                                          |
| 1.2 Agent CLIs                    | **deleted** (see below)                      |
| 1.3 Memory                        | 3.2                                          |
| 1.4 Turn < Session < Clan < Tribe | 3.3                                          |
| 1.5 Gates                         | 3.4                                          |
| 1.6 Artifacts                     | 3.5                                          |
| 1.7 Agent Workbench               | 3.6                                          |
| 1.8 Config, Plugins, and Services | 3.7                                          |
| _(new)_                           | 3. SASE's Abstractions, 3.8 TUI and Telegram |
| 2. How I use SASE                 | 2.                                           |
| 3. Why SASE is still NOT ready?   | 4.                                           |
| 4. Future Work                    | 5.                                           |
| 5. Conclusion                     | 6.                                           |

**Deleting "1.2 Agent CLIs".** Its lone `TODO` goes with it. Its four records now fold
into `sase_is_a_meta_harness`. If the section holds anything besides `TODO` at
implementation time, move that content to the end of What's non-link content, and report
it.

**Album section → heading map** (used by the checker):

| Album section    | Spine heading                 |
| ---------------- | ----------------------------- |
| `intro`          | preamble                      |
| `what`           | What is SASE?                 |
| `how_i_use_sase` | How I use SASE                |
| `macros`         | Prompt language (macros)      |
| `memory`         | Memory                        |
| `turn`           | Turn < Session < Clan < Tribe |
| `gate`           | Gates                         |
| `plan`           | Artifacts                     |
| `project`        | Agent Workbench               |
| `automation`     | Config, Plugins, and Services |
| `tui`            | TUI and Telegram              |
| `not_ready`      | Why SASE is still NOT ready?  |
| `future`         | Future Work                   |
| `close`          | Conclusion                    |

## Steps

1. **Check the vault before editing.**
   - Read `~/bob/AGENTS.md`.
   - Run `git -C ~/bob status --short` and `bob vault-sync status --json`.
   - If the spine or any `sase_blog_zettel` file has uncommitted changes, let the
     watch-based `bob-vault-sync` service pick them up, then re-check. Never stage,
     commit, or revert them.
   - Build from the file content as it is at write time.
2. **Build the checker.** Write a throwaway checker in a fresh temp directory, outside
   both repos, that implements the "Sources of truth" rules and the invariants below.
   Run it against the current spine to reproduce the baseline: 7 records missing, 2 cut
   records linked, and many records under the wrong heading.
3. **Write the new spine** with one whole-file write, so the watching sync service never
   commits a half-built note.
4. **Check formatting.** Run `bob prose format sase_blog_contents --check` and expect
   exit 0. If it would change the note, run `bob prose format sase_blog_contents` (it
   renumbers headings and tidies blank lines but never changes words), then re-run the
   checks.
5. **Run the checker.** Every invariant must pass:
   - Every `anchor` or `fold` record appears on exactly one `→` line.
   - No other `→` target exists: no cut records, and no non-album links.
   - Each anchor sits at column 0 under the heading mapped from its album section.
   - Each fold sits two spaces in, directly under its host anchor, in carry order, with
     nothing else in between.
   - The two intro folds sit at column 0 in the preamble.
   - The heading list equals the target outline for the chosen `how_i_use_early` branch.
   - Diff the old and new body after normalizing the marker conversions. The only change
     to non-link, non-heading lines must be dropping the "1.2 Agent CLIs" `TODO`.
6. **Run the meter.** From the sase repo root, run
   `just blog-preview ~/bob/sase_blog_contents.md --build-only` and expect:
   - exit 0;
   - exactly 18 publish blockers, all `TODO`;
   - no structural failures;
   - a passing strict build.

   Then run
   `.venv/bin/python tools/blog_import convert ~/bob/sase_blog_contents.md --mode publish`.
   It writes nothing without `--write`. It also runs the word-token invariant, which
   draft-mode preview skips. Expect the same 18 `TODO` blockers and no invariant
   failure.
   - Never run `just blog-publish`.
   - Never run `blog-preview` without `--build-only`, because it then serves forever.

7. **Check the outline.** Run `bob prose outline sase_blog_contents` and expect 14
   numbered sections in the chosen order.
8. **Confirm the sync.** After a minute or so, run `bob vault-sync status --json`.
   Confirm that `local_sha` equals `remote_sha`, `conflicts` is empty, and `last_error`
   is null.
   - If the watch service is down, run `bob vault-sync` once.
   - Never `git commit` in the vault, and never use `/sase_git_commit` there.

## Non-goals

- **No prose.** Do not draft, reword, reorder, or delete Bryan's sentences. The only new
  text is the lone `TODO` under each of the two new headings.
- **Leave the album alone.** That covers:
  - the album records, and their status (do not mark any record `placed`);
  - the album note `~/bob/sase_blog_zettel.md`, including its section order, even when
    `how_i_use_early = early`;
  - the generated `tracks/` pages. bob-cli's `album-tracks-are-stored-projections`
    decision makes `bob albums sync` their only writer.
- **No task notes.** Do not edit `sase_blog.md`, `sase_blog_launch.md`, or similar.
- **No sase repo changes.** The checker is throwaway, and the sase workspace should end
  with no diff.

## Completion

The vault is not a SASE workspace. Per `decisions:host-owned-completion`, the agent
creates no commits. The vault's own watch-based `bob-vault-sync` service commits and
pushes the edit.

## Final report to Bryan

- The new outline, from `bob prose outline`.
- The meter result: 24 blockers before, 18 `TODO`-only after.
- The decisions that were applied.
- Any album drift, preserved dictation, or cross-check disagreement.
- When `how_i_use_early = early`: `sase_is_many_abstractions` (the bridge into the
  abstraction tour) still closes What, per its carry note. It now hands off to "How I
  use SASE" rather than the tour, so its wording at dictation, or a host change at the
  Dec 14 checkpoint, should account for that.
- `sase_blog_launch#^fix-conventions` ("choose the title and slug fields") is now
  satisfied, so Bryan can close it.
