---
tier: tale
title: Pair a SASE gateway in Obsidian with one paste
goal:
  Pairing a machine from Obsidian takes one paste of the `sase mobile gateway pair`
  output and Enter. There are no separate ID and code fields left to mix up.
size: small
proposed_by: bbugyi200.athena.sase-234--review
proposed_with: codex/gpt-6.3-astra
bead: sase-234
create_time: 2026-12-22 11:57:26
status: wip
---

- **BEAD:**
  [sase-234](https://github.com/sase-org/sase--beads/blob/main/pages/sase-234/README.md)

# Pair a SASE gateway in Obsidian with one paste

Bob task `sase-234` follows `sase-230`. Approval includes deploying just
`bob-ledger-tools` on athena after verification.

## What is wrong

`sase mobile gateway pair` prints the code first. Obsidian asks for the ID first. In the
video, Bryan pastes the values in printed order. The masked code field hides the
37-character ID, and the refusal just says "Pairing refused. Check the pairing ID and
code."

Apollo's gateway audit log confirms it. All five refused attempts on 2026-12-22, from
08:45 to 08:51 EST, sent a six-digit code as the pairing ID. At 09:28 EST, after the
first diagnosis explained the mix-up, pairing succeeded. Apollo answered a question from
Obsidian at 11:09 EST.

## What changes from the first plan

The only feedback was "Try again." The first plan kept both fields and intercepted
pastes. One box removes the ordering problem and accepts the output of the `sase`
version already on athena and apollo. All changes stay in `bob-plugins`.

## The new form

```text
Pair apollo gateway
Run “sase mobile gateway pair” on apollo, then paste everything it prints.
The bearer token stays on this device only — never in synced notes.

Gateway URL     https://…  (read-only, as today)
Pairing output  ┌──────────────────────────────┐
                │ Pairing code: 012345         │
                │ Pairing ID: pair_…           │
                │ Expires at: …                │
                └──────────────────────────────┘
                Pairing ID and code found. Press Enter to pair.
                                       [Pair] [Back]
```

The box also accepts the two bare values in either order, even pasted one at a time with
no space between them.

## Work in `bob-plugins`

Open the repository with `sase repo open gh:bobs-org/bob-plugins -r "<why>"`, read its
`AGENTS.md`, and run `npm ci` with Node 22. Edit the fragments in
`plugins/bob-ledger-tools/src/` and regenerate `main.js` with `npm run build`.

### Read the pasted text — `src/142o-agent-gateway-model.js`

Add a pure helper, `agentGatewayPairingFrom(text)`, that returns
`{ pairingId, code, message }`. Export it for tests in
`src/356d-exports-agent-gateway.js`.

1. Find `pair_` followed by exactly 32 lowercase hex characters. Treat six adjacent
   trailing digits as the code. Reject other extra hex digits. Replace each ID with a
   space so digits inside it cannot count as a code.
2. Collect runs of exactly six digits in the remaining text. Keep leading zeros. Use
   digit boundaries so `012345pair_…` works. The expiry time has no six-digit run.
3. Count distinct IDs and codes. Return both as strings only for one of each. Otherwise
   return two empty strings and the matching hint.

`message` is the line under the box. It never contains the ID or the code.

| Found                             | Message                                                          |
| --------------------------------- | ---------------------------------------------------------------- |
| Empty or whitespace               | none                                                             |
| One ID, one code                  | Pairing ID and code found. Press Enter to pair.                  |
| ID only                           | Pairing ID found. The six-digit code is missing.                 |
| Code only                         | Code found. The pairing ID (pair_…) is missing.                 |
| Neither                           | No pairing ID or code here. Paste everything the command prints. |
| More than one distinct ID or code | Found multiple IDs or codes. Paste only the newest output.       |

### Replace the two fields — `src/271n-plugin-agent-gateway-pair.js`

Follow the feedback modal in `src/271l-plugin-agent-card.js`.

- Replace both inputs with a three-row `textarea` labelled "Pairing output". Mark its
  creation with `// bob-text: literal gateway pairing output`. Turn off autocomplete,
  autocapitalize and spellcheck. The visible code works once and expires in five
  minutes.
- Keep a named machine's URL read-only and focus the box. Otherwise focus the editable
  URL.
- Update **Pair** and the `aria-live="polite"` hint on opening, on `input` in either
  field and when a request starts or ends. Show the helper's message unless a complete
  pair needs a valid URL ("Enter a valid gateway URL.") or a request is running
  ("Pairing…").
- Disable **Pair** unless both values are present, `agentGatewayNormalizeUrl` accepts
  the URL and no request is pending. Recheck on submission. Pasting never submits.
- Plain Enter in either field submits once when **Pair** is enabled. Use
  `agentCardPlainKey` and exclude Shift. Prevent the newline and stop propagation on
  submit. Preserve Shift+Enter, composition and the dialog's close keys (`bob-cli`
  decision `decisions:q-and-ctrl-bracket-mirror-esc`).
- On failure, focus the box and select its contents for replacement. Clear it on Back,
  success or close. Remove listeners on close and avoid duplicate handlers on reopening.

### Say what to do after a refusal — `src/271m-plugin-agent-gateway.js`

The gateway consumes a matching ID even with a wrong code. In `agentGatewayPairFinish`,
use `body.code` to distinguish the two HTTP 400 responses.

| Response                                        | Notice                |
| ----------------------------------------------- | --------------------- |
| `pairing_expired`                               | Pairing code expired. |
| `pairing_rejected`, HTTP 401 or 403             | Pairing refused.      |
| Either existing "Try a fresh pairing code" case | Pairing failed.       |

Append "Run “sase mobile gateway pair” again on apollo and paste the new output."
Substitute the target's `host` for "apollo", falling back to "the gateway's machine".
Keep connection and storage notices, the request body and stored credentials unchanged.

### Styles, docs and version

- In `styles.css`, use the existing pairing classes and Obsidian variables for the
  full-width monospace box and hint. Correct the masked-code comment.
- In `docs/agent-chips.md`, explain how to paste the command's whole output and press
  Enter.
- Bump the `bob-ledger-tools` minor version from what is current on the branch, then run
  `npm run docs:gen`.

### Tests — `scripts/test-ledger-tools-agent-gateway.cjs`

- Add this file to the `test:unit` list in `package.json`. `npm test` skips it today.
  Its 18 tests pass and take under a second.
- Check values and hints for three-line output, CRLF, flattened lines, both bare orders
  with and without a space, leading zeros, repeats, blank and unrelated text, either
  value alone, six digits inside an ID, an overlong ID, seven digits and conflicting IDs
  or codes.
- In `GW-pair-15`, paste the full output and press Enter. Also replay the video by
  pasting the code then the ID and clicking **Pair**. Check the apollo URL and exact
  `pairing_id` and `code` on the fake transport. Keep the per-machine checks.
- Without a named machine, paste first, then edit, clear and correct the URL. Check the
  hint and button after each change and submit from the URL field.
- Expect no request on paste, invalid input, Shift+Enter or composition, and only one
  while pending. Check cleanup on Back, success and close. After refusal, verify
  selection, paste a replacement and press Enter. Only the new pair goes out.
- In `GW-pair-6` check the notices with and without a host, including 401/403. Keep
  codes and tokens out of notices, attributes and hints.

## Checks

After building, run the three checks in parallel from `bob-plugins`. Export
`BOB_CLI_DIR` with the path from
`sase repo open gh:bobs-org/bob-cli -r "Run the plugin docs check"`. Then run the
Obsidian smoke test in its scratch vault.

```bash
npm test
npm run validate
npm run docs:check
reports=$(mktemp -d)
xvfb-run -a npm run smoke:obsidian -- --report "$reports/before.json"
```

Start a throwaway gateway with `umask 077`, `--bind 127.0.0.1:<port>` on a spare port
and `--sase-home <temporary-root>`. Run
`sase mobile gateway pair -b 127.0.0.1 -p <port> --state-dir <temporary-root>` against
it. Pass stdout through `agentGatewayPairingFrom` and `agentGatewayPairFinish` with a
loopback transport and in-memory storage. Verify a token was stored without printing
secrets. Stop the gateway and remove its temporary root.

## Deploy

From `bob-plugins` on athena, preview the required sync.

```bash
bob plugins sync --repo "$PWD" --no-pull -p bob-ledger-tools --dry-run
```

Proceed only if the preview is limited to `bob-ledger-tools`. Even with `-p`, sync can
remove retired plugins.

```bash
bob plugins sync --repo "$PWD" --no-pull -p bob-ledger-tools
xvfb-run -a npm run smoke:obsidian -- \
  --deployed-vault "${BOB_DIR:-$HOME/bob}" --report "$reports/after.json"
```

Follow "When sync refuses an overwrite" in `docs/develop/deployment.md`. Never pass
`-F`. The post-sync check reads all plugin versions and runs Obsidian in isolation.
Report any refusal, skipped check or failure, including unrelated drift. Leave other
plugins alone.

## Limits

- Never edit notes in Bryan's vault, and never pair or clear a real device.
- Do not restart the gateways or install `sase` globally
  (`decisions:global-install-is-human-only`).
- Leave the gateway protocol and `sase-core` unchanged. The gateway still decides
  whether a pairing is valid (`decisions:rust-core-required`).
- The `sase-233` return reports that the pairing command works again on athena.
  `sase-231` covers codes in the gateway's audit log.

## Closing the bead

After verification and deployment, record the return before closing. The host lands the
change after the coding turn (`decisions:host-owned-completion`).

```bash
sase bead return sase-234 -o done \
  -s 'Pairing a gateway in Obsidian is now one paste of the command output, then Enter' \
  -v 'On the Mac run bob plugins sync -p bob-ledger-tools and reload Obsidian. Run sase mobile gateway pair on apollo, choose Pair again for apollo, paste all of the output and press Enter.' \
  -e "<approved plan ref>"
sase bead close sase-234 --note "<what you verified>"
```
