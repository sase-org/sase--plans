---
tier: tale
title: Prepare the sase_blog_zettel album schema for anchor/fold triage
goal:
  The sase_blog_zettel album offers seed, anchor, fold, placed, later, and cut statuses
  with fork-shaped descriptions and regenerated track pages, ready for Bryan's record
  review.
size: small
decisions:
  fold_section:
    ask: Should the section description file each fold under its host anchor's section?
    choices:
      move:
        Cross-section folds move to the host's section and show on its track page during
        the sitting
      stay:
        Section stays the zettel's own topic; cross-section folds rely on the dated host
        note alone
    default: move
    why:
      the section track page is your teleprompter, and a fold missing from it silently
      drops
    answer: move
  torn_default:
    ask:
      Should the status description say to pick Fold when torn between Anchor and Fold?
    choices:
      fold:
        Status description says to pick Fold when torn, biasing review toward the 15–20
        anchor budget
      neutral:
        Status description names the four verdicts without a tie-break; judge each
        borderline card
    default: fold
    why:
      promoting a fold at the checkpoint is cheap; demoting an anchor cuts prose already
      written
    answer: fold
proposed_by: bbugyi200.athena.1kl
proposed_with: claude/opus
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-06 13:11:19
status: wip
---

# Prepare the `sase_blog_zettel` album schema for anchor/fold triage

## Goal

Bryan is about to review (triage) every record in the Bob vault album
`~/bob/sase_blog_zettel.md` into **anchor**, **fold**, **later**, or **cut**, as
recommended by the research report
`research:202612/sase_blog_anchor_fold_playbook/sase_blog_anchor_fold_playbook.md` (read
it with `sase artifact read` if any step below is unclear). Change only the album's
**schema** so the review has the right vocabulary:

1. Replace the dead `draft` and `ready` status choices with real `anchor` and `fold`
   keys (not a label-only rename — `choice.set` cannot rename a stored key, and a
   relabel would leave `status: draft` under an "⚓ Anchor" badge).
2. Rewrite the status field description from a maturity ladder ("Climb Seed → Draft →
   Ready → Placed") into a fork: each seed gets one triage verdict, and anchors and
   folds become `placed` once spine prose covers them.
3. Retune the `seed` and `placed` choice descriptions and the `section` field
   description for the new workflow.
4. Regenerate the album's stored track pages so `tracks/status/` holds exactly
   `seed, anchor, fold, placed, later, cut`.

No record changes: setting verdicts is Bryan's review, not this task.

## Verified state (planning snapshot, 2026-12-06)

- `bob albums list -f json` (bob 0.6.0): `sase_blog_zettel` has 70 records, all
  `status: seed`; `draft`, `ready`, `placed`, `later`, `cut` all at count 0; no child
  choices on `status`. Schema fingerprint at planning time was
  `sha256:8338d78c0a2e0119e6bcea2839f46830f5098117720ed6b82d0ca230226819c9` — **fetch it
  fresh**; do not reuse this value.
- Current status choice order: `seed, draft, ready, placed, later, cut`; field
  description
  `Climb Seed → Draft → Ready → Placed as it earns it; Later and Cut are parking.`
- Current section field description:
  `Pick the section whose argument the zettel makes, not every topic it mentions.`
- Track pages exist at
  `~/bob/sase_blog_zettel/tracks/status/{seed,draft,ready,placed,later,cut}.md`, all
  `current`, no orphans or edited pages.
- No live vault note other than the generated `draft.md`/`ready.md` track pages
  references `status: draft` or `status: ready` for this album.
- A `bob albums update sase_blog_zettel -d` dry run of the exact default-branch envelope
  below returned `ok: true`, `warnings: []`, derived keys `anchor` and `fold`,
  `newly_invalid: 0` on every op, and left the vault's HEAD and worktree untouched.

## Target `status` block and `section` description (default branches)

```yaml
status:
  required: true
  values:
    seed:
      label: 🌱 Seed
      description: A title and a real one-sentence claim; not yet triaged for this post.
    anchor:
      label: ⚓ Anchor
      description:
        Earns its own 100–300 word beat because the post or its folds lean on it;
        dictate it in the spine, never here.
    fold:
      label: 📎 Fold
      description:
        Earns 1–3 sentences inside a host anchor's beat; name that host in a dated note
        at triage.
    placed:
      label: 📌 Placed
      description:
        Covered by prose in the article spine, not just linked; edit the article from
        now on, not this zettel.
    later:
      label: ⏭️ Later
      description: Kept for a future post, not this one.
    cut:
      label: ✂️ Cut
      description: Dropped from this post, but kept on record.
  description:
    Triage each seed once into Anchor, Fold, Later, or Cut, taking Fold when torn;
    covered Anchors and Folds become Placed.
# ... claim unchanged ...
section:
  # ... every section choice unchanged ...
  description:
    Pick the section whose argument the zettel serves, not every topic it mentions; a
    fold shares its host's section.
```

Every description is one plain-text sentence of at most 119 characters, satisfying the
bob album description lint (aim ≤100, never >140, no newline, no restated own label).
`later` and `cut` keep their current text.

### Decision-dependent strings

> [!decision] torn_default = fold The status field description is
> `Triage each seed once into Anchor, Fold, Later, or Cut, taking Fold when torn; covered Anchors and Folds become Placed.`

> [!decision] torn_default = neutral The status field description is
> `Triage each seed once into Anchor, Fold, Later, or Cut; Anchors and Folds become Placed once prose covers them.`

> [!decision] fold_section = move The section field description becomes
> `Pick the section whose argument the zettel serves, not every topic it mentions; a fold shares its host's section.`
> Keep the envelope's final `field.set` op on `section`.

> [!decision] fold_section = stay **Omit** the envelope's final `field.set` op on
> `section`; its description stays
> `Pick the section whose argument the zettel makes, not every topic it mentions.` The
> step 2 diff check then expects no `section` change.

## Implementation

All commands operate on the Bob vault through the `bob` CLI, which owns locking,
pre-/post-sync, and the scoped vault commits. Do not hand-edit the album YAML, and do
not create commits in the sase repo — this task changes no sase-tracked files.

### 1. Preflight

Run `bob albums list -f json` and select the album whose `stem` is `sase_blog_zettel`.
Confirm:

- the `status` choices are still exactly `seed, draft, ready, placed, later, cut`;
- `draft` and `ready` both have `count: 0` and no children;
- no `anchor` or `fold` key already exists.

If any check fails (for example, Bryan already started triaging or renamed choices by
hand), **stop and report** what differs instead of improvising a new envelope. Save
`schema_fingerprint` for step 2.

### 2. Build and dry-run the envelope

Write the envelope to a scratch file outside the vault (for example under `/tmp`).
Generate the JSON with a short script so the emoji and en dashes stay exact UTF-8; never
interpolate it into a shell string. Op order matters: removes first, then adds at
positions 1 and 2 so declaration order becomes `seed, anchor, fold, placed, later, cut`
(track pages chain prev/next in declaration order and tallies read left to right).

```json
{
  "schema_version": 1,
  "expect": "<schema_fingerprint from step 1>",
  "ops": [
    { "op": "choice.remove", "field": "status", "value": "draft" },
    { "op": "choice.remove", "field": "status", "value": "ready" },
    {
      "op": "choice.add",
      "field": "status",
      "label": "Anchor",
      "emoji": "⚓",
      "position": 1,
      "description": "Earns its own 100–300 word beat because the post or its folds lean on it; dictate it in the spine, never here."
    },
    {
      "op": "choice.add",
      "field": "status",
      "label": "Fold",
      "emoji": "📎",
      "position": 2,
      "description": "Earns 1–3 sentences inside a host anchor's beat; name that host in a dated note at triage."
    },
    {
      "op": "choice.set",
      "field": "status",
      "value": "seed",
      "set": {
        "description": "A title and a real one-sentence claim; not yet triaged for this post."
      }
    },
    {
      "op": "choice.set",
      "field": "status",
      "value": "placed",
      "set": {
        "description": "Covered by prose in the article spine, not just linked; edit the article from now on, not this zettel."
      }
    },
    {
      "op": "field.set",
      "field": "status",
      "set": { "description": "<status field description chosen by torn_default>" }
    },
    {
      "op": "field.set",
      "field": "section",
      "set": {
        "description": "Pick the section whose argument the zettel serves, not every topic it mentions; a fold shares its host's section."
      }
    }
  ]
}
```

(Drop the final op when `fold_section = stay`; see the decision callouts above.)

Run `bob albums update sase_blog_zettel -d -f json -i <envelope>` and check:

- `ok: true`, `changed: true`, `error: null`, `warnings: []`;
- `derived_keys` names `anchor` and `fold` for the two `choice.add` ops;
- every `per_op` entry has `newly_invalid: 0`, and both removes say "was unused";
- the `sase_blog_zettel.md` diff touches only the `status` values block, the `status`
  description, and (when `fold_section = move`) the `section` description.

### 3. Apply

Rerun the same command without `-d`. Confirm exit 0 and one new vault commit
`albums: update sase_blog_zettel.md (…)`. Keep the returned `inverse_ops` and
`after_fingerprint` and include them in your final report as the undo recipe:
`{"schema_version": 1, "expect": "<after_fingerprint>", "ops": <inverse_ops>}` piped to
`bob albums update sase_blog_zettel`, followed by `bob albums sync`.

If the apply refuses on a fingerprint mismatch, repeat step 1; continue only if the
preflight checks still pass, otherwise stop and report.

### 4. Regenerate track pages

`bob albums update` never writes track pages; `bob albums sync` is their only writer
(bob-cli decision `album-tracks-are-stored-projections`). Run `bob albums sync -d` and
confirm the planned track changes for this album are: delete
`sase_blog_zettel/tracks/status/draft.md` and `ready.md` (Bob-written, so sync owns
their deletion), create `anchor.md` and `fold.md`, and update neighbouring status pages'
walk lines and `summary:` (`seed.md`, `placed.md`). Unrelated albums may also show
pending changes; that is fine — sync is vault-wide. Then run `bob albums sync` for real.

### 5. Verify

- `ls ~/bob/sase_blog_zettel/tracks/status/` lists exactly
  `anchor.md cut.md fold.md later.md placed.md seed.md`.
- `bob albums check -f json`: no findings for `sase_blog_zettel`; its `tracks.state` is
  `current` with `orphan: 0`, `edited: 0`, `stale: 0`, `missing: 0`.
- `bob albums list -f json`: status choices in order
  `seed, anchor, fold, placed, later, cut` with counts `70, 0, 0, 0, 0, 0`; descriptions
  match the target block; all 70 records still `seed`.
- `anchor.md` front matter has `title: ⚓ Anchor` and the anchor description as its
  `summary:`; its walk line links back to `‹ 🌱 Seed`, up to the album, and on to
  `📎 Fold ›`.
- The record index callout in `~/bob/sase_blog_zettel.md` still reads
  `70 zettels · 🌱 70 seed`.
- Dry-run (`-d`, never applied) the playbook's triage command to prove the new key is
  accepted end to end:
  `bob records update zettel plan_gates_have_five_outcomes --set status=fold --note "Folds into [[sase_blog_zettel/plan_mode_is_a_gate]]" -d`
  — it must print the planned note with `status: fold` and write nothing.
- `git -C ~/bob status --short -- sase_blog_zettel.md sase_blog_zettel/` is empty after
  the two bob commits.

## Out of scope (leave for Bryan's review)

- **Setting any record's status.** Triage is the review this prepares for.
- **Section choices** (labels, keys, descriptions, parents): they describe scope, not
  workflow, and the playbook settles headings from anchors-per-section counts at the
  whole-read checkpoint.
- **`claim` field, album `summary`, album body bullets, and `sase_blog_zettel.base`**:
  already consistent with the new workflow (the body already says prose belongs in
  `sase_blog_contents`; the "🧭 By section" view already hides `later`/`cut`).
- **A `host` field or any new Bob feature**: the playbook records a fold's host as a
  dated note; adding fields before the corpus needs them runs against
  `decisions:corpus-before-mechanism` (applied here by analogy).
- **The lone `## Draft` section** in `skills_should_be_procedural_memories`: record
  content, reviewed during triage.
- **`~/bob/sase_blog_drafts.md`**: its `^prj` outcome ("Cut or draft all records") and
  35 blocked "Draft or cut" tasks still encode the retired per-card model. The playbook
  suggests rewording the outcome to "Place, later, or cut every card", but that is GTD
  project restructuring outside the album note; mention it in the final report as a
  follow-up for Bryan rather than editing it.
- bob-cli, bob-plugins, and sase source code: no changes.

## Governing decisions

- bob-cli `album-choices-carry-descriptions` and `album-fields-carry-descriptions`:
  every new choice and every edited field carries one plain-text sentence; satisfied by
  the envelope.
- bob-cli `album-tracks-are-stored-projections`: track pages change only through
  `bob albums sync` (step 4).
- `decisions:corpus-before-mechanism`: context for adding no new fields.
- No sase decision governs the Bob album schema (sase decisions roster audited at
  planning time).
