# API Container

**Find the right API for your project — free or paid, at a glance.**

A free, open directory of **2,600+ APIs** built for students and indie builders. Browse by category, see which APIs are free, freemium, trial or paid, compare up to three side by side, test endpoints live, and jump straight to the official docs to grab your key.

No account. No affiliate links. No prices that go stale.

[![React](https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-5-646cff?logo=vite&logoColor=white)](https://vitejs.dev)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-000?logo=vercel&logoColor=white)](https://vercel.com)
[![APIs](https://img.shields.io/badge/APIs-2%2C617-2563eb)](data/apis.json)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/Fozaku/api-container/pulls)

![API Container home page](docs/screenshot-home.png)

## What you can do

- **Browse 2,617 APIs across 12 categories** — AI, Weather, Movies & TV, Finance, Maps, News, Education, Games & Fun, Developer Tools, Open Data, Images & Media, Health/Food/Sports.
- **Find free stuff fast** — filter by pricing (free, free tier + paid, free trial, paid, open source), no key, no credit card, works in the browser (CORS), or hosts third-party models. Filters live in the URL, so every view is shareable.
- **Compare up to 3 APIs** — a real shareable compare link (`/compare?ids=...`) with pricing, limits, model support and measured speed/uptime.
- **AI model intelligence** — see which models are free vs. paid on each AI provider, and rank model families by independent [Epoch AI](https://epoch.ai) benchmark data.
- **Test before you sign up** — copy-ready curl, JavaScript and Python snippets, plus a live "Run request" test on APIs with a public endpoint.
- **Saved APIs & Finder** — heart APIs to keep them in `/saved`, or answer three questions in `/finder` to get matching suggestions with reasons.
- **Honest data labels** — hand-checked entries always sort first; ~2,500 seeded entries from [public-apis](https://github.com/public-apis/public-apis) are clearly marked "not yet verified".

### Browse the directory

![API Container browse page](docs/screenshot-browse.png)

## Quick start

Requires **Node.js 20+**.

```bash
git clone https://github.com/Fozaku/api-container.git
cd api-container
npm install
npm run dev
```

Open <http://localhost:5173>.

| Command | What it does |
|---|---|
| `npm run dev` | Start the Vite dev server at `http://localhost:5173` |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run preview:single` | Build one self-contained HTML file that runs without a server |
| `npm start` | Serve the built app with `server.mjs` |

## Configuration

Copy `.env.example` to `.env`, or set the same variables in your Vercel project settings:

| Variable | Effect |
|---|---|
| `VITE_DATA_URL` | Raw URL of the `data` branch. Enables live uptime, speed graphs and dead-link hiding. |
| `VITE_CONTACT_EMAIL` | Adds a "Report a problem with this entry" link on API pages. |

Example:

```env
VITE_DATA_URL=https://raw.githubusercontent.com/Fozaku/api-container/data
VITE_CONTACT_EMAIL=you@example.com
```

## Deploy on Vercel

1. Import the repository on Vercel.
2. Choose the **Vite** framework preset (build command `npm run build`, output `dist`).
3. Add the optional environment variables above and deploy.

`vercel.json` already rewrites all routes to `index.html` for the client-side router and skips deployments from the `data` branch, where scheduled jobs write their results.

## How the data works

Everything the site displays lives in plain JSON under `data/`, so it can be edited by anyone:

| File | Purpose |
|---|---|
| `data/apis.json` | The API directory (pricing, key/card requirements, links, models, test endpoints) |
| `data/categories.json` | The 12 categories, slugs and icons |
| `data/ai-providers.json` | AI providers the scheduled benchmark tests |
| `data/intelligence.json` | Model intelligence data generated from Epoch AI benchmarks |

**Data quality rules** (full policy in [`PLAN.md`](PLAN.md)):

1. Hand-checked APIs (`u: 0`) always sort above seeded ones (`u: 1`).
2. An entry is promoted to hand-checked only after its links, pricing, free limits, card requirement and commercial-use terms are verified.
3. A weekly link check hides APIs that fail three checks in a row.
4. Prices are intentionally replaced by pricing **types** (`free`, `freemium`, `trial`, `paid`, `open`) because prices change too often to keep correct.
5. No affiliate links, no paid placement. Measurements come from GitHub Actions on free tiers and are labelled as such.

## Architecture

```
GitHub Actions (free, scheduled)
   benchmark / ai-benchmark / link-check / intelligence
        │ writes JSON
        ▼
branch "data"  (summary.json, link-status.json, results/*.json)
        │ read in the browser via VITE_DATA_URL
        ▼
React + Vite site on Vercel  ←  bundled data from data/apis.json
```

**Tech stack:** React 18 · React Router 6 · Vite 5 · Recharts · GSAP · Three.js · plain JSON data · GitHub Actions · Vercel.

## Project structure

```
data/                  All API data — edit apis.json and categories.json here
src/
  pages/               Home, Browse, ApiDetail, Compare, Saved, Finder, Intelligence, About
  components/          Cards, filters, charts, command palette, compare tray, 3D scene
  hooks/               Filter state, page title, reveal animations
  lib/                 Data loading, live data, filtering, favorites, compare, motion
scripts/               Benchmark, link-check and intelligence jobs + single-file preview build
.github/workflows/     Scheduled benchmark, link-check and intelligence updates
docs/                  Operations guide (OPS.md) and screenshots
legacy/api-container.html
                       Original single-file prototype, kept for reference
PLAN.md                Single source of truth: status, data rules, roadmap, progress log
```

## Contributing

Contributions are very welcome — especially **verifying APIs** and **adding missing free ones**.

- Add or fix an API in [`data/apis.json`](data/apis.json), or help verify seeded entries by confirming the link, pricing type, free limit, key/card requirement and commercial-use terms.
- For code changes, keep PRs focused. Run `npm run build` before opening one.
- Read [`PLAN.md`](PLAN.md) first for the data model, roadmap and current priorities.
- See [`docs/OPS.md`](docs/OPS.md) for the scheduled benchmark and link-check setup.

If this project saved you some time, a ⭐ helps other students find it.

## Credits

- **Model intelligence:** [Epoch AI](https://epoch.ai), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Initial API seeds:** [public-apis](https://github.com/public-apis/public-apis) (unverified entries are labelled).
- Every API links to its own official site and docs. API Container does not sell or resell any API.
