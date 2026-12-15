---
tier: tale
size: medium
decisions:
  settled_typ:
    ask:
      Should settled expanded entries also show `typ`, beyond what the collapsed chip
      shows?
    choices:
      omit:
        Settled entries equal the chip text exactly; the Runs card still shows settled
        typ
      show:
        Settled entries add ` · typ {typical}` before the id; parity test allows that
        segment
    default: omit
    why: Exact chip parity keeps the anti-drift invariant a plain prefix check
    answer: omit
  dedupe_stageless_age:
    ask:
      Should this patch drop the repeated age on stage-less live chips (`⚒ check · 2m ·
      2m13s`)?
    choices:
      defer: Collapsed chip text stays byte-identical; file a small cosmetic task bead
      fix: Changes header_chip_text for both header states; updates pinned chip tests
    default: defer
    why: This patch promises to leave collapsed chip output unchanged
    answer: defer
  admin_runs_detail:
    ask:
      Should this patch also fix Admin Center Runs detail showing `? untriaged` for live
      runs?
    choices:
      separate: Leave it to the existing small bug bead sase-1yp
      include: Also overlay the live glance there and rebaseline its admin runs golden
    default: separate
    why: Different surface and blast radius; the bead already records the root cause
    answer: separate
  typ_on_non_running:
    ask: Should waiting, silent, starting, and stopping entries show `typ`?
    choices:
      none: These entries keep the chip wording with no typ segment
      show: Adds a typ segment with no running elapsed to compare it against
    default: none
    why: All five researchers agreed; typ without a running elapsed means nothing
    answer: none
  structural_header_nudge:
    ask:
      Should the expanded header also refresh on structural glance changes, not just the
      30 s lane?
    choices:
      out_of_scope:
        Header times stay render-time snapshots, matching the collapsed chip today
      nudge: Adds a structural-change refresh trigger; a separate perf-sensitive change
    default: out_of_scope
    why: Plan D6 and the TUI perf rules forbid a header repaint loop
    answer: out_of_scope
title: Show typical runtime in the expanded Tool runs header field via chip parity
goal:
  Expanding the Agents-tab identity header never hides tool-run facts the collapsed chip
  shows; both states render from one per-run formatter, enforced by a parity test.
proposed_by: bbugyi200.apollo.research.9b.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 19:26:21
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                    | Why                                                                                                                                                                                                                                        |
| ------------ | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| derives-from | research:202612/tool_runs_expanded_header_parity/tool_runs_expanded_header_parity__final.md | Lead research report for ^fix-sase-tool-typ-runtime. This plan adopts its recommendation to render the expanded `Tool runs:` field with the collapsed chip's formatter, plus its sibling-bug fixes, test requirements, and open questions. |

<!-- sase:links:end -->

# Typical runtime in the expanded `Tool runs:` header field (chip parity)

## Problem

The Bob task `^fix-sase-tool-typ-runtime` says the typical runtime "only seems to show
when the deck header is collapsed". The bug is not in the `sase tool` CLI:
`sase tool list` already has a TYPICAL column. It is in the Agents-tab **identity
header**. `d` (`toggle_agent_header`) swaps the collapsed ⚒ chip for the expanded
metadata fields, and the expanded `Tool runs:` field drops the typical runtime. The same
run, rendered twice:

| Header state   | Rendered text                                          |
| -------------- | ------------------------------------------------------ |
| Collapsed chip | `⚒ check · test (scoped) 21/21 · 10m36s / typ 21m00s` |
| Expanded field | `Tool runs: check 21/21 6cbe7e43 → proc cwp3j0h4pty4`  |

Two formatters produce these:

- **Collapsed:** `header_chip_for_node()` → `_live_choice()` / `_render_settled()` →
  `header_chip_text()` in `src/sase/tool/view_vocabulary.py`.
- **Expanded:** `append_tool_runs_field()` in
  `src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_metadata_sections.py` →
  `tool_runs_field_entries()` in `src/sase/ace/tui/tool_runs/header_chip.py`. This is a
  second, hand-rolled formatter: `f"{label} {progress} {_short_id(run_id)}{suffix}"`. It
  reads `typical_ms` only to choose the amber style, so a slow run turns amber with
  nothing on the line that explains why.

The split has already caused other differences in `tool_runs_field_entries()`. Each one
below was checked against the code:

1. **Waiting runs render as red `⚠ silent`.** The silence check has no
   `run_waiting_ahead()` guard. Commit `a144e9eadd` added waiting rendering to every
   other surface but missed this one. This breaks the contract in
   `docs/reference/tui/agents-deck-panels.md` ("the run is never shown as silent").
2. **The `summary.live` merge is missing.** `header_chip_for_node()` combines the glance
   overlay with `summary.live`, dropping duplicate run ids and preferring the overlay.
   The field reads only the overlay, so a run shown while collapsed can disappear when
   expanded.
3. **Settled entries drop the duration and finish time.** The chip shows
   `⚒ check ✓ 4m01s · 15:31`; the field shows `check ✓ 6c3d5107`, because
   `_settled_fragment()` renders only the glyph and verdict counts.
4. **The silent chip omits the stage.** `_live_choice()` never passes `stage=` to the
   silent branch of `header_chip_text()`, although that branch supports it.

The original plan (`plan:202609/tool_runs_tui_surfaces.md` §3.7) defined only one
settled example for the expanded field. `test_field_entries_format_per_label` pins the
strings without `typ`, and none of the 10 header PNG goldens expands the header.

## Approach (adopted from the research report)

Simply appending `typ` to the old expanded string would be the wrong patch. A bare
`typ 21m00s` with no run elapsed beside it is misleading, because the nearby session
elapsed includes earlier turns. It would also keep two formatters that can drift apart
again, and leave the sibling gaps above unfixed. Instead, **build the expanded field
from the same per-run renderer as the chip**, with this invariant:

> For every run state, an expanded `Tool runs:` entry's text is exactly the header chip
> text for that run (rendered with `extra_labels=0`, so there is no `+N`), followed by
> ` · {short_id}{handoff_suffix}`.

Target renderings:

```text
Tool runs: ⚒ check · test (scoped) 21/21 · 10m56s / typ 21m00s · 6cbe7e43 → proc cwp3j0h4pty4
```

```text
Tool runs: ⚒ check ✓ 4m01s · 15:31 · 6c3d5107
```

Settled entries show the duration and finish time, but no `typ`, which matches today's
chip (decision `settled_typ`). Waiting, silent, starting, and stopping entries keep the
chip's wording with no `typ` segment (decision `typ_on_non_running`).

Multi-label node (one entry per line, with a hanging indent):

```text
Tool runs: ⚒ check · test (scoped) 21/21 · 10m56s / typ 21m00s · 6cbe7e43
           ⚒ test ✓ 4m01s · 15:31 · 81ef0cb1
```

Where the code differs from the report, this plan follows the code:

- **The `⚒` stays.** The report states the invariant "minus the leading `⚒`/glyph
  prefix", but its own target renderings keep the `⚒`. This plan uses the chip text
  verbatim, including the `⚒◷` waiting and `⚒⚠` silent glyphs, so the parity test is
  a plain prefix/equality check with no normalization.
- **`view_vocabulary.py` probably needs no change.** Entries reuse `header_chip_text()`
  unchanged through shared per-run renderers in `header_chip.py`, so report step 1
  ("expose the live `elapsed / typ` fragment") is unnecessary. The `stage=` pass-through
  for silent runs is in `header_chip.py` (`_live_choice`), not in `view_vocabulary.py`.
  Edit `view_vocabulary.py` only if a helper really has to move. `header_chip_text()`
  output must stay byte-identical.

This is a Python-only presentation change. The `typical_ms` statistic already reaches
Python on `ToolRunGlance` and `ToolRunBrief`, computed in `sase-core`
(`typical_duration_for`). Per `decisions:rust-core-required`, that estimator stays in
Rust and is not touched: **no `sase-core` edits and no `sase-core-revision.txt` bump**.
`typ` stays a loose reference value, never an ETA, progress bar, or countdown. The
report measured that only about 19% of `check` runs land within ±25% of their `typ`.

## Implementation

### 1. `src/sase/ace/tui/tool_runs/header_chip.py`

- **`_merged_live_runs(snapshot_runs, summary, selector)`**: extract the overlay plus
  `summary.live` merge from `header_chip_for_node()`. Drop duplicate run ids, with the
  overlay winning. Use it in both `header_chip_for_node()` and
  `tool_runs_field_entries()`.
- **`_render_live(run, *, now_ts, silent_after_s, extra_labels=0) -> _HeaderRunChoice`**:
  move the per-run waiting / silent / running branches, and the amber-past-typical style
  choice, out of `_live_choice()` into this function. Check waiting before silence, as
  `_live_choice()` does today. In the silent branch, pass
  `stage=current_stage.description` to `header_chip_text()` (fixes sibling bug 4).
  `_live_choice()` then orders the runs, picks the primary, computes `extra`, and calls
  `_render_live`.
- **Rewrite `tool_runs_field_entries()`** to delegate to the shared renderers:
  - Pick the live winner per label with `_order_live(_merged_live_runs(...))`.
  - Otherwise use the first settled brief per label, from `latest_by_tool` or else
    `runs`, as today.
  - Build each entry from `_render_live(run, ..., extra_labels=0)` or
    `_render_settled(brief, extra_labels=0)`. Set
    `text = f"{choice.text} · {_short_id(run_id)}{_handoff_suffix(run, selector)}"` and
    `style = choice.style`.
  - Keep the label order: live labels first, then settled-only labels. Keep the
    remote/clan/no-selector early returns. Keep `_ToolRunsFieldEntry`'s
    `text`/`style`/`run_id`. Optional styling polish (step 2) may add body/tail fields,
    as long as `text` stays their concatenation.
- **Delete the formatters that are no longer used:** `_live_progress()`,
  `_settled_fragment()`, and `_age_word()` in `header_chip.py`. First grep to confirm
  each is unused. Do not touch `deck.py`'s unrelated `_live_progress`. If Symvision
  reports leftovers, read the `symvision.md` reference memory.
- Update the module docstring to state the chip/field invariant.

### 2. `_agent_display_header_metadata_sections.py` — `append_tool_runs_field()`

- Entries now contain internal `·` separators, so stop joining them with `·`. Put the
  first entry on the `Tool runs: ` line. Put each further entry on its own line,
  indented by `len("Tool runs: ")` spaces. A single-label node stays on one line.
- Style each entry with its `style`. Optional polish: draw the ` · {short_id}{suffix}`
  tail dim.
- Use plain indented `Text` lines only. Do **not** build a
  `ResponsiveToolRunsSection`-style grid unless screenshots show that narrow-width
  wrapping looks bad.
- Rendering stays pure over in-memory rows: no store/history queries, no new refresh
  paths, and **no 1 Hz ticker**. That follows the header module's no-repaint-loop
  contract (plan D6) and the TUI performance rules; the `⚒ Runs` card already ticks.
  Expanded times stay render-time snapshots, like the collapsed chip (decision
  `structural_header_nudge`).

### 3. Docs

Update the expanded-field sentence in `docs/reference/tui/agents-deck-panels.md` ("In
context: the header chip and `Tool runs` field", currently "lists each run with its
verdict line"). The new text should say there is one line per tool label, carrying the
same text as the chip plus the run's short id and its handoff annotation. Live entries
show elapsed `/ typ`, and waiting runs read "waiting", never silent. Read the
`docs_writing.md` reference memory before editing. No keymap or `default_config.yml`
changes.

### 4. Tests (required deliverable)

Add new unit tests to a focused new module, for example
`tests/ace/tui/test_tool_runs_header_field_parity.py`. Reuse or import the
glance/brief/node/summary builders in `tests/ace/tui/test_tool_runs_header_chip.py` (or
move them into a small shared helper).

- **Anti-drift parity test** (this is what prevents a repeat). Parametrize over every
  run state:
  - live with stage and `typ`
  - live without `typ`
  - live without stage counts
  - live amber past `typ`
  - `created` (starting)
  - `stop_requested` (stopping)
  - silent, with and without a stage
  - waiting
  - every settled bucket: pass, new_failures, known_only, undetermined and untriaged,
    killed with signal and with timeout, stopped, lost

  For a single-label node, assert that
  `entry.text == f"{chip_text} · {short_id}{suffix}"` and that the entry's style equals
  the chip's style, where `chip_text` and its style come from `header_chip_for_node()`.

- **Regressions:**
  - a live entry contains `/ typ` when `typical_ms` is set and no `typ` segment when it
    is `None`
  - amber style past typical
  - a waiting run whose last activity is more than 60 s old renders
    `waiting for … (N ahead)` in the waiting color, never `silent`
  - a run present only in `summary.live` still renders expanded
  - settled entries carry the duration and finish time
  - handoff suffixes (`→ monitor`, `→ proc`, ` · starter`) and 8-cell short ids are
    preserved
  - a silent run with a stage shows the stage in both the chip and the field
- **Multi-label layout:** through `append_agent_metadata_fields()`, two labels render as
  two lines, and the second line is indented under `Tool runs: `.
- **Update the two pinned tests** in `tests/ace/tui/test_tool_runs_header_chip.py`:
  `test_field_entries_format_per_label` (new strings) and
  `test_expanded_metadata_renders_tool_runs_field`.
- **Expanded-header PNG golden.** Add a new test function in
  `tests/ace/tui/visual/test_ace_png_snapshots_tool_runs_header.py` and leave the
  existing chip loop untouched.
  - Seed one node with a live `check` glance that has a stage description, a `k/n` stage
    count, and `typical_ms`, plus a settled `test` brief.
  - To get a stage, give the shared `tool_run_glance()` helper in
    `_ace_tool_runs_png_snapshot_shared.py` an optional `current_stage` parameter. It
    must default to `None` so no other golden changes.
  - Expand the header with `detail.toggle_header_expanded()`. Scroll the header panel so
    the `Tool runs:` field is visible, as `test_ace_png_snapshots_agents.py` does.
  - Wait for the field text (it must contain `/ typ`), then capture
    `tool_runs_header_expanded_120x40`. This single golden covers both live `typ` and
    the multi-line layout.
  - All 10 existing collapsed header goldens must stay pixel-identical, and so must the
    expanded-header goldens in other visual modules, which seed no tool runs.
  - Read the `tui.md` reference memory, and the screenshot note it points to, before
    touching snapshots. Generate the golden with `just fix-tui-screenshots` and review
    its report.

### 5. Verification

Read the `lint_and_test.md` reference memory, then run `just fix` and `just check`
(routed as that memory and `decisions:guarded-recipes` require). Do not run
`just check-full` (`decisions:check-full-is-explicit`). The header PNG test is
`visual`-marked and deselected in a plain pytest run; make sure the visual lane really
exercises the new and existing header goldens.

## Coordination with epic sase-1ih

Epic `sase-1ih` (tools:/bg top-bar split and ⚒ visibility in tribes and clans) still
shows phases `.2`, `.4`, and `.5` as IN_PROGRESS. Its epic bead records an Oct 30 Full
CI failure in `test_ace_png_snapshots_tool_runs_header.py`, the file this plan adds a
golden to.

None of its commits have touched the files this plan edits since `e28334c45a` (Oct 31,
"clear … visual-lane reds"). Before editing, run the existing header visual test on the
unchanged tree to record a baseline.

If that test fails before any change, do not repair it here: that residual belongs to
`sase-1ih`. Keep the new expanded test function independent of the failing chip loop,
and report the baseline failure in your final summary. Also rebase-check for in-flight
edits to the glance fields, the header seeding helpers, or these goldens before landing.

## Out of scope

- The `sase-core` estimator and wire types, and any `sase-core-revision.txt` bump.
- The Admin Center → Tools → Runs detail live gap (bead `sase-1yp`; see the
  `admin_runs_detail` decision).
- Any change to collapsed chip text (see the `dedupe_stageless_age` decision) and the
  collapsed narrow-pane layout.
- Header refresh triggers, tickers, and `typ` as an ETA.
- Two of the report's open questions are fixed at its recommended defaults rather than
  listed as decisions, because a plan allows at most five:
  - The typical's sample count (`n=`) stays in `sase tool list` and the catalog pane,
    never in the header. The researchers agreed on this.
  - Clipping of `typ` by the collapsed chip in narrow (120-col split) panes is out of
    scope. Pressing `d` now shows the complete line.

If `dedupe_stageless_age = defer` (the default), file the stage-less
`⚒ check · 2m · 2m13s` redundancy as a small cosmetic task bead through
`/sase_new_task`, which checks for duplicates first.

## Acceptance criteria

- With the header expanded, the reported case reads
  `Tool runs: ⚒ check · test (scoped) 21/21 · 10m56s / typ 21m00s · 6cbe7e43 → proc cwp3j0h4pty4`.
  It turns amber past typical, and the line now explains why.
- Every expanded entry equals its chip text plus ` · {short_id}{suffix}`, and the
  parametrized parity test enforces this for every run state.
- Waiting runs are never shown as silent in either header state. Runs present only in
  `summary.live` appear in both states. Settled entries show the duration and finish
  time.
- Multi-label nodes render one entry per line with a hanging indent.
- All existing collapsed header goldens are pixel-identical, and one new expanded-header
  golden is committed.
- The docs sentence is updated. `just fix` and `just check` pass.
