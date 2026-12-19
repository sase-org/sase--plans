---
tier: tale
title: Prioritize user-initiated SASE updates in apollo-rustc-wrapper
goal:
  Ensure user-initiated SASE updates finish promptly on Apollo without starving behind
  agent compiles.
size: medium
decisions:
  in_flight_overlap:
    ask:
      Should a user-initiated SASE update overlap one in-flight compile when
      MemAvailable >= 20 GiB?
    choices:
      overlap_with_headroom:
        Allow one overlap with at least 20 GiB available, otherwise wait for the current
        compile
      strict_serial: Keep one heavy rustc at a time and wait for the current compile
    default: overlap_with_headroom
    why:
      An observed release build took over seven minutes with more than 20 GiB available.
    answer: overlap_with_headroom
proposed_by: bbugyi200.athena.1or--review
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 13:40:48
status: wip
---

# Prioritize User-Initiated SASE Updates in `apollo-rustc-wrapper`

## Problem and scope

The Bob task `^fix-apollo-rustc` asks for user-initiated SASE updates to take priority
because pending agent launches wait for the update. The 2026-12-19 screenshot
`img/20261219_115609.png` shows the comprehensive update running
`just rust-dev-install-uv-tool` and reporting `waiting for compile slot` on `sase_core`
through 1,740 seconds. Earlier investigation on Apollo found 12–37 minute rebuild steps,
including contention with a release build lasting over seven minutes at about 2.8 GiB
RSS with over 20 GiB available. That observation motivates the overlap choice. It does
not establish a peak memory bound on this 31.3 GiB host with no swap and earlyoom
active.

The Apollo Cargo config in linked `chezmoi` points to `~/bin/apollo-rustc-wrapper`. The
wrapper admits `bob_cli`, `sase_core`, `sase_core_rs` and `sase_gateway` through one
exclusive `compile.lock` with `MemAvailable` floors of 13 GiB for codegen and 7 GiB for
metadata. Every waiter retries a nonblocking flock every five seconds. A later arrival
can win every time, regardless of who needs the build.

`src/sase/dev_update/execute.py` holds the code-swap writer lock through merge and
reconciliation. On a cache miss the update can compete for the slot four times, for
`sase_core`, `sase_gateway`, `sase_core_rs` and a second `sase_core` for the LSP. Even a
priority queue alone would leave observed gaps of 0.2–15 seconds between units for a
multi-minute agent compile to start. Agent `_setup` can run a release `rust-install`. A
detached prebuild can also continue into its LSP build after an update begins.

Keep the wrapper standalone (`python3 -I`, standard library) and Apollo-only. Preserve
the existing crate and probe filters, bypasses, exact argv, Cargo jobserver descriptors,
stdout, compiler exit status and memory floors. Keep SASE changes to subprocess
environments, the existing prebuild cancellation probe, tests and docs. Leave the Cargo
config, target layout, profiles, code-swap protocol and other hosts' wrappers unchanged.

## Governing decisions

- `decisions:global-install-is-human-only` governs `just install` and
  `just install-dev`. Keep their guard and reasoned bypass intact. An agent or monitor
  gets no automatic priority boost, including during a bypassed install.
- `decisions:rust-core-required` leaves process orchestration here. The host-specific
  queue belongs in the existing chezmoi wrapper.
- Follow `decisions:guarded-recipes` and `decisions:check-full-is-explicit` for
  verification, and `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion` for commits and rollout.

## 1. Identify update builds and reserve short gaps

Use `/sase_repo` to run `sase repo open chezmoi -r "Implement Apollo rustc priority"`.
Read its `AGENTS.md` and edit `home/bin/executable_apollo-rustc-wrapper` there.

### Detect the active writer without taking its lock

Mirror the read-only probe in `src/sase/core/code_swap_epoch.py` and the holder formats
in `src/sase/dev_update/code_swap_lock.py` and `tools/_sase_install_run.py`. Read
`locks/code-swap-v2.lock` under expanded `SASE_HOME` (default `~/.sase`). Allow
`APOLLO_RUSTC_CODE_SWAP_LOCK_PATH` for tests. An explicit empty path or
`SASE_DISABLE_CODE_SWAP_LOCK=1` disables this probe. Never create, modify or flock this
file, even in shared mode. A reader could otherwise defer a writer. Use a bounded,
nonblocking read of a regular file so a bad path cannot stall admission while the queue
is locked.

Accept a JSON object for `dev.update`, `install.dev` or `install.pypi` in `op` and a
positive live `pid`. Check `os.kill(pid, 0)` and Linux `/proc/<pid>/stat`. Parse state
and PPID after the final `)` in the raw bytes and exclude zombies and dead processes.
Bound the ancestry walk and handle processes disappearing mid-read. Treat missing,
empty, malformed, unreadable, dead or unrelated writer records as no gate. The file is
truncated and rewritten in place. This is advisory evidence and cannot be atomic with
writer acquisition. A compile already admitted at that boundary counts as in flight.

### Resolve priority

Parse trimmed, case-insensitive `high` (0), `normal` (1), `low` (2). Ignore invalid
values. Resolve once for each ticket in this order.

1. Honor an explicit valid `APOLLO_RUSTC_PRIORITY` as the host operator/test override.
2. Honor `SASE_RUSTC_PRIORITY`. If any of `SASE_AGENT`, `SASE_AGENT_NAME` or
   `SASE_MONITOR_ID` has nonblank content, clamp a requested high to normal and disable
   automatic promotion. Preserve explicit low.
3. For older SASE versions without a signal, recognize an update by **both** live writer
   ancestry and evidence of the actual rebuild on that branch. The existing dev update
   and installer re-apply pass `SASE_RUST_DEV_PROFILE` and the Justfile sets
   `CARGO_TARGET_DIR` ending in `target/uv-tool-py` or `target/uv-tool-lsp`. Promote a
   matching non-agent build to high. The writer can be a long-lived TUI process with
   other children, including a detached producer using separate `target/py` and
   `target/lsp` directories. Ancestry alone would promote those too. Use niceness of at
   least 10 as a low-priority hint for remaining unmarked background work. Otherwise
   default to normal.

### Protect the time between units without circular waits

High requests always bypass the writer gate. For normal and low work, re-read the writer
at each admission attempt, including the final check under the slot lock. Defer during
an active writer even between high tickets. Resume promptly when its record clears.
Apply two safeguards.

- Track whether the request belongs to the writer independently of its priority. A
  recognized rebuild with a clamped or explicitly lowered priority must be able to run
  at that priority. While such a live ticket for this writer exists, suspend the
  advisory drain for the queue and use ordinary priority and FIFO rules. This also lets
  earlier tickets make progress instead of parking the rebuild behind them. Match the
  writer by PID and `started_at` when present.
- Bound **only** the advisory pause to 30 seconds of otherwise idle capacity for the
  same writer. Use a short `APOLLO_RUSTC_DRAIN_GRACE_SECS` override in tests. The
  default covers the observed gaps. A missed ancestry match, a stale live PID or a Cargo
  process already holding a shared target's build lock could otherwise make the writer
  and the wrapper wait on each other until the one-hour deadline. Use monotonic time per
  waiter. Reset on writer change, observed slot occupancy or a live high ticket. Ignore
  the waiter's own probes. After the grace period allow ordinary scheduling and log the
  reason. Longer idle gaps may admit work. The grace period never overrides a queued
  high request, a held slot or memory limits. Keep the gate independent of ticket
  publication so blocked work retains its queue position.

## 2. Serialize registration and admission in the wrapper

Keep the existing `lock_path()` and `compile.lock` inode. Use a sibling `waiters/`
directory. Open queue and waiter directories with `O_DIRECTORY | O_NOFOLLOW`, verify
ownership and private permissions (0700), and use descriptor-relative operations. Use
`O_NOFOLLOW` and nonblocking opens, check file type and ownership on the FD, and create
regular files with mode 0600. Use `fchmod` on verified FDs if existing modes need
tightening. Never unlink or replace a slot lock.

1. Use a short exclusive nonblocking Linux `flock` on the open `waiters/` directory to
   serialize ticket publication, scanning, GC and the final admission decision. Retry
   contention briefly with deadline and parent checks. No blocking lock acquisition,
   sleeping, logging to a potentially blocked pipe or compiling inside this critical
   section. This orders a new high registration against the last lower-priority check
   and prevents a transient probe of `compile.lock` from looking like a running
   compiler.
2. Under this guard, create a unique temporary file with `O_CREAT | O_EXCL`. Lock it
   with `LOCK_EX | LOCK_NB`, write the complete record and publish it by atomic rename.
   Include required bytes, priority, PID and the matching writer identity for a
   recognized rebuild, if any. Sort `<prio>-<monotonic_ns:020d>-<pid>-<unique>.waiter`
   by priority then registration time with a deterministic tie break. Keep the ticket
   locked, non-inheritable and in place across retries. Only a published ticket
   participates in ordering.
3. Scan all reserved ticket names under the guard, including lower ranks for GC and the
   writer exception. Open each other ticket independently without creating it. If an
   exclusive nonblocking flock succeeds, the owner has gone. Unlink only while holding
   that lock and after matching device and inode by `fstat` and non-following stat.
   Reclaim only unlocked orphan temps under that guard. Skip locked temps without
   parsing them. Handle concurrent disappearance as benign. A contended published ticket
   indicates a live waiter. Read its immutable record, close every scan FD and fail
   closed on unsafe entries, corrupt live records or unexpected errors. Never use ticket
   age or PID liveness as authority to evict a locked waiter.
4. Re-evaluate the live queue and current `MemAvailable` under the guard on every
   attempt. Higher priorities block lower ones even when short of memory. Within one
   priority the earliest **eligible** ticket wins. At 8 GiB a 13 GiB codegen waiter
   yields to a 7 GiB metadata request of equal priority. Use the same memory sample to
   compare both. Never admit the caller below its own floor.
5. Try the slot locks in the order below. Recheck memory, eligibility, the writer gate,
   parent and deadline at admission. On any wait release every acquired lock except the
   ticket before sleeping. On success unlink the ticket before closing it, release the
   directory guard once admission is committed, and keep the slot locks held through
   `os.execvpe`. Clean up idempotently on timeout, cancellation, errors and exec
   failure. A wait-loop SIGTERM handler can raise `SystemExit(143)`. SIGKILL releases
   kernel locks and leaves GC to the next scan.

### Handle one in-flight compiler

> [!decision] in_flight_overlap = overlap_with_headroom Always try `high.lock` before
> `compile.lock` with `LOCK_NB`. A high caller takes `high.lock` exclusively. If
> `compile.lock` is free, take it exclusively and inherit both through exec at the
> ordinary floor. Only actual contention on `compile.lock` permits overlap. In that case
> require fresh `MemAvailable` of at least `max(need, HIGH_OVERLAP_MIN_BYTES)` (20 GiB
> default, test override `APOLLO_RUSTC_HIGH_OVERLAP_MIN_BYTES`). Close the unheld
> compile FD and inherit only `high.lock`. Below the overlap floor release `high.lock`
> and retry with the high ticket still visible. Once the slot frees the ordinary floor
> suffices.
>
> Normal and low callers take a shared nonblocking `high.lock` probe, then try exclusive
> `compile.lock`. Keep the probe through admission with close-on-exec and inherit only
> `compile.lock`. A busy high lock always prevents another start, even if the original
> normal compiler exits before the overlapping high compiler. No two high compilers may
> run together. A high caller can overlap at most one draining normal or low compiler.
> Never preempt a running compiler.

> [!decision] in_flight_overlap = strict_serial Omit `high.lock` and the overlap floor.
> Every caller takes and inherits only exclusive `compile.lock` using `LOCK_NB`. Keep
> the same priority, memory, drain, FIFO and polling behavior. An update can wait for a
> running compiler even when abundant memory is available.

Change `open_lock` so all wrapper-owned FDs start non-inheritable. Mark only the
selected, held slot FD(s) inheritable immediately before exec. Preserve unrelated
inherited FDs. Fail on unreadable memory, unsafe locks and parent loss (exit 1),
deadline (75) or failed compiler exec (127). Preserve the one-hour queue deadline.

Set normal/low polling to 2 seconds (`APOLLO_RUSTC_POLL_SECS`) and high polling to
`min(poll_secs(), 0.25)` unless `APOLLO_RUSTC_HIGH_POLL_SECS` is set. Keep rate-limited
stderr diagnostics with crate, elapsed time, `prio=high|normal|low` and distinct reasons
for slot contention, the writer gate, an earlier eligible waiter, higher priority and
low memory. Keep `waiting for compile slot` searchable. For high builds log wait
duration, available memory and whether the build overlaps once on admission, outside the
directory guard.

## 3. Signal build intent in SASE

Read `tools.md`, `docs_writing.md` and `lint_and_test.md` with `/sase_memory_read`
before the corresponding changes. Set priority only on build subprocesses. Preserve
profile selection, target directories, timeouts and the parent environment.

- In `src/sase/dev_update/_plan_reconcile.py` and `src/sase/mode_switch/plan.py` add
  `SASE_RUSTC_PRIORITY=high` alongside `SASE_RUST_DEV_PROFILE` in
  `_rust_dev_install_env()`. Keep `_rust_prebuild_install_step` profile-only.
  Consumption probes versions and installs cached files. A hit skips the rebuild. CLI
  and TUI execution already forward these environments through `run_dev_update_command`.
  Mode switching has no writer of its own, so the explicit signal matters and the
  between-unit drain applies only with a writer.
- Cover **both** builds in `just install-dev`. Set high in
  `tools/_sase_install_core.py::_cargo_env` for `pre_swap_build_check` (the `uv run`
  maturin build and `cargo check` fallback run **before** lock acquisition). Set high
  again in `tools/_sase_install_run.py::_reapply_dev_core` on the copied `re_env`.
  Mirror the latter alongside the profile in the `re-apply` JSON command in
  `tools/_sase_install_ui.py`. Keep these tools stdlib-only and leave unrelated install,
  verify and restart environments alone.
- In the `Justfile` apply a scoped
  `export SASE_RUSTC_PRIORITY="${SASE_RUSTC_PRIORITY:-high}"` in the same shell as the
  nested `just` call in `rust-dev-install-uv-tool`, `rust-install-uv-tool` and
  `rust-lsp-install-uv-tool` only when all three agent/monitor markers are empty. Use
  unset-safe shell expansions. Preserve explicit values. Keep the underlying workspace
  recipes unchanged. The wrapper clamps inherited high requests from agent-marked
  processes, including a Python-requested high.
- In `src/sase/dev_update/prebuild_producer.py::_build_env` force
  `SASE_RUSTC_PRIORITY=low` after all merges for both builds even if the TUI inherited
  high. Keep the existing nice and ionice wrappers, isolated targets and nonblocking
  producer lock. Pass the existing `code_swap_writer_active` callback from
  `produce_prebuild` into `_build_set`. Keep the initial check and check again
  immediately before each expensive subprocess, since the mirror and provenance work
  precede maturin. On a positive probe use the existing build exception path to remove
  the temporary set, record `MISS_STAMP_MISSING` and release the lock without publishing
  a stamp. An already running build can finish. Preserve the producer's existing
  conservative probe semantics.
- Document the three `SASE_RUSTC_PRIORITY` values and their callers beside
  `SASE_RUST_DEV_PROFILE` under General in `docs/reference/environment-variables.md`.
  Describe this as a scheduling hint for participating wrappers. Document Apollo
  overrides, the grace period and the chosen concurrency policy in the wrapper.

## 4. Verify behavior offline

### Linked chezmoi

Extend `tests/bash/apollo_rustc_wrapper_test.sh` and retain all 21 regression cases. Use
a temporary swap path, memory file and private queue directory. Clear inherited
priority, agent, monitor, swap-disable, profile, target and wrapper overrides. Use
separate logs, bounded waits for published tickets and fake-compiler barriers, atomic
memory fixture updates, tracked PIDs and explicit release and reaping. Use a separate
live writer process for unrelated callers so the test shell does not accidentally
qualify them as writer descendants. Assert actual start order and exit codes. In the
parent-loss fixture verify that the ticket exists before orphaning the wrapper so an
early setup failure cannot pass the test.

- Queue low, normal, then high behind a held slot at 16 GiB so overlap cannot mask
  ordering. Verify high before normal before low, plus FIFO among equals. Race
  simultaneous waiters and check no duplicate starts or lock leaks.
- Verify equal-priority metadata can pass a memory-blocked codegen ticket at 8 GiB, a
  pending high prevents lower-priority metadata, and the high starts at the ordinary
  floor on recovery. Preserve the fail-closed memory tests.
- Send SIGKILL to a queued high after publication, reclaim its ticket and an abandoned
  temp, and prove concurrent scans preserve live tickets. Check clean cancellation,
  timeout, parent loss, exec failure and unsafe symlinks including the queue directory,
  `waiters/`, ticket and slot paths.
- Run two high units with an actual gap under one live writer. Verify normal and low
  wait through the gap and resume after clear. Test idle grace expiry, writer
  replacement, all three operations, dead/zombie and malformed records, disabled probes
  and a swap file under an isolated `SASE_HOME`. Verify the probe succeeds while the
  writer holds an exclusive flock.
- Simulate a legacy rebuild for both targets without either priority variable. Check
  ancestor promotion and exclude unrelated TUI children and detached prebuilds. Cover
  each agent marker, a clamped high, explicit low/normal, niceness, invalid values,
  operator precedence and a non-high writer rebuild with earlier parked tickets. Prove
  the writer can finish without releasing its own lock first.
- Inspect the paused fake compiler's `/proc/<pid>/fd` and independently probe the locks.
  Assert exactly the expected queue locks survive exec, no ticket or directory FD leaks,
  the inherited sentinel FD still works and termination releases the slots.

> [!decision] in_flight_overlap = overlap_with_headroom Check overlap exactly at 20 GiB
> and serial fallback just below it. Exercise a free slot at 13 GiB, two high callers,
> and an overlapping high still running after the normal holder exits. A third normal
> must wait even with no writer record and no high ticket left. Check both possible
> holder exit orders.

> [!decision] in_flight_overlap = strict_serial At 24 GiB the high waiter must still
> wait for the running normal compiler, then start ahead of older normal and low
> tickets. Assert one compiler maximum.

From the linked checkout run `bashunit ./tests/bash/apollo_rustc_wrapper_test.sh`,
`bashunit ./tests/bash/poseidon_chezmoi_isolation_test.sh` and
`python3 -I -m py_compile home/bin/executable_apollo-rustc-wrapper`.

### Primary SASE

- Extend `tests/dev_update/test_plan_reconcile.py` and `tests/mode_switch/test_plan.py`
  for default and overridden profiles. Only the build gains high priority. Exercise
  forwarding in `tests/dev_update/test_execute_reconcile.py` and
  `tests/mode_switch/test_execute.py`, preserving PATH and the build timeout.
- In `tests/sase_install/test_build_check.py` capture priority in both fake toolchains.
  The dev-flow harness stubs this stage. Extend
  `tests/sase_install/_run_dev_harness.py`, `test_run_dev_flow.py` and `test_render.py`
  for re-apply execution and JSON parity.
- Add hermetic cases in `tests/test_justfile_lint_setup.py` using fake `uv` and a spy
  for the nested `just` to check all three uv-tool recipes, explicit priority
  preservation, agent/monitor defaults and unchanged workspace recipes.
- In `tests/dev_update/test_prebuild.py` start with inherited high and verify both
  builds get low with and without nice/ionice. Flip the probe during mirror setup and
  after successful wheel creation. Assert exactly which commands ran, the recorded miss,
  no partial set and that a subsequent producer can acquire the lock. Keep cache-hit
  coverage.
- Run `just fix`, then `sase tool run check` for guarded `just check` or use the
  documented prepared verification monitor. Verify only with fake toolchains in
  installer tests. Do not run a global install as an agent.

## 5. Rollout and acceptance

1. Declare both repository commits through `/sase_final`. After the chezmoi commit
   reaches origin, follow its `AGENTS.md` post-commit instruction
   `chezmoi update -a --force`. Include the Apollo application and verification as
   explicit post-commit steps in the handoff. Applying on Athena alone leaves Apollo
   unchanged because `home/.chezmoiignore` excludes this wrapper there.
2. Deploy or roll back the wrapper with the heavy queue idle. Existing wrapper processes
   keep running their loaded code. Legacy waiters only know `compile.lock` and can
   reclaim it during overlap or a gap. Let them drain before relying on priority or
   overlap. Never delete lock files to clear a queue. Verify Apollo's installed
   executable and Cargo wrapper path match the intended version and leave the other
   hosts' Cargo settings alone.
3. Prefer wrapper first. Old SASE can use the guarded ancestry fallback for an active
   dev rebuild. Pre-swap checks and mode switches without a writer need the new signal
   for reliable promotion. In the reverse order the old wrapper ignores the new variable
   and retains its current single-slot behavior.
4. On the next human-initiated cache miss under contention, check the update output for
   high priority, elapsed queue time per crate and the chosen overlap behavior. Confirm
   that no queued lower-priority compile cuts ahead, pending launches resume after the
   swap and waiting work drains. Check available memory and earlyoom events during
   overlap. A cache hit should still skip the rebuild. If overlap causes pressure,
   revert to serialization with the queue idle. Report any pending live observation
   separately from offline test results.
