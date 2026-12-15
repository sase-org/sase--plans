---
tier: tale
title: Persist a project-derived bead prefix before a store's first top-level mint
goal:
  A bead store with no config.json gets its project-derived issue prefix persisted
  before its first top-level bead is minted, so approved epics in freshly seeded
  sidecars are named <project>-N (dev-1), never beads-N; the existing beads-1 lineage
  gets a follow-up task.
size: medium
decisions:
  existing_lineage:
    ask:
      Should the coder file a follow-up that hand-renames the dev store's beads-1
      lineage to dev-1 once that epic lands?
    choices:
      rename:
        Large follow-up renames beads-1 and its agents, plan link, and pages to dev-1
      prefix_only:
        Small follow-up only resets dev's prefix; beads-1 keeps its name, routable only
        from dev
    default: rename
    why: The request asks for the name fixed; sase-ez.4 proved a one-off rename works
    answer: rename
proposed_by: bbugyi200.athena.1ms
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 22:12:19
status: wip
---

# Persist a project-derived bead prefix before a store's first top-level mint

## Problem

The `dev` project's first epic was minted as `beads-1`. It should have been `dev-1`.

Evidence from the `dev` beads sidecar (`bbugyi200/dev--beads`):

- `Initialize SASE beads sidecar` seeded only `README.md`, `assets/`, and `.gitignore`.
  It wrote no `config.json`.
- The first bead write was `chore(beads): checkpoint approved epic graph beads-1`. That
  commit created `config.json` as
  `{"issue_prefix": "beads", "next_counter": 2, "owner": ""}`.
- The values `"beads"` and `"owner": ""` are sase-core's hard-coded fallback.
  `MutableStore::load` and `MutationView::load_cached` in sase-core both call
  `load_config(beads_dir, default_config("beads", ""))`. Rust `create_issue` then
  persists that fallback when it bumps `next_counter`.

Root cause, reproduced in a scratch store:

1. An approved epic runs `sase bead work <plan>` in a leased checkout of the project.
   `resolve_plan_file_context` (and `_context_from_parent_bead_route`) in
   `src/sase/bead/cli_work_from_plan_store.py` call `init_beads` only when
   `not location.beads_dir.is_dir()`. A seeded beads sidecar directory always exists, so
   `init_beads` is skipped. `init_beads` is the only path that persists the
   Python-computed prefix (through `BeadProject.init` → Rust `init_store`).
   `get_project()` in `src/sase/bead/cli_common.py` already uses the correct check,
   `bead_store_exists(root, beads_dirname)`. For the root sidecar layout that check
   requires `config.json`.
2. `BeadProject.__init__` computes the right default (`dev`) through `load_config` →
   `get_default_config` → `default_issue_prefix`. That value stays in memory only and
   never reaches the Rust create binding.
3. Rust `create_issue` loads `config.json` itself, falls back to `"beads"`, mints
   `beads-1`, and writes the fallback to disk.

Scratch reproduction: a `git init`-ed directory with a README and no `config.json`,
opened with `BeadProject(root, beads_dirname=BEADS_DIRNAME_ROOT)` and with project
inference stubbed to `dev`, gives:

- in-memory prefix: `dev`
- `create(..., IssueType.PLAN)`: mints `beads-1`
- `config.json` on disk: byte-identical to the `dev` store's file

The bug is latent elsewhere too. The `job` and `sase-spotify` beads sidecars are seeded
with no `config.json`, so their first approved epic would also become `beads-1`.

A second weakness turned up in `default_issue_prefix`
(`src/sase/bead/prefix_policy.py`). When the process cwd names no project, the policy
falls back to the store's git remote name. For a sidecar root that name is `dev--beads`,
which is not a safe prefix: `_is_safe_bead_prefix` rejects `--` because bead-named
agents would parse as agent-session members. The store path itself does identify the
owning project. `infer_project_name_from_cwd("<dev workspace>/sase/repos/beads")`
resolves `gh_bbugyi200__dev`, whose display label is `dev`. The same holds for `job`,
`sase-spotify`, `actstat`, and numbered sase workspaces.

## Goal

A bead store that has no `config.json` gets its project-derived prefix persisted before
its first top-level bead is minted. This holds on every path, including the
approved-epic path, existing seeded-but-empty sidecars, and non-checkout cwds. Rust's
generic `"beads"` placeholder can then never become a store's real prefix. Separately,
the existing `beads-1` lineage is handled by a follow-up chosen under the
`existing_lineage` decision.

## Changes

### 1. Persist the store config before the first top-level mint

Files: `src/sase/bead/_project_mutations_crud.py` and `src/sase/bead/_project_store.py`.

- Add a `BeadProjectStoreMixin` helper, e.g. `_ensure_store_config()`. When
  `self.beads_dir / "config.json"` does not exist, it should:
  - compute `get_default_config(self.root_dir)` (the same call `BeadProject.init`
    makes);
  - write the result with `save_config(self.beads_dir, ...)`;
  - refresh through `_refresh_config_after_mutation()`.

  When the file exists, the helper does nothing, so a stored prefix is never
  overwritten. This includes a deliberately custom `beads` prefix.

- In `create()`, call it inside the existing `if parent_id is None:` block, before
  `self._repair_stale_key_prefix()`. Child creates need no guard, because they require
  an existing parent and that parent's first mint already wrote the file.
- No lock is needed. Concurrent first mints write identical content, and Rust computes
  the counter as `max(next_counter, highest existing counter + 1)`.
- This is the single fix point: `BeadProject.create` is the only Python caller of the
  Rust create binding (`rust_beads.create`), and nothing in sase-core calls
  `create_issue` outside the binding.

### 2. Align plan-file store initialization with `bead_store_exists`

File: `src/sase/bead/cli_work_from_plan_store.py`.

- In both `resolve_plan_file_context` and `_context_from_parent_bead_route`, replace
  `not location.beads_dir.is_dir()` with
  `not bead_store_exists(location.root, location.beads_dirname)`. Import it from
  `sase.bead.cli_location` and keep the `not dry_run` gate.
- `get_project()` already makes this exact decision. After the change, a seeded sidecar
  runs `init_beads` here too.
- Change 1 alone fixes the incident. This change keeps the two "is the store
  initialized?" decisions from disagreeing again.

### 3. Resolve the owning project from the store path when cwd says nothing

File: `src/sase/bead/prefix_policy.py`.

- Add one private resolver, e.g. `_owning_project_key(store_path)`. It returns:
  1. `infer_project_name_from_cwd()` if that resolves;
  2. else `infer_project_name_from_cwd(str(store_path))`.

  The cwd stays first, which keeps the module docstring's guarantee for hidden
  `~/.sase/...` stores. The store path is only a second step, for gate, bundle, and host
  cwds that sit outside every checkout.

- `default_issue_prefix(root_dir)` uses the resolver, then keeps the existing
  label-then-key logic. The label is `project_display_name_for(key)` if it is safe, else
  the key if it is safe.
- In the git-remote fallback, skip a remote repo name that fails `_is_safe_bead_prefix`
  (e.g. `dev--beads`) and fall through to the directory name. Do not strip `--<role>`
  suffixes or otherwise derive a label from repo-name strings. Under
  `decisions:project-labels-never-keys`, labels come from `PROJECT_NAME` through the
  display snapshot, never from provider naming conventions.
- `stale_key_prefix_report(beads_dir)` uses the same resolver instead of cwd-only
  inference. A key-leaked store, such as `actstat`'s stored `gh_bbugyi200__actstat`,
  then gets forward-repaired even when the mint runs from a non-checkout cwd.
- Rewrite the module docstring to describe the order: cwd first, store path second, git
  remote (safe names only), directory name. Explain why the store path is a fallback and
  not a replacement. Keep the existing warning about not replacing the cwd step.

### 4. Tests

Rely on `tests/test_bead/test_prefix_mint_guard.py`, `tests/test_bead/test_config.py`,
and `tests/test_bead/test_prefix_policy.py`, plus the plan-file helpers they already
use.

Regression test for the incident (it must fail on today's code with `beads-1`):

- Seed a root-layout store: a `git init`-ed directory with only a README and no
  `config.json`.
- Stub project inference so the store resolves to a key whose label is `dev`.
- Call
  `BeadProject(root, beads_dirname=BEADS_DIRNAME_ROOT).create(..., IssueType.PLAN)`.
- Assert the ID is `dev-1` and that the persisted `config.json` has
  `issue_prefix == "dev"` and `next_counter == 2`.

Store-config guard:

- A store whose `config.json` already says `beads` keeps minting `beads-N`, and the file
  is left untouched.
- A child create on an existing parent writes nothing new.

Plan-file path: show that `resolve_plan_file_context` (or
`_context_from_parent_bead_route`) runs `init_beads` for a root-layout store whose
directory exists but has no `config.json`. If the end-to-end plan-file harness cannot
model a sidecar cheaply, a stubbed location is fine.

Prefix policy:

- cwd unresolved, store path resolves: the result is the store project's label.
- Both resolve: cwd wins, pinning the order.
- A remote named `x--beads` is never returned; the policy falls through to the directory
  name.
- `stale_key_prefix_report` uses the store path when cwd resolves nothing.

Existing stubs: several tests monkeypatch
`sase.bead.prefix_policy.infer_project_name_from_cwd` with zero-argument lambdas
(`lambda: None`, `lambda: "yserve"`). These will now also be called with a path
argument. Change them to accept `*_args, **_kwargs`. Make sure a stub meant to model "no
project anywhere" returns `None` for both calls.

### 5. Docs

Before editing, read `docs_writing.md` through `/sase_memory_read`.

- Update the `sase bead init` paragraph in
  `docs/reference/work-units/bead-cli-records.md`:
  - New fallback order: the project of the invoking checkout, then the project whose
    workspace holds the store, then the git remote repo name when it is a safe prefix,
    then the directory name.
  - Add one sentence: a store with no `config.json`, such as a freshly seeded beads
    sidecar, gets this default persisted before its first top-level bead is minted.
- Touch `docs/reference/work-units/bead-cli-query.md` only if its doctor text becomes
  inaccurate.
- CHANGELOG.md is release-generated, so do not edit it.

### 6. Follow-up for the existing `beads-1` lineage

Do not touch any `dev` data in this tale.

- The `beads-1` epic is in progress, with phase agents named `beads-1.N` running now.
- A rename would break those agents.
- Flipping only `dev`'s stored prefix to `dev` is also unsafe. sase-core's
  `probe_bead_target_owner` requires the target's prefix to match the store's
  `issue_prefix`. After a flip, `beads-1.*` would route only from `dev` checkouts, which
  fall back to the local store. From the TUI, gate bundles, and other projects it would
  return not-found.

Instead, use `/sase_new_task` to file one task bead in the sase store. Mark it `ready`,
then defer it with
`sase bead snooze <id> -u 1d -r "wait for the dev epic beads-1 to land"`.

The bead description must state this precondition: start only after `beads-1` is closed
and none of its agents is running. The worker checks this first and stops if it does not
hold. It must also note that any `beads-N` minted in `dev` before the fix lands belongs
to the same cleanup.

> [!decision] existing_lineage = rename File a `large` task bead to hand-rename the
> whole `beads-1` lineage to `dev-1` and set `dev`'s `config.json` to
> `issue_prefix: dev` with the real owner. "Whole lineage" means everything below.
>
> - In `dev--beads`: `config.json`, the event stream file and the IDs inside it, the
>   manifest, and the pages.
> - In `dev--plans`: the `bead_id:` frontmatter of `202612/make_dev_repos_public.md`.
> - The agent identities (`beads-1.N`, the `.land` agent, and the clan) across the
>   `dev--agents` sidecar and the local agent registries and chats.
>
> Name `sase-ez.4` as the procedural precedent; its closing note lists every surface
> that rename had to touch. Immutable primary-repo commit footers stay as they are.

> [!decision] existing_lineage = prefix_only File a `small` task bead to set `dev`'s
> `config.json` to `issue_prefix: dev` (with the real owner) after `beads-1` lands.
> State in the bead that `beads-1` keeps its name and, from then on, resolves only from
> `dev` checkouts.

## Non-goals

- No sase-core change. The Rust `"beads"` fallback in `MutableStore::load` and
  `MutationView::load_cached` stays, because the Python guard makes it unreachable for
  top-level mints. Under `decisions:rust-core-required` the prefix policy has lived in
  Python since the forward mint guard (`77ef3953e`), and moving it into the core is a
  separate refactor.
- No seeding of `config.json` at sidecar init (`src/sase/sdd/_sidecar_init.py`). The
  mint guard already covers newly seeded sidecars and the existing empty ones (`job`,
  `sase-spotify`).
- No automatic repair of a stored `beads` prefix. `stale_key_prefix_report` deliberately
  treats it as possibly intentional.

## Verification

- Targeted runs while iterating: `tests/test_bead/test_prefix_mint_guard.py`,
  `tests/test_bead/test_config.py`, `tests/test_bead/test_prefix_policy.py`, and the
  `cli_work_from_plan` tests.
- Before finishing, read `lint_and_test.md` through `/sase_memory_read`, then run
  `just fmt` and `sase tool run check`. Do not run `just check-full`
  (`decisions:check-full-is-explicit`), and always use the wrapped `sase tool run` form
  (`decisions:guarded-recipes`).
- Confirm the follow-up bead exists and is snoozed with its precondition (section 6).

## Governing decisions

- `decisions:project-labels-never-keys`: prefixes come from the `PROJECT_NAME` label,
  and no label is derived from path or remote-name strings.
- `decisions:rust-core-required`: this fix extends the existing Python prefix policy and
  leaves the core untouched.
- `decisions:check-full-is-explicit` and `decisions:guarded-recipes`: how the change is
  verified.
