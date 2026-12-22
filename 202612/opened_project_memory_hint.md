---
tier: tale
title: Show agents how to read an opened SASE project's memory
goal:
  Point agents to the opened project's AGENTS.md and give them a working `sase memory
  read` command. Skip the hint for the caller's own checkout.
size: small
proposed_by: bbugyi200.athena.sase-22p--review
proposed_with: codex/gpt-6.3-astra
bead: sase-22p
create_time: 2026-12-21 22:29:55
status: wip
---

- **BEAD:**
  [sase-22p](https://github.com/sase-org/sase--beads/blob/main/pages/sase-22p/README.md)

# Show agents how to read an opened SASE project's memory

Work for task bead `sase-22p`, a Bob request from Bryan. It implements recommendations 1
and 2 of `research:202612/opened_project_instruction_loading.md`.

## Problem

When an agent opens another SASE project, that project's committed `AGENTS.md` supplies
the core memory and reference index missing from the agent's launch bundle
(`decisions:readable-agents-md`). `_maybe_print_agents_hint` in
`src/sase/main/repo_handler_open.py` currently prints one line on stderr when an agent
runs `sase repo open X`.

```text
Read <path>/AGENTS.md before working in this repo; it is not loaded automatically from here.
```

The research and local checks on 2026-12-21 identified four gaps.

1. **Reference reads fail.** From the host checkout, trying to read `fleet_alerting.md`
   as directed by `tailnet/AGENTS.md` reports `memory file does not exist`. Adding
   `-p tailnet` to `sase memory read` works. Neither the hint nor the skills mention
   `-p`.
2. **The skill says "before editing".** A read-only look can skip the file.
3. **"Not loaded automatically" is sometimes false.** Claude can attach the nested
   `CLAUDE.md` on its own.
4. **The hint fires for the agent's own checkout.** Running `sase repo open sase` from a
   workspace clone prints it. The docstring exempts the caller's own checkout, but the
   code compares only against the host's primary checkout. The new wording would tell
   agents to read instructions they already received at launch.

`sase repo open` accepts more names than `sase memory read -p` does.

- `-p` resolves only enabled, registered projects. On the machine checked,
  `-p sase-core` and `-p chezmoi` fail with `did not resolve to an enabled workspace`. A
  disabled project can be opened but cannot be read with `-p`.
- `-p` also accepts an `owner/repo` ref by unique basename, so `gh:someone-else/tailnet`
  could resolve to Bryan's `tailnet`.

The fallback runs `sase memory read` from the root of the opened checkout. It reads that
clone's memory without relying on the project registry.

## Changes

### 1. Make the hint SASE-aware

In `src/sase/main/repo_handler_open.py`, pass the opened repo's name and kind to
`_maybe_print_agents_hint`. Use `external.canonical_name` and `"external"` for external
opens, and `repo.name` and `repo.kind` for configured ones. Keep stdout path-only and
preserve any redirect notice. No `AGENTS.md` still means no hint.

**The opened checkout has `AGENTS.md` and a `sase/memory/` directory.** Print two lines.
For a verified match such as `tailnet`, use this wording.

```text
Read <path>/AGENTS.md now, before reading or editing other files. It may not be loaded automatically.
For tailnet's reference notes, run `sase memory read -p tailnet <note> -r "<why>"`.
```

Otherwise keep the first line and use the opened repo's name in the fallback.

```text
For <repo>'s reference notes, run `(cd <path> && sase memory read <note> -r "<why>")`.
```

**The opened checkout has `AGENTS.md` but no `sase/memory/`** (`sase-core`, `click`).
Print just the first line.

#### Choosing a command

- Test for the canonical directory only (`CANONICAL_MEMORY_RELATIVE_ROOT` from
  `sase.memory.paths`). Avoid `memory_read_root` because it also accepts a legacy
  top-level `memory/`, which unrelated GitHub repos can have.
- Put the `-p` decision in one small private helper that returns the project name or
  `None`. It calls `resolve_memory_cli_project(<opened repo name>)` from
  `sase.memory.cli_common`, the resolver behind `-p`. It returns the resolved
  `project_name` only if the resolved `project_root` has `sase/memory/` and both
  checkouts have matching origins. Use `worktree_origin` from `sase._git_worktree` for
  each root and `git_remotes_match` from `sase._git_remote` to compare them.
- The hint must never fail an open. Treat `OSError`, `RuntimeError` (which covers
  `MemoryCliProjectError`), and `ValueError` from that helper as "not verified" and use
  the fallback.
- Import the memory resolver lazily inside the helper, so opens of non-SASE repos do not
  pay for it.
- `shlex.quote` the path and project name inside the printed commands.
- The project name shown is the resolver's display name, never the directory key
  (`decisions:project-labels-never-keys`).

**Own checkout.** Keep the existing exemption for `host_ctx.primary_workspace_dir`. Also
skip the hint when the kind is `primary` and the resolved working directory is the
opened root or a descendant (`is_relative_to`). Check the kind so a linked checkout
still gets its hint even when the agent runs the command from inside it.

### 2. Fix the two skill sources

Edit only the templates in `src/sase/macros/skills/`.

- In `sase_repo.md`, replace "read it before editing in that repo" with a direction to
  read the opened repo's `AGENTS.md` before reading or editing other files there. For
  the project's reference notes and webs, tell agents to follow the hint, normally
  `sase memory read -p <project> <note> -r "<why>"`.
- In `sase_memory_read.md` under Rules, tell agents to use `-p <project>` with the name
  the hint supplies. A bare read checks the current directory and then home. If the hint
  gives the checkout form, or `-p` misses a note listed in `AGENTS.md`, run the read
  from the opened root without `-p`. Add one `-p` example.

### 3. Docs

- In `src/sase/main/parser_repo.py`, add one sentence to the `open` description. For
  other checkouts, stderr names `AGENTS.md` when present and includes a memory command
  if `sase/memory/` exists too. `just fix` regenerates `docs/reference/cli/repo.md`.
- In `docs/reference/agents/workspaces.md`, "Command behavior", add a short paragraph
  after the linked-redirect one that states the same behavior, including that opening
  your own checkout prints no hint. Keep it to two or three sentences. If `check_docs`
  reports the page over its word ceiling, tighten nearby prose within the ceiling.

## Tests

Extend `tests/main/test_repo_handler_open_agents_hint.py`. Factor its repeated
`handle_open_command` setup into a small local helper. Assert exact stderr for each hint
form, a successful exit, and path-only stdout in every case.

- Expect the one-line form for both linked and external opens with `AGENTS.md` but no
  `sase/memory/`.
- For a registered project with memory and matching origins, open by provider ref
  (`gh:bbugyi200/tailnet`) and check that the hint uses the resolved display name
  (`-p tailnet`). Use fixture records and origins independent of the machine's registry.
  Cover a configured name as well so both callers exercise the memory hint.
- Expect the fallback when the name fails to resolve, the resolver raises `OSError`,
  either origin is missing, the origins differ (the `gh:someone-else/tailnet` case), or
  the resolved root has no `sase/memory/`.
- A path containing a space is quoted in the fallback command.
- A top-level `memory/` without `sase/memory/` gets the one-line form.
- `sase/memory/` without `AGENTS.md` prints nothing.
- Keep the primary-checkout test. For a distinct workspace clone, test a `primary` open
  from its root and a subdirectory. Neither should print a hint. A `linked` open from
  inside that linked checkout still prints the hint.

In `tests/main/test_init_skills_source_content.py`, add one test that `sase_repo.md`
says "before reading or editing" and that both skills show `sase memory read -p`.

## Verification

1. Run the hint and skill-content test files, plus the other
   `tests/main/test_repo_handler_open_*.py` files.
2. Use the workspace's `.venv/bin/sase repo open <repo> -r "<why>"` for live checks.
   - On the registry checked during planning, `tailnet` gets the `-p` form. Read its
     `AGENTS.md`, then run the suggested command for `fleet_alerting.md` with a specific
     reason and confirm it prints the note. If local registration differs, use an
     available equivalent and report the substitution.
   - Expect one line for `sase-core` and no hint for `sase`.
3. Preview the edited templates with `.venv/bin/sase skill init --diff` (read-only).
4. Run `just fix`, then `sase tool run check`.

Do not run `sase skill init --force` or `chezmoi apply` in this turn. Skills deploy only
from a clean, landed tree. Say in the final reply that the deployed skills stay on the
old wording until someone runs `sase skill init --force` after landing.

## Finishing the bead

Never edit files in the Bob vault. After verification passes, record the return and then
close the bead.

```bash
sase bead return sase-22p -o done -s '<what landed>' -v '<how Bryan checks it>' -e <this plan's archived ref>
sase bead close sase-22p --note "<what you verified>"
```

Use a `-v` that Bryan can run from a human shell. Audited memory reads require agent
attribution, so he can check the hint itself on the verified registry.

```text
From a sase workspace, run sase repo open tailnet -r "Check memory hint". Expect only the path on stdout and AGENTS.md plus sase memory read -p tailnet on stderr.
```

## Out of scope

- **An audited project-layer read** (`sase instructions render -p X --layer project`).
  The research says to wait for transcripts showing agents skip the hint, per
  `decisions:corpus-before-mechanism`. Do not build it or file a bead for it.
- **Injecting the opened project's bundle, or printing its `AGENTS.md`, on open.** The
  first breaks exactly-once delivery (`decisions:instructions-per-invocation`). The
  second costs about 8 KB per open.
- **Changing how `sase memory read` picks a project** or its error text.
- **`sase-core` changes.** This is CLI wording and Python glue over existing resolvers
  (`decisions:rust-core-required`).

## Known limit

`-p` reads notes from the project's primary checkout, while the opened clone may be
newer or older. A note that exists in only one of them can be missing from the other.
The fallback form reads the opened clone itself. Both forms resolved `tailnet` for the
audit log in the planner's check. This plan keeps `-p` first, as the research
recommends, because it is shorter and works from any directory.
