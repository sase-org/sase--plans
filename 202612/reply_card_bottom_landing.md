---
tier: tale
title: Land the Reply card at its bottom when navigating to it
goal:
  In a paged Main deck, arriving at the Reply card by Ctrl+J/Ctrl+K or by selecting a
  node lands at its bottom, pinned like G.
size: medium
decisions:
  block_steps:
    ask:
      Should `(` / `)` block steps on a block-paged Reply also open the target turn's
      page at its bottom?
    choices:
      keep_top: No change; a stepped-to turn page opens at its header, as it does today
      bottom:
        A stepped-to turn page opens at its bottom too; block-spread anchor steps stay
        top-aligned
    default: keep_top
    why:
      The task names card navigation; `(` / `)` is turn-by-turn reading that starts at a
      turn's header
    answer: keep_top
proposed_by: bbugyi200.athena.1ly
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-10 09:09:00
status: wip
---

# Plan: Land the Reply card at its bottom when navigating to it

## Goal

Today, arriving at the Main deck's Reply card shows it from the **top**. The user then
has to press `G` to see the latest output. The task video shows this: a block-paged
Reply opened on the header of its newest block (`page 3/3`), and the user pressed `G`
straight away.

After this change, when a **paged** Main deck arrives at the Reply card, it lands at the
bottom of that card. The view behaves as if the user had pressed `G`: the existing
bottom pin is armed, so a running agent's reply keeps tailing until the reader scrolls
away (`g`, `Ctrl+U`, `k`-style scrolls, or the mouse already release the pin). The card
id is `reply`, which is also the card titled `Output` for named procs, monitors, gates,
and workflow steps, so those tail their output the same way.

"Navigating to it" means exactly these two arrivals:

1. **Card navigation.** `Ctrl+J` / `Ctrl+K` lands on Reply in a paged Main deck. This
   includes the `_apply_ready_deck_card` fallback that re-pushes the document when the
   view's copy lags.
2. **Node navigation.** A complete Main document for a **new subject** resolves Reply as
   its active card in a paged layout. This is the sticky-Reply case: any node selection
   (`j`/`k`, the jump panel, relation jumps, the clan `l` jump), attempt toggles, and
   any other path that changes the Main subject while Reply is the panel's preferred
   card.

Both arrivals apply to all three paged Reply renderings:

- **Paged card, no blocks.** Land at the card's bottom.
- **Block-paged**, one turn per page. Land on the newest block's page (cursor unchanged)
  at its bottom.
- **Block-spread**, a lone Reply with all turns inline. Land at the real bottom
  (`bottom_scroll_target`). This replaces the `min(newest header, real bottom)` chat-log
  clamp. The block cursor still lands on the newest block, which `derive_spread_block`
  also derives at the real bottom.

## Explicit non-goals (unchanged behavior)

- **Spread Main decks**, where Context and Reply share one scrollable page, are
  unchanged. `Ctrl+J` keeps top-aligning Reply's header. A new subject keeps the
  deck-spread sticky chat-log landing (`land_document_spread_on_blocks`). The reason:
  `CardDocumentView.spread_active_card` takes the here-card from the top visible row. A
  bottom landing on a short Reply would therefore report Context, and `Ctrl+J` /
  `Ctrl+K` could never wrap away from Reply. A spread deck already fits within
  `ace.agent_decks.spread_max_screens`, so the end of Reply is in reach anyway.
- **Other cards and decks** are unchanged: Context, Summary, Files, Tools, FINAL, and
  RECORD. So are the stopped-agent Context landing (`land_main_card_top` /
  `request_main_context_landing`) and deck switches (`Ctrl+N` / `Ctrl+P`, the `p`
  picker), which keep each deck's parked position.
- **Same-subject re-delivery** (streaming, background repaints) is unchanged. A parked
  reader stays put; a pinned reader keeps following through the existing pin paths,
  including the `was_pinned` restore in `CardDocumentView.show_document` and the
  `pinned` branch of `_apply_document_transition`.
- **`(` / `)` block steps** follow the `block_steps` decision (default: unchanged).
- **No feature flag and no config key.** This finishes a requested behavior; it is not
  an unfinished feature. **No Rust core change:** scroll landing is presentation-only
  Textual state (see `decisions:rust-core-required` and the backend-boundary litmus test
  in AGENTS.md).

## Background: how landing works today (read before editing)

Read `sase memory read tui.md tui_perf.md ace.md` first. TUI code lives under
`src/sase/ace/tui/`.

- **Card cycling.** `AgentDetail.cycle_focused_deck_card`
  (`src/sase/ace/tui/widgets/_agent_detail_deck_show.py`) is the only `Ctrl+J`/`Ctrl+K`
  entry, called from `actions/agents/_panel_detail.py`. It calls `panel.cycle_card`
  (`widgets/decks/panel_navigation.py`). In paged Main that calls `_show_main_card`,
  then `CardDocumentView.show_card` (`widgets/decks/document_view.py`), which calls
  `_scroll_document_to_top()`. Afterwards, `set_deck_preferred_card` calls
  `DeckArea.set_preferred_card` (`widgets/decks/area.py`), which **re-shows** the Main
  document for the same subject.
- **New subjects.** `DeckPanelNavigationMixin.show_main_document` computes
  `is_new_subject` from `_mode_subject`; partial documents never update it. With the
  same render mode it calls `_show_main_paged`, then `show_document_paged`
  (`widgets/decks/document_blocks.py`, which resolves the active card and the block
  mode), then `CardDocumentView.show_document`. That method resets new subjects with a
  **non-immediate** `parent.scroll_to(y=0)`. Its branches:
  - Block-paged pages: `_scroll_document_to_top()`.
  - Block-spread: `land_block_spread` (`widgets/decks/main_view_blocks.py`), a fast-path
    scroll plus a `call_after_refresh` retry chain (`_apply_block_spread_landing`)
    toward `spread_landing_target`.
  - Mode changes: `_apply_main_transition` calls `_apply_document_transition`
    (`widgets/decks/document_transitions_apply.py`). This carries the **previous
    subject's** pin and otherwise schedules `_restore_paged` / `_restore_spread` /
    `_restore_document_block_transition` scrolls.
- **The bottom pin** (`widgets/prompt_panel/_section_view.py`). `pin_to_bottom()`
  records `_bottom_pin_last_y` from the current scroll and schedules
  `_reapply_bottom_pin`. That method **releases the pin** when `scroll_y` moved away
  from `last_y` (and `max_scroll_y >= last_y`), because it reads any foreign scroll as
  the reader leaving. `G` on the Agents tab is `_pin_focused_deck_to_bottom`
  (`actions/navigation/_basic.py`), which calls `panel.main_view.pin_to_bottom()`.
- **Race hazard.** In Textual 8, `scroll_to(..., immediate=False)` is deferred through
  `call_after_refresh`. Those callbacks are posted per widget: the scroll container and
  the view are different message pumps, so there is no global FIFO between them. If a
  top reset, chat-log clamp, or transition restore is queued and runs after the pin is
  armed, it releases the pin. **The landing must therefore stop those competing scrolls
  from being scheduled at all.** Arming the pin last and hoping is not enough.

## Implementation

Keep new code in small new modules where a touched file is near the `toobig` tiers
(`Justfile`: `toobig src 1000 850 700`). `panel_navigation.py` has 684 lines and
`document_view.py` has 697. Import only public names across modules (see the
`panel_navigation.py` header note and `sase memory read symvision.md` if Symvision
complains).

### 1. One landing rule (pure)

Add a pure predicate next to the card ids. For example, put
`card_lands_at_bottom(deck: DeckId, card_id: str | None) -> bool` in
`widgets/decks/model.py`, or in a new tiny module if importing `card_part` there would
create a cycle. It returns `True` only for `DeckId.MAIN` with `REPLY_CARD_ID`. Every
call site below uses this predicate, never a literal `"reply"`.

### 2. View: an explicit bottom-landing intent

In `CardDocumentView`, add a keyword-only `land_bottom: bool = False` to:

- `show_card(card_id, *, block_mode=None, land_bottom=False)`
- `show_document(document, *, preferred_card, mode=PAGED, block_mode=None, land_bottom=False)`
  (paged path only; the spread path ignores it).

When `land_bottom` is true and a card is actually shown:

- Do **not** schedule any top reset: skip the new-subject `parent.scroll_to(y=0)`,
  `_scroll_document_to_top()`, and the block-spread `land_block_spread` scroll. Still
  land the block cursor on the newest block (`land_block_cursor`) and keep the
  layout-reserve enable that block-spread needs.
- After `_apply_section_content`, arm the pin as a **fresh landing**. Add a small public
  helper such as `land_at_bottom()` in a new mixin module (for example
  `widgets/decks/bottom_landing.py`, mixed into `CardDocumentView`). It sets the pin and
  resets `_bottom_pin_last_y` to `-1`, so the first reapply jumps to
  `bottom_scroll_target` instead of reading the card swap as the reader scrolling away.
  It then schedules the reapply. It must also release any delivery hold
  (`release_spread_hold`).
- The `render_key == _last_render_key` early return must still arm the landing when
  `land_bottom` is set.

Make the block-spread chat-log landing yield to an armed pin. `land_block_spread` and
`_apply_block_spread_landing` must not scroll while `is_pinned_to_bottom` is true; clear
`_block_spread_pending` and stop the retry chain. With this guard, a retry chain queued
by an earlier show cannot drag a pinned view back to the clamp. The guard matches the
existing rule that the pin owns the scroll (`_capture_main_spread_follow` already skips
pinned views).

Keep the existing `except TypeError:` fallbacks that call the old signatures, because
test doubles rely on them.

### 3. Panel: decide the landing in one place

- **New subjects.** Give `DeckPanelDocumentBlocksMixin.show_document_paged` a keyword
  `new_subject: bool = False`. After resolving `active`, it computes
  `land_bottom = new_subject and mode is RenderMode.PAGED and not document.partial and card_lands_at_bottom(deck, active)`
  and passes that to `view.show_document`. Thread `new_subject` through
  `_show_main_paged`. `show_main_document`'s same-mode paged branch passes
  `new_subject=is_new_subject`.
- **New-subject mode transitions.** In `_apply_document_transition`, pass
  `new_subject=is_new_subject` to `show_document_paged`. For `deck is DeckId.MAIN` with
  `is_new_subject` and a paged `new_mode`, the old subject's pin must not leak, so the
  landing is `card_lands_at_bottom(deck, active)`:
  - When that is true, the view has already armed the fresh landing. Return before the
    `pinned` re-pin and before every reading-offset restore (`_restore_paged`,
    `_restore_document_block_transition`).
  - When it is false, drop the inherited pin and fall through to the existing restore.
    This matches the same-mode path, where `prepare_section_document` already releases
    an old pin on a non-Reply card.

  Leave same-subject transitions and the non-Main decks exactly as they are.

- **Card navigation.** Add a panel method `land_main_reply_bottom() -> bool`, symmetric
  with `land_main_card_top`. Put it in a new small panel mixin (for example
  `widgets/decks/panel_reply_landing.py`) mixed into `DeckPanel`. It returns `False`
  unless all of these hold: the deck is Main, the Main document is complete, Main
  renders `PAGED` (`not self.is_spread(DeckId.MAIN)`), and `card_lands_at_bottom` is
  true for `main_view.active_card_id`. When they hold, it calls
  `main_view.land_at_bottom()`. In `AgentDetail.cycle_focused_deck_card`, call it
  **after** the preferred-card update, since that update re-shows the document. This
  covers both `panel.cycle_card` and the `_apply_ready_deck_card` fallback. `Ctrl+K`
  from Reply to Context needs no change: the card swap changes the section identity,
  which releases the pin, and `show_card` tops Context.

Applying the new-subject landing does not depend on Main being the deck shown. A hidden
Main view already receives every new subject and resets to the top today, so it now
lands Reply at the bottom instead. The pin re-applies on resize when Main is shown.

### 4. `block_steps` decision

> [!decision] block_steps = keep_top No code change for `(` / `)`.
> `cycle_document_block` and `select_document_block` keep opening a turn page at its
> header. In block-spread they keep top-aligning the header.

> [!decision] block_steps = bottom In the block-paged branch of `cycle_document_block` /
> `select_document_block` (`widgets/decks/document_blocks.py`), for Main only
> (`card_lands_at_bottom`), open the stepped-to page with the same fresh bottom landing
> instead of the top reset. Leave block-spread anchor steps
> (`cycle_document_spread_block` / `scroll_to_block`) and rail clicks in block-spread
> top-aligned. Add pilot tests for `(` and `)` landing at the page bottom, and document
> it in the triage-loop paragraph.

### 5. Docs (reference only)

Read `sase memory read docs_writing.md` first. This changes the behavior of an existing
feature, so update only the reference pages:

- `docs/reference/tui/agents-main-deck.md`: in the `Ctrl+J` / `Ctrl+K` paragraph near
  line 76, say that in a paged Main deck arriving at Reply (`Output`), whether by
  `Ctrl+J` / `Ctrl+K` or by a new selection while Reply is the preferred card, lands at
  its bottom with the bottom pin on (as with `G`), so a live reply keeps tailing until
  you scroll. Spread decks still top-align the card.
- `docs/reference/tui/agent-statuses.md`:
  - The Main deck bullet (around line 293) gets the same short sentence, linked rather
    than restated if the page budget is tight.
  - The **Newest-block landing and the triage loop** paragraph (around line 419): in a
    paged deck, selecting a node lands at the bottom of its newest block, and a
    block-spread Reply lands at the real bottom. A spread deck keeps its newest-turn
    landing.
- Check the `?` help modal rows for `Ctrl+J` / `G`. Change them only if a row describes
  the landing position (see the ace.md Help Popup rule). No keymap or
  `src/sase/default_config.yml` change is needed.

The glossary notes for Agent Data Card and Agent Data Card Block stay true ("landing on
the newest block"), so no memory change is planned.

## Tests

Add a pilot module such as
`tests/ace/tui/widgets/decks/test_deck_reply_bottom_landing.py`. Reuse the `_DetailApp`
/ `_pin(app, deck=..., blocks=...)` / `_reply_card` pattern from
`test_deck_block_paged_pilot.py` and `test_deck_block_spread_pilot.py`. Settle with
`sase.ace.testing.wait_for` and the `_deck_settle` helpers. Never sleep: the test-waits
lint rejects it.

- **Predicate.** Only `(MAIN, "reply")` lands at the bottom. `context`, `summary`, and
  the other decks do not.
- **`Ctrl+J` paged, no blocks** (`deck=0`). Use a long Context and a long Reply.
  `cycle_focused_deck_card(1)` shows Reply with `is_pinned_to_bottom` true and
  `scroll_y == bottom_scroll_target` after settle. `cycle_focused_deck_card(-1)` returns
  to Context at `scroll_y == 0` with the pin released.
- **`_apply_ready_deck_card` fallback.** Force the lagging-view path and assert that
  Reply still lands at its bottom.
- **New subject, sticky Reply** (paged, no blocks). Show subject A on Reply and scroll
  it deep into a long document (the pin is released). Then show subject B with a long
  Reply. B ends pinned at its bottom. This is the regression test for the deferred
  top-reset race.
- **Partial, then complete.** A partial new-subject paint does not arm the landing; the
  complete document does.
- **Block-paged** (`blocks=0`). A new subject lands on the newest block's page at its
  bottom, with the active block equal to the newest. Under `keep_top`, `(` opens the
  older page at its top. A streaming new block while pinned follows to the new newest
  page.
- **Block-spread lone Reply** (`deck=0, blocks=1000`). A new subject lands at
  `bottom_scroll_target`, not `spread_landing_target`, and the block cursor is the
  newest. Update `test_block_spread_lands_on_newest_clamp`, which pins the old
  paged-deck clamp, to assert the bottom landing, and rename it to match.
- **New-subject transition.** Go from a spread subject to a paged subject with sticky
  Reply: the result is pinned at the bottom. Then start from a pinned Reply subject and
  move to a new paged subject whose active card is Context: Context is **not** pinned.
- **Spread deck unchanged.** The existing spread tests must stay green unmodified:
  `test_deck_spread_sticky_reply_landing`, the spread follow tests,
  `test_spread_scroll_landing.py`, and `test_main_deck_redelivery_hold.py`. So must
  `test_deck_context_landing.py` and `test_deck_card_choice_survives_repaint.py`.

**Visual goldens.** Read `sase memory read tui_screenshot.md` before touching any
golden. Main-deck PNG snapshots that capture a paged sticky Reply may legitimately move
to the bottom; the likely files are
`tests/ace/tui/visual/test_ace_png_snapshots_agents*.py`, for example
`..._deck_views_main.py` and `..._agent_sessions.py`. Run only the affected visual test
files, as the memory note describes. Update a golden only when its diff is exactly the
intended bottom landing. Do **not** run `just check-full`
(`decisions:check-full-is-explicit`).

## Verification

1. Run `sase tool run check`, as described in `sase memory read lint_and_test.md`. It
   must pass.
2. Run the targeted pilot modules above with `.venv/bin/pytest`. If goldens moved, also
   run the affected visual snapshot files.
3. Optional manual check with the `run` skill or `sase screenshot`: in a paged Main
   deck, press `Ctrl+J` to Reply, and separately select a node while Reply is sticky.
   Both land at the bottom and tail a running agent, and `g` releases the pin.
