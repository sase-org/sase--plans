---
tier: tale
title: Finish atomic writer cleanup and concurrency checks
goal:
  Preserve each save across failures, prove readers see complete records, and catch new
  fixed-temp writers in listed functions.
size: medium
proposed_by: bbugyi200.athena.sase-1zk.8
proposed_with: codex/gpt-6.3-astra
bead: sase-1zk.8
status: done
---

- **BEAD:**
  [sase-1zk.8](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1zk/sase-1zk.8.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1zk.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.8.md)
- **COMMITS:**
  - [e56a25d](https://github.com/sase-org/sase/commit/e56a25d632e16726814d3892d333d2d9708b3b9b)
    — fix(atomic): finish writer cleanup verification

# Finish the four atomic writers in sase-1zk.8

Commit `e70e3e9335` is on `origin/master`. It already moved the SDD record, commit
checkpoint, finalizer declaration and file-hook batch writers to a shared `mkstemp`
stream. Keep that implementation and the six synchronized overlap cases. Phase note 1
reports 142 focused passes and eight slow passes. The recorded check
`6d7cbdaa90fa42c35b1db8b3a3933370` ended with `stop_requested` during `test (scoped)`.
It gives no passing verdict.

One coder can finish the remaining work from `plan:202612/unique_atomic_writes.md`. The
fixes below are local to the existing stream, stress tests and lint rule. Honor the
parent plan's final `yj_writer_scope = four_writers` decision. Leave the other writers
and directory helpers to the lander follow-up already in note 1. Keep the Python
filesystem boundary under `decisions:rust-core-required`. Leave memory, Rust, the core
revision pin and all other epic phases unchanged.

## Close the stream on failure and respect the publication boundary

Add regression tests against the landed helper before changing
`src/sase/core/atomic_json.py`. Probes with injected errors found zero stream close
calls on either flush or file fsync failure. A directory close error after replacement
propagated and attempted to unlink the old temp name. For a checkpoint that can report a
lost save after the new bytes are already visible.

- In `_atomic_text_stream`, keep ownership of the raw descriptor until `os.fdopen`
  succeeds. Cover the yielded write, flush and file fsync with the same stream cleanup.
  Close before replacement. On any pre-publication failure, including interruption,
  close owned resources, remove only this invocation's temp and propagate the primary
  error even if cleanup fails. A close failure on an otherwise successful write must
  prevent publication.
- End temp cleanup at successful `os.replace`. Run optional parent sync after that
  boundary. Keep directory open, fsync and close errors best effort in `_fsync_dir`,
  attempting close exactly once for an opened directory. Keep file errors visible.
  Preserve the existing formatting, private mode, parent creation, cache and locking
  behavior, streaming JSON and marker sync defaults.
- Exercise real files under `tmp_path` with targeted faults at descriptor wrapping,
  serialization, flush, file fsync, close and replace. Hold a reference to the stream to
  rule out cleanup by garbage collection. Check the original exception, previous target,
  untouched sibling and absence of leaked temps. Verify successful flush, file sync,
  close, replace and parent sync in that order. Inject directory failures separately and
  assert no unlink after publication. Exercise `checkpoint_save` through this real
  boundary for a warning and `None` before publication and the target path after
  publication. Keep the other writers' exception behavior.

## Prove that readers see whole submitted records

In `tests/test_atomic_writers.py`, `_expected_payloads` is unused and `_parse_target`
discards or invents fields. It accepts an SDD object with only `storage` and a hook
batch with invalid `runs`. The reader also skips `OSError`, and the process start event
can fire before either worker is ready.

- Reuse the tagged fixtures and exact expected bytes from the overlap tests to construct
  complete expected snapshots for each case. Include normalized SDD fields and the full
  checkpoint with its fixed timestamp. Validate the seed, every concurrent read and the
  final JSON. During writes allow the seed or a whole submitted record. After joining
  require a submitted record and reject an unchanged seed. Fail any read on a missing
  file, mixed fields or unexpected tags. Include a negative test with valid JSON that
  combines one SDD record's repo with another's remote URL.
- Use a timed barrier for spawned workers and ensure the reader is running before
  releasing writers. Surface reader errors and check completed calls, child exits and
  every checkpoint return. Use bounded waits and release and join workers in cleanup
  even if an overlap assertion fails. Keep the existing thread barriers, frozen clock
  and checks for distinct complete temp files, unchanged prior target and no leftovers.
  Do not assume which writer wins.

## Count each copied writer inside a function

Read `tools.md` via `/sase_memory_read` before editing `tools/check_shared_utilities`. A
two-site example returns just one finding because `_fixed_tmp_shape` stops at its first
match. The current extra-site test only scans an unlisted file.

1. In `tests/test_check_shared_utilities_tool.py`, use a temporary `REPO_ROOT` and a
   one-entry backlog. Prove one listed site passes, a second matching assignment inside
   the same function fails, another shape is also caught and removing the listed site is
   stale. Keep coverage of unlisted files.
2. Emit one match per qualifying temp assignment with its own location, counting each
   assignment once even with multiple replacement branches. Preserve same-destination
   and function-scope checks, legal shared names, retired names, safe allocations and
   the reasoned def-line pragma. Keep grouping by relative path, function and shape. All
   60 existing entries had one match each on `e70e3e9335`. No broader exceptions are
   needed.

## Verify and close only the assigned phase

Record the failing regression commands on the unchanged implementation and rerun them
after the fixes. Use `/sase_memory_read` for `lint_and_test.md`. Run the following from
the checkout, including any new test modules in the focused run.

```sh
.venv/bin/python -m pytest -q -n0 -m slow tests/test_atomic_writers.py
.venv/bin/python -m pytest -q -n0 tests/test_atomic_writers.py \
  tests/test_commit_workflow_checkpoint.py tests/sdd_store/test_resolution.py \
  tests/test_finalizers_empty_submit_noop.py tests/file_hook_engine/ \
  tests/test_run_agent_runner_completion_helpers.py tests/test_check_shared_utilities_tool.py
.venv/bin/python tools/check_shared_utilities
sase tool run check
```

Require all eight slow cases at 300 writes per worker, totaling 600 process saves and
1,200 thread saves per writer, with zero errors, dropped checkpoints, invalid reads or
leaks. Require a clean shared-utilities scan. Follow `decisions:guarded-recipes`,
`decisions:check-full-is-explicit` and `decisions:global-install-is-human-only`. If the
check escalates with exit 124, use `/sase_monitor` to join that run with
`sase monitor start -J` and the printed run ID. Include verification, evidence and phase
closure in the continuation. Finish staged handoffs through `/sase_final` per
`decisions:handoffs-end-through-host-completion`.

Record before and after commands, observed counts, SHAs and the settled check ID in
`sase bead note sase-1zk.8`. Investigate failures and fix regressions. Record any
failure reproduced identically on the clean base as a separate `PROPOSED FOLLOW-UP:`
note with both results and any existing task ID, then proceed with closure. Use that
prefix for other discoveries. Create no beads. Run `sase bead epic-symbols sase-1zk.8`,
resolve any remaining entries or re-key them to an appropriate open parent or later
phase, and run `sase bead close sase-1zk.8 --note "<verified results>"`. Leave task
`sase-1yj` and epic `sase-1zk` to the lander. Finish through `/sase_final`.
