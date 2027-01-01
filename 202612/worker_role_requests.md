---
tier: epic
title: Per-project agent roles, and a way for light agents to ask to become a worker
goal: Every project can set the weight and capacity of each agent role, Bryan's own
  config wins over it, and a planner or researcher that needs a heavy command can
  ask for the worker role and get it in the same turn, or in a next turn that starts
  by itself.
research:
- ref: research:202612/worker_role_requests/worker_role_requests__final.md
  why: Sets the role list, the whole-machine limit for requests, the four replies,
    the Agents tab design, and the seven problems the build must fix
phases:
- id: roles
  title: Role settings per project, with one worker role
  depends_on: []
  size: medium
  description: 'roles: add the `roles` config with user-over-project precedence, give
    every turn a role, and replace the coder, epic_phase and epic_land weights with
    `worker`, which also carries a capacity.'
- id: declare
  title: The %role directive, `sase role list`, and correct defaults on every surface
  depends_on:
  - roles
  size: medium
  description: 'declare: let a prompt or macro name its role, list each role''s values
    and sources, and make the approval panel, `sase bead work` and scheduled jobs
    use the plan''s own project.'
- id: request
  title: Ask for a role in the middle of a turn
  depends_on:
  - roles
  size: medium
  description: 'request: add `sase role request`, which grows the running turn''s
    claim when it fits and otherwise stages a next turn that waits in the queue, and
    tell light agents to use it.'
- id: agents_tab
  title: Show requests and grants on the Agents tab
  depends_on:
  - declare
  - request
  size: medium
  description: 'agents_tab: add the `↑worker` row mark and the `Role:` detail field,
    and show the real role in `sase agent load` and the capacity inspector.'
- id: switch
  title: Move Bryan's config and three machines over
  depends_on:
  - agents_tab
  size: medium
  description: 'switch: replace `queue.role_weights` in the dotfiles with the worker
    capacity, then update athena, apollo and hypnos through one gate and check each
    one.'
decisions:
  request_limit:
    ask: Which limit should a role request have to fit under?
    choices:
      machine: The whole machine; every replayed request fit at once
      worker: The worker's own limit, such as 0.75x; only 53% fit at once
    default: machine
    why: 0.75x keeps room free for light agents, and the agent asking is one of them
    answer: machine
  worker_limit:
    ask: Which worker limit should your user config set?
    choices:
      three_quarters: 0.75x as you asked; workers waited 53 minutes on average in
        a replay
      seven_eighths: 0.875x; 14 minutes on average, and apollo fits 4 workers instead
        of 3
      none: No limit, as today; 4 minutes on average
    default: three_quarters
    why: You asked for it, and changing it later is a one-line edit
    answer: three_quarters
  other_projects:
    ask: Which projects should keep worker weight 4?
    choices:
      only_three: sase, bob-cli and dev; workers in every other project drop to 1
      tailnet_too: Those three and fleet (tailnet), which had 18 worker sessions in
        two weeks
    default: only_three
    why: These are the three you named, and they ran 98% of worker sessions
    answer: only_three
  macros_note:
    ask: Add %role to the directive table in the macros memory note?
    memory:
    - macros.md
    default: false
    answer: true
proposed_by: bbugyi200.athena.sase-29t.plan
proposed_with: claude/opus
parent_bead: sase-29t
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 23:09:34
status: done
bead_id: sase-29t.1
---

- **PROMPT:** [prompts/202612/worker_role_requests.md](https://github.com/sase-org/sase--agents/blob/main/prompts/202612/worker_role_requests.md)
- **BEAD:** [sase-29t.1](https://github.com/sase-org/sase--beads/blob/main/pages/sase-29t/sase-29t.1.md)

# Plan: Per-project agent roles, and a way to ask to become a worker

Sponsoring bead: `sase-29t`. This builds the solution recommended in
`research:202612/worker_role_requests/worker_role_requests__final.md`.

## What changes for you

```yaml
# sase/sase.yml in sase, bob-cli and dev
roles:
  worker: { weight: 4 }

# ~/.config/sase/sase.yml
roles:
  worker: { capacity: 0.75x }
```

A light agent that is about to run something heavy asks first:

```bash
sase role request worker 'Run cargo test to confirm the claim race, then finish the plan'
```

| Reply              | When                                               | What the agent is told                                                                          |
| ------------------ | -------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Granted**        | 4 units fit now                                    | You hold 4 units until this turn ends. Keep going.                                              |
| **Staged**         | They don't fit yet                                 | No room yet. Don't run the command. Finish your turn, and the next one starts by itself.        |
| **Already enough** | It holds that weight already                       | You already hold enough. Keep going.                                                            |
| **Refused**        | It can never fit, or the role or turn is not valid | The reason, such as "worker needs 4, machine limit is 2". Carry on, and keep the command small. |

**Weight** is the number of units an agent holds. **Capacity** is the limit it must fit
under to start. Your 1 → 4 upgrade is a change of weight.

### Changes to your requirements

These come from the report.

1. A request is checked against the whole machine, not the worker's `0.75x` (decision
   `request_limit`).
2. A grant ends with the turn, or with a monitor that the turn starts.
3. `worker` replaces `coder`, `epic_phase` and `epic_land` in the queue settings.
4. Every light agent is told to ask, not only planners and researchers.
5. Your config wins over a project's only for `roles`. Everywhere else, the project
   still wins.

### Where the code changed the report's plan

1. **The runner would erase a grant.** It keeps its own copy of `agent_meta.json` and
   writes it back later. The grant's fields must win from disk, as the auto-approve
   fields already do (`overlay_live_auto_keys`).
2. **Dropping back to 1 takes work.** Earlier turns of a process stay live records, and
   a claim costs as much as its heaviest one. The turn's own weight must be lowered when
   it ends.
3. **A session can start only one role today.** The rule has to become "a turn that
   names a different role takes that role's weight", now that planners have a role too.
4. **`#research` can't name its role yet.** The published plugin supports
   `sase>=0.18.0`, which would leave `%role:researcher` in the prompt as text.
   Researchers count as `default` until a release has `%role`. Both weigh 1, and both
   are told to ask.

## Rules every phase follows

- Shared rules go in `sase-core` (`decisions:rust-core-required`). Open it with
  `/sase_repo` and read its `AGENTS.md`. Declare both repos in the same turn; the host
  moves `sase-core-revision.txt`.
- `sase-29i` (fractions such as `3/4`) and `sase-29o` (`0.6x` in plan gates) are
  approved and change the same capacity code. Build on whatever has landed, and always
  parse a capacity with `validate_queue_capacity_or_multiplier`, so that role settings
  accept every form `%queue` does.
- No feature flag is needed. Each phase lands something complete.
- Docs go in the Reference tier, per `docs_writing.md`. Generated pages come from
  `just fix`.
- Finish with `sase tool run check` in each changed repo (`decisions:guarded-recipes`,
  `decisions:check-full-is-explicit`).

## Phase `roles`

### Settings

| Built-in role           | Who has it                                  | Ships with              |
| ----------------------- | ------------------------------------------- | ----------------------- |
| `worker`                | Coders, phases that build directly, landers | nothing set             |
| `planner`, `researcher` | Prompts that say so (phase `declare`)       | nothing set             |
| `default`               | Everything else                             | weight 1, whole machine |

- Add a top-level `roles` map to `default_config.yml` and `sase.schema.json`. Each entry
  takes `weight`, `capacity` and `description`. A name matches `[a-z][a-z0-9_]*`, so it
  can also name a session turn. Any new name defines a custom role.
- **Each value is looked up on its own:** approval panel or prompt, your config, the
  project's, the built-in role, then the `default` role. `null` means "not set here, use
  `default`".
- **Precedence.** For `roles` only, merge the project layer below the user and machine
  layers. Do it in `config/merge.rs` and in Python's `merge_config_sources`, so that
  `sase config show` and its sources are right too.
- **Look roles up by project, not by current directory.** Add one resolver that takes a
  project and reads that project's primary checkout. `sase tui` and the service host
  turn project config off (`set_include_local_config(False)`), so `load_merged_config()`
  cannot answer for them. Use this resolver everywhere.
- An invalid value logs a warning and counts as not set.

### Turns

- Record `agent_role` on every LLM turn. The host sets `worker` for coders, direct
  phases and landers, in the places that set `queue_weight_role` today
  (`src/sase/axe/queue_weight_stamp.py` and its callers). A `large` or `xlarge` phase
  plans first, so it is not a worker.
- Generalize `resolve_turn_queue_weight` (`runner_capacity/role_weight.rs`) from three
  fixed roles to a role name with its settings, and return the capacity too:
  - A turn with the same role as the turn before it, or with no role of its own, keeps
    that turn's role, weight and claim. A weight set in the approval panel lasts this
    way.
  - A turn with a different role takes that role's weight.
- **Capacity applies wherever a turn asks for units,** including the coder that follows
  a planner in the same process (`run_agent_successor_admission.py`). That coder reads
  only its own prompt today, so `0.75x` would miss most coders.
- **A limit that comes from a role never exceeds the machine's.** Core lifts a typed
  budget up to the agent's weight, so on a machine turned down to 2, a role's `0.75x`
  would let a weight-4 worker start. Mark a role's budget on the capacity record and cap
  it at the machine limit. Typed budgets keep today's behavior.
- A waiting agent looks up a role's capacity again on every poll, so editing `0.75x`
  also moves agents already in line. Its weight stays as requested.
- Restarts, retries, relaunches and hijacks keep the role, as they keep the weight role
  today.

### Replacing the old setting

- Delete `queue.role_weights`, its three role names and `queue_weight_role_candidate`.
  No release has them. Read the three old values in a live `agent_meta.json` as
  `worker`, so agents that are running during the upgrade keep their weight.
- Add `roles.worker.weight: 4` to `sase/sase.yml` here and in `bob-cli` and `dev` (open
  both with `/sase_repo`). This must land now. If a machine installs this version early,
  it ignores the old user setting, and without these lines every worker would weigh 1.
  First confirm that the installed sase ignores the new key at runtime.

> [!decision] other_projects = tailnet_too Add the same line to `fleet`.

### Tests

- Every step of the lookup order, per field, with your config over the project's.
- A project other than the current directory, with project config turned off.
- `worker` at `0.75x` and machine limits 32, 20, 4 and 2. At 2 it never starts; at 4 it
  runs alone.
- An in-process coder obeys the role capacity, and a typed `%q:20` still wins.
- Port the cases in `tests/test_queue_role_weight*.py` to the new names.

## Phase `declare`

- **`%role:<name>`**, following how `%tab` is built: core metadata and typed units, then
  the Python collector. It takes one name in colon or parenthesis form and has no alias.
  - The same name twice is fine, since macros nest. Two different names stop the launch.
  - A name that the project's roles don't define stops the launch and lists the valid
    ones.
  - A role set by the host wins over the prompt's, so a coder is always a worker.
  - It is refused on a `%proc`. Completion offers the built-in names.
- **Macros.** Put `%role:planner` in the built-in `#plan`. Large epic phases launch with
  it and become planners.
- **Jobs.** Replace `with_coder_weight` in `src/sase/chops/sdk.py` with a helper that
  adds `%role:worker`, and use it in `refresh_docs`. The launch then looks up the number
  for the target project. Make the same change to `toobig_split` in
  `gh:bbugyi200/bugyi-chops`, which finds the helper with `getattr`. It must keep
  working with the older sase.
- **`sase role list`**, the default for bare `sase role`, with `-p/--project` and
  `-j/--json`. It shows each role's description, weight, capacity (with units on this
  machine) and the file each value came from. Follow `cli_rules.md`.
- **Same numbers everywhere.** The approval panel (`approval_weight.py`) and
  `sase bead work` use the plan's project. Labels say `4 (worker)`. The panel's capacity
  row shows the role's limit when nothing is typed.
- `sase doctor` warns about a leftover `queue.role_weights` and shows the replacement.

> [!decision] macros_note Add a `%role` row to the directive table in
> `sase/memory/macros.md`, then run `sase memory init`.

**Tests:** directive parity across core, Python and the editor; both duplicate cases; an
unknown role; a job launched for a project whose worker weighs 4; the panel for a
project that isn't the current one.

## Phase `request`

### Growing a claim

- Add a core decision, "may this running turn hold _W_ units?". Today core rejects any
  different weight on a live claim with `active-claim-weight-conflict`. Allow it only
  when:
  - the total fits the machine limit, counting this claim once at its new size;
  - no queued agent could start right now, since those go first; and
  - no active hold matches the agent. The hold stops only the extra units
    (`decisions:hold-pull-fail-open`).
- Decide and save under `runner_slot_admission_lock`, the lock every start uses.
- If only a queued agent is in the way, retry for up to 5 seconds. That agent starts at
  its next poll.
- **Confirm the save before replying.** `update_meta_fields` ignores write errors. Read
  the record back, and reply **Granted** only if it holds the new weight.

> [!decision] request_limit = worker Use the role's capacity as the limit here and for
> the staged next turn.

### One record for the whole story

Store `role_grant` in `agent_meta.json`: the role, its weight, the weight and role to go
back to, the reason, whether it was granted at once or queued, and when it was asked,
granted and ended. Its fields and the weight win from disk when the runner writes its
copy.

- **The turn ends:** put the old weight back and stamp the end time, after finalizers
  settle and before any next turn is created. Later turns start from the old weight and
  role.
- **The turn starts a monitor:** the monitor keeps the granted weight, and the turn
  after it starts from the old one. A `-w 0` monitor still holds 0.
- **The turn is retried:** a turn that started as a worker starts as one again. A turn
  that grew starts at its old weight and can ask again.

### When there is no room

- The command stages the next turn itself through the `sase pipe` handoff, so the agent
  has no second step to forget. The role, reason and ask time travel in the handoff
  payload.
- The next turn is named after the role, such as `<session>--worker`. It keeps the
  conversation, workspace and model. Its prompt says that it now holds 4 units until it
  ends, followed by the reason.
- It asks for units as an ordinary queued agent at the machine limit. The first turn
  holds nothing while the next one waits. Otherwise four researchers holding 1 each on
  hypnos would wait for each other forever.
- The turn still ends through `/sase_final`
  (`decisions:handoffs-end-through-host-completion`). The existing one-handoff rule and
  `max_agent_pipe_chain` apply. Carry the record through handoff recovery too.

### The command and the instruction

- `sase role request ROLE REASON`, with `-j/--json`. Only **Refused** exits non-zero.
  Outside an agent, it refuses.
- Add one host line to the prompt of each LLM turn, right before it runs. Leave it out
  of the saved request and of the prompt passed to the next turn. A prompt line reaches
  every provider; the instruction bundle skips some.

  > Host notice: you hold 1 capacity unit. Right before a build, a test suite, or
  > another long CPU-heavy command, run
  > `sase role request worker '<what you will run and why>'` and follow its reply. Don't
  > ask for reading or searching.

- Show it only when the turn holds less than the project's worker weight, so projects
  without a worker weight never see it. This is the instruction you asked for; no memory
  note changes.

### Tests that block release

1. Two agents ask at once and only one fits: one Granted, one Staged, and the limit is
   never exceeded.
2. Four researchers on a 4-unit machine all ask, and all four finish.
3. The machine limit is below the worker's weight: Refused, and nothing is staged.
4. The agent is stopped while its next turn is queued: nothing starts, and no units stay
   held.

Also cover: a queued agent going first, a hold, a failed save, a runner write after a
grant, each way a grant ends, a retry of each kind, and a request when a handoff is
already staged.

## Phase `agents_tab`

Read `ace.md`, `tui.md` and `tui_perf.md` first. The rows need no new file reads: carry
`agent_role` and `role_grant` through the scan records.

| Moment               | Row                                   | `Role:` line                                               |
| -------------------- | ------------------------------------- | ---------------------------------------------------------- |
| Granted              | `▰4 (RUNNING) ↑worker name`           | `worker · asked and granted 14:02 · until this turn ends`  |
| No room, turn ending | `▰1 (FINALIZING) ↑worker name`        | `worker · asked 14:02 · next turn waits for 4 units`       |
| In line              | `w4 (QUEUED #1/7) ↑worker name`       | `worker · asked 14:02 · starts by itself when 4 units fit` |
| Turn over            | no mark                               | `worker · granted 14:02 · ended 14:31`                     |
| Ordinary coder       | `▰4 (RUNNING) name`, exactly as today | none                                                       |

- `↑worker` sits between the status and the name, in the green of the report's mock.
  Make it bold only while granted. The numbers already separate the states, so nothing
  depends on color.
- `Role:` goes right above `Queue:`, with the reason in quotes on its own line, and
  wraps the same way. `Queue:` keeps the numbers.
- A session's main row shows the mark of its current turn. A collapsed clan shows none.
- Rows from another machine show the mark when that machine sends the fields, and
  nothing when it is older.
- `sase agent load` and the capacity inspector print `worker` for every ordinary agent
  today, planners included. Show the turn's real role. Monitors and gates keep their
  labels. `sase agent list -j` gains both fields.
- Add no new status, pop-up or notification. Add `↑worker` to the help panel and the row
  glyph docs.

**Tests:** one PNG snapshot per row of the table, plus a narrow terminal and a long
reason. Snapshots of ordinary agents must not change.

## Phase `switch`

1. In `chezmoi`, replace `queue.role_weights` in `sase.yml` with
   `roles.worker.capacity: 0.75x`. Fix the comments that mention the old key there and
   in the three machine files. Machine limits stay the same.
2. Check for typed limits that would beat the new one. The routines in `sase_athena.yml`
   with `wait_runners: 20` stay, because they are meant to yield. List the rest for
   Bryan.

> [!decision] worker_limit = seven_eighths Write `0.875x` instead.

> [!decision] worker_limit = none Only remove `queue.role_weights`.

3. Stage one `/sase_gate`. It asks Bryan to install the new sase and core on all three
   machines first, and `bugyi-chops` on athena
   (`decisions:global-install-is-human-only`). It shows each machine's version, limit
   and load. Approving runs a script that is safe to run again. For each machine over
   the tailnet (`tailnet.md`), it:
   - skips and reports a machine that is unreachable or lacks the built-in `roles`;
   - runs `chezmoi update -a --force`, unless that would overwrite unrelated local
     changes;
   - checks `sase role list -j -p <project>` for the three projects: weight 4 from the
     project, capacity from the user file.

   Running agents keep their weight and limits don't change, so nothing has to drain
   first.

4. The follow-up turn checks `sase agent load` on each machine for a new coder holding 4
   units, and says so where none has started. It also makes one real request on athena.
5. Tell Bryan which queued agents still carry a typed limit, and give a read-only
   `bob query` that lists open tasks with a fixed `%q:N`. Never edit the vault.

## Landing

1. Check the first two code blocks and the reply table of this plan against the real
   commands.
2. File one follow-up with `/sase_new_task`: put `%role:researcher` in the research
   plugin's macros and raise its sase floor, once a release has `%role`.
3. Before closing this epic, record the return:

   ```bash
   sase bead return sase-29t -o done \
     -s "<what changed, in one line>" \
     -v "Run sase role list -p sase, then watch a planner that asks for worker on the Agents tab" \
     -e <plan ref or commit URL> \
     -e research:202612/worker_role_requests/worker_role_requests__final.md
   ```

   Then close `sase-29t`.

## Left out on purpose

- **Roles that choose a model, a prompt or autonomy, or that start agents.** Two
  features like that were removed. New per-role settings can become new keys later.
- **Refusing `sase tool run check` for agents that aren't workers,** and **a command to
  give units back early.** The report defers both, since requests will be rare.
- **Roles that inherit from other roles.** No current role needs it.
- **`autonomy.roles`.** It keeps its own names and its project-wins order.
