# CausalScene — Project Page

Project website for **"CausalScene: Typed Causal Scene Graphs for Counterfactual Physical Reasoning with a Path to Video LLMs"**
Noor Islam S. Mohammad & Uluğ Bayazıt · Istanbul Technical University
Published at the **CVPR 2026 VidLLM Workshop** — [Paper (PDF)](https://openreview.net/pdf?id=WP6hAk9ani) · [OpenReview](https://openreview.net/forum?id=WP6hAk9ani)

A single, self-contained `index.html`. No build step, no framework, no package install. The only network dependency is Google Fonts (Fraunces, Hanken Grotesk, JetBrains Mono); everything else — layout, the pipeline figure, tables, charts, and interactions — is inline HTML/CSS/JS.

---

## Table of contents

- [What's on the page](#whats-on-the-page)
- [Repository layout](#repository-layout)
- [Quick start (local preview)](#quick-start-local-preview)
- [Deploy to GitHub Pages](#deploy-to-github-pages)
- [Custom domain (optional)](#custom-domain-optional)
- [Customization guide](#customization-guide)
  - [1. Links](#1-links)
  - [2. Authors, affiliations, badge](#2-authors-affiliations-badge)
  - [3. Colors & theme](#3-colors--theme)
  - [4. Fonts](#4-fonts)
  - [5. Swap the SVG figure for the real image](#5-swap-the-svg-figure-for-the-real-image)
  - [6. Editing the result tables & numbers](#6-editing-the-result-tables--numbers)
  - [7. The ablation bar chart](#7-the-ablation-bar-chart)
  - [8. BibTeX](#8-bibtex)
  - [9. Social / link-preview card](#9-social--link-preview-card)
- [Data provenance & placeholders](#data-provenance--placeholders)
- [Tech stack](#tech-stack)
- [Browser support, accessibility, performance](#browser-support-accessibility-performance)
- [Troubleshooting](#troubleshooting)
- [Citation](#citation)
- [License](#license)

---

## What's on the page

The site is one long scroll with a sticky top nav. Sections, in order:

| # | Section | Content |
|---|---------|---------|
| 1 | **Hero** | Full title, both authors (linked to email), affiliations, a "Published · CVPR 2026 VidLLM Workshop" badge, and four action buttons: Paper, OpenReview, Code, CausalBench. |
| 2 | **Abstract** | The abstract in three paragraphs, plus a four-number stat strip (71.4% · +19.7 · 8,543 · +20.2). |
| 3 | **Contributions** | The four pillars — C3SG, CQL, CausalBench, backbone-agnostic + sim-to-real — each color-keyed to an edge type. |
| 4 | **Method** | A hand-built SVG recreation of Figure 1 (RGB-D → Mask3D → 3 edge sources → C3SG → CQL/LLM), the edge legend, and the 3-way decision rule shown as code. |
| 5 | **Results** | Tabbed tables: Main CausalBench comparison (with 95% bootstrap CIs), Backbone-agnostic analysis, Sim-to-real transfer. Plus a second stat strip (RLBench 47.2→63.1, 4.4-pt gap, +26.8, κ=0.81). |
| 6 | **Ablations** | An animated bar chart from spatial-only (51.2%) to full C3SG (71.4%) with per-edge gains. |
| 7 | **Video LLMs** | The temporal C3SG extension and the video causal query pair (Def. 10.1). |
| 8 | **Citation** | A BibTeX block with a one-click copy button. |
| 9 | **Footer** | Repeated links + back-to-top. |

Interactions: scrolling shrinks/colors the nav; sections fade in on scroll; the results tables switch via tabs; the ablation bars animate when scrolled into view; the BibTeX copies to clipboard; the nav collapses into a hamburger menu under 880px.

---

## Repository layout

```
causalscene-page/
├── index.html      # the entire site (HTML + CSS + JS inline)
├── .nojekyll       # tells GitHub Pages to skip Jekyll processing
└── README.md       # this file
```

That's it. If you add the rendered paper figure or PDF, drop them alongside `index.html`:

```
├── figure1.png         # optional: rendered Figure 1 (see §5)
└── CausalScene.pdf      # optional: local copy of the paper
```

---

## Quick start (local preview)

Because everything is inline, you can just open the file:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

Or serve it locally (closer to how GitHub Pages behaves):

```bash
# Python 3
python3 -m http.server 8000
# then visit http://localhost:8000

# or Node
npx serve .
```

No internet? The page still works, but the three Google Fonts fall back to system serif/sans/mono.

---

## Deploy to GitHub Pages

1. **Pick a repo name.** The URL printed in the paper is `https://CSTVLM.github.io/`, so:
   - **User/org site** — name the repo exactly `CSTVLM.github.io`. It serves at `https://CSTVLM.github.io/`.
   - **Project site** — any repo name works; it serves at `https://<user>.github.io/<repo>/`.

2. **Push the files** to the default branch:
   ```bash
   git init
   git add index.html .nojekyll README.md
   git commit -m "CausalScene project page"
   git branch -M main
   git remote add origin https://github.com/<user>/<repo>.git
   git push -u origin main
   ```

3. **Enable Pages:** repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**, choose `main` and `/ (root)`, then **Save**.

4. Wait ~1 minute and open the published URL. Re-deploys happen automatically on every push to `main`.

> **Tip:** Pages can cache aggressively. After an update, hard-refresh (Cmd/Ctrl + Shift + R) or append `?v=2` to the URL to bust the cache.

---

## Custom domain (optional)

To serve from your own domain (e.g. `causalscene.org`):

1. Add a file named `CNAME` (no extension) at the repo root containing just the domain:
   ```
   causalscene.org
   ```
2. At your DNS provider, point the domain at GitHub Pages (a CNAME record to `<user>.github.io`, or the four GitHub A records for an apex domain).
3. In **Settings → Pages**, set the custom domain and enable **Enforce HTTPS**.

---

## Customization guide

All edits are in `index.html`. Search for the markers below.

### 1. Links

Near the bottom of the `<script>`:

```js
const LINKS = {
  paper:      'https://openreview.net/pdf?id=WP6hAk9ani',
  openreview: 'https://openreview.net/forum?id=WP6hAk9ani',
  code:  'https://github.com/<user>/<repo>',   // ← update to your repo
  bench: '#results'
};
```

Paper and OpenReview already point at the published page. The **Code** button (hero + footer) still points at `https://github.com/` — set it to your repository. Each button also has a hardcoded `href` and `data-link` attribute; the `LINKS` map overrides the `href` on load, so updating the map is enough.

### 2. Authors, affiliations, badge

In the `<header class="hero">` block:
- Author names sit in `.authors` (emails are `mailto:` links).
- Affiliations are in `.affil`.
- The workshop badge text is the first `<span class="badge accent">`.

### 3. Colors & theme

The whole palette is CSS variables in `:root` (top of the `<style>`). The four causal edge types drive every accent on the page:

```css
--aff:#1f9d63;     /* affordance        — green  */
--force:#e07338;   /* force-consequence — orange */
--temp:#2b86ad;    /* temporal          — teal   */
--cooc:#c79321;    /* co-occurrence     — gold   */
```

Other key tokens: `--ink` (text), `--paper` / `--paper-2` / `--paper-3` (backgrounds), `--hero` (dark sections), `--line` (borders). Change these and the entire site re-themes. To go dark-mode, swap `--paper*` for dark values and `--ink` for a light value.

### 4. Fonts

Defined in the `<link href="...fonts.googleapis.com...">` in `<head>` and used via `font-family` on `body`, `h1–h4` (`Fraunces`), and `.mono` (`JetBrains Mono`). Replace the Google Fonts URL and the three `font-family` declarations to restyle.

### 5. Swap the SVG figure for the real image

The pipeline diagram is a hand-coded SVG so the page needs no image assets. To use the rendered Figure 1 from the paper instead:

1. Export the figure as `figure1.png` (or `.svg`) and place it next to `index.html`.
2. In the `<figure class="figure-card">` block, replace the entire `<svg> … </svg>` with:
   ```html
   <img src="./figure1.png" alt="CausalScene pipeline overview" style="width:100%;height:auto;display:block;border-radius:10px">
   ```
3. Leave the `<figcaption>` and `.legend` as they are (or delete the legend if the image already includes one).

### 6. Editing the result tables & numbers

Each results table lives in a `.panel` inside `#results` (`#main`, `#backbone`, `#sim`). They're plain HTML `<table>`s — edit the `<td>` values directly. Conventions:
- The CausalScene row uses `class="ours"` (highlighted) and best cells use `class="best"` (orange bold).
- Confidence intervals go in `<span class="ci">…</span>` under the value.
- Positive deltas use `class="delta-pos"` (green).

The two stat strips are `.stat` cards; edit `.num` and `.lab`.

### 7. The ablation bar chart

In `#ablation`, each `.bar-row` has a `data-w="51.2"` on its `.bar-fill` — that's the percentage width the bar animates to. Update both the `data-w` and the visible `.val` number. Row classes `b0`–`b4` set the bar colors.

### 8. BibTeX

In `#cite`, edit the `<pre id="bibText">` contents. The copy button reads `innerText`, so the colored `<span>`s don't affect what gets copied. Update the citation key, booktitle, or `url` as the official proceedings entry becomes available.

### 9. Social / link-preview card

The `<meta property="og:*">` tags in `<head>` control how the link looks when shared (Slack, X, etc.). To add a preview image, host a 1200×630 PNG and add:
```html
<meta property="og:image" content="https://<your-domain>/preview.png" />
```

---

## Data provenance & placeholders

All numbers, tables, and the figure are transcribed from the paper. A few values were illustrative placeholders in the draft and should be reconciled against your final runs before treating them as canonical:

- **Backbone rows** (Mistral-7B, LLaMA-3-8B, GPT-4) in the Backbone-agnostic table and the per-backbone breakdown.
- Any cell the paper flagged with "verify against your runs" or bracketed `[[…]]` notes (e.g. the YES/NO token IDs table, which isn't shown on the page).

The Qwen2.5-7B row and the main comparison table reflect the measured default system. If you update the paper, mirror the changes in the `#results` tables (§6) and the `#ablation` bars (§7).

---

## Tech stack

- **HTML5 + CSS3** — CSS variables, grid/flex layout, `@media` responsive breakpoints, keyframe animations.
- **Vanilla JS** — `IntersectionObserver` for scroll reveals and bar animation, tab switching, mobile menu, clipboard copy. No libraries, no bundler.
- **SVG** — the pipeline figure and the brand mark are inline SVG.
- **Google Fonts** — Fraunces (display), Hanken Grotesk (body), JetBrains Mono (code/data).

Total page weight: ~47 KB of HTML/CSS/JS (excluding fonts).

---

## Browser support, accessibility, performance

- Works in all current evergreen browsers (Chrome, Firefox, Safari, Edge). Uses no experimental APIs.
- Responsive from ~320px phones up to wide desktop; the nav collapses to a hamburger under 880px.
- Tables scroll horizontally on narrow screens rather than breaking layout.
- Semantic landmarks (`<nav>`, `<header>`, `<section>`, `<footer>`, `<figure>/<figcaption>`), `alt` text on the figure, and `aria-label` on the menu button.
- No tracking, cookies, or third-party scripts; the only external request is the font stylesheet.

To make it fully offline / zero-external-request, download the three fonts, self-host them, and replace the Google Fonts `<link>` with local `@font-face` rules.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Page is unstyled / 404 on Pages | Confirm `.nojekyll` is committed and Pages source is `main` / root. |
| Fonts look like Times/Arial | No internet, or the Google Fonts request is blocked — see offline note above. |
| Old version still showing | Hard-refresh, or wait for the Pages cache; try `?v=N`. |
| Code button goes to github.com | Update `LINKS.code` (§1). |
| Figure looks wrong after swapping image | Make sure the `src` path matches the committed filename and case (Pages is case-sensitive). |

---

## Citation

```bibtex
@inproceedings{mohammad2026causalscene,
  title     = {CausalScene: Typed Causal Scene Graphs for Counterfactual
               Physical Reasoning with a Path to Video LLMs},
  author    = {Mohammad, Noor Islam S. and Bayaz{\i}t, Ulu{\u{g}}},
  booktitle = {CVPR 2026 Workshop on Video Large Language Models (VidLLM)},
  year      = {2026},
  url       = {https://openreview.net/forum?id=WP6hAk9ani},
  organization = {Istanbul Technical University}
}
```

---

## License

You own the paper content. The page template/code is yours to reuse and modify freely. If you reuse the layout for another project, a link back is appreciated but not required.

Maintainer: Noor Islam S. Mohammad — `islam23@itu.edu.tr`
