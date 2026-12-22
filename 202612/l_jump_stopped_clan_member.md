---
tier: tale
title: Make `l` reach stopped clan members
goal:
  On an Agents-tab clan row with stopped members, `l` selects the first failed member if
  any, otherwise the first stopped member. The footer shows the same choice.
size: small
decisions:
  failed_over_running:
    ask: Should a failed member also win over a running one when no member is stopped?
    choices:
      running_first:
        Keep running first and only jump to failures when nothing is in flight
      failed_first: Always jump to failures first, even with work in flight
    default: running_first
    why:
      You asked for running-before-failed in November, and this task only adds stopped
    answer: failed_first
proposed_by: bbugyi200.athena.sase-22z--review
proposed_with: codex/gpt-6.3-astra
bead: sase-22z
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 09:11:44
status: wip
---

- **BEAD:**
  [sase-22z](https://github.com/sase-org/sase--beads/blob/main/pages/sase-22z/README.md)

# Plan: `l` on a clan jumps to its stopped member

Task bead: `sase-22z` (Bob task `^l-keymap-stopped-nodes`).

## Problem

In the attached recording, clan `bob-cli-122` shows `QUESTION [S1 W1 D10]`. Member `.11`
is stopped on a question, `.land` is waiting, and the rest are done. The first `l` only
opens the clan. The second `l` does nothing. The cursor never reaches `.11`, the one
member that needs the user.

The task asks for two things.

- `l` always jumps to stopped nodes in clans.
- Stopped nodes take priority over running nodes, but not over failed ones.

## Root cause

`l` runs `action_expand_or_layout`, then `_expand_fold`
(`src/sase/ace/tui/actions/agents/_folding_agent_groups.py`), which asks
`_resolve_member_jump_target` (`src/sase/ace/tui/actions/agents/_folding_clans.py`) for
a target. For a clan row, that resolver looks at `clan_running_members` and then
`clan_failed_members` (`src/sase/ace/tui/models/_agent_clan.py`). It never looks at
stopped members.

The existing test harness reproduces the following choices.

| Members                  | Today          | After this plan |
| ------------------------ | -------------- | --------------- |
| stopped, done, waiting   | none (the bug) | stopped member  |
| stopped, running         | running member | stopped member  |
| stopped, failed          | failed member  | failed member   |
| stopped, failed, running | running member | failed member   |
| failed, running          | running member | see decision    |

The footer gets `member_jump_label` from the same resolver in
`_display_detail_footer.py`. The widget in `_keybinding_bindings_agents.py` already
displays the supplied label for `expand_or_layout`.

## Behavior

On a selected clan row, apply these rules after the existing routing checks.

1. If any member is stopped, `l` selects the first failed member if there is one,
   otherwise the first stopped member. Running members never win here.
2. If no member is stopped, the `failed_over_running` decision applies.

> [!decision] failed_over_running = running_first Nothing changes for a clan without
> stopped members. `l` selects the first running member. With nothing running or in
> flight, it selects the first failed member.

> [!decision] failed_over_running = failed_first The order is failed, stopped, running
> in every clan. This matches the one-wave status priority
> (`_CLAN_MEMBER_STATUS_PRIORITIES`). A failure wins even when a member or one of its
> session turns is still in flight.

Use the same effective buckets as `clan_member_counts`. The clan row's `S` chip counts
direct members whose `agent_status_bucket` is `"Stopped"`. Examples include `QUESTION`,
pending plan reviews, `HIJACKED`, and custom gates with a `Stopped` override. A `PLAN`
row with a `Running` override counts toward `R`, as does `Starting`. The literal status
`STOPPED` maps to `Done`. Each unique member belongs to at most one jump group. Choose
by member buckets even if the clan headline reads `QUESTION` alongside an `F` count.

Keep the existing navigation behavior.

- "First" means first in the clan's list order (`_first_member_in_display_order`).
- The jump opens only the clan fold, stops at the member row even when it is a session,
  pushes one jump anchor, and shows no toast.
- With no target or a failed reveal, open a collapsed clan and keep it selected. An
  already open clan stays selected with no fold change.
- Archive, LLM Calls detail, whole-panel, and grouping-banner routing keep their
  precedence.

When the stopped group wins, the footer chip reads `stopped member` for one or
`first stopped member` for several. When no group qualifies, omit the jump chip.

## Implementation

Read `ace.md`, `tui.md` and `tui_perf.md` through `sase memory read` before editing the
TUI. Implement only the approved choice. No runtime setting is needed.

1. **Model helpers** (`src/sase/ace/tui/models/_agent_clan.py`).
   - Add `clan_stopped_members(agent) -> tuple[Agent, ...]` next to
     `clan_running_members`. Return `()` for a non-clan row. Keep the first occurrence
     of each `identity` in `clan_members()` order before filtering by the `"Stopped"`
     bucket. Add it to `__all__`.
   - Under `running_first`, give `clan_failed_members` a keyword-only
     `require_idle: bool = True`. Keep its existing checks for running/starting buckets,
     in-flight rows and in-flight session turns behind that flag. Pass
     `require_idle=False` only when stopped members are present.
   - Under `failed_first`, remove the idle check entirely and use a plain failed bucket
     filter. Omit the flag. The resolver is the only production caller. Update the
     helper's docstring for the chosen behavior.
   - Leave `clan_lone_stopped_member` alone. It serves `<enter>` and deliberately also
     counts asking statuses outside the `Stopped` bucket.
2. **Resolver** (`src/sase/ace/tui/actions/agents/_folding_clans.py`).
   - Add a private module function that picks the status word and the candidates. Under
     `running_first` use this ordering.

     ```python
     def _clan_jump_members(clan: Agent) -> tuple[str, tuple[Agent, ...]] | None:
         stopped = clan_stopped_members(clan)
         if stopped:
             failed = clan_failed_members(clan, require_idle=False)
             return ("failed", failed) if failed else ("stopped", stopped)
         running = clan_running_members(clan)
         if running:
             return "running", running
         failed = clan_failed_members(clan)
         return ("failed", failed) if failed else None
     ```

     Keep the idle check in `clan_failed_members` for this choice. It deduplicates
     before checking activity. `clan_running_lane_rows` checks activity first, so a
     later duplicate can incorrectly suppress a jump to a failed member. Under
     `failed_first`, return the first non-empty group in the order failed, stopped,
     running.

   - Replace the two clan branches in `_resolve_member_jump_target` with one. Return
     `None` for no group. Take `_first_member_in_display_order` within the winning
     group, return `None` for the selected identity, and build the label as
     `"<word> member"` or `"first <word> member"` from the group size.
   - Keep the function-local model imports, the focus guards, the session branches, and
     the `try/except` that returns `None`.
   - Update the docstrings of the resolver and `_jump_to_member_row`, and the
     clan-container bullet in `_expand_fold`.

3. **Help popup** (`src/sase/ace/tui/modals/help_modal/agents_mode_sections.py`).
   Replace the truncated combined help row. Reuse `d(a.expand_or_layout)` for each row
   and keep descriptions within the 32-character limit in `sections_render.py`.
   - For `running_first`, use `Clan with S → failed, stopped` and
     `Clan, no S → running, failed`.
   - For `failed_first`, use `Clan → failed, stopped, running`.
   - Keep session behavior visible with `Session → monitor or failed turn`.

   Assert the chosen rows and their lengths in
   `tests/test_keymaps_display_help_agents.py`.

4. **Config comment** (`src/sase/default_config.yml`). Update the sentences about `l` on
   a clan row in the comment above `hooks_or_collapse`. The binding does not change.
5. **Docs.** Read the `docs_writing.md` memory first. Use the approved priority
   consistently in the config comment and these pages.
   - `docs/reference/agents/agent-clans.md` ("When exactly one direct member is
     running…" through "Otherwise, `l` only reveals the members")
   - `docs/reference/tui/agents-tab-panels.md` (include "The running-member/monitor jump
     is the exception" as well as "On a clan with one running member…")
   - `docs/reference/tui/agents-tab-grouping.md` ("Pressing `l` on the clan row jumps
     to…")

This is navigation over loaded rows, so it stays in the TUI
(`decisions:rust-core-required`). Reuse the existing bucket binding. Keep lookups in
memory and stop once the winning group is known.

## Tests

- **Model** (`tests/test_agent_clan.py`).
  - Cover non-clan rows, one and several stopped members in order, duplicate identity, a
    `Stopped` override on a free-form status, `PLAN` overridden to `Running`, and
    literal `STOPPED`. Check agreement with `clan_member_counts(...).awaiting`.
  - For `running_first`, retain `test_clan_failed_members_returns_empty_next_to_running`
    and `test_clan_failed_members_returns_empty_next_to_in_flight_done`. Check that
    `require_idle=False` returns the failed member in both fixtures. For `failed_first`,
    rename those tests and expect the failed member unconditionally.
- **Action** (new `tests/ace/tui/test_agent_clan_stopped_member_l_jump.py`).
  - Share the existing `ClanLJumpHarness` and status-based `_make_clan` from the running
    and failed jump tests via `tests/ace/tui/_agent_jump_clan_helpers.py`. Name the
    shared builder `make_clan_l_jump_app` to avoid colliding with the helper module's
    existing `make_clan` import.
  - Cover every row of the table above, including the chosen decision branch, and check
    both the target and the label.
  - Reproduce the recording with `["DONE", "WAITING", "QUESTION"]`. One `l` from the
    collapsed clan opens only its fold, selects the question, adds one anchor, and shows
    no toast. From an expanded clan, assert the same jump without a fold change.
  - Use two stopped members whose wave order differs from `clan_members()` order,
    following `test_layered_clan_jumps_to_first_running_in_display_order`. The first
    displayed member wins, labeled `first stopped member`.
  - Use `make_sequential_agent_session(clan="research", status="QUESTION")` from
    `_agent_fold_transition_helpers.py`. Check that `l` selects the session row and
    leaves its fold closed.
  - Pair a failure with an in-flight row bucketed `Done`, then with a session bucketed
    `Done` whose turn is running. Expect no target under `running_first` and the failure
    under `failed_first`. With a stopped member also present, both choices must select
    the failure. Under `running_first`, also cover a settled row followed by an
    in-flight duplicate of that identity. The first occurrence controls eligibility, so
    the failure stays reachable.
  - Model one real-app test on `test_real_app_l_jump_to_lone_running_member`. Select a
    clan with a `QUESTION` and a `RUNNING` member in `AcePage`. After the display
    settles, assert `("l", "stopped member")` in the `KeybindingFooter`'s
    `_last_layout_inputs[0]`, then press `l` once and check the question's identity.
- **Existing action tests.**
  - Rename `test_zero_running_keeps_today_behavior` to describe the no-target case. Use
    `["DONE", "WAITING"]` and assert no target, expansion on the first press, and no
    movement on the second. The original fixture is the regression case above.
  - Under `failed_first`, `test_running_member_wins_over_failed_member` flips to expect
    the failed member. Rename it.
- **Snapshots.** `agents_jump_panel_collapsed_in_flight_mix_120x40` selects a clan with
  failed, stopped, and running members, so its chip should change from
  `first running member` to `first failed member`. Keep the numbered JUMP panel's
  in-flight targets unchanged. The existing help-panel snapshots cover Patch keymaps and
  guides. Verify the Agents keymap rows in the help test above.

## Verification

- Read `tui_screenshot.md` and `lint_and_test.md`. Run `just fix-tui-screenshots --`
  with the following selectors under `tests/ace/tui/visual/`.
  - `test_ace_png_snapshots_agents_jump_panel.py`
  - `test_ace_png_snapshots_agents_clans.py`
  - `test_ace_png_snapshots_agents_clan_panel.py`
  - `test_ace_png_snapshots_agents_tribe_clan_summaries.py`
  - `test_ace_png_snapshots_help_panel.py`
- Inspect the report, any partial-run warnings and every changed golden. Expect only the
  mixed clan's footer to change. Recheck affected snapshots with
  `just fix-tui-screenshots --check --` locally and again with `TZ=UTC`. Resolve any
  unstable captures before accepting the images.
- Run `just fix`, then `sase tool run check` (`decisions:guarded-recipes`). Do not run
  `just check-full` (`decisions:check-full-is-explicit`).
- After verification, record the return on the bead before closing it. Supply a commit
  SHA, SASE reference or HTTPS URL as evidence. If none is available yet, replace
  `-e '<evidence>'` with `-n '<reason>'`.

  ```bash
  sase bead return sase-22z -o done -s '<one line>' -v '<how Bryan checks it>' -e '<evidence>'
  sase bead close sase-22z --note "<what you verified>"
  ```

  In `sase tui`, select a clan whose row shows `S1` and no `F`. The footer shows
  `l stopped member`, and one `l` selects that member even if another is running.

## Out of scope

- `l` on a stopped session row. It keeps opening the session's turns. The task is about
  clans, and `<enter>` already answers from the session row.
- `<enter>` on a clan, status counts, clan status, and member sorting.
- Moving detail-panel focus to the Context block, which the separate next-stopped-agent
  jump does.
