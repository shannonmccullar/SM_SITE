# SM_Site

Personal site for Shannon McCullar — calm, literary essays on transformation, coaching, and living with greater discernment.

**Stack:** Astro (static) · Markdown content · Hostinger hosting

## Project docs

| File | Purpose |
|------|---------|
| [BRAND-GUIDE.md](./BRAND-GUIDE.md) | Colors, typography, voice (canonical) |
| [DESIGN-SYSTEM.md](./DESIGN-SYSTEM.md) | Layout and interaction patterns |
| [Site-Brief.md](./Site-Brief.md) | Audience, goals, constraints |
| [CONTENT-MAP.md](./CONTENT-MAP.md) | Page list and purpose |

## Prerequisites

Install [Node.js 20+](https://nodejs.org/) if you don't have it:

```bash
node --version   # should print v20.x or higher
```

## Development

```bash
npm install
npm run dev
```

Open [http://localhost:4321](http://localhost:4321).

## Build

```bash
npm run build    # outputs to dist/
npm run preview  # preview the production build locally
```

## Adding an essay

1. Copy `src/content/essays/_template.md` to a new slug-style filename
2. Fill in frontmatter (`title`, `date`, `excerpt`, `topic`, set `draft: false`)
3. Write in Markdown below the front matter
4. Commit and push:

```bash
git add src/content/essays/your-essay.md
git commit -m "Add essay: Your Title"
git push
```

## Deployment (Hostinger)

**On every push to `main`:** GitHub Actions builds the site automatically.

**To deploy to Hostinger:**

1. In GitHub → Settings → Secrets → Actions, add:
   - `FTP_SERVER` — your Hostinger FTP hostname
   - `FTP_USERNAME` — FTP username
   - `FTP_PASSWORD` — FTP password

2. In GitHub → Actions → **Build and Deploy** → **Run workflow** (manual trigger)

When you're ready for auto-deploy on every push, we can enable that in the workflow.

Alternatively, build locally and upload `dist/` to `public_html` via Hostinger File Manager.

## Repo

[github.com/shannonmccullar/SM_SITE](https://github.com/shannonmccullar/SM_SITE)
