---
tier: epic
title: Pick the urgency level while you review a plan
goal: Every plan review shows the urgency level and what it means right now. Bryan
  can change it in two keys in the TUI, with a CLI flag or with a Telegram button.
phases:
- id: answer
  title: What a picked level does
  size: medium
  depends_on: []
  description: 'answer: make a picked level beat inherited limits, survive feedback
    and retries, add sase plan approve -u, and build the one list of levels that every
    screen reads.'
- id: screen
  title: The urgency card and picker
  size: medium
  depends_on:
  - answer
  description: 'screen: add the urgency card to the plan review, the level picker
    behind the u key, and the same picker in Custom Approval.'
- id: telegram
  title: The level in Telegram reviews
  size: small
  depends_on:
  - answer
  description: 'telegram: add an urgency button to Telegram plan reviews, with the
    same levels, default and start estimate.'
proposed_by: bbugyi200.athena.sase-2b9--review
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-2b9
create_time: 2027-01-01 17:37:10
status: wip
bead_id: sase-2b9.1
---

- **PROMPT:** [prompts/202701/plan_gate_urgency.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202701/plan_gate_urgency.md)
- **BEAD:** [sase-2b9.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2b9/sase-2b9.1.md)

# Plan: Pick the urgency level while you review a plan

Sponsoring bead: `sase-2b9`. This completes the approval-panel part of the approved
Urgency Profiles plan. Both documents below belong to the `dev` project. The plan sets
the order in which limits apply, and the report explains why:

```bash
sase artifact read -p dev plan:202701/urgency_profiles.md "<why>"
sase artifact read -p dev research:202701/urgency_profiles/urgency_profiles__final.md "<why>"
```

## Before you approve

**Set the approval panel's Wait to `bead=dev-66.1.4,bead=dev-66.1.6`.** This builds on
both phases of Urgency Profiles.

- `dev-66.1.4` adds an Urgency field to Custom Approval and carries the answer to the
  coder or the epic.
- `dev-66.1.6` adds a level field to the wait editor.

**Why that field is not enough.** It sits behind `c`, so most reviews would never show
the level. It covers only the TUI. And a limit from the planner's prompt can silently
cancel the level you pick.

## What changes for you

| You do                                      | You get                                                           |
| ------------------------------------------- | ----------------------------------------------------------------- |
| Open any plan review                        | A card with the level, its limit, and whether the work starts now |
| `u` `1` `Enter`                             | Approved at U1                                                    |
| `u`                                         | Every level side by side, with descriptions                       |
| `j` to the card, then `h` / `l`             | One level more urgent / less urgent                               |
| Nothing                                     | The level the work would have had anyway, as today                |
| Pick U1, then send feedback                 | The next review defaults to U1                                    |
| `sase plan approve my_plan -u 1`            | The same from a shell                                             |
| Tap **Urgency** on a Telegram review        | The same from your phone                                          |
| Review a plan with no `urgency:` configured | Exactly today's screen                                            |

### The card

It sits between Decisions and Verdict, and looks like a decision card. Its height never
changes, so nothing jumps while you step through levels.

```text
 ▌Urgency                     ‹ U3 ★ ›
 ▌Normal work.
 ▌24 units · p10 · waits for 6 units

  Verdict
  ☑ 🚀 Launch coder   ☑ 💾 Commit plan
  1 ✅ Tale   2 ✖ Reject   3 💬 Feedback

  → coder + commit · model @small
```

After picking U1, the card, the summary and the Enter badge all name it:

```text
 ▌Urgency                     ‹ U1 ● ›
 ▌Needed today. May fill the machine.
 ▌32 units · p5 · starts now

  → coder + commit · model @small · U1          Enter=Tale · U1
```

`★` is the default and a gold `●` is your change, as on decision cards.

### The picker

This example assumes a coder weighing 4 units and no other waiters.

```text
╔═ Urgency · coder ═══════════════════════════════════════════════════════════╗
║   U0    Drop everything. The planner goes first too.  48  p1   starts now   ║
║   U1    Needed today. May fill the machine.           32  p5   starts now   ║
║   U2    Next up, ahead of normal work.                28  p8   waits for 2  ║
║ ▸ U3 ★  Normal work.                                  24  p10  waits for 6  ║
║   U4    When there is room.                           20  p20  waits for 10 ║
║   U5    Background upkeep.                            16  p30  waits for 14 ║
║                                                                             ║
║   athena · 26 of 32 units in use · ● Active                                 ║
║   0-5=Pick  j/k=Move  enter=Pick  r=Default  esc=Back                       ║
╚═════════════════════════════════════════════════════════════════════════════╝
```

This answers the real question, "which level starts this now?", without any arithmetic.
"Starts now" is green. The words carry the meaning, so nothing depends on color.

## Rules every phase follows

**A level you pick beats every limit you did not type in this review.** Without this
rule, a planner launched with `%q(0.5x, role=worker)` would ignore your pick, because a
role line ranks above a level. The approved plan gives the wait editor the same rule.

| Where a limit or priority came from      | After you pick a level                          |
| ---------------------------------------- | ----------------------------------------------- |
| The planner's `role=worker` line         | Its capacity and priority go. Its weight stays. |
| The planner's own `%u`, or a job's level | Replaced                                        |
| Capacity typed in Custom Approval        | Kept. The level still sets the priority.        |
| `%q` in Additional prompt                | Kept, value by value                            |
| `%u` in Additional prompt                | Replaced. With no pick, it counts.              |

**No pick sends nothing.** Use the first level set by Additional prompt, the planner's
`%u`, the job or `default_level`. Picking `★` again also sends nothing.

**A level never changes weight.** Save a pick as `typed`. Leave defaults unset and keep
the source of inherited levels. Look up limits and priorities at each queue check.

**The card shows what will really apply.** With no pick and a role line, it says
`16 units (role line)`, not the level's 24.

**"Starts now" is an estimate, never a promise.** If it can't be worked out, leave that
part off. Never guess, and never block an approval on it.

**Other rules:**

- The gate field is called `urgency` and holds the level's number. If `dev-66.1.4` chose
  another name, use that one everywhere.
- Check the gate's stored input and result schemas. Without approval support, hide the
  picker and card and refuse `-u` on that gate. If only feedback lacks the field, warn
  anyone with a pick that feedback won't carry it and omit it from that answer.
- If the `urgency:` block is broken, show `⚠ Urgency is off: <first problem>` in the
  card and let the approval go ahead without a pick.
- **Extend the code that carries `capacity` and `weight`. Don't write a second path.**
  Start from
  `rg -n "urgency|weight" src/sase/*plan* src/sase/notification_gates src/sase/ace/tui/modals src/sase/ace/tui/actions/agents`.
- Queue rules belong in `sase-core` (`decisions:rust-core-required`). Open other
  repositories with `/sase_repo`, and run the memory command that each one prints first.
- No feature flag. Without an `urgency:` block nothing changes.
- Read `docs_writing.md` before editing docs. Each phase documents what it adds.
- Finish with `sase tool run check` in each changed repository
  (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).

## Phase `answer`

**Check first** that `dev-66.1.4` and `dev-66.1.6` are closed and on master. If not,
wait with `/sase_monitor`. Then confirm each of these, and build here whatever is
missing:

- The approve option of tale, epic and legend gates takes the level. A tale sends the
  same input to approve and commit, so both must accept it. Only approve uses it.
- The level reaches the coder's prompt, and the epic through `sase bead work -u`.
- Validate against the live levels before accepting approval or feedback, even when
  urgency is the only queue field. Accept `0`. Refuse unknown levels with the available
  levels and descriptions while the gate is still open.

Then:

1. **One list for every screen.** Add a helper beside `weight_defaults` in
   `approval_weight.py`, and move the shared part out of the TUI package so that the CLI
   and Telegram can use it. For one plan it returns:
   - each level's number, description, limit, priority and start estimate
   - the default level and where it came from
   - the profile, the units in use and the machine's limit
   - the first config problem, if there is one
2. **The start estimate.** Preview each level separately from the same queue request.
   Add one waiter with the level, weight and overrides that approval would give it.
   Include inherited limits for `★` and any edits in Custom Approval. Run the profile
   preview from `dev-66.1.1` with the current profile so agents ahead count. Return
   `starts now`, `waits for <n> units`, or `waits` with the core's reason. Extend the
   preview in `sase-core` if needed. For an epic or legend, estimate one worker.
3. **Make a pick win.** In `_run_agent_exec_plan_accept_coder.py`, replace any existing
   `%u` when adding the pick. Only for a review override, clear inherited limits and
   priorities before merging `queue_roles` in `run_agent_helpers_artifacts.py` and
   `run_agent_directive_metadata_build.py`. Apply the same rule in
   `_plan_approval_epic.py` and `epic_queue_flags` so saved and printed resume commands
   agree.
4. **Keep a pick through feedback.** Carry it through the feedback input, result and
   response translation. `plan_gate_turn/followup.py` replays the original prompt.
   Replace any old level there and keep cleared limits from coming back. Save the pick
   as `typed` so U0 covers the replanner too. Reject ignores it.
5. **Keep it through a retry.** `sase plan approve <plan>` can replace a failed coder.
   Use the level saved on that coder, else the planner's. `-u` wins. Check both session
   and standalone launches in `plan_direct_approval_launch.py` for inherited limits.
6. **`sase plan approve -u/--urgency N`.** Read `cli_rules.md` first. Support live gates
   of all three tiers and direct tale approvals. Keep the existing `--kind` rules.
   `--dry-run` prints
   `Urgency  U1 · Needed today. May fill the machine. · 32 units · p5 (default U3)`.
   Without `-u` it prints the default and its source. Refuse `-u` with `--kind commit`
   because no agent starts.
7. **`sase gate answer -i <id> -k plan -o approve -o commit --set urgency=1`** works,
   and `sase gate show` describes the field.

**Docs:** `plan-cli.md` for `-u`, and `runner-slots.md` for the rule that a pick beats
inherited limits.

**Tests that block release**

1. Set the default worker weight to 2. Approve at U1 with a planner that used
   `%q(0.5x, p=20, w=4, role=worker)`. A tale coder, an epic phase, a large phase's
   coder and a nested epic's lander all get U1's limit and priority, and weight 4.
2. With no pick or after reset, the same planner's worker gets `0.5x`, p20 and weight 4.
3. Capacity 10 typed beside U2 gives a limit of 10 and priority 8. Clear Capacity and
   put `%u:4 %q(p=7)` in Additional prompt. Picking U2 gives U2's limit and priority 7.
4. Start that planner at `%u:2`, pick U1 and send feedback. The next gate defaults to
   U1. Approve unchanged and check the coder gets U1's limit and priority. Fail the
   coder, retry without `-u` and check again. Repeat with U0 and check the replanner
   too.
5. Compare each estimate to real admission from the same starting state, with an empty
   machine, a full one, agents ahead and a capacity override.
6. Remove a picked level before submission. Both approval and feedback leave the gate
   open for correction.

## Phase `screen`

Read `ace.md`, `tui.md`, `tui_perf.md` and `tui_screenshot.md` first.

1. **Load.** Build the list in `load_neutral_plan_modal_data`, off the event loop, so
   the first frame already has the card. The start estimate may arrive later. Until
   then, leave its space blank.
2. **The card.** Reuse the builders in `plan_decision_cards.py`. Put it above Verdict,
   and in the `j`/`k` order between Decisions and Verdict. It never takes the first
   focus.
   - `h` is more urgent, `l` is less urgent, and both stop at the ends. `Space` steps
     and goes round. `r` goes back to `★`. `R` also resets the level wherever it resets
     the decisions.
   - Clicking the card focuses it. Clicking its chip opens the picker.
   - **While the card has focus, a digit picks that level.** Today `2` submits Reject,
     so somebody who means U2 would reject the plan. An unknown level shows a notice and
     submits nothing. Anywhere else, digits work as today.
   - Long descriptions end in `…` here. The picker shows them in full.
   - On a short terminal, shrink to one line: `Urgency  Normal work.  ‹ U3 ★ ›`.
   - With **Launch coder** off, dim the card and say `No agent starts`. Omit the pick
     from the commit-only summary, badge and answer. Turning it back on restores the
     pick.
3. **The picker.** `u` opens it from anywhere in the review. A digit picks and closes at
   once. `Enter`, `j`/`k`, the arrows, a click, `r` and `Esc` work as the mock shows.
   Say where the default came from, such as `★ from the planner's %u:2`. Columns line
   up, and descriptions wrap rather than being cut. If `dev-66.1.6` built a level list
   for the wait editor, turn that into this picker and use it in both places.
4. **Custom Approval.** Its Urgency row opens the same picker with `u`, starts at the
   level picked on the card, and shows the same text. The Capacity row shows the
   effective limit until you type one. If Wait is set, leave the estimate out, because
   the work starts later. The pick survives the **Additional prompt** round trip.
5. **Say it back.** A pick is added to the verdict summary and the Enter badge, and to
   the `Plan response: tale · U1` proc label.
6. **Drafts.** `Esc` keeps the pick for the next time you open this review, also for
   plans without decisions, and after the plan is edited.
7. **Stay current.** Use `update_capacity_report` on the review, Custom Approval and the
   picker. The feed checks every 10 seconds but can skip unchanged reports. Refresh on
   profile changes even when load stays flat, and on return from the picker. Recompute
   off the event loop. A refresh never moves the pick.
8. **The key.** Add `urgency: "u"` to the gate keymap: `default_config.yml`,
   `GateModalKeymaps`, `metadata.py`, `sase.schema.json`, the footer and the help popup.
   It does nothing in custom gates.

**Docs:** the review keys and Custom Approval in `agent-workflows.md`.

**Tests that block release**

1. With the card focused, `2` picks U2 and the gate stays open. With a verdict button
   focused, `2` rejects as today.
2. `u` `1` `Enter` submits U1 for a tale, an epic and a legend. With and without
   decisions, a tale sends U1 for coder + commit and coder alone. Commit alone sends no
   level.
3. With no levels configured, every existing plan-review snapshot is unchanged.
4. New PNG snapshots: the card at the default and after a pick, the card below decisions
   at 90×40, a short terminal, an epic, the picker, Custom Approval, and the
   broken-config line. Run `just fix-tui-screenshots` on those tests and look at every
   image.
5. With athena's example config, switch Active to Inactive at constant load. The picker
   and card keep U2 and change its limit from 28 to 32.

## Phase `telegram`

In `sase-telegram`. Follow `decision_keyboard.py` and `decision_callbacks.py`.

1. **The button.** Every plan review gets `◉ Urgency: U3 ▾`, with or without decisions.
   It shows `●` after a pick.
2. **The list.** Tapping it shows one button per level, such as
   `○ U1 · 32 units · starts now`, with `★` on the default, then `↩ Back`. Picking one
   returns to the review and answers with the full description. A tap never submits.
3. **The answer.** The main button reads `✅ Tale · U1`. Feedback carries the pick too.
   `↺ Reset` also clears it. The settled card says `Urgency: U1` for a pick, read from
   the gate's saved answer, not from the Telegram draft.
4. **Safety.** Save the pick and displayed revision in `GateProgress`. Bind the picker,
   verdict and feedback to that revision. Extend the checks that currently skip reviews
   without decisions in `gate_flow.py` and `decision_callbacks.py`. With an older
   `sase`, no levels, or a gate without the field, show no button.

**Docs:** `docs/inbound.md` and `docs/outbound.md`.

**Tests that block release**

1. A Telegram pick reaches approval and feedback, with and without decisions.
2. In both cases, restart the receiver and check the pick survives. Edit the plan and
   check that old level and approval buttons are refused.

## Landing

1. Install nothing globally yourself (`decisions:global-install-is-human-only`). If
   athena runs an older SASE, ask for the update with `/sase_gate`.
2. On athena, run `sase urgency list`. If it shows no levels, check `dev-66.1.8` and
   whether `dev-66.1` has applied the config on athena. Wait for any pending rollout
   with `/sase_monitor`.
3. Take a live `sase screenshot` of a real plan review with the card and with the
   picker. Compare the numbers with `sase urgency list`. Don't answer a real gate.
4. Read the changed docs back against the real keys and flags.
5. **Record the return on `sase-2b9` before closing this epic.** Closing the last child
   epic as done then closes the task. If it remains open, check why and close it once
   all its children are closed.

   ```bash
   sase bead return sase-2b9 -o done \
     -s "Every plan review shows its urgency level and lets you change it with u, -u, or a Telegram button." \
     -v "Open a plan review. Press u, check the limits and start times, press 1, and see U1 on the card and the Enter badge. Approve it and check the coder's row says U1." \
     -e <plan ref or commit URL>
   ```

## Left out on purpose

- **Suggesting a level in the plan file.** An agent should not rank its own work.
- **Changing the profile from a review.** `,p` does that.
- **Plans approved for another machine.** That path takes no capacity, wait or model
  today either, so the work keeps the planner's level.
- **Automatic approvals.** Nobody is there to pick, so the planner's level applies.
