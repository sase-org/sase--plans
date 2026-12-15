---
tier: epic
title: "Bob loop epic 2 · #agent dispatch: one tag becomes one named, gated worker"
goal:
  '#agent on an open Bob task in a dispatchable project becomes one anchored request,
  one draft bead, one claimed agent note and one "Launch <bead>?" gate; the chip tracks
  it truthfully; everything lands inert until rollout-2'
phases:
  - id: bob-anchor
    title:
      bob-cli · agents.writer pin, intent digest, twin-safe anchor verb, fault points
    depends_on: []
    size: medium
    description:
      "bob-anchor: add the fail-closed agents.writer pin through one shared check_writer
      helper, additive requests fields (occurrence, note_revision, intent_digest), the
      writer-pinned `bob agents anchor` verb, and debug-only fault points for agents
      writes."
  - id: bob-guard
    title:
      "bob-cli · refuse #agent family adds from every remaining direct writer (dev-a)"
    depends_on: []
    size: medium
    description:
      "bob-guard: route every remaining vault writer that can add an #agent family tag
      under an agent signature through the existing refusal, including task restore
      --reopen; record DEV-CLOSE for dev-a."
  - id: bridge-ledger
    title:
      sase-bob · dispatch config, athena ledger, bob task type, strict routing and
      exposure
    depends_on: []
    size: medium
    description:
      "bridge-ledger: add default-off dispatch config keys, the sqlite request ledger
      with durable New York-day budgets, the `bob` task type through sase_task_types,
      ambiguity-refusing routing, and fail-closed exposure checks."
  - id: bob-claim
    title:
      bob-cli · claim mode, request adoption, reserved states, true run facts (dev-c)
    depends_on:
      - bob-anchor
    size: medium
    description:
      "bob-claim: extend bind with --state claimed --origin dispatch --request --bead
      and adoption, let update write reserved states with reason, observed_at and
      host-attested facts, and make run facts true (dev-c)."
  - id: bob-refuse
    title: bob-cli · bob agents refuse and the marker-parameterized warning row
    depends_on:
      - bob-anchor
    size: medium
    description:
      "bob-refuse: parameterize the Gmail route warning helper by marker and add
      writer-pinned `bob agents refuse --task --reason --fix [--clear]` that writes one
      self-clearing ⚠️ AGENT row."
  - id: chip-states
    title: bob-plugins · reserved-state chip words, Checking, reasons; dev-d and dev-g
    depends_on:
      - bob-claim
    size: medium
    description:
      "chip-states: render Queued, Needs you, Held · reason, Failed · reason and
      Checking · seen Nm ago from agent-note data only dispatch writes, guard the
      sibling-layout tests (dev-d), and strip agent links from task-status-cycler text
      (dev-g)."
  - id: bridge-intake
    title:
      "sase-bob · default-off routine tick: observe, settle, qualify, anchor, reserve,
      refuse"
    depends_on:
      - bridge-ledger
      - bob-anchor
      - bob-refuse
    size: medium
    description:
      "bridge-intake: ship the default-off axe routine and single-instance tick runner,
      and implement observe, settle with first-enable baseline, qualify, anchor,
      reserve, caps, kill switch and self-clearing refusal rows."
  - id: bridge-draft
    title: sase-bob · draft the bob bead and claim the task
    depends_on:
      - bridge-intake
      - bob-claim
    size: medium
    description:
      "bridge-draft: create the `bob` task bead through the Python API with the bob:req
      external ref, permanent dedupe, snapshot and return instructions the worker reads,
      then claim the task through bob with --expect."
  - id: agent-card
    title: bob-plugins · the view-only Agent Card
    depends_on:
      - chip-states
    size: medium
    description:
      "agent-card: open a keyboard-first, view-only Agent Card from the chip that reads
      cached note facts only and separates host-attested facts from agent claims."
  - id: launch-gate
    title:
      sase-bob · one "Launch <bead>?" gate per request, drift re-check, Drop, revoke
    depends_on:
      - bridge-draft
    size: medium
    description:
      "launch-gate: stage one custom gate per claimed request (or one batch gate), whose
      Launch command re-checks drift and calls submit_task_launch_for_project, plus Drop
      and the 24 h or 2-failure revoke to ordinary triage."
  - id: harvest
    title:
      sase-bob · harvest, closed-task reconciliation, notifications, auto intake trip
    depends_on:
      - launch-gate
    size: medium
    description:
      "harvest: map named-agent records to note states every tick (manual binds
      included), reconcile closed tasks, post one notification per failure, trip intake
      off on incidents, and extend status and doctor."
  - id: crash-suite
    title:
      sase-bob · crash-boundary, privacy-sentinel and timing suite against a real bob
    depends_on:
      - harvest
    size: large
    description:
      "crash-suite: prove every crash boundary converges to one bead and one worker with
      zero cross-task claims, prove the privacy sentinels on every output surface, and
      prove tag-to-link timing, on fixture vaults with a real bob build."
proposed_by: bbugyi200.athena.sase-1yx.4
proposed_with: claude/opus
parent_bead: sase-1yx.4
create_time: 2026-12-15 16:19:56
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_loop_epic2_dispatch.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_loop_epic2_dispatch.md)
- **PARENT:**
  [202612/bob_loop_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

# Bob loop epic 2 · `#agent` dispatch

This epic is the child of phase `sase-1yx.4` of the umbrella epic `sase-1yx`
(`plan:202612/bob_loop_umbrella.md`). Closing this epic closes `sase-1yx.4`
automatically. The umbrella's `rollout-2` phase (`sase-1yx.5`) installs and enables what
this epic lands, using the `ROLLOUT MANIFEST` this epic's land agent writes.

## What Bryan gets (after rollout-2, not before)

1. He tags an open task in a dispatchable project with `#agent` (typed, or captured with
   `%o:agent`).
2. Within about two minutes (device sync excluded), the tag has become
   `[[agents/<YYYY>/<bead>|🤖 <bead>]]`, the lane is `[/]`, one Work Log pickup line has
   landed, and a "Launch <bead>?" gate is on his phone.
3. One tap starts the worker through `sase bead work`.
4. The chip tracks it: Needs you → Queued → Running (or Checking) → Review, Review ·
   thin, Declined, or Failed · reason.
5. Refusals render inline as one self-clearing `⚠️ AGENT: <reason> · <fix>` row.
6. Manual `#bob` binds stop going stale, because harvest refreshes them too.

Everything this epic lands is **inert**: the routine is disabled, intake is off,
`dispatch_ok` is empty, and the `agents.writer` pin is unset (which refuses every
dispatch write). Nothing goes live until rollout-2's gate.

## Where things stand (verified 2026-12-15, about 16:00 EST)

Checkouts read: bob-cli `a3bef545`, sase-bob `bf9585d`, bob-plugins `dc823b07`, sase
`ff2a87393d`. Re-verify every fact below against the code before building on it. Facts
in this area went stale within hours on the day this was written.

**bob-cli (`bob agents`).**

- Five verbs exist: `bind`, `list`, `requests`, `show`, `update`. They are wired in
  `src/runner.rs` and `src/native.rs`, and implemented under `src/native/agents/`
  (`bind.rs`, `bind_cli.rs`, `cli.rs`, `requests.rs`, `requests_cli.rs`, `note.rs`,
  `model.rs`, `store.rs`). Every payload carries `schema_version: 1`. The JSON and error
  tables live in `docs/agents.md`, a registered contract page that is exempt from word
  budgets.
- `bind` has no `--state` or `--origin`: origin is hard-coded `Bind`, and
  `AgentOrigin::Dispatch` is dead code. bind writes only `running`.
  - Replay reuses a note whose `agent` and `run` match (`find_slot`), and leaves files
    byte-identical. The same run bound to a different task refuses (`agent_run_bound`).
  - A stem held by a different run gets `-2`, `-3`, … suffixes.
  - It mints a block ID through `capture_block_ids::mint_block_id` when the task has
    none.
  - It takes the shared vault maintenance flock (`lock_vault()` in `agents/store.rs`).
  - It writes the agent note first, re-reads and compares the task note, then writes the
    task note atomically. A crash between the two writes leaves an orphan note that a
    replay heals.
- The state enum has 12 states. Only `running`, `review`, `review_thin`, `declined`,
  `failed` and `unknown` are writable. `claimed`, `queued`, `held` and `needs_you` are
  accepted by clap as hidden values, then refused with `reserved_state` (`note.rs`).
- Note frontmatter has no request ID, bead, generation, reason or observation time.
  `run` is the only generation key, and any `-r` that differs from the note's run is
  treated as "older", even when it is newer.
- `requests` records carry `locator`, `block_id`, `residence`, `line`, `digest`, `lane`,
  `status_symbol`, `blocked_reason`, `eligible`, `mode`, `parent_chain`, `snapshot`,
  `flags` and `agent_links`. There is no request ID, occurrence or note revision. The
  digest is the first 12 hex of SHA-256 over the task line plus its child subtree, so a
  managed child row changes it.
- There is no `agents.writer` key: `src/native/config/agents.rs` parses only `folder`.
  The pins that exist are `gmail.writer` (three private `check_writer` copies),
  `gcal.writer` and `tick.writer`.
- The Gmail route row is hard-coded to `ROUTE_WARNING_MARKER` in
  `src/native/gmail/sync/health.rs` (`route_warning_child`, `existing_warning`,
  `apply_warning_edit`). There is no `bob agents refuse`.
- Run facts are partly guessed (dev-c). `host` defaults to the binding host,
  `launched_at` and `state_since` are the bind time, `ended_at` is the first terminal
  update and is never corrected, and `model` and `project` cannot be updated.
- Writers that skip the agent-signature refusal (dev-a):
  - `bob gaps note` (`gap_notes/write.rs`)
  - `bob capture-pomodoro-name`
  - the `vault_rewrite` / `host_catalog` transaction path (task tidy, drawer rename,
    theme and relation rename, albums, prose convert, projects sync)
  - `bob periods update`, and gcal and gkeep pull
  - `task restore --reopen`, which turns a closed `#agent` task back into a live request
- `docs/reference/json-outputs.md` is at 5999 of its 6000-word cap. `just check` runs
  fmt, clippy and tests, but not `just docs-check`. The only fault-injection precedent
  is gkeep's debug-only `fault_injected("BOB_GKEEP_TEST_FAIL_AFTER_*")`.

**sase-bob (package `bob_sase`).**

- Entry points: `sase_commands`, `sase_macros`, `sase_config` and
  `sase_plugin_manifest`. `tests/test_entry_points.py` pins this exact set.
- Config keys: `bob_bin`, `public_ok`, `routes`. `config.KNOWN_KEYS` reports any other
  key as unknown.
- `scan` has no non-dry-run mode. Routing walks `parent_chain` outward and tries, per
  note: the `routes` override, then `sase_project:`, then the stem, then aliases. It
  takes the first match in `sase project list --json` order, with **no ambiguity
  detection**.
- Visibility comes from repo metadata, then a one-day cache, then
  `gh repo view --json visibility`. Unknown is treated as public, and `public_ok`
  overrides a public or unknown store.
- There is no ledger, sqlite, lock or routine. `journal.state_dir()` is the only
  state-dir helper.
- Agent records come only from `sase agent list -j -a`, which is capped at 50 rows, and
  from `done.json`.
- The only `sase` import in `src` is `sase.config.load_merged_config`. Everything else
  runs the `sase` CLI as a subprocess.
- Test support: `tests/fakes/fake_bob.py` puts a scriptable `bob`, `sase` or `gh` on
  `PATH`, and `tools/record_bob_fixtures.py` records fixtures from a real bob. Coverage
  must stay at or above 90 %. `just check` runs lint plus `pytest --cov`. The repo's
  `sase/sase.yml` defines the `check` tool.

**bob-plugins (`bob-ledger-tools`).**

- Chip fragments: `142m-agent-chips.js` (the pure core), `271j` (Live Preview and
  lookup), `271k` (reading view) and `356a` (exports).
- Reserved states render as `◌ claimed`, `◌ queued`, `◌ held` and `? asks you`. No
  reason is read, and there is no Checking state.
- Test AC25 (`scripts/test-ledger-tools-agent-chips.cjs`) bans subprocesses and vault
  writes in the chip fragments.
- There is no Agent Card. `MailCloseCardModal` (in bob-navigation-hotkeys) is a
  close-confirmation `alertdialog`.
- The fragment cap is 1000 lines. `350-exports.js` is at 999, so add exports to `356a`.
- **dev-d:** seven test files read a sibling bob-cli layout with no existence guard, so
  they throw ENOENT outside it. They are listed in phase `chip-states`.
- **dev-g:** commit `f898107a` stripped agent links in ledger-tools, block-id-prompt and
  navigation-hotkeys. task-status-cycler's `pomodoroClockTaskLabel` and
  `successorDisplayText` still leak the alias tail.

**sase (read-only here; no sase or sase-core diffs in this epic).**

- **Launch:**
  `sase.bead.task_launch.submit_task_launch_for_project(project, bead_id, *, feedback=None, origin=None) -> Proc`
  works from `open`. It dedupes while a launch proc is active, and bead-work preview
  returns `already_running` for a live worker. The worker's agent name is the bead ID.
- **Bead create:** `BeadProject.create(...)` (`bead/_project_mutations_crud.py`) skips
  the CLI's `agent_creatable: false` refusal, so the bridge must validate fields itself
  with `sase.task_types.fields.task_type_field_problems`.
- **Mirror pattern:** the bug mirror (`external_mirror/_issue_apply.py`) uses
  `writable_bead_store_for_machine`, then `bead_store_write_lock`, then `list_issues()`
  over every status, then `create(...)`, then commit.
- **Commit:** no public generic machine-commit helper exists. `bead_store_mutation` in
  `bead/cli_common.py` is the public route to try first.
- **Task types:** an entry point `sase_task_types` returning `task_type_specs()`, with
  keys `agent_creatable`, `default_size`, `body_template`, `triage.min_plus_ones` and
  `fields`. `default_size` is never applied, so pass `size` yourself.
  - A worker sees its bead through `sase bead read`: the stored description, then the
    rendered `body_template`, then the notes.
- **Gates:** a non-agent process can create one with `sase gate create` (stdin JSON,
  schema v3) or `notification_gates.service.create_gate`.
  - Gates are idempotent by `request_id`, and kind `custom` is the one to use.
  - An option's command runs in whichever process answers the gate, so build it with
    `notification_gates.entrypoints.python_gate_command_script`.
  - Gate-turn `branches.failed` / `branches.timeout` need a calling agent, so routine
    gates cannot use them.
- **Agent records:**
  `sase.agent.names.find_named_agent(name, *, only_done=False, include_dead=False)` is
  an indexed lookup that is not capped at 50 rows, returning `artifacts_dir`, `is_done`
  and `outcome`.
- **Routines:** a `sase.jobs` console script (`load_job_invocation`,
  `JobResultBuilder`), declared under `axe.routines.<name>` in the plugin's
  `default_config.yml`. Jobs default to `enabled: true`, so set `enabled: false`.
  - Unknown top-level config keys such as `bob_sase:` pass `sase doctor` silently. There
    is no `sase config validate`.
- **TaskTriage:** it gates only `ready` and `snoozed` task beads. A `bob` bead kept
  `open` is invisible to it.

## Architecture

```mermaid
flowchart LR
  subgraph VAULT["bob-cli · every vault byte"]
    req["agents requests"]
    anc["agents anchor"]
    clm["agents bind --state claimed"]
    upd["agents update"]
    ref["agents refuse"]
  end
  subgraph BRIDGE["sase-bob · athena routine, every ~60 s"]
    obs["observe + settle"] --> q["qualify"] --> a["anchor"] --> r["reserve (ledger)"] --> d["draft bead"] --> c["claim"] --> g["launch gate"]
    h["harvest"]
  end
  subgraph SASE["sase · unchanged"]
    bead["BeadProject.create"]
    gate["custom gate"]
    launch["submit_task_launch_for_project"]
    named["find_named_agent"]
  end
  obs --> req
  q -. refusal .-> ref
  a --> anc
  d --> bead
  c --> clm
  g --> gate
  gate -- "Launch (re-checks drift)" --> launch
  h --> named
  h --> upd
```

_Each tick runs intake only while intake is on. Harvest runs every tick regardless._

**Ownership (unchanged from epic 1).** bob-cli writes every vault byte. sase-bob
orchestrates and calls only `bob` verbs and sase's public Python surface. SASE runs
agents. bob-plugins displays cached facts.

**One adapter for sase internals.** Every sase Python call (bead create and lookup,
gates, launch, named-agent lookup, notifications) lives in one sase-bob module
(`src/bob_sase/sase_api.py`). Each function there has a `contract`-marked test that runs
against the installed sase, so a sase change breaks exactly one file.

### Identity (invariant 2)

- **Anchor before anything durable.** `bob agents anchor` mints the block ID under the
  vault lock. It is guarded by the intent digest, the note revision and the occurrence
  index, so identical twin lines cannot be confused. After anchoring, the locator is
  `path#^id`.
- **One request ID per generation.** The ledger draws a random request ID (UUID4) at
  reserve.
  - `bob:req:<digest12>` is the first 12 hex of SHA-256 over that request ID. It is the
    bead's `external_ref`, a lookup key only.
  - Every reuse verifies the ledger's `request_id` → `digest12` mapping and the bead's
    `external_ref`. A collision holds the request.
- **No inferred generations.** A changed digest, a restored tag, a path change or a
  missing acknowledgement never creates a new generation.
  - A new generation is created only when the ledger's current generation for that
    anchored block is terminal (`review`, `review_thin`, `declined`, `failed`,
    `dropped`) **and** `#agent` reappears on a line that still carries that generation's
    agent link. That is Bryan's explicit re-tag.
  - Any other reappearance belongs to the current generation. Re-claim it idempotently,
    or hold it as `Held · changed` when the line no longer matches.
  - A sync can restore an older copy of the line, without its block ID or link. A tagged
    line with no block ID whose residence and `intent_digest` match a live request (one
    whose anchored line has vanished) **is** that request. Hold it as `Held · changed`,
    and never reserve a new generation for it.
- **One name.** The worker's agent name is the bead ID. The claimed note's stem, the
  chip label, the card header, the bead page and the commit footer all carry that one
  string.

### Request states (ledger) and note states (vault)

| Ledger state       | Note state written                                                    | Chip word (phase `chip-states`) |
| ------------------ | --------------------------------------------------------------------- | ------------------------------- |
| `observed`         | — (no note)                                                           | —                               |
| `settled`          | —                                                                     | —                               |
| `refused`          | — (one `⚠️ AGENT:` row instead)                                       | —                               |
| `anchored`         | —                                                                     | —                               |
| `reserved`         | —                                                                     | —                               |
| `drafted`          | —                                                                     | —                               |
| `claimed`          | `claimed`                                                             | Queued                          |
| `gated`            | `needs_you`, reason `launch`                                          | Needs you                       |
| `launching`        | `queued`                                                              | Queued                          |
| `launched`         | `running` + `observed_at`                                             | Running · 12m, or Checking      |
| `held`             | `held` + reason                                                       | Held · reason                   |
| `revoked`          | `held`, reason `handed to triage`                                     | Held · reason                   |
| terminal (harvest) | `review` / `review_thin` / `declined` / `failed` + reason / `dropped` | as today, + reason              |

Every ledger transition is a compare-and-set inside one sqlite transaction. A crash
between two stages leaves the earlier state, and the next tick resumes from it.

## Rules for every phase in this epic

These restate the umbrella's inherited rules. They are not optional.

1. **Open repos through `/sase_repo` only.** Use `sase repo open bob-cli`,
   `sase repo open sase-bob`, and `sase repo open gh:bobs-org/bob-plugins`. Read that
   repo's `AGENTS.md` before editing. Work only under the printed path.
   - sase and sase-core are read-only for this epic. If a phase truly needs a sase or
     sase-core change, do not make it: degrade to Checking (or Held) in the bridge, and
     record `PROPOSED FOLLOW-UP: epic 3 needs <change> · <why>` on your own phase bead.
   - Never launch or route a +dev agent. Never run `sase bob bind`.
2. **Public by default; no vault text anywhere.** Never put live vault text into a
   prompt, plan, bead, note, commit, gate, log or report. Tests and examples use fixture
   vaults (`BOB_DIR` pointed at a temp dir) with synthetic text. Never run a write verb
   against Bryan's live vault.
3. **Land inert** (`decisions:global-install-is-human-only`).
   - No installs, no `bob plugins sync`, no chezmoi commits, no config or allowlist
     changes, and no flag flips. This overrides bob-plugins' `AGENTS.md` instruction to
     run `bob plugins sync`: rollout-2 syncs.
   - bob-cli verbs, flags and JSON fields are strictly additive: its release train ships
     them without a gate. Mark any JSON contract break with `!`, and avoid one.
   - Never edit bob-cli's `Cargo.toml` version or `CHANGELOG.md`.
   - New bob-plugins behavior must render only from data that dispatch writes
     (`origin: dispatch`, `reason`, `observed_at`, the host-attested fields). That way a
     routine `bob plugins sync` by another agent changes nothing Bryan sees today.
4. **Checks.** Run each repo's own gate:
   - bob-cli: `sase tool run check` (`just check`), plus `just docs-check` when you edit
     bob-cli docs.
   - sase-bob: `sase tool run check`.
   - bob-plugins: `npm ci` if needed, then `npm test` and `npm run docs:check`.

   Never run a `check-full` recipe unless told to (`decisions:guarded-recipes`,
   `decisions:check-full-is-explicit`).

5. **Docs.**
   - Document new bob JSON in `docs/agents.md` with `schema_version`, not in
     `docs/reference/json-outputs.md`. That page has no word headroom.
   - Document new `sase bob` commands and config in sase-bob's `docs/`.
   - Before adding a `sase bob` subcommand or option, read the sase `cli_rules.md`
     memory with `sase memory read cli_rules.md -r "<why>"`.
6. **Dev beads.** Until tailnet-34.2 is closed, run no `sase bead` command that names a
   dev-store bead. Use this plan's descriptions of dev-a, dev-b, dev-c, dev-d and dev-g.
   - When your phase resolves one, add
     `sase bead note <your phase bead> 'DEV-CLOSE: dev-<N> · <evidence>'`.
   - dev-3 (bob-cli glossary fails `just docs-check`), dev-4 (bob-cli SVG swap test
     flake), dev-5 (bob-cli prose_rules proptest counterexample) and dev-b (bob-cli docs
     cap headroom) are fixed only if they block your phase's checks. If one reproduces
     identically on the clean base, record it as a `PROPOSED FOLLOW-UP:` and continue.
7. **No SASE memory edits** in any repo, including bob-cli's and sase-bob's
   `sase/memory/` trees. When your work makes a memory note false, or your repo's
   conventions call for a decision record, add
   `PROPOSED FOLLOW-UP: [memory] <note or record> · <correction>` on your own phase
   bead.
8. **Gates and waiting.** Never use `/sase_questions`. Never end a turn to wait: use
   `/sase_monitor`. Never kill an agent row. No phase here needs a gate.
9. **Vocabulary.**
   - Say `%o:agent`, never `%a`. Say "launch gate", never `%auto`.
   - Use the state words: Needs you, Failed · reason, Review, Review · thin, Held ·
     reason, Running, Checking · seen Nm ago, Queued, Declined · reason.
   - Copy rules: sentence case, at most 6 words in a chip, never "error". Show project
     display names, never `gh_*` keys (`decisions:project-labels-never-keys`). The bead
     ID is the only raw ID Bryan reads.
   - Refusal rows are always `⚠️ AGENT: <reason> · <exact fix>`.
   - Quote any YAML title that contains `#`.
10. **Discovered work.** Do not create beads. Record
    `PROPOSED FOLLOW-UP: <summary> — <detail>` notes on your own phase bead. This epic's
    land agent rolls them up to `sase-1yx.4`.

## Phase `bob-anchor` · bob-cli

**Goal:** the identity primitives the bridge needs: a fail-closed writer pin, an intent
digest that managed rows cannot move, and a twin-safe anchor.

1. **`agents.writer` pin.**
   - Add `agents.writer` to `config/agents.rs`, next to `folder`.
   - Add **one** shared `check_writer(pin_name, configured_host)` helper. Moving the
     three gmail copies onto it is optional; if you do, keep their behavior
     byte-identical.
   - The pin gates **only** dispatch-origin writes: `anchor`, `bind --origin dispatch`,
     `update --origin dispatch`, and `refuse` (phase `bob-refuse`).
   - **Fail closed:** when `agents.writer` is unset or names another host, these writes
     refuse with exit 2 and code `not_writer`. The message names the configured host and
     the config key.
   - Manual binds (`origin: bind`) never consult the pin, so `#bob` keeps working on
     apollo and the Mac.
2. **Additive `requests` fields.** Add these fields to each record:
   - `occurrence`: the 0-based index of this line among identical task lines in the same
     note.
   - `note_revision`: SHA-256 hex (first 16) of the residence note's bytes.
   - `intent_digest`: the same digest as `digest`, but excluding:
     - managed `⚠️ AGENT:` child rows (define the marker constant here, for phase
       `bob-refuse` to use)
     - the line's own trailing block-ID token
     - agent links

   An edit to a managed row, or the anchor's block ID, then never looks like new intent.
   Bump nothing: the fields are additive under `schema_version: 1`. Document them in
   `docs/agents.md`.

3. **`bob agents anchor --task <locator> --expect <intent_digest> --revision <note_revision> --occurrence <n> --origin dispatch [-f json]`.**
   - Under `lock_vault()`, re-read the note.
     - If the revision differs, re-resolve by locator plus occurrence, and require the
       intent digest to match. Otherwise exit 3 (`digest_mismatch`) and write nothing.
   - If the task has no block ID, mint one with the same machinery bind uses, write it
     atomically, and return
     `{locator: "path#^id", block_id, digest, intent_digest, changed}`.
   - If it already has one, return it with `changed: false`. Replay is byte-identical.
   - Closed tasks refuse with exit 2. Writer-pinned.
4. **Fault points.** Add debug-build-only fault points, following gkeep's
   `fault_injected` precedent: `BOB_AGENTS_TEST_FAIL_AFTER_ANCHOR_WRITE`,
   `…_AFTER_NOTE_WRITE` (between bind's two file writes) and `…_BEFORE_TASK_WRITE`.
   Release builds must compile them out.

**Tests:** in `tests/cli/agents.rs` and the unit test files, on fixture vaults:

- pin unset, pin set to another host, and pin matching, for each pinned verb; manual
  bind unaffected
- identical twin lines: anchoring occurrence 1 marks the second line, never the first,
  even after an unrelated edit changes the note revision
- a managed row edit leaves `intent_digest` unchanged and changes `digest`
- anchor replay is byte-identical
- a fault after the anchor write leaves a valid, re-runnable state

**Done when:** `sase tool run check` passes and `just docs-check` passes (or fails
identically on the clean base).

## Phase `bob-guard` · bob-cli (dev-a)

**Goal:** no bob writer can **add** an `#agent`, `#agent_plan` or `#agent_research` tag
while `agent.name_env` resolves.

- Route each writer listed under "Where things stand" through the existing refusal
  (`agent_tags.rs`: `refuse_added_for_agent` / `refuse_added_when`): gaps note,
  capture-pomodoro-name, the `vault_rewrite` / `host_catalog` transaction path, periods
  update, and gcal and gkeep pull.
  - Prefer one check at the shared transaction boundary over per-command copies.
  - Re-verify the list first: grep every writer that can introduce task-line text.
- `task restore --reopen` of a closed task that carries a family tag refuses under an
  agent signature, even though the tag count does not change.
- Removing a family tag stays allowed everywhere.
- Each guarded writer gets a test in both directions: an add refuses with the teaching
  message, and a remove or unrelated write passes.
- Record `DEV-CLOSE: dev-a · <commit> · <writers covered>`.

**Done when:** `sase tool run check` passes.

## Phase `bridge-ledger` · sase-bob

**Goal:** the bridge's durable, athena-local state and policy, with nothing wired to a
tick yet.

1. **Config.** All keys are inert by default. Add them to `default_config.yml` and to
   `config.KNOWN_KEYS`, and document them in `docs/`:

   ```yaml
   bob_sase:
     dispatch_ok: [] # destinations open for dispatch; empty = none
     private_sources: [] # note stems whose subtree may never route to a 🌐 project
     dispatch:
       enabled: false # intake kill switch; harvest ignores it
       daily_cap: 12 # new generations per New York day
       tick_launch_cap: 5 # launches executed per tick (burst breaker)
       unreviewed_hold: 8 # hold intake at this many review/review_thin notes
       batch_gate_over: 5 # more new claims than this in one tick → one batch gate
       settle_seconds: 60
       held_revoke_hours: 24
       max_failed_launches: 2
   ```

2. **Ledger.**
   - One sqlite database at `state_dir()/dispatch.sqlite`, in WAL mode, with a versioned
     schema and migrations.
   - An exclusive `flock` (`state_dir()/dispatch.lock`) for any writer. A second routine
     process exits cleanly with `busy`.
   - Tables, at minimum:
     - observations: locator, occurrence, `intent_digest`, first and last seen
     - baseline
     - requests: request ID, generation, anchored locator, block ID, `digest12`,
       destination project identity (key and display name) and visibility at reserve,
       fingerprint, ledger state, bead ID, gate request ID, launch attempts, failure
       count, `held_since`, reason, timestamps
     - budget: New York date (`America/New_York`) → reservations
     - notifications: a dedupe key per failure
     - trips: the auto kill-switch state and its reason
   - A typed state machine with compare-and-set transitions. Illegal transitions raise.
3. **The `bob` task type.**
   - Add a `sase_task_types` entry point with `task_type_specs()` returning
     `task_type: bob`, `agent_creatable: false`, `default_size: medium`,
     `triage.min_plus_ones: 0`, a label, a summary and a `when_to_use`.
   - Its fields hold only data the bridge sets: `request_digest` (`digest12`), `mode`
     (`direct`) and `generation`.
   - Never put the note path, block ID or any vault text other than the snapshot into
     fields.
   - Update `tests/test_entry_points.py`. Add a `contract` test that the installed
     sase's task-type validator accepts the spec.
4. **Routing.**
   - Keep the per-note order: override, then `sase_project:`, then the stem, then
     aliases.
   - Add ambiguity detection. When one name matches more than one enabled project,
     refuse with `ambiguous_route` and name the candidates by display name, never by
     key.
   - Return a persisted destination identity (project key plus display name), which
     later stages re-check before every write and launch.
5. **Exposure** (invariant 8). This is a new `qualify_exposure` function.
   `scan --dry-run` keeps its current output, apart from the new reasons.
   - The destination must be in `dispatch_ok`.
   - A 🌐 destination must also be in `public_ok`.
   - Unknown visibility, or a cache older than its TTL with a failed refresh, **holds**
     (`store_unknown`). It never treats the store as public.
   - A route found through an ancestor note never reaches a 🌐 destination when any
     nearer note in the chain is listed in `private_sources`.
6. **`sase bob scan --dry-run`** reports the new reasons (`not_dispatchable`,
   `ambiguous_route`, `private_source`). Its JSON stays `schema_version: 1`, with
   additive fields only.

**Tests:** ledger migrations; every compare-and-set transition, legal and illegal; a
concurrent second locker gets `busy`; New York-day rollover across DST; every routing
and exposure case, including ambiguity, `private_sources` and a stale visibility cache.

**Done when:** `sase tool run check` passes, with coverage at or above 90 %.

## Phase `bob-claim` · bob-cli (dev-c)

**Goal:** the bridge can claim a task as a dispatch request, and later write every state
truthfully.

1. **Claim mode for `bind`.** Add
   `--state claimed --origin dispatch --request <request-id> --bead <bead-id>`. It is
   writer-pinned, and these flags are only valid together.
   - It writes the note with `origin: dispatch`, `state: claimed`, `request`, `bead`,
     and `run` = the request ID.
   - It consumes the family tag, writes the link `[[agents/<YYYY>/<bead>|🤖 <bead>]]`,
     raises the lane, and stamps **one** Work Log pickup line. Omit the host, because
     the worker's host is not known yet.
   - **Exact retry:** the same task, agent, request and bead returns the prior result
     with `changed: false`, and stays byte-identical.
   - **Adoption:** a later `bind` for the same agent name, with `--request` equal to the
     note's `request` (or a manual bind of that agent to the same task), adopts the
     existing note. It writes no `-2` note and no second pickup.
   - A different request ID for the same task and agent refuses (`request_conflict`).
2. **Reserved states for `update`.**
   - With `--origin dispatch` (writer-pinned), `update` may write `claimed`, `queued`,
     `held`, `needs_you` and `dropped`.
   - Without it, the current `reserved_state` refusal stays.
   - Add these flags:
     - `--reason <text>` (≤ 60 chars, inert-escaped)
     - `--observed-at <rfc3339>`
     - `--request <id>`: an update whose request differs from the note's is an older
       generation, so its event appends but the state never regresses
     - host-attested facts: `--host-outcome completed|failed|unknown`,
       `--host-commits <n>` and `--host-artifacts <n>`
3. **True run facts (dev-c).**
   - `update` accepts `--host`, `--model`, `--project`, `--launched-at` and
     `--ended-at`.
   - `launched_at` and `ended_at` are corrected only toward host-attested values.
   - Order generations by the note's `request` when one is present, and fall back to
     today's `run` comparison only for `origin: bind` notes. A newer run is no longer
     treated as older.
   - `review` versus `review_thin` stays the caller's choice. Record evidence counts
     exactly as given.
   - Record `DEV-CLOSE: dev-c · <commit> · <facts now true>`. If part of dev-c needs the
     bridge to supply real values, say which part and close it from phase `harvest`.
4. **Frontmatter v1, additive.**
   - New keys: `request`, `bead`, `reason`, `observed_at`, `host_outcome`,
     `host_commits`, `host_artifacts`.
   - Update `FRONTMATTER_KEYS`, the schema snapshot and `docs/agents.md`. `list` and
     `show` JSON gain the same fields.

**Tests:** claim, then exact retry (byte-identical); claim, then adoption by request
(one note, one pickup); `request_conflict`; reserved states refused without
`--origin dispatch`; the pin on claim and on dispatch updates; an older request never
regresses state; a fault between the note and task writes, then a retry, converges to
one note and one link; plugins-off Markdown of a claimed line.

**Done when:** `sase tool run check` passes and `just docs-check` passes (or fails
identically on the clean base).

## Phase `bob-refuse` · bob-cli

**Goal:** inline refusals that explain themselves and clear themselves.

- Parameterize the Gmail route row helpers (`route_warning_child`, `existing_warning`,
  `apply_warning_edit`) by marker. Gmail keeps `⚠️ **GMAIL ROUTE:**`, and its rendering
  stays byte-identical (existing tests prove it).
- Add
  `bob agents refuse --task <locator> --reason <text> --fix <text> --origin dispatch [--clear] [-f json]`.
  - It is writer-pinned, and runs under `lock_vault()` with atomic writes.
  - It writes exactly one managed child row, `⚠️ AGENT: <reason> · <fix>`, using the
    marker constant from `bob-anchor`. It replaces an existing row in place, and
    `--clear` deletes it.
  - Replay is byte-identical, and it reports `changed`.
  - It never touches the task line, the tags or the lane. A closed task refuses.
  - Reason and fix text is inert-escaped.
- Confirm that `intent_digest` is unchanged across add, replace and clear.
- Document the verb in `docs/agents.md`.

**Tests:** add, replace, clear and replay; Gmail rows untouched; `intent_digest`
stability; the pin; inert escaping of `#tag`, `[[…]]`, `[k:: v]` and `<% %>`.

**Done when:** `sase tool run check` passes.

## Phase `chip-states` · bob-plugins (dev-d, dev-g)

**Goal:** the chip speaks the state alphabet for dispatch, and today's chips stay
exactly as they are.

1. **Labels.** In `142m-agent-chips.js`:
   - `claimed` and `queued` → `◌ Queued`.
   - `needs_you` → `? Needs you`.
   - `held` → `◌ Held · <reason>`, with `◌ Held` when there is no reason.
   - `failed` with a `reason` → `✕ Failed · <reason>`. Without one, today's label is
     unchanged.
   - `declined` with a `reason` → `⊘ Declined · <reason>`.
   - **Checking:** when the note has `observed_at` and the state is `running`, show
     `● Running · 12m` while `observed_at` is within 3 minutes, and otherwise
     `◌ Checking · seen 4m ago`. A note without `observed_at` (every epic 1 note)
     renders exactly as today.
   - Keep the shape glyph and the word in every label. Chip text is at most 6 words:
     truncate the reason with `…`, and put the full reason in the tooltip and
     `aria-label`.
   - Honor `forced-colors` and `prefers-reduced-motion`. Add the styles to `styles.css`.
2. **Facts.** `agentNoteFactsFromFrontmatter` reads `origin`, `request`, `bead`,
   `reason`, `observed_at`, `host_outcome`, `host_commits` and `host_artifacts`. A
   missing new field is never "damaged".
3. **dev-d.** Guard these files so they skip with one clear message when the sibling
   bob-cli layout is absent, honoring `BOB_CLI_DIR` everywhere:
   - `test-block-id-prompt-task-links-api.cjs`
   - `test-ledger-tools-snooze-plan-meter.cjs`
   - `test-ledger-tools-snooze-woken-pills.cjs` (its top-level read)
   - `test-gap-notes-model-twin-copies.cjs`
   - `test-snooze-model-twin-copies.cjs`
   - `test-ledger-tools-snooze-row-paint.cjs`
   - `test-task-status-cycler-successor-verdicts.cjs`

   Re-verify the list with a grep for paths that leave the repo. `npm test` must pass
   from this external checkout. Record `DEV-CLOSE: dev-d · <commit>`.

4. **dev-g.**
   - Add the `stripAgentLinks` twin to task-status-cycler, and use it in
     `pomodoroClockTaskLabel` (and so in the `pomodoro_clock_mixed` notice) and in
     `successorDisplayText`.
   - Check bob-project-tasks, bob-chips and bob-mail for any task-title derivation that
     can carry an agent link, and strip it there too.
   - Extend the twin-copy test so every copy stays identical. Record
     `DEV-CLOSE: dev-g · <commit>`.
5. **Docs.** Update `docs/agent-chips.md`: the new state labels, Checking, and reasons.
   The `(reserved)` markers stay only on `accepted`.

**Tests:** a label for every state, with and without a reason, and with and without
`observed_at`; the epic 1 fixtures render byte-identically; AC25's ban stays in force.

**Done when:** `npm test` and `npm run docs:check` pass. Do not run `bob plugins sync`.

## Phase `bridge-intake` · sase-bob

**Goal:** a default-off athena routine that turns a settled `#agent` into an anchored,
reserved request, or into one refusal row.

1. **The routine.**
   - Add a console script `bob-sase-dispatch-tick`, built on the `sase.jobs` SDK.
   - Declare it under `axe.routines` in the plugin's `default_config.yml`, with
     `interval: 60` and the job `enabled: false`.
   - Verify that axe's fail-closed routine validation accepts the declaration. Verify
     that `sase doctor` stays clean with the new `bob_sase:` keys. If editor schema
     validation complains about `bob_sase:`, record a `PROPOSED FOLLOW-UP:`.
   - Each tick takes the ledger lock, runs intake only when `dispatch.enabled` is true
     and no trip is set, then runs the stages later phases register: gates, then
     harvest.
   - It returns a `JobResultBuilder` summary of counts only.
2. **observe.** Run `bob agents requests -f json`, and record each `#agent`-mode
   request's locator, occurrence and `intent_digest`.
3. **settle.**
   - A request settles after two observations at least `settle_seconds` apart with an
     unchanged `intent_digest`. `%o:agent` captures settle the same way.
   - **First enable:** the first tick ever writes a baseline of every tagged task and
     fires none of them. A baselined tag fires only after it disappears for one
     observation and then returns.
4. **qualify.** Apply epic 1's refusals: blocked, a later-epic mode, Gmail, recurring,
   `^prj`, no route or an unknown project. Then apply `bridge-ledger`'s routing and
   exposure. Then the caps:
   - `daily_cap` reservations per New York day
   - hold intake at `unreviewed_hold` `review` or `review_thin` notes (from
     `bob agents list`)
5. **Refusal rows.**
   - A refused request gets one row through `bob agents refuse`, with a reason and an
     exact fix. For example:
     `not open for dispatch · add <project> to dispatch_ok, or remove the tag`,
     `daily cap of 12 reached · runs after midnight`, and
     `8 returns await review · review one to resume`.
   - The row is rewritten only when the reason changes, and cleared (`--clear`) once the
     cause is gone or the tag is removed.
   - A row edit never counts as new intent, because the settle check reads
     `intent_digest`.
6. **anchor.** Run `bob agents anchor --expect --revision --occurrence`. A mismatch
   (exit 3) drops the request back to observed, and it re-settles. `not_writer` sets the
   tick result to `refused` and posts nothing; harvest owns notifications.
7. **reserve.** In one ledger transaction: draw the request ID, compute `digest12`,
   record the generation, destination identity, visibility and fingerprint, and debit
   the New York-day budget. This is idempotent per anchored block and generation (the
   identity rules above).
8. **Kill switch.** With `dispatch.enabled: false`, or a trip set, no stage before claim
   runs. Harvest still runs.

**Tests:** with the fake bob and a fake clock:

- a settle that needs two ticks; the first-enable baseline; a baselined tag returning
- each refusal row added, rewritten and cleared, with no churn when nothing changed
- a digest race at anchor
- identical twins (by occurrence)
- caps across a New York midnight restart: no double debit, no resurrected reservation
- kill switch off: zero vault writes from intake
- a second tick process gets `busy`

**Done when:** `sase tool run check` passes. Re-record fixtures from a real bob built
from bob-cli master (`tools/record_bob_fixtures.py`). Probe new verbs with
`bob agents --help`, never by a guessed release version.

## Phase `bridge-draft` · sase-bob

**Goal:** each reserved request becomes exactly one `bob` bead and one claimed note.

1. **draft.** Go through `sase_api.py`. Use `writable_bead_store_for_machine` (or its
   documented successor) and `bead_store_write_lock`.
   - **Dedupe first:** list issues across **every** status, closed included. An exact
     `external_ref == "bob:req:<digest12>"` match adopts that bead after verifying the
     ledger's request ID. A mismatch holds as `Held · ID collision`.
   - Otherwise validate the fields with `task_type_field_problems`, then call
     `create(..., issue_type=task, task_type="bob", size=medium, external_ref="bob:req:<digest12>", task_type_fields=…, description=…, creation_reason="Bob #agent request")`.
     Commit through the public path that exists (`bead_store_mutation` first). If none
     works without a sase change, stop and follow rule 1.
   - The bead stays `open`. Never set it `ready`: that races TaskTriage.
   - **What the worker reads.** The stored description holds:
     - the snapshot as inert, quoted data: the title, and only the open requirement
       lines (at most 12, each at most 240 characters, with links and images stripped).
       Never child tasks, notes, image paths or mail.
     - the instructions "This task lives in Bryan's Bob vault. Never edit vault files.
       Read-only `bob query` is fine."
     - the `bob-return` block contract from epic 1's `returns.py`: `outcome`, `summary`
       ≤160, `verify` ≤240, and `evidence` or `no_evidence: <reason>`.

     Do not rely on `body_template` for anything the worker must see. Add a `contract`
     test that `sase bead read` output for a created fixture bead contains both the
     snapshot and the return contract.

   - The bead title is the snapshot title. Show project display names, never keys.
   - The ledger records the bead ID, and moves to `drafted`.

2. **claim.** Run
   `bob agents bind --task <path#^id> --agent <bead> --run <request-id> --state claimed --origin dispatch --request <request-id> --bead <bead> --project <display name> --mode direct --expect <digest>`.
   - Exit 3 means re-observe, and the bead stays drafted for the same generation.
   - `request_conflict` holds the request.
   - On success the ledger moves to `claimed`.
   - Before every write, re-check the persisted destination identity and its exposure.
     On drift, hold as `Held · changed`.
3. **Moves across projects.** If the route changes after draft, the ledger still holds
   the original bead. Never draft a second bead in the new project for the same
   generation.

**Tests:** a crash after draft, then a retry, gives one bead; a crash after claim, then
a retry, gives one note and one pickup; double reserve, then draft, gives one bead; a
closed bead with the same `external_ref` is adopted, not duplicated; an ID collision
holds; the description contains only the allowed snapshot parts (a fixture with sentinel
strings in notes, child tasks, image paths and mail links); the route changing after
draft.

**Done when:** `sase tool run check` passes, including the `contract` tests against the
installed sase.

## Phase `agent-card` · bob-plugins

**Goal:** a 20-second, view-only read of one agent run, opened from its chip.

- **Opening it.** A click or Enter on a chip (make the chip focusable), or the command
  "Open agent card" when the caret is on an agent-linked line, opens a new modal
  fragment built on the test-safe Modal base (`albumSchemaCardModalBase`). Opening never
  changes anything.
- **Anatomy, top to bottom:**
  1. The bead ID (or agent name) and the state pill, using the chip's words.
  2. A context strip: the task title (agent links stripped), the project display name
     with 🔒/🌐 when known, the size, the host, and the duration.
  3. The outcome (≤160 chars) and one `Check it` line from `verify` (≤240).
  4. **Host-attested** facts (`host_outcome`, `host_commits`, `host_artifacts`,
     `ended_at`), visually separate from **Agent says** (`summary`, `outcome`).
  5. Actions: epic 2 ships only "Open note" (opens the agent note in Obsidian) and
     `Esc`. No Accept, Request changes or Drop; those are epic 3's. Never render an
     agent-authored link as an action.
  6. History, collapsed: the managed region's timeline, read once per open with
     `vault.cachedRead`.
- **Rules.** Cached facts only: metadataCache plus one `cachedRead` per open. No
  polling, no subprocess, no animation. Honor forced colors and reduced motion. Stack
  the actions on narrow widths.
- Add the new fragment to the AC25 ban list. Add its test to `package.json`'s
  `test:unit` list.
- Document the card in `docs/agent-chips.md`.

**Tests:** the facts → card model for every state; truncation limits; the attested and
agent-claim sections never merge; no-subprocess and no-write bans; keyboard open and
close.

**Done when:** `npm test` and `npm run docs:check` pass. Do not run `bob plugins sync`.

## Phase `launch-gate` · sase-bob

**Goal:** the only launch authority in epic 2 is a human gate per request (invariant 3).

1. **Stage.** For each `claimed` request with no gate:
   - Create one `custom` gate with `request_id = bob-launch-<bead>`, which makes it
     idempotent.
   - Its `presentation.title` is `Launch <bead>?`. Its body shows the task title as
     stored in the bead and `→ <project display name> 🔒|🌐 · <size>`.
   - Its options are **Launch** and **Drop**. Omit `gate_timeout_seconds`.
   - The ledger moves to `gated`, and the note to `needs_you` with reason `launch`.
   - **Batch:** when one tick claims more than `batch_gate_over` requests, stage one
     batch gate ("Launch <n> agent requests?") listing each bead, instead of per-request
     gates.
2. **The Launch command** (`python_gate_command_script`). It runs in whichever process
   answers.
   - It exits 0 on every path and prints one JSON
     `{"status": "ok|refused|busy|partial|failed", "detail": …}`. A refusal states that
     nothing changed.
   - Under the ledger lock, compare-and-set `gated → launching`. A second answer gets
     `busy` or a no-op (double submit).
   - **Re-check at execution:**
     - the generation and request ID
     - the route and destination identity
     - visibility and `dispatch_ok`
     - the caps
     - that the task is still open, via targeted `bob agents requests --task`, which
       reports closed lanes
     - that the host is the writer: bob's pin, probed with a dry `anchor` replay
   - Any drift → `held` with reason `changed`, and nothing launches.
   - Otherwise call `submit_task_launch_for_project(project, bead, origin="api")`.
     Record the proc ID and the acknowledgement. The note moves to `queued`.
   - **Batch launches:** at most `tick_launch_cap` start immediately. The rest stay
     `launching` (approved) and the next ticks start them after the same re-check.
   - An exception after the compare-and-set leaves `launching` with no acknowledgement.
     Phase `harvest` resolves it: it never relaunches blindly.
3. **Drop.**
   - Close the bead (resolution `wontfix`, reason "dropped from the launch gate"), and
     set the note to `dropped`.
   - The task line is never touched again, and the tag stays consumed.
4. **Revoke.**
   - A request held 24 h, or with 2 failed launches, loses bridge authority: cancel its
     gate, set the ledger to `revoked` and the note to `held` with reason
     `handed to triage`, then move the bead to `ready` so TaskTriage raises its normal
     gate.
   - This is the only path that sets `ready`, and the bridge never acts on that bead
     again.

**Tests:**

- one gate per request, and gate re-creation idempotent
- a batch gate over the threshold
- each drift class refusing with nothing launched
- double submit
- a crash before and after `submit_task_launch_for_project` returns (`launching` with no
  acknowledgement is left for harvest)
- Drop
- revoke after 24 h and after 2 failures
- the tick launch cap

Use a fake `sase_api` for the unit tests, plus one `contract` test that the gate spec
validates against the installed sase.

**Done when:** `sase tool run check` passes.

## Phase `harvest` · sase-bob

**Goal:** truthful status every tick, with intake on or off (invariants 4, 6 and 7).

1. **Dispatch requests.** For each non-terminal request, every tick:
   - Look up `find_named_agent(bead, include_dead=True)`, the bead's status and
     `close_provenance`, `done.json`, and any pending gate owned by that agent.
   - **Map the state:**
     - live → `running`, with `--observed-at now`, the real `--host`, and
       `--launched-at` and `--model` from `agent_meta.json`
     - a worker gate pending → `needs_you`
     - done with a return → `review`, `review_thin` or `declined` (reuse `returns.py`),
       plus `--host-outcome`, `--host-commits`, `--host-artifacts` and `--ended-at`
     - failed → `failed` with a reason
     - lookup unavailable (`AgentNamedLookupUnavailable`) → write nothing, so the stale
       `observed_at` shows Checking
   - Hard gating of Review is epic 3's; this is best-effort.
   - **`launching` with no acknowledgement:** if the bead is `in_progress` with its
     agent observed, record the acknowledgement. If it is unprovable, hold it as
     `Held · launch unproven`. Never relaunch.
2. **Manual binds.** Fold `sase bob refresh` into harvest, so `origin: bind` notes on
   this host are refreshed every tick by name lookup, not by the 50-row list. Keep
   `sase bob refresh` as a manual command with the same behavior. Close the part of
   dev-c that needs real values: `DEV-CLOSE: dev-c · …` if not already recorded.
3. **Closed tasks.** Reconcile the claim inventory with targeted `requests --task`.
   - A task closed before launch cancels the draft: cancel the gate, close the bead as
     `obsolete`, and set the note to `dropped` with reason `task closed`.
   - A task closed mid-run is left to finish: never killed, never reopened.
4. **Notifications.**
   - One `sase notify create` per failure, deduped in the ledger and naming its
     recovery. Cover: a launch failed, launch unproven, revoked, a refusal that holds
     for more than a day, and `not_writer` while intake is enabled.
   - They are posted by the tick, a different process from the gate command that failed.
     Successes are quiet.
5. **Auto trip.**
   - Any of these sets the trip:
     - a duplicate launch: two live agents, or two beads, for one request
     - a false Review: Review written without a done record
     - an unintended settlement: a dispatch-origin bob write whose result reports a
       closed lane
     - a privacy incident: a drafted description or gate body containing anything beyond
       the allowed snapshot parts. Check this before every write, and refuse the write
       when it fails.

     Intake then turns off, and one 🚨 notification is raised.

   - Clear the trip with `sase bob dispatch resume --reason <text>`.

6. **Commands.**
   - `sase bob dispatch status [-f json]` reports counts by ledger state, the trip, the
     budget left today, and the routine's last tick.
   - Add `pause` and `resume`.
   - `sase bob status` and `doctor` gain checks for: the ledger, the routine declared,
     whether this host is the writer, and the trip. All output is aggregate counts only.

**Tests:** every outcome mapping; an unavailable lookup writes nothing; launch unproven
holds; a task closed before launch and one closed mid-run; one notification per failure
across repeated ticks; each trip cause; harvest runs with intake off; manual-bind
refresh by name.

**Done when:** `sase tool run check` passes.

## Phase `crash-suite` · sase-bob (plus bob-cli test hooks only)

**Goal:** the epic's exit test, proven end to end with the real `bob` binary.

Build bob from bob-cli master (a debug build, so the fault points exist). Point a
sase-bob end-to-end suite at it (`BOB_E2E_BIN`, marker `e2e`, skipped when unset), with
a fixture vault, a fake clock and a fake `sase_api` that records every call. Add a
`just e2e` recipe. CI may skip it.

**The crash-boundary cases.** Every case converges to one bead and one worker, with zero
cross-task claims:

1. a crash after the draft
2. a crash between bob's two file writes (`BOB_AGENTS_TEST_FAIL_AFTER_NOTE_WRITE`)
3. a crash after the claim
4. a crash around the launch acknowledgement
5. a double submit
6. a digest race
7. a restored tag (a sync restores `#agent` without the link)
8. identical twins
9. two writers (a second host is refused by the pin; a second process gets `busy`)
10. a budget-boundary restart at New York midnight
11. a public-store refusal
12. a task closed mid-flight

**Privacy sentinels.** Plant unique sentinel strings in the fixture's notes, child
tasks, image paths, mail links, sibling tasks and note names. Then assert that none
appears on any output surface:

- bead fields and description
- gate specs
- the prompt the worker reads (rendered `sase bead read` text through the fake)
- agent-note bodies
- the ledger, journal and logs
- notifications

Only the title and the allowed requirement lines may cross.

**Timing.** Under fixture timing (60 s ticks), the time from the first synced
observation to the link must be at most about 2 minutes. Assert it.

**Plain Markdown.** With plugins off, a claimed line still reads as plain Markdown with
a working link.

Fix any defect the suite finds in the phase's own repo. A defect in bob-cli gets a
minimal fix in bob-cli, under rule 3. Record anything larger as a `PROPOSED FOLLOW-UP:`.

**Done when:** the e2e suite passes locally against the built bob, and
`sase tool run check` passes in every repo touched.

## Land agent

This epic has 12 phases. It lands at `@xlarge`.

1. **Verify.**
   - Confirm every phase bead is closed.
   - Confirm each repo's landed SHA is on its origin: bob-cli master, sase-bob main and
     bob-plugins master.
   - Run each repo's check once on its current head, and run the crash suite once
     against a fresh debug build of bob.
2. **Roll up notes to `sase-1yx.4`.** Copy every `DEV-CLOSE:` and `PROPOSED FOLLOW-UP:`
   note from this epic's phases, verbatim, onto `sase-1yx.4`. The umbrella's land agent
   triages them. File no beads.
3. **Prepare chezmoi, without committing.**
   - Open chezmoi with `sase repo open chezmoi` (read-only).
   - Write the exact diff that enables this epic on athena only:
     - `bob_sase.dispatch.enabled: true`
     - `dispatch_ok`, using the proposed list below
     - the routine job `enabled: true` in a host-templated block for athena
     - bob's `agents.writer: athena` in whichever file holds bob's config
   - Put the diff in the manifest. Do not commit or push to chezmoi.
4. **Write the manifest.** Add one `ROLLOUT MANIFEST` note on `sase-1yx.4`, in exactly
   the umbrella's shape:

   ```text
   ROLLOUT MANIFEST · epic 2 · dispatch
   landed:    bob-cli@<sha>, sase-bob@<sha>, bob-plugins@<sha>
   install:   athena: bob train version containing bob-cli@<sha> (or the documented
              install-dev path), sase-bob reinstall, bob plugins sync;
              apollo: bob train version, sase-bob reinstall, bob plugins sync (no routine);
              Mac best-effort: bob train version, bob plugins sync
   enable:    <the chezmoi diff above, verbatim>; bob agents.writer = athena
   exposure:  coding projects already in public_ok, each with 🔒/🌐 by display name;
              dev only per dev_dispatch, once tailnet-34 is closed and dev resolves 🌐
   live test: sase bob doctor clean; sase bob dispatch status after 3 ticks shows the
              baseline taken and 0 launches; no launch without a gate; harvest settled
              every stale note (counts only)
   rollback:  sase bob dispatch pause (intake off; harvest keeps running), then revert
              the chezmoi enable; never delete the ledger or any note
   ```

   - Name the first bob train version that contains the bob-cli SHA, or say it has not
     shipped yet.
   - Note that bob-plugins changes go live at any `bob plugins sync`, and are inert by
     data until dispatch writes.

5. **Close this epic.** Closing it closes `sase-1yx.4` through the phase cascade. Never
   close `sase-1yx` or any other umbrella phase.

## Governing decisions

| Decision                                                                               | How it shapes this epic                                                                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `decisions:rust-core-required`                                                         | Shared admission logic is epic 3's work in sase-core. This epic stays a plugin-side bridge and makes no sase or sase-core diffs.                   |
| `decisions:plugin-commands`                                                            | `sase bob dispatch …` stays a plugin-mounted command.                                                                                              |
| `decisions:global-install-is-human-only`                                               | No phase installs, syncs plugins or enables anything. Rollout-2 does.                                                                              |
| `decisions:gates-never-block`                                                          | Launch gates are created by the routine, not by an agent. The routine never waits on them, and their commands carry the continuation.              |
| `decisions:host-owned-completion` and `decisions:handoffs-end-through-host-completion` | Review is best-effort from host records here. Enforcement waits for epic 3.                                                                        |
| `decisions:project-labels-never-keys`                                                  | Gates, rows, chips and the card show project display names.                                                                                        |
| `decisions:corpus-before-mechanism`                                                    | Dispatch has no live use yet, so this epic builds invariants and contracts first. It defers usage-tuned UX: card actions, the dash, status counts. |
| `decisions:guarded-recipes` and `decisions:check-full-is-explicit`                     | Checks run through `sase tool run check`, never `check-full`.                                                                                      |
| `decisions:helpers-return-roots-declare`                                               | Only each phase's root agent declares.                                                                                                             |
| `decisions:size-alias-effort-ladder`                                                   | Phases are sized honestly: medium for bounded work, large only for the cross-repo suite.                                                           |

## Left for later epics

Approved launch and core admission, the return role and `close.require_evidence`,
enforced Review, card actions (Accept, Request changes, Drop) and redo, the plan and
research modes, Delegate, the Agents dash, life areas, the gateway, status-bar counts,
and goals.

## Out of scope

- agents writing the vault
- automatic `[x]`
- a new checkbox lane
- live Obsidian polling
- a second inbox
- any sase or sase-core diff
- any SASE memory edit
- any install, sync or enablement
- deleting any archive, ledger or backup
