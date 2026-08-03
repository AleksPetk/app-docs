# AleksPetk App Docs

Static documentation site for standalone and local AleksPetk apps that do not have their own website or backend.

**Site:** [docs.alekspetk.com](https://docs.alekspetk.com)

## What’s included

- Homepage listing supported apps
- Per-app Privacy Policy, Terms of Use, and Support pages
- Shared plain HTML/CSS (no framework, no build step)

## Local preview

From the repository root:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

## Adding another app

1. Create a folder (for example `myapp/`) with:
   - `index.html` (optional overview)
   - `privacy/index.html`
   - `terms/index.html`
   - `support/index.html`
2. Add an app card on the homepage (`index.html`) linking to those pages.
3. Reuse `styles.css`.

Do not add full web platforms that already have their own site.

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
