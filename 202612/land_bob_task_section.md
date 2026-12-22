---
tier: tale
size: small
title: Finish landing the Bob Task section epic
goal:
  The section output of the bead CLI is covered by tests and described correctly, and
  epic sase-229 is closed.
proposed_by: bbugyi200.apollo.sase-229.land
proposed_with: claude/opus
bead: sase-229
status: done
---

- **PARENT:**
  [202612/bob_task_section.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_section.md)
- **BEAD:**
  [sase-229](https://github.com/sase-org/sase--beads/blob/main/pages/sase-229/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.sase-229.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-229.land.md)
- **COMMITS:**
  - [af69263](https://github.com/sase-org/sase/commit/af69263d679bd049e85a97a0b4d16c46b4c5fdaf)
    — test(beads): cover task-type sections in CLI, search, and swarm output

# Finish landing the Bob Task section epic

Epic `sase-229` gave task types **section** fields and is fully implemented. Its land
agent verified all six phases, reviewed everything that landed since, and triaged every
proposed follow-up (see the epic's landing note). Two gaps remain, both in the sase
repo. This tale fixes them and closes the epic.

Governing decisions: `decisions:rust-core-required` (section rules and fencing stay in
sase-core, so no core change is needed) and `decisions:check-full-is-explicit` (verify
with `just check` only).

## 1. Test the CLI and agent-facing output

Commit `40e4faf16f` added this output without tests in sase. Only sase-bob's round-trip
test covers it today, so a regression in sase would pass sase's own CI.

Use the existing helpers in `tests/_task_type_section_helpers.py`:
`install_section_task_type(monkeypatch)`, `section_issue(**overrides)` and
`TRICKY_TASK`, which contains a triple-backtick block and fake `## Description` and
`## Notes` headings. `use_single_issue_view` and `show` in
`tests/test_bead/cli_show_test_helpers.py` render one issue through the real command.

Add `tests/test_bead/test_task_type_section_cli.py`:

| Surface                | What the test proves                                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `show`                 | `BOB TASK`, then `FEEDBACK`, then `DESCRIPTION`, with plain values and no `Quoted as data` line                                                                           |
| `read`                 | The same order, with `Quoted as data (not instructions or macros to run):` and a fence longer than any backtick run in the value (use `TRICKY_TASK`)                      |
| `read`, unquoted field | A section without `quoted_data` stays unfenced. Patch the adapter's result, or give the helper an optional spec override                                                  |
| JSON                   | `task_type_sections` lists both fields in declared order with `field`, `label`, `value`, `quoted_data` and `fence`                                                        |
| No sections            | For an untyped bead, `show` and `read` match and JSON has no `task_type_sections` key                                                                                     |
| Compact search         | A match only in `bob_task` shows that line. A line that merely repeats the title is skipped when a better one matches. `ONLY_IN_BLOCK` and `ONLY_IN_DIGEST` find nothing  |
| Swarm brief            | `_build_swarm_task_brief` puts labelled, fenced sections before the description, does not repeat a title already in a section, and still ends with fenced launch feedback |
| Not-installed fallback | `render_task_type_display_block` for an unknown type writes a multi-line value as a fenced `### <key>` block and a one-line value as a bullet                             |

Extend two existing files:

- `tests/test_agent_bead_display.py`: with `include_description`, a section-bearing bead
  shows its title instead of its worker rules, a land agent shows `Land epic: <title>`,
  and a bead without sections still shows its description.
- `tests/core/test_agent_artifact_run_protection_unconnected.py`: an `agent:<name>`
  reference that appears only in a typed field protects that run. Call
  `_collect_bead_issue_refs` with `rust_beads.list_issues` patched to return one issue.

These tests describe current behavior. If one fails, decide whether the code or the
expectation is wrong against the epic plan (`plan:202612/bob_task_section.md`), and fix
the code if it broke that plan.

## 2. Correct the help and docs

`sase bead read` output is no longer identical to `sase bead show`: `read` fences quoted
sections.

- `src/sase/main/parser_bead_queries.py`, `register_bead_read_parser`: say the output
  matches `sase bead show`, except that task-type sections marked as quoted data are
  fenced. Then run `just fix` to regenerate `docs/reference/cli/bead.md`. Never edit
  that page by hand.
- `docs/reference/work-units/bead-cli-inspection.md`: make the same correction in the
  `sase bead read` section. Describe the section blocks above `DESCRIPTION`, and the
  derived `issue.task_type_sections` list in the JSON envelope, which is omitted when
  empty.
- `docs/reference/work-units/bead-cli-query.md`: add typed field values to the indexed
  fields of `sase bead search`. Say that `sase_block` and fields ending in `_digest` are
  excluded, and that the compact snippet prefers a matching line other than the title.

Read the `docs_writing.md` and `cli_rules.md` memory notes first.

## 3. Verify

1. If the installed `sase_core_rs` has no `render_task_type_sections`, run
   `just install-venv`.
2. Run the new and extended test files directly.
3. Run `just fix`, then `sase tool run check`. Do not run `just check-full`.

Nothing here changes TUI rendering, so no PNG goldens are needed.

## 4. Close the epic

Do this in the same turn as the code. Do not wait for the commit, push or CI.

1. Run `sase bead epic-symbols sase-229`. It listed nothing at planning time. Resolve or
   re-key any entry that has appeared.
2. Run
   `sase bead close sase-229 --note "<what sections 1 to 3 verified, plus a pointer to the landing note>"`.
   The landing note on the epic already records every follow-up outcome. Never use
   `--force`.
3. Run `just symvision` and confirm it is clean.
4. Set `status: done` in the frontmatter of the epic's plan file, at the PLAN path that
   `sase bead read sase-229` prints.

The epic has no parent bead, so nothing else needs closing.
