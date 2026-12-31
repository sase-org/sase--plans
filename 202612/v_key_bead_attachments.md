---
tier: tale
size: medium
title: Open bead attachments with the v key
goal:
  Pressing `v` on an agent numbers every file attached to its bead, and picking a number
  opens that file in the right viewer, whatever type it is.
proposed_by: bbugyi200.athena.sase-2ab--review
proposed_with: codex/gpt-6.3-astra
bead: sase-2ab
create_time: 2026-12-31 15:21:48
status: wip
---

- **BEAD:**
  [sase-2ab](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2ab/README.md)

# Open bead attachments with the `v` key

## Problem

On the Agents tab, `v` puts `[N]` markers on plans, beads, files, memory reads and
commits in the detail panel. It skips files attached to the agent's bead. In Bryan's
screenshot the `BEAD` lane shows `- image-1.png` under the Bob task's `Notes:`, with no
number beside it, so there is no way to open the image from there.

Bead: `sase-2ab`. The request: "Like images, for example, but all attachment types
should be supported."

## What Bryan will see

After pressing `v` on an agent whose bead has files:

```
▾ BEAD · ◆ task sase-2ab
    Task Title: Add support to the `v` keymap for bead attachments!
      Bob Task: │ Notes:
                │ - [1] image-1.png
   Description: ▸ 16 lines (zz to show)
         Notes: ▸ 3 lines (zz to show)
   Attachments: [1] 🌐 image-1.png · 2880×1740 · 677.255 KiB
                [2] 🔒 trace.zip · 1.2 MiB
```

- A new `Attachments` row lists the bead's files even outside hint mode. It shows the
  first five at rest. Press `zz` before `v` to see and number the full list.
- A file named in the lane's text gets the same number beside its name. This is the spot
  circled in the screenshot. One file has one number, however often it is named.
- `1` opens the file, `1@` opens the read-only snapshot in the editor, and `1%` copies
  its path. Ranges and mixed picks such as `1 3` or `1-4` work as for other hints.

| Attachment                                    | What `1` does                             |
| --------------------------------------------- | ----------------------------------------- |
| Supported image, supported video or PDF       | Opens in the terminal media viewer        |
| Any UTF-8 text, with or without an extension  | Opens in the pager, with escapes stripped |
| Anything else (zip, audio, HEIC, SQLite, ...) | Opens a pager card with its type and path |
| Not on this machine yet                       | Downloads it first, then does the above   |
| Cannot be fetched                             | Shows a toast that says why               |

## Facts the design rests on

All of these were checked against the current code.

- `attachment:<bead-id>/<name>` is already a canonical ref, registered in sase-core.
  `materialize_attachment_view()` in `src/sase/bead/attachment_resolve.py` turns one
  into a local path and downloads the bytes when needed. Attachment names are limited to
  `[A-Za-z0-9._-]`, so the ref round-trips. No sase-core change is needed
  (`decisions:rust-core-required`).
- `bead:<id>` hint targets already travel through `v` as strings
  (`src/sase/ace/tui/bead_hint_targets.py`). Attachments can follow the same path.
- **Local files can be refused.** `materialize_attachment_view()` accepts only `cached`.
  It raises "unavailable offline" for `pending_upload`, `local_only`, `origin_only` and
  `blocked` even when the bytes are verified on disk. A pending or blocked upload can
  also outlive its local file, so the state alone cannot prove the file is there.
- **The file type can get lost.** `_view_files_with_artifact_file_viewer` passes
  `kind="file"` for everything except images. The viewer loop recognizes videos before
  following symlinks. But `render_artifact_file_pages` follows the link first, sees a
  digest with no extension and returns no pages for a PDF passed as `"file"`. Even the
  view name can lack an extension. The bead records a MIME type in that case.
- **A PDF picked alone goes to the pager today.** Only an image or video in the
  selection triggers the media viewer. Otherwise the pager reads the PDF as UTF-8.
- Opening takes about 0.7 to 1 second in a warm process even when the file is local,
  mostly reading the bead. It must stay off the event loop.

## Design

### 1. Carry attachments to the lane

- Add `attachments: tuple[BeadNoteAttachment, ...] = ()` to `BeadSummary` and to
  `ResolvedPlanAssociation` in `_agent_associated_plan_types.py`.
- Fill both from `tuple(roster_for_issue(issue).values())`, imported where it is used.
  The latest note wins for each name and `+1` evidence takes precedence over notes. Set
  it in `_plan_free_bead_summary` (tasks and flags) and in both
  `_resolve_bead_*_association` functions (phases).
- In `resolve_phase_plan_enrichment`, copy the attachments onto the phase summary under
  the same identity check that `_phase_notes_from_association` uses. Keep them even when
  the parent plan is missing or unreadable. Never borrow the parent's files. Phase rows
  that avoid a bead lookup today must still avoid it.
- This runs in the existing header worker. The summary's content token already covers
  every `BeadSummary` field, so a new attachment refreshes the lane with no cache work.

### 2. Draw the row and the markers

Put the helpers in a new `prompt_panel/_agent_bead_attachments.py`:

- **Row builder.** One line per file, using `attachment_summary_parts()` so the text
  matches the clan card. It reads stored metadata only. Rendering must not stat files.
- **Marker function.** Inserts `[N] ` before each whole-name mention in a `Text`, and
  treats `@attachment:<name>` as one mention. Match longest names first. Do not match
  inside a longer filename or a path (`/tmp/image-1.png`, `my-image-1.png`,
  `image-1.png.bak`), but do match before sentence punctuation (`see image-1.png.`).

In `_agent_bead_section.py`:

- Add an `Attachments` field straight after `Notes` for task, flag and phase beads. The
  label is no wider than the existing ones, so columns do not move.
- At the resting fold level show the first 5 files, then
  `+N more attachments (zz to show)`. Expanded levels show all of them. Include this in
  `bead_summary_has_foldable_rows`.
- Give `ResponsiveBeadSection` an `attachment_hints: dict[str, int]` (name to number).
  When it is set, mark the row, the sections (through `BeadSectionValue`),
  `Description`, `Notes` and `+1 Evidence`. Mark the visible, tinted lines before
  wrapping so both logical text and the rendered rail keep the same numbers, styles and
  indentation.

In `append_bead_lane` (`_agent_context.py`), allocate one `attachment:` target per file
in order of first visible mention, including the list itself, before numbering the epic
plan. A sixth file named in visible Bob Task text still gets a number there. Files
hidden everywhere get no number until expanded. Build the mapping once and reuse it on
reflow. A name that cannot round-trip through a ref still gets an unnumbered row.

### 3. Open what was picked

- Add `attachment_hint_target()` next to the bead helpers in `bead_hint_targets.py`. Use
  the core parser to build the ref. Reuse `split_attachment_ref()` to read it. Leave
  these strings in `ViewRequest.files` so ranges and mixed picks keep their order.
- In the existing `materialize_selected_view_files` worker, handle the `attachment:`
  prefix before any path checks. Get the project key from the already captured
  `CapturedLinkContext.project_file` with `project_file_parent_name(...) or None`. Retry
  without the key only if routing fails or the bead is absent. Once the bead is found, a
  missing name or a fetch error belongs to that bead. Warn for that pick and continue
  with the others.
- Return the original view paths in `MaterializedReports.files` for `@` and `%`. Keep
  each attachment's ref and MIME type alongside its path for viewing. Skip content
  previews for editor and copy requests. For a view request, classify non-media
  attachments and prepare their pager sections off-thread before dispatch.
- In `_finish_view_request`, route supported images, videos and PDFs to the media
  viewer. Use `artifact_file_view_mode` on the view name. For attachments without a
  recognized media suffix, also check the extension given by the existing Rust
  `attachment_canonical_extension` binding for the stored MIME type. Apply the same
  viewer support check to that extension. Keep the original view path.
- Pass that mode as `kind` to `_view_files_with_artifact_file_viewer` for each file,
  keeping `"file"` for plain text. This also routes ordinary PDF hints to the viewer.
  Open only the selected files. The pager's `viewable_media_specs()` would add other
  media from the bead. Skip binary attachments picked with media and say so in a toast.
- In `build_pager_document`, insert each attachment's prepared section at its position
  among the files. Pass only ordinary paths to `document_from_paths`, which otherwise
  reads even a large binary as text. Keep existing bead and commit sections in place.
- If resolving attachments takes longer than 1.5 seconds, show one
  `Fetching attachment…` toast. Cancel the timer when the request ends.

### 4. Fix the shared resolver

These changes also improve attachment links in the pager and `sase artifact open`.

- Keep the path-only API of `materialize_attachment_view()`. Factor out the part that
  opens one record from a resolved roster. A range can then share one bead read and one
  forced fetch context per bead within the request, and retain the record's MIME type
  without a second lookup.
- Pass the record's `visibility` to the availability check. Accept the four additional
  states above when the local object verifies and `attachment_view_path()` succeeds.
  Share the state list with `attachment_status_lines()`. Keep refusing `purged` and
  `corrupt`. Build errors inside the fetch context so `attachment_badge()` can name the
  origin or denying store. Keep the `%dispatch` hint for `origin_only`.
- Share the non-media section builder from `_resolve_attachment_artifact_link`
  (`src/sase/pager/_resolve_artifact_refs.py`) between pager links and `v`. Give it the
  ref, path, link context and optional MIME type. Use `binary_card_document()` for
  binaries, preferring the stored type and guessing from the name when absent.
- Try sanitized UTF-8 before relying on the extension. Preserve long lines in the full
  pager by overriding the 120-character preview width of `sanitize_text_line`.
  `_sanitized_attachment_text` currently returns `None` for both binary input and files
  over 5 MiB. Keep the initial check bounded. For larger text, check a prefix and decode
  in chunks with the same sanitization, including for extensionless logs. NULs or
  invalid UTF-8 should lead to the card even with a `.txt` suffix.

### 5. Help and docs

- Help popup: change the Agents `view_files` text to `Hint files/attachments/commits`.
  It must fit in 32 characters; the current text is already cut off.
- In `docs/reference/tui/agents-main-deck.md`, add the `Attachments` field and its `v`
  behavior to the `SASE CONTEXT / BEAD` entry. Clarify that phases can reuse an existing
  lookup of the exact phase bead for notes and attachments.
- `docs/reference/work-units/bead-attachments.md`, "Viewing": add opening from the
  Agents tab.
- No keymap or config default changes.

## Not included

- **Clan and tribe panels.** Their bead rows list IDs, and the clan card is saved text
  that carries no refs.
- **The Beads pane.** `O` already opens attachments there.
- **Playing audio or unpacking archives.** The card gives the path.
- **`sase bead attachment path`.** It refuses `pending_upload` and `local_only` files
  through its own copy of the check. File this with `/sase_new_task`; do not widen this
  change.

## Risks

- **Marker in the wrong place.** Text that happens to contain a file's exact name gets a
  marker. It still opens the right file, so the harm is small.
- **Taller lane.** At rest the list has up to five entries and one overflow line. Long
  names and narrow panels can still cause wrapping.
- **PDF routing changes for every `v` hint.** Without `pdftoppm` or `kitten`, the viewer
  shows its existing "not found" warning instead of garbage text.

## Tests

- **Summary.** Check task, flag and phase summaries, repeated names and `+1` precedence.
  Cover a missing parent plan, a mismatched phase and a row that skips bead lookup.
- **Lane.** Check the row's position for each bead type and its absence without files.
  Cover the five-file fold, a visible mention of file six, a fully hidden file, the
  name-matching cases above and wrapping behind the rail at 80 and 44 columns. Assert no
  markers outside `v` and no file access while numbering. The epic plan number follows
  the attachments.
- **From marker to viewer.** Render the screenshot's Bob Task example with hints. Submit
  the number shared by the inline mention and row through the real input parser. Assert
  it opens only that image, even with other media on the bead.
- **Opening.** Extend `tests/ace/tui/actions/test_view_files_*` for a mixed range in
  order, one bead read for multiple picks, a failed pick alongside a good one, binary
  with media, project retry only on a routing or bead miss, and off-thread resolution.
  Verify `@` and `%` receive the named view path. Check a PDF from an ordinary hint too.
- **Media.** A PDF and video behind digest-named symlinks reach the viewer with
  `kind="pdf"` and `kind="video"`. Update the video and Markdown expectations in
  `test_view_files_image.py`. Cover an extensionless PNG and PDF with stored types.
- **Pager.** Exercise both entry points with extensionless text, control characters, a
  line longer than 120 characters, text over 5 MiB and a binary with a text suffix.
  Check the card's MIME type and path and that binary data skips the raw text reader.
- **Resolver.** Cover each local state with verified bytes, missing pending and blocked
  objects, refusal of purged or corrupt bytes, visibility forwarded to fetch, and useful
  errors including the denying store for `no_access`.
- **Snapshot:** one new `BEAD` lane golden with markers on. Existing goldens must not
  change.

## Verification

1. `just install-venv` if needed, then `just fmt` and `sase tool run check`
   (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
2. A targeted `just fix-tui-screenshots` run for the BEAD section snapshots. Inspect the
   report and the golden diff before finishing.
3. A live check with `sase screenshot`: select an agent whose bead has an image
   (`sase-2ab` has one), press `v`, and confirm the number appears in the Bob Task text
   and in the `Attachments` row.

## Finishing the bead

If SASE reports a change, read `sase-2ab` again and account for it before continuing
(`decisions:live-bead-not-snapshot`). The host commits after `/sase_final`, so there is
no SHA to cite before then (`decisions:host-owned-completion`,
`decisions:handoffs-end-through-host-completion`). Once the checks pass, follow this
order.

1. Record the return, which this bead requires before it can close. Cite this plan's
   `plan:` ref as evidence. `-v` tells Bryan to press `v` on an agent whose bead has
   files and type a number:
   `sase bead return sase-2ab -o done -s '<one line>' -v '<how to check>' -e <plan ref>`
2. `sase bead close sase-2ab --note "<what you verified>"`
3. Finish through `/sase_final`, which lands the commit.
