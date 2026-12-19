---
tier: tale
title: Verify public beads after repository creation in sase init
goal:
  Offer public attachments on the first run and on immediate retries when the target
  beads repository is verified public.
size: medium
proposed_by: bbugyi200.athena.sase-20s.w0
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-19 10:08:49
status: wip
---

# Verify public beads after repository creation in `sase init`

Fix Bob task `sase.md#^fix-sase-init-2`. With a verified public primary and no
visibility override, the beads repository must default to public. A user who approves
its creation should be offered the public attachments repository in that same
interactive run as soon as anonymous access to beads is verified. An immediate retry
must also work for projects affected by the old behavior.

## What happened

The screenshot (`img/20261219_083312.png`) shows a batch run offering only the public
`attachments` repository for snipstop and roost. Both already had beads. The warning
attributed the refusal to `repos.sidecar.builtin.beads.visibility: private`. Both
project files declare only `auto_sync: true` for beads. GitHub reports both primaries
and both `--beads` repositories as public.

The local visibility cache and GitHub creation timestamps explain the retry. Times below
are Eastern on December 19, 2026. The first column of times uses the cached expiry minus
the one-hour private TTL.

| Beads repository | Cached as private | Created on GitHub | Cache expired |
| ---------------- | ----------------- | ----------------- | ------------- |
| snipstop--beads  | 07:59:33          | 07:59:40          | 08:59:33      |
| roost--beads     | 08:01:28          | 08:01:37          | 09:01:28      |

Both negative entries predate creation and cover the 08:33 screenshot. In a read-only
reproduction with a simulated provider, the creation prompt and effective beads spec
were both public, yet the warning appeared before the provider received the creation
request.

In `src/sase/main/_repo_init_sidecars.py`, `run_configured_sidecars` collects every
confirmation before `initialize_sidecars` runs. Answering yes for beads just records
authorization. The attachments prompt then looks up a URL from the working directory and
probes the still-missing beads repository.
`src/sase/bead/attachments/remote_visibility.py` caches anonymous HTTP 401 and 404 as
private for an hour. The warning claims an explicit private setting for every non-public
answer, even a missing URL or an inconclusive probe.

## Implementation

1. Keep the existing public default in `_repo_init_config.py`, primary restrictions in
   `sdd/_sidecar_visibility.py`, and provider visibility mismatch checks in
   `sdd/_sidecar_init.py`. GitHub already forwards `sdd_visibility` to its create
   command. Preserve explicit private choices, disabled roles, private-only
   `attachments-private`, and the existing private and unknown primary safeguards. Never
   edit existing remote visibility or rewrite a user's choices to repair this warning.
2. In `run_configured_sidecars`, preflight all roles as today. Preserve error handling
   and non-interactive deferral before any materialization. Set aside only a missing
   public `attachments` role selected for interactive creation. Collect every other
   required confirmation first, independent of role order. A required refusal still
   aborts before creating any remote. Initialize the selected non-deferred roles once
   through the usual `initialize_sidecars` call. Existing attachments keep their
   ordinary connection path. Skip empty calls and stop on materialization failure.
3. After that call returns and releases its lock, verify the actual beads remote of this
   project. Replace `_beads_remote_for_public_probe()` and its second config lookup from
   `Path.cwd()`. Use the enabled beads spec and the returned
   `outcome.record.beads.remote_url` for the initialized role. Where the store has no
   record (e.g. plans disabled), use the origin of `outcome.roots["beads"]` via
   `sdd._store_git.git_remote_url`. Respect pinned repositories. A stale record for a
   disabled or absent role cannot authorize anything. Preflight visibility describes
   creation intent and cannot prove anonymous access, including when another process won
   a creation race.
4. Add a narrow keyword-only refresh option to `resolve_remote_visibility` for this
   interactive check. Bypass cache reads for this exact URL, reuse the anonymous probe,
   and update that entry on a definitive result. Preserve normal caching, timeout
   behavior, test prober injection and uncached unknowns for other callers. A fresh
   unknown must fail closed even with a cached public answer. No cache purge, global TTL
   change or authenticated workaround. This also repairs a stale negative on the
   screenshot's existing-beads retry without another hour of waiting.
5. Only an eligible public beads spec and fresh public result may reach the existing
   separate PUBLIC `[Y/n]` prompt. On consent, call `initialize_sidecars` with only the
   deferred spec and its authorization. Preserve `publish_sidecar_changes` on both
   calls, print each initialized path once, and rely on `_write_compatibility_store`
   merging the prior record. Avoid repeating bead adoption, seeding, or creation.
   Declining or failing verification leaves other roles initialized. Keep provider
   failures visible and retries safe. Preserve `--yes`, non-TTY, check, preview, and
   batch exit semantics.
6. Distinguish an actual private setting from a remote that denied anonymous access and
   from an unavailable or inconclusive check. State which store was skipped and suggest
   rerunning `sase repo init` when verification is possible. Never infer a YAML value
   from an HTTP result. Update the existing public attachments paragraph in
   `docs/reference/agents/initialization.md` with the ordering and retry behavior,
   following `docs_writing.md` via the memory read skill.

This is CLI confirmation ordering and network/cache I/O under
`decisions:rust-core-required`. Reuse existing visibility policy and provider contracts.
No new shared domain policy, binding, CLI flag, or changes to the example projects are
needed.

## Regression coverage and acceptance

- Reproduce the failure first with isolated project and SASE home fixtures, fake
  provider calls and fake anonymous HTTP. Use the real config defaults, preflight
  options and prompt path. Record event order. A public primary with both roles missing
  must request public beads, make zero probes of absent beads, verify after creation,
  offer attachments once, and create them only on consent. Assert no private override in
  YAML or false warning. Include reversed role order and a required refusal before any
  creation.
- Exercise the screenshot case with found beads and missing attachments. Prime an
  unexpired private cache entry for the correct URL, return public on the wire, and
  assert immediate success plus a refreshed cache. Use distinct targets or a different
  working directory and a pinned remote to catch cross-project lookups. A subsequent run
  with both stores present must have no repeat creation prompt or outstanding attachment
  action.
- Cover private overrides, private and unverifiable primaries, absent or disabled beads,
  inaccessible and unknown remotes, and a cached public answer contradicted by a fresh
  probe. No public creation in these cases. Check diagnostic accuracy, optional decline,
  `--no-commit`, and non-TTY deferral. Prove that the second call preserves the split
  store and all earlier roles with one adoption and no repeated pushes, using local bare
  remotes or the existing SDD fixtures. Never test against live repos.
- Extend `tests/main/_test_repo_init_handler_creation_sidecars.py` and register added
  cases in `tests/main/test_repo_init_handler_creation.py`, or use a directly collected
  test module. Replace mocks that bypass URL selection and the assertion requiring the
  false config diagnosis. Run focused pytest coverage for repo init, onboarding sidecar
  deferral, `tests/sdd_store/test_sidecar_init_{creation,preflight}.py`,
  `tests/sdd/test_sidecar_visibility.py`, and
  `tests/test_bead/test_attachment_remote_visibility_probe.py`. Finish with `just fix`
  and `sase tool run check` per `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`.
