---
tier: tale
title: Stop tests from writing to the real ~/.sase, and clean up today's leak
goal:
  The agent_state_refresh error storm ends because the leaked esc-republish project is
  gone from the live state, and a pytest run that skips tests/conftest.py is refused
  instead of writing to the real ~/.sase.
size: medium
proposed_by: bbugyi200.athena.1m7
proposed_with: claude/opus
create_time: 2026-12-12 11:54:50
status: wip
---

# Plan: Stop tests from writing to the real ~/.sase, and clean up today's leak

## What went wrong

The digest lists 13 errors from 3 causes. Twelve of them trace back to one leaked test
project.

At 09:41 on 2026-12-12 an agent checked an edge case with a throwaway test file in
`/tmp`:

```bash
pytest --rootdir . /tmp/test_probe_gate_failure.py
```

pytest only loads `conftest.py` files that sit above the test file, so
`tests/conftest.py` never loaded. That file installs all of the suite's home isolation.
The probe imported helpers from `tests/test_escalation_republish.py`, and those helpers
wrote a fake project named `esc-republish` into the real `~/.sase`.

| Digest cause                           | Errors | Explanation                                                                                                                                                                                                                            |
| -------------------------------------- | -----: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agent_state_refresh ... errors=1`     |     11 | `esc-republish` is enabled but has no checkout, so every tick reports an error.                                                                                                                                                        |
| `agent_state_refresh` `project_failed` |      1 | `roost` has no `roost--agents` repo on GitHub. It has failed 203 times in a row, but that failure alone leaves `errors=0`, so the job stays green. It reached the digest only because the leaked project made the whole tick an error. |
| `epic_liveness` timed out after 40s    |      1 | A single slow run that overlapped a live `sase` code swap at 10:30. The runs checked since then took 3 to 9 seconds.                                                                                                                   |

This is the same hole as bead `sase-1xb`. Earlier the same day, a `--noconftest` run
deleted the installed shell completions. That fix guarded only the completion writers.
This plan closes the hole for every caller of `sase_home()`.

## Approach

Nearly all Python state paths resolve through `sase_home()` in `src/sase/core/paths.py`,
at about 250 call sites. Guard that one function rather than each writer.

A trial of this guard, run as a throwaway pytest plugin, found:

- **sase:** no test hit it, across about 14,300 tests. There were 108 hits while pytest
  was still collecting, all of them config and state lookups at import time. The guard
  must therefore apply only while a test is running.
- **sase-github:** 94 hits. All 355 tests pass once `SASE_HOME` is redirected.
- **sase-telegram:** 933 hits. All 893 tests that ran pass once `SASE_HOME` is
  redirected.
- **sase-listen, sase-spotify, sase-research-artifacts:** no hits.

So the two plugin suites use the developer's real `~/.sase` today, and each needs one
fixture.

## Steps

### 1. Isolate the two plugin suites

Open `sase-github` and `sase-telegram` with `/sase_repo`. In each, add an autouse
fixture to `tests/conftest.py` that points `SASE_HOME` at a fresh temporary directory
for every test. `sase-github` has no `tests/conftest.py` yet, so create it.

Their CI runs against `sase` master, so these fixtures must land with the guard or
before it. They work with or without the guard.

### 2. Add the guard

In `src/sase/core/state_write_guard.py`, add a check that `sase_home()` calls on the
path it is about to return:

- Do nothing unless `PYTEST_CURRENT_TEST` is set. Outside pytest the cost is one
  environment lookup.
- Allow the path if it is at or below the published `SASE_PYTEST_SANDBOX_DIR`. Check
  this first, so a sandbox that happens to live under the real `~/.sase` still works.
- Otherwise raise the existing `_PytestStateIsolationError` when the path is at or below
  the real account's `.sase`. Use `_account_home()`, which ignores `HOME`.
- Cache the comparison on the raw path strings, so tests do not resolve symlinks on
  every call.

The error message should say how to fix it: put the test file under `tests/`, drop
`--noconftest`, or set `SASE_HOME` to a throwaway directory.

### 3. Close the import-time way around it

`src/sase/ace/tui/bgcmd.py` computes `BGCMD_STATE_DIR` at import time, which is before
isolation starts and before the guard applies. Replace the constant with a function, and
update `tests/test_bgcmd.py` and `tests/test_procs_oneshot.py`. It was the only
import-time use found in `src`, `tests`, and `tools`.

### 4. Test it

- In `tests/test_state_write_guard.py`, cover: refused for the account's `.sase` and for
  a directory below it; allowed inside the sandbox, including a sandbox under the
  account's `.sase`; allowed during collection; allowed outside pytest.
- In `tests/test_pytest_isolation_guards.py`, reproduce the incident in a nested pytest
  run. Put a probe file outside `tests/`, have it call `write_project_file`, and assert
  that it is refused and writes nothing. Cover the `--noconftest` form too. Use a fake
  account home throughout, never the real one.
- Some existing tests fake `_account_home()` and match a specific refusal message. If
  the new check now fires first, update the expected message without weakening the
  assertion that nothing was written.

### 5. Document it

Update the pytest safety paragraph in `docs/contribute/development.md`. State that a
test file outside `tests/` does not load the suite's isolation, and that SASE now
refuses to resolve the real state home there.

### 6. Clean up the live state on athena

Move files into `~/.sase/rescue/20261212-leaked-esc-republish/` rather than deleting
them. Before moving each one, confirm it belongs to the fake project.

| Leaked item under `~/.sase`                                                        | Action                                                           |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `projects/esc-republish/`                                                          | Move                                                             |
| `chats/202612/demo_patch-ace_run-lane__gate-20261212094154.md`                     | Move                                                             |
| `dismissed_bundles/202612/20261212120000.json`                                     | Move                                                             |
| `recent_dismissed_agent_groups/recent-20261212T145301746401Z-5d2a0839f3df.json`    | Move                                                             |
| `interaction_requests/.locks/question/ae762a0e-5b0f-5488-a3ba-cc09c9891fe7.lock`   | Move (empty file)                                                |
| `escalation_incidents/ledger.json`, key `publishing_claims["inc-offline"]`         | Copy the ledger first, then remove only this key under its lock  |
| Two rows in `agent_artifact_index.sqlite`, one in `dismissed_bundles/index.sqlite` | Use `sase agent index gc` and `sase agent archive rebuild-index` |

Do not hand-edit `agent_name_registry.json`, the caches, logs, or proc history. The
leftover `lane--0` name there is harmless.

### 7. Close the bead

Close `sase-1xb` with a note on what was verified. It also suggests a clearer error when
a stale `sase_core_rs` breaks the conftest import. That is a convenience, not part of
the hole, so say in the note that it was left out.

## Verification

- `just check` passes in `sase`, run the way `lint_and_test.md` describes. Per
  `decisions:check-full-is-explicit`, do not run `just check-full`.
- Both plugin suites pass against this `sase` tree with the guard active.
- `sase project list` no longer shows `esc-republish`.
- The next scheduled `agent_state_refresh` run, about every five minutes, reports
  `errors=0`. Read its result file under `~/.sase/axe/lumberjacks/checks/chops/`.

Two failures already exist without this change:
`test_handler_output_passes_prettier_check`, and
`test_scaled_suite_runs_share_capacity_and_release_after_sigkill` (socket path too
long).

## Left alone on purpose

- **`roost`:** its missing sidecar repos belong to bead `tailnet-29`. They will keep ACE
  run pruning paused after this cleanup, with 2 unreadable sources instead of 4.
- **`epic_liveness` timeout:** one slow run during a code swap does not justify a
  change.
- **How `agent_state_refresh` reports errors:** an enabled project with no checkout is a
  real problem, and this alert is how the leak was found.
- **`src/sase/axe/runner_auto_restart_doorbell.py`:** it resolves the state home itself.
  It must stay standard-library only with no function-local imports, and a test enforces
  that, so it cannot call the guard.
- **Paths outside `~/.sase`:** `~/.config`, `~/.cache`, and `~/.local/state` do not
  resolve through `sase_home()` and are not covered.
