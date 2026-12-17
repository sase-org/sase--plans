---
tier: epic
title:
  "Bob loop epic 4 · real mix: research and plan modes, Delegate, Agents dash, and
  life-area opt-in"
goal:
  "Land #agent_research (lead-only binding, canonical file:explicit registration into
  the research-highlights / #ref flow), #agent_plan (plan gate as Needs you, child epic
  as Epic · k/n, opt-in delegated parent close for bob tasks only), Task Card Delegate
  with route and visibility preview, the Agents dash grouped by delegation, and
  multi-store private life-area verification — all inert behind default-off switches
  until rollout-4."
parent_bead: sase-1yx.8
phases:
  - id: core-delegated-close
    title:
      sase-core · opt-in delegated parent close for bob tasks and plan-rejected host
      verdict
    depends_on: []
    size: medium
    description:
      "core-delegated-close: add TaskTypeCloseWire.delegated_parent_close, immutable
      IssueWire.close_on_delegated_child, opt-in Task-parent rollup in
      close_one_and_delegated_parent that refuses rejected/canceled children and
      preserves return withholding, plus plan_rejected and waiting support in
      host_completion_verdict and PyO3 bindings."
  - id: bob-cli-contracts
    title:
      bob-cli · targeted note/line request preview and sparse progress and
      report_artifact keys
    depends_on: []
    size: medium
    description:
      "bob-cli-contracts: add read-only --note/--line targeting to bob agents requests
      and strictly additive schema-1 sparse dispatch keys progress and report_artifact
      on Agent Note v1 (update -O dispatch, list, show, inert boundary, and docs)."
  - id: sase-plan-research
    title:
      sase · delegated task-parent adapters, research-swarm task launch, and clan/report
      read helpers
    depends_on:
      - core-delegated-close
    size: medium
    description:
      "sase-plan-research: ratchet sase-core-revision.txt, wire
      close.delegated_parent_close stamping and bd/land_epic task-parent return
      instructions, support multi-segment #research_swarm launches in sase bead work for
      bob mode=research with lead-only .final bead binding and mandatory canonical
      registration on default and linker paths, and expose read helpers in
      sase.agent.host_completion."
  - id: bridge-research
    title:
      "sase-bob · multi-store visibility, default-off mode switches, ledger v6, and
      #agent_research end to end"
    depends_on:
      - bob-cli-contracts
      - sase-plan-research
    size: medium
    description:
      "bridge-research: build #agent_research first — add default-off bob_sase.modes and
      bob_sase.research config, mode-aware multi-store VisibilityResolver, expanded bob
      task-type modes, append-only ledger v6, BobClient extensions, and research
      intake/draft/claim/harvest/redo verifying canonical file:explicit registration on
      default and linker paths and writing report_artifact."
  - id: bridge-plan-preview
    title:
      "sase-bob · #agent_plan lifecycle, sase bob preview, and life-area sentinel check"
    depends_on:
      - bridge-research
    size: medium
    description:
      "bridge-plan-preview: add #agent_plan intake, size=large drafting, and harvest
      (Needs you on plan gate, Epic · k/n child-epic progress, Failed on
      rejected/canceled children or withheld returns, Review only on settled delivery),
      plus read-only sase bob preview (--task or --note/--line) and sase bob area-check
      for rollout-4."
  - id: plugins-delegate
    title:
      bob-plugins · chip/card progress and report_artifact plus Task Card Delegate with
      route preview
    depends_on:
      - bob-cli-contracts
      - bridge-plan-preview
    size: medium
    description:
      "plugins-delegate: render sparse progress (Epic · k/n with honest Checking
      degradation) and host-attested report_artifact on Agent Chips and Agent Card, and
      add the opt-in Task Card Delegate action (d) behind agent_card.delegate with async
      desktop sase bob preview before writing #agent, #agent_plan, or #agent_research."
  - id: plugins-dash
    title: bob-plugins · the Agents dash grouped by delegation with real zero state
    depends_on:
      - plugins-delegate
    size: medium
    description:
      "plugins-dash: add the opt-in bob-agents Markdown block and Open Agents Dash
      command behind agents_dash.enabled in bob-ledger-tools — pure metadata-cache read,
      grouped by delegation (folding superseded redo chains), ordered Needs you / Failed
      / Ready to review / Held / Running, calm zero state with no badge, and
      keyboard-first Agent Card openers."
  - id: prove
    title:
      sase-bob e2e · cross-repo exit proofs for research, plan, preview, dash, and
      life-area sentinels
    depends_on:
      - bridge-plan-preview
      - plugins-dash
    size: large
    description:
      "prove: real debug bob + source sase/sase-core + sase-research-artifacts +
      bob_research_capture exit proofs covering #agent_research (default and linker
      paths, single research-highlights ADD, missing-registration refusal), #agent_plan
      (tale, epic Epic · k/n, opt-in parent cascade, non-bob untouched,
      rejected/canceled refusal), preview/area-check, and full-surface private life-area
      sentinel checks."
proposed_by: bbugyi200.athena.sase-1yx.8
proposed_with: agy/gemini-4-neon-xhigh
create_time: 2026-12-17 15:30:08
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_loop_epic4_real_mix.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_loop_epic4_real_mix.md)
- **PARENT:**
  [202612/bob_loop_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

# Bob loop epic 4 · real mix

This is the child epic of umbrella phase `sase-1yx.8`
(`plan:202612/bob_loop_umbrella.md`, phase `real-mix`). Its land agent closes it, which
closes `sase-1yx.8` through the phase cascade. Rollout-4 (`sase-1yx.9`) is the only
place any of this installs, turns on, or opens a private life area.

## What Bryan gets (after rollout-4, not before)

1. **`#agent_research` works end to end.** One `#agent_research` tag becomes one `bob`
   delegation (one bead, one grant, one daily-cap debit, one Agent Note — distinct from
   the number and cost of the swarm's researchers). Only the swarm lead
   (`research.<slug>.final`) is bound to the bead. Its canonical plain-Markdown report
   enters the existing `research-highlights` / `#ref` flow with one ADD and carries its
   immutable `file:explicit:<id>` identity on the Agent Note (`report_artifact`). No
   explicit canonical registration means no complete result (`Failed`, never `Review`).
2. **`#agent_plan` works end to end.** One `#agent_plan` tag drafts a `large` `bob` task
   bead bound to the planner. Its `PlanApproval` / `EpicApproval` gate shows as
   `Needs you`, an approved child epic shows as `Epic · k/n`, a rejected plan or
   cancelled child epic shows as `Failed` (never `Review`), and when the child epic
   lands with a recorded return, `close_one_and_delegated_parent` closes the sponsoring
   `bob` task bead and harvest publishes `Review`.
3. **Delegate on the Task Card.** Pressing `d` (or choosing **Delegate**) on an open
   task previews the resolved destination and visibility (`→ sase 🌐` vs `→ body 🔒`)
   from `sase bob preview` **before anything is written**, offers **Do** (`#agent`),
   **Plan** (`#agent_plan`), and **Research** (`#agent_research`), disables ineligible
   modes with their exact refusal reason, and submits by writing the same `#agent*` tag
   through the existing guarded Task Card tag writer.
4. **The Agents dash.** One quiet `bob-agents` page (`dash_agents`, opened via **Open
   Agents Dash**) reading cached Agent Note frontmatter only — zero polling, zero
   subprocesses — showing active delegations in exact attention order: **Needs you**,
   **Failed**, **Ready to review**, **Held**, **Running**. Grouped by delegation
   (folding superseded `next:` redo chains; never listing individual turns or swarm
   workers), with a calm real zero state and no badge when empty.
5. **Private life areas ready for opt-in.** `body`, `cash`, `job`, and `love` remain
   closed until Bryan explicitly picks any of them in `rollout-4`'s multi-select gate
   (default empty). Multi-store visibility checks verify every output repo (`beads`,
   `plans`, `research`, `agents`, `primary`) is `PRIVATE`, and `sase bob area-check`
   plus full-surface sentinel proofs confirm zero private text can ever leak to a public
   store.

## Where things stand (verified 2026-12-17, ~15:15 EST)

Re-verify each contract before editing (umbrella rule 5).

- **Epic 2 (`sase-1yx.4`) is closed and rollout-2 (`sase-1yx.5`) is live on Athena.**
  Athena runs the 60 s `bob_dispatch` routine with
  `dispatch_ok: [bob-cli, sase, sase-spotify, tailnet, dev]` and
  `public_ok: [bob-cli, bob-plugins, sase, sase-spotify, tailnet, dev]`. Live
  `sase bob dispatch status` reports 0 used / 12 left today, 1 historical failed count,
  17 total agent notes, 0 unreturned. Usage is still thin, so umbrella rule 8
  (`decisions:corpus-before-mechanism`) applies: build invariants, contracts, and the
  clean Delegate and Agents dash surfaces; defer usage-tuned UX (listed at the end).
- **Epic 3 (`sase-1yx.6`) just closed inert** (landed 2026-12-17 15:09 EST, ROLLOUT
  MANIFEST in `sase-1yx.6` note #10). Rollout-3 (`sase-1yx.7`) is in progress, so
  `bob_sase.enforcement.enabled`, `feature_flags.approved_launch`, and
  `agent_card.actions` are still `false` live. Anything Epic 4 lands may be installed by
  rollout-3 before rollout-4 runs, so every Epic 4 behavior MUST ship inert behind its
  own default-off switch.
- **Heads at planning time:**
  - `sase`: `6628e7a1d7` (`sase-core-revision.txt` =
    `4d19cad6a719fb38593b529cf1419023824707b3`)
  - `sase-core`: `8e9f9de4`
  - `sase-bob`: `35c3eca`
  - `sase-research-artifacts`: `b9aecfc` (read-only reference; outside Phase 8 fence)
  - `bob-cli`: `81c03362` (installed on Athena: `0.10.0+46.ga495608`; already includes
    Epic 3 verbs and `bob ref create -g/--agent -u/--agent-url`)
  - `bob-plugins`: `b44661ec`
  - `chezmoi`: `3e4c193f` (includes `executable_bob_research_capture` crediting
    `research.<id>.final` + `sase agent url` on linker runs)
- **Life-area repository visibility (verified live via `gh repo view`):** All 24
  repositories for `body`, `cash`, `job`, and `love` (primary plus `--beads`, `--plans`,
  `--research`, `--agents`, and `--attachments-private`) are `PRIVATE`, with no public
  `--attachments` sidecar.

### Repo-by-repo baseline facts

- **`sase-core` (`sase repo open sase-core`):**
  - `close_one_and_delegated_parent`
    (`crates/sase_core/src/bead/mutation/close_remove.rs:638-725`) checks
    `parent.issue_type != IssueTypeWire::Phase` and ignores `Task` parents. It also
    checks only `candidate.status == StatusWire::Closed`, without guarding that the
    child `Plan` closed `Done` rather than `Canceled`/`Superseded`. It already withholds
    auto-close when `parent.close_requires_return && parent.return_record.is_none()`,
    appending an explanatory note (`withheld_parent_ids`).
  - `TaskTypeCloseWire` (`crates/sase_core/src/task_type/spec.rs:94-98`) currently has
    only `require_evidence: bool`. `IssueWire` carries immutable
    `close_requires_return: bool` stamped from it at create time.
  - `host_completion_verdict`
    (`crates/sase_core/src/agent_scan/host_completion.rs:67-169`) maps
    `failed|killed|timeout|lost` to `Failed`, `completed` + settled finalizers to
    `Settled`, pending gate/question to `NeedsYou`, and `latest.running.is_some()` to
    `Running`. It currently maps `done.outcome == "plan_rejected"` to `Unknown` (not
    `Failed`), and does not report whether a no-done/no-running turn has a `waiting`
    marker (e.g. a swarm lead waiting on `%wait` peers or a land agent waiting on
    phases).
- **`sase` (primary repo):**
  - `render_task_prompt` (`src/sase/bead/work_prompt.py:73-102`) already appends `#plan`
    when `size` is `large` or `xlarge`, and `archive_plan_draft`
    (`src/sase/main/_plan_propose_archive.py:67-86`) already stamps `bead: <id>` on
    tales and `parent_bead: <id>` on epics when an active bead proposes a plan.
    `require_epic_parent` (`src/sase/bead/epic_from_plan.py:348-365`) already accepts a
    `Task` bead as `parent_id`.
  - `bd/land_epic` (`src/sase/default_config.yml:2560-2570`) handles `phase` and `plan`
    parents after closing a child epic, but has no instructions for recording
    `sase bead return <parent_id>` before closing a child epic whose `parent_bead` is a
    `task` bead requiring a return.
  - `launch_task_bead_work` (`src/sase/bead/cli_work_task.py:93-453`) currently renders
    one segment named `<task_id>` and rejects `len(results) != 1`.
  - `_live_agent_beads` and `_done_marker_beads`
    (`src/sase/scripts/_bead_task_triage_admission.py:59-77`) already key launch proofs
    by `agent_meta.bead_id`, so binding
    `%id(!final, clan=research.<slug>, bead=<task_id>)` satisfies core `approved_launch`
    proof with no change to the admission journal.
  - `sase/file_hooks/` dispatches `research-highlights` (`sase-research-artifacts`
    `provider.py:108-143`) strictly on `producers: ["commit", "sdd", "finalizer"]` and
    `ops: ["ADD"]`, excluding `*__*.md`, `*_assets/**`, and
    `!research.*.{cdx,cld,grk,mus,gem}`. `sase artifact create` (`producer="artifact"`)
    does not double-fire it.
  - In `sase-research-artifacts` (`xprompts/research_swarm.md:310-323`), lead
    registration (`sase artifact create`) is gated on `{% if run_linker or plan %}`, and
    `tests/test_macro_loading.py::test_research_swarm_defaults_to_three_expanded_agents`
    explicitly asserts `"sase artifact create" not in final` for plain manual swarms.
    `sase`'s research-bead launcher must therefore require registration on the default
    dispatch (`linker=false, plan=false`) without mutating `sase-research-artifacts`.
- **`sase-bob` (`sase repo open sase-bob`):**
  - `config.py` / `default_config.yml` have `dispatch` and `enforcement` blocks; no
    `modes` block yet.
  - `scan.py:52,264-270` unconditionally refuses `agent_plan` and `agent_research` with
    code `later_epic`.
  - `visibility.py:136-144` checks only the `beads` sidecar (falling back to `primary`),
    not `plans`, `research`, or `agents`.
  - `task_types.py:31` defines `BOB_MODES = ("direct",)`.
  - `ledger/schema.py` is at `SCHEMA_VERSION = 5` (append-only migrations v1–v5).
  - `harvest.py` looks up `request.bead_id` directly and has no research-clan or
    child-epic progress/delivery mapping.
  - `cli.py` exposes `status`, `doctor`, `bind`, `refresh`, `scan --dry-run`, and
    `dispatch` (`status|pause|resume|handoff`); no targeted `preview` or `area-check`.
- **`bob-cli` (`sase repo open bob-cli`):**
  - `bob agents requests` (`src/native/agents/requests_cli.rs`) accepts `--task LOCATOR`
    only; tasks without a `^block-id` require computing `path@hex8[~N]`.
  - Agent Note v1 (`src/native/agents/model.rs`, `note.rs`, `cli.rs`, `docs/agents.md`)
    has 11 sparse dispatch keys (`request`, `bead`, `reason`, `observed_at`,
    `host_outcome`, `host_commits`, `host_artifacts`, `size`, `visibility`, `next`,
    `change_request`); no `progress` or `report_artifact` yet.
  - `bob ref create` (`src/native/highlights_ref/create.rs`) already ships `-g/--agent`
    and `-u/--agent-url` (coordinated in `sase-1yx.8` note #1; this workflow owns
    `report_artifact`).
- **`bob-plugins` (`sase repo open gh:bobs-org/bob-plugins`):**
  - `bob-ledger-tools` builds `main.js` from `src/fragments.json`. Agent Chips
    (`142m-agent-chips.js`) and Agent Card (`142n-agent-card-model.js`,
    `271l-plugin-agent-card.js`) gate dispatch actions on shared Bob config
    `agent_card.actions`. Dash blocks follow `bob-stats` (`238-plugin-stats-block.js`)
    and `bob-reading-board` (`244-plugin-reading-board-block.js`).
  - `bob-navigation-hotkeys` builds `main.js` from `src/fragments.json` and owns the
    Task Card (`314-task-card-key-model.js`, `330-task-card-view.js`,
    `353-picker-task-card-tags-commit.js`). Plain key `d` is unbound on the Task Card
    (`Ctrl+D` deletes the selected property).

## Architecture

```mermaid
flowchart LR
  subgraph FOUND["Parallel foundations"]
    core["1. core-delegated-close · M"]
    bobcli["2. bob-cli-contracts · M"]
  end
  sase["3. sase-plan-research · M"]
  bres["4. bridge-research · M"]
  bplan["5. bridge-plan-preview · M"]
  pdel["6. plugins-delegate · M"]
  pdash["7. plugins-dash · M"]
  prove["8. prove · L"]

  core --> sase
  bobcli --> bres
  sase --> bres
  bres --> bplan
  bobcli --> pdel
  bplan --> pdel
  pdel --> pdash
  bplan --> prove
  pdash --> prove
```

_Every `sase-bob` phase and every `bob-plugins` phase is serialized within its repo so
ledger migrations, `harvest.py`, `fragments.json`, and generated `main.js` never
collide._

### 1. `#agent_research` (build first)

- **One delegation = one bead, one grant, one note.** `#agent_research` drafts one `bob`
  task bead `<bead_id>` (`mode: research`, `size: medium`,
  `close_requires_return: true`), claims one Agent Note (`agents/<YYYY>/<bead_id>.md`,
  `mode: research`), consumes 1 daily-cap unit, and grants 1 launch.
- **Lead-only binding & clan naming.** When `sase bead work <bead_id>` launches a `bob`
  `mode=research` task bead, it expands `#research_swarm` from the installed
  `sase-research-artifacts` plugin, rewrites `research.{@1}` to deterministic
  `research.<slug>` (`<slug>` = `<bead_id>` with `.` normalized to `_`, guaranteed
  dot-free so `research.*.{cdx,cld,grk,mus,gem}`, `research.<id>.final`, and
  `research.<id>.linker` match both `research-highlights` and `bob_research_capture`'s
  `r"research\.([^.]+)\.linker"` regex verbatim), prefixes every segment with the routed
  project's VCS workflow (isolating private life-area research strictly to
  `<area>--research`), and puts `bead=<bead_id>` ONLY on `.final`
  (`%id(!final, clan=research.<slug>, bead=<bead_id>)`, preclaiming
  `assignee = research.<slug>.final`). Independent researchers (`.cdx`, `.cld`, etc.)
  carry no `bead=`.
- **Canonical report registration on BOTH default and linker paths** (per `sase-1yx`
  note #2 and `sase-1yx.8` note #1):
  - **Default path (`linker=false, plan=false`):** `sase`'s research-bead prompt
    renderer appends mandatory instructions to `.final`: write
    `<YYYYMM>/<name>/<name>.md`, register it with
    `sase artifact create -p "<abs>" -l "research:<YYYYMM>/<name>/<name>.md"` (yielding
    immutable `file:explicit:<id>`), record `sase bead return <bead_id>` citing both
    `file:explicit:<id>` and `research:<YYYYMM>/<name>/<name>.md`, and close
    `<bead_id>`. Commit triggers 1 `research-highlights` ADD → `bob_research_capture`
    runs `bob ref create -g research.<slug>.final [-u <url>]`.
  - **Linker path (`linker=true`):** `.final` stays the bound lead (`bead=<bead_id>`,
    `assignee=research.<slug>.final`), writes and registers `<name>__final.md` (which
    `research-highlights` ignores — 0 ADDs), and keeps `<bead_id>` open
    (`bead_action: "keep"`). `.linker` publishes `<YYYYMM>/<name>/<name>.md` (1
    `research-highlights` ADD; `bob_research_capture` credits `research.<slug>.final`
    when `sase agent url` resolves, retaining `.linker` on lookup failure), registers it
    with `sase artifact create` (yielding a separate canonical `file:explicit:<id>` from
    `.linker`), records `sase bead return <bead_id>` citing `.linker`'s
    `file:explicit:<id>` and `research:<YYYYMM>/<name>/<name>.md`, and closes
    `<bead_id>`.
- **No registration → no complete result.** Harvest inspects the canonical publisher
  (`.linker` if present in `research.<slug>`, else `.final`) via
  `sase.agent.host_completion` read helpers (`lookup_research_clan`,
  `lookup_research_report`). While researchers, lead, or linker are active with no
  pending gate, the delegation shows `Running`; any pending gate shows `Needs you`; any
  publisher or awaited-researcher failure shows `Failed`. On `settled` + `closed_done` +
  `return_record`, harvest requires an explicit (`explicit=True`) registered
  `file:explicit:<id>` artifact owned by the canonical publisher with a canonical
  non-draft, non-`__final.md` label `research:<YYYYMM>/<name>/<name>.md` that also
  appears in `return_record.evidence`. Missing or non-canonical registration maps to
  `Failed · report not registered`, NEVER `Review`. Verified delivery maps to `Review`
  and writes sparse `report_artifact: file:explicit:<id>` onto the Agent Note.

### 2. `#agent_plan`

- **Draft & launch.** `#agent_plan` drafts one `bob` task bead (`mode: plan`,
  `size: large`, `close_requires_return: true`, `close_on_delegated_child: true`).
  `sase bead work <bead_id>` already appends `#plan` for `large` beads without `%auto`,
  so the planner runs as `<bead_id>` and pauses at `PlanApproval` / `EpicApproval` for
  Bryan (`Needs you`).
- **Opt-in delegated parent close (`sase-core`, `decisions:rust-core-required`).**
  - `TaskTypeCloseWire` gains additive `delegated_parent_close: bool` (default `false`,
    omitted when `false` so existing specs and digests are untouched).
  - `IssueWire` gains immutable create-time `close_on_delegated_child: bool` (default
    `false`, omitted when `false`), stamped by `sase` only when the task type spec opts
    in (`bob` when `bob_sase.modes.plan` is enabled).
  - `close_one_and_delegated_parent` rolls up a closing child `Plan` to a `Task` parent
    ONLY when `parent.close_on_delegated_child` is `true`, the closing child has
    `resolution == Done`, all children are `Closed`, and at least one `Plan` child
    closed `Done`. A `Canceled` or `Superseded` child NEVER closes the parent.
  - Existing `close_requires_return` withholding stays active: if the parent lacks a
    `return_record`, the child epic still closes while the parent stays open with the
    withheld note. `bd/land_epic` teaches land agents to record
    `sase bead return <parent_id>` before closing a child epic whose `parent_bead` is a
    `task` bead requiring a return.
- **Harvest (`Needs you`, `Epic · k/n`, `Review`, `Failed`).**
  - Planner running → `Running`. `PlanApproval`/`EpicApproval` pending → `Needs you`.
  - Plan rejected (`done.outcome == "plan_rejected"`, mapped to `Failed` by
    `host_completion_verdict`) → `Failed · plan rejected`, never `Review`.
  - Tale path (no child `Plan` bead): tracks `<bead_id>` session (`<bead_id>--1`) to
    `settled` + `closed_done` + `return_record` → `Review`.
  - Epic path (child `Plan` bead `<bead_id>.1` exists):
    - Counts direct `Phase` children of the active child epic: `k` = `done`-closed
      phases, `n` = total phases; writes sparse `--progress "Epic · k/n"`.
    - Pending gate on any phase or land agent → `Needs you` (keeping `progress`).
    - Active phases or waiting land agent → `Running` with `progress: Epic · k/n` and
      fresh `observed_at`.
    - Child epic closed `canceled`/`superseded` (with no active/done replacement) →
      `Failed · epic canceled`, never `Review`.
    - Child epic closed `done` + land agent `HostCompletion == settled` + sponsoring
      `<bead_id>` closed `done` with `return_record` → `Review` (or `Review · thin` if
      `no_evidence`). Withheld parent or failed land finalizer → `Failed`, never
      `Review`.

### 3. Multi-store visibility, `sase bob preview`, and life-area `area-check`

- **Multi-store `VisibilityResolver` (`sase-bob/src/bob_sase/visibility.py`).**
  - Required output repos by mode:
    - `direct`: `beads`, `agents`, `primary`
    - `plan`: `beads`, `plans`, `agents`, `primary`
    - `research`: `beads`, `research`, `agents`
  - Fail closed: destination visibility is `private` (`🔒`) ONLY when every required
    output repo for that mode is proven `private`. Any `unknown` store makes the whole
    destination `unknown` (refused/held). Any `public` store makes the destination
    `public` (`🌐`), refusing `private_sources` and projects outside `public_ok`.
- **`sase bob preview --task LOCATOR | --note PATH --line N -f json`.**
  - Strictly read-only; calls `bob agents requests --task` or
    `bob agents requests --note --line`, evaluates routing, multi-store visibility, and
    exposure/mode rules for all three modes (`direct`, `plan`, `research`) in one
    invocation, and returns display names only (`decisions:project-labels-never-keys`).
- **`sase bob area-check <area> [<area> ...] -f json`.**
  - Pre-opt-in gate helper for `rollout-4`. For each requested life area, verifies it
    resolves to an enabled SASE project, verifies every output repo (`primary`, `beads`,
    `plans`, `research`, `agents`, and no public `attachments`) is freshly proven
    `PRIVATE`, and runs an isolated synthetic-fixture sentinel check across `direct`,
    `plan`, and `research` proving zero sentinel leaks to any public store or log.
    Prints aggregate pass/fail JSON only, never vault text.

### 4. Delegate on the Task Card and the Agents dash (`bob-plugins`)

- **Chip & card additions (`bob-ledger-tools`).**
  - `142m-agent-chips.js`: reads sparse `progress` and `report_artifact`. When a
    dispatch run is `running` with fresh `observed_at` and non-empty `progress`, the
    chip renders `● Epic · k/n` (≤ 6 words), still degrading honestly to
    `◌ Checking · seen Nm ago` once `observed_at` passes 3 minutes.
  - `142n-agent-card-model.js` / `271l-plugin-agent-card.js`: shows mode (`Plan` /
    `Research`), `progress`, and `report_artifact` inside the **Host-attested** solid
    box (never inside **Agent says**).
- **Task Card Delegate (`bob-navigation-hotkeys`, behind `agent_card.delegate: true`).**
  - Plain `d` on the Task Card opens the Delegate stage for a single open eligible task
    (disabled on closed tasks, batches, or tasks already carrying an active agent link).
  - Runs desktop `sase bob preview --note <path> --line <line1> -f json` (or `--task`
    when a block ID exists) with generation-token cancellation. Shows
    `Checking destination…` with submit disabled while resolving; fails closed if
    desktop `sase` is unavailable or returns an error.
  - Displays `→ <project> 🔒` (`Private stores`) or `→ <project> 🌐`
    (`Public bead store`) prominently before anything is written, then **Do**
    (`#agent`), **Plan** (`#agent_plan`), and **Research** (`#agent_research`) with
    per-mode refusal reasons disabled. Confirming delegates through the existing guarded
    Task Card tag writer (`353-picker-task-card-tags-commit.js`).
- **Agents dash (`bob-ledger-tools`, behind `agents_dash.enabled: true`).**
  - Markdown code block processor `bob-agents` plus command **Open Agents Dash**
    (opening `dash_agents`, mirroring `bob-stats` / `dash_stats`).
  - Pure metadata-cache scan of `agents/<YYYY>/*.md` (zero polling, zero subprocesses;
    refreshes on `metadataCache.on("changed")`, `vault.on("create"|"delete"|"rename")`,
    and the shared minute tick).
  - **Grouped by delegation:** folds superseded `next:` chains into the active head
    generation; omits settled tasks (`[x]`/`[-]`) and resolved terminal notes
    (`accepted`, `dropped`, `declined`, `unknown`).
  - **Exact section order:** `Needs you`, `Failed`, `Ready to review`, `Held`, `Running`
    (`running` / `Epic · k/n` / `Checking`, then `claimed`/`queued`). Empty sections are
    omitted. When all 5 are empty, shows a calm real zero state
    (`No active delegations`) with **no badge**.
  - Keyboard-first (`↑`/`↓`/`j`/`k`, `Enter` opens Agent Card, `t` opens task, `o` opens
    agent note), display names only, forced-colors and narrow-screen safe.

### What stays inert, and the switches rollout-4 flips

| Surface                                            | Repo                | Default-off switch                                           | What changes before rollout-4                                            |
| -------------------------------------------------- | ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------ |
| Delegated task-parent close                        | `sase-core`, `sase` | `TaskTypeCloseWire.delegated_parent_close` (default `false`) | Nothing: only opted-in `bob` beads when `modes.plan` is on               |
| `#agent_research` dispatch                         | `sase-bob`, `sase`  | `bob_sase.modes.research: false`                             | Nothing: `#agent_research` keeps its refusal row                         |
| `#agent_plan` dispatch                             | `sase-bob`, `sase`  | `bob_sase.modes.plan: false`                                 | Nothing: `#agent_plan` keeps its refusal row                             |
| Agent Note sparse keys + `--note/--line`           | `bob-cli`           | Additive schema-1 flags/keys                                 | Nothing: untouched unless passed                                         |
| Task Card Delegate                                 | `bob-plugins`       | `agent_card.delegate: false` in `bob/config.yml`             | Nothing: Task Card identical even after any `bob plugins sync`           |
| Agents dash                                        | `bob-plugins`       | `agents_dash.enabled: false` in `bob/config.yml`             | Nothing: `bob-agents` inert even after any `bob plugins sync`            |
| Private life areas (`body`, `cash`, `job`, `love`) | `chezmoi`           | Excluded from `dispatch_ok`                                  | Nothing: refused until Bryan picks them in rollout-4's multi-select gate |

## Rules for every phase in this epic

1. **Stay +sase and use `/sase_repo`.** Open `sase-core`, `sase-bob`, `bob-cli`,
   `gh:bobs-org/bob-plugins`, `sase-research-artifacts` (read-only), and `chezmoi`
   (read-only) only through `sase repo open`. Never edit `sase-research-artifacts` or
   `chezmoi` in this epic. Never run a `+dev` agent.
2. **Public by default.** Never put live vault text in any prompt, plan, note, commit,
   test, gate, or log. Use synthetic fixture vaults and counts only.
3. **Land inert** (`decisions:global-install-is-human-only`). No phase runs
   `just install`, `just install-dev`, `sase update`, `bob plugins sync`,
   `chezmoi apply`, or flips any live config switch. Rollout-4 owns all deployment.
4. **The Rust boundary** (`decisions:rust-core-required`). Delegated parent close
   policy, task-type close wire validation, and host-completion verdict logic live in
   `sase-core`; `sase` adapts through `sase_core_rs` and moves `sase-core-revision.txt`
   past the `sase-core` commit.
5. **Repo checks through `sase tool run`** (`decisions:guarded-recipes`,
   `decisions:check-full-is-explicit`). Run each edited repo's `sase tool run check`
   (`npm test` and `npm run docs:check` in `bob-plugins`); never run `just check-full`
   unless repairing a CI failure.
6. **No SASE memory edits** (umbrella rule 12). Never edit anything under any
   `sase/memory/` directory. If your work makes a memory note incomplete or false (such
   as `sase_beads.md` delegated-parent close semantics), record a
   `PROPOSED FOLLOW-UP: [memory] <note> · <correction>` note on your phase bead.
7. **Symvision hygiene.** If `sase-plan-research` introduces public helpers in
   `src/sase/agent/host_completion.py` consumed by `sase-bob` in a later phase, key any
   temporary `--epic-symbol` entry in `sase`'s `Justfile` to this child epic bead (not
   the phase bead) so closing the phase stays green; replace them with
   `# symvision: https://github.com/bobs-org/sase-bob.git` URI pragmas once `sase-bob`
   main consumes them before landing.
8. **Vocabulary and display names.** Use `%o:agent` (never `%a`), "approved launch"
   (never `%auto`), sentence-case state alphabet words, and project display names only —
   never `gh_*` keys (`decisions:project-labels-never-keys`).
9. **No vault edits by agents.** Only `bob` verbs write vault bytes; `bob-plugins`
   writes tags only via Bryan's explicit Task Card confirmation.
10. **Enforcement prerequisite for modes.** When `bob_sase.modes.plan` or
    `bob_sase.modes.research` is `true` while `bob_sase.enforcement.enabled` is `false`
    (or the installed SASE lacks the required Epic 4 APIs), `sase-bob` fails closed
    (doctor error + intake refusal / harvest Checking) rather than falling back to Epic
    2's best-effort Review.

## Phase `core-delegated-close` · sase-core

**Repo:** `sase repo open sase-core` (read its `AGENTS.md` first).

1. **Task-type close policy (`crates/sase_core/src/task_type/spec.rs`, `snapshot.rs`).**
   - Add
     `#[serde(default, skip_serializing_if = "is_false")] pub delegated_parent_close: bool`
     to `TaskTypeCloseWire` (implement `Default` if needed).
   - Ensure a spec with `delegated_parent_close: false` produces the exact same
     canonical JSON and spec digest as before so existing snapshots and tests stay
     unchanged.
   - Add validation/digest/round-trip tests for both `false` (default/omitted) and
     `true`.
2. **Immutable create-time bead stamp (`crates/sase_core/src/bead/`).**
   - Mirror `close_requires_return` across `IssueWire`, `BeadCreateRequestWire`,
     `create.rs`, `jsonl.rs`, `history.rs`, `events/`, `read.rs`, `board.rs`,
     `search.rs`, `work.rs`, and `sase_core_py/src/beads/`: add
     `#[serde(default, skip_serializing_if = "is_false")] pub close_on_delegated_child: bool`.
   - Enforce immutability after create (cannot be flipped via update/replay tampering,
     matching `close_stamp_is_immutable_after_create`).
3. **Delegated parent close in `close_one_and_delegated_parent`
   (`crates/sase_core/src/bead/mutation/close_remove.rs`).**
   - Keep existing `IssueTypeWire::Phase` parent rollup behavior intact.
   - Extend eligibility to
     `parent.issue_type == IssueTypeWire::Task && parent.close_on_delegated_child` when
     `parent.status != StatusWire::Closed`.
   - For a `Task` parent:
     - Require the closing child `Plan` to have
       `resolution == BeadResolutionWire::Done`; a `Canceled` or `Superseded` child
       NEVER closes the parent.
     - Require all children of `parent_id` to be `Closed`, AND at least one `Plan` child
       to have `resolution == Some(BeadResolutionWire::Done)` (so a parent whose only
       children were canceled/superseded never closes `Done`, while a parent whose first
       child was `Superseded` and second child closed `Done` does roll up).
     - Preserve the `if parent.close_requires_return && parent.return_record.is_none()`
       withholding branch: when the parent lacks a return record, keep it open with the
       withheld note while the child epic still closes cleanly.
     - When return is present (or not required), atomically close the sponsoring `Task`
       parent with `resolution: Done` and `close_reason: "delegated work landed"`.
   - Add dual-mode unit and integration tests covering: opted-in `Task` parent with
     return closes `Done`; opted-in `Task` parent without return is withheld with note;
     non-opted-in `Task` parent stays open; `Canceled` child leaves parent open;
     `Superseded` child alone leaves parent open; `Superseded` child + `Done` child
     closes parent; `Phase` parent behavior unchanged.
4. **Host completion verdict updates
   (`crates/sase_core/src/agent_scan/host_completion.rs` and
   `crates/sase_core_py/src/agent_scan/`).**
   - Map `done.outcome` of `"plan_rejected"` (and `"rejected"`) to
     `HostCompletionVerdictWire::Failed` (keeping `result.outcome` verbatim so callers
     distinguish `"plan_rejected"` from generic failure).
   - Add additive `#[serde(default)] pub waiting: bool` on `HostCompletionWire`, set to
     `true` only when
     `latest.done.is_none() && latest.running.is_none() && latest.waiting.is_some()`
     (and no pending gate/question). Never change `verdict` from `Unknown` on a bare
     waiting record; callers combine `waiting` with sibling/phase liveness so an
     abandoned waiter never reads optimistically as `Running`.
   - Add Rust and PyO3 round-trip tests in `host_completion.rs` and
     `sase_core_py/src/agent_scan/tests.rs`.
5. **Verify:** run `sase tool run check` in `sase-core` (fmt, features, clippy
   `-D warnings`, all workspace + PyO3 tests).

**Exit:** all new wire fields are strictly additive, opted-in `Task` parent rollup and
non-delivery guards pass dual-mode tests, `plan_rejected` maps to `Failed`, and
`sase-core` `sase tool run check` is green.

## Phase `bob-cli-contracts` · bob-cli

**Repo:** `sase repo open bob-cli` (read its `AGENTS.md` first).

1. **Targeted note/line lookup on `bob agents requests`
   (`src/native/agents/requests_cli.rs`, `requests.rs`, `requests_tests.rs`).**
   - Add mutually exclusive (with `--task`) read-only options:
     - `--note <PATH>` (vault-relative Markdown path, normalized cleanly, refusing
       parent-traversal/hidden/out-of-vault paths with exit 2 `invalid_locator`)
     - `--line <N>` (1-based line number; `--note` and `--line` require each other)
   - Resolves the task on line `N` of `PATH` (tagged or untagged, with or without a
     `^block-id`, in any lane) and emits the exact same schema-1 JSON shape as
     `bob agents requests --task`:
     `{"ok": true, "schema_version": 1, "request": {...}, "warnings": []}`.
   - Refuses missing note (`task_not_found`), out-of-range line or non-task line
     (`not_a_task`) with exit 2. Never mutates the vault.
2. **Additive sparse dispatch keys on Agent Note v1 (`src/native/agents/model.rs`,
   `note.rs`, `cli.rs`, `dispatch_tests.rs`, `tests.rs`).**
   - Add two sparse dispatch keys to `DISPATCH_KEYS` (after `change_request`, omitted
     from frontmatter when unset, `null` in `list`/`show` JSON, `schema_version` stays
     1):
     - `progress`: inert single-line string, max 40 chars (e.g. `Epic · 2/5`), written
       via `bob agents update -O dispatch --progress TEXT` (empty clears it; over 40
       chars exits 2 `invalid_value`; rejected without `-O dispatch`).
     - `report_artifact`: inert single-line string, max 160 chars (e.g.
       `file:explicit:<id>`), written via
       `bob agents update -O dispatch --report-artifact REF` (empty clears it; over 160
       chars exits 2 `invalid_value`; rejected without `-O dispatch`). Note: per
       `sase-1yx.8` note #1 coordination, this workflow owns `report_artifact` on Agent
       Notes.
   - Verify both pass through the inert boundary (`inert_single_line`) so stray `#tags`,
     `[[links]]`, `[k:: v]`, or `^id` can never become Markdown structure.
   - Verify updates remain idempotent (unchanged `progress`/`report_artifact` leaves the
     file byte-identical with `changed: false`) and older generations never overwrite
     them.
3. **Docs & verification.**
   - Update `docs/agents.md` and CLI reference docs (`docs/reference/cli/agents.md`)
     keeping within bob-cli's docs cap.
   - Run `sase tool run check` in `bob-cli` (including docs check). Never edit
     `Cargo.toml` version or `CHANGELOG.md` (daily train owns releases).

**Exit:** `bob agents requests --note PATH --line N -f json` resolves
untagged/unanchored tasks read-only, `progress` and `report_artifact` round-trip through
`update`/`show`/`list` under `-O dispatch`, and `bob-cli` `sase tool run check` is
green.

## Phase `sase-plan-research` · sase

**Repo:** primary workspace checkout (`sase`). Depends on `core-delegated-close`.

1. **Ratchet `sase-core-revision.txt`** past `core-delegated-close`'s landed commit (per
   `docs/rust_backend.md` / `just ratchet-core-revision`).
2. **Wire `close.delegated_parent_close` → `close_on_delegated_child` stamp.**
   - Add `close_on_delegated_child_for_spec` / `close_on_delegated_child_for_slug` in
     `src/sase/task_types/fields.py` (mirroring `close_requires_return_for_*`).
   - Plumb `close_on_delegated_child` through
     `src/sase/bead/_project_mutations_crud.py`,
     `src/sase/core/bead_mutation_facade.py`, `src/sase/core/bead_wire.py`,
     `src/sase/bead/model.py`, and `src/sase/bead/cli_detail_json.py`.
3. **Update `bd/land_epic` in `src/sase/default_config.yml`.**
   - In the `parent_bead` paragraph (`default_config.yml:2560-2570`), add the `task`
     parent case: when `sase bead read {{ bead_id }}` shows a `parent_bead` that is a
     `task` bead requiring a return (`close_requires_return` / `bob` return contract),
     instruct the land agent to record
     `sase bead return <parent_id> -o done -s "<summary>" -v "<verify>" -e <evidence...>`
     **before** closing `{{ bead_id }}` so `close_one_and_delegated_parent` rolls up the
     parent cleanly in the same close; if the parent was withheld, record its return and
     close it normally.
4. **Multi-segment `#research_swarm` task launch in `sase bead work <task>`
   (`src/sase/bead/work_prompt.py`, `src/sase/bead/cli_work_task.py`,
   `src/sase/bead/work_env.py`).**
   - Detect `issue.task_type == "bob"` and
     `issue.task_type_fields.get("mode") == "research"`.
   - Resolve the `research_swarm` macro via SASE's plugin macro loader; fail cleanly
     with `TaskBeadWorkError` if `sase-research-artifacts` is unavailable.
   - Derive a deterministic, dot-free clan slug from `task_id` (replacing any `.` with
     `_`), giving clan `research.<slug>` and lead `research.<slug>.final` (matching both
     `research-highlights` researcher exclusions and `bob_research_capture`'s linker
     regex).
   - Expand `#research_swarm` with the bead's quoted brief (never evaluating vault text
     as Jinja/macros; passing `linker=true` only when the bead's optional
     `task_type_fields.get("research_linker") == "true"`, default
     `linker=false, plan=false`), then post-process the expanded segments
     deterministically:
     - Rewrite `research.{@1}` → `research.<slug>`.
     - Prefix every segment with
       `_vcs_launch_prefix(vcs_context.vcs_workflow, vcs_context.project_name)` so every
       swarm member runs in the routed project (and private life areas write strictly to
       `<area>--research`).
     - Attach `bead=<task_id>` ONLY to the `.final` lead segment
       (`%id(!final, clan=research.<slug>, bead=<task_id>)`), and preclaim
       `assignee = research.<slug>.final` on `task_id`. Never put `bead=` on researchers
       (`.cdx`, `.cld`, etc.).
     - Append bead-bound delivery instructions:
       - **Default (`linker=false`):** append to `.final` — mandatory
         `sase artifact create -p "<abs-report-path>" -l "research:<YYYYMM>/<name>/<name>.md"`
         even when `linker=false` and `plan=false`, followed by
         `sase bead return <task_id>` citing the returned `file:explicit:<id>` and
         `research:<YYYYMM>/<name>/<name>.md`, followed by `sase bead close <task_id>`.
       - **Linker (`linker=true`):** append to `.final` — stay bound to `<task_id>`,
         register `<name>__final.md` for `.linker`, and keep `<task_id>` open
         (`bead_action: "keep"`); append to `.linker` — after writing and registering
         canonical `<YYYYMM>/<name>/<name>.md` via `sase artifact create`, record
         `sase bead return <task_id>` citing `.linker`'s `file:explicit:<id>` and
         `research:<YYYYMM>/<name>/<name>.md`, and close `<task_id>`.
   - Extend `launch_task_bead_work` (`cli_work_task.py`) to preview, preflight, launch,
     and roll back all expanded segments for multi-segment research tasks, returning
     `TaskWorkResult(task_id=task_id, agent_name=lead_name, ...)`. Keep single-segment
     behavior byte-identical for all other tasks.
5. **Stable plugin read helpers in `src/sase/agent/host_completion.py`.**
   - Add `waiting: bool = False` to `HostCompletion` (populated from
     `host_completion_verdict`).
   - Add `ResearchReportRecord` (`artifact_id`, `ref`, `label`, `agent_name`,
     `source_path`) and `ResearchClanStatus` (`clan`, `lead_name`, `lead`,
     `linker_name`, `linker`, `researchers`, `canonical_report`).
   - Expose `lookup_research_clan(clan: str) -> ResearchClanStatus | None` and
     `lookup_research_report(agent_name: str) -> tuple[ResearchReportRecord, ...]`:
     - Uses `query_agent_artifact_index` + `host_completion_verdict` for all members of
       `clan`, degrading fail-closed to `unknown` on incomplete/unreadable index data.
     - Uses `query_artifact_file_associations` to return only `explicit=True`
       (`file:explicit:<id>`) artifacts whose `label` matches canonical
       `research:<YYYYMM>/<name>/<name>.md` (explicitly rejecting `*__*.md`
       intermediates/drafts and `*_assets/*`), owned by `agent_name`.
   - Key any temporary Symvision `--epic-symbol` entries in `Justfile` to this child
     epic bead (never to this phase bead) until `sase-bob` consumes them.
6. **Tests & verify:** unit/contract tests for create-time stamping, research-swarm
   prompt expansion (both default and linker paths, verifying `sase artifact create`
   present on default dispatch without modifying `sase-research-artifacts`, verifying
   lead-only `bead=`, verifying project VCS prefix isolation), multi-segment rollback,
   and `lookup_research_clan`/`lookup_research_report` (rejecting `__final.md` and
   drafts). Run `sase tool run check` in `sase`.

**Exit:** `sase` `sase tool run check` is green, `sase-core-revision.txt` is ratcheted,
and no `--epic-symbol` entry is keyed to this phase bead.

## Phase `bridge-research` · sase-bob

**Repo:** `sase repo open sase-bob`. Depends on `bob-cli-contracts` and
`sase-plan-research`. **Builds `#agent_research` first** (umbrella Phase 8 order).

1. **Default-off config (`config.py`, `default_config.yml`).**
   - Add `bob_sase.modes:` (`plan: false`, `research: false`) and `bob_sase.research:`
     (`linker: false`). All defaults are `false` (inert).
   - Validate strictly in `parse_config` (bad values fall back to `false` and surface in
     `issues` / `sase bob doctor`).
2. **Multi-store `VisibilityResolver` (`visibility.py`, `scan.py`).**
   - Define mode output stores:
     - `direct`: `("beads", "agents", "primary")`
     - `plan`: `("beads", "plans", "agents", "primary")`
     - `research`: `("beads", "research", "agents")`
   - Add `for_project_mode(project, mode)` (keeping `for_project(project)` compatible
     for direct callers): resolves every required store repo for `project` (sidecar
     remote URL or primary `_slug_from_key`), caches each repo's visibility with
     `CACHE_TTL`, and aggregates fail-closed:
     - `private` ONLY if every required store is proven `private`
     - `unknown` if ANY required store is `unknown` (carrying which store failed in
       `detail`)
     - `public` if none is `unknown` and at least one is `public` (carrying every public
       store name in `detail`).
   - Update `qualify_exposure` and `recheck_destination` to check the request's mode's
     multi-store visibility so a project with a private `beads` sidecar but a public or
     unknown `research`/`plans`/`agents` sidecar NEVER passes as `private`.
3. **Expanded `bob` task type & append-only ledger v6 (`task_types.py`, `ledger/`).**
   - Expand `BOB_MODES = ("direct", "plan", "research")` in `task_types.py`.
   - Add an optional (`required: False`) `data` field `research_linker` (`type: "enum"`,
     `values: ["false", "true"]`) to the `bob` task type; omit it for `direct`/`plan`
     and default `research`, and set `"research_linker": "true"` only when
     `config.research.linker` is `true` so in-flight generations stay immutable and
     `sase` never reads `bob_sase:` config directly.
   - Accept optional `delegated_parent_close: bool | None = None` in `task_type_spec`:
     when `modes.plan` is enabled (and `enforcement` is on), include
     `"delegated_parent_close": True` under `spec["close"]`; when off, omit it so Epic
     2/3 specs stay byte-identical.
   - Add `bob_task_fields(..., mode: str = "direct")` (default `"direct"` for existing
     callers).
   - Add append-only ledger migration **v6** (`ledger/schema.py`, `rows.py`,
     `store.py`):
     - `ALTER TABLE requests ADD COLUMN mode TEXT NOT NULL DEFAULT 'direct'`
     - `ALTER TABLE requests ADD COLUMN lead_agent TEXT`
     - `ALTER TABLE requests ADD COLUMN note_progress TEXT`
     - `ALTER TABLE requests ADD COLUMN report_artifact TEXT`
     - Store `mode` on `reserve(...)` and persist it across redo generations
       (`reactions.py`).
4. **`BobClient` and model extensions (`bob_client.py`, `models.py`).**
   - Add `request_for_note_line(note: str, line: int) -> AgentRequest` calling
     `bob agents requests --note <note> --line <line> -f json`.
   - Add optional `progress: str | None = None` and `report_artifact: str | None = None`
     to `dispatch_update(...)` (`--progress`, `--report-artifact`) and parse both on
     `AgentNote` (optional, defaulting to `None` on older bob builds).
5. **`#agent_research` intake, draft, claim, redo, and harvest (`scan.py`, `intake.py`,
   `draft.py`, `reactions.py`, `harvest.py`, `sase_api.py`, `enforcement.py`).**
   - In `scan.py` / `intake.py`: when `config.modes.research` is `false`, keep the
     `later_epic` refusal. When `config.modes.research` is `true`, require
     `config.enforcement.enabled` (otherwise refuse fail-closed with
     `enforcement_required`: `"research mode needs enforcement enabled"`). Map
     `agent_research` → `mode = "research"`, `size = "medium"`.
   - In `draft.py`: persist `mode="research"` in `bob_task_fields`, write
     research-specific bead description (reminding lead/linker of mandatory
     `sase artifact create` + `file:explicit:<id>` in `sase bead return`), and pass
     `mode="research"` on `bob agents bind --state claimed --origin dispatch`.
   - In `reactions.py`: redo of a `research` request drafts a new `research` generation
     with `derives-from` (preserving `mode` and `size`).
   - In `sase_api.py`: add typed `ResearchClanLookup` adapter over
     `sase.agent.host_completion.lookup_research_clan` / `lookup_research_report` plus
     an in-memory `FakeResearchClan` for unit tests.
   - In `harvest.py`: for `request.mode == "research"`:
     - Derive deterministic clan `research.<slug>` and bound lead
       `research.<slug>.final` (also read `bead.assignee` when populated).
     - Use the lead agent for `_grant_proof` and duplicate checks (1 delegation, never
       treating `.cdx`/`.cld` researchers as duplicate workers!).
     - Query `ResearchClanLookup`:
       - Unavailable / incomplete index → `Checking` (`_write_checking`).
       - Any clan member (`researchers`, `lead`, `linker`) has `verdict == "needs_you"`
         → `Needs you`.
       - Canonical publisher (`linker` if present in clan, else `lead`) is `failed` or
         `finalizer_failed`, OR an awaited researcher failed/died while lead never
         started → `Failed` (never `Review`).
       - Any researcher, lead, or linker is `running` (or lead/linker is `waiting` while
         its awaited peers are still `running`) → `Running` with fresh `observed_at` and
         lead run facts (host/model).
       - Publisher `verdict == "settled"`:
         - Verify `bead.closed_done` and `bead.return_record` (handling `declined`
           return honestly as `Declined`).
         - Verify canonical `file:explicit:<id>` artifact from `canonical_report` owned
           by the canonical publisher (`.linker` on linker path, separate from
           `.final`'s `__final.md`; `.final` on default path), whose `label` is
           canonical `research:<YYYYMM>/<name>/<name>.md` (non-draft, non-`__final.md`)
           AND whose `file:explicit:<id>` is present in `bead.return_record.evidence`.
         - **Missing or non-canonical registration → `Failed · report not registered`**,
           never `Review` and never `review_thin`!
         - Verified registration → `Review` with `report_artifact = file:explicit:<id>`
           written via `bob agents update -O dispatch --report-artifact`.
6. **Tests & verify:** comprehensive unit tests in `sase-bob` covering config defaults,
   multi-store visibility fail-closed cases, ledger v5 → v6 migration, research intake/
   draft/claim/redo, default and linker harvest paths, missing-registration refusal, and
   `sase tool run check` in `sase-bob` (maintaining ≥ 90% coverage).

**Exit:** `#agent_research` works end-to-end under unit/contract tests, stays inert when
`modes.research` is `false`, and `sase-bob` `sase tool run check` is green.

## Phase `bridge-plan-preview` · sase-bob

**Repo:** `sase repo open sase-bob`. Depends on `bridge-research`.

1. **`#agent_plan` intake, draft, redo, and harvest (`scan.py`, `intake.py`, `draft.py`,
   `reactions.py`, `harvest.py`, `sase_api.py`).**
   - When `config.modes.plan` is `false`, keep the `later_epic` refusal. When `true`,
     require `config.enforcement.enabled` (fail closed otherwise) and map `agent_plan` →
     `mode = "plan"`, `size = "large"`.
   - Draft `bob` bead with `mode="plan"`, `size="large"`,
     `bob agents bind --mode plan --size large`, and plan-mode instructions in the bead
     description (telling the planner to propose through `/sase_plan` and reminding any
     child epic's land agent to record `sase bead return <bead_id>` before closing the
     child epic).
   - Redo of a `plan` request preserves `mode="plan"` and `size="large"`.
   - In `harvest.py` for `request.mode == "plan"`:
     - Inspect planner session `<bead_id>` via `HostCompletionLookup`, and inspect
       children of `<bead_id>` in `beads.issues(project)` (finding any child `Plan` bead
       with `parent_id == bead_id`).
     - **Before any child `Plan` bead exists (planner or tale):**
       - `needs_you` → `Needs you` (reason `"plan approval"` when planner has pending
         gate, else `"waiting"`).
       - `running` → `Running`.
       - `failed` with `outcome == "plan_rejected"` → `Failed · plan rejected`, never
         `Review`.
       - `failed` / `finalizer_failed` → `Failed`.
       - `settled` + `bead.closed_done` + `return_record` (tale coder finished!) →
         `Review` (or `Review · thin` if `no_evidence`).
       - `settled` without `closed_done` or without `return_record` → wait if an
         approved child epic is still materializing only while planner is active; once
         planner settled with no child epic and no closed return →
         `Failed · ended without a return`.
     - **Once a child `Plan` bead exists (epic path, using newest child `Plan`):**
       - Compute direct `Phase` children (`issue_type == "phase"`,
         `parent_id == child_epic.id`): `n = len(phases)`, `k = count(done-closed)`,
         `progress = f"Epic · {k}/{n}"`.
       - If child epic closed with `resolution in {"canceled", "superseded"}` (and no
         newer active/done child epic) → `Failed · epic canceled`, never `Review`!
       - If child epic is still open:
         - Check `HostCompletion` of active phase agents and `<child_epic.id>.land`:
           - Any pending gate (`needs_you`) → `Needs you` (preserving `progress`).
           - Any live phase or land agent running (or waiting on live phases) →
             `Running` with `--progress "Epic · k/n"` and fresh `observed_at`.
           - Zero live agents and any phase/land agent `failed`/`finalizer_failed` →
             `Failed` (preserving `progress`).
           - Unreadable/unavailable lookup → `Checking` (never optimistic!).
       - If child epic closed `done`:
         - Check land agent `<child_epic.id>.land` `HostCompletion` (must be `settled`;
           `failed`/`finalizer_failed` → `Failed`, `unknown` → `Checking`).
         - Check sponsoring parent `<bead_id>`: must be `closed_done` with a valid
           `return_record` → `Review` (or `Review · thin` if `no_evidence`, clearing
           active `progress` or writing final `Epic · n/n`). If sponsoring `<bead_id>`
           was withheld (still open without return) → `Failed · ended without a return`,
           never `Review`!
2. **`sase bob preview` (`cli.py`, `commands.py`, `scan.py`).**
   - Add read-only `sase bob preview` accepting either `--task LOCATOR` or
     `--note PATH --line N`, plus `-f text|json`.
   - Calls `bob agents requests --task` or `--note --line`, evaluates `route_request`,
     multi-store `VisibilityResolver`, `task_refusals`, and `qualify_exposure` for all
     three modes (`direct`, `plan`, `research`), and prints schema-1 JSON containing:
     - `route`: `{project, via, note}` (display name only, NEVER `project_key` / `gh_*`
       in user-facing labels) or `null`
     - `visibility`: `private | public | unknown | null`, `visibility_glyph` (`🔒` /
       `🌐` / `?`), `destination_label` (`→ <project> 🔒` or `→ <project> 🌐`)
     - `modes`: `{direct, plan, research}` each with
       `{allowed, tag, size, visibility, refusal}`
   - Never writes to the vault, bead store, or ledger; never leaks vault text in errors.
3. **`sase bob area-check` (`cli.py`, `commands.py`, `visibility.py`).**
   - Add `sase bob area-check <area> [<area> ...] -f json` (read-only against real
     stores; runs synthetic sentinel routing/isolation checks in a disposable `tmp`
     sandbox without touching live vaults or live bead stores).
   - For each named area:
     - Confirms enabled SASE project exists (by display name).
     - Performs a fresh (bypassing stale cache) visibility verification of every output
       repo (`primary`, `beads`, `plans`, `research`, `agents`, and confirms no public
       `attachments` sidecar). Fails closed if any repo is `public` or `unknown`.
     - Verifies synthetic sentinel routing/isolation across `direct`, `plan`, and
       `research` targets only `<area>`'s private stores with zero fallback to public
       projects and zero sentinel text in logs/notifications.
   - Exits 0 when every requested area passes, 1 when any fails; prints aggregate-only
     JSON (`{"ok": bool, "schema_version": 1, "areas": {...}}`).
4. **`sase bob doctor` readiness (`health.py`).**
   - Feature-detect Epic 4 SASE capabilities (`close_on_delegated_child`,
     `lookup_research_clan`/`lookup_research_report`, `#research_swarm` macro) when
     `modes.plan` or `modes.research` is enabled, and check `enforcement.enabled`
     prerequisite.
5. **Tests & verify:** unit tests for plan harvest (tale, epic `Epic · k/n`, pending
   gate, `plan_rejected`, canceled child epic, withheld return), `sase bob preview`,
   `sase bob area-check`, and `doctor` checks. Run `sase tool run check` in `sase-bob`
   (maintaining ≥ 90% coverage).

**Exit:** `#agent_plan`, `sase bob preview`, and `sase bob area-check` are tested and
inert under default config, and `sase-bob` `sase tool run check` is green.

## Phase `plugins-delegate` · bob-plugins

**Repo:** `sase repo open gh:bobs-org/bob-plugins` (read its `AGENTS.md` first). Depends
on `bob-cli-contracts` and `bridge-plan-preview`.

1. **Agent Chips & Agent Card updates (`plugins/bob-ledger-tools/src/`).**
   - `142m-agent-chips.js`: parse sparse `progress` and `report_artifact` in
     `agentNoteFactsFromFrontmatter`. In `agentChipRunningDispatch`, when `observed_at`
     is fresh (≤ 3 min) and `facts.progress` is non-empty, render `● <progress>` (e.g.
     `● Epic · 2/5`, truncated safely to ≤ 6 words); when `observed_at` is stale (> 3
     min), keep honest `◌ Checking · seen Nm ago`! Keep elapsed time and full progress
     in the tooltip.
   - `142n-agent-card-model.js` and `271l-plugin-agent-card.js`:
     - Parse `mode`, `progress`, and `report_artifact` in
       `agentCardFactsFromFrontmatter`.
     - Show non-direct mode (`Plan` / `Research`) in the card context strip beside
       project + visibility + size + host + duration.
     - Render `report_artifact` (immutable `file:explicit:<id>`) as an inert text item
       inside **Host-attested** (solid box, `source: "host"`), never inside **Agent
       says** and never as an agent-authored executable link.
2. **Task Card Delegate action (`plugins/bob-navigation-hotkeys/src/`).**
   - Gate behind shared Bob config key `agent_card.delegate` (default `false`), read
     through `sharedConfigBooleanViaSnapshot` (exact mirror of `agent_card.actions`).
     When `false`, the Task Card has zero Delegate row and `d` stays unbound.
   - When `agent_card.delegate` is `true`:
     - Add a **Delegate** row (key `d`) to the Task Card (`314-task-card-key-model.js`,
       `330-task-card-view.js`, `350-picker-task-card.js`, new focused delegate model +
       stage fragments under 1000 lines each, registered in `src/fragments.json`).
     - Enable only for a single open task without an active agent link (disabled with
       explicit reason on closed tasks, counted/link batches, or tasks already bound).
     - Opening the Delegate stage calls desktop
       `sase bob preview --note <path> --line <line1> -f json` (or `--task <path>#^<id>`
       when a block ID is present) via `execFile` (no shell, bounded timeout,
       generation-token staleness guard, overridable spawner for unit tests).
     - Renders `Checking destination…` with confirm disabled until preview resolves.
     - Displays destination + visibility banner prominently:
       `→ <project> 🔒 · Private stores` or `→ <project> 🌐 · Public bead store` (never
       showing `gh_*` keys).
     - Shows three selectable rows: **Do** (`#agent`), **Plan** (`#agent_plan`),
       **Research** (`#agent_research`) with keyboard shortcuts (`1`/`2`/`3`, arrows,
       `Enter` confirm, `Esc`/`Back` cancel with zero writes). Any mode with
       `allowed: false` is disabled with its refusal reason. Preview error or
       unavailable desktop `sase` keeps confirm disabled (fail closed).
     - Confirming applies the chosen tag through the existing guarded Task Card tag
       writer (`353-picker-task-card-tags-commit.js` / `018-task-line-tags-twin.js`) —
       one undoable write, same request path, replacing any mutually exclusive `#agent*`
       tag cleanly.
3. **Build, docs, and tests.**
   - Run `npm run build` to regenerate `main.js` for both `bob-ledger-tools` and
     `bob-navigation-hotkeys` (never hand-edit `main.js`).
   - Update `docs/agent-chips.md` and `docs/task-card.md`.
   - Add unit tests covering: `Epic · k/n` chip (fresh vs stale `Checking`),
     host-attested `report_artifact` on Agent Card, Delegate off-switch inertness,
     preview banner (`🔒` vs `🌐`), per-mode refusal disablement, fail-closed missing
     `sase`, stale async reply discard, and tag-commit delegation.
   - Run `npm test` and `npm run docs:check`. **Do NOT run `bob plugins sync`** (rule
     3).

**Exit:** `npm test` (including `build:check`) and `npm run docs:check` pass in
`bob-plugins`, and all new UI stays inert when `agent_card.delegate` is unset/false.

## Phase `plugins-dash` · bob-plugins

**Repo:** `sase repo open gh:bobs-org/bob-plugins`. Depends on `plugins-delegate`.

1. **Agents dash pure model (`plugins/bob-ledger-tools/src/` — new fragments ≤ 1000
   lines each, registered in `src/fragments.json`).**
   - Build pure, never-throwing delegation grouping and attention sorting:
     - Read Agent Note frontmatter via `agentCardFactsFromFrontmatter` from cached
       Markdown files under `agents/<YYYY>/*.md` (honoring `agents.folder`).
     - **Group by delegation:** follow `next:` pointers so superseded generations fold
       into their head generation's entry (recording a generation count / history
       indicator rather than duplicate rows). Never create rows per turn or per swarm
       member.
     - Exclude delegations whose bound task line is closed (`[x]`/`[-]`) or whose head
       state is resolved-terminal (`accepted`, `dropped`, `declined`, `unknown`).
     - Bucket active delegations into the exact five attention sections, in order:
       1. `Needs you` (`needs_you`)
       2. `Failed` (`failed`)
       3. `Ready to review` (`review`, `review_thin` — showing `Review · thin` clearly)
       4. `Held` (`held`)
       5. `Running` (`running` including `Epic · k/n` and `Checking · seen Nm ago`,
          followed by `claimed` / `queued` as `Queued`)
     - Sort rows within each section deterministically (newest `state_since` first,
       tie-breaking by stem). Omit empty sections.
     - **Real zero state:** when active count is `0`, return
       `{empty: true, count: 0, sections: []}` and emit **no badge**.
     - Display project labels only (strip/omit `gh_*` via `agentCardProjectLabel`,
       `decisions:project-labels-never-keys`), showing `🔒`/`🌐` visibility, mode pill
       (`Plan`/`Research`), task title (from cached task line when readable, agent links
       stripped), state pill, and elapsed/seen time.
2. **Agents dash block, command, and reactive host (`bob-ledger-tools`).**
   - Gate behind shared Bob config key `agents_dash.enabled` (default `false`), read via
     `sharedConfigBooleanViaSnapshot`. When `false`, `bob-agents` renders a quiet
     disabled placeholder (or stays inert) and exposes no active badge.
   - Register Markdown code block processor `bob-agents` and command **Open Agents
     Dash** (opening `dash_agents`, mirroring `open-stats` → `dash_stats`).
   - Zero polling and zero subprocesses: refresh mounted `bob-agents` blocks reactively
     on `metadataCache.on("changed")`, `vault.on("create"|"delete"|"rename")`, and the
     shared minute tick (only when an active `running` row is mounted), with clean
     teardown via `MarkdownRenderChild`.
   - Keyboard-first interactions: `↑`/`↓` or `j`/`k` move focus across rows, `Enter`
     opens the existing `AgentCardModal` (inheriting `↵`/`r`/`d`/`o` when
     `agent_card.actions` is enabled), `t` opens the bound task note at its block ID,
     `o` opens the Agent Note.
   - Styling (`styles.css`): monochrome-first with shape + words carrying state, honors
     forced colors and reduced motion, stacks cleanly on narrow screens, zero layout
     jitter.
3. **Build, docs, and tests.**
   - Run `npm run build` (`bob-ledger-tools/main.js`).
   - Document `bob-agents` and `agents_dash.enabled` in `bob-plugins/docs/` (updating
     `docs/agent-chips.md` or adding a concise section linked from `docs/nav.yml`).
   - Add unit tests covering: exact 5-section order, redo `next:` chain folding into one
     delegation, closed-task and terminal filtering, `Epic · k/n` and stale `Checking`
     rows, real zero state with no badge, off-switch inertness, keyboard navigation
     (`Enter` → Agent Card, `t` → task, `o` → note), and `gh_*` key suppression.
   - Run `npm test` and `npm run docs:check`. **Do NOT run `bob plugins sync`** (rule
     3).

**Exit:** `npm test` and `npm run docs:check` pass in `bob-plugins`, and Agents dash
stays completely inert until `agents_dash.enabled: true`.

## Phase `prove` · sase-bob e2e, cross-repo (large: plans first)

**Repo:** `sase repo open sase-bob` (extending `tests/e2e/real_sase_*.py` with fresh
debug `bob` from `bob-cli`, source `sase` + `sase-core`, installed
`sase-research-artifacts`, and `chezmoi`'s `executable_bob_research_capture`). Depends
on `bridge-plan-preview` and `plugins-dash`.

Plan this phase's test architecture cleanly first, then implement and run every proof:

1. **Proof 1 — `#agent_research` default path (`linker=false, plan=false`).**
   - Tag an open fixture task with `#agent_research`, run dispatch through real `bob`
     and real source `sase` + `sase-core` (exercising both `approved_launch` and `gate`
     compatibility).
   - Verify `sase bead work <bead>` expands `#research_swarm` with
     `linker=false, plan=false`, binds ONLY `research.<slug>.final` (`bead=<bead>`),
     prefixes every segment with the routed project VCS workflow, and includes the
     mandatory `sase artifact create` instruction on `.final` even with both switches
     off.
   - Simulate `.cdx`, `.cld`, and `.final` completion: `.final` writes
     `<YYYYMM>/<name>/<name>.md`, registers explicit `file:explicit:<id>`, records
     `sase bead return <bead>` citing it, closes `<bead>`, and commits
     `<name>/<name>.md`.
   - Run `research-highlights` filter + real `executable_bob_research_capture` against
     debug `bob` (or fixture `bob ref create`): assert **exactly 1**
     `research-highlights` ADD (0 for drafts), `-g research.<slug>.final` passed, and
     harvest publishes `Review` with sparse `report_artifact: file:explicit:<id>` on the
     Agent Note.
   - **Negative proof:** `.final` closes without `sase artifact create` (or registers
     only a `*__cdx.md` / `*__final.md` intermediate) → harvest refuses `Review` and
     marks `Failed · report not registered`.
2. **Proof 2 — `#agent_research` linker path (`linker=true`).**
   - Bound lead remains `research.<slug>.final` (writes and registers `<name>__final.md`
     → **0** `research-highlights` ADDs; keeps `<bead>` open).
   - `research.<slug>.linker` adds and registers canonical `<YYYYMM>/<name>/<name>.md`
     (separate `file:explicit:<id>` from `.final`'s intermediate → **1**
     `research-highlights` ADD; `bob_research_capture` credits `research.<slug>.final`
     - URL when `sase agent url` resolves and retains `.linker` on lookup failure),
       records `sase bead return <bead>`, and closes `<bead>`.
   - Verify harvest publishes `Review` carrying `.linker`'s canonical
     `file:explicit:<id>` as `report_artifact`.
   - **Negative proof:** `.linker` fails or skips registration → harvest maps `Failed`,
     never `Review`.
3. **Proof 3 — `#agent_plan` end-to-end (tale, epic, reject, cancel, opt-in guard).**
   - `#agent_plan` drafts
     `size=large, mode=plan, close_on_delegated_child=true, close_requires_return=true`.
   - Pending `EpicApproval` → `Needs you`.
   - Approved child epic `<bead>.1` with 2 phases → `Running` with
     `progress: Epic · 0/2` → `Epic · 1/2` → `Epic · 2/2`.
   - Land agent records `sase bead return <bead>` and closes `<bead>.1` `done` →
     `close_one_and_delegated_parent` atomically closes sponsoring `<bead>` `done` →
     harvest publishes `Review`.
   - **Negative proofs:**
     - Ordinary non-opted-in `Task` bead (e.g. `bug` or `bob` without
       `close_on_delegated_child`) with a landed child epic → parent stays OPEN.
     - Opted-in `bob` parent without `return_record` when child epic closes `done` →
       parent stays OPEN with withheld note; harvest maps `Failed`, never `Review`.
     - Rejected plan (`plan_rejected`) → `Failed`, never `Review`.
     - Cancelled child epic (`resolution: canceled`) → parent stays OPEN; harvest maps
       `Failed`, never `Review`.
4. **Proof 4 — `sase bob preview`, `sase bob area-check`, and `bob-plugins` checks.**
   - Verify `sase bob preview --note <path> --line <N> -f json` (no `^block-id`) and
     `--task <locator>` match dispatch routing/visibility byte-for-byte (`→ body 🔒` vs
     `→ sase 🌐`), write zero vault bytes, refuse disabled modes and unknown stores.
   - Verify `sase bob area-check` passes for an all-private fixture area and fails
     closed if ANY one store (`beads`, `plans`, `research`, or `agents`) is public or
     unknown.
   - Confirm `bob-plugins` `npm test` and `npm run docs:check` pass against the fresh
     debug `bob` binary.
5. **Proof 5 — Full-surface private life-area sentinel suite.**
   - Dual-project real-SASE sandbox: private life area (`body` with private `beads`,
     `plans`, `research`, `agents` sidecars) alongside public project (`sase` with
     public sidecars).
   - Inject unique sentinel strings into private `body` task titles, open reqs, excluded
     notes/images, redo feedback, plans, and research reports across all three modes
     (`direct`, `plan`, `research`).
   - Scan EVERY public and shared output surface: public `sase` beads/plans/research/
     agents stores, notifications (`notifications.jsonl`), dispatch ledger
     (`dispatch.sqlite`), approved-launch journal (`approved_launch.sqlite`), CLI
     stdout/stderr, and logs — assert **zero** private sentinel leaks!
   - Verify a `private_sources` task whose parent chain routes to public `sase` is
     refused and never falls back to `sase`.
6. **Read-only `chezmoi` verification.**
   - Open `chezmoi` read-only and verify exact line context for Athena
     `home/dot_config/sase/sase_athena.yml` and shared `home/dot_config/bob/config.yml`
     so the land agent can record exact rollout-4 diffs without mutating `chezmoi`.
7. **Run checks:** `sase tool run check` and `just e2e` in `sase-bob` (isolated bridge
   venv with source `sase` + `sase-core` + fresh debug `bob`).

**Exit:** all 5 exit proofs and full-surface sentinel checks pass green with zero leaks,
and zero live installs or config edits occurred.

## Land agent

This epic has 8 phases (> `bead.big_epic_phase_threshold` of 5), so the land agent runs
at `@xlarge`.

1. **Verify all 8 phases closed `done`** and audit intervening drift across `sase-core`,
   `sase`, `sase-bob`, `bob-cli`, `bob-plugins`, and `chezmoi` (read-only).
2. **Retire Symvision exemptions.** Replace any temporary `--epic-symbol` entries in
   `sase`'s `Justfile` with `# symvision: https://github.com/bobs-org/sase-bob.git` URI
   pragmas once `sase-bob` main consumes the new `host_completion` helpers. Confirm
   `sase bead epic-symbols` is empty and `just symvision` passes.
3. **Verify checks across every edited repo:**
   - `sase-core`: `sase tool run check`
   - `sase`: `sase tool run check` (confirming `sase-core-revision.txt` is past the
     landed `sase-core` SHA)
   - `sase-bob`: `sase tool run check` (≥ 90% coverage) and `just e2e` with fresh debug
     `bob` + source `sase`/`sase-core`
   - `bob-cli`: `sase tool run check`
   - `bob-plugins`: `npm test` and `npm run docs:check`
4. **Triage all `PROPOSED FOLLOW-UP:` notes** through `/sase_new_task`, copying
   `[memory]` proposals onto `sase-1yx.8` for umbrella triage without editing any
   `sase/memory/` file (rule 6 / umbrella rule 12).
5. **Confirm inertness and record the `ROLLOUT MANIFEST` on `sase-1yx.8`.** Confirm no
   install, `bob plugins sync`, or `chezmoi` commit/apply ran, and add this note on
   `sase-1yx.8` (rollout-4's sole input):

   ```text
   ROLLOUT MANIFEST · epic 4 · real mix
   landed:    sase-core@<sha>, sase@<sha> (pin <core-sha>), sase-bob@<sha>,
              bob-cli@<sha> (train tag <vX.Y.Z or pending>), bob-plugins@<sha>
   install:   athena: sase update (rebuilds sase_core_rs), sase-bob reinstall,
              sase service restart, bob train build >= bob-cli@<sha>, bob plugins sync,
              create vault dash_agents.md (`parent: "[[dash]]"`, `bob-agents` block);
              apollo: same installs without enabling dispatch/modes;
              Mac (best-effort): bob train build, sase/sase-bob update (for Delegate
              preview), bob plugins sync
   enable:    prerequisite: rollout-3 live (enforcement.enabled, approved_launch,
              agent_card.actions). Verified read-only against chezmoi@<sha>:
              1) Athena sase_athena.yml: bob_sase.modes.research: true,
                 bob_sase.modes.plan: true
              2) Shared bob/config.yml: agent_card.delegate: true,
                 agents_dash.enabled: true
              3) Rollout-4 multi-select gate input for private life areas
                 [body 🔒, cash 🔒, job 🔒, love 🔒], DEFAULT EMPTY. For each
                 selected area, run `sase bob area-check <area> -f json` FIRST;
                 add to Athena bob_sase.dispatch_ok and bob_sase.private_sources
                 ONLY if area-check passes with visibility=private and sentinels_clean=true.
   exposure:  default none new (optional life areas selected by Bryan: body 🔒,
              cash 🔒, job 🔒, love 🔒 — private stores only)
   live test: sase bob doctor clean; sase bob preview --task/--note on one fixture/dry
              target returns display name + glyph; sase bob area-check clean for every
              selected life area; sase bob dispatch status healthy (counts only, no
              vault text)
   rollback:  sase bob dispatch pause (intake off, harvest keeps running); set
              bob_sase.modes.plan: false and bob_sase.modes.research: false; remove
              any added life areas from dispatch_ok; set agent_card.delegate: false and
              agents_dash.enabled: false; never delete ledger, journal, or any note
   ```

6. **Close this child epic.** Closing it closes `sase-1yx.8` through the phase cascade.
   Never close `sase-1yx`, `sase-1yx.9`, or any other umbrella phase.

## Governing decisions

| Decision                                                                               | How it shapes this epic                                                                                                                                           |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `decisions:rust-core-required`                                                         | Delegated parent close policy, task-type close wire validation, and host-completion verdict (`plan_rejected`, `waiting`) live in `sase-core`; `sase` only adapts. |
| `decisions:host-owned-completion` and `decisions:handoffs-end-through-host-completion` | Research and plan Review wait for settled host completion, recorded returns, and (for research) verified explicit artifact registration.                          |
| `decisions:global-install-is-human-only`                                               | Every install, `bob plugins sync`, and config enablement stays out of build phases and runs only inside rollout-4's gate.                                         |
| `decisions:gates-never-block`                                                          | Plan approval gates pause cleanly as `Needs you`; rollout-4's life-area gate runs `sase bob area-check` inside its gate command.                                  |
| `decisions:plugin-commands`                                                            | `sase bob preview` and `sase bob area-check` stay plugin-mounted `sase bob` subcommands.                                                                          |
| `decisions:project-labels-never-keys`                                                  | `sase bob preview`, Delegate, Agent Card, and Agents dash show project display names only, never `gh_*` keys.                                                     |
| `decisions:corpus-before-mechanism`                                                    | Live Epic 2/3 usage is still thin, so Epic 4 builds invariants, contracts, and core Delegate/dash surfaces while deferring usage-tuned UX (below).                |
| `decisions:guarded-recipes` and `decisions:check-full-is-explicit`                     | Repo checks run through `sase tool run check`; `just check-full` runs only when explicitly repairing CI.                                                          |
| `decisions:helpers-return-roots-declare`                                               | Only each phase's root agent submits final declarations.                                                                                                          |
| `decisions:size-alias-effort-ladder`                                                   | Single-repo implementation phases are `medium`; only the cross-repo real-bob/source-SASE exit proof phase (`prove`) is `large`.                                   |

## Deferred (rule 8: thin live usage)

- Per-mode daily or tick caps (one shared daily/tick cap applies per delegation)
- Mobile Delegate route preview (desktop `sase bob preview` fails closed on mobile;
  mobile users can still tag directly via `g` Tags or `%o:agent*`)
- Custom per-task `#research_swarm` option pickers (`image`, `audio`, `diagrams`,
  `plan`) inside Delegate (default research swarm plus `bob_sase.research.linker` config
  covers both default and linker paths cleanly)
- Filtering/sorting presets or batch actions inside the Agents dash
- Local Highlights chip on Agent Notes (deferred per `sase-1yx.8` note #1; this epic
  retains `report_artifact`)
- Inline gate answering from the Agent Card, status-bar counts, and goal binding (all
  belong to Epic 5, `sase-1yx.10`)

## Out of scope

- Editing `sase-research-artifacts` (outside Phase 8 fence; mandatory default-path
  registration is enforced by `sase`'s research-bead launcher and `sase-bob` harvest)
- Editing any `sase/memory/` file in any repo (umbrella rule 12)
- Any install, `bob plugins sync`, `chezmoi` commit/apply, or live config flip
- Adding any life area (`body`, `cash`, `job`, `love`) to `dispatch_ok` before rollout-4
- Agents writing vault bytes, automatic `[x]`, a new checkbox lane, live Obsidian
  polling, or a second inbox
- Deleting any archive, ledger, journal, or backup
