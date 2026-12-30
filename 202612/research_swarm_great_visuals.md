---
tier: tale
title: Let the research swarm lead choose the visuals
goal:
  Give readers clear, evidence-backed visuals in published `#research_swarm` reports.
  Let the lead choose and check them without asking every researcher to make figures.
size: small
decisions:
  diagram_pass:
    ask: Should the separate Mermaid pass stop running automatically with `image=true`?
    choices:
      opt_in:
        Request the infographic with `image=true` and the Mermaid pass separately with
        `diagrams=true`
      follow_image: Keep the Mermaid pass with `image=true` unless explicitly disabled
    default: opt_in
    why:
      The pass can only propose Mermaid figures and often proposes three. The lead can
      choose any form.
    answer: opt_in
  agents_file:
    ask: Correct the plugin AGENTS.md line about the lead's Mermaid pointer?
    default: true
    why: This plan makes that line false, and every agent in that repo reads it.
    answer: true
proposed_by: bbugyi200.athena.sase-27q--review_2
proposed_with: agy/gemini-4-neon-xhigh
bead: sase-27q
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 19:59:50
status: wip
---

- **BEAD:**
  [sase-27q](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27q/README.md)

# Plan: Let the research swarm lead choose the visuals

## Verdict

Ask the lead for a concise report with great visuals. It sees all the evidence and can
choose what deserves a figure once for the whole swarm. I recommend making the separate
Mermaid pass opt-in for infographic requests. Plain swarms already skip it. Keep the
pass and the `/mermaid_diagrams` skill available.

## Evidence

The planner measured these results on 2026-12-29 from the research repo and this
machine's agent records.

**Flowcharts dominate the published Mermaid figures.**

| December 2026 swarm output                                 | Result                                                       |
| ---------------------------------------------------------- | ------------------------------------------------------------ |
| Mermaid figures in published reports                       | 181 of 192 are flowcharts                                    |
| Figures kept per diagram pass                              | exactly 3 in 45 of 74 runs, from a median of 14.5 candidates |
| Drafts with a non-infographic image                        | Codex 1%, Claude 15%, Gemini 2%, Muse 0%, Grok 58%           |
| Median time of the image agent (infographic plus diagrams) | 8.2 minutes                                                  |

The concentration at three suggests the usual cap may act as a target, even though
`research_diagrams.md` explicitly allows zero. Its roughly 4,200 words with the inlined
skill only produce Mermaid proposals. The skill allows quadrant charts but excludes
timelines. The 8.2 minutes cover both jobs, so they do not measure time saved by
skipping diagrams or effort spent by independent researchers.

**A short request can work.** 51 solo runs since November asked for "great visuals" or
"excellent visuals".

- 21 of them map to a registered report. All 21 contain a visual. Six contain images, 16
  images in total. Examples are stacked bars of launch delay, daily activity by machine,
  and ranked actions. Each chart fits its own question.
- 48 of the 51 opened `/mermaid_diagrams` without being told to. 18 also wrote plotting
  code. This supports trying an outcome-focused prompt while keeping a render check.

**Limits of this evidence.** Those runs were solo agents, mostly Opus, often on topics
with data to plot. They show feasibility. They cannot establish that the shorter prompt
improves swarm quality or that every lead will find the skill. The tradeoff with
`opt_in` is losing a second, render-checked set of suggestions on `image=true` runs. Use
`image=true, diagrams=true` to keep both jobs.

## Changes

All edits are in the linked repo `sase-research-artifacts`. Use `/sase_repo` to open it
with `sase repo open sase-research-artifacts -r "Update research swarm visuals"` and
read its `AGENTS.md` first. The macro is
`src/sase_research_artifacts/xprompts/research_swarm.md`.

### 1. Let the lead choose and check visuals

Replace the whole paragraph beginning "When you author or carry over Mermaid diagrams,
load `/mermaid_diagrams`" with this guidance.

> Make sure your report is concise, easy to understand, and contains great visuals. Use
> the form that makes the finding clearest. Reuse a strong visual or make your own.
> Check that each visual you include renders, is legible at report size, and matches the
> evidence. Simplify or omit any that fail. Save new image files beside the report with
> names starting with the report's stem. Embed local images with relative links and
> descriptive alt text.

Apply this to every lead, including a solo one. The check covers reused visuals and
inline diagrams too. It sets no count, type, palette, or review rounds.

### 2. Keep researchers focused on findings

After "The lead researcher will read every report and synthesize their findings after
you have all finished.", add just this paragraph.

> Leave figure creation and polish to the lead. If your research already produced a
> useful image, save it beside your draft with a name starting with the full draft stem
> (including the researcher suffix) and embed it with a relative link.

This keeps useful byproducts without assigning parallel plotting work or shortening the
drafts. The suffix distinguishes files in the shared month directory.

In the lead's multi-researcher step 3, move each draft's own linked image files with it
into the topic directory, keeping image basenames unchanged. For example,
`latency__cdx.md` can become `queues/queues__cdx.md` while its relative link to
`latency__cdx-bars.png` still works. Check the links after the move, including in the
consolidated report if reused. Preserve the existing checkout, no-overwrite and snapshot
rules. Leave shared or unrelated files alone. This matters even when no linker runs.

### 3. Preserve images through publication

The linker already validates relative links in step 4 and counts Mermaid fences in step
6, but only the companion infographic has an explicit image check.

- Add "image" before "table" in the step 2 inventory (preserving `"table, and link"`).
- In step 6, require "Every image and Mermaid diagram from the lead's report is still
  present" and check local image targets and alt text against the inventory. Keep these
  checks independent of both flags, and keep mentions of the infographic and proposed
  diagrams inside their existing flag-guarded blocks.

### 4. The separate Mermaid pass

> [!decision] diagram_pass = opt_in In `research_swarm.md`, change the `diagrams`
> input's default from `null` to `false`, set `run_diagrams` to `diagrams`, and describe
> the pass as off by default. `diagrams=true` adds the image segment and the linker,
> with or without `image=true`. Update the `image` and top-level descriptions if they
> imply diagrams. `image=true` still runs the infographic and the linker. Bryan's saved
> Research recipe passes `image=true` without `diagrams`, so this changes its behavior
> without a recipe edit.

> [!decision] diagram_pass = follow_image Leave the `diagrams` input and `run_diagrams`
> as they are.

With either answer, broaden the step 3 duplicate check in `research_diagrams.md` from
"it does not repeat a Mermaid diagram already in the report" to "it does not repeat an
image or diagram already in the report". This covers the lead's visuals while keeping
the separate infographic's existing role as a source of ideas.

### 5. Docs

- In `README.md` and `docs/macros.md`, distinguish the lead's own visuals (possible with
  any flags) from the companion outputs. Update the researcher handoff, the draft move
  and the proposal duplicate rule in `docs/macros.md`.
- Under `opt_in`, update the README macro list, the `image` and `diagrams` input rows,
  the "nullable bool that follows `image`" paragraph and execution matrix in
  `docs/macros.md`. Show `image=true, diagrams=true` for the old combined behavior.
- Remove both the lead's skill pointer and its fallback command from the README "Skill"
  section and `docs/architecture.md`. The diagrams pass and `#research(diagrams=true)`
  still use the skill.

> [!decision] agents_file In the plugin's hand-written `AGENTS.md`, drop the lead's
> pointer and the "If the skill is not deployed, the lead checks" fallback. Keep the
> rest of the bullet. The plugin has no `sase/memory/` to update or regenerate from.

### 6. Test the rendered prompts

Use `tests/test_macro_loading.py` with a neutral topic so the checks apply to the
macro's own instructions.

- Replace `test_research_swarm_points_only_the_lead_to_the_skill`. Across flag
  combinations and for a solo lead, check for "great visuals" and the render check. Only
  leads with drafts get the image move instruction. Check all five researcher segments
  for the handoff to the lead. Neither role gets Mermaid instructions.
- Update both assertions on the linker's "Every Mermaid diagram…" sentence, check for
  images in the step 2 inventory with and without proposals, and cover the broader
  duplicate rule in `test_research_diagrams_answers_reader_questions`.
- Extend `test_rendered_image_segment_inlines_guide_only_with_diagrams` to also check
  `(image=True, diagrams=None)` and `(image=True, diagrams=True)` so image-alone and
  combined guide expansion stay covered under pytest.
- Under `opt_in`, update `test_research_swarm_declares_typed_input` so `diagrams`
  (`xp.inputs[17]`) defaults to `False`, and update
  `test_research_swarm_diagrams_image_matrix` where `None` means the argument was
  omitted and the pass is off. In `test_research_swarm_can_opt_into_image_agent`, image
  alone keeps the infographic and linker but loses `#research/diagrams`, the image
  segment's report loop and the linker's manifest; keep the order and loop assertions
  for explicit combined flags. Pass `diagrams=True` alongside `image=True` for the
  combined cases in `test_research_swarm_dependency_graph_preserved` and
  `test_research_swarm_linker_final_layout_publishes_report`, and assert that
  `image=True` alone omits `<name>.diagrams.md` in the final layout test.

## Not changing

- `#research/diagrams` (beyond the one line above), the `/mermaid_diagrams` skill, and
  `#research(diagrams=true)`. They do what they say when someone asks for Mermaid.
- `#research/image`, the infographic, models, queueing, and the audio and planning
  agents.
- The host `sase` repo. Its real-plugin launch test checks membership and bead
  ownership, which stay the same.

## Verify

1. The plugin's Justfile needs a local `sase-core` checkout. Use `/sase_repo` from the
   host workspace for that dependency and point
   `SASE_RESEARCH_ARTIFACTS_SASE_CORE_SOURCE_DIR` at its printed path if needed. In the
   plugin checkout run `sase tool run check` (`decisions:guarded-recipes`), then
   `just test-wheel`.
2. Inspect expansions from the edited plugin with the two default researchers enabled.
   Default flags, image alone, diagrams alone and both flags should yield 3, 5, 5 and 5
   agents respectively. For runs with an image segment, use `_rendered_image_segment` to
   check that the guide appears exactly once when the pass runs and never otherwise.
   Image alone runs the pass only under `follow_image`. With either choice,
   `image=true, diagrams=false` skips it. The linker's preservation checks still apply
   when the pass is off.
3. Do not launch a trial swarm or update the global install. The changes take effect
   after Bryan updates the plugin (`decisions:global-install-is-human-only`).

## Finish

After verification the approved coder records the return and then closes the bead.
Substitute the approved plan's actual `plan:` reference and the checks that passed.

```bash
sase bead return sase-27q -o done \
  -s "The research swarm lead chooses and checks report visuals, and the linker preserves them" \
  -v "After updating the plugin, check that the lead prompt asks for great visuals and that figures in the next report render, match the evidence and clarify a finding." \
  -e "plan:<approved-plan-path>"
sase bead close sase-27q --note "<what you verified>"
```

For the next ten or so routine reports, judge whether figures clarify the findings,
render legibly and avoid duplication. A single well-chosen diagram can be enough. If
useful figures disappear or drafts get thinner, revisit steps 1 and 2.
