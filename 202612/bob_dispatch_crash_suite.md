---
tier: tale
title: Test Bob dispatch recovery, privacy and tag-to-link timing
goal:
  Prove one bead and one worker per approved request across all twelve cases, zero
  cross-task claims or private sentinel leaks, and links within 120 simulated seconds
  using a debug Bob build.
size: medium
proposed_by: bbugyi200.athena.sase-1yx.4.1.12
proposed_with: codex/gpt-6.3-astra
bead: sase-1yx.4.1.12
status: done
---

- **PARENT:**
  [202612/bob_loop_epic2_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)
- **BEAD:**
  [sase-1yx.4.1.12](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yx/sase-1yx.4.1.12.md)
- **AGENTS:**
  - [bbugyi200.athena.sase-1yx.4.1.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.1.12.md)
- **COMMITS:**
  - [17aa3b6](https://github.com/bobs-org/sase-bob/commit/17aa3b65b73bfed5b208f927cabc0f59806bd963)
    — test(dispatch): prove crash recovery against a real debug bob

# Prove Bob dispatch recovers safely with a real debug build

Complete only `sase-1yx.4.1.12`, the `crash-suite` phase of
`plan:202612/bob_loop_epic2_dispatch.md`. One coder can extend the existing test doubles
and exercise the five landed stages through one fixture. The phase has no prior attempt
notes. At planning time `sase-bob` main at `cbbaa35` includes harvest, and `bob-cli`
master at `edd11bf3` includes the bind fault point in `src/native/agents/bind_cli.rs`.
The plugin has isolated stage tests and recorded Bob JSON, but lacks a real-binary
dispatch suite and an `e2e` recipe.

## Scope and isolation

Re-read the assigned bead and parent design with audited reads. Use the `/sase_repo`
skill to open `sase-bob` and `bob-cli` with reasons. Read applicable `AGENTS.md` files
and recheck the tips for intervening work. Work in the printed checkouts. Build current
bob-cli master locally with `cargo build --locked --bin bob` in the debug profile.
Resolve the absolute executable using Cargo's actual target directory. Record the source
revision. No release install or version guess.

Keep SASE, sase-core, plugins outside sase-bob, live vaults, real stores, all machine
configuration, defaults and memory untouched. Never run `sase bob bind`, sync plugins,
set live pins or allowlists, launch workers, route to +dev, or deliver notifications.
All examples and evidence must be synthetic. Bob remains the sole production vault
writer. Tests may seed files and simulate user edits or sync in their temporary vault.

## Build the test harness in sase-bob

1. Register `e2e` in `pyproject.toml` for strict pytest collection. Add a small
   `tests/e2e/` suite marked `e2e` and a `just e2e` recipe using `_setup` and the local
   pytest with `-m e2e`. Default pytest skips these tests when `BOB_E2E_BIN` is unset.
   An explicit run with a missing or unusable binary must give setup guidance from the
   recipe. Never fall back to PATH. Check the verbs via the configured binary's
   `agents --help` and require the real debug fault to fire. Keep ordinary checks usable
   without Bob and preserve the 90% coverage gate.
2. Follow `tools/record_bob_fixtures.py` and `tests/conftest.py`. Use a fresh project
   Markdown fixture per case, a minimal environment with temporary `HOME`, `SASE_HOME`,
   sandbox, XDG, `BOB_DIR`, `BOB_CONFIG_FILE`, sync lock and state paths, and a matching
   synthetic `HOSTNAME` and `agents.writer`. Use a synthetic directory with a distinct
   project key and display name, explicit visibility and fixture-only dispatch config.
   Preserve the fail-closed test guards. Use one timezone-aware clock, UTC `BOB_NOW` at
   Bob's minute precision and `TZ=UTC`. Recreate `BobClient` on time, host or fault
   changes since it copies its environment.
3. Drive production `tick.run_tick` with its default stage sequence and
   `launch_gate.answer_gate("launch", ...)` with the recorded gate ID. Exercise real Bob
   subprocesses and the on-disk ledger, including its lock. Inject the directory and
   recording SASE adapters on every call. Extend the fakes in
   `tests/fakes/{fake_beads,fake_gates,fake_agents}.py` where needed to capture every
   call and payload before deduplication. Keep launch submissions separate from
   simulated worker starts. Mark the fake gate answered, simulate the in-progress bead
   and named worker only on an accepted submit, and supply temporary run metadata and
   completion evidence for harvest. Never execute a gate's command script or contact
   SASE services.
4. Take the first-enable baseline before introducing a tag. For each interruption, prove
   the specific intermediate state on disk and that the fault fired. Use a one-shot test
   wrapper around the actual effect or ledger call to interrupt Python before the next
   write. Let the exception escape the tick. Remove the fault, reopen the same ledger
   with fresh clients and retain the simulated external stores. Never seed a desired
   ledger transition. Run extra ticks after recovery and fail on unexpected stage
   failures, holds, trips or deferrals.

## Assertions and recovery cases

For each admitted generation, join the original task position and anchored block to the
ledger request, generation, budget debit, `bob:req:<digest12>`, bead, gate, agent note
and recorded worker. Verify a single bead, one matching claim link and Work Log pickup,
one note with matching task backlink, request, run and bead, zero submits before
approval, and one submit and worker named for that bead after approval. Check
neighboring tasks, including an untagged control, for stray changes at intermediate
steps and after replay. Verify the files and Bob's readback as well as counts. A denied
request must stay unlaunched while denied.

| Case                   | Fault and required observation                                                                                                                                                                                                                                                                                                           |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Draft                  | Stop after the fake store persists the bead and before the ledger records it. Reopen and verify adoption of that exact bead by external reference.                                                                                                                                                                                       |
| Between Bob writes     | Set `BOB_AGENTS_TEST_FAIL_AFTER_NOTE_WRITE=1` only for the claim tick. Confirm `fault_injected`, an orphan note, the unclaimed anchored task and a drafted ledger row. Retry with the variable removed. The same note must be used without a suffixed copy.                                                                              |
| Claim                  | Stop after the real bind writes the link and pickup but before the claimed transition. Replay must preserve the task bytes and identity and reach the gate once.                                                                                                                                                                         |
| Launch acknowledgement | Interrupt after submission before recording the acknowledgement and just after recording it. With a matching live worker and in-progress bead, harvest must recover the first and preserve the second. Separately simulate a lost handoff with no worker evidence. Require Held · launch unproven, one notification and no resubmission. |
| Double submit          | Answer the same gate twice through the public handler. The second answer has no effect. Repeated ticks cannot start another worker.                                                                                                                                                                                                      |
| Digest race            | Edit an already block-identified target after observation and before the real anchor. Verify exit 3 without a stale write, then let the edited intent settle afresh. Also race a claim with a managed warning row change that preserves intent and verify reuse of the draft.                                                            |
| Restored tag           | Restore the pre-claim tagged block with its anchor but without the link. The live request reclaims it without another generation or debit. Also restore the original id-less block over a vanished anchor and verify Held · changed without a new reservation.                                                                           |
| Identical twins        | Begin with two identical id-less tagged lines. Track original positions through the first anchor's revision change. Prove distinct IDs and a one-to-one mapping from each occurrence to its own note, pickup, gate and worker. Approve in reverse order and check isolation.                                                             |
| Two writers            | Try a different host against the fixture pin and verify `not_writer` with no vault mutation. Hold the actual writer lock and run a second tick in a separate process as in `tests/test_tick.py`. Require `busy` with no side effects. Let the authorized writer finish once.                                                             |
| Budget restart         | Set a fixture cap of one. Reserve before midnight in America/New_York, confirm a second request is refused, reopen across local midnight and let the second through. Assert one debit per day, no duplicate or resurrected first request, and clearance of the refusal.                                                                  |
| Public destination     | Keep the project in `dispatch_ok` but outside `public_ok`. Repeated ticks yield one refusal row and no reservation, draft, claim, gate or worker. Correct exposure only in the fixture and verify the row clears and one dispatch succeeds.                                                                                              |
| Mid-flight close       | After observing a live worker, simulate human closure of its task. Harvest through completion. The worker finishes, the closed task stays closed and byte-stable, and no second launch or cancellation occurs.                                                                                                                           |

## Privacy, timing and Markdown

- Use distinct synthetic sentinels in a note bullet, nested child task, image path, mail
  link, sibling task and actual linked or ancestor note filenames. Include embedded
  links in otherwise permitted text. Keep the dispatchable residence's structural
  locator distinct from private linked names, since the ledger must persist that
  locator. Exercise mail links within a requirement or note so the eligible case reaches
  a worker. A direct Gmail wire would trigger an earlier refusal. Verify the input
  contains every sentinel and inspect the real requests payload before dispatch.
- On successful and failing paths check every attempted bead payload, stored title,
  description and fields, every complete gate spec including commands, the rendered
  worker read, generated agent-note bodies, every ledger table including meta, journal
  files if produced, logs, captured stdout and stderr, tick summaries, gate results and
  notifications. Scan before retries can mask a leak. Use an actual failure notification
  and check its deduplication. Require zero sentinel hits without redacting outputs
  before comparison.
- Render the actual draft captured by the fake using the isolated store and
  `sase bead read` contract pattern in `tests/test_sase_api.py` with a synthetic reason
  and no live store access. Strip inherited SDD store overrides for this sandbox. Check
  positive controls for the cleaned title, quoted open requirements (at most 12, 240
  characters each), vault rules and `bob-return` contract. Verify gate presentation uses
  the display name. Keep private locators out of worker and reviewer output.
- In a separate uninterrupted case, tick every 60 simulated seconds with the normal
  settle interval. Record the first synced observation after baseline, require no
  premature claim, and inspect Markdown at every tick until the first actual link.
  Require a link within 120 seconds, before gate approval. With no plugins, verify a
  readable `[/]` task, title, consumed tag, persistent block ID, exactly one
  `[[agents/<YYYY>/<bead>|🤖 <bead>]]` resolving to the correct Markdown file, and a
  single stamped pickup. Use no wall-clock sleeps.

## Verification and completion

Fix defects exposed by these cases in sase-bob with focused regressions. Limit bob-cli
edits to minimal necessary fixes or test hooks, preserving additive contracts, release
metadata and debug-only faults. Rebuild the binary after any Bob fix. Record larger
issues or memory corrections only via
`sase bead note sase-1yx.4.1.12 'PROPOSED FOLLOW-UP: <summary> — <evidence>'`. Create no
beads.

Run `BOB_E2E_BIN="$absolute_debug_bob" just e2e` in sase-bob and verify all cases
actually execute and pass. With the variable unset run `sase tool run check` in sase-bob
and every other modified repo. Run `just docs-check` too if Bob docs change. Use
`/sase_monitor` for long commands. An identical failure verified on the clean base goes
in a proposed follow-up with any existing task ID and does not block closure. Record
revisions, results, suite counts and measured simulated latency without vault text. Run
`sase bead epic-symbols sase-1yx.4.1.12` again before closing and resolve or re-key any
entries to a still-open owning bead. Close only `sase-1yx.4.1.12` with
`sase bead close sase-1yx.4.1.12 --note "<verification>"` after completion. Never
reopen, hand-set status or close an ancestor.

## Governing decisions

- Keep this proof in the plugin and defer new shared admission behavior and UX under
  `decisions:rust-core-required`, `decisions:plugin-commands` and
  `decisions:corpus-before-mechanism`.
- Respect `decisions:gates-never-block` and `decisions:project-labels-never-keys` in the
  simulated launch flow.
- Apply Bob's `decisions:task-block-anatomy`, `decisions:task-lanes-are-sticky`,
  `decisions:task-log-entries-are-stamped-at-write` and
  `decisions:bob-cli-releases-ride-a-daily-train` to fixtures and any fixes.
- Follow `decisions:global-install-is-human-only`, `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`. No deployment or full-check recipe.
- One medium implementation follows the existing project size guidance and
  `decisions:size-alias-effort-ladder`. The root finishes through `/sase_final` under
  `decisions:helpers-return-roots-declare`, `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`.
