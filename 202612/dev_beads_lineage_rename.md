---
tier: tale
size: medium
title: Rename the dev store's beads-N epics to dev-N and switch its prefix to dev
goal: "The dev project's beads-1 and beads-2 epics, and any other beads-N lineage in
  that store, are dev-N everywhere SASE reads or routes them, and dev's bead store mints
  dev-N from now on.

  "
decisions:
  actstat_prefix:
    ask:
      Also fix actstat's key-leaked bead prefix (no beads minted yet) in the same gated
      push?
    default: true
    why: Same bug class, no beads to rename, one config line
    answer: true
proposed_by: bbugyi200.athena.1ms.f0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 00:06:24
status: wip
---

# Plan: Rename the dev store's beads-N epics to dev-N and switch its prefix to dev

## Context

**Nothing has been migrated yet.** As of 2026-12-14 the `dev` bead store (sidecar
`bbugyi200/dev--beads`) holds:

- `config.json`: `{"issue_prefix": "beads", "next_counter": 3, "owner": ""}`
- `events/streams/beads-1.jsonl` (15 events) and `events/streams/beads-2.jsonl` (42
  events)

Both epics are running:

- `beads-1` "Purge Spotify data, then make bbugyi200/dev and its sidecars public", with
  phases `beads-1.1`–`beads-1.3` and `beads-1.land`.
- `beads-2` "Bob → SASE agent loop, epic 1", with phases `beads-2.1`–`beads-2.10` and
  `beads-2.land`. Its phase agents work in the sase, bob-cli, bob-sase, chezmoi,
  bob-plugins and dev repos.

The only rename follow-up is task `sase-1ys`. It is snoozed, waits only on `beads-1`,
and names `beads-2` only through a generic "any other beads-N" line.

**Why beads-2 got the wrong prefix, and why more will follow.** `beads-2` was minted at
22:21 EST. The forward fix (sase commit `6fddea8e51`,
`plan:202612/bead_store_prefix_first_mint.md`) landed at 22:57 EST. That fix would not
have helped anyway: it persists a project-derived prefix only when a store has **no**
`config.json`. `dev`'s file has existed since `beads-1` was minted, and it says `beads`,
so every `dev` epic is minted as `beads-N` until this migration switches the prefix.
`research.9e.mus` is already researching the next `dev` epics.

**Why the prefix cannot simply be switched now.** sase-core's `probe_bead_target_owner`
(`crates/sase_core/src/bead/target_probe.rs`) routes a full bead ID to a store only when
the ID's prefix matches that store's `issue_prefix`. With `dev` switched to `dev`,
`beads-2.N` would stop resolving from the sase, bob-cli and chezmoi workspaces where its
phase agents are running. The fix is therefore one migration that renames every
`beads-N` lineage **and** switches the prefix in the same step, run only when no such
lineage is in flight. It supersedes `sase-1ys`. The reviewer already chose a full rename
over a prefix-only switch when approving the previous plan.

**Precedent.** `sase-ez.4` hand-renamed the bob-cli lineages. Its closing note lists
every surface and the verification it ran; read it with `sase bead read sase-ez.4`. The
general re-prefix primitive (`sase-ei`) was reverted by `sase-ez`, so this is a one-off
script, not new sase or sase-core code. **This plan changes no file in the sase repo.**

Governing decisions:

- `decisions:machine-link-writes-off-primary`: never commit inside the sidecar clones
  nested under a primary checkout. Rewrite in fresh temporary clones, push, and let
  every other clone fast-forward.
- `decisions:agents-sync-publish-only`: `dev--agents` is rebuilt from local state by
  publication, and there is no import leg. Renaming only the sidecar would be undone, so
  the local agent state must be renamed too.
- `decisions:gates-never-block` and `decisions:host-owned-completion`: every commit and
  push to the dev sidecars runs inside one reviewed `/sase_gate`, not ungated from the
  coder. The gate ends the coder's turn, and verification continues in the gate's
  follow-up.

## Launch timing

Approve this plan with **Wait for** set to `bead=beads-1,bead=beads-2`. Tale approvals
apply that wait to the coder. Full IDs route across projects, so the coder launches only
after both epics close. If it is approved without the wait, the precondition check below
stops the coder with no changes, and it can be relaunched later.

## Rename rule

- The migration set is every `N` with an `events/streams/beads-<N>.jsonl` in the dev
  store when the apply runs (today `{1, 2}`).
- Each `beads-<N>` becomes `dev-<N>`, keeping `N`. Everything derived from it follows:
  - `beads-2.6` → `dev-2.6`
  - `beads-2.6--gate` → `dev-2.6--gate`
  - `beads-2.land` → `dev-2.land`
  - `bbugyi200.athena.beads-2.1` → `bbugyi200.athena.dev-2.1`
  - `pages/beads-2/beads-2.3.md` → `pages/dev-2/dev-2.3.md`
- Token match: `(?<![A-Za-z0-9_-])beads-(<N>)(?![0-9])`, with `<N>` limited to the
  migration set. This leaves `dev--beads`, `sase--beads` and `beads-directory-map.png`
  alone, and never confuses `beads-1` with `beads-10`.
- The new `config.json` has:
  - `issue_prefix: dev`
  - `next_counter` unchanged, so it stays past every renamed counter
  - `owner` set to the same owner value the `sase` store's `config.json` carries. Copy
    it programmatically; never write it into notes or gate text.

## Surfaces

**Rewrite.** These are identity-bearing records owned by the lineages:

1. **`dev--beads`**:
   - `config.json`
   - each `events/streams/beads-<N>.jsonl` → `dev-<N>.jsonl`. Rewrite every ID-bearing
     field, plus note text and link targets: issue IDs, parent IDs, dependencies,
     assignees, actors, and `bead:`/`agent:` refs. Then re-mint every `event_id`; see
     Procedure step 3.
   - `events/manifest.json`, if it names streams
   - `pages/beads-<N>/` → `pages/dev-<N>/`, with file names and contents
   - any README index
2. **`dev--plans`**:
   - the `bead_id:` frontmatter of `202612/make_dev_repos_public.md` (`beads-1`),
     `202612/bob_sase_agent_identity.md` (`beads-2`), and any other plan whose `bead_id`
     is in the set
   - their `BEAD` provenance bullets, refreshed with `sase plan links refresh`
   - `links/` and `link-events/` records that target the lineage
3. **`dev--agents`**:
   - the `agents/bbugyi200.athena.beads-<N>*` bundle dirs (13 for beads-2 today, plus
     beads-1's once its rebuild lands)
   - `sessions/`, `families/` and `prompts/` entries
   - snapshot and manifest files that list them
4. **Local athena state under `~/.sase`**:
   - in `projects/gh_bbugyi200__dev/`:
     - `artifacts/ace-run` agent metadata (about 225 files today)
     - `artifacts/epic-plans/beads-<N>.md`
     - `link-events/`
     - `artifact-links.json`
     - `artifact-link-projection.json`
     - `artifact-link-outbox.jsonl`
     - `agents-publication-outbox.json`
   - `revival_inputs/gh_bbugyi200__dev`
   - `chats/` (file names and identity fields)
   - `workflows/`
   - the agent registry under `artifacts/agents`
   - `dismissed_bundles/`
   - notification or interaction records the TUI uses to jump to these beads or agents
   - generated markdown PDFs and `done.json` references, if any

   Afterwards, rebuild `~/.sase/agent_artifact_index.sqlite` through the
   `sase agent index` CLI. Never edit the sqlite file by hand.

5. **Structured references in other projects' local link stores**, for example the
   `gh_sase-org__sase` link events and artifact-link outbox. Rewrite these only where
   the target is a lineage `bead:` or `agent:` ref.
6. **apollo**: run a read-only scan with `ssh apollo`, using `sase repo list --json` to
   find clones. Apply the same rewrite only if it holds identity-bearing state. Its
   clones converge by fast-forward. Treat the mac as best-effort, as `beads-1`'s plan
   does.

**Leave as accepted exceptions.** List each with counts in the closing note:

- Primary-repo commit history in dev, sase, bob-cli, bob-sase, chezmoi and bob-plugins,
  for example sase `5e1b281a63`'s `SASE_BEAD=[beads-2.1]` footer. Their links to the old
  page paths will 404, as `sase-ez.4` accepted.
- Append-only audit logs: `artifact_reads.jsonl`, `repo_opens.jsonl`,
  `skill_uses.jsonl`, `memory_reads.jsonl`, `file_hooks/audit`, `tools/runs.sqlite`,
  Telegram logs and `prompt_history`.
- Free-form prose in other projects' chats, plans, research and beads, for example
  `sase-1ys` and `plan:202612/bead_store_prefix_first_mint.md`.
- The private `*-prepurge` archive repos created by `beads-1`.
- Leftover live-process files (`procs/runtime`, locks, runner slots) of agents that have
  ended.

## Procedure

1. **Precondition.** If any check fails, add a note to this plan's bead saying which
   one, and stop without changing anything.
   - Build the migration set from the dev store's stream file names.
   - Every root in the set is closed, with all its children closed. Check with
     `sase bead read beads-<N>`.
   - No live agent's name contains a lineage token (use `/sase_agents_status`). If only
     a land agent is still finishing, sleep with `/sase_monitor` and recheck, for at
     most about 30 minutes in total.
   - Every clone of `dev--beads`, `dev--plans` and `dev--agents` on athena and apollo is
     clean and fully pushed. That covers the hidden clones under
     `~/.sase/projects/gh_bbugyi200__dev/repos/`, the dev primary's nested
     `sase/repos/<role>` clones, and the numbered dev workspaces.
   - A lineage still in flight, such as a new `beads-3`, fails this check. Switching the
     prefix would break its routing.
2. **Workspace and script.**
   - Put the one-off script, its manifest and the backups in a new mode-700 directory
     outside every repo and outside `~/.sase`, for example
     `~/sase-reprefix/dev-<UTC ts>/`. Copies of chats left inside `~/.sase` would be
     republished.
   - Make fresh `git clone`s of the three dev sidecars with `mktemp -d` under `/tmp`.
     `sase repo open agents` refuses the hidden agents sidecar, so clone
     `git@github.com:bbugyi200/dev--agents.git` directly, as `beads-1`'s plan does.
3. **Event re-minting.** An event ID is
   `{stream_id}:{ordinal:06}:{operation}:{issue_id}:{sha256}`. The hash is taken over
   the compact serde JSON array
   `[schema_version, timestamp, actor, operation, issue_id, payload]`.
   - See `mint_bead_event_id` in sase-core's `crates/sase_core/src/bead/events/merge.rs`
     (open it with `sase repo open sase-core`). `remapped_event` in the same file shows
     which payload fields carry IDs.
   - Before rewriting anything, the script must recompute the hash of **every existing**
     event and assert that it equals the stored `event_id`. This proves its serializer
     matches serde: keep key order, compact separators, and `ensure_ascii=False`. On any
     mismatch, stop.
4. **Dry run.**
   - Write a manifest: per file, the planned rewrite count, renames, and deletes, plus
     the exceptions bucket with counts.
   - Check that every hit falls into a classified bucket.
   - Record pre-migration heads of the three sidecars.
5. **One `/sase_gate`.** Read the `/sase_gate` skill first, then stage a single gate
   whose commands, in order:
   1. re-run the precondition, and refuse if the migration set or file list changed
      since the dry run;
   2. back up every file to be touched, plus a git bundle of each sidecar, into the
      private directory;
   3. apply the local rewrites;
   4. commit in each temp clone (Conventional Commit subjects, for example
      `chore(beads): rename beads-N lineages to dev-N`) and push `main`;
   5. fast-forward every athena clone, and apollo's clones over ssh;
   6. run a full `sase agent sync` for dev. If it re-creates pages for old identities
      from immutable `SASE_AGENT` footers (the `sase-f6` gotcha `sase-ez.4` hit), retire
      them again and push again;
   7. > [!decision] actstat_prefix Set `issue_prefix: actstat` in a temp clone of
      > actstat's beads sidecar (named in its `.sase/sdd-store.json`) and push it. First
      > confirm that the stored value is `gh_bbugyi200__actstat`, `next_counter` is 1,
      > and no stream files exist.

   Gate text, commit messages and notes carry IDs, paths and counts only, never content
   excerpts. This honors `beads-1`'s rule that no followed-show name is written anywhere
   durable.

6. **Verify** in the gate follow-up. See Verification.
7. **Close out.**
   - Note on this plan's bead: backup path, pre- and post-migration heads, counts, and
     the exception list.
   - Close `sase-1ys` with `-R superseded` and a reason naming this plan's bead.
   - If the footer re-creation recurred, use `/sase_new_task` with `sase-f6` as the
     duplicate candidate. File nothing else.

> [!decision] actstat_prefix = no Skip step 5.7 and leave actstat untouched.

## Environment gotcha

Launched agents carry `SASE_SDD_BEADS_DIR` and `SASE_SDD_PLANS_DIR` pointing at the
**sase** store. `sase bead` and `sase repo path` honor them even inside a dev checkout,
so a bare `sase bead list` there lists sase beads. For dev-store reads, override them
per command, for example
`SASE_SDD_BEADS_DIR=$HOME/.sase/projects/gh_bbugyi200__dev/repos/beads sase bead doctor`,
and confirm the output says `Project: dev`. Cross-project `sase bead read <full-id>`
routes correctly without an override.

## Verification

- From a sase workspace, `sase bead read dev-1` and `sase bead read dev-2` show
  `Project: dev`, children `dev-N.M`, assignee `dev-N.land`, and a resolving plan link.
  `sase bead read beads-2` reports not found.
- The dev store's `config.json` has `issue_prefix: dev`, the real owner, and an
  unchanged `next_counter`.
- Against the dev store, `sase bead doctor` is clean and `sase bead history dev-2`
  renders. Do not mint a test bead.
- `sase plan validate` on both dev plans adds no new diagnostics, and their `BEAD`
  bullets name `dev-N`.
- After the full sync, `sase agent sync --check --refresh -p dev` exits 0 with ahead=0
  and behind=0, and `dev--agents` has no old-identity dirs.
- `sase agent index verify -j` shows no new missing, stale or corrupt rows.
- A chat lookup for `dev-2.land` resolves, and one for `beads-2.land` returns nothing.
- A boundary scan finds zero lineage tokens in every rewrite surface, and every
  remaining hit is a listed exception.
- If `actstat_prefix` is on, `sase bead doctor` against actstat's store no longer prints
  the ProjectSpec-key warning.
