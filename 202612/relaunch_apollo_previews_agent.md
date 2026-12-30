---
tier: tale
size: small
expect_commit: false
title: Relaunch bob-cli-1ax.1.2 on apollo and keep its unfinished work
goal:
  bob-cli-1ax.1.2 is running or queued on apollo again, and the work of the stopped run
  is saved where the new agent will find it.
decisions:
  carry_work:
    ask: Should the new agent start from the stopped run's unfinished code?
    choices:
      reuse: The new agent applies the saved diff, reviews it, and finishes it
      fresh:
        The new agent writes the phase again; the diff stays on the bead as reference
    default: reuse
    why: The stopped run said the code was complete and was in its last `just check`
    answer: reuse
proposed_by: bbugyi200.athena.sase-296
proposed_with: claude/opus
bead: sase-296
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 09:43:09
status: wip
---

- **BEAD:**
  [sase-296](https://github.com/sase-org/sase--beads/blob/main/pages/sase-296/README.md)

# Relaunch bob-cli-1ax.1.2 on apollo and keep its unfinished work

## Why the relaunch fails

`bob-cli-1ax.1.2` was stopped from the TUI at 08:38 EST today, during its last
`just check`. Nothing was committed. Its code, 48 changed files, is still in bob-cli
workspace #10 on apollo.

SASE pinned that workspace to protect the code. A relaunch first deletes the old run,
and it refuses to do that while the pin is there. That is the "did not report a verified
stop (error)" message. No process of the old run is alive.

The pin does not go away soon. The regular cleanup skips this case, because the stopped
command ran in the same workspace as the agent that started it, so the pin would stay
for 14 days. `sase monitor resume`, `sase agent recover` and `sase agent hijack` do not
accept this run either. Dismissing the run is the documented way to release the pin.

Making `sase bead work` handle this better is `sase-297`, not this plan.

## What approval allows

This plan changes no repository files, so it ends without a commit. It does these things
on apollo:

- It releases the pin on workspace #10, after the code is saved in two places.
- It runs `sase bead work bob-cli-1ax.1 -Y`, the command Bryan already tried. That
  deletes the old run's 8 turn folders. It also restarts the four agents of this epic
  that are only waiting (`.6`, `.7`, `.9` and `.land`), which have done no work yet. It
  leaves `.3` and `.8` running.

## Steps

Run everything on apollo over `ssh apollo`. Pass scripts to `bash -s`, because the login
shell is zsh. These names are used below:

- `PROJ` is `~/.sase/projects/gh_bobs-org__bob-cli`.
- `MON` is `$PROJ/artifacts/ace-run/202612/30/20261230075601`.
- `DIFF` is `$MON/diagnostics/worktree_recovery/main_main-d3fca2a73af2.diff`.
- `WS` is `~/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_10`.

1. **Check that nothing has changed.** Continue only if all of this is true:
   - The bead `bob-cli-1ax.1.2` is still in progress, and no live agent has that name.
     If it is already running or queued again, skip to step 6.
   - The `RUNNING` block of `$PROJ/gh_bobs-org__bob-cli.sase` still has
     `#10 | 325865 | ace-monitor | … | 20261230075601 | PINNED`, and process 325865 is
     gone.
   - `git apply --check -R "$DIFF"` passes in `WS`, and `WS` has 48 changed files. This
     proves that the diff holds all of the unfinished code. If it fails, make a new diff
     from `WS`, including the untracked files, and use that one.

2. **Save the diff on the bead.** Attach it to `bob-cli-1ax.1.2` with
   `sase bead attach … -K -N previews-rescue.diff -n "<note>"`. Then compare the SHA-256
   of the file that `sase bead attachment path` prints with the SHA-256 of `DIFF`
   (`1fd0b90b…` when this plan was written). Stop if they differ. The new agent reads
   its bead first, so the note reaches it (`decisions:live-bead-not-snapshot`).

   > [!decision] carry_work = reuse The note says: start from this diff. It is all the
   > code of the run that was stopped in its last `just check`, so it is not verified.
   > Its base is `c7e905110`. Apply it with `git apply --3way`. On `3e40f4ec4` only
   > `docs/develop/capture-performance.md` did not apply cleanly. Review the code
   > against the phase scope, then run `just check`. One agent can finish what is left,
   > so no child epic is needed.

   > [!decision] carry_work = fresh The note says: write this phase again from current
   > master. The diff is the unverified code of the stopped run and is only for
   > reference. One agent can do the phase, so no child epic is needed.

3. **Save a second copy and clean the workspace.** In `WS`, run
   `git stash push -u -m "bob-cli-1ax.1.2 stopped run 2026-12-30"`. Check that the stash
   lists 48 files and that `git status` is clean. Leave the two older stashes alone.

4. **Release the pin.** Call the function that the TUI's dismiss action uses,
   `dismiss_terminal_workspace_retention(<project file>, MON)` from
   `sase.turns.workspace_retention_surface`, with the Python of apollo's installed SASE
   (`~/.local/share/uv/tools/sase/bin/python -I`). It releases the claim only if the
   recorded owner still matches. It must return `True`, and the `#10 | 325865` row must
   be gone. Otherwise stop. Do not edit the `.sase` file by hand.

5. **Relaunch.** Run `sase bead work bob-cli-1ax.1 --dry-run`. Check that it keeps every
   running agent and that it only stops agents that are waiting. Then run
   `sase bead work bob-cli-1ax.1 -Y`. No weight option is needed, because Bryan's config
   already gives phase agents weight 4. If it fails, do not force anything: report the
   exact error and leave this bead open. The code is safe in both copies by then.

6. **Check the result.**
   - `sase agent show bob-cli-1ax.1.2` shows a new run that is running or queued. Queued
     is fine, because apollo was using all 20 of its units when this plan was written.
   - `.6`, `.7`, `.9` and `.land` are waiting again. `.3` and `.8` are the same runs as
     before, unless they finished in the meantime.
   - The bead still has the note and the attachment.

7. **Report and close.** Record the return with
   `sase bead return sase-296 -o done -s … -v … -e <page of bob-cli-1ax.1.2>`. The check
   for Bryan is `sase agent show bob-cli-1ax.1.2` on apollo. Then close `sase-296` with
   a note of what was verified. The final answer says whether the agent is running or
   queued, and where the two copies of the old code are.

## Out of scope

- Finishing or reviewing the phase's code. The new agent does that.
- Changing `sase bead work` or its error message (`sase-297`).
- The stash in workspace #10. It can be dropped once the phase has landed.
