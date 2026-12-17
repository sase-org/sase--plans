---
tier: tale
title: Finish Bob enforcement and land sase-1yx.6.1
goal:
  Prevent duplicate or unauthorized submissions, recover card actions safely, restore
  coverage and close the enforcement epic and its parent phase.
size: medium
proposed_by: bbugyi200.athena.sase-1yx.6.1.land
proposed_with: codex/gpt-6.3-astra
bead: sase-1yx.6.1
status: done
---

- **BEAD:**
  [sase-1yx.6.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.6.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1yx.6.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md)
- **COMMITS:**
  - [fe97466](https://github.com/sase-org/sase/commit/fe9746667ffac273d4a48a30cdab1068f0d90bc8)
    — fix(approved-launch): use New York daily admission counts

# Finish Bob enforcement and land sase-1yx.6.1

One coder owns the remaining SASE admission and sase-bob reaction fixes and the nested
closeout. All twelve phases are closed. Read
`sase bead read sase-1yx.6.1 -r "Check the land audit and any subsequent drift"`,
including all landing notes, and use
`sase artifact read plan:202612/bob_loop_epic3_enforcement.md "Need exit proofs and rollout manifest"`.
The lander already verified the planning turns and triaged and forwarded all eight
proposals. Keep rollout-3 separate. No live vault access, config or allowlist changes,
flag flips, installations outside disposable test environments, plugin sync, memory
edits or dev dispatch. Use synthetic data only.

Use /sase_repo for sase-bob, sase-core, bob-cli, gh:bobs-org/bob-plugins, plans and
read-only chezmoi. Follow their checkout instructions subject to the inert rollout
above. Read sase_beads.md, lint_and_test.md, docs_writing.md and symvision.md through
/sase_memory_read. Work directly in the main checkout and opened bridge. The existing
Rust evaluator and journal already supply the domain rules. Keep Python responsible for
getting reliable inputs, calling core and sequencing I/O (decisions:rust-core-required).
No new flags, UX or independent admission rules.

## Keep one authoritative admission input

1. In `src/sase/bead/cli_approved_launch.py`, pass the complete result of
   `collect_dry_run_input` to `approved_launch.evaluate`. Rust's dry-run delegates to
   this same pure evaluator. Stop reconstructing a snapshot with empty daily counts.
   Share the adapter's New York day selector for status text and evaluation, retaining
   all dates in status JSON. Keep the public dry-run API usable by the bridge. Use the
   same observation time for the day and report freshness. Resolve project keys to
   display names for human-readable rows through the existing display snapshot,
   preserving keys in JSON (decisions:project-labels-never-keys). Update the CLI table
   in `docs/reference/work-units/bead-approved-launch.md`. Commits dc799c3910 and
   0eee8fb87b describe the zero-count behavior and all-time total.
2. In `src/sase/scripts/_bead_task_triage_admission.py`, keep the TaskTriage lock. Stop
   the admission pass on failed journal refresh. Never submit using an earlier decision
   if the refreshed grant, reservation or admission conditions changed. Re-evaluate
   fresh facts or defer. A returned reservation can be an idempotent replay. Process
   each project/request at most once, even when acknowledgement is uncertain. A submit
   exception after reservation must consume a slot or stop the pass. Keep the
   reservation for proof or human resolution, preserve released-before-submit blocker
   handling and keep confirmed-submit counters accurate. A failed live-agent or done
   scan must inhibit submission. Surface unavailable facts on dry-run instead of
   printing a clean empty inventory or approving. Keep flag-off inert. This safety
   boundary fails closed even though scheduling holds in decisions:hold-pull-fail-open
   have different semantics.
3. Extend `tests/test_bead/test_cli_approved_launch.py` and
   `tests/test_axe_chop_bead_task_triage_admission.py`. Use an isolated Rust journal,
   open tasks, current source report and a recording submitter only. Check text and JSON
   against core at 12/12 with three on the previous day, just before and after New York
   midnight. Check routed display names. With two grants, raise after recording the
   first submission and fail subsequent status reads. The lander saw the first ID twice.
   Assert one attempt across that tick and recovery, with one sticky reservation.
   Separately set tick cap one and lose the first reply with reads working. The lander
   saw both IDs. Exercise failed proof scans and a healthy subsequent tick.

## Make card actions safe across ticks and retries

Use `tests/test_reactions.py`'s Harness and actual stage order in
`src/bob_sase/tick.py`. Cover repeated passes through gates, reactions and harvest. Keep
the legacy gate path and approved journal mutually exclusive.

1. Coordinate `Reactor._drop` in `reactions.py` with `LaunchDesk._follow_through` and
   shared-gate cleanup in `launch_gate.py`. After a card Drop raced a live worker, the
   immediate assertion passed but the next gate pass closed its in-progress bead. Carry
   the distinction between a pre-launch cancellation that still needs work and a live or
   already reviewed generation that must be left alone across restarts. Use existing
   ledger settlement fields where possible. Treat an unavailable worker lookup,
   uncertain submission or unresolved reservation conservatively. Preserve the dropped
   note, including across harvest. Never cancel a shared gate out from under its other
   pending members.
2. A one-shot `h.admission.fail_next["revoke"] = True` left a terminal dropped row and a
   granted journal entry across later ticks. Require verified cleanup or durable retry.
   Reuse the bridge's grant ownership and reservation checks, including lost replies.
   Prove that the owned unconsumed grant is revoked, pending gate cleanup converges, and
   a pre-launch bead closes canceled exactly once. Test live, post-Review and
   unavailable-worker cases across another tick, including failure and retry. Keep
   ordinary gate-origin Drop recovery intact.
3. Gate redo work separately from ongoing Accept, Drop and harvest. A terminal review
   with a change request currently reserves, drafts and claims even with dispatch
   disabled. Respect pause, trip, daily budget and unreviewed hold before starting a
   generation. Recheck the live route, allowlists and exact persisted visibility before
   draft and claim, including resumes via `request_for_change`. Fail closed on
   unavailable facts. Use the same checked task snapshot for the write. Compare with the
   regular draft drift checks. Fail one draft, then remove the destination from
   `dispatch_ok` in the test fixture. Current code sends the feedback and claims anyway.
   Prove no write or claim until authorized again, with a safe hold reason, and that
   resumption does not double debit, duplicate the bead or lose its derives-from edge.
   Keep generation N intact and feedback inside the quoted destination section.
4. Restore the ordinary coverage gate with tests of these failures and recoveries,
   ambiguous adoption, wrong ownership and digest or generation mismatches. The lander
   saw 783 passing, 36 skipped and 89.34% with `reactions.py` at 62%. Keep the 90%
   threshold, branch coverage and normal e2e exclusions unchanged. Do not count e2e
   execution toward this gate.

## Verify and prepare rollout without enabling it

- Follow decisions:guarded-recipes and decisions:check-full-is-explicit. Run
  `sase tool run check` (just check) in SASE, sase-bob, sase-core and bob-cli for the
  landing. Use the opened bridge path for `SYMVISION_EXTERNAL_REPO_PATHS`. In the plugin
  checkout verify `npm test` and `BOB_CLI_DIR=<opened bob-cli> npm run docs:check`. Use
  /sase_monitor for long commands and carry the remaining steps forward. Do not run the
  exhaustive SASE recipe. Keep host-owned completion and handoffs
  (decisions:host-owned-completion, decisions:handoffs-end-through-host-completion,
  decisions:gates-never-block, decisions:helpers-return-roots-declare).
- Use a dedicated bridge test venv with source SASE and its matching binding. Sharing
  the entire SASE development site-packages imports optional providers that change the
  synthetic repository's store resolution. Follow the bridge's source setup with
  `SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH` set to the opened sources. Unset
  `BOB_E2E_BIN` for the ordinary gate. Build `cargo build --locked --bin bob` in
  bob-cli, resolve the actual Cargo target directory and run `just e2e` in the bridge
  with both source variables and the absolute debug executable as `BOB_E2E_BIN`.
  Preserve the real return/close, finalizer, authority replay, rollback, redo and
  privacy assertions.
- Recheck intervening commits against the lander's audit in note 4, the already landed
  phase SHAs on their tracking branches, the core pin containing 4d19cad6 and all
  earlier phase commits, and the open beta flag bead sase-1zl. Keep the handoff
  plugin-mounted (decisions:plugin-commands), no usage-based redesign
  (decisions:corpus-before-mechanism) or model override
  (decisions:size-alias-effort-ladder).
- Write one `ROLLOUT MANIFEST · epic 3 · enforcement` note on **sase-1yx.6** following
  the original plan. Include landed baseline hashes and the pin, plus the requirement to
  include this tale's SASE and bridge fixes identified by the tale. Do not wait for your
  own commit, push or CI. First Bob train containing a6ede809 is v0.10.0. Rollout-2 was
  live on Athena per sase-1yx.5 note 9. Use the three exact chezmoi hunks recorded in
  epic note 6 after checking for drift. In `home/dot_config/sase/sase_athena.yml` add
  `enforcement: {enabled: true}` inside the existing `bob_sase` and add top-level
  `feature_flags: {approved_launch: true}` at the later flag step. In shared
  `home/dot_config/bob/config.yml` add top-level `agent_card: {actions: true}` for card
  clients. Preserve caps 12/5/8/10m, writer and exposure lists. State that any plugin
  sync ships the card code and the switch gates actions.
- Record installation instructions only (decisions:global-install-is-human-only). Athena
  updates SASE from source with the pin, reinstalls the bridge, restarts the service,
  updates Bob and syncs plugins. Apollo gets binaries without enabling dispatch and Mac
  gets Bob/plugins best effort. Enable enforcement, then card actions, drain pending
  gates and unsubmitted approvals via `sase bob dispatch handoff --check`, then enable
  the flag, refresh processes and apply handoff. Verify approved authority, zero
  pending, dry-run against status JSON and counts-only doctor. Roll back by pausing
  intake, reverting handoff, disabling flag, enforcement and card actions. Preserve
  harvest, ledger, journal and notes. Execute none of these rollout operations.

## Finish the landing in this tale

1. Verify all twelve phases are still closed and the above tests and manifest complete.
   Run `sase bead epic-symbols sase-1yx.6.1`. The lander replaced HostCompletion and
   lookup entries with references to the real bridge consumer. Resolve any remaining
   entries by wiring, privatizing, deleting or citing an actual non-test consumer.
   Re-key only when a specific later open bead still needs the exemption. Retry the
   audit until clean.
2. Run `sase bead close sase-1yx.6.1 --note "<verification>"` with the actual checks,
   drift review, repairs and all proposal outcomes from note 3. Handle outstanding named
   work and retry normally. Never force a successful landing. Run `just symvision` in
   SASE with the bridge checkout available. Set only the frontmatter status to `done` in
   `202612/bob_loop_epic3_enforcement.md` in the opened plans repo.
3. Run `sase bead read sase-1yx.6.1 -r "Need the parent link"` and read phase
   `sase-1yx.6`. Verify enforcement, return, honest Review, card actions and the inert
   manifest satisfy that phase. Close only that parent phase with
   `sase bead close sase-1yx.6 --note "<what you verified>"`. Leave sase-1yx and
   rollout-3 to their own agents. If the parent is incomplete or ambiguous, note the
   specific blocker there and report it. Finish through /sase_final in the same turn as
   your final changes.
