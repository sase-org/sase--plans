---
tier: epic
title: Start a SASE recipe with %S in Bob Mac Capture
goal: Turn %S into a ready-to-type indented recipe in one undoable edit, with clear
  directive hints and highlighting from the first distinctive letter through preview.
parent_bead: sase-220
phases:
- id: recipe
  title: Recognize indented recipe text throughout Bob capture
  depends_on: []
  size: medium
  description: 'recipe: implement and document the indented %sase: form, marker and
    payload spans, isolation, and preview-to-write parity in bob-cli.'
- id: assist
  title: Teach the shortcut in Bob's directive menu
  depends_on:
  - recipe
  size: medium
  description: 'assist: check the caret and task context before expanding %S in bob-cli.
    Add directive suggestions, preserve lowercase scheduling and test the JSON responses.'
- id: panel
  title: Make recipe entry feel native in Capture
  depends_on:
  - recipe
  - assist
  size: medium
  description: 'panel: wire the native edit, continued indentation, preload, menu
    hints, and marker styling in bob-mac-capture. Verify with real Bob fixtures, hosted
    tests and macOS CI.'
decisions:
  saved_text:
    ask: Should %S also fill in the saved recipe when a matching preview is already
      available?
    choices:
      blank: Always start empty. Tab or ⇧⌘E explicitly loads the saved text.
      fill: Include the matching saved text in the same edit. Start empty when no
        verified preview is ready.
    default: blank
    why: The requested keystroke always gives the same blank line and caret, regardless
      of preview timing.
    answer: fill
proposed_by: bbugyi200.athena.sase-220
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 12:11:49
status: wip
bead_id: sase-220.1
---

- **PROMPT:** [prompts/202612/capture_sase_shortcut.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/capture_sase_shortcut.md)
- **BEAD:** [sase-220.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-220/sase-220.1.md)

# Start a SASE recipe with %S

## The interaction

On a new task, type `Fix preview %S`. The editor grows by one line, keeps the header in
place, and puts the caret at the first editable position in the recipe. Here `│` marks
the caret.

```text
Fix preview %sase:
	│
```

The exact replacement is `%sase:\n\t`, with a real newline and one literal tab. No
trailing space, placeholder text, extra blank line, fence or submission. One Command-Z
restores `Fix preview %S` and the original caret. Redo restores the expanded draft. Type
`#plan` to use SASE assistance as soon as it is ready. Shift-Return or Option-Return
continues the indentation. The preview shows one task with one recipe. The tab belongs
to the editor structure and stays out of the saved recipe.

| Input at the caret        | What Capture shows                                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Fix preview %`           | One new Task row, **%sase: SASE recipe**, with “Add a recipe to this task” and “Type %S to start on the next line”.                                                                        |
| `%s`, `%s3` after a title | Keep the Schedule menu, order, defaults and color.                                                                                                                                         |
| `%sa` → `%sas` → `%sase`  | The recipe row leads. “Tab for one line · Next time, type %S for a new line”. No day-count error.                                                                                          |
| Accept the row            | Insert `%sase: ` for inline writing. Typing the colon manually also works.                                                                                                                 |
| `@work+preview %sase`     | “Set or replace this task’s recipe”. Mention `%sase!` to clear in the detail only. Clearing always requires an explicit `!`.                                                               |
| Empty recipe              | One quiet hint at the normal hint location. Offer “⇧⌘E Edit sase block” only when that edit can succeed. Otherwise use “Type a recipe here”, with “⌃Space for suggestions” when available. |

Use the existing Shift-Command-E editing experience as the reference for focus, caret
visibility, undo, preloading and assist. It currently loads saved text inline or as a
child fence. Keep those existing paths intact. For the new indented form, preloading
fills the indented lines, with the caret at the end of the saved text.

> [!decision] saved_text = blank Expand to the empty line even on an existing task. Tab
> or Shift-Command-E can then load its recipe as a separate undoable edit.

> [!decision] saved_text = fill For the shortcut alone, compose the same preload into
> the initial native edit when the panel already has a verified present block for the
> exact target. Never wait for a preview or overwrite the draft when a delayed response
> arrives. All other cases use the empty line. Adjust the panel examples and undo test
> accordingly.

## Why this spans two repositories

At bob-cli `c06fb5b2` and bob-mac-capture `e706c641`, the panel supports recipe payloads
but lacks this shortcut. I reproduced the gaps with Bob grammar 52 (`fba67cb`) using
synthetic input. `capture-rewrite -c 6` leaves `Fix %S` unchanged. Completion offers a
disabled Schedule row for `%S` and `%sa`. Parsing `Fix %sase:\n\t#plan` reports an empty
payload at the colon and a Bob task type on line two. Even a valid inline recipe has no
marker span. Changing just the editor would risk saving the user's recipe as another
part of the task.

Use `/sase_repo` from the SASE project to open `bob-cli` and
`gh:bobs-org/bob-mac-capture` with reasons. Work only in the printed paths and read
their AGENTS.md files. Check upstream changes before each phase. Bob owns the grammar,
edits and candidates in Rust. Swift owns event handling and rendering. The SASE
application, sase-bob, language server and vault storage format stay unchanged. Never
edit Bryan's vault. Exercise writes only in isolated test fixtures.

Follow Bob's `decisions:mac-capture-is-a-thin-client`,
`decisions:capture-sigils-say-where-what-how`,
`decisions:capture-task-directives-are-line-owned`,
`decisions:capture-edits-sase-blocks` and `decisions:task-owned-sase-blocks`. The
indented form extends how a tail can be entered. Ownership, eligibility and the single
recipe limit remain the same. Keep the SASE boundary in `decisions:rust-core-required`
intact.

## 1. recipe — one source of truth in bob-cli

1. Extend the scanner in `src/native/capture_language/{sase_block,directive,draft}.rs`.
   An unescaped header `%sase:` ending the physical line, with at most Bob's one
   optional separator space, followed immediately by a line starting with a tab opens an
   indented tail. Consume consecutive lines starting with a literal tab. Strip exactly
   one tab per line, preserve all remaining bytes, including extra tabs, spaces and
   internal LF or CRLF. A tab-only line is an empty payload line. Stop before the first
   unprefixed line, including a true blank batch separator. Existing nonempty inline
   tails, empty tails without this continuation, clears and child fences retain their
   grammar. No expansion of literal `%S` at parse, paste or submit time.
2. Claim those lines before fence recognition within the body, global `@@` extraction,
   templates, blank splitting and list classification. Keep the header and its owner,
   include the last tab in the item's bounds and produce exactly one `SaseBlockSet`.
   Reuse the same line map for masking, cursor exclusion, source metadata, editor
   parsing and strict parsing. Guard against parsing inner code fences, `%sase:`, task
   tags, routes, URLs or links twice. Preserve the cheap path on ordinary drafts. Keep
   every downstream reader, including link enrichment, completion and rewrite, out of
   payload bytes.
3. Emit a dedicated `sase_directive` span on the marker only, including `:` or `!` when
   present. Carry it through `editor_model.rs`, `editor_parse.rs`,
   `finalize_editor_sase_block` and `capture_parse.rs`, avoiding overlapping generic
   directive/schedule stamps. Keep `sase_block_payload` spans per line with correct
   UTF-8 offsets and `sase_payload_source`. Include a zero-width span **after** an empty
   line's tab. Add optional `syntax: "indented_tail"` to the source of each continuation
   so Swift can distinguish these lines from indented fences. Keep `line_start`,
   `structural_prefix` and `line_ending` exact. For `Fix %sase:\n\t#plan` the marker is
   [4,10), the tab starts at byte 11 and the payload is [12,17). For the empty form it
   is [12,12).
4. Reuse the empty-tail dry-run exception for eligible plus targets in both
   `sase_block.rs` and `capture/batch.rs`. Empty or whitespace-only recipes stay
   incomplete and cannot commit or clear. Keep existing new-task and marker-only open
   `@route+id` checks, optional preceding `%o:agent`, signed agent restrictions,
   duplicate refusals and ordinary bare-target behavior. Submit through the existing
   Zone 3 writer with safe fence length. Never add a tag or change dispatch, task status
   or ledger behavior as a side effect.
5. Publish the next capture grammar revision (53 on this base), schema 1. Update both
   reported revisions, help, pinned tests and affected fixtures together. Follow
   `decisions:bob-cli-releases-ride-a-daily-train` for the breaking grammar commit
   (`feat(capture)!`). Leave package versions and changelog to release tooling. Read
   Bob's `docs.md` via `sase memory read -p bob-cli` and update `docs/capture.md` and
   the syntax, compatibility and JSON capture references.

Extend `capture_language/tests/sase_block.rs`, `capture/tests/sase_blocks.rs`,
`tests/cli/capture/sase_blocks.rs` and the capture_sase vectors. Exercise empty, one and
many lines, non-ASCII before and inside, CRLF, blank tab lines, nested backticks,
escaped markers, a second batch item, a real child bullet, duplicate forms and rejected
targets. Compare parse, dry run and isolated commit of equivalent inline, indented and
fenced recipes. Assert identical payload bytes, one saved block, exact before/after diff
and zero writes on refusal.

## 2. assist — discoverability and a safe rewrite in bob-cli

- In `capture_language/rewrite.rs` and `capture_rewrite.rs`, follow
  `insert_task_tag_colon` with a distinct rule such as `expand_sase_directive`. Require
  an explicit cursor immediately after the entire uppercase `%S` token at the end of a
  task header. Prove the field and resulting edit against Bob's grammar on the original
  draft before masking can hide a collision. Return a single replacement and mapped
  UTF-8 cursor. For `Fix %S` replace [4,6) and return cursor 12. Use the draft's EOL
  convention. Skip edits that would swallow following text, an existing tabbed
  continuation or another recipe. Keep a standalone `%S` useful in a fresh editor by
  allowing the empty starter with the existing missing-title guidance. It can never
  submit until a task is supplied.
- Share a bounded, parser-backed eligibility probe between rewrite and
  `capture_complete/directives.rs`. Check the edited item's identity and position,
  permit the intended incomplete payload, and reject wrong contexts. Leave glued,
  escaped, quoted, linked, code, template, record-field, child-note and in-recipe text
  alone. No vault scan, preview or extra process to expand. Use the same notebook and
  record policies as the directive menu.
- Route exact uppercase `S` and lowercase `sa`, `sas`, `sase` before the current ASCII
  lowercase Schedule branch. Use the existing incomplete `sase_block` need and marker
  tint while typing those lowercase prefixes. Keep strict submission refusals, invalid
  suffix diagnostics and `%s` day counts. Suppress stray schedule rows on `%sase!`. Keep
  Bob completion inert in recipe payloads.
- Implement the table above using `context: directive`, the Task group, normal
  unselected opening, `kind: sase_directive`, summary, detail, replacement and
  `cursor_after`. Keep row order stable for other directives. Never accept a replacement
  that would reinterpret a suffix. If the menu is open on literal `%S` after undo or
  paste, offer the indented edit only on explicit acceptance. Ineligible targets get a
  short actionable reason when specifically queried and no enabled edit. Only an
  eligible plus target gets the clear hint. Document the editor-only shortcut and add
  real CLI vectors for the Mac client.

Test completion and rewrite against the same positive and negative matrix, including
wrong or missing cursor, Unicode, schedules, `%o`, invalid targets, and the second item
in a batch. Reparse every accepted replacement and check both range and resulting caret.
Ensure no production writes or unrequested alias lessons. Run Bob's `just check` and
`just docs-check` in both Rust phases, regenerating affected help and contract examples
with `just docs-gen` as needed.

## 3. panel — one native edit and a clear visual hierarchy

- In `CapturePanelController.swift` and `CapturePanelModel.swift` reuse the physical-key
  intent and held-input path for `%o`. Observe a single typed uppercase S after %, allow
  Shift, exclude command/control/option, repeats, marked text, selection replacement,
  paste, restore, undo/redo and programmatic edits. Do not weaken the lowercase-o guard.
  Bob decides where this works. Check editor, generation, Bob identity, draft, caret,
  rule and returned ranges before applying through `applyNativeSingleEditRewrite`.
  Reject stale or malformed responses. Handle fast follow-on typing exactly once,
  dismiss stale menus and reanalyze at the new caret. Preserve literal input and prevent
  accidental submission on timeout. A missing rule on old Bob leaves the input alone.
- Extend `CaptureGrammarGate` for the new form only. Decode new metadata optionally and
  validate against `SasePayload`'s source map. Use that map for Shift/Option-Return to
  preserve the prefix on each new line, snippets, LSP completions and diagnostic
  projection. Keep ordinary fence newlines and inline promotion unchanged. For the empty
  indented body extend `SasePreload` and the Tab path to reindent a verified saved
  recipe in place. Reuse the settled preview when valid. If typing outruns it, allow the
  normal dry run for an empty plus-target recipe, without blocking typing. Match the
  current item, route, block ID and available revision, including multi-item drafts with
  repeated IDs. Suppress the preload and its hint for ambiguous, stale, absent or
  invalid previews or user-entered content. Follow the saved_text decision. Keep
  completion and snippet navigation ahead of preload.
- In `CompletionRowContent`, `CaptureEditorPalette` and the model's span and completion
  gates, use one consistent, high-contrast teal marker in the menu and editor with
  modest weight for the directive. Keep the softer existing recipe tint beneath
  payload-only semantic colors and diagnostic underlines. Use the existing percent
  glyph, monospaced token and aligned title, with secondary action text. Keep the
  shortcut legible at narrow widths and expose it and any disabled reason to VoiceOver.
  Respect light, dark and increased contrast. Use `CapturePresentationWorker` and
  `CapturePickerPresentation` to handle incomplete `sase_block` and `sase_payload`
  states without duplicating menu help. Hide obsolete hints immediately on input. The
  marker and base tint work with SASE assist off or unavailable. Typing a prefix alone
  must never start the language server. In `shouldRequestCompletion` recognize the new
  marker and need. Stop asking for Bob rows as soon as the caret belongs to the recipe.
  Let `SaseLspStore` own triggers and Ctrl-Space there.
- Record new fixtures using the built Bob and synthetic data. Keep genuine grammar-52
  fixtures for compatibility. The current `Scripts/generate-sase-block-fixtures.sh`
  explicitly pins 52, so support a versioned set. Extend CaptureCore directive, payload,
  preload and highlighting tests and hosted AppKit routing, menu, undo, input-race and
  fake LSP tests with bounded waits. Inspect light/dark renderings at normal and
  constrained heights for clipped hints, selection visibility and stable editor
  position. Update `docs/sase-recipes.md`, `docs/keyboard.md`, `docs/capture-panel.md`
  and applicable protocol notes. Use `BOB_CLI_DIR` pointing at the opened checkout for
  `just docs-check`.

## Verification and return

Follow `decisions:capture-keystrokes-have-latency-budgets`. One rewrite on the trigger,
ordinary parse and completion requests, and the normal settled preview. Keep work linear
in draft bytes, one in-flight process per lane, newest result wins. Preserve the last
valid preview without letting it authorize stale edits. The athena baseline used
installed Bob `fba67cb`, isolated synthetic inputs, one warmup and 30 runs. Times are
inclusive p95 subprocess wall time in ms.

| Probe                        |        Before |
| ---------------------------- | ------------: |
| parse `Fix task`             |          9.19 |
| parse `Fix %sase:\n\t#plan`  |         10.79 |
| rewrite `Fix %S`             |          6.37 |
| complete `Fix %` / `Fix %sa` | 13.11 / 11.20 |

Repeat before and after with matched release binaries. Record the paired measurements in
phase notes. Follow Bob's capture performance runbook for read-only Mac A/B with
`scripts/dev/bench_capture` and `Scripts/capture-perf-report` plus the targeted probes.
Mac acceptance uses the actual Mac, with menu p95 ≤50 ms and settled preview ≤150 ms.
Investigate and fix budget misses or >20% regressions before landing. Report missing
measurements explicitly.

Follow `decisions:check-full-is-explicit`, `decisions:host-owned-completion` and
`decisions:handoffs-end-through-host-completion`. Use `/sase_monitor` for long checks
and `/sase_final` for repository declarations. In the Mac repository run
`just portable-check` on Linux and format only changed lines. Read `tailnet.md` before
the best-effort scratch Mac check. Follow AGENTS.md to copy without .build and .git, run
`Scripts/bundle.sh` and `just typecheck-tests`, then remove the scratch copy. Never
install or touch Bryan's checkout. Run `Scripts/macos-ci-check` before landing Swift,
then monitor every pushed SHA to green. An offline Mac must be reported and never waives
the macOS CI gate. Verify the exact commits and checks in both repositories before
declaring success.

The land agent should demonstrate the table, immediate typing after expansion, one undo,
a preview of a saved target and unchanged schedule entry. Check the approved decision
against the actual panel. Resolve remaining integration issues. Phase workers leave
distinct discoveries as `PROPOSED FOLLOW-UP:` on their phase. The land agent uses
`/sase_new_task` with the originating bead and sase-220.

Before closing the child epic, record the sponsoring Bob return with actual evidence.
Adapt the wording to the verified result.

```sh
sase bead return sase-220 -o done \
  -s 'Added %S recipe entry, directive suggestions and highlighting in Capture.' \
  -v 'Type Fix preview %S. Check the tabbed caret, type #plan and review the recipe preview. Try %sa for hints and %s3 for Schedule.' \
  -e "$bob_cli_sha" -e "$bob_mac_capture_sha"
```

Complete the normal epic landing. Then run
`sase bead close sase-220 --note "<actual behavior, checks and CI verified>"` with
concrete evidence. A delegated close can make this last call a safe no-op.
