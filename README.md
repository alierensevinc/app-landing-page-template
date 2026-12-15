# app-landing-page-template

A clean, responsive landing page template for iOS apps, ready for GitHub Pages.
Plain HTML + one CSS file, light and dark mode, no build step, no emoji.

## What's inside

| File | Purpose |
|---|---|
| `index.html` | Landing page: nav, hero, features, optional stats, screenshots, call to action, footer |
| `privacy-policy.html` | Standard privacy policy with optional blocks (ads, analytics, purchases, location, ...) |
| `terms-and-conditions.html` | Standard terms with optional blocks |
| `support.html` | Support page: contact, app-specific questions and common answers, with the same optional blocks |
| `styles.css` | All styles. Colors live in the `THEME` block at the top |
| `app-ads.txt` | AdMob seller file |
| `assets/` | `icon.png` and `screen-N.png` placeholders, `icons.svg` feature icon set, `fonts/` Montserrat 400/600/700 |
| `TEMPLATE.md` | Step-by-step fill-in instructions, written so an AI assistant can follow them |

## Create a site for a new app

1. Create a new repo from this template (or copy the files).
2. Ask your AI assistant:

   > Follow `TEMPLATE.md` to turn this template into the landing site for `<App Store link>`. Repo name: `<repo>`. Language: `en`.

   Or do it yourself: replace every `[PLACEHOLDER]` as described in `TEMPLATE.md`.
3. Put the app icon and screenshots in `assets/`.
4. Run the checks at the end of `TEMPLATE.md`.
5. Enable GitHub Pages (Settings → Pages → deploy from `main`, root).

## License

MIT, see [LICENSE](LICENSE).
