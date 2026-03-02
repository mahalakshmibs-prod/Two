# PayZapp Search Prototype (PWA)

Static prototype with complete flow:
- Home page
- Pre-search page
- During search page
- Post-search with 6 variants (V1–V6)

## Run locally

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## Deploy to Netlify

1. Push this folder to a GitHub repo.
2. In Netlify: `Add new site` -> `Import from Git` -> select repo.
3. Build settings:
   - Build command: *(leave empty)*
   - Publish directory: `.`
4. Deploy.

## Deploy to GitHub Pages

1. Push to a GitHub repo.
2. In repo: `Settings` -> `Pages`.
3. Source: `Deploy from a branch`.
4. Branch: `main` (or your branch), folder: `/ (root)`.
5. Save and wait for the Pages URL.

## Phone/PWA install

1. Open deployed link on your phone in Chrome/Safari.
2. Use `Add to Home Screen`.
3. Launch from home screen for app-like full-screen view.

