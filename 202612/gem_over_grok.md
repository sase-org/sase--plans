---
tier: epic
title: Route size aliases through Gemini and trial Carbon on research leads
goal:
  Replace automatic Grok and Flash routes on the five existing sizes, keep Grok
  selectable, and opt rsa into a Fable and Carbon pool.
decisions:
  routes:
    ask: Which Gemini tiers and research lead defaults should ship?
    choices:
      balanced:
        Hydrogen on medium and small, equal Fable and Carbon in rsa only, public lead
        @xlarge
      more_neon:
        Extend Neon through small at higher quota cost and keep the equal pool private
        to rsa
      favor_fable:
        Keep Hydrogen and weight rsa leads two to one toward Fable, public lead @xlarge
      ordered:
        Keep Hydrogen and use Carbon only when Fable is unavailable in rsa, public lead
        @xlarge
      public_trial:
        Keep Hydrogen and make the equal @xxl pool the public lead too, requiring
        premium access
    default: balanced
    why:
      Hydrogen protects routine quota and the opt-in trial limits exposure to premium
      models.
    answer: balanced
  rollout:
    ask: How should the effort guard and the separate size rename follow this release?
    choices:
      observe:
        Track the guard separately and do a clean rename in a second epic after one
        weekly review
      chain:
        Queue the clean rename as soon as routing passes on athena and track the guard
        separately
      guard_first:
        Prioritize the guard before enabling rsa, then review a week before the clean
        rename
      gradual:
        Track the guard separately and plan a sunset opt-out for the rename after the
        weekly review
    default: observe
    why:
      A weekly sample tests quota and lead quality before a breaking rollout across four
      repositories.
    answer: observe
  size_guidance:
    ask:
      At the rename, update sase_sizes.md, its generator and the monitor skill example
      to the new aliases?
    memory:
      - sase_sizes.md
    default: false
    answer: true
  effort_record:
    ask: At the rename, write a Gemini successor to decisions:size-alias-effort-ladder?
    memory:
      - decisions:gemini-size-alias-ladder
    default: false
    answer: true
  strand_record:
    ask:
      At the rename, write a successor to decisions:below-floor-strands-escalate naming
      the new top alias?
    memory:
      - decisions:short-strand-floor-alias
    default: false
    answer: true
phases:
  - id: catalog
    title: Add Carbon and make Hydrogen the Antigravity tier default
    depends_on: []
    size: medium
    description:
      "catalog: synchronize models, access notices, escalation rank, usage coverage and
      the Carbon display name in sase."
  - id: pools
    title: Switch the five shipped pools and check Gemini effort
    depends_on:
      - catalog
    size: medium
    description:
      "pools: enforce slug-based descent in the manifest check, change the real defaults
      and exercise fallback and escalation."
  - id: swarm
    title: Add the optional research lead pool and remove automatic Grok
    depends_on:
      - pools
    size: small
    description:
      "swarm: add the researchers bucket alias, update image and optional researcher
      settings, and test expanded roles in sase-research-artifacts."
  - id: personal
    title: Enable the trial through the managed rsa snippet
    depends_on:
      - swarm
    size: small
    description:
      "personal: migrate the chezmoi source after checking callers and verify the merged
      configuration and swarm expansion without launching agents."
proposed_by: bbugyi200.athena.research.71.plan
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-17 09:33:39
status: wip
---

- **PROMPT:**
  [prompts/202612/gem_over_grok.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/gem_over_grok.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                   | Why                                                                                                              |
| ------------ | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/gem_over_grok_alias_migration/gem_over_grok_alias_migration__final.md][1] | The lead identified the provider constraints, effort ladder, research trial and release order for gem-over-grok. |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/gem_over_grok_alias_migration/gem_over_grok_alias_migration__final.md

<!-- sase:links:end -->

# Gemini routing on the existing size aliases

Ship the independently usable first wave of `^gem-over-grok`. Keep `@xsmall` through
`@xlarge`, all size values, launch settings, escalation floors, wire formats, historical
records and user overrides intact. Grok remains available by name and by explicit
research opt-in. Only the plugin owns `@xxl`. Use it for the consolidator in the
personal trial. The rename and subscription-aware setup follow separately.

The four phases are serial. The catalog and pools share the manifest and generated
tables. The plugin needs the host to recognize and rank Carbon before anyone opts in.
The home snippet needs the plugin alias. For linked work use `/sase_repo` with the named
repo, follow the printed checkout's `AGENTS.md` and work only there. The plugin is
`sase-research-artifacts`, distinct from the research document store.

## 1. Add Carbon and make Hydrogen the Antigravity tier default

In `sase` at `src/sase/llm_provider/models.yml` update `providers.agy`.

- Register `gemini-4-carbon-high`, `gemini-4-carbon-medium` and `gemini-4-carbon-low` in
  descending order with `carbon4h`, `carbon4m` and `carbon4l`. Add `info` notices for
  paid Pro, Ultra or eligible enterprise access and tell users to check `agy models`.
  Carbon has no bare default entry or `-xhigh` variant. Keep Neon's access notice.
- Remove the paid-only notice from all four Hydrogen variants. Use
  `gemini-4-hydrogen-high` for the provider's large/default tier and
  `gemini-4-hydrogen-low` for small. Preserve explicit Flash and Argon IDs. Correct the
  stale all-plans comment and mark 3.8 Flash and Gemini 4 Argon Enterprise-only in the
  advisories and prose. Leave unrelated catalog expansion for later.
- In `src/sase/ace/tui/widgets/_agent_list_helpers.py` add `carbon` to
  `short_model_name()`. Cover all variants in
  `tests/ace/tui/widgets/test_agent_list_helpers.py` and verify the picker displays the
  catalog and advisories.
- Append only `agy/gemini-4-carbon-high` beside `claude/claude-fable-*` in
  `src/sase/default_config.yml` and `src/sase/config/escalation.py`. The report's Wave 1
  file list misses a third default in `src/sase/config/sase.schema.json`. Synchronize
  that too, including generated config reference output. Preserve replacement semantics
  for an explicit `top_models` list, including an empty list.

**Acceptance.** Exercise ordered catalog, short names, default and explicit invocation
argv, advisories and tier safety in `tests/llm_provider/test_agy_provider_core.py`,
`test_model_advisories.py` and relevant `tests/test_agy_integration_polish.py` cases.
Update the exact Gemini family list in `test_agy_usage_probe.py`. The Rust collector
already groups `gemini-*` into the same five-hour and weekly windows, separate from
third-party models. Keep unrelated historical Flash fixtures intact.

Update `tests/test_escalation_config.py` and exercise the actual
`sase.core.escalation_facade` with unpinned `@xxl` facts. Carbon High and Fable must
rank at the top and proceed without a downgrade at question, plan and strand boundaries.
Carbon Medium and Low alone must receive no such exemption. The core's
`capability_rung/rank.rs` matches the concrete base as well as the full value, so an
exact slug suffices even with recorded default effort. An unknown rank can escalate when
an eligible floor target exists. Preserve the existing fail-open and pin rules under
`decisions:escalation-floors` and `decisions:below-floor-strands-escalate`.

## 2. Switch the five shipped pools and check Gemini effort

Replace only `aliases.*.target` in the manifest with the following default values. Keep
descriptions, Muse Contributor membership and advisory, and the Grok catalog, tier
mappings and successor metadata. The commented selectors in `default_config.yml` are
grammar examples. Keep them illustrative and avoid a second table of defaults.

```yaml
xlarge: "(claude/opus@xhigh | agy/gemini-4-neon-xhigh) || codex/gpt-6.3-astra@xhigh"
large: "claude/opus@high | codex/gpt-6.3-astra@xhigh | agy/gemini-4-neon-high"
medium:
  "claude/sonnet@xhigh | codex/gpt-6-luna@xhigh | agy/gemini-4-hydrogen-xhigh |
  muse/muse-spark-1.3-contributor@xhigh"
small:
  "claude/sonnet@high | codex/gpt-6-luna@high | agy/gemini-4-hydrogen-high |
  muse/muse-spark-1.3-contributor@high"
xsmall:
  "claude/claude-haiku-5-5@xhigh | codex/gpt-6-luna@medium |
  agy/gemini-4-hydrogen-medium | muse/muse-spark-1.3-contributor@medium"
```

> [!decision] routes = more_neon Change only the three lower Gemini members to
> `gemini-4-neon-medium`, `gemini-4-neon-low` and `gemini-4-hydrogen-xhigh`
> respectively. Update the expected ladder and entitlement warnings. Provider tier
> defaults stay on Hydrogen.

Implement `decisions:size-alias-effort-ladder` in the existing CI-only
`src/sase/llm_provider/model_policy.py`. Check membership and explicit suffixes against
the original model first. Before the first `effort is None` early exit in the
primary-member loop, recognize the catalogued Gemini slug's final `-xhigh`, `-high`,
`-medium` or `-low` and derive a family key from the remaining slug plus provider. Use
that rung only for descent. Respect the actual variants when suggesting fixes, never
suggest appending `@effort` to `agy`. Keep the adapter’s supported-effort set empty,
other unqualified models unaffected and the existing `supersedes` logic intact. Each
family starts at xhigh and drops one step per primary appearance. All pool members
count, only the first ordered candidate counts, and the concrete Astra tail consumes no
rung. Keep validation out of runtime routing under `decisions:rust-core-required`.

**Acceptance.** Add synthetic failures for a wrong start, repeat, skip, exhausted family
and explicit `agy` suffix to `tests/llm_provider/test_model_policy.py`. Exercise valid
independent family starts, ordered and last-resort exclusions, and existing Grok
predecessor behavior. In `test_load_balanced_alias_defaults.py` use
`real_model_alias_defaults`. Replace both the ordered-only `@xlarge` test and the
only-`@xsmall` Antigravity test, and remove the ladder test's unconditional `agy` skip.
Assert exact members, no Grok or Flash, no suffix on an `agy` member, and multiple
providers per size. The synthetic `tests/_model_alias_defaults_fixture.py` already uses
a pool plus tail. Leave its unrelated test values alone.

- Isolate cursor state. With equal eligibility, verify repeated peeks stay put,
  successive real selections alternate Opus and Neon and reservation redemption consumes
  once. One eligible primary wins alone. Both unavailable select Astra without advancing
  the cursor. Test Codex-only and soft-disable/priority cases. The report’s 50/50
  prediction holds only for equally eligible members. `load_balancing.py` prefers usable
  non-soft members and applies priority. A soft-only pool still precedes the tail.
- Confirm `agent/hijack/config.py` exposes the available tail to the core's floor
  candidates, lower Codex work can escalate to Astra and an existing `@large` Astra
  xhigh run avoids a spurious provider switch. Preserve overrides and explicitly
  selected Grok. A Grok-only setup now needs a custom size route.
- Explain in `docs/reference/providers/agy.md` and `models.md` which tiers changed, how
  to override paid members and why an access error at invocation does not trigger the
  standby provider. CLI discovery cannot establish entitlement. Give a safe explicit
  Hydrogen example and document the effort limitation below.

## 3. Add the optional research lead pool and remove automatic Grok

In `sase-research-artifacts` edit `src/sase_research_artifacts/default_config.yml`. Use
`llm_provider.model_aliases.custom` with a description and `bucket: researchers` for
each. Retain `audio` and the bucket and tribe metadata.

```yaml
xxl:
  model:
    "(claude/claude-fable-5@xhigh | agy/gemini-4-carbon-high) ||
    codex/gpt-6.3-astra@xhigh"
  description: "Consolidate research with Claude Fable or Gemini Carbon."
  bucket: researchers
image:
  model: "codex/gpt-6.3-astra@xhigh | agy/gemini-4-neon-xhigh"
  description: "Research-swarm infographic and image-generation agent."
  bucket: researchers
```

The tail must be concrete. `model_alias_resolution_selector.py` rejects a nested pool
such as `|| @xlarge`. In `xprompts/research_swarm.md` under that package, keep `grok`
and `gemini` false and `lead_model`, `linker_model` and `plan_model` at `@xlarge`. Keep
the explicit Neon researcher default. Replace the Flash fallback advice with
`gemini_model=agy/gemini-4-hydrogen-xhigh`. Set the optional Grok researcher to
`grok/grok-4.7@xhigh`. Preserve overrides and hard-disable filters.

> [!decision] routes = favor_fable Weight the two primaries
> `2 claude/claude-fable-5@xhigh | 1 agy/gemini-4-carbon-high` inside the parentheses.
> Test two Fable selections per Carbon over a complete cycle.

> [!decision] routes = ordered Use
> `claude/claude-fable-5@xhigh || agy/gemini-4-carbon-high || codex/gpt-6.3-astra@xhigh`.
> Test first-available order and no cursor consumption. Expect fewer Carbon samples.

> [!decision] routes = public_trial Change the public `lead_model` alone to `@xxl`.
> Reflect the premium access and possible usage charges in macro help and tests. Keep
> linker and planner on `@xlarge`. This advances the opt-in trial before the usual
> quality checkpoint.

Update `README.md`, `docs/configuration.md` and `docs/macros.md`, including access
requirements, model names and override examples. Keep the plugin’s current SASE
dependency floor and CI smoke pin. In `tests/test_default_config.py` and
`tests/test_macro_loading.py` verify packaged config discovery, schema validity, exact
selectors, unique roles, explicit `grok=true` and hard-disabled Grok, and
`lead_model=@xxl` reaching only `.final` with image, linker and plan enabled. Validate
both aliases with the updated host in an isolated environment, including equal rotation,
single eligible provider and Astra-only fallback for `@xxl`.

## 4. Enable the trial through the managed rsa snippet

Edit `chezmoi`'s `home/dot_config/sase/sase.yml`. Preserve the literal block, the
double-colon payload and `$1` in `ace.snippets.rsa`.

```text
#research_swarm(lead_model=@xxl,gemini=true,image=true,image_model=codex/gpt-6.3-astra):: $1
```

The existing plugin already supplies `codex/gpt-6.3-astra@xhigh` for the researcher.
Drop its redundant override and `grok=true`, keeping the explicit image pin. Leave
`default_effort: xhigh`, `repr`, `work`, `s` and `xs` intact.

- Recheck `astra_or_grok` and `opus_or_grok` across managed configuration, scripts,
  macro sources and known external consumers. Only the two definitions matched in the
  checked chezmoi tree. Migrate any confirmed callers to their explicit primary first.
  Remove unused definitions and the redundant local researchers bucket override when
  empty so the plugin supplies its description. If a caller cannot be migrated safely,
  retain that explicit alias and record the dependency.
- Use `agy/gemini-4-hydrogen-high` for `m_agy` (and thus `m_flash`) and
  `agy/gemini-4-neon-xhigh` for `m_agy_pro`. Keep both branches of `m_agy_pro_flash`,
  using those Pro and Hydrogen targets respectively. Use the Neon target for `m_swarm`'s
  Gemini branch and retain its Opus and Codex branches.

**Acceptance.** Load the managed YAML with the preceding host and plugin revisions in an
isolated config. Exercise expansion with stub provider availability and a sample
multiline payload. With all enabled, expect Codex, Claude and Gemini researchers, no
Grok seat or waits on it, `.final` on `@xxl`, image pinned to Astra, linker on `@xlarge`
and no implicit planner. Repeat with Claude hard-disabled to show the Carbon lead path.
Check the refreshed macros and both custom aliases in the merged config. Do not spend
quota or publish a report to run these checks.

## Verification, rollout and rollback

In each host phase read the applicable `ace.md`, `tui.md` and relevant child notes,
`docs_writing.md` and `lint_and_test.md` through `/sase_memory_read`. Update affected
prose with the behavior it describes and run `just fix` to regenerate the model, tier,
alias and configuration tables. Run focused pytest cases listed above and
`just model-policy-check`. Check affected picker, model panel and agent list visuals
with targeted `just fix-tui-screenshots -- <selectors>` and inspect its report and any
diff. Verify the report’s prediction that no PNG files will change. Use
`sase tool run check` in each changed SASE or plugin checkout and on the integrated host
per `decisions:guarded-recipes` and `decisions:check-full-is-explicit`. Follow
`decisions:handoffs-end-through-host-completion` for monitored checks and landing.

Land and activate SASE first, then the plugin. Verify the installed plugin exports
`@xxl` and the running host recognizes Carbon High before landing the home change. A
needed global reinstall goes through the human gate under
`decisions:global-install-is-human-only`. After the chezmoi commit lands, use its
required `chezmoi update -a --force` in the post-commit step. Run
`sase doctor -C config.model_aliases -C llm.model_advisory -v` on athena. Require valid
aliases and no stale automatic Grok or Flash routes. Review expected Neon, Carbon and
Muse advisories individually. Doctor examines all members and can return WARN even for
informational findings. Verify entitlement separately with `agy models` and check actual
provider disables before interpreting the mix.

For rollback, first reset `rsa` to `lead_model=@xlarge` or the previously working
concrete Fable lead. If needed restore the prior plugin selectors, then the host
defaults. A paid-access issue can be contained with a local built-in override excluding
the restricted member. Prefer a known working Hydrogen tier to restoring inaccessible
Flash. No state conversion or alias history rewrite is required.

## Follow-ups outside this epic

**Explicit effort.** The lead’s blanket warning about `@effort` needs a distinction. In
`llm_provider/effort_resolution.py` and `sase-core`’s `effort.rs`, the binding treats
directive effort as explicit and alias, temporary and configured defaults as
best-effort. A direct `%e:high` or `%m:@xlarge@medium` can still fail on an Antigravity
pick because `_agy_invocation.py` supplies an empty supported map. Until guarded, omit
these overlays on mixed pools or name a compatible concrete model.

Track the guard separately, as the report allows. `launch_selection.py` can consume a
slot before resolving effort, including bootstrap reservations in
`axe/run_agent_directives_flow.py`. A provider-only check is too late. Have the pools
worker record a `PROPOSED FOLLOW-UP:` and the lander use `/sase_new_task` to file or
corroborate the dedicated guard task. Require a shared pre-consumption check across
direct launches, default settings, overrides and reservations. Reject incompatible
explicit overlays with a concrete remedy before any cursor movement or reservation
write. Test both syntaxes, untouched default effort, preview parity and a compatible
concrete override. Shared policy belongs in `sase-core` with binding tests and a
revision ratchet if needed, per `decisions:rust-core-required` and
`decisions:adapters-normalize-harnesses`. Wave 1 needs no new Rust API.

**Observation.** After rollout compare five-hour and weekly Gemini usage over a reset
cycle and collect roughly 10–15 normal `rsa` runs. Record the actual lead, provider
availability, citation accuracy, rework and elapsed time. Claude disable or priority can
skew the sample. If Carbon underperforms or depletes the shared budget, switch to the
weighted or ordered selector above. Under the default, revisit public promotion only
after roughly 10–15 Carbon-led consolidations with acceptable results. This review
happens after landing and requires no waiting agent or new telemetry.

**Second epic.** After the weekly review plan a separate clean `feat!:` migration to
`@xs/@s/@m/@l/@xl` before `^require-size-model-aliases`. Recheck release versions then.
Preserve long-form phase and storage values. Sequence the Rust alias contract and
published wheel, SASE revision pin and consumer release, plugin dependency and CI smoke
floor plus role defaults, then `repr` and `work` in chezmoi. Include on-read
`llm_lb.json` and `llm_override.json` migration, fresh short-key history with old
provenance readable, retired-name diagnostics including escalation floors and ladders,
collision checks, and Tab tests protecting `%m:@s` and `%m:@xs` while bare snippets keep
working. Avoid forwarding aliases. Defer `^drop-grok-upgrade-goog` and
subscription-specific setup to their own work.

> [!decision] rollout = chain Start the follow-up rename plan on green athena
> verification. Keep observation running independently and use the same clean release
> order.

> [!decision] rollout = guard_first Mark the separate guard task a prerequisite for
> activating the personal trial. Start the observation week when that trial is enabled.

> [!decision] rollout = gradual Scope the next plan for a temporary `sunset` flag with
> the old resolution path, migration tests for both states and an explicit removal
> condition per `sase_flags.md`.

### Instruction choices for the later rename

Carry the following choices into the rename proposal for confirmation there. They
concern names that remain correct for this wave. Each defaults off.

> [!decision] size_guidance Update `sase_sizes.md` through
> `src/sase/main/init_memory/templates/memory-sase-sizes.template.md` and the `@small`
> example in `src/sase/macros/skills/sase_monitor.md` when the new names ship.
> Regenerate skills only from landed source.

> [!decision] effort_record Write `decisions:gemini-size-alias-ladder` for the new names
> and Gemini examples. Retain the descent and redundancy rules of
> `decisions:size-alias-effort-ladder`.

> [!decision] strand_record Write `decisions:short-strand-floor-alias` for the new floor
> spelling. Preserve the recovery policy of `decisions:below-floor-strands-escalate`.

Use `/sase_memory_write` again in the rename plan. Its review must also cover any
supersession marks on existing records. SASE counts two current strands of one web as
overlapping selectors, so the toggles here name the proposed successors separately. For
accepted replacements, preserve the older bodies except for partial supersession
metadata and back-links. Regenerate the instruction projections with `sase memory init`
under `decisions:readable-agents-md`.
