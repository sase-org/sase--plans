---
tier: tale
title: Stop false stranded-bead recoveries and end unneeded ones quietly
goal: "A queued agent is never invisible to the stranded-bead check, and a recovery that
  is no longer needed ends as done instead of failing its phase and blocking its
  waiters.

  "
size: medium
proposed_by: bbugyi200.athena.sase-27s--review
proposed_with: codex/gpt-6.3-astra
bead: sase-27s
create_time: 2026-12-29 23:23:59
status: wip
---

- **BEAD:**
  [sase-27s](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27s/README.md)

# Stop false stranded-bead recoveries and end unneeded ones quietly

Fixes task bead `sase-27s`: `dev-3w.1.2` showed FAILED on apollo with
`closed_while_queued`. The phase's work was fine. SASE launched an automatic recovery
that was never needed, and that recovery is what failed.

## What happened (2026-12-29, EST)

| Time     | Event                                                                                                 |
| -------- | ----------------------------------------------------------------------------------------------------- |
| 13:19:45 | `--esc` (`@xlarge`) asks a question. The recorded end of the root `--plan` is 7s later, at 13:19:52   |
| 13:35:04 | The question is answered and `--1` launches. It parks with "Waiting for a runner slot" until 13:46:32 |
| 13:37:31 | `escalation_chop` calls the bead stranded (`unclosed`, last turn `--plan`) and submits a recovery     |
| 13:54:36 | `--1` finishes the phase and closes the bead as done                                                  |
| 14:03:42 | The recovery, held up by a code swap, finally starts. Its bead claim is refused and it ends FAILED    |
| 14:04:14 | `wait_checks` reports that `.8`, `.9` and `.land` can never resolve, because of the failed recovery   |

## Causes

1. **The artifact index marks old data as fresh (likely cause on apollo).** In
   `sase-core`, `upsert_record` (`agent_scan/index/maintenance.rs`) computes the marker
   signatures and `indexed_at` when it writes, but its record comes from an earlier
   scan. A slow reconcile pass can scan a directory while its runner boots, let the
   runner's own newer write land, then overwrite it with the old record and the new
   signatures. Later `Revalidate` queries trust that row. A parked runner writes no more
   markers, so the row stays wrong for the whole wait.
   - Reproduced with the installed binding in a temp directory: 5 of 6 trials left a
     parked run stored with name `run`, no session and `waiting=0`. Three later
     revalidating session queries all missed it.
   - Replaying the incident's timestamps through the reducer without `--1` gives exactly
     the recorded verdict. With `--1` present, the bead is `owned` / `queued`.
   - The TUI's `capacity_drift` log disagreed about `--1` from 13:35:22 to 13:39:37,
     which fits a stale row. The session's own files were cleared by the 14:17 relaunch,
     so which process wrote the row cannot be shown.
2. **Index writes are dropped under contention.** The same function reads and then
   writes in a deferred transaction. SQLite refuses that at once when another writer
   commits in between, and Python logs the error only at debug level. A race with three
   readers lost 104 of about 1,600 writes. These heal on the next pass, but they are
   avoidable.
3. **The wrong turn was judged last.** `stranded_work/classify.rs` relies on a tie in
   `ended_at` to put the final member ahead of a late-finishing root. Here `--plan`
   (`@large`) ended 7s after `--esc` (`@xlarge`). Picking `--esc` would have made the
   bead ineligible for recovery. `_root_done_marker` copies `finished_at` unchanged, so
   the time difference alone doesn't show how the root's marker was written.
4. **An unneeded recovery fails loudly.** Nothing asks again whether the recovery is
   still needed once it leaves the queue.

## Changes in `sase-core`

Open it with `/sase_repo` and read its `AGENTS.md` first.

1. **Sign what was scanned.** Take the signatures and the clock before the scan, and
   carry them with the record into `upsert_record`. Store those signatures, and store
   that time as `indexed_at`, so a directory changed during or after the scan is seen as
   dirty and repaired.
   - Inside the write transaction, compare the signatures with the disk again. If they
     moved, rescan once with a new pre-scan time and signatures. Never pair the retry
     with a later stat. If the directory vanished, don't write the old record.
   - Cover single-row upsert, rebuild, both batches in `refresh.rs` (reconcile repairs
     and discoveries, then stale-row refresh), `selection.rs` and `alias_history.rs`. In
     `selection.rs` use the retried record for the result too. Recheck missing
     directories before deleting rows so a stale walk can't erase a runner's new upsert.
   - A narrow query can also sign data it never read. For example,
     `bead/work_liveness.py` sets `include_waiting=False`. Read waiting, done and
     workflow markers for the shared row even when the caller omits them from its
     result.
   - In `terminalization.rs` carry the observation through both branches. Keep the
     `SourceDone` rescan conditional on finding a done marker and the `Synthesize` race
     and claim checks. A changed live run must never be written as abandoned.
   - The abandoned-row repair in `maintenance.rs` edits stored JSON without a scan. It
     must keep the row's stored signatures and `indexed_at`.
   - Rebuild needs the signatures from before each directory read in `scanner.rs`.
     Taking them from the finished `scan_agent_artifacts` snapshot is too late. Before
     the table reset, account for in-scope runs inserted since the walk passed their
     directory, or the reset can drop a queued run missing from the snapshot entirely.
2. **Take the write lock up front.** Use immediate transactions for these index writes
   so the existing 5s busy timeout applies. Keep the initial scans outside the lock and
   unchanged queries read-only. Handle busy at `BEGIN IMMEDIATE` itself. A repair-only
   batch in either refresh path, selection or alias history is still best-effort.
   Selection can return its fresh records. Reconcile runs before the SQL name/session
   filter, so include fresh matches even if a busy repair left the old name in SQLite.
   Keep errors for required discoveries and deletions. Don't stamp a skipped reconcile
   as complete or cache an unverified result.
3. **Let the session root step aside.** In `_stranded_facts_members.py` pass the
   session, role, artifact timestamp and parent timestamp through defaulted fields on
   `StrandedWorkMemberFactsWire`. In Rust, use the parent chain within that session (see
   `agent_scan/index/group_selection.rs`). For `newest_agent_member` skip a finished
   root only when it has a real agent descendant in the same generation. A gate or
   monitor alone leaves the root as last agent. For `newest_member` let the root step
   aside for a linked gate or monitor too, so a late root can't hide a failed follow-up.
   - The earliest start can belong to a different generation or a non-root. With missing
     or ambiguous links keep the existing end, start and name ordering. Leave live
     ownership, settle grace and completion-failure precedence intact. This follows
     `decisions:below-floor-strands-escalate` and `decisions:rust-core-required`.

No SQLite schema change or index migration is needed. A run's next marker write corrects
its row, and a scan of both machines found no wrongly signed rows among runs in the
current metadata format (49 rows from July on athena use an older one).

## Changes in `sase`

4. **Ask again before a recovery starts.** Check just after `end_canceled_start` at both
   of its call sites in `_run_agent_runner_admission.py` (before and after the slot
   wait). A covering cancel still wins as `stopped`
   (`decisions:canceled-bead-stops-agents`). Scope this to the original `strand`
   successor for this bead. Follow-ups can inherit `escalation_lineage`. Match the
   incident's planned successor, attached or standalone, even if the incident has since
   failed. The recovery stands down when either is true:
   - a direct bead read confirms a close the launch didn't deliberately record, or
   - the stranded-work reducer says `owned` or `delegated`. Collect for this bead with
     its child context and exclude only this run by canonical artifact path before
     reducing. Another queued member of the same session still counts.

   A missing verdict doesn't prove closure. Any other verdict, or a store that cannot be
   read, lets the recovery proceed to the claim.

5. **Treat the claim's refusal the same way.** The local bead store can lag, so the
   claim in `_promote_bead_claim` is the final word. Check the refreshed issue in
   `_BeadClaim._mutate` before an automatic recovery can append a `CLOSED-BEAD LAUNCH:`
   note. A close before submission would otherwise attach successfully. Also catch the
   binding's `ValueError` with code `closed_while_queued:` before the generic
   `RuntimeError` wrapper. Pass a typed refusal through to `launch_agent_run`, recheck
   cancellation against the claim store and return before execution. Preserve ordinary
   refusals, deliberate closed-bead launches and all unrelated errors.
6. **End as `completed`.** Write and index this run's `done.json` with a distinct
   `strand_stood_down` flag and print its `stop_reason`, for example
   `Not started: dev-3w.1.2 was closed (done) while this recovery was queued`. Set
   success and suppress the completion notification. Use normal shutdown to release
   unpromoted claims and the workspace, preserving inherited unsaved work as in
   `end_canceled_start`. Leave the response path empty. A session fork can use the real
   transcripts. `completed` satisfies this member's wait, as a skipped repeat slot does.
   - Carry the flag through the Rust and Python done-marker and stranded member wires
     (default false). In Rust exclude the skipped run from last-turn and cause
     selection, including the root's descendant check. Otherwise its at-floor lineage
     can mask the real last turn and a later recovery can try to fork a nonexistent
     transcript.
   - Keep the run in wait membership. Skip flagged members when choosing the latest
     successful chat in `agent/names/_lookup_groups.py` and `axe/run_agent_refs.py` so
     they don't displace the real response in `wait_chats`. Attached runs can inherit a
     clan. Omit them when flagged before clan forks (including via a tribe) require a
     transcript from each member. Keep exact turn references pinned.
   - In `_escalation_chop_reconcile.py` resolve the matching `launched` incident once
     the successor has this marker, including when ownership or delegation made the
     recovery unnecessary. Otherwise the chop can defer forever or forward a recovery
     that never ran. Use the ledger transition, leave terminal incidents alone and keep
     the one-attempt rule for genuine recoveries (`decisions:escalation-floors`).
7. Declare both commits together so the host pins `sase-core-revision.txt` to the new
   core commit (see "The CI source revision pin" in `docs/contribute/rust-backend.md`).
8. Update `docs/reference/work-units/bead-lifecycles.md` (stranded beads, and the
   `closed_while_queued` paragraph) and `docs/reference/agents/escalation-outcomes.md`
   (strand incidents). Read `docs_writing.md` first.

## Tests

- Core index: observe a directory, change its markers, upsert the queued runner, then
  write the old observation. Check the stored record and signatures before any repair.
  Repeated scoped `Revalidate` session queries must find it. Cover single upsert,
  reconcile and rebuild, plus a narrow refresh that omits waiting markers. Race a second
  marker change against the retry and a live claim against terminalization.
- Hold the write lock from a second connection. Show that the upsert waits and succeeds,
  then force a short busy timeout on repair-only reads. Check selection, both refresh
  paths and alias history, including a runner whose new session only the rescan knows.
- Core reducer: a root that ends 7s after its last member, in both input orders, with
  and without a later gate. Check the selected artifact, action and floor decision
  through the collector and binding. Cover a failed gate follow-up, a lone agent,
  missing or tied starts, a missing root and two generations with the same name.
- Runner: extend the pattern in `tests/test_bead_cancel_runner.py`. A strand recovery
  stands down at either admission check on close, delegation or a different queued owner
  in the same session, and when only the claim sees the close. Assert no provider,
  notification or leaked claim. Test cancellation precedence, inherited work, a
  deliberate launch and a follow-up with inherited lineage. A real strand or unreadable
  admission store proceeds. An ordinary queued close still fails.
- Waits and forks: the incident's session resolves once the real work finishes. A live
  member, a genuine failure or an outstanding bead wait still blocks as before. A
  session wait keeps the prior chat, as do session and clan forks. An exact fork of the
  empty member cannot silently pick another turn.
- Escalation: reconcile the skip twice for both a closed and a still-owned bead. Only
  the matching live incident becomes `resolved`. An already failed incident stays
  failed. A later genuine strand uses the actual worker's model and fork source.

Confirm that each regression reproduces without its fix. Run `sase tool run check` in
both repositories.

## Out of scope

The incident was also marked `failed` with "successor disappeared" at 14:02:57, while
the recovery was alive but waiting for the code swap before writing its name. Athena's
ledger has five more with that reason. File this through `/sase_new_task` as a bug.

## Finish

Record the return, then close the bead:

```bash
sase bead return sase-27s -o done -s '<one line>' -v '<how Bryan checks it>' -e <commit SHA>
sase bead close sase-27s --note "<what you verified>"
```
