---
tier: tale
title: Finish the Gemini picker snapshot and land sase-1zt
goal:
  Verify the Carbon picker and accurate routing docs, then close sase-1zt and mark its
  plan done.
size: small
proposed_by: bbugyi200.athena.sase-1zt.land
proposed_with: codex/gpt-6.3-astra
bead: sase-1zt
status: done
---

- **PARENT:**
  [202612/gem_over_grok.md](https://github.com/sase-org/sase--plans/blob/main/202612/gem_over_grok.md)
- **BEAD:**
  [sase-1zt](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1zt/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1zt.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zt.land.md)
- **COMMITS:**
  - [205c40c](https://github.com/sase-org/sase/commit/205c40cfd7fd9f5168e0e70a9a18a535687ac32d)
    — fix(visual): repair Gemini picker snapshot and correct routing docs

# Finish the Gemini picker snapshot and land sase-1zt

The four phases of sase-1zt are closed. The lander verified the balanced routes on SASE
`176c51a874`, plugin `b9aecfc` and chezmoi `48a5a91a`. The integrated host passed
`just check` in run `7b4f4104b7bff3668f3854e2fdfbdcd2`. Later master commits through
`f874800ce8` concern agent URLs and Statistics views. The managed trial is live on
Athena. This tale owns the remaining regression, reference corrections and final close.
Keep the approved `balanced` and `observe` choices. Leave routing, memory, long size
names and the separate explicit-effort guard task `sase-1zx` alone.

## Repair the picker test

Read `ace.md`, `tui.md`, `tui_screenshot.md`, `tui_perf.md`, `docs_writing.md` and
`lint_and_test.md` through `/sase_memory_read`. In
`tests/ace/tui/visual/test_ace_png_snapshots_model_picker_usage.py`,
`test_model_picker_usage_hints_png_snapshot` filters on `opus` and waits for
`28 models`. The header counts the entire AGY catalog. Commit `52d2b9b3ad` added three
Carbon slugs, so the actual SVG says `31 models`. The comparison commit in sase-1zt.2
note 2 already includes Carbon.

Wait for the filtered fixture's visible `6% left · Opus week` usage hint using the
existing SVG helper, then keep the visual idle wait. Verify the filter and hint are
actually visible. Keep the real catalog and normal timeout. Refresh
`model_picker_usage_hints_120x40.png` with the targeted recipe below. Inspect the
manifest and image diff. Expect the AGY count change while retaining the Opus results
and capacity warning. Investigate any other change before accepting it.

```sh
just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_model_picker_usage.py
just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_model_picker_usage.py
TZ=UTC just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_model_picker_usage.py
```

Require both checks to match with no skipped or unstable captures. The model panel
effort picker and agent list already matched on the integrated tree.

## Correct the reference and verify

In `docs/reference/providers/models.md`, fix the entitlement summary near line 463 and
the size-routing paragraph near line 701. Hydrogen has no access advisory. Neon and
Carbon have paid access conditions, while Argon and 3.8 Flash are Enterprise-only. Where
the prose describes replaced models, Hydrogen replaced Flash on `@xsmall` and Grok on
`@small` and `@medium`. Correct the implicit `@xlarge` example in
`docs/reference/tui/launch-control-overrides.md` and the override explanation in
`docs/reference/providers/routing.md`. Equally eligible Opus and Neon rotate, with Astra
as last resort when neither primary can serve. An override suspends the whole selector.
Link to the existing generated defaults. Keep the generated tables, illustrative custom
selectors and historical decisions intact.

Run `just fix`, inspect the diff, run `just model-policy-check` and use
`sase tool run check` for `just check` under `decisions:guarded-recipes` and
`decisions:check-full-is-explicit`. Use the existing
`decisions:size-alias-effort-ladder` policy. Check for routing changes since the
lander's review. Resolve any epic-caused regression before closing.

## Close sase-1zt in this turn

You are the last worker. Read `sase_beads.md` and `sase_artifacts.md` through
`/sase_memory_read`, then run
`sase bead read sase-1zt -r "Need landing notes, linked plan and parent"` and
`sase artifact read plan:202612/gem_over_grok.md "Verify original epic before close"`.
Confirm all four phases still have resolution done. Run
`sase bead epic-symbols sase-1zt`. The lander found none. Resolve every new entry per
`symvision.md` or re-key it only when a specific open later bead still needs it. Recheck
until empty.

Run `sase bead close sase-1zt --note "<verification>"` with the actual verification.
Include the balanced pool and escalation review, intervening admission and agy
completion changes, current drift review, snapshot repair, docs and check results, and
all three triage outcomes. The explicit guard from sase-1zt.2 is ready as `sase-1zx`.
Its picker proposal was repaired here as epic work. The sase-1zt.4 merged expansion
passed on the updated host and plugin, including the Claude-disabled Carbon path, so no
separate rerun task is needed. Resolve any refusal at its source. Never use `--force`
merely to make the close succeed or to advance a successful nested landing.

After closing run `just symvision`. Use `/sase_repo` to run
`sase repo open plans -r "Mark the verified Gemini routing epic done"` and set
`status: done` in the frontmatter of `202612/gem_over_grok.md` in the printed checkout,
preserving all other fields. Verify the status change and run
`sase bead read sase-1zt -r "Need the parent link"`. This is a root epic with no parent.
Finish through `/sase_final` in the same turn per
`decisions:handoffs-end-through-host-completion`. Close before host finalization without
waiting for this work's commit, push or CI.
