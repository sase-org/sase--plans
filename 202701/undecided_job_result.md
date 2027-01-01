---
tier: tale
size: medium
title: Let a scheduled check say "can't tell yet" without raising an error
goal:
  A release repair that is waiting for its next train no longer fills athena's error
  digests
proposed_by: bbugyi200.athena.sase-2av--review
proposed_with: codex/gpt-6.3-astra
bead: sase-2av
create_time: 2027-01-01 09:37:57
status: wip
---

- **BEAD:**
  [sase-2av](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2av/README.md)

# Let a scheduled check say "can't tell yet" without raising an error

## What is wrong

`~/.sase/axe/error_digests/digest_20270101_080736_780ee9a5.txt` on athena holds one
error:

```text
run_every/release_watch[bob-cli]  check_failed
release_watch check failed: cannot tell yet: no release attempt has tried bob-cli-1bs
```

The check could read the train. The repair bead `bob-cli-1bs` closed at 19:35 UTC on
2026-12-31. The newest release attempt started at 18:14 UTC, before that. Only the next
train can show whether the repair works, so `release_watch` refuses to judge it. The job
runs every three hours, so it repeats this "error" until the next train has finished.
The same cause is in seven digests since 2026-12-31 11:14 EST, first for `bob-cli-1bj`
and then for `bob-cli-1bs`. It can recur whenever a check falls between a repair and the
next completed attempt.

The job follows SASE's documented contract.
`docs/reference/work-units/standing-tasks.md` says that a check which can't prove a fix
yet "should report `check_error` until it can tell". A job result has no better way to
say it:

| Result today          | How the standing task judges the repair |
| --------------------- | --------------------------------------- |
| `no_op`, no findings  | `fixed`, although nothing proved it     |
| `ok` with the finding | `missed`, although nothing tried it     |
| `check_error`         | Not judged, but reported as an error    |

So the fix is a fourth result status, `undecided`: the check ran well, and the answer
isn't known yet. `release_watch` is its first user.

Rejected alternatives:

- Let `release_watch` return `no_op` on a scheduled tick and `check_error` on the dry
  run that judges a repair. This needs one repo only, but the same job would then give
  two answers to one question, and every other job that follows the documented contract
  would still fill the digest.
- Filter the message out of the digest. That hides the symptom in one place and leaves
  the job marked as failed everywhere else.

Not part of this plan: repairing bob-cli's release itself, and `sase-2a2`, which tracks
runs that wait for an outdated checkout.

## Design

### The result contract (`sase-core`)

`decisions:rust-core-required` puts this contract in `crates/sase_core/src/axe_chop/`.

- Add `Undecided` to `ChopResultStatusWire` (`wire.rs`). It serializes as `undecided`.
  Keep schema version 1 so existing scripts still work. Older readers reject the new
  value, so only send it to a runner that advertises support. Mark the core commit as
  breaking (`feat!:`) per its repository rules.
- In `validate_chop_result` (`validation.rs`), an `undecided` result:
  - must have a nonblank `reason`. It is the sentence that people read.
  - must omit the findings list. Even `findings: []` claims a clean check.
  - can't propose launches. The existing rule for every status but `ok` covers this.
- In `axe_chop/tests/standing.rs`, round-trip a valid result, checking that `findings`
  stays absent. Reject a missing or blank reason, `findings: []`, a real finding and a
  proposal. Cover both `validate_chop_result` and `parse_chop_result` across the Python
  binding, which the writer and reader use respectively.

### Compatibility between the runner and the script

The runner can discover an executable in another Python environment. Inspecting
`ChopResultStatus` in that process alone misses two cases.

- An old runner with a new core can parse `undecided` and fall through to success. Its
  standing check turns the absent findings into `[]` and judges the repair `fixed`.
- A new script SDK with an old core can fail in `result.write()`, outside the `run_chop`
  exception handler. The process then exits nonzero before writing a result.

Add `undecided` to `ChopResultStatus` in `src/sase/chops/sdk.py` (`JobResultStatus`
already aliases it). In `src/sase/axe/chop_script_context.py`, give `ChopScriptContext`
an `accepts_undecided` field defaulting to false. Set it in `prepare_chop_run_context`
for both job runs and standing dry runs when the runner's core supports the status.
Older SDKs ignore unknown context fields.

Expose `invocation.can_report_undecided` on `ChopInvocation`. Require both the runner's
opt-in and support in the script's own core. Both processes can use the same cached
probe in `sase.core.axe_chop_facade` to validate a minimal v1 `undecided` document with
a reason via the existing Rust validator. A `ValueError` on that document means no
support. Let errors validating actual job output surface as usual.

### The scheduler (`sase`)

- **Job runs.** In `src/sase/axe/chop_runner_script_result.py`, handle a validated
  `undecided` after the nonzero exit check and before dedupe or launch. Use run status
  `no_op` with the result's `reason` on both the run entry and the outcome. Preserve the
  structured result as `undecided`. The scheduler advances `run_every` normally and
  records no error. Leave ordinary `no_op` behavior alone.
- **Checkpoint.** Pass `checkpoint_event="action_failed"` to `finalize_script_chop_run`
  for this result. For `on_action_success`, this clears the pending cursor and keeps the
  last committed cursor. `on_observation` and `on_action_accepted` have already advanced
  before the script runs. Preserve those policies. A skipped trigger still counts as
  true, so jobs awaiting external evidence need a trigger that will fire again. Athena's
  `release_watch` uses only `run_every`.
- **Verdicts.** In `src/sase/axe/standing_check.py`, return `findings=None` and the
  reason from `_read_result` before calling `findings_of`. Add a default-false
  `StandingCheck.undecided` field and set it only for this status. This holds a person's
  start and leaves both ordinary and reviewed runs unjudged.
- **Notices.** In `standing_settle.py`, `_settle` and `_judge` currently return only
  strings. Carry the current check's undecided flag with the reason through both paths
  to `_report_silence` and `_tend_review`. Keep storing the plain reason in
  `last_question`. Allow two days for an undecided check because the release train runs
  daily. Measure from `run.ended_at` for ordinary runs and `closed_at(bead)` for
  reviewed runs. Keep six hours for every other cause, including a real error on the
  next check, and for the queue notice. Preserve existing notice deduplication.
- **`sase standing check`.** In `src/sase/main/standing_handler.py`, print an undecided
  answer in the `open` style. Keep `cannot tell: <reason>` and exit code 1.

`sase standing` and the TUI details already show the run's reason. With no findings
count, `standing_inventory.checked_state` leaves an otherwise open task at `open` and
preserves other states such as `running` or `paused`.

### The job (`bugyi-chops`, external repo `gh:bbugyi200/bugyi-chops`)

- In `release_watch.py`, change only the branch where `untried_repair` names a repair.
  If `getattr(invocation, "can_report_undecided", False)` is false, raise the existing
  `ReleaseWatchError` so `_common.run_chop` still writes `check_error`.
- Otherwise return `undecided` with an `info` headline saying
  `no release attempt has tried <bead> yet`. Use `result_with_summary` with
  `reason="repair_untried"` and `proposals=0`, then set the builder's `reason` to the
  full sentence. This keeps stdout parseable. Leave findings absent and proposals empty.
  Avoid `_nothing`, which sets `findings=[]` and would claim a clean check.
- Preserve the existing GitHub and bead read errors as `check_error`. A missing
  `RELEASES_PAUSED` variable (HTTP 404) still counts as a paused train.

### Texts

- `docs/reference/work-units/standing-tasks.md`: replace the advice to report
  `check_error` after a good fix with `undecided`, and mention the two-day notice where
  the six-hour one is described (two places).
- In `docs/reference/automation/scheduler-jobs.md`, document the context opt-in, SDK
  check, result constraints, `no_op` run status and checkpoint behavior.
- In the `bugyi-chops` README, update the status list and the "Untried repair" entry.
  Explain the fallback on older installations. Remove the outdated claim that athena
  runs SASE 0.19.x.
- `home/dot_config/sase/sase_athena.yml` in the linked `chezmoi` repo: the
  `release_watch` description says that the job reports `check_error` after a repair.
  Say that it reports `undecided`, which is not an error.

## Steps

1. Open `sase-core`, `chezmoi` and `gh:bbugyi200/bugyi-chops` with `/sase_repo`, and
   read the rules each one prints. Read `lint_and_test.md` and `docs_writing.md` in
   `sase`.
2. Change `sase-core` and its tests. Then build it into the `sase` checkout's
   environment (`just rust-install`), so that the Python tests run against it.
3. Change `sase` and cover these cases.
   - In `tests/test_axe_chop_script_context.py` and `tests/test_chop_sdk.py`, check that
     an old context defaults to false, either process with an old core disables the
     capability, and compatible scheduled and dry runs both enable it.
   - In `tests/test_axe_chop_result_protocol.py`, check the outcome and saved entry for
     `no_op`, the reason, no error, no launches and the original result. A nonzero exit
     must still fail. In `tests/test_axe_chop_checkpoint_policy.py`, exercise a
     scheduled `on_action_success` run with a prior cursor. Verify the pending cursor
     clears, the committed cursor stays put and a later ordinary `no_op` advances it.
   - In `tests/test_axe_standing_settle.py` and `tests/test_axe_standing_review.py`,
     verify no verdict or new launch while undecided. Expect no notice at seven hours
     and one across repeated checks at 48 hours. Separately, switch to `check_error` at
     seven hours and expect a notice. A later clean check gives `fixed`, and the same
     finding after a real attempt gives `missed`. Use due ticks for reviewed runs.
     Extend `StandingWorld.reports` in `tests/_standing_launch_helpers.py` with a
     reason.
   - In `tests/test_axe_standing_start.py`, check for the open glyph, reason and exit
     code 1. An approved start stays held without launching or closing the request as
     `already_true`. In `tests/test_bead/test_standing.py`, verify an idle task stays
     `open` and the last scheduled check shows the reason.
4. In `bugyi-chops/tests/test_release_watch.py`, adapt
   `test_a_repair_that_no_attempt_tried_is_not_judged`. Set the capability explicitly on
   the fake invocation for the supported case and check the summary, full reason,
   headline, absent findings and empty proposals. Test the fallback through
   `run_chop_main` so it proves the script actually writes `check_error`.
5. Update the texts above.
6. Verify as described below. The approved coder then records the Bob return for
   `sase-2av` **before** preparing or submitting a closing declaration. Use
   `sase bead return sase-2av -o done` with a summary (`-s`), the check for Bryan below
   (`-v`) and available evidence (`-e`) such as the coder's SASE agent ref. The new
   commit SHAs do not exist at this point. Leave vault files alone.
7. Declare all four repos together through `/sase_final` under
   `decisions:host-owned-completion`. Request closure only on the primary repo. The host
   updates `sase-core-revision.txt` from the new core commit. Release automation owns
   the published core dependency pin.

No feature flag is needed. Nothing changes for a job that doesn't report the new status.

## Verification

- Run `sase tool run check` in `sase-core` and in `sase` per `decisions:guarded-recipes`
  and `decisions:check-full-is-explicit`. In `bugyi-chops`, run `just install` and
  `just check` in its own environment. Its dependency range excludes SASE 0.20 and its
  lock selects 0.18.1, so that suite exercises the old SDK.
- Replay the digest case separately with the changed SASE interpreter and core. Point a
  temporary script at the changed `bugyi-chops` source and run it with that interpreter.
  Supply fake `gh_bin` and `sase_bin` executables and a temporary checkout for a stalled
  train with waiting commits and a done repair newer than the last attempt. Keep the
  scheduler state isolated and avoid live GitHub or bead access.
- Drive a due `Lumberjack._run_tick()` as in
  `tests/test_axe_chop_subprocess_diagnostics.py`. The tick writes digest errors, so
  calling `run_configured_chop_once` alone cannot prove silence. Expect `no_op`, the
  reason, a normal `run_every` timestamp, an empty error ring and no increase in the
  durable error count. On another due tick, make the fake GitHub read fail and verify
  `check_error` reaches both stores.

## After it lands

Bryan runs `sase update` for SASE and its core and ensures athena's editable
`bugyi-chops` checkout also has the new commit. Fast-forward it separately if needed. It
is installed in the tool environment but absent from `sase version -j`, whose inventory
`dev_route_from_inventory` uses to select editable checkouts. Reinstalling an editable
package alone does not advance its checkout. The chezmoi repo already configures
`chezmoi update -a --force` as its after-commit hook for the description.

Bryan can check the next untried repair in `sase standing`. The scheduled check should
show `no_op` and the reason. No new digest should report that wait. Genuine
`release_watch` failures should still appear.
