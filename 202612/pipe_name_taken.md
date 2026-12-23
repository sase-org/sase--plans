---
tier: tale
title: Number a sase pipe successor when its name is taken
goal:
  A repeated `sase pipe --name TOKEN` in one session gets a free name and keeps its
  requested role, even if the name became unavailable after staging.
size: medium
proposed_by: bbugyi200.apollo.sase-23p--1
proposed_with: codex/gpt-6.3-astra
bead: sase-23p
create_time: 2026-12-22 21:12:16
status: wip
---

- **BEAD:** sase-23p

# Number a `sase pipe` successor when its name is taken

This delivers `sase-23p` by fixing `sase-23n`.

With `sase pipe --name review`, successive reviewers in session `foo` get `foo--review`,
`foo--review_2`, then `foo--review_3`. All keep the role `review`. The command previews
the name. The host checks again after the turn ends and finalizers settle
(`decisions:handoffs-end-through-host-completion`).

## Why number a taken name?

Today `sase pipe` checks the spelling and reserved tokens. It first checks availability
in `prepare_staged_pipe_successor`, after the agent has finished. A collision holds the
handoff when the agent can no longer choose another name.

None of the five held handoffs checked on apollo showed this failure. But
`plan:202612/grill_notes_and_models.md` landed with `handoff_names = allow`. Two
`#grill` reviewers in a row can both choose `review`, and so can a replanner after
feedback.

`sase-23n` suggests refusing a taken name before staging. That leaves a gap if someone
takes the name later. Numbering at adoption covers both cases and lets a macro reuse a
fixed role. SASE already numbers repeat monitors and has a fallback for a taken `--code`
in `resolve_placement`. The underscore fits the grammar for custom roles.

## Implementation

1. **Identify collisions the pipe can fix.** Add an optional `taken_name` to
   `AgentSessionAttachError` in `src/sase/agent/_agent_session_attach_types.py`. In
   `_agent_session_attach_resolution.py`, set it when the requested child name is
   unavailable, including when it is reserved for the original parent (such as `--0`).
   Leave it unset if the parent's own rename fails. Keep existing `reason` values
   because `resolve_placement` relies on `name_taken`.

2. **Share the lookup between the command and the host.** In
   `src/sase/agent/named_successor.py`, try `--TOKEN`, then `--TOKEN_2`, `--TOKEN_3` and
   so on. Skip any suffix reserved by the caller, including the first choice.
   - Call `resolve_agent_session_attach_plan` with `exact_names_only=True` for each
     candidate. Return the first successful plan. Retry only when `taken_name` matches
     that candidate under `current_owner_agent_name_key`. Bound retries and propagate
     other errors unchanged.
   - Pass decimal strings to `render_agent_name_template("--TOKEN_@", ...)`. The
     automatic allocator switches to letters after 9 and produces `--review_-a`, which
     `canonical_plan_chain_suffix` rejects. Reuse the existing Rust-backed renderer and
     identity rules (`decisions:rust-core-required`).

3. **Choose once at adoption.** In `src/sase/axe/run_agent_exec_pipe_staged.py`, use the
   resolver only for a new named successor with a session. Reserve the suffixes in
   `state.saved_chat_paths`. Use the returned plan directly, keeping the host's identity
   check and launch overrides. Save the chosen name and suffix in the successor and
   attach plan, and the same suffix in `loop_state.current_role_suffix`. Set
   `agent_session_role` to the requested token in both the successor and attach plan,
   since the attach resolver would infer `review_2`. Replay and detached recovery reuse
   the saved identity. Leave unnamed pipes and agents without a session unchanged.

   Question, plan and voluntary escalations also stage pipes. If an allowed escalation
   finds `--esc` taken, it gets `--esc_2` with role `esc`. Keep the existing limits and
   fallback rules (`decisions:escalation-floors`).

4. **Preview the name at staging.** In `src/sase/main/pipe_handler.py`, share the name
   and metadata logic from `_session_and_member_suffix` in `run_agent_exec_names.py`.
   Get the project from `project_name_from_artifacts_dir` in `sase.turns.settlement`.
   Show the expected name, for example `foo--review_2 (foo--review is taken)`. Keep the
   requested token in the staged payload and JSON `name`. Add JSON `successor` for the
   full expected name. If the preview is unavailable, still stage with today's
   placeholder and a `null` JSON successor. The preview reserves nothing.

5. **Reserve `gate`** in `_RESERVED_PIPE_NAME_TOKENS` so `--name gate` cannot make an
   ordinary pipe look like a gate turn. Update `src/sase/main/parser_pipe.py`, the role
   table and pipe text in `docs/reference/agents/agent-sessions.md`, and the `--name`
   bullet in `src/sase/macros/skills/sase_handoff.md`. Regenerate
   `docs/reference/cli/pipe.md` with `just fix`. Deploy skills only after landing.

## Tests

- In `tests/fakey/test_pipe_e2e.py`, reproduce the failure before the fix. Have two
  consecutive turns each pipe with `--name review`. Verify both handoffs are adopted as
  `--review` and `--review_2`, both with role `review`.
- Use a real artifact tree as in `test_dynamic_agent_session_attach_exact.py`. Cover a
  free name, occupied and locally reserved names, `_3`, `_9` to `_10`, and `--0`
  reserved for the parent. A missing parent or blocked parent rename must fail without
  retries.
- In `tests/main/test_pipe_handler.py`, check text, JSON and the unchanged staged token
  for free and taken names. Cover a plain agent, a `--code` member, an unavailable
  preview and rejection of `gate`.
- In `tests/axe/test_session_member_successor_names.py`, take the previewed name before
  adoption. Verify the saved name, suffix and role agree.
- Extend the crash test in `tests/test_questions_pipe_staged_adoption.py` to replay a
  numbered child after creation but before the adoption receipt. Check the same launch
  ID and a single child. Check detached delivery keeps its role.
- In `tests/test_escalation_adoption_clan_member.py`, occupy `--esc` and verify the
  incident records `--esc_2` with no fallback to a human.

Run `just fix`, then `sase tool run check` (`decisions:guarded-recipes`,
`decisions:check-full-is-explicit`).

## Finish

After verification, set `plan_ref` to this plan's archived ref and record the return.

```bash
sase bead return sase-23p -o done \
  -s 'sase pipe --name now numbers a taken name and keeps the requested role.' \
  -v 'After updating sase, have two successive turns each pipe with --name review in a new session. Expect <session>--review and <session>--review_2.' \
  -e "$plan_ref"
```

Close `sase-23n` with a note explaining the numbering and what passed. Then run
`sase bead close sase-23p --note "<what you verified>"` and finish through `/sase_final`
(`decisions:host-owned-completion`).
