---
tier: tale
size: medium
title: Publish bead pages when a bead is born
goal:
  Every bead in a hosted beads sidecar has a page in the same sidecar commit that
  created it, so page links never 404.
decisions:
  backfill:
    ask: Should the coder backfill pages for beads that already exist without one?
    choices:
      everywhere:
        Refresh sase's beads sidecar now, then gate one refresh per other beads-sidecar
        project
      sase_only: Refresh only sase's beads sidecar; other projects' old beads stay 404
      skip: Ship only the code fix; every bead that exists today keeps its dead link
    default: everywhere
    why:
      bob-cli-z1 itself and ~2.4k existing lineages across sase and bob-cli stay 404
      without a backfill
    answer: everywhere
proposed_by: bbugyi200.athena.1n4
proposed_with: claude/opus
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-15 13:55:00
status: wip
---

# Publish bead pages when a bead is born, not only on tagged code commits

## Problem

The epic clan summary in the TUI shows
`Page: https://github.com/<org>/<project>--beads/blob/main/pages/<root>/README.md` for
an epic as soon as the epic exists, and GitHub returns 404 (observed for `bob-cli-z1`).
The same dead link shows up in `sase bead show` / `sase bead pages url`, plan-header
`BEAD` bullets, agent pages, and `@bead:` refs.

### Root cause

- Page addresses are lexical (`src/sase/bead_pages/paths.py`). Every link surface
  derives the URL from the bead ID. The TUI path goes
  `sase_clan_summary_epic._resolve_bead_page_url` →
  `bead_pages.links.resolve_bead_page_url_from_cwd` → `resolve_bead_page_target`. It
  checks only that the _bead_ exists, never that its _page_ was published.
- Pages are written in only two places:
  1. `bead_pages.publication.publish_committed_bead_pages`, which runs from
     `workflows/commit/workflow_publication.py` only when a primary-repo commit carries
     a `SASE_BEAD=` footer.
  2. A manual `sase bead pages refresh --write`.
- Plan approval writes the epic graph with `bead/_sync_git.commit_epic_graph_checkpoint`
  (`chore(beads): checkpoint approved epic graph <id>`). That commit contains only
  `config.json` and `events/`, with no pages. So an epic has no page until its first
  phase lands a tagged commit. Any bead that never gets a `SASE_BEAD` commit has no page
  at all, which covers most filed tasks, research beads, and beads closed by other
  means.
- Measured on the sidecar remotes:
  - `sase--beads`: 1,602 of 2,540 lineage roots have no `pages/<root>/` directory.
  - `bob-cli--beads`: 855 of 1,252 lineage roots have no `pages/<root>/` directory.
  - `bob-cli--beads` has no `pages/bob-cli-z1` even after the checkpoint commit.

### Performance constraint found while measuring

A dry-run `sase bead pages refresh --bead sase-1yu` (10 beads) takes 40–50 s:

- `build_bead_association_index` takes ~35 s. Most of that (~26 s) is the agent-artifact
  index scan in `associations/_artifacts.py`.
- `bead_pages/rendering.py::_link_urls` takes ~1.1 s **per page**. It resolves a hosted
  URL for every link target and every `bead:<id>` in the whole store (~13k refs) for
  each page. But `rendering_links.apply_bead_page_link_tables` only looks up URLs for
  `rows_touching_bead(...)`. A full refresh is therefore O(N²). On today's stores that
  is hours, which also makes the backfill impractical.

So we cannot simply run the existing full-fidelity renderer on every bead-store commit.

## Approach

Make the invariant: **every bead in a hosted beads sidecar has a page in the same
sidecar commit that created it.** Birth-time pages are _seed_ pages. They are rendered
from the bead store alone, with an empty association index, so they cost no store-wide
scan. The existing tagged-commit publication and `sase bead pages refresh` keep
overwriting them with full pages (agents, commits, phase associations) exactly as today.

No decision record governs bead-page publication timing. Seeding rides inside existing
bead-store commits, in whichever clone each commit already targets, so it adds no new
write lane. That keeps it consistent with `decisions:machine-link-writes-off-primary`.

### 1. Scope link-URL resolution to the rows a page renders

In `src/sase/bead_pages/rendering.py` / `rendering_links.py`:

- Resolve hosted URLs only for the `source_ref` / `target_ref` values of the rows
  `rows_touching_bead(all_issues, issue.id, extra_rows=...)` returns for that page. The
  current code resolves every ref in the store.
- Compute the rows once, then derive both the URL map and the tables from them. Do not
  call `rows_touching_bead` twice.
- Before changing anything, confirm that `_insert_links_block` and
  `_referenced_by_table` look up only refs from those rows. If something else reads
  `urls`, include those refs too.
- **Output must stay byte-identical.** Pages are byte-stable projections, and churn
  would rewrite every published page.
- This benefits the existing commit-path publication and refresh, and it makes seeding
  cheap.

### 2. Seed missing pages inside bead-store commits

Add a small module, for example `src/sase/bead_pages/seeding.py`, exporting one
best-effort helper, roughly:

```python
def seed_missing_bead_pages(
    store_or_beads_repo, *, touched_ids: Iterable[str], primary_root, project
) -> tuple[Path, ...]
```

Contract:

- No-op unless the store is a hosted sidecar (`store.is_sidecar_storage` and
  `store.beads_dir is not None`). This is the same gate `publication.py` uses.
- Map `touched_ids` to lineage roots with `bead_lineage_root`.
- **Fast path:** stat `bead_page_path(id)` under the beads repo root for each touched
  ID. If every page exists, return immediately without opening the bead view.
- Otherwise open the view once (`open_bead_project_for_beads_dir`). For each touched
  lineage, render **only beads whose page file is missing**. Use
  `render_bead_page_detail_bytes` (or `render_bead_page_bytes`) with
  `BeadAssociationIndex(by_bead={})` and
  `hosted_link_resolver(store, project=..., primary_root=...)`.
  - Never overwrite an existing page; seeds must not regress a full page.
  - Never touch the `pages/README.md` roster.
- Never raise. Log a warning and return `()`. A bead mutation must never fail because of
  page seeding.
- Return the written paths so the caller can stage them.

Call it from the bead-store commit choke points while the store write lock is held,
**before** the commit's change set is computed, so the seeded pages land in the same
commit:

- `_commit_bead_state` in `src/sase/bead/_sync_git.py`. This covers the epic graph
  checkpoint (the reported case), the task-work-launch checkpoint, the external issue
  mirror, claims, and recovery. Derive touched IDs from the changed
  `events/streams/<id>.jsonl` paths in the pending change set. Verify the stream naming
  first: some streams are per-root and some per-descendant, and either way
  `bead_lineage_root(stem)` gives the lineage.
- The CLI/TUI mutation commit path (`_BeadStoreMutation` / `bead_store_mutation` /
  `auto_commit_bead_store` in `src/sase/bead/cli_common.py`). This covers
  `sase bead create` (`chore(beads): create <id>`), task-bead creation, and TUI-created
  beads. The mutation knows its issue IDs, so pass them directly where that is simpler.
- Any other bead-creating commit path you find while tracing (for example
  `finalizers/reconciliation_bead_store.py` "sync bead state"). Prefer one shared hook
  over many call sites if the paths converge.

Make sure each path's staging actually includes `pages/...`. For example, check that
`_bead_state_change_sets(beads_dir, repo_root)` does not filter to `events/` and
`config.json` only. If it does, add the seeded paths to the commit/add set explicitly.

Leave unchanged: `publish_committed_bead_pages` (full lineage re-render on tagged
commits) and `sase bead pages refresh` (full reconcile, roster, and orphan removal).

### 3. Docs

`docs/reference/work-units/bead-pages.md`: read the `docs_writing.md` reference memory
first (via `/sase_memory_read`), then update the "Per-commit publication…" paragraph and
the "reports the page missing if it has not yet been published" sentence:

- A page is seeded in the same beads-sidecar commit that creates its bead.
- Agent, commit, and phase associations are filled in by the first `SASE_BEAD=` commit
  for that lineage or by `sase bead pages refresh --write`.
- `refresh --write` remains the repair and backfill path.

### 4. Backfill existing beads

> [!decision] backfill = everywhere After the code change is verified, run the
> **workspace build** with the fix (for example
> `uv run sase bead pages refresh --write`). Do not use the globally installed `sase`,
> which still has the O(N²) renderer. Run it from this project's checkout through
> `/sase_monitor` if it may exceed the foreground timeout. Check the JSON report:
> `ok: true`, created counts in the expected range (~1.6k lineages for sase), and
> committed. Then use `/sase_gate` to propose one `sase bead pages refresh --write` per
> other enabled project with a hosted beads sidecar (use `/sase_project` to enumerate
> them; at least bob-cli). Note in each gate that it runs much faster once
> `just install` picks up this fix.

> [!decision] backfill = sase_only Run only the sase-project refresh described above.
> Report the per-project command for the user to run elsewhere.

> [!decision] backfill = skip Skip backfill. Report the
> `sase bead pages refresh --write` command in the final summary.

## Tests

- **Rendering:** existing bead-page golden/byte-stability tests must still pass
  unchanged. Add a test that a page with curated and automatic link rows renders the
  same bytes as before, and that the resolver is asked only for refs in that page's
  rows. Use a counting fake resolver over a store with many unrelated linked beads.
- **Seeding unit tests:**
  - Writes pages for missing beads in a touched lineage.
  - Leaves existing page bytes untouched.
  - Is a no-op (no view open) when all touched pages exist, and for non-sidecar stores.
  - Swallows render errors and returns `()`.
  - Never calls `build_bead_association_index` (patch it to raise).
- **Integration**, reusing the real-sidecar-git fixtures from the publication acceptance
  test added in `de78052789` ("publish sidecar work inline on the commit path"):
  - The epic graph checkpoint commit contains `pages/<epic>/README.md` plus each phase's
    `pages/<epic>/<epic>.<n>.md`.
  - The `sase bead create` commit contains the new bead's page.
  - A later `note`/`close` mutation commit does not rewrite an existing page.
  - A later tagged-commit publication still overwrites the seed with the full page.
- Run `just check` per the `lint_and_test.md` reference memory.

## Non-goals and follow-ups

- **Stale pages on non-commit mutations.** A task closed or noted without a `SASE_BEAD`
  commit keeps showing its old status. Fixing that needs a cheap, lineage-scoped
  association index (the ~26 s agent-artifact scan is store-wide). If it is not already
  tracked, file it as a follow-up task bead with `/sase_new_task`.
- **Speeding up `build_bead_association_index`** for tagged-commit publication. Same
  root cost; same follow-up.
- **Existence-gating links in the TUI.** Once pages exist at birth, the only remaining
  gap is the seconds-long async push window, which is not worth an extra file probe on
  every summary render.
