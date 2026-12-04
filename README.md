<p align="center">
  <img src=".github/banner.svg" alt="FAMILY TREE" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML%20%2F%20JS-Zero%20Build-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="" /> <img src="https://img.shields.io/badge/Data-family--data.json-10b981?style=for-the-badge" alt="" />
</p>

<p align="center">
  <a href="https://deeplydiligent.github.io/mukherjee-family-tree/">
    <img src=".github/launch-button.svg" alt="Open Mukherjee Family Tree" />
  </a>
</p>

## Overview

An interactive, mobile-friendly family register for the Mukherjee & Banerjee family covering branches A–G (330 people across 217 family entries), powered by plain HTML/CSS/JS with zero build step.

## Features

- Single source of truth in `family-data.json` with expandable branch navigation.
- Zero build or npm step required to view locally.
- Built-in LAN preview script (`scripts/serve_lan.py`) and automated data/UI tests.

## Getting Started

```bash
# Serve locally with Python 3 (no build required)
python3 scripts/serve_lan.py

# Run data and UI tests
npm install
npm test
```

## Project Layout

- `index.html`, `family-tree.html`, `family-tree.js`, `family-tree.css` — Interactive family tree UI
- `family-data.json` — Authoritative family register data
- `scripts/` — Local LAN server and maintenance helpers
- `tests/` — Data integrity and UI regression tests

---

## Open locally

No build or npm installation is needed to use the site. With Python 3 installed:

```sh
python3 scripts/serve_lan.py
```

Open <http://localhost:8000/>. `index.html` is the family-tree page. Older `family-tree.html` links redirect to it while preserving query strings and entry hashes. Opening the page directly as a `file:` URL will not load the JSON in most browsers. `npm run serve` starts the same preview server.

For hosting, publish `index.html`, the `family-tree.html` redirect, `family-tree.css`, `family-tree.js` and `family-data.json`. The reusable preview server enforces this allowlist and defaults to loopback-only access. There are no CDN scripts, analytics or external font requests. `_config.yml` excludes development files and local notes from GitHub Pages.

The JSON contains family names and relationships. Anyone with access to a hosted copy can download it. Choose the hosting audience before publishing.

## Exploring the tree

- The summary shows **Family branches**, **Total people** and **Max. generations** across the full dataset. Nicknames and alternate names are not extra people. The common ancestors are generation 1; spouses in the same entry share a generation. Filtering and collapsing do not change these totals.
- Search names, nicknames, alternate names or register codes. Search is scoped to the selected branch; choose “All branches” to search everything.
- Use **+ / −** on a card to expand or collapse that branch. The controls announce their state to screen readers.
- Tap a name card to see family details, the path to the roots and children. Dialogs support keyboard navigation and Escape.
- The **Diagram** is the default on phones and desktops, starting with the common roots and all seven branch heads visible. Open individual branches, use **Expand all**, select a branch, or search for a person. **List** remains available for easy reading.
- The diagram supports background dragging, touch panning, two-finger pinch zoom, zoom buttons, Fit and Reset. Control + mouse wheel zooms around the pointer. Focus the diagram background and use arrow keys to pan, `+` / `-` to zoom, or `0` to fit. Regular wheel scrolling still scrolls the page. The dotted background moves and scales with the chart.
- The fullscreen icon beside **Fit** and **Reset** shows only the edge-to-edge diagram: no controls, status text or page header. Pinch to zoom, drag to pan, or use arrow keys and `+` / `-` / `0`. Double-tap/click empty background or press Back/Escape to exit. Family details still open when a card is selected. Native fullscreen requests `navigationUI: "hide"` and uses the full screen without a safe-area gutter. Browsers without native fullscreen use a full-window fallback; the browser or Android may retain system UI that the page cannot remove. Its theme colour matches the chart while expanded.
- Search results offer **Show in tree**. Detail panels can copy a link such as `index.html#entry=F4_1`.
- Unattached entries appear under **Other family entries** and remain searchable. They are not attached to guessed parents.

Nicknames appear in smaller italic text below the name. Alternate names remain distinct from nicknames. Cards and detail panels use monochrome ♂/♀ symbols inside circular badges before each name, with accessible labels; detail panels also show Male/Female. Symbols use the system font with explicit text presentation rather than coloured emoji, and the site’s forest-green colour. No icon-font download is needed. The current data includes family-recorded markers and reviewed best-guess markers based on names and family context. The 15 ambiguous names remain unmarked and have no badge.

## Maintaining the data

Edit `family-data.json` directly, then run the tests below. There is no import or regeneration step. The original CSV, tree snapshot, source-specific merge scripts and merge report have been removed. Source labels, original-spelling records, row/column references and gender-source metadata are not stored or displayed.

The schema-v3 JSON contains:

- `rootId`, `unplacedIds` and `nodes` for the family graph.
- Stable node IDs and `idRedirects` for merged entries. Keep existing IDs, including those beginning with `CSV_` or `UNPLACED_`, so links and relationships continue to work. These are identifiers, not embedded source records.
- Each node's members, relationship type (`couple`, `individual` or `group`), child IDs, branch, register code and public notes.
- Member names, nickname and alternate-name arrays, plus optional gender.
- Optional `lineageMemberIndex` and `childrenStatus`. `childrenStatus: "none"` records an explicit statement of no children; an empty child list alone does not make that claim.

Preserve established spellings, surnames and family-line-first member ordering unless a correction is confirmed. Do not merge namesakes automatically or change neutral groups into couples without confirmation. Treat gender markers as reviewable family-tree data: leave ambiguous names unmarked rather than forcing a guess, and replace best-guess markers when the family confirms them. New entries need unique, stable IDs and must be connected to the graph or listed in `unplacedIds`.

Private questions are kept locally in git-ignored `FOLLOW-UP-QUESTIONS.md`, never embedded in the public JSON or linked from the page. The preview server does not serve this file or repository internals.

## Tests

Data and preview-server tests need only Python:

```sh
python3 -m unittest discover -s tests -p 'test_*.py' -v
# Or: npm run test:data
```

For browser tests, install the development dependencies:

```sh
npm ci
# If Chrome is not installed:
npx playwright install chromium
npm test
```

Browser tests use `/usr/bin/google-chrome` if available, otherwise Playwright Chromium. Set `CHROME_BIN` for another Chrome path. Tests launch a separate headless browser and a temporary loopback-only HTTP server; both close when the suite finishes.

Checks cover graph integrity, family relationships, nicknames, absence of source metadata, search, branch filtering, expand/collapse, every entry's detail dialog, deep links, keyboard controls, diagram gestures and load failures. Browser layouts are tested at 320, 390, 768 and 1440 CSS pixels, including touch taps, pinch simulation and orientation changes on phone sizes. Axe checks run against the main page and detail dialog for WCAG A/AA issues. Screenshots are saved under ignored `test-results/`.

These are automated Chrome checks, not a claim of testing on physical iPhones or every mobile browser.
