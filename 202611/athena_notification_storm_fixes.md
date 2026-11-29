---
tier: epic
title: Stop athena's hourly notification storms and surface the faults behind them
goal: "An unchanged failure pages once instead of every hour, a fail-closed retention
  pause is announced only by its own row, missing-sidecar and wedged-sync faults reach
  one actionable notification each, remote bead-gate echoes honor the user's delivery
  rules, and self-healing publication and Telegram blips stop paging, all without
  touching the roost project that tailnet-29 still owns.

  "
decisions:
  gated_sidecar_creation:
    ask:
      Should an approved gated `sase project create --setup` also create the missing
      sidecar repos?
    default: false
    why:
      Sidecars inherit the primary's visibility, and creating repos is
      terminal-confirmed today
    answer: false
  digest_reminder:
    ask:
      Should a cause that keeps failing re-announce as a fresh digest row once every 24
      hours?
    choices:
      daily:
        A still-failing cause opens one new priority row per 24 hours, even after a
        dismissal
      never:
        Only new causes page; a still-failing cause only gains quiet +1s until 3 quiet
        hours pass
    default: daily
    why:
      Matches publication alerts' 24-hour escalation; a dismissed broken job never goes
      silent
    answer: daily
  remote_bead_gates:
    ask:
      Should bead-triage gates from another host still reach this host when it does not
      register that project?
    choices:
      keep_unique:
        Echoes drop only where this host has the project; the fleet wire gains project
        identity
      stop_export:
        Hosts stop exporting bead gates; no wire change, but one-host projects triage
        only there
    default: keep_unique
    why:
      Athena and apollo register different projects; remote attention exists to reach
      them
    answer: keep_unique
phases:
  - id: prune_quiet
    title:
      Stop artifact_run_prune from feeding the error digest while its paused preview is
      live
    description:
      "prune_quiet: artifact_run_prune reports protection_unavailable as a no_op with
      its reason, not check_error, once its paused preview row is published; real purge
      and publish failures still error."
    size: small
    depends_on: []
  - id: digest_standing
    title: Give axe error digests standing-cause memory
    description:
      "digest_standing: a sase-core decider tracks each (routine, job, signature) cause
      across digest intervals; only new causes open a priority row, a cause that keeps
      failing only +1s its row, and dismissal is honored."
    size: medium
    depends_on: []
  - id: pub_alerts
    title: Settle publication standing alerts on clear and stop double-announcing them
    description:
      "pub_alerts: a cleared publication standing alert is dismissed, an alert opens
      only after a short grace instead of on the first attempt, and standing transitions
      stop counting as agent_publication errors."
    size: medium
    depends_on: []
  - id: sidecar_alerts
    title: Turn silent sidecar connect and sync failures into one actionable row each
    description:
      "sidecar_alerts: the connect leg records a typed repo-missing reason with its
      remedy, the protection label shows that remedy, and connect or role-sync streaks
      raise one standing row each that clears on recovery."
    size: medium
    depends_on: []
  - id: onboarding_init
    title: Make a gated project create record and report a pending init
    description:
      "onboarding_init: a non-interactive `sase project create --setup` that leaves init
      undone records init_pending, says so in its human and JSON output, and the project
      skill tells agents to hand the init to the user."
    size: medium
    depends_on: []
  - id: remote_attention
    title:
      Stop remote-attention echoes of bead gates and honor delivery rules for remote
      rows
    description:
      "remote_attention: remote bead-gate rows stop duplicating local gates, classify
      into the beads tab so tab rules apply, stay put on corroboration-only changes, and
      remote toasts honor delivery rules."
    size: large
    depends_on: []
  - id: tab_times
    title: Compare notification tab timestamps as instants
    description:
      "tab_times: sase-core notifications/tabs.rs parses RFC3339 timestamps to instants
      in is_smaller and donation_wins, so -05:00 and +00:00 rows order correctly."
    size: small
    depends_on: []
  - id: telegram_grace
    title: Give the Telegram network_degraded notice a grace window
    description:
      "telegram_grace: sase-telegram's DegradedTracker raises the network_degraded
      notice only once an outage outlasts a grace window, so sub-minute flaps log
      without paging; credential failures still page at once."
    size: small
    depends_on: []
proposed_by: bbugyi200.athena.1i2
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 14:31:57
status: wip
---

- **PROMPT:**
  [prompts/202611/athena_notification_storm_fixes.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202611/athena_notification_storm_fixes.md)

# Plan: Stop athena's hourly notification storms and surface the faults behind them

## Goal

On Nov 28–29 athena delivered 13 overnight axe error digests (39 since Nov 27). Each was
a priority inbox row, a TUI toast and bell, and a Telegram push, and every one reported
the same standing cause. The consolidated research
`research:202611/athena_roost_sidecar_notification_storm/athena_roost_sidecar_notification_storm.md`
traced the flood to one half-onboarded project (`roost`), amplified by a digest that
cannot remember a cause it already reported. It also found verified secondary defects
behind the noise. This epic fixes every code-level issue in that report's ranked list
that is legitimately part of the notification problem. It leaves the `roost` project
itself untouched: the user's `tailnet-29` epic still owns it.

After the user installs the landed epic:

- An unchanged failure pages once, not every hour.
- A fail-closed retention pause is announced only by its own paused-preview row.
- The real remedy for missing sidecar repos reaches a notification instead of only a
  log.
- Silent sidecar wedges stop hiding behind `status: ok`.
- Remote bead-gate echoes stop bypassing the user's Telegram quiet rule.
- Self-healing publication and Telegram blips no longer page.

## Read first (every phase)

- **Source of truth.** Read the research above with `sase artifact read <ref> "<why>"`.
  If it resolves as missing or filtered, open the sidecar first with
  `sase repo open research -r "<why>"`. The `__cdx`, `__cld`, `__grk`, `__mus`, and
  `__gem` reports in the same directory hold the raw counts and logs.
- **Hands off roost.** `tailnet-29` (IN_PROGRESS; phases `.7` and `.8` are still
  running) owns `bbugyi200/roost`. No phase may do any of the following:
  - run `sase repo init` or `sase init` for roost;
  - enable, disable, or re-register roost;
  - edit anything under `~/projects/github/bbugyi200/roost`, roost's `sase.yml`, or its
    onboarding journal;
  - create any `roost--*` repository;
  - dismiss, repair, or rewrite roost-related state on athena.

  Read-only observation of athena state is fine. That covers the digest files, the
  notification store, `sidecar_auto_sync_schedule.json`, and the axe logs; the
  `tailnet.md` reference memory covers SSH access. Tests use synthetic projects only.

- **Rust core boundary.** Per `decisions:rust-core-required`, shared deterministic
  decisions belong in `sase_core`. That covers digest standing-cause decisions,
  publication standing decisions, fleet attention export and revisions, and notification
  tab classification. Open the core with `sase repo open sase-core -r "<why>"`, work
  only in the printed path, and follow its `AGENTS.md`: `sase tool run check` there,
  wire-schema version copies, and binding registration. File I/O, locking, notification
  writes, and Textual code stay in Python. A turn that commits both repos gets
  `sase-core-revision.txt` moved automatically, because the host commits the pinned
  sase-core sibling first. Build the local binding before running sase tests that call a
  new one (`just rust-install`, through `/sase_monitor` because it is long).
- **Verification.** `sase tool run check` in every repo you changed (sase, sase-core,
  sase-telegram). Read the `lint_and_test.md` reference memory before finishing. Never
  run `just check-full` (`decisions:check-full-is-explicit`). Every behavior change gets
  focused regression tests named after the scenario it prevents.
- **Live hosts are read-only.** Global install is human-only
  (`decisions:global-install-is-human-only`). Each phase records two things as a note on
  its own phase bead: the read-only before-number it changes, and the exact command that
  re-measures it after install. Never dismiss notifications, edit state files, or delete
  files on athena or apollo. Propose any one-time host cleanup through `/sase_gate`
  (`decisions:gates-never-block`).
- **Discovered work.** You are an epic phase worker: record follow-ups as
  `PROPOSED FOLLOW-UP:` notes on your own phase bead and never create task beads.
- **Docs.** User-visible behavior changes update the matching page under `docs/`
  (`docs/reference/automation/notifications.md`, `notification-types.md`,
  `scheduler-housekeeping.md`, `scheduler.md`,
  `docs/reference/integrations/remote-dispatch.md`, or sase-telegram's `docs/`). Read
  the `docs_writing.md` reference memory first. No memory note states anything this epic
  makes false. If a phase finds one, it records a `PROPOSED FOLLOW-UP:` and does not
  edit memory.
- **Already landed: build on it.**
  - `sase-1tz.2` made digest content truthful ("N errors from M causes") but did not
    touch cadence.
  - `sase-1tz.2.1.3` built the publication standing decider and store.
  - `sase-1tz.3.1.7` built the Telegram degraded tracker.
  - `5922991bcf` added the connect-only sidecar auto-connect.
  - `b0de76422d` silenced unmanaged projects.

  Extend these paths and keep their tests green; do not fork them.

## Coordination with open work

- **sase-1vu** (READY task, large) owns the wedged bob-cli plans primary
  (double-archived `ctrl_jk_section_map`). No phase fixes or unwedges it.
  `sidecar_alerts` will surface it as one standing row, which is the intended result.
- **sase-1ul**, **sase-1av**, and **sase-1ur** are open remote-attention tasks.
  `remote_attention` must not regress them or absorb them silently. It may add an
  evidence note when its change touches their code.
- **sase-1qh**, **sase-1rc**, and **sase-1u5** own the publication outbox backlog.
  `pub_alerts` changes alert hygiene only and never repairs or imports outbox state
  (`decisions:agents-sync-publish-only`).
- **sase-1uh** (sase-telegram `AGENTS.md` omits `degraded.py`). `telegram_grace` may
  close it with a note only if it already edits that architecture list.
- **Retention stays fail-closed.** No phase treats an enabled, managed project's missing
  sidecars as empty protection. A provider 404 cannot tell "never created" from "private
  repo this token cannot see", so that change would let retention fail open. Phases fix
  the noise and the remedy text instead.

## Phase `prune_quiet`: retention pause stops feeding the digest

**Today.** `src/sase/scripts/sase_chop_artifact_run_prune.py` publishes the
episode-scoped "ACE run pruning is paused" `ViewReport` through
`publish_run_prune_preview` (`src/sase/core/agent_artifact_run_prune_publish.py`). That
row +1s quietly and honors dismissal. The chop then also sets
`result.status = "check_error"` whenever `plan.sources_unavailable` (lines 122-123), and
whenever the trash purge is blocked (`purge.blocked_reason`, lines 55-60). It is blocked
for the same reason, `protection_unavailable`.
`axe/chop_runner_script_result.py:199-218` turns that status into a `RuntimeError`,
`_lumberjack_chop._handle_error` calls `append_error`, and the hourly digest pages. The
same condition is announced twice, and dismissing the correct row does nothing about the
hourly pages.

**Change.**

- When the only problems are unavailable protection sources, and/or a purge blocked with
  `blocked_reason == "protection_unavailable"`, and `publish_run_prune_preview` returned
  without raising, the chop ends `no_op`. It keeps `reason="protection_unavailable"` and
  the existing summary counts, matching `sase_chop_artifact_retention.py`.
- These still end `check_error`:
  - a purge with `errors` or `index_errors`;
  - any other `blocked_reason`, except `busy`, which stays `prune_in_progress`;
  - a purge that raised.
- A publish that raises still fails the chop.
- Keep the per-source `runtime.log.warning` lines.

**Tests** (`tests/` beside the existing chop tests):

- unavailable sources plus a successful publish gives `no_op` and adds no `append_error`
  entry;
- a purge with errors still gives `check_error`;
- a publish failure still fails;
- the busy path is unchanged.

**Docs.** Update `scheduler-housekeeping.md` with the new status semantics.

**Measure.** Record the athena before-number: digests since Nov 27 that list
`housekeeping/artifact_run_prune`. Count them with a read-only `grep -l` over
`~/.sase/axe/error_digests/`.

## Phase `digest_standing`: standing-cause memory for error digests

**Today.** `notify_axe_error_digest` (`src/sase/notifications/senders.py:152-213`) keys
each digest row `axe-error-digest:<interval_id>` (`src/sase/axe/error_digest.py:34`).
`interval_id` is a fresh uuid per rotation
(`axe/_state_scheduler_digests.py:_snapshot_interval`), so an unchanged cause mints a
new priority row every hour. A notification +1 never changes `read`, `dismissed`, or
`resurfaced_at` (sase-core `notifications/store.rs:756`), and Telegram and the TUI page
only on a new `(resurfaced_at or timestamp, id)` cursor. A +1 onto an existing row is
therefore silent, and a +1 onto a dismissed row is skipped.

**Core (sase-core `crates/sase_core/src/axe_error/`).** Add a pure decider,
`decide_axe_error_digest_standing`, with request and response `*Wire` types and a Python
binding in the domain that already binds `group_axe_errors`. Model it on
`agent_publication_recovery/standing.rs`.

- **Request:**
  - `now`;
  - this interval's groups: routine, job, signature, count, first_ts, last_ts;
  - the prior standing records: routine, job, signature, first_seen, last_seen,
    announced_at, dedup_key;
  - `quiet_gap_seconds`;
  - `reannounce_after_seconds`, where 0 means never.
- **A cause is standing** if a prior record has the same key, its `last_seen` is within
  `quiet_gap_seconds` of the group's `first_ts`, and (`reannounce_after_seconds == 0` or
  `now - announced_at < reannounce_after_seconds`). Otherwise it is new.
- **Response:**
  - `action`: `open` when at least one cause is new, `repeat` when every cause is
    standing;
  - the new, repeating, and dropped cause keys;
  - the next standing state.
- **Next state rules:**
  - on `open`, every cause in the interval takes the caller-supplied new `dedup_key`,
    with `announced_at = now`;
  - on `repeat`, `last_seen` advances;
  - records not seen within `quiet_gap_seconds` are dropped.
- Compare timestamps as parsed instants, never as strings.
- Cover it with unit tests: hourly repeat, a new cause joining a standing one, a gap
  longer than the quiet window, re-announce on and off, and mixed offsets. Add a binding
  round-trip test.

**Python.**

- Keep a standing state file beside the digest state in the axe state dir. Write it
  atomically under the error lock or a sibling lock.
- `notify_axe_error_digest` still writes the digest file every interval, then asks the
  decider.
  - `open` keeps today's create path, and its note marks how many causes are new.
  - `repeat` calls `append_notification_plus_one` on the dedup key of the most recently
    announced standing cause, with a one-line "still failing" note naming the new digest
    file. This appends nothing to a dismissed row, and nothing resurfaces.
- Pending crash-recovery records go through the decider in order.
- **Fail toward notifying:** an unreadable state file or a decider or binding error
  falls back to today's create path and logs once.
- Use a 3-hour quiet gap.

> [!decision] digest_reminder = daily Pass `reannounce_after_seconds = 86400`. Docs say
> a cause that keeps failing opens one fresh row per 24 hours.

> [!decision] digest_reminder = never Pass `reannounce_after_seconds = 0`. Docs say only
> new causes, or causes that return after 3 quiet hours, open a row.

**Tests.**

- 13 hourly intervals of one cause give 1 row and 12 +1s.
- A dismissed standing row stays dismissed and gains no +1.
- A new cause beside a standing one opens exactly one new row.
- The fallback creates a row when the state file is corrupt.
- `sase_chop_error_digest` counts stay truthful.

**Docs.** `notifications.md`, `notification-types.md`, and `scheduler.md`.

**Measure.** Record the before-number: digest rows per day on athena from
`sase notify list -j --all`.

## Phase `pub_alerts`: publication standing-alert hygiene

**Today.**

- `_append_cleared_plus_one` (`src/sase/agents_sync/publication_standing.py:661-673`)
  appends "cleared at …" but never dismisses. The Nov 28 `charged_item_error` row for
  `bbugyi200.athena.1hq` cleared in 7 minutes and stayed undismissed for 22 hours.
- sase-core `decide_publication_standing` (`agent_publication_recovery/standing.rs:95`)
  opens an alert on the first attempt. The `lock_busy` and first-attempt
  `charged_item_error` races all self-healed within 10 minutes.
- `_count_standing_report` (`agents_sync/_publication_job_run.py:609-642`) adds 1 to
  `summary.errors` for opened, changed, and escalated transitions. As a result
  `sase_chop_agent_publication.py:46-47` sets `check_error` and the axe digest announces
  the same transition a second time.

**Change.**

1. **Clear dismisses.** After the cleared +1, dismiss the live row or rows matching
   `(STANDING_NOTIFICATION_SENDER, _standing_dedup_key(project, signature))`. Use the
   load-filter-`mark_many_dismissed` pattern from
   `scripts/_chop_wait_checks_terminal.py:559-593`, and fail open with a single log
   line.
2. **Open after a grace.** Add an opening grace to the core decider: a pending state
   that records the first sighting but reports no alert. The alert opens on the first
   decision where the same failure has persisted at least 15 minutes, or has reached 3
   attempts, whichever comes first.
   - A failure that clears while still pending produces no transition and no row.
   - Existing store files without the new field load as already opened.
   - Bump the wire schema version and update every copy, per sase-core's `AGENTS.md`.
3. **Transitions are not errors.** A standing transition that was published as an alert
   increments a separate `standing` summary count, not `errors`. Classification and
   decider failures (the fallback at line 641) still count as errors. The chop's
   `reason` still lists the transitions.

**Tests.**

- Core: open-after-grace, clear-while-pending, attempt threshold, legacy store load.
- Python: a clear dismisses the row; a 7-minute self-healing race creates no row; an
  opened alert leaves `tick.errors == 0`. Update the existing
  `test_publication_standing` assertions that expect `errors == 1`.

**Docs.** The publication section of `notifications.md` and `notification-types.md`.

## Phase `sidecar_alerts`: actionable sidecar connect and sync rows

**Today.**

- `_auto_init.py:91-94` (`src/sase/sdd/`) raises a plain `SddMaterializationError`:
  "GitHub sidecar repository … does not exist; run `sase repo init` in …".
- `_sidecar_auto_connect._connect_project` (`src/sase/_sidecar_auto_connect.py:112-134`)
  logs it and backs off. Schedule entries hold only `failures` and `next_attempt_at`.
- Connect failures only count. Repeated role skips (`dirty`, diverged, and so on) only
  back off. `src/sase/scripts/sase_chop_sidecar_auto_sync.py:520-563` ends `no_op`.
- Roost's connect step has failed 84 times, the sase plans primary has skipped as dirty
  1,517 times, and the bob-cli plans primary 82 times. Nothing ever escalated.
- `unavailable_sidecar_label` (`src/sase/core/_sidecar_protection_label.py:35-45`)
  guesses "sidecars not connected on this machine". For roost, whose repos do not exist,
  that is the wrong fix.

**Change.**

1. **Typed reason.** Raise a typed `SddSidecarRepoMissingError(SddMaterializationError)`
   carrying provider, repo, role, and project root. It is a subclass, so existing
   handlers keep working. Raise it only for an authoritative preflight `not_found`;
   `unavailable` and invalid results stay plain errors.
2. **Persist the reason.** The connect leg stores `last_reason` (`repo_missing` or
   `failed`), a bounded `last_error`, the missing repos, and `first_failed_at` in the
   schedule entry. Old entries without these fields still load.
3. **Connect row.** One standing notification per project while `repo_missing` persists.
   It names the missing repos and the remedy: run `sase repo init` in `<primary>` from a
   terminal, or `sase project disable <name>` to stop using the project on this machine.
   - Its dedup key is per project and reason.
   - It +1s only when the missing set changes; it never resurfaces.
   - A successful connect, or the project leaving the enabled and managed set, dismisses
     it.

   Put the notifier in its own module, not `notifications/senders.py`, because
   `digest_standing` edits that file.

4. **Label.** `unavailable_sidecar_label` reads the persisted connect reason. For
   `repo_missing` it renders "`<project>:<role>` (sidecar repo `<repo>` does not exist;
   run `sase repo init` in `<root>`)". The existing note stays the fallback. Both
   callers (`agent_artifact_run_protection.py:150` and
   `artifact_file_protection.py:118-120`) pick it up, and so does the paused preview's
   "Protection Problems" list.
5. **Role-streak row.** When one `{project_key}:{role}` target has gone without a
   successful sync for at least 6 hours, raise one standing row for that role. It names:
   - the status (`dirty`, `diverged`, and so on);
   - the clone path;
   - for `dirty`, up to 10 paths from `git status --porcelain`;
   - a remedy line.

   The next successful sync dismisses it.

   This is read-only toward the clone: per `decisions:machine-link-writes-off-primary`,
   machine code never commits, cleans, or resets a primary's nested sidecar.

6. **One-time cleanup, via gate.** The sase plans primary is dirty only because of
   `202610/closed_bead_launch_attach.plan-decisions.json`. That is the approved plan's
   decisions sheet, written at the Oct 16 13:03 archive (`70530cb58`) and never added.
   157 sibling sheets are tracked.
   - Scan enabled projects' primary plans clones for untracked `*.plan-decisions.json`,
     read-only. Record in a note whether any is newer than the `sase-1rg.4` commit
     (Commit the Decision Sheet sibling on bead-work plan launches). If one is, record
     the newest as a `PROPOSED FOLLOW-UP:` with its suspected writer path from
     `sdd/plan_decision_freeze.py`.
   - As your last action, propose one `/sase_gate` that adds, commits, and pushes that
     one file in `~/projects/github/sase-org/sase/sase/repos/plans`. Do not touch the
     bob-cli clone; `sase-1vu` owns it.

**Tests.**

- A typed error comes from a `not_found` preflight, and a plain error from
  `unavailable`.
- Schedule round-trip with and without the new fields.
- The connect row opens once, does not +1 on unchanged repeats, and dismisses on
  success.
- The label text for `repo_missing`.
- The role-streak row opens at 6 hours, lists dirty paths, and dismisses on success.
- Use synthetic projects only.

**Docs.** The `scheduler-housekeeping.md` sidecar auto-sync section.

**Measure.** Record the before-counters from `sidecar_auto_sync_schedule.json`.

## Phase `onboarding_init`: a gated create says init is still pending

**Today.**

- The gated and CLI `sase project create --setup` path runs `create_remote`, `checkout`,
  and `manage`, then `_finish_run` (`src/sase/project_onboarding/_apply_run.py:361-378`)
  marks the journal `complete`. It only appends "run `sase init -p <key>` to initialize"
  to the message.
- `_offer_init` (`project_handler_add.py:176-182`) runs only on a TTY without `--json`,
  and the gate argv always ends `--yes --json` (`planning.py:325`). A gated create never
  runs init.
- `sase repo init` and `sase init -y` cannot create missing provider repos without a TTY
  confirmation (`_repo_init_sidecars.py:193-212`).
- `tailnet-29.2` verified only that `sase repo open roost` resolved, and recorded no
  init follow-up.

**Change (both branches).**

- When `_finish_run` ends `ok` with an `init` step still pending, the journal records
  `init_pending: true`. Keep `status: complete` semantics so resume logic is unchanged.
- The JSON result carries `init_pending: true` with `next_argv`. The human message says
  plainly that the project is enabled and managed but has no sidecar repos yet, that
  retention, bead cleanup, and issue mirroring stay paused for it until init runs, and
  which command runs init and where (a terminal).
- `sase project show` shows init pending for such a project. Derive it from the journal
  flag, or from a missing SDD store record on a managed project; never rewrite existing
  journals. Roost's journal stays as it is.
- The generated `sase_project` skill source tells agents: after a gated `create --setup`
  returns `init_pending: true`, report the exact `sase init -p <key>` follow-up to the
  user and do not mark the onboarding done. Read the `generated_skills.md` reference
  memory before editing the skill source under `src/sase/macros/skills/`.

> [!decision] gated_sidecar_creation = no Sidecar creation stays terminal-only, and the
> change above is the whole phase.

> [!decision] gated_sidecar_creation Also let an approved gate authorize sidecar
> creation:
>
> - The create planner adds the missing sidecar repos and their visibility (inherited
>   from the primary) to the gate preview.
> - The approved gate passes an explicit, gate-scoped authorization that
>   `_confirm_sidecar_creation` accepts in place of the TTY prompt. Plain `-y` stays
>   refused.
> - The run then performs the init leg, and `init_pending` is recorded only if that leg
>   fails.
>
> Test that the authorization is accepted only from the gate path.

**Tests.**

- A non-TTY create with init pending records the flag and emits the JSON field and the
  message.
- A TTY create that runs init does not set the flag.
- `project show` renders init pending.
- Skill generation tests pass.

**Docs.** The project onboarding page under `docs/`.

## Phase `remote_attention`: no echoes, honored rules, no corroboration resurfacing

**Today.**

- sase-core `fleet_attention_kind_for`
  (`crates/sase_core/src/fleet_attention.rs:653-677`) exports `TaskTriage`,
  `BeadSnooze`, `FlagTriage`, and `BeadStaleCleanup` gates as fleet `Gate`s. The bead
  stores are git-replicated, so a host that registers the project already raises its own
  gate. The entry (`FleetAttentionEntryWire`, 180-196, `deny_unknown_fields`,
  `FLEET_CONTRACT_SCHEMA_VERSION = 7`) carries no project, bead, or source action.
- Its revision (`attention_revision_from_content`, 767-794) hashes the summary. A
  TaskTriage note embeds the +1 count
  (`bead/_task_gate_spec.py:task_triage_presentation`), so every corroboration changes
  the revision.
- On the receiver, `src/sase/dispatch/attention_inbox.py` builds rows with
  `panel="attention"`, sender `remote-attention`, action `RemoteAttention`, and tags
  `attention/<alias>/<kind>` (367-417). The rows therefore land on the attention tab,
  and a `tab: beads` delivery rule such as the user's `quiet-task-beads-telegram` cannot
  match them.
- A changed revision resets `read`, `dismissed`, and `resurfaced_at`
  (`_refresh_existing_notification`, 442-457), and
  `ace/tui/actions/agents/_remote_attention.py:404-430` toasts through `self.notify`
  without consulting delivery rules.
- On Nov 28 this produced six duplicate `apollo:` rows and 9 Telegram sends, 4 of them
  for `bob-cli-rq`.

**Outcomes this phase must reach.** It is large because the wire design needs its own
plan.

1. A remote bead-gate entry never creates a row on a host that raises that project's
   bead gates itself.
2. Remote bead-gate rows classify into the `beads` tab, so `tab: beads` delivery rules
   apply to their toast, sound, and Telegram.
3. A change that only affects the corroboration or +1 count, or other volatile summary
   text, refreshes the row's text without resurfacing, toasting, or pushing.
4. The direct remote-attention toast honors the resolved delivery rule's `toast` field.
5. Upgrading one host first must not break the other host's inventory, given
   `deny_unknown_fields` and the schema version. It must not resurface every pending
   remote row once on upgrade. Either stay wire-compatible or ship a documented,
   version-gated change that is marked breaking per sase-core's `AGENTS.md`.

> [!decision] remote_bead_gates = keep_unique The origin exports the bead-gate entry
> with enough identity (origin project and gate kind, ideally the deterministic
> `_bead_task_triage_gates.request_id` inputs) for the receiver to drop it when that
> project is enabled locally. Entries for projects this host does not register still
> arrive and still settle remotely.

> [!decision] remote_bead_gates = stop_export `fleet_attention_kind_for` returns `None`
> for the four bead-store gate kinds, so no wire change is needed. Outcomes 1–3 then
> hold trivially for bead gates. Outcome 4 still applies to the remaining remote kinds.
> Docs say bead triage happens on a host that registers the project.

**Tests.**

- Core: export filtering or the identity fields, revision stability when only the +1
  count changes, and mixed-version compatibility.
- Python: an echo is dropped; a `tab: beads` rule silences a remote bead row's Telegram;
  a +1-only change does not resurface; the toast honors the rule.

**Docs.** `remote-dispatch.md`, plus the notification rules page.

**Measure.** Record the before-number: remote-attention rows and their Telegram sends on
athena for Nov 28.

## Phase `tab_times`: instant-based tab ordering

**Today.** `notifications/tabs.rs` compares RFC3339 strings: `donation_wins` at 183-191
uses `cursor > current`, and `is_smaller` at 248-253 uses `candidate < current`. Senders
mix local `-05:00` timestamps (axe, bead, plan) with `+00:00` timestamps
(remote-attention, agent-publication, telegram). A UTC row therefore sorts about 5 hours
into the future for a tab's oldest age, icon, and color.

**Change.**

- Parse both sides to instants. Make store.rs's `parse_aware_utc` (1978) `pub(crate)`,
  or move it to a shared helper, and reuse it.
- An unparseable value keeps today's string fallback, so ordering stays total.
- Keep the `(activity, id)` tie-break.

**Tests.** Add mixed-offset cases to the inline `mod tests` (388-832). Every current
fixture uses `-04:00`.

## Phase `telegram_grace`: no page for sub-minute Telegram flaps

**Today.** sase-telegram's `DegradedTracker.record_failure`
(`src/sase_telegram/degraded.py`, class at 200) raises a SASE notice on the very first
`network_degraded` failure. The receiver has had 4 flaps of 35–38 seconds, and each
pushed "Telegram is unreachable" about 31 seconds before it healed.

**Change.**

- For `network_degraded` only, defer `_raise` until the state has persisted
  `NETWORK_NOTICE_GRACE_SECONDS` (120 s). A later failure past the grace raises the
  notice.
- `record_success` before the notice was raised logs the recovery INFO line and settles
  nothing.
- `credential_unavailable` still raises at once.
- The persisted record keeps `notice_id` empty until the notice is raised. Old records
  with a `notice_id` behave as already raised.

**Tests.** In `tests/test_degraded.py` and `tests/test_receiver_degraded.py`:

- a 35-second flap raises no notice;
- a 3-minute outage raises exactly one notice and settles it on recovery;
- credential failures are unchanged.

Run `sase tool run check` inside sase-telegram.

**Docs.** sase-telegram's `docs/` page on degraded states.

## Landing

The land agent verifies that each phase's tests and docs landed. It then records a
post-install acceptance checklist on the epic bead: each phase's re-measure command and
expected result. It does not install anything. The expected post-install results:

- no `housekeeping/artifact_run_prune` cause in new digests;
- at most one digest row per day for an unchanged cause (with
  `digest_reminder = daily`);
- one roost `repo_missing` row with the `sase repo init` remedy;
- one standing row each for the sase plans and bob-cli plans primaries until they sync;
- no remote-attention Telegram sends for bead gates that the quiet rule covers.

## Out of scope (operator actions and tracked work)

- **Repairing roost.** This is left to the user after `tailnet-29` lands. On athena, in
  a terminal:
  1. `git -C ~/projects/github/bbugyi200/roost pull --ff-only`
  2. `cd ~/projects/github/bbugyi200/roost && sase repo init`, accepting the PUBLIC
     sidecars.

  The stopgap is `sase project disable roost`.

- **sase-1vu.** The bob-cli plans wedge; launch it from its TaskTriage gate.
- **Daytime bead backlog.** `bob-cli-rt`, `bob-cli-qs`, `bob-cli-3w`, `bob-cli-rs`,
  `bob-cli-rq` (verify and close), and `sase-1w0`.
- **Publication outbox backlog.** `sase-1qh`, `sase-1rc`, `sase-1u5`.
- **Quiet hours for axe toasts.** Delivery rules have no time-of-day match. The land
  agent may propose it as a feature follow-up if overnight paging remains after install.
- **Host hygiene on athena.** Service memory, update-overlap SIGKILLs, `.acceptance`
  worktrees, doctor warnings, stray nested `sase/repos/plans` clones, and the RTC
  warning. None of these is a notification cause.
