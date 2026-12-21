---
tier: tale
title: Bob dispatch waits for strand recovery before calling an agent failed
goal:
  A dispatched agent whose work SASE is still recovering never posts a failure toast or
  a Failed card, and a real failure says what failed instead of "Launch of X failed".
size: medium
decisions:
  correct_failed_cards:
    ask:
      Should harvest also correct a card that is already Failed once its bead closes
      with a return?
    choices:
      correct: Wrongly failed cards (bob-cli-11z, dev-1g) move to Review on their own
      leave:
        Only new requests benefit; wrong cards stay Failed until you Drop or Redo them
    default: correct
    why: bob-cli-11z finished with a return hours ago and its card still says Failed
    answer: correct
proposed_by: bbugyi200.athena.sase-22a
proposed_with: claude/opus
bead: sase-22a
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 16:17:12
status: wip
---

- **BEAD:**
  [sase-22a](https://github.com/sase-org/sase--beads/blob/main/pages/sase-22a/README.md)

# Bob dispatch waits for strand recovery before calling an agent failed

Task bead: `sase-22a`. Governing decisions: `decisions:below-floor-strands-escalate`,
`decisions:escalation-floors`, `decisions:rust-core-required`.

## What happened

The toast "Launch of dev-1g failed" came from sase-bob's harvest (sender
`bob-dispatch`), not from SASE's launcher. All times are EST on 2026-12-21.

| Time     | Event                                                                                                     |
| -------- | --------------------------------------------------------------------------------------------------------- |
| 14:40    | dev-1g launches. Plan, review and gate turns all succeed.                                                 |
| 15:45:29 | `dev-1g--code` completes with 2 commits. It keeps its bead open for rollout checks and records no return. |
| 15:45:48 | Harvest sees `settled` with no return. It writes ledger `failed`, a Failed card, and the toast.           |
| 15:48:04 | SASE's `escalation_chop` job reserves strand recovery for the bead.                                       |
| 15:48:09 | The successor turn `dev-1g--esc_7c7d4920` launches and carries on with the work.                          |

There are three defects:

1. **Wrong words.** Three places in `harvest.py` title every failure
   `Launch of <bead> failed`. By then the launch has already been proven.
2. **Too early.** `decisions:below-floor-strands-escalate` promises one recovery turn
   for a below-floor `kept` or `unclosed` strand. Harvest ignores that promise and
   settles within one 60-second tick. The recovery job waits out a 120-second grace
   first, so harvest wins this race every time.
3. **Permanent.** Ledger `failed` is terminal and harvest skips terminal rows, so the
   successor's real result never reaches the card. `bob-cli-11z` proves it: marked
   Failed at 12:51, recovered at 12:59, closed `done` with a return at 14:11, and still
   Failed.

A fixed delay is not enough. The gap was about 2.5 minutes for dev-1g and 8.5 minutes
for bob-cli-11z, because the recovery job submits at most one launch per pass.

SASE already knows the answer. Replaying dev-1g's real artifacts through the existing
`strand_escalation_eligible` policy gives `settle_grace` at 19 seconds, `eligible` at
140 seconds, and `episode_already_ledgered` once the incident exists. sase-bob never
asks.

## Design

SASE publishes one new fact, "is recovery still owed for this session's bead?", and
sase-bob holds its failure verdict while the answer is yes.

### 1. sase-core: classify recovery next to eligibility

In `crates/sase_core/src/escalation_incident/`, add an additive `recovery` string to
`StrandEligibilityResultWire`, set by `strand_escalation_eligible`:

| Result                                                                       | `recovery` |
| ---------------------------------------------------------------------------- | ---------- |
| eligible, or skip `settle_grace`                                             | `pending`  |
| skip `live_owner`, `monitor`, `gate`, `staged_handoff`, `recovery_in_flight` | `active`   |
| skip `auto_restart` while the `recovery_in_flight` fact is true              | `active`   |
| skip `episode_already_ledgered`, incident `reserved` or `launched`           | `active`   |
| skip because the stranded-work state is `unknown`                            | `unknown`  |
| every other skip, including a ledgered incident in a terminal state          | `none`     |

Existing fields, skip reasons and the schema version stay as they are. The incident
state is already on `EscalationLedgerEntryWire`, so no new input is needed. An
`auto_restart` claim without recovery in flight must be `none`: that marker outlives a
finished recovery and would otherwise hold a card for no reason.

### 2. sase: put the answer on `HostCompletion`

- Add `recovery: Literal["pending", "active", "none", "unknown"] | None = None` to
  `HostCompletion` in `src/sase/agent/host_completion.py`. Extending the existing
  exported dataclass avoids a new public symbol, and so avoids a cross-repo Symvision
  race.
- Fill it only for verdicts `settled` and `failed`, and only when the latest turn's
  `agent_meta.json` names a `bead_id`. Do the same for the lead and linker in
  `lookup_research_clan`.
- Put the gathering in a focused helper beside `escalation_strand_facts.py`:
  `collect_stranded_work_input(project, bead_ids=[bead_id])`, `reduce_stranded_work`,
  then `strand_eligibility`. A bead with no verdict (closed) is `none`.
- Demote `pending` to `none` when nothing will act on it: `strand_chop_enabled` is
  false, or `escalation_decision` yields no concrete model. Share that second check with
  `reserve_and_launch` instead of copying it.
- Read the project's rollout cutoff with a new read-only accessor in
  `escalation_ledger.py`. Never arm it from here. A missing cutoff uses `now`, as the
  job does.
- Any exception gives `unknown`. It must never change `verdict`.
- Document the field in `docs/reference/agents/host-completion.md`.

`sase-core-revision.txt` needs no hand edit. One declaration that commits both repos
gets the pin from the host.

### 3. sase-bob: hold, then settle honestly

**Adapter.** Copy `recovery` onto `HostCompletionRecord` in `sase_api.py`. A sase
without the field gives `None`, which keeps today's behavior, so no dependency bump is
needed.

**Hold.** In `harvest.py`, before writing `failed` with reason `ended without a return`
or `run failed`, check recovery. This covers the plan, direct and research paths, so put
it in one helper used by `_write_plan_note` and `_map_research`.

- `pending`, `active` or `unknown`: write the note as `queued`, leave the ledger
  `launched`, and post nothing. Later ticks show Running once the successor is live.
- `none` or `None`: settle as today.
- Stop holding 30 minutes after `ended_at`, matching the bounded fallback launch proofs
  already use. With no `ended_at`, do not hold. A broken recovery job can then delay a
  real failure but never hide it.
- Never hold `finalizer failed`, plan rejections, `epic canceled` or
  `land agent failed`.

**Words.** Replace the three copies of the notification with one helper:

- Title: `<bead> failed: <reason>`, for example `dev-1g failed: ended without a return`.
  The toast shows only the title, so the reason has to be in it.
- Detail: one line pointing at the bead and its Agent Card.
- Keep the `launch_failed:<request>` dedupe key. It is internal, and changing it could
  repeat old alerts.
- `Launch of <bead> was unproven` stays, because that one really is about a launch.

> [!decision] correct_failed_cards = correct
>
> **Late correction.** Let harvest revisit a `failed` row when all of these hold: its
> reason is `ended without a return` or `run failed`, it failed within the last 7 days,
> it is the newest generation for its anchor, and its note was not dropped. Read the
> bead first. Only when it is closed `done` with a return, or has a `declined` return,
> look up the host verdict and settle through the normal path to Review, Review · thin
> or Declined.
>
> Add `failed` to `review`, `review_thin` and `declined` in `REQUEST_FLOW`. Bob already
> allows one terminal state to follow another, and it refuses a move back to an active
> one, so a corrected card goes straight from Failed to its result and never shows
> Running. Corrections post nothing. This repairs bob-cli-11z on the first tick after
> deploy, and dev-1g once its successor closes the bead with a return.

> [!decision] correct_failed_cards = leave
>
> Skip the late correction. `failed` stays terminal, and `REQUEST_FLOW` is unchanged.

**Docs.** Update the enforced-generation table, the notifications paragraph and the
ledger states in `docs/dispatch.md`.

## Tests

- **sase-core:** one case per row of the recovery table, including `auto_restart` with
  and without recovery in flight, and a ledgered incident in each state.
- **sase:** extend `tests/test_host_completion.py`. Cover the dev-1g sequence (grace,
  then eligible, then reserved, then successor live), recovery disabled, no concrete
  model, a successor that strands again (`none`), a closed bead, a collector exception
  (`unknown`, verdict unchanged), and that lookup never writes the escalation ledger.
- **sase-bob:** extend `tests/test_harvest.py` for plan, direct and research requests.
  - Settled with recovery `pending`: note `queued`, ledger `launched`, no notification.
    Then running, then closed with a return: Review, still no notification.
  - Recovery `none`: Failed with exactly one notification and the new title.
  - Recovery still `pending` after 30 minutes: Failed.
  - No `recovery` field: same result as today.
  - `finalizer failed` is never held.
  - With `correct`: a failed row is corrected once and silently. Rows that are
    superseded, dropped, older than 7 days or still open are left alone.
  - Update any test that asserts the old title.

Run `just check` through `sase tool run check` in sase and sase-bob, and sase-core's own
check recipe. sase-bob needs `SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH` set to the
matching checkouts to exercise the new field against real sase. Run its `just e2e` suite
if a debug `bob` binary is available; otherwise say it was not run.

## Scope

- No change to when or how SASE recovers strands, and no change to Bob or vault files.
- No feature flag. The new field is additive, and an older sase keeps today's behavior.
- The false toast stops only after Bryan updates the installed sase and sase-bob on
  athena. Global installs are human-only, so say this in the return instead of
  attempting it.

## Close-out

dev-1g's coder left its bead open without a return, which is what exposed this bug. Do
not repeat that here. Once the work is verified, record the return with
`sase bead return sase-22a -o done ...`, then run
`sase bead close sase-22a --note "<what you verified>"`. Do not keep the bead open for
the athena update; put that step in the return's `-v` line.
