---
tier: tale
title: Fix sase mobile gateway pair on athena
goal:
  "`sase mobile gateway pair` issues a challenge on athena, and a gateway state
  directory created under a permissive umask no longer blocks pairing on any machine."
size: medium
proposed_by: bbugyi200.athena.sase-233
proposed_with: claude/opus
bead: sase-233
create_time: 2026-12-22 10:44:04
status: wip
---

- **BEAD:**
  [sase-233](https://github.com/sase-org/sase--beads/blob/main/pages/sase-233/README.md)

# Plan: Fix `sase mobile gateway pair` refusing the gateway's own state directory

Task bead: `sase-233`. On athena, `sase mobile gateway pair` fails with:

```text
Error: could not issue owner-local pairing challenge: pairing store path is unsafe:
containing directory is writable by another account
```

## Root cause

Two parts of `sase-core` disagree about the mode of `<sase_home>/mobile_gateway`.

- **The gateway creates it loosely.** `DeviceTokenStore` in
  `crates/sase_gateway/src/storage.rs` calls plain `fs::create_dir_all` in
  `append_audit`, `write_devices_unlocked` and `write_push_subscriptions_unlocked`. With
  athena's umask of `002`, the directory comes out as `0775`.
- **The pairing store refuses it.** `trust_containing_directory` in
  `crates/sase_core/src/mobile_pairing/trust.rs` rejects any owner-owned directory with
  group or other write. It never repairs the directory, and the error does not say which
  one is at fault.

On athena, `~/.sase/mobile_gateway` is `0775`. The only file in it is an `audit.jsonl`
holding one `unauthorized` record from 27 September, so that audit write created the
directory. Pairing has been broken there since owner-local pairing landed (`sase-1mc`).

Apollo works because its directory is `0700`. The fleet and idempotency stores already
tighten the same directory to `0700` on every write, but athena has never used them.

I reproduced this with the installed 0.46.14 gateway and a throwaway state root under
umask `002`. One unauthenticated `GET /api/v1/agents` created both the state root and
`mobile_gateway` at `0775`, and issuing then failed with the same error. After
`chmod 700` on both, issuing worked.

`sase-230` (the Obsidian form) and `sase-231` (audit record contents) are separate
problems. Leave both alone.

## Approach

`mobile_gateway` belongs to SASE and several stores already force it to `0700`. So the
pairing store should repair that one directory when the owner issues a challenge, and
the gateway should stop creating it loosely. Every other trust check stays as strict as
it is now. The fix belongs in `sase-core` (`decisions:rust-core-required`), and it adds
no binding, wire or CLI change.

### 1. Repair the gateway directory when issuing (`sase-core`, `mobile_pairing`)

In `trust.rs`, add a pure policy function that says whether the gateway directory should
be tightened. It returns true only when the object is a directory, is owned by the
effective uid, and has group or other write.

In `fs.rs`, `open_pairing_dir`:

- With `create == true`, apply that policy to the `mobile_gateway` component before
  `verify_containing`, using `fchmod` to `0700` on the descriptor already opened with
  `O_NOFOLLOW`. Never chmod by path.
- Cover both ways of reaching an existing directory: the canonical walk, when
  `mobile_gateway` already exists, and `open_or_create_containing`, when the gateway
  creates it between the ancestor lookup and the open.
- Do not repair when `mobile_gateway` is itself a symlink. Its target may be a directory
  SASE does not own, so keep refusing. A symlinked state root above it stays supported.
- Create a missing `mobile_gateway` at `0700` instead of `0755`, so every creator
  agrees. Other missing ancestors keep `0755`.
- Leave `create == false` (the gateway consuming a challenge) verify-only.

This does not weaken the `sase-1mc` protection. The `pairing/` directory and its files
are still checked after the repair for owner, exact mode, symlinks and hard links, so
anything another account planted while the directory was loose is still rejected.

### 2. Name the directory in the error (`sase-core`, `mobile_pairing`)

The state root and its ancestors are not repaired, because SASE cannot assume it may
change them. Make that refusal actionable: track the full path during the walk and have
`verify_containing` include it, plus the octal mode and a `chmod go-w` hint for the
owner-owned case. Keep the phrase `writable by another account`.

This text reaches only the local CLI. The gateway maps these errors to a generic
internal error in `pairing_store_error`; confirm that is still true so no path leaks
over HTTP.

### 3. Stop creating it loosely (`sase-core`, `sase_gateway`)

In `storage.rs`, add one private helper and use it at all three `create_dir_all` sites:

- Create missing directories with a recursive `DirBuilder` at mode `0700` on Unix, so a
  brand-new state root is private too.
- Tighten an existing state directory to `0700` if it has any group or other bits.
- Return creation errors, but treat a failed tighten as best effort. `audit()` discards
  errors from `append_audit`, so a chmod failure must not silently drop audit records.
  Pairing still fails closed on its own check.

Leave the fleet and idempotency stores as they are.

### 4. Docs (`sase`)

In the Pairing Flow section of `docs/reference/integrations/mobile-gateway.md`, state
that `pair` tightens an owner-owned `mobile_gateway` directory to `0700`, and that a
state root writable by group or others is refused with the path to fix. Read
`docs_writing.md` first, and keep it to a sentence or two.

## Tests (`sase-core`)

`mobile_pairing`:

- An owner-owned `mobile_gateway` at `0775`, and at `0777`, issues successfully, ends at
  `0700`, and the challenge can then be consumed.
- A loose `mobile_gateway` holding an unsafe `pairing/` (wrong mode, or a symlink) is
  still refused.
- A `mobile_gateway` symlink to a loose directory is refused and the target's mode is
  unchanged.
- A `0775` state root is refused, its mode is unchanged, and the error names its path.
- Consuming against a loose directory does not change its mode.
- Policy unit tests: owner-loose is repaired; owner-tight, other-owner, root-owned and
  non-directory are not.
- Update `issue_then_consume_accepts_once`, which asserts `0755` for `mobile_gateway`.

`sase_gateway` storage:

- `append_audit` on a missing nested state directory creates every new level at `0700`.
  Run this under a permissive umask in a child process, following
  `issue_under_permissive_umask_creates_restrictive_modes`.
- `append_audit` tightens an existing `0775` state directory and still writes its
  record.

Keep the tests valid on macOS, where `/tmp` is a symlink. The existing `temp_state()`
helper already handles that.

## Verification

1. In `sase-core`: targeted `just test` runs for `sase_core mobile_pairing`,
   `sase_core_py mobile_pairing` and the `sase_gateway` storage tests, then
   `sase tool run check`.
2. In `sase`: `just install-venv`, `just rust-install`, `just fmt`, then
   `sase tool run check`.
3. Repeat the original reproduction with the workspace build: a throwaway state root and
   a spare port, umask `002`, one unauthenticated request, then `pair`. Also run `pair`
   against a hand-made `0775` `mobile_gateway`. Remove the throwaway root afterwards.

### Fix athena itself

Approving this plan approves one live change on athena: `~/.sase/mobile_gateway` goes
from `0775` to `0700`, the mode apollo already has.

1. Confirm the host is athena and record the directory's current mode.
2. Run the workspace build's `.venv/bin/sase mobile gateway pair` against the running
   gateway. This makes the new code perform the repair on the real directory. If the
   directory was already tightened by then, say so instead of claiming the repair.
3. Run the installed `sase mobile gateway pair`, the command from the screenshot, and
   confirm it exits 0 and prints a challenge.

Mask the pairing code and pairing ID in all captured output, because agent transcripts
are published. Do not finish the pairing; the challenges expire after five minutes. Do
not restart the gateway: the running version accepts a `0700` directory.

Do not run a global install (`decisions:global-install-is-human-only`). The installed
command works as soon as the directory is tightened. The permanent fix reaches athena
and apollo with Bryan's next `sase update`; say so in the bead return.

## Finishing

- Commit `sase-core` as `fix(mobile-pairing): ...` and `sase` as a docs change, through
  the normal final declaration. No breaking-change footer is needed. Do not edit
  `sase-core-revision.txt`; no new binding is involved.
- Record `sase bead return sase-233 -o done ...` before closing. The check for Bryan is
  to run `sase mobile gateway pair` on athena and see a pairing code. Then close with
  `sase bead close sase-233 --note "<what you verified>"`.
- Never edit Bob vault files.
