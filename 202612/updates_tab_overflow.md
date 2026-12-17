---
tier: tale
title: Keep each Updates entry on one line
goal:
  Fit each left-pane row to the available terminal cells while preserving identity,
  update status, and full details on selection.
size: medium
proposed_by: bbugyi200.athena.1nl
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-17 08:08:41
status: wip
---

# Keep each Updates entry on one line

In the SASE Admin Center (`#`, then `8`), give every inventory entry exactly one line.
Keep the three groups, their spacing, the Built-in and Community headings, and the full
detail pane. A reader should be able to spot what is installed, what will change, and
what is marked without tracing text onto the next line.

## The failure to reproduce

Bob task `sase.md#^fix-updates-tab-overflow` follows the completed `^updates-3-groups`
work. Its screenshot (`20261217_074905.png`) shows a wide terminal with two broken rows.
The selected Spotify command leaves “spotify” alone on a second blue line. The Bob
plugin's target build, command and cyan update arrow all fall below its name. Use these
fixture values directly.

| Plugin                        | Installed                   | Latest                      | Command   |
| ----------------------------- | --------------------------- | --------------------------- | --------- |
| Built-in `spotify`            | `0.1.1+untagged.g2221a35d9` | same                        | `spotify` |
| Community `bobs-org/sase-bob` | `0.1.0+untagged.g625f4402b` | `0.1.0+untagged.g9c7c999cf` | `bob`     |

Both are editable. The full prompts take 62 and 100 terminal cells. The 58-cell
`#updates-list-panel` in `src/sase/ace/tui/styles.tcss` leaves 54 for the prompt after
borders and padding, 52 with the usual scrollbar. The existing
`config_center_updates_digest_120x40.png` even shows a 53-cell Claude Code row with `↑`
on its own line. A headless Textual reproduction confirmed both plugin wraps. Simple end
clipping leaves `❯ sas…` and loses the Bob update destination.

## Desired result

At 52 usable cells aim for these lines. The first four spaces reserve the mark column.
Keep today's accent colors, dim versions, bold installed commands, dim previews, green
checks, cyan arrows and yellow warnings. The selection fills exactly one line. Short
rows keep their current text, spacing and spans.

```text
    ● spotify  v0.1.1…g2221a35  dev  ❯ sase spotify
    ● bobs-org/sase-bob  g625f440 → g9c7c999  dev  ↑
[✓] ● Claude Code  v1.0.0 → v1.1.0  [self managed] ↑
```

Spotify keeps its whole command. For Bob the differing commits matter more than the
repeated base version or the command. Selecting either row still reveals full versions
and commands. Keep the current pane split, keybindings, filter fields, action targets
and details. This is one bounded TUI change under `decisions:rust-core-required`. Leave
shared version derivation, plugin discovery and the command format from
`decisions:plugin-commands` intact.

## Implementation

1. **Build one styled prompt from the existing fields.** In
   `src/sase/ace/tui/modals/plugins_browser_rendering.py`, factor the contents of
   `_row_text` and `_append_row_command_chip` into a small presentation helper beside
   the mixin, e.g. `plugins_browser_row_layout.py`. Capture the row's display fields,
   mark, optional jump prefix, CLI warning, ordered command chips and verbose fields as
   separate parts. Use the existing `format_command_chip`, cached preview lookup and
   PATH result. Use full `UpdateRow.version_label` for the roomy form. Derive compact
   alternatives from the corresponding display values in `plugins_browser_rows.py`,
   including the editable plugin's `latest.current_version` preference. Keep the full
   form available through `_row_text(row)` and the option prompt's `.plain` for existing
   callers. Both forms share the same parts. Never parse a finished row or alter the row
   model to fit the screen.

2. **Fit at paint time.** Give inventory options a small Textual `Visual` that reports a
   height of one and the full prompt's natural width. Feed the actual
   `render_strips(width, …)` width into a pure fitter. Textual has already deducted the
   border, padding, scrollbar and option gutter. Delegate the fitted styled `Text`
   through `Content.from_rich_text` with the incoming style and render options. This
   keeps focus, hover and selection coloring. Use scoped `text-wrap: nowrap` and
   `text-overflow: ellipsis` on `PluginsBrowserPane #updates-list` as a final guard
   including disabled headers. Preserve counts, failure labels and one blank option per
   group gap at normal widths. Keep error and loading messages outside the list
   readable. Rich `Text.no_wrap` alone is lost in Textual's conversion to `Content`.
   Avoid hard-coded width subtraction, resize-triggered inventory rebuilds, extra timers
   and I/O. The same option must expand again as space returns.

3. **Fit whole fields in a predictable order.** Measure in terminal cells with Rich's
   `cell_len` or `Text.cell_len`. Normalize line breaks and tabs in external display
   values for this list only. Return the full line first whenever it fits. For overflow
   use a short, ordered set of candidates.
   - Reserve the actual styled jump hint, the stable four-cell mark slot, `●` or `○`,
     the name and essential state. Keep `↑` when updatable, `⚠ not on PATH` for off-PATH
     installs and meaningful editable states such as `local changes`. Keep brackets and
     arrow pairs intact. Start by shrinking two-space gaps to one as needed, from the
     right, without shifting the name column. Drop the verbose timestamp then stars
     before sacrificing normal fields. Restore comfortable gaps when a shorter candidate
     allows them.
   - Shorten recognized Git build metadata (see `src/sase/version/_display.py` for the
     existing shapes) before dropping the first command. For a single build keep the
     release and abbreviated commit. For same-base updates show distinct short Git IDs
     with `→` and `dev`. Start at seven hex digits and extend when prefixes collide. For
     different releases keep both release numbers when possible. Preserve dirty state.
     Handle unknown formats as opaque values. Never imply two different builds are
     equal, display a shortened version as an exact release, or leave a bare `→`.
   - Remove optional command chips from the end as whole units. Keep a complete install
     route such as `[npm]` or `[script]` on missing CLIs ahead of a redundant
     `not installed` label. Keep the update transition ahead of an installed CLI's
     source badge or a plugin command. After dropping a field, try the fuller version
     again with the recovered space. For exceptionally long transitions fall back to a
     clearly indicated target alone, then the update glyph. Long names get a single
     middle ellipsis, favoring the repository suffix for `owner/repo`. Maintain a
     recognizable name before spending space on optional metadata.
   - At extremely small widths, reduce warnings to `⚠`, reclaim unused spacing, then
     retain whole hint, mark and status symbols as space allows. Use a single ellipsis
     for otherwise unrepresentable content and empty text for a zero budget. Never split
     wide characters or strand combining marks. Every positive-width prompt must paint
     one strip within budget.

4. **Use the same prompt for every repaint.** Route `_create_options` and `_refresh_row`
   through `_row_label`. For a patch get the logical index from `_row_logical_row` and
   keep `_row_option_index` for the actual replacement. Currently the latter path calls
   `_row_text` directly and loses an active hint on lazy version or command completion.
   Use `apply_jump_hint_prefix` with its real width. Preserve filter-time option reuse
   when the full presentation inputs match, including styles and hints. Keep mark
   changes and async completions as single-row replacements. Leave disabled IDs,
   bookmarks, jump targets, sorting, debounce and selection guards in place.

## Verification and acceptance

- Add pure layout tests under `tests/ace/tui/`. Cover the three examples above, exact
  fit and one cell less, a sweep of widths from 0 through the longest full prompt, long
  core and plugin dev versions, colliding commit prefixes, mixed-width names and
  combining accents, multiple commands and declared previews, marks plus multi-character
  hints, verbose data, missing CLIs and PATH warnings. Assert meaningful retained
  fields, styles, a single line, the cell bound and restoration of the full form.
- Use the existing `_plugins_browser_pane_helpers.py` fixtures and `AcePage` to test the
  mounted list. Assert actual `render_line` content and
  `virtual_size.height == option_count` after layout, including banners, headings and
  gaps. Exercise both scrollbar states by filtering and restoring rows, and narrow then
  widen the panel in the test. Check that the same highlighted key, focus, marks and
  full detail survive width changes. Exercise group navigation, verbose toggle, hint
  entry and cancel, and a lazy version or preview completion during jump mode. Prove the
  painted hint still selects the intended row. Run the focused browser and
  `test_updates_tab_commands.py` tests. Prompt strings alone cannot catch Textual
  wrapping.
- In `tests/ace/tui/visual/test_ace_png_snapshots_config_center_plugins.py` add a
  deterministic screenshot with both sample plugins in view and Spotify highlighted.
  Follow the commands fixture's summary/problem stubs, pin the loaded data and wait for
  settled detail. Inspect the new capture, digest, dev-update, verbose, marked and
  command examples. Confirm one highlight band, aligned names, intact groups and
  complete detail data.
- Follow `tui_screenshot.md` and `lint_and_test.md`. Target
  `just fix-tui-screenshots --` at the three visual modules matching
  `test_ace_png_snapshots_config_center_{plugins,plugin_actions,agent_cli_install}.py`
  under `tests/ace/tui/visual/`. Inspect the report and every changed group, resolve
  skipped or unstable captures, then run the same selectors with `--check` twice, once
  with `TZ=UTC`. Finish with `sase tool run check` per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`.
