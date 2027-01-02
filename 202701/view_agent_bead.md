---
tier: tale
title: View the selected agent's bead from the Agents tab
goal:
  Pressing `,v` on an Agents-tab row opens that row's bead in the existing bead card,
  with every note in full and one line saying why this bead opened. When there is no
  bead to open, a toast says why.
size: medium
research:
  - ref: research:202701/agents_tab_view_bead/agents_tab_view_bead__final.md
    why:
      'Sets the ,v key, the bead card instead of the : panel, full notes, the three-step
      rule for which bead opens, and the "why" line'
decisions:
  key:
    ask: Which key should open the bead?
    choices:
      comma_v: Pairs with ,n (add a note), and no existing key moves
      bare_b: One press, but "continue paused agents" moves from b to c
    default: comma_v
    why: You chose a leader key over moving a key when ,n shipped nine days ago
    answer: comma_v
  note_from_card:
    ask: Should n inside the card add a note to the bead it shows?
    default: false
    why: The card stays read-only in this version; ,n already adds notes from the row
    answer: true
  colon_task:
    ask:
      "Should the coder file a task to suggest the selected row's bead in the : panel?"
    default: true
    why: It is the useful part of your original idea, but separate work
    answer: true
  note_order:
    ask: In which order should the card list notes?
    choices:
      oldest_first: Same order as the Beads pane; G jumps to the newest
      newest_first: Newest on top, but the card and the Beads pane would differ
    default: oldest_first
    why: One order everywhere, and G is already bound
    answer: oldest_first
  long_logs:
    ask: How many notes should the card show on a bead with a long log?
    choices:
      newest_20: The newest 20, with a line that points to Enter for the rest
      all_notes: Every note, so a few beads open more slowly
    default: newest_20
    why: Only 14 of 9,983 beads have more than 20 notes
    answer: newest_20
proposed_by: bbugyi200.apollo.sase-2ba.plan
proposed_with: claude/opus
bead: sase-2ba
decided_by: reviewer
decided_via: tui
create_time: 2027-01-01 20:36:56
status: wip
---

- **BEAD:**
  [sase-2ba](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2ba/README.md)

# Plan: View the selected agent's bead from the Agents tab

## What changes for Bryan

Select any row on the Agents tab and press `,v`. The bead card that `K` opens from the
prompt appears over the tab. Under the status chips, one line says why this bead opened.
The notes come last, in full. `Esc` returns to the same row.

```text
◆ EPIC  sase-24c.1                                                    sase
Add a bead note from the Agents tab
✓ closed
↳ sase-24c.1.land works on this bead
```

This delivers `sase-2ba`. It follows the lead report
`research:202701/agents_tab_view_bead/agents_tab_view_bead__final.md`. Bryan has not
reviewed that report, so its changes to the request are repeated here:

| The task asked for    | This plan does                                                  | Why                                                                  |
| --------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------- |
| The `:` command panel | The bead card                                                   | About 44 ms instead of over a second, and no command history entry   |
| The bead's "contents" | All notes, not a three-line preview                             | The card hides note text on 5,199 of the 8,283 beads that have notes |
| The associated bead   | Also the bead of the row's clan, or the one it was launched for | Otherwise over a third of the rows would say "no bead"               |
| _(not mentioned)_     | A line saying why this bead opened                              | The bead may be the clan's, not the agent's own                      |
| _(not mentioned)_     | Works in the Archive                                            | Reading is safe there; `,n` stays blocked because it writes          |

No feature flag and no `sase-core` change. The rule uses only rows the TUI has already
loaded, like `bead_for_row` next to it, so it stays in Python
(`decisions:rust-core-required`).

### Checked against the code

- On the 423 rows loaded on apollo now, `,n`'s rule answers 263 (62%). With the extra
  steps below, all 423 get a bead. The report measured 263 of 395.
- Loaded list rows carry no `launch_bead_id`; it arrives with the row's detail. So step
  3, not step 2, does the extra work.
- Finding a project's bead store took 324 ms the first time and about 40 ms after that.
  It must not run on the key press.
- My slowest row lookup took 36 ms, not the report's 3.8 ms. It still runs only after
  `,`, but the steps must share one index of the rows instead of building it again.
- A plan may hold five decisions, and the report has seven open questions. The other two
  use the report's defaults: several beads give a toast, and so does an agent on another
  machine.

## 1. Find the bead

Add `bead_to_view(row, rows)` beside `bead_for_row` in
`src/sase/ace/tui/models/row_bead.py`. It returns the `RowBead` with its "why" text, or
a `NoRowBead`. It reads no files. `bead_for_row` keeps its exact behavior, because a
note on the wrong bead can stop another agent's monitor.

Try these in order and stop at the first answer:

| Step | Bead                                                            | Line on the card                                      |
| ---- | --------------------------------------------------------------- | ----------------------------------------------------- |
| 1    | What `bead_for_row` returns                                     | `↳ <row> works on this bead`                          |
| 2    | The nearest `launch_bead_id`, from the row and then its parents | `↳ <row> was launched for this bead`                  |
| 3    | The one bead its clan works on (`_clan_of`, then `_clan_bead`)  | `↳ <row> is in clan <clan>, which works on this bead` |

Rules:

- **Whenever `,n` has a bead, `,v` opens the same one.** Calling `bead_for_row`'s own
  logic first guarantees it.
- A clan row uses step 1 only.
- If a session's or a clan's agents follow different beads, stop with today's toast. Do
  not fall through to steps 2 and 3.
- If a row's parent is not loaded or is unclear, still try steps 2 and 3. They use what
  the row itself records.
- An epic that a planner only launched never counts, and neither does a bead the agent
  only read. Do not use `epic_bead_id` or `created_epic_ids` for a single row.
- A row on another machine gives a toast:
  ``<name> is on <machine>. Run `sase bead show <id>` there.`` Use `<bead>` when the ID
  is unknown, as the note toast does. No other toast here may mention adding a note.

## 2. Open it with `,v`

Add `src/sase/ace/tui/actions/agents/_view_bead.py` with `can_view_bead(app)` and
`view_selected_bead(app)`, modeled on `_bead_note.py`. A focused group heading counts as
no selection, as it does for `,n`.

In the Archive, use `archive_read_target` and pass only that run as `rows`. Never use
the Inbox row parked behind it. If a run is selected but its detail is still loading,
the toast is `<name> is still loading. Try again in a moment.` A container or banner
gives `Select an agent first.`

Then wire the key everywhere `add_bead_note` is wired. Commit `f36370b4f3` shows each
place:

- `view_bead: "v"` in `src/sase/default_config.yml` and `keymaps/mode_keymaps.py`.
- Dispatch in `agent_workflow/_leader_mode.py`, on the Agents tab only. It must work
  with `,,` (repeat). On other tabs it does nothing.
- The footer hint `v view bead`, shown only when the row has a bead. Pass it from both
  callers of `update_leader_bindings`: `_leader_mode.py` and
  `_display_detail_footer.py`.
- The command palette: label `View bead`, alias `show bead`, Agents only, available when
  `can_view_bead` is true. That includes the Archive, so do not add it to
  `ARCHIVE_LIVE_ONLY_ACTIONS`. List it as a read in that module's caller audit.
- The `?` help row: `View the agent's bead`.

> [!decision] key = bare_b Bind `b` on the Agents tab to a new app action instead of
> adding a leader key, and move `continue_paused_agents` to `c`. Update `bindings.py`,
> `default_config.yml`, the keymap dataclass and metadata, the tab-disjoint pairs in
> `registry_app.py`, and the docs that name `b`. On the Artifacts tab `c` still starts
> checkout mode and closes a bead. Make both unavailable on the Agents tab, so that
> neither takes the key there. Draw the main-footer hint only with the delayed detail
> update, never while `j`/`k` moves the highlight.

## 3. Open the card at once

`BeadPreviewModal` needs a ready `BeadStoreRef` today. Let it also take a store that is
still to be found: the project's key and its display name from the in-memory
`project_display_name_for` (`decisions:project-labels-never-keys`).

- The card's background load finds the store with `canonical_beads_dir_for_project` and
  `resolve_primary_workspace_for_project`, then loads the bead. Keep the resolved store
  for reload, `Enter`, and the links to children and parents.
- Do not search the stores of all projects. The row already names its project.
- Failures stay in the card, and `r` retries them:
  `SASE cannot find the bead store of <project> on this machine.` and
  `<id> is not in the bead store of <project>.` Today a missing bead shows only its
  quoted ID.
- `K` keeps passing a ready store and behaves as before.

## 4. Improve the card

These apply to `K` too, except the "why" line, which `K` has no reason to show.

- **Why line.** Dim, one line, cut with an ellipsis, directly under the chips, and
  already there while the card loads. Show it only for the bead that was opened first:
  hide it after a jump to a child or parent, and show it again after `Backspace`. Build
  it as `Text`, so an agent's name is never read as markup.
- **Notes last.** Add a Markdown section after the facts, built with the Beads pane's
  `note_markdown`. Check that the load is still current after every awaited update, as
  the description does now.
- **Notes row.** Keep `3 · latest 2h ago` and drop the three-line preview.
- **Blank line.** Hide the status line once the bead has loaded, so no empty line sits
  above the text.

> [!decision] long_logs = newest_20 Give `note_markdown` an optional limit that keeps
> the original note numbers and the total in the heading. Above the first note shown,
> say how many older notes there are and that `Enter` shows them all. Without the limit,
> the Beads pane's output must not change.

> [!decision] note_order = newest_first Reverse the order in the card only, keep the
> original numbers, and move the line about older notes to the end.

> [!decision] note_from_card Bind `n` in the card to `open_bead_note` for the bead
> shown, and reload the card after the save. Add `n note` to the card's footer once the
> bead has loaded.

## 5. Docs

- `docs/reference/tui/agents-tab-modes.md`: add `### Viewing a bead {#view-bead}` next
  to "Adding a bead note". Cover the three steps, the toasts, and the Archive.
- `docs/reference/tui/prompt-completion-panels.md`: the card now shows notes in full.
- Run `just fix` to regenerate the keymap table and the footprint catalog.

## 6. Tests

Add cases to `tests/ace/tui/models/test_row_bead.py`, the card's modal and render tests,
and a new `tests/ace/tui/test_agents_view_bead_key.py` modeled on
`test_agents_bead_note_key.py`.

- A turn, session, monitor, gate, workflow step and clan each open the right bead.
- For every row in the existing `bead_for_row` tests: if it returns a bead,
  `bead_to_view` returns the same one.
- A swarm member opens its clan's bead and the line says so. `,n` still refuses that
  row.
- A row whose parent is not loaded still finds its own launch bead or its clan's bead.
- Agents of two projects that started in the same second never mix.
- No bead, several beads, another machine and a group heading each give the right toast.
- The footer hint and the palette entry follow the selected row.
- An archived row opens its own bead while a different Inbox row is parked behind it. A
  loading run and a container give their toasts.
- The store lookup and the bead load both run off the UI thread.
- Closing the card, or going to another bead while one loads, never shows the wrong bead
  or the wrong "why" line.
- More than 20 notes: the right ones show, with their original numbers.

Snapshots: the card with the "why" line and several notes in both themes, and the leader
footer with and without a bead. Existing snapshots of the card, the leader footer and
the help panel will change.

## 7. Verify and deliver

1. Run `just install-venv` if the environment is stale, then `just fix` and
   `sase tool run check`.
2. Run `just fix-tui-screenshots --` with selectors for the bead card, bead sections,
   bead note and help snapshots. Inspect every changed image before accepting it.
3. Capture the real TUI with `sase screenshot`: press `,v` on a swarm member, and
   confirm the card, the "why" line and the notes.

> [!decision] colon_task File one small feature task through `/sase_new_task`: in the
> `:` panel, suggest the selected row's bead while an argument that takes a bead ID is
> typed.

Last, record the return and close the bead:

```bash
sase bead return sase-2ba -o done \
  -s "Press ,v on an Agents-tab row to open its bead, with full notes and why it opened" \
  -v "On the Agents tab, press ,v on an agent, a clan and a swarm member; each opens the bead card, and the line under the chips says why" \
  -e <this plan's plan: ref> \
  -e research:202701/agents_tab_view_bead/agents_tab_view_bead__final.md
```

If `key = bare_b` was chosen, name `b` instead of `,v`. Then close `sase-2ba` through
`/sase_final` with `bead_action: "close"`.

## Not in this plan

- A picker for a clan or session with several beads. The report found 2 such clans
  in 68.
- Reading beads from another machine.
- The Patch keys that leak to the Agents tab. They are filed as `sase-24d`.
