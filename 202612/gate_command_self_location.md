---
tier: tale
title: Gate commands stop failing on $0-relative sibling lookups
goal:
  A gate command that locates a sibling resource through $0 is rejected at creation with
  a fix hint, and the skill and docs state the working-directory contract.
size: small
decisions:
  creation_check:
    ask:
      Should `sase gate create` reject shell command resources that find sibling
      resources through `$0`?
    choices:
      reject:
        The authoring agent gets a line-numbered error at creation, before any reviewer
        approves
      document:
        Only skill and docs change; such a gate still fails after the reviewer approves
    default: reject
    why:
      Agents read creation errors immediately; nobody reads docs until after the failure
    answer: reject
proposed_by: bbugyi200.athena.1mu
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 07:54:47
status: wip
---

# Gate commands: stop `$0`-relative sibling lookups from failing at answer time

## Problem

The beads-2.10 rollout gate (`custom-66d23a22-…`) failed when the reviewer accepted it:

```
Gate execution failed: custom/custom-66d23a22-16e9-4aa8-9443-de61c942c6c6
gate answer failed register: /proc/self/fd/5: 20: cannot open /proc/self/fd/register_body: No such file
```

Its `commands/on_host` script found its sibling resource with
`body="$(dirname "$0")/${step}_body"`.

`run_owned_command` (`src/sase/notification_gates/command_runner.py`) checks a command's
hash on an open descriptor. Wherever `/proc` exists, `_exec_target` then execs the
command as `/proc/self/fd/N`. This is deliberate: the bytes that run are exactly the
bytes that were hashed, and no path gets resolved a second time. So `$0` is always
`/proc/self/fd/N` on Linux, and `dirname "$0"` is `/proc/self/fd`. On macOS, which has
no `/proc`, `_exec_target` runs the real path and `$0` does name the resource. That
means the same gate works when answered on the Mac and fails on athena or apollo.

The runtime behavior is correct and stays as it is. The gap is in the contract. The
skill and the reference docs say commands run "with the gate bundle as their working
directory", but nothing tells authors that `$0` is not the resource's path. Nothing
catches the mistake before the reviewer approves either. A scan of all 5,789 existing
bundles under `~/.sase/interaction_requests` found that this is the only command that
ever located a sibling resource, and it did so through `$0`. Multi-resource commands are
rare, so a creation-time error message is where agents will learn the rule.

No decision record governs gate command execution. All gate command validation is in
Python: `sase-core` has no parallel validator, so this stays in this repo.

## Changes

### 1. Reject `$0`-relative self-location at creation (`creation_check = reject`)

In `src/sase/notification_gates/durability.py`, `materialize_resource` already rejects
an executable resource that has no `#!`/ELF header (`_has_exec_header`). Add a second
check right after it, for executable resources whose content starts with `#!`:

- Scan the decoded text (`errors="replace"`) line by line. Skip lines whose first
  non-blank character is `#`.
- Reject the resource if a line derives a directory from the script's own path:
  - `dirname` applied to `$0`, `${0}`, `$BASH_SOURCE`, or `${BASH_SOURCE[0]}`, with or
    without quotes, `--`, `$( … )`, or backticks.
  - Suffix-strip or head expansions of those values: `${0%…}`, `${BASH_SOURCE%…}`,
    `${BASH_SOURCE[0]%…}`, and zsh `${0:h}` / `$0:h`.
- On a match, raise `GateError("invalid_command", resource.path, …)`. The message names
  the 1-based line number. It says that gate commands run as `/proc/self/fd/N` on Linux,
  so `$0` never names the resource. It tells the author to reach sibling resources as
  `commands/<name>` relative to the gate bundle working directory, and to save `$PWD`
  first if the script changes directory. Keep the message to one or two sentences,
  matching the existing `invalid_command` text.
- Put the pattern in one module-level compiled regex, with a short docstring that
  explains why. Do not try to recognize "safe" resolved forms such as
  `readlink -f "$0"`. The contract is "use the working directory", and those forms only
  work because the descriptor happens to be inherited.

This one choke point covers direct creation (`service_creation.py`), staged gate-turn
preparation (`gate_turn/staged_contract.py`), and both `content` and `source` resources.
A failed creation has to leave no bundle behind, just like the existing
`invalid_command` header check.

Things that must keep passing:

- `exec python3 "$0" "$@"`. This is the built-in `python_gate_command_script` trampoline
  in `notification_gates/entrypoints.py`.
- `echo "$0"`, `basename "$0"`, and `dirname "$repo"`.
- Comment lines that mention `dirname "$0"`.
- ELF resources and non-executable resources.

Before finishing, confirm that no built-in adapter command body in `src/sase` trips the
check. Grep the command templates and run the existing gate suites listed under Tests.

### 2. Document the contract in the gate skill source

In `src/sase/macros/skills/sase_gate.md`, the paragraph that begins "Option and
operation commands run with the gate bundle as their working directory" (around
line 266) needs one or two more sentences:

- A command is exec'd through its verified descriptor, so `$0` (and Python's `__file__`)
  is `/proc/self/fd/N` on Linux, never the resource path.
- Reach a sibling resource as `commands/<name>` relative to the working directory. Save
  `$PWD` before any `cd`. Never use `dirname "$0"`, which `sase gate create` rejects.

Keep the paragraph's current voice. Edit only the source template. Do not hand-edit or
deploy the generated chezmoi `SKILL.md` files: they get regenerated with
`sase skill init --force` from a clean tree after this lands (see the generated-skills
memory note).

### 3. Update the reference doc

`docs/reference/automation/notification-gates.md` describes the command contract in the
"Command-backed interaction gates" intro (around line 20). Add the same fact there in
one or two sentences:

- Commands run with the bundle as their working directory.
- On Linux `$0` is the descriptor path, so sibling resources are addressed as
  `commands/<name>`.
- `sase gate create` rejects `$0`-relative lookups with `invalid_command`.

This updates an existing feature's Reference page only, following the docs-routing
rules. Make no guide or tutorial changes.

## Tests

Put the new tests in a new file, `tests/test_gate_command_self_location.py`.
`tests/test_notification_gates.py` is already long; reuse its `gate_spec` and
`gate_home` fixtures if they are importable from `tests/_notification_gates_fixtures.py`
or `conftest`.

- **Creation rejects**, parametrized over the positive forms above:
  - `dirname "$0"`, `$(dirname -- "$0")`, `` `dirname $0` ``, `dirname "${0}"`,
    `dirname "${BASH_SOURCE[0]}"`, `${0%/*}`, `${BASH_SOURCE%/*}`, `${0:h}`.
  - Each case asserts `code == "invalid_command"`, that the message contains the line
    number and `commands/<name>`, and that the bundle root does not exist.
  - Include one `source`-file case.
- **Creation accepts**, parametrized over the negative forms above: the
  `python_gate_command_script(...)` output, `echo "$0"`, `basename "$0"`,
  `dirname "$repo"`, and a commented `# dirname "$0"` line.
- **Runtime regression** (add to `tests/test_gate_command_exec_portability.py`, where
  the `/proc` and no-`/proc` fixtures already live): build a bundle with
  `commands/outer`, which runs `sh commands/inner`, and `commands/inner`, which prints a
  JSON value.
  - Run `outer` through `run_owned_command` with `/proc` present and again under the
    existing `without_proc` fixture. Assert that both succeed with the same stdout.
  - With `/proc` present (skip if absent), also assert that a command printing `$0`
    reports a path that starts with `/proc/self/fd/`. That pins the fact the docs now
    state.

Run the focused files, then the existing gate suites:
`tests/test_notification_gates.py`, `tests/gate_turn/`,
`tests/test_gate_command_exec_portability.py`, and
`tests/test_gate_command_proc_env.py`. Then run the repo's standard check per the
lint-and-test memory note.

## Out of scope

- Changing `_exec_target`. Exec'ing the real path on Linux would reopen the hash-to-exec
  race that the descriptor exec closes.
- Exporting a new bundle-path environment variable. The working directory already is the
  bundle.
- Re-issuing the failed beads-2.10 install gate. Its scripts are hash-locked, so it
  needs a new gate whose `on_host` uses `body="commands/${step}_body"`. That is a
  separate operational step.
