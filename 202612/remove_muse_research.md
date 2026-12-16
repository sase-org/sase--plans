---
tier: tale
title: Drop Muse from routine research swarms
goal:
  The rsa snippet launches four researchers when available and the lead no longer waits
  for a Muse report.
size: small
proposed_by: bbugyi200.apollo.jd
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-16 12:40:15
status: done
---

# Drop Muse from routine research swarms

For `~/bob/sase.md#^remove-muse-research`, remove the explicit Muse opt-in from Bryan's
`rsa` snippet. This saves the lead one required report per run when Muse is available.
Keep `muse=true` available for a deliberate second opinion.

## Evidence for the change

I compared ten consecutive pairs of Muse drafts and lead reports from December
13–16, 2026. **None of the ten leads credited Muse alone with the main verdict or chosen
approach.** I distinguished decisive input from agreement, rejected proposals and
adopted secondary details. The leads describe substantial agreement among all five
researchers in nine cases. In the remaining case the lead chose the other four
researchers' priority for the current round.

The suspicion holds for **decisive** contributions in this sample. It would overstate
the evidence to call the reports wasted. The lead sometimes used Muse's caveats, even
when it rejected the proposed solution.

| Report stem                                 | What the lead did with Muse's input                                                                               |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `master_gate_green_codex_cliff_round`       | Rechecked and rejected or deferred the top four picks. Kept two candidates for a later round.                     |
| `bob_loop_umbrella_epic`                    | Kept the common umbrella design and used Muse's watcher cleanup precautions and repository ownership rules.       |
| `expected_commit_policy`                    | Rejected Muse's test for who owes a commit. Kept the warning about work after a gate, also raised by Gemini.      |
| `bob_sase_delegation_design`                | Chose a new plugin over Muse's in-tree bridge and rejected its tag family.                                        |
| `tool_runs_expanded_header_parity`          | Kept the collapsed display unchanged despite Muse's proposal to extend it.                                        |
| `sase_blog_seed_triage_verdicts`            | Agreed on folding both seeds. Chose the other host for the rewrite and rejected Muse's ordering and quote advice. |
| `thirteen_is_relative_to_helpers`           | Agreed on deleting duplicates. Credited Muse with the separate `_same_path` finding.                              |
| `sase_blog_page9_heading_and_contradiction` | Rejected the alternate heading, retained a concern shared with Gemini as a writing constraint.                    |
| `future_work_merge_into_how_i_use`          | Chose the merge, kept Muse's fallback of moving the material to the conclusion.                                   |
| `multi_project_tag_fanout`                  | Chose a native project axis and a different key. Credited Muse's validation and test analysis.                    |

To reproduce the sample, use `/sase_repo` to open `research` and take the first ten
paths from the following command in the returned checkout.

```sh
git log c3932f17a16c --diff-filter=A --name-only --pretty=format: -- '202612/*/*__final.md' | grep -v '^$' | head -10
```

For each stem above, compare `research:202612/<stem>/<stem>__mus.md` with its
`__final.md` sibling using `sase artifact read`. Use the lead's decisions and explicit
attribution, before linker edits. The five researcher files per topic total 1,305,324
bytes by Git tree metadata. Muse accounts for 153,142 bytes (11.7%). This measures
report volume only. The sample cannot establish time or token savings, uncredited
influence, or outcomes on other projects.

## Implementation

1. Use `/sase_repo` and
   `sase repo open chezmoi -r "Update the rsa research swarm snippet"`. Read the
   returned checkout's `AGENTS.md`. Confirm the winning `rsa` and `rs` templates with
   `sase snippet show rsa -f markdown` and the equivalent for `rs`.
2. In that checkout's `home/dot_config/sase/sase.yml`, delete only `muse=true,` from
   `ace.snippets.rsa`. Preserve the other arguments, the block scalar and the `:: $1`
   topic placeholder. The expected template is

   ```text
   #research_swarm(lead_model=claude-fable-5,gemini=true,grok=true,image=true,image_model=codex/gpt-6.3-astra,codex_model=codex/gpt-6.3-astra):: $1
   ```

3. Leave `rs` and the plugin unchanged. In `sase-research-artifacts`,
   `src/sase_research_artifacts/xprompts/research_swarm.md` already defaults `muse` to
   false and derives peer lists, waits, required suffixes and report trees from the
   active researchers. No provider disable, public argument removal, change to past
   prompts or reports, direct home edit or Bob edit is needed.

## Acceptance and rollout

- Parse the edited YAML and its Git baseline with `parse_ace_snippets` from
  `sase.macro.snippet_config_yaml`. Assert the sole change is the specified deletion.
  Check the linked diff and run `git diff --check` there.
- Dry-run both templates with a sample topic in place of `$1`. Use `/sase_repo` to open
  `sase-research-artifacts` and put its returned checkout's `src` first on `PYTHONPATH`
  for the SASE virtual environment. The unqualified workspace environment loaded an
  older macro during planning. Call
  `sase.agent.macro_swarm.expand_macro_swarms_with_metadata([prompt])`, join the
  resulting prompts with segment separators and apply
  `sase.core.agent_launch_facade.filter_conditional_prompt_text`. No live agents are
  needed.
- With providers enabled, `rs` stays at `cdx, cld, final`. For `rsa`, eight agents
  become seven. The lead waits for and expects exactly `cdx, cld, grk, gem`. No `.mus`
  wait, Muse model, peer or `__mus.md` remains. Check the lead model, both Codex
  overrides, the image wait on the lead and the linker's waits on both lead and image.
  Preserve existing provider availability rules.
- Finish through `/sase_final` for the linked checkout per
  `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`. Its `sase/sase.yml` configures
  `chezmoi update -a --force` after commit. Leave application to that hook. After
  application, `sase snippet show rsa -f markdown` should show the new template.
  Restoring the removed argument reverses the change.
