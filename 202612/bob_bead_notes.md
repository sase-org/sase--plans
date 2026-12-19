---
tier: epic
title: Mirror Bob task notes and images into SASE beads
goal:
  Each new Bob bead preserves every task note and gives readers access to its images at
  the bead repository's visibility.
parent_bead: sase-20v
decisions:
  public_images:
    ask: Should the existing public_ok list authorize public images on new Bob requests?
    choices:
      existing:
        Publish task images automatically for already approved public destinations
      separate:
        Require a second project allowlist and hold image requests until enrolled
    default: existing
    why:
      Readers of public bug reports need their screenshots without a second setup step.
    answer: existing
phases:
  - id: export
    title: Export a single task-owned image through Bob
    depends_on: []
    size: medium
    description:
      "export: Add a guarded, read-only image response to targeted bob-cli agent
      requests with ownership, path and stale-read tests."
  - id: core
    title: Support initial note attachments and authorized image imports
    depends_on: []
    size: medium
    description:
      "core: Extend the Rust create mutation and binding, and enforce a narrow audience
      decision for approved machine imports without changing ordinary agent permissions."
  - id: host
    title: Prepare and upload attachments in the destination project
    depends_on:
      - core
    size: medium
    description:
      "host: Pin the landed core revision and expose tested SASE adapters for initial
      note manifests, image validation and destination-specific uploads."
  - id: snapshot
    title: Preserve Bob notes and map their images
    depends_on:
      - export
    size: medium
    description:
      "snapshot: Extend the typed Bob client and build a safe, ordered snapshot for
      first drafts and redos in sase-bob, with fixture tests."
  - id: store
    title: Create complete, retryable Bob beads
    depends_on:
      - host
      - snapshot
    size: medium
    description:
      "store: Integrate the SASE adapter with per-store visibility, draft creation,
      deduplication, upload recovery and redo lineage in sase-bob."
  - id: dispatch
    title: Enable mirroring and prove reader access and privacy
    depends_on:
      - store
    size: medium
    description:
      "dispatch: Connect both dispatch paths, update privacy fixtures and docs, and
      prove public and private reads, replay and refusal in source-backed sandboxes."
proposed_by: bbugyi200.athena.sase-20v
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 08:37:38
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_bead_notes.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_bead_notes.md)

# Mirror Bob task notes and images into SASE beads

## The failure

The Bob source for sase-20v has two substantive notes. One requires images as
attachments, public whenever the bead repo is public. The other identifies sase-20s,
whose only substantive note is a width-qualified image embed. Both beads show only their
titles inside the quoted task. Reproduce these shapes with synthetic data. Leave the
original tasks, screenshots and existing bead history alone. Never edit Bryan's vault or
publish its data during development.

Bob's `src/native/agents/requests.rs` already classifies task-owned bullets and lists
local images. In sase-bob, `TaskSnapshot.from_json` parses both. `WorkerSnapshot.of`
deliberately discards both and `clean_line` removes embeds. The stored description, its
tests and `docs/dispatch.md` encode this old rule. The manual `#bob` prompt is a
different surface and contains local paths that cannot be copied into a bead.

Change the snapshot at creation for direct, plan and research dispatch, including each
redo generation. Preserve ordinary adoption and re-claim semantics. This is a
point-in-time mirror. No background rewrite of previously published generations or
import of Bob's managed Agent Notes is needed.

## Public disclosure and scope

New drafts make sanitized task notes as visible as the bead. Public image publication is
irreversible and happens during drafting, before any launch gate. The reviewer choice
controls which owner configuration grants the writer standing authorization. In both
cases a public image request must produce public bytes and a public descriptor, or stop
visibly before claim. Keep private images private. Never use the launch decision as
image consent.

> [!decision] public_images = existing Treat the owner's existing `bob_sase.public_ok`
> enrollment as approval for attached images on dispatched tasks. Document the expanded
> meaning in the plugin defaults, schema and docs.

> [!decision] public_images = separate Also require the destination in
> `bob_sase.public_images_ok`. Add this permanent list with an empty default to config
> parsing, schema, docs and tests. Explain the hold and how the owner enrolls a project.
> Keep public text-only requests unchanged.

Both branches retain `dispatch_ok`, `private_sources`, mode checks, route revalidation,
the writer pin and the existing fail-closed exposure checks. Only the owner-controlled
configuration on the dispatch host can authorize publication. A task, agent, or target
repository cannot grant itself access. Do not alter anyone's live config. Use project
display names in diagnostics per `decisions:project-labels-never-keys`.

Use the SASE repo skill to open `bob-cli`, `sase-core` and `sase-bob` where needed and
follow their local instructions. Paths below are relative to the named repo. Keep new
helpers internal until both draft paths and the verification fixtures can switch
together.

## 1. export — bob-cli

- Keep vault I/O behind Bob verbs. Add an opt-in `-i/--image-index N` on
  `bob agents requests -t LOCATOR -f json` with `-e/--expect DIGEST`. Require the
  targeted form, a matching current block digest and the configured dispatch writer. Use
  the existing request lookup and error envelopes in `requests_cli.rs`. Return one
  bounded image per call, selected by 1-based position in this task's ordered
  `snapshot.images`. Include the index, owning note and embed positions, size, SHA-256
  and base64 data in a separate response field. Keep ordinary v1 targeted, bulk and
  preview reads byte-free. No caller-supplied file path, repository knowledge or vault
  write.
- Reuse Bob's existing task anatomy and image resolution, including local Markdown
  images, aliases, display widths, nested notes and repeated embeds. Preserve every
  occurrence's association with its note. Images listed only on the title or
  requirements still belong on the bead. Exclude remote targets, managed logs, mail,
  subtasks and siblings. Follow bob-cli `decisions:task-block-anatomy`.
- Validate original targets before lossy normalization and decoded paths before opening.
  Reject absolute paths, traversal, hidden paths, symlink escapes, ambiguous basenames,
  missing or nonregular files and changed reads. Bound output before buffering and
  report a typed failure without returning partial content. Test against a throwaway
  vault including an out-of-tree symlink, stale digest, absent writer and invalid index.
- Follow bob-cli CLI and docs memories, update help, contract and generated reference,
  then run `just docs-gen`, `just docs-check` and the repo check. Leave release files to
  `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:release-bumps-merge-back`.

## 2. core — sase-core

- In `crates/sase_core/src/bead/mutation/{mutation_wire,create}.rs`, add an optional
  initial note attachment manifest. The create mutation already stages a NoteAppended
  event, but passes empty vectors to that event and the returned note. Carry the same
  validated manifest through both in the existing commit. Reject attachments without
  note text and invalid or conflicting descriptors before persistence. Exercise replay,
  failed validation, the empty legacy case and the PyO3 create binding.
- Keep shared policy in `note_attachment` per `decisions:rust-core-required`. Add a
  narrow, explicitly identifiable decision for a trusted host importing a verified task
  image with owner authorization. Ordinary stdin and vault media normally fail private,
  and an agent cannot widen them. Leave those rules intact. Require positive
  destination, authorization, image and writer facts for this operation. Reject agent
  callers, unknown audience, missing authorization, sensitive paths, scan hits, failed
  validation and over-cap public bytes. A private target can only use private storage.
  Handle the scanner's normal binary skip separately from an unreadable object. A file
  extension alone is insufficient proof of an image.
- Bind and test the operation in `sase_core_py`. Make the new capability detectable
  before any write because older create bindings can ignore an unknown field. Test the
  full allow/deny matrix including unchanged normal agent behavior. Use the repo's just
  recipes for Rust tests.

## 3. host — sase

- Move `sase-core-revision.txt` to a revision containing the core changes using the repo
  ratchet. Thread the optional manifest through `bead/_project_mutations_crud.py` and
  `core/bead_mutation_facade.py` under `src/sase`. Refuse an incompatible binding before
  creating a bead.
- Expose a small noninteractive adapter under `bead/attachments/` for this machine
  operation. Take the destination operation context, checked source provenance and image
  stream. Reuse `ingest_stream`, CAS verification, classification, image probing,
  scanner, core audience decision, safe naming, descriptor composition and upload
  placement. Validate actual image content and size. Keep the original source path
  available only to local sensitivity checks. Never set a fake human actor, assume a TTY
  response or override the returned visibility.
- Resolve the canonical destination project and its configured stores even when the
  scheduler runs elsewhere. Check the actual remote and role. Use explicit public tiers
  for the public `attachments` sidecar and only private tiers for private images. Use
  the synchronous upload API outside the bead lock and confirm the expected digest is
  available in the correct store. A queued transfer, local cache hit or private fallback
  cannot satisfy a public request. Report typed errors without file names or bytes. Test
  wrong working directory, inaccessible or misconfigured stores, collisions, repeated
  uploads and a fresh reader. Document the scoped policy in
  `docs/reference/work-units/bead-attachments.md`.

## 4. snapshot — sase-bob

- Add the opt-in call to `bob_client.py` and typed decoding to `models.py`. Verify
  identity, digest, index, bounds, note positions, decoded length and content digest.
  Keep payloads transient, out of logs, repr, errors and durable request fields. Stream
  one image at a time. Old Bob versions still handle text-only tasks. A missing image
  capability yields an actionable, sanitized failure on image tasks.
- In `draft.py`, prepare one shared projection for `bead_draft` and `bead_redo_draft`.
  Render a Notes section inside the existing dynamically sized `quote()` fence after
  open requirements. Retain source order, duplicates, indentation, stamps, signers and
  full cleaned prose, including bare-string notes. Keep title and open-requirement
  limits separate. Preserve a neutral row when only a stripped link remains. Preserve
  image positions with stable generated labels such as `image-1.png`, including
  image-only bullets. Never place vault names, image paths or raw targets in the bead.
  Do not feed any user prose to the attachment path scanner.
- Build a generated initial bead note referencing the corresponding `@attachment:<name>`
  tokens with one manifest entry per distinct image. Reuse a name for repeated bytes and
  retain every note reference. Keep the no-note/no-image output identical. Preserve the
  mode-specific and return instructions outside the quote, and redo feedback in its own
  fence. Test nested, signed, repeated, long and more than twelve notes, multiple
  images, backticks, directives, path-like tokens, links and image-only input.

## 5. store — sase-bob

- Extend `SaseDirectory` and `VisibilityResolver` to resolve the actual destination
  `beads` store freshly, including in-tree fallback. Keep the mode-wide exposure test
  independently. Its aggregate can be public solely because the primary, plans or agents
  repo is public. That must never publish a private bead's images. Check drift and owner
  authorization before export and again before upload. Do not infer that an absent
  attachment sidecar exists from the primary's visibility.
- Keep SASE imports in `sase_api.py`. Extend `BeadDraft` and the machine store adapter
  with the prepared note and manifest. Preflight dedupe and ownership before side
  effects. Prepare and validate the whole set before uploading any bytes. Recheck the
  live task, destination and exposure, upload outside the write lock, then repeat the
  external-ref check under `bead_store_mutation` and use the single create with initial
  attachments. Retain the existing machine lease, commit, relocation, publish and
  convergence path per `decisions:machine-link-writes-off-primary`.
- Preserve lookup-only calls, collisions, orphan adoption and redo's `derives-from`
  repair. On retries reuse the frozen matching draft and content-addressed uploads.
  Compare recovered manifests by name, digest, size and audience, including when a file
  changed under the same path. Verify the bytes in the destination before claiming a
  recovered draft. Hold conflicts without rewriting another generation. Retry transient
  errors on the same reservation. Surface permanent failures through a safe reason and
  documented recovery. Never claim or launch an incomplete mirror. Test failures around
  upload, creation, lineage repair and publication, including restart and changed image
  bytes under an unchanged task line.

## 6. dispatch — sase-bob

Connect the shared preparation to `Drafter._draft` in `draft.py` and
`Reactor._draft_redo` in `reactions.py`. Retain the existing claim, grant, enforcement
and harvest contracts. Check the snapshot through `sase bead read` and the rendered bead
page. Update `docs/dispatch.md`, `docs/bob-contracts.md`, configuration copy and
operator guidance for mixed-version installs and held requests.

Update `tests/test_draft.py`, adapter and redo tests, fakes and the e2e harness
together. Replace fake PNG strings and dangling embeds with real synthetic images. In
`tests/e2e/privacy.py`, `test_privacy_timing.py` and the real mixed-store privacy cases,
split allowed note markers from forbidden path, URL, mail, child and sibling markers.
Allow note content only on the matching request's snapshot and intended reader surfaces.
Keep strict negative controls on public stores, logs, ledger, notifications, gates,
launch arguments, raw output and other projects. Never dump export payloads on failure.

Use `tests/e2e/README.md` to build the source-backed sandbox with the new debug Bob and
matching SASE/core. Run the affected `just e2e` suite covering privacy, crashes, redo,
direct, plan and research. Use isolated local remotes and a fresh cache. Prove all of
the following before landing.

- Two distinct text notes survive the first read. An image-only note with a width alias
  yields a named attachment even with no open requirements.
- For an allowlisted public bead the page links to an anonymously retrievable public
  object. Fetch via the sandbox's public URL mapping and compare the bytes with the
  fixture. Check the CLI roster and attachment retrieval too.
- A private bead, including one with another public output store, exposes no public URL
  or public object. An authorized second reader can fetch the private bytes. Unknown,
  refused or stale destinations yield no public write.
- Replayed ticks yield one bead, one image roster and one claim. A redo gets its own
  current snapshot and lineage. Generation one stays unchanged.

## Verification and completion

Each phase runs targeted tests and `sase tool run check` from each changed repo per
`decisions:guarded-recipes` and `decisions:check-full-is-explicit`. Use local source
installs per `decisions:global-install-is-human-only`. Use the host finalizer for
commits and handoffs per `decisions:host-owned-completion` and
`decisions:handoffs-end-through-host-completion`.

The land agent verifies the combined revisions, reader evidence and privacy tests.
Before closing the child epic, record the sponsoring task's own return with
`sase bead return sase-20v -o done -s "<one-line summary>" -v "<how to check the new bead and its attachments>" -e <landed-commit-sha>`.
Use real evidence and respect the 160 and 240 character limits. After child completion
run `sase bead close sase-20v --note "<what you verified>"` and confirm the result. A
delegated close may already have settled the parent.
