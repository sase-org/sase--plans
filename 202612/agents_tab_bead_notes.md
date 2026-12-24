---
tier: epic
title: Add a bead note from the Agents tab
goal: 'On the Agents tab, a person selects a row, presses one short key, and adds
  a note to the bead that row''s agent is working on. The dialog says who will see
  the note and when, and can stop the monitor that agent is waiting on. No typed note
  is ever lost, and no other monitor is ever stopped.

  '
decisions:
  note_key:
    ask: Which key should open Add note on the Agents tab?
    choices:
      leader_n: '`,n` beside `,k` and `,x`; free today, moves nothing, and also works
        on the Beads pane'
      upper_n: '`N`, the same key as the Beads pane; the tribe editor moves from `N`
        to `,N`'
    default: leader_n
    why: You press the leader about 100 times a day and have no recorded use of N
      on the Beads pane
    answer: leader_n
  keep_draft:
    ask: Should Esc keep what you typed as a draft for that bead until SASE restarts?
    default: true
    why: A stray Esc should not cost a long note; the stop choice is never kept
    answer: true
  archived_rows:
    ask: Should Add note also work on archived agents?
    default: false
    why: The Archive is read-only today, and a finished agent will not read the note
    answer: false
  remote_rows:
    ask: Should Add note also work on agents running on other machines?
    default: false
    why: Those rows do not carry their bead, and nobody has tested how they behave
    answer: false
phases:
- id: flow
  title: Shared, loss-proof note flow
  depends_on: []
  size: medium
  description: 'flow: move the Add note flow out of the Beads pane into a module any
    tab can call, and fix the bugs that lose a note, lose a save result or stop the
    wrong monitor.'
- id: keys
  title: Add note from an Agents-tab row
  depends_on:
  - flow
  size: medium
  description: 'keys: carry the assigned bead on every agent row (sase-core and sase),
    choose the right bead for each kind of row, and add the key, footer, help, palette
    and docs.'
- id: dialog
  title: A dialog that says what will happen
  depends_on:
  - flow
  size: medium
  description: 'dialog: show the bead''s title, who sees the note and when, and a
    clear amber stop state, in a compact layout that never moves its buttons.'
- id: proof
  title: End-to-end proof from the Agents tab
  depends_on:
  - keys
  - dialog
  size: small
  description: 'proof: test the whole path from an Agents-tab row to a real stopped
    monitor, add the Agents-tab snapshots, and fix what that turns up.'
proposed_by: bbugyi200.athena.research.sase-24c.plan
proposed_with: claude/opus
parent_bead: sase-24c
decided_by: reviewer
decided_via: tui
create_time: 2026-12-23 19:43:01
status: done
bead_id: sase-24c.1
---

- **PROMPT:** [prompts/202612/agents_tab_bead_notes.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/agents_tab_bead_notes.md)
- **BEAD:** [sase-24c.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-24c/sase-24c.1.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                   | Why                                                                                 |
| ------------ | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| derives-from | [research:202612/agents_tab_bead_notes/agents_tab_bead_notes__final.md][1] | Settles the key, the row-to-bead rules, the dialog design and the bugs to fix first |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/agents_tab_bead_notes/agents_tab_bead_notes__final.md

<!-- sase:links:end -->

# Plan: Add a bead note from the Agents tab

Select a row on the Agents tab, press `,n`, type, and press `Ctrl+S`. This opens the Add
note dialog the Beads pane already has, including its choice to stop the agent's
monitor. No new interrupt logic is needed. The work is finding the right bead for a row,
making the dialog safe, and making it say what will happen.

The design comes from the research report linked above. It is not repeated here except
where a phase needs it.

## Changes to the original request

1. **"Interrupt the agent" means "stop its monitor".** That is all `sase bead note -i`
   does. It cannot break into a working model turn; `,k` (hijack) does that. The dialog
   says so by showing when the agent will see the note.
2. **The dialog's bugs are fixed first.** A faster way in makes them more likely.
3. **The row's bead is the one its agent is assigned.** A bead the agent read, created
   or launched is a different agent's work.
4. **One note goes to one bead.** With several rows marked, the highlighted row counts.

## What the code adds to the report

These points were checked at sase `5325477262` and sase-core `a6d7a306`.

- **A second way to lose a result.** `_submit_session_worker` names workers
  `session-<number running>-<pid>`. When an older worker finishes while a newer one
  runs, the next worker reuses the newer one's ID and replaces its completion callback.
  That note's result, its error and its requested stop are then dropped silently.
  Letting notes save side by side makes this common, so `flow` fixes it.
- **Order matters.** The store's write lock lets notes take turns, but not in the order
  they were sent. `flow` keeps the order.
- **The core pin moves by itself.** When one declaration commits both repositories, the
  host writes the new sase-core commit into `sase-core-revision.txt`. Nobody edits it by
  hand.
- **The row rules hold on recent data.** In 1,768 recent sessions, 962 had a bead, 152
  of those had a turn that records none, and no session had two different beads. In all
  133 epic clans whose phase members name an epic, that epic matched both the clan's
  name and its land agent.

`decisions:live-bead-not-snapshot` is why a note is the right channel to a running
agent. `decisions:rust-core-required` puts the new row field in sase-core.
`decisions:project-labels-never-keys` means toasts and the dialog never show a project's
directory key.

No feature flag is needed. Each phase leaves the app complete, and nothing is removed.

## Phase `flow`: shared, loss-proof note flow

Today `action_beads_add_note` in
`src/sase/ace/tui/actions/_artifacts_beads_mutations.py` needs a mounted Beads pane and
a selected pane row. Move the flow into its own module under
`src/sase/ace/tui/actions/`. Its input is a project, a bead ID and an "after save"
callback. The Beads pane's `N` becomes its first caller and passes its pane refresh.
Other bead mutations keep using `_submit_bead_mutation`.

**How the flow works**

- The dialog opens at once. A thread worker then finds the project's primary checkout
  (`resolve_primary_workspace_for_project`) and reads the bead fresh from the project's
  store. Never write through an agent's workspace; it can be reused while the person
  types. Attachment paths resolve against the primary checkout.
- If the store or the bead cannot be found, the dialog says so, keeps the text and
  refuses to save.
- Read the bead again just before composing the note, so `@attachment:` reuse sees
  current notes.
- Saving goes through the same `bead_store_mutation`, attachment upload and
  `watch_person_changes` steps as today.

**Bugs to fix**

| Bug                                                                             | Fix                                                                                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A second note sent while the first saves is refused after the dialog has closed | Give each note its own worker with no shared `dedup_key`, and drop `exclusive=True` from the authoring worker. Notes on one bead save in the order sent. Each worker is submitted at once, so the quit warning counts it.                                                                                                   |
| A worker can take over another's ID and callback                                | Name session workers from a counter that never repeats in a process.                                                                                                                                                                                                                                                        |
| A failed save loses the text                                                    | Keep the text until the store confirms it. On failure, reopen the dialog with the text and the error. If a prompt or another dialog has the focus, keep it as that bead's draft and say in a toast how to reopen it. Never drop either text when a draft already exists.                                                    |
| The box can stop a different monitor                                            | `interrupt_choice` returns the monitor's ID with its wording, and the result carries that ID. `interrupt_for_note` takes an optional expected ID. If the agent now waits on another monitor, or on none, the note is saved, nothing is stopped, and the reply says so. The command line passes no ID and behaves as before. |
| A restored tick counts while hidden                                             | When the dialog reopens with a tick, Save waits for the lookup. If the same monitor is still there, it goes ahead. If not, or if the lookup fails, clear the tick, stay open and say why.                                                                                                                                   |
| `Ctrl+T` does nothing outside the Beads pane                                    | Bind the configured `beads_toggle_note_audience` key to an action of the dialog itself.                                                                                                                                                                                                                                     |
| The Agents tab shows the new note 30 to 60 seconds late                         | After a save, forget that bead's entries in the 60-second association cache, the enrichment peek cache, the session preview cache and the `plan-bead` header lane, then let the caller refresh. Drop only that bead's entries.                                                                                              |

**Drafts.** Keep drafts in memory, keyed by project and bead, and shared by every place
that opens the dialog. Clear a draft once its text is saved.

> [!decision] keep_draft `Esc` keeps non-empty text and the attachment choice as the
> draft. Reopening the dialog for that bead restores them. It never restores the stop
> choice.

> [!decision] keep_draft = no `Esc` discards the text, as today. Drafts then exist only
> for saves that failed.

**Tests.** A second note sent during a slow save is stored, and both keep their order. A
worker that starts after an older one ends does not take a running worker's ID. A failed
save reopens with its text, or becomes a draft behind another dialog. A monitor that
changes while the person types keeps running. A restored tick never saves before the
lookup answers. The dialog opens and saves with no Beads pane mounted. `Ctrl+T` works
over the Agents tab. Saving forgets only that bead's cached entries. Extend
`tests/ace/tui/test_artifacts_beads_interrupt.py`,
`tests/ace/tui/modals/test_bead_note_modal.py` and
`tests/test_bead/test_bead_note_interrupt.py`.

## Phase `keys`: Add note from an Agents-tab row

**Carry the bead on the row.** The compact row data drops `bead_id`, though the full
record has it.

- In sase-core (open it with `/sase_repo`), add an optional `bead_id` to
  `AgentArtifactListMetaWire` in `agent_scan/list/wire.rs` and fill it in
  `agent_scan/list/project.rs`. Do not raise the schema version: old readers ignore the
  field and new readers default it.
- In sase, add it to `src/sase/core/agent_scan_list_wire.py`, to `Agent`
  (`_agent_state_plan.py`), and to all three loaders (`_compact_meta_enrichment.py`,
  `_meta_enrichment_wire.py`, `_meta_enrichment_filesystem_impl.py`).
- Commit both repositories in one declaration so the host moves the pin.

**Choose the bead.** Add one memory-only function in `src/sase/ace/tui/models/` that
takes a row and the loaded rows and returns either a bead or the reason there is none.
It is presentation glue over loaded rows, so it stays in Python, next to the existing
Python rule in `assigned_bead.py`. The footer, the palette and the action all use it.

| Selected row                                                               | Bead                                                                                                                  |
| -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Agent, session, or any turn in a session, including monitor and gate turns | The session's bead: `phase_bead_id`, then `bead_id`, from the selected turn, else from any other turn of that session |
| Workflow step                                                              | Its parent row's bead                                                                                                 |
| Clan                                                                       | The epic that its phase members name in `epic_bead_id`; otherwise the one bead its members share                      |
| Old row with neither field                                                 | The bead in its name (`derive_agent_bead_id_from_name`), if that bead exists                                          |
| Finished agent                                                             | Its bead; the dialog warns that the agent will not see the note                                                       |

Check the epic rule before the shared-bead rule. A clan with only one phase loaded would
otherwise point at that phase.

Never use a single row's own `epic_bead_id`. SASE also writes it on planners after they
launch an epic, so the note would reach the epic's land agent.

**When there is no bead, say why** in one toast:

- No row, a group or a whole panel is selected: "Select an agent first."
- A clan member with no bead whose clan has one: "`research.sase-24c.cdx` follows no
  bead. Select its clan to add a note to `sase-24c`."
- A clan whose members follow different beads: ask the person to select one agent.
- Any other row: "`<agent>` follows no bead."

> [!decision] archived_rows On an archived row, `archive_read_target` supplies the
> hydrated agent and the same rules pick its bead. Add note stays out of
> `ARCHIVE_LIVE_ONLY_ACTIONS`.

> [!decision] archived_rows = no Add the action to `ARCHIVE_LIVE_ONLY_ACTIONS` with its
> key label, so the key explains that the Archive is read-only and the palette hides it.

> [!decision] remote_rows On a remote row, use only the bead in the row's name, and only
> when this machine has that project's bead store. Offer no stop choice. The delivery
> line says the agent sees the note after its machine syncs its beads. A remote row
> whose name gives no bead gets a toast that names `sase bead note`.

> [!decision] remote_rows = no On a remote row, a toast names the machine and the
> `sase bead note` command to run there. Add the action to the palette's
> `_REMOTE_AGENT_LOCAL_COMMANDS`.

**Add the key**

> [!decision] note_key = leader_n Add `add_bead_note: "n"` to the leader keys in
> `src/sase/default_config.yml` and `mode_keymaps.py`, and handle it in
> `_leader_mode.py`. On the Agents tab it opens the dialog for the selected row. On the
> Beads pane it does what `N` does, and `N` stays. Anywhere else it does nothing. Show
> `n bead note` in the leader footer only when the selected row has a bead; both callers
> of `update_leader_bindings` must pass this. Keep it out of the normal footer, which
> shows no leader chords.

> [!decision] note_key = upper_n Add an Agents-tab app action on `N`, shared with
> `beads_add_note` by tab as other keys already are. Move `edit_agent_tribe` to a new
> leader key `,N`, and update its Archive guard label, help and docs. Show `N bead note`
> in the normal Agents footer only when the selected row has a bead. Leave `,n` unused.

- `,,` opens a fresh dialog for the row selected now. It never repeats the text or the
  stop.
- Add the key to `?` help (Agents and Beads sections) and to the command palette, which
  hides it when the row has no bead.
- After a save, refresh the selected row's detail through the existing refresh path, but
  only if that row is still selected.
- All of this is memory-only on the event loop. Finding the bead does no file reads.

**Docs.** Run `just fix` for the generated keymap page and the Footprint catalog. In
`docs/reference/tui/agents-tab-modes.md`, add a short paragraph on which bead a row
uses. In `docs/reference/work-units/bead-attachments.md`, extend "From the Beads pane"
to cover the Agents tab. In `docs/reference/upgrading/tui.md`, update the `,n` line,
because `,n` used to jump to a Patch. Stay within each page's word budget.

**Tests.** One case per row kind above, including a monitor turn whose own record names
no bead, a research-swarm planner and its clan, a member with no bead, an epic clan with
one loaded phase, and a planner that launched an epic. The key works before the Beads
pane was ever opened, and does nothing while a prompt has the focus. `,,` starts blank.
The footer, palette, Archive and remote rules match the decisions. Add a compact-row
test in both repositories, and run `sase tool run check` in both.

## Phase `dialog`: a dialog that says what will happen

```text
╭──────────────────────────────────────────────────────────────────────╮
│                        Add note · ◆ sase-23i                         │
│                    Return JSON from the exporter                     │
│ ╭──────────────────────────────────────────────────────────────────╮ │
│ │ Stop. Use tests/fixtures/new instead.                            │ │
│ │                                                                  │ │
│ ╰──────────────────────────────────────────────────────────────────╯ │
│ @path attaches a file · Tab completes · @@ types a plain @           │
│ Attachments: automatic                                        Ctrl+T │
│                                                                      │
│ ◷ sase-23i sees this when its monitor finishes.                      │
│ [ ] Stop `just check` now (8m so far)                         Ctrl+R │
│                                                                      │
│             [   Add note  Ctrl+S   ]   [ Cancel  Esc ]               │
╰──────────────────────────────────────────────────────────────────────╯
```

**Say who sees the note, and when.** Add a public function to
`src/sase/bead/changes/outlook.py`, beside the sentences the save reply already uses. It
returns the state, the agent and one line for one bead. Naming the agent also shows when
a bead has moved to someone else, whose monitor is the one that would stop.

| State                | Line                                                   | Stop choice                             |
| -------------------- | ------------------------------------------------------ | --------------------------------------- |
| Waiting on a monitor | `<agent>` sees this when its monitor finishes.         | Yes                                     |
| Working              | `<agent>` sees this after its next sase command.       | No                                      |
| Waiting for you      | `<agent>` sees this when you answer it.                | No                                      |
| Between turns        | `<agent>` sees this when its next turn starts.         | Only for a monitor that has not started |
| Finished             | `<agent>` has finished and will not see this.          | No                                      |
| On another machine   | `<agent>` sees this after `<machine>` syncs its beads. | No                                      |
| No agent             | No agent is working on this bead.                      | No                                      |

- Keep the existing "SASE is not tracking what it reads" case, in the same short style.
- When several agents work on the bead, the line names the assigned one and adds "(+1
  more)".
- For a bead store inside the project's own repository, or when the lookup fails, leave
  the line blank. Never guess.
- Run the delivery lookup and the stop lookup in one worker. The first takes about 0.65
  seconds when cold, so the dialog must be usable before it returns.

**Make the stop choice unmistakable.** The box always starts off, even on a monitor row.
Ticking it does three things: the line becomes "Stops the monitor and restarts
`<agent>`.", the line and the box turn amber, and the button reads **Add note & stop**.

**Fix the look**

- Draw the box as `[ ]` and `[✓]`. Today it draws an `X` either way, and only the colour
  changes.
- Mute the hint text, and right-align the key names.
- Reserve the two status rows from the start, so the buttons never move.
- Keep the dialog to 21 rows at 80×24. The hint is one line, and an error replaces it.
- Below 24 rows, shrink the editor and drop the padding so the buttons stay visible.
- Shorten long agent names in the middle, never the end of the sentence. Show commands
  and names as plain text, never as markup.

**Tests.** One case per state above. Ticking changes the line, the colour and the
button, and moves nothing. The buttons stay visible at 120×40, 80×24 and 65×20. PNG
snapshots cover the ticked, unticked, working and finished states at 120×40 and 80×24.
Update them with targeted `just fix-tui-screenshots` selectors and inspect every changed
image. Update the dialog description in `docs/reference/work-units/bead-attachments.md`.

## Phase `proof`: end-to-end proof from the Agents tab

`tests/fakey/test_bead_change_e2e.py` already proves that the note flow restarts an
agent, but it calls the flow directly. The research never stopped a real monitor from
the Agents tab.

- Add an end-to-end test on that harness: load the waiting agent as an Agents-tab row,
  press the key, tick the stop, save, and check that the real monitor stops and exactly
  one follow-up starts with the note.
- Add the same path without the tick: the monitor keeps running, and its follow-up leads
  with the note.
- Add PNG snapshots of the dialog over the Agents tab and of the footer with and without
  the key's hint.
- Capture the real app with `sase screenshot`, look at it, and fix what is wrong. Use
  test data only. Never add notes to real beads or stop a real agent's monitor.

## Checks in every phase

Run `just fix`, then `sase tool run check`. Read `ace.md`, `tui.md` and
`lint_and_test.md` first. Phases that change rendered output also run targeted
`just fix-tui-screenshots`.

## Landing

The land agent checks the goal above against the landed code. In particular, it checks
that no path loses typed text and that only the monitor named in the dialog can be
stopped.

**Before closing this epic**, it records the return on the sponsoring bead, with the
real plan ref filled in:

```bash
sase bead return sase-24c -o done \
  -s "Add a bead note from any Agents-tab row, with a choice to stop the agent's monitor" \
  -v "On the Agents tab, select a working agent, press ,n, type a note and press Ctrl+S; the dialog says when the agent sees it" \
  -e <this plan's ref or URL> \
  -e research:202612/agents_tab_bead_notes/agents_tab_bead_notes__final.md
```

If `note_key` was answered `upper_n`, write `N` instead of `,n`.

## Left out

- **Saved / Shown / Read** beside notes on the Agents tab, as the Beads pane shows. This
  is the best next step. The land agent files it with `/sase_new_task`.
- One note for several marked agents.
- A process that leaves the monitor's process group can survive the stop (`sase-23x`).
  The command line has the same limit.
- Stray Patch keys on the Agents tab (`sase-24d`). Neither key choice depends on it.
