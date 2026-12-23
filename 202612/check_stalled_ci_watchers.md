---
tier: tale
title: Check the eight boxed CI watchers and restart only stalled sessions
goal:
  Tell Bryan where each of the eight sessions stands. Restart only those that cannot
  continue on their own, preserving their uncommitted work.
size: small
expect_commit: false
proposed_by: bbugyi200.athena.sase-23o--review
proposed_with: codex/gpt-6.3-astra
bead: sase-23o
create_time: 2026-12-22 22:47:34
status: wip
---

- **BEAD:**
  [sase-23o](https://github.com/sase-org/sase--beads/blob/main/pages/sase-23o/README.md)

# Check the eight boxed CI watchers and restart only stalled sessions

## Answer so far

**None of the eight was stalled at 21:59 EST on 2026-12-22, so there was nothing to
restart.** Seven were still watching GitHub. Some jobs waited hours for a Mac and had to
be queued again. The eighth watch had passed and its next turn was first in line for a
free agent slot on athena.

Check all eight again after approval. The last column shows the SASE monitor deadlines
on December 23 in EST. A watch can end sooner.

| Agent                | State at 21:59 EST                                                                                                     | Deadline    |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------- | ----------- |
| `bob-cli-12c.1.2`    | Watching run 51218545770. One test shard passed, `package` running, one shard to rerun                                 | 05:26       |
| `bob-cli-13m.1.5`    | Watching run 51216232173. `package` and one shard passed, one shard queued                                             | 04:13       |
| `bob-cli-13o.4`      | Watching run 51204932133, second attempt. `package` passed, both shards queued                                         | 06:07       |
| `bob-cli-129.1.land` | Watching run 51201729039 after landing. Only `package` still queued. The bead was closed, but the result was still due | 07:01       |
| `bob-cli-13e`        | Watching run 51227773567, a new run started at 21:24. All jobs queued                                                  | 04:08       |
| `bob-cli-134.1.3`    | Watching run 51195270932, second attempt. Everything passed except `package`, queued                                   | 10:07       |
| `tailnet-3f`         | Watching run 51172007094, second attempt. One shard passed, the other two jobs queued                                  | 07:34       |
| `bob-cli-133.1.5`    | Run 51156028769 passed at 21:13. Its next turn, `bob-cli-133.1.5--3`, was alive and first in line for a slot           | Watch ended |

Each of the seven had a live supervisor and watch command, time left and a recorded next
step for success, failure or timeout. SASE created `bob-cli-133.1.5--3` at 21:18, about
five minutes after CI passed.

## Why not restart them anyway

- The cleanup code in `Scripts/macos-ci-check` can request cancellation on exit.
  Stopping a watch risks another long wait for a Mac. We did not test cancellation.
- Six sessions reported uncommitted work in `bob-mac-capture`. A plain
  `sase agent restart` deletes the old run's artifacts and can leave that work behind.

## Steps

The work only runs commands and checks state, so it ends without a commit.

1. **Find the current member of each session.** Use `sase agent load -r -j`. Match
   `accounting` to `waiters` by `artifact_dir`. A queued follow-up can be missing from
   `sase agent list` (`sase-1qp`). For gaps, use
   `sase agent search -j 'session:"<session>"'` to locate members and
   `sase agent show <member>` for details. A missing row or blank status proves nothing.
2. **Sample all eight twice, at least two minutes apart.** In each member's artifacts
   directory, read `agent_meta.json`, `done.json` if present and the tail of
   `live_reply.md` directly. Check the supervisor's identity and its command tree (a PID
   can be reused), the deadline, next action, follow-up name, outcome and error. Check
   queued turns against their live process and reason for waiting. Query the current
   GitHub run IDs and attempts in parallel. A watcher may have switched runs.
3. **Judge the latest member.** If it changed, follow the handoff and check again.
   Recheck the member and workspace immediately before any recovery.
4. **Verify each recovery** and report all eight as described below.

### What counts as stalled

**Restart only if work remains and the session has no way to continue on its own.**
Check the recorded next step even on a closed bead, especially `bob-cli-129.1.land`.
Leave sessions outside the boxes alone, including agents waiting on these eight.

| What you see                                                                                                                                                            | What to do                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Work finished, an agent making progress or waiting for capacity, or a gate awaiting Bryan                                                                               | Leave it alone. Report any decision needed.                                                                    |
| Live supervisor and watch command, time left and a recorded follow-up                                                                                                   | Leave it alone. Even a quiet command can time out and trigger the follow-up.                                   |
| A process disappeared, a deadline passed, or 15 minutes went by without output or a follow-up                                                                           | Check for cleanup, delivery and retries. SASE can still finish the handoff after a command or supervisor dies. |
| Both samples show a dead supervisor or command, a watch stuck past its deadline, a lost or unexpectedly stopped watch, a failed handoff or an unfinished turn that died | Count it as stalled only if there is no successor and no automatic recovery left.                              |

GitHub's queue says nothing about whether the local watcher is alive. `tailnet-3f`
prints only changes. Compare its last line with GitHub, but apply the same process
checks. Check `monitor_settled`, `monitor_followup_outcome`, `monitor_followup_error`
and `monitor_followup_agent` in the member's records. Trace any named successor even if
it never appeared in the listing. Check `sase agent auto-restart list -j` for retries.
If the evidence conflicts or someone deliberately stopped or held the session, leave it
alone and report why.

### How to restart a stalled one

**Protect the work first.** Use `/sase_repo` with the member's project and workspace
(`-p` and `-w`) to inspect its actual checkouts read-only, including `bob-mac-capture`
where used. In a private directory outside the checkouts, save each HEAD and status,
`git diff --cached --binary`, `git diff --binary` and copies of untracked files. Verify
the backup. If ownership changed or work is missing, check SASE's saved recovery
evidence and resolve the discrepancy before acting.

Choose one path. If a command finds or starts a successor, go straight to verification.
If the result is unclear, check for a launch before doing anything else.

1. **A watch completed, failed or timed out and its requested follow-up never
   launched.** For an ordinary follow-up, use `sase monitor resume -j <monitor-id>`. It
   uses the saved result without rerunning CI. Check `agent_name` and `spawned` to see
   whether it found an existing turn or started one. Resume refuses `running`, `lost`
   and `stopped` and cannot retry host completion.
2. **A stalled turn still occupies the workspace.** Check
   `sase agent hijack -e -j <member>`. Even a refusal can exit zero. Proceed only if
   `mode` is `immediate`, the member and workspace match, and stopping it won't put a
   live CI run at risk. All seven `WATCHING CI` previews returned `ineligible_status` in
   the first check (`sase-23q`). Run `sase agent hijack -j <member> -r "<why>"` only
   under those conditions. Recover only if that exact member is now `held`. Never force
   a pending hijack.

   Check the recorded next step and preview
   `sase agent recover <member> -a continue -n`. If the preview succeeds, repeat without
   `-n` to continue in the held workspace. For a monitor, `continue` uses its recorded
   follow-up. Choose `-a rerun` instead only if the watch must run again and replay is
   safe. Preview it with `-n` too. It executes the whole command from the start and may
   submit new CI. The hijack and recovery sequence was checked in help and source only.

3. **Neither path fits or recovery was refused.** This includes a lost watch or a dead
   turn that no longer holds the workspace. Recheck for a successor before proposing any
   replacement. Use `/sase_gate` to show Bryan the exact replacement command, remaining
   work, risk and how it preserves the files. A fork alone does not copy uncommitted
   files. Have the command recheck ownership and skip the launch if the session has
   moved on. Hand verification and reporting to the gate's follow-up.

**Verify the result.** Confirm one live or queued successor in a fresh load report, or
verify its completed result. For a new watch, verify the command and next step. Check
the successor's actual workspace and files against the backup. A monitor resume can fall
back to a different workspace. A successful exit alone proves neither a new launch nor
that the work followed it.

### Leave alone

- Do not cancel or rerun any CI run by hand, and do not edit any of these agents' files.
- Do not change `Scripts/macos-ci-check`. Epic `bob-cli-13b` owns it, and Bryan rejected
  an earlier plan to change how it picks Macs (`unstick_mac_gate.md`, `sase-235`).
- Do not use `sase agent restart` or `sase monitor stop` on these sessions.
- Leave athena's slot limit alone. It was 8 at the time of the check.

## Finish

Report one line per session with its state, evidence and any action taken. If all eight
are accounted for and none needed a restart, record the return before closing.

```bash
sase bead return sase-23o -o done \
  -s 'Checked all eight boxed agents. None was stalled or restarted.' \
  -v 'Check live and queued turns with sase agent load -r -j and finished turns with sase agent show <member> using the names in the close note.' \
  -n 'Read-only check, so there is no commit to point at' &&
sase bead close sase-23o --note "<state and evidence for each of the eight>"
```

If any were restarted, summarize the result in `-s` and use one `-e agent:<name>` per
replacement in place of `-n`. Close only after all eight are accounted for and the
return succeeds. If any session is still stuck or unverified, record `-o partial`, name
it and leave the bead open.

## Already filed

- `sase-1qp` tracks missing queued follow-ups in `sase agent list`. This case was added.
- `sase-23q` tracks hijack refusals for watchers labelled `WATCHING CI`.

## Decisions this follows

- `decisions:single-turn-agents` explains why a finished turn needs a successor.
- `decisions:below-floor-strands-escalate` explains why to check for automatic recovery
  before restarting an unfinished session.
- `decisions:handoffs-end-through-host-completion` and `decisions:gates-never-block`
  require a staged gate to finish through `/sase_final`. Its follow-up takes over.
