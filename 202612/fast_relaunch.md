---
tier: epic
title: Make `,x` relaunches fast without rereading the whole agent archive
goal:
  On athena, a `,x` cleanup finishes in under 10 s (today 59 to 199 s). The relaunch
  after it starts in under 30 s alone and under 60 s with four at once (today 188 to
  1127 s). Every rule that protects names, running agents and unfinished work stays as
  it is.
research:
  - ref: research:202612/bob_sase_block_launch_latency/bob_sase_block_launch_latency.md
    why: Measured stale-registry rebuilds of 36 to 140 s during Bob launches
phases:
  - id: sources
    title: Cache parsed name sources in sase-core
    depends_on: []
    size: medium
    description:
      "sources: add the cached scan of artifacts and dismissed bundles, its source
      change checks, binding and tests in sase-core."
  - id: index
    title: Update dismissed identities and affected session members in sase-core
    depends_on: []
    size: medium
    description:
      "index: implement transactional dismissal changes and session reconciliation in
      the Rust agent scan index, with a binding and tests against the full sync."
  - id: bridge
    title: Connect both bindings and protect dismissal updates from stale syncs
    depends_on:
      - sources
      - index
    size: medium
    description:
      "bridge: own the sase-core revision pin, thin Python adapters, projection
      freshness and repair in the index lifecycle, and integration tests. Publish the
      tested interfaces for cleanup and registry."
  - id: cleanup
    title: Stop kills and dismisses from checking the whole archive
    depends_on:
      - bridge
    size: medium
    description:
      "cleanup: make the four kill and dismiss transactions use the small dismissal
      update, defer stale-row maintenance to the background worker, and record stage
      timings for cleanups and `sase run` launches."
  - id: registry
    title: Rebuild the name registry and the wipe catalog from the cached scan
    depends_on:
      - bridge
    size: medium
    description:
      "registry: feed registry rebuilds and the forced-reuse wipe catalog from the
      cached scan, release all wiped names in one rebuild, use the small dismissal
      update in the wipe, and write the registry as compact JSON."
  - id: prove
    title: Prove the speed and the safety rules at real archive size
    depends_on:
      - cleanup
      - registry
    size: medium
    description:
      "prove: test concurrent relaunches in separate processes, add a relaunch
      benchmark, measure on a private copy of athena's stores, fix what misses the
      targets, and update the docs."
proposed_by: bbugyi200.athena.sase-29f--review
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-29f
create_time: 2026-12-30 20:22:38
status: wip
---

- **PROMPT:**
  [prompts/202612/fast_relaunch.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/fast_relaunch.md)

# Make `,x` relaunches fast without rereading the whole agent archive

This plan does the Bob task `sase-29f`: speed up `,x` relaunches on the Agents tab
without breaking anything or making them less reliable.

## What is slow

`,x` runs two procs in a row. The first cleans up the old agent. The second, `sase run`,
takes over its name and starts the new one. The launch waits for the cleanup, and it
should: a late write from the cleanup could bring back the name that the new agent is
taking.

Every agent cleanup and TUI launch that athena recorded on 2026-12-30:

| Proc                        | Runs | Fastest | Slowest |
| --------------------------- | ---- | ------- | ------- |
| Cleanup (`persist-cleanup`) | 8    | 59 s    | 199 s   |
| TUI launch (`sase run`)     | 7    | 188 s   | 1127 s  |

The slowest ones were four relaunches started within 11 seconds, about ten minutes
before the task was filed.

**The time goes into rereading the archive.** It holds about 31,000 agent artifact
folders and 86,500 dismissed bundles. One full pass costs about 20 s of CPU, and about
60 s when the files are not in memory.

| Step                                                        | Full passes         |
| ----------------------------------------------------------- | ------------------- |
| Cleanup: check the dismissed-bundle index (reads all twice) | 2                   |
| Relaunch: rebuild the name registry, three times            | 3                   |
| Relaunch: build the wipe catalog                            | 1                   |
| Relaunch: check the dismissed-bundle index again            | 2                   |
| Relaunch: retry if another writer changed the registry      | up to 3 per rebuild |

The counts describe a kill followed by forced reuse in a small test home, with a stale
registry. A dismiss already skips bundle verification. A kill can skip it when the
stored signatures match. The timing sample was not filtered to `,x`.

Relaunches also slow each other down. Adding a folder or bundle covered by the source
signature makes the registry stale. A rebuild starts over when somebody else writes the
registry during its scan. After three tries it scans while holding the global name lock.

**Parsing is nearly all of it.** For 17,300 bundles, reading and parsing took 8.7 s and
working out the names took 0.5 s. Checking file stats for all 86,500 took 0.3 s. So a
scan that remembers parsed fields should bring a rebuild to about 5 s. That is an
estimate; `prove` measures it.

## What must not change

Every phase keeps these rules. A phase that cannot keep one stops and says so on its
bead.

1. A relaunch still waits for its own cleanup. Keep `_relaunch_barrier.py` unchanged,
   including cancellation, the 30 s rechecks and the warning and release at 300 s.
2. A kill still ends and verifies the whole process set before it frees a workspace or
   deletes artifacts. The order inside each transaction stays the same.
3. A forced reuse still stops, saves and proves every agent before it removes anything
   (`_wipe_execute.py`, `_wipe_held_work.py`).
4. A name is never reported free because a file could not be read, a cache was damaged,
   or a lock was busy.
5. A complete scan derives the same entries as today's direct reads. Keep every existing
   staleness check.
6. Deleting the new cache file is always safe. The next scan rebuilds it.

This follows `decisions:rust-core-required` (new shared scanning goes into the core) and
`decisions:stop-needs-a-request` (kill requests and their order are not touched).

## Phase `sources`: cached source scan

The independent `sources` and `index` phases work in `sase-core`. Both add APIs, keeping
existing callers working. Each owns its Rust module, PyO3 binding and round-trip tests.
Use a separate name-source module and registration for `sources`. The `index` phase owns
the existing `agent_scan` index and binding.

Add a module, for example `agent_name_sources`, that returns the parsed fields of every
name source: `agent_meta.json` and `done.json` in each artifact folder, and every
dismissed bundle.

- **The caller passes the list of fields.** The cache stores a fingerprint of that list
  and of its own format. When either changes, the cache is rebuilt.
- **Find sources from the filesystem on every scan.** Use the artifact candidate walker
  behind `iter_agent_artifact_dirs` for both layouts, preserving project alias
  resolution. Match the recursive `*.json` bundle walk, including nested `bundle.json`
  files. Keep the collectors' order even when parsing in parallel. The first owner of a
  shared name can become the primary entry.
- **Preserve what the readers observe.** Distinguish absence, a valid empty object, and
  a nonempty object with no requested keys. For example, an empty `done.json` object
  still means done, and `meta or done` selects whose import fields to use. Return the
  observed paths and file versions so callers can detect a stale scan.
- **The cache is a SQLite file next to the registry**, for example
  `~/.sase/agent_name_sources.sqlite`. Expect about 100 MB.
- **Match the path, device, inode, size and nanosecond mtime and ctime.** On a miss,
  check the open file before and after reading and recheck the path for a replacement.
  Retry a race, then report an unstable source if it persists. Never stamp old bytes
  with a new file's version. Bypass reuse and storage for recent changes (within two
  seconds), future times or unreliable file identity.
- Check the integrity of each cached row, including its key, file version, field list,
  format and parsed values. A valid SQLite file can still contain a damaged but
  decodable row. Treat any mismatch as a miss. Bind the format and field list to the
  rows so simultaneous readers with different field lists cannot mix them.
- **Cache trouble never changes the answer.** If the cache is missing, damaged, locked
  or read-only, parse the files directly and return the same result. Replace a damaged
  cache. Wait only briefly for a lock.
- **Report read and walk errors separately from missing files.** Return an unparsed
  source for JSON the core cannot decode. Python's reader accepts some input that Rust's
  rejects. Never cache a failed read as an empty result.
- Drop rows of deleted sources, but only after a walk without errors.
- Parse changed files on a few threads (at most 8), so that the first scan is fast too.
- Report how many files were parsed and how many were reused.

Compare cold and warm results with direct reads. Exercise a missing, locked, read-only
or damaged cache, including a changed value in an otherwise valid row. Test same-size
rewrites with restored mtime, replacement during a read, creation and deletion, and two
processes scanning with different field lists.

## Phase `index`: small dismissal update for the artifact index

On a signature miss, `agent_scan/index/dismissal.rs` compares the entire dismissed table
with the desired set and writes the differences. Only `force=True` rewrites every row.
Athena has 114,195 rows against 109,241 JSON identities. The extra rows include 482
bundle-only identities and the session backfill. A JSON-only comparison can delete both
kinds. The 4 s session pass restores only qualifying members.

Add an operation for the identities added by a cleanup and the removals confirmed by a
wipe. Its reference result is a full sync from current JSON plus **hidden** bundle
identities, followed by the existing session backfill.

- Apply changes and reconcile affected rows in one write transaction. Preserve unrelated
  identities. Make repeats idempotent even for a null `raw_suffix`, which SQLite allows
  more than once in this key. Notify readers through the existing dismissal change
  sequence when the set changes.
- Reuse the full pass's matching, lineage and liveness rules. Find candidates by
  timestamp **and** parent and retry references across matching projects and workflows.
  A dismiss can delete the root artifact row before this call. Follow session and retry
  links from the remaining rows. Never backfill a live or uncertain member.
- Reconsider derived rows on removals too. A surviving member can have a different
  suffix from its removed root. Drop a backfill that lost its only reason to be hidden,
  and keep an independent JSON, bundle or other qualifying dismissal. The current table
  does not distinguish these origins. Use direct source evidence or request full
  reconciliation when the affected set or its origins are unclear.
- Invalidate the stored `dismissed_projection` proof atomically with the change. Leaving
  an old signature in place can let a later sync skip needed repairs. Provide a
  dismissal generation that the full sync can check in the transaction that applies its
  result. Include backfill and metadata publication in the guard. Keep slow file reads
  outside the write transaction.

Compare both the rows and normal query visibility with the reference result after adds
and removals. Cover sessions, retries, clans, a missing root, a surviving member, shared
and null suffixes, an absent removal, repeat updates and concurrent writers. Include a
backfilled member that also has its own dismissal.

## Phase `bridge`: shared Python calls and recovery

After both Rust changes land, move `sase-core-revision.txt` once with
`just ratchet-core-revision` and check that the pin contains both commits. Test both
bindings through `require_rust_binding`. Own the thin scan adapter and the small-update
entry point in `agent_artifact_index_lifecycle.py` alongside full sync. Give `cleanup`
and `registry` the same tested interface.

- Use an explicit request for a small update. Existing `added=` callers pass a full set
  and can also be processing removals. Keep their contract.
- A small update needs a populated starting table. Handle a new or incomplete
  projection, including one last built from JSON alone. Use the existing full sync from
  fresh sources for initialization or ambiguous repairs. Distinguish a pending full
  verification from a missing baseline so consecutive normal updates stay fast. A
  missing index still returns false. Only corruption warrants quarantine, rebuild and
  full resync. A busy lock never does.
- Guard full syncs against concurrent changes. Today `_sync_projection` can take a TUI
  snapshot, spend a minute verifying bundles and stamp the old set with newer
  signatures. Refresh queued snapshots that may already be stale when work begins. Check
  source versions and use the Rust generation guard before applying results. Retry from
  fresh inputs on conflict. A late sync must neither undo a kill or wipe nor certify
  stale rows as current.

Test a paused startup sync racing a cleanup and a wipe, a missing baseline, corruption,
lock contention and two successive fast updates followed by full sync. Compare
visibility before and after that final sync.

## Phase `cleanup`: kills and dismisses

- **Use the small update** in all four transactions: single and bulk kill
  (`_kill_transactions.py`), single and bulk dismiss (`_dismissing.py`). `,x` uses the
  dismiss path for finished agents. The kill path is the worst today, because it calls
  the sync without `added=` and so checks every bundle on a signature miss.
- Pass only the batch that `add_dismissed_batch` successfully merged, after excluding
  gate-protected identities on kills. Keep the survivor handling and transaction order.
  Kills sync before artifact deletion, dismissals after it.
- **Keep error handling.** Both kills ignore a false sync result. Only bulk kill also
  catches exceptions from that call. Dismissals surface either failure.
- **Defer stale-row maintenance.** It costs 2 to 12 s. In `_index_maintenance.py` only
  terminalization is limited to once an hour. The worker also runs a projection sync on
  every request. Give cleanup completion a coalesced, maintenance-only request that
  respects the hourly limit, navigation and schema rebuild gates. It must neither launch
  a full sync nor displace an existing request or replay a pre-wipe snapshot. Keep the
  startup sync and the `auto_dismiss_completed_agent` call with `added=` working.
- **Record timings** with durable `LaunchTimingRecorder` operations around
  `run_persist_cleanup` (`agent_cleanup` for load, terminate, dismissed index, artifact
  index, notifications and side effects) and the `sase run` path in
  `main/query_handler/_launch.py` (`run_launch` for force-reuse plan, wipe and launch).
  Existing spawn timing starts too late to measure the wipe.
- **Keep those timings around.** Uncontended `store_git_write_lock` records push
  everything else out of `tui_launch_timing.jsonl` within about an hour. Write them only
  when the wait was 100 ms or more, or the lock was not cleanly acquired.

For all four transactions on a healthy index, assert no bundle verification, whole-set
comparison, full backfill or inline maintenance. Verify bundle-only and backfilled rows
survive, older dead turns stay hidden and protected agents stay visible. Exercise the
background queue with a pending forced sync. Update the dismissed-save audit and call
mocks to track the new operation. Test both sides of the timing threshold and failed
lock acquisition in `test_sdd_git_contention.py`. Keep the termination, recovery and
barrier assertions.

## Phase `registry`: the relaunch itself

- Use one core scan per rebuild for `collect_artifact_entries` and
  `collect_dismissed_bundle_entries`, and a fresh one for `load_wipe_catalog`. Keep the
  Python derivation of names, sessions, clans and owners. Read dismissal state and owner
  configuration afresh. Never reuse a pre-wipe result after deletion.
- **Keep the field list in one place**, next to the code that uses it. Include the older
  spellings (`agent_family` and its variants, the nested turn objects) and the import
  and owner fields. Include the wipe's parent and retry links in both metadata files and
  bundles, including `retried_as_timestamp`. Test that every field consumed is covered.
- **Separate unsupported JSON from an incomplete scan.** Use today's JSON reader for
  unparsed files and recheck the file version. The existing helpers conflate I/O
  failures with absent files. Retry transient failures. If the walk or read is still
  incomplete, preserve known reservations and refuse an unproven allocation or wipe.
  Never publish a partial registry as fresh. Keep the final target, process and custody
  checks on direct, current reads.
- **Check the sources actually scanned.** Today `_commit_rebuild_locked` checks the
  registry file, then `_registry_data` stamps the entries with a new walk. That can sign
  a source added during the scan without adding its name. Compare with the scan's
  observations under the allocation lock and refresh changes or retry before publishing.
  Keep the bounded retries, locked fallback and live claim recheck. The lock only
  serializes registry writers. Keep parsing outside it in the normal path, including
  when a cache lock is busy.
- Cover the same inputs in the reservation freshness check. Today
  `source_signature_paths` covers artifact directory paths and at most one bundle shard
  level. Detect changes to nested bundles and to name fields in existing
  `agent_meta.json` or `done.json` files without making unrelated live output invalidate
  the registry. Recheck changed inputs cheaply when their name fields are unchanged.
  Keep reservation reads independent of the display memo.
- **Release names in one rebuild.** `_remove_verified_batch` deletes each name on its
  own and then rebuilds. The first delete can already rebuild under the name lock. Pass
  the expected owners from wipe planning into the final rebuild. In both commit paths,
  drop only matching carried reservations and equivalent spellings under the lock.
  Preserve newly claimed or newly planned owners, including on retries. Surviving
  sources can still reserve the name. Check all equivalent spellings before reporting
  release. Report ownership changes per name and prevent a residual retry from wiping
  the new owner.
- **Use the small dismissal update in the wipe.** `plan.suffixes` describes the intended
  cleanup. `_remove_dismissed_index_entries` currently counts even a failed write, and
  bundle summary deletion is best effort. Check actual removal from JSON, bundle files
  and summaries. Preserve surviving or concurrent dismissals. On partial failure or
  uncertain evidence use the repair path and retain the wipe's error reporting. Keep
  artifact-index deletion separate.
- **Write the registry as compact JSON.** Today's indented form takes 1.4 s for 55 MB
  while holding the global name lock. Compact takes 0.4 s. Readers do not change.
- `sase bead work`, retries and `sase agent restart` use the same functions and get
  faster too. Run their tests as well.

For one uncontended forced reuse of a concrete name on a warm, healthy store, expect one
catalog, at most two rebuilds, no bundle verification and parsing only for changed or
deliberately uncached files. Compare cold and warm registry entries **and wipe targets**
with direct reads for sessions, retries, clans, imports, collisions and damaged files.
Test an owner appearing between scan and commit, a new reservation during release, and
failed JSON or bundle removal. Update the old `force=True` and per-name delete mocks in
`test_agent_name_wipe_basic.py` and `test_agent_name_wipe_monitors.py` to check the
replacement operations. Keep all stop, save, session-root and approved-directory guards.

`cleanup` and `registry` can run at the same time. Only `registry` edits the name and
wipe code. Only `cleanup` edits TUI actions, timing callers and the dismissed-save
audit. Both use the interfaces landed by `bridge`.

## Phase `prove`: speed and safety together

- **Concurrency test.** In a temporary home, relaunch four different killed agents from
  separate processes while a fifth adds unrelated named artifacts. Coordinate the writes
  so they overlap the scans and then stop. Check for lost names and duplicate claims,
  including for the new artifacts. Also race two claims for one name. Count retries and
  locked fallbacks in the benchmark. Force the fallback in a separate test and require
  the same safety guarantees there.
- **Benchmark.** Add a slow-marked one under `tests/perf/` that builds a large archive
  and times cleanup, wipe and rebuild, cold and warm.
- **Measure at real size.** Copy only the necessary stores into a private temporary
  `SASE_HOME` using SQLite's backup API for databases. A copy alone still points at live
  absolute paths in registry entries, bundles and indexes. Rebase or rebuild those
  references and reject paths or symlinks escaping the copy. Use synthetic targets and
  stub process signals, real runner starts and external side effects. Never run a kill,
  wipe or rebuild against the live home. Delete the copy afterwards.
- Time the same cleanup and `sase run` paths before and after, through the stubbed
  launch boundary. Measure a running and a finished target, alone and four at once.
  Report each proc's elapsed time, including the slowest in each batch, separating first
  use from a warm cache. Record scan counts, files parsed, lock waits and repairs
  alongside the times on the bead and in `docs/contribute/perf-runbook.md`. Identify any
  unmeasured launch costs.
- **Fix what misses the goal**, if the timings show a cause inside this plan's scope.
  Otherwise report the number and add a `PROPOSED FOLLOW-UP:` note on the phase bead.
- **Docs.** Add the cache file to the registry paragraph in
  `docs/reference/tui/agent-workflows.md` and to any page that lists state files.
  Explain how to read the two new timing records in the perf runbook.

## Checks for every phase

Run `sase tool run check` in each repo that changed
(`decisions:check-full-is-explicit`). Use counts and controlled races for regression
tests. Run the slow benchmark separately for wall-clock measurements.

## Landing

The land agent does these in order:

1. Confirm that the `prove` numbers meet the goal, or say plainly by how much they miss.
2. Look at `sase-wy`, which reports the same slow registry rebuilds. If this work covers
   what is left of it, close it with a note that names this epic. Otherwise add a note
   that says what remains.
3. Record the return on the Bob bead before closing this epic:
   `sase bead return sase-29f -o done -s '<result>' -v '<how Bryan checks it>' -e <commit>`.
   To check, Bryan restarts the TUI so that it runs the new code, presses `,x` on an
   agent, submits, and compares the `kill` and `launch` procs in `sase proc list`.
4. Close this epic. If `sase-29f` is still open after that, close it with a note that
   says what was verified.

## Not in this plan

- **Launching before the cleanup has settled.** It would save a few more seconds and
  give up the protection in rule 1.
- **Waiting for a free runner slot**, or for `%wait` conditions, after the launch.
- **Removing startup verification.** It still runs in the background when the projection
  needs it.
- **The size of the cleanup request.** Building it takes 0.2 s.
