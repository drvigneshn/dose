# Dose Companion — project context

Weight-based paediatric drug dose calculator (antipyretics, antitussives/mucolytics,
antihistamines, antimicrobials). Single page, no build step: `index.html` holds HTML, CSS and JS.

- **Live at:** https://dose.pediaos.com — GitHub Pages from `main`, root. `CNAME` holds the domain;
  DNS is a CNAME at Hostinger (`dose` → `drvigneshn.github.io`).
- Drug data is the `D` array in `index.html` (regimens `r`, formulations `fm`, combinations `co`, cautions `ci`).
- Product page on the company site: `dose-companion.html` in repo `drvigneshn/pediaos`.

## Versioning — bump on every change, keep in sync
1. Header badge `<span class="vbadge">vX.Y.Z</span>` in `index.html`
2. Footer `<span class="ver">vX.Y.Z</span>` in `index.html`
3. `sw.js` `const CACHE = 'dose-vX.Y.Z';` (pushes the update to installed users; source of truth)

`sw.js` must only delete its own `dose-` caches.

## Testing
No test suite. After JS edits, extract the `<script>` and run `node --check` on it.

## Commits
Never put secrets in this repo (it is public). Do not open a PR unless asked.
