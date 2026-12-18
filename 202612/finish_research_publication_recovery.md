---
tier: epic
title: Finish safe research publication migration and replay
goal: Research publication preserves historical records across migration and replay,
  rolls back interrupted changes, and only settles the selected linked requests after
  a successful publication.
parent_bead: sase-205
phases:
- id: transaction
  title: Protect the migration transaction and isolate shared failures
  size: medium
  depends_on: []
  description: 'transaction: repair rollback, manifest omission, cache and error attribution
    gaps and exercise the two-owner migration and Git retry paths.'
- id: history
  title: Preserve relationships and session history through refresh and stale replay
  size: medium
  depends_on: []
  description: 'history: preserve migrated links and session commits, refuse ambiguous
    replay layouts and prove lossless backup recovery with real Git fixtures.'
- id: linked
  title: Fix per-request legacy lookup and prove linked recovery end to end
  size: medium
  depends_on:
  - transaction
  - history
  description: 'linked: make legacy lookup order independent, cover disjoint routing
    and full linked retries with real rendering and settlement, and finish operator
    guidance.'
proposed_by: bbugyi200.athena.sase-205.land
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-18 13:38:07
status: done
bead_id: sase-205.3
---

- **PROMPT:** [prompts/202612/finish_research_publication_recovery.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/finish_research_publication_recovery.md)
- **PARENT:** [202612/fix_research_agent_pages.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_research_agent_pages.md)
- **BEAD:** [sase-205.3](https://github.com/sase-org/sase--beads/blob/main/pages/sase-205/sase-205.3.md)

# Finish safe research publication migration and replay

## What remains

The landing audit of `sase-205` at `a99006db9e` reviewed both phase commits
(`a3d227422b`, `685afa31c6`). The 94 focused tests passed. The existing guards, storage
routing, split and linked-selection code are in place. Keep them. Additional synthetic
cases reproduced the failures below. The original acceptance criteria are in
`plan:202612/fix_research_agent_pages.md`. This plan covers the remaining work only. The
parent has no reviewer choices and no further parent.

Work under `src/sase/agents_sync/` and `tests/agents_sync/` unless specified. Use
temporary repositories, synthetic owners and local bare remotes. Respect
`decisions:agents-sync-publish-only` and `decisions:rust-core-required`. Keep v2, the
Rust identity, relationship and completion policies, existing protection, locks,
deadlines, prompt gates and stable URLs. Keep storage partitioning local to publication.
Do not import history, install globally or touch live publication data
(`decisions:global-install-is-human-only`). Operator recovery stays outside this work.

Each phase should add regression tests for its fixes, run its focused suites, and follow
`lint_and_test.md` with `sase tool run check` for file changes
(`decisions:guarded-recipes`, `decisions:check-full-is-explicit`). Record concrete
results and distinguish ambient failures with evidence. The parent landing note tracks
the unrelated test reports.

Start with the fixtures in `test_publication_hoods.py`. For example, use a
`research.alpha--code` member with one session commit and a required parent by source ID
in `research.beta.agent`. Give the member an optional wait on a third global name
outside the backup. Reuse that fixture for split and replay tests. For the large-input
test, append whitespace to the serialized root and update the manifest digest over those
exact bytes. Compare all surviving run file references before refreshing any local
source.

## Transaction

1. Fix the interruption window in `v2_io._apply_changed_payload`. An injected
   `PublicationDrainTimedOut` immediately after the real `Path.unlink` removed the
   snapshot permanently because the rollback list was updated after the call. Record
   attempts before mutation and restore backed-up bytes even on this path. Protect
   scratch allocation and cleanup on partial setup. Exercise both apply modes with a
   timeout after a real unlink and during a later write. Assert old bytes, removal of
   new files and absence of scratch directories. Preserve existing path validation,
   cleanup diagnostics and batch bounds.
2. Before splitting or refreshing a research key, refuse an on-disk legacy root missing
   from an otherwise valid owner manifest. In the audit an empty manifest alongside a
   legacy snapshot let `plan_targeted_hoods` emit `research.alpha` beside the
   unaccounted root. Cover full and targeted paths, omitted destinations, unsafe aliases
   and the repair hint. Retain diagnostic-only treatment of unrelated omissions.
   Validate ownership of the final outputs after refresh, including collisions with
   retained history. Preserve a newly selected bare run when the old root would have
   emptied.
3. In `publication_planning.py`, exclude selected, migrated and retired owner keys from
   both shared caches and their input maps. Warming `research` with an unrelated plan
   and then splitting in `shared_targeted_planning()` left the old root in the snapshot
   cache. Evict the whole affected set, including withheld selections. Keep validated
   unselected disk entries, digest checks, explicit-list bypass and persistent roster
   pruning. Test warm split, next shard, unapplied plan, failed apply and replan, with
   correct machine totals throughout.
4. In `publication.py` and planning/validation, classify failures in shared split
   validation, rendering and apply as repository failures. A small injected
   `v2_io.MAX_PAYLOAD_BYTES` currently raises ordinary `AgentsSyncFormatError`, which
   charges the selected request in `prepare_publications`. Include the bounded full-sync
   recovery hint. A migrated sibling is an override, so the unselected snapshot wrapper
   cannot cover it. Explicitly re-raise `PublicationDrainTimedOut` before `OSError` in
   referenced-file reads (`publication_validation._payload_bytes` reproduced the
   conversion). Keep shared work, including manifest finalization and counting, under
   repository timing through the alarm. Restore selected-only attribution around actual
   builds. Test initial and retry drains, including a previously applied hood. Assert no
   partial commit, attempts, retirement, quarantine or acknowledgments for innocent
   rows. Keep genuine selected failures and the two-strike rule intact.
5. Complete the missing migration integration tests. Use raw-digest-matched valid
   snapshots padded above 4 MiB for two owners and test both upgrade orders. Cover full
   sync with no eligible local run and a targeted fresh selection. Exercise retained
   historical workflow bytes, explicit lists, a compatible destination, root-only and
   withheld cases, conflict, drift, wrong project and manifest overflow. Check counts,
   unique detail pages and redirects, links and indexes, owner isolation, repair
   idempotence and byte-identical repeat. An unrelated publish must leave the root
   alone. After migration a scoped publish must avoid touching sibling details or
   hydrating their run payloads. Use a competing clone to prove tracked deletions
   through `commit_agents_payload_if_dirty`, rejection and fresh replanning with the
   competing owner's work preserved, and clean rollback. Verify no acknowledgment before
   push.

## History

1. Repair `_publication_snapshot_containers.build_relationships`. A migrated parent link
   disappears if the source is refreshed with only a timestamp for a target outside the
   scoped inventory. The existing fallback matches some names but skips timestamps and
   can add a fallback before a one-to-one replacement. Retain valid migrated external
   links when the target alone is out of scope. Prefer an authoritative replacement,
   exclude withheld sources, support several waits and preserve unresolved optional IDs
   without fabricating names. Verify both the immediate and next scoped refresh for name
   and timestamp forms, including workflow and retry links. Test required ID and global
   edges across shards, spanning clans, incompatible session membership, duplicate
   identities, conflicting histories and duplicate or competing edges in persisted
   merges.
2. In `_publication_replay_recovery_apply.py`, retain the preserved snapshot's session
   membership and commit histories, relationship targets, owners and optionality through
   backup conversion, merge and publication. Replay of a two-run legacy root into an
   empty destination lost the only session commit and an external wait while retaining
   the cross-shard parent. The current inventory has no lane histories, and a global
   target absent from both inventory and the new destination snapshot is dropped. Carry
   durable information through replay and merge compatible histories deterministically.
   Refuse conflicts. Derive outputs from merged preserved and live research runs for
   root and dotted selections, including commit-free runs. Keep original backup paths.
   Verify every preserved run reaches a validated output before reporting success,
   including when protection withholds content.
3. Harden the layout checks in
   `_publication_replay_recovery_{backup,support,recover}.py` and recheck on each
   integration pass, including after a rejected push and on resumption. Current listing
   failures look like an empty layout, path maps can overwrite duplicate identities, and
   a dotted selection can miss a legacy base. Check global name and source ID across
   affected root and shard paths or conservatively refuse ambiguity before reset. Treat
   failed enumeration and failed reads of listed blobs as errors. Keep the 16 MiB decode
   cap and return actionable recovery diagnostics. Preserve expected-HEAD, verified
   backup, pending object and interrupted recovery safeguards.
4. Extend `test_publication_replay_recovery.py` with a real preserved-only legacy root,
   dotted recovery, incompatible mixed layouts refused before reset, upstream layout
   changes during retry, and resumed replay. Inspect resulting records, content digests,
   session page commits and links. Prove failure retains the verified backup and never
   marks incomplete work as complete.

## Linked

1. Make `publication_completion.stale_requested_revision_rows` independent of item
   order. With two revision requests for a missing shard and only the second run present
   in the legacy root, caching the first miss by hood hid the second stale revision.
   Cache decoded authorities separately from per-item membership. Test both orders,
   sessions, prompt evidence, invalid existing shards and a missing page. Preserve
   actual-shard-only completion after publish.
2. Complete routing and queue coverage in inventory scope, history, enqueue, prompt
   archive and outbox tests. Exercise global owner prefixes, exact versus similar or
   nested names, session lanes, fallback syntax, indexed and dismissed records,
   scoped/full parity and alarm propagation. Keep candidate filtering before hydration.
   Use the planned `in_publication_hood` equality helper when validating existing shard
   membership in `_publication_legacy_split.py` and retain bounded classification reuse
   during inventory scans. Verify two swarms in one prepare, legacy read without writes,
   logical key and ID stability before digest updates, deduplication and preserved
   parked, quarantined and retired state. Fix any discrepancies in these contracts.
3. Extend `test_git_sync_outbox/test_retry_retired.py`. The current bare-remote test
   replaces reconciliation and the linked selection test replaces publication. Run real
   `sync_agents(..., retry_retired=True)` through rendering, protection, prompt
   restoration, push and settlement. Seed a legacy linked `research` row for commit-free
   `research.9o.final` with an artifacts directory or matching archive. Inspect the
   remote page, shard breadcrumb, prompt and exact outbox removal. Include a linked
   session, quarantined retry, unrequested commit-free sibling, missing source,
   unresolved prompt, withheld content, failed push and a revision row lacking its SHA.
   Check bounded selection, concurrent enqueue, stable deferred request set and
   recomputation on rejection. Keep non-selected rows intact. Correct any demonstrated
   gaps without relaxing completion gates.
4. Read `docs_writing.md` through the memory skill. Finish
   `docs/reference/agents/hood-sync.md` with the owner-local split, 16 MiB legacy read
   and 4 MiB write limits, coordinated writer upgrade, linked request selection, and
   bounded full reconciliation when targeted migration exceeds 128 MiB. Condense
   existing prose or link the existing contributor explanation within the page budget.
   Verify the docs contract and links.
