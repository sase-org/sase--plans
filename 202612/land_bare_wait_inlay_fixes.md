---
tier: tale
size: small
title: Finish and land bare %w target visibility (epic sase-1wr)
goal:
  The raw-prompt inlay after a bare %w sits right after the %w token and names the live
  target the Wait lane names, every wait surface resolves identity targets through one
  helper, and epic sase-1wr is closed.
proposed_by: bbugyi200.athena.sase-1wr.land
proposed_with: claude/opus
bead: sase-1wr
status: done
---

- **PARENT:**
  [202612/bare_wait_target_visibility.md](https://github.com/sase-org/sase--plans/blob/main/202612/bare_wait_target_visibility.md)
- **BEAD:**
  [sase-1wr](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wr/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1wr.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wr.land.md)
- **COMMITS:**
  - [c1205dd](https://github.com/sase-org/sase/commit/c1205dd801bf5d4aece8e5a44b8b6731de120a93)
    — fix(ace-tui): bare-wait inlay humanized offsets, live labels, shared identity
    resolver

# Finish And Land Bare `%w` Target Visibility (epic `sase-1wr`)

## Context

Epic `sase-1wr` ("Make the target of a bare %w obvious") has all five phases closed
(`sase-1wr.1` … `sase-1wr.5`). Its plan is `plan:202612/bare_wait_target_visibility.md`.
Its commits are `2192f04d28` (pin), `c8885f42eb` (wire, plus sase-core `e721d9d9`),
`91865a9da9` (lanes), `2874fe9f34` (inlay), and `4653a6811f` (roster). The reviewer
decisions `reverse_roster = yes` and `glossary_jump_rosters = yes` are implemented:
there is a `WAITED ON BY` roster, and the glossary strand `agent-relation-jump-target`
lists both rosters. No commit since the epic started conflicts with it (only two
unrelated blog commits landed).

The land review found two defects in the raw-prompt inlay (`sase-1wr.4`) and one
duplication between the lanes and roster phases. All three are epic work. Fix them, then
close the epic.

Governing decisions: `decisions:project-labels-never-keys` (fallback labels use the
project display name from the display snapshot, never the directory key),
`decisions:check-full-is-explicit`, and `decisions:guarded-recipes` (verify with
`sase tool run check` only).

Read `tui.md` with `/sase_memory_read` before changing TUI code. Read `lint_and_test.md`
before finishing.

## Defect 1: the inlay lands at the wrong offset when VCS refs are humanized

`AgentPromptDisplayMixin._render_raw_prompt`
(`src/sase/ace/tui/widgets/prompt_panel/_agent_display_prompt_render.py`) computes the
bare-wait spans from `raw_prompt` (`_raw_prompt_inlay_targets(agent, raw_prompt)`). It
then inserts them into the `Text` that `highlight_prompt_text` built from
`humanized_raw_prompt`. `_humanize_display_text` rewrites `#` project refs, for example
`#gh:gh_acme__widgets` → `#gh:widgets` or `+widgets`. That changes the string's length,
so every offset after a humanized ref is wrong.

Reproduced during the land review: the raw prompt
`#gh:gh_acme__widgets %w Can you help me` (display snapshot
`{"gh_acme__widgets": "widgets"}`, `bare_wait` latest_named `1ks`) renders as
`#gh:widgets %w Can you  → 1kshelp me`.

Fix: compute the spans with `non_explicit_wait_directive_spans(humanized_raw_prompt)`.
Humanization rewrites only project refs and never touches `%` directive tokens, fenced
blocks, or disabled regions, so classifying spans on the humanized text is safe. It is
also exactly the text the spans index into. Keep `_prompt_has_explicit_agent_waits` on
the raw prompt, because directive extraction must see the canonical text. Change
`_raw_prompt_inlay_targets` to take both strings (or the humanized string plus a
precomputed explicit-wait flag), and keep its cache-key contribution
(`start, end, label`) built from the humanized spans.

## Defect 2: inlay labels ignore the live snapshot

`_raw_prompt_inlay_targets` and the detached memo signature
`_raw_prompt_wait_target_signature`
(`src/sase/ace/tui/widgets/prompt_panel/_agent_display_macro.py`) both call
`agent_wait_target_views(agent, None)`. With `maps=None`, an identity-only target cannot
resolve to its live owner. So the epic's motivating case breaks. `1kt` waits on its
batch predecessor through a name-less `wait_for_artifacts` record, and its synthesized
`bare_wait` has no `name`. Its inlay reads `%w → 20:53:48` (time only, no project label)
while the Wait lane, which gets live maps, reads `1ks`. The epic's design says the inlay
must answer `→ 1ks` and that "its label is derived from the live snapshot".

Fix:

1. In `_render_raw_prompt`, get the maps with
   `agent_wait_status_maps_for_app(getattr(self, "app", None))` (imported from
   `...agent_completion`, the same accessor `_agent_display_render_main.py` uses). The
   result is cached per roster generation, so this adds no I/O and no rescan on the
   render path. Pass the maps to `agent_wait_target_views`.
2. Make `_raw_prompt_wait_target_signature(agent)` resolve maps the same way from the
   panel (`getattr(panel, "app", None)`). Then both detached memo keys
   (`memoize_raw_prompt`, `attach_memoized_raw_prompt`) carry the same live label the
   inlay rendered. Change its signature to take the panel, and update its two callers in
   that module.
3. When the maps are `None` (no app, as in `FakePromptPanel` unit tests), keep the
   current behavior: names, else the fallback label.
4. Keep the legacy rule unchanged: with no bare-origin view, use the sole agent target
   only when there is exactly one target, `agent.bare_wait is None`, and the prompt has
   no explicit agent waits. Still never call `get_most_recent_agent_name()` from the
   TUI.

## Cleanup 3: one identity-target resolver for every wait surface

The lanes phase required that one projection feed every wait surface "so the row, lane,
counts, and later the inlay and roster can never disagree". The roster phase copied the
identity-target join instead of sharing it:

- `_owner_for_identity_target` and `_normalized_identity_timestamp` in
  `src/sase/ace/tui/_agent_completion_wait_maps.py` (used by `_collect_waited_on_by`,
  the `WAITED ON BY` reverse index)
- `_identity_owner`, `_named_owner`, and `_normalized_timestamp` in
  `src/sase/ace/tui/models/agent_wait_targets.py` (the `WAITING ON` / lane / row
  projection)
- `_normalized_artifact_dir`, defined identically in both modules

Move a single
`owner_for_identity_target(target, *, by_artifact_dir, by_project_timestamp, by_name)`
plus the two normalizers (`normalized_wait_artifact_dir`,
`normalized_wait_identity_timestamp`) into
`src/sase/ace/tui/_agent_completion_wait_models.py`. Both modules already import from it
(194 lines, well under the 500-line cap). Lookup order: artifact dir, then
`(project_name, timestamp)`, then `name` / `requested`. Point both callers at it and
delete the copies. `_agent_timestamp` in `_agent_completion_wait_maps.py` normalizes a
loaded row's `raw_suffix` and returns `None` for unrecognized shapes. Leave it alone, or
have it call the shared normalizer only where behavior is identical. Do not change which
keys the index stores. This is a pure refactor: existing projection, roster, and
wait-map tests must pass unchanged.

## Tests

Add these beside the existing inlay tests in
`tests/ace/tui/widgets/test_agent_display_raw_prompt_highlight.py`:

1. **Humanized offset regression.** Monkeypatch
   `sase.project_aliases._vcs_workflow_names` to `{"gh"}` and
   `sase._project_display_labels.cached_project_display_snapshot` to
   `{"gh_acme__widgets": "widgets"}` (the pattern
   `test_agent_raw_prompt_body_uses_logical_project_name` already uses). Use the raw
   prompt `#gh:gh_acme__widgets %w Can you help me`, `waiting_for=["1ks"]`, and
   `bare_wait=BareWaitWire(rule="latest_named", name="1ks")`. Assert that the plain text
   contains `%w → 1ks Can you help me`. Confirm it fails before the fix.
2. **Live-label regression.** Build the waiter with no `waiting_for`, one
   `WaitIdentityTargetWire(artifact_dir=<target dir>, project_name=..., timestamp=...)`,
   and `bare_wait=BareWaitWire(rule="previous_prompt", artifact_dir=<target dir>)` with
   no name. Build a target `Agent` named `1ks` whose `artifacts_dir` is that dir. Give
   the panel an `app` stub whose `_agents` holds both rows, so
   `agent_wait_status_maps_for_app` builds maps; check how existing wait-section and
   roster tests stub the app, and reuse that. Assert that the inlay reads `%w → 1ks`,
   not a time-only label. Also assert that the detached memo keys pick up the live
   label: a memo stored under the live label is found by `attach_memoized_raw_prompt`.
3. Keep the PNG golden `agents_waiting_bare_prompt_inlay_200x40.png` unchanged: its
   fixture has no humanized refs and a named target. Do not regenerate goldens unless a
   change is required, and if one is, name it in the commit.

## Verification

- Run the focused suites:
  `tests/ace/tui/widgets/test_agent_display_raw_prompt_highlight.py`,
  `tests/ace/tui/models/test_agent_wait_targets.py`,
  `tests/ace/tui/widgets/test_agent_display_wait_roster.py`,
  `tests/ace/tui/widgets/test_agent_wait_section.py`,
  `tests/ace/tui/widgets/test_agent_list_wait_dependency_status.py`, and
  `tests/test_bare_wait_pin.py`.
- If `sase_core_rs` reports a stale binding (for example a missing
  `lookup_agent_artifacts`), run `just install-venv` first. It is long-running, so hand
  it to `/sase_monitor` if needed.
- Then run `sase tool run check` (`just check` only; never `just check-full`).

## Final Step: Close Epic `sase-1wr`

This tale finishes the landing for epic `sase-1wr`; nothing else will. In the same turn
as the final code:

1. Run `sase bead epic-symbols sase-1wr`. At land review it listed no `--epic-symbol`
   entries. If any appear now, resolve each one (wire it up, privatize it, add a
   non-test pragma, or delete it per the Symvision epic-whitelist policy in
   `symvision.md`) before closing. No open bead exists to re-key to.
2. Close the epic: `sase bead close sase-1wr --note "<verification>"`. The note should
   state: all five phases were verified against plan and code (pin, wire with sase-core
   e721d9d9 pinned, lanes, inlay, roster including the reverse_roster=yes WAITED ON BY
   roster and the authorized glossary strand); no conflicting commits landed since the
   epic started; no child recorded a `PROPOSED FOLLOW-UP:`; and this tale fixed the
   inlay humanized-offset bug, switched inlay labels and detached memo keys to live wait
   maps, and unified the identity-target resolver, with the focused suites and
   `sase tool run check` green. Never pass `--force`. If the close is refused, fix the
   cause it names and close again.
3. Run `just symvision` and confirm the whitelist is clean.
4. In `sase/repos/plans/202612/bare_wait_target_visibility.md` (the PLAN path that
   `sase bead read sase-1wr` shows), change the frontmatter `status: wip` to
   `status: done`.
5. Epic `sase-1wr` has no `parent_bead`, so there is no parent to close.
