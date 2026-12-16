---
tier: epic
title: Rearm · relaunch epic waiters a reboot killed
goal: After a reboot, every open epic whose waiters died with the old boot runs again
  within a few scheduler ticks, with no human, under its original agent names, with
  exactly one notice per re-arm
phases:
- id: core-reducer
  title: sase-core epic re-arm reducer and its Python facade
  depends_on: []
  size: medium
  description: 'core-reducer: a pure sase-core reducer classifies each open epic''s
    waiter facts into rearm, notify-live-owner, or skip with a stable reason, exposed
    as the epic_rearm_evaluate binding and the sase epic_rearm_facade; the pin moves.'
- id: rearm-submit
  title: Re-arm fact collection, durable submission, and launch guard
  depends_on:
  - core-reducer
  size: medium
  description: 'rearm-submit: sase collects one epic''s slot facts, submits one durable
    `sase bead work <epic> --yes-to-all` proc per (epic, boot) through the shared
    recovery claim, and bead work re-checks the re-arm verdict before any cleanup
    or launch.'
- id: rearm-job
  title: The epic_rearm scheduler job, notices, report mode, and docs
  depends_on:
  - rearm-submit
  size: medium
  description: 'rearm-job: a host-owned epic_rearm job arms a cutoff on its first
    pass, then re-arms each eligible epic once per boot, posts one notice per re-arm,
    live-owner skip, or failure, reports counts under `sase axe job run epic_rearm
    -n`, and is documented.'
- id: crash-notices
  title: Same-boot crash notices and the land-agent jump
  depends_on:
  - rearm-job
  size: small
  description: 'crash-notices: a waiter of an open epic that died in the current boot
    without a user kill gets one notice naming the recovery command, and re-arm notices
    jump to the land agent by name.'
decisions:
  cutoff_basis:
    ask: Should a waiter already running when the job was installed also be re-armed
      after a later reboot?
    choices:
      observed: Waiters seen alive after the cutoff also qualify; epics running at
        install are covered
      started: Only runners started after the cutoff qualify; epics running at install
        stay uncovered
    default: observed
    why: The umbrella's own waiters started before the install and are what this protects
    answer: observed
proposed_by: bbugyi200.athena.sase-1yx.2.1.1
proposed_with: claude/opus
parent_bead: sase-1yx.2.1.1
decided_by: auto
create_time: 2026-12-15 17:46:28
status: done
bead_id: sase-1yx.2.1.1.1
---

- **PROMPT:** [prompts/202612/rearm_dead_epic_waiters.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/rearm_dead_epic_waiters.md)
- **PARENT:** [202612/rails_reboot_and_gate_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md)
- **BEAD:** [sase-1yx.2.1.1.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.2.1.1.1.md)

# Rearm · relaunch epic waiters a reboot killed

This child epic implements phase `sase-1yx.2.1.1` (`rearm`) of the rails epic
`sase-1yx.2.1` (`plan:202612/rails_reboot_and_gate_fixes.md`), which serves the umbrella
`sase-1yx`. Read the rails plan's "Rules every phase follows" before you start: they
bind every worker here and are restated briefly below.

Landing this child epic closes `sase-1yx.2.1.1` through the upward close cascade. No
agent in this epic closes `sase-1yx.2.1`, `sase-1yx.2`, `sase-1yx`, or any other
ancestor.

## The problem, verified 2026-12-15

Re-verify each item before you build on it.

- `wait_checks` (`src/sase/scripts/_chop_wait_checks_run.py`) classifies every pending
  waiter with `waiting_runner_liveness` (`src/sase/axe/wait_marker_scan.py`). A dead
  waiter only increments `dead_waiting` and is skipped. Nothing notifies or recovers.
- Liveness compares the recorded `process_identity` (`<boot_id>:<start_ticks>`,
  `src/sase/core/process_identity.py`), so every waiter of a previous boot reads as
  dead. `_current_boot_id()` is private, and `identity_from_previous_boot()` is unused.
- Epic agents' `agent_meta.json` carries `epic_bead_id`, `agent_clan`,
  `clan_tribe: "epic"`, `phase_bead_id` (phase agents only), `name` (`<epic>.<N>` or
  `<epic>.land`), `pid`, `process_identity`, `booted_at`, `run_started_at` (unset while
  waiting), and `stopped_at` once stopped. A land waiter's `cl_name` is the project
  name, so `cl_name` alone cannot target one agent row.
- The stranded-work and zombie collectors (`src/sase/bead/_stranded_facts_members.py`)
  treat any member with a waiting marker as live (`_process_live`). A reboot-dead land
  waiter therefore makes its epic `owned`, never `zombie`, and `epic_liveness` never
  acts on it.
- `sase bead work <epic> --yes-to-all` classifies a dead owner as `interrupted` and
  takes the `REMOVE` action (`src/sase/bead/cli_work_cleanup_targets.py`). It wipes that
  owner's artifacts and relaunches under the same forced-reuse `%id(!<name>)` names. It
  skips closed and delegated phases and kills and relaunches live `WAITING` owners, so
  an automated pass must fire at most once per epic per boot. Every epic launch in a
  project runs under `epic_plan_launch_lock`.
- Durable recovery today is zombie-only. `src/sase/bead/recovery_submit.py` publishes a
  sase-core recovery claim keyed `(project, epic, close_token)` (`sase.bead.recovery`,
  `sase.core.recovery_facade`). Claims need the project's recovery activation, which
  `epic_liveness` arms. The proc runs `sase bead work <epic> --yes-to-all` with
  `SASE_RECOVERY_CLOSE_TOKEN`, which `launch_epic_bead_work`
  (`src/sase/bead/cli_work_handler_launch.py`) turns into a zombie-predicate recheck
  before any mutation.
- User kills are distinguishable from crashes:
  - A runner that finalizes stamps `stopped_at`.
  - A live kill first writes the `.sase_user_kill_pending` intent
    (`sase.agent._user_kill_intent.has_user_kill_intent`).
  - A kill of an already-dead agent removes its `waiting.json`.
- `sase axe job run <job> -n` runs a job with `runtime.context.dry_run` set. That is the
  report mode: no new CLI is needed.
- The per-job off switch is the standard job `enabled: false` override
  (`docs/reference/config/scheduler-behavior.md`). `epic_liveness` sits in the `waits`
  routine of `src/sase/default_config.yml`.

## Rules for every phase (from the rails plan)

- **Fence.** Change only sase and sase-core. Open sase-core with
  `sase repo open sase-core -r "<why>"` and work in the printed path. Its `AGENTS.md`
  governs work there: `sase tool run check` there, never bare `cargo`. Shared
  classification belongs in sase-core (`decisions:rust-core-required`). A declaration
  that commits both repos moves `sase-core-revision.txt` automatically.
- **Reproduce first.** Write the failing test before the fix. Record in a note on your
  phase bead that it failed before and passes after, with its test names.
- **Verify** with `just check` through `sase tool run` in each repo you changed
  (`decisions:guarded-recipes`). Run `just check-full` only when told to
  (`decisions:check-full-is-explicit`).
- **No global installs.** Never run `just install`, `just install-dev`, or `sase update`
  against the live host (`decisions:global-install-is-human-only`). Rebuilding your own
  workspace venv (`just install-venv`) is fine.
- **Never kill an agent row.** To wait for something, use `/sase_monitor`.
- **No SASE memory edits.** If your change makes a memory note false, record
  `PROPOSED FOLLOW-UP: [memory] <note> · <correction>` on your phase bead.
- **No beads.** Record discovered work as `PROPOSED FOLLOW-UP: <summary>` notes on your
  own phase bead. Never use `/sase_questions`.
- **Public by default.** Use fixture data only in tests, notes, and commits.
- **Docs.** Read the `docs_writing.md` memory before any `docs/` edit, and update the
  docs your change makes stale in the same phase.
- **Epic symbols.** A public symbol whose only consumer arrives in a later phase gets a
  Justfile `--epic-symbol <bead>(<symbol>)` row keyed to the consuming phase's bead
  (find IDs with `sase bead read <this epic>`). The consuming phase removes the row. Run
  `sase bead epic-symbols <your bead>` before closing.
- **Helpers.** Only each phase's root agent declares
  (`decisions:helpers-return-roots-declare`).

## Eligibility contract

A **candidate slot** is a pending waiter. That means `waiting.json` is present,
`ready.json` is absent, the marker is not `cancelled_by_hijack`, and there is no done
marker. It must belong to an epic clan: a phase agent `<epic>.<N>` or the land agent
`<epic>.land` (or the legacy land name `<epic>`). The epic ID comes from `epic_bead_id`,
else from `agent_clan` when `clan_tribe == "epic"`.

A slot is **re-armable** only when all of these hold:

- The epic bead is not closed, and its zombie verdict is not `zombie`. A zombie belongs
  to `epic_liveness`, so the two jobs never both submit.
- The runner died with a previous boot: liveness is `dead`, and the boot ID in the
  recorded `process_identity` is non-empty and differs from the current one.
- The slot was not stopped or killed: `stopped_at` is unset and there is no user-kill
  intent.
- The slot is past the cutoff: the runner started (`booted_at`, then `run_started_at`,
  then `launch_submitted_at`) after the armed cutoff, or, under
  `cutoff_basis = observed`, a post-cutoff pass saw it alive.
- The record is local: no `source_machine` or `imported_source_owner`.

An epic **re-arms** when it has at least one re-armable slot and all of these hold:

- No re-arm is recorded yet for (project, epic, current boot ID).
- No non-done slot of the epic is alive. If one is, the verdict is `notify_live_owner`:
  skip, and post one notice naming `sase bead work <epic> --yes-to-all`. A human has
  taken over, so one admission authority holds.
- No slot has `unknown` liveness and no slot is remote. Either makes it a silent skip.

Nested child epics are their own candidates: their agents carry the child's
`epic_bead_id`, and the parent's retry already skips delegated phases.

**Same-boot deaths** are never auto-relaunched. A slot that is dead with the current
boot ID, not stopped, not killed, and past the cutoff is a crash. The `crash-notices`
phase posts one notice per such slot, unless its epic is being re-armed in the same pass
(the re-arm relaunches it anyway).

Out of scope: an epic with no pending waiter at all when the reboot hit, such as a land
agent killed mid-turn after its wait released. If the existing `epic_liveness` zombie
path does not already recover that case, record it as a `PROPOSED FOLLOW-UP:`.

## Phase core-reducer: sase-core epic re-arm reducer and its Python facade

**Goal:** the eligibility contract is one pure, tested sase-core function that sase
calls through a binding.

1. **Core module.** Add `crates/sase_core/src/bead/epic_rearm.rs`, with tests beside it
   in `epic_rearm/tests.rs`. Model it on `bead/zombie_plan.rs`: serde `*Wire` structs
   with `deny_unknown_fields`, a schema version constant
   (`EPIC_REARM_WIRE_SCHEMA_VERSION = 1`), and free functions with no I/O. Export it as
   `pub mod epic_rearm;` from `bead/mod.rs`. Do not add root `pub use` names.
   - **Input:** `EpicRearmInputWire` carries:
     - `schema_version`
     - `current_boot_id`
     - `cutoff: Option<f64>`. `None` means unarmed: every slot counts as `pre_cutoff`.
     - `guard: bool`. The execution-time recheck sets it, which ignores the cutoff and
       `already_rearmed`.
     - `epics`
   - **Epic facts:** `EpicRearmEpicFactsWire` carries `project_id`, `epic_id`,
     `epic_status`, `zombie_state: Option<String>`, `already_rearmed`, and `slots`.
     - `epic_status` is a bead status name, or `missing` or `unknown`.
   - **Slot facts:** `EpicRearmSlotFactsWire` carries:
     - `name`, `artifact_dir`
     - `role` (`phase`, `land`, or `other`)
     - `pending_wait`, `done`, `remote`
     - `liveness` (`alive`, `dead`, or `unknown`)
     - `identity_boot_id: Option<String>`
     - `stopped`, `user_kill_intent`
     - `started_at: Option<f64>`
     - `observed_alive_after_cutoff`
   - **Output:** `EpicRearmReportWire` holds `verdicts` (sorted by project, then epic)
     and a `counts` map from each epic reason and slot reason to its count.
   - **Verdicts:** each `EpicRearmVerdictWire` carries:
     - `project_id`, `epic_id`
     - `action`: `rearm`, `notify_live_owner`, or `skip`
     - `reason`
     - `rearm_slots`: names, sorted
     - `crashed_slots`: `{name, artifact_dir}` entries
     - `live_slots`
     - `land_agent: Option<String>`
     - `slot_skips`: a reason-to-count map
2. **Rules.** Implement the eligibility contract above with a fixed reason vocabulary.
   The install gate prints these counts, so keep the names stable.
   - **Slot reasons:** `remote`, `stopped`, `unknown_liveness`, `unknown_boot`,
     `pre_cutoff`, `previous_boot`, `same_boot`, `live`.
   - **Epic reasons, in precedence order:**
     1. `no_boot_id`
     2. `epic_closed`
     3. `epic_unknown`
     4. `zombie_deferred`
     5. `remote_slot`
     6. `no_previous_boot_waiters`, or `pre_cutoff` when every previous-boot slot was
        pre-cutoff
     7. `already_rearmed`, skipped in guard mode
     8. `live_owner`, which gives the `notify_live_owner` action
     9. `unknown_liveness`
     10. `eligible`, which gives the `rearm` action
   - Report `crashed_slots` on every open-epic verdict that gets past steps 1–4.
   - Liveness counts every non-done slot, pending or not. A live running phase agent is
     a live owner.
3. **Rust tests.** Cover every reason, the precedence order, and guard mode, plus:
   - a nested child epic evaluated on its own
   - a shuffled input reducing identically
   - an unarmed cutoff
   - the `observed_alive_after_cutoff` path
4. **Binding.** Add `epic_rearm_evaluate` beside `zombie_plan_evaluate` in
   `crates/sase_core_py/src/stranded_work/mod.rs`, register it in
   `register_stranded_work`, and add a round-trip test in `stranded_work/tests.rs`.
5. **Python facade.** Add `src/sase/core/epic_rearm_facade.py`, modeled on
   `src/sase/core/zombie_facade.py`:
   - frozen dataclasses for the report and verdicts
   - `EPIC_REARM_WIRE_SCHEMA_VERSION`
   - `evaluate_epic_rearm(payload) -> EpicRearmReport`

   Add facade tests that call the real binding. Add `--epic-symbol` rows keyed to the
   `rearm-submit` phase bead for any public facade symbol with no consumer yet.

6. **Verify.** Rebuild your workspace venv so it uses the linked sase-core checkout
   (`docs/contribute/rust-backend.md`). Then run `sase tool run check` in sase-core and
   `just check` through `sase tool run` in sase.

**Exit:** the facade tests pass against the new binding, and both repos' checks are
green.

## Phase rearm-submit: re-arm fact collection, durable submission, and launch guard

**Goal:** given an epic and the current boot, sase can collect its facts, submit exactly
one durable re-arm proc, and have bead work refuse that proc if the epic is no longer
eligible when it runs.

1. **Boot identity.** Make `current_boot_id()` public in
   `src/sase/core/process_identity.py`, keeping the private name as an alias if other
   callers use it. Add `identity_boot_id(recorded) -> str | None`.
2. **Fact collection.** Add `src/sase/bead/epic_rearm.py` with these functions:
   - `epic_slot_identity(meta)` returns `(epic_id, role)` or `None`, using the rules in
     the contract.
   - `collect_epic_rearm_facts(project, epic_ids, *, current_boot_id, cutoff, observed_dirs, already_rearmed, include_zombie)`
     builds the reducer input. It reads:
     - Epic statuses, through `bead_statuses_for_project`.
     - Zombie states, through `load_zombie_report(project)`, called only when
       `include_zombie` is set and only once per project.
     - Slot records for each epic's expected agent names: build the work plan from the
       beads dir and use `expected_agent_names` plus the legacy land name, resolved
       through the agent owner view (`load_agent_owner_view`).
   - Per-slot facts:
     - pending wait (the same rules as `wait_marker_scan`)
     - liveness: `waiting_runner_liveness` semantics for waiters, `is_process_alive` for
       the others
     - the identity boot ID
     - `stopped_at`
     - `has_user_kill_intent`
     - remote markers
     - the start time
   - `evaluate_rearm(...)` calls the facade.
   - `check_rearm_guard(project, epic_id, boot_id)` raises `RecoveryGuardError` unless
     two things hold: the current boot equals `boot_id`, and the guard-mode verdict for
     that epic is `rearm`. Zombie state is not collected in guard mode.
   - Collection fails closed. An unreadable store, plan, or index gives `epic_unknown`,
     never `rearm`.
3. **Durable submission.** In `src/sase/bead/recovery_submit.py`, add
   `submit_rearm_launch(project, epic_id, *, boot_id, owner_machine="", publish_claim=None, lookup_proc=None, verify=None, submit_proc=None)`.
   - It publishes a recovery claim with close token `rearm:<boot_id>`.
   - The proc ID is `epic-rearm-<claim_key>` and the fingerprint is
     `epic-rearm:<claim_key>`.
   - The concurrency key is `epic-rearm:<project>:<epic>:<boot_id>`.
   - The label is `Epic re-arm · <epic>`, and the tags are `epic-recovery` and
     `epic-rearm`.
   - The argv is the same `sase bead work <epic> --yes-to-all`, with env
     `SASE_RECOVERY_REARM_BOOT_ID=<boot_id>`.

   Refactor `_submit_with_permit` to take the pre-submit verifier. Zombie recovery keeps
   `check_recovery_close_token`, and re-arm uses `check_rearm_guard`. Both kinds then
   share the replay, consumed, and conflict handling. Zombie recovery's behavior and its
   tests stay unchanged.

4. **Launch guard.** Extend `RecoveryLaunchGuard` with a kind, or add a sibling guard.
   - `recovery_guard_from_env` reads both env carriers and fails closed when both are
     set.
   - `launch_epic_bead_work` runs `check_rearm_guard` for the re-arm kind, at the point
     where the zombie guard runs today (inside `epic_plan_launch_lock`, before any
     readiness, preclaim, cleanup, or launch).

   The lock plus both guards means a zombie recovery and a re-arm can never both launch
   one epic: whichever runs second sees the first one's live owners and refuses.

5. **Tests.** Reproduce first: a test asserting that the re-arm submission and its guard
   exist fails before the change. Then cover:
   - The submission outcomes: submitted, replayed, consumed, no permit, and guard
     refusal.
   - A second call for the same (epic, boot) never submits again.
   - The env round trip, with both carriers set refusing.
   - A guard refusal in `launch_epic_bead_work` aborting before cleanup.
   - Zombie and re-arm guards each refusing after the other's launch facts.
   - The full-flow name check: for a fixture epic, the submitted argv is
     `sase bead work <epic> --yes-to-all`, and the prompt that bead work renders carries
     forced-reuse `%id(!<name>)` names equal to the original phase and land agent names.
6. **Docs.** Update `docs/reference/work-units/bead-work.md` wherever it describes the
   recovery-only guard, so it also names the re-arm guard.

**Exit:** a fixture epic with one previous-boot dead land waiter yields exactly one
`submitted` re-arm proc whose command keeps the original names, and a second call
submits nothing.

## Phase rearm-job: the epic_rearm scheduler job, notices, report mode, and docs

**Goal:** a host-owned job re-arms eligible epics after a reboot with no human, exactly
once per epic per boot, and says so once.

1. **Reproduce.** Extend `tests/_axe_chop_wait_checks_helpers.py` and
   `tests/test_axe_chop_incremental_scans.py`, using
   `test_wait_checks_pid_reuse_counts_as_dead` as the model. Build a fixture with:
   - an open epic and an open phase
   - a phase waiter and a land waiter, each with a pending `waiting.json` and a
     `process_identity` from a foreign boot ID

   Pin the current boot ID with monkeypatch. Show that a `wait_checks` tick reports
   `dead_waiting=2` and writes no notification. Then show that the new job's second pass
   submits exactly one re-arm. That part fails before the job exists.

2. **The job.** Add `src/sase/scripts/sase_chop_epic_rearm.py`
   (`CHOP_NAME = "epic_rearm"`) and its state module
   `src/sase/scripts/_epic_rearm_state.py`, modeled on `sase_chop_epic_liveness.py` and
   `_epic_liveness_state.py`.
   - **Lock and state.** Use `file_lock(state_dir / "epic_rearm.lock", timeout=0)`. A
     contended lock returns `already_running`. Persist the state file atomically, with a
     schema version. Malformed state never launches: it re-arms the cutoff.
   - **State contents:**
     - `armed_at` and `armed_boot_id`
     - `observed`, mapping artifact dirs to boot IDs (decision `cutoff_basis`)
     - `settled`, mapping each `(project, epic, boot)` to a reason and the artifact dirs
       it covered
     - `notified` keys and a per-key deferral counter

     Drop entries from other boots on every pass.

   - **First pass.** With no cutoff, record `armed_at = now` and the current boot ID,
     emit `reason=cutoff_armed`, and launch nothing.
   - **Each pass:**
     1. Scan pending waiters with
        `scan_waiting_markers(projects_dir, prefer_index=True)`, reading each pending
        waiter's meta once.
     2. Under `cutoff_basis = observed`, record every live epic waiter of the current
        boot in `observed`. Prune `observed` entries whose dir is no longer pending.
     3. Group the previous-boot dead epic waiters by (project, epic). Same-boot dead
        waiters are only counted here; `crash-notices` groups them.
     4. Skip any epic already `settled` for this boot whose candidate dirs are all
        covered.
     5. Collect facts only for the rest, with `include_zombie=True`, and evaluate.
   - **Settled reasons.** `epic_closed`, `pre_cutoff`, `already_rearmed`, and a posted
     `notify_live_owner` settle the epic for this boot. That bounds steady-state cost to
     the scan.
   - **Activation.** The bead-store claim needs the project's recovery activation. Move
     `epic_liveness`'s `_arm_project` and activation inspection into one shared helper
     used by both jobs. An absent activation is armed create-if-absent, and that
     project's submissions wait one pass.
   - **Bounds.** Use a 30-second work budget and at most 3 submissions per pass, and
     never run `bead work` inline.
   - **Outcomes:**
     - `submitted`: record the epic as rearmed and post the re-arm notice.
     - `replayed` or `consumed` with no notice recorded: post the notice and record it.
       That covers a crash between submitting and noticing.
     - Guard refusal or `no_launch_permit`: count as `deferred` and retry next pass.
       After 10 consecutive deferrals for one key, post one failure notice.
     - A non-transient abort (unsupported core, proc lookup failure, submit conflict,
       unexpected outcome): count as `failed` and post one failure notice.
     - A claimed proc that ended failed while the epic is still eligible: post one
       failure notice.
   - **Summary.** Emit a summary every pass with these fields:
     - `armed`, `projects`, `waiters`, `dead_previous_boot`, `dead_same_boot`
     - `epics`, `eligible`, `submitted`, `consumed`, `deferred`, `failed`, `notices`
     - one field per epic and slot reason from the reducer counts

     Set `status=check_error` when `failed > 0`.

3. **Report mode.** Under `runtime.context.dry_run`, classify exactly as a real pass but
   write nothing:
   - no cutoff arming, activation arming, claims, or procs
   - no notices or state writes

   Emit the same counts with `submitted=0` and `would_submit=<n>`. With an unarmed
   cutoff it reports `armed=false`. Running `sase axe job run epic_rearm -n` prints
   these counts. The install gate's follow-up uses it.

4. **Notices.** Post them through `upsert_notification`, with sender `epic_rearm`, from
   a small module such as `src/sase/scripts/_epic_rearm_notices.py`. Persisted state
   means a repeat pass never posts again, and the dedup key prevents duplicates if state
   is lost.
   - **Re-arm:**
     - Dedup key: `rearm:<project>:<epic>:<boot_id>`.
     - Says which epic was re-armed after a reboot, how many agents are relaunching (the
       `rearm_slots` names), and the proc ID.
     - Names `sase bead work <epic> --yes-to-all` as the manual fallback.
     - Action `JumpToAgent`, with `cl_name` from the land waiter's meta and
       `agent_name=<land agent>`.
   - **Live owner:**
     - Dedup key: `rearm-live-owner:<project>:<epic>:<boot_id>`.
     - Names the dead and the live slots and the manual command.
   - **Failure:**
     - Dedup key: `rearm-failed:<project>:<epic>:<boot_id>`.
     - Gives the reason and the manual command.
   - A successful re-arm posts nothing beyond the one re-arm notice.
5. **Registration.**
   - Add `sase_job_epic_rearm = "sase.scripts.sase_chop_epic_rearm:main"` to
     `pyproject.toml`.
   - Add the job to the `waits` routine in `src/sase/default_config.yml`, next to
     `epic_liveness`, with `run_every: "60s"`, `timeout: "40s"`, and a description in
     the same style. It ships enabled; the standard job `enabled: false` override is its
     off switch.
   - Extend `tests/test_axe_default_chop_triggers.py`.
6. **Tests.** Add `tests/test_axe_chop_epic_rearm.py`, plus a helpers module modeled on
   `tests/_epic_liveness_helpers.py`. Cover:
   - A foreign-boot epic submits once, and the second pass submits nothing.
   - A `stopped_at` slot never re-arms.
   - A user-kill-intent slot never re-arms.
   - A same-boot death never re-arms.
   - Pre-cutoff history never re-arms. That includes the first pass, which only arms.
   - Under `observed`, a pre-cutoff runner seen alive after the cutoff re-arms.
   - A closed epic never re-arms.
   - A zombie epic is deferred to `epic_liveness`.
   - An epic with a live current-boot owner is skipped with exactly one notice.
   - A crash between submitting and noticing posts the notice exactly once on the next
     pass.
   - A failed submission posts one failure notice.
   - Report mode writes nothing and prints the counts.
   - A contended lock returns `already_running`.
7. **Docs.** Read `docs_writing.md` first. Update every page that says dead waiters are
   only counted or ignored, or that describes reboot recovery:
   - `docs/reference/automation/scheduler-default-routines.md`: add the job row and a
     dead-waiter/re-arm section covering the cutoff, the once-per-boot rule, the
     notices, the off switch, and report mode.
   - `docs/reference/config/scheduler-behavior.md`
   - `docs/guides/unstick-queued-agent.md`
   - the bead-work and agent lifecycle pages that mention reboots
8. **Hand-off.** Remove any `--epic-symbol` rows the earlier phases keyed to this phase.
   Record the exit evidence as a note on your phase bead: test names and the
   before/after repro.

**Exit:** a simulated dead runner from a previous boot is re-armed with no human,
exactly once, under its original name, and `sase axe job run epic_rearm -n` prints
counts.

## Phase crash-notices: same-boot crash notices and the land-agent jump

1. **Reproduce.** Write a test with a phase waiter of an open epic whose runner is dead
   with the current boot ID, with no `stopped_at` and no kill intent. It shows that the
   job posts nothing today.
2. **Crash notice.** Extend the job's grouping to same-boot dead epic waiters that are
   past the cutoff, not stopped, and not killed. An epic whose crash notices are all
   posted settles for this boot, as `rearm-job` already does for its other settled
   reasons. For each `crashed_slots` entry of a verdict whose action is not `rearm`,
   post one notice.
   - Dedup key: `rearm-crashed:<project>:<artifact_dir>`, recorded in state.
   - Says the agent died while waiting, in this boot, without a user kill, so it was not
     relaunched.
   - Names `sase bead work <epic> --yes-to-all`.
   - Jumps to that row: `JumpToAgent` with `cl_name` and `raw_suffix` of its artifact
     dir.

   Killed and stopped slots never notify. Pre-cutoff crashes never notify.

3. **Land-agent jump.** Read the `tui.md` memory first. Extend `handle_jump_to_agent` in
   `src/sase/ace/tui/actions/agents/_notification_handlers.py`: when `action_data`
   carries `agent_name`, match on the row's `agent_name`, so a re-arm notice opens the
   relaunched land agent rather than the wiped dead row. Notifications without
   `agent_name` keep today's matching.
4. **Tests.**
   - A crash notices once, and a repeat pass stays silent.
   - A killed slot and a stopped slot stay silent.
   - A crash in an epic being re-armed stays silent.
   - Jump matching works by `agent_name` and is unchanged without it.
5. **Docs.** Add crash notices to the re-arm section that `rearm-job` wrote.

**Exit:** a same-boot crash yields exactly one notice naming its recovery command, and
the re-arm notice jumps to the land agent.

## Landing

The land agent:

1. **Verifies each exit from the phase notes,** and reruns the job tests and
   `just check` through `sase tool run`.
2. **Clears epic symbols.** Runs `sase bead epic-symbols` for this epic and for
   `sase-1yx.2.1.1`. It resolves every leftover `--epic-symbol` row, or re-keys it to
   `sase-1yx.2.1`.
3. **Records the hand-off on `sase-1yx.2.1.1`,** which the rails land agent and the
   `install-gate` phase read:
   - one note with the landed `sase@<sha>` and `sase-core@<sha>`
   - the exit test names
   - the off switch (`enabled: false` on `epic_rearm`)
   - the report command (`sase axe job run epic_rearm -n`) and its pass criterion: it
     prints counts and `would_submit=0` on a quiet host
4. **Copies follow-ups.** Copies every unresolved `PROPOSED FOLLOW-UP:` note from this
   epic's phases onto `sase-1yx.2.1.1` verbatim.
5. **Lands.** The close cascade then closes `sase-1yx.2.1.1`. The land agent never
   closes `sase-1yx.2.1` or any other ancestor.

## Governing decisions

| Decision                                                           | How it shapes this epic                                                               |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| `decisions:rust-core-required`                                     | The eligibility reducer lives in sase-core; sase collects facts and calls the binding |
| `decisions:global-install-is-human-only`                           | The job ships enabled but reaches the live host only through the rails install gate   |
| `decisions:guarded-recipes` and `decisions:check-full-is-explicit` | Verification is `just check` through `sase tool run` in each repo touched             |
| `decisions:helpers-return-roots-declare`                           | Only each phase's root agent declares                                                 |
| `decisions:size-alias-effort-ladder`                               | Honest sizes: three medium phases and one small phase, each implemented directly      |
