---
tier: tale
size: small
title:
  Bootstrap the ^bob handoff chain — one fable-5 planner per subtask, implemented only
  after approval
goal: 'Each subtask of the Bob vault''s ^bob task ("Clean up and finish sase-bob!",
  ~/bob/sase.md) is planned by its own claude/claude-fable-5 planner and implemented
  only after Bryan approves that plan, with the chain advancing one subtask at a time
  through staged handoffs and ending with a self-perpetuating epic-landing handoff.

  '
decisions:
  subtask2_reuse:
    ask:
      Should the subtask-2 planner build on the approved dev_beads_lineage_rename plan
      instead of re-planning?
    default: true
    why:
      Its rename rule and surfaces are already approved; only its precondition predates
      beads-3..beads-f
    answer: true
  p3_launch:
    ask:
      Should subtask 2's final vehicle request the dev epic-planner launch via /sase_run
      instead of asking Bryan to?
    default: true
    why: Keeps the chain self-advancing; LaunchApproval preserves the approval gate
    answer: true
  bind_bob:
    ask:
      Should each chain agent bind itself to the ^bob task line with sase bob bind when
      a health check passes?
    default: true
    why: Dogfoods the loop beads-2 just built; skipped silently when unhealthy
    answer: true
proposed_by: bbugyi200.athena.1mx
proposed_with: claude/claude-fable-5
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-15 09:57:37
status: wip
---

# Bootstrap the ^bob handoff chain

## The task

`~/bob/sase.md`, anchor `^bob` — "Clean up and finish sase-bob!" — has three subtasks
(task reqs), plus a note that some work MAY need to wait for the `beads-2` epic:

1. Rename `bobs-org/bob-sase` to `bobs-org/sase-bob` and give it a "`sase--plugins`
   GitHub label" so it shows up in the TUI.
2. Fix the issue that caused `beads-*` bead names instead of `dev-*` bead names, and
   rename the old `beads-*` beads.
3. Plan the next epic, which must instruct its lander agent to use `/sase_handoff` to
   launch a new agent after landing its epic; that agent plans the following epic with
   the same lander instruction iff more epics are expected.

Bryan asked for each subtask's planning and implementation to be delegated through a
`/sase_handoff` chain, one subtask at a time, implementation only after he approves,
with every planner in the chain on the `claude/claude-fable-5` model. Coder/vehicle
models stay Bryan's choice at each approval gate; only planners are pinned.

## Context (verified 2026-12-15)

**Subtask 1.** The TUI plugin catalog is driven by the GitHub repository _topic_
`sase--plugin` (singular) — `SASE_PLUGIN_TOPIC` in
`src/sase/plugins/_github_source_gh.py`; sase-telegram, sase-github, sase-listen,
sase-spotify, and sase-research-artifacts carry it. The task's "`sase--plugins` GitHub
label" means adding that topic. `bobs-org/bob-sase` has no topics today. bob-sase is a
registered SASE project (tag `+bob-sase`, primary checkout
`~/projects/github/bobs-org/bob-sase/`); project registration lives in the
chezmoi-managed global sase config. The `beads-2` epic ("Bob → SASE agent loop, epic 1",
dev project) built this plugin; at authoring time `beads-2.land--code` and
`beads-2.land--plan` were RUNNING and the land triage schedules further bob-sase repair
work in a landing tale, so the subtask-1 planner must assess timing itself.

**Subtask 2.** Mostly already handled: the root cause was fixed by sase `6fddea8e51`
(`plan:202612/bead_store_prefix_first_mint.md`), and the rename is planned and
reviewer-approved in `plan:202612/dev_beads_lineage_rename.md` (decision
`actstat_prefix = true`). Its coder (`1ms.f0--code`) stopped cleanly at the precondition
on 2026-12-15 because `beads-1` and `beads-2` were in flight; that plan says it can be
relaunched later. New fact the approved plan predates: the beads-2 land triage minted
task beads `beads-3`..`beads-f` in the dev store on 2026-12-15, so the plan's migration
set ("every N with `events/streams/beads-<N>.jsonl`") now contains open task beads and
its "every root in the set is closed" precondition may not become true for weeks.
Remaining work = reassess, amend or supersede per `subtask2_reuse`, then execute once
safe.

**Subtask 3.** The next epic is epic 2 of the Bob → SASE loop (beads-2's description:
the reserved agent-request family is "ready for the dispatch epic"). This chain's epic
plans live in the **dev** project (`beads-2` ← `plan:202612/bob_sase_agent_identity.md`
in dev's plans sidecar), and a `sase pipe` successor stays in the current workspace and
project, so the epic planner cannot be a pipe from this (sase-project) chain — it must
be launched into the dev project with a `+dev`-tagged `sase run` prompt. Subtask 3 must
run strictly after subtask 2: an epic minted before the prefix migration would be named
`beads-N` and block the migration's precondition again.

Governing decisions: `decisions:handoffs-end-through-host-completion` and
`decisions:single-turn-agents` (every chain hop is a staged handoff adopted after host
completion — no agent ever waits for its own successor);
`decisions:helpers-return-roots-declare` and `decisions:host-owned-completion` (each
chain member is a root that finishes through `/sase_final`; commits/PRs are host-owned);
`decisions:gates-never-block` (outward `gh` mutations in subtask 1 and sidecar pushes in
subtask 2 run through gates whose follow-ups continue the chain). Subtask 2 execution
additionally stays governed by `decisions:machine-link-writes-off-primary` and
`decisions:agents-sync-publish-only`, inherited from the approved rename plan.

## Chain map

- **C0** — this tale's coder (model: Bryan's pick at approval). Verifies state, then
  stages the first handoff to P1. Changes no files.
- **P1** — subtask-1 planner, `claude/claude-fable-5`, piped `--fresh`. Proposes the
  repo-rename plan → Bryan approves → its vehicle implements; after the rename is
  verified landed, the final vehicle stages the pipe to P2.
- **P2** — subtask-2 planner, `claude/claude-fable-5`, piped `--fresh`. Reassesses the
  approved lineage-rename plan (per `subtask2_reuse`) → Bryan approves → execution
  (waiting on `beads-1`/`beads-2` closure via approval wait or `/sase_monitor`); after
  the migration is verified, the final vehicle requests the P3 launch per `p3_launch`.
- **P3** — subtask-3 epic planner, `claude/claude-fable-5`, launched into the dev
  project via `/sase_run` (LaunchApproval = Bryan's button). Proposes epic 2 with the
  self-perpetuating lander-handoff instruction; EpicApproval = Bryan.

> [!decision] bind_bob Each of C0/P1/P2/P3 first runs a quick `sase bob status` health
> check and, only when healthy, binds itself to the `^bob` task line with
> `sase bob bind`; any failure is skipped silently (one sentence in the final report).

## Steps for the coder (C0)

1. Re-verify the state above: `sase bead read beads-1 beads-2 -r "..."` and the
   `/sase_agents_status` skill. Nothing here blocks the pipe — P1 owns subtask-1 timing
   — but material deltas (e.g. beads-2 closed; landing tale proposed or landed; a
   lineage rename already executed) must be appended to the prompt as a short "State
   delta (from C0)" paragraph.
2. Apply `bind_bob` as described above.
3. Build the P1 prompt: copy **Prompt P1** below verbatim, replace every `<PLAN_REF>`
   with this plan's archived ref (the `plan:202612/....md` ref this tale was approved
   under, named on the plan bead / launch context), and append the state-delta paragraph
   if any.
4. Stage the handoff (expect **Staged**):

   ```bash
   sase pipe "<the built P1 prompt>" --fresh --model claude/claude-fable-5 \
     -n plan1 --reason "plan ^bob subtask 1 (sase-bob repo rename + sase--plugin topic)"
   ```

5. Finish through `/sase_final`. Do not wait for, or poll, the successor.

## Prompt P1 (verbatim, placeholders substituted by C0)

```text
You are the subtask-1 planner in the ^bob handoff chain. Governing plan: <PLAN_REF> —
read it first with: sase artifact read <PLAN_REF> "chain planner needs the governing
plan". Also read the ^bob anchor block in ~/bob/sase.md ("Clean up and finish
sase-bob!"). You run on claude/claude-fable-5.

Your job: author, validate, and propose (with your /sase_plan skill, then "sase plan
propose") the plan for subtask 1 ONLY: rename the GitHub repo bobs-org/bob-sase to
bobs-org/sase-bob and give it the GitHub repository topic sase--plugin so it appears in
the TUI plugin catalog. Key facts already verified, with sources, are in the governing
plan's Context: the catalog topic is sase--plugin (singular; SASE_PLUGIN_TOPIC in
src/sase/plugins/_github_source_gh.py) even though the vault task writes
"sase--plugins label"; bob-sase is a registered SASE project (tag +bob-sase, primary
checkout ~/projects/github/bobs-org/bob-sase/) whose registration lives in the
chezmoi-managed global sase config (open chezmoi with /sase_repo; see the "sase
project" CLI); GitHub renames leave redirects, but local clones, hidden sidecar clones,
chezmoi config, and plugin install state do not follow automatically; the beads-2 epic
built this plugin and its landing tale schedules more bob-sase repair work, so verify
live state (sase bead read beads-2; /sase_agents_status) and choose your own timing
precondition or approval wait.

Decide inside your plan, as reviewer decisions where the answer is reviewer-worthy:
whether internal names (Python package/dist name, plugin id, the "sase bob" command
mount, project key/tag/display name) rename too or only the repo + registration; how
gated gh mutations are sequenced (honor decisions:gates-never-block and
decisions:host-owned-completion); and which memory notes in the projects you touch
mention bob-sase and need corrections governed by /sase_memory_write.

HARD REQUIREMENT — chain continuation, one subtask at a time: your plan's final step,
owned by whichever vehicle verifies the landed rename (coder or gate follow-up), is to
stage the next handoff with the /sase_handoff skill: sase pipe with --fresh, --model
claude/claude-fable-5, reason "plan ^bob subtask 2 (beads lineage rename)", and a
prompt that is the governing plan <PLAN_REF>'s "Prompt P2" section copied verbatim with
every <PLAN_REF> placeholder already substituted. That pipe must not be staged before
subtask 1 is verifiably done. Implementation starts only after Bryan approves your plan
through the PlanApproval gate.
```

## Prompt P2 (verbatim; carried forward by P1's plan)

```text
You are the subtask-2 planner in the ^bob handoff chain. Governing plan: <PLAN_REF> —
read it with sase artifact read; also read the ^bob anchor block in ~/bob/sase.md. You
run on claude/claude-fable-5.

Subtask 2: fix the issue that caused beads-* bead names instead of dev-* names, and
rename the old beads-* beads. State when the chain was planned (re-verify ALL of it):
the root cause is already fixed (sase commit 6fddea8e51,
plan:202612/bead_store_prefix_first_mint.md); the rename is already planned AND
reviewer-approved as plan:202612/dev_beads_lineage_rename.md (actstat_prefix = true),
whose coder 1ms.f0--code stopped cleanly at its precondition on 2026-12-15 because
beads-1/beads-2 were in flight; and — new since that approval — the beads-2 land triage
minted task beads beads-3..beads-f in the dev store on 2026-12-15, so the approved
migration set now contains open task beads and the "every root in the set is closed"
precondition may not become true for weeks.

Per the governing plan's subtask2_reuse decision, build on the approved plan: author
and propose an amendment/supersession that keeps its rename rule and surfaces but fixes
the migration-set/precondition contradiction (for example: rename closed lineages plus
open task beads that have no live agents or running work named after them), rather than
re-planning from scratch — unless your re-verification contradicts the state above, in
which case say so in your plan. Read with audited reads: both plans above, beads-1,
beads-2, and a sample of beads-3..beads-f. Honor the approved plan's governing
decisions (decisions:machine-link-writes-off-primary,
decisions:agents-sync-publish-only, decisions:gates-never-block,
decisions:host-owned-completion). If beads-1/beads-2 are still open, your plan must say
how its executor waits (an approval "Wait for bead=..." or /sase_monitor sleep-recheck)
— never by ending a turn to wait.

HARD REQUIREMENT — chain continuation, one subtask at a time: after the migration has
landed and been verified, your plan's final vehicle launches the subtask-3 epic planner
per the governing plan's p3_launch decision: use the /sase_run skill to request a
"sase run" launch whose prompt is the governing plan's "Prompt P3 launch template"
code block copied exactly, with every placeholder substituted. The template's leading
project tag routes the planner into the dev project and its model directive pins
claude/claude-fable-5; LaunchApproval gives Bryan the approve button. Do not request
that launch before subtask 2 is verifiably done. Implementation starts only after
Bryan approves your plan through the PlanApproval gate.
```

## Prompt P3 launch template (copied exactly by subtask 2's final vehicle)

> [!decision] p3_launch With `p3_launch` on, subtask 2's final vehicle requests this
> launch itself through `/sase_run`; with it off, the chain instead ends subtask 2 with
> a report handing Bryan this template to launch when ready.

The leading `+dev` tag and the `%m` directive in this template are intentionally live at
launch time; that is why the template lives only here and is never embedded inside a
pipe prompt.

```text
+dev %m:claude/claude-fable-5 You are the subtask-3 epic planner in the ^bob handoff
chain. Governing plan (sase project): <PLAN_REF> — read it with sase artifact read;
also read the ^bob anchor block in ~/bob/sase.md. Subtask 3: plan the next epic of the
Bob -> SASE agent loop (epic 2 — the previous epic's description says the reserved
agent-request family is "ready for the dispatch epic"). First read, with audited
reads: the previous epic bead (beads-2, or dev-2 after the lineage rename), its plan
plan:202612/bob_sase_agent_identity.md, the research.9e linked report on the
post-epic-1 roadmap in this project's research sidecar, and the design ref note
ref/chat/bob_task_agent_delegation in the ~/bob vault. Then author the epic plan with
your /sase_plan skill and propose it with "sase plan propose"; EpicApproval is Bryan's
gate. HARD REQUIREMENT the epic plan must state: after the epic lands, its lander
agent uses the /sase_handoff skill to stage a fresh-context successor on
claude/claude-fable-5 that plans the NEXT epic of this chain if and only if more epics
are expected per the roadmap, carrying this same lander instruction forward into that
next epic plan; when no further epics are expected, the lander instead ends with a
closing report to Bryan and the chain ends.
```

## Verification

- C0: the `sase pipe` command reports **Staged**; C0 then finishes through `/sase_final`
  without polling the successor.
- This tale changes no file in any repository; every file change in the chain lands only
  through a later plan Bryan has approved (PlanApproval/EpicApproval) or a gate he has
  accepted.
- Chain-level: subtasks complete strictly in order 1 → 2 → 3; the `^bob` checkboxes in
  the vault stay Bryan's to tick.
