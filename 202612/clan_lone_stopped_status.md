---
tier: tale
size: medium
title: Clan rows show their only stopped member's status
goal:
  An agent clan with one stopped member and no other input request shows that member's
  exact status (for example UPDATE SASE?) even while other members are running or
  failed.
decisions:
  clan_memory:
    ask:
      Should the Agent Clan and Sase Node glossary terms cover the lone stopped member
      rule?
    default: true
    memory:
      - glossary:agent-clan
      - glossary:sase-node
    corrects:
      except that a clan with exactly one running member (`STARTING` included) shows
      exactly that node's status
    answer: true
proposed_by: bbugyi200.athena.sase-243--review
proposed_with: codex/gpt-6.3-astra
bead: sase-243
decided_by: reviewer
decided_via: tui
create_time: 2026-12-23 14:44:28
status: wip
---

- **BEAD:**
  [sase-243](https://github.com/sase-org/sase--beads/blob/main/pages/sase-243/README.md)

# Clan rows show their only stopped member's status

## Problem

Task bead: `sase-243`. In the reported screenshot, clan `tailnet-3n.1` has the count
chip `[S1 R1 W2 D4]`. Its one stopped member reads `UPDATE SASE?`, a custom gate label,
but the clan row reads `QUESTION`.

## Root cause

`clan_status_source_index()` in `src/sase/agent/status_buckets.py` picks the member
whose status a clan shows. It collects every member outside Queued, Waiting, and Done,
and gives up unless there is exactly one. A stopped member next to a running or failed
one makes two, so no member is picked. The clan then falls back to the group ladder,
where `_BUCKET_REPRESENTATIVE_STATUS` turns any custom label in the Stopped bucket into
`QUESTION`.

Projecting small clans through `project_clan_tree()` today gives:

| Members                                   | Clan row now   | Clan row wanted |
| ----------------------------------------- | -------------- | --------------- |
| `UPDATE SASE?` (Stopped), RUNNING, others | `QUESTION`     | `UPDATE SASE?`  |
| `UPDATE SASE?` (Stopped), FAILED          | `QUESTION`     | `UPDATE SASE?`  |
| `UPDATE SASE?` (Stopped), DONE            | `UPDATE SASE?` | unchanged       |
| `UPDATE SASE?` (Stopped), TALE            | `QUESTION`     | unchanged       |
| HIJACKED, DONE, with or without RUNNING   | `RUNNING`      | `HIJACKED`      |
| INTERRUPTED (Stopped), RUNNING            | `RUNNING`      | `INTERRUPTED`   |

The Rust bucket table puts both `HIJACKED` and `INTERRUPTED` in Stopped. The clan chip
counts either as `S1` unless the row overrides the bucket. The group ladder misses both
labels and can fall through to `RUNNING` or `FAILED`. A settled monitor can also display
`INTERRUPTED` with an effective bucket of Done. That override must win.

## Changes

### 1. Pick the lone stopped member first

The TUI and the editor's `_clan_entries()` share this decision. Per
`decisions:rust-core-required`, use `/sase_repo` to open `sase-core` and follow its
`AGENTS.md`. Put the deterministic source selection and group precedence in `sase_core`
alongside `agent_archive::status_bucket_for_status`. Expose a registered `sase_core_rs`
binding in `crates/sase_core_py/src/agent_custody/` alongside
`status_bucket_for_status`. Use an ordered wire input with the status, optional
effective bucket and live-monitor flag, and return the aggregate status, aggregate
bucket and optional clan source index. Preserve empty inputs and the existing override,
glyph and `KILLED` semantics.

Keep the existing functions in `src/sase/agent/status_buckets.py` as thin adapters via
`require_rust_binding`. Keep display glyph handling, identity deduplication and styling
in Python. Use the original member at the returned index for the exact label and fields.
Get the aggregate and source in one call per clan projection.

For `clan_status_source_index()`, count entries that need the user before applying the
existing lone running or failed rule. Count every effective Stopped entry. Also count a
genuine `WAITING INPUT` with its default Running bucket, so a gate beside a second
request for input stays generic.

Use `row_is_monitoring(member, bucket)` in the TUI adapter. A live monitor whose start
label is `QUESTION` or `WAITING INPUT` contributes Running to the decision and can still
lend its exact label as the lone running member. Comparing the label's own bucket with
the effective bucket cannot distinguish a monitor named `WAITING INPUT` from a real
input request. Preserve explicit overrides, including `WAITING INPUT` in Stopped and
`QUESTION` in Running.

- If just one entry needs the user and its effective bucket is Stopped, return its
  index.
- If several need the user, return no source. A lone `WAITING INPUT` in the Running
  bucket also has no source and continues to aggregate to `QUESTION` in Stopped.
- If none need the user, keep the existing lone running, starting and failed rules.

Keep the copy and clear logic in `apply_clan_container_status()`. It copies the source's
status, effective bucket and monitor/gate presentation fields. Update its docstring and
the one on `status_display_agent()` to describe the stopped rule and its priority over
the lone running rule. The remote session builder in `_fleet_agents_nodes.py` also calls
this helper. Apply the new clan selection rule only to actual clan containers.

### 2. Keep the clan's bucket consistent and preserve action targets

For rows with effective buckets, retain question and pending-review precedence. Before
failure, honor any remaining Stopped entry (`HIJACKED` or `INTERRUPTED`). If both
remain, use the generic Stopped representative `QUESTION` in either order. Multiple
stopped members never select a display source. Keep the Tribe Summary unit and clan wait
badges consistent through `aggregate_agent_group_bucket()`. Pass the same monitor
context when building these entries in `agent_tribe_summary.py` and
`_agent_completion_wait_maps.py`.

Keep the behavior of the label-only `aggregate_agent_group_status()` callers unchanged.
Session, tribe, tab and hood completions lack effective buckets and can include authored
monitor labels. A blanket Stopped check there would promote a finished `INTERRUPTED`
monitor over ongoing work. In `src/sase/integrations/_editor_helper_agents.py`, carry
the listing's valid bucket overrides and live-monitor information through
`_catalog_members()` to `_clan_entries()`. Preserve the fallback for records without an
override and the existing editor response schema.

Guard the direct `HIJACKED` shortcuts in the TUI's `actions/agents/` against clan
containers. In `_agent_enter_resolver.py`, let the existing clan branch delegate to the
unique stopped member. Otherwise Enter tries to recover the synthetic clan itself. In
`_kill_action_flow.py`, preserve the clan cleanup path for `x`. In
`_display_detail_footer.py`, use the resolved targets for the clan's Enter hint so two
hijacked members cannot advertise a single recovery action.

### 3. Tests

Four existing parametrized cases encode the old behavior. Update them; do not delete
them:

- `tests/test_agent_status_buckets.py::test_clan_status_source_defers_to_attention_member`:
  `QUESTION` and `PLAN` now return index 1. `FAILED` still returns `None`.
- `tests/ace/tui/models/test_agent_tree_clan_status_monitor.py::test_clan_status_preserves_precedence_over_lone_running_member`:
  for `QUESTION` and `PLAN`, `status_display_source` is the higher member. For `FAILED`
  it is still `None`.

Add:

- Cover the priority table in Rust and add a PyO3 round trip for the screenshot mix,
  including the source index. Verify the binding is registered.
- `tests/test_agent_status_buckets.py`: source index and clan status for a lone custom
  Stopped label beside running, starting, failed, and several running members; two
  stopped members; one stopped member plus `WAITING INPUT`; a lone `WAITING INPUT`; a
  `("QUESTION", "Running")` monitor entry; and lone `HIJACKED`. Test the effective
  aggregate for `HIJACKED` with DONE, RUNNING, FAILED, PLAN, and QUESTION. Cover
  `INTERRUPTED` with Stopped and Done buckets, both orders of the mixed pair, and the
  unchanged label-only results.
- `tests/ace/tui/models/test_agent_tree_clan_status_queued.py`, which holds the gate and
  lone-stopped tests: the screenshot's member mix. Assert the clan status, the Stopped
  bucket, copied gate fields, `status_display_source`, the rendered `(UPDATE SASE?)`
  with the member's style, and the `[S1 R1 W2 D4]` chip. Also cover reprojection: after
  the gate settles, the clan mirrors the running member and keeps no stale gate fields.
  Check `UPDATE SASE?` beside a live monitor named `QUESTION` or `WAITING INPUT` (mirror
  the gate), and beside real `WAITING INPUT` (generic `QUESTION`, no source). Add the
  new names to `__all__` and to the facade `test_agent_tree_clan_status.py`.
- `tests/ace/tui/test_agent_runner_slots_agent_sessions.py`: the same clan keeps
  `UPDATE SASE?` across two `refresh_runner_slot_context()` calls, with
  `effective_limit` both `None` and `10`.
- Check that a clan with a lone `HIJACKED` member shows Stopped on its row, in its Tribe
  Summary unit and in `collect_agent_wait_status_maps()`. Check that a remote session
  container retains its existing source selection.
- In `tests/ace/tui/test_agent_enter_targets_clan.py` and
  `tests/ace/tui/test_agent_clan_dismiss_cascade.py`, use projected clans. Enter must
  target the hijacked member's identity, two hijacked members must offer no direct
  recovery, and `x` must still invoke clan cleanup. Keep direct agent recovery intact.
- `tests/test_editor_helper_agent_catalog.py`: a clan with a hijacked and a running
  member reports `HIJACKED`. Exercise a listing override through catalog construction
  too, so a custom Stopped label survives next to a running sibling.

### 4. Docs

Update existing reference text only; no new page.

- `docs/reference/tui/agents-tab-grouping.md`, the paragraph starting "Clan rows
  aggregate member status": say that exactly one stopped member sets the clan's status
  even while others run or have failed, using `UPDATE SASE?` as the example; that two or
  more use the generic precedence; and that the lone running rule applies when no member
  needs you. Name effective Stopped states after pending plan review and distinguish an
  additional input request from a live monitor with the same label.
- `docs/reference/integrations/editor.md` and `docs/contribute/integration-apis.md`:
  change "a lone running member's status, otherwise the aggregate" to describe the same
  priority, including the existing restriction on mirroring a running member alongside a
  failure or pending request.

### 5. Glossary memory

Use `/sase_memory_write`.

> [!decision] clan_memory In `sase/memory/glossary/agent-clan.md`, state that a clan
> with exactly one stopped member and no other input request shows that node's status. A
> lone running member sets the status only when no member needs input or has failed.
> Keep the note about the same length. Make the last sentence of
> `sase/memory/glossary/sase-node.md` agree with that rule. It currently says a lone
> running member always sets the clan's status.

If the notes changed, run `sase memory init`, and `just fix` to regenerate
`docs/reference/glossary.md`.

## Boundaries

- Keep the existing Rust bucket table and use one shared implementation of the decision.
  No Python fallback. Declare both repos together so the host pins the pushed core SHA
  in `sase-core-revision.txt` before committing sase (see
  `docs/contribute/rust-backend.md`).
- No change to count chips, member order, `Enter`, `x` and `l` targets, or the lone
  failed rule. A lone failed member with a custom label beside a running one still reads
  `FAILED`.
- No feature flag: this corrects a wrong label and keeps no old branch.
- Keep the decision linear in the number of members and out of the row renderer.

## Verification

Use `sase tool run check` for each repository per `decisions:guarded-recipes` and
`decisions:check-full-is-explicit`.

1. In the linked core checkout, run the targeted Rust and binding tests, `just fmt` and
   `sase tool run check`.
2. In sase, run `just rust-install` against that checkout before running the touched
   Python tests. Run `just fix`, then `sase tool run check`.
3. Run `just fix-tui-screenshots --` with selectors for the clan, tribe panel, and
   hijack snapshot files under `tests/ace/tui/visual/`. No golden is expected to change.
   Inspect any that does before keeping it.

## Finishing the bead

`sase-243` came from a Bob task, so a done close is refused without a return. After
verification passes, and without editing any vault file:

1. `sase bead return sase-243 -o done -s '<summary>' -v '<how Bryan checks it>'`, with
   `-e <ref>` if a commit or SASE ref exists, or `-n '<reason>'` if the host has not
   committed yet.
2. `sase bead close sase-243 --note "<what you verified>"`.
