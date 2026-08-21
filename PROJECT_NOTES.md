# KPR Holdings LLC — Site Notes

Static site (`index.html` + `styles.css`, no build step) for kpr-holdings.com.

## Business context
- Owner: Keegan P. Roodhouse, licensed insurance professional with Farm Bureau of Idaho, serving Northern Idaho and parts of Washington. Works alongside Janel Martin-Holmes, agent/owner of the Saint Maries office (named in the About section).
- Lines of business (site shows 4, real copy from owner): Personal Lines, Commercial Lines, Farm & Ranch, Life & Health.
- Future lines planned: real estate, apps, expanded life insurance.
- Contact: kroodhouse@idfbins.com · (208) 245-5568 · 832 Main Ave, Saint Maries, ID 83861 · LinkedIn: linkedin.com/in/keegan-roodhouse-a340532b9/

## Brand
- Colors: two reds (`--red-bright: #b3141c`, `--red-deep: #7a0e13`), black, grey, white — defined as CSS vars in `styles.css`.
- Fonts: Merriweather (headings), Libre Franklin (body), via Google Fonts.

## Current page structure
1. **Hero** — headline "Protecting what matters most."
2. **Lines of Business** (`#services`) — 4 full-height side-by-side columns (click to expand/collapse, toggle behavior; a `+`/`-` icon on each panel title reflects expanded state). Heading area above shows the full-color Farm Bureau logo (`farm-bureau-logo-full.png`), which scales/fades in from nothing as the user scrolls the section into view and holds at full size (only collapses again if they scroll back up past it) — scroll listener in `index.html`, styles in `.lines-logo`. Respects `prefers-reduced-motion` (shows static full-size logo, no animation). Old faint watermark version (`farm-bureau-logo.jpg`) is now unused — safe to delete.
3. **About** — Keegan / Farm Bureau of Idaho / Northern Idaho facts.
4. **Contact** — mailto/tel/map/LinkedIn cards, no backend form.

## Deployment status
- Git repo initialized locally, pushed to **github.com/KPRoodhouse/kpr-holdings-site** (main branch).
- Netlify connected to GitHub account, project deploy was in progress as of last session — confirm it published and grab the `*.netlify.app` URL.
- **Not yet done:** add `kpr-holdings.com` as a custom domain in Netlify + update DNS at the registrar.

## Open TODOs
- Confirm Netlify deploy succeeded; connect custom domain + DNS.
- Confirm owner is happy with the new full-color scroll logo (size, timing of expand/collapse); delete unused `farm-bureau-logo.jpg` once confirmed.
- There's a leftover empty duplicate repo on GitHub: `KPRoodhouse/KPR-Holdings.com` — owner hasn't said whether to delete it.
