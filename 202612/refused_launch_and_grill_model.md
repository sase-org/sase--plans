---
tier: tale
title: Fix the bugs behind "Held · launch unproven"
goal:
  'A Bob task that passes a reviewer model to #grill launches on the worker model it
  asks for, and a launch that SASE refuses shows its reason in Bob instead of "launch
  unproven".'
size: medium
decisions:
  refused_recipe:
    ask: When SASE refuses a task's sase block, should Bob end that run by itself?
    choices:
      drop:
        Bob ends the run and closes its bead; you fix the block and tag the task again
      hold:
        Bob keeps the run held with the reason; you drop it by hand, then fix and tag
        again
    default: drop
    why: The same block fails every time, so holding the run only adds a manual drop
    answer: drop
proposed_by: bbugyi200.athena.sase-27t--review
proposed_with: codex/gpt-6.3-astra
bead: sase-27t
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 00:30:55
status: wip
---

- **BEAD:**
  [sase-27t](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27t/README.md)

# Fix the bugs behind "Held · launch unproven"

Sponsoring bead: `sase-27t` (a Bob task). It asks for fixes for the SASE bugs found
while answering `dev-3y`. Those bugs are filed as `dev-3z` and `dev-40` in the `dev`
project.

## What went wrong

The task "Fix sase-27o!" had this block:

```text
%q:6 #for:sase-27o %m:gpt-6.3-astra #grill:agy/gemini-4-neon-xhigh #plan
```

1. **SASE took the `#grill` reviewer for the worker's own model (`dev-3z`).** It then
   saw two models for one worker and refused to launch.
2. **Nobody was told why (`dev-40`).** The launcher knew that it had started no agent,
   but recorded only exit code 1. Bob has to treat that as "an agent may be running", so
   it showed `Held · launch unproven` and waited for a person.

Both are real bugs. The first was reproduced on current master with the block compiler,
in memory and without launching anything (bead model `@xlarge`):

| Block                     | Today                                                 | Expected              |
| ------------------------- | ----------------------------------------------------- | --------------------- |
| `%m:X #grill:Y #plan`     | refused                                               | worker runs on X      |
| `#grill:Y,Z #plan`        | launches with no `%m` line; the log names Y as worker | worker runs `@xlarge` |
| `#grill #plan`            | `%m:@xlarge`                                          | unchanged             |
| `#m_opus #plan`           | worker runs opus                                      | unchanged             |
| `%m:sonnet #m_opus #plan` | refused (two real models)                             | still refused         |

The second was confirmed from the proc record of the failed launch (exit 1, message
"exited with code 1", the reason only in its log) and from the code paths below.

## Part 1: only a real `%model` sets the worker's model

**Root cause.** `dispatch_facts` in sase-core
(`crates/sase_core/src/editor/sase_block/analyze.rs`) says that a macro sets the model
when any supplied argument has `value_role == "model"`. That role only means "this value
is a model name", for completion and validation. `infer_model_arg_value` in sase
(`src/sase/bead/_work_sase_block_probe.py`) repeats the rule. `#grill` is the only macro
in the current catalogs with such an input, so today the rule is never right.

**New rule.** A macro sets the model when its body does: the body holds a `%model`/`%m`
directive, or calls a macro whose body does.

The rule lives only in sase-core, as `decisions:rust-core-required` asks. The Python
copy goes away.

In **sase-core**:

- Add an optional `macro_bodies` map (name to body, default empty) to
  `SaseBlockAnalyzeRequestWire` and `SaseBlockCatalogsWire`. An older sase that sends
  none must keep working. Forward the map in `catalogs()` and update struct literals,
  including those in `crates/sase_macro_lsp/src/server/{actions,documents}.rs`. Use an
  empty map when only completion metadata is available.
- Compute each call's `sets_model` by scanning the called body with the existing scanner
  and following calls in that body. At each level use the same top-level filter as
  `analyze_sase_block` so an argument or example in a literal zone cannot set the model.
  Guard against cycles. Drop the `value_role` check. Leave `value_role` itself alone,
  because completion and validation use it.
- Add an error diagnostic, `multiple_models_in_sase_block`, when a single worker would
  receive two model directives, including two model-setting macros. Keep the models of
  separate swarm members independent. Count a macro for this diagnostic only when no
  body on the path contains a Jinja statement (`{%`), since such a directive may be
  conditional. The compiler still decides those. With this, intake and
  `sase bob preview` report a real conflict before a bead exists.
- Update the doc comments that mention "a model-role argument".

In **sase**:

- `src/sase/macro/_sase_block_catalog.py` and `src/sase/macro/sase_block.py`: send the
  prompt-part bodies, for loaded and for supplied macros. An alias gets its target's
  body. The catalog holds about 120 bodies and 300 KB, so send them all.
- Delete `infer_model_arg_value` from `_work_sase_block_probe.py` and its uses in
  `work_sase_block.py`. For expanded calls the probe decides. It already rejects a
  second model. Honor alias-only overrides such as `%m(medium=sonnet)` even when
  `probe_directives.model` is empty. If a conditional body emits no model directive,
  fall through to the bead or size default. The aggregate `rendered_analysis.sets_model`
  alone must never suppress that default.
- Have `validate_and_probe_directives` also return the names it deferred. If a deferred
  call has `sets_model`, refuse a conflict with a direct, expanded or second deferred
  setter and name the macro. Otherwise leave the single deferred setter in place, add no
  `%m` line and report the model as `set by #<name>`.

**sase-bob** gets the new fact through sase's analyzer. Update the `_preview_model`
docstring in `src/bob_sase/commands.py`, which says that a model inside a macro's body
is not seen. Give the new diagnostic a readable refusal in both `sase_block.py`
(`_diagnostic_refusal`) and `intake.py`, such as
`the sase block sets the model twice · keep one`.

## Part 2: a refused launch says so, with its reason

**In sase, the launcher records the refusal.**

- In `launch_task_bead_work` (`src/sase/bead/cli_work_task.py`) mark only known
  pre-launch failures. Default to “may have started”. Keep the mark local to this
  attempt. Neither the timer wrapper nor an outer catch may turn an unmarked error into
  a refusal. Stop marking before either `launch_requested_run` or
  `launch_bead_work_agents` can run. Nothing after either call qualifies, even a partial
  launch followed by rollback or a wrong result count. A successful return such as
  `already_running` never records a refusal.
- Carry the kind and a safe reason through the exception at the point that knows the
  cause. `TaskLaunchBlocked` is separate from `TaskBeadWorkError`. Mark the direct
  dependency check as `blocked` and handle both catches in `cli_work_entry.py`, keeping
  exits 2 and 1 respectively. Distinguish a deterministic `recipe` error before the
  prompt-render catch wraps it as `TaskBeadWorkError`. Even `SaseBlockCompileError` can
  wrap a missing work macro or local trust failure. Use `environment` for those, failed
  checkpoints and other proven pre-launch failures of uncertain cause.
- In a small module such as `src/sase/bead/launch_refusal.py`, write
  `launch-refusal.json` beside `termination-intent.json` with the same atomic writer.
  Verify the exact active `SASE_PROC_ID` row with `is_task_launch_proc`, the project and
  full bead ID. Require the proc's own single-target command, with no dry run. A child
  can inherit the environment, so check that the command PID is this process (the
  supervisor records it as `pgid`). On uncertainty or write failure leave the CLI's
  output and exit unchanged.
- Record the project, bead and proc IDs, kind and a one-line reason up to 300
  characters. Use safe diagnostic messages such as “the block sets the model twice” or
  “could not publish the launch checkpoint”. Exception text can quote task content,
  commands, links and paths. Keep those details in the local log and out of the record,
  journal, Bob notes and alerts.
- Add `launch_refusal(project, bead_id, proc_id)` to `sase.bead.approved_launch`, beside
  `launch_proc_status`. Return the kind and reason only for the exact matching failed
  proc and a valid matching record. Missing, malformed, unreadable or contradictory
  evidence, including a successful proc, returns `None` (“unknown”). Add the sase-bob
  symvision pragma that its neighbors carry.

A file beside the proc is preferred to a new journal column. It also covers launches
from a gate, which have no journal row. And it needs no journal schema bump, which would
make any older process that is still running refuse the journal.

**Admission releases the reservation.** A blocker that appears after submission makes
`evaluate_admission` return `blocked` before it reaches `launch_unproven`. Source holds
and caps can also hide a refusal. Settle the failed attempt separately from deciding
whether new work may start.

- In `src/sase/scripts/_bead_task_triage_admission.py`, collect verified refusal facts
  for active grants only, before reading fresh bead and launch proofs. Send them in
  `build_evaluation_input` for the locked pass and the read-only dry run. Match project,
  request ID, bead ID and nonempty proc ID. Only `submitted` and `reserved` /
  `submitting` (lost acknowledgement) are eligible for this release. A reused proc can
  be `submitted` with its old `preparing` phase. Also pass the fact for an already
  released reservation if its grant still needs retirement.
- Keep policy in sase-core's `crates/sase_core/src/bead/approved_launch.rs`
  (`decisions:rust-core-required`). Add a default-empty list of these identities to
  `AdmissionEvaluationInputWire`, without changing the journal. Respect pause and
  missing-bead holds. For a matching outstanding attempt, launch proof always wins
  (`in_progress`, live agent or done marker). Otherwise return `retire` /
  `launch_refused` on the exact refusal before blocker, source and cap checks. If a
  crash left that same refusal `released` with its grant still active, finish retirement
  without another release. Preserve the existing predicates without this fact, including
  non-open bead retirement, launched reservations and preparing retries.
- Use `_apply_retire_decisions` to mark proof or release then retire. Log the safe
  reason and refresh before another admit. On a failed transition retry settlement from
  fresh facts, never submit again or refund the daily debit. Keep the existing
  pre-submit `TaskLaunchBlocked` path in `_apply_admit`. An exit code alone proves
  nothing.

**In sase-bob, harvest shows the reason** (`src/bob_sase/harvest.py`, and the
`Admission` protocol, `SaseAdmission` and `FakeAdmission` in `sase_api.py`). An older
sase without the new API means "no record".

- For grants, check `_reconcile_in_flight` after the proof recheck and also the
  `released` branch of `_reconcile_grant`, which currently just defers. Admission may
  have released and retired before the first harvest. Use the reservation's proc ID. A
  release alone, including a manual one, is never evidence of refusal.
- For gates, check a submitted `launching` row with `launch_proc_id` before normal
  worker mapping. `LaunchDesk.launch` sets that ID and `launch_acked_at` together. This
  acknowledges only the proc submission. `_resolve_unproven` handles the opposite case,
  a missing acknowledgement, usually with no proc ID. Preserve that fallback and never
  guess a proc from the bead name.
- Refresh the worker and bead as in `_read_again` and recheck the journal for grants. A
  launched reservation, previously proven grant, `in_progress` bead, live worker or
  completed worker takes precedence and clears a stale refusal hold. Otherwise require
  this generation's unused run (`preclaim.unused`). Defer on unavailable or conflicting
  facts. A `None` from `_rechecked_proof` alone cannot distinguish a failed read from an
  absent worker. Recheck held rows too. Never apply a past refusal after triage.
- Show `not started: <reason>` on the held or dropped note. Apply `inert_reason` to the
  whole line for Bob's 60-character limit. Deduplicate `<bead> did not start` by request
  ID through `_notify`. Include the full safe reason and the next action.
- Hold `environment` and `blocked` with that reason. Preserve `held_since` on repeats.
  In `launch_gate.py`, `_revoke_grant_hold` tries to revoke even a retired grant, which
  core refuses. Skip that revoke and leave the decision to harvest. For an owned retired
  grant with a released reservation, check proof again. At `held_revoke_hours` (default
  24), move a refusal meant to stay held to `S.REVOKED` for the existing triage
  follow-through. Keep the journal grant retired. Never hand an uncertain launch or a
  pending automatic drop to triage.

For either decision, a grant-backed refusal stays held until a fresh journal snapshot
confirms the matching `released` reservation and grant ownership (`journal_rows`,
`lookup_owned_grant`, including generation, source and bridge). Use the current grant
state even if the ledger still says `admitted`. Persist it with `persist_owned_grant`.
Never revoke a retired or revoked grant. Keep `_recover_revoked_grants` from staging a
fresh gate for a submission with a verified refusal. Defer on a missing or conflicting
row. A gate launch needs only its own proc evidence and the same worker and bead checks.

> [!decision] refused_recipe = drop For `recipe`, wait for admission to retire any
> still-active grant. Cancel only the unused run bead. Use the guarded
> `beads.close(..., withdrawal=request)` path, which checks ownership and absence of
> work under the mutation lock. An ordinary deferred close by ID could cancel a newly
> started run. As in `reactions._drop`, record `bead_settled="closed"` before the ledger
> transition so follow-through cannot close it again. Retry safely across a failed close
> or interrupted update. Use
> `ledger.transition(expect=request.state, to=S.DROPPED, ...)` from `claimed` or `held`
> for grants and `launching` or its hold for gates. Write the dropped note with the same
> reason and `dropping=True`. Canceling the run frees a `#for` target and leaves it open
> (`decisions:run-links-to-its-bead`, `decisions:canceled-bead-stops-agents`). After
> settlement the alert says `Fix the sase block, then add #agent again.`

> [!decision] refused_recipe = hold Treat `recipe` like the other kinds. In
> `reactions.py` a manual Drop normally leaves a submitted gate run open. Allow guarded
> closure for an exact verified refusal after the same fresh checks. For a grant, wait
> for release before advising Drop. Keep the existing protection for uncertain
> submissions. The alert says
> `Run bob agents drop -a <bead>, fix the sase block, then add #agent again.`

- For an unproven launch keep the hold and name the machine. Suggest
  `sase proc show <proc>` only with a known ID. Only for an outstanding reservation,
  explain that a human can run `sase bead approved-launch resolve <bead>` after
  confirming nothing started, or add `--launched` after confirming a launch. Leave
  uncertain cases held.

## Tests

- **sase-core:** a model-typed argument alone does not set the model; a body directive
  does, directly and through a nested macro; a macro cycle ends; a request without
  bodies works. Cover two directives, a directive plus a macro, two setters, a
  conditional body, literal examples, and independent swarm models.
- **sase, compiler:** every row of the table above, using a `#grill`-like macro with a
  repeatable model input, plus deferred, alias-only and conditional-false cases. The
  `pick_model` fixtures in `tests/test_macro_sase_block.py` and
  `tests/test_bead/work_sase_block_helpers.py` have no body, so give them
  `%m:{{ model }}`. Update the old conflict message assertion in
  `tests/test_bead/test_work_sase_block.py` to check the new diagnostic.
- **sase, refusal:** a compile error, a blocker, and a failed checkpoint are each
  recorded with the right kind. An error from `launch_bead_work_agents` or
  `launch_requested_run` records nothing, even with partial results or a count mismatch.
  Test both CLI exits, an inherited proc ID, a failed write, a malformed record and a
  setup error wrapped by the compiler. Check that private text stays local.
- **sase-core and sase, admission:** cover submitted and lost-ack refusals, including a
  new blocker or exhausted cap. Verify release then retirement across repeated passes,
  one debit, no resubmit and a read-only dry run. Preserve holds without matching
  evidence. Race a refusal with each launch proof and with a manual mark-launched.
- **sase-bob:** check preview and intake for the reviewer and a real conflict. Test all
  refusal kinds on grants and acknowledged gates, plus a gate without a proc ID. Run
  harvest both before and after release and retirement, starting from claimed and held,
  including a stale local grant. Verify the chosen decision, one alert, the 60-character
  limit, the triage timeout and no regrant. Cover an interrupted close, a changed
  generation, proof arriving on recheck, older sase and release without a refusal. Only
  an unused refused run can close. Its `#for` target stays open.

## Docs

- sase: `docs/reference/work-units/bead-approved-launch.md` (the predicate table, the
  "Interrupted launches" section, and the plugin API list).
- sase-bob: `docs/dispatch.md` (what harvest writes, approved launch, and which model
  runs).

## Verify and finish

1. Open `sase-core` and `sase-bob` with `sase repo open`, and read sase-core's
   `AGENTS.md`. Before editing, check that `dev-3z` and `dev-40` are still open and that
   nobody has started them.
2. Build sase against the edited sase-core (`just rust-install`). Following
   `decisions:guarded-recipes` and `decisions:check-full-is-explicit`, run
   `sase tool run check` in sase-core, sase and sase-bob. Set up sase-bob's environment
   against both edited checkouts (`SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH`).
3. Compile the two real blocks from the table again with `dry_run=True` and the real
   `#grill` macro. Launch no agents.
4. Leave `sase-core-revision.txt` alone. The host commits sase-core first and writes the
   new pin when one declaration covers both repos (`decisions:host-owned-completion`).
5. Close `dev-3z` and `dev-40` with a note that names `sase-27t` and what was verified.
   Then record the return on `sase-27t` with `sase bead return`, and close it.

The fix reaches Bob once the machine that dispatches (athena) runs the updated sase,
sase-core and sase-bob. Say so in the return.

## Not in this plan

- `sase-245` (planning or swarm macros nested in other macros) and `dev-2b` (undeclared
  swarms, `%if::` and `%proc` in a block). They touch the same analyzer but are separate
  bugs. `macro_bodies` gives both a starting point.
- Past runs. `sase-27p` is already closed, and `sase-27q` keeps the model it launched
  on.
- The `#grill` macro itself, which is correct as written.
