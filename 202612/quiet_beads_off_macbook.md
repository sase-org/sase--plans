---
tier: tale
title: Announce bead notifications only on the MacBook
goal:
  New bead notifications toast and chime on the MacBook and stay silent on every other
  machine.
size: small
decisions:
  stranded:
    ask: Should every machine except the MacBook also silence "Stranded bead" alerts?
    choices:
      announce: Keep the toast and bell on the machine that detects the blocked work
      quiet:
        Keep these alerts in the Wait tab without a toast or sound outside the MacBook
    default: announce
    why:
      These alerts are local. The Mac had no copies of the alerts on athena and apollo.
    answer: announce
proposed_by: bbugyi200.athena.sase-26q--review
proposed_with: codex/gpt-6.3-astra
bead: sase-26q
decided_by: reviewer
decided_via: tui
create_time: 2026-12-28 13:31:48
status: wip
---

- **BEAD:**
  [sase-26q](https://github.com/sase-org/sase--beads/blob/main/pages/sase-26q/README.md)

# Announce bead notifications only on the MacBook

Work for `sase-26q`. This is a config change in the `chezmoi` repo. SASE itself needs no
code change, because `ace.notification_rules` can already do this.

## What changes for you

| Machine         | New bead notification today | After this                               |
| --------------- | --------------------------- | ---------------------------------------- |
| athena, apollo  | Toast and bell              | Silent in the Beads tab                  |
| MacBook         | Toast and Glass chime       | The same                                 |
| Any new machine | Toast and bell              | Silent until its own file says otherwise |

- The **Beads** tab covers new tasks to triage, snoozed beads waking up, due flags,
  stale-bead cleanup and remote gates classified as beads.
- Only the toast and the sound go away. New rows stay unread, counted and answerable
  wherever they arrive.
- "Stranded bead" alerts appear in the **Wait** tab. The approval choice controls them.
  Plans, epics, questions, errors (including unsaved work after a cancellation) and
  finished agents keep their current behavior. Telegram does not change.

**Overlap.** In the sample starting 18 December, athena and apollo each raised notices
for the same 258 beads. The Mac raised notices for 255 of those, leaving three without a
matching Mac notice.

**What it costs.** While the Mac is asleep or its TUI is closed, no other TUI announces
new Beads rows. An open TUI can announce new arrivals when it resumes polling. Starting
the TUI skips toasts and sounds for rows that are already unread, so check the Beads tab
for missed notices.

**History.** A rule like this silenced beads on every machine, the Mac included, from
September to 20 November. It was removed once triage became less noisy. This version
leaves the Mac announcing.

## The change

Use `/sase_repo` to run `sase repo open chezmoi -r "Configure Mac-only bead alerts"` and
read its `AGENTS.md`. Both files are in `home/dot_config/sase/`, and both edits must
land in one commit. With only the first, the Mac would go silent too. Check the local
machine for hand edits before changing either file (see rollout below).

**1. `sase.yml` on every machine.** Add this at the end of `ace.notification_rules`.

```yaml
- name: quiet-beads
  description:
    "Only the MacBook announces beads (announce-beads in its own file). Elsewhere they
    wait in the Beads tab. The negative priority lets a machine's own file override this
    rule."
  priority: -10
  match:
    tab: beads
  toast: false
  sound: none
```

**2. `sase_kellys_mbp.yml` on the Mac.** Add this as the **first** rule, above
`mbp-chime`.

```yaml
- name: announce-beads
  description:
    "The shared config keeps beads quiet elsewhere. To give beads their own sound,
    change it here or add narrower rules above this one."
  match:
    tab: beads
  toast: true
  sound: /System/Library/Sounds/Glass.aiff
```

- **Priority applies separately to each field.** For each of `toast`, `sound` and
  `telegram`, the first matching rule that sets it wins. Higher priorities go first. At
  equal priority, shared rules precede machine rules, so use `-10` for the shared rule
  to let the Mac's default priority of `0` win.
- **The Mac's rule must come before `mbp-chime`.** That rule matches everything and
  already sets a sound, so a bead sound placed below it would never play.

Leave `quiet-task-beads-telegram` as it is. It still decides Telegram delivery on every
machine, including the Mac.

> [!decision] stranded = quiet
>
> Add `quiet-stranded-beads` in `sase.yml` and `announce-stranded-beads` in
> `sase_kellys_mbp.yml` immediately after the new rule in each file. Copy that rule's
> priority, toast and sound settings. Use `match: {sender: wait_checks, tags: stranded}`
> for both. These fields identify the alert even if its title changes.

## Not included

Sounds by bead type or number of +1s are a later idea. A future Mac rule above
`announce-beads` could combine `tab: beads` with `tags: ci` to target CI beads. The
matcher has no numeric +1 criterion.

## Check before committing

1. Compare the original and edited files using SASE's config loader and
   `resolve_notification_deliveries` in `src/sase/notifications/delivery.py`. Use a
   temporary config directory for each case. Test `sase.yml` alone and with the Mac's
   file. Remove `id` only from the temporary Mac copies so they load on other machines.
   Use the same stored rows for each run, including dismissed rows.
2. Expect no ignored rules. Beads rows must resolve to no toast and no sound through
   `quiet-beads` in the shared case and to a toast and Glass through `announce-beads` on
   the Mac. Telegram must still be suppressed by `quiet-task-beads-telegram`.
3. With `stranded = announce`, stranded alerts must be unchanged. With
   `stranded = quiet`, check the same toast and sound outcomes as for Beads using the
   two stranded rules. All other rows and all Telegram decisions must stay unchanged.
4. Run `just lint-keep-sorted` in the chezmoi checkout.

The review replayed 693 stored athena rows since 18 December, including five snoozed
rows. The default silenced 244 Beads rows off the Mac. The quiet option silenced four
additional stranded rows. Neither option changed Mac toast or sound values or any
Telegram decision.

## Roll out and finish

1. Before editing, check `chezmoi status` on the implementing machine. All three
   machines were clean at planning time. The local after-commit hook in `sase/sase.yml`
   runs `chezmoi update -a --force` automatically. If the check fails or shows hand
   edits, resolve that risk before proceeding so the hook cannot overwrite them.
2. After verification, stage the rollout with `/sase_monitor`, then explicitly declare
   the chezmoi commit through `/sase_final` with `bead_action: keep`. The host must land
   the commit before starting the monitor (`decisions:host-owned-completion` and
   `decisions:handoffs-end-through-host-completion`).
3. The monitor checks `sase notify rules` locally and updates the other machines over
   SSH (aliases `athena`, `apollo`, `mac`). On each remote, run `chezmoi status`
   immediately before updating. Use `chezmoi update -a --force` only if status succeeds
   and is empty. If unrelated files have hand edits, pull without applying and apply
   only the two clean SASE files. Preserve any conflicting edits. Check
   `sase notify rules` after each update. Report each machine separately and continue if
   one fails.
4. In the follow-up, run `sase notify rules --explain <id>` on each machine using a
   stored row whose tab is `beads`. Check for `quiet-beads` on athena and apollo and
   `announce-beads` on the Mac, with the results above. Check a stranded alert where
   available. Open TUIs reload config within seconds.
5. Resolve any failed updates or checks before closing. If the Mac is asleep, skip it
   and note this in the return. Its current rules already announce beads until its next
   `chezmoi update`.
6. Record the Bob return with the landed chezmoi commit, then close the bead.

```sh
sase bead return sase-26q -o done -s "<what changed>" -v "<how to verify>" \
  -e "<chezmoi commit SHA>" &&
  sase bead close sase-26q --note "<what you verified>"
```

To undo this, revert the one commit and update each machine.
