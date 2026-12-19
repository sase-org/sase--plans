---
tier: tale
title: Finish tale coder review and land sase-204
goal:
  Make the displayed coder match what approval can launch, validate legacy approvals,
  and close sase-204 with regression coverage.
size: medium
proposed_by: bbugyi200.athena.sase-204.land
proposed_with: codex/gpt-6.3-astra
bead: sase-204
status: done
---

- **BEAD:**
  [sase-204](https://github.com/sase-org/sase--beads/blob/main/pages/sase-204/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-204.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.land.md)
- **COMMITS:**
  - [3cf35ac](https://github.com/sase-org/sase/commit/3cf35ac9b51e2e783de3286c261d9d495335784f)
    — fix(plan): refresh tale coder model on toggle and align approval previews

# Finish tale coder review and land sase-204

You are the final coding agent for this landing. There is no later land agent. Complete
the closeout below in this turn.

## Verified scope

The lander read the epic and all four closed phases, checked their notes and commits,
and reviewed the 35 other commits from the first phase through master at `de0713e3a0`.
Routing (`cb4234bd8e`), validation (`a99006db9e`), review displays (`1a7b6da530`), and
guidance (`6bc596313d`) are present. Both requested updates to the plan skill and sizes
memory are in place. Leave memory and skills unchanged. The legend work in sase-208
already extended the land-model guard and display rows to both multi-phase tiers.

Preserve the existing order of custom prompt model, explicit approval model excluding
`worker`, authored tale model, then size alias. Keep tale sizes limited to xsmall, small
and medium. Reuse the existing Rust-backed validator and route helpers. The relevant
constraints are `decisions:rust-core-required`, `decisions:size-alias-effort-ladder`,
`decisions:escalation-floors`, `decisions:below-floor-strands-escalate` and
`decisions:corpus-before-mechanism`. No new gating, alias policy or escalation changes
are needed.

The two focused pytest runs passed (293 and 201 tests, with one common schema test).
Direct probes found the gaps below. Keep the scope to review, preflight and their tests.
In particular, do not change the option protocol or implement a new cross-tier
operation.

## Remaining work

1. **Refresh the verdict after changing the selection.** A mounted `PlanApprovalModal`
   with a valid tale and `model: claude/opus@xhigh` shows “→ coder + commit · model
   claude/opus@xhigh”. Pressing Space on Launch coder leaves that exact text on screen
   even though `selected_option_ids(0)` becomes `("commit",)`. The formatter handles
   this state, but `GateBranchControls.toggle_option` updates only the controls. In
   `src/sase/ace/tui/modals/`, notify the owning plan modal of selection changes at the
   shared keyboard/button path. Refresh the verdict and invalidate the cached Enter
   badge so the footer agrees, including when there are no decisions. Keep generic gates
   and epic/legend review behavior intact. Use the existing content-keyed coder route on
   toggles. Avoid file reads and revalidation on keypress, including through the newer
   research/footer logic for path-only modals. Keep edits via `render_reviewed_content`
   immediately visible. Read the ACE, TUI and TUI performance notes before edits.
2. **Align pending CLI previews with execution.** In
   `src/sase/main/plan_approve_pending.py` and `plan_approve_render.py`, derive coder
   visibility from the effective selection and transport. For real neutral
   `EpicApproval` bundles, `-k approve -m sonnet -n` currently prints a sonnet coder
   even though execution sends only epic launch inputs. With `-k tale` the same bundle
   previews a coder but execution refuses with `unsupported_action`. Distinguish neutral
   and legacy requests with `resolve_action_bundle`. Reuse the bundle tier and
   `plan_approval_selection_for_choice` rules used by `_plan_approval_response.py`.
   Report unsupported selections before promising a launch and omit invalid downgrade
   hints for those bundles. Avoid coder claims for commit-only and multi-phase
   approvals. Preserve decision-card handling, supported legacy and direct downgrades
   (land model stripped, default `@medium`, picker allowed), and existing launch
   permissions. Keep this a preview correction. Do not broaden gate capabilities. Update
   the neutral epic dry-run expectation in `tests/test_plan_model_validation.py` to
   assert parity with execution and keep coverage of a supported downgrade.
3. **Close the legacy validation gap.** In `src/sase/plan_approval_actions.py`, a legacy
   `plan_request.json` with a tale containing `model: "@missing"` reaches
   `prepare_plan_terminal_response` even though the dry run rejects it. In
   `_execute_legacy_plan_approval_response`, check the resolved response's action and
   run-coder flag. Apply `preflight_tale_plan_model` with the effective overrides before
   any approval metadata, archive or response writes for a tale coder. Use the same
   `invalid_model` error and rescue guidance as neutral gates. Prove refusal leaves the
   request pending and that commit-only, picker and custom prompt rescues still work.
   Preserve historical archived-mode checks.
4. **Supply phase 3's missing tests.** That commit contained no tests. Use the current
   fixtures and assert actual output, including the mounted widget after events.
   - Cover the tale size/model and epic land-model rows in `tests/test_plan_display.py`
     and `tests/main/test_plan_show_render.py`. Confirm show JSON stays at version 1
     with model in raw frontmatter.
   - Exercise the plan and picker labels with effort in
     `tests/test_approve_options_modal_model.py`. Check “Plan model — CLAUDE(opus) @
     xhigh”, “CLAUDE(opus) @ xhigh” and the size-only default.
   - In the plan modal or verdict tests, check explicit and size-derived routes,
     toggling off and back on by keyboard and button, editing the model, and unchanged
     read and validation counts on toggles. Verify with and without decisions.
   - With the pending gate fixtures and `tests/test_plan_approve_render_gate.py`, assert
     the dry-run coder line for a plan model, an override and a custom prompt
     (`%model:custom`), plus the multi-phase and commit-only cases above. Check that
     previews do not persist a response or launch anything.

## Verify and finish the landing

Use isolated gate fixtures and intercept launch and persistence when checking preview
parity. Run focused tests for the changed paths and the existing routing, approval and
legend tests. Run
`just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_plan_gate.py`.
The lander confirmed reproducible drift in `plan_gate_frontmatter_120x40.png` from the
new “· model @small” suffix. Inspect the report and every changed group, resolve skipped
affected cases, and rerun the same selectors with `--check`. Run `sase tool run check`
(the wrapped `just check`) for file changes per `decisions:guarded-recipes` and
`decisions:check-full-is-explicit`. Do not run `just check-full`.

Finish these steps with the final edits still in the working tree. Do not wait for this
work's commit, SHA, push or CI. Host completion owns committing the changes under
`decisions:handoffs-end-through-host-completion`.

1. Recheck `sase bead read sase-204 -r "Verify phase status and landing notes"` and any
   drift after `de0713e3a0`. All four phases resolved done with commits, no NO COMMIT
   notes. Follow-up triage is recorded on the epic. Run
   `sase bead epic-symbols sase-204` and resolve any entries or re-key only to a later
   open bead that still needs them. The lander found none.
2. Close normally with `sase bead close sase-204 --note "<verification>"`. Replace the
   placeholder with the actual results of the phase and integration review, approval and
   UI fixes, tests and screenshot checks. Include both triage outcomes. Decline
   sase-204.3 note #2 and sase-204.4 note #1 as duplicate reports of the already fixed
   legend schema assertion, tracked on sase-208 note #1, fixed by sase-208.3 in
   `938e144088` and passing on master. No task or +1 was needed. If refused, address
   named exemptions or incomplete work and retry normally. Never force a successful
   close.
3. After close run `just symvision` and confirm it is clean. Run
   `sase repo open plans -r "Mark sase-204's linked plan done"` through the repo skill,
   use
   `sase artifact read plan:202612/tale_explicit_model_routing.md "Check the linked epic plan before marking it done"`
   for context, and set only the epic plan's frontmatter `status: done` in
   `202612/tale_explicit_model_routing.md` under the returned checkout. Verify the
   change. Recheck `sase bead read sase-204 -r "Need the parent link"`. This is a
   top-level epic with no parent. Finish through `/sase_final` with the primary and
   plans changes in the same turn.
