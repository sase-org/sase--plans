---
tier: tale
title: Finish the Bob request privacy proof for sase-1yx.8.1.8.1
goal:
  Detect private markers outside allowed Bob inputs, verify refusal before launch, and
  record the results on the closed bead.
size: medium
proposed_by: bbugyi200.athena.1oe
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-18 12:09:44
status: wip
---

# Finish the private request proof for sase-1yx.8.1.8.1

Prove that a private task can reach its intended Bob input fields while a copy in a
warning or any shared output fails the test. Prove that a refused private source creates
no launch grant. One worker can finish both checks in the same isolated `sase-bob`
scenario and record the results on the requested bead.

## What remains

`sase-1yx.8.1.8.1` closed as `done` on 2026-12-18 at 16:27:33 UTC. All six phases are
closed. Its delegated parent phase `sase-1yx.8.1.8` closed at the same time and already
has the read-only rollout context. Both have zero epic symbols. Preserve those records.
The broader `sase-1yx.8.1` landing and rollout belong to their owners.

The original `plan:202612/bob_real_mix_exit_proofs.md` requires field-specific
exceptions in proof 5 and refusal before any grant or submission. The landing work in
`plan:202612/bob_real_mix_exit_proofs_land.md` reached `sase-bob` at `05c5048` and
`bob-plugins` at `0ff2cc93`. The closing note reports 63 passing end-to-end cases and
passing plugin checks. Keep the landed research, capture, plan, route, dashboard and
privacy scenarios. Two gaps remain in the evidence.

- In `tests/e2e/real_sase_privacy.py`, `_shared_blobs` calls `skip_bob_argv` from
  `tests/e2e/privacy.py`. Its word match against joined arguments discards the entire
  response except stderr. In an in-memory probe of that loop, a synthetic private marker
  in `warnings[0]` disappeared for both `agents requests` and
  `agents show --agent requests`. The same warning was collected for
  `agents show --agent other`. This demonstrates a missed test failure. No production
  disclosure was observed.
- `_prove_private_source_refusal` checks the public repositories and submit count, then
  searches the entire serialized ledger for a phrase. A refusal on a different task
  could satisfy that search. It never checks the approved launch journal for a new
  grant.

## Implement in the existing fixture

1. Re-read the target and parent phase with `sase bead read` and a reason. Check current
   history and tests before editing. Use `/sase_repo` and
   `sase repo open <name> -r "<reason>"` for `sase-bob`, `bob-cli`, `sase-core`,
   `sase-research-artifacts` and `chezmoi`. Use only the returned roots and read their
   instructions. Focus edits on the proof and its tests in `sase-bob`. If equivalent
   work has landed, verify it and avoid duplicate edits. Use synthetic homes, vaults and
   local Git remotes. Keep the final worker spawn intercepted. No live vault, provider,
   deployment, plugin sync, global install, config opt-in, memory edit or rollout
   action.
2. Add a regression that exercises the Bob call collection **before** the strict scan.
   Start with the missed warning and the unrelated command above. Factor the collection
   into a testable helper in `tests/e2e/privacy.py` if useful. Keep source SASE imports
   inside the isolated child. Use the captured `RecordingBob` contract from
   `tests/e2e/harness.py`. Recognize successful `agents requests` by exact verb tokens.
   Handle both `requests[i]` and targeted `request` envelopes. Include argv, stderr and
   the whole parsed response in the scan. Scan raw stdout on parse failure. Errors,
   unexpected shapes and unrelated commands get no request allowances.
3. Derive exact per-call, per-record allowances from the known private fixture residence
   and task identity. Account for the locator changing on anchor. Allow only the
   corresponding source markers on the specific snapshot leaves that contain them by
   design, including title, open requirement text, excluded note text and image
   references. Include the private-source child's title. Use the actual Bob JSON schema
   in `src/bob_sase/models.py` and the synthetic fixture values as the independent
   expectation. Keep warnings, other metadata, public rows, sibling fields and stderr
   strict. Retain the existing narrow redo and private worker exceptions. Never mask a
   marker before the scan or exempt a whole response. Keep excluded material out of
   worker copies.
4. In `run_privacy_proofs` and `test_real_sase_privacy.py`, require positive coverage of
   bulk and targeted responses separately from stderr. Confirm expected private fields
   were actually present. On copies of captured calls, inject a marker in a warning, an
   unrelated field or public row, and stderr. Assert detection at the exact offending
   leaf through the same collector and scanner. Keep the existing four leak controls and
   assert control identities so a missing check cannot pass by count. Emit only safe
   surface IDs and counts for these checks. Never print raw responses or marker values.
5. Strengthen `_prove_private_source_refusal` around both dispatch ticks. Match the
   synthetic child by residence and intent digest across anchoring. Assert its persisted
   observation is `refused` with the private-source reason and no request ID. Check
   there is no matching reserved request or fallback. Compare grant and reservation
   identities via `real_sase_authority.journal_status()` before and after each tick,
   accounting for existing generation-two activity. Keep the unchanged public-store
   fingerprints and zero new submit assertions. Assert the refusal and absence of new
   grants in the outer test as well. Update the privacy paragraph and standalone
   invocation in `tests/e2e/README.md` to describe the checks and supply the required
   environment.

## Verify and preserve closure

- Follow `tests/e2e/README.md`. Build `cargo build --locked --bin bob` in `bob-cli`. In
  `sase-bob`, export absolute `SASE_PYTHON_PATH` for this SASE checkout and
  `SASE_RUST_CORE_PATH` for the opened core. Run `just install-venv` and
  `uv pip install --python .venv/bin/python --no-deps "<research-plugin-root>"`. Confirm
  the loaded source paths, Rust binding and research entry points. Set `BOB_E2E_BIN` to
  the fresh absolute debug executable and `BOB_E2E_RESEARCH_CAPTURE` to the opened
  chezmoi `home/bin/executable_bob_research_capture`. Use `/sase_monitor` for long runs.
- Run the focused regressions, `just e2e tests/e2e/test_real_sase_privacy.py` and then
  `just e2e -v`. Require the original 63 cases plus any new cases, all five proof
  groups, zero unexpected hits at each stage and successful detection of every planted
  leak. A genuine output leak requires a focused correction at its source and a rerun.
  Never relax the scan to get a pass.
- Run `env -u BOB_E2E_BIN sase tool run check` in `sase-bob` and verify lint, types,
  tests and the 90% coverage floor. Closing note 3 recorded eight harvest failures and
  one schema failure on older sources. Current history includes `sase-bob@e581c1a` (size
  checked on the drafted bead) and `sase@6107cd517b` (plugin schema composition).
  Confirm both affected test groups run successfully on the integrated sources. Avoid
  duplicating the parent team's fixes. Reproduce unrelated failures on the clean base
  and report exact evidence separately. Never count a failing check as green.
- Re-read `sase-1yx.8.1.8.1` and confirm its children remain complete. If it remains
  closed `done`, use `sase bead note sase-1yx.8.1.8.1 "<evidence>"` for new results.
  Include tested revisions, counts, coverage, run IDs, leak controls, grant check and
  disposition of the historical failures. Preserve the original closing event. Only if
  the target has since reopened for this work and its requirements now pass, close that
  bead normally with `sase bead close sase-1yx.8.1.8.1 --note "<evidence>"`. Verify
  final status and resolution. Never reopen, force close, change an ancestor or edit a
  prior plan. Leave any conflicting resolution intact and report the conflict.

## Governing decisions

`decisions:rust-core-required` keeps policy in the source binding.
`decisions:plugin-commands` and `decisions:project-labels-never-keys` govern the
retained command and route proofs. `decisions:global-install-is-human-only`,
`decisions:guarded-recipes` and `decisions:check-full-is-explicit` govern the isolated
build and checks. Follow `decisions:gates-never-block`,
`decisions:handoffs-end-through-host-completion`,
`decisions:helpers-return-roots-declare` and `decisions:host-owned-completion` for
handoffs and root-only finalization through `/sase_final`.
