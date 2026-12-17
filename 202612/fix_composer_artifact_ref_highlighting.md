---
tier: tale
title: Fix prompt composer artifact-ref scanner and highlighting bug
goal:
  Prevent non-artifact @ tokens and macro/bracket delimiters from corrupting syntax
  highlighting in the prompt composer and other artifact-ref consumers.
size: medium
proposed_by: bbugyi200.athena.1o0
proposed_with: agy/gemini-4-neon-xhigh
create_time: 2026-12-17 15:05:50
status: wip
---

# Fix Prompt Composer Artifact-Ref Scanner and Highlighting Bug

## Problem

In the prompt composer (`PromptTextArea`), typing a macro call whose arguments contain a
model alias (`@xxl`) before a `::` body delimiter or any later `:` — for example:

```text
+dev #research_swarm(lead_model=@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra)::
```

highlights the entire span
`@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra):` in red-underlined
`artifact_ref.error`, wiping out all macro argument syntax highlighting between `@xxl`
and the final `:`.

### Root Causes

1. **Unvalidated artifact-ref kind scanning in `sase-core`**
   (`crates/sase_core/src/artifact_ref/scanner.rs`, `scan_artifact_refs`):
   - `=` is an allowed left context (needed for `#work(doc=@plan:a.md)` and
     `%alt(left=@plans:b.md)`), so scanning starts at `@xxl`.
   - `scan_artifact_refs` greedily consumes every non-whitespace / non-quote /
     non-backtick character through the end of `::`, trims only the second `:` in
     `trim_candidate_end` (stopping when `colon_count == 1`), finds the remaining `:`
     via `reference.find(':')`, and slices
     `kind = "xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra)"` without
     validating `kind` against the canonical `[a-z][a-z0-9_-]*` grammar in
     `validate_kind` (`crates/sase_core/src/artifact_ref/mod.rs`).
   - `parse_artifact_ref` rejects the invalid kind (`well_formed = false`), yet
     `scan_artifact_refs` still emits the candidate `[32, 93)`.
   - In `sase`, `highlight_spans()` (`src/sase/macro/highlight.py`) merges
     `scan_artifact_refs` at precedence 60 (above `macro.arg_value*` at 70–73), dropping
     the `macro.arg_value` / `macro.arg_value_bool` spans for `@xxl`, `true`, `true`,
     and `codex/gpt-6.3-astra`, and `ArtifactRefHighlightMixin` then paints
     `artifact_ref.error` across `[32, 93)` on top of all macro argument keys, assigns,
     and delimiters.
   - The same missing kind check also misclassifies `@src/app.py:42`,
     `@~/foo/bar.py:10-20`, `@xxl)::`, `@:foo`, `@123:bar`, and `@FOO:bar` as malformed
     artifact-ref candidates (breaking composer highlighting, raw-prompt file hints in
     `src/sase/ace/tui/widgets/prompt_panel/_file_path_hints.py`, and `@` completion
     context detection in `crates/sase_core/src/editor/at_reference.rs`).

2. **Missing delimiter and quoted-fragment right boundaries in `scan_artifact_refs`**:
   - Unquoted payload scanning stops only at whitespace, `"`, `'`, and `` ` ``, so
     compact macro arguments (`#foo(a=@plan:one.md,b=2)`,
     `#foo(a=@plan:one.md,b=@plan:two.md)`, `#foo(a=@plan:,b=true)`) swallow `,b=...`
     into the payload, and enclosing brackets
     (`%{fast=@plans:202608/design.md | safe=@plans:202608/other.md}`,
     `[@file:~/widgets/README.md]`, `<@bead:sase-1ck>`) swallow `}`, `]`, and `>`.
   - `trim_candidate_end` preserves a trailing second colon whenever
     `kind == Some("file") && colon_count == 2` instead of only for the incomplete
     digest prefixes `"file:default:"` and `"file:explicit:"`, causing
     `#foo(a=@file:src/a.py)::` and `See @file:src/a.py: next` to retain a bogus
     trailing colon (`@file:src/a.py):` / `@file:src/a.py:`).
   - `scan_quoted_candidate` scans an optional unquoted `#fragment` after a closing
     quote without stopping at delimiters or trimming trailing sentence punctuation,
     causing `#work(@plans:"quoted payload.md"#L12)` (currently visibly red-underlined
     in the committed `agents_macro_panel_highlighting_160x50.png` golden) and
     `See @plans:"a b.md"#L12.` to swallow `)` / `.` into the fragment and fail parsing.

3. **Presentation precedence mismatch in TUI artifact-ref highlighting**
   (`src/sase/ace/tui/util/artifact_ref_syntax.py`, `_presentation`):
   - `_presentation` checks `if not candidate.well_formed: return "malformed"` before
     checking `known_kinds is None` and `candidate.kind not in known_kinds`.
   - Launch-time validation (`src/sase/artifact_ref_prompt.py`), LSP diagnostics
     (`crates/sase_core/src/editor/diagnostics.rs`), and LSP semantic tokens
     (`crates/sase_macro_lsp/src/semantic_tokens.rs`) all ignore unknown kinds instead
     of reporting malformed errors. Reordering `_presentation` prevents unknown-kind
     prose (e.g., `@alice: hello`) and cold caches from flashing red-underlined errors.

## Governing Decisions

- `decisions:rust-core-required`: Artifact-reference prompt scanning is shared across
  TUI highlighting, raw-prompt rendering, `@` completion, LSP semantic
  tokens/diagnostics, and launch-time prompt expansion. Fix the scanner directly in
  `sase-core` rather than adding Python-side workarounds or filters.
- `decisions:check-full-is-explicit`: Verify with `sase tool run check` in `sase-core`
  and `just check` in `sase`, plus targeted `just fix-tui-screenshots` for the affected
  visual goldens; do not run `just check-full`.
- `decisions:handoffs-end-through-host-completion`: Commit both `sase-core` (opened via
  `/sase_repo`) and `sase` through `/sase_final` so the host commits `sase-core` first
  and updates `sase-core-revision.txt` before the primary commit.

## Implementation Plan

### 1. Fix `scan_artifact_refs` and quoting in `sase-core`

Open the linked `sase-core` repository via `sase repo open sase-core -r "..."`, read its
`AGENTS.md`, and work exclusively in the printed checkout path.

1. **Share kind grammar validation** (`crates/sase_core/src/artifact_ref/mod.rs`):
   - Extract `pub(crate) fn is_valid_kind(kind: &str) -> bool` matching
     `[a-z][a-z0-9_-]*`, and have `validate_kind` delegate to it so parser and scanner
     share one canonical definition.

2. **Enforce kind prefix and delimiter-aware scanning**
   (`crates/sase_core/src/artifact_ref/scanner.rs`):
   - Add `scan_kind_end(text: &str, kind_start: usize) -> Option<usize>`: starting at
     `start + 1`, require an ASCII lowercase starter followed by `[a-z0-9_-]*` and
     immediately followed by `':'`. In `scan_artifact_refs`, skip any `@` that does not
     match `scan_kind_end` (no bogus candidates for `@xxl,...):`, `@xxl):`,
     `@src/app.py:42`, `@~/foo/bar.py:10-20`, `@:foo`, `@123:bar`, or `@FOO:bar`).
   - Add `scan_unquoted_end(text: &str, start: usize) -> usize`: scan forward from
     `start`, stopping at whitespace, `"`, `'`, `` ` ``, `,`, or any unmatched closing
     delimiter `')'`, `']'`, `'}'`, `'>'` while tracking per-delimiter nesting depth for
     `'('`/`')'`, `'['`/`']'`, `'{'`/`'}'`, and `'<'`/`'>'` (preserving balanced
     payloads such as `@plan:a(1).md` and `@file:plans/launch.md+{{ root }}` while
     stopping cleanly before enclosing `,`, `)`, `]`, `}`, `>` in macro calls, alt
     blocks, brackets, and angle brackets).
   - Update `TRAILING_PUNCTUATION` and `trim_candidate_end`:
     - Restrict `TRAILING_PUNCTUATION` to sentence punctuation
       (`&['.', ';', ':', '!', '?']`) so balanced closing delimiters like `@plan:a(1)`
       are not stripped after `scan_unquoted_end` has already stopped at unmatched
       delimiters and `,`.
     - In `trim_candidate_end`, preserve a trailing `:` only when `colon_count == 1`
       (empty `@kind:` payload) or
       `matches!(candidate, "file:default:" | "file:explicit:")`, instead of
       `kind == Some("file") && colon_count == 2`.
   - Update `scan_quoted_candidate`:
     - For an optional unquoted `#fragment` after the closing quote (`kind != "bug"` and
       `text[quote_end..].starts_with('#')`), compute `raw_fragment_end` with
       `scan_unquoted_end(text, quote_end)` and trim trailing `TRAILING_PUNCTUATION`
       from `quote_end + 1..raw_fragment_end` (never stripping `#` itself). Quoted
       payload text inside `"..."` remains untouched (preserving `@plan:"a b.md."`).
   - Update `argument_needs_quoting`:
     - Quote arguments containing whitespace, `"`, `'`, `` ` ``, `,`, or any delimiter
       character `'('`, `')'`, `'['`, `']'`, `'{'`, `'}'`, `'<'`, `'>'`, or ending in
       `TRAILING_PUNCTUATION`, so `quote_artifact_ref_argument` continues to round-trip
       losslessly through `scan_artifact_refs`.
   - Keep `ARTIFACT_REF_PARSE_WIRE_SCHEMA_VERSION` unchanged (wire shape and PyO3
     bindings are unchanged).

3. **Add Rust unit tests** (`crates/sase_core/src/artifact_ref/scanner.rs`,
   `crates/sase_core/src/editor/at_reference.rs`):
   - Non-artifact `@` tokens before `:` / `::` emit zero candidates:
     - `+dev #research_swarm(lead_model=@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra)::`
     - `#foo(model=@xxl)::` and `#foo(model=@xl,note=a:b)`
     - `@src/app.py:42`, `@~/foo/bar.py:10-20`, `@:foo`, `@123:bar`, `@FOO:bar`
   - Mixed model alias + real artifact ref in compact macro args:
     - `#foo(lead_model=@xxl,doc=@plan:foo.md,image=true)::` -> only `@plan:foo.md`
     - `#foo(a=@plan:one.md,b=@plan:two.md)` -> two non-overlapping candidates
     - `#foo(a=@plan:,b=true)` -> `@plan:` (`well_formed = false`, empty payload)
     - `#foo(a=@file:src/a.py)::` -> `@file:src/a.py`
     - `See @file:src/a.py: next` -> `@file:src/a.py`, while `@file:default:` and
       `@file:explicit:` still retain their trailing colon
   - Delimiter boundaries and balanced pairs:
     - `#foo(a=@plan:a(1).md)` -> `@plan:a(1).md`
     - `(@plan:a(1))` -> `@plan:a(1)`
     - `%{fast=@plans:202608/design.md | safe=@plans:202608/other.md}` -> stops before
       `}`
     - `[@file:~/widgets/README.md]` and `<@bead:sase-1ck>` -> stop before `]` / `>`
   - Quoted fragments inside macro calls and prose:
     - `#work(@plans:"quoted payload.md"#L12)` -> `@plans:"quoted payload.md"#L12`
       (`well_formed = true`, `fragment_span = #L12`)
     - `See @plans:"a b.md"#L12.` -> `@plans:"a b.md"#L12` (`well_formed = true`)
   - Extend `quote_artifact_ref_argument_round_trips_through_the_scanner` with `,`, `)`,
     `(1)`, `]`, `}`, `>`, and trailing `:`.
   - In `at_reference.rs`, verify `detect_at_reference_context` returns `None` inside
     `#research_swarm(lead_model=@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra)::`
     and detects `AtReferenceStage::Payload` for `#foo(a=@plan:|,b=true)` and
     `#foo(a=@plan:|)::`.

### 2. Align TUI artifact-ref presentation and add Python tests in `sase`

1. **Reorder `_presentation` in `src/sase/ace/tui/util/artifact_ref_syntax.py`**:
   - Check `known_kinds is None` -> `"neutral"`, then
     `candidate.kind not in known_kinds` -> `"unknown"`, then
     `not candidate.well_formed` -> `"malformed"`, else `"known"`.
   - Known malformed refs (`@plans:`, `@commit:sase@bad`) continue to render as
     `artifact_ref.error`; unknown-kind prose (`@alice: hello`) renders subdued as
     `artifact_ref.unknown` instead of red-underlined error; cold caches stay
     `"neutral"` until warmed.

2. **Add Python regression tests**:
   - `tests/ace/tui/util/test_artifact_ref_syntax.py`:
     - Verify unknown-kind malformed candidate (`@alice:`) yields `["unknown"]` when
       warm and `["neutral"]` when cold (`known_kinds=None`), while known malformed
       (`@plans:`) still yields `["error"]` when warm and `["neutral"]` when cold.
     - Verify `@src/app.py:42` and
       `+dev #research_swarm(lead_model=@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra)::`
       yield zero artifact-ref spans.
   - `tests/ace/tui/widgets/test_prompt_macro_highlight.py`:
     - Verify `PromptTextArea` on
       `+dev #research_swarm(lead_model=@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra)::`
       emits no `artifact_ref.*` highlights and preserves `macro.arg_value` (`@xxl`,
       `codex/gpt-6.3-astra`), `macro.arg_value_bool` (`true`, `true`), `macro.arg_key`,
       `macro.arg_assign`, and `macro.arg_delimiter` (including `)` and `::`).
     - Verify mixed compact args (`#foo(lead_model=@xxl,doc=@plans:a.md,image=true)::`)
       preserve both macro arg highlights for `@xxl`/`true` and known artifact-ref part
       highlights for `@plans:a.md`.
   - `tests/ace/tui/widgets/test_prompt_artifact_ref_highlight.py`:
     - Verify `@alice: hello` highlights as `artifact_ref.unknown` (not
       `artifact_ref.error`) when warm, and `@src/app.py:42` produces no
       `artifact_ref.*` highlights.
   - `tests/macro/test_highlight.py`:
     - Verify `highlight_spans` on
       `+dev #research_swarm(lead_model=@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra)::`
       keeps `macro.arg_value` / `macro.arg_value_bool` intact with no `artifact_ref`
       spans.

3. **Update and inspect affected TUI visual snapshots**:
   - Fixing `#work(@plans:"quoted payload.md"#L12)` (previously red-underlined error)
     and `%{fast=@plans:202608/design.md | safe=@plans:202608/other.md}` (previously
     green payload-colored `}`) improves the committed goldens
     `agents_macro_panel_highlighting_160x50.png` and
     `agents_macro_panel_highlighting_light_160x50.png`.
   - After rebuilding `sase_core_rs` against the edited linked `sase-core` checkout
     (auto- rebuilt by `just`), run targeted visual snapshot maintenance:
     `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_agents_macro.py tests/ace/tui/visual/test_ace_png_snapshots_prompt_highlighting_refs.py`
   - Visually inspect every modified PNG golden directly to confirm
     `#work(@plans:"quoted payload.md"#L12)` now renders with known artifact-ref styling
     (no red error underline), `}` renders as bold purple `alt.delimiter`, and
     `prompt_macro_argument_highlight_{dark,light}_120x40.png` remain unchanged/clean.
   - Prove host-independence by running
     `just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_agents_macro.py tests/ace/tui/visual/test_ace_png_snapshots_prompt_highlighting_refs.py`
     twice (once with `TZ=UTC`) and confirming zero `unstable` nodes.

## Verification

1. **In linked `sase-core`**:
   - Format with `just fmt`.
   - Iterate with `just test -p sase_core artifact_ref` and
     `just test -p sase_core at_reference`.
   - Run the full Rust gate via `sase tool run check` (allow >= 10 min timeout).
2. **In `sase`**:
   - Rebuild/verify via targeted pytest on the modified test files (which triggers
     `_setup` to rebuild `sase_core_rs` from the edited linked `sase-core` checkout).
   - Run the visual snapshot update, direct PNG inspection, and two `--check` runs
     (normal + `TZ=UTC`) as specified above.
   - Run `just fix` and `just check`.
3. **Commit via `/sase_final`**:
   - Declare `commit` decisions for both `sase-core` and `sase` so the host commits
     `sase-core` first and writes its pushed SHA into `sase-core-revision.txt` before
     committing `sase`.
