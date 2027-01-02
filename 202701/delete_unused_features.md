---
tier: legend
title: Delete the unused features the critique named
goal: "Every deletion the sase_delete_things critique recommends has landed or is listed
  with the reason it waits, everything that shares code with a deleted feature still
  works, and a report in the research repo shows what went, why, and how many lines left
  each repo.

  "
research:
  - ref: research:202701/what_sase_should_delete/what_sase_should_delete.md
    why:
      Sets what to delete, what to keep, what has to wait, and which deletions come
      first
  - ref: research:202701/what_sase_should_delete/what_sase_should_delete__cld.md
    why: Gives the named macro list and the parts of remote machines that must survive
decisions:
  apollo_view:
    ask: How much of remote machines should go, given athena still has apollo enrolled?
    choices:
      everything:
        Remove all remote features and watch apollo in its own TUI, Obsidian or Telegram
      keep_viewing: Keep read-only rows and the fleet services they need
    default: everything
    why:
      You wrote the task to delete it, and only one visit to the Machines tab is on
      record
    answer: everything
  retirement_notes:
    ask:
      Supersede both goal decisions and correct the linked glossary entries for goals
      and retired panes?
    default: true
    memory:
      - decisions
      - decisions:goal-ledger
      - decisions:goals-host-binds
      - glossary:goal
      - glossary:artifact
      - glossary:artifact-reference
      - glossary:nav-item
      - glossary:nav-section
    corrects: The host binds every LLM turn to exactly one goal before spawn.
    answer: true
  artifact_note:
    ask: Remove goals from the generated artifact guide?
    default: true
    memory:
      - sase_artifacts.md
    corrects: Patches, stitches, goals, and indexed files all count.
    answer: true
  repeat_note:
    ask: Remove `%repeat` from the macros note?
    default: true
    memory:
      - macros.md
    corrects: k serial, auto-wait-chained runs
    answer: true
phases:
  - id: telegram
    title: Make Telegram launches independent of the repeat helper
    depends_on: []
    size: small
    description: "telegram: free sase-telegram from repeat_launcher before its removal."
  - id: repeat
    title: Delete `%repeat` and the two eval macros
    depends_on:
      - telegram
    size: medium
    description:
      "repeat: remove %repeat, STOP handling and both eval macros in sase and sase-core."
  - id: personal_macros
    title: Delete 20 personal macros
    depends_on: []
    size: small
    description:
      "personal_macros: remove the 20 named macros in chezmoi and verify retained
      callers."
  - id: goals
    title: Delete the goals ledger
    depends_on:
      - repeat
    size: medium
    description:
      "goals: remove the ledger, CLI, sync and Rust domain. Preserve recovery."
  - id: panes
    title: Delete the Files and Agent panes
    depends_on:
      - repeat
    size: medium
    description: "panes: drop both panes and flags. Keep links and Archive working."
  - id: patch_review
    title: Delete automatic Patch review
    depends_on:
      - repeat
    size: xlarge
    description:
      "patch_review: plan and land the child epic. Preserve PR detection and cleanup
      jobs."
  - id: tmux_agent
    title: Delete `sase tmux-agent`
    depends_on:
      - goals
    size: medium
    description:
      "tmux_agent: remove the command, dialogs, config and provider hook. Keep doctor
      working."
  - id: repro
    title: Delete `sase repro`
    depends_on:
      - tmux_agent
    size: medium
    description: "repro: remove the command and keys without changing agent loading."
  - id: saved_views
    title: Delete saved queries and saved agent groups
    depends_on:
      - panes
    size: medium
    description:
      "saved_views: drop saved slots and manual groups. Keep history and recent revival."
  - id: snippets_panel
    title: Delete the Snippets panel
    depends_on:
      - panes
    size: medium
    description: "snippets_panel: drop the panel. Keep saving, expansion and the CLI."
  - id: revert
    title: Delete agent revert, Patch revert and restore
    depends_on:
      - patch_review
    size: medium
    description: "revert: remove manual revert and restore. Preserve sibling reverts."
  - id: editors
    title: Delete the routine and bead editors in the TUI
    depends_on:
      - saved_views
    size: medium
    description:
      "editors: remove routine, job and bead editors. Keep notes and shared actions."
  - id: remote
    title: Delete remote machines
    depends_on:
      - repro
    size: xlarge
    description:
      "remote: plan and land the selected child epic scope. Preserve mobile and SSH."
  - id: memory_panel
    title: Delete the Memory panel
    depends_on:
      - snippets_panel
    size: large
    description:
      "memory_panel: plan and remove the panel. Keep shared readers and previews."
  - id: launch_syntax
    title: Delete `%hide`, `%tab` and the tribe dialog
    depends_on:
      - remote
    size: large
    description:
      "launch_syntax: plan and retire both directives and the dialog. Preserve agent
      tabs."
  - id: console
    title: Delete the `:` console
    depends_on:
      - editors
    size: medium
    description: "console: retire the console once Show Bead works independently."
  - id: evidence
    title: Publish the deletion report
    depends_on:
      - personal_macros
      - revert
      - memory_panel
      - launch_syntax
      - console
    size: medium
    description:
      "evidence: verify the results and publish the illustrated report with git counts."
proposed_by: bbugyi200.athena.sase-2be--review
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-2be
decided_by: reviewer
decided_via: tui
create_time: 2027-01-01 21:05:33
status: wip
---

- **PROMPT:**
  [prompts/202701/delete_unused_features.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202701/delete_unused_features.md)

# Delete the unused features the critique named

Start with Telegram, then remove `%repeat` and both eval macros. Personal macros can go
in parallel. Patch review and remote machines get child epics. Each worker follows the
shared rules and its phase below. The illustrated report comes last.

The file estimates cover about 95,000 Python lines and 53,000 Rust lines including Rust
tests. The report will measure what actually lands.

## Where this differs from the report

- **Keep `research_and_plan`.** Added Dec 31, it serves `rap`, `rapp` and `rapb`. That
  leaves 20 personal macros to delete.
- **Agent tabs stay.** Move placement out of prompt text before removing `%tab`.
- **Only hand-saved agent groups go.** Recent dismissals share the dialog and storage
  code but have their own directory.
- **The Memory panel is about 17,000 lines.** Shared files feed agent detail and stay.

## What waits, and what stays

| Feature                                                                                                                  | Why it is not deleted here                                      |
| ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| Statistics tab                                                                                                           | The report decides on it after the Footprint review             |
| `sase migrate`                                                                                                           | Its epic, `sase-x7`, is still open                              |
| Plans and Research panes                                                                                                 | Footprint drops every open of them, so there is no evidence yet |
| Agent hijack, `sase agent hold`, `split_file`, editor support, Qwen and OpenCode, GitHub mirrors, unrelated sunset flags | The report says to keep them                                    |

Only Bryan edits the vault. The critique suggests cancelling `^delete-agent-hijack` and
`^vcs-tab`, holding `^task-groups`, dropping `^named-auto-profiles` and settling the
blocked `sase_remote` and `sase_goals` tasks.

## Rules for every deletion

1. **Recheck use.** If Bryan used a feature after Jan 1, 2027, defer that feature and
   record the evidence. Verify the action first. Footprint counts Files at startup and
   save-group presses that never opened a dialog.
2. **Migrate callers, then delete outright.** Leave a clear error for retired commands
   and directives. Reject aliases too (`%r`, `%h`), in both Rust launch planning and
   Python's `_DEPRECATED_DIRECTIVE_MESSAGES`. Test that nothing launches. Retire only
   unused keymap actions in `_RETIRED_APP_KEYS` or `_RETIRED_LEADER_KEYS`.
3. **Check other repos before removing a name.** Use `/sase_repo` for sase-core,
   sase-github, sase-telegram, sase-nvim, sase-bob, sase-research-artifacts,
   sase-listen, chezmoi, bugyi-chops, bob-cli and sase-spotify. Land plugin fixes
   compatible with old and new SASE before dropping their imports.
4. **Keep shared behavior in Rust** (`decisions:rust-core-required`). Remove Python
   calls and probes in `tools/validate_sase_core_rs` with or before binding removal.
   Mark breaking core changes. When both repos change together the host commits core
   first and updates `sase-core-revision.txt` (`decisions:host-owned-completion`).
5. **Old records must still load.** Keep readers for statuses, metadata fields and
   project file sections that exist on disk.
6. **Retire only feature-specific tests.** Add regression tests for surviving callers,
   including old records and shared keys.
7. **Clean every registry.** That covers default config, schema, keymaps, help,
   completion, skills, docs with redirects, and a short note under
   `docs/reference/upgrading/`. Run `just fix` for generated catalogs and
   `just fix-tui-screenshots` for changed views. Use `sase tool run check` in each
   guarded repo (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
   Deploy generated skills only from landed sources.
8. **Identify each change.** The host commits per repo. If a phase covers several
   features, list the paths or hunks for each and mark shared edits once.
9. **Leave a ledger note on the phase bead** for the report, in this form:

   ```text
   DELETION LEDGER: <feature, removed or deferred>
   scope: <repo, starting SHA, paths and any shared hunks>
   gone: <what a user can no longer do>
   instead: <what to use now, or "nothing">
   why: <the evidence, in one line>
   kept: <shared code that stayed, and who uses it>
   ```

Child plans carry these rules forward and ask about affected memory. Apply accepted
corrections only as each feature goes. Republish with `sase memory init`.

## Phase telegram

Every launch imports `extract_repeat_and_name` in `inbound_handlers/agent_launch.py`.
Decouple the plugin before deleting the module. Test ordinary launches, per-model
notifications on fan-out and a useful error if directive parsing fails. Include this
commit under `repeat` in the report.

## Phase repeat

Delete `src/sase/agent/repeat_launcher.py`, `src/sase/axe/run_agent_repeat_stop.py`,
`src/sase/axe/run_agent_runner_repeat.py`, `eval_ifs_loops.yml` and `eval_parallel.yml`,
then the parsing, fan-out, naming, completion and editor support for the directive in
sase and sase-core.

- **Check preview and execution together.** Cover `launch_slots.py`, project fan-out,
  bead swarm checks and Telegram with the new parser.
- **`repeat:` in YAML workflows is a different feature and stays.**
- **Keep the `STOPPED` status and the reader for `repeat_stopped`.** Canceled queue
  entries use the status, and old rows would turn into DONE.
- **`STOP` becomes an ordinary variable.** Remove its section from the `sase_var` skill
  source and its mention in `sase_run`.

> [!decision] repeat_note Remove `%repeat` from its row and the `%hold` restriction in
> `macros.md`. Keep the restriction on `%dispatch` until that phase lands.

## Phase personal_macros

In chezmoi, edit `home/dot_config/sase/sase.yml`.

- **Delete these 20:** `bd/review_tasks`, `codex3`, `m_agy`, `m_agy_pro`,
  `m_agy_pro_flash`, `m_cheap`, `m_codex`, `m_fable`, `m_flash`, `m_opus`, `m_qwen`,
  `m_sonnet`, `m_spark`, `nvim`, `perf`, `prs/compare`, `rchat`,
  `review_research_comments`, `split_epic`, `tale`.
- **Keep:** `actstat`, `bea`, `beau`, `codex`, `grill`, `if_so_plan`, `m_opus_codex`,
  `m_opus_sonnet`, `m_swarm`, `research_and_plan`.

Check that no kept macro, snippet, routine or Bob recipe names a deleted one. The
`snipstop` snippets named `nvim`, `perf` and `rchat` are separate and stay. Confirm that
the edited file still loads and preserves all other entries, including newer ones.
Follow chezmoi's post-commit apply instructions.

## Phase goals

Delete `src/sase/goals/`, the three `goal` CLI modules, `core/goal_ledger_facade.py`,
`artifact_providers/builtin_entry_goal.py`, `tools/goal_ledger_bench` and its recipe,
the `goals` config, and the Rust `goal` domain with its 18 bindings.

- **Recovery copies goal metadata.** Remove the check in `agent/hijack/` before its
  writer and drop the copy in `axe/`. Test acknowledgements with and without
  `goal_verified` in Python and Rust. Keep bead, scope and workspace checks.
- **Keep historical `goal:` references parseable.** Move `parse_goal_id` out of
  `goal/ids.rs` first. `artifact_ref/mod.rs` calls it. Retire live reads, completion and
  prompt expansion with a clear message.
- **Leave old stores alone.** Keep excluding `goals/` from bead commits. Remove goal
  reconciliation from sidecar auto-sync and `_artifact_link_publication_retry.py`
  without disturbing link publication (`decisions:machine-link-writes-off-primary`).
- **Plan frontmatter `goal:` is unrelated and stays.**

> [!decision] retirement_notes Write a decision record saying goals were removed, why,
> and what would bring them back. Mark `decisions:goal-ledger` and
> `decisions:goals-host-binds` as superseded without rewording them. Correct the
> artifact entries and mark `glossary:goal` retired for old links.

> [!decision] artifact_note Remove goals from `memory-sase-artifacts.template.md` and
> regenerate the guide.

## Phase panes

Delete the Files pane (`files_*` widgets, its filter bar, actions, relations and query
profile) and the Agent pane (`agents_*` widgets, actions, relations and retirement
notice). Commits, Patches, Beads, Plans and Research stay.

- **Drop both flags and close their beads together.** Use the pane deletion clause of
  `sase-1nu` for `artifacts_files_pane`. Keep the On behavior of
  `artifacts_agent_pane_retired` (`sase-1kb`).
- Route agent links to Agents or Archive and file links to the pager. Remove the flag
  checks in `sase artifact pane show` too.
- **Stale pane ids fall back to Commits,** including the old alias `other`.
- **Keep the Agent query migration working.** Remove its flag guard in
  `_agents_pane_query_migration.py`. Test an unmigrated history and saved slots before
  closing `sase-1kb`, and check that no golden still shows the pane.
- **Keep what others use:** the `agents` query profile (`sase agent search`),
  `query_artifact_files`, `sase.agents.catalog`, the archive revive code, and the
  `files` and `agents` link identities. Also keep `agents_filters`, `agents_refresh`,
  `agents_retry` and `agents_copy_reference`, which belong to the Agents tab.

> [!decision] retirement_notes Remove the two retired pane examples from
> `glossary:nav-item` and `glossary:nav-section`.

## Phase patch_review

This commissions a child epic. It removes about 17,000 lines under `src/sase/ace/hooks`,
`ace/mentors`, `ace/comments`, the scheduler runners, the `axe` runners, the TUI dialogs
and the `mentor`, `make_mentor_changes` and `fix_hook` macros. It also removes
`sase comments` and the public mentors guide.

Keep PR and issue mirrors, merged and closed PR detection, commit hooks and file hooks.
Keep `h` and `H` for folding on Agents, Services and Artifacts despite the
`hooks_or_collapse` names.

Plan around these, in this order:

1. **Move shared helpers first.** Keep `is_process_running` for hijack and cleanup,
   timestamp and duration helpers for search and runners, and
   `hooks.history.get_last_accepted_history_entry_id` for proposal acceptance. Test
   mail, rebase, sync and ordinary agent kills after removing hook cleanup.
2. **Free sase-github.** `workspace/submit.py`, `ace/archive.py` and `ace/revert.py`
   call hook cleanup. Remove those calls and the hook reset in `ace/restore.py` before
   deleting their imports. Revert and restore still run until the next phase.
3. **Separate the merged-PR check.** `pr_submitted_checks` starts the check, but
   `pending_checks_poll` applies the result and sits in the `hooks` routine. Keep that
   job plus `suffix_transforms`, `orphan_cleanup` and fast `stale_running_cleanup`. Test
   that a merged PR moves its Patch to Submitted. Retire the separate `comments`
   routine.
4. **Delete the feature.** Remove `default_hooks` from this repo's `sase/sase.yml`, and
   look for it in the other enabled projects. Retire the `$$$` and `@@@` query
   shorthands, including their short and negated forms. Keep `!!!` for status and stitch
   errors and handle stored queries such as `!@$` without breaking startup.
5. **Keep `HOOKS`, `COMMENTS` and `MENTORS` as known section names in both parsers,**
   and skip their contents. A parser that does not know them reads mentor lines as
   stitches.
6. **Then trim sase-core.** Unknown `axe` keys are fatal there, so Python's default
   config and overlays must drop `max_hook_runners` and `max_agent_runners` before Rust
   does. Check doctor, scheduler status and job context consumers. Include a memory
   decision for the section list in `glossary:patch`.

Check whether `sase-28m`, a bug in these writers, closes with the feature.

## Phase tmux_agent

Delete `src/sase/tmux_agent/`, `config/tmux_agent.py`, the CLI handler and parser, both
dialogs and the `tmux_agent` config.

- `doctor/checks_deep_terminal.py` imports `parse_tmux_version`, so move that function.
- The `llm_interactive_cli` plugin hook has no other caller. Delete it with its eight
  provider implementations, and remove it from the plugin API page.
- The tmux binding in chezmoi runs its own script and is not affected.

## Phase repro

Delete `src/sase/ace/tui/repro/`, `actions/repro.py`, the CLI handler and parser, the
`,B` and `,T` keys and `ace.repro_output_dir`.

- Remove its calls in `_loading_disk_delta.py`, `_loading_disk_full.py` and
  `_loading_apply.py` without changing what those loaders return.
- Remove the `record_agents_tab_loader_result` mocks in six surviving test files.

## Phase saved_views

**Saved queries.** Remove `#N` slot edits, the `*` picker and `0` plus a digit for
recall. Move `load_last_query` and `save_last_query` out of `ace/saved_queries.py`. In
`main/parser_ace.py`, drop `load_first_saved_query` so startup uses the last query or
`!!!`. Keep history navigation and its migration, which must stop importing saved slots.
Leave user files on disk.

**Saved agent groups.** Delete `save_marked_agents` (`s`), its dialog and saved list.

- Test kill, dismiss, restart and `!R` revival. Keep the shared Rust store and fix the
  binding probe in `dismissed_agent_groups.py` before dropping any save API. It probes
  `save_dismissed_agent_group` even for recent dismissals.
- Keep `apply_jump_hint_prefix`, which about ten other panes import.
- Leave the one group saved on Jul 12 on disk, and mention it in the ledger note.

## Phase snippets_panel

Delete `modals/snippets_panel*.py`, `snippets_panel_catalog.py`,
`_prompt_bar_snippets_panel.py`, `gT` / `Ctrl+G T`, the `snippets:` key scope and its
tab in the Config hub.

Keep save as snippet in the composer, snippet expansion, `sase snippet`, and the
`snippet_*` dialogs that saving uses. `trail_strip.py` stays because the pager imports
it.

## Phase revert

Delete `sase revert`, `sase restore`, `sase agent revert`, `sase patch revert`,
`sase patch restore`, the `,r` key, its dialog and the `revert_agent*` execution code.

- **`ace/revert.py` stays, trimmed.** When a Patch moves from Draft to Ready, SASE
  reverts its siblings through `revert_patch`. Renames use `update_patch_name_atomic`.
- **Guard both status paths.** Refuse manual transitions to Reverted or from Reverted to
  WIP, Draft or Ready in single and bulk actions and `sase patch status`. Its
  `_run_status` passes `validate=False`. Test that sibling reverts and archive still
  work.
- Keep parsing `Reverted` and `Archived`. Move `agent_is_reverted` out of
  `revert_agent_marker.py` so old rows still show their `revert_result.json` marker.
- Update the `sase_patches` skill source.

## Phase editors

**Routine and job editor.** Delete `actions/axe_config_actions/`, `axe_entry_*.py`,
`axe_add_modals.py` and the Services bindings for `a` and `e`. Update onboarding. Keep
`config_commit.py`, `property_picker_modal.py` and other uses of `e`.

**Bead dialogs.** Delete create, edit, close and snooze. Remove only their key actions.

- Keep adding notes and the audience toggle, which share
  `_artifacts_beads_mutations.py`.
- Keep `BeadCloseModal`, `find_agents_to_stop` and `_submit_bead_close`. The dialog for
  stranded work uses them.
- Keep `c` to reopen a closed bead and `z` to pause or resume a standing task. These use
  separate dialogs. Keep the status key and issue actions too.

## Phase remote

The full child epic covers about 21,000 Python lines and 42,000 Rust lines.

> [!decision] apollo_view = everything Delete `%dispatch`, `sase machine`, the Machines
> tab, remote rows and dialogs, fleet and federation code and `dispatch` config. Athena
> stops showing apollo's agents.

> [!decision] apollo_view = keep_viewing Keep enrollment, remote rows, machine tabs,
> config, credentials and the fleet reads they need. Remove remote launch, stop, retry,
> fork and prompt answers, including `/api/fleet/v1` launch, mutate and
> attention/resolve. Keep credential management.

Keep all `/api/v1` mobile routes including launch, pairing, gate answers and capacity.
Preserve SSH for `sase sudo` and `sase screenshot`, machine names in agent ids, Bob's
own `bob_sase.dispatch`, page publication (`decisions:agents-sync-publish-only`) and
per-machine Telegram bots (`decisions:one-telegram-bot-per-machine`).

Apply the selected scope to every step, including cleanup.

1. **Move the SSH helpers** (`ssh_target.py`, `ssh_login_shell.py`,
   `validate_ssh_target`) to a neutral package. They must accept plain SSH names without
   an enrolled machine.
2. **Make `%dispatch` fail loudly before anything else goes.** An unknown directive is
   left in the prompt, so `%dispatch:apollo` would quietly start the agent on this
   machine. Test typed prompts and replay of saved launches with `dispatch_target`
   before deserialization can discard it. Neither may spawn a local agent.
3. **Separate shared TUI code.** Preserve the tab picker, focus, preview and `%auto`
   validation in `_prompt_input_bar_dispatch.py`. Decouple local tabs in
   `agent_tabs_settings.py` from dispatch config. Test loaders with old remote rows.
4. **Remove launch code and stale attachment advice.** For full removal also drop
   `sase init machine`, enrollment in `sase init -a`, dispatch doctor checks, the
   top-level `dispatch` block in chezmoi, `ace.agent_tabs.machine_tabs` and the fleet
   API. Test local onboarding and editor completion.
5. **In sase-core, move the shared pieces first.** `gateway_main` starts the mobile
   gateway but is defined in `sase_core_py/src/fleet/mod.rs`. Agent liveness, the
   capacity route and the gate handlers also borrow fleet code. Keep the mobile contract
   tests green. Update release checks if the federation worker goes.
6. **Clean up what is left on disk.** The child plan lists each path, including stored
   credentials, for approval. It must never touch `~/.sase/mobile_gateway/devices.json`
   or `pairing/`.

Two wishes in `^replace-remote-machines` stay unmet: one machine owning all
notifications, and a jump to the right tmux tab. Say so in the ledger note.

Keep the `fleet` field on `/api/v1/health` unless phone and Obsidian compatibility is
verified. Request memory decisions for `dispatch.md`, its references in `macros.md` and,
on full removal, both linked machine and agent tab glossary entries.

## Phase memory_panel

Plan, then delete `modals/memory_pan*.py`, `modals/_memory_pan*.py`,
`memory_panel_catalog.py`, `_prompt_bar_memory_panel.py`, `gm` and `gG` (also `Ctrl+G m`
and `Ctrl+G G`), the `memory:` key scope, and the Config hub tab, badge and timer.

- **Keep** `memory_history.py`, `memory_reads.py`, `glossary_reads.py`,
  `glossary_catalog.py` and `memory_project_chip.py`. The agent detail panel, composer
  highlighting and the Statistics tab use them.
- **Keep** the startup warmup for memory history, the glossary preview, and every
  `sase memory` command.
- `checks_config_keymap_glossary.py` tells users to move keys to the `memory` scope, so
  it must go or change.
- Tell users to edit notes in their editor and run `sase memory init`. This replaces the
  plan in `sase_better_config` to move the panel.

## Phase launch_syntax

Plan, then delete `%hide`, `%tab` and the "Tribe & Tab" dialog on `N`.

- **Carry the tab as launch data.** Both wire types already have
  `AgentUnitWire.agent_tab`. Carry it from the composer through admission to runner
  metadata. Preserve the difference between inheriting and explicitly choosing `main`.
  Test parent and session placement, fan-out, named tabs, `tab:` queries and
  `sase agent tab`.
- **Remove the parser and the writer in sase-core together.** `admission.rs` also writes
  `%hide` into admitted prompts.
- **Saved prompts may hold either directive.** On fork and retry, migrate active syntax
  only. Preserve tab placement and literal examples. Reject new uses.
- **Keep hidden workflows, auto-dismiss, old hidden rows and the reveal action.**
- Keep `%id(tribe=…)`, `%clan(…, tribe=…)`, `#tribe` and `sase agent tribe`. Document
  how to move agents and which clan actions lose their only UI.
- Keep the launch tab picker on `gb` / `Ctrl+G b`. Request memory decisions for
  `macros.md` and `glossary:agent-tab`, plus `glossary:machine-tab` if it survives.

## Phase console

Verify the shipped Show Bead key from `sase-2ba` opens the selected agent's bead card
without the console. Until it does, keep the console, record a typed `NO_COMMIT_REASON`
and leave a `PROPOSED FOLLOW-UP:` note. Once verified, delete
`src/sase/ace/tui/command_line/`, its history, proc and completion code, the
`command_line:` key scope and the Rust command-line grammar.

- The command palette falls back to the console when nothing matches, and the Procs tab
  can open one of its blocks. Both need a plain result instead.
- Move `middle_truncate`, which the agent archive imports, and keep `shlex_quote` in
  sase-core, which pairing uses.
- Keep reading stored console procs. The `/` search bar and the pager's goto line are
  separate features.
- `init -a` was the other command in its history. The ledger note says to run
  `sase init -a` in a shell.

## Phase evidence

**Verify first.** Check every phase and child epic against the critique. Exercise merged
PR handling, Telegram launch, mobile gate answers, SSH to apollo, recent revival and
inherited tabs. Distinguish fixture tests from live checks and report gaps.

**Count landed changes.**

1. Record base and cutoff SHAs for every affected repo. Use the legend id and its actual
   descendants. Match full commit messages with SASE's `parse_commit_footer` (`BEAD`
   label, including `SASE_BEAD=[id][1]`). Reconcile with phase notes and agent commits
   for missing tags, squash merges and linked repos. Count each landed change once.
   Exclude unrelated work and publication itself.
2. Sum `git diff --numstat -z -M <parent> <commit>` for each selected change. Count
   binary files separately. Split mixed commits by file or hunk, with one shared bucket.
   Check against `--shortstat` and reconcile feature, file-type and repo totals. Explain
   repeated edits. Show overall SASE growth over the same dates separately.

**Publish.** Use `sase repo open research -r "Publish the deletion report"` and write
`<YYYYMM>/what_sase_deleted/what_sase_deleted.md` there. Lead with lines deleted, added
and net removed. Pair a labeled chart by repo with a table splitting source, tests,
docs, config, generated and other files. Give each feature its count, purpose, reason,
replacement and commits needed to undo it. Show what survived or waited and why. Inspect
every figure in the rendered page at reading width.

Include the counting script and sanitized data beside the report. The repo is public.
Keep private paths, config, vault text and credentials out of all three. Register with
`sase artifact create -p <absolute-path> -l research:<repo-relative-path> --bead`.
Record both the `research:` ref and the returned `file:explicit:` ref on the phase.

## Landing

The land agent verifies the evidence and handles the return.

1. Check for dangling callers. If integration changes the totals, refresh the report and
   its snapshot after those changes land. Verify the final `research:` ref with
   `sase artifact read`.
2. Use `/sase_new_task` for outstanding work. Fix the Plans and Research counter before
   judging two weeks of use. Revisit Statistics after Footprint review, `sase migrate`
   after `sase-x7` and the console if it waited.
3. Record `sase bead return sase-2be` with a summary, verification and the final report
   refs before closing the legend. After it closes, close `sase-2be` if still open.
