# Deploy the Freefall website on Vercel

This repository ships two different things:

| What | Where | Can Vercel host it? |
| --- | --- | --- |
| The **Freefall app** (macOS app, Windows/Linux preview clients, Python brain) | `app/`, `clients/`, `src/` | **No.** It is a desktop agent that reads your screen and injects clicks. Vercel only runs static files and short-lived server functions, it has no screen, no microphone and no user session. The app is distributed as a DMG / MSI / AppImage from [Releases](https://github.com/walidboulanouar/freefall/releases). |
| The **Freefall website** (landing page, comparisons, privacy page, `install.sh`, `llms.txt`) | `docs/` | **Yes.** It is plain static HTML/CSS, no build step. This is what `vercel.json` deploys. |

`vercel.json` at the repository root already wires this up: framework `Other`,
output directory `docs`, no build command, directory-style URLs
(`trailingSlash: true`, so `docs/foo/index.html` is served at `/foo/` and its
relative `../style.css` links keep working), `nosniff` / referrer-policy /
permissions-policy headers, and a one-day cache on `/assets/*`.
Vercel picks up `docs/404.html` as the not-found page automatically.

## Option A — import the Git repository (recommended)

1. Push this branch to GitHub (it is `arena/7157ad27-freefall-krish` in the
   `krishnalab14-dot/freefall-krish` fork).
2. Open <https://vercel.com/new> and pick **Import Git Repository** →
   `krishnalab14-dot/freefall-krish`.
3. Leave every build setting on its default:
   - **Framework Preset:** `Other`
   - **Root Directory:** `./`
   - **Build Command:** empty
   - **Output Directory:** empty (the `outputDirectory` in `vercel.json` wins)
   - **Install Command:** empty
4. Press **Deploy**. Every later push to the branch produces a new preview
   deployment; a merge to the production branch produces the production one.

If Vercel's dashboard refuses an empty build command for this project, type
`echo "static site, no build"` — it costs a second and changes nothing.

## Option B — Vercel CLI from your machine

```bash
npm i -g vercel        # or use npx
cd freefall
vercel login
vercel                 # preview deployment, prints the URL
vercel --prod          # production deployment
```

`.vercelignore` keeps the app, clients, tests and benchmark files out of the
upload, so the CLI only ships `docs/` and the config.

## Option C — let an agent deploy it

Connect Vercel in Arena and ask the agent to deploy `krishnalab14-dot/freefall-krish`
to a project named `freefall-site`. The agent deployment settings are the same as
Option A: framework `Other`, no build command, output directory `docs`.

## After the first deploy

- **Own domain:** Vercel → Project → Settings → Domains → add it, then point the
  DNS record at Vercel. Nothing in `docs/` needs to change for the pages to work.
- **Canonical URLs:** every page still declares
  `https://walidboulanouar.github.io/freefall/` as its canonical URL (that is the
  upstream site the pages were written for), and `robots.txt` and `sitemap.xml`
  point there too. To make this deployment the canonical copy on its own domain,
  replace the base URL everywhere first:

  ```bash
  grep -rl "walidboulanouar.github.io/freefall" docs \
    | xargs sed -i.bak "s#https://walidboulanouar.github.io/freefall#https://YOUR-PROJECT.vercel.app#g"
  find docs -name "*.bak" -delete
  ```

  Then update `<lastmod>` in `docs/sitemap.xml` if you changed the pages.
- **Downloads** stay on GitHub Releases: the site links to
  `https://github.com/walidboulanouar/freefall/releases/...` and `install.sh`
  fetches release assets from there. Hosting `install.sh` on Vercel works, but the
  binaries it downloads are not built by Vercel.

## Note on publishing a fork

The pages in `docs/` describe themselves as the only official Freefall site and
warn readers about look-alike mirrors. A copy served from a different domain is a
third-party mirror: keep the canonical URLs pointing upstream (the default) if
you deploy it publicly, and do not change the wording to claim the official site.
Vercel free-plan deployments are also public unless you enable deployment
protection in the project settings.
