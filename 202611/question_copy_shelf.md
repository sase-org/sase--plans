---
tier: tale
title: Copy shelf for copyable text in the questions gate
goal:
  Declared copy snippets in the TUI question modal are always visible in a themed Copy
  shelf with keyed pills, code wells, click and one-key copy, and clear copied state,
  while prose shows inline code and snippet chips.
size: medium
decisions:
  direct_keys:
    ask:
      Should bare 1–9 and 0 copy the matching snippet straight from the question form,
      without pressing y first?
    choices:
      direct:
        One keypress copies and flashes the card; pills read 1, 2, …; y-then-key still
        works
      chord:
        Keys stay y-then-key only; pills read y1, y2, … so the chord is printed on every
        card
    default: direct
    why:
      The pill shows exactly the key to press, and copying no longer flashes the y panel
      open
    answer: direct
proposed_by: bbugyi200.athena.1hz
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 11:33:03
status: wip
---

# Plan: Copy shelf for copyable text in the questions gate

## Goal

Redesign how copyable text looks and behaves in the TUI user-question modal (the
questions gate). Every snippet the agent declared should be easy to find, readable as
code, clearly keyed, one action away from the clipboard, and visibly marked once copied.
The result should look good on dark and light themes and at 80x24 through 160x50.

## What is wrong today

The evidence is the user's screenshot of the "Roost closed-lid test" question and the
current goldens
`question_pane_cues_{dark_120x40,light_80x24,multiline_dark_120x40}.png`:

1. **Snippets get hidden.** Declared snippets that are not in the prose go into a
   `── also copyable · y then key ──` block inside the prose scroll box, and that box is
   capped at `max-height: 40%`. In the Spotlight golden, 7 of 8 snippets sit below the
   fold, and only a scrollbar hints that they exist.
2. **Values look like prose.** A value comes straight after a bold label, with no code
   styling. Wrapped and multi-line values go back to column 0 (multiline golden:
   `gui/501/com.apple.Spotlight` and `sudo mdutil -E /` start at the box's left edge).
3. **Keys are inconsistent.** Only snippets missing from the prose get a key. Snippets
   in the prose get a thin teal underline that looks like a hyperlink and shows no key.
4. **Progress is in the wrong place.** The `k/N copied · y` subtitle is on the prose
   box's border, away from the snippets it counts.
5. **The block is cramped.** No blank line separates the prose from the block, and its
   short dim rule looks like stray text.
6. **Inline code is raw.** `` `roost on 5m` `` shows its literal backticks with no code
   styling.
7. **Small terminals break.** At 80x24, the prose box's `padding: 1 2` inside its 40%
   cap leaves zero content rows, so the light golden shows an empty box.
8. **Every copy goes through the panel.** Copying snippet 1 always opens the `y` panel
   first.

## Design

### Visual language

- **Teal means copyable.** Prose chips, key pills, and the shelf title use `#00D7AF`,
  the house copy accent already used for the `y` palette's keys (`copy_as_modal.py`).
- **Green means copied.** Theme `$success` / `$text-success` / `$success-muted` colors
  mark copied snippets.
- **One home for copyable things.** A new **Copy shelf** box sits between the question
  text and the answer options. It always lists every declared snippet, in declared
  order, keyed with the same keys the `y` panel uses.

### Right-pane layout (top to bottom)

1. Header `Question 1/1  (Roost closed-lid test)` (unchanged).
2. Prose box `#user-question-text-scroll`. It shows only the question text, with no
   border subtitle (progress moves to the shelf). Padding changes from `1 2` to `0 1`,
   and `min-height: 3` keeps at least one text row at 80x24. Keep `max-height: 40%`.
3. **Copy shelf** `#user-question-copy-shelf`, a new box that only appears when there is
   something to show: `height: auto; max-height: 35%; min-height: 3;`,
   `margin-bottom: 1`, `border: round $secondary`, and its own vertical scroll. When
   there are no snippets and no unavailable entries it is `display: none`, so plain
   questions look exactly as they do today apart from the prose padding.
4. Options list (unchanged, still `1fr`; add `min-height: 3`).

### Prose: inline chips, not underlines

`build_question_prose_text` returns a Textual `Content` instead of a Rich `Text`. Its
`plain` must still equal the question string exactly (no inserted characters), so
wrapping and mouse selection keep working. A probe confirmed that Textual 8.0.1
`Content` resolves theme variables and alpha backgrounds at render time, for example
`"$text-success on $success-muted"` and `"on #00D7AF 15%"`. Colors therefore follow
theme changes without a manual re-render.

- **Declared snippet that has not been copied:** `bold $text on #00D7AF 20%`.
- **Declared snippet that has been copied:** `$text-success on $success-muted`.
- **Inline code that is not a declared snippet** (single-backtick spans on one line):
  the code content gets `$text on $foreground 8%`, and the two backticks get
  `$text-disabled`. Unbalanced or empty backticks are left unstyled.
- **Fenced blocks:** dim the fence lines (the opening line through the end of the
  language tag, and the closing fence) with `$text-disabled`, and leave the block's
  content unstyled. Per-character backgrounds on multi-line blocks look ragged.
- **Precedence:** apply code styling first and declared chips last, so a chip wins
  inside backticks. Keep the existing "longest declared text first, never re-mark a
  covered range" rule.
- The backtick scan is a small presentation-only regex in `question_pane_cues.py`. Copy
  candidate detection stays in Rust (`detect_question_copy_candidates`) and is not
  reimplemented (`decisions:rust-core-required`).

These colors are the starting values. Adjust them only after looking at the dark and
light goldens, and record any change in the PR description.

### The Copy shelf

The border title is `Copy` in bold teal followed by a dim hint: `· press a key or click`
under `direct`, or `· y then key, or click` under `chord`. When the shelf is narrower
than 48 cells, drop the hint and show only `Copy`.

The border subtitle (right side) shows progress:

- `0/8 copied` and `3/8 copied`: dim.
- `✓ all copied`: `$success`.
- `· N unavailable`: a `$warning` tail added whenever malformed stored entries exist.

Each declared snippet is a **card**, a `Horizontal` row with four cells:

| Cell  | Width                                                            | Content                                                                                                                                                                                                                                                                                           |
| ----- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pill  | 3 (4 when any letter key or `chord` is in play)                  | Key in a half-block pill (`▐1▌`, the same caps `ToggleButton` uses for the options' checkboxes). Not copied: dark bold key on `#00D7AF`, caps in `#00D7AF`. Copied: `$text-success` on `$success-muted`.                                                                                          |
| Label | Longest label in the shelf, capped at 24, plus 1 cell of padding | Bold `$text` when not copied, `$text-muted` when copied. Blank when the item has no label. The whole column is hidden when no item has a label. Labels longer than 24 wrap inside the column.                                                                                                     |
| Value | `1fr`                                                            | A code well: `padding: 0 1`, verbatim text. Wraps, and folds long paths and URLs that have no spaces, with a hanging indent inside its own column. Wells alternate between `$foreground 5%` and `$foreground 9%` (zebra) so adjacent multi-line values stay distinct without spending blank rows. |
| Check | 2                                                                | `✓` in `$success` once copied, blank otherwise.                                                                                                                                                                                                                                                   |

Mock-ups at roughly the user's width (wide mode):

```text
╭─ Copy · press a key or click ─────────────────────────────────── 0/1 copied ─╮
│ ▐1▌ Mac Terminal status loop  while :; do clear; date; roost status; sleep 2; done │
╰──────────────────────────────────────────────────────────────────────────────╯

╭─ Copy · press a key or click ─────────────────────────────────── 3/8 copied ─╮
│ ▐1▌ .sase              /Users/bbugyi/.sase                                  ✓ │
│ ▐2▌ App Support/sase   /Users/bbugyi/Library/Application Support/sase       ✓ │
│ ▐3▌                    /Users/bbugyi/.cargo                                 ✓ │
│ ▐4▌                    /Users/bbugyi/.rustup                                  │
│ ▐5▌ bob-cli/target     /Users/bbugyi/projects/github/bobs-org/bob-cli/target  │
╰──────────────────────────────────────────────────────────────────────────────╯
```

**Stacked mode** applies when the shelf is too narrow for wide mode: the shelf's content
width is less than pill + label column + check + 28. The shelf gets a `-stacked` class,
and CSS switches each card body from horizontal to vertical. The label then sits beside
the pill and the value moves to the next rows, indented under the label. Unlabeled cards
put the value on the pill's row. Recompute the mode in `on_resize` and whenever the
items change.

```text
╭─ Copy ───────────────────── 0/1 copied ─╮
│ ▐1▌ Reset command                       │
│     launchctl kickstart -k              │
│     gui/501/com.apple.Spotlight         │
│     sudo mdutil -E /                    │
╰─────────────────────────────────────────╯
```

**Long values.** The card shows at most 8 logical lines and at most 640 characters, then
a dim final line inside the well, `⋯ +N more lines` (or `⋯ +N more chars`). Tabs are
expanded only for display. The clipboard always receives the exact, untruncated
`item.text`.

**Unavailable-only questions.** When a question has zero valid items but malformed
entries, the shelf shows one muted row,
`⚠ N snippet(s) unavailable — malformed copy metadata`, in `$warning`, with no pill.

**Card states:**

- `:hover` gives the card a `$boost` background, which signals that it can be clicked.
- `-copied` applies the copied styles above.
- `-flash` gives the card a `$success 25%` background for 0.8 s after a successful copy,
  whichever way the copy was made. Use a plain class toggle with `set_timer`; do not use
  CSS transitions, so snapshots stay deterministic. Guard the timer callback so it does
  nothing after the card or modal is gone.

### Interaction

> [!decision] direct_keys = direct Bare `1`–`9` and `0` copy declared snippets 1–10
> straight from the form. Pills for items 11–20 (letter keys) read `yb`, `yc`, …,
> because bare letters collide with modal keys (`d g n p q S j k y`). Pressing a digit
> with no snippet behind it does nothing: no toast and no beep. The shelf title hint
> reads `· press a key or click`.

> [!decision] direct_keys = chord No new bindings are added. Every pill reads `y1`,
> `y2`, …, `yb`, so the full chord is printed on each card, and the shelf title hint
> reads `· y then key, or click`.

- **Click.** Clicking anywhere on a card copies that snippet.
- **`y` panel.** Unchanged: the same keys, the same rows (snippets, FOUND IN TEXT,
  question), and the same checkmarks.
- **Guards.** These match today's `y` binding. Nothing copies while `_input_mode` is set
  (Other answer or global-note typing, where digits are typed into the field) or while
  the app's `%` copy mode is active.
- **Progress semantics.** Unchanged. A snippet is marked copied only when its delivery
  outcome is `VERIFIED` or `OSC52_ONLY`. Progress is per bundle and keyed by copied
  text. A copy that fails shows the existing failure UI and does not mark or flash
  anything.
- **Focus.** The shelf and its cards never take focus (`can_focus=False`). After a
  click-copy, focus returns to `#user-question-options`, so `Space`, `j`/`k`, and
  `Enter` keep working.

### Invariants

- `prose.plain == question["question"]`, always.
- Clipboard bytes always equal the declared `item.text`. Display truncation and tab
  expansion only affect what is shown.
- One key allocator: shelf pills, direct keys, and the `y` panel all derive from
  `SNIPPET_KEY_POOL[:len(items)]`.
- Rebuilding the shelf is idempotent. Cards carry no widget IDs (no `DuplicateIds` when
  `n`/`p` are pressed quickly). When the `(key, text, label)` signature has not changed,
  only the state classes are updated.
- Every refresh path stays a silent no-op on a dismissed modal (the existing
  `_refresh_question_pane_cues` contract).

## Implementation

Before editing, read the TUI, docs, and lint notes:
`sase memory read tui.md docs_writing.md lint_and_test.md -r "<why>"`.
`user_question_modal.py` is at 667 lines, against `toobig`'s 700-line tier, so new code
goes into new modules and the modal only gets wiring.

1. **`src/sase/ace/tui/modals/question_pane_cues.py`** (pure, unit-testable):
   - Change `build_question_prose_text(question_text, items, copied_texts) -> Content`
     to produce the chips and code styling described above.
   - Delete `ALSO_COPYABLE_HEADER`, `build_also_copyable_text`, and
     `missing_copy_items`.
   - Rename `build_copy_border_subtitle` to `build_shelf_progress` and give it the new
     states. Keep `pane_keys_for_items`.
   - Add `shelf_value_display(text) -> (shown, overflow_note | None)` for the 8-line and
     640-character caps and display-only tab expansion.
   - Add `shelf_pill_text(key, direct)`, which returns `1` or `yb` under `direct`, and
     `y1` under `chord`.
   - Add `shelf_is_stacked(content_width, label_width, pill_width)`.
   - Update the module docstring to describe the shelf.
2. **New `src/sase/ace/tui/modals/question_copy_shelf.py`**:
   - `QuestionCopyShelf(VerticalScroll, can_focus=False)` with `DEFAULT_CSS` covering
     the cards, the wide and `-stacked` layouts, zebra wells, `:hover`, `-copied`, and
     `-flash`.
   - API: `show_items(keyed_items, copied, unavailable)`, `set_copied(copied)`,
     `flash(texts)`, and a `SnippetClicked(index)` message.
   - Card widgets (`QuestionCopyCard(Horizontal)`) store their item index and text as
     attributes, not IDs. Their `on_click` posts `SnippetClicked`.
   - Pills, labels, and values render through `Content` (never markup parsing), so
     agent-authored brackets render verbatim.
3. **`src/sase/ace/tui/modals/user_question_modal_copying.py`**:
   - `_refresh_question_pane_cues` updates the prose `Content` and calls
     `shelf.show_items(...)`, which also sets the border title and subtitle and the
     hidden state.
   - Extract `_deliver_question_copy(value, label, marked)` from
     `_dispatch_question_copy_row`. It schedules the ordered delivery and, on a verified
     outcome, calls `_mark_question_copied(marked, flash=True)`.
   - Add `action_copy_snippet(index)` under `direct`, and a
     `on_question_copy_shelf_snippet_clicked` handler. Both go through
     `_deliver_question_copy`, and the click handler refocuses the options list.
4. **`src/sase/ace/tui/modals/user_question_modal.py`** (wiring only):
   - Replace the `#user-question-also-copyable` `Static` with
     `QuestionCopyShelf(id="user-question-copy-shelf")`, placed after the prose
     `VerticalScroll`.
   - Under `direct`, add ten hidden digit bindings to `BINDINGS`, generated with a
     comprehension: `Binding(k, f"copy_snippet({i})", show=False)` for `"1234567890"`.
     Textual only merges `BINDINGS` from DOM classes, so they cannot live on the mixin.
5. **`src/sase/ace/tui/modals/question_copy_items.py`**: rename `_snippet_toast_label`
   to a public `snippet_toast_label` (Symvision flags private cross-module use) and
   update its callers.
6. **`src/sase/ace/tui/styles.tcss`** (user-question block): prose padding `0 1` and
   `min-height: 3`; options `min-height: 3`; shelf placement (`max-height: 35%`,
   `min-height: 3`, `margin-bottom: 1`). Card internals live in the widget's
   `DEFAULT_CSS`.
7. **Docs.** In `docs/reference/tui/notifications-modal.md`, rewrite the cue table and
   the surrounding paragraphs under "User-question copy panel" to cover the prose chips,
   inline-code styling, the Copy shelf, its keys, and its progress. Under `direct`, also
   cover direct digit keys and the letter-key `yb` pills. Document click-to-copy and the
   flash. Remove the `also copyable · y then key` row. Keep the panel key table
   unchanged, and add one row for bare digits under `direct`.

No feature flag: this replaces presentation and adds an additive shortcut. No old branch
needs to stay reachable. There are no Rust or `sase-core` changes; the copy contract,
validation, and detection are untouched.

## Tests

- **`tests/ace/tui/test_question_pane_cues.py`** (rewrite the cue tests):
  - The prose `plain` equals the question for markup-like text, backticks, fences, and
    overlapping snippets.
  - Chip spans exist for declared occurrences, with distinct copied and uncopied styles.
  - A chip wins inside backticks.
  - Unbalanced backticks produce no code spans.
  - Every progress state, including the unavailable tail.
  - The display caps (8 lines, 640 characters, tabs) and an exact overflow note.
  - The pill text under the chosen decision.
  - The stacked threshold.
- **New Pilot tests** (in a new `tests/ace/tui/test_question_copy_shelf.py`; patch the
  delivery to return `VERIFIED`, `OSC52_ONLY`, or a failure):
  - The shelf lists every declared snippet with the right keys.
  - The shelf is hidden when the question has no snippets.
  - The unavailable-only row.
  - The digit key copies the exact text, marks the card `-copied`, flashes it, and
    updates the subtitle.
  - A click copies and returns focus to the options list.
  - A digit with no snippet behind it does nothing.
  - A digit typed in the Other input lands in the input and copies nothing.
  - `%` copy mode blocks copying.
  - A failed delivery neither marks nor flashes.
  - Fast `n`/`p` switching across questions with different snippets rebuilds the shelf
    without errors and with correct keys.
  - An unchanged signature only toggles classes.
- **`tests/ace/tui/test_question_copy_panel.py`**: update the assertions that relied on
  the removed block or the prose subtitle, and add one test that a panel copy flashes
  and checks the matching shelf card.
- **Visual goldens** (`tests/ace/tui/visual/`):
  - Expect drift in all six existing goldens: the three `question_pane_cues_*` goldens
    and the three `question_copy_panel_*` goldens, whose background modal changes.
  - Add `question_copy_shelf_roost_dark_160x50`, which recreates the user's screenshot:
    long prose with `` `roost on 5m` ``, a labeled out-of-prose command, and nothing
    copied yet.
  - Inspect every regenerated PNG. Specifically check that the Spotlight fixture shows
    zebra wells with checks on cards 1–3, that the light 80x24 golden shows prose text
    plus a stacked shelf, and that the multiline golden keeps its hanging indent.

## Verification

- Run `just fmt`, then `sase tool run check` (`decisions:check-full-is-explicit`: do not
  run `just check-full`).
- Regenerate goldens with targeted selectors:
  `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_question_pane_cues.py tests/ace/tui/visual/test_ace_png_snapshots_question_copy_panel.py`.
  Run it through `/sase_monitor` if it may exceed the synchronous limit. Treat a
  `partial` status as not done.
- Run a live `sase screenshot` of the roost-style question in a real TUI as a final look
  check.

## Out of scope

- The copy contract, its limits, and its detection (Rust).
- The `y` panel's own layout.
- Telegram and mobile renderings.
- `sase_questions` skill wording.
- Moving the slack space from the options box to the prose box.
