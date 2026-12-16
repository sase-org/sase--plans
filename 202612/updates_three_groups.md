---
tier: tale
title: Three groups on the Updates tab
goal:
  The Updates tab reads as three groups — SASE, Plugins, and Agent CLIs — while every
  current update action stays where it is.
size: medium
proposed_by: bbugyi200.athena.1n7
proposed_with: grok/grok-4.7
create_time: 2026-12-16 08:40:10
status: wip
---

# Plan: Three groups on the Updates tab

The Updates list in SASE Admin Center (`#`, then `8`) is one master/detail inventory. A
flat `OptionList` (`#updates-list`, 58 columns in `src/sase/ace/tui/styles.tcss`) shows
every core package, plugin, and agent CLI under four dim dashed headers: `── SASE ──`,
`── Plugins · Built-in ──`, `── Plugins · Community ──`, and `── Agent CLIs ──`. The
task's screenshot circles three clusters: SASE (`sase` and `sase-core`), every plugin,
and the agent CLIs. Built-in and Community are one cluster, not peers of SASE.

Make those three clusters read as groups. Leave the inventory, the detail pane, and the
update actions alone.

## What the list shows

Keep one `OptionList`, one focus target, and the existing row model. `UpdateRow.section`
stays `sase | plugins-builtin | plugins-community | agent-clis`. `select_rows` still
returns those four sections, updatable rows first inside each section, empty sections
omitted. A presentation helper maps sections onto three groups, in this order: SASE,
Plugins, Agent CLIs.

Each visible group starts with one disabled banner. SASE and Agent CLIs then show their
item rows. Plugins shows its sections underneath the one banner:

- When both plugin sections have visible rows: a dim `Built-in` label, the built-in
  rows, a bold yellow `Community` label, the community rows. Yellow is the existing
  `_COMMUNITY_STYLE`.
- When only built-in rows are visible: no `Built-in` label. The Plugins banner is the
  heading.
- When only community rows are visible: the Plugins banner plus the `Community` label.
  The label is the third-party warning, so it stays even when it is the only plugin
  section.

A disabled gap row (prompt is a single space) sits between groups. No gap before the
first group and none after the last. No gap between Built-in and Community.

Banner text is one Rich line, left aligned, short enough for the 58-column list:

- Quiet: `▍ SASE · 2`
- Updates in that group: `▍ Plugins · 8 · ↑ 2`
- That group's source failed and it has no updates: `▍ Agent CLIs · 7 · check failed`

`▍` is U+258D. The count is the number of visible item rows in the group. `↑ N` counts
only visible rows with `update_available`, uses the same `↑` glyph and bold cyan as the
row marker in `plugins_browser_rendering.py`, and appears only when N is greater than
zero. `check failed` uses `UPDATE_CAUTION_ACCENT` (`#FFAF5F`) and appears only when this
group's name is already in `_failed_source_lines` and the banner has no `↑ N`. The long
error stays on the status lines above the list. A group with both updates and a failed
source shows `↑ N`; the status lines still carry the failure.

Rail and name ink, bold:

- SASE: `UPDATES_ACCENT` (`#AFFF87`)
- Plugins: the existing plugin accent `#AF87FF`
- Agent CLIs: `AGENT_CLI_ACCENT` (`#AFD7AF`)

The ` · N` count is dim. Item rows keep their current glyphs, provider colors, `dev`
markers, command chips, and version text. Do not paint the banner background from update
state. The name is the identity; `↑ N` and `check failed` are the only state words. Do
not write `up to date` on a banner. The header above the list already says when
everything is current.

Option ids:

- SASE banner keeps `__header__sase`. Agent CLIs banner keeps `__header__agent-clis`.
- Plugins banner is `__header__group-plugins`.
- Built-in and Community labels keep `__header__plugins-builtin` and
  `__header__plugins-community`.
- Gap after a group is `__header__gap-<group>`.

`_is_item` already treats every `__header__` id as chrome. Banners, subgroup labels, and
gaps stay out of `j`/`k`, `'`, and mark advance.

Leave the list width at 58. Do not add a second list, sub-tabs, or columns. The pane's
job is still one place to update all three, and the detail column needs the remaining
width. Nested boxes inside the list border would fight that border; color, weight, and
the blank gap are the separation.

If a visual snapshot shows `▍` occupying two cells, replace the rail with one space
whose background is that group's ink. Do not ship a two-cell rail.

## Motions and actions

`[` moves to the first item row of the previous visible group. `]` moves to the first
item row of the next visible group. Both wrap. They skip banners, labels, and gaps. With
only one visible group, they do nothing and show no toast. If the target item is already
highlighted, do not assign `highlighted` again.

Bind them on `PluginsBrowserPane`, next to the other list motions:
`("[", "prev_group", "Previous group")` and `("]", "next_group", "Next group")`. Add
`[ ] group` to the pane hint line, immediately before `' jump`. These are pane bindings,
like `j` and `k`. Leave `src/sase/default_config.yml` alone.

Set the highlight the same way `_rebuild_options` does:
`ProgrammaticSelectionGuard.prepare(key, logical_row)`, then assign
`option_list.highlighted`. The detail pane keeps its debounced refresh.

`[` and `]` are outside `JUMP_HINT_CHARS`. While jump mode is active,
`PluginsBrowserJumpMixin.on_key` already treats a non-hint as "leave jump mode". The
group actions must no-op when `jump_mode_active` is true, so a binding that also runs
cannot move the selection in the same keypress.

Leave these as they are:

- `g` / `G` scroll the detail to top and bottom.
- `*` marks every visible row in the highlighted row's section (`plugins-builtin`,
  `plugins-community`, or `agent-clis`), not the whole Plugins group. Community installs
  stay opt-in.
- Mark advance still uses `_MARK_SECTION_GROUPS`, so a plugin mark walks Built-in and
  Community, and an agent-CLI mark stays inside Agent CLIs.
- Filter matching, `' ` jump across every item row, marks, `i` / `U` / `x` / `m`,
  pane-wide `u` and `A`, `a` sync, `H` history, `r`, and the header digest.
- Opening the tab still reads caches only. `r` is still the network refresh.
- The top-bar updates chip and the `,U` Update panel.

## Where to change it

Presentation stays in this repo. `decisions:rust-core-required`: grouping is TUI chrome
over a row model the CLI does not share, so nothing moves to `sase-core`.

- `src/sase/ace/tui/modals/plugins_browser_rows.py` — group order and the
  banner/label/gap projection. Keep section sort and filtering here or in the renderer,
  whichever already owns `_grouped`, and keep the four section values.
- `src/sase/ace/tui/modals/plugins_browser_rendering.py` — banner and label `Text`,
  option ids, reuse of unchanged `Option` objects by id (the same reuse path rows
  already use).
- `src/sase/ace/tui/modals/plugins_browser_pane.py` — `[` and `]` bindings.
- `src/sase/ace/tui/modals/plugins_browser_status.py` — the `[ ] group` hint.
  Failed-source detection already lives here; the banner should call that result rather
  than parse error strings.
- `src/sase/ace/tui/widgets/update_accents.py` — use the existing accent constants. Do
  not add a new palette.

Rebuild banners inside the existing `_create_options` / `_rebuild_options` path. No new
worker, timer, or disk read. Reuse an `Option` when its id and plain text are unchanged.

## Docs

Update the two reference pages that list the four peer headers:

- `docs/reference/tui/updates-tab.md`
- `docs/reference/tui/admin-center.md`

Say that the list is three groups, that Plugins contains Built-in and Community, and
that `[` / `]` move between groups. Leave page paths where they are. Leave `INSTALL.md`
and the provider pages unless a sentence still claims the four dashed headers.

## Verification

`decisions:check-full-is-explicit`: run `just check`. Do not run `just check-full`.

Before editing, read `tui.md`, `tui_perf.md`, `tui_screenshot.md`, and
`lint_and_test.md` with `sase memory read`.

Update the tests that assert the dashed headers, including
`tests/ace/tui/test_plugins_browser_rows_select.py` and
`tests/ace/tui/test_plugins_browser_pane_inventory.py`. Add coverage for:

- Three banners in order, plugin labels only in the cases above, gaps only between
  groups.
- A filter that matches one group drops the other banners.
- `↑ N` counts visible updates only, and a failed source with no updates shows
  `check failed`.
- `*` still marks one plugin section.
- `[` / `]` wrap, no-op on a single group, and do not move during jump mode.

Then update the Updates-tab PNG goldens with `just fix-tui-screenshots`, targeted at the
snapshot modules under `tests/ace/tui/visual/` whose titles start with
`ACE SASE Admin Center — Updates tab`. Follow `tui_screenshot.md`: the command can be
long enough to need `/sase_monitor`, generation is not approval, and the report plus the
changed PNGs have to be read. Confirm in those PNGs that the three banners are distinct,
the rail is one cell, Community is yellow, a quiet group has no state word, an update
shows `↑ N`, a failed source shows `check failed`, and the detail pane still follows the
highlighted row.
