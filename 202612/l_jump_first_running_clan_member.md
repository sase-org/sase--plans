---
tier: tale
title: Jump l to the first running clan member when several are running
goal:
  Pressing `l` on an Agents-tab clan row with two or more running members selects the
  topmost running member row, and the footer advertises it as "first running member".
size: small
decisions:
  failed_members:
    ask:
      With nothing running and 2+ failed members, should `l` also jump to the first
      failed member?
    choices:
      running_only:
        Only the running rule changes; several failed members still just reveal the clan
      mirror_failed:
        Failed mirrors running; `l` picks the topmost failed member ("first failed
        member")
    default: running_only
    why:
      The task asks only about running members; the failed-member contract stays as is
    answer: mirror_failed
proposed_by: bbugyi200.athena.1ll
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 12:02:50
status: wip
---

# Plan: `l` on a clan with several running members jumps to the first one

## Problem

On the Agents tab, pressing `l` on a selected clan row jumps to a member only when
**exactly one** direct member is running (or, with nothing running, exactly one failed).
With two or more running members, `l` only expands a collapsed clan, and on an expanded
clan it does nothing.

The task's screencast (Bob task `^l-keymap-jump`) shows the clan `research.6d`
(`RUNNING [R2 W1 D5]`, a layered clan with four waves) selected and expanded. Wave 3
holds two running members, `research.6d.image` and `research.6d.plan`, rendered in that
order. The user pressed `l` three times and the selection never moved. The expected
result: the first `l` selects `research.6d.image`, the topmost running member row under
the clan.

### Where the current rule lives

- `src/sase/ace/tui/models/_agent_clan.py` → `clan_lone_running_member(agent)` returns
  the single unique direct member whose `agent_status_bucket` is in
  `_CLAN_RUNNING_BUCKETS` (`Running`/`Starting`, matching the clan row's `R` chip). It
  returns `None` when two or more are running. Its only production caller is the
  resolver below.
- `src/sase/ace/tui/actions/agents/_folding_clans.py` →
  `AgentPanelClanFoldingMixin._resolve_member_jump_target()` turns that into a
  `_MemberJumpTarget(row, label="running member")`. `_expand_fold()` in
  `_folding_agent_groups.py` calls it and jumps through `_jump_to_member_row()` →
  `_try_reveal_agent_row()`, which reveals through folds and records a jump anchor. The
  footer (`_display_detail_footer.py`) calls the same resolver and shows
  `jump_target.label` as the `l` chip. Because the key and the chip share one resolver,
  they cannot disagree.

### Which member counts as "first"

"First" means the topmost running member **as rendered in the Agents list under that
clan**. `l` is a list-navigation key, and the screencast's expectation is the topmost
row. That order comes from `project_clan_tree()` → `_sort_clan_member_units()` in
`src/sase/ace/tui/models/_agent_tree_clan.py`:

- layered clans sort by wave rank;
- other clans sort by status priority, with a stable sort that keeps input row order.

The complete projection, `app._agents_with_children`, holds rows in exactly that order:
each container is followed by its sorted member rows, including members hidden by a
collapsed clan fold. It is also the list `_try_reveal_agent_row` resolves against.

Two other orders must **not** be used:

- `clan_members()` iterates `container.runtime_children`. That order is deliberately
  sticky across refreshes (`prior_runtime_order` in `_container_for_clan`), so it can
  differ from the rendered order.
- `ordered_clan_members()` (the detail panel's `CLAN MEMBERS 0-9` chips) uses launch
  order for non-layered clans, which differs from the list's status-then-input order.

### Boundary

This is presentation-only TUI selection and keybinding behavior. Per the Rust-core
boundary memory it stays in this repo, and no `sase-core` change is needed. No accepted
decision record governs this keymap behavior.

## Design

1. **Model helper** (`src/sase/ace/tui/models/_agent_clan.py`): replace
   `clan_lone_running_member` with `clan_running_members(agent) -> tuple[Agent, ...]`.
   It returns the clan's unique (identity-deduplicated) direct members whose
   `agent_status_bucket` is in `_CLAN_RUNNING_BUCKETS`, in `clan_members()` order, and
   `()` for a non-clan row. Keep its docstring aligned with the `R` chip definition: a
   `FINALIZING`/`RETRYING` overlay still counts while its bucket stays Running. Update
   `__all__`. Delete `clan_lone_running_member` rather than leaving it unused, because
   Symvision flags unused symbols. No other production caller exists; check with grep
   before deleting.
2. **Ordering in the resolver** (`_folding_clans.py`): add a small private helper on
   `AgentPanelClanFoldingMixin`, for example
   `_first_member_in_display_order(candidates)`. It builds an `identity -> candidate`
   map, walks `self._agents_with_children` once (falling back to `self._agents` when
   that attribute is missing or empty), and returns the candidate behind the first
   matching identity. If no candidate appears in the projection, it returns
   `candidates[0]`. In that case the reveal fails and `_expand_fold` falls back to plain
   expansion with no toast, exactly as for a lone member today (see
   `test_reveal_failure_falls_back_without_toast`). Only walk the projection when there
   are two or more candidates. The lone case keeps its current cost, and the footer path
   does at most one cheap identity pass over the loaded roster (the reveal path already
   scans this list).
3. **Resolver branch** in `_resolve_member_jump_target()`, clan-container case:
   - `running = clan_running_members(selected)`.
   - One running member: unchanged. Target it with label `"running member"`, still
     returning `None` when its identity equals the selected row's.
   - Two or more: target `_first_member_in_display_order(running)` with label
     `"first running member"`. The footer chip then reads `l first running member`. Keep
     the same self-identity guard.
   - No running member: unchanged (`clan_lone_failed_member` branch).
   - The non-clan branches (session lone running monitor, failed turn), whole-panel
     focus, banner focus, Archive, and Tools-card routing are untouched.

   The jump still stops at the member row and never opens a member session. A second `l`
   on that member applies the member's own rules (lone running monitor or failed turn).
   Repeated `l` does **not** cycle through running members; that is out of scope.

4. **Docstrings**: update `_resolve_member_jump_target`'s and `_expand_fold`'s
   (`_folding_agent_groups.py`) descriptions of the clan rule. Update the class
   docstring or module comments that say "exactly one running member" where they
   describe the jump. Do not touch the separate clan _status mirroring_ rule
   (`status_display_agent` / `apply_clan_container_status`), which keeps its "exactly
   one running member" semantics.

> [!decision] failed_members = mirror_failed Also add
> `clan_failed_members(agent) -> tuple[Agent, ...]`. It keeps
> `clan_lone_failed_member`'s "nothing running" gate: return `()` if any member is in a
> running bucket, in flight, or owns an in-flight session turn. Use it to replace
> `clan_lone_failed_member`, deleting the old helper once it has no callers. In the
> resolver's no-running branch, one failed member keeps label `"failed member"`, and two
> or more target `_first_member_in_display_order(failed)` with label
> `"first failed member"`. Rewrite `test_two_failed_keeps_today_behavior` in
> `tests/ace/tui/test_agent_clan_failed_member_l_jump.py` to expect the jump to the
> topmost failed member. Port the `clan_lone_failed_member` model tests in
> `tests/test_agent_clan.py`. The docs and help wording below say "first failed member"
> instead of "exactly one failed member".

## User-facing text and docs

Route per the docs-writing rules: this changes an existing feature's behavior, so update
its Reference pages and the keymap comment. Do not add prose elsewhere.

- `src/sase/default_config.yml`, comment block above `expand_or_layout` (about lines
  1031-1040): say that on a clan row `l` jumps to the lone running member, or to the
  first running member in list order when several are running, still stopping at the
  member session row. Leave the rest of the comment as is.
- `src/sase/ace/tui/modals/help_modal/agents_mode_sections.py`: change
  `"Clan/session: jump to lone running/failed node"` to
  `"Clan/session: jump to first running/lone failed node"` (`mirror_failed`:
  `"Clan/session: jump to first running/failed node"`), and update the assertion in
  `tests/test_keymaps_display_help_agents.py`.
- `docs/reference/agents/agent-clans.md` (the paragraph near "When exactly one direct
  member is running (the row shows `R1`)"): describe the new rule. With one running
  member `l` selects it; with several (`R2`+) it selects the topmost running member row
  in the clan's list order (wave order for layered clans). Keep the stop-at-session,
  expand-first, and failed-member sentences accurate.
- `docs/reference/tui/agents-tab-panels.md` (near "On a clan with one running member"):
  make the same correction in one sentence.
- `docs/reference/tui/agents-tab-grouping.md` (near "jumps to its only running member"):
  make the same correction in one sentence.
- Run `just fix` afterwards so any generated keymap/docs artifacts stay in sync. Do not
  edit `CHANGELOG.md`; release-please owns it.

## Tests

Update `tests/ace/tui/test_agent_clan_running_member_l_jump.py`:

- Replace `test_two_running_collapsed_only_expands`: a collapsed clan with
  `["RUNNING", "RUNNING", "DONE"]` now expands only the clan fold and selects the first
  running member in projection order. Assert the jump anchor stack grows by one and
  there are no notifications.
- Replace `test_two_running_expanded_is_noop`: an expanded clan with
  `["RUNNING", "STARTING", "DONE"]` selects the first running/starting member in
  rendered order without changing fold state.
- Add an ordering regression test where list order differs from `clan_members()` /
  `runtime_children` order. Build a layered clan with `Agent.waiting_for` (see
  `_member()` in `tests/ace/tui/widgets/test_agent_list_clan_wave_gutter.py`): a running
  wave-2 member placed **first** in the input rows (and therefore first in
  `runtime_children`), and a running wave-1 member placed second. After
  `project_clan_tree`, assert that `l` on the clan selects the wave-1 member, the
  topmost rendered row. Also assert the precondition that `clan_members(container)[0]`
  is the wave-2 member, so the test really exercises the ordering helper.
- Add a test for the reveal-failure fallback with several running members: remove the
  first running member from `_agents_with_children`, and `l` selects the second running
  member, the first one still present in the projection.
- Keep the one-running, zero-running, whole-panel-focus, banner-focus, and real-app
  tests passing unchanged. Add a real-app (`AcePage`) case that mirrors the screencast:
  two running members, the clan row selected, press `l`, and the topmost running member
  is selected.
- Footer: add a resolver-level assertion that a clan with two running members yields
  `label == "first running member"` and a lone one still yields `"running member"`. The
  footer rendering tests in
  `tests/ace/tui/widgets/test_keybinding_footer_llm_calls_detail.py` take the label as
  input and need no change.

Update `tests/test_agent_clan.py`: port the `clan_lone_running_member_*` tests to
`clan_running_members`:

- non-clan row → `()`;
- a lone running member;
- `STARTING` counts as running;
- two running → both, in `clan_members` order;
- zero running → `()`;
- identity deduplication.

Visual goldens: the new chip can appear in any PNG golden whose selected row is a clan
with two or more running members. Follow `tui_screenshot.md` › Golden Maintenance. Run
`just test-visual` scoped to the clan suites
(`tests/ace/tui/visual/test_ace_png_snapshots_agents_clan*.py`, `..._clans.py`,
`..._group_clan_collapse.py`, `..._panel_clan_collapse.py`,
`..._tribe_clan_summaries.py`) through `/sase_monitor`. If a golden differs only by the
new `l first running member` footer chip, regenerate those goldens with a targeted
`just fix-tui-screenshots -- <selectors>` and inspect the report and every changed
image. Any other difference is a bug in this change and must not be accepted.

## Verification

1. `sase tool run check` passes (lint gates, including Symvision for the deleted helper,
   plus the scoped tests).
2. The targeted visual check above is clean, or its goldens changed only by the intended
   chip.
3. Optional live confirmation: run `sase screenshot` against a TUI with a clan that has
   two running members. Select the clan row, press `l` (`-p l`), and confirm that the
   topmost running member row is selected and the footer showed `l first running member`
   before the press.

## Out of scope

- Cycling through running members on repeated `l`.
- Changing the session rule (lone running monitor / failed turn).
- Changing how a clan row mirrors a lone running member's status.
- Any `sase-core` / Rust change.
