---
tier: epic
title: Copyable text on every SASE gate
goal: On any gate, Bryan can press y and copy an exact command, URL, document or note
  without answering the gate.
decisions:
  panel_keys:
    ask: Which keys should pick a value inside the gate copy panel?
    choices:
      digits: Same keys as questions; a second bare digit after the panel closes submits
        a decision
      letters: No overlap with decision keys, but different from the question panel
    default: digits
    why: One habit across questions and gates; the gate only ever advertises y first
    answer: digits
  copy_shelf:
    ask: Should gates also list every declared snippet as a card under Context?
    default: false
    why: At 120x40 a five-card shelf pushed nine more rows off screen, near the decisions
    answer: false
  detected_limit:
    ask: Should the panel offer ten automatically found values instead of five?
    default: false
    why: Only three stored custom gates exceed five, and declared snippets do not
      count
    answer: false
phases:
- id: panel
  title: Copy panel on the shared gate modal
  depends_on: []
  size: medium
  description: 'panel: Share the question copy seam, then give the six kinds that
    use CustomGateModal a safe priority y key, a clickable cue and a copy panel.'
- id: other-gates
  title: Copy keys on sudo, launch and HITL gates
  depends_on:
  - panel
  size: small
  description: 'other-gates: Add a full-command panel to sudo, direct copy to launch
    and HITL, and a test that makes every registered gate kind choose its copy behavior.'
- id: detector
  title: Stop offering fragments of longer words
  depends_on: []
  size: small
  description: 'detector: Fix the reference boundary check in the sase-core copy detector
    and move the sase pin, which improves both the gate and question panels.'
- id: declare
  title: Let custom gates declare snippets
  depends_on:
  - panel
  size: medium
  description: 'declare: Add a validated presentation.copy to custom gates, show it
    in the panel and sase gate show, and teach the sase_gate skill to use it.'
- id: telegram
  title: Copy buttons on Telegram gates
  depends_on:
  - declare
  size: medium
  description: 'telegram: Show declared snippets as copy buttons under the decisions
    and render backtick text in gate notes as tappable code.'
proposed_by: bbugyi200.athena.research.sase-259.plan
proposed_with: claude/opus
parent_bead: sase-259
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 18:09:44
status: done
bead_id: sase-259.1
---

- **PROMPT:** [prompts/202612/gate_copy_panel.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/gate_copy_panel.md)
- **BEAD:** [sase-259.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-259/sase-259.1.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                       | Why                                                                     |
| ------------ | -------------------------------------------------------------- | ----------------------------------------------------------------------- |
| derives-from | [research:202612/gate_copy_panel/gate_copy_panel__final.md][1] | Lead report whose verdict, key-safety test and phasing this plan adopts |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/gate_copy_panel/gate_copy_panel__final.md

<!-- sase:links:end -->

# Copyable text on every SASE gate

Sponsoring task: `sase-259`. Source report:
`research:202612/gate_copy_panel/gate_copy_panel__final.md` (registered as
`file:explicit:10b0691b870fa1901cc64f06`).

## What Bryan gets

Open the gate from the screenshot, press `y`, then `3`. The whole circled `sase run …`
command is on the clipboard, without backticks or line breaks. The gate is still
waiting, with the same decision highlighted. The author of the gate did nothing special.

The shipped detector was rerun on that gate's text while writing this plan. It returns
all five commands in order, and the circled one is number 3.

| Gate                                                                                            | What `y` does                                 |
| ----------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `custom`, `task_triage`, `bead_snooze`, `flag_triage`, `bead_stale_cleanup`, `plugins_required` | Opens the copy panel                          |
| `sudo`                                                                                          | Opens the panel with one full command per row |
| `launch`                                                                                        | Copies the launch preview                     |
| `hitl`                                                                                          | Copies the step output                        |
| `plan`, `epic_plan`, `question`                                                                 | Unchanged                                     |

## How this differs from the request

These adjustments come from the report and are the baseline here:

1. **Bare digits never copy on a gate.** On a question `1` copies. On a gate `1` submits
   a decision and runs its command. Copy keys work only inside the `y` panel.
2. **"All gates" means a copy key on every gate**, not one identical panel everywhere.
3. **Automatic finding ships first**, declared snippets second.
4. **Added:** full `sudo` commands (43% are cut off on screen today) and the detector
   fix.
5. **Left out:** the mobile app and remote-machine review. Neither carries copy data,
   even for questions.

Where the code added to or corrected the report:

- The detector bug is in a private helper in
  `crates/sase_core/src/question_copy/detect.rs`. It shares the name
  `scan_artifact_refs` with the public scanner in `artifact_ref/scanner.rs`. The public
  one serves prompts, the pager and the language server, and must not change.
- Clicking inside the gate's scroll area moves focus to the scroll container, so a
  clickable cue has to put focus back.
- `ace.keymaps.gate` lets a user bind `y` to a gate action. That choice must win.
- Telegram rewrites Patch names inside gate notes. It must not do so inside code.

## Rules for every phase

- **`y` must be a Textual priority binding wherever it opens a panel.** `Enter` and the
  digits are priority keys on the shared gate modal. With an ordinary `y`, a fast `y`
  `Enter` submitted the gate in all five research runs.
- Copying never answers, cancels or changes a gate (`decisions:gates-never-block`). The
  highlighted decision, toggled options, typed note and scroll position survive.
- Shared copy rules stay in `sase-core` behind the existing bindings
  (`decisions:rust-core-required`). Do not rename
  `src/sase/core/question_copy_facade.py` or its functions; `sase-telegram` imports them
  by name.
- The question form keeps its current behavior. Its existing tests pass without edits to
  their assertions.
- Never copy a document that was cut, unreadable or altered as if it were complete.
- No feature flag. Each phase is complete by itself, and no old branch needs to stay.
- Read `ace.md`, `tui.md`, `tui_perf.md`, `docs_writing.md` and `lint_and_test.md`
  before editing. Run `just fix`, then `sase tool run check`. For changed gate visuals,
  run `just fix-tui-screenshots` with targeted selectors and inspect every changed
  image. Never run `just check-full` (`decisions:check-full-is-explicit`).
- Workers record discoveries as `PROPOSED FOLLOW-UP:` notes on their own phase bead.

## Copy panel on the shared gate modal

Phase `panel`, all in `sase`.

**Share the seam.** Move the progress marks, the copy-blocked check and the ordered
clipboard delivery out of `UserQuestionCopyingMixin`
(`src/sase/ace/tui/modals/user_question_modal_copying.py`) into one mixin that both
forms use. Keep the question's `_question_copy_progress` app attribute, since tests read
it. Generalize the row, key and preview helpers in `question_copy_items.py` rather than
copying them. The panel is a thin `CopyAsModal` subclass like `QuestionCopyModal`,
sharing its styles.

**Panel rows for a gate:**

| Key                        | Copies                                                                        |
| -------------------------- | ----------------------------------------------------------------------------- |
| `1`–`9`, `0`, then letters | values found in the notes (declared snippets come first once `declare` lands) |
| `t`                        | the notes exactly as shown, joined by newlines                                |
| `p`                        | the preview document, when the gate has one                                   |

Take `p` out of the snippet keys for gates; questions keep it in their pool. Never
preselect a found value: start on `t`.

> [!decision] panel_keys = digits Use the question panel's order: `1`–`9`, `0`, then the
> remaining letters.

> [!decision] panel_keys = letters Use only the free letters
> `b c d e f g h i l m n o r s u v w x z`, in that order. Rows past the last letter are
> reached with `j`/`k`. Leave the question panel on digits.

**Open it from `CustomGateModal`:**

- Bind `y` with `priority=True` and add `y copy` to the footer. Include `y` in the keys
  passed to `gate_modal_taken_keys`, so a gate action that asked for `y` moves to a free
  key. Do not add `y` to `RESERVED_GATE_ACTION_KEYS`; that would stop older gates from
  opening.
- If the user's gate keymap already uses `y`, leave that binding alone and drop the `y`
  hints. The cue still opens the panel with a click.
- Turn the action off through `check_action` while `%` copy mode is active, so `%` `y`
  still reaches the app. Textual tries the next handler when `check_action` is false.
- Under Context, show one clickable line such as `Copy · 5 found · y`. Hide it when
  nothing was found; `y` still opens the panel for the notes. The line does not join the
  `j`/`k` ring. After a click, return focus to the control that had it before the mouse
  press.
- Style backtick text in the notes with the question form's prose builder. The displayed
  characters must not change.

**Load the data safely** in `_notification_custom_gate.py`:

- Run detection in the existing worker thread, over the same joined text that `t`
  copies. A detector error leaves the list empty and never stops the gate from opening.
- Have the preview reader report whether the text is complete. Disable `p` with a plain
  reason when the file was cut at 128 KiB, could not be read, or contained invalid
  UTF-8.
- `render_reviewed_content` currently updates only the widget. Also keep the new text,
  so `p` copies what the pane shows after an edit, and clear any old disabled reason.

**Docs:** add a "Gate copy panel" section beside the question one in
`docs/reference/tui/notifications-modal.md`.

**Tests:**

- The screenshot gate's notes: `y` then `3` delivers the command byte for byte.
- `y` `1` and `y` `Enter`, both slow and with the two key events queued back to back,
  copy and never submit. A bare `1` still submits.
- Copying by key and by click keeps the highlighted decision, toggles, note and scroll.
- A gate whose action declares `y` opens and shows the action's new key. A keymap that
  uses `y` keeps its meaning. `%` copy mode still works.
- `p` copies edited text, and is disabled for cut, unreadable and invalid files.
- A detector failure still opens the gate.
- Update the affected custom-gate and bead-gate images, and add one with the panel open.

## Copy keys on sudo, launch and HITL gates

Phase `other-gates`, in `sase`, on top of the shared mixin.

- **`sudo`** (`sudo_request_modal.py`): a priority `y` opens the panel with one row per
  command. Each value is the complete `shlex.join(argv)`; the 92-character cut applies
  only to the on-screen label. Use the reviewed command id as the row label and start on
  the first command not yet copied. The panel says each row is the command only and
  leaves out the directory, environment and user. `check_action` turns `y` off in `%`
  copy mode and while the feedback box has focus. Copying never changes which commands
  are selected.
- **`launch`** (`launch_approval_modal.py`): `y` copies the exact text of the preview
  file, not the version with project tags rewritten for display. If no file is attached
  or it cannot be read, show a warning and copy nothing.
- **`hitl`** (`workflow_hitl_modal.py`): `y` copies the step output text shown under
  Output. Attached file sections are not included.
- Add the `y copy` hint to all three footers.

Add one test table that maps every kind in `registered_gate_kinds()` to its copy
behavior and checks the matching modal has a `y` action. A new gate kind then fails the
test until someone chooses.

Also test a long quoted `sudo` command, `y` typed in the feedback box, a missing launch
preview, and that plan `y` and `Y` are unchanged. Update the docs section with these
gates and add `y` to the Launch Approval keys in
`docs/reference/tui/agent-workflows.md`. Update the `sudo` image and add one with its
panel open.

## Stop offering fragments of longer words

Phase `detector`, in `sase-core` plus the pin in `sase`. Independent of the other
phases.

The private `scan_artifact_refs` in `question_copy/detect.rs` can start a match in the
middle of a word. Today `git@github.com:bobs-org/sase-bob.git` offers
`com:bobs-org/sase-bob.git`, and `test_directive_edit.py:302` offers `py:302`. In stored
triage notes 71% of detected references are such fragments.

Reject a reference when the character before it is `.`, `:`, `/` or `~`. Keep references
at the start of text, after spaces or an opening bracket, and in the `@plan:…` form.
Some noise such as `native:foo` stays; that is accepted.

> [!decision] detected_limit Raise `MAX_DETECTED_CANDIDATES` from five to ten and update
> the core tests and both docs pages. This also applies to questions. Rows past the last
> key are reached with `j`/`k`.

Open `sase-core` with `/sase_repo`. Add Rust tests for both real examples, each rejected
character, and the forms that must stay. In `sase`, add a facade test for the same two
examples, so one declaration commits both repos and the host moves
`sase-core-revision.txt` itself. No binding or wire shape changes. Run
`sase tool run check` in each repo.

## Let custom gates declare snippets

Phase `declare`, in `sase`. Detection already helps old gates. This lets an author name
exact values, including ones that are too long for the notes.

```json
"presentation": {
  "notes": ["1. In a terminal on the Mac, run `claude auth status`."],
  "copy": [{ "label": "Check sign-in", "text": "claude auth status" }]
}
```

- **Rules:** the same as questions: at most 20 unique items, 4 KiB each, labels up to 48
  characters. Add a small question-neutral wrapper over the existing
  `normalize_question_copy` and `display_question_copy` bindings, and let the question
  functions use it.
- **Creation:** clean the list in `GateSpec.from_mapping` for `custom` gates and check
  it again in `validate_gate_spec`. Report errors by position, for example
  `presentation.copy[1].text`. An empty list is dropped. Parsing a cleaned spec again
  gives the same spec.
- **Other kinds:** reject `presentation.copy` with a clear error. Several kinds would
  otherwise ignore it silently. Point question authors to the question's own `copy`
  field.
- **Panel:** declared rows come first, then found values that were not declared. Add `a`
  for all declared snippets when there are two or more. Start on the first uncopied
  declared snippet. The cue reads like `Copy · 2 snippets · 3 found · y`. A stored entry
  that is malformed shows as unavailable and never stops the gate from opening.
- **Safety:** include declared text and labels in the password warning. Show them in
  `sase gate show`, both human and JSON. Keep them out of the notification store and the
  next agent's prompt, and test both.
- **Docs:** add "Copy items in custom gates" to
  `docs/reference/automation/notification-gates.md`, and update the panel section.
- **Skill, last:** update `src/sase/macros/skills/sase_gate.md`. Declare exact values in
  paste order. If SASE can run the command, offer an action instead of a snippet. Never
  include secrets. Note that `y` is the copy key, so an action asking for it gets
  another. Preview with `sase skill init --diff`; do not deploy from this phase.

> [!decision] copy_shelf Also show declared snippets as cards directly under Context, in
> place of the cue's snippet count. Reuse the question shelf's cards, but without its
> own scroll area, since it sits inside the gate's. Print the full key pair on each
> card, such as `y1`, because a bare `1` submits. Clicking a card copies it and returns
> focus to the decision. Found values stay in the panel only.

## Copy buttons on Telegram gates

Phase `telegram`, in `sase-telegram`; open it with `/sase_repo`.

- Read declared snippets in `load_gate_view` through the new wrapper. Import it
  defensively, as the question path does, so an older `sase` simply shows no buttons.
- Add the copy buttons below the decision buttons inside `render_gate_keyboard`, reusing
  the question's button rows. They then survive every redraw. Skip them while a plan
  choice sub-keyboard is open.
- Telegram allows 256 characters per button. Print longer values as code blocks in the
  message. Stay within the existing message budget: drop whole values and say how many
  are only in the TUI. Never cut a value.
- Show backtick text in gate notes as tappable code instead of literal backticks. Limit
  this to gate messages. Do it after the notes are shortened, leave an unmatched
  backtick as a plain character, and do not rewrite Patch names inside code.

Test the 256 and 257 character edges, values containing backticks and backslashes, long
notes in the expandable quote, redraws after toggling an option, an older `sase` without
the wrapper, and that decision callbacks are unchanged.

## Landing

The land agent checks the combined result before closing the epic:

1. In a test app or an isolated SASE home, open one gate of each kind in the first table
   and confirm its `y` behavior. Do not answer or change real pending gates.
2. Confirm the fast-key tests, the all-kinds table and the question tests pass on the
   landed revision, and that the pin contains the `sase-core` fix.
3. Once the skill change is on the main branch, deploy it from a clean, current tree
   with `sase skill init --force`, following `generated_skills.md`. Do not install SASE
   globally (`decisions:global-install-is-human-only`).
4. Tell Bryan the keys start working after SASE is updated and the TUI restarted, and
   that Telegram buttons need its plugin updated too.

Before closing this epic, record the return on the sponsoring task. Closing the epic
does not replace it. Keep the summary within 160 characters and the check within 240:

```bash
sase bead return sase-259 -o done \
  -s "Every SASE gate now has a y copy key; custom gates can also declare snippets, and Telegram shows them as buttons" \
  -v "Open a custom gate with a command in backticks, press y and its number, and paste. The gate should still be waiting with the same decision highlighted" \
  -e <this plan's ref or URL> \
  -e research:202612/gate_copy_panel/gate_copy_panel__final.md
```

If the `research:` label does not resolve, cite `file:explicit:10b0691b870fa1901cc64f06`
in its place. Adjust the summary if any phase did not land as planned.

## Known limits

- After copying, a bare digit still submits a decision. The gate only ever advertises
  `y`.
- On `launch` gates `y` copies at once, so `Enter` afterward approves the launch. The
  plan gate already works this way.
- Selecting text with the mouse inside a gate still does not reach the clipboard.
- The research tests used the real modal classes in a headless app, not a live gate over
  SSH and tmux.
