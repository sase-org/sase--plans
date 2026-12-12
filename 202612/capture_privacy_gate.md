---
tier: tale
size: medium
title: Private prompt captures never reach a public sidecar
goal:
  Files referenced from a launch prompt reach a public agents sidecar only when their
  exact bytes are already public, and the user is told at launch which files stay on
  this machine.
proposed_by: bbugyi200.athena.sase-1xe.1
proposed_with: claude/opus
bead: sase-1xe.1
status: done
---

- **PARENT:**
  [202612/ready_bug_beads_sequential_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)
- **BEAD:**
  [sase-1xe.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xe/sase-1xe.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1xe.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.1.md)
- **COMMITS:**
  - [eb22ee7](https://github.com/sase-org/sase-core/commit/eb22ee7b9692816ac9bb0a7b0b7718606502a649)
    — feat(note-attachment): decide whether prompt captures may be published

# Plan: Private Prompt Captures Never Reach a Public Sidecar

Phase bead `sase-1xe.1` (`capture_privacy`) of epic `sase-1xe`, fixing task bead
`sase-1wz`. Parent plan: `plan:202612/ready_bug_beads_sequential_fix.md`. Its settled
decisions are `capture_policy = public_evidence` and `published_audit = yes`. Implement
only those branches.

## The defect

Launching an agent copies each referenced local file into
`<workspace>/.sase/artifacts/pool/`. Publication later copies those bytes into the
agents sidecar, which is a public GitHub repo for sase. Re-checked on master
`82cc6da5ee`:

- `filter_publishable_pool_records`
  (`src/sase/agents_sync/prompt_archive/protection.py`) looks only at the bytes. Text
  passes if a secret scan finds nothing. Binaries are copied with no check.
- The second barrier skips binaries in both of its forms:
  `unstage_unpublishable_archive_paths`, and `_publishable_pending_objects` in
  `git_ops.py`.
- `sidecar_visibility` is recorded and printed, but gates nothing.

So `@file:~/bob/private-note.md`, or any private screenshot, can land in a public repo.

## The rule

A pooled file may be published when either fact holds:

1. **The destination is verified private.** `resolve_remote_visibility` on the sidecar's
   remote URL returns `private`.
2. **The bytes are already public.** They equal a blob on the remote default branch of a
   repo whose origin is verified public, and the source path is not sensitive.

Anything else is withheld: no provenance, a failed probe, an `unknown` result, or an
untracked, ignored, modified, or private-repo file. The secret scan stays as an extra
requirement for text, for both destinations. A binary needs fact 1 or fact 2, like any
other file.

## Findings that shape the design

- **The existing rule table cannot express this.** `attachment_audience_decision` marks
  every PDF, archive, and binary as opaque before it looks at public evidence, and it
  accepts "workspace text" that this policy forbids. A separately named core function is
  needed. A new name also fails closed on an older core, where a new optional field
  would be silently ignored.
- **The manifest drops unknown fields.** The row type is owned by sase-core, so recorded
  provenance needs a core field.
- **Do not reuse `vcs_repo`, `vcs_relpath`, and `vcs_revision`.** Other code reads them
  to mean "this row has no pooled bytes; link to the hosted file".
- **The shared Git check can be fooled.** `_tracked_identical_to_remote`
  (`src/sase/bead/attachments/provenance.py`) runs `git hash-object <path>`, which
  applies clean filters. I confirmed in a scratch repo that a git-crypt-style file,
  encrypted in Git and plaintext on disk, counts as identical to its public blob. The
  check must hash the raw bytes.
- **The visibility probe maps HTTP 403 to `private`.** That was harmless while `private`
  only made things stricter. Here `private` authorizes publishing, and 403 can also mean
  a rate limit or a proxy, so it must become `unknown`.
- **The second barrier sees only a digest.** It needs a local record of why the first
  barrier accepted those bytes.

Governing decisions: `decisions:rust-core-required` (the rule and the manifest field go
in sase-core), `decisions:agents-sync-publish-only`,
`decisions:project-labels-never-keys` (doctor output names projects, not keys), and
`decisions:check-full-is-explicit`. No feature flag: the old branch is the leak, so it
must not stay reachable.

## Changes

### 1. sase-core

Open the repo with `/sase_repo` and read its `AGENTS.md`.

- **Manifest field.** Add an optional `source_provenance` to `PromptArtifactRecord` in
  `prompt_artifact.rs`, holding `origin_url`, `relpath`, and `revision`. Keep the schema
  version at 2: the field is additive, old readers ignore it, and an old core dropping
  it only causes withholding.
- **Decision function.** Add `prompt_capture_audience_decision` in a new
  `note_attachment/capture.rs`. Reuse the existing checkout and remote-visibility wires,
  `attachment_sensitive_path_reason`, and the SASE secret-file check. Rules, first match
  wins:

  | Rule                  | Condition                                      | Result   |
  | --------------------- | ---------------------------------------------- | -------- |
  | `destination_private` | destination is `private`                       | publish  |
  | `sensitive_path`      | source path is sensitive or a SASE secret file | withhold |
  | `no_public_evidence`  | no checkout, or ignored, or not identical      | withhold |
  | `source_not_public`   | identical, but the source repo is not `public` | withhold |
  | `public_evidence`     | everything above passed                        | publish  |

  Return `publishable`, `rule`, and a generic reason that never contains a path or
  value. Missing or unknown facts must withhold.

- Bind it beside `attachment_audience_decision`, add a round-trip test, and add the name
  to the required-binding list in sase's `tools/validate_sase_core_rs` (read the `tools`
  memory first). Let host completion move `sase-core-revision.txt`.

### 2. Record provenance at capture

- In `provenance.py`, let `checkout_facts` compare given raw bytes instead of rereading
  the path, hash them without filters, and also return the relative path and the
  remote-tracking commit. Bead attachments get the filter fix through the same helper.
- Add a small helper in `src/sase/core/` that turns those facts into
  `source_provenance`. It checks that the bytes match the recorded SHA-256 and stores
  the origin as a credential-free `https://host/owner/repo` URL. It returns nothing on
  any failure, so a launch never breaks.
- Call it from `capture_prompt_file_ref` and from the pooled branch of
  `stage_prompt_artifact`. Add the field to the Python record type and `base_record`.

### 3. One gate, used at both barriers

Add `src/sase/agents_sync/prompt_archive/capture_gate.py`. It gathers facts, calls the
core function, and remembers each URL's visibility for the life of one gate object, so
an offline probe costs one timeout and not one per file. A missing binding withholds.

**First barrier, `filter_publishable_pool_records`:**

- Decide before anything is copied into the sidecar.
- Use the recorded provenance. If there is none, try to prove it now from `source_path`
  and the pooled bytes. This covers rows pooled before the fix: those that can prove
  public bytes publish, the rest are withheld.
- For accepted public evidence, first write a private per-digest record under
  `<sase_home>/private/prompt-capture-evidence/<project_key>/`, using the same file
  modes and symlink checks as the existing private recovery store. If that write fails,
  withhold the file, so the published prompt never links to an object that the second
  barrier would drop.
- A withheld record is dropped exactly as scan-blocked text is today. The prompt still
  publishes with that reference unlinked, and the pool copy stays.

**Second barrier, both forms above:**

- Apply the gate to every canonical object, text or binary, using the destination and
  the per-digest record. Then run the text scan as today.
- Allow one exception: an object that the sidecar's own upstream branch already tracks
  at the same path. It exposes nothing new, and refusing it would make every later
  `git pull --rebase` fail on the untracked copy.
- Keep the existing order for withheld objects: preserve privately first, then leave the
  file out of the index.

The deferred path already goes through both barriers. Prove that with a test rather than
adding a third check.

In `remote_visibility.py`, map HTTP 403 to `unknown`.

### 4. Tell the user at launch

Change `_print_captured_file_ref_notice` (`src/sase/artifact_ref_prompt.py`) to state an
outcome for each file, replacing the `sidecar=agents visibility=...` text:

```text
Captured @file references:
  @file:README.md -> sase:README.md sha256=ab12... size=512  publishable: already public in sase-org/sase
  @file:~/bob/gtd.md -> bob:gtd.md sha256=cd34... size=2048  stays on this machine: no public evidence
```

Also cover a verified private sidecar, a project with no agents sidecar, and a sensitive
path. Resolve the sidecar URL the way publication does
(`resolve_publication_project_key`, then `resolve_sync_targets`), and only when a
captured file has no public evidence. With no captured files, do no extra work. Any
failure prints "stays on this machine" and never stops a launch.

### 5. Audit what is already published

Add a deep doctor check, `project.published_captures`, backed by
`src/sase/agents_sync/prompt_archive/capture_audit.py`:

- For each enabled project whose agents sidecar is not verified private, list the
  objects under `files/objects` at the sidecar's remote-tracking branch, with their blob
  IDs. Use local refs only; do not fetch.
- An object counts as public when its blob ID is reachable from the remote default
  branch of a known, verified-public repo in the project's inventory, not counting the
  agents sidecar itself. This is independent of paths, so it also covers files captured
  on other machines. Listing all of sase's history this way took about 3 seconds.
- Write everything else to `<sase_home>/private/agents-capture-audit/<project_key>.json`
  (mode 0600): digest, path, size, text or binary, the prompts that link it, and any
  matching local manifest source path.
- Doctor text and JSON show only the project name, the count, and the report path. State
  that the count is an upper bound, because a public repo unknown to this machine cannot
  be checked, and list any repo that failed to scan. Delete nothing and rewrite nothing.

Also adjust the next-step text in `checks_agents_sidecar.py`, which now wrongly promises
that a sync publishes every pending object.

### 6. Docs

Read the `docs_writing` memory first.

- `docs/reference/artifact-references.md`: state the rule in "Allow-Listed Files" and
  "Publication", including that an unverifiable sidecar is treated as public.
- `docs/reference/agent-attachments.md` and `docs/reference/agents/hood-sync.md`: both
  say all pooled bytes are copied to the sidecar. Correct those sentences.
- Add the new check wherever doctor checks are listed, and run `just fix` for generated
  pages.

## Tests

Write the regression tests first and confirm that they fail on the unfixed code.

- **End to end.** An untracked text file and an untracked binary referenced with
  `@file:` are both missing from a fresh clone of a public sidecar, and the published
  prompt shows them unlinked. A tracked public file in the same prompt still links.
- **Matrix.** Run these against a public, a private, and an unverifiable destination: a
  file outside every repo, a file in a private repo, a modified tracked file, a tracked
  public file through both capture paths, and a binary with and without evidence.
- **Existing state.** A manifest row written before the fix, with and without provable
  bytes. A binary already sitting uncommitted in the sidecar worktree: withheld by both
  second-barrier forms, preserved privately, and still on disk. The same object already
  tracked upstream still passes.
- **Deferred publication** and the full sync transaction.
- **Edge cases.** A clean-filter repo whose plaintext differs from its blob, a sensitive
  path in a public repo, a credentialed origin URL that is never stored, an HTTP 403
  probe, a missing core binding, and a failed evidence write.
- **Notice.** Each outcome, and no probe when nothing was captured.
- **Audit.** Count and private file contents, no digests or paths in doctor output, and
  no change to the sidecar.

Fixture changes, with existing assertions left alone:

- Existing sidecar tests use local bare remotes, which are now unverifiable. Add a
  `tests/agents_sync/conftest.py` fixture that makes the visibility prober answer
  `private` by default and resets it afterwards. Gate tests override it.
- `tests/test_artifact_ref_uses.py:82` writes rows into the real workspace pool. Move it
  to a temporary directory.

## Verification and closeout

1. Run focused tests, then `sase tool run check` in sase-core and in sase. Do not run
   `just check-full`. The parent plan lists the failures already red on master; do not
   fix those here.
2. Run the new audit check once on this machine. Record only the count and the report
   path on the bead. Bead notes are public, so never include digests, file names, or
   source paths.
3. Add these notes to `sase-1xe.1`:
   - `TASK RESOLVED: sase-1wz — <evidence>`.
   - For the lander: tell the user the audit count and where the file is, and that other
     machines stay unprotected until they run the updated sase.
   - `PROPOSED FOLLOW-UP:` plain `@path` references are now withheld by the same gate
     but still print no launch notice.
4. Run `sase bead epic-symbols sase-1xe.1`, then close only `sase-1xe.1`.

## Accepted limits

- A tracked, unmodified file is withheld if its repo's default branch has since moved on
  from that version. This errs toward privacy.
- A `private` result is cached for up to an hour, as it is today. A sidecar made public
  within that hour could still receive a capture.
