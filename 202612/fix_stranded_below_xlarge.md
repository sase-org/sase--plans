---
tier: tale
title: Below-floor turns never strand a bead unescalated
goal:
  A plan-to-code session whose below-floor coder strands its bead gets one at-floor
  recovery, because SASE judges the real final turn.
size: medium
decisions:
  strand_default_on:
    ask:
      Should stranded-work recovery be on by default (escalation.strand_chop_enabled
      defaults to true)?
    choices:
      flip:
        Fresh installs escalate below-floor strands without a config edit; the switch
        stays
      keep:
        Default stays false; the invariant holds only where a config enables it (athena,
        apollo do)
    default: flip
    why:
      The invariant should hold out of the box; the rollout cutoff keeps old backlogs
      unswept
    answer: flip
  memory_decisions:
    ask:
      Add decision below-floor-strands-escalate and mark escalation-floors
      superseded-in-part by it?
    memory:
      - decisions
    default: true
    requested:
      Can you help me complete the work associated with the ^fix-stranded-lt-xlarge task
      in the ~/bob/sase.md file?
    answer: true
proposed_by: bbugyi200.athena.1nd
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-16 20:16:33
status: wip
---

# Fix: below-`@xlarge` turns must never strand a bead unescalated

## Goal

A bead must never stay stranded for a human because of an agent turn below the strand
floor (`escalation.floors.strand`, default `@xlarge`), unless a stated exception
applies. Today a plan→code session can strand a bead after an `@medium` coder, and SASE
skips both automatic recovery and the manual **Escalate** action with
`at_or_above_floor`, because it judges the planner instead of the coder.

## Root cause (verified on `sase-1zk.8`, 2026-12-16)

1. When a session chain ends, `finalize_loop` writes the final member's done marker to
   the session root's artifact dir too (`_root_done_marker` in
   `src/sase/axe/run_agent_exec_finalize.py`). The copy keeps the exact `finished_at`,
   so the root (the planner turn) and the final member (the coder) tie on `ended_at`.
2. The sase-core stranded-work reducer orders members by `ended_at` (falling back to
   `started_at`), then by **name** (`crates/sase_core/src/stranded_work/classify.rs`:
   `newest_member`, `newest_agent_member`, `bead_owner`). `…--plan` sorts after
   `…--code`, so the planner becomes `last_turn` / `last_turn_artifact_dir`.
3. The Python facts builder duplicates the same tie-break when it picks which member's
   finalizer bead action to read (`attach_declared_bead_action` in
   `src/sase/bead/_stranded_facts_beads.py`, also called from
   `src/sase/bead/zombie.py`). It reads the planner's submission, so the cause becomes
   `unclosed` instead of `kept`.
4. Strand eligibility (`strand_escalation_eligible` in sase-core) and the manual path
   (`plan_manual_strand_escalation` in `src/sase/agent/strand_escalation_manual.py`)
   rank the model in `last_turn_artifact_dir`. The planner ran
   `codex/gpt-6.3-astra@xhigh`, which ranks `@xlarge`, so both return
   `at_or_above_floor`. Moving the planner's finish time back by 1 ms makes the coder
   the last turn, and the result becomes `kept` and eligible.

Governing decisions: `decisions:escalation-floors` (strand recovery policy),
`decisions:rust-core-required` (the ordering rule lives in sase-core with no Python
re-implementation), `decisions:host-owned-completion` and
`decisions:handoffs-end-through-host-completion` (one declaration commits both repos;
the host writes the `sase-core-revision.txt` pin), `decisions:check-full-is-explicit`
and `decisions:guarded-recipes` (verification commands), and
`decisions:global-install-is-human-only` (the reinstall is proposed, not run).

## Design

**One ordering rule, in Rust.** "Last turn" means the member with the greatest recency
(`ended_at`, else `started_at`). On a tie, the member that **started later** wins. Only
then does the name decide, and only for determinism. The session root always starts
before its successors, so a mirrored root can never outrank the member it mirrors,
whatever the names. New records and records already on disk both follow the rule without
any marker migration.

**Python only gathers facts.** Python stops choosing a "newest" member. It attaches each
agent member's own finalizer bead action, and Rust's single ordering rule decides which
one counts. This removes the duplicated tie-break, which had drifted in the same wrong
direction.

Explicit mirror provenance on the root done marker and a cap on recovery bursts are out
of scope. The tie-break already covers legacy records, the regression test below pins
the mirror shape, and the chop submits at most one recovery per 60 s pass.

## Steps

### 1. sase-core: a single member-ordering comparator

Open the linked repo with `sase repo open sase-core -r "<why>"` and work in the printed
path. Read its `AGENTS.md` first.

- In `crates/sase_core/src/stranded_work/classify.rs`, add one private comparator, for
  example `fn cmp_member_recency(left, right) -> Ordering`. It compares
  `member_recency`, then `started_at` (missing sorts first, so use `NEG_INFINITY`, via
  `total_cmp`), then `name`. Route `newest_member`, `newest_agent_member` and
  `bead_owner` through it. Update the doc comments to state the rule and the reason: a
  session root mirrors its final member's done marker, so ties on `ended_at` are
  expected and the later-started member is the real last turn.
- Do not change the wire or the schema version. The input fields are unchanged.
- Tests in `crates/sase_core/src/stranded_work/tests.rs`:
  - **Root-mirror tie, kept.** Bead `x.8` has two agent members: `x.8--plan` (started
    T0, ended T2, `declared_bead_action: None`) and `x.8--code` (started T1 > T0, ended
    T2, `declared_bead_action: "keep"`). Expect `state: stranded`, `reason: kept`,
    `last_turn == "x.8--code"`, and `last_turn_artifact_dir` equal to the coder's dir.
    Name the test so it reads as the invariant, for example
    `session_root_mirror_never_outranks_its_final_member`.
  - The same test with input order shuffled, so the result does not depend on order.
  - **Unclosed variant.** The coder has no declared action. Expect `unclosed`, and the
    last turn is still the coder.
  - **Owner tie.** Two live owners tie on recency. The later-started one is the reported
    `owner`.
  - **Name still breaks a full tie.** Equal `ended_at` and `started_at`. The existing
    name rule applies.
- If the escalation-incident tests in
  `crates/sase_core_py/src/escalation_incident/tests.rs` or
  `crates/sase_core_py/src/stranded_work/tests.rs` hard-code the old tie result, update
  them to the new rule. Never weaken an assertion to get a green run.
- Verify with `sase tool run check` in sase-core (the guarded `just check`). Use an
  explicit tool timeout of at least 10 minutes. Use a `fix:` Conventional Commit
  subject. The change is not breaking.

### 2. sase: stop selecting a newest member in Python

- In `src/sase/bead/_stranded_facts_beads.py`, replace the selection in
  `attach_declared_bead_action(members)` with a loop. For every member whose
  `turn_kind == "agent"` and whose `artifact_dir` is non-empty, set
  `member["declared_bead_action"] = _declared_bead_action(artifact_dir)`. Keep the
  function name and signature, because `src/sase/bead/zombie.py` calls it. Rewrite the
  docstring to say Rust picks which member counts.
- Check `zombie.py` and its Rust consumer. Confirm that nothing relied on non-newest
  members carrying `None`. Search for `declared_bead_action` in both repos.
- Tests in `tests/test_stranded_collector.py`, plus a new focused module if that file is
  near the `toobig` limit:
  - Both agent members of a two-member session get their own declared action.
  - **End-to-end invariant regression, crossing the boundary.** Build a root (planner)
    artifact dir and a member (coder) artifact dir. Write the coder's done marker, then
    write the root's marker with the real `_root_done_marker(...)` helper, so the test
    breaks if the mirror shape changes. The root meta starts earlier, and the root has
    the alphabetically later name. Write the coder's finalizer submission with `keep`,
    and no bead action for the planner. Run `collect_stranded_work_input` and then the
    real `reduce_stranded_work` binding. Assert that the verdict's `last_turn` is the
    coder and the reason is `kept`.
  - **Eligibility follows.** In the existing strand-eligibility tests
    (`tests/test_axe_chop_escalation_strand.py`), add a case where the planner's meta
    ranks `@xlarge` and the coder's meta ranks `@medium`. The verdict from the step
    above must evaluate `eligible: true`, not `at_or_above_floor`. Mirror the existing
    helpers' setup of alias candidates and model facts.
  - Add a matching manual-path case for `plan_manual_strand_escalation`: no
    `AT_OR_ABOVE_FLOOR_REASON` when the coder is below the floor.
- The root-mirror write in `run_agent_exec_finalize.py` stays as it is. The display
  surfaces rely on it.

### 3. Config default (decision `strand_default_on`)

> [!decision] strand_default_on = flip Set `strand_chop_enabled: true` in
> `src/sase/default_config.yml`, set the schema `default` to `true` in
> `src/sase/config/sase.schema.json`, and change the loader fallback and dataclass
> default in `src/sase/config/escalation.py` (both currently `False`; an invalid value
> still falls back to the new default). Change the "ships disabled" assertion in
> `tests/test_escalation_config.py` to expect `True`. Keep the tests that set the value
> explicitly. Regenerate `docs/reference/config/agents.md` with `just fix` (it is
> generated from the schema and YAML). Update the comment above the `escalation:` block
> so it no longer implies strand recovery is opt-in.

> [!decision] strand_default_on = keep Make no config, schema, or doc changes.

### 4. Decision memory (decision `memory_decisions`)

Follow `/sase_memory_write` (edit and republish). Edit only these two strands in the
`decisions` web.

> [!decision] memory_decisions

- **New record.** Create `sase/memory/decisions/below-floor-strands-escalate.md`. Use
  the same shape as its siblings (`keyword`, `aliases`, `summary`, and `metadata:` with
  `status: accepted` and `decided: <landing date>`), then **Claim / Why / Cost / Reopens
  when**. Content:
  - **Claim.** No agent turn below the strand floor (default `@xlarge`) leaves a bead
    stranded for a human without one at-floor recovery attempt. "The turn that stranded"
    is the actual final agent turn of the session. It is chosen by one sase-core
    ordering: `ended_at`, then the later `started_at`, then name. A session root's
    mirrored done marker never outranks the member it mirrors. Python gathers per-member
    facts and never re-implements that choice. Under `flip`, strand recovery is on by
    default. The `kept` and `unclosed` causes escalate. The only exits are stated,
    recorded fail-opens or exemptions: pinned typed models; crash and host causes
    (`lost`, `failed`, `followup_failed`, `close_failed`, `child_landed`), which
    auto-restart or host completion own; human stops, kills and hijacks; strands before
    the rollout cutoff; missing last-turn artifacts; and an `@xlarge` successor that
    strands again.
  - **Why.** The `sase-1zk.8` incident, briefly: a name tie-break picked the mirrored
    planner and blocked both the chop and manual Escalate. Rejected alternatives: a
    Python-side tie-break (it duplicated and drifted), and re-stamping or dropping the
    root's mirrored `finished_at` (display surfaces depend on it, and legacy records
    would still tie).
  - **Cost.** Every member read now includes a finalizer-submission read. With `flip`,
    fresh installs launch `@xlarge` successors without opting in.
  - **Reopens when.** Session roots stop mirroring their final member, or the
    `escalation-floors` reopen condition fires.
  - Link `[[decisions/escalation-floors]]` from the body.
  - Under `keep`, drop the default-on clause and say the invariant holds wherever
    `strand_chop_enabled` is on.
- **Supersession mark.** In `sase/memory/decisions/escalation-floors.md`, add
  `metadata.status: superseded-in-part` and
  `superseded_by: decisions/below-floor-strands-escalate`, keeping any existing
  metadata. Add a short `> _Superseded in part:_ …` callout at the top that names the
  retired clause ("An eligible kept or unclosed strand may receive one recovery
  attempt") and back-links `[[decisions/below-floor-strands-escalate]]`. Do not reword
  the accepted body. Model the change on `decisions/gates-never-block.md`.
- Run `sase memory init` to regenerate `AGENTS.md`, the provider shims and the roster.

### 5. Verify and hand off

- Run `just fmt`, then `sase tool run check` in sase. Use a prepared-completion monitor
  if it will not fit inline. Run `sase tool run check` in sase-core as well, if step 1
  has not already passed. Do not run `just check-full`.
- Commit both repos through one declaration. The host commits sase-core first and writes
  the pushed SHA into `sase-core-revision.txt`.
- The running host only gets the fix after a global reinstall. Propose `just install`
  through `/sase_gate` (per `decisions:global-install-is-human-only`) instead of running
  it.

## Acceptance

- The sase-core and Python tests above pass, including the end-to-end case built with
  `_root_done_marker`.
- For a plan→code session whose root mirrors the coder's `finished_at`, the reducer
  reports the coder as `last_turn`, with cause `kept` when the coder declared `keep`.
  Both the chop's eligibility and the manual **Escalate** plan treat it as below the
  floor.
- No Python code picks a newest stranded-work member on its own.
- Under the accepted `memory_decisions`, the new decision record exists, the
  `escalation-floors` record carries the superseded-in-part mark, and the regenerated
  `AGENTS.md` is committed.

## Rollout note

After the reinstall, strands since each project's rollout cutoff that were wrongly
skipped as `at_or_above_floor` will be evaluated again. Those with no ledger incident
will escalate, at most one per 60 s pass. This is expected, and the final report should
say so.
