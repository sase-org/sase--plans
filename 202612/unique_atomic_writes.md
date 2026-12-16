---
tier: tale
title: Prevent temp file collisions in four atomic writers
goal:
  Concurrent SDD, checkpoint, declaration and file-hook saves each publish complete JSON
  without collisions, and lint rejects new copies.
size: medium
proposed_by: bbugyi200.athena.sase-1zk.8
proposed_with: codex/gpt-6.3-astra
bead: sase-1zk.8
status: done
---

- **PARENT:**
  [202612/master_gate_green_codex_cliff_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)
- **BEAD:**
  [sase-1zk.8](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1zk/sase-1zk.8.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1zk.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.8.md)
- **COMMITS:**
  - [e70e3e9](https://github.com/sase-org/sase/commit/e70e3e933547e4eecaf2ec50ba43072dc8e1e37a)
    — feat(atomic): give each concurrent writer its own temp file

# Give each concurrent write its own temporary file

Complete phase `atomic-writers` of `sase-1zk` on **sase-1zk.8**, covering the four
collisions in `sase-1yj`. The approved `yj_writer_scope = four_writers` limits this
change to one shared file operation, four callers, tests and a lint guard. One coder can
implement and verify these together. The phase had no earlier work notes and all five
unsafe naming expressions remain at `a398a1fb05`. Keep the other epic decisions in
force. Leave memory, other writers, service behavior and the Rust pin alone. This is
Python filesystem I/O under `decisions:rust-core-required`.

## What a successful save means

Today two processes can open the same SDD or checkpoint temp. Threads can do the same to
declaration and file-hook temps because they share a PID. One replace consumes the
other's source, and an open descriptor can still change the published inode. The
checkpoint hides the collision behind a warning and returns `None`. Even the shared
helper can repeat a PID and clock tick.

Each successful call must publish exactly its own complete snapshot once. Another writer
can immediately replace that snapshot. Readers may see any complete winner. Keep the
existing last-replacement-wins behavior, locks, schemas, error reporting and cache
invalidation. There is no need for a new lock, retry loop, merge policy or stale-file
sweep.

## Reproduce before the fix

Add `tests/test_atomic_writers.py` first. Drive the actual four entry points below with
tagged payloads in isolated `tmp_path` directories. Use a valid positive `separate_repo`
SDD record (see `tests/sdd_store/test_resolution.py`), a checkpoint with stable
`created_at` and a per-call payload, and distinct JSON objects for declarations and
batches. Keep the file-hook helper callable so the claim lock and hook side effects
cannot serialize this test.

- Force overlap deterministically with two threads. Pause both at the real replacement
  boundary using a destination-filtered wrapper around `os.replace` and a timed barrier.
  This also catches `Path.replace`. Collect both source paths and contents before
  letting the real replacements run. Require distinct siblings with the expected
  per-writer bytes and an intact old target while paused. Surface exceptions and all
  return values. Include the shared text and JSON paths with `time.time_ns` held
  constant to expose the clock collision even when the host has a fine clock.
- Stress **each** of the four writers on one destination per case with both two spawned
  processes and four threads. Use top-level workers, a shared start barrier, bounded
  waits, worker cleanup and explicit result/exit checks. Seed the target, read it during
  contention and after completion, and compare parsed content against whole submitted
  payloads. Count successful calls, including an exact path return for every checkpoint.
  Require zero exceptions, zero dropped saves, zero partial or mixed reads and no leaked
  temps. Avoid sleeps and assertions about which worker wins. See
  `tests/history/test_atomic_json_writes.py` for spawn and reader patterns.
- Keep normal pytest runs bounded. Parametrize the stress tests with a small default and
  a 300-iteration case per worker marked `pytest.mark.slow`. Run both sets against
  unmodified production code first. The first verification command below selects the
  slow cases. Record commands, revision, counts and failures. The original bead saw
  278/600 SDD failures, 265/600 dropped checkpoints and 580/1200 and 722/1200 errors for
  declarations and hooks. The synchronized regression should fail even when the stress
  rates vary.

## Consolidate publication

In `src/sase/core/atomic_json.py`, replace `_atomic_tmp_path` and the two duplicated
publication blocks with one private stdlib-only context manager that yields a UTF-8 text
stream. Use it from `write_text_atomic` and `write_json_value_atomic`. Keep the latter's
streaming `json.dump(..., indent=2, sort_keys=True)` without a trailing newline, and
keep `write_json_marker_atomic` delegating through it. The paused dump test in
`tests/test_run_agent_runner_completion_helpers.py` must still exercise real
publication.

1. Create parents where the caller already does. Allocate with
   `tempfile.mkstemp(dir=path.parent, prefix=f".{path.name}.", suffix=".tmp")`. Use the
   returned descriptor directly with `os.fdopen`. Keep its private mode, avoid
   process-wide umask changes, and close the descriptor even if wrapping it fails.
   Document the resulting owner-only permissions and check for callers that depend on
   wider access before landing.
2. Finish writing, flush, fsync the file, close, then `os.replace` onto the destination.
   On any pre-publication failure, remove only this call's temp, preserve the previous
   target and re-raise the original error. Do not unlink the old temp name after a
   successful replace.
3. For the four persistent records, also sync the parent after replacement. Keep that
   step opt-in for existing marker callers. Use a private directory helper with the
   best-effort policy of `src/sase/notification_gates/durability.py::fsync_dir`, closing
   the directory descriptor in all cases. An unsupported directory sync after
   publication must not report a missing save. File fsync and replace errors still
   propagate. Test ordering, cleanup on serialization, file fsync and replace errors,
   preservation of an existing destination, and the directory failure policy.

Route these four paths through `write_text_atomic` with their existing JSON formatting.
Small keyword options for parent creation and directory sync can preserve caller
differences without duplicating the write protocol.

| Caller under `src/sase/`          | Contract                                                                                                                                                                                                                                                               |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sdd/_store_records.py`           | In `_write_sdd_store_record`, retain coercion, materialization checks, sorted two-space `_record_to_json` output plus newline, and the normalized return. Invalidate record and identity caches after success. Test via `write_sdd_store_record`.                      |
| `workflows/commit/checkpoint.py`  | In `checkpoint_save`, serialize `dataclasses.asdict(cp)` with default JSON formatting, no newline. Preserve default path selection, explicit-path parent requirements, string return and warning plus `None` on genuine `OSError`. Let serialization errors propagate. |
| `finalizers/declaration_store.py` | Retain the exported `write_text_atomic` interface used by manifest and recovery code as a thin delegate. Keep `write_json_atomic` sorted and indented with its final newline. Keep exceptions and declaration locking unchanged.                                       |
| `file_hooks/runner.py`            | Make `_atomic_write_json` a thin formatting delegate for all claim, progress and completion writes. Preserve sorted two-space JSON plus newline, existing parent requirement and exception flow.                                                                       |

In `tests/test_commit_workflow_checkpoint.py`, change the old fixed-sibling test to
verify a pre-existing `commit_state.json.tmp` sentinel is **untouched**, the target is
complete and the writer's own temp is gone. Replace the `checkpoint.open` mock with an
injected failure at the new I/O boundary. Assert the warning, `None`, target
preservation or absence and cleanup. Check round trips and exact formatting for each
adapter.

## Guard new copies without migrating the backlog

Read `tools.md` via `/sase_memory_read` before editing `tools/check_shared_utilities`.
Only `_atomic_tmp_path` disappears entirely and has no other definitions in the scanned
roots. Add it to `RETIRED_NAMES` with guidance to use `sase.core.atomic_json`. Keep
`write_text_atomic`, `write_json_atomic` and `_atomic_write_json` legal. The last is
also used by safe `mkstemp` writers in `llm_provider`.

- Include `.tmp` in `PARSE_MARKERS`. In the existing function checks, detect the four
  original AST patterns under arbitrary function and variable names. Match a
  destination-derived fixed or PID-only temp assignment (`target + ".tmp"`, `with_name`,
  `with_suffix`), a write through that local and `os.replace(local, target)` or
  `local.replace(target)` in the same scope. Inspect `try` and `with` bodies without
  combining nested functions. Require the same destination. Exclude unique allocations
  and unrelated renames. Reuse the existing reasoned pragma and diagnostic paths.
- Identical shapes already exist outside scope, for example in `finalizers/plan.py` and
  `workflows/commit/hook_utils.py`. For actual remaining matches only, record a narrow,
  reviewable list in the tool keyed by relative path, function and matched shape with
  occurrence count. Include no migrated sites. Fail on extra occurrences, even in an
  existing file, and test that removed sites must leave the list. Avoid whole-file
  exemptions or edits to deferred writers. Tie this list to the long-tail follow-up.
- Extend `tests/test_check_shared_utilities_tool.py` with all four old snippets, a
  renamed copy, legitimate same-name functions, safe temps, unrelated replacements, the
  prefilter, pragma and backlog cases. Keep the repository scan green and the diagnostic
  actionable.

## Verify and finish only this phase

Run the synchronized tests and all eight stress cases again at 300 writes per worker.
Each writer must complete 600 process saves and 1,200 thread saves. Run the focused
suite and the actual shared-utilities lint gate, then the guarded check. Read
`lint_and_test.md` via `/sase_memory_read` before finishing.

```sh
.venv/bin/python -m pytest -q -n0 -m slow tests/test_atomic_writers.py
.venv/bin/python -m pytest -q -n0 tests/test_atomic_writers.py \
  tests/test_commit_workflow_checkpoint.py tests/sdd_store/test_resolution.py \
  tests/test_finalizers_empty_submit_noop.py tests/file_hook_engine/ \
  tests/test_run_agent_runner_completion_helpers.py tests/test_check_shared_utilities_tool.py
.venv/bin/python tools/check_shared_utilities
sase tool run check
```

This exercises the shared-utilities step used by `just lint` and the scoped verification
required by `decisions:guarded-recipes` and `decisions:check-full-is-explicit`. Leave
full CI to its normal schedule under `decisions:ci-two-speed-split`. No global install
per `decisions:global-install-is-human-only`.

Record the before/after commands, counts, available SHAs and check run ID with
`sase bead note sase-1zk.8`. Leave a `PROPOSED FOLLOW-UP:` note for the lander to
consolidate the remaining writers and directory sync helpers and shrink the lint
exceptions. Use the same prefix for any other discoveries, including failures reproduced
identically on the clean base with evidence and an existing task ID if known. Such
failures do not block closure. Create no beads. Run `sase bead epic-symbols sase-1zk.8`,
resolve or re-key any entries to an open epic or later phase, then close only
`sase-1zk.8` with `sase bead close sase-1zk.8 --note "<verified results>"`. Leave
`sase-1yj` and the parent to the lander. Finish through `/sase_final` under
`decisions:handoffs-end-through-host-completion`.
