---
tier: tale
title: Reviewer notes and several models for
goal:
  "Every #grill reviewer records what it changed in a grill_notes variable, and #grill
  accepts one or more reviewer models that run in order."
size: small
decisions:
  approval_screen:
    ask:
      Should the coder also file a task bead to show grill_notes on the plan approval
      screen?
    choices:
      later: Wait until a few real runs show the notes are worth reading
      file: File a feature bead now; this plan still changes only the macro
    default: later
    why: No grill_notes exist yet, so nobody knows if they would change an approval.
    answer: later
  handoff_names:
    ask: Should the macro tell agents to omit --name when they hand off?
    choices:
      omit: Handoffs never collide, but reviewers get numbered names instead of "review"
      allow:
        Names are readable, but a reused one breaks the chain until sase-23n is fixed
    default: omit
    why: All five past runs chose "review", so a second reviewer would probably collide.
    answer: allow
  model_limit:
    ask: Should the macro discourage more than two reviewers?
    choices:
      none: No limit is stated; the pipe chain limit is the only backstop
      hint: The input description says two is a sensible maximum; nothing enforces it
    default: none
    why: You choose the models on each call, so the cost is already visible to you.
    answer: none
  engine_default:
    ask:
      Should the coder also file a bead to make sase turn a plain default into a list
      for repeatable inputs?
    choices:
      skip: The macro keeps its one-line workaround
      file: File a small bead; the macro keeps the workaround until that lands
    default: skip
    why: Only this macro needs it today, and one line covers it.
    answer: skip
proposed_by: bbugyi200.apollo.research.sase-23m.plan
proposed_with: claude/opus
bead: sase-23m
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 20:45:46
status: wip
---

- **BEAD:**
  [sase-23m](https://github.com/sase-org/sase--beads/blob/main/pages/sase-23m/README.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                                 | Why                                                                  |
| ------------ | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| derives-from | [research:202612/grill_reviewer_notes_and_model_chain/grill_reviewer_notes_and_model_chain__final.md][1] | Recommends this macro entry, its wording and the requirement changes |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/grill_reviewer_notes_and_model_chain/grill_reviewer_notes_and_model_chain__final.md

<!-- sase:links:end -->

# Reviewer notes and several models for `#grill`

This delivers bead `sase-23m`. It replaces one macro entry in the `chezmoi` repo and
changes no sase code.

- **Notes:** each reviewer sets `grill_notes`, a JSON list of one-line strings saying
  what it changed and why. `[]` means it reviewed the plan and changed nothing.
- **Models:** a repeatable `models` input replaces `model_name`. Reviewers run one after
  another in the order given. Each may edit the plan, and only the last proposes it.
- **Default:** still one `codex/gpt-6.3-astra` review. The text grows from 41 to 55
  words.

The notes will not appear on the plan approval screen. Bryan reads them in the Agents
tab or with `sase var list --key grill_notes`.

## Changes to the original requirements

These come from the research report. It was written after this work was launched, so
Bryan has not reviewed it.

1. **Added:** a reviewer that changes nothing still records `[]`, so "no changes" and
   "forgot" look different.
2. **Added:** notes say why, not only what.
3. **Added:** handoffs omit `--name`. A reused name is accepted at staging and fails
   after the turn has ended (`sase-23n`). Plan feedback can trigger this with a single
   reviewer, because the replanner sees the original `#grill` text again.
4. **Clarified:** several models means a sequence. It is not parallel review or a pool
   to pick from. An agent has one turn and cannot wait to merge results
   (`decisions:single-turn-agents`).
5. **Changed:** the input type is `model` instead of `line`, so a typo fails at launch.
   `astra` alone is rejected; use the full ID.
6. **Changed:** `model_name` becomes `models`. An old `#grill(model_name=opus)` call
   would silently review with Astra, because sase ignores unknown named arguments. The
   report found no recorded launch that used the old name.

## Implementation

1. Open the repo with `/sase_repo`
   (`sase repo open chezmoi -r "Update the grill macro for sase-23m"`) and read its
   `AGENTS.md`.
2. In `home/dot_config/sase/sase.yml`, replace the whole `grill` entry under `macros:`
   with the block below. Keep its place in the `keep-sorted` block, and change nothing
   else.

   ```yaml
   grill:
     description:
       Have one or more models review a plan, in order, before it is proposed.
     input:
       models:
         type: model
         default: codex/gpt-6.3-astra
         repeatable: true
         description: Reviewer models, in order. The last one proposes the plan.
     content: |-
       {% set reviewers = [models] if models is string else models -%}
       Don't propose your plan yourself. Once it validates, use `/sase_handoff` (omit `--name`) to have it reviewed by `{{ reviewers | join("`, then `") }}`. {% if reviewers | length > 1 %}Each{% else %}The{% endif %} reviewer should make only improvements it has high confidence in, use `/sase_var` to set `grill_notes` to a JSON list of one-line strings saying what it changed and why (`[]` if nothing), and then {% if reviewers | length > 1 %}hand off to the next reviewer with these same instructions. Only the last reviewer proposes the plan{% else %}propose the plan{% endif %}.
   ```

   Keep the `{% set %}` line. Explicit values arrive as a list, but `bind_input_args`
   passes a default through unchanged, so without that line the default prints one
   letter at a time. Keep the default a plain string too: `sase doctor` checks model
   defaults only when they are strings.

   > [!decision] handoff_names = allow Remove the parenthetical that says to omit
   > `--name` from the content.

   > [!decision] model_limit = hint End the `models` description with "Two is a sensible
   > maximum."

3. File only the follow-up beads that the decisions ask for, using `/sase_new_task`.

   > [!decision] approval_screen = file File a feature bead: show each reviewer's
   > `grill_notes` on the plan approval screen.

   > [!decision] engine_default = file File a small feature bead: `bind_input_args` in
   > `src/sase/macro/input_binding.py` should wrap a plain default in a list when the
   > input is repeatable.

## Check the result

Run these before finishing. The installed macro stays unchanged until the commit lands,
so load the edited YAML directly: pass its `grill` entry to `parse_macro_entries`
(`sase.macro.loader_parsing`), then expand each call with
`process_macro_references_with_catalog` (`sase.macro.processor`). Use the Python
interpreter from the installed `sase` tool, and keep the script outside both repos.

| Call                                                 | Expected                                                     |
| ---------------------------------------------------- | ------------------------------------------------------------ |
| `#grill`, `#grill()`                                 | Reviewed by Astra only; identical text                       |
| `#grill:opus`, `#grill(opus)`, `#grill(models=opus)` | Reviewed by Opus only; identical text                        |
| `#grill:opus,codex/gpt-6.3-astra`                    | "`opus`, then `codex/gpt-6.3-astra`"; only the last proposes |
| `#grill(astra)`, `#grill(opus,opsu)`                 | Fails with a model error                                     |

The planner ran this exact block through the engine, and every row passed. The block
also passed the sase config schema and `keep-sorted`.

In the chezmoi checkout, run `git diff --check` and `just lint-keep-sorted`, and confirm
that the diff touches only the `grill` entry. The repo's Lua, Python and Markdown checks
do not cover this file.

No agent has run the new wording yet, and no session has used two reviewers. The first
real `#grill` run and the first two-model run are the live tests. Put a strong model
last: a last reviewer below the capability floor, such as `sonnet`, adds an escalation
turn before the plan reaches Bryan (`decisions:escalation-floors`).

## Finish

1. Record the return, using this plan's ref as the first evidence item:

   ```bash
   sase bead return sase-23m -o done \
     -s '#grill takes one or more reviewer models in order, and each reviewer records its changes in the grill_notes sase variable.' \
     -v 'Run: sase macro expand "#grill:opus,codex/gpt-6.3-astra". After the next #grill run, sase var list --key grill_notes shows the notes.' \
     -e <this plan's ref> \
     -e research:202612/grill_reviewer_notes_and_model_chain/grill_reviewer_notes_and_model_chain__final.md
   ```

2. Finish through `/sase_final` with a `commit` decision for the chezmoi checkout and
   `bead_action: "close"` for `sase-23m`. The host makes the commit
   (`decisions:host-owned-completion`), and chezmoi's `commit_hooks.after` then runs
   `chezmoi update -a --force`, so do not apply it by hand.
