---
tier: tale
title: Close remaining exit-proof gaps and land sase-1yx.8.1.8.1
goal:
  Wire bob-plugins Agents dash tests into npm test, complete all-mode preview parity and
  strict mixed-store privacy coverage in sase-bob, verify all exit proofs end to end,
  and close sase-1yx.8.1.8.1 and parent phase sase-1yx.8.1.8.
size: medium
proposed_by: bbugyi200.athena.sase-1yx.8.1.8.1.land--1
proposed_with: agy/gemini-4-neon-xhigh
bead: sase-1yx.8.1.8.1
status: done
---

- **BEAD:**
  [sase-1yx.8.1.8.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.8.1.8.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1yx.8.1.8.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.1.land.md)
- **COMMITS:**
  - [05c5048](https://github.com/bobs-org/sase-bob/commit/05c504844ac90e343191c2fb39a4596862e200b0)
    — test(sase-bob): strengthen real SASE exit proofs

# Close Remaining Exit-Proof Gaps and Land `sase-1yx.8.1.8.1`

## Goal

Close the three remaining proof gaps identified during landing verification of epic
`sase-1yx.8.1.8.1` (`plan:202612/bob_real_mix_exit_proofs.md`, child of phase
`sase-1yx.8.1.8` under epic `sase-1yx.8.1`), verify all proofs end to end on the
integrated source checkouts, and complete closeout of `sase-1yx.8.1.8.1` and its parent
phase `sase-1yx.8.1.8`.

All six child phases (`sase-1yx.8.1.8.1.1` through `sase-1yx.8.1.8.1.6`) are already
closed `done` and the existing 63-case `just e2e` suite passes. Follow-up triage for the
pre-existing clean-base `sase-bob/tests/test_harvest.py:177` `Request.size`
`AttributeError` (8 failures, 87.94% coverage, introduced by sibling phase
`sase-1yx.8.1.5` commit `85289a9`) is already complete: it was attached via
`/sase_new_task` as a `DISCOVERED ISSUE` on active parent epic `sase-1yx.8.1` and
recorded on `sase-1yx.8.1.8.1`. Do not modify `tests/test_harvest.py` or create new task
beads in this tale.

## Governing Decisions

- `decisions:rust-core-required` — run the real `sase_core_rs` binding built from
  `sase-core`, never a mock or fallback.
- `decisions:plugin-commands` and `decisions:project-labels-never-keys` — exercise
  mounted `sase bob preview` and `sase bob area-check`, showing display names only and
  never `gh_*` keys.
- `decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion`,
  and `decisions:gates-never-block` — use real sealed completion, Launch gates, and
  `approved_launch` handoffs; end the turn through `/sase_final` with declarative
  commits for every edited repository.
- `decisions:helpers-return-roots-declare` — submit the final declaration from the root
  turn only.
- `decisions:global-install-is-human-only`, `decisions:guarded-recipes`, and
  `decisions:check-full-is-explicit` — build debug `bob` and the `sase-bob` source venv
  strictly in isolated checkouts; run guarded `sase tool run check` and `just e2e`,
  never `just install*` or `just check-full`.
- `decisions:corpus-before-mechanism` — confine changes strictly to the existing proof
  contracts and any genuine leak discovered by running them.

## Repository Setup and Boundaries

Open every dependency checkout through `/sase_repo`
(`sase repo open <name> -r "<reason>"`) and use only the printed paths:

- `sase-bob` (editable: routes and privacy e2e proofs)
- `gh:bobs-org/bob-plugins` (editable: wire Agents dash unit test into `package.json`)
- `sase-core` (read-only dependency for source `sase_core_rs` venv build)
- `bob-cli` (read-only dependency for `cargo build --locked --bin bob`)
- `sase-research-artifacts` (strictly read-only dependency installed `--no-deps` into
  `sase-bob/.venv`)
- `chezmoi` (strictly read-only: supplies `home/bin/executable_bob_research_capture` and
  rollout insertion-context verification)
- `sase` (current workspace checkout: read-only unless Step 3's expanded raw scan
  uncovers a real private-title/marker leak in SASE CLI or `approved_launch` output, in
  which case fix it at the source with a targeted regression test)

Keep `chezmoi` and `sase-research-artifacts` strictly read-only. Perform zero live vault
access, zero global installs, zero `bob plugins sync`, zero config opt-ins, and zero
`sase/memory/` edits.

## Implementation Steps

### 1. Wire `bob-plugins` Agents dash tests into `npm test` (Proof 4)

In the opened `gh:bobs-org/bob-plugins` checkout:

1. Inspect `package.json` (`scripts.test:unit`). Commit `7e6e494b` (`sase-1yx.8.1.7`)
   added `scripts/test-ledger-tools-agents-dash.cjs` (`DASH1`–`DASH7`) without adding it
   to `test:unit`, so `npm test` currently skips all Agents dash tests.
2. Add `scripts/test-ledger-tools-agents-dash.cjs` to `scripts.test:unit` in
   `package.json` (next to `scripts/test-navigation-task-card-delegate.cjs` or
   `scripts/test-ledger-tools-agent-card.cjs`).
3. Verify against the fresh debug `bob` binary built in `bob-cli`
   (`cargo build --locked --bin bob`):
   - `npm ci`
   - `BOB_CLI_DIR=<bob-cli-root> BOB_BIN=<debug-bob> PATH="$(dirname <debug-bob>):$PATH" npm test`
   - Confirm stdout explicitly runs BOTH `test-navigation-task-card-delegate.cjs`
     (Delegate tests) AND `test-ledger-tools-agents-dash.cjs` (`DASH1`–`DASH7`:
     five-section order, `next:` redo folding, closed/resolved omission, `Epic · k/n` /
     stale `Checking` / `Review thin` / `gh_*` suppression, real zero state without
     badge, inert default when `agents_dash.enabled` is false, keyboard map) with 0
     failures.
   - `BOB_CLI_DIR=<bob-cli-root> BOB_BIN=<debug-bob> PATH="$(dirname <debug-bob>):$PATH" npm run docs:check`

### 2. Complete all-mode preview parity and strict refusal checks in `sase-bob` (Proof 4)

In the opened `sase-bob` checkout, update `tests/e2e/real_sase_routes.py` and
`tests/e2e/test_real_sase_routes.py` (and `tests/e2e/README.md` if needed):

1. In `_run_preview_parity`:
   - For both projects (`Body Lab` / `BODY_KEY` private, `Sase Lab` / `SASE_KEY` public)
     and all three modes (`direct`, `plan`, `research`), assert on BOTH the
     `preview --note PATH --line N -f json` (no block ID) and
     `preview --task LOCATOR -f json` reports that `row["allowed"] is True`,
     `row["refusal"] is None`, `row["visibility"]` matches the project's expected
     visibility (`"private"` for `Body Lab`, `"public"` for `Sase Lab`),
     `row["tag"] == TAG_FOR_MODE[mode]`, and `row["size"] == SIZE_FOR_MODE[mode]`.
   - Remove the `if request.mode != "direct": continue` filter. Dispatch ALL six tasks
     (3 modes × 2 projects) cleanly without weakening default config caps (for example,
     dispatch per project in two waves of 3 tasks or run a second tick + admission pass
     after the 5-task `tick_launch_cap` / `batch_gate_over` boundary, pulling
     `body_beads_dir` before each `_run_research_admission` call).
   - For every `(project_key, mode)` pair across all 6 dispatched tasks, assert exact
     agreement between the preview report and subsequent dispatch:
     - routed `destination.key` / project display name
     - `request.mode` and durable bead `fields["mode"]`
     - durable bead `size` (`medium` for `direct`/`research`, `large` for `plan`)
     - preview `visibility` (`private` for `Body Lab`, `public` for `Sase Lab`)
     - preview `allowed is True` matching actual grant/admission and recorded submit
       attempt (`bead_id in submitted_beads`).
   - Update `test_routes_preview_parity_matches_dispatch` in
     `tests/e2e/test_real_sase_routes.py` to assert all 6 `(project_key, mode)`
     dispatched entries (`direct`, `plan`, `research` for both `gh_e2e-org__body-lab`
     and `gh_e2e-org__sase-lab`), their expected sizes (`medium`/`large`/`medium`), and
     at least 6 submit attempts.
2. In `_run_preview_refusals`:
   - Require exact refusal code and message parity (remove the fallback
     `refusal.get("code") or expected[0]["code"]`) for disabled `plan`, disabled
     `research`, AND `unknown_store`.
   - Also include an open `#agent` task while the required store visibility is unknown
     (before restoring `gh` and cache), run
     `mixed.tick(); mixed.advance(61); mixed.tick()`, and assert zero submits and zero
     new beads/agent notes while the store is unknown.

### 3. Complete strict mixed-store privacy proofs in `sase-bob` (Proof 5)

In the opened `sase-bob` checkout, update `tests/e2e/real_sase_privacy.py` and
`tests/e2e/test_real_sase_privacy.py` (and `tests/e2e/README.md` if needed):

1. **Remove dead code:** delete the unused `_run_legacy_single_project_privacy_proofs`
   function and any imports/helpers in `tests/e2e/real_sase_privacy.py` that are no
   longer referenced.
2. **Drive all three private modes through return and harvest:**
   - Keep the existing private `direct`, `plan`, and `research` tasks in `Body Lab`
     (with distinct title, open requirement, excluded note, and image markers) plus the
     public `direct` control in `Sase Lab`.
   - After answering all four generation-1 Launch gates and capturing all three private
     task launches, finish and harvest not only `direct` but also `plan` (referencing
     the private plan file carrying `PRIVATE_PLAN_MARKER` in `Body Lab`'s private
     `plans` sidecar) and `research` (publishing/registering the canonical private
     report carrying `PRIVATE_REPORT_MARKER` in `Body Lab`'s private `research` sidecar
     via source `sase artifact create`, recording a return citing it, sealing clan
     completion, and harvesting to `Review` with `report_artifact`).
   - Verify each permitted private copy reached its intended private destination while
     zero excluded/image markers entered any worker snapshot or prompt.
3. **Exercise `approved_launch.sqlite` and redo generation 2 (`N+1`):**
   - Drive real `bob agents redo --feedback-file -` with `PRIVACY_FEEDBACK`
     (`FEEDBACK_MARKER`) against the reviewed private `direct` task, plus its idempotent
     retry (`changed is False`).
   - Once no Launch gates remain pending, switch the sandbox to approved-launch
     authority (`enable_approved_launch(mixed)` + `handoff_cli(mixed, "apply")`).
   - Tick (`_tick`) so redo **generation 2** (`N+1`) is drafted into `Body Lab`'s
     private bead store and granted into `approved_launch.sqlite`.
   - Verify generation 2's private bead contains `PRIVATE_TITLE_MARKERS["direct"]`,
     `PRIVATE_REQUIREMENT_MARKERS["direct"]`, and `FEEDBACK_MARKER` **only** inside the
     fenced `Requested changes` block (using `split_description` + fence check), zero
     excluded/image markers, and that generation 1's bead still has zero
     `FEEDBACK_MARKER`.
   - Pull `body_beads_dir`, run `approved_launch_cli(mixed, "dry-run", "--json")`,
     `approved_launch_cli(mixed, "status", "--json")`, and real admission
     (`_run_research_admission(mixed)` + `SaseAdmission().reservation(...)` + replay
     admission), then capture generation 2's task launch via
     `_capture_private_task_launch(mixed, gen2_id)`.
   - Confirm `approved_launch.sqlite` exists on disk, has non-empty tables, and that
     both its table dump and raw file bytes (plus `-wal`/`-shm` if present) are scanned
     at every subsequent transition with zero marker hits.
   - If any newly exercised SASE CLI, `approved_launch`, or log surface emits a private
     marker (such as a `bob` task title in shared streams/logs), fix the redaction at
     its source in `sase` with a focused unit regression test, preserve non-Bob behavior
     and private bead content, and rerun the raw scan.
4. **Assert per-surface coverage and real-copy leak controls:**
   - Have `_scan_stage` return a `surface_coverage` summary containing only surface
     family IDs and counts (never raw text or markers), covering all 5 public repos
     (`public.sase.primary`, `public.sase.beads`, `public.sase.plans`,
     `public.sase.research`, `public.sase.agents`), `shared.dispatch.sqlite` +
     `shared.dispatch.sqlite.raw`, `shared.approved_launch.sqlite` +
     `shared.approved_launch.sqlite.raw` (and `-wal` if present), `shared.gate_record`,
     `shared.notifications`, `shared.sase_cli`, `shared.work_cli`, `shared.bob_cli`,
     `shared.submissions`, `shared.launch_captures`, `shared.python_logging`, and
     `shared.driver_report` (plus resolved `proc_log`, `commit_hook_log`, and
     `file_hook_log` paths).
   - Assert in both `run_privacy_proofs` and `test_real_sase_privacy.py` that every
     required public store and shared surface family was actually covered (count > 0
     across the run, including `approved_launch.sqlite`, `dispatch.sqlite`,
     `gate_record`, and `notifications`).
   - Run deliberate leak controls on **actual captured copies** (e.g., injected copies
     of a captured public-store blob, a captured `approved_launch.sqlite` or
     `dispatch.sqlite` blob, a captured CLI output blob, and a copy of generation 2's
     description with `FEEDBACK_MARKER` appended outside the `Requested changes` fence)
     and assert exact `surface: marker` detection.

### 4. Verify All Edited Repos and Complete Full Exit-Proof Suite

Route long-running verification commands through `/sase_monitor` when appropriate so no
command stalls interactively.

1. In `bob-cli` (read-only): ensure fresh debug `bob` is built with
   `cargo build --locked --bin bob`.
2. In `sase-bob`: install source environment:
   ```bash
   SASE_PYTHON_PATH=<current-sase-root> \
   SASE_RUST_CORE_PATH=<sase-core-root> \
   just install-venv
   uv pip install --python .venv/bin/python --no-deps "<sase-research-artifacts-root>"
   ```
   Confirm loaded paths (`sase`, `bob_sase`, `sase_core_rs`, `sase_research_artifacts`)
   and entry points (`sase_artifact_refs`, `sase_file_hooks`, `sase_commands`).
3. Run the entire `sase-bob` e2e suite against the fresh debug `bob`, source SASE/core,
   and read-only `chezmoi` capture script:
   ```bash
   BOB_E2E_BIN=<debug-bob> \
   BOB_E2E_RESEARCH_CAPTURE=<chezmoi-root>/home/bin/executable_bob_research_capture \
   SASE_PYTHON_PATH=<current-sase-root> \
   SASE_RUST_CORE_PATH=<sase-core-root> \
   just e2e -v
   ```
   Confirm all 63+ e2e tests pass, including the strengthened routes and privacy proofs
   with zero private marker hits.
4. Run `env -u BOB_E2E_BIN sase tool run check` in `sase-bob`:
   - Confirm `ruff check`, `ruff format --check`, and `mypy` pass with zero errors.
   - Confirm pytest has zero new failures (only the 8 pre-existing clean-base
     `tests/test_harvest.py:177` `Request.size` failures already attached as a
     `DISCOVERED ISSUE` on `sase-1yx.8.1`).
5. In `bob-plugins`: confirm `npm ci`, `npm test` (explicitly verifying Delegate and
   `DASH1`–`DASH7` ran with 0 failures), and `npm run docs:check` all pass against the
   fresh debug `bob`.
6. In `sase`: if any `sase` source file was edited, run `sase tool run check` (never
   `just check-full`). Even if `sase` was not edited, run `just symvision` during
   closeout below.

### 5. Close Out `sase-1yx.8.1.8.1` and Parent Phase `sase-1yx.8.1.8`

Perform this entire closeout in the same turn after Step 4 passes (do not wait for this
turn's commits, SHAs, push, or CI):

1. **Read-only `chezmoi` rollout context check:** inspect the read-only `chezmoi`
   checkout HEAD and confirm:
   - `home/dot_config/sase/sase_athena.yml` lines 247–256
     (`bob_sase.enforcement.enabled: true`, `public_ok: [dev]`, `dispatch_ok` without
     life areas, `dispatch.enabled: true`, `feature_flags.approved_launch: true`) —
     future `bob_sase.modes: {plan: true, research: true}` and rollout-gate-selected
     `dispatch_ok`/`private_sources` additions.
   - `home/dot_config/bob/config.yml` lines 63–70 (`agents.writer: athena`,
     `agent_card.actions: true`) — future `agent_card.delegate: true` beside it and
     sibling `agents_dash.enabled: true`.
   - Record the `chezmoi` HEAD, drift status (none or exact diff), and insertion
     contexts on `sase-1yx.8.1.8` using `sase bead note sase-1yx.8.1.8 "..."`.
2. **Check epic symbols:** run `sase bead epic-symbols sase-1yx.8.1.8.1` and
   `sase bead epic-symbols sase-1yx.8.1.8`. Confirm zero entries exist (resolve or
   re-key any unexpected entry before closing; leave `sase-1yx.8.1`'s own entries
   untouched for `sase-1yx.8.1`'s land agent).
3. **Close `sase-1yx.8.1.8.1`:** run:
   ```bash
   sase bead close sase-1yx.8.1.8.1 --note "<concise summary of all 5 verified proofs, repo HEADs, tool run IDs, test counts, zero privacy hits, follow-up triage to sase-1yx.8.1>"
   ```
   Never use `--force`.
4. **Confirm Symvision clean:** run `just symvision` in `sase` and confirm it passes.
5. **Mark the epic plan done:** locate `plan:202612/bob_real_mix_exit_proofs.md` from
   the `EPIC PLAN` path shown by `sase bead read sase-1yx.8.1.8.1 -r "Need plan path"`
   and update `status: done` in its YAML frontmatter.
6. **Close parent phase `sase-1yx.8.1.8`:**
   - Run
     `sase bead read sase-1yx.8.1.8 -r "Verify parent phase completion before closing"`.
   - Confirm `sase-1yx.8.1.8` is a `phase` bead under epic `sase-1yx.8.1` and that all
     five exit proofs plus the read-only `chezmoi` rollout context required by
     `plan:202612/bob_loop_epic4_real_mix.md` (`prove` phase) are complete (noting that
     `sase-1yx.8.1.8` note #1's `NO COMMIT` came from its planning turn
     `sase-1yx.8.1.8--plan`, which produced child epic `sase-1yx.8.1.8.1`).
   - Close ONLY `sase-1yx.8.1.8` normally (never `--force`):
     ```bash
     sase bead close sase-1yx.8.1.8 --note "<verification summary, chezmoi rollout context reference, and pointer to sase-1yx.8.1 DISCOVERED ISSUE for test_harvest.py>"
     ```
   - Leave `sase-1yx.8.1`, `sase-1yx.8`, `sase-1yx`, and rollout-4 untouched for their
     owners (`sase-1yx.8.1`'s already-waiting land agent).
7. **Finish through `/sase_final`:** inspect `sase final context -f json` and submit a
   declarative `commit` manifest covering every edited repository (`bob-plugins`,
   `sase-bob`, `sase` if edited, and the `plans` sidecar repo if dirty from Step 5.5).
