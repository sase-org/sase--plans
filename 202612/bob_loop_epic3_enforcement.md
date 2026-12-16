---
tier: epic
title:
  "Bob loop epic 3 · enforcement: approved launch, the return contract, honest Review,
  Agent Card actions"
goal:
  "#agent launches with no per-launch gate under caps Bryan controls, a close without a
  return is refused while the worker is alive, Review appears only after host
  completion, and the Agent Card can accept, request changes and drop; everything lands
  inert until rollout-3"
phases:
  - id: launch-blockers
    title: sase-core + sase · refuse blocked task beads on every launch surface
    depends_on: []
    size: medium
    description:
      "launch-blockers: expose the core active-blocker computation through sase_core_rs
      and refuse a task bead with an open dependency in sase bead work, the launch
      submitter, the TUI and TaskTriage, with one teaching message."
  - id: core-admission
    title:
      sase-core · approved-launch grants, the host-local journal, and the admission
      evaluator
    depends_on: []
    size: medium
    description:
      "core-admission: add the approved-launch domain in sase-core: grant and
      source-report wires, a host-local sqlite journal with idempotent (project,
      request) reservations, and a pure admission evaluator with typed hold reasons,
      plus PyO3 bindings."
  - id: core-return
    title: sase-core · the bead return record and close.require_evidence
    depends_on: []
    size: medium
    description:
      "core-return: add the bead return record, the task-type close.require_evidence
      policy stamped on the bead at create, done-close refusal without a return on every
      close path including the cascade, and return facts in the finalizer bead decision."
  - id: host-completion
    title: sase-core + sase · one host-completion verdict plugins can read
    depends_on: []
    size: medium
    description:
      "host-completion: compute one verdict per named agent session in sase-core
      (running, needs you, settled, finalizer failed, failed, unknown) from host
      records, following staged-handoff successors, and expose it as a stable sase
      Python API."
  - id: bob-verbs
    title:
      bob-cli · human-only accept, drop and redo verbs, redo claims, sparse size and
      visibility keys
    depends_on: []
    size: medium
    description:
      "bob-verbs: add bob agents accept (settles the task through the task-complete
      engine), drop and redo, all refused under an agent signature and idempotent on
      exact retry, plus an additive redo claim and sparse size and visibility keys."
  - id: sase-admission
    title:
      sase · approved_launch beta flag, admission on the TaskTriage tick, grant and
      source-report API, CLI
    depends_on:
      - core-admission
      - launch-blockers
    size: medium
    description:
      "sase-admission: create the approved_launch beta flag, run admission on the
      TaskTriage tick, add the agent-refusing grant and source-report Python API and the
      sase bead approved-launch CLI, document it, and move the core pin."
  - id: sase-return
    title:
      sase · sase bead return and pre-acceptance return validation on every close path
    depends_on:
      - core-return
    size: large
    description:
      "sase-return: add sase bead return, validate the return before sase final submit
      and prepare accept a close, and prove the commit, no-code, staged-handoff,
      delegated-land and recovery paths refuse a done-close without a return."
  - id: card-actions
    title:
      bob-plugins · Agent Card Accept & close, Request changes and Drop behind an off
      switch
    depends_on:
      - bob-verbs
    size: medium
    description:
      "card-actions: add keyboard-first Accept & close, Request changes (feedback modal
      showing the destination and its visibility) and Drop to the Agent Card through the
      new bob verbs, with coalesced double presses, behind an off-by-default switch."
  - id: bridge-returns
    title:
      sase-bob · the return contract and Review only after host completion, behind
      enforcement.enabled
    depends_on:
      - sase-return
      - host-completion
    size: medium
    description:
      "bridge-returns: behind a default-off bob_sase.enforcement.enabled key, declare
      close.require_evidence on the bob type, tell workers to run sase bead return, and
      map notes from the host-completion verdict and the bead return."
  - id: bridge-authority
    title:
      sase-bob · approved-launch authority, source reports, and the one-time handoff
      command and runbook
    depends_on:
      - sase-admission
      - bridge-returns
    size: large
    description:
      "bridge-authority: add a ledger-held launch authority (gate by default), grant
      instead of gating under approved, report intake and backlog to core each tick, and
      ship sase bob dispatch handoff with a runbook and replay tests."
  - id: bridge-actions
    title: sase-bob · react to accept, drop and redo, and mint derives-from generations
    depends_on:
      - bob-verbs
      - bridge-authority
    size: medium
    description:
      "bridge-actions: settle the ledger from accepted and dropped notes, mint
      generation N+1 from a redo request with the feedback as inert data and a
      derives-from link, and write the size and visibility keys."
  - id: prove
    title: sase-bob e2e · exit proofs across repos with real bob and real sase
    depends_on:
      - bridge-actions
      - card-actions
    size: large
    description:
      "prove: prove no close without a return, no false Review on finalizer failure, one
      launch authority under replay, and redo history on fixture vaults with a real bob
      and source sase, and extend the privacy sentinels."
proposed_by: bbugyi200.athena.sase-1yx.6
proposed_with: claude/opus
parent_bead: sase-1yx.6
create_time: 2026-12-16 10:48:32
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_loop_epic3_enforcement.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_loop_epic3_enforcement.md)
- **PARENT:**
  [202612/bob_loop_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

# Bob loop epic 3 · enforcement

This is the child epic of umbrella phase `sase-1yx.6`
(`plan:202612/bob_loop_umbrella.md`, phase `enforcement`). Its land agent closes it,
which closes `sase-1yx.6` through the phase cascade. Rollout-3 (`sase-1yx.7`) is the
only place any of this goes live.

## What Bryan gets (after rollout-3, not before)

1. **No launch gate.** `#agent` on an open task in a dispatchable project launches by
   itself, under caps he controls: 12 per New York day, 5 per tick, and a hold at 8
   unreviewed returns. An open dependency, a paused bridge or a tripped incident holds
   the launch with a reason.
2. **No close without a return.** A worker that tries to close its `bob` bead without an
   outcome, a summary, a `Check it` line, and evidence (or a stated reason it has none)
   gets a teaching error while it is still alive.
3. **Honest Review.** Review appears only after the host has finished: finalizers
   succeeded, no gate pending, and a return is on the bead. A finalizer failure shows
   Failed, never Review.
4. **A card that acts.** On the Agent Card, `↵` accepts and closes the task, `r` asks
   for changes and starts the next generation, and `d` drops it. Double presses do
   nothing extra.

## Where things stand (verified 2026-12-16, about 10:30 EST)

Re-verify these before building on them (umbrella rule 5).

- **Epic 2 landed inert, and is not live yet.**
  - `sase-1yx.4` closed at 10:10 EST. Its land note #40 is the epic 2
    `ROLLOUT MANIFEST`.
  - Rollout-2 (`sase-1yx.5`) is in progress, so epic 2 has **zero** live dispatches.
    Rule 8 applies: build invariants and contracts first, and defer usage-tuned UX
    (listed at the end).
  - Rollout-2's manifest installs **sase from source master** and **sase-bob main at or
    after** its landing. Anything this epic lands before rollout-2 runs can be installed
    by it. That is why every behavior below sits behind a default-off switch.
- **Rails landed and is installed on athena.** sase `0.19.0+600.gb55fc94ea`,
  sase-core-rs `0.46.7`. Agent-opened sase checkouts now build a fresh `sase_core_rs`
  (dev-6). Killing an agent row no longer kills its gate turn, and a failed gate takes
  its failed branch (dev-f).
- **Heads at planning time:** sase-core `6f5a6e26` (v0.46.7), sase `c7df77c420` (pin
  `b2b07fc4`), sase-bob `23fc15d`, bob-cli `9bcf38c9`, bob-plugins `aa9b0421`.

### sase and sase-core facts this epic builds on

- **TaskTriage** is Python only: job `bead_task_triage`
  (`src/sase/scripts/sase_chop_bead_task_triage.py`), `checks` routine, every 300 s,
  under `file_lock(bead_task_triage.lock)` (`_bead_task_triage_reconcile.py`). It raises
  `task_triage` gates for `ready`/`snoozed` tasks and never launches by itself.
  `task_triage` is a privileged gate kind, so autonomy can never skip it.
- **Launch surfaces never check dependencies.**
  - `sase bead work <task>` (`bead/cli_work_task.py`) only checks type and status.
  - `submit_task_launch_task` / `submit_task_launch_for_project`
    (`bead/task_launch.py:85-135`) check nothing but an active proc for the bead.
  - The TUI task launch (`ace/tui/actions/_artifacts_beads_launch.py`) checks status
    only.
  - TaskTriage raises gates for blocked tasks (`_bead_task_triage_state.py:159-195`).
  - Only epic work (`bead/work.rs`) checks blockers.
  - sase-core already has `active_blocker_ids(issues, issue_id)`
    (`crates/sase_core/src/bead/read.rs:268-290`), but it is not exposed through PyO3.
- **There is no task-bead admission, grant, reservation or kill switch.**
  - "Admission" already names the agent launch-admission journal
    (`agent_launch/admission.rs`) and named-tool admission.
  - "Approved launch" already names the LaunchApproval flow
    (`dispatch_approved_launch_request`).
  - New names must not collide: this epic uses `approved_launch` in code and
    `sase bead approved-launch` on the CLI.
  - `rusqlite` is already a sase-core dependency.
- **Bead model.**
  - `IssueWire` (`crates/sase_core/src/bead/wire.rs`) has `external_ref`, `task_type`,
    `task_type_fields`, `size`, and `links`. `derives-from` is a built-in relation (its
    recommended kinds are guidance only).
  - Resolutions are `done | canceled | superseded`.
  - There is no return, outcome or evidence field.
- **Task types.**
  - `TaskTypeSpecWire` (`crates/sase_core/src/task_type/spec.rs:36-89`) has field roles
    `data` and `template` only.
  - It has **no `close` section and no `deny_unknown_fields`**, so an unknown key is
    silently dropped from validation and from the digest.
  - Field values are fixed at create.
- **Declaration and close.**
  - `sase final submit` → `finalizers/declaration.py:236 submit_final_manifest`. A
    rejection prints to stderr while the agent is alive.
  - The bead decision is validated in
    `declaration_manifest_commit.py:399 _validate_commit_decision` → Rust
    `validate_finalizer_bead_decision` (`bead_action/policy.rs:204`, `decide_close` at
    `:111`).
  - `sase final prepare` (staged and monitor completion) does **not** run that
    validation. The real submit happens later, in
    `monitor/host_completion_state.py:111`, after the agent is gone.
  - A clean-tree turn has no commit payload, so it has no host close at all.
  - **Task workers close their own bead.** The `bd/work_task` macro tells them to run
    `sase bead close <id> --note …` (`default_config.yml`). That CLI path goes
    `bead/cli_crud_lifecycle.py:200` → binding `bead_close` →
    `close_remove.rs run_close`.
  - Other close paths:
    - the host commit finalizer (`workflows/commit/bead_hooks.py:125`)
    - checkpoint recovery (`commit_checkpoint_recovery.py`)
    - the delegated-parent cascade (`close_one_and_delegated_parent`,
      `close_remove.rs:580`)
    - human and gate closes, which call `project.close` directly
- **Host completion records.**
  - `done.json` has `outcome` but no finalizer facts.
  - `agent_meta.json["finalizer_status"]` and `finalizer_result.json` carry them.
  - The canonical "settled cleanly" check is Python:
    `axe/run_agent_exec_staged_settlement.py:92 finalizer_settlement_refusal`.
  - A pending gate shows as `.sase_gate_pending`, `done.outcome == "gated"`, or
    agent_meta `gate_id`.
  - Plugins have **no stable read API**. `find_named_agent(include_dead=True)` returns
    only `{name, artifacts_dir, is_done, outcome}`.
- **Feature flags.**
  - `sase flag new <key>` creates a `flag` task bead and prints a registry entry to
    paste.
  - Kinds are `beta` (default off) and `sunset`. Python reads a flag with
    `current_flags().enabled(FeatureFlag.<key>)`.
  - The umbrella asks for this beta flag explicitly. It is therefore **not** epic
    scaffolding: it outlives this epic, rollout-3 flips it on, and FlagTriage removes it
    later.
- **Only sidecar clones auto-pull.** The primary sase and sase-bob checkouts move only
  on an install, so landing changes nothing live until a gate installs it.

### sase-bob facts (`sase repo open sase-bob`)

- **The tick.** `dispatch_tick.py` → `tick.py:193-203` runs INTAKE, DRAFT and CLAIM
  (intake on only), then GATES and HARVEST on every tick.
- **The ledger.** sqlite at `$SASE_HOME/bob_sase/dispatch.sqlite`, with append-only
  migrations tracked in `user_version` (v2 today). Every move is a compare-and-set.
  - States: reserved, drafted, claimed, gated, launching, launched, held, revoked.
  - Terminal states: review, review_thin, declined, failed, dropped.
- **The launch gate** (`launch_gate.py`) builds one custom gate per request (`gate_spec`
  238-287). Its Launch command re-checks drift (`recheck` 600-629), then calls
  `submit_task_launch_for_project(..., origin="api")`.
  - Pending gates are rows with `state=gated` and `gate_state='pending'`.
  - Approved but unsubmitted rows are `launching` with `launch_submitted_at IS NULL`.
- **The `bob` task type** (`task_types.py:40-96`):
  - `agent_creatable: false`, `default_size: medium`, `triage.min_plus_ones: 0`
  - required `data` fields: `request_digest`, `mode` (`direct`), `generation`
  - no return field
- **The return block.** The worker learns about it only from the bead description
  (`prompt.py:95-112`): a fenced `bob-return` YAML block with `outcome`, `summary` ≤160,
  `verify` ≤240, and `evidence` or `no_evidence`.
  - Harvest parses it from the transcript (`returns.py`, `run_end.py`). A missing block
    maps to `review_thin`.
  - Harvest **discards** summary, verify and evidence for dispatch notes
    (`harvest.py:285-301`).
- **Best-effort Review.** `_settle_end` (`harvest.py:275-302`) decides Review from
  `done.json` alone. It checks neither finalizer success nor a pending gate, and its
  "waiting" check looks only at `waiting.json` and `pending_question.json`.
- **Caps.**
  - `daily_cap` is durable (New York day, `budget` table).
  - `tick_launch_cap` is an in-memory count per tick.
  - `unreviewed_hold` recounts review and review_thin notes from `bob agents list`.
- **Kill switch:** `dispatch.enabled` plus the ledger `trips` table, through
  `sase bob dispatch pause|resume`.
- **The e2e suite** (`tests/e2e/`) pairs a real debug bob (`BOB_E2E_BIN`) with fake SASE
  adapters.

### bob-cli and bob-plugins facts (`sase repo open bob-cli`, `sase repo open gh:bobs-org/bob-plugins`)

- **Verbs and schema.**
  - `bob agents` verbs: `list`, `show`, `update`, `bind` (with claim mode), `refuse`,
    `anchor`, `requests` (`src/native/agents/`).
  - Note v1 states already include `accepted` ("never written yet") and `dropped`
    (dispatch-only today). Terminal states are review, review_thin, declined, failed,
    unknown, accepted, dropped.
- **Settling.**
  - **No `bob` verb settles a task.** The only CLI completion is
    `bob capture '!note:block-id'` through the `task_complete` engine, and it has no
    human-versus-agent check.
  - `agent_present()` (`src/native/agent_signature.rs:86-94`) is the agent-signature
    predicate. `refuse_added_for_agent` uses it only for `#agent` family adds.
- **Writer pin.** `agents.writer` (`require_dispatch_writer`, `store.rs:56-66`) pins
  dispatch-origin writes only. Manual verbs work on every host.
- **The Agent Card** is view-only.
  - Files: `plugins/bob-ledger-tools/src/142n-agent-card-model.js` and
    `271l-plugin-agent-card.js`.
  - `AGENT_CARD_ACTIONS` holds only `open-note` (`o`) and `close` (`esc`).
  - Plugins call bob through `bobSpawnJson` (`236-plugin-stats-data.js:519-720`). The
    bank-ack in-flight flag (`241k-plugin-bank-actions.js:741-776`) is the double-press
    pattern to copy.
  - bob-plugins changes go live at **any** `bob plugins sync`, including one another
    agent runs.

## Architecture

```mermaid
flowchart LR
  subgraph CORE["sase-core"]
    blk["launch-blockers"]
    adm["core-admission"]
    ret["core-return"]
    hc["host-completion"]
  end
  subgraph SASE["sase"]
    sadm["sase-admission"]
    sret["sase-return"]
  end
  subgraph BOB["bob-cli / bob-plugins"]
    verbs["bob-verbs"]
    card["card-actions"]
  end
  subgraph BRIDGE["sase-bob"]
    bret["bridge-returns"]
    bauth["bridge-authority"]
    bact["bridge-actions"]
    prove["prove"]
  end
  adm --> sadm
  blk --> sadm
  ret --> sret
  sret --> bret
  hc --> bret
  sadm --> bauth
  bret --> bauth
  verbs --> card
  verbs --> bact
  bauth --> bact
  bact --> prove
  card --> prove
```

_The phase graph. The three sase-bob phases are serialized so their ledger migrations
(v3, v4, …) never collide._

### 1. Approved launch (sase-core domain, sase adapter)

- **Grant.** A grant is a per-bead record with provenance:
  - `by`: the trusted bridge identity (for example `bridge:bob_sase`) or a human login
  - `via`: the source tag (for example `bob-tag`)
  - `request_id`, `generation`, `granted_at`

  The **host-local journal is the only authority.** Grants are not a bead field. Nothing
  in the git-synced bead store, no task type, no note, and no model-authored text can
  grant a launch, so a forged bead field launches nothing.

- **Setters.** Only two setters exist:
  - the Python API used by the bridge (an axe job, not an agent)
  - the human CLI

  Both refuse inside an agent run and fail closed when identity cannot be read (the
  `goals/cli.py` `_in_agent_run` pattern).

- **Source report.** Each source's bridge reports
  `{via, intake: on|off|tripped, unreviewed: N, observed_at}` every tick. A missing or
  stale report holds that source's grants. Unknown never admits.

- **Admission** runs on the TaskTriage tick, after the gate reconcile, only when the
  beta flag `approved_launch` is on. It evaluates granted beads in grant order. The
  first failing predicate wins:

  | #   | Predicate                                                                    | Hold reason (≤ 6 words)                        |
  | --- | ---------------------------------------------------------------------------- | ---------------------------------------------- |
  | 1   | admission not paused (`sase bead approved-launch pause`)                     | `paused`                                       |
  | 2   | bead still `open` (closed or in progress retires the grant)                  | (retired, no hold)                             |
  | 3   | no active blocker (`active_blocker_ids` empty)                               | `waiting on <bead>`                            |
  | 4   | source report present and younger than `report_max_age` (default 10 m)       | `source unknown`                               |
  | 5   | source `intake == on`                                                        | `source paused` / `tripped`                    |
  | 6   | source `unreviewed < unreviewed_hold` (default 8)                            | `review backlog`                               |
  | 7   | today's admitted count `< daily_cap` (default 12, New York day)              | `daily cap`                                    |
  | 8   | this pass's admitted count `< tick_cap` (default 5)                          | (deferred, no hold)                            |
  | 9   | no reservation for `(project, request_id)` yet; no live agent named the bead | `launch unproven` if a reservation lacks proof |

- **Admit.** Admitting is a fixed sequence:
  1. Reserve `(project, request_id)` in the journal, idempotently.
  2. Submit through `submit_task_launch_task`.
  3. Record the proc ID and an acknowledgement.

  A submission whose acknowledgement is unknown **stays reserved** and is never
  resubmitted. A later pass marks it launched once proven (a live agent named the bead,
  the bead `in_progress`, or a `done.json`). A human can also resolve it with
  `sase bead approved-launch resolve`.

- **Config** (`bead.approved_launch` in `src/sase/default_config.yml`): `daily_cap: 12`,
  `tick_cap: 5`, `unreviewed_hold: 8`, `report_max_age: 10m`.
  - The bridge's own `bob_sase.dispatch.*` caps still limit intake. Core caps limit
    launches.
- **Latency.** Admission runs on the TaskTriage tick (300 s), so a claimed request
  launches within about 5 minutes of its claim. The docs say so.
- **One host by construction.** TaskTriage also runs on apollo, but the journal is
  host-local and only athena's bridge grants. Admission elsewhere finds no grants and
  does nothing.

### 2. The return contract (sase-core domain, sase adapter)

- **Return record** (`BeadReturnWire`, schema_version 1, stored on the bead):
  - `outcome`: `done | partial | declined`
  - `summary`: ≤ 160 characters
  - `verify`: ≤ 240 characters
  - exactly one of `evidence` (1 to 12 refs: commit SHAs, SASE refs, `https://` URLs; no
    whitespace; each ≤ 200 characters) or `no_evidence` (a reason, ≤ 160 characters)
  - stamps: `recorded_by`, `recorded_at`, `run` (when recorded inside a run)

  It can be replaced while the bead is open and is immutable once the bead closes. This
  is the umbrella's "`return` field role". It is a fixed core record rather than a
  task-type field role, because:
  - task-type field values are frozen at create and have no list type
  - one fixed shape lets the harvester, the card and the TUI read every return the same
    way

- **The policy.** Task-type spec key `close: {require_evidence: bool}` (default
  `false`).
  - At create, the bead is stamped `close_requires_return: true` when its type requires
    evidence. The fact lives on the bead, so **every** close path enforces it without
    the plugin registry, and beads drafted before a policy change keep their old rule.
  - `TaskTypeSpecWire` gets an explicit `close` field. Unknown-key handling stays as it
    is.
- **Enforcement.**
  - A `done` close of a bead with `close_requires_return` and no return is refused in
    the core close mutation. The teaching message names the exact
    `sase bead return <id> …` command.
  - `canceled` and `superseded` closes are exempt: Drop, revoke and force sweeps still
    work.
  - The delegated-parent cascade never done-closes such a bead. It leaves the bead open
    and notes why.
- **Pre-acceptance.** `decide_close` gets `return_required` and `return_present` facts.
  - `sase final submit` refuses a `bead_action: close` for a bead that needs a return
    and lacks one.
  - `sase final prepare` runs the same check, so a staged turn hears the error while
    alive.
- **No fallback.** A missing return never becomes `review_thin`. `review_thin` means a
  return with `no_evidence`.

### 3. Host completion verdict (sase-core domain, sase API)

- **Signature.** `host_completion_verdict(records) -> HostCompletionWire` maps an agent
  session's artifact records to exactly one verdict:
  - `running`
  - `needs_you` (a real pending sase gate or question)
  - `settled` (the done outcome is completed, the finalizer result is success or
    deferred, the summary phase is settled, every instance succeeded, and no gate is
    pending)
  - `finalizer_failed`
  - `failed` (the done outcome is failed, killed, timeout or lost)
  - `unknown`

  It also carries the facts: `outcome`, `finalizer_status`, `commits`, `artifacts`,
  `host`, `model`, `launched_at`, `ended_at`, and `latest_turn`.

- **Port, don't duplicate.** It ports `finalizer_settlement_refusal`'s rule into core.
  The Python caller then uses the core rule; there is no second copy.
- **Latest turn.** It follows staged-handoff successors (monitor, gate and handoff turns
  in the same agent session), so a monitor turn's success, not the first turn's
  `monitored` outcome, decides.
- **Python API.** `sase.agent.host_completion.lookup(name) -> HostCompletion | None` is
  documented as the stable plugin read API. It degrades to `unknown`, never to an
  optimistic verdict.

### 4. Card actions and redo (bob-cli verbs, bob-plugins card, sase-bob reactions)

All three verbs refuse under an agent signature (`agent_present()`, exit 2
`agent_refused`), work on every host (manual-origin, not writer-pinned), check the
expected state, and return the prior result with `changed:false` on an exact retry.

- **Accept & close.**
  - `bob agents accept -a <stem>` is allowed from `review` or `review_thin`.
  - In one vault transaction it settles the task `[x]` through the `task_complete`
    engine (this is Bryan's `[x]`) and moves the note to `accepted`.
  - The bead is already closed by the worker.
  - The bridge moves its ledger row to a new terminal `accepted` state, so it stops
    counting as unreviewed.
- **Drop.**
  - `bob agents drop -a <stem>` is allowed from every state except `running` and
    `accepted`. It moves the note to `dropped` and never touches the task checkbox.
  - The bridge closes a still-open bead `canceled`, cancels any pending launch gate,
    revokes any grant, and moves the ledger to `dropped`.
  - A running worker is never killed (the card does not offer Drop while Running).
- **Request changes.**
  - `bob agents redo -a <stem> --feedback-file <path|->` is allowed from `review`,
    `review_thin`, `failed` or `declined`.
  - It records a change request (a UUID plus the feedback as inert text, ≤ 2000
    characters) in the note's managed region, and reports it as an additive
    `change_request` field in `show` and `list` JSON.
  - The bridge then:
    1. reserves generation N+1 (`supersedes`, budget debit, exposure re-check)
    2. drafts a new `bob` bead with the snapshot plus the feedback, fenced as data
       labelled "Requested changes", and a `derives-from` link to generation N's bead
    3. claims with the new additive `bind --supersedes <prior stem>`, which swaps the
       task's one agent link to the new note, writes one Work Log line, and gives the
       prior note a `next:` pointer
    4. launches under the current authority

    The prior note keeps all its history.

- **Visibility before feedback.**
  - Sparse dispatch keys `size` and `visibility` (`private|public`) are written by the
    bridge at claim and backfilled by harvest.
  - The card's context strip renders `<project> 🔒 · medium`.
  - The Request-changes modal shows `→ <project> 🔒/🌐` before anything is sent, because
    the feedback becomes bead text in that project.
  - Without a `visibility` key, the modal shows "Checking visibility" and does not send.

### 5. The authority handoff (sase-bob code plus a runbook; rollout-3 executes it)

- **Where the authority lives.** In the bridge ledger's `meta` table
  (`launch_authority = gate | approved`, default `gate`). It changes only under the
  ledger lock, so no tick can race the switch.
  - **gate:** epic 2 behavior, byte for byte.
  - **approved:**
    - claim → grant, so the note shows Queued
    - no launch gate is ever staged
    - a launch-gate command answers
      `{"status":"refused","detail":"launch authority moved to approved launch; nothing changed"}`
    - each tick reports the source to core
    - harvest proves launches from the core journal
    - a hold past `held_revoke_hours` revokes the grant and hands the bead to ordinary
      triage
- **`sase bob dispatch handoff [--check | --apply | --revert]`.** It exits 0 on every
  path and prints one JSON summary (the umbrella's gate command contract).
  - `--apply` refuses with `busy` unless every one of these holds:
    - zero pending launch gates
    - zero approved-but-unsubmitted `launching` rows
    - the `approved_launch` flag is on
    - core admission is reachable and not paused
  - Then it flips the authority once.
  - `--revert` revokes every outstanding grant first, then returns to `gate`.
- **Two unattended launchers never coexist:**
  - under `gate`, no grants exist, so core admits nothing
  - under `approved`, the gate path refuses
  - the core reservation keyed by `(project, request_id)` makes a replayed launch a
    no-op
- **Compatibility.**
  - Generations launched under `gate` keep harvesting unchanged.
  - Generations drafted before `enforcement.enabled` keep epic 2's best-effort Review.
    The ledger records `enforced` per generation at draft.

### What stays inert, and the switch that rollout-3 flips

| Behavior                                                                            | Lands as                                                              | Switch (rollout-3)                                                                        |
| ----------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| core admission on the TaskTriage tick                                               | no-op                                                                 | sase beta flag `approved_launch` on (athena config)                                       |
| bridge grants instead of gates                                                      | `launch_authority = gate`                                             | `sase bob dispatch handoff --apply`, after the drain                                      |
| `bob` type `close.require_evidence`, `sase bead return` instructions, strict Review | spec and instructions byte-identical to epic 2                        | `bob_sase.enforcement.enabled: true`                                                      |
| card actions                                                                        | card byte-identical to epic 2's view-only card                        | the card-actions switch (a plugin setting or the bob config key the plugin already reads) |
| `sase bead return`, return validation                                               | additive CLI; enforced only for beads stamped `close_requires_return` | none (follows the `bob` type)                                                             |
| bob `accept`, `drop`, `redo`, `bind --supersedes`, `size`/`visibility` keys         | additive (the train ships them)                                       | none (no caller until the card switch is on)                                              |
| blocker refusal on task launch surfaces                                             | a deliberate fix, live at the next sase install                       | none                                                                                      |

The blocker refusal is the one intended exception. The umbrella names it as a fix on
every launch surface. It changes no loop behavior, and it applies only to task beads
with an open dependency.

## Rules for every phase in this epic

These restate the umbrella's inherited rules. They are not optional.

1. **Open repos through `/sase_repo` only.**
   - The repos are `sase repo open sase-core`, `sase-bob`, `bob-cli`, and
     `gh:bobs-org/bob-plugins`. The sase repo is the workspace checkout itself.
   - Read each repo's `AGENTS.md` before editing it. Work only under the printed path.
   - Never launch or route a +dev agent. Never run `sase bob bind`. Never run a write
     verb against Bryan's live vault.
2. **Public by default; no vault text anywhere.** No live vault text goes into a prompt,
   plan, bead, note, commit, gate, log or report. Tests use fixture vaults and synthetic
   text. Live probes print counts only.
3. **Land inert** (`decisions:global-install-is-human-only`).
   - Do none of these:
     - install anything
     - run `bob plugins sync` (this overrides bob-plugins' `AGENTS.md`)
     - run `sase update` or reinstall a global
     - commit to chezmoi
     - change config or allowlists
     - flip a flag
   - Every new behavior sits behind the switch named in the table above.
   - bob-cli verbs, flags and JSON fields are strictly additive. Never edit its
     `Cargo.toml` version or `CHANGELOG.md`.
4. **The Rust boundary** (`decisions:rust-core-required`).
   - Shared admission, return, close and completion logic lives in sase-core. sase calls
     it through `sase_core_rs` with no Python reimplementation.
   - **Pin moves.** A phase that lands a sase-core commit and a sase caller moves
     `sase-core-revision.txt` to a sase-core master commit that contains its change (see
     `docs/rust_backend.md`).
   - Concurrent core phases can conflict on the pin. Resolve that by keeping the
     descendant commit (`git merge-base --is-ancestor`).
   - sase-core phases with no sase caller in the same phase do not move the pin. The
     consuming phase does.
5. **Checks.** Run each repo's own gate through `sase tool run`, never `check-full`
   (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
   - sase: `sase tool run check`. Read the `lint_and_test.md` memory first.
   - sase-core: its `just check` through `sase tool run`.
   - sase-bob: `sase tool run check`. Its CI builds sase and sase-core from master, so
     test against source sase.
   - bob-cli: `sase tool run check`, plus `just docs-check` for doc edits and
     `just docs-gen` for CLI help.
   - bob-plugins: `npm test` and `npm run docs:check`.
6. **Read the relevant memory before you edit:**
   - `cli_rules.md` before any new CLI subcommand or option, in sase or `sase bob`
   - `docs_writing.md` before sase `docs/`
   - `tui.md` before TUI code
   - `sase_flags.md` before the flag
   - `sase_beads.md` before bead lifecycle changes

   Remember the gotcha: new sase config keys go into `src/sase/default_config.yml`.

7. **No SASE memory edits** in any repo, including bob-cli's and sase-bob's
   `sase/memory/` trees. When your work makes a memory note false, add
   `PROPOSED FOLLOW-UP: [memory] <note> · <correction>` on your own phase bead.
   - `sase-return` and `core-return`: expect `sase_beads.md` (close semantics) to need
     one.
   - `sase-admission`: the TaskTriage docs and memory.
8. **Gates and waiting.**
   - Never use `/sase_questions`. Never end a turn to wait: use `/sase_monitor`.
   - Never kill an agent row.
   - No phase here needs a gate.
9. **Vocabulary and copy.**
   - Say "approved launch", never `%auto`. Say `%o:agent`, never `%a`.
   - Use the state words: Needs you, Failed · reason, Review, Review · thin, Held ·
     reason, Running, Checking · seen Nm ago, Queued, Declined · reason.
   - Chips use sentence case, at most 6 words, and never "error".
   - Show project display names, never keys (`decisions:project-labels-never-keys`).
   - Quote any YAML title that contains `#`.
10. **Discovered work.** Do not create beads. Record
    `PROPOSED FOLLOW-UP: <summary> — <detail>` on your own phase bead. The land agent
    rolls these up to `sase-1yx.6`. No dev bead is absorbed here, so there are no
    `DEV-CLOSE:` notes.

## Phase `launch-blockers` · sase-core + sase

**Goal:** no task bead with an open dependency launches from any surface, and the
refusal teaches.

1. **sase-core.** Expose `active_blocker_ids` for one bead through PyO3, reading the
   project's store the way the existing read bindings do. Missing targets keep counting
   as satisfied, as `has_active_blocker` does. Add Rust tests and binding tests.
2. **One sase helper.** Add `task_launch_blockers(project, bead_id) -> list[str]` (a
   thin adapter over the binding) and one teaching message:
   `<bead> waits on <ids>: close them first, or remove the dependency with sase bead dep …`.
   Use the real dep command name.
3. **Refuse on every surface:**
   - `sase bead work <task>` (`cli_work_task.py`), before it sets `in_progress`. Exit 2.
   - `submit_task_launch_task`: raise a typed `TaskLaunchBlocked` before submitting a
     proc. Callers (the TaskTriage Launch action, flag-gate actions, the TUI) surface it
     as one notification or row message. Read `tui.md` first.
   - TaskTriage `gateable_beads`: do not raise a new `task_triage` gate for a blocked
     bead. Leave already-pending gates alone, because their Launch answer now refuses
     with the message.
   - Epic work is unchanged; it already checks.
   - The raw `#bd/work_task(<id>)` macro stays the documented human escape hatch. Say so
     in the docs.
4. **Docs.** Update the bead work and TaskTriage pages. Read `docs_writing.md` first.
5. **Pin.** Move `sase-core-revision.txt` past the core commit.

**Exit:** tests for each surface, with blocked, unblocked and missing-target cases;
`sase tool run check` green in both repos.

## Phase `core-admission` · sase-core

**Goal:** the deterministic approved-launch domain, with no sase caller yet.

1. **Wires** (a new module, for example `crates/sase_core/src/bead/approved_launch/`):
   - `LaunchGrantWire {project, bead_id, request_id, generation, via, by, granted_at, state: granted|admitted|retired|revoked}`
   - `SourceReportWire {via, intake: on|off|tripped, unreviewed, observed_at}`
   - `AdmissionConfigWire {daily_cap, tick_cap, unreviewed_hold, report_max_age_seconds}`
   - `ReservationWire {project, request_id, bead_id, state: reserved|submitted|launched|released, proc_id?, acked_at?, reserved_at}`
   - `AdmissionDecisionWire {bead_id, verdict: admit|hold|defer|retire, reason_code, reason_text}`
2. **The journal.** A host-local sqlite file under the sase state directory, outside
   every git store. It uses WAL and atomic transactions, and has an explicit
   `schema_version`.
   - Tables: grants, source reports, reservations, a pause record, and per-New-York-day
     admitted counts.
   - Grant and reserve are idempotent. An exact retry returns the prior row.
   - A second grant for the same `(project, request_id)` with a different bead or
     generation is refused as a collision.
3. **The evaluator.** A pure
   `evaluate_admission(inputs, now) -> Vec<AdmissionDecisionWire>` implements the
   predicate table in the Architecture section, in order. Its inputs are grants, bead
   facts (status and active blockers, from `active_blocker_ids` in Rust), live-agent
   facts, source reports, counters, the pause record and config.
   - Reasons are typed codes plus short copy (≤ 6 words).
   - The New York day uses the same `America/New_York` rule the bridge uses.
4. **Journal operations** for the sase adapter:
   - `grant`, `revoke`, `report_source`
   - `pause` / `resume`
   - `reserve`, `mark_submitted`, `mark_launched`, `release`
   - `status`, and `dry_run` (evaluate only)
5. **PyO3 bindings** for each operation and for the evaluator, with Rust unit tests
   covering:
   - every predicate, and their ordering
   - New York midnight rollover with durable counts across reopen
   - idempotent grant and reserve
   - an unknown submission staying reserved forever until it is proven or released
   - the collision refusal
   - stale and missing reports holding

   Also add binding tests.

6. **No agent check in core.** Core does not decide who the caller is. The sase adapter
   refuses agents. Document that boundary in the module docs.

**Exit:** `just check` green through `sase tool run`; no sase change in this phase.

## Phase `core-return` · sase-core

**Goal:** the return record and its close policy, enforced in core on every close path.

1. **Return record.** Add `BeadReturnWire` (shape in the Architecture section) as
   `IssueWire.return_record`, serialized as `return` (`return` is a Rust keyword), and
   optional (skipped when absent). Carry it through every reader: JSONL read and write,
   the read model, export, and the agent-facing bead read output.
2. **Close-policy stamp.** Add `IssueWire.close_requires_return: bool` (default false,
   skipped when false).
   - The create mutation takes it as an input, alongside how `task_type` and
     `task_type_fields` arrive today. `sase-return` wires the Python create path to pass
     the resolved type's `close.require_evidence`.
   - It is immutable after create. No update path can clear it.
3. **Task-type close key.** Add
   `TaskTypeSpecWire.close: Option<TaskTypeCloseWire {require_evidence: bool}>`. Include
   it in the spec digest and in validation.
4. **`record_return` mutation.**
   - It validates the shape (outcome enum, lengths, evidence XOR `no_evidence`, ref
     grammar, at most 12 refs).
   - It refuses a closed bead.
   - It stamps `recorded_by`, `recorded_at` and `run` from mutation provenance.
   - It replaces any prior return on an open bead.
5. **Close enforcement** (`close_remove.rs`):
   - A `done` close of a bead with `close_requires_return` and no return fails with code
     `close_requires_return`. The message names `sase bead return <id> --outcome …`
     exactly as the sase CLI will spell it, so coordinate the spelling with
     `sase-return`.
   - `canceled` and `superseded` are exempt.
   - `close_one_and_delegated_parent` never done-closes such a parent. It leaves the
     parent open and appends a note.
6. **Finalizer bead decision.**
   - Extend `BeadActionRequestWire` with `return_required` and `return_present` facts.
   - `decide_close` refuses with the same code and teaching text when the return is
     required and absent.
   - Keep `FinalizerContextWire`'s `deny_unknown_fields` contract: add fields
     deliberately, with serde defaults, so an older context still parses.
7. **Bindings and tests.** Bindings for `record_return` and the new facts. Rust tests
   for every close path the core owns: plain close, close with note and provenance, the
   cascade, force, re-close idempotency, and `decide_close`.

**Exit:** `just check` green; the sase side is wired by `sase-return`.

## Phase `host-completion` · sase-core + sase

**Goal:** one truthful, stable completion verdict that plugins can read.

1. **The core function.** `host_completion_verdict(records)` over
   `AgentArtifactRecordWire` (`agent_scan/wire.rs`), which already carries `agent_meta`,
   `finalizer_status` and `done`.
   - Port the rule of `finalizer_settlement_refusal`
     (`axe/run_agent_exec_staged_settlement.py:92`) into core, and switch that Python
     caller to the binding in the same phase, so only one copy remains.
   - Pending gates come from the `.sase_gate_pending` marker, `done.outcome == "gated"`,
     and agent_meta `gate_id`, matching `agent/pending_handoff.py`.
2. **Session successors.** Find how successor turns of a staged handoff are named and
   linked: monitor, gate and handoff turns, and names like `<name>--1`. The verdict is
   judged on the **latest** turn of the session started for the bead name. Record what
   you found in the module docs.
3. **The sase API.** `sase.agent.host_completion.lookup(name) -> HostCompletion | None`
   is a frozen dataclass mirroring the wire.
   - It is documented as the stable plugin read API in the agents reference docs. Read
     `docs_writing.md` first.
   - It returns `unknown` on any unreadable record and never raises for a missing agent.
4. **Tests.** Fixtures recorded from real artifact directories with every vault and
   prompt string replaced by synthetic text:
   - completed and settled
   - commit deferred
   - finalizer failed
   - monitor-staged then settled
   - gate pending
   - killed
   - lost

   Rust and Python tests for each.

5. **Pin.** Move the pin.

**Exit:** `sase tool run check` green in both repos; the staged-settlement path behaves
exactly as before (its existing tests pass unchanged).

## Phase `bob-verbs` · bob-cli

**Goal:** the guarded human verbs the card calls, and the additive contracts the bridge
needs. Read bob-cli's `AGENTS.md` and its `cli_rules` memory.

1. **The human-only guard.** One helper, `refuse_agent_actor()`, over `agent_present()`.
   It returns exit 2 `agent_refused` with the copy "agents cannot settle, drop or redo
   agent work · ask Bryan".
2. **`bob agents accept -a STEM [--expect-state STATE]`.**
   - It is allowed only from `review` or `review_thin`; otherwise exit 2
     `state_conflict`.
   - The optional expected-state guard lets the card refuse to act on a note that
     changed since it rendered. All three verbs take it.
   - In one vault transaction under the maintenance lock, it settles the bound task
     through the `task_complete` engine (the same engine as `bob capture '!note:…'`) and
     sets the note to `accepted`, with a timeline entry and `state_since`.
   - A Gmail-bound task refuses with the existing mail-close code, since dispatch never
     binds one.
   - An exact retry returns `changed:false`.
3. **`bob agents drop -a STEM`.** It is allowed from every state except `running` and
   `accepted`. It sets the note to `dropped` and adds a timeline entry. It never touches
   the task line. Exact retry returns `changed:false`.
4. **`bob agents redo -a STEM --feedback-file PATH|-`.**
   - It is allowed from `review`, `review_thin`, `failed` or `declined`.
   - It writes a change-request block (a UUID, `requested_at`, and the feedback made
     inert the same way agent-authored text is) into the managed region.
   - It adds the sparse key `change_request: <uuid>`.
   - Feedback is at most 2000 characters, and empty feedback is refused.
   - Repeating the same feedback returns the same UUID. Different feedback while one is
     pending needs `--replace`.
5. **`bind` claim gains `--supersedes STEM`.** It is dispatch-origin and writer-pinned.
   On the task line it replaces the prior generation's agent link with the new one. It
   adds one Work Log line, sets `next: <new stem>` on the prior note, and keeps the
   prior note otherwise intact. An exact retry is a no-op.
6. **Sparse dispatch keys.**
   - New keys: `size` (`xsmall…xlarge`), `visibility` (`private|public`), and `next`.
   - `update -O dispatch` must accept `--outcome/--summary/--verify/--evidence-json` for
     dispatch notes. Add this if it is missing; it must stay additive.
   - `show` and `list` JSON gain `change_request` (`{id, requested_at, feedback}`),
     `size`, `visibility` and `next`, with no `schema_version` bump.
7. **Docs.**
   - `docs/agents.md`: verbs, states (`accepted` is now written by `accept`), the redo
     block, and the new keys.
   - CLI reference via `just docs-gen`. Mind the word caps.
8. **Tests.** Unit and CLI tests for every verb, covering:
   - the agent-signature refusal
   - state conflicts
   - idempotent retries
   - the one-transaction accept (a fault injection between the task write and the note
     write converges)
   - `--supersedes` link swap with exactly one link left

**Exit:** `sase tool run check` and `just docs-check` green.

## Phase `sase-admission` · sase

**Goal:** core admission wired into sase behind the beta flag, plus the bridge-facing
API and the human CLI.

1. **The flag.** Read `sase_flags.md`, then:

   ```bash
   sase flag new approved_launch -k beta \
     --when-enabled "the TaskTriage tick admits granted task beads under core caps" \
     --when-disabled "granted beads are never admitted; grants stay recorded" \
     --remove-when "approved launch has carried Bob dispatch for 30 admitted launches with no duplicate launch"
   ```

   Then paste the registry entry. This flag is umbrella-requested, not epic scaffolding:
   it stays after this epic lands, so do **not** remove it here.

2. **Config.** Add
   `bead.approved_launch.{daily_cap: 12, tick_cap: 5, unreviewed_hold: 8, report_max_age: 10m}`
   to `src/sase/default_config.yml`, with validation.
3. **The Python adapter** (`sase.bead.approved_launch`):
   - `grant(project, bead_id, *, request_id, generation, via, by)`, `revoke(...)`
   - `report_source(via, *, intake, unreviewed, observed_at=None)`
   - `reservation(project, request_id)`, `status()`, `dry_run()`
   - `pause(reason)`, `resume()`, `resolve(bead_id, launched: bool)`

   Every writer refuses inside an agent run and fails closed when identity cannot be
   read. Document it as a plugin API.

4. **The admission step.**
   - Run it at the end of the TaskTriage reconcile, under the same lock, only when the
     flag is on.
   - It builds evaluator inputs: bead status from each project store, blockers, live
     agents via the existing `beads_with_live_agents`, and journal state.
   - It applies the decisions. For each admit: reserve → `submit_task_launch_task` →
     `mark_submitted` with the proc ID. An exception after submit leaves the reservation
     `reserved`, and the next pass proves or keeps it.
   - It logs counts only, and reports them in the chop result.
   - With the flag off it does nothing, and the existing TaskTriage tests stay
     byte-for-byte green.
5. **The CLI.**
   `sase bead approved-launch {status, dry-run, grant, revoke, pause, resume, resolve}`.
   Read `cli_rules.md`.
   - Every subcommand supports `--json`.
   - `grant` and `revoke` are for humans and are refused in agents.
   - `dry-run` prints the decision per granted bead and never submits. Rollout-3's live
     check uses it.
6. **Docs.** A page under the bead or automation reference describing:
   - the domain and the predicate table
   - latency (TaskTriage interval)
   - the kill switches (flag off, `pause`, the source report)
   - the plugin API

   Read `docs_writing.md` first.

7. **Tests.** Both flag states, and each predicate end to end through the tick with fake
   submitters. A crash between reserve and submit, and between submit and ack, never
   leads to a resubmit. Agent refusal for every writer.
8. **Pin.** Move the pin.

**Exit:** `sase tool run check` green; `sase bead approved-launch dry-run --json` works
against a temp `SASE_HOME`.

## Phase `sase-return` · sase (large: plans first)

**Goal:** a worker records its return with one command, and every close path validates
it while the closer is alive.

1. **`sase bead return <id>`.** Flags for outcome, summary, verify, repeated evidence,
   and `--no-evidence <reason>`. Read `cli_rules.md` and coordinate the exact spelling
   with the message `core-return` emits.
   - It calls `record_return`.
   - It is allowed for humans and agents. Inside a run it stamps the run.
   - `sase bead read` shows the return block (it lives on the bead, so a public store
     shows it publicly, like the rest of the bead).
   - **The create-path stamp.** Wire `resolve_created_task_type`
     (`task_types/fields.py`) → `project.create` so a bead whose type declares
     `close.require_evidence: true` is created with `close_requires_return`. This covers
     every creator, including the plugin Python API that sase-bob uses. Test it with a
     plugin-declared type.
2. **Pre-acceptance validation:**
   - `_validate_commit_decision` fills `return_required` and `return_present` from the
     assigned bead and relies on core `decide_close`, so `sase final submit` refuses a
     `bead_action: close` without a return. The teaching message names
     `sase bead return`.
   - `sase final prepare` (`_prepare_completion.py`) runs the same bead-decision check
     before sealing.
   - The `sase bead close` and `sase bead update --status closed` CLIs surface the core
     refusal as exit 2 with the teaching text.
3. **Prove every path,** each with a dedicated test on a temp store with a task type
   that requires evidence:
   - **commit path:** submit refused without a return, then accepted with one
   - **no-code path:** clean tree, and the agent's own `sase bead close` (the
     `bd/work_task` instruction) is refused
   - **staged handoff:** `prepare` refused while the agent is alive
   - **delegated land:** a land agent's close and the cascade never done-close it
   - **recovery:** a checkpoint-resumed `close_bead` step refused by core is recorded as
     a completion failure (Failed), never a silent close, and `failed_close_recovery`
     behaves as before
   - **exempt paths:** TaskTriage `close` (canceled), gate Drop (canceled), and human
     force close with a non-done resolution still work
4. **Docs.** Add the return contract and `close.require_evidence` to the task types and
   bead CLI reference, plus a short worker-facing "record your return" section.
5. **Pin.** Move the pin.

**Exit:** `sase tool run check` green; every path above has a passing test; a task type
without the key behaves exactly as before.

## Phase `card-actions` · bob-plugins

**Goal:** the card acts, keyboard-first, through the bob verbs only. Read bob-plugins'
`AGENTS.md`. Do not run `bob plugins sync`.

1. **The switch.** Card actions sit behind one off-by-default switch that the rollout
   can flip without a code change. Prefer an existing settings surface the plugin
   already reads. With it off, the card renders byte-identically to epic 2.
2. **Actions** (dispatch notes only, `origin: dispatch`; manual-bind cards stay
   view-only):
   - **`↵ Accept & close`** in Review and Review · thin. It runs
     `bob agents accept -a <stem> --expect-state <rendered state>` through
     `bobSpawnJson`. Every action passes the state it rendered.
   - **`r Request changes`** in Review, Review · thin, Failed and Declined.
     - It opens a feedback modal showing `→ <project display name> 🔒/🌐` from the
       `visibility` key, and pipes the feedback on stdin to `bob agents redo`.
     - Without a `visibility` key it shows "Checking visibility" and cannot send.
   - **`d Drop`** in Needs you, Queued, Held, Review, Review · thin, Failed and
     Declined. It runs `bob agents drop`.
   - Each action appears only in its allowed states. The hint line lists only what
     applies.
3. **Double presses coalesce.**
   - A per-card in-flight flag (the bank-ack pattern) ignores repeats, `event.repeat`
     and composing keys.
   - The verbs' idempotency covers anything that slips through.
   - The result is one quiet Notice. Re-rendering waits for the metadata cache, with no
     polling.
4. **The context strip** renders `<project> 🔒 · medium` when `size` and `visibility`
   exist, and omits the missing parts.
5. **Rules.**
   - Never build a command or link from agent-authored text.
   - Honor forced colors and reduced motion.
   - Stack the actions on narrow widths.
   - Never say "error". Map an `agent_refused` or `state_conflict` exit to a
     sentence-case Notice with its fix.
6. **Docs and tests.**
   - Update `docs/agent-chips.md` (the card's action section) within its word cap.
   - Extend `scripts/test-ledger-tools-agent-card.cjs`: switch off renders identically;
     per-state actions; a double press spawns once; the modal visibility line;
     no-visibility refusal; refusal Notices.

**Exit:** `npm test` and `npm run docs:check` green.

## Phase `bridge-returns` · sase-bob

**Goal:** behind `bob_sase.enforcement.enabled` (default `false`), the return contract
and honest Review.

1. **Config and doctor.**
   - Add `enforcement.enabled` to `default_config.yml` and `config.py`.
   - `sase bob doctor` reports a problem when enforcement is on but the installed sase
     lacks `sase bead return` or `sase.agent.host_completion` (feature-detect).
   - Harvest then degrades to Checking. It writes nothing and never guesses.
2. **The task type.** When enforcement is on, the `bob` spec adds
   `close: {require_evidence: true}`. When it is off, the spec and its digest are
   byte-identical to epic 2's (test this).
3. **Draft.**
   - When enforcement is on, the return instructions (`prompt.py`) tell the worker to
     run `sase bead return <bead> …` before closing, and drop the fenced `bob-return`
     block.
   - The ledger records `enforced` per generation (migration v3).
4. **Harvest for enforced generations** uses `sase.agent.host_completion.lookup(bead)`
   plus the bead's return:

   | Host verdict                      | Bead                                | Note                                                              |
   | --------------------------------- | ----------------------------------- | ----------------------------------------------------------------- |
   | `running`                         | any                                 | Running (with run facts)                                          |
   | `needs_you`                       | any                                 | Needs you                                                         |
   | `settled`                         | closed `done`, return with evidence | Review                                                            |
   | `settled`                         | closed `done`, return `no_evidence` | Review · thin (reason from `no_evidence`, inert, ≤ 60 characters) |
   | `settled`                         | return outcome `declined`           | Declined · reason                                                 |
   | `settled`                         | not closed, or no return            | Failed · ended without a return                                   |
   | `finalizer_failed`                | any                                 | Failed · finalizer failed                                         |
   | `failed`                          | any                                 | Failed · run failed (or the host reason)                          |
   | `unknown`, or no lookup available | any                                 | Checking (write nothing but `observed_at`)                        |
   - Write outcome, summary, verify and evidence to the dispatch note through
     `update -O dispatch` (summary and verify go under "Agent says" on the card).
   - Keep the "false Review" trip, now raised when anything but `settled` plus a return
     would have produced Review.
   - Generations that are not enforced keep the epic 2 mapping unchanged.

5. **Docs** in `docs/dispatch.md` and `docs/bob-contracts.md`.
6. **Tests.** Every row above, with fake host-completion records shaped exactly like the
   sase dataclass. Enforcement off is byte-identical to epic 2. An in-flight
   non-enforced generation stays best-effort after the switch flips.

**Exit:** `sase tool run check` green against source sase master.

## Phase `bridge-authority` · sase-bob (large: plans first)

**Goal:** the bridge can hand launch authority to core admission exactly once, and back.

1. **The authority** lives in ledger `meta.launch_authority` (`gate` default). Add
   migration v4 with grant columns (`grant_state`, `granted_at`).
2. **Under `approved`:**
   - claim → `sase.bead.approved_launch.grant(...)` with `via="bob-tag"`,
     `by="bridge:bob_sase"`, the request ID and the generation, before the note moves to
     Queued
   - no launch gate is staged
   - a launch-gate command refuses (JSON `refused`, nothing changed)
   - harvest proves launches from `reservation(project, request_id)`
   - an unproven reservation maps to Held · launch unproven, and is never relaunched
   - a hold past `held_revoke_hours` revokes the grant and hands the bead to triage
     (`ready`), as epic 2 does
3. **The source report.** Each tick, under any authority, calls
   `report_source("bob-tag", intake=on|off|tripped, unreviewed=N)` once intake mode is
   known. `pause` and trips therefore stop core admission within one tick. Harvest keeps
   running.
4. **`sase bob dispatch handoff [--check|--apply|--revert]`.** Shape and preconditions
   are in the Architecture section. Read sase `cli_rules.md`.
   - It takes the ledger lock and exits 0 with one JSON summary on every path.
   - `--check` reports pending launch gates, unsubmitted launching rows, flag state,
     core pause state and the current authority.
5. **The runbook.** Add "Authority handoff" to `docs/dispatch.md`. It is the exact steps
   rollout-3's gate command runs:
   1. Wait (inside the gate command, with `/sase_monitor`) until `handoff --check` shows
      zero pending launch gates.
   2. Turn the `approved_launch` flag on.
   3. Run `handoff --apply`.
   4. Verify with `sase bead approved-launch dry-run`.

   It also gives the rollback.

6. **Replay tests:**
   - a gate answer replayed after `--apply` launches nothing
   - a grant for a request already launched through its gate is never admitted (core
     reservation and live-agent proof)
   - `--apply` with a pending gate is `busy` and changes nothing
   - `--revert` revokes grants before returning to gate
   - a crash mid-`--apply` leaves exactly one authority

**Exit:** `sase tool run check` green against source sase master.

## Phase `bridge-actions` · sase-bob

**Goal:** the bridge reacts to Bryan's card actions and keeps the ledger truthful.

1. **Accept.** An `accepted` note → ledger terminal `accepted` (migration v5 if a new
   state needs one). It no longer counts as unreviewed. Nothing else is written.
2. **Drop.** A `dropped` note:
   - before launch: close the bead `canceled` ("dropped from the card"), cancel the
     pending gate or revoke the grant, ledger `dropped`
   - after Review: ledger `dropped` only
   - if the worker started in the meantime, it runs to completion and is never killed;
     the note stays dropped
   - harvest never overwrites a dropped note
3. **Redo.** A `change_request` on a terminal generation's note goes through the steps
   below. It is idempotent by change-request ID across crashes; prove each boundary.
   1. Run the qualify checks: caps, exposure and route re-check against the persisted
      destination. Drift holds with a reason.
   2. Reserve N+1 with `supersedes`.
   3. Draft a new `bob` bead whose description carries the snapshot plus the feedback,
      fenced as data under "Requested changes". Add a `derives-from` link to N's bead,
      first verifying the relation accepts a bead target.
   4. Claim with `bind --supersedes <N stem>`.
   5. Launch under the current authority: a gate under `gate`, a grant under `approved`.
4. **Size and visibility.** Write `size` and `visibility` at claim. Harvest backfills
   them on any non-terminal or review-state dispatch note that lacks them.
5. **Docs and tests.** Each reaction under both authorities; redo crash boundaries
   (after reserve, after draft, after claim); a redo of a non-terminal generation is
   ignored; the feedback sentinel appears only in the destination bead.

**Exit:** `sase tool run check` green against source sase master.

## Phase `prove` · sase-bob e2e, cross-repo (large: plans first)

**Goal:** the umbrella's epic 3 exit criteria, proven against real components on fixture
data.

1. **The harness.** Extend `tests/e2e/` so a run can use:
   - a real debug bob built from bob-cli master (`BOB_E2E_BIN`)
   - **real sase from source master** for the bead store, `sase bead return`, the close
     policy and the approved-launch journal (a temp `SASE_HOME` and temp stores)

   Keep fake adapters only where a real one would launch an agent: the submitter.
   - Host-completion fixtures are the ones `host-completion` recorded. Re-record any
     whose wire changed (umbrella rule 5).

2. **Exit proofs**, one test each:
   - **No close without a return:** a `bob` bead under enforcement is refused through
     `sase bead close` and `sase final submit`, and accepted after `sase bead return`.
   - **A finalizer failure never shows Review:** host verdict `finalizer_failed`, with
     the bead closed and a return present, gives Failed, and the false-Review trip stays
     silent.
   - **One authority:** replay every boundary of the handoff (gate answered just before
     `--apply`, grant just after, duplicate ticks, a crash mid-apply). Exactly one
     launch each, zero double launches.
   - **Redo keeps history:** generation N's note, bead and return are intact; N+1 has
     `derives-from` N; the task line has exactly one agent link (N+1); only N+1
     advances.
   - **Compatibility:** an epic 2 generation in flight across the enforcement flip and
     the handoff finishes on its old rules.
3. **Privacy sentinels.** Extend the existing sentinel suite to the new surfaces:
   - the return record
   - redo feedback in the bead
   - grant provenance
   - the journal
   - `handoff` and `dry-run` output
   - Notices
   - logs

   A sentinel planted in task text may appear only where epic 2 allows it, plus the
   destination bead's redo section.

4. **Runbook dry run.** Run the runbook's commands against a fixture ledger: pending
   gate → `busy`; drained → `ok`; `--revert` → gate.

**Exit:** `just e2e` green with the real bob and source sase; `sase tool run check`
green.

## Land agent

This epic has 12 phases. It lands at `@xlarge`.

1. **Verify.**
   - Confirm every phase bead is closed.
   - Confirm each repo's landed SHA is on its origin: sase-core master, sase master,
     sase-bob main, bob-cli master, and bob-plugins master.
   - Confirm sase's `sase-core-revision.txt` contains every core commit.
   - Confirm the `approved_launch` flag bead exists and is open.
   - Run each repo's check once on its current head, and `just e2e` once against a fresh
     debug bob.
2. **Roll up notes to `sase-1yx.6`.** Copy every `PROPOSED FOLLOW-UP:` note from this
   epic's phases verbatim, suffixed `[from <phase bead>]`. The umbrella's land agent
   triages them. File no beads.
3. **Prepare chezmoi without committing.**
   - Open chezmoi read-only with `sase repo open chezmoi`.
   - Write the exact athena diff:
     - the `approved_launch` flag enabled in the layer sase reads for flags
     - `bead.approved_launch` caps, only if they differ from the defaults
     - `bob_sase.enforcement.enabled: true`
     - the card-actions switch, wherever `card-actions` put it
4. **Write the manifest.** Add one `ROLLOUT MANIFEST` note on `sase-1yx.6`, in the
   umbrella's shape:

   ```text
   ROLLOUT MANIFEST · epic 3 · enforcement
   landed:    sase-core@<sha>, sase@<sha> (pin <sha>), sase-bob@<sha>, bob-cli@<sha>, bob-plugins@<sha>
   install:   athena: sase update from the primary checkout at or past sase@<sha> (builds
              sase_core_rs from the pin), sase service restart, sase-bob reinstall, bob train
              version containing bob-cli@<sha>, bob plugins sync;
              apollo: the same without enabling anything; Mac best-effort: bob version, plugins sync
   enable:    <the chezmoi diff above>; order: enforcement on → card switch on → wait for zero
              pending launch gates (handoff --check) → flag on → sase bob dispatch handoff --apply
   exposure:  none new (dispatch_ok unchanged)
   live test: approved_launch flag on; handoff --check shows authority approved and 0 launch
              gates; sase bead approved-launch dry-run reports clean predicates; sase bob doctor
              clean (counts only)
   rollback:  sase bob dispatch pause (intake off, harvest on), sase bob dispatch handoff --revert,
              flag off, enforcement off, card switch off; never delete the ledger, journal or a note
   ```

   - Name the first bob train version that contains the bob-cli SHA, or say it has not
     shipped.
   - Note that bob-plugins changes go live at any `bob plugins sync`, and stay inert
     until the card switch is on.
   - Note whether rollout-2 has gone live yet.

5. **Close this epic.** Closing it closes `sase-1yx.6` through the phase cascade. Never
   close `sase-1yx`, `sase-1yx.7`, or any other umbrella phase.

## Governing decisions

| Decision                                                                               | How it shapes this epic                                                                                                  |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `decisions:rust-core-required`                                                         | Admission, the return record, the close policy and the completion verdict live in sase-core; sase only adapts.           |
| `decisions:host-owned-completion` and `decisions:handoffs-end-through-host-completion` | The return is validated before `sase final submit`/`prepare` accepts a close; Review waits for settled finalizers.       |
| `decisions:hold-pull-fail-open`                                                        | Contrast, not precedent: `%hold` fails open as a scheduling courtesy, but launch admission fails closed (unknown holds). |
| `decisions:global-install-is-human-only`                                               | No phase installs, syncs, or flips anything; rollout-3 does.                                                             |
| `decisions:gates-never-block`                                                          | Admission runs in a host job; the handoff runs inside rollout-3's gate command, never as an agent wait.                  |
| `decisions:plugin-commands`                                                            | `sase bob dispatch handoff` stays a plugin-mounted command.                                                              |
| `decisions:project-labels-never-keys`                                                  | The card, modal and holds show project display names.                                                                    |
| `decisions:corpus-before-mechanism`                                                    | Epic 2 has no live use yet, so this epic builds invariants and contracts and defers usage-tuned UX (below).              |
| `decisions:guarded-recipes` and `decisions:check-full-is-explicit`                     | Checks run through `sase tool run`, never `check-full`.                                                                  |
| `decisions:helpers-return-roots-declare`                                               | Only each phase's root agent declares.                                                                                   |
| `decisions:size-alias-effort-ladder`                                                   | Bounded phases are medium; only the multi-path return work, the authority handoff and the cross-repo proofs plan first.  |

## Absorbed from epic 2's follow-ups

- **#29 (card context strip lacks size and 🔒/🌐):** `bob-verbs`, `bridge-actions` and
  `card-actions`.
- **#35 (a batch gate cannot drop one request):** the card's Drop.
- **#34 and #36 (paused launches cannot resume), for approved launch:** core admission
  re-evaluates every tick, so a hold clears itself once its predicate passes.
- **#38 (sase-bob's sase floor):** partly absorbed. Doctor feature-detects the sase APIs
  enforcement needs.

Everything else stays for the umbrella's triage.

## Deferred (rule 8: no live use yet)

- an admission job faster than the 5-minute TaskTriage tick
- per-source or per-project caps
- batch card actions
- manual-bind card actions (epic 2 #30)
- the `bob_sase:` editor-schema fragment (#21)
- a generic machine bead publish (#28)
- usage-tuned card copy

## Left for later epics

The plan and research modes, Delegate, the Agents dash, life areas, the gateway, the
status-bar counts and goals.

## Out of scope

- agents writing the vault
- automatic `[x]` (Accept is Bryan's own keypress)
- a new checkbox lane
- live Obsidian polling
- a second inbox
- any SASE memory edit
- any install, sync or enablement
- deleting any archive, ledger, journal or backup
