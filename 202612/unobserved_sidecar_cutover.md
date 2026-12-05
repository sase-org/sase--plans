---
tier: tale
title: Uncloned sidecars must not fake a partial artifact-link cutover
goal:
  Plans with `links:` propose from any workspace, doctor stops reporting a false
  incomplete cutover, and the research planner never blocks on its lineage link.
size: medium
proposed_by: bbugyi200.athena.1k5.f0
proposed_with: claude/opus
create_time: 2026-12-05 13:10:09
status: wip
---

# Uncloned Sidecars Must Not Fake A Partial Artifact-Link Cutover

## Why

On apollo, the `#research_swarm(plan=true)` planner `research.7y.plan` (project bob-cli)
did its job up to proposal: it read the lead's report, verified it against three repos,
and wrote and validated an 11-phase epic. Then `sase plan propose` refused it twice:

```text
Error: artifact-link cutover is incomplete; resume with
`sase artifact link import-indexes --apply fleet-capable-65bfe92269a7`.
Affected roles: plans, research. artifact-link cutover markers are partial
```

The planner then raised a questions gate offering to apply a fleet-fencing cutover.
Meanwhile the manual follow-up `research.7y.final.w0` (same report, same minute, plain
`#plan`) proposed fine.

Root cause, verified on apollo:

- The only material difference is that the planner's plan carried the `#research/plan`
  lineage entry `links: [{ref: research:…, relation: derives-from}]`; w0's plan had no
  `links:`. With `links:`, `sase plan propose` (`src/sase/main/plan_propose_handler.py`)
  calls `publish_plan_artifact_link_inlet` (`src/sase/sdd/artifact_link_inlet.py`),
  which loads existing rows through the **workspace** link store: `load_artifact_rows()`
  → `_legacy_indexes_imported()` → `artifact_link_indexes_imported()` →
  `inspect_artifact_link_cutover_markers()`, which raises on state `incomplete`.
- The cutover is not incomplete. The workspace store's research root
  (`<workspace>/sase/repos/research`) is an on-demand sidecar that was never cloned in
  the planner's workspace. The Python adapter still passes
  `{"role": "research", "marker": None}` for it, and sase-core's
  `artifact_link_cutover_read_state` reads "plans has a marker, research has none" as
  `partial`. The same inspection in a bob-cli workspace that has research cloned returns
  `imported`, and the hidden machine clones
  (`~/.sase/projects/<key>/repos/{plans,research}`) return `imported`. w0 happened to
  have research cloned because it ran `sase repo open research`.
- It is systemic, not apollo-specific: a sase workspace on athena without a research
  clone also inspects as `incomplete`/`partial` for `gh_sase-org__sase`. `sase doctor`
  in such a workspace reports `project.artifact_link_cutover` as ERROR and tells the
  user to run the fleet-fencing apply.

Secondary defects found along the way:

- `sase artifact link import-indexes` preview always prints
  `state: preview only; rerun with --apply <token>`, even when the machine store is
  already `imported` (apollo's is). `import_artifact_link_indexes(apply=False)` never
  computes progress, so the error's "resume" command invites a fleet-fencing apply that
  has nothing to do.
- `sase doctor -j` renders `next_steps` one character per item for four checks in
  `src/sase/doctor/checks_artifact_links.py` (lines ~127, ~344, ~366, ~386): each is a
  parenthesized string, not a one-item tuple, and `DiagnosticCheck.__post_init__`
  (`src/sase/diagnostics/models.py`) iterates it.
- `#research/plan` step 8 (sase-research-artifacts plugin) drops the lineage link only
  when "the label cannot be resolved", so any other link-store failure blocks the whole
  plan over an optional link.

## Goals

1. An uncloned document sidecar root is **unobserved**, never "marker missing". The
   cutover state reduces only observed roles.
2. An unobserved role proves nothing: it is never deletion authority, never legacy
   truth, and never silently created.
3. Doctor and `import-indexes` stop inviting users to apply an already-applied cutover.
4. The research planner never lets its optional lineage link block a plan.

## Design

### 1. Observed roots in cutover inspection

File: `src/sase/sdd/_artifact_link_cutover_state.py`.

- In `inspect_artifact_link_cutover_markers`, treat a role whose resolved root is not a
  directory as unobserved: omit it from the observations passed to
  `artifact_link_cutover_read_state`, and record it on a new
  `_ArtifactLinkCutoverInspection.unobserved_roles: tuple[str, ...]` (sorted role names
  such as `research`).
- A root that exists without a marker is still observed and still produces `incomplete`
  with today's message, so fail-closed behavior is unchanged. Inconsistent markers are
  also unchanged. If every root is unobserved, the state is `none` (the Rust reducer
  already returns `none` for an empty observation list).
- Keep sase-core's `artifact_link_cutover_read_state` as the only reducer. The adapter
  just stops inventing an observation for a directory it could not read
  (decisions:rust-core-required). Rejected alternative: a `materialized` flag on
  `ArtifactLinkCutoverReadRootWire`. That struct is `deny_unknown_fields`, so the flag
  would force a coordinated sase-core release and a `sase-core-rs` window bump for a
  filesystem fact the core never observes itself.

### 2. Unobserved roles prove nothing

- `ArtifactLinkStoreCoreMixin._sidecar_truth_was_consulted`
  (`src/sase/sdd/_artifact_link_store_core.py`): in the `inspection.imported` branch,
  count an endpoint only when its sidecar root is a directory. A prior aggregate row
  whose endpoints are all unobserved is then not proven deleted, so aggregate rebuilds
  through a workspace store keep it. Today these paths raise, which is fail-closed; this
  change must stay fail-safe once they return.
- Audit every remaining site that could treat an unobserved root as authority or create
  it: `sidecar_root_for(...)` in `_artifact_link_store_core.py` (~45, ~87, ~91),
  `_artifact_link_store_rows.py` (~209), `_artifact_link_store_sidecar.py` (~38, ~73),
  `_artifact_link_outbox_drain.py` (~441), and `artifact_cli/_link_health_tables.py`
  (~125); plus the `artifact_link_indexes_imported` /
  `legacy_artifact_link_writes_fenced` callers in `_artifact_link_store_rows.py`,
  `_artifact_link_renames.py`, `_artifact_link_store_reconcile.py`, and
  `agents_sync/referenced_by_events.py`. Reads from an unobserved root contribute no
  rows and no proof. Any legacy `links/` write that would create a missing root must
  fail with a clear error naming `sase repo open <role>`, never create a non-clone
  directory.
- Machine writes keep going to the hidden host-owned clones
  (decisions:machine-link-writes-off-primary); nothing here changes the write lane.

### 3. Doctor and import surfaces

- Doctor `_check_artifact_link_cutover` (`src/sase/doctor/checks_artifact_links.py`):
  add `unobserved_roles` to `data`. When the state is OK and some roles are unobserved,
  say so in the summary, for example
  `artifact-link event store is imported (not cloned here: research)`.
- Change the four parenthesized-string `next_steps=(...)` in that file to one-item
  tuples. Also make `DiagnosticCheck.__post_init__` wrap a bare `str` passed as
  `details` or `next_steps` into a one-item tuple, so this can't recur anywhere.
- `import_artifact_link_indexes(apply=False)`
  (`src/sase/sdd/_artifact_link_import_apply.py`): compute `_import_progress` read-only.
  When the phase is `complete`, return `already_imported=True`, and have `_print_report`
  (`src/sase/artifact_cli/link_import.py`) print
  `state: already imported; nothing to apply` instead of the `--apply` invitation. Every
  other phase, and `--apply` itself, stays as it is today.
- `_frozen_roles_from_marker` (`src/sase/sdd/_artifact_link_import_plan.py`): when a
  marker role's root is not a directory, raise
  `artifact-link import needs every document sidecar cloned; <role> is not cloned at <root>`
  instead of the misleading "legacy links/ tree changed after import" error.

### 4. `#research/plan` lineage fallback (sase-research-artifacts)

Open the plugin with `sase repo open sase-research-artifacts` and read its `AGENTS.md`
first.

- `src/sase_research_artifacts/xprompts/research_plan.md` step 8: replace "If proposal
  rejects the link because the label cannot be resolved, remove it; the audited read
  already records a `read` link." with wording to this effect:

  > The link is optional lineage. If `sase plan propose` fails because of the `links:`
  > entry or the artifact-link store for any reason, such as an unresolvable label or a
  > cutover or other link-store error, delete the `links:` entry, name the report's
  > `research:` label in the plan body instead, revalidate, and propose again. The
  > audited read already records a `read` link. Never run, or offer the user,
  > artifact-link repair or migration commands such as
  > `sase artifact link import-indexes`.

- `tests/test_macro_loading.py`: extend the `#research/plan` assertions to pin the
  broadened fallback, for example the "for any reason" clause and the `import-indexes`
  prohibition.
- `docs/macros.md` (`#research/plan` section): after "adds a `derives-from` link to the
  report", add that it drops the link rather than block the plan when proposal refuses
  it. Grep the plugin README for the same sentence and keep it in sync.

## Tests (sase)

Reuse `tests/sdd/_artifact_link_store_helpers.py` fixtures where possible.

- Cutover state (extend `tests/sdd/test_artifact_link_event_store_core.py`, or add a
  focused `tests/sdd/test_artifact_link_cutover_unobserved.py`):
  - plans root with an imported marker and research root path absent → `imported`,
    `unobserved_roles == ("research",)`, and `artifact_link_indexes_imported(...)`
    returns `True` without raising;
  - research root present (git init) without a marker → still `incomplete` with
    `artifact-link cutover markers are partial`;
  - both roots absent → `none`.
- Authority: through a workspace store whose research root is unobserved, an aggregate
  rebuild or reconcile pass keeps a prior aggregate row whose endpoints are
  research-only (extend `tests/sdd/test_artifact_link_store_reconcile_preview.py` or the
  aggregate tests).
- Plan inlet: `publish_plan_artifact_link_inlet` with a `derives-from` entry targeting a
  `research:` ref succeeds when the workspace store's plans root is imported and its
  research root is absent. Pass an explicit `publication_store` the way existing inlet
  tests do (`tests/test_plan_command_handler_metadata.py`,
  `tests/sdd/test_artifact_link_event_acceptance_mutation_paths.py`).
- Doctor (`tests/doctor/test_checks_artifact_links.py`): the cutover check with an
  unobserved research root is OK and reports `unobserved_roles`; incomplete and invalid
  `next_steps` serialize as whole sentences; a `DiagnosticCheck` built with a
  bare-string `next_steps` yields a one-item tuple.
- Import (`tests/sdd/test_artifact_link_import_indexes.py`,
  `tests/main/test_artifact_cli_link_import.py`): previewing an already-imported store
  reports `already_imported` and prints `state: already imported`; a marker role whose
  root is absent raises the new "not cloned" error.

## Verification

- sase: `sase tool run check` from the sase workspace root (the guarded `just check`;
  never `just check-full`).
- Plugin: `sase tool run check` from the opened plugin root, plus its wheel contract
  test only if packaging changed (it should not).

## Out Of Scope

- Running `sase artifact link import-indexes --apply` on any machine. Apollo's and
  athena's machine clones are already `imported`; there is nothing to apply.
- Changing `sase plan propose` so it proposes without links on inlet failure. Real link
  errors should still stop the author.
- Any sase-core change.
- Making `#research/plan` open the research sidecar. Part 1 removes the need.
- Answering `research.7y.plan`'s pending questions gate on apollo. That is the user's
  call.

## Commits

- sase: `fix(artifact-links): treat uncloned sidecars as unobserved in cutover checks`
- sase-research-artifacts:
  `fix(research): never block a plan on its optional lineage link`
