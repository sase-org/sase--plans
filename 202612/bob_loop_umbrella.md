---
tier: epic
title: Bob → SASE agent loop · epics 2–5
goal:
  "#agent on an open Bob task yields one named SASE worker and a truthful 20-second
  review; each loop epic is built unattended and goes live only through its own rollout
  gate"
decisions:
  child_plans:
    ask:
      Should the xlarge phases' child epic plans auto-approve with their defaults, as
      standard autonomy does today?
    choices:
      auto: Child epics start at once; you are asked only at install and go-live gates
      review:
        Sets autonomy.roles.epic_phase to tale globally; every sase epic's child plans
        wait for you
    default: auto
    why:
      No child epic can reach a live system without a rollout gate, and review pauses
      every sase epic
    answer: auto
  dev_dispatch:
    ask:
      Should dev tasks become dispatchable, as public beads, once tailnet-34 has
      finished the dev rename and publish?
    default: true
    why:
      dev is your main coding area, and the go-live gate labels it 🌐 public before it
      turns on
    answer: true
  delight:
    ask:
      Should this epic also build epic 5 (answer gates from the Agent Card, status-bar
      counts, goal binding)?
    default: true
    why:
      You asked for every remaining epic, and its own go-live gate still lets you keep
      it off
    answer: true
  rails:
    ask:
      Should a rails phase fix the reboot stall and the swallowed gate-failure bugs
      before enforcement builds on them?
    default: true
    why:
      One reboot or one swallowed gate failure could otherwise stall a multi-week run
      unseen
    answer: true
phases:
  - id: prep
    title: Prep · supersede the dev hop-3 planner and give this epic one Bob chip
    depends_on: []
    size: small
    description:
      "prep: stop tailnet-34.4's +dev epic-2 planner request (note, or cancel its
      pending gate), confirm the watcher is retired, bind this epic's land agent to the
      sase:bob task once, and apply child_plans."
  - id: rails
    title: Rails · survive reboots and failed gates for a multi-week run
    depends_on: []
    size: large
    description:
      "rails: re-arm dead WAITING epic runners after a reboot, fix dev-f (killed rows
      and swallowed failed branches), dev-6 (stale sase_core_rs), dev-e (install-dev
      rewrites plugins), and the cross-project bead-wait docs."
  - id: pilot
    title: Pilot · identity live on every host, stuck agent notes settled
    depends_on: []
    size: medium
    description:
      "pilot: verify epic 1 is installed on athena, apollo, and the Mac, settle the
      stuck running agent notes with sase bob refresh, take an aggregate-only scan, and
      gate any missing install (dev-h)."
  - id: dispatch
    title: "Epic 2 · #agent dispatch: one tag becomes one named, gated worker"
    depends_on:
      - prep
    size: xlarge
    description:
      "dispatch: plan and land loop epic 2 as a child epic in bob-cli, sase-bob,
      bob-plugins, and chezmoi only; anchored identity, claim-before-launch, a human
      launch gate per request, harvest, inline refusals, view-only card."
  - id: rollout-2
    title: Go live · epic 2 dispatch on athena
    depends_on:
      - dispatch
      - pilot
    size: medium
    description:
      "rollout-2: one gate installs epic 2, enables the athena routine, and sets
      dispatch_ok; the follow-up runs the live checks and posts one confirmation."
  - id: enforcement
    title: Epic 3 · enforcement, approved launch, honest review, Agent Card actions
    depends_on:
      - dispatch
      - rails
    size: xlarge
    description:
      "enforcement: plan and land loop epic 3; approved launch with core admission in
      sase-core, the return contract and close.require_evidence, Review only after host
      completion, and Agent Card accept, redo, and drop."
  - id: rollout-3
    title: Go live · epic 3 approved launch and the Agent Card
    depends_on:
      - enforcement
      - rollout-2
    size: medium
    description:
      "rollout-3: one gate installs epic 3, drains pending launch gates, then hands
      launch authority to core admission exactly once."
  - id: real-mix
    title: Epic 4 · real mix, plan and research delegation, Delegate, Agents dash
    depends_on:
      - enforcement
    size: xlarge
    description:
      "real-mix: plan and land loop epic 4; #agent_plan through epic land,
      #agent_research through the swarm lead's report, the Delegate action with a route
      preview, the Agents dash, and per-area private opt-in."
  - id: rollout-4
    title: Go live · epic 4 plan and research modes
    depends_on:
      - real-mix
      - rollout-3
    size: small
    description:
      "rollout-4: one gate installs epic 4 and offers private life areas as explicit
      opt-ins (default none)."
  - id: delight
    title: Epic 5 · delight, answer from the card, status counts, goals
    depends_on:
      - real-mix
    size: xlarge
    description:
      "delight: per the delight decision, plan and land loop epic 5 (gateway answers
      from the card, status-bar counts, goal binding only if host binding exists), or
      record the deferral and close."
  - id: rollout-5
    title: Go live · epic 5 delight
    depends_on:
      - delight
      - rollout-4
    size: small
    description:
      "rollout-5: one gate installs epic 5; closes as a no-op if delight was deferred."
proposed_by: bbugyi200.athena.1n5
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 15:40:05
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_loop_umbrella.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/bob_loop_umbrella.md)

# Bob → SASE agent loop · epics 2–5

Bryan writes `#agent` on an open Bob task. About two minutes later the tag has become a
link named after a SASE bead, a worker with that same name is on it, and its result
comes back as a card he can review in 20 seconds and accept with one key. Epic 1
(identity) shipped the names and the manual bind. This epic builds the other four loop
epics in the sase project, as one clan in the Agents tab:

- **Epic 2, dispatch:** the tag becomes a worker.
- **Epic 3, enforcement:** launches and reviews become trustworthy without a human in
  the loop.
- **Epic 4, real mix:** plans and research work too.
- **Epic 5, delight:** answering and glancing get easy.

**Two tracks, so nothing waits on Bryan to build and nothing goes live without him.**

- **Build track:** each `xlarge` phase plans and lands one loop epic as a child epic.
  Everything it lands is inert.
- **Live track:** one small gate phase per epic, answered in order. It is the only place
  anything installs, turns on, or becomes newly exposed. If Bryan is away for weeks, the
  build track finishes and the gates simply wait for him.

```mermaid
flowchart LR
  subgraph BUILD["Build track · unattended"]
    prep["prep · S"] --> d2["Epic 2 · dispatch · XL"]
    d2 --> e3["Epic 3 · enforcement · XL"]
    rails["rails · L"] --> e3
    e3 --> m4["Epic 4 · real mix · XL"]
    m4 --> l5["Epic 5 · delight · XL"]
  end
  subgraph LIVE["Live track · one gate each, in order"]
    pilot["pilot · M"] --> g2{{"Go live 2"}}
    g2 --> g3{{"Go live 3"}}
    g3 --> g4{{"Go live 4"}}
    g4 --> g5{{"Go live 5"}}
  end
  d2 --> g2
  e3 --> g3
  m4 --> g4
  l5 --> g5
```

## Where things stand (verified 2026-12-15, about 15:25 EST)

- **Epic 1 (identity) is closed.** It is the dev store's `beads-2`, which becomes
  `dev-2` after the rename. All ten of its phases are closed, so the reserved `#agent`
  family is ready for dispatch.
- **tailnet-34 owns the dev cleanup and is in progress.** That tailnet epic was created
  at 15:06 from `plan:202612/finish_dev1_rename_and_publish.md`:
  - **Watcher:** retired. The `sase-1n1-beads1-watch` unit is gone, and its directory is
    archived under `~/sase-watch/retired/` (since 15:09).
  - **`sase-1ys`:** closed as superseded (15:14).
  - **tailnet-34.2:** renames `beads-N` to `dev-N` behind a gate.
  - **tailnet-34.3:** makes the dev repos public behind a gate.
  - **tailnet-34.4:** closes `dev-1`, then (step 5) requests a +dev "hop 3" planner for
    epic 2. **This epic supersedes hop 3.** Bryan moved that planning to sase, and a
    second epic-2 planner would duplicate the dispatch phase. `prep` defuses it.
- **Two research recommendations are dropped as overtaken:**
  - **The `dev-rename` phase and its decision:** tailnet-34.2 now does the rename.
  - **The "act today" steps (stop the watcher, re-snooze `sase-1ys`):** both are done.
- **`sase bob status`** (athena):
  - bob `0.9.1+34`, contracts v1
  - `public_ok`: 5 projects
  - routes: 1 override
  - 10 agent notes, 8 of them still `running`. Nothing refreshes them yet.
- **Capture syntax:** `%a` is retired. Capture uses `%o:agent`. Capture refuses agent
  tags from inside an agent, so agents cannot request agents.
- **Autonomy:** `epic_phase` and `epic_land` are both `standard`. Child epics proposed
  by phases auto-approve and take their decision defaults.
- **Phase dependencies:** `depends_on` can name only sibling phases. A dependency on an
  open bead in another project hard-fails the work-plan build.
- **Reference resolution from +sase:** `plan:` refs resolve (machine-local plan store).
  The dev `research:` refs do not, so this plan carries its own brief.

## What epic 1 hands over (the brief)

Verify each field name against the landed code before building on it (rule 5).

- **`bob agents requests -f json`** (`schema_version: 1`) reports:
  - locator, block ID, digest
  - lane, mode, residence
  - parent chain: stem, aliases, `sase_project`
  - snapshot, flags (gmail, recurring, `prj_line`), agent links

  Bulk output omits closed lanes. A targeted `requests --task` still reports a closed
  lane.

- **`bob agents bind --task --agent --expect`:**
  - runs as one vault transaction
  - exits 3 on a digest mismatch
  - consumes the tag, writes the link and one Work Log pickup, and raises the lane to
    `[/]`
- **Agent note v1** (`agents/<YYYY>/<name>.md`) has `origin: bind`.
  - Identity writes `running`, `review`, `review_thin`, `declined`, `failed`, and
    `unknown`.
  - `claimed`, `queued`, `held`, and `needs_you` are reserved for dispatch. The chip
    already maps them.
- **`sase bob scan --dry-run -f json`** reports, without writing anything:
  - route (🔒/🌐), mode, and size (default `medium`)
  - refusal reasons: no route, public store outside `public_ok`, Gmail, recurring,
    `^prj`, Blocked, plan or research mode
- **Macro vs routine:**
  - The `#bob` macro harvests manual launches only.
  - Dispatched workers run through `sase bead work` and never see the macro. Their
    snapshot and return instructions must live in bead fields they read, and a harvest
    routine is their return path.
- **Ownership:**
  - bob-cli writes every vault byte.
  - sase-bob orchestrates. Its package and config key are still `bob_sase`.
  - SASE runs agents and owns admission.
  - bob-plugins displays cached facts.

Frozen calls (do not relitigate):

- **Tags:** the family is `#agent`, `#agent_plan`, `#agent_research`. Only `#agent`
  dispatches before epic 4.
- **Return:** a return block (`return_block = yes`).
- **Bind:** bind raises the lane.
- **Writer host:** athena. Other hosts are read-only for automated writes.
- **Defaults:** default size `medium`. Caps are 12 per New York day, 5 per tick, and a
  hold at 8 unreviewed returns.
- **Task type:** `bob`, with `agent_creatable: false` and `triage.min_plus_ones: 0`.
- **CLI nouns:** `bob agents` and `sase bob`.
- **Settling:** only Bryan settles `[x]`.

Read for depth:

- this plan's research
  (`research:202612/bob_loop_umbrella_epic/bob_loop_umbrella_epic__final.md` and its
  five sibling reports)
- `plan:202612/bob_sase_agent_identity.md`

## The experience (the bar every epic builds to)

### One gesture, one name

```text
- [ ] Restore keyboard focus after search #agent
- [/] Restore keyboard focus after search [[agents/2026/demo-42|🤖 demo-42]]   Queued
- [/] Restore keyboard focus after search [[agents/2026/demo-42|🤖 demo-42]]   Running · 12m
- [/] Restore keyboard focus after search [[agents/2026/demo-42|🤖 demo-42]]   Review
```

_Synthetic fixture task. Chip glyphs come from bob-plugins' existing chip grammar
(`docs/agent-chips.md`). The words are fixed by the table below._

- **The gesture.** `#agent` on any open task, or capture with `%o:agent`, is the whole
  gesture.
- **The pickup.** The tag turns into a single link. The lane rises once, and one Work
  Log pickup line lands. After that the task line never changes again: every later state
  lives in the agent note.
- **One name.** The worker name, bead ID, commit footer, bead page, chip label and card
  header are the same string.
- **Plain Markdown still works.** With plugins off, the line is still readable Markdown
  with a working link.
- **Refusals sit on the task.** They show as a managed child row that explains itself
  and clears itself once the fix is made. There is never a second inbox.

```text
- [ ] Restore keyboard focus after search #agent
    - ⚠️ AGENT: demo is not open for dispatch · add demo to dispatch_ok, or remove the tag
```

### One state alphabet

Every surface uses these words in this order of attention: the chip, card, Agents dash,
status-bar counts, gate titles, and notifications. A state word is always shown, and
color is only a tint.

| Attention | Word                           | Means                                                                             | Bryan's move                     |
| --------- | ------------------------------ | --------------------------------------------------------------------------------- | -------------------------------- |
| 1         | **Needs you**                  | A gate waits on Bryan: a launch (epic 2), a plan approval, or a question          | Open the gate                    |
| 2         | **Failed · reason**            | Host or finalizer failure; never shown as Review                                  | Open recovery                    |
| 3         | **Review** · **Review · thin** | Host-attested done; "thin" names the missing evidence                             | Accept, request changes, or drop |
| 4         | **Held · reason**              | Caps, privacy unknown, route changed, or backpressure; the reason carries the fix | Apply the fix, or nothing        |
| 5         | **Running · 12m**              | Worker observed live                                                              | None                             |
| 6         | **Checking · seen 4m ago**     | Status cannot be proven right now; never optimistic                               | None, or open the run            |
| 7         | **Queued**                     | Claimed and waiting for admission                                                 | None                             |
| —         | **Declined · reason**          | The worker refused the task with a reason                                         | Re-tag after fixing              |

The chip is hidden once Bryan settles the task.

### The Agent Card

```text
┌──────────────────────────────────────────────────────────┐
│ demo-42                                          Review  │
│ Restore keyboard focus after search                      │
│ demo 🔒 · medium · athena · 14m                          │
│                                                          │
│ Esc now returns focus to the row you started on.         │
│ Check it   Open search, move down, press Esc.            │
│                                                          │
│ Host-attested   ✓ completed · 2 commits · 1 artifact ↗   │
│ Agent says      Focus test passed                        │
│                                                          │
│ ↵ Accept & close   r Request changes   d Drop   o Run ↗  │
│ ▸ History                                                │
└──────────────────────────────────────────────────────────┘
```

_Synthetic example. Epic 2 ships the card view-only. Epic 3 adds the actions._

The card's anatomy, top to bottom:

1. The bead ID and the state pill.
2. A context strip: task, project with 🔒/🌐, size, host, and duration.
3. The outcome (at most 160 characters) and one `Check it` line (at most 240).
4. **Host-attested facts, visually separate from the agent's claims.** The trust
   boundary is visible.
5. Keyboard-first actions.
6. History, collapsed.

The card follows the Mail Close Card's muscle memory. Rules for building it:

- **What it reads:** it reads cached note facts only. It never polls, never jitters,
  never animates, and runs no subprocess per chip.
- **Accessibility:** it honors forced colors and reduced motion, and it stacks its
  actions on narrow screens.
- **Opening is harmless:** opening the card never changes anything.
- **Actions:** every action is a guarded `bob` verb or a trusted SASE gate, never an
  agent-authored link.

### Copy rules

- **Words:** sentence case, and at most 6 words in a chip. Never say "error".
- **Names:** show project display names, never `gh_*` keys
  (`decisions:project-labels-never-keys`).
- **IDs:** the bead ID is the only raw ID Bryan ever reads.
- **Refusal rows:** always `⚠️ AGENT: <reason> · <exact fix>`.
- **Gate titles:** start with what Bryan is agreeing to, for example "Launch demo-42?",
  "Go live: epic 2 dispatch", or "Install sase with the rails fixes".
- **Notifications:** one row per failure, with its recovery. Successes are quiet, except
  one ✅ per go-live.

### Reliability invariants (each is an exit-test target)

1. **One request, one bead, one worker.**
   - Draft, claim, and launch are each idempotent.
   - A crash at any boundary converges.
   - An unprovable launch stays visible as Held. It is never re-launched blindly.
2. **Anchored identity.**
   - Before anything durable, bob anchors the request block with a unique block ID under
     lock, guarded by note revision and occurrence.
   - Each delegation generation gets a random request ID.
   - `bob:req:<digest12>` is a lookup key derived from that request ID. Every reuse
     verifies it, and a collision holds.
   - The block digest only detects edits. Twin tasks prove why: in a fixture, locator
     plus digest selected the wrong twin after one write.
3. **One admission authority at every moment.**
   - In epic 2, every launch is a human gate.
   - From rollout-3 on, launches go through core approved launch alone, switched once
     after pending gates drain. Two unattended launchers never coexist.
4. **Truthful status.**
   - Review appears only when the host attests completion: best-effort in epic 2,
     enforced in epic 3.
   - Otherwise the state is Checking, with the last-observed time.
   - An unobserved worker is never shown as Running.
5. **Only Bryan settles `[x]`.**
   - Agents never write the vault.
   - Automated vault writes run only through bob verbs on athena. The `agents.writer`
     pin is scoped to dispatch, refuse, and routine writes, so manual `#bob` binds keep
     working on apollo and the Mac.
6. **Intake stops, harvest continues.**
   - The kill switch stops new intake only. Accepted work still drains and reconciles.
   - Rollback is never destructive.
   - A duplicate launch, a false Review, an unintended settlement, or a privacy incident
     turns intake off automatically and raises one 🚨.
7. **No silent failure.** Every failure produces exactly one notification with a
   recovery action. It comes from a process other than the one that failed.
8. **Exposure is checked before the first durable copy.**
   - Every destination must be in `dispatch_ok`, which is empty by default.
   - A public destination must also be in `public_ok`.
   - Unknown or stale visibility holds.
   - Snapshots carry only the title and selected requirement lines, as inert data. Child
     tasks, personal notes, image paths and mail are left out.
   - A private source never falls back to a public project.
   - Unique sentinel strings verify every output surface: beads, plans, prompts, agent
     archives, gates and logs.

## Rules every phase inherits

1. **Stay +sase.**
   - Every worker is a sase agent.
   - Reach other repos only through `/sase_repo`: `bob-cli`, `sase-bob`, `sase-core`,
     `chezmoi`, and `gh:bobs-org/bob-plugins`. bob-plugins is not a SASE project.
   - Never launch or route a +dev agent.
   - Do not run `sase bob bind`: `prep` binds this epic once.
2. **Public by default.**
   - sase's beads, plans, research and agents sidecars are public.
   - Never put live vault text into a prompt, plan, note, commit, gate or report.
   - Live probes print counts only. Tests and examples use fixture vaults.
3. **Gates are the only way to involve Bryan.**
   - Never use `/sase_questions`.
   - Never end a turn by assigning Bryan work or asking him to relaunch something.
   - Failures reach him as one native notification (`sase notify`) that names the
     recovery.
   - Never end a turn to wait: use `/sase_monitor`.
4. **Leave the dev bead store alone until the rename lands.**
   - Until tailnet-34.2 is closed, run no `sase bead` command that names a dev-store
     bead: no read, note, claim or close. That phase's gate re-runs and asks Bryan again
     if its file list changes after its dry run.
   - Until then, use this plan's absorption map. After it closes, the beads are `dev-N`
     (formerly `beads-N`).
   - When you resolve a dev bead, record a `DEV-CLOSE: dev-<N> · <evidence>` note on
     your own phase bead. The land agent closes it.
5. **Re-verify before planning.**
   - This plan's facts date from 2026-12-15.
   - Each xlarge planner first reads its predecessor's land note, every
     `ROLLOUT MANIFEST` note, and the live state of each contract it builds on.
   - When a wire format changed, re-record fixtures from real output.
   - Facts here went stale within hours on the day this was written.
6. **Scope fences and the Rust boundary.**
   - Each epic's fence is in its phase.
   - Shared behavior lives in sase-core (`decisions:rust-core-required`). sase calls it
     through `sase_core_rs` and moves `sase-core-revision.txt` past the sase-core
     commit.
   - Run each repo's own checks: `just check` through `sase tool run`
     (`decisions:guarded-recipes`, `decisions:check-full-is-explicit`).
7. **Land inert; switch on only in a rollout.**
   - Child epics land code that changes nothing live:
     - routines default off
     - new behavior behind a flag (`sase flag new`; read the `sase_flags.md` memory
       first) or an opt-in config key
     - bob-cli verbs and flags strictly additive, because its release train ships them
       without a gate
   - Installs, chezmoi enablement, flag flips and allowlist changes happen only inside a
     rollout gate (`decisions:global-install-is-human-only`).
   - Each xlarge phase ends with a `ROLLOUT MANIFEST` note.
8. **Evidence-scaled scope.** If the previous epic's live use is thin, build invariants
   and contracts first, defer usage-tuned UX, and list what you deferred.
9. **Vocabulary.**
   - Use `%o:agent`, never `%a`.
   - Say "approved launch", never `%auto`, which already means something else in SASE.
   - Use the state alphabet's words.
   - Quote any YAML title that contains `#`. An unquoted `#agent` once truncated a bead
     title.
10. **Never kill an agent row.** Until rails fixes dev-f, killing a row also kills its
    live gate turn. Wait with `/sase_monitor`.
11. **No-commit turns are intentional.** prep, pilot, the rollouts and the xlarge
    planners may commit nothing to sase themselves. If the host's commit-expectation
    check asks, declare that this was intentional.
12. **No SASE memory edits.** Bryan approves memory changes himself.
    - Nothing under any `sase/memory/` tree changes in this epic: not in sase, bob-cli,
      or sase-bob.
    - When your work makes a memory note false, record a
      `PROPOSED FOLLOW-UP: [memory] <note> · <correction>` note on your own phase bead.
      The land agent files it as a `memory` task bead.
    - dev-7 and dev-8 stay their own memory tasks.

## Gate conventions

Read the `/sase_gate` skill first.

- **Shape:** approve or reject, a show/verify action, a session follow-up, and a
  released workspace.
- **Timeout:** omit `gate_timeout_seconds`, so the gate waits however long Bryan is
  away.
- **Command contract:** the command exits 0 on every path and prints one JSON summary,
  `{"status": "ok|refused|busy|partial|failed", "detail": …}`.
  - A refusal states that nothing changed.
  - This works around dev-f until the rails install is live.
  - Still declare `branches.failed` and `branches.timeout`.
- **Gate text:** IDs, SHAs, counts, display names with 🔒/🌐, and the exact commands.
  Never vault text.
- **Rollout gates are cumulative.**
  - Rejecting one defers it: the phase closes as deferred, and the next rollout gate
    offers everything not yet live.
  - On a failed live check, the follow-up:
    1. rolls back to "intake off, harvest on"
    2. raises one 🚨
    3. stages one "Repair and retry" gate, whose approve follow-up runs as a large
       repair turn

## The rollout manifest (the build-to-live handoff)

Each xlarge phase's child epic lands with this note on the xlarge phase bead. The note
is the rollout phase's only input:

```text
ROLLOUT MANIFEST · epic <N> · <name>
landed:    <repo>@<sha>, …
install:   ordered steps per host (athena; apollo; Mac best-effort)
enable:    config keys, chezmoi changes, flag flips: exact values
exposure:  projects newly dispatchable, each with 🔒/🌐
live test: aggregate-only commands and their pass criteria
rollback:  exact steps; intake off first, harvest keeps running
```

## Decisions

### `child_plans`

> [!decision] child_plans = auto Nothing changes. Each xlarge phase's child epic
> auto-approves under `standard` autonomy and takes its own decision defaults.

> [!decision] child_plans = review `prep` sets `autonomy.roles.epic_phase: tale` in the
> chezmoi-managed SASE config (`/sase_repo chezmoi`) and applies it on athena. It
> records the previous value on this epic's bead, and the land agent restores that
> value. Every sase epic phase's child plan then waits at EpicApproval until this epic
> lands, not just this epic's.

### `dev_dispatch`

When true, each rollout gate, starting with rollout-2, checks two things: tailnet-34 is
closed, and `dev` resolves as a public project. If both hold, the gate proposes adding
`dev` to `dispatch_ok` and `public_ok`, labeled 🌐 ("dev tasks become public beads").
Until then, `#agent` on dev tasks gets the refusal row. When false, `dev` is never
proposed.

### `delight`

> [!decision] delight The `delight` phase plans and lands epic 5, and `rollout-5` gates
> it.

> [!decision] delight = no The `delight` worker records a `DEFERRED:` note listing what
> epic 5 would build and why it waited, then closes its phase. `rollout-5` closes as a
> no-op.

### `rails`

When false, the rails worker records the skipped risks on its phase and closes it.
Enforcement then works around dev-6 by building `sase_core_rs` fresh in its own
checkouts.

## Phases

### Phase 1 — Prep · supersede the dev hop-3 planner and give this epic one Bob chip (`prep`)

**Goal:** the old relay cannot start a duplicate epic-2 planner in +dev, and this epic
has one visible owner on Bryan's `^bob` task.

1. **Read the state.**
   - `sase bead read tailnet-34 tailnet-34.4`
   - `sase gate list -j` for pending launch approvals
   - `sase agent list -a -j` for any agent whose prompt begins "You are the subtask-3
     epic planner in the ^bob handoff chain"
2. **Supersede hop 3. Act on whichever state holds.**
   - **tailnet-34.4 has not reached its hop-3 step:**
     - Add a note to `tailnet-34.4`: hop 3 (step 5's +dev epic-2 planner request) is
       superseded by this epic, so skip step 5 and report it as superseded.
     - Add the same one-line note to `tailnet-34`. Also record that the chain's "each
       lander starts the next planner" requirement
       (`plan:202612/bob_handoff_chain_dev.md`, Hop protocol) is superseded by this
       epic's phase graph.
     - Write the notes with no dev lineage tokens, and name this epic by its sase ID.
   - **A hop-3 launch approval is pending:** cancel it with
     `sase gate cancel --kind … --id … -r "<superseded by this epic>"`.
   - **A hop-3 planner is running, or its EpicApproval is pending:** let the agent
     finish and never kill it. Cancel its pending EpicApproval with the same reason.
   - **A dev epic-2 plan was already approved:** add a `DISCOVERED ISSUE:` note on this
     epic naming it. The dispatch planner treats it as in-flight epic 2 and plans only
     what it does not cover.
3. **Confirm the watcher is retired.**
   - The `sase-1n1-beads1-watch` unit is absent, `~/sase-watch/beads1-v2-handoff/` is
     absent, and no `watch.sh` process is running.
   - This belongs to tailnet-34.1. If it is not done yet, record that and leave it.
4. **Bind one chip.**
   - If `sase bob status` is healthy, run
     `sase bob bind sase:bob <this epic's land agent name>`, taking the name from
     `sase agent list -a -j`.
   - The `^bob` task line then shows one named chip that reads Running until the closing
     report lands.
   - Skip silently on any failure, and mention it in one sentence.
5. **Apply `child_plans`** (see Decisions).
6. Close this phase's bead with a note covering what was found and done.

**Exit:** no path can launch a hop-3 planner unattended, and the watcher state is
recorded.

### Phase 2 — Rails · survive reboots and failed gates for a multi-week run (`rails`)

**Goal:** SASE can carry this epic unattended for weeks. **Fence:** sase and sase-core.
The worker plans first, as a tale or an epic. Reproduce each bug before fixing it.

1. **Reboot stall.**
   - **The bug:** after a reboot, a WAITING epic worker or a pure-wait monitor whose
     runner died is classified dead and skipped, with no notification.
     `_chop_wait_checks_run.py` was the lead's pointer. Recovery is one idempotent
     `sase bead work <epic> --yes` that nothing runs.
   - **The fix, at minimum:** a host-owned pass at boot, or on the scheduler tick, that
     re-arms dead waiters of open epics idempotently and posts one notice per re-arm.
   - Restored waiters keep their names and phase rows.
2. **dev-f, both halves.**
   - Killing an agent row also kills its live gate decision run.
   - An `accepted_failed` gate skips `turn.branches.failed`.
3. **dev-6.** `install-venv` in agent-opened sase checkouts builds a stale
   `sase_core_rs`. 13 tests fail on a clean base. This blocks enforcement's sase-core
   work.
4. **dev-e.** `install-dev` rewrites git, URL and path plugins into bare PyPI
   requirements, which breaks the sase-bob installs the rollouts need.
5. **Docs.** The bead-wait docs say `bead=` waits read only the waiter's own store. The
   code routes full IDs across projects. Read `docs_writing.md` memory first.
6. **Install, without holding the phase open.**
   - Write a `ROLLOUT MANIFEST`.
   - Stage one non-blocking gate, "Install sase with the rails fixes", whose follow-up
     verifies the re-arm on the installed build and posts ✅.
   - Then close the phase. Later rollout gates include this install if it is still
     pending.

**Exit:**

- A simulated dead runner is re-armed with no human.
- dev-f's repro takes the failed branch.
- A fresh agent-opened sase checkout passes the 13 tests.
- `install-dev` keeps a path plugin.

### Phase 3 — Pilot · identity live on every host, stuck agent notes settled (`pilot`)

**Goal:** epic 1 is really live before dispatch rides on it.

1. **Check each host, read-only:** athena, apollo over `ssh apollo`, and the Mac
   best-effort. For each:
   - the `bob` version and its `bob agents` contracts
   - that sase-bob is installed under its new name and registered
   - that plugins are synced
   - `sase bob doctor`
2. **Settle stuck notes.** On athena, run `sase bob refresh` to settle notes whose
   agents have finished (8 `running` today). Report the before and after counts.
3. **Scan.** Run `sase bob scan --dry-run -f json` and record counts by route, mode and
   refusal reason only.
4. **Gate any missing install.**
   - If any host lacks an install or a sync, stage one gate: "Finish identity installs
     on apollo and the Mac".
   - This covers dev-h: the sase-bob rename follow-through, meaning the checkout move,
     chezmoi update and reinstall.
   - Its follow-up re-verifies.
5. **Record.** Add an `IDENTITY LIVE:` note on this phase: per-host versions, doctor
   verdicts and counts. rollout-2 shows it.

**Exit:**

- `sase bob doctor` is clean on athena and apollo. The Mac is best-effort and its result
  is recorded.
- No `running` note remains for an agent that has finished.

### Phase 4 — Epic 2 · #agent dispatch (`dispatch`)

**What Bryan gets:**

1. He tags an open task in a dispatchable project.
2. Within about two minutes (device sync excluded), the tag is a link named after a new
   bead, and a "Launch demo-42?" gate is on his phone.
3. One tap starts the worker.
4. The chip tracks it to Review, Failed, or Needs you.
5. Refusals render inline.
6. Stuck manual-bind notes stop going stale.

**Fence:** bob-cli, sase-bob, bob-plugins, and chezmoi (chezmoi changes are prepared for
rollout-2 only). No sase or sase-core diffs. If a phase needs one, it belongs to epic 3:
show Checking instead and record why. Tracker: the child epic's parent is this phase.

**The pipeline:** an athena routine runs each tick, about every 60 s:

1. **observe**
2. **settle:** two unchanged observations at least 60 s apart, `%o:agent` included. When
   the routine is first enabled, it baselines the existing tags so none of them fire.
3. **qualify**
4. **anchor**
5. **reserve:** in an athena-local transaction, record the generation, destination,
   fingerprint and budget.
6. **draft**
7. **claim**
8. **launch gate**
9. **harvest**

**Seams and the calls to build:**

| #   | Seam              | Call                                                                                                                                                                                                                                                                                                                                                                           |
| --- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Claim             | Extend `bob agents bind` with `--state claimed --origin dispatch` plus the request ID and bead. The worker's rebind adopts the claimed note by request ID and generation: no `-2` note and no second pickup. An exact claim retry returns its prior result.                                                                                                                    |
| 2   | Identity          | Anchor the block ID under lock before drafting. Persist the request ID in both the ledger and the claimed note. Never infer a new generation from a changed digest, a restored tag, a path change or a missing acknowledgement.                                                                                                                                                |
| 3   | Writer pin        | `agents.writer` gates `--origin dispatch`, `refuse`, and routine writes only, through one shared `check_writer` helper.                                                                                                                                                                                                                                                        |
| 4   | Bead              | Create the bead through SASE's Python API, because `agent_creatable: false` refuses the CLI. Declare task type `bob` in sase-bob through `sase_task_types` (default size `medium`). Put the snapshot and return-block instructions in fields the worker actually reads; `body_template` is display-only.                                                                       |
| 5   | Launch            | Call `submit_task_launch_for_project` from `open`, only from the launch gate. At execution the gate re-checks the generation, route, visibility, caps and open task, and refuses on drift (chip: Held · changed). Never move the bead to `ready`: that races TaskTriage. After 24 h held or 2 failed launches, revoke the bridge's authority, then degrade to ordinary triage. |
| 6   | Gate              | One gate per request, titled `Launch <bead>?`. It shows the task title as stored in the bead and `→ <project> 🔒/🌐 · <size>`, with the options Launch and Drop. More than 5 new requests in one tick produce one batch gate instead.                                                                                                                                          |
| 7   | Dedupe            | The `external_ref` lookup spans every status, so dedupe within a project is permanent. A bridge ledger covers moves across projects. A managed refusal-row edit is never new intent.                                                                                                                                                                                           |
| 8   | Closed tasks      | Reconcile from the claim inventory through targeted `requests --task`. A task closed before launch cancels its draft. A task closed mid-run is left to finish, never killed and never reopened.                                                                                                                                                                                |
| 9   | Refusals          | Parameterize the Gmail warning helper by marker. Add `bob agents refuse --task … [--clear]`. The row clears itself once the cause is fixed.                                                                                                                                                                                                                                    |
| 10  | Routine           | A default-off console script under axe routines in sase-bob. Make sure `sase doctor` and `validate` accept the `bob_sase:` keys.                                                                                                                                                                                                                                               |
| 11  | Harvest           | Every tick, read durable records matched by agent name = bead ID, not the 50-row agent list. Map best-effort host outcomes to Needs you, Failed or Checking. Also refresh manual `origin: bind` notes. Hard gating of Review is epic 3's.                                                                                                                                      |
| 12  | Routing           | Order: override, then `sase_project:`, then note stem, then aliases. On ambiguity, refuse and name the candidates. Persist the destination identity, and re-check it before every write and launch.                                                                                                                                                                            |
| 13  | Exposure and caps | Invariant 8. Caps of 12 per day (durable across restarts) and 5 per tick, and hold intake at 8 unreviewed returns. A midnight restart must not resurrect duplicates.                                                                                                                                                                                                           |
| 14  | Kill switch       | Intake off, harvest on (invariant 6).                                                                                                                                                                                                                                                                                                                                          |

**Also in this epic:**

- reserved-state chip labels: Queued, Needs you, Held · reason, Checking
- the view-only Agent Card
- bob-plugins' tests running from agent-opened checkouts (dev-d)
- the agent-request refusal for other direct writers (dev-a)
- true run facts on agent notes (dev-c)
- agent-link leaks into agenda and timer text (dev-g)
- dev-3, dev-4, dev-5 and dev-b, only if they block bob-cli's checks or its docs cap

**Exit:** a crash-boundary suite on a fixture vault converges every case to one bead and
one worker, with zero cross-task claims. The cases are:

- crash after the draft
- crash between bob's two file writes
- crash after the claim
- crash around the launch acknowledgement
- double submit
- digest race
- restored tag
- identical twins
- two writers
- budget-boundary restart at midnight
- public-store refusal
- task closed mid-flight

The privacy sentinel suite must also pass on every output surface. Tag-to-link time must
be at most about 2 minutes under fixture timing.

**Left for later epics:** approved launch, the return role, card actions, redo, the plan
and research modes, Delegate, the dash, life areas, the gateway, the status bar, and
goals.

### Phase 5 — Go live · epic 2 dispatch on athena (`rollout-2`)

Run the rollout procedure (below) with this content:

- **Installs:** the bob-cli train version on every host, the sase-bob install, and
  `bob plugins sync`.
- **Routine:** athena's chezmoi enablement of the routine. This is athena only, and the
  writer pin is the second lock.
- **Allowlist:** `dispatch_ok` covers the coding projects already in `public_ok`, each
  listed with 🌐/🔒. It also covers `dev` per `dev_dispatch`.
- **Pilot:** the pilot's `IDENTITY LIVE:` summary.
- **Rails:** the rails install, if it is still pending.

**Live checks (aggregate-only), all of which must pass:**

- `sase bob doctor` is clean.
- The routine's first ticks run clean, with the baseline taken.
- Zero launches happened without a gate.
- Harvest has settled every stale note.

The ✅ notification ends with what Bryan can now do: "Tag any open task in <projects>
with #agent". Agents cannot create a live request (capture refuses agent tags), so the
first real request is Bryan's.

### Phase 6 — Epic 3 · enforcement (`enforcement`)

**What Bryan gets:**

- `#agent` launches with no gate, under caps he controls.
- A close without a return is refused.
- Review appears only after the host finishes.
- The card's `↵` / `r` / `d` actions work.

**Fence:** sase-core, sase, sase-bob, bob-cli and bob-plugins. **Build:**

1. **Approved launch in sase-core.**
   - It is a per-bead grant with provenance: by, via (`bob-tag`), request ID,
     generation, and time.
   - Only the trusted bridge or a human can set it. It is refused inside agents, and no
     task type, note or model-authored field can grant it.
   - Admission happens on the TaskTriage tick: kill switch, all dependencies closed
     (fixing the missing check on every launch surface), daily cap, 5 per tick, and hold
     at 8 unreviewed.
   - An idempotent reservation is keyed by project and request, and unknown submissions
     persist as reserved until resolved.
   - It sits behind a beta flag (`sase flag new`).
2. **The return contract.**
   - Add a `return` field role: outcome, summary, verify, and evidence refs, or a stated
     reason that evidence is absent.
   - Add `close.require_evidence`, opt-in per task type.
   - It is validated **before `/sase_final` accepts a close manifest**, so the agent
     gets a teaching error while still alive
     (`decisions:handoffs-end-through-host-completion`). It is re-enforced on close.
   - It covers the no-code, staged-handoff, delegated-land and recovery paths. A missing
     return never falls back to `review_thin`.
3. **Review only after host completion.**
   - Review publishes only for the current generation, once its finalizers succeed and
     no gate is pending.
   - A finalizer failure renders Failed, never Review.
4. **Card actions.**
   - **Accept & close** is Bryan's `[x]` through a guarded bob verb.
   - **Request changes** captures feedback, then mints a new generation bead linked
     `derives-from`, keeping the prior note.
   - **Drop.**
   - Double presses coalesce.
5. **The authority handoff,** which rollout-3 executes. Write it as code plus a runbook:
   drain the per-launch gates, flip the flag, then the bridge stops offering launch
   gates. Compatibility covers notes and dispatches already in flight.

Move `sase-core-revision.txt` forward once the sase-core work lands.

**Exit:**

- A close without a return is refused.
- A finalizer failure never shows Review.
- A request can never be launched by both authorities (a replay test).
- A redo keeps the history and advances only the current generation.

### Phase 7 — Go live · epic 3 approved launch and the Agent Card (`rollout-3`)

Run the rollout procedure with this content:

- **Installs:** sase, sase-core and the plugins.
- **Authority handoff:**
  1. Wait with `/sase_monitor`, inside the gate command, until no per-launch gate is
     pending.
  2. Flip the approved-launch flag.
  3. Turn off the bridge's launch gates.
- **Live checks:** the flag is on, the bridge offers no launch gates, and one admission
  dry-run reports clean predicates.

### Phase 8 — Epic 4 · real mix (`real-mix`)

**What Bryan gets:** delegation for the work he actually assigns. In the earlier loop
study, research was the majority of in-progress tasks.

**Fence:** sase-core, sase, sase-bob, bob-cli, bob-plugins and chezmoi. **Build:**

1. **`#agent_research`.**
   - Bind the swarm lead only.
   - Its canonical report goes into the existing research-highlights / `#ref` flow,
     carrying the immutable artifact identity.
   - No registration means no complete result.
   - One delegation is distinct from the number and cost of its workers.
   - Build this first.
2. **`#agent_plan`.**
   - Bind the planner. The plan gate shows as Needs you, the epic shows as `Epic · k/n`,
     and the result arrives as Review.
   - Extend `close_one_and_delegated_parent` in sase-core so a landed child epic closes
     its sponsoring `bob` task bead. Today it rolls up only phase parents. Make it
     opt-in for `bob` parents only.
   - A rejected or cancelled child never counts as delivery.
3. **The Delegate action** on the task card: Do, Plan or Research.
   - Show the resolved destination and its visibility (`→ sase 🌐` vs `→ body 🔒`)
     before anything is written.
   - It submits through the same request path.
4. **The Agents dash:** Needs you, Failed, Ready to review, Held, Running, in that
   order. Group by delegation, never by turn or swarm member. Show a real zero state
   with no badge.
5. **Life areas.** Private life areas (body, cash, job, love) become dispatchable only
   through rollout-4's opt-in, one area at a time. Test every output destination with
   sentinels first.

**Exit:**

- The plan and research modes complete end to end on fixtures.
- There are zero sentinel leaks to public stores.
- Land closes the parent task bead only for an opted-in `bob` parent.

### Phase 9 — Go live · epic 4 plan and research modes (`rollout-4`)

Run the rollout procedure. The gate declares a multi-select input of life areas,
**default empty**. Each selected area is added to `dispatch_ok` only after its sentinel
check passes.

### Phase 10 — Epic 5 · delight (`delight`)

This phase follows `delight` (see Decisions). If true:

- **Answer gates from the Agent Card** through the authenticated SASE gateway, using the
  original gate ID, version and options.
  - The stale, already-answered, disconnected, unauthorized and double-tap cases are all
    safe before inline answers are offered.
  - Credentials stay out of synced notes.
  - Mobile has a fallback.
- **Status-bar counts** such as `🤖 2 · ? 1 · ✓ 3` (Running · Needs you · Review). Each
  count opens its filtered queue, and the zero state shows nothing.
- **Goal binding:** show a goal only when host binding at spawn exists by then
  (`decisions:goals-host-binds`, `decisions:goal-ledger`). Never build a parallel
  binder, and never auto-settle a goal.

The planner may narrow this scope, and must list what it declined.

### Phase 11 — Go live · epic 5 delight (`rollout-5`)

Run the rollout procedure, or close as a no-op if delight was deferred.

### The rollout procedure (rollout-2 to rollout-5)

1. **Gather.** Read the predecessor's `ROLLOUT MANIFEST` and every earlier manifest not
   yet live. Gates are cumulative.
2. **Prepare.**
   - Confirm each landed SHA is on origin.
   - Dry-run every step that supports it.
   - Prepare any chezmoi commit in a temp clone, without pushing it.
3. **Stage one gate,** "Go live: epic N · <name>". Its body has:
   - a one-sentence outcome
   - per-host changes
   - the exposure list with 🔒/🌐
   - the live checks
   - the rollback
   - for the first gate only, the pilot summary
4. **On approve,** the follow-up:
   1. applies the steps
   2. runs the live checks (aggregate-only)
   3. posts one ✅
   4. notes the results on the phase, then closes it
5. **On reject,** close the phase as deferred. The next gate carries it forward.
6. **On a failed check,** follow the gate conventions.

## Land agent

This epic has 11 phases, which is above `bead.big_epic_phase_threshold`, so the land
agent runs at `@xlarge`.

1. **Triage follow-ups.** File every `PROPOSED FOLLOW-UP:` note through
   `/sase_new_task`, including the `[memory]` ones as `memory` tasks.
2. **Close the dev beads.**
   - Execute every `DEV-CLOSE:` note once tailnet-34.2 is closed. If it is still open,
     wait with `/sase_monitor`.
   - Close each dev bead with its evidence.
3. **Restore autonomy.** If `child_plans = review`, restore `autonomy.roles.epic_phase`.
4. **Write the closing report.**
   - Write it in the sase research sidecar, under
     `<YYYYMM>/bob_loop_umbrella_epic/bob_loop_closing_report.md`.
   - Include one figure made with the `/mermaid_diagrams` skill, showing each epic as
     built and live, deferred, or not live.
   - Include a measures table (aggregate) and what was deferred and why.
   - Register it with `sase artifact create`.
5. **Close this epic.** Closing makes the `^bob` chip flip to Review.

## Measures and stop conditions

- **Tag-to-link time:** about 2 minutes under 60 s polling, measured from the first
  synced observation.
- **After about 30 dispatches, compare:**
  - first-return acceptance
  - review minutes
  - redo rate
  - evidence quality by mode
- **Below about 40 % first-time acceptance:** fix the handoff before raising any cap.
  Review capacity, not launch speed, is the binding constraint.
- **Stop triggers:** a duplicate launch, a false Review, an unintended settlement, or a
  privacy incident.
  - Intake turns off automatically, and one 🚨 is raised (invariant 6).
  - The next rollout gate shows the incident and offers no expansion.

## Identity follow-up absorption map

Each bead is named here by its post-rename `dev-N` ID. Before the rename, it is
`beads-N`.

| Bead  | What                                                                      | Goes to                                          |
| ----- | ------------------------------------------------------------------------- | ------------------------------------------------ |
| dev-3 | bob-cli glossary fails `just docs-check`                                  | dispatch, only if it blocks                      |
| dev-4 | bob-cli SVG swap test flake                                               | dispatch, only if it blocks                      |
| dev-5 | bob-cli prose_rules proptest counterexample                               | dispatch, only if it blocks                      |
| dev-6 | stale `sase_core_rs` in agent-opened sase checkouts                       | rails                                            |
| dev-7 | bob-cli decision records for the identity loop                            | not absorbed (memory; rule 12)                   |
| dev-8 | sase-bob memory bootstrap                                                 | not absorbed (memory; rule 12)                   |
| dev-9 | bob-mac-capture `agent_request` span                                      | not absorbed (outside every fence)               |
| dev-a | agent-request refusal for other direct writers                            | dispatch                                         |
| dev-b | bob-cli docs cap headroom                                                 | dispatch, if its docs hit the cap                |
| dev-c | true run facts on agent notes                                             | dispatch (harvest)                               |
| dev-d | bob-plugins tests ENOENT outside a bob-cli layout                         | dispatch                                         |
| dev-e | `install-dev` rewrites plugins to PyPI                                    | rails                                            |
| dev-f | killed row kills its gate turn; `accepted_failed` skips the failed branch | rails                                            |
| dev-g | agent links leak into agenda and timer text                               | dispatch                                         |
| dev-h | sase-bob rename follow-through on apollo and the Mac                      | pilot                                            |
| dev-i | dev memory: never assign Bryan work                                       | not absorbed (rule 3 already binds every worker) |

## Governing decisions

| Decision                                                                               | How it shapes this epic                                                                        |
| -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `decisions:rust-core-required`                                                         | Shared admission, return and close logic lives in sase-core.                                   |
| `decisions:plugin-commands`                                                            | `sase bob` stays a plugin-mounted command.                                                     |
| `decisions:global-install-is-human-only`                                               | Every install runs inside a gate.                                                              |
| `decisions:host-owned-completion` and `decisions:handoffs-end-through-host-completion` | Return validation runs before `/sase_final` accepts a close. Review waits for host completion. |
| `decisions:helpers-return-roots-declare`                                               | Only root agents declare.                                                                      |
| `decisions:gates-never-block`                                                          | Gates end turns, and continuation is a follow-up.                                              |
| `decisions:project-labels-never-keys`                                                  | Surfaces show project names, never directory keys.                                             |
| `decisions:corpus-before-mechanism`                                                    | Evidence-scaled scope (rule 8).                                                                |
| `decisions:size-alias-effort-ladder`                                                   | Support phases get honest sizes, not blanket `xlarge`.                                         |
| `decisions:goals-host-binds` and `decisions:goal-ledger`                               | Epic 5's goal work.                                                                            |
| `decisions:guarded-recipes` and `decisions:check-full-is-explicit`                     | Verification runs through `sase tool run`, and `just check-full` only when asked.              |

## Expected end state

- **Dispatch works end to end.** `#agent` on an open task in a dispatchable project
  becomes one named worker under approved launch, and its truthful result shows on the
  task line and the card.
- **Every failure is visible.** It appears as one state word, one inline row, or one
  notification.
- **Plan and research delegation work.**
  - `#agent_plan` closes its task bead through epic land.
  - `#agent_research` returns one canonical report into the `#ref` flow.
  - Delegate previews the route before writing.
  - The Agents dash groups work by attention.
- **Epic 5 (if `delight`):** gates can be answered from the card, and the status bar
  shows counts.
- **SASE runs unattended.** It survives reboots and failed gates. No custom watcher or
  relay hop remains.
- **The record is complete.** Every rollout gate is answered: live or deferred. Every
  dev follow-up is closed or filed. One closing report exists.

## Out of scope

- **Never build:**
  - agents writing the vault
  - automatic `[x]`
  - a new checkbox lane
  - live Obsidian polling
  - a second inbox
- **Not part of this epic's structure:** a second parent epic, or a standing research
  phase.
- **tailnet-34's work:** the dev rename, the dev publish, and `dev-1`'s close.
- **Never run:** any +dev agent.
- **SASE memory edits** in any repo (rule 12).
- **Archives and backups:** deleting any archive or backup.

## Sources

- `research:202612/bob_loop_umbrella_epic/bob_loop_umbrella_epic__final.md` and its five
  sibling reports: the design, the decisions, and the product bar.
- `plan:202612/bob_sase_agent_identity.md`: the epic 1 contracts.
- `plan:202612/finish_dev1_rename_and_publish.md`: tailnet-34, which owns the rename and
  publish and carries hop 3.
- `plan:202612/bob_handoff_chain_dev.md`: the relay chain this epic supersedes.
- The dev roadmap (`dev2_successor_epics.md`, read through `/sase_repo` from
  `gh:bbugyi200/dev--research`): the readiness gates, the 12 seams, and the frozen
  calls.
- Live checks at about 15:25 EST:
  - `sase bead read sase-1ys tailnet-34 tailnet-34.4`
  - `sase bead list` (dev)
  - `sase bob status`
  - `sase autonomy list`
  - `systemctl --user` and `~/sase-watch/`
