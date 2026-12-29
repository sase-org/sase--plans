---
tier: tale
title: Make monitor panels say what they are doing and why
goal:
  Selecting a session or monitor shows the monitor's name, reason, live state, next step
  and command in plain words, and never claims "None" for details it has not loaded.
size: medium
proposed_by: bbugyi200.athena.sase-27e--review
proposed_with: codex/gpt-6.3-astra
bead: sase-27e
create_time: 2026-12-29 12:46:06
status: wip
---

- **BEAD:**
  [sase-27e](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27e/README.md)

# Make monitor panels say what they are doing and why

Task bead: `sase-27e` (Bob task `sase.md#^clearer-monitors`). Bryan's screenshot shows a
`WAITING BACKUP` monitor whose panel lists Result, Next, Evidence, Status, State,
Elapsed and an id, but not what is being waited for, why, or what happens afterwards.

## What is wrong (evidence)

The record behind that screenshot (`b3jj93tztw2c`, agent `fleet-4n--mon-0` on apollo)
held everything the panel left out:

| Fact    | Recorded value                                                                        | Panel showed                      |
| ------- | ------------------------------------------------------------------------------------- | --------------------------------- |
| label   | `athena hourly backup`                                                                | nothing                           |
| reason  | Wait for athena's first scheduled hourly backup after the root-cron install to finish | nothing                           |
| timeout | 3h                                                                                    | only `Elapsed: 7m53s`             |
| next    | a long next action on `opus@high`                                                     | **`Next: None`**, which was false |
| command | an `until ssh … athena …` polling loop                                                | nothing                           |

On 2026-12-29, all 400 recent monitor records checked on athena had a label, reason,
command and timeout. Through the TUI's `load_tiered_agents`, all 36 monitor turns and
all 16 gate turns inside the sessions checked lacked their reason and next action. All
36 monitor turns also lacked their command.

There are three causes:

1. **Session turns never load their detail.** The compact list loader drops these fields
   on purpose (`_compact_meta_enrichment.py`). `_defer_projected_record_detail` loads
   the full record only for the _selected_ row. Selecting a session renders its monitor
   and gate turns from member rows that nobody loads.
2. **Live monitors are marked as already loaded.** When a RUNNING workspace claim folds
   into its artifact row, `_dedup.py` sets `record_shape = "full"` if either row was
   full. The merge does not copy monitor detail, so the row is empty but never loads.
   All 3 running monitors on athena were in this state, so selecting one directly does
   not help either.
3. **The layout buries the answer.** Even with every field present, the monitor block
   omits the label, the reason sits among about twenty rows, and prominent rows are
   jargon (`Evidence: auto - outcome-aware evidence`). The section's fold glyph changes
   nothing.

## Design

The panel answers a reader's questions in order: what is this, why, what is happening
now, what comes next, and what exactly is running. The screenshot's monitor becomes:

```
─── ⚙ MONITOR TURN ─── 10:14:06 ──────────────────

  athena hourly backup  ● WAITING BACKUP

  Why      Wait for athena's first scheduled hourly backup after the root-cron
           install to finish
  Now      Running for 7m53s · gives up after 3h, at 13:14
  Then     Planned follow-up on opus@high
           Continue approved plan plan:202612/quiet_hourly_backup_overlap.md …
           +29 more lines (zz to show)
  Command  until ssh -o BatchMode=yes -o ConnectTimeout=15 athena "s=\$(cat
           /mnt/hercules/backup/home/hourly/backup.txt) && …
           +2 more lines (zz to show)
  Output   No output yet.
  Id       b3jj93 · sase monitor show b3jj93 --follow
```

### Rows

- **Headline.** The label in bold, then the state glyph and effective status word in the
  pair's existing accent (`monitor_status_style`). Use `●` for running and the shared
  `monitor_status_glyph` for outcomes (`✓ ✗ ⧖ ⊘ ⚠`). For a missing label or one equal to
  `default_label(command)`, use a short first-line preview that leaves the status
  visible even for a long, single-line shell script. Omit Command only if the headline
  shows the whole command. With neither label nor command, use the member name or id.
- **Why.** `monitor_reason`, wrapped in full in the reason color.
- **Now** (running) or **Result** (settled), as one sentence:
  - `Running for 7m53s · gives up after 3h, at 13:14`. Add `or after 10m without output`
    when an idle timeout is set. Turn amber once 80% of the total limit is used. Base
    the deadline on the monitor's actual run start in the configured timezone. Omit
    unknown times and absent or nonpositive limits. Keep elapsed time as text since it
    cannot measure progress.
  - `Finished in 23m (limit 3h)`, `Required checks passed in 1h35m`,
    `Failed with exit code 1 after 12m`, `Timed out after 3h`,
    `Stopped by request after 5m` or `Lost after 12m. The result is unknown.`
  - A staged command is waiting to start. For `MONITOR_HELD_STATE`, show the existing
    `‖ NOT ADOPTED` treatment and `Never ran. The handoff needs re-adoption.` Neither
    state has elapsed runtime. Keep unknown states neutral.
- **Then.** Recorded outcomes take precedence over instructions. Use the host's
  completion message or `Completed by host`, `Finalizing`, `Continued by <agent>` with
  any known model and degraded reason, or amber `Needs attention: <error>` for a failed
  launch. Show a recorded continuation even after interruption or restart loss. A
  suppressed follow-up says `No follow-up started` even if an action remains. Keep
  unused instructions in Details.
  - While running, preview the ordinary planned action and model (inherited if omitted).
    With `verify` alone, explain that failures and timeouts trigger recovery and success
    needs no follow-up. Label any action here as recovery instructions.
  - With prepared completion, explain that SASE can finish eligible work on success and
    otherwise request recovery. A passing check alone cannot guarantee completion.
  - A policy can choose by outcome even with no shared action. The digest alone cannot
    identify the branches. Say `Next step depends on the result` when that is all the
    record supports. Reserve `No follow-up requested` for loaded, unconditional cases.
    While `monitor_settling` is true with no outcome, show `Deciding what happens next`.
    Once settled without a recorded continuation, say `No follow-up recorded` even if an
    earlier instruction remains.
- **Command**, in shell highlighting, then **Output** as today. The command keeps its
  own line breaks.
- **Id**, one dim line with the short id and the `sase monitor show` command.

### Folding

Use the documented convention from the bead lane: level 1 previews, higher levels show
everything, `V` always shows everything.

- **First position of the fold scale** (`1/2` on a session, `1/3` on a monitor row): the
  rows above. Next action previews 3 wrapped lines and Command 4, then
  `+N more lines (zz to show)`. Reuse `BEAD_FOLD_HINT` by moving it to a shared helper.
- **Any higher position:** both in full, plus a dim **Details** group holding every row
  the panel has today that is not above: status pair, evidence, cwd, profile, policy,
  completion, tool run, full id, host final, and all refs and paths. Nothing is lost.
- The session's Reply phase follows the panel level that `_update_agent_session_display`
  already resolves. A `monitor` section override wins, as it does on a monitor row.
  Compare against the first position of the owning scale. `FoldLevel.EXPANDED` means
  preview on a session and full detail on a standalone monitor.

### Honest states

The renderer must tell "not recorded" from "not loaded":

- Detail not loaded yet: headline and state from list facts, then a dim
  `Loading details…`. Do not render Why, Then or Command.
- Detail unavailable (no index record): the same headline, then
  `Details unavailable here` and the Id line.
- Remote fleet rows carry status, label and command when supplied. Show those and
  `Details are on <machine>`. Skip local index and log lookups for them.
- The wrapper diagnostic `sase: running unwrapped (…)` was the only output in the
  screenshot. Split it out once from the captured text only when the first line matches
  the complete `format_unwrapped_log_line` form with `UNWRAPPED_LOG_PREFIX`. Show it in
  Details alongside any linked Tool run row. Preserve later matches, ANSI, truncation
  notices and the log itself. If only that line was present, show `No output yet.` while
  running and `No output.` once finished. Use the same wording for an empty log.

## Implementation

All work is presentation and TUI glue in this repo. The records already hold the data,
so there is no `sase-core` change (`decisions:rust-core-required`), no compact-wire
change, and no new config or keymap.

### 1. Load detail for the turns on screen

**Collect the visible turns.** In `actions/agents/_display_detail_projected.py`, check
the selection and its members independently, before returning early for a full parent or
one without an index dir. Use `concrete_agent_session_turn_rows` for a session and the
direct `followup_agents` rendered by the legacy Reply path for a starter. Include the
selected row if waiting, plus local compact monitor and gate members needing detail. Use
`is_monitor` and `is_gate` since a starter can carry the monitor id too. Leave full,
fleet and read-only archive data on their own paths.

**Read once.** Extend `models/_projected_record_load.py` with one bounded
`load_agent_artifact_records_bounded` call for the unique directories in the existing
pump-free worker. Eight turns took 2.4–3.7 ms warm and 26 ms cold on the live index.
Match by returned directory, turn kind and id where present. A partial result can fill
some members even when another or the parent is missing. A record lacking the matching
turn metadata cannot prove that no next action was requested.

**Keep member detail local to the selection.** Extract only the monitor and gate fields
deferred by `_compact_meta_enrichment.py`, including the saved prompt paths and
done-marker refs. Reuse the full wire mappings and done-over-meta precedence. Keep
extraction off the UI thread. Avoid calling `apply_projected_agent_record` on scratch
rows. It registers each one with the retention owner, and the full metadata path reads
files and mutates containers that a shallow copy can share.

Retain the extracted values and availability per member with the selected parent. Use
them on temporary display copies for the Turns lanes, Reply blocks, hints and pager.
Keep the roster untouched. Even `monitor_next_action` feeds `monitor_row_lane_bucket` in
`_agent_session_lanes.py` and can turn a failed lane into a running one. Preserve the
list's status, state, bucket, exit code and grouping. Gates regain Reason, Deadline and
Next action with their existing styling.

In `models/_projected_record_detail.py`, count the parent and its member details as one
of the two weakly held selections. Retain only values and weak row references. Drop them
on replacement, eviction or teardown and exclude them from all roster copy paths in
`_agent_graph.py`. A natively full parent must stay full on release. Selecting a member
directly uses its own full-record load and compact stash. Evicting either selection must
leave the other intact.

**Paint safely.** Coalesce immediate and debounced requests. Defer while the read is
pending, keeping a complete document for the same subject visible. Before applying,
recheck Inbox ownership, tab, selection generation and row version. Require the same
member object, identity, directory, turn id and version in the current roster. Clear
pending state on every exit, including cancellation. Schedule a detail update even when
only members changed.

Both paint paths in `_display_detail_refresh.py` call the defer helper. On a busy index
(`None`), let the scheduled paint through with `Loading details…` and keep the read
retryable. Coalesce a delayed retry for the still-current selection, using the existing
detail scheduler with backoff. Avoid both immediate re-deferral and waiting forever for
a roster change on a quiet host. A successful read with a missing record shows
unavailable for that generation.

### 2. Stop marking claim-merged rows as loaded

In `_dedup.py::dedup_running_vs_workflow`, preserve the surviving artifact row's own
shape. Keep the existing claim merge for the live PID, process identity and workspace.
For newly eligible running rows, protect these facts during full hydration and keep the
same-subject guard in `update_display_immediate`. The normal debounced render must still
run so `configure_live_reply_follow` follows the current agent after a refresh. Leave
the list's grouping inputs at their compact values on direct selection too.

### 3. Render the story

- Put the plain-language sentences in `src/sase/monitor/presentation.py` as pure
  functions beside the current ones. Leave the CLI and JSON summaries alone. Use the
  existing state and outcome facts without evaluating policy or opening files in the
  renderer. Respect `decisions:handoffs-end-through-host-completion` for staged work.
- Move row building out of `_agent_monitor_section.py` into a new sibling module that
  returns one responsive renderable, following `ResponsiveWaitSection`: a fixed label
  column and a wrapped value column, so long text indents under its value at any width.
  Expose complete logical text and styles through `plain` and `spans`. Include the fold
  state and all values affecting layout in both `renderable_cheap_token` and
  `renderable_content_digest`. The former can bypass the latter, and both truncate
  unknown objects' `repr`. A fold toggle must repaint even with identical source text.
- Keep `build_monitor_section`, `build_monitor_phase`, `build_monitor_output` and
  `monitor_phase_text` as the entry points, so the monitor row, session Reply, hint mode
  and `V` pager all share the same rows. Keep the standalone Context and Output cards
  separate. Preserve block anchors, finalizer receipts and Tool run jump metadata.
- Render annotated rows as expanded Rich `Text` from the same fields.
  `render_monitor_hint_document` skips non-Text parts and `monitor_phase_text` raises on
  them. Number paths in the command, next action and output in display order, respecting
  hint budgets. Include member detail and availability in the hint cache key so a
  loading document cannot survive a successful read.
- Request full expansion explicitly in `_metadata_pager_conversation.py`. If `V` opens
  or refreshes before the panel load finishes, use the same bounded batch helper for
  missing local detail in the pager worker, without mutating the roster or its owners.
  On contention offer the pager's existing `r` refresh.

### 4. Name monitors in the Turns list

In `_agent_turn_section.py` a monitor lane shows its command, or `why` plus the reason,
or `unavailable`. Keep the turn suffix in its gutter. Use the same bounded name fallback
as the headline, with the reason beneath it when present. A compact member with a label
can show it immediately.

### Not changing

- Agents-list rows. Bryan had the command removed from them on 2026-08-13 because it
  swamped the tree.
- `sase monitor` CLI output, `default_label()`, the monitor log and the record format.
- What remote machines send. Sharing reasons across the fleet is separate work.

## Tests

- **Loading** — Exercise compact and already-full parents, nested turns and a legacy
  starter. Assert one batched read, partial results by directory and no lookups for
  remote turns. A failed monitor with a pending action must keep its original lane
  bucket. A missing turn must become unavailable without hiding its siblings.
- **Field coverage** — Compare a fully populated record with the compact and restored
  views. Fail if any monitor or gate detail dropped by the compact adapter is missing
  after restoration. Include different metadata and done-marker values.
- **Races and retention** — Drop late results on selection change, equal-identity member
  replacement, tab switch and cancellation. Simulate a busy index followed by success
  without a roster refresh. Observe a loading paint, bounded retries and the final
  details. Select session → member → third row, then reverse the first two. Check
  eviction, compact restoration, no detail in roster copies and no leaked owners.
- **Dedup** — Exercise a RUNNING claim merged into both a compact monitor and an
  ordinary running agent. In a mounted test, append live reply text before and after
  same-identity roster replacement. The reply stays visible and receives both updates.
- **Rendering** — Cover each state, including held, verification with no shared action,
  suppressed follow-up, recovery after interruption and launch failure. Check name
  fallbacks, both fold scales, wrapping at 40, 62 and 110 cells, and the wrapper line
  alone and before real output. Unloaded data never implies no follow-up. Check hint
  numbering, early pager open and both cache keys on a fold change and on a change past
  character 2,048 of a long next action.
- **Regression** — Rebuild the screenshot through the compact path. With the session
  selected, assert the name, reason, limit and next step appear. Add running-wait PNGs
  at both fold positions. Check the first view after Reply settles at the bottom, before
  scrolling to the divider. Keep the existing bottom pin for long logs.
- Update assertions in `test_agent_prompt_panel_monitor.py`,
  `test_agent_turn_section.py`, `test_tool_runs_run_links.py` and the monitor PNG tests.
  Check expanded tool links and diagnostic refs in the rendered output.
- `sase-1yf` tracks `test_agent_session_conversation_monitor_phase_png_snapshot` already
  failing on `MONITOR TURN`. Run it before editing. If it still fails, fix it here,
  since this plan redraws that block, and note the result on `sase-1yf`.

## Docs

Update the monitor phase and fold text in `docs/reference/tui/agents-main-deck.md`, and
add one sentence to `docs/reference/automation/monitors.md` saying the TUI headlines
`--label` and shows `--reason` as Why. The help popup needs no change because no key
changes; confirm that.

## Verification

1. Run the focused tests, then `just fix` and `sase tool run check`
   (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
2. Pin the clock and zone for elapsed and deadline text. Run `just fix-tui-screenshots`,
   targeted first. Inspect every changed golden, creation and removal. Run the targeted
   `--check` twice, once with `TZ=UTC`. Require complete, stable results.
3. Capture the live TUI with `sase screenshot` on a session that has a monitor, with the
   session selected and then the monitor itself, at a wide and a narrow size. Confirm
   the five questions are answered without scrolling when output is short.
4. Hold `j`/`k` across sessions with many turns and confirm there is no added lag or
   flicker, using the tracing described in `tui_perf.md`.

## Close-out

Record the return with
`sase bead return sase-27e -o done -s '<summary>' -v '<how Bryan checks it>' -e <commit SHA or this plan's ref>`,
then close with `sase bead close sase-27e --note "<what you verified>"`. Bryan can check
it by selecting any session with a running monitor and opening its Reply card.
