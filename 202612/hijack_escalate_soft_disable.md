---
tier: tale
title: Hijack recovery honors soft provider disables
goal:
  Escalate (and the other keep-work hijack recoveries) launch on a soft-disabled
  provider and are refused only when that provider is hard-disabled.
size: small
proposed_by: bbugyi200.athena.1jg
proposed_with: claude/opus
create_time: 2026-12-03 09:02:46
status: wip
---

# Fix: hijack Escalate refuses soft-disabled providers as if they were hard-disabled

## Problem

Choosing **Escalate** (and likewise Continue / Instruct / Rerun, the other keep-work
recovery actions) on a hijacked agent fails with an error toast reading "the pinned
provider is disabled", even when no provider is hard-disabled.

## Root cause (confirmed)

Provider disables have two modes (`src/sase/llm_provider/provider_disable.py`):

- `hard`: fail-closed. Launches are refused.
- `soft`: sparing only. Alias routing prefers other members, but the provider stays
  usable. The Rust routing classifier reports it as `MemberAvailability.SPARING`, not
  `UNAVAILABLE`.

The hijack recovery code checks whether the provider has _any_ active disable record and
never looks at its mode. Two call sites have this bug:

1. `src/sase/agent/hijack/_recover_prepare.py`, `_default_execution_facts` (≈ line 375):

   ```python
   provider_disabled = provider in disables
   ```

   These facts feed the Rust `hijack_recovery_validate_execution`.
   `validate_availability` in sase-core (`agent_hijack/execution.rs`) refuses with code
   `provider_disabled` / "the pinned provider is disabled" whenever the flag is true.
   This runs in `prepare` mode (`_recover_prepare.py` ≈ line 104) before the recovery
   CAS, which is the toast the user saw. It runs again in `dispatch` mode
   (`_recover_dispatch.py` ≈ line 121).

2. `src/sase/agent/hijack/_recovery_admission_dispatcher.py`, `_target_available` (≈
   line 401):

   ```python
   if provider in disables:
       return False, f"provider {provider!r} is disabled"
   ```

   This is the last revalidation before the strict successor spawn. Once site 1 is
   fixed, Escalate would still be rejected here.

Both sites then call `resolved_target_is_available(..., provider_disables=disables)`.
That call already classifies disables correctly through Rust: hard means `UNAVAILABLE`,
soft means `SPARING` (still available). So the explicit pre-check is redundant for hard
disables and wrong for soft ones.

Evidence from the live machine state (`~/.sase/llm_provider_disables.json` holds
`claude` and `grok`, both `mode: "soft"`, with no hard disables):

```
_target_available("claude/opus")  -> (False, "provider 'claude' is disabled")
_target_available("codex/gpt-5.5") -> (True, None)
resolved_target_routing("claude/opus", disables) -> availability=SPARING, provenance=('actual_soft_disable',)
```

The escalation ladder (`@large`, `@xlarge`) and the alias candidates in
`build_alias_candidates` correctly keep soft-disabled members as available, so the
preview offers a `claude/...` Escalate target. The pinned-target revalidation then
rejects that same target. The bug shipped because every hijack recovery test
monkeypatches `execution_facts` / `_target_available`. Neither real implementation was
ever run against a soft-disable record. Soft mode landed in August (`4d945b1cd4`). Both
checks were written in November (`7896ea657b`, `c6e2c87ba2`) without mode awareness.

## Scope and boundary

This is Python-only glue. The fix changes how Python _computes_ the `provider_disabled`
fact it already hands to Rust. It does not change the Rust decision logic, the wire
schema, or the `sase-core` pin. The hard/soft mode comes from the Rust-backed
`TemporaryProviderDisable` wire record (`.is_hard`). The same pattern appears in
`src/sase/agent/launch_guard.py` (≈ line 340) and `src/sase/tmux_agent/cli.py` (≈ line
603). This is consistent with `decisions:rust-core-required`, because no domain logic is
reimplemented in Python.

Non-goals:

- Rewording the Rust refusal message ("the pinned provider is disabled") in sase-core.
  After this fix it only fires for hard disables, so it becomes accurate.
- Changing preview / alias-candidate selection, which already handles soft disables
  correctly.
- Editing the fakey harnesses (`tests/fakey/_agent_hijack_canary_harness.py`,
  `tests/fakey/test_agent_hijack_e2e.py`) or `tests/_agent_hijack_recover_helpers.py`,
  which stub `_target_available` for unrelated reasons.

## Changes

### 1. `src/sase/agent/hijack/_recover_prepare.py`: `_default_execution_facts`

Set `provider_disabled` only for an active **hard** disable:

```python
disables = peek_active_provider_disables()
disable = disables.get(provider)
provider_disabled = disable is not None and disable.is_hard
...
if provider_disabled:
    reason = f"provider {provider!r} is hard-disabled"
else:
    # unchanged: resolved_target_is_available(f"{provider}/{model}", provider_disables=disables)
```

Keep everything else the same, including the fail-closed `except` and the
`model_unavailable = not available and not provider_disabled` derivation. A
soft-disabled provider now falls through to `resolved_target_is_available`. That call
receives the full `disables` snapshot, so Rust routing still sees the soft record and
reports `SPARING` → available.

### 2. `src/sase/agent/hijack/_recovery_admission_dispatcher.py`: `_target_available`

Make the same change:

```python
disables = peek_active_provider_disables()
disable = disables.get(provider)
if disable is not None and disable.is_hard:
    return False, f"provider {provider!r} is hard-disabled"
if not resolved_target_is_available(f"{provider}/{model}", provider_disables=disables):
    return False, f"provider/model {provider}/{model} is unavailable"
```

Update the `_preview_recovery.py` / `recover_release.py` docstrings only if they claim
that _any_ disable refuses recovery. As of now they say "disabled provider" generically,
which stays accurate.

### 3. Regression tests: new file `tests/test_agent_hijack_recover_soft_disable.py`

Build disable records with
`TemporaryProviderDisable(version=2, provider="claude", created_at=<positive float>, expires_at=None, source="test", mode="soft" | "hard")`.
Both helpers import `peek_active_provider_disables` and `resolved_target_is_available`
_inside_ the function body, so monkeypatch the module attributes:

- `sase.llm_provider.provider_disable_peek.peek_active_provider_disables`
- `sase.llm_provider.model_alias_resolution_types.resolved_target_is_available`. Use a
  recording fake that returns `True`, so the test does not depend on which provider CLIs
  are installed. Have it assert that the soft record is passed through in
  `provider_disables`.

Cases:

1. `_default_execution_facts` with a **soft** `claude` disable and pinned target
   `claude/opus@xhigh`, `mode="prepare"`. Expect `provider_disabled is False`,
   `pinned_available is True`, `pinned_unavailable_reason is None`,
   `current_target == "claude/opus@xhigh"`, and that the availability fake was called.
   Use a record from `tests._agent_hijack_recover_helpers.record` (see
   `tests/test_agent_hijack_recover_preparation.py::_artifacts` for construction).
2. `_default_execution_facts` with a **hard** `claude` disable. Expect
   `provider_disabled is True`, `pinned_available is False`, a reason mentioning
   `hard-disabled`, and `model_unavailable is False`.
3. End-to-end through the real Rust validator: call
   `sase.agent.hijack._recover_prepare.validate_pinned_target(record, target, mode="prepare", seams=SimpleNamespace(execution_facts=None))`
   with a `held` record and
   `target = SimpleNamespace(concrete_target="claude/opus@xhigh", action="escalate")`.
   - With the soft disable, expect no exception. This is the exact scenario the user
     hit.
   - With the hard disable, expect `RecoveryRefusal` with `code == "provider_disabled"`.

   If the helper record is not a valid `held` wire record for
   `hijack_recovery_validate_execution`, build it the way `Flow` does in
   `tests/_agent_hijack_recover_helpers.py`. Do not hand-roll the wire shape.

4. `_target_available("claude/opus@xhigh")`:
   - soft → `(True, None)`
   - hard → `(False, "provider 'claude' is hard-disabled")`
   - a soft disable where the availability fake returns `False` → the
     `"provider/model ... is unavailable"` message. This shows the Rust routing check is
     still consulted.

Keep the new file well under the repo's line-count limits. Follow the existing hijack
test style: plain `pytest` functions and `monkeypatch`.

## Verification

1. `.venv/bin/pytest tests/test_agent_hijack_recover_soft_disable.py tests/test_agent_hijack_recover_preparation.py tests/test_agent_hijack_recovery_transaction_resilience.py tests/test_agent_hijack_recover_launch_failures.py -q`
2. `sase tool run check` (the agent-default gate; `just check-full` is not requested,
   per `decisions:check-full-is-explicit`).
3. Manual sanity check against the live state, read-only:
   `.venv/bin/python -c "from sase.agent.hijack._recovery_admission_dispatcher import _target_available; print(_target_available('claude/opus'))"`
   should print `(True, None)` while `claude` is only soft-disabled.
