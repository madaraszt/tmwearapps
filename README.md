# TM WearApps website

Static, multilingual website for **Wrist Control for Sonos** (application ID `com.wearapps.sonoswatch`).

## Deployment on GitHub Pages

1. Create a **separate public repository** named `tmwearapps` under your GitHub account. Keep the Android source repository private.
2. Extract the ZIP and upload the **contents** of the `tmwearapps-website` directory to the repository root, including `.nojekyll`, `index.html`, `assets/`, language directories and `privacy/`.
3. In the new repository, go to **Settings → Pages**, choose **Deploy from a branch**, `main`, and `/ (root)`. Save.
4. Wait for the deployment to complete. Open the site while signed out to check that the privacy policy is publicly accessible over HTTPS.
5. Use the resulting privacy policy URL in Play Console.

Expected paths when hosted under `https://madaraszt.github.io/tmwearapps/`:

- Homepage: `https://madaraszt.github.io/tmwearapps/`
- Privacy policy (English): `https://madaraszt.github.io/tmwearapps/privacy/sonoswatch.html`
- Support: `https://madaraszt.github.io/tmwearapps/support.html`
- Other policy languages: `https://madaraszt.github.io/tmwearapps/privacy/<language>/sonoswatch.html` (replace <language> with de, fr, it, es, nl, da, nb, sv, or fi).
- Other localized home/support pages live under the language directory, for example `de/index.html` and `de/support.html`.

These example URLs will become usable only after successful deployment. All internal links are relative; the files can also be hosted on a different static host or under a different repository name. No server, external fonts, JS, cookies, remote scripts or analytics are added by this website. A hosting provider may have its own logging and privacy practices.

## Languages

English, German, French, Italian, Spanish, Dutch, Danish, Norwegian Bokmål, Swedish and Finnish. Each language includes a localized homepage, support page and app privacy policy. The visible language selector links to the same page type in each language without JavaScript or sign-in.

## Source and maintenance

Privacy policy text: `madaraszt/MySonosWatchOS`, branch `main`, tree `1d66c7d0d70ce19957c2c6aa1401ffe7b3e5b2ca`, retrieved 2026-12-19. The 13 `privacy_*` resources come from `app/src/main/res/values*/strings.xml`, rendered in the order of `LocalPrivacyPolicy` in `LocalScreens.kt`. Paragraph breaks are converted to HTML; policy wording is not rewritten. The developer and email come from the non-translatable default string resources. The monochrome smartwatch logo comes from `app/src/main/res/drawable/wrist_control_logo.xml`, converted to browser-compatible SVG without changing the path geometry. Navigation, landing-page layout and brief support instructions are added for the website. No private project documentation or unrelated source files are included.

Before publishing, confirm that the app's policy still describes the released version and that the public contact details remain correct. If the app privacy resources change, update every corresponding website policy and check the links again. No terms of service are included: no verified current multilingual terms were found in the selected project tree. Prepare separate approved terms if needed. No Play Store purchase link is included until there is a real listing URL.

## Local preview

Open `index.html` directly or run `python -m http.server 8000` from the site directory and open `http://localhost:8000`.
