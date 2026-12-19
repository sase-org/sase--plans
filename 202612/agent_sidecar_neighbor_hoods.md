---
tier: tale
title: Collapse ancestor-hood neighbors on agent sidecar pages
goal:
  List individual hood neighbors only in the direct hood and show one row for each
  higher hood, including the research root after sharding.
size: small
decisions:
  intermediate_parent_link:
    ask:
      Should intermediate ancestor hoods link to the enclosing publication hood roster?
    choices:
      enclosing_roster:
        Link intermediate prefixes to the enclosing roster and identify that roster by
        name
      publication_hood_only:
        Leave intermediate prefixes as plain text while retaining the published hood
        link
    default: enclosing_roster
    why:
      The enclosing roster includes the sub-hood's runs and already exists in the v2
      layout.
    answer: enclosing_roster
proposed_by: bbugyi200.athena.1oo--review
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 10:59:39
status: wip
---

# Collapse Ancestor-Hood Neighbors on Agent Sidecar Pages

## Goal

On agent and session pages, keep individual hood neighbors in the **direct hood**. Give
**each higher hood one row**, nearest first, in `## Neighbors`. Preserve the separate
ancestor and descendant groups.

The acceptance case is Bob task `^fix-agent-sidecar-neighbor-hoods` and its
`20261218_110432.png` screenshot. On `research.78.linker`, keep the six
`research.78 hood` rows for `cdx`, `final`, `gem`, `grk`, `image`, and the two-turn
`plan` session. Replace the highlighted `research.0.*`, `research.00.*`,
`research.01.*`, and other swarms' rows **and their overflow tail** with one `research.`
row. That row must also appear on today's sharded pages.

## Context and governing decisions

- `rendering_kinship._node_projection` currently expands every entry of
  `reversed(node.chain)` up to `NEIGHBOR_GROUP_LIMIT` (50) per group.
- `publication_hoods.py` now routes research runs to disjoint `research.<swarm>`
  snapshots. A `research.78` snapshot has no siblings from other swarms. Its `research`
  prefix still exists in the identity chain. Derive parent rows from that chain so their
  presence never depends on finding other runs locally.
- In `rendering.py`, full and targeted publication both use `_render_run_pages` and
  build kinship once per snapshot. Session member pages use the session's projection.
  Keep this boundary, including state-only refreshes with `include_index_pages=False`.
  Avoid reading other snapshots or changing which pages get published.
- `decisions:agents-sync-publish-only` limits this to published Markdown. Leave the TUI,
  publication routing, snapshots, manifests, and page inventory unchanged.
- `decisions:rust-core-required` keeps identity parsing in the existing Rust facade
  (`agent_name_ancestors` and `agent_link_target`). This change concerns how the Python
  sidecar renderer displays those results.
- `decisions:check-full-is-explicit` and `decisions:guarded-recipes` govern the
  verification commands below.

## Design

### 1. Identify the direct hood and its parents

In `src/sase/agents_sync/rendering_kinship.py`, use the existing outermost-first
`node.chain` for the solo agent or session container. Deduplicate in order with
`tuple(dict.fromkeys(node.chain))`. Drop the last element only if it equals `node.name`.
The last remaining entry is the direct hood, and reversing the entries before it gives
the higher hoods. An empty remainder gives neither. This preserves the facade's
historical double-dash handling and keeps the last prefix when a run outside a container
has a stripped session base.

| Node name                      | `unique_chain`                                                            | `direct_hood`        | `parent_hoods` (nearest-first) |
| ------------------------------ | ------------------------------------------------------------------------- | -------------------- | ------------------------------ |
| `foo`                          | `("foo",)`                                                                | `None`               | `()`                           |
| `foo.bar`                      | `("foo", "foo.bar")`                                                      | `"foo"`              | `()`                           |
| `fi--code.f0`                  | `("fi", "fi--code.f0")`                                                   | `"fi"`               | `()`                           |
| `foo.bar--code` (no container) | `("foo", "foo.bar")`                                                      | `"foo.bar"`          | `("foo",)`                     |
| `foo.bar.baz`                  | `("foo", "foo.bar", "foo.bar.baz")`                                       | `"foo.bar"`          | `("foo",)`                     |
| `a.b.c.d`                      | `("a", "a.b", "a.b.c", "a.b.c.d")`                                        | `"a.b.c"`            | `("a.b", "a")`                 |
| `research.78.linker`           | `("research", "research.78", "research.78.linker")`                       | `"research.78"`      | `("research",)`                |
| `research.78.plan.sub`         | `("research", "research.78", "research.78.plan", "research.78.plan.sub")` | `"research.78.plan"` | `("research.78", "research")`  |

### 2. Project only one group of individual hood neighbors

- Add `parent_hoods: tuple[str, ...] = ()` to `_NodeKinshipProjection`. Keep `.rows`
  limited to individual agent and session rows. The empty fallback in `for_lane` stays
  empty.
- Keep ancestor and descendant selection, ordering, caps, and self-exclusion. Replace
  the loop over all hoods with at most one `_indexed_group` call for
  `f"{direct_hood} hood"`. Keep the assigned names and full strict-descendant index as
  exclusions, including descendants hidden by the cap. Preserve the direct group's own
  overflow count and roster link.
- Store the higher prefixes even when a level has no other local agents. Each row
  represents a hood. Use `—` in the State column because a snapshot cannot supply totals
  across swarms. This takes work proportional to chain depth per node for the parent
  rows, with no scans of parent memberships or session runs and no new counters in
  `_NodeIndex`.
- In `build_hood_kinship`, pass `snapshot.local_hood` and the owner's machine index path
  (`users/<username>/machines/<machine>/README.md`) alongside the existing
  `hood_page_path` on `HoodKinshipProjection`. Keep `__all__` unchanged.

### 3. Render one row per higher hood

In `render_neighbors_section`, omit the section only if both `groups` and `parent_hoods`
are empty. Render the existing groups first. Append one row per higher prefix with the
escaped label `md_escape(f"{hood}.")`, relation `ancestor hood`, and state `—`. Use
`relative_page_url(source_path, target)` for each link so both agent and session pages
resolve correctly.

`rendering_index_pages.py` provides one roster per publication hood and a machine index
listing all that machine's published hoods. Use these existing destinations according to
the prefix's position relative to the publication hood.

- **Exact match.** Link to the existing hood roster. For the session `foo.bar.baz`,
  render
  `| [foo.](../users/alice/machines/athena/hoods/foo/README.md) | ancestor hood | — |`.
  A legacy unsplit `research` snapshot likewise links to its own roster.
- **Above the publication hood.** When the prefix is the root of a shard (use
  `sharded_hood_root(local_hood)` after the exact-match check), link to the same owner's
  machine index. For a `research.78.linker` agent page, render
  `| [research.](../../users/alice/machines/athena/README.md) (machine hood index) | ancestor hood | — |`.
  The split can delete `hoods/research/README.md`. Even when retained for bare runs it
  does not list the swarms. Both decision options keep this index link.
- **Inside the publication hood.** Intermediate prefixes such as `a.b.` for `a.b.c.d` in
  publication hood `a` have no dedicated page. Apply the decision below only to these
  rows. Follow the `a.b.` row with the exact `a.` row.

> [!decision] intermediate_parent_link = enclosing_roster Link the intermediate prefix
> to the enclosing roster and label its scope. For an agent page in publication hood
> `a`, render
> `| [a.b.](../../users/alice/machines/athena/hoods/a/README.md) (roster for a) | ancestor hood | — |`.
> Escape the roster name with the Markdown helpers.

> [!decision] intermediate_parent_link = publication_hood_only Render the intermediate
> prefix as plain text, e.g. `| a.b. | ancestor hood | — |`.

## Regression tests and documentation

1. In `tests/agents_sync/test_rendering_kinship.py`, update
   `test_projection_orders_ancestors_descendants_and_hood_groups` so `foo.bar.zed` keeps
   `foo.bar` and `foo` as ancestors and `foo.bar.alpha` as a direct neighbor. Replace
   the individual `foo.baz` row with parent prefix `foo`. The two-level `foo.bar` still
   shows `foo.baz` directly. Keep the root, lone agent, historical name, and session
   cases passing.
   - Adapt the brute-force `_reference_projection` independently. Enumerate actual
     direct neighbors after excluding all assigned nodes, including overflow, and
     compare the ordered parent prefixes separately from the individual rows. Cover
     repeated chain entries and four-level names.
   - Cover `a.b.c.d` with direct peers in `a.b.c` and parent rows `a.b.` then `a.`,
     including when an intermediate level has no extra peers. Check the selected link
     behavior, Markdown escaping, and parent-only section visibility when there are no
     individual groups.
   - Exercise more than 50 direct peers, descendants, and outer peers in the same
     fixture. Assert accurate overflow tails for the two expanded groups, no duplicates,
     and just one outer row without an outer tail. Keep the 3,000-node sort-key
     regression passing.
2. In `tests/agents_sync/test_rendering.py`, reproduce the screenshot in a synthetic
   unsplit `research` snapshot with more than 50 other-swarm agents. Check the six
   direct rows, including `plan` as one session with `active 1, completed 1`, one linked
   `research.` row, and no other-swarm names or overflow in `## Neighbors`.
   - Repeat with separate `research.78` and `research.0` publications and no root
     roster. Compare full rendering with targeted rendering given only the selected
     snapshot and complete machine summaries. The selected pages must be byte-identical
     and link `research.` to the machine index. Keep this target even if a bare
     `research` roster also exists. Verify state-only rendering with no summaries and
     `include_index_pages=False` emits the same selected pages while leaving existing
     indexes alone.
   - Check a nested `research.78.plan.sub` has `research.78.plan` as its direct hood and
     one row each for `research.78.` and `research.`, in order. Check links from solo,
     session, and member pages against the full payload using the existing relative-link
     test pattern. Assert the destination paths as well as their existence.
3. Refresh `tests/agents_sync/goldens/deep-session.md` and `active-no-chat.md`. In each,
   replace the three outer neighbors with one `foo.` row, retaining ancestor,
   descendant, and direct rows. Verify `solo.md`, `rootless-session.md`,
   `mixed-state-hood.md`, and `bead-linked-agent.md` remain unchanged.
4. In `docs/reference/agents/hood-sync.md`, update both the Neighbors bullet and the
   grouping paragraph under “Browsing page anatomy”. Explain the direct hood, caps and
   overflow links, session behavior, nearest-first parent rows, and the machine index
   for sharded research. Remove the claim of identical TUI grouping. Individual research
   neighbors stay in the swarm.

## Verification

Refresh the publication goldens with
`.venv/bin/pytest tests/agents_sync/test_publication.py --sase-update-agents-goldens`.
The fixture deliberately fails after writing changed files. Inspect the diff and require
a clean rerun without the flag, including the separate bead golden test.

```bash
.venv/bin/pytest tests/agents_sync/test_rendering_kinship.py tests/agents_sync/test_rendering.py tests/agents_sync/test_rendering_bead_links.py tests/agents_sync/test_publication.py tests/agents_sync/test_publication_hoods.py
just fix
sase tool run check
```
