---
tier: epic
title:
  "Bob loop epic 5 · delight: answer gates from the Agent Card and status-bar counts"
goal:
  "Plan and land loop epic 5 (inert until rollout-5): authenticated SASE gateway gate
  answering from the Agent Card with gate ID, version, original options, all five safety
  invariants, local-only credentials, and mobile fallback; desktop status-bar delegation
  counts opening filtered Agents Dash queues with a hidden zero state; and explicit
  deferral of goal display until host goal binding at spawn exists."
phases:
  - id: core-gateway
    title:
      sase-core · pending gate identity on host_completion and safe versioned gateway
      gate answers
    depends_on: []
    description:
      "core-gateway: extend HostCompletionWire with pending_gate_id and
      pending_notification_id when verdict is needs_you; expose gate_id, gate_version,
      and UserQuestion items on MobileActionDetailWire; add expected_gate_id,
      expected_version, and idempotency_key to mobile gate and question action wires;
      implement durable locked double-tap idempotency in sase_gateway; regenerate
      mobile_api_v1.json and prove all gateway safety cases with unit and HTTP listener
      tests."
    size: medium
  - id: bob-cli-gate-key
    title: bob-cli · sparse gate_id key and --gate-id flag on Agent Notes
    depends_on: []
    description:
      "bob-cli-gate-key: add additive sparse dispatch key gate_id to Agent Note v1 and
      writer-pinned -g/--gate-id flag to bob agents update -O dispatch with strict inert
      ID validation, automatic clear when leaving needs_you, refusal on non-needs_you
      states, concise docs/agents.md update under the 6,000-word cap, and Rust tests."
    size: medium
  - id: sase-bridge-adapters
    title:
      sase · HostCompletion gate fields, version-checked mobile bridge, and core pin
      bump
    description:
      "sase-bridge-adapters: bump sase-core-revision.txt past core-gateway; surface
      pending_gate_id and pending_notification_id on
      sase.agent.host_completion.HostCompletion; update mobile notification bridge to
      schema_version 6, verify expected_gate_id and expected_version before executing
      gate or question actions (returning gone_stale on mismatch), refuse requires_tty
      options on mobile, and prove all preconditions with tests."
    size: medium
    depends_on:
      - core-gateway
  - id: bridge-gate-id
    title:
      sase-bob · default-off gate_id harvest publication and doctor capability check
    description:
      "bridge-gate-id: add default-off bob_sase.gateway.gate_id config switch (default
      false), extend SaseHostCompletion and BobClient.dispatch_update for gate_id,
      publish the single unambiguous pending notification ID on needs_you Agent Notes
      and clear it on all other states when enabled (failing closed when unsupported or
      ambiguous), add a gateway.gate_id doctor check, and prove inertness and harvest
      behavior in unit tests."
    size: medium
    depends_on:
      - bob-cli-gate-key
      - sase-bridge-adapters
  - id: plugins-status-bar
    title:
      bob-plugins · desktop status-bar delegation counts and filtered Agents Dash queues
    description:
      "plugins-status-bar: add filtered-queue support to Agents Dash (open filtered by
      section, clear filter with a/Esc, calm filtered zero state) and a desktop-only
      bob-ledger-tools status-bar item gated behind agents_dash.enabled and
      agents_dash.status_bar (both default false) that renders non-zero counts from
      cached Agent Note frontmatter, opens each count's filtered queue on click, hides
      completely at zero, and updates from metadataCache/vault events with zero polling
      or subprocesses."
    size: medium
    depends_on:
      - bob-cli-gate-key
  - id: plugins-card-gateway
    title:
      bob-plugins · Agent Card inline gateway gate answers, local pairing, and mobile
      fallback
    description:
      "plugins-card-gateway: parse sparse gate_id in Agent Card facts; add
      device-local-only gateway credential storage (app.loadLocalStorage /
      app.saveLocalStorage, never synced notes, data.json, or bob/config.yml) with
      Pair/Clear SASE gateway commands; add requestUrl gateway client and inline
      gate-answering section on the Agent Card gated behind default-off
      agent_card.gateway_answers with all five safety cases (stale, already-answered,
      disconnected, unauthorized, double-tap), original gate ID/version/options,
      fail-closed requires_tty/structured-inputs handling, and a calm mobile fallback."
    size: medium
    depends_on:
      - core-gateway
      - bob-cli-gate-key
      - plugins-status-bar
  - id: prove
    title:
      Cross-repo exit proofs · real sase_gateway, real bob, real harvest, and plugin
      safety suites
    description:
      "prove: run real end-to-end exit proofs across sase-core, sase, bob-cli, sase-bob,
      and bob-plugins on fixture vaults and isolated SASE homes covering full gate
      answer round-trip, all five safety cases (stale, already-answered, disconnected,
      unauthorized, double-tap), zero credentials in synced notes/data.json/ledger/audit
      logs, mobile fallback, status-bar filtered queues and hidden zero state, inert
      defaults, and per-repo guarded check suites."
    size: large
    depends_on:
      - sase-bridge-adapters
      - bridge-gate-id
      - plugins-card-gateway
proposed_by: bbugyi200.athena.sase-1yx.10
proposed_with: agy/gemini-4-neon-xhigh
parent_bead: sase-1yx.10
create_time: 2026-12-19 00:45:46
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_loop_epic5_delight.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_loop_epic5_delight.md)
- **PARENT:**
  [202612/bob_loop_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

# Bob loop epic 5 · delight

This is the child epic of umbrella phase `sase-1yx.10`
(`plan:202612/bob_loop_umbrella.md`, phase `delight`, reviewer decision `delight = yes`
final). Its land agent closes this child epic, which closes `sase-1yx.10` through
delegated close. Rollout-5 (`sase-1yx.11`) is the only place any of this installs, syncs
plugins, pairs devices, or flips config keys live.

## What Bryan gets (after rollout-5, not before)

1. **Answer gates from the Agent Card through the authenticated SASE gateway.** Opening
   a `Needs you` dispatch Agent Card fetches the live pending gate once from
   `sase_gateway` (`GET /api/v1/notifications/{gate_id}`) using a device-local bearer
   token paired via `sase mobile gateway pair`, verifies the original gate ID, canonical
   gate version, and options, and submits the chosen branch
   (`POST /api/v1/actions/gate/{id}` or `POST /api/v1/actions/question/{id}/answer`)
   with `expected_gate_id`, `expected_version`, and `idempotency_key`.
   - **All five safety cases are safe before inline answers are offered:** stale/edited
     gate (`410 gone_stale`), already answered (`409 conflict_already_handled` or
     `already_handled` detail), disconnected or timed out, unauthorized/unpaired
     (`401 unauthorized`), and double-tap (client in-flight lock + server-side durable
     idempotency store).
   - **Credentials stay out of synced notes:** bearer tokens and pairing codes live only
     in Obsidian device-local storage (`app.saveLocalStorage`), never in vault notes,
     Agent Notes, `.obsidian/plugins/*/data.json`, `~/.config/bob/config.yml`,
     `sase-bob`'s ledger, or gateway audit logs.
   - **Mobile has a calm fallback:** on mobile (and whenever unpaired, disconnected,
     missing `gate_id`, `requires_tty`, or needing structured option inputs), the Agent
     Card shows the waiting state, short gate prefix, and clear direction to answer in
     Telegram or SASE on desktop — zero dead buttons, zero subprocesses, zero errors.
2. **Status-bar delegation counts (`🤖 2 · ? 1 · ✓ 3`).** A quiet desktop status-bar
   item in `bob-ledger-tools` reads cached Agent Note frontmatter only (reusing the
   Agents Dash delegation-grouping model — zero polling, zero subprocesses), renders
   non-zero counts for Running (`🤖`), Needs you (`?`), Failed (`✕`, only when
   non-zero), and Review (`✓`), opens the Agents Dash filtered directly to that queue on
   click, and hides completely when all counts are zero.
3. **Goal binding is explicitly deferred.** Verified against live `sase` and
   `sase-core`: G1 (`sase goal` ledger, `sase-1bu`) has landed, but **host goal binding
   at spawn (`decisions:goals-host-binds`) does not exist yet** — no launch path binds a
   `goal_id` before spawn or writes `goal_id` to `agent_meta.json`. Per the umbrella
   rule ("show a goal only when host binding at spawn exists by then; never build a
   parallel binder, and never auto-settle a goal"), Epic 5 declines goal display cleanly
   and lists it under Deferred.

## Where things stand (verified 2026-12-19, ~00:35 EST)

Re-verify each contract and repo `origin` HEAD before editing (umbrella rule 5).

- **Epic 4 (`sase-1yx.8` / `sase-1yx.8.1`) closed inert on 2026-12-19**
  (`ROLLOUT MANIFEST` on `sase-1yx.8` note #4). `rollout-4` (`sase-1yx.9`) is in
  progress; Epic 3 (`sase-1yx.7`) is live on Athena (`bob_sase.dispatch.enabled`,
  `bob_sase.enforcement.enabled`, `feature_flags.approved_launch`, `agent_card.actions`
  are all `true`).
- **Live Athena usage is still thin** (verified read-only via aggregate
  `sase bob dispatch status` and `sase bob doctor`): 0 used / 12 left today, 17 total
  Agent Notes (0 active, 1 `failed`, 2 `review`, 1 `review_thin`, 13 `unknown`),
  `requests: 0 tagged / 0 eligible`, `ok: true` across 15/15 doctor checks. Umbrella
  rule 8 (`decisions:corpus-before-mechanism`) applies: deliver the core gateway safety
  contracts, clean inline answering for simple option/feedback gates, mobile fallback,
  and status-bar filtered queues; defer complex inline form editors and usage-tuned UX
  (listed under Deferred).
- **Live gateway on Athena:** `sase.service` runs `gateway` (`sase_gateway` `0.46.9` on
  `127.0.0.1:7629`, `pairing.issuance = owner_local_v1`) and Tailscale Serve already
  proxies `https://athena.tail297af1.ts.net` to `http://127.0.0.1:7629` (tailnet only).
- **Goal binding at spawn:** `src/sase/goals/` and `sase_core::goal` implement G1
  (ledger, hidden-clone write lane, `sase goal` CLI, `goal:` artifact kind). No launch
  path (`sase run`, `sase bead work`, `run_agent_runner*`, `task_launch`) binds a goal
  at spawn or writes `goal_id` into `agent_meta.json`. Only passive `agent/hijack/`
  recovery checks read an optional `goal_id` if present.
- **Verified repo heads at planning time:**
  - `sase`: `d16f517c08f5` (`sase-core-revision.txt`:
    `c362cb168f1a7680762993fbd480ad4c2c3f8ae1`)
  - `sase-core`: `6a8504b4b430` (`v0.46.10`)
  - `sase-bob`: `592807265cee` (Epic 4 landing commit on `origin/main`)
  - `bob-cli`: `9893b7d5bb57` (Epic 4 landing edits may land on `origin/master` ahead of
    this SHA; re-fetch on open)
  - `bob-plugins`: `b955db08128d` (Epic 4 landing edits may land on `origin/master`
    ahead of this SHA; re-fetch on open)
  - `chezmoi`: `4296e46761cb` (read-only)
- **Verified existing contracts:**
  - `sase-core/crates/sase_core/src/agent_scan/scanner.rs` already decodes `gate_id` and
    `gate_notification_id` from gate-turn `agent_meta.json` into `AgentSessionTurnWire`
    (`id` and `gate.notification_id`), and `src/sase/gate_turn/transaction.py` writes
    both keys on every gate turn.
  - `sase-core/crates/sase_core/src/notifications/mobile.rs` currently uses
    `MOBILE_NOTIFICATION_WIRE_SCHEMA_VERSION = 5`, returns `branches` from v2/v3
    `request.json`, and does **not** yet expose unified `gate_id` / `gate_version` or
    `UserQuestion` items, nor accept `expected_gate_id`, `expected_version`, or
    `idempotency_key` on gate/question actions.
  - `bob-cli/docs/agents.md` is near the 6,000-word reference cap; keep any
    documentation addition terse and run `just docs-check`.
  - `bob-plugins/plugins/bob-ledger-tools/src/` uses `fragments.json` with a 1,000-line
    per-fragment cap (`271l-plugin-agent-card.js` is already 783 lines, so new gateway
    and status-bar code must live in new fragments).

## Architecture and contracts

```mermaid
flowchart LR
  subgraph Host["Athena · SASE + sase-bob (writer)"]
    gt["Gate turn\n(agent_meta: gate_id,\ngate_notification_id)"] --> hc["sase-core\nhost_completion_verdict"]
    hc --> harv["sase-bob harvest\n(bob_sase.gateway.gate_id)"]
    harv -->|"bob agents update\n-O dispatch --gate-id"| note["Agent Note v1\n(sparse gate_id;\nzero credentials)"]
    gw["sase_gateway\n/api/v1/notifications/{id}\n/api/v1/actions/{gate,question}\n+ ActionIdempotencyStore"] --> br["sase mobile\nnotification-bridge\n(verify gate_id & version)"]
  end
  subgraph Obsidian["Obsidian · bob-ledger-tools"]
    cache["metadataCache\n(zero polling)"] --> dash["Agents Dash\n(filtered queues)"]
    cache --> bar["Status bar\n🤖 2 · ? 1 · ✓ 3\n(hidden at 0)"]
    bar -->|"click count"| dash
    cache --> card["Agent Card\n(Needs you + gate_id)"]
    ls["Device-local storage\n(app.loadLocalStorage:\nbearer token only)"] -.->|"Authorization:\nBearer <token>"| card
    card -->|"requestUrl GET + POST\n(expected_gate_id,\nexpected_version,\nidempotency_key)"| gw
  end
  note -.->|"vault sync"| cache
```

### Inherited umbrella rules (every phase must obey)

1. **Stay `+sase`.** Open other repos only with `/sase_repo` (`sase-core`, `sase-bob`,
   `bob-cli`, `gh:bobs-org/bob-plugins`, `chezmoi` read-only). Never launch `+dev`
   agents or edit `chezmoi`.
2. **Public by default.** Never put live vault text, live bearer tokens, or pairing
   codes in any prompt, plan, note, commit, test, or report. Use synthetic fixture
   vaults only.
3. **Gates only; never `/sase_questions`.** Never block or wait in a turn.
4. **Land inert (rule 7).** Every new feature ships off by default:
   - `sase-bob`: `bob_sase.gateway.gate_id: false`
   - `bob-plugins` (`~/.config/bob/config.yml`): `agent_card.gateway_answers: false`,
     `agents_dash.status_bar: false`
   - `bob-cli`: `-g/--gate-id` and sparse `gate_id` are strictly additive.
   - **Do NOT run `bob plugins sync`**, `just install`, `just install-dev`, service
     restarts, or live config edits in any build phase. Those belong exclusively to
     `rollout-5` (`sase-1yx.11`) (`decisions:global-install-is-human-only`).
5. **No SASE memory edits (rule 12).** Do not modify any file under `sase/memory/` in
   any repo. If a change makes a memory note stale, append
   `PROPOSED FOLLOW-UP: [memory] <note> · <correction>` to the phase bead.
6. **Guarded checks (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).**
   Run each touched repo's own check suite (`sase tool run check` where guarded;
   `npm ci`, `npm run build:check`, `npm test`, `npm run docs:check` in `bob-plugins`).
   Do not run `just check-full` unless explicitly repairing CI.
7. **Phase workers never create beads.** Record any discovered follow-up as
   `PROPOSED FOLLOW-UP: <summary — detail>` on your own phase bead.

### Cross-repo wire contracts

1. **Host completion pending-gate identity (`sase-core` -> `sase` -> `sase-bob`):**
   - `HostCompletionWire` gains two additive `Option<String>` fields: `pending_gate_id`
     and `pending_notification_id`.
   - Both are `None` whenever `verdict != NeedsYou`. When `verdict == NeedsYou` and the
     latest session record is a real gate turn (`shell.kind == "gate"`), populate
     `pending_gate_id` from `shell.id` (falling back to raw `agent_meta.json`
     `"gate_id"`) and `pending_notification_id` from `shell.gate.notification_id`
     (falling back to raw `"gate_notification_id"`).
2. **Canonical gate version (`sase-core` + `sase`):**
   - For any v2/v3 gate bundle (`request.json` with `schema_version` and
     `hashes.request`): `gate_version = "v{schema_version}:{hashes.request}"`,
     `gate_id = envelope.request_id`.
   - For `UserQuestion`: prefer the v3 gate bundle's `gate_id` and `gate_version` when
     `request_path` resolves to a valid bundle; otherwise derive
     `gate_version = "q1:{sha256_hex(question_request.json)}"` and
     `gate_id = notification.id`.
   - Any bundle edit or re-hash changes `hashes.request`, changing `gate_version`
     deterministically so stale clients fail closed with `410 gone_stale`.
3. **Mobile notification detail & action wire (`schema_version = 6`, accepting
   `1..=6`):**
   - `MobileActionDetailWire` variants (`PlanApproval`, `EpicApproval`, `Hitl`,
     `LaunchApproval`, `CustomGate`, `UserQuestion`) gain additive
     `#[serde(default, skip_serializing_if = "Option::is_none")]` fields:
     `gate_id: Option<String>` and `gate_version: Option<String>`.
   - `MobileActionDetailWire::UserQuestion` gains additive
     `#[serde(default, skip_serializing_if = "Vec::is_empty")] questions: Vec<MobileQuestionItemWire>`
     (each item: `index`, `header`, `question`, `multi_select`,
     `options: [{ id, label, description }]`, bounded to safe lengths, omitted when
     unreadable).
   - `GateActionRequestWire` / `GateActionBody` and `QuestionActionRequestWire` /
     `QuestionActionBody` gain additive optional fields (valid when
     `schema_version >= 6`):
     - `expected_gate_id: Option<String>` (max 128 chars)
     - `expected_version: Option<String>` (max 128 chars)
     - `idempotency_key: Option<String>` (max 128 chars, `[A-Za-z0-9._:-]+`)
4. **Agent Note sparse `gate_id` (`bob-cli` -> `sase-bob` -> `bob-plugins`):**
   - Sparse v1 key `gate_id` placed after `report_artifact` in `FRONTMATTER_KEYS` and
     `DISPATCH_KEYS`.
   - Holds only the opaque SASE notification ID (`[A-Za-z0-9._:-]+`, 1–128 chars); never
     a URL, path, option payload, or credential.
   - Automatically cleared when a note leaves `needs_you`; non-empty `--gate-id` is
     refused when effective state is not `needs_you`.
5. **Device-local credentials (`bob-plugins`):**
   - Stored exclusively under `app.loadLocalStorage` / `app.saveLocalStorage` key
     `bob-ledger-tools:sase-gateway-auth:v1`:
     `{ version: 1, url, deviceId, displayName, token, mobileOptIn }`.
   - Never passed to `this.saveData(...)`, never written into any vault file or
     frontmatter, never logged to console/Notice/DOM attributes.

## Phases

### Phase 1 — `sase-core` · pending gate identity and safe versioned gateway answers (`core-gateway`)

**Fence:** `sase-core` (`crates/sase_core`, `crates/sase_core_py`,
`crates/sase_gateway`). Read `sase-core/AGENTS.md` first.

1. **`HostCompletionWire` (`crates/sase_core/src/agent_scan/host_completion.rs` and PyO3
   `crates/sase_core_py/src/agent_scan/`):**
   - Add `#[serde(default)] pub pending_gate_id: Option<String>` and
     `#[serde(default)] pub pending_notification_id: Option<String>` to
     `HostCompletionWire`.
   - Populate both only when `verdict == NeedsYou` from the latest record's gate-turn
     metadata (`shell.kind == "gate"` -> `shell.id` and `shell.gate.notification_id`,
     falling back to raw `agent_meta.json` `"gate_id"` and `"gate_notification_id"`).
     Leave both `None` for all other verdicts and for inherited non-gate-turn records.
   - Verify PyO3 serialization round-trips cleanly.
2. **Mobile notification detail & action wires
   (`crates/sase_core/src/notifications/mobile.rs`):**
   - Bump `MOBILE_NOTIFICATION_WIRE_SCHEMA_VERSION` to `6`; keep `validate_schema`
     accepting `1..=6`.
   - Extend `GateEnvelopeWire` to read `request_id` and `hashes.request`; add
     `gate_version_from_envelope(schema_version, request_hash) -> Option<String>`
     producing `v{schema_version}:{request_hash}` and
     `question_version_from_bytes(bytes) -> String` producing `q1:{sha256_hex}`.
   - Expose additive `gate_id` and `gate_version` on `MobileActionDetailWire`
     gate/question variants, and bounded `questions: Vec<MobileQuestionItemWire>` on
     `UserQuestion` when `question_request.json` is readable from `response_dir`.
   - Add additive `expected_gate_id`, `expected_version`, and `idempotency_key` to
     `GateActionRequestWire` and `QuestionActionRequestWire`; reject them on
     `schema_version < 6` or with invalid syntax/length.
3. **Gateway idempotency & version forwarding (`crates/sase_gateway/src/`):**
   - Add `ActionIdempotencyStore` under
     `<sase_home>/mobile_gateway/action_idempotency.json` (exclusive `fs2` lock, `0700`
     dir / `0600` file, atomic temp-rename write, capped retention e.g. 500 newest
     records, zero secrets).
   - Key by `(device_id, notification_key, idempotency_key)` and fingerprint the full
     action intent (`action_kind`, `prefix`, `expected_gate_id`, `expected_version`,
     selected options / question choice / feedback / option_inputs).
   - In `gate_action` and `execute_question_action_route`:
     - Validate new fields (`expected_gate_id`, `expected_version`, `idempotency_key`).
     - When `idempotency_key` is set:
       - Settled + matching fingerprint -> return cached `ActionResultWire` (HTTP 200)
         without invoking the bridge.
       - Settled + differing fingerprint -> return `409 Conflict` (`invalid_request`)
         without invoking the bridge.
       - Currently `in_flight` -> return `409 Conflict` (`conflict_already_handled`)
         without invoking the bridge.
       - New key -> reserve `in_flight`; release reservation if bridge returns
         `GoneStale`, `BridgeUnavailable`, `NotFound`, `InvalidActionRequest`, or
         `ActionAlreadyHandled`; settle with `ActionResultWire` on `Ok`.
     - Forward `expected_gate_id` and `expected_version` inside the bridge request.
   - Update `crates/sase_gateway/src/contract.rs` and regenerate
     `crates/sase_gateway/contracts/api_v1/mobile_api_v1.json`.
4. **Tests & verification:**
   - Unit tests in `sase_core` for `host_completion_verdict` pending gate fields,
     `gate_version` stability and drift on hash change, `UserQuestion` parsing/bounds,
     and wire validation (`schema_version` 5 vs 6).
   - Gateway route & listener tests covering: unauthorized (401), not found (404), stale
     version / gate ID mismatch (410 `gone_stale`), already answered (409
     `conflict_already_handled`), sequential double-tap replay (200, bridge called
     once), concurrent in-flight double-tap (409, bridge called once), idempotency key
     reuse with different payload (409), and bridge unavailable (503).
   - Run `sase-core`'s checks (`sase tool run check` or `just check`).

**Exit:** all `sase-core` and `sase_gateway` checks and contract tests pass, and
`mobile_api_v1.json` is up to date.

### Phase 2 — `bob-cli` · sparse `gate_id` key on Agent Notes (`bob-cli-gate-key`)

**Fence:** `bob-cli` (`src/native/agents/`, `docs/agents.md`). Read `bob-cli/AGENTS.md`
first.

1. **Model and note serialization (`model.rs`, `note.rs`):**
   - Add `"gate_id"` after `"report_artifact"` in `FRONTMATTER_KEYS` and
     `DISPATCH_KEYS`, and `pub(crate) gate_id: Option<String>` on `AgentFacts`.
   - Validate `gate_id`: after trim, length 1..=128, every character in
     `[A-Za-z0-9._:-]`; reject whitespace, control characters, slashes, URLs, or
     anything outside that safe opaque-ID charset (`invalid_value`).
   - Keep `gate_id` sparse: omit it completely from frontmatter when `None` so notes
     without a pending gate stay byte-identical.
2. **CLI flag and update semantics (`cli.rs`, `note.rs`):**
   - Add `-g ID` / `--gate-id ID` to `bob agents update` (dispatch-only, requires
     `-O dispatch`, writer-pinned via existing `check_writer`).
   - Empty `--gate-id ""` clears `gate_id` (`None`).
   - Passing a non-empty `--gate-id` when the note's effective state after the update is
     not `needs_you` exits 2 with `invalid_value` and writes nothing.
   - Any state transition away from `needs_you` (or an update targeting a
     non-`needs_you` state without `--gate-id`) automatically clears `gate_id` so a
     stale gate ID can never linger on `running`, `review`, `failed`, `accepted`, or
     `dropped`.
   - Setting or clearing `gate_id` does not add redundant timeline noise (like
     `observed_at`, it tracks live host pointer metadata while `state` / `reason` own
     the timeline).
3. **Docs & tests:**
   - Update `docs/agents.md` concisely (one row in the sparse-keys table and one row in
     the dispatch-options table) and confirm `just docs-check` stays within the
     6,000-word reference cap.
   - Add tests in `src/native/agents/dispatch_tests.rs` / `tests.rs` covering set,
     idempotent replay, explicit clear, auto-clear on transition out of `needs_you`,
     refusal on non-`needs_you`, refusal without `-O dispatch`, invalid
     charset/length/path-like rejection, and round-trip JSON output of `bob agents show`
     / `bob agents list`.
   - Run `bob-cli` checks (targeted `agents` tests, `just docs-check`, and `just check`;
     note any pre-existing unrelated failure tracked on `sase-20l` without masking
     regressions).

**Exit:** `bob agents update -O dispatch --gate-id` and sparse `gate_id` round-trip
cleanly, pass all `agents` and docs checks, and remain strictly additive.

### Phase 3 — `sase` · `HostCompletion` gate fields and version-checked mobile bridge (`sase-bridge-adapters`)

**Fence:** `sase` only (plus `sase-core-revision.txt` pin bump).

1. **Core pin and workspace wheel:**
   - Advance `sase-core-revision.txt` past `core-gateway`'s landed `sase-core` commit
     and run `just install-venv` so the workspace `.venv` builds the matching
     `sase_core_rs`.
2. **`HostCompletion` adapter (`src/sase/agent/host_completion.py`):**
   - Add `pending_gate_id: str | None = None` and
     `pending_notification_id: str | None = None` to `HostCompletion`, populated from
     `host_completion_verdict`'s payload only when `verdict == "needs_you"`.
3. **Version-checked mobile notification bridge
   (`src/sase/integrations/mobile_notifications.py` and
   `_mobile_notification_actions.py`):**
   - Update `MOBILE_NOTIFICATION_WIRE_SCHEMA_VERSION = 6` (`1..=6`).
   - Accept optional `expected_gate_id` and `expected_version` on `gate-action` and
     `question-action` (require `schema_version >= 6` when present, non-empty strings <=
     128 chars).
   - In `execute_mobile_gate_action`:
     - After `load_and_verify_bundle(bundle.root)`:
       - If `expected_gate_id` is provided and does not equal
         `str(envelope.get("request_id") or "")`, raise
         `MobileGateActionError("gone_stale", "expected_gate_id", "gate identity changed")`
         (exit 6 -> HTTP 410).
       - Compute canonical
         `actual_version = f"v{envelope['schema_version']}:{envelope['hashes']['request']}"`.
       - If `expected_version` is provided and `actual_version != expected_version`,
         raise
         `MobileGateActionError("gone_stale", "expected_version", "gate version is stale")`
         (exit 6 -> HTTP 410).
       - Refuse any selected option with `requires_tty: true` with
         `MobileGateActionError("unsupported_action", opt_id, "option requires a local terminal")`
         (exit 7 -> HTTP 400).
   - In `execute_mobile_question_action`:
     - Verify `expected_gate_id` and `expected_version` against the verified v3 question
       gate bundle when present (matching `v{schema}:{hashes.request}`), else against
       `notification.id` and `q1:{sha256_hex(question_request.json)}`, raising
       `gone_stale` (exit 6 -> HTTP 410) on mismatch before writing
       `question_response.json`.
4. **Tests & verification:**
   - Add unit tests for `HostCompletion` pending gate identity (`needs_you` vs
     non-`needs_you`, inherited non-gate-turn excluded) and for every
     `mobile_notifications` precondition (`expected_gate_id` mismatch,
     `expected_version` mismatch after bundle edit, `already_handled`, `stale`,
     `requires_tty` refusal, `UserQuestion` version match/mismatch, schema version 5 vs
     6).
   - Run `sase tool run check` in `sase` (note any pre-existing unrelated failures
     verbatim as `PROPOSED FOLLOW-UP:` if clean-base reproducible).

**Exit:** `sase` pin updated, `HostCompletion` and version-checked mobile bridge
verified, and `sase tool run check` clean on all touched surfaces.

### Phase 4 — `sase-bob` · default-off `gate_id` harvest and doctor check (`bridge-gate-id`)

**Fence:** `sase-bob` only. Re-fetch `origin/main` first to build cleanly on Epic 4's
landing commit.

1. **Default-off config (`default_config.yml`, `config.schema.json`, `config.py`):**
   - Add `bob_sase.gateway.gate_id: false` (strict `additionalProperties: false` object
     in `config.schema.json`, `GatewayConfig(gate_id: bool = False)` on
     `BobSaseConfig`).
2. **Adapters (`sase_api.py`, `bob_client.py`, `models.py`):**
   - Add `pending_gate_id: str | None = None` and
     `pending_notification_id: str | None = None` to `HostCompletionRecord` and copy
     them in `_copy_host_completion` (tolerating older `sase` without the attributes).
   - Add optional `gate_id: str | None = None` to `AgentFacts` / `AgentNote` parsing
     (`models.py`) and to `BobClient.dispatch_update` (`--gate-id <value>` passed only
     when `gate_id is not None`).
   - Add a cached capability probe (`bob_supports_gate_id()` checking
     `bob agents update --help` for `--gate-id`, and `sase_supports_pending_gate()`
     checking `HostCompletion` dataclass fields) so enabling on an un-upgraded host
     fails closed without breaking harvest ticks.
3. **Harvest publication (`harvest.py`):**
   - When `config.gateway.gate_id` is `false` (default): never pass `gate_id` to
     `dispatch_update` — behavior stays 100% identical to Epic 4.
   - When `config.gateway.gate_id` is `true` and both capabilities hold:
     - On `needs_you`: resolve the single unambiguous pending notification ID:
       1. `completion.pending_notification_id` (enforced `direct`, `plan`, `research`
          worker gates), or
       2. `request.gate_notification_id` (legacy Epic 2 launch gate), or
       3. for a `#agent_plan` child epic in progress, the unique
          `pending_notification_id` across active `needs_you` phases when
          `len(unique_ids) == 1`; if 0 or > 1, pass `""` (fail closed).
     - On any state other than `needs_you`: pass `gate_id=""` so any previous `gate_id`
       clears cleanly.
     - Never write credentials, gateway URLs, or gate options to notes, ledger, or
       notifications.
4. **Doctor & tests (`health.py`, `tests/`):**
   - Add `gateway.gate_id` check to `sase bob doctor` (reports `ok` / off when disabled;
     checks `bob --gate-id` + `HostCompletion.pending_notification_id` when enabled).
   - Add unit tests covering inert default, `needs_you` publication across
     direct/plan/research/launch-gate paths, multi-phase ambiguity fail-closed,
     auto-clear on transition to `running`/`review`/`failed`, missing-capability
     degradation, and `doctor` verdicts.
   - Run `sase-bob`'s `just check` (maintain >= 90% coverage).

**Exit:** `sase-bob` `just check` passes with >= 90% coverage, and default config leaves
all behavior inert.

### Phase 5 — `bob-plugins` · desktop status-bar counts and filtered Agents Dash (`plugins-status-bar`)

**Fence:** `bob-plugins` (`plugins/bob-ledger-tools/`, `docs/agent-chips.md`). Read
`bob-plugins/AGENTS.md` first. **Do NOT run `bob plugins sync`.**

1. **Pure models (`244a-plugin-agents-dash-model.js`, new
   `244c-agents-status-bar-model.js`):**
   - Add `agentsDashFilterModel(model, sectionId)` returning a filtered view of one
     valid section (`needs_you`, `failed`, `review`, `held`, `running`) or the full
     model when unfiltered.
   - Add `agentsStatusBarEnabled(options)` reading shared Bob config via
     `sharedConfigBooleanViaSnapshot`: returns `true` only when BOTH
     `agents_dash.enabled === true` AND `agents_dash.status_bar === true` (default
     `false`).
   - Add `agentsStatusBarModel(dashModel, { enabled })`:
     - Builds non-zero segments in order: Running (`🤖`, section `running`), Needs you
       (`?`, section `needs_you`), Failed (`✕`, section `failed`, omitted when 0),
       Review (`✓`, section `review`).
     - Zero segments are omitted (normal work renders e.g. `🤖 2 · ? 1 · ✓ 3`).
     - When all displayed counts are 0 (or disabled), returns `visible: false` and empty
       segments (**zero state shows nothing**).
     - Emits a deterministic `paintKey` for cheap no-op repaints.
2. **Filtered Agents Dash (`244b-plugin-agents-dash-block.js`):**
   - Add `openAgentsDash({ filter } = {})` storing in-memory
     `this.agentsDashActiveFilter` (never mutates `dash_agents.md`), opening the
     configured Agents Dash note, repainting mounted views immediately, and focusing the
     first row in the queue.
   - Keep **Open Agents Dash** command clearing any active filter (`filter: null`).
   - When a filter is active, render a compact queue filter header (`Queue: <Section>` +
     `Show all (a)` button), support `a` / `Escape` to clear the filter, and show a calm
     filtered zero state when that queue empties
     (`No <section> delegations · Show all`).
3. **Desktop status-bar item (new `244d-plugin-agents-status-bar.js`,
   `294-keep-inbox-indicator.js`, `170-plugin-lifecycle-teardown.js`,
   `310-install-methods.js`, `src/fragments.json`, `styles.css`):**
   - Desktop only
     (`!Platform.isMobile && Platform.isDesktopApp !== false && typeof this.addStatusBarItem === "function"`).
   - Mount in `setupStatusBarItems()` inside an isolated `try/catch` and tear down in
     `teardownAgentsStatusBar()`.
   - Recompute solely from `metadataCache` (reusing `agentsDashScanEntriesSync` and
     `agentsDashModelFromEntries` so counts and dash never disagree), triggered by
     `onLayoutReady` plus debounced (150 ms) `metadataCache` `changed` and `vault`
     `create`/`delete`/`rename` events scoped to the agents folder. Zero polling, zero
     subprocesses.
   - Render each non-zero segment as its own accessible `<button>` with `aria-label`,
     clicking/activating it opens `openAgentsDash({ filter })`.
   - Hide the status-bar container completely (`.bob-agents-status-hidden` /
     `display: none` / `aria-hidden="true"`) in zero state or when disabled.
   - Forced-colors and reduced-motion safe CSS; monochrome-first with shape + count
     always visible.
4. **Docs, build & tests:**
   - Update `docs/agent-chips.md` with the status-bar and filtered-queue contract
     (`agents_dash.status_bar`).
   - Register new fragments in `fragments.json` and exports in
     `356c-exports-agents-dash.js`, keep every fragment <= 1,000 lines, run
     `npm run build`, `npm run build:check`, `npm test`, and `npm run docs:check`.

**Exit:** `bob-plugins` build, unit tests, and `docs:check` pass; status bar ships inert
by default, shows exact counts, opens filtered queues, and hides completely at zero.

### Phase 6 — `bob-plugins` · Agent Card inline gateway answers & mobile fallback (`plugins-card-gateway`)

**Fence:** `bob-plugins` (`plugins/bob-ledger-tools/`, `docs/agent-chips.md`). Read
`bob-plugins/AGENTS.md` first. **Do NOT run `bob plugins sync`.**

1. **Frontmatter parsing (`142m-agent-chips.js`, `142n-agent-card-model.js`):**
   - Parse sparse `gate_id` in `agentNoteFactsFromFrontmatter` (strict safe ID regex
     `/^[A-Za-z0-9._:-]{1,128}$/`, else `""`) and surface `gateId` on `agentCardModel`.
2. **Pure gateway state machine & safety classifier (new
   `142o-agent-gateway-model.js`):**
   - Shared-config reader `agentCardGatewayConfig(options)`:
     - Reads `agent_card.gateway_answers` (boolean, default `false`) and
       `agent_card.gateway_url` (validated `https://` or loopback `http://`, trailing
       slash stripped, default `""`) via `sharedConfigSnapshot`.
   - Device-local credential helpers (pure + storage-adapter injected):
     - Storage key `bob-ledger-tools:sase-gateway-auth:v1`.
     - Validates stored
       `{ version: 1, url, deviceId, displayName, token, mobileOptIn }`.
     - Redaction helper guarantees bearer tokens and pairing codes are never embedded in
       errors, notices, tooltips, or DOM attributes.
   - Live gate detail classifier `agentGatewayViewFromResponse(status, body, context)`:
     - Classifies every response into explicit safe UI states before any answer button
       is enabled:
       - `loading` ("Checking gate…")
       - `disconnected` (network error, timeout, 5xx, bad JSON -> "Gateway disconnected
         · answer in SASE or Telegram" + Retry)
       - `unpaired` (no local credential -> "Gateway not paired" + Pair button on
         desktop / fallback note on mobile)
       - `unauthorized` (401/403 -> "Gateway session expired — pair again" + Pair
         button)
       - `already_answered` (`action.state === "already_handled"` or
         `notification.dismissed` or 409 `conflict_already_handled` -> "Already answered
         · waiting for harvest")
       - `stale` (404, `action.state` in `stale|missing_request|missing_target`, missing
         `gate_id` or `gate_version`, or 410 `gone_stale` -> "Gate changed or expired ·
         refresh to check" + Refresh button)
       - `fallback` (`requires_tty`, any option with non-empty `inputs`, unsupported
         action kind, or multi-question `UserQuestion` -> calm reason + "Answer in SASE
         or Telegram")
       - `ready` (ONLY when HTTP 200, `action.state === "available"`, valid `gate_id` +
         `gate_version`, and >= 1 answerable branch/question option): produces exact
         original option/branch buttons (`selectedOptionIds`, `label`, `feedbackMode`,
         `kind: "gate" | "question"`).
       - `submitting` (all answer buttons disabled immediately on first tap!)
       - `answered` ("Answered · waiting for harvest", buttons permanently locked until
         metadataCache updates the note).
   - Deterministic request builders for `POST /api/v1/actions/gate/{id}` and
     `POST /api/v1/actions/question/{id}/answer` (`schema_version: 6`,
     `expected_gate_id`, `expected_version`, per-attempt UUID `idempotency_key`,
     optional/required `feedback` capped at 2,000 chars).
3. **Obsidian transport, pairing modal & Agent Card integration (new
   `271m-plugin-agent-gateway.js`, `010-load-and-constants.js`,
   `142n-agent-card-model.js`, `271l-plugin-agent-card.js`, `310-install-methods.js`,
   `src/fragments.json`, `styles.css`):**
   - Defensively import `requestUrl` from `require("obsidian")` in
     `010-load-and-constants.js` (null-safe in Node test stubs; injectable for tests).
   - Enforce bounded request timeouts (5 s GET, 10 s POST) with clean timer cleanup.
   - Store and clear credentials ONLY via `this.app.loadLocalStorage` /
     `this.app.saveLocalStorage` — **never** `this.saveData`, never vault files.
   - Add two commands:
     - **Pair SASE gateway**: opens a compact modal (Gateway URL prefilled from
       `agent_card.gateway_url`, Pairing ID, password-masked Pairing Code, mobile device
       opt-in note) calling `POST /api/v1/session/pair/finish` and saving the returned
       bearer token strictly to device-local storage.
     - **Clear SASE gateway pairing**: removes the device-local credential key and
       notifies Bryan.
   - In `AgentCardModal`:
     - When `origin === "dispatch"` and `state === "needs_you"`:
       - On mobile when unpaired (default): render the calm **Mobile fallback** panel
         (`Needs you · <reason>`, optional short gate prefix,
         `"Answer in Telegram or SASE on desktop"`), running zero network requests and
         zero subprocesses.
       - On desktop when `agent_card.gateway_answers` is `false` (default): render
         identically to Epic 4 (zero network traffic, zero gateway UI).
       - When active: render the Gate section (`loading` initially — no answer buttons
         until verified!), perform one single-flight `GET`, ignore responses if modal
         closed/refreshed, support inline required-feedback textarea when an option has
         `feedback === "required"`, enforce single-flight double-tap lock
         (`gateSubmitInFlight`), and never write any vault file on answer.
     - Keep every fragment <= 1,000 lines; forced-colors and reduced-motion safe
       styling, narrow-screen button stacking.
4. **Docs, build & tests:**
   - Document `agent_card.gateway_answers`, `agent_card.gateway_url`, local-only
     pairing, all five safety cases, and mobile fallback in `docs/agent-chips.md`.
   - Unit tests covering: inert default, pairing flow & `saveLocalStorage`-only
     assertion (explicit negative test that `saveData` and `vault.modify`/create are
     never called and tokens never appear in DOM/Notice/errors), all five safety cases
     (`stale`, `already_answered`, `disconnected`, `unauthorized`, `double-tap`),
     `requires_tty` & structured `inputs` fail-closed fallback, `PlanApproval` /
     `CustomGate` / single-question `UserQuestion` happy paths, required feedback
     validation, modal-closed race safety, and mobile fallback.
   - Run `npm run build`, `npm run build:check`, `npm test`, and `npm run docs:check`.

**Exit:** `bob-plugins` build, unit tests, and `docs:check` pass; every safety invariant
and mobile fallback is proven in tests, and `agent_card.gateway_answers` defaults
`false`.

### Phase 7 — Cross-repo exit proofs (`prove`)

**Fence:** tests and proof fixtures across `sase-bob` (primary E2E harness),
`sase-core`, `sase`, `bob-cli`, and `bob-plugins`, plus only minimal bug fixes if a real
integration defect surfaces. **No installs, no `bob plugins sync`, no `chezmoi` edits,
no SASE memory edits.**

1. **Build and wire real cross-repo test harness (isolated `sase_home` + fixture
   vault):**
   - Start a real `sase_gateway` listener bound to `127.0.0.1:0` wired to the source
     `sase` notification bridge and isolated `sase_home`; issue one real owner-local
     pairing challenge and exchange it via `POST /api/v1/session/pair/finish` for a real
     bearer token.
   - Build/use real `bob` binary from the `bob-cli` checkout and source
     `sase`/`sase_core_rs` + `sase-bob` + `bob-plugins`.
2. **Prove every Epic 5 exit criterion end to end:**
   - **Full gate round-trip:** real SASE gate turn (`PlanApproval` and `CustomGate`,
     plus `UserQuestion`) -> real `HostCompletion` -> real `sase-bob` harvest
     (`bob_sase.gateway.gate_id: true`) writes sparse `gate_id` on fixture Agent Note ->
     `GET /api/v1/notifications/{gate_id}` returns original `gate_id`, `gate_version`,
     and options -> `POST` with `expected_gate_id`, `expected_version`,
     `idempotency_key` settles the gate once -> subsequent harvest transitions out of
     `needs_you` and clears `gate_id`.
   - **All five safety cases live against real `sase_gateway`:**
     - **Stale:** edit/re-hash the gate bundle after `GET`; `POST` with the old
       `expected_version` returns `410 gone_stale` and leaves the gate pending.
     - **Already answered:** answer the gate out-of-band (simulating ACE or Telegram);
       `GET` reports `already_handled` and `POST` returns `409 conflict_already_handled`
       without altering `response.json`.
     - **Disconnected:** point client at a closed loopback port; client renders
       disconnected fallback and offers zero inline answers.
     - **Unauthorized:** missing, bogus, and revoked bearer tokens return
       `401 unauthorized` with zero mutations.
     - **Double-tap:** sequential replay with identical `(idempotency_key, payload)`
       returns original 200 with bridge executed once; same key with different option
       returns 409; concurrent double-tap executes bridge at most once.
   - **Credentials out of synced notes (sentinel check):** scan every file in the
     fixture vault (including Agent Notes and `.obsidian/`), `sase-bob`'s SQLite ledger,
     gateway `audit.jsonl`, and plugin `saveData`/DOM/Notice captures — assert **zero**
     occurrences of the live bearer token or pairing code.
   - **Mobile fallback proof:** run `bob-plugins` Agent Card suite under
     `Platform.isMobile = true` with a `needs_you` Agent Note carrying `gate_id` and
     verify calm fallback rendering, zero subprocess calls, zero uncaught errors.
   - **Status-bar & filtered queue proof:** real `bob-cli` writes fixture Agent Notes
     spanning `running`, `needs_you`, `failed`, `review`, `review_thin`, `held`,
     `accepted`, `dropped`, and a `next:` redo chain -> `bob-plugins` status bar renders
     exact counts (`🤖`, `?`, `✕`, `✓`), each segment opens its filtered Agents Dash
     queue, and settling all active notes hides the status bar completely.
   - **Inert-by-default proof:** default configs (`bob_sase.gateway.gate_id: false`,
     `agent_card.gateway_answers: false`, `agents_dash.status_bar: false`) produce zero
     `--gate-id` writes, zero gateway HTTP traffic, and a hidden status bar.
3. **Full per-repo verification & SHA inventory:**
   - Run each repo's own check command (`sase-core`, `sase`, `bob-cli`, `sase-bob`
     `just check` + `just e2e`, `bob-plugins` `npm ci`, `npm run build:check`,
     `npm test`, `npm run docs:check`) and record exact verified SHAs and check evidence
     on the `prove` phase bead for the land agent.

**Exit:** all cross-repo E2E proofs and per-repo checks pass with zero credential leaks,
zero live side effects, and complete SHA evidence.

## Land agent

1. **Audit phases and drift.** Verify all 7 phases closed done, verify
   `sase-core-revision.txt` is past the landed `sase-core` commit, verify zero
   `--epic-symbol` leftovers (`sase bead epic-symbols`), and audit any intervening drift
   across `sase-core`, `sase`, `bob-cli`, `sase-bob`, and `bob-plugins`.
2. **Verify inertness and no forbidden mutations.** Confirm no global install, no
   `bob plugins sync`, no `chezmoi` commit/apply, no service restart, and no
   `sase/memory/` edits occurred.
3. **Triage follow-ups.** Copy and triage any `PROPOSED FOLLOW-UP:` notes from phases
   using `/sase_new_task`, forwarding any `[memory]` items to parent phase `sase-1yx.10`
   per umbrella rule 12.
4. **Record the `ROLLOUT MANIFEST` note on `sase-1yx.10`** in the umbrella's exact
   format:

   ```text
   ROLLOUT MANIFEST · epic 5 · delight
   landed:    sase-core@<sha>, sase@<sha>, bob-cli@<sha>, sase-bob@<sha>, bob-plugins@<sha>
   install:   Athena — `sase update` (rebuilds sase_core_rs and sase_gateway), reinstall sase-bob,
              restart `sase.service`, build/install bob-cli at or above bob-cli@<sha>, run
              `bob plugins sync`.
              Apollo — same installs + `bob plugins sync` (keep dispatch/gateway.gate_id off).
              Mac (best effort) — build/install bob-cli train + `bob plugins sync`.
   enable:    Athena sase_athena.yml: `bob_sase.gateway.gate_id: true`.
              Shared bob/config.yml (after rollout-4 has enabled `agents_dash.enabled: true`):
                agent_card:
                  gateway_answers: true
                  gateway_url: https://athena.tail297af1.ts.net
                agents_dash:
                  status_bar: true
              One-time per-device pairing (not in chezmoi, never in synced notes):
                Run `sase mobile gateway pair` on Athena, then run "Pair SASE gateway" in
                Obsidian on each desktop host (token stored in Obsidian localStorage only).
   exposure:  no new projects or life areas exposed; gateway stays tailnet-only
              (https://athena.tail297af1.ts.net -> 127.0.0.1:7629) with per-device bearer auth
   live test: `sase bob doctor -f json` reports ok=true and `gateway.gate_id` ok;
              `curl -sS http://127.0.0.1:7629/api/v1/health` reports status=ok;
              aggregate `sase bob dispatch status -f json` healthy with zero errors;
              authenticated `GET /api/v1/session` succeeds for the paired device;
              desktop status bar hides when active delegations=0 and opens filtered
              dash_agents queue when non-zero; mobile Agent Card renders calm fallback.
   rollback:  set `bob_sase.gateway.gate_id: false` on Athena; set
              `agent_card.gateway_answers: false` and `agents_dash.status_bar: false`
              in bob/config.yml; optionally run "Clear SASE gateway pairing" in Obsidian
              or revoke device in sase_gateway. Preserve ledger, journal, and all notes;
              dispatch intake/harvest keep running unaffected.
   ```

5. **Close only this child epic.** Closing it closes `sase-1yx.10` through delegated
   close. Never close `sase-1yx`, `sase-1yx.11`, or any other umbrella phase.

## Governing decisions

| Decision                                                           | How it shapes this epic                                                                                                                                          |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `decisions:rust-core-required`                                     | Pending-gate extraction (`HostCompletionWire`), gate-version derivation, mobile detail/action wires, and gateway idempotency live in `sase-core`/`sase_gateway`. |
| `decisions:gates-never-block`                                      | Answering from the Agent Card settles the gate through `sase_gateway` and leaves continuation to the gate shell's follow-up; the card never blocks or polls.     |
| `decisions:handoffs-end-through-host-completion`                   | Harvest clears `gate_id` and advances status only from host-attested records; answering a gate never fakes `Review` or writes vault bytes from Obsidian.         |
| `decisions:goals-host-binds` and `decisions:goal-ledger`           | Goal binding at spawn does not exist yet on `sase` / `sase-core`; Epic 5 builds no parallel binder and explicitly defers goal display until G2 lands.            |
| `decisions:global-install-is-human-only`                           | All installs, `bob plugins sync`, service restarts, and config flips stay out of build phases and execute only inside `rollout-5`'s gate.                        |
| `decisions:corpus-before-mechanism`                                | Live usage is still thin (0/12 daily used); Epic 5 ships core gateway safety, clean option/feedback inline answers, mobile fallback, and status-bar queues.      |
| `decisions:project-labels-never-keys`                              | Agent Card, Agents Dash, and status bar show project display names only, never `gh_*` keys.                                                                      |
| `decisions:plugin-commands`                                        | `sase bob doctor` stays a plugin-mounted `sase bob` command.                                                                                                     |
| `decisions:size-alias-effort-ladder`                               | Single-repo implementation phases are `medium`; only the cross-repo real-gateway/real-bob E2E exit proof phase (`prove`) is `large`.                             |
| `decisions:guarded-recipes` and `decisions:check-full-is-explicit` | Verification runs via `sase tool run check`; `just check-full` runs only if explicitly repairing CI.                                                             |
| `decisions:helpers-return-roots-declare`                           | Only each phase's root agent submits final declarations.                                                                                                         |

## Deferred (narrowed scope and umbrella rule 8)

- **Goal binding and display on Agent Notes / Agent Card:** declined in Epic 5 because
  host goal binding at spawn (`decisions:goals-host-binds`) has not landed yet on `sase`
  (`d16f517c08f5`) / `sase-core` (`6a8504b4b430`) — only the G1 goal ledger exists. Once
  G2 binds a `goal_id` at spawn into `agent_meta.json`, surfacing that read-only goal
  reference on `HostCompletion`, Agent Notes, and the Agent Card is a small, additive
  follow-up without any parallel binder.
- **Inline editors for structured `option.inputs` (e.g. plan `decisions:` with required
  inputs or multi-select inputs) and multi-question `UserQuestion` forms:** fail closed
  cleanly to the SASE/Telegram fallback rather than duplicating ACE's full form renderer
  while live usage is thin.
- **Mobile inline pairing / mobile status bar:** Obsidian mobile has no desktop status
  bar and defaults to the calm Agent Card fallback (directing Bryan to Telegram or SASE
  on desktop); optional device-local pairing remains possible later without changing the
  storage contract.
- **Real-time SSE push inside Obsidian (`GET /api/v1/events`):** deferred per umbrella's
  "never live Obsidian polling / keep Obsidian quiet" rule; the Agent Card fetches once
  on open and waits for normal harvest + `metadataCache` convergence after answering.
- **Dedicated status-bar segment for `Held` (`◌`):** `Held` remains visible on the
  Agents Dash (attention rank 4) and inline on task chips; keeping the status bar to
  Running (`🤖`), Needs you (`?`), Failed (`✕` when > 0), and Review (`✓`) keeps the
  footer compact.

## Out of scope

- Building any parallel goal binder or auto-settling any goal
- Writing vault bytes or Agent Notes from Obsidian plugins when answering a gate
- Storing gateway bearer tokens or pairing codes in vault notes, Agent Notes,
  `.obsidian/plugins/*/data.json`, `~/.config/bob/config.yml`, `sase-bob`'s ledger, or
  gateway audit logs
- Executing `requires_tty` gate options (such as `SudoRequest`) over the gateway
- Editing any `sase/memory/` file in any repo (umbrella rule 12)
- Any global install, `bob plugins sync`, `chezmoi` commit/apply, service restart, or
  live config flip (all belong to `rollout-5`, `sase-1yx.11`)
- Adding a new checkbox lane, automatic `[x]`, live Obsidian polling, or a second inbox
