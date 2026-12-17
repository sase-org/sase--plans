---
tier: tale
title: Verify the monitor heading in a paged session Reply
goal:
  Restore the Full CI monitor snapshot with the complete MONITOR TURN heading visible
  and the intended Reply scroll behavior intact.
size: medium
proposed_by: bbugyi200.athena.sase-1zk.9
proposed_with: codex/gpt-6.3-astra
bead: sase-1zk.9
status: done
---

- **PARENT:**
  [202612/master_gate_green_codex_cliff_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)
- **BEAD:**
  [sase-1zk.9](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1zk/sase-1zk.9.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1zk.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.9.md)
- **COMMITS:**
  - [3899e5b](https://github.com/sase-org/sase/commit/3899e5b3f1d4b56d6982e8e9f4e451934030d34a)
    — test(tui): reveal monitor turn heading in visual snapshot

# Verify the monitor heading in a paged session Reply

Phase `sase-1zk.9` covers the single Full CI failure in `sase-1yf`. The phase has no
unfinished-work notes. At `e56a25d632` the test still selects Reply and immediately
expects `MONITOR TURN`. The stored 120×40 image shows the top of block 2 (`--mon`), with
the amber divider above Result, Next and Evidence. Keep that coverage and preserve how
people read live replies.

## Establish the first failing revision before edits

Use this exact node throughout, with the checkout's visual environment and updates
disabled during diagnosis.

```sh
node=tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel_monitor.py::test_agent_session_conversation_monitor_phase_png_snapshot
.venv/bin/python -m pytest -n0 -m visual -q --tb=long "$node"
```

1. Save the starting branch and SHA, check for landed fixes, and reproduce on a clean
   tip. The task records failures at `c341e1a305` and `370040eb26`. If already fixed,
   identify the fixing commit and verify it without redoing it.
2. **Run `git bisect` on the unmodified visual node** before editing source, tests or
   PNGs. Start with the confirmed bad tip and test `42a36f5e81` as a candidate good
   ancestor. Go earlier if needed. At each checkout run the command above. Mark bad for
   the missing visible heading, good when the heading passes, recording any later pixel
   drift separately. Resolve setup failures or skip untestable revisions. Never count
   unrelated errors as bad. Recheck the first bad commit and its parent, save the bisect
   log and both results, then `git bisect reset` and verify the original tip is
   restored.
3. Inspect that commit's intent. The lead is `c14bbd51a8`, which deliberately pinned
   paged Main Reply to the bottom on Ctrl+J while keeping block steps top-aligned. See
   `docs/reference/tui/agents-main-deck.md` and
   `tests/ace/tui/widgets/decks/test_deck_reply_bottom_landing.py`. Confirm with the
   active block ID, scroll position, bottom pin and visible SVG at arrival and after
   scrolling home. The list's `MONITORED` status alone can satisfy `MONITOR`.

## Keep the heading visible in the capture

If the bisect confirms intentional bottom landing, change only the affected test. Use
the existing Reply navigation and wait for the selected view to settle. Verify the
active Reply block matches
`card_block_id(concrete_agent_session_turn_rows(container)[-1].identity)` and that this
last turn is the monitor. Check the initial bottom landing using the view's
`is_bottom_pin_settled` predicate. Press `g` through `AcePage` to release the pin and
scroll the same block to the top. Wait for `main_deck_scroll(page).scroll_y == 0` and
visual idle. Keep the exact `MONITOR TURN` SVG assertion, monitor count, other existing
assertions and PNG comparison. Explain the explicit scroll in a short comment. Avoid
sleeps, shared helper changes and changes to the fixture dimensions.

If the wrong block lands or its divider really is missing, fix the demonstrated TUI
regression at its source and add a focused failing-then-passing widget test. Trace
session Reply through `_agent_display_agent_session_render.py`,
`build_session_reply_blocks`, `build_monitor_phase`, `get_phase_label` and
`render_phase_divider`, then the paged projection. The standalone
`build_monitor_section` fold heading follows a separate path. Preserve the documented
landing behavior and never approve a regression in a PNG.

## Verify and hand evidence to the epic lander

- Rerun the node and run
  `.venv/bin/python -m pytest -q tests/ace/tui/widgets/decks/test_deck_reply_bottom_landing.py tests/ace/tui/widgets/test_agent_display_phase_labels.py`.
  Inspect any pixel difference against the stored image. Retain the existing PNG if it
  matches. Only if independent evidence establishes intentional visual change may the
  coder update `agents_session_conversation_monitor_120x40.png` via
  `just fix-tui-screenshots -- "$node"`. Exclude every `sase-1ye` golden owned by
  `sase-1jz.4`.
- Route screenshot maintenance through `/sase_monitor` with `-p verify` and the expanded
  node ID. Run `just fix-tui-screenshots --check -- "$node"` twice on the final tree,
  once with `TZ=UTC`. Have the follow-up inspect each retained report under
  `.pytest_cache/sase-visual/`, any changed PNG and the diff. Check partial/skipped
  reasons and require exact matches with the target captured and stable both times.
  Follow `decisions:handoffs-end-through-host-completion`.
- Run `sase tool run check` per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`. Stay in this checkout with no core, global install
  or memory changes per the epic, `decisions:rust-core-required` and
  `decisions:global-install-is-human-only`.
- Record commands, counts, SHAs, bisect result and screenshot evidence on `sase-1zk.9`.
  For unrelated failures reproduced identically on the clean base, append
  `PROPOSED FOLLOW-UP:` notes citing existing tasks and proceed. Run
  `sase bead epic-symbols sase-1zk.9`, resolve any entries, then close only this phase
  with `sase bead close sase-1zk.9 --note "<verification>"`. Leave task closure and
  scheduled Full CI confirmation to the epic lander under
  `decisions:ci-two-speed-split`.
