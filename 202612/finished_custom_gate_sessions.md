---
tier: tale
title: Finished sessions behind a custom gate show DONE
goal:
  A session whose last turn is an answered custom gate with no follow-up shows DONE in
  the Done bucket and stops counting as a running agent.
size: medium
proposed_by: bbugyi200.athena.sase-250--review
proposed_with: codex/gpt-6.3-astra
bead: sase-250
create_time: 2026-12-26 06:59:15
status: wip
---

- **BEAD:**
  [sase-250](https://github.com/sase-org/sase--beads/blob/main/pages/sase-250/README.md)

# Plan: Finished sessions behind a custom gate must show DONE, not a running ANSWERED

## Goal

A session whose last turn is an answered **custom** gate with no follow-up is finished.
Its Agents-tab node must read `DONE`, sit in the **Done** bucket, and stop adding to
every running count. This is task bead `sase-250`. The answer to the question in its
title is yes: the node should show `DONE`.

## What happened

The reported row is session `bob-cli-16u.1.11` (turns `--plan` and `--gate`). Its phase
bead is closed. Its agent had staged a custom "repair the ledger" gate with
`"settled_status": "ANSWERED"` and no `next.prompt`. Bryan answered it, the repair ran,
and nothing was left to launch. The gate's `agent_meta.json` holds:

```json
{
  "gate_kind": "custom",
  "gate_state": "answered",
  "gate_start_status": "REPAIR?",
  "gate_stop_status": "ANSWERED"
}
```

It has no `gate_next_action`, `gate_followup_outcome`, or `gate_followup_agent`.

`gate_member_status_bucket` in `src/sase/gate_turn/state.py` checks the label before the
gate state. Any label in `HANDOFF_SETTLED_STATUSES` returns `Running`, because the
helper assumes a successor is coming. That rule came from
`plan:202608/gate_shell_handoff_status_bucket.md`, whose table defines `ANSWERED` as
"question gate settled → question continuation". Labels on a custom gate are free text
from its author, so here `ANSWERED` carried no such meaning. The row became a permanent
zombie:

1. `apply_gate_meta` and `apply_gate_done` give the gate row the `Running` bucket.
2. `_mirror_root_from_child` in `src/sase/ace/tui/models/_agent_status_apply.py` copies
   the label and the bucket onto the session node.
3. The clan and tribe-panel counts add it as running (`R2` instead of `R1`).

There is a second, quieter half. Even with the right bucket, the node would still read
`ANSWERED`. Cleanup only accepts `DISMISSABLE_STATUSES`, so a finished session labeled
`ANSWERED`, `APPLIED`, or `CONFIRMED` is skipped by `X` cleanup, and `x` offers "kill".

An in-memory prototype of both changes, run on the two real artifact directories, gave
the session node `DONE` / `Done` and left the gate row's own `ANSWERED` label alone.

## Design

### 1. A custom gate's label never picks its bucket

Give `gate_member_status_bucket` a required keyword argument `gate_kind: str | None`.
For `gate_kind == "custom"`, skip both label checks (`PLAN_EXECUTION_FAILED_STATUSES`
and `HANDOFF_SETTLED_STATUSES`) and use the gate state, including the existing
`has_execution_failure` rule. Every other kind, and a missing kind, keeps today's
behavior. `status_is_live_monitor_label` in `src/sase/monitor_state.py` already applies
the same "authored labels are free text" principle to monitors.

Making the argument required is deliberate: a caller that forgets it would bring the bug
back without any error. Callers to update:

- `src/sase/gate_turn/models.py` (`GateTurnRecord.status_bucket`, pass `self.kind`)
- `src/sase/gate_turn/execution_failure.py` (use `getattr(agent, "gate_kind", None)`
  like the other optional row fields)
- `src/sase/ace/tui/models/_loaders/_meta_enrichment_gate.py` (both call sites)
- `src/sase/ace/tui/models/_fleet_agents_rows.py` (`gate_kind` is already shipped)
- the test helpers in `tests/ace/tui/visual/` that call it

### 2. The session node shows DONE once nothing else is coming

Add a pure predicate next to the bucket helper, for example `gate_ended_session`. It is
true only when all of these hold:

- the kind is `custom`
- the state is `answered` or `completed`
- `followup_requested is False`
- there is no follow-up outcome, agent, or error

Inside the `child.is_gate` branch of `_mirror_root_from_child`, use the child's facts to
set the parent's status to `DONE` and its bucket to `Done` when the predicate holds.
Keep the rest of the mirroring. This puts the change before
`_override_live_handoff_done_status`. That pass can restore `RUNNING` for a live
workflow whose completion comes only from workflow markers. A root backed by `done.json`
stays `DONE` even if its runner still appears live. Preserve both rules and the existing
`FINALIZING` overlay.

Two paths also interpret the free text as queue state. Exclude settled custom gate
members from the serial `waiting` candidates in `apply_status_overrides`. Otherwise
`WAITING` or `QUEUED` bypasses mirroring entirely and sets `wait_display_source`. In
both refresh paths in `agent_runner_slots.py`, leave these members' authored labels
alone when applying the queue display override. Without this guard, refresh rewrites
`QUEUED` to `WAITING`. Keep genuine waiting and queued agents' priority and accounting.

This covers every custom label, not only `ANSWERED`. The node reports the agent's state,
and the gate row one level down still reports what was decided.

These keep the authored label on the node, in the bucket their gate state implies:

- a follow-up that was requested but has not launched yet, or that failed to launch
- a cancelled, failed, timed-out, or lost gate
- a row whose loader cannot tell (`followup_requested is None`)

### 3. Compact rows must say whether a follow-up was requested

`followup_requested` needs real evidence. Settlement publishes the terminal gate state
before it launches a follow-up. If "no outcome yet" counted as proof, the node would
flash `DONE`, become unread, and be open to cleanup in the middle of a handoff. The
TUI's normal loaders use the compact list projection, which drops `next_action`, so
today they cannot tell the two cases apart.

In the linked `sase-core` repo, following the precedent of its commit `1f8ebdab`:

- `crates/sase_core/src/agent_scan/list/wire.rs`: add `followup_requested: Option<bool>`
  to `AgentArtifactListTurnWire`, with
  `#[serde(default, skip_serializing_if = "Option::is_none")]`. The schema version stays
  the same.
- In `crates/sase_core/src/agent_scan/list/project.rs`, both `project_meta` and
  `project_done` call `project_turn`. Supply the flag only for a gate turn from
  `project_meta`. Leave it `None` for done markers and monitors. A nonempty
  `next_action` means `Some(true)`. An absent or empty one means `Some(false)`. Match
  `resolve_gate_followup` and `launch_or_record_followup` exactly. They accept
  whitespace-only prompts, so trimming would miss a requested handoff.

In this repo:

- `src/sase/core/agent_scan_wire_agent_session_turn.py`: add
  `followup_requested: bool | None = None` to `AgentSessionTurnWire`. The tolerant
  nested reader picks it up, and an older core leaves it `None`.
- `src/sase/ace/tui/models/_agent_state_ops.py`: add
  `gate_followup_requested: bool | None = None` beside the other gate fields.
- `apply_gate_meta` accepts and stores the flag. The compact caller passes the turn's
  value unchanged, preserving `None` for an older core. The full wire and filesystem
  callers derive it from the same nonempty-string check on the metadata prompt.
  `apply_gate_done` must leave it untouched.

Read this fact from `agent_meta.json` only, never from `done.json`: `done_marker` does
not copy `gate_next_action`, so a done turn always looks as if nothing was requested.
Both `settlement.py` and `_settlement_publish.py` persist the result of
`apply_branch_policy` while the state is `settling`, before even the first terminal done
marker. A branch can supply its own prompt or clear a top-level prompt with
`prompt: null`. A policy parse error also clears the prompt but records
`gate_followup_error`, which must prevent the `DONE` override.

The fact belongs in core under `decisions:rust-core-required`. Choosing the word a TUI
container row shows is presentation, so it stays in Python beside the existing
mirroring.

## Alternatives rejected

- **Drop `ANSWERED` from `HANDOFF_SETTLED_STATUSES`.** Question gates do hand off, and
  their row must stay in Running until the continuation starts.
- **Refuse such labels in `sase gate create`.** That leaves existing rows broken and
  limits text that is meant to be free.
- **Read the gate bundle while loading.** This adds disk reads to the TUI load path, and
  the answer disappears once the bundle is cleaned up.

## Known limit

Remote rows with owner-provided gate identity, kind and state get the bucket fix and
keep the authored label. Older summaries missing those facts retain their existing
fallback. `OwnerPresentationFactsWire` uses `deny_unknown_fields`, so a new fleet field
would make an older peer reject the row. Do not add one here.

## Tests

- `tests/ace/tui/models/test_gate_rows.py`: an answered custom gate labeled with each
  `HANDOFF_SETTLED_STATUSES` entry, or `PLAN FAILED`, buckets `Done` through both the
  meta path and the done path. A custom gate with a colliding start label still buckets
  `Stopped` while pending, `Running` while settling and `Stopped` on a recoverable
  execution failure. Pin the existing handoff and plan-failure rules for `plan`,
  `epic_plan`, `question` and missing kinds alongside the legacy `approval` fixtures.
- `tests/gate_turn/test_member_store.py`: a `GateTurnRecord` of kind `custom` labeled
  `ANSWERED` buckets `Done`.
- `tests/test_agent_loader_status_override_gate_turn_agent_session.py`, for the session
  node:
  - Cover both `answered` and `completed` with no follow-up. For `ANSWERED`, `APPLIED`,
    `WAITING` and `QUEUED`, expect `DONE` / `Done` on the node, no wait source and the
    original label on the gate. Check `QUEUED` through both runner-slot refresh paths.
  - Preserve the label and gate-state bucket for a requested but unlaunched follow-up, a
    failed launch, a cancelled gate and an unknown request flag. Also test an error,
    outcome or follow-up agent independently with the flag false.
  - With a live runner, expect `RUNNING` on a markerless workflow root and `DONE` on a
    `done.json`-backed root.
  - launched successor: node mirrors the successor
  - question gate: unchanged
- In `tests/test_agent_compact_row_adapters.py` and the compact parity helpers, compare
  the full and compact loaders with `True` and `False`. Test an old compact payload
  separately, since a missing flag stays `None` even when full metadata would decide it.
  Include a real `scan_agent_artifact_dirs_list` round trip with `settling` metadata, an
  answered done marker lacking the prompt and no outcome yet. Vary only the metadata
  prompt and verify that only the no-request case produces a `DONE` node.
- `tests/ace/tui/models/test_agent_tree_clan_status.py`: a clan with one such session
  and one running member counts one running.
- Project a fleet summary with `owner_status: true`, gate role, ID, kind, state and
  label. Expect `ANSWERED` / `Done` on the remote custom gate and its session root.
- In `sase-core` `agent_scan/list/tests.rs`, cover nonempty, whitespace-only, empty and
  absent `next_action`. Assert that compact JSON omits prompt text, emits explicit false
  for no request and omits the flag on done markers and monitors.

## Docs

- `docs/reference/tui/agent-statuses.md`: the `ANSWERED` row describes question gates.
  Say that a session ending on an answered custom gate with no follow-up shows `DONE`.
- `docs/reference/tui/agent-row-glyphs.md`: the paragraph listing the handoff outcomes
  that use the Running bucket. Say that a custom gate's labels are display text and
  never choose its bucket.

## Verification

Follow `decisions:guarded-recipes` and `decisions:check-full-is-explicit` in both repos.

1. In `sase-core`: `sase tool run check`.
2. Here: `just install-venv` so the environment has the new core, then `just fix`, then
   `sase tool run check`.
3. Run `just fix-tui-screenshots --check --` with selectors for
   `tests/ace/tui/visual/test_ace_png_snapshots_agents_node_rail.py` and
   `tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel_gate.py`. The
   latter exercises both changed helpers in the shared fixture. No golden should change.
4. Load the reported session through the compact path, read-only, with this checkout's
   Python. Expect the `root` row to print `DONE Done`, and the `gate` row
   `ANSWERED Done`:

   ```python
   from pathlib import Path
   from sase.agent.status_buckets import agent_status_bucket
   from sase.ace.tui.models._agent_loader_tiered import load_artifact_delta_agents

   day = Path.home() / ".sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/25"
   agents, _ = load_artifact_delta_agents(
       [day / "20261225101932", day / "20261225180320"],
       patch_snapshot=[],
       update_index=False,
   )
   for agent in agents:
       if agent.agent_name:
           print(agent.agent_session_role, agent.status, agent_status_bucket(agent))
   ```

## Landing

After verification, the coder must record the return before closing the bead and before
submitting the final declaration. Cite the implementing agent's SASE ref or other
available evidence. The new commit SHAs do not exist yet.

```bash
sase bead return sase-250 -o done -s '<one line>' -v '<how Bryan checks it>' -e '<evidence ref>'
sase bead close sase-250 --note "<what you verified>"
```

For the check line: after `sase update` and a TUI restart, `bob-cli-16u.1.11` reads
`DONE` and its clan no longer counts it as running. A TUI that is already open keeps
running the old code until it restarts.

Finish through `/sase_final` with both repos in one declaration
(`decisions:host-owned-completion`). The host pushes `sase-core` first and writes its
SHA into `sase-core-revision.txt`, so do not edit the pin by hand.
