---
tier: tale
title: Recover failed pre-ack successors and finish sase-1wp
goal:
  A successor that fails before acknowledging returns its hijack to held even when the
  runner wrote a failed done marker, then epic sase-1wp closes normally.
size: small
bead: sase-1wp
proposed_by: bbugyi200.athena.sase-1wp.land
proposed_with: codex/gpt-6-astra
status: done
---

- **PARENT:**
  [202612/hijack_recovery_ack_timeout.md](https://github.com/sase-org/sase--plans/blob/main/202612/hijack_recovery_ack_timeout.md)
- **BEAD:**
  [sase-1wp](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wp/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1wp.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wp.land.md)
- **COMMITS:**
  - [75a18e7](https://github.com/sase-org/sase/commit/75a18e79cd97baad580f8b9a3704eb9e07eeda53)
    — fix(hijack): return failed pre-ack successors to held with custody restored

# Recover failed pre-ack successors and finish sase-1wp

This is the remaining work from landing epic `sase-1wp`, not a new feature. Implement
the fix and complete the epic closeout in this coding turn. A tale has no land agent and
nothing will resume the interrupted landing automatically. Do not make closeout depend
on this turn's commit SHA, push, or CI result; the host commits after finalization.

## Verified context

Read `sase bead read sase-1wp -r "Need the epic landing review and current readiness"`
and
`sase artifact read plan:202612/hijack_recovery_ack_timeout.md "Need original acceptance criteria"`.
All three phases are closed:

- `sase-1wp.1`, commit `eba5c7852a`: persists launch evidence before waiting, waits for
  a live successor's ack up to the selected **180 seconds**, retains at the ceiling, and
  verifies zombie/reaped child death.
- `sase-1wp.2`, sase-core commit `1958d256e923a12512d1638fe47be33b0c537c1c`: Rust's
  `vacated` successor outcome returns to held after resolver-death and age gates.
  `sase-core-revision.txt` is pinned to this exact commit.
- `sase-1wp.3`, commit `badb8b2a14`: observes vacated successors and restores pinned
  workspace custody before returning the record to held.

The lander read every phase note and the actual implementation/commits. No phase has a
`PROPOSED FOLLOW-UP:` entry; no proposals were filed, corroborated, attached, or
declined. Bootstrap performance is already out of scope in the original plan under
`sase-1wo`; do not create another task for it. These triage outcomes and the remaining
defect are recorded in the epic's landing note.

The only non-epic commit since the epic began was `b4780582fb`, artifact-viewer error
handling, with no recovery integration needed. `origin/master` matched `badb8b2a14` at
review. Recheck later drift before closing.

The 17 tests in `tests/test_agent_hijack_recovery_ack_wait.py` and
`tests/test_agent_hijack_recover_reconcile_vacated.py` passed. Core check run
`bb75c1014891507a8f5f499eef2592b5` exited 0, and its three changed-file SHA-256 hashes
match the current core source exactly. The phase-3 note records a passing `just check`.
There were no `sase bead epic-symbols sase-1wp` entries and no parent bead. The
read-only probe of `hijack-bob-cli-us_1--3-0bba32b977eb` currently returns `uncertain` /
`retain_with_error`; phase 3 observed a live foreign monitor claim. Keep the live ledger
and workspace claims untouched during verification.

## Governing decisions

- `decisions:rust-core-required`: leave the reconciliation decision in Rust and correct
  Python's observation of disk/process evidence. The existing `vacated` wire and binding
  already express the needed result; no new backend rule, schema, or pin change is
  needed for this fix.
- `decisions:check-full-is-explicit`: verify source changes with `sase tool run check`
  (the wrapper for `just check`). Do not run `just check-full`.
- The original epic's final reviewer decision `ack_wait_ceiling = s180` remains binding.
  Do not change the 180-second default.

## Remaining defect and reproduction

In `src/sase/agent/hijack/_recover_reconcile_observation.py::_successor_kind`, the new
terminal-`launched`/no-ack branch also requires
`not _successor_completed(artifacts_dir)`. Thus any nonempty `done.json.outcome`
prevents the new process/claim checks from running. A successor with a failed done
marker falls through to `completed`; without its bootstrap ack, Rust cannot adopt it and
retains it indefinitely.

This is a real runner path: `src/sase/axe/run_agent_runner.py::main` catches errors from
`bootstrap_agent_run`, then `record_runner_error` calls `write_error_done_marker`,
writing `outcome: failed`. Strict inheritance bootstrap can fail before
`_enforce_strict_recovery_bootstrap` writes the ack. An interrupted resolver leaves this
state for reconciliation.

The lander reproduced the bug using only temporary fixtures and the real Python
observer/Rust binding:

1. Use `resolving_record` and `dead_seams` from
   `tests/_agent_hijack_recover_reconcile_support.py`. Supply a readable temporary
   project file with an empty `RUNNING:` field, `expected_claim_owner_pid`, terminal
   admission `state: launched`, `in_flight: false`, matching request/fingerprint, and a
   successor artifact directory with `agent_meta.json` containing a dead PID and process
   token. Record the same successor PID/token on the hijack record. The resolver is dead
   and the record is older than 60 seconds; there is no ack.
2. `gather_reconcile_facts` plus `hijack_recovery_reconcile` yields `vacated` /
   `return_to_held` / `successor_vacated`.
3. Add `done.json` containing
   `{"outcome":"failed","error":"bootstrap failed before ack"}`. The same calls now
   yield `completed` / `retain_with_error` / `uncertain`.

## Implementation and verification

1. Correct the terminal-launched, absent-ack branch so a failed done marker does not
   bypass the existing positive process-death and safe-workspace checks. Remove the
   inappropriate completion exclusion from that branch; do not alter the independent
   `not_dispatched` branch. A done marker alone must never prove death. Preserve
   conservative handling of an existing malformed/unreadable ack, unknown process
   identity, foreign claim ownership, and unreadable claim stores. A live successor
   remains live regardless of a done marker. An acknowledged completed successor
   continues through the existing adoption path.
2. Extend `tests/test_agent_hijack_recover_reconcile_vacated.py` with a regression
   covering the failed-done shape through observation, the actual Rust decision, and
   `reconcile_recovery`: claim restoration precedes held state, custody is pinned to the
   predecessor, and the prepared descriptor is removed. Use the existing
   temporary-store/test seams; never mutate the user's live records. Cover both recorded
   PID/token evidence and located metadata evidence. Include focused safety assertions
   for a live process with a failed marker, a foreign workspace claim, an existing
   invalid ack, and failed custody restoration. Retain coverage that a valid
   acknowledged completed successor is adopted.
3. Run the ack-wait and vacated tests plus neighboring reconcile resolver/settlement
   tests. Read `lint_and_test.md`, then run `sase tool run check` in sase. Do not treat
   a targeted pytest run as the file-change gate. If the gate needs a monitor, use
   `/sase_monitor` with a follow-up that explicitly carries this plan's epic closeout;
   do not use completion that silently skips that work. Core is unchanged: verify the
   pin still covers `1958d256` and retain the matching green core-check evidence above;
   if core changes become necessary, open it with `/sase_repo`, follow its instructions,
   run its check, and ratchet the pin as needed.
4. Re-read the epic and each child with the audited `sase bead read` command and confirm
   all notes and original acceptance criteria are satisfied. Review commits after
   `badb8b2a14`, including any newer base-branch commits, for recovery
   integration/conflicts. Resolve any remaining epic-caused issue before closing. No
   outside-epic follow-ups remain from this review; use `/sase_new_task` for any
   genuinely distinct new unrelated finding and record its disposition on the epic.

## Final step: close epic sase-1wp in this turn

After the implementation and checks pass:

1. Run `sase bead epic-symbols sase-1wp`. Resolve every entry under the Symvision
   epic-whitelist policy, or re-key it only to a still-open later bead that needs it.
   The current review found none. Do this before closing.
2. Close normally with a concrete verification note, for example:

   ```bash
   sase bead close sase-1wp --note "Verified all three phase scopes, notes, commits, the selected 180-second wait, and the pinned Rust vacated outcome. Fixed and regression-tested failed pre-ack successors with done markers; confirmed custody restoration and conservative live-owner/ack guards. Reviewed post-epic drift and completed required integration. just check passed. No proposed follow-ups were present; bootstrap performance remains the existing out-of-scope sase-1wo. No epic-symbol entries remain."
   ```

   Adjust the note to the actual results and include any later integration or follow-up
   outcomes. If close rejects leftover symbols, finish them and retry. If it names
   unfinished phases, complete or reopen the relevant work. Never use `--force` to make
   a successful landing advance; only genuine canceled or superseded work can use the
   explicit reason/resolution path.

3. Run `just symvision` after closing to confirm the whitelist is clean.
4. Use `/sase_repo` to open the `plans` sidecar and the audited artifact read for
   `plan:202612/hijack_recovery_ack_timeout.md`, then set `status: done` in that plan's
   frontmatter at `202612/hijack_recovery_ack_timeout.md` under the printed repo path.
   Include the plans repo in finalization. Mark this tale done through the normal
   plan-completion flow as applicable.
5. Run `sase bead read sase-1wp -r "Need the parent link"`. The verified epic has no
   parent, so finish normally. If a parent was added meanwhile, follow the original
   landing instructions: close only a completed parent phase; for a parent plan, recheck
   its landing note, all descendants/notes, linked plan readiness, and drift, then
   retire symbols, close normally, run Symvision, mark its plan done, and repeat through
   complete directly parented plans. Stop and note the first incomplete or ambiguous
   parent. No force is allowed to advance a successful nested landing.
6. Finish through `/sase_final`; the final code and closeout are committed by the host
   after this turn. Do not wait for that commit before doing steps 1–5.
