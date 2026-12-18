---
tier: epic
title: Restore research swarm agent pages in the agents sidecar
goal: 'Research swarm agent pages publish reliably into per-swarm shards without exceeding
  snapshot size limits, foreign snapshot format errors cannot retire unrelated local
  outbox rows, legacy monolithic research hoods split losslessly and atomically, and
  full sync publishes eligible queued linked-scope research swarms.

  '
phases:
- id: guards
  title: Snapshot size guards, repository error scoping, and atomic deletions
  depends_on: []
  size: medium
  description: 'guards: add a 16 MiB legacy snapshot read cap, enforce a 4 MiB pre-write
    guard across snapshot writers, report shared validation failures without charging
    queued hoods, and support rollback-safe file deletions in atomic payload application.'
- id: sharding
  title: Per-swarm research sharding, legacy split migration, and linked-scope sync
  depends_on:
  - guards
  size: medium
  description: 'sharding: map research.* runs to per-swarm research.<slug> publication
    hoods, normalize legacy outbox rows, split owner-local legacy snapshots safely
    on full and targeted publish, handle replay and linked requests, and verify migration
    and recovery with tests and docs.'
proposed_by: bbugyi200.athena.1o9
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-18 08:55:33
status: done
bead_id: sase-205
---

- **PROMPT:** [prompts/202612/fix_research_agent_pages.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/fix_research_agent_pages.md)
- **BEAD:** [sase-205](https://github.com/sase-org/sase--beads/blob/main/pages/sase-205/README.md)

# Fix research swarm agent page publication

## What failed

Research pages are intended to publish. In
`src/sase/agents_sync/_commit_publication_queue.py`, a commit in a recognized
non-primary checkout, including a research sidecar, requests `scope="linked"`. The run
or session page is required even when there is no primary revision to match. Deferred
prompts and publication protection still have to pass. There is no research exclusion.
The example to recover is `agents/bbugyi200.apollo.research.9o.final/README.md` in
`bobs-org/bob-cli--agents`.

1. **All swarms share one snapshot.** Publication uses `agent_local_hood`, so every
   `research.<slug>.<role>` joins `research`. On 2026-12-03 at 20:24:08 UTC,
   `2b1a20dcc7` grew Apollo's snapshot from 4,184,075 bytes at `48e66b0ca2` to
   **4,199,925 bytes**, 5,621 over the 4 MiB cap. The commit changed 1,766 files,
   including 1,635 agent READMEs. Neighbor rosters depend on the whole snapshot. Apollo
   already had 1,653 structural ancestors against the 2,048 limit. Raising only the byte
   cap would leave the count limits and repeated rendering cost.
2. **Writers could push unreadable snapshots.** Both planners and digest repair
   serialize snapshots without a byte guard. The planners validate in-memory overrides,
   bypassing the disk decoder. The next uncached read on either owner fails with
   `hood snapshot exceeds the byte limit`. A roster cache hit can skip decoding, so a
   successful warm pass alone does not establish readability.
3. **The queue blamed the selected hood.** `prepare_publications` nominates every
   `AgentsSyncFormatError` for retirement. `update_agent_publications` retires on a
   matching repeat. The preceding investigation reported 631+ retired rows in more than
   70 Athena hoods, including unrelated agents, plus timeouts and lock contention on the
   separate SASE project. Treat those as incident observations. The live recoverable
   count depends on current sources and queue state.
4. **Commit eligibility alone misses linked work.** Of Apollo's 1,635 runs, 1,569 have
   no primary commits. The monolith could qualify through other members. After
   splitting, 165 of 199 shards have neither run nor session commits in that snapshot.
   Full sync must honor pending linked requests or a revived page can remain absent and
   repeated refusals can retire it again.

## Evidence and constraints

The review reproduced the 4 MiB decode error and partitioned both owners' snapshot
metadata at `2b1a20dcc7` in memory. All proposed shards passed `validate_snapshot`
including the Rust relationship validator. These are measurements before backfill.

| Owner  | Old bytes |  Runs | Shards | Largest by runs | Largest serialized bytes | Manifest entries before → after |
| ------ | --------: | ----: | -----: | --------------: | -----------------------: | ------------------------------: |
| apollo | 4,199,925 | 1,635 |    199 |              16 |                   36,261 |                       552 → 750 |
| athena | 1,193,777 |   513 |     80 |              14 |                   35,856 |                       775 → 854 |

Neither snapshot had bare root runs, cross-shard containers or cross-shard edges. The
earlier investigation found no drift among 10,038 Apollo and 3,038 Athena file
references. Revalidate at publication time. A split replaces one entry and consumes
headroom under `MAX_MANIFEST_HOODS = 16_384`. Other growing roots such as `chop` and
general retention remain outside this fix (tracked in `sase-11n`). Related work includes
`plan:202609/agents_sync_manifest_slim.md` (`sase-10x`, `sase-11o`) and
`plan:202611/research_hood_publication_scaling.md`.

- Follow `decisions:agents-sync-publish-only`. Keep the current v2 schema and privacy,
  protection, prompt and revision checks. Use temporary test repositories with synthetic
  records. Do not import sidecar records into local history.
- Follow `decisions:rust-core-required`. Keep canonical hood and session identity in
  Rust, including `agent_local_hood`, TUI grouping, wait/hold semantics and
  `src/sase/agent/names/_generation_guard.py`. Only the publisher's choice of storage
  key changes. Use the existing identity facade and Rust validators. The pinned core
  accepts dotted hood components in membership, manifest paths and replay paths.
  Relationship validation operates on runs, containers and edges, and completion uses
  page, scope and revision observations. Neither requires a new hood argument. No
  binding or pin change is expected.
- Keep agent, session, family redirect and prompt URLs stable. The old hood index itself
  goes away if its root empties. Breadcrumbs, neighbor groups and generated page bytes
  can change. A pure split preserves every run file path, length and digest, including
  workflow files. An ordinary refresh can update run content.
- Current v2 readers can decode the dotted shards. An older reader still encounters the
  old limit until **every** oversized snapshot it reads is gone. An older writer for an
  already migrated owner can recreate the monolith and duplicate page ownership. Upgrade
  all writers for a given owner together. Different owners can migrate separately. Full
  sync may rebuild derived pages for other owners, but only the local owner may change
  its authority files.
- Both phases are implementation work. Read `lint_and_test.md` via `/sase_memory_read`,
  run the focused tests and `sase tool run check` per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`. Land and deploy the complete epic together. The
  guards alone cannot shrink the legacy snapshot. Under
  `decisions:global-install-is-human-only`, workers must leave the global installation
  and live sidecars alone.

## Phase 1 (`guards`) — Snapshot limits, repository failures and rollback

Paths below are relative to `src/sase/agents_sync/` unless otherwise stated.

### Bound reads and guard all snapshot writers

1. In `v2_validation.py` define a separate `MAX_SNAPSHOT_READ_BYTES = 16 * 1024 * 1024`
   and update the limits comment. Preserve `MAX_JSON_BYTES = 4 * 1024 * 1024` for writes
   and ordinary JSON, all structural limits, independent manifest limits and the payload
   budget. In `v2_snapshot_io.py` keep
   `read_hood_snapshot(path: Path) -> V2HoodSnapshot`. Share a bounded raw-byte reader
   that checks file size, reads at most the cap plus one byte, checks the actual length,
   and feeds `json_from_bytes(..., max_bytes=MAX_SNAPSHOT_READ_BYTES)` and
   `decode_hood_snapshot`. Include owner, machine and hood via the relative path and
   retain "exceeds the byte limit" for Rust's `manifest_mismatch` classification.
   Propagate `PublicationDrainTimedOut` before catching `OSError` (it subclasses
   `TimeoutError`).
2. Apply the same bound to `publication_validation.py` in `previous_snapshot` and the
   raw snapshot reads in `load_validated_publication`, including summary and base cache
   hits. Bound the raw fallback in `publication_planning._cached_previous_snapshot` and
   the raw reads in `publication_repair._recovered_hood_entry` and
   `_repair_explicit_hood_entry`. Hash the original bytes, including noncanonical
   whitespace. On a decode miss, decode those same bytes. Do not impose the snapshot
   limit on the shared `_payload_bytes` run-file path. Retain digest verification on
   warm summary hits and the explicit-file-list policy. A cached object keyed by owner
   and hood alone cannot prove it matches a changed manifest. Bind reuse to the
   validated raw digest, or re-decode on a mismatch. Never return stale cached content
   just because **new** disk bytes match a **new** entry.
3. Add `check_snapshot_write_size(hood: str, snapshot_bytes: bytes) -> None` in
   `v2_snapshot_io.py`. Reject only lengths above 4 MiB with `AgentsSyncFormatError`,
   the hood, "exceeds the byte limit" and actual and allowed byte counts. Re-export the
   guard and read limit via `v2_io.py`. Check the final `v2_json_bytes` including its
   newline before staging or signing in both `publication_planning.py` planners and
   `publication_repair.repair_owner_hood_digests`. In
   `_publication_state_repair_payload.plan_state_payload`, put the guard **inside** the
   existing validation try block, replacing the separate size branch. Preserve per-hood
   failure counts, diagnostics, removal of tentative `state.json` writes and
   continuation for other hoods.

### Charge failures at the correct scope

- Add and export `AgentsSyncRepositoryFormatError(AgentsSyncFormatError)` in `io.py`. In
  `load_validated_publication`, with overrides supplied, wrap format failures for keys
  outside the overrides, including raw reads, digest, decode, identity and explicit-file
  checks. Chain the exception and name `user.machine.hood`. Keep the lenient diagnostic
  for an undecodable foreign manifest. A **valid** manifest referencing a missing or
  invalid snapshot must still fail. Keep local manifests strict. Report shared local
  manifest read/absence and manifest write-cap failures as repository failures too.
  Preserve the ordinary selected-hood error for invalid newly built content.
- In `_commit_publication_transaction_steps.prepare_publications`, propagate repository
  errors before the broad per-hood handler. Preserve any earlier genuine item
  diagnostics. In `_commit_publication_transaction_engine.publish_queued_transaction`
  and `_commit_publication_transaction_retry.retry_rejected_publication`, catch them
  around both timed and untimed preparation. Return `DrainResult` with the error,
  existing item diagnostics, `error_keys=logical_keys` on the initial pass or
  `prepared_keys` on retry, `failure_scope=REPOSITORY_FAILURE_SCOPE`, and stage
  `prepare` or `retry_prepare`. Do not commit, push or acknowledge a partial prepare.
  Preserve the locked cleanup and pass-parent handling in
  `_commit_publication_locked.py`. Exercise `_commit_publication_drain._record_failure`
  and `_publication_job_drain.drain_project` so a repository problem stops that
  project's batches without charging innocent rows.

### Apply deletions in the same transaction as writes

- Append `deleted_paths: tuple[str, ...] = ()` to `V2PublicationCounts` in
  `v2_models.py`. Extend both `v2_io.apply_payload_atomic` and
  `apply_payload_batched_atomic` with keyword-only `deletions: Iterable[str] = ()`.
  Preserve the existing batch budget and write ordering. Forward the paths from
  `publication._publish_hoods` and from
  `_publication_replay_recovery_apply._replay_export_pass` (the counts variable there is
  `published`). Apply when either writes or deletions exist. Update the strict
  `fake_apply` signature in `tests/agents_sync/test_publication_reconciliation.py` if
  passing the keyword unconditionally.
- Limit deletion candidates to canonical owner hood `snapshot.json` and `README.md`
  paths generated for the retiring local hood. Materialize once, validate via
  `validate_relative_path`, reject aliases, traversal, symlinks including parents,
  non-files, escapes and overlap with any write destination before mutation. Ignore
  missing files. A real deletion alone returns true, a repeat no-op false. Avoid the
  current early return on no changed writes.
- Extend `_apply_changed_payload`, `_backup_changed_payload` and
  `_rollback_changed_payload`. Stage writes and back up **all** affected destinations
  before the first mutation. Unlink the old files and apply the staged batches under one
  rollback boundary. Do not feed deletions as empty files to the Rust write planner.
  Prune only the emptied hood directory with `rmdir`, leaving unrelated contents intact.
  On failure restore deleted and overwritten files, remove new files and clean temporary
  directories, including after a timeout or failure in a later batch. Preserve cleanup
  diagnostics. This is rollback under the existing lock and a single Git commit, with no
  promise of filesystem-wide crash atomicity. `_git_sync_ops_payload.py` already stages
  tracked removals under `users` and scans changed content.

### Acceptance tests for guards

Use `tests/agents_sync/` and keep the existing manifest, targeted cache, state repair,
protection, cleanup and queue tests passing.

- Test exact boundaries, a valid snapshot padded past 4 MiB with a matching raw digest,
  and over 16 MiB including warm-cache access. Test a changed snapshot **and** changed
  digest during shared planning, and a changed file with a stale digest. Preserve
  noncanonical input support and warm decode savings. Adapt decoder spies in
  `test_publication_targeted.py` if raw reads are consolidated.
- Force actual serialized writes just over the limit in both planners, digest repair and
  state repair. Assert no invalid snapshot or tentative state escapes. Include an
  in-limit control and unchanged manifest/count caps.
- Cover a missing, malformed, digest-mismatched or oversized unselected snapshot for
  either owner. Keep `test_targeted_rejects_malformed_unrelated_manifest` in
  `test_publication_targeted.py` and the lenient foreign manifest test in
  `test_publication_manifest.py`. Repeat initial and retry failures with multiple queued
  hoods, including one already applied locally. Verify clean Git state, no
  acknowledgment or new attempts, quarantine or retirement for affected innocent rows,
  and the existing two-strike behavior for a genuine selected format failure.
- Extend `test_v2_io_apply.py` for both apply modes. Exercise deletion only, missing
  paths, unsafe paths, overlapping writes, nonempty directories, backup failure, failure
  on a second unlink and failure after deletions in a later write batch. Verify
  restoration byte for byte and scratch cleanup.

## Phase 2 (`sharding`) — Route, migrate and reconcile research swarms

Depends on `guards`. Read `docs_writing.md` via `/sase_memory_read` before editing docs.
Keep routing and migration in the same release so no live writer starts a new shard over
an unaccounted legacy snapshot.

### Use one disjoint partition throughout publication

1. Add `publication_hoods.py` with
   `PUBLICATION_SHARDED_HOOD_ROOTS = frozenset({"research"})`,
   `publication_hood(name: str, identity: AgentIdentitySnapshot | None = None) -> str`,
   `in_publication_hood(name, hood, identity=None) -> bool` and
   `sharded_hood_root(hood: str) -> str | None`. Delegate to `agent_local_hood`. Only
   for `research`, use `agent_name_ancestors` with the same identity and return the
   second ancestor if present and free of `--`. Otherwise return the top hood. Compare
   publication keys by equality. Recognize a sharded root by exact match or a dot
   boundary. Use a supplied owner snapshot for global names and a fixed
   `AgentIdentitySnapshot.unconfigured()` for already canonical local names. Avoid
   ambient config discovery on every run.
2. In `_commit_publication_queue.py`, `prompt_archive/publish.py` and
   `publication.publish_agent_hood`, derive the key from the normalized
   `agent_ref.local_name`. Keep the existing turn-to-session projection, owner checks,
   logical key, scope and no-publishable-runs diagnostic. In
   `publication_outbox_serialization._item_from_json`, validate the stored item and
   normalize a legacy `local_hood="research"` in memory only if `local_agent` parses to
   that same root. Leave malformed or unrelated rows for existing diagnostics. Propagate
   timeouts. Do not write during reads or reset lifecycle fields. The logical key is
   global agent and primary revision. The ID also includes project key and hood digest,
   so it stays unchanged on normalization and can change when preparation records a new
   digest.
3. Update `inventory_models.ProjectHoodInventory` for `hood_runs`, both run and session
   paths in `eligible_hoods`, and `agent_session_lane_commits`. Update
   `inventory_scope._local_name_in_requested_hoods` for history, indexed and dismissed
   records. Preserve defensive exclusions, diagnostics and timeout propagation. Keep
   `inventory_sources.py` candidate filtering ahead of hydration and the exact check
   afterward. Preserve the empty selection and `inventory_reuse.py` input-generation
   invalidation. Compute keys once per inventory or reuse a bounded cache of local
   classifications to avoid repeated Rust calls for every run × every shard during full
   sync.
4. Verify pre-migration read-only consumers in `publication_completion.py`. Normalized
   outbox rows can point to a shard that does not exist yet. For stale-revision
   diagnostics and prompt evidence, resolve a missing shard to the owner's
   still-published legacy root only when it actually contains the requested run or
   session. Reuse the decoded root per batch where applicable. Never mask an invalid
   existing shard, acknowledge a missing page or relax the Rust completion or prompt
   predicates. Preserve the post-publish lookup of the actual selected shard.

### Split existing owner snapshots before refreshing selected shards

Implement a shared helper in `_publication_legacy_split.py`. Call it in
`publication_planning.plan_hoods` on full reconciliation even with no eligible local
research runs, and in `plan_targeted_hoods` only for a nonempty research selection (root
or child). Unrelated targeted work must leave the legacy owner snapshot in place. Do not
load local inventory for other swarms merely to move already published records.

1. **Validate the old authority first.** Snapshot `original_entries` before planning.
   Read the local root and any existing destination from those entries via
   `previous_snapshot`. It checks digest, owner and hood but does not check project or
   explicit file lists. Also check the project and reuse the `_check_explicit_file_set`
   policy for entries with explicit lists, including supported legacy lists. Verify old
   run references before replacing a snapshot. A root containing only fallback runs
   requires no migration or additional file verification on targeted child publishes. Do
   not overwrite an on-disk root or destination omitted from the manifest. Report the
   affected path and the existing manifest repair route. Keep diagnostic-only treatment
   of unrelated omissions. Never migrate foreign snapshots, infer old contents from
   today's inventory, or silently re-sign drift. Reject unsafe aliases to the files
   being removed.
2. **Partition in memory.** Group by `publication_hood(run.local_name)`. With only root
   records there is nothing to split. Build each `V2HoodSnapshot` with its local key,
   canonical global hood and sorted unique global ancestors using the same rules as
   `_publication_snapshot_hood.py`. Preserve runs by source ID and global name,
   including those absent locally. Restrict clan members to each shard and drop empty
   groups. Keep each session together with its member IDs and all session commits.
   Enforce one destination per session page. Preserve canonical ordering of runs and
   containers.
3. **Preserve relationship semantics.** Partition by source. For a known target moving
   outside the source shard, emit
   `V2RelationshipTarget("global_name", global_name=target_run.global_name, owner=owner)`
   and set the **record's** `required=False`, including for an existing required global
   edge that becomes external. Rust rejects an unresolved required target even with the
   correct owner. Keep internal targets and already external optional links. Do not
   invent a global name for an unresolved optional ID. In
   `_publication_snapshot_containers.build_relationships`, previous edges from current
   sources are normally discarded and scoped inventory cannot resolve other shards.
   Preserve valid migrated external links across the immediate rebuild and subsequent
   scoped refreshes when only the target is outside inventory. Respect authoritative
   replacements, withheld sources, one-to-one kinds and multiple waits. Test with the
   source refreshed.
4. **Handle coexisting destinations explicitly.** Merge disjoint records and identical
   duplicates deterministically. Combine compatible memberships and session commit
   histories by SHA, deduplicate edges and validate the result. Reject conflicting
   ID/name mappings, divergent duplicates, inconsistent container kinds or commits,
   competing one-to-one targets and ambiguous ownership of the same output path. Never
   silently pick a winner or let a dictionary overwrite historical data. Keep the
   established current-run refresh rules separate from this merge of two persisted
   snapshots.
5. **Refresh once and finalize once.** Start with the split snapshots keyed by hood. For
   each selected hood use the in-memory result as `previous` before any cache or disk
   lookup. For a removed root use no previous snapshot. Otherwise use the normal
   previous snapshot. Call `build_hood_snapshot` only for the fresh selection. Keep the
   protection scope, richer-file and terminal-state preservation, withheld diagnostics,
   parking and deferred-prompt gates. A fully withheld selection must not publish the
   withheld candidate or erase previously published history. Keep the old published
   partition on `HoodWithheldError` when the split moves it. Never let a stale split
   payload overwrite a successful refresh.
6. **Decide deletions from the final state.** Retain `research` for existing and newly
   arriving bare and historical fallback runs. If the old root emptied and no final root
   exists, remove its manifest entry and schedule exactly
   `users/<user>/machines/<machine>/hoods/research/{snapshot.json,README.md}`. A newly
   selected bare run must never put a path in both writes and deletions. Removal of the
   snapshot prevents `owner_hood_directory_names` and `--repair-manifest` from
   rediscovering it. Preserve all run files and unrelated directories. A second pass
   with identical inputs must be a Git no-op.
7. **Validate and render the final map.** Validate each output with `validate_snapshot`,
   serialize canonically, apply `check_snapshot_write_size`, and create slim
   `V2OwnerHoodEntry` values with final digest and counts. Count each surviving output
   once against `original_entries`, respecting the existing changed-only run/session
   counts. Do not count a removed root as published. Check the final manifest size and
   count. Pass every migrated or refreshed snapshot keyed by
   `(username, machine_name, hood)` in `current_snapshots` to
   `load_validated_publication` with the final payload. Verify all its run references.
   Targeted rendering and bead links must cover every output shard, session, family
   redirect and agent page plus the affected indexes. Use all summaries for machine
   totals. Leave foreign and unrelated detail pages untouched on targeted passes. Full
   rendering retains its existing repository-wide scope.
8. **Keep caches consistent with disk.** Within `shared_targeted_planning()`, exclude
   selected, migrated and removed keys for this owner from `base`, `base_rosters`, the
   shared snapshot cache and the shared roster cache (hood is index 4 of
   `RosterSummaryKey`). Cache only validated unselected disk state. Preserve
   digest-keyed persistent summary pruning and explicit list bypass in
   `publication_roster.py` and `publication_validation.py`. Do not cache unapplied
   outputs. Recompute after failed apply, rollback or upstream change. Retain
   `invalidate_shared_targeted_planning` before retry.

### Preserve transaction, retry and replay boundaries

- Keep the existing sidecar lock, outbox locks, pre-stage protection scan and
  push-before-acknowledgment ordering. A targeted split can move many already published
  shards. It must never expand the selected requests, restore additional prompts, charge
  or acknowledge other rows. Keep the targeted 128 MiB payload cap and drain alarm with
  cleanup reserve. Use full reconciliation's bounded apply for operator recovery if the
  one-time migration exceeds targeted limits. Treat a shared migration failure
  (including validation of a migrated sibling, conflicting histories or an oversized
  aggregate split payload) as a repository failure with a useful diagnostic. Those
  siblings are overrides, so the unselected-key guard alone cannot do this. Leave a
  genuine selected build error hood-scoped.
- A timeout during shared migration must not be billed to the first research request.
  `commit_publication_transaction.hood_timeout_stage` recognizes `hood_publish:*`, and
  `_commit_publication_drain.py` captures the stage **when the alarm fires**. Mark
  shared migration work, including validation, rendering and apply, with a repository
  stage via the existing `DrainTiming` when present. Thread timing through the targeted
  call without breaking untimed callers. Explicitly restore the prior stage for
  selected-only work because `record_stage` records duration without restoring the stage
  name. Propagate the alarm through rollback and locked cleanup. Keep the deadlines.
- Both targeted rejection recovery and full-sync reintegration must replan against the
  latest manifest after pulling. Keep the bounded retry, protection rebuild and
  pass-commit cleanup paths. No reuse of an old deletion list or cached split on retry.
  Preserve independently published owners and recompute shared indexes.
- Address stale replay in `_publication_replay_recovery_apply.py`. `_replay_export_pass`
  currently selects `hoods or inventory.eligible_hoods()`. A backed-up `("research",)`
  selects **none** of its child runs after routing changes. Keep original paths for
  backup and merge-base reads. Derive research output keys from all merged preserved and
  live runs, including zero-commit ones, keeping the root only for actual root runs.
  Preserve existing selection for other hoods. Pass planned deletions to apply. Ensure
  replay keeps session history and relationships from the preserved snapshot. The
  existing `_relationships_for` produces target kinds `source_run_id` and `global_name`
  while `build_relationships` resolves names or timestamps. Do not lose these edges by
  blindly round-tripping through an incompatible representation.
- `_publication_replay_recovery_backup.refused_same_run_divergences` and
  `_publication_replay_recovery_support.read_merge_base_runs` compare matching paths.
  Different layouts can hide same-run conflicts. For affected research paths compare by
  run identity across root and shards, or conservatively refuse an ambiguous layout
  **before** reset using the existing `_publication_replay_recovery_recover.py` refusal
  path. Apply the snapshot byte cap before decoding Git blobs. Preserve verified
  backups, expected-HEAD checks, interrupted replay resumption and pending objects. Fail
  closed if the live layout changes incompatibly during reintegration. Never report
  successful recovery after skipping preserved runs.

### Reconcile queued linked requests

- In `publication.reconcile_agent_hoods`, add a keyword-only
  `requested_hoods: Iterable[str] = ()`. Publish the sorted union of
  `project_inventory.eligible_hoods()` and the supplied linked keys that actually have
  local `hood_runs`. Keep the full inventory and existing bounded apply. No synthetic
  runs for missing linked requests and no blanket publication of every commit-free
  swarm.
- In `git_sync._integrate_export_pass`, derive these additional keys from
  `deferred_prompts.requests` filtered to `item.scope == PUBLICATION_SCOPE_LINKED`, or
  an empty tuple without deferred work. Use that same request snapshot for the initial
  pass and any retry. Full sync already revives requested lifecycles and excludes rows
  still terminal or quarantined. Preserve parked-row rechecks, ordinary revision
  eligibility, existing missing-source handling and per-row settlement. Avoid a second
  outbox scan or widening bounded `--retry-limit` selection. Retain
  `restore_deferred_prompt_archives` and `publication_request_completion`. A page alone
  cannot satisfy a revision request or excuse an unresolved prompt.
- Update the scope, privacy, limits, neighbor and retry notes in
  `docs/reference/agents/hood-sync.md`, and correct the top-level-only claims in
  `docs/contribute/agents-sidecar-sync.md` and
  `docs/contribute/commit-workflow-orchestrator.md`. Explain one-time owner-local
  migration, old writer limitations and the recovery path. Align affected Python
  docstrings. No new CLI flags.

### Acceptance tests for sharding

Use synthetic fixtures under `tests/agents_sync/`. Tests must distinguish a pure
partition of published history from a refresh with changed local data.

| Input                                                                                  | Publication key                   |
| -------------------------------------------------------------------------------------- | --------------------------------- |
| `research.9o`, `research.9o.final`, `research.9o--plan`, `research.9o.linker.w0--plan` | `research.9o`                     |
| `alice.athena.research.9o.final` with that known owner root                            | `research.9o`                     |
| `research`, `research--plan`, `research.9o--code.sub`, `research--plan.9o`             | `research`                        |
| `researcher.9o`, `chop.refresh_docs.bob-cli.x`                                         | `researcher`, `chop` respectively |

- Update `test_inventory_history.py` for `hoods/research.g/snapshot.json` and both
  classifier spies. Extend `test_inventory_scope.py` to cover exact disjoint membership,
  similar prefixes, session lanes, indexed and dismissed sources, scoped/full parity and
  timeout propagation. Check both enqueue paths and legacy row decoding, deduplication,
  ID stability before digest updates, parked, retired and quarantined state, and
  grouping two swarms in one prepare. Update
  `test_commit_publication_queue/test_failures.py` to expect `research.cdx` in the
  genuine format refusal while keeping the doctor assertions.
- Run full and targeted migration against a valid >4 MiB legacy root and a second owner
  still above 4 MiB. Include absent historical runs, a compatible existing shard, new
  inventory, a new bare run, root-only and fully withheld cases, a spanning clan,
  session commits and required cross-shard edges. Assert unique runs and pages, stable
  historical file digests, correct links, counts, explicit-list handling, deletion or
  retention of the root, `--repair-manifest` idempotence and a byte-identical repeat.
  Check both owner upgrade orders. A subsequent targeted publish must leave other
  swarms' page bytes unchanged and avoid rehydrating their run data.
- Exercise a warmed old root followed by a split and a second shard in one shared
  planning context. Also plan without applying, fail apply, then replan. Verify index
  totals and cache pruning. Test wrong project, bad digest, drift, omitted destination,
  conflicting duplicates, manifest overflow and migration timeout. Assert no partial
  commit or innocent attempt charges. Use a small injected budget for the over-budget
  test. Keep real protection checks.
- Use a temporary bare remote and competing clone. Verify tracked removals through
  `commit_agents_payload_if_dirty`, a rejected push followed by a fresh plan, survival
  of a competing owner's publication, clean rollback and no premature acknowledgment.
  Extend `test_publication_replay_recovery.py` with legacy-root preserved-only runs,
  dotted paths, and a mixed-layout conflict that refuses before reset.
- In `test_git_sync_outbox/test_retry_retired.py`, call
  `sync_agents(..., retry_retired=True)` with the **real** reconciliation and rendering
  path. Seed a legacy `local_hood="research"` linked row with no primary commits and a
  local `research.9o.final` run. Supply the request's prompt source via `artifacts_dir`
  or a matching archive because `prompt_runs_by_request` indexes by commit. Verify the
  remote page, hood breadcrumb, prompt fulfillment and removal of the correct row. Cover
  an active linked session, a quarantined retry, an unrelated unrequested commit-free
  swarm, missing source, unresolved prompt, withheld content, failed push and a revision
  request without the requested SHA. Check bounded selection and preservation of a
  concurrently enqueued different key.

## Operator recovery after landing and installation

These steps are for the human operator. They change live sidecars and queue state. No
operational sync is part of implementation or plan review.

1. Install the complete change for all publishers of each affected owner and refresh
   long-running publishers before they write again. Inspect
   `sase agent sync --check --refresh -p bob-cli -p sase --json` on each machine. Review
   the prior failure classes and sources before reviving stopped work. Unbounded retry
   flags cover the selected project's entire corresponding lifecycle, including
   unrelated failures. Quarantine retry can also affect Referenced By work. Do not drop
   rows.
2. Prefer Apollo first for `bob-cli` to remove the known oversized snapshot early. Run
   `sase agent sync -p bob-cli --retry-retired --retry-quarantined` on Apollo and Athena
   after reviewing those queues. Each owner migrates only its own root. A plain
   `sase agent sync -p bob-cli` can perform the split first if stopped work needs
   separate review. For selective retries use `--retry-limit` and, when appropriate, the
   existing `--retry-key` or `--retry-error-class` filters.
3. For the separate SASE project, use `sase agent sync -p sase --retry-quarantined` on
   Athena and `sase agent sync -p sase --retry-retired --retry-quarantined` on Apollo
   only for the reviewed lifecycles. Use plain project sync if no revival is
   appropriate. Retry a lock-busy skip after the other publisher finishes. Do not use an
   older writer to roll back a migrated owner.
4. Inspect each sync outcome and rerun the project-scoped refreshed status. Check the
   remote manifest and representative pages with authenticated access, especially
   [Apollo's research.9o.final page](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.9o.final/README.md)
   and its `research.9o` breadcrumb. Confirm the original size error is gone and review
   remaining retired, parked, quarantined or pending work by cause. Cached status alone
   cannot prove that a particular page exists. Missing source data or protection
   failures can still prevent recovery.
