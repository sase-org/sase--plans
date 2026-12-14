---
tier: tale
title: Make Alt+F work in the prompt composer from a Mac and through tmux 3.4
goal:
  Pressing Alt+F in the prompt composer adds the highlighted project or model, takes one
  ghost word, or moves one word right, from Bryan's Mac through apollo's tmux as well as
  in terminals where it already works.
size: small
decisions:
  option_key:
    ask: Which Option keys should kitty treat as Alt on the Mac?
    choices:
      both: Either Option key is Alt; kitty can no longer type characters such as ƒ or –
      left: Left Option is Alt; right Option still types special characters
      none: Leave kitty alone; Alt+F then works only in the project and model menus
    default: both
    why:
      Works with either hand; the Mac's 6,600 lines of shell history use no Option
      characters.
    answer: both
proposed_by: bbugyi200.athena.1mo
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 16:45:53
status: wip
---

# Fix Alt+F in the prompt composer

## Problem

The `^fix-alt-f` recording (Mac, kitty, ssh to apollo, tmux, sase TUI at `e563d84c4`)
shows the prompt `+bob-cli +sa` with the project menu open and the hint
`[Ctrl+F] replace  [Alt+F] add`. Pressing Option+F gives `+bob-cli +saƒ` and closes the
menu. It should give `+bob-cli +sase `.

Two separate faults cause this. Fixing only the first one would still leave Alt+F broken
on apollo.

1. **The Mac never sends Alt.** kitty's `macos_option_as_alt` is unset, which means
   `no`, so Option+F types `ƒ`. Confirmed on the Mac: kitty 0.47.0, U.S. layout, option
   value `0`.
2. **Textual renames Alt+F.** A terminal's classic bytes for Alt+F are `ESC f`. Textual
   8.0.1 maps those to `ctrl+right` (and `ESC b` to `ctrl+left`), so every
   `event.key == "alt+f"` check in sase misses them. sase asks tmux for the newer
   encoding, but apollo's tmux 3.4 sends `ESC f` anyway.

Each encoding, fed to the real composer at `e563d84c4`:

| Bytes        | Sent by                                 | Project menu           | Ghost word      |
| ------------ | --------------------------------------- | ---------------------- | --------------- |
| `ƒ`          | kitty on the Mac today                  | types `ƒ`, menu closes | types `ƒ`       |
| `ESC f`      | apollo's tmux 3.4, most plain terminals | nothing happens        | nothing happens |
| `CSI 102;3u` | athena's tmux 3.5a                      | adds the project       | takes one word  |

The existing tests call `pilot.press("alt+f")`, which skips the terminal parser, and the
live check for this feature ran on athena's tmux 3.5a. Neither could see the fault.

## Changes in sase

### 1. Remember that `ESC f` was Alt+F

`PasteSafeXTermParser` in `src/sase/tmux_driver.py` already parses all input for the TUI
and the pager. Override `_sequence_to_key_events` there so that the event for `ESC f`
also carries `"alt+f"` in `event.aliases`, and the event for `ESC b` carries `"alt+b"`.
Leave `event.key` as Textual set it.

- Keeping `event.key` matters: Textual's `Input` binds word motion to `ctrl+right` only,
  and sase has dozens of those fields. Emitting `alt+f` as the key would break Alt+F in
  all of them.
- Do not treat `ctrl+right` as Alt+F instead. A real Ctrl+Right (`CSI 1;5C`) must keep
  moving by word, and after this change only `ESC f` has the alias.
- Keep the module's imports to the standard library and the Textual driver, because the
  pager's cold start depends on it.

A throwaway prototype of this confirmed that `ESC f` adds the project and Ctrl+Right
still does nothing but move.

### 2. One helper that names the pressed key

Add a small module `src/sase/ace/tui/keymaps/alt_keys.py`, exported from the package,
with two pure functions:

- `pressed_key(event)` returns the event's `alt+…` alias if it has one, else
  `event.key`. Look only at `alt+` aliases; Textual's own aliases pair `enter` with
  `ctrl+m` and `tab` with `ctrl+i`, and those must not start matching.
- `mac_option_key(character)` maps the character a U.S. Mac layout types for
  Option+letter back to its key, such as `ƒ` to `alt+f`. Cover the plain letters and
  skip the dead keys `e`, `i`, `n`, and `u`. `None` for anything else.

### 3. Use it at the three Alt+F checks

| Place                                                                 | Change                                                                                         |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Add branch in `widgets/_prompt_text_area_key_handling.py` (`_on_key`) | Match the configured add key against `pressed_key(event)` or `mac_option_key(event.character)` |
| Ghost-word branch in the same method                                  | Match `pressed_key(event)`                                                                     |
| Ghost-word branch in `modals/gate_input_panel_note.py`                | Match `pressed_key(event)`                                                                     |

Accept Option characters **only** in the add branch, where a project or model menu is
open and its hint names the key. No project or model name contains them, so today they
can only close the menu. This makes the advertised key work on any Mac terminal with
default settings. Everywhere else `ƒ` stays ordinary text.

Word motion needs no change: `ctrl+right` already moves one word.

### 4. Docs

In `docs/reference/tui/prompt-completion.md`, after the "To use another key" paragraph
of "Add a project or model", add a short note: on a Mac, Option types special characters
unless the terminal treats it as Alt; these menus accept the default Option+F either
way; for the ghost-word and word-motion uses, set `macos_option_as_alt` in kitty, "Esc+"
for the Option key in iTerm2, or "Use Option as Meta key" in Terminal.app. Use the
`docs_writing.md` routing rules. No keybinding, help text, or default changes, so the
help popup and generated key tables stay as they are.

## Change in the dotfiles repo (`chezmoi`)

Open it with `sase repo open chezmoi`. In `home/dot_config/kitty/kitty.conf`, next to
the `cmd+f` mapping, add the option with a comment that says why it is there (Alt keys
for the sase composer, tmux's `M-a` prefix, and shell word motion) and that kitty
applies it only to windows opened after the change.

> [!decision] option_key = both Add `macos_option_as_alt both`.

> [!decision] option_key = left Add `macos_option_as_alt left`.

> [!decision] option_key = none Skip this section and do not touch the dotfiles repo.
> Word motion and ghost words keep typing `ƒ` on the Mac.

The setting also makes Option+A (tmux's second prefix) and the `M-h/j/k/l` pane resizes
work on the Mac, which they cannot today. The `⌃⌥⇧` Hammerspoon chords are global
hotkeys and do not go through kitty.

## Tests

Regression tests must feed raw bytes through `PasteSafeXTermParser`, not
`pilot.press("alt+f")`. `_press_terminal_sequence` in
`tests/ace/tui/widgets/test_prompt_virtual_wrap.py` already does this with Textual's
plain parser; move it to a shared helper that uses sase's parser.

- **Parser** (`tests/test_tmux_driver.py`): `ESC f` and `ESC b` keep the keys
  `ctrl+right` and `ctrl+left` and gain the alias; `CSI 1;5C` does not; a paste that
  contains `ESC f` still arrives as one paste. If a Textual upgrade changes the mapping,
  this test should fail and say so.
- **Project and model menus** (`test_completion_add_key.py`): `ƒ`, `ESC f`, and
  `CSI 102;3u` each turn `+bob-cli +sa` into `+bob-cli +sase ` in one undo step, and the
  same for a model. Real Ctrl+Right adds nothing. With the add key set to `alt+g`, `©`
  adds and `ƒ` does not; with it unbound, `ƒ` is typed as text.
- **Ghost word** (`test_prompt_next_word.py`, `test_gate_note_next_word.py`): `ESC f`
  takes one word; `ƒ` is typed as text.
- **Word motion**: `ESC f` and `ESC b` still move by word in the composer, and in a
  plain Textual `Input`.
- **Helpers**: every entry in the Option table maps to a valid configurable key, and
  ordinary ASCII maps to nothing.

## Verification

1. `sase tool run check` in sase (`decisions:check-full-is-explicit`: no `check-full`).
   Nothing rendered changes, so PNG snapshots need no update.
2. Live check in a private tmux server (`tmux -L <name> -f /dev/null`, never the user's
   server), in the composer with `+bob-cli +sa` typed and nothing submitted:
   - `extended-keys off`, then `send-keys M-f`. This sends the same `ESC f` as apollo's
     tmux 3.4.
   - `extended-keys on` with `extended-keys-format csi-u`, then `send-keys M-f`.
   - `send-keys -l 'ƒ'`.
   - `send-keys C-Right`, which must not add.
3. Dotfiles: load the edited file with
   `kitty +runpy 'from kitty.config import load_config; …'` and confirm
   `macos_option_as_alt` reads `3` for `both` or `2` for `left`. Then run
   `sase tool run check` there, or that repo's `just check` if it has no such tool
   entry.

## What Bryan needs to do afterwards

The closing message must say that these steps remain and that the real Option key on the
Mac has not been tested by an agent:

1. Update sase on apollo and restart its TUI. Option+F then works in the project and
   model menus.
2. Run `chezmoi update` on the Mac, then quit and reopen kitty. Reloading the config is
   not enough: kitty installs its Option filter when a window opens. tmux sessions
   survive.
3. Check Option+F in the project menu and Option+F / Option+B on ordinary text. Leave
   the vault task open until that passes.

## Scope notes

- This is terminal input handling in the TUI, so it stays in Python
  (`decisions:rust-core-required` covers shared backend behavior only).
- The add key stays `alt+f`, as chosen in `plan:202612/multi_project_tags.md`.
- Known cost: someone who types `=` and then means a literal `ƒ` while the model menu is
  open adds the highlighted model instead. One undo reverses it.
