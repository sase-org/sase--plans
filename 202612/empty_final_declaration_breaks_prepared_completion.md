---
tier: tale
title: Make an empty final declaration mean no declaration
goal:
  A starter that stages a prepared verification monitor completes through host
  completion even when it submits an empty declaration, and agents are told to end the
  turn without declaring.
size: medium
decisions:
  empty_submit:
    ask:
      Should `sase final submit` treat an empty declaration in a turn that needs no
      declaration as a successful no-op?
    choices:
      noop:
        Exit 0, write no submission, clear any earlier one, and tell the agent to end
        the turn
      refuse: Exit non-zero with the same guidance and write nothing; agents may retry
    default: noop
    why: An empty declaration means the same as an omitted one, so it should succeed
    answer: noop
proposed_by: bbugyi200.athena.1lu
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-10 07:11:35
status: wip
---

# Make an empty final declaration mean "no declaration"

## Problem

`bob-cli-we.3` on apollo did its work correctly. It was still marked FAILED, its
workspace was held, and its verification monitor never started. The cause is a SASE host
bug in the prepared-monitor completion path.

The final turn (`bob-cli-we.3--1`, Grok 4.6) did what the protocol asks:

1. `sase final prepare <wrapper>` sealed a commit-and-close intent for the main repo.
2. `sase monitor start -p verify -f <intent-ref> -- just check` reported **Staged**.
3. The refreshed `sase final context -f json` showed `submission_required: false` and
   `prepared_coverage.eligible: true` covering `repo-cd3614b82d03` (the main checkout).
   But its `manifest_template` still offered a commit payload for that repo.
4. The agent submitted that template (as the wrapper). The core validator refused it:
   `submission payload for instance 'commit' was not required by context`.
5. The agent then submitted `{"payloads": []}`. The host accepted it:
   `Accepted final declaration; no payloads were required.`
6. After the turn, `builtin@commit` loaded that accepted declaration and failed with
   `commit declaration is stale; missing decision(s): repo-cd3614b82d03`. The finalizer
   controller did not settle, the staged monitor handoff was held, workspace #10 was
   held with stranded work, and the run ended FAILED.

If the agent had not submitted at all, everything would have worked. The commit
finalizer would have taken the existing missing-declaration branch, and
`_prepared_starter_satisfaction` would have succeeded. Settlement would have proven
prepared coverage, and the host would have adopted the monitor. **An accepted empty
submission is a state no consumer handles.** It differs from omission only in that
`final_submission.json` exists:

- `src/sase/finalizers/commit_execution.py` (`execute_commit_finalizer`, around lines
  139–190 and 253–264): it reaches the prepared-coverage satisfaction path only when
  `load_accepted_commit_declaration` raises `missing_final_submission`. An empty
  envelope loads fine. `dirty_repos_in_context_order` (`commit_declaration.py` around
  lines 164–186) then raises on the first repository obligation, which has no decision.
- `src/sase/finalizers/controller_context.py` (`ensure_current_declaration`): it
  synthesizes host carry only when no submission file exists. An empty submission in an
  inheriting carry-mode handoff therefore suppresses carry, and the commit finalizer
  fails the same way.
- `src/sase/axe/run_agent_exec_staged_settlement.py` (around lines 201–255): the
  prepared-coverage proof for "no accepted declaration" only runs when `has_submission`
  is false.

Three smaller defects led the agent into this state:

- `manifest_template` (`src/sase/finalizers/declaration_manifest_commit.py`) emits a
  commit payload whenever the requirement trigger is `dirty_repository`, even when
  submission is not required. Under a prepared intent the core forbids that payload. In
  sase-core, `crates/sase_core/src/finalizer/handoff.rs`
  `dirty_requirement_may_accept_optional_submission` returns false whenever
  `prepared_intent_ref` is set, and `submission.rs` around lines 172–213 rejects the
  payload. The template offered something that cannot be submitted.
- The context only gives carry-mode handoffs an explicit "what omission means" field
  (`omitted_submission_default: carry` in `declaration_context_evidence.py`). A prepared
  starter gets only `prepared_coverage.eligible`. Meanwhile the generic `rule` ("The
  host commits your turn's work by default…") and the `assigned_bead` block
  (`required_repository_decision_field: bead_action`) both suggest the agent should
  declare.
- The refusal `submission payload for instance 'commit' was not required by context` and
  the success line `Accepted final declaration; no payloads were required.` never tell
  the agent to end its turn without declaring.

Context checked during investigation:

- apollo `~/.sase/workflows/202612/gh_bobs-org__bob-cli_ace-run-261209_220827.txt`
- the Grok session `chat_history.jsonl` for `bob-cli_10`

## Governing decisions

- `decisions:handoffs-end-through-host-completion`: a turn stages its handoff, completes
  through host finalizers, and the host then adopts the handoff fail-closed. Here a
  harmless declaration made the finalizer fail and held a correct handoff.
- `decisions:host-owned-completion`: the host decides what an agent declaration means.
  An omitted payload must mean the same thing however the agent expresses it.
- `decisions:rust-core-required`: the Rust submission validator stays the authority on
  which payloads are legal and is **not** changed. Every fix here is Python glue:
  persistence, template rendering, context guidance, CLI messages, and commit-finalizer
  routing. Mirror the core's optional-payload rule only through the existing
  `carry_action_allowed_for_handoff` helper (`src/sase/finalizers/commit_carry.py`). It
  already encodes the same "no prepared intent and carry allowed" predicate on top of
  the Rust `check_repository_action` binding. Add no new Python reimplementation.

## Changes

### 1. An empty declaration is equivalent to omission (root cause)

In `submit_final_manifest` (`src/sase/finalizers/declaration.py`), after every existing
validation and staleness check passes, check whether `validation.accepted_instances` is
empty and `context_requires_submission(current)` is false. If so, treat the submit as a
**no-op declaration**:

- Under the declaration lock, write neither `final_submission.json` nor its host
  repository file. Remove any existing ones so that "latest submit wins": a stale
  earlier submission must not force declaration recovery, block carry synthesis, or
  reach the commit finalizer. `src/sase/macro/workflow_completion.py` already unlinks
  the submission file under similar conditions; follow its pattern.
- Still append an attempt record (`accepted=True`, a distinct code such as
  `omitted_not_required`) so the audit trail shows the agent submitted.
- Return a result that marks the submit as omitted, for example `{"omitted": True, ...}`
  with the current context. The CLI uses it for messaging.

Every reader then sees exactly the state that omission produces. That covers
`execute_commit_finalizer`, `ensure_current_declaration` and
`final_submission_is_current`, staged settlement,
`_has_accepted_current_final_submission` in staged-handoff admission, and the provider
teardown watchdog's `final_submission_signature`. Grep for `FINAL_SUBMISSION_FILENAME`
and `load_latest_finalizer_submission` and confirm that each consumer treats "absent"
correctly for clean, carry, and prepared turns. The watchdog's turn-end probe still
covers teardown, as it does for omitted declarations. Do not change host completion's
sealed-declaration install or host-synthesized carry: both submit non-empty payloads.

> [!decision] empty_submit = refuse
>
> Instead of a no-op, raise a `FinalizerDeclarationError` (code
> `declaration_not_required`) carrying the guidance from change 4, write nothing, and
> leave any existing submission untouched. Everything else in this plan is unchanged.

### 2. The commit finalizer treats a missing commit payload as omission (defense in depth)

The no-op in change 1 only applies when **no** payloads are accepted. Two cases remain:

- A prepared starter with an extra finalizer instance that requires its own payload. The
  core forbids the commit payload there, so the accepted envelope necessarily has no
  commit payload.
- Artifacts already written by older code. For example, a held staged handoff from this
  incident may be retried after upgrading.

In `execute_commit_finalizer`, after loading the accepted declaration, check two things:

- the envelope has no payload for `instance.instance_id`;
- the accepted context's requirement for that instance has `submission_required: false`.

When both hold, follow the **same** branch as a missing declaration: clean tree →
success, then `_prepared_starter_satisfaction`, then otherwise the
`missing_commit_declaration` failure. Extract the body of the current `except` branch
(around lines 146–190) into one helper used by both paths so they cannot drift.

When nothing can satisfy an omitted payload (for example carry mode with another
instance's payload present), the failure must say so. It should read something like
"commit payload omitted and no prepared coverage or carry applies", not the misleading
`commit declaration is stale; missing decision(s): <repo-id>`. Merging host carry into a
partially populated carry-mode submission is out of scope. If you confirm that real
configurations reach that case, record it as a follow-up task bead with
`/sase_new_task`.

### 3. The template and context say "do not declare" under prepared coverage

- `manifest_template` (`declaration_manifest_commit.py`): for a `dirty_repository`
  requirement with `submission_required: false`, emit the optional commit payload only
  when `carry_action_allowed_for_handoff(context.handoff)` is true. Under a prepared
  intent the template's `payloads` becomes `[]`. Required and carry-mode templates are
  unchanged.
  - Confirm that `sase final prepare` builds its wrapper from a required-submission
    context before staging.
  - Confirm that host-completion install (`_host_completion_is_installing`) makes
    submission required again, so neither ever reads the omitted-mode template.
- `build_commit_declaration_context` (`declaration_context_evidence.py`): when prepared
  coverage is eligible and the commit requirement is omitted, add fields parallel to the
  carry ones:
  - `omitted_submission_default: "prepared_completion"`
  - `covered_repo_ids`
  - an `omitted_submission_rule` saying: do not run `sase final submit`; the staged
    verification monitor commits these repositories with the sealed intent's messages
    and `bead_action` when it passes; a failure launches a recovery successor that
    inherits the work; end the turn now.
- `declaration_format.py`: render these fields in `sase final context` pretty output,
  next to the existing `Prepared coverage:` line.

### 4. Actionable messages

- Add one helper that turns a no-submission-required context into a single guidance
  sentence keyed on the handoff:
  - prepared intent → the monitor commits after verification;
  - carry-allowed handoff → omission carries dirty repositories into the successor;
  - no repository obligations → there is nothing to declare. Reuse it in changes 3
    and 4.
- `_handle_submit` (`src/sase/main/final_handler.py`): for an omitted result, print
  `No declaration recorded: <guidance>. End the turn now.` instead of
  `Accepted final declaration; no payloads were required.`
- `submit_final_manifest`: when core validation fails, the context requires no
  submission, and the envelope carried payloads, append the same guidance to the error.
  That is the path that produced
  `submission payload for instance 'commit' was not required by context`. Decide this
  from context and envelope structure, never by matching the Rust error text.

### 5. Agent-facing docs

- `src/sase/macros/skills/sase_final.md` ("Prepared Monitor Completion" and "Rules"):
  add that after a **Staged** prepared start, `sase final context` reports
  `submission_required: false` with
  `commit_declaration.omitted_submission_default: prepared_completion`. In that case,
  end the turn without submitting; the sealed intent already carries the commit message
  and `bead_action`. This is a generated skill source: read memory `generated_skills.md`
  with `/sase_memory_read` before editing it, and follow its regeneration steps.
- `docs/reference/automation/monitors.md` ("Prepared host completion") and, if needed,
  the Commit Finalizer section it links to: add one sentence saying the starter turn
  submits no declaration after staging. Read memory `docs_writing.md` before editing
  docs.

## Tests

Build on the existing fixtures in `tests/_finalizers_prepared_bridge_helpers.py`
(`seal_prepared`, `stage_monitor`, `reservation`) and
`tests/finalizer_declaration_channel_test_helpers.py`. Mirror
`tests/test_finalizers_prepared_bridge_lifecycle.py::test_host_completion_installs_sealed_declaration_after_starter_satisfaction`
and `tests/test_finalizer_declaration_channel_staged_handoff.py`.

- **Incident regression.** Use a prepared starter with a staged reservation and dirty
  main repo, and submit `payloads: []`. Expect:
  - no `final_submission.json`, and an attempt record with the omitted code;
  - the commit finalizer succeeds through prepared-starter satisfaction;
  - `finalizer_settlement_refusal` returns `None`, so the handoff would be adopted.
- **Stale prior submission is cleared.** A commit declaration is accepted against a
  pre-staging context, then the prepared monitor is staged, then an empty submit
  arrives. Expect the old submission to be removed and the same success as above.
- **Carry mode.** In an inheriting `questions` handoff, an empty submit writes nothing,
  and `ensure_current_declaration` then synthesizes host carry, as in
  `test_missing_declaration_synthesizes_host_carry_for_inheriting_handoff`.
- **Legacy artifact defense.** Write an accepted empty submission directly, bypassing
  the new no-op. Expect the commit finalizer to still route to prepared-starter
  satisfaction. Without coverage, expect the new `missing_commit_declaration` message,
  not `stale … missing decision(s)`.
- **Clean turn.** An empty submit with no obligations still succeeds.
- **Template and context.** A prepared-eligible context has
  `manifest_template.payloads == []` and the `prepared_completion` omitted-submission
  fields, and pretty output renders them. The carry-mode template assertions in
  `test_inheriting_handoff_publishes_descriptor_and_optional_commit_template` keep
  passing unchanged.
- **CLI.** `_handle_submit` prints the no-op guidance for an omitted result. Submitting
  a commit payload under prepared coverage fails with the guidance sentence appended.
- With `empty_submit = refuse`, replace the no-op assertions with a
  `declaration_not_required` refusal that leaves files untouched. The legacy-artifact
  defense tests stay the same.

Run `just check` before finishing, per memory `lint_and_test.md`.

## Out of scope

- The bob-cli work itself. The relaunched `bob-cli-we.3` (Opus, workspace #10) already
  has the scoped-menu changes back in its tree.
- The first red `just check` in `bob-cli-we.3--mon`. That was a stale base: the failing
  tests were fixed on `origin/master` by concurrent commits, and the turn that
  fast-forwarded saw them pass. It is not a SASE defect.
- Changing the sase-core submission validator or bumping `sase-core-revision.txt`.
