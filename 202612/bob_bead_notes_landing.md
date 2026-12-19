---
tier: tale
title: Finish Bob bead note/image mirroring gaps, E2E proofs, and sase-20v.1 closeout
goal:
  Non-PNG Bob task images mirror cleanly through the host uploader, permanent import
  failures hold visibly with SASE imports kept in sase_api.py, public_images = existing
  is documented in plugin defaults/schema/README, all Section 6 source-backed E2E reader
  and privacy proofs pass, and epic sase-20v.1 plus sponsoring task sase-20v close
  cleanly.
size: medium
proposed_by: bbugyi200.athena.sase-20v.1.land
proposed_with: agy/gemini-4-neon-xhigh
bead: sase-20v.1
status: done
---

- **PARENT:**
  [202612/bob_bead_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_bead_notes.md)
- **BEAD:**
  [sase-20v.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-20v/sase-20v.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-20v.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20v.1.land.md)
- **COMMITS:**
  - [ce2bd52](https://github.com/sase-org/sase--plans/commit/ce2bd5252cf946e231bdf63d49f550811150a507)
    — chore(plans): mark bob_bead_notes epic and landing plans done

# Finish Bob Bead Note/Image Mirroring Gaps, E2E Proofs, and Epic sase-20v.1 Closeout

## Context

The landing audit of epic `sase-20v.1` (implementing `plan:202612/bob_bead_notes.md`,
parent task `sase-20v`) verified all six phases across `bob-cli` (`10006588`),
`sase-core` (`2e0a4fa2`), `sase` (`08978cd447`), and `sase-bob` (`2b6739a`, `c315f98`,
`8f0f5f2`), verified post-epic commits have no integration conflicts, verified
`just symvision` is clean with zero `--epic-symbol` entries, verified both
`DISCOVERED ISSUE` notes on `sase-20v.1` were resolved in `8f0f5f2`, and completed
follow-up triage for all seven child `PROPOSED FOLLOW-UP:` entries (recorded on
`sase-20v.1`, `bob-cli-113`, `sase-20t`, `sase-200`, and `sase-20u`).

The audit uncovered four remaining epic-caused gaps that must be fixed and proven before
closing `sase-20v.1` and settling its parent task `sase-20v`. This tale implements only
those remaining items and finishes the landing itself.

### Governing decisions

- Final reviewer decision on `sase-20v.1`: `public_images = existing` — treat
  `bob_sase.public_ok` as standing owner authorization for attached images on dispatched
  tasks; document the expanded meaning in plugin defaults, config schema, and docs; do
  not add `public_images_ok`.
- `decisions:guarded-recipes`: run `sase tool run check` in each edited repo (never bare
  `just check`).
- `decisions:check-full-is-explicit`: do not run `just check-full`.
- `decisions:project-labels-never-keys`: use project display names, never directory
  keys, in diagnostics.
- `decisions:machine-link-writes-off-primary`: retain the existing machine store, lock,
  publish, and convergence path.
- `decisions:rust-core-required`: keep shared policy and canonical extension rules
  backed by `sase-core`.
- `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`: finish through `/sase_final` so the
  host commits every modified repository.

Use `/sase_repo` to open `sase-bob`, `sase-core`, `bob-cli`, `sase-research-artifacts`,
and `chezmoi` (do not locate or clone sibling checkouts directly) and read each opened
repo's `AGENTS.md` before editing.

## 1. Fix non-PNG image mirroring and snapshot/recovery edge cases (`sase-bob`)

Currently `src/bob_sase/draft.py` hardcodes `image_label(index)` as
`f"image-{index}.png"`, even though `_image_mime()` detects non-PNG formats
(`image/jpeg`, `image/gif`, `image/webp`). Meanwhile
`sase.bead.attachments.task_import.prepare_task_image_import` normalizes
`candidate_name` to the probed MIME type's canonical extension (for example
`image-1.jpg` for JPEG, verified by `test_wrong_extension_is_normalized_to_magic_mime`
in `sase`). Because `src/bob_sase/store.py::_check_wire` requires
`wire["name"] == item.name`, every non-PNG task image fails permanently with
`image_refused` on the real `HostUploader`.

- In `src/bob_sase/draft.py`:
  - Extend `_image_mime(data)` to recognize BMP (`BM`), TIFF (`II*\x00` / `MM\x00*`),
    and ISOBMFF HEIC/HEIF/AVIF alongside PNG, JPEG, GIF, and WebP.
  - Add a canonical MIME-to-extension mapping matching `sase-core`'s
    `CANONICAL_EXTENSIONS` (`image/png -> png`, `image/jpeg -> jpg`, `image/gif -> gif`,
    `image/webp -> webp`, `image/bmp -> bmp`, `image/tiff -> tiff`,
    `image/heic -> heic`, `image/heif -> heif`, `image/avif -> avif`, defaulting to
    `png` when no image bytes were exported).
  - Update `image_label(index, ext="png")` and `_name_images` so distinct exported
    images receive `image-N.<ext>` names consistent across `ProjectedImage.name`, the
    quoted `Notes:` labels, and `initial_note`'s `@attachment:image-N.<ext>` tokens.
  - Update `_image_embeds(text)` to skip remote (`://`) and `data:` targets so 1-based
    `embed_position` stays aligned with `bob-cli`'s `image_embeds` when a note mixes
    remote and local image embeds (while `clean_line` continues stripping all remote
    links/images).
  - In `Drafter._draft`, increment `self.counts["adopted"]` only after
    `recovered_draft_matches` and `verify_recovered` succeed (so a held recovery does
    not count as adopted).
  - In `Drafter._draft` and `Reactor._draft_redo`, when re-reading the task before
    `upload_all`, also require `current.digest == line.digest` (in addition to existing
    drift/destination checks) so an edit to notes or image embeds between export and
    upload never pairs old exported bytes with a changed task snapshot.
- Update `tests/test_draft.py` (including
  `test_projection_reuses_a_name_for_repeated_bytes` for `image-2.jpg`) and add unit
  tests for mixed remote+local embeds on one note line, held-recovery `adopted == 0`,
  and digest change between export and upload.

## 2. Fix `HostUploader` error mapping and keep SASE imports inside `sase_api.py` (`sase` + `sase-bob`)

- In `sase`:
  - Add a public
    `confirm_prepared_task_image(prepared: PreparedTaskImageImport) -> None` helper in
    `src/sase/bead/attachments/task_import.py` and re-export it from
    `src/sase/bead/attachments/__init__.py`, delegating to
    `confirm_digest_in_store(...)` after verifying the prepared object's target store
    and tier.
  - Add unit coverage for `confirm_prepared_task_image` in
    `tests/test_bead/test_task_image_import.py`.
- In `sase-bob`:
  - Move all lazy `sase.*` imports for task-image preparation, upload, confirmation,
    provenance, and machine identity out of `src/bob_sase/store.py` into
    `src/bob_sase/sase_api.py` (honoring `plan:202612/bob_bead_notes.md` section 5:
    _"Keep SASE imports in `sase_api.py`"_), calling the public
    `confirm_prepared_task_image` instead of private
    `sase.bead.attachments._task_import_stores`.
  - Fix `HostUploader.prepare` error classification so permanent SASE import failures do
    not retry forever as transient `store_unavailable`:
    - `TaskImageValidationError` (including `rule=None` empty/corrupt/unreadable
      streams) and `TaskImagePolicyError` raise permanent
      `StoreError("image_refused", ..., transient=False)`.
    - `TaskImageStoreError` (disabled `attachments` role, unavailable/unconfigured
      public sidecar, wrong remote role, public/private visibility mismatch) raises a
      permanent `StoreError("image_refused", ..., transient=False)` (or
      `"store_unknown"` when destination visibility/store cannot be verified), so a
      public image request stops visibly before claim instead of deferring indefinitely.
    - Keep `TaskImageUploadError` and genuine I/O/network transport errors transient
      (`upload_incomplete` / `store_unavailable`).
    - Ensure error messages never include raw vault paths, filenames, or image bytes.
  - Add tests in `tests/test_store.py` and `tests/test_sase_api.py` proving:
    - Real JPEG bytes prepare, upload, and confirm through `HostUploader` +
      `sase.bead.attachments.task_import` with `wire["name"] == "image-1.jpg"`.
    - `TaskImageValidationError(rule=None)` and `TaskImageStoreError` yield permanent
      holds with sanitized messages.
    - `src/bob_sase/store.py` contains zero `sase` imports.

## 3. Document `public_images = existing` in defaults, schema, README, and docstrings (`sase-bob`)

- Update `src/bob_sase/default_config.yml` (`bob_sase.public_ok` comment),
  `src/bob_sase/config.schema.json` (`bob_sase.public_ok.description`), and `README.md`
  (`bob_sase.public_ok` snippet comment and explanation) to document that `public_ok`
  authorizes public bead stores to receive sanitized Bob task text, notes, and attached
  images on dispatched tasks, while private bead stores keep attachments private even if
  their project is listed in `public_ok`.
- Update stale pre-Phase-6 docstrings in `src/bob_sase/draft.py` (module docstring and
  `WorkerSnapshot.of`) and `src/bob_sase/store.py` (module docstring) so they reflect
  that live dispatch and redo now use `prepare_bead_projection` and `store.py`.
- Add/update assertions in `tests/test_entry_points.py` or `tests/test_config.py`
  checking that `config.schema.json` documents attached images for `bob_sase.public_ok`.

## 4. Prove all remaining Section 6 acceptance criteria in source-backed E2E (`sase-bob`)

Follow `tests/e2e/README.md` to build the debug `bob` binary from the opened `bob-cli`
checkout (`cargo build --locked --bin bob`) and set up `sase-bob/.venv` against the
workspace `sase`, opened `sase-core`, and opened `sase-research-artifacts`.

Extend `tests/e2e/real_sase_privacy.py` and `tests/e2e/test_real_sase_privacy.py` (using
isolated local remotes, synthetic PNG and JPEG fixtures, and fresh reader caches without
touching Bryan's vault or live config) to prove every remaining Section 6 requirement:

1. **Two distinct text notes, width-aliased image-only note with zero open requirements,
   and real JPEG attachment:**
   - Verify a task with two distinct text notes preserves both notes on the first
     `sase bead read`.
   - Verify a task with **no open requirements** and a single image-only note using a
     width alias (`![[img/<name>.png|400]]`) yields a named `@attachment:image-1.png`
     attachment and clean quoted note without leaking source paths.
   - Verify a task with a real synthetic JPEG image mirrors as `@attachment:image-1.jpg`
     with matching JPEG bytes in the destination attachment remote.
2. **Allowlisted public bead page, anonymous public URL mapping, CLI roster, and CLI
   retrieval:**
   - Render/refresh the allowlisted public bead's Markdown page (`pages/<id>/README.md`)
     and assert it links to the expected public object URL
     (`https://raw.githubusercontent.com/...`).
   - Map that public URL to the sandbox's public `attachments` remote (anonymous read)
     and compare the fetched bytes byte-for-byte with the fixture.
   - Verify the CLI roster (`sase bead attachment list <id> -P <public-project>`) and
     attachment retrieval (`sase bead attachment path <id> <name> -P <public-project>`)
     from a **fresh reader cache** (empty local attachment CAS) return exact fixture
     bytes.
3. **Private bead (including a mixed-visibility project with another public output
   store), no public URL on rendered page, authorized second reader, and
   unknown/refused/stale no-public-write:**
   - Prove a private bead store in a project that also has another public output store
     (for example public `primary`, `plans`, or `agents`, with the project in
     `public_ok`) attaches images strictly privately, renders a bead page with **no**
     public object URL (`raw.githubusercontent.com` absent), and writes **no** object to
     any public attachments remote.
   - Prove an **authorized second reader** (separate `SASE_HOME` / empty local
     attachment cache) fetches the private bytes via `sase bead attachment path` and
     matches the fixture bytes.
   - Prove **unknown** visibility, **refused** destination (public project not in
     `public_ok`), and **stale** destination/digest image tasks produce **zero** writes
     to any public store or public attachments remote.
4. **Replayed ticks:**
   - Prove replaying dispatch ticks on an already-drafted/claimed image task yields one
     bead, one image roster, and one claim (alongside the existing redo snapshot,
     `derives-from` lineage, and unchanged generation-1 checks).

## 5. Verification

- In `sase`: run `sase tool run check` (per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`; do not run `just check-full`).
- In `sase-bob`: run `sase tool run check` (with source `sase`, matching `sase-core`,
  and `sase-research-artifacts` installed) and run the affected source-backed `just e2e`
  suite:
  - `tests/e2e/test_real_sase_privacy.py`
  - `tests/e2e/test_privacy_timing.py`
  - `tests/e2e/test_crash_suite.py`
  - `tests/e2e/test_real_sase_redo.py`
  - `tests/e2e/test_real_sase_plans.py`
  - `tests/e2e/test_real_sase_research.py`

## 6. Closeout of epic `sase-20v.1` and parent task `sase-20v`

Perform the full closeout in this same turn after all code and tests pass (do not wait
for, or order closeout after, this turn's own commit SHA, push, or CI result):

1. Run `sase bead epic-symbols sase-20v.1`. Resolve or re-key every listed entry so zero
   entries remain for `sase-20v.1` or its phases.
2. Record the return on sponsoring parent task `sase-20v` **before** closing
   `sase-20v.1` (because `sase-20v` has `close_requires_return: true` and
   `close_on_delegated_child: true`), respecting the 160-character `-s` and
   240-character `-v` limits and citing already-landed commits plus the epic plan ref:
   ```bash
   sase bead return sase-20v -o done \
     -s "Mirror Bob task notes and images into SASE beads with per-store visibility and privacy proofs" \
     -v "Run sase bead read and sase bead attachment list/path on a new Bob bead; check sase-bob just e2e privacy/reader proofs" \
     -e 08978cd447e87a7aa5b05a59a93c70d4a4ec83aa \
     -e https://github.com/bobs-org/sase-bob/commit/8f0f5f2305f3fe6bb0f864ac09e180c4992f12d8 \
     -e https://github.com/bobs-org/bob-cli/commit/10006588dc0d294ec8987add251de85a97885bbb \
     -e https://github.com/sase-org/sase-core/commit/2e0a4fa210b971d40d898478b79e168eb3f4343f \
     -e plan:202612/bob_bead_notes.md
   ```
3. Close epic `sase-20v.1` normally (never use `--force`):
   ```bash
   sase bead close sase-20v.1 --note "<concise summary of landing fixes, E2E proofs, and verification runs>"
   ```
4. Run `just symvision` in `sase` to confirm the whitelist is clean.
5. Inspect `sase bead read sase-20v.1 -r "Confirm epic plan path for status update"` and
   set `status: done` in the frontmatter of the epic plan file
   `plan:202612/bob_bead_notes.md` (open `plans` via
   `sase repo open plans -r "Set status: done on 202612/bob_bead_notes.md"` and edit
   `202612/bob_bead_notes.md`).
6. Inspect the parent task with
   `sase bead read sase-20v -r "Verify parent task state after closing sase-20v.1"`.
   Confirm whether delegated parent close already closed `sase-20v`; if `sase-20v` is
   still open, close it normally (never use `--force`) with
   `sase bead close sase-20v --note "<what was verified>"`.
7. Finish through `/sase_final`, declaring a `commit` action for every modified
   repository (`sase`, `sase-bob`, and `plans` as surfaced by
   `sase final context -f json`).
