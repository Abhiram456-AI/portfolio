# Portfolio — Abhiram Durbhakula

Premium personal portfolio for **Abhiram Durbhakula** — AI Engineer & Machine Learning Researcher.
Senior Undergraduate, B.Tech Computer Science (AI & ML), GITAM (Bengaluru).

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FAbhiram456-AI%2Fportfolio&project-name=abhiram-portfolio&repository-name=portfolio)

Live preview deployable to any static host (Vercel, GitHub Pages, Netlify, Cloudflare Pages).

## Stack

- Semantic HTML5
- Tailwind-style design tokens via CSS custom properties
- Vanilla JS (IntersectionObserver reveals, smooth in-page nav)
- Geist Sans / Geist Mono (Google Fonts)
- Zero build step — open `index.html` directly or serve the folder.

## Run locally

```bash
python3 -m http.server 3000
# then open http://localhost:3000
```

## Sections

1. Hero
2. About
3. Selected Work — projects sourced from résumé and GitHub
4. Experience — internships (BITS Pilani · Dracon X · Google × AICTE)
5. Education — GITAM (Bengaluru) and prior schooling
6. Tech Stack
7. Contact

## Files

- `index.html` — markup and content
- `styles.css` — design system + components
- `script.js` — nav state, reveal observer, smooth scroll
- `vercel.json` — Vercel config (clean URLs, cache headers, security headers)

## Deploy to Vercel

**One-click:** use the **Deploy with Vercel** button above. It will:

1. Fork/clone this repo into your Vercel account
2. Detect it as a static site (no framework, no build step)
3. Serve `index.html` from the root with the cache + security headers from `vercel.json`

**From the CLI:**

```bash
npm i -g vercel
vercel link    # link this folder to a Vercel project
vercel         # preview deploy
vercel --prod  # production deploy
```

After the first deploy, every `git push` to `main` will auto-deploy.

## Links

- **Email** — abhiramdurbhakula06@gmail.com
- **LinkedIn** — https://www.linkedin.com/in/abhiram-durbhakula-685823293/
- **GitHub** — https://github.com/Abhiram456-AI
