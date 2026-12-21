---
tier: epic
title:
  Unwedge toobig_split with fail-fast waits, swap-safe coordinators, and a single-file
  worst-first queue
goal: "One failed or interrupted split can never stall toobig_split for more than one
  scan cycle. Detached launch-admission coordinators survive code swaps and schema bumps
  without freezing. toobig_split drains the oversized-file backlog worst-first, one file
  per scan, without poison-pill retries. Today's wedged toobig-bh batch is cancelled
  cleanly after the fix is deployed on athena.

  "
decisions:
  failed_wait_policy:
    ask:
      When a structured wait_on predecessor fails, should AXE skip its dependents
      instead of spawning doomed waiters?
    choices:
      fail_fast:
        Dependents skip as dependency_failed and cascade; succeeded predecessors keep
        their %wait context
      strip_wait:
        No injected %wait; dependents run after failures, and pipelines lose
        wait_context and sase_var
    default: fail_fast
    why: Ends the WAITING deadlock without breaking real pipeline dependencies
    answer: fail_fast
  max_proposals:
    ask: Should toobig_split propose only one file per scan by default?
    choices:
      one:
        Default 1 file per scan; no detached coordinator, and every scan reads fresh
        HEAD
      three:
        Default 3 files serialized by bare %wait; each scan runs a short-lived
        coordinator
    default: one
    why: Same ~40-45 files/day throughput with no multi-hour coordinator to wedge
    answer: one
  split_floor:
    ask: Should toobig_split keep proposing files in the 701-850 line FYI band?
    choices:
      fyi_700:
        Propose files over 700 lines, worst-first, through a configurable vars.min_floor
      warning_850:
        Propose only files over 850 lines; the 39 FYI-band files wait for manual splits
    default: fyi_700
    why:
      Worst-first keeps FYI files behind warnings; early splits keep commits under 1,000
    answer: fyi_700
  retry_cooldown:
    ask:
      Should toobig_split cool a file down after two proposals at the same content hash
      within 24 hours?
    default: true
    why:
      A stubborn file gets two tries, then stops monopolizing the single slot until it
      changes
    answer: true
  legacy_coordinator:
    ask:
      How should typed recovery treat a live coordinator that booted on pre-swap code?
    choices:
      operator: Batch list flags it and batch cancel handles it; recovery never kills it
      sigkill_respawn:
        Recovery SIGKILLs an idle stale coordinator and respawns it on current code
    default: operator
    why: SIGTERM cancels a coordinator's open units; new coordinators re-exec themselves
    answer: operator
phases:
  - id: wait-fail-fast
    title: AXE typed dispatch fails fast on failed wait_on predecessors
    depends_on: []
    size: medium
    description:
      "wait-fail-fast: in the AXE typed-admission dispatcher, skip a structured wait_on
      dependent as dependency_failed (cascading) when its nearest launched ancestor
      settled unsuccessfully, keep %wait injection for succeeded predecessors, stop
      %wait: from splicing into prose after an inline #gh: tag, update the
      scheduler-jobs docs, and resolve sase-20m."
  - id: coordinator-swap
    title: Code-swap-aware and schema-safe launch-admission coordinator
    depends_on: []
    size: medium
    description:
      "coordinator-swap: make the detached launch-admission coordinator pause at a safe
      boundary and re-exec itself after a code swap or a newer_schema index error
      (bounded retries), record its boot swap generation and lifecycle in started.json
      and coordinator.log, and reap only the runner PIDs it spawned."
  - id: batch-cli
    title: sase axe batch list/cancel and recovery timestamp backfill fix
    depends_on:
      - coordinator-swap
    size: medium
    description:
      "batch-cli: add sase axe batch list and cancel over the existing chop-batch store
      and cancel_chop_batches_for_clan, flagging stale-code coordinators, and fix the
      ordinary-recovery history backfill that writes garbled artifacts timestamps."
  - id: split-macro
    title: split_file macro Symvision hygiene
    depends_on: []
    size: small
    description:
      "split-macro: tighten the split_file macro so automated splits keep single-module
      helpers underscore-prefixed (tests do not keep a public name alive in Symvision)
      and recover from a missing sase-bob checkout during the Symvision lint."
  - id: toobig-queue
    title: Worst-first single-file toobig_split queue in bugyi-chops plus athena config
    depends_on: []
    size: medium
    description:
      "toobig-queue: in bugyi-chops, drop wait_on chaining, sort worst-first, add
      max_proposals, min_floor, and a (path, sha256) retry cooldown, use a strict >
      floor in %if, repair the four broken tests (sase-1gn); in chezmoi, move the job to
      run_every 10m with max_proposals 1 and refresh its descriptions."
  - id: athena-cutover
    title: Deploy on athena and cancel the wedged toobig-bh batch
    depends_on:
      - wait-fail-fast
      - coordinator-swap
      - batch-cli
      - split-macro
      - toobig-queue
    size: small
    expect_commit: false
    description:
      "athena-cutover: verify every phase landed, inspect the live toobig batch and
      coordinator state, then propose one human-approved gate that deploys sase,
      bugyi-chops, and the chezmoi config before cancelling toobig-bh and dry-running
      the job. Commit-free by design: it only runs and verifies commands, and the global
      install is human-only."
proposed_by: bbugyi200.athena.research.7h.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 11:56:54
status: wip
---

- **PROMPT:**
  [prompts/202612/toobig_split_unwedge.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/toobig_split_unwedge.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                                   | Why                                                                                                                                                                                                         |
| ------------ | ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__final.md][1] | Consolidated forensic diagnosis of the toobig_split outage and the recommended dual-repo fix (AXE typed-admission and coordinator hardening plus the bugyi-chops queue redesign) that this epic implements. |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__final.md

<!-- sase:links:end -->

# Plan: Unwedge `toobig_split`

## Context

Bob task `^fix-toobig-split` reports that the `toobig_split` routine "clearly doesn't
seem to be working appropriately or at least not the way it used to." This epic
implements the recommendation of the research report
`research:202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__final.md`
(verdict **BUILD**). The report's requirement adjustments are the baseline here:
dual-repo scope, a single-file queue with a `10m` cadence and a hash cooldown, strict
worst-first ordering, `concurrency = 1` with the `700/850/1000` thresholds, and the
bundled `bugyi-chops` test repair plus `split_file` hygiene.

The routine did not fall behind because splitting is slow. It wedged:

1. **A `%wait` poison chain.** `bugyi_chop_toobig_split` chains every oversized file
   with structured `wait_on` (`src/bugyi_chops/toobig_split.py`, `build_result`,
   `wait_on=prior_id`). The Rust admission planner (`sase-core`
   `crates/sase_core/src/agent_launch/admission.rs`, `resolved_logical_wait_outcome`)
   treats a failed local predecessor as a _settled_ wait, so the dependent becomes
   eligible. AXE's dispatcher (`src/sase/axe/_chop_typed_admission_dispatch.py`,
   `_resolve_effective_wait_from_metadata` → `_add_named_wait_to_prompt`) then
   re-injects `%wait:<failed-agent>` into the runner prompt. The runner wait succeeds
   only on `WAIT_SUCCESS_OUTCOMES`, so the dependent parks in `WAITING` forever and
   holds the `toobig-` clan inhibit (`chop_policy_snapshots.agent_snapshots` →
   `list_running_agents()`). Each manual dismissal settled the killed waiter as failed,
   and the coordinator dispatched the next unit into the same deadlock. The result was a
   126-hour stall (`toobig-bg`).
2. **A frozen detached coordinator.** `src/sase/agent/launch_admission_coordinator.py`
   never takes a boot swap snapshot, so after a `sase_core_rs` swap bumped the agent
   artifact index schema, `named_agent_settlement()`
   (`src/sase/agent/launch_producer_settlement.py`) swallowed
   `IndexLookupUnavailable(availability="newer_schema")` as `None` on every poll. That
   froze the 54 pending units of `toobig-bh`, with zero visible Agents-tab rows.

### Verified against the code, including where it differs from the report

Every load-bearing claim was checked at `HEAD` `df38707f9f` (one commit past the
report's `0a1e0236c3`):

- **Confirmed:**
  - the `wait_on` chaining and `line_count >= floor` in `bugyi-chops`;
  - its `sase>=0.17.0,<0.18.0` pin;
  - `%wait` re-injection after the first VCS-tag line (`_after_workspace_line_index`,
    now at lines 447-453, not 456-462);
  - the runner's use of `info.wait_names` for `resolve_wait_chat_paths` and
    `build_output_variable_namespaces` (`src/sase/axe/run_agent_runner_launch.py`
    ~376-383);
  - `require_settled_waits = True` in `src/sase/core/agent_launch_facade.py`;
  - the `newer_schema` swallow;
  - no swap-guard use in the coordinator (only `_lumberjack_core.py` and
    `launch_swap_retry.py` use it);
  - the ISO `started_at` → `convert_timestamp_to_artifacts_format` backfill bug in
    `_chop_batch_recovery_resume_ordinary_history.py` /
    `_chop_batch_recovery_resume_ordinary_replay.py`;
  - no `sase axe batch` subcommand in `src/sase/main/parser_ace.py`;
  - the coordinator is spawned only when in-process admission leaves the plan incomplete
    (`src/sase/agent/launch_admission.py`), so a one-proposal batch spawns none.
- **Contradiction, where the plan follows the code:** the report says to "stop and
  respawn" a stale pre-fix coordinator with `stop_launch_admission` plus typed recovery.
  `stop_launch_admission` sends SIGTERM, and `install_coordinator_signal_flag()` maps
  SIGTERM/SIGINT to _cancellation_, so `AdmissionEngine._cancel_open_units` would cancel
  every open unit instead of resuming it. This plan therefore does not auto-replace
  legacy coordinators by default (see decision `legacy_coordinator`).
- **Refinement, where the plan follows the code:** the report suggests
  `os.waitpid(-1, os.WNOHANG)` to reap zombies. CPython's `Popen` converts a status
  stolen by another reaper into `returncode == 0`, so an any-child reap could mask a
  failing `%if` or proc subprocess as success. This plan reaps only the runner PIDs the
  coordinator itself spawned.
- **Minor:** an idle coordinator backs off exponentially to `MAX_IDLE_POLL_SECONDS`
  rather than spinning flat at 1s. Either way it never makes progress.

### Fixed choices for the report's remaining open questions

The plan-decision limit is five, so these defaults from the report are adopted as fixed
requirements rather than reviewer decisions:

- **Priority sort key:**
  `(severity_rank, tree_rank, line_count is None, -line_count, path)`. Violation
  (`>1000`) sorts before warning (`>850`) before FYI (`>700`). Within a band, trees
  follow `vars.trees` order (`src` before `tests`).
- **Scan cadence:** `run_every: 10m`. Inhibited ticks do not advance the cadence
  (`_lumberjack_chop.py`, `update_timestamp=... outcome.advances_cadence`). A split that
  takes 10 minutes or more is therefore followed by the next scan within one 60s routine
  tick, and a fast crash backs off for the rest of the 10 minutes.
- **Zombie reaping:** targeted Python reaping lands in `coordinator-swap`. The root fix
  in `sase-core` (`spawn_prepared_detached_process` in
  `crates/sase_core_py/src/agent_launch/mod.rs` should double-fork or reap) is recorded
  as a follow-up, per `decisions:rust-core-required`.
- **Bead disposition:** `wait-fail-fast` resolves `sase-20m` and `toobig-queue` resolves
  `sase-1gn`. `sase-21y` (two existing unused-public symbols breaking Master Gate) stays
  separate; `split-macro` only prevents recurrences.
- **`dependency_failed` representation:** reuse the existing terminal `skipped` phase,
  with a `dependency_failed: <identity> <outcome>` message. This needs no new Rust phase
  or wire change. AXE mirroring surfaces it distinctly from `%if` no-op skips.
- **Rust boundary:** the success gate stays in the AXE Python adapter. It belongs to
  AXE's own runner-wait re-injection policy, and the Rust planner deliberately resolves
  failed waits as settled outcomes so `%if` predicates can inspect them. A planner-level
  "success-required" wait kind is a follow-up only if another frontend needs it.

## Phase `wait-fail-fast`

**Repo:** `sase`. **Folds:** `sase-20m`. Read `sase/memory/lint_and_test.md` before
finishing, and read `sase/memory/sase_beads.md` before resolving `sase-20m`.

1. In `make_axe_chop_agent_dispatcher._dispatch`
   (`src/sase/axe/_chop_typed_admission_dispatch.py`), after
   `_resolve_effective_wait_from_metadata` finds a launched local ancestor (receipt
   identity present, and no `dispatch_target` on that unit), determine how the ancestor
   settled:
   - Run `launched_agent_settlement` (`src/sase/agent/launch_producer_settlement.py`)
     over the ancestor's admission state: identity plus the receipt producer evidence
     `artifacts_dir`, `pid`, and `process_identity`.
   - `require_settled_waits` guarantees that the direct predecessor has settled. A
     relinked ancestor has settled transitively, because a skipped intermediate ran its
     own check only after its own wait settled.
2. If the settlement exists and did not succeed, do not call the launcher. Return a
   non-launch dispatcher result that the engine journals as terminal `skipped` with
   message `dependency_failed: <ancestor identity> <outcome>`, mirroring the existing
   `cancelled_before_dispatch` extra-flag path in `AdmissionEngine._apply_action`
   (`src/sase/agent/launch_admission_engine.py`):
   - Verify that the Rust `reconcile_admission_journal` accepts `dispatching → skipped`
     the way it accepts `dispatching → cancelled`. If it does not, run the dependency
     check before the `dispatching` entry, for example through an optional pre-dispatch
     hook on the dispatcher.
   - Release the unit's hold as other terminal phases do (`_journal` already does this
     for `skipped`).
   - No `sase-core` change is expected. If one proves necessary, stop and record a
     `PROPOSED FOLLOW-UP:` note.
3. **Cascade:** a dependent of a `dependency_failed` unit relinks, through the existing
   nearest-launched-ancestor walk, to the same failed agent and also fails fast. The
   batch then reaches all-terminal and closes.
4. **Unchanged paths:**
   - A succeeded ancestor still gets `%wait:<name>` injected, so `wait_context` and
     `sase_var` output namespaces keep working.
   - Remote (`dispatch_target`) ancestors keep today's behavior.
   - If settlement is unexpectedly `None` (index busy), dispatch with the named wait as
     today.
5. Make AXE's typed lifecycle mirroring (`_chop_typed_admission_mirroring.py` /
   `_chop_lifecycle_typed_admission.py`) record `dependency_failed` dependents
   distinctly in chop run history and clan summaries, not as successful `%if` no-op
   skips.
6. **Fix `%wait:` splicing:** `_after_workspace_line_index` returns `index + 1` after
   the first line containing a VCS workflow tag, even when that line continues with
   prose (`#gh:gh_sase-org__sase Can you help me split...`). When the tag line carries
   prose after the tag, split the tag onto its own line, or insert the `%wait:` line in
   the directive header before the tag, so the directive never lands inside a sentence.
7. Update the `wait_on` paragraph in `docs/reference/automation/scheduler-jobs.md` to
   cover the fail-fast rule (read `sase/memory/docs_writing.md` first).
8. **Tests** (extend `tests/test_axe_chop_proposal_launch_clan_dispatch_e2e.py` or
   siblings):
   - a failed predecessor and a dismissed or killed predecessor each produce zero
     launcher calls for the dependent and a `skipped`/`dependency_failed` journal entry,
     and the batch completes;
   - a three-unit cascade;
   - a succeeded predecessor keeps its `%wait:` injection;
   - a remote ancestor is unchanged;
   - an inline-`#gh:` prompt gets its `%wait:` on a directive line.
9. Finish with `sase tool run check`.

> [!decision] failed_wait_policy = strip_wait Instead of steps 1-5, stop calling
> `_add_named_wait_to_prompt` for local (non-`dispatch_target`) predecessors, and accept
> that pipeline dependents lose `wait_context` and `sase_var` namespaces and run even
> after a failed predecessor. Update the docs to say so. Keep the `%wait:` splicing fix
> only for remote predecessors.

## Phase `coordinator-swap`

**Repo:** `sase`. Read `sase/memory/lint_and_test.md` before finishing.

1. **Boot snapshot and lifecycle record.** In `launch_admission_coordinator.main()`:
   - call `snapshot_boot_swap_generation()` first and build
     `swap_guard = long_lived_swap_guard()` (`src/sase/core/code_swap_epoch.py`; expose
     a small public getter for the current generation if one is needed);
   - extend `run_coordinator_in_bundle` (`src/sase/agent/launch_admission.py`) to accept
     `pause_requested` and pass it to `AdmissionEngine`, which already returns paused
     progress at safe boundaries between actions;
   - add `swap_generation` (the boot generation) to the `started.json` marker;
   - append one structured line per lifecycle event to `coordinator.log`: boot (pid,
     generation), pause or re-exec reason, and exit reason. The log is empty today.
2. **Re-exec.** When `progress.paused` comes from the swap guard:
   - let the existing `finally` release `launch_admission/lock`;
   - call `wait_for_code_swap_writer(timeout_seconds=120.0)`;
   - then
     `os.execv(sys.executable, [sys.executable, "-m", "sase.agent.launch_admission_coordinator", str(response_dir)])`.

   Confirm that `live_coordinator_pid` (`launch_admission_store.py`) still recognizes
   the same PID after exec through `process_identity_matches`, and that the paused exit
   neither notifies completion nor marks the outer chop batch paused.

3. **Handle `newer_schema`.** In `named_agent_settlement`, when `IndexLookupUnavailable`
   has `availability == "newer_schema"`:
   - set a process-level code-skew flag (a tiny setter or getter in a neutral module)
     and keep returning `None`;
   - keep transient states (`busy`, rebuilding, and others) returning `None` as today;
   - have the coordinator's `pause_requested` predicate check
     `swap_guard() or skew_flag()`;
   - bound the re-execs with an environment counter (for example
     `SASE_LAUNCH_ADMISSION_REEXECS`). After three consecutive re-execs that still see
     `newer_schema` with no swap-generation change, log the condition, send one operator
     notification through the existing notification path, and exit nonzero without
     cancelling. The bundle stays resumable by typed recovery.
   - In-process callers (TUI, LaunchApproval, AXE in-process admission) are unaffected:
     they exit when blocked anyway.
4. **Reap spawned runners.** After each dispatch and at each idle boundary, call
   `os.waitpid(pid, os.WNOHANG)` for each runner PID this coordinator spawned (from
   `AgentLaunchResult.pid` in `engine.results`), ignoring `ChildProcessError`. Never
   call `waitpid(-1)`. Check whether `sase.ace.hooks.processes.is_process_running`
   reports zombies as alive. If it does, note that in the commit message, because
   unreaped children also delay `pid:`-identity settlement.
5. **Staleness helper.** Add a helper, for example
   `coordinator_code_stale(response_dir) -> bool`, that reports a live coordinator as
   stale when its `started.json` lacks `swap_generation`, or records one older than the
   last completed swap once the grace window has passed. `batch-cli` consumes it.

   > [!decision] legacy_coordinator = sigkill_respawn Also, in
   > `src/sase/axe/_chop_batch_recovery_resume_typed.py`: when the typed coordinator is
   > live, stale, and has no unit in `dispatching`, send SIGKILL (never SIGTERM, which
   > cancels) and let typed recovery respawn the coordinator on current code. Add a test
   > proving that pending units resume and are not cancelled.

6. **Tests:**
   - a swap-guard pause leads to an `execv` call (monkeypatched);
   - `newer_schema` sets the flag and pauses, `busy` keeps polling, and the bounded
     re-exec exits nonzero without cancelling;
   - reaping touches only spawned PIDs;
   - `started.json` carries `swap_generation`, and `coordinator.log` lifecycle lines are
     written;
   - the staleness helper.
7. Note the coordinator re-exec behavior under Agent Launch Flow in
   `docs/contribute/architecture.md` (read `sase/memory/docs_writing.md` first).
8. Record a `PROPOSED FOLLOW-UP:` note for the `sase-core` double-fork in
   `spawn_prepared_detached_process`, followed by a `sase-core-revision.txt` ratchet.
9. Finish with `sase tool run check`.

## Phase `batch-cli`

**Repo:** `sase`. Read `sase/memory/cli_rules.md` before adding commands,
`sase/memory/docs_writing.md` before docs edits, and `sase/memory/lint_and_test.md`
before finishing.

1. **`sase axe batch list [--routine R] [--job J] [--json]`.** Register it beside the
   existing `job`/`routine` groups in `src/sase/main/parser_ace.py`, and dispatch it
   from `src/sase/main/axe_handler.py` or its existing handler. Each pending chop batch
   (`chop_batch_store` / `_chop_batch_recovery_queries.py`) shows:
   - routine, job, batch id, clan, and status;
   - launched and remaining counts;
   - typed coordinator PID, liveness, and the stale-code flag from `coordinator-swap`.

   The command must work when the Agents tab shows zero member rows.

2. **`sase axe batch cancel (--clan CLAN | ROUTINE JOB [BATCH_ID]) --reason TEXT`.** It
   calls `cancel_chop_batches_for_clan` (`src/sase/axe/_chop_batch_recovery_cancel.py`)
   so cancellation is persisted first. It then cancels the typed coordinator through the
   existing typed cancellation path (`cancel_typed_launch_request` or
   `stop_launch_admission`; SIGTERM means cancel there). It prints what it cancelled,
   reports whether each coordinator exited, and refuses ambiguous selectors.
3. **Fix the backfill timestamps.** In `backfill_launched_history_descriptors`
   (`src/sase/axe/_chop_batch_recovery_resume_ordinary_history.py`), stop passing ISO
   `started_at` as `payload.timestamp` with an empty `artifacts_dir`:
   - carry the chop-agent record's `artifacts_timestamp` (`src/sase/axe/chop_agents.py`)
     and `record_artifacts_dir(record)` (`src/sase/axe/_chop_lifecycle_completion.py`);
   - make `resumed_launch_descriptor` (`_chop_batch_recovery_resume_ordinary_replay.py`)
     prefer an explicit `artifacts_timestamp` over converting `timestamp`.
4. **Docs:** add the new subcommands to the `sase axe` CLI reference.
5. **Tests:**
   - list and JSON output over a fixture store, including a stale coordinator;
   - cancel by clan and by routine/job, with the persisted cancellation asserted;
   - a backfill descriptor carries a valid 14-digit artifacts timestamp and a real
     artifacts dir.
6. Finish with `sase tool run check`.

## Phase `split-macro`

**Repo:** `sase`. The only file this phase changes is `src/sase/macros/split_file.md`
(plus any macro tests that pin its body). Consult the macros reference memory first and
the lint-and-test reference memory before finishing. Add to the macro:

- Add the rule that a helper used only inside its defining module, plus tests, must stay
  `_`-prefixed. Test imports do not keep a public name alive in Symvision; only
  production use from another module justifies a public name. This prevents the
  `02541b8b7a`/`dae704a32d` regressions tracked in `sase-21y`.
- If `just _lint-symvision` fails because `sase/repos/linked/sase-bob` is missing, tell
  the agent to run `sase repo open sase-bob -r "Resolve Symvision external URI pragmas"`
  and rerun.

Keep the existing 500-line, facade, and lint-order guidance. Update any macro render or
golden tests that pin the body, then finish with `sase tool run check`. Do not fix the
two existing `sase-21y` symbols here.

## Phase `toobig-queue`

**Repos:** `bugyi-chops` (`sase repo open gh:bbugyi200/bugyi-chops -r "..."`) and
`chezmoi` (`sase repo open chezmoi -r "..."`). Read each repo's `AGENTS.md` if present.
The host commits both opened checkouts. **Folds:** `sase-1gn`; read
`sase/memory/sase_beads.md` before resolving it.

1. **`src/bugyi_chops/toobig_split.py`:**
   - Sort entries before selection with the fixed sort key above. `_classify` gives the
     severity band, and the tree rank is the entry's tree index in `vars.trees`.
   - Add `vars.max_proposals`, default `1`, a positive integer, read the same way as
     `trees` and `limits`.
   - Add `vars.min_floor`, default `min(limits)`. Never propose a file at or below the
     floor, and change `_admission_prompt` to the strict `(( line_count > floor ))`,
     matching `toobig`'s `>` semantics.
   - Emit every proposal with `wait_on=None`.
   - When more than one file is selected, prefix proposals 2..k with a bare `%wait\n`
     before `%if::`. First verify, against the sase that runs on athena, that a bare
     `%wait` becomes an admission-order wait without a runner-level named `%wait`, so a
     failed predecessor cannot park its successor. If it does inject a runner wait,
     reject `max_proposals > 1` with a clear config error instead, and record a
     `PROPOSED FOLLOW-UP:` note.
   - Update the report and the clan summary to show selected-of-backlog (for example
     `1 OF 56 FILES`) and mark cooled-down files. Update the `main()` description
     ("Propose chained ...").
2. **Cooldown ledger.** Store it at
   `${XDG_STATE_HOME:-~/.local/state}/bugyi-chops/toobig_split/<project>.json`, keyed by
   `(path, sha256 of file bytes)` with proposal timestamps:
   - skip a key that has `>= vars.max_attempts_per_window` (default `2`) proposals
     within `vars.cooldown_hours` (default `24`), and prune older timestamps;
   - when every candidate is cooling, fall back to plain priority order;
   - write the ledger atomically after proposals are emitted;
   - `cooldown_hours: 0` disables the ledger, and an unreadable or corrupt ledger
     degrades to no cooldown without failing the scan.

   > [!decision] retry_cooldown = no Skip the ledger and its vars entirely. Selection is
   > stateless worst-first, and a file that fails repeatedly is retried every scan until
   > its content changes.

3. **Tests and packaging (`sase-1gn`):**
   - widen the `pyproject.toml` `sase` range to include the 0.19.x line that athena
     runs;
   - replace the removed `sase.agent.names.get_reserved_family_names` monkeypatches with
     current name-reservation seams;
   - update the `%queue` and wait-runner prompt assertions to the current planner
     contract;
   - add tests for:
     - worst-first ordering across bands and trees;
     - `max_proposals` with `wait_on=None`;
     - the `== floor` boundary not proposed;
     - cooldown skip and the all-cooled fallback;
     - ledger corruption;
     - the bare-`%wait` prefix (or the config error).
   - Run the repo's `just check` (lint, test, build) in its own local `.venv`. Make sure
     `BUGYI_CHOPS_VENV_BIN` is unset so nothing installs into a global environment. Also
     run the toobig tests against the dev sase venv
     (`PYTHONPATH=src <sase venv>/bin/python -m pytest tests/test_toobig_split.py`).
4. **chezmoi `home/dot_config/sase/sase_athena.yml`**, in the routine lane holding
   `jobs.toobig_split`:
   - set `run_every: 10m` and `vars.max_proposals: 1`;
   - keep `trees`, `limits`, and the `inhibit_if: agent_clan: { name_prefix: toobig- }`
     guard;
   - rewrite the lane and job `description` blocks, which currently say "every 60
     minutes" and "sequential clan", to describe single-file worst-first dispatch with
     the cooldown;
   - run whatever config or description validation the chezmoi `AGENTS.md` prescribes;
   - do not run `chezmoi apply`. `athena-cutover` deploys it.

> [!decision] max_proposals = three Default `vars.max_proposals` to `3` in both the job
> code and the chezmoi config, and make the bare-`%wait` serialization (and its
> verification) the default path rather than an opt-in.

> [!decision] split_floor = warning_850 Default `vars.min_floor` to the middle limit
> (`850`) in the job and set `vars.min_floor: 850` in the chezmoi config. Files in the
> FYI band are reported but never proposed.

## Phase `athena-cutover`

**Commit-free.** This phase only runs and verifies commands. Global installs are
human-only (`decisions:global-install-is-human-only`), so the deploy goes through one
`/sase_gate`. Creating that gate ends the turn, and the gate's follow-up owns execution
(`decisions:handoffs-end-through-host-completion`).

1. Confirm that `wait-fail-fast`, `coordinator-swap`, `batch-cli`, `split-macro`, and
   `toobig-queue` have landed on the `master` branches of `sase`, `bugyi-chops`, and
   `chezmoi`.
2. Inspect the live state read-only:
   - is the `toobig-bh` batch still pending, and is its typed coordinator (originally
     PID `3451766`) alive and stale? Use `ps` now and `sase axe batch list` once it is
     installed;
   - which `toobig-` agents are `RUNNING` or `WAITING`?
   - how is `bugyi-chops` installed on athena? Check for an editable checkout and its
     location.
3. **Ordering matters.** Deploy the new `bugyi-chops` and chezmoi config _before_
   cancelling `toobig-bh`. The wedged batch currently holds the `toobig-` inhibit, and
   cancelling it under the old job code would let the next tick launch another full
   alphabetical `wait_on` chain.
4. Propose one gate whose command bundle does the following, idempotently, skipping any
   step whose target state already holds:
   - globally install the landed `sase`, the way the user normally does it from the sase
     primary checkout;
   - update or reinstall `bugyi-chops`;
   - run `chezmoi apply` for the sase config;
   - run `sase axe batch cancel --clan toobig-bh --reason "toobig_split fix cutover"`;
   - verify that the old coordinator PID exited, and terminate it only if it is still
     alive and stale;
   - dry-run `sase axe job run -n -L run_every 'toobig_split[sase]'`, adjusting the
     command to the real routine and job names.

   The gate's summary must state the expected outcome: exactly one proposal, for the
   current worst file (today `src/sase/ace/tui/modals/statistics_pane_rendering.py`, 965
   lines), with no `%wait` directive and no detached coordinator.

5. If everything is already deployed and the batch is gone, propose only the dry-run
   verification, or report that no action is needed.

## Non-goals and follow-ups

- **No runner-level change to `%wait`.** A runner parked on a failed agent today stays
  parked; fail-fast only stops new ones from being spawned. `athena-cutover` clears the
  existing waiters.
- **`sase-core` double-fork** in `spawn_prepared_detached_process`, with a
  `sase-core-revision.txt` ratchet: recorded by `coordinator-swap` as a follow-up
  (`decisions:rust-core-required`).
- **`sase-21y`** (fixing the two existing unused-public symbols): stays its own bead.
- **No change to `just check` or `just check-full`:** `toobig` stays out of both, and CI
  enforces the `>1000` violation (`decisions:check-full-is-explicit`,
  `decisions:ci-two-speed-split`). Every `sase` phase verifies through
  `sase tool run check` (`decisions:guarded-recipes`).
- **Memory:** no memory or agent-instruction change is planned. The work leaves no
  memory note false: the existing lint-and-test guidance already says `toobig` is
  excluded from `just check`, which this epic keeps true.
