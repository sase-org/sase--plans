---
tier: epic
title: Mark every SASE Blog Zettel record anchor, fold, or cut
goal:
  All 74 sase_blog_zettel records leave seed as anchors, folds, or cuts that honor
  Bryan's annotations, and the album checks clean
decisions:
  abstractions_transition:
    ask:
      How should the bridge from the what section into the new abstractions section be
      recorded?
    choices:
      reuse_record:
        Re-use sase_is_many_abstractions as the bridge fold in what; no new record
      mint_record:
        Mint a new bridge record carrying its claim, as your note says; cut the old
        record
      cut_bridge:
        Cut sase_is_many_abstractions; the bridge lives only in the section description
    default: reuse_record
    why:
      Same bridge your note asks for, without a duplicate claim and a second cut record
    answer: reuse_record
  future_work_shape:
    ask:
      What should anchor the Future Work beat that goals, files, and bead lifecycle fold
      into?
    choices:
      promote_in_future:
        Promote bob_task_events to anchor and keep it in a lean future section
      promote_in_close:
        Promote bob_task_events to anchor; move it and its folds into the Conclusion
      mint_in_future:
        Mint a generic Future Work anchor in future; bob_task_events folds into it
      mint_in_close:
        Mint a Future Work anchor in the Conclusion, as you suggested; bob_task_events
        folds in
    default: promote_in_future
    why:
      A container record has no disputable claim, and future keeps the Conclusion's
      3-beat arc
    answer: promote_in_future
  artifact_links_anchor:
    ask:
      Should artifact_links be an anchor in the Artifacts section that carries
      repos_vs_directories?
    default: true
    why:
      Keeps the Artifacts section alive; the two deepest evidence audits both chose
      anchor
    answer: true
  interfaces_cut:
    ask:
      Should interfaces be cut once its adapter confession is copied onto the
      meta-harness record?
    default: true
    why:
      Matches your instinct; the TUI and plugin beats now cover its UX and plugin thirds
    answer: true
  five_layers_to_plugin:
    ask:
      Should five_layers_of_yaml fold into the plugin anchor, overriding its accepted
      Mayor vs Cockpit Rec?
    default: true
    why:
      Its claim defines plugins-as-config, and the move unloads the crowded Mayor beat
    answer: true
phases:
  - id: section-structure
    title: Add the abstractions section and place the bridge record
    depends_on: []
    size: medium
    model: "@xlarge"
    description:
      "section-structure: one guarded bob albums envelope adds the parentless
      abstractions section after what and reparents its nine children; the bridge record
      follows abstractions_transition."
  - id: easy-notes
    title: Apply the 54 accepted Recs plus the types_of_tokens and 74th-record riders
    depends_on:
      - section-structure
    size: medium
    model: "@xlarge"
    description:
      "easy-notes: apply each uncommented record's own Rec (status, host, section, Fix)
      to 54 records, cut types_of_tokens, anchor the 74th record, and flag the stale
      out_of_tokens carry."
  - id: meta-harness
    title: Fold Nadella and usage limits into the meta-harness and settle interfaces
    depends_on:
      - easy-notes
    size: medium
    model: "@xlarge"
    description:
      "meta-harness: fold the Nadella quote pack and usage limits into
      sase_is_a_meta_harness, salvage the adapter-tax confession, and settle interfaces
      per interfaces_cut."
  - id: tui
    title: Anchor the prompt composer and fold the Agents-tab tour
    depends_on:
      - meta-harness
    size: medium
    model: "@xlarge"
    description:
      "tui: anchor the prompt composer with a verified feature inventory and macro LSP,
      and fold decks/cards/blocks into why_a_tui as the Agents-tab tour with the mobile
      correction."
  - id: artifacts
    title: Recast artifact_links around what works and rehome repos_vs_directories
    depends_on:
      - tui
    size: medium
    model: "@xlarge"
    description:
      "artifacts: recast artifact_links around what works, with a dated disclaimer, per
      artifact_links_anchor, and fold repos_vs_directories with a present-tense claim."
  - id: plugins
    title: Anchor the plugin architecture, fold mentors as a warning, rehome five_layers
    depends_on:
      - artifacts
    size: medium
    model: "@xlarge"
    description:
      "plugins: anchor everything_is_a_plugin with a corrected taxonomy and sase-github
      callout, fold mentors into ai_slop as the warning, and rehome five_layers_of_yaml
      per five_layers_to_plugin."
  - id: future-work
    title: Shape the Future Work beat and fold monorepo scaling into the close
    depends_on:
      - plugins
    size: medium
    model: "@xlarge"
    description:
      "future-work: build the Future Work beat per future_work_shape, fold goals,
      files_not_tracked_by_a_vcs, and bead_lifecycle into it, check the @file privacy
      question, and fold monorepo into the close."
  - id: agent-archive
    title: Fold agent_archive with an accurate restore disclaimer
    depends_on:
      - future-work
    size: small
    model: "@xlarge"
    description:
      "agent-archive: fold agent_archive into agents_are_single_turn with a sharpened
      publish-only claim and a restore disclaimer limited to documented failures."
  - id: remote-machines
    title: Fold remote_machines now with a pending claim
    depends_on:
      - agent-archive
    size: small
    model: "@xlarge"
    description:
      "remote-machines: fold remote_machines into the_machine_is_the_bottleneck now,
      with a claim pending ^replace-remote-machines."
  - id: integration
    title: Prune empty sections, reconcile carries, sync, and verify the album
    depends_on:
      - remote-machines
    size: medium
    model: "@xlarge"
    description:
      "integration: prune emptied leaf sections, reconcile carries, run the epic's one
      albums sync, pass album checks and invariants, and report the anchor walk against
      the word budget."
proposed_by: bbugyi200.apollo.research.8p.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 18:44:37
status: wip
---

- **PROMPT:**
  [prompts/202612/sase_blog_anchor_fold_cut.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/sase_blog_anchor_fold_cut.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                        | Why                                                                                         |
| ------------ | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| derives-from | research:202612/sase_blog_anchor_fold_cut_verdicts/sase_blog_anchor_fold_cut_verdicts__final.md | Consolidated verdicts on Bryan's 18 annotations and the marking-epic shape this plan adopts |

<!-- sase:links:end -->

# Mark every SASE Blog Zettel record anchor, fold, or cut

This epic completes `^anchor-fold-cut` in `~/bob/sase_blog_v1_draft.md`: "Finish marking
records as anchor, fold, or cut!" It applies Bryan's annotations on
`ref/notes/sase_blog_zettel_261208` to the `sase_blog_zettel` album. Every record gets
`anchor`, `fold`, or `cut`, and nothing is left `seed` or `later`. Bryan's own comments
set the one-post premise ("There is not going to be another blog post!"), so no record
may end this pass parked.

It derives from the research lead's consolidated report
`research:202612/sase_blog_anchor_fold_cut_verdicts/sase_blog_anchor_fold_cut_verdicts__final.md`,
whose verdict was "build, now". This plan adopts its verdicts and phase shape, with the
departures listed below.

## Verified ground state (planner re-check, 2026-12-08)

- The snapshot has 73 highlights and 18 `[!note]` comments. The 55 uncommented
  highlights mean full agreement with the Dec 7 🤖 Rec.
- The album has 74 records, all `status: seed`. Each of the first 73 carries its own
  `🤖 **Rec:` note (15 anchor · 47 fold · 7 later · 4 cut); 20 of those carry a `Fix:`
  line. `example_bob_project_cancellation_fix` (created 12:37 Dec 8) has no Rec.
- The task's work log ("26 of 73 highlighted") and `bob ref show`'s "18 highlights" are
  stale or wrong. The Highlights block is authoritative.
- `bob records update` (`-s`, `-n`, `-d`, `-i` guarded envelope), `bob records new`,
  `bob albums update` (guarded schema envelope; takes the shared vault lock, pre-syncs,
  makes one scoped commit, exits 1 on lock failure), `bob albums sync`, and
  `bob records/albums check` all exist as the report describes.
- `^replace-remote-machines` in `~/bob/sase.md` is in progress (`[*]`), with its three
  subtasks open.

## Where this plan departs from the report

1. **Phase sizing is my call, not a reviewer decision.** The report's decision #1
   offered `medium` + `@xlarge` against literal `xlarge`. Plan decisions cannot change
   phase fields: `docs/reference/work-units/plan-format.md` says decisions do not
   conditionally schedule phases, and size is frozen in frontmatter. So a "literal
   xlarge" answer could never take effect. I chose the report's default. Every phase
   runs on the `@xlarge` model, honoring the task's "xlarge"
   (`decisions:size-alias-effort-ladder`). Sizes are `medium` (or `small` for the two
   single-record phases), so workers implement directly and no phase stops for its own
   approval gate. Literal `xlarge` would mean about ten serial nested planning gates for
   `bob records update` work, while `sase_sizes.md` reserves `xlarge` for work expected
   to produce its own epic. If you want per-phase plan review anyway, send feedback and
   I will replan with `size: xlarge`.
2. **The freed decision slot goes to the `five_layers_of_yaml` override.** It overrides
   an accepted Rec, so by the task's rule it must be reviewable.
3. **Bead follow-ups become `PROPOSED FOLLOW-UP:` notes.** Epic phase workers cannot
   create task beads, so the possible `@file` privacy bug and the archive-docs
   contradiction are recorded on the phase bead instead.
4. **The records' own Rec notes replace the researchers' appendix tables** as the
   easy-notes source. They are on every record (verified 73/73), and the per-researcher
   drafts are not inputs to this epic.

## Conventions every phase follows

- **Serial, bob-only vault writes.** All phases mutate the same `~/bob`. Every bob write
  takes the shared vault lock, and record writes stage a guarded album-index edit, so
  phases run as a strict chain. Write only through the `bob` CLI, never by raw-editing
  vault files. Dry-run first, and on a stale or lock failure re-read and retry rather
  than forcing anything. Only the `integration` phase runs `bob albums sync`.
- **No sase-repo changes.** The deliverables are the bob-made vault commits. Put scratch
  files (envelope JSON, check scripts) in a temp dir outside the workspace, so the host
  finalizer has nothing to commit.
- **PROPOSED CLAIM, don't overwrite.** A claim rewrite is a dated `PROPOSED CLAIM: …`
  note; the worked-example record set the precedent. Only typo fixes edit `claim:`
  directly. A newly minted record sets its `claim:` because the schema requires one.
- **One verdict note per status change.** Each verdict is one dated note, prefixed by
  its status emoji, citing what decided it (Bryan's comment, the accepted Rec, or a plan
  decision):
  - anchor: `⚓ Anchor — <beat job>`;
  - fold: `📎 Fold → [[sase_blog_zettel/<host>|<Host Title>]] — to do <job>`, and the
    fold's `section` moves to its host's section;
  - cut: `✂️ Cut — <reason>`. Mark departures `(overrides accepted Rec)` or
    `(departs from Bryan's phrasing)` where true.
- **No prose dictation.** Do not draft article prose or edit `## Draft` sections or
  `sase_blog_contents.md`.
- **Dated counts only.** Every count (link rows, bead backlogs, LOC, commits, goals,
  mentor runs) goes in as a dated note tagged `[VERIFY on publish]`, never as
  publishable prose.
- **No new album machinery** beyond the `abstractions` section Bryan asked for
  (`decisions:corpus-before-mechanism`).
- **Verify before asserting.** Any SASE fact written into a note is checked against this
  repo's code and docs, or against a linked repo opened with `/sase_repo`, before it is
  written.

## The 18 commented records

| #   | Record                        | Bryan's comment (gist)                                                                            | Verdict                                                   | Phase             |
| --- | ----------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | ----------------- |
| 1   | `sase_is_many_abstractions`   | New parentless section after `what`; reparent its children; the claim becomes a transition record | Section added; bridge per `abstractions_transition`       | section-structure |
| 2   | `the_prompt_composer`         | Keep, expand features, move to TUI, mention macro LSP                                             | Anchor in `tui`                                           | tui               |
| 3   | `microsoft_ceo_…`             | Take the Alt; find quotes                                                                         | Fold → `sase_is_a_meta_harness`, with quote pack          | meta-harness      |
| 4   | `usage_limits_and_api_costs`  | Fold into meta-harness?                                                                           | Fold → `sase_is_a_meta_harness`; drop dollar costs        | meta-harness      |
| 5   | `artifact_links`              | Rewrite around what works; disclaim the rest                                                      | Per `artifact_links_anchor`                               | artifacts         |
| 6   | `bead_lifecycle`              | Fold where beads are discussed, as future work                                                    | Fold → future-work anchor                                 | future-work       |
| 7   | `repos_vs_directories`        | Important design decision; fold somewhere                                                         | Fold, host per `artifact_links_anchor`                    | artifacts         |
| 8   | `monorepo_tools_are_trending` | Future Work or Conclusion; stress VCS-agnostic                                                    | Fold → `swes_only_build_factories_now` (close)            | future-work       |
| 9   | `everything_is_a_plugin`      | Cover the plugin architecture and `sase-github`                                                   | Anchor in `automation`, taxonomy fixed                    | plugins           |
| 10  | `mentors`                     | Mention with a major warning                                                                      | Fold → `ai_slop` (warning is the content)                 | plugins           |
| 11  | `decks_cards_and_blocks`      | Tour the Agents tab; Telegram not ideal; app planned                                              | Fold → `why_a_tui`; mobile MVP correction                 | tui               |
| 12  | `types_of_tokens`             | Just cut?                                                                                         | Cut                                                       | easy-notes        |
| 13  | `agent_archive`               | Fold, plus a restore disclaimer                                                                   | Fold → `agents_are_single_turn`, sharpened                | agent-archive     |
| 14  | `bob_task_events`             | Important; not Swarms; a Future Work anchor?                                                      | Per `future_work_shape`                                   | future-work       |
| 15  | `files_not_tracked_by_a_vcs`  | Next to Bob Task Events                                                                           | Fold → future-work anchor                                 | future-work       |
| 16  | `goals`                       | Same Future Work anchor?                                                                          | Fold → future-work anchor (shipped vs wish)               | future-work       |
| 17  | `interfaces`                  | Drop it? Think hard first                                                                         | Per `interfaces_cut`; confession salvaged either way      | meta-harness      |
| 18  | `remote_machines`             | Agree; finishing `^replace-remote-machines` first                                                 | Fold → `the_machine_is_the_bottleneck` now, pending claim | remote-machines   |

Bryan's phase rule is one phase for the easy notes and one per commented note, unless
notes are clearly related. This plan groups related notes by shared host or section:
meta-harness (#3, #4, #17), TUI (#2, #11), artifacts (#5, #7), plugins (#9, #10), and
future work (#6, #8, #14, #15, #16). `types_of_tokens` (#12) rides in `easy-notes`
because a lone cut needs no separate pass.

## Decisions

### `abstractions_transition`

Bryan asked for a parentless `abstractions` section after `what`, with the nine children
of `what` reparented to it. The `section-structure` phase adds that section in every
branch, because no decision record forbids it and Bryan asked for it explicitly. The
fork is only where the bridge claim lives.

> [!decision] abstractions_transition = reuse_record `sase_is_many_abstractions` becomes
> the bridge fold in `what` (host `mayor_vs_cockpit`), with a `PROPOSED CLAIM:`
> transition sentence. No new record.

> [!decision] abstractions_transition = mint_record A new bridge record in `what` takes
> the old claim, as Bryan's note literally says, and `sase_is_many_abstractions` is cut
> but kept on record, so no inbound link breaks. The album grows to 75 records.

> [!decision] abstractions_transition = cut_bridge `sase_is_many_abstractions` is cut,
> and the bridge exists only in the `abstractions` section description and the spine.

### `future_work_shape`

All research rejected Research Swarms as the host for `bob_task_events`, agreeing with
Bryan. The default promotes `bob_task_events` itself, because a generic "Future Work"
container has no claim a reader could dispute. That is the "table-of-contents glue"
fault the Recs already charged against `sase_is_many_abstractions`, and Bryan rejected a
roadmap beat on Dec 6. `goals`, `files_not_tracked_by_a_vcs`, and `bead_lifecycle` fold
into whichever anchor this decision produces.

> [!decision] future_work_shape = promote_in_future `bob_task_events` becomes the anchor
> in `future`, leaving a lean section (1 anchor + 3 folds) right before the Conclusion
> that sets up Out of Tokens.

> [!decision] future_work_shape = promote_in_close `bob_task_events` becomes the anchor
> in `close`, and its three folds move with it. `future` empties and `integration`
> removes it.

> [!decision] future_work_shape = mint_in_future `bob records new` mints a "Future Work"
> anchor in `future` with a real, disputable claim, and `bob_task_events` folds into it
> alongside the other three.

> [!decision] future_work_shape = mint_in_close As `mint_in_future`, but the minted
> anchor and its four folds sit in `close`, matching Bryan's literal suggestion.
> `future` empties and `integration` removes it.

### `artifact_links_anchor`

> [!decision] artifact_links_anchor `artifact_links` becomes an anchor in `plan` (🎨
> Artifacts), carrying `repos_vs_directories`. Folding it into the worked example stays
> a recorded demotion option for dictation.

> [!decision] artifact_links_anchor = no `artifact_links` folds into
> `host_owned_completion` (section `project`), next to `commit_tags`, because
> commit-trailer projections are its working core. `repos_vs_directories` folds into
> `the_machine_is_the_bottleneck` beside `one_workspace_per_agent`, and `integration`
> prunes the emptied `plan` section.

### `interfaces_cut`

> [!decision] interfaces_cut `interfaces` is cut, with its section set to `what` for
> bookkeeping. Its UX third is covered by the TUI beats, its plugin third by the plugin
> anchor, and the Managed-Agents aside fights the meta-harness thesis.

> [!decision] interfaces_cut = no `interfaces` folds into `sase_is_a_meta_harness`
> (section `what`), narrowed by a `PROPOSED CLAIM:` to the one adapter-tax sentence.
> That is its original Rec.

In both branches the adapter-tax confession lands on `sase_is_a_meta_harness` first.

### `five_layers_to_plugin`

> [!decision] five_layers_to_plugin `five_layers_of_yaml` folds into
> `everything_is_a_plugin` (section `automation`), marked `(overrides accepted Rec)`. A
> note on `mayor_vs_cockpit` says its Rec carry of `five_layers_of_yaml` is superseded.

> [!decision] five_layers_to_plugin = no `five_layers_of_yaml` folds into
> `mayor_vs_cockpit` (section `what`) per its accepted Rec.

## Phases

The phases run as a strict serial chain (see Conventions). Each section below is that
phase's full brief.

### Phase 1 — Add the abstractions section and place the bridge record (`section-structure`)

Covers Bryan's comment on `sase_is_many_abstractions` (commented record #1).

1. `bob albums update --help` points at `docs/records.md` in the bob-cli repo. bob-cli
   is not linked to this project, so open it as an external repo with `/sase_repo` and
   read that doc for the album envelope operations (adding a section choice, setting a
   choice's parent and position, editing a description) and their fingerprint guards.
2. Write one JSON envelope (in a temp dir outside the workspace) for album
   `sase_blog_zettel` that:
   - adds a root `section` choice `abstractions` (no `parent`) positioned directly after
     `what`. Give it an album-style label (suggested `🧩 SASE's Abstractions`) and a
     one-line description saying it tours the abstractions SASE is built from;
   - reparents the nine current children of `what` (`macros`, `the_agent_cli`, `memory`,
     `turn`, `gate`, `plan`, `project`, `automation`, `tui`) to `abstractions`, keeping
     their order;
   - updates `what`'s description so it covers SASE as a whole (meta-harness, Mayor vs
     Cockpit) and no longer promises the abstractions. Preview with
     `bob albums update sase_blog_zettel -d -i <file>`, check the index and walk diffs,
     then apply. A refused or stale envelope means replan from the fresh album, never
     hand-edit.
3. Apply decision `abstractions_transition` to `sase_is_many_abstractions`:
   - `reuse_record`: `status=fold`, `section=what`, a fold note naming host
     `mayor_vs_cockpit` (the anchor that closes `what`) with the job "bridge from what
     into the abstractions tour", plus a `PROPOSED CLAIM:` note that turns the claim
     into a transition sentence. Name `sase_is_a_meta_harness` as the alternative host
     in the same note.
   - `mint_record`: create the bridge record with `bob records new` in `what` (status
     fold, same host and job). Its claim is the old claim, reworded only so "the
     sub-sections below" reads as "the sections that follow". Then mark
     `sase_is_many_abstractions` cut, with a note pointing to the new record.
   - `cut_bridge`: mark `sase_is_many_abstractions` cut. Put the bridge sentence into
     the `abstractions` description (fold it into the step-2 envelope) and say so in the
     cut note.

If the envelope cannot express a root choice placed after `what`, or cannot express the
reparenting, do not edit `sase_blog_zettel.md` by hand. Skip the schema change, record a
`PROPOSED FOLLOW-UP:` note on this phase bead naming the missing bob capability, still
do step 3, and say in the bead note which parts did not land.

### Phase 2 — Apply the 54 accepted Recs plus the types_of_tokens and 74th-record riders (`easy-notes`)

Covers every uncommented annotation, which means Bryan fully agreed with the Dec 7 🤖
Rec.

Source of truth: each record's own `🤖 **Rec:` note in
`~/bob/sase_blog_zettel/<stem>.md`. It carries the status, the fold host, a `Where:`
line (often "Move <a> → <b>") and sometimes a `Fix:` line. The triage PDF it links is
backup only.

In scope: every record with a Rec except the 18 commented records (listed in the table
above) and `five_layers_of_yaml`, which the `plugins` phase handles. That leaves 54
records. Also in scope are three riders:

- `types_of_tokens`: cut, with section unchanged. Bryan asked "We can probably just cut
  this, right?" and this phase agrees. This overrides its fold Rec at his request. It
  runs here, not in its own phase, because a one-line cut needs no separate frontier
  pass.
- `example_bob_project_cancellation_fix` (the 74th record, created after the snapshot,
  no Rec): anchor in `how_i_use_sase`. Before trusting its PROPOSED CLAIM numbers (35
  stalled tasks, seven hours, five defects), read `ref/chat/how_i_use_sase_epic_pick`
  and the evidence it cites. Note any number that does not verify.
- `out_of_tokens`: on top of its anchor verdict, add a note that its Rec's "Hosts
  interfaces, memory_and_docs_are_the_same" carry is stale.
  `memory_and_docs_are_the_same` folds into `glossary_and_decisions_memory_webs` per its
  own Rec, and the `meta-harness` phase decides `interfaces`. Carry lists come from fold
  notes, never from an anchor's Rec text.

Per record, run one
`bob records update sase_blog_zettel <stem> -s status=<anchor|fold|cut> [-s section=<section>] -n '<verdict note>'`.
Dry-run (`-d`) the first two or three to confirm the rendered notes. Folds take their
host's final section; the Rec's `Where:` line already names it.
`inspired_by_the_sase_paper` and `swes_build_the_software_factory` keep `intro` and name
the intro frame of [[sase_blog_contents]] as their host (the existing exception).

`Fix:` lines (about 20 records): if a Fix changes what the claim asserts, add a dated
`PROPOSED CLAIM: …` note. Check any SASE fact against this repo's code and docs first;
for example, `agents_launch_agents` becomes present tense via LaunchApproval,
`host_owned_completion` gets the hack-to-asset rewrite condition, "every command"
becomes "commands routed through the tool runner", plus the staged-handoff wording and
the SASE-paper disambiguation. If a Fix is a writing instruction, carry it as the job in
the verdict note. Never edit `claim:` except for a typo.

Do not touch the 18 commented records or `five_layers_of_yaml`. Expected result: 15 Rec
anchors plus the 74th record anchored, the remaining accepted folds and cuts applied,
and `types_of_tokens` cut.

### Phase 3 — Fold Nadella and usage limits into the meta-harness and settle interfaces (`meta-harness`)

Covers commented records #3 `microsoft_ceo_thinks_model_agnostic_architecture_is_good`,
#4 `usage_limits_and_api_costs`, and #17 `interfaces`.

- Nadella record: fold to `sase_is_a_meta_harness` in section `what`. Bryan took the
  Rec's Alt. Copy exact lines, timestamps, and the episode URL from the vault note
  `ref/blogs/software_engineering_after_code_becomes_cheap_with_satya_nadella` (The
  Pragmatic Engineer, 2026-11-16). Best line, the "acid test" (~49:42–50:15): replace
  any model and still hill-climb a private eval, or you are not a sovereign firm.
  Lock-in line (~43:23–43:54): harness, model, and memory coupled means you can never
  get out. Context line (~46:18): "Your memory and context is yours then." Optional for
  Research Swarms: critique across model families (~16:43). Add a subtlety note: SASE
  does not own the harnesses; it wraps CLIs and keeps context, memory, and action space
  separate, which is exactly Nadella's list. Optionally admit SASE passes the swap half
  of the test and, without evals, fails the hill-climb half (ties to the `evals` fold).
  Tag the quotes `[VERIFY audio before quoting verbatim]` because the transcripts are
  ASR. Use the Dwarkesh "cable TV of agents" line or the CNN/Zakaria quote only if the
  source is already captured in the vault. Otherwise note it as optional and uncaptured.
  Add a `PROPOSED CLAIM:` that replaces the TODO claim with an assertion.
- `usage_limits_and_api_costs`: fold to `sase_is_a_meta_harness` in section `what`,
  beside alias pools, auto-retry, and installs. This is Bryan's host; note that the Rec
  chose The Machine Is the Bottleneck. Check `docs/reference/providers/usage.md` and the
  code: SASE stores token counts and renders usage windows for its providers, but no
  dollar costs. Add a `PROPOSED CLAIM:` that drops or qualifies "API costs".
- `interfaces`: first add a salvage note to `sase_is_a_meta_harness` carrying the one
  line worth keeping. It is the adapter-tax confession: the agent-CLI adapter layer was
  "built in haste… crucial and poorly thought out"
  (`decisions:adapters-normalize-harnesses` is that tax). Then apply decision
  `interfaces_cut` (see its callouts under Decisions). Either way, drop the
  Managed-Agents aside.

### Phase 4 — Anchor the prompt composer and fold the Agents-tab tour (`tui`)

Covers commented records #2 `the_prompt_composer` and #11 `decks_cards_and_blocks`.

- `the_prompt_composer`: anchor in section `tui`. Add a dated feature-inventory note
  built from this repo's docs and code (every feature Bryan would demo, each verified to
  exist). The macro LSP support (`sase lsp`, the `sase-nvim` companion) goes here, not
  in the plugin beat. Add a `PROPOSED CLAIM:` that replaces the "Maybe too much time?"
  shrug with an assertion, keeping that line as the beat's self-critique. Record the
  demotion option: shrink into `why_a_tui` at dictation if the post runs over budget.
- `decks_cards_and_blocks`: fold to `why_a_tui` in section `tui` as a quick Agents-tab
  tour: decks → cards → blocks drilldown, `z` folding, splits, hijack/fork. Verify each
  item in the TUI docs and code before listing it. The `PROPOSED CLAIM:` reframes decks
  as presentation rather than storage or wire format; confirm that in code first.
  Telegram note: `sase-telegram` is the pocket cockpit but is not ideal. Mobile
  correction: Bryan wrote that a dedicated mobile app is "planned", but a Rust
  `sase_gateway` (in sase-core; open it with `/sase_repo`) and a private Android MVP
  already exist, with no store release and no iOS. Default wording: "a private Android
  MVP exists", one clause, no promises. Record "planned" as the alternative to settle at
  dictation. If the Android MVP cannot be verified from what the workspace can open,
  hedge the note to match.

### Phase 5 — Recast artifact_links around what works and rehome repos_vs_directories (`artifacts`)

Covers commented records #5 `artifact_links` and #7 `repos_vs_directories`. Measure
read-only only: never run artifact-link repair, migration, import, or doctor commands.

- `artifact_links`: apply decision `artifact_links_anchor` (see its callouts under
  Decisions). Under either branch, record dated notes tagged `[VERIFY on publish]`:
  - What works and gets used: commit trailers projected into `implements`/`produced-by`
    links (~13.6K on 2026-12-08); audited reads (~13.4K, with `sase artifact read` the
    most-used artifact command); plan→bead `implements` with complete recent coverage;
    manual `related` links.
  - The disclaimer Bryan asked for, covering what is unused, broken, or partial: the
    `launched` relation has 0 rows; `prompt_prose` has 0 rows and citation edges are
    collapsing month over month; research-lineage derivation matches only `__a`/`__b`
    (bead `sase-15r`); plan "Referenced By" tables stopped 2026-09-10; about 2K outbox
    events are queued; TUI link-follow actions are essentially unused; epics `sase-yy`
    and `sase-w3` are open. Re-measure any count that has a cheap read-only command.
    Otherwise keep the 2026-12-08 figure, labeled as such. Add a `PROPOSED CLAIM:` built
    around what works, with a one-line disclaimer.
- `repos_vs_directories`: fold to whichever host decision `artifact_links_anchor` names
  (see Decisions). The `PROPOSED CLAIM:` must be present tense. Check this repo's code
  and docs first, but the expected facts are: sidecar repos shipped; the old per-project
  storage toggle was removed; the workspace provider chooses the layout, not each
  artifact type. Bryan's comment notes this was an important design decision; keep that
  framing.

### Phase 6 — Anchor the plugin architecture, fold mentors as a warning, rehome five_layers (`plugins`)

Covers commented records #9 `everything_is_a_plugin` and #10 `mentors`, plus the
`five_layers_of_yaml` cascade held back from `easy-notes`.

- `everything_is_a_plugin`: anchor in section `automation`. Budget note: a ~120–150 word
  beat. Bryan: "Users need to know about sase-github as a practical matter." Fix the
  taxonomy against this repo's packaging and source before writing:
  - count the pluggy entry-point groups (research counted 13);
  - `sase-telegram` (CLI job scripts) and `sase-nvim` (editor files) are companion
    packages, not pluggy plugins;
  - `sase-github` is the practical required install for PRs. Check the install command:
    research found that `--with` replaces the plugin set, which deserves a caveat;
  - `decisions:plugin-commands` supplies the one-sentence mechanism. Add a
    `PROPOSED CLAIM:` with the corrected taxonomy.
- `mentors`: fold to `ai_slop` in section `not_ready`. The warning is the content.
  Mentors are fully built (~10K LOC), yet have zero configured profiles, zero `MENTORS:`
  sections, and zero recorded runs; Bryan deleted his profiles 2026-08-09. Find his
  vault highlight on the Anthropic review-noise post ("This feels like the problem I was
  having with mentors") and link it. Re-measure the zero counts read-only and tag them
  `[VERIFY on publish]`. Note the alternative, a one-clause mention in the plugin beat
  that presents mentors as usable, and that it was not taken because Bryan asked for a
  major warning.
- `five_layers_of_yaml`: apply decision `five_layers_to_plugin` (see its callouts under
  Decisions).

### Phase 7 — Shape the Future Work beat and fold monorepo scaling into the close (`future-work`)

Covers commented records #14 `bob_task_events`, #15 `files_not_tracked_by_a_vcs`, #16
`goals`, #6 `bead_lifecycle`, and #8 `monorepo_tools_are_trending`.

- Apply decision `future_work_shape` (see its callouts under Decisions). Bryan rejected
  the Research Swarms host, and this phase agrees. The future-work anchor's
  `PROPOSED CLAIM:` follows Bryan's comment: lately most of his agent launches just work
  Obsidian tasks, so a Bob ↔ beads integration plus a SASE-side lifecycle policy (when
  and how beads auto-launch agents) would launch them automatically.
- `goals`: fold to the future-work anchor. Frame it honestly. The Rust goal ledger
  shipped 2026-09-28 (`decisions:goal-ledger`) and has 0 goals created; re-measure that
  read-only. Host binding (`decisions:goals-host-binds`) is accepted but not wired end
  to end; verify this. The wish is to bind agents to real Obsidian goals, not to add a
  second goal store.
- `files_not_tracked_by_a_vcs`: fold to the future-work anchor, next to
  `bob_task_events` as Bryan asked. Precision: explicit output snapshots already ship
  (`sase artifact create` and launch-time `@file:` capture). The real gap is automatic
  read-time snapshotting of non-VCS inputs, with access control. Privacy check: read
  `src/sase/core/artifact_capture_policy.py` and the agents-sidecar publish path to see
  whether `@file:` captures can reach the public agents sidecar without a sensitive-path
  guard. If confirmed, add `PROPOSED FOLLOW-UP: (bug) …` with the evidence on this phase
  bead. Either way, the record note hedges launch-time capture until the question is
  resolved.
- `bead_lifecycle`: fold to the future-work anchor as the missing lifecycle policy
  (Bryan named it in the Bob Task Events comment), framed as a disclaimer or future-work
  note. Name `plan_mode_is_a_gate` as the alternative host in the note.
- `monorepo_tools_are_trending`: fold to `swes_only_build_factories_now` in section
  `close`, taking Bryan's "conclusion" option. Add a `PROPOSED CLAIM:` that turns the
  market forecast into a first-person lesson: agent-written code makes even a one-person
  project monorepo-scale fast, so build VCS-agnostic and plan for scale from day one.
  Re-measure SASE's own receipts read-only (research saw ~17–19K commits and millions of
  LOC in under a year) and tag them `[VERIFY on publish]`. In the note, name the
  alternatives: fold into the future-work anchor, or into the plugin anchor.

### Phase 8 — Fold agent_archive with an accurate restore disclaimer (`agent-archive`)

Covers commented record #13 `agent_archive`.

Fold to `agents_are_single_turn` in section `turn`, as recommended and as Bryan agreed.
Add a `PROPOSED CLAIM:` that sharpens the claim rather than making it vaguer:

- drop "(including agents run by different users)". Cross-user import was deliberately
  deleted (`decisions:agents-sync-publish-only`);
- Restore only un-dismisses; Fork (`F`) is how an agent continues. Bryan asked for a
  disclaimer. Name only failure modes the docs actually record (for example unreadable
  bundles, gc re-hiding, a missing chat.md; verify each). Attribute frequency to Bryan
  ("restore still breaks on me"), not to a measured rate, because apollo's revive log
  shows 0 events. If `the_fork_macro`'s "different users on different machines" clause
  conflicts with the same decision, add a `PROPOSED CLAIM:` note there too. The docs
  contradict each other on whether revive purges (`agents-tab.md` vs
  `agent-statuses.md`). Flag it with a `PROPOSED FOLLOW-UP:` note on this phase bead; do
  not fix docs here.

### Phase 9 — Fold remote_machines now with a pending claim (`remote-machines`)

Covers commented record #18 `remote_machines`.

Fold to `the_machine_is_the_bottleneck` in section `project` now. Bryan agreed with the
fold; his `^replace-remote-machines` task gates the post's wording, not this status
write. Add `PROPOSED CLAIM (pending ^replace-remote-machines): …` covering the reality
that remote is being flagged off: `%dispatch` was built across apollo, athena, and the
Mac; cross-machine fork, transcript, hijack, and notification bugs are why it is being
pulled; machines-as-a-pool is still the right model. Read the task in `~/bob/sase.md`
(do not edit it) and run `sase flag list` read-only to state its current progress. Add a
`[VERIFY on publish]` note to re-check the task's status before dictation.

### Phase 10 — Prune empty sections, reconcile carries, sync, and verify the album (`integration`)

Album-wide close-out.

1. Remove leaf `section` choices left with zero records, using one `bob albums update`
   envelope (dry-run first). Expected: `the_agent_cli`; also `plan` if
   `artifact_links_anchor` is no; also `future` if `future_work_shape` placed the beat
   in the Conclusion. Never remove a parent choice (`what`, `abstractions`), and never
   remove a choice that a cut record still uses.
2. Reconcile carries. Wherever an anchor's 🤖 Rec "Carries"/"Hosts" text differs from
   the folds that now name it, add one dated `Carries:` note listing the actual folds.
3. Run `bob albums sync -d`, then `bob albums sync` (the epic's only sync).
4. `bob records check -f json` and `bob albums check -f json` must report no findings
   for `sase_blog_zettel`. Findings in other albums are out of scope; list them, do not
   fix them.
5. Verify these invariants with a script over the record files (read-only): 0 `seed`; 0
   `later`; every fold's verdict note names an anchor-status host or the intro frame;
   fold and host sections agree; no fold names another fold as its host; every cut
   record sits in a valid section. Compute the expected anchor/fold/cut counts from the
   accepted decisions and compare. With every default, that is 20 anchors, 51 folds, and
   3 cuts over 74 records.
6. Read `sase_blog_zettel/tracks/status/anchor.md` top to bottom as the whole-essay
   test. Report the anchor count and an estimated word range against the
   ~4,500–6,000-word budget (anchors earn 100–300 words; folds 1–3 sentences), with the
   recorded demotion options (`why_a_tui`, `the_prompt_composer`, `artifact_links`).
7. Do not edit `sase_blog_contents.md` or Bryan's task notes, and do not complete
   `^anchor-fold-cut`; Bryan closes it after reading the anchor walk. List any place
   where the spine in `sase_blog_contents.md` contradicts the new structure in your
   final report.

## Report open questions carried as phase defaults

The five-decision cap leaves the report's remaining open questions as defaults in the
phase descriptions:

- **Archive disclaimer scope** (`agent-archive`): name only documented failure modes and
  attribute frequency to Bryan's experience.
- **Mobile wording** (`tui`): "a private Android MVP exists"; "planned" is recorded as
  the dictation alternative.
- **Mentors placement** (`plugins`): AI Slop exhibit; the plugin-beat clause is noted as
  the alternative.
- **Remote timing** (`remote-machines`): mark now with a pending claim.
- **Phase sizing**: settled above.
- **Launching project**: this epic runs from the `sase` project, where blog coordination
  lives, and its deliverables are committed vault updates.

The lower-tier forks the report listed carry their alternatives in phase notes:
bead-lifecycle host, monorepo host, decks weight, and usage-limits host (one researcher
dissented).

## Expected end state

With every default, the album holds 20 anchors, 51 folds, and 3 cuts over the existing
74 records, with 0 `seed` and 0 `later`. The cuts are
`implemented_before_the_codex_app`, `types_of_tokens`, and `interfaces`. The
`abstractions` section exists; `the_agent_cli` is pruned. The `check`s run clean, and
`tracks/status/anchor.md` reads as the post's spine. Other decision answers shift these
counts predictably, and `integration` computes the expected numbers from the accepted
answers.

## Out of scope

- Drafting or dictating article prose; editing `## Draft` sections or
  `sase_blog_contents.md`.
- Waiting on `^replace-remote-machines`, `^put-date-calendar`, or any pre-blog rider.
- Reopening `^tracks-subtracks` (cancelled 2026-12-08) or resurrecting the old worked
  example.
- Publishing any dated count. Publish-day rechecks also cover remote-replacement status,
  the goal-binding rollout, mentor usage, and the quote audio.
- Running artifact-link repair, migration, or import commands.
- Memory or agent-instruction changes. The report proposes none.

## Follow-ups (not in this epic)

- Dictation of the anchors into `sase_blog_contents.md`, using the PROPOSED CLAIM notes
  and demotion options this epic records.
- Whatever `PROPOSED FOLLOW-UP:` notes the phases leave: the `@file` sidecar privacy
  question, the archive-docs revive contradiction, and any missing bob album-envelope
  capability.
