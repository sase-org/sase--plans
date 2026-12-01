---
tier: epic
title: Fill composer placeholders without launching
goal: "Values typed for raw <placeholder> tags can be written back into the live
  composer draft without launching agents, either by pressing Ctrl+S in the Prompt
  Inputs panel or by opening that panel in fill mode from the composer. A partially
  resolved prompt can then be re-stashed with the ordinary Ctrl+S / gs stash chords.

  "
decisions:
  opener_key:
    ask: Which composer chord should open the Prompt Inputs panel in fill mode?
    choices:
      lt: g< and Ctrl+G <, mirroring the <tag> glyph the way g- and g= mirror theirs
      i: gi and Ctrl+G i; easier on some layouts, but takes vim's resume-insert gi
    default: lt
    why:
      Research pick; vim's g< is useless in a text field and the hint shows only when a
      tag exists
    answer: lt
  composer_glossary:
    ask:
      Reword the Prompt Composer glossary strand so it no longer calls the Prompt Inputs
      panel post-submit only?
    memory:
      - glossary:prompt-composer
    corrects: post-submit Prompt Inputs panel
    default: false
    answer: true
phases:
  - id: pane-lifecycle
    title: Defer selected-pane removal until launch acceptance
    depends_on: []
    size: medium
    description:
      "pane-lifecycle: stop g<enter> / chooser-current from removing the selected pane
      before the Prompt Inputs panel opens. Prompt-mode Submitted messages carry a
      PromptSubmissionOrigin, and the pane is removed only after launch acceptance. This
      fixes the existing data loss when the panel is cancelled."
  - id: chooser-alias
    title: Retire the submit chooser's Ctrl+S Submit-all alias
    depends_on: []
    size: small
    description:
      "chooser-alias: remove ctrl+s -> choose_all from PromptSubmitChoiceModal (Enter
      and a remain) and keep Ctrl+S inert there. Update the parametrized test, the
      prompt-stacks docs, and the TUI migration notes."
  - id: panel-contract
    title: Prompt Inputs panel apply action, fill mode, and tagged result
    depends_on: []
    size: medium
    description:
      "panel-contract: InputCollectionModal returns a tagged PromptInputsResult (launch
      | apply), gains an opt-in Ctrl+S Apply action with partial-fill rules, and gains a
      fill mode (no launch, no declared inputs). The launch mixin unwraps the new
      result, and new PNG goldens are added."
  - id: panel-apply
    title: Write applied values back into the composer from the submit path
    depends_on:
      - pane-lifecycle
      - panel-contract
    size: medium
    description:
      "panel-apply: give composer-origin launches a write-back target. Apply rewrites
      only the originating agent panes in place (one undo step per pane) through a
      primitive shared with gf. It has no launch, history, or stash side effects and
      keeps values recoverable when the origin is stale. Adds docs and help entries."
  - id: composer-fill
    title: Composer opener that fills placeholders across the stack
    depends_on:
      - panel-apply
    size: medium
    description:
      "composer-fill: add the g< / Ctrl+G < opener (per opener_key). It is
      availability-gated on live raw tags, opens the panel in fill mode over every agent
      pane, ignores the collect_raw_placeholders submit gate, and applies through the
      panel-apply write-back. Adds an end-to-end stash workflow test, docs, help, and
      the optional glossary edit."
proposed_by: bbugyi200.athena.1it
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-01 17:10:25
status: wip
---

- **PROMPT:**
  [prompts/202612/composer_placeholder_fill.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/composer_placeholder_fill.md)

# Plan: Fill composer placeholders without launching

## Context

A draft often holds raw `<placeholder>` tags whose values come later, for example a
filename a still-running agent will produce. Today the only way to resolve them through
the deduplicated Prompt Inputs panel ("Fill in this prompt",
`src/sase/ace/tui/modals/input_collection_modal.py`) is to submit. Every value is then
required, and confirming launches agents. Users fall back to editing each occurrence by
hand before re-stashing.

This epic follows the consolidated research report
`202612/composer_placeholder_fill_keymap/composer_placeholder_fill_keymap.md` in the
research sidecar. Read it with `sase artifact read research:<that path> "<reason>"`. The
user accepted all of its requirements (A1–A9). This plan implements them except the
optional fill-time placeholder learning (A8, which the report allows skipping in v1) and
the report's "not in v1" items.

### Keymap choice (settled)

- **Inside the Prompt Inputs panel: `Ctrl+S` = Apply to draft.** It is unbound in that
  modal today. It matches SASE's form-modal convention of `Ctrl+S` meaning "commit this
  form without running anything" (for example `ace.keymaps.gate.submit_branch`), and it
  matches the composer's own "park this, don't launch" meaning. The modal shadows the
  composer, so there is no collision with composer stash. The rhythm is: `Ctrl+S` in the
  panel applies, then `Ctrl+S` in the composer stashes.
- **In the composer: `g<` (NORMAL) and `Ctrl+G <` (INSERT and NORMAL)** open the same
  panel in fill mode, so nothing has to be submitted first. `<` follows the `g` table's
  symbolic convention (`g-` adds a pane, `g=` opens frontmatter). Both `<` and `i` are
  free in `_PROMPT_G_PREFIX_BINDINGS`
  (`src/sase/ace/tui/widgets/_prompt_input_bar_g_prefix_dispatch.py`).

  > [!decision] opener_key = i
  >
  > Use `i` instead of `<` everywhere this plan says `g<` / `Ctrl+G <` (table key, hint,
  > help, docs, tests).

- **`Ctrl+S` must not be the composer chord** because it already stashes.

### Governing decisions

- `decisions:rust-core-required`: no sase-core change. Substitution and tag scanning
  reuse the existing `substitute_raw_placeholders` and `raw_placeholder_fields` bindings
  (`src/sase/macro/raw_placeholders.py`). Everything new is presentation-side Python and
  thin adapters, so `sase-core-revision.txt` is not bumped.
- `decisions:corpus-before-mechanism`: reuse `InputCollectionModal`; build no second
  collection UI.
- `decisions:check-full-is-explicit`: each phase verifies with `sase tool run check`,
  plus a targeted `just fix-tui-screenshots -- <selectors>` (through `/sase_monitor` if
  long) when rendered output changes. Never run `just check-full`.

### Behavior contract (all phases)

- **Raw tags only (A2).** Apply never touches frontmatter or declared `input:` values.
  It never calls `render_prompt_with_inputs` or `apply_prompt_input_values`, because
  both render Jinja and strip `input:`, which would ruin a re-stashable draft.
- **Partial fill (A1).** Only non-empty, non-literal rows are applied. Unanswered keys
  are omitted entirely, because an explicit `""` deletes the tag in Rust. Values are
  verbatim (no `.strip()`). Applying zero values shows a warning toast and keeps the
  panel open. A complete fill never turns apply into launch. `Ctrl+L` literal marks
  remain a launch-time instruction and are never consumed by apply.
- **In-place, undoable write-back (A4).** Each changed agent pane gets one whole-buffer
  edit, which is one vim undo step, with cursor and selection mapped through a character
  diff. The stack is never joined and reparsed, so pane ids, order, frontmatter,
  auxiliary (snippet or mini-macro) panes, and older undo history survive. A value
  containing `---` never splits a pane.
- **No side effects (A6).** Apply creates no launch, pending-launch record, history row,
  prediction note, placeholder-store record, stash, dispatch, or hold activity. Stashing
  afterwards stays explicit.
- **Explicit intent (A7).** The modal returns a tagged result. Intent is never inferred
  from completeness or focus. A stale origin never silently drops typed values.
- **Scope (A9).** Only agent panes of a live prompt-mode composer. Plan Feedback, Coder
  Prompt, and bar-less launch origins (prompt-history submit, `$EDITOR` return, `%wait`
  relaunch, mentor review) show no Apply affordance.
- **Performance.** Substitution and the cursor diff are cheap on prompt-sized text, so
  they run synchronously on the UI thread for an explicit command (`tui_perf.md`). Hint
  availability short-circuits on `"<" not in text` before calling the scanner.
- **Config.** Keys are hardcoded like the rest of the prompt `g` table and the modal
  `BINDINGS`. There are no `default_config.yml` or `ace.keymaps` changes.

## Phase: pane-lifecycle

**Bug.** `_commit_prepared_submission`
(`src/sase/ace/tui/widgets/_prompt_input_bar_submission_actions.py`, the `selected_pane`
/ `drop_empty` branch) calls `self._stack.remove_selected()` and
`_rebuild_stack(enter_mode="insert")` before the app sees `Submitted`. Any later outcome
that does not launch loses the pane: Prompt Inputs cancel, `PromptInputError`,
project-tag preflight rejection, or a missing prompt context. Whole-bar and whole-stack
submissions already defer unmounting to `_accept_resolved_launch`
(`src/sase/ace/tui/actions/agent_workflow/_launch_submission.py`). This phase makes
selected-pane submits match.

Work:

1. Add a frozen `PromptSubmissionOrigin` dataclass next to the bar messages
   (`_prompt_input_bar_messages.py` or `_prompt_input_bar_stack_models.py`), following
   the `HistoryRequested` origin precedent. Fields:
   - `bar`: the posting `PromptInputBar`.
   - `stack`: the `PromptStackState` object, compared by identity.
   - `item_ids`: the agent pane item ids whose text forms `value`. For `whole_bar` this
     is the agent pane(s). For `whole_stack` it is the non-empty agent panes. For
     `selected_pane` it is the selected pane.
   - `consume_on_accept`: true only for `selected_pane`.

   `Submitted` gains an optional keyword `origin=None`. The bar sets it on every
   prompt-mode submission it posts. Feedback and approve-prompt bars leave it `None`.
   Item ids (`p<N>`) are stable across `_rebuild_stack`, unlike generation-scoped widget
   ids.

2. In `_commit_prepared_submission`, `selected_pane` no longer removes or rebuilds. It
   posts `Submitted(..., keep_bar=True, origin=...)` and leaves the stack untouched.
   `drop_empty` keeps its immediate removal, since nothing launches.
3. Add a bar method `consume_submitted_pane(origin) -> bool`. If the bar is mounted,
   `self._stack is origin.stack`, and the item is still an agent item, it removes that
   item **by id**, clears active completion state, and rebuilds into INSERT the way the
   old path did. It is a no-op that returns `False` (with a debug log) otherwise. Add a
   `PromptStackState` helper that removes an item by id with the same selection clamping
   as `remove_selected()`.
4. Thread the origin through the app. `on_prompt_input_bar_submitted`
   (`src/sase/ace/tui/actions/agent_workflow/_prompt_bar_submit.py`) passes
   `submission_origin=event.origin` to `_finish_agent_launch`
   (`src/sase/ace/tui/actions/agent_workflow/_launch_prompt_inputs.py`). From there it
   flows into `_collect_prompt_inputs_then_launch` and `_launch_resolved_prompt`.
   Immediately after `_accept_resolved_launch` returns a launch, and before the
   dispatch, hold, or provider guards run, call
   `origin.bar.consume_submitted_pane(origin)` when `origin.consume_on_accept` is set.
   That keeps today's failed-guard restore behavior unchanged (a mounted bar means the
   prompt goes to the stash). Bar-less callers pass nothing. A bulk fan-out still
   unmounts the whole bar, so consume becomes a harmless no-op. The hijack path already
   unmounts the whole bar; confirm it needs nothing more.
5. Update the tests that pin removal-before-post
   (`tests/ace/tui/widgets/test_prompt_stack_submit_cancel.py`,
   `test_prompt_stack_submit_todo.py`, `test_prompt_g_prefix_hint_lifecycle.py`,
   `tests/ace/tui/test_prompt_bar_stack_submit_handlers.py`, and any other `keep_bar`
   users that `rg keep_bar tests/` finds). The widget harness `CaptureApp`
   (`tests/ace/tui/widgets/prompt_stack_submit_cancel_test_support.py`) should simulate
   acceptance by calling `consume_submitted_pane` by default, so
   drain-one-pane-at-a-time tests keep their meaning. Add a switch for tests that assert
   the deferred state.
6. Add regression tests:
   - A multi-pane `g<enter>` on a pane holding `<x>` opens Prompt Inputs. `Esc` leaves
     the stack byte-identical (texts, order, frontmatter, selection) with the bar
     mounted.
   - Confirming the launch removes exactly that pane once, keeps siblings, and lands in
     INSERT.
   - A project-tag preflight rejection keeps the pane.
   - A stale origin (stack replaced) makes consume a no-op.
7. Docs: in `docs/reference/tui/prompt-stacks.md`, reword the `g<enter>` row: the pane
   is removed once its launch is accepted, so cancelling the Prompt Inputs panel keeps
   it.

## Phase: chooser-alias

`PromptSubmitChoiceModal.BINDINGS`
(`src/sase/ace/tui/modals/prompt_submit_choice_modal.py`) maps `ctrl+s` to `choose_all`
("Submit all"). It is the one place in this flow where `Ctrl+S` launches, and it
launches immediately when no live placeholder is left to intercept it. Retire it as its
own compatibility change. `Enter` and `a` remain.

- Remove the binding. Make sure `Ctrl+S` is **inert** while the chooser is open. The
  App-level `ace.keymaps.app.toggle_node_panel` defaults to `ctrl+s` and may fire behind
  a modal. If it does, keep a hidden `ctrl+s` binding mapped to a no-op action, and pin
  this with a test: no `Submitted`, no `Stashed`, no node-panel toggle.
- Drop `"ctrl+s"` from the `choice_key` parametrization in
  `tests/ace/tui/widgets/test_prompt_stack_submit_cancel.py`.
- Docs:
  - `docs/reference/tui/prompt-stacks.md`: the chooser accepts `Enter` or `a` for all
    panes. Replace "Outside that chooser, `Ctrl+S` is always an active-pane stash
    shortcut" with a statement that `Ctrl+S` is never a submit key and in the composer
    always stashes the active pane.
  - Add a one-line bullet under "Keymap moves" in `docs/reference/upgrading/tui.md`.
  - Check the help modal and other docs for any chooser `Ctrl+S` mention
    (`rg -n "Submit all|choose_all" src docs`).
- No feature flag. Nothing old must stay reachable, because `Enter` and `a` already
  cover the action, and the user approved the retirement (see `sase_flags.md`: flags are
  for branches that must stay reachable while callers migrate).

## Phase: panel-contract

Make `InputCollectionModal` able to express apply intent and fill mode. Production
callers keep today's behavior until `panel-apply` opts in.

1. Add a frozen
   `PromptInputsResult(action: Literal["launch", "apply"], values: PromptInputValues)`.
   The modal becomes `ModalScreen[PromptInputsResult | None]`. The launch mixin's
   `_after` callback in `_collect_prompt_inputs_then_launch` unwraps
   `action == "launch"` into the existing flow unchanged. In this phase it treats any
   other action as a no-op guarded by a log, because no caller enables apply yet.
2. Add constructor options `mode: Literal["launch", "fill"] = "launch"` and
   `allow_apply: bool = False`:
   - **Launch, apply off (default):** rendering and behavior stay byte-identical, so
     existing goldens (`tests/ace/tui/visual/test_ace_png_snapshots_prompt_inputs.py`,
     `test_ace_png_snapshots_inputs.py`) must not change. Add a `ctrl+s` binding whose
     action is a consumed no-op here, so the key never reaches the composer or App
     bindings behind the modal.
   - **Launch, apply on (only meaningful when the plan has placeholders; otherwise treat
     as off):**
     - Add an `Apply` button (id `apply`) between `Launch N agents` and `Cancel`.
     - Use the condensed footer `<enter> next · ^s apply · ^l literal · <esc> cancel`.
     - Apply sends raw values only. If any declared-input field holds typed text, toast
       that declared inputs are applied at launch and were not saved.
   - **Fill:**
     - The title is `Fill placeholders`, and the subtitle counts placeholders only.
     - The declared `INPUTS` section is never rendered; callers pass `declared=None`.
     - There is no Launch button: the primary button is `Apply`, plus `Cancel`.
     - `Enter` on the last field applies instead of launching.
     - The footer is `<enter> next · ^s apply · <esc> cancel`, and `ctrl+l` is a no-op
       because literal marks are a launch-time instruction.
3. Apply semantics:
   - Collect `{field.text: value}` for placeholder rows that are not literal and whose
     value is `!= ""`.
   - If none, show a warning toast and stay open.
   - Otherwise dismiss with
     `PromptInputsResult("apply", PromptInputValues(placeholders= answered, declared={}))`.
   - Enable the Apply button only when at least one such row exists. The Launch button
     keeps its every-row-valid rule.
   - Pressing `Ctrl+S` once applies and dismisses. Nothing propagates past dismissal, so
     one keypress never also stashes.
4. Tests in `tests/ace/tui/modals/test_input_collection_modal.py` cover:
   - Partial apply returns only non-empty keys, and literal rows are excluded.
   - Zero values keeps the panel open.
   - Fill-mode `Enter` on the last field applies.
   - Fill mode hides declared inputs and shows no Launch button.
   - With apply off, `ctrl+s` is inert and launch results are wrapped.
   - Whitespace and unicode values are preserved.

   Update `tests/ace/tui/test_prompt_input_collection_launch.py` for the tagged result.

5. Add PNG goldens for launch-with-apply and fill mode beside the existing prompt-inputs
   snapshots, then run a targeted `just fix-tui-screenshots -- <those tests>` and
   inspect the report.
6. If `input_collection_modal.py` would trip `toobig`, move the label and footer helpers
   or the apply collection into a sibling module.

## Phase: panel-apply

Give composer-origin submissions a write-back target and implement apply.

1. **Pure helper.** Add `apply_raw_placeholder_values(text, values) -> str` to
   `src/sase/agent/prompt_placeholder_inputs.py`. It splits raw frontmatter with the
   existing `_split_raw_frontmatter`, calls `substitute_raw_placeholders` on the body
   only, and reattaches the frontmatter. It never renders Jinja. Refactor the raw step
   of `apply_prompt_input_values` to use it (launch behavior unchanged).
2. **Shared write-back primitive.** Extract the whole-buffer `_replace_via_keyboard` +
   offset-mapping logic from `_apply_formatted_prompt`
   (`src/sase/ace/tui/widgets/_prompt_format.py`) into one `PromptTextArea` method that
   both `gf` and apply call. Given new text, it computes the `SequenceMatcher` opcodes
   synchronously and applies a single undoable edit that preserves the mapped cursor,
   selection, visual anchors, and dot-repeat capture. It also clears the same transient
   surfaces `format_prompt_markdown` clears: completion, soft completion, the arg hint,
   search highlights, the snippet session, and the mutation key buffer. `gf` behavior
   and its tests must stay unchanged.
3. **Bar method.** Add
   `apply_placeholder_values(stack, item_ids, values) -> PlaceholderApplyOutcome`, in a
   new small mixin module if `prompt_input_bar.py` mixins are near `toobig`:
   - Return a stale outcome unless the bar is mounted, in prompt mode, and
     `self._stack is stack`.
   - Call `_sync_state_from_widgets()`.
   - For each surviving agent item whose id is in `item_ids` and whose text changes
     under `apply_raw_placeholder_values`, rewrite its pane through the shared primitive
     (pane looked up by `_pane_id(item)`).
   - Re-sync, then count the unique live tags remaining across the targeted panes with
     `raw_placeholder_fields`.
   - Return the changed-pane count, the applied-name count, the remaining count, and
     which targets were missing.
4. **Wiring.**
   - In `_finish_agent_launch`, pass `allow_apply=True` to the modal only when a live
     `submission_origin` is present.
   - In `_after`, handle `action == "apply"` by calling
     `origin.bar.apply_placeholder_values(origin.stack, origin.item_ids, values.placeholders)`.
   - Toast `Applied N placeholder(s) (M remaining)`, or `No placeholders changed`.
   - On a stale or missing origin (including a dead prompt session), write nothing and
     show a warning toast listing each `<tag>` → value pair, so typed values stay
     recoverable.
   - If only some targets survive, apply to those and say so in the toast.
   - Apply skips `record_prompt_placeholders`, `_launch_resolved_prompt`,
     `_accept_resolved_launch`, `_release_prompt_context_if_no_bar_mounted`, and
     prediction notes, and it leaves the prompt context live.
   - For a `selected_pane` origin, only that pane is filled. Because of `pane-lifecycle`
     it is still mounted.
   - Focus returns to the originating pane in its prior vim mode.
5. **Tests**, using real `PromptInputBar` app harnesses where possible:
   - Isolation: no `_submit_launch_proc` or pending launch, no history or cancelled-save
     write, no prediction note, no placeholder-store record, and the bar and context
     stay live.
   - Partial fill replaces every occurrence of the answered tag and leaves the other
     tag, literal-marked rows, and backticked or fenced copies intact.
   - A whole-stack submit fills matching tags in every agent pane. It preserves pane
     order and ids, frontmatter, and an auxiliary pane.
   - A `g<enter>` apply fills only the origin pane, even when a sibling holds the same
     tag.
   - One NORMAL `u` per changed pane restores its tags, and older undo history survives.
   - A value `---` does not add panes.
   - A stale origin writes nothing and shows the values in a toast.
   - Resubmitting after apply collects only the remaining tag.
   - Bar-less launch paths show no Apply and keep `ctrl+s` inert.
   - `gf` regression tests still pass.
6. **Docs and help** (see `docs_writing.md`):
   - Add a short paragraph to "Raw Placeholder Inputs" in
     `docs/reference/tui/prompt-input.md`: `Ctrl+S` / Apply writes typed values into the
     draft without launching, supports partial fill, uses one undo step per pane, never
     touches declared inputs, and is unavailable for bar-less launches.
   - Add a one-liner in `docs/reference/macros/templating.md` near **Fill in this
     prompt**.
   - Add a `PROMPT_INPUT_SECTION` row in
     `src/sase/ace/tui/modals/help_modal/binding_common.py`, for example
     `("Ctrl+S in panel", "Apply values, don't launch")`. Descriptions are at most 32
     characters.

## Phase: composer-fill

Add the composer opener so filling never requires a pretend submit.

1. **Fill plan helper.** Add `build_raw_placeholder_fill_plan(texts) -> PromptInputPlan`
   to `src/sase/agent/prompt_placeholder_inputs.py`. It scans the bodies (frontmatter
   split, as at launch) of the given agent-pane texts, joined in stack order with
   `\n---\n`, through `raw_placeholder_fields`, and returns `declared=None`. It is
   deliberately **not** gated by `ace.prompt_inputs.collect_raw_placeholders`, which is
   a submit-time gate.
2. **Binding.** Add a `_PROMPT_G_PREFIX_BINDINGS` entry for key `<` (or `i` per
   `opener_key`) with action `open_placeholder_fill`, label
   `_g_prefix_label_fill_placeholders` (`fill placeholders (N)`), and availability
   `_g_prefix_available_fill_placeholders`. The availability check requires prompt mode
   and at least one agent pane with a live raw tag, short-circuiting on
   `"<" not in text` first. It must resolve for bare `g` in NORMAL and for `Ctrl+G` in
   INSERT and NORMAL. Verify that the vim `g`-pending path
   (`_dispatch_host_g_prefix_key` in `_prompt_text_area_bar.py`) forwards the printable
   `<` the way `_resolve_g_prefix_second_key` does for `Ctrl+G`, and fix it if not.
3. **Action** `open_placeholder_fill()`, owned by the bar. It may push the modal itself,
   like the TODO confirmation in `_prompt_input_bar_submission_actions.py`.
   - Run only in prompt mode.
   - Sync widgets and capture the stack identity plus the agent item ids.
   - Build the fill plan. If it is empty, show an info toast.
   - Clear transient completion state, then push
     `InputCollectionModal(plan, mode="fill")`.
   - On an `apply` result, call
     `apply_placeholder_values(captured_stack, captured_item_ids, values.placeholders)`
     and use the same toasts and stale-origin handling as `panel-apply`. Factor the
     toast formatting so both paths share it.
   - On cancel, refocus the original pane, unchanged.
   - No `Submitted`, launch, history, or stash activity.
4. **Tests:**
   - `g<` in NORMAL, and `Ctrl+G <` in INSERT and NORMAL, open fill mode.
   - The hint row lists the entry only when a live tag exists, not for backticked-only
     tags.
   - Apply fills across panes, and `Esc` changes nothing.
   - It works with `collect_raw_placeholders: false`.
   - A single `Ctrl+S` in the panel applies without stashing.
   - End-to-end stash workflow, following
     `tests/ace/tui/actions/test_prompt_stash_handler.py` patterns: stash a two-tag
     prompt, restore it, `g<`, fill one tag, apply, `Ctrl+S` stash, restore, then
     submit. Only the remaining tag is collected.

   Check prompt-stack PNG goldens that capture the `g` hint row on a prompt with raw
   tags (`tests/ace/tui/visual/test_ace_png_snapshots_prompt_stack.py` and siblings). If
   they drift, run a targeted `just fix-tui-screenshots` and inspect the report.

5. **Docs and help:**
   - Add a `g<` row to the key table in `docs/reference/tui/prompt-stacks.md`.
   - Add a short paragraph in "Raw Placeholder Inputs" of
     `docs/reference/tui/prompt-input.md` covering fill mode, its scope over all agent
     panes, and the ignored submit gate. Add one sentence pointing to `%wait` +
     `{{ agents["<id>"]… }}` (`docs/reference/macros/templating.md`) for values an
     upstream agent produces.
   - Add a `PROMPT_INPUT_SECTION` help row, for example
     `("g< / Ctrl+G <", "Fill placeholders, no launch")`.
6. **Memory (decision-gated).**

   > [!decision] composer_glossary
   >
   > Through `/sase_memory_write`, change the `glossary:prompt-composer` strand phrase
   > "the post-submit Prompt Inputs panel" to name the panel without implying it is
   > reachable only on submit. For example: "the Prompt Inputs panel (opened on submit
   > or with `g<`)". Then run `sase memory init` and `just fix` so `AGENTS.md`, the
   > shims, and the generated docs glossary refresh. If this decision is off, make no
   > memory edit.

## Out of scope (possible follow-ups, not filed here)

- A Stash-tab in-place fill: `<` on a stash row opens fill mode, and
  `rewrite_prompt_stash` keeps the row id and pin.
- `Ctrl+T` path or artifact completion inside placeholder fields.
- `]<` / `[<` tag motions, an unresolved-tag pill, and a combined apply-and-stash chord.
- Fill-time common-placeholder learning (A8 `only=` filter).
- Configurable `ace.keymaps.prompt_inputs` scope.
