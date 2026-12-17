---
tier: tale
title: Prevent Antigravity retries after a final declaration or staged handoff
goal:
  Return the first completed answer to the host while retaining bounded retries for
  genuinely unfinished work.
size: medium
proposed_by: bbugyi200.athena.research.72.final.f0
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-17 11:34:20
status: wip
---

# Stop Antigravity from restarting a turn after SASE accepts its declaration

## Incident and goal

On 2026-12-17, `research.72.final` (run `20261217104308`, SASE `c7e9eadf5d`) produced an
answer and then ran a second Antigravity conversation in the same turn. The published
agent is `agent:bbugyi200.athena.research.72.final`. The completed run records explain
the sequence. All times below are UTC.

| Evidence                                                                                       | Observation                                                                                                                                                                                                                         |
| ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `final_submission_attempts.jsonl` and `tool_calls.jsonl`                                       | SASE accepted the first declaration at 16:17:47. The last completed tool in conversation `64d9657e…` was a successful `sase final submit` at step 188.                                                                              |
| `tool_calls_writer_errors.jsonl` and `tool_calls.jsonl`                                        | The parser ignored a `read_file` step in state `ERROR` at 126. At stream close, steps 22, 24 and 126 were recorded as interrupted. The first two were earlier shell calls. These rows do not prove the commands were still running. |
| `tool_calls.jsonl` and `final_submission_attempts.jsonl`                                       | Conversation `f31159e3…` made 22 more calls. SASE accepted another declaration at 16:20:16 for the same context digest (`823b93eb40cb…`) with a different commit message.                                                           |
| `finalizers/progress.jsonl`, `finalizer_result.json` and `sase final status research.72.final` | Finalization began at 16:20:31. One attempt committed and pushed `4d3ab7b2` successfully. Both submissions preceded the host's declaration checks.                                                                                  |

The fault is in automatic provider continuation. Any leftover entry in
`AgyStreamState.pending_tools` yields `stream_pending_run_command` in
`_compute_stream_progress`, even with a substantive answer and later successful tools.
`_classify_agy_no_progress` gives that signal precedence over the answer.
`AgyInvocationMixin.invoke` can then issue a fresh `--print` prompt with
`--- Required Continuation ---` before the host gets control. A synthetic stream through
the current parser and invocation loop reproduced the second call and replacement
answer. A zero continuation budget produced an exception instead. Either the errored
read alone or the two unmatched commands alone triggered it.

**Success means one Antigravity subprocess for that reproduction, preservation of the
original answer and declaration, and normal host verification.** No repair or replay of
the completed research run is needed.

## Changes

1. **Guard the automatic retry in `src/sase/llm_provider/_agy_invocation.py`.** Follow
   the precedent in `muse_provider.py`. Snapshot `final_submission_signature()` from
   `._subprocess` once at invocation entry, before the first subprocess. For a cycle
   classified as no progress, check `staged_handoff_blocks_continuation()` from
   `._wait_guard` first, then compare the current signature with that baseline. Do this
   before checking the retry budget, incrementing it, or building any nudge. Apply it to
   both stream JSON and legacy text or trajectory handling, after the usual tool
   capture.

   | State at the retry decision                               | Behavior                                                                                                                                                                            |
   | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | Malformed staged record                                   | Propagate the existing guard's `LLMInvocationError`. Never prepare a second handoff.                                                                                                |
   | Valid staged handoff, including one without a declaration | Return through the normal result path. The host settles finalizers and adopts the stage.                                                                                            |
   | Non-null submission signature new or changed since entry  | Return through the same path, including at a zero or exhausted budget. The host owns any further validation or recovery.                                                            |
   | No stage and no fresh submission                          | Retain the existing bounded retry, nudge and exhaustion error. An unchanged old file, a context read, a rejected attempt or a missing artifacts directory cannot suppress recovery. |

   Preserve the current cycle's response exactly once, existing interrupt fragments and
   accumulated usage (`None` for text mode). A clean exit with empty stdout and a stage
   or fresh submission also returns control without inventing an answer. Keep explicit
   user interrupts, nonzero exits and failed stream results with no answer on their
   existing paths. Reuse `log_wait_guard` for a bounded reason and cycle when a retry is
   suppressed, distinguishing the stage from the fresh declaration. Keep prompts,
   commands and manifest contents out of this log.

   The signature only inhibits automatic restarts. Never infer acceptance from tool
   output, validate or rewrite declarations in the adapter, or bypass `_invoke.py` and
   the host's live checks. Preserve the host's ability to replace stale submissions and
   run explicit declaration recovery.

2. **Close errored stream tools accurately.** In `_subprocess_agy_stream_state.py` and
   `_subprocess_agy_stream_events.py`, recognize terminal tool state `ERROR` alongside
   `DONE`. Use the existing result writer and force a failure even without a populated
   `tool_info.error`. Preserve the tool ID, normalized input, duration and bounded error
   detail when available. Synthesize the use row if the start was missing, as for
   `DONE`. Remove that ID from pending tools so it cannot generate a second, interrupted
   result at EOF. Keep unknown-state diagnostics and the interrupted rows for genuinely
   unmatched starts. Update the parser comment in `_subprocess_agy_stream.py`.

   Keep the existing conservative recovery for unresolved calls when no completion
   evidence exists. A successful result string alone cannot prove that a background
   command finished. Fixing only the error parser would leave steps 22 and 24 able to
   replay this incident.

3. **Document the exception** in the existing print-mode recovery and structured
   artifacts sections of `docs/reference/providers/agy.md`. Explain which stream events
   settle a tool, when SASE still retries and when the host takes over. Follow
   `docs_writing.md` via `/sase_memory_read`.

## Regression checks

Use temporary artifact directories and synthetic provider events. No live model,
research checkout, real declaration or real handoff is needed.

- Start with a failing test in a collected `tests/llm_provider/test_agy_*.py` module.
  Feed the real stream parser two unmatched `ACTIVE` commands, a `read_file` with
  `ACTIVE` then `ERROR`, and a later successful tool. Atomically create the test
  submission file during the first fake cycle, then return a successful result with
  distinctive text and usage. Assert one launch, no continuation prompt, the original
  result and usage, unchanged submission bytes, one guard record and exactly two
  interrupted rows. Also reproduce with only an unmatched command so the parser fix
  cannot mask the retry bug.
- Test new and atomically replaced submissions, valid stage alone, malformed stage, a
  zero budget, empty stdout and the legacy fallback. Include a real first retry followed
  by acceptance to check accumulated usage. Follow `test_muse_wait_guard.py` for
  isolated stage and submission fixtures.
- Prove that an unchanged pre-existing submission and a rejected attempt still allow
  bounded recovery. Keep coverage of genuine pending work, exhaustion, clean responses,
  user interrupts, nonzero exit and exit-zero failed results.
- In isolation exercise `ERROR` with and without `ACTIVE` and with and without error
  detail. Assert a single failed result, no unknown-state diagnostic for `ERROR`, no
  phantom pending work and no extra call after a completed answer. Keep an unknown-state
  control. If adding tests to the private stream test modules, export them through
  `test_agy_stream.py` so pytest collects them.
- Run the focused Antigravity provider, stream, trajectory and no-progress tests plus
  any new module, then `sase tool run check` per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`.

## Scope and governing decisions

Keep this change local to the Antigravity Python adapter, tests and reference page.
Provider process control and event normalization follow
`decisions:adapters-normalize-harnesses` and `decisions:single-turn-agents`. Finalizer
authority and post-settlement handoff adoption remain governed by
`decisions:host-owned-completion` and `decisions:handoffs-end-through-host-completion`.
The existing host signals suffice. No shared domain rule, Rust binding or revision pin
changes are needed under `decisions:rust-core-required`.
