---
tier: tale
title: Restore research swarm clan summaries
goal:
  Research swarm clan summaries show the research prompt again, and bead-bound swarms
  show a meaningful summary.
size: medium
decisions:
  bead_title:
    ask:
      Should bead-bound research swarm launches also show the task bead's title in the
      lead's clan summary?
    choices:
      append:
        Host adds the bead title as a last summary line for bead-bound swarms; also
        changes sase
      id_only:
        Bead-bound summaries stay a bare `RESEARCH TASK <id>`; only the plugin changes
    default: append
    why:
      "`sase bead work` research summaries already show the task title; both paths would
      match"
    answer: append
proposed_by: bbugyi200.athena.1p6
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 10:26:25
status: wip
---

# Restore research swarm clan summaries

## Problem

A `#research_swarm` clan now shows a **RESEARCH SWARM** summary card with nothing under
it (Bob task `^fix-research-swarm-summaries`, screenshot of clan `research.9v`). The
card used to show the research prompt.

**Root cause (confirmed):** sase-research-artifacts commit `4108508`
(`feat(research-swarm): render bead-bound identities and delivery`, landed 2026-12-19
20:32 for phase `dev-z.1.1.8`) changed the lead's `%clan` directive in
`src/sase_research_artifacts/xprompts/research_swarm.md`:

```diff
-%clan(research.{@1}, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] {{ prompt }}]]) ...
+{%- if bead_id -%}
+%clan({{ clan }}, tribe=research, summary=[[[bold]RESEARCH TASK {{ bead_id }}:[/bold]]]) ...
+{%- else -%}
+%clan({{ clan }}, tribe=research, summary=[[[bold]RESEARCH SWARM[/bold]]]) ...
+{%- endif %}
```

The epic plan `plan:202612/task_block_dispatch.md` (section `swarm-template`) said to
"keep quoted task text out of the clan directive's summary argument". In the bead-bound
path the `prompt` input is the host's fenced, "quoted as data" task brief
(`sase/bead/work_sase_swarm.py::_build_swarm_task_brief`), so leaving it out of that
branch was correct. The implementer also took the prompt out of the **unbound** branch,
though, which is the ordinary `#research_swarm(...)` launch the user runs. Tests then
pinned the regression
(`tests/test_macro_loading.py::test_research_swarm_clan_resolves_from_lead_declaration`
and `::test_research_swarm_omitted_bead_id_keeps_placeholder_clan` assert that
`RESEARCH PROMPT:` and the prompt text are absent).

Nothing in sase itself changed. The TUI renders whatever `clan_summary` the template
produces (`src/sase/ace/tui/widgets/prompt_panel/_agent_clan_summary_text.py`,
`_agent_tribe_clan_summaries.py`). sase's `bead/work_research.py` (the `sase bead work`
path for Bob research tasks) still expects the old
`[bold]RESEARCH PROMPT:[/bold] <brief>]]` shape for its exact-match fast path, and falls
back to a balanced scan when that misses.

Both sase and the plugin are installed editable from their primary checkouts (`uv tool`
receipt), so the fix takes effect once those checkouts update. Do not reinstall or
release anything (`decisions:global-install-is-human-only`).

## Text-block safety (verified while planning)

Per the `macros.md` memory, a `[[...]]` argument closes at the first `]]` that is
followed (after optional whitespace) by `,`, `)`, `}`, `|`, or the end of the args.
Probing `sase.macro.directives.extract_prompt_directives` showed that a raw prompt
containing `weird ]]) text` silently truncates the summary to `weird`. `[[note]]`, a
stray `]]`, and fenced blocks all parse fine. The pre-regression template had this edge
case. Close it by using the convention sase already applies to host-written research
summaries (`bead/work_research.py::_safe_clan_summary_text`): replace `[[` with `[ [`
and `]]` with `] ]`. Keep newlines, because the multi-line prompt is what the TUI digest
shows as headline and lede. Do not Rich-escape: the TUI already escapes or falls back on
bad markup, and backslashes would interact with macro-argument decoding.

## Changes

### 1. sase-research-artifacts: restore the unbound summary

Open the repo with `/sase_repo`
(`sase repo open sase-research-artifacts -r "<reason>"`). Read its `AGENTS.md` and work
in the printed path.

In `src/sase_research_artifacts/xprompts/research_swarm.md`, change the unbound
(`{%- else -%}`) branch of the lead's `%clan` back to the pre-regression shape, with the
prompt made safe for the text block:

```jinja
%clan({{ clan }}, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] {{ prompt | replace("[[", "[ [") | replace("]]", "] ]") }}]]) %id:{{ clan }}.final %m:{{ lead_model }}
```

Keep the rest of the line (`%id:{{ clan }}.final`, from commit `889223f`) exactly as it
is now. The bead-bound branch never includes `prompt`, because that is the quoted task
brief. Its text depends on the decision below.

> [!decision] bead_title = append Change the bead-bound branch's summary to
> `[bold]RESEARCH TASK {{ bead_id }}[/bold]` (drop the trailing colon) and do step 2
> below, which adds the title as a second line on the host side.

> [!decision] bead_title = id_only Change the bead-bound branch's summary to
> `[bold]RESEARCH TASK {{ bead_id }}[/bold]` (drop the colon, which otherwise dangles
> with nothing after it) and skip step 2.

Update `tests/test_macro_loading.py`:

- Reverse the regression pins in
  `test_research_swarm_clan_resolves_from_lead_declaration` and
  `test_research_swarm_omitted_bead_id_keeps_placeholder_clan`. With no `bead_id`, the
  parsed lead `clan_summary` (through the existing `_plan_agent_payloads` /
  `plan_typed_launch_units` helper) contains `RESEARCH PROMPT:` and `some topic`, and
  does not contain `RESEARCH SWARM`.
- Add a regression test that renders the swarm with a multi-line prompt containing
  `]])`, `]],` and an Obsidian-style `[[note]]`. Assert that the parsed lead summary
  keeps every line of the prompt (the `]]`/`[[` runs are neutralized as described
  above). Also assert that no prompt text leaks past the directive, meaning that the
  `clan_summary`, `clan`, `identity` and `model` values all match what an ordinary
  prompt would produce. Run the probe through the same `plan_typed_launch_units` helper
  the other tests use.
- Update `test_research_swarm_dotted_bead_id_owns_members_and_lead` for the new
  bead-bound text (`RESEARCH TASK dev-7.2` with no colon). Keep asserting that the
  bead-bound summary has no prompt or brief text in it, which is the epic plan's "quoted
  task text stays out" rule.

### 2. sase: append the bead title for bead-bound swarms (only if `bead_title = append`)

The declared-swarm compiler is intentionally independent of the plugin's spelling (see
the comment on `_SWARM_CONTENT` in `tests/test_bead/test_work_sase_swarm.py`), so stay
generic. Do not write `RESEARCH TASK` text in the host. Instead, add the title to
whatever summary the template authored.

- Move `_safe_clan_summary_text` (in `src/sase/bead/work_research.py`) to a public
  helper that both `work_research.py` and `work_sase_swarm.py` import (for example
  `safe_clan_summary_text` in that module, or in a small shared bead module). Do not
  import a private name across modules, because Symvision flags that. Keep its behavior
  (collapse whitespace, neutralize `[[`/`]]`).
- Add a public `set_prompt_clan_summary(prompt: str, summary: str) -> str` next to
  `set_prompt_clan_tribe` in `src/sase/macro/_directive_edit_identity.py`, and export it
  from `src/sase/macro/directive_edit.py`. Build it like `set_prompt_clan_tribe`: use
  `protect_ignored_regions`, find the `%clan(...)` directive, and use `parse_arg_spans`
  to replace the `summary=` value span with `[[<summary>]]`. Raise `ValueError` for a
  colon-form `%clan:` or a `summary_script=` clan, so it never overrides a script. Reuse
  the existing arg grammar and add no new parser (`decisions:rust-core-required`: shared
  parsing stays where it already lives).
- In `src/sase/bead/work_sase_swarm.py::compile_sase_block_swarm`, after
  `_surviving_segments` and before `_prefix_segment`/`_validated_plan`, find the single
  segment that declares the clan (`prompt_declares_clan`). Read its current summary with
  `extract_prompt_directives(...)`. When that summary is a non-empty `summary=` text and
  not a `summary_script`, rewrite it to
  `f"{current}\n{safe_clan_summary_text(issue.title)}"`. Skip the rewrite when
  `issue.title` is blank, and treat any `ValueError` from the helper as "leave the
  summary unchanged". `_validated_plan` still re-parses every segment afterwards.
- Tests:
  - Unit tests for `set_prompt_clan_summary` covering replace, multi-line value,
    `summary_script=` refusal, colon form, and leaving prompt text and fenced/disabled
    regions untouched.
  - In `tests/test_bead/test_work_sase_swarm.py`, the fake `STUDY` swarm's lead
    `clan_summary` becomes `"[bold]STUDY <id>[/bold]\n<title>"`. Add a case whose title
    contains `]])` and newlines, and assert the summary stays parseable and on one title
    line.
  - In `tests/test_bead/test_work_sase_swarm_real_plugin.py`, assert that the real
    plugin's lead summary is `"[bold]RESEARCH TASK <id>[/bold]\n<title>"`. Also assert
    it has no fence, no "quoted as data" framing, and no description text.
- Also confirm that `tests/test_bead/test_cli_work_research_task.py` (the
  `sase bead work` research path, which rewrites the whole `%clan` itself) still passes
  against the restored unbound template.

The sase workspace venv imports the plugin from the linked checkout, so the real-plugin
host test sees the step 1 template edit.

## Verification

- In sase-research-artifacts, run `sase tool run check` (guarded recipe; see the repo
  `AGENTS.md`, `decisions:guarded-recipes`). The template change also ships in the
  wheel, so run `just test-wheel` too.
- In sase (only for `bead_title = append`), read `lint_and_test.md` with
  `/sase_memory_read`, then run `sase tool run check`. Do not run `check-full`
  (`decisions:check-full-is-explicit`).
- End-to-end check, no agent launch needed: render
  `#research_swarm(<multi-line prompt>)` with `sase macro show`/`expand_single_macro`
  and confirm that the lead's parsed `clan_summary` starts with
  `[bold]RESEARCH PROMPT:[/bold]` followed by the prompt.

## Out of scope

- TUI rendering code: it is correct and was not changed by the regression.
- Releasing or reinstalling either package.
- Memory notes: none mention the research summary text.
