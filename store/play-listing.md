# Google Play listing & publishing guide: Dose Companion

The Android app is a **Trusted Web Activity (TWA)**: a thin wrapper that opens
https://dose.pediaos.com full-screen. Every website update reaches the app with
no new upload. You only upload a new `.aab` if the wrapper itself changes.

---

## Store listing copy

**App name** (max 30 chars)
```
Dose Companion
```

**Short description** (max 80 chars)
```
Paediatric drug doses by weight, in ml and tablets. For clinicians.
```

**Full description** (max 4000 chars)
```
Dose Companion is a fast, weight-based paediatric dose calculator for doctors,
nurses and pharmacists. Enter a weight (and age, if you have it) and every drug
shows its dose in mg and the volume or tablet to give, using strengths sold in
India.

WHAT IT DOES
• Quick glance: the dose and ml for over 55 common paediatric drugs on one screen,
  ordered paracetamol and ibuprofen, antihistamines, cough and wheeze, vomiting, oral
  antibiotics, then injectables.
• Every dose labelled mg/kg/dose or mg/kg/day, with the maximum dose applied.
• Age checks: drugs to avoid at the child's age are flagged, and age-based
  doses (montelukast, salbutamol, acyclovir) are set automatically.
• Cough syrups tab: common Indian combination syrups, dosed by each
  ingredient, with the volume set by whichever ingredient reaches its dose first.
• Injectables with dilution and infusion rate in ml/h.
• Drug cards: every available strength, the regimen for each indication,
  cautions, and the book page used.
• Light and dark themes. Works offline once opened. No sign-up, no ads.

REFERENCES
Drug Dosages in Children, Meharban Singh (9th edition), the main reference,
with IAP Drug Formulary and BNF for Children.

IMPORTANT
For trained health-care professionals only. Not for the general public. Dose
Companion is a calculation and recall aid. Check every dose against the child's
condition, renal and hepatic function, allergies and your unit's protocol. It
does not replace clinical judgement and is not a medical device.

Created by Dr Vignesh N, paediatrician. A PediaOS tool.
```

**Category:** Medical
**Tags:** paediatrics, drug dose, calculator, prescribing
**Contact email:** your Play developer email
**Privacy policy URL:** https://dose.pediaos.com/privacy.html
**Website:** https://dose.pediaos.com

---

## Assets in this folder
- `feature-graphic.png`: 1024×500 feature graphic (required).
- `screenshot-1-quick-glance.png`: weight, age and the quick glance.
- `screenshot-2-drug-card.png`: amoxiclav card with every strength.
- `screenshot-3-cough-syrups.png`: cough-syrup tab.
- `screenshot-4-iv-infusion.png`: ceftriaxone with dilution and infusion rate.
- `screenshot-5-night-quick-glance.png`: night (dark) mode, quick glance.
- `screenshot-6-night-drug-card.png`: night mode, paracetamol card.
- App icon for the listing (512×512): `../icon-maskable-512.png` (full-bleed; Play rounds the corners).

Screenshots are 1080×1920 (9:16). Play needs 2–8 phone screenshots; 4 or more at 1080 px qualify for promotion.

---

## Build the Android app (.aab) with PWABuilder
1. Go to https://www.pwabuilder.com and enter `https://dose.pediaos.com`.
2. Package For Stores → Android → Options.
3. **Package ID: `com.pediaos.dose.twa`**. App name `Dose Companion`,
   launcher name `Dose Companion`, version 1.0.0, version code 1.
4. Signing key: if you kept the keystore from Code Blue Companion you may reuse it,
   or let PWABuilder create a new one. **Keep the keystore and its passwords safe**;
   every future wrapper update must be signed with it.
5. Download the zip. It holds the `.aab` to upload and `assetlinks.json` with the
   SHA-256 of your key.

(`twa-manifest.json` in this repo has the same settings for the Bubblewrap CLI.)

---

## Digital Asset Links: remove the address bar
`https://dose.pediaos.com/.well-known/assetlinks.json` must list the SHA-256 of
the key that signs the app, or the app shows a browser address bar.

With **Play App Signing** (the default), Google re-signs the app. After the first
upload, open **Play Console → Test and release → App integrity → App signing**
and copy **both** SHA-256 values: the app signing key and the upload key.
Send them to Claude to put in `.well-known/assetlinks.json`.

---

## Play Console steps
1. **Create app** → name "Dose Companion", App, Free.
2. Upload the `.aab` to **Closed testing**.
3. **Main store listing**: paste the copy above; upload the icon, feature graphic
   and screenshots.
4. Forms:
   - **Data safety**: no data collected, no data shared. (Anonymous GoatCounter
     visit totals are not linked to a user; weight and age stay on the device.)
   - **Ads**: no ads.
   - **Target audience**: 18 and over only.
   - **Content rating**: reference / medical; no violence etc.
   - **Health apps declaration**: clinical reference and calculation aid for
     health-care professionals; not a medical device, does not diagnose.
5. If your developer account is a **new personal account**, you must run a closed
   test with at least 12 testers for 14 days before production. Your Code Blue
   Companion account has probably already met this.
6. **Production** → create release → submit for review.
