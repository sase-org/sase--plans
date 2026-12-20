---
tier: tale
title: Stop Main deck flicker on a running, already-shown agent
goal:
  Background refreshes of the selected agent never blank the Main deck or lose the
  reader's scroll position.
size: medium
proposed_by: bbugyi200.athena.1p0--review
proposed_with: codex/gpt-6.3-astra
bead: sase-21q
create_time: 2026-12-20 08:21:22
status: wip
---

- **BEAD:**
  [sase-21q](https://github.com/sase-org/sase--beads/blob/main/pages/sase-21q/README.md)

# Plan: Stop Main deck flicker on a running, already-shown agent

## Symptom

The user's 6-second screen recording shows the Agents tab with a running session
container selected (two turns, `--plan` done and `--review` running). Its Main deck
panel is on the `PAGE BLOCKS` view with the Reply card active. About every 1.5 s the
card body goes completely blank for 0.3–0.8 s. The block rail row
(`0 --plan ✓ — 1 --review ▶ page 1/2`) disappears too, while the deck title chrome
(`MAIN PAGE BLOCKS | Context | Reply 2/2`) stays. The content then redraws from the top.
A `^D` half-page scroll the user made is undone on the next blink. No keys are pressed
other than that `^D`, so this is background refresh churn on a static selection, not j/k
navigation.

This breaks the documented contract in `docs/reference/tui/agents-main-deck.md`: "For
the same selected agent, background updates preserve the active Main card and a reader's
position within it."

## Root cause

This is a regression from sase-21n.1 (commit `981597b3f1`, "zero-I/O first paint with
Fast/Slow enrichment isolation"), which added the projected-record kickoff.

1. **A roster refresh can replace a hydrated selection with a compact copy.**
   `actions/agents/_loading_graph.py` can detach cached rows via `copy_agent_graph()` or
   `copy_agent_rows_delta_isolated()` in `src/sase/ace/tui/models/_agent_graph.py`. The
   former rebuilds from compact field values. The latter calls
   `prepare_projected_agent_copy()` (`models/_projected_record_detail.py`), which
   restores compact values and strips hydration markers. When the installed selection is
   a fresh `record_shape == "list"` row with an `index_record_dir` and no attempted
   marker, `projected_agent_waiting_for_hydration()` returns true again. Unaffected rows
   can be reused. The runner-capacity copies in `_loading_filter.py` only supply field
   updates to live rows.
2. `AgentDetailRenderMixin._apply_agent_detail_update()`
   (`src/sase/ace/tui/actions/agents/_display_detail_render.py`) calls
   `_defer_projected_record_detail()`. That spawns `_hydrate_projected_record_detail()`
   off the pump.
3. When hydration lands, `_kick_fast_lane_for_projected_row()` calls
   `AgentDetail.update_display_immediate(agent)`
   (`src/sase/ace/tui/widgets/_agent_detail_display.py`). That does two harmful things:
   - It bumps `_agent_detail_generation`. Results carrying the prior generation fail
     `_is_agent_detail_render_current()` for painting, even if enrichment still caches
     the result.
   - It calls `AgentPromptPanel.update_header_only()`
     (`src/sase/ace/tui/widgets/prompt_panel/__init__.py`), which sets
     `_main_document_partial = True` for that paint. When the content digest changes,
     the prompt panel's Main sink sends `AgentDetailDeckSourceMixin._on_main_document()`
     (`src/sase/ace/tui/widgets/_agent_detail_deck_source.py`) a **partial, header-only
     `MainDeckDocument` for the same subject** that is already fully shown.
4. `_deliver_main_document()` stores that document and pushes it to every visible Main
   panel. `DeckPanel.show_main_document()` (`widgets/decks/panel_navigation.py`) then
   calls `CardDocumentView.show_document()` (`widgets/decks/document_view_show.py`):
   - Block projection is disabled for partial documents.
   - `resolve_active_card(..., partial=True)` (`widgets/decks/model.py`) returns `None`
     because the preferred `reply` card is not in the header-only card set.
   - So the view paints `Text("")`. That is the blank. The block rail hides and the
     scroll offset clamps to 0. The badge and tabs stay visible because `_chrome_view()`
     and `_held_title_tabs()` in `widgets/decks/panel_chrome.py` explicitly reuse the
     previous title during partial paints.
5. `_hydrate_projected_record_detail()` schedules the full render via
   `schedule_owned_inbox_detail_update()` after the kickoff. The default delay is 150
   ms, subject to coalescing and the navigation gate. A changed Fast-Lane result can
   also repaint sooner. Once layout has clamped the scroll, the full render cannot
   recover it.

A headless Textual pilot reproduced this on both pages of a two-turn session with
synthetic long replies and a stubbed record load. After a compact copy went through
`_defer_projected_record_detail()`, the active card changed from `reply` to `None`, the
rail hid and `scroll_y` fell from 19 to 0. The full render left it at 0. Simulating the
immediate-paint skip kept the rail and row 19 through identical and longer full Replies,
and the spy on the enrichment entry point still recorded a call.

Other callers can reach the same header-only repaint for an unchanged subject through
`_apply_agent_detail_immediate()`:

- `_refresh_agents_display_debounced()`, which runs after hydration when the painted row
  facts change.
- `_refresh_skip_path_detail_if_diagnostic_changed()` via
  `_refresh_agent_focus_detail()`.

The fix must cover every caller, not only the projected kickoff.

The header-only partial paint is designed as a **new-selection** first paint: it shows
the new agent's cheap header at once on j/k, before the debounced full render. It must
never replace a complete document already shown for the **same** subject.

## Changes

This is presentation-only Textual state, so it stays in this repo under
`decisions:rust-core-required`. No `sase-core` change is needed.

### 1. One subject helper for agent documents

Today `AgentDetail.metadata_identity` (`src/sase/ace/tui/widgets/agent_detail.py`)
builds the subject inline as `("agent", agent.identity, attempt_number)`.

- Move that tuple into one small helper, for example
  `agent_document_subject(agent, attempt_number)` next to the deck source mixin.
- Have `metadata_identity` use the helper.
- This lets the guards below compute the subject an incoming agent _would_ have without
  mutating detail state, and without the tuple shape drifting between two places.

### 2. Make `update_display_immediate` a no-op paint for an already-complete subject

In `AgentDetail.update_display_immediate()` (`widgets/_agent_detail_display.py`), keep
the existing `_clear_archive_placeholder()` call first. Then add this guard.

**When all of the following hold:**

- the **pre-update** `self.metadata_identity` equals
  `agent_document_subject(agent, attempt_number)`, which also excludes tribe and empty
  selections;
- the stored `_main_deck_document` is not partial;
- its subject equals that same identity.

Check both identities before assigning `_current_agent`. For example,
`show_archive_placeholder()` in `widgets/_agent_detail_state.py` clears the current
agent and attempt but retains the Main document behind the placeholder. Returning to
that agent must still publish the identity change and refresh the header.

**Then:**

- Refresh the `_current_agent` reference to the incoming (freshly hydrated) object. The
  identity is the same, so every `_is_agent_detail_render_current` check still holds.
- Keep `_current_attempt_number` as is.
- Do **not** bump `_agent_detail_generation`.
- Do **not** call `prompt_panel.update_header_only()`.
- Return early. `_publish_metadata_identity_change` and `_sync_header_visibility` have
  nothing to do, because the identity did not change.

Both paths to `update_display_immediate` already arrange a debounced full update.

- `_apply_agent_detail_immediate()` returns `False`, so its callers schedule.
- `_hydrate_projected_record_detail()` calls `schedule_owned_inbox_detail_update()`
  after `_kick_fast_lane_for_projected_row()` returns.

So skipping the header-only paint only removes the downgrade. Fresh header facts (for
example a status change) still arrive through the next complete render. Update the
generation comment in `AgentDetail.__init__` to describe the skipped case.

Add a short trace attribute or a separate `tui_trace` span for the skipped case, for
example `widget.agent_detail.update_display_immediate` with `skipped="same_subject"`. A
`SASE_TUI_TRACE=1` capture can then prove the churn is gone.

### 3. Enforce the invariant at the deck boundary

In `AgentDetailDeckSourceMixin._deliver_main_document()`
(`widgets/_agent_detail_deck_source.py`), return immediately when all of these hold:

- the incoming `document.partial` is true;
- the stored `_main_deck_document` is complete (`not partial`);
- the stored subject is non-`None` and equal to the incoming subject.

In that case, do not store the document, do not push it to panels, do not run the
Context landing, and do not refresh availability. Document the invariant in the
docstring: partial (header-only) documents are new-subject first paints and never
downgrade a complete document already shown for the same subject.

This is defense in depth. It keeps any current or future same-subject partial source
(including a direct `update_header_only()` call) from blanking the deck, and it keeps
the stored document, the `main N` subtitle counts, and the panels coherent.

Leave these unchanged:

- partial after partial for the same subject (no complete document exists yet);
- partial for a different subject (the j/k first paint);
- complete after anything.

### 4. Projected-row kickoff

Change `_kick_fast_lane_for_projected_row()` only as far as needed so that it still:

- sets the render context with the detail's _current_ generation (now unchanged in the
  same-subject case);
- calls `_start_agent_detail_header_enrichment_from_context(agent)` with the hydrated
  agent, so Fast-Lane enrichment still starts early.

The current code already does both after `update_display_immediate()` returns. Keep the
existing Archive ownership and pinned-attempt checks. Update its docstring to explain
that when the complete document is already shown, only enrichment is kicked.

## Tests

Follow the existing patterns. Keep new test modules well under the `toobig` limits.

1. **Deck source sink**, in `tests/ace/tui/widgets/test_agent_detail_deck_source.py`.
   Its `_StubDetail` / `_StubArea` harness already exists.
   - A same-subject partial after a complete document is dropped: the stored document is
     unchanged, there is no availability refresh, and a stub area that records
     `show_main_document` calls sees no push.
   - A partial for a new subject is still stored and pushed.
   - Partial after partial for the same subject is still stored.
   - Complete after complete for the same subject is still stored. Use two complete
     deliveries with the same card IDs and differing content in
     `test_sink_skips_availability_refresh_when_cards_unchanged` so it still exercises
     the card-ID comparison after the new early return.
2. **Immediate path**, near the two-phase tests in
   `tests/ace/tui/test_agent_detail_two_phase.py`, or in a new focused module.
   - Use a real `AgentDetail` with the current agent and attempt set and a complete
     document stored under `detail.metadata_identity`. `update_display_immediate()` on a
     fresh `Agent` object with the same identity leaves `_agent_detail_generation`
     unchanged, never calls `update_header_only`, and makes `_current_agent` the new
     object.
   - With a partial stored document, a different agent or attempt, a tribe current, or a
     return from an Archive placeholder retaining the old document, the generation
     increments and `update_header_only` runs. Check identity publication on the
     placeholder return.
   - Keep `test_generation_token_increments_per_phase` passing. It uses
     `_FakeAgentDetail`, so also verify on the real widget that a skipped refresh keeps
     the previous render context current until a full update advances it.
3. **Projected kickoff.** `_kick_fast_lane_for_projected_row()` on a detail already
   showing the complete same-subject document still sets the render context with the
   unchanged generation and calls `_start_agent_detail_header_enrichment_from_context`
   with the hydrated row. Verify that no partial document is emitted.
4. **Pilot regression for the visible bug.** Use `MainDetailApp`, `pin_settings(app)`,
   `make_document` and `make_reply_card(2, lines_per_block=100)` from
   `tests/ace/tui/widgets/decks/_deck_view_main_support.py`. The `_long_document`
   fixture in `test_deck_reply_bottom_landing.py` has no blocks.
   - Set `detail.set_deck_preferred_card(0, "reply", DeckId.MAIN)` so the production
     sink resolves Reply.
   - Drive a complete multi-block Reply document through the **deck source delivery
     path** (`_deliver_main_document` or the sink), not straight into the panel, in
     block-paged mode.
   - Wait for the initial bottom landing. Exercise page 1/2 as in the recording by
     calling `panel.cycle_block(-1)` and waiting for `b0`. Release any remaining bottom
     pin and scroll the parent `VerticalScroll` to a nonzero mid offset.
   - Deliver a same-subject header-only partial, then the complete document again: once
     with the same digest, and once with a grown live Reply. Build the partial with only
     a Context card and a distinct digest. Keep the block IDs stable and change the full
     digest for growth.
   - Let layout settle after the partial **before** delivering the full document. Check
     after each delivery that
     - the Main view never rendered empty;
     - the active card stays `reply`;
     - the same block stays active and `BlockRail.has_class("-shown")` remains true;
     - `scroll_y` is unchanged and the reader stays unpinned.
   - Verify the longer Reply actually reaches the view so dropping all subsequent
     deliveries cannot pass the test.
   - Also assert that a partial for a **different** subject still takes the existing
     first-paint path, so the new-selection behavior is unchanged.

## Verification

- `just fmt`, then `sase tool run check` per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`.
- No PNG goldens should change, because steady-state rendering is unchanged. Do not run
  `just check-full`.
- Manual check, if a TUI session is available:
  1. Run `sase tui`.
  2. Select a running agent or session container with Main on `PAGE BLOCKS` and Reply
     active.
  3. Scroll part way and watch through several refresh cycles (at least 30 s).
  4. Expect no blank frames, the block rail always present, and the scroll position
     held.
  5. Optionally, with `SASE_TUI_TRACE=1`, expect same-subject
     `widget.prompt_panel.update_header_only` spans to stop appearing on refresh ticks.

## Out of scope

- Re-hydrating a replaced projected row costs an off-pump record load per refresh. That
  is pre-existing and deliberate: bounded detail retention strips clone hydration state.
  This plan removes its visible and generation-churn effects but does not change
  retention.
- The new-selection partial first paint is unchanged. When Reply is preferred and the
  partial has only Context, a paged body can remain empty until the full paint.
