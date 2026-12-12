---
tier: tale
size: medium
title:
  Finish the escalation-floors landing - republished gates, strand launches, and chop
  verdicts
goal:
  A withheld question or plan that returns to the human continues correctly once it is
  answered. Strand escalations start in the stranded bead's own project. The escalation
  chop never fails a live successor and never resolves a strand early. Epics sase-1x4.11
  and sase-1x4 are then closed.
proposed_by: bbugyi200.athena.sase-1x4.11.land
proposed_with: claude/opus
bead: sase-1x4.11
status: done
---

- **PARENT:**
  [202612/escalation_floors_landing_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors_landing_fixes.md)
- **BEAD:**
  [sase-1x4.11](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1x4/sase-1x4.11.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1x4.11.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1x4.11.land.md)
- **COMMITS:**
  - [441c79a](https://github.com/sase-org/sase--plans/commit/441c79a3a707d537db4363bac45305a17e7d0631)
    — docs(plans): mark the escalation-floors epics done

# Plan: Finish the escalation-floors landing

The land agent for epic `sase-1x4.11` (plan
`plan:202612/escalation_floors_landing_fixes.md`) reviewed all five closed phases. The
epic's 255 focused tests pass, but they mostly mock the points where modules meet. The
review found the defects below, all inside that plan's scope. Fix them, then close
`sase-1x4.11` and its parent epic `sase-1x4`.

Read both epic plans first, with `sase artifact read <ref> "<why>"`:

- `plan:202612/escalation_floors_landing_fixes.md`
- `plan:202612/escalation_floors.md`

Governing decisions: `decisions:escalation-floors`,
`decisions:handoffs-end-through-host-completion`, `decisions:gates-never-block`,
`decisions:rust-core-required`, and `decisions:check-full-is-explicit`. No sase-core
change is expected. Do not edit any memory note; the missing metadata on
`decisions:escalation-floors` is filed as `sase-1x6`.

## Terms

- **incident**: one escalation ledger entry (`src/sase/agent/escalation_ledger.py`).
- **origin**: the predecessor agent whose question or plan was withheld.
- **republish**: turn that withheld boundary back into a human gate after the escalation
  failed, stopped, or was never adopted.
- **offline republish**: a republish with no live runner. The chop and the TUI's Ask now
  both work this way. The adoption fallback is the only republish with a live runner.
- **chain head**: the newest agent-session member that carries the incident's
  `escalation_lineage`.

## 1. Strand successors launch in the wrong project (blocking)

`_build_strand_escalation_prompt` (`src/sase/agent/strand_escalation_launch.py`) calls
`stranded_continue_prompt` without a `vcs_tag`. A launch prompt with no project tag is
normalized to `#git:home`, whatever the proc's cwd is. Every strand successor, from the
chop or from the modal, therefore starts in the home project instead of the bead's
project.

- Pass the incident's project to the prompt builder, and pass
  `project_tag_for(<project key>)` (`src/sase/project_tags/tags.py`) as `vcs_tag`, with
  the trailing space that `stranded_continue_prompt` expects.
- `_vcs_launch_prefix` in `src/sase/bead/work_prompt.py` shows the fallback for a name
  outside the tag grammar. If no tag or `#<workflow>:` ref resolves, raise, so the
  incident fails and the stranded alert returns. Never launch into home.
- Test with a real project catalog: run the built prompt through
  `normalize_default_vcs_workflow` and assert that it gains no `#git:home` and resolves
  to the bead's project. Assert that an unknown project raises.

## 2. Chop verdicts (`src/sase/scripts/sase_chop_escalation_chop.py`)

1. **A successor waiting on its own gate is failed as "successor lost".**
   `_successor_is_lost` only checks a process. A pending gate member has no process, so
   two minutes after an `--esc` successor opens a gate, the chop fails the incident and
   republishes the withheld question beside the live gate. (Reproduced.)
   - Decide liveness from the member facts that the stranded-work reducer uses:
     `member_facts` in `src/sase/bead/_stranded_facts_members.py`, with the record
     loaded by `scan_agent_artifact_dirs`.
   - A chain head is live when any of these hold: its process is live; it is waiting,
     queued, or asking; recovery is in flight; or it is a gate or monitor whose turn
     state is running, pending, or settling.
   - If the facts cannot be read, defer. Do not fail the incident.
2. **A settled gate or monitor head is not always the end of the chain.** While its
   follow-up is pending, defer until the settlement grace has passed since it ended.
   After the grace, or when the follow-up outcome is a failure, fail the incident and
   republish. With no follow-up expected, resolve as today.
3. **Strand outcomes resolve too early.** `_reconcile_strand_outcome` treats every state
   except `stranded` and `unknown` as finished. The reducer reports `settling` for the
   first moments after a successor ends, and the chop runs every 60 seconds. So an
   unfinished successor is recorded `resolved`, and `forwarded(stranded)` is almost
   never recorded.
   - Resolve only when the leaf has no verdict, meaning it is closed or no longer a
     candidate.
   - Defer on `settling`, `owned`, `delegated`, and `blocked`.
   - Keep the `stranded` and `unknown` behaviour as it is.
4. `_staged_still_carries` reads `staged["escalation"]`, but the block is stored at
   `staged["payload"]["escalation"]`. Read it there.

Tests: drive `_reconcile_one` against the real ledger, with real artifact dirs for the
members. Cover a pending gate head, a monitor head, a settled gate with a pending and
with a failed follow-up, and a dead head that is still lost. Cover every strand verdict
state, including `settling` on one pass and then `stranded` on the next, which must end
`forwarded(stranded)`.

## 3. Offline republish damages the origin and loses context

With no live runner, `runner_for_origin`
(`src/sase/agent/_escalation_publish_runner.py`) builds a runner context with empty
prompts. The staged-marker handlers then treat it as a real adoption. Reproduced
results:

- The gate's base prompt is empty, so `question_next_action`
  (`src/sase/question_gate_turn/followup.py`) returns the declared text, and the
  follow-up's "next action" section omits the human's answer.
- The origin's `chat_path` is replaced by a chat with a blank prompt and response. Its
  continuation capture is overwritten too, so the follow-up forks an empty conversation.
- For a plan, the origin `lane--0` is relabelled `--plan`, and the gate records the
  nonexistent planner `lane--0--plan`.
- The plan gate has no `vcs_tag`, so an approved coder loses its project ref.

Fix it in two parts.

1. **Recover real facts in `runner_for_origin`:**
   - `agent_name` is the session base (`agent_session_value`), as in a live runner.
     `impersonate_creator` still needs the member's own name.
   - `current_role_suffix` comes from the origin's recorded `role_suffix`.
   - The current, original, and question-base prompts come from the first file that
     exists: `STAGED_SUCCESSOR_ORIGIN_PROMPT_FILENAME`, then `resolve_raw_prompt_path`,
     then `SUBMITTED_PROMPT_FILENAME`.
   - `vcs_tag` comes from the origin's `vcs_ref` metadata, or else from the VCS tag in
     the recovered prompt.
2. **Leave a finished origin alone.** Add a keyword such as `republish` to
   `handle_staged_questions_marker` and `handle_staged_plan_marker`, set only for an
   offline republish. With it, create the gate and record the gate relationship fields,
   but do not save a chat, rewrite the role suffix, mark lifecycle phases, finalize
   handoff artifacts, or capture a continuation. The live fallback path is unchanged.

Also make `question_next_action` return the merged Q&A on its own when rounds exist but
the base prompt is empty. An answer must never be dropped.

Tests: publish through `chop._publish_boundary` from an origin that was promoted to
`--0` and has a real chat. Assert that the origin's `chat_path`, `role_suffix`, and
continuation refs are unchanged. Answer the question gate and assert that the rebuilt
next action holds the base prompt and the answer. For a plan gate, assert the recorded
source agent name, role suffix, and `vcs_tag`.

## 4. Exactly-once holes in the publisher

1. **A crash after gate creation.** If the process dies after the gate exists but before
   the ledger records it, every later pass raises `GateError: request_id_conflict`, and
   the chop reports `check_error` forever. (Reproduced for questions and plans.)
   - In `publish_withheld_boundary`, when a claim exists, look the gate up with
     `find_gate_turn_by_gate_id` before creating it.
   - If that gate has been published (it has a bundle), record its artifacts dir, mark
     the boundary published, and return `created=False`.
   - If the member exists without a bundle, keep the existing replay path.
2. **A replayed fallback re-runs the origin's prompt.** `_result_from_claim` returns
   outcome `None`, which the runner loop reads as "continue with the next prompt".
   Return `gated` for a question or plan boundary that is already published.
3. **The empty voluntary fallback also re-runs the prompt.**
   `adopt_escalation_empty_fallback` publishes a notification and returns outcome
   `None`. Return `failed`, matching an ordinary pipe whose launch failed.
4. **Recovery can still launch the successor after the fallback.** The receipt check in
   `adopted_stage_needs_delivery` covers only a written receipt. If the runner dies
   after the fallback gate is published but before the receipt,
   `complete_pending_delivery`
   (`src/sase/axe/run_agent_exec_staged_recovery_deliver.py`) launches the prepared
   successor beside the human gate.
   - Before delivering an escalation pipe, check for a fallback marker for this stage or
     a `failed` or `cancelled` incident.
   - If there is one, write the adopted receipt with `escalation_fallback: True` under
     the adoption lock and do not deliver. The chop publishes the boundary if it is
     still unpublished.
5. In `_adopt_pipe`, treat a `cancelled` incident like a `failed` one, so a stopped
   escalation never launches. Keep the `escalation stopped` headline for it.

Tests: for each gate kind, create the gate, remove the publication record from the real
ledger, and replay. Assert one gate, no exception, and the `gated` outcome. Run the
empty voluntary fallback through the dispatcher and assert a terminal outcome. Run
detached recovery with a fallback marker and a prepared successor, and assert that
nothing is launched.

## 5. Errors after the successor launched

`_launched_successor_after_error` (`src/sase/axe/run_agent_exec_staged_adopters.py`)
always returns outcome `None`.

- **Detached owner** (`submitted`, `started`, or `terminal`): the origin loop would
  re-run its own prompt. Return `completed`, as `already_adopted_dispatch` does.
- **In-process successor:** the error may come before the loop has the successor's
  prompt, so the successor directory would run the origin's prompt. Record the launch,
  move a `prepared` record to `created`, and call `restore_staged_pipe_successor` with
  the persisted record before returning `None`. If the restore fails, re-raise; never
  publish a gate after a launch.

Tests: an error raised after `create_followup_artifacts` but before the prompt is stored
continues with the successor's prompt. A detached owner ends the origin loop.

## 6. Small corrections

- `src/sase/agent/escalation_stage.py`: pass `asker_rank` to the fail-open result in
  both `EpisodeAlreadyReserved` handlers. Without it the gate records a recomputed
  digest, and an epic plan is labelled `tale_plan`.
- `stop_escalation` (`src/sase/ace/tui/actions/agents/_escalation_actions.py`): do not
  report "Aborted the reserved escalation" when `_abort_reserved` returned `False`.
- `docs/reference/agents/escalation-outcomes.md`, "How outcomes land": rewrite the
  reconciliation and strand paragraphs to match the code. Follow the `docs_writing.md`
  memory note.
  - Reserved but never adopted: cancelled if the user stopped it, otherwise failed, and
    republished.
  - Lost: a launched successor with no live process, gate, or monitor.
  - Strand: `resolved` once the bead is closed, and `forwarded(stranded)` if it strands
    again.

## Verification

Run `just install-venv` first if the virtualenv is missing or stale; it can take about
20 minutes. Run the escalation, staged-recovery, and successor test files directly while
working. Then run `just fix` and `sase tool run check`. Do not run `just check-full`.

Known flakes tracked elsewhere: `sase-1v2`, `sase-1vx`, and `sase-r2`.

## Closeout

Do this in the same turn as the code. Do not wait for this work's commit, push, or CI.
Never use `--force`.

1. Run `sase bead epic-symbols sase-1x4.11`. It had no entries at planning time. Resolve
   any that appear, or re-key one only to an open bead that still needs it.
2. Run `sase bead close sase-1x4.11 --note "<what you verified>"`, and include the
   follow-up triage already recorded on that bead. Then run `just symvision`.
3. Set `status: done` in the frontmatter of the epic's plan file,
   `202612/escalation_floors_landing_fixes.md`, at the PLAN path shown by
   `sase bead read sase-1x4.11`.
4. Parent `sase-1x4` is an epic plan bead. Before closing it:
   - read its notes, especially landing notes 1 and 2, and confirm that each defect
     listed in note 2, (a) through (e), is fixed in the code;
   - confirm that every child is closed;
   - recheck its plan, `plan:202612/escalation_floors.md`, against the code;
   - review commits that landed after `be551d1898` for anything that conflicts.
5. If the parent is complete, run `sase bead epic-symbols sase-1x4` and resolve any
   entries. Then run `sase bead close sase-1x4 --note "<what you rechecked>"` and
   `just symvision`, and set `status: done` in `202612/escalation_floors.md`. It has no
   parent bead, so stop there.
6. If the parent is incomplete or unclear, leave it open, add a note on `sase-1x4`
   describing the blocker, and say so in the final response.
