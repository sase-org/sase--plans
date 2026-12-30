---
tier: tale
title: Keep a sase update from stranding a finished plan
goal:
  A turn that spans a sase update still opens its plan or question gate. If the gate
  breaks anyway, SASE says why, and one command (or the healer) opens it without
  repeating the turn.
size: medium
decisions:
  signature_readopt:
    ask:
      Should SASE retry a held handoff once if a function argument error points to an
      update?
    default: true
    why:
      The existing update checks still apply. Only the handoff repeats, and failures
      stay visible.
    answer: true
proposed_by: bbugyi200.athena.sase-288--review
proposed_with: codex/gpt-6.3-astra
bead: sase-288
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 19:57:12
status: wip
---

- **BEAD:**
  [sase-288](https://github.com/sase-org/sase--beads/blob/main/pages/sase-288/README.md)

# Keep a sase update from stranding a finished plan

Bead: `sase-288` (Bob task). The failed agent is `dev-43--review`, in project `dev`.

## Is this something we can and should fix?

Yes. This is a SASE bug. Leave `dev-43` alone. Its plan was approved by hand from the
CLI, and epic `dev-43.1` is running.

## What happened

All times are EST on 2026-12-29.

| Time  | Event                                                                           |
| ----- | ------------------------------------------------------------------------------- |
| 16:04 | The runner starts on sase `98d53ceaa6`. It stays alive for both `dev-43` turns. |
| 17:08 | An update moves the live checkout to `de3d81d167`, which includes `130b6f727a`. |
| 18:46 | `dev-43--review` finishes and stages its epic plan.                             |
| 18:47 | Opening the approval gate fails and the turn is marked failed.                  |
| 18:49 | The plan is approved from the CLI instead.                                      |

`130b6f727a` added the `allow_core` argument to `validate_memory_read_path()`. The
runner already had the old function in memory. Opening the gate then imported
`sase.memory.selector_notes` for the first time, from the new source, and that module
passes `allow_core`:

```text
GateError: plan decisions failed to resolve: validate_memory_read_path() got an
unexpected keyword argument 'allow_core'
```

Three gaps let one bad import strand a finished plan:

1. **The gate code was not loaded early.** `preload_post_gate_modules()` exists to
   prevent this, but opening this plan's gate still imports 38 `sase` modules late,
   including `sase.plan_gate`. The guard test checks imports one level deep, so it
   missed them.
2. **The error was not recognized.** `runner_failure_facts.py` has no pattern for
   argument errors. The sase-core rule looks for the word "signature", absent here. The
   healer skips this row as `not_update_skew`.
3. **There was no way back.** The notice said to run
   `sase agent readopt dev-43--review`. Host recovery would refuse. This turn has no
   recorded successor, so recovery needs the live runner, which is dead.

`sase-1r4` reported gap 2 in November. Its Python half, `sase-1ra.7`, was closed as
done, but the change never reached master.

## Steps

### 1. Load the gate code before the turn starts

In `src/sase/axe/source_skew.py`, extend what `preload_post_gate_modules()` loads:

- the package `sase.memory`;
- `sase.plan_gate`, `sase.plan_gate_stamp`, `sase._plan_gate_command`,
  `sase._plan_gate_envelope`, `sase._plan_gate_metadata`, `sase.wait_spec` and
  `sase.llm_provider._plan_utils`;
- anything else the new test below reports.

Measured cost per runner: about 0.13 s and 6 MB, on top of about 1 s today.

### 2. Let a held plan or question open its gate without its runner

In `run_agent_exec_staged_recovery.py`, add one path for `explicit` and `repaired`
recovery of a held `plan` or `questions` stage. Put the adopter beside the others in
`run_agent_exec_staged_recovery_adopt.py`. Leave housekeeping and live adoption alone.

- **Before publishing.** Under the adoption lock, honor an existing success. Otherwise
  require a matching hold, settled finalizers, no live continuation and a proven dead
  runner even for manual recovery (`decisions:handoffs-end-through-host-completion`).
  Keep delivery for a recorded successor. Only a missing manifest permits this path.
  Recovery currently treats a read error like absence. Refuse it instead.
- **Stops.** Keep kill and discard checks. On this path refuse a covering cancel before
  `cli_readopt.py` can acknowledge it with `accept_canceled_bead()`. Recheck at
  publication and preserve the launch bead through follow-up
  (`decisions:canceled-bead-stops-agents`).
- **Origin.** Read the matching `.sase_handoff_approval.json` and saved response.
  Validate the contents before promoting or writing anything. Reuse
  `runner_for_origin()` from `agent/_escalation_publish_runner.py` and restore the
  frozen loop state before binding `execution`. Here `creator` names the review turn
  while `execution` names the original runner. Keep the member's identity and use the
  root timestamp for its claim.
- **Project and workspace.** Use the origin's project for memory decisions and the plan
  store. `impersonate_creator()` alone leaves the caller's working directory and root
  timestamp in effect. Use persisted creator facts for `publish_gate_turn()` with
  `creator_live=False`. For a new gate, transfer the exact claim or reclaim the same
  verified, clean, released workspace. A missing claim can look like success in
  `move_gate_turn_claim()`. Hold on uncertain ownership or reuse by another turn. Use
  `strict_workspace` for follow-ups carrying work on a numbered workspace.
- **One gate only.** Look up the saved session ID in the origin project first. Reuse a
  matching pending gate and restore any missing plan or question context. Verify member,
  bundle and claim without moving the claim twice. Stop on an answer, terminal gate,
  conflict or uncertainty. Never continue inline.
- **Approved plans.** Serialize the check and publication with CLI approval and launch.
  Stop for another open gate, `direct` or `handled` from `classify_plan_gate_history()`,
  a `decided_by` stamp on the archive, or a committed copy with the same month and name
  in the project's store. Treat read errors as unsafe. History returns `none` both for
  this approved epic and for unreadable stores.
- **Always ask.** Reuse `republish=True` in `handle_staged_plan_marker()` and
  `handle_staged_questions_marker()`. Keep the saved ID, timestamp and `asker_rank`
  (`decisions:escalation-floors`). Disable automatic answers and policy overrides on
  both paths. A saved context currently overrides `allow_auto=False` for plans and takes
  precedence over `republish` for questions.
- **Conversation.** Save a missing chat from the frozen prompt and response.
  `link_republished_gate()` only links an existing continuation node. This turn has
  none. Reuse normal gate handoff capture to supply it once and link it to the gate
  before a follow-up can start. Keep the starter's failed outcome.
- **Receipt.** Verify the gate belongs to this stage, transfer custody, then write the
  adopted receipt with `gate_id` and `member_artifacts_dir`. `_verified_destination()`
  already accepts that key. Teach `handoff_effect_started()` to recognize a matching
  published gate so an interrupted healer can finish the receipt without publishing
  again.
- **Notice.** Share saved evidence checks with `saved_state_supports_readopt()` and
  `repairable_handoff()`. Keep the healer's extra check that the hold names this
  failure. Point to an existing gate or report the recorded decision. Only for a safe,
  settled, undecided plan without a gate or a usable retry, suggest
  `sase plan approve <archive>` for a tale or `sase bead work <archive>` for an epic or
  legend (uses defaults). Keep salvage advice for a pipe without a successor.

### 3. Recognize argument errors caused by an update

**Both answers.** In `source_skew.py`, let `code_swap_explanation()` recognize these
`TypeError` messages at the bottom of the exception chain, even inside `GateError`. Only
when the checkout moved during the run, say an argument change is the likely cause.
Include that explanation in the failure notice. Today it goes only to stderr. Keep the
original error and traceback intact.

- `got an unexpected keyword argument`
- `missing N required positional/keyword-only argument(s)`
- `takes N positional argument(s) but M was/were given`, including the `from N to M`
  form

> [!decision] signature_readopt

The policy belongs in sase-core (`decisions:rust-core-required`).

- **sase.** Pass a keyword-only `code_moved` (default false) from
  `record_runner_error()` to `capture_failure_facts()`. Only flag these errors for a
  handoff after a proven move. Use that same `skew_suspect` result for pending recovery
  and the doorbell. The runner currently calls `facts_look_like_update_skew()` again.
  Keep `runner_failure_facts.py` stdlib only.
- **sase-core.** In `agent_auto_restart/catalog.rs`, distinguish these exact errors from
  the old "signature" match. Require an innermost structured `TypeError` and its
  `last_frame_file` under a managed root. The exception module is `builtins`. An outer
  frame or quoted text cannot qualify.
- **Never repeat a prompt.** In `classify.rs`, route only this new match through
  `classify_readopt()` for a pending, repairable handoff with no pending question.
  Require code drift (W1) or an update during the run (W2), plus a passing fresh import
  probe (W4). Keep the healer's one-attempt limit. Outside that path keep the match at
  `tier4_real_bug`. Never fall through to relaunch. Leave `NameError` and the old
  signature match alone.
- **Provider veto.** Ignore `provider` only inside a matched argument name such as
  `provider_response` on that path. Keep all other vetoes.
- **Failure notice.** W4 only checks imports. If the healer declines, times out or hits
  the bug again, surface the failure once unless already reported or canceled.

> [!decision] signature_readopt = no

Leave the prefilter and Rust classifier alone. Show the failure and step 2 remedy
immediately. Existing eligible import failures still get automatic recovery.

### 4. Docs

Read `docs_writing.md` first. Update `docs/reference/agent-auto-restart.md` (the family
table and "A handoff that broke") and the handoff recovery section of
`docs/reference/agents/agent-sessions.md`.

## Tests

- **Preload.** Test a real plan gate with a memory decision and a question gate in
  separate fresh interpreters. Assert each builds without new `sase` imports after
  preload. Confirm the plan case fails without step 1. Add the gate modules to
  `HANDOFF_SOURCES` in `tests/axe/_handoff_import_probe.py`.
- **Recovery.** Use isolated fixtures only. Replay the held review before CLI approval,
  with a dead runner, saved approval and response, no successor, chat or node. Repeat
  for questions. Race manual recovery with the healer, retry after publication before
  the receipt, and cover saved auto policies. Expect one manual gate, one receipt and no
  repeated prompt. Use an import error for healer coverage under either answer.
- **Refusals.** Test each approval signal and a concurrent CLI launch, an answered gate,
  live or unknown runner, unsettled finalizers, cancellation, conflicting claim, and
  missing or corrupt evidence. Check the notice recommends only a safe action.
- **Follow-up.** Recover from a different project. Approve a tale, request feedback and
  answer a question in separate cases. Verify the right project, workspace, session,
  chat, continuation parent and prior answers.
- **Recognition.** Test each message with and without a move. Replay the wrapped
  `allow_core` error through the runner and healer. With yes, test the witness table,
  missing or foreign last frame, provider vetoes, pending question, pre-provider and
  post-provider failures, and a repeated error after W4. With no, expect manual recovery
  only for this error. Check one visible notice on failure in both branches.

Never run recovery, approval or launch commands on the real `dev-43` turns or plan.

Read `lint_and_test.md` before verifying. Run `sase tool run check` in each changed
repository (`decisions:guarded-recipes`). If changing sase-core, rebuild the binding
from the linked checkout before Python tests and declare both repositories together. The
host commits sase-core first and moves `sase-core-revision.txt`.

## Not in this plan

- Giving each runner its own frozen copy of sase (`sase-1je`). That would end this whole
  class of failure, but it is an epic of its own.
- An update that lands while a runner waits for a slot (`sase-26p`).
- The wider check for late imports after the model turn (`sase-1jd`).

## Finish

After implementation and verification, record the return and close only `sase-288`.
Leave related beads and the Bob vault untouched.

```bash
sase bead return sase-288 -o done -s '<what was fixed>' -v '<how Bryan checks it>' -e '<evidence>'
sase bead close sase-288 --note '<what was verified>'
```
