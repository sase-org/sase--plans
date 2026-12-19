---
tier: tale
title: Finish Bob delegation and land sase-1yx.8.1
goal:
  Close Epic 4 and its parent phase with verified note reads, delegation status, privacy
  checks and dashboard behavior while rollout stays off.
size: medium
proposed_by: bbugyi200.athena.sase-1yx.8.1.land
proposed_with: codex/gpt-6.3-astra
bead: sase-1yx.8.1
status: done
---

- **BEAD:**
  [sase-1yx.8.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.8.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1yx.8.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md)
- **COMMITS:**
  - [9168953](https://github.com/bobs-org/bob-cli/commit/91689531880cbbc07f42942933e83cd2f5f058c4)
    — fix(agent-notes): validate note locators before reading

# Finish Bob delegation and land sase-1yx.8.1

Finish the remaining acceptance failures and close this epic and its parent phase in the
same work session. There is no subsequent land agent for this tale. All eight phases and
the six nested proof phases already closed done. Read
`sase bead read sase-1yx.8.1 sase-1yx.8 -N -r "Check new notes before landing Bob delegation"`
and the audited plan via
`sase artifact read plan:202612/bob_loop_epic4_real_mix.md "Check acceptance criteria and rollout manifest"`.
Notes 5 and 6 on the epic contain the follow-up decisions and reproduction results. They
supersede the pending list in notes 2 and 3.

Work from SASE. Use the repo skill and `sase repo open <repo> -r "<reason>"` for
`bob-cli`, `sase-bob`, `gh:bobs-org/bob-plugins`, `sase-core`, `sase-research-artifacts`
and `chezmoi`. Read each indicated AGENTS.md. The last two are read-only. Use synthetic
data and disposable homes only. Keep all switches default-off. Epic 4 reserves every
live change for rollout-4, including plugin sync even if local instructions ordinarily
require it. No live installs, vault writes, service restarts, config changes, memory
edits, or releases. Follow `decisions:global-install-is-human-only` and Bob's
`decisions:bob-cli-releases-ride-a-daily-train`.

## Validate a targeted note before reading it

In bob-cli `src/native/agents/requests.rs`, keep `normalize_note_arg` and verify
canonical containment and membership in the same `live_notes(root)` inventory used by
ordinary scanning **before** reading the requested note. Compare paths consistently,
including a symlinked vault root. Refuse escaping paths with `invalid_locator` and
missing or excluded notes with `task_not_found`. Never read through a failed
canonicalization or reopen an unchecked alias. Retain 1-based `not_a_task`, exit 2,
schema 1, and read-only operation.

Add the missing `requests_tests.rs` and `dispatch_tests.rs` cases. Exercise
untagged/unanchored and anchored parity, invalid lines, traversal, hidden, excluded and
missing notes, and a symlink to invalid UTF-8 outside the fixture so reading before
refusal fails the test. Check sparse `progress` and `report_artifact` through dispatch
update, show and list, including absent/null, 40/160 character limits, inert text, empty
clearing, repeat writes and stale generation protection.

## Make the bridge enforce its existing decisions

In sase-bob `src/bob_sase/` keep the current ledger and adapters. Preserve any
intervening sase-20d work. Use the existing Rust verdicts and close stamps
(`decisions:rust-core-required`), host-settled delivery and recorded returns
(`decisions:host-owned-completion`), and plugin commands (`decisions:plugin-commands`).

- In `harvest.py` fix the open-child branch of `_map_plan`. A pending gate wins,
  followed by genuine running work. With no live agent a known phase or land failure,
  including a finalizer failure, must win over a bare waiter, missing record or unknown
  verdict. Keep the correct reason and `Epic · k/n`. Preserve Running for the short
  all-phases-done window with a waiting lander and for a lander waiting on live work.
  Ambiguous inactive observations stay Checking. Keep Review behind the existing
  closed-done, parent return and settled land checks. Extend the `tests/test_harvest.py`
  harness with these combinations.
- Enforce Epic 4 rule 10 consistently. Doctor detects missing dependencies, while
  `scan.task_refusals` checks only config. With delegated close absent for plan, or the
  swarm macro absent for research, preview allowed and intake claimed a task in both
  cases. Reuse the readiness probes from `enforcement.py` in the common eligibility path
  for preview, intake and rechecks. Resolve capabilities once per operation or tick,
  avoid probing disabled modes, preserve direct dispatch, and avoid circular imports.
  Test missing host/return support, delegated close, research lookups and swarm
  availability with injected capabilities. Assert matching safe refusal codes and no
  anchor, draft, claim, budget debit or grant on refusal. In-flight work lacking
  required completion facts stays Checking.
- In `commands.py` make `_synthetic_sentinel_check` check real captured outputs. It
  currently searches only a JSON map of booleans. A test hook logging the synthetic
  title in `route_request` produced three marker hits while the check returned true.
  Exercise normal routing and exposure for each mode with disposable outputs. Check both
  the intended private route and a private-source route that reaches a public candidate
  and must be refused without fallback. Isolate and inspect generated public output,
  logs, streams and notification attempts, keeping markers inside the fixture. Fail
  closed and return only aggregate results on leaks or errors. Add deliberate leak
  controls in `tests/test_preview_area_check.py`. Preserve fresh store checks and the
  separate full e2e privacy suite.

## Wire the Agents dash to cached task facts

In bob-plugins edit the `bob-ledger-tools/src/244a-*` and `244b-*` fragments and
regenerate with `npm run build`. The suite already runs in `test:unit` via 0ff2cc93.
Supplement `scripts/test-ledger-tools-agents-dash.cjs` with tests of the mounted
scanner, refresh and actual open targets. DASH3 supplies a synthetic `taskClosed` and
DASH7 only inspects function text.

- Resolve `agents.folder` from shared configuration, defaulting to `agents`, for the
  yearly scan and cache events. Respect the `agents_dash.enabled` switch for the command
  and block. Use `agentCardFactsFromFrontmatter` in both scan and model fallback so
  Plan/Research, project display name and visibility reach real rows
  (`decisions:project-labels-never-keys`). Test a valid label and a suppressed directory
  key.
- Resolve Agent Note `task: "[[work#^task-id]]"` through the metadata cache. Reuse
  cached block/list item and task-line helpers. Exclude checked and dropped tasks,
  display a stripped title when cached, and retain the resolved note and block
  separately. Refresh when bound task metadata changes too. The t key must open the
  bound block, never a title or the agent note. Degrade safely when unresolved. Test
  Enter for the card, o for the agent note, redo grouping, real empty state and a custom
  folder.
- Refresh pill text and tone on same-state progress changes and minute ticks across the
  Checking threshold. Avoid duplicate or stale live progress. Preserve keyboard focus
  and stop ticking when no running row remains. Use cached facts only, with no polling
  or subprocesses.

## Verify the integrated tree

Review changes since SASE 3916f0cf32, core c362cb16, bridge f683b1e, bob-cli 7ad6be7d
and plugins 6564c6bc. Preserve the repeated evidence flags and lead-only binding from
SASE's research tests, the current Task Card Type stage, plugin schema composition, CLI
redaction and bridge migrations. Verify the SASE pin still contains core 5ad7af5a. Keep
deployment inert.

1. Use `sase tool run check` for `just check` in core, SASE, bob-cli and sase-bob
   (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`). Do not run
   `just check-full`. Use the opened bridge checkout as `SYMVISION_EXTERNAL_REPO_PATHS`
   for SASE on a stale cache (sase-20b). Compare any SASE failures with run
   dffaba1bf940386e66a9865d690908fd. Its prefill and deferred-kill failures also
   occurred on untouched HEAD (sase-209). Its missing-hook timeout passed all four
   serial reruns (sase-20i). Check current evidence before classifying new failures. Use
   the monitor skill for long work and resume with the remaining steps.
2. Follow the bridge's `tests/e2e/README.md`. Use its isolated venv with
   `SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH` pointing at opened sources, and the
   research provider installed there. Unset `BOB_E2E_BIN` for the bridge check. Confirm
   actual coverage at least 90.00% (89.65% previously exited zero). Add relevant branch
   tests if short. Run `just e2e` with a freshly built debug bob from
   `cargo build --locked --bin bob` in bob-cli, absolute `BOB_E2E_BIN` respecting
   `CARGO_TARGET_DIR`, and `BOB_E2E_RESEARCH_CAPTURE` pointing to chezmoi's
   `home/bin/executable_bob_research_capture`. Verify both publishers, one canonical
   ADD, registration refusal, plan delivery and failure paths, preview parity and zero
   marker leaks with working controls.
3. In plugins use `npm ci`, build, `npm test` and `npm run docs:check` with
   `BOB_CLI_DIR` set to the opened bob-cli. Inspect the generated change and keep all
   new behavior off. Resolve epic-caused failures.

## Finish the landing

Complete these steps in this tale before the final declaration. Do not depend on a new
commit ID, a push, CI, a release, or a later landing turn.

1. Recheck `sase-1yx.8.1` and its descendants for done resolutions and new notes.
   Recheck the linked epic plan and the phase scope of `sase-1yx.8`. Record the
   **ROLLOUT MANIFEST · epic 4 · real mix** on `sase-1yx.8` with `sase bead note` using
   the linked plan's Land agent template. Give tested base revisions, core pin, pending
   train tag where applicable, and identify same-turn edits by repo and this tale.
   Include Athena, Apollo and Mac installation steps, dashboard note, prerequisite
   switches, smoke tests and pause/disable rollback. Verify read-only chezmoi context in
   `home/dot_config/sase/sase_athena.yml` and `home/dot_config/bob/config.yml`. List
   plan/research, Delegate and dash flips for rollout only. Life areas body, cash, job
   and love start empty. Each selected area needs fresh passing private
   `sase bob area-check` and clean sentinels before inclusion in both dispatch_ok and
   private_sources. No rollout actions here.
2. Run `sase bead epic-symbols sase-1yx.8.1`. The preceding lander replaced all four
   temporary entries with verified sase-bob URI pragmas. Confirm local and upstream are
   clean. Resolve any remaining symbols or re-key only to an open later bead that
   actually needs them. Preserve unrelated exemptions. Resolve genuine close blockers
   and retry normally. Never force a successful nested landing.
3. Run `sase bead close sase-1yx.8.1 --note "<verification>"`, replacing the placeholder
   with verified repairs, decision compliance, drift, check and e2e evidence, inert
   manifest, all dispositions and decline reasons from epic note 5 and the additional
   outcomes on sase-209 and sase-20i. Run `just symvision` and verify it passes. Use the
   repo skill for plans, then set only `status: done` in the frontmatter of
   `202612/bob_loop_epic4_real_mix.md` there.
4. Run `sase bead read sase-1yx.8.1 -r "Need the parent link"` and re-read `sase-1yx.8`.
   Verify that phase's research, plan, Delegate, dash and private opt-in scope and the
   manifest. Close only this parent phase normally with
   `sase bead close sase-1yx.8 --note "<verified scope and manifest>"`. If delegated
   close already closed it done, confirm the result and add the verification with
   `sase bead note`. Leave umbrella sase-1yx and all sibling phases alone. Finish via
   the root's `/sase_final` for every changed repo per
   `decisions:helpers-return-roots-declare` and
   `decisions:handoffs-end-through-host-completion`.
