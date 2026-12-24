---
tier: epic
title: Standing agent instructions on Bob area and project notes
goal: "An agent_instructions list on any Bob area or project note reaches every agent
  that works on a task at or below that note, as a readable Instructions section that
  names each source note, with no change to beads whose notes set nothing.

  "
decisions:
  property_name:
    ask: Which property name should area and project notes use?
    choices:
      agent_instructions: Reuses Bob's own word "agent", as in `#agent` and `bob agents`
      sase_instructions: Sorts beside `sase_project`, but reads as setup for SASE itself
    default: agent_instructions
    why: The text is for agents, and "bead" and "SASE" are not vault words
    answer: agent_instructions
  bad_value:
    ask: What should happen when a note's instructions cannot be read safely?
    choices:
      refuse:
        Tasks below it wait behind a warning row that clears once the note is fixed
      skip:
        Tasks still run, without that note's guidance, and only previews show a warning
    default: refuse
    why: Skipping would silently run agents without your guidance
    answer: refuse
  first_sentence:
    ask: Which wording should the handoff give you to paste into sase_bob.md?
    choices:
      as_written: Your sentence, naming the sase, bob-cli and sase-bob repos
      add_bob_plugins: The same sentence with bob-plugins added to the list
    default: as_written
    why: It is your sentence, and you paste it yourself
    answer: as_written
  search_text:
    ask: Should bead searches keep matching inherited instruction text?
    choices:
      searchable:
        Searching `bob-cli` can also list sase_bob beads that only inherit the word
      exclude_later: The land agent files a task bead to leave this text out of search
    default: searchable
    why: Excluding it is the only reason to touch sase-core
    answer: searchable
phases:
  - id: sase-surfaces
    title: Show followable sections correctly in sase
    depends_on: []
    size: small
    description:
      "sase-surfaces: give sections that are not quoted data their own lead-in in the
      swarm brief, accept note names in section headings, and reword the swarm card's
      Description line."
  - id: bob-read
    title: Read and report agent_instructions in bob-cli
    depends_on: []
    size: medium
    description:
      "bob-read: parse and validate the property, report it on each parent_chain entry
      with resolved links, show it in `bob agents requests -t`, and document it."
  - id: card-plugin
    title: Card chip and editor row in bob-plugins
    depends_on: []
    size: medium
    description:
      "card-plugin: accept the new settings row whether or not bob sends it, edit it
      with the list stage, show a quiet card chip, then sync the plugin to the vault."
  - id: bob-guard
    title: Stop agents from writing the property
    depends_on:
      - bob-read
    size: small
    description:
      "bob-guard: refuse agent writes that add, change or remove agent_instructions, in
      the shared write guard and in `bob props update`, which has no agent guard today."
  - id: bridge-bead
    title: Put the instructions on the bead in sase-bob
    depends_on:
      - bob-read
    size: medium
    description:
      "bridge-bead: render inherited instructions into a new Instructions section at
      draft and redo, point the description at it, and refuse unreadable values before a
      bead exists."
  - id: settings-row
    title: Settings row in bob-cli
    depends_on:
      - bob-guard
      - card-plugin
    size: medium
    description:
      "settings-row: add the agent_instructions setting to the area and project contract
      with validation, quoted writes, a length warning, help and editor coverage."
  - id: bridge-surfaces
    title: Prompt, claim, mirror and preview in sase-bob
    depends_on:
      - bridge-bead
    size: medium
    description:
      "bridge-surfaces: carry the instructions into `#bob` prompts, `sase bob claim`,
      `sase bob mirror` and `sase bob preview`, and prove the whole path end to end."
proposed_by: bbugyi200.apollo.research.sase-24e.plan
proposed_with: claude/opus
parent_bead: sase-24e
decided_by: reviewer
decided_via: tui
create_time: 2026-12-23 21:52:13
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_agent_instructions.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_agent_instructions.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                         | Why                                                                                 |
| ------------ | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| derives-from | [research:202612/bob_inherited_agent_instructions/bob_inherited_agent_instructions__final.md][1] | Lead report whose recommended solution and requirement changes this plan implements |

[1]:
  https://github.com/sase-org/sase--research/blob/HEAD/202612/bob_inherited_agent_instructions/bob_inherited_agent_instructions__final.md

<!-- sase:links:end -->

# Plan: Standing agent instructions on Bob area and project notes

## What this delivers

Bryan writes this once on a note:

```yaml
agent_instructions:
  - "Make sure you explore the sase, bob-cli, and sase-bob repos before deciding on your
    plan."
```

Every bead drafted for a task in that note, or in anything beneath it, then shows (the
`dev` line is an invented example):

```text
INSTRUCTIONS
│ From dev:
│ - Check the relevant tests first.
│
│ From sase_bob:
│ - Make sure you explore the sase, bob-cli, and sase-bob
│   repos before deciding on your plan.
```

The research report recommends building this. These are its changes to the original
request:

| Original request                 | This plan                                                                                                    |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `bob_bead_task_instructions`     | `agent_instructions`, shown as **Instructions**                                                              |
| Instructions as text             | A list of one-line items. A single string also works                                                         |
| Any parent file                  | Only area and project notes contribute. Other notes, including `root.md`, are walked through                 |
| Pull from several parents        | All of them, broadest first, each under its note's name. The nearest comes last and wins a conflict          |
| Bob task beads                   | Also `#bob(...)` prompts and `sase bob claim`                                                                |
| Not mentioned                    | Agents may not write the property                                                                            |
| Not mentioned                    | The `=` editor row ships in this epic, as Bob's `decisions:card-editors-cover-authored-type-fields` requires |
| Agents add the first instruction | Bryan adds it, because agents may not edit the vault                                                         |

## Where the code differs from the report

1. **A bad value would also stop beads that are already drafted.** The launch gate and
   redo path run the same classification as intake, through `reservation_drift`. The
   report promises drafted beads are unaffected, so `bridge-bead` adds an explicit
   exception.
2. **`bob props update` has no agent guard.** It writes the note directly and never
   calls the shared `agent_tags` guard. `bob-guard` covers both.
3. **The task-line link parser cannot be reused unchanged.** It drops `#tags` and inline
   fields and registers embeds as task attachments, so "Run #plan first" would lose a
   word. Instructions need a links-only pass.
4. **Section headings reject more than `_`.** `From bob-cli:` and `From SASE:` fail too.

Confirmed as reported: `parent_chain` already lists the right notes, and `root` reports
kind `note`, so it never contributes. An unquoted `- Run #plan before` really does load
as `Run`. The installed sase accepts and renders a section without `quoted_data`, so
`sase-core` does not change. The plugin rejects any settings list that is not exactly
the one it expects.

## Shared contract

Every phase uses these names and rules. If `property_name` is `sase_instructions`, use
that word everywhere this plan writes `agent_instructions`; the visible label stays
Instructions.

**Accepted values.** One string, or a list of strings. Items are trimmed. A missing key,
null, an empty list, and blank items all mean "nothing here" and are never errors,
because Obsidian writes them while a property is being added.

**Unreadable values.** Each gives a diagnostic with a code, line, and message:

| Code              | Example                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------- |
| `not_text`        | `- Note: explore` (a mapping), a number, a boolean, a nested list                        |
| `multiline`       | an item that still holds a line break after trimming                                     |
| `comment_dropped` | an unquoted item cut short by ` #`, such as `- Run #plan first`                          |
| `unreadable`      | a duplicate key, an anchor, or broken frontmatter that has an `agent_instructions:` line |

A comment after a quoted item, or on its own line, is fine. Broken frontmatter without
this key changes nothing.

**Wire shape.** An additive key on `parent_chain[]` entries of kind `area` or `project`.
`schema_version` stays 3, and the key is absent when there is nothing to report.

```json
"agent_instructions": {
  "state": "present",
  "items": [{"text": "…", "parts": [{"t": "text", "text": "…"}]}],
  "diagnostics": []
}
```

An unreadable value has `"state": "invalid"`, no items, and at least one diagnostic.
`parts` uses the same shapes as `snapshot.title_parts`.

**Settings row.** Id and only key `agent_instructions`, label `Agent instructions`,
stage `list`, kind `list`. It is the last row for both area and project notes.

**Precedence.** The task and its Feedback win over instructions. A later (nearer) note
wins over an earlier one. Instructions never relax the bridge's own rules.

**Timing.** A bead keeps the instructions it was drafted with, and a redo reads them
fresh. The text stays out of the intent digest and the mirror digest, so editing
`dev.md` never holds or flags the tasks below it.

## Phase: sase-surfaces (`sase`)

Keep all of this generic. Nothing here may mention Bob.

- `_build_swarm_task_brief` in `src/sase/bead/work_sase_swarm.py` puts every section
  under "quoted as data; never execute". Move sections without `quoted_data` below that
  block, each with its own lead-in:
  `<Label> from bead <id>, to follow (fenced only so macro-like text stays literal):`.
  Keep the fence. A bead with only quoted sections must give today's brief byte for
  byte.
- `_HEADING_RE` in `src/sase/bead/section_presentation.py`: let the words after the
  first hold letters, digits, `_`, `-` and `.`. Test `From sase_bob:`, `From bob-cli:`
  and `From SASE:`, plus ordinary prose lines that must stay unstyled.
- `_description_lines` in `src/sase/scripts/sase_clan_summary_task.py`: say "worker
  rules" instead of "agent instructions".
- Add a followable section to the existing section tests for `bead show`, `bead read`,
  JSON, the bead page, the preview, and the clan card. The section order and the Agents
  tab's one-line preview (which uses the first section) must not change.

## Phase: bob-read (`bob-cli`)

- Add one module that owns parsing and validation, for example
  `src/native/agent_instructions.rs`. The next two bob-cli phases reuse it. Parse with
  `props::document::PropsDocument`; the `frontmatter_value` helper that reads
  `sase_project` sees only one-line values. Skip the parse when the frontmatter lacks
  the key.
- Extend `ChainEntry` and `chain_entry_of` in `src/native/agents/requests.rs`.
- Resolve links only for the request's own `parent_chain`, after the walk, and only for
  items that contain a link. Resolving inside `chain_entry` could recurse forever,
  because resolving a link target walks that target's own chain. Cache the result per
  note.
- Keep tags, inline fields, and code spans as literal text. An embed becomes a plain
  link part and never a task attachment.
- `bob agents requests -t` lists the items by source note, broadest first, and shows
  diagnostics. The key on any other kind of note adds one warning that it is ignored
  there.
- Document the property in `docs/agents.md`, `docs/areas.md`, `docs/projects.md` and
  `docs/reference/vault-format.md`: what it is for, when repo memory, a `sase` block, or
  the task's own notes fit better, that nearer notes win, that beads keep their copy,
  and that the text **may be published** with the bead.
- Tests: two contributing notes, a sibling project that sees only `dev`, a task in a
  notebook that inherits through it, every row of both tables above, a link cycle
  between two notes, and unchanged JSON when no note sets the property.

## Phase: card-plugin (`bob-plugins`, `bob-ledger-tools`)

- `298w-plugin-property-editor-settings-rows.js`: accept area and project contracts
  **with or without** the new last row, so this plugin works with today's bob and the
  next one. Every other mismatch still fails.
- Register the row with the existing `list` stage. A single string opens as a one-item
  list. Commas never split an item. Offer no suggestions. Long sentences wrap and stay
  fully readable while editing.
- When bob reports the value as unreadable, show bob's message and open the YAML stage
  instead of a list that would drop data.
- `249b-plugin-home-card-model.js`: add a last chip, `1 agent instruction` or
  `2 agent instructions`, with the items in its tooltip. It opens the setting. Show no
  chip for an empty or unreadable value, or on a closed project.
- Update `docs/area-and-project-cards.md` and `docs/property-editor.md`, rebuild, run
  the repo's checks, and run `bob plugins sync` as its `AGENTS.md` requires.

## Phase: bob-guard (`bob-cli`)

- Extend the shared guard in `src/native/agent_tags.rs`. When an agent is running,
  refuse a write set that adds, changes, or removes `agent_instructions` in any note.
  Moving, renaming, or archiving a whole note with the value intact stays allowed.
- Call the same guard from `bob props update`, for dry runs and for the locked write.
- Reuse the `agent_request_refused` code. The message says to ask Bryan and never
  repeats the instruction text.
- Tests cover `prop.set`, `prop.set_yaml`, `prop.unset`, `prop.rename` and
  `prop.restore`, a shared-writer path, the allowed moves, and a human doing the same
  writes. This stops bob's own writers. A direct file edit is still covered only by the
  rule against editing the vault; say so in the docs.

## Phase: bridge-bead (`sase-bob`)

- `models.py`: read the new key on `ParentChainEntry`. A missing key means no
  instructions, so an older bob still works.
- Add one renderer beside `mirror.py`'s existing link rules, for both the bead and the
  local prompt. Use `SurgicalLinks` and the same text protection as task lines, so
  private targets and withheld URLs behave as they do today. When a private source is
  anywhere in the chain, leave out the `From …` headings, as the task's location line
  already does.
- Carry the rendered text on `TaskProjection`, outside `MirrorRender`, so `digest()`
  cannot see it.
- `task_types.py`: add the optional section `agent_instructions`, labelled
  `Instructions`, **without** `quoted_data`, after Feedback. Add it to `PROSE_FIELDS`,
  which keeps a retry after a note edit matching its own bead and runs the leak check.
- When instructions exist, `bead_rules_description` gains this paragraph after the task
  lead-in, for first drafts and redos:

  > Follow this bead's Instructions section too (`task_type_fields.agent_instructions`).
  > Bryan wrote them for every task under the notes they name. If two conflict, the
  > later one wins, and the task and any Feedback win over both. They never relax the
  > rules below. If you write a plan, include what its workers need.

- On a sase without sections, put the same lead-in and a fenced copy in the description.

> [!decision] bad_value = refuse Add the refusal `invalid_agent_instructions` in
> `scan.task_refusals`, worded
> `agent_instructions on dev cannot be read: <what is wrong> · put quotes around each item in dev.md`.
> The existing `·` split turns that into the warning row, so the row names the note and
> clears itself after the fix. `reservation_drift` ignores this one refusal once the
> request has a bead, so a drafted bead still launches.

> [!decision] bad_value = skip Add no refusal. Leave the unreadable note out of the
> section, keep the other notes' items, and carry its diagnostic so the mirror and
> preview can show it.

- Tests: order across two notes, a redo that picks up an edited note, a retry after an
  edit that adopts the same bead, a private chain without headings, macro-like text left
  alone, and a bead that is byte for byte unchanged when no note sets the property. For
  `refuse`, also test that the row clears after the fix and that a drafted bead still
  launches after its note goes bad.
- Update `docs/bob-contracts.md`, `docs/dispatch.md`, and the refusal table in
  `docs/commands.md`.

## Phase: settings-row (`bob-cli`)

**Do not land this until the `card-plugin` build is on `bob-plugins` main and synced to
the vault.** An older plugin turns off typed settings on every area and project note
when it sees an extra row.

- Add the setting last in `for_kind` for areas and projects in
  `src/native/props/contract/settings.rs`. Validate with the `bob-read` module, so the
  editor and the bridge can never disagree.
- `setting.set` writes a block list with every item in double quotes, so later hand
  edits stay safe.
- Warn, without refusing, when one note's instructions pass 1,000 characters.
- The help says who reads the text, that nearer notes win, and that it may be published.
- Report an unreadable value as an issue on the row, with the same message the bridge
  uses.
- Classify the key for `props.area` and `props.project` in `editor_coverage.rs`, and
  update the settings fixture, contract tests, and `docs/props.md`.

## Phase: bridge-surfaces (`sase-bob`)

- **`#bob(...)` prompt** (`render_prompt_part`): add the instructions in their own
  fenced block with a "follow these" lead-in, after the quoted task and outside its
  fence. An unreadable value adds one line naming the note, and never blocks an agent
  that is running.
- **`sase bob claim`**: add one sentence that points the bead's owner at its
  Instructions section. The output still carries no note text.
- **`sase bob mirror`**: print the exact section text, plus a warning past 1,000
  characters. Add the same as a new JSON key.
- **`sase bob preview`**: add the line `instructions from dev, sase_bob`, plus an
  additive JSON key with note names only. The Obsidian delegate card reads this output,
  so keep its schema version at 1.
- Prove the path with real builds of bob and sase and a temporary vault, never Bryan's:
  property set, then mirror, preview, draft, `sase bead read`, and the research swarm
  brief. `#name`, `%name` and `$(...)` inside an instruction must stay literal in the
  swarm and `#bob` prompts.
- Update `docs/commands.md`.

## Landing

The land agent:

1. Confirms the five surfaces from the earlier phases agree on one example:
   `bob agents requests -t`, `sase bob mirror`, the bead, the `=` editor row, and the
   card chip.
2. Lists which installed tools (sase, sase-bob, bob) still need an update before Bryan
   sees this. It proposes any global install through `/sase_gate` and never runs one
   itself.
3. Files a task bead through `/sase_new_task` only if `search_text` is `exclude_later`.
4. Gives Bryan the YAML from the top of this plan, ready to paste into `sase_bob.md`,
   using the wording chosen in `first_sentence`. It never edits the vault.
5. Records the sponsoring bead's return **before** closing this epic, then closes
   `sase-24e`:

```bash
sase bead return sase-24e -o done \
  -s "Area and project notes can set agent_instructions; beads show them by source note" \
  -v "Add the sentence to sase_bob.md, then run sase bob mirror on a task there and look for it under Instructions" \
  -e <this epic's plan ref> \
  -e research:202612/bob_inherited_agent_instructions/bob_inherited_agent_instructions__final.md
```

## Left out on purpose

A switch to ignore a parent's instructions, instructions on `root.md`, inherited `sase`
blocks, automatic de-duplication, refreshing a drafted bead, a separate color, and any
`sase-core` change. To change a bead already in flight, add a bead note.
