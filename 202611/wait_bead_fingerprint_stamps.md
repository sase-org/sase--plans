---
tier: tale
title: Stop stuck `?` wait-bead statuses in the TUI
goal:
  Waiting rows and the Wait header never keep showing `?` for a bead whose status the
  canonical store can answer. Each cached wait-bead status and followed-epic progress
  entry skips a store read only when the store token captured before that entry's own
  read is unchanged.
size: medium
proposed_by: bbugyi200.athena.1hu
proposed_with: claude/opus
create_time: 2026-11-29 07:30:24
status: wip
---

# Fix stuck `?` wait-bead statuses: stamp each cached entry with its own store token

## Problem

The TUI showed `?1` for the `bob-cli-rz` epic: the clan row read `[R1 W3?1 D1]`, the
`.land` row read `(WAITING ▶1 ◐2 ⏳2 ✓1 ●1 ?1)`, and the detail header read
`Wait: … [beads] bob-cli-rz.1 ?`. Meanwhile `sase bead show bob-cli-rz.1` reported the
bead `[CLOSED]`. A read of `bead_statuses_for_project("gh_bobs-org__bob-cli", …)` from
the same code returns `closed` for `bob-cli-rz.1`. The running TUI still showed `?1` for
the clan about 40 minutes after the bead closed, so the cached value never recovered.

## Root cause

`src/sase/ace/tui/models/agent_wait_beads.py` caches bead statuses by
`(project, bead_id)` with a 15 s TTL for hits and a 60 s TTL for misses (`None`). It
skips store reads using one stat-only fingerprint per project.
`_WaitBeadStatusCache._fingerprints[project]` stores the last token recorded by _any_
warm batch for that project. When an entry's TTL expires, `warm_wait_bead_statuses`
compares the current project token with that last token. If they match, it re-arms the
entry's existing value without reading the store.

That check is wrong because cache entries and fingerprints have different granularity. A
batch holds only the _stale_ ids of the agents passed in. Those agents can be the full
warmup set, one agent from the detail header's `resolve_wait_bead_statuses`, or entries
whose 15 s and 60 s TTLs fall at different times. So one batch can record the project's
new token while another entry still holds a value read under an older token. When that
other entry expires, the matching project token vouches for its stale value, which is
then re-armed indefinitely. Only a later store write rescues the entry, and only if that
entry happens to be in the first batch after the write.

Evidence for `bob-cli-rz`:

- 06:21:05: `bob-cli-rz.1`–`.4` were created in the epic agent's workspace and pushed at
  06:22:13 (`chore(beads): checkpoint approved epic graph bob-cli-rz`).
- 06:22:15–06:22:19: the phase agents (`.2` waits `bead=bob-cli-rz.1`, `.3` waits
  `bead=bob-cli-rz.2`, …) and `.land` (waits on all four beads) launched.
- 06:23:05: the canonical primary beads checkout fast-forwarded (git reflog). Warmups
  that ran before this cached all four beads as misses under the pre-sync token.
- After the sync, other batches recorded the new token first. These were entries on the
  15 s TTL phase, or single-agent resolves for `.2`/`.3`. Later, `bob-cli-rz.1`'s miss
  was re-armed against the now-matching token and never re-read. Writes at 06:38 (`.1`
  closed) and 07:05 (`.2` closed) rescued `.2`–`.4`, but `.1` stayed `?`. The clan
  `W3?1` comes from `clan_unknown_wait_dependency_count`, which reads the same cache.
- A deterministic reproduction against the real module confirmed this. It used a fake
  token, store, and clock: warm while the store lacks the beads, change the token and
  store, warm a subset batch, then warm everything repeatedly. The skipped entry keeps
  `None` forever while the store says `in_progress`.

A secondary defect has the same effect. When the read fails (`bead_statuses_for_project`
returns `None` on an exception), the batch still records the current token, so a
transient read error is re-armed as `?` until the store changes.

The same pattern is copied verbatim into
`src/sase/ace/tui/models/agent_epic_follow_progress.py` (`_EpicFollowProgressCache`,
`warm_epic_follow_progress`), which feeds the `↪ <epic> … closed/total phases` follow
counts. It has the same staleness bug.

A related, narrower race exists in `src/sase/ace/tui/models/agent_bead.py`.
`resolve_bead_display` probes `_bead_display_fingerprint(agent)` _after_ the bead read.
If a write lands between the read and the probe, the new token vouches for the old
display until the next write to that bead's stream.

This is presentation-only TUI caching: Python caches that gate Rust reads. No shared
backend behavior moves, so the Rust core boundary is unaffected.

## Invariant to restore

A cached value may be re-armed without a store read only when the current store token
equals the token **captured before the read that produced that same value**. That token
must come from a read that is trustworthy for that entry.

## Changes

### 1. Shared fingerprint-stamped TTL cache

Add `src/sase/ace/tui/models/_fingerprinted_ttl_cache.py` with one generic,
`RLock`-guarded, LRU-bounded TTL cache. It replaces the two near-identical classes
`_WaitBeadStatusCache` and `_EpicFollowProgressCache`.

- Each entry stores `(expires_at, value, stamp)`. `stamp` is the store token captured
  before the read that produced `value`. `None` means unproven, so the entry is always
  re-read on expiry.
- Keep the existing API shapes: `get(key)` returns the value, a `None` miss, or the miss
  sentinel; `should_resolve(key)`; `resolution_reason(key)` returns `cold`, `ttl`, or
  `None`; `clear()`.
- `set(key, value, *, stamp=None)` keeps the hit and miss TTL split (15 s / 60 s, chosen
  per instance). Many tests and visual fixtures call `set(key, value)` with two
  arguments, so `stamp` must stay keyword-only and optional.
- `revalidate(key, token) -> bool` re-arms the TTL for the existing value and returns
  `True` only when `token is not None` and the entry exists with `stamp == token`.
  Otherwise it changes nothing and returns `False`.
- Delete the project-level `_fingerprints`, `fingerprint_for`, and `set_fingerprint`
  from both caches; nothing outside these two modules and their tests uses them.
- Move the miss sentinel object here. Re-export it from `agent_wait_beads.py` as
  `WAIT_BEAD_STATUS_CACHE_MISS`, the same object, because other modules and tests import
  that name.
- Optionally fold the two identical project-token probes (`_wait_project_fingerprint`
  and `_follow_progress_project_fingerprint`) into one shared helper here. Keep both
  module-level names as thin wrappers, because tests monkeypatch them by dotted path.

`_WAIT_BEAD_STATUS_CACHE` and `_EPIC_FOLLOW_PROGRESS_CACHE` stay module-level instances
with the same names, built from the shared class.

### 2. `warm_wait_bead_statuses` (`agent_wait_beads.py`)

For each project batch:

1. Probe the token once, before any read (current order).
2. For each stale id, call `revalidate((project, id), token)`. Revalidated ids skip the
   read. Every other id goes into the read list, whether cold, never stamped, or stamped
   with a different token. Remove the project-level `current == last` shortcut entirely.
3. After `bead_statuses_for_project`, write each read id with a stamp:
   - If the call returned a mapping, stamp every read id with the pre-read token. Ids
     absent from the mapping are genuine misses under that token.
   - If the call returned `None`, stamp with the token only when it is `"MISSING"`. That
     value means the canonical store is absent, which is stable and keeps
     `test_warm_missing_store_converges_when_store_appears` meaningful. Otherwise stamp
     `None`, so a transient read failure is re-read at its next TTL expiry instead of
     being vouched for.

Keep the telemetry counters (`wait_bead_status_fingerprint_probes`,
`…_heavy_resolutions`, `…_heavy_items`, changed and unchanged outcomes), the
`before`/`after` projection change detection, and the off-event-loop contract unchanged.

### 3. `warm_epic_follow_progress` (`agent_epic_follow_progress.py`)

Apply the same per-entry revalidation. When stamping after `_read_epic_follow_progress`:

- Stamp non-`None` progress with the pre-read token.
- Stamp a `None` progress only when the token is `"MISSING"`; otherwise stamp `None`.
  The reader returns `None` only for an absent store or a read failure.

Keep the telemetry keys and change detection.

### 4. `resolve_bead_display` (`agent_bead.py`)

Capture `_bead_display_fingerprint(agent)` **before** calling
`format_agent_bead_display_for_name`, and record that pre-read token with
`_BEAD_DISPLAY_CACHE.set_fingerprint`. This cache is already keyed per agent, so it has
no cross-batch problem; this change only closes the read-then-probe race. The warmup
revalidation logic in `warm_confirmed_bead_displays` stays unchanged.

## Tests

Update the existing tests that write `_entries[...] = (-1.0, value)` to use the new
entry shape. Those writes are in `tests/ace/tui/models/test_agent_wait_beads.py` and
`tests/ace/tui/models/test_agent_epic_follow_progress.py`. Replace the
`fingerprint_for`/`set_fingerprint` tests, including the `<= 256` fingerprint-bound
test, with equivalent coverage for `clear()` and the entry LRU bound. All existing
behavioral tests must keep passing, especially these two:

- `test_warm_reuses_unchanged_store_across_ttl_without_store_call`: an unchanged store
  still skips reads. This is the perf property that commit `5054d44c67` introduced.
- `test_warm_missing_store_converges_when_store_appears`.

New regression tests in `tests/ace/tui/models/test_agent_wait_beads.py`:

1. **Cross-batch staleness (the reported bug).** Agent `land` waits on beads `a` and
   `b`. At `tok-1` the store lacks both, so the warm caches both as `None`. Switch to
   `tok-2` with the store returning `in_progress` for both. Expire only `b` and warm, so
   `b` is re-read. Then expire `a` and warm again. Assert the lookup was called with
   `["a"]` and the snapshot shows `in_progress` for `a`. On current code `a` stays
   `None`.
2. **Single-agent detail resolve does not vouch for other entries.** After a token
   change, call `resolve_wait_bead_statuses` for an agent waiting only on `b`. Then
   expire `a` and `b` and warm an agent waiting on both. Assert `a` is re-read.
3. **A failed read is not vouched for.** Keep the token constant at `tok-1`. The first
   lookup returns `None` (failure); later lookups return a mapping. Expire and warm
   again. Assert a second read happened and the status is now visible.

Add the matching cross-batch and failed-read tests to
`tests/ace/tui/models/test_agent_epic_follow_progress.py`.

In `tests/ace/tui/test_agents_bead_warmup_results_fingerprint.py`, or the closest
existing bead-display fingerprint test module, add one test where the fake read bumps
the token mid-read. Expire the entry and warm; assert the warm performs a heavy read
instead of revalidating the stale display.

Optionally add one row-level assertion, for example in
`tests/ace/tui/widgets/test_agent_list_clan_unknown_wait.py`: once the warm recovers,
`clan_unknown_wait_dependency_count` and `wait_dependency_status_counts` report no
unknown bead.

## Verification

- Run `sase tool run check` (the agent default; do not run `check-full`). Rendering is
  unchanged, so no PNG goldens should move; do not run `just fix-tui-screenshots`.
- Keep `agent_wait_beads.py`, `agent_epic_follow_progress.py`, and the new module well
  under the `toobig` limits. The shared class should shrink both existing files.
- Manual: a running TUI keeps the code it imported at start (TUI perf rule 15), so the
  fix applies only after a TUI restart. A restart alone also clears the in-memory stuck
  entry today. After the fix lands, waiting rows should never show a bead `?` that
  `sase bead show` contradicts for longer than one miss TTL (60 s) after the canonical
  checkout syncs.

## Out of scope

- Cadence of canonical beads checkout auto-sync. The roughly 50 s lag between the epic
  checkpoint and the primary fast-forward is expected; the cache must tolerate it.
- Other per-project fingerprint caches (stranded and zombie reports, bead catalogs and
  previews). Each caches a whole-project or per-key result rather than per-item entries
  under a shared project token, so this cross-batch bug does not apply to them.
