---
tier: tale
title: Deliver hand-off prompts as literal text by default
goal:
  Deliver `sase pipe` text without interpreting prompt syntax by default, and refuse
  agent launch requests that pick a project through a mention in prose.
size: medium
decisions:
  live_option:
    ask:
      Should `sase pipe` also get a `--live` option that still expands macros and
      directives?
    default: false
    why: None of the 91 recorded hand-offs used live syntax on purpose.
    answer: false
  record:
    ask: Should a new decision record say that pipe text is literal by default?
    default: false
    memory:
      - decisions
    answer: false
proposed_by: bbugyi200.athena.sase-26z--review
proposed_with: codex/gpt-6.3-astra
bead: sase-26z
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 06:23:55
status: wip
---

- **BEAD:**
  [sase-26z](https://github.com/sase-org/sase--beads/blob/main/pages/sase-26z/README.md)

# Plan: Deliver hand-off prompts as literal text by default

## What went wrong

Both `sase-26y` and `bob-cli-19x` ran on the MacBook that evening. The failure was in
`bob-cli-19x`. Its Codex turn piped prose like
`inserts an explicit +roost for a roost alias` to agy. SASE turned two mentions into
workspace refs and stopped before agy started.

> Multiple VCS-tagged workflows in one prompt: `#gh:gh_bbugyi200__roost`,
> `#gh:gh_bbugyi200__roost`.

`sase pipe` checks only for side-by-side project tags at the start of each `---`
segment. The `/sase_handoff` skill warns about `%` and `#`, but never mentions `+`. The
error appears after the author's turn has ended, when nobody is left to fix it.

**One stray tag can be worse than two.** A lone `+roost` is valid and can trigger the
`#gh` workflow. If setup succeeds, its prepare step can stash uncommitted and untracked
files, hiding unfinished work from the successor. This risk comes from reading the code
and was not reproduced.

## The approach

**Deliver pipe text literally.** Validation alone accepts the single tag, even when the
author remembers to run it. A hand-off continues in the same workspace, and `--model`,
`--name` and `--fresh` already do the routing.

Monitors and ordinary gate follow-ups already wrap the body in a disabled macro region.
Gate specs can bypass that wrapper with `raw_prompt: true` on `next` or a branch. The
plan gate uses this for coder and feedback prompts. Leave that exception intact.

| Prompt an agent writes       | Today                                 | After this plan           |
| ---------------------------- | ------------------------------------- | ------------------------- |
| `sase pipe`                  | Live, almost unchecked                | Literal                   |
| `sase agent escalate` reason | Live, unchecked (sent through a pipe) | Literal                   |
| `sase monitor start --next`  | Literal                               | No change                 |
| Gate `next.prompt`           | Literal by default                    | No change                 |
| `sase questions`             | Literal                               | No change                 |
| `sase launch request`        | Live and checked, with one gap        | Live, with the gap closed |

Of the 91 pipe prompts recorded on athena and the MacBook, one contained live syntax,
and that is the one that failed. Wrapping that exact prompt in a disabled region leaves
no live refs and keeps every `+roost` as written.

No recorded hand-off relied on live expansion. Step 2 catches likely attempts to use it
at the start. Refuse before staging while the author can fix the prompt
(`decisions:handoffs-end-through-host-completion`). Reuse the existing parsers and
bindings (`decisions:rust-core-required`).

## Work

### 1. Make pipe text literal

In `build_pipe_successor_prompt` (`src/sase/axe/_run_agent_exec_pipe_shared.py`), pass
the piped text through `wrap_disabled_region`. The host's `%model:` and `#fork:` lines
stay outside the region and stay live.

Keep the closing marker visible to the parser. An unfinished Markdown fence hides it
during early processing, leaving earlier Jinja and `%auto` live. Use
`fenced_block_details` to close an unfinished fence inside the delivery copy only.
`wrap_disabled_region` already escapes pasted markers such as `%macros_enabled:true` by
inserting a space after `%`.

This one function builds both the in-process prompt and the recovery launch prompt, and
escalations go through it too. Keep the staged payload, the `sase pipe` summary, its
JSON and the chat transcript showing the text as authored, without region markers.

### 2. Refuse a prompt that opens with launch syntax

In `src/sase/main/pipe_handler.py`, refuse an opening project tag, known macro or known
directive (`+sase`, `#plan`, `%model:opus`). Name the token and suggest routing through
`--model`, `--name` and `--fresh`, writing instructions directly, or using backticks for
a literal mention. Keep the side-by-side check but replace its “Choose a single project”
advice, since even a single opening tag will be refused.

Otherwise deliver later syntax as text. Allow Markdown headings, `#412`, `+1`, `100%`
and backticks. A refusal must release the staging reservation.

### 3. Close the gap in launch requests

Launch requests need live syntax like `+sase` and `%i(...)`. SASE already refuses a
second target after `+sase`, but accepts `Review how +bob-cli does it` and runs it in
bob-cli.

In `create_launch_approval_request` (`src/sase/agent/launch_request.py`), check the
preview plan only when `running_agent_context_requires_launch_approval()` is true.
Humans also use `sase launch request` and share `build_preview_plan`.

Refuse a workspace ref after prose. Suggest moving the target to the start or putting a
mention in backticks. Allow whitespace, directives and macro references before it.

- Check each `---` segment and alternation branch. Keep the source units for leading
  groups like `%{a | b} +sase x`. Looking only at the final slots would mistake `a` and
  `b` for prose before the target.
- Swarm slots can still contain `+project` even when `slot.workspace_ref` is a `#gh:`
  ref. Resolve tags on a copy as `_Locator` does, then use `find_vcs_workflow_tag_span`
  to skip fenced code, inline code and disabled regions.

### 4. Update the skills, help and docs

- `src/sase/macros/skills/sase_handoff.md`: replace the "re-parsed by the successor"
  hazard with the new rule, in the style of the matching bullet in `sase_monitor.md`.
  Remove the `#fork(<this agent>, target=turn)` advice, which cannot work in literal
  text. Say that `@path` is not inlined either, so name the file to read.
- In `src/sase/macros/skills/sase_run.md`, explain the new target rule and how to quote
  `+<project>`, `#` and `%` with backticks. Remove blanket advice to preflight with
  `sase macro expand`. It can execute workflow setup steps, including `#gh`.
- `src/sase/main/parser_pipe.py`: the `PROMPT` help says references "stay live". Correct
  it and regenerate the CLI reference with `just fix`.
- `docs/reference/agents/agent-sessions.md` and
  `docs/reference/macros/directive-launch.md`: state the literal rule, and correct the
  sentences that say an explicit `%auto` in follow-up text can narrow autonomy, since
  pipe text no longer can. Correct the claim in
  `docs/reference/macros/reference-syntax.md` that human and agent launches validate
  tags the same way.

Do not deploy the generated skills from this unlanded change. Say in the final reply
that `sase skill init --force` should run once it has landed.

### 5. Optional parts

> [!decision] live_option Add `-l`/`--live` to `sase pipe`, stored in the staged payload
> and off when missing. With it, skip wrapping and step 2. Use read-only expansion
> before staging. Refuse parse or expansion errors and live workspace refs, including
> those a macro introduces. Test that a requested macro expands and a workspace ref is
> refused without running setup. Escalations never set it. Document it only for
> user-requested live syntax. Pair an explicit `#fork(..., target=turn)` with `--fresh`
> to avoid a second fork.

> [!decision] record Use `/sase_memory_write` to record why pipe text is literal by
> default, how routing works and which exceptions remain. Then run `sase memory init`.

## Tests

- **The real failure.** Extend `tests/fakey/test_pipe_e2e.py` with one and two mentions
  of a project in the test catalog. Verify the model receives every mention as written
  and no workspace workflow runs. Both cases must fail without step 1.
- **Literal text.** Check both successor prompts. After a pasted `%macros_enabled:true`,
  `#fork:x`, `#gh:x`, `%model:x`, `$(cmd)` and `@file` stay inert. Put `{{ x }}` and
  `%auto:off` before an unfinished fence and verify neither takes effect. The host's
  model and fork still work.
- **Escalation.** A reason that contains a project tag starts its successor normally.
- **Refusals.** In `tests/main/test_pipe_handler.py`, update the side-by-side advice
  assertion. Each refusal leaves nothing staged and releases the reservation. Each
  look-alike from step 2 is staged.
- **Launch requests.** Use `tests/test_launch_request_staging.py` for agent refusals and
  human acceptance of the same prose-only `+project` or `#gh:` ref. The fixture in
  `tests/test_launch_request_slots.py` clears `SASE_AGENT`. Test a later `---` segment
  and a swarm with both leading and prose-only tags. Preserve targets after `%i(...)`,
  `#fork:b` and leading alternations, project branches, side-by-side tags and quoted
  mentions. Refuse prose even after `%i(x, session=y)`.
- Update existing tests that expect the successor prompt to end with the raw text.

Run `sase tool run check` before finishing.

## Finishing the bead

After the checks pass, and before closing, record the return and then close:

```bash
sase bead return sase-26z -o done -s '<one line>' -v '<how Bryan checks it>' -e <ref>
sase bead close sase-26z --note "<what you verified>"
```

Use this plan's SASE ref as the evidence if the commit does not exist yet. The return
should tell Bryan that the failed agent was `bob-cli-19x`.

## Not included

- Changing how prompts typed by people treat a project tag in prose.
- Repairing old hand-offs. `bob-cli-19x` has to be relaunched by hand if it is still
  wanted.
