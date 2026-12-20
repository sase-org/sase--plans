---
tier: epic
title: Hardlinked Git mirror cache for on-demand repo opens
goal:
  "New on-demand opens never write below a host free-space floor. gh: and research opens
  materialize as standalone clones that hardlink one per-host bare mirror's packs, and
  the mirror can be evicted at any time. A matched Apollo measurement decides whether
  the cache stays on there."
decisions:
  apollo_floor:
    ask: What free-space floor should Apollo enforce before new on-demand clone writes?
    choices:
      gib20:
        20 GiB; matches the sweeper's pressure line, so admitted writes never start in
        the warning band
      gib16:
        16 GiB; admits more work, safe only if a week of df shows Apollo living at 16-20
        GiB free
      gib10:
        10 GiB as originally planned; post-incident build swings of 5-11 GB can latch
        critical
    default: gib20
    why:
      Aligns with the sweeper's 20 GiB pressure / 16 GiB clear / 6 GiB critical bands
      (A2).
    answer: gib20
  recovery_phases:
    ask:
      Should supersede close tailnet-3a.5.2 and .5.3 as superseded if their agents have
      not started?
    choices:
      close_unstarted:
        Close both atomically if unstarted; the floor phase then builds the floor from
        scratch
      leave:
        Leave them; floor amends what .5.2 lands, and .5.3 may try to resume the dead
        sharing epic
    default: close_unstarted
    why:
      .5.2 builds the rejected host-wide lock; .5.3's blocked-worker premise no longer
      exists.
    answer: close_unstarted
  mirror_limits:
    ask:
      Should mirror eviction add a 7-day idle TTL on top of the byte cap and pressure
      eviction?
    choices:
      cap_ttl:
        20 GiB default cap, 10 GiB on Apollo, 7-day idle TTL, and pressure eviction
      cap_only:
        Same caps and pressure eviction, no TTL; a warm cache never expires on a healthy
        disk
    default: cap_ttl
    why:
      The report's recommended default; eviction is always safe, so the numbers are
      low-stakes.
    answer: cap_ttl
  off_switch:
    ask:
      Should the cache get its own workspace.git_mirror_cache key, with
      share_git_objects false also vetoing it?
    choices:
      new_key: Add workspace.git_mirror_cache; either key set to false disables mirrors
      share_key:
        Reuse only workspace.share_git_objects, one switch for alternates and mirrors
    default: new_key
    why: Lets a host disable mirrors without also disabling numbered-workspace sharing.
    answer: new_key
  cache_root:
    ask: Where should the per-host mirror cache live?
    choices:
      xdg_cache:
        $XDG_CACHE_HOME/sase/git-mirrors/v1 (~/.cache), 0700, same-device fallback
      sase_home:
        ~/.sase/git-mirrors/v1, inside the tree the Apollo sweeper already excludes
    default: xdg_cache
    why: It is a disposable cache; losing it to a sweep costs only warm-cache time.
    answer: xdg_cache
phases:
  - id: supersede
    title: Settle the superseded and stale beads
    depends_on: []
    size: xsmall
    expect_commit: false
    description:
      "supersede: close the dead tailnet-3a.4.1 phases and, if unstarted, the stale
      recovery phases, and note follow-up beads. Bead operations only, so no commit is
      expected."
  - id: core
    title: Mirror key and eviction policy in sase-core
    depends_on: []
    size: medium
    description:
      "core: re-key mirrors without user/machine, replace pin retirement with a pure
      eviction decision and binding, and delete the unused lender policy."
  - id: floor
    title: Free-space floor and safe reuse in SASE
    depends_on:
      - supersede
    size: medium
    description:
      "floor: land the floor config, statvfs preflight, refusal contract, bounded reuse
      checks and on-demand clone auto-GC fix, adapting anything tailnet-3a.5.2 landed."
  - id: mirror
    title: Bare mirror cache for gh opens
    depends_on:
      - core
      - floor
    size: medium
    description:
      "mirror: add the per-host bare mirror cache with per-key locks, register the
      ws_external_git_source hook, and serve gh: opens as hardlinked standalone clones
      with fallback."
  - id: research
    title: Research sidecar from the mirror
    depends_on:
      - mirror
    size: medium
    description:
      "research: materialize research sidecars from the mirror instead of
      --reference-if-able plus --dissociate, for the research role only."
  - id: evict
    title: Mirror accounting, eviction and default-on
    depends_on:
      - mirror
    size: medium
    description:
      "evict: account mirror bytes in sase disk, evict by cap, TTL and pressure through
      the core decision, and turn the cache on by default."
  - id: apollo
    title: Machine floor on Apollo
    depends_on:
      - floor
    size: small
    description:
      "apollo: update Apollo to a floor-bearing SASE and set its floor in the chezmoi
      Apollo overlay."
  - id: measure
    title: Matched fan-out on Apollo
    depends_on:
      - research
      - evict
      - apollo
    size: medium
    description:
      "measure: run the matched cache-off vs cache-on research fan-out on Apollo, record
      it in tailnet, and keep or roll back Apollo's mirror overlay from the result."
proposed_by: bbugyi200.athena.research.7e.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 16:16:43
status: wip
---

- **PROMPT:**
  [prompts/202612/git_mirror_cache.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/git_mirror_cache.md)

# Hardlinked Git mirror cache for on-demand repo opens

## Outcome

This epic is the successor to `plan:202612/sase_on_demand_git_sharing.md`
(`tailnet-3a.4.1`). It implements the recommended solution in
`research:202612/cached_repo_open/cached_repo_open__final.md`: **build, but not as
written.** The free-space floor lands first as the safety fix. A **disposable per-host
bare mirror cache** replaces the approved alternates-into-protected-stores mechanism,
and workspace clones hardlink their packs from it. Each clone is a standalone
repository, so the cache can be evicted at any time without breaking a clone. That
removes the need for pins, reservations, borrower repair, dissociation, and seven-day
inventory-gated retirement.

The cache only optimizes, and its savings are measured in inode-deduplicated bytes. No
gigabyte figure is promised until the matched Apollo measurement runs. Worktree bytes
are untouched by design: about 56% of a research checkout is working tree.

Adopted from the report without relitigation:

- A1: mirror plus hardlink clone.
- A2: 20 GiB Apollo floor, 0 elsewhere.
- A3: no host-wide admission lock; lock-free statvfs preflight, per-key EX/SH flock,
  bounded network permit.
- A4: eviction replaces retirement.
- A5: keep `admission.rs` and `identity.rs`; delete `lender.rs` and pin retirement.
- A6: mirror only `gh:` externals and the research sidecar; linked and
  registered-project clones keep local-path hardlinks plus the auto-GC fix.
- A7: mirror hygiene and fetch-before-serve.
- A8: cache key without `{user}` or `{machine}`.
- A9: bounded reuse classification.
- A10: land through supersession, not a relaunch.

## Before approval (human action, time-sensitive)

`tailnet-3a.5.2` and `tailnet-3a.5.3` are WAITING on `tailnet-3a.5.1`, whose monitor is
watching CI. Once `.5.1` lands, `.5.2` starts implementing the old `.3` admission spec,
including the rejected host-wide lock held through publication. After that, `.5.3` tries
to "release the blocked sharing workers" of the dead alternates epic. Bryan should hold
or close those two agents before they start if he wants the cleanest path.

The plan stays correct either way. `supersede` closes them only if they have not started
(`recovery_phases`), and `floor` amends anything `.5.2` already landed.

## Where the code differs from the report

- `crates/sase_core/src/git_object_sharing/identity.rs` builds `v1/{user}/{machine}/...`
  keys, so A8 needs a core change. `identity.rs` cannot be used unchanged.
- `--reference-if-able <ref> --dissociate` (`src/sase/sdd/_store_clone_remote.py`,
  `_remote_clone_args`) serves every remote-identified SDD clone, not only research. The
  research phase must scope the mirror path to the research role.
- `ensure_git_clone_at` runs `git fetch` right after its clone, and numbered workspaces
  share it. The auto-GC fix therefore goes inside the helper behind an opt-in keyword
  that only the on-demand linked and registered-project callers pass. Alternates
  borrowers already get `gc.auto=0` (`_git_objects_git.py`).
- The landed sase-core policy (`8263c2a2`, `de84c0a6`) is in no release tag, and no sase
  code references its bindings. Reshaping or deleting those bindings is therefore not
  yet a released breaking change.
- A4's "never evict merely because time passed" conflicts with its 7-day TTL default.
  That conflict is the `mirror_limits` decision.
- Sequencing: the cache ships default-off in `mirror` and flips on in `evict`. That way
  no landed phase leaves mirrors growing with no eviction or `sase disk` visibility. The
  key is a permanent config field, not a feature flag.
- Phasing: the report's five phases become eight here. `supersede` makes A10's bead work
  explicit. The floor reaches Apollo (`apollo`) without waiting for the cache. Research
  and eviction split so they can run in parallel after `mirror`.

## Settled open questions

Plans may embed at most five decisions. The report's remaining open questions are fixed
at its recommended defaults:

- Close `tailnet-3a.4.1` phases `.3`–`.11` as superseded; never relaunch them.
- Keep `admission.rs` and `identity.rs`, and delete `lender.rs` plus pin retirement.
  Reverting the core commits stays rejected under `decisions:rust-core-required`.
- Record Apollo's git version and its CVE-2024-32020 fix status, then proceed: the CVE
  concerns repos owned by another user, and every mirror here belongs to the same user.
- Keep `tailnet-3c` open, retargeted at post-pilot residual duplication.
- Note `tailnet-3e` as an independent priority (about 16.2 GB on Apollo).
- Defer a read-only snapshot mode or research sparse-checkout trial, and propose it only
  if `measure` shows worktree duplication dominates
  (`decisions:corpus-before-mechanism`).

## Rules for every phase

- Use `/sase_repo` for every non-workspace repo: `sase-core`, `sase-github`, `chezmoi`,
  and the `tailnet` project repo. Read each checkout's `AGENTS.md`/`CLAUDE.md`.
- In the SASE checkout, read `lint_and_test.md` before finishing, `docs_writing.md`
  before touching `docs/`, and `symvision.md` if Symvision complains.
- Follow these decision records:
  - `decisions:rust-core-required`: Rust decides shared policy. Python probes the
    filesystem, takes locks, invokes Git and plugins, and renders output.
  - `decisions:machine-link-writes-off-primary`: beads, plans, hidden machine clones,
    and primary lifecycle stay untouched.
  - `decisions:guarded-recipes`, `decisions:check-full-is-explicit`,
    `decisions:ci-two-speed-split`: run `sase tool run check` in each changed repo plus
    `git diff --check`, and track the per-SHA gate.
  - `decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion`:
    use host finalizers, and hand long waits to `/sase_monitor`.
- Use temporary homes and local bare remotes in tests. Never change a real host's global
  config to test or benchmark.
- New config keys go in `src/sase/default_config.yml`, `config/sase.schema.json`, and
  the typed settings. Host-safety keys read only the machine and user layers
  (`load_merged_config_for_local_path(None)`), so project YAML cannot weaken them.
- The `/sase_repo` CLI grammar, stdout, success markers, and audit events stay
  unchanged. Existing checkouts are never bulk-converted.
- Keep helper symbols private or used within the phase that adds them.
- Phase workers record discovered work as `PROPOSED FOLLOW-UP:` notes on their own phase
  bead.

## 1. supersede — Settle the superseded beads

Read `tailnet-3a.4.1`, `tailnet-3a.5`, `tailnet-3a.5.2`, `tailnet-3a.5.3`, `tailnet-2`,
`tailnet-3c` and `tailnet-3e` with `sase bead read`, and live agents with
`sase agent list -a -j`. Full IDs route `sase bead close`/`note` to the tailnet store.
Every note names this epic's bead ID and the report's `research:` label.

- Old epic: close `tailnet-3a.4.1` phases `.3`–`.11` in one batch with `-R superseded`
  and a pointer note. `.3` is superseded by `floor`; `.4`–`.8` by
  `mirror`/`research`/`evict`; `.9`–`.11` by the slimmed proof inside each phase plus
  `apollo`/`measure`. Skip any phase that has a live `tailnet-3a.4.1.*` agent and note
  it instead. Never close the `tailnet-3a.4.1` epic bead; leave Bryan a note that its
  phases are settled. Never run `sase bead work tailnet-3a.4.1`.
- Recovery: read the `recovery_phases` callouts below. In every branch, if `.5.3` has
  already relaunched sharing workers, record a PROPOSED FOLLOW-UP for Bryan; never kill
  agents.
- Notes: `tailnet-2` stays open until `measure` lands. `tailnet-3c` stays open,
  retargeted at post-pilot residual duplication. `tailnet-3e` gets a priority note.

> [!decision] recovery_phases = close_unstarted If neither the `.5.2` nor the `.5.3`
> agent has started (both still WAITING, and no `.5.2` commits on SASE master), close
> both in one atomic batch with `-R superseded` and pointer notes. They must close
> together so `.5.3` cannot launch on its own. If either has started, leave both open
> with notes; `floor` amends whatever `.5.2` lands.

> [!decision] recovery_phases = leave Do not close `.5.2` or `.5.3`. Note on both that
> `floor` adopts and amends `.5.2`'s result, and that `.5.3`'s premise is stale.

Report the final status of every bead you touched.

## 2. core — Mirror key and eviction policy in sase-core

Open `sase-core`. In `crates/sase_core/src/git_object_sharing/`:

- `identity.rs`: emit `v1/<provider>/<path-safe host>/<owner>/<repo>` and
  `v1/local/<encoded canonical path>`. Remove `effective_user` and `host` from
  `GitObjectStoreKeyRequestWire`. Keep these behaviors and their tests: SSH/HTTPS alias
  convergence, credential stripping, enterprise hosts, distinct remotes yielding
  distinct keys, rejecting unsafe components, and ignoring `workspace_num`. Python
  appends `.git` to the key.
- Replace `retirement.rs` with a pure `decide_git_mirror_eviction`:
  - Request: `now`, `cap_bytes` (0 = no cap), `idle_ttl_seconds` (0 = no TTL), optional
    `available_bytes`/`target_available_bytes` for pressure, and entries carrying key,
    physical bytes, exclusive (`st_nlink == 1`) bytes, optional last-used time, `busy`,
    and `contained`.
  - Result: an ordered per-entry evict or hold decision, each with a reason (`idle_ttl`,
    `over_cap`, `pressure`, `keep`, `busy`, `uncontained`).
  - Ordering: LRU, oldest first, ties broken by key. A missing last-used time sorts
    oldest.
  - Bytes: the cap counts physical bytes. Pressure reclaim counts only exclusive bytes,
    because deleting a mirror whose packs live on in clones frees nothing.
  - `busy` and `uncontained` always hold.
  - Under either `mirror_limits` answer the function is the same; for `cap_only`,
    callers pass TTL 0.
- Delete `lender.rs`, the lender and retirement wire types, reason constants, bindings
  and tests. Keep `admission.rs` and `plan.rs` unchanged.
- Bindings: add `decide_git_mirror_eviction` in `crates/sase_core_py/src/vcs/`, register
  it, and add a round trip to that domain's `tests.rs`.
- Check `git tag --contains 8263c2a2`. If it is still unreleased, change policy wire v1
  in place. If a release now contains it, bump the policy wire schema version and mark
  the commit breaking, per `AGENTS.md`.
- Run `sase tool run check`. Record the exact-SHA CI result on the bead for `mirror`'s
  pin ratchet.

## 3. floor — Free-space floor and safe reuse in SASE

First read `tailnet-3a.5.2` and `git log` on master. If its agent is live, wait through
`/sase_monitor` until it settles; never edit in parallel with it. If it landed
admission, amend that code to this spec instead of duplicating it.

- Pin: ratchet `sase-core-revision.txt` (`just ratchet-core-revision`) to `de84c0a6` or
  a descendant with recorded green exact-SHA CI, never to `8263c2a2`. Verify ancestry.
  Only `decide_clone_admission` is consumed here.
- Config: add `workspace.repo_clone_min_free_bytes`, a nonnegative integer with default
  0, read from the machine and user layers only. Diagnose malformed values.
- Adapter and probe: add a thin required-binding adapter over `decide_clone_admission`
  beside `src/sase/core/git_object_sharing.py`.
  - Add a lock-free preflight helper that reads `f_bavail * f_frsize` at the nearest
    existing ancestor of every actual write destination.
  - With a positive floor, a probe error refuses.
  - Re-check before each new clone, retry and fallback.
  - Export the helper for `mirror`, which also probes its cache root.
- Remove any host-wide admission lock that `.5.2` may have added (A3).
- Write paths to guard:
  - `main/repo_handler_open.py`, including the research primary bootstrap via
    `workspace_handler_list.prepare_opened_checkout`, before anything is created.
  - Both sources in `main/repo_open_external.py`.
  - Both branches in `_linked_repo_workspaces.py`.
  - `sase repo path --ensure`.
- Valid reopens, including dirty ones, need no probe and no network. Ordinary primary
  opens and automatic prep stay untouched.
- Refusal contract: nonzero exit; stderr names the destination, the available and
  required bytes (or the probe error), and a remedy; stdout stays empty; no marker, no
  audit success, no partial checkout.
- A9: at every reuse, staging and concurrent-winner boundary, replace both
  `_is_valid_git_repo` helpers (`main/repo_handler_common.py`,
  `main/repo_open_external.py`). Use bounded `is_worktree_root`
  (`src/sase/_git_worktree.py`) plus containment plus an expected-origin check. An empty
  directory inside a parent repo must neither count as a reopen nor bypass admission.
- Auto-GC: add an opt-in keyword to `ensure_git_clone_at`
  (`workspace_provider/_utils_checkout_clone.py`). It sets `gc.auto=0` and
  `maintenance.auto=false` on a newly created clone before the helper's first
  `git fetch`.
  - Pass it only from `_linked_repo_workspaces.py` and
    `repo_open_external._clone_external_project`.
  - Numbered-workspace callers stay unchanged.
- Tests:
  - Floor values: zero, invalid, below, equal, above.
  - Missing ancestors and probe failure.
  - Low-space dirty reopen.
  - Refusal before bootstrap, clone or provider IO, leaving nothing behind.
  - The empty-directory-in-parent-repo regression.
  - GC config present on a new linked clone and absent on a numbered clone.
- Docs: update `docs/reference/config/workspace-behavior.md` and
  `docs/reference/config/repositories.md`.

## 4. mirror — Bare mirror cache for gh: opens

Ratchet the core pin past `core`'s commit once its exact-SHA CI is green. Build the
cache under `src/sase/workspace_provider/` (for example `git_mirror*.py`):

- Gate: the cache stays off by default in this phase, and `evict` turns it on.

> [!decision] off_switch = new_key Add `workspace.git_mirror_cache`, a permanent config
> field that defaults to `false` in this phase. `share_git_objects: false` also vetoes
> it.

> [!decision] off_switch = share_key Add no new key: `workspace.share_git_objects`
> governs mirrors. Because that key already defaults to true, gate mirror use behind a
> temporary `beta` feature flag created with `sase flag new` (read `sase_flags.md`
> first). `evict` removes the flag and closes its flag bead.

- Root:

> [!decision] cache_root = xdg_cache `$XDG_CACHE_HOME/sase/git-mirrors/v1`, defaulting
> to `~/.cache/sase/git-mirrors/v1`. Check whether the Apollo sweeper (tailnet repo)
> deletes `~/.cache`. A sweep is harmless, since an in-flight clone falls back, but note
> it on the phase bead.

> [!decision] cache_root = sase_home `sase_home()/git-mirrors/v1`, inside the tree the
> Apollo sweeper excludes.

- Mode 0700 and owned by the user; refuse a symlinked or foreign root.
- If its `st_dev` differs from the destination's, use
  `<managed workspace root>/.git-mirrors/v1`. If that also differs, take the standalone
  path.
- Detect when Git copied instead of hardlinking (pack link count stays 1): warn once,
  then use the standalone path.
- Key: the core key from the `git_object_store_key` binding, at `<root>/<key>.git`.
- Locks:
  - Keep lock files under `<root>/.locks/` so they survive eviction of a mirror
    directory.
  - Take EX for create, fetch and repack, then downgrade to SH for serving clones.
  - Waits are bounded, and a lock timeout falls back to the standalone path.
  - Cold fetches also take a bounded host network permit, reusing the
    `sdd/_store_clone_admission.py` permit pattern.
- Cold create: run the floor preflight on the mirror root, then `git init --bare` in a
  staging sibling. Never use `--mirror`.
  - Refspecs: `+refs/heads/*:refs/heads/*` and `+refs/tags/*:refs/tags/*`.
  - Config: `gc.auto=0`, `maintenance.auto=false`, `transfer.unpackLimit=1`,
    `core.hooksPath=/dev/null`.
  - Run `git fetch --prune`, non-interactive and with a timeout, over the ordered
    transports.
  - Set HEAD from `git ls-remote --symref`, validate, and atomically rename into place.
- Warm path, which every open runs, so a cache hit never skips remote authentication:
  `fetch --prune` from the real remote, sync HEAD, run `git repack --geometric=2` past a
  pack-count threshold, and touch a last-used stamp.
- Serve:
  - Under SH, preflight the destination, then `git clone --local <mirror>` into
    `_atomic_external_clone`'s staging directory. Never use `--shared`, so no
    alternates.
  - `remote set-url origin` to the transport that fetched, and set
    `refs/remotes/origin/HEAD` from the mirror HEAD.
  - Set `gc.auto=0` and `maintenance.auto=false` in the clone.
  - Publish through `_atomic_external_clone`, keeping its stdout, marker and audit
    contract.
- Hook: register the optional first-result `ws_external_git_source(scheme, ref)` in
  `workspace_provider/_hookspec.py`, the plugin manager and the registry, keeping all
  existing hook arguments.
  - Validate the returned mapping: canonical name, host, owner and name against the
    request; a nonempty URL list; a positive timeout.
  - Use the mirror only from `repo_open_external._clone_provider_external`. Registered
    projects keep local-path clones.
- Fallback: any mirror failure, a missing hook, an old plugin, or the cache being off
  falls back to today's `clone_external_repo`, behind the same floor. A floor refusal
  never falls back.
- Tests:
  - Concurrent same-key opens in separate processes.
  - Mirror deletion while clones are live (`git fsck --full` plus historical blob
    reads).
  - Force-push and tag deletion; a default-branch switch.
  - Revoked credentials (the fetch fails, so the open falls back and serves nothing
    stale).
  - Old-plugin fallback, cross-device fallback, and floor refusal that writes nothing.
  - One pack inode shared by two clones; no alternates file in any clone.
- Docs: describe the cache, its key, the off switch and the fallbacks.

## 5. research — Research sidecar from the mirror

In the research-role path
(`_linked_repo_workspaces._materialize_remote_identified_sidecar` →
`sdd/_store_link.py`, `_store_clone_ops.py`, `_store_clone_remote.py`), when the cache
is enabled, replace `--reference-if-able <primary> --dissociate` with the mirror flow:

- The key is the research remote's identity, so the mirror is shared with `gh:` opens of
  the same remote.
- Seed a cold mirror from the origin-matched primary with a local `git clone --bare`,
  which hardlinks. Reject a primary that has alternates.
- Then reset the refspecs and URL and `fetch --prune` from the real remote, so
  primary-only refs disappear.
- Serve the clone as in `mirror`.

Other SDD roles (beads, plans, hidden machine clones) keep today's path.

Preserve:

- transport policy, remote checks and deadlines
- the `remote_clone_admission` permit
- retry telemetry, adding a `git_mirror_used` field
- cutover preservation and clean-only refresh

Tests:

- research opens with the cache on and off
- a primary seed with primary-only branches pruned
- a missing primary
- remote cutover
- other SDD roles unchanged (still `--dissociate` where they used it)

Update `docs/contribute/sdd-storage.md`.

## 6. evict — Accounting, eviction and default-on

- Config: `workspace.git_mirror_cache_max_bytes`, default `21474836480`.

> [!decision] mirror_limits = cap_ttl Also add
> `workspace.git_mirror_cache_idle_ttl_days`, default 7, where 0 disables the TTL. Pass
> it to the core decision.

> [!decision] mirror_limits = cap_only Add no TTL key. Always pass TTL 0, so only the
> cap and pressure evict.

- Inventory: add a mirror-root owner row in `core/disk_footprint_inventory_rows.py`.
  - Report total and exclusive bytes separately.
  - Count physical blocks once per (`st_dev`, `st_ino`), reusing the shared inventory
    helpers.
- Reap: add an owner step in `core/disk_footprint_reap.py`, driven by the core eviction
  binding.
  - Take each key's EX lock non-blockingly; a busy key is skipped.
  - Remove only a contained mirror directory, renaming it aside first.
  - Project-scoped runs skip this host-wide step.
  - Human and JSON output show preview vs apply, skip reasons, and actual bytes.
  - Model pressure handling on the managed-tmp step's `filesystem_pressure_policy`
    usage.
- Enforce the cap opportunistically after a successful mirror touch. This is best-effort
  and never fails an open.
- Turn the cache on by default: flip `workspace.git_mirror_cache` to `true`, or remove
  the beta flag under `off_switch = share_key`. Test both states.
- Update the disk-management docs.

## 7. apollo — Machine floor on Apollo

Use the `apollo` SSH alias (tailnet memory). Apollo needs a green SASE revision that
contains `floor` and is available through Apollo's actual install channel.

- Record before changing anything:
  - installed versions, `sase core health`, active work, and free space on the affected
    devices
  - the output of `sase update -n -j`
  - `git --version` and its CVE-2024-32020 fix status (record it and proceed; see
    Settled open questions)
- Update with `sase update -j` through `/sase_monitor`. Respect
  `decisions:global-install-is-human-only`: any reinstall goes through `/sase_gate`.
- Open `chezmoi` and set only `workspace.repo_clone_min_free_bytes` (`apollo_floor`) in
  `home/dot_config/sase/sase_apollo.yml`.
- Converge with `chezmoi update -a --force` through a staged successor after checking
  for unrelated local changes.
- Verify on Apollo with `sase config layers` and `sase config show -k workspace`, and
  confirm other hosts stay at 0.
- Exercise a refusal with an isolated high floor in a temp home, then a healthy reopen.
  Never fill a real filesystem.

## 8. measure — Matched fan-out on Apollo

Update Apollo to a revision containing `mirror`, `research` and `evict`. Set
`workspace.git_mirror_cache_max_bytes: 10737418240` in the Apollo overlay, converging as
in `apollo`.

Setup, in isolated homes and fresh numbered workspaces on Apollo's real filesystem:

- Run two concurrent workers per arm, cache off vs on. Set the arms through isolated
  config, never global config. Keep the floor at the Apollo value in both arms.
- Use one repeated `gh:` repo with substantial history, one one-off repo, and a research
  sidecar.
- Run a cold pass, a warm reopen, and a repeat after ref churn.
- Budget the standalone arm first. Stop if its estimated peak plus a margin could breach
  the floor.

Pass criteria:

- Bytes are counted once per device and inode, split into worktree, clone `.git` and
  mirror, with the mirror charged to the cache arm.
- Lower total peak bytes than the standalone arm.
- Warm research opens take single-digit seconds.
- Full offline independence after deleting the test cache: `git fsck --full` and
  historical blob reads.
- Distinct refs and indexes, correct origins, and no new inventory issues.

Record UTC times, versions, settings, revisions and results in
`apollo/git-clone-sharing-YYYY-MM-DD.md` in the tailnet repo, and index it in its
README. Run the README checks, focused Prettier and `git diff --check`, and watch
exact-SHA CI.

- On a fail: set `workspace.git_mirror_cache: false` in the Apollo overlay, keep the
  floor, and record why (`decisions:corpus-before-mechanism`).
- Append the result to `tailnet-2` and `tailnet-3c`. Propose a snapshot or research
  sparse-checkout follow-up only if worktree duplication dominates the residual bytes.
- Remove only owned disposable fixtures.

The land agent verifies the core and SASE SHAs and the CI, the machine settings, and the
measured result. It then decides which PROPOSED FOLLOW-UPs become task beads. Closing
`tailnet-2` and the `tailnet-3a.4.1` epic bead stays with their owners.
