---
tier: tale
title: Restore Telegram gate replies after a runtime update
goal:
  Recover inbound Telegram polling when a package moves and preserve undelivered gate
  replies across restart.
size: small
decisions:
  recover_receiver:
    ask:
      Restart Athena's receiver if still stuck, allowing queued Telegram taps on open
      gates to take effect?
    choices:
      restart:
        Restore inbound polling and let the existing handlers process pending Telegram
        updates.
      defer: Leave the live receiver alone and report the recovery command for later.
    default: restart
    why:
      A fresh process loads the updated packages. The stalled process cannot recover on
      its own.
    answer: restart
proposed_by: bbugyi200.athena.1oh
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 06:51:23
status: wip
---

# Restore Telegram gate replies after a runtime update

Get Athena receiving button presses again and prevent the receiver from silently waiting
forever when an update removes a package directory. One implementer can handle the
recovery, plugin change and regression tests together.

## Diagnosis

On December 19, 2026 at 06:04:59 Eastern, Athena's `telegram_receiver` log stopped at
"Telegram receiver runtime scan failed" while the service still reported a running
process. Outbound delivery continued, including a custom gate at 06:15 and a question at
06:30. Both later recorded TUI answers. The receiver logged no dispatch for these taps.
The exact contents of the Telegram queue are unknown.

Two stack samples showed the receiver in `wait_for_settled_generation` via the post-poll
refresh path. File tracing showed repeated ENOENT for the old
`site-packages/sase_core_rs` directory. The process mapped a deleted native extension
under `.sase_core_rs.removing.*`, consistent with the wheel cleanup in SASE's
`tools/dev_install_sase_core_rs`. A fresh interpreter from the same installation
resolved the editable packages and imported the receiver and core.

In the linked `sase-telegram` repo, `src/sase_telegram/receiver_runtime.py` resolves
loaded modules through `sys.modules`. The old interpreter keeps the removed origin.
Every failed scan resets the match count and sleeps 250 ms with no deadline. It never
reaches re-exec, exits for supervised restart, or returns to polling. A synthetic
removed module origin reproduced consecutive failures. This prevents all inbound
handling before gate selection or acknowledgement.

## Recover the live receiver

> [!decision] recover_receiver = restart At the start of implementation on Athena,
> recheck the receiver with `sase service proc show telegram_receiver` and
> `sase service proc logs telegram_receiver -n 30`. Confirm the same persistent wait
> with a current stack sample and verify fresh imports in the receiver's installed
> interpreter. If still stuck and enabled, run
> `sase service proc restart telegram_receiver` once. Skip a healthy replacement or an
> intentionally stopped receiver. If fresh imports fail, report the installation fault
> and proceed with the code fix.
>
> Verify a single replacement receiver, a fresh startup and resumed polling through the
> logs and a stack sample or normal update dispatch. Check for offset progress when
> updates arrive and that previously answered gates keep their original responses. An
> idle offset alone says nothing about health. Record separately whether a real callback
> was observed.

> [!decision] recover_receiver = defer Skip live intervention. Report the targeted
> restart command and the possibility of queued approvals taking effect when polling
> resumes.

Use the normal receiver as the only consumer. Never run a separate poll, reset the
offset, clear the queue, synthesize a live approval or resubmit a command. The existing
stale and already-handled checks must remain in force.

## Bound the refresh wait

1. Open `sase-telegram` with `/sase_repo` and follow its `AGENTS.md`. Keep the change in
   that plugin. In `wait_for_settled_generation`, use one monotonic deadline of 30
   seconds per refresh, with an injectable clock for tests. This leaves room for
   transient file replacements while bounding the retry loop to about one idle long
   poll. Check elapsed time even when scans succeed but disagree. Cap the final sleep by
   the remaining budget. Preserve two consecutive matching observations and reset the
   match on errors.
2. On exhaustion, raise a specific timeout carrying a concise reason for the last failed
   scan or continuing changes. Catch it in `_refresh_receiver_runtime` in
   `src/sase_telegram/scripts/sase_tg_inbound.py`. Emit one actionable, single-line
   diagnostic without credentials or callback data and return 75 (temporary failure).
   The configured `restart: on-failure` host or legacy receiver tick will launch a clean
   interpreter with current import paths. Preserve normal in-place re-exec after a
   stable scan and existing exit codes for unrelated failures. Never dispatch or advance
   the offset across refresh.
3. Update the plugin's `docs/inbound.md` long-poll section to explain the bound,
   supervised recovery, and how to recognize and revive an older stuck receiver. Remove
   the conflicting claim that every package upgrade needs manual retirement.

## Verification

- In `tests/test_receiver_runtime.py`, use fake time and a bounded scan guard. Reproduce
  a loaded module pointing at a removed package root. Prove permanent errors and
  alternating digests time out, and transient errors followed by two equal observations
  still settle. Include an error between otherwise equal observations. Avoid real
  sleeps.
- Extend `tests/test_integration.py::TestReceiverRuntimeRefresh` for timeout at startup,
  before polling and after fetching a fake gate callback. Verify exit 75, one useful
  diagnostic, no unsafe re-exec or dispatch, and unchanged saved offset. Model a fresh
  healthy receiver fetching that same update from the saved offset, routing it once and
  advancing the offset. Use isolated state, mocked Telegram and stubbed gate effects.
  Keep existing custom gate and duplicate tests green.
- Run focused tests and `sase tool run check` from the plugin checkout. Use `/sase_repo`
  to open `sase-core` for the plugin's local build dependency. Follow the project's
  monitor workflow for long verification. Distinguish live recovery from deployment of
  the permanent change in the final report.

## Boundaries

Keep receiver lifecycle in the plugin and leave shared gate semantics, native
installation and service restart policy unchanged (`decisions:rust-core-required`,
`decisions:gates-never-block`). Use the guarded project check
(`decisions:guarded-recipes`, `decisions:check-full-is-explicit`). No global reinstall
is needed (`decisions:global-install-is-human-only`). Leave commits and staged
continuation to SASE (`decisions:host-owned-completion`,
`decisions:handoffs-end-through-host-completion`).
