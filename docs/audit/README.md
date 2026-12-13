# Design audit — Dose Companion v1.2.0 → v1.3.1 (13 Dec 2026)

Walked in Chromium at 1280 (desktop), 820 (tablet), 390 (phone, light and dark) and 320 px
(equivalent of 200% zoom on a 640 px window). Automated checks per viewport: horizontal scroll,
clipped text, touch targets < 44 px, text < 12 px, WCAG contrast of every text node against its
painted background, cumulative layout shift, console errors; plus a keyboard walk, invalid input,
empty search and row-to-card jump. Baseline principles: `../../DESIGN.md`.

## Commits (each one revertible)
| Commit | Level | What |
|---|---|---|
| L1 design pass (v1.2.1) | L1 | tokens, 44 px targets, invalid-weight state, focus, copy trims |
| L2-1 control bar (v1.2.2) | L2 | weight is the focal point; all presets visible on phones |
| L2-2 one filter (v1.2.3) | L2 | group chips filter list + cards, act as legend; lighter list container |
| L2-3 detail card (v1.3.0) | L2 | card leads with the same usual dose as the list |
| coral contrast (v1.3.1) | L1 | `--acc` #c4432a → #b33a22 (AA on the tinted panel) |

Before/after images in this folder: `L2-1-*`, `L2-2-*`, `L2-3-*`, `overall-*`.

## Correctness table
| Page | Viewport | Issue | Severity | Status |
|---|---|---|---|---|
| Home | all | Weight 0, blank or > 150 kept showing the last valid doses with no warning | High | Fixed: results dimmed and inert, field marked invalid, message says why |
| Home | all | Coral "give" figure 4.27:1 on tinted panel (card dose box, hovered rows) | High | Fixed (v1.3.1) |
| Home | phone, 320 | Weight input 36 px tall | Medium | Fixed: 44 px+ |
| Cards | all | Regimen buttons 40 px tall | Medium | Fixed: 44 px |
| Home | all | 59 text nodes at 11.5 px | Medium | Fixed: 12 px floor |
| Home | all | Row → card jump left keyboard focus on the row | Medium | Fixed: focus moves into the card (tabindex −1, visible ring) |
| Home | all | Result count changes silently for screen readers | Medium | Fixed: `aria-live` count, `role=status` note |
| Home | phone, 320 | 30 and 40 kg presets hidden in a sideways scroll | Medium | Fixed: six-column grid |
| Home | all | Empty search showed column headers over nothing, no way out | Low | Fixed: headers hidden, message names the query and group, "Show all drugs" |
| Home | 320 | Search placeholder clipped ("Search dı") | Low | Fixed: "Search" |
| Home | all | Preset buttons gave no pressed state | Low | Fixed: `aria-pressed` + navy fill |
| Home | all | Preset group had `aria-label` without a role | Low | Fixed: `role=group` |
| Home | desktop | Column header spanned three columns but labelled one | Low | Fixed: shown only in single-column layout |
| Home | desktop | One CLS reading of 0.46 | — | Not reproduced in 4 further runs (0.000–0.007); font-swap timing in the sandbox |
| Home | all | Horizontal scroll, clipped text, console errors | — | None found before or after |
| — | — | Modal focus trap / return | — | N/A: the app has no modals |
| Home | all | Type is set in px, so a browser's "text size only" setting won't scale it | Low | Open: move to rem in a later pass (page zoom/reflow already works) |
