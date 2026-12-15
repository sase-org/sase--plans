---
tier: epic
title: Expected-commit policy — coders must stitch or explain
goal:
  A commit-expected agent session that ends without a qualifying host-owned stitch
  settles as a visible, typed outcome (explained or unexplained) instead of a silent
  green DONE, with a plan-level opt-out for phases and tales that are not meant to
  commit.
decisions:
  flag_lifecycle:
    ask: When the epic lands, should the expected_commit_policy beta flag be removed?
    choices:
      scaffold: Last phase deletes the Off branch; policy is on for everyone at land
      soak: Flag stays default-off past land; enable per machine, remove via flag bead
    default: scaffold
    why: sase_flags.md makes agent-created epic beta flags scaffolding the epic removes
    answer: scaffold
  notify_loud:
    ask: Send a notification when a session settles blocked, incomplete, or unexplained?
    default: true
    why:
      Making missed commits obvious is the task's stated goal; neutral kinds stay quiet
    answer: true
  bead_note:
    ask:
      'Append a "NO COMMIT (<kind>): <detail>" note to the assigned bead on no-commit?'
    default: true
    why:
      Land agents and bead readers already audit child notes; the var panel is below the
      fold
    answer: true
  stamp_task_workers:
    ask: Expect commits from work_task_bead launches as well as phases and coders?
    default: true
    why: Task workers are launched to land work; the report saw only 2 such sessions
    answer: true
  land_epic_audit:
    ask: Add a bd/land_epic sentence telling landers to audit no-commit phase notes?
    default: false
    why: Unrequested agent-instruction change; the bead note is visible without it
    answer: true
phases:
  - id: core-projection
    title: sase-core commit-expectation projection, reason validator, and binding
    depends_on: []
    size: medium
    description:
      "core-projection: add the pure sase-core qualifying-commit classifier,
      NO_COMMIT_REASON parser, and session status projection, with a PyO3 binding, a pin
      bump, and a thin Python adapter; no behavior change."
  - id: launch-stamp
    title: Beta flag plus host-stamped commit_expectation launch fact and inheritance
    depends_on: []
    size: medium
    description:
      "launch-stamp: create the expected_commit_policy beta flag and stamp an
      always-truthy commit_expectation object at launch for coders, phase workers, and
      task workers, inherited by follow-ups and cleared on retry."
  - id: settlement
    title: Settle commit expectation in both completion paths
    depends_on:
      - core-projection
      - launch-stamp
    size: medium
    description:
      "settlement: gather session-span facts, call the core projection once per settled
      assignment in the finalize and prepared-monitor paths (including dead monitor
      chains), and persist an idempotent, fail-open status record."
  - id: tui-chip
    title: Agents-row commit-expectation chip and detail line
    depends_on:
      - settlement
    size: small
    description:
      "tui-chip: render an amber or dim Agents-row chip and a prompt-panel detail line
      from the persisted status record."
  - id: notify-and-records
    title: Notification, bead note, receipt line, and CLI status text
    depends_on:
      - settlement
    size: medium
    description:
      "notify-and-records: notify on loud statuses, note the assigned bead, and add a
      commit-expectation line to the FINAL receipt, sase agent show, and sase final
      status."
  - id: agent-guidance
    title: Live sase final context advisory, reserved var, and skill guidance
    depends_on:
      - settlement
    size: medium
    description:
      "agent-guidance: publish a commit_expectation advisory with the fix-or-gate ladder
      in sase final context and document NO_COMMIT_REASON in the sase_var and sase_final
      skills and docs."
  - id: optout-core
    title: sase-core expect_commit field on phases and tales
    depends_on:
      - core-projection
    size: medium
    description:
      "optout-core: add the optional expect_commit boolean to sase-core plan validation,
      bead wire, events, and work-plan wire, with a binding and a pin bump."
  - id: optout-launch
    title: Plan opt-out reaches the launch stamp, plus planner guidance
    depends_on:
      - optout-core
      - launch-stamp
    size: small
    description:
      "optout-launch: carry expect_commit from approved plans to the launch stamp as
      mode optional, and instruct planners through plan-format docs and the sase_plan
      skill."
  - id: acceptance-and-flag
    title: End-to-end acceptance sweep and flag lifecycle
    depends_on:
      - tui-chip
      - notify-and-records
      - agent-guidance
      - optout-launch
    size: small
    description:
      "acceptance-and-flag: add cross-phase regression tests for the acceptance anchors,
      then apply the flag_lifecycle decision."
proposed_by: bbugyi200.athena.research.6w.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 13:01:22
status: wip
---

- **PROMPT:**
  [prompts/202612/expected_commit_policy.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/expected_commit_policy.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                | Why                                                                                                                                                                    |
| ------------ | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/expected_commit_policy/expected_commit_policy__final.md | Lead research report for ^coders-must-commit-or-var; this epic implements its recommended observe-first design, requirement adjustments A1-A8, and rollout phases A-C. |

<!-- sase:links:end -->

# Expected-commit policy

Implements Bob task `^coders-must-commit-or-var` following the lead research report
`research:202612/expected_commit_policy/expected_commit_policy__final.md` (verdict:
**build**, observe-first, warn-only). The report's recommended solution and its
requirement adjustments A1–A8 are the baseline here; this plan does not relitigate them.

## Problem (verified)

Agents never commit — the host's `builtin@commit` finalizer does
(`decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion`).
Dirty trees are already handled (commit or typed deferral). The silent hole is the
**clean** finish: the commit finalizer is not triggered, `/sase_final` says "no payloads
required, return", and the Agents row shows a plain DONE whether the coder landed three
stitches or none. The report's corpus scan found 7.7% of coder sessions and 16.7% of
epic-phase sessions end clean with no commit, ~80% of them benign — so the outcome must
be **typed**, or the badge becomes wallpaper.

## Requirement baseline (from the report, adopted)

- **A1 Qualifying commit** = a host-owned stitch attributable to the session with method
  `create_commit` / `create_proposal` / `create_pull_request`
  (`src/sase/commit_methods.py`), `pushed` not `False`, not superseded, not the beads
  sidecar, and **not** `method: "sdd_commit"` (`workflows/commit/commit_tracking.py`
  records that for bead bookkeeping). Any scanned repo counts, including linked repos.
  An upheld typed deferral also satisfies.
- **A2 Reason carrier** = reserved output variable `NO_COMMIT_REASON` with value
  `<kind>: <detail>`; kind ∈ {`already_done`, `no_change_needed`, `non_repository_work`,
  `delegated`, `blocked`, `incomplete`}; detail trimmed ≥16 chars and not a placeholder
  (`n/a`, `none`, `done`, …). Host-validated at settlement; commit evidence always
  outranks the var. Only `blocked`, `incomplete`, and `unexplained` are loud.
- **A3 Expected set** from host launch identity only: session role `code` (approved tale
  coders), `work_phase_bead` launches, and `work_task_bead` launches (see
  `stamp_task_workers`). Excluded: `land_epic` (38% legitimate no-commit), planners,
  research, feedback, Q&A, ad-hoc prompts, native helpers
  (`decisions:helpers-return-roots-declare`). Rollover macros
  (`#commit`/`#pr`/`#propose`) are deferred.
- **A4 Session span**: commits in earlier turns of the same assignment count; staged
  handoffs carry the expectation to the successor; a dead chain (stopped monitor, crash,
  rejected gate, no successor) settles `unexplained` with its terminal cause. A new
  assignment starts fresh; a failed attempt's reason never satisfies a retry.
- **A5 Mechanism**: host-stamped `commit_expectation` launch fact + settlement-time
  evaluation in both completion paths + one pure sase-core projection. **Not** a
  `%final`-selectable instance, **not** a new finalizer trigger kind, **no**
  reason-soliciting recovery turn.
- **A6 Opt-out**: boolean `expect_commit: false` (default true) on epic phases **and**
  tales, built last; the _why_ goes in the phase description. A worker can never opt
  itself out.
- **A7 Fix-or-gate ladder** in the commit-expected guidance: (1) fix safely in-turn when
  concrete, reversible, and verified by `just check`
  (`decisions:check-full-is-explicit`); (2) when blocked, `/sase_gate` or `/sase_sudo`
  for command approval and `/sase_questions` for scope ambiguity — continuation happens
  in a successor turn (`decisions:gates-never-block`); (3) an honest typed
  `NO_COMMIT_REASON` only when no change is warranted. Never cosmetic commits, never
  placeholder text.
- **A8 Visibility**: a distinct outcome on the surfaces Bryan watches (row chip,
  receipt, notification, bead note), not just the folded OUTPUT VARIABLES panel.

## Verified against the code

- `finalizers.defaults: [commit]`, `required: []` in `src/sase/default_config.yml` —
  `%final:none` can drop any `%final`-selected instance, so a selectable `expect_commit`
  finalizer would be prompt-removable. Confirmed: use a host fact instead.
- `create_followup_artifacts` in `src/sase/axe/run_agent_helpers_artifacts.py` copies
  metadata keys only `if base_meta.get(key)` — store `commit_expectation` as an
  always-truthy **object**, never a bare boolean.
- `finalizers/declaration_recovery.py` recovery prompt says "make no new repository
  edits" — a recovery turn could only manufacture an excuse. Confirmed: no recovery
  turn.
- `finalizers/failed_close_recovery.py` skips clean/no-code completions — another reason
  this epic stays warn-only.
- sase-core `crates/sase_core/src/plan/validate.rs` has closed
  `PHASE_FIELDS = [id, title, depends_on, description, size, model]` and
  `TALE_FIELDS = [size]`; the opt-out is a real sase-core schema change plus a
  `sase-core-revision.txt` pin bump (`decisions:rust-core-required`).
- sase-core `crates/sase_core/src/finalizer/landing.rs` already assesses landing proofs
  from host-normalized marker facts with no I/O — the new projection follows that
  pattern.
- `sase final context` already publishes a top-level `unscanned_writes` block outside
  the digest (`finalizers/_declaration_context.py`) — the advisory is its sibling.
- `STOP` is the reserved-output-variable precedent
  (`src/sase/macros/skills/sase_var.md`, `docs/reference/agents/output-variables.md`).

## Deviation from the report (called out)

The report wanted the beta flag default-off in packaged config and enabled only in
Bryan's config to soak. `sase/memory/sase_flags.md` says an agent-created beta flag for
an epic is scaffolding the epic removes before it lands, and `sase flag enable` is
machine-local, not project config. Because the whole feature is warn-only, there is
nothing to protect users from once it is complete, so the default removes the flag in
the final phase; the reviewer can choose `soak` instead.

> [!decision] flag_lifecycle = scaffold The `acceptance-and-flag` phase deletes the Off
> branches, makes the On branches unconditional, removes the registry entry, and closes
> the flag bead in the same change.

> [!decision] flag_lifecycle = soak The flag survives the epic, default off. Bryan runs
> `sase flag enable expected_commit_policy` on each machine; removal happens later
> through the flag bead's normal `remove_by` lifecycle and FlagTriage.

The report's two-week soak between its rollout phases A and B cannot happen inside one
epic: phases land back to back. The soak therefore happens after this epic lands, and
its only consumer is the data-gated enforcement follow-up. Because both phases land in
one epic, the core projection is built kind-aware from the start, which avoids a second
binding pin bump.

## Settled defaults (report open questions not exposed as decisions)

Plans allow at most five decisions, so these report recommendations are fixed here:

- **Enforcement:** warn-only. No hard failure and no recovery turn in this epic (report
  Q1).
- **Carrier:** typed `NO_COMMIT_REASON` var. A declaration `no_commit` payload stays a
  possible additive later step (report Q2).
- **Kind set and loudness:** as A2. Light adjudication: reject `blocked`/`incomplete`
  when the session closed its own assigned bead (the reason is invalid, so the session
  settles `unexplained` with that cause). `already_done` with the assigned bead still
  open settles explained but carries a warning flag (report Q3).
- **Landers:** excluded (Q5). **Rollover macros:** excluded (Q6).
- **Opt-out shape:** a boolean, not a reason string (Q7). **Classification:** lives in
  sase-core (Q9).

## Design overview

1. **Launch stamp.** At launch the host writes `commit_expectation` into
   `agent_meta.json`:
   `{mode: required|optional, source: role:code|tag:work_phase_bead|tag:work_task_bead|plan:<ref>#<phase>, assignment_id, inherited_from}`.
   It is inherited by monitor, gate, and successor follow-ups (as an object) and through
   session attach. It is reset on a genuinely new assignment and archived and cleared on
   retry.
2. **Core projection.** `project_session_commit_status(facts)` in sase-core takes
   normalized facts (stamp, commit markers, deferrals, `NO_COMMIT_REASON` raw value,
   assigned-bead state, terminal cause, evidence-read errors). It returns one of
   `met(n)`, `pending`, `explained(kind, detail, warnings)`, `optional_none`,
   `unexplained(cause)`, or `unavailable(error)`, plus a `loud` bit. Python reaches it
   through a PyO3 binding.
3. **Settlement.** One Python adapter gathers the facts and calls the projection once
   when the assignment's work actually settles. That happens in
   `axe/run_agent_exec_finalize.py`, after outcome and handoff classification, and in
   the prepared-monitor `monitor/host_completion_*` path, including terminal monitors
   with no follow-up. The adapter writes one idempotent `commit_expectation_status.json`
   record. It never blocks or fails a commit: on any error it falls back to today's
   behavior and records a diagnostic.
4. **Surfaces** all read that record: TUI chip, `sase agent show` / `sase final status`
   text, FINAL receipt line, notification, and bead note.
5. **Agent guidance.** `sase final context` gains a top-level `commit_expectation`
   advisory with the A7 ladder and the one action to take. The `/sase_final` and
   `/sase_var` skills and their docs explain it. This delivers the task's explicit
   "instruct agents to prefer to fix … or use a gate" requirement where it matters, and
   only for stamped agents.
6. **Opt-out.** `expect_commit` flows plan schema → bead wire → work-plan wire → launch
   stamp (`mode: optional`). The `/sase_plan` skill, `--explain`, and plan-format docs
   tell planners when to use it, as the task explicitly requests ("Agents should be
   instructed, in the appropriate location(s), to use this opt-out behavior").

## Instruction and memory scope

The Bob task explicitly asks for two kinds of agent instruction: guidance for
commit-expected agents (the fix-or-gate ladder) and guidance for planners on the
opt-out. Both are in scope, delivered through the `sase final context` advisory and the
generated `/sase_final`, `/sase_var`, and `/sase_plan` skills. Workers editing skills
must read `sase/memory/generated_skills.md` first.

Two report-proposed instruction changes were not requested, so they are not planned by
default:

- The `bd/land_epic` macro sentence is gated by `land_epic_audit`. It only makes sense
  when `bead_note` is on.
- The report's conditional per-invocation bundle paragraph is not planned at all. No
  existing memory note is a natural host for it. The advisory and the `/sase_final` line
  already reach exactly the stamped agents at the moment they decide, while a memory
  paragraph would cost context on every turn. **No memory note is edited by this epic.**

## Phase notes

- `core-projection` and `optout-core` both bump `sase-core-revision.txt`. `optout-core`
  depends on `core-projection` so the pins never race.
- Every phase that adds behavior must check `expected_commit_policy` and test both flag
  states (`sase/memory/sase_flags.md`).
- The commit-expectation guidance and chrome stay invisible to agents and rows that are
  not stamped. A session that committed shows nothing new and adds no context
  requirement.

## Phases

### core-projection

Work in the linked sase-core repo (`sase repo open sase-core`), then in this repo. Add a
pure, I/O-free module, for example
`crates/sase_core/src/finalizer/commit_expectation.rs`, following the
host-normalized-facts pattern of `finalizer/landing.rs`. It has serde wire types and
three functions:

- `classify_qualifying_commit(marker)` is true only for A1 markers. `sdd_commit` never
  qualifies.
- `parse_no_commit_reason(raw)` accepts `<kind>: <detail>` per A2. It returns a typed
  error that says what is wrong: unknown kind, short detail, or a placeholder from the
  blocklist (n/a, none, done, nothing, no changes, tbd, …).
- `project_session_commit_status(facts)` returns `met{count}`, `pending`,
  `explained{kind, detail, warnings}`, `optional_none`, `unexplained{cause}`, or
  `unavailable{error}`, plus a `loud` bit.

The facts are:

- stamp mode: required, optional, or absent
- qualifying-commit markers across the assignment's turns
- upheld deferrals
- the raw `NO_COMMIT_REASON` value
- whether the session closed its own assigned bead
- whether the assigned bead is open or closed
- the terminal cause
- evidence read errors

Precedence, in order:

1. Evidence errors give `unavailable`.
2. A qualifying commit or an upheld deferral gives `met`.
3. Optional mode with neither gives `optional_none`.
4. A valid reason gives `explained`.
5. A missing or invalid reason gives `unexplained`, and the cause says why.

Then apply the light adjudication from Settled defaults. Expose the module through the
PyO3 binding, add Rust unit tests for every branch, release per sase-core's process, and
move `sase-core-revision.txt` past the commit (`docs/rust_backend.md`). Add a thin
Python adapter, for example `src/sase/finalizers/commit_expectation_core.py`, with
tests. Nothing outside tests calls it yet.

### launch-stamp

Create the flag with
`sase flag new expected_commit_policy -k beta --when-enabled … --when-disabled … --remove-when …`.
Never hand-add a registry member. With the flag on, stamp `commit_expectation` into
`agent_meta.json` at launch as the A3 object
`{mode, source, assignment_id, inherited_from}` for these launches:

- Role `code` tale coders: `plan_gate_turn/create.py` and
  `axe/run_agent_exec_plan_accept.py`, including direct-approval and fallback launches.
- `work_phase_bead` launches.
- `work_task_bead` launches, when `stamp_task_workers` is on.

The bead launches go through `bead/work_prompt.py`, `bead/macros.py`,
`agent/launch_cwd_bead_work.py`, and the tags in `src/sase/macro/tags.py`. Decide from
launch identity only. Never decide from prompt text, size, or the finalizer plan:
`commit` is in `finalizers.defaults` for everyone.

> [!decision] stamp_task_workers = no Only role `code` and `work_phase_bead` launches
> are stamped; `work_task_bead` launches behave exactly as today.

Inherit the object through `create_followup_artifacts` (monitor, gate, successor, and
handoff follow-ups) and through session attach, setting `inherited_from`. Reset it on a
genuinely new assignment in an old session. On retry (`axe/run_agent_exec_attempts.py`),
archive and clear any prior `NO_COMMIT_REASON`.

Tests cover:

- both flag states
- every stamped and excluded entry point
- inheritance through the truthy-only copy loop
- phase relaunch by bead ID
- clearing on retry

### settlement

One Python fact adapter gathers the facts for a stamped assignment:

- qualifying markers from `commit_results.json` across every turn with the same
  `assignment_id`, linked repos included
- upheld typed deferrals
- the `NO_COMMIT_REASON` output variable
- assigned-bead state, and whether this run closed the bead
- the terminal cause

It calls the core projection exactly once when the assignment's work settles:

- In `axe/run_agent_exec_finalize.py`, after outcome and handoff classification. A
  staged handoff whose successor inherits the stamp settles `pending` and leaves the
  verdict to the successor.
- In the prepared-monitor `monitor/host_completion_*` path, after the host commits.
- When a monitor is terminal with no follow-up (stopped, lost, or no `--next`), the
  session settles `unexplained` with its cause.

The adapter persists one `commit_expectation_status.json` (core wire shape) in the
terminal turn's artifacts directory, keyed by project and `assignment_id`. Writing it is
idempotent: receipt replay and marker copies never re-settle. Read errors settle as
`unavailable`. Any exception falls back to today's behavior with a recorded diagnostic
and never blocks or fails a commit.

Tests cover:

- both flag states
- `met` through an earlier turn
- an `sdd_commit`-only session, which is not `met`
- mixed commit plus deferral
- a linked-repo-only commit
- `%final:none`
- disabled finalizers
- prepared completion
- the `sase-1ra.11.1.1` stopped-monitor chain

### tui-chip

Read `sase/memory/tui.md` first. From the status record, render a compact Agents-row
chip: amber for loud statuses, dim for neutral explained kinds and `optional_none`, and
nothing for `met` or unstamped rows. Add one detail line near the top of the prompt
panel, above OUTPUT VARIABLES, showing `NO COMMIT (<kind>): <detail>` or the unexplained
cause. Update visual snapshots and test both flag states.

### notify-and-records

Consume the status record:

- Send at most one notification per assignment for loud statuses, through
  `src/sase/notifications/`.
- Append at most one bead note per assignment to the assigned bead through the canonical
  bead mutation path: `NO COMMIT (<kind>): <detail>`, or
  `NO COMMIT (unexplained): <cause>`.
- Add a commit-expectation line to the FINAL receipt and to the text and JSON output of
  `sase agent show` and `sase final status` (`finalizers/cli_status.py`).

Document that `sase var list --key NO_COMMIT_REASON` gives the history.

> [!decision] notify_loud = no No notification is sent; the chip, receipt line, bead
> note, and CLI text are the only surfaces.

> [!decision] bead_note = no No bead note is written; the status lives only in run
> artifacts and the surfaces above.

### agent-guidance

Add a top-level `commit_expectation` block to `sase final context`, as a sibling of
`unscanned_writes` in `finalizers/_declaration_context.py`. Keep it outside the context
digest and `submission_required`. It appears only for stamped agents with the flag on.
It reports whether a commit is expected, whether that is satisfied so far (the fact
adapter on live facts), why, and the single next action.

When the expectation is unsatisfied, the block carries the A7 ladder, ending with
`sase var set NO_COMMIT_REASON='<kind>: <detail>'` as the last resort.

Document `NO_COMMIT_REASON` as a reserved variable beside `STOP`, with the kind list and
two or three good and bad examples, in `src/sase/macros/skills/sase_var.md` and
`docs/reference/agents/output-variables.md`. Add one line to
`src/sase/macros/skills/sase_final.md`: when context carries an unsatisfied
`commit_expectation`, follow its action before returning. Read
`sase/memory/generated_skills.md` before editing skills.

Tests cover the advisory present, and absent when the agent is unstamped, the flag is
off, or the expectation is already satisfied. They also check that the digest is
unchanged.

> [!decision] land_epic_audit Also add one sentence to the `bd/land_epic` macro in
> `src/sase/default_config.yml`: audit `NO COMMIT` phase notes before closing the epic.

### optout-core

In linked sase-core, add an optional boolean `expect_commit` (default true) to
`PHASE_FIELDS` and `TALE_FIELDS` in `crates/sase_core/src/plan/validate.rs`. Add type
validation and schema and `--explain` text. The text says the field is for phases or
tales that only run commands or verify state, that the why goes in the description, and
that it must never be used to excuse work that might turn out unnecessary, because the
agent reports that itself.

Follow the existing `size`/`model` route end to end:

- `bead/wire.rs` (`IssueWire`); an absent field means true for old events
- mutation and events
- the work-plan wire in `bead/work.rs`

Expose the field through the binding, add Rust tests that include old events without the
field, release, and bump this repo's pin. In this repo, update only the adapters and
types needed for the field to round-trip.

### optout-launch

Persist `expect_commit` from accepted epic phases onto phase beads, and from approved
tales onto the coder launch. The launch stamp honors it with `mode: optional` and
`source: plan:<ref>#<phase>`. Only the plan field changes the mode; a worker can never
opt itself out.

Document the field in `docs/reference/work-units/plan-format.md`, next to the
`size: xsmall` guidance. Add one short paragraph on when to use it to
`src/sase/macros/skills/sase_plan.md`; the task asks for planners to be instructed. Read
`sase/memory/generated_skills.md` and `sase/memory/docs_writing.md` first.

Tests cover two opted-out phases. The one that commits settles `met`. The one that does
not settles `optional_none`, with no advisory demand.

### acceptance-and-flag

Add cross-phase regression tests for the acceptance anchors below. Include:

- the direct-approval fallback launch
- false-looking opt-outs through the truthy-copy loop
- phase relaunch by bead ID
- stale vars on retry
- linked-only changes
- mixed commit plus deferral
- `%final:none`
- prepared completion
- disabled finalizers
- the `sase-1ra.11.1.1` chain

Then apply `flag_lifecycle` as described in the deviation section above.

## Follow-ups (not in this epic)

- **Enforcement (report Phase D):** escalate `unexplained` to a failure behind a flag,
  extending `failed_close_recovery` to reopen run-owned bead closes and defining a
  policy for waiting dependents. Do it only if post-land soak data shows harmful misses
  surviving the badge.
- **Telegram line** in the `sase-telegram` repo, near the completion header, reading the
  same status record.
- **Rollover macros** (`#commit`/`#pr`/`#propose`) with a `STOP`-exemption design.
- **Declaration `no_commit` payload**, only if soak shows models ignoring the advisory.

## Acceptance anchors (whole epic)

- A committing coder sees no new advisory requirement and no chip.
- A clean coder sees the advisory, and its typed reason settles the session with the
  right loudness.
- Commit, then a verification monitor that completes: `met`.
- A stopped monitor with no follow-up: `unexplained("ended at --mon stopped")`
  (regression anchor `sase-1ra.11.1.1`).
- A session with only `sdd_commit` rows: not `met`.
- Landers, planners, and researchers are never stamped. An upheld deferral satisfies.
- Opted-out phases that commit are fine. With no commit they show a dim `optional` and
  are never asked for a reason.
- Replayed receipts, retries, and marker copies warn at most once.
- Feature errors fall back to today's behavior with a diagnostic.
