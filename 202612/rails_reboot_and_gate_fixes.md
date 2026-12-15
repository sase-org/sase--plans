---
tier: epic
title: Rails · survive reboots and failed gates for a multi-week run
goal:
  A reboot or a failed gate can no longer stall a multi-week unattended epic run
  silently, and the fixes reach the live host only through one install gate
phases:
  - id: rearm
    title: Re-arm dead epic waiters after a reboot
    depends_on: []
    size: large
    description:
      "rearm: a host-owned scheduler job relaunches, once per boot and per epic, the
      dead waiters of open epics whose runners died in a reboot, through the durable
      recovery submission, posting one notice per re-arm; names and phase rows survive."
  - id: lost-monitors
    title: Reboot-lost monitors notify, and pure sleep monitors re-arm
    depends_on:
      - rearm
    size: medium
    description:
      "lost-monitors: every monitor lost to a reboot posts one notice naming its
      recovery; a pure `sleep <duration>` monitor settles completed at its original
      deadline and launches its follow-up once."
  - id: gate-failed-branch
    title: An accepted_failed gate takes its declared failed branch
    depends_on: []
    size: medium
    description:
      "gate-failed-branch: dev-f half b; when an accepted option's command fails and the
      gate declares branches.failed, settle the gate turn as failed and launch that
      follow-up exactly once; undeclared gates keep today's recoverable state."
  - id: gate-kill-guard
    title: Killing an agent row never kills a live gate turn
    depends_on:
      - gate-failed-branch
    size: large
    description:
      "gate-kill-guard: dev-f half a; no kill of an agent, session, clan, group, or
      marked set signals a gate turn's decision run, its option command, or the
      follow-up it launched."
  - id: core-freshness
    title: Agent-opened sase checkouts build a current sase_core_rs
    depends_on: []
    size: medium
    description:
      "core-freshness: dev-6; install-venv in an agent-opened sase checkout builds
      sase_core_rs from sase-core at or past sase-core-revision.txt, or fails loudly;
      never silently installs an older binding."
  - id: plugin-sources
    title: install-dev keeps git, URL, and path plugin sources
    depends_on: []
    size: small
    description:
      "plugin-sources: dev-e; dev-mode install planning keeps a plugin's explicit git,
      URL, or path source instead of rewriting it to a bare PyPI requirement."
  - id: bead-wait-docs
    title: Bead-wait docs describe cross-project routing
    depends_on: []
    size: small
    description:
      "bead-wait-docs: correct every doc that says `bead=` waits read only the waiter's
      own store; full IDs route to their owning enabled project."
  - id: install-gate
    title: Rollout manifest and the install gate
    depends_on:
      - rearm
      - lost-monitors
      - gate-failed-branch
      - gate-kill-guard
      - core-freshness
      - plugin-sources
      - bead-wait-docs
    size: small
    description:
      'install-gate: record the ROLLOUT MANIFEST on sase-1yx.2, close this phase, then
      stage one non-blocking gate "Install sase with the rails fixes" whose follow-up
      verifies the installed build and posts one ✅.'
proposed_by: bbugyi200.athena.sase-1yx.2
proposed_with: claude/opus
parent_bead: sase-1yx.2
create_time: 2026-12-15 16:01:23
status: wip
---

- **PROMPT:**
  [prompts/202612/rails_reboot_and_gate_fixes.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/rails_reboot_and_gate_fixes.md)
- **PARENT:**
  [202612/bob_loop_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

# Rails · survive reboots and failed gates for a multi-week run

This child epic implements phase `sase-1yx.2` (rails) of the umbrella epic `sase-1yx`
(`plan:202612/bob_loop_umbrella.md`). The umbrella's `enforcement` phase builds on these
fixes, and the umbrella will run unattended for weeks. That run must survive three
things:

- **A reboot.** Today it leaves every epic waiter dead.
- **A failed gate command.** Today the failure is swallowed.
- **A killed agent row.** Today the kill takes a live gate turn down with it.

The phase also clears two install bugs that the umbrella's rollouts would otherwise hit.

Landing the child epic triggers the upward close cascade, which closes `sase-1yx.2`. No
agent in this epic closes `sase-1yx` or any other ancestor.

## What planning verified (2026-12-15)

Re-verify each item before building on it. These are leads, not guarantees.

- **The reboot stall.**
  - `src/sase/scripts/_chop_wait_checks_run.py` classifies each pending waiter with
    `waiting_runner_liveness` (`src/sase/axe/wait_marker_scan.py`). A dead waiter only
    increments `dead_waiting`, then `continue`s: no notice, no recovery.
  - Liveness compares the recorded `process_identity` (`<boot_id>:<start_ticks>`,
    `src/sase/core/process_identity.py`), so a reboot always reads as "dead" without
    being named as one. `identity_from_previous_boot()` exists and is unused there.
  - The only automatic epic recovery is the `epic_liveness` job
    (`src/sase/scripts/sase_chop_epic_liveness.py`). It covers zombie epics only (every
    phase closed, no land owner). It submits through `src/sase/bead/recovery_submit.py`
    and the sase-core recovery claims (`sase.core.recovery_facade`), and it arms a
    rollout cutoff on its first pass so it never acts on history.
  - Manual recovery is `sase bead work <epic> --yes-to-all`. Plain `--yes` refuses
    non-interactively, because dead owners are destructive cleanup targets.
    - Forced-reuse `%id(!<name>)` keeps the agent names.
    - Phase beads are re-preassigned.
    - Closed and delegated phases are skipped.
    - If every slot is already live, the command reports `already_running`.
    - Live WAITING owners are killed and relaunched, which is why an automated pass must
      fire at most once per epic per boot.
- **Monitors after a reboot.** A monitor whose supervisor predates the reboot reconciles
  to `lost`, and its follow-up is recorded `not-launchable` with a `followup_error` that
  names `sase monitor resume <id>` (`src/sase/monitor/reconcile.py`,
  `docs/reference/automation/monitor-operations.md`). Planning found no notification for
  this.
- **dev-f, half b (`accepted_failed`).** The chain that swallows the failure:
  1. A failing option command raises `GateError("command_failed")`
     (`src/sase/notification_gates/attempts.py`).
  2. Because of that raise, `cli_answer_handle.py` never reaches `settle_gate_turn`.
  3. Reclaim (`src/sase/gate_turn/_reclaim_pending.py`) backfills the failure and
     resurfaces the notification for `DISPOSITION_ACCEPTED_FAILED`, then returns without
     settling.

  `followup_policy.py` maps `gate_state="failed"` to the reserved `failed` branch, but
  nothing settles an accepted gate as `failed`. The one producer of `failed`
  (`_settle_failed_gate_publication` in `gate_turn/transaction.py`) handles creation
  failures and launches no follow-up.

- **dev-f, half a (killed row).** A gate turn has no process of its own, but its row
  acquires live pids in three ways:
  - The decision run stamps its pid and identity into the gate's `agent_meta.json`
    (`gate_turn/log.py`).
  - The `ace-gate` workspace claim moves onto the settling process
    (`gate_turn/start_claim.py`). The TUI loader turns a live claim into a RUNNING row.
  - The gate's metadata inherits the creator's `launch_scratch_key`
    (`axe/run_agent_helpers_artifacts.py`, `axe/runner_boot_meta.py`).

  Several kill paths then reach the decision run:
  - The CLI path (`agents/cli_kill.py` → `agent/running.py`), whose named-agent
    selection lives in Rust and may resolve a session name to the gate member.
  - The TUI path: panel, group, clan and marked kills, through `plan_agent_cleanup`
    (sase-core, with a Python fallback).
  - The process-tree sweep (`agent/process_tree.py`), which matches the scratch key.

- **dev-6.**
  - The Justfile ignores `SASE_LINKED_REPO_SASE_CORE_DIR` when the path lies outside the
    checkout. It then falls back to the primary host checkout or to `../sase-core`.
  - With no checkout at all, it installs the published `sase-core-rs` wheel at the
    lagging `pyproject.toml` pin.
  - `_install-venv` and `rust-install` check only that published pin
    (`tools/validate_sase_core_rs_version`), never `sase-core-revision.txt`.
- **dev-e.** In `tools/_sase_install_plan.py`:
  - `_current_from_state` classifies a git, URL, or non-editable path plugin as `other`.
  - `_resolve_dev_plugin` keeps it only under `--keep-plugin-sources`. Otherwise it
    retargets the plugin to a sibling checkout or to a bare PyPI requirement.
- **Bead-wait docs.** `docs/reference/macros/directive-launch.md` (about lines 155–162)
  says a `bead=` condition reads "the waiting agent's own project bead store" and that
  bead-only waits do no cross-project lookup. `directive-syntax.md` (about line 75) says
  "in this project". `docs/reference/work-units/bead-work.md` already describes full-ID
  routing across enabled projects.

## Rules every phase follows

These come from the umbrella epic and bind every worker in this child epic.

- **Fence:** sase and sase-core only. Reach sase-core through `/sase_repo`
  (`sase repo open sase-core`). Shared backend behavior belongs in sase-core
  (`decisions:rust-core-required`). A sase-core change also moves
  `sase-core-revision.txt` past its commit (see `docs/rust_backend.md`).
- **Reproduce first.** Write the failing test or scripted repro before the fix, and
  record in a phase note that it failed before the fix and passes after.
- **Verify through `sase tool run`.** Run `just check` through `sase tool run`
  (`decisions:guarded-recipes`). Run `just check-full` only when explicitly told to
  (`decisions:check-full-is-explicit`).
- **No global installs.** Never run `just install`, `just install-dev`, or `sase update`
  against the live host. Only the `install-gate` phase proposes one, and only through a
  gate (`decisions:global-install-is-human-only`).
- **Never kill an agent row.** Until this epic's install is live, a kill can take down a
  gate turn. Wait with `/sase_monitor` instead.
- **No SASE memory edits.** Nothing under any `sase/memory/` tree changes. When your
  change makes a memory note false, record
  `PROPOSED FOLLOW-UP: [memory] <note> · <correction>` on your own phase bead.
- **Leave the dev bead store alone.** Until `tailnet-34.2` is closed, run no `sase bead`
  command that names a dev-store bead (`dev-N`, formerly `beads-N`). Work from this
  plan. Once it is closed, you may read `dev-6`, `dev-e`, or `dev-f` for the original
  evidence. When your phase resolves one, record `DEV-CLOSE: dev-<N> · <evidence>` as a
  note on `sase-1yx.2` (the rails phase bead), which the umbrella's land agent reads.
- **Involve Bryan only through gates.** Never use `/sase_questions`, and never end a
  turn by assigning Bryan work.
- **Public by default.** Use fixture data only in tests, notes and commits.
- **Docs.** Read the `docs_writing.md` memory before any `docs/` edit. Update the docs
  your change makes stale in the same phase.

## Phase rearm: re-arm dead epic waiters after a reboot

**Goal:** after a reboot, every open epic whose waiters died with the old boot is
running again within a few scheduler ticks. No human acts, each agent keeps its name and
phase row, and exactly one notice per re-arm says so.

1. **Reproduce.**
   - Build a fixture with an open epic, an open phase, and a land waiter.
   - Give the waiters a pending `waiting.json` and a `process_identity` from a foreign
     boot id. Extend `tests/_axe_chop_wait_checks_helpers.py` and
     `tests/test_axe_chop_incremental_scans.py`;
     `test_wait_checks_pid_reuse_counts_as_dead` is the model.
   - Show that today the tick only counts `dead_waiting`, and that nothing submits or
     notifies.
2. **Add a host-owned scheduler job**, for example `epic_rearm`. Model it on
   `epic_liveness`:
   - Register it in the same default routine in `src/sase/default_config.yml`, with
     `run_every: 60s` and a timeout.
   - It ships enabled, with the standard per-job off switch. The install gate is the
     human switch that makes it live (`decisions:global-install-is-human-only`).
   - Give it a file lock and a persisted state file.
   - On its first pass it arms a cutoff and launches nothing, so installing it never
     revives an epic abandoned before the install.
3. **Eligibility.** A slot is eligible only when all of these hold:
   - The waiter belongs to an epic clan: a phase agent `<epic>.<N>` or the land agent
     `<epic>.land`, whose epic bead is not closed.
   - Its waiting marker is still pending.
   - Its runner died with a previous boot: the recorded identity's boot id differs from
     the current one.
   - `stopped_at` is unset, so the slot was not deliberately stopped or killed.
   - The runner started after the armed cutoff.
   - The epic has no live owner from the current boot. If a slot is live, someone has
     already re-armed it by hand: skip the epic and post a notice naming
     `sase bead work <epic> --yes-to-all`, so one admission authority holds.
   - No re-arm has been recorded yet for (epic, current boot id).

   Nested child epics, such as one delegated from a phase, are their own candidates. The
   parent's retry already skips delegated phases. Make sure `epic_rearm` and
   `epic_liveness` can never both submit for the same epic. Share the recovery-claim
   namespace, or have one defer to the other.

   Put the pure classification in sase-core if the comparable zombie and stranded
   classifiers live there, and move the revision pin.

4. **Action.**
   - Each eligible epic gets one durable `sase bead work <epic-id> --yes-to-all` launch,
     through the existing durable recovery submission (`bead/recovery_submit.py` and its
     sase-core recovery claim), keyed by epic and boot id. A crash mid-pass then
     converges, and a second pass never resubmits.
   - Never run `bead work` inline in the chop.
   - Bound the number of submissions per pass, as `epic_liveness` does.
5. **Notices.**
   - Each re-arm posts one notification through `upsert_notification`, deduped on
     (sender, `rearm:<project>:<epic>:<boot_id>`). It says what was re-armed and how
     many agents relaunched, and jumps to the land agent.
   - A failed submission posts one failure notice naming the manual recovery command.
   - Successes post nothing beyond the one re-arm notice.
6. **Same-boot deaths.** A dead waiter of an open epic that died in the current boot (a
   crash, not a reboot) is not auto-relaunched. If user kills are distinguishable (via
   `stopped_at` or the kill marker), post one notice per such slot naming the recovery
   command. If they are not, skip this item and record a `PROPOSED FOLLOW-UP:`.
7. **Report mode.** Ship a read-only way to see what the pass would do on a live host: a
   dry-run flag or the job summary fields, printing counts only (eligible, skipped by
   reason, submitted). The `install-gate` follow-up uses it.
8. **Tests.**
   - Foreign boot: submitted once; the second pass submits nothing.
   - A `stopped_at` slot never re-arms.
   - A same-boot death never auto-relaunches.
   - Pre-cutoff history never re-arms.
   - A closed epic never re-arms.
   - An epic with a live current-boot owner is skipped with a notice.
   - A simulated full flow keeps agent names: the submitted command and the forced-reuse
     names it renders.
9. **Docs.** Update every page that now says dead waiters are only counted or ignored:
   - `docs/reference/automation/scheduler-default-routines.md`, adding the job and the
     dead-waiter section
   - `docs/reference/config/scheduler-behavior.md`
   - `docs/guides/unstick-queued-agent.md`
   - the bead-work and lifecycle pages where reboot recovery is described

**Exit:** a simulated dead runner from a previous boot is re-armed with no human,
exactly once, under its original name.

## Phase lost-monitors: reboot-lost monitors notify, and pure sleep monitors re-arm

**Goal:** a reboot never silently strands a monitor. A `/sase_monitor` sleep keeps its
promise.

1. **Reproduce.** A monitor running `sleep 600` with a `--next` follow-up, whose
   supervisor identity is from a previous boot. Show that it reconciles to `lost`, that
   the follow-up is `not-launchable`, and that no notification reaches Bryan.
2. **One notice per reboot-lost monitor.** Name the recovery the `followup_error`
   already names (`sase monitor resume <id> …`). Dedupe on the monitor id, so a re-read
   never posts twice.
3. **Pure-wait re-arm.** It applies only when the monitored command's argv is exactly
   `sleep <duration>`, the `/sase_monitor` wait idiom. Nothing broader qualifies.
   - Once the original deadline (command start plus duration) has passed, the monitor
     settles as `completed`, with termination reason `reboot` and a marker saying the
     wait was re-armed. Its follow-up launches exactly once through the normal
     settlement path, keeping its session and name.
   - Before the deadline, reconciliation waits rather than settling.
   - Every other lost monitor keeps today's `lost` and `not-launchable` semantics. Do
     not weaken the frozen-observation rules for arbitrary commands.
4. **Tests.**
   - A pure sleep monitor past its deadline launches its follow-up once.
   - Before the deadline it launches nothing.
   - A non-sleep monitor stays `lost` and posts one notice.
   - A repeated read is idempotent.
5. **Docs.** Update the reboot section of `monitor-operations.md`.

**Exit:** a fixture pure-sleep monitor lost to a reboot launches its follow-up once with
no human. Any other lost monitor yields exactly one notice with its recovery.

## Phase gate-failed-branch: an accepted_failed gate takes its declared failed branch (dev-f, half b)

1. **Reproduce.** A gate turn declares `branches.failed` with a follow-up prompt, and
   its approve option runs a command that exits nonzero. Show that the gate parks as
   `accepted_failed` and that the failed follow-up never launches. Extend:
   - `tests/gate_turn/test_reclaim_dispositions.py`
   - `tests/gate_turn/test_settlement_followup.py`
   - `tests/test_gate_execution_failure_outcomes.py`
2. **Fix.**
   - When an accepted decision's command fails and the gate declares `branches.failed`,
     settle the gate turn as `failed` through the same settlement path that launches
     answered follow-ups (`settle_gate_turn`). Launch the failed branch's follow-up
     exactly once.
   - Both the direct answer path and reclaim must converge on that settlement: a crash
     between recording the failure and settling resolves on the next reclaim, with no
     duplicate follow-up and no duplicate failure notification.
   - When no `branches.failed` is declared, keep today's human-recoverable pending state
     (resume, restart, cancel) unchanged.
   - If `decide_gate_lifecycle` in sase-core needs a new disposition, change it there
     and move the pin.
3. **Timeout.** Verify that a declared `branches.timeout` launches its follow-up on
   timeout. Fix it the same way if it does not.
4. **Docs.**
   - Update the gate docs for the `failed` branch semantics.
   - If the `/sase_gate` skill source under `src/sase/macros/skills/` describes them,
     read the `generated_skills.md` memory and update the source template only. Do not
     deploy it.
5. **Hand-off note.** Record on your own phase bead that dev-f half b is fixed, with the
   test names. The `gate-kill-guard` phase records the single `DEV-CLOSE: dev-f` once
   both halves are done.

**Exit:** dev-f's repro takes the failed branch.

## Phase gate-kill-guard: killing an agent row never kills a live gate turn (dev-f, half a)

1. **Reproduce.**
   - Set up an agent whose turn staged a gate turn. The gate is answered, and its
     decision run is executing a long option command (`sleep 120` in a fixture).
   - Kill the creator agent row every way a user can:
     - `sase agent kill` by agent name and by session name
     - the TUI focused kill
     - marked, group and clan kills
   - Show which paths take down the decision run, its command, or its launched
     follow-up.
   - Test templates: the `_gate()` fixture in
     `tests/ace/tui/test_agent_member_scope_kill.py`, which needs a live pid, and
     `tests/test_kill_named_agent_monitor.py`.
2. **Contract.**
   - No kill of a non-gate row signals a gate turn's decision run, its option command,
     or the follow-up it launched. That covers agent turn, session name, clan, group,
     marked set, and panel kills.
   - Gate rows with a live decision run are excluded from bulk cleanup, as named procs
     already are.
   - A running gate decision stops only through the gate's own cancel path, or an
     explicit focused kill of the gate row, which the TUI already guards and must keep
     guarding.
   - The decision run must never carry the creator's scratch key or identity. Give it
     its own, or stop inheriting the creator's `launch_scratch_key` into gate metadata.
   - If the fix belongs in `plan_agent_cleanup` or the named-agent selection, make it in
     sase-core (and its Python fallback) and move the pin.
3. **Tests.** Cover every kill path above, plus the explicit gate-cancel path still
   working.
4. **Close dev-f.** Read the `gate-failed-branch` phase's note, then record
   `DEV-CLOSE: dev-f · <both halves' evidence>` on `sase-1yx.2`.

**Exit:** with the decision run live, killing the creator by every path leaves the
decision run and its follow-up running.

## Phase core-freshness: agent-opened sase checkouts build a current sase_core_rs (dev-6)

1. **Reproduce.**
   - Open a fresh sase checkout the way a non-sase agent does: `sase repo open sase`
     from a project that links sase, or sase opened as an external repo.
   - Run `just install-venv`, then the suite, both through `sase tool run`.
   - Confirm the roughly 13 failures, list them in a note, and show the venv's
     `sase_core_rs` predates `sase-core-revision.txt`.
2. **Fix.** `_install-venv` and `_setup` must guarantee that the venv's `sase_core_rs`
   is built from a sase-core source at or past `sase-core-revision.txt`:
   - Prefer a correct linked or sibling checkout.
   - Refresh or open one when it is missing or behind.
   - Otherwise fail with an actionable message.
   - Never fall back silently to an older published wheel when the CI pin is newer.

   Keep the CI path (`SASE_CORE_WHEEL`) and the `SASE_ALLOW_STALE_CORE=1` bisect escape
   unchanged. Keep the existing checks for the published pin, which serve a different
   purpose. If `sase repo open` should co-open sase's linked sase-core for an opened
   sase checkout, that change is in scope.

3. **Tests.** Add tool-level tests for the resolution and freshness rule
   (`tools/validate_*` and the Justfile-facing helpers), with fixture checkouts.
4. **Docs.** Update `docs/contribute/development.md` and
   `docs/contribute/rust-backend.md` where they describe install-venv's core resolution.
5. **Close dev-6.** Record `DEV-CLOSE: dev-6 · <evidence>` on `sase-1yx.2`.

**Exit:** a fresh agent-opened sase checkout passes the previously failing tests.

## Phase plugin-sources: install-dev keeps git, URL, and path plugin sources (dev-e)

1. **Reproduce.** Write `tools/_sase_install_plan.py` tests: a uv receipt with a git
   plugin, a URL plugin, and a non-editable path plugin, planned in dev mode. Today each
   becomes a sibling retarget or a bare PyPI requirement.
2. **Fix.** In dev mode, an `other` source (git, URL, or path) is kept as-is
   (`CHANGE_KEEP`, note "kept source"). It is never retargeted to a sibling or rewritten
   to PyPI.
   - The editable and missing-plugin rules stay unchanged.
   - PyPI mode (`just install`) stays unchanged.
   - Check the twin in `src/sase/uv_tool/` (which `build_reinstall_set` mirrors). If
     `sase update` rewrites the same way, fix it there too.
3. **Docs.** Update the install docs that state the plugin source policy.
4. **Close dev-e.** Record `DEV-CLOSE: dev-e · <evidence>` on `sase-1yx.2`.

**Exit:** `install-dev` planning keeps a path plugin, a git plugin, and a URL plugin.

## Phase bead-wait-docs: bead-wait docs describe cross-project routing

1. Confirm in code how `bead=` waits resolve full IDs from another enabled project, and
   how shorthand IDs stay local:
   - `src/sase/bead/wait_status.py`
   - `src/sase/core/wait_dependency_resolution/`
   - the bead-work wait rendering
2. Fix every stale statement:
   - `docs/reference/macros/directive-launch.md` (the `bead=` paragraph, including "do
     not … cross-project lookup")
   - `docs/reference/macros/directive-syntax.md` ("a bead in this project")
   - the `directives.md` table row
   - any CLI help, macro, or skill source text that repeats the claim (grep for it)

   Match the wording that `bead-work.md` already uses. A missing or ambiguous ID, or an
   unavailable store, keeps the waiter parked.

3. Run the docs checks through `sase tool run`.

**Exit:** no doc or help text says `bead=` waits are limited to the waiter's own store.

## Phase install-gate: rollout manifest and the install gate

Read the `/sase_gate` skill first. This phase may commit nothing to sase. If the host's
commit-expectation check asks, declare that this was intentional.

1. **Collect what landed.** Gather the landed `sase@<sha>` and any `sase-core@<sha>` for
   every phase above, from their phase notes and `git log`.
2. **Record the manifest.** Add this note on `sase-1yx.2`. The umbrella's later rollout
   gates read it, and include this install if it is still pending.

   ```text
   ROLLOUT MANIFEST · rails · sase with the rails fixes
   landed:    sase@<sha>, sase-core@<sha>, …
   install:   athena first; apollo; Mac best-effort: the canonical dev global update
              from each host's primary sase checkout at the landed SHA (never a
              sase_<N> workspace), then a service-host restart so the scheduler loads
              the new job
   enable:    none beyond the install: the re-arm job ships enabled; list its off switch
   exposure:  none
   live test: the re-arm report mode (counts only) and the gate/monitor smoke checks,
              each with its pass criteria
   rollback:  turn the re-arm job off with its config switch, then reinstall the
              previous SHA; harvest and running agents are untouched
   ```

3. **Close this phase first.** Close your own phase bead with a note pointing at the
   manifest, before staging the gate. Staging ends your turn
   (`decisions:gates-never-block`, `decisions:handoffs-end-through-host-completion`).
4. **Stage one gate, titled "Install sase with the rails fixes".**
   - **Shape:** approve or reject, a show/verify action that prints the manifest and the
     exact commands, a session follow-up, and a released workspace.
   - **Timeout:** omit `gate_timeout_seconds`, so the gate waits however long Bryan is
     away.
   - **The command:**
     - Runs the canonical dev global update (`sase update` or `just install-dev`,
       whichever the install docs name), with a `SASE_GLOBAL_INSTALL_BYPASS` reason.
     - Then restarts the service host.
     - Exits 0 on every path and prints one JSON summary
       (`{"status": "ok|refused|busy|partial|failed", "detail": …}`). A refusal states
       that nothing changed.
     - Declares `branches.failed` and `branches.timeout`.
   - **Gate text:** IDs, SHAs, counts, and the exact commands only.
   - **The approve follow-up** checks four things:
     - the installed build contains the landed SHAs
     - the scheduler lists the re-arm job enabled
     - the re-arm report runs and prints counts
     - no agent row was killed
   - **On success:** it posts exactly one ✅.
   - **On failure:** it turns the re-arm job off, raises one failure notification with
     the recovery, and stages one "Repair and retry" gate.

**Exit:** the manifest note is on `sase-1yx.2`, this phase is closed, and the install
gate is pending for Bryan without blocking anything.

## Landing

The land agent:

1. **Verifies each exit test from the phase notes.**
   - A simulated dead runner is re-armed with no human.
   - dev-f's repro takes the failed branch.
   - The kill guard holds.
   - A fresh agent-opened sase checkout passes the previously failing tests.
   - `install-dev` keeps a path plugin.
2. **Confirms the notes on `sase-1yx.2`.** It needs `DEV-CLOSE` notes for `dev-6`,
   `dev-e` and `dev-f`, plus the `ROLLOUT MANIFEST`. A missing `DEV-CLOSE` note is
   recorded from the phase's evidence.
3. **Clears epic symbols.** Runs `sase bead epic-symbols` for this child epic and for
   `sase-1yx.2`. It resolves every leftover `--epic-symbol` entry, or re-keys it to a
   still-open bead such as `sase-1yx`.
4. **Triages follow-ups.** Turns each `PROPOSED FOLLOW-UP:` into a task bead, including
   `[memory]` corrections as `memory` task beads.
5. **Lands.** The close cascade then closes `sase-1yx.2` and releases the umbrella's
   `enforcement` phase.

It never closes `sase-1yx` and never touches the dev bead store.

## Governing decisions

| Decision                                                                           | How it shapes this epic                                                                           |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `decisions:rust-core-required`                                                     | Shared classification, cleanup planning, and lifecycle logic change in sase-core, with a pin move |
| `decisions:global-install-is-human-only`                                           | Only the install gate installs anything; the re-arm job goes live only through it                 |
| `decisions:gates-never-block` and `decisions:handoffs-end-through-host-completion` | The install phase closes first, then stages its gate as the turn's last act                       |
| `decisions:guarded-recipes` and `decisions:check-full-is-explicit`                 | Verification runs `just check` through `sase tool run`                                            |
| `decisions:size-alias-effort-ladder`                                               | Phases carry honest sizes: two large (plan first), the rest implement directly                    |
| `decisions:helpers-return-roots-declare`                                           | Only each phase's root agent declares; helpers return                                             |
