# AURORA

A bilingual, responsive static project website for the AURORA industrial edge gateway concept.

## Publish on GitHub Pages

1. Create a public repository named `aurora` (or another name of your choice).
2. Upload the contents of this archive, keeping `index.html`, `styles.css`, `script.js`, `assets/` and `.nojekyll` at the repository root. Commit to `main`.
3. Go to **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, then `main` and `/(root)`, and save.
4. Once deployment succeeds, open the URL shown in Pages settings, typically `https://YOUR-USERNAME.github.io/aurora/`. Use the confirmed URL for the badge QR code.

[Official GitHub Pages instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Local preview

Open `index.html` in a browser, or run `python3 -m http.server 8000` from this folder and open `http://localhost:8000/`. No npm, backend, or external libraries are required.

## Files

- `index.html`: site content and layout
- `styles.css`: visual styling and responsive layouts
- `script.js`: language switching, interactive educational simulation, calculator
- `assets/`: original embedded brand imagery extracted into standalone files and a browser favicon
- `.nojekyll`: disables Jekyll processing

## Before publishing

Review the project text and team details for public release. The browser simulation is an educational demonstration, not the research simulation; the calculator is an estimate based on its displayed assumptions. No private project files or raw research data are included in this package.
