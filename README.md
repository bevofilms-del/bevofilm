# BevoFilms — GitHub Pages + NocoDB starter

This frontend is a static Vite/React website. GitHub Pages hosts it; NocoDB is used to manage catalog data.

## Important security note
GitHub Pages is static hosting. Any `VITE_` variable is compiled into public browser code. **Do not put a NocoDB API token, secret, or admin credential in this repo or GitHub Actions.** Admin catalog edits should be done inside NocoDB. For live website reading, use a public, read-only JSON endpoint or a small backend/proxy that protects tokens. The frontend demo can run without an endpoint.

## Catalog fields
Suggested NocoDB table fields: `title`, `type` (Movie/Series), `year`, `genre`, `rating`, `seasons`, `poster`, `description`, `play_url`, `download_url`. For series, add a separate Episodes table with `series_id`, `season`, `episode`, `title`, and authorized `play_url`.

## Local preview
1. Install Node.js 20+
2. Run `npm install`
3. Run `npm run dev`

## GitHub Pages deployment
1. Upload the project files to a GitHub repository (not the ZIP itself).
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, select **GitHub Actions**.
4. The workflow at `.github/workflows/pages.yml` builds and deploys the site when you push to `main`.

## NocoDB connection
Set `VITE_NOCODB_PUBLIC_ENDPOINT` to a **public read-only JSON endpoint** that returns rows (either a JSON array or an object with `list`, `records`, or `data`). Endpoint fields are mapped to the catalog names listed above. If your NocoDB instance does not expose a safe public JSON endpoint, do not expose its API token; use a protected server-side proxy instead.

## Limits
The Admin button is a UI demo only and does not save records. Manage catalog entries in NocoDB. Playback/download buttons are placeholders until you add links to media you are authorized to distribute.
