---
tier: tale
title: Keep epic recovery working after a project is renamed
goal:
  The epic_liveness job ends ok on athena and apollo again, and the next renamed project
  can be repaired with one sase bead doctor flag.
size: medium
proposed_by: bbugyi200.athena.sase-24x--review
proposed_with: codex/gpt-6.3-astra
bead: sase-24x
create_time: 2026-12-26 05:46:03
status: wip
---

- **BEAD:**
  [sase-24x](https://github.com/sase-org/sase--beads/blob/main/pages/sase-24x/README.md)

# Keep epic recovery working after a project is renamed

Bead: `sase-24x`. It asks for a fix for the errors in
`~/.sase/axe/error_digests/digest_20261225_172815_b98feb7f.txt` on athena.

## What the digest shows

| Cause                        | Errors | State now                                                   |
| ---------------------------- | ------ | ----------------------------------------------------------- |
| `waits/epic_liveness`        | 58     | Still fails about once a minute, on athena **and** apollo   |
| `bob_dispatch/dispatch_tick` | 5      | Fixed on 25 December at 18:29 EST; every recent run ends ok |

**`epic_liveness`.** On 25 December the `tailnet` project became `fleet`. SASE builds a
project's key from `owner/repo`, so the key changed from `gh_bbugyi200__tailnet` to
`gh_bbugyi200__fleet`. The files under `recovery/` in the project's bead store still
name the old key. sase-core rejects them, which has two effects:

- The job reports `check_error` on every run. The other projects are still handled.
- No stranded epic in fleet can be recovered, and `epic_rearm` could not relaunch fleet
  waiters after a reboot, because it reads the same activation.

SASE has no way to move these records to a new key. This is the defect tracked as
`bob-cli-17k`.

**`dispatch_tick`.** A sase-bob test left its sandbox and moved athena's real dispatch
ledger to a schema that the installed sase-bob did not know. The ledger was repaired,
and sase-bob commit `4f6c76c` fixed that test. The guard against a repeat is step 3 of
the approved plan `land_bob_task_live_updates.md` (bead `bob-cli-16u.1`). Do nothing
here.

The log line `gh_bobs-org__sase-bob: not materialized` is not an error. That project has
no bead store, and the job counts it as deferred.

## What to keep in mind

`recovery/` holds one `activation.json` and one file per claim in `claims/`. A claim
reserves an epic's one automatic recovery for a given close, or a re-arm for a given
boot. Its file name is a hash that includes the project key.

**Move the claims together with the activation.** Fleet has two claims, and one belongs
to an epic that is still open. The proc rows of both are gone, so the claim files are
the only remaining record of those reservations. With only the activation fixed, SASE
could recover that epic a second time.

**Keep `armed_at` and `generation`.** `armed_at` is the cutoff that keeps old epics from
being relaunched.

**Keep each claim's `proc_id` and `request_fingerprint`.** With a missing proc row the
same owner can replay a matching claim. Fleet's scheduler derives a different pair from
the new key, so its request for the same close gets `not_local_winner` and no launch
permit. Before either repair, check each claim being moved against the destination
identity derived by `recovery_submit.py` for that close or `rearm:<boot_id>`. Refuse if
the pair matches. This can happen on a rename back to the original key.

## 1. Repair fleet's records now

Do this first; it stops the errors and needs no new code. Approval of this plan covers
this one commit and push to `bbugyi200/fleet--beads`.

Use the **installed** SASE (`~/.local/share/uv/tools/sase/bin/python`), not the
checkout's `.venv`. Development code opening live state is what broke the dispatch
ledger. The installed core can already do this with its existing calls.

Run the following steps in a short script via the installed interpreter with `-I -`.

1. Open `writable_bead_store_for_machine("gh_bbugyi200__fleet", ...)` with a workflow
   and holder for `sase-24x` and `prefer_existing_claim=False`. Use only
   `store.beads_dir` for the repair. Require a separate, clean Git root inside the
   lease, with fetch and push URLs for `bbugyi200/fleet--beads` and its normal upstream
   branch on `origin`. Never write to the clone in the primary checkout.
2. Run `refresh_bead_store`, then require `bead_store_write_lock` to yield true and hold
   it through step 5. Require a clean index and worktree (including untracked files) and
   HEAD equal to the freshly fetched upstream. Save that base. If already moved, verify
   the cutoff, generation and both claims against the published change and skip the
   write. Otherwise require `inspect_recovery_store` under the old key to show an
   `armed` activation and exactly two `present` claims with matching activation
   generation. Stop on any discrepancy or if the old key is still enabled.
3. Build the replacement records in an empty temporary directory on the same filesystem
   outside the sidecar worktree. There, call `arm_recovery_activation` with the new key
   and old `armed_at` and `generation` **before** `create_recovery_claim` for each
   claim. The installed core requires a matching activation. Pass the claim payload with
   only `project_id` changed, including `created_at` and `activation_generation`. Omit
   `schema_version` from requests. Require each call to return `created`.
4. Inspect the temporary store with the new key. Require `armed` and both claims
   `present`. Compare payloads by `(epic_id, close_token)` since the file hashes and
   sort order can change. Only `project_id` may differ. Install both new claim files
   without overwriting existing files, atomically replace the activation, then remove
   the two old claim files. Repeat the inspection in the lease.
5. Require exactly the activation edit, two additions and two deletions. Call
   `commit_recovery_records` with `already_locked=True`, `mutation_origin="machine"`,
   `operation_context=store.context` and message
   `chore(beads): move recovery records to the fleet project key`. Require success, a
   clean tree and exactly one commit on the saved base. Check its actual diff with
   rename detection off against those five paths and the verified contents. The commit
   helper can also migrate unrelated files.
6. After unlocking, push only that verified SHA to the checked branch with a normal
   fast-forward push via `sase.sdd._git.run_sdd_git`. Avoid `push_bead_work_launch` here
   because it can rebase over a concurrent old-key claim and publish a mixture. Fetch
   and verify the published commit and records. On a race or uncertain push, accept only
   a verified equivalent move on the remote. Call `schedule_beads_sidecar_convergence`
   for fleet after any confirmed move, including one published by another machine.

On a failed check, stop before pushing. On failure or a lost race, clean up only this
attempt's changes under the lease's write lock, including newly created files and any
confirmed unpublished repair commit. Never reset unrelated work. Revert a published
repair only if no later recovery changes would be lost.

After convergence, verify the activation and both claims under the new key and read the
next complete `epic_liveness` runs. Expect no fleet activation error, `failed=0` and a
structured result of `ok`. Check that neither moved claim was submitted again. Other
projects can affect `submitted`, and a deferred claim can log a fleet warning. `unknown`
may rise by about three for fleet epics whose agent records sit under the old key, and
the job never launches those. Check apollo the same way over `ssh apollo`, read-only,
after its bead clone has synced.

## 2. sase-core: move recovery records to a new key

Open it with `sase repo open sase-core`. This belongs in the core
(`decisions:rust-core-required`). In `crates/sase_core/src/bead/recovery.rs`:

- Add `rekey_recovery_project(beads_dir, request)` with `from_project_id` and
  `to_project_id`. It runs under the bead mutation lock and returns `rekeyed`,
  `unchanged` or `refused`, plus the activation, the number of claims moved, and a
  diagnostic.
- It checks everything before the first write. It refuses, and writes nothing, when an
  id is blank, both ids are equal, the activation is missing, a record is malformed or
  names a third project, or a target claim file exists with different content. Validate
  each record under its own stored key, including each claim's filename. A
  single-project inspection marks the other key's records malformed during an
  interrupted move.
- Under that one lock, use `write_file_atomic` for each missing target claim, then
  atomically replace the activation and finally remove the source claims. The public
  claim creator requires the target activation and takes the lock itself. With the old
  activation, accept only target copies that match a source claim in every field except
  `project_id`. With the new activation, finish removing leftover source claims only
  after verifying every one has its matching target. Return `unchanged` only when the
  activation and all claims already use the new key.
- Add an optional `stored_project_id` to `RecoveryActivationInspectWire`. Set it only
  when the record is valid apart from naming another project. Callers then need not
  parse the message. Validate the cutoff and generation too, since today's validator
  checks identity first. Preserve the existing state and diagnostic for older Python
  readers.

Bind it as `bead_recovery_rekey_project` in `crates/sase_core_py/src/beads/recovery.rs`.

## 3. sase: report the problem and offer the repair

- **Facade** (`src/sase/core/recovery_facade.py`): expose the new call and decode the
  field in both activation and whole-store inspection. With an older core, return the
  usual "unsupported core" result for the repair.
- **Publisher** (`src/sase/bead/recovery.py`): use a dedicated machine lease and the
  clean base, commit, push and confirmation checks from step 1 for the project's actual
  claim count. Use the core operation for the move. Stop if the full preview differs
  from the refreshed records under lock before writing. On a race, verify the fetched
  activation and every expected claim before reporting success. A matching key alone is
  insufficient. Schedule convergence on confirmed success, including a peer's move.
- **`sase bead doctor`**: print a warning when the stored key is not this project's key,
  and name the repair.
- **`sase bead doctor -R/--fix-recovery-identity`**: show the old key, the new key, the
  cutoff and the number of claims, then ask. Inspect under the stored key to get the
  full preview. `--yes` skips only the question. Refuse when the old key still belongs
  to an **enabled** project (compare exact project keys). Showing keys is right here,
  because the key is what gets repaired (`decisions:project-labels-never-keys`).
- **`epic_liveness` and `epic_rearm`**
  (`src/sase/scripts/_epic_recovery_activation.py`): for this case, make the message
  name the old key and the doctor command. It stays a failure, because recovery really
  is off for that project.

SASE does not move records on its own. A key mismatch can also mean the wrong store, and
only a person knows that a project was renamed. `bob-cli-16j` asks for the same
report-then-apply form for agent pages.

Make the helper in `prefix_policy.py` public and reuse it to find the candidate key. It
prefers the current directory, so verify that the preview and leased store both belong
to that project's configured beads repository before applying. Refuse an unknown or
conflicting owner.

## 4. Docs

- `docs/reference/work-units/bead-cli-query.md`: add the check to the doctor list and a
  short paragraph on the new flag.
- `docs/reference/automation/scheduler-default-routines.md`: one sentence in the
  `epic_liveness` text saying that recovery is off after a rename until the repair is
  run.
- Run `just fix` for the generated CLI page and the completion snapshot.

## Tests

- **Core:** preserve the cutoff, generation and claim fields. Test a repeat,
  interruption after each write and deletion, and byte-for-byte preservation on refusal.
  Cover a missing activation, a wrong filename, conflicting copies and an invalid cutoff
  or generation alongside a wrong key. Extend the binding round-trip test.
- **Submission:** with the same owner and no proc row, exercise the real new-key request
  through publication for a moved close and a moved re-arm. Expect
  `no_launch_permit:not_local_winner` and no proc submission. A fresh token can still
  win. Cover refusal of a move back to a matching proc identity.
- **Publisher:** use real clones and the real commit helper with the beads store at the
  Git root. Verify additions and deletions in the published tree, two simultaneous
  repairs converging, and no mixed publication if a competing writer adds an old-key
  claim. Cover dirty or ahead leases and a commit with unrelated changes.
- **Doctor:** warning, preview, decline, `--yes`, nothing to repair, refusal for an
  enabled old project, wrong repository, changed claim with the same count, and the
  parser and help text.
- **Job:** the new message appears, the project still counts as failed, and other
  projects are still processed.

Run `sase tool run check` in both repositories (`decisions:guarded-recipes`). Do not run
`check-full` (`decisions:check-full-is-explicit`). The host moves
`sase-core-revision.txt` when both repositories are committed together, so do not edit
it by hand.

## Close out

Wait until the published repair and both machines' results are verified before closing
either bead. Use the actual published SHA even if another machine repaired fleet first.

1. Close `bob-cli-17k` as `superseded`, with a reason that names `sase-24x`. First check
   that nobody has started it. If someone has, add a note instead.
2. Add a note to `bob-cli-17l`: apollo's job failed only because of the fleet records.
   The `bob-cli-w6` line is a warning and does not fail the job. That bead's other
   point, an epic that never landed, still stands.
3. Record the return with `sase bead return sase-24x -o done ...`, using the fleet
   repair commit from step 1 as evidence. Then run
   `sase bead close sase-24x --note "<what you verified>"`. If step 1 did not clear the
   errors, do not close the bead.

## Not included

- Agent pages and artifact links that still name the old key (`bob-cli-16j`), and old
  bead IDs (`bob-cli-16t`).
- How often the scheduler repeats an error that does not change.
