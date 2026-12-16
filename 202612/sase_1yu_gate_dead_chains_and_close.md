---
tier: tale
size: medium
title: Finish the expected-commit policy, then close epic sase-1yu
goal:
  A commit-expected chain that dies at a gate settles as a visible, typed outcome. A
  clean agent that stages a monitor with no follow-up sees the advisory before it ends.
  Epic sase-1yu is then closed.
proposed_by: bbugyi200.athena.sase-1yu.land
proposed_with: claude/opus
bead: sase-1yu
status: done
---

- **PARENT:**
  [202612/expected_commit_policy.md](https://github.com/sase-org/sase--plans/blob/main/202612/expected_commit_policy.md)
- **BEAD:**
  [sase-1yu](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yu/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1yu.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yu.land.md)
- **COMMITS:**
  - [38fca46](https://github.com/sase-org/sase/commit/38fca4606faddd3507f6690690c8854e2bf5e1ef)
    — feat(commit-expectation): settle chains that end at a gate and warn on dead-end
    monitors

# Finish the expected-commit policy, then close epic sase-1yu

This tale finishes the landing of epic **sase-1yu** ("Expected-commit policy — coders
must stitch or explain"). It covers the two gaps the land agent found, then closes the
epic. Nothing resumes the landing after this tale, so its last step is the epic
closeout. Do that closeout in the same turn as the final code. Do not wait for this
work's own commit, push, or CI.

Read first:

- the epic and its phases: `sase bead read sase-1yu -r "<why>"`, and the same for
  `sase-1yu.1` through `sase-1yu.9`
- the epic plan `plan:202612/expected_commit_policy.md` (the PLAN path that
  `sase bead read sase-1yu` prints). Its requirement **A4** and its "Acceptance anchors"
  are the contract.
- `sase/memory/lint_and_test.md` and `sase/memory/docs_writing.md`, through
  `sase memory read`

Governing decisions:

- `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`: agents never commit, and a staged
  handoff ends the turn through host completion.
- `decisions:gates-never-block`: a gate ends the creator's turn, and continuation is the
  gate's follow-up.
- `decisions:check-full-is-explicit`: verify with `just check` only.
- `decisions:rust-core-required`: the verdict stays in the existing sase-core
  projection. This tale only adds host-side terminal classification, the same Python
  glue monitors already use. It needs no sase-core change and no pin bump.

## What the landing verified (context, not work)

All nine phases are closed and their notes are addressed. The beta flag
`expected_commit_policy` was retired: its flag bead `sase-1yv` is closed and no Off
branches remain. `sase bead epic-symbols sase-1yu` is empty. sase's
`sase-core-revision.txt` pins `97430698`, sase-core's last epic commit. No phase left a
`NO COMMIT` note. The commits that landed beside the epic need no change, with one
exception: gate-turn commit `5d35c39032` added a declared `branches.failed` settlement.
Because it settles through `settle_gate_turn`, the hook in step 1 covers it.

## Step 1 — settle commit expectation when a chain ends at a gate

**Gap.** Requirement A4 says a dead chain settles `unexplained` with its terminal cause.
The cases are a stopped monitor, a crash, a **rejected gate**, or no successor. Phase
`sase-1yu.3` wired settlement only into the agent finalize path and the monitor paths
(see its note #2). Suppose a stamped agent stages a gate (or a `/sase_questions`,
`/sase_sudo`, or launch-approval gate turn), and the gate then settles with no
follow-up. Examples: an answered branch whose `prompt` is `null`, or an undeclared
`timeout`, `stopped`, `failed`, or `lost` branch. Today the chain stays at the creator's
`pending` record forever, so it shows no chip, no receipt line, no notification, and no
bead note. The epic exists to remove exactly that silent outcome.

**Single chokepoint.** Every gate-turn terminal transition goes through
`settle_gate_turn` in `src/sase/gate_turn/settlement.py`. Its callers include:

- answer CLI and resume
- mobile actions
- cancel and stop
- reclaim for timeouts, lost gates, and deadline grace
- the new `gate_turn/failed_branch.py`
- sudo, launch approvals, plan approvals, and question gate turns

Gate members are created through `turns/member.py` → `create_followup_artifacts` →
`apply_followup_commit_expectation`, so a stamped creator's gate member carries the same
`commit_expectation` stamp (`inherited_from` set). Confirm this with a test.

**Work.**

1. In `src/sase/finalizers/commit_expectation_settlement.py`, add
   `settle_gate_turn_commit_expectation(artifacts_dir: str)` beside
   `settle_monitor_turn_commit_expectation`. Its contract matches: it never raises, and
   on an exception it records the error and returns `None`. Add a `_gate_terminal(meta)`
   classifier that mirrors `_monitor_terminal`:
   - `gate_followup_outcome` is `launched` or `launched-degraded` → `handoff_pending`,
     because the follow-up inherits the assignment.
   - `gate_followup_outcome == "suppressed"` (a hijack latch held the follow-up) → dead
     chain, cause `--<suffix> hijacked`, as monitors do.
   - Anything else → dead chain. The cause is `--<suffix> <gate_state>`. For answered
     gates, add the resolved branch key when meta records it (for example the selected
     option ids). Then append ` (no follow-up)` when no follow-up policy applied, or
     ` (follow-up not launched)` when a launch was attempted and failed. Check
     `gate_turn/handoff.py` and `turns/settlement.py` for the exact outcome and error
     fields.
   - `<suffix>` is the member's `role_suffix` from meta, defaulting to `gate`.
2. Add a thin wrapper `settle_gate_commit_expectation(artifacts_dir)` in
   `src/sase/gate_turn/`, modeled on
   `src/sase/monitor/settlement.py::settle_monitor_commit_expectation`. Import lazily,
   and on an exception log a warning and swallow it. Call it at the end of
   `settle_gate_turn`, **after the follow-up lock is released**, and only when this call
   settled the member:
   - skip it when `creator_live=True`, because the live creator continues in-process and
     settles through its own finalize;
   - skip it when `revalidate()` returned `False`;
   - skip it when the returned record is not terminal.

   A re-entry through the already-terminal path is harmless: a non-pending record is
   never re-settled (`_settle_commit_expectation`). Unstamped members, such as planners'
   plan-approval gates, return before any I/O.

3. Tests go in `tests/test_commit_expectation_settlement.py`, or a new
   `tests/test_commit_expectation_gate_settlement.py`. Build them on the existing
   fixtures:
   - a stamped creator's gate member inherits the stamp;
   - an answered branch with `prompt: null` → `unexplained`, loud, cause
     `ended at --gate answered … (no follow-up)`, exactly one notification and one bead
     note;
   - `timeout` with no declared branch → `unexplained`;
   - an answered branch with a follow-up → `pending`, and the follow-up turn later
     settles the assignment;
   - a declared `branches.failed` (commit `5d35c39032`) launches → `pending`;
   - a chain that committed before gating, then was rejected → `met`, quiet;
   - `creator_live=True` → no record written;
   - an unstamped gate → no record;
   - replaying the settle → idempotent, with no second notification or note.
4. Add one acceptance anchor to `tests/test_commit_expectation_acceptance.py`: a stamped
   phase worker whose chain ends at a rejected gate settles `unexplained` once.
5. Docs: in `docs/reference/agents/commit-expectation.md` ("Outcomes"), state that a
   chain ending at a monitor or gate with no follow-up settles `unexplained` with that
   cause. Keep the page within its reference budget.

## Step 2 — keep the advisory when a staged monitor will not continue the assignment

**Gap.** `build_commit_expectation_advisory`
(`src/sase/finalizers/commit_expectation_advisory.py`) is silent for **any** staged
handoff (`handoff_staged=handoff is not None` in
`src/sase/finalizers/_declaration_context.py::_commit_expectation_advisory`). The reason
is that a successor inherits the expectation. A staged monitor with no `--next` and no
prepared completion (`-f`) has no successor, though. It settles as a dead chain:
`unexplained("ended at --mon settled (no --next)")`, loud. In the sase-core projection a
dead chain outranks any `NO_COMMIT_REASON`. So a clean commit-expected agent gets a loud
outcome it was never warned about, which breaks the acceptance anchor "a clean coder
sees the advisory" (phase `sase-1yu.6` note #1).

**Work.**

1. Replace the advisory's `handoff_staged: bool` input with "does the staged handoff
   continue the assignment". A staged handoff whose kind is a monitor continues it only
   when its payload carries a `next_action` or a prepared completion reference. Use the
   staged payload written by `src/sase/monitor/start_stage_persist.py`, and
   `src/sase/monitor/_start_stage_shared.py::prepared_intent_ref` for the reference.
   Every other staged kind (gate, question, sudo, pipe or agent handoff, plan proposal)
   keeps today's silence, because its outcome is not known yet. If the payload cannot be
   read, treat the handoff as continuing (stay silent). The advisory must stay
   fail-open.
2. For a non-continuing monitor, project with terminal `dead_chain` and the same cause
   string `_monitor_terminal` would record (`--mon settled (no --next)`), so the
   advisory predicts the real settlement. Emit the block with `satisfied: false` and
   `loud: true`. Its `action` must say plainly what to do: no typed reason can explain a
   chain that ends at a monitor with no follow-up, so either land the work now (declare
   it through `/sase_final` so the host commits it), or restart the monitor with a
   `--next` follow-up that continues the assignment. Do not offer the `NO_COMMIT_REASON`
   rung as a remedy here. A committing agent (`met`) still sees nothing.
3. Keep the block outside the context wire, the digest, and `submission_required`, as
   today.
4. Tests in `tests/test_commit_expectation_advisory.py`. With a staged monitor:
   - no `--next` → advisory present, with the dead-chain action;
   - `--next` → absent;
   - prepared completion → absent;
   - an unreadable payload → absent.

   Also: a staged gate → absent; an agent that already committed → absent; the digest is
   unchanged.

## Step 3 — verify

Run `sase tool run check` (the guarded `just check`) and fix every failure your change
causes. Follow `sase/memory/lint_and_test.md` for known-flake handling. Do not run
`just check-full`. Symvision must pass: wire every new public symbol into a real caller
or make it private. Add no new `--epic-symbol` Justfile rows.

## Step 4 — close epic sase-1yu (final step)

Do this in the same turn, right after step 3 passes:

1. Run `sase bead epic-symbols sase-1yu`. Resolve every listed entry by wiring it up,
   privatizing it, or deleting it. If a still-open later bead still needs one, re-key it
   to that bead. The list was empty at landing, so expect none unless this tale added
   one.
2. Close the epic with a note that covers the landing verification and this tale's work:

   ```bash
   sase bead close sase-1yu --note "Landed. Verified all 9 phases (sase-1yu.1-.9) against their notes and the plan: core projection/reason parser/binding in sase-core f224c954 and expect_commit wire 97430698 (pinned by sase-core-revision.txt); launch stamp, settlement, chip, receipt/notification/bead note/CLI surfaces, final-context advisory, plan opt-out, acceptance tests; flag expected_commit_policy retired (flag bead sase-1yv closed, no Off branches left). Integration: gate failed-branch commit 5d35c39032 settles through settle_gate_turn and is covered by the new gate settlement hook; no other post-start commit touched the feature. Landing tale finished A4: chains ending at a gate with no follow-up now settle unexplained, and the advisory warns a clean agent that stages a monitor with no --next. Follow-up triage is recorded in the epic's landing note."
   ```

   Never use `--force` to make the close succeed. If it is refused because of leftover
   epic-symbol entries, finish that cleanup and close again.

3. Run `just symvision` and confirm the whitelist is clean.
4. Set `status: done` in the frontmatter of the epic plan file
   `plan:202612/expected_commit_policy.md`. Find its path with
   `sase bead read sase-1yu -r "<why>"` (the PLAN line), or `sase repo path plans`.
   Today it says `status: wip`.

Epic sase-1yu has no `parent_bead`, so nothing above it needs closing.
