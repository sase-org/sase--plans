---
tier: tale
title: Fix Gemini reply streaming leading blockquote markers
goal:
  Stream Antigravity (agy) thinking chunks to live_reply.md as clean, trimmed plain text
  without synthetic `> ` prefixes or trailing blank quote lines, while keeping raw
  thinking intact in codex_thinking.jsonl and updating docs and tests.
size: small
proposed_by: bbugyi200.athena.1nt
proposed_with: agy/gemini-4-neon-xhigh
create_time: 2026-12-17 12:35:56
status: wip
---

# Plan: Fix Antigravity (Gemini) reply streaming by removing leading `>` prefixes

## Context

Task `^fix-gemini-reply` in `~/bob/sase.md` (with screenshot `img/20261217_122249.png`
of a live `AGY(gemini-4-neon-xhigh)` run) reports that every timestamped chunk in the
TUI `AGENT REPLY` card starts with a literal `> ` prefix and ends with two bare `>`
lines:

```text
── 12:21:24 ────────────────────────────────────────────────
> Task requirements point toward resolving `^fix-just-install-2` ...
plan via dedicated project structuring tools, ...
>
>
```

### Root cause

Inspection of the codebase and 5,044 real `agy` `transcript.jsonl` `PLANNER_RESPONSE`
rows across Gemini models (including the exact run shown in the screenshot) confirms two
compounding causes in SASE's own Antigravity streaming layer:

1. **Synthetic blockquote prefixing in SASE:** Antigravity's `transcript.jsonl`
   `thinking` strings do not start with `>` (5,043 of 5,044 real rows have no leading
   `>` anywhere; the sole exception is an author-written Markdown callout inside a
   thought). Instead, `_append_agy_thought()` in
   `src/sase/llm_provider/_subprocess_agy_stream_events.py` explicitly prepends `> ` to
   every line:
   ```python
   display_text = truncate_agy_thinking(text)
   blockquote = "\n".join(f"> {line}" for line in display_text.split("\n"))
   ```
   Because the ACE TUI Reply card renders `live_reply.md` chunks through
   `lazy_renderable(..., "markdown")`
   (`src/sase/ace/tui/widgets/prompt_panel/_live_reply_follow.py` and
   `src/sase/ace/tui/widgets/prompt_panel/_agent_display_prompt_render.py`), which wraps
   Rich `Syntax(..., FRONTMATTER_MARKDOWN_LEXER, theme="monokai", word_wrap=True)`
   rather than a rendered blockquote widget, those `> ` markers appear literally in
   column 0 (and do not repeat on soft-wrapped continuation lines).
2. **Untrimmed trailing newlines in `truncate_agy_thinking()`:** 100% of real Gemini
   `thinking` rows (5,044 / 5,044) end with trailing newlines (`\n\n`).
   `truncate_agy_thinking()` in `src/sase/llm_provider/_agy_thinking_tail.py` returns
   `text` verbatim whenever `len(text) <= cap` without stripping surrounding whitespace.
   Splitting on `"\n"` then produced two empty trailing elements, rendering as two bare
   `>` lines below every chunk—and when `len(text)` exceeded `cap` solely because of
   trailing newlines, triggered unnecessary truncation.

By contrast, every other provider (`claude`, `codex`, `grok`, and `muse`'s
`MuseCommentaryTail`, which calls `text.strip()` in
`src/sase/llm_provider/_muse_commentary_tail.py` and writes plain text chunks via
`src/sase/llm_provider/_subprocess_muse.py`) writes clean, unprefixed chunks to
`live_reply.md`.

Do **not** regex-strip `>` in the TUI renderer or from raw model text: genuine Markdown
blockquotes written by a model in a reply or thought should stay intact. Removing SASE's
own synthetic `> ` injection and trimming surrounding whitespace fixes the defect at its
single producer for all consumers (ACE live Reply card, untimestamped `live_reply.md`
fallbacks, console output when `suppress_output=False`, and `sase chats`).

### Governing decisions

- `decisions:rust-core-required` — Subprocess streaming, display-only transcript
  tailing, and provider-specific `live_reply.md` formatting live in the Python provider
  adapter layer (`src/sase/llm_provider/`), not `sase-core`. No Rust core changes are
  required.
- `decisions:check-full-is-explicit` — Verification uses focused `pytest` runs and
  `just check` (never `just check-full`).

## Changes

### 1. Trim surrounding whitespace in `truncate_agy_thinking()`

File: `src/sase/llm_provider/_agy_thinking_tail.py`

- At the start of
  `truncate_agy_thinking(text: str, cap: int = _DISPLAY_THOUGHT_CAP) -> str`, normalize
  `cleaned = text.strip()`.
- Perform the `len(cleaned) <= cap` check, prefix slice, paragraph/sentence boundary
  search, and fallback slice against `cleaned` instead of raw `text`.
- Behavior guarantees:
  - Trailing `\n\n` (present on real Gemini thoughts) is stripped before display,
    preventing extra blank lines in `live_reply.md` and console output.
  - Internal paragraph breaks (`\n\n` between paragraphs) remain intact when
    `len(cleaned) <= cap`.
  - A thought whose trimmed length is `<= cap` is not falsely truncated just because raw
    `text` had trailing newlines.
  - Whitespace-only input returns `""`.
- Leave `AgyThinkingTail._maybe_emit()` unchanged so `on_thought` continues receiving
  the complete raw `thinking` string for `codex_thinking.jsonl`.

### 2. Stop prefixing thought chunks with `> ` in `_append_agy_thought()`

File: `src/sase/llm_provider/_subprocess_agy_stream_events.py`

- In `_append_agy_thought(text: str, timestamp: str, state: AgyStreamState) -> None`:
  - Remove `blockquote = "\n".join(f"> {line}" for line in display_text.split("\n"))`.
  - When `display_text` is non-empty, call `close_delta_chunk(state)`, pass
    `display_text` directly to `append_stream_delta(..., new_chunk=True)`, and keep the
    `if not state.suppress_output: print(flush=True)` line closer.
  - Preserve the existing `codex_thinking.jsonl` write unchanged
    (`json.dumps({"text": text, "timestamp": timestamp}) + "\n"`), keeping full raw
    thought text in `codex_thinking.jsonl`.
  - Preserve all display-only invariants: thoughts never enter `state.streamed_deltas`,
    `InvokeResult.content`, `response.md`, salvage buffers, usage, or no-progress
    classification.
- Note: `_subprocess_agy_stream_events.py` is currently 499 lines; replacing the
  `blockquote = ...` line with the `if display_text:` guard keeps the file at 499 lines
  (within the 500-line `toobig` limit).

### 3. Update reference documentation

File: `docs/reference/providers/agy.md`

- Per `docs_writing.md` (behavior change of an existing feature updates its Reference
  page), update the sentence under `### Structured Artifacts` (line 192):
  - Change `"Each eligible summary appears as a blockquote chunk in `live_reply.md`;"`
    to describe it accurately as a plain timestamped chunk in `live_reply.md` (no `> `
    blockquote prefix), while keeping the ~900-character display cap and full-text
    `codex_thinking.jsonl` description intact.
- No memory notes under `sase/memory/` mention agy thought blockquotes, so no memory
  edits are needed.

### 4. Update and expand tests

1. **`tests/llm_provider/test_agy_thinking_tail.py`**
   - Keep existing boundary assertions in
     `test_display_truncation_prefers_paragraph_then_sentence_boundaries`.
   - Add unit tests covering surrounding-whitespace stripping in
     `truncate_agy_thinking`:
     - Strips trailing `\n\n` on short single-paragraph thoughts (`"Short.\n\n"` ->
       `"Short."`).
     - Preserves internal `\n\n` paragraph breaks while stripping leading/trailing
       whitespace (`"  Para 1.\n\nPara 2.\n\n"` -> `"Para 1.\n\nPara 2."`).
     - Does not falsely truncate when `len(text.strip()) <= cap < len(text)`
       (`"A" * 15 + "\n\n"` with `cap=15` -> `"A" * 15`).
     - Returns `""` for whitespace-only input.

2. **`tests/llm_provider/_agy_stream_provider_tests.py` and
   `tests/llm_provider/test_agy_stream.py`**
   - Update `test_fixture_thinking_interleaves_before_answer_and_stays_display_only`:
     - Assert
       `live_reply.index("**First thought**\nCheck the command result.") < live_reply.index("Ran all three commands")`
       and `"Second thought." in live_reply`.
     - Assert `"> **First thought**" not in live_reply` and
       `"> Second thought." not in live_reply`.
     - Keep assertions that returned `content` excludes thoughts and
       `codex_thinking.jsonl` retains raw rows.
   - Update `test_synthetic_live_thought_is_written_before_process_release`:
     - Wait on `"**Checking the result**"` in `live.read_text()` (instead of
       `"> **Checking the result**"`) and assert
       `"> **Checking the result**" not in live.read_text()`.
   - Add a focused regression test in `tests/llm_provider/_agy_stream_provider_tests.py`
     (and **import + re-export it in `tests/llm_provider/test_agy_stream.py`**,
     including `__all__`, because pytest collects `test_agy_stream.py` rather than the
     `_`-prefixed helper module):
     - Feed realistic Gemini `PLANNER_RESPONSE` thoughts ending in `\n\n` (one
       single-paragraph, one multi-paragraph, and one containing an intentional
       author-written Markdown quote line `"Note:\n> quoted\n\n"`).
     - Assert `live_reply.md` writes unprefixed chunks separated by single `\n\n`
       boundaries with no synthetic `> ` prefixes and no trailing bare `>` lines, while
       preserving the intentional `> quoted` line.
     - Assert `live_reply_timestamps.jsonl` byte offsets slice cleanly to each chunk.
     - Assert `codex_thinking.jsonl` still stores the full unmodified `thinking` strings
       (including trailing `\n\n`).

## Verification

1. Run focused unit and integration tests:
   ```bash
   uv run pytest tests/llm_provider/test_agy_thinking_tail.py tests/llm_provider/test_agy_stream.py
   ```
2. Run `just fix` if formatting changes are needed, then run the standard verification
   gate (`decisions:check-full-is-explicit`):
   ```bash
   sase tool run check
   ```
3. Confirm `just symvision` / lint checks in `check` pass (specifically confirming
   `_subprocess_agy_stream_events.py` stays within `toobig` limits and any new test
   added to `_agy_stream_provider_tests.py` is re-exported in `test_agy_stream.py`).
