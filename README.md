# Sumayya Shahul — Portfolio

A single-file personal portfolio site (HTML + CSS, no build step, no dependencies besides Google Fonts).

## Run locally
Open `index.html` in a browser, or:

```bash
npx serve .
```

## Deploy

**GitHub Pages**
1. Create a repo named `sumayyashahul-git.github.io` (or any name).
2. Commit `index.html` to the `main` branch.
3. Settings → Pages → Source: `main` / root. The site goes live at `https://sumayyashahul-git.github.io/`.

**Vercel**
```bash
npx vercel --prod
```

## Editing
- Contact links live in the `#contact` section. Add your email and LinkedIn there.
- Projects are plain `<article class="card">` blocks in `#projects`; copy one to add more (for example a live demo URL once the Task Tracker is deployed).
- Light and dark themes follow the visitor's system setting.
