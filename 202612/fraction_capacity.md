---
tier: tale
title: Accept fractions such as 3/4 as a %queue capacity
goal:
  A fraction such as 3/4 or 20/32 works as a %queue capacity wherever 0.75x works today,
  resolves exactly on every machine, and reads clearly in the TUI, the CLI, and the
  docs.
size: medium
decisions:
  memory_macros:
    ask: Should sase/memory/macros.md also describe the fraction form?
    default: true
    memory:
      - macros.md
    corrects:
      Capacity is either a positive integer `N` or an `<M>x` multiplier of the live
    answer: true
proposed_by: bbugyi200.athena.sase-29i--review
proposed_with: codex/gpt-6.3-astra
bead: sase-29i
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 20:10:02
status: wip
---

- **BEAD:**
  [sase-29i](https://github.com/sase-org/sase--beads/blob/main/pages/sase-29i/README.md)

# Accept fractions such as 3/4 as a %queue capacity

Work for bead `sase-29i`.

## What Bryan gets

`%queue` takes a third kind of capacity: a fraction of the machine's limit. It works
wherever `<M>x` works today.

| You write                     | athena (limit 32) | apollo (limit 20) | hypnos (limit 4) | Shown on athena |
| ----------------------------- | ----------------- | ----------------- | ---------------- | --------------- |
| `%q(3/4)`, same as `%q:0.75x` | 24                | 15                | 3                | `c0.75x=24`     |
| `%q(20/32)`                   | 20                | 12.5              | 2.5              | `c5/8=20`       |
| `%q:1/3`                      | 10.67             | 6.67              | 1.33             | `c1/3=10.67`    |

**The question in the task.** On apollo, `20/32` comes to 12.5 units, not 12. Capacity
is measured in units that can be fractional, and `0.6x` already gives 19.2 on athena.
Twelve 1-unit agents fit in 12.5, so for ordinary agents the answer is 12.

## Design

1. **Keep the exact share until the final rounding to capacity units.** `20/32` is
   0.625. Rounding the share to `0.63x` would give 20.16 units on athena instead of 20.
   Apply the ratio to the live limit on every poll, then round once to hundredths of a
   unit. The table shows this budget before admission raises it to the agent's weight.
2. **There is still one stored value.** `queue_capacity_multiplier` stays the only field
   and stays a JSON number; `20/32` is stored as `0.625`. The fraction is recovered from
   that number when it is shown or written back into a prompt. This works because no two
   different fractions with parts up to 1000 are close enough to be confused. A
   throwaway prototype recovered about 28,000 fractions correctly, each also nudged by
   two floating-point steps up and down (83,280 checks, no misses).
3. **One spelling per value.** If two decimals are exact, the value reads `<M>x`.
   Otherwise it reads as the reduced fraction. So `3/4` and `0.75x` are the same value
   and look the same everywhere, as the task asks. `20/32` reads back as `5/8`, always
   with its units beside it when the limit is known. The prompt the user wrote is not
   changed.
4. **The rule is short.** Both parts are whole numbers from 1 to 1000, with no spaces.
   Fractions above 1, such as `3/2`, work and turn gold like `1.5x`.
5. **`<M>x` keeps its two-decimal rule.** `0.625x` is still an error, but the message
   now points to `5/8`.

**Rejected: storing the authored text (`20/32`) in a second field.** It would show the
exact spelling, but it needs a new key in every record that carries the multiplier
(about 60 Python files plus the Rust records), and the two values could then disagree.

No feature flag is needed: this adds one accepted spelling and lands complete.

## Part 1: `sase-core`

Shared parsing belongs in the core (`decisions:rust-core-required`). Open the repo with
`/sase_repo` and read its `AGENTS.md` first. Nearly everything is in
`crates/sase_core/src/queue_directive.rs`.

**Parsing**

- Replace `QueueCapacityKind::MultiplierHundredths(u32)` with a ratio (numerator and
  denominator). A decimal multiplier keeps the denominator 100, so today's arithmetic
  gives identical results.
- In `parse_capacity`, handle any value containing `/` before the `x` check. Accept
  exactly two runs of ASCII digits, each worth 1 to 1000.
- Reduce the fraction. If two decimals express it exactly, turn it into hundredths, so
  that `3/4` and `0.75x` give identical results. `32/32` becomes `1x`.

**Reading a stored number back**

- One helper turns an `f64` into a ratio. It tries hundredths first, exactly as now.
  Then it looks for the smallest denominator up to 1000 where `value * d` is within
  `1e-9` of a whole number from 1 to 1000. The tolerance matters: this workspace's
  `serde_json` does not guarantee exact float round trips.
- `queue_capacity_multiplier_is_valid`, `format_queue_capacity_multiplier`,
  `resolve_queue_capacity_multiplier`, and the persisted readers all use that helper.
- In `resolve_queue_capacity_multiplier`, keep the existing hundredths path. For other
  fractions at integer machine limits, round `numerator * limit * 100 / denominator`
  directly to the nearest integer, with ties up, then divide by 100. Use wide arithmetic
  so the intermediate product cannot overflow. Dividing before scaling can turn an exact
  tie into a value just below it. Keep zero and invalid limit handling unchanged. With a
  positive limit, floor the rounded budget at `0.01` so it cannot become zero.

**Errors.** Keep the existing error codes and add `invalid-queue-capacity-fraction`.

| Input                                                | Message says                                                                        |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `many`, `1.5`, `-1`                                  | give units (`20`), a multiplier `<M>x` (`0.6x`), or a fraction of the limit (`3/4`) |
| `0/4`, `3/0`, `3/`, `/4`, `1.5/2`, `3 / 4`, `1/1001` | a fraction is two whole numbers from 1 to 1000 with no spaces, such as `3/4`        |
| `3/4x`                                               | a fraction already scales the limit; drop the `x`                                   |
| `0.625x`                                             | at most two decimal places; write a fraction such as `5/8` for an exact share       |

**Completion and help text** (`crates/sase_core/src/editor/directive/metadata.rs`)

- Add `3/4` after `1.5x` in `WAIT_CAPACITY_BUDGET_SUGGESTIONS`, documented as three
  quarters of this machine's effective `max_running_agents` budget.
- Mention the fraction in the `%queue` description, its argument hint, and the
  `capacity=` keyword description.

**Tests**

- Every form: `%q:3/4`, `%q(3/4)`, `%q(20/32, w=2)`, `%q(capacity=1/3)`.
- `3/4` and `0.75x` collect to equal fields and format identically.
- Round-trip a broad range of fractions through parsing, JSON, formatting, and parsing
  again. For stored values nudged by two floating-point steps, assert the same canonical
  spelling and resolved units. Include `1/3`, `1/1000`, `1000/1`, and `999/1000`.
- The unit values in the table above, the `0.01` floor, and a budget lifted to the
  agent's weight. At limit 20, `41/800` gives exactly 1.025 units before rounding and
  must resolve to 1.03. In binary floating point, `1.025 * 100` is just below 102.5.
- Every row of the error table, and a fraction plus a second capacity is a duplicate.
- A typed launch carries a fraction for an agent and for a `%proc`.
- Some tests use `1.125` as the invalid stored number. It is now the valid `9/8`, so use
  `1.0001` there. The typed text `1.125x` must still fail.
- Update the completion lists and descriptions pinned in the editor, PyO3, and LSP
  tests.

No wire schema or index version changes, because no key or type changes.

## Part 2: `sase`

Most of this repo already formats through the Rust functions, so it needs no change. Fix
the places that inspect the text themselves, and improve the places where people type.

- In **`src/sase/ops/commands/_agent_directive.py`**, route capacity keys and authored
  `A/B` or `<M>x` strings in multiplier keys through
  `validate_queue_capacity_or_multiplier`. In `_capacity_pair_from_payload`, preserve
  the multiplier keys' support for numbers and bare numeric strings validated as stored
  multipliers. For example, `"2"` means `2x` under `capacity_multiplier` and two units
  under `capacity`. Never strip the `x` before validation, since that would let `0.625x`
  bypass the two-decimal rule. Consolidate the repeated fallback error.
- **`.../prompt_panel/_clan_capacity_line.py`**: `label.endswith("x")` decides whether a
  label is a multiplier, so `5/8` would read "5/8 capacity units per member". Test for a
  whole-number label instead and treat the rest as multipliers.
- **Wait modal** (`wait_modal_values.py`, `wait_modal.py`, `wait_modal_completion.py`,
  `_wait_modal.py`):
  - Show the result while the user types. For `20/32`, the preview reads
    `5/8 of this machine's limit (32) = 20 units now`. Pass in the limit the agent row
    already holds (`runner_effective_limit`), so typing reads no files. Without a known
    limit, keep today's sentence.
  - Change the placeholder from `capacity budget` to `20, 0.6x, or 3/4`, matching the
    Time field's list of examples.
  - Put the repeated fallback message in one constant that names all three forms.
  - Keep the correction visible for `3/0`, `3/4x`, and `0.625x`. The modal is 76 columns
    wide and `#capacity-preview` has a one-line height in `styles.tcss`. Use concise
    errors or allow that preview to wrap so the suggested fix stays on screen.
- **Shared sentence**: `sase bead work` already prints
  `0.6x of this machine's limit (32) = 19.2 units now`. Move that wording into
  `src/sase/macro/queue_units.py` and use it for both. Keep importing that module only
  where it is used, because of the TUI's startup import budget.
- **`sase bead work -c/--capacity`**: the shared validator already accepts what the core
  accepts. Update the metavar to `N|Mx|A/B`, the help text, one example, and the CLI
  snapshot. Keep the existing free-text completion hint in
  `src/sase/completion/kinds.py`. JSON output for `20/32` is
  `"capacity_multiplier": 0.625`.
- **Help panel** (`agents_reference_sections.py`): add `c5/8=20`, "5/8 of this machine's
  cap", under the `c0.6x=12` row.
- Correct the docstrings that say the canonical form is always `<M>x`.

**Tests**

- `tests/test_queue_directive.py`: extraction of each form, equality with `0.75x`, the
  round trip through `format_queue_directive`, and the new messages. Replace invalid
  numeric `1.125` fixtures here too and keep rejecting `1.125x` and integer-only form
  submissions of `3/4`.
- `tests/test_queue_capacity_multiplier_edits.py`: modal validation, prefill, preview
  with and without a limit, payload values `"5/8"` and `"20/32"` under both key
  families, bare numeric strings in multiplier keys, rejection of `"0.625x"`, and an
  unrelated wait edit that keeps a fraction budget.
- Persistence: pass both `5/8` and `1/3` through `agent_meta.json`, `waiting.json`, the
  scan, and the compact loaders. Verify the canonical labels survive. For the same
  waiting `5/8` agent, a total load of 13 including its own weight must be blocked at
  limit 20 and admitted at 32 without rewriting the stored multiplier.
- Display: `c5/8=20`, `c5/8` for a row from another machine, gold for `33/32`, the clan
  line, the queue lanes, and the detail pane.
- `sase bead work -c 20/32`: the dry-run summary line, the authored
  `%queue(capacity=5/8)`, and the JSON value.
- Update `tests/test_macro_directive_contract.py` and
  `tests/test_macro_directive_completion_parity.py`. Check that the TUI and LSP offer
  `3/4` for `%q:`, `%q(`, `%queue(`, and `%q(capacity=`. Completing `%q:3/` must yield
  `%q:3/4` without opening file or macro completion.
- Check the two `wait_modal_*` snapshots and the help panel. Inspect changed images and
  verify the live fraction preview and error hints fit in the rendered modal.

**Docs**

- `docs/reference/macros/directive-launch.md` gets the full rule: the range, exactness,
  how a fraction reads back, and the 12.5-unit example.
- Add a short mention or example to `directive-syntax.md`, `runner-slots.md`,
  `config/agents-and-runners.md`, `work-units/bead-work.md`,
  `tui/agents-tab-grouping.md`, and `tui/agent-row-glyphs.md`.
- Add `3/4` to the explicit list of `%q:` suggestions in `integrations/editor.md`.
- Regenerate `directives.md` and `cli/bead.md` with `just fix`; do not edit them by
  hand.

> [!decision] memory_macros In `sase/memory/macros.md`, update the `%queue` table row
> and the capacity paragraph: three forms, the 1 to 1000 range, exact resolution, and
> the one-spelling rule. Rewrite the existing sentences instead of adding new ones, then
> run `sase memory init`.

## Out of scope

The capacity fields on the plan and epic approval screens accept only whole numbers, and
reject `0.6x` today. They stay as they are.

## Landing

- Build the core into this repo's virtual environment before running the Python tests
  (`just rust-install`).
- Declare both repos in the same turn (`decisions:host-owned-completion`). The host
  commits `sase-core` first and writes its SHA into `sase-core-revision.txt`, so do not
  edit that file by hand.
- The usual post-upgrade restart of the TUI and service host matters here. Old readers
  accept stored hundredths such as `0.75` but treat a value such as `0.625` as an
  omitted budget.

## Verification

1. Run `sase tool run check` in each repo (`decisions:guarded-recipes`,
   `decisions:check-full-is-explicit`). In `sase`, follow the `lint_and_test.md` and
   `tui.md` memory notes and run `just fix-tui-screenshots` separately.
2. Exercise `sase bead work <epic> -c 20/32 --dry-run` through the argument parser and
   handler in `tests/test_bead/test_cli_work_epic_dry_run.py`. Use the existing test's
   temporary epic and mocked machine limit of 32. Expect
   `Capacity: 5/8 of this machine's limit (32) = 20 units now`. Compare the capacity
   line and generated directives for `-c 3/4` and `-c 0.75x`. This checks the new build
   even when the installed CLI or the current machine limit differs.
3. After verification, record the required return with
   `sase bead return sase-29i -o done -s "<what changed>" -v "<how Bryan can verify it>" -e "<evidence ref>"`.
   Use a commit SHA, SASE ref, or HTTPS URL as evidence. If none is available yet,
   replace `-e` and its argument with `-n "<reason>"`. Once the return succeeds, run
   `sase bead close sase-29i --note "<what you verified>"`.
