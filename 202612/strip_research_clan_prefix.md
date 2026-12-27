---
tier: epic
title: Name research swarms after their bead, without the research. prefix
goal: '`#research_swarm` launches the clan `<bead-id>` (or a bare auto name when no
  bead is bound) instead of `research.<id>`, the swarm and the epic its planner creates
  are neighbors, and every consumer that relied on the prefix keeps working for both
  new and historical swarms.

  '
phases:
- id: host
  title: Make the sase host independent of the prefix
  depends_on: []
  size: medium
  description: 'host: record the declared clan tribe on every member, stop counting
    a nested epic as swarm members, and let one bead ID move safely between a single
    worker, a new swarm, and an old `research.` swarm. Changes no names.'
- id: consumers
  title: Teach sase-bob and the capture hook both name forms
  depends_on: []
  size: small
  description: 'consumers: recognize a research swarm by its recorded tribe or member
    list in sase-bob, derive clans and owners from any `<clan>.<role>` name, and accept
    both forms in the chezmoi research capture hook. Changes no names.'
- id: flip
  title: Drop the prefix in the research_swarm macro
  depends_on:
  - host
  - consumers
  size: small
  description: 'flip: change the clan name in the `sase-research-artifacts` macro,
    update its file hook veto, docs and tests, then update sase''s real-plugin test,
    docs and skill examples, and prove the renamed swarm end to end.'
proposed_by: bbugyi200.athena.sase-25o--review
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-25o
create_time: 2026-12-27 09:00:54
status: done
bead_id: sase-25o.1
---

- **PROMPT:** [prompts/202612/strip_research_clan_prefix.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/strip_research_clan_prefix.md)
- **BEAD:** [sase-25o.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-25o/sase-25o.1.md)

# Plan: Name research swarms after their bead, without the `research.` prefix

## Problem and verdict

`#research_swarm` names its clan `research.<bead-id>` (dots replaced by underscores), or
`research.{@1}` when no bead is bound. The `@research` tribe panel already says what
these agents are. The prefix also puts every swarm in one `research` hood, so all swarms
are neighbors of each other and none is a neighbor of the epic its own planner created.

The rename itself is one line in the macro. **On its own, that line is not safe.** The
prefix carries meaning in four repositories:

| Where                                                                                         | What breaks if only the macro changes                                                                                                                                                                                    |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| sase-bob `fanout.is_fanout`                                                                   | Only the declarer gets the macro's explicit `clan_tribe`. Members without a tribe rely on the `research.` prefix alone, so Bob would treat them as independent workers when binding or claiming a task.                  |
| sase `research_clan_status`                                                                   | It also matches members by the `<clan>.` name prefix. Clan `sase-25a` would count the phases of epic `sase-25a.1` as researchers and report wrong progress.                                                              |
| sase `sase bead work`                                                                         | A clan cannot take a name an agent holds, and the reverse. A bead that ran as one worker could not relaunch as a swarm (`clan name '…' is already reserved by an agent`), nor could a swarm bead relaunch as one worker. |
| sase-bob `research_clan_from_lead`                                                            | It only accepts names starting with `research.`, so harvest would look up a clan that does not exist.                                                                                                                    |
| sase `_is_research_run`, chezmoi `bob_research_capture`, the `research-highlights` agent veto | Each matches the literal prefix.                                                                                                                                                                                         |

What was checked and is already fine:

- **The neighbor goal needs no new TUI code.** `AgentNeighborIndex` compares the first
  dotted segment of clan names and the hood chain of agent names. `sase-25a` and
  `sase-25a.1` share the hood `sase-25a`; `research.sase-25a` never could.
- **Bare auto names work.** A captured launch with `clan={@1}` allocated `0.cdx`,
  `0.final`, … under clan `0`, rewrote prose references such as `` `{@1}.cld` ``, gave
  the next swarm `1`, and shared one sequence with ordinary auto-named agents.
- **An existing epic does not block its parent's clan name.** With `sase-9.1.1`
  registered, clan `sase-9` still launched.
- **No collisions exist today.** Of 19 bead-bound swarms in the live registry, none
  shares its bead ID with an agent; 15 have a child epic, so nesting is the normal case.
- **Published hoods stay small enough.** A swarm now publishes in its bead's hood along
  with the epic. The largest such snapshot found is 1.05 MB; the cap is 4 MiB.
- `sase-core`, `bob-cli`, `sase-telegram`, `sase-github`, `sase-nvim` and `sase-listen`
  treat agent names as opaque.

## Naming contract

- **Bound swarm:** the clan is exactly the bead ID, dots included: `sase-25a`,
  `dev-7.2`. Members are `<bead-id>.<role>`. Keeping the dots is what makes a dotted
  bead's child epic (`dev-7.2.1`) a neighbor.
- **Unbound swarm:** the clan is `{@1}`, a bare auto name such as `km`. If its planner
  creates an epic, that epic gets a new unrelated bead ID, so the two are not neighbors.
  That needs a bound bead, which Bob dispatch always supplies.
- **History is not renamed.** Existing `research.*` agents, pages, notes and beads keep
  their names. Code that reads history accepts both forms permanently.
- Roles stay `cdx`, `cld`, `grk`, `mus`, `gem`, `final`, `image`, `linker`, `audio`,
  `plan`.

## Order of landing

The host, sase-bob and the macro plugin run from separate editable checkouts, so a macro
change goes live as soon as its checkout updates. `host` and `consumers` therefore land
first and change no names; they can run in parallel because they share only the metadata
field defined below. `flip` lands last. Nothing is exposed half-finished, so no feature
flag is needed.

**Shared contract between `host` and `consumers`:** `agent_meta.json` gains
`agent_clan_tribe`, the tribe declared for the clan in the launch that started this
member. It is written on every member of that launch and omitted when unknown. It is a
launch fact like `agent_clan_members`. Leave `clan_tribe`, effective tribe resolution
and retagging unchanged. The first member of a new generation can also get a remembered
`clan_tribe` from `apply_clan_launch_defaults` in `run_agent_directive_clans.py`.

## Phase `host` — sase

### 1. Record the declared tribe on every member

Follow `agent_clan_members` (commit `2bc0e47598`), which solved the same problem for
member lists.

- Add an optional `tribe` to `ClanMembershipPlan` in
  `src/sase/agent/clan_membership.py`, with its metadata field constant. Encode it only
  when set; decode older payloads without it.
- In `prepare_clan_launches` (`src/sase/agent/multi_prompt_launch_plan.py`), fill it
  from the declaring segment's `StaticClanDirective.tribe` on the base membership for
  each resolved clan. Keep this independent of `_declared_swarm_segments`. The
  pre-expanded `sase bead work` path in `launch_cwd_bead_work.py` supplies no
  `segment_swarm_macros`, so its member list can be empty even for a full swarm.
  Ordinary joiners without a declaration leave the tribe unset.
- Write it in `run_agent_directive_metadata_build.py` and keep it in
  `run_agent_directive_metadata_preserved.py` and `preserved_clan_membership_plan`.
  Carry it through retries and follow-up turns that inherit the same clan generation.
  Check both `_add_agent_session_metadata` and `create_followup_artifacts` since they
  copy selected parent fields separately.

### 2. Classify research runs by tribe

`_is_research_run` in `src/sase/instructions/_readout_build.py` checks
`agent_clan_tribe` first, falls back to `clan_tribe` and keeps the prefix test for
history.

### 3. Do not count a nested epic as swarm members

In `research_clan_status` (`src/sase/agent/_host_completion_research.py`), a record that
names a clan belongs only to that clan. For records without `agent_clan`, retain the
legacy name fallback for direct swarm members and their turns, excluding nested epic
phases and land agents even when their clan metadata is missing. This covers
`lookup_research_clan` and `observe`.

### 4. One bead ID, two kinds of owner

In `sase bead work` task launches (`cli_work_task_slots.py`, `cli_work_task.py`,
`cli_work_cleanup_selection.py`, `_cli_work_cleanup_targets_slot.py`,
`_cli_work_cleanup_targets_record.py`, `cli_work_cleanup_apply.py`), the clan name
itself becomes something a launch checks and frees. The table assumes verified owners of
task `X`. A switch between forms treats waiting and held owners as live.

| Existing owner                                           | New launch        | Result                                                                                                                                   |
| -------------------------------------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Finished single worker or session `X`                    | swarm `X`         | Listed in the cleanup preview, wiped, swarm launches. True even when the bead has no assignee.                                           |
| Live single worker `X`                                   | swarm `X`         | Nothing launches; reported as already running. No researchers start without their lead.                                                  |
| Swarm `X`, all members finished                          | single worker `X` | Every member of clan `X` is listed and wiped, the clan name is released, the worker launches.                                            |
| Swarm `X` with any live member                           | single worker `X` | Nothing launches; reported as already running.                                                                                           |
| Swarm `X`                                                | swarm `X`         | Keep existing same-name retry rules for the selected roles, including confirmed replacement of waiting owners. Preserve running members. |
| Finished swarm under a different name, e.g. `research.X` | swarm `X`         | Keep the old agents and their history. No name needs freeing in the old clan.                                                            |
| Differently named swarm with any live member             | swarm `X`         | Report already running and leave the assignment and all agents untouched.                                                                |

Design notes:

- Give a swarm whose clan equals the task ID a slot for the clan name with no launch
  name and `allow_populated_clan_skip`. Replace the existing assignee slot when the
  assignee is the clan name. Keep foreign-assignee checks on the member slots.
- Let a task's single-worker slot opt in to replacing a populated clan, and classify
  each member the way session members are classified. When the bead's assignee is one of
  those members, do not count it as a second owner of the slot, which today raises
  "multiple existing owners".
- For these new cleanup paths require exact task ownership. `work_env.py` stamps
  `launch_bead_id` on every swarm member. For older records, use an exact `bead_id` on
  the owner and verified session or clan generation membership. Block ambiguous or
  conflicting ownership before any wipe, even with `--yes-to-all`. The existing
  `_require_record_association` accepts related bead IDs and missing metadata, which
  cannot by themselves authorize replacing a whole clan.
- Use a former assignee ending in `.final` or `.plan` as a lookup hint. Check the
  verified former clan for liveness only, including members omitted from the new recipe.
  Keep its assignee out of the destructive replacement slots. Also check for live
  launches of this task when the assignee is absent. Do not hard-code `research.`.
- Check switches in both directions at preview and after revalidation, before cleanup or
  reassignment. `live_former_delivery` checks only preserved targets and returns early
  for a single-worker launch. A lone `WAITING` owner otherwise becomes `KILL`.
- Match `agent_clan` and `agent_clan_generation` exactly. Recheck membership before
  applying cleanup and verify that the wipe in `agent/names/_wipe_plan.py` cannot reach
  any unapproved turns through retry or parent timestamps. **Agents of epic `X.1` must
  never appear among the targets.**
- For a partial rerun that leaves the clan populated, join that generation. If the
  declaring member is relaunched, use `demote_prompt_clan_declaration` to keep its bead
  binding and avoid the `create_only=True` reservation in `launch_cwd_bead_work.py`.
  Carry the original recipe's declared tribe through selection even when the remaining
  segments only join. A full replacement that frees the clan still declares it.
- Skip a `clan` container in `_select_preserved_slots_from_registry` only when its slot
  allows a populated clan and the clan is verified to belong to this task. Fall back to
  full selection if ownership is unclear.
- Destructive cleanup still needs confirmation or `--yes-to-all`.

### 5. Tests and docs

- Every row of the table above, plus an epic `X.1` with live and finished phases that
  stays untouched in each. Exercise the real reservation path on a partial retry. Verify
  zero stops, wipes, reassignments or spawns for a waiting-only switch, an unrelated
  clan named `X`, an unrelated `other.plan` assignee, and a change of ownership between
  preview and cleanup.
- `agent_clan_tribe` present on all members of a declared launch, absent for ordinary
  joiners, preserved across a partial retry and a refresh, and never changing the
  effective tribe. Verify that `_is_research_run` recognizes a follow-up such as
  `X.audio--next`.
- `research_clan_status("X")` ignores `X.1.1` and `X.1.land` with or without clan
  metadata but still accepts an old `X.cdx` record without `agent_clan`.
- A captured `clan={@1}` swarm launch: names, prose references, a second swarm, and a
  plain agent afterwards.
- `AgentNeighborIndex`: researcher `X.cdx` and phase `X.1.1` are neighbors, clans `X`
  and `X.1` are neighbors, and two unrelated swarms are not.
- Clan `X` for a stranded task bead: `_agent_stranded_view` now finds the bead by the
  clan's name. Confirm it shows that bead's real state.
- Document `agent_clan_tribe` in `docs/reference/agents/agent-clans.md` and the relaunch
  rules in `docs/reference/work-units/bead-work.md`.

Run `sase tool run check`.

## Phase `consumers` — sase-bob and chezmoi

### sase-bob

- `launch.py`: prefer the launch declaration in `agent_clan_tribe` over a possibly
  inherited `clan_tribe`. Fall back to `clan_tribe` for older metadata.
- `fanout.is_fanout`: a recorded tribe decides. Without one, a clan is a swarm when its
  name is `research.<id>` or its recorded member list contains `<clan>.final`. The
  member list covers a long-running TUI that still launches with old host code. Pass the
  members through `role_of`, `decide`, and their callers in `claim.py` and
  `macro_steps.py`.
- `enforcement.py`: `research_clan_name(bead_id)` returns the bead ID unchanged.
  `research_clan_from_lead` accepts any non-empty `<clan>.final` or `<clan>.plan`.
- Keep `swarm_owner.research_owner_name`'s assignee then ledger precedence. When both
  are missing, support both the new owner and the legacy `research.<underscored-id>`
  owner in `harvest.py`, `reactions.py` and `live_updates.py`. This matters before
  `flip` and after rollback. A guessed name alone must never be persisted as proof of a
  launch. Test grant recovery with just a live owner in either form, including a dotted
  bead ID, and preserve the existing legacy grant test in `tests/test_harvest.py`.
- Update the wording in `fanout.py`, `sase_api.py`, `docs/macro.md` and
  `docs/dispatch.md`.
- Test both a bead name and a bare auto name with the tribe recorded and with only the
  member list. A non-owner skips a direct bind or skill claim. Preserve the enforced
  `#bob` macro's early claim on behalf of the owner, leaving the researcher unbound, as
  in `tests/test_claim_integration.py`. An epic phase in clan `X.1` still binds alone.
  Harvest and live updates resolve the clan for both name forms. Keep the existing
  `research.*` cases as history coverage.

### chezmoi `home/bin/executable_bob_research_capture`

- Linker to lead: any `<clan>.linker` maps to `<clan>.final`. The existing sibling-file
  check and URL lookup still guard it.
- Task lookup: also strip a swarm role from an unprefixed name, but only when the rest
  looks like a bead ID (`bob-cli-188`, `bob-cli-15m.1`). A bare auto name such as `km`
  must not be looked up: another machine's agent may have a note with that name, and the
  report would be linked to the wrong task.
- Extend `tests/bash/bob_research_capture_test.sh` for the new forms, the `km.final`
  case, an epic phase name and `bob-cli-15m.1.land`. A generic alphabetic suffix would
  mistake `.land` for a swarm role.

Do not touch deployed `SKILL.md` copies. Run each repo's own checks.

## Phase `flip` — sase-research-artifacts, then sase

### sase-research-artifacts

- `research_swarm.md`: set the clan to `bead_id if bead_id else "{@1}"` and update the
  `bead_id` input description to say that members are named under the bead's own ID.
- `research_plan.md`: say `<clan>.plan` and `<clan>.final` instead of `research.<id>.…`.
- `provider.py`: change the researcher veto from `!research.*.<suffix>` to
  `!*.<suffix>`. `*` spans dots, so this covers new and old names. One accepted change:
  an agent someone names `foo.cld` by hand no longer gets an automatic Highlights PDF.
  The alternative, relying on file names alone, would let a misnamed draft into the
  reading queue. Update the test that expects the old result, and say so in the docs.
- Update `docs/macros.md`, `docs/configuration.md`, `README.md` and the tests, including
  a dotted bead ID (`dev-7.2` stays `dev-7.2`). `docs/macros.md` also explains the
  `agents[...]` key for templated names; correct it for `{@1}`.

### sase

- `tests/test_bead/test_work_sase_swarm_real_plugin.py`: expect the bead ID as the clan
  when the installed macro's `bead_id` description says so, otherwise the old name, the
  way `_PLANNER_OWNED` already handles older plugins.
- Update the text that describes this swarm's names: the swarm-owner paragraph in
  `docs/reference/work-units/bead-work.md`, and the publication-hood passages in
  `docs/reference/agents/hood-sync.md`, `docs/contribute/agents-sidecar-sync.md` and
  `docs/contribute/commit-workflow-orchestrator.md` (`research.<swarm>` shards are now
  history; new swarms publish in their top-level hood). Keep the sharding code: it still
  reads old names. Generic examples that merely use a clan called `research` stay.
- Update the `research-highlights` example in
  `docs/reference/config/prompts-and-tools.md` so copying its veto list also excludes
  unprefixed researchers.
- Update the `research.0k…` examples in `src/sase/macros/skills/sase_var.md`. Do not
  deploy skills from this phase.

### End-to-end proof

With the edited plugin installed editable into the workspace `.venv` only, and an
isolated `SASE_HOME`:

1. Dry-run a bound swarm with `plan=true, image=true`. Every name starts with the bead
   ID, exactly one member binds the bead, and `research.` appears in no `%id`, `%clan`,
   `%wait` or `#fork`.
2. Capture the same swarm at spawn, after real name reservations. Feed each captured
   membership payload through the runner metadata builder and verify
   `agent_clan_tribe: research` on every member.
3. Expand an unbound swarm and confirm a bare auto name in directives and prose.
4. Run the sase-bob fan-out decision on the metadata from step 2 with the planner
   visible in that generation, as `swarm_has_planner` requires without a member list.
   Only `.plan` binds. Repeat without a planner and verify that only `.final` binds.

Run `sase tool run check` in both repositories.

## Landing

- The land agent records `sase bead return sase-25o …` before it closes the child epic,
  and confirms that all four repositories' changes are on their default branches.
- After landing, deploy the changed `sase_var` skill from a clean merged tree as the
  generated-skills note describes.
- Bryan's rollout, to be stated in the return: run `sase update` on athena, apollo and
  the Mac, and restart each TUI. Swarms already running keep their old names and finish
  normally. To check: dispatch a Bob task with `#research_swarm(plan=true)`, see its
  clan named after the bead in `@research`, approve an epic from it, and see both in the
  `NEIGHBORS` list.
- Rollback is reverting the plugin commit. The host and consumer changes work with
  either name.

## Decisions followed

- `decisions:canceled-bead-stops-agents` rejects matching agents by name because names
  are reused. This plan replaces name matching with recorded facts wherever a new launch
  can record them.
- `decisions:rust-core-required`: the clan membership payload, host completion and
  bead-work slots already live in Python here. No new shared domain rule is added, so
  `sase-core` does not change.
- `decisions:global-install-is-human-only`: no phase installs globally.
