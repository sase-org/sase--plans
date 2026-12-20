---
tier: tale
title: Drop the redundant SASE_TYPE=stitch footer from agent stitch commits
goal:
  Tracked commits made by a SASE agent no longer carry SASE_TYPE=stitch, while origin
  classification, resume ownership checks, and raw-commit detection behave exactly as
  before.
size: small
proposed_by: bbugyi200.athena.1p2--review
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-20 09:26:33
status: wip
---

# Drop the redundant `SASE_TYPE=stitch` footer from agent stitch commits

## Goal

Tracked `sase stitch create` commits made by a SASE agent currently end with a footer
like this one:

```text
SASE_BEAD=[dev-q.5.1][1]
SASE_PLAN=[202612/snipstop_numeric_repeats_land.md][2]
SASE_TYPE=stitch
SASE_AGENT=[bbugyi200.athena.dev-q.5.1.land][3]
SASE_MODEL=agy/gemini-4-hydrogen-xhigh
```

The `SASE_TYPE=stitch` line is redundant noise. Remove it from every tracked commit that
carries `SASE_AGENT=`, which is effectively every agent-made commit. Keep it only where
it is load-bearing: tracked commits with no agent identity (a human running
`sase stitch create` at a shell, or a non-SASE session using `/sase_git_commit`). In
that case it is usually the only footer line and the only signal SASE has. Origin
classification, resume ownership checks, and raw-commit detection must behave exactly as
they do today.

## Background

`SASE_TYPE=stitch` was added by epic `sase-jo` (see
`plan:202608/stitch_origin_badges.md`, "The provenance invariant") in commit
`050264c7c`, through `apply_tracked_commit_tags` in
`src/sase/workflows/commit/runtime_tags.py`. That is the only place that stamps it.
`CommitWorkflow.run()` in `src/sase/workflows/commit/workflow.py` calls the helper only
on the `create_commit` branch. The `create_pull_request` branch has never stamped
`TYPE=stitch`; it already relies on the classifier rule described next.

The origin classifier lives in sase-core
(`crates/sase_core/src/vcs_log/origin.rs::classify_commit_origin_from_footer`). Its
pure-Python golden mirror is `_classify_commit_footer_origin_python` in
`src/sase/core/vcs_log_facade.py`. The classifier checks these rules in order:

1. `TYPE == stitch` → `stitch`
2. any other `TYPE` → `auto`
3. no `TYPE`, but `AGENT`, `BEAD`, or `PLAN` present → `stitch`
4. otherwise → `manual`

Rule 3 already classifies an agent commit without `TYPE` as `stitch`. **No sase-core
change is needed, and `sase-core-revision.txt` must not move**
(decisions:rust-core-required: the classifier stays the single Rust implementation).

## Safety analysis

The planner audited every reader of the footer `TYPE` key in this repo, in sase-core,
and in every linked repo (sase-github, sase-bob, sase-telegram, sase-nvim,
sase-research-artifacts, sase-listen, and chezmoi). None of the linked repos reads the
footer `TYPE` key. The table below covers what happens to each reader when an agent-made
tracked commit no longer has `TYPE=stitch`:

| Reader                                                                                                   | Effect when `AGENT` is present and `TYPE` is absent                                                                                                                                                                                                                                           |
| -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rust `classify_commit_origin` / `classify_commit_types`, and the Python golden mirror                    | Rule 3 still gives `stitch`. The type labels still include `stitch` once, with any `merge` and `patch` labels preserved. The `origin:` and `type:` Stitches filters, `sase stitch list --origin`, and the sase-core `memory_history` provenance are unchanged.                                |
| `_is_foreign_agent_commit` in `src/sase/llm_provider/commit_finalizer_raw_commits.py`                    | It checks `AGENT` first and reads `TYPE` only when `AGENT` is absent. Unchanged.                                                                                                                                                                                                              |
| Discarded-work guard, agent revert discovery, `agent_provenance_matches`                                 | These read `AGENT`. In `src/sase/llm_provider/commit_finalizer_git_progress.py`, `_new_commits_are_attributable` also checks `TYPE` specifically for `agents_sync`. Neither `stitch` nor an absent type matches that exception.                                                               |
| Resume ownership and restamp in `src/sase/workflows/commit/workflow_resume.py` (`run_owned_commit_tags`) | `AGENT` keeps the expected tags non-empty, but `_tags_contain` only checks keys in the checkpoint. An extra `TYPE=sdd` can now pass, and restamping can leave it in place. Step 1a covers both paths. Old checkpoints still carry `TYPE=stitch` and `RUN_OWNED_COMMIT_TAG_KEYS` keeps `TYPE`. |
| `_inherit_footer_on_amend` in `src/sase/vcs_provider/plugins/_git_core_ops.py`                           | The amend inherits `AGENT`, so the commit is still `stitch`.                                                                                                                                                                                                                                  |
| `_normalized_commit_message` in `src/sase/finalizers/commit_checkpoint_recovery.py`                      | It strips every footer key. Unchanged.                                                                                                                                                                                                                                                        |
| TUI origin detail (`build_origin_detail`) and tag chips                                                  | The detail text uses `TYPE` only for `auto`. The `TYPE stitch` chip no longer appears on new agent commits, which is the intended result. `_TYPE_COLORS["stitch"]` stays for history and for agent-less commits.                                                                              |
| **`rewrite_head_subject_for_bead_relocations` in `src/sase/bead/relocation.py`**                         | When HEAD's subject names a relocated bead id and the footer has no `TYPE`, the function stamps `TYPE=beads`. On a tracked agent commit, that would silently reclassify it as `auto`. Step 2 guards it.                                                                                       |

**Why `TYPE=stitch` stays on agent-less tracked commits.** When it is the only
provenance tag, removing it would break three things.

- The commit would classify as `manual`.
- `run_owned_commit_tags` on the checkpoint message would be empty, so
  `sase stitch create --resume` would fail closed in its unpushed-ownership path
  ("checkpoint carries no SASE provenance tags").
- Outside an agent run, `_is_foreign_agent_commit` would start treating the commit as an
  unattributed raw commit.

`BEAD` or `PLAN` alone preserves origin, but only `BEAD` counts for resume and neither
replaces `TYPE` for raw-commit detection. Keep the fallback in both cases.

## Changes

### 1. Stop stamping `TYPE=stitch` when an agent identity is present

In `src/sase/workflows/commit/runtime_tags.py`, change `apply_tracked_commit_tags`:

- Resolve the runtime tags (`_resolve_runtime_commit_tags()`) first.
- If they include a non-empty `AGENT`, the updates are just the runtime tags, with no
  `TYPE`.
- Otherwise, the updates are `{"TYPE": "stitch"}` plus the runtime tags (empty in this
  case).
- In both branches, keep `"TYPE"` in `remove_keys`, together with
  `STALE_RUNTIME_COMMIT_TAG_KEYS`. A stale or caller-supplied `SASE_TYPE=...` in the
  incoming message must never survive into a tracked commit; for example,
  `SASE_TYPE=sdd` would flip the commit to `auto`.
- Keep the single `update_trailing_commit_tags` render and keep the function idempotent.
- Rewrite the docstring. It should say that tracked commits are classified `stitch`
  through `AGENT` (classifier rule 3), and that `TYPE=stitch` is the fallback marker
  only for commits with no agent identity.

Also in `runtime_tags.py`, update the comment on `RUN_OWNED_COMMIT_TAG_KEYS`. `TYPE`
stays in the set for agent-less tracked commits and for checkpoints written before this
change; do not remove it.

### 1a. Preserve resume ownership and conflict recovery

In `src/sase/workflows/commit/workflow_resume.py`, scope the following changes to
`create_commit` checkpoints whose message has `AGENT` and lacks `TYPE`. Keep the
existing comparisons for old checkpoints, agent-less commits and PR checkpoints.

- In `_adopt_unpushed_head_if_owned`, check for conflicting provenance before accepting
  a match or attempting to repair HEAD. Reject an explicit `TYPE` other than `stitch`
  anywhere in the unpushed range, including the scan after restamping. An automatic
  commit can have the same `AGENT` and `MODEL` as the checkpoint. Without this check,
  the subset test accepts it even if it carries `TYPE=sdd`. Keep the existing failure
  path that retains the checkpoint and skips publication.
- An older unpushed PR commit can also match those keys. `append_pr_tags` sets `PATCH`,
  which `run_owned_commit_tags` omits. When checking older commits on both scans, reject
  an untyped commit with a `PATCH` absent from the checkpoint. Read that tag from the
  full footer without making it a restamped key. Keep accepting older tracked commits
  with matching provenance and no type or with the historical `TYPE=stitch`.
- On the ordinary matching-subject path, `_restamp_missing_footer_tags` previously
  replaced a stale automatic type with `stitch`. Remove that stale type even when no
  other key needs repair. Preserve the rewritten body, unrelated tags and links. Git's
  `_inherit_footer_on_amend` would copy the deleted key back, so use the provider's
  full-message `reword` for this case (`vcs_reword` in
  `src/sase/vcs_provider/plugins/_git_sync_ops.py`). Fail before finalization if the
  provider cannot do the repair. Keep ordinary missing-tag repairs on
  `amend(..., no_upload=True)` and leave general amend inheritance unchanged.

### 2. Guard the bead-relocation subject rewrite

In `rewrite_head_subject_for_bead_relocations` (`src/sase/bead/relocation.py`), stamp
`TYPE=beads` only when the existing Rust binding
`require_rust_binding("classify_commit_origin")(rewritten_message)` returns `"manual"`.
This keeps the provenance rules in one place (decisions:rust-core-required). A footer
that already carries stitch provenance must keep it, so the commit stays `stitch`. Leave
the rest of the amend flow untouched.

### 3. Fix the golden-mirror wording

In `_classify_commit_footer_origin_python` (`src/sase/core/vcs_log_facade.py`), rename
the local `legacy_keys` to a name such as `tracked_provenance_keys`. Add a one-line
comment that rule 3 now classifies current agent stitch commits, not just history. Do
not change the logic: it must stay byte-for-byte equivalent to the Rust classifier.

### 4. Docs

In `docs/contribute/commit-workflow-orchestrator.md`, rewrite the **Commit origin
invariant** paragraph. It should say:

- Automatic commits carry `SASE_TYPE=<kind>`.
- Agent `create_commit` messages carry `SASE_AGENT=` and no type tag. They include
  `SASE_MODEL=` when available and `SASE_BEAD=`/`SASE_PLAN=` when relevant.
- `create_commit` messages with no agent identity carry `SASE_TYPE=stitch`.
- The classifier precedence is: `TYPE=stitch` → stitch; other `TYPE` → auto; no `TYPE`
  plus `AGENT`/`BEAD`/`PLAN` → stitch; otherwise manual.
- Historical commits that carry `SASE_TYPE=stitch` still classify as `stitch`.

Keep the surrounding paragraphs ("Footer tag prefix", the squash-merge and human-actor
notes) consistent with this. In the resume flow, describe the ownership checks for
unpushed commits and distinguish restoring a checkpointed `SASE_TYPE` from clearing a
stale automatic type in step 1a. Follow the docs conventions in the `docs_writing.md`
reference memory (read it through `/sase_memory_read` first). No memory note mentions
`SASE_TYPE=stitch`, so no memory change is needed. Do not edit `CHANGELOG.md`;
release-please owns it.

### 5. Tests

Update the assertions that pin newly _produced_ agent messages. Leave fixture inputs
that model historical or pre-change commits (`SASE_TYPE=stitch` + `SASE_AGENT=` in
resume, amend, and classifier fixtures) alone: they are valid back-compat coverage.
Known sites:

- `tests/test_commit_runtime_tags_runtime.py`:
  - Keep the no-agent case asserting `fix: bug\n\nSASE_TYPE=stitch`, renamed to make the
    no-agent condition explicit.
  - Rewrite `test_apply_tracked_commit_tags_keeps_bead_and_plan_with_type_first`. With
    `SASE_AGENT_NAME` set, the footer keeps `BEAD`, `PLAN`, and `AGENT`; has no `TYPE`;
    and `require_rust_binding("classify_commit_origin")(message) == "stitch"`. Drop the
    `TYPE`-first chip-order assertion, or replace it with `AGENT` before `BEAD`/`PLAN`.
  - Add a case: with an agent, an incoming `SASE_TYPE=sdd` (or `TYPE=stitch`) line is
    stripped.
  - Keep the idempotency test.
- `tests/test_commit_runtime_tags_workflow.py`
  (`test_create_commit_provider_receives_runtime_tags`): the expected message becomes
  `fix: bug\n\nSASE_AGENT=alice.machine_a.agent-a`.
- `tests/test_commit_workflow_publication_outcomes.py` (around the
  `SASE_TYPE=stitch\nSASE_AGENT=[bbugyi200.athena.ms--code][1]` expectation), and any
  other assertion that `git grep -n "SASE_TYPE=stitch" tests` or a failing test run
  surfaces where an agent identity is set.
- In `tests/test_commit_workflow_resume_recovery.py`, exercise a checkpoint with `AGENT`
  and no `TYPE`. A matching unpushed stitch succeeds. A same-agent `TYPE=sdd` commit at
  HEAD or earlier in the range, or an older untyped PR with an unexpected `PATCH`, fails
  without amending or finalizing and retains the checkpoint. Cover the refreshed scan
  after a repair too.
- In `tests/test_commit_workflow_resume.py`, cover restoring a dropped agent footer
  without adding `TYPE` and aborting if a stale type cannot be removed. In
  `tests/llm_provider/test_commit_finalizer_resume_provenance_e2e.py`, use the real Git
  provider to verify that a matching subject with a stale `TYPE=sdd` and otherwise
  matching tags ends up with no `TYPE`, the edited body intact, and origin `stitch`.
- In `tests/test_core_vcs_log_classify.py`, pin the derived labels for an agent-only
  footer to `("stitch",)` alongside the existing explicit-type case.
- Add relocation tests in `tests/test_bead/test_relocation.py` using a temp git repo:
  - HEAD's subject names a relocated bead id and its footer is `SASE_AGENT=...` only.
    After the rewrite, the subject is rewritten, no `SASE_TYPE=` is added, and the Rust
    classifier still returns `stitch`.
  - A footer-less HEAD still gains `SASE_TYPE=beads`, as today.
  - Existing automatic types are preserved, including when `AGENT` is present.
- Update the wording in `tests/test_commit_type_tag_contract.py`: the module docstring's
  invariant, the failure message about a missing `SASE_TYPE` helper, the
  `vcs_create_commit` allowlist comment ("stamped SASE_TYPE=stitch by
  CommitWorkflow.run()"), and the "legacy rule 3" comment on `vcs_create_pull_request`.
  These should describe the new invariant: auto commits carry `TYPE=<kind>`, and tracked
  commits carry `AGENT` or the `TYPE=stitch` fallback. The guard logic and the
  helper-name set stay as they are; `apply_tracked_commit_tags` is still the tracked
  helper.

## Out of scope

- Any sase-core change (classifier, wire, or tests) and any `sase-core-revision.txt`
  bump.
- Rewriting history. Existing `SASE_TYPE=stitch` commits keep classifying as `stitch`.
- Dropping `TYPE=stitch` from agent-less tracked commits (see the safety analysis).
- Changing `create_pull_request` footers, PR bodies, or the sase-github plugin.

## Verification

- Targeted runs while iterating: `tests/test_commit_runtime_tags_runtime.py`,
  `tests/test_commit_runtime_tags_workflow.py`,
  `tests/test_commit_runtime_tags_footers.py`, `tests/test_commit_workflow_*.py`,
  `tests/test_core_vcs_log_classify.py`, `tests/test_commit_type_tag_contract.py`,
  `tests/test_vcs_provider_git_integration.py`, `tests/test_workflows_runner.py`,
  `tests/llm_provider/test_commit_finalizer_resume_provenance_e2e.py`,
  `tests/llm_provider/test_commit_finalizer_raw_commits.py`,
  `tests/test_bead/test_relocation.py` and
  `tests/test_bead/test_sync_conflict_recovery.py`.
- Smoke-test the produced footer:
  `env -u SASE_ARTIFACTS_DIR SASE_AGENT_NAME=agent-a .venv/bin/python -c 'from sase.workflows.commit.runtime_tags import apply_tracked_commit_tags as f; p={"message":"fix: x"}; f(p); print(p["message"])'`
  should print a footer with `SASE_AGENT=` and no `SASE_TYPE=`. Replace
  `SASE_AGENT_NAME=agent-a` with `-u SASE_AGENT_NAME` for the `SASE_TYPE=stitch`
  fallback. Clear `SASE_ARTIFACTS_DIR` in both runs because the name from
  `agent_meta.json` takes precedence over the environment name.
- Run `sase tool run check` as the final gate (decisions:guarded-recipes and
  decisions:check-full-is-explicit). Do not run `just check-full`.
- Suggested commit subject:
  `feat(commit): drop redundant SASE_TYPE=stitch from agent stitch footers`.
