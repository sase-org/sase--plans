---
tier: tale
title: Let an agent tag a bead's followers in a note
goal:
  An agent writes @final in a bead note. The follower named final has to read the change
  before finishing. The author sees who was tagged and when to expect a notice.
size: medium
decisions:
  follower_term:
    ask: Correct the glossary entry for Bead Follower, which says only people reach one?
    default: true
    memory:
      - glossary:bead-follower
    corrects:
      An agent that is told when people change a bead, without being assigned to it.
    answer: true
proposed_by: bbugyi200.apollo.sase-2bh--review
proposed_with: codex/gpt-6.3-astra
bead: sase-2bh
decided_by: reviewer
decided_via: tui
create_time: 2027-01-02 07:05:37
status: wip
---

- **BEAD:**
  [sase-2bh](https://github.com/sase-org/sase--beads/blob/main/pages/sase-2bh/README.md)

# Plan: Let an agent tag a bead's followers in a note

Task bead: `sase-2bh` (Bob task `sase.md#^agents-can-tag-each-other`).

## Problem

Bryan's guess is right. The owner hears other agents' notes. A session never has to read
its own changes. Followers hear people and nobody else (`role_must_read` in
`src/sase/bead/changes/session.py`).

That rule is deliberate. The
[study of bead followers](https://github.com/bugyi-life/dev--research/blob/main/202612/bead_followers/bead_followers__final.md)
chose it because waking eight agents for each other's notes is noise, and because it
leaks findings between researchers who should work alone. What is missing is a way to
say "this one is for you". A tag is that exception. Plain notes stay quiet.

The study belongs to another project. To read it, run
`sase artifact read -p dev research:202612/bead_followers/bead_followers__final.md "Check the rule for independent findings"`.

Typing a tag today fails or does nothing:

| Note text                     | Today                                                 |
| ----------------------------- | ----------------------------------------------------- |
| `"@final Equal dates need …"` | Refused: `file not found: final Equal dates need …`   |
| `"Hi @final, …"`              | Saved as plain text, and `final` never hears of it    |
| `"See @plan: …"`              | Skipped as an artifact citation of kind `plan`        |
| `"For @demo-7.opus: …"`       | Refused: `.opus` is an audio file that does not exist |

## What it will look like

The follower `demo-7.cdx` writes to another follower.

```text
$ sase bead note demo-7 "@final Equal dates need a second sort key."
Noted: demo-7 — Return JSON from the exporter
◈ final will see this after its next sase command.
```

The notice appears after the next `sase` command. Claude also checks after tool calls.

```text
◈ YOU WERE TAGGED · demo-7 (the bead you follow) · 1 unread change
  + note from demo-7.cdx, tagging you   18:12
  Read it before you continue:
    sase bead read demo-7 -r "Review bead changes"
```

After both reads, a person runs `sase bead show` on the agents' machine.

```text
NOTES (2)
  #2 · 2027-01-02 18:12 EST · 4m ago · demo-7.cdx → final · Read 18:13 · final: Read 18:14
     @final Equal dates need a second sort key.
```

`Read 18:13` is the owner's step, as today. An agent that reads a bead with followers
finds the syntax where the names are, as the last line of **FOLLOWERS**:

```text
  Tag one in a note to get its attention: sase bead note demo-7 "@final …"
```

## The rules

1. **Who can be tagged.** Use the name in **FOLLOWERS** (`@final`) or the full name
   (`@demo-7.final`). The current owner can be tagged too. Any agent may write the note.
   `@followers` tags every follower tracked on the writer's machine except the writer.
   The ledger is local. A saved contribution alone cannot identify a live recipient. Say
   when a name cannot be resolved here.
2. **What a tag does.** The tagged agent has to read the change. The same refusal,
   single extra turn and `observe` rule apply as for a person's note. A tag gives no
   other right and never stops a monitor. The note stays visible to everyone who reads
   the bead. Only the notice is targeted.
3. **What a tag does not do.** It never narrows who hears a note. A person's note still
   reaches everyone, and a tag in it only changes the tagged agent's notice. The owner
   still hears other writers' notes. Keep the existing stop rule for a person's
   cancellation (`decisions:canceled-bead-stops-agents`).
4. **Edits.** A text edit tells the agents the new text tags. Use it to fix a forgotten
   or misspelled tag. Removing a note tells the agents it had tagged. Neither operation
   cancels an earlier unread event.
5. **Plain text stays plain.** Tags in code spans, code fences, and after `@@` do not
   count. Email and citations stay literal. A word like `@large` or `@dataclass` counts
   only if it is an exact name on this bead.
6. **A tag is settled when the note is written.** The note stores who was tagged, so a
   later lookup never retargets it. A change in the launch baseline is already seen. A
   member waiting to start still has to read a tag that came after that baseline.

### The author always learns what happened

Show the result on stdout below the save confirmation. These are estimates. Only the
delivery steps show what happened. Give a warning for each missed tag even when another
tag worked.

| Case                                      | Reply                                                                                                   |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| One or two tagged                         | One `◈` line each, with the sentences that `sase bead note` already prints for people                   |
| The agent has ended                       | `◈ cdx has already finished and will not see this.`                                                     |
| Three or more                             | `◈ Tagged 4 agents: 2 will see this now, 1 when it starts, 1 has already finished.`                     |
| A likely typo                             | `⚠ No match for @finl on this machine. Did you mean @final?` Give the edit command for the saved note. |
| Empty group                               | `⚠ No other follower here was tagged.`                                                                 |
| Self only                                 | `⚠ You cannot tag yourself.`                                                                           |
| No follower tagged, and another is active | `No follower was tagged. If one needs this note, tag it with @final or @image.`                         |

Always report an unmatched `@<bead-id>.<name>`, an empty `@followers`, or a skipped
explicit name. Never warn about the writer's routine exclusion from a group. Suggest
close spellings of bare words (`difflib`, cutoff 0.8, ignoring case). Never tag a guess.
Keep other prose quiet. A warning does not reject the note. List up to four live
followers in launch order. Skip the hint when a warning already explains the miss. Keep
ordinary output on beads without followers.

A person gets today's replies plus any tag warnings. Say a tag failed without implying
that the normal notice to all readers was suppressed.

## Design choices

- **Inline `@name`, and no `--tag` option.** The CLI and Add note dialog can share the
  same syntax. The note shows who it was for.
- **Store the tagged agents on the note, like attachments.** Working them out again from
  the text would turn old notes into tags and would depend on which machine reads them.
  The stored value is the agent's session ID, which the change ledger already compares.
- **A note, not a message channel.** `decisions:live-bead-not-snapshot` rejected a
  separate channel because it splits the scope across two places, and it keeps note text
  out of the notice. Both still hold.
- **One rule.** Ignore host events and the reader's own changes first. People and
  bridges reach everyone. An agent reaches the owner and the sessions it tags.
- **No feature flag.** Older readers can open the store but cannot deliver tags. An old
  writer that reserializes a stream on merge can drop unknown fields. Update the
  machines that write, sync and read the store together. Do not promise delivery across
  mixed versions.

## Changes

Before editing, read `ace.md`, `tui.md`, `cli_rules.md`, `docs_writing.md`,
`symvision.md`, and `lint_and_test.md` with `/sase_memory_read`. Open `sase-core` with
`/sase_repo` and read its `AGENTS.md`.

### 1. `sase-core`: parse, store, and report tags

`decisions:rust-core-required` puts matching, storage and the read rule in Rust. Keep
old Rust entry points as wrappers so untagged callers need no changes. Use optional
fields. Keep the event and wire schema versions. Bump `READ_MODEL_REDUCER_VERSION` in
`bead/read_model/store.rs` so a cache built by an older reducer cannot hide tags.

- **Scan** (`note_attachment/scan.rs`). Give the `scan_note_attachment_refs` binding an
  optional `tag_names` argument and return `tags: [{name, span}]`. Check after the
  `@attachment:` case and before citations, quoted paths, and paths. Otherwise `@plan:`
  and `@demo-7.opus` never reach it. The token runs to the next space or quote, loses
  its trailing punctuation, and must then equal a name exactly. So `@final:`, `@final,`
  and `@final's` match, while `@final/notes.md` and `@plan:202701/x.md` stay a path and
  a citation. Use the same match for a leading tag in a CLI value. Emit a match only
  once. Keep it out of the bare-word file hints. Compose the text as written and never
  scan it again for tags. Composition collapses `@@` to `@`.
- **Store** `tagged: Vec<String>` on `BeadEventPayloadWire::NoteAppended` and on
  `BeadNoteWire`, and `tagged: Option<Vec<String>>` on `NoteEdited`, where `None` keeps
  the note's tags, as it does for attachments (`bead attachment publish` edits that
  way). Omit empty lists except on edits. There, omit only `None` and serialize `[]` to
  clear tags. Reject blank IDs, control characters and values over the signal's actor
  limit. Sort and deduplicate IDs before minting the event ID. Update both the staged
  note in `mutation/notes_update.rs` and replay in `events/reduction.rs`.
- **Bindings.** Add keyword-only `tagged=None` after `origin` on `bead_append_note` and
  `bead_note_edit`. Keep positional calls working. Adjust the signature assertion in
  `sase_core_py/src/beads/changes.rs` for those two bindings. Use `require_rust_binding`
  for the new resolver before calling extended signatures. A stale wheel must give
  update advice before any part of a batch is written.
- **Report.** Populate `BeadChangeWire.tagged` from the append, the resulting note on
  edit, or the note just before removal. Look up the note by ID. Only removal needs the
  old tags. Carry the edited note ID in the query result for delivery.
- **Signal.** Add `tagged` last on `BeadChangeSignalEventWire`. Normalize the IDs like
  the event writer. For otherwise identical events the tagged copy wins over a legacy
  copy in either order. Document the rule in `bead/change_ledger`. Keep note text out of
  signals and notices.

Leave `sase-core-revision.txt` alone. The host writes the new commit into it when one
declaration commits both repos.

### 2. Who can be tagged, and writing the note

- In `src/sase/bead/changes/tags.py`, gather the same names and tries as **FOLLOWERS**.
  Use `bead_readers()` and the current agent assignee. Exclude former owners. Reuse
  `first_try` and the turn order in `followers.py`. The ledger sorts by name. Take the
  latest try's exact `record.session_id`. Never invent a local ID for an agent on
  another machine. Recognize names from saved contributions without a record so the
  author learns that the agent finished.
- Pass these facts to a Rust resolver. Reserve `@followers` for the group. A full name
  wins over a short name. Show the full name when the short one would tag someone else.
  Skip ambiguous names and suggest the full names. Recognize the writer before excluding
  it, including its turns and retries. Also exclude the session the event will name as
  its agent author (`--author`). Never redirect a skipped name. Use the same spellings
  for display, scanning and replies.
- If tracking fails, log it and warn the writer that tags could not be resolved. Save
  otherwise valid notes. Distinguish a failed lookup from an empty roster. Skip the
  agent index when there are no readers to look up.
- `author_note_attachments` and `author_note_attachments_per_bead` take the accepted
  names and return `tagged` and the unmatched words beside the attachments. Use them in
  `sase bead note`, `note --edit`, `sase bead update --note`, `sase bead attach --note`,
  and the TUI's `_bead_note_store.py`. Pass `tagged` through `BeadProject` and the
  mutation facade. A text edit supplies the new list even when empty. An attachment-only
  edit omits it. On removal use the old note's recipients, excluding the remover. Only
  human and agent origins resolve new tags.
- **Leading tags.** Resolve the bead before `read_note_text_value`. Keep `@@`, a lone
  `@file` (even `@final`), and existing whole file paths with spaces. Otherwise a
  recognized first tag followed by prose starts a note. Reuse the same roster for
  authoring. If a whole file wins over a tag, tell the writer. Separate arguments like
  `@final "some text"` force prose. Scan file contents normally. Keep file errors, size
  and UTF-8 checks. On a missing file like `"@finl Equal dates …"`, suggest who can be
  tagged. On a lone tag with no file, show how to add text. If lookup failed, explain
  how to retry. Leave `read_at_path_value` alone.
- **Batch updates.** Scan once with the union of tag spellings across the resolved
  beads. Resolve each match separately per bead. A tag on one must never turn into an
  attachment on another. Name the bead in each reply, including misses. Keep one ingest
  per path and finish authoring before any field update.
- **Attach.** Scan only the prose for tags. Quote and escape generated file tokens in
  `_attach_token` so even `demo-7.opus` always attaches. Carry the prose tags and
  warnings through `_author_stdin_attach` too.
- **Close and +1.** Neither sends tags. Both call `read_note_text_value`. Keep their
  file and attachment handling. For an attempted tag, including a leading one, explain
  `Use sase bead note to tag an agent.` Never claim nobody was told.

### 3. Tell the tagged agent

- Carry `tagged` both ways in `bead_changes_facade.py` and `note_codec.py`. Default
  missing tags to empty on `BeadChange` and `BeadNote`. Match Rust's field order. Keep
  publishing all reportable changes on write and sync.
- In `bead/changes/unread.rs`, let an exact tagged session through the
  `must_read_origin` filter even with `other_agents=false`. Use the globalized session
  name from the member query in `session_bead_changes`. Keep the own-turn, host and seen
  filters. Keep all `event_ids`. Preserve both queries for all agents in
  `own_event_ids`. Otherwise a follower can mistake an ignored peer note for its own on
  takeover.
- Expose the same Rust rule through `must_read(session_id, role, change)` in
  `session.py`. Use it in `BeadChangeSession` (including missing-event fetches),
  `reminder.py`, `changes/followers.py` and `bead/followers.py`. In `_changed_after` use
  the saved contribution's agent ID. Preserve author exclusion. Keep the legacy
  `bead_followers()` API owner-only.
- The two standard-library checks that run before `sase.bead` is loaded need the same
  rule: `_has_unread_changes` in `main/bead_change_reminder.py` and `_has_new_changes`
  in `llm_provider/_claude_bead_change_hook.py`. Both already know the session ID. Treat
  a missing `tagged` key as empty. Keep Claude's extra check for already shown IDs.
- Respect an active finishing cutoff in reminders and final context too. During recovery
  a later tag must not look like another required read. Keep the normal handoff,
  prepared completion and single retry (`decisions:single-turn-agents`,
  `decisions:handoffs-end-through-host-completion`).
- `render.py`: the notices and change lines take the reader's session ID. They add
  `, tagging you` to an added or edited note and say
  `- note tagging you removed by demo-7.cdx` for a removed one. The heading is
  `YOU WERE TAGGED` when an unread change tags the reader, unless the bead was canceled.
  Pass the reader from `gates.py`, `reads.py`, `reminder.py` and
  `bead_change_recovery.py`. Carry it with `changes_since_read` on `ShowEntry` for
  `cli_show_batch_render.py` and in `bead_changes_context()` for
  `declaration_format.py`. With no reader, use neutral wording.

### 4. Tell the author and the audience

- Reply after saving. Use the actual recipients of this change. Keep the existing human
  replies. Return warnings through the TUI save result too. Include the note number in a
  repair command only when it still matches the saved note ID. For `@followers`, make
  clear the reply covers followers on this machine.
- Reuse `agent_outlook`, `_sentence` and `_summary` from `outlook.py`. Give them public
  names where needed. Use `the user` in replies to agents. The current summary omits
  finished agents. Count every tagged session once, including finished and unknown ones.
  A confirmed read or cutoff takes precedence over a guess from the agent's current
  state. If timing is unknown, say `◈ Tagged final. Delivery unknown.` Keep in-tree
  stores and unpublished writes free of promises about the next command.
- `bead_note_label` adds `→ final` after the author, or `→ final, image +2` beyond two.
  Pass the bead ID from the CLI and TUI. Shorten only known names and fall back to a
  printable ID. Keep rendering free of ledger and run lookups. Check the TUI's
  non-wrapping header. Put long recipient lists below it if needed.
- `delivery.py`: for an agent's note, name a single tagged follower
  (`final: Read 18:14`). For more, count them:
  `Read by 1 of 3 tagged · 1 finished before it`. Count the exact tagged tries even
  after a retry. Match the latest edit by note ID in `note_steps` and `_change_labels`.
  A timestamp alone can match another note. If the latest edit has no delivery step,
  never reuse the old one. Show no owner step for the owner's own note. Keep people's
  counts intact.
- `render_follower_lines` ends with the "Tag one in a note" line when an agent is
  looking and another taggable follower is still working or waiting. Use the first such
  name. Pass the viewer identity through the view. `viewer_follows` alone cannot tell a
  person from the owner or identify the writer's own row.
- `sase bead note -h`: say what `@<name>` and `@followers` do, next to what `@<path>`
  does.

`src/sase/bead/followers.py` is over the 700-line limit and `sase-2bi` is open to split
it. Keep the edit there to the few lines named above, and follow the new layout if the
split has landed.

### 5. Words

- `docs/reference/work-units/bead-changes.md`: a **Tagging an agent** section with the
  rules, the replies, and this advice: tag an agent when it needs the note for its own
  work, and not to share a finding early, because the members of a swarm are meant to
  reach theirs alone. Correct the owner and follower table, "What each one hears", and
  the delivery steps. Explain local discovery, sync and the need to update all
  participating machines.
- `bead-attachments.md`: the `@` box and its rule table, where a tag comes before a
  citation and a path. `bead-cli-inspection.md`: the follower line and the `tagged` key
  in `issue.notes`. `integration-apis.md`: a follower is now listed for an agent's note
  that tags it.
- Glossary, if `follower_term` is accepted. In `sase/memory/glossary/bead-follower.md`
  the first sentence becomes: "An agent that is told when people change a bead, or when
  another agent tags it in a note there, without being assigned to the bead." Republish
  with `sase memory init` through `/sase_memory_write`. `just fix` regenerates
  `docs/reference/glossary.md` and the CLI reference.

## Tests

- **Core.** Cover the scan cases above, code, fences, email, `@@`, punctuation, repeated
  tags and no roster. Keep old event bytes, IDs and untagged append goldens. Test
  positional `origin` and round-trip the new keywords. Compare cached writes, cache
  upgrade and replay through append, retag, preserve, clear and remove. Merge a tagged
  signal with an old copy in both orders. Check a legacy event with tag-like text, a
  merge that preserves the IDs and tags, and a stale binding that fails before a batch
  writes anything.
- **Hearing.** In `test_bead_changes_following.py`, a third agent tags one of two
  followers. Only that follower and the owner must read. Only the target sees
  `YOU WERE TAGGED`. Check the Rust query, notices, final context, refusal, full and
  JSON reads and delivery. A shown notice or compact read clears nothing. Test a plain
  agent note, a person's tagged note, a bridge, a host edit, a self-tag, a takeover and
  a cancellation. Retag from one follower to another, then remove the note. Check
  recipients separately for each event ID.
- **Timing.** Test a waiting member, a tag missing from the reader's clone, a monitor
  follow-up and prepared completion. The monitor keeps running. An ignored tag earns one
  recovery turn. Under `enforce` the follower still gets only a warning. A tag after the
  cutoff is too late.
- **Two machines.** Use separate ledgers. Sync a stored event with the target machine's
  exact session ID. Only the matching session there gets the tag notice. A same-named
  follower elsewhere stays quiet. Also test a writer with no local record for that name.
- **The fast checks** (`test_bead_change_reminder.py`,
  `test_claude_bead_change_hook.py`): tagged, tagged for someone else, and a signal
  without the key. Both still load neither the store nor Rust when quiet.
- **Writing**: `"@final text"` as one argument, unquoted words, `@demo-7.final`,
  `@followers` from the owner and from a follower, a follower named `opus`, an owner
  named `plan`, a retried follower, `-e`, `update --note` on two beads with different
  followers, and both file and stdin forms of `attach --note`. Test the TUI save path,
  `close --note` and `+1`. A broken ledger warns and still saves a valid note.
- **Files.** A file named `final` gives no attachment or file hint for `"@final text"`.
  Test `@final` alone, a file with spaces, a file containing tags, a missing file and a
  long leading-tag note. Mix a tag with `@./demo-7.opus`, a quoted path and
  `@attachment:` reuse. Check real bytes and one ingest across the batch. An attachment
  error leaves every bead unchanged.
- **Replies**: each row of the table, for a working, waiting, monitoring, asking, and
  finished follower. Include all finished, missing index, empty group, alias collision,
  `--author`, an in-tree store and a typo beside a good tag. Ordinary notes on beads
  without followers keep today's output.
- **Display**: labels for one, two, and four tagged agents, and the follower line for an
  agent, a person, and a bead where everyone has finished. Check edits at the same
  instant, a cleared tag, a removal and a retry after delivery. Give one note in
  `test_ace_png_snapshots_artifacts_beads_delivery.py` a tag and update that golden.

## Verification

1. In `sase-core`, run `sase tool run check`. Then run `just install-venv` in sase, so
   that its tests use the new core.
2. Run the tests above. Then run `just fix-tui-screenshots -- <selector>` for the one
   changed snapshot, and look at the image.
3. Use the newly built environment and the isolated stores from
   `bead_changes_test_helpers.py`. A temporary `SASE_HOME` alone does not redirect the
   bead store. Try one owner and two followers. Compare each row of the reply table in
   color and piped.
4. Run `just fix`, then `sase tool run check` (`decisions:guarded-recipes`). Do not run
   `just check-full` (`decisions:check-full-is-explicit`).

## Not included

- Tagging an agent that is not on the bead. An agent has one bead to read at a time, so
  such a tag could not be delivered. Leave the note on that agent's own bead instead,
  where its owner hears every note.
- Completing names in the TUI's Add note dialog.
- Stopping a tagged agent's monitor. `-i` stays for people.
- Notes written by integrations and by SASE itself. They go in without tags.

## Finish the bead

1. Record the return before closing. The host commits after the turn ends
   (`decisions:host-owned-completion`), so the evidence is a SASE reference.

   ```bash
   sase bead return sase-2bh -o done \
     -s 'Agents can tag a local bead follower with @name. The author sees who was tagged. The follower is asked to read the change before finishing.' \
     -v 'Update sase and start a swarm. Have the owner run sase bead note <id> "@<follower> hello". Check the reply and the notice. After the follower reads, check its read time in sase bead show <id> on that machine.' \
     -e 'plan:<approved-plan-path>'
   ```

2. Close it with `sase bead close sase-2bh --note "<what you verified>"`. If SASE says
   the bead changed, read it first.
