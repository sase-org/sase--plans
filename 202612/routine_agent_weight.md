---
tier: tale
title: Weigh toobig_split and refresh_docs agents like coders
goal:
  Every agent that the toobig_split and refresh_docs routines launch claims the coder
  weight, which is 4 units on athena, through a `%queue(weight=4)` line in its prompt.
size: small
proposed_by: bbugyi200.athena.sase-294
proposed_with: claude/opus
bead: sase-294
create_time: 2026-12-30 09:11:25
status: wip
---

- **BEAD:**
  [sase-294](https://github.com/sase-org/sase--beads/blob/main/pages/sase-294/README.md)

# Plan: Weigh toobig_split and refresh_docs agents like coders

Task bead: `sase-294`.

## What changes for you

Both routines run on athena only. Their agents claim 1 unit today, although they run
`just check` like a coder does. Afterwards each prompt starts like this:

```text
%queue(capacity=20)     <- from wait_runners, unchanged
%queue(weight=4)        <- new
```

- **Start condition:** with `wait_runners: 20`, these agents start while at most 16
  units are in use, which is four coders. That matches the old rule of 5 with a weight
  of 1. At weight 1 they start with up to 19 units in use.
- **The number comes from `queue.role_weights.coder`.** It is 4 in your config, so you
  get 4. If you change the coder weight later, these agents follow it.
- **Later turns keep it.** A question, gate, or monitor follow-up inherits the weight of
  the turn before it, as it does today.

## Why the coder weight and not a fixed 4

- `refresh_docs` ships with sase. For anyone without role weights a coder weighs 1, so a
  fixed 4 would be wrong there, and on a machine with a limit below 4 the agent might
  never start.
- A new `weight:` key on routines would need sase-core, sase, and chezmoi to change in
  order. An older core rejects an unknown routine key, and that makes the whole
  scheduler config invalid.

I checked the approach with the installed parser: capacity 20 and weight 4 combine
correctly on the update prompt, the polish prompt, and a prompt with an `%if` fence. A
weight alone does not count as a budget, so `wait_runners` is still added.

## Changes

### sase

1. **SDK helper.** Add `with_coder_weight(prompt: str) -> str` to
   `src/sase/chops/sdk.py`. It puts `format_queue_directive(weight=...)` on its own line
   before the prompt, using `queue_role_weights().get("coder")`. Without a coder weight
   it returns the prompt unchanged. Export it from `sase.chops`, `sase.jobs.sdk`, and
   `sase.jobs`. Import the two functions inside the helper if a top-level import slows
   job start-up or creates a cycle. Rust still formats and judges the directive
   (`decisions:rust-core-required`).
2. **`refresh_docs`.** In `src/sase/scripts/sase_chop_refresh_docs.py`, apply the helper
   to the two default prompts, after `{project}` is filled in. Leave `vars.prompt` and
   `vars.polish_prompt` exactly as written: a prompt that already has a weight would
   fail at launch with a duplicate field.
3. **Tests.**
   - `tests/test_chop_sdk.py`: the helper with a coder weight, with a fractional one,
     and with none.
   - `tests/test_axe_chop_refresh_docs.py`: with `coder: 4` and `wait_runners` 20, both
     previews parse to capacity 20 and weight 4. Without role weights both prompts equal
     today's text. Overrides stay verbatim even with `coder: 4`.
   - Patch `sase.config.load_merged_config` as `tests/test_queue_role_weights.py` does,
     so no test reads the real config.
4. **Docs.**
   - `docs/reference/config/agents-and-runners.md`, `queue.role_weights`: the `coder`
     weight also applies to agents of jobs that use `with_coder_weight`, such as
     `refresh_docs`.
   - `docs/reference/automation/scheduler-jobs.md`: the same in the `refresh_docs`
     section, plus that a replacement prompt needs its own `%q(w=...)`. Add the helper
     to the list of SDK functions.
   - The comment on `coder` in `src/sase/default_config.yml` and its description in
     `src/sase/config/sase.schema.json`. Then run `just fix` to regenerate.

### bugyi-chops

Open it with `sase repo open gh:bbugyi200/bugyi-chops`.

1. In `src/bugyi_chops/toobig_split.py`, `_proposal_prompt` applies the helper to the
   result of `_admission_prompt`, so the weight line comes before `%if::` and after a
   bare `%wait`. Look the helper up with `getattr` on `sase.chops`, as the file already
   does for other new SDK features. Without it, return the prompt unchanged. The package
   supports sase 0.17 to 0.19, which do not have it.
2. In `tests/test_toobig_split.py`, cover the helper present and absent. Check that the
   prompt still ends with `%auto #split_file:<path>`, has one `%if::` fence, and keeps
   the `wait_runners` budget.
3. Update the "Each proposal has" list in `README.md`.

### chezmoi

Only a comment changes, in `home/dot_config/sase/sase.yml` above `queue.role_weights`.
It says that everything other than coders, phases, and landers holds 1, which will no
longer be true. Say that the `toobig_split` and `refresh_docs` agents hold the coder
weight. Re-read the comment first, because the lander of `sase-286.1` may have changed
it. The repo's commit hook runs `chezmoi update` by itself.

## Checks

- `sase tool run check` in sase, and `just check` in bugyi-chops
  (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`). They are
  independent, so run them at the same time.
- bugyi-chops tests against sase 0.18, which lacks the helper. So also build a
  `toobig_split` prompt with this change's sase and `coder: 4`, pass it through
  `proposal_previews` with `wait_runners` 20, and confirm capacity 20, weight 4, and the
  `%if` fence.
- `sase axe job run 'refresh_docs[sase]' -L refresh_docs --dry-run -V` shows
  `%queue(weight=4)` in both prompts. Put the changed checkout's `.venv/bin` first on
  `PATH`, because the installed job script is still the old code. A dry run launches
  nothing.

## Finishing

Declare all three repositories in the final declaration. The host makes the commits
(`decisions:host-owned-completion`). Before closing, record the return with this plan as
evidence, because the commits do not exist yet:

```bash
sase bead return sase-294 -o done -s '…' -v '…' -e plan:<this plan>
sase bead close sase-294 --note '…'
```

For `-v`, use the two dry runs, with `--force` on `toobig_split[sase]` (routine
`run_every`) because a running split blocks it otherwise.

The closing reply must tell Bryan what makes it live on athena:

- `refresh_docs` needs `sase update`.
- `toobig_split` needs `sase update` and a `git pull` in the `bugyi-chops` checkout,
  which `sase update` does not move.
- No scheduler restart is needed. Agents that are already running keep weight 1.

## Left out

- Other jobs that launch agents keep their weights. You named these two.
- `wait_runners` stays at 20.
