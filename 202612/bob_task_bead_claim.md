---
tier: epic
title: Unify SASE-to-Bob task claiming across
goal: "Attach active SASE workers to Obsidian Bob tasks through one guarded sase bob
  claim engine so #bob(...) and /bob_task_bead deliver full origin: dispatch Agent
  Cards, enforced evidence, and truthful Review on the writer host without
  double-launching or mutating on refusal.

  "
decisions:
  upgrade_bob_macro:
    ask:
      "Upgrade #bob(<locator>) on the writer host to call sase bob claim alongside the
      fallback skill?"
    choices:
      upgrade:
        "Route #bob(...) through sase bob claim on writer (origin: bind fallback
        off-writer)"
      skill_only:
        "Keep #bob(...) on Epic 1 origin: bind; expose sase bob claim via skill and CLI
        only"
    default: upgrade
    why:
      "Shares claim.py, avoids a degraded #bob(...) UX, and solves #research_swarm
      .linker delivery."
    answer: upgrade
  require_dispatch_ok:
    ask:
      Require the routed SASE project to be listed in bob_sase.dispatch_ok for sase bob
      claim?
    choices:
      route_and_privacy:
        Enforce route, same-project equality, and privacy gates without dispatch_ok;
        redo keeps dispatch_ok
      enforce_dispatch_ok:
        Also require project in bob_sase.dispatch_ok, refusing claims outside
        auto-dispatch projects
    default: route_and_privacy
    why:
      A human already launched the worker (matching ^better-bob); autonomous redo still
      checks it.
    answer: route_and_privacy
  skill_name:
    ask: What slash-command name should the fallback claiming skill use?
    choices:
      bob_task_bead:
        Ship /bob_task_bead matching ^bob-task-bead-skill while routing solely via sase
        bob claim
      bob_claim: Ship /bob_claim mirroring the sase bob claim CLI verb
    default: bob_task_bead
    why:
      Matches Bryan's task title and mental model while routing exclusively through sase
      bob claim.
    answer: bob_claim
  allow_scheduled_blocked:
    ask: Allow sase bob claim on [?] tasks blocked only by future schedule or priority?
    choices:
      date_and_priority:
        Permit date/priority [?] tickler pull-ins while refusing dep, unknown, prj,
        awaiting, and stale
      refuse_all:
        Refuse every task with lane == blocked or eligible == false regardless of
        blocked_reason
    default: date_and_priority
    why:
      Pulling scheduled tickler tasks forward manually is routine; dep/prj blocks have
      unmet prereqs.
    answer: date_and_priority
  chezmoi_copy_template:
    ask:
      "Have the land agent file a follow-up bead for adding a Cmd+Y, b #bob(...) copy
      template?"
    choices:
      skip:
        Keep this epic self-contained in sase and sase-bob with no dotfiles follow-up
        bead
      file_followup:
        "Keep this epic self-contained and file a small follow-up bead to add key: b in
        bob/config.yml"
    default: skip
    why:
      "Avoids cross-repo dotfiles coupling during rollout; key: b can be added anytime
      independently."
    answer: skip
phases:
  - id: sase-turn-bead-binding
    title: SASE assigned-bead fallback, atomic turn binding, and work_research fix
    depends_on: []
    size: medium
    description:
      "sase-turn-bead-binding: unify assigned-bead resolution, add atomic bind_turn_bead
      with live runner/followup preservation, and fix work_research -e syntax."
  - id: bob-ledger-v7-and-sase-api
    title: Ledger v7 attached-worker schema and sase_api adapters
    depends_on:
      - sase-turn-bead-binding
    size: medium
    description:
      "bob-ledger-v7-and-sase-api: add Ledger v7 columns and intake/gate guards,
      LaunchFacts.project_key, and SaseBeads/bind_turn_bead adapters."
  - id: bob-claim-engine-and-cli
    title: Guarded sase bob claim engine and CLI
    depends_on:
      - bob-ledger-v7-and-sase-api
    size: medium
    description:
      "bob-claim-engine-and-cli: implement claim.py safety, privacy, writer-pin, and
      atomic LAUNCHED attach logic plus the sase bob claim CLI."
  - id: bob-harvest-and-reactions-attached
    title: Harvest and reactions support for attached workers
    depends_on:
      - bob-claim-engine-and-cli
    size: medium
    description:
      "bob-harvest-and-reactions-attached: track worker_agent/worker_run, add
      direct-to-plan harvest upgrade, and handle skill-claimed research linker handoff."
  - id: bob-macro-and-skill-surfaces
    title: Fallback plugin skill and upgraded
    depends_on:
      - bob-harvest-and-reactions-attached
    size: medium
    description:
      "bob-macro-and-skill-surfaces: author the sase-bob plugin skill and wire
      #bob(<locator>) through sase bob claim with off-writer bind fallback."
  - id: bob-claim-e2e-verification
    title: End-to-end and safety verification suite for sase bob claim
    depends_on:
      - bob-macro-and-skill-surfaces
    size: medium
    description:
      "bob-claim-e2e-verification: add integration and real-sase/bob e2e tests proving
      zero-mutation refusals, zero double-launch, and truthful Review."
proposed_by: bbugyi200.apollo.research.9p.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 13:51:02
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_task_bead_claim.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_task_bead_claim.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                               | Why                                                                                                                    |
| ------------ | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/bob_task_bead_skill/bob_task_bead_skill__final.md][1] | Research swarm recommendation and requirements analysis for unified sase bob claim across #bob(...) and /bob_task_bead |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/bob_task_bead_skill/bob_task_bead_skill__final.md

<!-- sase:links:end -->

# Unify SASE-to-Bob Task Claiming Across `#bob(...)` and `/bob_task_bead`

## Context and Motivation

Derived from `research:202612/bob_task_bead_skill/bob_task_bead_skill__final.md` for
`sase.md#^bob-task-bead-skill`.

Today, SASE-launched work on an Obsidian Bob task misses Epic 4's `origin: dispatch`
lifecycle:

- Pasting Bob's clipboard prose (`"the ^<block-id> task in the <path> file"`) gives the
  vault task no link, lane raise, `bob` bead, or Agent Card.
- Even explicit `#bob(<locator>)` runs bind as Epic 1's `origin: bind` note
  (`mode: manual`), which disables clickable Agent Card actions (`Accept`,
  `Request changes`, `Drop`), hides the task from the Obsidian Agents Dash, skips
  enforced `sase bead return` evidence, loses live `Epic · k/n` / delegated close
  tracking on `/sase_plan`, and leaves `#research_swarm` without verified canonical
  `report_artifact` checks.
- Making an LLM-invoked skill the sole claim path would invert pre-spawn host binding
  (`decisions:goals-host-binds`, `decisions:host-owned-completion`), suffer false
  negatives and false positives on optional prompts, and leave `#bob(...)` degraded.

This epic builds **one guarded host-side claim engine** in `sase-bob` (`sase bob claim`,
backed by Ledger v7 attaching an already-running worker directly at `LAUNCHED` without
scheduling a second run), pairs it with a small `sase` assigned-bead unification so
mid-turn attached beads flow through `/sase_final`, `sase stitch create`,
`sase artifact create`, and follow-up turns, and exposes that engine through:

1. **Primary (deterministic, host-owned):** Upgraded `#bob(<locator>)` on the writer
   host (subject to `upgrade_bob_macro`).
2. **Fallback (strictly bounded):** A plugin-shipped skill
   (`src/bob_sase/skills/<skill_name>.md`) exclusively for root agents whose user prompt
   explicitly assigns one specific anchored Bob task as the deliverable without
   `#bob(...)`.

For v1 (writer-host parity on `athena`), **`sase-core`, `bob-cli`, and `bob-plugins`
require zero code changes**; all code lives in `sase` and linked `sase-bob`.

## Governing Decisions

- `decisions:goals-host-binds` — Host-side binding (`#bob(...)`) remains the primary
  deterministic path; the skill is a strictly bounded fallback for explicit prose task
  assignments.
- `decisions:host-owned-completion` and `decisions:handoffs-end-through-host-completion`
  — Unifying `sase` assigned-bead resolution ensures `/sase_final` owns `bead_action`
  and `close_requires_return` on mid-turn attached beads.
- `decisions:helpers-return-roots-declare` — Only root SASE agents may claim a Bob task;
  detectable native helpers (`SASE_NATIVE_HELPER`) are refused before any mutation.
- `decisions:agents-sync-publish-only` — Host-completion scanning is local to the
  executing host, establishing the v1 writer-host boundary (`athena`) and motivating the
  Phase 2 cross-host gateway RPC follow-up.
- `decisions:plugin-commands` — `sase bob claim` mounts cleanly under `sase-bob`'s
  existing `sase_commands` entry point (`bob_sase.cli`).
- `decisions:project-labels-never-keys` — Same-project route verification compares
  canonical SASE project keys (`route.project.key == facts.project_key`), never display
  labels, while Bob surfaces continue displaying project names.
- `decisions:rust-core-required` — No Python reimplementation of Rust core behavior;
  `sase` and `sase-bob` rely on existing `sase-core` close/return/policy checks
  unchanged.
- `decisions:corpus-before-mechanism` — No vault-wide fuzzy search; the skill claims
  only a specific anchored task explicitly assigned in the user prompt.
- `decisions:global-install-is-human-only` — Phase workers never run global
  `just install` or `sase skill init --force`; live package install and skill deployment
  happen post-landing via an install gate after `sase-1yx.9` (Rollout-4) settles on
  `athena`.
- `decisions:check-full-is-explicit` — Phase verification uses `just check` (via
  `sase tool run check` in `sase-bob`).

## Code-Verified Implementation Adjustments

Direct verification against `sase`, `sase-bob`, and `bob-cli` confirmed all load-bearing
claims in the research report and surfaced six concrete implementation details that
phase workers MUST follow:

1. **Runner metadata write-back and follow-up preservation (`sase`):**
   `src/sase/axe/agent_meta.py` (`overlay_live_auto_keys`, `live_plan_successor_meta`)
   and `src/sase/axe/run_agent_helpers_artifacts.py` (`create_followup_artifacts`)
   currently preserve only `AUTO_STATE_KEYS` from disk. Because `bind_turn_bead` stamps
   `agent_meta.json["bead_id"]` mid-turn while the runner holds an older in-memory
   `agent_meta`, runner write-backs (`run_agent_markers.py`,
   `run_agent_runner_launch.py`, `runner_lifecycle_phase.py`) and follow-up creators
   (approved tale coders, feedback replanners, gate/monitor/question successors) MUST
   also preserve live on-disk `bead_id` when the in-memory copy has none.
2. **Project key in `LaunchFacts` (`sase-bob`):** `src/bob_sase/launch.py` currently
   converts `$SASE_AGENT_PROJECT_FILE` into a display label (`project_label`). Add
   `project_key: str | None = None` (`Path(project_file).stem`) to `LaunchFacts` so
   `claim.py` checks `route.project.key == facts.project_key` rather than comparing
   display names.
3. **Authoritative writer-pin check via `bob.anchor` (`sase-bob`):** `sase-bob` never
   reads `bob/config.yml`; per `src/bob_sase/launch_gate.py:888` and `bob-cli`'s
   `anchor.rs`, calling `bob.anchor(...)` (`--origin dispatch`) before ledger
   reservation and bead drafting is the authoritative writer-pin gate (failing closed
   with `not_writer` off-writer before any vault, ledger, or bead mutation, acting as a
   byte-identical no-op on already-anchored tasks, and returning post-anchor `digest`).
   `--dry-run` stays strictly read-only and skips `bob.anchor`.
4. **Exact `blocked_reason` values (`bob-cli` -> `sase-bob`):** `bob-cli` emits
   `blocked_reason` values `"dep"`, `"unknown"`, `"prj"`, `"stale"`, `"awaiting"`,
   `"repeat"`, `"priority"`, and `"date"`. Under
   `allow_scheduled_blocked = date_and_priority`, allow-list `{"date", "priority"}`
   explicitly so `"dep"`, `"unknown"`, `"prj"`, `"awaiting"`, and `"stale"` fail closed
   (`"repeat"` is also refused by `flags.recurring`).
5. **Ledger mode upgrade (`sase-bob`):** `ANNOTATIONS` in `src/bob_sase/ledger/store.py`
   does not include `"mode"`. Add an explicit
   `Ledger.upgrade_mode(request_id, *, expect: LedgerState, to_mode: str)` method
   validating `direct -> plan` rather than making `mode` arbitrarily mutable through
   `annotate`.
6. **Multi-turn session matching vs. short-name reuse (`sase-bob`):** When a claimed
   worker advances across turns (`1o3` -> `1o3--2`), the newest turn gets a newer
   `artifacts_dir.name` than `worker_run`, while inheriting
   `agent_meta.json["bead_id"] == request.bead_id`. `harvest.py` and `reactions.py`
   match a looked-up agent to the generation when
   `artifacts_dir.name == request.worker_run` OR
   `read_agent_meta(artifacts_dir).get("bead_id") == request.bead_id`, preventing both
   false rejection of multi-turn sessions and spoofing by a later unrelated agent that
   reuses the same short name.

## Cross-Repository Workflow Notes

- Phases targeting `sase-bob` MUST open the linked checkout with
  `sase repo open sase-bob -r "<reason>"` and perform all `sase-bob` reads, edits, and
  verification inside the printed path.
- In `sase-bob`, run checks through `sase tool run check` (enforces `ruff check`,
  `ruff format --check`, `mypy --strict`, and `pytest --cov` with `>= 90%` branch
  coverage). When contract tests need the newly landed `sase` changes in `sase-bob`'s
  `.venv`, install the workspace `sase` checkout into `sase-bob/.venv` cleanly (without
  touching global installs; `decisions:global-install-is-human-only`).
- Do NOT edit `sase/memory/` or `AGENTS.md` (R7: zero public core-memory tax). Do NOT
  run `sase skill init --force` during phase implementation (`generated_skills.md`).

## Phases

### Phase 1: `sase-turn-bead-binding`

- **slug:** `sase-turn-bead-binding`
- **size:** `medium`
- **depends_on:** `[]`
- **repo:** `sase`

Unify assigned-bead resolution across `sase`, add the atomic one-way mid-turn bead
binding helper, preserve mid-turn `bead_id` across runner write-backs and follow-up
turns, and fix the broken `-e` syntax in `work_research.py`.

#### Implementation Details

1. **Shared assigned-bead resolver (`src/sase/bead/assigned_bead.py`):**
   - Extract
     `resolve_assigned_bead_id(*, env: Mapping[str, str] | None = None, artifacts_dir: Path | str | None = None) -> str | None`
     with lookup order: `SASE_PHASE_BEAD_ID` -> `SASE_BEAD_ID` ->
     `agent_meta.json["phase_bead_id"]` -> `agent_meta.json["bead_id"]`.
   - Re-use this helper from `src/sase/bead/assigned_near_miss.py` (`_assigned_bead_id`)
     so there is one canonical implementation.
   - Wire `resolve_assigned_bead_id()` into the four sites that currently inspect only
     `os.environ.get("SASE_BEAD_ID")`:
     - `src/sase/finalizers/_declaration_context.py` (`_assigned_bead_context`) —
       enables `/sase_final` `bead_action` and `close_requires_return` preflight on
       mid-turn attached beads.
     - `src/sase/main/stitch_create_handler.py` (`_resolve_env_bead_id`) — stamps
       `BEAD=` commit tags on commits made after claiming.
     - `src/sase/artifact_cli/create.py` (`--bead` empty-value fallback) — defaults
       `sase artifact create -b` to the claimed bead.
     - `src/sase/commit_instructions.py` (`build_commit_details`) — uses the resolved
       bead when `bead_id` is omitted.
2. **Atomic one-way turn-binding helper (`src/sase/agent/bead_binding.py`):**
   - Export `BeadBindingConflictError`, `BeadBindingError`, `BindTurnBeadResult`, and
     `bind_turn_bead(artifacts_dir: Path | str, bead_id: str, *, env: Mapping[str, str] | None = None) -> BindTurnBeadResult`.
   - Validate non-empty `bead_id` and existing `agent_meta.json` inside `artifacts_dir`.
   - Refuse when `_native_helper_is_active()` / `SASE_NATIVE_HELPER` is active
     (`decisions:helpers-return-roots-declare`).
   - Acquire an exclusive `fcntl.flock` lock on a sibling `.agent_meta.lock` file around
     read-check-write.
   - Refuse with `BeadBindingConflictError` if any of `SASE_BEAD_ID`,
     `SASE_PHASE_BEAD_ID`, `SASE_EPIC_BEAD_ID` (from `env`), or on-disk `phase_bead_id`
     / `epic_bead_id` is set, or if on-disk `bead_id` is set to a different value.
   - Return `BindTurnBeadResult(bead_id=bead_id, changed=False)` idempotently if on-disk
     `bead_id == bead_id` and no conflicting env/meta binding exists.
   - Otherwise set `meta["bead_id"] = bead_id` and write atomically via
     `sase.axe.agent_meta.write_agent_meta_atomic(artifacts_dir, meta)`.
   - Add `# symvision: https://github.com/bobs-org/sase-bob.git` where appropriate if
     Symvision flags cross-repo public symbols.
3. **Preserve mid-turn `bead_id` across runner write-backs and follow-ups:**
   - In `src/sase/axe/agent_meta.py`: add live-bead overlay preservation (e.g.,
     `overlay_live_turn_keys` or preserving non-empty on-disk `bead_id` inside
     `overlay_live_auto_keys` / `live_plan_successor_meta` when the in-memory dict does
     not already carry a `bead_id`, without allowing removal of a launch-time
     `bead_id`).
   - In `src/sase/axe/run_agent_helpers_artifacts.py` (`create_followup_artifacts`):
     when `base_meta` lacks `"bead_id"` and `prev_artifacts_dir` is provided, read live
     on-disk `prev_artifacts_dir/agent_meta.json` and inherit its non-empty `"bead_id"`
     into `followup_meta`.
4. **Fix `-e` parser bug in `src/sase/bead/work_research.py`:**
   - Update lines ~421 and ~443 in `_append_lead_delivery_instructions` and
     `_append_linker_delivery_instructions` so both rendered `sase bead return` commands
     repeat `-e`: `-e <file:explicit:<id>> -e research:<YYYYMM>/<name>/<name>.md`.
5. **Unit tests (`tests/`):**
   - Test `resolve_assigned_bead_id` and fallback wiring across
     `_declaration_context.py`, `stitch_create_handler.py`, `artifact_cli/create.py`,
     `commit_instructions.py`, and `plan_propose_handler.py` when `SASE_BEAD_ID` is
     unset and `agent_meta.json["bead_id"]` is bound via `bind_turn_bead`.
   - Test `bind_turn_bead` fresh bind, idempotent replay, conflict refusal (env vars and
     disk keys), native-helper refusal, and atomic write.
   - Test live on-disk `bead_id` preservation across `overlay_live_auto_keys`,
     `live_plan_successor_meta`, and `create_followup_artifacts`.
   - Test parsing the rendered `sase bead return` command strings from
     `work_research.py` through `register_bead_return_parser`.

#### Verification

- Run `just fix` and `just check` in `sase` until green.

---

### Phase 2: `bob-ledger-v7-and-sase-api`

- **slug:** `bob-ledger-v7-and-sase-api`
- **size:** `medium`
- **depends_on:** `["sase-turn-bead-binding"]`
- **repo:** `sase-bob`

Add Ledger Schema v7 (`worker_agent`, `worker_run`, `claim_source`), guard autonomous
intake/draft/gate stages from touching attached rows, add `LaunchFacts.project_key`, and
extend `sase_api.py` with the three backend adapters needed by `claim.py` and
`harvest.py`.

#### Implementation Details

Open `sase-bob` via `sase repo open sase-bob`.

1. **Ledger Schema v7 (`src/bob_sase/ledger/schema.py`, `rows.py`, `store.py`,
   `__init__.py`):**
   - Append `_V7` migration (`SCHEMA_VERSION = 7`) adding to `requests`:
     - `worker_agent TEXT` (`NULL` for intake requests; live SASE session name for
       attached workers)
     - `worker_run TEXT` (`NULL` for intake requests; claiming run's
       `artifacts_dir.name` timestamp)
     - `claim_source TEXT NOT NULL DEFAULT 'intake'` (`intake` | `macro` | `skill` |
       `cli`)
   - Update `Request` dataclass and `Request.from_row` with `worker_agent`,
     `worker_run`, `claim_source` (default `"intake"`), plus `CLAIM_SOURCES` constant.
   - Add `Ledger.reserve_attached(...)` to insert a `RESERVED` generation directly from
     an anchored task (no `Observation` row required, zero `budget` / `daily_cap`
     debit), supporting `supersedes` chaining from a terminal prior generation,
     `claim_source`, `worker_agent`, `worker_run`, `lead_agent`, and `mode`.
   - Add
     `Ledger.upgrade_mode(request_id: str, *, expect: LedgerState, to_mode: str) -> Request`
     allowing only `direct -> plan` (raises `IllegalTransitionError` otherwise) for R6.
   - Add read helpers `Ledger.active_request_for_worker(worker_agent: str)` and
     `Ledger.active_request_for_lead(lead_agent: str)` (returning non-terminal request
     if any) to support idempotency and `#research_swarm` `.linker` lookup.
2. **Guard autonomous pipeline stages from attached rows:**
   - In `src/bob_sase/draft.py`: skip rows where `request.claim_source != "intake"` in
     `_draft` and `_claim` (so an interrupted attach can never be drift-held or
     overwritten by the 60 s intake tick).
   - In `src/bob_sase/launch_gate.py`: skip rows where
     `request.claim_source != "intake"` in `_stage_new`, `_grant_claimed`,
     `_grant_eligible`, `_launch_approved`, and `_revoke_due` (so an attached generation
     never receives a launch gate, approved-launch grant, duplicate launch, or triage
     handoff).
3. **`LaunchFacts.project_key` (`src/bob_sase/launch.py`):**
   - Add `project_key: str | None = None` to `LaunchFacts`, populated from
     `Path(project_file).stem` when `$SASE_AGENT_PROJECT_FILE` or `meta["project_file"]`
     is present, preserving `project` as the display label.
4. **`sase_api.py` additions (`src/bob_sase/sase_api.py`):**
   - Add `assign_in_progress_in_store` and
     `SaseBeads.assign_in_progress(project, bead_id, *, assignee)` moving a freshly
     drafted `open` `bob` bead to `status="in_progress"` with `assignee=assignee`
     (idempotent if already `in_progress` with the same `assignee`; refuses conflicting
     status/assignee), committing, publishing via `_publish`, and scheduling
     convergence.
   - Add `complete_verified_research_in_store` and
     `SaseBeads.complete_verified_research(project, bead_id, *, canonical_ref, canonical_label)`:
     verifies `bead` is open (`in_progress`) with a `done` return record, augments its
     `evidence` list with `canonical_ref` and `canonical_label` (preserving `.final`'s
     `outcome`, `summary`, `verify`, and existing evidence) via
     `project.record_return(...)`, closes `bead_id` with `resolution="done"`, commits,
     publishes, and schedules convergence.
   - Add
     `bind_turn_bead(artifacts_dir: Path, bead_id: str, *, env: Mapping[str, str] | None = None) -> bool`
     adapter calling `sase.agent.bead_binding.bind_turn_bead` and wrapping failures
     cleanly in `SaseApiError` / typed conflict error.
   - Update `Beads` protocol and test doubles under `tests/fakes/` (including returning
     `"digest"` in `FakeVault.anchor` to match real `bob-cli`).
5. **Tests:**
   - Migration tests v6 -> v7, `reserve_attached` (zero budget debit, generation
     chaining, non-terminal refusal), `upgrade_mode` (`direct -> plan` allowed, other
     transitions refused), `draft.py` and `launch_gate.py` skipping
     `claim_source != "intake"` rows across a full tick.
   - `LaunchFacts.project_key` tests in `tests/test_launch_and_fanout.py`.
   - Unit and `@pytest.mark.contract` tests in `tests/test_sase_api.py` exercising
     `assign_in_progress`, `complete_verified_research`, and `bind_turn_bead` against
     `sase`.

#### Verification

- Run `sase tool run check` in `sase-bob` until green (`ruff`, `mypy --strict`,
  `pytest --cov >= 90%`).

---

### Phase 3: `bob-claim-engine-and-cli`

- **slug:** `bob-claim-engine-and-cli`
- **size:** `medium`
- **depends_on:** `["bob-ledger-v7-and-sase-api"]`
- **repo:** `sase-bob`

Implement the single guarded host-side claim engine (`src/bob_sase/claim.py`) and wire
it into `sase bob claim` (`cli.py`, `commands.py`).

#### Implementation Details

Open `sase-bob` via `sase repo open sase-bob`.

1. **Guarded claim engine (`src/bob_sase/claim.py`):**
   - Define `ClaimSource = Literal["macro", "skill", "cli"]`,
     `ClaimStatus = Literal["attached", "already_attached", "dry_run", "skipped", "conflict", "refused"]`,
     and `ClaimResult` dataclass with `.to_json()` (never echoing raw vault task text).
   - Implement
     `claim_for_running_agent(locator: str, *, source: ClaimSource, mode: str = "auto", dry_run: bool = False, env=None, config=None, bob=None, directory=None, beads=None, agents=None, bind_bead=None, clock=None) -> ClaimResult`
     enforcing the exact sequence:
     1. **Caller verification:** Resolve `LaunchFacts` via `resolve_launch(env)`.
        Require `facts.agent` and `facts.artifacts_dir`. Refuse detectable native
        helpers (`SASE_NATIVE_HELPER`). Verify `facts.agent` matches a live local agent
        record in `agents.lookup(facts.agent)` (with matching `artifacts_dir` when
        present). Refuse if `SASE_BEAD_ID`, `SASE_PHASE_BEAD_ID`, `SASE_EPIC_BEAD_ID`,
        or on-disk `phase_bead_id` / `epic_bead_id` is set. For fan-out research clans
        (`fanout.is_fanout(facts.clan, facts.clan_tribe)`): if `source == "skill"` and
        `facts.agent != fanout.lead_of(facts.clan)`, return
        `ClaimResult(status="skipped", reason="research_swarm_non_lead")` without
        mutating anything.
     2. **Task read & eligibility checks:** Normalize locator via
        `normalize_locator(locator)` and read `line = bob.request_for_task(locator)`.
        Refuse closed lanes (`done`, `cancelled`), `flags.prj_line`, `flags.gmail`,
        `flags.recurring`. For `lane == "blocked"` or `not line.eligible`, apply the
        `allow_scheduled_blocked` decision below.
     3. **Mode resolution & routing/privacy checks:**
        - Resolve `mode`: `"auto"` selects `"research"` when
          `fanout.is_fanout(facts.clan, facts.clan_tribe)`, else `"direct"`. Validate
          `"plan"` / `"research"` against `config.modes` and
          `config.enforcement.enabled`.
        - Route via `scan.route_request(line, projects, config.routes)`. Require
          `facts.project_key is not None` and `route.project.key == facts.project_key`
          (refuse cross-project mismatch with `project_mismatch` because `parent_bead`
          cannot cross projects).
        - Resolve store visibility via
          `resolve_store_visibility(directory.visibility, route.project, resolved_mode)`
          and enforce fail-closed exposure checks (`store_unknown`, `private_source`,
          `public_store`) per the `require_dispatch_ok` decision below.
     4. **Dry-run vs. writer-locked attach:**
        - On `dry_run=True`: inspect read-only ledger snapshot (if `ledger_path` exists)
          for active trips, existing generation, and `line.agent_links` conflicts;
          return `ClaimResult(status="dry_run", ...)` without calling `bob.anchor`,
          opening a writer lock, or creating any bead/row.
        - On `dry_run=False`: acquire writer lock via `open_ledger(env, clock=clock)`.
          Check `ledger.active_trip()` (refuse if hard trip active).
        - Check `line.agent_links` and `ledger.current_request(anchor)` (by
          `line.locator` when anchored):
          - If an active generation exists for this `(worker_agent, worker_run)` (or for
            this research clan's `lead_agent` in `mode == "research"`): ensure
            `bind_turn_bead` is stamped when this caller owns the bead (direct/plan
            worker, or research `.final`/`.linker`), and return
            `ClaimResult(status="already_attached", ...)` idempotently.
          - If another active generation exists, OR if `line.agent_links` contains an
            active link stem not belonging to a terminal superseded generation, refuse
            with `status="conflict"` before any write.
          - If a terminal generation exists, record `supersedes = prev.request_id` and
            `supersedes_stem = prev.bead_id`.
        - **Writer-pin & anchor gate (before drafting any bead):** Call
          `anchor_res = bob.anchor(task=line.locator, intent_digest=line.intent_digest, note_revision=line.note_revision, occurrence=line.occurrence)`
          (requires `line.dispatch_ready`). If
          `BobCommandError.error_code == "not_writer"`, return
          `ClaimResult(status="skipped", reason="not_writer")` with zero ledger or bead
          mutations. If `anchor_res.changed`, re-verify
          `anchor_res.intent_digest == line.intent_digest` and use `anchor_res.digest`
          (re-reading `bob.request_for_task(anchor_res.locator)` if `anchor_res.digest`
          is absent and verifying no foreign `agent_links` appeared).
        - **Atomic attach without scheduling:**
          1. Compute `worker_agent` (`lead_agent` for research, `facts.agent` for
             direct/plan) and `assignee` (`lead_agent` for research, `facts.agent` for
             direct/plan).
          2. `ledger.reserve_attached(...)` (`claim_source=source`, `worker_agent=...`,
             `worker_run=facts.run`,
             `lead_agent=lead_agent if mode == "research" else None`,
             `mode=resolved_mode`, `supersedes=supersedes`).
          3. Draft sanitized `bob` bead via
             `beads.draft(destination.key, req.external_ref, bead_draft(...))`
             (`WorkerSnapshot.of`, `enforced=config.enforcement.enabled`,
             `research_linker=use_linker`, `derives_from=supersedes_stem` if terminal
             prior bead existed). Transition `RESERVED -> DRAFTED`.
          4. `beads.assign_in_progress(destination.key, bead_id, assignee=assignee)`.
          5. `bob.claim(task=anchor, bead=bead_id, request=req.request_id, expect=claim_digest, project=destination.name, mode=resolved_mode, size=mode_size(resolved_mode), visibility=store.visibility, supersedes=supersedes_stem)`
             — **no blind digest-refresh retry** (a `digest_mismatch` fails closed
             without overwriting concurrent edits). Transition
             `DRAFTED -> CLAIMED -> LAUNCHED`.
          6. Stamp `agent_meta.json["bead_id"] = bead_id` via `bind_turn_bead` (for
             direct/plan workers and research `.final`/`.linker`; skip for non-lead
             research members `.cdx`/`.grk`/`.gem`/`.plan`).
          7. Write initial
             `bob.dispatch_update(agent=bead_id, request=req.request_id, state="running", host=host_slug(env), model=facts.model, launched_at=iso(now), observed_at=iso(now))`
             and annotate `note_state="running"` in the ledger so the Obsidian chip
             flips to `● Running` immediately.
          8. Return actionable
             `ClaimResult(status="attached", bead_id=bead_id, mode=resolved_mode, note_stem=bead_id, delivery_instructions=...)`.
2. **CLI subcommand (`src/bob_sase/cli.py`, `src/bob_sase/commands.py`):**
   - Add `sase bob claim <locator>` with:
     - `-m/--mode` (`auto`, `direct`, `plan`, `research`; default `auto`)
     - `--dry-run` (read-only preview; writes nothing)
     - `--if-writer` (return exit 0 on `skipped`/`not_writer` instead of exit 2)
     - `-f/--format` (`text` | `json`)
   - Exit codes: `0` on `attached`, `already_attached`, `dry_run`, or `skipped` with
     `--if-writer`; `3` on `digest_mismatch`; `2` on `skipped` (without `--if-writer`),
     `conflict`, or `refused`.
   - Ensure `cli.py` continues importing only stdlib at module top level.
3. **Tests (`tests/test_claim.py`, `tests/test_cli.py`):**
   - Exhaustive unit tests covering every refusal path (zero mutations to vault, ledger,
     beads, or `agent_meta.json`), `not_writer` before draft, `digest_mismatch`
     fail-closed without retry, foreign `agent_links` conflict, idempotent replay,
     superseding terminal generation, privacy/exposure gates (`store_unknown`,
     `private_source`, `public_store`, plus `dispatch_ok` per decision),
     `blocked_reason` matrix per decision, research non-lead skip vs `.final` claim, and
     CLI text/JSON exit codes.

> [!decision] allow_scheduled_blocked = date_and_priority Permit `[?]` tasks when
> `line.blocked_reason in {"date", "priority"}`; refuse `"dep"`, `"unknown"`, `"prj"`,
> `"awaiting"`, `"stale"`, and `None`.

> [!decision] allow_scheduled_blocked = refuse_all Refuse every task where
> `line.lane == "blocked"` or `not line.eligible`.

> [!decision] require_dispatch_ok = route_and_privacy Enforce `store_unknown`,
> `private_source`, and `public_store`, bypassing `not_dispatchable` (`dispatch_ok`),
> `dispatch.enabled`, `daily_cap`, and `unreviewed_hold`.

> [!decision] require_dispatch_ok = enforce_dispatch_ok Run full `qualify_exposure`
> including `not_dispatchable` (`dispatch_ok`), while still bypassing
> `dispatch.enabled`, `daily_cap`, and `unreviewed_hold`.

#### Verification

- Run `sase tool run check` in `sase-bob` until green.

---

### Phase 4: `bob-harvest-and-reactions-attached`

- **slug:** `bob-harvest-and-reactions-attached`
- **size:** `medium`
- **depends_on:** `["bob-claim-engine-and-cli"]`
- **repo:** `sase-bob`

Teach `harvest.py` and `reactions.py` to track attached workers (`worker_agent` /
`worker_run`), upgrade `direct -> plan` mid-turn `/sase_plan` escalations seamlessly,
and complete skill-claimed `#research_swarm` (`linker=true`) runs truthfully.

#### Implementation Details

Open `sase-bob` via `sase repo open sase-bob`.

1. **Worker identity & session-reuse guard (`src/bob_sase/harvest.py`,
   `src/bob_sase/reactions.py`):**
   - Add `_worker_agent_for(request: Request) -> str`: returns
     `request.worker_agent or request.bead_id or ""`.
   - Add
     `_agent_matches_generation(request: Request, agent: NamedAgentRecord | None) -> bool`:
     - When `request.worker_run` is `None` (intake generations where agent name equals
       `bead_id`), return `True`.
     - When `agent` is `None` or `agent.artifacts_dir is None`, return `False`.
     - Return `True` if `agent.artifacts_dir.name == request.worker_run` OR
       `read_agent_meta(agent.artifacts_dir).get("bead_id") == request.bead_id`;
       otherwise `False` (prevents a later unrelated agent reusing a short name like
       `1o3` from spoofing an older generation, while still matching multi-turn sessions
       like `1o3` -> `1o3--2`).
   - Use `_worker_agent_for(request)` in:
     - `harvest.py` `_harvest_one` (replacing `self.agents.lookup(bead_id)` for
       non-research modes), `_map_plan` (replacing
       `self._host().lookup(request.bead_id)`), and `_map_enforced` (replacing
       `self._host().lookup(request.bead_id or "")`), guarding
       `self._host().lookup(...)` when `request.worker_run` is set and
       `_agent_matches_generation(request, lookup.agent)` is `False` (degrade to
       `_write_checking` rather than trusting an unrelated run).
     - `reactions.py` `_worker_live` (replacing bare `request.bead_id` for non-research
       modes and applying the same `worker_run`/`bead_id` check).
2. **Seamless `direct -> plan` escalation (R6) in `harvest._map_enforced`:**
   - Before mapping a settled or active `direct` enforced generation to
     `Failed · ended without a return` (when `bead is not None and not bead.is_closed`),
     check `self.config.modes.plan` and `self._plan_ready()` and inspect
     `self.beads.issue_tree(request.destination.key)` for a child `plan` bead
     (`parent_id == request.bead_id`, canonical `issue_type == "plan"`).
   - If a child `plan` bead exists: call
     `request = self.ledger.upgrade_mode(request.request_id, expect=request.state, to_mode="plan")`
     and immediately delegate to `self._map_plan(request, lookup, bead)` so the Agent
     Card transitions seamlessly to `Epic · k/n` and delegated parent close.
3. **Skill-claimed `#research_swarm` (`linker=true`) completion handoff in
   `harvest._map_research`:**
   - When `request.claim_source == "skill"` and `use_linker` is `True` and
     `publisher is not None and publisher.verdict == "settled"` and
     `bead is not None and not bead.is_closed and bead.return_record is not None and bead.return_record.outcome == "done"`:
     - Inspect
       `[*([] if clan.canonical_report is None else [clan.canonical_report]), *reports]`
       for a verified canonical report owned by `publisher_name` (`_agent_owns_report`,
       `is_explicit_artifact_ref`, `is_canonical_research_label`).
     - If found (`verified`): call
       `bead = self.beads.complete_verified_research(request.destination.key, request.bead_id, canonical_ref=verified.ref, canonical_label=verified.label)`
       and proceed into
       `map_research_note(clan, bead, reports=reports, linker_expected=linker_expected)`
       (which transitions cleanly to `Review` with `report_artifact=verified.ref`).
     - If NOT found (`publisher` settled without registering a canonical explicit
       report): map to `Failed` with `REASON_REPORT_NOT_REGISTERED`
       (`"report not registered"`), never `Review` and never `review_thin`.
4. **Verify `reactions._redo` (`Request changes`) interaction:**
   - Confirm via unit tests that clicking `Request changes` on a claimed generation
     (whose project is not in `dispatch_ok`) still goes through `recheck_destination`
     and holds the autonomous redo generation as `not_dispatchable` rather than
     launching autonomously in an unapproved project.
5. **Unit tests (`tests/test_harvest.py`, `tests/test_reactions.py`):**
   - Test `worker_agent` + `worker_run` tracking across live, multi-turn (`1o3` ->
     `1o3--2`), settled (`Review`), failed (`Failed`), and recycled-short-name
     isolation.
   - Test `direct -> plan` mid-turn `/sase_plan` child-epic escalation (`Epic · k/n` ->
     land agent -> `Review`).
   - Test skill-claimed `.final` -> `.linker` verified report completion -> `Review` AND
     missing `.linker` registration -> `Failed · report not registered`.
   - Test `reactions._worker_live` and `reactions._redo` (`dispatch_ok` refusal on
     autonomous redo).

#### Verification

- Run `sase tool run check` in `sase-bob` until green.

---

### Phase 5: `bob-macro-and-skill-surfaces`

- **slug:** `bob-macro-and-skill-surfaces`
- **size:** `medium`
- **depends_on:** `["bob-harvest-and-reactions-attached"]`
- **repo:** `sase-bob`

Ship the bounded fallback skill from `sase-bob` (`src/bob_sase/skills/<skill_name>.md`)
and, under `upgrade_bob_macro = upgrade`, upgrade `#bob(<locator>)` to call
`sase bob claim` on the writer host with fail-open `origin: bind` fallback off-writer.

#### Implementation Details

Open `sase-bob` via `sase repo open sase-bob`.

1. **Fallback skill (`src/bob_sase/skills/<skill_name>.md`):**
   - Filename and frontmatter `name:` follow the `skill_name` decision (`bob_task_bead`
     default, or `bob_claim`).
   - Frontmatter declares `skill: true` and a crisp standing `description:` (discovered
     automatically via `sase_macros` `load_skills_from_plugins()`): _"Use ONLY when the
     user explicitly assigns this agent one specific anchored Obsidian Bob task to
     deliver and `#bob(...)` was not used; attaches a tracking `bob` bead and Obsidian
     Agent Card via `sase bob claim`."_
   - Body rules:
     - First command: `sase skill use <skill_name> --reason "Attach assigned Bob task"`
       (explicit rule: never include private vault text in `--reason`).
     - Strict R2 applicability gate: invoke ONLY for root agents whose user prompt names
       one specific anchored Bob task (`^block-id`, `[[note#^id]]`, `note:id`, or
       `"the ^id task in the <path> file"`) AND assigns that task as this run's
       deliverable (implement, plan, or deliver a requested research report for it).
       Explicitly forbid claiming on background references, examples, dependency links,
       vault searches, meta-prompts asking whether/how to build a task without
       delivering it, native subagent helpers, or non-lead `#research_swarm` segments.
     - Explicit R3 prohibitions: NEVER call `sase bead create -T "task(bob)"`,
       `bob agents bind`, `bob agents update`, or edit `~/bob` Markdown files.
     - Claim command: `sase bob claim "<locator>" --mode auto --if-writer -f json`.
       Handle structured `attached`, `already_attached`, `skipped` (`not_writer` /
       `research_swarm_non_lead` -> continue normally without creating a bead),
       `conflict`, and `refused` cleanly.
     - Mode-specific delivery contract using the returned `<bead_id>`:
       - Direct (code changes):
         `sase bead return <bead_id> -o done -s "<summary>" -v "<verify>" -e <evidence>` +
         `/sase_final` with `bead_action: "close"`.
       - Direct (no-code turn): `sase bead return <bead_id> ...` +
         `sase bead close <bead_id> --note "<summary>"`.
       - Plan escalation (`/sase_plan`): propose plan normally (child epic/tale links to
         `<bead_id>` automatically via `agent_meta.json["bead_id"]`); keep `<bead_id>`
         open (`bead_action: "keep"`).
       - Research swarm `.final`: with `.linker` enabled, record
         `sase bead return <bead_id> -o done -s "<summary>" -v "<verify>" -e <final_explicit_ref> -e <final_label>`
         and keep `<bead_id>` open (`bead_action: "keep"`); with `linker=false`,
         register canonical `<name>.md`, record
         `sase bead return <bead_id> ... -e <file:explicit:<id>> -e research:<YYYYMM>/<name>/<name>.md`,
         and close `<bead_id>`.
   - Ensure `pyproject.toml` wheel/sdist includes `src/bob_sase/skills/*.md` (already
     covered by `packages = ["src/bob_sase"]`, verify in test).
   - Add a contract test verifying `sase.macro.loader.load_skills_from_plugins()`
     discovers `<skill_name>` cleanly with zero placement load issues and
     `sase skill init --dry-run` plans its target without mutating chezmoi.

2. **Upgrade `#bob(<locator>)` macro (conditional on `upgrade_bob_macro`):**

> [!decision] upgrade_bob_macro = upgrade
>
> - Update `src/bob_sase/macros/bob.yml`: add optional `mode` input (`type: line`,
>   `default: "auto"`), pass `mode={{ mode | tojson }}` to `bind_step(...)`, add
>   `origin` (`default: "bind"`) and `bead_id` (`default: ""`) outputs on `bind`, and
>   gate `record` and `failure` post-steps with
>   `if: "{{ bind.bound and bind.origin != 'dispatch' }}"` so post-steps never race
>   `harvest`.
> - Update `src/bob_sase/fanout.py`: add `LINKER_SUFFIX = "linker"`, `linker_of(clan)`,
>   and a role classifier (`"lead"` | `"linker"` | `"member"` | `"single"`).
> - Update `src/bob_sase/macro_steps.py`: when `config.enforcement.enabled` is true,
>   route `_bind` through
>   `claim_for_running_agent(locator, source="macro", mode=mode, ...)`. For research
>   swarms, let the first segment claim idempotently with `mode="research"` and
>   `lead_agent = f"{clan}.final"` so the Obsidian chip flips to `● Running` immediately
>   while researchers run; stamp `bind_turn_bead` and render delivery instructions for
>   `.final` and `.linker`, and render quoted snapshot only for
>   `.cdx`/`.grk`/`.gem`/`.plan`. On `not_writer`, degrade fail-open to Epic 1's
>   `origin: bind` with a journal warning; on other refusals/conflicts, log to journal
>   and fall back to an unbound quoted-task prompt without blocking launch or
>   overwriting foreign links. Make `record_step` and `failure_step` defensive no-ops
>   when `origin == "dispatch"`.
> - Update `src/bob_sase/prompt.py`: render enforced `<bead_id>` delivery instructions
>   for direct, plan, research `.final`, and research `.linker` while keeping all vault
>   text inside the quoted `text` fence.

> [!decision] upgrade_bob_macro = skill_only Leave `src/bob_sase/macros/bob.yml`,
> `src/bob_sase/macro_steps.py`, `src/bob_sase/fanout.py`, and `src/bob_sase/prompt.py`
> unchanged on Epic 1's `origin: bind` behavior.

3. **Tests:**
   - Update/add unit and contract tests in `tests/test_entry_points.py` (plugin skill
     discovery + `sase skill init --dry-run`), and under `upgrade_bob_macro = upgrade`,
     in `tests/test_macro_steps.py`, `tests/test_macro_workflow.py`,
     `tests/test_launch_and_fanout.py`, and `tests/test_prompt_and_journal.py`
     (writer-host dispatch claim, off-writer `origin: bind` fallback, research swarm
     early `.cdx` claim + `.final`/`.linker` prompt parts, `origin == "dispatch"`
     post-step no-op).

#### Verification

- Run `sase tool run check` in `sase-bob` until green.

---

### Phase 6: `bob-claim-e2e-verification`

- **slug:** `bob-claim-e2e-verification`
- **size:** `medium`
- **depends_on:** `["bob-macro-and-skill-surfaces"]`
- **repo:** `sase-bob`

Add comprehensive end-to-end and safety verification tests in `sase-bob/tests/e2e/`
proving zero-mutation refusals, zero double-launch / crash idempotency, and
mode-complete truthful `Review` across direct, `/sase_plan` escalation, and
`#research_swarm` (`linker=true`).

#### Implementation Details

Open `sase-bob` via `sase repo open sase-bob`.

1. **Add E2E harness & test module (`tests/e2e/real_sase_claim.py` and
   `tests/e2e/test_real_sase_claim.py`):** Follow the exact structure of
   `tests/e2e/real_sase_plans.py` + `tests/e2e/test_real_sase_plans.py` and
   `tests/e2e/real_sase_research.py` + `tests/e2e/test_real_sase_research.py` (using
   real `sase` bead store, real `host_completion`, real `sase-bob` ledger/tick/harvest,
   and real debug `bob` binary under `BOB_E2E_BIN`, plus fast non-`e2e` fake-`bob`
   integration coverage in `tests/test_claim_integration.py` so `just check` exercises
   the entire end-to-end state machine on every CI run even without `BOB_E2E_BIN`!):
   - **Zero mutation on every refusal:**
     - Unknown/ambiguous locator, closed task, `dep`-blocked task, `prj_line`,
       cross-project mismatch (`route.project.key != facts.project_key`), private vault
       source targeting unapproved public 🌐 store (sentinel leak check across bead
       store, diagnostics, and journal), existing foreign `agent_links`, already-bound
       agent (`SASE_BEAD_ID` / `agent_meta.json`), detectable native helper, non-lead
       swarm researcher (`skill`), and `not_writer` host.
   - **Zero double-launch & idempotent replay:**
     - Race `sase bob claim` against `run_tick` (`bob_dispatch`), including simulated
       crashes after `RESERVED`, `DRAFTED`, and `CLAIMED` before `LAUNCHED`, asserting:
       1 generation, 0 `daily_cap` debit, 0 launch gates/grants staged, 1 `in_progress`
       `bob` bead (`assignee == worker_agent`), 1 `origin: dispatch` Agent Note, and 0
       duplicate workers.
     - Replay `sase bob claim` from the same live worker -> `already_attached`,
       byte-identical vault and single generation.
   - **Mode-complete truthful `Review`:**
     - Direct claim -> `sase bead return` -> `/sase_final` `bead_action: "close"`
       (verifying `_declaration_context.py` reads `agent_meta.json["bead_id"]` without
       `SASE_BEAD_ID`) -> `harvest` -> `Review` with `origin: dispatch` Agent Card
       (`Accept`, `Request changes`, `Drop` eligible and Agents Dash visible); missing
       return or finalizer failure -> `Failed`.
     - Direct claim escalating mid-turn to `/sase_plan` child epic (and tale coder
       follow-up inheriting `bead_id` from `agent_meta.json`) -> seamless `harvest`
       upgrade from `direct` to `_map_plan` (`Epic · k/n`) -> land-agent return +
       delegated parent close -> `Review`.
     - `#research_swarm` (`linker=true`) via `.final` fallback skill -> `.final` records
       return + keeps bead open -> `<clan>.linker` settles with canonical
       `research:<YYYYMM>/<name>/<name>.md` -> `harvest` completes verified research
       return & closes bead -> `Review` with `report_artifact`; missing `.linker`
       registration -> `Failed · report not registered`.

> [!decision] upgrade_bob_macro = upgrade Also exercise `#research_swarm`
> (`linker=true`) via `#bob(<locator>)`: `.cdx` triggers early claim (`● Running`
> immediately), `.final` keeps bead open, `.linker` receives `<bead_id>` delivery
> instructions and registers canonical `research:<YYYYMM>/<name>/<name>.md` + closes
> `<bead_id>` -> `Review`; and verify off-writer `#bob(<locator>)` degrades fail-open to
> `origin: bind` and settles via its own post-step.

> [!decision] upgrade_bob_macro = skill_only Verify `#bob(<locator>)` continues using
> `origin: bind` unchanged alongside the fallback skill. 2. **Full verification:**

- Run `just check` in `sase` and `sase tool run check` in `sase-bob`.
- If a debug `bob` binary is already available (`BOB_E2E_BIN`), also run
  `just e2e tests/e2e/test_real_sase_claim.py` in `sase-bob` (note `just e2e` requires a
  debug build of `bob-cli` and skips cleanly in default `just check`).

#### Verification

- Run `sase tool run check` in `sase-bob` (and
  `just e2e tests/e2e/test_real_sase_claim.py` when `BOB_E2E_BIN` is present) and
  `just check` in `sase` until all checks pass.

---

## Rollout and Follow-Ups (Post-Landing)

1. **Human-gated install and skill deployment (`decisions:global-install-is-human-only`,
   `generated_skills.md`):**
   - After this epic lands on `sase` and `sase-bob` AND `sase-1yx.9` (Rollout-4) settles
     on `athena`, reinstall updated `sase` and `sase-bob` through an install gate,
     preview with `sase skill init --diff`, and deploy `/<skill_name>` via
     `sase skill init --force` (and `chezmoi apply` if skipped) from the clean, landed
     revision.
2. **Phase 2 Follow-Up Epic — Cross-Host Gateway Claim & Completion RPC (tracked via
   `/sase_new_task` at epic landing):**
   - Extend the Tailscale `service.procs.gateway` on `athena` / `apollo` / `kellys_mbp`
     with an authenticated `bob/claim` writer RPC to `athena` plus remote
     `host_completion` observation keyed by `(origin_host, worker_agent, run_key)` so
     `athena` remains the sole Bob vault writer while `apollo` and `kellys_mbp` runs
     achieve full `origin: dispatch` parity (aligned with `sase.md#^better-bob`).
3. **Optional Obsidian Copy Shortcut (`chezmoi_copy_template` decision):**

> [!decision] chezmoi_copy_template = file_followup At epic landing, file a small
> follow-up task bead via `/sase_new_task` to add a `key: b`
> (`#bob({note_name}:{block_id})`) copy template in `bob/config.yml` alongside `key: t`.

> [!decision] chezmoi_copy_template = skip No dotfiles follow-up bead required; `key: b`
> remains an optional manual tweak in `bob/config.yml`.
