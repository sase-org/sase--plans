---
tier: epic
title: Reboot from the TUI
goal: From the TUI, a person can preview, start and cancel a careful reboot of this
  machine. After any restart they can see on the Agents tab what came back, and continue
  every paused agent with one key.
phases:
- id: screen
  title: The reboot screen
  size: medium
  depends_on: []
  description: 'screen: add Reboot to the Q menu and the command palette, and one
    screen that previews the restart, runs the shared engine as a live checklist,
    asks its questions, and can cancel until the order.'
- id: return
  title: What came back
  size: medium
  depends_on: []
  description: 'return: show one line above the agent list after a restart until it
    is dealt with, and a Details view that lists each agent with its reason and jumps
    to it.'
- id: continue
  title: Continue the paused agents
  size: medium
  depends_on:
  - screen
  - return
  description: 'continue: add one key that continues all paused agents, word the recovery
    panel for a reboot, and join the reboot screen to the return line.'
proposed_by: bbugyi200.athena.sase-252.1.9
proposed_with: claude/opus
parent_bead: sase-252.1.9
create_time: 2026-12-28 23:52:51
status: done
bead_id: sase-252.1.9.1
---

- **PROMPT:** [prompts/202612/tui_reboot.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/tui_reboot.md)
- **PARENT:** [202612/seamless_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)
- **BEAD:** [sase-252.1.9.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-252/sase-252.1.9.1.md)

# Plan: Reboot from the TUI

This is phase `tui` (`sase-252.1.9`) of `plan:202612/seamless_reboots.md`. The mockups
are in `research:202612/seamless_reboots/seamless_reboots__final.md`.

## What exists already

The restart itself is done. This epic adds a second caller and a view.

- `run_reboot(ui, ...)` in `src/sase/reboot/operation.py` is the whole operation. It
  runs in the thread of its caller, and everything a person sees or decides goes through
  the `RebootUI` protocol in `operation_models.py`. `TerminalRebootUI` in
  `src/sase/main/_reboot_terminal.py` is the working example.
- `preview_reboot()` returns grouped, display-safe rows. It changes nothing.
- `agent_statuses(state)` in `src/sase/reboot/status.py` returns, by turn directory,
  what `sase reboot status` prints. An agent can be continued now when its `action` is
  `resume`.
- `sase reboot resume -a` continues every eligible pause once.
- Paused rows already read `⏻ PAUSED · reboot` in the Agents tab.

## Rules for every phase

- **No second engine.** The rules stay in the core and the steps in `run_reboot`. The
  TUI only shows and answers (`decisions:rust-core-required`).
- **Only a person reboots.** The screen shows the engine's refusal inside an agent or
  monitor and offers no way around it.
- **Nothing slow on the UI thread or in Textual's message pump.** Read
  `sase/memory/tui_perf.md` through the memory skill first.
- **No test reaches the real reboot.** Inject the helper, as
  `tests/_reboot_operation_helpers.py` does. Never run `sudo`, reboot, or pause a real
  agent while working on this.
- Update the `?` help, the keymap docs and `default_config.yml` with every key. Update
  goldens with `just fix-tui-screenshots`, and look at each changed image. Pin the
  hostname, clock and time zone in fixtures.
- Record discovered work as `PROPOSED FOLLOW-UP:` notes on the phase bead.

The parent's decision `unplanned_restart = ask` is why "continue all" matters. No memory
note is edited in this epic: the two authorized edits belong to other phases.

## Phase `screen`

### Entry points

- A fourth choice in `QuitOptionsModal`: `4` / `b`, "Reboot <machine>…", "Shows what
  happens to each agent first."
- A palette command "Reboot <machine>…" on all tabs, with no key of its own.

Both open the same screen. Neither goes through the quit confirmations, because nothing
is lost by looking.

### The preview

Load `preview_reboot()` in a worker and show a loading state meanwhile.

```text
╭─ Reboot athena ──────────────────────────────────────────╮
│  ●  5 working      pause, then continue where they were  │
│  ◌  8 waiting      keep their place in line              │
│  ◆  1 committing   finishes first, usually under 3 min   │
│                                                          │
│  Needs you afterwards                                    │
│  ▲  notes-cleanup  has no workspace to keep              │
│                                                          │
│  3 approvals stay open.                                  │
│                                                          │
│  y Reboot athena    w Let agents finish    esc Cancel    │
╰──────────────────────────────────────────────────────────╯
```

- Leave out empty groups. Name every agent that needs the user, stays stopped or is
  unchanged. Include watched commands that will be handed over.
- With `reboot.recover_agents` off, say so and list the agents that would have returned
  under "Needs you afterwards", as `preview_lines` does. Move that grouping into one
  shared function so the terminal and the TUI cannot disagree.
- If the preview has problems, show them in place of the keys and offer only `esc`.
- An empty machine says "No agents are working or waiting."
- `y` starts. `w` appears only when agents are working. It opens the existing duration
  picker (10 minutes, 30 minutes, 1 hour, 2 hours). Picking a time starts the restart
  with that wait, and `esc` returns to the preview.
- No button has focus at the start, and Enter does nothing.

### Agree to what was shown

`run_reboot` makes its own preview today. With `yes=True`, an agent that appeared
between the two previews would count as agreed to. Add an optional argument for the
preview the person already agreed to. The engine then uses exactly that, skips `show`
and `confirm`, and reports or asks about anything new, as it does now. The CLI does not
change.

### The checklist

After `y`, the same screen becomes a checklist:

```text
  ✓ Password
  ✓ Commits finished
  ● Pausing agents            3 of 5 saved
  ○ Rebooting

  esc Cancel and continue everyone
```

- **Thread.** Run the engine in its own daemon thread, not in a shared executor, because
  leaving the TUI must not wait for a rollback. Send steps to the UI without blocking
  the engine. `canceled()` only reads a flag.
- **Draft.** Before the thread starts, save an unsent prompt draft with the stash used
  for quitting. If that fails, show the existing error and do not start.
- **Password.** The UI thread must stay inside `suspend_for_external_tool` while the
  engine's thread runs `sudo`. So ask the UI thread to suspend, wait until it has, and
  release it in a `finally`. The engine must not wait on the UI thread in between, or
  both hang. Ctrl-C at the prompt cancels the restart and must not end the TUI. If the
  terminal cannot be handed over, fail with a plain reason.
- **Waiting.** Show who is still finishing and the time left. Show agents that are new
  since the preview.
- **Questions.** Show the engine's four questions in the same screen with the affected
  agents, and only the choices it offers. Use the terminal's wording and keys. Move the
  labels to a shared place instead of copying them. When `ended()` turns true, take the
  question away.
- **Cancel.** `esc` and Ctrl-C cancel at any step before the order, including during a
  question. Afterwards the screen says that it cannot be canceled any more.
- **The end.** If the machine did not restart, say why and what became of the paused
  agents: continued, queued, still waiting, or needing review. If recovery is
  unfinished, say that it goes on in the background. `esc` then closes.
- **Leaving.** While the engine runs, the quit keys act as cancel, and the automatic
  restart after an update waits. If the TUI ends anyway, set the cancel flag and give
  the engine a few seconds. The recovery job finishes the rest.

Real `sudo` keeps running after the password while Textual reads keys from the same
terminal. No test here can cover that. Add a `PROPOSED FOLLOW-UP:` note asking phase
`sase-252.1.10` to check `esc` after the password in its virtual machine.

### Tests

- Every preview group, an empty machine, recovery switched off, each kind of refusal,
  and long names at 80×24.
- An agent that appears after the preview is reported, and a new risk is asked about.
- Cancel at the password, while waiting, during each question, and while pausing. Each
  leaves every agent running. A key after the order changes nothing.
- A wrong password, a terminal that cannot be suspended, Ctrl-C at the prompt, a failed
  draft save, a helper that dies, and the TUI closing midway.
- The UI keeps handling keys while the engine waits or pauses.
- Snapshots: preview, narrow preview, refusal, checklist while pausing, one question,
  and a canceled result.

Docs: `docs/reference/tui/global-controls.md` (now four choices), and a short "From the
TUI" part in `docs/reference/automation/reboot-recovery.md`.

## Phase `return`

### The line

One line across the full width of the Agents tab, directly above the list and detail
panels. It takes no space when it is hidden.

```text
⏻ athena restarted 10:37 · 12 of 14 back · 1 starting · 1 needs you   ,b Details
```

- `N of M back` counts the agents and commands that were expected back. It leaves out
  those that stay stopped or were never touched. Add `starting`, `paused` and
  `needs you` only when they are not zero. A restart on another day shows its date.
- While the scan is unfinished, say `still looking`.
- When space is short, drop parts from the middle, never the machine, `needs you` or the
  key.

| Newest restart on this machine      | The line                                                |
| ----------------------------------- | ------------------------------------------------------- |
| None on record                      | Hidden                                                  |
| Planned and under way               | `⏻ athena is about to restart`                          |
| Agents are returning                | Counts, as above                                        |
| Finished, agents still paused       | Counts, until none is paused                            |
| Finished, some need you             | Counts, until Details has been opened                   |
| Finished, everyone is back          | Hidden                                                  |
| Called off, agents still continuing | `⏻ Reboot of athena was called off · 3 of 4 continued`  |
| Called off and finished             | The same with the reason, until seen                    |
| Record cannot be read               | `⏻ Cannot read the restart record · sase reboot status` |

The called-off rows settle note 6 on `sase-252.1`: today nobody is told when the
recovery job calls off a reboot.

**Seen.** Remember the newest restart ID that a person has seen, next to the restart
record. Do not use a `.json` name, because the recovery job wakes on those. Opening
Details marks it, and so does `sase reboot` when it prints that it was called off. A
missing or damaged marker means "not seen".

### Reading it

- Put the counts and the choice of row in one pure function in `src/sase/reboot/`, built
  on `agent_statuses`. The widget only draws the result.
- Add a stat-only `reboot` token to the surface tokens. It covers this machine's restart
  record, the seen marker and the directory of hijack records, since a pause can end
  without the restart record changing.
- On the normal refresh tick, read the record in a thread only when that token has
  moved. A quiet tick opens no file. Nothing is read before the first paint.
- Keep the last good line if one read fails. Show the error row only when it repeats.

### Details

`,b` opens Details, and so does clicking the line. It works at any time and shows the
newest restart, even a finished one. The mockup's `↵` is not used because Enter already
acts on the selected agent.

- Group the agents: needs you, paused, starting, back, stays stopped. Each has its name,
  its reason and any warning or deadline from `sase reboot status`.
- `j`/`k` move. Enter closes Details and selects the agent, using
  `navigate_to_named_agent` with the turn directory. If the agent is not loaded, say so
  and show its command.
- It follows the same data as the line, so it updates while agents return and keeps the
  selection.
- With no restart on record, it says so.

Add `,b` to the leader keymap and the palette ("Show what came back after the reboot").

### Tests

- The line at each row of the table, and from the first scan to settled.
- Counts with carried agents, handed-over commands, stopped agents and a repeated
  restart.
- A quiet tick reads nothing. A changed record is read once, off the UI thread.
- Seen survives a TUI restart, and a newer restart is shown again.
- Details updates in place, jumps, and handles an agent that is gone.
- Snapshots: the line while returning, with paused agents and called off, at 120 and 80
  columns, plus Details.

Docs: the Agents tab pages and `docs/reference/automation/reboot-recovery.md`.

## Phase `continue`

### One key continues all

`b` on the Agents tab, named `continue_paused_agents`, "bring back N" in the footer.

- It appears in the footer, and works, only while at least one agent on this machine can
  be continued now. The number is exactly those agents. Use the data that `return` keeps
  in memory. A missing or unreadable record means zero.
- It acts at once. The agents were paused by SASE and continue in place.
- Run `sase reboot resume -a` as a durable proc, so closing the TUI does not stop it.
  Allow one at a time, and put the outcome in one toast: how many continued, how many
  wait and why, and how many were refused.
- Interrupted commits and unsaved work are never continued by this key. The count leaves
  them out, and Details says why they need the user.
- Offer the same key inside Details, and in the palette while it is available.
- `b` is used today only on Artifacts (rebase, bead issues). Register those pairs as
  tab-disjoint and make sure that `rebase` cannot fire on the Agents tab.

### The recovery panel

Enter on one paused agent opens the existing panel. For a reboot pause only:

- The title is `⏻ Continue <agent>`, and it says "paused", never "hijacked", in the
  header, the badges, the choices and the toasts.
- It explains why: "athena restarted at 10:37 while this agent was working."
- **Continue** is the default choice instead of Escalate. If the pause has a warning
  about an unfinished commit or unsaved work, show the warning and choose nothing by
  default.

A person's own hijack looks exactly as it does today. Take the origin from the hijack
record, not from the status text.

### Join the two halves

When the reboot screen has shown that a restart was called off and everything is
accounted for, mark that restart as seen. Otherwise the line would repeat what the
person just read.

### Tests

- The key and its footer entry with zero, one and several paused agents, on other tabs,
  while typing a prompt, and with a remote row selected.
- Two presses start one proc. Part of the agents deferred or refused.
- An agent with an unfinished commit is neither counted nor continued.
- The panel for a reboot pause, for one with a warning, and for a person's hijack.
- One full pass with the real store: a crash leaves two agents paused, the line shows
  them, `b` continues both, and the line goes away.
- Snapshots: the footer entry and the reboot recovery panel.

Docs: `keymaps.md`, `agent-statuses.md`, the recovery panel section in
`agents-tab-modes.md`, and `reboot-recovery.md`, which should name the key next to the
command.

## Landing

Check these together, not only by phase:

- From `Q` to the order, a person can always cancel, and every agent is then running.
- Neither entry point can reboot without `y` or a chosen wait time.
- The TUI and `sase reboot -n` agree about the same machine.
- After a plain restart, a person who only opens the TUI learns what is paused and can
  continue all of it with one key.
- No agent is missing from both the counts and Details.
- A quiet TUI does no extra file reads.
- No automated test can reach the real reboot.

Run `just check` and the visual lane. Pass every `PROPOSED FOLLOW-UP:` note on,
including the one for `sase-252.1.10`. Then close `sase-252.1.9` with what was verified.
Leave `sase-252.1` and `sase-252` open.
