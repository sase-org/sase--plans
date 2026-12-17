---
tier: epic
title: Record bead returns and enforce them before completion
goal: Workers can record a return and fix a missing one before a done close or a staged
  completion is accepted.
parent_bead: sase-1yx.6.1.7
phases:
- id: core-update
  title: Enforce the return contract on status updates in sase-core
  depends_on: []
  description: 'core-update: guard every transition to a done close in the locked
    Rust update mutation, verify evidence syntax on new returns and test atomic refusal
    and exemptions.'
  size: medium
- id: return-command
  title: Record and display returns through the SASE CLI and Python API
  depends_on:
  - core-update
  description: 'return-command: advance the core pin, expose return and stamp on reads,
    add the attributed return mutation and CLI, and document and test the round trip.'
  size: medium
- id: task-close
  title: Stamp plugin and CLI tasks and teach workers how to fix a refused close
  depends_on:
  - return-command
  description: 'task-close: stamp the resolved close policy on every typed create,
    propagate direct close refusals with exit 2, and prove clean-tree, delegated and
    exempt closes on temporary stores.'
  size: medium
- id: preaccept
  title: Check the live bead before final submit and prepare
  depends_on:
  - task-close
  description: 'preaccept: share a trusted read of bead status and return facts, feed
    Rust at submission and before sealing, and prove refusal and retry on both paths.'
  size: medium
- id: recovery
  title: Carry the return check through commit and checkpoint recovery
  depends_on:
  - preaccept
  description: 'recovery: use the same facts for stitch actions and prove a checkpoint-resumed
    close refusal reaches Failed without consuming the step or disturbing failed-close
    recovery.'
  size: medium
proposed_by: bbugyi200.athena.sase-1yx.6.1.7
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-16 12:20:25
status: done
bead_id: sase-1yx.6.1.7.1
---

- **PROMPT:** [prompts/202612/bead_return_enforcement.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bead_return_enforcement.md)
- **PARENT:** [202612/bob_loop_epic3_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic3_enforcement.md)
- **BEAD:** [sase-1yx.6.1.7.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.6.1.7.1.md)

# Record bead returns and enforce them before completion

This implements `sase-return` in `plan:202612/bob_loop_epic3_enforcement.md`. A worker
can record a result on an open or in-progress bead, then close it directly or request a
close through a commit. The command is additive. A task type opts new beads into
enforcement with `close: {require_evidence: true}`. An old bead keeps the rule it had at
creation even if a plugin changes or disappears.

## What landed and what remains

- The assigned phase had no prior work notes. At SASE `ee07496874` the pin was
  `b2b07fc4` and there was no Python return path. Dependency `sase-1yx.6.1.3` landed in
  sase-core as `6b7272465d9d1eeae2c3fdec117ce8334ba10281`. Recheck ancestry and current
  code before editing. Reuse its `BeadReturnWire`, `ReturnRecorded`,
  `bead_record_return`, close stamp, delegated withholding, and `decide_close`. Keep
  schema version 1.
- In that revision `close_remove.rs` enforces the stamp, but
  `notes_update.rs::run_update` can write `closed` independently. The fast CLI also uses
  that mutation. `IssueWire::validate` validates a return when present and permits an
  absent record. Only the mutation knows whether this is a new close. The record
  validator currently checks ref length and whitespace but accepts arbitrary tokens.
- The bridge at sase-bob `23fc15d` calls `project.create` directly in
  `src/bob_sase/sase_api.py::draft_in_store`. Its plugin type disallows agent creation.
  CLI authorization alone cannot stamp this path.
- Submit reads the assigned bead's status from the primary repository. Prepare currently
  seals without this check. The host may submit a prepared declaration after the worker
  exits. A clean tree can have no commit payload at all.

The phases run in order so the consumer pins a landed core fix, workers can use the
remedy before any new type requires it, and the completion tests exercise real stamped
beads. Each phase must leave its own checkout passing.

## Contract and boundaries

Use this public grammar and accept the corresponding short flags.

```text
sase bead return ID --outcome {done,partial,declined} --summary TEXT --verify TEXT
                    (--evidence REF [--evidence REF ...] | --no-evidence REASON)
```

Summary and verification are nonblank and at most 160 and 240 characters respectively.
Supply 1–12 evidence refs of up to 200 characters each without whitespace, or a nonblank
reason of up to 160 characters. A reason satisfies the return requirement. The outcome
describes the work independently of the close resolution. Recording a return never
changes status. A close note alone cannot satisfy the requirement. Return text and
evidence have the same audience as the bead. Use synthetic data throughout.

- `decisions:rust-core-required` puts validation, persistence, and the close decision in
  Rust. Python handles discovery, routing, host facts, and display.
- Under `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`, the host checks the assigned bead
  before accepting a close and rechecks at execution. A prepared intent grants no
  exemption. Only roots declare under `decisions:helpers-return-roots-declare`.
- Keep the rollout inert per `decisions:global-install-is-human-only` and the parent
  epic. No installs, live vault access, binding Bob, sync, config or flag changes, new
  gates, +dev agents, or changes in sase-bob. The later bridge phase owns enabling its
  type, prompts, harvest and Review. Use fixture stores and isolated home directories.
  Avoid copying return text into diagnostics or commit subjects.
- Use `/sase_repo` before opening sase-core and read its `AGENTS.md`. Read
  `sase_beads.md` before bead work, `cli_rules.md` before CLI changes, `docs_writing.md`
  before docs, and `lint_and_test.md` for SASE changes via `/sase_memory_read`. Use
  `sase artifact read` for the parent design. No memory edits or new beads. Report
  discoveries with `PROPOSED FOLLOW-UP:` notes on the worker's own phase.
- Run focused tests and `sase tool run check` in each changed repo
  (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`). Use the monitor
  skill for long verification and finish through host completion
  (`decisions:gates-never-block`). Record a failure reproduced identically on clean base
  as a proposed follow-up with evidence and any existing task ID. Check
  `sase bead epic-symbols` for the assigned phase before closing it with verification
  evidence. Resolve or move owned entries to a still-open owner. Phase workers close
  only their own assigned phase.

## Phase `core-update`

Work in sase-core under `crates/sase_core/src/bead/`.

1. First add a failing test against `mutation/notes_update.rs`. In the locked planning
   pass, compare the current issue and the candidate after applying fields. Guard newly
   closed rows with an implicit or explicit done resolution, including a change of
   resolution that turns an exempt close into a done close. Reuse the condition and
   `close_requires_return_error` from the ordinary close path. Preserve same-state
   repeats, canceled and superseded resolutions, existing descendant checks, delegated
   withholding and old event replay. Validate the whole batch before staging events or
   writes.
2. In `cli/mutate_commands.rs`, translate this specific refusal into the existing
   `usage_error` outcome (exit 2, teaching command on stderr, no mutation summary) for
   fast updates and closes. Direct bindings must still expose the typed
   `close_requires_return` prefix. Keep other errors unchanged.
3. Enforce the parent design's evidence kinds on **new** records in
   `mutation/return_record.rs`. Reuse core's commit SHA and SASE reference syntax,
   including provider kinds, and accept HTTPS URLs with a host. Keep the existing bounds
   and exclusive choice in core. Verify syntax locally without fetching references or
   making old events unreadable. Test short and full SHAs, a SASE ref, a URL, junk, an
   empty URL host and a non-HTTPS URL.
4. Extend the dual-mode mutation tests and binding/CLI coverage. Exercise a single
   update, a mixed batch with the offending ID last, no persisted status or event
   changes on refusal, success after recording, exempt closes, repeats and an unstamped
   control. Preserve the existing return, cascade and policy suites. Use the repo's
   recipes, never bare Cargo. Leave the SASE pin for the consuming phase.

## Phase `return-command`

1. Confirm the preceding change is on sase-core master. Advance `sase-core-revision.txt`
   to a full SHA containing that change and `6b727246`, retaining any newer pin. Verify
   the previous pin, `6b727246` and the `core-update` commit are ancestors with
   `git merge-base --is-ancestor` in the linked checkout. Follow
   `docs/contribute/rust-backend.md` for the source pin. Leave the published package pin
   alone. Exercise the real binding in the workspace test environment.
2. In `src/sase/bead/model.py`, `core/bead_wire.py`, and `bead/cli_detail_json.py`,
   carry `Issue.close_requires_return` (default false) and optional typed
   `Issue.return_record` through project reads, mutation outcomes and detail JSON. The
   wire keys are `close_requires_return` and `return`. Preserve sparse encoding,
   including absent run and the missing evidence branch. Older fixtures must produce the
   same output. Render a RETURN section for full `read` and `show` using
   `cli_detail_render.py` and `cli_detail_sections.py`. Show outcome, summary, “Check
   it”, evidence or reason, actor, time and optional run. Reuse safe wrapping and
   escaping. Keep the content inert.
3. Add a guarded facade in `core/bead_mutation_facade.py` calling
   `bead_record_return(str(beads_dir), issue_id, request)` and a
   `BeadProject.record_return` method alongside lifecycle mutations. Pass `outcome`,
   `summary`, `verify`, a list for `evidence`, optional `no_evidence`, `recorded_by`,
   `run` and `now`. Derive actor and run from the same agent identity and stable host
   provenance used for closes in `close_provenance.py`. Use the human owner fallback
   outside a run. Let core stamp `recorded_at`. Preserve the mutation outcome, refresh
   and canonical ID.
4. Register between `resolve-conflicts` and `rm` in the bead parser, export through the
   bead CLI and dispatch in `main/_dispatch_initial.py`. Defer `return` to Python in
   `main/bead_fast_path.py`. Use sorted help with `-e/--evidence` (repeatable),
   `-n/--no-evidence`, `-o/--outcome`, `-s/--summary` and `-v/--verify`. Require the
   mutually exclusive evidence group. No caller-supplied provenance. Route full and
   short IDs with `resolve_bead_operation_context(..., for_write=True)`, use
   `bead_store_mutation` and add the operation to `mutation_commit.py`. Report success
   only after publication succeeds. Print actionable validation failures to stderr.
5. Test CLI parsing, temporary routed stores, both evidence branches, repeated refs, all
   outcomes, actor/run provenance, open replacement, failed writes, closed immutability,
   fresh project reads and text/JSON round trips. Check that the store has a return
   event and no status transition.
6. Add a short “Record your return” example in
   `docs/reference/work-units/bead-cli-records.md` with a link from the worker
   instructions in `bead-work.md`. Explain replacement and public visibility. Regenerate
   the CLI reference with `just fix` and inspect the diff.

## Phase `task-close`

1. Derive the stamp from the resolved registry record's validated
   `spec["close"]["require_evidence"]` when true. Share the lookup between
   `task_types/fields.py::resolve_created_task_type` and typed task creation in
   `bead/_project_mutations_crud.py`. Keep the CLI's existing authorization and field
   checks. A programmatic `project.create(..., task_type=...)` must receive the policy
   even when the type is not agent-creatable. Preserve the existing resolver API and
   behavior for legacy, untyped and absent-key cases. Forward true in the initial
   `bead_create` request through the facade. Avoid a second mutation or a public policy
   override. Closing reads only the stamp.
2. Map the core refusal code in `_call_issue_operation` to a specific `ValueError`
   subclass or equivalent shared classification. Handle that case before ordinary
   validation in `cli_crud_lifecycle.py` and `cli_crud_update.py`. Both commands exit 2
   and print the core remedy with the resolved ID. Do not match English prose or change
   other exit codes. Check the early Rust dispatcher as well as the argparse path with a
   note.
3. Build a reusable temporary store fixture with a real registry entry point modeled on
   `tests/test_bead/test_task_type_end_to_end.py`. Prove the CLI case and a
   bridge-shaped direct create with `agent_creatable: false`. Verify the stamp after
   reload with the plugin removed, old beads after opt-in, and unchanged defaults for an
   omitted or false key. Share this fixture with both completion phases.
4. Give each path a separate test. Use real mutations and inspect fresh reads.
   - Clean tree and worker identity, `bead close ID --note ...` refuses with no appended
     note or close. Record a return, close successfully, then retry.
   - `update --status closed` refuses through both dispatch paths, including an atomic
     batch. `apply-status` also cannot bypass the mutation.
   - Direct land close refuses. For the actual delegated relation seed a stamped phase
     via the real low-level create binding, as in the core delegated-parent test.
     Closing its last child plan leaves the phase open with the explanatory note. Verify
     ordinary cascade behavior as a control.
   - Exercise TaskTriage's `close_task_triage`, the gate Drop call shape
     (`project.close` with a reason and `canceled`), a superseded close and human force
     sweeps with a non-done resolution. Verify recorded resolutions, including swept
     descendants.
5. Document the opt-in key, immutable stamp and exemptions under Task Types in
   `docs/reference/work-units/beads.md` and link the close and update entries to the
   worker example. Record the `sase_beads.md` close-semantics gap as a
   `PROPOSED FOLLOW-UP: [memory]` note for the parent land agent.

## Phase `preaccept`

1. Extend the existing status reader in `workflows/commit/bead_hooks.py` with a shared
   facts helper. From **one** authoritative issue read at the assigned primary repo path
   obtain `bead_status`, `return_required` from the stamp and `return_present` from the
   stored record. The existing JSON lookup uses `issue` in `bead show --format json`.
   Exercise the source checkout against the isolated store in tests. Assert the live
   facts change after recording a return without republishing the submit context. A
   stale CLI that drops both fields would otherwise make a stamped task look like a
   legacy one. Keep the status-only API for other callers. Missing host paths, failed
   reads and malformed facts must still refuse close as unreadable. Sparse legacy rows
   remain valid.
2. Extract the bead-specific portion of
   `finalizers/declaration_manifest_commit.py::_validate_commit_decision` into a
   reusable validator. Supply facts on a local copy only for a close against the
   assigned primary obligation. Ignore authored status as today and reject injected
   return booleans. Preserve the payload digest, host context, linked repository checks,
   proposal restrictions and keep/carry behavior. Delegate to
   `validate_finalizer_bead_decision` and propagate its teaching text through
   `FinalizerDeclarationError`.
3. In `finalizers/_prepare_completion.py`, after context publication and before
   `seal_conditional_completion`, run the same bead validation for builtin commit
   decisions. Use the actual plan entry, normalized declaration and host repository
   records from the publication's host file as submit does. Cover nested and flat
   prepare wrappers. Keep unrelated provider validation and executor side effects out of
   preparation. Submit still checks fresh facts when the monitor completes.
4. Extend `tests/test_finalizer_declaration_bead_close_status.py` and
   `tests/test_final_prepare.py` using the real stamped task fixture and a dirty
   primary. Submit must record a rejected attempt with the command and no accepted
   submission. Prepare must refuse before seal or intent storage. Record a return and
   retry each successfully, including a reason-only return. Test spoofed facts,
   unreadable stores, keep with no read, wrong-repository close, legacy tasks and a
   clean no-payload turn. Update affected status-reader test doubles without weakening
   their assertions.

## Phase `recovery`

1. Pass the shared facts through `bead_hooks.py::_bead_action_decision` to
   `decide_bead_action` for explicit close in preflight and post-commit execution.
   Preserve strict failure on a rejected actual close even after a successful preflight.
   Keep the store mutation authoritative.
2. Extend `tests/test_commit_workflow_resume_tracking.py` with a checkpoint that saved
   `bead_action=close`, has a commit marker and still needs `close_bead`. Exercise
   `workflow_resume.py` and `_workflow_tracking.py` against the stamped task without a
   return. Assert the real core refusal, `RunResult.FAILED`, an open task and no
   completed close step. Then record a return and resume once without a duplicate commit
   or close.
3. Drive the matching resume through `finalizers/commit_checkpoint_recovery.py` with the
   refused result. Assert failed attempt and completion (`stitch_failed`), even with a
   durable commit marker. Ensure marker rescue cannot claim an open task. Test the
   mutation refusal after a stale positive preflight as well. Reuse the existing failure
   propagation wherever it already works. Run
   `tests/test_finalizers_failed_close_recovery*.py` to verify recovery still treats
   only actual run-owned closes as recoverable.

## Landing evidence

The child land agent verifies the phase results on current heads, confirms the SASE pin
contains the two Rust changes, and runs the SASE check on the combined tree. Verify a
temporary plugin task fails both direct and prepared close before a return and succeeds
after it. Include check results, commit IDs, pin ancestry, the public CLI spelling and
Python read shape in the handoff to the bridge phase. Roll proposed follow-ups up to
`sase-1yx.6.1.7` for the outer epic. Check its epic symbols again before settlement.
Settle the child epic through the normal delegated landing flow so only the assigned
phase `sase-1yx.6.1.7` is completed in the outer epic. Leave `sase-1yx.6.1` and every
higher ancestor to its own land agent.
