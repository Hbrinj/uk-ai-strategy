# Redesign Slides — Building AI Into the Workplace

## Research
_Last updated by: researcher | 2026-04-28_

### Summary
Investigated the redesign of the existing 16-slide deck "Building AI Into the Workplace" to conform to the project's new `design-language.md`. Inputs reviewed: `design-language.md` (tokens, type scale, spacing, layout grid, do/don'ts), `slide-deck.md` (canonical content for all 16 slides plus a global Source Reference List), `content.md` (informal earlier brief — fully superseded by `slide-deck.md`), `index.html` (root redirect to standalone HTML), the GitHub Pages deploy workflow (`/.github/workflows/deploy-pages.yml`), and the prior task brief `tasks/github-pages-deploy.md`. The current shipped artifact is `buildingAiIntoTheWorkplaceStandalone.html` (224 KB, treated as opaque to be replaced/superseded). The deck must be a self-contained static HTML file rendered at 1920×1080 with an 80px safe area, typographic-only (no pixel art on slides), warm-dark palette, served via GitHub Pages from the repo root. Several decisions remain open and are listed under Unknowns — the planner should resolve them with the user before implementation.

### Findings

#### Slide inventory (canonical from `slide-deck.md`)
The deck has **16 numbered slides plus 1 appendix** (Full Source Reference List). The appendix is not numbered as a slide but is content the planner must decide whether to render as slide(s) or omit/print-only.

| # | Slide | Content type | Special layout needs |
|---|-------|--------------|----------------------|
| 1 | Title Slide — "Building AI Into the Workplace" / subtitle | **Title slide** | Centred display-xl title + display subtitle; no body copy |
| 2 | The Mission: Three Pillars | Title + key message + 3 bold bullets with descriptions | Could render as 3-column "card" grid or 3 stacked rows |
| 3 | The Junior Hiring Collapse | Title + key message + 5 bullets w/ inline stats + source line | Heavy stat emphasis — pull-out numbers worth styling |
| 4 | The Hollowed Career Ladder | Title + key message + 1 italic pull-quote + 3 bullets + sources | Pull-quote treatment |
| 5 | The AI Productivity Paradox | Title + key message + 4 bullets w/ stats + sources | Stat-heavy bullets |
| 6 | The Burnout Crisis | Title + key message + 5 bullets + italic pull-quote + sources | Pull-quote treatment + bold inline stats |
| 7 | Cautionary Tale: Klarna | Title + key message + 5 bullets including italic CEO quote + sources | Pull-quote treatment |
| 8 | Section Header: The How | **Section divider** — large statement + italic subline | Hero/section-break layout, no bullets |
| 9 | Tool Access & Adoption with Intentional Metrics | Title + key message + 5 bullets + source | Standard bullet layout |
| 10 | Training: Understanding Limitations | Title + key message + 5 bullets + sources | Pull-quote + stat |
| 11 | Frameworks and Mental Models | Title + key message + 5 bullets + sources | Standard |
| 12 | Curated Tool Library | Title + key message + 5 bullets + source | Standard |
| 13 | Hiring & Training the Next Generation | Title + key message + bullets including a **nested 3-item sub-list** (apprenticeship reference models) + sources | **Nested list** — only slide with sub-bullets |
| 14 | Intentional WIP Limits | Title + key message + 5 bullets + sources | Stat-heavy |
| 15 | Human in the Loop as Cultural Default | Title + key message + 5 bullets + sources | Standard |
| 16 | Summary & Call to Action | Title + key message + **3-row 2-col table** + bulleted next-steps list | **TABLE LAYOUT** (Pillar | Anchoring Stat) — most complex slide |
| App | Full Source Reference List | 22-row 2-col table (Source | URL) | Reference-only — see Unknowns |

Every content slide (3–7, 9–16) has both a "Key message" line (one-sentence summary) and a "Source(s)" line (citation). Plus structured speaker notes for every slide.

#### Design-language → slide mapping (proposed token assignments)

- **Page background**: `bg-base` (#151210) for all slides.
- **Slide title** (slides 1, 2–7, 9–16): `display-xl` 72/700 in Space Grotesk, colour `text-primary`. Title 1 (cover) may use `display-xl` for line 1 and `display` (56/700) italic for the subtitle.
- **Section header (Slide 8)**: hero treatment — `display-xl` for "Our Strategy: Six Initiatives", `display` italic in `text-secondary` for the subline.
- **Key message line** (one-sentence summary under titles): `heading-2` 32/600, colour `text-primary`. Stands as the slide's primary statement (consistent with do-rule #4: "one statement plus one supporting visual per slide"). [uncertain — could alternatively be `heading-3`; planner to confirm visual hierarchy]
- **Body bullets**: `body` 16/400 Inter, `text-primary`. Bullet markers in `accent-coral`. With 4–5 bullets per slide and the 1920×1080 canvas, body could comfortably scale up to `heading-3` 24/600 — see Unknown #2. [uncertain]
- **Sub-bullets (Slide 13 only)**: `body-small` 14/400, indent `space-5`, marker in `text-secondary`.
- **Inline stats / emphasis** ("**73% YoY**", "**67% drop**"): `font-weight: 700` and colour `accent-coral` to function as the single focal accent per visual line (still respects do-rule #1 — coral remains the focal accent). Alternative: bold `text-primary` only, reserve coral for one stat per slide. [uncertain — see Unknown #3]
- **Pull-quotes** (Slides 4, 6, 7, 10): `heading-3` italic, `text-primary`, with a left border 4px `accent-coral` and `space-5` left padding. Treats them as `card`-derived emphasis without using the `card` background, satisfying don't-rule #5 (no shadows/glows for depth).
- **Source citation line(s)**: `caption` 12/400 in `text-secondary`. Place at bottom of safe area. Use a `divider` (`border-muted`, 1px) to separate body from sources.
- **"Speaker notes:"**: should NOT appear on the rendered slide. They are presenter-only. Recommended treatment: render as `<aside class="speaker-notes">` per slide, hidden from the slide canvas (CSS `display:none`) but **printable** (`@media print { display: block; }`) and toggleable via a "presenter view" key (e.g., `S` to show). See Unknown #4.
- **Tables (Slide 16, optional appendix)**:
  - Header row: `label` 11/600 uppercase, `text-secondary`, with bottom border 1px `border-muted`.
  - Body cells: `body` 16/400 (or `heading-3` if scaled — Unknown #2), `text-primary`. Pillar names bold.
  - Row separators: 1px `border-muted`.
  - Cell padding: `space-4` vertical, `space-5` horizontal.
  - No background fills on rows (don't-rule #5).
- **Cards (alt for Slide 2's three pillars)**: standard `card` token — `bg-elevated` background, 1px `border-muted`, 8px radius, `space-5` padding. 3 cards in a row across the content zone. [planner to choose: stacked bullets vs. cards]

#### Layout grid mapping (per design-language §6)
- Canvas: **1920 × 1080**, fixed aspect ratio.
- Safe area: **80px inset all sides** → content rectangle **1760 × 920**, top-left at (80, 80).
- Title zone: top **30%** of the safe area = top **276 px** (from y=80 to y=356). Title text baselined within this zone.
- Margin between title and content: **`space-7` = 48px**.
- Content zone: remaining 70% of safe area below title + margin (~592 px tall, from ~y=404 to y=996).
- Footer/source line lives inside the content zone (bottom of safe area), separated from body by a `divider`.
- Rule: **one idea per slide. No sub-grids.** Slide 13's nested list is the single exception — flag for planner.

#### Pixel accent system constraint (design-language §7)
> "On slide decks (slides stay typographic-only)" — pixel accents are **explicitly forbidden** on slide decks. The planner must NOT introduce any pixel-art motifs (corner marks, dividers, icons) into the slide deck. All decoration must come from typography, colour tokens, whitespace, and the `divider` rule. Even decorative coral/burgundy chips are fine, but no 8x8 pixel art.

#### Format & deployment constraints
- Deck is delivered as a **single static HTML file** served by GitHub Pages from the repo root. Workflow at `.github/workflows/deploy-pages.yml` deploys `path: '.'` on push to `main` (publishes everything in repo root).
- Filename of the existing artifact: `buildingAiIntoTheWorkplaceStandalone.html`. `index.html` is a meta-refresh redirect pointing at it.
- Two filename strategies (planner choice):
  - (a) **Replace in place**: overwrite `buildingAiIntoTheWorkplaceStandalone.html`. No change to `index.html` redirect; existing direct links keep working.
  - (b) **Side-by-side**: write a new file (e.g., `buildingAiIntoTheWorkplace.html` or `presentation.html`) and update `index.html` redirect target. Cleaner naming but requires the redirect edit and breaks any external links to the old filename.
  - Recommendation [uncertain]: **(a) Replace in place** — keeps the deploy + redirect workflow untouched and is the least risky for an in-progress public site. Confirm with user before implementing.
- **Self-contained**: no external CDN dependencies for runtime. Inline all CSS and JS. Two font-loading options:
  - **Google Fonts (CDN)**: `https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@600;700&family=Inter:wght@400;500;600;700&display=swap`. Smallest file, but requires network at view time and adds an external dependency.
  - **Self-host (woff2 inline as base64 or embedded under `fonts/`)**: fully offline-capable, ~150–300 KB added to the HTML. Safer for offline presenting. Licences: both fonts are SIL OFL — redistribution allowed.
  - Recommendation [uncertain]: **self-host woff2** for two-weight subsets of each font (Space Grotesk 600/700, Inter 400/600) referenced via local `@font-face`. Inlining as base64 keeps the deck a single file at the cost of ~150 KB. Confirm with user.
- The deck must work as a single artifact when downloaded — no broken relative paths.

#### Navigation / interaction model (no spec from user — common conventions)
Common deck-on-the-web conventions, none required by the design language:
- **Arrow Right / Page Down / Space**: next slide.
- **Arrow Left / Page Up / Shift+Space**: previous slide.
- **Home / End**: jump to first/last.
- **F**: toggle fullscreen (Fullscreen API).
- **Esc**: exit fullscreen / overview.
- **S**: toggle speaker notes overlay (if implemented).
- **O / Esc**: optional overview/grid mode.
- **Number + Enter**: jump to slide N.
- **URL hash**: `#/3` deep-links to slide 3 (good for sharing).
- **Touch**: swipe left/right for next/previous (mobile/tablet).

These are standard for libraries like Reveal.js / Spectacle / Impress.js. The design language does not mandate any. Planner should pick the minimum set; an arrow-key + space navigation with hash deep-links is the lowest-effort robust default.

#### Architecture / library choice (planner decision)
- **Hand-rolled HTML/CSS/JS**: full control of the design language, smallest payload, no third-party styling to fight. Slide layout via CSS (`scale()` + `aspect-ratio: 16/9` to fit any viewport). All 16 slides as `<section>` elements; JS toggles a single `.is-active` class.
- **Reveal.js / Spectacle**: gives navigation/print/PDF for free, but bundles its own theming layer that fights bespoke design tokens. Larger payload.
- Recommendation [uncertain]: **hand-rolled**, given (i) only 16 static slides, (ii) tight design tokens, (iii) the project values one-self-contained-file delivery, and (iv) the existing artifact is already a hand-rolled standalone HTML.

#### Responsive / fit-to-viewport approach
The 1920×1080 canvas is the design target, but the deck will be presented on screens of varying sizes. Standard approach:
- Render each slide at fixed 1920×1080 dimensions in CSS.
- Apply a CSS `transform: scale(min(vw/1920, vh/1080))` (computed in JS on resize) to fit the viewport while preserving aspect ratio and design pixel sizes.
- Letterbox with `bg-base` so off-canvas area visually disappears.

#### Print / PDF export
GitHub Pages-served HTML decks are commonly exported to PDF for distribution. Recommend a `@media print` block that lays out one slide per page (CSS `@page { size: 1920px 1080px landscape }` or A4 landscape with appropriate scaling). [uncertain — confirm if PDF export is a requirement]

### Constraints & Risks

1. **WCAG AA contrast** (do-rule #5). `text-primary` (#F5F0EB) on `bg-base` (#151210) is ~14.5:1 — passes AAA easily. `text-secondary` (#9A9998) on `bg-base` is ~5.9:1 — passes AA for normal text but is borderline. Source citation lines and table headers use `text-secondary` and small sizes (`caption` 12px, `label` 11px); 12px is below WCAG's 14pt/18pt large-text threshold so the ratio must clear AA for normal text — **5.9:1 just clears**. **Risk**: if any source line drops to anything dimmer than `text-secondary`, contrast fails. Planner must not introduce a third grey.
2. **`accent-coral` (#DC5040) on `bg-base` (#151210)** ~4.8:1 — clears AA for normal text but only just. Burgundy on dark bg fails AA — never use `accent-burgundy` for text, only as hover/border. Planner should specify coral text usage carefully.
3. **Slide 16 table** has the highest information density on a single slide. Three rows × two columns of long-form text in the content zone (~592 px tall) competes with the 4-bullet "Next steps" list below. Risk of breaking do-rule #4 ("one statement plus one supporting visual per slide"). Two mitigations:
   - Split Slide 16 into two slides (16a: pillar table; 16b: next steps + closing). Confirm with user.
   - Keep as one slide but treat the table as the "supporting visual" and shrink/move next-steps to a footer-style strip. [uncertain]
4. **Slide 13 nested list** is the only sub-grid in the deck. Design language §6 says "no sub-grids." Mitigation: render the apprenticeship reference models inline (e.g., as a single bullet "Reference models: US DoL AI apprenticeship (Apr 2026); Accenture Level 6 AI Engineer Apprenticeship; AI Singapore AIAP") rather than as a nested list. Confirm intent with user — the original markdown clearly conveys three distinct examples.
5. **Inline bold stats and italics** in bullets (e.g., "**73% YoY**", "*'Why hire a junior...'*") need consistent treatment. Risk of inconsistent styling between slides if not codified upfront. Planner should specify exact rendering rules for `<strong>` and `<em>` inside bullets (recommendation: `<strong>` = `font-weight: 700`, `<em>` = italic + `text-secondary`).
6. **Speaker notes are long** (3–6 sentences each) and contain extra evidence not on the slide (e.g., the NBER 19%/20% perception-gap stat appears only in Slide 5 speaker notes). Hiding them entirely loses presentation value. Recommendation to expose via presenter view (key `S`) or `?notes` URL parameter.
7. **`accent-coral` overuse risk** (do-rule #1: "exactly one focal action per viewport"). With multiple bold stats per slide, "focal action" must be re-interpreted for slides — coral becomes a pattern of stat-emphasis rather than a single CTA. Planner should explicitly relax/redefine the rule for slide context, or pick a single coral stat per slide and use `text-primary` bold for the rest. [uncertain]
8. **Don't-rule #3** ("no cool-toned colors"): the deck must not introduce any blue/teal/purple — including link styling, syntax highlighting, status callouts. All citations and sources stay in `text-secondary`/coral.
9. **Don't-rule #5** (no shadows/glows/outer borders for depth): all elevation comes from `bg-base` ↔ `bg-elevated` swaps. Pull-quotes use a left coral border (per `divider`/border-muted convention) — within spirit of the rule.
10. **Section header (Slide 8)** has no "Key message" or bullets — must not look broken or empty. Use the hero zoning per design-language §6 (centred display + italic subline) and `space-9` (96px) vertical padding.
11. **Title slide (Slide 1)** likewise has no body — use `bg-base`, centred display-xl + display italic subtitle, full safe-area composition.
12. **Page is publicly accessible** (per `tasks/github-pages-deploy.md`). All design choices ship publicly — no private branding.
13. **Single static HTML file** must remain ≤ a sensible size. Current standalone is 225 KB (probably image-free). Adding self-hosted woff2 fonts brings it to ~400 KB. Comfortably under the 1 GB Pages limit.
14. **Existing artifact** (`buildingAiIntoTheWorkplaceStandalone.html`) is to be replaced — researcher did NOT inspect its internals (per brief). Planner should decide whether to git-blame/preserve any logic from it or fully rewrite. Recommendation: full rewrite — design language is new, so there's likely little reusable structure.
15. **Title vs. heading-1 split**: design-language §3 lists `display-xl` 72px as "Hero headlines, slide titles" and `heading-1` 40px as "Page titles". The title zone (276 px tall) can hold a 72px display-xl with line-height 1.05 (~76 px) plus a subline — works. But if a title is two lines (e.g., Slide 4 "The Hollowed Career Ladder" is fine; some titles like Slide 9 "Tool Access & Adoption with Intentional Metrics" may wrap to two lines at 72px) the title zone could overflow. Recommendation: enforce one-line titles by allowing planner to step down to `display` (56px) on titles wider than ~30 chars, or shorten titles where possible. [uncertain]

### Unknowns

1. **Filename strategy**: replace `buildingAiIntoTheWorkplaceStandalone.html` in place, or write a new file and update the `index.html` redirect? (See Findings — Format & deployment.)
2. **Body type scale on slides**: `body` (16px) is ergonomically right for screen reading, but a 1920×1080 deck viewed across a room often needs 24–28px minimum. Should body bullets render at `body` (16) or `heading-3` (24) — or a custom intermediate size? This decision propagates everywhere.
3. **Coral stat highlighting**: every slide has multiple bold stats. Should coral apply to all of them (consistent emphasis pattern) or only one "anchor stat" per slide (strict reading of do-rule #1)?
4. **Speaker notes treatment**: hide entirely, render as `<aside>` toggleable via key `S` (presenter view), or print-only via `@media print`? (Researcher's recommendation: presenter view keystroke + print-visible — confirm.)
5. **Slide 16 split**: keep table + next-steps on one slide, or split into 16a (pillar table) and 16b (next steps + closing CTA)?
6. **Slide 13 nested list**: render as nested sub-bullets (one allowed exception to "no sub-grids"), or inline the 3 apprenticeship examples as a single bullet?
7. **Appendix (Full Source Reference List, 22 rows)**: render as a final slide (will be visually dense at 1920×1080), as a separate scrollable section after the deck, as a downloadable PDF/MD link, or omit from the slide deck entirely (only present in source markdown)?
8. **Font delivery**: Google Fonts CDN (smaller) vs. self-hosted woff2 inlined as base64 (offline-capable, single file). Default recommendation: self-host.
9. **Library vs. hand-rolled**: confirm hand-rolled HTML/CSS/JS is acceptable vs. introducing Reveal.js / Spectacle.
10. **Navigation set**: which keyboard / touch / hash behaviours are required? Recommended minimum: arrow keys + space + URL hash deep-link + fullscreen via `F`.
11. **Print/PDF export**: is a print-friendly layout required (e.g., one slide per A4-landscape page)? Affects CSS scope.
12. **Slide-2 layout**: render Three Pillars as 3-column `card` grid (visually richer) or as 3 stacked bullets (simpler, matches other content slides)?
13. **Pull-quote styling**: confirm coral left-border is acceptable (researcher reading of `divider` token).
14. **Single coral CTA on Title and Section slides**: should the title slide carry an action affordance (e.g., "Press Space to start" in coral), or stay purely typographic? (Affects do-rule #1 interpretation.)
15. **Page transition between slides**: the design language §8 ("Motion") explicitly says "Website Only" — so motion rules apply to web pages, not the deck. Should slide transitions therefore be **none** (instant cuts), opacity-only fades (per §8 spirit), or a different model altogether? [uncertain — researcher recommends instant cuts to honour "slides are typographic" + design-language §8 scope.]
16. **Browser support target**: any IE/legacy targets, or modern evergreen browsers only (Chrome / Safari / Firefox / Edge)? Affects font-display, CSS variables, Fullscreen API usage.
17. **Title overflow handling**: when a title naturally wraps at 72px (e.g., Slide 9), should we (a) allow two-line titles by reducing line-height, (b) auto-shrink to `display` 56px, or (c) shorten the title text? Title shortening would touch canonical content, so user must approve.
18. **Brand / logo**: design language doesn't specify any project logo or organisational branding. Should the deck carry a logo lockup on the title and/or final slide?
19. **Footer / page numbers**: should slides show "3 / 16" page numbers and/or a tiny title in a corner? Common deck affordance, but not covered by design language.
20. **Accessibility deeper than contrast**: are screen-reader, keyboard-only, and reduced-motion (`prefers-reduced-motion`) requirements in scope?

### Sources

- `/Users/geekair/development/uk-ai-strategy/design-language.md` — design tokens, type scale, spacing, layout grid, pixel system, do/don't rules.
- `/Users/geekair/development/uk-ai-strategy/slide-deck.md` — canonical 16-slide content, speaker notes, source citations, appendix table.
- `/Users/geekair/development/uk-ai-strategy/content.md` — informal earlier brief; superseded by `slide-deck.md` (sanity-checked: same 3 pillars, same 6 initiatives, no contradicting content).
- `/Users/geekair/development/uk-ai-strategy/index.html` — root redirect to `buildingAiIntoTheWorkplaceStandalone.html`.
- `/Users/geekair/development/uk-ai-strategy/buildingAiIntoTheWorkplaceStandalone.html` — existing 225 KB standalone artifact (existence confirmed; bundled payload not inspected per brief).
- `/Users/geekair/development/uk-ai-strategy/.github/workflows/deploy-pages.yml` — Pages workflow; deploys `path: '.'` on push to `main`.
- `/Users/geekair/development/uk-ai-strategy/tasks/github-pages-deploy.md` — deployment context, redirect strategy, `.nojekyll` defensive measure, public-visibility note.
- WCAG 2.1 contrast guidance applied to design-language token combinations — ratios computed for `text-primary`, `text-secondary`, and `accent-coral` against `bg-base` [uncertain — manually computed by researcher, not pulled from a tool].
- Standard slide-deck navigation conventions (Reveal.js / Spectacle defaults) cited as reference [uncertain — based on common practice, not a specific spec doc].

## Plan
_Last updated by: planner | 2026-04-28_

### Objective
Build a single self-contained `presentation.html` that re-renders all 16 source slides (with Slide 16 split into 16a/16b → 17 slides total) according to `design-language.md`, served at the repo root via the existing GitHub Pages workflow, and update `index.html` to redirect to the new file.

### Resolved Decisions

**Architectural impact: NONE.** Per `agents/architecture.md` rubric: this change adds one new static HTML file and edits one redirect line. No new modules, no new runtime dependencies, no DB or API surface, no auth/security boundary, no change to the deploy workflow, no cross-cutting layer added. Single self-contained artifact in the same Pages-served repo root. Step 2 therefore does NOT invoke the architecture agent.

All 15 unknowns surfaced by the researcher are resolved as follows (the user approved the recommended defaults for unknowns 2–15; unknown 1 was decided by the user to deviate from the researcher's "replace in place" recommendation):

1. **Filename strategy (Unknown #1)** — Write a NEW file at repo root: `presentation.html`. Update `index.html` redirect to point at it. Leave `buildingAiIntoTheWorkplaceStandalone.html` untouched (do NOT delete) so existing direct links keep working until the user later removes it.
2. **Body bullet size (Unknown #2)** — Scale body bullets to `heading-3` (24px / weight 600 / line-height 1.25) for across-the-room legibility. Stick with Inter for body. `body-small` (14px) is reserved exclusively for Slide 13's nested sub-bullets.
3. **Coral stat highlighting (Unknown #3)** — Every bold inline stat gets `accent-coral`. Coral is treated as an emphasis pattern on slides, not as a single CTA. Document this as the slide-context relaxation of design-language do-rule #1.
4. **Speaker notes (Unknown #4)** — Hidden on the slide canvas by default (`display: none`). Toggleable via `S` keystroke (presenter overlay above the slide). Always visible under each slide in `@media print`. Rendered as `<aside class="speaker-notes">` per `<section class="slide">`.
5. **Slide 16 split (Unknown #5)** — Split into Slide 16a (pillar table) and Slide 16b (next steps + closing). Renumber so total deck length is **17 slides**. Footer page numbers reflect "X / 17". The appendix is NOT a numbered slide.
6. **Slide 13 nested list (Unknown #6)** — Keep nested. Document this as the **single explicit exception** to design-language §6 "no sub-grids". Sub-bullets render at `body-small` (14px), indent `space-5`, marker in `text-secondary`.
7. **Appendix — 22-row Full Source Reference List (Unknown #7)** — **Print-only.** Render as `@media print` content after the final slide. On the deck canvas, add a small text link at the bottom of Slide 16b reading "Full source list available in printed handout" using `caption` size in `text-secondary`.
8. **Fonts (Unknown #8)** — Self-hosted woff2, **inlined as base64** inside `@font-face` rules in the single HTML file. Weights: Space Grotesk 600 + 700; Inter 400 + 600 + 700 (700 needed for inline `<strong>` stats). All under SIL OFL — redistribution is permitted. Document where developer obtains the source files: download the latin subsets from Google Fonts (or fonts.google.com → "Download family" → unzip → convert TTF → woff2 via `fonttools`/`woff2_compress`), then base64-encode and embed.
9. **Architecture (Unknown #9)** — Hand-rolled HTML/CSS/JS. No Reveal.js, no Spectacle, no build step.
10. **Navigation set (Unknown #10)** — Keyboard: `ArrowRight` / `Space` / `PageDown` → next; `ArrowLeft` / `Shift+Space` / `PageUp` → prev; `Home` → first; `End` → last; `F` → fullscreen toggle; `Esc` → exit fullscreen; `S` → toggle speaker-notes overlay; numeric digits buffered + `Enter` → jump to slide N. Touch: horizontal swipe (left → next, right → prev) with a ~40 px threshold. URL hash sync: `#/3` deep-links to slide 3; navigation updates the hash.
11. **Slide transitions (Unknown #15)** — Opacity-only fade ≤ 200 ms (`transition: opacity 180ms ease-out`). No `transform` / `translate` / `scale` transitions on slide change. Honours design-language §8 ("no layout property animations").
12. **Slide 2 Three Pillars (Unknown #12)** — 3-column `card` grid: each card uses `bg-elevated`, 1 px `border-muted`, 8 px radius, `space-5` padding. Three equal columns within the content zone, gutter `space-5`.
13. **Title slide CTA (Unknown #14)** — None. Purely typographic. No "Press Space to start" affordance.
14. **Footer (Unknown #19)** — Tiny page indicator bottom-right ("3 / 17"), `caption` (12 px) in `text-secondary`. No logo (Unknown #18 also resolved: no brand/logo lockup).
15. **Print / PDF export (Unknown #11)** — `@media print` block: one slide per landscape page via `@page { size: 1920px 1080px landscape; margin: 0; }`, `page-break-after: always` on every `.slide`. Speaker notes render under each slide on print. Full 22-row source-list appendix renders as the final printed pages.

Implicit decisions inherited from the research (no further user input needed):
- Title typography (Slide 1 / Section 8 / standard slides) follows the researcher's design-language → slide mapping (`display-xl` titles; `display` italic for cover subtitle and Section 8 subline).
- Pull-quote style: `heading-3` italic in `text-primary`, with a 4 px `accent-coral` left border and `space-5` left padding (Slides 4, 6, 7, 10).
- Inline emphasis rule: `<strong>` → `font-weight: 700`, colour `accent-coral`. `<em>` → italic, colour `text-secondary`.
- Browser support (Unknown #16): modern evergreen only — Chrome / Safari / Firefox / Edge (latest two majors). Free use of CSS custom properties, `:has()` not required, Fullscreen API standard form.
- Title overflow (Unknown #17): allow titles to wrap to two lines at `display-xl` 72 px line-height 1.05 — title zone is 276 px tall, comfortably accommodates two lines (~152 px). No auto-shrink and no canonical content edits.
- Reduced motion (Unknown #20): respect `@media (prefers-reduced-motion: reduce)` by setting transition durations to 0 ms. No deeper a11y scope beyond contrast (already AA-clear) and full keyboard navigability.

### Steps

1. **Scaffold `presentation.html` skeleton.**
   - Create `/Users/geekair/development/uk-ai-strategy/presentation.html`.
   - `<!DOCTYPE html>`, `<html lang="en">`, `<head>` with `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1">`, `<title>Building AI Into the Workplace</title>`, single inlined `<style>` block (populated in later steps), single inlined `<script>` block (populated in step 8) at end of `<body>`.
   - `<body>` contains a single `<div class="deck">` wrapper that holds 17 `<section class="slide">` siblings (one per slide), a `<div class="footer">` for the page indicator, and a `<div class="notes-overlay" hidden>` for the toggleable speaker-notes presenter view.
   - **Done when:** file loads in a browser, `<title>` is correct, no JS errors, blank styled page renders with `bg-base`.

2. **Embed `@font-face` rules with base64-inlined woff2.**
   - In the inlined `<style>`, declare four `@font-face` blocks: Space Grotesk 600, Space Grotesk 700, Inter 400, Inter 600, Inter 700 (five blocks total). Each uses `src: url(data:font/woff2;base64,…) format('woff2')`, `font-display: block` (acceptable here because deck is single-file local — flash-of-unstyled-text is undesirable on a presentation surface), and explicit `font-weight` / `font-style`.
   - Source the woff2 files: download Space Grotesk and Inter latin subsets from Google Fonts ("Download family"), use `fonttools` or `woff2_compress` to produce woff2 (skip if already woff2), then base64-encode (`base64 -w 0 file.woff2 > file.b64`).
   - **Done when:** opening the page with DevTools Network tab shows zero font requests; computed font-family on a `<strong>` is "Inter" weight 700.

3. **Define CSS custom properties (design tokens).**
   - On `:root`, declare every colour token from `design-language.md` §2 as a CSS variable (`--bg-base: #151210;` etc.).
   - Declare type-scale variables for `display-xl`, `display`, `heading-1`, `heading-2`, `heading-3`, `body`, `body-small`, `caption`, `label` (each as a font-size and a line-height variable).
   - Declare spacing variables `--space-1` through `--space-10` per §4.
   - Set `body { background: var(--bg-base); color: var(--text-primary); font-family: 'Inter', sans-serif; margin: 0; }`.
   - **Done when:** all 11 colour tokens, 9 type steps, and 10 spacing steps are CSS variables; `body` background renders `#151210`.

4. **Implement deck container — fixed 1920×1080 stage with fit-to-viewport scaling.**
   - `.deck` is positioned `fixed`/`absolute` centred in the viewport. Each `.slide` is `position: absolute; top: 0; left: 0; width: 1920px; height: 1080px; opacity: 0; pointer-events: none;`. The active slide gets `.is-active { opacity: 1; pointer-events: auto; }`.
   - JS computes `scale = Math.min(window.innerWidth / 1920, window.innerHeight / 1080)` and applies `transform: scale(${scale})` plus centring translate to `.deck`. Recalculate on `resize`.
   - Letterbox: `html, body { background: var(--bg-base); overflow: hidden; height: 100vh; }`.
   - **Done when:** in any viewport, exactly one slide fits with preserved aspect ratio, surrounding area is `bg-base`, and resizing the window re-fits without distortion.

5. **Implement slide layout primitives.**
   - `.slide` inner padding: 80 px on all sides (the safe area). Inside the safe area, vertical structure:
     - **Title zone**: `height: 276px` (top 30% of safe area), title text vertically anchored with `display-xl` 72/700.
     - **Gap**: `margin-top: 48px` (`space-7`) before content zone.
     - **Content zone**: remaining height (~592 px), holds key message + body + source line.
     - **Source line**: positioned at the bottom of the content zone, preceded by a 1 px `border-muted` `divider`. `caption` size in `text-secondary`.
     - **Footer page indicator**: absolutely positioned bottom-right of the slide canvas (inside safe area), `caption` size, `text-secondary`, format "N / 17".
   - **Done when:** an empty `.slide` template renders the title, content, source, and footer regions in their correct positions visually.

6. **Implement reusable component CSS.**
   - `.card`: `bg-elevated`, 1 px `border-muted`, 8 px radius, `space-5` padding.
   - `.divider`: 1 px tall, `border-muted` background, full width of content zone, used above source lines.
   - `.tag` / `.badge`: per design-language `tag/badge` pattern.
   - `.pull-quote`: `heading-3` italic, `text-primary`, `border-left: 4px solid var(--accent-coral)`, `padding-left: var(--space-5)`.
   - `.kv-table` (used by Slide 16a and the print-only appendix): header row `label` 11/600 uppercase `text-secondary` with bottom 1 px `border-muted`; body cells `heading-3` 24/600 `text-primary` (Pillar column bold); 1 px `border-muted` row separators; cell padding `space-4` vertical / `space-5` horizontal.
   - `.bullet-list`: list items at `heading-3` (24 px / weight 400 if pure body, 600 elsewhere — see note below); marker `accent-coral`. Bullet markers implemented via `::marker` or a custom pseudo-element so colour can be overridden independently of text.
     - Note on weight: in this deck "body bullets" are scaled up to `heading-3` *size* (24 px) but retain *weight 400* (Inter Regular) for prose readability — only `<strong>` stats and key-message lines use weight 600/700.
   - `.sub-bullet-list` (Slide 13 only): `body-small` 14 px, indent `space-5`, marker `text-secondary`.
   - `.key-message`: `heading-2` 32/600 `text-primary`, sits between title and bullets, separated by `space-5` above and below.
   - `<strong>` inside slide content: `font-weight: 700`, `color: var(--accent-coral)`.
   - `<em>` inside slide content: `font-style: italic`, `color: var(--text-secondary)`.
   - **Done when:** each component renders in isolation matching the token definitions above.

7. **Author the 17 slides as `<section class="slide">` elements.**
   - Source content verbatim from `slide-deck.md`. Each slide structure:
     ```html
     <section class="slide" data-slide="3">
       <h1 class="slide-title">…</h1>
       <p class="key-message">…</p>
       <ul class="bullet-list">…</ul>
       <div class="divider"></div>
       <p class="source">Source(s): …</p>
       <span class="page-indicator">3 / 17</span>
       <aside class="speaker-notes">…</aside>
     </section>
     ```
   - Per-slide variants:
     - **Slide 1 (Title)**: no key-message / bullets / source / divider. Hero composition: centred `display-xl` title + `display` italic subtitle. No CTA. Page indicator omitted.
     - **Slide 2 (Three Pillars)**: replace `.bullet-list` with a `<div class="pillar-grid">` containing three `.card` elements (one per pillar). Each card: pillar name as `heading-3` 600, description as `body` 16/400 in `text-secondary`. Grid: `display: grid; grid-template-columns: repeat(3, 1fr); gap: var(--space-5);`.
     - **Slides 4, 6, 7, 10**: include a `<blockquote class="pull-quote">…</blockquote>` element rendered above or alongside the bullets per the source markdown's order.
     - **Slide 8 (Section divider)**: no key-message / bullets / source. Hero layout: centred `display-xl` "Our Strategy: Six Initiatives" with a `display` italic subline below. Page indicator still present.
     - **Slide 13**: nested list — top-level bullets are normal `.bullet-list` items; the apprenticeship reference models render as a `<ul class="sub-bullet-list">` nested inside one `<li>`.
     - **Slide 16a (Pillar Table)**: title + key-message + `.kv-table` (3 rows × 2 cols: Pillar | Anchoring Stat) + source line.
     - **Slide 16b (Next Steps + Closing)**: title + key-message + `.bullet-list` of next steps + closing line + the small "Full source list available in printed handout" `caption` text near the bottom (above source line).
   - Speaker notes for every slide copied verbatim from `slide-deck.md` into `<aside class="speaker-notes">`.
   - **Done when:** all 17 slides exist with correct content, key messages, bullets, sources, and speaker notes; clicking through them with `ArrowRight` shows them in `slide-deck.md` order; Slide 16 is split into 16a / 16b; `data-slide` indices run 1–17.

8. **Implement navigation JavaScript.**
   - Single inlined `<script>` at end of `<body>`. State: `currentIndex` (1-based int) backed by URL hash.
   - On load: parse `location.hash` (`#/N`), default to 1, call `goTo(N)`. Apply `.is-active` to `.slide[data-slide="N"]`.
   - `goTo(n)` clamps `n` to `[1, 17]`, removes `.is-active` from current, adds it to target, updates `location.hash` to `#/n`, updates the global page indicator if used (or per-slide indicators are static text — preferred).
   - Keyboard handler on `window`: maps the keys listed in Resolved Decision #10. Numeric jump: maintain a small buffer — digits accumulate, `Enter` commits to `goTo(buffer)`, any non-digit (other than `Enter`) clears the buffer.
   - Touch handler on `.deck`: track `touchstart` X and `touchend` X. If |dx| > 40 px, navigate.
   - Fullscreen: `F` calls `document.documentElement.requestFullscreen()` if not in fullscreen, else `document.exitFullscreen()`.
   - Speaker-notes overlay: `S` toggles `.notes-overlay`'s `hidden` attribute and populates it with the active slide's `<aside class="speaker-notes">` text content. Overlay style: fixed top-right, `bg-elevated`, `border-muted`, `space-5` padding, `body` text size, max-width 480 px, scrollable.
   - `hashchange` listener: keep `currentIndex` in sync if user manually edits the URL.
   - `resize` listener: recompute the viewport scale (from step 4).
   - Reduced motion: in `@media (prefers-reduced-motion: reduce)`, the CSS already overrides transition duration to 0 ms — no JS branch needed.
   - **Done when:** all keys listed in Resolved Decision #10 work; `#/5` deep-link opens slide 5; swipe navigates on a touch device; `S` overlays the current slide's speaker notes and a second `S` hides them.

9. **Implement opacity-only fade transition.**
   - On `.slide`: `transition: opacity 180ms ease-out;`. No `transform`, no `top/left`, no `display` toggling (use opacity + `pointer-events`).
   - In `@media (prefers-reduced-motion: reduce)`, set `.slide { transition-duration: 0ms; }`.
   - **Done when:** advancing slides produces a sub-200 ms opacity crossfade; no layout properties animate; reduced-motion users see instant cuts.

10. **Implement `@media print` styles.**
    - `@page { size: 1920px 1080px landscape; margin: 0; }`.
    - `.slide { position: relative; opacity: 1 !important; pointer-events: auto !important; page-break-after: always; width: 1920px; height: 1080px; transform: none !important; }`.
    - `.deck { transform: none !important; position: static; }`.
    - `.speaker-notes { display: block; padding: var(--space-5) var(--space-9); font-size: 14px; color: var(--text-secondary); page-break-after: always; }` — printed under its own slide on a fresh page so notes don't overflow the slide page.
    - `.notes-overlay, .footer-overlay { display: none !important; }`.
    - **Print-only appendix**: a `<section class="appendix" data-print-only>` after Slide 17, hidden in screen mode (`.appendix { display: none; }`) and shown in print (`@media print { .appendix { display: block; page-break-before: always; } }`). Renders the 22-row source-list table using the `.kv-table` style.
    - **Done when:** browser print preview shows 17 slides each on its own landscape page, each followed by its speaker-notes page, then the appendix; no overlay or footer chrome bleeds in.

11. **Update `index.html` redirect.**
    - File: `/Users/geekair/development/uk-ai-strategy/index.html`.
    - Change `<meta http-equiv="refresh" content="0; url=buildingAiIntoTheWorkplaceStandalone.html">` to `<meta http-equiv="refresh" content="0; url=presentation.html">`.
    - Update the visible anchor text+href accordingly: `<a href="presentation.html">Building AI Into the Workplace</a>`.
    - Do NOT touch `buildingAiIntoTheWorkplaceStandalone.html`.
    - **Done when:** opening `index.html` redirects to `presentation.html`.

12. **Manual smoke checks.**
    - Open `presentation.html` directly in Chrome and Safari at desktop size: title slide renders, all 17 slides reachable via Arrow keys, page indicator updates "1 / 17" → "17 / 17".
    - Press `F`: enters fullscreen. `Esc`: exits.
    - Press `S` on Slide 5: speaker-notes overlay appears with that slide's notes; `S` again: overlay closes.
    - Type `1`, `2`, `Enter` on Slide 1: jumps to Slide 12.
    - Visit `presentation.html#/8`: opens directly on the section divider.
    - Resize the window: deck rescales without aspect-ratio distortion, letterbox stays `bg-base`.
    - DevTools → Network tab on hard reload: only one request (the HTML itself); zero font/CSS/JS subrequests.
    - DevTools contrast spot-check: pick one source line and one body bullet; confirm AA pass.
    - Print preview (`Cmd/Ctrl+P`): 17 slides + 17 notes pages + appendix; landscape 1920×1080 page size; no chrome bleed.
    - Visual scan: zero pixel-art motifs anywhere; zero blue/teal/purple introduced (greys + warm neutrals + coral + burgundy + muted-green-success only — and no success colour is actually used in this deck).
    - Open `index.html`: redirects to `presentation.html`.

### File Scope

- `/Users/geekair/development/uk-ai-strategy/presentation.html` — **NEW.** The single self-contained deck file (HTML + inline CSS + inline JS + base64 woff2 fonts).
- `/Users/geekair/development/uk-ai-strategy/index.html` — **MODIFIED.** Update meta-refresh target and visible link from `buildingAiIntoTheWorkplaceStandalone.html` to `presentation.html`. No other changes.
- `/Users/geekair/development/uk-ai-strategy/buildingAiIntoTheWorkplaceStandalone.html` — **UNCHANGED.** Left in place to preserve any existing direct links until the user later removes it.
- `/Users/geekair/development/uk-ai-strategy/features/all_features.md` — **APPENDED at implement-time.** One row added per the global workflow before the PR opens (status `In Review`).
- `/Users/geekair/development/uk-ai-strategy/features/redesign-slides.checkpoint.md` — **UPDATED** at end of Step 3 by the coordinator (already created at end of Step 1; will be flipped to status COMPLETE after implementation).

### Acceptance Criteria

- [ ] `presentation.html` exists at the repo root and is a single self-contained HTML file (no external `<link>` / `<script>` / `<img src="…">` references).
- [ ] All **17 slides** render at the design canvas of 1920×1080 with content sourced verbatim from `slide-deck.md` (Slide 16 is split into 16a + 16b; appendix is print-only).
- [ ] Every text/colour combination used on `bg-base` clears WCAG AA contrast (`text-primary` ≥ 14:1, `text-secondary` ≥ 5.9:1, `accent-coral` ≥ 4.8:1 — verified by token usage).
- [ ] Bullets render at `heading-3` size (24 px); inline `<strong>` stats render in `accent-coral` weight 700; pull-quotes render with a 4 px coral left border; sub-bullets (Slide 13 only) render at 14 px in `text-secondary`.
- [ ] Slide 2 renders the Three Pillars as a 3-column `.card` grid (`bg-elevated`, 1 px `border-muted`, 8 px radius, `space-5` padding).
- [ ] Keyboard navigation works: `ArrowRight` / `ArrowLeft` / `Space` / `Shift+Space` / `PageDown` / `PageUp` / `Home` / `End` / `F` / `Esc` / `S` / numeric+`Enter`.
- [ ] URL hash deep-link works: navigating to `presentation.html#/N` opens slide N for N ∈ [1, 17].
- [ ] Touch swipe (≥ 40 px horizontal) advances/retreats slides on touch devices.
- [ ] Speaker notes are hidden on the slide canvas by default, appear in a presenter overlay after pressing `S`, and appear under each slide in `@media print`.
- [ ] Print preview shows one slide per landscape page (1920×1080), followed by its speaker notes page, with the 22-row source-list appendix as the final printed pages.
- [ ] On hard reload, DevTools Network tab shows **zero** subrequests (no Google Fonts, no CDN — fonts are base64-inlined).
- [ ] Slide-to-slide transition is opacity-only and ≤ 200 ms (no `transform` / `translate` / layout properties animate).
- [ ] `prefers-reduced-motion: reduce` users get instant slide cuts (transition duration 0 ms).
- [ ] Footer page indicator reads "N / 17" in `caption` size `text-secondary`, bottom-right inside the safe area, on every slide except Slide 1 (cover).
- [ ] No pixel-art motifs anywhere in the deck (design-language §7 honoured for slide context).
- [ ] No cool-toned colours (blue/teal/purple) introduced anywhere — palette stays warm-dark + coral + burgundy (design-language don't-rule #3).
- [ ] No drop shadows, glows, or outer borders used for depth (don't-rule #5) — pull-quote left coral border is the only border on a content element and is treated as a `divider`.
- [ ] `index.html` meta-refresh and visible anchor both point to `presentation.html`; opening `index.html` redirects to `presentation.html`.
- [ ] `buildingAiIntoTheWorkplaceStandalone.html` is unchanged and still loads if visited directly.
- [ ] On Slide 16b, a `caption`-sized line in `text-secondary` reads "Full source list available in printed handout".
- [ ] Slide 13 is the only slide containing nested sub-bullets (single explicit exception to the "no sub-grids" rule).

### Remaining Unknowns

None. All researcher unknowns are resolved under `### Resolved Decisions`. Step 3 (Implement) can begin immediately upon user approval.
