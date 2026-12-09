---
tier: tale
title: Guard sase.sh analytics against a second beacon
goal:
  The empty analytics token is explained where someone would change it, and
  blog-verify-live warns when a post page carries two beacons.
size: small
decisions:
  runbook_note:
    ask:
      Should the Docs Deployment runbook also explain that Cloudflare injects the
      analytics beacon?
    choices:
      add:
        One more paragraph in the Docs Deployment runbook; one more place to keep
        current
      skip:
        The mkdocs.yml comment stays the only record, right where the token would be
        pasted
    default: skip
    why: the comment sits on the line where the double-beacon mistake would be made
    answer: skip
proposed_by: bbugyi200.apollo.ii.f0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 14:22:16
status: wip
---

# Guard sase.sh's automatic Cloudflare analytics against a second beacon

## Context

sase.sh is a Cloudflare-proxied zone, served by the `sase` Worker with static assets
(`wrangler.jsonc`, `.github/workflows/docs-deploy.yml`). Cloudflare Web Analytics runs
on it in **automatic** mode. Cloudflare's edge adds the beacon to every HTML response: a
`<script>` from `static.cloudflareinsights.com/beacon.min.js/v…` with an `integrity`
hash and a `data-cf-beacon` JSON that carries the site token. Verified live on
2026-12-09:

- `/`, `/start/`, and `/blog/` each carry exactly **one** beacon, both for a
  browser-style request and for the urllib request that `tools/blog_verify_live` sends.
- In headless Chrome, the beacon script loads with a 200 and `POST /cdn-cgi/rum` returns
  **204**.
- A request with `Accept: */*` (curl's default) gets **no** beacon. Cloudflare only adds
  it for requests that look like browser page loads.

The repo also has its own beacon partial,
`docs/overrides/partials/integrations/analytics/cloudflare.html`. It renders only when
`extra.analytics.token` in `mkdocs.yml` is non-empty, and today the token is `""`.
Cloudflare allows only one beacon snippet per page. If someone pastes the dashboard
token into `mkdocs.yml` while automatic mode is on, every page loads **two** beacons.
Older research (`sase_blog_next_steps` Step 1) still tells the reader to "paste the
token", so this mistake is likely. Nothing in the repo explains why the token is empty,
and `just blog-verify-live`'s `analytics-beacon` check only tests whether a beacon is
present. It never reports a duplicate.

This plan adds a guard at the point of action and teaches the launch-day verifier to
catch a duplicate. The Cloudflare dashboard steps (counting EU visitors, confirming a
visit appears) are human-only and out of scope.

## Changes

### 1. `mkdocs.yml`: explain the empty token

Directly above `extra.analytics` (currently `provider: cloudflare` / `token: ""`), add a
YAML comment of at most 4 lines saying:

- Cloudflare injects the Web Analytics beacon at its edge (automatic mode), so the token
  stays empty on purpose.
- Pasting the dashboard token while automatic mode is on loads two beacons per page.
- Set a token only after switching the sase.sh site to "Enable with JS Snippet
  installation" in the dashboard's Web Analytics → Manage site.

Leave the `token: ""` value and the `provider` key unchanged.

### 2. `docs/overrides/partials/integrations/analytics/cloudflare.html`: one Jinja comment

Add a single `{# … #}` line at the top that points to the `mkdocs.yml` comment, for
example: "Renders only when extra.analytics.token is set; see mkdocs.yml for why it is
empty." Jinja comments produce no output, so built HTML doesn't change.

### 3. `tools/blog_verify_live`: count beacons and request HTML like a browser

- In `_PostPage`, replace the `beacon: bool` flag with a `beacons: int` counter that
  goes up for each `<script>` whose `src` contains `BEACON_SRC`. Update the docstring
  and any other readers of `page.beacon`.
- Rewrite the `analytics-beacon` check in `verify_post`:
  - exactly 1 → `pass`, "Cloudflare beacon present".
  - 0 → `warn`, unchanged message ("Cloudflare beacon not found in the post page").
  - 2 or more → `warn`, a message that names the count and the cause, for example "2
    Cloudflare beacons in the post page: the mkdocs.yml token and Cloudflare's automatic
    injection are both active, so visits are double-counted".
  - Keep every outcome a `warn`, never a `fail`. The module docstring promises that
    analytics never fails the run. Extend that docstring sentence to mention the
    duplicate case.
- Give `fetch` an optional keyword `accept: str | None = None` that adds an `Accept`
  header when set. Pass a browser-style value
  (`"text/html,application/xhtml+xml;q=0.9,*/*;q=0.8"`) **only** on the post-page fetch
  in `verify_post`, so the check sees what a real reader's browser gets. Leave the
  image, blog-index, feed, and legacy-redirect fetches unchanged. The script must stay
  stdlib-only.

### 4. `tests/test_blog_verify_live.py`

- Change `_post_html(..., beacon: bool = True)` to `beacons: int = 1` (emit that many
  beacon `<script>` tags) and pass it through `_live_routes`. Update the existing
  callers: `beacon=False` becomes `beacons=0`.
- Add `test_duplicate_beacon_warns_only`: with `beacons=2`, `analytics-beacon` is `warn`
  and its detail mentions the count. Every other check passes, and
  `tool.main([... slug])` returns `0`.
- Add one parse-level test that an edge-injected beacon counts as 1: `parse_post_page`
  on a
  `<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce70…" integrity="sha512-…" data-cf-beacon='{"token":"x"}' crossorigin="anonymous">`
  gives `beacons == 1`.
- Add one test that the post-page request carries an `Accept` header that includes
  `text/html`. The fixture server in `_serve` must record request headers for the post
  path. Extend its handler minimally if it doesn't already do this.

### 5. `runbook_note` decision

> [!decision] runbook_note = add In `docs/contribute/development.md`, under
> `## Docs Deployment` and after the `CLOUDFLARE_API_TOKEN` paragraph, add one paragraph
> of at most 4 sentences. It says Cloudflare Web Analytics runs in automatic mode, the
> beacon is injected at the edge and reports to `sase.sh/cdn-cgi/rum`,
> `extra.analytics.token` stays empty for that reason, and `just blog-verify-live` warns
> if a post page carries two beacons. This is a `contribute/` runbook fact, so no
> Reference or Guide page changes.

> [!decision] runbook_note = skip Don't touch `docs/`, except for the partial's Jinja
> comment in step 2.

## Out of scope

- Cloudflare dashboard settings (the EU-exclusion mode, confirming a visit appears).
  These need a human with dashboard access.
- Editing research reports in the research sidecar or Bob vault tasks.
- Any change to `wrangler.jsonc`, `docs/_headers`, or the deploy workflow.

## Verification

- `just check`, per `decisions:check-full-is-explicit`. Don't run `just check-full`.
- `pytest tests/test_blog_verify_live.py` passes, including the three new tests.
- `just docs-check` still passes. The `mkdocs.yml` comment and the Jinja comment must
  not change the rendered site, and no built page may gain a repo-rendered beacon,
  because the token is still empty.
- Optional live sanity check (read-only): `python tools/blog_verify_live --help` runs.
  Running the tool against the real site needs a published post slug, which doesn't
  exist yet, so don't fake one.
