# Habitly

Static HTML/CSS/JavaScript habit tracker. GitHub Pages deployment is configured through `.github/workflows/main.yml`.

## Deploy
1. Keep `index.html`, `sw.js`, `manifest.webmanifest`, and `icons/` in the repository root.
2. Push to the `main` branch.
3. In GitHub Settings → Pages, set the source to **GitHub Actions**.
4. Open the published HTTPS URL in Chrome.

Data is stored in the browser under `localStorage` key `habitly_data`. Export a JSON backup before changing browsers or clearing site data.
