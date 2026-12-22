---
tier: tale
size: small
title: Hide Related lines that name nothing in the Bob Task section
goal:
  The Bob Task section of a bead shows a Related block only when at least one line in it
  tells the reader which task or note is meant.
proposed_by: bbugyi200.athena.sase-22y--review
proposed_with: codex/gpt-6.3-astra
bead: sase-22y
create_time: 2026-12-22 08:35:58
status: wip
---

- **BEAD:**
  [sase-22y](https://github.com/sase-org/sase--beads/blob/main/pages/sase-22y/README.md)

# Hide Related lines that name nothing in the Bob Task section

All code changes for `sase-22y` belong in the linked repo `sase-bob`.

## Problem

The screenshot on the bead circles three lines in the **Bob Task** section.

```text
Related:
Links:
- bob [next]
```

The link points to another task in the same note. The line repeats the note name from
the `Task: … · in bob ‹ dev ‹ root` header and adds a lane. Neither tells the worker
which task to look at.

Bob's link format explains why this is common.

- Bob writes managed links (Depends On, Blocks, Links, Linked From) without an alias. A
  read-only count of the vault found 2,520 of them, and none had an alias.
- For a resolved link with no alias, `bob agents requests` sets `display` to the note's
  stem. An explicit alias supplies its own display text.
- `sase-bob` renders `display` plus the lane, so the line reads `bob [next]`.
- If the note cannot be resolved, the fallback display is the note name as written, with
  no stem or lane. If the note exists but its block is missing or duplicated, Bob can
  still supply a stem with `kind: missing` or `kind: ambiguous`.

Keep linked task titles off beads, as specified by `LinkTarget` in
`src/bob_sase/models.py`. A linked task may never have been sent to SASE. Stripping
links with `clean_line()` and masking known paths with `protect()` would still publish
its ordinary title text on public beads. Never fall back to `target.title` or a target
locator to fill a bare line.

## Fix

The text is built once, in `sase-bob`, and stored on the bead. The TUI, bead pages, and
`sase bead read` all show that stored text. Fixing the generator therefore fixes every
surface, and a filter in the sase TUI would fix only one.

Use `/sase_repo` to open `sase-bob` and work in the printed path.

### 1. `src/bob_sase/mirror.py`

Add one predicate to `SurgicalLinks` that says whether a Related line names its target.
Move the private check out of `render_target` into a small helper so both share it.

| Target                                                 | Keep the line?                                                         |
| ------------------------------------------------------ | ---------------------------------------------------------------------- |
| Private source or mail (`[private link]`)              | No                                                                     |
| `missing` or `ambiguous`                               | No                                                                     |
| Task with a bound bead                                 | Yes, use the existing `_bound_bead_id` lookup by locator or agent stem |
| Whole-note link (`kind` is `note`, no `fragment_kind`) | Yes if the existing label `display or target.stem` has text            |
| Unbound task or note fragment (block or heading)       | Only if `display` has text and differs from the note stem              |

Check the rows in order so privacy wins even for bound tasks. Ignore surrounding
whitespace when testing for text and comparing labels. A resolved target with no stem
can still have a useful display, as in the existing `Closed` fixture. A lane or a
generated placeholder alone never qualifies.

In `_Renderer._related_section`, skip a target that fails the predicate before appending
a line or collecting a bead ID. This replaces the check against the rendered string
`"[private link]"`. The existing code already leaves out a kind heading with no items
and omits `Related:` and its blank line when every kind is empty. Keep the wording, lane
and order of the remaining lines.

Preserve `related_beads` in first-seen order, deduplicated by (kind, bead ID). Each
non-private binding still contributes an entry. The draft writes the SASE `related` link
when the destination store can resolve the bead. Apply the text filter to all four
headings. Dependency checks in scan and claim use Bob's eligibility and blocked reason
independently of the displayed lines.

Do not change `render_target` output for inline links in titles, requirements, or notes.
There a placeholder marks a gap in a sentence, so it has to stay. The local `#bob`
prompt never renders Related and is also unchanged.

### 2. `tests/test_mirror.py`

Use `_capable` and `_link_target` with the same flat relation targets as the existing
tests. Compare the whole `mirror.text` for the screenshot and mixed groups to catch
stray headings and blank lines. Check that the mirror has no holds.

- Reproduce the screenshot with one `links` target with `kind: task`, `display` and
  `stem` both `bob`, `fragment_kind: block`, and `lane: next`. Give it a synthetic title
  and locator and assert neither leaks. Include metadata and a note. Assert there is no
  `Related:`, exactly one blank line separates the metadata from `Notes:`, and
  `related_beads` is empty.
- The same target with a bound bead keeps `- bob (bead:<id>) [next]` and its
  `related_beads` entry. Exercise locator-only and agent-stem-only bindings.
- Mix the bare task with an unbound task whose explicit display differs from its
  populated stem. Only the named task and its lane remain.
- Hide a `missing` target with no stem. Also test a missing or ambiguous block with a
  known stem and a distinct display to verify that resolution takes precedence.
- Keep a whole-note link whose display is its stem. Omit an unnamed note with neither
  display nor stem, and omit blank or whitespace-only fragment labels.
- For a note block or heading, hide the bare stem and keep a distinct alias.

Two existing tests assert the old behavior and need updates.

- `test_surgical_rewrites_bound_beads_and_renders_relations` already covers two kinds.
  Its ambiguous and mail targets disappear along with `Links:`. Keep both `Depends on:`
  lines, including `- Closed [done]`, and the existing bead tuple.
- In `test_private_link_omits_bound_bead_from_related`, assert that both `Related:` and
  `[private link]` are absent and `related_beads` is still empty.

Keep `test_surgical_relation_headings` (a named whole note under each heading) and
`test_surgical_target_classes` (inline links) passing unchanged.

### 3. Docs

- In “Task mirrors” in `docs/bob-contracts.md`, replace the sentence that says Related
  renders each managed-line target with the rule above. Say that inline links keep their
  placeholders.
- In “What those parts contain” in `docs/dispatch.md`, say Related appears only when a
  line names its target.

## Effects to expect

- Beads that already exist keep their stored text. Only new drafts and redos change.
- For a previously drafted request whose text changes, `sase bob mirror` can show a new
  computed digest alongside the unchanged stored digest. The retry path (`_bridge_facts`
  in `sase_api.py`) ignores prose fields, so this text change alone cannot hold or
  duplicate a draft.

## Verify

1. In the `sase-bob` checkout, run `just install-venv`, then `just fmt`, then
   `sase tool run check` (`decisions:guarded-recipes`). If the published sase is too old
   for the tests, set `SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH` to source checkouts
   as CI does, then repeat from `just install-venv`.
2. On athena, compare the read-only preview before and after the change using
   `.venv/bin/sase bob mirror 'bob.md#^download-from-mac-ci'` in the checkout. Expect
   `Related:` / `Linked from:` / `- bob [done]` to disappear while the title, header,
   metadata and notes stay the same. If that task has changed since,
   `sase_bob.md#^how-to-sase-gateway` is a second example.

Never edit vault files. Do not reinstall sase or its plugins globally
(`decisions:global-install-is-human-only`).

## Finish

After implementation and verification, record the return, then close the bead. Use this
plan's SASE ref as evidence because the host creates the commit after the turn ends
(`decisions:host-owned-completion`).

```bash
sase bead return sase-22y -o done -s '<one line>' -v '<how Bryan checks it>' -e <plan ref>
sase bead close sase-22y --note "<what you verified>"
```

The `-v` line should tell Bryan to update sase on each machine that dispatches Bob tasks
(athena and apollo), then send a task linked only to tasks without aliases or bound
beads. Its Bob Task section should have no Related block.

## Out of scope

- Rewriting the text of beads that already exist.
- Changing how Bob writes managed links, or the `bob agents requests` JSON.
- The `Related:` / `Links:` heading layout when there is something to show.
