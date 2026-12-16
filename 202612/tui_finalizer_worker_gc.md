---
tier: tale
title: Release the prompt finalizer worker before the next refresh
goal:
  Prevent pooled threads from retaining completed finalizer results and verify the fix
  under eight-worker xdist load.
size: medium
proposed_by: bbugyi200.athena.sase-1zk.5
proposed_with: codex/gpt-6.3-astra
bead: sase-1zk.5
status: done
---

- **PARENT:**
  [202612/master_gate_green_codex_cliff_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)
- **BEAD:**
  [sase-1zk.5](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1zk/sase-1zk.5.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1zk.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.5.md)
- **COMMITS:**
  - [e5950cc](https://github.com/sase-org/sase/commit/e5950cc8bd9a404a09aa1eda6f0a02826e0b5d83)
    — fix(tui): release prompt-finalizers worker from the pool thread

# Release the prompt finalizer worker before the next refresh

Implement phase `sase-1zk.5` of `plan:202612/master_gate_green_codex_cliff_round.md`.
The approved `v2_fix_shape = source_first` decision applies. Fix `sase-1v2` at the
prompt worker boundary. Include `sase-1vx` only with evidence of the same cause. One
developer can make and test this localized Python TUI change. Leave the Rust core and
pin alone under `decisions:rust-core-required`.

## Evidence on the clean base

Commit `5db9dbf33b` already waits for the prompt widget to apply its startup inventory.
On `68dbe1a9b2`, the widget retains rows and availability. Textual 8.0.1 retains the
wrapper on the worker. In particular, the synchronous callable branch in
`Worker._run_threaded` sets `active_worker` inside the pooled thread without resetting
it. The other assignment in `Worker._run` runs in the asyncio task. Resetting a variable
in the UI task cannot clear the pool thread's binding.

I reproduced this using the real inventory mixin on a Textual test app with one executor
thread. Two requests made one off-thread build. After successful event delivery, the
inflight flag was false, the thread still reported `prompt-finalizers`, and weak
references to the worker and result survived collection. Reusing that thread for a
second Textual worker inside SAVEALL released exactly one
`FinalizerInventoryWorkerResult` and zero `Strip` or `FIFOCache` objects.

## Regression and fix

1. Read `ace.md`, `tui.md`, `tui_perf.md` and `lint_and_test.md` via `sase memory read`.
   Recheck the current tree and phase notes. Add a deterministic regression in
   `tests/ace/tui/widgets/test_finalizer_inventory.py` and run it on the original
   implementation first. Use an isolated event loop with a one-thread default executor
   and a minimal real Textual host. Exercise `_schedule_finalizer_inventory_load` and
   route `Worker.StateChanged` through `_prompt_worker_hook`. Stub only the catalog
   build with a known entry and record the executing thread. Signal delivery from the
   handler and let the message pump settle. Keep the host alive throughout.
2. Read the pool's baseline and post-delivery worker identity with
   `loop.run_in_executor(None, ...)` on that same thread. A probe using
   `asyncio.to_thread` would mask the leak by copying the caller's context. Return only
   identifiers and keep only weak references to the finished worker and result. Assert
   one build for coalesced requests, off-UI execution, correct rows and availability,
   cleared inflight state, restored pool binding and collectability before reuse. Use
   `measure_cycle_garbage_async` with `warmup=0, repeat=1` around a subsequent trivial
   `thread=True` Textual worker to check that reuse releases zero finalizer result
   wrappers. Avoid retaining workers via mocks, event lists or local variables. Close
   the isolated loop and executor after the sample.
3. In `src/sase/ace/tui/widgets/_file_completion_workers_directives.py`, pass a
   zero-argument async callable to `self.run_worker` for `prompt-finalizers` with the
   default async mode. Have it return `await asyncio.to_thread(task)`. Keep the complete
   synchronous task, including the lazy import, catalog build, failure handling and row
   conversion, off the UI thread. The copied context scopes the worker binding to the
   call and restores the executor's previous context even on error. This follows the
   existing prompt jump pattern and avoids patching Textual globally. Preserve the
   worker name, group, override, coalescing, cancellation, error and current-menu
   behavior. Keep the existing result type and event delivery.
4. Update the cold-worker test's scheduling expectation for the async callable and await
   the captured callable in the catalog builder test. Keep all existing call counts,
   result and menu assertions. Cover a failing builder and verify that the pool is clean
   and the unavailable result is applied. Update any stale comments about the launch
   mode. Leave drain deadlines, payload checks, `_sase_garbage` and the GC helpers
   intact. No exclusion is needed.

## Distinguish the countdown failure

Run `tests/ace/tui/test_countdown_tick_gc.py` under load alongside the warmup test. Its
measured repaint is synchronous. A green rerun or a matching time window alone cannot
establish causality. If it fails, inspect the collected objects before cleanup with
temporary diagnostics. Check for Strip cache self-references, correlate worker and
result identities with pool reuse, and trace the actual retaining path. Compare
controlled reuse with and without the fix. In a synthetic control, 74 unguarded
full-width Strip divides alone produced 518 FIFO caches, so the counts are ambiguous.
Only address a demonstrated instance of the same pin, with its own regression. Otherwise
leave countdown behavior and assertions unchanged and append
`PROPOSED FOLLOW-UP: sase-1vx ...` with evidence to `sase-1zk.5`. Remove all temporary
diagnostics.

## Verification and phase evidence

Run the complete finalizer inventory and completion tests, Textual cycle guard tests and
both GC files. For loaded proof, use a verify monitor with a follow-up to inspect the
logs, finish verification and record evidence. Use 20 separate xdist invocations.
`--dist=each` runs both nodes on every worker so all eight workers do real TUI work.
Respect the suite gate.

```sh
set -eu
for i in $(seq 1 20)
do
    echo "GC run $i of 20"
    .venv/bin/python -m pytest -n 8 --dist=each -q --tb=short --durations=2 \
        tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads \
        tests/ace/tui/test_countdown_tick_gc.py::test_countdown_tick_repaint_leaves_no_strip_or_fifocache_garbage
done
```

Require 20 clean runs on the final change for every claimed fix. Investigate failures
and report all attempts. If the independent countdown issue interrupts the loop, retain
that evidence and run the full 20 iterations for warmup alone with the same eight-way
load. Run `sase tool run check` per `decisions:guarded-recipes` and
`decisions:check-full-is-explicit`. Keep CI and global installations unchanged
(`decisions:ci-two-speed-split`, `decisions:global-install-is-human-only`). Follow
`decisions:handoffs-end-through-host-completion` for monitor handoffs.

Record before/after commands, SHAs available at verification, actual worker and run
counts, check ID and countdown findings via `sase bead note sase-1zk.5`. Record any
unrelated identical clean-base failures as `PROPOSED FOLLOW-UP:` with their existing
task IDs. Run `sase bead epic-symbols sase-1zk.5` again and resolve or re-key any
remaining entries to an open owner. Then close only `sase-1zk.5` with
`sase bead close sase-1zk.5 --note "<verified evidence>"`. Leave task and ancestor
closure to the epic lander. Create no beads and edit no memory.
