# Dose Companion — design baseline

Read before any UI change. Everything here was derived from an audit of `index.html`
at 1280 / 820 / 390 / 320 px (light and dark). Where a rule exists because the audit found
a problem, the problem is cited.

## What the product is
- **Who:** paediatric residents (PGs) and doctors in Indian OPDs and wards, phone in one hand,
  child in front of them, between patients.
- **For what:** get the usual dose for this weight in **mg and ml** in under five seconds, then verify
  the range, strength and cautions if needed.
- **Character:** a clinical instrument. Quiet, precise, trustworthy; closer to a well-printed drug chart
  than to an app. Not playful, not premium-glossy.

## What it should feel like at its best
1. **One focal point.** The weight is the input that drives everything, so it is the strongest control on
   the page. The numbers it produces are the strongest content. Chrome (title, help text, borders) recedes.
2. **Numbers read like a chart.** Monospaced, tabular figures; mg and ml in fixed columns so the eye runs
   straight down a column.
3. **Colour only carries meaning.** Navy = structure. Coral = the amount to give (ml / tablets). Amber =
   caution. Group dots = drug group. Nothing else is coloured. No gradients, glass, emoji or decorative
   motion: the character does not earn them.
4. **Copy helps the user act**, never explains the system. One line beats a paragraph.
5. **Never show a number that might be wrong as if it were right.** Invalid input hides results.

## Tokens (all in `:root` of `index.html`)
| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#fbf7f4` | `#0f1626` | page |
| `--panel` | `#f4ebe5` | `#18233a` | input fills, headers of lists |
| `--ink` | `#13294b` | `#e8edf6` | text |
| `--mute` | `#5a6477` | `#a3aec2` | secondary text (≥ 4.5:1 on bg and panel) |
| `--line` | `#e8d9cf` | `#2a3550` | hairlines |
| `--navy` / `--onnavy` | `#13294b` / white | `#1d3461` / white | list header, selected states |
| `--frame` | `#13294b` | `#5b74a8` | the weight box border (must stay visible in dark) |
| `--acc` | `#b33a22` | `#ff8a6b` | **the amount to give**, focus rings (≥ 5:1 on bg and panel) |
| `--warn` / `--warnbg` | `#8a4b00` / `#fff1d6` | `#ffc061` / `#2e2310` | cautions, "max dose" |
| `--c1..c4` | fever / cough / allergy / antibiotic dots | | |

- `--acc` was `#c4432a` (v1.2.0): 4.27:1 on `--panel`, failing AA where the detail card shows the usual
  ml on the tinted dose box and on hovered Quick glance rows. Darkened to `#b33a22` in v1.3.1.
- `--c1` (fever) is **ochre `#a16207`**, not orange. Audit: the old `#c2410c` dot sat beside coral ml
  figures in the Quick glance and read as the same colour.

### Type scale
`--t-xs 12px` · `--t-s 13px` · `--t-m 15px` · `--t-l 18px` · `--t-xl 22px` · `--t-2xl 32px`.
Floor is **12px**. Audit: 59 text nodes in the Quick glance were 11.5px (column labels, mg/kg, strengths).

### Radii
`--r-s 6px` (tags) · `--r-m 10px` (controls) · `--r-l 14px` (containers) · `999px` (filter pills).
Audit: six radii were in use (6, 8, 10, 12, 999 and mixed per component).

### Touch and focus
- Every control ≥ 44×44 px. Audit: regimen buttons were 40px tall, the weight input 36px on phones.
- Focus ring: 3px `--acc` outline. Jumping to a card moves focus into it.

## Layout
- **Control bar** (sticky): weight first and largest, then age (years + months); quick weights below on
  phones so all six are visible. On phones weight and age split the row 50/50 with their labels as small
  captions inside the box. Audit: at 390px the 30 and 40 kg presets were hidden in a sideways scroll.
- **Search** sits in the tools row with the group filter, not in the bar: the bar holds only patient facts.
- **Age** is optional. With it, drugs below their minimum age show as "Avoid" in the Quick glance and get a
  red-amber banner on the card; fixed by-age doses replace mg/kg. Without it, drugs with a minimum age show
  an amber "from 2 y" hint. Under 1 month all doses are hidden (the app is not for newborns). A weight far
  from the expected weight for age (<0.6x or >1.8x) gets a "Check the weight" note, never a block.
- **Group filter** sits above the Quick glance and filters **both** the list and the detail cards; it also
  serves as the colour legend. Audit: it used to sit under "All details" and filtered only the cards, while
  search filtered both.
- **Quick glance** rows: drug · Dose (mg, with mg/kg) · Give (ml or tabs, with strength). Column width is
  capped (~400px) so the eye never travels far between a name and its numbers. Audit: at 1280px a row was
  ~600px wide with a 450px gap between drug and dose.
- **Detail card** leads with the same usual dose as the Quick glance and marks that strength in its table,
  so the two views never appear to disagree.

## Don'ts
- Don't stack border + shadow + background on one element.
- Don't add explanatory paragraphs to the UI; put rules in the footer once.
- Don't colour text for emphasis; use weight.
