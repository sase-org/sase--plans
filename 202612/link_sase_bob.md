---
tier: tale
title: Link sase-bob on demand from the SASE project
goal:
  Let +sase agents discover and open the Bob integration in their workspace without
  adding a launch or install dependency.
size: small
proposed_by: bbugyi200.athena.1n8
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-16 12:19:27
status: wip
---

# Link sase-bob on demand from the SASE project

## Why link it

Epic `sase-1yx` keeps the Bob work in `+sase`. Its dispatch phase landed orchestration
in `sase-bob`, and the project log already records 24 external opens by 19 agents. The
external route works, but agents must already know the plugin exists. A project link
puts this public integration in the repository list and gives the same
`sase repo open sase-bob` command a consistent linked checkout.

## Approval and generated files

The link and generated repository list must land together. `sase validate` checks that
they agree. The plan validator rejects `memory: [sase.md]` because the note is always
loaded (known issue `sase-1hi`, note 5). Use the direct user request route in
`/sase_memory_write` for that output. Include this instruction in the coder prompt at
approval so the implementer has explicit authorization in the same turn.

> Regenerate the project memory and agent instructions for the sase-bob link.

This separate tale leaves the Bob rollout and its memory restrictions intact. The
finalizer may report `memory_change_uncovered` for the generated files because it checks
plan selectors. If the direct request is missing, resolve authorization through
`/sase_memory_write` before editing so the checkout stays consistent.

## Change

1. Append this entry after `sase-listen` under `repos.linked` in `sase/sase.yml`.

   ```yaml
   - name: sase-bob
     path: ../../bobs-org/sase-bob
     description: >-
       Bob integration plugin that provides `sase bob` and coordinates task dispatch and
       result collection.
   ```

   Paths resolve from the primary `sase-org/sase` checkout. The registered
   `bobs-org/sase-bob` path matches the rename verified in `sase-1yx.3` and works
   without the local `../sase-bob` symlink. Keep the default `auto_clone: false` and
   omit `revision_pin`. Leave `plugins.required`, project registration, sidecars,
   installs and dispatch settings unchanged. The plugin owns `sase bob` under
   `decisions:plugin-commands`.

2. Run `sase memory init --no-commit` in the agent workspace. Review the generated
   `sase/memory/sase.md`, memory README if changed, and matching `AGENTS.md` and
   `CLAUDE.md` per `decisions:readable-agents-md`. Only the repository entry and derived
   metadata should change.
3. Read `docs_writing.md` through `/sase_memory_read`. In the linked repositories
   section of `docs/contribute/development.md`, add the path and purpose to the table
   and replace the fixed count with “SASE opens the other linked repositories on demand
   with `sase repo open`.” Mention that working on Bob requires its primary checkout
   under the adjacent `bobs-org` directory.

## Verification

- Compare the edited entry against the two primary records from
  `sase repo list --all --json`. Resolve its path relative to the SASE primary and check
  it matches the enabled `sase-bob` project. Verify exactly one project link for it,
  only `sase-core` auto-cloned among links, and one Bob entry in each generated
  instruction file.
- Inventory reads the primary config, which can lag the edited checkout. In that case
  test the local YAML with `sase.linked_repos.resolve_linked_repos_for_project` using
  the host project file, current workspace, explicit config and `materialize=False`.
  Expect a linked target ending in `sase/repos/linked/sase-bob`. Leave existing external
  checkouts untouched.
- Run `git diff --check` and `sase tool run check` per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`. The latter includes the generated-file drift check
  through `sase validate`. Review the diff for unrelated changes.
