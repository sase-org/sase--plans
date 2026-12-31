---
tier: tale
size: medium
title: Show and clean up monitor-ended agents as done
goal:
  An agent whose last turn was a successful monitor reads DONE, and cleanup dismisses it
  instead of killing it
decisions:
  unsuccessful_ends:
    ask:
      Should x also dismiss, rather than kill, a session that ended on a failed,
      timed-out, lost or stopped monitor?
    choices:
      all: Dismissed like a FAILED agent today, at once and with no Kill dialog
      successful_only:
        They keep the Kill dialog, although their processes have already exited
    default: all
    why:
      Nothing is running in either case, and a FAILED agent is already dismissed this
      way
    answer: all
proposed_by: bbugyi200.athena.sase-29w--review
proposed_with: codex/gpt-6.3-astra
bead: sase-29w
decided_by: reviewer
decided_via: tui
create_time: 2026-12-31 09:49:12
status: wip
---

- **BEAD:**
  [sase-29w](https://github.com/sase-org/sase--beads/blob/main/pages/sase-29w/README.md)

# Show and clean up monitor-ended agents as done

## Problem

When the host finishes an agent's work after its last monitor passes, no agent turn
follows. The session row then copies that monitor's own label. In the video on
`sase-29w`, `sase-29m` and `sase-27v` sit in the **Done** group but read `TESTED ✓`.
Marking them and pressing `x` opens "Kill & Dismiss All" with "Kill: 2 sase agents", and
then a second "This action is irreversible" dialog.

Confirming does harm beyond the wording. For `sase-27v` it saved a user stop request
(`.sase_user_kill_pending`, result `already_stopped`) against an agent that had finished
a day earlier. `decisions:stop-needs-a-request` treats such a request as proof that a
person stopped the agent.

## Cause

Cleanup decides between kill and dismiss by looking up the row's status word in
`DISMISSABLE_STATUSES`. Monitor stop labels are free text. Labels like `TESTED`,
`CHECKED CI` and `WATCHED RELEASE` are missing from that set. With its old PID still
present, the row falls through to "kill". Labels like `EPIC CREATED` already match.

I ran the real cleanup planner on a session row and a monitor row for each settled state
(completed, failed, timeout, stopped, lost). It answered KILL every time. The docs
already promise the opposite: on a settled monitor row, `x` "behaves like an ordinary
dismiss" (`docs/reference/automation/monitor-operations.md`), and the footer says
"dismiss".

The same lookup causes three smaller faults in these sessions:

- The footer's `cleanup (N done)` count leaves them out (107 against 109 in the video).
- "Dismiss all done" skips them.
- They never get the unread-completed marker.

Custom gates had this problem on the session row. `f770381dac` fixed it by showing
`DONE` on the session while the gate row keeps its label. This plan does the same for
monitors and then fixes the cleanup check itself.

## Changes

### 1. The session row reads DONE

Add `monitor_ended_session(...)` to `src/sase/monitor_state.py`, beside
`monitor_lane_status_bucket`. It is a pure function, the monitor counterpart of
`gate_ended_session`. Require a terminal monitor, no follow-up error and one of these
two signs of a successful session end.

- The host recorded `host-completed` or `completed_by_host`. Follow
  `monitor_lane_status_bucket` here. With `no-new`, the host can complete the session
  even when the verification command's state is `failed` (see
  `tests/monitor/test_no_new_receipt_host.py` and
  `decisions:receipts-prove-before-they-skip`). The monitor row still shows the failed
  command.
- The command state is `completed`, the monitor has a stop time and a done marker, and
  no follow-up outcome, follow-up agent or host completion status was recorded.

Use the child's `stop_time`. The supervisor normally persists `stopped_at` only after
deciding the follow-up. But `_settle_running_monitor_locked` in
`src/sase/monitor/reconcile.py` can publish both `completed` and `stopped_at` before
launching a follow-up for a sleep that elapsed across a reboot. In the no-outcome case,
exclude the intermediate workflow row. The local monitor loaders use
`AgentType.WORKFLOW` for workflow state and `AgentType.RUNNING` for the `monitored` done
marker. Check the child, since a plan root can itself be a workflow. No file read is
needed. The compact loader always leaves `monitor_next_action` empty, so its absence
proves nothing.

In `_mirror_root_from_child` (`src/sase/ace/tui/models/_agent_status_apply.py`), when
the mirrored child is a monitor that ended the session and
`monitor_row_lane_bucket(child)` is `Done`, set the parent to `DONE` with bucket `Done`.
This preserves a `Running` lane when a full row has a pending next action. Two
exceptions keep the child's label:

- **The label is already a finished status** (`is_resumable_done_status`). Epic and
  legend launches run as monitors labeled `EPIC CREATED` or `LEGEND CREATED`. They are
  66 of the 76 archived sessions that mirror a monitor label, so this case must not
  regress.
- **The row is remote** (`fleet_origin_alias` is set). Peers do not send follow-up
  facts, so this machine cannot tell. Remote gate rows follow the same rule.

The monitor's own row keeps `TESTED ✓`. A session whose follow-up was launched, failed
to launch, was suppressed or was hijacked keeps today's label and bucket.

Handle stop labels `WAITING` and `QUEUED` as in the gate fix. Otherwise the waiting
branch of `apply_status_overrides` picks a direct monitor as a waiter before it reaches
`_mirror_root_from_child`. Extend the settled-label guard in `_agent_session_lanes.py`
to monitors and use it in that branch, both slot refresh paths in
`agent_runner_slots.py` and `row_is_queued` in
`widgets/prompt_panel/_agent_queue_field.py`. Preserve a real waiting successor and its
queue position.

### 2. Cleanup judges settled monitors by state, not label

Add two helpers to `src/sase/core/agent_cleanup_targets.py`:

- `agent_cleanup_status(agent)` returns the row's status, except for a settled monitor.
  There it returns `DONE` or `FAILED`, from the row's effective status bucket.
- `agent_is_dismissable(agent)` checks that result against `DISMISSABLE_STATUSES`.

A local row counts as a settled monitor when `monitor_state_is_terminal` is true,
`monitor_settling` is false, its bucket is `Done` or `Failed`, and it is either the
monitor row itself or a session row whose status equals its mirrored
`monitor_stop_status`. Return the original status for fleet rows so local cleanup does
not start selecting remote monitors. In `_mirror_root_from_child`, copy
`monitor_settling` with `monitor_state` and clear it when the mirrored monitor is
cleared. The loader stamps only the monitor itself, and a settling `stopped` or `lost`
monitor can already have a `Done` or `Failed` lane. Exclude the intermediate recovery
row in change 1 from cleanup normalization too. Keep the existing behavior for these
cases:

- a running monitor, and one whose supervisor is still deciding the follow-up
- a held (`NOT ADOPTED`) monitor
- a hijacked row, whose bucket is `Stopped`
- a session whose follow-up is launching, whose bucket is `Running`

`agent_to_cleanup_target` sends `agent_cleanup_status(agent)` as the target's `status`.
The planner in `sase-core` then classifies these rows correctly with no Rust or wire
change. Its rules stay in Rust (`decisions:rust-core-required`); the adapter only stops
sending it display text where it expects a known status.

> [!decision] unsuccessful_ends = all `agent_cleanup_status` maps every settled state. A
> focused `x` on one of these sessions then acts at once, as it does on a `FAILED` row
> today. The agent can be restored from the Archive.

> [!decision] unsuccessful_ends = successful_only For session rows still showing the
> stop label, `agent_cleanup_status` maps only monitor state `completed`. Host-completed
> sessions already read `DONE` under change 1. Monitor rows still map every settled
> state, because the docs already promise that.

Use the helpers wherever the TUI makes the same choice from the raw status:

| File                                                                    | What changes                                                                                                                                                                                                                            |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/sase/ace/tui/actions/agents/_marking_kill.py`                      | Both kill/dismiss splits: the dialog, and the re-check on confirm in the marked `,x` flow                                                                                                                                               |
| `src/sase/ace/tui/actions/agents/_kill_all_actions.py`                  | Split panel and global "Kill & Dismiss All" targets for the summary and callback. Keep the explicit kill-all confirmation.                                                                                                              |
| `src/sase/ace/tui/actions/agent_workflow/_entry_relaunch.py`            | Both focused kill-and-edit checks, including the recheck in `initiate`. Keep the planner's veto when a live descendant needs a stop.                                                                                                    |
| `src/sase/ace/tui/actions/agent_workflow/_kill_last_launch.py`          | Recheck the last launch's targets on confirmation with the same rule as the preview.                                                                                                                                                    |
| `src/sase/ace/tui/actions/agent_workflow/_kill_last_launch_deferred.py` | Use the same rule in `_split_deferred_kill_targets`, preserving the admission and PID-less exceptions.                                                                                                                                  |
| `src/sase/ace/tui/actions/agents/_kill_cleanup_panel.py`                | Running, completed and failed counts                                                                                                                                                                                                    |
| `src/sase/ace/tui/actions/agents/_dismissing.py`                        | "Dismiss all done" selection                                                                                                                                                                                                            |
| `src/sase/ace/tui/modals/agent_cleanup_custom_modal.py`                 | Use cleanup status for the `done`, `running`, `failed` and `waiting` filters. Keep the label searchable.                                                                                                                                |
| `src/sase/ace/tui/models/agent_panel_index.py`                          | In `build_agent_panel_index`, test `agent_cleanup_status(candidate)` against the supplied set. Keep identity deduplication and clan expansion. `_display_detail_footer.py` reads this index's `completed_count` for `cleanup (N done)`. |
| `src/sase/ace/tui/widgets/_keybinding_bindings_agents.py`               | Use the helper for the session's `x` label only. The monitor branch already says "dismiss" for settled rows.                                                                                                                            |

Leave `commands/context.py`'s separate command count and the unread predicates alone.
The new `DONE` session status makes successful sessions eligible for the unread marker.
Monitor members remain outside the unread set.

The monitor-row part is needed even with change 1. Clan and panel cleanup expand to
member rows, so a finished session's `TESTED` monitor row would still be listed under
"Kill".

Leave `live_dismissed_agents` in `_kill_termination.py` alone. It is the safety net that
stops a dismissed row's process if that process is provably still alive.

The helpers read only fields already on the row, so they are safe in the footer and
count paths. Import them inside functions where the neighboring code does, to stay
within the first-paint import budget.

### 3. Docs

Read `docs_writing.md` through `/sase_memory_read` first.

- In `docs/reference/tui/agent-statuses.md`, after the custom gate paragraph, describe
  the successful session rule and label exceptions in change 1. In the `x` / `X`
  paragraph, distinguish settled monitor rows from session rows and document the
  approved `unsuccessful_ends` choice.
- `docs/reference/tui/agent-row-glyphs.md`: add the same rule to the monitor-turn
  paragraph.

## Tests

- **Rule** (`monitor_ended_session`) — cover each host success marker independently,
  including a failed check accepted by the host. Test `completed` with and without a
  stop time, a follow-up agent alone, each of `launched`, `launched-degraded`,
  `not-launchable`, `suppressed` and `hijacked`, a follow-up error and each other state
  without host success.
- **Session row** (`tests/ace/tui/models/test_agent_session_members_current_rollup.py`):
  plain and plan roots read `DONE`, including after `apply_status_overrides` runs twice
  on the same rows. The monitor row keeps `TESTED`. Both `EPIC CREATED` and
  `LEGEND CREATED` survive. Failed, stopped and continued sessions keep today's label
  and bucket. Check that a workflow-only monitor with an early stop time never promotes
  the session to `DONE` before its successor launches or makes it eligible for "Dismiss
  all done". Test a pending next action with a stop time, and `WAITING` / `QUEUED`
  labels through slot refresh with and without a real waiting successor. The rendered
  session row shows `DONE` in green.
- **Existing assertions** — in
  `tests/test_agent_loader_status_override_monitor_agent_session.py`, update the two
  successful stop-label tests and the initial assertion in
  `test_later_active_followup_clears_previously_mirrored_pair`. Their fixtures have a
  stop time and no follow-up. Expect `DONE` on the root and retain the label on the
  monitor. Keep the checks that the later live child takes over and clears stale fields.
- **Planner** (`tests/test_core_facade/test_agent_cleanup_targets.py`): session and
  monitor rows with stale PIDs and no live runner follow the approved
  `unsuccessful_ends` choice. Every settled monitor row and every successful session
  must have a dismiss item, no kill item and no monitor stop request. Preserve existing
  plans for running, settling (including a mirrored `stopped` or `lost` turn), held,
  hijacked and follow-up-launching sessions. Keep coverage for live descendants.
- **Marked `x`** (`tests/ace/tui/test_agent_marking_actions.py`): the video's case. Two
  marked monitor-ended sessions open `ConfirmDismissAllModal` with a "Dismiss:" line and
  no "Kill:" line, and confirming passes nothing as killable. Add a clan whose members
  include a settled monitor row, and a mixed selection where a running agent is still
  killed.
- **Other cleanup paths** — check both "Kill & Dismiss All" scopes and the focused,
  marked, last-launch and deferred relaunch splits with a settled row that still carries
  a PID. Include a row that keeps its custom label so a raw lookup would fail.
- **Counts and footer**: cleanup-panel counts, "Dismiss all done", the custom filters,
  `cleanup (N done)` and the `x` label all agree for these rows. Exercise the actual
  panel index in `tests/ace/tui/models/test_agent_panel_index.py` with a settled monitor
  visible both directly and through a clan. Count its identity once.
- **Remote** (`tests/ace/tui/test_fleet_agents_projection_agent_session_tree.py`): a
  remote session that ends on a completed monitor keeps its label. Verify local cleanup
  eligibility is unchanged for both remote rows.

## Verification

1. Run `just install-venv` first. An outdated `sase_core_rs` build fails 11 unrelated
   tests (queue capacity, plan gate and bead note) with errors such as
   ``unknown variant `worker` ``, with or without this change.
2. Run `just fix`, then `sase tool run check` (`decisions:guarded-recipes`,
   `decisions:check-full-is-explicit`).
3. The row text changes, so run `just fix-tui-screenshots` on the Agents-tab session,
   monitor and cleanup-confirmation snapshots. Inspect every changed image. Check the
   session status, footer counts and confirmation wording against the rules above.
   Monitor rows should retain their labels and outcome glyphs.

## Out of scope

- **Gate-ended sessions.** A session that ended on a stopped, timed-out or failed custom
  gate gets the same wrong "Kill"; I reproduced it with the same planner check. File it
  as a `bug` task bead through `/sase_new_task`.
- **Existing archive entries.** Sessions already dismissed keep their recorded `TESTED`
  status, and stop requests already saved stay as they are.
- **Remote rows.** Showing `DONE` for them needs `sase-core` to send follow-up facts.

No feature flag: this fixes wrong behavior and leaves no old path worth keeping.

## Finish

Before closing `sase-29w`, record its return, or the close is refused:

```bash
sase bead return sase-29w -o done -s '<one-line summary>' \
  -v '<how Bryan checks it: mark a finished agent whose last turn was a monitor, press x, see Dismiss>' \
  -e <commit SHA or SASE ref>
sase bead close sase-29w --note "<what you verified>"
```

Never edit Bryan's Bob vault files.
