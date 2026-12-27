---
tier: epic
title: Configured projects that set themselves up on first launch
goal: "On any machine with the user's SASE config, the first `+foo` launch clones and
  registers the configured project, then starts the agent. Every project in use on
  athena is in the chezmoi config.

  "
decisions:
  retired_projects:
    ask:
      Should the config also list the two disabled projects, tailnet-old and bob-sase?
    choices:
      leave_out: List the 14 enabled projects including fleet and sase-bob
      include: List all 16. Another machine could then clone the same two repos twice
    default: leave_out
    why: GitHub redirects both old names to repositories already in the list
    answer: leave_out
  glossary_notes:
    ask:
      Update the glossary's Sase Project and Project Tag entries for configured
      projects?
    default: true
    memory:
      - glossary:sase-project
      - glossary:project-tag
    corrects: A sase project is a named unit of work registered with SASE.
    answer: true
phases:
  - id: core
    title: Match configured projects to this machine's records
    depends_on: []
    size: medium
    description:
      "core: expose project matching and automatic add checks through PyO3 and describe
      first launch in editor hovers."
  - id: config
    title: The projects config key, tag catalog, and project CLI
    depends_on:
      - core
    size: medium
    description:
      "config: add the projects key, feed it into the tag catalog, and make sase project
      add, list, show, and doctor understand configured names."
  - id: setup
    title: Make first-launch onboarding safe to retry
    depends_on:
      - config
    size: medium
    description:
      "setup: reuse the add engine under its locks, enforce launch-only restrictions,
      and verify the resulting checkout and registration."
  - id: launch
    title: Set a project up when a launch names it
    depends_on:
      - setup
    size: medium
    description:
      "launch: find every configured workspace in a submission and finish setup before
      spawning, while keeping previews read-only."
  - id: menu
    title: Configured projects in the + menu and completions
    depends_on:
      - launch
    size: medium
    description:
      "menu: offer configured projects in the + menu, shell and editor completion, and
      tell TUI users when a launch is setting one up."
  - id: projects_tab
    title: Configured projects in the Projects tab
    depends_on:
      - launch
    size: medium
    description:
      "projects_tab: show configured projects that are not set up here in the TUI
      Projects tab, with Enter to set one up."
  - id: rollout
    title: Add athena's projects to chezmoi and update the glossary
    depends_on:
      - menu
      - projects_tab
    size: small
    description:
      "rollout: check compatibility, add athena's projects to the shared chezmoi config
      and apply the approved glossary decision."
proposed_by: bbugyi200.athena.sase-260--review
proposed_with: codex/gpt-6.3-astra
parent_bead: sase-260
decided_by: reviewer
decided_via: tui
create_time: 2026-12-27 15:45:34
status: wip
---

- **PROMPT:**
  [prompts/202612/configured_projects.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/configured_projects.md)

# Plan: Configured projects that set themselves up on first launch

This plan delivers Bob task `sase-260`. Launching an agent with `+foo` sets `foo` up
when it is configured but missing on this machine.

## What the user gets

The user names projects once, in the SASE config that chezmoi puts on every machine:

```yaml
projects:
  actstat: gh:bbugyi200/actstat
  fleet:
    repo: gh:bbugyi200/fleet
    aliases: [tailnet]
```

The key is the word they type after `+`. On a machine that has never seen `fleet`:

```text
$ sase run "+fleet check the gateway logs"
Setting up +fleet on apollo (first launch here)
✓ Clone into ~/projects/github/bbugyi200/fleet and register  6.1 s
✓ Set project name and aliases  100 ms
+fleet is ready
```

The agent then starts as usual. Later launches print nothing extra. `+tailnet` does the
same thing.

## Rules

These rules decide every edge case, so all phases follow them.

1. **Config names a repository and the machine's record runs it.** Once a project is
   registered, its ProjectSpec stays the authority for state, workspace, and claims.
2. **Config only adds.** A launch or `sase project add` may clone, register, set the
   configured name, and add configured aliases. Nothing removes a project or a local
   alias. A disabled configured project blocks launch, even through an alias or ref.
3. **Automatic setup never pushes or creates a repository.** It asks the onboarding
   engine for `setup: off` and also guards provider checkout effects. A repository known
   to lack the required SASE marker stops before the clone and names the one-time human
   command, `sase project add foo --setup`.
4. **Setup finishes before any agent starts on the receiving machine.** If any workspace
   in that submission fails setup there, nothing launches there. Today an unresolved
   `#gh:` ref can silently send the agent to the home project and an unresolved `#git:`
   ref can create an empty repository.
5. **Only the user's own config counts.** `projects` is read from the user file and the
   selected machine overlays. It is ignored, with a diagnostic, in a repository's
   `sase/sase.yml` and in plugin defaults. A repository cannot declare or redirect a
   configured target. The TUI and CLI see the same list.
6. **SASE never guesses between repositories.** If a configured name already belongs to
   a different repository here, the tag fails and names both. If only an alias is taken,
   the project works without that alias and the clash is reported.

Every surface says **not set up** for a configured project that this machine has not
registered. Registered projects keep their enabled or disabled state.

The governing decisions are `decisions:rust-core-required`,
`decisions:project-labels-never-keys` and `decisions:host-owned-completion`.

## What already exists

- `sase.project_onboarding` clones, registers, names, and resumes after an interruption,
  under per-repository locks (`apply_plan`). `sase project add` and the TUI's New
  Project wizard both use it. This plan adds no second engine.
- The runner's `auto_connect_sdd_store` connects existing sidecars. Keep that separate
  from project registration and preserve its `sase repo init` remedy for a missing
  required sidecar. Automatic setup never runs init.
- Ordinary `sase run` dispatch forwards the unexpanded prompt. The target's mobile
  bridge launches it with the target's config. Typed dispatch has a separate path.

## Phase `core`: match configured projects to records

In `sase-core`, add a pure function to the `project_onboarding` module and expose it
through PyO3, following `plan_project_onboarding`. Python parses each repository
reference through its provider plugin and passes the result in. Rust does no I/O.

**Input.** The configured entries (name, repo text, aliases, and either the parsed
target with `workflow_type`, `ref`, `identity_key`, `project_key_base`, and
`checkout_dir`, or a parse error) and the project records (key, effective name, aliases,
state, launchability, provider, normalized workspace directory and available origin
identity). Distinguish observed origins from directory-key guesses in
`discovery.record_identity_keys`. Exclude siblings and reserve the system `home` ref.

**Output.** One row per entry, in input order: status, project key, the name and full
alias list to apply, extra spellings that should resolve to a registered project, and a
message plus hint when something is wrong.

| Status       | Meaning                                                              |
| ------------ | -------------------------------------------------------------------- |
| `ready`      | Registered here, and its name and aliases already match              |
| `update`     | Registered here, but the configured name or an alias is missing      |
| `not_set_up` | Not registered here, and nothing is in the way                       |
| `conflict`   | A name is taken, identities disagree or the match is ambiguous       |
| `invalid`    | The repo does not parse, the name cannot be a tag, or it is repeated |

- Match by provider identity, including the host. A matching origin can identify a
  nonstandard checkout or a suffixed key. Treat a key or normalized path as supporting
  evidence only when unambiguous and consistent with the provider and available origin.
  A GitHub key omits the host and two bare paths can share a basename. Never guess from
  a display name or basename. Keep disabled records with missing checkouts disabled.
  Surface an unusable enabled checkout with a repair hint before launch.
- For new entries share onboarding's key allocation (`preview_key`). A base occupied by
  another project's alias may yield a suffixed GitHub key or block bare Git. Check names
  and projected keys together, case-insensitively, before assigning aliases. Reserve
  `home` throughout. Keep local aliases, deduplicate and sort as the ProjectSpec writer
  does, and report skipped aliases. Skip a shared, unowned alias on both entries so
  config order never picks a winner. Avoid aliases equal to the project's own name or
  key.
- If a registered project cannot take its configured name because another project owns
  it, report `conflict` and still return the record's key.
- Names must fit the project tag grammar. Reject case-only duplicates and two entries
  for one repository, naming both. Validate aliases before applying any changes.

Keep the automatic add policy in Rust too. Given the fresh facts under the apply locks,
return a blocker for a disabled record, changed target, or a known missing required
marker. Keep manual add behavior intact. Share the matching rules with the apply path so
`facts._matching_record` cannot select a different record by first match.

Also teach the editor's tag hover and completion text to render the target state
`not_set_up` as "not set up on this machine. The first launch sets it up" instead of the
raw word. The state field is already a free-form string, so the tag catalog keeps its
wire version.

Test each status, case folding, conflicting key/path/origin, identical names on
different hosts, a suffixed key, alias clashes, duplicate repositories, the automatic
add blockers, a binding round trip and the hover text.

## Phase `config`: the `projects` key, tag catalog, and CLI

Move `sase-core-revision.txt` past the `core` commit and add the facade call.

**Schema.** Add `projects` to `sase.schema.json`: a map whose keys fit the tag grammar
and whose values are a repository string or `{repo, aliases}`. `repo` takes whatever
`sase project add` takes (`gh:owner/repo`, `owner/repo`, `git:name`). Write the
descriptions so the generated config reference needs no extra prose.

**Layers.** Normalize the string form to `{repo: ...}` per layer before merging. Allow
an alias-only overlay and require `repo` on the merged entry. Retain the path that
provided the effective repo. Apply the same rules in `config/loading.py` and
`config/inventory.py`, including explicit local paths. Drop `projects` from every layer
except user and selected overlays. Report ignored declarations in `config layers` and
doctor with the right ownership. Today's ignored-key messages assume every key belongs
to the project and also feed the tools diagnostic.

Resolve the configured repository in that same user context throughout parsing, probing
and checkout. In particular, the GitHub provider reads `github_hosts` from merged
config. Test that changing the current checkout's config cannot change which host
receives a configured clone. Keep catalog discovery and launch previews offline.

**Catalog.** One loader returns the matched rows. The tag catalog
(`project_tags/catalog.py`) uses it as follows:

- A registered project gains its extra spellings on its existing target, preserving its
  actual state, key and display name.
- A `not_set_up` row becomes a target with that state, its future directory key, its
  provider's workflow type, and no accent color, so existing colors do not shift.
- `conflict` and `invalid` rows carry their message, and tag validation raises it in
  place of "unknown project tag". A conflicting tag fails even though a local project
  has that name.
- The cache signature includes config freshness alongside ProjectSpecs. A broken entry
  never hides the others, and a config that cannot load leaves registered projects
  working. Never fall through from a broken configured name to a bare Git add.

Until the `launch` phase lands, stop a `not_set_up` tag before expansion with "`+fleet`
is configured but not set up here. Run `sase project add fleet`." Use only the manual
command in the list footer until then.

**CLI.**

- `sase project add fleet` and `sase project add +fleet` accept a configured name and
  use its repository, name, and aliases. A configured name wins over the bare-git
  reading of the same word. `git:fleet` still means bare git. Running it again on a
  registered project applies a changed name or new aliases.
- `sase project add gh:bbugyi200/fleet` starts from the configured name and aliases
  unless overridden per field by `-n` or `-a`. The New Project wizard does the same.
  Resolve defaults once, before review. Keep the check, `apply_argv` and durable request
  in agreement, including an explicit `git:fleet` when the bare name would be
  reinterpreted. Never silently substitute new defaults for reviewed values.
- For configured adds, merge alias additions with the current ProjectSpec under its
  write lock. The existing setter replaces the whole list. Update the identity step's
  equality check to accept retained local aliases.
- After adding a repository that is not configured, print the line to paste:
  `To have it on every machine, add to projects in sase.yml:  foo: gh:owner/foo`.
- `sase project list` keeps its table and ends with a short footer when something is
  missing. JSON output is unchanged, because `sase-bob` and agent skills read it as the
  list of enabled, registered projects.

  ```text
  Not set up here yet: +cash +job +love
  The first launch sets a project up, or run `sase project add NAME`.
  ```

- `sase project list -s not-set-up` lists only those projects with tag and repository,
  and supports `-j`. Keep `-s all` for registered projects and say so in the help.
- `sase project show cash` works for a project that is not set up: tag, repository,
  aliases, the config file that names it, and the command that sets it up.
- `sase doctor` gains `project.configured`. It warns about `invalid` and `conflict` rows
  and skipped aliases, each with its fix. A project that is merely not set up is healthy
  and only counted.

Test both config forms, inventory/runtime agreement, ignored layers, each catalog
status, cache refresh after a config edit, `add` by name, wizard review through apply,
repeated adds that preserve local aliases and unchanged default JSON.

## Phase `setup`: make first-launch onboarding safe to retry

Expose an idempotent operation in `sase.project_onboarding` for one matched target. It
takes the expected provider, identity and project key, and emits progress. Keep prompt
handling in the next phase. Reuse `apply_plan` in add mode with the configured name and
aliases, `setup: off` and `make_current: false`. Give automatic requests a distinct
policy so explicit add and create keep their existing behavior.

1. Use the existing identity and checkout locks. Recheck the config binding and
   registration inside `_apply_locked`, before recording intent or running effects.
   Never run `reenable`, `manage`, `current` or creation on a launch. The normal add
   planner schedules `reenable` even with setup off. A preview fingerprint covers intent
   only and cannot detect a concurrent disable or a newly taken key.
2. A waiter that finds a verified ready project returns without a second probe, clone or
   journal rewrite. For an enabled `update`, finish only the missing identity work on
   the actual checkout, even offline. Reuse the locked alias merge from `config`.
   Preserve an interrupted manual operation's journal when the launch has a different
   intent.
3. For `not_set_up`, keep the planner's remote and checkout blockers. Distinguish an
   unavailable remote from a found repo whose management marker is unknown. For
   providers requiring management, refuse a known unmanaged remote before clone. Verify
   the resulting local `sase/sase.yml` with `project_management_status` even if the
   probe was inconclusive. A missing or invalid marker still blocks a retry if
   registration already happened. Check for unfinished setup before taking the ready
   shortcut.
4. Guard the actual checkout effect. In `bare_git_init.py` even the existing-repo clone
   path can initialize SDD with `push=True`. Give automatic checkout a clone/register
   path for an existing, nonempty bare repo that cannot init, rebuild, commit or push.
   Reject a missing or empty source. Retain ordinary unconfigured `#git:` behavior.
5. Treat `blocked`, `failed` and `partial` results as failures. Reload records and check
   the actual origin, provider, key, enabled state, usable workspace and requested tag
   resolution before declaring success. A naming failure must never authorize a
   different or unverified target. Refresh tag, display and alias snapshots on success.

Wait longer than the GitHub provider's 10-minute clone timeout, with a bounded timeout
error. Emit "Waiting for another launch to finish setting up +fleet" once on actual lock
contention. Release each project's locks before acquiring another's.

Use local fixtures and two processes. Prove one clone for concurrent launches, no lost
alias or implicit re-enable while waiting, recovery after registration but before
naming, refusal on origin mismatch, and no remote writes even through the real bare
provider. Exercise a missing marker after an inconclusive probe twice.

## Phase `launch`: set a project up when a launch names it

Separate read-only target discovery from calling `setup`. Use the existing tag,
alternation and workspace-ref parsers. Collect the actual workspace targets across the
submission, deduplicate by provider identity, validate the whole set, then make each
local target ready before the first spawn. A match of `ready` or `update` still requires
an enabled, usable record. A verified ready project needs no network or onboarding.
Leave literal zones, Patch refs, `@agent` and unrelated refs alone. Require the matching
workflow and full repository identity for path refs.

**Where it runs.**

- In `main/query_handler/_launch.py`, preserve dispatch and approval routing before
  local setup. The CLI already expands tags before force reuse and typed dispatch. Keep
  the original target binding through that rewrite. Catch both tags and refs such as
  `#gh:gh_bbugyi200__fleet`, `#gh:fleet` and `#gh:bbugyi200/fleet`. Never gate this
  check on the presence of `+`.
- Cover direct `launch_agents_from_cwd` callers too, including mobile and incoming
  dispatch. Check before `launch_cwd_segments.py` can enable a known ref. Guard the
  enablement helpers in `launch_projects.py` as well so later resolution cannot undo a
  disable. Preserve behavior for unconfigured refs.
- Check the submitted or supplied `launch_units` and every expanded segment.
  `launch_cwd_guards.py` sees swarm output, but inline macros and alternatives can still
  expand later in `launch_cwd_fanout.py` and `multi_prompt_launch_plan.py`. Use the
  actual expansion for setup and execution, including local macros, named branches,
  clusters and repeats. Keep their existing syntax restrictions. Do not run a command
  substitution again to discover targets or inject `#git:home` before a macro-supplied
  target is known.
- Keep counts, dry runs, hold checks and LaunchApproval creation read-only. Resolve
  selected projects from the catalog as in `launch_slots.py`, including the future key.
  Today `resolve_typed_launch_selected_project` can enable a project or fall back to the
  current checkout. Show each intended setup with its tag and repo in the approval
  preview. On approval check the reviewed bindings against fresh config. Reject a
  changed target and ask for a new review. Use the stored units or typed plan and
  preserve the approved digest.
- For direct and approved typed launches, preflight the validated plan in
  `dispatch_typed_launch_request` before its admission lock, holds, conditions or
  dispatch. This also covers typed job submissions. Respect each unit's own workspace,
  including `%proc`. For remote units pass the intended project through to the target
  without requiring a local checkout or cloning at the sender. Check the typed resolver
  in `launch_admission_runtime.py` as well as ordinary `%dispatch`.
- Preflight all `launch_planned_bead_work_agents` segments before enablement or
  reservations. This path bypasses the CWD launcher.

Verify resolution for every configured local workspace before spawning the first unit,
without reserving workspace slots. In `resolve_ref_from_prompt` reject a still-unready
configured target **before** calling a possibly creating resolver. Propagate resolution
failure or a wrong returned key for a configured workspace. Never let it fall back to
home or the caller's project. Leave workspace reuse alone.

**Failure and progress.** Surface setup failures as `ProjectTagError` outside the guards
that swallow unexpected exceptions. Translate to `LaunchRequestError` at the typed
boundary. Record the recoverable prompt once under the existing history rules. One setup
failure stops the batch. Keep successful registrations for retry.

```text
Error: Could not set up +fleet: git clone failed for bbugyi200/fleet (permission denied).
Nothing was launched. Fix the problem and launch again, or run `sase project add fleet`.
```

Reuse `print_apply_event` on stderr for steps, showing seconds for steps of a second or
more. Print the ready message only after verification. Leave stdout unchanged.

**Tests.** Use a fake provider over local repositories. Assert the actual project key
and workspace for the first and subsequent launches, alias, pre-expanded ref, TUI units,
macro, cluster, named and parenthesized alternatives, repeat and bead work. Cover direct
and approved typed plans, conditions, dispatch to a clean target and rejection of stale
approval. Check that previews and literals have zero effects. Fail the last project of a
multi-segment launch and assert zero spawns. Repeat for offline first use, missing or
unmanaged repo, conflict, disabled project and resolver failure. No test should succeed
merely because an agent started in home.

Remove the interim message from the `config` phase. Document the feature in a new
`projects` section of the repository configuration reference, and link to it from the
project tag and `sase project` reference pages.

## Phase `menu`: the `+` menu and completions

- The `+` menu lists unregistered configured projects after registered ones and before
  Patch rows. Use a neutral name and the existing description column.

  ```text
  + sase     GitHub · #gh:sase        current
  + fleet    GitHub · #gh:fleet       not set up here · first launch sets it up
  ```

  Selecting one inserts `+fleet` like any other row. The editor's catalog file gets the
  same rows and stays on its current schema version. Shell `+tag` completion offers them
  with the description "not set up". The `#gh:` menu, which shares these rows, must
  still insert a valid ref.

- `macro/vcs_project_completion.py` currently rebuilds targets from enabled records. Use
  the shared catalog for project rows. Only registered projects supply Patches and
  current or recent rankings. Include config changes in menu, editor and shell cache
  invalidation. Keep `completion/candidates/catalog_projects.py` fast and free of
  provider imports, subprocesses and network access.
- `current_config_token()` can return a stale value while it refreshes. If the TUI's
  warm snapshot would reject a new tag, recheck freshness in a worker before rejecting.
  Keep typing and rendering memory-only. Verify an immediate edit and submit, and
  refresh after external registration so the row moves without duplication.
- Show one toast when local setup starts, for example "Setting up +fleet on this
  machine. The agent starts when it is ready." Suppress it for previews and forwarded
  launches. Existing progress and error toasts cover the rest.

Update the `+` menu PNG snapshot with one such row.

## Phase `projects_tab`: the Projects tab

- Rows for projects that are not set up come last, after disabled ones, with the badge
  `◌ not set up` in `#87D7FF`, a dim name, and `-` in the count columns. They are a
  separate row type, not a fake `ProjectRecordWire`.
- The summary adds `not set up:3` only when there are any. The filter matches name,
  alias, and repository.
- Details show the tag, repository, aliases, the config file, and "The first +fleet
  launch sets it up. Enter sets it up now." A `conflict` or `invalid` entry appears here
  too, in red, with its message and fix.
- Enter on a `not_set_up` row opens the New Project wizard at review with the configured
  name and aliases. Reuse its preview, progress, retry and ready screens. Select the
  registered row after success and keep selection on cancel. Error rows show the fix and
  cannot start onboarding.
- Actions that need a record (disable, aliases, edit, initialize, delete, mark, make
  current) are unavailable on these rows, and the hint line shows only what works.
- `R` reloads the config as well as the records.

Read the config off the event loop. Add PNG snapshots for a mixed list, the details of a
project that is not set up, and a conflict.

## Phase `rollout`: chezmoi config and glossary

Add this block to `home/dot_config/sase/sase.yml` in the linked `chezmoi` repository,
with a short comment saying what it does. It lists every project enabled on athena, with
the names and aliases they have today:

```yaml
projects:
  # keep-sorted start
  actstat: gh:bbugyi200/actstat
  bob-cli: gh:bobs-org/bob-cli
  body: gh:bbugyi200/body
  cash: gh:bbugyi200/cash
  dev: gh:bbugyi200/dev
  fleet: { repo: "gh:bbugyi200/fleet", aliases: [tailnet] }
  gtd: gh:bbugyi200/gtd
  job: gh:bbugyi200/job
  love: gh:bbugyi200/love
  roost: gh:bbugyi200/roost
  sase: gh:sase-org/sase
  sase-bob: gh:bobs-org/sase-bob
  sase-spotify: { repo: "gh:sase-org/sase-spotify", aliases: [spotify] }
  snipstop: gh:bbugyi200/snipstop
  # keep-sorted end
```

First reconcile the block with `sase project list -s all --json` on athena, including
new enabled projects and current aliases. The chezmoi repository is public. The private
project names above already appear in it. This adds their `owner/repo` references. Use
only portable provider refs, never credentials or machine paths.

> [!decision] retired_projects = leave_out
>
> Do not list `tailnet-old` or `bob-sase`. Both are disabled, their checkouts are gone,
> and GitHub redirects both repositories to `fleet` and `sase-bob`.

> [!decision] retired_projects = include
>
> Also list `tailnet-old: gh:bbugyi200/tailnet` and `bob-sase: gh:bobs-org/bob-sase`,
> with a comment that both repositories were renamed.

> [!decision] glossary_notes
>
> In Sase Project, say that a project can also be named under `projects` in the user's
> config, and that the first launch then sets it up. Keep "exactly two user-facing
> states". In Project Tag, say that a tag may name a configured project that is not
> registered yet, and that `#` refs remain for new projects that are not configured.

Before submitting the chezmoi change, verify that the previous SASE runtime tolerates
the new key. Chezmoi may reach apollo and the Mac first. Test the proposed file with the
new code in an isolated home and config directory. Compare
`sase project list -s not-set-up -j` to the exact chosen inventory (14 by default, 16 if
both retired entries are included, adjusted for inventory changes). Default `list -j`
must remain empty there. Exercise add and repeat add with a local fixture and no real
agent, remote writes or dependence on GitHub credentials.

## Not in this plan

- Installing or updating SASE on any machine.
- Removing or disabling projects from config.
- Teaching `sase-bob`'s dispatcher to accept projects that are not set up. It reads the
  enabled list, so it still skips them. The land agent files this follow-up.

## Verification and landing

Each phase follows the repository's lint and test note. The host commits the rollout
after that agent finishes. Once the chezmoi commit lands, the **land agent** runs
`chezmoi update -a --force` per that repository's instructions. On athena use the new
workspace build to verify no missing-project footer, a healthy `project.configured`
doctor check and unchanged enabled JSON membership. Verify first launch through
`sase run`, the TUI and a typed prompt in isolation, including the actual workspace and
zero starts on setup failure.

Before closing this epic, the land agent records the return on the sponsoring Bob bead
using a landed implementation SHA. Closing the epic does not record the return.

```bash
sase bead return sase-260 -o done \
  -s 'Configured projects set themselves up on the first +foo launch' \
  -v 'On a machine with the new version, run sase project list -s not-set-up and launch one listed +tag. Check that it moves to sase project list.' \
  -e <landing commit SHA>
```

It then closes `sase-260` with `sase bead close sase-260 --note "<what was verified>"`.
