---
tier: epic
title: Stop hijack recovery from killing slow-booting successors
goal: 'Escalate, Continue, Instruct, and Rerun on a hijacked agent settle reliably
  even when the successor''s runner bootstrap takes longer than 20 s. A recovery whose
  successor dies before acknowledging never stays stuck in RECOVERING…; it returns
  to held with its workspace custody restored, including the bob-cli-us.1--3 record
  that is stuck today.

  '
decisions:
  ack_wait_ceiling:
    ask: How long should the resolver wait for a live successor's bootstrap ack before
      handing settlement to reconciliation?
    choices:
      s180: 180 s; covers the measured p99 (~60 s) and max (~94 s) with headroom
      s300: 300 s; matches the reconcile dispatch bound, but CLI recover can block
        up to 5 min
    default: s180
    why: a still-live successor is never killed at the ceiling, so a longer bound
      only adds blocking
    answer: s180
phases:
- id: ack-wait
  title: Liveness-aware successor confirmation in the recovery executor
  depends_on: []
  size: medium
  description: 'ack-wait: wait for the bootstrap ack while the successor lives, retain
    instead of killing a live pre-ack successor, persist successor evidence right
    after spawn, and verify death of the resolver''s own zombie child.'
- id: core-vacated
  title: Rust reconcile outcome for a vacated successor
  depends_on: []
  size: small
  description: 'core-vacated: add a `vacated` successor observation kind that `hijack_recovery_reconcile`
    turns into return_to_held after the existing resolver-dead and min-age gates.'
- id: reconcile-vacated
  title: Observe vacated successors and restore custody on reconcile
  depends_on:
  - ack-wait
  - core-vacated
  size: medium
  description: 'reconcile-vacated: classify launched-but-dead unacked successors as
    `vacated`, re-pin the held workspace claim before returning to held, ratchet the
    sase-core pin, and prove the stuck bob-cli-us.1--3 shape now reconciles.'
proposed_by: bbugyi200.athena.1kh
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 08:40:46
status: done
bead_id: sase-1wp
---

- **PROMPT:** [prompts/202612/hijack_recovery_ack_timeout.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/hijack_recovery_ack_timeout.md)
- **BEAD:** [sase-1wp](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wp/README.md)

# Plan: Stop hijack recovery from killing slow-booting successors

## Diagnosis

The user hijacked `bob-cli-us.1--3` (codex/gpt-6-luna@xhigh) at 08:20:16 and chose
**Escalate** to `claude/opus@high`. The durable `agent.persist-recover` proc (resolver
pid 1206473) dispatched successor `bob-cli-us.1--4`. The successor was then killed, and
the session has shown **RECOVERING…** ever since. Evidence:

- Proc result `~/.sase/procs/runtime/tm2v9fx62kt4/operation-result.json`: confirmation
  `{"outcome": "retain", "code": "ack_missing"}`. The identity, model, workspace, and
  lineage facts were all true, and `request_in_flight` was false. Then rollback ran with
  `termination: {"state": "force_killed", "survivors": [], "verified_dead": false}`,
  rollback `child_uncertain`, and `custody.restored: false`.
- Admission journal: dispatching at 13:21:15.25Z, launched at 13:21:29.63Z.
- Workspace claim log: the successor's own SIGTERM handler released bob-cli workspace
  #10 at 08:21:49, exactly 20 s after launch. Nothing re-claimed it afterwards.
- Successor artifacts (`…/bob-cli/artifacts/ace-run/202612/06/20261206082129`): it
  booted at 13:21:30.46Z and wrote `finalizer_baseline.json` at 13:21:31.54Z. It was
  still inside `extract_directives_and_write_meta` when it was killed, so it never wrote
  a name, a lifecycle phase, `done.json`, or `hijack_recovery_ack.json`.
- Ledger `~/.sase/agent_hijacks/hijack-bob-cli-us_1--3-0bba32b977eb.json`:
  `state: resolving`, `successor_artifacts_dir: null`, `successor_pid: null`.

### Root cause 1: the 20 s ack wait is shorter than a normal bootstrap

`src/sase/agent/hijack/_recover_confirm_flow.py::_wait_for_successor_ack` polls for at
most `RecoveryDeps.settle_timeout_seconds = 20.0` (`recover_common.py`). The strict
recovery bootstrap writes the ack only at the end of `bootstrap_agent_run`
(`src/sase/axe/run_agent_runner_bootstrap.py::_enforce_strict_recovery_bootstrap`),
after directive extraction and name reservation.

Across 175 agents on this host (Dec 4–6), the time from `booted_at` to the `booting`
lifecycle phase was: median 23.7 s, p90 41.6 s, p95 48.0 s, p99 60.4 s, max 94.0 s. 141
of 175 took longer than 20 s. Escalate therefore fails most of the time; this was not a
one-off.

`confirm_and_settle` also turns **every** non-`settle` confirmation into
`rollback_failed_confirmation`, which SIGTERMs the successor. Rust's
`hijack_recovery_confirm` returns `retain` for `ack_missing`. That means "not proven
yet", not "proven bad". So a healthy successor that is still booting gets killed.

### Root cause 2: rollback cannot verify the death of its own zombie child

The successor is a direct child of the resolver. `py_spawn_prepared_agent_process` in
sase-core drops the `Child` without waiting on it, and the claim log shows
`actor_ppid = 1206473`. After `terminate_agent_processes` kills it, the process stays a
zombie until the resolver exits. `_user_kill_tree` treats a zombie as dead
(`row.is_dead`), which is why the result was `force_killed` with no survivors.

`_recover_confirm_rollback._default_terminate_successor` then re-reads
`process_identity_token(pid)`. A zombie still has `/proc/<pid>/stat` with the same start
ticks, so `after == expected_token` and `verified_dead` is false. The rollback becomes
`child_uncertain`, custody is never restored, and the record stays `resolving`.

### Root cause 3: reconciliation can never release such a record

`recover_reconcile.reconcile_recovery` runs from the scheduler stale sweep
(`src/sase/ace/scheduler/_stale_running_hijack.py`) and from `sase agent recover`. For
this record it observes:

- no `successor_artifacts_dir` on the record;
- `find_named_agent("bob-cli-us.1--4")` finds nothing, because the name was never
  registered;
- an admission state of `launched`.

`_successor_kind` therefore returns `uncertain`, and Rust retains forever. Even a
located successor that died without an ack would classify as `live` or `completed`
without proof, and that also retains forever. Today the user cannot re-run Escalate,
dismiss, or restart. Workspace #10 also has no claim at all.

### Out of scope

Bootstrap itself is slow: about 24 s median spent mostly inside
`extract_directives_and_write_meta`, plus about 14 s from dispatch to spawn on the
recovery path. That performance investigation is tracked separately as task `sase-1wo`.
This plan makes recovery correct whatever the bootstrap latency is.

## Governing decisions

- `decisions:rust-core-required`. Reconcile decisions stay in Rust: phase `core-vacated`
  adds the new decision arm, and sase only observes and classifies. Confirmation already
  returns `retain` for `ack_missing`. Phase `ack-wait` makes the Python executor honor
  that `retain` while the successor is provably alive, rather than adding a
  confirmation-wire field. Both confirmation and reconcile fact wires use
  `deny_unknown_fields`, so a new fact field would be a breaking wire change. A new
  `kind` string is not: an older core falls through `other => retain("uncertain")`.
- `decisions:check-full-is-explicit`. Phases verify with `just check` (sase) and
  `sase tool run check` (sase-core), never `just check-full`.

## Phase ack-wait: Liveness-aware successor confirmation in the recovery executor

Repo: sase. Files: `src/sase/agent/hijack/_recover_confirm_flow.py`,
`_recover_confirm_rollback.py`, `recover_common.py`, plus tests next to the existing
recovery-confirmation tests. Find them with `rg -l confirm_and_settle tests/`, for
example `tests/test_agent_hijack_recovery_transaction_resilience.py`.

1. **Persist successor evidence immediately after spawn.** At the top of
   `confirm_and_settle`, before waiting, CAS a `record_launch` event with
   `launch_stage: "prepared"`, `successor_pid`, `successor_process_identity_token` (read
   from the pid now; it is our child), and `successor_artifacts_dir`. Rust
   `apply_launch_evidence` already accepts all three fields on `record_launch` while the
   record is `resolving`; check the event wire before relying on it. Extend
   `record_launch_stage` with optional keyword arguments rather than adding a second
   writer. Keep it best-effort, like today's helper. This makes every future record
   locatable by reconciliation even if the resolver crashes.
2. **Liveness-aware wait.** Replace the fixed-deadline loop in `_wait_for_successor_ack`
   with one that returns a small result: `ack`, `exited` (the successor is gone before
   acking), or `deadline` (still alive at the ceiling).
   - Each poll first reaps a finished direct child with `os.waitpid(pid, os.WNOHANG)`.
     Swallow `ChildProcessError`, which means it is not our child.
   - Treat the successor as exited when any of these holds:
     - waitpid reaped it;
     - `read_process_row(pid)` (`sase.agent.process_tree`) is `None` or `is_dead`;
     - its identity token no longer matches the token captured in step 1.
   - Add an injectable `successor_alive` seam (or a `waitpid` seam) on `RecoveryDeps` so
     tests can model each case.
   - Change the default `settle_timeout_seconds` to the `ack_wait_ceiling` value. Keep
     `settle_poll_seconds` at 0.5.

   > [!decision] ack_wait_ceiling = s180 Set
   > `RecoveryDeps.settle_timeout_seconds = 180.0`.

   > [!decision] ack_wait_ceiling = s300 Set
   > `RecoveryDeps.settle_timeout_seconds = 300.0`.

3. **Retain instead of killing a live, pre-ack successor.** After computing the
   confirmation decision:
   - If the outcome is `retain` with code `ack_missing` and the wait ended at `deadline`
     (successor still alive), do **not** call `rollback_failed_confirmation`. Record
     `launch_stage: "prepared"` with an explanatory, non-error message through
     `record_launch_stage`. Return a non-error result whose message names the successor
     and says reconciliation settles it once its bootstrap ack lands. Reuse
     `RESULT_QUEUED` (exit 0, no error severity in `_agent_persist_recover.py`) with
     `detail.launch_stage = "prepared"` and a distinguishing `detail.code`, for example
     `ack_pending`.
   - Check how the TUI recovery completion handler and `sase agent recover` render
     `RESULT_QUEUED` (`rg -n RESULT_QUEUED src/sase`). Make sure the toast and CLI text
     read correctly for this case ("still booting", not "queued in admission"). Adjust
     only the wording branch if needed.
   - Every other non-settle outcome keeps today's rollback path. That covers
     `ack_missing` after the successor `exited`, and every mismatch code.
4. **Zombie-safe death verification.** In `_default_terminate_successor`, after
   `terminate_agent_processes`, reap the pid (a bounded `os.waitpid(pid, os.WNOHANG)`
   loop over the post-kill window; ignore `ChildProcessError`). Count the process as
   gone when `read_process_row(pid)` is `None` or `is_dead`, or when the token differs.
   Keep the existing `identity_missing` / `pid_recycled` guards and the
   success/status/survivor checks. Gate `verified` on "gone", not on "token changed". Do
   not change `sase-core`'s spawn binding; reaping is the resolver's job.
5. **Tests**, using the existing `RecoveryDeps` seams with fake clocks and no real
   sleeps:
   - ack appears after more than 20 s of fake time but before the ceiling → settles;
   - successor exits before acking → rollback runs, and with a fake reaped child it is
     `verified_dead`, so the record returns to held;
   - still alive at the ceiling → no terminate call, record stays `resolving` with
     successor evidence persisted, result is non-error `ack_pending`;
   - `_default_terminate_successor` with a zombie-shaped `/proc` row or a reaped child →
     `verified_dead: true`; with a recycled token → still refused;
   - step 1 evidence lands on the record before the wait starts.
6. Run `just check`. Read `sase memory read lint_and_test.md` before finishing.

## Phase core-vacated: Rust reconcile outcome for a vacated successor

Repo: sase-core. Open it with `sase repo open sase-core` and read its `AGENTS.md`.
Files: `crates/sase_core/src/agent_hijack/wire.rs`, `reconcile.rs`, and the reconcile
tests (`crates/sase_core/src/agent_hijack/tests.rs` or the reconcile tests module).

1. Add `pub const HIJACK_SUCCESSOR_VACATED: &str = "vacated";` beside the other
   `HIJACK_SUCCESSOR_*` constants, and export it wherever its siblings are exported. It
   means the admission request is terminal (`launched`, not in flight), no bootstrap ack
   exists, the reserved successor's process is proven gone or was never located, and the
   held workspace has no live owner other than the recorded held owner. sase classifies
   this.
2. In `hijack_recovery_reconcile`, add a match arm
   `HIJACK_SUCCESSOR_VACATED => Ok(return_to_held_with_code("successor_vacated", "the reserved successor exited without acknowledging and no live process holds the workspace; return to held", record))`.
   The arm sits after the existing `resolver_liveness` (must be Dead) and
   `min_age_seconds` gates, so a live resolver or a young record still keeps.
   - Exempt `vacated` from the `name_only` retain guard the same way
     `HIJACK_SUCCESSOR_NOT_DISPATCHED` is exempt: a vacated observation legitimately
     carries only the reserved name.
   - Update the function's doc comment.
3. No wire struct gains a field, and no schema version changes. An older core receiving
   `kind: "vacated"` retains through the existing `other =>` arm, so this is not a
   breaking change. Use a `feat(agent-hijack):` Conventional Commit subject. Never edit
   versions or changelogs.
4. Tests:
   - vacated + dead resolver + old enough → `return_to_held` / `successor_vacated`;
   - vacated + live resolver → `keep` / `live_resolver`;
   - vacated + too young → `keep` / `too_young`;
   - vacated with `name_only: true` → still `return_to_held`.
   - If the `sase_core_py` binding round-trip tests enumerate successor kinds, add
     `vacated` there too.
5. Run `sase tool run check` in sase-core (about 5 minutes; use a tool timeout of at
   least 10 minutes).

## Phase reconcile-vacated: Observe vacated successors and restore custody on reconcile

Repo: sase. Files: `src/sase/agent/hijack/_recover_reconcile_observation.py`,
`recover_reconcile.py`, `_recover_confirm_rollback.py` (custody helper), the reconcile
tests, and `sase-core-revision.txt`.

1. **Shared custody restore.** Refactor `_restore_held_workspace_custody` so its core
   takes an explicit held workspace pair and claim identity: project file, workspace
   number and directory, expected owner pid, workflow, cl_name, and artifacts timestamp.
   Today's `launched`-based wrapper and reconciliation can then both call it.
   - For reconciliation, derive the claim identity from the hijack record. The
     predecessor's `artifacts_dir` basename is the artifacts timestamp. Read the
     predecessor's workflow and cl_name from its `done.json` or `agent_meta.json`. Fall
     back to the record's `agent_name`, as the current helper does.
   - Keep every existing safety check: refuse multiple claims, refuse a foreign live
     owner, and require pinned ownership by the held owner after the write.
2. **Classify `vacated`.** In `_successor_kind` / `_observe_successor`, return `vacated`
   only when **all** of these hold:
   - the admission observation is terminal `launched` with `in_flight: false`;
   - there is no bootstrap ack;
   - the successor process is gone, or was never located. "Gone" means the record's
     `successor_pid` + `successor_process_identity_token` (from phase ack-wait), or the
     located successor `agent_meta.json` pid + `process_identity`, no longer match a
     live, non-zombie process. "Never located" means no artifacts dir was found.
   - `get_claimed_workspaces(project_file)` shows no claim on the held workspace, or the
     single claim is owned by the recorded held owner, or by the recorded successor pid
     that is now dead.

   Any live claim owner keeps today's classification. That is `live` for the live
   successor, and the record stays `resolving`, which is correct for phase ack-wait's
   `ack_pending` retain. Any foreign live owner, or an unreadable claim store, stays
   `uncertain`.

3. **Restore custody before returning to held.** In `recover_reconcile._return_to_held`,
   when the decision code is `successor_vacated`, restore pinned custody with the shared
   helper **before** `fail_to_held`. If the restore fails, return `retain_with_error`
   with code `custody_unrestored` and the helper's message, and do not move the record.
   Other `return_to_held` codes keep today's behavior. Also clear the prepared recovery
   descriptor, the way `recover.py` does on its not-dispatched path, so a later Escalate
   starts clean.
4. **Ratchet the core pin.** After `core-vacated` lands, run
   `just ratchet-core-revision` so sase CI builds a core that knows `vacated`. See
   `docs/rust_backend.md`.
5. **Tests:**
   - the exact stuck shape: record `resolving`, `successor_artifacts_dir: null`,
     reserved name unregistered, admission `launched`, no workspace claim, dead
     resolver, record older than 60 s → `vacated` → claim re-pinned to the held owner →
     record `held`;
   - a located successor with a dead pid and no ack → `vacated`;
   - a live successor still holding the claim without an ack → not `vacated`, keeps
     resolving;
   - a foreign live claim → `uncertain`, no claim write;
   - a custody restore failure → `retain_with_error`, record unchanged.
6. **Prove the live record would reconcile without mutating it.** Run the observer
   read-only, via `gather_reconcile_facts` plus `hijack_recovery_reconcile` in a Python
   snippet, against `hijack-bob-cli-us_1--3-0bba32b977eb`. Report the resulting kind and
   decision in the final message. Do **not** call `reconcile_recovery` or write the
   user's live ledger or claim store. The scheduler's stale sweep applies it after the
   user installs the fix. A successful repair shows the session row as hijacked/held
   again, and Escalate becomes available.
7. Run `just check`. Read `sase memory read lint_and_test.md` before finishing.

## Verification (epic land)

- `just check` is green in sase with the ratcheted core pin; `sase tool run check` is
  green in sase-core.
- Manual smoke, which the user performs after installing: hijack any running agent, then
  choose Escalate. The successor reaches `RUNNING`, the hijack record settles
  `resolved`, and no SIGTERM appears in the successor's output file.
