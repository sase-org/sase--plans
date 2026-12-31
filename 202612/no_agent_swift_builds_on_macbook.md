---
tier: tale
title: Stop agents from building Mac Capture on Bryan's MacBook
goal:
  Keep routine Mac Capture builds off Bryan's MacBook by default and save about 10
  minutes on GitHub runs where Build fails and lint passes.
size: medium
decisions:
  mac_use:
    ask: When should agents use the MacBook for routine Mac Capture checks?
    choices:
      never: Leave macOS compilation to GitHub, even when the laptop is idle
      away: Adds a script that type-checks there only while you are away and plugged in
    default: never
    why:
      Keeps the laptop free of build load even if you return mid-check. GitHub already
      compiles the app.
    answer: never
proposed_by: bbugyi200.apollo.sase-29q--review
proposed_with: codex/gpt-6.3-astra
bead: sase-29q
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 20:28:49
status: wip
---

- **BEAD:**
  [sase-29q](https://github.com/sase-org/sase--beads/blob/main/pages/sase-29q/README.md)

# Plan: Stop agents from building Mac Capture on Bryan's MacBook

This is the work for bead `sase-29q`. It applies the report from `bob-cli-1b6`, which
you can open with
`sase artifact read -p bob-cli research:202612/mac_agent_build_load/mac_agent_build_load.md "<why>"`.

All file changes are in `bob-mac-capture`. Open it with
`sase repo open gh:bobs-org/bob-mac-capture -r "<why>"`, run the memory read it prints,
and bring the checkout up to date with `origin/master` first.

## What changes from the report

| The report said                                        | This plan                                               | Why                                                                        |
| ------------------------------------------------------ | ------------------------------------------------------- | -------------------------------------------------------------------------- |
| Drop the release bundle from the Mac step              | **Same**, and by default the rest of the step goes too  | GitHub builds the same bundle before anything lands                        |
| Add a script that uses the Mac only when Bryan is away | **Different.** Not built unless `mac_use = away`        | See below                                                                  |
| Make `Scripts/macos-ci-check` stop at a failed build   | **Different.** Skip packaging in CI and let lint finish | Frees the runner sooner and leaves the shared 2,400-line wait script alone |
| Allow only the script in `AGENTS.md`                   | **Added** a guard on build commands                     | A rule alone misses agents following an older plan                         |

**Why default to `never`.** It removes routine Swift build load from the 8 GB laptop.
The report estimates 4.6 minutes per session waiting for compile failures with faster
CI, based on two failed runs. It measured 6.3 minutes for local type-checks on different
work. Neither the speed of a reused build folder nor how often the Mac is idle was
measured.

**What `never` costs.** Local checks caught Mac-only errors in 20 of 95 sessions. GitHub
would report those errors an estimated 17 minutes after the push at recent queue speeds.
If waits stretch to hours again as on December 22, `away` can catch some errors sooner.

## Steps

### 1. Refuse agent builds on the Mac

Add `Scripts/refuse-agent-build`, a small POSIX `sh` script in the style of sase's
`tools/require_tool_run`:

- Exit 0 silently unless on Darwin with a nonblank `SASE_AGENT`, `SASE_AGENT_NAME`,
  `SASE_MONITOR_ID` or `LC_SASE_AGENT`. Monitors clear agent identity. An SSH probe from
  apollo to hypnos confirmed `LC_SASE_AGENT=1` with `SASE_AGENT` absent.
- For a build Bryan requested, a nonblank `BOB_MAC_BUILD_BYPASS` reason allows exit 0.
  Print the reason on one line. Keep all messages on stderr so `--show-bin-path` and
  installer output stay usable.
- Otherwise exit 2. The message says that agents do not build on the MacBook, that
  `Scripts/macos-ci-check` compiles the change on GitHub, and how to use the bypass.

Resolve the executable guard relative to the calling script, independent of the working
directory.

- `Scripts/xcode-swift.sh`, before it looks for a toolchain, when the first argument is
  `build`, `test`, or `run`. This covers `bundle.sh` and `typecheck-tests.sh`. Keep
  `format`, help and `--version` allowed. Update its usage text.
- The `portable-check` recipe in the `justfile`, as its first line, because it calls
  `swift` directly.
- Also check before side effects in `Scripts/install.sh` (before signing setup, exempt
  `--check-signing` and `--print-resolved-identity`) and `Scripts/snooze-accept.sh`
  (before `up` creates directories or `rebuild` and `variant` stop the scratch app).
  Otherwise those commands change the Mac before the wrapper refuses the build.

As in `decisions:guarded-recipes` and `decisions:global-install-is-human-only`, this
catches habitual use. It covers marked calls on any Mac. Ordinary unmarked shells and
GitHub runners pass. Raw Swift commands and SSH sessions without a forwarded marker rely
on the rule.

### 2. End a CI run soon after a failed build

In `.github/workflows/ci.yml`, add `steps.build.outcome == 'success'` to `Bundle`
alongside `!cancelled()` and lint success. Lint still runs after a failed build. Failed
tests alone still allow packaging. Keep the downstream conditions and required steps in
`.github/ci-gate.json` unchanged so a green run still proves the bundle was tested.

In the report's two compile failures, `Bundle` through `Install and reinstall` passed
and took 9m32s and 10m32s (runs
[52404245272](https://github.com/bobs-org/bob-mac-capture/actions/runs/52404245272) and
[52864914501](https://github.com/bobs-org/bob-mac-capture/actions/runs/52864914501)).

Update the comment above `Lint Swift formatting` to describe both prerequisites for
`Bundle`.

### 3. Change the rule in `AGENTS.md`

This file is written by hand in a repo without SASE memory, so it needs no memory
decision.

Replace the instructions from “On a host without Xcode” through the offline Mac
paragraph.

- Run `just portable-check` on Linux (athena if necessary), even when working from the
  Mac. On Linux it cannot type-check `Sources/BobMacCapture*` or `Tests/BobMacCapture*`.
  GitHub compiles those through `Scripts/macos-ci-check`. Check the run logs if needed.
- Skip routine builds on Bryan's MacBook (`hypnos`, also `mac`), including direct Swift,
  SSH and monitors, even if an older plan says otherwise. Keep Bryan's checkout and
  `just install` off limits for verification. Use `BOB_MAC_BUILD_BYPASS='<why>'` only
  for a build Bryan explicitly requests there.
- Report unverified macOS targets until CI confirms `Build`. A passed build alone does
  not waive the rest of CI.

Keep the rules that are still true: never land Swift you have not compiled, run
`Scripts/macos-ci-check` before landing and `--landed` after pushing, and never close a
phase while its macOS Build is unverified. Say that a red `Build` or lint step skips the
bundle, launch, and install checks.

> [!decision] mac_use = away For Mac-only changes allow just `Scripts/mac-typecheck`
> after `portable-check`. Only that script may set its own bypass. Fix compile errors on
> exit 1. On exit 2 go straight to CI. Even a pass uses a test stub on hypnos and cannot
> replace CI.

### 4. Update the docs

- `docs/develop/build.md`: state the guard and the bypass next to the recipes. Remove
  "the scratch tree AGENTS.md tells agents to rsync".
- In both that page and `docs/install.md`, clarify that Linux `portable-check` uses PATH
  Swift. Remove "agent scratch builds" from both and the comment in
  `Scripts/install.sh`.
- `docs/develop/ci.md`: correct the "Runs when" row for `Bundle`.

### 5. Add tests

Add `Scripts/test_agent_build_guard.py` to `just check-scripts` and CI's
`Check scripts`. Use only the standard library and offline fixtures. Clear inherited
markers and bypasses, fake `uname` on `PATH` and set `DEVELOPER_DIR` to a missing path
so a missed refusal cannot start Swift. Stub or inspect side effects without touching
the keychain or an actual app.

- Check exit 2 before toolchain lookup for each marker on Darwin, including `build`,
  `test` and `run`. Check early refusal before install or scratch app side effects.
- Cover unmarked human and GitHub shells, empty markers, Linux, format and version
  probes, signing-only queries, and a reason on stderr. Reject blank bypasses.
- Check the guard is first in `portable-check` from the recipe text (CI has no `just`
  setup). Check both test entry points and the exact `Bundle` condition including
  cancellation.

### 6. Only with `mac_use = away`: the type-check script

> [!decision] mac_use = away Skip this step when the answer is `never`.

Add `Scripts/mac-typecheck` and run `Scripts/test_mac_typecheck.py` in both test entry
points above. Use the Python 3.9 standard library for compatibility with
`/usr/bin/python3`. Exit 0 on success, 1 on compile errors and 2 with a reason on a skip
or interruption.

- **Transport.** One SSH session runs the script's source on the Mac. Send a
  length-prefixed compressed tar of current tracked and non-ignored untracked files
  under `Package.swift`, `Sources`, `Tests` and `Scripts` (about 4 MB). Stop on EOF or a
  missed heartbeat. On the Mac itself, skip SSH and keep the local checks.
- **Checks, before the build and every 5 seconds during it.** No keyboard or pointer use
  for 10 minutes (`HIDIdleTime` from `ioreg`), on AC power (`pmset -g batt`), and no app
  keeping the display awake, as a call or a film does (`pmset -g assertions`). Ignore
  Amphetamine in the last one, because it holds that lock all the time. A value that
  cannot be read counts as in use.
- **One build at a time.** Take a nonblocking lock before syncing and hold it through
  cleanup. Skip immediately if busy, as the report recommends. Recheck before compiling.
- **Reused folder** under `~/Library/Caches`. Write only files whose bytes changed and
  delete stale inputs, preserving executability and `.build`. Accept only regular files
  within the cache input paths. Never touch Bryan's checkout.
- **The build.** Run only `Scripts/typecheck-tests.sh`, with `nice`, `caffeinate -i`,
  the guard's bypass, and a 15-minute limit. Give it a dedicated session. On
  interruption, terminate every process in that session and confirm none remains before
  unlocking.

Tests cover each reason to skip, Bryan coming back mid-build, a lost connection, a busy
lock, a child in its own process group, and the file sync.

## Verification

1. Run `just check-scripts` and `just docs-check` side by side. For the latter set
   `BOB_CLI_DIR` to the path from `sase repo open bob-cli -r "Check Mac Capture docs"`
   and follow its memory read so the wrapper skips its fallback clone.
2. Try the guard on the real Mac without building anything:
   `ssh hypnos sh -s < Scripts/refuse-agent-build` must exit 2 and print the message.
   With `BOB_MAC_BUILD_BYPASS=test` set in the remote command it must exit 0. If the Mac
   is offline, say this was not checked.
3. Only for `away`, show a real skip and a real type-check if conditions permit. Never
   force a build or wait for idle. Report any unobserved case.
4. Run `Scripts/macos-ci-check` on the uncommitted changes because the workflow changed.
   Use `/sase_monitor` from the Mac Capture checkout with `-p verify --timeout 6h` for
   both checks. Carry the edits into this first monitor. Confirm `Bundle` passed. The
   two runs above already show the build condition skipping `Test (2/2)`, so avoid a
   deliberate failure.
5. After a pass, stage `Scripts/macos-ci-check --landed` and explicitly declare the
   commit through `/sase_final` with the bead kept open. The host pushes before the
   monitor starts (`decisions:host-owned-completion`,
   `decisions:handoffs-end-through-host-completion`). Finish the bead only after the
   landed check passes.

## Not in this plan

- **Rust builds.** `sase-29g` covers agent builds such as the 51-minute `bob` compile.
  Downloading a prebuilt `sase-core` for SASE's own update would be separate work.
- **A Mac mini.** The report advises waiting for January's GitHub numbers, and this plan
  agrees.

## Finish the bead

Record the return, then close. Summarize the chosen Mac policy, added guard and workflow
change in at most 160 characters. Explain departures from the report and the separate
Rust task in the close note and final response.

```bash
sase bead return sase-29q -o done -s '<one line>' -v '<how Bryan checks it>' -e <commit SHA>
sase bead close sase-29q --note "<what you verified>"
```

For `-v`, in an updated `bob-mac-capture` checkout on the Mac,
`SASE_AGENT=1 Scripts/refuse-agent-build` should exit 2 without invoking Swift.
