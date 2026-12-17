---
tier: epic
title: Prove Bob enforcement with real SASE and a fixture vault
goal: 'Exercise the installed bridge against source SASE and a real debug Bob. Show
  that close requires a return, failed finalizers never produce Review, replay launches
  each request once, and redo preserves history without leaking text.

  '
phases:
- id: fixture
  title: Isolate a real dispatch from tag to launch gate
  size: medium
  depends_on: []
  description: 'fixture: extend sase-bob e2e with an isolated source SASE project,
    debug Bob, persistent stores and one recording launch submitter. Prove a tagged
    task reaches a real gate.'
- id: close
  title: Exercise both close paths before and after a return
  size: medium
  depends_on:
  - fixture
  description: 'close: prove the real bead close and final submit CLIs reject a stamped
    Bob task until bead return succeeds. Provide reusable return and close helpers.'
- id: authority
  title: Replay launch and rehearse the handoff runbook
  size: medium
  depends_on:
  - fixture
  description: 'authority: exercise the gate answer, handoff CLI, real grant journal
    and TaskTriage admission across retries and interrupted applies. Prove exactly
    one submission per request and a safe revert.'
- id: completion
  title: Distinguish finalizer failure from Review across the switch
  size: medium
  depends_on:
  - close
  - authority
  description: 'completion: put current host records through named lookup, the Rust
    verdict and real harvest. Prove Failed with a return, a settled positive control
    and legacy completion across the handoff.'
- id: redo
  title: Preserve history when the next generation starts
  size: medium
  depends_on:
  - completion
  description: 'redo: request changes with debug Bob, repair the bridge''s real bead
    link write, and prove unique successor, preserved return, one task link and forward
    progress under replay.'
- id: privacy
  title: Check private text at every new output
  size: medium
  depends_on:
  - redo
  description: 'privacy: extend the sase-bob sentinel suite through return, redo,
    grants, journals, CLI output, notifications and logs. Exercise real Agent Card
    Notices in bob-plugins and verify the combined suite.'
proposed_by: bbugyi200.athena.sase-1yx.6.1.12
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-1yx.6.1.12
create_time: 2026-12-17 01:03:35
status: done
bead_id: sase-1yx.6.1.12.1
---

- **PROMPT:** [prompts/202612/bob_enforcement_exit_proofs.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_enforcement_exit_proofs.md)
- **PARENT:** [202612/bob_loop_epic3_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic3_enforcement.md)
- **BEAD:** [sase-1yx.6.1.12.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.6.1.12.1.md)

# Prove Bob enforcement on fixture data

This is the implementation of the `prove` phase of
`plan:202612/bob_loop_epic3_enforcement.md`, assigned to `sase-1yx.6.1.12`. All
inherited decisions stand. The exit evidence must come from real components. The only
simulated service is the worker submitter. A test controls the clock, creates input
files and can interrupt a write at a specified boundary.

## What has landed

At planning time all eleven sibling phases are closed. The assigned phase has no earlier
work notes. Recheck each head before coding.

- In `sase-bob` at `b77e738`, enforcement, authority and reactions have landed. The last
  change to `tests/e2e/` is still `17aa3b6`. Its `Suite` uses fake beads, agents, gates,
  routing and notifications. Its isolated worker read and debug Bob vault are useful
  starting points. Keep the original crash and timing cases.
- Source SASE at `0eee8fb87b` has return validation, host lookup and TaskTriage
  admission. Its core pin `744ecb78` matches the checked core head. Bob CLI `39a923f3`
  includes the human verbs from `a6ede809`. The card tests in bob-plugins at `35742376`
  already capture Notices.
- A real redo has a specific integration problem. In `bob_sase.sase_api.draft_in_store`,
  `project.add_link` receives a bare ID and `origin="machine"`. The PyO3 `bead_add_link`
  binding rejects that origin. The Rust link operation expects a canonical artifact
  reference. The fake store constructs its own link and misses both issues. Include a
  failing real-store regression and a narrow bridge fix.

The fixture is shared. Close and authority can then proceed independently in separate
modules. Completion needs both. Redo needs a genuine Review. Privacy uses all these
working paths to check each output. Keep each new test runnable alone with a fresh
world. No test relies on a preceding test's state.

## Boundaries and verification for every phase

- Work in the current SASE source checkout and open the needed repositories via
  `/sase_repo` with reasons. Use the printed paths for `sase-bob`, `sase-core`,
  `bob-cli` and, for card tests, `gh:bobs-org/bob-plugins`. Read their instructions.
  Most changes belong under `sase-bob/tests/e2e/`. Keep production fixes limited to
  mismatches demonstrated by the proofs. Never weaken an invariant to fit current
  output.
- Use synthetic content only. No live vault, live project writes, host gates, real
  agents, +dev routing, `sase bob bind`, service restarts, global installs, deployment,
  `bob plugins sync`, chezmoi, changes to live config, flags or allowlists, or SASE
  memory edits. The parent's no-sync rule governs plugin work. No changes to Bob
  versions or changelogs. Never copy a user's artifacts into fixtures. Never wait on a
  real gate or use `/sase_questions`.
- Build `cargo build --locked --bin bob` in the opened bob-cli master checkout. Use its
  absolute debug executable as `BOB_E2E_BIN` for `just e2e` in sase-bob. Use the
  checkout-local source environment described by sase-bob's Justfile and CI, with
  absolute `SASE_PYTHON_PATH` pointing at source SASE master and `SASE_RUST_CORE_PATH`
  at the opened core. Use the local `just install-venv` build when needed. Check the
  imported modules, the loaded native binding and the venv CLI before claiming a source
  run. Keep the source paths outside the temporary test data. Avoid any dependency on
  sibling workspace layout.
- Run focused proofs while iterating, then the complete `just e2e` with the debug binary
  and source build, plus `sase tool run check` from sase-bob with `BOB_E2E_BIN` unset
  for the ordinary test lane. Recheck each other edited repo with its own gate. For SASE
  edits read `lint_and_test.md` first and run `sase tool run check`. For core edits use
  its guarded check, respect its binding rules and move SASE's pin past any new binding
  it calls. For long commands follow `/sase_monitor`. Record revisions, command results
  and test counts on the phase without including fixture payloads.
- File no beads. Put discovered work on the assigned phase as
  `PROPOSED FOLLOW-UP: <summary> — <detail>`. For a pre-existing check failure verify
  the identical failure on the clean base and include that evidence and any existing
  tracker. Such a failure does not block closure. Recheck the mypy report on
  `sase-1yx.6.1.11` with current source before assuming it still holds. Run
  `sase bead epic-symbols` for the assigned ID, resolve leftovers or re-key to a
  still-open owner, then close only that assigned phase with verification. Never set
  status by hand or close an ancestor as a phase worker.

## fixture

1. Extend the marked `e2e` suite with a separate real-SASE fixture. Reuse vault
   creation, task editing, the clock, Bob call capture and ledger inspection from
   `tests/e2e/harness.py`. Separate setup from the automatic baseline tick so the real
   path never runs a fake stage. Preserve the default fake-only test lane and its
   autouse protections in `tests/conftest.py`. Explicit e2e runs must fail with setup
   help on missing verbs (including redo), stale bindings or the wrong SASE source.
   Never fall back to a PATH Bob.
2. Run a small test driver in an isolated process with an explicit environment before
   any SASE import. Give each case its own temporary pytest sandbox, HOME, XDG roots,
   SASE_HOME, vault, Bob config and locks, Git identity, working directory and project
   stores. Keep pytest write guards active. Exclude inherited SDD overrides, agent and
   monitor identity, finalizer nonce, artifacts, host config, credentials and service
   endpoints. Build separate fixture identities for bridge, human Bob and worker
   operations. Assert all resolved write locations are below the sandbox before acting.
   Include an isolation test with hostile inherited paths. Never bypass an identity
   check in production code.
3. Initialize a local Git fixture and real bead store using the source CLI. Register a
   fixture project with distinct key and display name, known store visibility via
   metadata or seeded local visibility cache, and isolated dispatch config. Keep Git
   offline. Use real directory resolution and `SaseBeads` with the fixture store (its
   `open_store` injection point can supply the local checkout and operation context).
   Verify the CLI and bridge see the same store. Use the merged config that
   `task_type_spec()` actually reads. Start a fresh process on switches to avoid stale
   plugin registries. Keep bridge and admission timestamps consistent.
4. Run `run_tick` with real Bob, gates, journal, named lookup and notification store.
   Record every call at the shared
   `sase.bead.task_launch.submit_task_launch_for_project` boundary and return a distinct
   proc acknowledgement each time. Both `SaseLauncher` and `_bead_task_triage_admission`
   import it at call time. The recorder must never deduplicate or mark the worker
   started. Persist attempts across process restarts. Keep all launch-capable operations
   inside this guarded driver, including `answer_gate`. Never execute an unguarded gate
   script.
5. Prove first-enable baseline, tag, observe, settle, draft and claim produce one actual
   Bob note, one linked task, one stored typed bead with matching request digest, one
   pending gate and zero submits. Verify the gate uses the display name. Provide helpers
   to reopen stores, inspect real records, capture CLI output and advance the fixture
   independently of submit. Document the test invocation alongside the suite.

## close

- Draft through the bridge under enforcement. Check the stored `close_requires_return`
  and generation's `enforced` stamp. Simulate worker pickup with the fixture store's
  lifecycle API. Keep the worker's temporary checkout and artifacts isolated from the
  invoking SASE turn.
- In a dedicated test run the actual venv `sase bead close` and `sase final submit` with
  a primary `bead_action: close` against the missing return. Use a real dirty fixture
  repo, default finalizer plan, synthetic turn nonce and assigned bead, and the manifest
  from that fixture's `sase final context -f json`. See SASE's
  `tests/finalizer_declaration_channel_test_helpers.py` and
  `test_finalizer_declaration_bead_close_status.py` for the declaration shape. Do not
  patch dirty state, close facts or validation. Require exit 2 and the return command in
  the close refusal, the missing-return diagnostic on submission, no accepted
  declaration and an unchanged open worker bead.
- Run `sase bead return` with outcome, summary, verify and valid evidence. Read back the
  actual record. Refresh fixture context as needed and prove submission succeeds while
  the bead is still eligible. Then prove direct close succeeds and persists `done` with
  the record intact. Use separate identically drafted cases if required to isolate each
  path. An accepted declaration alone cannot prove a close. Expose a reusable worker
  finish helper without coupling ordinary harvest tests to declaration setup.

## authority

- Follow `docs/dispatch.md` under “Authority handoff” in the fixture. Run the mounted
  `sase bob dispatch handoff --check`, `--apply` and `--revert` commands and parse the
  one JSON result plus exit status. A real pending gate must yield `busy` on apply and
  unchanged gate authority. Show the drain counters. Answer Launch immediately before
  apply, confirm one recorded submission and drain to zero. Run
  `sase flag enable approved_launch` in the fixture driver only after proving machine
  state and scheduler discovery resolve inside the temporary home with no scheduler
  running. Recheck for `ok`, apply twice and verify the durable authority after
  reopening. Replay the old gate command under approved authority and assert refusal and
  no new submit.
- For a second request just after the switch, assert exactly one owned `bob-tag` grant
  with matching project, bead, generation and request, a fresh report and zero new
  gates. Exercise `sase bead approved-launch dry-run` and `status --json` on nonempty
  data. Cross-check New York daily counts against journal status per parent epic note 1.
  Use real `run_approved_launch_admission` with the fixture inventory and logger. Replay
  bridge and admission ticks before and after launch proof. Check persisted reservation,
  proc acknowledgement and launch proof. Include replay of a grant for the already
  gate-launched request with real worker proof. Assert the full submit sequence by
  request and bead, including exactly one for each eligible request.
- Interrupt `_apply_result` just before and just after the actual
  `Ledger._set_launch_authority` write in separate cases. Restart with the same files,
  check the single surviving authority, retry and exercise a launch. Simulate a lost
  acknowledgement after recording an approved submit. Prove it stays reserved without a
  second submit until observed proof. Interruptions must be observed by the test. Never
  fake journal decisions.
- Rehearse rollback with an outstanding unsubmitted grant. Run `sase bob dispatch pause`
  in the fixture, tick to report `tripped`, verify status, revert to `gate`, check
  revocation and preservation of consumed launches, then run
  `sase flag disable approved_launch` in the same fixture. An unresolved reservation
  must stay fenced until proven. Provide reusable handoff and admission helpers in their
  own module.

## completion

- The canonical host examples are in Rust
  `crates/sase_core/src/agent_scan/host_completion.rs`, especially `record`,
  `write_finalizer_result` and the precedence tests. Materialize the current shapes in
  the fixture project's discoverable run directories. Use real plan serialization and
  matching digest, summary, instance results, names, timestamps and done markers.
  Refresh against current producer output if the wire changed. Assert the real named
  lookup and `sase.agent.host_completion.lookup(bead_id)` return the expected turn and
  verdict through the artifact index and Rust. Never inject a verdict.
- In a dedicated failure test, give an enforced, launched, closed-done bead valid
  evidence and a completed outcome with a failed finalizer. Assert `finalizer_failed`,
  then tick twice. Inspect every Bob update, final note, ledger, notification and trip
  history. Expect Failed with reason `finalizer failed`, no transient Review or Review ·
  thin and no false-Review trip. Prove the positive control with settled finalizers and
  the same return shape reaches Review with the original evidence, summary and verify.
- In a separate compatibility test launch a real unenforced gate generation. Change
  fixture enforcement and perform the authority handoff while it is in flight. Finish it
  with the legacy fenced transcript, without a stored return. Assert its original stamp,
  best-effort Review mapping and single launch survive subsequent ticks. Prove a fresh
  generation under the new settings is stamped and follows strict harvest. Export the
  settled generation setup for redo.

## redo

- From real Review invoke the debug `bob agents redo` verb with the rendered expected
  state and `--feedback-file -` on synthetic stdin. Retry the exact request. Capture N's
  closed bead, return, old note and task first. Use the real change request ID through
  repeated ticks and reopen the stores.
- Reproduce the link mismatch in a real-store test. Resolve the prior bead by ID before
  mutation. In the bridge write the canonical `bead:<resolved prior ID>` target with
  `derives-from` and supported `derived` origin. Verify the persisted outgoing edge on a
  fresh read. Exercise recovery after creation before linking. A retry must complete or
  safely refuse incomplete lineage before claiming, never adopt an unlinked match or
  create another generation. Keep the generation's enforcement stamp.
- Assert a single N+1 request, bead and note with the same anchored task, `supersedes`,
  and feedback quoted as data under Requested changes. Inspect the original Markdown and
  Bob JSON. N retains its terminal result, note history, closed bead and exact return.
  Allow Bob's intended change request and `next` metadata on the old note. The task has
  exactly one agent link to N+1. Advance N+1 through the current authority to
  completion, retry and prove N stays terminal, only N+1 advanced and no N+2 exists.

## privacy

- Extend `test_privacy_timing.py` and the scan helpers to cover the real flows. Plant
  distinct markers in private surrounding material, the allowed task snapshot and redo
  feedback. Assert their presence at input and at permitted destinations. Keep every
  epic 2 exclusion. Allow only its clean snapshot surfaces for task text and the
  intended quoted destination for redo. Bob's own source change request and its readback
  are vault inputs. Outside Bob, feedback belongs only in N+1's quoted section. Match
  exact fields and sections so a leak elsewhere in the same payload fails.
- Inspect real returns and evidence, both beads, worker reads, notes and gate
  presentation, grant provenance, source reports, reservations, SQLite rows in both
  stores, bridge journal, handoff, dry-run and status streams, tick results,
  notifications, submit arguments and logs. Exercise nonempty success, refusal and retry
  paths. Capture both stdout and stderr and logging from subprocesses. Add a negative
  control injecting a marker into captured data to prove the scanner fails. Report
  surface and marker ID only on failure.
- In bob-plugins extend `scripts/test-ledger-tools-agent-card.cjs` at the existing
  action tests. Feed the real card handler private markers in feedback and response
  details, including a refused action. Assert actual captured Notices are present, use
  the expected safe copy and never echo markers. Assert feedback goes only on stdin.
  Keep this UI proof in its owning test suite so standalone bridge tests require no
  plugin checkout. Run the focused Node test, `npm test` and `npm run docs:check` with
  the checkout's lockfile dependencies. Never sync to the vault.

## Landing evidence

The child epic's land agent verifies all six phases and their landed revisions, reruns
the combined source-backed `just e2e` and guarded bridge check, and confirms the Notice
suite results. Report the five named proof outcomes, runbook transition counts, privacy
surfaces and any identical baseline failures. Carry proposed follow-ups to
`sase-1yx.6.1.12`. Handle the child epic through its own landing workflow and complete
only the delegated `prove` assignment according to the host's closure instructions.
Leave `sase-1yx.6.1`, `sase-1yx.6` and `sase-1yx` to their owners. No rollout.

## Governing decisions

- `decisions:rust-core-required` keeps the existing domain rules in Rust.
  `decisions:plugin-commands` requires exercising the mounted plugin CLI.
  `decisions:project-labels-never-keys` governs rendered project labels.
- `decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion`
  and `decisions:gates-never-block` govern settlement and handoff.
  `decisions:helpers-return-roots-declare` reserves live declarations to roots.
- `decisions:hold-pull-fail-open` concerns scheduling holds only. Approved launch must
  fail closed on missing proof. `decisions:corpus-before-mechanism` keeps the scope to
  these invariants and existing contracts.
- `decisions:global-install-is-human-only`, `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit` govern isolation and checks.
  `decisions:size-alias-effort-ladder` guides the bounded phase sizes.
