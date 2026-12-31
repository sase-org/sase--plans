---
tier: tale
size: small
title: Only the runner that owns an agent scope may sweep it
goal:
  A nested agent runner that shares another agent's scope can no longer kill that agent
  when it exits.
proposed_by: bbugyi200.athena.sase-2a7--review
proposed_with: codex/gpt-6.3-astra
bead: sase-2a7
create_time: 2026-12-31 12:34:36
status: wip
---

- **BEAD:**
  [sase-2a7](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2a7/README.md)

# Only the runner that owns an agent scope may sweep it

Task bead: `sase-2a7` (fix whatever caused the `dev-4f.1.13` agent to fail).

## What happened

`dev-4f.1.13` was killed by its own end-to-end test, through a SASE bug.

1. The agent was writing a sase-bob e2e harness that runs `sase bead work` in an
   isolated world and lets it start real, detached agent runners.
2. That world's `PATH` holds only a virtualenv and a `git` shim, so
   `shutil.which("systemd-run")` finds nothing. `detach_scope()` then returns the
   command unwrapped, and the inner runners stay in the outer agent's
   `sase-agent-<pid>-<ns>.scope`.
3. The first inner runner ended at 12:05:57 and ran
   `sweep_own_agent_scope(context="exit")`. `_own_agent_scope()` accepts any runner
   process whose cgroup is a `sase-agent-*.scope`, so the inner runner took the outer
   agent's scope for its own.
4. It protected only itself and its descendants, and sent SIGTERM to the rest. Its log:
   `[scope-sweep exit] terminated 9 leaked process(es) in sase-agent-513768-….scope: 704372 python …run_agent_runne, 546711 claude claude -p …`
5. The outer agent's provider exited with 143 and the run was recorded as
   `Kill source: external (no user-kill intent)`.

A throwaway scope with an outer and a nested fake runner reproduces it: the outer one
exits with 143. With the ownership check below it survives.

This can hit any agent that starts a nested runner where `systemd-run` is not on `PATH`.

## Fix

Being in an agent scope does not prove that the scope is yours. The launcher knows,
because it names the scope, so let it hand that proof to the runner.

1. **`src/sase/agent/_scope_sweep_types.py`**: add
   `AGENT_SCOPE_UNIT_ENV = "SASE_AGENT_SCOPE_UNIT"`, re-exported by
   `sase.agent.scope_sweep` like its neighbours. Keep it here and not in
   `env_contracts.py`. A running process can first import the sweep modules between
   turns or on exit, next to an already loaded, older `env_contracts`.
2. **`src/sase/detach_scope.py`**: give `detach_scope()` an optional
   `unit_env: str | None = None`. When it wraps the command in `systemd-run`, add
   `--setenv=<unit_env>=<unit_name>.scope` before `--`. Every path that returns the
   command unwrapped adds nothing. The default leaves all other callers' argv unchanged.
3. **`src/sase/agent/launch_spawn.py`**: `detached_runner()` passes
   `unit_env=AGENT_SCOPE_UNIT_ENV`. Both launch paths use this function
   (`spawn_agent_subprocess` and `reboot/replay.py`). In `spawn_agent_subprocess()`,
   also remove `AGENT_SCOPE_UNIT_ENV` from the local copy of `extra_env` before building
   the launch request or saving the runner start file. Keep the scope imports lazy.
4. **`src/sase/agent/_scope_sweep_own.py`**: `_own_agent_scope()` returns `None` unless
   `os.environ.get(AGENT_SCOPE_UNIT_ENV)` equals the unit read from the cgroup. Log the
   refusal at info level with the unit's name, and list the new rail in the docstring.

Why this is sound:

- The marker and the scope come from the same `systemd-run` command, so a runner has the
  marker only if it got the scope. `--setenv` with `--scope` was checked on systemd 257,
  including that it replaces an older value.
- `runner_process_env()` drops ambient `SASE_AGENT_*` variables on both paths, then
  merges `prepared.env_delta` and `extra_env`. Removing the key at the source prevents
  both merges from restoring the parent's marker on an unwrapped launch. It also keeps
  the key out of `runner_start.json`, where an unknown input makes replay invalid.
  Replay already accepts only known saved values and gets a fresh unit when wrapped.
- This is host process setup and teardown under `decisions:rust-core-required`. The
  existing Rust launch wire and binding carry the argv and environment unchanged.
- The lean waiter and the code-refresh re-exec keep the environment and the pid, so an
  owner stays the owner across them.

Rejected: looking for another live runner in the scope. The owner would then also refuse
to sweep when a nested runner is what leaked, and a nested runner is re-parented, so its
ancestry proves nothing.

## What changes in behavior

- A nested runner without its own scope no longer sweeps. Its leftovers belong to the
  outer agent's scope, whose owner still sweeps them.
- A runner launched before the update has no marker. It skips the sweep if it loads the
  new sweep code, while a runner that already imported the old sweep keeps the old
  behavior until it exits or re-execs. With teardown and the scheduled
  `orphan_agent_scope_reap` job enabled, eligible leftovers can be reaped once the scope
  is old enough and no runner or `systemd-run` remains. No feature flag or migration is
  needed.
- The reaper, `sase agent kill` and the spare patterns do not change. This agrees with
  `decisions:stop-needs-a-request`: a sweep is cleanup, so it must never reach an agent
  that nobody asked to stop.

## Tests

- `tests/test_agent_scope_sweep_own.py`: set the marker where the existing tests expect
  a sweep. Add cases that decline: no marker, and a marker that names another unit. Add
  one through `sweep_own_agent_scope()` with an outer runner in the scope and no marker.
  Record calls with a fake `os.kill` and assert there are none, so a regression cannot
  signal real PIDs from the fake process table. Re-export new tests from
  `tests/test_agent_scope_sweep.py`, as that module does for the others.
- `tests/test_agent_scope_nested_slice.py::test_own_sweep_resolves_nested_scope`: set
  the marker.
- `tests/test_detach_scope_command.py`: `unit_env` adds the `--setenv` argument with the
  `.scope` name before `--`; without `systemd-run`, the command stays as it was.
- `detached_runner()` puts the marker for its own unit in the argv, and returns
  `prepared` unchanged when no scope is available.
- Use `tests/test_runner_start_relaunch.py::test_an_ordinary_waiter` to exercise the
  complete environment merge. Supply a parent marker in both the environment and
  `extra_env`, and a stale ambient marker at relaunch. With wrapping disabled by the
  test suite, both boots must lack the marker and the start file must remain replayable.
- New `tests/test_agent_scope_sweep_live.py`. Use the prerequisites of
  `tests/test_agent_scope_reaper_live.py`, including clearing both detach-disable
  variables. If needed, probe systemd availability separately. Once available, a nonzero
  exit from the test command must fail the test, since it could be the outer runner
  dying. Launch the outer fake `run_agent_runner.py` through the real wrapper and verify
  its marker matches the fresh throwaway unit. Have it start a nested fake runner with
  the marker removed. The nested `sweep_own_agent_scope(context="exit", enabled=True)`
  must decline and both runners must exit successfully. For the owner sweep, let an
  intermediate process start a bounded sleeper and exit, since the sweep protects live
  descendants. Check the sleeper's PID in the owner's `terminated` result. **Before
  either fake runner calls the sweep, explicitly abort unless its own cgroup unit
  matches the fresh throwaway name passed independently of the marker.** A bare Python
  assert can be disabled.

Tests must set or delete the marker themselves: an agent's shell carries a real one.

## Docs

In `docs/reference/config/agents-and-runners.md`, section `agent_scope_teardown`, say
that only the runner a scope was created for sweeps it, and that a nested runner without
its own scope leaves its leftovers to the outer agent. Read the `docs_writing.md` memory
first.

## Finish

1. Run `just install-venv` if needed, `just fix`, then `sase tool run check`
   (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
2. Confirm that the new live test ran and was not skipped on this machine.
3. Record the return before closing. It needs evidence, so use the commit SHA if there
   is one by then, or else this plan's ref:
   `sase bead return sase-2a7 -o done -s '<summary>' -v '<how Bryan checks it>' -e <ref>`
4. `sase bead close sase-2a7 --note "<what you verified>"`

## Not in this plan

- sase-bob's harness. `dev-4f.1.13` was relaunched and is editing it now. A note on its
  bead already explains the kill and the workaround until this lands
  (`SASE_DETACH_SCOPE_DISABLE=1` in the e2e world).
- The inner agents' own earlier failure
  (`workflow_name: expected word (no spaces), got 'git-Sase Lab'`). It did not cause the
  kill. The same note reports it to that agent.
