---
tier: tale
title: Show model@effort in Telegram message titles
goal:
  Telegram titles show the agent's recorded model and effort as "opus@high", with no
  provider. A launch title never guesses which member of a pool will run.
size: medium
decisions:
  hide_body_line:
    ask:
      Should Telegram drop the first body line that repeats the title with the old
      CLAUDE(opus) label?
    default: false
    why:
      You asked about titles, and that line is the one place the provider still shows.
    answer: false
  failed_title:
    ask: Should a failed agent's title say Failed instead of Complete?
    default: true
    why: Today even a failure with an error report says "✅ Agent Complete".
    answer: true
  match_lists:
    ask: Should /list and /show also write opus@high instead of opus @ high?
    default: true
    why: It gives the bot one spelling for a model, and it is a one-line change.
    answer: true
proposed_by: bbugyi200.athena.sase-287--review
proposed_with: codex/gpt-6.3-astra
bead: sase-287
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 00:30:12
status: wip
---

- **BEAD:**
  [sase-287](https://github.com/sase-org/sase--beads/blob/main/pages/sase-287/README.md)

# Plan: Show model@effort in Telegram message titles

## What changes for you

| Message                    | Title today                                | Title after                              |
| -------------------------- | ------------------------------------------ | ---------------------------------------- |
| Agent finished             | ✅✏️ **CLAUDE(opus) Complete**             | ✅✏️ **opus@high Complete**              |
| Agent failed with a report | ✅ **Agent Complete**                      | ❌ **opus@high Failed**                  |
| Plan review                | 📋 **CLAUDE(opus) Plan Review**            | 📋 **opus@xhigh Plan Review**            |
| Epic review                | 📋 **CLAUDE(opus) Epic Review · 4 phases** | 📋 **opus@xhigh Epic Review · 4 phases** |
| Agent launched             | 🚀 **CLAUDE(opus) Launched**               | 🚀 **opus@high Launched**                |

The agent name after the title, and the Bead and Runtime lines, stay as they are. If you
turn `failed_title` off, a failed agent reads ✅ **opus@high Complete**.

When there is no effort to show, the title is just the model:

- Gemini models carry the effort in their name, so they read `gemini-4-neon-xhigh`, not
  `gemini-4-neon-xhigh@xhigh` (see `decisions:size-alias-effort-ladder`).
- Notifications saved before this change have no effort recorded, so they read `opus`.
- If no model is known, even when a provider is present, finished and launched titles
  say `Agent`, and review titles say only `Plan Review` or `Epic Review`.

## What I found

- **Effort never reaches Telegram.** Each run records it in `agent_meta.json` as
  `reasoning_effort`, but notifications carry only `model` and `llm_provider`.
- **The model in the title is sometimes wrong.** Of about 280 recent completion notices
  that I matched to their run records, 23 named a different model, the latest on
  December 29. I checked one in detail: the notice said `CLAUDE(opus)`, but the run's
  own output shows it ran on GPT-6.3 Astra. The notice uses the runner's in-memory copy
  of the model, which can be out of date; the run record was right. Adding an effort to
  the wrong model would make this worse, so the plan fixes it.
- **Failed agents get a success title.** Failures with an error report lack model
  fields. Those without one share the success action, `JumpToAgent`. Telegram titles
  both kinds `Complete`.
- **Launch titles are a guess.** The plugin works out the default model itself and
  ignores effort. sase already has a resolver that returns both.

## Design

One rule: **the title shows what the run recorded.** sase puts the recorded model,
provider, and effort on the notification, always taken together from one record. The
plugin only formats them.

The two repos can ship in either order. An older plugin ignores the new field, and a
newer plugin with an older sase shows `opus`. The plugin imports nothing new that its
minimum sase version (0.17.0) lacks, so that minimum stays put. This is display text, so
nothing moves into the Rust core (`decisions:rust-core-required`), and it needs no
feature flag.

`PROVIDER(model)` stays as it is in the sase TUI, CLI, and error reports.

## Steps

### 1. sase: put the recorded model and effort on notifications

1. Add a small helper under `src/sase/axe/` that reads a turn's `agent_meta.json` once
   and returns its model, provider, and effort.
   - If the record names a model, use all three values from the record. Only fill a
     missing provider from the caller if the models agree. Pass the recorded model to
     `honoured_reasoning_effort(provider, effort, model=model)` so a stale provider
     cannot suppress the new model's effort.
   - If the record is missing or unreadable, or names no model, return the caller's
     model and provider with no effort. Never pair one record's effort with another
     source's model.
   - Reuse `read_transcript_agent_meta` and `metadata_str` from
     `run_agent_exec_finalize_chat.py`; move them if importing them causes a cycle.
2. In `send_completion_notification` (`src/sase/axe/run_agent_runner_finalize.py`), call
   it with `current_artifacts_dir`. Use the result for the first note line and for
   `action_data`, so the two always agree. Add `reasoning_effort` when it is set.
3. Add `model`, `llm_provider`, and `reasoning_effort` to the failure
   (`ViewErrorReport`) `action_data` too. Reuse the helper when `resurface_failure` in
   `src/sase/agent/auto_restart/_notifications.py` rebuilds a failed agent's notice from
   its artifacts. Keep its existing notes and deduplication key.
4. Pass an optional `agent_reasoning_effort` through `build_plan_approval_gate_spec`,
   `_build_plan_gate_spec` and `_plan_action_data` in `src/sase/plan_gate.py`. Store it
   as `reasoning_effort` in `presentation.action_data`. In `create_plan_gate_turn`
   (`src/sase/plan_gate_turn/create.py`), fill the model, provider, and effort from the
   same helper. For staged proposals read the creator's `artifacts_dir` and use its
   saved `agent_model` and `agent_llm_provider` as the fallback pair. For live proposals
   use `state.current_artifacts_dir` and the pair from `ctx`.
5. In `docs/reference/automation/notification-types.md`, extend the paragraph on
   completion and failure `action_data` to describe the three fields.

> [!decision] failed_title Add `"outcome": "failed"` to the outgoing `action_data` for
> unsuccessful `user-agent` completions in `send_completion_payload`
> (`src/sase/bead/epic_launch_handoff_payload.py`). Use the final `payload.success`. A
> deferred completion can change to failure before publication, and
> `notify_workflow_complete` does not persist its `success` argument.

### 2. sase-telegram: one label, three titles

Open the repo with `/sase_repo`.

1. Add a module `src/sase_telegram/model_label.py` with one pure function that takes a
   model, an effort, and a provider, and returns the label or `None` when there is no
   model.
   - Remove a leading `provider/` only when it matches the given provider, so
     `claude/opus` becomes `opus` but a nested name such as
     `anthropic/claude-sonnet-4-5` under OpenCode is left whole.
   - Append `@effort` unless the effort is empty or the model already ends with the
     exact `-<effort>` or `@<effort>` suffix. A bare suffix check confuses `xhigh` with
     `high`.
2. Use it in `_format_workflow_complete` and `_format_plan_approval` in `formatting.py`,
   in place of `format_provider_model_label`. Keep `escape_markdown_v2` around the
   result.
3. In `inbound_handlers/agent_launch.py`, replace `_launch_provider_model_label` with a
   version that picks the first of these that works:
   1. Resolve each slot with
      `resolve_launch_selection(directives, directives.model_alias_overrides, consume=False)`.
      For a concrete directive (`%model:opus`), use that answer without waiting for
      model metadata. Read `explicit_concrete_model_directive` with `getattr` because
      sase 0.17.0 lacks it. On that version check for a model directive with no
      `model_alias` and no resolved `alias_trail`.
   2. Otherwise read the model, provider and effort together from that result's
      `agent_meta.json`. Keep polling while `model_alias_reservation.provisional` is
      true. The runner can change the selection after queueing
      (`decisions:usage-pacing`).
   3. On timeout, use the resolver's answer only for a stable selection. A
      `cursor_alias` can point at the **next** agent's model, and `pacing` (when
      present) is a preview. Use `Agent` for an unconfirmed pool or paced choice.
   4. If resolution failed, use an explicit concrete model and its explicit effort when
      available. Strip a recognized provider prefix and preserve nested names. Fall back
      to `Agent` for an unresolved alias or missing model.

   Start one 8-second deadline in `_launch_agents_with_notifications`. Share it across
   all results and both the existing name lookup and the model lookup. Always check each
   result once, even if an earlier one exhausted the budget. Preserve names from the
   launch results and skip polling when no artifacts directory can be located. A lookup
   failure must never suppress a message.

4. Update the message tables in `README.md` and `docs/outbound.md`.

> [!decision] failed_title In `_format_workflow_complete`, treat a notification as
> failed when its action is `ViewErrorReport` or its `outcome` is `failed`. Use ❌ in
> place of ✅ and `Failed` in place of `Complete`. Keep the ✏️ and 📚 icons.

> [!decision] hide_body_line In `_format_workflow_complete`, skip the first note when it
> is exactly the generated "`PROVIDER(model) @agent completed: …`" or "`… failed: …`"
> line for this notification's own provider, model, and agent. Keep every other note,
> and leave no blank gap when it was the only one. The sase TUI still shows the line.

> [!decision] match_lists Make `entry_model_label` in `agent_format.py` call the new
> function with the entry's `model`, `reasoning_effort` and `provider`, keeping `?` for
> an unknown model. `/list` and `/show` then read `opus@high`.

### 3. Tests

- **sase:**
  - A stale in-memory model loses to the run record, in both the note and `action_data`.
    Include a retry whose final record names the fallback model.
  - A missing or malformed record keeps the caller's model and adds no effort.
  - Check the fields on success, failure with and without a report, and a resurfaced
    failure. With `failed_title`, also test a deferred success that becomes a failure.
  - Assert the effort reaches the resulting tale and epic review notifications for live
    and staged proposals. Give the staged creator and current turn different models.
- **sase-telegram:**
  - The label function: with and without effort, Gemini names, matching and nested
    prefixes, an effort already in the name, and no model.
  - Each title above, including escaping for names like `gpt-6.3-astra@xhigh`, and an
    old notification with no effort.
  - Test immediate concrete launches, alias overrides, a provisional choice replaced at
    admission, and timeouts for both stable and rotating selections. Use a fake clock to
    check the shared deadline and a later slot whose record is already ready.
  - Update the launch tests in `tests/test_inbound.py` that mock the old registry calls.
    Make the new resolver fail and verify that the message still goes out, including for
    `%model:claude/opus@high`.
  - Update the old `CLAUDE\(opus\)` title assertions. Check that `hide_body_line`
    preserves error details and unrelated notes. If `match_lists` is on, update the
    spaced label assertions for the HTML list and detail views.

### 4. Verify

1. Read `lint_and_test.md` in sase, then run `sase tool run check` in each repo
   (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
2. Run the 200 most recent agent and plan notifications from
   `~/.sase/notifications/notifications.jsonl` through the plugin's
   `format_notification`, using the source checkout. Only read the file, and send
   nothing. No title may contain `PROVIDER(`.
3. Telegram should not turn `@high` into a mention link, because it links `@` only when
   no letter or digit comes before it. I have not seen this live, so it goes into
   Bryan's check below.

### 5. Close the bead

The running bot picks this up only after sase and the plugin are reinstalled, and only a
person can do that (`decisions:global-install-is-human-only`). Say so in the return.

1. Run `sase bead return sase-287 -o done` with a one-line summary (`-s`) and evidence
   (`-e`). Use an existing verification or agent reference if the host has yet to create
   the commits (`decisions:host-owned-completion`). In `-v`, ask Bryan to check after
   the next install that a finished title reads like `opus@high Complete` and `@high` is
   not a link.
2. Run `sase bead close sase-287 --note "<what you verified>"`.

## Not included

- The TUI, CLI, and error reports keep `CLAUDE(opus)`.
- No retry history in the title. If `run_agent_exec_finalize.py` recorded a fallback
  model, the completion title follows that final record.
- Messages already sent are not edited.
