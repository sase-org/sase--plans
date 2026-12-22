---
tier: tale
title: Opening another workspace's clone must not make its work yours to commit
goal:
  A run that opens another workspace's clone to read it finishes normally, and is never
  told to commit the work of the agent that owns that workspace.
size: medium
proposed_by: bbugyi200.athena.sase-23e--review
proposed_with: codex/gpt-6.3-astra
bead: sase-23e
create_time: 2026-12-22 16:21:16
status: wip
---

- **BEAD:**
  [sase-23e](https://github.com/sase-org/sase--beads/blob/main/pages/sase-23e/README.md)

# Opening another workspace's clone must not make its work yours to commit

Task bead: `sase-23e` (Bob task `sase.md#^fix-bob-cli-13-1-plan`). Failed agent:
`research.bob-cli-13l.plan` on apollo, artifacts timestamp `20261222143129`.

## What went wrong

The agent did its job. It wrote a valid epic plan, and `sase plan propose` staged it.
The run then failed because SASE told it to commit another agent's work, it refused, and
SASE rejected the refusal.

1. The run lived in bob-cli workspace 11. Apollo was under the 20 GB clone floor
   (`workspace.repo_clone_min_free_bytes`), so `sase repo open bob-mac-capture` could
   not clone. The agent opened existing clones read-only instead, with `-w 19`, then
   `-w 18`.
2. `record_opened_repo` (`src/sase/_linked_repo_markers.py`) adds every linked or
   external open to the finalizer scan. It never checks whose workspace was opened.
   Records are keyed by repo name, so workspace 18 replaced workspace 19.
3. `capture_opened_repo_dirty_baseline`
   (`src/sase/llm_provider/commit_finalizer_baseline.py`) is keyed by repo id and keeps
   the first path. It refused to capture workspace 18: "already points at
   …/bob-cli_19/…; refusing to recapture …/bob-cli_18/…". That was saved as
   `baseline_error`, and nothing that adjudicates a deferral reads it.
4. Workspace 18 belonged to `bob-cli-13k`, which had three uncommitted files there. They
   were last written at 19:33 and 20:01 UTC. The agent opened the clone at 20:10.
5. With no baseline for that path, `_path_provenance_by_path` called the files
   `new_since_run_start`, and `_baseline_owned_paths` called them run-owned. So
   `foreign_work` and `belongs_to_another_turn` were both rejected with "the run-start
   baseline shows … were new or changed after this run began". No such baseline existed.
6. The declaration stayed missing, the `commit` finalizer failed, and the staged plan
   was dropped (`handoff_not_adopted`).

The only way to pass was to commit another live agent's half-finished work. The same bad
record also fed other readers: workspace retention held workspace 11 as
`evidence_unavailable` because of workspace 19 paths, and saved a recovery diff of
`bob-cli-13k`'s files.

This will recur. The audit logs hold about 290 explicit cross-workspace opens on the two
machines, and on 2026-12-22 at least three apollo agents used one because the disk floor
blocked their own clone.

## The rule

A run owes commits only for checkouts in its own workspace. Opening a clone that belongs
to another workspace is allowed and audited, but it is an **observed** open: read-only
as far as the commit finalizer is concerned.

An open belongs to the run when any of these holds:

- the normalized opened path is inside the run's bound checkout root
- the host project is the run's project and the workspace number is the run's number,
  with 0 and 1 both meaning the primary checkout (`normalize_workspace_num`)
- the host project is the run's project and `ctx.is_machine_scoped_repo` is true. Every
  accepted workspace selector resolves to the same hidden sidecar path outside the
  checkout (`resolve_checkout_path` and `_repo_inventory_workspaces.repo_clones`).
  Changing `-w` must not change ownership of that path.
- the run's workspace number is unknown. Behavior then stays as it is today.

Anything else is observed, including `-w 0` from a numbered workspace (the user's own
checkout) and another project's workspace that happens to have the same number.

Classify once, when the open is recorded. Dirty-state collection, unscanned-write
coverage, managed-origin restoration, completion preparation, hijack recovery and
external revert use the open markers. Raw-commit absorption reads the baseline directly.
Retention and inheritance read both. Inheritance can even reconstruct a missing marker
from an `opened_repo` baseline. Keep observed opens out of both sources and leave
independently configured scan roots alone.

## Changes

### 1. Record observed opens separately

- Add `src/sase/_observed_repo_markers.py` with the ownership predicate, a writer, and a
  reader for a new artifact file, `observed_repo_workspaces.json`. Key entries by
  normalized checkout path so workspaces 19 and 18 both survive. Store `name`, `kind`,
  `ref` (external), `workspace_dir`, `workspace_num`, `run_workspace_num`, `reason`, and
  `opened_at`.
- A separate file is deliberate. An older reader cannot mistake it for an obligation,
  and rewriting the existing markers cannot drop it.
- Route both recording sites through the predicate: `prepare_opened_checkout` in
  `src/sase/main/workspace_handler_list.py` and `open_external_repo` in
  `src/sase/main/repo_open_external.py`. Preserve the current primary-repo behavior.
  Compare the resolved host project file against `SASE_AGENT_PROJECT_FILE`, or compare
  canonical primary directories using the run's checkout marker. `repo_target_context`
  keeps the host file but sets `project_name` to the repo name. The legacy
  `sase workspace open` can use the sibling's project file instead. Compare
  `linked_host_primary_workspace_dir` to the run project's primary directory there.
- Use the run's nonnegative `SASE_AGENT_WORKSPACE_NUM` and bound checkout.
  `enter_agent_workspace` sets `SASE_ACTIVE_PROJECT_DIR` without setting the number. If
  missing or invalid, consult `agent_meta.json` (`workspace_num`, `workspace_dir`), the
  finalizer's `SASE_GIT_WORKSPACE_NUM` fallback and the bound checkout's marker before
  treating the number as unknown. `resolve_finalizer_project_dir()` can fall back to the
  caller's cwd. A `cd` into a foreign checkout must not override the run binding. Never
  infer the run from the requested `-p` or `-w`.
- Keep the no-op when `SASE_ARTIFACTS_DIR` is absent, including normal detached monitor
  and gate commands. Their workspace hints do not authorize writing the starter's
  markers. Leave `merge_opened_repo_records` on the existing inheritance path, which
  transfers owned records without recapturing baselines.
- An observed open must not write `opened_linked_workspaces.json` or
  `opened_siblings.json`, and must not capture a finalizer baseline. It therefore cannot
  replace the run's own record, or block the baseline of a later open in its own
  workspace.
- Leave the durable `sase repo log` event unchanged.

### 2. Say so at open time

For an observed open, print a stderr note naming both workspaces and, for a different
host selected with `-p`, both projects. Say the checkout is for reading and edits there
are not committed for this run. Suggest `sase repo open <ref> -r "<reason>"` from the
run's workspace when that ref identifies the right repo there. A different project's
bare linked name can point elsewhere. Keep redirect hints consistent with the warning.
Stdout stays exactly the path. The legacy command still runs occupancy checks and
potentially destructive runner preparation before recording. Do not describe that
preparation as read-only or change it here.

### 3. Keep the safety net for real writes

For a dirty file outside the scan roots, `find_unscanned_writes` can report a recorded
absolute `Write`, `Edit` or `NotebookEdit` path. For a different registered workspace of
the current project, the existing sase-core policy answers `open_and_move` when the
inventory matches the checkout. An unknown checkout or another project without a usable
GitHub remote can get `relocate_or_discard`. Keep the existing advisory and its limits
(including the candidate cap, relative paths, deletions and shell edits). No sase-core
change or pin bump is planned.

### 4. Never cite a baseline that does not exist

A run's own open can still fail baseline capture, for example on a baseline file write
error. When the opened record carries `baseline_error` and no baseline record covers its
normalized checkout path:

- `_path_provenance_by_path` in `declaration_context_evidence.py` reports
  `provenance_unknown`;
- In `declaration_deferrals.py`, reject `foreign_work` and `belongs_to_another_turn`
  with the direct write evidence when present, otherwise explain that capture failed and
  ownership cannot be verified. Bypass the false baseline attribution. Accepting on
  absent tool evidence would let a shell edit through.
- `_path_provenance` in `declaration_recovery_evidence.py` uses its unknown label.
  Adjust `_provenance_section` too. A baseline for a different repo currently makes the
  recovery brief claim that every listed path is this run's work.

Use one shared helper for the three. A covering record wins even with empty
fingerprints. Without a recorded capture failure, keep current behavior, including the
distinction between a missing baseline file and a valid file missing one checkout.

### 5. Show observed opens in the TUI without claiming their diffs

- `src/sase/ace/tui/opened_workspaces.py` also loads observed records, adds the new file
  to its mtime cache keys, and sets an `observed` flag on the event. Cover both loaders.
  Session deduplication by `(member.cache_key, name)` would lose one of the two opens.
  Include the checkout path.
- Mark observed rows read-only in WORKSPACES and in the tmux chooser
  (`agent_workspace_tmux_modal.py`), which consumes the same cached events. Include the
  workspace number because `_workspace_path_display` shortens both long paths to the
  same repo basename.
- `_linked_deltas.py` uses only owned events. Apply the event limit after excluding
  observations so they cannot displace an owned diff.

### 6. Update the guidance

- Align the open and commit guidance in `src/sase/macros/skills/sase_repo.md` and
  `sase_final.md`. Treat observed checkouts as read-only. If you edited one, move only
  your changes to your own checkout and preserve the other agent's work.
- `docs/reference/agents/workspaces.md` and `docs/reference/config/finalizers.md`: the
  same rule where they describe open markers and what `builtin@commit` checks.
- Do not deploy generated skills from this change. That happens after it lands.

No feature flag: this fixes wrong ownership and leaves no old branch callers need.

## Tests

- **The incident, end to end.** Real git repos; a run in workspace 11 opens a linked
  repo with `-w 19` and then `-w 18`, where another agent has dirty files. Change those
  files again after the open. `publish_final_context()` reports no obligation for that
  repo and `submission_required` is false. This must fail on today's code.
- **Predicate table.** Own number, 0 and 1, `-w 0` from a numbered workspace, same
  number in another project via `-p`, path inside the checkout, and a machine-scoped
  sidecar with different selectors. Test missing or invalid numbers with and without a
  recoverable run binding, including a changed cwd.
- **Own record survives.** Open the run's own clone, dirty it, then open another
  workspace's clone of the same repo. The own clone is still an obligation. Repeat in
  the other order and check that its baseline is captured. Cover linked and external
  repos.
- **Direct write.** Use absolute `ToolUse` paths in `tool_calls.jsonl` and registered
  workspace inventory for linked and external clones. Assert `open_and_move`, the right
  target and no obligation. Cover the fallback for a missing inventory match.
- **Raw commits.** Set `SASE_AGENT_TIMESTAMP` so absorption runs. Make a local-only
  commit without an agent trailer after a single observed open, starting from a real
  `HEAD`. Assert no absorption and unchanged `HEAD`. A foreign-agent trailer alone
  already exempts a commit.
- **Retention** ignores observed checkouts, including ones that have since been deleted.
- **Inheritance.** Check both marker files and the baseline. A same-workspace successor
  inherits the owned checkout alone. Monitor and gate commands without an agent artifact
  root still write no markers.
- **Failed baseline capture** gives `provenance_unknown` and accurate recovery text.
  Reject both ownership deferrals with and without direct write evidence. Check a valid
  empty fingerprint map still wins over a stale error. The existing deferral and
  historical-refusal tests pass unchanged.
- **CLI.** Cover both open commands, including a legacy sibling with its own project
  file. The note goes to stderr, stdout is only the path, and an own-workspace open
  prints no observation note. Check the durable audit event in both cases.
- **TUI.** Both observed paths survive alongside an owned open of the same name, refresh
  when the file changes, show as read-only and stay out of linked deltas.

## Verify and finish

1. Read `ace.md`, `tui.md`, `docs_writing.md`, `generated_skills.md`, and
   `lint_and_test.md` with `/sase_memory_read` before touching those areas.
2. Run `just install-venv` if needed, then the focused tests, then `just fmt` and
   `sase tool run check`. No golden contains an observed row, so none should change. If
   rendered output does change, run `just fix-tui-screenshots` and inspect the result.
3. The implementing agent records the return before closing the bead. The host creates
   the commit after the declaration, so use an available SASE evidence ref or explain
   why no evidence ref is available with `-n`.

   ```bash
   sase bead return sase-23e -o done -s '<what changed>' -v '<how Bryan checks it>' -e '<evidence ref>'
   ```

   When `sase-23e` is the assigned bead, close it through `/sase_final` with
   `bead_action: "close"` on the primary commit. If the coder has no bead binding, use
   `sase bead close sase-23e --note "<what you verified>"` after the return.

## Governing decisions

- `decisions:host-owned-completion`: the host still decides what must be committed. This
  corrects its evidence and gives agents no new way to skip their own work.
- `decisions:handoffs-end-through-host-completion`: adoption stays fail-closed. The
  staged plan was lost to a false obligation, so the obligation is what changes.
- `decisions:rust-core-required` keeps coverage and repair policy in sase-core. The
  Python host records checkout evidence and reports capture failures.
- `decisions:project-labels-never-keys` requires display names in the cross-project
  warning. Use project keys only for identity comparisons.
- `decisions:guarded-recipes` and `decisions:check-full-is-explicit` govern the
  `sase tool run check` verification step.

## Out of scope

- **The lost plan.** It is intact on apollo at `~/.sase/plans/202612/task_todos_1.md`.
  Bryan can have it re-proposed; this work does not relaunch it.
- **Workspace 18's `bob-mac-capture` files.** They belong to `bob-cli-13k`. Leave them.
- **The disk floor.** It worked as designed, and apollo is back above it (27 GB free).
