---
tier: epic
title:
  "High-impact task bead round: Master Gate green, Codex cliff, and silent-loss fixes"
goal: "Master Gate passes on push again, the Codex catalog survives the 2026-12-23 model
  retirement, the two top check-lane flakes and triage starvation stop burning agent
  time, human decisions and concurrent writes are no longer silently lost, and Full CI
  visual-test is green. The epic lander verifies every fix and closes 15 task beads,
  plus up to 6 already-fixed hygiene beads.

  "
decisions:
  gate_omitted_timeout:
    ask:
      Should a turn-backed gate that omits gate_timeout_seconds wait until answered (no
      24 h default)?
    choices:
      wait_forever:
        Omitted timeout stores None and waits; explicit timeouts and sudo's 1-day window
        stay
      document_24h:
        Keep the 24 h default; /sase_gate skill and gate docs state it and how to extend
        it
    default: wait_forever
    why:
      Matches the /sase_gate contract and decisions:gates-never-block; sase-1z6 accepts
      either fix
    answer: wait_forever
  v2_fix_shape:
    ask: Should sase-1v2 be fixed by breaking the Textual worker pin at its source?
    choices:
      source_first:
        Break the active_worker pin; type-specific GC exclusion only if pin is proven
        Textual's
      exclusion_ok:
        Allow a documented type-specific _sase_garbage exclusion as the first fix
    default: source_first
    why:
      Wider drain waits already failed (sase-1vb.4); an exclusion first could hide a
      real sase leak
    answer: source_first
  yj_writer_scope:
    ask:
      Should phase 8 fix only the four named atomic writers and file the ~41-writer long
      tail?
    choices:
      four_writers:
        Fix the four writers plus a lint guard; the lander files a long-tail follow-up
        bead
      all_writers:
        Migrate every copied atomic writer now; phase 8 likely becomes an epic of its
        own
    default: four_writers
    why:
      Keeps the one data-loss phase bounded; the four named writers carry the measured
      loss
    answer: four_writers
  ci_dep_float:
    ask:
      Should CI keep floating dev deps while the tests are fixed to support both xdist
      versions?
    choices:
      tests_only:
        Fix tests for xdist 3.8 and 3.9; the lander files a bead on installing CI from
        uv.lock
      pin_ci_now: Also switch CI installs to uv.lock in phase 1; touches workflow files
    default: tests_only
    why:
      The red gate needs the test fix either way; CI install changes deserve their own
      review
    answer: tests_only
  w5_closure:
    ask:
      Should the lander close sase-1w5 with a note on its remaining ~1-year date bomb?
    choices:
      close_with_note:
        Close; the note records the 2027-12-01 expiry and the 2026-12-01 reject-test
        literal
      leave_open:
        Leave open because the date bump is the workaround the bead said not to use
    default: close_with_note
    why: The bead no longer fails CI; the note keeps the residual risk visible
    answer: close_with_note
phases:
  - id: ci-reds
    title: Remove every deterministic Master Gate red
    depends_on: []
    size: small
    description:
      "ci-reds: test-side fixes for sase-1xs (xdist 3.9 group_names), sase-1xt (3.12
      argparse help), sase-1yg (3.12 closed-stdin communicate), and sase-1w6 (overlong
      AF_UNIX path)."
  - id: order-leak
    title: Stop the sase_subdir monkeypatch leaking into typed launches
    depends_on:
      - ci-reds
    size: medium
    description:
      "order-leak: fix sase-1vj, where the hijack-recover Flow patch of
      paths.sase_subdir is captured by module-level importers, with a regression test in
      the failing order."
  - id: codex-catalog
    title: Reconcile the Codex catalog before the 2026-12-23 retirement
    depends_on:
      - order-leak
    size: medium
    description:
      "codex-catalog: sase-1yr and sase-1l0 — add the live gpt-6.x models, drop the
      retiring gpt-5.6-sol/terra, move fixtures and docs, and re-point codex tiers.small
      off codex-mini-latest."
  - id: triage-owners
    title: Triage names the owning bead under load
    depends_on:
      - codex-catalog
    size: medium
    description:
      "triage-owners: sase-1zd gives owner-candidate lookup its own budget or runs
      gatherers concurrently; sase-1yt adds bob-sase-* to the tmp-leak guard."
  - id: tui-gc-flake
    title: Break the Textual worker pin behind the TUI GC flakes
    depends_on:
      - triage-owners
    size: large
    description:
      "tui-gc-flake: fix sase-1v2 at the active_worker ContextVar pin, fix sase-1vx too
      only if it shares the root cause, and prove it with a loaded xdist repeat loop."
  - id: worker-sigterm
    title: Service-host registry test never kills its xdist worker
    depends_on:
      - tui-gc-flake
    size: small
    description:
      "worker-sigterm: fix sase-1vm so _stopper only signals an armed host and a timeout
      fails as a normal assertion; stress under -n 8."
  - id: gate-decisions
    title: No silently lost human decisions
    depends_on:
      - worker-sigterm
    size: medium
    description:
      "gate-decisions: sase-1z6 omitted-timeout semantics for turn-backed gates, and
      sase-1xd bounded retry plus inbox fallback when escalation gate creation fails
      once."
  - id: atomic-writers
    title: Unique temp names for the four colliding atomic writers
    depends_on:
      - gate-decisions
    size: large
    description:
      "atomic-writers: sase-1yj moves the four fixed- or PID-named writers onto the
      shared unique-temp atomic writer, adds multi-process and multi-thread stress
      tests, and guards against new copies."
  - id: visual-monitor-turn
    title: Restore the MONITOR TURN heading in the Full CI visual test
    depends_on:
      - atomic-writers
    size: large
    description:
      "visual-monitor-turn: sase-1yf — bisect to the first bad commit, fix a real
      regression in code or recapture the golden only when the change was intended."
proposed_by: bbugyi200.athena.research.6y.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-16 10:36:55
status: wip
---

- **PROMPT:**
  [prompts/202612/master_gate_green_codex_cliff_round.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/master_gate_green_codex_cliff_round.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                               | Why                                                                                                                                                           |
| ------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/master_gate_green_codex_cliff_round/master_gate_green_codex_cliff_round__final.md][1] | Lead research report that ranked the task beads, verified their code sites, and set the phase order and the lander's verification contract this epic follows. |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/master_gate_green_codex_cliff_round/master_gate_green_codex_cliff_round__final.md

<!-- sase:links:end -->

# Plan: High-impact task bead round — Master Gate green, Codex cliff, silent-loss fixes

## Context

Master Gate has been red on every push for about three weeks (199 of the last 200 runs
back to 2026-11-27). Per `decisions:ci-two-speed-split`, that hides per-SHA regressions,
and together with a red Full CI it blocks release (PR #327, `release 0.19.1`, has waited
since 2026-11-12). Three deterministic test bugs and one order-dependent leak cause
almost all of it. There is also a hard deadline: Codex retires `gpt-5.6-sol` and
`gpt-5.6-terra` at `2026-12-23T20:00:00Z`. I confirmed this in
`~/.codex/models_cache.json`, where the upgrade targets are `gpt-6.2-sol` and
`gpt-6.1-terra`. Meanwhile `sase tool run check` fails 62% of runs, mostly because of
two flakes whose mechanisms are known, and triage starvation makes it worse. Two silent
loss classes, lost human decisions and lost file writes, have verified root causes.

This epic follows the lead research report
`research:202612/master_gate_green_codex_cliff_round/master_gate_green_codex_cliff_round__final.md`.
It has 15 beads in 9 strictly sequential phases. Phases 1–3 are never trimmed. If the
reviewer wants a smaller round, the report's trim order is phase 9 first, then phase 8.
The reviewer can request that through plan feedback; it is not a decision here because
removing phases changes the phase graph.

**Bead status at planning time (2026-12-16):** I re-read all 15 selected beads in the
live store. Every one is `ready` with no assignee. The Rails epic `sase-1yx.2.1` (gate
and reboot fixes) has all phases closed, so phase 7 does not collide with it.

### Governing decisions

- `decisions:ci-two-speed-split`: Master Gate runs per SHA and Full CI on a schedule;
  both gate release.
- `decisions:check-full-is-explicit`: only phase 9 may name `just fix-tui-screenshots`.
  No phase runs `just check-full`.
- `decisions:triage-annotates-does-not-change-exit-codes`: phase 4.
- `decisions:size-alias-effort-ladder`: phase 3.
- `decisions:gates-never-block` and `decisions:escalation-floors`: phase 7.
- `decisions:rust-core-required`: every phase in this round stays pure sase. No phase
  crosses into `sase-core` or ratchets the core pin.
- `decisions:global-install-is-human-only`: no phase runs `just install`.

### Rules for every phase worker

- Work exactly the named beads. **Do not close or edit the status of any task bead.**
  The epic lander verifies and closes them.
- Record evidence in your own phase bead's notes: the failing-before and passing-after
  commands, repeat-loop counts, and SHAs. Record discovered work as
  `PROPOSED FOLLOW-UP:` notes on your phase bead. Do not create task beads.
- Verify with `sase tool run check` plus the targeted tests the phase names. Before
  finishing, read `sase/memory/lint_and_test.md` with `/sase_memory_read`.
- Never weaken an assertion to make a test pass. When a fix needs a behavior change,
  test the behavior.

### Decided here, not asked

These open questions from the report have defaults I would defend:

- **`sase-1zd` caching in core:** no. The fix is pure-Python concurrency and budget
  work.
- **`sase-1vx` closure:** only with proof that it shares the root cause.
- **`sase-1ye`:** stays with `sase-1jz.4`. It is revisited only if visual-test is still
  red after phase 9.
- **Privacy pair (`sase-1xj`, `sase-1xr`):** they open the next epic, using the per-path
  test contracts in the cdx peer report.

## Phase 1 — `ci-reds`: deterministic Master Gate reds

All four fixes are test-side. None changes runtime behavior.

- **`sase-1xs`** (`tests/_contention_shards.py:91`):
  `add_node_collection(self, node, collection)` has two arguments. Hosted CI installs
  `-e ".[dev]"` and floats to pytest-xdist 3.9.0, which passes a third `group_names`
  argument and causes an INTERNALERROR in every Master Gate shard 8 and every Full CI
  leg. `uv.lock` pins 3.8.0 locally. Fix: accept both callback shapes (an optional
  `group_names=None` or `*args`) and forward whatever arrived to `super()`. Prove it
  under both versions using throwaway `uv venv`s, with 3.8.0 and 3.9.0 installed.
  > [!decision] ci_dep_float = pin_ci_now Also change the CI workflows that install
  > `-e ".[dev]"` (`ci.yml`, `master-gate.yml`, `full.yml`) to install from `uv.lock`.
  > Keep the dual-shape test fix so local and hosted runs agree either way.
- **`sase-1xt`** (`tests/test_agent_escalate_cli.py:53-62`): the test asserts the Python
  3.13+ form `-p, --plan FILE`, but 3.12 prints `-p FILE, --plan FILE`. Accept both
  formats for every option, and keep the sorted-position check (`-j,` `-p,` `-q,`
  `-r,`).
- **`sase-1yg`** (`tests/test_bead/test_beads_db_single_owner.py` ~455-466): the test
  closes `proc.stdin` and then calls `communicate()`, which on 3.12 flushes the closed
  file and raises `ValueError`. Set `proc.stdin = None` after the close, or read stdout
  and then `wait()`. Keep the GO barrier, the deadlines, and every identity assertion.
- **`sase-1w6`** (`tests/test_suite_gate_scaled_integration.py` ~222). The code differs
  slightly from the report: the socket now lives at
  `tmp_path.parent / f"sg-{pid}.sock"`, but that directory is still under pytest's long
  basetemp in agent workspaces, so the 108-byte `sockaddr_un` limit is still exceeded.
  Use a short private dir, `tempfile.mkdtemp(prefix="sg-", dir="/tmp")`, removed in a
  `finally` block. The precedent is `45bcf6fe39`. Prove it under a real long `TMPDIR`.

Verification: run each of the four nodes on Python 3.12, plus `sase tool run check`.

## Phase 2 — `order-leak`: `sase-1vj`

The bead's stored size is large, but two researchers independently reproduced it
deterministically, so medium is enough. In the same process (`-n0`), run
`tests/test_agent_hijack_recover_preparation.py::test_real_preview_and_continuation_are_prepared_before_cas`
and then
`tests/axe/test_axe_chop_batch_process_recovery.py::test_typed_clan_kill_after_pause_stays_cancelled`.
The second test fails with `ChopBatchError: launch request is missing`. The reverse
order passes.

Mechanism: `tests/_agent_hijack_recover_helpers.py:265-270` monkeypatches
`paths.sase_subdir`. `src/sase/agent/direct_typed_launch.py:33` and
`src/sase/agent/hijack/ledger.py:23` both do `from sase.core.paths import sase_subdir`
at module level. If either module is first imported while the patch is active, the test
lambda is bound for the rest of the interpreter's life.

Fix:

1. In `Flow`, prefer a fixture-local `SASE_HOME` (`monkeypatch.setenv`) over patching
   the shared function. If that alone cannot route the admission root, have the two
   production modules resolve through the module at call time
   (`paths.sase_subdir(...)`).
2. Grep for other test helpers that patch `paths.sase_subdir` while production code
   imports it by name. About 109 `src/sase` files import it by name. Fix only the
   capture paths the patching helpers actually reach; do not mass-rewrite imports.
3. Add a regression test that runs the pair in the failing order in one process.
4. Keep the `launch request is missing` error. Do not redesign chop-batch.

Verification: both orders pass; `-n0` and `-n 4` runs of the two files pass;
`sase tool run check`.

## Phase 3 — `codex-catalog`: `sase-1yr` and `sase-1l0`

Both beads edit the same `providers.codex` block in `src/sase/llm_provider/models.yml`
(~199-237).

- **Add** `gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6.1-terra`, and `gpt-6-sol` to
  `providers.codex.models`, with short aliases that follow the existing naming style
  (for example `gpt62sol`, `gpt62astra`, `gpt61terra`, `gpt6sol`). Check alias
  uniqueness across all providers.
- **Drop** `gpt-5.6-sol` and `gpt-5.6-terra` from `models` and `short_aliases`. Codex
  already hides them and retires them on 12-23. No feature flag is needed: per
  `sase_flags.md`, a flag guards a code branch that must stay reachable, and this is
  catalog data. Explicit `codex/<name>` overrides already pass through to Codex (see
  `test_codex_provider_explicit_legacy_sol_override_passes_through`), so users keep the
  by-name path until upstream retirement. Rename or retarget that test so it still
  proves pass-through, using an uncatalogued name instead of a retiring one.
- **Keep** `gpt-5.6-luna`. Codex still lists it, with no upgrade target.
- **`sase-1l0`:** re-point `providers.codex.tiers.small` from `codex-mini-latest` (HTTP
  400 under ChatGPT-account auth with codex-cli 0.162.1) to `gpt-6-luna`, the small
  model the `@xsmall`, `@small`, and `@medium` aliases already use. Keep
  `codex-mini-latest` and its `mini` alias as a by-name catalog entry. Only the tier
  mapping changes.
- **Move fixtures and docs off the retiring IDs.** Run
  `rg 'gpt-5\.6-(sol|terra)|gpt56(sol|terra)'` across `tests/`, `docs/`, and `src/`.
  Known hits are `tests/_model_alias_defaults_fixture.py`,
  `tests/_models_panel_helpers.py`, `tests/test_models_panel_descriptions.py`,
  `tests/test_macro_model_completion_catalog.py`,
  `tests/test_notification_modal_question_pane.py`, `tests/test_directives_effort.py`,
  `tests/test_clan_summary_plan_script.py`,
  `tests/test_directives_split_models_alts.py`,
  `tests/test_macro_swarm_local_helpers.py`, and `docs/reference/providers/models.md`.
  Prefer the upgrade targets (`gpt-6.2-sol`, `gpt-6.1-terra`). Run `just fix` to
  regenerate model tables. Read `sase/memory/docs_writing.md` before editing `docs/`.
- Preserve `decisions:size-alias-effort-ladder`: every size alias spans more than one
  provider, and effort-ladder invariants hold. The size aliases do not reference the
  retiring models today, so they should not need to change.

Verification: the catalog matches the `list`-visibility slugs in the Codex cache, minus
internal entries (`gpt-reserve`, `codex-auto-review`); no retiring model is routable
without its replacement; `codex.tiers.small` resolves to a supported model; model-policy
and docs checks pass; `sase tool run check`.

## Phase 4 — `triage-owners`: `sase-1zd` and `sase-1yt`

- **`sase-1zd`** (`src/sase/tool/executor_triage.py:37-38,100-102`). The owner-candidate
  gatherer runs last and serially inside a 5 s total budget, each gatherer capped at 1.0
  s. Cold lookups measured 0.49–1.45 s, and 22% of recent failed checks timed out, so
  known flakes appear as "NEW, no owner". Fix in Python: start `gather_owner_candidates`
  concurrently with the other gatherers, or reserve it its own budget slice that earlier
  gatherers cannot consume. Add a test showing that a slow earlier gatherer cannot
  starve owner matching. Per `decisions:triage-annotates-does-not-change-exit-codes`,
  change annotations only: never exit codes, and never the KNOWN/FLAKY witness rules. Do
  not cache in `sase-core`.
- **`sase-1yt`** (`tests/_tmp_leak_guard.py:31` `FOREIGN_ENTRY_PATTERNS`): add
  `bob-sase-*`, with a short comment on the concurrent `bob-sase` packaging that creates
  it, and unit coverage in the guard's existing tests.

Verification: the targeted tests and `sase tool run check`. In the phase notes, record
one triage report where an injected failure in a known flake test names its owning bead.

## Phase 5 — `tui-gc-flake`: `sase-1v2` (+ `sase-1vx`)

`sase-1v2` is the top check-lane killer: 16 failed runs in 7 days and 44 in 30. The test
is `tests/ace/tui/test_refresh_warmup_gc.py`. `sase-1vb.land` traced the leaked
`FinalizerInventoryWorkerResult` to Textual's thread-worker `active_worker` ContextVar.
`Worker._run` sets that variable in the pooled executor thread's persistent context,
which pins the finished worker's reference cycle until a later task reuses the thread,
sometimes inside the measured `SAVEALL` window.

Read `sase/memory/tui.md` first. The phase is large: plan first, then fix.

> [!decision] v2_fix_shape = source_first Break the pin at its source. Either drop the
> widget's reference so the result is not in a cycle, or reset `active_worker` in the
> worker thread after completion. Fall back to a documented, type-specific
> `_sase_garbage` exclusion only if the phase notes prove the pin is entirely Textual's.

> [!decision] v2_fix_shape = exclusion_ok A documented, type-specific `_sase_garbage`
> exclusion naming the Textual mechanism is an acceptable first fix. Still record
> evidence that sase code holds no reference.

In both branches: do not widen drain waits (`sase-1vb.4` tried that and the leak
survived), and do not weaken the payload assertions.

`sase-1vx` (`tests/ace/tui/test_countdown_tick_gc.py`: 74 `Strip` and 518 `FIFOCache`
objects of garbage) probably shares the pin. Fix it in this phase if it does, and record
the same-root-cause evidence. If it does not, leave it alone and add a
`PROPOSED FOLLOW-UP:` note.

Proof bar: a loaded xdist repeat loop of at least 20 runs at `-n 8` or more, with zero
failures, recorded in the phase notes. Serial reruns prove nothing. Run the loop through
`sase tool run` or `/sase_monitor` if it exceeds the foreground timeout.

## Phase 6 — `worker-sigterm`: `sase-1vm`

The bead's stored size is large; the actual fix is small. In
`tests/service/test_service_host_registry.py` (~214-225), the `finally` block in
`_stopper` always calls `os.kill(os.getpid(), SIGTERM)`. It does this even when
`_wait_for` timed out, or before `run_host()` installed its handler, and that kills the
whole pytest-xdist worker.

Fix: signal only after the host is confirmed armed, meaning the wait succeeded and the
handler is installed. On timeout, stop `run_host` some other way, or make the test fail
with a normal `AssertionError` that the main thread surfaces (for example, record the
failure and join). Check the file's sibling tests for the same `finally: os.kill` shape.

Verification: the node and its file under `-n 8` in a repeat loop of at least 20 runs
with no worker crash, recorded in the phase notes. Add one forced-timeout run, such as a
monkeypatched `_wait_for` returning False, that fails as an assertion instead of killing
the worker.

## Phase 7 — `gate-decisions`: `sase-1z6` and `sase-1xd`

### `sase-1z6`: omitted timeout on turn-backed gates

`src/sase/notification_gates/model_request.py:335-336` applies
`GATE_TURN_DEFAULT_TIMEOUT_SECONDS` (24 h, from `model_turn.py:21`) whenever a
turn-backed request omits `gate_timeout_seconds`.

> [!decision] gate_omitted_timeout = wait_forever Remove the implicit default, so an
> omitted timeout persists as `None` and the gate waits until answered or cancelled, as
> the `/sase_gate` skill already says. Keep explicit timeouts validated and enforced.
> The code adds a constraint the report did not mention: `src/sase/sudo/models.py:281`
> reads `GATE_TURN_DEFAULT_TIMEOUT_SECONDS` to give sudo gates their documented one-day
> window, which `sase_sudo.md` states. That explicit default must stay. Audit every
> in-repo producer of turn-backed gates: plan and epic approval, escalation,
> LaunchApproval, sudo, and custom gates. Any producer whose current contract relies on
> the 24 h window must pass its timeout explicitly, so only truly omitted requests
> change. Confirm that the timeout sweeper, renderers, and the store handle a `None`
> timeout on turn-backed gates. Add tests: an omitted timeout persists `None` and stays
> pending after a simulated time jump past 24 h; an explicit timeout still fires; sudo
> still gets one day. No skill text changes on this branch.

> [!decision] gate_omitted_timeout = document_24h Keep the runtime default. Update
> `src/sase/macros/skills/sase_gate.md` and the gate docs to state the 24 h default and
> how to set a longer one. Read `sase/memory/generated_skills.md` before editing the
> skill source, and regenerate through its documented path. Add a test pinning the
> documented default.

### `sase-1xd`: escalation gate creation fails once, decision lost forever

If gate creation raises one transient `OSError`, the incident-derived gate id is settled
as failed-unpublished, and every later pass refuses that id
(`src/sase/gate_turn/transaction.py` ~274-293). The withheld question or plan never
reaches a human, and the chop stays in `check_error`.

Fix: for a proven failed-unpublished member, durably claim a bounded retry under a
distinct attempt id, and reuse that attempt across crashes. When retries are exhausted,
deliver one actionable inbox fallback carrying the original decision. Keep the
terminal-member identity check and idempotent adoption. Per
`decisions:escalation-floors`, this is delivery recovery only and adds no new model
escalation. It is distinct from `sase-1qj`'s accepted-command path, because this failure
happens before any gate is published.

Tests: a one-shot `OSError` recovers on the next pass with exactly one visible gate;
persistent failure produces bounded attempt rows and then exactly one inbox fallback; a
race or restart between attempts still yields exactly one visible decision.

## Phase 8 — `atomic-writers`: `sase-1yj`

Four copied atomic-write helpers use fixed or PID-only temp names, so concurrent writers
collide. Bead stress loops lost or failed 44–60% of writes:

- `src/sase/sdd/_store_records.py:112`: fixed name `.{name}.tmp`.
- `src/sase/workflows/commit/checkpoint.py:128`: fixed name `target + ".tmp"`. It drops
  saves with only a warning.
- `src/sase/finalizers/declaration_store.py:410`: PID-only, so threads collide.
- `src/sase/file_hooks/runner.py:37`: PID-only.

Read `sase/memory/tools.md` before touching `tools/`. The phase is large: plan first.

> [!decision] yj_writer_scope = four_writers Make `src/sase/core/atomic_json.py` the one
> shared writer. Its `_atomic_tmp_path` currently uses `pid + time_ns`, which is not
> unique per call across threads on coarse clocks. Harden it with
> `tempfile.mkstemp(dir=target_dir, prefix=..., suffix=".tmp")`, plus fsync,
> `os.replace`, and a directory fsync where durability requires it. Move the four
> writers onto it. Keep each caller's error contract (raise versus warn) unless that
> contract is itself the data-loss bug. Add multi-process and multi-thread regression
> tests: zero `FileNotFoundError`, zero dropped saves, and valid JSON. The long tail of
> about 41 writers in 34 files becomes a lander-filed follow-up.

> [!decision] yj_writer_scope = all_writers Inventory every copied atomic writer and
> migrate all of them. Plan this as an epic with the four named writers as its first
> phase.

Lint guard: the code differs from the report here. `tools/check_shared_utilities` says
to put a name in `RETIRED_NAMES` "only if no legitimate helper shares it", and
`write_text_atomic` is also the shared helper's own name. So retire only the copied
helper names that no legitimate helper shares, such as private `_atomic_write_json`
copies if nothing legitimate keeps that name. Where a name cannot be retired, add a
shape rule instead, following the tool's own guidance. `just lint` (the shared-utilities
check) must pass.

## Phase 9 — `visual-monitor-turn`: `sase-1yf`

`tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel_monitor.py::test_agent_session_conversation_monitor_phase_png_snapshot`
fails on every Full CI run. The page shows `MONITOR` but not `MONITOR TURN`. Current
code still renders `"MONITOR TURN"` through `append_fold_section_heading`
(`src/sase/ace/tui/widgets/prompt_panel/_agent_monitor_section.py:273`), so this may be
a real regression in fold-heading rendering or truncation rather than a stale test. Read
`sase/memory/tui.md` first. The phase is large: plan first.

Required approach: find the first bad commit, using `git bisect` over the visual node,
before editing any test or golden. If the cause is a regression, fix the code. If the
change was intended, the golden may be recaptured, but only with
`just fix-tui-screenshots`, named here explicitly per
`decisions:check-full-is-explicit`. Run it through `/sase_monitor` or
`sase tool run -H`, and read its partial or skipped manifest. Never bless a regression,
and do not touch the `sase-1ye` goldens owned by `sase-1jz.4`.

## Epic landing: verify and close the task beads

The epic lander owns verification and closure. Phase workers never close task beads.

1. **Phases 1–2:** run the four phase-1 nodes on Python 3.12, under pytest-xdist 3.9.0
   **and** 3.8.0 (throwaway `uv venv`s). Run `sase-1w6` under a real long `TMPDIR`, and
   `sase-1vj` in both orders. Cite a Master Gate run (`master-gate.yml`) on a SHA that
   contains these fixes, in which all five nodes pass. Aim for a fully green Master Gate
   run. If the run is red only on beads outside this epic, cite it and name those beads.
2. **Phase 3:** the catalog matches the Codex cache's listed slugs; no retiring model is
   routable without its replacement; `codex.tiers.small` resolves to a supported model;
   model-policy and docs checks pass.
3. **Phases 4–6:** targeted tests plus `sase tool run check`. Closing a flake
   (`sase-1v2`, `sase-1vm`) requires the loaded-repeat proof in the phase notes; one
   green CI run is not enough. Close `sase-1vx` only with same-root-cause proof.
4. **Phase 7:** the chosen `gate_omitted_timeout` behavior is proven by tests, and sudo
   keeps one day. The `sase-1xd` one-shot `OSError` repro recovers on the next pass;
   persistent failure yields bounded rows and one fallback; exactly one visible decision
   survives races and restarts.
5. **Phase 8:** multi-process and multi-thread stress on all four writers is clean, and
   shared-utilities lint passes.
6. **Phase 9:** the next scheduled Full CI `visual-test` is green, or its only failures
   are newly filed beads. Any golden recapture used `just fix-tui-screenshots` by name.
7. **Close** each proven bead with
   `sase bead close <id> --note "<fix SHA; repro before/after; test or run evidence>"`,
   then re-read it to confirm. Never hand-edit status. Leave an unproven bead open with
   the gap noted. The 15 in scope are `sase-1xs`, `sase-1xt`, `sase-1yg`, `sase-1w6`,
   `sase-1vj`, `sase-1yr`, `sase-1l0`, `sase-1zd`, `sase-1yt`, `sase-1v2`, `sase-1vm`,
   `sase-1z6`, `sase-1xd`, `sase-1yj`, and `sase-1yf`, plus `sase-1vx` only with
   same-root-cause proof.
8. **Hygiene pass (no code).** Re-verify each of these on the landed tree. Close it with
   the original fixing commit in the note, or leave it open with a note if verification
   fails:
   - `sase-1wc`: `tests/llm_provider/test_agy_stream.py` was split by `9bf0ae94c2`; lint
     is green.
   - `sase-v6`: `rust-lsp-install` builds into `target/uv-tool-lsp` (`Justfile`
     ~1516-1541).
   - `sase-1qj`: reboot-killed `%w` waiters and landers are re-armed by `epic_rearm`
     (`fa5ebf84b5`..`9e7f0e4305`).
   - `sase-1uv`: fixed by `dd56fe2075`; the node passes on HEAD.
   - `sase-175`: the node passes on HEAD.
   - `sase-1w5`, per the decision below.
   - Do **not** close `sase-14r`. Its durable problem is the six unmerged ratchet PRs.

   > [!decision] w5_closure = close_with_note Close `sase-1w5` with a note recording the
   > 2027-12-01 expiry of the happy-path date bump (`a89d86a46c`) and the `2026-12-01`
   > literal left in a reject test.

   > [!decision] w5_closure = leave_open Leave `sase-1w5` open with a note that the date
   > bump is the workaround the bead rejected, and that a clock-injection fix is still
   > wanted.

9. **Follow-ups.** File these through `/sase_new_task`, which checks for duplicates:
   - CI installing from `uv.lock` instead of floating dev deps. Skip this one if
     `ci_dep_float = pin_ci_now` landed it.
   - The atomic-writer long tail, under `yj_writer_scope = four_writers`.
   - Every `PROPOSED FOLLOW-UP:` note left on a phase bead.
10. **Discipline:** `sase tool run check` only. No `just check-full`, except that phase
    9 named `just fix-tui-screenshots`. No `just install`.

## Next round (documented only; not part of this epic)

1. `sase-1xj` + `sase-1xr`: the privacy pair. They become the first two phases of the
   next epic, using the cdx test contracts.
2. The launch-correctness cluster: `sase-1y1`, `sase-1y2`, `sase-1y3`, `sase-1xm`, then
   `sase-1xz`, with `sase-1xy` alongside.
3. `sase-1zf`, `sase-1ze`: the remaining Master Gate TUI flakes. Try phase 2's
   order-dependence technique first.
4. `sase-1z7`, then `sase-1wo`.
5. `sase-1xk`.
6. `sase-1ye`, only if visual-test is still red after phase 9.
7. `sase-11d`, `sase-1el`, `sase-f7`, `sase-1bo`. `sase-1ot` stays human-led.
8. Legacy high-+1 flakes, re-ranked once phase 4 restores triage that names owners.
