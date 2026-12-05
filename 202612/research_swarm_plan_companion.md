---
tier: tale
title: Research swarm plan companion (plan=true and research.<id>.plan)
goal: An opt-in plan=true on
size: medium
decisions:
  lead_verdict_nudge:
    ask:
      With plan=true, should the lead be asked to state its verdict plainly and default
      every open question?
    default: true
    why:
      The report rates A11 low risk; it gives the planner a clean go/no-go and decision
      defaults
    answer: true
  plugin_agents_md:
    ask:
      Should the plugin's AGENTS.md macro list name `#research/plan` (and the missing
      `#research/audio`)?
    default: true
    why: It is the plugin's hand-written inventory, not a SASE memory note
    answer: true
proposed_by: bbugyi200.athena.1k5
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-05 08:25:07
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                   | Why                                                                |
| ------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| derives-from | [research:202612/research_swarm_plan_companion/research_swarm_plan_companion__final.md][1] | Implements the consolidated plan-companion recommendation (A1-A11) |

[1]:
  https://github.com/sase-org/sase--research/blob/main/202612/research_swarm_plan_companion/research_swarm_plan_companion__final.md

<!-- sase:links:end -->

# Plan: `research.<id>.plan` companion and `plan=true` for `#research_swarm`

## Goal

Automate the hand-typed follow-up planner the user launches after most research swarms
(`#plan %m:@xlarge %w:research.<id>.final` plus a restated prompt). Add an opt-in
`plan=true` input to `#research_swarm` that launches one extra clan member,
`research.<id>.plan`, which waits only on the lead, reads the lead's registered report,
and proposes an implementation plan through the normal `#plan` → `sase plan propose` →
plan-gate lifecycle. Extract the planner's instructions into a reusable standalone
companion macro, `#research/plan`.

This implements the requirements of the consolidated research report
`research:202612/research_swarm_plan_companion/research_swarm_plan_companion__final.md`
(read it with `sase artifact read` before starting; its "Planner contract" and
"Requirement adjustments" sections are the spec). The user has approved all of its
requirements (A1–A11); deviations below are called out explicitly.

## Where the work happens

All changes are in the linked **`sase-research-artifacts`** plugin repo. Open it with
`/sase_repo` (`sase repo open sase-research-artifacts -r "<why>"`) and work only in the
path it prints. Read that repo's `AGENTS.md` first. **No change to the sase repo or
sase-core** (macro composition, not shared backend logic — consistent with
`decisions:rust-core-required`). Lifecycle constraints the planner prompt must respect
come from `decisions:single-turn-agents`,
`decisions:handoffs-end-through-host-completion`, `decisions:gates-never-block`, and
`decisions:helpers-return-roots-declare`; deferring `plan_prompt`/`plan_auto` follows
`decisions:corpus-before-mechanism`.

Files to change (all paths relative to the plugin repo root):

- `src/sase_research_artifacts/xprompts/research_swarm.md`
- `src/sase_research_artifacts/xprompts/research_plan.md` (new)
- `src/sase_research_artifacts/default_config.yml`
- `tests/test_macro_loading.py`, `tests/test_wheel_contract.py`, `tests/wheel_smoke.py`,
  `tests/test_default_config.py` (only if an assertion needs it)
- `docs/macros.md`, `docs/configuration.md`, `README.md`, and (per `plugin_agents_md`)
  `AGENTS.md`

## Verified facts this plan relies on

- `research_swarm.md` today: inputs end with `audio_edition`; local macros `_queue`
  (`%q(<runners>|1.5x, w=0.25[, priority=N])`) and `_report_records` (a `{% raw %}`
  deferred loop over `wait.artifacts` filtered to `research:` markdown labels).
  `run_linker = linker or run_visual or audio`; `lead_report` is `<name>__final.md` when
  `run_linker`, else `<name>.md`. The lead's "Do not create `<name>/<name>.md`" note
  **and** its `sase artifact create` registration step (step 5) both sit inside one
  `{%- if run_linker %}` block. The audio segment is currently the last segment (no
  trailing `---`).
- Queue weight rides into gate turns (`_GATE_INHERITED_METADATA_FIELDS` in sase
  `src/sase/gate_turn/member.py` includes `queue_weight`/`queue_weight_explicit`) and
  re-exec preservation (`src/sase/axe/run_agent_directive_metadata_preserved.py`). Queue
  **capacity** is not inherited by either path.
- The sase `#plan` built-in (`src/sase/default_config.yml`) is a short instruction to
  use `/sase_plan`, validate, and `sase plan propose` before making file changes.
- Plan `links:` frontmatter (`ref`/`relation`/`description` rows) is consumed by the
  proposal inlet into durable artifact links; `derives-from` to a `research:` ref is a
  supported relation (sase `tests/test_plan_command_handler_metadata.py`).
- Deferred runtime names (`wait.artifacts`) inside a macro body must be wrapped in
  `{% raw %}…{% endraw %}`; they render in the launch-time top-level pass, where inline
  code spans are literal (the plugin test
  `test_research_macros_keep_deferred_jinja_out_of_inline_code` enforces this for every
  research macro).
- `CHANGELOG.md` is generated by release-please — do **not** hand-edit it (deviation
  from the report's "CHANGELOG" housekeeping item; the conventional commit message is
  what feeds it).

## Implementation

### 1. New inputs on `#research_swarm` (A1, A5)

Append after `audio_edition` (preserves positional bindings):

```yaml
- name: plan
  type: bool
  default: false
  description:
    After the lead researcher finishes, launch `<clan>.plan`, which reads the lead's
    registered report and proposes an implementation plan for your review through
    `#research/plan`. Runs alongside the image, audio, and linker agents and never
    implies them.
- name: plan_model
  type: model
  default: "@xlarge"
  description:
    Model alias or provider model for the `<clan>.plan` agent. Supplying it alone never
    launches the planner.
```

Also update the macro's top-level `description:` to mention the optional planning agent.
`plan_model` defaults to a literal `@xlarge`, never to `lead_model`.

### 2. `_plan_queue` local macro (A4)

Add next to `_queue`, with a description stating why it differs (the planner can become
a plan → coder session, and weight is inherited into the gate and re-execs, so it must
claim the default 1.0 weight):

```text
%q({% if runners is not none %}{{ runners }}{% else %}1.5x{% endif %}{% if priority is not none %}, priority={{ priority }}{% endif %})
```

Same capacity/priority plumbing as `_queue`, no `w=` at all (so `queue_weight_explicit`
stays false and the default weight 1.0 applies). Confirm with `plan_typed_launch_units`
that `%q(1.5x)` and `%q(N, priority=P)` parse; if the bare multiplier form is rejected,
use the nearest valid spelling that still omits the weight.

### 3. Lead segment: split the registration guard (A3, A11)

Rewrite the `{%- if run_linker %}` block after step 4 as two independent guards:

- The "Do not create `<name>/<name>.md` … the linker agent `research.{@1}.linker`
  publishes it" paragraph stays under `{%- if run_linker %}` only.
- Step 5 (register the consolidated report with
  `sase artifact create -p … -l "research:<repo-relative-report-path>"`) moves under
  `{%- if run_linker or plan %}`. Reword "so the linker agent … can find it" to name
  exactly the enabled consumers: the linker agent `research.{@1}.linker` and/or the
  planning agent `research.{@1}.plan`. The example label must use `{{ lead_report }}`
  (`research:202609/<name>/<name>__final.md` with a linker,
  `research:202609/<name>/<name>.md` without) instead of the hard-coded `__final.md`.
  Keep "Register only the consolidated report", "do not pass `--move`", and the
  "registration failure means not fully complete" sentence.

Never widen the whole existing block to `run_linker or plan` — that would tell a
no-linker lead both to create and not to create `<name>.md`.

> [!decision] lead_verdict_nudge Under `{% if plan %}` only, add one sentence to the
> lead's prompt (near the research request, before "Steps:"), e.g.: "A planning agent,
> `research.{@1}.plan`, will turn your report into an implementation plan, so state your
> verdict (build, don't build, or not yet) plainly and give every open question a
> recommended default." Researcher segments never get it. If declined, skip this step
> entirely.

`plan=false` (or omitted) must leave every segment byte-identical to today's expansion;
watch Jinja whitespace control (`{%-`) carefully around the new guards.

### 4. New final planner segment (A2, A4, A6)

Add a trailing `---` after the audio segment, then the planner segment as the **last**
segment (so full fan-out order stays researchers, final, image, linker, audio, plan):

```text
%if(should_run={{ plan }}) %id(plan, clan=research.{@1}) %m:{{ plan_model }}
%wait:research.{@1}.final #_plan_queue

You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.{@1}.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context only; it has already been researched):

{{ prompt }}

#research/plan
```

Rules for this segment:

- Waits **only** on `research.{@1}.final`: never on `.linker`, `.image`, or `.audio`,
  never on the swarm's inbound `wait=` value, and no `#fork`. No other segment acquires
  a wait on `.plan`, and `plan` does not feed `run_linker`/`run_visual`.
- No `%clan(` declaration (membership comes from `%id(plan, clan=research.{@1})`).
- Does **not** include `#_report_records` itself: `#research/plan` owns its deferred
  records listing (see step 5), so the listing appears exactly once.
- Never hardcode a project; the call-site `+project` tag already applies to every
  generated segment, so the planner (and its coder) run in the researched project.

### 5. New standalone companion macro `#research/plan` (A6, A7, A8)

Create `src/sase_research_artifacts/xprompts/research_plan.md` with frontmatter
`name: research/plan`, a one-line `description:`, and **no inputs**. It works both from
the swarm segment and standalone, in two documented modes:

- **Explicit ref:** the prompt carries an `@research:` reference → use exactly that
  report.
- **Waited lead:** the agent was launched with `%wait:` on a swarm lead (the swarm
  segment, or a standalone `%w:research.<id>.final #research/plan %m:@xlarge` typed
  before the lead finishes). The macro contains its own `{% raw %}`-deferred listing of
  the awaited agents' registered research reports (same loop shape and field list as
  `_report_records`; keep every deferred `{{ … }}` outside inline code spans).

Call-out (deviation from the report's sketch): the report put `#_report_records` in the
swarm segment and gave `#research/plan` only an explicit-ref mode plus "the swarm's
record". Owning the listing inside `#research/plan` makes the standalone
`%w:research.<id>.final #research/plan` one-liner work too — the exact manual flow the
user types today, often before the report name is known — at no cost to the swarm path.

The body states the planner contract from the report, in order:

1. **Find exactly one report.** Explicit `@research:` ref wins. Otherwise select from
   the listed records: a label of the form `research:<YYYYMM>/<name>/<name>__final.md`;
   if there is none, a label `research:<YYYYMM>/<name>/<name>.md`. Researcher drafts
   (`__<suffix>.md` other than `__final`) are never candidates. Zero or several
   candidates → stop and report the input failure; never glob for the newest report,
   synthesize from memory, or read a neighboring report. Read it with
   `sase artifact read` (canonical `research:` label; fall back to the record's `ref`
   `file:` snapshot if the label does not resolve from this project). Take
   `<YYYYMM>/<name>/` from the label, never from the current date. Read `__final.md`
   even if the published `<name>.md` appears mid-run. Never use another agent's absolute
   `source_path` as an edit target. Do not read researcher drafts or chat transcripts.
2. **The research is finished.** Do not repeat it or write another report; write nothing
   into the research sidecar.
3. **Go / no-go.** If the verdict is "don't build", "not yet", or blocked outside this
   repo, propose no plan: end with a short explanation citing the report. Use
   `/sase_questions` only when a single answer would unblock a plan. State explicitly
   that this exit overrides the `#plan` instructions that follow.
4. **Requirements.** Adopt the recommended solution and its called-out requirement
   adjustments as the baseline without relitigating them; verify load-bearing claims
   against the code, and where code contradicts the report follow the code and say so in
   the plan. Never claim the user reviewed a report generated after launch.
5. **Open questions become plan `decisions:`**, report recommendation (or a defended
   default) as default, most important first; ask now only when the answer changes tier,
   phase graph, or architecture.
6. **Memory carve-out.** Memory or agent-instruction changes the report proposes are out
   of scope unless the original request explicitly asked for them; carry each as a
   memory decision authored through `/sase_memory_write`, defaulting to not making the
   change.
7. **You own the split.** Tier, phases, and sizes are the planner's call; the report's
   phasing is input. If the report sequences several epics, plan the first independently
   landable one and list the rest as follow-ups.
8. **Lineage.** Add a plan `links:` entry
   `{ref: <research label>, relation: derives-from, description: …}`; if propose rejects
   it because the label is unresolvable, drop it (the audited read already records a
   `read` link).
9. **Then plan.** Follow `/sase_plan`: validate, `sase plan propose`, and on **Staged**
   finish through `/sase_final`. Never wait on, poll, or re-read the proposal; never
   spawn a coder.

End the file with `#plan` on its own line. Keep it tight (the swarm file is already
long; this macro should read as a contract, not an essay).

### 6. Config and docs (A10)

- `default_config.yml`: update the `research` tribe description (it no longer only
  "ships durable reports instead of code changes"; mention the optional planning agent
  that proposes plans for review) and add "the optional planning agent" to the
  `researchers` bucket's role list. Keep `research_swarm` in the tribe description and
  "infographic" in the bucket description (existing test assertions).
- `docs/macros.md`:
  - New `## #research/plan -- Plan a Research Report's Recommendation` section: both
    modes with examples (`@research:<ref> #research/plan %m:@xlarge` and
    `%w:research.<id>.final #research/plan %m:@xlarge`), the contract summary, the no-go
    exit.
  - `#research_swarm` input table: `plan` and `plan_model` rows.
  - Agent count "up to nine" → "up to ten"; agent list item 10 for `<clan>.plan` (waits
    only on the lead, no fork, own queue line at default weight, ends at a
    human-reviewed plan gate, never delays publication).
  - Handoff-contract paragraph: the lead registers its report when the linker **or the
    planner** runs; the "do not create `<name>.md`" rule stays linker-only.
  - Execution-matrix note: `plan=true` adds exactly one agent to any row and never
    changes "Lead writes" or the hook-eligible file.
  - Failure/wait semantics note: a failed lead leaves the planner waiting; a planning
    failure never affects publication; with planning enabled the clan stays non-terminal
    through plan review and the tale coder, so whole-clan waits include implementation —
    wait on `.final` for findings or `.linker` for the published report.
- `docs/configuration.md`: mention `plan_model` (default `@xlarge`) alongside the other
  model overrides.
- `README.md`: add `#research/plan` to the macro list; extend the `#research_swarm`
  paragraph with `plan=true` / `plan_model` and the "never implies the linker" rule; add
  `.plan` to the model-input list; one example
  (`#research_swarm(prompt="A research topic", plan=true)`); note the planner is the one
  member that does not author `w=0.25`.

> [!decision] plugin_agents_md In the plugin's `AGENTS.md` architecture bullet listing
> the packaged macros, add `#research/plan` (and the already-missing `#research/audio`).
> If declined, leave `AGENTS.md` untouched.

### 7. Tests

In `tests/test_macro_loading.py` (reuse the existing helpers: `_swarm_segments`,
`_plan_agent_payloads`, `bind_runtime_template_vars`, `_render_at_launch`,
`_without_wait_artifacts_loop`; extend `_swarm_segments` with a `plan` kwarg):

- Inventory: `test_all_seven_research_macros_load` → eight macros including
  `research/plan` (rename the test). Same update in `tests/wheel_smoke.py` and both
  lists in `tests/test_wheel_contract.py` (rename "seven" test names accordingly).
- `test_research_swarm_declares_typed_input`: append `("plan", "bool")` default `False`
  and `("plan_model", "model")` default `"@xlarge"`.
- **Byte-identity:** for a small matrix (defaults; `linker=true`;
  `image=true, audio=true`; all researchers off), the expansion with `plan` omitted,
  `plan=false`, and `plan_model=<something>` alone are identical strings.
- **plan=true default set:** 4 segments; last has `%id(plan, clan=research.{@1})`,
  `%m:@xlarge`, exactly one `%wait:` (`%wait:research.{@1}.final`), no `#fork:`, no
  `%clan(`, no `w=0.25`, contains `#research/plan` and the restated prompt; no linker,
  image, or audio segment appears.
- **Planner queue:** via `_plan_agent_payloads`, the planner's `queue_weight == 1.0` and
  `queue_weight_explicit is False`; default capacity multiplier `1.5`; supplied
  `runners`/`priority` propagate. Every other segment still satisfies the existing
  `w=0.25` assertions. Assert `xp.local_macros["_plan_queue"]` content.
- **Lead registration split:** `plan=true` without linker → lead writes `<name>.md`,
  contains `sase artifact create` and the label example ending `<name>/<name>.md`, names
  `research.{@1}.plan`, and lacks both "Do not create `<name>/<name>.md`" and
  `research.{@1}.linker`. `plan=true` with `linker=true` → one registration step naming
  both consumers, prohibition present. `plan=false` cases are covered by byte-identity.
- **Lead nudge** (if `lead_verdict_nudge` is accepted): present in the lead only when
  `plan=true`; absent from every researcher segment.
- **Full fan-out:** keep the nine-segment test as the `plan=false` baseline and add a
  ten-segment test (`plan=true` with all researchers, image, audio) asserting the stable
  order …, final, image, linker, audio, plan, and that the plan segment is a distinct
  last segment (segment-splitter hygiene).
- **Routing/gating:** inbound `wait=` gates researchers only (not the planner);
  `plan_model=…` routes only to the planner; solo lead (all researchers off) with
  `plan=true` → 2 segments with a working planner; provider-gating tests unaffected.
- **Deferred listing:** render the planner segment at launch with
  `bind_runtime_template_vars` + `_render_at_launch` over records from both naming modes
  (`…__final.md`, and `<name>.md`) plus a researcher draft; the rendered list shows the
  records (selection itself is prompt contract, asserted textually).
- **Standalone `#research/plan`:** loads with no inputs; text documents both modes, the
  exactly-one-report rule, the no-go exit, the memory-decision default-no rule, the
  `derives-from` link, and ends with `#plan`. The existing inline-code deferred-Jinja
  test must pass for it.

### 8. Verification

From the plugin repo root, run the guarded check through the tool runner:
`sase tool run check`. Also run the wheel contract tests, which the default run excludes
and whose lists changed: `just test-wheel` (not a guarded recipe). Before editing,
capture today's `#research_swarm` expansions for the byte-identity matrix to a scratch
location outside both repos and diff against the post-change `plan=false` expansions as
an extra sanity check.

## Acceptance criteria

- `#research_swarm(plan=true)` adds exactly one agent, `research.<id>.plan`, waiting
  only on `.final`, at default weight, ending in `#research/plan` → `#plan`; it implies
  no linker/image/audio and nothing waits on it.
- `plan=false`/omitted/`plan_model`-alone expansions are byte-identical to today.
- The lead registers its report whenever the linker or the planner runs; the `<name>.md`
  prohibition stays linker-only.
- `#research/plan` works standalone with either an explicit `@research:` ref or a
  `%wait:` on a lead.
- Docs, README, config descriptions, and inventory tests reflect the tenth agent and
  eighth macro; `sase tool run check` and the wheel tests pass.

## Out of scope / follow-ups (do not implement)

- `plan_prompt`, `plan_auto`, `plan_tier`, planner-after-linker, any generic
  role/postprocessor system (A9).
- Bumping sase's `sase-research-artifacts>=0.2.0` floor in sase's `sase/sase.yml`: only
  after a plugin release, and only once sase needs to assume the feature exists.
- Stale research-lineage derivation (`__a`/`__b` suffixes) — already tracked as bead
  `sase-15r`.
- A TUI "plan this report" affordance launching `#research/plan`.
- Live validation after release (human): one small real swarm with `plan=true` — confirm
  the clan row shows plan review, `sase artifact link` lists `read` + `derives-from` for
  the plan, publication proceeds while review is pending, and the post-approval coder
  reports `queue_weight` 1.0.
