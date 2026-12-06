---
tier: tale
title: Fix PDF/Markdown artifact viewing on apollo and surface viewer pane failures
goal:
  PDF and Markdown artifacts open on apollo, and any viewer failure in a tmux pane shows
  its real cause.
size: medium
decisions:
  pane_failure_ux:
    ask:
      When the viewer fails inside its tmux pane, should the pane stay open showing the
      error until a key is pressed?
    choices:
      hold:
        Keep the failed pane open showing the error until any key; no new viewer-to-TUI
        IPC
      toast:
        Close the pane and send the error back as a TUI toast via a report file; adds
        IPC and races
    default: hold
    why:
      Preflight already toasts missing tools; holding the pane is the simplest race-free
      fix
    answer: hold
proposed_by: bbugyi200.athena.1kk
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 09:22:48
status: wip
---

# Fix PDF/Markdown artifact viewing on apollo and stop viewer failures from vanishing

## Root cause (diagnosed)

The screencast shows Enter on an agent's Markdown report artifact in the Agents tab on
apollo. The TUI toasts `Opening artifact viewer…` and then
`tmux could not set title for pane %35: can't find pane: %35`, and no viewer appears.

1. **Environment (the actual cause):** apollo (Ubuntu 24.04) does not have
   `poppler-utils`, so `pdftoppm` is missing. `dpkg -l poppler-utils` shows `un`, and
   athena has it as `/usr/bin/pdftoppm`. Both the `markdown` and `pdf` view modes need
   `pdftoppm` (`validate_artifact_file_viewer_dependencies` in
   `src/sase/ace/tui/graphics/_viewer_render.py`). Running the pane command by hand on
   apollo reproduces it:
   `~/.local/share/uv/tools/sase/bin/python -m sase.ace.tui.graphics.viewer --kind markdown <report.md>`
   prints `pdftoppm executable not found` and exits 1. The rest of the pipeline works on
   apollo: `render_markdown_pdf` produced a 124 KB PDF with wkhtmltopdf, and `kitten`,
   `pandoc`, `wkhtmltopdf` and `xelatex` are all present.
2. **Code (why the error was misleading):** in tmux mode the viewer runs as
   `sys.executable -m sase.ace.tui.graphics.viewer …` in a `split-window` pane
   (`src/sase/ace/tui/graphics/_viewer_tmux.py`). Every render or dependency failure
   makes `viewer.main()` print the warning to stderr and exit. The pane closes at once,
   so the real message is never seen. Meanwhile the worker thread is still decorating
   that pane (`decorate_artifact_file_tmux_panes` in `_viewer_tmux_decoration.py`):
   reading the title succeeded, the pane then died, and `select-pane -T` failed. The
   only toast left is the tmux title error. `_finish_opened_artifact_file_tmux_pane` in
   `src/sase/ace/tui/actions/agents/_panel_artifact_open.py` can then also track a dead
   pane id, collapse the Agents layout, and keep window border options it never
   restores, depending on whether the viewer's SIGUSR1 close handler ran first. The
   reference docs promise "Missing tools produce a warning instead of failing the TUI",
   and only the non-tmux suspend path keeps that promise.

This is TUI presentation glue (launching viewers, tmux panes, toasts), so it stays in
this repo; nothing crosses the `sase_core` boundary.

## Changes

### 1. Preflight dependencies before splitting a pane

- In `src/sase/ace/tui/graphics/_viewer_render.py`, add a pure helper
  `artifact_file_viewer_preflight_warnings(specs)`. Its gating matches
  `render_artifact_file_pages`:
  - only `image`, `markdown` and `pdf` modes are checked, through
    `validate_artifact_file_viewer_dependencies`;
  - `text` and `video` are never refused here, because the video inspect loop owns its
    own missing-tool notices;
  - it returns the first failing spec's warnings only when **every** spec fails, and
    `()` otherwise. A mixed selection still opens, and change 2 covers the failing item
    when the user reaches it.

  Export it next to the existing helpers (`graphics/__init__.py`, `viewer.py`
  `__all__`).

- In `view_artifact_files_in_tmux_pane` (`_viewer_tmux.py`), run the preflight after the
  tmux availability checks and before building `split-window`. On failure, return
  `viewer_result_from_warnings(...)` with the message prefixed `Cannot open artifact: `
  and never split. The existing `_finish_opened_artifact_file_tmux_pane` already toasts
  `result.warning` when there is no pane id. This runs on the existing worker thread.
- Make the missing-tool warning actionable. The `missing_pdftoppm` message becomes
  `pdftoppm executable not found (install poppler-utils / brew install poppler)`. Update
  the assertion in `tests/ace/tui/artifact_file_viewer/test_rendering.py`, which checks
  the code, if it also checks the text.
- The preflight uses the TUI process's `PATH`. The pane's `PATH` comes from the tmux
  server environment and can differ, so change 2 is still required.

### 2. Keep failures visible inside the pane

> [!decision] pane_failure_ux = hold `viewer.main()` holds the pane open after a
> failure.
>
> - The hold runs only when launched as a TUI pane (`SASE_ARTIFACT_RETURN_PANE_ID` or
>   `SASE_ARTIFACT_FILE_NOTIFY_PID` set in the env) and stdin is a TTY.
> - On a failing result or an uncaught exception, it prints a Rich error panel styled
>   like `_print_render_status`. The panel names the artifact file(s) and shows the
>   warning message, or the formatted traceback, plus `Press any key to close`.
> - It reads one key with `read_single_key` from `_viewer_loop_terminal.py`, then exits
>   1.
> - The parent SIGUSR1 notification (`_notify_artifact_file_viewer_parent`) must fire
>   only **after** the hold, so the TUI keeps its collapsed layout and decoration while
>   the error is on screen. Give `view_artifact_files` a keyword (for example
>   `notify_parent: bool = True`) that `main()` sets to `False` before notifying from
>   its own `finally`.
> - Keep the SIGHUP/SIGTERM cleanup handlers installed for the whole hold, so closing
>   the pane from the TUI still runs cleanup and notifies.
> - Never hold in the in-process suspend path (`view_registered_artifact_files` called
>   from the TUI process), which already toasts warnings after resume.

> [!decision] pane_failure_ux = toast The viewer never holds. The TUI picks a report
> path per open under `get_sase_managed_tmpdir("artifact-viewer-reports")`, named
> `<open_id>.json`, and passes it in a new `split-window -e` env var next to
> `SASE_ARTIFACT_VIEWER_OPEN_ID`.
>
> - On failure, the pane writes `{"warnings": [...]}` to that path atomically,
>   **before** sending SIGUSR1.
> - The TUI keeps the current open id. Both
>   `_clear_artifact_file_viewer_layout_from_signal` and
>   `_finish_opened_artifact_file_tmux_pane` call one
>   `_consume_artifact_viewer_exit_report(open_id)` helper. It reads and deletes the
>   file and toasts its warnings once; a per-open "reported" flag keeps the two paths
>   from toasting twice in either order.
> - Uncaught exceptions in `main()` write the formatted exception text as the warning.

### 3. Harden the open flow when the pane is already gone

- In `_launch_tmux_artifact_viewer` (`_panel_artifact_open.py`), after decoration, check
  `artifact_file_tmux_pane_exists(result.pane_id)` on the worker thread. That is one
  `display-message` call, kept off the UI thread. If the pane is gone:
  - restore any decoration that was applied
    (`restore_artifact_file_tmux_pane_decoration(decoration.state)`) on the worker;
  - report the exit to the UI thread, either as a flag or a distinct warning code such
    as `artifact_viewer_exited`.
- In `_finish_opened_artifact_file_tmux_pane`, when the pane exited:
  - do **not** call `_apply_opened_artifact_file_tmux_pane`, so there is no dead pane id
    and no collapsed layout;
  - drop the raw `tmux_pane_title_failed` and other decoration warnings;
  - toast one warning: `Artifact viewer closed before it finished opening`.

  With the default `hold`, this now only fires on hard crashes, such as an interpreter
  that cannot start. With `toast`, skip this toast when an exit report was consumed for
  the open.

- In `decorate_artifact_file_tmux_panes`, a failure to set the artifact pane's title is
  no longer user-facing noise when the pane has vanished. The finish handler filters it
  as above; leave decoration's own contract (warnings tuple) unchanged.

### 4. Docs

Read `docs_writing.md` with `/sase_memory_read` first. This changes the behavior of an
existing feature, so update the Reference pages only:

- `docs/reference/tui/agents-tab.md`, the viewer-dependencies paragraph at about lines
  529–534. Missing tools are reported as a toast before any pane opens. Render failures
  inside the pane keep it open with the error until a key is pressed, or come back as a
  toast if `toast` was chosen.
- `docs/reference/agent-attachments.md`, at about lines 737–741, only if its wording
  conflicts.

## Tests

- `tests/ace/tui/artifact_file_viewer/test_rendering.py`, for the preflight helper:
  - a missing `pdftoppm` (monkeypatch `shutil.which`) fails `markdown` and `pdf` specs;
  - a mixed image + markdown selection returns `()`;
  - `text` and `video` specs are never refused.
- `tests/ace/tui/artifact_file_viewer/test_tmux.py`: with `pdftoppm` missing,
  `view_artifact_files_in_tmux_pane` returns not-ok with the `Cannot open artifact:`
  warning, and `split-window` is never invoked.
- `tests/ace/tui/artifact_file_viewer/test_entrypoint.py`, for `hold`:
  - with the pane env set and a TTY stubbed, a failing `main()` prints the panel, reads
    one key, and notifies the parent only after the key read;
  - without the env, there is no hold, and the existing
    `test_viewer_module_entrypoint_prints_warning_and_returns_nonzero` stays green;
  - an exception inside `view_artifact_files` is held and returns 1.

  For `toast`: the report file is written before SIGUSR1, and the TUI consumes it
  exactly once whichever path runs first.

- `tests/ace/tui/actions/test_artifact_async_pane_launch.py`: a vanished pane after
  split means:
  - no tracked pane id and no collapsed layout;
  - the decoration restore was called;
  - exactly one `Artifact viewer closed before it finished opening` toast;
  - no `tmux could not set title` toast.

  The existing happy-path tests stay green.

## Environment fix on apollo (last step)

After the code changes pass verification, request the package install through
`/sase_sudo` with `"machine": "apollo"`. This is the only reviewed way to get root.
chezmoi's install scripts say system packages come only from reviewed `/sase_sudo`
requests, so do not touch chezmoi.

- Commands: `/usr/bin/apt-get update`, then `/usr/bin/apt-get install -y poppler-utils`
  with `timeout_seconds` 600. `stop_on_failure` true, `output_to_agent` `tail`.
- `next.prompt`: read the sudo ledger, then verify on apollo over
  `ssh apollo 'zsh -lc …'`:
  1. `pdftoppm -v` succeeds.
  2. With `~/.local/share/uv/tools/sase/bin/python -I`,
     `validate_artifact_file_viewer_dependencies("markdown")` and `("pdf")` both return
     `()`.
  3. `render_artifact_file_pages(<a Markdown artifact under ~/.sase/artifacts on apollo, e.g. the research.82.final wip_vs_waiting__final-*.md report>, kind="markdown", cache_dir=<mktemp dir>)`
     returns at least one page with no warnings. Remove the temp dir afterwards.

  Report the results.

- `sase sudo request` stages a gate. Finish through `/sase_final`, and do not wait on
  the gate.

The environment fix alone restores PDF/Markdown viewing on apollo. The code changes
reach apollo's installed sase on Bryan's next `sase update` there; agents never run
global installs (`decisions:global-install-is-human-only`).

## Verification

- Run `just fix`, then `sase tool run check`. Do not run `just check-full`
  (`decisions:check-full-is-explicit`).
- Read `tui_perf.md` with `/sase_memory_read` before editing the open flow. The new tmux
  calls must stay on the worker thread, never the UI thread.
- No rendered TUI layout changes are expected, so PNG snapshots are not required.

## Out of scope

- Promoting `pdftoppm` from the deep `tools.optional` doctor check into a default check.
- Other apollo tooling gaps that `sase doctor` reports, such as `fzf`.
