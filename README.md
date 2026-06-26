# Ahmad Suhaili Portfolio

Static portfolio website prepared for Vercel deployment. The content highlights Ahmad Suhaili's mobile and frontend engineering experience, including BRI React Native work, Tencent eKYC iOS POC, AroundChess React Native UI revamp, and In-App Purchase handling.

## Stack

- HTML
- CSS
- Vanilla JavaScript
- No build step
- Vercel-ready static deployment

## Local Preview

Open `index.html` directly in your browser, or run a local server:

```bash
npx serve .
```

## Deploy to Vercel

### Option 1 — GitHub import

1. Create a new GitHub repository.
2. Upload all files from this folder.
3. Open Vercel.
4. Import the repository.
5. Framework preset: `Other`.
6. Build command: leave empty.
7. Output directory: leave empty or use `.`.
8. Deploy.

### Option 2 — Vercel CLI

```bash
npm i -g vercel
vercel
```

Use the current folder as the project root.

## Files

- `index.html` — main portfolio page
- `styles.css` — responsive styling
- `script.js` — year updater
- `assets/cv-ahmad-suhaili.pdf` — downloadable CV
- `assets/favicon.svg` — favicon
- `assets/og-image.svg` — social preview image
- `robots.txt` — crawler rule
- `sitemap.xml` — basic sitemap; replace `https://your-domain.vercel.app/` with the real production domain after deployment
- `vercel.json` — Vercel static configuration
