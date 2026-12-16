---
tier: tale
title: Enable automatic strand recovery through shared chezmoi config
goal:
  Enable and verify automatic recovery of newly stranded eligible beads on Apollo,
  Athena and the Mac.
size: small
proposed_by: bbugyi200.apollo.jg.f0
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-16 13:50:01
status: wip
---

# Enable automatic strand recovery on all three machines

Use one shared chezmoi setting so eligible new stranded beads can get one `@xlarge`
recovery attempt on Apollo, Athena and the Mac. Keep the existing eligibility rules,
incident budget and rollout cutoffs (`decisions:escalation-floors`).

| Machine / SSH alias | SASE overlay          | Latest scheduled result at planning time |
| ------------------- | --------------------- | ---------------------------------------- |
| Apollo / `apollo`   | `sase_apollo.yml`     | `strand_recovery_disabled`               |
| Athena / `athena`   | `sase_athena.yml`     | `strand_recovery_disabled`               |
| Mac / `mac`         | `sase_kellys_mbp.yml` | `strand_recovery_disabled`               |

All three schedulers are running. Each machine reports the switch off, the strand floor
at `@xlarge` and zero recorded project cutoffs. The hostname filters in
`home/.chezmoiignore` select only the relevant overlay and leave the shared file in
place. None of the overlays sets an escalation policy.

## Make and check the change

1. Use `/sase_repo` to run `sase repo open chezmoi -r "Enable shared strand recovery"`.
   Read its `AGENTS.md` and work only in the printed checkout. Edit
   **`home/dot_config/sase/sase.yml`** near `use_chezmoi`. Merge into any existing
   top-level `escalation` mapping so each key occurs only once.

   ```yaml
   escalation:
     strand_chop_enabled: true
   ```

2. Parse the YAML and compare the before/after policy using the SASE config merge in
   `src/sase/config/loading.py` with bundled defaults, the shared file and each overlay
   separately. Only this boolean should change. Preserve `floors.strand: "@xlarge"`,
   causes `kept` and `unclosed`, pinned-model protection and the one-incident budget.
   Review the diff and run `git diff --check` in chezmoi. Leave SASE defaults, code,
   project config and machine overlays untouched.

## Publish and activate

3. Read `tailnet.md` via `/sase_memory_read`. Check for conflicting local edits before
   the committing host's automatic update. Stage a bounded post-commit rollout with
   `/sase_monitor` and a `--next` instruction to verify and report results. After it
   reports Staged, use `/sase_final` with an **explicit chezmoi commit** so the host
   publishes the edit before the monitor runs (`decisions:host-owned-completion`,
   `decisions:handoffs-end-through-host-completion`).
4. Confirm the committing host's `sase/sase.yml` after-hook ran
   `chezmoi update -a --force` as required by chezmoi's instructions. If skipped,
   perform that update after publication. On the other machines use the SSH aliases
   above with a login shell (`zsh -lc`), batch mode and connection timeouts. Run
   `chezmoi update --apply=false` then `chezmoi apply ~/.config/sase/sase.yml` to limit
   the remote apply to this file. Preserve local edits. Retry a transient failure,
   continue on the remaining machines and identify any offline or conflicting host as
   pending.

## Verify on each machine

- Run `sase config show -k escalation` and `sase scheduler status -j`. Require boolean
  `true`, the unchanged policy above and a running scheduler.
- Inspect fresh scheduled results in
  `~/.sase/axe/lumberjacks/waits/chops/escalation_chop/runs/*.result.json`. Allow a
  couple of 60-second ticks. With new projects the first pass should report
  `rollout_cutoff_armed` and `submitted=0`. A subsequent successful scan with projects
  and zero errors also confirms activation if that pass has rotated out.
  `no_enabled_projects` means enabled but idle. Report that separately from a verified
  scan. Investigate stale, disabled or failed runs.
- Report the effective setting and job evidence per host. Avoid synthetic strands or
  manual launches. The dry run exits before reading the switch. Pre-cutoff strands stay
  untouched. New eligible work can be considered after 120 seconds, with at most one
  submission per pass.

**Rollback** by removing only the new override, repeating the same publication and apply
steps, and checking for `strand_recovery_disabled`. Preserve the incident ledger and
cutoffs. Disabling recovery does not cancel running work.
