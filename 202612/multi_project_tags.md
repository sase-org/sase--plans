---
tier: epic
title: Run one prompt in several projects with side-by-side tags (+bob-cli +sase)
goal: "Typing project tags side by side at the start of a prompt (`+bob-cli +sase do x`)
  runs the whole prompt once in each project, with readable agent names, the true agent
  count shown before launch, and clear errors for typos. In the composer, Ctrl+F still
  replaces the project, and one new key adds a project or model instead.

  "
decisions:
  model_tags:
    ask:
      How should `%m` take several models, given that you removed repeated `%m` in June?
    choices:
      add_key:
        The add key turns `%m:opus` into `%m:%{opus | sonnet}`; `%m:a %m:b` stays an
        error
      typed:
        Also let `%m:opus %m:sonnet` at the prompt start launch both, undoing the June
        removal
    default: add_key
    why:
      Macros carry their own `%m`, so two of them are usually a conflict worth catching
    answer: add_key
  accept_key:
    ask: Which key adds a project or model without replacing the current one?
    choices:
      alt_f:
        Alt+F, next to Ctrl+F for replace; word-forward is off only while these menus
        are open
      ctrl_a:
        Ctrl+A, the report's pick; your tmux prefix is C-a, so it takes a double press
      plus:
        A plain `+`, no modifier; you can't type a literal `+` while one of these menus
        is open
    default: alt_f
    why:
      Your tmux claims both Ctrl+A and Alt+A as prefixes, so neither reaches sase in one
      press
    answer: alt_f
  mixed_refs:
    ask: "Also allow a Patch or other `#` ref beside a tag, as in `+sase #gh:my_pr`?"
    default: false
    why:
      "`%{+sase | #gh:my_pr}` already does this, and Patches carry extra launch rules"
    answer: false
  launch_limit:
    ask:
      Always confirm when one prompt would start more than 8 agents, even with confirm
      off?
    default: false
    why: The count is always shown first; add a limit only if real launches go wrong
    answer: false
  glossary_tag:
    ask: Update the Project Tag glossary entry to cover tags placed side by side?
    memory:
      - glossary:project-tag
    default: true
    corrects: An anchored tag (first word on its line) must resolve.
    answer: true
phases:
  - id: names
    title: Name fan-out agents by project
    depends_on: []
    size: small
    description:
      "names: name agents from a project alternation by project (audit.bob_cli,
      audit.sase) instead of by number, composing with the model suffix and falling back
      to numbers on a clash."
  - id: core
    title: Cluster rule in sase-core
    depends_on: []
    size: medium
    description:
      "core: in sase-core, add the shared prompt-start scanner, find side-by-side tags,
      rewrite them to an alternation, leave them alone during plain tag expansion, and
      report structured errors to Python and the LSP."
  - id: axis
    title: Split by project before swarms, repeats, and typed units
    depends_on:
      - names
    size: medium
    description:
      "axis: for today's `%{+a | +b}` syntax, split the prompt by project before macro
      swarms, `%repeat`, and typed units expand, so every agent runs in its own project;
      fixes sase-1xv."
  - id: accept
    title: Add mode for project and model completion in sase-core
    depends_on:
      - core
    size: medium
    description:
      "accept: in sase-core, add an Add mode beside Replace for the project and model
      completion planners, and fix both planners corrupting `%m:%{a | b}` prompts."
  - id: surfaces
    title: History, recents, cycling, and prefix writers understand clusters
    depends_on:
      - core
    size: medium
    description:
      "surfaces: move the sase-core pin and teach prompt history, project recents,
      Ctrl+P cycling, tag readers, and every prefix writer to treat side-by-side tags as
      one unit, before the syntax can launch."
  - id: counts
    title: Show the true agent count before launch
    depends_on:
      - axis
    size: medium
    description:
      "counts: one side-effect-free slot planner feeds the submit chooser, composer
      border, launch toast, approval preview, provider guard, and max_slots, replacing
      today's wrong counts."
  - id: launch
    title: Turn the syntax on
    depends_on:
      - axis
      - surfaces
      - counts
    size: medium
    description:
      "launch: rewrite clusters at the two shared planning points, validate authored
      text and final agents, fail closed on any cluster that slips through, and document
      the syntax."
  - id: composer
    title: Add key in the composer
    depends_on:
      - accept
      - launch
    size: medium
    description:
      "composer: add the configurable add key to the project and model menus, with check
      marks, key hints, quiet notices, one-step undo, help text, docs, and PNG
      snapshots."
proposed_by: bbugyi200.athena.research.6l.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-13 19:18:28
status: wip
---

- **PROMPT:**
  [prompts/202612/multi_project_tags.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/multi_project_tags.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                         | Why                                                                                          |
| ------------ | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/multi_project_tag_fanout/multi_project_tag_fanout__final.md][1] | Lead report whose recommended design, requirement changes, and phasing this plan implements. |

[1]:
  https://github.com/sase-org/sase--research/blob/main/202612/multi_project_tag_fanout/multi_project_tag_fanout__final.md

<!-- sase:links:end -->

# Plan: Run one prompt in several projects with side-by-side tags

## The rule

> **Project tags side by side at the start of a prompt run the whole prompt once in each
> project.**

"Start" means after frontmatter and leading `%directives`, separately for each `---`
segment. "Side by side" means only spaces or newlines between the tags. This plan calls
such a run of two or more tags a **cluster**.

| You type                                   | What happens                                                                 |
| ------------------------------------------ | ---------------------------------------------------------------------------- |
| `+bob-cli +sase do x`                      | 2 agents                                                                     |
| `%auto +bob-cli +sase #pr:foo do x`        | 2 agents; directives may come first                                          |
| `%m:%{opus \| sonnet} +bob-cli +sase do x` | 4 agents, named like `<base>.cld_opus.bob_cli`                               |
| `+bob-cli +sase #research_swarm: foo`      | 2 complete swarms, one per project                                           |
| `%r:3 +bob-cli +sase do x`                 | 2 chains of 3, one per project                                               |
| `+bob-cli +sase do x` `---` `+home do y`   | 3 agents; segments stay independent                                          |
| ``+sase do it like `+bob-cli` does``       | 1 agent; code spans stay literal                                             |
| `+sase port the retry logic from +bob-cli` | Error: put tags together at the start, or use backticks to mention a project |
| `+bob-cli +ssae do x`                      | Error: unknown tag, did you mean `+sase`?                                    |
| `+sase +SASE do x`                         | Error: same project twice; use `%repeat:2` to run it twice                   |
| `+sase #gh:my_pr do x`                     | Error: use `%{+sase \| #gh:my_pr}` (see `mixed_refs`)                        |
| `+sase %{+bob-cli \| +home} do x`          | Error: use one form, not both                                                |
| `%{+a +b \| +c} do x`                      | Error: write `%{+a \| +b \| +c}`                                             |

`+a +b do x` and `%{+a | +b} do x` must always give the same agents with the same names.
One agent per project is settled by the task's own note. Work that spans repositories
stays one agent that opens other repos with `sase repo open`.

## Background

The design comes from the lead report
`research:202612/multi_project_tag_fanout/multi_project_tag_fanout__final.md`, read for
this plan from its recorded snapshot. Its verdict is to build. These decisions govern
the work: `decisions:rust-core-required`, `decisions:project-labels-never-keys`,
`decisions:host-owned-completion`, and `decisions:single-turn-agents`.

### Checked against the code (sase `c341e1a305`, sase-core `3c04c17d`)

All of these came from running today's planners without launching anything.

| Prompt or action                               | Today                                                                                              |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `+bob-cli +sase do x`                          | Rejected by the one-target rule, so the syntax is free                                             |
| `+bob-cli +ssae do x`                          | Launches one agent in bob-cli; the typo stays in the text                                          |
| `%{+bob-cli \| +sase} #research_swarm: foo`    | Only the first swarm agent gets a project; the rest run in `#git:home` (`sase-1xv`)                |
| `%{a \| b} +sase x` `---` `+sase y`            | The approval preview counts 2 agents; 3 launch, so `max_slots` is checked against the wrong number |
| `%{+bob-cli \| +sase} do +home x`              | Passes validation, then each agent gets two workspace targets                                      |
| `%id:audit %{+bob-cli \| +sase} do x`          | Agents are named `audit.1` and `audit.2`                                                           |
| Ctrl+F on `+home` after `%m:%{opus \| sonnet}` | Produces `%m:+home %{opus \| sonnet}`, which breaks the model                                      |
| Ctrl+F on `==gp` after `%m:%{opus \| sonnet}`  | Produces `%m:gpt-5.6-sol:%{opus \| sonnet}`, also broken                                           |

### Where this plan differs from the report

1. **Add key.** The report picked Ctrl+A as fully reliable under tmux. The tmux server
   on this machine uses `C-a` as its prefix and `M-a` as `prefix2`, so Ctrl+A and Alt+A
   never reach sase in one press. The default is now Alt+F, which the composer already
   handles.
2. **Where clusters are rewritten.** The report leaned toward a new axis inside
   `plan_agent_launch_fanout`, but also required splitting before macro swarms expand.
   Swarms expand in Python before that planner runs, so both cannot hold. Clusters
   become `%{…}` text at the planning points every launch path already shares.
3. **Prefix writers.** `replace_vcs_workflow_tags()` puts its prefix in front of a
   prompt that has a `+tag`. The one-target error catches that today. Once clusters are
   legal, `sase prompt run ID -P "+bob-cli"` on a `+sase` prompt would silently start
   two agents. This must be fixed before the syntax is switched on.
4. **Completion bugs.** The two Ctrl+F failures above are not in the report. The new
   model add key writes exactly that `%m:%{…}` shape, so they must be fixed first.

### Report questions settled here

The plan schema allows five decisions, so these open questions take the report's
default.

| Question                                           | Settled as                                                                                                                 |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Does `+a +b` mean one agent per project?           | Yes; the task note says so                                                                                                 |
| Same project twice                                 | Launch error when typed; the add key just shows a notice                                                                   |
| Name explicit `%{+a \| +b}` agents by project too? | Yes, so both spellings match                                                                                               |
| Feature flag?                                      | No. The syntax is an error today, nothing is deprecated, and `launch` switches it on only after its supporting phases land |
| Bare `%wait` after a cluster                       | Still waits for the last agent only; documented. See follow-ups                                                            |

## Design that every phase shares

- **One mechanism, two spellings.** A cluster is rewritten to `%{#gh:a | #gh:b}`. There
  is no second fan-out engine and no new launch kind. Never emit a one-branch `%{X}`,
  which means "with and without X", and never emit named branches, which correlate with
  other named axes and would change the agent count.
- **Project axis.** A `%{…}` group at the start of a segment whose branches are each
  exactly one workspace target. `axis` and `names` work on this shape, so they improve
  today's explicit syntax on their own.
- **Plain expansion leaves clusters alone.** `expand_project_tags()`, and therefore
  `canonicalize_project_aliases_in_prompt()`, keeps `+a +b` as typed. Two things follow.
  History stores what you typed and replays correctly. And a launch path that forgets to
  rewrite a cluster leaves visible tags that the pre-spawn guard rejects, instead of
  quietly launching one agent.
- **Rewriting happens only while planning a launch**, never inside a running agent's
  prompt processing.
- **Labels are project names**, never directory keys.
- **Core first.** Finding, rewriting, and editing clusters live in `sase-core`. Python
  keeps launch policy, orchestration, and TUI code.

Every phase runs `sase tool run check` in each repository it changes. Phases that use
new bindings move `sase-core-revision.txt` as described in
`docs/contribute/rust-backend.md`.

## Phase `names`: name fan-out agents by project

In `src/sase/macro/_directive_alt_naming.py`, add a project-axis detector beside
`_detect_model_axis`. A component of `alt_id` is the project axis when every slot's
leading workspace ref is a known project and the component alone decides which project
it is. Replace that component with the project's display name, passed through
`_safe_fanout_suffix`.

- `%id:audit %{+bob-cli | +sase}` gives `audit.bob_cli` and `audit.sase`.
- With a model axis, both components are replaced, in source order.
- If one component sets both project and model (`%{+a %m:opus | +b %m:sonnet}`), keep
  today's model suffix.
- Named branches keep their names. If any branch is a Patch or an unknown ref, or two
  suffixes clash, use today's numbers for the whole group.

Expose the project-to-suffix step as a small helper, because `axis` needs it too. Update
the naming examples in `docs/reference/macros/directive-composition.md`.

## Phase `core`: the cluster rule in sase-core

Work in `crates/sase_core/src/project_tag/`, with bindings in `sase_core_py`.

1. **One prompt-start scanner.** `is_anchored` in `scan.rs` and `directive_prefix_len`
   in `accept.rs` each decide where leading directives end, and both stop inside
   `%m:%{opus | sonnet}`. Replace them with one scanner built on the launch directive
   grammar. It skips frontmatter, whitespace, directives with colon, backtick, or
   parenthesized arguments (including ones that wrap across lines), a typed directive's
   own fence, value alternations such as `%m:%{opus | sonnet}`, and whole `%{…}` groups.
2. **Finding clusters.** For each `---` segment, return the run of two or more adjacent
   tags at the prompt start, with each tag's span and resolution. The scan itself needs
   no catalog, so a cold catalog can never hide a cluster. Literal zones stay inert.
3. **Anchoring carries across a run.** A tag directly after an anchored tag is anchored
   too, so `+ssae` in `+bob-cli +ssae` is an unknown-tag error with a suggestion.
4. **Rewriting.** Replace a fully resolved cluster with `%{#gh:a | #gh:b}`, using the
   same replacement text `expand_project_tags` would. Running it twice changes nothing.
   Text with no valid cluster comes back byte for byte.
5. **Expansion leaves clusters untouched** and marks their entries as cluster members.
6. **Structured errors** with a code, a span, and a message: same project twice (compare
   resolved targets, so aliases and case count); a `#` ref beside a tag; a second target
   outside the cluster; a target both in a `%{…}` group and outside it; tags side by
   side inside a branch; and a comma-joined run such as `+bob-cli, +sase`, which today
   silently runs in sase alone.
7. **LSP.** `sase_macro_lsp` reports these errors and adds a hint on a valid cluster:
   "Runs once in each: bob-cli, sase".

> [!decision] mixed_refs = yes A cluster may also hold `#<workflow>:<ref>` workspace
> refs when at least one member is a `+` tag. Prompts with only `#` refs keep today's
> behavior. The "`#` ref beside a tag" error goes away, and the rewrite copies the ref
> as typed.

> [!decision] model_tags = typed Also find a run of two or more adjacent `%m` or
> `%model` directives at the prompt start and rewrite it to `%m:%{a | b}`. Each must
> hold one positional value. A repeated model is an error, and directives with keyword
> arguments never join. The same planning points apply it to text the user typed, before
> any macro expands and never to swarm bodies, so a `%m` that arrives from a macro still
> conflicts as it does today.

Test every row of the rule table that is purely about text, plus CRLF, non-ASCII
offsets, multi-line parenthesized directives, and clusters beside literal zones.

## Phase `axis`: split by project before swarms, repeats, and typed units

This phase fixes today's explicit `%{+a | +b}` syntax. It owns task bead `sase-1xv`;
close that bead when the work lands.

By default a project axis stays inside its segment, as now. That keeps one shared base
name and one shared predecessor. Split the segment into one copy per project only when
something must happen per project first:

| Segment also has        | Split happens                                                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| A macro swarm reference | In `_expand_macro_swarms_with_metadata()`, at every recursion level, before the swarm renders. Each copy gets its own template group and clan. |
| `%repeat`               | Before `launch_repeat_branch_if_applicable()`. Each project gets its own serial chain.                                                         |
| `%if` or `%proc`        | In `expand_prompt_for_typed_launch()`. Each project gets its own unit, because typed admission records only the first agent a unit starts.     |

All launch paths share these functions: `sase run`, the approval preview, the provider
guard, and typed admission. Keep them the only places that split.

- **Names.** An explicit `%id:audit` becomes `audit.<project>` in each copy, keeping its
  keyword arguments. Without an explicit name, each copy names itself.
- **Bare waits.** If a copy's first segment has a bare `%wait` or bare `#fork`, the
  second copy would wait on the first project's agents. Raise a launch error that says
  to name the agent. Copies that were not split are unaffected.

Tests: a three-agent swarm across two projects gives six agents, none in home, with two
separate clans; `%r:2` across two projects waits only within each project; a typed
`%proc` runs once per project; swarms with one plain tag are unchanged.

## Phase `accept`: an Add mode in sase-core

Both planners gain a mode, `replace` by default, so existing callers are unaffected. The
response says whether the edit was applied, the value was already present, or it was
refused, with a reason.

**First fix Replace.** Both planners must treat `%m:%{opus | sonnet}` as one directive.
Accepting a project must never insert text inside it, and accepting a model must replace
all of it.

**Add for projects** (`project_tag/accept.rs`):

| The segment has                        | Result                                                  |
| -------------------------------------- | ------------------------------------------------------- |
| A tag or cluster at the start          | The new tag goes after the last one                     |
| No target                              | Same as Replace                                         |
| That project already                   | The typed query is removed; reported as already present |
| A `#` ref, or a tag later in the prose | Refused, with the reason                                |

The caret lands after the new tag and its space, so you can type the next `+`. A trigger
inside a `%{…}` branch stays local to that branch, as now. A project whose name does not
fit tag syntax is refused.

**Add for models** (`editor/model_alias_shortcut.rs`):

| The segment has                                            | Result of adding `haiku`              |
| ---------------------------------------------------------- | ------------------------------------- |
| `%m:opus`                                                  | `%m:%{opus \| haiku}`                 |
| `%m:%{opus \| sonnet}`                                     | `%m:%{opus \| sonnet \| haiku}`       |
| `%{%m:opus \| %m:sonnet}`                                  | `%{%m:opus \| %m:sonnet \| %m:haiku}` |
| No model                                                   | `%m:haiku`                            |
| `haiku` already                                            | Reported as already present           |
| Keyword arguments, or branches that hold more than a model | Refused, with the reason              |

Aliases (`@small`) and efforts (`opus@high`) must survive wrapping and still plan to the
right model.

> [!decision] mixed_refs = yes Patch rows can be added beside a tag, and a tag can be
> added beside a `#` ref.

## Phase `surfaces`: history, recents, cycling, and prefix writers

Move the core pin. Clusters still cannot launch in this phase, so every change here must
be safe on its own.

- **Prefix writers.** Make `replace_vcs_workflow_tags()` replace a leading tag or whole
  cluster with the new prefix instead of putting the prefix in front of it. Then check
  every code path that puts a workspace ref into a prompt: `inherit_vcs_workflow_tag`,
  the history picker's prefix swap, bulk and custom launch, monitor follow-ups, strand
  escalation, chop admission, plan approval, and bead work. None may put a ref in front
  of an existing tag. Remove the matching limitation from
  `docs/reference/prompt-history.md`.
- **Primary project.** Where code wants "the project of this prompt", the first tag
  wins. This covers the `effective_*vcs_workflow_tag*` helpers, the completion root, ref
  resolution, and the launch toast label.
- **History.** Rows show the cluster as `+bob-cli +sase`. The Ctrl+K `project:` filter
  matches any member, and the seed built from a draft uses the first tag. Replaying or
  editing a stored cluster gives back the text as typed.
- **Recents.** Record every project in the cluster, with the first tag last so it
  becomes the current project. Cover both the submit-time and the after-launch
  recorders.
- **Cycling.** Ctrl+P and Ctrl+N replace or clear the whole cluster. Today they swap
  only the first tag, which would leave a stray tag that starts a second agent.

## Phase `counts`: show the true agent count before launch

Add one read-only planner, `src/sase/agent/launch_slots.py`, that lists the agents a
prompt will start. It follows the launcher's real steps, including its current limits.
It returns the final prompts, the count, the project and model axes, and whether the
count is exact. Use it in `build_preview_plan()`, the provider guard, and the TUI. It
must never run `$(…)` commands; if one is left unresolved, the count is reported as "at
least N".

- **Submit chooser.** The main row says what will happen. Enter works immediately, even
  while the count is loading. If planning fails, the row shows that error.

  ```text
  enter/s   Launch 4 agents
      +bob-cli +sase · 2 projects × 2 models
  ```

  With several panes, "Submit all" gives the total for the stack and "Submit current"
  gives the selected pane's count. A single agent keeps today's wording.

- **Composer border.** When the count is above one, show a quiet
  `2 agents · +bob-cli +sase` in the bottom border, with names in their project accents.
  On narrow screens it shortens to `2 agents`. This matters most when `confirm_on_enter`
  is off and the chooser never opens.
- **Toast.** `Launching 2 agents · +bob-cli +sase…`. The Prompt Inputs panel uses the
  same count.
- **Approval preview.** `max_slots` is checked against the real count. Each agent's
  heading names its own project; today every slot shows the requester's project because
  `slot_contexts` is never passed.

Read `tui_perf.md` first. Planning runs in a worker after a short idle delay, uses warm
catalogs, and drops results for text that has since changed. No planning, catalog
loading, or disk access happens on the UI thread or per keystroke.

> [!decision] launch_limit = yes Add `ace.prompt_submission.confirm_above: 8`. When the
> count is higher, the submit chooser opens even if `confirm_on_enter` is off.

## Phase `launch`: turn the syntax on

1. **Rewrite at the two shared planning points.** One is per segment at each level of
   `_expand_macro_swarms_with_metadata()`, before its "no `#`" shortcut and before the
   axis split, so clusters inside swarm bodies work too. The other is the start of
   `plan_prompt_fanout_variants()`, which covers direct callers such as restart
   planning, name validation, bead-work checks, and `sase doctor`.
2. **Validate twice.** `validate_project_tags_with_catalog()` checks the typed text with
   the new core errors, so messages name the right line and the composer keeps the
   draft. After fan-out, every final agent must have at most one workspace target.
3. **Fail closed.** `guard_project_tags_for_launch_units()` rejects any cluster that was
   not rewritten, even with a cold catalog, where it skips other checks today. A cluster
   that appears only after an inline macro expands is a launch error, not raw text in an
   agent's prompt.
4. **Sessions.** Sending a cluster as a follow-up to an existing agent session is a
   clear error, because a session continues one agent.
5. **Remote dispatch** still forwards the typed text. An older host rejects it with its
   one-target error.
6. **Nothing starts on error.** An unknown, disabled, provider-less, ambiguous, or
   repeated tag anywhere in a cluster stops the whole launch, and the draft is kept as
   typed.

**Docs.** Update `reference-syntax.md` (rule, table, errors),
`directive-composition.md`, `multi-agent-prompts.md`, and `directive-launch.md`. Say
plainly that a bare `%wait` after a cluster waits only for the last agent, and show how
to name each one.

> [!decision] glossary_tag Update the `glossary:project-tag` strand: tags side by side
> at the prompt start run the prompt once per project, and a tag directly after an
> anchored tag is anchored too. Follow `/sase_memory_write`, then run
> `sase memory init`.

**Tests.**

- `+a +b do x` and `%{+a | +b} do x` give identical prompts, names, and order, alone and
  with models, `%repeat`, swarms, `%id`, `%wait`, `%clan`, `#pr`, and `---`.
- Every row of the rule table, through `sase run`, the TUI preflight, the approval
  preview, and typed admission.
- The previewed count always equals the number of agents launched.
- A cancelled `+sase …` prompt replayed with `-P "+bob-cli"` starts one agent, in
  bob-cli.

## Phase `composer`: the add key

Read `ace.md` and `tui.md` first. Add a focused keymap scope,
`ace.keymaps.prompt_completion` with one action, `add`, following the `command_line`
scope (dataclass, loader, bundled default, validation). Ctrl+F and Ctrl+L stay fixed as
accept-and-replace.

> [!decision] accept_key = alt_f Default `alt+f`. With one of these menus open it adds;
> otherwise it keeps its current jobs, word-forward and taking one ghost word.

> [!decision] accept_key = ctrl_a Default `ctrl+a`. With no menu open it still moves to
> the start of the line. Document the tmux prefix conflict and `alt+f` as the
> alternative.

> [!decision] accept_key = plus Default `plus`, active only with a selectable row
> highlighted, so unmatched text such as `+1+2` can still be typed.

- The key works in the `+` project menu and the `=` and `==` model menus. Elsewhere it
  is not intercepted.
- Each add is a single undo step, closes the menu, and leaves the caret ready for the
  next `+`.
- Projects already in the cluster, and models already chosen, show a dim `✓`.
- The menu border shows both keys, for example `[Ctrl+F] replace  [Alt+F] add`, only
  when there is something to replace. It renders the configured key.
- "Already there" and refused adds show a short notice such as
  `+sase is already included`. A refusal changes nothing and keeps the menu open.
- Update the `?` help, `prompt-completion.md`, `prompt-completion-panels.md`,
  `prompt-input.md`, and the generated keymap page.

**PNG snapshots:** the project menu with one target and with a cluster, the model menu
with a wrapped value, the chooser for 2 and 4 agents, and the composer border at wide
and narrow widths, in dark and light themes. Run `just fix-tui-screenshots` with
selectors and inspect every change.

Before finishing, try the add key in a live sase TUI inside tmux. Add two projects and
two models, undo each, and confirm the chooser says 4 agents. Cancel instead of
launching.

## Follow-ups, not in this epic

The land agent files these with `/sase_new_task` after checking for duplicates:

- A bare `%wait` after a fan-out could wait for every agent in it, not just the last.
  This is the most likely next request. It also touches the typed planner's
  single-predecessor contract, so it needs its own design.
- `#gh:a #gh:b do x` with no tags silently uses only the first ref.
- `%repeat` with a non-project alternation makes round two wait on a name that round one
  never creates.
- `%{bob=+bob-cli | …}` does not recognize a tag right after `=`.
- A single-branch `%{+bob-cli}` also starts an agent in home; warn about it.
- Pressing the add key with no menu open could open the project picker directly.
