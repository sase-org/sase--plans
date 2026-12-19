---
tier: tale
title: Preserve Agent Card answer identity and finish the gateway proof landing
goal:
  Each button submits the intended option and only its own feedback, project keys stay
  out of the card, and the verified child epic and parent phase close.
size: medium
proposed_by: bbugyi200.athena.sase-1yx.10.1.7.1.land
proposed_with: codex/gpt-6.3-astra
bead: sase-1yx.10.1.7.1
status: done
---

- **PARENT:**
  [202612/epic5_prove.md](https://github.com/sase-org/sase--plans/blob/main/202612/epic5_prove.md)
- **BEAD:**
  [sase-1yx.10.1.7.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.10.1.7.1.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1yx.10.1.7.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.1.7.1.land.md)
- **COMMITS:**
  - [a850c3f](https://github.com/bobs-org/bob-plugins/commit/a850c3f42bee19bbce9def9434ef0ff03e693b95)
    — fix(agent-card): preserve exact gateway answer identity

# Preserve the clicked Agent Card answer and finish the gateway proof landing

Finish the landing of `sase-1yx.10.1.7.1` in this coding turn. The three phases are
done. The lander verified their commits and intervening changes, the pinned core, four
guarded check records and the 72-test E2E evidence. Only the Agent Card repairs below,
verification of the repaired bundle and closeout remain.

## Reproduce the failure

Stay in the SASE project. Use `/sase_repo` to open `gh:bobs-org/bob-plugins`,
`sase-bob`, `bob-cli`, `sase-core` and `plans`. Read each applicable AGENTS.md. Use
`/sase_memory_read` for `sase_beads.md`, `sase_artifacts.md` and the applicable
verification and Symvision notes. Read the audit on `sase-1yx.10.1.7.1` and
`sase-1yx.10.1.7` via `sase bead read` with a reason. Use `sase artifact read` for
`plan:202612/epic5_prove.md` and the lander's synthetic regression probe
`file:explicit:46086570eadd8a7f38cb9fe5`. Run the probe with Node and
`--require ./scripts/hermetic-bob-env.cjs` from bob-plugins after `npm ci`. The probe
uses the GW suite's shim and intercepts transport.

At bob-plugins `4bc50ed5`, the following cases fail against the built bundle.

- Given `[{id:"green",label:"Blue"},{id:null,label:"green"}]`, clicking the second
  button posts the first option's ID, index 0 and label Blue. Two labels with no IDs and
  a shared 128-character prefix also submit the first answer. SASE accepts both
  questions. The bridge uses the submitted label first.
- Selecting a required-feedback branch, typing a draft, canceling and selecting an
  optional-feedback branch sends the canceled text on the second branch.
- A question label containing `gh_org__repo` reaches button text and its DOM attribute.
  The current project-key filter covers the headline and detail only.

## Repair selection and feedback in bob-plugins

1. In `plugins/bob-ledger-tools/src/142o-agent-gateway-model.js` and
   `271m-plugin-agent-gateway.js`, give each rendered option an unambiguous association
   with its exact normalized object in the current view. A per-render index or
   button-to-option map works. Stop resolving clicks and confirmations by the first
   matching display ID. Reject stale or missing selections, including confirmation
   without a pending branch. Preserve original question index, option index, full wire
   label, nullable option ID, ordered gate option IDs, notification route, gate/version
   checks, and single-flight lock. Keep ordinary driver selectors working. Adjust
   `scripts/e2e-epic5-gateway-driver.cjs` if necessary so its button lookup cannot mask
   a collision.
2. Render distinguishable choices without leaking project keys in button text,
   attributes or feedback prompts. When safe, faithful presentation is impossible, use
   the existing SASE/Telegram fallback. Never infer a display name from a directory key
   or rewrite a wire value to match presentation.
3. Associate feedback only with the currently pending branch and live input. Discard the
   pending selection, textarea reference and text on cancel, branch change, refresh and
   close. Verify a valid confirmation still submits the selected branch and its own
   required text exactly once.
4. Add permanent modal tests in `scripts/test-ledger-tools-agent-gateway.cjs` using the
   built plugin, real button handlers and a captured POST. Cover both collisions, cancel
   then switch, switching without cancel, correct required confirmation, stale selection
   rejection and project-key handling. Assert exact wire fields and zero unintended
   requests. Keep each fragment at most 1,000 lines. Regenerate `main.js` with
   `npm run build`.

## Verify the repaired bundle

- In bob-plugins rerun the probe, the GW suite explicitly with the hermetic shim, bundle
  budget tests, `npm run build:check`, `npm run validate`, `npm test` and
  `BOB_CLI_DIR=<opened bob-cli> npm run docs:check`. The GW suite needs an explicit run
  even when the default suite passes.
- Recheck revisions against the lander's five-repo note. SASE `dc989f54ae` pins core
  `00d5085a`. The other verified heads are sase-bob `45d8a8aa`, bob-cli `472cc17f` and
  bob-plugins `4bc50ed5`. Inspect any later drift affecting the integration. Use the
  isolated gateway setup in `sase-bob/tests/e2e/README.md`. Supply real debug Bob, real
  sase_gateway, source SASE and its matching core, and the rebuilt plugin via
  `BOB_E2E_BIN`, `SASE_GATEWAY_BIN`, `SASE_PYTHON_PATH`, `SASE_RUST_CORE_PATH` and
  `BOB_PLUGINS_SOURCE`. Use the source `just install-venv` setup in sase-bob and account
  for `CARGO_TARGET_DIR`. Run `just e2e tests/e2e/test_real_sase_gateway.py` with six
  passes and no skips. Verify the round trips, five safety cases, credential scans,
  mobile fallback, filtered dashboard and hidden zero state, and inert defaults. Keep
  the broader green phase checks as evidence for unchanged sources. For any changed
  guarded repository run `sase tool run check` (`just check`). Never run
  `just check-full`.
- Use only synthetic vaults and private temporary SASE homes. No global install,
  `bob plugins sync`, live pairing, config change, service restart, chezmoi change or
  memory edit. The epic's rollout embargo overrides the plugin checkout's usual sync
  instruction. Keep credentials out of evidence. Shared behavior stays in Rust. This
  repair is confined to client presentation and selection. Governing decisions are
  `decisions:rust-core-required`, `decisions:project-labels-never-keys`,
  `decisions:gates-never-block`, `decisions:handoffs-end-through-host-completion`,
  `decisions:global-install-is-human-only`, `decisions:guarded-recipes`,
  `decisions:check-full-is-explicit`, `decisions:helpers-return-roots-declare` and
  `decisions:size-alias-effort-ladder`.

## Finish the landing in the same turn

1. Record the repaired source evidence and checks on `sase-1yx.10.1.7` for the rollout
   manifest. Use the verified base SHAs from the lander's note plus the repaired bundle
   digest or tested tree. The host creates the repair commit after this turn. Close now
   without waiting for its SHA, push or CI.
2. Confirm all three children remain closed done. Run
   `sase bead epic-symbols sase-1yx.10.1.7.1`. Resolve every entry by wiring,
   privatizing, removing dead code, or documenting a genuine non-test consumer. Re-key
   only for a verified still-open later consumer. Rerun until empty. Run
   `sase bead close sase-1yx.10.1.7.1 --note "<verification>"`, replacing the
   placeholder with the phase and drift audit, repaired selection and feedback proofs,
   checks, and all three triage outcomes. Phase .2 note 1 became `sase-20q` for the docs
   budget. Phase .3 note 1 became `sase-20r` for viewport timing. Phase .3 note 2 needs
   no task because `45d8a8aa` fixed the cache reset and all 72 E2Es passed. Never force
   a successful nested close. Fix any reported blocker before retrying.
3. Run `just symvision` after closing. Set only the frontmatter `status: done` in the
   opened plans repo's `202612/epic5_prove.md`. Confirm the parent link with
   `sase bead read sase-1yx.10.1.7.1 -r "Need the parent link"`. Recheck the five-repo
   proof against phase `sase-1yx.10.1.7`. If still open, run
   `sase bead close sase-1yx.10.1.7 --note "<verified exit proofs>"` with the actual
   evidence. If the phase already closed automatically, verify its resolution and record
   any missing evidence with `sase bead note`. Leave `sase-1yx.10.1` and its ancestors
   to their waiting agents. Finish via `/sase_final` for every edited checkout.
