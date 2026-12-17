---
tier: epic
title: Switch Statistics views by name, metric, or shortcut
goal:
  Replace the crowded Statistics strip with a searchable picker that keeps familiar
  jumps fast and always shows data for the selected scope.
decisions:
  openers_and_digits:
    ask:
      Which keys should open the picker, and should digits jump immediately when the
      search box is empty?
    choices:
      both_jump: Open with v or 0 and keep immediate jumps such as v4 and 04
      zero_jump: Keep 0 as the only select_view key and preserve 04
      both_search: Open with v or 0 and type digits into search, losing instant jumps
      zero_search:
        Keep 0 as the only select_view key and type digits into search, losing instant
        jumps
    default: both_jump
    why: The v mnemonic is easy to discover and retaining 0 keeps 04 inside Statistics.
    answer: both_jump
  history:
    ask:
      Which row should start highlighted, and should view history survive closing Admin
      Center?
    choices:
      last_session:
        Prefer Last when available and resume the view and recent choices on reopen
      current_session:
        Prefer the active view and resume the view and recent choices on reopen
      last_local: Prefer Last when available and reset to Overview on reopen
      current_local: Prefer the active view and reset to Overview on reopen
    default: last_session
    why:
      Enter returns to the previous view in two keystrokes including the opener, even
      after reopening.
    answer: last_session
  header:
    ask:
      Should the header include the Statistics title and a clickable position indicator?
    choices:
      pager:
        Show the title, view button and position, with arrows for adjacent views where
        space allows
      minimal:
        Show the view button and status alone, giving up position and single-click
        stepping
    default: pager
    why: Position and mouse navigation remain visible while the dashboard gains a row.
    answer: pager
  palette:
    ask:
      Should the app Command Palette also offer direct jumps to individual Statistics
      views now?
    choices:
      later: Keep Open statistics and defer individual commands to a follow-up
      include: Add a direct command for each current view to the top-level palette
    default: later
    why:
      The in-pane picker solves the navigation problem without expanding the global
      command list.
    answer: later
  strip_labels:
    ask:
      Should the registry drop the old compact and micro labels when the strip is
      removed?
    choices:
      remove:
        Delete both fields, their lookup maps and re-exports, retaining compact
        descriptions
      retain:
        Preserve the abbreviated labels and maps for existing importers without
        displaying them
    default: remove
    why: Only the retiring Statistics strip consumes these abbreviations in production.
    answer: remove
phases:
  - id: scope
    title: Prevent stale results when switching Statistics views
    size: medium
    depends_on: []
    description:
      "scope: Repair selection and paint checks on the existing pane and test
      overlapping loads."
  - id: picker
    title: Build and test the searchable Statistics picker
    size: medium
    depends_on: []
    description:
      "picker: Extend the catalog and implement ranking, rendering and ordered input in
      an isolated modal."
  - id: navigation
    title: Connect the picker, header, history, shortcuts and help
    size: medium
    depends_on:
      - scope
      - picker
    description:
      "navigation: Replace the strip in one change, connect the selection path and
      refresh affected tests and images."
  - id: acceptance
    title: Verify fast input and responsive layouts and document the controls
    size: medium
    depends_on:
      - navigation
    description:
      "acceptance: Exercise terminal input, worker races and small screens, add picker
      goldens and update reference pages."
proposed_by: bbugyi200.athena.research.72.plan
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-17 11:36:37
status: wip
---

- **PROMPT:**
  [prompts/202612/statistics_view_picker.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/statistics_view_picker.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                     | Why                                                                                                                        |
| ------------ | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/statistics_fuzzy_view_selector/statistics_fuzzy_view_selector__final.md][1] | The lead report defines the interaction, visual design, ranking rules, and reliability checks for the Statistics selector. |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/statistics_fuzzy_view_selector/statistics_fuzzy_view_selector__final.md

<!-- sase:links:end -->

# Switch Statistics views without leaving the dashboard

In Admin Center → Statistics, press `v`, type `latency` and press Enter to open Perf.
Press `v` then Enter to return. An experienced user can still press `04` for Providers.
Someone using the mouse can read the full view name, see their position, and click
either arrow to step. One row goes back to the dashboard.

```text
Statistics  ▸  [ v ] ◈ Providers ▾   ◀ 4/9 ▶                updated 10:32:55
› Compare model usage, success, and runtime.
[ t/T ] Range Last 7 days                                [ p/P ] Project …
```

This is the implementation of `^stats-fuzzy-views` from the registered
`research.72.final` report. The seven review questions fit the five-decision format by
pairing the opener with digit handling and initial highlight with history lifetime. Each
pair allows all four combinations. Examples and tests below describe the defaults. Apply
the selected alternatives consistently to code, hints, help, tests, screenshots and
documentation.

## Scope and repository checks

- Replace only the Statistics strip and its armed prefix. Keep the Admin Center tabs,
  Config prefix, Tools, Overview tile targets, bracket cycling, Footprint `/` and review
  keys. Bare `5` still opens Admin Center Projects. With defaults `0` must reach the
  picker before `4` can activate Procs. The parent binds all digits, silently swallowing
  out-of-range ones, and gives Tab priority.
- This is one epic with two independent starting points. The loading fix works with the
  existing UI. Build the picker off the navigation path, then expose the complete
  interaction at once. No flag, dual UI, generic pane framework, new dependency, CLI or
  statistics data change. Keep presentation and session policy in this repo. Use the
  existing Rust matcher exclusively (`decisions:rust-core-required`) and keep project
  labels on `project_display_snapshot` (`decisions:project-labels-never-keys`). The
  report invokes `decisions:corpus-before-mechanism` by analogy. Its actual scope is
  memory retrieval. The implementation here stays specific to Statistics.
- Adjust the report's sequence to keep each phase usable. Removing the label fields
  first would break `statistics_pane_layout._VIEW_TABS` at import time. Remove them with
  the strip. Add the factory argument with the pane constructor. `StatisticsView` is a
  Literal and shortcuts are explicit, so a future tenth spec alone cannot enable Usage
  or bind `0`.
- Paths below are relative to `src/sase/ace/tui/` for UI code, chiefly `modals/`, and
  `tests/ace/tui/` for UI tests unless rooted at the repo.

## 1. Scope-safe view changes (`scope`)

In `statistics_pane_actions_views.py`, keep `_set_view` as the only commit path.
Validate with `validated_statistics_view` including `xprompts → macros`. Invalid or
repeated targets do nothing. Preserve one existing `_footprint_record_stats_view` call
per actual switch.

1. Set the destination before testing the cached result. Reuse it only if both
   `_result_matches_selection(result)` and `_result_paints_view(result, resolved)` pass.
   The first covers range, filters, focus and view-specific grouping or lens. The second
   checks available report data. On reuse set
   `_painted_identity = _selection_identity()` before repainting without a load.
2. Otherwise refresh the heading, scope and hints together, show loading immediately in
   the tiles and body, and use the existing debounced worker path. Never mark the old
   result as the destination's painted data. Keep pending changes coalesced, generation
   checks intact and the latest active selection able to settle, including after hiding
   and returning to the tab.
3. `statistics_pane_rendering._paint_current_view` also checks only paintability. Guard
   re-entry from resize, layout callbacks and delayed workers against reviving the old
   scope. Respect `_painted_matches_current()` and the existing selection identity
   during same-preset background refresh, where moving resolved times alone must not
   blank a valid report. Keep same-scope stale error handling and Projects' progressive
   Code display.

In the loading, interactions and Projects suites, block a 7d → 30d reload, switch
Overview → Providers before completion and force a repaint. Assert no 7d body under 30d,
correct final identity and no late overwrite. Cover filter mismatch, failed refresh,
same-scope composite reuse with zero extra loads, and background revalidation without
flicker. Use controlled worker barriers.

## 2. Catalog, matching and standalone picker (`picker`)

Add `glyph` and `keywords: tuple[str, ...] = ()` to `StatisticsViewSpec` in
`src/sase/stats/registry.py`. Update all constructors, including the width fixture in
`test_statistics_scope_header.py`. Keep stable IDs, ordering, labels, descriptions, CLI
names, groupings and legends. Use these one-cell glyphs and aliases. Digits belong to
the UI.

| Key | View ID         | Glyph | Keywords                                                            |
| --- | --------------- | ----- | ------------------------------------------------------------------- |
| 1   | overview        | ◆     | home, summary, dashboard, trends                                    |
| 2   | runners         | ≡     | concurrency, occupancy, slots, idle, peaks, limits                  |
| 3   | projects        | ◫     | repos, commits, code, languages, patches, pace, loc                 |
| 4   | providers       | ◈     | models, effort, runtime, success                                    |
| 5   | activity        | ✦     | skills, memories, workspaces                                        |
| 6   | macros          | #     | xprompts, workflows, pairings, refs, swarms                         |
| 7   | plans_questions | ?     | plans, questions, epics, tales, pq                                  |
| 8   | perf            | ◔     | performance, latency, stalls, hitches, p50, p95, startup, telemetry |
| 9   | footprint       | ◎     | features, unused, cold, fading, coverage, lenses, review            |

### Model

Create Textual-free `statistics_view_picker_model.py`. Give the modal and help one
lookup for the explicit view-ID-to-digit map. Never infer a shortcut from a row number.
Return immutable ranked matches and display entries carrying stable option identity,
target ID, label runs or matched term, and current and return-row markers. Accept
catalog and history inputs so larger catalogs can be tested without changing production
IDs.

- Empty input shows `VIEW_ORDER`. For a valid distinct previous view, prepend a
  selectable `↩ Last` row and divider. Leave that view in its normal slot with a
  different option ID. Count only unique catalog views. Prefer Last when present,
  otherwise highlight the current view. Clearing restores this state. Filtering hides
  Last, the divider and the shortcut gutter.
- For each view use `sase.core.fuzzy_facade.fuzzy_match`. A single character searches
  only the label. Accept all label tiers including subsequences. From two characters on,
  also consider ID, CLI name, keywords, grouping IDs and labels, then the full
  description. Cap all non-label matches at tier 2. Prefer the best hit in the earliest
  matching field group.
- Try the whole query per view first. If it misses and has multiple words, require every
  token to match that view under the same rules. For this fallback use the weakest field
  and tier, then summed scores. Merge only actual label runs. Resolve remaining ties
  deterministically. Raw input alone determines shortcut eligibility, including spaces.
- Sort by field group (label, alias/group, description), ascending tier, descending
  score, current view last on ties, most recent visit, then catalog order. Highlight the
  best result as the query changes. A sole match still needs Enter or a click. All work
  is synchronous over the small in-memory catalog. No I/O, debounce or dashboard loads
  while browsing.

Test with the real facade in `test_statistics_view_picker_model.py`. Verify one-cell
glyphs, unique assignments, stable order, distinct Last identity, one-letter isolation,
the four tied P prefixes, `pro` from Projects preferring Providers, and `pj`, `pv`,
`pf`, `pq`, `xprompt`, `latency`, `p95`, `cold`, `language`, `proj lang`, `foot cold`
and misses. Follow the sort rule where the report's examples differ. The current matcher
also finds `pl` in Overview and Macros descriptions, so Plans & Questions must rank
first without requiring uniqueness. For equal `pro` grouping scores with no history,
Macros precedes Perf by catalog order. Use synthetic tenth and eleventh views to prove
explicit assignment of `0`, blank unassigned slots and full searchability even with
reordered rows.

### Appearance and input

Build `statistics_view_picker_modal.py` as
`StatisticsViewPickerModal(ModalScreen[StatisticsView | None])`. Keep the public lazy
exports in `modals/__init__.py`, `__init__.pyi` and `_export_table.py` consistent. Style
it in `styles.tcss` and exercise it in isolation before attaching it. Regenerate the
Footprint catalog with `just fix` when the class appears. The AST scan registers
`view:modal.statistics_view_picker` even before the pane opens it.

- Upper center, four rows of top padding where space permits, 84 cells wide capped at
  92%, auto height capped at 82%. Center the title `✦ Statistics Views ✦` in a rounded
  pink `#FF87D7` border. Place a focused `FilterInput` with “Filter views or metrics…”
  beside a matched/total count. Use a non-focusable scrollable list and a compact border
  legend reflecting available shortcuts, typing, select, move and escape.
- Align digit, glyph, full label, muted compact description and independent current-view
  `●`. Mark focus with a thick pink leading bar and 14% tint. Use Rich Text for literal
  user input. Apply `append_highlighted` to the unpadded label with bold gold `#FFD700`
  runs. For aliases and groupings show a muted source such as `· xprompts` instead of
  coloring unrelated label characters. Below 72 modal cells drop descriptions. Below 18
  terminal rows shorten the legend and preserve the input and a scrollable list with
  stable scrollbar space. No matches shows a disabled message with the query, Backspace
  and Esc guidance, no highlight and inert Enter.
- Keep printable characters including `j`, `k`, `q` and `/` available for filtering.
  Arrows, Ctrl+P/N and Tab/Shift+Tab move up/down locally with input focus retained.
  Keep Tab/Shift+Tab priority-local. Enter or a row click accepts. Esc or backdrop click
  cancels just this screen. Validate the live option and target, reject stale clicks and
  guard dismissal once. Suppress programmatic highlight echoes in the list watcher as in
  `ExistingDefinitionFinderModal`, scroll explicitly and never select on
  `OptionHighlighted`.
- Subclass `FilterInput` locally. Let `check_consume_key` yield a shortcut to the modal
  only for an exactly empty value and an empty input queue. Otherwise consult the live
  value in the input's ordered `on_key` before normal insertion. Consume an assigned
  digit immediately. Unassigned `0` keeps the picker open and empty today. Digits in
  text and pasted digits are literal. Empty-input repeat of a configured punctuation
  jump key (`''` by default) selects the previous view or cancels if absent. Never
  intercept a remapped letter as a repeat.
- Keep queued edits ahead of movement and acceptance. Reconcile from the live input
  before either, ignore delayed duplicate or stale `Input.Changed` messages and preserve
  manual movement. Test pending keys, paste, edits back to empty, repeated dismissal,
  literal brackets, zero matches and a tall catalog in
  `test_statistics_view_picker_modal.py`.

> [!decision] openers_and_digits = both_search Keep both openers. Remove numeric
> bindings, fast paths, gutter and shortcut copy throughout. All digits, including the
> second key in `04`, enter text.

> [!decision] openers_and_digits = zero_search Apply the same digits-as-text behavior
> and use `"0"` for `select_view`.

> [!decision] openers_and_digits = zero_jump Use `"0"` for `select_view` with instant
> digits. Omit the default `v` key.

All four choices retain the independent configurable `jump_to_entry` opener.

## 3. Connect the complete interaction (`navigation`)

### Commit and resume

Add `StatisticsSessionState` in `config_center_session.py`. Keep `active_view` (Overview
initially), `previous_view` and a duplicate-free most-recent-first list bounded by
catalog size. Normalize stored IDs through the registry, discard invalid or redundant
history and fall back to Overview. Use a default factory on `AdminCenterSessionState`
and pass its Statistics state through `config_center_catalog._statistics_pane_factory`
to an optional `StatisticsPane` constructor argument. Keep lazy imports intact and give
standalone panes a fresh state.

Initialize the view before compose and the first load. In `_set_view` record each real
transition once, moving the old view to previous and the new one to the front of
recency. Use the same path for picker, pager, brackets and Overview tiles. Restore only
navigation across modal lifetimes in the same ACE process. Range, filters, grouping,
review state, results and query still reset on reopen. Keep the separate on-disk Admin
Center tab history unchanged.

> [!decision] history = current_session Keep session history and the pinned return row,
> but highlight the current view initially. Enter alone keeps that view. Repeating the
> jump key returns.

> [!decision] history = last_local Keep history on the pane alone and prefer Last. Omit
> the shared field and factory wiring. A new Admin Center starts at Overview with empty
> history.

> [!decision] history = current_local Use pane-local history, reset on reopen and
> initially highlight the current row even when Last is present. Keep the explicit
> return shortcut.

### Focus, header and discoverability

- In `keymaps/bindings.py`, make the opener bindings priority actions gated in
  `check_action` on the active pane itself owning focus. Skip unbound bindings. In
  `statistics_pane_actions_views.py`, both actions await
  `self.app.push_screen(picker, on_picked)` for mount only. Prevent duplicate opens. The
  callback must check that the pane is still mounted and active, restore focus promptly
  on cancel or commit, and pass only a valid result through `_set_view`. Use synchronous
  `screen.set_focus` on the custom range input so a following `0`, `v` or apostrophe
  stays in the editor. Ensure the range opener itself cannot be overtaken by a queued
  priority key.
- Remove the armed `on_key` path, `_pending_view_select`, pending hints,
  `_view_selection_range_text`, strip click and update code, `_VIEW_TABS`, strip
  thresholds and associated styling. Leave shared `PanelTabStrip` intact. Under
  `strip_labels` remove `compact_label`, `micro_label`, `VIEW_COMPACT_LABELS`,
  `VIEW_MICRO_LABELS` and their exports from the registry and `statistics_pane_data.py`
  now. Keep `compact_description`. If retain is chosen, preserve both fields, maps,
  exports and tests only.
- Replace the title and strip in `statistics_pane_layout.py`,
  `statistics_pane_rendering.py`, `statistics_pane.py` and `styles.tcss`. One
  non-focusable line in `#statistics-heading` contains `#statistics-brand`,
  `#statistics-view-trigger`, `#statistics-view-pager` and right-aligned
  `#statistics-status`. Use a bold pink brand, reverse primary configured keycap, pink
  glyph and chevron, bold label, hover `#29293A` and a tooltip listing all effective
  openers and cycle keys. Omit an unbound keycap. Keep the button clickable with no key
  bound.
- Derive position from `VIEW_ORDER`. Give the arrows distinct hit targets, brighten on
  hover and delegate to previous/next actions with wraparound. The count and button both
  open the picker. Hide arrows below 80 pane cells and the brand below 68. Shorten
  healthy timestamps first when tight. Protect the view name and failure state.
  Left-align the existing width-aware caption directly above scope. Update at mount,
  changes and resize without reloading or disturbing focus.

> [!decision] header = minimal Omit brand and pager entirely. Keep the clickable view
> button, status, left-aligned caption and bracket cycling. Test the compact line at all
> widths.

- Set `ace.keymaps.statistics.select_view` to `"v,0"` in `src/sase/default_config.yml`
  and `keymaps/app_keymaps.py`. Keep `jump_to_entry: "apostrophe"`. Change the metadata
  label to “Switch View” and both descriptions in `src/sase/config/sase.schema.json`.
  Use `split_key_alternatives` and `key_display_name` for effective keys. Lead the
  pane's hints with `v / 0 view   [ / ] cycle`, including on Footprint. Preserve
  contextual controls. Update `statistics_help_modal.py` views and control values with
  glyphs, current marker, effective jumps, search, Last and cancellation. Avoid blank
  keycaps and dangling separators. Its control loop zips metadata and help bindings
  strictly, so keep rows aligned when hiding unbound entries.

> [!decision] palette = include Add keyless top-level commands from the registry in
> `commands/catalog.py` alongside Open statistics. Follow the indexed app-action pattern
> for deck views. Resolve the index to a valid ID and use the existing
> `_open_config_center("statistics", on_tab_activated=...)` hook in
> `actions/_base_admin.py` to apply it once through the mounted pane's selection path.
> The code already supports this callback, so no new constructor parameter is necessary.
> Test dispatch, one-shot behavior, history and invalid targets. Keep `;` out of the
> picker and Admin Center.

With `palette` set to later, retain just the existing Open statistics command.

### Integration checks

Replace armed-prefix tests in `test_statistics_view_number_select.py` with real picker
flows. Cover every opener, `04`, `v4`, `'4`, `00`, `002`, bare `5`, `0 Esc`, `0q`, first
open, `v Enter`, `0 Enter`, `''` with and without history, cycling, tile and pager
clicks, remapped, unbound and other-pane keys. Test reopen through the app's open
action, since the existing `open_statistics` helper constructs a fresh modal without
shared state. Assert browsing and cancel leave view, history, view telemetry and load
count unchanged. Normal modal telemetry and scheduled background work remain valid.

Update `_statistics_pane_ui_helpers.py`, view navigation, scope header, bindings, help,
filters and loading tests, including references to `#statistics-title`. Preserve generic
strip coverage in `test_panel_tab_strip_compact.py` with local tabs and breakpoints.
Also update `tests/test_keymaps_defaults_panels.py` and
`tests/test_keymaps_registry_loading.py` and exercise schema/override tests. Run
`just fix`, inspect generated keys and catalog entries and refresh the affected existing
Statistics PNGs per the checks below.

## 4. End-to-end checks and documentation (`acceptance`)

1. Add real burst tests with `_terminal_input_helpers.press_terminal_sequence` or
   equivalent queued driver events without idle pauses between characters. Verify `04`
   stays in Statistics, `0402` ends on Runners with Providers previous, `0p4` searches
   literal `p4`, `vp95` followed by Enter opens Perf, and `c0'` and `c0v'` stay literal
   in the range editor. Exercise rapid navigation/Enter, double Enter, click plus Enter
   and single Esc. Check all movement pairs and that Footprint letters and slash only
   filter in the picker. No leak to Admin Center or a second dismissal.
2. Hold Projects Code and Footprint card workers across open, typing, cancel and commit.
   Release them deterministically. Check focus, highlight, query, heading, identity,
   scope and data still agree after settling. Include stale callbacks after unmount and
   tab changes.
3. Exercise long labels, remapped keys, loading/error status and widths around 68/80
   pane cells, 72 modal cells and 18 terminal rows. Verify the extra dashboard row,
   aligned glyphs, independent focus/current markers, legibility without color,
   scrolling and mouse targets. Add deterministic PNG cases for Last and filtered `pro`
   with gold runs and alias tags, covering dark and narrow light layouts. Pin clock,
   zone, host and fixtures, and await meaningful states. Inspect live `sase screenshot`
   captures of the dashboard and picker as well.
4. Update `docs/reference/tui/{admin-center,global-controls,machines-and-tools}.md`
   including session lifetime, jump behavior and the stale eight-view list,
   `docs/reference/footprint.md`, and `docs/contribute/{telemetry,perf-runbook}.md`.
   Show the selected defaults, one name or metric search and the difference between
   outer digits and inner jumps. Correct the example manually in
   `docs/reference/config/ace-behavior.md`. Despite the report's generation assumption,
   `tools/render_config` lists it as handwritten. Use `just fix` to regenerate
   `docs/reference/tui/keymaps.md`, `docs/reference/config/tui.md` and
   `src/sase/footprint/catalog.jsonl`. Verify the modal ID and binding descriptions and
   keep docs within budget.

## Verification and limits

Run focused tests with each change, then `just fix` and `sase tool run check` for the
repository gate (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`). Use
the temporary epic-symbol mechanism only if a later phase's consumer is needed for
Symvision, and remove any such entry when wired. Leave no temporary bypasses.

For each visual change, use `just fix-tui-screenshots --` with the affected tests. The
report counts five Statistics test files, but the unsuffixed module has
`__test__ = False`. Target the four collecting modules plus the new picker cases. Review
every creation, removal and update group and resolve skipped or unstable nodes. Run the
same selection twice with `--check`, once under `TZ=UTC`. For example, with picker cases
in the same file family run the following from the repository root.

```sh
just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_*.py
just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_*.py
TZ=UTC just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_*.py
```

Keep `^usage-stats-view` separate, including its graph, drilldown and CLI. Reserve `0`
for its explicit ID assignment. Leave repairs to the Macro and Footprint finders and any
later Config migration for separate work. Defer direct palette jumps by default. No
memory or instruction changes.
