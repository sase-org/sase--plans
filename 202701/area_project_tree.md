---
tier: epic
title: Area and project repos, with a project map and copied inheritance
goal: "Every managed repo can name its type and its parent, `sase init` copies what a
  parent shares into each child with its source on show, and agents and people see one
  generated project map.

  "
research:
  - ref: research:202701/area_project_tree/area_project_tree__final.md
    why:
      Sets the three steps, the copy-at-init rule, inherited.yml, item-by-item sharing,
      the project map, the privacy rule and the finish line
phases:
  - id: fields
    title: The repo_type, parent and summary settings
    depends_on: []
    size: medium
    description:
      "fields: add the project-only settings that describe a repo, and let `repo_type`
      mark a repo as managed everywhere `is_sase_managed` does today."
  - id: tree
    title: Tree rules in sase-core, and `sase project tree`
    depends_on:
      - fields
    size: medium
    description:
      "tree: build the tree, its order and its problems in sase-core, then show it with
      `sase project tree` and a parent line in `sase project show`."
  - id: children
    title: The init step that records each repo's children
    depends_on:
      - tree
    size: medium
    description:
      "children: add the `tree` step to `sase init`, run parents before children, and
      keep a generated `sase/children.yml` that never leaks a private repo or forgets a
      child."
  - id: map
    title: The project map in sase.md and in READMEs
    depends_on:
      - children
    size: medium
    description:
      "map: replace the repo list in the generated `sase.md` with the project map, and
      fill a marked block in any README that asks for it."
  - id: plant
    title: Set up dev, the other areas and dev's projects
    depends_on:
      - map
    size: medium
    description:
      "plant: update the three machines through one gate, give all 13 managed repos a
      type, a parent and a summary, and add the map to the chosen READMEs."
  - id: layer
    title: Read inherited settings as their own config layer
    depends_on:
      - fields
    size: medium
    description:
      "layer: load `sase/inherited.yml` between machine and project settings, keep your
      own role settings on top, and make the scheduler and every settings view notice
      it."
  - id: copy
    title: Copy shared settings at init and explain them
    depends_on:
      - children
      - layer
    size: medium
    description:
      "copy: add `share` and `skip`, write `inherited.yml` from the direct parent, show
      an Inherited section in `sase project show`, and fail checks only on hand-edited
      copies."
  - id: share_weight
    title: Share dev's worker weight of 4
    depends_on:
      - copy
      - plant
    size: medium
    description:
      "share_weight: share the weight from dev, run one `sase init --all`, and prove
      that children follow it, overrides hold and machine settings still win."
  - id: cleanup
    title: Retire is_sase_managed and the repeated weights
    depends_on:
      - share_weight
    size: medium
    description:
      "cleanup: once every machine is current, add the sunset flag that stops reading
      `is_sase_managed`, then drop that line from 13 repos and the repeated weight from
      sase and bob-cli."
  - id: memory_copy
    title: Copy shared memory at init
    depends_on:
      - copy
    size: medium
    description:
      "memory_copy: let a note, a web's rules or one web entry opt in with `share:
      true`, and copy it into children with its source, its checksum and child-wins
      clashes."
  - id: memory_labels
    title: Show where copied memory came from, and protect it
    depends_on:
      - memory_copy
    size: medium
    description:
      "memory_labels: name the source in AGENTS.md, in `sase memory read` and in the
      copied file, and refuse edits to a copy by naming the repo to open instead."
  - id: share_webs
    title: Share the Decisions and Glossary rules from dev
    depends_on:
      - memory_labels
      - cleanup
    size: medium
    description:
      "share_webs: move the common rules of the two webs to dev, trim what sase and
      bob-cli now inherit, and check every item on the finish line."
decisions:
  dev_children:
    ask: How should fleet, roost, snipstop, actstat and sase-spotify join dev?
    choices:
      share_four:
        All under dev with its weight of 4; each drops from 12 workers at once to 6 on
        athena
      keep_two:
        All under dev, but each sets weight 2 in its own sase.yml and keeps today's 12
      fleet_only: Only fleet joins, with weight 4; the other four have no parent yet
    default: share_four
    why: You asked for every child, and roost can't inherit from fleet, which is private
    answer: keep_two
  public_names:
    ask: Which private repos may a public repo's map name?
    choices:
      areas_and_fleet:
        fleet and the five private areas; sase-spotify stays off dev's map
      spotify_too: Those six and sase-spotify
      none: No private repo; dev's map leaves out fleet too
    default: areas_and_fleet
    why: The public README of life already names these six
    answer: areas_and_fleet
  web_rules:
    ask: Share the Decisions and Glossary rules from dev, as your task asks?
    memory:
      - decisions
      - glossary
    default: false
    answer: true
  cli_basics:
    ask: Also share the four basic CLI rules that sase and bob-cli both repeat?
    memory:
      - cli_rules.md
    default: false
    answer: true
proposed_by: bbugyi200.athena.sase-2b7.plan
proposed_with: claude/opus
parent_bead: sase-2b7
decided_by: reviewer
decided_via: tui
create_time: 2027-01-01 17:16:59
status: wip
---

- **PROMPT:**
  [prompts/202701/area_project_tree.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202701/area_project_tree.md)

# Plan: Area and project repos, with a project map and copied inheritance

Sponsoring bead: `sase-2b7`. This builds the solution recommended in
`research:202701/area_project_tree/area_project_tree__final.md`.

## What changes for you

You describe each repo in its own `sase/sase.yml`:

```yaml
# dev: sase/sase.yml
repo_type: area # or: project
parent: gh:bugyi-life/life
summary: Software projects and the tools behind them.
roles:
  worker: { weight: 4 }
share: [roles.worker.weight] # children get this value
```

`sase init` then does three things:

| It writes          | Where                                      | You see                                                 |
| ------------------ | ------------------------------------------ | ------------------------------------------------------- |
| The project map    | `sase.md`, and a README that has the block | Who the parent, children and related repos are          |
| Inherited settings | `sase/inherited.yml`                       | `4 (from dev)` in `sase role list`                      |
| Inherited memory   | `sase/memory/`, like any other note        | `Decisions · from dev` in `AGENTS.md`, and in each read |

Your `sase.yml` holds only what you wrote, and it always beats what was inherited.
Agents, CI and GitHub readers use only the child's own files. A missing parent never
breaks a launch.

The work lands in three steps, and you can stop after any of them:

1. **The tree and the map:** `fields`, `tree`, `children`, `map`, `plant`
2. **Shared settings:** `layer`, `copy`, `share_weight`, `cleanup`
3. **Shared memory:** `memory_copy`, `memory_labels`, `share_webs`

### One switch to turn on

**Turn on `web_rules` when you approve, if you still want the Decisions and Glossary
rules shared.** Your task asks for it. It is off only because the task reached this plan
through Bob, and SASE accepts a memory change by default only when it can find the
request in something you typed to the agent. Left off, step 3 still builds memory
sharing, but nothing is shared yet.

### Changes to your requirements

These come from the report.

1. **A parent is optional.** SASE is public, and someone with one repo should not need a
   `life`. `sase project tree` lists the projects that have none.
2. **There are two types, not three.** A sub-project is a project whose parent is a
   project.
3. **`repo_type` replaces `is_sase_managed`,** but only after every machine is upgraded.
4. **Linked repos such as `sase-telegram` become children on the map, not SASE
   projects.** They inherit nothing and get no sidecars.
5. **Parents share item by item.** Web entries stay private to their repo unless marked,
   because a term like `task-type` means different things in `sase` and `bob-cli`.
6. **Only settings on an approved list can be shared, and never commands.** The list
   starts with role weights.
7. **Nothing passes from a private parent to a public child.**
8. **The map replaces the repo list already in `sase.md`.** There is no extra core note.

### Where the code changed the report's plan

1. **SASE's own address matcher knows only github.com.** `canonical_repository_identity`
   returns nothing for `git:` and Enterprise refs. Parents must go through the
   provider's `parse_repo_ref`, which is what `sase project add` uses.
2. **The old and new keys need a longer overlap.** A sunset flag is on by default. If it
   landed first, all 13 repos would stop being managed. So `repo_type` is added beside
   the old key, and the flag arrives last, in `cleanup`.
3. **A web with rules but no entries is an error today.** `validate_memory_webs` rejects
   a web with no entry folder, and Git can't store an empty one. `dev` has no entries of
   its own yet, so `memory_copy` must allow a web that only shares its rules.
4. **`sase init --check` fails on any pending change.** Being behind a parent has to be
   a warning there, not a pending change.
5. **A shared CLI note can't be called `cli_rules.md`.** Both children already have that
   file, and the child wins a clash.
6. **The map only states who belongs to whom.** The report's sample also tells area
   agents to hand work to children. That instruction belongs to your separate, blocked
   task, so it is left out here.

## Rules every phase follows

- Shared rules go in `sase-core` (`decisions:rust-core-required`): the tree, its order,
  what may be shared, precedence, and who wins a clash. Python keeps Git, files and
  display. Open the repo with `/sase_repo`, read its `AGENTS.md`, and declare both repos
  in the same turn so that `sase-core-revision.txt` moves with them.
- Show projects by name, never by directory key (`decisions:project-labels-never-keys`).
- A new setting goes in `sase.schema.json`, and in `default_config.yml` where it has a
  default. Docs go in the Reference tier, per `docs_writing.md`. New commands follow
  `cli_rules.md`.
- No beta flag is needed: nothing changes in a repo until it uses the new settings.
- Both `AGENTS.md` and the per-run bundles render from the same notes
  (`decisions:readable-agents-md`). Change them together; the parity tests check this.
- Finish with `sase tool run check` in each changed repo. Run `just fix-tui-screenshots`
  when a TUI view changes.
- **Before a phase edits Bryan's repos** (`plant`, `share_weight`, `cleanup`,
  `share_webs`), check `sase version` on athena, apollo and hypnos (`tailnet.md`). An
  older SASE would write the old `sase.md` back. If a machine is behind, stage one
  `/sase_gate` that shows each version and runs the update
  (`decisions:global-install-is-human-only`), then continue in the follow-up turn. If a
  machine is unreachable, report it and do not run the steps that need all three.
- In private repos, open only `sase/sase.yml`, the README and generated files. Never
  quote anything else from them in beads, notes or reports, which are public.
- Never edit the vault.

## Phase `fields`

Add these settings. All are valid only in a repo's own `sase/sase.yml`, so add them to
`PROJECT_ONLY_TOP_LEVEL_KEYS` and reword its warning, which talks only about tools.

| Setting                        | Values                           | Meaning                                                |
| ------------------------------ | -------------------------------- | ------------------------------------------------------ |
| `repo_type`                    | `area`, `project`                | Marks the repo as managed, and says what it is         |
| `parent`                       | A repo address, `gh:owner/name`  | Optional                                               |
| `summary`                      | One line, at most 120 characters | The repo's row on its parent's map                     |
| `list_publicly`                | `true`, `false` (default)        | Lets public repos name this private repo               |
| `repos.linked[].relation`      | `child`, `related` (default)     | Where a linked repo appears on the map                 |
| `repos.linked[].repo`          | A repo address                   | Optional; gives the linked repo its link in the README |
| `repos.linked[].list_publicly` | `true`, `false` (default)        | The same rule for a linked repo                        |

1. Put the question "is this repo managed?" in one helper in `project_management.py`. It
   says yes to either a valid `repo_type` or `is_sase_managed: true`. Give it a form
   that takes raw file text.
2. Use it at every current reader: `project_management_status`,
   `_linked_repo_config_defaults.py`, `_linked_repo_config_entries.py`, and the regex in
   `bare_git_workspace.py`.
3. `sase-github` has its own copy of that regex (`workspace/onboarding.py`). Call the
   new helper when the installed SASE has it, and otherwise keep a regex that accepts
   both.
4. New setups write both keys, with `repo_type: project`. That covers
   `enable_sase_management`, `_manage_ops.py` and `sase init -M`. Update the step text
   in `project_onboarding/plan.rs`.
5. An invalid `repo_type` is a clear error that names the two values. It never falls
   back to managed.

**Tests:** each key alone and both together, at every reader; a user config that sets
`repo_type` is ignored with a warning; every existing managed-repo test still passes.

## Phase `tree`

**In `sase-core`,** add a `project_tree` module. Python gives it one record per known
repo: name, address, type, parent, summary, visibility and whether it is on this
machine. It returns:

- each repo's lineage and children, and an order that puts parents first;
- a stand-in for a parent this machine doesn't have, named after its repo, so `life`
  shows up today;
- problems: a loop, an area under a project, two projects with one address, and a
  project with no parent (a remark, not an error).

A repo in a loop is treated as having no parent, and nothing is copied for it.

**In `sase`,** gather those records from registered projects and add:

```text
$ sase project tree
life                  area · not on this machine
└── +dev              area · Software projects and the tools behind them
    ├── +bob-cli      Command line for an Obsidian vault
    │   └── bob-plugins, bob-mac-capture
    ├── +fleet        area · private
    └── +sase         Runs and tracks teams of coding agents
        └── sase-core, sase-github, sase-telegram, …

No parent: +sase-bob
```

- Use each project's accent color, as `sase project list` does. Plain linked repos are
  dim. Problems come last, each with its fix.
- `sase project tree PROJECT` shows that project's lineage and everything below it.
  `-j/--json` gives the same facts.
- `sase project show` gains `Type`, `Parent` and `Lineage` lines.
- This is a local view, so private repos appear, marked as private.
- Update the `sase_project` skill source.

**Tests:** in core: loops, a missing parent, an area under a project, duplicate
addresses and a stable order. In `sase`: a repo stored as `gh_bbugyi200__dev` matches
`gh:bugyi-life/dev` through its origin, plus `git:` and Enterprise parents.

## Phase `children`

Add a `tree` step to `sase init`, just before `memory`, and `sase init tree` to run it
alone. For a managed repo it writes a committed `sase/children.yml`:

```yaml
# Generated by `sase init`: the projects that name this repo as their parent.
# A row stays when a machine doesn't have that project.
# To drop a deleted project, remove its row.
children:
  - repo: gh:sase-org/sase
    name: sase
    type: project
    summary: Runs and tracks teams of coding agents
```

- **Read committed files only,** from the default branch of each child's main checkout,
  after the pull that `sase init` already does. Never read a working tree.
- **Never forget a child.** Remove a row only when this machine has that project and it
  no longer names this parent.
- **Never leak one.** In a public repo, leave out a private child unless it sets
  `list_publicly: true`. If visibility can't be checked, add no new row and keep the
  rows already there. Use `source_visible_from`.
- **Parents first.** `sase init --all` and `sase init --project` use the order from
  core. Today they run alphabetically, so `bob-cli` goes before `dev`.
- **Commit as `sase memory init` does.** A person's run commits and pushes. An agent's
  run leaves the files for the host.
- A repo with no children gets no file. A repo in a loop is reported and skipped.

**Tests:** a machine with fewer projects removes nothing; a child that moves disappears;
a private child of a public parent, with and without `list_publicly`; unknown
visibility; `--all` order; a second run changes nothing.

## Phase `map`

Both maps render from committed files only: `sase.yml` and `children.yml`. So
`sase memory init --check` needs no network, no parent and no other repo.

Bryan asked for this list in SASE memory, so changing `sase.md` is part of the request.
`sase.md` is generated: change its template and regenerate it, never the file itself.

**For agents,** replace the list under `## Repositories` in `memory-sase.template.md`:

```text
You are in dev, an area. life › dev

Children:
- +sase: Runs and tracks teams of coding agents. Memory: `sase memory read -p sase AGENTS.md`
- +bob-cli: Command line for an Obsidian vault. Memory: …

Related:
- chezmoi: Chezmoi-managed dotfiles and global SASE configuration source.
```

- Include linked repos that are cloned automatically. Today's list leaves them out,
  which hides `sase-core`, the repo `sase` agents read most.
- Keep the sidecar repos in a short list of their own. Keep every rule below the list
  (`/sase_repo`, `sase artifact read`) word for word.
- A repo with no type, parent or children reads much as it does today. Home and chezmoi
  roots keep their current list.
- Custom templates must keep working: `linked_repo_entries` still fills, and the map is
  a new, optional variable.

**For people,** fill a README block, and only where someone added the markers:

```markdown
<!-- sase:project-map -->

**[life](https://github.com/bugyi-life/life)** › **dev**

| Project                                            | What it is                             |
| -------------------------------------------------- | -------------------------------------- |
| **[sase](https://github.com/sase-org/sase)**       | Runs and tracks teams of coding agents |
| **[bob-cli](https://github.com/bobs-org/bob-cli)** | Command line for an Obsidian vault     |

<!-- /sase:project-map -->
```

- Areas show the lineage line. Projects skip it, because it means little to outsiders.
- Linked children follow in the same table, and related repos go on one `Related:` line.
- A private linked repo needs `list_publicly: true` to appear in a public README.
- Broken or repeated markers are an error, and the file is left alone.
- The output must already be formatted, so that `just fmt` and Prettier don't change it.

**Tests:** an exact-output test for an area, a project and a repo with no family; marker
errors; text outside the markers survives byte for byte; `sase-core` is listed; bundle
and `AGENTS.md` parity; a custom template. Look at the README block on GitHub once, in
light and dark themes, before calling it done.

## Phase `plant`

1. Bring the three machines up to date (see the shared rules).
2. Add `repo_type`, `parent` and `summary` to the 13 managed repos. Keep
   `is_sase_managed` beside them for now.

   | Repo                                           | Type      | Parent               |
   | ---------------------------------------------- | --------- | -------------------- |
   | `dev`, `body`, `cash`, `gtd`, `job`, `love`    | `area`    | `gh:bugyi-life/life` |
   | `fleet`                                        | `area`    | `gh:bugyi-life/dev`  |
   | `sase`, `bob-cli`                              | `project` | `gh:bugyi-life/dev`  |
   | `roost`, `snipstop`, `actstat`, `sase-spotify` | `project` | `gh:bugyi-life/dev`  |

> [!decision] dev_children = fleet_only Give `roost`, `snipstop`, `actstat` and
> `sase-spotify` a type and a summary, but no parent. They then inherit nothing.

3. Set `list_publicly: true` in `fleet`, `body`, `cash`, `gtd`, `job` and `love`.

> [!decision] public_names = spotify_too Set it in `sase-spotify` too.

> [!decision] public_names = none Set it nowhere.

4. In `sase`, mark `sase-core`, `sase-github`, `sase-telegram`, `sase-nvim`,
   `sase-research-artifacts` and `sase-listen` as `relation: child`. `sase-bob` stays
   related. In `bob-cli`, mark `bob-plugins` and `bob-mac-capture` as children. In
   `fleet`, `nut` and `roost` stay related. Add `repo:` to each linked entry.
5. Add the README markers to `dev`, `sase` and `bob-cli`. In `dev`, the map replaces the
   project links in the hand-written "Related projects" table. Keep the Bob note
   details, the advice on choosing a project, and the note that `fleet` is private.
6. Once those edits are on each default branch, run `sase init` for all of them, parents
   first, so the maps read committed files.

Don't register `life`, and leave its README alone. `sase-bob` routes a task to the first
note in its parent chain that names a project (`route_request` in `scan.py`). Every
chain ends at `life`, so stray tasks would land in a public repo.

**Done when** `sase project tree` shows the expected tree on all three machines, and
running `sase init` on hypnos or apollo removes no child from any map.

## Phase `layer`

**The file.** `sase/inherited.yml` sits beside a canonical `sase/sase.yml`. A repo that
still uses a root-level `sase.yml` has no inherited layer.

**In `sase-core`:**

- Add an `inherited` layer kind, just below `local`. The order, weakest first, is:
  built-in, plugins, user, machine, inherited, `sase.yml`.
- `roles` keeps its exception: user and machine settings beat both project layers. Today
  they are put back on top only when the project's own file has `roles`. Without a fix,
  your weight of 1 would lose to an inherited 4. Fix it in `apply_role_precedence` and
  `role_priority`.
- Own the approved list, starting with `roles.<name>.weight`. **Filter the file against
  it when reading, not only when writing.** A hand-edited `inherited.yml` must never
  carry a command past the trust check on project settings.

**In `sase`:**

- Make the same two changes in `merge_config_sources`, and add the layer to
  `load_config_layers`.
- Watch the new file wherever `sase.yml` is watched: both tokens in `config/_cache.py`,
  `_merged_config_cheap_key`, and `_role_config` in `_queue_weight.py`. Without that,
  the scheduler misses a new weight.
- Show the source: `sase role list` says `4 (from dev)`, and `sase config layers` and
  the Config panel show a read-only "inherited" layer.

**Tests:** run the same cases through the Python and Rust merges: the child sets
nothing, the child overrides, the user sets a weight, a machine sets `null`. Also:
`inherited.yml` with `commit_hooks` or `tools` has no effect and gives a warning; a
running scheduler notices an edit; no file means today's behavior exactly.

## Phase `copy`

Add two lists to `sase.yml`. `share` names the settings that children get. `skip` names
inherited items this repo refuses. An entry that isn't on the approved list, or that the
repo doesn't set, is an error that says so.

The `tree` step now also writes:

```yaml
# bob-cli: sase/inherited.yml
# Generated by `sase init`. Do not edit.
# Change it here only:       set the value in sase/sase.yml.
# Change it for every child: edit bugyi-life/dev, then run `sase init --all`.
parent: gh:bugyi-life/dev
parent_commit: 3f2c9ab
lineage: [life, dev, bob-cli]
settings:
  roles: { worker: { weight: 4 } }
from:
  roles.worker.weight: { repo: dev }
```

- **Read only the direct parent,** from its committed files. Its `inherited.yml` already
  holds what it got, so items reach grandchildren by themselves. A child's own override
  stays its own unless that child shares it too.
- **`parent_commit` moves only when a shared item changes,** so ordinary commits in
  `dev` cause no churn.
- **If the parent isn't on this machine,** keep the old copies and say they were not
  checked. Show the `sase project add` command that would fix it.
- **Copy nothing from a private parent to a public child,** or when either visibility is
  unknown. Say why.
- **If a repo drops or changes its parent,** remove what came from the old one.
- **Checks:** a copy that was edited by hand fails. Being behind, or having no parent
  here, is a warning that exits 0. That must hold in `sase init --check`, in
  `sase memory init --check` and with `--json`.

`sase project show` answers "why is this here?" for the whole project:

```text
Inherited                             up to date with dev@3f2c9ab
  roles.worker.weight    4            from dev
```

It also lists items that were not copied, each with its reason: overridden here,
skipped, a clash, or private.

**Tests:** three levels deep; an override at the middle level; `skip`; a private parent
with a public child copies nothing; a hand edit fails offline, without the parent; being
behind passes with a warning; two runs in a row write nothing.

## Phase `share_weight`

1. Bring the three machines up to date.
2. In `dev`, add `share: [roles.worker.weight]`. Leave the hand-written weights in
   `sase` and `bob-cli` for `cleanup`.

> [!decision] dev_children = keep_two Also set `roles.worker.weight: 2` in `fleet`,
> `roost`, `snipstop`, `actstat` and `sase-spotify`.

3. When that is on `dev`'s default branch, stage one `/sase_gate` that runs
   `sase init --all` on athena. It commits and pushes to every repo, so the gate lists
   them.
4. Check `sase role list -p <project>` for each child on all three machines. Then check
   two cases in a scratch project: a child with its own weight keeps it, and a machine
   setting beats both.
5. Tell Bryan how many workers each project can now run at once on athena.

## Phase `cleanup`

Start only when all three machines run a SASE that has the `layer` and `copy` phases.
Otherwise stop, and say which machine is behind.

1. Create the flag: `sase flag new managed_key_retired -k sunset`, with these sentences:
   - **On:** only `repo_type` marks a repo as managed.
   - **Off:** `is_sase_managed: true` alone still counts as `repo_type: project`.
   - **Remove when:** no managed repo or supported SASE release relies on the old key.
2. With the flag on, a repo that has only the old key gets a clear message at every
   place that needs a managed repo. It names the line to add. `sase init` offers to add
   it, and `sase doctor` warns. This matters because SASE has users other than Bryan.
3. New setups write only `repo_type`. Mark the old key as deprecated in the schema and
   the docs, and add a note to the upgrading pages.
4. Land that first. Then remove `is_sase_managed` from the 13 repos, and the worker
   weight from `sase` and `bob-cli`, which now inherit it. Update the sample config in
   `sase-bob`'s end-to-end test.

**Tests:** both flag states at every reader from `fields`. After the removal, all 13
repos are still managed, and `sase` and `bob-cli` still show a weight of 4, now
`from dev`.

## Phase `memory_copy`

**Opting in.** `share: true` in a note's or a web entry's own frontmatter shares it. On
a web's main file, it shares the **rules text** only: the body outside the entry list.

**In `sase-core`,** decide for each shared item whether to copy, keep, skip or remove
it. The child wins a clash of file name, term or alias. `skip` takes the same names as
`sase memory read`, such as `decisions:some-entry`.

**In the `tree` step:**

- Copy into the normal `sase/memory/` folder, so agents, links and GitHub need no new
  place to look. A note or entry gets `inherited_from: dev` and a comment that says
  where to edit it.
- Put web rules in a marked block at the top of the child's own main file. The child can
  write its own rules below it:

  ```markdown
  <!-- sase:inherited from=dev -->

  …rules from dev…

  <!-- /sase:inherited -->
  ```

- Copy a web's rules only if the child has an entry in that web, its own or inherited.
  Small projects must not collect empty webs.
- Allow a web that shares its rules and has no entries. Leave it out of that repo's own
  `AGENTS.md`, where it would only cost tokens.
- Record a checksum for each item in `inherited.yml`. A checksum covers only the copied
  part, so the child's own text below the block can change freely.
- Remove a copy when its source stops being shared, unless it was edited by hand. In
  that case, stop and ask.
- Don't copy a `share: true` mark as if the child had written it. Items travel on
  because they are inherited.
- An entry that links to something the child lacks follows today's rule for broken
  links: warn, don't fail. Say which extra entry would fix it.

**Tests:** each kind of item; each kind of clash; a removed source; a hand edit; a child
with rules of its own; three levels; private to public; `sase memory init --check`
passes without the parent.

## Phase `memory_labels`

| Where                       | What it shows                                                                         |
| --------------------------- | ------------------------------------------------------------------------------------- |
| `AGENTS.md` and bundles     | `### House Rules · from dev`; for a web, a small `_Rules from dev_` line              |
| `sase memory read` and show | _Requested · from dev_, where it says _Requested · project_ today                     |
| `sase memory list`          | A source beside each copied item                                                      |
| `sase project show`         | Memory rows under "Inherited"                                                         |
| Editing a copy              | Refused, naming the repo to open. The child's own text in a shared web stays editable |

- The refusal covers the memory commands and the TUI's memory editor
  (`memory/mutation_validate.py`, `memory/web/mutation_validate.py`). Anything else that
  changes a copy is caught by its checksum.
- Tell agents the same thing in the `sase_memory_write` skill source: open the parent
  with `/sase_repo`, or use `skip`. Update the memory README template too.
- Parsers that read headings back (`amd/_agents_doc.py`) must still find each note.
- Skills deploy only after this lands, so the land agent runs that.

**Tests:** exact output for each row; bundle and `AGENTS.md` parity; labels survive
compaction; a refused edit leaves the file unchanged.

## Phase `share_webs`

> [!decision] web_rules = no Skip steps 2 to 4. Test sharing in a scratch project only.

1. Bring the three machines up to date.
2. In `dev`, write `decisions.md` and `glossary.md` as rules-only webs with
   `share: true`. Use the wording that `sase` and `bob-cli` have in common:
   - **Decisions:** when to read the roster, how to cite a record, what a record states,
     and that an accepted record is replaced and never edited.
   - **Glossary:** how to read terms and why to batch them. Say "these terms", not
     "these SASE terms", which is wrong in `bob-cli`.
3. When that has landed, run `sase init` in `sase` and `bob-cli`. Then cut the sentences
   each now inherits from its own text. Keep what is local: `bob-cli`'s list of governed
   behavior and where its records don't belong, and `sase`'s own wording on
   `metadata.status`. Entries, rosters and frontmatter stay as they are.
4. Compare the size of both `AGENTS.md` files before and after. They should not grow by
   more than the source labels.

> [!decision] cli_basics Also write `cli_basics.md` in `dev` with the four rules both
> repos repeat: excellent `-h` output, sorted options, a short alias for every public
> long option, and color where it helps. Share it, and cut those four from
> `cli_rules.md` in `sase` and `bob-cli`. Keep each repo's own additions, such as
> `bob`'s help order.

## Landing

1. Check the finish line on real repos:
   - changing the weight in `dev` and running `sase init --all` once updates every child
     that doesn't override it. Try this in scratch copies, not in Bryan's repos;
   - a child with its own weight keeps it, and machine settings still beat both;
   - every inherited item names its source in the file, in `AGENTS.md` and in
     `sase project show`;
   - a child's checks pass without its parent, and fail if a copy was edited by hand;
   - a private parent with a public child copies nothing;
   - running `sase init` on a machine with fewer projects removes no child from any map.
2. Deploy the changed skills: `sase skill init --force`, from a clean, landed tree.
3. File a follow-up with `/sase_new_task` for each of these, unless one exists:
   - make `plans.auto_clone: true` a SASE default, since every managed repo sets it;
   - teach `sase-bob` to skip the vault's top note, so that `life` can be registered;
   - a memory task: record the decision that inheritance is copied at init and never
     looked up at launch.
4. Before closing this epic, record the return and then close `sase-2b7`:

   ```bash
   sase bead return sase-2b7 -o done \
     -s "<what changed, in one line, at most 160 characters>" \
     -v "Run sase project tree, then sase project show bob-cli, and open dev's README on GitHub" \
     -e <plan ref or commit URL> \
     -e research:202701/area_project_tree/area_project_tree__final.md
   ```

## Left out on purpose

- **Making `sase-bob` the parent of `sase` and `bob-cli`.** The report asks about this.
  It has its own task, and `sase-bob` isn't a managed repo yet. Later it means setting
  up `sase-bob` and changing one `parent` line in each child.
- **Telling area agents to give work to child projects,** and **sidecar badges.** Both
  are separate tasks that wait for this one.
- **Sharing more settings.** The approved list can grow one entry at a time. Sidecar
  visibility should not join it.
- **Looking up parents at launch.** Copies are what make launches, CI and GitHub work
  without the parent.
- **A tree in the TUI's Projects tab.** The command comes first. The tab can use the
  same core result later.
