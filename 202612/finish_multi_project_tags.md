---
tier: tale
title: Fix the last side-by-side project tag gaps, then close sase-1xx
goal: "Agents no longer die because a macro's text contains a `+word`, every prompt that
  would give one agent two projects is refused before launch with a clear message, every
  launch path has side-by-side tag tests, and epic sase-1xx is closed.

  "
size: medium
bead: sase-1xx
proposed_by: bbugyi200.athena.sase-1xx.land
proposed_with: claude/opus
status: done
---

- **PARENT:**
  [202612/multi_project_tags.md](https://github.com/sase-org/sase--plans/blob/main/202612/multi_project_tags.md)
- **BEAD:**
  [sase-1xx](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xx/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md)
- **COMMITS:**
  - [3fcd576](https://github.com/sase-org/sase-core/commit/3fcd576d58abe77a032f2f403ef7b136dae8dd9e)
    — fix(project-tag): refuse two project groups and let the add key take a PR row

# Plan: Fix the last side-by-side project tag gaps, then close sase-1xx

## Where things stand

Epic `sase-1xx` lets `+bob-cli +sase do x` run a prompt once per project. Its eight
phases are closed. The landing review checked them against the code at sase `370040eb26`
and sase-core `ca87db48`:

- Side-by-side tags and `%{+a | +b}` started identical agents in 14 prompt shapes, with
  the spawn stubbed, and the planned count matched each time.
- Every row of the epic's rule table gives the planned result.
- Follow-ups are filed, and the epic's landing note lists them. Do not file them again.

This plan covers what is left: four fixes in sase, two in sase-core, the missing tests,
and the docs. It then closes the epic.

`decisions:rust-core-required` governs where tag rules live, and
`decisions:project-labels-never-keys` governs labels. The epic's own decisions are
final: `model_tags = add_key`, `accept_key = alt_f`, `mixed_refs = no`,
`launch_limit = no`. Do not edit any memory note.

Before you start, read `macros.md` and `lint_and_test.md` with `/sase_memory_read`, and
open `sase-core` with `/sase_repo`.

## Part 1: sase

### 1. Stop killing running agents over a `+word`

`preprocess_prompt_macros()` in `src/sase/axe/run_agent_runner_setup_prompt.py` now
calls `validate_project_tags_for_launch(prompt)` after macros expand. That check is for
text a person typed. On expanded text it stops an agent that has already started:

| A macro expands to                 | Result today                            |
| ---------------------------------- | --------------------------------------- |
| A diff with a line `+import os`    | `Unknown project tag +import`           |
| Prose such as `like +bob-cli does` | `Only one workspace target is allowed…` |

Remove that call. In the runner, keep only the narrow check from step 2. Text that
merely mentions a tag goes to the agent unchanged, as it did before the epic.

### 2. Refuse project tags that come from an inline macro, before launch

The docs say launch stops when an inline macro expands to side-by-side tags. In practice
it does not. The default `#git:home` is put in front of the prompt first, so the tags
are no longer at the prompt start and `find_project_tag_clusters()` finds nothing. The
agents in the error rows below do start, and only the runner check from step 1 stops
them. With that check gone they would run in the wrong project, so do both steps
together.

| Prompt, with the macro's body                 | Today                                   | Wanted       |
| --------------------------------------------- | --------------------------------------- | ------------ |
| `#m`, body `+bob-cli +home do x`              | One agent starts in home                | Launch error |
| `+sase #m`, same body                         | One agent starts in sase                | Launch error |
| `+sase #m`, body `+home do x`                 | One agent starts in sase                | Launch error |
| `+sase #m`, body `%{+bob-cli \| +home} do x`  | Two agents start, each with two targets | Launch error |
| `#m`, body `+home do x`                       | One agent starts in home                | Launch error |
| `+sase #m`, body mentions `+bob-cli` in prose | Starts, then dies in the runner         | Runs         |
| `+sase #m`, body holds a diff                 | Starts, then dies in the runner         | Runs         |

Extend `reject_project_tag_clusters_after_macro_expansion()` in
`src/sase/project_tags/clusters.py`. Keep the lexical cluster check, which needs no
catalog. Then ask the core `project_tag_errors` binding about the expanded text, and
raise only for these codes:

- `workspace_ref_beside_tag`
- `target_inside_and_outside_group`
- `adjacent_tags_in_branch`

The binding already returns those codes for the error rows above, and
`extra_workspace_target` for the prose and diff rows. Ignore `extra_workspace_target`
and the other codes. If the catalog cannot load, skip the binding check.

Write a message for this case that names the tag and tells the user to put it at the
start of the submitted prompt. Do not pass on the core message: it would mention a
`#git:home` the user never typed.

`launch_alt_branch_if_applicable()`, `plan_segment_fanout()`,
`expand_prompt_for_typed_launch()`, and the runner already call this function, so the
submit chooser and the approval preview show the same error.

### 3. Say clearly that a session continues one agent

- `%id(f1, session=foo) +bob-cli +sase do x` shows "2 agents" in the chooser. The launch
  then fails with `Invalid %i session suffix 'f1.bob_cli'`. Raise a `DirectiveError`
  while planning: a session continues one agent, and this prompt would start N. Every
  fan-out with `session=` fails today in the same unclear way, so check it where child
  names are written, in `src/sase/macro/_directive_alt_naming.py`. Cover both
  `apply_fanout_naming_with_metadata()` and `append_explicit_name_suffix()`, which
  `%repeat` and swarms use.
- `sase pipe` accepts a prompt that starts with side-by-side tags, although its
  successor is one agent. Refuse it in `_handle_pipe_after_guard()` in
  `src/sase/main/pipe_handler.py`, before anything is staged, with wording like the
  existing message in `src/sase/turns/followup_launch.py`.

### 4. Handle project groups with names or without spaces

The docs describe `%{old=+bob-cli | new=+sase}`, and people will type
`%{+bob-cli|+sase}`. In both, `_prompt_segment_has_vcs_workflow_ref()` in
`src/sase/macro/_parsing_vcs_tags.py` misses the targets. Each agent's prompt then holds
`#git:home` as well as its project, and the chooser and approval preview label it
`+home`.

- Count a target in any alternation branch as a target, reading the branch without its
  `name=` prefix and surrounding spaces. `AltGroup` in `src/sase/macro/alt_inspect.py`
  is the place to expose that value.
- A branch that names no project must still run in home, as in `%{+bob-cli | nothing}`.
- `validate_project_tags_with_catalog()` must also catch a typo in a named branch, such
  as `%{old=+ssae | new=+sase}`.
- `_Locator` in `src/sase/agent/launch_slots.py` must label a slot whose prompt still
  holds a plain `+tag` with that project. Today it has no label. This also affects a
  swarm body segment such as `+bob-cli B`. A slot with no target is labeled `+home`.
- Both spellings must give the same prompts and projects as `%{+bob-cli | +sase}`. Named
  branches keep their own agent names.

### 5. Test every launch path

The epic's plan asked for these tests, and they are missing:

- In `tests/test_launch_slots.py`, add side-by-side rows to
  `test_count_is_the_number_of_agents_launched`.
- Add a test that `+bob-cli +sase` and `%{+bob-cli | +sase}` launch the same prompts in
  the same order: alone, and with `%auto`, two models, `%r:3`, `%id:audit`,
  `%id:audit %r:2`, `%wait:foo`, `%id(a, clan=foo)`, `#pr:foo`, `%{a | b}`, a swarm, and
  a second `---` segment. Swarm names hold a timestamp, so normalize it first.
- Run each error row of the epic's rule table through `sase run`'s `launch_query`, the
  composer check in `_launch_prompt_inputs.py`, the approval preview, and typed
  expansion. Nothing may start, and the message must name the problem.
- A cancelled `+sase do x` replayed with `-P "+bob-cli"` starts one agent, in bob-cli.
- Cover every case in steps 1 to 4. For step 1, call `preprocess_prompt_macros()` with a
  macro that holds a diff and one that holds prose.

A bare `%w` after another segment waits a minute for the first agent's name in the
stubbed launcher. Use a named wait, or patch that delay.

### 6. Docs

- `reference-syntax.md` and `multi-agent-prompts.md`: an inline macro cannot pick the
  project, whether it holds one tag or several. Text that only mentions a tag is fine.
- `directive-launch.md`: a cluster cannot be used with `%id(..., session=...)` or
  `sase pipe`.

## Part 2: sase-core

Both changes are in `crates/sase_core/src/project_tag/`, with tests in its `tests.rs`.
Neither adds a binding, an error code, or a wire field.

1. **Two groups that both pick a project** (`check.rs`). `%{+a | +b} %{+c | +d} do x`
   passes today, and each agent gets two projects. Report
   `target_inside_and_outside_group` when two sibling groups in one unit both hold a
   target and at least one target is a `+tag`. The message names both groups. Groups
   that share a branch name vary together, so `%{x=+a | y=fast} %{x=slow | y=+b}` gives
   each agent one project and must still pass.
2. **Add key on a PR row with no project yet** (`add.rs`). The epic's plan says Add with
   no target does the same as Replace. Today it refuses, and says the row "can replace
   the current project" when there is none. When the segment has no target, hand the row
   to `apply_project_tag_selection`. When it has one, keep the refusal.

Do not move `sase-core-revision.txt` in this work: the pin needs the pushed sase-core
commit, and the scheduled ratchet moves it. sase CI builds the old core until then, so
no sase test may depend on Part 2. Test it in sase-core, then confirm both cases by hand
from sase against a local build of the new core.

## Verify

- `sase tool run check` passes in sase and in sase-core.
- Expected failures, all already filed: the flake `sase-1v2`, screenshot drift
  `sase-1ye`, the monitor snapshot `sase-1yf`, and the CI failures `sase-1xs`,
  `sase-1xt`, and `sase-1yg`.
- This work changes no TUI layout. If a chooser or border snapshot changes, inspect it
  with a targeted `just fix-tui-screenshots`.
- Plan these with `plan_launch_slots()`, which starts nothing, and check the counts and
  labels: `+bob-cli +sase do x`, `%{old=+bob-cli | new=+sase} do x`,
  `%{+bob-cli|+sase} do x`, and `+bob-cli +sase #research_swarm: foo`.

## Close the epic

Do this in the same turn as the final code. Do not wait for the commit, the push, or CI.

1. Run `sase bead read sase-1xx -r "Final check before closing"`. Confirm every phase is
   closed and no new note needs an answer.
2. Run `sase bead epic-symbols sase-1xx`. It was empty at review time. If it lists an
   entry, wire up, privatize, or delete the symbol. Re-key an entry only to a bead that
   is still open and still needs it.
3. Close it with
   `sase bead close sase-1xx --note "<what you verified, plus the landing review note>"`.
   If the close is refused, fix the cause. Never use `--force` to get past it.
4. Run `just symvision` and confirm it is clean.
5. Set `status: done` in the frontmatter of the epic's plan file,
   `plan:202612/multi_project_tags.md`, at the path `sase bead read` prints.

The epic has no parent bead, so nothing else needs closing.
