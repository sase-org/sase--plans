---
tier: tale
size: medium
title: Large epic phases weigh 1, and relaunched agents keep their role weight
goal:
  Large and xlarge phases run at weight 1 as planners while their coders weigh 4, a
  relaunched phase, lander, or coder keeps its role weight, and epic sase-286.1 is
  closed.
proposed_by: bbugyi200.athena.sase-286.1.land
proposed_with: claude/opus
bead: sase-286.1
status: done
---

- **BEAD:**
  [sase-286.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-286/sase-286.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-286.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.1.land.md)
- **COMMITS:**
  - [76796ea](https://github.com/sase-org/sase/commit/76796ea71f2851cec235dde10c9a9b2551702f0b)
    — feat(queue): weigh large epic phases as planners and keep roles on relaunch

# Plan: Large epic phases weigh 1, and relaunched agents keep their role weight

This finishes the landing of epic `sase-286.1` (`plan:202612/role_queue_weights.md`).
Two gaps are left. Everything else in the epic is verified and its follow-ups are
triaged.

| Agent                                | Weight now | Weight after |
| ------------------------------------ | :--------: | :----------: |
| Small or medium phase                |     4      |      4       |
| Large or xlarge phase                |     4      |    **1**     |
| Coder of a large phase's tale        |     4      |      4       |
| Lander, and its coder                |     4      |      4       |
| Phase or lander relaunched with `,x` |     1      |    **4**     |

These weights come from Bryan's config. The note on `sase-286` asks for the first
change. Note 2 on `sase-286.1` reports the second.

## 1. A phase that plans first has no role

Large and xlarge phases launch with `#plan`. `epic_weight_role`
(`src/sase/axe/queue_weight_stamp.py`) calls every phase `epic_phase`, because it looks
only at the bead IDs.

- Return `epic_phase` only when the record also has a `commit_expectation` stamp.
  `epic_work_segment_env` (`src/sase/bead/work_env.py`) stamps every direct phase,
  including those with `expect_commit: false`, and never a planner. The stamp is already
  in `agent_meta.json`, so this also works after a re-exec and for direct phases that
  are still waiting from an earlier launch. All 38 recent direct phase records on athena
  have it.
- A phase without the stamp returns `None`. It must not fall through to `epic_land`.
- In `_apply_queue_weight` (`src/sase/axe/run_agent_directive_metadata_build.py`), pass
  the stamp from `agent_meta`. `_apply_launch_bindings` writes it, so make sure that
  runs first.
- The planner then records no `queue_weight_role` and no candidate. Its coder starts the
  `coder` role through the existing rule, takes 4, and asks for its own claim. No Rust
  change is needed.
- In `_segment_specs` (`src/sase/bead/work_queue_capacity.py`), give plan-first phases
  no role, so the `Capacity: … raised to` lines count them at 1.

`--weight W` and the Weight field in Custom Approval still apply to every phase and the
lander, planners included. They do not reach the coder of a large phase. That coder
takes the `coder` weight, like any other planner's coder, and its own approval has a
Weight field.

A large phase that was already stamped with 4 keeps it. Do not rewrite live records.

## 2. Relaunches keep the role

- **Restart and automatic retry:** `relaunch_queue_weight_role_env` first uses the
  recorded role, the candidate, or the `code` session role, as today. If there is none
  and the record is a session's first turn (no `parent_timestamp`), fall back to
  `epic_weight_role(meta)`. This covers agents launched before ee7da25fdc.
- **`,x` and phone retry:** in `src/sase/agent/relaunch_bead.py`, add the role to what
  `_handed_on_env` returns. Hand it on even when the agent leaves its clan, and when the
  prompt names a bead without a clan, where `_find_replaced_agent_env` returns early
  today. The launch bead and clan tribe keep their current conditions. Update the module
  docstring.
- **Hijack release:** add the role to `_carry_launch_bead` in
  `src/sase/agent/hijack/_release_effects.py`.

A `%q(w=...)` in the relaunched prompt still wins. `sase-1yz` tracks the same gap for
the commit stamp and stays separate.

## 3. Approval preview

`weight_defaults` (`src/sase/ace/tui/modals/approval_weight.py`) also takes the modal's
`plan_file`, reads the phase sizes with `validate_plan_file`, and sorts them with
`phase_requires_plan`. It already runs off the UI thread. Read the `ace.md` and `tui.md`
memory notes before editing.

| Plan has            | Blank Weight for Epic or Legend                |
| ------------------- | ---------------------------------------------- |
| No large phases     | unchanged                                      |
| Both kinds          | `Default · phases 4, large phases 1, lander 4` |
| Only large phases   | `Default · large phases 1, lander 4`           |
| No role weights set | `Default · 1`                                  |

If the file cannot be read, keep today's label. Include the planner's 1 in `minimum`.

## 4. Tests and docs

- `tests/test_queue_role_weight_turns.py`: a stamped phase takes 4. An unstamped one
  takes 1 with no role and no candidate, also after a re-exec and at late admission. Its
  coder takes 4 with its own claim, both in a new process and in the same one. The
  `PHASE` cases there need the stamp.
- Relaunches: cover `,x`, phone retry, hijack release, and restart for a direct phase, a
  planner phase, a lander, and a coder, with and without a recorded role. Extend
  `tests/test_launch_bead.py` and `tests/test_agent_hijack_recover_release.py`.
- Extend `tests/test_bead/test_work_queue_capacity.py` for the large phase, and
  `tests/test_approve_options_modal_state.py` for each row of the preview table.
- Correct these pages under `docs/reference/`: `runner-slots.md` (the bundled-macro
  paragraph, the precedence table, and "A session starts one role"),
  `config/agents-and-runners.md`, `macros/built-ins.md`, `macros/directive-launch.md`,
  `work-units/bead-work.md`, and `tui/agent-workflows.md`.
- Correct the `epic_phase` comment in `src/sase/default_config.yml` and its description
  in `src/sase/config/sase.schema.json`, then regenerate `docs/reference/config/`.
- Run `just fix`, then `sase tool run check` (`decisions:guarded-recipes`,
  `decisions:check-full-is-explicit`). Run the plan-gate visual tests and look at any
  image that changed. If the check stops on `sase-bob` Symvision pragmas, that is
  `sase-20b`: run `sase repo open sase-bob` and rerun.

## 5. Close the epic

Do this in the same turn as the code. No step needs this work's own commit.

1. Run `sase bead epic-symbols sase-286.1`. It lists nothing today. Resolve anything
   new.
2. Record the parent's return:

   ```bash
   sase bead return sase-286 -o done \
     -s 'Coders, landers, and small or medium phases hold 4 units; planners and large phases hold 1; all three machines use the 4x limits' \
     -v 'Approve a tale, then check that `sase agent load` shows its coder at 4 units' \
     -e ee7da25fdc -e ad485476b9
   ```

3. Run
   `sase bead close sase-286.1 --note "<what was verified, and that the landing triage is in the epic's notes>"`.
   Never use `--force`.
4. Run `just symvision`. Set `status: done` in the frontmatter of the epic's plan file,
   at the PLAN path that `sase bead read sase-286.1` prints.
5. Read `sase-286`. If closing the epic did not close it, run
   `sase bead close sase-286 --note "<what was verified>"`. It has no parent.
6. Tell Bryan three things in the final reply:
   - Large phases drop to 1 on a machine only after it installs this version.
   - `chezmoi update` ran on all three machines before the planned gate, so nobody
     checked that old agents had drained first.
   - Open Bob tasks with a fixed `%q:N` need N multiplied by 4. Give a read-only
     `bob query --tasks` command that lists them.
