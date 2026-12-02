---
tier: tale
title: Finish capacity model truthfulness and land sase-1wd
goal:
  Every capacity row keeps its truthful model or role, degraded rendering performs no
  discovery, and sase-1wd is verified and closed.
size: medium
proposed_by: bbugyi200.athena.sase-1wd.land
proposed_with: codex/gpt-6-astra
bead: sase-1wd
status: done
---

- **PARENT:**
  [202612/capacity_row_models.md](https://github.com/sase-org/sase--plans/blob/main/202612/capacity_row_models.md)
- **BEAD:**
  [sase-1wd](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wd/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1wd.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wd.land.md)
- **COMMITS:**
  - [ff65ce0](https://github.com/sase-org/sase/commit/ff65ce0fbc233a215c4de023b1e2a02397a72c80)
    — fix(capacity): preserve role and provider identity

# Finish capacity model truthfulness and land sase-1wd

## Scope and audit evidence

This is the remaining work for epic **sase-1wd**, whose approved plan is
`plan:202612/capacity_row_models.md`. One coding agent can finish these presentation
fixes and close the epic in the same turn. This tale has no separate land agent.

The lander reviewed all four children and every note, the approved plan, source, and
commits `65e1d742a0`, `41e7c79091`, `2ce260f14d`, `7e1664dd68`, and `9c3ca52d9b`. All
children are closed. At the audit, freshly fetched `origin/master` equaled `9c3ca52d9b`;
every commit since the epic began belongs to the epic. No outside change needed
integration. The existing focused tests passed: **106 passed in 6.64s**. They miss the
gaps below, and one fallback test explicitly expects the incorrect result.

The following work is already complete and should not be repeated:

- Honoured-effort hooks, report/view identity fields, additive JSON and inspector copy,
  column sizing, provider colors, theme rebuilds, CLI tokens, and tooltip model labels
  are implemented. The inspector phase inspected its five committed PNG updates and
  recorded targeted snapshot passes in local and UTC timezones.
- The lander closed `sase-1wa` (unsupported effort display/restart) and `sase-1w9`
  (fractional marks flattening styles/truncating age) on source and focused-test
  evidence. `sase-1wb` (explicit-zero worker role) was already closed.
- All proposed follow-ups from `sase-1wd.4` are triaged and outcomes recorded on
  `sase-1wd`. Note #1 became ready medium bug **sase-1wf**, for the pre-existing named
  workflow retry writer that retains launch identity until finalize. An isolated real
  retry-switch reproduction confirmed it. It is explicitly outside this epic. Note #2
  belongs to existing GC flake **sase-1v2**, where the lander added the proposing bead
  and ToolRun `8fb9702e9391b9623b5031a2c2522ff0`; no duplicate task or +1 was added
  because triage already named that owner and the lander did not reproduce it anew.
- `sase bead epic-symbols sase-1wd` reported no entries. Recheck at closeout.
- `sase bead read sase-1wd -r "Need the parent link"` showed **no parent_bead**.

## Governing decisions and constraints

Read the original plan through `sase artifact read`, the epic's new landing notes, and
applicable memories before implementing. Honor `decisions:rust-core-required`,
`decisions:size-alias-effort-ladder`, `decisions:project-labels-never-keys`, and
`decisions:check-full-is-explicit`.

Keep this within the original presentation/plugin boundary: no admission changes, no
Rust wire changes, no core pin move, no alias re-resolution, no per-row I/O, and no port
of Rust recorded-identity normalization. Registry capability/advisory collection belongs
in the off-thread report builder; TUI rendering must consume memory only. Preserve
unknown model/provider facts and the existing fail-open effort policy. Read `ace.md`,
`tui.md`, and `tui_perf.md` before TUI edits; read `docs_writing.md` before
documentation edits and `lint_and_test.md` before verification. No memory changes are
required.

## 1. Preserve non-LLM roles on every concrete surface

The report and view already supply `role` correctly. Presentation drops it:

- `src/sase/agents/cli_load.py:_model_token_cell` returns an empty cell for a role. The
  charged table also has KIND, but the queued table does not. Attention and rider lines
  also omit the role. Rendering a queued row with `role="verify monitor"` currently
  yields a blank MODEL and no role anywhere; a rider with `role="wait monitor"` only
  says `rider`; an attention member with `role="gate"` only shows its capacity reason.
- `src/sase/ace/tui/modals/_capacity_inspector_render.py:_detail_first` returns
  immediately for a role, assuming the heading already contains it. Only holder/zero
  callers supply it. Queued, rider, and member details say "no model — this turn runs a
  command" without identifying which role.

Add a KIND column to the queued CLI table (role when present, worker otherwise),
preserving its blank MODEL for non-LLM rows. Include the non-LLM role explicitly on
attention and rider lines; avoid duplicating zero-weight rows' existing kind. Ensure TUI
detail headings include the role exactly once for holders, zero-weight holders, riders,
queued rows, and group members. Keep inherited models suppressed, and keep an unknown
LLM's dim em dash / "model unknown" distinct from a non-LLM role. Ensure queued
unknown-model details also communicate that selection may change before admission.
Update the CLI truth-rule docs, which currently claim KIND always names the role, to
describe the actual output.

Add focused regression coverage in the CLI and inspector test modules using the real
renderers: queued verify monitor, rider wait monitor, attention gate, expanded group
member gate, and unknown LLM. Assert both the presence of the role and absence of an
inherited model, with no duplicated holder role. Preserve ordinary model, warning,
planned, dark/light, and narrow-column behavior.

## 2. Keep running-marker fallback model and provider together

In `src/sase/core/runner_slots/_machine_capacity.py:_model_facts`, an absent/blank meta
model falls back to `record.running.model`, but a nonempty meta provider wins over the
marker's provider. The lander reproduced:

```text
meta:    model absent, llm_provider=claude, reasoning_effort=xhigh
running: model=gemini-3.8-flash-high, llm_provider=agy
result:  model=gemini-3.8-flash-high, llm_provider=claude, effort=xhigh
```

This violates the approved fallback model/provider pair and suppresses the wrong
provider's effort. When the model comes from the running marker, take its recorded
provider too, then apply the honoured-effort guard. If that marker has no usable
provider, preserve unknown rather than borrowing a provider attached to an absent meta
model. Effort and alias still come from meta under the approved policy. A usable meta
model continues to use meta identity; an `@`-prefixed model remains unknown.

Correct
`tests/test_capacity_view_models.py: test_running_marker_fallback_keeps_meta_effort_and_alias`,
which currently requires the mixed provider. Add the cross-provider agy case above
(expected provider agy, effort None), unknown-marker-provider coverage, and assertions
through report JSON and capacity view. This is a thin source-selection display fix,
separate from `sase-1wf`'s deferred retry metadata writer work.

## 3. Make degraded report rendering safe and memory-only

`recorded_model_value_text` in `src/sase/llm_provider/model_label.py` calls
`provider_cli_status_color_map()` for providers other than Claude/Codex. That accessor
calls the lazy `_llm_metadata_payload()` cache, which discovers plugins when cold and
does not cache exceptions. The report builder catches registry failures, but the detail
formatter retries discovery and raises on the UI thread. The lander cleared that cache
and patched `_direct_llm_metadata_payload` to raise: an agy report/view built
successfully after two caught calls; formatting its detail attempted a third call and
raised `RuntimeError("registry unavailable")`.

Provide a memory-only display-color lookup with deterministic built-in/neutral
fallbacks. Populate its available plugin colors during the existing off-thread report
metadata work, and let capacity formatters/palette consumers read only the published
memory state. Do not merely catch the exception after rediscovering plugins in the
renderer. Reuse existing palette defaults and preserve healthy plugin hues; avoid
introducing a second mutable resolver or weakening the report rescan cadence. Keep the
shared rich label grammar and legacy `model_value_text` behavior intact.

Add regression coverage that builds a report when registry metadata fails and then
renders options and details for an agy or third-party model. Assert rendering works and
performs no additional registry discovery, config resolution, or filesystem reads. Also
cover a cold display lookup without a successful warmup, and successful off-thread
metadata preparation followed by memory-only rendering with plugin colors.

## 4. Verify the final combined behavior

Recheck changes since `9c3ca52d9b`, including the current base branch, and integrate
anything that intersects these fixes. Run focused model identity, capability/restart,
CLI, tooltip, and inspector tests. Run `just fix`, then `sase tool run check` (the
recorded `just check` gate). Do not run `just check-full`. Use `/sase_monitor` if the
check cannot finish inline; an actual failure must be handled before closeout.

Because detail output changes, follow the TUI snapshot policy: run targeted
`just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_capacity_inspector.py`
through the appropriate monitor when needed, inspect every updated/created golden and
the report, and confirm Agents-tab capacity goldens do not drift. Do not relax pixel
comparisons, raise timeouts, or treat a partial capture as complete evidence. Keep the
original source tests for fractional mark styling and honoured effort green.

## 5. Close sase-1wd in this coding turn

There is no later land agent for this tale. This final step is part of its required
scope and does not depend on this turn's future commit SHA, push, or CI result.

1. Re-read `sase-1wd`, all descendants and notes, and its linked plan through audited
   commands. Confirm the four phases remain closed and any new notes are handled. Reuse
   the verified audit and follow-up outcomes above; explicitly record what the new fixes
   and checks proved.
2. Run `sase bead epic-symbols sase-1wd`. Resolve every entry by wiring, privatizing,
   deleting, or a justified non-test pragma under the Symvision policy. Re-key an
   exemption only if a still-open later bead actually needs it. Do not leave entries
   keyed to this epic or its closed phases.
3. Close normally:
   `sase bead close sase-1wd --note "<source/commit and post-start integration audit; role, fallback pair, and degraded-render fixes; checks; sase-1wf and sase-1v2 follow-up outcomes; symbol scan>"`.
   If entries block closing, resolve them and retry. If phases remain incomplete,
   complete or reopen them. Never use `--force` merely to succeed or to advance a
   successful nested landing. Cancellation/supersession requires a deliberate
   non-success outcome with `--force --reason ... --resolution canceled|superseded`.
4. After closing, run `just symvision` and confirm the whitelist is clean. Use
   `/sase_repo` to open `plans` before modifying it; use its printed checkout path. Set
   **`status: done`** in the frontmatter of **`202612/capacity_row_models.md`**, the
   epic's original linked plan. Preserve other frontmatter and content.
5. Re-read `sase-1wd` with reason "Need the parent link". The verified link is absent,
   so no ancestor closeout is due. If it has changed, follow the user's parent rules:
   verify and normally close only an immediately parented phase, leaving its epic to its
   lander; for a directly parented plan, recheck descendants, notes, linked-plan
   readiness and post-child drift, retire its symbols, close normally, run symvision,
   mark its plan done, and repeat only through complete plan ancestors. At an incomplete
   or ambiguous parent, note the blocker there and report it.
6. Finish through `/sase_final`, declaring this repo and the modified plans checkout for
   host commit. Report the epic's closeout and verification truthfully.
