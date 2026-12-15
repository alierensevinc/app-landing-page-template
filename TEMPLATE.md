# Template Instructions (for AI and humans)

Turn this template into a landing site for one app. Work through the steps in order.
The finished site must look like the other app sites: same files, same head tags, same footer.

**Rules:** never use emoji anywhere (pages, README, alt text, titles). Use only the icons in `assets/icons.svg`. Never invent facts, numbers or features the app does not have.

## 0. Input you need

Ask the user for anything below you cannot find. Read the App Store page if a link is given.

- App Store link (gives `[APP_STORE_ID]`, `[APP_STORE_URL]`, name, description)
- Google Play link, if the app also has an Android version (gives `[PLAY_STORE_URL]`)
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
| `[THEME_COLOR]` | all HTML | Same hex as `--bg` in `styles.css` |
| `[APP_STORE_ID]` | index | Digits only, e.g. `6752579615` |
| `[APP_STORE_URL]` | all | `https://apps.apple.com/app/id<APP_STORE_ID>` |
| `[PLAY_STORE_URL]` | all | Only with the `ANDROID` block: `https://play.google.com/store/apps/details?id=<package>` |
| `[HERO_EYEBROW]` | index | 2–5 words, e.g. `New daily puzzle every morning` |
| `[HERO_TITLE]` + `[HERO_TITLE_HIGHLIGHT]` | index | Headline split in two; the highlight part is colored. Max ~8 words total. A value proposition, not the app name |
| `[HERO_DESCRIPTION]` | index | 1–2 sentences |
| `[HERO_BADGE]` (repeat 2–3) | index | Short facts: `Free`, `Works offline`, `No sign-up` |
| `[FEATURES_TITLE]`, `[FEATURES_SUBTITLE]` | index | Section heading + one line |
| `[FEATURE_ICON]` (repeat) | index | The shapes inside one `<symbol>` of `assets/icons.svg`, copied inline (see step 6) |
| `[FEATURE_TITLE]` (repeat) | index | 2–4 words |
| `[FEATURE_DESCRIPTION]` (repeat) | index | Max 2 short sentences |
| `[STAT_VALUE]`, `[STAT_LABEL]` (repeat 4) | index | Real numbers only, e.g. `3,000+` / `questions`. Drop the block if there are no real numbers |
| `[SCREENSHOTS_TITLE]`, `[SCREENSHOTS_SUBTITLE]` | index | Section heading + one line |
| `[SCREENSHOT_FILE]` (repeat) | index | `screen-1.png`, `screen-2.png`, ... |
| `[SCREENSHOT_ALT]` (repeat) | index | What the screen shows |
| `[SCREENSHOT_TITLE]`, `[SCREENSHOT_CAPTION]` (repeat) | index | 1–3 words + short caption |
| `[CTA_TITLE]`, `[CTA_DESCRIPTION]` | index | Closing call to action |
| `[LOCAL_DATA_DESCRIPTION]` | privacy | One sentence: what the app saves on the device (progress, settings, favorites...) |
| `[FAQ_QUESTION]`, `[FAQ_ANSWER]` (repeat 1–4) | support | Questions only this app gets, answered from what the app really does (how a mode works, works offline, why a permission is needed). The general questions below them are already written |
| Placeholders inside optional blocks | privacy / terms / support | Only if that block is kept |
| `[ADMOB_PUBLISHER_ID]` | app-ads.txt | See defaults |

## 3. Markers

- `<!-- REPEAT:X (count) --> ... <!-- /REPEAT:X -->`: copy the item inside as many times as the count says, fill each copy, then delete both marker comments.
- `<!-- OPTIONAL:X --> ... <!-- /OPTIONAL:X -->`: keep the content (delete only the markers) or delete the whole block.
- Delete the explanation comment at the top of `index.html`.

## 4. Optional legal blocks

Decide from the app's code (`package.json`, `app.json`, `Info.plist`) or ask. Never claim something the app does not do.

| Block | Keep if the app... | Files |
|---|---|---|
| `ADS` | shows AdMob ads (`react-native-google-mobile-ads`) | privacy, terms, support |
| `ANALYTICS` | uses Firebase Analytics, Crashlytics, etc. Fill `[ANALYTICS_PROVIDER]` | privacy |
| `PURCHASES` | has in-app purchases or subscriptions (RevenueCat, StoreKit) | privacy, terms |
| `ACCOUNT` | has sign-in. Fill `[SIGN_IN_PROVIDERS]` | privacy, terms |
| `LOCATION` | asks for location. Fill `[LOCATION_PURPOSE]` | privacy, support |
| `CAMERA_PHOTOS` | uses camera or photo library. Fill `[CAMERA_PURPOSE]` | privacy |
| `HEALTH` | uses HealthKit. Fill `[HEALTH_DATA_TYPES]` | privacy, support |
| `NOTIFICATIONS` | sends notifications. Fill `[NOTIFICATION_PURPOSE]` | privacy, support |
| `ANDROID` | also ships on Google Play (a native Android app or an Android build). Badges, footer link, Android steps in support, Advertising ID and Google Play terms. For `tr` sites use `tr_badge_web_generic.png` and alt `Google Play'den edinin`. Set `[PLATFORMS]` to the iOS devices only; the block adds Android | all |
| `DISCLAIMER` | shows finance, health, exam or news data that users might rely on. Fill `[DISCLAIMER_TEXT]` | terms |

In privacy `THIRD_PARTY`: add one list item per SDK kept above (Google AdMob → `https://policies.google.com/privacy`, Firebase → `https://firebase.google.com/support/privacy`, RevenueCat → `https://www.revenuecat.com/privacy`). Delete the markers if none.

If the site language is `tr`: translate all page text, including fixed labels (`Features`, `Download`, `Privacy Policy`, `Contact`...) both legal pages and the support page. Keep file names in English.

## 5. Assets

```
assets/icon.png        app icon, 1024x1024 (used for favicon, nav, CTA, og:image)
assets/screen-1.png    screenshots, iPhone portrait (1320x2868 or any 9:19.5)
assets/screen-2.png    screen-1 and screen-2 are also used in the hero
...
```

The template ships plain placeholder images. Replace them all.

## 6. Theme, icons and fonts

### Colors
Edit only the `THEME` block at the top of `styles.css`. Every app has its own palette, so take the values from the app's code (look for files like `theme.ts`, `colors.ts`, `constants/Colors.ts`, `tailwind.config.js`, or the `colors` in `app.json`). Only fall back to the app icon if the code has no palette, and say so to the user.

| Token | Take from the app's | Used for |
|---|---|---|
| `--primary` | primary / brand / tint color | highlights, links, buttons, icon tiles |
| `--primary-dark` | darker primary (pressed state) or primary mixed ~25% with black | CTA gradient end |
| `--on-primary` | text color used on primary buttons | CTA text |
| `--secondary` | secondary / accent color | check marks, every 2nd icon tile |
| `--bg` | screen background | page background |
| `--surface` | card / sheet background | cards, screenshots band, legal card |
| `--text` | main text color | text |
| `--muted` | secondary text color | descriptions |
| `--line` | separator / border color | borders |

Fill the dark mode block with the app's dark palette. If the app has no dark mode, delete the whole `@media (prefers-color-scheme: dark)` block.
Set `[THEME_COLOR]` in the HTML files to the same value as `--bg`.

### Icons
Feature icons come from the catalog `assets/icons.svg`. Pick a symbol and copy the shapes inside it (the `<path>`, `<circle>`, `<rect>` elements, not the `<symbol>` tag) as `[FEATURE_ICON]`. Icons are inlined because browsers block external SVG references when a page is opened as a local file. Available symbols:
`activity`, `bell`, `book`, `calendar`, `camera`, `chart`, `check`, `clock`, `globe`, `heart`, `lightbulb`, `lock`, `map-pin`, `moon`, `music`, `pencil`, `search`, `shield`, `smile`, `sparkles`, `star`, `target`, `trophy`, `users`, `wifi-off`, `zap`.
If none fits, draw a new one in the same outline style (24x24 viewBox, shapes only, no fill or stroke attributes). After filling, delete `assets/icons.svg`; the site does not load it.

### Fonts
Montserrat ships locally in `assets/fonts/` in three weights: 400 (text), 600 (labels, buttons), 700 (headings). Do not add other weights or Google Fonts links.

## 7. README.md

Replace this repo's `README.md` with:

```markdown
# [APP_NAME] — <short tagline>

![[APP_NAME]](assets/icon.png)

> **<one-line value proposition>**

[![Download on the App Store](https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg)]([APP_STORE_URL])
[![Get it on Google Play](https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png)]([PLAY_STORE_URL])   (only with the `ANDROID` block)

## Key Features

- **<Feature>**: <one line>   (same features as index.html)

## Screenshots

<p align="center">
  <img src="assets/screen-1.png" alt="[APP_NAME] Screen 1" width="23%">
  (up to 4 screenshots)
</p>

## Legal & Support

- [Landing Page](index.html)
- [Privacy Policy](privacy-policy.html)
- [Terms & Conditions](terms-and-conditions.html)
- [Support](support.html)
- **Contact**: [[CONTACT_EMAIL]](mailto:[CONTACT_EMAIL])
```

Then delete `TEMPLATE.md`.

## 8. Final check

The finished site must contain exactly these files at the root:
`index.html`, `privacy-policy.html`, `terms-and-conditions.html`, `support.html`, `styles.css`, `app-ads.txt`, `README.md`, `LICENSE`, `assets/` (with `icon.png`, `screen-N.png`, `fonts/`).

Run these; all must print nothing:

```bash
grep -rnoE '\[[A-Z][A-Z0-9_]+\]' --include='*.html' --include='*.txt' --include='*.css' --include='*.md' .
grep -rn 'REPEAT:\|OPTIONAL:' --include='*.html' .
grep -rnP '[\x{1F300}-\x{1FAFF}\x{2600}-\x{27BF}]' --include='*.html' --include='*.md' --include='*.css' .   # emoji check
ls TEMPLATE.md 2>/dev/null
```

Then open `index.html` in a browser and check light mode, dark mode and a narrow (mobile) window.
