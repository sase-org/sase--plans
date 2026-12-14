---
tier: tale
size: small
title: Let numbered epic phase agents hand off and escalate
goal:
  A below-floor question from an agent such as bob-cli-xt.8 reaches an @xlarge successor
  instead of the user.
decisions:
  enable_strand_recovery:
    ask: Should this also turn on automatic recovery of newly stranded beads on athena?
    choices:
      later: Stranded beads keep waiting for you until you turn recovery on yourself
      now:
        Each new below-floor strand starts one @xlarge agent unasked; the backlog is
        untouched
    default: later
    why:
      No live escalation has succeeded yet, and turning it on spends @xlarge runs
      automatically
    answer: later
proposed_by: bbugyi200.athena.1ml
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 08:13:37
status: wip
---

# Let numbered epic phase agents hand off and escalate

## Context

The Bob task `^xlarge-qs-only` asks whether a non-`@xlarge` agent asked a question last
night. One did. At 2026-12-13 23:47 EST, the `@medium` phase agent `bob-cli-xt.8` asked
to force-overwrite a deployed plugin build.

Escalation did trigger. The host reserved an incident from `@medium` to `@xlarge` and
staged the `--esc` successor. Creating that successor then failed with
`pipe successor name differs from the host attach identity`, so the question fell open
to the user, as `decisions:escalation-floors` requires. It is the only incident in
athena's ledger, so no escalation has succeeded live on that machine.

### Root cause

`_split_agent_session_name` in `src/sase/plan_chain.py` still accepts a retired spelling
in which `<agent>.<N>` (N of 2 or more) means feedback round N of `<agent>`. Epic phase
agents and other clan members use that same shape as their real name.

- `agent_session_base("bob-cli-xt.8")` returns `bob-cli-xt`.
- The runner names the successor `bob-cli-xt.8--esc`.
- `resolve_agent_session_attach_plan` names it `bob-cli-xt--esc`, and the identity check
  rejects the mismatch.

This affects the first handoff of any agent whose name ends in `.2` or higher, before it
has `agent_session` metadata. `.1` and `.land` work. Two related cases have the same
cause:

- Ordinary `sase pipe` handoffs fail the same way. `%i(<suffix>, session=<epic>.<N>)`
  launches, which strand recovery uses, get the wrong session name with no error.
- Clan members named `<clan>.plan`, such as `research.6h.plan`, also fail, because
  `.plan`, `.code`, `.epic`, and `.commit` are retired suffix spellings too.

### Evidence

- The Rust core does not accept `.<N>`. `LEGACY_DOTTED_SUFFIXES` in
  `agent_scan/index/lookup_identity.rs` lists only `.plan`, `.code`, `.epic`, and
  `.commit`, so this change brings Python in line with the core.
- Athena's index holds about 3,700 agents with dotted-number names. None has a `.<N>` or
  `-<N>` role suffix, so no stored record there needs the old reading.
- A throwaway end-to-end run with a fake provider reproduced the exact error for a `.8`
  agent and passed for `.1`. Restricting the parser made both pass.
- With that parser change, 10,538 related tests passed and one failed. The failure is a
  test that pins the old reading; it is covered below.
- Commit `6f027ae6b4` fixed the same misreading in August, but only for epic-launch
  monitors.

Existing tests missed this because the staged-pipe tests replace the attach resolver
with a stub, and the clan attach test uses a non-numeric name (`research.worker`).

## Changes

### 1. Stop reading `.<N>` as a session suffix

In `_split_agent_session_name` (`src/sase/plan_chain.py`), accept a dotted suffix only
when it is in `_LEGACY_DOTTED_SUFFIX_MAP`. Leave `--<suffix>` parsing and the opt-in
`include_legacy_dash` form unchanged.

Do not change `canonical_plan_chain_suffix(".2")`. It reads an explicit `role_suffix`
value, where the old spelling is unambiguous.

### 2. Use clan metadata to settle `.plan`-style names

Add a keyword-only `agent_clan: object = None` parameter to `agent_session_base`. When
it is a non-empty string and the name contains no `--`, return `None`: a clan member's
dotted name is its own name. Without clan metadata, `foo.plan` still resolves to `foo`.

Pass the clan from the metadata already in hand at each place that names a session
during a handoff:

- `agent_session_base_from_record` in
  `src/sase/agent/_agent_session_attach_candidates.py`
- `build_agent_session_attach_sibling_from_spawn` in
  `src/sase/agent/_agent_session_attach_launch.py` (decode the clan plan before
  computing the base)
- `_exec_ctx_for_origin` in `src/sase/agent/_escalation_publish_runner.py`
- the question chain-parent lookup in `src/sase/agent/_staged_handoff_approval.py`
- the question lane in `src/sase/axe/run_agent_exec_questions.py`
- `_plan_lane` in `src/sase/plan_gate_turn/create.py`

Leave the other callers alone. Change 1 already corrects them for numbered names.

### 3. Tests

- `tests/test_plan_chain_roles.py`: `agent_session_base` returns `None` for
  `sase-1x4.7`, `sase-1x4.11.3`, and `epic.12`; `foo.plan` still gives `foo`;
  `research.6h.plan` with a clan gives `None`; `bob-cli-xt.8--plan` gives
  `bob-cli-xt.8`, with and without a clan.
- `tests/test_dynamic_agent_session_attach_resolution.py`: extend the clan-identity test
  over `.2`, `.8`, `.11.3`, and `.plan` members. Assert the parent base, the new member
  name, and the renamed parent. Cover an in-batch sibling too.
- An escalation adoption test that uses the **real** attach resolver: a `@medium` clan
  member named `<epic>.8` stages a question and adoption creates `<epic>.8--esc`. The
  incident ends `launched` and no human gate is published. Build on
  `tests/test_escalation_adoption_crashes.py`, without its resolver stub.
- `tests/fakey/test_pipe_e2e.py`: add one end-to-end pipe from a `.8` clan member.
  `FakeyRetryHarness.context` hardcodes the agent name, so give the harness an optional
  name.
- `tests/test_bead/test_epic_launch_monitor.py`:
  `test_start_epic_launch_monitor_parses_name_when_group_metadata_is_absent` pins
  `sase-m6.6` to lane `sase-m6`. Expect `sase-m6.6`, and add a `sase-m6.6--plan` case
  that also gives `sase-m6.6`, so name parsing stays covered.

### 4. Strand recovery setting

> [!decision] enable_strand_recovery = later Change no configuration.

> [!decision] enable_strand_recovery = now Open the linked `chezmoi` repo with
> `/sase_repo` and set `escalation.strand_chop_enabled: true` in athena's machine
> overlay (`sase_athena.yml`). Keep the shipped default `false`. The first pass records
> a per-project cutoff, so only beads stranded after that are eligible.

## Verification

1. Run the test files above, then `sase tool run check`.
2. Confirm that the new adoption and end-to-end tests fail when change 1 is reverted.
3. Report that live confirmation is still pending. The fix reaches running agents only
   after SASE is updated. The next below-floor question from a numbered phase agent
   should then show an `--esc` member in the Agents tab.

## Out of scope

- **Consent questions still reach the user.** An `@xlarge` successor must re-ask before
  anything destructive, so last night's overwrite question would probably still have
  arrived, but from the `@xlarge` agent.
- **Failing open stays.** If escalation cannot launch, the user still gets the question.
- Bead `sase-1xd` (a withheld question is lost when creating its gate fails once) is a
  separate, already filed bug.
