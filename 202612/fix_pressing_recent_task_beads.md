---
tier: epic
title: Fix the most pressing defects behind the last day of task beads
goal: 'Master CI is green again, Rust builds and sase update work on every host, and
  the scheduler jobs that filed error digests in the 24-hour window stop failing,
  with every task bead those defects produced closed with evidence.

  '
phases:
- id: master-green
  title: Clear every deterministic failure on the master tip
  depends_on: []
  size: small
  description: 'master-green: privatize five unused public symbols, caption five completion
    slots, update one stale parser test, and bring one docs page under budget so Master
    Gate passes (sase-21y).'
- id: rust-cache
  title: Stop a broken sccache server from failing Rust builds
  depends_on: []
  size: medium
  description: 'rust-cache: make the chezmoi rustc wrapper fall back to the real compiler
    when sccache itself fails, pin a durable server temp directory, and check whether
    athena still needs recovery (sase-1sp).'
- id: update-lock
  title: Release the code-swap lock once a strand escalation has launched
  depends_on:
  - master-green
  size: medium
  description: 'update-lock: make sase run adopt and release the guarded-exec lock
    handoff so escalation agents stop blocking sase update for their whole run (sase-22h).'
- id: update-path
  title: Find just and cargo when sase update runs over non-login SSH
  depends_on:
  - master-green
  size: small
  description: 'update-path: resolve just and put the cargo bin directory on the Rust
    rebuild steps'' PATH, and fail before any checkout moves when a tool is missing
    (sase-225).'
- id: scheduler-errors
  title: Fix the replayed-launch error and the escalation job timeouts
  depends_on:
  - master-green
  size: medium
  description: 'scheduler-errors: suppress matching launch replays on finished incidents,
    verify task triage and measure the eligible escalation_chop path to fix its 40-second
    timeouts (sase-22i, sase-21u).'
decisions:
  restart_cache_server:
    ask: Should the rust-cache phase restart athena's shared sccache server once?
    default: true
    why: Restart only if a fresh probe confirms the server still fails to create its
      temp directory.
    answer: true
proposed_by: bbugyi200.athena.1pj--review
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 17:55:03
status: done
bead_id: sase-22l
---

- **PROMPT:** [prompts/202612/fix_pressing_recent_task_beads.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/fix_pressing_recent_task_beads.md)
- **BEAD:** [sase-22l](https://github.com/sase-org/sase--beads/blob/main/pages/sase-22l/README.md)

# Fix the most pressing defects behind the last day of task beads

## Context

22 task beads were created in the 24 hours before planning (2026-12-20 17:00 to
2026-12-21 17:00 EST). All 22 were read. The CI failures were reproduced on master
`8b050c90ac` and the cache failure on athena. The update failures are based on the bead
reports and code review. "Pressing" here means it is failing now, or it blocks a
release, an update, or other agents.

| Bead                  | Defect                                                                                                 | Phase              |
| --------------------- | ------------------------------------------------------------------------------------------------------ | ------------------ |
| `sase-21y` (+8)       | Master Gate red on every push checked since `02541b8b7a`; blocks `sase-21t.3` and the SASE 0.19.1 gate | `master-green`     |
| `sase-1sp` (+1 today) | Cacheable Rust compiles on athena failed with exit 254                                                 | `rust-cache`       |
| `sase-22h`            | Escalation agents hold the code-swap lock, so `sase update` stalls                                     | `update-lock`      |
| `sase-225`            | `sase update` over SSH moves checkouts, then cannot rebuild Rust                                       | `update-path`      |
| `sase-22i`            | Recurring scheduler error digests                                                                      | `scheduler-errors` |
| `sase-21u`            | `bead_task_triage` timeouts; already fixed, needs verifying and closing                                | `scheduler-errors` |

`sase-1sp` was filed on 2026-11-12, outside the 24-hour window. It is included because
it was hit again on 2026-12-21 and failed the athena update described in `sase-22h`
note 2. Fixes in this epic cannot roll out through `sase update` on athena while a
needed Rust rebuild fails.

### Left out on purpose

- **Already owned:** `sase-22a` and `sase-220` are in progress. `sase-21w` and
  `sase-223` are closed.
- **Needs a human:** `sase-224` (PyPI storage). Run 50862800354 estimated another 22
  releases, about 22 days at one release a day or 5 days at the measured 4.32 per day.
  Reclaiming space means permanent deletion with a live TOTP code, which
  `docs/pypi-retention.md` in sase-core reserves for a human.
- **Clears itself:** `sase-222` (install canary). The macOS job was cancelled after 15
  minutes with no runner and no steps, and the Linux install passed. The next green
  scheduled run closes the upstream issue.
- **Lower urgency defects:** `sase-21x` (wrong `sase agent wait` verdict after a monitor
  retry) is the next one to pick up. `sase-228` is mitigated by the Python reaper.
  `sase-226` is a flake that did not reproduce.
- **Feature proposals:** `sase-21v`, `sase-227`, `sase-22b`, `sase-22c`, `sase-22d`,
  `sase-22e`, `sase-22f`, `sase-22g`.

### Governing decisions

- `decisions:check-full-is-explicit` and `decisions:guarded-recipes`: verify with
  `sase tool run check`, never `just check-full` or a raw guarded recipe.
- `decisions:ci-two-speed-split`: Master Gate is the per-commit signal that must go
  green.
- `decisions:below-floor-strands-escalate`: strand recovery stays on. Fix its speed; do
  not narrow which strands it handles.
- `decisions:rust-core-required`: no Python copy of core transition rules.
- `decisions:global-install-is-human-only`: no phase runs `just install` or
  `just install-dev`.
- `decisions:host-owned-completion`: the host commits after a phase ends, so commit SHAs
  are only known at landing.

### Rules for every phase

1. Fetch first. Read your task bead again and check recent history: several of these
   beads are `ready` and could be launched separately. If someone else already fixed
   part of it, verify that part and do only the rest.
2. Re-run the reproduction before editing, using isolated fixtures for launches and
   updates. Line numbers below are from `8b050c90ac`.
3. Run `just fix`, then `sase tool run check`, for changes in the sase repo. Run
   `sase repo open sase-bob` first, or Symvision reports false URI-pragma errors.
4. Record evidence with `sase bead note` on your phase bead. Do not close the task
   beads: the land agent does that once the commits exist.
5. Record anything new as a `PROPOSED FOLLOW-UP:` note on your phase bead.

## master-green

`sase-21y` names two symbols, but Symvision stops `just check` before later gates run,
so other failures piled up behind it. All four groups below reproduced locally. Master
Gate run 50905699163 confirms 1–3. Its lint job stopped before `docs-lint` ran.

1. **Unused public symbols.** Each is used only in its own file and in tests. Prefix
   each with `_` and update callers and tests. Do not add `--epic-symbol` rows or
   pragmas.
   - `projected_detail_row_version` in
     `src/sase/ace/tui/actions/agents/_display_detail_projected.py`
   - `provider_badge_markup` in `src/sase/ace/tui/modals/_plan_approval_view_verdict.py`
   - `EvidenceResolver` in `src/sase/sdd/evidence_resolution.py`; also drop it from
     `__all__`
   - `default_tracking_tip` and `path_at_tip` in
     `src/sase/sdd/evidence_resolution_documents.py`

   The last three came from `dev-1f.1`. The phases after it are in other repos and use
   the `sase artifact resolve` command, not these names. sase-bob has its own unrelated
   `EvidenceResolver` protocol. Check whether the `dev-1f` land agent fixed them first.

2. **`tests/completion/test_kind_coverage.py::test_every_value_slot_is_kinded_choiced_or_hinted`.**
   Five slots have no caption: `artifact resolve` `items`; `axe batch cancel`
   `batch_id`, `clan`, and `job`; `axe batch list` `job`. No `ValueKind` fits them, so
   add free-form `text` hints in `src/sase/completion/kinds.py`. Before adding a dest to
   the global hint table, check that it does not mislabel another command that uses the
   same dest. Then run `just sync-completion-spec`.
3. **`tests/main/test_parser_command_help.py::test_axe_parser_has_no_ensure_watchdog`.**
   `f533b0bd82` added the public `sase axe batch` group on purpose. Add `batch` to the
   test's expected commands and usage string. Keep the assertion that `ensure` is
   absent.
4. **Docs budget.** `docs/reference/automation/scheduler-jobs.md` is 6,058 words against
   a cap of 6,000. Read `docs_writing.md`, then tighten or move one self-contained
   section. Leave at least 150 words of room. Do not raise the cap, and keep inbound
   anchors working.

Verify with the two test files above plus the tests that import the renamed symbols,
then `just _lint-symvision`, `just docs-lint`, and `sase tool run check`. The other lint
gates already passed at planning time: `toobig`, the Footprint catalog, and the
completion spec.

Two tests failed once each on recent master runs and did not recur on the tip:
`test_create_y_submits_project_create` and
`test_ctrl_g_minus_adds_bottom_pane_from_insert`. Do not chase them here. If one fails
again, record it.

## rust-cache

This phase works in the chezmoi repo (`sase repo open chezmoi`).

**What is wrong.** `home/bin/executable_sase-rustc-wrapper` ends its healthy-cache
branch with `exec sccache "$compiler" "$@"`, so a failure inside sccache becomes a build
failure. The running server was started by a build whose `TMPDIR` was a short-lived
directory under `~/.cache`. After its deletion a trivial library compile through the
wrapper exited 254 with `sccache: error: Failed to create temp dir`. The directory was
recreated at 17:04 EST while the same server was running. The wrapper still has no
fallback, and the directory can disappear again. Compiles sccache does not cache, such
as a plain binary, still pass, so probe with a library crate.

**Recover the server.** First probe with a trivial `--crate-type lib` compile through
the installed wrapper on athena and record the result.

> [!decision] restart_cache_server Only if the server still reports the missing temp
> directory, create the durable directory from step 4. Then stop the shared server
> through its socket (`SCCACHE_SERVER_UDS=/mnt/poseidon/sccache/sccache.sock`) and start
> it again with the same `SCCACHE_*` settings and the durable `TMPDIR`. Set
> `CARGO_INCREMENTAL=0` on the server commands too (athena's sccache 0.10.0 rejects even
> `--version` with it set to 1). Probe again and record both results. For any other
> initial result leave the server alone.

> [!decision] restart_cache_server = no Leave the server running. Record the probe
> result and the exact restart commands in the phase note. Builds will work uncached
> once the wrapper is deployed.

**Fix the wrapper.**

1. Run sccache without `exec` and tell sccache's own failures apart from compiler
   failures. Fall back to the real compiler, once, only when sccache exits non-zero
   **and** its stderr has a line beginning with sccache's own error marker
   (`sccache: error:` or `sccache: encountered fatal error`). A normal compile error
   must return the compiler's status without a second compile.
2. Cargo parses the compiler's stderr. On fallback, do not replay the discarded sccache
   output as compiler output. Return the real compiler's status even if it fails. In
   every other case pass stdout, stderr, and the exit status through unchanged.
3. Check whether the installed sccache honors `SCCACHE_IGNORE_SERVER_IO_ERROR=1`. If it
   does, set it for transport errors. It does not replace step 1, because the
   temp-directory failure is reported by a reachable server.
4. Give the sccache branch a durable `TMPDIR` on the cache volume, under
   `POSEIDON_SCCACHE_DIR`, and create it if missing. If it cannot be created, run the
   real compiler. Never fall back to a cache on the root filesystem.
5. Keep the incremental routing split, the environment normalization, and the direct
   metadata path as they are.

Add cases to `tests/bash/sase_rustc_wrapper_test.sh`: transport failure (exit 2), fatal
server failure (exit 254), a failing uncached retry, a genuine compiler failure whose
JSON quotes the error marker, a cached success, the durable `TMPDIR`, and an uncreatable
`TMPDIR`. Assert exact output and invocation counts with an append-only log (the current
stub overwrites its argv file). Run that file and the repo's own checks.

## update-lock

**What is wrong.** `launch_strand_escalation`
(`src/sase/agent/strand_escalation_launch.py:371`) wraps `sase run <prompt>` in
`guarded_exec_argv`. The bootstrap (`src/sase/dev_update/code_swap_guarded_exec.py`)
takes the shared code-swap lock and hands the open descriptor over through
`SASE_CODE_SWAP_LOCK_FD`. Only `sase bead work` consumes that marker. `sase run` ignores
it, so the detached agent runner inherits the descriptor and holds the lock until it
exits. Updates on athena waited 297 s, 702 s, and 26 minutes because of this.

**Fix.**

1. Make the `sase run` launch path (`launch_query` in
   `src/sase/main/query_handler/_launch.py`) adopt the handoff **when the marker is
   present**, hold it only while launching, and release it before the command returns.
   Reuse the adoption code in `src/sase/dev_update/code_swap_lock.py`, which already
   consumes the marker, validates the descriptor, and restores close-on-exec. The runner
   must be spawned after adoption. Use a short holder label such as `("sase", "run")`,
   since passing `sys.argv` would write the full prompt into the holder file and show
   part of it in update progress.
2. A plain `sase run` with no marker must behave exactly as it does today.
3. Do not deadlock. `launch_query` can wait for a swap and re-exec itself
   (`defer_launch_for_code_swap`, `retry_launch_after_code_swap`). Release the shared
   lock before any such wait, as `handle_bead_work` does. If acquisition fails or a swap
   completed since boot, leave the lock context before retrying and never fall through
   to spawn if re-exec fails.
4. Correct the module docstrings that say only `sase bead work` receives the handoff.

**Tests.** The current launcher test stubs `guarded_exec_argv`, so nothing covers the
real handoff. Add a regression test that runs the real bootstrap into the `sase run`
launch path with a stand-in runner that permits descriptor inheritance
(`close_fds=False`), then asserts that the runner has neither a descriptor for the lock
inode nor the marker, and that an exclusive lock succeeds while the runner is still
alive. Model it on `test_guarded_exec_reader_lock_does_not_leak_to_inheriting_child` in
`tests/dev_update/test_code_swap_guarded_exec.py`. Confirm it fails without the fix.
Also cover the no-marker path, launch failure, and release-before-wait.

Closing inherited descriptors in sase-core's spawner is out of scope. It overlaps
`sase-228`, and adoption already restores close-on-exec. Escalation agents that are
already running keep the lock until they exit.

## update-path

**What is wrong.** `src/sase/dev_update/_plan_reconcile.py:103` runs a bare
`("just", "rust-dev-install-uv-tool")`. Over `ssh apollo 'sase update -j'`, PATH lacks
`~/.cargo/bin`, so the step fails after the checkouts have already moved forward.
`src/sase/mode_switch/plan.py:278` runs the same command.

**Fix.**

1. Add one shared helper that finds a tool with `shutil.which`, then in `~/.cargo/bin`.
   Use it for `just` in both places.
2. Resolving `just` alone is not enough. The recipe checks for `uv`, calls `just` again
   and needs `cargo`, so the step's environment must also carry a PATH that includes the
   directories where the tools were found. Extend `_rust_dev_install_env` and its
   mode-switch counterpart without dropping the caller's PATH.
3. Use the same helper for the `shutil.which("cargo")` check at
   `src/sase/dev_update/_plan_roots.py:261` and the earlier `which_fn("cargo")` gate at
   `src/sase/mode_switch/plan.py:189`. Otherwise mode switching never plans the rebuild
   when Cargo is available only by fallback. Preserve the injected lookup and the
   published wheel when Cargo really is absent and the build is optional.
4. When a Rust rebuild is planned and a tool cannot be found anywhere, fail before any
   checkout is fast-forwarded and name the missing tool. Include `uv` in preflight. An
   unavailable reconcile step alone is too late. `execute_dev_update` calls
   `merge_actionable_roots` before `run_reconcile_steps`.

Test both planners with a temporary home and restricted PATH. On a prebuild miss, verify
a stub `just` can find nested `just`, `uv` and `cargo`. Cover a missing required tool
(no merge or reinstall), an ordinary PATH, and the optional wheel case.
`tests/dev_update/test_plan_reconcile.py` and `tests/mode_switch/test_plan.py` pin the
exact command and environment. Preserve the profile and priority checks. Do not run a
real `sase update` on Apollo from this phase.

## scheduler-errors

The digests in the 24-hour window contain three distinct errors.

**1. `staged_handoff_reconcile`:
`illegal escalation incident transition: resolved + launch` (also
`forwarded + launch`).** Housekeeping re-reads old adopted handoffs in pages. For a
finished one, `_persist_escalation_delivery` calls `persist_pipe_escalation_launch`,
which sends `launch` for an incident that already ended. Core rejects it, so the same
origins fail again each time the cursor comes back around. In both affected incidents
the ledger's staged and launch identities match the replay, so there is nothing to
repair.

- Guard redundant delivery in `src/sase/agent/escalation_ledger.py`. When the incident
  is terminal and both nonempty staged and launch identities match, return the existing
  incident in the normal replay result without sending an event or rewriting the ledger.
  Preserve `None` for a missing incident.
- Use one ledger lock for the lookup, guard and any launch transition. Today
  `launch_incident` reads with `incident_by_id`, drops the lock and passes that snapshot
  as `current` to `apply_incident_event`. A concurrent settlement can then be
  overwritten by a stale launch. Use the fresh row inside the locked update and avoid
  nested locking.
- If the identities differ, still send the event so core rejects it. That is a real
  conflict.
- Do not relax the core rule instead. `apply_incident_event` records every replayed
  launch in `duplicate_launch_replays`, so routine housekeeping would distort that
  statistic.
- Check the return shape against all four callers of `launch_incident`.
- Test resolved, forwarded, and mismatched incidents, settlement racing a replay, and a
  reconcile pass over a finished escalation that reports `errors=0`. Assert the terminal
  row and replay count stay unchanged. A duplicate launch while still `launched` must
  retain its existing accounting.

**2. `escalation_chop`: `timed out after 40s`.** Six timeouts on 2026-12-21, in two
clusters that each ended with a pass that reserved a strand incident. Passes with
nothing eligible take about 8 s. A likely contributor is
`_resolve_attachable_strand_session`, which took 23 to 25 s per call when measured
read-only at planning time. It runs **before** reservation, so a pass killed there
leaves no incident. No trace locates the timeouts, and these timings alone do not
account for 40 s. In a 25 s profile:

- `agent_session_snapshot` (`src/sase/agent/_agent_session_attach_candidates.py`) took
  about 12 s. It asks for full history and converts roughly 19,000 records to find one
  session.
- `_ensure_agent_session_name_available` took about 8 s, mostly re-checking whether the
  agent name registry is stale.

Keep the 40 s limit. Verify where the time goes before choosing the fix.

- Time an eligible pass from startup through reconciliation, project scan, eligibility,
  attach, reservation and submission. Flush stage timings as it runs so a killed pass
  leaves evidence. Use isolated state and a stub submission. The job's dry run returns
  before entering `_run_locked`, so it cannot verify this path. The 30 s work budget is
  checked before a candidate and does not bound `reserve_and_launch` itself.
- Load only the records the attach decision needs. Check `lookup_agent_artifacts` (names
  and session targets) and the indexed candidate filter used by
  `src/sase/bead/_stranded_facts_snapshot.py`. Filtering solely by `agent_session` and
  `agent_name` can miss parents that core matches by `workflow_name`. If a new filter is
  needed in sase-core, add it there with binding tests and declare both repos together
  so the host updates `sase-core-revision.txt` as `docs/contribute/rust-backend.md`
  describes. Do not filter with a second Python index.
- Preserve reservation freshness. The display loader and its stale cache cannot decide
  whether a name is free. Test against the existing resolver for attachable, missing,
  foreign-owner, name-taken, workflow-only, dismissed and ambiguous parents, including
  pending siblings, a newly claimed name and an unavailable index.
- Target attach resolution under 3 s on athena against the live index. Compare eligible
  passes before and after, including a late candidate. Verify completion within 40 s and
  one durable submission per episode across retries. If another stage consumes the
  budget, address that stage. A faster lookup alone does not prove the timeout fixed.

**3. `bead_task_triage`: `timed out after 120s` (`sase-21u`).** `faf20ae2fa` landed at
18:36 on 2026-12-20, after the last timeout in the scheduler log at 18:27. None is
logged since, although nine approved launches went through by 17:00 on 2026-12-21, and
the ten most recent passes took 5 to 12 s. Make no code change. Check the log again and
record the result for the land agent. If a new timeout has appeared, treat the bead as
open and find its cause.

## Landing

1. Confirm that each phase's commits are on the fetched default branch of each affected
   repo, including chezmoi. If sase-core changed, check that the CI pin includes its
   commit. Check Master Gate on the exact current sase `origin/master` SHA containing
   `master-green` and recheck the tip before recording success. If it is red, separate a
   known flake from a new failure using evidence. Keep `sase-21y` open until the gate is
   green. `sase-21t.3` is waiting on this result.
2. Deploy the wrapper as the chezmoi repo's instructions say
   (`chezmoi update -a --force` after the commit lands). Review `chezmoi diff` first,
   and stop if it would overwrite unrelated local edits. Then compile a trivial library
   crate through `~/bin/sase-rustc-wrapper` and confirm exit 0.
3. Close the task beads, with the landed SHA as evidence:
   - `sase-21y`, `sase-22h`, `sase-225`, and `sase-1sp`:
     `sase bead close <id> --note "..."`. Closing `sase-21y` also clears the dependency
     on `sase-21t.3`.
   - `sase-22i` and `sase-21u` are Bob beads. Record `sase bead return` on each before
     closing it. Use `faf20ae2fa` as the evidence for `sase-21u`.
   - If a phase fixed only part of a bead, leave it open and note what remains.
4. The scheduler and `sase update` on each host keep running the old code until the
   installed SASE is updated, which is a human action. Say so in the closing note, with
   these checks for afterwards:
   - no new `escalation_chop` or `staged_handoff_reconcile` errors in the next digests;
   - an update started during a strand escalation does not wait for that agent;
   - `ssh apollo 'sase update -j'` completes the Rust rebuild step.
