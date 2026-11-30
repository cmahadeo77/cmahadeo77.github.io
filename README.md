# cmahadeo77.github.io

Personal landing page for Chris Mahadeo, served as a static GitHub Pages site at `https://cmahadeo77.github.io`.

## What it is

A single-page profile covering payments strategy background, the Arikina agentic commerce work, open-source projects, engagement types, and a contact section.

## Files

| File | Purpose |
|---|---|
| `index.html` | Full page content (sections, markup, inline links) |
| `style.css` | All styling, including the reveal-on-scroll animation rules |
| `Arikina logo.jpg`, `Plai Oil.jpg` | Images referenced from the page |

Fonts are loaded from Google Fonts (Cormorant Garamond, Geist, Geist Mono).

## Local preview

No build step and no dependencies. Either open the file directly:

```bash
open index.html        # macOS; use xdg-open on Linux
```

or serve the folder so relative paths behave as they do on the live site:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

GitHub Pages serves the default branch (`main`) at the root. Pushing to `main` republishes the site.

## Editing notes

- Project links point at the `cmahadeo77` GitHub repositories; update them when a repo is renamed or archived.
- Keep the page as one HTML file plus one stylesheet. Add a build step only if the content outgrows this.

## Status

Live and maintained by hand. No tests; verify changes by previewing locally before pushing.
