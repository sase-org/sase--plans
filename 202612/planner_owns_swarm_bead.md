---
tier: tale
title: Bind a planning swarm's Bob bead to its planner
goal:
  When `#research_swarm(plan=true)` runs a Bob task, `.plan` owns the task's bead from
  launch through the approved tale or epic, so the bead closes when the work is
  delivered instead of when the report is published.
size: medium
decisions:
  no_plan_result:
    ask:
      When the report recommends not building, should the planner's return count as
      delivered work?
    choices:
      done: The card lands in Review and cites the report
      declined: The card lands in Declined with the report's reason
    default: done
    why: The research was delivered and "don't build" is an answer worth reviewing
    answer: done
proposed_by: bbugyi200.athena.sase-23g--review
proposed_with: codex/gpt-6.3-astra
bead: sase-23g
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 16:26:58
status: wip
---

- **BEAD:**
  [sase-23g](https://github.com/sase-org/sase--beads/blob/main/pages/sase-23g/README.md)

# Bind A Planning Swarm's Bob Bead To Its Planner

## Problem

`#research_swarm(plan=true)` launched for a Bob task binds the task's `bob` bead to the
consolidator, `research.<slug>.final`. The planner, `research.<slug>.plan`, is unbound.
Without a planner that is right. With one, it splits the plan from the task.

Observed on `bob-cli-13n` (2026-12-22), which ran with a planner and a linker:

- `.linker` recorded the return and closed the bead `done` at 15:37, when the report was
  published. The Bob card went to Review with nothing implemented.
- `.plan` had no `bead_id` in `agent_meta.json`, so its approved epic became the
  unrelated top-level `bob-cli-13o`. A normal plan-mode bead gets a child epic
  (`bob-cli-13m` got `bob-cli-13m.1`), which drives `Epic · k/n` progress and the
  delegated parent close.

## Target behavior

| Swarm for a bead                | Bead owner | Who returns and closes                                                           |
| ------------------------------- | ---------- | -------------------------------------------------------------------------------- |
| no planner, no linker           | `.final`   | `.final` (unchanged)                                                             |
| no planner, linker              | `.final`   | `.linker` (unchanged)                                                            |
| planner, with or without linker | `.plan`    | approved tale coder, epic land agent, or `.plan` itself when it proposes no plan |

For launches through `sase bead work`, the owner is the `%id(..., bead=<id>)` member,
the bead's assignee, and the only member with `SASE_BEAD_ID`. Hand-launched claims bind
through `agent_meta.json` instead (section 3). Swarms that never take a bead keep their
existing macro prompts.

The rest of the chain already works once `.plan` is bound: `sase plan propose` nests an
epic under the proposer's bead, and a gate-launched coder inherits `bead_id` from its
predecessor. A scratch prototype that changed only the macro template compiled through
the current host with `.plan` as the single bound member, so the host's `task_dispatch`
contract does not change.

Governing decisions:

- `decisions:handoffs-end-through-host-completion`: the host carries the planner's bead
  binding across plan approval. Prompts only state the return step.
- `decisions:host-owned-completion`: a coder closes with the host commit. A no-plan exit
  with no edits uses `sase bead close` after the return, then `/sase_final`.
- `decisions:rust-core-required`: no shared domain rule changes, so `sase-core` is
  untouched.

Land all three repositories in one turn. A new macro with an old sase-bob would harvest
planning swarms as `ended without a return`.

## 1. sase-research-artifacts: the macro binds the planner

Open it with `sase repo open sase-research-artifacts` and read its `AGENTS.md`. Never
mention Bob in this repo; `tests/test_no_bob_dependency.py` enforces that.

In `src/sase_research_artifacts/xprompts/research_swarm.md`:

- **Binding.** When `bead_id and plan`, render the lead as a plain member,
  `%id(!final, clan=<clan>)`. Move both the `%clan(<clan>, tribe=research, summary=…)`
  declaration (same `RESEARCH TASK <bead_id>` summary) and
  `%id(!<clan>.plan, bead=<bead_id>)` to the planner segment. They move together because
  the host requires the bound member to declare the clan. Keep today's rendering
  byte-for-byte when either input is unset.
- **Lead and linker delivery sections.** With a planner, neither is bound. Both say that
  `<clan>.plan` owns the bead, and that they must not record a return on it or close it.
  The lead still registers its report; the linker still publishes and registers
  `<name>.md`. The registration step's reason text must name the right consumers.
- **New planner section, `## Bead delivery`**, placed after `#research/plan` so it is
  read with that contract:
  - Keep the bead open (`bead_action: "keep"`) while proposing.
  - Tale: the plan's last step records `sase bead return <bead_id>` and closes the bead
    through the coder's `/sase_final` with `bead_action: "close"`. The approved coder
    inherits the bead.
  - Epic: the plan tells the land agent to record `sase bead return <bead_id>` before it
    closes the child epic.
  - Both returns also cite the lead's report by its `research:` label.
  - No plan (the go/no-go exit): record the `-o done` return, citing the report's
    registered `file:explicit:<id>` ref and `research:` label exactly as listed in the
    wait records, then use `sase bead close <bead_id> --note "<summary>"`. The linker
    may not have published `<name>.md` yet, so never cite that path unless it is the
    record that was read. Keep the bead open if handing off a question.
  - Missing or ambiguous report: record no `done` return and leave the bead open.
- Update the `bead_id` and `plan` input descriptions.

> [!decision] no_plan_result = declined Use `-o declined` with the report's reason as
> the summary in both plugin contracts. Keep the default `done` close resolution.
> `_map_plan` checks `closed_done` before mapping the return outcome to Declined.

Update `docs/macros.md` (the `bead_id` and `plan` rows, the bead paragraph under the
table, roster item 10, and the handoff-contract paragraph) and the README's planner
text.

Tests:

- `tests/test_macro_loading.py`: rewrite
  `test_research_swarm_bead_id_plan_and_linker_register_once` and
  `test_research_swarm_bead_id_plan_true_alone_closes_on_lead` for the new owner. Assert
  exactly one bound payload, exactly one `%clan(`, no `sase bead return` or
  `sase bead close` in the lead or linker, and both present in the planner. Check
  authored instructions only. The host copies the same fenced bead description,
  including its return example, into every segment that takes the brief.
- `tests/test_bead_swarm_launch.py`: the `image=true, plan=true` case expects
  `<clan>.plan` as `plan.lead_name` and sole clan declarer. Wait edges stay the same.
  Add a `linker=true` case without a planner that still binds `.final`.

## 2. sase: relaunch tolerance and launch metadata

- In `src/sase/bead/cli_work_task.py`, `_research_task_work_slots`, allow the old
  `<clan>.final` assignee across the other slots when the new owner is `<clan>.plan` and
  both names are declared. Otherwise preserve today's checks. Registered siblings can
  currently block that retry in `_resolve_assignee_conflict`. Exclude each slot's own
  owner from `allowed_bead_assignees` because the sibling shortcut bypasses the
  live-retry check. Keep foreign assignees and unrelated bead associations blocked.
  Don't transfer ownership on a partial retry that preserves a live old publisher, bound
  lead or unbound planner. Leave the old assignment intact until safe to relaunch.
- Keep the field name `ResearchPromptPlan.lead_name`; the plugin's tests read it.
  Document it as the bead-bound member. Fix the docstring in `work_env.py`
  (`research_task_work_segment_env`) and the comments and error text in
  `work_sase_swarm.py` that say only a lead or `.final` can be bound.
- `tests/test_bead/test_work_sase_swarm.py`: add a fixture macro whose planner is bound
  when `plan=true`. Assert the compiled owner, the saved assignee, that only the
  planner's segment gets `SASE_BEAD_ID`, and that a retry from `.final` succeeds with a
  registered, finished sibling (an assignee alone misses the conflict). Cover a live old
  owner and foreign owner, and update the two `exactly one lead` diagnostics.
- `tests/test_bead/test_work_sase_swarm_real_plugin.py`: expect `.plan`. Skip, in the
  file's existing style, only for a known older plugin. Never infer a skip from
  observing the wrong owner in the launch under test.
- `docs/reference/work-units/bead-work.md`, "Task launches": say which member owns the
  bead. Also correct item 2: `launch_task_bead_work` now refuses a `mode=research` bead
  with no block instead of launching it.
- `docs/reference/macros/fields.md`, `task_dispatch`: state that exactly one member
  binds the bead and declares the clan, and that it should be the planner when
  `plan_arg` is on. Follow the `docs_writing.md` memory note.

### Make the planner visible before the first hand-launched claim

`prepare_clan_launches` in `src/sase/agent/multi_prompt_launch_plan.py` resolves all
`planned_names_by_slot` before spawning any member. Pass the resolved member names of
each newly declared macro swarm's own clan to its members via an optional field on
`ClanMembershipPlan`. `spawn_segments_into` has `segment_swarm_macros` to scope this to
macro swarms. Carry it through the codec in `clan_membership.py`, `_add_clan_metadata`
in `axe/run_agent_directive_metadata_build.py` and the
`run_agent_directive_metadata_preserved.py` / `preserved_clan_membership_plan` refresh
path. This is launch metadata only. Keep ownership policy in the plugins. Leave old
payloads and join-only launches valid, and never treat a partial list of joiners as the
full clan. Test an early researcher, two separate swarms in one launch, and a wait
refresh in the parallel-agent-session launch and metadata tests.

## 3. sase-bob: harvest and claims follow the planner

Open it with `sase repo open sase-bob`.

### Who owns the bead

- `enforcement.py`: add `research_planner_name(bead_id)` (`research.<slug>.plan`), and
  make `research_clan_from_lead` accept `.plan` as well as `.final`.
- `ledger/rows.py`: add a `Request` property that is true for a research request whose
  block asked for a planner: `mode == "research"`, a `sase_block_digest`, and an
  effective size of `BOB_PLAN_SIZE`. `block_size` already stores that size exactly when
  the block plans, so no migration is needed. Test the equivalence. Update the
  `lead_agent` comment to "the bead-owning swarm member".
- Use one helper for the default owner in `_research_lead_for`,
  `_evaluate_waiting_grants`, and `reactions._worker_live`. Order: `bead.assignee`, then
  `request.lead_agent`, then `.plan` or `.final` by the property. Use the persisted
  request size only as a fallback. An old launch assigned to `.final` stays on today's
  research mapping. The batch evaluator's `issues()` rows omit assignees, so use the
  ledger fallback there when no bead record is available.

### Harvest

The ledger mode stays `research` for output stores, exposure, and per-role models. In
`_map_note` route planner-owned research to `_map_plan` with a research-stage check. All
other research keeps `_map_research`. Make `_worker_agent_for` use the resolved research
owner for session and gate lookups. Reuse `_map_plan`'s validated issue tree and named
host completion. An unreadable tree is inconclusive. Passing `issue_rows` alone would
suppress the host lookup because that parameter currently signals a direct-mode upgrade.

1. **Plan stage takes priority.** Follow the existing plan path for a child epic, a
   closed sponsor, a settled lead, or evidence the planner has taken over. That includes
   an active planner, a gate, failure, settlement, a later `latest_turn` (including a
   queued coder), or a handoff outcome such as `gated`, `monitored`, `gate_answered` or
   `plan_committed`. Even with a missing lead, these can never revert to research.
   Preserve the pending-gate fallback on a named session miss, recovery holds, and the
   child-epic path when the original worker no longer matches. Use
   `_host().lookup(owner)` for session facts and recovery. Publication is independent,
   so no publisher verdict or `report_artifact` is needed for Review.
2. **Initial research stage.** While the lead is still outstanding, show research
   progress if the planner hasn't appeared or its initial turn is waiting on
   `<clan>.final`. A bare `unknown` or `waiting=True` alone cannot identify that wait.
   Use the current root's dependency in `waiting.json` (`waiting_for` or the pinned wait
   record) when needed. A slot-only wait or a later turn stays with `_map_plan`. Leave
   ambiguous observations inconclusive. In Bob, filter `lookup_research_clan` to the
   lead and researchers. Its `researchers` map also contains `.plan`, `.image` and
   `.audio`. Exclude those and the linker from status, facts and notification IDs. With
   an unsettled lead and no linker the existing `map_research_note` already maps
   questions, lead failure, running work, researcher failure before lead start, and
   Checking. Reuse that logic and the existing write safeguards. Never infer delivery or
   a missing return from the lead settling.

For an early macro claim, `worker_run` records the first caller, often a researcher.
Check initial research progress before `_map_plan`'s unmatched-worker early return. Once
the planner binds, `_agent_matches_generation` can match its stamped bead ID. Keep the
guard against recycled names and never use an unrelated planner's completion as delivery
proof.

### Bead text

`draft.py`: for a planning swarm, `_research_delivery_instructions` says that `.plan`
owns the bead and that `.final` and `.linker` register or publish without returning or
closing. It then includes `_plan_delivery_instructions()` and the no-plan exit. Drop the
"missing registration is Failed" line for planning swarms, because it no longer applies.
Dispatch and redo drafts take the flag from the new `Request` property. A claim usually
has no block, so it takes the flag from the swarm owner it resolved.

### `#bob(...)` and `/bob_claim` inside a hand-launched swarm

- `fanout.py`: add `PLANNER_SUFFIX`, `planner_of`, and a `planner` role. `decide` binds
  `.plan` when the swarm has one, else `.final`.
- Resolve the owner before any claim mutation from the launch membership in section 2.
  The exact `<clan>.plan` member counts even before the agent index sees it. Share this
  rule between `claim.py` and both `fanout.decide` calls in `macro_steps.py` (unenforced
  and off-writer). When metadata predates the member list, use the planner itself or a
  matching `agents.lookup("<clan>.plan")`. Check clan generation from the agent
  metadata, since lookup includes dead and dismissed agents. A stale match cannot
  establish ownership. If the fallback lookup is unavailable, refuse claims with
  `agent_lookup_unavailable` and keep the legacy bind path fail-open.
- `claim.py`: the owner becomes the target worker, assignee, and stored `lead_agent`.
  With a planner, `.final` and `.linker` do not own the bead and get no delivery
  instructions; the planner gets the plan-mode ones plus the no-plan exit. Claiming for
  a planning swarm needs the same prerequisites as dispatch. Reuse the checks in
  `sase_block.py` for both modes, enforcement, research lookup and delegated parent
  close. For a blockless claim, use the union of `MODE_STORES["research"]` and
  `MODE_STORES["plan"]` for visibility and exposure checks before attaching. Research
  alone omits `plans` and `primary`. Preserve block-derived checks and refuse
  conflicting recipes before a different member can bind. Keep `research_swarm_non_lead`
  and name the owner in its message.
- **Launch race.** A researcher can still reserve early and show Running. Store `.plan`
  from the first reservation, including the draft and all replay paths. `.final` can
  start with zero researchers before `.plan` starts. A later reassignment cannot repair
  its prompt or undo `bind_turn_bead`, and `assign_in_progress_in_store` rejects a
  change of in-progress assignee. Keep those protections. Never transfer an existing
  active claim between owners. Check both names for `active_request_for_lead` conflicts
  so a second task cannot attach to the same swarm under the other name.

### Docs and skill

Update `docs/macro.md` (fan-out rules), `docs/dispatch.md` (planning-swarm delivery and
Plan requests), `docs/commands.md`, the README's bind sentence, and
`src/bob_sase/skills/bob_claim.md` (the non-lead rule and a planning-swarm contract
bullet). Do not deploy the skill from this turn: the `generated_skills.md` memory note
requires the source to land first. Say in the final response that `sase skill init`
should run after landing.

### Tests

- `tests/test_enforcement.py`: naming helpers and research-stage filtering.
- `tests/test_harvest.py`, for a planning swarm:
  - Running while researchers work and the planner waits on the lead, including an early
    claim before the planner stamps its bead ID,
  - researcher question with its notification ID, lead failure, and a failed researcher
    before lead start,
  - absent or unknown lead with a later queued coder, monitor, answered gate or
    commit-only plan follows plan mode even if a companion is running or failed,
  - the lead and linker settle while the bead is open: not `failed` and not `review`;
  - plan gate → `needs_you` with the plan-approval reason;
  - a child epic shows `Epic · k/n`, then Review after the delegated close;
  - a tale return and close → Review, with no false-review trip;
  - a no-plan return with evidence and a done close → Review for `done` or Declined for
    `declined`, consistent with the chosen prompt,
  - a settled planner with no return → `failed`;
  - a bead assigned to `.final` with `plan=true` keeps the old research mapping.
- `tests/test_launch_and_fanout.py`, `tests/test_claim.py`, `tests/test_macro_steps.py`:
  start with an empty planner index and either a researcher or a solo `.final`. Assert
  one claim for `.plan`, then only the planner binds and receives delivery instructions
  on replay. Cover no planner, stale generation, unavailable lookup, both legacy bind
  paths, disabled plan mode, and blocked plan/primary exposure without writes.
- `tests/test_draft.py`: planning-swarm bead text for dispatch, redo and claim.
- `tests/e2e/real_sase_blocks.py`: assert `compiled.swarm_plan.lead_name` in
  `_compile_proof` for `planning_swarm` (`.plan`) and `swarm` (`.final`). The sandbox
  records submission without starting a worker. Test the persisted assignee in the host
  launch tests in section 2.

## Verification

1. Run `just fix`, then `sase tool run check` in sase. Run `sase tool run check` in each
   linked repo. Run the linked repos' checks in parallel only if the host has capacity.
2. Run the plugin's `tests/test_bead_swarm_launch.py` and sase's real-plugin test
   against these checkouts so neither passes by being skipped. Also feed the host's
   captured first-member metadata from a hand-launched planning swarm to Bob's claim
   harness before seeding any planner lookup. Verify the initial assignment, draft and
   planner replay agree. Use fakes for the vault and spawning. Report any test that was
   skipped.
3. Run `just e2e` in sase-bob if a debug `bob` is available through `BOB_E2E_BIN`;
   otherwise say it was not run.
4. Compile `#research_swarm(plan=true)`, `(plan=true, image=true)`, `(linker=true)`, and
   the bare macro for one task ID. Confirm the owner column of the table above.

## Out of scope

- Reopening `bob-cli-13n` or moving `bob-cli-13o` under it.
- Making the planner wait for the linker, or publication wait for the plan.

## Finish

Bead `sase-23g` sponsors this tale, and the approved coder inherits it.

1. Record the return before closing. The host commits after the turn ends, so cite this
   tale's plan ref rather than a commit SHA:
   `sase bead return sase-23g -o done -s "<one line>" -v "<how Bryan checks it>" -e <plan ref>`.
   A good check is to dispatch a Bob task with `#research_swarm(plan=true)` and confirm
   that its bead's assignee is `research.<slug>.plan`.
2. Finish through `/sase_final`. Give all three repositories a `commit` decision, with
   `bead_action: "close"` on the sase repository only.
