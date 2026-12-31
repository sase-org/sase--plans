---
tier: tale
size: medium
title: Let a routine's queue budget be a share of the machine limit
goal:
  On athena, toobig_split and refresh_docs agents queue with a budget of 0.5x (16 of 32
  units) instead of a fixed 20, because a routine's wait_runners now accepts a
  multiplier or a fraction.
proposed_by: bbugyi200.apollo.sase-2a6
proposed_with: claude/opus
bead: sase-2a6
create_time: 2026-12-31 11:42:08
status: wip
---

- **BEAD:**
  [sase-2a6](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2a6/README.md)

# Let a routine's queue budget be a share of the machine limit

Work for bead `sase-2a6`.

## What Bryan gets

Both routines on athena get `wait_runners: 0.5x` in place of `wait_runners: 20`. Their
agents then queue with `%queue(capacity=0.5x)`, which follows athena's limit whenever it
changes.

| athena's limit | Budget today | Budget with `0.5x` |
| -------------- | ------------ | ------------------ |
| 32 (now)       | 20 units     | 16 units           |
| 20             | 20 units     | 10 units           |

At today's limit this is a little stricter. These agents weigh 4 units, so one starts
when at most 12 other units are running, down from 16. Agents already in the queue keep
the 20 they were launched with.

`toobig_split` lives in the `run_every` routine, and the budget belongs to the routine.
The other job there, `release_watch`, starts no agents itself, so it is unaffected.

## Why this needs more than a config edit

- `wait_runners` accepts only whole numbers today. The Rust validator, the JSON schema,
  and an `int()` call in the Python parser each reject `0.5x`.
- Everything after the parser already works. A trial run with a `0.5x` budget produced
  `%queue(capacity=0.5x)` next to the job's own `%queue(weight=4)`, and both were read
  back correctly.
- An invalid value makes SASE reject the whole scheduler config. If athena got `0.5x`
  while running today's SASE, its scheduler would fail to load that config the next time
  it started. **So the config change must land after athena runs the new SASE.**

Rejected: writing `%q(0.5x)` into the job prompts. That puts a machine policy in the
code of two separate jobs, and other routines would still be limited to fixed numbers.

No feature flag is needed: this adds one accepted spelling and lands complete.

## Stage 1: accept a share in `wait_runners`

### `sase-core`

Open it with `/sase_repo` and read its `AGENTS.md` first. Validation belongs in the core
(`decisions:rust-core-required`).

- In `crates/sase_core/src/axe_chop/config.rs`, give `wait_runners` its own validator in
  place of `validate_nonnegative_integer`:
  - A whole number of 0 or more is valid, as today.
  - A string is valid when `queue_directive::parse_queue_capacity_value` reads it as a
    multiplier or a fraction.
  - Everything else is an error, including a quoted whole number such as `"20"`.
- Use the code `invalid_wait_runners` and one message that names all three forms:
  `value must be a whole number of units (20), a multiplier (0.5x), or a fraction (1/2)`.
- In `axe_chop/tests.rs`, accept `0`, `3`, `"0.5x"`, `".5x"`, `"1/2"`, and `"20/32"`.
  Reject `-1`, `1.5`, `"1"`, `"0x"`, `"0.625x"`, `"0/4"`, `"3/4x"`, `"many"`, and
  `true`. Keep the path and layer assertions.

### `sase`

- **Schema** (`src/sase/config/sase.schema.json`). Make `wait_runners`
  `"type": ["integer", "string"]`, keep `"minimum": 0`, and add this pattern, which
  matches the core's rules:

  ```text
  ^(?:(?!0*(?:[.]0+)?x$)(?:[0-9]+(?:[.][0-9]{1,2})?|[.][0-9]{1,2})x|0*(?:[1-9][0-9]{0,2}|1000)/0*(?:[1-9][0-9]{0,2}|1000))$
  ```

  Rewrite the description too. It still talks about "other agents" holding slots, but
  the value has been a budget in capacity units for some time.

- **Parser** (`src/sase/axe/_config_targets.py`). Keep whole numbers as `int`, and pass
  strings to `validate_queue_capacity_or_multiplier`.
- **Types.** Widen `int | None` to `QueueCapacity | None` where the value passes
  through: `LumberjackConfig`, `PreparedChopProposal`, `prepare_chop_proposals`, and the
  `wait_runners_default` parameters in `chop_runner.py`, `chop_runner_script.py`, and
  `chop_runner_script_result.py`. `format_queue_directive` already takes this type. Do
  not turn the share into units anywhere: admission applies it to the live limit.
- **Routine editor in the TUI.** With two types, the schema form would switch
  `wait_runners` to the multi-line YAML editor. Keep it a one-line field that Enter
  saves. The simplest route is to keep parsing it as YAML but use the one-line input,
  without the `multiline` style, when every type in `field.types` is a scalar. Typing
  `20` must save the number 20, and typing `0.5x` must save that text.
- **Docs.** In `docs/reference/automation/scheduler-configuration.md`, say that
  `wait_runners` takes units, a multiplier, or a fraction, and that the last two follow
  the machine limit while an agent waits. Regenerate the config reference with
  `just fix`.

Tests, beside the existing `wait_runners` tests:

- The schema accepts and rejects the same values as the core. Use one shared list of
  examples in the Python test and run it through both the schema and the core validator,
  so the pattern cannot drift from the parser.
- The parser returns a multiplier for `0.5x` and `1/2`, and `0` and `None` as before.
- `refresh_docs` proposals with a `0.5x` budget and weight 4 carry both directives and
  read back as multiplier `0.5` and weight `4`.
- A prompt that sets its own capacity still overrides a `0.5x` routine budget.
- `sase axe routine list` prints `wait_runners: 0.5x`.
- The editor field stays on one line and saves `20` and `0.5x` with the right types.

Run `just install-venv` first, because the checkout's core build may be older than
fraction support. Then run `sase tool run check` in both repos. The existing editor
screenshots use their own schema without `wait_runners`, so none should change. If one
does, inspect it before accepting it.

Commit both repos in one declaration and keep the bead open. The host lands `sase-core`
first and moves `sase-core-revision.txt` to that commit.

## Stage 2: update SASE on athena

In the same turn, stage one gate with `/sase_gate` that runs `sase update` on athena
over SSH. It opens after the commits land. Replacing the global install is Bryan's call
(`decisions:global-install-is-human-only`), so this step needs his approval. The gate's
command must check that athena's `sase` and `sase-core` checkouts contain both new
commits, and fail if they do not.

If Bryan declines, stop there. Record a note on the bead that the SASE change landed and
the config change is waiting for athena's update. Leave the config at 20.

## Stage 3: switch the two routines

In the gate's follow-up turn:

1. Confirm athena runs a SASE and core that contain the Stage 1 commits. If not, do not
   continue.
2. Open `chezmoi` with `/sase_repo` and read its `AGENTS.md`. In
   `home/dot_config/sase/sase_athena.yml`, change both `wait_runners: 20` lines to
   `wait_runners: 0.5x` with the comment
   `# half of max_running_agents, in capacity units`. Change nothing else.
3. Load the edited file with the new SASE and confirm there are no config errors. Run
   the repo's `just check` through `sase tool run`.
4. Commit chezmoi and keep the bead open. Hand the rollout to `/sase_monitor`, so that
   it runs on athena over SSH after the push: `chezmoi update -a --force`, then
   `sase scheduler restart`. Use a login shell, because `chezmoi` is not on the plain
   SSH path. **Approving this plan covers this rollout.** The scheduler reads routine
   settings only when it starts.

## Stage 4: verify and close

In the monitor's follow-up turn, check on athena:

- `sase axe routine list` shows `wait_runners: 0.5x` for `run_every` and `refresh_docs`,
  with the same jobs and targets as before.
- `sase scheduler status` shows it running, and neither routine reports errors.
- `sase axe job run 'refresh_docs[sase]' -L refresh_docs --dry-run --job-verbose` shows
  `%queue(capacity=0.5x)` in both proposals. Do the same for `toobig_split[sase]` in
  `run_every`. If there is no file to split, say so and rely on the routine setting.

If the scheduler does not come back, revert the chezmoi commit, roll that out the same
way, and report what failed.

Then record the return with the chezmoi commit as evidence, and close the bead:

```bash
sase bead return sase-2a6 -o done -s '<result>' -v '<how Bryan checks it>' -e <chezmoi SHA>
sase bead close sase-2a6 --note '<what was verified>'
```

## Out of scope

- `sase-28h`: a prompt that spells its own budget as `%q:.8x` gets a second one. Neither
  job sets a capacity in its prompt, so the bug does not affect this work.
- `wait_runners: 0` still passes validation and is still rejected at launch, as the docs
  say today.
