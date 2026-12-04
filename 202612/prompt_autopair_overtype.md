---
tier: tale
title: Prompt composer types over its own auto-inserted closers
goal:
  Typing a closing backtick, quote, or bracket in the prompt composer never leaves an
  orphan auto-inserted closer behind, no matter what unbalanced delimiters appear
  earlier in the prompt.
size: medium
decisions:
  tracking_lifetime:
    ask:
      Should the composer still type over its own closer after the cursor leaves the
      pair and comes back?
    choices:
      text_pinned:
        Keep pins until text outside the pair changes; Esc then a still types over the
        closer
      cursor_scoped:
        Forget pins once the cursor leaves the pair or insert mode ends, as VS Code does
    default: text_pinned
    why:
      Vim users re-enter insert mode constantly; a stale pin only moves over the
      composer's own closer
    answer: text_pinned
proposed_by: bbugyi200.athena.1k3
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-04 13:02:59
status: wip
---

# Prompt composer: type over auto-inserted closers instead of leaving a trailing backtick

## Problem

In sase's TUI prompt composer (`PromptTextArea`, INSERT mode), typing a closing backtick
sometimes inserts a new backtick and leaves the auto-inserted closer behind, so
`` `\` `` comes out as `` `\` ` `` with an orphan trailing backtick. The user's screen
recording (`~/bob/vid/20261204_113447.mp4`, bob task `^fix-backticks-prompt`) shows the
keystrokes `` ` `` `\` `` ` `` `␣for␣` producing `` `\` for ` ``. The documented
contract (`docs/reference/tui/prompt-input.md`, auto-pair paragraph) says "Typing the
matching closer over an auto-inserted closer moves the cursor across it instead of
duplicating it", so this is a defect, not a missing feature.

## Root cause (reproduced)

`plan_pair_close_skip` in `src/sase/ace/tui/widgets/_paired_text_editing.py` does not
know which closers the composer inserted. It guesses from **whole-document parity**:

- Quotes/backticks: move over only when `_count_unescaped(text, offset, char)` over
  `text[:offset]` (the entire prompt above the cursor) is odd.
- Brackets: move over only when `_has_unmatched_opener` over the entire prefix has
  depth > 0, with no clamping, so an earlier stray closer drives depth negative.

One unbalanced delimiter anywhere above the cursor poisons every later pair. In the
recorded prompt, line 3 contains ``the `\` and `.` capture``; `_is_escaped` treats the
backtick after `\` as escaped, so the prefix holds 25 "unescaped" backticks (odd). When
the user then types their own closing backtick after `` `\ ``, the parity check sees an
even count and refuses the move-over. `plan_pair_insert` refuses too (the backtick
follows `\`), so the default path inserts a literal backtick in front of the
auto-inserted one.

A scratch reproduction against the pure planners (typing the same keys after the
recorded prefix vs. after a clean `use `) gives ``'`\\` for `'`` vs. ``'`\\` for '``.
The same class of bug, confirmed the same way:

| Earlier text                    | Typed  | Result today     |
| ------------------------------- | ------ | ---------------- |
| `we can't do it` (any line)     | `'x' ` | `'x' '` (orphan) |
| `1) first` (ordered-list paren) | `(x) ` | `(x) )` (orphan) |

Apostrophes in contractions and `1)` list markers are everywhere in prose prompts, so
this hits single quotes and parentheses as often as backticks.

## Approach

Stop guessing for closers the composer itself inserted, and make the guess local and
Markdown-aware for the closers it did not.

1. **Tracked overtype (primary fix).** When the composer auto-inserts a pair, it pins
   that pair. When the user types the same delimiter while the cursor sits directly
   before a pinned closer, the cursor moves over it. That holds regardless of escapes,
   document parity, or bracket depth. This is the principled form of "auto-delete the
   trailing backtick": the composer consumes the closer it owns at the moment the user
   types their own, so no orphan ever appears. It matches VS Code's
   `editor.autoClosingOvertype: "auto"`, which overtypes only auto-inserted closers.
2. **Hardened fallback heuristic (closers the composer did not insert).** These come
   from restored drafts, stash or history loads, pasted text, or pins dropped because
   the text outside the pair changed. Quotes and backticks are judged on the current
   logical line only, the nvim-autopairs convention. Backticks follow CommonMark
   code-span rules, so a backslash inside a span is literal. Intraword apostrophes are
   ignored. Bracket depth is clamped at zero.

Rejected alternatives:

- **Delete an orphan trailing delimiter later** (on space, on leaving the span, or on
  submit). This guesses after the fact, would eat deliberate literals (``use ` for``…),
  and silently rewrites submitted prompts. Overtyping at the moment of the user's own
  closer is exact and has no after-the-fact cleanup to get wrong.
- **Only fix `_is_escaped` for backticks.** That fixes the recorded prompt but leaves
  the whole-document parity poison for `'` (`can't`) and `)` (`1)`), and any lone
  backtick anywhere above still breaks every later pair.
- **Stop auto-pairing backticks.** That loses a feature the docs promise and the user
  relies on, and it doesn't fix quotes or parens.

This is presentation-only Textual input behavior (per-widget editing state and pure
in-memory planners), so it stays in this repo under `rust_core_backend_boundary`; no
`sase-core` change or binding update.

## Changes

### 1. `src/sase/ace/tui/widgets/_paired_text_editing.py` (pure planners)

Add tracked-pair support. Keep everything pure and bounded: string slicing and
comparison only, no I/O.

- `AutoClosedPair` (frozen, slotted dataclass) pins a pair by the text around it:
  `prefix` = document text through the opener, `suffix` = document text from the closer
  to the end. Snapshots need no edit hooks. Edits inside the pair (the user typing the
  span's content) leave both intact. Any edit before the opener or after the closer
  (undo, `load_text`, stash swap, list renumbering, normal-mode edits) breaks a snapshot
  and the pin silently goes stale.
- `track_auto_closed_pair(text, edit) -> AutoClosedPair` takes the **post-edit** text
  and an applied `plan_pair_insert` `TextEdit`. The opener is at `edit.start`, the
  closer at `edit.cursor`.
- `live_auto_closed_pairs(text, pairs) -> tuple[AutoClosedPair, ...]` keeps only the
  pins whose snapshots still frame `text`. That means
  `len(prefix) + len(suffix) <= len(text)`, `text.startswith(prefix)`, and
  `text.endswith(suffix)`. A pin's closer offset is `len(text) - len(suffix)`. Cursor
  position never prunes a pin, so a cursor excursion away from the pair doesn't forget
  it.
- `plan_auto_closed_overtype(text, offset, char, pairs) -> TextEdit | None` returns the
  move-over edit (`TextEdit(offset, offset, "", offset + 1)`) when a live pin's closer
  offset equals `offset` and its closer equals `char` (`suffix[0] == char`). The cursor
  is then necessarily inside that pair. No escape, parity, or depth check applies.
- Fallback heuristic changes inside `plan_pair_close_skip` (signature unchanged):
  - Quotes and backticks scan only the current logical line: `text[line_start:offset]`
    where `line_start = text.rfind("\n", 0, offset) + 1`.
  - Backticks: replace parity with a CommonMark code-span scan of that line segment.
    Outside a span, `\` escapes the next character. A backtick run of length _n_ opens a
    span that only a later run of exactly _n_ closes. Inside a span, backslashes are
    literal. Move over when a span is still open at `offset`. With this, `` `\| `` →
    `` `\` `` closes, and an earlier `` `\` `` on the same line stays balanced.
  - `'`: don't count an apostrophe that has word characters (`_is_word_char`) on both
    sides (`can't`, `it's`); keep the unescaped-odd-count rule for the rest. `"` keeps
    the unescaped-odd-count rule, now line-local.
  - Brackets: keep the whole-document scan, since multi-line macro argument lists
    (`#foo(\n  a,\n  b|)`) need it, but clamp depth at zero in `_has_unmatched_opener`
    so an earlier stray `)` (list marker `1)`, `:)`) can't cancel a later opener. This
    also fixes the argument-colon and macro-spacer `(` conversions, which don't pin
    their pairs.
- Update the module docstring: closers the composer inserted are pinned and always typed
  over; the rest use the local heuristics above.

### 2. `src/sase/ace/tui/widgets/_prompt_text_area_key_pairing.py` (widget wiring)

- Declare `_auto_closed_pairs: tuple[AutoClosedPair, ...]` in the mixin's
  `TYPE_CHECKING` block. Initialize it to `()` in `PromptTextArea.__init__`
  (`src/sase/ace/tui/widgets/prompt_text_area.py`, next to
  `_pending_macro_completion_spacer`).
- In `_try_prompt_text_pair_edit`, in the non-`(` branch (closers and quotes), consult
  pins **before** `plan_pair_close_skip`. Prune with `live_auto_closed_pairs`, store the
  pruned tuple back, then call `plan_auto_closed_overtype`. On a hit, apply the edit
  through `_apply_planned_text_edit`, drop the overtyped pin (the one whose closer
  offset was `offset`), and return `True`. Only do this work when the typed char is a
  pair closer or quote, so ordinary letters pay nothing extra (TUI perf rule: keystroke
  paths stay cheap and read-only).
- Wherever a `plan_pair_insert` result is applied in `_try_prompt_text_pair_edit` (the
  tail of the `(` branch and the generic `else` branch), append
  `track_auto_closed_pair(self.text, plan)` after the edit lands. Do **not** pin
  `plan_alt_brace_pair` (`%{  }` padding means the closer isn't at the cursor), Jinja
  pairs, or the argument/spacer `(` conversions; they keep their existing paths. Prune
  dead pins when appending, and cap the tuple at 16 entries (drop the oldest) so it
  stays bounded.
- Nested pins compose: ``(`|`)`` pins both. Overtyping the backtick leaves the `(` pin
  live, so a following `)` moves over too.

> [!decision] tracking_lifetime = cursor_scoped Additionally clear `_auto_closed_pairs`
> in `PromptTextAreaActionsMixin._enter_normal_mode`
> (`src/sase/ace/tui/widgets/_prompt_text_area_actions.py`). Give
> `live_auto_closed_pairs` an optional `offset` that also drops pins whose range
> `[len(prefix), len(text) - len(suffix)]` excludes it. Call it with the cursor offset
> at the start of every INSERT-mode `_on_key`, so a cursor that leaves the pair (keys or
> mouse, noticed on the next key) forgets the pin. Replace the "pin survives a cursor
> excursion" tests with tests that `Esc` then `a`, and an arrow-key excursion, fall
> through to the heuristic. Update the docs sentence to say pins last only while the
> cursor stays inside the pair.

### 3. Docs: `docs/reference/tui/prompt-input.md`

Read `docs_writing.md` with `/sase_memory_read` first. Then refine the auto-pair
paragraph (about line 135) so it states the real contract. Typing the matching closer
right before a closer the composer auto-inserted always moves over it, including after a
backslash (`` `\` ``), as long as the text outside that pair is unchanged. Other closers
are judged on the current line: backticks follow Markdown code-span rules, and
contractions like `can't` don't count as quotes. Keep the existing sentences about
conservative pairing, selection, and fences.

## Tests

Put the new coverage in a **new** file,
`tests/ace/tui/widgets/test_prompt_pair_overtype.py`.
`tests/ace/tui/widgets/test_prompt_pair_editing.py` is already 603 lines against the
700-line `toobig` tier. Reuse that file's `PairEditTestApp` pattern (a `PromptInputBar`
in `feedback` mode, `app.run_test()` plus `pilot.press`). Copy the tiny app class rather
than importing from another test module.

Pure planner tests:

- `track_auto_closed_pair`, `live_auto_closed_pairs`, and `plan_auto_closed_overtype`:
  - pin after a backtick pair, then overtype after typing `\` into it
  - pin survives typing inside the pair
  - pin dies when text before the opener or after the closer changes
  - pin survives the cursor moving away and back with no text change
  - wrong char doesn't overtype
  - nested ``(`|`)`` pins
- Code-span fallback:
  - `` `\| `` followed by a backtick moves over
  - an earlier `` `\` `` on the same line stays balanced
  - parity from earlier lines is ignored
  - fence progression: three backticks in a row stays literal on the third
- Apostrophe fallback: `we can't use 'x|'` moves over.
- Bracket clamp: `1) first\nsee (x|)` moves over; `)` with no opener at all stays
  literal.
- Existing assertions in `test_prompt_pair_editing.py` must keep passing unchanged, e.g.
  `test_plan_pair_close_skip_quote_even_count_rejected` and
  `test_markdown_backtick_fence_progression`.

Pilot (real widget) regression tests:

- **The recorded bug.** Load a multi-line prompt whose line 3 is
  ``I recently started making it so the `\` and `.` capture aliases expand to `@` and `#`,``.
  Put the cursor at the end of a later line ending in `started using `, press `` ` ``,
  `\`, `` ` ``, `space`, `f`, `o`, `r`. Assert the line ends with `` `\` for `` and has
  no trailing backtick, and that the cursor is at end of line.
- `we can't do it\nuse ` then `'`, `x`, `'` gives `'x'` with no orphan.
- `1) first\nsee ` then `(`, `x`, `)` gives `(x)` with no orphan.
- Pin invalidation: auto-pair a backtick, then `load_text` a different document with a
  backtick at the old closer offset; typing a backtick there must not use the stale pin.
  Assert the result matches the heuristic path.
- Excursion (`text_pinned`): auto-pair a backtick on a line that already has an
  unbalanced backtick earlier, type `x`, press `escape` (or `ctrl+]`) then `a`, then a
  backtick. It moves over the pinned closer even though the line heuristic alone would
  refuse.

## Verification

- `just fmt`, then `sase tool run check` (run `just install-venv` first if the workspace
  venv is stale). Per `decisions:check-full-is-explicit`, do not run `just check-full`.
- No rendered output changes, so no PNG snapshot work is expected. If `symvision` flags
  a new helper as unused, make sure production code calls each new public function
  rather than only tests (read `symvision.md` before adding any pragma).
- Optional manual check: in `sase ace`, type the recorded sequence after a prompt line
  containing `` `\` `` and confirm there is no trailing backtick.

## Non-goals

- No change to _when_ pairs are inserted (`plan_pair_insert` rules), to empty-pair
  backspace/delete, to Jinja or `%{}` alternation pairing, or to the argument and
  macro-spacer `(` conversions beyond the bracket clamp.
- No post-hoc deletion of orphan delimiters on submit or elsewhere.
