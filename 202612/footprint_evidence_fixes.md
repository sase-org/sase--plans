---
tier: epic
title: Make Footprint's deletion list trustworthy before it opens on Dec 26
goal: Before 2026-12-26, every catalogued TUI key is recorded under its own catalog
  ID, the Cold lens lists no feature whose use Footprint could not see, area cards
  show real usage, macros in generated prompts stop counting as yours, and an agent
  that invents a bead verb is told the right command.
decisions:
  unchanged_settings:
    ask: Should settings you never override stay in the deletion-candidate list?
    choices:
      drop: They leave Cold and show as not measured; Cold shrinks by about 900 rows
      keep: They stay candidates, so a third of the Cold list is unchanged settings
    default: drop
    why: Footprint sees only overrides; a default is still read on every run
    answer: drop
phases:
- id: core
  title: Evidence rules and macro origin in sase-core
  depends_on: []
  size: medium
  description: 'core: in sase-core, add a per-feature measured_from day to Footprint
    queries, report features whose non-use cannot be observed as not_measured, count
    prefix-mode keys as keyboard use in dead-paths, and expose prompt_origin on macro
    usage rows.'
- id: recorder
  title: Record every TUI key under its catalog ID
  depends_on: []
  size: medium
  description: 'recorder: replace class-name scope guessing with declared scopes,
    alias actions whose names differ from their catalog IDs, record Copy-as picks
    and command-line keys, fix colliding prefix-mode keys, skip Textual''s own editing
    actions, and add a parity test. Closes sase-1x7 and sase-1x9.'
- id: cli
  title: Real area cards and bead verb hints
  depends_on: []
  size: small
  description: 'cli: make `sase footprint show <area>` render the area summary in
    rich and markdown, and answer invented `sase bead` verbs with the right command.
    Closes sase-1x8.'
- id: evidence
  title: Re-baseline broken evidence, complete the catalog, and prove the Dec 26 list
  depends_on:
  - core
  - recorder
  - cli
  size: medium
  description: 'evidence: mark features whose recording was broken with measured_from,
    fix the modal catalog scan, classify generated-prompt macros as automation, explain
    the new states, move the core pin, update the docs, and dry-run the Cold lens
    for 2026-12-26.'
proposed_by: bbugyi200.athena.1m6
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-12 09:54:45
status: done
bead_id: sase-1xa
---

- **PROMPT:** [prompts/202612/footprint_evidence_fixes.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/footprint_evidence_fixes.md)
- **BEAD:** [sase-1xa](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xa/README.md)

# Plan: Make Footprint's deletion list trustworthy before it opens

## Why now

The report `research:202612/sase_footprint_two_machines/sase_footprint_two_machines.md`
found that Footprint's deletion list (the Cold lens) goes from 0 to about 2,600 features
on 2026-12-26, and that some of those are features the user uses. I checked each claim
against the code, the live ledger, and both machines' raw spools. The claims hold, and
the recording bug is wider than the three beads filed for it.

**Fixing the recorder is not enough.** Fixed keys would have about two weeks of evidence
by Dec 26, yet the Cold lens would still claim "no recorded use" across the full 60-day
window. The lost hits cannot be recovered: unknown IDs were folded into `tui:~other`,
and raw spools are kept for 7 days. So the fixed features must also restart their 60-day
clock. That is what `measured_from` does.

**All four phases must land before 2026-12-26.**

Governing decisions: `decisions:rust-core-required` puts the evidence rules in
sase-core, and `decisions:check-full-is-explicit` makes `check` the verification gate.

## What is wrong

| #   | Defect                                                                                                                                                                | Evidence                                                                                              | Phase          |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------- |
| 1   | Copy-as picks are never recorded (`sase-1x7`)                                                                                                                         | 210 opens, 1 copy hit on two machines                                                                 | recorder       |
| 2   | Plan-approval keys are filed under `tui:app` (`sase-1x9`)                                                                                                             | 374 misfiled hits in 8 days                                                                           | recorder       |
| 3   | Scope is guessed from class names, so the Repos and Workspaces panes also fall to `app`, while dialogs such as `ProjectSelectModal` are credited to the Projects pane | `_SCOPE_HINTS`                                                                                        | recorder       |
| 4   | Some actions are catalogued by keymap field but recorded by action name                                                                                               | `reload` in three panes, `machines.copy_command`                                                      | recorder       |
| 5   | Prefix-mode keys that share a letter overwrite each other in `_flatten`                                                                                               | Only 21 of 78 copy IDs are reachable; `fold.set_level_1` is always filed as `fold.agents.set_level_1` | recorder       |
| 6   | Command-line block, history, and hop keys bypass `run_action`                                                                                                         | No seam exists for them                                                                               | recorder       |
| 7   | Textual's own editing actions flood `tui:~other`                                                                                                                      | 68% of TUI hits; Backspace alone is 4,049 of 8,860                                                    | recorder       |
| 8   | `footprint show <area>` says "No evidence" (`sase-1x8`)                                                                                                               | The CLI never calls the existing `area_card_panel`                                                    | cli            |
| 9   | Scheduler jobs are listed as candidates although nothing measures them                                                                                                | 32 jobs, including the hourly `footprint_fold` itself                                                 | core           |
| 10  | The modal catalog is wrong in both directions                                                                                                                         | 14 real dialogs missing, 4 never-opened base classes listed                                           | evidence       |
| 11  | Macros in generated prompts count as "you"                                                                                                                            | 368 of 633 parentless December launches on athena were `generated`                                    | core, evidence |
| 12  | The dead-paths lens lists heavily used leader keys                                                                                                                    | `jump_to_next_unread_done_agent`, 1,955 uses                                                          | core           |
| 13  | Agents invent bead verbs                                                                                                                                              | 332 errors in 8 days; `notes` is the most common                                                      | cli            |

Items 3–6, 9, 10, and 12 are not in the report. I found them while verifying it, and
each one puts false rows in the same review. On item 13 the report blames bare
`sase bead`, but that works and exits 0. The errors come from verbs that do not exist.

## Phase details

### core

All work is in the `sase-core` repo. Open it with `/sase_repo` and follow its
`AGENTS.md`. No new binding is needed.

1. **`measured_from`.** Add `measured_from: BTreeMap<String, String>` (serde default) to
   `QueryRequestWire`. Keys are feature IDs or trailing-`*` globs and values are days.
   Validate both, and match exact IDs first, then the longest glob, as the overlay does.
   - In `evidence_state`, measure age from the later of `first_in_catalog` and
     `measured_from`. A feature with recorded use stays `used`.
   - Return the matched day as an optional `measured_from` on `FeatureRowWire`.
   - Keep it a request field, not an overlay field. Released cores reject unknown
     overlay fields, which would break every report, but they ignore unknown request
     fields.
2. **Unobservable non-use.** Return `not_measured` instead of `no_recorded_use` or
   `too_new` when a feature has no recorded use and its source cannot show non-use:
   - Scheduler jobs, meaning kind `auto` with a parent. Routines stay measured.
   - Config leaves, depending on the decision below.

   Apply the rule in both places that compute state: `build_stats` and `apply_imports`.

   > [!decision] unchanged_settings = drop Config leaves with no override are
   > `not_measured`.

   > [!decision] unchanged_settings = keep Config leaves keep today's states. Only
   > scheduler jobs change.

3. **Dead paths.** For `mode_key` rows, `via = mode` is the keyboard path. Count it as
   keyboard use so only keys never pressed are listed.
4. **Macro origin.** Project `prompt_origin` from `agent_meta.json` through
   `AgentMetaWire` and the scanner, then onto `MacroUsageRowWire` as an optional field.
   Commit `89d44947` added `escalation_lineage` the same way. Do not force an index
   rebuild; older rows simply have no origin.

Add tests for each rule, including a feature that is past the catalog gate but inside
its `measured_from` window. Finish with `sase tool run check` in that repo.

### recorder

The work is in `src/sase/ace/tui/_app_watchers_footprint.py`,
`src/sase/footprint/ids.py`, and the panes and dialogs named here. Read `ace.md` and
`tui_perf.md` first. Nothing here may add I/O or a catalog load to the event loop; keep
lookups cached and lazy.

1. **Declared scopes.** Delete `_SCOPE_HINTS`. Each class that owns a scoped keymap
   declares `FOOTPRINT_SCOPE`, and `_scope_for` reads it:
   - `gate`: `PlanApprovalModal`, `CustomGateModal`, `GateInputPanel`
   - `projects`: `ProjectsPane`, `InventoryPaneBase`
   - one each: `CommandLineScreen`, `ConfigHubPane`, `StatisticsPane`, `MemoryPane`,
     `SnippetsPane`, `MachinesPane`, `ToolRunsPane`

   A class with no declared scope keeps the `app` fallback.

2. **Action aliases.** Add a stdlib-only `TUI_ACTION_ALIASES` map to `ids.py`, next to
   `CLI_ALIASES`, and apply it in `_footprint_record_action`. It covers:
   - Keymap fields whose action has another name: `reload_projects` and
     `reload_inventory` → `projects.reload`; `reload_machines`, `copy_machine_command`,
     `reload_tool_runs`.
   - App actions catalogued under a palette ID, such as `open_tasks_panel` → `tui:tasks`
     and `show_tool_runs_card` → `tui:tool_runs.show`.
3. **Copy-as.** In `action_start_copy_mode`, record `tui:copy.<group>.<target>` from the
   chosen row and the palette context, using the group normalization in
   `copy_targets.py`. Do not map back through the key, because keys repeat across
   groups. Cancelling records nothing. Make sure the old `on_key` copy note cannot count
   the same pick twice. The artifact-files dialog's own palette is not copy mode; leave
   it alone.
4. **Colliding mode keys.** Stop `_flatten` from dropping duplicate keys. Choose between
   `fold.agents.*` and `fold.*` with the same condition `_handle_fold_key` uses.
5. **Command line.** Record `tui:command_line.<action>` where `handle_block_nav_key`,
   `command_line_handle_key`, and `CommandLineInput._on_key` act on a configured key
   (`block_*`, `history_*`, `hop_to_palette`, `hide_panel`).
6. **Framework noise.** On a class with no declared scope, skip an action when any
   Textual class in its MRO defines it (Backspace, cursor movement, focus, button
   press). Parse the `app.` and `screen.` prefixes so `app.focus_next` is not recorded
   as `tui:app.app.focus_next`. After this, `tui:~other` means "a sase action missing
   from the catalog".
7. **Parity test.** Assert that every catalogued `tui:` ID can be produced by a
   recording seam, and that every scoped binding resolves to a catalogued ID. Exceptions
   go in a short explicit list with reasons. This test keeps the bug class from
   returning.

Also add pilot tests that a `PlanApprovalModal` key, a Copy-as pick, a fold key on each
tab, and a command-line block key each record exactly one correct hit, and that
Backspace in a text box records none. Keep the existing bump and startup budget tests
green.

Update "Recording seams" in `docs/contribute/footprint.md`, which also names a file that
does not exist (`_tui_seams.py`). Then close `sase-1x7` and `sase-1x9` with notes on
what was verified.

### cli

1. **Area cards.** In `src/sase/main/footprint_handler.py`, print `area_card_panel` when
   the card's row is an area. The TUI already does this. Give `card_markdown` a matching
   area branch. Both formats must state the actor, the window, and the observed active
   days, and must not print the "No evidence" sentence or a zero Uses line. JSON output
   stays as it is. Test a used area in both formats.
2. **Bead verb hints.** When `sase bead` gets an unknown verb with a known meaning,
   replace the 35-verb dump with one error line and the right command. Exit code
   stays 2.

   | Typed                          | Suggest                                                                                  |
   | ------------------------------ | ---------------------------------------------------------------------------------------- |
   | `notes`, `comments`, `journal` | `sase bead read <id> -r "<why>"` to see notes; `sase bead note <id> "<text>"` to add one |
   | `children`, `descendants`      | `sase bead read "<epic-id>.." -r "<why>"`                                                |
   | `deps`, `tree`                 | `sase bead dep list <id>` or `sase bead dep tree <id>`                                   |
   | `status`, `view`, `get`        | `sase bead read <id> -r "<why>"`                                                         |
   | `query`, `find`                | `sase bead search <text>`                                                                |
   | `prime`, `help`                | `sase bead onboard`, `sase bead -h`                                                      |

   These are hints, not aliases: no new commands, catalog entries, or completions. Other
   unknown verbs keep today's message. Confirm each suggested command runs.

Close `sase-1x8` with a note on what was verified.

### evidence

1. **Re-baseline.** Allow `measured_from: YYYY-MM-DD` on entries in
   `src/sase/footprint/overlay.yml`. `query.py` moves those days into the new request
   field and strips them from the overlay it sends. Use the day after this phase lands,
   which gives both machines time to update. Mark exactly the features whose recording
   the `recorder` phase repaired:
   - `tui:copy.*`, `tui:gate.*`, `tui:command_line.block_*`,
     `tui:command_line.history_*`, `tui:command_line.hop_to_palette`,
     `tui:command_line.hide_panel`
   - The five shadowed fold keys: `cycle_all`, `toggle_all`, `set_level_1` to
     `set_level_3`
   - Every alias target, and the Projects-pane IDs shared with the Repos and Workspaces
     panes

   The existing overlay test already requires each key to match the catalog. Extend it
   to check the date. Each entry gets a `why`, and expired entries are harmless.

2. **Modal catalog.** `_iter_modal_classes` makes one alphabetical pass, so it misses a
   dialog whose base class is scanned later. Repeat until nothing new is found, include
   the pager's screens, and drop base classes that nothing constructs
   (`ConfigEditModalBase`, `DurationChoiceModal`, `PropertyPickerModal`,
   `WaitModalCompletionScreen`). Regenerate with `just sync-footprint-catalog`. Assert
   that `view:modal.confirm_action` and `view:modal.pager` are present.
3. **Macro actor.** In `derived_macros.py`, a launch with a parent stays `agent`, a
   parentless `generated` launch becomes `automation`, and everything else stays
   `human`. Rows indexed before the core change have no origin and stay `human`.
4. **Evidence sentences.** `evidence_sentence` should explain each new case in plain
   words: recording was fixed on a given day, a scheduler job has no run counter, or a
   setting has no override and its default may still be in use.
5. **Core pin.** Move `sase-core-revision.txt` past the `core` phase's commit with
   `just ratchet-core-revision`.
6. **Docs.** Update the states, the overlay key, the dead-paths wording, and the macro
   actor in `docs/reference/footprint.md` and `docs/contribute/footprint.md`. Add a
   short "What counts as you" section: commands the TUI runs for you in your terminal,
   and TUI restarts, count as yours.

## Acceptance

Run the Cold lens with `actor=everyone`, a 60-day window, and `today=2026-12-26` against
a throwaway copy of athena's ledger. Before this work it returns 2,599 rows. Afterwards:

- No row is a scheduler job, a Copy-as key, or any other feature marked `measured_from`.
- With `unchanged_settings = drop`, no row is a config leaf and the total is roughly
  1,500, of which about 860 are CLI options. I got 1,534 by applying these exclusions to
  today's ledger.
- Every remaining TUI row can be recorded, which the parity test proves.

Each phase that changes sase runs `sase tool run check`. The land agent repeats the Cold
dry run, then adds the before and after counts as a note on `sase-1p8`, the Footprint
go/no-go review that wakes on Dec 27. That bead stays snoozed.

## Left alone, and why

- **Exports without CLI options or the current week.** This is the documented pack
  format, and changing its fields needs a decision record. The report suggests skipping
  options in the first review anyway.
- **The `sase bead show` refusal.** It is a deliberate audit rule, and it already prints
  the exact replacement command.
- **Sudo, `bead work`, and TUI restarts counted as yours.** You did start them, and who
  used a feature never affects the Cold list. The docs will say so.
- **Unrecorded movement keys, the 50-row Hot limit, and apollo's UTC days.** All three
  are documented design choices that do not affect candidates.
- **Importing apollo's data and reviewing the candidates.** Those are yours to do once
  this lands.

`sase-1x7`, `sase-1x8`, and `sase-1x9` are waiting in triage. Do not launch them
separately; this epic covers them.
