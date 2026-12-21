---
tier: tale
title: Redirect promoted session roots' agent pages to their session
goal:
  Commit-footer links to an agent's pre-promotion agents/<name>/README.md page always
  resolve after the agent becomes a session.
size: medium
decisions:
  ghost_pages:
    ask:
      Replace stale pre-promotion ghost pages of promoted session members with the
      redirect stub?
    choices:
      replace: Ghost pages become redirect stubs and their stale run files are deleted
      keep: Only missing directories get a stub; ghost pages keep their frozen state
    default: replace
    why:
      the promoted member page already publishes the same run, so the ghost copy is only
      misleading
    answer: replace
proposed_by: bbugyi200.athena.1pf
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 07:35:23
status: wip
---

# Redirect promoted session roots' `agents/<name>/` pages to their session

## Problem

Agents that commit and then hand off (typical of `#research` agents that pipe to a
reviewer) end up with a commit footer link that 404s. Live evidence (apollo agent `k5`,
project `dev`):

- Turn 1 ran as the solo agent `k5`, committed `b50a803` to the `research` sidecar.
  `resolve_agent_commit_tag` (`src/sase/agents_sync/links.py`) projected the solo name,
  so the footer reads
  `SASE_AGENT=[bbugyi200.apollo.k5](…/dev--agents/blob/main/agents/bbugyi200.apollo.k5/README.md)`.
- It then handed off (pipe). The handoff promoted the root
  (`src/sase/agent/_agent_session_promotion.py`): the turn was renamed `k5--plan`, the
  successor became `k5--review`, and `k5` became the agent-session container.
- The publisher drained afterwards and published `agents/bbugyi200.apollo.k5--plan/`,
  `agents/bbugyi200.apollo.k5--review/`, `sessions/bbugyi200.apollo.k5.md`, and the
  `families/` redirect stub. Nothing was ever written at `agents/bbugyi200.apollo.k5/`,
  so the immutable footer link 404s. The outbox request was correctly marked fulfilled
  (Rust `decide_publication_request_completion` classifies it as a session request and
  requires `sessions/<g>.md`).

So publication itself works. What breaks is the pre-promotion footer link, and only the
sidecar can repair it now. Current `dev--agents` state: 15 session containers have no
`agents/<session>/` directory at all (all 404 for any pre-promotion footer link), and 51
have a stale ghost run page left in that directory. In 46 of the 51, the ghost
`meta.json` `source_run_id` equals a promoted `<session>--<role>` member's
`source_run_id`. Those ghosts were published before promotion, often under an older hood
layout whose snapshot no longer exists. Rendering only ever adds files, so they stay
frozen (40 still say `waiting`).

There is direct precedent: every session container already renders a permanent
`families/<g>.md` redirect stub "so old `SASE_AGENT` destinations continue to resolve"
(`render_legacy_family_redirect_stub`, `_render_run_pages` in
`src/sase/agents_sync/rendering.py`). This plan adds the same guarantee for the
pre-promotion `agents/<g>/README.md` destination. Governing decision:
`decisions:agents-sync-publish-only` (the fix stays entirely in the publish leg; no
import or local-state change).

## Design

A new rule for every published session container `S` (global name `g`): the sidecar path
`agents/<g>/README.md` must resolve. When no current run owns that directory, the
publisher writes a redirect stub there.

Ownership rules, in priority order:

1. **A run in the payload owns it.** If the rendered payload already contains
   `agents/<g>/README.md` (a run whose `global_name == g` was rendered in this pass),
   write nothing. Real run pages always win.
2. **No directory, or README-only.** If `agents/<g>/meta.json` does not exist in the
   sidecar worktree, write the stub. This covers the 15 missing pages and is idempotent
   for stubs written earlier.
3. **Ghost of a promoted member** (decision `ghost_pages`). If `agents/<g>/meta.json`
   exists and its `source_run_id` equals one of `S.member_source_run_ids`, the directory
   is the pre-promotion page of a run now published as a member.
   - With `replace`: write the stub and add every other tracked file under `agents/<g>/`
     to `deleted_paths`, so the directory becomes a pure redirect.
   - With `keep`: leave it alone.
4. **Any other `meta.json`.** A different run owns the directory. Never touch it.
   Unreadable or invalid `meta.json` counts as "another run" and fails safe.

Stub content: add `render_promoted_root_redirect_stub(global_name, root_member_global)`
next to `render_legacy_family_redirect_stub` in
`src/sase/agents_sync/rendering_agent_session_page.py`. Pure and deterministic, it:

- links to `../../sessions/<g>.md` (paths relative to `agents/<g>/README.md`);
- links the first-turn member page `../<root_member_global>/README.md` when a member run
  is identifiable as the root. Prefer the member whose `source_run_id` matched the
  ghost. Otherwise use the member whose metadata marks `agent_session_role == "root"`.
  Omit the line when neither is known;
- says, in one sentence, that this agent became an agent session after it committed, and
  that historical commit-footer links keep this path.

Where it runs: the check needs the sidecar worktree, and `rendering.py` must stay pure.
So add one helper, e.g.
`plan_promoted_root_redirects(repo_root, snapshots, payload) -> (stub_payload, deleted_paths)`,
in a small new module (e.g. `src/sase/agents_sync/publication_promoted_roots.py`). Call
it from both planners in `src/sase/agents_sync/publication_planning.py`:

- `plan_hoods` (full/reconcile path): pass every validated snapshot handed to
  `render_browsing_payload`. That render covers all owners' manifests, so one full
  `sase agent sync` from any machine backfills every owner's existing sessions.
- `plan_targeted_hoods`: pass only the selected snapshots given to
  `render_targeted_browsing_payload`. A commit-time drain then fixes its own session
  immediately.

Merge the stub payload after the browsing payload (rule 1 checks the merged payload).
Extend `deleted_paths` before the existing
`deleted_paths = [p for p in deleted_paths if p not in payload]` filter. Deletions are
already applied by `apply_payload_atomic` / `apply_payload_batched_atomic` through
`counts.deleted_paths`. Confirm the targeted path threads them the same way; if not,
thread them.

Leave the state-only repair renderer (`_publication_state_repair_payload.py`,
`include_index_pages=False`) unchanged unless its tests show it must carry stubs.

Read `meta.json` through the existing v2 run-metadata reader (`run_metadata_from_json` /
`v2_io` helpers) rather than ad hoc JSON. Resolve paths under the sidecar with the
existing safe-path helper used by `publication_completion._safe_sidecar_file`, so a
symlinked or escaping path is never followed.

No Rust changes are needed. Completion classifies a bare request with a matching session
container as `session` and requires `sessions/<g>.md`, which is always written in the
same payload as the stub. Agent URL resolution in `src/sase/sdd/hosted_links.py` and
`hosted_artifact_links.py` already prefers `sessions/` and `families/` for bare names,
so live UI links are unaffected. Session commit lists already include pre-promotion
primary commits through lane histories (`build_containers`), so `inventory_history`
needs no change.

## Steps

1. Add `render_promoted_root_redirect_stub` (pure) with unit tests in
   `tests/agents_sync/test_rendering.py` (or a sibling test file). Cover relative links,
   the optional root-member line, and byte-stable output.
2. Add the planner helper implementing ownership rules 1–4 and the root-member
   selection.
3. Wire the helper into `plan_hoods` and `plan_targeted_hoods`. Make sure the stub paths
   are inside the publication payload families (`agents/` is already in
   `_AGENTS_PAYLOAD_PATHS`) and pass `publication_validation` /
   `load_validated_publication` unchanged: a README-only `agents/<g>/` directory must
   not be mistaken for a run.
4. Tests (temp sidecar fixtures modeled on
   `tests/agents_sync/test_publication_targeted.py` and `git_sync_fixtures.py`):
   - **Promotion after commit (the k5 shape).** A hood whose snapshot has session `k5`
     with members `k5--plan` and `k5--review`, no `agents/<owner>.k5/` on disk. Targeted
     and full planning both emit the stub at `agents/<owner>.k5/README.md` that links
     the session page and `k5--plan`.
   - A run named exactly like the session is in the payload: no stub, and the run page
     bytes are unchanged.
   - Ghost directory whose `meta.json` `source_run_id` matches a member: stub written
     and the sibling files land in `deleted_paths` (under `replace`).
   - Ghost directory owned by an unrelated run (non-matching `source_run_id`) or with
     unreadable `meta.json`: untouched.
   - Idempotence: a second plan over the applied result produces no changes for the stub
     path.
   - Completion regression: `decide_publication_request_completion` through
     `publication_completion` still reports a bare solo-at-commit request
     (`global_agent` = session name) as a fulfilled `session` request when the stub and
     session page exist. Extend `tests/agents_sync/test_publication_completion.py`.
5. Run the repo's required lint/test flow (see the `lint_and_test.md` reference note).

## Verification

- Unit/integration tests above pass, and `just check` (via `sase tool run`) is green.
- Manual dry check, optional but recommended: run the full planner read-only against a
  scratch copy of `dev--agents`. Expect a stub for each of the 15 missing session roots,
  including `agents/bbugyi200.apollo.k5/README.md`, and ghost replacements only for the
  46 directories whose `source_run_id` matches a member. Do not push from the coder
  workspace.

## Rollout note

Stubs for existing sessions appear on each project's next full `sase agent sync` from
any machine running the new release. Pages are rendered from every owner's validated
snapshots, so athena alone can backfill apollo-owned sessions. No migration command is
needed.

## Out of scope

- Agent pages list only primary-repository commits
  (`inventory_sources.run_from_artifact` skips non-primary roots, and `commit_url_base`
  is the primary remote). So research-only agents show "Commits: 0". Listing sidecar or
  linked-repo commits needs per-commit repo identity in the v2 `commits.json` schema;
  that is a separate feature.
- Pruning orphan run pages whose runs left every snapshot but do **not** match a session
  member, such as the 5 non-matching ghosts in `dev--agents`. Doing that safely needs
  cross-hood knowledge this change does not add.
- Changing handoff naming so the root keeps its bare name. Session naming is core-owned,
  and the redirect keeps the current model intact.
