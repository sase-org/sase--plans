---
tier: tale
title: Finish research replay history fixes and land sase-205.3 / sase-205
goal:
  Fix the four remaining research replay history and relationship retention gaps, add
  regression tests, and close epics sase-205.3 and sase-205.
size: small
proposed_by: bbugyi200.athena.sase-205.3.land
proposed_with: agy/gemini-4-neon-high
bead: sase-205.3
status: done
---

- **PARENT:**
  [202612/finish_research_publication_recovery.md](https://github.com/sase-org/sase--plans/blob/main/202612/finish_research_publication_recovery.md)
- **BEAD:**
  [sase-205.3](https://github.com/sase-org/sase--beads/blob/main/pages/sase-205/sase-205.3.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-205.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-205.3.land.md)
- **COMMITS:**
  - [c485956](https://github.com/sase-org/sase/commit/c48595640e3353ac2cae101f2aaf8bf54c97ddd0)
    — fix(agents-sync): fix research replay relationship retention and layout guards

# Finish research replay history fixes and land sase-205.3 / sase-205

## Context

The landing audit of epic `sase-205.3`
(`plan:202612/finish_research_publication_recovery.md`, child of `sase-205` /
`plan:202612/fix_research_agent_pages.md`) verified that all three phases
(`sase-205.3.1`, `sase-205.3.2`, `sase-205.3.3`) landed cleanly for Transaction and
Linked, 179 focused `agents_sync` tests pass, `just docs-lint` passes, follow-up triage
is complete (recorded on `sase-205.3`), and post-start master commits introduce no
`agents_sync` conflicts.

Synthetic probes on `9e752ed1b6` reproduced four remaining History-phase
(`sase-205.3.2`) defects against `plan:202612/finish_research_publication_recovery.md`.
This tale fixes only those four defects, adds regression tests, and finishes closing
`sase-205.3` and its parent epic `sase-205`.

Respect `decisions:agents-sync-publish-only`, `decisions:rust-core-required`,
`decisions:global-install-is-human-only`, `decisions:guarded-recipes`, and
`decisions:check-full-is-explicit`. Keep all work under `src/sase/agents_sync/` and
`tests/agents_sync/` using temporary repositories and local bare remotes; do not touch
live sidecar data or run `just check-full`.

## Implementation Steps

### 1. Preserve relationship target owners through replay backup, merge, and rebuild

- In `src/sase/agents_sync/inventory_models.py`, add an optional
  `target_owner: AgentOwnerIdentity | None = None` field to `InventoryRelationship`
  (preserving backward compatibility for existing callers that omit it).
- In `src/sase/agents_sync/_publication_replay_recovery_apply.py`:
  - Update `_relationships_for` to populate `target_owner=target.owner` when converting
    `V2HoodSnapshot` relationships into `InventoryRelationship`.
  - Update `_merge_relationship_rows` to key and preserve `target_owner`, refusing with
    `AgentsSyncFormatError` if live and preserved copies disagree on `target_owner` for
    the same `(kind, target_kind, target)` edge (while allowing `None` on one side to
    take the known owner from the other).
- In `src/sase/agents_sync/_publication_snapshot_containers.py`:
  - In `_retain_unresolved_fallback`, when emitting an unresolved optional `global_name`
    relationship without a previous match, use `relation.target_owner or owner` instead
    of unconditionally stamping the snapshot's own `owner`.
  - When matching a `previous_relation` for `global_name`, also ensure `target_owner` is
    consistent if `relation.target_owner` is specified.

### 2. Fix `build_relationships` target coverage scoping and withheld-target safety

In `src/sase/agents_sync/_publication_snapshot_containers.py`:

- Scope `covered_targets` to `(source_run_id, kind, target_id_or_global)` instead of a
  flat `set[str]` so resolving e.g. `(run_a, "parent", target)` never suppresses
  `(run_a, "wait", target)` or another run's edge to `target`. Update
  `_retain_unresolved_fallback` accordingly.
- Move the `for kind, source_run_id in sorted(timestamp_misses):` loop **outside**
  `for run in current:` (it currently runs once per run in `current`).
- Inside the `timestamp_misses` fallback loop, guard retained `previous_relation` rows
  with `_target_is_retained(previous_relation, inside_ids)` so a timestamp miss never
  re-emits a `source_run_id` edge whose target is no longer present in `inside_ids`
  (e.g. withheld during refresh), which otherwise fails Rust `validate_snapshot`.

### 3. Fail closed on unreadable `ls-tree`-listed blobs in replay layout checks

- In `src/sase/agents_sync/_publication_replay_recovery_backup.py` inside
  `_research_layout_divergences`, when `git show @{upstream}:<raw_path>` returns `None`
  for a snapshot blob that `ls-tree` listed, return an error diagnostic (e.g.
  `f"{parts[5]}: could not read listed upstream research snapshot {raw_path!r}; refusing ambiguous mixed-layout replay"`)
  instead of silently executing `continue`.
- In `src/sase/agents_sync/_publication_replay_recovery_support.py` inside
  `read_merge_base_runs`, track the research hoods returned by
  `_revision_research_hoods(repo, owner, merge_base, git_runner)` separately from
  explicitly requested `hoods`. If `_git_blob_bytes` returns `None` for any hood that
  was explicitly listed by `ls-tree` at `merge_base`, raise `AgentsSyncFormatError`
  naming the unreadable listed snapshot instead of silently executing `continue`. (Hoods
  from `hoods` that were not present at `merge_base` may still legitimately return
  `None`.)

### 4. Recheck research layout on every integration pass (including rejected-push retry) and scan live research shards for dotted selections

In `src/sase/agents_sync/_publication_replay_recovery_apply.py`:

- In `_replay_export_pass`:
  - Replace `if "research" in live_hoods:` with
    `if any(sharded_hood_root(hood) == "research" for hood in live_hoods):` so dotted
    research selections (e.g. `("research.alpha",)`) also inspect live `research` and
    sibling `research.*` snapshots in `repo`.
  - Before merging and planning, whenever any hood in `hoods` has
    `sharded_hood_root(hood) == "research"`, recheck research layout divergences between
    the preserved backup snapshots under `backup_root / PRESERVED_DIR` and the live
    research snapshots on disk in `repo` (reusing the duplicate/moved `global_name` and
    `source_run_id` checks from `_publication_replay_recovery_backup.py`, plus failing
    on corrupt/unreadable snapshots). If any divergence is found, raise
    `AgentsSyncFormatError` with the actionable diagnostics. Because
    `sync_project_locked` invokes `integrate_export_pass` on both the initial pass and
    the retry pass after a rejected push (and on resumed replay), this protects all
    three paths.

### 5. Add regression tests and run verification

- In `tests/agents_sync/test_publication_relationship_retention.py`, add tests covering:
  - A run that resolves `parent` to target `X` while also retaining a `wait` edge to `X`
    (verifying `covered_targets` does not leak across relationship kinds or runs).
  - A timestamp-only refresh where the previously resolved `source_run_id` target is no
    longer in `inside_ids` (e.g. withheld), confirming the rebuilt snapshot passes Rust
    `validate_snapshot`.
  - Preserving a cross-owner external `global_name` relationship target's explicit
    `owner` (e.g. `bob/apollo` on an `alice/athena` snapshot) and confirming the rebuilt
    snapshot passes Rust `validate_snapshot`.
- In `tests/agents_sync/test_publication_replay_recovery.py`, add tests covering:
  - End-to-end replay recovery of a preserved snapshot containing a cross-owner external
    `global_name` relationship (`bob.apollo.*` with `owner=bob/apollo`), verifying the
    published snapshot retains `bob/apollo` and passes `load_validated_publication`.
  - Conflicting `target_owner` in `_merge_relationship_rows` raising
    `AgentsSyncFormatError`.
  - Failed read of an `ls-tree`-listed upstream blob in `_research_layout_divergences`
    and a failed read of an `ls-tree`-listed merge-base blob in `read_merge_base_runs`,
    confirming both fail closed rather than treating the layout as empty.
  - Real push rejection (`non-fast-forward`) during
    `recover_stale_replay(..., apply=True)` where a competing peer pushes a moved
    research run between the initial reset and push, confirming the retry integration
    pass detects the upstream layout change, refuses the replay, keeps the verified
    backup intact, and does not mark progress `complete`.
- Run focused tests:
  `.venv/bin/pytest tests/agents_sync/test_publication_relationship_retention.py tests/agents_sync/test_publication_replay_recovery.py -q`
- Run `just fmt` (or `just fix` if needed), then run `sase tool run check` and confirm
  it passes cleanly (remember `decisions:check-full-is-explicit` — do NOT run
  `just check-full`).

### 6. Close epic `sase-205.3` and land parent epic `sase-205`

Execute this closeout in the same turn right after `sase tool run check` passes (do not
wait on commit SHA, push, or CI):

1. Check `sase bead epic-symbols sase-205.3` and resolve or re-key any entries
   (expected: none).
2. Close `sase-205.3` normally (never use `--force`):
   `sase bead close sase-205.3 --note "<concrete summary of the 4 History fixes, regression tests, and sase tool run check result>"`
3. Run `just symvision` to confirm the whitelist is clean.
4. Set `status: done` in the YAML frontmatter of `sase-205.3`'s plan file (the
   `EPIC PLAN` path printed by
   `sase bead read sase-205.3 -r "Locate plan file to mark done"`).
5. Inspect parent epic `sase-205` with
   `sase bead read sase-205 -r "Recheck parent epic after sase-205.3 close"`:
   - Confirm all descendants (`sase-205.1`, `sase-205.2`, `sase-205.3`) are closed
     `done`.
   - Confirm `sase-205`'s previous landing notes (`#1`, `#2`, `#3`) and linked plan
     (`plan:202612/fix_research_agent_pages.md`) have no remaining unaddressed blockers
     and no new post-child drift on master since `9e752ed1b6` conflicts with
     `agents_sync`.
   - Check `sase bead epic-symbols sase-205` and resolve or re-key any entries
     (expected: none).
   - Close `sase-205` normally (never use `--force`):
     `sase bead close sase-205 --note "<summary confirming sase-205.1/.2/.3 done, all landing blockers from sase-205 note #2 resolved, follow-ups triaged, and no post-child drift>"`
   - Run `just symvision` to confirm the whitelist is clean.
   - Set `status: done` in the YAML frontmatter of `sase-205`'s plan file (the `PLAN`
     path printed by `sase bead read sase-205`).
   - `sase-205` has no `parent_bead`, so epic landing is complete.
