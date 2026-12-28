---
tier: tale
title: Turn CI green after usage pacing, and land the epic
goal:
  The marker audit and the Archive help golden pass again on master, and epic sase-262.1
  and its sponsoring task sase-262 are closed.
size: small
proposed_by: bbugyi200.athena.sase-262.1.land
proposed_with: claude/opus
bead: sase-262.1
status: done
---

- **PARENT:**
  [202612/usage_pacing.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_pacing.md)
- **BEAD:**
  [sase-262.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-262/sase-262.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-262.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-262.1.land.md)
- **COMMITS:**
  - [25266b3](https://github.com/sase-org/sase/commit/25266b39a806bb750105bd5e285a61141d34ac5b)
    — test(usage): cover queued model metadata reads and refresh Archive help

# Plan: Turn CI green after usage pacing, and land the epic

Epic `sase-262.1` lets the weekly allowance pick the model behind a size alias. All nine
phases are done and checked. Note 1 on the epic holds the landing check and the
follow-up triage. Two small leftovers of the epic keep CI red. This tale fixes them and
closes the epic.

Nothing about pacing itself changes. `decisions:usage-pacing` and
`decisions:size-alias-effort-ladder` hold as written, and no memory note changes.

## Fix 1: the marker audit

`tests/test_agent_artifact_marker_path_passing_audit.py` keeps a reviewed list of
functions that pass a tracked marker path to another function. The epic added one and
did not list it: `queued_model_alias` in
`src/sase/ace/tui/widgets/prompt_panel/_agent_model_pacing.py`. It only reads
`agent_meta.json`, so it needs an exemption and not a code change. The test has failed
the Master Gate on every finished run since `8f5ff0232a`.

Add this entry to `_REVIEWED_PATH_PASSING_CONTEXTS`, just before
`src/sase/ace/tui/widgets/decks/record/facts.py:_load_chat_path`:

```python
    "src/sase/ace/tui/widgets/prompt_panel/_agent_model_pacing.py:queued_model_alias": PathPassingReview(
        exemption=(
            "Read-only Context card enrichment: agent_meta.json is read to learn "
            "whether a queued agent's model reservation is still provisional; no "
            "marker is written."
        ),
    ),
```

## Fix 2: the Archive help golden

The epic added the row `,m P  Usage pacing and hand over` to the help window. The golden
`tests/ace/tui/visual/snapshots/png/agents_archive_help_120x40.png` was not updated, so
Full CI fails on it. Update only that image:

```bash
just fix-tui-screenshots -- \
  'tests/ace/tui/visual/test_ace_png_snapshots_agents_archive_states.py::test_archive_help_png_snapshot'
```

Look at the new image. The right column should sit exactly one line lower than before,
with nothing else changed.

Do not run the full visual suite. It takes about an hour, and the landing check already
ran it on `b8077c8fa2`: 1,251 goldens matched, and this was the only stale one.

## Check

Both fixes were tried on `9498bdf2da` and reverted: the audits passed, and the new image
was the same as the one from the full run.

1. Run `sase repo open -r "Symvision needs the sase-bob checkout" sase-bob`. Without it,
   the check stops at Symvision on six sase-bob references (`sase-20b`).
2. Run both marker audits: `tests/test_agent_artifact_marker_path_passing_audit.py` and
   `tests/test_agent_artifact_marker_mutation_audit.py`.
3. Run `sase tool run check`. Do not run `just check-full`.

## Close the epic

Do this in the same turn, once the check passes. Nothing here needs the SHA, push or CI
result of this work. All follow-ups are already triaged in note 1 of `sase-262.1`, so do
not file them again.

1. Run `sase bead epic-symbols sase-262.1`. There were none at planning time. If one is
   listed, resolve it, or re-key its Justfile line to a bead that is still open and
   needs it.
2. Record the return of the sponsoring task. It must come before the close, because
   `sase-262` requires a return and closes together with this epic. Open the research
   sidecar first (`sase repo open -r "The return cites its report" sase--research`),
   because the second ref does not resolve in a workspace without it:

   ```bash
   sase bead return sase-262 -o done \
     -s "Usage pacing picks size-alias models from weekly allowance when each agent starts" \
     -v "Run sase update and restart the TUI. Run sase usage pace, then open Launch Control (,m), press P, and choose Hand over. The size rows should then read paced." \
     -e plan:202612/usage_pacing.md \
     -e research:202612/usage_paced_size_aliases/usage_paced_size_aliases__final.md
   ```

3. Close the epic: `sase bead close sase-262.1 --note "<what you verified>"`. Say that
   note 1 holds the landing check and the triage, and that this tale closed the two gaps
   it names. Never use `--force`.
4. Run `just symvision`.
5. Set `status: done` in the frontmatter of the epic's plan file.
   `sase bead read sase-262.1 -r "Need the plan path"` prints its path under EPIC PLAN.
6. Closing the epic should close `sase-262` as well. Check with
   `sase bead read sase-262 -r "Did the delegated close go through?"`. If it is still
   open, confirm that the return is recorded, then run
   `sase bead close sase-262 --note "<what you verified>"`. It has no parent, so stop
   there.

End with a summary that tells Bryan three things:

- The sase installed on athena was at `63ce7afed` at planning time. That is older than
  the choice at agent start, the pacing section in Launch Control and Hand over, so run
  `sase update` first.
- Pacing is on in his config, but temporary overrides on `@large`, `@medium` and
  `@small` and Claude's soft disable still hold it back. **Hand over** (`,m`, then `P`)
  clears them after one confirmation.
- Pacing cannot create allowance, and the same size may run a different model an hour
  later. The agent's Context card says why each model was picked.
