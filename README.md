# AleksPetk App Docs

Static documentation site for standalone and local AleksPetk apps that do not have their own website or backend.

**Site:** [docs.alekspetk.com](https://docs.alekspetk.com)

## What’s included

- Homepage listing supported apps
- Per-app Overview, Privacy Policy, Terms of Use, and Support pages
- Shared plain HTML/CSS (no framework, no build step)

## Apps

| App | Folder | Public routes |
| --- | --- | --- |
| QuickCal | `quickcal/` | `/quickcal/`, `/quickcal/privacy/`, `/quickcal/terms/`, `/quickcal/support/` |
| Kurabon | `kurabon/` | `/kurabon/`, `/kurabon/privacy/`, `/kurabon/terms/`, `/kurabon/support/` |

## Local preview

From the repository root:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

## Adding another app

Keep the same design system (`styles.css`) and URL pattern:

1. Create a folder (for example `myapp/`) with:
   - `index.html` (overview)
   - `privacy/index.html`
   - `terms/index.html`
   - `support/index.html`
   - optional `assets/` for an optimized app icon (prefer ~64–192px PNG, not a raw 1024 store asset)
2. Add an app card on the homepage (`index.html`) linking to those pages.
3. Reuse existing header, footer, breadcrumb, `.content-block`, and button classes.
4. Base Privacy / Terms / Support wording on verified app behavior — do not invent accounts, analytics, cloud sync, purchases, or encryption claims.
5. Preview locally and check desktop + mobile layout before committing.
6. Push to `main` (GitHub Pages deploys from the repository root).

Do not add full web platforms that already have their own site. Do not create a separate microsite or redesign for each app.

## GitHub Pages

1. Repository Settings → Pages
2. Source: **Deploy from a branch**
3. Branch: **main** / folder: **/ (root)**
4. Custom domain: **docs.alekspetk.com**
5. Enable **Enforce HTTPS** after DNS is verified

The tracked `CNAME` file contains `docs.alekspetk.com`.

## DNS

At your DNS provider for `alekspetk.com`:

| Type  | Name  | Value                 |
|-------|-------|-----------------------|
| CNAME | docs  | alekspetk.github.io   |

(Use the exact Pages hostname GitHub shows if it differs.)
