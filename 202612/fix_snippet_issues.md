---
tier: tale
title: Fix snippet cursor placement and restore missing macros
goal:
  Keep the cursor after stopless expansions inside active snippet sessions and restore
  removed macros in sase.yml.
size: medium
decisions:
  restore_all_promoted_macros:
    ask: Also restore `#nvim`, `#perf`, and `#rchat` alongside `#bea` and `#beau`?
    choices:
      all_five:
        Restore all five macros removed in chezmoi bdcd1492 (bea, beau, nvim, perf,
        rchat)
      bea_beau_only:
        Restore only bea and beau in sase.yml, leaving nvim, perf, and rchat
        Snipstop-only
    default: all_five
    why:
      All five lost macro completion and expansion together and retain matching Snipstop
      bodies.
    answer: all_five
proposed_by: bbugyi200.athena.1on--review
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 10:34:16
status: wip
---

# Fix SASE Snippet Regressions From Snipstop Migration

## Context & Root Causes

Task `^fix-snippet-issues` in `~/bob/sase.md` (with screencast
`~/bob/vid/20261219_100515.mp4`) reports two regressions introduced during the Snipstop
migration (`dev-q`).

### 1. Ctrl+F moves the cursor back to an outer snippet stop

The recording starts with the prompt already filled in. At 1.46 s the automatic menu
shows only `#grill` for `#gr` at column 112, with a space before `#plan`. After Ctrl+F
the reference is complete, but by 3.32 s the cursor is on `?` at column 107. The
keystroke stream shows no Ctrl+T. Replaying this in a live `work` snippet reproduces
both the jump and the failure to track the inserted spacer.

1. `grill` in the chezmoi SASE config has one optional `model_name` input. Before
   whitespace, `macro_completion_skeleton` returns `"#grill "` with no stops.
   `_accept_macro_completion_candidate` uses
   `_expand_snippet_template_at_range(..., session_policy="nest")` in
   `src/sase/ace/tui/widgets/_snippets.py`.
2. `_replace_via_keyboard` leaves the caret after the inserted space. `edit()` remaps
   the outer span and stops, keeping `$1` at the question mark and shifting `$2` with
   the text. The inserted range lies inside the active span.
3. The PyO3 binding calls `sase_core::snippet_session::apply_session_event`. The
   underlying Snipstop functions `expand` and `expand_rich` correctly preserve the
   already-remapped state for a contained, stopless insertion. Both SASE event branches
   then read `state.stops.get(state.index)` unconditionally. The returned offset and
   length belong to the outer stop. Upstream Snipstop has the same issue in its separate
   legacy `Expand` event. It exposes `expand_rich` as a pure function and has no
   `ExpandRich` event.
4. SASE commit `6e096579ad` removed the old `if plan.tabstop_offsets:` check. Applying
   that stale target moves the cursor back or reselects an outer default.
   `_note_macro_completion_spacer` then fails to recognize the inserted space. Existing
   tests that type directly at a zero-length stop can miss the jump because that stop
   moves right with the edit.

**Other paths.** The same helper handles Ctrl+L menu acceptance, single-candidate
Ctrl+T, soft macro completion, smart selector insertion, named-argument skeletons,
directive recipes, and Tab word and suffix expansion. Any nested plan without stops can
expose the issue, including single-required-input `#review:` or `#write::` skeletons.
The directive recipes checked during review carry stops. Whole-pane local macro
replacement uses `reset`, so it cannot inherit a stale target. Advance and retreat
already use their own movement results. Keep these paths centralized and preserve
existing keybindings, punctuation rules, and session policies.

### 2. Five macros disappeared, including `#bea` and `#beau`

- Chezmoi `c6be0bcc` moved `bea` and `beau` into macros with `snippet: true`. Before
  `dev-q.7` the same flag also promoted `nvim`, `perf` and `rchat`.
- Chezmoi `0411adbb` seeded global Snipstop snippets. Commit `bdcd1492` removed exactly
  these five macros from `home/dot_config/sase/sase.yml` along with `ace.snippets`.
  Their parsed bodies still match the global strings in
  `home/dot_config/snipstop/snippets.yml` exactly. The Snipstop catalog supplies Tab
  expansion, while `#` completion and prompt expansion use the macro catalog.
- Preserve the global snippets for SASE, Bob Mac Capture, and Neovim LuaSnip. Chezmoi
  `aa360db3` retired Neovim's duplicate definitions. Plain string macros parse with
  `snippet=None` and no inputs. `src/sase/macro/snippet_bridge.py` skips these when
  composing macro-derived snippets, so this restores the missing `#` references without
  adding shadowed definitions. The tradeoff is keeping the selected prose in sync across
  two files. Check exact parity during verification.

## Governing Decisions

- `decisions:rust-core-required` places deterministic event semantics in Rust. The
  widget only controls Textual selection.
- `decisions:guarded-recipes` and `decisions:check-full-is-explicit` require the normal
  `check` gate through `sase tool run check` in SASE and sase-core.
- `decisions:global-install-is-human-only` limits the implementation agent to a local
  `just install-venv`.
- `decisions:host-owned-completion` and `decisions:handoffs-end-through-host-completion`
  govern the multi-repository declaration and any verification handoff.

## Implementation Plan

One agent can make these bounded changes in a medium tale. Before editing, read
`ace.md`, `tui.md`, `macros.md` and `lint_and_test.md` through `/sase_memory_read`. Use
`/sase_repo` to open `sase-core`, `snipstop` and `chezmoi` with specific reasons. Work
only in the returned checkouts and read each `AGENTS.md`.

### Step 1. Return an expansion target only for newly installed stops in sase-core

In `crates/sase_core/src/snippet_session.rs`, document that cursor fields request
movement for this event. In both `Expand` and `ExpandRich`, always run `expand` or
`expand_rich` first. They borrow the plan, so the respective
`plan.tabstop_offsets.is_empty()` or `plan.stops.is_empty()` check can follow the
transition. For plans without stops, return the resulting state with both cursor fields
set to `None` (explicit nulls on the wire). Reuse the existing result helpers. For plans
with stops, continue reporting the newly selected stop's offset and length, including a
lone `$0`. Preserve the schema, containment rules, edit remapping and navigation.

Add Rust tests covering both events and these outcomes.

| Insertion                                       | Returned state                                                                                                 | Cursor fields                                       |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| No stops, inside a live span                    | Equal to the post-edit input state, including index, spans and IDs. Advance still reaches the next outer stop. | Both `None` for zero-length and nonzero outer stops |
| No stops, outside a live span or starting empty | Canonical empty state                                                                                          | Both `None`                                         |
| New stops, including nested defaults            | Existing nesting or replacement semantics                                                                      | First new target and correct selection length       |

Extend the rich round trip in
`crates/sase_core_py/src/editor_completion/tests/snippets.rs` with a contained
`expand_rich` event carrying `stops: []`. Verify both cursor keys exist and are null,
state is unchanged, and the next advance still works.

### Step 2. Align the upstream Snipstop event and trace tests

- In `crates/snipstop-core/src/session.rs`, update the `apply_session_event` rustdoc
  that currently promises the new state's current stop. For `Expand` call `expand` as
  usual, returning `cursor_offset: None` when `plan.tabstop_offsets` is empty. Add a
  contained case next to `apply_session_event_expand_reports_the_new_cursor_offset` that
  checks state equality and subsequent advance. Keep the existing outside-span and
  positive cases.
- The rich trace runner in `crates/snipstop-core/tests/golden_vectors.rs` independently
  infers a cursor from `state.stops.get(state.index)` after `expand_rich`. Only infer a
  cursor if the plan has stops. Add a `session_traces` case in
  `fixtures/golden_vectors.json` with a live outer default, a contained stopless
  expansion and an advance. Expect `cursor: null` while `current_offset` and
  `current_length` still describe the outer stop. Keep existing vectors and the wire
  shape intact.
- SASE's adapter uses the pure transitions at its existing Snipstop pin. Leave those
  transitions and the dependency pin unchanged. The upstream adapter fix is independent
  of the SASE build.

### Step 3. Protect cursor placement and cover the regression in SASE

In `src/sase/ace/tui/widgets/_snippets.py` keep the full transition and assign
`self._snippet_session = transition.state` unconditionally. Guard only the expansion's
`_apply_snippet_cursor(...)` with `if plan.stops:`. Explain that markerless text keeps
the insertion caret even with a binding that reports the outer stop. Keep cleanup and
navigation intact. Do not synthesize a `$0`, clear the session, or special-case a macro.

1. In `tests/test_core_snippet_session_facade.py` exercise
   `expand_rich_snippet_session(..., stops=())` through the real rebuilt binding for
   point and default stops. Assert both fields are `None`, state equality and correct
   next-stop movement. This catches a Rust regression even when the widget guard masks
   it.
2. In `tests/ace/tui/widgets/test_macro_completion.py` use `CompletionTestApp` and Pilot
   to reproduce the automatic menu with a single seeded optional-only `grill` entry.
   Follow `test_auto_macro_completion.py` for automatic opening.
   - Expand `work` with
     `Can you help me complete the work associated with $1? #plan %m:@xlarge $2`. Fill
     `$1` via `_replace_via_keyboard`, keeping the session live. Use
     `the ^fix-f-keymap task in the ~/bob/bob.md file` as the value. Omit the project
     prefix to use the default fixture catalog.
   - From immediately before `?` press `right` once, then `space`, `#`, `g`, `r`.
     Confirm `"? #gr #plan"` and the open menu with only `#grill`. Moving right twice
     would put `#gr` against `#plan`, whose leading punctuation suppresses the spacer.
   - Press `ctrl+f`. Assert `"? #grill  #plan"` with two spaces, the cursor between
     them, an empty selection, and a pending spacer at the first space. Derive offsets
     from the text. Press `tab` and check `"? #grill #plan"`, cleared pending state and
     the cursor at the remapped `$2` at the end. Check that the outer stop index
     advances from 0 to 1.
3. In `tests/ace/tui/widgets/test_prompt_snippet_expansion_nesting.py` use
   `SnippetTestApp` and Tab for both `gh` → `GitHub` away from a point stop and attached
   `hello--` → `hello—` away from a `${1:team}` default with `--` in suffix mode. Place
   the insertion before literal text within the span. Check the caret at the replacement
   end, no selected text, and successful Tab to the next outer stop.
4. In `tests/ace/tui/widgets/test_snippet_expansion_call_sites.py` cover a stopless
   single-required-input macro via soft completion or smart selector insertion away from
   the active stop. Check the caret after `#review:` and outer navigation. Keep the
   existing marked nesting and whole-pane reset tests as controls.

### Step 4. Restore removed macros in `chezmoi` (`home/dot_config/sase/sase.yml`)

Edit `home/dot_config/sase/sase.yml` inside the `macros:` `# keep-sorted start` ...
`# keep-sorted end` block (keeping `home/dot_config/snipstop/snippets.yml` untouched and
omitting `snippet: true` on the restored macros).

> [!decision] restore_all_promoted_macros = all_five Restore all five macros removed in
> `bdcd1492` in sorted order inside `macros:`.
>
> ```yaml
> bea: "I want you to lead the design on this one. Just make sure it looks beautiful!"
> beau:
>   "I want you to lead the design on this one. Make sure you design this feature so it
>   is intuitive, reliable, and (last but not least) beautiful!"
> nvim: "Neovim (my neovim config lives in my chezmoi repo)"
> perf: "Make sure your solution doesn't harm performance at all."
> rchat: "Review recent, related sase agent chats for context."
> ```

> [!decision] restore_all_promoted_macros = bea_beau_only Restore only `bea` and `beau`
> in sorted order inside `macros:`.
>
> ```yaml
> bea: "I want you to lead the design on this one. Just make sure it looks beautiful!"
> beau:
>   "I want you to lead the design on this one. Make sure you design this feature so it
>   is intuitive, reliable, and (last but not least) beautiful!"
> ```

## Verification and completion

Run checks from the corresponding checkout. Run the Pilot regression against the
original widget and binding first, then with the guard and original binding to isolate
the guard. Repeat with the rebuilt binding below. Check the Rust regressions before and
after their fixes.

1. **sase-core** — Run `just fmt`, `just test -p sase_core snippet_session`,
   `just test -p sase_core_py snippets` and `sase tool run check`.
2. **snipstop** — Run `just fix` and `just check`, including the event tests and golden
   replay.
3. **chezmoi** — Run `just fix-keep-sorted`, `just lint-keep-sorted` and `just check`.
   Inspect the diff for unrelated sorting changes. Confirm
   `home/dot_config/snipstop/snippets.yml` is unchanged.
4. **SASE** — Use `just install-venv` with `SASE_CORE_DIR` set to the edited linked
   checkout and no `SASE_CORE_WHEEL` override. Confirm the local binding came from that
   checkout. Run `.venv/bin/python -m pytest` on
   `tests/test_core_snippet_session_facade.py` and the following files under
   `tests/ace/tui/widgets/`.
   - `test_macro_completion.py`, `test_auto_macro_completion.py`,
     `test_macro_completion_spacer.py`
   - `test_snippet_expansion_call_sites.py`, `test_prompt_live_completion.py`,
     `test_prompt_bar_macro_selector_targeting.py`
   - `test_prompt_snippet_expansion_nesting.py`,
     `test_prompt_snippet_expansion_basic.py`,
     `test_prompt_snippet_expansion_tabstops.py`
5. **Config behavior** — Use the SASE virtualenv with explicit paths to both chezmoi
   YAML files. Parse the edited `macros` mapping with `parse_macro_entries` in
   `sase.macro.loader_parsing`. Load Snipstop with
   `load_snipstop_catalog(config_path=...)`. Verify all five global snippets remain,
   each approved macro is a zero-input string with `snippet is None` and the same body,
   and unapproved siblings remain absent from that mapping.
   - Build assist entries with `macro_to_workflow` and
     `macro_assist_entry_from_workflow`. Check
     `build_macro_completion_candidates("#bea", entries=...)` offers both names and that
     every approved reference is offered for its own prefix.
   - Use `process_macro_references_with_catalog` on each restored reference and compare
     the result to its Snipstop text. Check
     `build_macro_snippet_entries_from_catalog(..., include_shadowed=True)` adds no
     matching triggers and retains `prs/compare` as `prs`. Keep this smoke check
     independent of the installed home config.
6. **Final gate** — Review all four diffs, run `just fix` in SASE and finish with
   `sase tool run check` there. For a long final gate use prepared verification via
   `/sase_final` and `/sase_monitor` after all other checks, with matching `just check`
   commands. If a tool escalates, follow its existing run ID.
7. **Host completion** — Include one `commit` decision with a Conventional Commit
   message per modified repository (sase-core, snipstop, chezmoi, SASE) in the same
   `/sase_final` declaration or prepared manifest. Where requested, use `keep` for
   secondary repositories and `close` only for a completed primary assignment. SASE's
   `sase/sase.yml` declares `revision_pin: sase-core-revision.txt`. The host commits the
   pinned sibling first and writes its pushed SHA before committing SASE. Leave the pin
   to the finalizer. End through `/sase_final` after staging any handoff.
8. **Rollout** — Chezmoi's own `sase/sase.yml` configures `commit_hooks.after` to run
   `chezmoi update -a --force` on the committing host. Do not apply uncommitted changes.
   Report that other workstations need the config update after landing, as does the
   committing host if the hook was skipped. Remind the user to update SASE to a build
   containing the paired core revision and start a fresh TUI session. Do not perform a
   global install during implementation.
