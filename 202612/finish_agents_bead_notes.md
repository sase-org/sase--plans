---
tier: tale
title: Keep Agents-tab notes on the selected bead and finish the landing
goal:
  A note can only reach the selected local assignment, and the key, footer and palette
  agree on when it is available.
size: medium
proposed_by: bbugyi200.athena.sase-24c.1.land
proposed_with: codex/gpt-6.3-astra
bead: sase-24c.1
status: done
---

- **PARENT:**
  [202612/agents_tab_bead_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_bead_notes.md)
- **BEAD:**
  [sase-24c.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-24c/sase-24c.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-24c.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-24c.1.land.md)
- **COMMITS:**
  - [8168a06](https://github.com/sase-org/sase/commit/8168a066050df36eb9c625801e23812f8aac8eae)
    — fix(ace): send an Agents-tab note only to the row's own bead

# Finish Add note on the Agents tab

A monitor row can open Add note on another project's bead, putting that agent's monitor
at risk if the user requests a stop. Make the note target safe, make the palette agree
with the key, and finish the landing of `sase-24c.1` in this same coding turn.

The four phases are closed. The lander reviewed them at `23ab0a3f65` with `sase-core`
pinned to `1f8ebdab`. See the landing notes on `sase-24c.1`. Read that bead again
whenever SASE says it changed. Use the approved choices `note_key = leader_n`,
`keep_draft = yes`, `archived_rows = no`, and `remote_rows = no`.

## 1. Resolve only the selected agent's assignment

Reproduce the bug in `tests/ace/tui/models/test_row_bead.py` using its helpers.

```python
root, turn, monitor = _session("worker", bead_on="0")
other = _row(
    "stranger", 1, project_file="/projects/beta/beta.sase",
    agent_session="stranger", bead_id="beta-42",
)
rows = _loaded(root, turn, monitor, other)
assert bead_for_row(monitor, rows) == RowBead(_PROJECT, "alpha-1")
```

The lookup returns `RowBead("beta", "beta-42")` in both input orders. The monitor's
parent timestamp matches both `worker--0` and `stranger`. `_root_row` in
`src/sase/ace/tui/models/row_bead.py` indexes all local projects by suffix, and
`rows_by_suffix` prefers the unrelated top-level agent. In one order the loader even
places the monitor in `stranger.runtime_children`. With `bead_on="m"` and no bead on
`stranger`, selecting `stranger` then opens `alpha-1`. Both failures reach
`add_note_to_selected_row`. Mock `bead_note_flow.open_bead_note` to check its arguments
without writing anything.

- Use loaded project and session identity to disambiguate parents. Resolve workflow
  steps against their own workflow. Honor a selected turn's explicit phase or bead
  first. A sibling can supply an assignment only when it belongs to the same local
  session. Check candidates from runtime links too, including when a clan looks through
  its members. Keep legitimate container and concrete turn pairs that share a suffix
  working. Keep the existing cycle guard.
- If the available data cannot identify a unique safe target, return `NoRowBead` with a
  clear reason. Never choose by list order. Test both input orders, a missing or
  ambiguous parent, a workflow step and a foreign child attached to an otherwise
  unassigned row. Exercise the key with a real selection and assert which project and
  bead the dialog would use. A refusal must start no save or stop.
- Keep this in-memory TUI selection rule local to the note action. The older general
  ordering bug is tracked by `sase-24h`. This fix must work independently. Preserve the
  single-phase clan rule, confirmed legacy names, and rejection of remote and archived
  rows. A planner's launched epic and the newer `launch_bead_id` must stay out of this
  lookup. The latter also covers swarm members that do not receive bead reminders.

## 2. Make the palette agree with the leader footer and key

Use the existing `can_add_bead_note` decision in `actions/agents/_bead_note.py` under
`src/sase/ace/tui/`. Cover both cases in `tests/ace/tui/test_agents_bead_note_key.py` or
focused command tests.

- A clan with one local member assigned to `alpha-2` and one remote member on `apollo`
  has a valid local target. The footer and key work, but
  `commands/_availability_agents.py` vetoes the palette entry because
  `_common_fleet_origin_alias` labels that container `apollo`. A second remote alias
  makes the entry reappear. Let the resolved local clan target govern Add note
  consistently. Keep the remote guard for true remote selections and all-remote clans.
  Leave other commands' fleet rules alone.
- `commands/context.py` only computes availability for Agents, and
  `commands/_availability_artifacts.py` offers `leader.add_bead_note` on any Beads pane,
  even with no selected row. Require a selected bead for that entry. Check a populated
  and empty pane and another tab. Keep `N` on Beads and `,n` on both surfaces.

Follow `decisions:rust-core-required` for the boundary between loaded-row presentation
and shared domain behavior. Respect `decisions:project-labels-never-keys` in
diagnostics. Preserve `decisions:live-bead-not-snapshot` by continuing to use the
existing note flow, fresh store lookup and exact monitor ID check.

## 3. Verify the repair

Before editing, read `ace.md`, `tui.md`, `tui_perf.md` and `lint_and_test.md` through
the memory skill. Review changes since `23ab0a3f65` for overlap. Use the repository
skill to open `sase-core` and `sase-bob` before setup. The latter provides the Symvision
consumers. Test against the pinned core or a descendant.

Run the new regressions, the row and key tests, and
`tests/ace/tui/test_agents_bead_note_e2e.py` with its isolated test data. Confirm the
ticked case stops just the offered monitor and the unticked case leaves it running. Each
must produce one follow-up that reads the note. Do not write test notes to real beads or
stop real users' monitors. Run targeted screenshot checks for any affected rendered
views and inspect changes. Run `just fix`, then `sase tool run check` (the wrapped
`just check`). Follow `decisions:guarded-recipes` and
`decisions:check-full-is-explicit`. Do not run `just check-full`.

## 4. Finish the landing in this turn

No land agent resumes after this tale. Complete these steps after verification, before
finalizing the code. Use the existing evidence below. Do not wait for this repair's
commit, push or CI.

1. Recheck `sase-24c.1`, its four closed phases, and parent task `sase-24c` via
   `sase bead read`. Use the repository skill to open `plans` and
   `sase artifact read plan:202612/agents_tab_bead_notes.md "Verify original epic scope before close"`.
   Run `sase bead epic-symbols sase-24c.1`. Resolve every listed symbol per the
   Symvision policy or re-key it only to a still-open later bead that needs it. Confirm
   the list is empty.
2. The parent requires a return and delegates closure. Verify its request for the shared
   CLI interrupt behavior, then record the return **before** closing the epic.

   ```sh
   sase bead return sase-24c -o done \
     -s "Add a note to an assigned bead from the Agents tab and optionally stop the agent's waiting monitor." \
     -v "Select a local agent with a bead, press ,n and type. Check the delivery line. Ctrl+R toggles the offered stop and Ctrl+S saves the note." \
     -e plan:202612/agents_tab_bead_notes.md \
     -e research:202612/agents_tab_bead_notes/agents_tab_bead_notes__final.md \
     -e 23ab0a3f652497e898387b63288ce3a3b0156a77
   ```

3. Run `sase bead close sase-24c.1 --note "<verification>"`. Replace the placeholder
   with the actual routing, palette, draft, monitor, integration and test results.
   Include all follow-up outcomes from landing note 2. The stale claim reports became
   `sase-24f`, metadata search became `sase-24g`, both Symvision reports corroborated
   `sase-20b`, and general tree ordering is `sase-24h`. The project disallows
   agent-created feature tasks, so Saved / Shown / Read remains an owner proposal on the
   epic. Handle any refusal at its cause. Never force a successful landing.
4. Run `just symvision` after close and confirm it passes. Set `status: done` in the
   frontmatter of the **original** epic plan at `202612/agents_tab_bead_notes.md` in the
   opened plans checkout. Preserve its other fields and verify the change.
5. Run `sase bead read sase-24c.1 -r "Need the parent link"`, then inspect `sase-24c`
   with an audited JSON read. Confirm a done return and delegated closure. If still
   open, verify the return, recording it if absent, and run
   `sase bead close sase-24c --note "Verified Agents-tab Add note, correct target selection and optional interruption through the shared monitor flow."`
   Confirm it closed. This task has no parent. Finish through `/sase_final` with the
   code and plans checkout per `decisions:host-owned-completion` and
   `decisions:handoffs-end-through-host-completion`.
