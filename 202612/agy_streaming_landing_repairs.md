---
tier: tale
title: Repair agy stream salvage and teardown, then close sase-1w3
goal:
  Preserve salvage output and usage through EOF and watchdog teardown, verify the epic,
  and complete its closeout.
size: medium
proposed_by: bbugyi200.athena.sase-1w3.land
proposed_with: codex/gpt-6-astra
bead: sase-1w3
status: done
---

- **PARENT:**
  [202612/agy_reply_card_live_streaming.md](https://github.com/sase-org/sase--plans/blob/main/202612/agy_reply_card_live_streaming.md)
- **BEAD:**
  [sase-1w3](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1w3/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1w3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w3.land.md)
- **COMMITS:**
  - [650adbf](https://github.com/sase-org/sase/commit/650adbf3db8f2b7887a7fda2aa770d2cbb2f3984)
    — fix(agy): preserve salvage, usage, and decoder state through teardown

# Finish the agy streaming landing

Repair three reproduced regressions in epic `sase-1w3`, then finish its landing in this
same coding turn. This is bounded provider I/O work for one agent. The epic must remain
open until these repairs and verification are complete.

## Context already verified

Read `plan:202612/agy_reply_card_live_streaming.md` through `sase artifact read` and
`sase bead read sase-1w3 -r "Need the landing audit and follow-up outcomes"`. The
original plan's four phases are closed. Its selected decision remains
`thought_cap = cap`: display approximately 900 characters, retain full raw thought text,
and never include thoughts in returned answers, usage, or progress classification.

The lander reviewed every phase note and the source/commits:

- `359628c4bb`: descriptor-based plain reader.
- `034684b79e`: stream-json parser, capability gate, tool normalization, and usage.
- `d022b4a3e5`: display-only thinking tail.
- `5c1291d83d`: provider and TUI reference documentation.

At audit, HEAD and freshly fetched `origin/master` were `5c1291d83d`. There were no
non-epic commits since the first epic commit, nor since its starting tree `550d2d5db0`.
The 38 tests in `test_agy_stream.py`, `test_agy_thinking_tail.py`, `test_subprocess.py`,
and `test_subprocess_utf8_decode.py` pass, including both synthetic live tests. Phase
`sase-1w3.3` records a real Neon-low run with tool rows at 6.6 seconds, a raw thought at
6.8 seconds before exit, and the clean final answer `Acceptance complete.`. Retain that
evidence; no paid provider run belongs in automated tests.

The original epic has no `parent_bead`. `sase bead epic-symbols sase-1w3` found no
entries at audit. Recheck both facts before closeout.

## Governing decisions

- `decisions:adapters-normalize-harnesses`: normalize agy inside its adapter.
- `decisions:rust-core-required`: these repairs concern subprocess/file I/O and the
  existing artifact contract, so stay in the Python provider adapters. Do not add
  backend domain rules or change artifact schemas.
- `decisions:single-turn-agents`: preserve the one-shot process and bounded teardown; no
  ACP session or persistent input transport.
- `decisions:check-full-is-explicit`: verify through `sase tool run check`, which runs
  `just check`. Do not run `just check-full`.

## 1. Resolve salvage before closing its output files

In `src/sase/llm_provider/_subprocess_agy_stream.py`, `stream_and_parse_agy_json_output`
closes `live_reply_file` and `timestamps_file` in `finally`, then calls
`_resolve_agy_content`. The plain-stdout fallback in that resolver writes through those
closed handles. Reproduced by a real Python child that prints `plain answer\n` with
`SASE_ARTIFACTS_DIR` pointing at a temporary directory: the parser raises
`ValueError: I/O operation on closed file`.

Resolve and publish salvage while the output handles are still open; retain
exception-safe closure and final thinking-tail drain. Preserve authoritative
`result.response`, delta salvage, and bounded diagnostics. Add a real-subprocess
regression with artifacts enabled that asserts returned plain text, live reply,
timestamp row, and the flag-ignored diagnostic. The existing test named
`test_missing_result_salvage_and_plain_text_salvage` only exercises JSON deltas; its
name is not evidence for the plain-text branch. Cover empty-result delta salvage as
well.

## 2. Retain fallback usage when the result event never arrives

The parser accumulates step usage into `state.fallback_usage`, but copies that into
`state.usage_totals` only inside `_handle_result`. With no result event, returned usage
and `usage.json` are all zero. Reproduced with one DONE `agent_response` event
containing `text_delta="done"` and usage `input_tokens=7`, `output_tokens=3`,
`cache_read_tokens=2`, followed by EOF.

Finalize fallback usage at EOF when no authoritative result usage exists. Count per-step
completion usage once and keep result totals authoritative so the fallback cannot double
count them. Verify the returned cycle usage and artifact for missing-result,
result-without-usage, and result-with-usage cases. Also cover the promised
provider-level accumulation across continuation cycles and the exit-zero failed-result
exception with its retry/usage-limit error text; the current tests only check the
parser's stderr for that failure.

## 3. Preserve decoded fragments across plain-reader watchdog teardown

In `src/sase/llm_provider/_subprocess_plain.py`, the normal loop reads through
`JsonlPipe`, but the reaped-process branch switches to `drain_reaped_streams`, which
reads the original `TextIOWrapper`. The descriptor decoder's pending tail and partial
UTF-8 bytes are no longer consumed or finalized.

The lander reproduced this deterministically with a real child that writes
`b"partial reply"` and blocks on stdin. After `JsonlPipe.feed` consumes the bytes,
arrange the next `os.read` to register a settled `TeardownStall`, terminate and wait for
that child, then raise `BlockingIOError`. The next main-loop pass enters the teardown
branch. Current result: empty stdout and return code zero. Expected: `partial reply`
survives in returned stdout and `live_reply.md`.

Keep reading and finalizing through the same descriptor/decoder state on normal EOF and
watchdog teardown. Reuse the bounded settlement approach in `stream_json_lines`, or
factor a small shared helper; do not switch back to a text wrapper after raw reads
begin. Preserve stderr, ANSI cleaning, paragraph timestamps, PTY EIO-as-EOF, the grace
bound for inherited pipes, and `settle_teardown_stall` return-code semantics. Remove the
old drain helper only if no production consumers remain. Add deterministic regression
coverage for a buffered unterminated line and UTF-8 split across the transition. Retain
existing watchdog tests including shielded descendants.

## 4. Verify and finish this epic's landing

Recheck commits landed after `5c1291d83d` and integrate any relevant changes. Run the
focused provider tests above plus
`tests/llm_provider/test_completion_watchdog_streams.py`,
`tests/test_subprocess_timestamps.py`, agy provider/no-progress/artifact tests, and
relevant TUI artifact-reader tests. Run formatting and `sase tool run check` per the
`lint_and_test` memory. Fix epic-caused failures; use recorded triage evidence for
unrelated failures rather than expanding this plan. Do not broaden to `check-full`.

The lander has finished follow-up triage. Carry every disposition in the epic's landing
notes into its close note: formatter duplicate `sase-1ui`; canary symptom corroboration
`sase-1t4`; new expired-date CI task `sase-1w5`; new socket path CI task `sase-1w6`;
Reply-card feature `sase-1w7`; and the deliberately declined ACP, undocumented stdin
transport, and premature SQLite-removal proposals. These independent tasks do not block
this epic.

After confirming live stream tool rows and structural progress still bypass the legacy
version allowlist, close linked bug `sase-15o` normally with a note citing stream commit
`034684b79e` and the verified replacement behavior, as required by the original plan.
Record any newly discovered out-of-scope work through `/sase_new_task`; epic-caused
issues remain here.

The final step is **this epic's closeout**, not a handoff back to a land agent:

1. Re-read `sase-1w3` and every descendant's scope/notes, inspect the original linked
   plan and readiness, and confirm the three repairs and the selected thought cap.
   Record all follow-up dispositions in the close note.
2. Run `sase bead epic-symbols sase-1w3`. Resolve every listed symbol by wiring,
   privatizing, deleting, or documenting a real non-test consumer; re-key only when a
   still-open later bead truly needs the exemption. Read `symvision` memory before such
   edits.
3. Run
   `sase bead close sase-1w3 --note "<verification of all phases, repairs, decisions, drift review, tests, and every follow-up outcome>"`.
   If refused, complete the named outstanding work and retry normally. Never force
   merely to succeed and never force a successful nested landing.
4. Run `just symvision` to confirm the whitelist is clean.
5. Use `/sase_repo` to open `plans`, then set `status: done` in the frontmatter of
   `202612/agy_reply_card_live_streaming.md` under the printed checkout. Use audited
   artifact reads for its content and include this edited repo in the final declaration.
6. Re-read `sase-1w3` for its parent link. The audited epic has no parent, so finish
   normally. If a parent has been added, stop to inspect its scope and record the
   unexpected relationship rather than closing it blindly.

Do these steps in the same turn as the final repairs. No step requires the repair
commit's SHA, a push, or subsequent CI; the host commits after `/sase_final`. Submit the
required final declaration for all edited repositories.
