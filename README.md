# BypassAI Frontend

> Professional AI text humanizer landing site — Academic Editorial design style, deployed on Cloudflare Pages.

🌐 **Live**: https://bypass-ai.pages.dev (production) · https://58d13522.bypass-ai.pages.dev (latest preview)

## Pages

| Route | Description |
|-------|-------------|
| `/` | Hero · Free AI Score Checker · Mode Selector · Humanize Input · How It Works · Features · Before/After · Pricing cards · FAQ · CTA |
| `/pricing` | Three-plan comparison · Mode comparison · Feature matrix · Pricing FAQ |
| `/academic` | Guardrail 4-layer pipeline · Before/After demo · Pipeline steps · Use cases · Academic disclaimer |

## Tech Stack

- **Framework**: Next.js 16 (App Router) with `output: "export"` (static export)
- **Language**: TypeScript
- **Styling**: Pure CSS (no Tailwind / no CSS-in-JS)
- **Fonts**: Libre Baskerville · DM Sans · JetBrains Mono (Google Fonts)
- **Hosting**: Cloudflare Pages
- **CI/CD**: Auto-deploy from this repo's `main` branch

## Design System

| Token | Value | Use |
|-------|-------|-----|
| `--bg-warm-white` | `#faf8f3` | Page background |
| `--ink-forest` | `#1a3a2a` | Primary text / dark surfaces |
| `--brass-gold` | `#c8a96e` | Accents · borders · badges |
| Guardrail cream | `#faf5eb` | Academic / safety callouts |

Editorial visual style — intentionally **not** Dark SaaS. Headings in Libre Baskerville, body in DM Sans, monospace in JetBrains Mono.

## Project Structure

This repository contains the **built static export** — the deployment artifact that Cloudflare Pages serves.

```
.
├── index.html              # Home page
├── pricing/index.html      # Pricing page
├── academic/index.html     # Academic page
├── _next/static/...        # Compiled JS / CSS chunks
├── __next.*.txt            # Next.js prerender metadata
└── file.svg, globe.svg, ... # Static assets
```

The source (Next.js project before `next build`) is not in this repo. To modify content, edit the source and re-export.

## Development

This repo only holds the **deployment artifact**. For development, the canonical source should be a separate Next.js project that builds into this directory layout.

```bash
# In the source project:
npm run build          # produces /out
# copy /out/* into this repo, commit, push
```

## Deployment

- **Provider**: Cloudflare Pages
- **Project**: `bypass-ai`
- **Source**: GitHub → `yufe99/bypass-ai-frontend` (branch: `main`)
- **Build command**: _none_ (static export committed directly)
- **Output directory**: `/` (repo root)

Pushing to `main` triggers an automatic production deployment.

## License

© BypassAI.online. All rights reserved.