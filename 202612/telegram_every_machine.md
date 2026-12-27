---
tier: epic
title: Telegram on every machine, one bot each in one group
goal: "Bryan can approve plans, read agent output, and launch agents on athena, apollo,
  and the Mac from one private Telegram group, where each machine speaks as its own bot
  and a message that starts with `@<machine>` runs on that machine.

  "
decisions:
  include_mac:
    ask:
      Should this epic also bring the Mac into the group, after apollo and athena work
      there?
    default: true
    why:
      The task asks for all three machines; the Mac goes last because it sends the least
    answer: true
  machine_label:
    ask: Should every notification also print the machine name in its text?
    default: false
    why: The bot's name and picture already mark every message, photo and PDF
    answer: false
  doctor:
    ask: Should this epic add a `sase telegram doctor` command now?
    default: false
    why:
      The startup check already catches the dangerous case, a token on the wrong machine
    answer: true
  record_decision:
    ask:
      Should "one Telegram bot per machine" be saved as a decision record in SASE
      memory?
    memory:
      - decisions
    default: false
    answer: true
phases:
  - id: setup
    title: Create apollo's bot and the group, test replies, start the apollo pilot
    depends_on: []
    size: medium
    description:
      "setup: walk Bryan through the bot and group, run the go/no-go reply test, then
      turn on apollo in its own private chat by configuration alone."
  - id: schema
    title: Accept telegram.group in the SASE config schema
    depends_on: []
    size: small
    description:
      "schema: add the telegram.group shape to the sase config schema, its tests, and
      the configuration reference."
  - id: routing
    title: Group config, routing rules, and the token check
    depends_on: []
    size: medium
    description:
      "routing: add the pure who-acts function, the group config loader, and the startup
      check that a token belongs to this machine; nothing changes until a group is
      configured."
  - id: inbound
    title: Route every incoming update to exactly one machine
    depends_on:
      - setup
      - routing
    size: medium
    description:
      "inbound: apply the rules to text, commands, photos, albums and button taps, check
      chat and sender separately, and react with eyes when a machine takes a message."
  - id: replies
    title: Reply boxes and copy buttons that stay on the right machine
    depends_on:
      - setup
      - routing
    size: medium
    description:
      "replies: open a reply box for feedback and custom answers, and start copied
      prompts with the machine's tag."
  - id: late
    title: Late launches, sleeping machines, and the group guide
    depends_on:
      - inbound
      - replies
    size: medium
    description:
      "late: ask before running a launch that arrives over 15 minutes late, say when a
      tagged machine is offline, add the three-machine end-to-end tests, and write the
      group guide."
  - id: switch
    title: Move apollo, then athena, into the group
    depends_on:
      - schema
      - late
    size: medium
    description:
      "switch: configure the group on apollo, confirm it on Bryan's phone, then move the
      list to the shared config so athena joins."
  - id: mac
    title: Bring the Mac into the group
    depends_on:
      - switch
    size: small
    description:
      "mac: create the Mac's bot with Bryan, mute its error reports in Telegram, and
      turn it on; skipped when include_mac is off."
proposed_by: bbugyi200.apollo.research.sase-25a.plan
proposed_with: claude/opus
parent_bead: sase-25a
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 20:51:38
status: wip
---

- **PROMPT:**
  [prompts/202612/telegram_every_machine.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/telegram_every_machine.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                 | Why                                                                                                      |
| ------------ | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/one_telegram_bot_per_machine/one_telegram_bot_per_machine__final.md][1] | The lead's report chose one bot per machine in a shared group and set the routing rules this plan builds |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/one_telegram_bot_per_machine/one_telegram_bot_per_machine__final.md

<!-- sase:links:end -->

# Telegram on every machine

## What you are approving

Athena, apollo and the Mac each get their own Telegram bot. All three bots sit in one
private group with you. Each machine runs the whole `sase-telegram` plugin: the receiver
and the sending job.

```text
 SASE · you, Athena, Apollo, Mac
 ─────────────────────────────────────────────────────────
 Apollo   📋 Plan Review · sase-2ab.plan
          Cache the project index            📎 plan.pdf
          [ ✅ Approve ]  [ Reject ]  [ Feedback ]

                 You   @apollo +sase fix the flaky gate test  👀

 Apollo   🚀 Launched · sase-2c1
          [ Fork ]  [ Wait ]  [ Kill ]  [ Retry ]

 Athena   ✅ research.sase-25a.final finished
```

- The bot's name and picture tell you which machine is speaking.
- 👀 means "this machine has your message".
- A message with no tag still goes to athena.

**This replaces your private chat with one bot.** That is the report's largest change to
your request. Telegram lets only one process read a bot, so one bot can't be read from
three machines. If you would rather keep one bot, reject this plan with that as
feedback, because it needs a different design.

**What you do by hand:** make a bot for apollo and later one for the Mac, make the
group, and put each token in a file. The `setup` and `mac` phases ask for these with a
checklist. Never paste a token into a prompt or an answer.

The design comes from
`research:202612/one_telegram_bot_per_machine/one_telegram_bot_per_machine__final.md`.
No existing decision record covers Telegram.
`decisions:handoffs-end-through-host-completion` and
`decisions:global-install-is-human-only` govern how the live phases below run.

## Who acts on a message

Every bot sees every message. Each machine applies these rules in order, and exactly one
acts.

| #   | You do this                                       | Who acts                                                      |
| --- | ------------------------------------------------- | ------------------------------------------------------------- |
| 1   | Tap a button                                      | The machine whose bot sent it                                 |
| 2   | Reply to a bot's message                          | That bot's machine, even if the reply starts with another tag |
| 3   | Start with `@apollo`, `@mac` or `@athena`         | That machine; the tag is removed first                        |
| 4   | Send `@all /list` or `@all /usage`                | Every machine answers for itself                              |
| 5   | Start with an unknown bare name, such as `@apolo` | Athena lists the valid names and launches nothing             |
| 6   | Anything else                                     | Athena, as today                                              |

Details the code must honour:

- **A hidden original means "not mine".** When you reply to apollo's bot, athena's bot
  may not be shown the original message. If an update has `message_thread_id` but no
  `reply_to_message`, the reply is for another bot, so this machine does nothing. The
  bot that was replied to always sees its own message.
- **A reply to your own message is an ordinary message.** Rules 3 to 6 apply.
- **A tag is a bare first word.** Match names without regard to case, and allow one
  trailing `,` or `:`. `@plan:…`, file paths and any later `@` stay in the prompt. The
  tag comes before a command: `@apollo /list`. `/show @tribe` keeps its meaning.
- **A bot's username is also a tag.** Telegram completes `@sase_apollo_bot` when you
  type `@`, so accept it like `@apollo`. `/list@sase_apollo_bot` works too.
- **A tag with nothing after it launches nothing.** That machine replies with a one-line
  example. A photo with only a tag as its caption is still a photo launch.
- **`@all` accepts only `/list` and `/usage`.** For anything else athena says so, and
  nothing runs.

## Where the code differs from the report

I checked the report against the code. These points change the work:

1. **`sase` does need a change.** The report says none. The schema's `telegram` section
   allows only `commands` (`src/sase/config/sase.schema.json:3997`,
   `additionalProperties: false`), so `telegram.group` needs a schema entry. That is the
   `schema` phase.
2. **The Mac has three names.** It is `mac` in the tag, `kellys_mbp` in SASE, and
   `kellys-macbook-pro` in Tailscale. The report's list has the first two. Finding out
   whether it is asleep needs the third, so entries get an optional `host`.
3. **The reply test needs one new bot, not two.** Athena's live bot can send the test
   message. Its receiver already refuses every chat but its own (`dispatch.py:41-57`),
   so the test can't launch anything.
4. **Some prompts can't open a reply box.** A Telegram message carries either buttons or
   a reply box. Gate input prompts have Skip and Cancel buttons, so they keep those and
   say "Reply to this message".
5. **A button tap carries no time.** The late check can cover messages only. A late tap
   is still safe, because the gate itself refuses an answer that is expired or already
   given.
6. **More buttons copy prompts than Fork, Wait and Retry.** The `replies` phase lists
   them all.

Three additions of mine, all small: bot usernames work as tags, old buttons in the
private chat keep working after the switch, and `setup` draws a matching picture for
each bot.

## Configuration

```yaml
# sase.yml, shared by all machines once the switch is done
telegram:
  group:
    chat_id: "-100…"
    owner_id: "8990449281" # the only account whose messages count
    default: athena
    machines:
      athena: { bot: sase_athena2_bot }
      apollo: { bot: sase_apollo_bot }
      mac: { bot: sase_mac_bot, machine_name: kellys_mbp, host: kellys-macbook-pro }
```

- `machine_name` is the SASE machine name and `host` the Tailscale name. Both default to
  the key.
- **No `group` section, or a machine that isn't listed, means today's private-chat
  behaviour, unchanged.** Reverting the config commit is the way back. This is a lasting
  setting, so it needs no feature flag, and the code phases can land one at a time
  without changing anything live.
- **A broken `group` section stops Telegram on that machine** with one SASE
  notification. It must not fall back to the private chat.
- Read it with project-local config excluded, as `custom_commands.py` does. A repository
  must not be able to redirect the chat.

## Phases

`setup`, `schema` and `routing` start together. `schema` and `routing` are inert until a
group is configured, so building them while you make the bot risks little. `inbound` and
`replies` wait for the test result.

All plugin work is in `sase-telegram`. The rules belong to this one transport, so they
stay in the plugin and out of `sase-core`. Every code phase runs `sase tool run check`
in the repository it changed.

### How the live phases run

`setup`, `switch` and `mac` change running machines.

- **Ask with `/sase_questions`; act through `/sase_gate`.** Edit the chezmoi source,
  then stage one gate whose commands apply it (`chezmoi update -a --force`, on the other
  machine over `ssh`) and restart what changed. The commit lands before the gate opens.
  The successor turn checks the result.
- **Restart both parts.** The scheduler reads routine changes only when it starts:
  `sase scheduler restart` and `sase service proc restart telegram_receiver`.
- **Never print a token**, in a command line, log, question or commit.
- Look at any file before moving it, and move it aside instead of deleting it.

### `setup`: bot, group, reply test, pilot

**1. Ask Bryan to do this,** in one question with the full checklist:

1. In BotFather, create a bot named "Apollo", such as `sase_apollo_bot`. Rename the
   existing bot's display name to "Athena".
2. In BotFather, turn **privacy mode off** for both bots, before adding them to the
   group.
3. Create a private group named "SASE" and add both bots. Set chat history for new
   members to visible, which makes it a supergroup. Leave **Topics off**: topics give
   every message a thread ID, which removes the safeguard above.
4. Send `/start` to the Apollo bot in its own chat, and "hi" in the group.
5. On apollo, save the token in `~/.sase/telegram_bot_token.new` with mode 600.

Attach three square pictures for the bots: a plain letter on blue for athena, orange for
apollo, green for the Mac, using the colours Bob already uses for each machine.

**2. Check the setup.** Call `getMe` with the new token and confirm that it is the new
bot and that `can_read_all_group_messages` is true. Read the group's ID, its type and
Bryan's user ID from the bot's updates. The type must be `supergroup`.

**3. Run the reply test. This decides whether the group can work.** Over `ssh`, athena's
bot sends one message with a button to the group. Bryan replies to it and taps the
button. Read apollo's updates.

- **Pass:** the reply shows `reply_to_message` or `message_thread_id`, and the button
  tap does not reach apollo's bot. Record the fields seen on the phase bead; `inbound`
  builds its test data from them.
- **Fail:** turn on Telegram's Bot-to-Bot Communication Mode for both bots and repeat.
  If it still fails, finish the pilot below, leave this phase open, and ask Bryan how to
  continue. The fallback is a private chat per machine. `inbound` and `replies` must not
  start.

**4. Start the pilot on apollo,** in its own private chat, in this order:

1. In the shared `sase.yml`, add two notification rules with `telegram: false`: the
   `tab: beads` rule moved from `sase_athena.yml`, and a new one for
   `sender: remote-attention`, so athena never repeats apollo's requests. Rules from
   both files are combined, so remove athena's copy.
2. Move the `telegram` routine from `sase_athena.yml` to `sase.yml` with its
   `tg_outbound` job `enabled: false`. Athena's and apollo's own files then turn on the
   job and the receiver, the way `bob_dispatch` works. Each keeps its own bot name and
   chat ID in `env` for now. Compare `sase config show` on athena before and after: only
   the shared rules may differ.
3. Correct the "do not enable" comments in the three machine files. The rule is one
   receiver per _bot_.
4. On apollo, move the old `~/.sase/telegram_bot_token` and
   `~/.sase/telegram/last_sent_ts` aside, then put the new token in place. The cursor
   dates from Sep 5 with hundreds of unread notices behind it. With no cursor, the
   plugin starts from now.
5. Create `~/.sase/telegram_is_enabled` on apollo. Apply the config and restart both
   parts on apollo, then on athena, whose routine moved files.

**Done when** Bryan approves or rejects a real apollo gate from apollo's private chat
and launches an agent there, and athena's chat behaves as before.

### `schema`: accept `telegram.group`

In `sase`, add `group` to the `telegram` schema: `chat_id`, `owner_id`, `default` and
`machines` are required, IDs are strings, and unknown keys are refused. Machine keys use
lowercase letters, digits and underscores, and `all` is reserved. Extend the config
schema tests with valid and invalid examples. Describe the section in
`docs/reference/config/integrations-behavior.md` and regenerate the reference. Do not
add a default `group`.

### `routing`: the rules, the config, the token check

Add `src/sase_telegram/group.py`:

- **`load_group()`** returns this machine's view of the group, or nothing when there is
  no group or the machine isn't listed. It raises a subclass of
  `TelegramCredentialError` for a broken section, so the existing one-notice handling
  applies. `default` must name a listed machine, and names, bot usernames and machine
  names must not collide.
- **`route()`** is a pure function. It takes the facts of one message (text or caption,
  who sent the replied-to message, whether a thread ID is present) and this machine. It
  returns mine, not mine, unknown name, or a refused `@all`, plus the text with the tag
  removed. It never calls Telegram.

Then connect the parts that don't handle messages:

- `credentials.get_chat_id()` returns the group's chat when there is one. Every handler
  already uses it.
- **Token check:** before the receiver polls or the sending job sends, `getMe` must
  return this machine's bot. On a mismatch, refuse to run and raise one SASE
  notification naming both bots. Remember a good result by the bot ID at the front of
  the token, so the five-second job doesn't call `getMe` each time. Warn once if privacy
  mode is still on.
- **Rate limit:** 18 messages per 60 seconds in a group, because Telegram allows 20 a
  minute. `SASE_TELEGRAM_RATE_LIMIT` still wins.
- **Command menu:** only the default machine registers it. The others clear theirs once.

**Tests:** for every kind of message in the table, run `route()` as all three machines
and check that exactly one acts, or all three for `@all`. Check that a hidden original
never acts anywhere but on the bot's own machine.

### `inbound`: one machine acts

- **Check chat and sender separately** (`dispatch.py:53,56`). In a group, both messages
  and taps need the group's chat ID and `owner_id`. Today's test compares the sender
  with the chat ID, so every group button would be refused and any member could launch
  agents.
- **Old private-chat buttons keep working.** Accept a tap from the owner's private chat
  with this bot. Answer a message there with one line pointing to the group, and run
  nothing.
- **Route before any handler runs.** Only the machine that acts may reply, including
  with an error. Remove the tag after code markers are rebuilt, because Telegram's
  formatting offsets count the tag.
- **Commands:** honour the bot name in `/list@bot` (`commands.py:175`).
- **Unreplied text never answers a prompt in a group** (`inbound.py:234`). It follows
  rules 3 to 6.
- **Albums:** the caption sits on one photo. Every machine stages the album with its
  routing facts, decides once the album is complete, and only the chosen one downloads
  it.
- **👀:** the acting machine reacts before it starts work. Try once, log a failure, and
  never delay or stop the message because of it.

**Tests:** feedback that starts with another machine's tag stays feedback. A stranger's
message or tap does nothing. An album goes to one machine whichever photo has the
caption.

### `replies`: reply boxes and copied prompts

- **Feedback and custom answers:** in a group, send a short prompt that opens Telegram's
  reply box (`ForceReply`). A reply to either that prompt or the original card completes
  the answer, and finishing one clears both. `clear_awaiting_feedback_by_prefix` stops
  at the first match today, so it needs changing.
- **Gate input prompts** keep their buttons and add "Reply to this message".
- **Copied prompts:** on every machine except the default, start the text with
  `@<machine> `: Fork, Wait and Retry (`agent_launch.py`), Redo and `/fork`
  (`agent_actions.py`), Fork on completions (`formatting.py`) and `/changes`
  (`macro_commands.py`). Leave question snippets and `/show` references alone. Measure
  the 256-character limit after adding the tag, and add it to stored prompts that are
  too long for a button.

> [!decision] machine_label
>
> Add the machine name to the first line of each notification in a group, at one place
> in the sending job. Replies to commands stay as they are.

The active phase `sase-259.1.5` also edits gate buttons in `formatting.py`. Rebase on it
if it lands first.

### `late`: late launches, sleeping machines, guide

- **Late launches ask first.** Telegram holds messages for up to 24 hours. In a group, a
  message over 15 minutes old that would launch an agent, or run `/kill`, `/update` or a
  custom command, gets a reply with its age and `[Launch now] [Discard]`. Store what is
  needed to run it, including photo file IDs. The first tap wins. Answers to prompts and
  the other built-in commands run right away.
- **Sleeping machines.** When you tag another machine, athena reads
  `tailscale status --json`. If that machine is offline, athena replies: "Mac is asleep.
  It will get this when it wakes, unless that takes more than 24 hours." Match on the
  first part of `DNSName`, because the Mac's `HostName` contains spaces and a curly
  apostrophe. Allow three seconds. If the check fails, say nothing.
- **End-to-end tests:** send the same updates through the real dispatcher as each of the
  three machines, with Telegram faked, and count what launches, replies and reacts.
- **Guide:** add `docs/group.md` with the setup checklist, the rules, the config and the
  way back. Update the README, `docs/inbound.md` and `docs/outbound.md`.

> [!decision] doctor
>
> Also add `sase telegram doctor`. It prints the bot and machine this token belongs to,
> whether the bot is in the group and can read messages, and the last update and send.
> It changes nothing. Read `cli_rules.md` first.

### `switch`: apollo, then athena

Start only when both machines run the landed `sase-telegram` and `sase`. All three
installs are editable checkouts, so this needs `sase update`, not a global reinstall.

1. **Apollo.** Put the full `telegram.group` section, with athena and apollo, in
   `sase_apollo.yml`, and apply it there. Bryan sends `@apollo /list` and
   `@apollo +sase …` in the group. Athena still ignores the group at this point.
2. **Athena.** First check where athena's token comes from. `~/.sase/telegram_bot_token`
   is missing there, so it probably comes from `pass`, which has hung on password
   prompts before. If so, include in the gate a command that writes the file with mode
   600 without printing it.
3. Move the section to the shared `sase.yml`, drop the bot name and chat ID from both
   machines' `env`, and apply it on athena, then apollo.
4. **Check on the phone,** with Bryan, one item at a time:
   - An untagged message launches on athena only. `@apollo` launches on apollo only.
   - A reply to an apollo card that starts with `@athena` stays feedback on apollo.
   - A plan can be approved on each machine, and its PDF arrives.
   - `@all /list` gets two answers. `@apolo hi` gets one list of names and launches
     nothing.
   - A photo with the caption `@apollo …` launches once, on apollo.
   - With athena's receiver stopped, apollo still approves, reports and launches. Start
     athena's again.

If a check fails, revert the config commit, apply it on both machines, and report what
happened.

### `mac`: the last machine

> [!decision] include_mac = no
>
> Change nothing and close this phase. The group works with two machines, and `@mac`
> stays an unknown name.

First ask Bryan whether the group is working well, and in the same question ask for the
Mac's bot: create it, turn privacy mode off, add it to the group, and save its token on
the Mac in `~/.sase/telegram_bot_token.new`. Then, while the Mac is awake:

1. Turn on its job and receiver in `sase_kellys_mbp.yml`, and add a rule there that
   keeps `tab: errors` out of Telegram. 45 of its 55 notices that weren't about beads
   were error reports.
2. Add the `mac` entry to the shared list and apply it on all three machines, so that
   they agree on the names.
3. Replace the Sep 3 token file, create `~/.sase/telegram_is_enabled`, and restart both
   parts.
4. Check `@mac /list`, one launch and one approval. Then let the Mac sleep, send
   `@mac /list`, and check that athena says it is asleep.

## Finishing

The land agent checks that the phases work together and that the checks in `switch`, and
in `mac` when included, were done on the phone.

> [!decision] record_decision
>
> Add a `decisions` record: each machine has its own Telegram bot in one shared group.
> Give the reasons, the cost, and what would reopen it, then republish memory.

**Before closing the child epic**, the land agent records the return on the sponsoring
bead:

```bash
sase bead return sase-25a -o done \
  -s "Athena, apollo and the Mac each run their own Telegram bot in one group; @<machine> picks who acts" \
  -v "In the SASE group, send '@apollo /list', approve an apollo plan, and launch '@apollo +sase ...'" \
  -e <this plan's ref or URL> \
  -e research:202612/one_telegram_bot_per_machine/one_telegram_bot_per_machine__final.md
```

Leave the Mac out of the summary if it was not included. After the child epic closes,
close `sase-25a` if it is still open.

## Not in this plan

- Reaching apollo through athena's machine link, and a "current machine" mode. The
  report rejects both.
- Problems the report found in the machine link. They already have beads: `sase-25b`
  (answers reported as applied too early), `sase-25c` (no warning before a credential
  expires) and `sase-1j3` (remote output). Repairing the expired link is one command for
  Bryan: `sase machine repair apollo`.
