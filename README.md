# Donde Ale

Website for **Donde Ale Brunch & Tapas Sin Gluten**, Alicante ([dondeale.es](https://dondeale.es)).

Angular 22 with static prerendering (`outputMode: "static"`), in 5 languages with `@angular/localize`.
Deployed on Cloudflare Pages.

## Requirements

Node 24 LTS; the exact version is in `.nvmrc` (Angular 22 requires >= 24.15.0).

## Commands

| Command                | What it does                                                                      |
| ---------------------- | --------------------------------------------------------------------------------- |
| `npm start`            | Dev server in Spanish (http://localhost:4200)                                     |
| `npm run start:en`     | Same, in English (also `fr`, `it`, `pl` with `ng serve --configuration <locale>`) |
| `npm run build`        | Production build of every locale + postbuild                                      |
| `npm test`             | Unit tests (Vitest)                                                               |
| `npm run lint`         | ESLint                                                                            |
| `npm run format`       | Prettier                                                                          |
| `npm run extract-i18n` | Regenerates `src/locale/messages.json` with the source texts                      |

## Languages

| Language         | URL                     |
| ---------------- | ----------------------- |
| Spanish (source) | `dondeale.es/carta/`    |
| English          | `dondeale.es/en/menu/`  |
| French           | `dondeale.es/fr/carte/` |
| Italian          | `dondeale.es/it/menu/`  |
| Polish           | `dondeale.es/pl/menu/`  |

- **Slugs**: `src/app/i18n/pages.json` is the single source of truth. Routes, the language switcher, the
  `hreflang` tags and `sitemap.xml` are all generated from it.
- **UI texts**: marked with `i18n="@@id"` in templates and `` $localize`:@@id:text` `` in TypeScript.
  Always use an explicit id.
- **Translating**:
  1. `npm run extract-i18n`
  2. Copy the new keys from `messages.json` into `messages.{en,fr,it,pl}.json` and translate them.

  The build fails if a translation is missing (`i18nMissingTranslation: "error"`).

- **Menu**: not in the translation files. The owners edit it in Taulada (taulada.com);
  `npm run menu:sync` copies it, with one text per language for each dish, into
  `src/app/pages/menu/menu.json` and its photos into `public/photos/menu/`. Cloudflare Pages builds sync
  it on their own, and keep the committed copy if Taulada can't be reached.

## Workflow

`main` is protected: open a PR from a branch; it can only be merged once the `ci` check (lint, format,
test, build) passes. Cloudflare Pages builds a preview URL for every PR.

## Deploying to Cloudflare Pages

The GitHub repository is connected in _Workers & Pages → Pages_:

| Setting                | Value                             |
| ---------------------- | --------------------------------- |
| Framework preset       | None                              |
| Build command          | `npm run build`                   |
| Build output directory | `dist/dondeale/browser`           |
| Environment variable   | `NODE_VERSION` = same as `.nvmrc` |
| Production branch      | `main`                            |

`*.pages.dev` URLs send `X-Robots-Tag: noindex` (see `public/_headers`).

The postbuild step (`scripts/postbuild.mjs`):

- Generates a `404.html` per locale. Pages serves the nearest one, and having a 404.html stops it from
  treating the site as an SPA.
- Generates `sitemap.xml` with the `hreflang` alternates.

Then add `dondeale.es` (and `www`) under _Custom domains_.

### Old and secondary domains

The restaurant was called Donde Nakiss until December 2026. `dondeale.es` is the only domain that
serves the site. The others answer with a 301 to the same path on `https://dondeale.es`, through
Cloudflare redirect rules (not this repository):

- `dondenakiss.es` and `www.dondenakiss.es` (the old domain: keep it renewed so old links, QR codes and
  email addresses keep working);
- `dondeale.com` and `www.dondeale.com`.

Cloudflare Email Routing forwards both `@dondeale.es` and `@dondenakiss.es` to the restaurant's Gmail.

Some external identifiers still use the old name and are kept on purpose: the Instagram account
(`dondenakiss12`), the Taulada slug (`SITE.booking.taulada.slug`, `scripts/sync-menu.mjs`) and the
Google Maps embed search (`SITE.googleMapsEmbedUrl`). Change them only after they change on those
services.

## Analytics

Cloudflare Web Analytics is enabled from the Pages project (_Metrics → Web Analytics → Enable_).
Cloudflare injects the script automatically, so no code is needed. It does not use cookies.

Link for the Google Business Profile listing:

```
https://dondeale.es/?utm_source=google&utm_medium=organic&utm_campaign=gbp
```

## To do

- When adding any third-party service: update the privacy policy (recipients and cookies) and
  `SITE.legalUpdated`.
- Switch-over from DISH to Taulada (steps in taulada#59): set `SITE.booking.provider` to `taulada`
  and `SITE.legalUpdated` to that day. The booking form and the privacy policy follow the setting;
  setting it back to `dish` undoes both.
- `/admin` (SPA): `RenderMode.Client` in `app.routes.server.ts`, `noindex`, `Disallow: /admin` in
  `robots.txt` and `_redirects` with `/admin/* /index.csr.html 200`.
