---
tier: tale
title: Show the task bead as a card in the research swarm's clan summary
goal:
  A swarm launched for a task bead shows that bead's request, notes, attachments and
  page link in its clan panel, instead of an ID and a title.
size: medium
decisions:
  description:
    ask: Should the card also print a Description that only holds agent rules?
    choices:
      line: One dim line gives its length; the text stays on the bead page
      full: Printed under the request; adds about 20 to 45 lines to every Bob card
    default: line
    why: a Bob task's Description is delivery rules for the agent, not the request
    answer: line
proposed_by: bbugyi200.athena.sase-246--review
proposed_with: codex/gpt-6.3-astra
bead: sase-246
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-23 15:47:07
status: wip
---

- **BEAD:**
  [sase-246](https://github.com/sase-org/sase--beads/blob/main/pages/sase-246/README.md)

# Show the task bead as a card in the research swarm's clan summary

## Problem

When a Bob task launches `#research_swarm`, the clan panel says only this:

```text
RESEARCH TASK dev-1t
Give agent card gates (in Obsidian) excellent support for viewing plan files …
```

The macro writes the first line as `%clan(..., summary=…)`. SASE's swarm compiler then
adds the bead title (`_append_bead_title_to_clan_summary` in
`src/sase/bead/work_sase_swarm.py`). The rest of the bead never reaches the panel: the
request, its notes, the attachments, the framing prompt and the link.

Epics already do better. Their clan summary comes from a script,
`sase_clan_summary_epic`, that reads the plan or bead at launch. A single agent on a Bob
task also does better: its BEAD lane draws the request behind a colored rail. This plan
gives task swarms the epic's mechanism and the BEAD lane's look.

## The card

This layout was prototyped against the real bead `dev-1t`:

```text
◆ RESEARCH TASK dev-1t
Give agent card gates (in Obsidian) excellent support for viewing plan files
in Obsidian somehow.

 large   ◈ bob   ⧖ 2026-12-23

BOB TASK
│ Task: sase_bob.md#^plans-in-obsidian · in sase_bob ‹ dev ‹ root
│ Created: 2026-12-23
│
│ Notes:
│ - It would be great if we could render and view the plan file right there
│   in Obsidian, but I'd be willing to settle for a link to the appropriate
│   plan file (e.g. in that project's plans sidecar repo).
│ - image-1.png

NOTES · 1
#1 2026-12-23
   Attachments mirrored from the Bob task.
   🌐 image-1.png · 2880×1740 · 343.619 KiB

      Swarm: #research_swarm(lead_model=@xxlarge, gemini=true, plan=true)::
             Can you do some research with the goal of helping me decide …
Description: 21 lines of agent instructions, on the bead page
       Page: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1t/README.md
```

Rules, top to bottom:

- **Banner.** Task glyph, the clan tribe in capitals, `TASK`, then the bead ID. With no
  tribe it reads `◆ TASK <id>`. Keep the banner on its own line for the tribe panel's
  `CLAN SUMMARIES` index.
- **Title.** Bold and wrapped, with a blank line before the chips. Keep the full title
  on the card unless it would break the byte limit. The tribe index has its own
  120-character headline limit.
- **Chips.** Size, task type, `+N` when there are reports, and the created date. Leave
  out absent values. Leave out status, assignee and model: the summary is saved text,
  and those either change later or say nothing about a swarm.
- **Request.** One railed block per promoted task-type section, in the type's own order
  and accent color, so a redo's Feedback appears too. Drop an exact first-line repeat of
  the title only if content follows it, as the lane does. Without sections, show the
  Description here once, subject to the request limit.
- **Notes.** The newest three, in stored order, up to six lines each, then
  `+N earlier notes`. Keep the original note numbers. Name an author only when it is not
  the bead's owner. Attachments show the audience badge, name, dimensions when known and
  size. Never print local paths or hashes.
- **+1 evidence.** The newest three reports, up to four lines each.
- **Footer.** Right-aligned dim labels: `Swarm` (the bead's `sase_block`, up to eight
  lines), `Description`, then `Page`.

> [!decision] description = line When a section already holds the request, summarize a
> nonempty Description in the single footer line shown above.

> [!decision] description = full When a section already holds the request, print a
> nonempty Description under a `DESCRIPTION` heading after the +1 evidence, up to 60
> lines, and drop the footer line.

Text wraps at 76 cells including rails and labels. Keep the page URL whole. If there is
no hosted URL, omit `Page` and refer to the bead in omission messages. Use
`bead_date_label` for absolute dates. The epic's `bead_created_chip` shows a relative
age that would go stale here (see `src/sase/bead_time_presentation.py`).

## Design choices

- **A launch script, not text in the prompt.** The compiler will write
  `summary_script=[[sase_clan_summary_task <bead-id>]]`. Bead text then never enters a
  live directive, so `]]`, `#plan` or `%auto` in a Bob note cannot alter the launch. The
  script runs again once the owner's workspace is ready and reads the bead available
  there. This is a launch snapshot, with no guarantee of a remote refresh.
- **The bead ID is an argument.** A later generation can rerun the remembered script
  without the original owner's `SASE_BEAD_ID`. The explicit ID wins even when another
  bead is in the environment.
- **Scope.** The compiler covers any `task_dispatch` macro launched from a Bob task's
  `sase_block`. A macro that sets its own `summary_script=` keeps it. Direct macro
  launches and single workers stay unchanged. `sase-research-artifacts` and `sase-bob`
  need no change.
- **Not a live TUI section.** The saved summary also feeds the tribe panel, the clan
  record and later generations. Presentation stays in Python, so `sase-core` is
  unchanged (`decisions:rust-core-required`).

## Steps

### 1. Share the BEAD lane's section rendering

Create `src/sase/bead/section_presentation.py` and move these into it:

- `BeadSectionSummary` and `normalize_bead_notes` from
  `src/sase/ace/tui/models/_agent_associated_plan_types.py`
- `resolve_bead_sections` and its helpers from the adjacent
  `_agent_associated_plan_sections.py`
- the tinting, wrapping and rail code from
  `src/sase/ace/tui/widgets/prompt_panel/_agent_bead_section_value.py`

The TUI modules import from it and keep their current public names. Preserve the Bob
integration's imports of `_agent_bead_section`, `_BeadDetail` and
`_plan_free_bead_summary`. The lane's 12-line digest and fold hint stay in the TUI, and
plugin lookup stays in the enrichment worker. The new module must not import `sase.ace`
directly. The `agents_bead_sections_*` goldens stay identical.

### 2. Add the card script

Create `src/sase/scripts/sase_clan_summary_task.py` and register
`sase_clan_summary_task` in `pyproject.toml` beside the other two. Support `python -m`
like the plan script so the checkout can be exercised before installation.

- Take the bead ID from the first argument, else `SASE_BEAD_ID`. Take the banner's tribe
  from `SASE_CLAN_TRIBE`.
- Use `get_read_view()` and `project.show`, require `IssueType.TASK` and use the
  returned ID for display and links. As in `_load_epic_with_refresh`, refresh once and
  reopen the view only for a missing bead and only when `bead_refresh_mode()` permits
  it. This display lookup must never count as the worker's audited bead read
  (`decisions:live-bead-not-snapshot`).
- Build lines with the helpers in `src/sase/scripts/_rich_summary.py` and the existing
  size and task-type chips. Apply colors as spans to keep styles local. Resolve the URL
  best-effort with `resolve_bead_page_url_from_cwd`. Since `bead_page_url_text` only
  colors the text, give the complete URL a Rich link span.
- Treat quoted text and the stored `sase_block` as literal Rich `Text`. Preserve
  indentation and fences. Account for `Text.markup` doubling a trailing backslash on an
  unstyled run.
- Read structured notes and +1 reports. Use the display-name and badge conventions in
  `bead/attachment_presentation.py` (missing visibility means private). Replace
  `@attachment:` tokens in prose with readable names. Use stored metadata only, with no
  fetch, view-path lookup or CLI descriptor containing a digest.
- For an uninstalled type, follow the Description with the raw fields from
  `render_task_type_display_block`. Keep this request visible even with a long
  Description, and avoid repeating `sase_block` in the footer when already shown.
- Cap each request block at 60 wrapped lines and count omitted lines. Budget the
  serialized UTF-8 markup, including separators and omission notices, under 30 KiB. Drop
  optional blocks in order from secondary Description through Swarm, +1 evidence and
  notes. If the remainder alone is too large, shorten request blocks at complete lines,
  then the unbounded title if needed. Reserve space for the banner, chips, title and
  request excerpts, omission notice and available page link. Never slice serialized
  markup. The runner truncates at 32 KiB and can split a Rich tag.

### 3. Preserve the last good summary on a failed read

A bare fallback printed with exit 0 counts as a success. The runner will save it over an
earlier card. Looking at the current generation's record alone misses two cases. Record
writes are best-effort, and `apply_clan_launch_defaults` runs a remembered script
**before** saving the new generation's inherited text.

- In `src/sase/axe/clan_summary_script.py`, pass a boolean hint to the subprocess, e.g.
  `SASE_CLAN_HAS_SUMMARY=1`. Clear any ambient value on every invocation. Set it only
  when the caller has nonblank text to keep. Use preserved or current metadata at
  extraction (`run_agent_directives_summary.py`), `bootstrap.agent_meta` at refresh
  (`run_agent_runner_launch.py`), and the eligible `remembered_summary` when inheriting
  (`run_agent_directive_clans.py`). Never pass the summary text itself.
- Share the fallback check beside `_rich_summary.py`. On failure, log to stderr. If the
  hint is set or `load_clan_record(SASE_CLAN_NAME)` has a nonblank
  `generations[SASE_CLAN_GENERATION].summary.value`, print nothing and exit 1. Otherwise
  print the task banner and available page link and exit 0. An unreadable record
  supplies no evidence either way. An unrelated generation must not suppress a first
  fallback.
- Use the same check for the bare identity fallbacks in `sase_clan_summary_epic` and
  `sase_clan_summary_plan`. Keep their existing first-run fallback text, valid alternate
  sources and successful refreshes. Leave custom scripts' exit and output rules alone.

### 4. Point task swarms at the script

- Add `TASK_CLAN_SUMMARY_SCRIPT = "sase_clan_summary_task"` to
  `src/sase/bead/work_types.py`.
- In `src/sase/macro/_directive_edit_identity.py`, replace `set_prompt_clan_summary`
  with `set_prompt_clan_summary_script`. It swaps an authored `summary=` for
  `summary_script=`, or adds it when the clan has no summary. Handle `%clan` and `%c` in
  parenthesized and colon forms. Consume the entire `::` summary using the existing
  shorthand parser, preserving the next directive or macro. Leaving `::` after
  `summary_script=` makes the launch invalid. Preserve the tribe, ignored regions and
  any existing `summary_script=` verbatim. Keep invalid combinations invalid.
- In `work_sase_swarm.py`, replace `_append_bead_title_to_clan_summary` with a step that
  updates only the declaring segment, shell-quoting the bead ID. Keep the fenced task
  brief and ownership validation intact.
- Update the imports and exports in `macro/directive_edit.py` and remove
  `safe_clan_summary_text` from both `bead/work_types.py` and `bead/work.py`.

In `_agent_tribe_clan_summaries.py`, keep the new card's bold title paragraph intact
when building the headline. The generic parser skips `URGENT` as a label and reads the
chips instead, and treats `Fix: …` as a field. Limit this handling to the new task
banner and title shape. Retain normal kicker handling, whitespace collapsing and
headline truncation for the index.

### 5. Update the docs

Read the `docs_writing.md` memory first. Then update:

- `docs/reference/agents/agent-clans.md`, "Launch-time clan summaries": the new script,
  what the card shows and when the built-in scripts suppress a bare fallback
- `docs/reference/work-units/bead-work.md`, "Swarm from a block": task swarms get the
  card
- `docs/reference/macros/fields.md`, "Task Dispatch Field": SASE replaces a literal
  `summary=` or `::` on the swarm's clan, and a macro keeps its own by setting
  `summary_script=`

## Tests

- **Shared renderer.** Retarget the broken-plugin monkeypatch in
  `tests/ace/tui/models/test_agent_bead_sections.py` to the new lookup site. Run the
  existing model and BEAD widget tests.
- **Script.** Add tests beside `tests/test_bead/test_clan_summary_epic_bead_script.py`
  using `tests/ace/tui/_bead_section_fixtures.py` for the Bob type.
  - Cover a Bob task, a redo with Feedback, a task without sections and an uninstalled
    type. Check the Description appears at most once.
  - Test argv with absent or conflicting `SASE_BEAD_ID`, environment-only selection, a
    missing bead found after refresh, refresh off and a non-task ID.
  - Check the limits on notes, attachments and +1 reports. Verify note numbers and
    public and private badges, with no local paths or hashes.
  - Exceed the budget with multibyte titles and requests alone. Check final byte size,
    valid markup, an intact link span and the case without a page URL.
  - Round-trip hostile text (`[bold]`, `[[x]]`, `]])`, `[@file:x]`, trailing
    backslashes) unchanged through `clan_summary_markup_text`.
  - Importing the script in a fresh interpreter loads neither `sase.ace.tui` nor
    Textual. Importing `sase.bead.model` already loads non-TUI parts of `sase.ace`.
- **Fallback.** Cover first failure (fallback, exit 0) and same-generation saved text
  (empty stdout, exit 1) in all three scripts. A failed refresh must preserve a good
  card in member metadata even when the record is unreadable. A successful refresh must
  upgrade a first fallback in both metadata and the record. Check that failed inherited
  runs retain remembered text and an ambient hint cannot suppress the first fallback.
  Use `test_run_agent_runner_clan_summary_refresh.py` and
  `test_agent_clan_launch_defaults.py`.
- **Compiler.** Update `tests/test_directive_edit.py` and
  `tests/test_bead/test_work_sase_swarm.py`. Replace the old literal assertion in
  `tests/test_bead/test_work_sase_swarm_real_plugin.py` even if it skips locally.
  Reparse the result. Only the owner (lead or planner) gets the script and bead ID. Test
  absent, literal, multiline `::` and custom script summaries. Keep hostile titles such
  as `]])` or `#plan` out of the directive.
- **Tribe digest.** Feed generated markup to `test_agent_tribe_clan_summaries.py`. For
  `research.dev-1t` expect `RESEARCH TASK dev-1t` and the joined title without chips.
  The kicker drops a trailing ID equal to the clan name. Cover all-caps, `Fix: …` and
  over-120-character titles.
- **Visual.** Add one clan panel golden for a Bob research task to
  `test_ace_png_snapshots_agents_clan_panel.py`. Render the fixture through the new
  formatter with the Bob type installed, time and zone pinned and a fixed page URL.

## Verification

1. Run the targeted nonvisual tests above, then `sase tool run check`
   (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
2. Run `just fix-tui-screenshots -- <new-test-selector>` and inspect the report and
   image. Check the new case and the existing BEAD section goldens with
   `just fix-tui-screenshots --check -- <selectors>` twice, once with `TZ=UTC`. Require
   stable captures and no existing golden changes.
3. Verify the registered entry point in a refreshed local environment. For the real Bob
   comparison, run the checkout's module with a Bob-enabled interpreter, e.g.
   `PYTHONPATH=src SASE_CLAN_TRIBE=research python -m sase.scripts.sase_clan_summary_task <id>`
   from the project containing the bead, pointing `PYTHONPATH` at this checkout's
   absolute `src` path if needed. Compare the rendered result with the example above.
   The development venv may lack Bob and the installed CLI may predate the new script.

## Delivery

The approved coder records `sase bead return sase-246` with the outcome, a short
summary, verification instructions and available evidence (or `-n` explaining its
absence) before submitting a closing declaration. The host creates the commit afterward
(`decisions:host-owned-completion`), so its SHA cannot be required up front. Bryan can
launch a Bob task with `#research_swarm` and select its clan row. Swarms launched before
the update keep their old summary.
