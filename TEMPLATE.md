# Template Instructions (for AI and humans)

Turn this template into a landing site for one app. Work through the steps in order.
The finished site must look like the other app sites: same files, same head tags, same footer.

## 0. Input you need

Ask the user for anything below you cannot find. Read the App Store page if a link is given.

- App Store link (gives `[APP_STORE_ID]`, `[APP_STORE_URL]`, name, description)
- GitHub repo name of the site (gives `[SITE_URL]`)
- Site language: `en` or `tr` (default `en`)
- Which optional legal blocks apply (see step 4); check the app's code or ask
- App icon and screenshots (put them in `assets/`, see step 5)

## 1. Defaults (use unless the user says otherwise)

| Placeholder | Default |
|---|---|
| `[DEVELOPER_NAME]` | Ali Eren Sevinç |
| `[CONTACT_EMAIL]` | sevinc.aeren@gmail.com |
| `[COUNTRY]` | Turkey |
| `[PLATFORMS]` | iPhone and iPad |
| `[YEAR]` | current year |
| `[LAST_UPDATED]` | today, e.g. `December 15, 2026` |
| `[SITE_URL]` | `https://alierensevinc.github.io/<repo>/` (always ends with `/`) |
| `[ADMOB_PUBLISHER_ID]` | `pub-4954831375392388` |

## 2. Placeholders

Every `[UPPER_CASE]` token must be replaced. Same token = same value in every file.

| Placeholder | Where | What to write |
|---|---|---|
| `[LANG]` | all HTML | `en` or `tr` |
| `[APP_NAME]` | all | Short app name, e.g. `Midoku` |
| `[PAGE_TITLE]` | index | `App Name — Value proposition` (max ~60 chars) |
| `[META_DESCRIPTION]` | index | 140–160 chars, what the app does and for whom |
| `[THEME_COLOR]` | all HTML | Same hex as `--primary` or `--bg` in `styles.css` |
| `[APP_STORE_ID]` | index | Digits only, e.g. `6752579615` |
| `[APP_STORE_URL]` | all | `https://apps.apple.com/app/id<APP_STORE_ID>` |
| `[HERO_EYEBROW]` | index | 2–5 words, e.g. `New daily puzzle every morning` |
| `[HERO_TITLE]` + `[HERO_TITLE_HIGHLIGHT]` | index | Headline split in two; the highlight part is colored. Max ~8 words total. A value proposition, not the app name |
| `[HERO_DESCRIPTION]` | index | 1–2 sentences |
| `[HERO_BADGE]` (repeat 2–3) | index | Short facts: `Free`, `Works offline`, `No sign-up` |
| `[FEATURES_TITLE]`, `[FEATURES_SUBTITLE]` | index | Section heading + one line |
| `[FEATURE_ICON]` (repeat) | index | One emoji |
| `[FEATURE_TITLE]` (repeat) | index | 2–4 words |
| `[FEATURE_DESCRIPTION]` (repeat) | index | Max 2 short sentences |
| `[STAT_VALUE]`, `[STAT_LABEL]` (repeat 4) | index | Real numbers only, e.g. `3,000+` / `questions`. Drop the block if there are no real numbers |
| `[SCREENSHOTS_TITLE]`, `[SCREENSHOTS_SUBTITLE]` | index | Section heading + one line |
| `[SCREENSHOT_FILE]` (repeat) | index | `screen-1.png`, `screen-2.png`, ... |
| `[SCREENSHOT_ALT]` (repeat) | index | What the screen shows |
| `[SCREENSHOT_TITLE]`, `[SCREENSHOT_CAPTION]` (repeat) | index | 1–3 words + short caption |
| `[CTA_TITLE]`, `[CTA_DESCRIPTION]` | index | Closing call to action |
| `[LOCAL_DATA_DESCRIPTION]` | privacy | One sentence: what the app saves on the device (progress, settings, favorites...) |
| Placeholders inside optional blocks | privacy / terms | Only if that block is kept |
| `[ADMOB_PUBLISHER_ID]` | app-ads.txt | See defaults |

## 3. Markers

- `<!-- REPEAT:X (count) --> ... <!-- /REPEAT:X -->`: copy the item inside as many times as the count says, fill each copy, then delete both marker comments.
- `<!-- OPTIONAL:X --> ... <!-- /OPTIONAL:X -->`: keep the content (delete only the markers) or delete the whole block.
- Delete the explanation comment at the top of `index.html`.

## 4. Optional legal blocks

Decide from the app's code (`package.json`, `app.json`, `Info.plist`) or ask. Never claim something the app does not do.

| Block | Keep if the app... | Files |
|---|---|---|
| `ADS` | shows AdMob ads (`react-native-google-mobile-ads`) | privacy, terms |
| `ANALYTICS` | uses Firebase Analytics, Crashlytics, etc. Fill `[ANALYTICS_PROVIDER]` | privacy |
| `PURCHASES` | has in-app purchases or subscriptions (RevenueCat, StoreKit) | privacy, terms |
| `ACCOUNT` | has sign-in. Fill `[SIGN_IN_PROVIDERS]` | privacy, terms |
| `LOCATION` | asks for location. Fill `[LOCATION_PURPOSE]` | privacy |
| `CAMERA_PHOTOS` | uses camera or photo library. Fill `[CAMERA_PURPOSE]` | privacy |
| `HEALTH` | uses HealthKit. Fill `[HEALTH_DATA_TYPES]` | privacy |
| `NOTIFICATIONS` | sends notifications. Fill `[NOTIFICATION_PURPOSE]` | privacy |
| `DISCLAIMER` | shows finance, health, exam or news data that users might rely on. Fill `[DISCLAIMER_TEXT]` | terms |

In privacy `THIRD_PARTY`: add one list item per SDK kept above (Google AdMob → `https://policies.google.com/privacy`, Firebase → `https://firebase.google.com/support/privacy`, RevenueCat → `https://www.revenuecat.com/privacy`). Delete the markers if none.

If the site language is `tr`: translate all page text, including fixed labels (`Features`, `Download`, `Privacy Policy`, `Contact`...) and both legal pages. Keep file names in English.

## 5. Assets

```
assets/icon.png        app icon, 1024×1024 (used for favicon, nav, CTA, og:image)
assets/screen-1.png    screenshots, iPhone portrait (1320×2868 or any 9:19.5)
assets/screen-2.png    screen-1 and screen-2 are also used in the hero
...
```

The template ships plain placeholder images. Replace them all.

## 6. Theme

Edit only the `THEME` block at the top of `styles.css`:
`--primary` and `--primary-dark` from the app icon, `--accent` as a second color, and the dark mode block to match. Keep text readable on `--bg`.

## 7. README.md

Replace this repo's `README.md` with:

```markdown
# <emoji> [APP_NAME] — <short tagline>

![[APP_NAME]](assets/icon.png)

> **<one-line value proposition>**

[![Download on the App Store](https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg)]([APP_STORE_URL])

## ✨ Key Features

- **<Feature>**: <one line>   (same features as index.html)

## 📱 Screenshots

<p align="center">
  <img src="assets/screen-1.png" alt="[APP_NAME] Screen 1" width="23%">
  (up to 4 screenshots)
</p>

## ⚖️ Legal & Support

- [Landing Page](index.html)
- [Privacy Policy](privacy-policy.html)
- [Terms & Conditions](terms-and-conditions.html)
- **Contact**: [[CONTACT_EMAIL]](mailto:[CONTACT_EMAIL])
```

Then delete `TEMPLATE.md`.

## 8. Final check

The finished site must contain exactly these files at the root:
`index.html`, `privacy-policy.html`, `terms-and-conditions.html`, `styles.css`, `app-ads.txt`, `README.md`, `LICENSE`, `assets/`.

Run these; all must print nothing:

```bash
grep -rnoE '\[[A-Z][A-Z0-9_]+\]' --include='*.html' --include='*.txt' --include='*.css' --include='*.md' .
grep -rn 'REPEAT:\|OPTIONAL:' --include='*.html' .
ls TEMPLATE.md 2>/dev/null
```

Then open `index.html` in a browser and check light mode, dark mode and a narrow (mobile) window.
