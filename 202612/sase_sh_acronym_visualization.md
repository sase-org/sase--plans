---
tier: tale
title: Add SASE acronym blueprint visualization to sase.sh homepage
goal:
  Spell out SASE (Structured Agentic Software Engineering) visually on the sase.sh
  homepage across web themes, mobile viewports, and the handbook PDF.
size: medium
decisions:
  hero_kicker:
    ask: Spell out the full SASE acronym in the hero kicker above the fold?
    choices:
      expand:
        Show SASE · Structured Agentic Software Engineering above the hero headline
      keep_short:
        Keep bare SASE in the hero kicker and show the expansion only in the band below
    default: expand
    why: Hero fills a 1280x800 viewport, so the inline kicker gives zero-scroll clarity
    answer: expand
  pronunciation:
    ask: Include the pronunciation cue (pronounced "sassy") in the blueprint header?
    choices:
      include:
        Display pronounced "sassy" on the right of the blueprint header, matching
        README.md
      omit: Show only the What SASE stands for eyebrow in the blueprint header
    default: include
    why: Newcomers often ask how SASE is pronounced and README.md already establishes it
    answer: include
proposed_by: bbugyi200.athena.1o4
proposed_with: codex/gpt-6-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-17 20:01:48
status: wip
---

# Visualize the SASE Acronym on `https://sase.sh/`

## Problem & Motivation

`https://sase.sh/` currently puts `title: Structured Agentic Software Engineering` only
in the HTML `<title>` and social-card metadata; nowhere in the visible landing page is
the acronym **SASE** spelled out. When the homepage was rebuilt as a one-screen front
door, the `<h1>` moved from the literal acronym to an action headline ("Run a team of
coding agents. Keep every change reviewable."), leaving
`<p class="sase-kicker">SASE</p>` bare and unexpanded.

Adding a purpose-built, responsive **SASE Acronym Blueprint Visualization** directly on
the homepage fixes that gap while reinforcing SASE's visual identity (clean
architectural fan-out routing, monospace precision, native light/dark theme harmony, and
crisp print rendering in the downloadable handbook PDF).

## Design Goals

1. **Intuitive at a glance**: Readers immediately see **S → Structured**, **A →
   Agentic**, **S → Software**, **E → Engineering** and what each word concretely means
   in SASE without having to click, hover, or scroll through prose.
2. **Reliable everywhere**: Pure semantic HTML, CSS, and a lightweight decorative inline
   SVG connector bus — zero JavaScript, zero new MkDocs plugins or hooks (preserving
   Zensical portability), pixel-exact connector alignment at every desktop width, native
   Material light/dark theme toggling via CSS custom properties, accessible DOM text
   (searchable and selectable), and a print-tuned handbook PDF layout.
3. **Visually distinctive & cohesive**: Uses SASE's signature architectural fan-out
   motif (matching `docs/images/sase_social_card.png` and
   `docs/images/sase_overview.png`) on a subtle drafting-grid blueprint surface so it
   creates a clear visual rhythm break between the hero and the two four-card link grids
   below instead of adding a third identical card grid.

## Governing Decisions

- `decisions:guarded-recipes` — run `just check` only through `sase tool run check`.
- `decisions:check-full-is-explicit` — run `sase tool run check` plus the targeted docs
  recipes (`just docs-check`, `just docs-pdf-check`, `just docs-deploy-artifact-check`);
  do not run `just check-full`.

## Architecture & Visual Specification

### 1. Placement & Page Rhythm (`docs/index.md`)

Insert a dedicated
`<section class="sase-acronym-band" aria-labelledby="sase-acronym-label">` immediately
after `</section>` (the closing tag of `.sase-hero`) and before the "What SASE gives
you" `<section class="sase-section">`. Tighten `.sase-hero`'s bottom margin from
`2.8rem` to `1.5rem` so the blueprint band docks naturally beneath the hero as the
identity bridge into the capability cards.

> [!decision] hero_kicker = expand Replace `<p class="sase-kicker">SASE</p>` with:
>
> ```html
> <p class="sase-kicker">
>   <span class="sase-kicker__code">SASE</span>
>   <span class="sase-kicker__sep" aria-hidden="true">&middot;</span>
>   <span class="sase-kicker__full">Structured Agentic Software Engineering</span>
> </p>
> ```
>
> Styled with `display: inline-flex; flex-wrap: wrap; align-items: center; gap: 0.4rem;`
> and a scoped `.md-typeset .sase-home .sase-kicker` typography rule. The existing
> `.md-typeset .sase-home p` selector beats `.md-typeset .sase-kicker`, so explicitly
> restore the intended kicker font size, line height, and accent color at sufficient
> specificity. Prefer one line when the hero copy column permits it; allow natural
> wrapping without shrinking the text or clipping it. Do not assume a desktop viewport
> guarantees a single line or zero added hero height: the hero uses two narrow columns.

> [!decision] hero_kicker = keep_short Leave `<p class="sase-kicker">SASE</p>` unchanged
> in `.sase-hero__copy` and omit the `.sase-kicker__*` rules in
> `docs/stylesheets/extra.css`.

### 2. Acronym Blueprint Anatomy & Copy (`docs/index.md`)

Important structural invariants:

- **No `<h1>`, `<h2>`, or `<h3>` elements** inside the acronym band.
  `docs/javascripts/pdf-numbering.js` numbers every `.md-typeset h1, h2, h3` on `/`, and
  `tools/validate_docs_pdf` asserts the exact numbered `<h1>` sentinel
  (`1runateamofcodingagents`). Using `<figure>`, `<p>`, `<dfn>`, and `<div role="list">`
  / `<div role="listitem">` keeps both the web heading outline and handbook chapter
  numbering completely intact.
- **No `<ol>` / `<li>`** inside `.sase-acronym`. Material for MkDocs applies
  high-specificity `[dir=ltr] .md-typeset ol` flow-root and left-margin rules that
  distort CSS Grid list layouts. Use `<div class="sase-acronym__pillars" role="list">`
  with `<div class="sase-acronym__item sase-acronym__item--N" role="listitem">` to
  preserve ARIA list semantics cleanly while remaining immune to Material's list resets.
- **No `<abbr>` around single initials**. Wrapping `S` inside
  `<span class="sase-acronym__initial">S</span>tructured` within
  `<dfn class="sase-acronym__word">` preserves the complete word in DOM text, while
  keeping `pymdownx.snippets` `abbreviations.md` from attaching stray tooltips. Preserve
  the absence of whitespace between the initial and suffix after Prettier and the MkDocs
  build. Check accessible text rather than assuming pronunciation from markup.
- **Keep the diagram informational**. The named section and four list items expose all
  meaning in S-A-S-E reading order; the duplicate monogram, badges, and connector SVG
  are decorative. Add `focusable="false"` to the SVG and do not add tab stops, button
  roles, or pointer cursors to the non-actionable keys/cards. Hover adds emphasis only.

Exact blueprint markup structure:

```html
<section class="sase-acronym-band" aria-labelledby="sase-acronym-label">
  <figure class="sase-acronym">
    <div class="sase-acronym__header">
      <p id="sase-acronym-label" class="sase-acronym__eyebrow">What SASE stands for</p>
      <!-- Included when pronunciation = include -->
      <p class="sase-acronym__pronunciation">pronounced <em>&ldquo;sassy&rdquo;</em></p>
    </div>

    <div class="sase-acronym__diagram">
      <div class="sase-acronym__monogram" aria-hidden="true">
        <span class="sase-acronym__key sase-acronym__key--1">S</span>
        <span class="sase-acronym__key sase-acronym__key--2">A</span>
        <span class="sase-acronym__key sase-acronym__key--3">S</span>
        <span class="sase-acronym__key sase-acronym__key--4">E</span>
      </div>

      <svg
        class="sase-acronym__bus"
        viewBox="0 0 1000 52"
        preserveAspectRatio="none"
        aria-hidden="true"
        focusable="false"
      >
        <path
          class="sase-acronym__rail sase-acronym__rail--1"
          d="M 395 0 V 14 Q 395 20 385 20 H 135 Q 125 20 125 26 V 52"
        />
        <path
          class="sase-acronym__rail sase-acronym__rail--2"
          d="M 465 0 V 28 Q 465 34 455 34 H 385 Q 375 34 375 40 V 52"
        />
        <path
          class="sase-acronym__rail sase-acronym__rail--3"
          d="M 535 0 V 28 Q 535 34 545 34 H 615 Q 625 34 625 40 V 52"
        />
        <path
          class="sase-acronym__rail sase-acronym__rail--4"
          d="M 605 0 V 14 Q 605 20 615 20 H 865 Q 875 20 875 26 V 52"
        />
      </svg>

      <div class="sase-acronym__pillars" role="list">
        <div class="sase-acronym__item sase-acronym__item--1" role="listitem">
          <div class="sase-acronym__card">
            <div class="sase-acronym__head">
              <span class="sase-acronym__badge" aria-hidden="true">S</span>
              <dfn class="sase-acronym__word"
                ><span class="sase-acronym__initial">S</span>tructured</dfn
              >
            </div>
            <p class="sase-acronym__desc">
              Durable plans, beads, and isolated workspaces.
            </p>
          </div>
        </div>
        <div class="sase-acronym__item sase-acronym__item--2" role="listitem">
          <div class="sase-acronym__card">
            <div class="sase-acronym__head">
              <span class="sase-acronym__badge" aria-hidden="true">A</span>
              <dfn class="sase-acronym__word"
                ><span class="sase-acronym__initial">A</span>gentic</dfn
              >
            </div>
            <p class="sase-acronym__desc">
              Parallel coding agents from reusable prompts.
            </p>
          </div>
        </div>
        <div class="sase-acronym__item sase-acronym__item--3" role="listitem">
          <div class="sase-acronym__card">
            <div class="sase-acronym__head">
              <span class="sase-acronym__badge" aria-hidden="true">S</span>
              <dfn class="sase-acronym__word"
                ><span class="sase-acronym__initial">S</span>oftware</dfn
              >
            </div>
            <p class="sase-acronym__desc">
              Real repos, clean diffs, and reviewable Patches.
            </p>
          </div>
        </div>
        <div class="sase-acronym__item sase-acronym__item--4" role="listitem">
          <div class="sase-acronym__card">
            <div class="sase-acronym__head">
              <span class="sase-acronym__badge" aria-hidden="true">E</span>
              <dfn class="sase-acronym__word"
                ><span class="sase-acronym__initial">E</span>ngineering</dfn
              >
            </div>
            <p class="sase-acronym__desc">
              Reviewed, verified, and repeatable work that lands.
            </p>
          </div>
        </div>
      </div>
    </div>
  </figure>
</section>
```

Copy rationale:

- Every gloss is 6–7 words (45–51 characters), targeting two balanced lines at desktop
  width (`1440px`) and one line in the 2×2 handbook PDF layout. Allow additional
  wrapping with fallback fonts or enlarged text; do not impose fixed text heights or
  line clamps.
- Uses terms from SASE's core vocabulary (`plan`, `bead`, `workspace`, `agent`,
  `prompt`, `Patch`) per `docs/contribute/writing-docs.md`, without duplicating the four
  capability cards below.

> [!decision] pronunciation = include Keep
> `<p class="sase-acronym__pronunciation">pronounced <em>&ldquo;sassy&rdquo;</em></p>`
> in `.sase-acronym__header`, rendered in the UI sans-serif font (not monospace, which
> adds awkward spacing around curly quotes) with `font-size: 0.74rem` and emphasized
> `"sassy"`.

> [!decision] pronunciation = omit Omit `<p class="sase-acronym__pronunciation">` and
> the `.sase-acronym__pronunciation` CSS rules; keep `.sase-acronym__header` with only
> the `What SASE stands for` eyebrow.

### 3. Styling, Alignment Math & Pure-CSS Interactivity (`docs/stylesheets/extra.css`)

#### Theme-aware palette tokens

Define four restrained semantic pillar accents calibrated separately for light (`:root`)
and dark (`[data-md-color-scheme="slate"]`) modes, echoing `extra.css`'s teal/amber
tokens and `sase_overview.png`'s sky-blue/green accents:

- **S (Structured)**: `#0f766e` / soft `#e3f3ef` (light) · `#2dd4bf` / soft `#133531`
  (dark)
- **A (Agentic)**: `#0369a1` / soft `#e0f2fe` (light) · `#38bdf8` / soft `#112c3e`
  (dark)
- **S (Software)**: `#15803d` / soft `#e6f6ec` (light) · `#4ade80` / soft `#133222`
  (dark)
- **E (Engineering)**: `#b45309` / soft `#fff2dc` (light) · `#f6ad55` / soft `#382817`
  (dark)
- **Blueprint dot grid**: `rgba(23, 32, 28, 0.055)` (light) ·
  `rgba(238, 245, 239, 0.055)` (dark)

#### Sub-pixel connector alignment across all desktop widths

- Scope paragraph typography with `.md-typeset .sase-home .sase-acronym__desc` (and
  equivalent eyebrow/pronunciation selectors) so it wins over the existing
  `.md-typeset .sase-home p` rule. Explicitly reset paragraph margins and `<dfn>`
  italics. Let the header wrap at narrow widths, including the optional pronunciation
  cue.
- Override Material's `<figure>` defaults on `.md-typeset .sase-acronym` with
  `display: block; width: 100%; max-width: 100%; margin: 0; text-align: left;`.
- Top `.sase-acronym__monogram` occupies a centered `width: 28%` 4-column CSS Grid
  (`36%` to `64%`), placing the horizontal centers of `S`, `A`, `S`, `E` at exact
  percentages **39.5%, 46.5%, 53.5%, 60.5%** (`x = 395, 465, 535, 605` in
  `viewBox="0 0 1000 52"`). Size the keycaps with `clamp(2.15rem, 3.3vw, 2.7rem)` so
  they keep generous breathing room from `961px` up to ultrawide displays without ever
  touching.
- Bottom `.sase-acronym__pillars` uses
  `grid-template-columns: repeat(4, minmax(0, 1fr))` with **zero grid `gap`** and
  symmetric cell padding (`padding: 0 0.38rem` on every `.sase-acronym__item`). This
  guarantees the four card centers sit at exact percentages **12.5%, 37.5%, 62.5%,
  87.5%** (`x = 125, 375, 625, 875`) regardless of container width.
- The `.sase-acronym__bus` `<svg>` uses `preserveAspectRatio="none"` solely for the four
  stepped non-crossing orthogonal `<path>` traces, with
  `vector-effect: non-scaling-stroke` so strokes stay a crisp `1.75px` at every viewport
  width. Circular connector pins are rendered via CSS `::after` (bottom of each
  `.sase-acronym__key`) and `::before` (top center of each `.sase-acronym__card`) so
  circular pins never distort horizontally. Set the bus to
  `display: block; width: 100%; height: 52px;` with no border or padding, and set each
  path's `fill: none` and pillar-colored stroke explicitly. Monogram, bus, and pillar
  grid must share the same containing width and horizontal origin.
- Add a 2px top accent hairline via `.sase-acronym::before`
  (`linear-gradient(90deg, ...)` across the four pillar accents) and subtle drafting-dot
  canvas via `radial-gradient`.

#### Pure-CSS `:has()` cross-highlighting (zero JS)

Inside `@media screen and (hover: hover)` (using `:has()` as elsewhere in `extra.css`):

- Hovering any `.sase-acronym__key--N` or `.sase-acronym__item--N` gently dims the other
  three SVG rails (`stroke-opacity: 0.16`), brightens rail `N`
  (`stroke-opacity: 1; stroke-width: 2.4`), gives monogram keycap `N` a soft tinted
  background, and highlights card `N`'s border and surface tint. Keep keycaps and
  connector pins stationary so the highlighted trace stays physically connected at both
  ends.
- Provide standard fallback borders ahead of `color-mix(...)` rules for graceful
  degradation.
- Disable transitions under `@media (prefers-reduced-motion: reduce)`.
- Static state (without hover, on touchscreens, or in print) remains 100% legible and
  complete.

#### Responsive breakpoints

Use screen-qualified media queries, matching `extra.css`, so tablet/mobile rules cannot
override the PDF layout. The pixel equivalents below assume the default browser font;
the `em` breakpoints must continue to work when readers enlarge text.

- **Desktop (`> 60em` / `> 960px`)**: Full monogram bar + stepped SVG fan-out bus + 4
  pillars.
- **Tablet (`<= 60em`)**: Hide `.sase-acronym__monogram`, `.sase-acronym__bus`, and
  `.sase-acronym__card::before`; switch `.sase-acronym__pillars` to a 2×2 grid
  (`gap: 0.75rem`) and reveal each card's inline monospace `.sase-acronym__badge`
  (`[S]`, `[A]`, `[S]`, `[E]`) beside the expanded word.
- **Mobile (`<= 34em`)**: Switch `.sase-acronym__pillars` to a 1-column vertical spine
  (`gap: 0.65rem`) with a continuous 1.5px vertical gradient rail
  (`.sase-acronym__pillars::before`) aligned dead-center behind the 4 left-column `[S]`
  → `[A]` → `[S]` → `[E]` badges
  (`left: calc(0.9rem + 2px + 1.075rem); transform: translateX(-50%);`), giving a clear
  vertical reading of **S-A-S-E** at full readable font size. Derive this offset from
  shared padding, border, and badge-size variables rather than an independent magic
  number; account for the item's padding too, or reset it to zero on mobile.

### 4. Print / Handbook PDF Overrides (`docs/stylesheets/pdf.css`)

Because `mkdocs-pdf.yml` includes `docs/index.md` at US Letter printable width (`7.14in`
≈ `685px`), add dedicated print rules in `docs/stylesheets/pdf.css`:

- `.md-typeset .sase-acronym`:
  `border-radius: 0; background: #f7f8f5 !important; break-inside: avoid; page-break-inside: avoid;`
  so the visualization stays whole on one page without Chromium PDF rounded-corner
  Bezier bloat.
- `.md-typeset .sase-acronym::before`: flat `background: var(--sase-pdf-accent);`.
- Hide `.sase-acronym__monogram`, `.sase-acronym__bus`, and
  `.sase-acronym__card::before`.
- Explicitly hide `.sase-acronym__pillars::before` and reset item padding in print. Use
  `grid-template-columns: repeat(2, minmax(0, 1fr))` regardless of the screen viewport.
  Reset the acronym's text and accent variables to print-safe dark inks and light
  surfaces, including when the page's theme attribute is `slate`. Use selectors at least
  as specific as the screen typography rules; loading `pdf.css` last alone is
  insufficient.
- Render `.sase-acronym__pillars` as a compact 2×2 grid (`gap: 0.45rem`) with square
  `.sase-acronym__card`
  (`border-radius: 0; box-shadow: none !important; padding: 0.65rem 0.75rem`) and square
  `.sase-acronym__badge`
  (`display: inline-flex !important; border-radius: 0; width: 1.6rem; height: 1.6rem`),
  keeping typography crisp (`10.5pt` word, `8.8pt` desc) and compact so the PDF handbook
  stays well under the 22 MiB ceiling.

### 5. Exclude Markup from Prose Word Counting in `tools/check_docs`

`tools/check_docs` enforces a hard 400-word cap on `docs/index.md`, but `count_words()`
currently applies `WORD_RE = re.compile(r"\S+")` to raw Markdown without stripping
HTML/SVG tags. On the existing `docs/index.md`, HTML markup alone consumes 119 of 353
tokens (the `<video ... aria-label="...">` tag alone is 26 "words"), leaving only 47 raw
tokens of headroom even though stripping tags gives about 234 words. With the acronym
visualization, the estimate is about 287 words (well under 400), while raw HTML/SVG
attributes push the unstripped token count over 600. These are source-text estimates,
not a complete browser visibility calculation; remeasure the formatted implementation
with the checker.

Update `tools/check_docs`:

- After the existing frontmatter/generated-block/fence/comment exclusions, strip actual
  HTML/SVG start, end, and self-closing tags, including multiline attributes. Match
  quoted attribute values as units so `<span title="a > b and c">Visible text</span>`
  counts as two words and attribute fragments never leak into prose. Require a valid
  tag-name boundary so Markdown autolinks (`<https://sase.sh/>`, `<user@example.com>`)
  stay intact.
- Preserve Markdown inline-code spans before tag stripping and restore them afterward,
  including spans delimited by multiple backticks: literal HTML examples are
  reader-facing text and retain the checker's existing whitespace-token counting.
- Preserve word boundaries deliberately: remove inline tags without injecting whitespace
  (`<span>S</span>tructured` is one word); substitute whitespace for block/line-break
  tags (`<p>One</p><p>Two</p>` and `One<br>Two` are two). Use an explicit set of
  structural tags with a small substitution helper. Keep this a source-text budget
  heuristic; do not add browser rendering, CSS visibility analysis, or a new dependency.
- Update the module docstring and `count_words()` docstring in `tools/check_docs`, plus
  the single word-counting sentence in `docs/contribute/writing-docs.md`.
- Add focused unit tests in `tests/test_check_docs_tool.py` for HTML/SVG attributes and
  self-closing/multiline tags, quoted `>` characters, the split-initial and
  block-boundary examples above, preserved inline-code examples and URL/email autolinks,
  and unchanged frontmatter/fenced-code/comment/generated-block exclusions. Check that a
  401-word HTML-wrapped homepage still fails the 400-word cap, so stripping markup
  cannot hide prose.

Note: `docs/_meta/budgets.yml` currently has `ceilings: {}`, so no ceiling metadata
update is needed. Run the existing contract tests and docs lint to check the shared
counter.

## Files to Modify

1. `docs/index.md` — add the `.sase-acronym-band` visualization after `.sase-hero`, and
   update `.sase-kicker` per the `hero_kicker` decision.
2. `docs/stylesheets/extra.css` — add light/dark acronym CSS custom properties, hero
   margin tightening, optional kicker styles, blueprint canvas, desktop monogram + SVG
   fan-out bus, pure-CSS `:has()` cross-highlighting, tablet 2×2 grid, mobile vertical
   spine, and `prefers-reduced-motion` guard.
3. `docs/stylesheets/pdf.css` — add print-optimized 2×2 `.sase-acronym` rules for the
   handbook PDF.
4. `tools/check_docs` — strip HTML/SVG markup tags in `count_words()` and update its
   docstrings.
5. `tests/test_check_docs_tool.py` — add unit tests for HTML/SVG tag stripping and
   autolink preservation in `count_words()`.
6. `docs/contribute/writing-docs.md` — update the word-counting note to include HTML
   tags.

## Verification Plan

1. **Formatting & contract checks**:
   - Run `just fix` (ensuring Prettier formats `docs/index.md` cleanly and leaves no
     drift). Inspect the rendered words after formatting: each
     `.sase-acronym__word.textContent` must equal its complete word, without an inserted
     space between initial and suffix.
   - Run `just docs-lint` and confirm `docs/index.md` passes well under the 400-word
     prose cap.
   - Run
     `.venv/bin/pytest tests/test_check_docs_tool.py tests/test_docs_heading_anchors.py tests/test_docs_pdf_tools.py tests/test_docs_deploy_artifact.py tests/test_docs_urls.py`.
2. **Site build, URL contract, PDF handbook, and deploy artifact checks**:
   - Run `just docs-check` (strict MkDocs build + `tools/check_docs_urls site` + blog
     fixture check).
   - Run `just docs-pdf-check` (builds and validates `site/downloads/sase-handbook.pdf`
     including `tools/validate_docs_pdf` sentinels, heading numbering, and size budget).
   - Run `just docs-deploy-artifact-check`.
3. **Visual & alignment inspection (Playwright against the built `site/index.html`)**:
   - Verify desktop (`1440×1100` and `965×900`) in both light (`default`) and dark
     (`slate`) modes: normalize monogram key centers into the bus's 1000-unit viewBox
     and compare with `[395, 465, 535, 605]`; compare pillar centers with
     `[125, 375, 625, 875]`. For a target `x`, the expected screen position is
     `bus.left + bus.width * x / 1000`; allow at most 1 CSS pixel of rounding error.
     Confirm positive gap between monogram keycaps at `965px` and continuous pin-to-rail
     joins in both static and hover states.
   - With `hero_kicker = expand`, inspect the kicker at `1280×800`, `965×900`, and
     mobile widths, checking computed typography and clean wrapping within the hero copy
     column.
   - Verify pure-CSS hover state on desktop dark and light modes (matching keycap, rail,
     and card illuminate while non-hovered rails dim).
   - Verify tablet (`768×1024`) 2×2 grid and mobile (`390×844` and `320×800`) vertical
     spine alignment, including an enlarged-text/reflow pass and both breakpoint
     boundaries. Check document overflow and the text/card bounds inside `.sase-home`:
     its existing `overflow-x: clip` can conceal content even when document scroll width
     looks correct.
   - Inspect the accessibility tree: the named section exposes four list items in order
     with complete words and glosses, and decorative initials/SVG are absent. Confirm no
     extra keyboard stops and all text remains available with JavaScript disabled and
     with reduced motion enabled. Check text contrast in both themes, including small
     pronunciation/description text; color and hover must never carry exclusive meaning.
   - Visually inspect the generated homepage page(s) in
     `site/downloads/sase-handbook.pdf` to verify clean print typography and no awkward
     page splits. Also emulate print with `pdf.css` loaded and `slate` selected to catch
     inherited light-on-light text. Extract the homepage PDF text to confirm the four
     words remain intact; the existing full-PDF expansion sentinel can pass from the
     cover alone and does not prove the new band works.
4. **Standard project verification gate**:
   - Run `sase tool run check` (per `decisions:guarded-recipes` and
     `decisions:check-full-is-explicit`) and confirm green exit before completion.
