---
tier: tale
title: Show c24* on running coders and their sessions
goal:
  A running coder and its session show the same capacity setting, and the Queue field
  explains its value at the current machine limit and names the role that supplied it.
size: medium
proposed_by: bbugyi200.athena.sase-2at--review
proposed_with: codex/gpt-6.3-astra
bead: sase-2at
create_time: 2027-01-01 09:15:39
status: wip
---

- **BEAD:**
  [sase-2at](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2at/README.md)

# Plan: Show `c24*` on running coders and their sessions, and say where it comes from

Task bead: `sase-2at` (Bob task `sase.md#^add-cap-indicator-to-agent-nodes`).

## Problem

Bryan's config limits workers to `roles.worker.capacity: 0.75x`. On a machine with a
limit of 32 that is 24 units. The coder in the screenshot started under that limit, but
nothing in the TUI says so:

```
dev ▰4 (WORKING PLAN) ×8 −3 ⋔1 ◆ dev-5p
└─ ▰4 (WORKING PLAN) ◆ dev-5p--code

Queue: holds 4 of the machine's 32 units
```

There are two causes.

1. **The limit is lost when the agent starts.** While a worker is queued, its runner
   writes the role's limit to `waiting.json` with `queue_capacity_from_role`. At the
   claim that file is deleted. `agent_meta.json` keeps `agent_role: worker` and the
   weight, but not the limit. An epic phase launched with
   `sase bead work --capacity 0.75x` already has the limit in its prompt.
2. **A session's own turns never show a limit.** `agent_queue_budget_badge` and
   `_hides_settings` skip every serial child row, even when its limit is known.

## What the user will see

```
dev ▰4 c24* (WORKING PLAN) ×8 −3 ⋔1 ◆ dev-5p
└─ (DONE) ◆ dev-5p--plan
└─ ▰4 c24* (WORKING PLAN) ◆ dev-5p--code

Queue: holds 4 of the machine's 32 units · own limit 24* = 0.75x of the machine limit 32,
       from the worker role
```

`▰4` is what the agent holds now. `c24*` means its share works out to 24 units of total
machine load. The star has the same meaning as in `plan:202612/scaled_capacity_star.md`.
Keep the setting used at admission, then show its value at the **current** machine
limit. If 32 becomes 20, both rows read `▰4 c15*` and the field explains
`15* = 0.75x of the machine limit 20`. Changing the worker role in config after the
claim leaves that turn's `0.75x` intact.

| Moment                     | Coder's row              | Session's row            | `Queue:` field, about the limit                                          |
| -------------------------- | ------------------------ | ------------------------ | ------------------------------------------------------------------------ |
| Running                    | `▰4 c24* (WORKING PLAN)` | `▰4 c24* (WORKING PLAN)` | `own limit 24* = 0.75x of the machine limit 32, from the worker role`    |
| Queued                     | `c24* (QUEUED #1/3)`     | `w4 c24* (QUEUED #1/3)`  | a last line: `24* = 0.75x of the machine limit 32, from the worker role` |
| Waiting on something else  | `c24* (WAITING)`         | `w4 c24* (WAITING)`      | `needs 4 units · own limit 24* = …, from the worker role`                |
| Role set to `capacity: 16` | `▰4 c16`                 | `▰4 c16`                 | `own limit 16, from the worker role`                                     |
| Limit typed as `%q:0.75x`  | `▰4 c24*`                | `▰4 c24*`                | `own limit 24* = 0.75x of the machine limit 32` (no role named)          |
| Its monitor or gate runs   | none                     | none                     | no role limit                                                            |
| Done or failed             | none                     | no role limit            | no role limit                                                            |
| On another machine         | `c?`                     | `c?`                     | `own limit 0.75x of apollo's machine limit`                              |

## Design choices

- **Record the limit, do not look it up while drawing.** The TUI could read the role's
  config for each row, but a config edit would then change what a running agent claims
  to have started under. A lookup also cannot work for rows from other machines.
- **Save it under its own key.** `agent_meta.role_capacity` holds
  `{"role": "worker", "queue_capacity_multiplier": 0.75}`, or `queue_capacity` for whole
  units. The existing `queue_capacity*` keys in `agent_meta.json` mean "someone typed
  this". `queue_launch_prefix` in `monitor/continuation_delivery.py` copies them into a
  monitor follow-up's prompt, which would turn a role default into a typed limit.
- **A session's row speaks for its current turn.** Use the same turn for the badge and
  the field, including when the active turn has no limit. An earlier planner's `c8`
  would be misleading beside an unrestricted coder.
- **Show units before the limit.** When a standalone agent requests and holds four
  units, `▰4 c24*` takes the same space as today's `w4 c24*` and confirms the charge.
  Rows without a limit already use `▰4` for a matching charge. A one-unit holder keeps
  `c5` alone, and clan rows keep their layout.
- **Finished rows stay quiet.** A finished serial turn shows no limit, and a limit from
  a role disappears when its agent finishes, from the row and the field. A typed limit
  on a finished standalone agent stays, as today.
- **Name the effective role.** `from the worker role` points to the worker's settings in
  `sase role list`, including a capacity inherited from `default`.

## Changes

Before editing, read `ace.md`, `tui.md`, `tui_perf.md`, `tui_screenshot.md`,
`docs_writing.md`, and `lint_and_test.md` with `/sase_memory_read`. Open `sase-core`
with `/sase_repo` and read its `AGENTS.md`.

### 1. `sase-core`: carry the record

`decisions:rust-core-required` puts the scan contract in Rust. Follow `role_grant`,
which took the same route in `eac2a3c0`.

- Add `role_capacity: Option<Map<String, Value>>` to `AgentMetaWire`
  (`agent_scan/wire.rs`) and the compact list meta (`agent_scan/list/wire.rs`,
  `list/project.rs`). Read it with `coerce_object` in `scanner.rs`. It is additive and
  left out when absent, so no schema version changes.
- Carry `WaitingMarkerWire.queue_capacity_from_role` through `project_waiting` into
  `AgentArtifactListWaitingWire` too. The compact list currently loses this flag.
  Default it to false for old records. A typed `0.75x` and a role's `0.75x` look
  identical without it.
- In `fleet_contract/projection.rs`, let `queue_capacity_for_record` and
  `queue_capacity_multiplier_for_record` fall back to `role_capacity` when neither the
  waiting marker nor the metadata has a limit and the record has no done marker. Pick
  the source once for both forms. A waiting share must beat an older whole number, and
  vice versa. Apply the slot-marker rule in step 3. Report whole units as explicit.
  Ignore unusable values. Keep the existing fleet keys so older viewers can read the
  rows.
- Keep the rule that caps a role at the machine limit in Rust
  (`runner_capacity/waiters.rs::waiter_admission_limit`). Share that calculation with
  the `normalize_persisted_queue_capacity` binding via an optional
  `queue_capacity_from_role` argument, default false. The field needs it when no waiter
  result is available. Preserve admission, rounding and reauthoring behavior.
- Test the scan, the compact list, and the fleet fallback, including a typed limit that
  wins, a finished record, and malformed values. Check the binding against the waiter
  for above-limit integers and shares, with and without the role flag.

Leave `sase-core-revision.txt` alone. The host writes the new commit into it when one
declaration commits both repos.

### 2. Record the limit

- Add `ROLE_CAPACITY_KEY` and its small reader and builder in a new module beside
  `role_grant.py` in `src/sase/core/runner_slots/`. The builder takes a
  `TurnQueueWeight` and returns `None` when the role sets no capacity.
- `stamp_turn_queue_weight` (`axe/queue_weight_stamp.py`) records the role setting for
  LLM turns from launch through dependency waits. Skip it for typed limits, monitors,
  gates and queued role grants, which may use the whole machine. In
  `create_followup_artifacts` pass that decision explicitly. The grant in
  `relationships` and the turn kind from `turns/member.py` are written **after** the
  stamp. `stamp_creating_process=False` also covers detached LLM successors in
  `run_agent_successor_delivery.py`, so it cannot identify a gate or monitor.
- At a successful claim, pass the winning budget and its origin from
  `_try_claim_runner_slot` to `publish_claim_ownership`. Under the existing lock, write
  the role record beside the weight or clear it if the role no longer supplies the
  budget. Keep a typed edit under the typed keys, clearing the superseded form.
  Synchronize the file and the runner's in-memory metadata before `claim()`. Otherwise
  the memory-first merge in `record_run_started_at` can undo a queued edit. Guard the
  gate here too. `gate_turn/log.py` calls `try_claim_runner_slot_without_parking` with
  the predecessor's role.
- In `continue_as_inprocess_successor`, read a typed budget from the next prompt
  alongside `prompt_queue_weight`. Pass it through to artifact creation so it suppresses
  the role stamp immediately. For a turn acquiring its own claim, persist the typed keys
  just as `build_agent_meta` does before `admit_inprocess_successor` waits. Today that
  function reads those values but never records them. It returns early for a shared
  claim, so doing the suppression there alone would leave a false role badge.
- Keep the stamp across the early return for a settled re-exec in `_apply_queue_weight`
  via `preserved_agent_metadata`. A new typed setting or a queued grant takes precedence
  over a preserved role record.

### 3. Load it into the TUI

- Add `role_capacity` to `AgentMetaWire` (`core/agent_scan_wire_markers.py`) and
  `AgentArtifactListMetaWire` (`core/agent_scan_list_wire.py`), default `None`, so an
  older record still loads. Mirror `queue_capacity_from_role: bool = False` on the
  Python `AgentArtifactListWaitingWire` as well.
- Add `queue_capacity_role: str | None` to `AgentStateQueueFields`, set through a new
  `role=` argument of `set_queue_capacity`. Explicit edits clear the role.
- In the three loaders (`_meta_enrichment_wire.py`, `_compact_meta_enrichment.py`,
  `_meta_enrichment_filesystem_waiting.py`), use one shared helper. A waiting marker
  with `queue_capacity_from_role` supplies its own current value and takes the role name
  from `role_capacity` or `agent_role`. An unflagged limit is typed, even when the value
  matches the role. A slot marker (`slot_requested_at`) is authoritative even when the
  role setting has been removed. In particular, `slot_marker_with_capacity` writes an
  implicit zero then. Show no budget and never revive the launch stamp. Before slot
  admission, a dependency marker with no budget still falls through to typed metadata,
  then `role_capacity`. Use that same fallback after the marker disappears.
- Carry the field through `_dedup.py`, `_loading_delta_slots.py::_capacity_inputs`, and
  the rollback in `_wait_runner.py`.
- In `_agent_runner_slot_capacity.py`, send `queue_capacity_from_role` to Rust, which
  already holds such a limit to the machine limit.
- In `_wait_modal.py`, leave both capacity inputs empty for a role limit. For a
  priority-only save, `_wait_runner.py` currently sends `update_wait_runners=True` in
  both patches and clears the row. Preserve the role budget in memory and in the waiting
  marker until the next poll. Keep it out of the prompt and typed metadata. An actual
  capacity edit still replaces it.

### 4. Choose what a row shows

In `src/sase/ace/tui/models/_queue_budget.py`:

- Rename `authored_queue_budget` to `row_queue_budget` and suppress a role limit on Done
  and Failed rows. Guard `member_list_budget` in `_multiplier_budget.py` too. Its
  fallback to `wait_runners` can bring back a hidden whole-unit limit.
- Have `_queue_budget_row` and the field use one selection for live serial sessions. Use
  `wait_display_agent` while waiting. For a running session, refine `queue_settings_row`
  so a current LLM turn riding an earlier turn's claim supplies its own settings. Rust
  elects the heaviest holder and breaks ties by directory, so the holder can differ from
  the current turn. Leave the charge itself with accounting. Show no budget for
  ambiguous independent holders, a current gate or monitor, or a selected turn with no
  limit. Never fall back to a starter's typed integer in these cases. Preserve the
  existing finished-session treatment of typed limits.

In `src/sase/ace/tui/widgets/_queue_weight_badge.py`:

- `agent_queue_budget_badge` skips a serial child only when it is a workflow step or is
  Done or Failed. Gate, monitor and named-proc rows still show nothing.
- `append_agent_queue_badges` draws `▰N` before a limit for a known, non-default charge
  on a Running row. Compare the charge with the **same turn's** request, so a planner's
  old `w2` cannot appear beside a coder's `▰4`. Where `wN` is shown, a matching `▰N`
  replaces it, and a mismatch reads `w4 ▰2 c24*`. A queued serial child still shows no
  `wN`, while its session does. Keep `c5` alone for a matching one-unit claim. Preserve
  existing treatment of unknown charges, rows without limits and clans.

Clan rows need no new rule. They count what their members show, so a clan of coders
reads `c24*` and a clan with a planner and a coder reads `c*`.

### 5. Explain it in the `Queue:` field

- `_hides_settings` in `_agent_queue_field.py` follows the badge. Live serial turns show
  their settings, finished ones do not. A turn that shares its session's units reads
  `shares units held by <turn> · own limit …`, without repeating the weight. Treat that
  limit as a setting only. Neither a same-process successor that skips the wait nor a
  `reuse_existing_claim` decision checks it again. Keep the session's own charge and
  explain the same setting there.
- Add the role to `QueueReasonFacts` and fill it in `row_limit_facts`. The queue
  ladder's facts have no role, so `_evaluated_facts` takes it from the row, but only
  when both describe the same limit. Compare the integer or canonical share and its
  machine base. Two absent shares alone do not establish agreement.
- In `_queue_own_limit.py`, end each explanation with `, from the <role> role` in the
  field's plain word style. Cover the inline share, queued line, raised limit and whole
  units. When queued arithmetic in `_queue_reason.py` names the same whole number as the
  badge, attach the suffix there. When the admission amount differs, explain the raise
  or cut from the badge value on the next line. Give each role limit one explanation.
  Keep the collapsed chip and ladder's short reason unchanged.
- A role cannot go above the machine limit. For `capacity: 1.5x` at 32 the row stays
  `c48*` in gold and the field says
  `own limit 32, cut from 48* to the machine limit · 48* = 1.5x of the machine limit 32, from the worker role`.
  For a role's fixed 48 use
  `own limit 32, cut from 48 to the machine limit, from the worker role`. Use the
  evaluated admission limit when available. Otherwise pass the role flag through
  `queue_admission_limit` to Rust in both `_row_admission_limit` and `_evaluated_facts`.
  Only apply the cap with a known local machine limit. Never cap a typed override.
- The CLAN card keeps its wording.

### 6. Repaint

- `agent_render_key` already includes the badge and the charge. Add
  `queue_capacity_role` to the member and field signatures in
  `_agent_display_hint_cache.py`.
- `_loading_filter.py` and `DrawnBudgets` in `_capacity_budget_refresh.py` currently
  watch only multipliers. Include whole-unit limits when selecting affected sessions and
  clans, even when a folded turn hands off the same charge. Keep targeted patches, the
  affected-panel fallback for width changes and the debounced detail refresh. Nothing on
  the render path may read a file or config.

### 7. Words

- Help popup (`agents_reference_sections.py`): `cN` is also a role's limit. Keep the
  32-character descriptions.
- `docs/reference/runner-slots.md`: the Queue field section gets the running example,
  the role wording, and the rule for finished agents. "Which weight a turn claims" says
  that a turn records `role_capacity`.
- `docs/reference/tui/agent-row-glyphs.md`: the `cN` and `cN*` rows, and the sentence
  that says running agents show their occupancy mark only without a budget badge.
- `docs/reference/tui/agents-tab-grouping.md`: the `cN` badge paragraph.
- `docs/reference/config/agents-and-runners.md#roles`: one sentence on where a role's
  capacity shows.

## Tests

- In `tests/test_queue_role_weight_turns.py`, check a worker admitted immediately and
  after parking. Change, then remove the role limit between polls. Switch a typed
  integer to a share and back while queued. Inspect the file and in-memory state after
  `record_run_started_at` and removal of `waiting.json`.
- Cover re-exec, a detached successor, a queued grant, a gate that successfully claims,
  a monitor and its follow-up prompt, and in-process successors with owned and shared
  claims. A role default must never become a typed directive.
- Feed the same records through the full, compact and filesystem loaders. Check
  dependency waits, slot waits, running turns, older metadata, and typed and role limits
  with identical numbers. Include the implicit zero after removal.
- In `test_agent_capacity_marks.py` and `test_queue_capacity_multiplier_display.py`,
  check the table above, including standalone holders at `▰4 c1` and `▰4 c24*`,
  mismatched `w4 ▰2 c24*`, and `c5` alone at one unit.
- In `test_agent_queue_field_shares.py`, `_row_kinds.py` and `_layout.py`, check the
  examples above, raised and capped limits, wrapping at 56 and 110 cells, and a ladder
  that disagrees with its row. Update the serial-turn expectations in
  `test_serial_turns_hide_settings_but_keep_place_reason_and_charge`,
  `test_a_serial_turn_explains_only_a_number_that_its_sentence_uses`, and the
  `agent_queue_budget_badge(turn) is None` check in `test_clan_queue_budget.py`.
- Compare the session and current turn's badges and Queue explanations for shares and
  whole units. Include a planner at `w2 c8` followed by a coder at `▰4 c24*`, then an
  unrestricted turn. Cover a rider with a different role, ambiguous holders, a monitor,
  a gate and session completion.
- In `test_queue_field_refresh.py`, change the machine limit from 32 to 20, switch a
  folded session between two integer budgets at equal charge, and change only the source
  of `0.75x`. Check the visible session, clan and open detail, with one repaint per
  visible change and none on a repeat report.
- Open the wait modal on a queued coder. A priority edit keeps the role limit through
  the next poll. An explicit override loses the attribution, and a failed save restores
  it.
- Add a PNG snapshot matching the attachment with a finished planner, finished gate and
  running coder under `0.75x` at 32. Select the coder, expand the header with `d`, and
  wait for visual idle. Assert both `▰4 c24*` badges and the visible calculation before
  capture. Check that the selected row still shows the name and status and that the
  explanation wraps under the value column.

## Verification

1. In `sase-core`, run `sase tool run check`. Then run `just install-venv` in sase, so
   the tests use the new core.
2. Run the tests above, then `just fix-tui-screenshots -- <selectors>` for the new
   snapshot and the existing agents, clans, role-grant and help snapshots. Inspect the
   report and every changed image, including help. Resolve skipped targets. Repeat the
   selectors with `--check` twice, once with `TZ=UTC`, and require stable captures.
3. Run `just fmt`, then `sase tool run check` (`decisions:guarded-recipes`). Do not run
   `just check-full` (`decisions:check-full-is-explicit`).
4. Inspect a live PNG with `.venv/bin/sase screenshot`. If a new coder is running,
   select it and expand its header. Older running agents have no role record. If no new
   coder is running, say so in the closing note and rely on the snapshots. Do not launch
   one for this.

## Not included

- Filling in agents that are already running. They finish without the mark.
- Naming the role on rows from other machines (see the fleet note in step 1).
- New fields in `sase agent list -j`, which already has `agent_role`.
- A limit typed for a turn that continues in the same process and shares its session's
  claim. That turn never asks for units, so the limit was not used.

## Finish the bead

1. Record the return before closing. The host commits after the turn ends
   (`decisions:host-owned-completion`), so use a SASE reference for the evidence.

   ```bash
   sase bead return sase-2at -o done \
     -s 'Running coders and their sessions show c24* beside ▰4, and the Queue field says it is 0.75x of the machine limit, from the worker role.' \
     -v 'Update sase, start a new coder in a fresh TUI, expand its session and select the coder. Both rows show ▰4 c24*, and Queue: explains the 24.' \
     -e <commit SHA or SASE ref>
   ```

2. Close it with `sase bead close sase-2at --note "<what you verified>"`. If SASE says
   the bead changed, read it first.
