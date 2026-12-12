---
tier: tale
title: Fix sase command-line completion
goal:
  sase and sbd complete current commands on athena again, and no pytest run can delete
  or overwrite the installed completion scripts and stamps.
size: medium
proposed_by: bbugyi200.athena.1m4
proposed_with: claude/opus
create_time: 2026-12-12 09:19:48
status: wip
---

# Fix sase command-line completion (`^fix-cmd-cmpl`)

## Outcome

On athena, `sase foo⇥` completes to `sase footprint` and `sbd se⇥` completes to
`sbd search`, and a SASE test run can no longer delete Bryan's installed completion
scripts. A separate nested-fish completion bug found on the way is fixed too.

## What the recording shows

The task's only content is `vid/20261212_085647.mp4` (athena, zsh):

| Typed                        | Result in the video |
| ---------------------------- | ------------------- |
| `sase foo⇥⇥⇥`                | nothing             |
| `sase be⇥` then `se⇥`        | `sase bead search`  |
| `sbd se⇥⇥⇥` (`sase -p bead`) | nothing             |

## Root cause (verified)

**The grammar and the zsh emitter are fine. The installed loader was deleted by a test
run, and zsh silently fell back to a script from August.**

1. `~/.zfunc/_sase`, the chezmoi-managed loader, is gone. So are the bash and fish
   loaders; `chezmoi status` lists all three as deleted.
2. They vanished at 02:04 on 2026-12-12, while agent `sase-1x4.9` ran
   `pytest tests/completion/ --noconftest`. Its `sase_core_rs` binding was out of date,
   which broke the conftest import, so it skipped conftest, and with it all of the
   suite's `HOME`/`SASE_HOME` isolation.
3. The install tests therefore read the real `~/.sase/completion/stamp/*.json`.
   `_remove_superseded_script` in `src/sase/completion/install_flow.py` unlinks whatever
   path the previous stamp names, so it deleted the real loaders. The stamps were then
   overwritten with pytest temp paths, which is why `sase completion refresh` cannot
   heal this.
4. With the loader gone, `fpath` resolves `_sase` to
   `~/.oh-my-zsh/custom/completions/_sase`, an unstamped raw sase 0.16.0 export from
   2026-08-20. It predates both `footprint` and the root `-p` option, which explains
   exactly the two failures and the two successes in the table.

Evidence: the deletion and the stamp overwrite were reproduced in a throwaway `HOME`. A
real interactive zsh gave the video's exact results with the August script, and
completed every case correctly with the current loader.

## Changes in this repo

### 1. Refuse completion-state writes from an unisolated pytest process

Use the existing `assert_test_state_write_isolated` from
`src/sase/core/state_write_guard.py`, as telemetry, prompt history, and Footprint
already do. It raises only when a pytest process targets the account's real `~/.sase`.

- `src/sase/completion/install_stamp.py`: add a small helper that asserts the shell's
  stamp path is isolated, and call it at the top of `write_stamp`.
- `src/sase/completion/install_flow.py`: call the same helper in `install_completion`
  right after the dry-run return, before anything is emitted, published, stamped, or
  removed. Guarding only `write_stamp` would be too late, because the script is
  published first.
- `src/sase/completion/runtime_cache.py`: assert isolation in `ensure_cached_grammar` on
  the generation path only, before `directory.mkdir`. The same run wrote into the real
  grammar cache, and its pruning can evict the live grammar. Leave the warm path alone.

The guard also covers `-c /dev/null --noconftest`, because it does not depend on pytest
configuration.

### 2. Never delete a chezmoi-managed script

`_remove_superseded_script` justifies deletion with "the stamp is sase's own record of
what it wrote". That is false when the stamp's owner is `chezmoi`.

- When the previous stamp is chezmoi-owned, at a different path, and its script exists,
  leave the script in place and return a `migrate` step with status `warn` that names
  the path and says to remove it from the chezmoi source if it is no longer wanted.
- Make the dry-run `migrate` step announce the same outcome instead of a removal.
- Local-owned stamps keep today's cleanup behavior.
- Update the `sase completion install <shell> --force` paragraph in
  `docs/reference/integrations/completion.md`. Read `docs_writing.md` first.

### 3. Fix fish completion in nested shells

`_fish_loader` in `src/sase/completion/loader.py` marks itself sourced with `set -gx`.
The exported flag is inherited, so any fish started from a fish that already completed
`sase` skips the grammar and offers nothing. Change it to `set -g`. Verified with real
fish: the nested shell goes from no completion to `footprint`.

### 4. Tests

- **Guard:** patch `sase.core.state_write_guard._account_home` to a temp "account" (the
  pattern in `tests/test_state_write_guard.py`), point `SASE_HOME` at its `.sase`, and
  seed a chezmoi-owned stamp plus loader. A forced install to another directory must
  raise, leave the loader and the stamp byte-identical, and create nothing at the new
  target. Add the matching case for grammar generation.
- **Ownership:** a forced takeover from a chezmoi-owned stamp at another path succeeds,
  keeps the old script, and reports the `warn` step; the dry run agrees. The existing
  local-owned migration tests must stay green.
- **Fish:** a nested `fish` still completes (skip when fish is absent).

The `sbd` and `sase -p bead` paths already have coverage in
`tests/completion/test_zsh_smoke.py`; no emitter change is needed.

## Change in the linked `chezmoi` repo

Open it with `/sase_repo`. Its fish loader source predates the current emitter, so
`sase completion refresh` and `chezmoi apply` would keep overwriting each other.
Regenerate only `home/dot_config/fish/completions/sase.fish` with this checkout's
`sase completion loader fish -O chezmoi -o <file>`. The zsh and bash sources already
match the emitter byte for byte; do not touch them.

## Repair athena

Approving this plan authorizes these host changes. Re-check each precondition first, and
stop and report if one no longer holds.

1. **Restore loaders and stamps.** With the live tool's interpreter
   (`~/.local/share/uv/tools/sase/bin/python`), call `install_completion` once per shell
   with `owner="chezmoi"`, `force=True`, and `verify_fn=lambda: None`, targeting
   `~/.zfunc`, `~/.local/share/bash-completion/completions`, and
   `~/.config/fish/completions`. There is no CLI flag for a chezmoi-owned install.
   Rehearsed in a scratch home with copies of the damaged stamps: all three shells came
   back `installed`, owner `chezmoi`.
2. **Match the chezmoi source.** Run `chezmoi apply --force` with exactly those three
   target files. Never run a bare `chezmoi apply` here: an unrelated `install_nvim`
   script is pending and would run.
3. **Remove the stale fallback.** Delete `~/.oh-my-zsh/custom/completions/_sase` and
   `_sase.zwc`, only after confirming that line 2 of `_sase` reads
   `# Generated by sase completion zsh (sase 0.16.0). Do not edit.` and that
   `~/.zfunc/_sase` is back.

Other machines, checked read-only: apollo is healthy. The mac completes correctly but
has the same kind of stale raw `_sase` behind its loader. If the mac is reachable,
remove that file under the same two conditions (its version may differ); otherwise skip
it and say so.

Do not reinstall the global `sase`; nothing here needs it
(`decisions:global-install-is-human-only`).

## Follow-up to file, not fix here

Use `/sase_new_task` for the general problem: `pytest --noconftest` silently disables
all home isolation, and agents used it on this repo in September, October, November, and
December, usually to get past a conftest import broken by a stale `sase_core_rs`. This
plan closes the hole for completion state only. Record that the obvious fix, a
`-p tests.<plugin>` entry in `addopts`, was tried and breaks both bare `pytest` and runs
from a subdirectory, which work today.

## Verification

- Run the focused completion and doctor tests, then `just fix` and `sase tool run check`
  (`decisions:check-full-is-explicit`, `decisions:guarded-recipes`). Never use
  `--noconftest`; if conftest fails to import, repair the environment with
  `just install-venv`.
- On athena, drive a fresh interactive zsh with Bryan's real config through a pty and
  assert the edited buffer: `sase foo⇥` → `sase footprint `, `sase be⇥` → `sase bead `,
  `sase bead se⇥` → `sase bead search `, and `sbd se⇥` → `sbd search `.
- `sase doctor -C completion -D` reports registration OK with `~/.zfunc/_sase` as the
  effective script, and `sase completion list -j` shows zsh and bash `installed` with
  owner `chezmoi`. Run both again after the test suite to prove the stamps survived it.
- Fish may report `managed stale` until both commits land and reach athena. That is
  expected; its completion works meanwhile.

## Tell Bryan at the end

- Shells that are already open keep the stale function in memory: run `exec zsh` or open
  a new pane.
- Whether the mac cleanup ran, and the follow-up bead's id.
- The vault task is left for Bryan to check off.

## Out of scope

Grammar or zsh emitter changes, new CLI flags, and a suite-wide `--noconftest` guard.
