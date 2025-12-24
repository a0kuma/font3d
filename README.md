# ChenYuluoyan Thin particle demo

Local demo that serves the `ChenYuluoyan-2.0-Thin.ttf` font and previews its outlines as a WebGL point-cloud stroke with `opentype.js`.

## Run

- `npm start` — starts the static server on http://localhost:48487 and serves `public/index.html`.

## Notes

- Font and license are stored in `public/fonts/`.
- Edit text, font size, stroke color/width, particle density, noise, and particle size in the UI. Toggle stroke visibility and the particle system independently; particles animate with Gaussian jitter while keeping the glyph centered.
- `settings.json` defines min/max/step/default values for all adjustable parameters and is loaded by the page on start.

## Deploy to GitHub Pages

1. Create an empty GitHub repo (UI or `gh repo create <name> --public`) and push this project with a `main` branch.
2. In the repo, go to Settings → Pages and set the source to **GitHub Actions**.
3. Push to `main` (or run the workflow manually). The workflow at `.github/workflows/pages.yml` copies `settings.json` into `public/` and publishes that folder via Pages.
4. The deployed URL will be exposed in the workflow logs (and the `github-pages` environment once the first deploy succeeds).
