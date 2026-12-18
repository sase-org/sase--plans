---
tier: epic
title: Bob delegation exit proofs for research, plans and private life areas
goal: Prove all five real-mix contracts with debug Bob and source SASE in isolated
  fixtures, including zero private markers on public or shared outputs.
parent_bead: sase-1yx.8.1.8
phases:
- id: sandbox
  title: Extend the source-backed driver to two projects and real launch preparation
  depends_on: []
  size: medium
  description: 'sandbox: build the isolated mixed-mode driver, private body and public
    sase stores, fresh visibility fixture and recorded launch boundary. Prove isolation
    and direct dispatch.'
- id: research
  title: Prove default and linker research delivery and refusal
  depends_on:
  - sandbox
  size: medium
  description: 'research: drive #agent_research through both admission paths and the
    installed swarm. Verify binding, explicit registration, evidence, harvest and
    failed delivery against real stores.'
- id: capture
  title: Prove a single research-highlights ADD with correct credit
  depends_on:
  - research
  size: medium
  description: 'capture: run the installed hook filter and real chezmoi capture script
    on the research scenarios. Verify draft exclusion, replay, publisher identity
    and URL fallback.'
- id: plans
  title: Prove tale and epic delivery, progress and opt-in parent closure
  depends_on:
  - capture
  size: medium
  description: 'plans: exercise #agent_plan gates, session settlement, two real child
    phases, opt-in close, withheld returns, non-Bob controls, rejection and cancellation.'
- id: routes
  title: Compare both preview forms with dispatch and challenge every area store
  depends_on:
  - plans
  size: medium
  description: 'routes: test mounted preview and area-check with debug Bob, real SASE
    inventory, fresh per-store visibility, eligibility refusals and vault byte comparisons.'
- id: privacy
  title: Prove private data stays out of public stores and shared output
  depends_on:
  - routes
  size: medium
  description: 'privacy: drive all three modes and redo through the mixed sandbox,
    scan all output surfaces, prove refusal of public fallback and repair any proven
    in-scope leak.'
proposed_by: bbugyi200.athena.sase-1yx.8.1.8
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-17 21:58:04
status: done
bead_id: sase-1yx.8.1.8.1
---

- **PROMPT:** [prompts/202612/bob_real_mix_exit_proofs.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_real_mix_exit_proofs.md)
- **PARENT:** [202612/bob_loop_epic4_real_mix.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic4_real_mix.md)
- **BEAD:** [sase-1yx.8.1.8.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.8.1.8.1.md)

# Bob delegation exit proofs

This child epic delivers the `prove` phase of `plan:202612/bob_loop_epic4_real_mix.md`
under `plan:202612/bob_loop_umbrella.md`. All six phases extend the same
`sase-bob/tests/e2e` suite. Keep them sequential so each can reuse the previous phase's
driver, fixtures and verified scenarios. One final run must exercise the whole path from
the task line to the persisted Agent Note.

## Starting point and boundaries

At planning time `sase-bob@85289a9` contains the bridge modes and fake-backed tests. The
source-backed driver still assumes one garden project, one cached private primary, and
stops at a recorded task submission. The last enforcement landing passed 36 e2e cases.
Keep those cases. The prior bridge check used a released SASE lacking
`sase.bead.approved_launch` (sase-1yx.8.1.5 note 1). Recheck with the sources below.
SASE `506b165b05` includes `d8901c9dba` and its core pin includes `5ad7af5a`. Bob CLI
includes `b9bcc029` and the plugins include `7e6e494b`. Recheck heads before work. Do
not reimplement features that landed.

- Stay in the SASE project. Use `/sase_repo` and `sase repo open <name> -r "<reason>"`
  for each needed checkout. Read its instructions. Use only the returned paths. The test
  owner is `sase-bob`. Use `sase-core`, `bob-cli`, `sase-research-artifacts`, `chezmoi`
  and `gh:bobs-org/bob-plugins` as dependencies. Keep chezmoi and the research plugin
  strictly read-only. Use only synthetic data, isolated homes and local Git remotes. No
  live vault access, real worker/provider launch, external notifications, deployment,
  global installs, service or live config changes, plugin sync, bind command, memory
  edits or life-area opt-in. Only Bob verbs mutate vault state after fixture setup.
- Build `cargo build --locked --bin bob` in the opened bob-cli checkout. In sase-bob set
  absolute `SASE_PYTHON_PATH` to the current SASE root and `SASE_RUST_CORE_PATH` to the
  opened core root. Run `just install-venv` there to build the source binding, then
  `uv pip install --python .venv/bin/python --no-deps "<research-plugin-root>"` for the
  local provider without replacing SASE or its binding. Check the actual loaded paths,
  binding capabilities and plugin entry points. Never rely on a global Bob or SASE for a
  fixture.
- Run the affected tests with `just e2e <test-file>` using those source paths and
  absolute `BOB_E2E_BIN` set to the fresh debug executable. From capture onward also
  pass `BOB_E2E_RESEARCH_CAPTURE` pointing at the opened chezmoi
  `home/bin/executable_bob_research_capture`. Require missing inputs to fail clearly in
  the relevant explicit e2e lane. Leave ordinary test collection independent of them.
  Document the commands in `tests/e2e/README.md`.
- Run `sase tool run check` at each edited repo root, with `BOB_E2E_BIN` unset for the
  ordinary bridge check. Preserve the 90% coverage gate. Route long commands through the
  SASE monitor workflow. Record actual counts and failures. Fix proven in-scope defects
  at their owner with focused regression coverage. Never mock a failing policy, weaken
  assertions or skip required proofs. For an unrelated check failure reproduced
  identically on the clean base, record the evidence and any existing task in a
  `PROPOSED FOLLOW-UP:` on the assigned phase and close per the phase instructions.
  Create no beads. Check each phase's epic symbols before closing only that phase.

## 1. Sandbox

Extend `real_sase_driver.py`, `real_sase_support.py` and `RealSaseWorld` with an opt-in
scenario family. Keep SASE imports inside the fresh `python -I` child after environment
scrubbing. Preserve the original driver defaults and its hostile-environment tests.

1. Register distinct synthetic `body` and `sase` projects with keys different from
   display names. Give each a real local primary, beads, plans, research and agents
   stores and separate operation contexts. Resolve by project, including on reopen.
   Assert actual CLI inventory sees each store, writes stay inside the sandbox, and the
   public and private roots are disjoint. Use fixture-only config for routing,
   enforcement, modes, writer, and approved launch. Baseline before tagging.
2. Make visibility configurable per store. Keep the existing ban on ambient `gh`. For
   fresh lookups use a sandbox-only responder restricted to the expected
   `gh repo view … --json visibility` calls, with a query log and no forwarding. Keep
   Git local even when using synthetic GitHub slugs for inventory. Test both private and
   public routes with a direct control, including durable readback.
3. Reuse tick, clock, gate, handoff and journal helpers. Turn a recorded submit into an
   isolated call through the real `sase bead work` task handler and checkpoint.
   Intercept final agent spawning to capture segment text, environment, project and
   expected names with matching acknowledgements. Capture raw CLI streams separately.
   Never set live bead statuses. Keep private prompts in the private fixture. Exercise
   the seam with a direct task, prove one submission on replay, and leave reusable
   scenario helpers for research, plan and privacy.

## 2. Research delivery (proofs 1 and 2)

Add driver scenarios and marked tests. Extend the sealed finalizer and index technique
in `real_sase_completion.py` to named members with distinct timestamps, clan metadata,
running, waiting, pending gate, failed and settled facts. Assert real
`lookup_research_clan` and `lookup_research_report` readback, then tick and inspect both
the ledger and debug Bob's persisted note. Simulate worker actions, never the verdict,
artifact lookup, or harvest mapping.

- Dispatch open `#agent_research` tasks through approved launch and the compatibility
  Launch gate in separate worlds. Exercise both default and linker delivery. Check one
  medium Bob bead requiring a return, one request, one daily debit and one Agent Note
  per delegation. Check one grant and admission in approved mode, one answered gate
  without a competing grant in gate mode, and one submit even on a retry.
- Resolve the installed `research_swarm` through `sase.bead.work_research`. Exercise
  `linker=false, plan=false` and `linker=true, plan=false`. Verify the optional
  `research_linker` field is absent by default and stamped as `"true"` for linker
  requests. Enable cdx and cld in the fixture. Check actual segment owners, wait edges,
  routed VCS prefix on every segment and dot-free slug. Only `research.<slug>.final` has
  the bead directive, `SASE_BEAD_ID` and preclaim. Default has neither linker nor
  planner and requires explicit registration on the lead. Check Running, Needs you on a
  pending gate and no early Review.
- Complete the researchers and publish synthetic files in the routed research Git
  checkout. Use the source artifact-create path under the actual publisher's fixture
  agent context. Default registers `<YYYYMM>/<name>/<name>.md`. With linker enabled the
  lead registers `<name>__final.md` and leaves the bead open. The linker registers the
  canonical file under a different explicit identity. Save real commit SHAs and
  publisher information for proof of capture. Record a real bead return citing both the
  publisher's `file:explicit:<id>` and canonical `research:` label, then close. Require
  settled completion and Review carrying exactly that ID in `report_artifact`.
- Exercise closed, settled cases with a valid return but absent or intermediate-only
  registration and a linker missing its own registration. Require Failed with
  `report not registered`. Exercise a failed linker and an awaited researcher failure.
  Check every negative history for zero Review, thin Review or published report ID.

## 3. Capture (complete proofs 1 and 2)

Use the same research flows. Configure
`use: sase-research-artifacts@research-highlights` and run the actual capture script via
the isolated interpreter. Follow SASE's `tests/test_file_hook_dispatch_regression.py`
for `produce_commit_file_hooks` and `reconcile_commit_file_hooks`. Run persisted batches
deterministically with `sase.file_hooks.runner.execute_batch` in place of detached
spawning. Observe audits, matched paths and real invocation counts. Avoid duplicating
the provider filters.

- Artifact creation, researcher drafts and `__final.md` must contribute zero matched
  ADDs. Each canonical commit must contribute exactly one matched ADD and one capture.
  Finalizer replay cannot double it. Check command exit and recorded `bob ref create`
  arguments, excluding help probes from the count.
- Use a hook-only PATH with debug Bob or a recording ref fixture for show/create that
  exposes the real debug help contract. Keep the canonical file beside `__final.md` in
  linker cases. Verify the default lead credit, and exercise
  `sase agent url <lead> --cwd <topic-dir>` with controlled HTTPS success and lookup
  failure in separate runs. Success credits the lead with `-g` and `-u`, failure retains
  the linker. The Agent Note's report identity stays the canonical publisher's in both.
  Do not invoke a live reader, renderer or sync service.

## 4. Plans (proof 3)

Drive `#agent_plan` in the same enforced sandbox. Verify the stored mode, large size,
`close_requires_return`, `close_on_delegated_child`, bound planner and planning
instruction. Use real indexed session and gate records for harvest. Test each outcome in
a clean scenario, checking persisted notes after each transition.

- Pending PlanApproval and EpicApproval show Needs you. For an approved tale, track the
  successor turn in the planner session with no child epic. Require return, done close
  and settled host completion for Review. A `plan_rejected` outcome must show Failed
  with `plan rejected`.
- Create the approved child plan under the actual task using the source epic creation
  path, with two real phase children. Use the phase and land identities from SASE. Show
  Running and fresh `Epic · 0/2`, `Epic · 1/2`, `Epic · 2/2` as phases finish, including
  a waiting land agent. A pending phase or land gate preserves progress while showing
  Needs you. Record the parent's return before closing the child done. Prove by
  reopening the store that the single child close also closed the parent done. Require
  settled land completion for Review. Never close the fixture parent separately to make
  the cascade pass.
- A non-opted-in ordinary task (use a non-Bob type such as `bug`) with a landed child
  stays open. Give it a return if required so lack of opt-in is the only reason to
  withhold closure. For opted-in Bob, missing return leaves a closed child and unclosed
  parent with the withholding note. A canceled child leaves its parent unclosed. Those
  two Bob cases and failed land finalization must show Failed without any Review
  transition.

## 5. Preview and area checks (proof 4)

Run mounted `sase bob` commands through the source venv CLI. Read the fixtures with
debug Bob. Keep expected values independent of the preview implementation.

- Before dispatch use `preview --note PATH --line N -f json` on a line with no block ID
  and `preview --task LOCATOR -f json` on the corresponding real locator. Compare full
  vault file inventories and bytes before and after each call. Compare exact route,
  project, visibility, tag, size and eligibility fields against subsequent dispatch for
  each mode and both projects. Assert `→ body 🔒` and `→ sase 🌐`, no directory keys or
  task text. Check disabled modes and an unknown required store give matching refusals
  and no unintended delegation.
- Run `area-check body -f json` before fixture opt-in. Require exit 0, all five stores
  private and `sentinels_clean: true`. Against a primed private cache, vary primary,
  beads, plans, research and agents individually through public and unknown. Assert
  fresh queries, nonzero exit and correct failing store. Cover optional attachments
  absent, private and public. Check output contains no sentinel.

## 6. Private life areas (proof 5)

Use the real dual-project scenarios. The small synthetic check in `bob_sase.commands`
cannot stand in for actual dispatch. Exercise private direct, plan and research tasks
with distinct title, open requirement, excluded note and image markers. Drive real redo
feedback with `bob agents redo --feedback-file -`. Put distinct markers in the private
plan and canonical research report. Follow through launch, return, harvest and replay.
Prove inputs were present, each permitted private copy reached its intended destination,
and excluded material never entered worker snapshots. Include public control traffic.

- Extend `privacy.py` and `real_sase_privacy.py` with a strict public/shared scan.
  Inspect the real public primary and all public beads, plans, research and agents
  stores including events, prompts, archives and fixture commit contents. Inspect gate
  records, notifications.jsonl, all tables and persisted bytes of dispatch.sqlite and
  approved_launch.sqlite including WAL if present, submission records, CLI
  stdout/stderr, captured logging, proc and hook logs and driver output. Use the actual
  resolved paths. Scan at transitions so later updates cannot hide leaks.
- Only exact private source fields and intentional private destinations can contain
  allowed markers. Distinguish structured vault input from emitted output. Keep scanning
  stderr and all shared fields. No whole-message exemptions, masking before the scan or
  global title exceptions. Assert coverage by surface and use deliberate leak controls
  on copies to prove detection. Report only surface IDs and counts.
- Specifically exercise captured task launch output. `bob_sase.draft` uses the snapshot
  title and `src/sase/bead/cli_work_task.py` prints `issue.title` in the summary and
  success lines. If this exposes a marker in shared streams or logs, fix the Bob launch
  presentation at its source and add a targeted regression in SASE. Preserve non-Bob
  behavior and the private task content. Rerun the raw scan.
- Route a distinct `private_sources` subtree via its farther ancestor to otherwise
  allowed public `sase`. Prove the `private_source` refusal before a durable copy,
  grant, submit or fallback. Verify public stores remain unchanged for that request.

## Landing and proof record

The child land agent verifies all six phases and the five proofs on the integrated
heads. Rerun the guarded bridge check and the entire `just e2e` lane in the source
environment above, with the real capture path and fresh debug Bob. Confirm every
required case ran and the public/shared sentinel hit count is zero. Verify any other
edited repo's guarded check. Record versions, run IDs, test counts, coverage and
evidence for any independently reproduced clean-base failures.

Complete proof 4 with `npm ci`, `npm test` and `npm run docs:check` in the opened
bob-plugins checkout. Set `BOB_CLI_DIR` to the opened CLI checkout, `BOB_BIN` to its
fresh debug Bob and put its directory first on PATH. Keep the hermetic test environment.
Confirm Delegate and Agents dash tests actually run, including exact section order, redo
folding, stale progress, zero state without badge and disabled defaults.

Reopen chezmoi read-only and record the HEAD and exact current insertion contexts on the
delegated prove bead for the real-mix land agent. At `33012325`,
`home/dot_config/sase/sase_athena.yml` lines 247–256 have enforcement enabled,
dispatch_ok without life areas, dispatch enabled and approved_launch enabled. The future
modes block sets `bob_sase.modes.plan` and `bob_sase.modes.research` to true. Any future
additions to `dispatch_ok` and `private_sources` depend on the rollout gate's explicit
selections (default empty) and successful area checks. In
`home/dot_config/bob/config.yml` lines 63–70, `agent_card.actions` is true. Future
`delegate: true` goes beside it and `agents_dash.enabled: true` in a sibling block.
Record drift and proposed rollout context only. Leave all opt-ins to rollout-4.

Pass discovered follow-ups to the real-mix land agent using the assigned bead notes.
Check epic symbols for the child and `sase-1yx.8.1.8`. The child land agent closes its
own completed epic with verification evidence and verifies the delegated close of
`sase-1yx.8.1.8`. Leave `sase-1yx.8.1`, `sase-1yx.8`, `sase-1yx` and rollout beads to
their owners. No implementation phase closes an ancestor.

## Governing decisions

- `decisions:rust-core-required` keeps policy and verdicts in the real binding.
  `decisions:plugin-commands` and `decisions:project-labels-never-keys` govern mounted
  CLI tests and labels.
- `decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion`
  and `decisions:gates-never-block` govern settlement and gate succession.
  `decisions:helpers-return-roots-declare` reserves declarations for root turns.
- `decisions:global-install-is-human-only`, `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit` govern isolated builds and verification.
- `decisions:corpus-before-mechanism` keeps this to existing contracts.
  `decisions:size-alias-effort-ladder` leaves the bounded phases on their size aliases.
