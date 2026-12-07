---
tier: epic
title: Make the target of a bare %w obvious
goal: "A WAITING agent always shows which agent it waits on: in its row, its Wait lane,
  an inlay after each bare %w in its prompt, and a WAITING ON jump roster. A bare %w is
  resolved once, recorded with how it was resolved, and never re-resolved for display.

  "
decisions:
  reverse_roster:
    ask:
      Should a waited-on agent also show a WAITED ON BY jump roster listing the WAITING
      agents blocked on it?
    default: false
    why:
      The screenshot asks the waiter-side question; a reverse roster doubles the roster
      surface
    answer: true
  glossary_jump_rosters:
    ask:
      Should the roster phase update the Agent Relation Jump Target glossary strand to
      list WAITING ON?
    memory:
      - glossary:agent-relation-jump-target
    default: true
    corrects:
      "`CLAN MEMBERS` (an agent clan's direct members), or `TRIBE MEMBERS` (an agent
      tribe's top-level clans, sessions, workflows, and agents)"
    answer: true
phases:
  - id: wire
    title: Project wait identity targets and bare-wait provenance
    depends_on: []
    size: medium
    description:
      "wire: sase-core scanner and Python wire, loaders, and Agent fields carry
      name-less wait identity targets and the bare_wait record."
  - id: pin
    title: Record and pin bare %wait resolution in the runner
    depends_on: []
    size: medium
    description:
      "pin: the runner writes an immutable bare_wait record for both bare-wait rules and
      refresh re-execs reuse it instead of re-resolving."
  - id: lanes
    title: Wait-target projection, row label, and Wait lane provenance
    depends_on:
      - wire
    size: medium
    description:
      "lanes: one TUI wait-target projection drives counts, the single-target row label,
      and the Wait lane's bare-%w provenance note."
  - id: inlay
    title: Virtual target inlay after bare %w in the raw prompt
    depends_on:
      - lanes
    size: small
    description:
      "inlay: the raw prompt view renders a virtual arrow-and-name inlay after each bare
      wait directive token."
  - id: roster
    title: WAITING ON jump roster
    depends_on:
      - lanes
    size: medium
    description:
      "roster: a numbered WAITING ON agent-relation jump roster for WAITING agents, plus
      the glossary and docs updates."
proposed_by: bbugyi200.athena.1ku
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 21:19:24
status: wip
---

- **PROMPT:**
  [prompts/202612/bare_wait_target_visibility.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bare_wait_target_visibility.md)

# Make The Target Of A Bare `%w` Obvious

## Problem

In the screenshot, agent `1kt` (prompt `+tailnet %w Can you help me…`) is WAITING, but
nothing in the Agents tab says what it waits on: the row reads `tailnet (WAITING) 1kt`,
the AGENT TURN header has no `Wait:` line, and the prompt shows only a bare `%w` chip.

This is not just a missing label. On disk, `1kt` waits on `1ks`, but only by artifact
identity:

- `1ks` and `1kt` were one multi-prompt launch (same `launch_submitted_at`). `1kt`'s
  bare `%w` was bound to its batch predecessor, `1ks`.
- `1ks` booted 33s after submission, so the launcher's 30s naming poll
  (`wait_for_agent_naming`, `src/sase/agent/multi_prompt_reference_naming.py:11`) timed
  out. The predecessor context had `name: null`.
- The runner therefore wrote `wait_for: <absent>`, `waiting.json.waiting_for: []`, and
  one `wait_for_artifacts` record with only
  `{schema_version, project_name, timestamp, artifact_dir}`.
- Chop gates correctly on that record. But the scan wire and the TUI `Agent` carry only
  `waiting_for` names (plus `wait_turn_bindings` for `target=turn` records). So the row
  badge, the `Wait:` lane, and the status counts see "no dependencies" and render
  nothing.

Single launches have a second weakness. There, bare `%w` resolves to the newest named
agent across all projects (`get_most_recent_agent_name`,
`src/sase/agent/names/_lookup_named.py:257`). That runs in the runner at bootstrap
(`resolve_wait_agent_args`, `src/sase/macro/_directive_values.py:27`). It is stored only
as a name, with no record that it came from a bare `%w`.

`preserved_agent_metadata` (`src/sase/axe/run_agent_directive_metadata_preserved.py`)
keeps `wait_for_artifacts` but not `wait_for`. So a refresh re-exec after the wait
(`src/sase/axe/run_agent_runner_refresh.py`) replays the prompt and resolves the bare
`%w` again. The re-run can rewrite the displayed target to whatever agent is newest at
that moment, possibly the waiter itself. Gating is unaffected, because the barrier
already completed. The displayed history is not.

## Design: "What you see is what you wait on"

The rule for this design: a wait target is identified by its artifact, and its label is
derived from the live snapshot. A bare `%w` is resolved once, recorded with how it was
resolved, and never re-resolved for display.

### Surfaces

The Agents-tab screenshot circled two spots. This design covers both, plus one
convenience.

1. **Row (circle 1).** A waiting agent with exactly one agent target reads
   `tailnet (WAITING ▶ 1ks) 1kt`. That is the live status glyph of the target, then the
   target name in the wait-target pink.
   - This is the grammar single-bead waits already use: `(WAITING ◐ sase-yz)`. "Pink
     token inside the WAITING chip = what I wait on" stays one consistent idea.
   - Two or more targets keep today's count summary (`▶1 √1 ?1`).
2. **Wait lane.** The AGENT TURN `Wait:` block now appears for identity-only waits:
   `Wait: [agents] 1ks ▶ · via %w (previous prompt)`.
   - A bare-resolved target carries a provenance note: `· via` then `%w` in the same
     directive chip style as the prompt (`bold #FFD75F`), then `(previous prompt)` or
     `(latest named agent)`. The eye links the lane to the chip in the prompt below.
3. **Prompt inlay (circle 2).** In the raw prompt view, each bare `%w` / `%wait` chip is
   followed by a virtual inlay `→ 1ks`, like an IDE inlay hint: dim amethyst arrow,
   italic pink name.
   - The inlay is rendered, never stored or copied.
   - It answers the question exactly where the reader's eye lands.
   - It persists after the wait releases, so finished agents still say what they waited
     on.
4. **Jump.** While an agent is WAITING, a `WAITING ON` roster joins the jump rosters as
   the first numbered section. Pressing `0` reveals `1ks`. It reuses the existing
   agent-relation-jump-target machinery, so the jump panel lists it automatically and no
   new key is needed.

When a target's name is not yet known (predecessor still unnamed), the label falls back
to the target project's display name plus launch time, e.g. `tailnet 20:53:48`. It never
uses the directory key or a path (decisions:project-labels-never-keys). An unresolvable
target shows the existing `?` badge. A wait is never rendered as empty.

### Data contract

Both the `pin` phase (writer) and the `wire` phase (reader) build to this contract, so
they can run in parallel.

**A. `agent_meta.json["bare_wait"]`**: immutable provenance for a bare `%wait`.

```json
{
  "schema_version": 1,
  "rule": "previous_prompt",
  "name": "1ks",
  "artifact_dir": "/home/…/.sase/projects/<key>/artifacts/ace-run/202612/06/20261206205348",
  "project_name": "<project key>",
  "timestamp": "261206_205348"
}
```

- `rule` is `previous_prompt` (bound to the multi-prompt batch predecessor) or
  `latest_named` (the single-launch newest-named-agent lookup).
- Unknown `rule` values are dropped by readers.
- `name` is optional. Every other field is optional too, except that at least one of
  `name` / `artifact_dir` is present.
- It is written once, on the first bootstrap pass that resolves a bare `%wait`, and is
  preserved verbatim across refresh re-execs. It is never written to `waiting.json`.

**B. Scan-wire projections** (sase-core scanner plus Python wire). Both are additive and
`serde(default)`, omitted when empty or `None`. No wire schema bump is needed; this
follows the `wait_turn_bindings` precedent (`crates/sase_core/src/agent_scan/scanner.rs`
`coerce_wait_turn_bindings`; `src/sase/core/agent_scan_wire_markers_wait_turn.py`).

- `wait_identity_targets: [WaitIdentityTargetWire]` on both `AgentMetaWire` and
  `WaitingMarkerWire`.
  - Fields: `artifact_dir` (required, non-empty), plus optional `name`, `requested`,
    `target`, `project_name`, `timestamp`.
  - Projected from `wait_for_artifacts` records that have a non-empty `artifact_dir`.
    Records marked `history_only` are skipped.
  - First `artifact_dir` wins. The list is capped at 64. A malformed entry never fails
    the scan.
- `bare_wait: BareWaitWire | None` on `AgentMetaWire`, with the same fields as contract
  A minus `schema_version`.
  - When the meta has no `bare_wait` but has a `batch_predecessor_context` object, the
    scanner synthesizes `rule = "previous_prompt"` from that object.
  - So legacy rows like today's `1kt` light up with no migration.
- The list projection (`crates/sase_core/src/agent_scan/list/project.rs`) carries both
  fields, the same way it carries `wait_turn_bindings`.

The join from an identity to a live agent's name and status is TUI glue. It extends the
existing in-memory `AgentWaitStatusMaps` pass and needs no I/O on render paths.
Enriching `sase agent list` / mobile labels is out of scope. If a second frontend needs
these labels, move the join into sase-core (decisions:rust-core-required).

## Phases

### Phase `wire`: Project wait identity targets and bare-wait provenance

- size: medium
- depends on: none

Goal: the TUI `Agent` knows about identity-only wait targets and bare-wait provenance.

1. sase-core (open it with `sase repo open sase-core` and read its `AGENTS.md`):
   - Add `WaitIdentityTargetWire` and `BareWaitWire` to
     `crates/sase_core/src/agent_scan/wire.rs`.
   - Add the scanner coercion next to `coerce_wait_turn_bindings`, including the
     `batch_predecessor_context` synthesis for `bare_wait`.
   - Add the list projection.
   - Add tests mirroring the `scanner_*_wait_turn_bindings_*` tests: derivation,
     history-only skip, cap, malformed entries, waiting-marker projection, synthesis
     from `batch_predecessor_context`, and explicit `bare_wait` winning over synthesis.
   - Add a CHANGELOG entry.
2. sase Python adapters:
   - Add dataclasses plus `*_from_payload` helpers in a new small module beside
     `src/sase/core/agent_scan_wire_markers_wait_turn.py` (keep each module under the
     500-line cap).
   - Decode them in `src/sase/core/agent_scan_list_conversion.py`.
   - Add `Agent` fields in `src/sase/ace/tui/models/_agent_state_queue.py`.
   - Populate them in all three loaders. Wire:
     `models/_loaders/_meta_enrichment_wire.py`. Compact: `_compact_meta_enrichment.py`.
     Filesystem: `_meta_enrichment_filesystem_impl.py` /
     `_meta_enrichment_filesystem_waiting.py`.
   - `waiting.json` identity targets override meta ones, the same rule as `waiting_for`.
   - Update the merge in `models/_dedup.py` and include both fields in
     `agent_render_key` (`widgets/_agent_list_render_cache.py`).
3. Move sase's `sase-core-revision.txt` CI pin, and the `sase-core-rs` version window if
   one is required, past the sase-core commit, per `docs/rust_backend.md`.
4. Tests:
   - Loader tests prove a fixture shaped exactly like `1kt` (name-less record plus
     `batch_predecessor_context`) yields one identity target and a `previous_prompt`
     `bare_wait`.
   - They also prove an explicit `bare_wait` with `latest_named` round-trips.

### Phase `pin`: Record and pin bare `%wait` resolution in the runner

- size: medium
- depends on: none

Goal: every bare `%wait` gets an immutable `bare_wait` record (contract A), and refresh
re-execs never re-resolve it.

1. First, add a regression test that reproduces the drift: a single-launch bare `%w`,
   then a refresh-pass bootstrap with a newer named agent present (and the waiter itself
   named). Assert that the re-exec keeps the original target in `agent_meta.wait_for`.
   Confirm it fails before the fix.
2. Single launch (`latest_named`):
   - Before directive extraction in the runner prompt prep
     (`src/sase/axe/run_agent_directives_prompt.py`), when the prompt has a top-level
     bare wait and no batch-predecessor binding applies, resolve it once.
   - Use a lookup that returns the name plus its artifact ref. Extend or wrap
     `get_most_recent_agent_name`, keep its candidate rules unchanged, and pass
     `exclude_artifacts_dir=<waiter dir>`.
   - Feed that name to `resolve_wait_agent_args` through a scoped override (for example
     a contextvar in `src/sase/macro/_directive_values.py`). The override must leave
     every other caller's behavior unchanged.
   - Record `bare_wait` with `rule = "latest_named"`.
3. Multi-prompt (`previous_prompt`):
   - When `bind_batch_predecessor_waits` binds `bound_wait_count > 0`, record
     `bare_wait` from the predecessor context.
   - If the context has no name, do one non-blocking read of the predecessor's
     `agent_meta.json` `name`. Never wait for it.
   - Do not change the gating records (`wait_for_artifacts` / `wait_for`).
4. Write `bare_wait` through `build_agent_meta`
   (`src/sase/axe/run_agent_directive_metadata_build.py`). Add it to
   `preserved_agent_metadata`.
   - On a refresh pass, a preserved `latest_named` record supplies the override instead
     of a fresh lookup.
   - Update the refresh module's handoff docstring list.
5. Docs (read `docs_writing.md` via `/sase_memory_read` first): in
   `docs/reference/macros/directive-launch.md`, state the two bare-wait rules, that the
   resolution is pinned once, and where the TUI shows it.

### Phase `lanes`: Wait-target projection, row label, and Wait lane provenance

- size: medium
- depends on: wire

Goal: one projection feeds every wait surface, so the row, lane, counts, and later the
inlay and roster can never disagree. Read `tui.md`, `tui_perf.md`, and
`tui_screenshot.md` via `/sase_memory_read` first.

1. `src/sase/ace/tui/_agent_completion_wait_maps.py`:
   - `collect_agent_wait_status_maps` also builds an artifact index in its existing
     single pass.
   - The index maps a normalized artifact dir (with a `(project_name, timestamp)`
     fallback key) to the owning row's presented label, bucket, and identity.
   - A session-scoped target presents and buckets as its owning session, matching how
     `buckets` names session containers and how chop releases a name-less
     batch-predecessor record on the whole session
     (`src/sase/core/wait_dependency_resolution/_index_member_dir_queries.py`).
2. New `src/sase/ace/tui/models/agent_wait_targets.py`:
   - `WaitTargetView(label, bucket, identity, origin, turn_name)` and
     `agent_wait_target_views(agent, maps)`.
   - It merges `waiting_for` names (tribe references stay in their own lane) with
     identity targets. An identity record whose `name` / `requested` is already listed
     enriches that entry instead of duplicating it.
   - `origin` is `bare_previous_prompt`, `bare_latest_named`, or `explicit`, matching
     `bare_wait` by artifact dir, then by name.
   - Labels follow the fallback chain in Design. The project label comes from the
     display snapshot.
3. Make identity-only targets count everywhere waits are judged:
   - `wait_dependencies_satisfied`, `wait_dependency_status_counts`, and
     `missing_wait_dependency_names` (`_agent_completion_wait_queries.py`).
   - The row inputs (`widgets/_agent_list_build_rows.py:320-333`) and the single-row
     patch path (`widgets/_agent_list_build_patch_single.py:93-118`).
   - The detail-panel gate that only builds status maps when `waiting_for` is non-empty
     (`widgets/prompt_panel/_agent_display_render_main.py:152-167`).
4. Row (`widgets/_agent_list_render_agent_status.py` WAITING branch, plus
   `wait_status_presentation.py`):
   - Exactly one agent target, no bead or hood targets, and no epic-follow token for
     that target renders `(WAITING <badge> <label>)`. The badge comes from
     `WAIT_STATUS_BADGES` or `WAIT_UNKNOWN_BADGE`. The label uses `WAIT_BEAD_ID_STYLE`.
   - A bound turn attaches as `<label> → turn <turn>` on that token, not as a second
     copy.
   - Every other case is unchanged.
5. Wait lane (`widgets/prompt_panel/_agent_wait_section.py` `build_wait_lanes`):
   - Render from the projection.
   - Append the provenance note for bare origins. The `%w` chip reuses
     `MACRO_TOKEN_STYLES["directive"]` from `src/sase/ace/tui/util/macro_syntax.py`.
6. Tests:
   - Unit tests for the projection: dedupe, session presentation, the unnamed fallback
     label, and origin matching.
   - Row and lane tests beside
     `tests/ace/tui/widgets/test_agent_list_wait_dependency_status.py` and
     `test_agent_wait_section.py`.
   - A new PNG golden `agents_waiting_bare_previous_prompt_120x40.png`: `1ks` RUNNING,
     `1kt` WAITING via a name-less record, `1kt` selected.
   - Regenerate only goldens whose change is required by these rules, and list them in
     the commit.
7. Docs: the `Wait state` bullet in `docs/reference/tui/agents-main-deck.md`, and the
   WAITING row description in `docs/reference/tui/agents-tab.md`.

### Phase `inlay`: Virtual target inlay after bare `%w` in the raw prompt

- size: small
- depends on: lanes

1. Factor a span-returning helper out of `_has_non_explicit_wait_directive`
   (`src/sase/agent/names/_resume.py:259`) so bare-wait classification stays
   single-sourced. It must keep the fenced and disabled-region protection.
2. In `_render_raw_prompt` (`widgets/prompt_panel/_agent_display_prompt_render.py`),
   after highlighting, insert ` → <label>` after each bare wait token.
   - Insert by slicing the Rich `Text` so existing spans survive. Style: arrow
     `dim #AF87FF`, label `italic #FF87D7`.
   - The label is the bare-origin `WaitTargetView`.
   - For legacy rows with no `bare_wait`, use the sole agent target only when the agent
     has exactly one agent target and the prompt has no explicit agent waits. Otherwise
     render nothing.
   - Never call `get_most_recent_agent_name()` from the TUI.
   - Cover the detached-identity raw-prompt path (`_agent_display_macro.py`) as well.
   - Add the label to both memo keys.
   - Skip the inlay in hint mode, where offsets matter, and in any copy or yank of the
     prompt.
3. Tests: highlight tests beside `test_agent_display_raw_prompt_highlight.py` and
   `test_identity_header_raw_prompt.py`, plus a PNG golden
   `agents_waiting_bare_prompt_inlay_200x40.png`.

### Phase `roster`: WAITING ON jump roster

- size: medium
- depends on: lanes

1. Add a `WAITING ON` roster section (accent `#AF87FF`, section id `waiting_on`, anchor
   prefix `wait:`) following `append_lane_neighbors_section`
   (`widgets/prompt_panel/_agent_display_neighbors.py`) and `append_member_roster`.
   - Extend `MemberJumpRole` with `wait_target`.
   - Show it only while the selected agent is WAITING.
   - Number it first in the shared sequence, so the first target is `0`.
   - Rows come from the projection.
   - Targets missing from the snapshot render as unnumbered dim `?` rows. Dismissed
     targets use the existing `dismissed` role, which opens them in the Archive.
   - Merge into `merged_member_jump_map` (`_agent_display_header.py:372-380`) so the
     jump panel and digit keys pick it up.
2. > [!decision] reverse_roster Also add a `WAITED ON BY` roster on any agent that
   > WAITING agents target. It is built from a reverse index in the same status-map
   > pass, numbered right after `WAITING ON`, and lists only WAITING waiters.
3. Tests: jump-map and roster unit tests, plus a PNG golden
   `agents_waiting_on_roster_120x40.png`.
4. Docs: the jump-roster description in `docs/reference/tui/agents-tab-panels.md`, and
   `docs/reference/glossary.md` if it is not generated from the glossary web.
5. > [!decision] glossary_jump_rosters Use `/sase_memory_write`, then edit
   > `sase/memory/glossary/agent-relation-jump-target.md` so the roster enumeration
   > includes `WAITING ON` (the selected WAITING agent's agent wait targets), plus
   > `WAITED ON BY` if `reverse_roster` is true. Run `sase memory init`.

## Verification (every phase)

- Read `lint_and_test.md` via `/sase_memory_read` before finishing.
- Run `just check` only (decisions:check-full-is-explicit, decisions:guarded-recipes).
- sase-core phases also run that repo's own checks.

## Out of scope (record as `PROPOSED FOLLOW-UP:` on the phase bead)

- Showing a pre-launch preview of a bare `%w` target in the prompt composer. This needs
  single-launch resolution moved to submit time so the preview equals the result.
- Revisiting the `latest_named` candidate rules: cross-project scope, session turns and
  hidden agents counted as candidates, and launched-but-unnamed agents skipped.
- `sase agent list` / mobile labels for identity-only targets.
- Prefilling identity-only targets in the `w` edit-wait modal.
- Bare-wait re-resolution on retry or relaunch.
