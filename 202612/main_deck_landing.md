---
tier: tale
title: Finish ACE Main deck review delivery and land sase-21n
size: medium
goal:
  Keep stopped reviews visible in the existing Main panes from first paint through
  settlement, restore the startup and lint gates, and close sase-21n.
proposed_by: bbugyi200.athena.sase-21n.land
proposed_with: codex/gpt-6.3-astra
bead: sase-21n
status: done
---

- **PARENT:**
  [202612/main_deck_fast_plans_and_decisions.md](https://github.com/sase-org/sase--plans/blob/main/202612/main_deck_fast_plans_and_decisions.md)
- **BEAD:**
  [sase-21n](https://github.com/sase-org/sase--beads/blob/main/pages/sase-21n/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-21n.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21n.land.md)
- **COMMITS:**
  - [c44875f](https://github.com/sase-org/sase--plans/commit/c44875f90b1ac690c5338e591abe6b0388f04c9d)
    — docs(plans): mark main deck plans done for sase-21n landing

# Finish ACE Main deck review delivery and land sase-21n

One coder owns the remaining work and closes the original epic in this turn. The three
phases landed as `981597b3f1`, `b4fe4a28b5`, and `4974a9c14f`. Keep the four approved
choices of `plan:202612/main_deck_fast_plans_and_decisions.md`. Ordinary selection is
non-sticky, only unsettled non-question and non-plan session gates get the callout,
secondary lanes and AGENT PROMPT stay expanded, and Batch 2 indexing is tracked
separately. The lander handled the proposed follow-ups. Cite `sase-ls` for the file
index, `sase-21o` for the three other stores, `sase-20b` for stale external Symvision
clones, and `4d2ad9de2a` for the already fixed Jinja precedence test in the close note.

Keep this change in the ACE presentation layer under `decisions:rust-core-required`.
Review `ace.md`, `tui.md`, `tui_perf.md`, `symvision.md`, `docs_writing.md`,
`tui_screenshot.md`, `lint_and_test.md` and `sase_beads.md` through the memory skill.
Paths below start under `src/sase/ace/tui/` unless qualified.

## Make temporary selection independent of the sticky jump

In `widgets/_agent_detail_context_landing.py` the transient request calls the sticky
request with `sticky=False`. The focusing and deck-changing code still runs. In a
mounted `_NavigationDetailApp`, selecting a stopped gate with
`_navigate_agents_panel(1)` moved focus from Files to Main in a Main/Files split. In a
Files/Tools split it replaced Files with Main.

- Separate the two paths. Let only `,J` focus or open Main and persist Context. On a new
  eligible Inbox selection with no pinned attempt, arm only the already visible Main
  panes. With none visible leave the layout alone. Preserve focus, saved preferences and
  the state file. Do not rearm from periodic refresh or replace a pending sticky jump to
  the same subject.
- Honor the temporary preference **during** partial and first full delivery, including
  the peek-hit case. Currently `effective_main_preferred_card` waits for both lanes, and
  the settlement test explicitly expects Reply while questions are missing. Keep the
  effective card separate from the final top-of-card scroll. Preserve it in the sink,
  `show_deck` and post-layout mode selection. Track completion for each target pane.
  Treat a missing cache before real worker submission as pending. Distinguish the
  headless complete-document case. Finish the top reset on a matching document with
  plan-bead and questions ready, even if the digest repeats.
- Release protection on deliberate card, block and detail scroll moves, switching the
  target away from Main, attempt pin, subject change and empty/tribe/record views. Check
  the immediate display path too. Returning to a normal row must restore saved Reply.
  Preserve explicit block stepping from Context and the existing blockless
  landing/follow fix.
- Complete `docs/reference/tui/agents-main-deck.md` with the missing PENDING GATE
  location, settlement and exclusions (question, plan, epic_plan and direct gate rows).
  Keep the existing sticky jump description.

## Deliver the current row and preserve cached review data

- In `actions/agents/_display_detail_render.py` the projected-row kick calls
  `update_display_immediate` and then relies on a render context set only by the full
  render. A mounted first hydration submitted zero requests. The next used generation 2
  with detail generation 3 and failed `is_current`. Bind the current identity,
  generation, mode, pin and callback before submitting through the existing fast worker.
  Respect the current attempt and Inbox ownership. Use the same small path for a cold
  stopped review on ordinary selection, which currently starts resolving only after the
  150 ms full-render timer and navigation deferral. Start only stale fast lanes
  off-thread. No slow/file work on keystrokes. Recheck selection, generation and
  NavigationGate on the coalesced repaint callback. During a burst keep heavy repaint
  debounced. After hydration or an idle fast result avoid an additional debounce.
- In `models/agent_session_preview_cache.py`, the newest nonempty member preview can end
  warming before the container is resolved. With a phase root, distinct child plan and
  gate, warming returned a tale and a child peek hit but a container miss. Use the
  shared selector and resolve the composite container when needed, preserving preview
  fallback order. Ensure the key covers parent BEAD inputs including the parent plan
  reference and the selected child's plan. Verify question-first and feedback revisions,
  a distinct authored plan plus parent BEAD, and a same-path decision sibling update
  reaching the rendered sheet and tokens.
- In `widgets/prompt_panel/_agent_display_header_summary_cache.py`, a cached pending
  question changed to answered is stale until an unrelated slow-tools merge overwrites
  `questions_key`. Only advance a lane's key and time from its own resolution. Prevent
  obsolete worker results from being credited to newer semantic inputs. Keep the 30 s
  review TTL, the transient peek, and the workspaces guard. Test the interleaving with
  the existing independent slots and verify that a slow merge cannot swallow the fast
  answer refresh.

## Restore the measured startup and symbol checks

`tools/tui_import_closure --diff f73ccb2003` measured 11,883,771 to 11,903,615
normalized bytes with the same 2,765 first-party modules. Monitor relaunch
(`4d2ad9de2a`) and task dispatch (`33968893bb`) contributed alongside the epic. Phase 3
raised the baseline but left two assertions at 11,896,376 and the real import exceeds
even 11,899,240. Restore the original 11,892,280 baseline and 4,096 allowance. Defer
enough nonessential work to pass the strict original cap. A candidate is the 9,386-byte
header worker imported eagerly by `_agent_display_async_agent.py`. Keep cancellation of
an absent service cheap and ensure deferred imports never cause synchronous disk access
on a keypress. Measure the resulting closure and run the whole
`tests/ace/tui/test_app_import_budget.py`.

`just symvision` also reports three public names from this epic. Use
`select_session_plan_target` from preview warming if appropriate, or make it private.
Privatize `clear_agent_plan_enrichment_peek_cache` and the local predicate
`agent_prefers_transient_context_landing` where only local and test users exist. Update
exports, imports and the dynamic cache reset in `tests/_conftest_runtime.py`. No test
pragmas. Use `sase repo open sase-bob -r "Verify live Symvision URI consumers"` before
validation. The separate `macro/task_dispatch.py` symbol diagnostics at the audited
revision were reported to `dev-z.1.1`. Its follow-on `3f2f0ccef1` addressed the known
mypy loop variable error. Recheck the current tree and distinguish any remaining
external findings from epic failures.

## Verify the integrated path

Expand `tests/ace/tui/widgets/decks/test_deck_context_landing.py` with a real two-turn
stopped TALE (`--plan` and `--gate`), a decision sheet and saved Reply. The session and
gate fixtures in `tests/ace/tui/widgets/test_agent_session_presentation.py` provide a
starting point. Drive Inbox navigation, prompt rendering, fast completion and layout
callbacks. Cover both cold and warm delivery, SPREAD and automatic overflow to PAGED,
Main/Main and Main/Files with Files focused, no visible Main, rapid A-B-A, and explicit
navigation before settlement. Assert the visible title and first decision and
`scroll_y == 0` after settling. Keep synthetic direct-delivery coverage. Add focused
cache, projected-row and UI I/O checks to the existing suites. Measure warm first-frame
and under-100 ms cold fast delivery with Batch 2 held, recording navigation deferral
separately. Verify Agents j/k p95 below 16 ms with `SASE_TUI_PERF=1` and no idle plan
opens with `SASE_TUI_TRACE=1`. Inspect the actual timings from
`tests/ace/tui/bench_tui_jk.py::test_bench_agents_jk_and_panel_navigation`. The 240-row
test permits 100 ms. In a paired run the pre-epic source measured 23.09/18.44 ms for
next/previous and the integrated tree measured 25.99/22.70 ms. Profile any repeatable
added cost on the selection path, including redundant widget lookups. Record comparable
baseline results under contention and avoid widening thresholds.

Run the affected enrichment, preview, deck view, block, presentation and startup suites,
including the complete `test_deck_view_main_pilot.py`. Run the targeted PNG checks with
`just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_agents_sase_context*.py`
and `sase tool run check` (the guarded `just check`, per `decisions:guarded-recipes` and
`decisions:check-full-is-explicit`). Inspect any necessary golden changes and recheck
them including UTC. Review newer commits for collisions. Finish every epic-caused
failure before close.

## Close sase-21n in this same turn

Read `sase bead read sase-21n -r "Confirm descendants and landing notes"`. All three
phases were closed and there was no parent at audit. Recheck the linked plan and
readiness. Run `sase bead epic-symbols sase-21n`. Resolve every entry by wiring,
privatizing, deleting or documenting a real non-test consumer. Re-key only for a
still-open later bead that needs the exemption. Then run
`sase bead close sase-21n --note "<verification>"`, replacing the placeholder with the
phase audit, integrated changes, test results, and the follow-up outcomes recorded on
the epic. Resolve any rejection and retry normally. Never force a successful landing.

After close run `just symvision`, confirm no stale exemptions, and use
`sase repo open plans` with a reason and the audited artifact reader for
`plan:202612/main_deck_fast_plans_and_decisions.md`. Set `status: done` in that file's
frontmatter in the returned checkout. Recheck
`sase bead read sase-21n -r "Need the parent link"`. No parent rollup is expected.
Finish through `/sase_final` with the primary and plans changes per
`decisions:handoffs-end-through-host-completion`. Closeout precedes this turn's host
commit and requires no SHA, push, CI result or further land agent.
