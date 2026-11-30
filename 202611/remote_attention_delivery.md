---
tier: epic
title: Keep unique remote bead gates without duplicate alerts
goal: Suppress remote echoes of locally covered bead gates, apply beads delivery rules,
  and refresh corroboration quietly without breaking mixed-version hosts.
parent_bead: sase-1w1.6
phases:
- id: context_contract
  title: Define safe bead identity and semantic attention fingerprints
  size: medium
  depends_on: []
  description: 'context_contract: add the Rust context contract, projection and comparison
    policy, with bindings and fixtures covering all four bead gate kinds.'
- id: context_transport
  title: Transport attention context through an additive fleet endpoint
  size: medium
  depends_on:
  - context_contract
  description: 'context_transport: add a bounded optional context read to the gateway
    and federation worker while preserving the existing attention wire and answer
    revision.'
- id: inbox_policy
  title: Suppress local echoes and reconcile semantic changes atomically
  size: medium
  depends_on:
  - context_transport
  description: 'inbox_policy: apply Rust identity and semantic change decisions to
    the durable inbox, preserve browsing state on migration and corroboration, and
    classify retained bead rows as beads.'
- id: toast_policy
  title: Apply semantic deduplication and delivery rules to direct toasts
  size: medium
  depends_on:
  - inbox_policy
  description: 'toast_policy: carry context into followed attention, migrate notice
    deduplication, and resolve direct remote toast delivery through the same notification
    projection and rules.'
- id: acceptance
  title: Verify upgrade orders and document remote notification delivery
  size: medium
  depends_on:
  - toast_policy
  description: 'acceptance: add cross-layer acceptance coverage, verify Telegram eligibility,
    update references, and record read-only baseline and post-install measurement
    commands.'
proposed_by: bbugyi200.athena.sase-1w1.6
proposed_with: codex/gpt-6-astra
create_time: 2026-11-29 15:04:27
status: done
bead_id: sase-1w1.6.1
---

- **PROMPT:** [prompts/202611/remote_attention_delivery.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202611/remote_attention_delivery.md)
- **PARENT:** [202611/athena_notification_storm_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md)
- **BEAD:** [sase-1w1.6.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1w1/sase-1w1.6.1.md)

# Complete remote-attention phase sase-1w1.6

## Scope and governing choices

This is a child epic of **sase-1w1.6**, implementing only the `remote_attention` phase
of `plan:202611/athena_notification_storm_fixes.md`. Its accepted decision is
`remote_bead_gates = keep_unique`: keep exporting bead gates, suppress copies when their
projects have local bead-gate coverage, and preserve remote answering for projects that
are not covered locally. Do not reopen this decision. The parent's other decisions
belong to sibling phases.

Read the parent plan and
`research:202611/athena_roost_sidecar_notification_storm/athena_roost_sidecar_notification_storm.md`
through `sase artifact read`. The sibling
`athena_roost_sidecar_notification_storm__gem.md` provides the row IDs and Telegram
delivery evidence. Open a missing research sidecar with `/sase_repo` before retrying the
audited read.

Governing decisions:

- `decisions:rust-core-required`: identity, semantic comparison, suppression and
  notification classification are shared Rust policy. Python performs I/O and adapts
  results; Textual performs presentation.
- `decisions:check-full-is-explicit`: use the recorded `check` recipe, never broaden to
  `check-full` without an explicit instruction.
- `decisions:handoffs-end-through-host-completion`: stage monitors and finish through
  `/sase_final`; never wait for a staged successor.

No memory edits are authorized. Follow the parent's live-host restrictions: no installs,
notification dismissals, state repairs, roost changes or repository creation. Use
synthetic projects for tests. New follow-ups go in `PROPOSED FOLLOW-UP:` notes on the
worker's phase bead, not new task beads.

## Findings and why this is an epic

The assigned phase has no previous-work notes. The checked source already contains
stable `(origin installation, notification UUID)` row identity (sase commit
`0386c59150`), atomic field-scoped writes (`4ae3b32f5c`), sticky same-revision dismissal
and polling-timestamp suppression. Extend those mechanisms.

The missing work is spread across independently testable boundaries:

- `sase-core/crates/sase_core/src/fleet_attention.rs` exports bead gates but omits their
  project/action identity. `FleetAttentionEntryWire` rejects unknown fields; fleet
  contract schema version is currently 7.
- The exported `request_key.request_id` is the notification UUID, **not** the
  deterministic gate bundle request ID. Gate regeneration adopts the notification UUID,
  so corroboration can change the raw revision without changing row identity.
- The current revision hashes summary text and is also the owner's answer precondition.
  Reusing that revision for announcement causes the flood.
- `src/sase/dispatch/attention_inbox.py` sets every remote row's panel to `attention`
  and resurfaces on raw revision changes. `_remote_attention.py` directly calls
  `self.notify` after the separate notice ledger, without consulting delivery rules.
- `BeadStaleCleanup` contains a roster spanning projects, not one project/bead pair.

Each phase below is bounded to one coding agent. Dependencies are serial because the
phases deliberately share fleet contracts and projection code.

## Fixed design

### Preserve the existing attention wire and answer semantics

Do not add fields to legacy `FleetAttentionEntryWire`, repurpose its `preview` or
`settled_response`, encode metadata into titles, or alter its revision algorithm.
Existing inventory, followed attention, answer intents and stale-answer checks keep
their current wire shape and semantics. This prevents an upgraded owner from
invalidating every old viewer's strict parser or changing every pending revision.

Add a separate, bounded, authenticated **POST `/api/fleet/v1/attention/context`** read
endpoint with its own context schema version 1. Its request is a list of existing
request keys and observed raw revisions. Its response supplies context only for the
matching current request and revision; missing, settled, unsupported or raced requests
have explicit per-item outcomes. It never executes a gate.

The worker first performs the existing attention/inventory read, then requests context
for those returned entries, bounded by the same page/batch and overall deadline. Keep
the old snapshot/page JSON intact and attach a separately validated `attention_contexts`
companion to the federation host result. Do not pass that companion through a legacy
entry parser. This is an additive local result field, not an addition to the strict
fleet response or an overload of `schema_version`.

Advertise context-read support through the existing resource capability mechanism. Older
owners return normal legacy inventory. Missing capability or a confirmed unsupported
endpoint selects that path without repeated failing probes; a context error must not
discard a successfully fetched inventory or settle absent rows. The new reader works
with old caches lacking context. Cache context with the origin, request key, raw
revision and observation; never attach context from another revision/host. Cache-only
polls remain network-free. Do not extend inventory paging in this epic.

The old-reader/new-owner and new-reader/old-owner combinations remain operational. The
new suppression/classification requires validated context from the owner; legacy entries
retain their existing behavior until that owner is upgraded. This limitation must be
documented. No fallback guesses project identity from a title, bead prefix, display
label, path, alias or a notification UUID.

### Context describes policy, not an execution target

Define a strict Rust context value containing:

- context schema version, full origin/request key and matching raw revision;
- source action, restricted to the four bead actions for bead policy;
- a complete list of stable project identifiers and bead identifiers, or an explicit
  incomplete/unknown identity state;
- a versioned `semantic_revision`, a digest of reviewable action content with
  corroboration and presentation-only volatility excluded.

Use the canonical project identity already carried by gate payloads and matched by the
lifecycle registry, not display names. Preserve exact identities; do not silently equate
projects with equal basenames. Single-bead gates have one target. Cleanup gates include
the full represented roster and indicate omitted/unknown coverage. Only suppress a
grouped gate when **all** represented projects are locally covered and its identity
coverage is complete. Keep mixed-project or incomplete groups visible as beads so
unregistered-project work is not hidden. Do not rewrite a remote cleanup gate into a
partial executable selection.

Derive context from the owner-side notification and its validated, owned gate request.
Existing gate `action_data` has `request_path`, `request_kind` and bundle identity;
actual project/bead identity is in the request payload. Read pending requests at
projection time so gates created before upgrade also gain context. Reuse established
gate loading/validation and ownership checks; do not trust an arbitrary path in action
data or alter persisted request envelopes to backfill. Pass normalized facts to pure
Rust policy, with filesystem work at the host bridge. Export only bounded identity and
hashes, never local paths, command bodies, arbitrary payload JSON or credentials.
Validate each item independently so one malformed gate does not take down inventory.

The semantic digest includes actionable meaning: source action, targets, title, authored
description/notes, size/references/type fields where rendered, reopening episode, snooze
conditions, cleanup membership/criteria, and option IDs, labels, feedback/TTY/input
requirements. It excludes corroboration evidence/counts, observation timestamps,
elapsed-age text and renderer bookkeeping. Specify the per-kind input projection
explicitly and test its exclusions; do not strip all numbers or omit all summaries.
Changed descriptions, target membership, wake conditions and answer options must still
count as new reviewable content.

This digest controls announcement only. The raw revision and full entry remain current
in modal/answer payloads, preserving the owner's existing stale-revision protection even
after a quiet text refresh. Non-bead gates and questions retain their current
raw-revision behavior.

### Receiver decisions and migration

Gather local project coverage once per background reconciliation using the same enabled,
non-home, non-system project policy as `src/sase/scripts/_bead_gate_projects.py`; use
lifecycle/store reads without materializing repositories. Supply coverage plus its
completeness to Rust. A failed inventory read or unavailable local bead store does not
prove coverage and cannot hide unique remote work. Re-evaluate when the project
lifecycle changes.

For each known bead context, Rust decides whether to suppress it, which declared panel
to use (`beads`), and whether the update is semantic activity. Keep action
`RemoteAttention` and its remote answer payload so clicking still answers the owner. Do
not label every remote gate as a bead. Use the existing core panel classification and
rule resolution, including mute/snooze precedence, for all consumers.

Do not create a row for a covered local echo. Existing echoed rows are quietly
auto-dismissed through the existing field-scoped reconciler with explicit provenance,
without answering/canceling either gate. Reversible suppression must remain distinct
from a user's dismissal. Removing local coverage can restore a still-pending unique
remote row, subject to its user browsing state and the existing resurfacing policy.

For retained rows, update text and the raw answer entry on corroboration without
changing `timestamp`, `resurfaced_at`, `read`, `dismissed`, `muted` or `snooze_until`.
An actual semantic change resurfaces once. Implement the authoritative transition under
the Rust notification store lock, preserving concurrent user dismissals; a Python
pre-read decision alone is insufficient. Avoid whole-store replacement.

Migration is per existing request and idempotent. Adding context or a semantic baseline
is not activity. For a legacy row, unchanged raw revision is a quiet baseline adoption.
When raw revision changed, compare its stored old entry with the new entry using an
explicit, tested legacy presentation normalizer for the known bead summary formats,
ignoring only known corroboration/age decorations. Observable meaningful changes still
resurface. Unknown comparisons retain conservative legacy behavior. Never reset every
row or dedup key on upgrade.

Keep the existing per-revision row migration and fresh/complete-host absence guards. Do
not absorb `sase-1ul` (dismissals lost after compaction), `sase-1av` (inventory paging),
or `sase-1ur` (legacy migration removal); their audited descriptions remain the
boundary. Their current tests must keep passing.

## Phase context_contract

Work in the `sase-core` checkout opened with `/sase_repo`; read its `AGENTS.md`. Add a
focused module beside `fleet_attention.rs` for the context contracts, per-kind
normalized projection, identity coverage and semantic comparison. Keep policy pure and
exports on the owning module, not new root reexports. Add binding round trips in the
domain that already registers `fleet_decide_attention_notices`.

Provide fixtures for TaskTriage, BeadSnooze, FlagTriage and BeadStaleCleanup, including
an older pending request envelope. Cover complete/mixed/omitted cleanup membership, same
basename in different projects, invalid identities and bounded output. Prove the
semantic revision is stable across +1 count/evidence and age changes, but changes for
meaningful edits and answer-contract changes. Assert that legacy raw revisions and
serialized legacy entries are byte/field-equivalent to pre-change fixtures.

This phase's APIs are consumed by later phases. If Symvision needs temporary epic
symbols, key them to this child epic or the consuming open phase; never close this phase
leaving symbols keyed to it.

## Phase context_transport

Implement the new endpoint in
`crates/sase_gateway/src/routes/fleet_attention_handlers.rs` or a focused sibling, and
register it in `routes/router.rs`, `contract.rs` and the gateway README. Use the same
authenticated `attention.read` scope, request limits, origin pinning and capability
conventions as inventory. Load only the requested gate envelopes through the existing
trusted bridge, match their current revision, and apply phase one's projection. A gate
that changes while being read yields a per-item mismatch, never context for the wrong
entry. Reuse loads within the batch.

Update `federation_worker/imp/remote_hosts.rs` and its result/cache handling to attach
the companion context for both inventory and followed attention. Keep it out of the raw
entry dictionaries passed to existing bindings. Trace its path through Python federation
decoding and add only thin adapters needed to retain it. Context errors degrade
independently of the legacy inventory's freshness.

Test the full upgrade matrix with strict legacy response fixtures, not just
deserialization by the new types. Include absent capability, unsupported endpoint,
timeout, malformed context, revision race, origin mismatch, warm old cache and
network-free cache polls. Verify legacy remote answering and stale-answer refusal are
unchanged. Update the fleet route snapshot with the repo's documented recipe. No global
fleet schema bump is intended; any unavoidable rejecting wire change must be version
gated, update every mirrored version and be marked breaking per the core instructions
rather than silently widening an old response.

## Phase inbox_policy

Implement the receiver policy in Rust and connect it through a thin adapter from
`src/sase/dispatch/attention_inbox.py`. Add context-aware store reconciliation as needed
in the notifications domain without duplicating its locked merge policy in Python.
Preserve the existing API's behavior for unrelated writers.

Factor the remote notification projection into a reusable adapter that the direct toast
path can consume. It must apply the same identity, panel, source metadata, notes, tags
and stable request key. Store semantic provenance separately from the raw entry/revision
needed for answers. Snapshot local project coverage off-thread and avoid a project scan
per entry.

Regression cases: covered echo never created; existing echo quietly suppressed;
unregistered/disabled project retained; failed coverage read retained; mixed and
incomplete cleanup retained; unique remote bead row classified as beads; `tab: beads`
resolves toast false, sound none and Telegram false independently; ordinary gate still
classified as attention; +1 refresh preserves all browsing and activity fields while
carrying the newest answer revision; meaningful edit resurfaces once; legacy migration
is quiet; user dismissal racing the write survives; cached or partial inventory cannot
settle unseen requests. Keep the existing inbox lifecycle, legacy, concurrent-write and
no-op-poll tests green.

## Phase toast_policy

Carry companion context to followed rows without inserting unknown fields in a raw
`FleetAttentionEntryWire`. Update the local notice ledger adapter
`src/sase/dispatch/attention_notices.py` and Rust decision API to use the same semantic
activity decision for known bead entries. Keep legacy ledger loading and retention
intact; preserve raw revision for answers.

An existing ledger record with unchanged raw revision adopts its semantic baseline
quietly. Use an existing durable row's prior entry for a corroboration-only comparison
when available. Do not treat merely gaining context as a new event or drop the legacy
ledger and replay every request. If the local ledger needs richer records, use a
versioned local format with tested loading/migration; keep the old binding contract
intact for old callers or explicitly mark a breaking replacement.

In `_announce_remote_attention_async`, project the exact same notification shape as the
inbox and batch-resolve `notifications.delivery.resolve_notification_deliveries`
off-thread before calling `self.notify`. Suppressed local echoes produce no direct
toast; unique remote gates honor `toast: false`. Record muted/ruled-out arrivals as
observed so a later refresh does not replay them. Direct toasts add no extra sound; the
durable arrival path continues to apply the configured sound rule. Key lookups by full
origin/request identity rather than request ID alone.

Maintain `spawn_pump_free_task`, teardown cancellation and coalescing; no JSON, disk,
registry or binding work reaches the Textual message pump. Test rule true/false,
semantic repeat/change, old ledger upgrade, duplicate request IDs on two hosts, local
echo suppression, non-bead questions and repeated refreshes. Check that the inventory
and followed-row paths do not multiply alerts for the same semantic event.

## Phase acceptance

Exercise owner projection → transport → inbox → delivery with synthetic projects and a
persisted old row/ledger. Test both upgrade orders, repeated +1s, project
enable/disable, a real reviewable edit, and submission with the latest raw revision. No
one-time burst is acceptable from adding context alone.

Open `sase-telegram` through `/sase_repo` and inspect its outbound eligibility path. Add
a focused regression there only if the existing suite cannot prove that an actual
RemoteAttention bead row is skipped by `tab: beads, telegram: false`, and that a quiet
semantic refresh does not advance its activity cursor. No live messages and no
duplicated Telegram policy implementation. Run that repo's check if modified.

After reading `docs_writing.md`, update the existing Reference pages
`docs/reference/integrations/remote-dispatch.md` and the delivery rules section of
`docs/reference/automation/notifications.md`. Explain unique project coverage, grouped
cleanup, quiet corroboration, preserved answer validation and mixed-version fallback.
Respect page budgets and the sibling `tab_times` phase's ownership of timestamp
ordering; no unrelated docs rearrangement or memory edits.

Record a note on sase-1w1.6 with the baseline and exact read-only re-measure command.
The audited Nov 29 research recorded **6 remote bead rows on Nov 28, 9 Telegram sends, 4
sends for bob-cli-rq**, and **37/39** remote rows in its recent sample were bead echoes.
Label these as historical research counts, not newly observed counts. Reproduce where
retained logs permit: notification records are in
`~/.sase/notifications/notifications.jsonl` and its archive; outbound evidence is
`~/.sase/telegram/outbound_debug.log`. Inspect the log format before writing the
command; join successful-send notification IDs to remote rows, deduplicate archive
copies by ID, and use America/New_York day boundaries (Nov 28 is `2026-11-28T05:00:00Z`
through `2026-11-29T05:00:00Z`). Count sends separately from rows. Parameterize the
command's date so the user can rerun it after install. If logs rotated, record that
limit instead of claiming a reproduced baseline.

## Verification and completion

Every phase reads `lint_and_test.md` and runs `sase tool run check` in each repo it
changed. Focused core tests use the linked repo's `just test` recipes, never bare cargo.
Register and round-trip every new binding. Before Python checks that use new bindings,
build the local wheel with `just rust-install` through `/sase_monitor`. Use staged
monitors for known-long checks; let handoff commands exit before ending the turn. The
host commits the changed core first and ratchets `sase-core-revision.txt`; verify the
pin covers every binding the Python side calls. Run targeted visual capture only when
rendered output/snapshot coverage changes, using the TUI screenshot memory and
inspecting all generated goldens.

Each worker checks `sase bead epic-symbols <its-phase-id>` before closing its own phase.
Resolve or re-key leftovers to a still-open owner. A failure reproduced identically on
the clean base is documented as `PROPOSED FOLLOW-UP:` with evidence and does not strand
a completed phase. Never close another phase or the parent epic from a coding phase.

The child epic's land agent verifies all five phases, the upgrade matrix, core pin,
rules coverage and the measurement note. It supplies completion evidence for
**sase-1w1.6**, checks `sase bead epic-symbols sase-1w1.6`, and closes that assigned
parent phase when acting as its authorized completion owner. It must not close
**sase-1w1**, whose own land agent owns the wider notification-storm work. No phase is
complete merely because this plan was approved.
