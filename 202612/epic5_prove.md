---
tier: epic
title: 'Epic 5 prove: wire alignment and cross-repo live gateway exit proofs'
goal: Align real sase_gateway wire contracts in sase-core and bob-plugins, then prove
  every Epic 5 exit criterion end to end against real sase_gateway, real bob-cli,
  real sase, real sase-bob harvest, and built bob-plugins with zero credential leaks
  and complete per-repo SHA verification.
phases:
- id: core-question-items
  title: sase-core · extract v3 UserQuestion items from gate bundle payload
  depends_on: []
  size: small
  description: 'core-question-items: extend user_question_identity_from_notification
    in sase-core so v3 UserQuestion gate bundles extract MobileQuestionItemWire items
    from request.json payload.questions (falling back to legacy response_dir/question_request.json),
    add sase_core and sase_gateway tests, and run sase-core guarded checks.'
- id: plugins-wire-alignment
  title: bob-plugins · align gateway wire contracts and add Node E2E driver
  depends_on: []
  size: medium
  description: 'plugins-wire-alignment: align bob-ledger-tools gateway pairing, detail
    parsing, gate/question action bodies, notificationId vs gateId handling, and requestUrl
    throw:false with real sase_gateway mobile_api_v1.json; update GW unit tests; add
    Node cross-repo E2E driver for main.js; rebuild and run bob-plugins checks without
    running bob plugins sync.'
- id: e2e-gateway-proofs
  title: sase-bob · real sase_gateway, bob-cli, harvest, and plugin exit proofs
  size: medium
  depends_on:
  - core-question-items
  - plugins-wire-alignment
  description: 'e2e-gateway-proofs: bump sase-core-revision.txt past core-question-items,
    add sase-bob real_sase_gateway E2E suite against real sase_gateway, real debug
    bob-cli, source sase, and built bob-plugins proving full round-trip, all five
    safety cases, zero credential leaks, mobile fallback, status-bar filtered queues
    and zero collapse, and inert defaults, then verify all five repos and record exact
    SHAs.'
proposed_by: bbugyi200.athena.sase-1yx.10.1.7
proposed_with: agy/gemini-4-neon-high
parent_bead: sase-1yx.10.1.7
create_time: 2026-12-19 03:46:15
status: done
bead_id: sase-1yx.10.1.7.1
---

- **PROMPT:** [prompts/202612/epic5_prove.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/epic5_prove.md)
- **PARENT:** [202612/bob_loop_epic5_delight.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic5_delight.md)
- **BEAD:** [sase-1yx.10.1.7.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.10.1.7.1.md)

# Epic 5 prove: wire alignment and cross-repo live gateway exit proofs

This child epic executes Phase 7 (`prove`, bead `sase-1yx.10.1.7`) of Epic 5
(`plan:202612/bob_loop_epic5_delight.md`, parent epic `sase-1yx.10.1`). Its land agent
closes this child epic, which closes `sase-1yx.10.1.7` through delegated close with
complete five-repo SHA and check evidence for Epic 5's `ROLLOUT MANIFEST`.

## Why this work splits into three phases

Pre-planning contract inspection across all five repositories surfaced two real
cross-repo integration defects that must land before the live five-repo exit proof suite
can pass cleanly:

1. **`sase-core` v3 `UserQuestion` payload extraction gap:** In
   `crates/sase_core/src/notifications/mobile.rs`,
   `user_question_identity_from_notification` reads `request_path` (`request.json`) for
   `gate_id` and `gate_version`, then calls `user_question_items_from_response_dir`,
   which only looks for legacy `response_dir/question_request.json`. Real v3
   `UserQuestion` gate bundles created by `create_gate(user_question_gate_spec(...))`
   store `questions` in `request.json` under `payload.questions`, so
   `GET /api/v1/notifications/{id}` currently returns an empty `questions: []` for v3
   `UserQuestion` gates.
2. **`bob-plugins` wire-contract mismatches against real `sase_gateway`:** Phase 6
   (`plugins-card-gateway`) tested against synthetic mocks that diverge from
   `crates/sase_gateway/contracts/api_v1/mobile_api_v1.json` in six concrete ways:
   - `POST /api/v1/session/pair/finish` (`271m-plugin-agent-gateway.js`) sends
     `{ pairing_id, pairing_code }` instead of `PairFinishRequestWire`
     (`{ schema_version: 1, pairing_id, code, device: { display_name, platform, app_version } }`),
     and reads top-level `body.device_id` / `body.display_name` instead of
     `PairFinishResponseWire.device.device_id` / `device.display_name`.
   - `GET /api/v1/notifications/{id}` (`142o-agent-gateway-model.js`) reads `gate_id`,
     `gate_version`, `kind`, `options`/`branches`, and `questions` at top-level `body`
     instead of nested `body.action` (`MobileNotificationDetailResponseWire`).
   - `action.kind` in `MobileActionDetailWire` uses snake_case gate kinds
     (`plan_approval`, `epic_approval`, `hitl`, `launch_approval`, `custom_gate`,
     `user_question`), whereas `agentGatewayViewFromResponse` currently rejects anything
     other than `"gate"` or `"question"`.
   - The Agent Note's sparse `gate_id` carries the SASE **notification ID**
     (`pending_notification_id`, matching `action.identity.notification_id` and
     `notification.id` — the `{prefix}` path parameter for `POST`), whereas
     `action.gate_id` carries `envelope.request_id` (sent as `expected_gate_id` in the
     POST body). Comparing `wantId !== action.gate_id` falsely marks every real
     `PlanApproval` / `CustomGate` / `LaunchApproval` stale and builds the wrong POST
     URL.
   - `action.branches` is `GateBranchWire[]`
     (`{ options: GateOptionWire[], submit?: { label } }`), and `UserQuestion` options
     live on `action.questions[0].options`.
   - `GateActionBody` requires snake_case `selected_option_ids` (not
     `selectedOptionIds`), and `QuestionActionBody` requires `question_index`,
     `selected_option_id` / `selected_option_label` / `selected_option_index`, and
     optional `global_note` (not `selectedOptionIds` / `feedback`).
   - `agentGatewayRequestJson` omits `throw: false` on Obsidian's `requestUrl` payload,
     causing non-2xx statuses (`401`, `404`, `409`, `410`) to reject into `disconnected`
     in real Obsidian instead of classifying cleanly.

Fixing `sase-core` (`core-question-items`) and `bob-plugins` (`plugins-wire-alignment`)
in parallel keeps each repo edit focused and cleanly committed before
`e2e-gateway-proofs` builds the real binaries and proves all five repos together.

## Verified baseline heads (2026-12-19)

Re-fetch each repo on open via `/sase_repo`:

- `sase`: `f772da448e55ecc4b768b3a158eed811a8a52a46` (`sase-core-revision.txt`:
  `6c288c2a34b5aed9e8e7f567f23214cfbc990e3d`)
- `sase-core`: `6c288c2a34b5aed9e8e7f567f23214cfbc990e3d`
- `sase-bob`: `216271db1aff5c74e8f07056c86b6cd5df44eca0`
- `bob-cli`: `0a0445e6ebf91e3af3d3deeed66a87c6a61cfa06`
- `bob-plugins`: `302886fd18d71d0db38123db16b1fe29e85875cf`

## Inherited guardrails (mandatory in every phase)

1. **Stay `+sase`.** Open other repos only via `/sase_repo` (`sase-core`, `sase-bob`,
   `bob-cli`, `gh:bobs-org/bob-plugins`).
2. **Public by default.** Never record live vault contents, live bearer tokens, or real
   pairing codes in any note, commit, test, or report. Use synthetic fixture vaults and
   isolated temporary `SASE_HOME` directories only.
3. **Inert and no forbidden host mutations** (`decisions:global-install-is-human-only`):
   Do **not** run `just install`, `just install-dev`, `bob plugins sync`, `chezmoi`
   edits/applies, service restarts, or live config flips.
4. **No `sase/memory/` edits** (umbrella rule 12). Record any stale memory note as
   `PROPOSED FOLLOW-UP: [memory] <note> · <correction>` on the phase bead.
5. **Phase workers never create beads.** Record discovered follow-ups (including
   clean-HEAD pre-existing check failures) as `PROPOSED FOLLOW-UP: <summary — detail>`
   on the phase bead.
6. **Guarded checks** (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`):
   run `sase tool run check` in guarded repos; never run `just check-full`.

## Phase 1 — `core-question-items` (`sase-core`, `small`)

**Fence:** `sase-core` only (`crates/sase_core/src/notifications/mobile.rs`,
`crates/sase_gateway/src/routes/tests/`). Read `sase-core/AGENTS.md` first.

1. **Extract v3 `UserQuestion` items from `request.json`:**
   - In `crates/sase_core/src/notifications/mobile.rs`, update
     `user_question_identity_from_notification` (and add a small helper
     `user_question_items_from_request_path`) so when `action_data["request_path"]`
     resolves to a readable v2/v3 gate envelope, it extracts
     `mobile_question_items_from_value(payload)` from `envelope["payload"]` when
     `payload` contains a `"questions"` array, falling back to
     `user_question_items_from_response_dir` if `payload.questions` is absent or empty.
   - Preserve exact existing bounds (max 20 questions, truncated header/question, option
     id/label/description, `multi_select`).
   - Preserve `gate_id = envelope.request_id` and
     `gate_version = v{schema_version}:{hashes.request}` for v3 bundles, and
     `notification.id` + `q1:{sha256_hex}` for legacy `question_request.json` bundles.
2. **Unit & gateway route tests:**
   - Add unit tests in `crates/sase_core/src/notifications/mobile.rs` covering:
     - v3 `UserQuestion` gate bundle with `payload.questions` (single-select and
       multi-select, options with and without `id`) -> returns `gate_id`,
       `gate_version`, and populated `questions` even when `response_dir` has no
       `question_request.json`.
     - Legacy `question_request.json` fallback continues returning `q1:<sha256>` and
       `questions`.
   - Add a `sase_gateway` route test verifying `GET /api/v1/notifications/{id}` on a v3
     `UserQuestion` bundle returns `action.kind == "user_question"`, `action.gate_id`,
     `action.gate_version`, and non-empty `action.questions`.
3. **Verification:**
   - Run `just test -p sase_core notifications::mobile` and
     `just test -p sase_gateway notification_handlers`.
   - Run `sase tool run check` in `sase-core` (if the pre-existing `federation_worker`
     `SUN_LEN` long-path failure reproduces identically on clean HEAD, record it
     verbatim as a `PROPOSED FOLLOW-UP:` note and confirm all other tests, fmt,
     features, and clippy pass).
   - Confirm zero `--epic-symbol` leftovers (`sase bead epic-symbols`) and record the
     landed `sase-core` SHA and check summary on close.

## Phase 2 — `plugins-wire-alignment` (`bob-plugins`, `medium`)

**Fence:** `bob-plugins` only (`plugins/bob-ledger-tools/src/`,
`plugins/bob-ledger-tools/main.js`, `scripts/test-ledger-tools-agent-gateway.cjs`, new
`scripts/e2e-epic5-gateway-driver.cjs`). Read `bob-plugins/AGENTS.md` first. **Do NOT
run `bob plugins sync`.** Keep every fragment `<= 1,000` lines.

1. **Fix `POST /api/v1/session/pair/finish` (`271m-plugin-agent-gateway.js`):**
   - Send exact `PairFinishRequestWire`:
     ```json
     {
       "schema_version": 1,
       "pairing_id": "<pairingId>",
       "code": "<code>",
       "device": {
         "display_name": "Obsidian (bob-ledger-tools)",
         "platform": "desktop",
         "app_version": null
       }
     }
     ```
     (set `platform: "mobile"` if `agentGatewayIsMobile()`).
   - Parse `PairFinishResponseWire`: read `body.device?.device_id` (falling back to
     `body.device_id` / `body.deviceId`) and `body.device?.display_name` (falling back
     to `body.display_name` / `body.displayName`), plus `body.token`.
   - Add `throw: false` to the `requestUrl` payload in `agentGatewayRequestJson` so
     non-2xx HTTP statuses (`401`, `404`, `409`, `410`, `503`) resolve with
     `{ status, body }` instead of throwing into `disconnected`.
2. **Fix `GET /api/v1/notifications/{id}` & action builders
   (`142o-agent-gateway-model.js`, `271m-plugin-agent-gateway.js`):**
   - In `agentGatewayViewFromResponse(status, body, context)`:
     - Read nested `body.action` (primary, matching
       `MobileNotificationDetailResponseWire`):
       - `action.state` (`available`, `already_handled`, `stale`, `missing_request`,
         `missing_target`, etc.) and `body.notification?.dismissed`.
       - `notificationId`: prefer `action.identity?.notification_id`, then
         `body.notification?.id`, then `ctx.gateId`. If `ctx.gateId` is provided and
         `notificationId && notificationId !== ctx.gateId`, fail closed to `stale`.
       - `gateId`: `action.gate_id` (must pass `agentGatewayValidId`); `gateVersion`:
         `action.gate_version` (non-empty string).
       - Map `action.kind`:
         - Gate kinds: `plan_approval`, `epic_approval`, `hitl`, `launch_approval`,
           `custom_gate` -> normalized `kind = "gate"`.
         - Question kind: `user_question` -> normalized `kind = "question"`.
         - All other kinds (`non_action`, `unsupported`, `sudo_request`, etc.) ->
           `fallback`.
       - For `kind === "gate"`, read `action.branches` (`GateBranchWire[]`):
         - For each branch with non-empty `branch.options`: if ANY option in the branch
           has `requires_tty === true` or non-empty `inputs`, that branch is not
           inline-answerable; otherwise produce one button carrying `id` (canonical
           branch key, e.g. `branch.options.map(o => o.id).join("+")`),
           `selectedOptionIds: Object.freeze(branch.options.map(o => o.id))`, `label`
           (`branch.submit?.label || branch.options[0].label`), `feedbackMode` (if any
           option has `"required"`, `"required"`; else if any has `"optional"`,
           `"optional"`; else `"none"`), `kind: "gate"`.
         - If zero answerable branches remain, fail closed to `fallback` (with
           `reason: "requires_tty"` if any option required a TTY, else
           `"structured_inputs"`).
         - Extract headline/detail safely from `body.notification?.notes_summary` or
           `body.notes?.[0]` (never leaking `gh_*` project keys).
       - For `kind === "question"`, read `action.questions`
         (`MobileQuestionItemWire[]`):
         - Require `questions.length === 1` and `questions[0].multi_select !== true`
           (otherwise `fallback`).
         - Map `questions[0].options` (`{ id, label, description }`) into answerable
           question buttons carrying `id: opt.id || opt.label`,
           `optionId: opt.id || null`, `optionLabel: opt.label`, `optionIndex: idx`,
           `label: opt.label`, `feedbackMode: "none"`, `kind: "question"`,
           `questionIndex: questions[0].index ?? 0`.
         - Surface `notificationId` on the returned `ready` view alongside `gateId` and
           `gateVersion`.
   - In `agentGatewayAnswerPath(view, option)`:
     - Use `view.notificationId || view.gateId` as the `{prefix}` route segment
       (`/api/v1/actions/gate/{notificationId}` and
       `/api/v1/actions/question/{notificationId}/answer`).
   - In `agentGatewayGateActionBody(detail, option, feedback)`:
     - Emit `sase_gateway` `GateActionBody` snake_case fields: `schema_version: 6`,
       `selected_option_ids: option.selectedOptionIds || [option.id]`,
       `feedback: clean ? clean : null`, `expected_gate_id: detail.gateId`,
       `expected_version: detail.gateVersion`, `idempotency_key`.
   - In `agentGatewayQuestionActionBody(detail, choice, feedback)`:
     - Emit `sase_gateway` `QuestionActionBody` snake_case fields: `schema_version: 6`,
       `question_index: choice.questionIndex`, `selected_option_id` (when
       `choice.optionId` is non-empty), `selected_option_label: choice.optionLabel`,
       `selected_option_index: choice.optionIndex`, `global_note: clean ? clean : null`,
       `expected_gate_id: detail.gateId`, `expected_version: detail.gateVersion`,
       `idempotency_key`.
   - Update `271m-plugin-agent-gateway.js` (`agentGatewaySubmitAnswer`) to pass
     `option.selectedOptionIds` / `option.optionId` / `option.optionLabel` /
     `option.optionIndex` cleanly and keep `agentGatewayRedact` active on any error
     path.
3. **Update unit tests (`scripts/test-ledger-tools-agent-gateway.cjs`):**
   - Update all `GW-*` test fixtures and assertions to use exact
     `MobileNotificationDetailResponseWire`, `PairFinishRequestWire`,
     `PairFinishResponseWire`, `GateActionBody`, and `QuestionActionBody` shapes,
     including:
     - Distinct `action.identity.notification_id` vs `action.gate_id`,
     - `PlanApproval` / `CustomGate` `branches` arrays (including multi-option branch,
       `requires_tty`, and non-empty `inputs` fail-closed cases),
     - Single-select `UserQuestion` with `id: null` and with explicit `id`,
     - `throw: false` passed to `requestUrl`,
     - Zero `saveData` / zero vault writes / zero token leaks.
4. **Add reusable cross-repo Node driver (`scripts/e2e-epic5-gateway-driver.cjs`):**
   - Standalone CommonJS CLI (invoked by `sase-bob`'s E2E suite, **not** added to
     `package.json`'s default `test:unit`) that loads built
     `plugins/bob-ledger-tools/main.js` under the same minimal Obsidian DOM shim used by
     `test-ledger-tools-agent-gateway.cjs` and `test-ledger-tools-agents-dash.cjs`,
     with:
     - `requestUrl` backed by real `globalThis.fetch` (honoring `throw: false` and
       returning `{ status, text, json }` from real HTTP responses),
     - real YAML frontmatter reader for `.md` Agent Notes on disk in the fixture vault
       (reading exact files written by `bob-cli`),
     - configurable `Platform.isMobile`, `BOB_CONFIG_FILE`, and persistent JSON
       `localStorage` backing file in the sandbox temp dir (never in the vault!),
     - spies asserting zero `saveData` calls, zero
       `vault.modify`/`create`/`rename`/`delete` calls, and capturing all DOM HTML and
       `Notice` messages for sentinel scanning.
   - Subcommands (reading JSON input via stdin or argv, emitting JSON report on stdout):
     - `pair`: calls real `plugin.agentGatewayPairFinish(...)` against live
       `sase_gateway`, persists token only in sandbox localStorage file, returns
       credential metadata (deviceId, url), notices, and spy counts.
     - `card-answer`: loads real Agent Note `.md` from fixture vault, mounts
       `AgentCardModal` with `agent_card.gateway_answers: true`, awaits live `GET`,
       verifies rendered options, clicks chosen option (with optional feedback and
       optional double-tap second click while in-flight), awaits live `POST`, returns
       view states, DOM text, notices, and spy counts.
     - `card-safety`: runs `AgentCardModal` against live `sase_gateway` (or closed port
       for disconnected, or revoked/missing/bogus token, or already-answered / stale
       bundle) and returns observed classifier state, button count, DOM text, notices,
       and spy counts.
     - `mobile-fallback`: mounts `AgentCardModal` under `Platform.isMobile = true`
       against real fixture Agent Note `.md`, asserts zero HTTP requests, zero errors,
       returns rendered fallback headline, gate prefix, and direction.
     - `status-bar-and-dash`: scans all real fixture Agent Note `.md` files and task
       note from disk via `agentsDashScanEntriesSync` -> `agentsDashModelFromEntries` ->
       `agentsStatusBarModel` -> `agentsStatusBarPaint` -> `openAgentsDash({ filter })`
       for every non-zero segment, returning segment counts, button labels, filtered
       queue row stems, and hidden-zero status (`visible`, `.bob-agents-status-hidden`,
       `aria-hidden`).
     - `inert-default`: mounts `AgentCardModal` and status bar with default
       `bob-config.yml` (`gateway_answers: false`, `status_bar: false`), returning
       request count (must be 0), gateway section presence (false), and status bar
       visibility (false).
5. **Build & verify (`bob-plugins`):**
   - Run `npm ci`, `npm run build`, `npm run build:check`, `npm run validate`,
     `npm test`, and `npm run docs:check` (recording any pre-existing unrelated Zensical
     docs warning as `PROPOSED FOLLOW-UP:`).
   - Confirm bundle budget in `scripts/plugin-bundle-budgets.json` stays green.
   - Confirm zero `bob plugins sync`, zero `--epic-symbol` leftovers, and record landed
     `bob-plugins` SHA and check results on close.

## Phase 3 — `e2e-gateway-proofs` (`sase-bob` + `sase` pin + 5-repo verification, `medium`)

**Depends on:** `core-question-items`, `plugins-wire-alignment`. **Fence:** `sase`
(`sase-core-revision.txt` pin bump), `sase-bob` (`tests/e2e/real_sase_gateway.py`,
`tests/e2e/test_real_sase_gateway.py`, `tests/e2e/real_sase_driver.py`,
`tests/e2e/conftest.py`, `tests/e2e/README.md`), plus minimal bug fixes only if a live
proof surfaces an unexpected defect. **No installs, no `bob plugins sync`, no `chezmoi`
edits, no `sase/memory/` edits.**

1. **Advance `sase` core pin and verify `sase`:**
   - Open `sase-core` with `/sase_repo`, record the landed `core-question-items` SHA,
     update `sase/sase-core-revision.txt` past that commit, rebuild workspace `.venv`
     with `just install-venv` so `sase_core_rs` matches, and run `sase tool run check`
     in `sase` (recording result and exact SHA).
2. **Build real binaries & source venv in `sase-bob`:**
   - Open `sase-core`, `bob-cli`, `sase-bob`, and `gh:bobs-org/bob-plugins` via
     `/sase_repo` (ensuring each is at `origin` HEAD including Phases 1 and 2).
   - Build real `sase_gateway` in `sase-core`:
     `cargo build --locked -p sase_gateway --bin sase_gateway` (note `CARGO_TARGET_DIR`
     if set).
   - Build real debug `bob` in `bob-cli`: `cargo build --locked --bin bob`.
   - Install source `sase` + `sase-core` into `sase-bob`'s `.venv`:
     `SASE_PYTHON_PATH=<sase> SASE_RUST_CORE_PATH=<sase-core> just install-venv` (plus
     `sase-research-artifacts` if running the full existing `just e2e` suite).
   - Ensure `bob-plugins` has `node_modules` (`npm ci` if absent) and built
     `plugins/bob-ledger-tools/main.js`.
3. **Implement live cross-repo gateway E2E suite in `sase-bob`:**
   - Wire `E2E_DRIVER_MODE=gateway` (plus `E2E_GATEWAY_SCENARIO`, `SASE_GATEWAY_BIN`,
     `BOB_PLUGINS_SOURCE`) in `tests/e2e/real_sase_driver.py` and
     `tests/e2e/real_sase_support.py`.
   - In `tests/e2e/conftest.py`, add session fixtures `sase_gateway_bin` (reads
     `SASE_GATEWAY_BIN`, skipping only `test_real_sase_gateway.py` when unset so
     existing `just e2e` invocations without `SASE_GATEWAY_BIN` stay green while
     explicit `test_real_sase_gateway.py` runs fail loud if invalid) and
     `bob_plugins_source` (reads `BOB_PLUGINS_SOURCE`).
   - Add `tests/e2e/real_sase_gateway.py` implementing an isolated live gateway harness
     inside `RealSaseWorld`:
     - Allocates a free loopback port (`127.0.0.1:<port>`), creates a thin executable
       wrapper around the source venv `sase` CLI that appends one JSON line per
       `mobile notification-bridge` invocation to a sandbox counter log (proving bridge
       invocation counts for double-tap tests!), and starts the real `sase_gateway`
       binary with `--bind 127.0.0.1:<port>`, `--sase-home <sandbox_sase_home>`, and
       `SASE_MOBILE_NOTIFICATION_BRIDGE_COMMAND=<bridge_wrapper>`.
     - Polls `GET /api/v1/health` until `status == "ok"` and
       `pairing.issuance == "owner_local_v1"`.
     - Issues one real owner-local pairing challenge via
       `sase_core_rs.mobile_pairing_issue({"schema_version": 1, "state_root": str(world.sase_home / "mobile_gateway")})`
       and pairs real `bob-plugins` (`e2e-epic5-gateway-driver.cjs pair`), capturing
       both the live `pairing_code` and issued `bearer_token` as strict redaction
       sentinels (never printed or persisted in fixture vault!).
     - Tears down `sase_gateway` cleanly in `finally` blocks.
   - Add `tests/e2e/test_real_sase_gateway.py` proving all six Epic 5 exit criteria end
     to end:
     1. **`test_gateway_round_trip_plan_custom_and_question`:**
        - **PlanApproval:** real plan gate turn (`create_plan_gate_turn`) -> real
          `HostCompletion` (`verdict == "needs_you"`, `pending_notification_id`
          populated) -> real `sase-bob` harvest (`bob_sase.gateway.gate_id: true`)
          writes sparse `gate_id` on fixture Agent Note via real `bob` -> real
          `bob-plugins` `card-answer` fetches `GET /api/v1/notifications/{gate_id}`,
          sees original options, clicks Approve -> real `POST /api/v1/actions/gate/{id}`
          with `expected_gate_id`, `expected_version`, `idempotency_key` settles the
          gate once through real `sase_gateway` + real `sase mobile notification-bridge`
          -> follow-up turn + harvest transitions Agent Note out of `needs_you` and
          clears sparse `gate_id`.
        - **CustomGate:** real `bob-dispatch` launch gate (a `CustomGate` bundle) ->
          harvest publishes `gate_id` -> real `bob-plugins` `card-answer` settles gate
          via `POST /api/v1/actions/gate/{id}` -> subsequent harvest clears `gate_id`.
        - **UserQuestion:** real v3 `UserQuestion` gate
          (`create_gate(user_question_gate_spec(...))`) bound to a `needs_you` gate turn
          -> harvest publishes `gate_id` -> `GET /api/v1/notifications/{id}` returns
          populated `action.questions` (verifying Phase 1's fix!) -> real `bob-plugins`
          `card-answer` submits `POST /api/v1/actions/question/{id}/answer` -> verifies
          `response.json` written and subsequent harvest clears `gate_id`.
        - Verifies `sase bob doctor -f json` reports `gateway.gate_id` `ok` when enabled
          with real `bob` + source `sase`.
     2. **`test_gateway_five_safety_cases_live`:**
        - **Stale (`410 gone_stale`):** fetch `GET` to capture original `gate_id` &
          `gate_version`; mutate/re-hash the gate bundle on disk; `POST` with old
          `expected_version` returns HTTP `410` (`gone_stale`) and leaves the gate
          pending; `bob-plugins` `card-safety` classifies `stale` with Refresh button
          and zero answer buttons.
        - **Already answered (`409 conflict_already_handled` / `already_handled`):**
          settle a pending gate out-of-band (simulating ACE or Telegram); record
          `response.json` bytes; `GET` reports `action.state == "already_handled"`
          (`bob-plugins` renders `already_answered`); `POST` returns HTTP `409`
          (`conflict_already_handled`) with `response.json` byte-identical.
        - **Disconnected:** point `bob-plugins` at a closed loopback port; `card-safety`
          renders `disconnected` fallback with zero inline answer buttons.
        - **Unauthorized (`401 unauthorized`):** missing `Authorization`, bogus bearer
          token, and revoked device token (revoked in gateway `devices.json`
          `revoked_at` and verified live) all return HTTP `401` with zero mutations;
          `bob-plugins` renders `unauthorized` + Pair again.
        - **Double-tap:**
          - Sequential replay with identical `(idempotency_key, payload)` returns cached
            HTTP `200` and bridge counter proves `notification-bridge` ran **exactly
            once**.
          - Reusing the same `idempotency_key` with a different option returns HTTP
            `409` without invoking the bridge.
          - Concurrent double-tap (two simultaneous `POST` requests with same
            `idempotency_key` on a fresh gate) executes the bridge **at most once** (one
            `200`, one `409` or cached `200`).
          - `bob-plugins` `card-answer` double-click test asserts client in-flight lock
            (`gateSubmitInFlight`) prevents a second HTTP `POST`.
     3. **`test_gateway_zero_credentials_sentinel_sweep`:**
        - After pairing and answering live gates, scan every file in the fixture vault
          (including Agent Notes and `.obsidian/`), `sase-bob`'s SQLite ledger + WAL
          (`dump_sqlite`), gateway `audit.jsonl`, `action_idempotency.json`, and all
          `bob-plugins` `saveData`/DOM/Notice captures: assert **zero** occurrences of
          the live bearer token or pairing code, and assert `saveData` and vault write
          spy counts are 0.
     4. **`test_gateway_mobile_fallback_on_real_bob_note`:**
        - Record gateway `audit.jsonl` line count; run `bob-plugins` `mobile-fallback`
          under `Platform.isMobile = true` against the real `bob-cli`-written
          `needs_you` Agent Note carrying `gate_id`; assert calm fallback headline,
          short gate prefix, direction to Telegram/SASE on desktop, zero uncaught
          errors, zero subprocesses, and unchanged gateway `audit.jsonl` line count
          (zero HTTP traffic).
     5. **`test_status_bar_and_filtered_dash_on_real_bob_notes`:**
        - Use real `bob-cli` to write fixture Agent Notes spanning `running`,
          `needs_you`, `failed`, `review`, `review_thin`, `held`, `accepted`, `dropped`,
          and a `next:` redo chain linked to open tasks in the fixture vault.
        - Run `bob-plugins` `status-bar-and-dash` against the real disk `.md` files:
          assert exact non-zero counts (`🤖`, `?`, `✕`, `✓`), `held` omitted from status
          bar, each status-bar button opens Agents Dash filtered to its exact expected
          row stems, and no `gh_*` keys appear.
        - Settle all active Agent Notes via real `bob-cli` (`accepted` / `dropped`) and
          re-run `status-bar-and-dash`: assert status bar hides completely
          (`visible: false`, `.bob-agents-status-hidden`, `aria-hidden="true"`).
     6. **`test_gateway_and_status_bar_inert_by_default`:**
        - With default config (`bob_sase.gateway.gate_id: false`,
          `agent_card.gateway_answers: false`, `agents_dash.status_bar: false`), run
          harvest on a real `needs_you` gate turn and run `bob-plugins` `inert-default`:
          assert zero `--gate-id` arguments passed to `bob`, zero `gate_id` frontmatter
          on the Agent Note, zero gateway HTTP requests, no gateway section rendered on
          the Agent Card, and hidden status bar.
   - Document the new `gateway` mode and env vars (`SASE_GATEWAY_BIN`,
     `BOB_PLUGINS_SOURCE`) in `tests/e2e/README.md`.
4. **Full five-repo verification & SHA inventory:**
   - Run in `sase-bob`:
     - `sase tool run check` (maintain `>= 90%` coverage; record clean-main pre-existing
       `#research_swarm` failures as `PROPOSED FOLLOW-UP:` if unchanged).
     - Full `just e2e` with `BOB_E2E_BIN`, `SASE_GATEWAY_BIN`, `BOB_PLUGINS_SOURCE`,
       `SASE_PYTHON_PATH`, `SASE_RUST_CORE_PATH` (and `BOB_E2E_RESEARCH_CAPTURE` if
       `chezmoi` is opened read-only) so both `test_real_sase_gateway.py` and the
       existing `e2e` suite pass.
   - Verify remaining repos at exact HEADs:
     - `bob-cli`: `cargo test --lib native::agents`, `cargo test --test cli agents`, and
       `just check` (recording any clean-HEAD pre-existing failures).
     - `sase-core`: confirm HEAD matches Phase 1 (re-run `sase tool run check` only if
       modified since Phase 1).
     - `bob-plugins`: confirm HEAD matches Phase 2 (re-run `npm run build:check`
       - `npm test` only if modified since Phase 2).
     - `sase`: confirm `sase-core-revision.txt` is at or past `sase-core` HEAD and
       `sase tool run check` is green.
   - Record the complete five-repo verified SHA and check-evidence table on the phase
     bead, verify zero `--epic-symbol` leftovers, and close the phase.

## Land agent

1. Verify all three phases (`core-question-items`, `plugins-wire-alignment`,
   `e2e-gateway-proofs`) closed `done` with zero `--epic-symbol` leftovers
   (`sase bead epic-symbols`).
2. Audit final HEADs across `sase-core`, `sase`, `bob-cli`, `sase-bob`, and
   `bob-plugins`, confirm `sase/sase-core-revision.txt` is past the landed `sase-core`
   commit, and confirm zero forbidden mutations (no global install, no
   `bob plugins sync`, no `chezmoi` edits, no service restarts, no `sase/memory/`
   edits).
3. Copy any `PROPOSED FOLLOW-UP:` notes from phases onto `sase-1yx.10.1.7` (do not
   create standalone task beads — Epic 5's land agent on `sase-1yx.10.1` owns follow-up
   triage for this epic), and record the consolidated verified five-repo SHA and
   check-evidence summary on `sase-1yx.10.1.7`.
4. Close only this child epic (closing it closes `sase-1yx.10.1.7` via delegated close).
   Never close `sase-1yx.10.1`, `sase-1yx.10`, or `sase-1yx`.

## Governing decisions

| Decision                                                           | How it shapes this plan                                                                                                                                    |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `decisions:rust-core-required`                                     | v3 `UserQuestion` payload extraction lives in `sase-core` (`crates/sase_core/src/notifications/mobile.rs`) with `sase-core-revision.txt` bumped in `sase`. |
| `decisions:gates-never-block`                                      | Inline card answers settle gates through `sase_gateway` without blocking or polling; continuation stays host-owned.                                        |
| `decisions:handoffs-end-through-host-completion`                   | Proofs verify harvest publishes and clears `gate_id` strictly from host-attested `HostCompletion`, with zero vault writes from Obsidian.                   |
| `decisions:global-install-is-human-only`                           | All installs, `bob plugins sync`, service restarts, and live config flips stay out of this epic (reserved for `rollout-5`).                                |
| `decisions:project-labels-never-keys`                              | Agent Card, Agents Dash, and status-bar proofs assert display names only and reject `gh_*` keys.                                                           |
| `decisions:guarded-recipes` and `decisions:check-full-is-explicit` | Guarded check suites run via `sase tool run check`; `just check-full` is never run here.                                                                   |
| `decisions:size-alias-effort-ladder`                               | Disjoint single-repo fixes (`small`/`medium`) run in parallel before the cross-repo live proof phase (`medium`).                                           |
| `decisions:helpers-return-roots-declare`                           | Only each phase's root agent submits final declarations.                                                                                                   |
