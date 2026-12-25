# Dose Companion — project context

Weight-based paediatric drug dose calculator (antipyretics, antitussives/mucolytics,
antihistamines, antimicrobials). Single page, no build step: `index.html` holds HTML, CSS and JS.

- **Live at:** https://dose.pediaos.com — GitHub Pages from `main`, root. `CNAME` holds the domain;
  DNS is a CNAME at Hostinger (`dose` → `drvigneshn.github.io`).
- Drug data is the `D` array in `index.html` (regimens `r`, formulations `fm`, combinations `co`, cautions `ci`).
- Age rules: `MINAGE` (minimum age in months per drug) and `AGED` (fixed by-age doses / daily caps), next to `D`.
  They were taken only from each drug's own caution text; keep them in step when a caution changes.
- Other data fields: regimen `wb` (weight bands `[maxKg, mg, doses/day]`, used when no age: fexofenadine),
  `mn` (minimum mg per dose: nebulised salbutamol), `fq` (frequency text override); drug `inf` `{c: mg/ml, t:[min,max] minutes}`
  drives the Infusion line on IV cards. `QS` (quick-glance strength) can be a function of weight (paracetamol: 120/5 under 10 kg).
- The IV dilution chart (`#ivc`) copies the unit's handwritten chart (Dr Vignesh's photo). Keep both in step.
- Doses are checked against Meharban Singh, Drug Dosages in Children (9th ed.); see docs/verification.md. Each drug has
  `src` (book page shown on the card) and `nq:1` hides it from the quick glance (still in the cards and search).
- Cough syrups: `S` (brand, `i` = mg per 5 ml) and `K` (per-ingredient mg/kg/dose and cap). The volume is set by the
  ingredient that reaches its dose first. Shown under the "Cough syrups" chip (`cat:'cs'`).
- Syrup items: `u:'tab'` (per tab instead of per 5 ml), `by` (ingredient that fixes the dose, e.g. montelukast by age),
  `f` (frequency text), `lab` ([fromMonths, toMonths, text] label age range). `CSD` lists single drugs (montelukast)
  also shown under Cough syrups. `AGED` entries can return `{mg,n}` (fixed), `{md}` (daily cap) or overrides with `t`
  (e.g. salbutamol max 4 mg, acyclovir 10 mg/kg/dose from 12 y).
- Tapping a quick-glance row opens `#sheet` (dialog) with that drug's card; `st.open` keeps it in sync on re-render.
- `QX` = ml above which the quick glance switches to the stronger syrup (amoxiclav 228 → 457 above 7.5 ml).
- Disclaimer dialog `#gate` re-shows every 6 h (`localStorage pdc-ack`). Escape does not dismiss it.
- Product page on the company site: `dose-companion.html` in repo `drvigneshn/pediaos`.

## Versioning — bump on every change, keep in sync
1. Footer `<span class="ver">vX.Y.Z</span>` in `index.html`
2. `sw.js` `const CACHE = 'dose-vX.Y.Z';` (pushes the update to installed users; source of truth)

The header no longer carries a version badge (removed in v1.2.1: it competed with the title; see DESIGN.md).

## Design
Read `DESIGN.md` before UI changes: product character, tokens, type scale (12px floor), radii,
44px targets, and the layout rules for the control bar, Quick glance and detail cards.

`sw.js` must only delete its own `dose-` caches.

## Testing
No test suite. After JS edits, extract the `<script>` and run `node --check` on it.

## Commits
Never put secrets in this repo (it is public). Do not open a PR unless asked.

## Visit counter
GoatCounter (cookie-free), same dashboard as pediaos.com: https://drvigneshn.goatcounter.com . Paths are prefixed with the host (dose.pediaos.com/). Script is the last <script> in index.html; sw.js ignores cross-origin requests so counts are never cached.

## Android (TWA)
Package `com.pediaos.dose.twa` via PWABuilder; settings in `twa-manifest.json`, store assets and steps in `store/play-listing.md`. `.well-known/assetlinks.json` is added once the Play signing SHA-256 is known. Privacy policy: `privacy.html`.

## Age stepper and feedback
- Age box has − / + buttons (#aminus, #aplus): 1 month up to 2 y, then 1 year; − at 1 month clears the age. Below 360 px the age box drops to its own row.
- Footer shows "Feedback: contact@pediaos.com" as plain text (no mailto link).

## Categories (v1.13.0)
CATS now include Vomiting (`ae`: ondansetron, domperidone), Seizures (`sz`) and Blood pressure (`hp`). Quick glance starting doses for BP drugs are set in `QU`; tablet-only drugs show "no tablet small enough" when a child is too small. Seizure loading doses set `fq:"single dose"`.

v1.23.0 added Steroids (`st`: prd, dex, hct, mpd) and Nebs & asthma (`nb`: snb, ipr, bud, adn, mgs, amn). Fixed doses that do not depend on weight use a single `wb` band plus `fx:1`. `effAge` treats `adn` under 17 kg with no age as 4 y, so the 2.5 ml limit applies.

v1.23.2: `rMl` rounds to 0.1 ml, but to 0.01 ml when 0.1 ml would be more than 10% off the dose (small babies, strong injections). On the card, the "This dose ×n" total and the "Capped" badge come from the dose shown (`g`, from `glance()`), never from the top of the range (`d`): drugs in `QU` show a starting dose well below it. Fixed age doses (`g.byAge`) hide the per-kg range line, and their printed maximum is never below the dose itself. A one-off dose (`n:1`) needs its own `fq`, or the card says "once daily". `qs` on a regimen fixes its strength (nasal midazolam), overriding `QS`.

v1.23.5: every mg/kg regimen prints a maximum (`mx` per dose, `md` per day, `mdk` per kg per day), except IV acyclovir, where the books give none and the note says so. Give a new regimen its maximum and page, or a note that the books have none. `maxInfo()` returns `dose:null` when `mdk` limits the child to less than two `mx` doses, so the card and the glance row print the daily limit instead.

v1.23.6: a regimen can carry `lw:[kg, changes, label]`, another mg/kg dose below that weight, applied in `ageReg()` before any age rule and at any age (IV paracetamol: 10 mg/kg under 10 kg, 15 mg/kg from 10 kg). `changes` may override any regimen field, including `n`, `mdk` and `note`.

v1.23.7: a regimen can carry `ov:[months, changes, label]`, another mg/kg dose from that age up, on any regimen index (`AGED` covers index 0 only). It uses `effAge()`, so with no age entered it starts at 40 kg (phenobarbitone maintenance: 1–3 mg/kg/day from 12 y). `od:1` means the whole day's dose may be given at once, so `maxInfo()` prints only the daily maximum. When looking for a maximum, read the "Adult dose" line in Meharban Singh too, not only Harriet Lane and Frank Shann.

v1.23.8: `sh:[mg/kg, label]` on a regimen sets the dose shown (and its label beside the frequency) when the top of the range is not the usual or starting dose; it works on any regimen index, `QU` only on index 0. Without either, the card opens at the top of the range, so give every wide range (IV and blood-pressure drugs above all) an `sh` or `QU` value from the books. For `sh` regimens given as tablets the card prints the calculated dose when the quarter tablet is more than 12% off.

Dose changes (Dr Vignesh, 24 Dec 2026): no more dose changes without the doctor's yes. If a shown dose differs from the books, list it with page numbers and ask. No further adult dosing; keep the maximum doses.

Regimen `sm:[mg/day under 12 y, from 12 y]` limits only the starting dose shown (carbamazepine, enalapril, amlodipine); range and maximum stay.
