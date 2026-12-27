---
tier: tale
title: Let the Mac launch @mac tasks by itself, then close the epic
goal:
  A Bob task tagged `sase @mac` starts on the MacBook without an approval, two agents
  can run there at once, and epic sase-254.1 and its task sase-254 are closed.
size: small
expect_commit: false
proposed_by: bbugyi200.athena.sase-254.1.land
proposed_with: claude/opus
bead: sase-254.1
status: done
---

- **PARENT:**
  [202612/mac_bob_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_bob_machine.md)
- **BEAD:**
  [sase-254.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-254/sase-254.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-254.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.land.md)
- **COMMITS:**
  - [cf784d8](https://github.com/sase-org/sase--plans/commit/cf784d846ca7111b1f881057b64d4d96804613a5)
    — docs(plans): mark the Mac @mac epic plan as done

# Plan: Let the Mac launch `@mac` tasks by itself, then close the epic

The landing check of `sase-254.1` found all five phases done and correct. One thing is
left. While the pilot ran, you added this to the Bob task:

> Remove the need for me to approve mac launches (they should auto-launch like my other
> machines) and raise the limit from 1 to 2.

The Mac still asks before each launch, and its limit is still 1. This replaces the
epic's `auto_launch` step, which would have filed a reminder to do it after five good
launches.

## What is already done

The land agent changed `home/dot_config/sase/sase_kellys_mbp.yml` in the `chezmoi` repo.
That commit lands before this tale starts:

- `max_running_agents: 2`
- `feature_flags.approved_launch: true`

The flag alone changes nothing. The Mac's dispatch ledger also has to be switched, and
that can only happen after the Mac has the new configuration. The commands below do
that, so this tale changes live machines and beads and needs no code commit of its own.

Two agents at once will press harder on the Mac's memory: it has 8 GB, and about 4 GB
was in swap on 2026-12-26 with no agent running. If it gets slow, set the limit back
to 1.

## Rules

- Never edit files in the Bob vault, and never run `sudo` on the Mac.
- Run commands on the Mac as `ssh mac "zsh -lc '<command>'"`. If it is asleep, wait with
  `/sase_monitor`. Do not fail, and do not close anything.
- If a step below fails, leave the epic open, record what happened with
  `sase bead note sase-254.1`, and say so in the final answer.

## Step 1: Apply the configuration

1. Open `chezmoi` with `sase repo open` and check that `origin/master` has both
   settings. If it does not, make the same two changes there, record on the epic that
   the switch still has to follow, and stop.
2. Run `chezmoi update -a --force` on athena, apollo and the Mac.
3. On the Mac, wait until `sase agent list -j` shows no agent. Then run
   `sase scheduler restart`.
4. On the Mac, `sase flag show approved_launch` must say `effective: on`, from
   `sase_kellys_mbp.yml`. `~/.sase/max_running_agents_override.json` must not exist,
   because a limit saved there wins over the configuration. If it exists, leave it and
   tell Bryan.

## Step 2: Switch the ledger

All on the Mac:

1. Run `sase bob dispatch handoff --check`. `pending_gates` and `unsubmitted` must both
   be 0. If not, wait with `/sase_monitor` until they are. Never answer a gate for
   Bryan.
2. Run `sase bob dispatch handoff --apply`. The JSON must say `status: ok` and
   `authority: approved`. The command exits 0 even when it did nothing.

To go back: `sase bob dispatch pause`, then `sase bob dispatch handoff --revert`, then
turn the flag off.

## Step 3: Check it

| Check on the Mac                          | Expected                                       |
| ----------------------------------------- | ---------------------------------------------- |
| `sase bob dispatch handoff --check`       | `authority: approved`, `flag_enabled: true`    |
| `sase bob doctor`                         | 0 errors                                       |
| `sase bob dispatch status`                | intake on, no trip                             |
| `sase bead approved-launch status --json` | not paused, and a fresh `bob-tag` report       |
| `sase bead approved-launch dry-run`       | runs without an error                          |
| `sase service status`                     | gateway and scheduler running                  |
| The effective agent limit                 | 2, as `runner_effective_limit` or from the TUI |

`handoff --check` on athena and apollo must still say `authority: approved`.

Then look for two results that only time can give, and report each as proven or
unproven. Do not wait for them:

- **A launch without a gate.** Has a new `@mac` task started since the switch?
- **The first nightly update.** `cronctl logs sase-update --machine mac` shows whether
  one ran. If it did, `~/.local/state/sase_update_when_idle/last_update.json` on the Mac
  must say that both `restart` and `gateway_restart` are `restarted`. If the update
  failed, that is a defect of this epic: record it and leave the epic open.

## Step 4: Close the epic

The land agent's note on `sase-254.1` has the verification and the outcome of every
proposed follow-up. Read it with `sase bead read sase-254.1 -r "<why>"`, along with
anything added since.

1. `sase bead epic-symbols sase-254.1` must list nothing. It did on 2026-12-26. If an
   entry has appeared, wire up, privatize or delete that symbol. Re-key the line only if
   a bead that is still open needs it.
2. Record the return of the sponsoring task. It has to come before the close:

   ```bash
   sase bead return sase-254 -o done \
     -s "Tasks tagged sase @mac launch on the MacBook by themselves, two at a time; gates are answered in Obsidian, and SASE there updates at night" \
     -v "Tag a new Bob task with a sase @mac block: it starts without an approval, its plan gate shows on its card in Obsidian, and sase agent list on the Mac shows it" \
     -e plan:202612/mac_bob_machine.md \
     -e research:202612/mac_obsidian_agent_target/mac_obsidian_agent_target__final.md
   ```

3. Close the epic, and name what is still unproven:
   `sase bead close sase-254.1 --note "<the results of step 3>"`. Never use `--force`.
4. Run `just symvision`. If it reports `sase-bob` pragmas, run `sase repo open sase-bob`
   first (`sase-20b`).
5. Set `status: done` in the frontmatter of the epic's plan file.
   `sase bead read sase-254.1` shows its path as EPIC PLAN.
6. Read `sase-254`. It is a task with `close_on_delegated_child`, so it should have
   closed with the epic. If it is still open, close it with
   `sase bead close sase-254 --note "<what you verified>"`. It has no parent, so nothing
   else follows.

In the final answer, tell Bryan that a TUI open on the Mac keeps the old settings until
it is restarted.
