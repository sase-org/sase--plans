---
tier: epic
title: Escalation floors for questions, plan proposals, and stranded work
goal: "A below-floor agent never reaches Bryan first. A question, plan proposal, or
  judgment strand (`kept`/`unclosed`) from an agent below its configured size floor goes
  to one bounded, durable, same-session successor at the floor. Bryan sees that boundary
  only from an at-floor agent, from the successor itself, or with a stated reason when
  no floor target exists. Every escalation records its outcome so the policy can be
  re-judged on data.

  "
decisions:
  pinned_exemption:
    ask:
      Exempt sessions whose typed root prompt pinned a concrete model from automatic
      escalation?
    default: true
    why:
      65 December prompts pinned models, often deliberate provider tests a silent swap
      would ruin
    answer: true
  cross_provider:
    ask: How should a run whose provider has no candidate at the floor alias escalate?
    choices:
      floor_alias_fallback:
        Same provider first, else the floor alias routing; muse/agy runs may switch
        provider
      same_provider_only:
        Fail open to the human with a reason; muse/agy alias-pool runs never escalate
    default: floor_alias_fallback
    why: Alias-pool runs never chose their provider, and pinned runs are already exempt
    answer: floor_alias_fallback
  epic_plan_floor:
    ask: Which size floor should epic plan proposals require?
    choices:
      large:
        "@large, the task's literal rule; every observed bad epic plan came from @medium"
      xlarge: "@xlarge, matching /sase_plan's 'authoring an epic plan is xlarge work'"
    default: large
    why: 297 historical @large epic plans show no measured problem
    answer: large
  memory_decision_record:
    ask:
      Write a decisions record that below-floor human boundaries escalate before a
      human?
    memory:
      - decisions:escalation-floors
    default: false
    answer: true
  memory_glossary_term:
    ask:
      Add a glossary term distinguishing escalation floors from the tool-run escalation
      block?
    memory:
      - glossary:escalation-floor
    default: false
    answer: false
phases:
  - id: rung-policy-core
    title: Shared capability-rung policy in sase-core (fixes sase-1x3)
    depends_on: []
    size: medium
    description:
      "rung-policy-core: generalize the hijack rung lookup into a shared sase-core
      capability-rung module with effort dominance, top-model patterns, and a typed
      floor decision; move hijack onto it and add PyO3 bindings."
  - id: incident-ledger-core
    title: Escalation incident transitions and strand eligibility in sase-core
    depends_on:
      - rung-policy-core
    size: medium
    description:
      "incident-ledger-core: add the escalation incident wire, its pure state
      transitions, and the stranded-episode eligibility function, with bindings."
  - id: floor-facts-config
    title: Python facade, escalation config section, and floor facts
    depends_on:
      - rung-policy-core
    size: medium
    description:
      "floor-facts-config: add the Python facade, the permanent escalation config
      section and schema, model-fact gathering from agent metadata, the escalation
      lineage field, and the pinned-model launch fact; switch the hijack adapter and
      move the sase-core pin."
  - id: question-escalation
    title: Stage-time escalation for sase questions
    depends_on:
      - floor-facts-config
      - incident-ledger-core
    size: medium
    description:
      "question-escalation: convert below-floor questions into a pipe-kind escalation
      handoff with a durable incident, consent-bounded successor prompt, adoption-time
      fail-open fallback, lineage, outcome recording, and asker rank on gate records."
  - id: plan-escalation
    title: Stage-time escalation for sase plan propose
    depends_on:
      - question-escalation
    size: medium
    description:
      "plan-escalation: convert below-floor tale and epic proposals before %auto,
      archive, and link side effects, carrying the draft to an at-floor successor that
      reviews and re-proposes it."
  - id: escalation-chop
    title: Escalation chop for incident reconciliation and stranded recovery
    depends_on:
      - question-escalation
    size: medium
    description:
      "escalation-chop: add a builtin chop that reconciles crashed incidents and, when
      enabled by config, submits one at-floor recovery per eligible kept/unclosed strand
      episode; teach wait_checks to hold and restore its alert."
  - id: agents-tab-surfaces
    title: Agents tab escalation chip and withheld-boundary routes
    depends_on:
      - plan-escalation
    size: medium
    description:
      "agents-tab-surfaces: show escalated successors and their withheld questions or
      plans in the TUI with Stop and Ask-now routes; viewing never launches."
  - id: stranded-modal-escalate
    title: Manual Escalate action in the stranded-resolve modal
    depends_on:
      - escalation-chop
    size: small
    description:
      "stranded-modal-escalate: add an Escalate choice for any stranded cause, backlog
      included, reusing the chop's launch helper, plus the already-escalated note."
  - id: escalate-cli-skill
    title: sase agent escalate CLI and /sase_escalate skill
    depends_on:
      - plan-escalation
    size: medium
    description:
      "escalate-cli-skill: add the voluntary sase agent escalate command and the
      /sase_escalate skill source, cross-link related skills, amend /sase_handoff's
      restriction, and extend the helper guard."
  - id: outcomes-report
    title: Escalation outcomes report
    depends_on:
      - plan-escalation
      - escalation-chop
    size: small
    description:
      "outcomes-report: add a read-only per-trigger outcomes report over the incident
      ledger with JSON output and docs."
proposed_by: bbugyi200.athena.research.6f.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-11 20:37:57
status: wip
---

- **PROMPT:**
  [prompts/202612/escalation_floors.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/escalation_floors.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                      | Why                                                                                                                             |
| ------------ | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/escalation_floors/escalation_floors__final.md | Consolidated escalation-floors research; this epic implements its recommended host-enforced design and requirement adjustments. |

<!-- sase:links:end -->

# Plan: Escalation floors for questions, plan proposals, and stranded work

This epic implements the recommended solution of the research report
`research:202612/escalation_floors/escalation_floors__final.md` (the Bob task
`~/bob/sase.md#^escalate-stranded-and-qs`). The report's requirement adjustments are the
baseline and are not relitigated here:

1. Floors are **host-enforced** at the CLI front doors (`sase questions`,
   `sase plan propose`) and in host-side stranded recovery. The `/sase_escalate` skill
   and CLI are a thin voluntary layer built last.
2. "Only `@xlarge` may strand" becomes: any turn may be observed stranded (truthful
   state kept); an eligible `kept`/`unclosed` episode gets **one** at-floor recovery
   attempt before its normal human path.
3. "Always" escalate is **fail-open**. When there is no floor candidate, the pipe chain
   is full, or the budget is spent, the original human gate appears with
   `escalation unavailable: <reason>`.
4. The successor **takes over the work** (same session and workspace, `#fork:` carry).
   It never answers the weaker agent's gate, and no gate is published below the floor.
   AI findings are recorded as findings, never as user answers.
5. Plan floor `@large` for tale and epic proposals, set per tier in config. Below-floor
   drafts are carried to the successor, which reviews or rewrites and re-proposes.
6. Capability is **ranked**, not read off alias labels: lineage, alias/trail, concrete
   dominance, then configured `top_models`. Unknown ranks below the floor.
7. Pinned-model exemption, default on (plan decision `pinned_exemption`).
8. One incident per episode, with a durable ledger, reservation before launch, and
   replay-safe adoption. Renaming or forking never resets the budget.
9. Every escalation records `resolved` or `forwarded(<category>)`, and asker rank is
   recorded on gate records.

Governing decisions: `decisions:single-turn-agents`,
`decisions:handoffs-end-through-host-completion`, `decisions:gates-never-block`,
`decisions:host-owned-completion`, `decisions:helpers-return-roots-declare`,
`decisions:rust-core-required`, `decisions:size-alias-effort-ladder`. The escalation
successor is an ordinary staged handoff adopted after `/sase_final`. Agents never wait
on it. Helpers stay root-only. Policy lives in sase-core with no Python fallback.

## Where the code refines the report

These points were verified against sase `2cd570c338` and sase-core `fa74d83e`. Where the
code and the report differ, the plan follows the code:

- **Rank takes the maximum, not the first hit.** `src/sase/llm_provider/models.yml`
  gives `@large` and `@xlarge` the same codex (`gpt-6.1-sol@xhigh`) and grok
  (`grok-4.7@xhigh`) candidates. With an alias-first lookup, a codex `@large` run would
  "escalate" to an identical concrete model. Rank is therefore
  `max(lineage, alias/trail rank, concrete-dominance rank, top_models)`. A floor target
  equal to, or dominated by, the current concrete model means **proceed**.
- **Hijack Escalate is provider-agnostic today.** `agent_hijack_escalation_target`
  (`crates/sase_core/src/agent_hijack/escalation.rs`) returns the first candidate of the
  target rung that differs from the stalled concrete, whatever its provider. So
  same-provider-first floor targeting is new semantics, not a generalization. The
  `@small`, `@medium`, and `@xsmall` pools include `muse` (and `@xsmall` includes
  `agy`), and neither provider has an `@large` or `@xlarge` candidate. The report's
  "never auto-switch providers" rule therefore needs an explicit answer for those runs
  (plan decision `cross_provider`). Its evident target, hijack's top-rung _Switch_, is
  kept out of the floor policy either way.
- **Pinned models are not recorded today.** `agent_meta.json` carries `prompt_origin`
  and `model_alias_origin`. However, `model_alias_origin: none`
  (`src/sase/llm_provider/launch_selection.py`) covers both a concrete `%model:`
  directive and a concrete default model, so the exemption needs a new launch fact.
- **Plan records cannot carry a successor.** `build_plan_staged_record` uses
  `successor_workspace: none` with no carry, and the Rust validator
  (`crates/sase_core/src/staged_handoff/validate.rs`) requires `inherit` plus carry for
  pipe-like kinds. Conversion therefore **replaces** the record with a `pipe`-kind
  record. The pipe payload is an open map, so escalation data rides in
  `payload.escalation`.
- **The stranded verdict already points at the last turn.** `StrandedWorkVerdictWire`
  exposes `last_turn_artifact_dir`, so eligibility reads that turn's model facts without
  a new stranded wire field.

## Fixed choices (report defaults adopted; the decision cap is five)

The validator allows five plan decisions. These open questions from the report are fixed
at its recommendation. Each one that is a config value stays user-changeable:

- **Question floor `@xlarge`** (`escalation.floors.question`), per the task's literal
  rule. The cost is about 15–20 questions a month.
- **The successor finishes the episode.** Its prompt allows handing routine remaining
  work back down through `sase pipe`. There is no automatic demotion.
- **Crash-type strands (`failed`, `lost`, `followup_failed`) are not auto-escalated.**
  Auto-restart and deterministic reconciliation own them. The default is
  `escalation.strand_causes: [kept, unclosed]`, and `stopped` is never resurrected.
- **The 103-bead stranded backlog is manual only**, through the modal's Escalate action.
  The chop arms a per-project rollout cutoff and only considers new episodes.
- **There is no stage-time `human_only` classifier in v1.** The successor's consent
  boundary handles human-only questions by re-asking them at the floor.
- **No beta flag.** The strand chop ships config-disabled
  (`escalation.strand_chop_enabled: false`). The question and plan path is live from
  `question-escalation` on. Mid-epic visibility comes from the `--esc` session member in
  the Agents tab and from fail-open behaviour, so no unfinished behaviour hides a
  boundary.

## Phase rung-policy-core — Shared capability-rung policy in sase-core (fixes sase-1x3)

Work in the linked sase-core checkout (`sase repo open sase-core`). Read its `AGENTS.md`
first.

1. Extract the rung machinery from `crates/sase_core/src/agent_hijack/escalation.rs`
   into a new shared module, for example `crates/sase_core/src/capability_rung/`:
   - **Rung ranking** over an ordered ladder (the full size ladder
     `@xsmall < @small < @medium < @large < @xlarge`). The rank is the maximum of these
     sources:
     - successor lineage rung;
     - the highest ladder rung in alias/alias-trail;
     - **concrete dominance**: same provider/model at equal-or-higher effort than a
       candidate of rung R ranks at least R (effort order from the shared effort list;
       `opus@max` dominates `opus@xhigh`). A run with unknown effort dominates only an
       exact concrete match;
     - configured `top_models` glob patterns (for example `claude/claude-fable-*`),
       which rank at the top rung.

     With no source, the rank is `unknown`.

   - **Floor decision** `escalation_decision(trigger, facts, policy)`, where
     `trigger ∈ question | tale_plan | epic_plan | strand | voluntary`. It returns
     `proceed`, `escalate { from_rung, to_rung, concrete }`, or `fail_open { reason }`.
     Rules:
     - `unknown` ranks below every floor;
     - the decision never downgrades: a target equal to, or dominated by, the current
       concrete model means `proceed`;
     - it never applies hijack's top-rung Switch.

     Target selection: take the first floor-alias candidate on the run's provider (alias
     candidates come in pre-filtered for provider disables). Otherwise:

     > [!decision] cross_provider = floor_alias_fallback Fall back to the first
     > floor-alias candidate in alias order. Record `provider_switched: true` on the
     > decision.

     > [!decision] cross_provider = same_provider_only Return
     > `fail_open { reason: "no <provider> candidate at <floor>" }`.

     Policy inputs (floors, ladder, `top_models`, the pinned flag, pipe depth and chain
     cap, and the per-session budget used) are plain data. Every decision echoes the
     requested alias, alias trail, resolved concrete, and a **policy digest**, so a
     qualification survives provider disables and config drift.

2. Point hijack at the shared lookup. `current_rung_index` uses the new ranking, which
   adds dominance and `top_models`. Manual hijack keeps its next-rung Escalate and
   top-rung Switch semantics over its own `agent_hijack.escalation_ladder`. Replace the
   `unknown_provenance_goes_to_first_rung` expectation with cases proving that
   `opus@max` and Fable now rank top (Escalate becomes Switch). A truly unknown model
   may still target the first rung. The hijack request wire gains an optional
   `top_models` list (version bump, `deny_unknown_fields` kept).
3. Add wire types, the PyO3 bindings in `crates/sase_core_py`, and Rust tests covering:
   - all five sizes;
   - alias chains and trails;
   - effort overrides;
   - `opus@max` and Fable dominance;
   - codex/grok `@large` = `@xlarge` resulting in `proceed`;
   - unknown provenance;
   - disabled providers (no candidates);
   - pipe-chain full and session budget spent (`fail_open`);
   - provider-absent-at-floor, for both `cross_provider` branches.
4. Land the sase-core change. Once landed, close `sase-1x3` with `sase bead close`,
   citing this phase. Do not hand-edit bead status.

## Phase incident-ledger-core — Escalation incident transitions and strand eligibility in sase-core

Work in sase-core, building on the shared module.

1. **Incident wire and transitions.** Each incident holds:
   - `incident_id`, `trigger`, and the episode key: `(session_id, trigger_class)` for
     question and plan triggers, where questions and plans share one class per session,
     or `(project, bead_id, stranded_since)` for strands;
   - `from_rung`, `to_rung`, `concrete`, `provider_switched`, and the policy digest;
   - `predecessor` and `successor` identities;
   - the stored boundary payload (questions JSON or plan path and tier);
   - `state`;
   - `outcome` (`resolved | forwarded | failed | fail_open | cancelled`) and the
     optional forward `category`;
   - timestamps.

   States run `reserved → launched → resolved | forwarded | failed | cancelled`, plus
   the terminal `fail_open`. Write pure transition functions that reject illegal or
   replayed transitions idempotently, keyed by `incident_id` plus the staged/launch
   identity, so a replay is a no-op rather than a second writer.

2. **Budget check.** A pure function answers whether an episode key already has an
   incident (one incident per episode). Lineage-bearing successors inherit the key, so
   renames and forks never reset it.
3. **Strand eligibility.**
   `strand_escalation_eligible(verdict, last_turn_facts, policy, ledger_view, now)`
   returns `eligible` or `skip { reason }`. An episode is eligible only if all of these
   hold:
   - its cause is in `strand_causes`;
   - the last-turn rank is below the strand floor;
   - it is not pinned-exempt;
   - it has no live owner, monitor, gate, staged handoff, auto-restart claim, or
     `recovery_in_flight`;
   - the verdict is a stranded **leaf** (never a blocked ancestor);
   - the episode started after the project's rollout cutoff;
   - the settle grace has passed;
   - the episode key is not already in the ledger.

   Never resurrect `stopped` episodes or kill/hijack outcomes.

4. Add bindings and Rust tests for transitions, replay, budget, and each eligibility
   skip reason.

## Phase floor-facts-config — Python facade, escalation config section, and floor facts

1. Add `src/sase/core/escalation_facade.py`: thin typed wrappers over the new bindings.
   There is no Python reimplementation (`decisions:rust-core-required`).
2. Add a permanent `escalation:` config section to `src/sase/default_config.yml`, with
   comments, plus `src/sase/config/sase.schema.json` and a typed accessor:
   - `floors: {question: "@xlarge", tale_plan: "@large", epic_plan: <decision>, strand: "@xlarge"}`.
     > [!decision] epic_plan_floor = xlarge Default `epic_plan: "@xlarge"`.
   - `ladder: ["@xsmall", "@small", "@medium", "@large", "@xlarge"]`;
   - `top_models: ["claude/claude-fable-*"]`;
   - `respect_pinned_models: true`;
   - `strand_causes: [kept, unclosed]`;
   - `strand_chop_enabled: false`;
   - `max_incidents_per_session: 1`.

   These are config fields, not feature flags (`sase_flags.md`). A `null` floor disables
   that trigger.

3. **Floor facts gatherer.** From an artifacts dir, read `agent_meta.json`
   (`llm_provider`, `model`, `reasoning_effort`, `model_alias`, `model_alias_trail`,
   `model_alias_origin`, `prompt_origin`, `pipe_depth`) and the session root's metadata.
   Resolve floor-alias candidates through the same path hijack uses
   (`src/sase/agent/hijack/config.py` `build_alias_candidates`, which is already
   provider-disable-aware). Build the policy input.
4. **Escalation lineage field.** Add the `escalation_lineage` agent-meta field
   (`{incident_id, trigger, from_rung, to_rung, predecessor}`) with writer and reader
   helpers. The ranking treats `to_rung` as the lineage rung.
5. **Pinned-model launch fact.** Have the real launch-metadata writer
   (`src/sase/macro/workflow_executor.py` and `workflow_executor_steps_prompt*.py`, fed
   by `LaunchSelection`) record whether the model came from an explicit concrete
   `%model:` directive, as distinct from a concrete default model. A session is pinned
   when its root has `prompt_origin: typed` and that fact. With `pinned_exemption` on,
   `respect_pinned_models` gates the exemption.
   > [!decision] pinned_exemption = no Skip the launch fact, drop
   > `respect_pinned_models`, and never exempt pinned sessions.
6. Switch the hijack Python adapter to pass `top_models` to the updated core. Move
   `sase-core-revision.txt` past the `rung-policy-core` commit (and past
   `incident-ledger-core` if that has landed), per `docs/rust_backend.md`.
7. Add tests:
   - the facade round-trip;
   - the config schema;
   - the facts gatherer over metadata written **through the real launch-metadata
     writer**, never hand-faked `agent_meta`;
   - hijack regression, extending `test_agent_hijack_core_escalation.py`.

   Update the config reference docs per `docs_writing.md`.

## Phase question-escalation — Stage-time escalation for sase questions

1. Add a shared conversion module, for example `src/sase/agent/escalation_stage.py`, for
   use by both front doors and the later CLI. Given an artifacts dir, a trigger, and a
   validated boundary payload, it:
   - gathers facts and asks the policy;
   - on `escalate`, reserves the incident (durable ledger under the SASE state home,
     written under a file lock through the core transitions) **before** writing the
     staged record;
   - builds a `pipe`-kind record (`build_pipe_staged_record`) whose fields are:
     - `prompt`: the successor prompt;
     - `model`: the concrete target;
     - `name_token: "esc"`;
     - `fresh: false`, so the `#fork:` transcript carries;
     - `pipe_depth`;
     - `escalation: {incident_id, trigger, from_rung, to_rung, provider_switched, predecessor, payload}`;
   - on `fail_open`, returns the reason so the caller stages the ordinary record with
     `escalation_unavailable: <reason>` in its payload.

   Writing the escalation record uses the caller's single staging reservation. It never
   takes a second handoff slot.

2. **Successor prompt.** The prompt states:
   - the trigger and the withheld boundary (the full questions JSON with options and
     copy metadata);
   - "take over the work";
   - the **consent boundary**: never grant yourself authority the user must give
     (secrets, spending, destructive or protected overwrites, physical actions, scope
     changes, preferences only Bryan holds); re-ask those immediately with
     `sase questions`, which succeeds at the floor;
   - prefer plan Decisions over questions;
   - re-ask or re-propose only if still needed;
   - you may finish the episode, or hand routine remaining work back down with
     `sase pipe`;
   - findings are not user answers.
3. In `src/sase/main/questions_command_handler.py`, call the conversion after
   `_validate_questions` succeeds and before `write_staged_handoff`. On escalation,
   print
   `Staged escalation to <to_rung> (below question floor). Finish with /sase_final.` and
   exit 0, so the agent's final reply stays honest at stage time.
4. Add `PLAN_CHAIN_ESCALATION_SUFFIX = "--esc"` in `src/sase/plan_chain.py`. Register it
   wherever `--mon` and `--gate` are canonical successor suffixes, and add it to
   `_RESERVED_PIPE_NAME_TOKENS` in `src/sase/main/pipe_handler.py`.
5. **Adoption.** `handle_staged_pipe_marker`
   (`src/sase/axe/run_agent_exec_pipe_handoff.py`) persists `payload.escalation` into
   the successor's `escalation_lineage` and moves the incident to `launched`. If
   adoption of an escalation pipe fails (provider gone, chain race, launch error), it
   falls back **in the same adopter** to the original questions adoption
   (`handle_staged_questions_marker`) with `escalation failed: <reason>` and marks the
   incident `failed`. Do this through `run_agent_exec_staged_adopters.py` and
   `run_agent_exec_staged_dispatch_replay.py` so a replay never launches twice and never
   loses the boundary.
6. **Outcomes.**
   - When a lineage-bearing agent stages a human-facing questions or plan handoff, the
     incident becomes `forwarded`. Add an optional `-F/--forward-category` option to
     `sase questions` (later reused by `sase plan propose`) with values `authority`,
     `secret`, `spending`, `destructive`, `physical`, `scope`, `preference`, and
     `other`. When absent, the category is `unspecified`.
   - When the successor's turn chain completes without one, the incident becomes
     `resolved`.

   Follow `cli_rules.md`.

7. **Asker rank.** Record the asker's rank facts and policy digest on every question
   gate record, both escalated and at-floor.
8. Add tests, extending `test_questions_command_staging.py` and the autonomy contract
   tests:
   - below-floor → exactly one successor and **no** human gate;
   - at-floor → unchanged;
   - fail-open reasons (no candidate, chain full, budget spent) → one ordinary gate with
     the reason;
   - `%auto` still never answers;
   - options and copy metadata survive;
   - crash after reservation, and launch-before-receipt replay → no second writer;
   - adoption failure → the original gate appears;
   - pinned exemption on and off.

## Phase plan-escalation — Stage-time escalation for sase plan propose

1. In `src/sase/main/plan_propose_handler.py`, call the shared conversion after
   `_validate_plan_text` succeeds, so an invalid plan still errors back to its author,
   and **before** `%auto` coverage handling, prettier formatting, archiving, bead
   association, and artifact-link derivation. The trigger is `tale_plan` or `epic_plan`
   from the authored tier, each with its own floor.
2. The escalation payload carries the draft path in the inherited workspace, the tier,
   and the bead association. The successor prompt tells it to:
   - review the draft against the task;
   - rewrite it freely;
   - validate it;
   - propose it with `sase plan propose`.

   The successor's proposal goes through normal validation, archive, custody, and
   approval, including `%auto` when the session has it. That is the point: today's
   auto-approved `@medium` epic plans now get an at-floor author. A carried draft keeps
   no stale review or format stamp; any stamp is recomputed when the successor proposes.

3. The successor (`--esc`) must not disturb plan-chain naming inside epic-land chains.
   Verify `_is_current_in_process_member` and plan-chain suffix handling in
   `src/sase/axe/run_agent_exec_staged_adopters.py`.
4. Record asker rank on plan gate records. The adoption fallback publishes the original
   plan through `handle_staged_plan_marker` with `escalation failed: <reason>`, which
   needs the archive step to run at fallback time.
5. Add tests:
   - a below-floor tale and a below-floor epic each produce one successor and no plan
     gate;
   - the draft is carried, and changed bytes re-validate;
   - `%auto` below the floor converts, and `%auto` at the floor auto-approves as today;
   - archive and custody stay intact on the successor's proposal;
   - fallback and replay safety.

## Phase escalation-chop — Escalation chop for incident reconciliation and stranded recovery

Clone the `epic_liveness` shape (`src/sase/scripts/sase_chop_epic_liveness.py`,
`_epic_liveness_state.py`, `src/sase/bead/recovery_submit.py`): a lock file, a pass work
budget, a 120 s settle grace, persisted cursors, at most one durable submission per
pass, and outcome counters. Register it in `src/sase/default_config.yml` beside
`epic_liveness`.

1. **Incident reconciliation (always on).** A `launched` incident whose successor
   reached a terminal FAILED, LOST, or STOPPED state without a terminal transition is
   marked `failed` or `cancelled`. Its withheld boundary is then published to the human
   with `escalation failed: <reason>` or `escalation stopped`. Publication is idempotent
   per incident.
2. **Stranded submissions** (only when `escalation.strand_chop_enabled`):
   - Arm a per-project rollout cutoff on first pass without launching, so the backlog is
     never swept.
   - Reduce stranded work through `src/sase/core/stranded_work_facade.py` and read the
     last turn's facts via `last_turn_artifact_dir`.
   - Ask `strand_escalation_eligible` and reserve the incident keyed
     `(project, bead_id, stranded_since)`.
   - Launch through a shared helper, for example
     `launch_strand_escalation(project, leaf_id, *, incident)`. It reuses
     `stranded_continue_prompt` (`src/sase/ace/tui/models/stranded_resolve.py`) with the
     concrete floor model, verified workspace custody, and `escalation_lineage`.
   - Recover the stranded leaf only.
3. **Already-escalated path.** An escalated run that strands again stays ⚐ STRANDED,
   with its incident `forwarded` and category `stranded`, so the human sees "already
   escalated to `<rung>`".
4. **wait_checks.** `src/sase/scripts/_chop_wait_checks_stranded.py` and its terminal
   counterpart hold a stranded alert while a ledgered attempt is `reserved` or
   `launched`. They restore it on launch failure, successor disappearance, or terminal
   failure.
5. Add tests, extending the `test_stranded_*.py` families:
   - settle grace is respected;
   - leaves only;
   - existing recovery owners are respected;
   - kill, hijack, and stop are never resurrected;
   - the cutoff excludes the backlog;
   - one submission per pass;
   - replay never double-launches;
   - the config-disabled chop submits nothing but still reconciles;
   - wait_checks hold and restore.

## Phase agents-tab-surfaces — Agents tab escalation chip and withheld-boundary routes

Read `tui.md` and `ace.md` (via `/sase_memory_read`) first.

1. Show an `⇧ ESCALATED → <rung>` chip on rows whose agent carries `escalation_lineage`,
   read from warm, already-loaded metadata with no new hot-path disk I/O.
2. Surface each `reserved` or `launched` question or plan incident as **escalated**,
   with the withheld boundary readable. Add two routes:
   - **Stop** stops the successor through the existing stop path; the chop's
     reconciliation then publishes the boundary as `escalation stopped`.
   - **Ask now** stops the successor and publishes the withheld gate immediately,
     marking the incident `cancelled`.

   Viewing never launches or mutates anything. Keep keymaps in
   `src/sase/default_config.yml` if any are added.

3. Show `escalation unavailable: <reason>` on fail-open gate cards.
4. Add visual snapshot and behaviour tests per `tui.md`.

## Phase stranded-modal-escalate — Manual Escalate action in the stranded-resolve modal

Read `tui.md` and `ace.md` first.

1. Extend `StrandedResolveChoice` (`src/sase/ace/tui/models/stranded_resolve.py`) with
   `escalate`, labelled `Escalate (<strand floor>)`, for **any** cause, the backlog
   included. Wire it in `src/sase/ace/tui/actions/_stranded_resolve_actions.py` to the
   chop's `launch_strand_escalation` helper. It reserves a ledger incident, so the chop
   never double-launches the same episode.
2. Disable the choice with a reason when the leaf already has an incident for this
   episode, the last turn is already at or above the floor, or no floor target exists.
3. Show "already escalated to `<rung>`" on re-stranded leaves.
4. Add modal tests and snapshots.

## Phase escalate-cli-skill — sase agent escalate CLI and /sase_escalate skill

Read `cli_rules.md` and `generated_skills.md` first.

1. Add `sase agent escalate` (joining the hijack family; bare `sase escalate` collides
   with the tool-run escalation block and release-steward escalation). It is a root-only
   voluntary escalation through the shared conversion module, with:
   - `-r/--reason` (required);
   - optional `-q/--questions <json>` or `-p/--plan <file>` boundary payload;
   - `--json`.

   It refuses at or above the top rung ("ask with `/sase_questions`") and stages through
   the single handoff reservation.

2. Add the skill source `src/sase/macros/skills/sase_escalate`. Cross-link it from the
   `sase_questions` and `sase_plan` skill sources. Amend the `sase_handoff` source's
   "only when the user asks" rule so it carves out host-configured escalation, which is
   policy and not an agent choice. There is no agent-settable `already_escalated` escape
   hatch. Do not deploy generated skills from an unlanded tree; deploy after land per
   `generated_skills.md`.
3. Add `escalate` under `agent` and `sase_escalate` to the deny lists in
   `src/sase/llm_provider/_claude_helper_guard.py`
   (`decisions:helpers-return-roots-declare`).
4. Add CLI help and parser tests, skill render tests, and helper-guard tests, and update
   the docs per `docs_writing.md`.

## Phase outcomes-report — Escalation outcomes report

1. Add a read-only report, for example `sase agent escalation list` (follow
   `cli_rules.md` default-`list` conventions), over the incident ledger. Per trigger and
   per window, it shows:
   - eligible incidents;
   - escalated vs fail-open (by reason);
   - resolved vs forwarded (by category);
   - failed and cancelled;
   - provider switches;
   - median time to a useful human notification;
   - duplicate launches prevented.

   Support `--json` and `--since`. Colour the output for readability.

2. Document the report and the reopen signal from the research: a forward rate of
   roughly 70% or more after a month means the policy should be revisited.
3. Add tests over synthetic ledgers.

## Memory

> [!decision] memory_decision_record In `outcomes-report`, write a `decisions:` strand
> ("Below-floor human boundaries escalate before a human") through `/sase_memory_write`.
> It states the claim, the rejected alternatives (voluntary skill, one-rung ladder,
> stage-time classifier), the cost, and the reopen condition (a forward rate of 70% or
> more).

> [!decision] memory_glossary_term In `escalate-cli-skill`, add a glossary strand
> distinguishing an **escalation floor** from the tool-run escalation block and from
> hijack Escalate, through `/sase_memory_write`.

## Follow-ups (not in this epic)

- A completion-time "would-be strand" intercept, as a latency optimization if the chop's
  lag annoys.
- Per-cause automatic recovery for crash-type strands, and a stage-time `human_only`
  fast path, both only if outcomes-report data justifies them.
- Mobile and Telegram (`sase-telegram`) rendering of escalated incidents.

## Verification

Each phase runs `just check` (the agent-default recipe;
`decisions:check-full-is-explicit`) in every repo it changes. sase-core phases run that
repo's checks per its `AGENTS.md`. Any sase phase that first consumes a newer sase-core
binding moves `sase-core-revision.txt` past that commit.
