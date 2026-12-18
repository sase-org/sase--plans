---
tier: tale
title: Fix Statistics picker edge cases and land sase-1zv
goal:
  Make mixed searches and rapid edits reliable, resume interrupted loads, and keep
  picker controls legible before closing the epic.
size: medium
proposed_by: bbugyi200.athena.sase-1zv.land
proposed_with: codex/gpt-6.3-astra
bead: sase-1zv
status: done
---

- **PARENT:**
  [202612/statistics_view_picker.md](https://github.com/sase-org/sase--plans/blob/main/202612/statistics_view_picker.md)
- **BEAD:**
  [sase-1zv](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1zv/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1zv.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zv.land.md)
- **COMMITS:**
  - [aa98cad](https://github.com/sase-org/sase/commit/aa98cadc0ab5e6e724a4d1a9e2a8775493bb16ad)
    — fix(statistics): finish view picker search, input, loading, contrast, and docs

# Fix Statistics picker edge cases and land sase-1zv

Fix the remaining acceptance gaps and close the epic yourself. The four phases are done.
The lander audited all their notes and six commits through bfccc249e8. The 278 existing
focused tests passed, but additional checks below reproduced these failures. The 15
intervening commits outside the epic need no further integration. d611a69e16 refreshed
29 dashboard images, e684bf2608 refreshed 28 again and retained Help, and d8901c9dba
touched only the land prompt in the shared defaults file.

Keep the approved choices. Both `v` and `0` open the picker alongside the configurable
jump key. Empty input allows immediate digits. Prefer Last and retain navigation for the
ACE session. Keep the header pager, single Open statistics palette command and removed
strip labels. Preserve the Rust fuzzy facade (decisions:rust-core-required) and project
display snapshots (decisions:project-labels-never-keys). This is local Statistics UI
work. Paths below for modules are under `src/sase/ace/tui/modals/` and tests under
`tests/ace/tui/`.

## Mixed search terms

In `statistics_view_picker_model.py`, `search_statistics_views("pj code")` raises
`ValueError` in `_rank_one`. The Projects label supplies tier 3 in group 0 and the code
alias supplies tier 0 in group 1. No hit has both maxima. Keep the independent weakest
group and tier for ordering and summed score. Choose display evidence from an actual hit
in the weakest group with deterministic ties. Preserve merged real label runs and show
the alias source alongside them when applicable. Keep whole-query priority and the
non-label tier cap.

Add real-facade regressions in `test_statistics_view_picker_model.py` for both token
orders, including `pj code`, `pf latency`, `pv models`, unmatched tokens, the `pl` label
preference and the Macros then Perf tie for `pro`. Verify in the mounted picker that
incremental typing and Enter work for a mixed query.

## Edits and shortcuts in one burst

In `test_statistics_view_number_select.py` use `press_terminal_sequence` with
`"vp\x7f4"` from Overview. This leaves a picker containing `p`. Backspace must clear the
query and 4 must select Providers. The same failure occurs with 0 as opener. In
`statistics_view_picker_modal.py` handle Backspace in the focused input's ordered key
path using the input's deletion action once, before later characters can insert or
select. Stop handled events. Keep the empty-queue check for priority routing. Once a key
reaches the input, use its live value after earlier edits, even if later events are
queued. Avoid rechecking queue size through the priority action at that point. Apply the
same rule to repeat punctuation.

Exercise Backspace followed by digit and by repeat with history, literal digits after
text or paste, and unassigned zero. Keep `0402` working. Send navigation and Enter
together, including Tab and Shift+Tab, and test double Enter, click plus Enter, single
Esc, literal brackets and Footprint review letters and slash. Assert one dismissal, no
parent action or tab change and at most one transition per choice. Use the real driver
or queued events without inter-key pauses.

## Resume an interrupted load

In `statistics_pane.py`, hiding the pane cancels the pending debounce. `_ensure_loaded`
only handles first load. With a settled Overview, warm the Projects **Admin Center tab**
and return, call `pane._set_view("perf")`, then immediately switch to that cached tab
and back with `modal._switch_to`. The body still says Loading statistics, status shows
the old timestamp and only Overview was requested. Reproduce deterministically in
`test_statistics_pane_loading.py` by controlling debounce and workers with the refresh
timer disabled.

On reactivation arrange exactly one load of the latest unsatisfied selection. Handle a
stale worker finishing while hidden too. A stale success in `statistics_pane_workers.py`
can leave `_loading` true and scheduling suppressed. Distinguish real pending or
matching in-flight work from that stale flag. Keep hidden tabs idle, preserve lazy first
load and avoid duplicate work on visibility plus focus. Check identity, heading, range
and actual body after settlement without a periodic tick. Also use a worker barrier
**before** switching Overview to Providers during a 7d to 30d reload, then release and
check no stale repaint. The current test switches before the load starts. Retain
composite reuse, same-preset refresh without flicker, same-scope failure and progressive
Projects Code behavior.

## Visible selection and controls

Inspect the two picker PNGs under `tests/ace/tui/visual/snapshots/png/`. The light `pro`
image has near-black text on a dark focused row, both images lack a distinct leading
focus bar and even the wide legend clips “cancel”. In the real ACE styles at 70×17, the
container spans y=1 through 13 and the legend begins at y=13. At 90×24 the legend begins
entirely below the container. The isolated modal host does not exercise these styles.

Update the modal and `src/sase/ace/tui/styles.tcss`. Draw a visible thick pink leading
mark on the selected row, reserve equal space on other rows and tint the theme surface
at 14%. Preserve the independent current dot and readable label, gold runs and alias
text on both themes. Remove the shortcut gutter and jump hint while filtering. Fit the
legend to actual available width and height, accounting for padding, margins and borders
within the cap. Keep input, scrollable rows and guidance visible around 17–19 rows and
at 90×24. Use ACE-backed region and visibility assertions across the 72-cell modal
breakpoint and these heights. Check scrolling, mouse acceptance, and that resizing
preserves the query and selection.

Correct the new `docs/reference/footprint.md` example. Typing `cold` and Enter selects
Footprint and leaves the lens as it was (Map initially). Explain how to cycle to Cold
with `g`. The older handwritten binding errors are tracked in sase-202. Leave those
independent edits to that task.

## Verify and finish the landing

1. Before editing, read the project memories for ACE, TUI performance and screenshots,
   docs, lint and testing, beads and artifacts. Run the focused Statistics tests and
   `just fix`. Inspect live picker captures and refresh affected visual tests with
   `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_statistics_view_picker.py`.
   Include affected dashboard modules if their output changes. Inspect the report and
   image changes. Recheck the same selection with `--check` before `--` once normally
   and once with `TZ=UTC`, resolving skips or instability. Run `sase tool run check` for
   `just check` (decisions:guarded-recipes, decisions:check-full-is-explicit). Do not
   run the full verification recipe.
2. Finish the landing in this coding turn before host completion
   (decisions:handoffs-end-through-host-completion). No separate land agent will resume
   it. Recheck `sase bead read sase-1zv -r "Verify phases and parent before close"`, any
   new notes and relevant changes since bfccc249e8. All four children were done with no
   PROPOSED FOLLOW-UP or NO COMMIT entries. The lander recorded the only independent
   finding as small bug sase-202. There was no parent or symbol exemption. Run
   `sase bead epic-symbols sase-1zv`. Resolve every listed exemption under the Symvision
   policy or re-key only for a still-open later bead that needs it. Then run the
   following after verifying the statements, adding any new findings and actual check
   results to the note.

   ```sh
   sase bead close sase-1zv --note "Verified all four phases, reviewer choices, mixed searches, ordered input, resumed loads, visible selection, corrected Footprint example and targeted screenshots. Reviewed master drift including the earlier Statistics goldens and landing prompt. No child proposals or missing commits. Independent pre-existing control docs tracked in sase-202. Focused tests and just check passed." &&
     just symvision
   ```

   Require normal close success before running Symvision. Resolve blockers and retry.
   Never force a close to get past a refusal or advance a successful nested landing. Use
   the sase_repo skill to open `plans` and read the linked plan through
   `sase artifact read plan:202612/statistics_view_picker.md "Confirm the epic plan for closeout"`.
   Set only its frontmatter `status: done` at `202612/statistics_view_picker.md` in that
   checkout and verify the change. Confirm the absence of a parent with
   `sase bead read sase-1zv -r "Need the parent link"`. Finish through the sase_final
   skill with the code and plan edits together. No SHA, push or CI result from this work
   is a prerequisite for closeout.
