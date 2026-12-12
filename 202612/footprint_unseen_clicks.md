---
tier: tale
size: medium
title: Record the clicks and picks Footprint still misses, then close epic sase-1xa
goal:
  The Dec 26 Cold list holds no TUI command that a click, a picker, or a shared key can
  run unseen, area cards stop calling unmeasured areas fully used, and epic sase-1xa is
  closed.
proposed_by: bbugyi200.athena.sase-1xa.land
proposed_with: claude/opus
bead: sase-1xa
status: done
---

- **PARENT:**
  [202612/footprint_evidence_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/footprint_evidence_fixes.md)
- **BEAD:**
  [sase-1xa](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xa/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1xa.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xa.land.md)
- **COMMITS:**
  - [5362956](https://github.com/sase-org/sase/commit/5362956b843682de440d085ec5bd848539d593b8)
    — fix(footprint): record clicks, picks, and shared keys that run a command

# Plan: Record the clicks and picks Footprint still misses, then close sase-1xa

## Context

This finishes the landing of epic `sase-1xa` (plan
`plan:202612/footprint_evidence_fixes.md`). The land agent checked all four phases
against the code and repeated the Cold dry run for 2026-12-26. It returns 1,500 rows,
down from 2,599, with no scheduler job, config leaf, Copy-as key, or re-baselined ID.

Two gaps remain. Both come from this epic's scope:

1. **Some use is still invisible.** The epic's goal says the Cold lens lists no feature
   whose use Footprint could not see. The `recorder` phase fixed keys that bypass
   `run_action`, plus two click handlers. Other click handlers, one picker, and three
   shared keys still run a catalogued command without recording it. 24 of those commands
   are on the Cold list today.
2. **A misleading area card.** The `core` phase rightly left unmeasured rows out of
   `unused_by_loc`. As a result, `sase footprint show config.ace` now prints "not
   measured 618" and then "No unused features in this area."

Governing decisions: `decisions:check-full-is-explicit` makes `check` the verification
gate, and `decisions:rust-core-required` is not in play because nothing here changes
sase-core. Read the `ace.md`, `tui.md`, and `docs_writing.md` memory notes first.

## 1. Record the missed paths

Use the helpers that already exist in `src/sase/ace/tui/_app_watchers_footprint.py`:
`note_scoped_key(node, action)` for a command in a declared scope, and
`note_picker_command(app, command_id)` for a palette command ID. Call them after the
action runs, as the existing callers do. Do not add I/O to the event loop.

Paths are relative to `src/sase/ace/tui/`. "Cold" marks IDs on the list today.

| Where                                                                      | What the user does                        | Record                                                 | Cold    |
| -------------------------------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------ | ------- |
| `widgets/artifacts/{beads,files,patches,plans}_filter_session.py`          | Clicks the filter bar                     | `app.beads_filters`, `files_`, `patches_`, `plans_`    | yes     |
| `widgets/artifacts/commits_filtering.py`                                   | Clicks the filter bar                     | `app.stitches_filters`                                 | yes     |
| `widgets/artifacts/agents_query.py`                                        | Clicks the filter bar                     | `app.edit_query`, the only command that opens this bar | no      |
| `actions/agents/_filter_bar_session.py`                                    | Clicks the query in the Agents info row   | `app.agents_filters`                                   | no      |
| `widgets/artifacts/view.py` `_on_split_badge_clicked`                      | Clicks the split badge                    | `app.cycle_artifacts_split`                            | yes     |
| `actions/agents/_deck_layout_actions.py`                                   | Clicks the rail or zoom chip              | `app.toggle_node_panel`                                | yes     |
| `actions/_event_widgets.py` `on_agent_tab_strip_picker_requested`          | Clicks an overflow chip on the tab strip  | `app.pick_agents_tab`                                  | yes     |
| `widgets/filter_bar.py` `FilterBarInput._on_key`                           | Presses Ctrl+J or Ctrl+K in a filter      | `app.artifacts_load_more`, `app.artifacts_unload`      | first   |
| `actions/patch/_query.py` `action_open_saved_query_picker`, both callbacks | Picks a row in the saved-query picker     | `saved_query.<slot>`                                   | all ten |
| `modals/projects_pane_new.py` `_on_show_new_project_pressed`               | Presses the Show button                   | `projects.show_new_project`                            | yes     |
| `modals/memory_pane.py` `_TimeStripLink.on_click`                          | Clicks the time strip                     | `memory.history_timeline`                              | yes     |
| `widgets/agent_load_indicator.py` `on_click`                               | Clicks the capacity chip                  | `leader.capacity_inspector`                            | no      |
| `widgets/agent_archive_shelf.py` `_open_archive`                           | Clicks the Archive shelf or presses Enter | `agents.open_archive`                                  | marked  |
| `actions/agents/_archive_column_nav.py` `archive_activate_pulse`           | Clicks the Inbox pulse                    | `agents.back_to_inbox`, only when it returns           | marked  |
| `modals/gate_input_panel.py` form-submitted and Submit-button handlers     | Submits the form                          | `gate.submit`, which the alias maps to `submit_branch` | marked  |

Three commands have no default key and normally run through a shared key on a remote
row. Record the specific command where the shared key hands over, in addition to the
shared key itself, because both features were used:

- `app.retry_remote_agent`: `_retry_selected_agent` in `actions/_base_workflow.py`
- `app.view_remote_agent_content`: `_open_agent_chat` in
  `actions/agents/_panel_detail.py`
- `app.answer_remote_attention`: `action_accept_proposal` in
  `actions/proposal_rebase.py`, and the Enter executor in
  `actions/agents/_agent_enter_action.py`

Rules:

- Record once per gesture. Before adding a call, check that no caller already reaches
  the same ID through `run_action`. For example, the saved-query digits in prefix mode
  are recorded by the mode seam, so put the new call in the picker callbacks and not in
  `_load_saved_query`.
- Record only when the handler did something. Cancelling a picker, or clicking a chip
  that is inactive, records nothing.
- Tab clicks stay as they are. They already record the destination as a `view:` ID.

## 2. Restart the clock for the repaired IDs

In `src/sase/footprint/overlay.yml`, add a `measured_from` entry with a `why` for every
ID above that is not marked yet. Use one glob for `tui:saved_query.*` and exact keys for
the rest. Set the day to the one after this work lands, matching the rule in the file's
header. Leave the existing 2026-12-13 entries alone if this lands on 2026-12-12;
otherwise move them to the same new day, because machines update only after the landing.

## 3. Fix the area card sentence

In `src/sase/footprint/render/_report.py` and `_markdown.py`, when an area has no unused
rows but `recency_not_measured` is above zero, print "No measured feature in this area
is unused." Keep today's sentence when every row is measured. Share the choice of
sentence between the two renderers, as `area_unused_lines` already does for the rows.

## 4. Tests and docs

- In `tests/footprint/test_tui_key_seams.py`, add a parametrized test, in the style of
  `test_opening_a_list_entry_records_the_view_key`, that drives each handler above and
  asserts exactly one hit with the right ID. For the three remote commands, assert the
  specific ID. Cover a cancelled saved-query picker and an inactive chip, which record
  nothing.
- Add live pilots for two of them: a click on a filter bar records one `via = mouse`
  hit, and a saved-query pick records one `tui:saved_query.<slot>` hit.
- In `tests/footprint/test_card_render.py`, cover the new sentence in both formats.
- In "Recording seams" in `docs/contribute/footprint.md`, say that click handlers,
  picker callbacks, and shared keys that hand over to another command must record it.
- Confirm the Statistics Footprint goldens do not change:
  `just fix-tui-screenshots --check -- -k footprint`.

Then run `just fix` and `sase tool run check`. Do not run `just check-full`.

## 5. Repeat the Cold dry run

Save this outside the repository and run it with the checkout's `.venv/bin/python` from
the repository root. It reads the live ledger and writes only to a temporary copy.

```python
import collections, pathlib, sqlite3, tempfile
from datetime import date

import sase.footprint.fold as fold
from sase.core.footprint_facade import footprint_ingest_catalog
from sase.footprint.catalog import load_catalog, load_overlay
from sase.footprint.query import build_report_request, fetch_report

copy = pathlib.Path(tempfile.mkdtemp()) / "copy.sqlite"
live = pathlib.Path.home() / ".sase/footprint/footprint.sqlite"
src, dst = sqlite3.connect(f"file:{live}?mode=ro", uri=True), sqlite3.connect(copy)
src.backup(dst); src.close(); dst.close()

_, entries = load_catalog(fold.catalog_path())
footprint_ingest_catalog(
    copy, fold.catalog_path(), fold.carrying_cost_enrichment(entries),
    date.today().isoformat(),
)
rows = fetch_report(build_report_request(
    lens="cold", actor="everyone", store_path=copy, today="2026-12-26"))["rows"]
marked = [k for k, v in load_overlay().features.items() if "measured_from" in v]
hit = lambda i, k: i.startswith(k[:-1]) if k.endswith("*") else i == k
print(len(rows), collections.Counter((r["ns"], r["kind"]) for r in rows))
print("marked rows:", [r["id"] for r in rows if any(hit(r["id"], k) for k in marked)])
```

Expect about 1,476 rows (1,500 minus the 24 repaired IDs; a few more may leave as
features get used), no `auto` or `config` row, and no marked row.

Add the result to the Footprint go/no-go review, which stays snoozed:
`sase bead note sase-1p8 "<counts>"`. State 2,599 rows before the epic and the new total
after it, split by kind, and say that `tui:machines.show_agents` is listed only because
its Enter key is broken (`sase-1xg`).

## 6. Close the epic

The land agent already triaged every follow-up and recorded the outcomes on `sase-1xa`.
It filed `sase-1xf` and `sase-1xg`, and closed `sase-1x7` and `sase-1x9`. Do not repeat
that. In the same turn as the final code, after `check` passes:

1. Run `sase bead epic-symbols sase-1xa`. It listed nothing at review time. If an entry
   appears, wire it up, make it private, or delete it, or re-key it to an open bead that
   still needs it.
2. Run `sase bead close sase-1xa --note "<verification>"`. Cover the land agent's review
   note, the paths recorded here, the `check` run ID, and the final Cold count. Never
   use `--force` to get past a refusal.
3. Run `just symvision` and confirm it is clean.
4. Set `status: done` in the frontmatter of the epic's plan file,
   `plan:202612/footprint_evidence_fixes.md`, at the PLAN path that
   `sase bead read sase-1xa` prints.

`sase-1xa` has no parent bead, so nothing else needs closing. None of these steps waits
for this work's own commit, push, or CI result.

## Out of scope

- The dead Enter key on the Machines, Memory, and Snippets lists (`sase-1xg`) and
  custom-mode `action` keys (`sase-1xf`). They are older bugs with their own beads.
- Clicks inside dialogs that have no catalogued keys. The dialog itself is recorded.
