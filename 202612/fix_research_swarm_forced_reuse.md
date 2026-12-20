---
tier: tale
title: Fix plain research swarm launches rejected for forced name reuse
goal:
  A `#research_swarm` launched without `bead_id` from the TUI or `sase run` starts every
  member agent with no "uses forced reuse; confirmation is required" error. Bead-bound
  swarms keep their forced-reuse identities.
size: small
proposed_by: bbugyi200.athena.1p3--1
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-20 09:41:43
status: wip
---

# Fix plain `#research_swarm` launches rejected for forced name reuse

## Problem

Every ordinary (non-bead) `#research_swarm` launch now fails before any agent starts.
This happens from the TUI and from `sase run`. The Admin Center "Launch & Fan-out
Failures" log shows:

```text
single launch failure: launch ~
  error: RuntimeError: Agent name 'research.7d.cdx' uses forced reuse; confirmation is required.
  stage: launch_proc
  prompt: +bob-cli #research_swarm(lead_model=..., gemini=true, image=true, ..., plan=true):: ...
```

## Root cause (confirmed)

The `#research_swarm` macro lives in the linked `sase-research-artifacts` repo at
`src/sase_research_artifacts/xprompts/research_swarm.md`. Commit `4108508`
(`feat(research-swarm): render bead-bound identities and delivery`, bead `dev-z.1.1.8`)
added the optional `bead_id` input. It also changed every member identity to the
forced-reuse form unconditionally, including when `bead_id` is omitted:

- line ~218: `%id(!{{ r.short }}, clan={{ clan }})` (each researcher)
- line ~245: `%id(!{{ clan }}.final)` (non-bead lead)
- line ~379: `%id(!image, clan={{ clan }})`
- line ~391: `%id(!linker, clan={{ clan }})`
- line ~717: `%id(!audio, clan={{ clan }})`
- line ~722: `%id(!plan, clan={{ clan }})`

The epic plan that commissioned that phase (`plan:202612/task_block_dispatch.md`,
section `swarm-template`) required this: "For an omitted ID preserve `research.{@1}` ...
behavior". It asked for `%id(!...)` only for a supplied ID. The plugin's own
`docs/macros.md` `bead_id` row says the same thing.

The TUI sets `allow_force_reuse=True` on every durable launch. In
`src/sase/main/query_handler/_launch.py`, that flag enables
`sase.agent.force_reuse_launch.plan_force_reuse_launch()` on the submitted query before
swarm expansion. It finds no forced `%id` in `#research_swarm(...)` and returns `None`.
Plain `sase run` skips this step. In both cases the forced names first appear after
macro expansion. Launch-name preflight
(`sase.agent.launch_validation._preflight_launch_name_requests`, which
`multi_prompt_launch_execution.py` / `launch_executor.py` call with the default
`allow_force_reuse=False`) then raises `AgentNameReuseConfirmationRequiredError`. This
is intended host behavior: a macro must not be able to wipe existing agents silently.

The planner reproduced this with the installed host. It expanded the real macro
(`image=true, plan=true, grok=true`), replaced `{@1}` with a concrete id, and called
`preflight_launch_name_requests(segments)`. That call raised the exact error above. The
same segments passed once `rewrite_force_reuse_name_directives` removed the `!`.

The unbound clan is a freshly allocated `research.{@1}`, so forced reuse is never needed
there. Bead-bound swarms still need `!`:

- The declared `task_dispatch` path (`sase.bead.work_sase_swarm`) supplies the task ID
  and preserves the macro's `%id` directives.
- `sase bead work` checks that `force_reuse_owner_names(segments)` matches the planned
  owners during cleanup preview and the selected launch names before cleanup. Even one
  missing `!` can abort dispatch. After cleanup it strips the markers before launch.

The legacy `mode=research` path (`sase.bead.work_research`) rewrites every `%id` itself
and accepts both the forced and unforced forms.

## Changes (all in the linked `sase-research-artifacts` repo)

Open the repo with
`sase repo open sase-research-artifacts -r "Fix plain research swarm identities"` and
work only in the printed path. Read its `AGENTS.md` first. No changes are needed in the
`sase` repo or in `sase-core`.

### 1. `src/sase_research_artifacts/xprompts/research_swarm.md`

Emit the forced-reuse marker only when `bead_id` is supplied.

- Next to the existing `{%- set clan = ... -%}` line, add one variable, for example
  `{%- set reuse = "!" if bead_id else "" -%}`.
- Researchers: `%id({{ reuse }}{{ r.short }}, clan={{ clan }})`.
- Image, linker, audio, plan members: `%id({{ reuse }}image, clan={{ clan }})`, and the
  same pattern for `linker`, `audio`, and `plan`.
- Non-bead lead (the `{%- else -%}` branch): restore the pre-`4108508` colon form
  `%id:{{ clan }}.final`. It renders `%id:research.{@1}.final`, which is exactly what
  ordinary launches and the legacy bead rewrite handled before the regression.
- Leave the bead-bound lead line `%id(!{{ clan }}.final, bead={{ bead_id }})` and the
  `%clan(...)` directives unchanged.
- Change nothing else: prose, waits, forks, queue, and delivery text stay
  byte-identical.

Check: rendered non-bead segments contain no `%id(!` or `%id:!`. Rendered `bead_id`
segments are byte-identical to what they are today.

### 2. `tests/test_macro_loading.py`

- Update every unbound-swarm assertion that currently expects a forced form, such as
  `"%id(!cdx, clan=research.{@1})"`, `"%id(!research.{@1}.final)"`,
  `"%id(!image, clan=research.{@1})"`, and the `!linker`, `!audio`, and `!plan` forms.
  Each should expect the unforced form: `"%id(cdx, clan=research.{@1})"`,
  `"%id:research.{@1}.final"`, and so on.
  - Search the whole file with `grep -nF '%id(!' tests/test_macro_loading.py`. Unbound
    matches span lines 509–2719. Update segment filters and counts too, including the
    planner filter at 1219, image and linker filters at 1817–1820, lead lookup at 2024
    and linker lookup at 2512. Preserve the trailing `!` inside qualified markers like
    `{@research.swarm.260820.161407.0.1!}`.
  - Keep forced expectations only for tests that supply a bead ID, starting with
    `test_research_swarm_dotted_bead_id_owns_members_and_lead`.
- In `test_research_swarm_omitted_bead_id_keeps_placeholder_clan`, change the payload
  check to `{payload.identity_force_reuse for payload in payloads} == {False}`.
- Some negative assertions are currently vacuous, because no segment can contain an
  unforced `%id(` form. Examples: `"%id(linker" not in segment`,
  `"%id(image" not in segment`, `"%id(grk," not in segment`. Make them check both forms,
  for example with `re.search(r"%id\(!?linker\b", segment)` or a small helper, so they
  stay meaningful whatever the marker.
- Add a regression test, for example
  `test_research_swarm_unbound_launch_passes_unconfirmed_name_preflight`:
  1. Expand the unbound swarm with every member enabled through `_swarm_segments`:
     `grok`, `muse`, and `gemini` true, plus image, linker, audio, and plan.
  2. Assert no segment contains `%id(!` or `%id:!`.
  3. Assert every `_plan_agent_payloads(...)` payload has
     `identity_force_reuse is False`.
  4. Replace `{@1}` in every segment with a concrete id such as `7d`, the way the
     launcher resolves keyed markers before name claims.
  5. Call `sase.agent.launch_validation.preflight_launch_name_requests(segments)` with
     default arguments. It must pass the same preflight used by both launch validation
     paths.
- Repeat the ten-member expansion with `{"bead_id": "dev-7.2"}` included in the named
  arguments. Assert that `force_reuse_owner_names(segments)` from
  `sase.agent.launch_validation` matches all ten owners from
  `[_unit_owner(p) for p in _plan_agent_payloads(segments)]`. Also assert that default
  preflight raises `AgentNameReuseConfirmationRequiredError`. The exception alone only
  proves that at least one member requested reuse. Both preflight checks work under the
  existing isolated `SASE_HOME` fixture.

### 3. `docs/macros.md`

- Around line 528, change the example `%id(!audio, clan=research.{@1})` to
  `%id(audio, clan=research.{@1})`.
- In the `bead_id` input row (around line 302), state plainly that unbound members use
  ordinary `%id` names with no forced reuse.
- Grep `docs/` and `README.md` for any other `%id(!` example that describes an unbound
  swarm, and fix it the same way.

### 4. Out of scope

- Do not change host force-reuse authorization in the `sase` repo, for example by
  expanding macros before `plan_force_reuse_launch`. Authorizing `!` markers that only
  appear after macro expansion would let any macro wipe existing agents silently.
- Do not edit `CHANGELOG.md` or version files. Releases own them.

## Verification

Follow `decisions:guarded-recipes` and `decisions:check-full-is-explicit`.

1. Focused tests first, from the opened plugin checkout:
   `sase tool run -- just test tests/test_macro_loading.py tests/test_bead_swarm_launch.py`.
   The plugin's only named tool is `check`. Its `Justfile` requires a local core
   checkout for test setup. If needed, open it from the host with
   `sase repo open sase-core -r "Provide the plugin test build dependency"`.
   `tests/test_bead_swarm_launch.py` must still pass unchanged. It proves the bead-bound
   `task_dispatch` contract against the host.
2. Then run `sase tool run check` in `sase-research-artifacts`.
3. Expansion sanity check: from the plugin checkout, expand
   `#research_swarm(image=true, plan=true, grok=true):: topic` and confirm the output
   has no `%id(!` or `%id:!`. Expanding with `bead_id=dev-7.2` must still produce
   `%id(!cdx, clan=research.dev-7_2)` and `%id(!research.dev-7_2.final, bead=dev-7.2)`.

Do not run the slow `just test-wheel` unless a packaging file changes. This fix touches
only the template, tests, and docs.
