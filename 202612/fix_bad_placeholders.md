---
tier: tale
title: Keep inherited placeholders literal in Kill and edit
goal:
  Reopen prompts with ,x without highlighting or collecting inherited path examples,
  preserve their exact text on launch, and continue collecting new fields.
size: medium
proposed_by: bbugyi200.athena.1ng
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-17 07:14:01
status: wip
---

# Keep inherited angle-bracket examples literal when reopening a prompt with `,x`

## Reproduction and outcome

Bob task `sase.md#^fix-bad-placeholders` points to screenshot `img/20261217_070202.png`.
It shows the research linker prompt reloaded with Kill and edit. The two highlighted
path examples are part of the instructions to the agent. The user should be able to edit
and resubmit without filling them in or pressing `Ctrl+L`. Use this literal line as a
test fixture only.

```text
   sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"
```

I reproduced the two live fields in the single and bulk mount harnesses.
`_mount_edit_relaunch_prompt_bar` humanizes VCS references and seeds plain text. This
loses the distinction between inherited and newly typed fields for both the highlight
overlay and the separate launch scan. The nearby inline
`research:202609/<name>/<name>.md` example and fenced directory tree already stay
literal. The same command occurs in multiple research macros. Fix the composer for any
recovered prompt, including existing launches, without changing the plugin, the stored
prompts or the Bob note.

## Design

Mark the initial raw labels as literal **in the relaunch draft before first paint**. Use
the same semantics as keeping a field literal in Prompt Inputs. The command must retain
its exact quotes, brackets and contents in the editor and the launched prompt. The
scanner treats a backslash before `<` as ordinary text, and inserting backticks inside
double quotes would introduce shell command substitution. A draft-local set of literal
labels avoids both problems.

Use the existing case-sensitive field identity across the stack. Each exact label
present as a live field at load stays literal in this draft, including repeated uses. A
different label typed afterward is live, even if its spelling previously appeared only
in a code span. Required YAML inputs still work. This applies to typed and generated
launches alike. By this point the agent has already run with these words. Its history
provenance is independent of the user's intent to fill a new field.

## Implementation

1. **Capture once at the edit boundary.** In
   `src/sase/ace/tui/actions/agent_workflow/_entry_relaunch.py`, opt into literal
   prefill in `_mount_edit_relaunch_prompt_bar` for kill-and-edit mounts
   (`relaunch_operation is not None`). Cover `initial_value` and `initial_panes`,
   including the shared `,X` paths. Keep ordinary retry and fresh composers at the empty
   default. Leave prompt recovery, forced `%id` reuse, VCS display rewriting,
   confirmation and cleanup ordering alone. The shared reconstruction helpers also feed
   CLI restart, wait relaunch and hijack recovery. They must continue returning ordinary
   text.

2. **Keep the state on the draft.** In `widgets/prompt_input_bar.py`, after normal stack
   construction and before building text areas, capture the inherited field names in an
   immutable set on the relaunch stack. Reuse `build_raw_placeholder_fill_plan` from
   `sase.agent.prompt_placeholder_inputs` on the initial agent panes. This respects the
   frontmatter split and the Rust scanner's literal zones even with submit-time
   collection disabled. Skip work when there are no angle brackets. Preserve the focused
   prompt's normal split and the marked set's exact pane order and boundaries. Do not
   rescan the seed on edits or rebuilds, which would absorb new inputs. Carry the set
   through edits, reorder and editor review of this draft. A fresh or unrelated
   replacement draft starts empty. No persisted state or new placeholder syntax is
   needed. Under `decisions:rust-core-required`, the existing Rust bindings own
   recognition and substitution. Keep only Textual draft state and filtering of their
   results here.

3. **Use that state consistently.** Pass the set to agent text areas at construction in
   `_prompt_input_bar_stack_rendering.py`. Skip inherited raw spans in
   `_placeholder_highlight.py` using the existing cached spans. Keep auxiliary editors
   and ordinary syntax styling unchanged. Provide one TUI helper that filters inherited
   labels out of a `PromptInputPlan` while preserving the declared request, field order,
   counts and context. Share the filtered fill plan between
   `_prompt_input_bar_placeholder_fill.py` and
   `_prompt_input_bar_g_prefix_hint_metadata.py`. Check the Apply path in
   `_prompt_input_bar_placeholder_apply.py` so only live fields can be changed and its
   remaining count agrees with the panel. Keep the existing completion inventory and raw
   placeholder parser unchanged.

4. **Filter before deciding whether to collect.** In
   `actions/agent_workflow/_launch_prompt_inputs.py`, apply the same helper to
   `build_prompt_input_plan(prompt)` before checking `needs_collection`. Use the
   submitting stack from `PromptSubmissionOrigin`. Carry the same state explicitly for a
   solo `Ctrl+G` return that directly submits from `_prompt_bar_requests.py`. Keep
   unrelated bar-less launches unchanged. With only inherited fields, use the existing
   direct launch path. With new or declared inputs, submit the original text with only
   the collected values through the existing renderer. Keep the modal's pre-substitution
   placeholder recording limited to live tags, using the existing raw substitution
   binding on a recording-only copy if needed. Preserve session ownership checks,
   cancellation, selected-pane consumption and history provenance. Never write display
   escapes into launch, history or stash text.

5. **Document the behavior** beside `,x` in `docs/reference/tui/agents-tab-modes.md`.
   Explain that inherited labels remain literal for this edit and a new label requests
   input. Keep existing keybindings, config and the general raw-placeholder grammar
   unchanged.

## Verification

- Start with the screenshot line in the real relaunch mount harness in
  `tests/ace/tui/test_relaunch_prompt_virtual_wrap.py`. Exercise focused and marked
  paths, with `test_agent_bulk_kill_edit.py` and the last-launch tests as needed. Assert
  the original command, forced name, order, embedded `---`, frontmatter and prior
  literal zones survive. Cover a repeated label, an unrelated tag, and a fresh composer
  with the same text. For the fresh composer, assert both original labels are live
  again.
- In `tests/ace/tui/widgets/test_prompt_placeholder_fill.py` and
  `tests/ace/tui/test_prompt_input_collection_launch.py`, assert no raw styling, fill
  rows or submit modal for the inherited examples. Append a fresh label and a required
  declared input. Check highlights, hint count, fill, partial Apply, cancellation and
  final captured payload. Exercise selected-pane and whole-stack submit, editor return,
  disabled collection, and reopening the same command twice. Use fake launches
  throughout.
- Add a targeted visual assertion alongside the raw-only example in
  `tests/ace/tui/visual/test_ace_png_snapshots_prompt_highlighting_markdown.py` with the
  two plain path labels and one newly typed live label. Run
  `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_prompt_highlighting_markdown.py -k placeholder`
  and inspect the report and changed golden images.
- Run the affected pytest modules, `just fix`, then `sase tool run check` under
  `decisions:guarded-recipes` and `decisions:check-full-is-explicit`. Confirm no new
  prompt grammar, plugin dependency, or change to the CLI restart payload.
