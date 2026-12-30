---
tier: tale
title: Make a dispatch tick with nothing to do cheap
goal:
  An idle machine runs a full Bob dispatch tick every five minutes instead of every
  minute, and new tags are still picked up as fast as now.
size: medium
proposed_by: bbugyi200.athena.sase-282--review
proposed_with: codex/gpt-6.3-astra
bead: sase-282
create_time: 2026-12-30 05:59:20
status: wip
---

- **BEAD:**
  [sase-282](https://github.com/sase-org/sase--beads/blob/main/pages/sase-282/README.md)

# Plan: Make a dispatch tick with nothing to do cheap

Delivers `sase-282`, the Bob task for `sase-279`. All code changes are in the `sase-bob`
repo (`sase repo open sase-bob`).

## What costs the time

I read the Mac's tick log, ledger and vault without changing anything.

| Finding on the idle Mac                                                  | Number                    |
| ------------------------------------------------------------------------ | ------------------------- |
| `routine:bob_dispatch` in the 30-minute sample                           | 12.44% of a core          |
| CPU per full tick, from that share and 0.87 starts a minute              | about 8.5 s               |
| Idle ticks before 2026-12-28 16:00, when no bead store was opened        | harvest about 0.03 s      |
| Idle ticks since then, which each open one bead store and read the index | 4–6 s in that stage alone |
| Starting Python and loading the config                                   | 0.2 s CPU                 |
| `bob agents list`                                                        | 0.03 s CPU                |
| `bob agents requests`                                                    | 0.8 s CPU                 |
| Reading name, time and size of all 8,253 notes in the vault              | 0.04 s CPU                |

Two things keep opening a store although nothing can come of it:

- **A run that nobody works on.** During the sample one request was still `launched`.
  Its agent was dead, and its card had said `running` since 20:10 and did not change all
  night.
- **A failed card.** Another agent may take it over at any age, so each tick reads its
  bead. The Mac has one from 2026-12-26.

So "no unfinished request" is too strict a test for idle: it would not have helped in
the sample.

## Why not an `fs` trigger

- **It would miss tags.** Bob touches `agent-tasks-changed` only for changes that a sync
  brings in. A tag typed on the Mac itself does not touch it and waits for the tick.
- **Watching the vault fires too often.** Other machines write their agent notes into
  the vault. In the sample it changed in 19 of 30 minutes, and in 18 of those only under
  `agents/`.
- **It cannot see the ledger**, so it does not know that a tag has to settle or that an
  agent is at work.

I expect a look at an unchanged vault to cost about 0.4 s of CPU. This needs no change
in `sase` or `sase-core`.

## Design

A full tick that finds nothing to do, with nothing under way, leaves a **rest mark** in
the ledger. The next tick first takes a cheap **look**. If nothing it depends on has
changed, it stops there. Otherwise the same run goes on as a full tick.

Put this in `src/bob_sase/rest.py`. Only `run_tick` with the normal stages may rest.
Make the decision inside `run_pass`, under both locks, before `_run_stages`. Keep the
usual wait for the ledger and run a full tick after contention. The short lane also
calls `run_pass`. It always runs its stages and never leaves a rest mark.

### When a full tick leaves a mark

All of these must hold.

- The outcome is `no_op`, no store failed to open, and every stage count is zero except
  `tagged`, `foreign` and `reported`. Store openings and index reads are separate counts
  and can be nonzero. The report succeeded and `_admission_mode` did not have to report
  `off` because it could not read the journal.
- The stages finished their work. If cancels, logged runs, live updates or reach left
  rows unread when time ran out, leave no mark even when no count changed. If Bob
  skipped a note, its list or request scan can succeed with warnings. Treat that as
  incomplete.
- The ledger has no observation in any state. So a tag that settles, waits or is refused
  keeps full ticks running every minute.
- Every unfinished request is `launched`, or `revoked` with `bead_settled == "ready"`.
  It has a bead, is not a research run, and has no cancel seen. No row, even a terminal
  one, has `bead_settled == "canceling"`. Logging a failed run can leave it that way.
  Also rule out a mark if `CancelDesk.follow` saw work left to stop in SASE. That check
  happens in harvest and can leave both the row and the counts unchanged.
- `ReachDesk.waiting()` is false. No followed text has a write in progress or a
  `store_unavailable` retry. The hourly late-links check is not part-way.
- **Nobody is at work or waiting on a gate.** Have `RunReads` remember if any lookup was
  live, waiting or unavailable, or had a host verdict of `running` or `needs_you`. Check
  the host's `waiting` flag too. Any of these rules out a mark, even if the run later
  forgets the lookup. So does a SASE without the batch `observe` call.

A proven miss is safe. So is a dead agent with a bare `unknown` completion when the
lookup succeeded and harvest did nothing. That is how an enforced request can still say
`running` on the card. An unavailable lookup is different. Never change which failed
cards harvest follows or try to decide from the age of the card alone.

Clear the old mark before starting the stages. Harvest lends out the ledger lock and can
fail to get it back. If another writer committed during the pass, leave no new mark.
Compare SQLite's `PRAGMA data_version` on the same ledger connection before and after
the stages. This catches even a trip cleared after intake was skipped.

### What the look compares

Take the look **before** the stages and save those readings. A change during the tick
then differs next time. Use stable ordering and nanosecond file times.

| Input                          | How                                                                                                                                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Notes in the vault             | Path, mtime, ctime, size and inode of every Markdown file under `vault_dir()`, including `.MD`. Skip hidden folders. Keep a separate digest for the agent notes listed by Bob        |
| Queued edits and task settings | The same file facts for `.bob/note-queue/*.jsonl`, `_conflicts/journal/*.jsonl` and `.obsidian/plugins/obsidian-tasks-plugin/data.json`. Bob applies queued edits when reading tasks |
| Agent notes that matter here   | All fields from `bob agents list` for notes matching any ledger bead by stem or request by ID, unsettled logged notes, and active bound notes of this host or of no host             |
| Admission                      | The journal's `paused` flag and the count of **all** notes in `UNREVIEWED_STATES`, including other machines' notes                                                                   |
| SASE's agent index             | mtime, size and inode of `default_agent_artifact_index_path()`, and of its `-wal` file when that is not empty                                                                        |
| Ledger                         | Each request's ID, state and `updated_at`, the number of observations, the active trip, launch authority, rollback flag and `last_lane`                                              |
| Configuration                  | `BobSaseConfig.summary()`, `host_slug()` and the file facts for Bob's own config. A change of writer can make a foreign tag ours                                                     |

Bob scans for tasks even under its agents folder. Set aside only the exact paths in
`bob agents list`. Always count a note that holds an unfinished request's task with the
ordinary notes, so an edit or cancel wakes the tick even after the tag is gone.

If **only** the listed agent files changed and intake is on, ask `bob agents requests`
through `BobClient`. Run the full tick now if any tag for this host appeared or
disappeared. Compare the owned pairs of locator and occurrence with `ledger.baseline()`,
since a baselined tag must be seen to go away too. Let intake read afresh after cancels
and updates. If the sets match, update just the agent file digest from before the scan
and keep the original expiry. This lets another machine update a card without opening a
bead store here.

- Read only file metadata. Bob reads the contents. Use the same environment as Bob,
  including `BOB_CONFIG_FILE` or, by default, `bob/config.yml` under `XDG_CONFIG_HOME`
  or `~/.config`. Store only digests and times, never vault text or paths.
- Compute the ledger part when the full tick ends, because a tick moves `updated_at`.
  Recheck `ReachDesk.waiting()` before skipping. The lane can save a pending edit
  without touching the request.
- On a failed look, run the full tick and leave no mark. Allow absent optional files,
  but catch errors even when listing a subfolder. A missing index, an unreadable
  admission status or an incomplete answer from Bob proves nothing.

### When a rest ends

- At the first relevant change or when the hourly late-links pass falls due, if enabled.
- After `dispatch.rest_seconds`, a new key in the range 0–300 with default `300`. `0`
  turns off the look and clears any mark. Ignore a mark dated in the future. Count from
  the start of the full tick's look. A resting tick never restarts the clock.

SASE holds grants when the admission report is older than
`bead.approved_launch.report_max_age` (10 minutes by default). Use
`get_approved_launch_report_max_age_seconds()` from `sase.bead.config` on each look. Run
a full tick if the report would reach that age by the next minute, or if the limit is
unknown.

### What a resting tick records

- The result is `no_op` with the reason `rest` and all counts zero. Record the time in
  `stage_ms["look"]` so the summary shows `look_ms` on both short and full ticks. Update
  the stage order assertion in `tests/test_run_reads.py`.
- With intake on, move `intake_read_at` to the moment before the look. This lets
  `_arrived_at` keep the arrival time of a later tag in the start-time statistics. Leave
  it alone when intake is off or tripped.
- It leaves `last_tick` alone, which stays the last full tick.
  `sase bob dispatch status` adds since when the machine rests and when it last looked,
  in text and in JSON.

## What changes for Bryan

- **Tags and edits** still get a full tick in the same run that notices them. The next
  ones follow every minute until the tag has settled. The short lane is unchanged.
- **Changes that only SASE knows** and that start no agent on this machine, such as a
  bead canceled in SASE or a return from another machine, reach the card within about
  five minutes instead of one. This applies only while nobody is at work here. A
  person's cancel still stops agents through SASE independently of Bob's tick
  (`decisions:canceled-bead-stops-agents`).
- **Athena** almost always has agents at work, so its ticks stay as they are. That is
  `sase-237`.

With an unchanged vault I expect about 3.5% of a core, down from 12.4%. That allows 0.7%
for the looks and 2.8% for a full tick every five minutes. If card changes cost an extra
`bob agents requests` in 18 of 30 minutes, add about 0.8% of a core.

## Steps

1. Add `rest.py`, the `RunReads` method, the ledger check and the calls in `tick.py`.
   Pass through warnings and unfinished work from the stages. Update the module
   docstring of `tick.py` and the job description in `dispatch_tick.py`.
2. Add `rest_seconds` to `config.py`, `config.schema.json` and `default_config.yml`, and
   correct the routine's description there. It says that some stages run on every tick.
3. Show the rest in `dispatch status` from the ledger alone. Keep status read-only.
4. In `docs/dispatch.md`, update the config table, "The tick" with a short "Resting"
   section and the new reason, "Quiet agents", the table of switches to go back, and
   every place that promises "each tick" or "the next tick" where a rest changes that.
5. Measure on the Mac, then finish the beads.

## Tests

Use the whole-tick world in `tests/fakes/tick_world.py`, a minute apart on one ledger.
Point the look at a temporary vault and index. Change the files as well as the in-memory
vault. For the agent cases use the real clients over a fake `observe` as in
`tests/test_run_reads.py`. The world's `FakeAgents` alone bypasses `RunReads`.

- An idle machine: the second tick opens no store, does not read the index and does not
  call `bob agents requests`. The sixth is a full tick again.
- Start with the stopped enforced worker in `tests/test_harvest.py`. Its card still says
  `running`, the process is dead and there is no final verdict. Check that the next tick
  rests after a quiet full tick. An unavailable lookup must keep it awake.
- Try a current failed card both inside and outside the seven-day correction window.
  With nobody taking over it rests. Change the index and give the bead a new live
  worker. The next tick follows it.
- A tag added while resting is observed in that same tick and reserved after as many
  ticks as without a rest.
- Repeat for a local tag with no sync marker, a tag in `.MD` under the agents folder, a
  queued change alone, and a foreign tag that becomes ours on a config change.
- Change one input at a time, including a WAL write, a pause and the review count. Check
  an unreadable subfolder and a request scan that returns a warning.
- Another machine's ordinary card update can cost a request scan but no store opening or
  restart of the timer. A tag added inside a listed note still wakes intake.
- No mark is left while an agent is live, a cancel waits for its sync or for agents to
  stop, a logged run is still stopping, a text waits to go out, a tag is refused or
  waits, a gate is open, a research run is under way, or a stage ran out of time or
  deferred something. Use one parametrized test.
- A note that changes during the full tick ends the rest at the next look. Clearing a
  trip while harvest lends the lock prevents a mark. The lane never skips a pass.
- `rest_seconds: 0` behaves as today, and a mark from the future is ignored. A short
  report lifetime brings the full tick forward. Check the times in both status formats.
- The arrival time of a tag that comes after a long rest is kept. A rest with intake off
  or tripped leaves `intake_read_at` alone.
- The mark contains no vault text or path.

Run `sase tool run check` in `sase-bob` (`decisions:guarded-recipes`). If the end-to-end
suite can run here (`just e2e` with `BOB_E2E_BIN` set to the absolute path of a debug
`bob`), run it as well, and say so if it could not.

## Measure

The global install on the Mac is not ours to change
(`decisions:global-install-is-human-only`). Check the cost without it:

1. Put the new `src/` and SQLite backups of the Mac's ledger and admission journal in a
   temporary folder on `hypnos`. Point the look at the copies.
2. Run only the unchanged look against the real vault ten times with the installed
   SASE's Python. Give Bob a fresh `XDG_STATE_HOME` inside the folder so that listing
   notes cannot recover an interrupted vault write. Keep all writes in that folder.
3. Count CPU per run including Python startup and child processes. The target is 0.5 s
   or less. Remove the folder.

If the Mac is offline, measure on athena and say so.

The share of a core can only be measured after Bryan has updated the Mac. Report the
figures above as estimates.

## Finish

1. Note on `sase-279` what kept opening the store and what the look cost.
2. After verification, record the return and close `sase-282`. SASE closes `sase-279`.
   Cite the coding agent because the host makes the commit after the turn ends
   (`decisions:host-owned-completion`,
   `decisions:handoffs-end-through-host-completion`).

   ```bash
   sase bead return sase-282 -o done \
     -s "An idle machine checks for changes each minute and runs a full dispatch tick every five minutes by default" \
     -v "After sase update on the Mac, check sase bob dispatch status for a rest and confirm a local tag appears at the next tick" \
     -e "agent:$SASE_AGENT_NAME"
   sase bead close sase-282 --note "<what you verified>"
   ```

## Out of scope

- Ticks with agents at work (`sase-237`).
- Why `dispatch_tick` sometimes hits its 180-second limit on the Mac. Fewer full ticks
  mean fewer chances for it, but the cause is unknown. If the work turns it up, file it
  through `/sase_new_task`.
- The numbers in `docs/contribute/perf-runbook.md`, which describe a past sample.
