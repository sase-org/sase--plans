---
tier: tale
title: Keep research retries in their swarm and protect unrelated agents
goal:
  Phone retries retain swarm identity, task relaunches protect other agents, and
  sase-25o.1 and its sponsoring task close with evidence.
size: medium
proposed_by: bbugyi200.athena.sase-25o.1.land
proposed_with: codex/gpt-6.3-astra
bead: sase-25o.1
status: done
---

- **PARENT:**
  [202612/strip_research_clan_prefix.md](https://github.com/sase-org/sase--plans/blob/main/202612/strip_research_clan_prefix.md)
- **BEAD:**
  [sase-25o.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-25o/sase-25o.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-25o.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-25o.1.land.md)
- **COMMITS:**
  - [c77b5e9](https://github.com/sase-org/sase/commit/c77b5e9e253d77d0888c2f11b932a7cef791a9b3)
    — fix(bead): keep phone retries in their swarm and prove ownership before a relaunch

# Preserve swarm identity on phone retries and protect other agents during relaunch

Finish the landing of `sase-25o.1`, sponsored by Bob task `sase-25o`. The rename is
already on the default branches. Keep the macro, neighbor behavior, Bob owner selection,
capture hook and historical names. Two remaining problems are in the SASE host. One
coder can fix both with the existing launch and cleanup helpers.

Read the current epic and its notes, the sponsoring task, and the approved
`plan:202612/strip_research_clan_prefix.md` through the audited commands. Read any bead
change SASE reports before continuing. Use isolated tests with fake agents and captured
spawns. Do not try destructive cases on live agents.

## 1. Keep the original facts when retrying from a phone

I captured `retry_mobile_agent` with the raw prompt `%id(!cdx, clan=sase-9) Study` and
allocated name `sase-9.cdx.r0`. The launcher only received `origin="typed"`. Its parsed
name was `sase-9.sase-9.cdx.r0`. This joiner has no tribe declaration or member list.
Bob treats it as a single worker eligible to bind, and the research readout misses it.
The old `research.sase-9` prefix used to preserve both classifications. Losing the
launch bead also lets the retry escape cancellation.

- In `src/sase/integrations/_mobile_agent_lifecycle.py` and `_mobile_agent_deps.py`, use
  the clan-aware rewrite from `sase.agent.relaunch_prompt`. Resolve the source with its
  actual clan and session so a planner named `X.plan` remains a clan member. A retry
  joins the existing generation once, including when the source declared it.
- Carry the bead and declared tribe through `_mobile_agent_launch.py` and the dependency
  wrapper into `launch_agents_from_cwd(segment_extra_env=...)`. Reuse
  `with_relaunched_launch_beads` or factor its existing checks for the known source.
  Capture the facts before an optional kill can remove them. Use verified source
  metadata, including the recorded artifact directory for a stored retry when available.
  Respect explicit bead edits and clan changes. Keep generation checks, ordinary
  launches, forks, dry runs and unrelated override segments intact. Do not infer a bead
  or tribe from the name.
- Extend `tests/test_mobile_agent_kill_retry.py` through the real wrapper to the
  captured launcher. Check the parsed name, inherited launch bead and generation-scoped
  tribe on a researcher, no assignment of the owner's bead to a researcher, and no
  leakage on an unrelated edit. Include a declarer, a bare auto clan and a legacy clan.
  Check the resulting runner metadata against the readout and Bob's fan-out rule without
  adding a plugin dependency.

## 2. Require proof before replacing task owners

At SASE `314a642d83`, I reproduced the following with the existing `shape_cli` fixture
in `tests/test_bead/test_cli_work_task_shapes.py`. Turn these into regression tests. Let
`X = cli.task_id`. In every refusal assert no stops, wipes, assignment changes or
spawns, even with `--yes-to-all`. Include a change between preview and cleanup.

| Setup                                                                                                                                                                                                    | Required result                                                                                                                                 |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| With `SWARM_BLOCK`, create `epic = cli.epic()` and `members = cli.swarm(X, live={"alpha": "live"})`. Set `epic[1]`'s `parent_timestamp` to `members[1].name`.                                            | Refuse the whole cleanup. The partial rerun currently deletes the unlisted `X.1.2`. Cover `retry_of_timestamp` too.                             |
| Assign the task to the finished `X.1.2` from `cli.epic()`, remove only its clan and generation, leave the child bead IDs.                                                                                | Block both worker and swarm launches. Both currently delete the phase.                                                                          |
| An independent `X.final` has only `launch_bead_id=other-9`.                                                                                                                                              | Refuse the swarm. It currently wipes that agent. Also refuse conflicting exact launch and child assignment evidence.                            |
| For a worker launch, remove all generation and launch bead fields from `cli.swarm(X)`, leaving only the lead's exact `bead_id`.                                                                          | Block cleanup. Missing generations currently group unproven members together. Keep support for a verified older generation with an exact owner. |
| With no assignee, a live `X.r0` has `launch_bead_id=X`, with or without a finished worker `X`. Or a live `research.X.final` belongs to X while another member of that generation names a different task. | Do not launch a second swarm. Preserve live work and refuse ambiguous ownership.                                                                |

Use the existing owner view in `src/sase/bead/_cli_work_task_ownership.py`,
`_cli_work_cleanup_targets_task.py` and `cli_work_cleanup_selection.py`. Apply exact
task checks to the task's member and former-assignee slots where they now fall through
to permissive related-ID or name matching. Check for live exact launches outside the
selected slots even without an assignee. Require proof before using a former `.plan` or
`.final` suffix to excuse a conflicting assignee. Preserve the fast path when every slot
is already kept.

In `cli_work_cleanup_apply.py`, extend the existing approved-directory guard to every
destructive task target that can reach other turns, including partial member reruns.
Today only targets carrying `evidence` receive the guard. Revalidate the exact ownership
and generation with the confirmed selection before mutation. Keep the batch refusal in
`agent/names/_wipe.py`, including for residual wipes and container release. Preserve
legitimate same-clan partial retries, confirmed waiting-member replacement and finished
legacy history. Keep unrelated epic launches and generic forced reuse unchanged.

## 3. Verify

Keep this in the existing Python launch adapters and filesystem orchestration. Reuse the
core identity and cancellation APIs under `decisions:rust-core-required` and
`decisions:canceled-bead-stops-agents`. Run the new cases plus the existing task shape
and reservation, planner, real-plugin, mobile retry, clan tribe, research completion and
neighbor tests. Group `tests/test_bead` paths in a focused pytest invocation.
Interleaving them with top-level paths can hide the `project_dir` fixture at collection
(`sase-1u2`). Verify the real plugin is discovered. Check that only the planner or,
without one, the lead owns the task. Run `sase tool run check` for `just check` under
`decisions:guarded-recipes` and `decisions:check-full-is-explicit`. Do not run
`just check-full`. Finish the verification and closeout before your final declaration.
Do not use a prepared completion that skips closeout.

## 4. Finish the landing in this turn

There is no later land agent. Do not wait for this repair's commit, push or CI. The
approved scope and updated Bob Goals are unchanged. All three phases closed done, with
no NO COMMIT notes. The lander verified SASE `99426f979a` and `314a642d83`, sase-bob
`fe6c1e8`, chezmoi `75d98983` and sase-research-artifacts `53857e6` on their default
branches. The service restart and test splits, runner refactor `cb7574264a`, Bob's
`#for` parser `7532733`, and Telegram and snippet edits needed no changes. Recheck for
new drift since those tips. Use `/sase_repo` for linked checkouts.

1. Run `sase bead epic-symbols sase-25o.1` again. The lander found none. Resolve every
   listed entry per Symvision policy or re-key it only to a still-open later bead that
   needs it. Recheck the three descendants and the linked plan. Finish any actual
   blocker. Never force a successful close.
2. Verify task `sase-25o` has no outstanding feedback. Its delegated close requires a
   return **before** the epic closes. Use the landed evidence below, updating the
   summary to reflect the verified result.

   ```sh
   sase bead return sase-25o -o done \
     -s 'Research swarms use the bead ID or a bare auto name. Bound swarms and their child epics are neighbors. Existing swarms keep their names.' \
     -v 'On athena, apollo and the Mac run sase update and chezmoi update -a --force, then restart each TUI. Dispatch a Bob task with #research_swarm(plan=true). Check its bead ID in @research, approve an epic and see both in NEIGHBORS.' \
     -e 99426f979a -e 314a642d83 -e fe6c1e8 -e 75d98983 -e 53857e6
   ```

3. Run `sase bead close sase-25o.1 --note "<verification>"`. Replace the placeholder
   with verified changes, checks, drift and all proposal outcomes. Phase `.1` phone
   retry is fixed in this tale, including its pre-existing bead loss. Phase `.2` had
   three pre-existing Bob failures grouped by cause. The lander corroborated the route
   fixture on `sase-22k`, six stale hold expectations on `sase-22t`, and six host-config
   leaks on `sase-22u`. Phase `.3` initial archive timeout is `sase-25x`, distinct from
   banner repaint and pulse navigation. The lander also corroborated the separate pytest
   collection issue on `sase-1u2`. No other proposals. If rejected, resolve the named
   issue and retry normally.
4. Run `just symvision` after close. Open `plans` with `/sase_repo`, use
   `sase artifact read plan:202612/strip_research_clan_prefix.md "Confirm epic plan before marking done"`
   and set only the frontmatter status of `202612/strip_research_clan_prefix.md` there
   to `done`. Confirm the change. Run
   `sase bead read sase-25o.1 -r "Need the parent link"`, then read `sase-25o` and
   verify its return and automatic close. Only if still open, ensure its return is
   recorded and run `sase bead close sase-25o --note "<verified delivery and checks>"`.
5. Deploy the already-merged `sase_var` examples from the canonical clean skill sources
   per `generated_skills.md`. Preview with the full installed `sase skill init --diff`,
   check for unintended removals or newer sources, then use `sase skill init --force`
   and apply chezmoi if skipped. The skill source landed in `314a642d83` and is
   independent of these host fixes. Respect `decisions:global-install-is-human-only`.
   Report rollout steps and any deployment problem. Finish through `/sase_final` with
   all changed repositories per `decisions:host-owned-completion` and
   `decisions:handoffs-end-through-host-completion`.
