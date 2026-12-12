---
tier: epic
title: Ten verified bug beads, fixed one phase at a time
goal: "The ten ranked ready bug beads (sase-1wz, sase-11k, sase-1x5, sase-1t4, sase-1ud,
  sase-1ub, sase-1so, sase-1j7, sase-1nl, sase-1cg) are fixed, regression-tested, and
  closed by nine phases that run strictly one after the other.

  "
decisions:
  capture_policy:
    ask: Which prompt captures may still be published to a public agents sidecar?
    choices:
      public_evidence:
        Only bytes already public in a tracked repo; everything else stays on this
        machine
      clean_workspace_text:
        Also clean-scanned text from the agent's workspace or scratch directories
    default: public_evidence
    why: A clean secret scan does not prove that a personal file was meant to be public
    answer: public_evidence
  published_audit:
    ask:
      Should phase 1 also audit which already-published captures the new rule would have
      withheld?
    default: true
    why:
      The gate only stops new leaks; the report stays on this machine and removes
      nothing
    answer: true
  sudo_output:
    ask:
      How should a finished sudo run settle when its output contains credential-shaped
      text?
    choices:
      redact_value: Replace only the matched value and keep the rest of the output tail
      omit_tail: Drop that command's whole output tail and say it was omitted
    default: redact_value
    why: The successor agent needs the remaining output to judge what the commands did
    answer: redact_value
phases:
  - id: capture_privacy
    title: Private prompt captures never reach a public sidecar (sase-1wz)
    depends_on: []
    size: large
    description:
      "capture_privacy: gate pooled prompt captures on source provenance and the
      verified visibility of the destination sidecar, withhold unscannable binaries,
      cover records pooled before the fix, and tell the user what stayed local
      (sase-1wz)."
  - id: rust_swap
    title: Rust dev install replaces the extension atomically (sase-1ud)
    depends_on:
      - capture_privacy
    size: medium
    description:
      "rust_swap: make rust-dev-install build to staging and rename sase_core_rs into
      place so concurrent importers always see a whole old or new extension (sase-1ud)."
  - id: wait_settlement
    title: Same-plan waits resolve when the producer settles (sase-11k)
    depends_on:
      - rust_swap
    size: medium
    description:
      "wait_settlement: make logical same-plan waits on proc and agent units resolve at
      terminal settlement instead of launch, in sase-core plus the Python wait resolver,
      without hanging older callers (sase-11k)."
  - id: provenance_id
    title: Long config paths no longer fail finalizer planning (sase-1t4)
    depends_on:
      - wait_settlement
    size: small
    description:
      "provenance_id: add one core rule for a bounded, deterministic finalizer
      provenance id and use it in both Python producers, keeping today's id for paths
      that already fit (sase-1t4)."
  - id: helper_guard
    title: Helper guard sees through wrapper commands (sase-1x5)
    depends_on:
      - provenance_id
    size: medium
    description:
      "helper_guard: deny root-only sase commands behind known wrappers and nested shell
      strings in the Claude helper guard, without blocking commands that only mention
      them (sase-1x5)."
  - id: monitor_recovery
    title: Dead monitors always settle exactly once (sase-1ub, sase-1so)
    depends_on:
      - helper_guard
    size: large
    description:
      "monitor_recovery: reconcile terminal-but-unsettled monitors and PID-less running
      monitors whose supervisor is gone, with at most one follow-up and no stale
      relaunches (sase-1ub, sase-1so)."
  - id: attachment_key
    title: Attachment stores resolve from managed workspaces (sase-1j7)
    depends_on:
      - monitor_recovery
    size: medium
    description:
      'attachment_key: resolve the canonical project key before looking up attachment
      stores and the outbox, and report an invalid key instead of "no store" (sase-1j7).'
  - id: sudo_receipt
    title: Sudo runs settle when output looks like a credential (sase-1nl)
    depends_on:
      - attachment_key
    size: medium
    description:
      "sudo_receipt: sanitize credential-shaped text in sudo command output before the
      ledger is fitted and stored, while still refusing credential-shaped request data
      and receipt fields (sase-1nl)."
  - id: restart_draft
    title: A failed draft stash cancels the TUI restart (sase-1cg)
    depends_on:
      - sudo_receipt
    size: small
    description:
      "restart_draft: stash the open prompt before any restart side effect and cancel
      the restart with the existing error toast when the stash write fails (sase-1cg)."
proposed_by: bbugyi200.athena.research.6j.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-12 10:08:55
status: wip
---

- **PROMPT:**
  [prompts/202612/ready_bug_beads_sequential_fix.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/ready_bug_beads_sequential_fix.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                          | Why                                                                             |
| ------------ | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| derives-from | research:202612/ready_bug_beads_sequential_fix_epic/ready_bug_beads_sequential_fix_epic__final.md | Supplies the ranked ten beads, the fix guidance, and the sequential phase order |

<!-- sase:links:end -->

# Plan: Ten Verified Bug Beads, Fixed One Phase at a Time

## Context

The report
`research:202612/ready_bug_beads_sequential_fix_epic/ready_bug_beads_sequential_fix_epic__final.md`
(lead `research.6j.final`, 2026-12-12) screened 464 active task beads, ranked ten real
bugs, and recommended building them as one sequential epic. This plan adopts its ranking
and phase order.

| Phase | id                 | Bead(s)            | Report rank | Why this slot                                          |
| ----: | ------------------ | ------------------ | ----------: | ------------------------------------------------------ |
|     1 | `capture_privacy`  | sase-1wz           |           1 | The only harm a later fix cannot undo                  |
|     2 | `rust_swap`        | sase-1ud           |           5 | Later phases rebuild the Rust core                     |
|     3 | `wait_settlement`  | sase-11k           |           2 | sase-core change and pin move                          |
|     4 | `provenance_id`    | sase-1t4           |           4 | Removes a launch blocker that could hit our own agents |
|     5 | `helper_guard`     | sase-1x5           |           3 | Guard churn from sase-1x4.11 has settled               |
|     6 | `monitor_recovery` | sase-1ub, sase-1so |        6, 7 | Both defects live in one predicate                     |
|     7 | `attachment_key`   | sase-1j7           |           8 | Independent                                            |
|     8 | `sudo_receipt`     | sase-1nl           |           9 | Independent                                            |
|     9 | `restart_draft`    | sase-1cg           |          10 | Small closer, TUI only                                 |

Each phase depends on the one before it, so `depends_on` enforces the order. Do not
launch phases in parallel or by hand with `%wait`; phase 3 fixes a defect in that path.

### Re-verified while planning

Checked 2026-12-12 at sase `7ea3c61c27` and sase-core `89d44947`:

- All ten beads are still `ready` and no epic owns them.
- sase-1x5 reproduces: the bare command is denied, and the `timeout`, `env`, `nice`, and
  `bash -c` forms all pass.
- sase-1j7 reproduces from a managed workspace: the key resolves to `sase-org/sase`, the
  store is `None`, and the canonical key `gh_sase-org__sase` finds an existing store.
- sase-1so's live example (`gvw2ee77qc5a`) is still `running` after 64 days with no PID.
- The other mechanisms were confirmed in current source.

### Where the code changes the report's guidance

- **Phase 1.** `capture_prompt_file_ref` records no VCS provenance for any `@file:`
  path. Applied literally, "withhold whatever lacks tracked provenance" would withhold
  tracked public files too, so provenance must be recorded first. A file tracked in a
  _private_ repo is also not publishable evidence.
- **Phase 2.** There is one build site to fix. `rust-dev-install-uv-tool` only delegates
  to `rust-dev-install`.
- **Phase 3.** A new core that simply requires settlement facts would make an older
  released sase wait forever, because it never sends those facts.
- **Phase 4.** The catalog also shows the id to people, so a digest must not replace the
  readable path there.
- **Phase 6.** A PID-less monitor also has no recorded supervisor identity, so the
  existing boot check cannot classify it. It must settle as `lost`; settling it as
  `failed` would launch its 64-day-old follow-up.
- **Phase 8.** The receipt is validated more than once, so `token=[REDACTED]` would be
  rejected on the second pass.
- **Phase 9.** The stash helper is in
  `src/sase/ace/tui/actions/agent_workflow/_prompt_bar_stash.py`.

### The report's open questions

- The sase-1wz withholding policy is the `capture_policy` decision. The sase-1nl fix
  shape is settled as "sanitize output, refuse everything else"; `sudo_output` picks how
  much output survives.
- sase-1x5 timing is settled: all five sase-1x4.11 phases are closed. Only its landing
  remains.
- sase-1ub and sase-1so stay in one phase with separate regression tests.
- Bead freshness was rechecked above. The baseline is recorded below.

### Known red baseline

Master Gate run 48986072266 at `7ea3c61c27` already fails. Do not attribute these to a
phase, and do not fix them here:

- `lint`: `toobig` on `tests/test_plan_escalation_stage.py` (1038 lines)
- `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`
- `tests/test_agent_escalate_cli.py::test_escalate_help_documents_sorted_options`
- `tests/test_bead/test_beads_db_single_owner.py::test_coordinated_writers_keep_unique_child_ids`
- `tests/test_contention_shards.py::test_a_real_sharded_xdist_run_imports_and_runs_every_file_exactly_once`

### Governing decisions

- `decisions:rust-core-required` governs phases 3 and 4, and any shared policy that
  phase 1 adds.
- `decisions:helpers-return-roots-declare` governs phase 5.
- `decisions:host-owned-completion` and `decisions:handoffs-end-through-host-completion`
  govern phase 6.
- `decisions:global-install-is-human-only` governs phase 2.
- `decisions:check-full-is-explicit` governs verification in every phase.

## Rules for every phase

- **Read first.** Read each assigned bead in full with `sase bead read <id> -r "<why>"`.
  If it was closed since approval, verify the fix on current master, record the
  evidence, and close the phase without code changes. Do not swap in another bead.
- **Fail first.** Write a regression test that fails on the unfixed code, one per bead,
  before changing behavior. Tests that encode the bug are named below and must change.
- **Stay in scope.** Keep existing assertions, refusals, budgets, and timeouts unless
  the phase names them. Add no skips, xfails, or flake-baseline entries.
- **sase-core changes.** Open the repo with `/sase_repo`, read its `AGENTS.md`, and run
  `sase tool run check` there. Let host completion move `sase-core-revision.txt` when
  one turn changes both repos. Never invent a SHA.
- **Verification.** Read the `lint_and_test` memory, run focused tests, then
  `sase tool run check` in each changed repo. Do not run `just check-full`. Read
  `docs_writing` before editing `docs/`, `tools` before editing `tools/`, and `ace` and
  `tui` before editing the TUI.
- **Bead hygiene.** Never create beads. Record out-of-scope findings as
  `PROPOSED FOLLOW-UP:` notes on the phase bead. Record
  `TASK RESOLVED: <task-id> — <evidence>` there too, and close only the phase bead. The
  lander closes the task beads.

## Phase capture_privacy: private captures never reach a public sidecar (sase-1wz)

**Defect.** Launching an agent copies each referenced local file into a workspace pool.
`filter_publishable_pool_records`
(`src/sase/agents_sync/prompt_archive/protection.py:366`) later copies pooled bytes into
the agents sidecar, which is a public GitHub repo for sase. It checks only the bytes:

- Text passes if a secret scanner finds nothing. The source path is never considered.
- Binaries are copied with no scan (`_copy_binary_object`). The second barrier,
  `unstage_unpublishable_archive_paths`, also skips them.
- `sidecar_visibility` is recorded and printed in the launch notice, but never gates
  anything.

**Required behavior.**

- Decide publication from two facts: where the bytes came from, and whether the
  destination is verified private. Keep the existing secret scan as a further
  requirement; passing it is never sufficient alone.
- Public evidence means the bytes equal a blob on the remote default branch of a repo
  whose remote is verified public. Untracked, ignored, modified, and private-repo files
  are not evidence.
- Verify the destination from `target.remote_url`, not from the configured visibility.
  Treat an unknown result, a probe failure, or missing provenance as public-destination
  and not publishable.
- Never publish a binary to a public sidecar unless it has that same public evidence.
- Apply the gate when publishing, so records pooled before the fix are covered. Older
  rows that cannot prove provenance are withheld.
- Enforce the gate at both barriers, and on the deferred publication path.
- Withheld files keep their local pooled copy, so the running agent is unaffected. The
  published prompt still renders, with that reference unlinked.
- The "Captured @file references" notice (`src/sase/artifact_ref_prompt.py`) says for
  each file whether it is publishable or stays on this machine.

**Approach.** Reuse the bead-attachment policy instead of writing a second one:
`attachment_audience_decision` and `attachment_sensitive_path_reason` in sase-core,
`checkout_facts` in `src/sase/bead/attachments/provenance.py`, and
`resolve_remote_visibility`. Record provenance in both capture paths,
`stage_prompt_artifact` and `capture_prompt_file_ref`. Extend the core rule table only
if the existing facts cannot express the chosen policy.

> [!decision] capture_policy = public_evidence Do not accept the rule table's "workspace
> text" and "self-produced media" evidence for prompt captures.

> [!decision] capture_policy = clean_workspace_text Accept the rule table's "workspace
> text" evidence as well: clean-scanned text inside the agent's workspace or scratch
> roots. Media still needs public evidence.

> [!decision] published_audit Add a read-only check that lists objects already in the
> agents sidecar that the new rule would have withheld. Write the detailed list only to
> a private file under the SASE home. Delete nothing and rewrite no history. Bead notes,
> commits, and published output get only the count, because those are public. The lander
> tells the user the count and where the file is.

**Test isolation.** `tests/test_artifact_ref_uses.py:82` calls
`process_artifact_references` without changing directory, so each run adds rows to the
real workspace pool. Point it at a temporary workspace while working here.

**Tests.** Cover each of these against a public, a private, and an unverifiable
destination:

- an untracked file outside every repo, a file in a private repo, and a modified tracked
  file;
- a tracked public file through both capture paths;
- a binary with and without public evidence;
- a manifest row written before the fix, and a binary already sitting in the sidecar
  worktree uncommitted.

**Docs.** Update the Allow-Listed Files and Publication sections of
`docs/reference/artifact-references.md`.

**Done when** an untracked text file and an untracked binary referenced with `@file:`
are both withheld from a public sidecar end to end, while a tracked public file still
links.

## Phase rust_swap: the extension is replaced atomically (sase-1ud)

**Defect.** `just rust-dev-install` runs `maturin develop`, which deletes
`sase_core_rs.abi3.so` and then copies about 60 MB over it. A process importing it
during the copy finds no module or dies of SIGBUS. Six such crashes were recorded on
athena and apollo.

**Fix.**

- Build to a staging location, copy to a temporary file in the destination directory,
  and rename it into place. `_copy_atomic` in `src/sase/dev_update/prebuild_consumer.py`
  already does this for the prebuilt path; share that logic.
- Keep a first install working, when the target venv has no `sase_core_rs` registration
  yet.
- Preserve the current order: capture source identity, build, install, purge stale
  extensions, install the LSP server, then write the freshness stamp. A failed build
  must leave the old extension and stamp untouched.
- Use the same step for the `maturin develop --release` fallback inside `rust-install`.
  Leave its cached-wheel path alone and record it as a `PROPOSED FOLLOW-UP:` if it shows
  the same window.

**Tests.** Extend `tests/dev_update/test_swap_repro_native.py` with importers running in
a loop during a swap: every import must succeed. Cover a failed build, a first install,
and the recipe order in `tests/test_justfile_lint_setup.py`.

Use throwaway venvs only. Never run the recipe against the production uv-tool install.

**Done when** repeated swaps under concurrent imports produce no SIGBUS and no missing
module.

## Phase wait_settlement: same-plan waits resolve at settlement (sase-11k)

**Defect.** When one unit in a launch plan waits on another, `resolved_wait_outcome`
(`crates/sase_core/src/agent_launch/admission.rs:594` in sase-core) treats the
producer's `Eligible` or `Launched` phase as done. The dependent starts while the
producer is still running, or before it starts.
`docs/reference/macros/directive-syntax.md` already says a dependency is satisfied "when
the target settles".

**Required behavior.**

- `Skipped`, `ConditionError`, `LaunchError`, and `Cancelled` resolve the wait at once,
  as today.
- `Eligible` never resolves it.
- `Launched` resolves it only when the producer's proc or agent has reached a terminal
  state. The dependent receives that terminal outcome, so a failed producer is visible
  to `%if::`.

**Approach.**

- In Python, `resolve_external_wait_facts`
  (`src/sase/agent/launch_admission_runtime.py`) skips logical waits. Emit facts for
  launched local producers from their recorded identity, using the same
  `_resolve_agent_wait` and `_resolve_proc_wait` that external waits use. Handle the
  `pid:<n>` identity that dispatch records when an agent has no name; it must not wait
  forever.
- In core, require that fact for a launched logical producer. Released sase versions
  accept newer cores, so make the stricter rule opt-in through a new optional input that
  the updated Python always passes. Without it, core keeps today's behavior.
- Producers dispatched to another machine have no local terminal record. Keep today's
  behavior for them, say so in the docs, and record a `PROPOSED FOLLOW-UP:`.

**Tests.** Cover proc and agent producers, forward references, a producer that succeeds,
fails, is skipped, or is cancelled, a coordinator restart while waiting, an unnamed
agent, a remote producer, and an old caller that omits the new input. Review
`test_launch_admission_mixed_matrix.py` and `test_launch_admission_dispatch_core.py` for
expectations that assume launch is enough.

**Done when** a unit waiting on a running same-plan proc does not start until that proc
is terminal, across a coordinator restart.

## Phase provenance_id: long config paths no longer fail planning (sase-1t4)

**Defect.** `_primary_provenance_id` (`src/sase/finalizers/config.py:444`) and
`_provenance_id` (`src/sase/finalizers/catalog.py:187`) build `<layer>:<absolute path>`.
sase-core rejects ids over 160 bytes, so a long config path fails every launch that
selects that finalizer, before the provider starts.

**Fix.**

- Add one function in the sase-core `finalizer` module that takes the layer and optional
  path and returns the id. Expose it through `sase_core_rs` and call it from both Python
  producers.
- Return today's exact string when it fits in 160 bytes, so sealed plans from before the
  upgrade still match in `src/sase/finalizers/plan.py`.
- Otherwise return the layer plus a digest of the full path. Measure bytes, not
  characters, and stay bounded even if the layer name is long.
- Keep the full layer and path in the catalog's "Configured from" line and in
  diagnostics.

**Tests.** Cover lengths just under, at, and over the limit, a multi-byte path, two long
paths that share a prefix, and a sealed plan compared with its snapshot. The fakey
hijack canaries named in the bead must pass with a long `TMPDIR`.

**Done when** a finalizer configured from a path over 160 bytes plans and runs normally.

## Phase helper_guard: the guard sees through wrappers (sase-1x5)

**Defect.** Native Claude helpers must not run root-only commands such as
`sase final submit`. `_match_denied_argv`
(`src/sase/llm_provider/_claude_helper_guard.py:105`) checks only the first word, so any
wrapper in front of `sase` hides the command. This happened for real during the sase-1x4
landing.

**Fix.**

- Before starting, check `git log` on the guard for new changes.
- Peel `timeout`, `env`, `nice`, `nohup`, `stdbuf`, `command`, `exec`, and `time`,
  including stacked wrappers, their options and positional arguments, and `--`.
- Re-check the string passed to `bash -c`, `sh -c`, and `zsh -c`, including combined
  flags such as `-lc`, with a small recursion limit.
- Handle backticks. The current splitter already covers `$(...)`.
- Split on shell separators only outside quotes. Today
  `bash -c "cd x && sase final submit"` is cut inside the quotes, which would defeat the
  nested check.
- Keep the script standard-library only and fast, since it runs on every Bash call.

**Limits.** This is a guardrail, not a shell sandbox. Say so in the module docstring and
in the Native helpers section of `docs/reference/providers/claude.md`.

**Tests.** In `tests/llm_provider/test_claude_helper_guard.py`, cover each wrapper alone
and stacked, nested shells, an absolute path to `sase`, and malformed quoting. Also
prove what stays allowed: root calls with no `agent_id`, read-only forms such as
`timeout 5 sase final status`, and commands that only mention a denied form, such as
`rg "sase final submit"`.

**Done when** the five commands in the bead are all denied for a helper and none of the
allowed cases regress.

## Phase monitor_recovery: dead monitors settle exactly once (sase-1ub, sase-1so)

**Defects.** Both come from `should_reconcile_dead_supervisor`
(`src/sase/monitor/reconcile.py`):

- **sase-1ub.** `finish_monitor` saves the final state first, then launches the
  follow-up, and marks the monitor settled last. If the supervisor dies in between, the
  predicate rejects the record because it is no longer `running`.
  `reconcile_dead_supervisor` and `monitor_blocking_start_for_lane` reject it
  separately.
- **sase-1so.** The predicate returns early when no PID was recorded, so a monitor whose
  proc died before reporting a PID stays `running` forever.

**Required behavior for terminal but unsettled records.**

- Recover only when the supervisor is confirmed dead. A live supervisor may still be
  inside `wait_for_followup_started`, after it released the lane lock.
- Keep the recorded state, exit code, and timeout kind. Never relabel a successful
  command as failed.
- Launch at most one follow-up. If one was launched or an outcome was recorded, only
  finish the remaining settlement steps. The plan must close the gap between launching
  the follow-up process and recording it.
- If the record is from an earlier boot and no follow-up was recorded, settle it without
  launching one and record why. Boot recovery belongs to sase-1ra.11.
- Leave records with a pending hijack to the hijack settlement path.

**Required behavior for running records with no PID.**

- Reconcile when no live proc owns the monitor and it either started before the current
  boot or is past a startup grace longer than the 20-second start acknowledgement. Judge
  the boot from the start time, because these records have no supervisor identity.
- Settle as `lost`, never `failed`, so the stale follow-up is not launched.
- Do not release the recorded workspace claim without a proven owner.
  `release_monitor_claim` already refuses this; keep that guard, since the workspace may
  belong to another agent by now.

**Keep unchanged.** Records that are `staged` or held for recovery also have no PID and
must not be touched; athena has four. Settled records and fresh PID-less records must
still be rejected before any proc-store read, because a sweep runs this check every few
seconds.

**Tests.**

- Kill the supervisor at each write boundary in `finish_monitor`, with a successful, a
  failed, and a timed-out command. Reconcile twice from two readers. Each case converges
  to one settlement and at most one follow-up.
- For PID-less records, cover fresh, past grace, earlier boot, live proc, and staged.
- Update `test_should_reconcile_dead_supervisor_skips_proc_lookup_for_terminal_record`
  in `tests/monitor/test_monitor_store_reconcile.py`, which encodes the PID-less skip.

**Done when** the fault-injection tests pass. The lander confirms `gvw2ee77qc5a` settles
as `lost` with no new agent once the fix is installed.

## Phase attachment_key: attachments resolve from managed workspaces (sase-1j7)

**Defect.** `resolve_project_key` (`src/sase/bead/attachments/upload/discovery.py:18`)
prefers the raw checkout marker key, `owner/repo`. Stores and the outbox are filed under
`gh_owner__repo`. The slash makes the path invalid, `hidden_clone_path` swallows the
error, and every managed workspace reports that no store exists.

**Fix.**

- Return the canonical project key from `resolve_project_key` for both forms, through
  the existing project registry. `infer_project_name_from_cwd` already does this
  canonicalization; do not write a second matcher.
- Normalize an explicit `bead_context.project_key` too.
- Report an invalid or unresolvable key as its own error, so the CLI and the attachment
  doctor checks can tell it apart from "no store configured".
- Check every caller for the same raw key: `upload/protocol.py`, `fetch.py`,
  `cli_attachment_publish.py`, `attachment_doctor.py`, and
  `doctor/checks_attachment_store.py`.

Do not change attachment privacy rules. Uploads that silently did nothing will start
working, so add a test that a private attachment still goes only to a private store. No
outbox migration is needed, because the outbox already rejects keys with a slash.

**Tests.** Use a realistic managed-checkout marker with an empty cache. Cover public and
private reads, upload discovery, an already canonical key, an unknown project, and the
invalid-key error.

**Done when** `discover_shared_store(None)` finds the existing store from a managed
workspace.

## Phase sudo_receipt: finished sudo runs settle (sase-1nl)

**Defect.** `validate_sudo_receipt` (`src/sase/sudo/receipt.py:29`) scans the whole
receipt for credential-shaped text, including command output. A line such as `token=abc`
blocks settlement after the privileged commands have already run, which invites a second
run.

**Fix.**

- Sanitize credential-shaped matches in `entries[].output_tail` and the runner's
  `diagnostic` text. Both are free text produced after the commands ran.
- Keep refusing credential-shaped keys anywhere in the receipt, and credential-shaped
  values in every other field. Request, argv, and environment checks do not change.
- Sanitize before `fit_sudo_receipt_for_settlement`, since it can change the length.
  Cover every path that settles a receipt: `commands.py`, `answer_ops.py`,
  `detach_finalize.py`, and `notification_gates/executor_transport.py`.
- Make it idempotent. A sanitized receipt is validated again and must pass.
- Never write the matched value to the stored receipt, an error message, or a log that
  the settlement path creates.
- Keep this next to the existing Python rule. It needs no core change.

> [!decision] sudo_output = redact_value Replace the value after the marker up to the
> end of that token or quoted string, and leave the rest of the tail readable.

> [!decision] sudo_output = omit_tail Replace the entire affected output tail with a
> fixed note that it was omitted. Other commands' tails stay intact.

**Tests.** Cover `token=abc` in output settling on the local, detached, and remote
paths; several matches and a quoted value; a match at the truncation boundary; a receipt
with a `password` key still refused; and the original value absent from everything
stored.

**Docs.** Update the ledger acceptance paragraph in `docs/reference/automation/sudo.md`,
which says a ledger must carry no credential-shaped data.

**Done when** a completed run whose output contains `token=abc` settles as approved and
its successor can read the sanitized ledger.

## Phase restart_draft: a failed stash cancels the restart (sase-1cg)

**Defect.** Before restarting, the TUI saves the open prompt draft. When that write
fails, `_stash_prompt_bar_before_restart` turns the failure (`None`) into "no draft"
(`False`), and `_restart_tui` (`src/sase/ace/tui/actions/axe_quit.py:211`) exits anyway.
Quit already handles the same failure by staying open.

**Fix.**

- Keep the three results distinct: saved, nothing to save, and failed. Treat an
  exception as failed.
- Run the stash first in `_restart_tui`, before it sets `exit_action` or stops the stall
  watchdog. On failure, show the quit path's message,
  `Failed to stash prompt draft — staying so no text is lost`, and return with the TUI
  fully live.
- Leave `_quit_draft_stash_attempted` clear after a failure, so the next quit or restart
  tries again.
- The automatic restart after an update (`src/sase/ace/tui/update_restart.py`) uses the
  same method. A cancelled restart there must not loop, and a manual restart must still
  work afterwards.

**Tests.** Replace `test_restart_tui_still_quits_when_restart_stash_raises` in
`tests/ace/tui/actions/test_axe_stop_quit.py` and
`test_stash_prompt_bar_before_restart_swallows_write_failure` in
`tests/ace/tui/test_restart_prompt_stash.py`; both encode the bug. The expected order
becomes stash, watchdog, quit. Cover both restart options, the update restart, a failure
followed by a successful retry, and a restart with no draft.

**Docs.** Update `docs/reference/tui/global-controls.md`, which documents that a failed
save still restarts.

**Done when** a restart with an unwritable stash leaves the TUI running with the draft
intact.

## Landing

1. Confirm every phase bead is closed and has a `TASK RESOLVED:` note for each assigned
   bead, then run `sase tool run check` on the integrated tree.
2. Close the ten task beads with `sase bead close <id> --note "<evidence>"`.
3. Once the fixes are installed, check `tools/swap_overlap_census` for new SIGBUS or
   missing-module rows, and check `gvw2ee77qc5a`. The install itself is the user's step.
   If it has not happened yet, report these as pending and do not block the landing.
4. Triage `PROPOSED FOLLOW-UP:` notes through `/sase_new_task`.

## Out of scope

- Removing anything already published to the public agents sidecar. That needs a history
  rewrite, which is the user's call after the audit.
- Fixing the red baseline listed above.
- The report's substitutes, which stay as ready beads: sase-1j2 (the strongest next
  candidate), sase-1sj, sase-1x7, sase-1mb, sase-1ct, sase-1w6, and sase-19y. sase-1x7
  is tied to a 2026-12-26 gate and should be scheduled separately.
- Beads the report excluded because live epics own them or adjacent work, including
  sase-1qj and sase-1si.
