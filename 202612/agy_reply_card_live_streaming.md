---
tier: epic
title: Live Reply-card streaming for Antigravity (agy) runs
goal: 'A running agy agent, Gemini 4 Neon included, shows live progress on the Agents
  tab while it works: thinking summaries every few seconds and the streamed answer
  in the Reply card, plus live tool-call rows and token usage. Today the card says
  "Waiting for agent response..." until exit. The returned answer must stay clean,
  with no thoughts mixed in.

  '
decisions:
  thought_cap:
    ask: How long may one agy thinking summary be in the Reply card (full text always
      kept in codex_thinking.jsonl)?
    choices:
      cap: Thoughts over ~900 chars stop at a paragraph or sentence boundary with
        an ellipsis
      full: Every thought shows verbatim; rare 4 KiB thoughts dominate the chat view
    default: cap
    why: ~900 chars is the p75 Neon thought length, so most thoughts still show verbatim
    answer: cap
phases:
- id: stream
  title: agy stream-json subprocess parser
  depends_on: []
  size: medium
  description: 'stream: switch AgyProvider to `agy --output-format stream-json` on
    agy >= 1.1.15 (text fallback below) and parse init/step_update/result into live
    reply deltas, live tool_calls.jsonl rows, usage.json, run metadata, salvage, error
    mapping, and stream-derived structural no-progress, with fixture, unit, and synthetic
    live tests.'
- id: reader
  title: Plain-reader burst buffering fix
  depends_on: []
  size: small
  description: 'reader: replace stream_process_output''s select() plus buffered readline()
    loop with bounded descriptor reads so every line of a multi-line burst reaches
    live_reply.md immediately, with a burst regression test.'
- id: thoughts
  title: Display-only agy thinking tail
  depends_on:
  - stream
  size: medium
  description: 'thoughts: add a fail-soft AgyThinkingTail over brain/<conversation_id>/.system_generated/logs/transcript.jsonl,
    bound from the stream''s init event, writing deduplicated blockquoted thought
    chunks to live_reply.md and raw rows to codex_thinking.jsonl, never into the returned
    answer; unit, synthetic, and one real-agy acceptance check.'
- id: docs
  title: agy streaming docs refresh and follow-ups
  depends_on:
  - stream
  - thoughts
  size: small
  description: 'docs: replace the stale agy plain-stdout and no-stream-json claims
    in provider and TUI reference docs with the stream-json and thinking-tail contract,
    then record the out-of-scope items as PROPOSED FOLLOW-UP notes.'
proposed_by: bbugyi200.athena.1ip
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-01 15:03:47
status: done
bead_id: sase-1w3
---

- **PROMPT:** [prompts/202612/agy_reply_card_live_streaming.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/agy_reply_card_live_streaming.md)
- **BEAD:** [sase-1w3](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1w3/README.md)

# Plan: Live Reply-card streaming for Antigravity (agy) runs

## Context

The screencast `~/tmp/screencasts/20261201_135303.mp4` shows `research.73.gem` (`agy` /
`gemini-4-neon-xhigh`, 18m29s into a run) with its Reply card stuck on
`Waiting for agent response...`. Its peers `research.73.grk` and `research.73.mus`,
running in the same session, stream normally. The consolidated research report
`research:202612/agy_neon_reply_card_live_streaming/agy_neon_reply_card_live_streaming.md`
found that **the TUI is healthy**. The card renders `live_reply.md`, and that file
stayed empty for about 23m44s; the 3.7 KiB final answer then arrived in one 7-second
burst at exit. Three causes stack, all in the provider layer:

1. **Text mode.** `AgyProvider.invoke` (`src/sase/llm_provider/agy.py`) runs
   `agy --print-timeout 24h --model <m> --dangerously-skip-permissions --add-dir <ws> --print <prompt>`
   without `--output-format`, so stdout carries only visible assistant text. agy has
   shipped `--output-format stream-json` since 1.1.8. agy 1.5.21 is installed (checked
   again on athena while planning). The module docstring and
   `docs/reference/providers/agy.md` still say no JSON mode exists.
2. **Neon emits almost no intermediate text.** Only 1 of the run's 63 planner steps had
   visible text, and that was the final answer. 48 steps carried **thinking summaries**,
   arriving every 17 s (median). stream-json never includes thinking, even with
   `showThinking`. Antigravity's per-conversation
   `brain/<conversation_id>/.system_generated/logs/transcript.jsonl` does: it is
   append-only JSONL, flushed when each step finishes.
3. **The tool scraper is pinned off.** `_SUPPORTED_AGY_TRAJECTORY_VERSIONS = {"1.0.10"}`
   in `_subprocess_agy.py`, so no `tool_calls.jsonl` is written. This is open bug
   `sase-15o`, and its remediation option (b) is exactly this plan's `stream` phase.

The research also reproduced a separate defect in the plain reader
(`_subprocess_plain.stream_process_output`). It did not cause this silence.

Facts checked against the tree at `550d2d5db0`:

- `stream_json_lines(process, handler, suppress_output, *, on_tick=...)` lives in
  `_subprocess_stream.py`.
- The display-only log-tail precedent is `MuseCommentaryTail`
  (`_muse_commentary_tail.py`), wired through `_MuseStreamState.commentary_tail` in
  `_subprocess_muse.py`.
- The Reply card renders each `live_reply.md` chunk as Markdown under a timestamp
  divider (`_live_reply_follow._snapshot_renderables`).
- Claude and Codex both write the shared thinking artifact through
  `open_codex_thinking_file()` (`codex_thinking.jsonl`).
- Real transcript `PLANNER_RESPONSE` records have these keys: `step_index`, `source`,
  `type`, `status`, `created_at`, `model`, `input_tokens`, `cache_read_tokens`,
  `output_tokens`, `thinking`, `tool_calls`, `content`, plus `truncated_fields` on some
  records. A June-2026 agy build wrote `step_index` as a string (`"27"`). The current
  build writes an int. **Accept both.**
- The research probes recorded these stream-json shapes:

  ```json
  {"event":"init","conversation_id":"…","init":{"model":"gemini-4-neon-low","cwd":"…","tools":["…"]}}
  {"event":"step_update","step_update":{"step_index":1,"state":"ACTIVE","step_type":"agent_response","text_delta":"I am startin"}}
  {"event":"step_update","step_update":{"step_index":1,"state":"DONE","step_type":"agent_response","text_delta":"\n","duration_seconds":3.9,"usage":{"input_tokens":11491,"output_tokens":170,"thinking_tokens":110,"cache_read_tokens":0,"total_tokens":11661}}}
  {"event":"step_update","step_update":{"step_index":2,"state":"ACTIVE","step_type":"tool","tool_name":"run_command","tool_info":{"name":"run_command","parameters":{"CommandLine":"echo probe-ok"}}}}
  {"event":"step_update","step_update":{"step_index":2,"state":"DONE","step_type":"tool","tool_name":"run_command","duration_seconds":3.88,"tool_info":{"name":"run_command","parameters":{"…":"…"},"output":"…Command exited with code 0.\n\nCommand output:\nprobe-ok\r\n"}}}
  {"event":"result","result":{"conversation_id":"…","status":"SUCCESS","response":"…","duration_seconds":12.99,"num_turns":1,"usage":{"input_tokens":16020,"output_tokens":260,"thinking_tokens":144,"cache_read_tokens":19136,"total_tokens":16280}}}
  ```

  The stream's `step_index` equals the transcript's `step_index`. A tool's `ACTIVE`
  event arrives as soon as the command starts. Parallel tool calls arrive as several
  `ACTIVE` events before their `DONE`s. `result.response` joins the text of every
  `agent_response` step. Upstream issue antigravity-cli#902 notes that long, tool-heavy
  turns can end `CANCELED` with an empty `response`.

## Governing decisions and boundaries

- `decisions:adapters-normalize-harnesses`: all normalization stays inside the agy
  adapter under `src/sase/llm_provider/`. Do not ask the model to narrate; that pollutes
  `result.response`.
- `decisions:rust-core-required` and the Rust core boundary: subprocess I/O, NDJSON
  parsing, and tailing a provider-private log are process and filesystem side effects,
  and every sibling provider parser lives in Python. The cross-frontend contract is the
  existing artifact files. None of them change shape: `live_reply.md`,
  `live_reply_timestamps.jsonl`, `tool_calls.jsonl`, `usage.json`, `run_metadata.json`,
  `codex_thinking.jsonl`. **No `sase-core` or TUI change is needed.**
- `decisions:single-turn-agents`: keep the one-shot `agy --print` process. Neither
  `agy acp` nor long-lived `--input-format stream-json` sessions are in scope.
- No feature flag. The text-mode branch is a CLI capability gate, needed because agy
  below 1.1.15 has no safe stream-json. It works like the existing trajectory version
  allowlist and is not a user toggle. `sase/memory/sase_flags.md` does not require a
  flag here.
- Verification is `just check` through the `lint_and_test` memory recipe
  (`decisions:check-full-is-explicit`). No real agy calls in automated tests.
- No memory note states anything this plan makes false, so there is no memory change.

## Out of scope

The `docs` phase records these as `PROPOSED FOLLOW-UP:` notes:

- A provider-neutral Reply-card empty state ("N tool calls · last: `run_command …` (12 s
  ago)") for agents with tool rows but no reply text yet. Once thoughts flow, this is
  polish.
- An `agy acp` spike. ACP is the only documented mid-thought stream, but it conflicts
  with the single-turn process model today.
- `--input-format stream-json` stdin prompt delivery, which would lift the 120 KiB argv
  guard. Wait until upstream documents the stdin message schema.
- agy `--effort` support. `sase-1st` already tracks it; do not duplicate it.
- Deleting the SQLite trajectory extractor. It stays for the text-mode fallback.

## Phase `stream`: agy stream-json subprocess parser

### Mode selection (`agy.py`)

- Choose the mode from the cached `_agy_version(agy_bin)` in `_subprocess_agy.py`.
  Expose it under a public name; do not import a private helper across modules. Compare
  versions numerically, as tuples:
  - **≥ 1.1.15 → stream-json.** 1.1.8 introduced the format; 1.1.15 fixed non-ASCII
    delta corruption.
  - **A parseable version below 1.1.15 → today's text path, unchanged.** That means
    `stream_process_output(..., clean_ansi=True)` plus the guarded SQLite trajectory
    extractor and `analyze_agy_turn_progress`.
  - **Unknown or unparseable version → stream-json.** Every live install is far past the
    floor, and a failed probe usually means the binary is missing, which fails at
    `Popen` anyway.
- Stream-mode argv inserts `--output-format stream-json` after `--add-dir <ws>` and
  before the effort and extra-arg splices. `--print <prompt>` stays last; existing tests
  assert `argv[-2] == "--print"`.
- Keep these unchanged:
  - `NO_COLOR=1` and `TERM=dumb`
  - `--dangerously-skip-permissions`, `--add-dir`, and `--print-timeout`
  - the interrupt monitor and `start_completion_watchdog(process, runtime="agy")`
  - the print-mode directive wrapper and the argv-size guard
  - interrupt and no-progress continuation prompts
- Stream mode **must not** call `prepare_agy_tool_call_extraction`,
  `append_agy_tool_call_events`, or `analyze_agy_turn_progress`, because that would
  duplicate rows. It also ignores `SASE_AGY_TOOL_TRAJECTORY_VERSION_ALLOWLIST`.
- Restructure `_run_subprocess` and `invoke` so one cycle returns a small dataclass:
  content, stderr, return code, usage totals, conversation id, and
  `AgyTurnProgress | None`. Text mode fills only the fields it has.
  - Accumulate usage across interrupt and no-progress cycles into `InvokeResult.usage`,
    as Qwen does.
  - Return `usage=None` only in text mode.
- Rewrite the module docstring and the `invoke` docstring. Neither should claim that agy
  lacks a machine-readable stream.

### Parser (`src/sase/llm_provider/_subprocess_agy_stream.py`, new)

Add `stream_and_parse_agy_json_output(process, suppress_output, *, cwd)` and build it on
`stream_json_lines`, following `_subprocess_muse.py`:

- Keep the event vocabulary in constants at the top of the module.
- Keep a mutable `_AgyStreamState` with an optional `on_tick` hook and a slot for the
  `thoughts` phase's tail. Shape it like `_MuseStreamState.commentary_tail`, so that
  phase can attach a tail without reworking the loop.
- Open and close the live-reply files the way the Muse parser does.

| Event                                                   | Handling                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `init`                                                  | Read the top-level `conversation_id` and `init.model`. Call `write_run_metadata_artifact({"runtime": "agy", "agy_conversation_id": …, "model_id": …})`. Keep the id for tool ids.                                                                                                                                                                                                                                                                                                                                                   |
| `step_update`, `agent_response`, non-empty `text_delta` | `append_stream_delta(text, …, new_chunk=(state.open_step != step_index))`, so `ACTIVE` and `DONE` fragments of one step coalesce into one timestamped chunk and each step opens its own. Add `step_index` to `state.text_steps`; the `thoughts` phase uses that set for dedup. Append the text to a salvage buffer.                                                                                                                                                                                                                 |
| `step_update`, `agent_response`, `DONE`                 | Close the open chunk if this step owns it. Keep per-step `usage` only as a fallback for when no `result` arrives.                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `step_update`, `tool`, `ACTIVE`                         | Append a `ToolUse` row (`pending`) built with `base_stream_tool_call_record("agy", "ToolUse", "pending", source="stream", tool_name=<display name>, tool_use_id=f"{conversation_id}:{step_index}", session_id=conversation_id, cwd=cwd)`. Set `tool_input_summary` to `summarize_tool_input(display_name, normalized_params)`. Track the call as pending.                                                                                                                                                                           |
| `step_update`, `tool`, `DONE`                           | Append the matching `ToolResult`. Status is `failure` when `tool_info.error` is set, or when a `run_command` output says `Command exited with code N` with N ≠ 0; otherwise `success`. Set `duration_ms` from `duration_seconds` and summarize the response with `summarize_tool_response` from `output` or `error`. If `DONE` arrives with no earlier `ACTIVE`, write the `ToolUse` row first.                                                                                                                                     |
| `result`                                                | Use `response` as the cycle's content. Map `usage` into the shared keys: `input_tokens`; `output_tokens`; `cache_read_tokens` → `cache_read_input_tokens`; `cache_creation_input_tokens` = 0. Write it with `write_usage_artifact`. If `status != "SUCCESS"` or `finished_reason` is abnormal, add the diagnostic `[agy] result <status>: <error / finished_reason>`. If no `text_delta` streamed at all and `response` is non-empty, write `response` as one closed chunk. Never re-append `response` over deltas already written. |
| Other `step_type` values (`user_input`, unknown)        | Ignore. Keep a count for diagnostics.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Bad JSON or unknown `event`                             | Call `record_stdout_json_decode_diagnostic("agy", …)` and write a bounded schema diagnostic (cap it like Muse's `_MAX_SCHEMA_DIAGNOSTICS`). Never raise.                                                                                                                                                                                                                                                                                                                                                                            |

**Content resolution and salvage**

- Prefer `result.response`.
- If `result` is missing, or its `response` is empty or missing, return the streamed
  deltas joined in arrival order. A missing `result` also records an
  `agy_missing_result_event` diagnostic. This covers upstream #902.
- If **no** JSON event parsed but stdout had non-empty lines, the CLI ignored the flag
  (a misdetected version). Return the raw stdout text, write it to `live_reply.md`, and
  record one diagnostic.

**Error mapping**

- Preserve agy's exit code. When it is non-zero, put the diagnostics into stderr
  (`append_error_events`).
- Exit 0 with a failed `result.status` and no answer text is a failure. `invoke` raises
  `subprocess.CalledProcessError`, and its stderr includes the status and the error
  text. That keeps `llm_default_retry_config` patterns (`RESOURCE_EXHAUSTED`,
  `UNAVAILABLE`, …) and usage-limit patterns (`individual quota reached…`) matching.
- If a real failure cannot be provoked, fixture-test the shape.

**Structural progress (replaces the 1.0.10 SQLite diff in stream mode)**

- Count the tool uses the stream starts.
- If the last tool started is a `run_command` with no `DONE` before `result` or EOF,
  return `AgyTurnProgress(no_progress=True, reason="stream_pending_run_command")`.
- With at least one tool and none pending, return
  `AgyTurnProgress(no_progress=False, reason="stream_progress")`.
- With **zero tools, return `None`**, so `_classify_agy_no_progress` falls back to
  today's text heuristic. Do not reuse the 1.0.10 rule that zero tool steps means no
  progress. It would force continuations on tool-less one-shot prompts, and because the
  extractor has been off since 1.0.10, the text heuristic is today's effective behavior.
- When the stream closes, first compute progress. Then append `interrupted` `ToolResult`
  rows for any of this stream's still-pending tools, matching
  `finalize_pending_tool_calls`'s record shape. This keeps an interrupt or continuation
  cycle from leaving dangling `wait` rows in the Tools lane.

**Tool-input normalization**

- Stream parameters are PascalCase (`CommandLine`, `AbsolutePath`, …), mixed with agy
  meta keys (`toolAction`, `toolSummary`).
- Extend the alias tables in `_tool_call_agy.py` with the PascalCase spellings, such as
  `CommandLine` → `command` and `AbsolutePath`/`TargetFile` → `file_path`, plus the
  search and directory keys the fixture shows.
- Drop the meta keys from summarized input.
- Expose the display-name map and the input normalizer publicly, so the trajectory path
  and the stream path share one normalizer.
- Take the tool vocabulary from the captured fixture.

### Fixtures and tests

- **Capture one real fixture** with the installed agy. Use a cheap model (for example
  `gemini-4-neon-low`) and a tiny prompt that runs two or three commands, with a
  parallel pair if the model obliges.
  - Sanitize ids and paths, then save the NDJSON as
    `tests/llm_provider/fixtures/agy_stream_json_<version>.jsonl`, following the Muse
    fixtures.
  - From the same run, also save the sanitized
    `brain/<id>/.system_generated/logs/transcript.jsonl` as
    `tests/llm_provider/fixtures/agy_transcript_<version>.jsonl` for the `thoughts`
    phase.
- **Unit tests:**
  - init metadata
  - per-step delta coalescing, and separate chunks for separate steps
  - tool `ACTIVE`/`DONE` rows (ids, display names, input summary, durations, failure
    status)
  - parallel tools; `DONE` with no `ACTIVE`
  - result usage mapping; failed `status`, including the raise on exit 0
  - missing `result` and empty `response` salvage; plain-text salvage
  - bad JSON and unknown events never raise and are capped
  - a non-ASCII delta split across reads
  - stream-close interrupted rows
  - progress: pending `run_command` → continuation; completed tools → accepted; zero
    tools → text heuristic
- **Mode-selection tests:**
  - ≥ 1.1.15 → stream argv.
  - < 1.1.15 → today's text argv and the SQLite path.
  - Unknown → stream.
  - Clear `_agy_version`'s `lru_cache` between tests.
- **Update existing tests** that patch `sase.llm_provider.agy.stream_process_output` or
  run fake agy scripts. Fake CLIs must now handle `--version` and emit NDJSON, or pin an
  old version on purpose. The tests include:
  - `tests/llm_provider/test_agy_provider_core.py`
  - `test_agy_no_progress.py`
  - `test_agy_artifacts.py`
  - `tests/test_llm_provider_effort_invocation.py`
  - `tests/test_file_references_invoke.py`
  - `tests/ace/tui/llm_calls/test_reader_agy.py`: its docstrings claim agy streams plain
    stdout. Keep its assertion that the reader has no agy-specific branch.
- **Synthetic live acceptance test (no real agy):**
  - A fake agy Python script prints `init`, a tool `ACTIVE`, and a text delta, then
    blocks until a release file appears.
  - Assert that `live_reply.md` and `tool_calls.jsonl` already hold that content
    **before** release, which proves it was written before the process exits.
  - Then release the script and assert the final content.
  - Bound every wait with a timeout.

## Phase `reader`: plain-reader burst buffering fix

**Defect.** `stream_process_output` (`_subprocess_plain.py`) calls `select()`, then one
buffered `TextIOWrapper.readline()` per ready stream. When a child writes several lines
in one write, all but the first stay in Python's buffer, where `select` cannot see them,
until the next OS write or until exit.

**Fix**

- Read at the descriptor level instead: bounded `os.read` plus an incremental UTF-8
  decoder (`errors="replace"`).
- Reuse or factor out the `_JsonlPipe` machinery in `_subprocess_stream.py` rather than
  writing a third reader.
- Dispatch each complete stdout line to `_handle_stdout_line` at once, and stderr text
  as it arrives. Flush an unterminated final line at EOF.
- Preserve all of the following:
  - `clean_ansi`
  - paragraph-boundary timestamps
  - console printing
  - PTY `EIO`-as-EOF
  - the watchdog and teardown path (`teardown_stall_for`, `drain_reaped_streams`,
    `settle_teardown_stall`)
  - the `(stdout, stderr, return_code)` return value
- Callers after `stream` lands: the `fakey` provider, agy's below-floor text fallback,
  and the public `sase.llm_provider.stream_process_output` export.

**Tests**

- Regression test: a child writes `"a\nb\nc\n"` in one write, then blocks on a release
  file. Assert that all three lines are in `live_reply.md` before release.
- Existing tests in `tests/llm_provider/test_subprocess.py`,
  `tests/test_subprocess_timestamps.py`, and
  `tests/llm_provider/test_completion_watchdog_streams.py` keep passing.

This phase does not touch agy files, so it runs in parallel with `stream`.

## Phase `thoughts`: display-only agy thinking tail

### Tail (`src/sase/llm_provider/_agy_thinking_tail.py`, new)

Model it closely on `_muse_commentary_tail.py`. The class is
`AgyThinkingTail(conversation_id, on_thought, *, agy_home=None, clock=None)`, and its
public `tick()`, `drain()`, and `finish()` never raise.

**Path.** The transcript is
`<agy_home>/brain/<conversation_id>/.system_generated/logs/transcript.jsonl`. `agy_home`
resolves in this order: `SASE_AGY_HOME` → `ANTIGRAVITY_HOME` → `AGY_HOME` →
`~/.gemini/antigravity-cli`. Factor a shared `agy_home_dir()` helper that
`_agy_conversations_dir` also uses. Until the file appears, look for it at most once per
second.

**Reading**

- Use a binary, unbuffered handle and bounded reads of 1 MiB.
- Split on newlines, and skip oversize lines the way the Muse tail does.
- Before calling `json.loads`, prefilter for `b"PLANNER_RESPONSE"` and `b"thinking"`.
- `tick()` is rate-limited to every 0.25 s.

**Acceptance.** Emit a record only when all of these hold:

- `type == "PLANNER_RESPONSE"`.
- `thinking` is a non-empty string.
- `content` is empty or missing.
- `step_index` is an int or a digit string.
- `step_index` is not yet seen and not in the stream's `text_steps`.

Deduplicate by `step_index`.

**Fail-soft.** Any of these disables the tail for the rest of the cycle:

- read errors
- a malformed record
- an unexpected exception
- no transcript found by `finish()`

Each failure writes at most one `agy_thinking_tail_unavailable` collector diagnostic
(with a `cause` field), and the stream's output is unaffected.

### Wiring (`_subprocess_agy_stream.py`)

- On `init`, when a live-reply file is open, create the tail for that cycle's
  conversation id. Each interrupt or no-progress cycle is a new `agy` process with a new
  conversation, so it gets its own tail.
- `stream_json_lines(..., on_tick=state.tick)` forwards to `tail.tick()`.
- Call `tail.drain()` before any text delta that opens a new chunk, and before handling
  `result`, so `live_reply.md` stays chronological.
- Call `tail.finish()` after the stream ends and before the live files close.

**Writing a thought**

- Each accepted thought becomes one **closed** `live_reply.md` chunk, written with the
  Muse `_append_closed_live_reply_chunk` pattern (timestamp, separator, text, then
  close).
- Format it as a Markdown blockquote: prefix every line with `> ` and keep the model's
  own bold heading.

> [!decision] thought_cap = cap A thought body longer than ~900 chars is cut at the last
> paragraph boundary, or else the last sentence boundary, before the cap, and ends with
> `…`. The raw row keeps the full text.

> [!decision] thought_cap = full No truncation: the whole thought goes into the chunk.

- Also append the raw row `{"text": <thinking>, "timestamp": <created_at or now>}` to
  `codex_thinking.jsonl` through `open_codex_thinking_file()`. This is the shared
  thinking artifact Claude and Codex already write. A short `following_action` taken
  from the record's first tool call is optional.
- **Display-only rule.** Thoughts never enter any of these:
  - `InvokeResult.content` or `response.md`
  - salvage buffers
  - no-progress classification
  - usage
  - host finalizers

### Tests and acceptance

- **Tail unit tests:**
  - incremental reads that split a line
  - dedup; int and string `step_index`
  - skipping steps with content, and steps already in `text_steps`
  - prefilter; oversize lines
  - the missing-file diagnostic fires once at `finish`, and the malformed-record
    diagnostic fires once
  - `tick`, `drain`, and `finish` never raise after the tail disables itself
  - the truncation rule
- **Integration test** with the `stream` phase's NDJSON and transcript fixtures:
  - thought chunks interleave chronologically before the final answer
  - returned content excludes thoughts
  - `codex_thinking.jsonl` rows are written
  - a missing transcript leaves stream output intact
- **Synthetic live test:**
  - Point `SASE_AGY_HOME` at a temp dir. A fake agy prints `init`, appends a thinking
    `PLANNER_RESPONSE` line to the transcript under that dir, then blocks until
    released.
  - Assert that the blockquoted thought is in `live_reply.md` before release.
- **One real acceptance run (manual).** Record the evidence as a note on the phase bead.
  - Call `AgyProvider().invoke` with `SASE_ARTIFACTS_DIR` set to a temp dir, on a task
    of two or three tools.
  - Try `gemini-4-neon-low` first. If it emits no thinking, use `gemini-4-neon-xhigh`.
  - Confirm that thought chunks and tool rows appear while the process is still running
    (compare their timestamps with the exit time) and that `usage.json` exists.
  - Confirm that the returned content is only the final answer.
  - Note the observed latency to the first thought.

## Phase `docs`: agy streaming docs refresh and follow-ups

1. Read the `docs_writing` memory first.
2. In `docs/reference/providers/agy.md`, replace the "Structured Artifacts Parity Gap"
   section with the new contract:
   - stream-json at agy ≥ 1.1.15, with the text fallback below
   - live `tool_calls.jsonl` rows with `source="stream"`
   - `usage.json` and the `run_metadata.json` keys
   - the display-only, fail-soft thinking tail over the private `transcript.jsonl`, and
     the `codex_thinking.jsonl` rows
   - the rule that thoughts never enter the returned answer

   Update any capability rows or tables under `docs/reference/providers/` that still
   claim agy lacks usage, tool calls, or thinking.

3. Update the agy paragraph near line 60 of `docs/reference/tui/agents-deck-panels.md`.
4. Grep `docs/` and `src/sase/llm_provider/` for leftover claims such as "plain-stdout",
   "no stream-json", or "does not document a machine-readable", and fix them.
5. Append `PROPOSED FOLLOW-UP:` notes to this phase's bead for each item under
   [Out of scope](#out-of-scope), except `--effort`, which `sase-1st` already covers.

## Landing notes

- The `stream` phase delivers remediation option (b) of open bug `sase-15o`. The land
  agent should close `sase-15o` with a note citing the landed `stream` commit.
- Expected result on a run like `research.73.gem`:
  - About 2 s after launch, `init` records the conversation id and arms the tail.
  - From the first finished planner step on, blockquoted thought summaries fill the
    Reply card at roughly a 17 s median cadence.
  - The Tools lane updates live, and `usage.json` exists.
  - The final answer streams into its own chunk, and `response.md` holds only that
    answer.
