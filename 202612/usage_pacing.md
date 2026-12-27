---
tier: epic
title: "Usage pacing: let weekly allowance pick the model behind a size alias"
goal: "With one config block, SASE picks the model behind each size alias from the
  providers' weekly usage at the moment an agent starts, protects the preferred provider
  for large work, always yields to a person's own choice, and explains every pick where
  people look.

  "
phases:
  - id: core
    title: Pacing rule in sase-core
    depends_on: []
    size: medium
    description:
      "core: add the pure pacing rule, its config validation, the Python bindings, and
      the model_pacing scan field to sase-core."
  - id: preview
    title: Settings and sase usage pace
    depends_on:
      - core
    size: medium
    description:
      "preview: move the core pin, parse the preference and reserve settings, and ship
      the read-only sase usage pace table."
  - id: routing
    title: Paced alias resolution
    depends_on:
      - preview
    size: medium
    description:
      "routing: add the enabled setting and apply the rule in alias resolution, so
      launches and displays share one answer."
  - id: start-pick
    title: Decide when the agent starts
    depends_on:
      - routing
    size: medium
    description:
      "start-pick: make the queue-time model provisional, decide again once a runner
      slot is claimed, and record why."
  - id: launch-control
    title: Launch Control section and hand over
    depends_on:
      - routing
    size: medium
    description:
      "launch-control: add the usage pacing section, paced alias rows, the explanation
      strip, the pacing card, and the confirmed hand over action."
  - id: surfaces
    title: Status row, completion, and Context card
    depends_on:
      - start-pick
    size: medium
    description:
      "surfaces: show the paced model beside the prompt and in model completion, and
      answer why this model on the agent's Context card."
  - id: alerts
    title: Reserve notification and doctor check
    depends_on:
      - routing
    size: small
    description:
      "alerts: notify once per weekly window when a top provider reaches its reserve,
      and report blocked or blind pacing in sase doctor."
  - id: docs
    title: Documentation
    depends_on:
      - start-pick
      - launch-control
      - surfaces
      - alerts
    size: small
    description:
      "docs: document the rule, settings, surfaces, and precedence, and correct the
      routing page's outdated account of launch reservations."
  - id: cutover
    title: Bryan's configuration
    depends_on:
      - start-pick
      - launch-control
      - surfaces
      - alerts
    size: small
    description:
      "cutover: add the pacing block to the chezmoi config, apply it, and verify the
      live picks without touching any override."
decisions:
  rollout:
    ask: How should pacing reach your own config when this lands?
    choices:
      enable: Turned on at landing; your overrides still win until you press Hand over
      preview_first:
        Settings added but left off; you compare picks, then turn it on yourself
    default: enable
    why: With your overrides still in place, turning it on changes almost nothing
    answer: enable
  overflow:
    ask: What should Grok and Muse do under pacing?
    choices:
      overflow_only:
        Serve overflow only, including Muse's contributor model, which trains on your
        data
      add_grok: Same, and Grok 4.7 joins your @large pool so it can take larger work
      no_contributor:
        Serve overflow only, with Muse's contributor model swapped for the regular one
    default: overflow_only
    why: Your pools already work this way, and the contributor model's share should fall
    answer: overflow_only
  borrowed_effort:
    ask: What effort should Opus run at when a smaller size borrows it?
    choices:
      match_large: Runs at high, exactly like @large
      match_xlarge: Runs at xhigh, like @xlarge, and uses allowance faster
    default: match_large
    why: The simulation that supports this design used the @large entries as written
    answer: match_large
  edited_pools:
    ask: Should pacing also manage a size whose pool you have edited?
    default: true
    why: It uses your entries; pointing a size at a single model still pins it
    answer: true
  decision_record:
    ask: Add a decision record explaining why small sizes may borrow the @large model?
    default: false
    memory:
      - decisions:usage-pacing
    answer: true
proposed_by: bbugyi200.athena.research.sase-262.plan
proposed_with: claude/opus
parent_bead: sase-262
decided_by: reviewer
decided_via: tui
create_time: 2026-12-27 17:27:25
status: wip
---

- **PROMPT:**
  [prompts/202612/usage_pacing.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/usage_pacing.md)

# Plan: Usage pacing for size aliases

## What we are building

**Usage pacing** picks the model behind `@xsmall` through `@xlarge` from each provider's
weekly allowance:

> Use the most preferred provider that has allowance to spare. The smaller the task, the
> more it must have to spare.

It is off by default. Your alias config and your overrides are never rewritten: SASE
works out the model when it needs one, so there is no stored route to go stale.

This plan adopts the recommended solution in
`research:202612/usage_paced_size_aliases/usage_paced_size_aliases__final.md`, including
its changes to the original requirements:

| Requested                        | Built                                                            |
| -------------------------------- | ---------------------------------------------------------------- |
| Rewrite the alias configuration  | Decide per agent; config and overrides stay as they are          |
| Decide from projected exhaustion | Decide from distance to an even pace; projection is context only |
| Require a provider preference    | Optional; defaults to the order in `@xlarge`                     |
| Smartest model for every task    | Every size except `@xsmall`, which stays on its fast models      |
| Use up every quota steadily      | Protect the preferred provider first; others may expire unused   |

## What the code changes about the report

I checked the report's main claims against the current code. They hold, with four
additions that this plan follows:

1. **The final pick belongs in the runner, right after the slot is claimed.** The report
   puts it in the prompt step. That is later than the retry setup, spawn telemetry, and
   home-mode running marker, which all read the runner's in-memory provider. Deciding in
   `_admit_and_launch()` fixes them all at once.
2. **The in-memory metadata must change too.** `launch_agent_run()` writes
   `bootstrap.agent_meta` back to disk several times. Updating only `agent_meta.json`
   would be silently undone.
3. **A temporary provider priority also counts as a person's choice.** The report does
   not mention this existing control. While one is set, pacing waits for every size and
   says so.
4. **A full window with no reset time is a fresh window, not a missing one.** Providers
   can report 100% left with no reset. It counts as exactly on pace, so an untouched
   preferred provider can still take work.

## The rule

Room is how far a provider sits from an even pace, in points of its weekly allowance.
With reserve `r` (default 5):

```text
room = % left − (r + (100 − r) × time until reset ÷ window length)
```

| Size      | Room needed to use a provider's `@large` entry                               |
| --------- | ---------------------------------------------------------------------------- |
| `@xlarge` | None; keeps its written order and skips providers known to be at the reserve |
| `@large`  | −10 or better                                                                |
| `@medium` | 0 or better                                                                  |
| `@small`  | +10 or better                                                                |
| `@xsmall` | Never                                                                        |

1. `@large`, `@medium`, and `@small` go to the first provider in preference order that
   has an `@large` entry, is above the reserve, and has enough room.
2. Otherwise, and always for `@xsmall`, use the size's own entries: the most preferred
   provider with room of 0 or better, then the one with the most room, then providers
   with unknown room, then providers at the reserve.
3. Equal preferences go to whichever has more room; an exact tie follows pool order.
4. Comparisons use exact values. Only displayed numbers are rounded.

> [!decision] borrowed_effort = match_large A borrowed entry keeps the effort written in
> `@large`.

> [!decision] borrowed_effort = match_xlarge A size below `@large` that borrows an entry
> takes the effort of the same provider and model in `@xlarge`, when there is one.
> `@large` itself is unchanged.

**Who wins.** Every row above the last beats pacing:

| Situation                                                          | Result                                                                |
| ------------------------------------------------------------------ | --------------------------------------------------------------------- |
| Explicit model, `%model(...)` alias keyword, or temporary override | That choice; pacing waits for that size                               |
| Size configured as one model                                       | A pin; pacing waits for that size                                     |
| Active provider priority                                           | Today's routing for every size                                        |
| Provider hard-disabled, missing, or at its limit                   | Skipped, as today                                                     |
| Provider soft-disabled by hand                                     | Never borrowed; spared in pools and still used by `@xlarge`, as today |
| Custom alias such as `@xxlarge`                                    | Untouched, unless it points at a size                                 |
| Everything else                                                    | Pacing                                                                |

An override on `@large` affects only `@large`. Smaller sizes still borrow from the
configured `@large` entries.

**When readings are poor.** A launch never fails because of pacing.

| Situation                                                                         | Result                                                 |
| --------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Reading older than an hour, reset passed with no new reading, or no weekly window | Unknown room: never borrowed, ranked behind known room |
| 5-hour window at 5% or less                                                       | Provider skipped until it recovers                     |
| Weekly limit on one model, such as Fable                                          | Applies to that model only                             |
| No usable readings, invalid settings, or any pacing error                         | Today's routing                                        |

> [!decision] edited_pools A size with a configured pool is paced using its own entries.

> [!decision] edited_pools = no A size with a configured pool keeps today's routing and
> shows `your pool · not paced`.

## Settings

```yaml
llm_provider:
  pacing:
    enabled: true # default: false
    prefer: [claude, codex, agy, [grok, muse]] # inner list = equal priority
    reserve_percent: 5 # default
```

- With no `prefer`, use the provider order in `@xlarge`. Providers not named rank last,
  as equals.
- An unknown or repeated provider, or a reserve outside 0–50, produces one clear error
  and leaves today's routing on.
- The size table stays out of config until someone needs to change it.
- This is a lasting user choice, so it is a config field and not a feature flag.

## Phases

### core: pacing rule in sase-core

Work in the `sase-core` linked repo, following `decisions:rust-core-required`.

- Add `crates/sase_core/src/provider_usage/pacing.rs`: a pure function with no clock,
  file, or config access. In: usage snapshot, time, preferences, reserve, and each
  size's entries with their availability. Out: per-provider facts (left, even-pace mark,
  room, state, and the smallest size it takes), and per-size pick, reason code, plain
  sentence, and runners-up.
- Write the sentences in core so every frontend says the same thing. Use "over pace" and
  "to spare". Never say "safe pace": `sase stats usage` already uses that for another
  line.
- Reuse the weekly and scope rules in `provider_usage/history/classify.rs`, widening
  their visibility rather than copying them. **Trap:** `usage_window_applies()` returns
  _unknown_ for Claude's all-models window because it lists no model IDs, and that
  window also reports no duration.
- An entry's room is the lowest room among the weekly windows that apply to its model.
- Add settings validation that returns normalized values plus diagnostics.
- Bind both beside the existing `provider_policy` bindings, in a sibling file like
  `usage_stats.rs`; `mod.rs` is near the size limit.
- Pass a `model_pacing` object through `AgentMetaWire`, exactly as `auto_restart` is.

**Tests:** the live table below as a fixture; each row of the poor-readings table; ties;
Fable-only limits; every provider at the reserve; 100% left with no reset.

| Reading (left, room)          | Expected pick                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------ |
| claude 83, −5                 | `@xlarge` → `claude/opus@xhigh`; `@large` → `claude/opus@high`                 |
| codex 94, +7                  | `@medium` → `codex/gpt-6.3-astra@xhigh`; `@xsmall` → `codex/gpt-6-luna@medium` |
| agy 96, +41                   | `@small` → `agy/gemini-4-neon-xhigh`                                           |
| grok 97, +39 and muse 85, +78 | No pick; neither is in `@large`                                                |

### preview: settings and `sase usage pace`

- Move `sase-core-revision.txt` past the core commit with `just ratchet-core-revision`.
- Add `prefer` and `reserve_percent` to the schema, `default_config.yml`, and a small
  parser modelled on `llm_provider/usage/config.py`. Leave `enabled` for the next phase,
  so the setting never exists without doing anything.
- Add a thin Python facade that gathers alias entries, availability, and the live usage
  snapshot. Do not touch the usage history query; a snapshot load takes about 0.5 ms.
- Add `sase usage pace` between `list` and `refresh`, with `-j`, `-P`, and `-p` matching
  its siblings. It shows the provider bars with their even-pace mark, then each size,
  its pick, and why. It works while pacing is off and is labelled as a preview.
- It shows what pacing would choose with overrides cleared, and marks each size that a
  person currently controls.

### routing: paced alias resolution

- Add `enabled` (default false).
- Apply the rule in `model_alias_resolution_resolve.py`, after launch and temporary
  overrides and before the pool or fallback selector. Carry the result on
  `ResolvedModelAlias`.
- Use the same result in `model_alias_resolution_selector.py`,
  `model_launch_settings.py`, and `AliasView`. Displayed and launched models must never
  disagree.
- Capture usage readings once per routing operation, alongside the provider routing
  context, so one operation cannot mix two readings. Cache them by config and file
  token. No file read or lock may reach the UI thread.
- A paced pick does not advance the pool's rotation cursor. Falling back to today's
  routing does.
- Pacing must not mark a provider unavailable or change `available` on any member.
  Escalation builds its candidates from those fields.
- Any exception logs once and returns today's routing.

**Tests:** with pacing off, selections and cursor movement are identical to today; every
row of the "who wins" table; a custom alias pointing at a size is paced; escalation
candidates are the same with pacing on and off.

### start-pick: decide when the agent starts

Today the model is reserved before dependency and slot waits, which have a median of 24
minutes. Change that for paced sizes only:

1. **Queue time.** `resolve_launch_model_selection()` resolves without consuming the
   pool and saves the reservation marked `provisional`, including for `@xlarge` and
   other picks with no cursor.
2. **Start.** In `_admit_and_launch()`, after the slot is claimed and the second
   cancellation check passes, resolve again from the recorded directives. Update
   `agent_meta.json`, `bootstrap.agent_meta`, and `state.agent_model` /
   `state.agent_llm_provider` together, before spawn telemetry and `launch_agent_run()`.
   Save `model_pacing` with the reason, room, runners-up, and time. If this step fails,
   keep the provisional model.
3. **First prompt step.** `launch_selection_from_reservation()` accepts a final paced
   pick even though it may sit outside the size's own pool. It requires the same alias,
   trail, and origin, a provider that still works, and that the size is _still paced_.
   The alias trail alone cannot show that a person has since added an override.
4. **Safety net.** A reservation that is still provisional at the prompt step is
   resolved again, never redeemed or inherited from `agent_meta.json`.

Keep `sase pipe` inheritance working: a piped successor keeps its parent's model and
must not copy the parent's reservation or pacing record. Preserve both across a runner
re-exec. Later turns in a session keep today's behaviour.

**Tests that matter most:** a queued agent whose best provider changes while it waits; a
borrowed pick that survives to the provider call, for both `%model:@medium` and a launch
with no `%model`; an override added while queued; a provider hard-disabled while queued;
the retry setup, running marker, metadata, and provider call all naming the same model;
a `sase pipe` successor; pacing off leaving the whole path unchanged.

### launch-control: section and hand over

Follow the mockup `usage_paced_size_aliases__final_launch_control.png`, beside the
report. Open `sase--research` with `/sase_repo` to view it; `sase artifact read` filters
images. Read `tui.md` and its performance note first.

- **Usage pacing section** above the size aliases: rank, provider, bar with even-pace
  mark, percent left, over or to spare, and what it takes in words. The heading reads
  `on · keeps 5% back`. When pacing is off, show one quiet line instead of the table.
- **Size rows** end in `paced · first choice`, `paced · stepped up`, or
  `paced · own model`. An overridden row adds `pacing waits`.
- **Explanation strip** for the selected row: the reason, next in line, and
  `decided when the agent starts`.
- **`P` opens a pacing card** showing the preference order and reserve, with an on/off
  switch that uses the same chezmoi-aware config writer as the effort card.
- **Hand over**, from that card and from the blocked message
  (`Pacing is on but can't act: …`). It lists exactly what it will clear, then clears it
  after one confirmation: temporary overrides that keep a size or launch setting from
  being paced, manual soft disables, and any provider priority. It never touches hard
  disables, usage-limit disables, or custom aliases such as `@xxlarge`.
- Update the footer and `?` help. Add visual snapshots for on, off, blocked, overridden,
  missing readings, and a narrow terminal.

### surfaces: status row, completion, and Context card

Follow the mockup `usage_paced_size_aliases__final_surfaces.png`, opened the same way.

- **Status row:** the label becomes `paced:` when the default launch is paced, through
  the existing off-thread `LaunchContextSource`. The tooltip gives the reason. Refresh
  when usage readings change, not only when config does.
- **`%model` and `=alias` completion:** each size shows its current model and
  `paced · <short reason>`. Completion currently skips live alias data when there are no
  disables and no priority, so pacing must trigger it too. The provenance field is free
  text, so the editor wire needs no change.
- **Context card:** `← @medium · likely, decided at start` while queued. Once started,
  `← @medium · paced` and a `Why` line from the saved `model_pacing` record, never
  recalculated.

Keep pacing out of agent rows, the `overrides:` pills, and the usage header text. Do not
show a toast when a route changes.

### alerts: reserve notification and doctor check

- After a usage refresh stores new readings, notify when a provider with an `@large` or
  `@xlarge` entry first reaches its reserve. Send at most one per provider and weekly
  window, keyed by its reset time, and only while pacing is on. Say where large work
  goes next.
- `sase doctor` reports invalid settings, pacing that overrides or a priority are
  blocking, usage collection turned off, and preferred providers with no usable reading.

### docs

Read `docs_writing.md` first. Update the provider routing, models, usage, `llm_provider`
config, and Launch Control pages, the CLI reference, and the choosing-models guide.
Explain that pacing cannot create capacity and that the same size may use different
models an hour apart.

Also correct `docs/reference/providers/routing.md`: it says launch preparation only
previews a pool's choice, but the code reserves it.

> [!decision] decision_record Add the `decisions:usage-pacing` record: why small sizes
> may borrow the `@large` model, what that costs, and what would reopen it. Link it to
> [[decisions:size-alias-effort-ladder]]. That record stays accurate because the shipped
> aliases do not change. Republish with `sase memory init`.

### cutover: Bryan's configuration

Work in the `chezmoi` linked repo, in `home/dot_config/sase/sase.yml`.

1. Confirm the installed `sase` supports `llm_provider.pacing`. If it does not, propose
   the update through `/sase_gate`; agents may not install globally.
2. Add the settings block shown above, commit, and run `chezmoi update -a --force`.
3. Check `sase usage pace`, `sase doctor`, and one real queued launch.
4. Leave the live overrides and Claude's soft disable alone. Bryan clears them with
   **Hand over** when ready. Say so in the closing note.

> [!decision] rollout = preview_first Set `enabled: false`, skip the queued launch, and
> tell Bryan to turn pacing on from the `P` card after comparing picks.

> [!decision] overflow = add_grok Add `grok/grok-4.7@xhigh` to a configured `@large`
> pool. This needs `edited_pools`; if that is off, keep the shipped pool and say so in
> the closing note.

> [!decision] overflow = no_contributor Configure the `@xsmall`, `@small`, and `@medium`
> pools with `muse/muse-spark-1.3` in place of the contributor model. This also needs
> `edited_pools`, with the same fallback.

## Verification

Each phase runs `sase tool run check` in every repo it changes. The two TUI phases also
run `just fix-tui-screenshots` and inspect the changed images. The land agent then
checks, with pacing on in a scratch config:

- `sase usage pace`, Launch Control, completion, and a launched agent name the same
  model;
- an override wins at once, and clearing it returns the size to pacing;
- with pacing off, a launch behaves exactly as before.

## Landing and delivery

This epic delivers `sase-262`. **Before closing the epic**, the land agent records:

```bash
sase bead return sase-262 -o done \
  -s "Usage pacing picks size-alias models from weekly allowance when each agent starts" \
  -v "Run sase usage pace, then open Launch Control (,m), press P, and choose Hand over; size rows should read paced" \
  -e <this plan's ref or URL> \
  -e research:202612/usage_paced_size_aliases/usage_paced_size_aliases__final.md
```

If `rollout` is `preview_first`, the `-v` text must tell Bryan to turn pacing on first.
Then close the epic, and close `sase-262` if it is still open.

## Judging it after two weeks

- No size overrides made just to manage quota.
- No alias launch ran a provider to its limit.
- At least 80% of alias work ran on a top model.
- At least 85% of large and extra-large work ran on Claude.

## Not in this plan

- Counting running agents' expected use. It helped slightly in simulation but needs cost
  estimates.
- A configurable size table.
- A separate shadow mode; `sase usage pace` covers it.
- Coordination between machines. They already read the same account percentage.
