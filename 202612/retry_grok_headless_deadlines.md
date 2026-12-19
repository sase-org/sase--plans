---
tier: tale
title: Retry Grok Build headless response deadlines
goal:
  Route Grok retry_deadline failures through the existing bounded retries while
  preserving work in progress.
size: small
proposed_by: bbugyi200.athena.1og
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-19 06:32:17
status: wip
---

# Retry Grok Build headless response deadlines

When Grok exits because the model missed its headless response deadline, give the agent
the same bounded, workspace-preserving retry it already gets for a truncated Grok
response.

## Failure and diagnosis

Grok 4.6 exited with code 1 during repository inspection for `sase-1yx.10.1.7.1.3`. The
saved error chat
`gh_sase_org__sase-tmp_261219_041959-workflow_tmp_261219_041959_main_ERROR-261219_042004`
contains this diagnostic on stderr and repeats it under `[result]` before partial
assistant output.

```text
Error running LLM provider command (exit code 1)
stderr: Error: Internal error: {
  "message": "The model did not answer within 300s, the headless retry deadline.",
  "error_kind": "retry_deadline"
}
```

`_grok_invocation.py` raises on the nonzero exit. `_invoke.py` preserves the diagnostic
in `LLMInvocationError`, and the workflow wraps that error with the step name. Replaying
the saved response through `src/sase/axe/run_agent_exec_retry.py::handle_workflow_error`
returned `raise` with zero retries. Both the active Grok configuration and
`find_retry_config_for_error` missed it. Grok quota detection also returned no match.
The transcript establishes the timeout but cannot explain the upstream delay or
guarantee a later attempt will succeed.

## Change

In `src/sase/llm_provider/_grok_provider.py`, extend
`GrokProvider.llm_default_retry_config()` beside the existing `max_tokens_truncation`
pair. Add two case-insensitive substring patterns and briefly document the observed CLI
error.

- Match the quoted JSON value `"retry_deadline"` including its double quotes. This
  handles compact and pretty JSON while excluding identifiers such as
  `retry_deadline_seconds`.
- Match `headless retry deadline` independently for message-only reports. The duration
  may change. Avoid generic matches on `timeout`, `deadline`, `Internal error`, or exit
  code 1 because the lookup also scans other providers' failures.

Keep the existing retry budget, waits, continuation prompt, workspace preservation and
user overrides. A fresh attempt can recover from a transient stall but costs time and
can repeat work. Use the runner's existing guards for quota, cancellation, host failures
and staged handoffs. Leave Grok's own timeout, shared matching logic, default YAML,
routing and bead recovery alone. Do not rerun or change the incident bead.

This is provider-specific metadata under `decisions:adapters-normalize-harnesses` and
`decisions:rust-core-required`. Reuse the host's existing retry path under
`decisions:single-turn-agents` and `decisions:handoffs-end-through-host-completion`. A
failed turn remains outside strand escalation per
`decisions:below-floor-strands-escalate`.

## Regression tests and verification

1. In `tests/llm_provider/test_grok_provider_metadata.py`, start with a sanitized
   fixture matching the error above, its repeated result and a short partial output.
   Prove that both the Grok hook and cross-provider lookup recognize it and select
   Grok's policy. Exercise compact kind-only JSON and message-only text with a different
   duration separately. Check that unrelated internal errors, generic timeouts and
   similar identifiers still miss the Grok defaults. Retain the truncation tests.
2. Exercise the wrapped failure in `tests/test_axe_run_agent_exec_retry_workspace.py`
   with the real Grok defaults, a temporary workspace with an update target, and mocked
   sleep and workspace preparation. Verify one retry per failed invocation despite
   repeated text, no re-preparation, and one continuation prompt across attempts.
   Exhaustion must return `raise`. The in-memory replay with these patterns produced
   `continue` three times with waits of 60, 300 and 1800 seconds, then `raise`. Make no
   live provider calls.
3. Show that the new positive case fails before the change and passes after. Run the two
   focused test modules and the existing `tests/test_staged_failure_boundaries.py`
   tests. Finish with `sase tool run check` per `decisions:guarded-recipes` and
   `decisions:check-full-is-explicit`.
