---
tier: tale
title: Telegram /capacity command
goal:
  Sending /capacity in Telegram gives one freshly scanned card per responding machine,
  showing how much agent capacity is free, what uses it, and what is queued. Use @all to
  ask every machine.
size: medium
decisions:
  all_tag_record:
    ask: Record that @all also takes /capacity, replacing the older two-command rule?
    default: true
    memory:
      - decisions:one-telegram-bot-per-machine
      - decisions:all-tag-read-only-commands
    corrects: "`@all` reaches every machine, for `/list` and `/usage` only."
    answer: true
proposed_by: bbugyi200.athena.sase-27r--review
proposed_with: codex/gpt-6.3-astra
bead: sase-27r
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 20:14:22
status: wip
---

- **BEAD:**
  [sase-27r](https://github.com/sase-org/sase--beads/blob/main/pages/sase-27r/README.md)

# Plan: Telegram `/capacity` command

Bead: `sase-27r`. The code change is in the linked repo `sase-telegram`. The sase repo
changes only if the memory decision above is accepted.

## What you get

`/capacity` answers with one message. This example shows the queue collapsed.

```text
🔋 Capacity · athena
🟢 2 units free — room for 2 more default-weight agents

██ ██ ██ ██ ██ ██ ░░ ░░
6 of 8 units in use · 11 queued

⚡ Using capacity · 4 claims
🎭 sase-27k.1.4 · opus@high · 2 units · 5h48m
🎭 dev-3m.1.6 · opus@high · 2 units · 2h53m
🪐 sase-286.1.1 · gemini-4-neon-xhigh · 1h25m
⚙️ sase-288--mon · verify monitor · 12m
+1 at zero weight: dev-44--mon

⏳ Queued · 11 (8 at budget 6, 3 at budget 5)
No queued agent fits its lower budget at the current load.
│ #1 🎭 sase-27s · budget 6 · 5h44m
│ #2 🎭 sase-27t · budget 6 · 5h27m
│ #3 🎭 sase-27u · budget 6 · 5h21m      ⌄ tap to expand

💤 Not running: 24 waiting to start

🕐 Checked 19:59:43
[ 🔄 Refresh ]
```

The group examples assume a new message with athena as the default machine. Replies and
taps still go to the original bot. Only the owner's messages and taps count.

| You send            | You get                                                             |
| ------------------- | ------------------------------------------------------------------- |
| `/capacity`         | This machine in private-chat mode, the default machine in the group |
| `@apollo /capacity` | Apollo's card, from Apollo's bot                                    |
| `@all /capacity`    | Each machine answers for itself when it receives the message        |
| `/capacity apollo`  | One line that says to send `@apollo /capacity`                      |

## Design choices

- **Same facts as everywhere else.** `sase agent load` and the TUI's capacity inspector
  already share one view model, `sase.core.runner_slots.capacity_view()`, with the
  verdict sentence, the rows, the blockers and the gauge geometry. The card renders that
  view and computes no capacity of its own, so it can't disagree with them. That keeps
  the change on the presentation side of `decisions:rust-core-required`.
- **Fresh on request.** Each new card and each Refresh tap takes one snapshot with
  `machine_capacity_report(force_rescan=True)`, as `sase agent load -r` does. This took
  about 1.7 s on athena. The card shows the time of that snapshot. Avoid
  `rescan_interval_seconds`, which sase 0.20.0 lacks.
- **Always one message.** Refresh edits the card in place, which only works while the
  card is a single message. The renderer therefore guarantees that it fits.
- **Local reporting.** Each bot reads its own machine's report, as
  `decisions:one-telegram-bot-per-machine` requires. Extend the explicit `@all` list by
  this one read-only command. Keep the existing routing and owner checks.
- **Only one button.** Killing agents stays in `/list`. Changing the limit is out of
  scope.

## 1. Renderer: `src/sase_telegram/capacity_format.py` (new)

A pure module like `usage_format.py`: no Telegram calls and no I/O. Entry point:

```python
def build_capacity_card(view: MachineCapacityView, *, machine: str, tzinfo: Any) -> str
```

It returns HTML of at most `agent_format.HTML_CHUNK_LIMIT` characters. Pass agent names
through `formatting.display_cl_name` and embedded names in verdict details and blockers
through `formatting.display_cl_names_in_text` (`decisions:project-labels-never-keys`).
Keep each field on one line and truncate before escaping every dynamic value with
`html_escape`. Format quantities like `sase agent load`, keeping fractional weights and
budgets without trailing `.0`. Separate sections with a blank line and omit empty ones.

1. **Title and verdict.** `🔋 <b>Capacity</b> · {machine}`, then a dot and
   `view.verdict.title` unchanged. Dots by `verdict.tone`: ok 🟢, tight 🟡, full 🟠,
   over 🔴, blocked ⛔, unknown ⚪ (also when `verdict` is `None`, with the text
   "Capacity is unknown"). Add `verdict.detail` in italics, except when the tone is ok,
   tight or full and agents are queued: then the detail only repeats the head of the
   queue.
2. **Gauge and totals.** Join `cell.char` for each cell from
   `capacity_gauge_cells(view, 29)`, right-strip the result and put it inside `<code>`.
   Omit an empty bar. Filled cells show units in use. Give the totals directly below,
   e.g. `6 of 8 units in use · 11 queued`, from `view.occupied`, `view.limit` and
   `len(view.queued)`. Use `nobody queued` for zero. Before the queue count, add
   `· free unknown` if `view.admission_blocked` (even if the known subtotal exceeds the
   limit). Otherwise, for an over-limit verdict, show the excess
   `view.occupied - view.limit`, e.g. `· 1 over`.
3. **Limit override.** When `view.limit_info` and its `override_source` are present, use
   the reported source, as in
   `⚠️ Limit 5 is a TUI override (19d old, no end) · config says 8`. Use ⚠️ when
   `override_long_lived` and 🎚️ otherwise. Show `override_expires_at` as a local date
   and time when set and omit the config part when `configured` is unknown.
4. **Needs attention**: `⚠️ <b>Needs attention</b>`, one line per member of
   `view.attention_groups` with its `reason_label`, then at most 3 lines of
   `view.diagnostics`, each cut to 200 characters.
5. **Using capacity.** Label the full count of `view.charged` rows as claims, e.g.
   `⚡ <b>Using capacity</b> · 4 claims`. Each claim gets one line of the form
   `{badge} <b>{name}</b> · {model} · {units} · {duration} · +{n} rider(s)`.
   - Use `provider_emoji_badge` from `sase.integrations.provider_badges` with
     `row.model.provider` when available, falling back to `•`.
   - The model is `compact_model_token(row.model).plain`. Leave it out when unknown. A
     row with a `role` (monitor or gate) shows ⚙️ and the role instead.
   - Show `row.charged_weight` with units only when it differs from 1. Count
     `row.rider_names` on the claim they share, only when present.
   - Use `format_capacity_duration` on `row.running_seconds` for claims and
     `row.waiting_seconds` for the queue.
   - With no rows: "Nothing is using capacity.", or "No known claims, so free capacity
     is unknown." when `admission_blocked`.
   - Close with `+{n} at zero weight: {names}` when `view.zero_weight` has rows, naming
     at most 3.
6. **Queued**: `⏳ <b>Queued</b> · {count}`, then the rows in one
   `<blockquote expandable>`, which Telegram folds to about three lines. A row is
   `#{queue_position} {badge} <b>{name}</b> · {why} · {waiting time}`.
   - Use `row.blocker` for `{why}` except when `row.tone == "capacity"` and
     `len(row.blockers) == 1`. The tone reflects only the first blocker and can hide a
     hold if used alone. For that single capacity blocker, show
     `needs {requested_weight}` when `row.requested_weight != 1` and
     `budget {admission_limit}` when `row.admission_limit != view.limit`. Omit `{why}`
     and its separator if neither applies.
   - Count effective `admission_limit` values different from `view.limit` across the
     full queue, highest first, e.g. `(8 at budget 6, 3 at budget 5)`. Omit the
     breakdown if no values differ. `view.queue_lanes` isn't in sase 0.20.0.
   - Explain the apparent contradiction of free units and a queue with the italic line
     "No queued agent fits its lower budget at the current load." Show it only for an
     `ok` or `tight` verdict when every queued row has that single capacity blocker and
     a budget below the limit. Check the full queue before shortening it.
7. **Not running**: `💤 Not running: 24 waiting to start · 1 waiting on a gate`, only
   counts, from `view.waiting_groups`. Never show `view.inactive_groups`.
8. **Footer**: `<i>🕐 Checked {HH:MM:SS}</i>` from `view.computed_at` in `tzinfo`.

When `view.accounting_unavailable` is set, show only sections 1, 2, 3 and 8.

**Fitting.** Use `sase.llm_provider.model_label.middle_truncate` at 40 display cells for
names and cap other free text at 200 characters. Try 20, 12, 8, 4, 2 and finally 0 rows
per list, including attention members. Measure the complete escaped HTML each time. Keep
full counts and end cut lists with `… +{n} more`. Hiding every row must never trigger
the empty-machine text or an empty blockquote.

Even at zero rows, three escaped diagnostics and a long budget breakdown can overflow.
If needed, render a compact summary with a bounded machine name, verdict title, totals,
omitted counts, any accounting warning and timestamp. Drop optional detail and
breakdowns. Check the final length against `HTML_CHUNK_LIMIT` and never slice HTML.

## 2. Handler: `src/sase_telegram/inbound_handlers/capacity_command.py` (new)

- Resolve the group with `load_group()`. For both commands and refreshes,
  `_capacity_card(group)` builds the report, calls `capacity_view(report)` and renders
  the HTML. Use `group.me.name` in a group (the tag you type) and `report.machine`
  otherwise. Call `sase.project_display_names.refresh_project_display_snapshot()` once
  before rendering so the long-lived receiver picks up renamed projects.
- `_handle_capacity_command(args, message=None)` sends the card with the Refresh button
  to `_message_chat_id(message) or credentials.get_chat_id()`. Use `parse_mode="HTML"`
  and the same Refresh keyboard for sends and edits.
  - In a group, an argument that names another machine (`group.machine_for_tag`, with an
    optional leading `@`) or `all` gets one line through `_send_group_reply` instead:
    `This is athena. Send <code>@apollo /capacity</code> for apollo.` or
    `Send <code>@all /capacity</code> for every machine.` Return before scanning. Ignore
    any other argument. The title says which machine the card describes.
  - Let command exceptions escape. `_dispatch_message` replies to the sender and the
    batch dispatcher logs the error.
- `_handle_capacity_callback(callback_query, choice)` handles
  `encode("capacity", "card", "refresh")`: build the card, edit the tapped message, and
  answer "Refreshed". Answer "Invalid capacity action" for another choice.
  - Resolve the tap with `_callback_chat_id(callback_query, None)` and
    `_callback_origin_message_id(callback_query, None)`. If either is missing, answer
    with an error and stop before scanning.
  - If building fails, log it, answer "Couldn't read capacity", and leave the old card
    alone.
  - Use `telegram_client.edit_message_text` (identical content counts as success). If
    the edit fails, log it and send the same HTML once to that chat. If that also fails,
    log and answer with an error. Use `_answer_callback` once per tap and report success
    only after delivery.
- `/usage` and this command need the same time zone helper. Move `_usage_timezone` to
  `inbound_handlers/common.py` as `_display_timezone` and use it in both.

## 3. Wiring

- `inbound_handlers/commands.py`: route `capacity` to
  `_handle_capacity_command(args, message=message)`, and add
  `("capacity", "Show free capacity, what uses it, and the queue")` to `_SLASH_COMMANDS`
  between `usage` and `update`. Don't add it to `_COMMANDS_THAT_ASK_WHEN_LATE`: it only
  reads, so a late one can run.
- `inbound_handlers/callbacks.py`: route the `capacity` action type next to `usage`.
  Pass `callback_query` and `cb.choice` and return immediately.
- `custom_commands.py`: add `capacity` to `RESERVED_COMMAND_NAMES`.
- `group.py`: add `/capacity` to `ALL_COMMANDS` and update rule 4 in the module
  docstring.
- In `inbound_handlers/group_messages.py`, keep the refusal derived from
  `sorted(ALL_COMMANDS)` with each example in `<code>`. Join the first items with commas
  and the last with "and" so it reads "Nothing ran. Only `@all /capacity`, `@all /list`
  and `@all /usage` go to every machine."
- `pyproject.toml`: raise `sase>=0.17.0` to `sase>=0.20.0`, the first release with the
  view and its model names. It is on PyPI, so the release floor check passes. Refresh
  `uv.lock` with `uv lock --upgrade-package sase --upgrade-package sase-core-rs`. With
  this floor the command needs no "installed sase is too old" branch.

## 4. Tests

- `tests/test_capacity_format.py`, with real `MachineCapacityView` objects varied
  through `dataclasses.replace`:
  - the whole card for a typical busy machine, compared as one string;
  - every tone, an idle machine, over the limit, blocked (including a known subtotal
    above the limit), and accounting unavailable;
  - the override line: with an end, without one, long-lived, and without a config value;
  - different claim and unit counts, fractional weights, a rider, a monitor, an unknown
    model and zero weight;
  - queue rows for each tone, fractional budgets and the lower-budget explanation. A
    capacity blocker followed by a hold must show both reasons. Even a hidden exception
    to the lower-budget rule must suppress the explanation;
  - hostile names and diagnostics are escaped and display names agree across sections;
  - 60 holders and 200 queued agents with long names, plus long diagnostics, still fit
    in `HTML_CHUNK_LIMIT` with balanced tags and correct `+{n} more` counts. Force the
    summary case with many distinct budgets and three 200-ampersand diagnostics.
- `tests/test_capacity_command.py` covers routing, menu order, the reserved name, group
  versus machine names, both pointer replies without a scan and an unknown argument.
  Route the actual button data through `_handle_callback`. Assert one forced scan per
  card or refresh, the original chat and message ID on edit, HTML mode and a working
  Refresh button after edit or fallback. Cover invalid choices, missing IDs, build
  failure preserving the card, edit failure with successful resend and failure of both
  delivery attempts. Check the callback answer on each path.
- Exercise the real report, view and gauge with
  `machine_capacity_report_from_records([], is_live, now=t, token="test", scanned_at=t, scan_current=True, limit=limit)`.
  Use a stub liveness predicate and a fixed `EffectiveRunnerLimitSnapshot` from
  `sase.config.runner_limit_override`. This skips the agent scan but reads config and
  the machine label, so keep the expected output independent of the host.
- `tests/test_group.py` and `tests/test_group_inbound.py` cover default, tagged and
  `@all /capacity` routing. Stub the report so each responding bot renders one local
  card without scanning. A late command runs immediately. Check that the default bot
  alone refuses unsupported `@all` requests and names all three commands in one line.

## 5. Docs in sase-telegram

- `README.md`: the built-in command list, a short paragraph after `/usage`, and the two
  new modules in the source tree.
- `docs/inbound.md`: the command list, the `@all` row, and a "Capacity" section after
  "Usage windows" that explains units, shared claims, budgets, the forced rescan and
  Refresh. Explain that filled cells show runner units in use here, while `/usage` fills
  its bars with the provider allowance remaining.
- `docs/group.md`: rule 4 of the table.
- `docs/architecture.md`: the callback list.

Leave `CHANGELOG.md` alone. The release tool writes it.

## 6. Memory (sase repo)

> [!decision] all_tag_record

The accepted record `one-telegram-bot-per-machine` says that `@all` takes `/list` and
`/usage` only, which this change makes false. Records aren't rewritten, so use
`/sase_memory_write` to:

- Add the record `decisions:all-tag-read-only-commands` to the web, with the keyword
  "The @all Tag Takes Read-Only Commands".
  - **Claim:** `@all` accepts only explicitly listed read-only built-ins. Today these
    are `/capacity`, `/list` and `/usage`. The default machine alone refuses other
    `@all` requests. The owner and reply rules still apply.
  - **Why:** comparing machines is what `@all` is for, and a command that only reads is
    safe to run everywhere, also late. Rejected: a fixed list of two commands, which
    needs a new record for each new one, and allowing every command, where one message
    could kill or update on all machines.
  - **Cost:** each new command needs a decision about whether it only reads, and an
    offline machine is silently missing from the answers.
  - **Reopens when:** a command that changes something is needed on all machines at
    once.
- In `one-telegram-bot-per-machine.md`, set `metadata.status` to `superseded-in-part`
  and `metadata.superseded_by` to `decisions:all-tag-read-only-commands`. Add a
  `[[decisions:all-tag-read-only-commands]]` back-link retiring only the two-command
  rule.
- Run `sase memory init`, then `just fix` to regenerate
  `docs/reference/design-decisions.md`.

## Verify and finish

1. Open `sase-telegram` and `sase-core` via `/sase_repo` in the implementation
   workspace. The plugin's check builds the linked core. Run `sase tool run check` in
   the plugin and, if changed, in sase (`decisions:guarded-recipes`,
   `decisions:check-full-is-explicit`).
2. Render a live card locally with `build_capacity_card` and compare the verdict,
   totals, holders and queue with `sase agent load -r`. If activity changes between
   scans, compare both renderings of the same report. Send nothing to Telegram and leave
   global installation to the human (`decisions:global-install-is-human-only`).
3. Record the return, then close the bead:

   ```bash
   sase bead return sase-27r -o done \
     -s 'Telegram /capacity shows free capacity, what uses it, and the queue; @all works too' \
     -v 'After /update, send /capacity, then @all /capacity, and tap Refresh on a card' \
     -e <commit SHA or SASE ref>
   sase bead close sase-27r --note "<what you verified>"
   ```
