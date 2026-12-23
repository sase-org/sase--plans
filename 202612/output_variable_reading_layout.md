---
tier: tale
title: Give sase variable values a readable layout in the TUI
goal:
  Long text in OUTPUT VARIABLES reads comfortably in a normal Agents-tab panel, so
  nobody has to zoom the panel to follow it.
size: medium
proposed_by: bbugyi200.athena.sase-242--review
proposed_with: codex/gpt-6.3-astra
bead: sase-242
create_time: 2026-12-23 14:43:19
status: wip
---

- **BEAD:**
  [sase-242](https://github.com/sase-org/sase--beads/blob/main/pages/sase-242/README.md)

# Plan: Give sase variable values a readable layout in the TUI

This plan is for task bead `sase-242`.

## The problem

The bead's screenshot shows an 11-item `grill_notes` list in the OUTPUT VARIABLES
section. Three things make it hard to read.

1. A wrapped line falls back to column 0, so you cannot see where one item ends and the
   next begins.
2. Text runs the full panel width (about 155 cells). The PLAN and BEAD lanes below it
   stop at 80.
3. Every string is the same green, whether it is a sentence, a path or a status word.

The formatter also shows single-line text that starts with a backtick, quote or dash as
an escaped JSON string.

## Should this happen when the variable is set?

The bead asks this. **No: lay the text out when it is drawn, and never change the stored
value.**

- **The stored value is data.** Later agents read it through `%wait` and Jinja,
  `sase var get summary --format raw` prints the original summary, and the commit
  finalizer parses `NO_COMMIT_REASON`. Reflowed text would change what they all receive.
- **Line breaks depend on the panel width**, which changes with splits, zoom and
  terminal size. Breaks chosen in advance would be wrong most of the time.
- **It is already cheap.** I timed a prototype on all 973 distinct variable values from
  the last eight weeks on this machine (build plus render, 110 cells wide):

  | Values                                      | Today   | New layout |
  | ------------------------------------------- | ------- | ---------- |
  | Typical (p50)                               | 0.28 ms | 0.36 ms    |
  | p95                                         | 1.05 ms | 1.13 ms    |
  | Largest real value (about 8 KB)             | 4.9 ms  | 5.4 ms     |
  | Made-up worst case (600 items, about 60 KB) | 29 ms   | 69 ms      |

- **The panel caches whole documents.** In `_section_navigation.py`, the height cache
  uses the document's content and width. The row cache also checks height and style. A
  refresh can reuse an unchanged document. If another section changes, the variables may
  wrap again.

Drawing it live also means variables set before this change look better right away.

## What it will look like

```text
OUTPUT VARIABLES
NO_COMMIT_REASON:
  non_repository_work: the bead was a question; its answer was written to the
  Bob task with sase bob answer and no repository files needed to change
artifacts · 1 item
  • kind: markdown
    label: research:202612/athena_root_disk_failure_forecast.md
    ref: file:explicit:c0f7db2a9551672a4b0f9160
grill_notes · 3 items
  • Corrected the evidence to describe the installed Bob dry runs and editor
    checks, since no build, test or committed capture verified the checkout.
  • Marked the change as breaking because an already successful `--clip` tag
    command would write clipboard content and change `JSON` kind.
  • Clarified no-op edits.
status: ok
```

### Layout rules

1. **Prose and literals are different.** A string is _prose_ when it has whitespace
   between non-space characters. Any other string is a _literal_: a path, ref, SHA, id
   or status word. Decide this from the raw value, before any hint labels are added.
2. **Prose stops at 80 cells**, counting indentation and the role column. Use
   `PROMPT_PANEL_LINE_CELL_LIMIT`, which matches the PLAN and BEAD lanes. Literals may
   use the whole panel width and fold only when they must, by cell count rather than at
   spaces.
3. **One placement rule.** A value sits beside its key when it fits on that row.
   Otherwise it starts on the next row, two cells deeper than the key. List text
   continues under its own first character.
4. **Multi-line strings** always go beneath their key, without the `|` marker. Each
   authored line wraps on its own and blank lines stay. List markers inside the text get
   a hanging indent, and fenced code is treated as literal.
5. **Containers.** A non-empty list shows `key · N items`; a map shows `key:`. A list
   directly inside a list shows `• N items`. Children sit two cells past their parent's
   text. Empty values stay inline as `[]` and `{}`.
6. **Quotes.** Literals keep today's quoting, so the string `"true"` still differs from
   the boolean. Prose is shown exactly as written, never JSON-escaped.
7. **Narrow panels** give up optional indentation first. Reserve 24 cells for text
   whenever the role label and bullet allow. Keep those markers at smaller widths. No
   row is wider than the panel and no character is cropped, even in very long keys.
8. **Unchanged:** sorted keys, the role column for multi-agent sessions, fold levels,
   section headings, and the one-line previews at the middle fold level.

### Colors

| Element                 | Style                                                  |
| ----------------------- | ------------------------------------------------------ |
| Variable name           | `bold #87D7FF` (as today)                              |
| Nested key              | `#87D7FF`, not bold, so variable names stand out       |
| Prose                   | `COLOR_REASON` (`#D7D7AF`), as in the PLAN lane's text |
| Literal string          | `#5FD75F` (as today)                                   |
| Number, boolean, null   | as today                                               |
| Inline `` `code` ``     | `#87D7D7`, with the backticks kept but dimmed          |
| Bullet `•`              | `#5FAFD7`                                              |
| Item counts, `[]`, `{}` | `dim`                                                  |

I rendered these rules at 110 and 52 cells with real values and they read well at both.
Do not add blank rows between list items: the bullet and hanging indent already separate
them, and the card stays short.

## Implementation

All paths are under `src/sase/ace/tui/widgets/prompt_panel/` unless noted. This is
presentation only, so it stays in this repo and does not touch `sase-core`
(`decisions:rust-core-required` covers shared backend behavior). It needs no feature
flag, keymap, config field or help-popup change.

1. **Share the wrapping helper.** Move the list-marker regex, fence detection, tab
   expansion and `_wrap_line` from `_agent_bead_section_value.py` into a new
   `_hanging_text.py`, and have the BEAD lane import them. Keep BEAD output and tests
   unchanged. Use the shared wrapper for variable prose. For literal code, fold by cell
   count because Rich's `Text.wrap` still breaks at spaces with `overflow="fold"`.

2. **Add the renderable** in a new `_output_variable_layout.py`. A `VariableBlock` holds
   one variable's rows, built once from the raw value, and exposes:
   - `logical_text`: the styled, unwrapped text. It keeps the header's `plain` and
     `spans` complete, and `renderable_content_digest` hashes it for the layout cache.
   - `__rich_console__`: rows laid out for `options.max_width`.

   It accepts an optional variable name, a role label or fixed indent for the left
   gutter, and an optional `annotate` callback for file hints. Get inline code ranges
   from `sase.macro._inline_code.inline_code_spans`. Get literal and scalar text from
   `format_var_value_lines` in `src/sase/core/output_variable_display.py`, and make that
   module's `_format_key` public as `format_var_key`.

3. **Place blocks in the document.** `AgentHeaderRenderable` already swaps text ranges
   for responsive sections; add `VariableBlock` to its section type. Add one helper that
   appends a block's `logical_text` and records its `(start, end, block)`, and use it
   everywhere below.
   - `strip_leading_document_chrome` removes leading characters, so recorded ranges must
     shift by the count it returns. The clan builder currently discards that count.
   - `finish_header_text` must merge these ranges with its existing sections in start
     order.
   - In `AgentHeaderRenderable.__rich_console__`, split the text once with `Text.divide`
     at all start and end offsets. Slicing the whole styled header for each variable
     repeatedly scans all its spans, even between adjacent blocks. Set each prefix's
     `end` to `""` and restore the header's `end` on the suffix. Each block supplies
     exactly one newline per row.
   - The clan and tribe builders return a bare `Text` when the identity is not detached.
     When they hold blocks, return an `AgentHeaderRenderable`, and check each caller
     accepts it.

4. **Use it on every TUI surface that shows full values:**
   - `_agent_output_variables.py`: OUTPUT VARIABLES on turns and sessions.
   - `_agent_display_header.py` and `_workflow_render.py` both draw WORKFLOW VARIABLES.
     Use the same layout on agents and workflow parents, with the identity inline or
     detached. Keep the supplied strings, field order and display labels such as
     `Result #1`. Leave INPUTS and WORKFLOW STEPS alone.
   - `_agent_display_clan_sections_text.py` and `_agent_display_tribe_sections.py`: the
     full-value fold levels of both sections. Keep each member heading and pass the
     variable name into the block with a two-cell indent so the name appears once and
     lists get their count.

   Then delete `append_var_value_lines`, which has no callers left. Keep
   `var_value_style` for the one-line previews.

5. **Keep clan file hints working.** Annotate values and nested keys in display order
   when building the block, using the owning member's path resolver and shared budget.
   Top-level names stay unhinted. Measure the annotated text when wrapping. Measuring,
   painting and resizing must never allocate more hints. If a piece exceeds the budget,
   show it whole without hints and add `HINT_TRUNCATION_MESSAGE` once at the end of the
   variable. The usual truncation notice would wrongly say text was omitted.

6. **Docs.** The `docs/reference/tui/agents-main-deck.md` page is close to its
   6,000-word limit, so rewrite its OUTPUT VARIABLES sentence about "an indented
   YAML-shaped block" without growing the page. Put the layout rules in a short section
   of `docs/reference/agents/output-variables.md`. That page also says `--format pretty`
   matches the TUI, which will no longer be true; correct it.

## Not in this change

`sase var` CLI output, published agent pages and Telegram messages keep their current
format, and so does everything stored in `agent_meta.json`. The bead's goal is the TUI.

## Tests

- **Layout unit tests** (new file beside `test_agent_display_output_variables.py`), one
  per rule above, including: prose starting with a backtick, quote or dash; the strings
  `"true"`, `""` and `"42"`; nested lists and maps; multi-line text with numbered items
  and a fence; wide characters; and a tab.
- **Nothing lost.** At widths from 12 to 200, the rendered rows contain every
  non-whitespace character of the logical text, in order, and no row is wider than the
  panel. Include a 300-character key and a 500-character token.
- **Stored values untouched:** rendering does not change `agent.output_variables`.
- **Placement.** Check turns, sessions, workflow parents, clans and tribes with inline
  and detached identities. Surrounding text renders once and in order, with no extra
  blank rows between adjacent blocks. Include repeated workflow labels and two
  contributors using the same variable name.
- **Resize and refresh.** Render the same document wide, narrow, then wide again. Check
  that the section anchors match the rendered rows of the variable heading and the next
  heading at each width. The first and last renders should match. Rebuilding the same
  header must preserve both `renderable_cheap_token` and `renderable_content_digest`.
  Changing a nested value must change both.
- **Hints.** Keep the existing clan numbering tests. Check that repeated renders leave
  the hint map and counter unchanged and that an over-budget value remains complete.
- **Existing tests.** Update expectations for `|`, `-`, list headings, nested key styles
  and prose color. In the clan fold test, compare the rendered text and styles at
  FULLY_EXPANDED and EXHAUSTIVE. Separate `AgentHeaderRenderable` objects compare by
  identity.
- **PNG snapshots:** add one single-agent case holding long `grill_notes`-style items, a
  long `NO_COMMIT_REASON`, an `artifacts` list and a short status, captured at 120x40
  and at a wide size where the 80-cell limit shows. Refresh the existing goldens that
  change.

## Verification

1. `just install-venv` if needed, then `just fix`.
2. Run `just fix-tui-screenshots` for the agents, tribe panel, clan and session panel
   snapshots. Use `/sase_monitor` if it will run long. Check the report for skipped
   captures and inspect every changed image. Run targeted `--check` twice, once with
   `TZ=UTC`. Neither run should report an unstable capture.
3. `sase screenshot` of a real agent that has long variable text, compared with the
   screenshot on the bead.
4. Run `pytest -s -m slow tests/ace/tui/bench_tui_jk.py` before and after. Also time
   building and rendering a complete header with 11 long notes and one with 256 short
   variables. The navigation fixtures only use short summaries. Compare like widths and
   profile any clear slowdown before adding a cache.
5. `sase tool run check`. Do not run `just check-full`
   (`decisions:check-full-is-explicit`).

## Finishing the bead

Read `sase-242` again if SASE says it changed. Record the return first, because a close
without one is refused, then close the bead, then finish through `/sase_final`:

```bash
sase bead return sase-242 -o done -s '<one line>' -v '<how Bryan checks it>' -n '<reason>'
sase bead close sase-242 --note "<what you verified>"
```

Use `-e <commit SHA>` in place of `-n` if a landed commit exists by then.
