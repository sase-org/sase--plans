---
tier: tale
title: Issue intake chooser for sase-org/sase and the Out of Tokens claim
goal:
  Opening https://github.com/sase-org/sase/issues/new shows a Bug / Feature / Question
  chooser that labels and types each issue, and the Out of Tokens claim points readers
  at it.
size: small
decisions:
  vault_followthrough:
    ask:
      Should the coder also update the vault (out_of_tokens.md claim, a dated cue note,
      and ^polls-preview)?
    choices:
      apply:
        Coder rewrites the claim, adds a cue note, and turns ^polls-preview into the
        launch checklist
      repo_only:
        GitHub and repo changes only; the final response lists the vault edits for Bryan
        to make
    default: apply
    why:
      The new claim is the request's first ask; a stale ^polls-preview would create the
      dropped polls
    answer: apply
  hiring_contact_link:
    ask: Should the issue chooser carry a "Hiring?" contact link for the job ask?
    choices:
      omit:
        Chooser stays support-only; the job ask lives only in the post and Bryan's
        LinkedIn copy
      profile:
        Adds a card linking Bryan's GitHub profile (email + open-to-roles); no email in
        the repo
      mailto:
        Adds a mailto card, committing Bryan's email to a public file that must go once
        he's hired
    default: omit
    why:
      The chooser is permanent infra; the ask is temporary and gentle (deviates from the
      report)
    answer: omit
  security_reporting:
    ask:
      Should the coder enable private vulnerability reporting and add a security card to
      the chooser?
    choices:
      enable:
        One repo-settings API call plus a chooser card routing vulnerabilities to a
        private advisory
      skip:
        No setting change; with blank issues off, a vulnerability report arrives as a
        public Bug issue
    default: enable
    why:
      Cheap hygiene before Hacker News traffic; blank issues off removes the other
      escape hatch
    answer: enable
  blog_issue_url:
    ask: Should the claim link to the bare /issues/new URL the request named?
    choices:
      issues_new:
        Claim links /issues/new; launch checklist verifies the chooser as a
        non-collaborator, else /choose
      choose:
        Claim links /issues/new/choose, GitHub's documented chooser URL; no verification
        dependency
    default: issues_new
    why:
      It is the user's explicit request, and the launch checklist catches a bare-URL
      miss
    answer: choose
  doc_pointers:
    ask: Should CONTRIBUTING.md and README.md point readers at the issue chooser?
    choices:
      pointers:
        One-line CONTRIBUTING update; the README Support link targets /issues/new/choose
      pointers_and_note:
        Same, plus a dated README note about slower replies from mid-January 2027
      none:
        No doc edits; the existing Issues links still reach the chooser through New
        issue
    default: pointers
    why:
      Durable one-liners; a dated status line goes stale and the forms already set
      expectations
    answer: pointers
proposed_by: bbugyi200.apollo.research.90.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-11 10:41:31
status: wip
---

# Issue intake chooser for sase-org/sase, plus the Out of Tokens claim

## Context

The research lead's report
(`research:202612/out_of_tokens_issue_intake_and_job_ask/out_of_tokens_issue_intake_and_job_ask__final.md`)
returned **BUILD**. GitHub already has the "pick a type when you open an issue"
behavior: the **issue template chooser**. Three YAML issue forms plus a `config.yml`
with `blank_issues_enabled: false` in `.github/ISSUE_TEMPLATE/` on `master` turn
`https://github.com/sase-org/sase/issues/new` into a three-card picker (Bug / Feature /
Question). Each form stamps one label and one native org issue type on the reader's
behalf. That matters because public readers cannot apply labels themselves. No GitHub
Action, bot, Discussions, or issue fields are involved.

Governing decisions: `decisions:corpus-before-mechanism`, applied by analogy: three
forms and at most one new org type are the whole mechanism, with no auto-triage or extra
taxonomy before human issues exist. `decisions:host-owned-completion` applies too: the
coder makes no commits, branches, or PRs, and host completion lands the files on
`master`.

### Planner verification (2026-12-11, against live GitHub and this checkout)

Everything load-bearing in the report checked out:

- The repo is public, issues are on, Discussions are off, and the default branch is
  `master`.
- Labels include `bug` ("Something isn't working"), `enhancement` ("New feature or
  request"), and `question` ("Further information is requested"), plus bot labels
  (`autorelease: pending`, `autorelease: tagged`, `pypi-headroom`, `install-canary`,
  `release-steward`) and GitHub defaults. There is no `feature` label.
- Zero issues (open or closed) carry `enhancement` or `question`. Nothing in `.github/`,
  `CONTRIBUTING.md`, `README.md`, or `docs/` references `enhancement`, `ISSUE_TEMPLATE`,
  or `issues/new`. **Renaming `enhancement` → `feature` is therefore free.**
- The org issue types are `Task` (yellow), `Bug` (red), and `Feature` (blue), all
  enabled. There is **no `Question` type**.
- The `gh` token's scopes are `admin:public_key, gist, read:org, repo`, with **no
  `admin:org`**. The coder will almost certainly get a 403 trying to create the
  `Question` type (see the reviewer pre-step below).
- `.github/` has `actions/`, `workflows/`, and `release-qualification.json`, but **no
  `ISSUE_TEMPLATE/`**. There is no `SECURITY.md`, and private vulnerability reporting is
  **disabled**.
- Bot issue creation (`install-smoke.yml`, release-steward) goes through the API, which
  bypasses forms and `blank_issues_enabled`, so the bots are unaffected.
- `CONTRIBUTING.md` already has a "Submitting Issues" section that routes external bugs
  and questions to GitHub Issues. `README.md` "Learn more" has a
  `[Support](https://github.com/sase-org/sase/issues)` bullet.
- In the vault, `~/bob/sase_blog_zettel/out_of_tokens.md` still has the type:poll
  `claim:` in its frontmatter, and a visible `*2026-12-09 17:01*` cue note pointing at
  the "design decision you got most wrong" ask. In `~/bob/sase_blog_launch.md`,
  `^polls-preview` still reads "Create the conclusion's polls as type:poll GitHub
  issues. Upload the GitHub social preview."

> **Reviewer pre-step (optional, ~30 seconds):** before approving, create the `Question`
> issue type at https://github.com/organizations/sase-org/settings/issue-types (name
> `Question`, purple, description "A question about SASE, including a take on a design
> decision"). The coder detects it and wires `type: Question` in the same change. If you
> skip this, the Question form ships label-only and a follow-up bead adds the line
> later.

### Adjusted requirements (from the report, adopted as the baseline)

1. **"Prompt for a type label" becomes the template chooser.** GitHub never prompts a
   visitor to pick a label. The chooser is the prompt, and the chosen form stamps the
   label and native type. This covers the web path only. API/CLI issue creation (mostly
   Bryan's own bots) bypasses it.
2. **The `feature` label comes from renaming `enhancement`**, not from adding a second
   label. The `bug` and `question` descriptions are rewritten for readers.
3. **Native issue types are set alongside labels** (one line per form).
4. **Blank issues are off for the public.** Write+ maintainers keep their "Blank issue"
   escape hatch.
5. **The forms are near-blank:** one required field each, so the chooser never costs the
   post its first issues.
6. **The job introduction is the beat's real ask.** Bugs and questions become the
   standing invitation inside the "not abandoned" sentence. A referral never goes
   through a GitHub issue.
7. **`^polls-preview` must be rewritten**, or launch day carries out the abandoned plan.

### Planner deviations from the report (called out)

- **The form copy stays free of time-bound job-search text.** The report's bug-form
  intro said "Replies may be slow (the author is job-searching), but he reads every
  issue." The forms are permanent repo infrastructure, so this plan uses durable,
  first-person copy instead ("SASE is maintained by one person, so replies can be slow,
  but I read every issue"). The job-search context lives in the post and the claim.
- **There is no "Hiring?" chooser card by default** (decision `hiring_contact_link`).
  The report defaulted to including one with Bryan's OK.
- **The vault follow-through is applied by the coder by default** (decision
  `vault_followthrough`). The report assigned it to "Bryan / a vault-editing agent".
  Earlier agents have already written dated notes into this record, so the coder acts as
  that vault-editing agent. The beat's prose stays Bryan's.

## Implementation (one coder, in this order)

Order matters. The labels (and the `Question` type, if it can be created) must exist
before the forms reach `master`; a form's `labels:` silently skips missing labels. The
coder runs the steps below inside its turn, and host completion lands the files
afterward, so live GitHub changes precede the merge by construction.

### 1. Labels (live GitHub; idempotent where possible)

Run `gh label list -R sase-org/sase --limit 100` first, then:

```bash
gh label edit bug -R sase-org/sase \
  --description "A product defect: SASE doesn't work the way you expected"
gh label edit enhancement -R sase-org/sase --name feature \
  --description "A new feature request or idea"
gh label edit question -R sase-org/sase \
  --description "A question about using SASE or why it works the way it does"
```

Guards:

- If `feature` already exists, edit its description instead of renaming, and leave
  `enhancement` alone. Report the duplicate; do not delete it.
- If `bug` or `question` is missing, create it with `gh label create <name> --force`,
  keeping GitHub's default color.
- Keep the existing label colors.
- Never touch the bot labels or the other GitHub defaults.

Re-run `gh label list` and confirm the three names and descriptions.

### 2. Native `Question` type (best effort; never blocks)

```bash
gh api orgs/sase-org/issue-types --jq '.[].name'
```

If `Question` is missing, attempt:

```bash
gh api --method POST /orgs/sase-org/issue-types \
  -f name='Question' \
  -f description='A question about SASE, including a take on a design decision' \
  -f color='purple' -F is_enabled=true
```

On a 403 or 404 (expected, because the token lacks `admin:org`), do **not** run
`gh auth refresh` or any other interactive auth flow. Ship `3-question.yml` without its
`type:` line. Then use `/sase_new_task` to file one follow-up bead, size `small`:

> Add `type: Question` to `.github/ISSUE_TEMPLATE/3-question.yml` once the `Question`
> org issue type exists (created by an org admin at
> https://github.com/organizations/sase-org/settings/issue-types).

Never disable or edit `Task`, `Bug`, or `Feature`. `Task` stays enabled, but no form
sets it.

### 3. Private vulnerability reporting (only when `security_reporting = enable`)

```bash
gh api --method PUT repos/sase-org/sase/private-vulnerability-reporting
gh api repos/sase-org/sase/private-vulnerability-reporting   # expect {"enabled":true}
```

If the PUT fails, leave the security card out of `config.yml` and report the failure.
Never link to an advisory page that does not accept reports.

### 4. Issue template files (new directory `.github/ISSUE_TEMPLATE/`)

The numeric filename prefixes control the chooser's card order. Use the org types' exact
display names in `type:`.

`.github/ISSUE_TEMPLATE/1-bug.yml`:

```yaml
name: Bug report
description: Something in SASE isn't working the way you expected.
type: Bug
labels: [bug]
body:
  - type: markdown
    attributes:
      value: |
        Thanks for trying SASE! Only the first field is required, so share what you know;
        a complete diagnosis isn't needed. SASE is maintained by one person, so replies
        can be slow, but I read every issue.
  - type: textarea
    id: what-happened
    attributes:
      label: What happened, and what did you expect?
    validations:
      required: true
  - type: textarea
    id: repro
    attributes:
      label: How can I reproduce it?
      description:
        Commands you ran, the prompt or macro you used, and the agent provider (Claude,
        Codex, ...).
  - type: textarea
    id: version
    attributes:
      label: Output of `sase version` and/or `sase doctor`
      description: Feel free to redact home-directory paths.
      render: text
```

`.github/ISSUE_TEMPLATE/2-feature.yml`:

```yaml
name: Feature request
description: Suggest a new feature or idea for SASE.
type: Feature
labels: [feature]
body:
  - type: textarea
    id: problem
    attributes:
      label: What are you trying to do?
      description: The problem or workflow, not just the solution.
    validations:
      required: true
  - type: textarea
    id: proposal
    attributes:
      label: What would you like SASE to do?
```

`.github/ISSUE_TEMPLATE/3-question.yml` (include `type: Question` only if step 2
confirmed the type exists):

```yaml
name: Question
description: Ask how SASE works, or why it was designed the way it was.
type: Question
labels: [question]
body:
  - type: textarea
    id: question
    attributes:
      label: Your question
      description:
        This is also the right card for "I think you got a design decision wrong."
    validations:
      required: true
  - type: textarea
    id: context
    attributes:
      label: What have you already tried or read?
```

`.github/ISSUE_TEMPLATE/config.yml`:

```yaml
blank_issues_enabled: false
contact_links:
  - name: SASE documentation
    url: https://sase.sh
    about: Guides and reference docs; a good first stop before asking a question.
  - name: Report a security vulnerability
    url: https://github.com/sase-org/sase/security/advisories/new
    about: Please report security issues privately, not as public issues.
```

The security entry is included only when step 3 succeeded.

> [!decision] hiring_contact_link = profile Append a contact link named
> `Hiring? Bryan is open to software roles`. Its `url` is `https://github.com/bbugyi200`
> and its `about` is "If SASE's ideas ring true and your team is hiring, his profile has
> his contact details." Commit no email address.

> [!decision] hiring_contact_link = mailto Append a `mailto:` contact link using the
> email shown on Bryan's GitHub profile. Read it from
> `gh api users/bbugyi200 --jq .email` at implementation time, and never copy it into
> the plan or the bead. Also file a `/sase_new_task` bead to remove the card once Bryan
> is hired.

Validate the files locally (the report's researcher validated this exact shape):

```bash
uvx check-jsonschema --builtin-schema vendor.github-issue-forms \
  .github/ISSUE_TEMPLATE/1-bug.yml .github/ISSUE_TEMPLATE/2-feature.yml .github/ISSUE_TEMPLATE/3-question.yml
uvx check-jsonschema --builtin-schema vendor.github-issue-config .github/ISSUE_TEMPLATE/config.yml
```

If the forms schema rejects the top-level `type:` key, stop. Do not delete the key to
make the check pass. Confirm `type:` against GitHub's issue-forms syntax docs, and
report a stale schema in the final response. Only drop `type:` if GitHub's docs no
longer list it.

### 5. Doc pointers (only when `doc_pointers` is not `none`)

- `CONTRIBUTING.md` "Submitting Issues": say that new issues go through the template
  chooser (pick **Bug**, **Feature**, or **Question**). Link
  `https://github.com/sase-org/sase/issues/new/choose`. When
  `security_reporting = enable`, add one sentence routing vulnerabilities to private
  reporting. Leave the internal task-bead paragraph unchanged.
- `README.md` "Learn more" Support bullet: point it at
  `https://github.com/sase-org/sase/issues/new/choose` and update its blurb to "report
  bugs, request features, or ask questions in GitHub Issues". Keep its position.

> [!decision] doc_pointers = pointers_and_note Also add one sentence to the README
> `**Status:**` paragraph: "SASE is maintained by one person; from mid-January 2027,
> expect slower replies." File a `/sase_new_task` bead to revisit that sentence after
> launch.

### 6. Vault follow-through (only when `vault_followthrough = apply`)

Edit Bryan's vault at `~/bob/` in place. The vault syncs through `bob vault-sync`
automation; do not commit or push it by hand. If `~/bob` is unavailable on the coder's
host, skip this step and put the exact edits in the final response instead. Do **not**
edit `~/bob/sase_blog_v1_draft.md` or write the Conclusion beat; that prose is Bryan's.

**`~/bob/sase_blog_zettel/out_of_tokens.md`:**

1. Replace the frontmatter `claim:` value with the text below. Keep the YAML
   double-quoted and the file's curly-apostrophe style, and keep every other frontmatter
   field (including the title "Out of Tokens"):

   > I’m not winding SASE down — it’s still how I write software every day — but about a
   > week after this post goes up, most of my time shifts to finding a job. If you hit a
   > bug or have a question,
   > [open an issue](https://github.com/sase-org/sase/issues/new); and if this post rang
   > true and your company is hiring another software factory worker, I’d be grateful
   > for an introduction.

   Under `blog_issue_url = choose`, the link target is
   `https://github.com/sase-org/sase/issues/new/choose`.

2. Keep the existing dated notes as history. Append ` #hide` to the visible
   `*2026-12-09 17:01*` cue note so it stops pointing at the "design decision you got
   most wrong" ask. Do not otherwise edit it.
3. Append one new **visible** dated note in the file's existing format
   (`- *YYYY-MM-DD HH:MM* — ...`, current local time). It should cover the following, in
   about 120 words:
   - **What changed:** the type:poll promise is gone; the venue is the issue chooser
     (Bug / Feature / Question); the job ask is added; "steal / shape v2" moves out
     (beat 2 owns borrowing, and "shape v2" implies a roadmap the time budget
     contradicts).
   - **Beat shape:** status, then proof of life, then the job ask as the closer, in
     ~80–120 words with one hyperlink. The ask is conditional ("if this rang true") and
     asks for an _introduction_, not a hire. Make no promise of fixes or reply cadence.
     Use at most one intro callback hook seriously (proud Software Engineer / 🤑 / "~1
     user").
   - **Contact route:** "the email already on Bryan's GitHub profile (or LinkedIn if
     preferred); confirm before publish; never a GitHub issue". Do not write the email
     address itself.
   - **Factory worker:** "give 'software factory worker' one setup sentence (e.g. tie it
     to 'proud to call myself a Software Engineer' or 'building the factory is the only
     job left'); if the irony reads wrong, fall back to 'could use help building its
     software factory'".
   - **Verify tag:** end with
     `[VERIFY on publish: repo public, issues on, chooser verified at /issues/new from a non-collaborator account, contact route live.]`
     Under `blog_issue_url = choose`, use `/issues/new/choose`.

**`~/bob/sase_blog_launch.md` `^polls-preview`:** rewrite only the task's prose. Keep
the `- [?] #task` prefix, `[created::2026-12-06]`, `#prj_is_blocked`, and the
`^polls-preview` block id (other notes link to it). New text: "Verify the issue chooser
from a non-collaborator account, then upload the GitHub social preview." Add indented
`- [ ]` subtasks matching the file's tab-indented style:

- Open https://github.com/sase-org/sase/issues/new signed in as a non-collaborator. It
  should show three cards (Bug, Feature, Question), the docs link (plus the security
  link if enabled), and no public blank-issue option. If it shows none of that, switch
  the post's link to `/issues/new/choose`.
- File one throwaway issue per form. Confirm each carries the right label and type
  badge, then delete it.
- Add the `Question` org issue type if the follow-up bead is still open. Include this
  subtask only when step 2 fell back to label-only.
- Upload the GitHub social preview.

> [!decision] vault_followthrough = repo_only Skip step 6. The final response lists the
> claim text, the cue-note points, and the `^polls-preview` rewrite above as Bryan's
> to-do.

### 7. Repo checks (always)

Run `just fmt`, then `sase tool run check`, regardless of `doc_pointers`. If the
`sase tool` wrapper is unavailable, use the documented `SASE_TOOL_BYPASS` fallback.
Treat any UNKNOWN failure as the coder's to fix.

## Acceptance

Verified by the coder in-turn:

1. `gh label list -R sase-org/sase` shows `bug`, `feature`, and `question` with the new
   descriptions, no `enhancement`, and every bot label intact.
2. Step 2's outcome is explicit: either `Question` is listed by
   `gh api orgs/sase-org/issue-types` and `3-question.yml` sets `type: Question`, or the
   form is label-only and the follow-up bead exists.
3. Under `security_reporting = enable`,
   `gh api repos/sase-org/sase/private-vulnerability-reporting` returns
   `{"enabled":true}`, and only then does `config.yml` carry the security card.
4. Both `check-jsonschema` runs pass, and `sase tool run check` passes.
5. Under `vault_followthrough = apply`, the vault edits from step 6 are present. The old
   claims survive in dated notes, and `^polls-preview` no longer mentions polls.

Left to Bryan after host completion lands the files on `master` (the coder lists these
in its final response; they are also the `^polls-preview` subtasks):

6. The four files render without errors in GitHub's file view.
7. The non-collaborator chooser check at `/issues/new` passes (Bryan's own admin view is
   misleading).
8. One throwaway issue per form arrives with the right label and type; delete them
   afterward.
9. The `install-smoke` / release-steward bot issue path still works (the API bypasses
   forms).

## Out of scope

- No `type:poll` anywhere.
- No Discussions.
- No Actions or bot relabeling or auto-triage.
- No issue fields (Priority, Effort, dates).
- No fourth public type: docs issues go to Bug or Question; security goes to the contact
  link; design critique goes to Question; `Task` stays maintainer-only.
- No templates on `sase-core` or the sidecars.
- Do not enable "issue creation: collaborators only".
- No `SECURITY.md` or `CODE_OF_CONDUCT.md`.
- Do not write the Conclusion beat itself.
- Do not edit the Day-0 LinkedIn copy.
- No memory or agent-instruction changes (the report proposes none).

## Report open questions settled in the plan (not reviewer decisions)

Plans allow at most five decisions. These four open questions from the report have a
default the planner defends, and any change to them stays local, so they are settled
here:

- **`Question` org type:** create it whenever possible (step 2), and otherwise fall back
  to label-only plus a follow-up bead. Nothing about launch depends on it, and the
  reviewer pre-step lets Bryan settle it with one click.
- **Contact route for the introduction ask:** the email already public on Bryan's GitHub
  profile, or LinkedIn if he prefers. This only shapes the cue note's wording; Bryan
  picks the route when he writes the beat.
- **"Software factory worker" phrasing:** kept, because it is the user's explicit
  framing. The cue note records the report's fallback wording.
- **Record title:** stays "Out of Tokens". The report recommends keeping it and offers
  no alternative.

## Follow-ups (Bryan's, not this tale's)

- Mirror the job-introduction ask in the Day-0 LinkedIn copy.
- When hired, add an `**Update (date):**` line to the published post retiring the ask
  (and remove any `hiring_contact_link` card if one was added).
