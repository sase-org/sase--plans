---
tier: tale
title: Finish gate kill protection and land sase-1yx.2.1.4.1
goal:
  Keep gate decisions and their follow-ups alive through unrelated kills, preserve
  skipped rows and close the epic and its parent phase.
size: medium
proposed_by: bbugyi200.athena.sase-1yx.2.1.4.1.land
proposed_with: codex/gpt-6.3-astra
bead: sase-1yx.2.1.4.1
status: done
---

- **PARENT:**
  [202612/gate_kill_guard.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_kill_guard.md)
- **BEAD:**
  [sase-1yx.2.1.4.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.2.1.4.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1yx.2.1.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.4.1.land.md)
- **COMMITS:**
  - [b55fc94](https://github.com/sase-org/sase/commit/b55fc94ea8463207a263183d7eb91c99e04a1ea3)
    — fix(agent-kill): guard live gate decisions during row kills

# Finish gate kill protection and land sase-1yx.2.1.4.1

Finish the open gate kill guard epic and its parent phase `sase-1yx.2.1.4` in this turn.
The original process guard, row filters and exit tests are on master in `0263557d84`,
`157dfd2a52` and `a7bc52cf64`. Read the landing notes with
`sase bead read sase-1yx.2.1.4.1 -r "Need the landing audit and triage"` and the
contract with
`sase artifact read plan:202612/gate_kill_guard.md "Need the guard contract"`. The
lander verified all three commits and their successful checks, the dev-f note on
`sase-1yx.2` and 217 targeted tests. The following additional probes exposed gaps at the
boundaries of those tests. Work only on these gaps and closeout. Module paths below are
relative to `src/sase/` unless otherwise specified.

Follow `decisions:rust-core-required`, `decisions:guarded-recipes`,
`decisions:check-full-is-explicit` and `decisions:global-install-is-human-only`. Keep
process and filesystem effects in Python. Reuse the existing ACE selection predicate and
Rust planner. The Rust non-exact name filter already excludes live parented members. The
general cleanup wire expansion for gates and named procs is tracked in `sase-1zc`.
Monitor inheritance is tracked in `sase-1zb`.

Use the SASE memory read skill for `ace.md`, `tui.md`, `tui_perf.md`, `docs_writing.md`,
`lint_and_test.md` and `sase_beads.md` before the relevant work. Reproduce each failure
with a failing test first. Record before and after evidence on the epic. Use isolated
temporary homes and fixture processes with guaranteed teardown. Never signal real
agents, gates or procs. Test sudo with fake requests only. No global installs, memory
edits or dev-store changes.

## Make the existing guard cover every signal target

Extend `tests/test_agent_gate_kill_guard.py` and the proc environment tests.

- In `agent/_user_kill_request.py`, `_protected_near` checks only descendants when Linux
  children files exist. Two sibling sleepers reproduce the hole. Start the first with
  `process_group=0`, the second with `process_group=first.pid` and
  `SASE_GATE_RUN_ID=fixture`. Pass a recording `killpg` to
  `request_user_kill(first.pid, wait=False, ...)`. It currently targets both. Include
  non-descendant group members such as reparented options. Check every actual candidate
  in the per-PID fallback too, including after a failed group signal. Use one consistent
  snapshot and cached ownership per pass. If group safety is uncertain, signal only
  verified ordinary PIDs. Keep expensive scans off the Textual pump. Check the durable
  sweep and escalation with this fixture. The recorded signal target list must exclude
  the gate, even if the group leader disappears. Reap both children in a fixture
  finalizer.
- `agent/gate_kill_guard.py` finds recorded decision identities only through `ace-gate`
  claims. The existing release-policy fixture actually gives the gate a third RUNNING
  claim. Remove that row, set `gate_workspace_policy=release` and use a markerless
  sleeper with valid `gate_decision_pid` and identity. The identity verifies but the
  guard misses it. Make the decision discoverable independently of a claim, including
  the home case. Use a bounded active lookup or a small PID-to-member record maintained
  at the existing `gate_turn/log.py` stamp, revalidated against the member and
  boot-aware identity. Exercise the production writer in the fixture. Reject stale,
  terminal and reused identities. Preserve the pending creator exemption and the
  existing inline creator exception.
- In `sudo/detach_approve.py`, the local and remote turn-backed `SUDO_FINALIZE`
  submission knows the gate ID and has resolved the turn. Supply the existing gate
  environment overlay there so the supervisor and child carry the marker and drop the
  submitter key. Check both environments, ordinary submissions and follow-up scrubbing.
  A gate-owned finalizer must survive a submitter sweep. Preserve sudo authorization,
  ledger and settlement behavior. See the fixture in
  `file:explicit:358f1b18b36bcfe36258461a` via `sase artifact read`. Never infer a
  signal target from a creator claim or signal a shared host process.

## Carry a protected skip through ACE and durable cleanup

- With a marked sleeper as the PID of an ordinary-looking row, the request returns
  `gate_protected` but writes a user-kill intent. Commits `62abb2c00a`, `fa5ebf84b5` and
  `3d92f8a70f` use `has_user_kill_intent` for re-arm and crash notices. Prevent a skip
  from creating false kill evidence in both interactive and durable paths. Preserve any
  pre-existing real intent, including hijack, and the write-before-signal ordering for
  real kills. Test the recovery reader.
- In `ace/tui/actions/agents/_kill_processes.py` the skip returns True, so
  `_kill_flow.py` says both “Skipped” and “Killed”, removes the row and sends a cleanup
  payload. Reproduce with the real mixin on the row-guard test app. Distinguish skipped,
  failed and signalled outcomes in single and mixed kills. Exclude skips from
  notifications of success, counts, removal and persistence. In `_kill_termination.py`
  and `_kill_transactions.py`, handle a skip first found during durable cleanup too.
  Preserve the row, notifications, artifacts and claim, restore any optimistic removal
  and report a skip without failing other rows. Cover a pending cancellation overtaken
  by execution so ordinary kills still reach durable termination. Keep genuine failure
  reporting.

## Close the remaining selection gaps

- A focused `,x` with a resolved prompt can go from `agent_workflow/_entry_relaunch.py`
  straight to `_do_kill_agent` on a settling gate. The gate directory then authorizes
  the signal. Guard the single path, including a single last-launch result, and recheck
  current identities at confirmation. In `_marking_kill.py` and `_kill_last_launch.py`
  keep prompts paired with identities through filtering. Skip live gates before
  missing-prompt checks and when mounting panes. Preserve order and project context for
  the survivors. An all-skipped selection only warns. Keep the existing focused `x`
  warning and relaunch barrier behavior.
- `_kill_all_actions.py` drops a PID-less pending gate and sends one with a PID to
  ordinary termination. Route pending gates to `gate_cancels` regardless of PID.
  Preserve terminal dismissal. Partition live decisions before any stop dispatch and
  before creating the planner inputs for panel, tribe and custom previews. Today one
  settling gate produces one preview kill, then the modal filters it. Keep scoped skip
  counts through confirmation without passing those rows to the planner. Check clan
  expansion, mixed and live-only selections. Use
  `tests/ace/tui/test_agent_gate_row_guard.py`, `test_agent_bulk_kill_edit.py` and
  `test_kill_and_edit_last_launch_dispatch.py`. The mixed fixture with the gate first
  and a creator second previously opened two panes after signalling only the creator. It
  must open just the creator pane.

## Verify and finish the landing

1. Correct `docs/reference/agents/agent-sessions.md` and the callback docstring in
   `src/sase/gate_turn/log.py`. Cancel handles pending gates. Acceptance blocks
   cancellation while executing. The explicit stop for a running decision is
   `sase agent kill -n <session>--gate`. Align the CLI, gate and TUI references where
   needed. Keep `agents-tab.md` within its 6,000-word cap by trimming in place.
2. Repeat the new regressions, the guard, gate CLI, environment, ACE selection, durable
   cleanup, re-arm and cancel tests and all 14 cases in
   `tests/gate_turn/test_kill_guard_exit.py`. Prove creator kills leave decision, option
   and follow-up alive, an explicit gate-member stop spares creator and follow-up, and a
   follow-up can still be killed by its own row. Review any drift since `a7bc52cf64`.
   Run `sase tool run check` for `just check`. Do not run `just check-full`. Follow the
   TUI screenshot instructions for affected rendered output. Record the result and run
   ID. Preserve the original dev-f evidence on `sase-1yx.2` and append the verification
   of these repairs there.
3. Finish closeout in this same coding turn before finalization. Recheck the three
   closed phases and the lander's triage note. For the close note retain both monitor
   proposals under `sase-1zb`, planner generalization under `sase-1zc`, the sudo finding
   cross-reported to `sase-12w`, the ACE skip and relaunch repairs, the docs budget
   decision and the pending-only cancel rationale. Run
   `sase bead epic-symbols sase-1yx.2.1.4.1`. Resolve every entry or re-key it only to a
   still-open later bead that needs it. Repeat until clear. Run
   `sase bead close sase-1yx.2.1.4.1 --note "<verification>"`, replacing the placeholder
   with the verified commits, new regression results, drift review, check ID and every
   follow-up outcome and decline reason from the audit. Handle any refusal by resolving
   the named symbols or unfinished phases. Never force a successful nested close or use
   force to bypass a refusal. After normal close run `just symvision`. Use the SASE repo
   skill and `sase repo open plans -r "Mark the verified gate guard epic done"`. In the
   returned checkout set only `status: done` in the frontmatter of
   `202612/gate_kill_guard.md` there. Verify the status change.
4. Run `sase bead read sase-1yx.2.1.4.1 -r "Need the parent link"`. Verify
   `sase-1yx.2.1.4` is the parent phase and its dev-f half A exit holds. Close only that
   phase with
   `sase bead close sase-1yx.2.1.4 --note "<verified child completion, survival tests and dev-f evidence>"`.
   Leave `sase-1yx.2.1` to its waiting land agent. If the parent is incomplete or
   ambiguous, note the blocker on it and report it. Finish through the SASE final skill.
   No step waits for this turn's commit, SHA, push or CI.
