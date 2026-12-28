---
tier: tale
title: Say when something else closed the bead a run worked on, and land the epic
goal:
  The Agent Card says "Also closed" only when the run itself closed the bead, and epic
  sase-25r.1 and its sponsoring task sase-25r are closed.
size: medium
proposed_by: bbugyi200.athena.sase-25r.1.land
proposed_with: claude/opus
bead: sase-25r.1
status: done
---

- **PARENT:**
  [202612/attach_existing_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)
- **BEAD:**
  [sase-25r.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-25r/sase-25r.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-25r.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-25r.1.land.md)
- **COMMITS:**
  - [5bfe45f](https://github.com/bobs-org/bob-plugins/commit/5bfe45fb67428ce8d31c94a523a56ee1b900447d)
    — fix(ledger-tools): show when a bead closed without the current run

# Plan: Say when something else closed the bead a run worked on, and land the epic

Epic `sase-25r.1` lets a Bob task work on a bead that already exists. All nine phases
are done and checked. One promise of its plan is still broken, and this tale fixes it
and then closes the epic.

## The problem

The plan's event table says: "Anything else closes the bead first: stays closed; the run
carries on and its review says so." The review does not say so. `bead_note_facts` in
sase-bob writes `for_bead_state: closed` whenever the bead is closed, no matter who
closed it. The Agent Card then reads `Also closed sase-lk`, in the box for facts that
SASE vouches for. That row is where a wrong close is meant to be caught, so it must not
be wrong itself.

It happens when a person or another run closes the bead during the run, when a person
cancels the bead, and with `keep=true` when somebody closes the bead anyway.

## What changes

A fourth value, `closed_elsewhere`, for `for_bead_state` on the agent note.

| The bead at the end of the run | State              | Row on the Agent Card                 |
| ------------------------------ | ------------------ | ------------------------------------- |
| This run delivered it          | `closed`           | `Also closed sase-lk` (as today)      |
| Closed in any other way        | `closed_elsewhere` | `sase-lk was closed without this run` |
| Open                           | `open`             | `sase-lk stays open` (as today)       |

Whether this run delivered the bead is read from the close reason with sase's own
`delivered_by` (`sase.core.bead_read_facade`), because core owns that text. The bead
counts as delivered only when that returns this run's bead ID.

The parts can be installed in any order. A plugin from before this change shows
`For sase-lk` for a state it does not know. For a bob from before this change, see
sase-bob below.

These decisions hold and do not change: `decisions:run-links-to-its-bead` and
`decisions:canceled-bead-stops-agents` in sase, and
`decisions:machine-owns-agent-request` in bob-cli. No memory note changes. The epic's
reviewer decisions stay as they are, `close_timing = finish` and `guard_close = no` in
particular.

## Rules for the work

- Open `sase-bob`, `bob-cli` and `gh:bobs-org/bob-plugins` with `/sase_repo`, and read
  each repo's `AGENTS.md` first when it has one.
- Never edit vault files. Use made-up examples in tests and docs.
- The Rust builds are slow. Start them early and at the same time, each with its own
  `CARGO_TARGET_DIR` and `CARGO_BUILD_BUILD_DIR`, so that they do not wait for each
  other's lock.

## bob-cli

- `src/native/agents/model.rs`: add `ClosedElsewhere` (`closed_elsewhere`) to
  `ForBeadState`, including `ALL`, `as_str` and the doc comments. The flag takes its
  values from `ALL`. Bob still never reads the bead itself.
- Docs: the state table and the `-B` row in `docs/agents.md`, and the sentence about
  `for_bead_state` in `docs/reference/json-outputs.md`. That page is at its word limit,
  so shorten something else there if the check asks for it. Run `just docs-gen` for the
  CLI reference.
- Tests: the new value is accepted, stored and shown
  (`src/native/agents/dispatch_tests.rs`, `tests/cli/agents.rs`,
  `tests/cli/agents_claim.rs`).
- Checks: `sase tool run check` and `just docs-check`.
- The `package` job of bob-cli CI is red because of
  `src/native/task_demote/round_trip.rs`. That belongs to epic `bob-cli-18w.1`, which
  has a note about it. Leave it alone.

## sase-bob

- `src/bob_sase/for_bead.py`, `bead_note_facts`: return `closed` only if this run
  delivered the bead, and `closed_elsewhere` for any other closed bead.
- `src/bob_sase/gateway.py`: also find out whether bob knows the new word, from the same
  `bob agents update --help` text that is read today. The word is followed by a comma
  there, so splitting on spaces is not enough. Do not add a second call to bob per pass.
- With a bob that lacks the word, write `for_bead` and an empty state, which clears it.
  The card then reads `For sase-lk`: less, but true. Both writers need this:
  `_write_note` in `harvest.py` and `_write_dropped` in `cancel.py`.
- `src/bob_sase/health.py`: `bob.for_bead` warns when bob lacks the word, with the hint
  to update bob-cli.
- Unit tests:
  - `tests/test_cancel.py` has cases that expect `closed` where the run did not deliver
    the bead. They now expect `closed_elsewhere`.
  - Add cases for a bead this run delivered, one that another run delivered, one closed
    by hand with `keep=true`, and an older bob in both writers.
  - Extend the doctor case in `tests/test_cli.py`. The fakes in `tests/fakes/` must list
    the new word in their help text.
- End-to-end, `tests/e2e/real_sase_works_on.py`: check the state on the agent note
  against real stores. `done`, `epic` and `redo` give `closed`. `cancel_bead` and
  `redo_manual` give `closed_elsewhere`; both assert `closed` today. `redo_manual`
  already closes the bead by hand while the run is open, so it also proves that the run
  still reaches review.
- Docs: the **Review** paragraph about `#for` in `docs/dispatch.md`.
- Checks: `sase tool run check`, with `sase-research-artifacts` installed in the venv as
  `tests/e2e/README.md` describes, and all of `tests/e2e/test_real_sase_works_on.py`
  with a debug bob built from the changed bob-cli. The file's cases do not depend on
  each other, so run them as four or five pytest processes at once, each with its own
  `--basetemp`.
- 13 unit tests fail without this change too, and are tracked: six in
  `tests/test_macro_workflow.py` (`sase-22u`) and seven redo tests in
  `tests/test_reactions.py` (`sase-22t`, `sase-22k`). Any other failure is yours.

## bob-plugins

- `plugins/bob-ledger-tools/src/142x-agent-for-bead.js`: the new row text. Update the
  comment above the function if it no longer fits.
- `scripts/test-ledger-tools-agent-for-bead.cjs`: the new state in AFB1, AFB4 and AFB6.
- `docs/agent-for-bead.md`: a table row for the new text, and a sentence that says what
  to do with it in review. The bead was settled without this run, so check whether the
  run's work is still wanted.
- Raise the version in the plugin's `manifest.json`, then `npm run build`.
- Checks: `npm ci`, `npm run validate`, `npm run test:unit`, `npm run test:perf` and
  `npm run docs:check`. Run `test:perf` on its own, because it measures time.
- Deploy with `bob plugins sync`. Never pass `-F`. If it refuses, follow `AGENTS.md`.

## Close the epic

Do this in the same turn, once the checks above pass. Nothing here needs the SHA, push
or CI result of this work. The follow-ups of all phases are already triaged in note 1 of
`sase-25r.1`, so do not file them again.

1. Run `sase bead epic-symbols sase-25r.1`. There were none at planning time. If one is
   listed, resolve it, or re-key its Justfile line to a bead that is still open and
   needs it.
2. Record the return of the sponsoring task:

   ```bash
   sase bead return sase-25r -o done \
     -s "Bob tasks can name a bead with #for, and sase bob add makes one from a bead. Update sase, then sase-bob, on all three machines before using it." \
     -v "After updating, check sase bob doctor on each machine. Then run sase bob add on a small bead and tag the task: the bead shows the run under RUNS, closes with it, and the Agent Card says Also closed." \
     -e plan:202612/attach_existing_bead.md \
     -e file:explicit:9546f8349ec0dd7a62c536e6
   ```

   The second ref is the research report. Its `research:` label did not resolve at
   planning time, and the epic's plan names this ref for that case.

3. Close the epic: `sase bead close sase-25r.1 --note "<what you verified>"`. Say that
   note 1 holds the landing check and the triage, and that this tale closed the gap it
   names. Never use `--force`.
4. Run `just symvision` in the sase checkout.
5. Set `status: done` in the frontmatter of the epic's plan file.
   `sase bead read sase-25r.1` prints its path under EPIC PLAN.
6. Closing the epic should close `sase-25r` as well. Check with
   `sase bead read sase-25r -r "Did the delegated close go through?"`. If it is still
   open, confirm that the return is recorded, then run
   `sase bead close sase-25r --note "<what you verified>"`. It has no parent, so stop
   there.

End with a summary that gives Bryan the order for using this:

1. Update sase and its core on athena, apollo and the Mac.
2. Update bob-cli and sase-bob on all three, and check `sase bob doctor` on each.
3. Only then use `#for`. A sase-bob from before this epic warns about an unknown macro
   and launches the agent without attaching it to the bead.
