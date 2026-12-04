---
tier: tale
title: Reconcile the SASE blog spine with the SASE Blog Zettel album
goal:
  ~/bob/sase_blog_contents.md mirrors the album's 16 sections in schema order, links
  every live album record under its section's heading, drops the deleted Demos heading,
  and carries freshly measured sase + sase-core stats, with no other authored words
  changed.
size: small
decisions:
  link_style:
    ask:
      How should each reconciled spine heading point at the album records that belong
      under it?
    choices:
      lines:
        Visible clickable record links in reading order; bob prose stops counting those
        sections as TODO
      comments:
        Same links inside %% comments; sections stay TODO stubs, but links are hidden in
        reading view
      track:
        One self-updating link per heading to its section track page; spine no longer
        lists records
    default: lines
    why:
      Matches the round-2 report Bryan highlighted; the spine is where in-section order
      gets decided
    answer: lines
  heading_style:
    ask: Which heading text should the reconciled spine use for the album sections?
    choices:
      album:
        Album section labels minus emoji (e.g. Gates, Tools + Compute); one vocabulary
        with the album
      questions:
        Keep the November question headings re-pointed at album sections; reads like a
        post but drifts
    default: album
    why:
      Album labels were renamed Dec 3 and are live; one vocabulary keeps future
      reconciles mechanical
    answer: album
proposed_by: bbugyi200.athena.1k1
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-04 09:52:41
status: wip
---

# Reconcile the SASE blog spine with the SASE Blog Zettel album

## Goal

Bring `~/bob/sase_blog_contents.md` (the blog post's "spine", a `[[prose]]` note) back
in line with the `~/bob/sase_blog_zettel.md` album, which has become the source of truth
for the post's structure. This closes Bryan's open task
`sase_blog#^reconcile-sase-blog-contents`. That task came from the round-2 research
report's hygiene item 2, "Reconcile the spine". Read it with
`sase artifact read research:202612/sase_blog_zettel_album_round2/sase_blog_zettel_album_round2.md "<reason>"`,
section "Hygiene to fix alongside capture". That item reads:

> `sase_blog_contents.md` still has the October headings (no Tools/Plugins/How-I-use; a
> Demos heading the album deleted), stale stats (…), and the 5-vs-7 CLI mismatch. After
> each capture add `→ [[sase_blog_zettel/<stem>|Title]]` under the matching heading.

Planning-time state (2026-12-04): the spine has 14 sections built around the November 16
outline ("1. What is SASE?" with 8 question subsections, "2. The Demos", "3. Why SASE is
still NOT ready?" / "3.1 My Definition of 'AI Slop'", "4. Future Work", "5.
Conclusion"). It has no record links. The album has 61 records, all `🌱 Seed`, across 16
`section` values:
`intro, what, macros, the_agent_cli, memory, turn, gate, plan, project, tools, automation, plugins, how_i_use_sase, not_ready, future, close`.

## Scope

Edit **only** `~/bob/sase_blog_contents.md`. Do not touch these:

- `~/bob/sase_blog.md`. Bryan closes `^reconcile-sase-blog-contents` himself after
  review.
- The album note, any record under `~/bob/sase_blog_zettel/`, or its generated `tracks/`
  pages. Re-sectioning `swes_build_the_software_factory` from intro to the conclusion is
  hygiene item 3. It is a separate album edit, so mention it in the final report and do
  not make it.
- `~/bob/sase_blog_drafts.md`. Re-wiring the drafts plan is the separate
  `^plan-sase-blog-drafts` task.
- Any record capture. Bryan has open capture tasks for The Wait Directive, alternations,
  Agent Hijack, Mentors, and a bob-cli showcase. Records captured before you start are
  picked up automatically by step 2. Do not invent placeholders for uncaptured ones.
- The pseudo-footnotes `[1]`, `[2]`, `[a]`. `bob prose list` already warns about all
  four (`pseudo-footnote`). Leave that pre-existing finding alone; only `[b]`'s text
  changes.
- Voice and wording. Apart from the stat numbers and the `[b]` text, no authored word in
  the preamble or in any surviving TODO line changes.

## Target spine

Map album sections to spine headings in the album's schema order. The order comes from
the `record.fields.section.values` order in `~/bob/sase_blog_zettel.md` frontmatter. Do
not hard-code it.

| Album key        | Spine location (heading_style = album)                                                  |
| ---------------- | --------------------------------------------------------------------------------------- |
| `intro`          | Preamble (no heading): links go after the `[b]:` line, before `## 1.`                   |
| `what`           | `## 1. What is SASE?`                                                                   |
| `macros`         | `### 1.1 Prompt language (macros)`                                                      |
| `the_agent_cli`  | `### 1.2 Agent CLIs`                                                                    |
| `memory`         | `### 1.3 Memory`                                                                        |
| `turn`           | `### 1.4 Turn < Session < Clan < Tribe` (plain `<` in the heading, no backslash)        |
| `gate`           | `### 1.5 Gates`                                                                         |
| `plan`           | `### 1.6 Artifacts`                                                                     |
| `project`        | `### 1.7 VCS`                                                                           |
| `tools`          | `### 1.8 Tools + Compute`                                                               |
| `automation`     | `### 1.9 Services`                                                                      |
| `plugins`        | `### 1.10 Plugins`                                                                      |
| `how_i_use_sase` | `## 2. How I use SASE`                                                                  |
| `not_ready`      | `## 3. Why SASE is still NOT ready?` plus the kept `### 3.1 My Definition of "AI Slop"` |
| `future`         | `## 4. Future Work`                                                                     |
| `close`          | `## 5. Conclusion`                                                                      |

Heading text for `album` style is the album label with its leading emoji and space
stripped. `what`, `not_ready`, `future`, and `close` already match the current headings.

> [!decision] heading_style = questions Use these instead for the ten keys that change:
> `1.1 What is a "prompt language" (macros)?` (unchanged),
> `1.2 What is an "agent CLI"?`, `1.3 What is a "memory"?` (unchanged),
> `1.4 What are turns, sessions, clans, and tribes?` (merges the old 1.2 and 1.4),
> `1.5 What is a "gate"?` (unchanged), `1.6 What is an "artifact"?`,
> `1.7 How does SASE use version control?`, `1.8 What are "tools" and "compute"?`,
> `1.9 What is an "automation" (service)?` (unchanged), `1.10 What is a "plugin"?`.
> `## 2. How I use SASE` stays a statement either way.

Structural rules (all styles):

1. **Delete `## 2. The Demos`** and its TODO. The album deliberately deleted the `demos`
   key. Demo clips attach to the records they prove and never come back as a section.
2. **Merge** the old `1.2 What is an "agent turn"?` and
   `1.4 What are agent sessions, clans, and tribes?` into the single `turn` subsection.
3. **Keep `3.1 My Definition of "AI Slop"`.** It is Bryan's own sub-structure and does
   not conflict with the album. Under §3 put `sase_is_too_complex`. Under §3.1 put
   `ai_slop` and then `fighting_slop`, so the definition comes before the fight. Every
   other `not_ready` record captured later goes under §3. §3 keeps its existing line
   `TODO: Potential first line: "And might never be... At least in its current form and name."`
   verbatim.
4. **TODO lines.** Every heading's body starts with its existing TODO line. Add a bare
   `TODO` line where a heading had none (e.g. `## 1. What is SASE?`) or is new.
   `TODO: Include artifacts!` becomes a bare `TODO`, because renaming the section to
   Artifacts resolves that note. Say so in the final report.
5. **Record order within a heading:** album index order, which is case-insensitive by
   `title`. Bryan reorders while drafting.
6. Leave the frontmatter (`parent`, `type`, `summary`, `created`) byte-identical.

Link block per heading (`link_style = lines`): one blank line after the TODO line, then
one line per record with no blank lines between them:

```markdown
### 1.5 Gates

TODO

→ [[sase_blog_zettel/a_gate_never_blocks_an_agent|A Gate Never Blocks an Agent]] →
[[sase_blog_zettel/plan_mode_is_a_gate|Plan Mode is a Gate]]
```

The link alias is the record's frontmatter `title` (e.g. stem `memory` → alias
`AGENTS.md Files are Not Enough`). The intro block sits in the preamble the same way,
with no TODO line, because the preamble is prose.

> [!decision] link_style = comments Wrap each heading's link lines (including the intro
> block) in a multi-line Obsidian comment: a `%%` line, the `→` lines, then a closing
> `%%` line. A planning-time scratch test confirmed that `bob prose outline` still
> reports such sections as `TODO` stubs.

> [!decision] link_style = track Instead of per-record lines, each heading gets exactly
> one line linking to its section track page, e.g.
> `→ [[sase_blog_zettel/tracks/section/gate|🚦 Gates]]`. The alias is the album label
> with its emoji. `bob albums sync` regenerates those pages, so they never go stale. §3
> gets the `not_ready` track link and §3.1 gets none. The intro track link goes in the
> preamble slot.

Planning-time per-heading record counts, for the reviewer only (derive the real list
live): intro 3 · what 6 · macros 4 · agent CLIs 4 · memory 3 · turn 7 · gate 2 ·
artifacts 6 · VCS 4 · tools 2 · services 1 · plugins 1 · how I use 2 · not ready 1 + 3.1
2 · future 9 · conclusion 4 = 61.

## Stats and the provider claim

- **Stats.** The preamble says "At ~17K commits, ~2.9 million lines of Python and Rust
  code". Re-measure at implementation time across **sase plus sase-core**. The sentence
  claims Rust, and Rust lives only in sase-core, so commits must be counted over the
  same code. Open sase-core with `sase repo open sase-core -r "<reason>"` and use the
  printed path.
  - Commits: `git rev-list --count HEAD` in each repo, summed, rounded to the nearest
    thousand (`~NK`).
  - Lines: `git ls-files -z '*.py' '*.rs' | xargs -0 cat | wc -l` in each repo, summed,
    rounded to one decimal place in millions (`~N.N million`).
  - Planning-time values: sase 17,345 commits / 3,433,656 Python lines; sase-core 1,798
    commits / 716,778 Rust + 5,165 Python lines. That gives **~19K commits, ~4.2 million
    lines**.
  - Replace only the two numbers in that sentence. Rewrite `[b]` to
    `[b]: TODO: Re-derive commit/line counts on publish day! Last measured <YYYY-MM-DD>: <N> sase + <M> sase-core commits; <X> tracked Python + <Y> tracked Rust lines.`
    This keeps the publish-day reminder (report hygiene 7, `^intro-v1`'s stats caveat)
    and records the method.
- **Provider claim: verified, no change.** sase registers seven production `sase_llm`
  providers in `pyproject.toml`: agy, claude, codex, grok, muse, opencode, qwen (`fakey`
  is a test stub). The spine names four and says "and three others", which totals seven.
  The report's "5-vs-7 mismatch" does not apply to the current text. Re-check the
  entry-point list; touch the sentence only if the count changed. Spelling out the full
  provider list belongs to `^intro-v1`.

## Procedure

The vault is synced by the `bob-vault-sync.service` file watcher, which commits and
pushes every save. Build and validate the new spine in a scratch copy, then install it
with **one** write. That avoids a string of half-reconciled vault commits and avoids
clobbering edits Bryan makes from the Mac. In this shell `cp`/`rm` are interactive
aliases; use `command cp -f` / `command rm -rf`, or write files from Python.

1. **Pre-flight.**
   - `git -C ~/bob status --short -- sase_blog_contents.md sase_blog_zettel.md sase_blog_zettel/`
     shows nothing unexpected.
   - `bob vault-sync status --json` shows no `conflicts` and no `last_error`.
   - Record the live file's sha256.
   - Create a scratch dir outside the vault (`mktemp -d`). Copy in
     `sase_blog_contents.md` and `prose.md`, and keep a pristine copy for diffing.
2. **Derive the mapping live.**
   - Parse the section order from the album frontmatter.
   - Parse `title`, `section`, and `status` from every `~/bob/sase_blog_zettel/*.md`
     (top level only, not `tracks/`).
   - Include records whose status is not `cut` or `later`. This matches the album Base's
     "By section" view.
   - If any record's `section` is missing from the schema, stop and report.
3. **Measure the stats** as described above.
4. **Write the new spine** in the scratch copy per "Target spine" and the chosen
   decisions.
5. **Validate in scratch.** Each `bob prose` call takes `-b <scratch>`.
   - `bob prose format --check sase_blog_contents` exits 0. If it would change, run it
     without `--check` in scratch and review the diff; it only renumbers and tidies.
   - `bob prose outline sase_blog_contents` prints exactly the target heading tree.
   - `bob prose list -f json`: the only findings are the four pre-existing
     `pseudo-footnote` warnings.
   - A short script against the scratch file and live `~/bob` confirms three things.
     Every included record is linked exactly once, under the heading mapped from its
     section (for `track`: exactly one track link per non-empty section). Every
     `[[sase_blog_zettel/...]]` target exists. No `cut` or `later` record is linked.
   - `diff` against the pristine copy shows only the intended changes. The two preamble
     paragraphs are word-identical except the two stat numbers, and `[1]`, `[2]`, `[a]`,
     and frontmatter are unchanged.
6. **Install.**
   - Re-hash the live file. If it changed since step 1, Bryan edited it. Redo steps 4–5
     from the new live content instead of overwriting.
   - Otherwise copy the scratch file over `~/bob/sase_blog_contents.md` in one write.
   - Run `bob prose format --check sase_blog_contents` against the live vault; it must
     exit 0.
7. **Confirm sync.** Do not `git commit` in the vault and do not use `/sase_git_commit`;
   the vault's `AGENTS.md` forbids it, and per `decisions:host-owned-completion` agents
   do not create commits. The watcher commits and pushes.
   - Sleep about 60s in the foreground, then check `bob vault-sync status --json`:
     `local_sha == remote_sha`, no `conflicts` or `clobbers`.
   - `git -C ~/bob log -1 -- sase_blog_contents.md` shows the new vault commit.
   - If nothing has synced after a few minutes, report it; do not force it.

## Acceptance

- `bob prose outline sase_blog_contents` shows this heading tree:
  1. What is SASE? (1.1–1.10 in album order)
  2. How I use SASE
  3. Why SASE is still NOT ready? (with 3.1)
  4. Future Work
  5. Conclusion

  "The Demos" is gone, and nothing else is in the tree.

- Every non-cut, non-later album record is linked exactly once, under its section's
  heading, per the chosen `link_style`.
- The stats sentence carries freshly measured sase + sase-core numbers. `[b]` records
  the date, the raw counts, and the publish-day re-derive reminder.
- The provider sentence is unchanged, unless the live entry-point count is no longer
  seven.
- No other vault file changed, and the watcher has synced the edit with no conflicts.

## Final report to Bryan

Include:

- The before/after outline.
- The measured stats.
- The provider-count verification (and that the report's "5-vs-7" did not apply).
- The dropped `TODO: Include artifacts!` note.
- With `link_style = lines`: `bob prose`'s TODO-stub count now drops to only the
  unlinked sections.
- Two follow-ups left to him: re-sectioning `swes_build_the_software_factory`
  (hygiene 3) and adding links as new records are captured (not needed with `track`).
