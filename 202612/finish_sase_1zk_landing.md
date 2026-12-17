---
tier: tale
size: small
title:
  Finish the sase-1zk landing — the service-host test never SIGTERMs its own process,
  then close the epic
goal:
  The service-host lifetime tests stop the host only after its SIGTERM handler is
  installed and otherwise fail as normal assertions, a 20-run loaded proof at -n 8
  closes sase-1vm, and epic sase-1zk is closed with its plan file marked done.
proposed_by: bbugyi200.athena.sase-1zk.land
proposed_with: claude/opus
bead: sase-1zk
status: done
---

- **PARENT:**
  [202612/master_gate_green_codex_cliff_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)
- **BEAD:**
  [sase-1zk](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1zk/README.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1zk.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.land.md)
- **COMMITS:**
  - [c26f916](https://github.com/sase-org/sase--plans/commit/c26f916b889bafe34792dffcea232accac31d7ed)
    — docs(plans): mark sase-1zk epic plan done after landing closeout

# Plan: finish landing epic sase-1zk

## Context

Epic `sase-1zk` ("High-impact task bead round: Master Gate green, Codex cliff, and
silent-loss fixes") has all nine phases closed. Its land agent verified the epic's
commits and closed 13 of the 15 task beads plus 5 hygiene beads with evidence. It filed
the follow-ups (`sase-1zn`, `sase-1zo`, `sase-1zp`, `sase-1zq`, `sase-1zr`; `+1` on
`sase-1xu`, `sase-1vw`, `sase-1vx`) and recorded them in an epic note. It also fixed one
integration red: `tests/test_bead/test_cli_return.py` asserted the 3.13-only argparse
help format and turned Master Gate red again after `fa10cef62c`. The epic has no
`--epic-symbol` entries and no parent bead.

One phase did not finish its job. That is the only remaining work. Phase 6
(`worker-sigterm`, commit `94c3dad407`) was supposed to make
`tests/service/test_service_host_registry.py::test_run_host_registers_for_its_lifetime_and_removes_on_exit`
never kill its own pytest process (task bead `sase-1vm`). It is not fixed:

- The phase's new comment says "The host installs its SIGTERM handler before publishing
  its registry entry". That is backwards. In
  `src/sase/service/host_lifecycle.py::run_host`, `_register_account_host()` publishes
  the registry entry first, then `lock.write_holder_pid()` runs, and only then does
  `_install_signal_handlers(host)` run. The `_stopper` thread waits only for
  `_live_service_hosts()` to be non-empty, so under load it can still send `SIGTERM`
  while the disposition is the default and kill the process.
- Proof: phase 6's own later check, ToolRun `3f63ec210fda03b683ef0040cf1e10d1`, ran on
  the fixed tree. It printed `tests/service/test_service_host_registry.py ......` and
  then the whole run died with exit `241` (256 − 15, i.e. SIGTERM).
- If the registration wait times out, the stopper returns without stopping `run_host`,
  so a host that registers late runs until the 30 s reconcile loop is torn down. The
  test hangs instead of failing.
- Sibling tests still `os.kill(os.getpid(), signal.SIGTERM)` from a `finally:` even when
  their readiness wait failed: `tests/service/test_service_host_lifetime.py` (two
  drivers, around lines 107–113 and 257–267) and
  `tests/service/test_service_host_exited_status.py` (around lines 75–82). Their
  happy-path predicates (heartbeat, reconcile count, host state) happen after the
  handler is installed. Their failure path still kills the worker.
- No phase recorded the required loaded proof: at least 20 runs at `-n 8` with no worker
  crash.

Governing decisions: `decisions:check-full-is-explicit` (verify with
`sase tool run check`; never run `just check-full`), `decisions:guarded-recipes` (run
guarded recipes through `sase tool run`), and `decisions:ci-two-speed-split` (Full CI is
scheduled; never wait for it). The epic's own reviewer decisions are final and need
nothing more here.

All changes are test-only. Do not change `run_host` or any other runtime code. Never
weaken an assertion.

## Step 1 — A shared stop helper that signals only an armed host

In `tests/service/service_host_scenario_helpers.py`, add one helper that every
service-host thread driver uses. Name and exact shape are your call. Contract:

- Capture the pre-host `SIGTERM` handler in the main thread before the driver thread
  starts (`signal.getsignal(signal.SIGTERM)`; reading it is legal from any thread).
- Wait, with the existing `_wait_for` and a timeout, until both hold:
  1. the test's own readiness predicate (for example, the registry entry is visible),
     and
  2. `signal.getsignal(signal.SIGTERM) is not <pre-host handler>`, meaning `run_host`
     has installed its handler.
- If both hold, deliver `os.kill(os.getpid(), signal.SIGTERM)`. This exercises the real
  signal shutdown path.
- Otherwise, record an `AssertionError` for the main thread and stop the host without a
  signal: `host._running = False; host._nudge.set()`. Those are the same two writes the
  installed handler makes, so `run_host` exits its loop cleanly. Never signal an unarmed
  process.

Then:

- Rewrite `_stopper` in `test_run_host_registers_for_its_lifetime_and_removes_on_exit`
  to use the helper. Construct the `_ServiceHost()` before the thread so the fallback
  can reach it. Fix the wrong comment. Keep `assert not stopper.is_alive()`, the
  main-thread assertion on recorded errors, and every existing registry and state
  assertion.
- Convert the three sibling drivers named above the same way. Keep their in-thread
  assertions, but record failures for the main thread to assert, so a failed readiness
  wait or assertion ends in an `AssertionError` and never a self-SIGTERM of an unarmed
  process. The `SIGUSR1` nudge in the lifetime driver already runs after reconcile, so
  it stays.

## Step 2 — Regression tests for both failure modes

Add focused tests, in `tests/service/test_service_host_registry.py` or a small sibling
file:

1. **Race window.** Monkeypatch `sase.service.host_lifecycle._install_signal_handlers`
   with a wrapper that sleeps about 0.5 s before calling the original. This widens the
   window after the registry entry is published. The lifetime test flow must still pass,
   meaning the helper waited for the handler. Before the fix this shape could kill the
   process, so prove the old behavior only in a `pytester.runpytest_subprocess` child,
   never in the worker itself. That proof is optional.
2. **Forced timeout.** Make readiness never hold, for example by monkeypatching the
   readiness predicate or a short timeout plus a registration that is never observed.
   The driver must take the no-signal fallback, `run_host` must return, and the test
   body must surface an `AssertionError`. Run this case through
   `pytester.runpytest_subprocess` (the pattern
   `tests/test_hijack_typed_launch_order.py` uses) and assert the child reports a normal
   failure (`assert_outcomes(failed=1)`) rather than dying by signal.

## Step 3 — Verify

1. Targeted:
   `.venv/bin/python -m pytest -q -n0 tests/service/test_service_host_registry.py tests/service/test_service_host_lifetime.py tests/service/test_service_host_exited_status.py`
   plus your new tests.
2. Loaded proof (required to close `sase-1vm`): at least 20 consecutive invocations at
   `-n 8` with zero failures and zero crashed workers. Include one shape that runs the
   lifetime node on every worker at once, for example `-n 8 --dist=each` on the registry
   node. The registry directory is isolated per test by
   `tests/_conftest_environment.py`, so `--dist=each` is safe. For example, run
   `sase tool run -- bash -c 'for i in $(seq 1 20); do .venv/bin/python -m pytest -q -p no:randomly -n 8 --dist=each "tests/service/test_service_host_registry.py::test_run_host_registers_for_its_lifetime_and_removes_on_exit" tests/service/test_service_host_lifetime.py tests/service/test_service_host_exited_status.py || exit 1; done'`.
   If it outruns your foreground timeout, use `/sase_monitor`. Record the ToolRun id,
   loop count, and pass counts.
3. `sase tool run check` must succeed.

## Step 4 — Close the task beads

1. Close `sase-1vm` with
   `sase bead close sase-1vm --note "<fix SHA or 'this tale's commit'; root cause (registry published before handler install); repro (ToolRun 3f63ec210fda03b683ef0040cf1e10d1 exit 241); loaded-proof ToolRun id and counts; check ToolRun id>"`.
   Re-read it with `sase bead read sase-1vm -r "<why>"` to confirm it closed.
2. `sase-1yf`: phase 9 (`3899e5b3f1`) is verified locally, but no Full CI `visual-test`
   had run on a SHA containing it at landing time. Check once, without waiting:
   `gh run list --workflow full.yml -L 5`. Find a completed run whose head SHA contains
   `3899e5b3f1` (`git merge-base --is-ancestor 3899e5b3f1 <sha>`). If that run's
   `full / visual-test` job did not fail
   `test_agent_session_conversation_monitor_phase_png_snapshot`, close `sase-1yf` with
   the run id in the note. Its other failures may only be beads already filed, such as
   `sase-1zr`. If no such run exists yet, leave `sase-1yf` open; the lander's note
   already records the gap. Do not trigger CI and do not poll.
3. Do not close or edit any other task bead. `sase-1vx`, `sase-v6`, and `sase-14r` stay
   open on purpose.

## Step 5 — Epic closeout (the final step)

1. Run `sase bead epic-symbols sase-1zk`. The lander found none. If any appear, resolve
   each (wire it up, privatize it, add a non-test pragma, or delete it per the Symvision
   epic-whitelist policy) or, only if a still-open later bead needs the exemption,
   re-key the Justfile line to that bead.
2. Close the epic: `sase bead close sase-1zk --note "<verification>"`. Summarize:
   - phases 1–9 verified against their commits;
   - Master Gate run 49917677641 green on 94c3dad407 (Python 3.12.16, xdist 3.9.0);
   - the `test_cli_return` 3.12 integration fix;
   - 13 task beads and 5 hygiene beads closed by the lander;
   - `sase-1vm` closed here with its loaded proof;
   - `sase-1yf` closed or left open (say which);
   - `sase-1vx` and `sase-v6` left open with notes;
   - follow-ups `sase-1zn`/`1zo`/`1zp`/`1zq`/`1zr` and the `+1`s on
     `sase-1xu`/`1vw`/`1vx`.

   Never use `--force` merely to make the close succeed. If it is refused because of
   leftover `--epic-symbol` entries, finish that cleanup and close again.

3. Run `just symvision` and confirm the whitelist is clean.
4. Set `status: done` in the frontmatter of the epic's plan file: the PLAN path that
   `sase bead read sase-1zk -r "<why>"` shows,
   `plan:202612/master_gate_green_codex_cliff_round.md`. It currently says
   `status: wip`.
5. `sase-1zk` has no `parent_bead`, so the landing ends here.
