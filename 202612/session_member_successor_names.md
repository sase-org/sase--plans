---
tier: tale
title: Session members compose successor names on their session
goal:
  A turn launched into an existing agent session (such as a plan-approval coder) can
  pipe, ask questions, or replan without failing adoption or minting doubled names.
size: medium
decisions:
  member_hint:
    ask:
      Should the "parent not found" attach error name the session when the parent is an
      existing member?
    default: true
    why: today's wording calls a live, existing agent "not found", which misleads triage
    answer: true
proposed_by: bbugyi200.athena.1my
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 10:14:58
status: wip
---

# Session members compose successor names on their session, not on themselves

## Problem

Agent `1mx--code` failed after it finished its work. It was the coder that the
PlanApproval gate launched for the root planner `1mx--plan`. Its last act was a staged
`sase pipe --name plan1`. The host epilogue then tried to adopt that pipe
(`decisions:handoffs-end-through-host-completion`) and raised:

```
AgentSessionAttachError: Cannot attach session member with %i(--plan1, session=1mx--code):
parent agent '1mx--code' was not found in project 'gh_sase-org__sase'.
```

The planned successor `1mx--plan1` was never created, and the user's `^bob` handoff
chain stalled.

### Root cause (reproduced deterministically)

The axe execution loop treats `AgentExecContext.agent_name` as the **agent-session
name** (the bare `<session>`) that new turns compose onto. That holds for an agent whose
loop started as a root. `1mk`, for example, keeps `ctx.agent_name == "1mk"` through
promotion to `1mk--plan`, and its pipe chain `1mk--final` → `--image` → `--linker`
worked. It does **not** hold for a turn launched as its own process into an existing
session. Examples are a plan-approval coder (`<s>--code`), a monitor or gate follow-up
(`<s>--2`), or an out-of-process successor. For those turns `ctx.agent_name` is the full
member name `<s>--<role>`, and every composition site goes wrong:

- `prepare_staged_pipe_successor` (`src/sase/axe/run_agent_exec_pipe_staged.py`) calls
  `resolve_agent_session_attach_plan(AgentSessionAttachDirective(parent=ctx.agent_name, ...))`.
  The Rust resolver (`sase_core::agent_session::resolve_agent_session_parent`) only
  matches session roots (`parent_timestamp.is_none()`), by `name` or `workflow_name`. So
  `1mx--code` comes back `absent`, while `1mx` resolves to the root `1mx--plan`. Both
  results were verified against live artifacts.
- The same function computes
  `successor_name = plan_chain_agent_name(ctx.agent_name, suffix)`, which gives
  `1mx--code--plan1`. The `sase pipe` CLI promises `<session>--plan1`, and the strict
  generated-name rules reject the doubled form. Resolving the parent alone would still
  trip the `pipe successor name differs from the host attach identity` guard.
- `continue_as_inprocess_successor` passes `workflow_name=ctx.agent_name` into
  `create_followup_artifacts`. That stamps `agent_session = "1mx--code"` on the
  successor, which nests a bogus session. Its step-2
  `promote_fn(ctx.artifacts_dir, ctx.agent_name)` would try to re-promote `1mx--code` as
  a new root. Passing the session name instead hits `promote_agent_to_agent_session`'s
  existing idempotent "already a member of this session" branch.
- Current-turn names come out doubled for members. This happens in
  `agent_name_for_suffix` (`run_agent_exec_plan.py`), `final_done_agent_name`
  (`run_agent_exec_finalize_chat.py`), and `_agent_name_for_suffix` in
  `src/sase/plan_gate_turn/create.py`. Live artifacts already show the symptom: plan
  gates record `plan_gate_turn_source_plan_agent_name = "1mq--1--plan"` for planner
  `1mq--1`, and likewise for `17u--1`, `bob-cli-mr.land--2`, and
  `sase-1rq.2.1.4.1.5.3--1`.

A survey of all staged handoffs in `~/.sase/projects/*` finds no other pipe from a
separately launched member, so this is the first time the pipe path hit the defect. Gate
and monitor follow-ups were not affected, because they already attach through the lane
(`agent_session_value(meta)`, as in `src/sase/monitor/followup.py`). Inline
plan/question successors from a separately launched member go through
`build_staged_successor_identity` (`run_agent_successor_staged_identity.py`). That code
has the identical `parent=ctx.agent_name` and `plan_chain_agent_name(ctx.agent_name, …)`
pattern, so it fails the same way.

## Governing decisions

- `decisions:rust-core-required`: the parent resolver stays in `sase-core` and is
  correct as designed, since attach targets a session root. This plan changes only the
  input the Python runner passes. It makes no `sase-core` change, adds no Python
  re-implementation of resolution, and needs no `sase-core-revision.txt` bump.
- `decisions:handoffs-end-through-host-completion`: adoption stays fail-closed. The fix
  gives it the right identity instead of loosening any guard. Keep the
  `successor name differs from the host attach identity` checks.

Rejected alternative: teaching the Rust resolver to accept an exact member name and nest
under it. That changes user-facing `%i(…, session=<member>)` semantics, needs a
coordinated core release, and still leaves the doubled Python-side name composition
unfixed.

## Changes

### 1. One source of truth for session and turn names in the exec loop

Add two small helpers next to `AgentExecContext`
(`src/sase/axe/run_agent_exec_types.py`, or a sibling `_run_agent_exec_names.py` if
import cycles demand it). Choose names that fit the module. Semantics:

- **session name of the loop** = `agent_session_value(ctx.agent_meta)` when it is a
  non-empty string **and** `ctx.agent_name` is that session or a `<session>--<suffix>`
  member of it (compare with `current_owner_agent_name_key`). Otherwise use
  `ctx.agent_name`. Return `None` when `ctx.agent_name` is falsy.
- **current turn name** = `ctx.agent_name` while the loop is still on its launch turn
  (`state.current_role_suffix` empty) **and** `ctx.agent_name` is a member of a
  different session name. Otherwise use
  `plan_chain_agent_name(session_name, state.current_role_suffix or PLAN_CHAIN_PLAN_SUFFIX)`,
  which is today's behavior for roots.

Expected results (these become unit-test rows):

| `ctx.agent_name`                         | `agent_meta` session   | session name        | new turn `--plan1` | launch-turn name        |
| ---------------------------------------- | ---------------------- | ------------------- | ------------------ | ----------------------- |
| `1mk` (root, inline)                     | unset                  | `1mk`               | `1mk--plan1`       | `1mk--plan` (unchanged) |
| `1mx--code` (member)                     | `1mx`                  | `1mx`               | `1mx--plan1`       | `1mx--code`             |
| `fakey-e2e.8` (clan member)              | unset or `fakey-e2e.8` | `fakey-e2e.8`       | `fakey-e2e.8--1`   | unchanged from today    |
| `foo--code` with a foreign session `bar` | `bar`                  | `foo--code` (guard) | `foo--code--plan1` | unchanged from today    |

The clan rows must keep `test_numbered_clan_member_pipes_to_its_own_successor` green.

### 2. Use the session name wherever a _new_ turn is named or attached

- `src/sase/axe/run_agent_exec_pipe_staged.py`: `allocate_agent_session_child_suffix`,
  `successor_name`, the `AgentSessionAttachDirective(parent=…)`, and the record's
  `"workflow_name"`.
- `src/sase/axe/run_agent_successor_staged_identity.py`: `successor_name`, the attach
  `parent=`, and `"workflow_name"`.
- `src/sase/axe/run_agent_successor_inprocess.py`: `successor_name`, the
  `workflow_name=` passed to `create_followup_artifacts`, and the step-2
  `promote_fn(...)` base name. Verify with a test that promoting an existing member with
  its session name is a no-op: the name stays `1mx--code` and the session stays `1mx`.
- `src/sase/axe/_run_agent_successor_shared.py::resolved_suffix`: allocate against the
  session name.

Leave identity-of-_this_-turn uses of `ctx.agent_name` alone: `piped_from`, chat
`agent=`/`metadata_agent=`, bead claims, and launch advisory.

### 3. Use the current-turn helper wherever _this_ turn is named

- `run_agent_exec_plan.py::agent_name_for_suffix` callers that name the current planner
  or question turn: `run_agent_exec_plan.py` (`planner_agent`),
  `run_agent_exec_plan_accept.py` (`source_plan_agent_name`), and
  `run_agent_exec_questions.py` (`agent`, `_q_agent`). Callers that pass an explicit
  non-current suffix should compose on the session name.
- `run_agent_exec_finalize_chat.py::final_done_agent_name` for `agent_step > 1`: compose
  on the session name.
- `src/sase/plan_gate_turn/create.py::_shell_context_inputs`: `source_plan_agent_name`
  must be the real planner name (`1mx--plan1`, not `1mx--plan1--plan`). Lane derivation
  already prefers `agent_session_value(source_meta)`; keep that.
- `src/sase/plan_gate_turn/followup.py::_rebuild_exec_inputs` rebuilds a ctx whose
  `agent_name` is `plan_gate_turn_agent_name`, which can be `1mq--1`, plus
  `agent_meta = plan_gate_turn_agent_meta`. Confirm that this meta carries
  `agent_session`, so the helpers resolve the session. If it does not, set it from the
  gate's own `agent_session_value(meta)`.

Grep `src/sase` for any other `plan_chain_agent_name(ctx.agent_name` or
`parent=ctx.agent_name` left over, and route them through the helpers.

### 4. Clearer resolver error (`member_hint`)

> [!decision] member_hint In
> `_agent_session_attach_candidates.resolution_error_message`, handle the `absent` case
> when the snapshot holds a record whose name matches `directive.parent` (use
> `current_owner_agent_name_lookup_candidates`) and whose `agent_meta.agent_session`
> differs from it. Say that the agent is a member of session `<session>` and suggest
> `session=<session>`. Pass the snapshot records (or the matched session) from
> `resolve_agent_session_attach_plan`; do not rescan.

> [!decision] member_hint = no Skip this section and keep the current wording.

## Tests

- **Unit, helpers**: every row of the table above, plus `ctx.agent_name=None`.
- **Unit, staged pipe** (extend `tests/test_questions_pipe_staged_adoption.py` or
  `tests/_staged_handoff_adoption.py`). Call `prepare_staged_pipe_successor` with
  `ctx.agent_name="acme--code"`, `agent_meta={"agent_session": "acme", ...}`, and
  `name_token="plan1"`, plus an injected snapshot holding root `acme--plan`
  (`parent_timestamp=None`) and member `acme--code` (`parent_timestamp` set). Expect
  successor `acme--plan1`, `attach_plan.parent_base == "acme"`,
  `workflow_name == "acme"`, and no exception. Repeat without a name token and expect
  the next numeric `acme--<n>`.
- **Unit, staged identity**: `build_staged_successor_identity` from the same member ctx
  names `acme--<n>`, not `acme--code--<n>`.
- **Unit, plan gate**: `_shell_context_inputs` for a member planner launched as
  `acme--plan1` records `source_plan_agent_name == "acme--plan1"`.
- **E2E, fakey** (`tests/fakey/test_pipe_e2e.py`), modeled on
  `test_numbered_clan_member_pipes_to_its_own_successor`. Seed a root `fakey-e2e--plan`
  artifact, launch the harness as member `fakey-e2e--code` with
  `agent_session: fakey-e2e`, and pipe with `--name plan1`. Assert the run succeeds; the
  successor is `fakey-e2e--plan1` with `agent_session == "fakey-e2e"` and
  `piped_from == "fakey-e2e--code"`; and the parent stays named `fakey-e2e--code` in
  session `fakey-e2e`, not re-promoted.
- **Regression**: the existing pipe, clan-member, escalation, and plan-gate suites stay
  green (`tests/fakey/test_pipe_e2e.py`,
  `tests/test_escalation_adoption_clan_member.py`,
  `tests/test_dynamic_agent_session_attach_resolution.py`,
  `tests/test_axe_run_agent_exec_plan_gate_turn.py`, `tests/test_plan_chain_roles.py`).
- **Resolver hint** (only when `member_hint` is on): `absent` for `1mx--code`, with a
  member record in the snapshot, mentions `session=1mx`.

Follow the repo's lint and test note before finishing.

## Out of scope

- No `sase-core` change. The root-only resolver contract stays.
- Do not relaunch or repair the stalled `^bob` chain or the failed `1mx--code` run. That
  is the user's call once this fix is installed; the staged P1 prompt is preserved in
  the failed run's `.sase_handoff_staged.json`.
- Historical artifacts with doubled names (such as `bob-cli-87.12--3--plan`) are left as
  is.
