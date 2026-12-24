---
tier: tale
size: small
title: Repair Bob links when a new bead loses its ID, then land sase-24k.1
goal: "A Bob link always names the right bead, even when the bead it was drafted with is
  renamed on its first push. Epic sase-24k.1 and its sponsor sase-24k are then closed.

  "
proposed_by: bbugyi200.athena.sase-24k.1.land
proposed_with: claude/opus
bead: sase-24k.1
status: done
---

- **PARENT:**
  [202612/bob_task_link_mirroring.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_link_mirroring.md)
- **BEAD:**
  [sase-24k.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-24k/sase-24k.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-24k.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-24k.1.land.md)
- **COMMITS:**
  - [20bbfc9](https://github.com/bobs-org/sase-bob/commit/20bbfc98b7b2c1f0d01b5d2a101a68ea412be8e6)
    — fix(dispatch): repair Bob links when a new bead loses its ID

# Plan: Repair Bob links when a new bead loses its ID, then land sase-24k.1

Epic `sase-24k.1` is verified except for one bug that it caused. This tale fixes that
bug in `sase-bob` and then closes the epic. The epic's plan is
`plan:202612/bob_task_link_mirroring.md`.

## The bug

Two machines can mint the same bead ID before either one pushes. The second one to push
gets its new bead renamed. `draft_in_store` in `src/bob_sase/sase_api.py` writes the Bob
links before that push, and SASE rewrites the old ID only in the renamed bead's own
events. I reproduced both effects with two clones, on sase-bob `7fe7966`:

| Bob has                                           | After the rename                                                                                       |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| New `A — implemented by → B` (or `superseded by`) | `B` says it implements the old ID, which is now **somebody else's bead**. The renamed bead has no link |
| Any other Bob link on the new bead                | The link is right, but its reason still names the old ID                                               |

Phase `sase-24k.1.3` reported the second row as a possible problem (its note 3). The
first row is new.

## The fix (`sase-bob`)

Open the repo with `/sase_repo`. Change only the rare path, so that a normal draft still
pushes once.

1. In `draft_in_store`, remember which links `_write_bob_links` reported as `added`.
2. After `_publish`, when `final_id` differs from the ID the links were written with,
   repair them in a second `bead_store_mutation` with the same arguments as the first,
   so it stays a machine write (`decisions:machine-link-writes-off-primary`). For each
   remembered link:
   - Find the stale copy on the renamed bead (target: the other bead) and on the other
     bead when this store has it (target: `bead:<old id>`). A copy is stale only when
     its origin is `derived` **and** its text equals `link.reason(<old id>)`. Remove it
     with `project.remove_link(holder, target, relation=...)`. Never touch any other
     link: the bead that won the ID may have real ones.
   - Write it again with `_write_bob_links(project, final_id, [link])`.
3. Commit, then publish once more. Do nothing when no link was added.
4. Do the same for the redo repair branch (`repaired`), which writes links too.
5. The repair is best effort. It can never fail or hold the draft, and it does not
   change `published`. A link it could not write again goes into `DraftResult.unlinked`,
   so the hourly late check tries it again.

I tried steps 2 and 3 on the reproduction. All four cases below came out right, and the
second push succeeded.

`add_late_links_in_store` needs no change, because its bead is already published. A
draft whose first push fails outright is renamed later by a sync worker. The dispatch
already holds that request as an ID collision, so leave it alone.

SASE has the same gap for every other writer. That is `sase-24s`, not this tale.

### Tests

Add them to `tests/test_sase_api.py`, with a real rename between two clones of one bare
remote rather than a patched `resolve_created_bead_id`:

- `implemented by` and `tested by`, each in both directions: the link joins the renamed
  bead and its peer, the reason names the new ID, and nothing links to the bead that won
  the ID.
- A hand-made link from the peer to the bead that won the ID survives.
- A repair that raises still returns the renamed bead, and names the link in `unlinked`.
- A draft that is not renamed makes one commit and one push, as today.

Add one bullet about the rename to the link rules in `docs/bob-contracts.md`, under "The
SASE link".

### Checks

- The tests need sase from source: follow the setup at the top of `tests/e2e/README.md`.
  Building `sase-core` there took 16 minutes, so start it first and reuse an existing
  virtualenv when there is one.
- Run `sase tool run check` in sase-bob. Thirteen tests fail there without this change
  too: seven in `tests/test_reactions.py` (`sase-22t`, `sase-22k`) and six in
  `tests/test_macro_workflow.py` (`sase-22u`). Anything else is yours.
- Run `tests/e2e/test_linked_tasks.py` and `tests/e2e/test_real_sase_mirror.py` with a
  debug `bob` built from bob-cli master.
- Never install anything globally (`decisions:global-install-is-human-only`), and never
  edit the vault.

## What the landing already checked

Do not repeat these. They are recorded on `sase-24k.1`.

- All six phases are closed, their commits are on master in sase, bob-cli, and sase-bob,
  and the code follows the four DECISIONS. No phase ended without a commit.
- The plan's six landing checks pass on current master, including the live
  `sase bob mirror` preview of this task and the two cross-project page links.
- The whole sase-bob unit suite and all 107 e2e cases ran. Only the 13 known tests
  failed.
- On a copy of athena's ledger, the late check would add 7 links, one of them
  `sase-24k → bob-cli-15m`. A second pass adds nothing.
- Nothing that landed in the three repositories since the epic started needs to change.
- Every proposed follow-up has an outcome.

## Close the epic

Do this in the same turn as the fix. Do not wait for the commit, its push, or CI.

1. Read `sase-24k.1` again, in case somebody changed it.
2. Run `sase bead epic-symbols sase-24k.1`. It listed nothing at landing. If it lists
   something now, wire the symbol up, make it private, or delete it. Give the Justfile
   line another bead only if a bead that is still open needs it.
3. Record the sponsor's return **before** closing the epic:

   ```bash
   sase bead return sase-24k -o done \
     -s "Bob beads now show their linked tasks, link to their beads, and copy the ones without a bead" \
     -v "Update sase-bob on athena. Within about an hour, sase-24k links to bob-cli-15m on its own, and sase bob doctor reports dispatch.late_links." \
     -e plan:202612/bob_task_link_mirroring.md \
     -e research:202612/bob_task_link_mirroring/bob_task_link_mirroring__final.md
   ```

4. Close the epic with
   `sase bead close sase-24k.1 --note "<the landing checks above, plus what you verified for the rename fix>"`.
   Never use `--force`.
5. Run `just symvision` in sase.
6. Set `status: done` in the frontmatter of the epic's plan file.
   `sase bead read sase-24k.1` shows its path.
7. Read `sase-24k`. SASE normally closes it together with the epic, because it has
   `close_on_delegated_child`. If it is still open, run
   `sase bead close sase-24k --note "<what was verified>"`. It has no parent of its own.

Tell Bryan two things in the final response:

- The live link on `sase-24k` is not there yet, because athena still runs the sase-bob
  from before this epic (`f4851c6`). Only Bryan can update it.
- The first dispatch tick after that update moves the ledger to schema v13. An older
  sase-bob refuses to open it afterwards.
