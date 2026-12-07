# RollingCat Website

The public marketing/portfolio site for **RollingCat Software** —
the solo software brand of Ahmet Abdullah Gültekin.

Live: **https://rollingcatsoftware.com**

## What it is

A single, hand-written `index.html` (~110 KB) with all CSS and JavaScript
inline. **No framework, no bundler, no build step** — the simplicity is the
product statement. Supporting files:

| File | Purpose |
|------|---------|
| `index.html` | The entire site (inline CSS + JS) |
| `.htaccess` | Security headers (incl. CSP), caching, gzip |
| `sitemap.xml` | URL + image + hreflang sitemap |
| `robots.txt` | Crawl directives |
| `og-image.png` | 1200×630 social card |
| `humans.txt` | Authorship credits |
| `security.txt` + `.well-known/security.txt` | RFC 9116 security contact |
| `ROADMAP.md`, `TODO.md` | Planning docs (excluded from deploy) |

## Features

- **Bilingual (EN/TR)** via an inline `data-en` / `data-tr` toggle, persisted
  to `localStorage`, with `navigator.language` first-visit detection and a
  per-language `<title>` swap. Strings are kept at EN/TR parity.
- **SEO**: canonical + hreflang (x-default/en/tr on one URL), OG + Twitter
  cards, four JSON-LD blocks (Person, Organization, WebSite, ProfilePage),
  `robots.txt`, `sitemap.xml`.
- **Accessibility**: skip link, keyboard-navigable nav with `aria-expanded`
  mobile menu and a language-aware `aria-label` on the toggle, decorative
  emoji marked `aria-hidden`, `:focus-visible` rings, WCAG-AA text contrast,
  and a **no-JS / reduced-motion fallback** — scroll-reveal content stays
  fully visible when JavaScript is disabled (the hidden state is gated on an
  `html.js` class set before paint).
- **Performance**: only the font weights actually used (400/500/600/700) are
  requested with `display=swap`.
- **Privacy**: fonts are served from **Bunny Fonts** (`fonts.bunny.net`), an
  EU-hosted, cookieless, GDPR/KVKK-compliant drop-in for Google Fonts — no
  visitor IP is transferred to Google. No analytics, no third-party JS.

## Deployment

The site is deployed to the production web host as a static site.

### Manual deploy (fallback)

If the workflow cannot reach the server, run the same steps from a host with
SSH access to the production server: pull the latest `master` and rebuild the
container.

```bash
git pull origin master
docker compose -f docker-compose.prod.yml up -d --build
```

### Automatic deploy (best-effort)

`.github/workflows/deploy-hetzner.yml` runs on push to `master`. It connects to
the production server with the `VPS_HOST`, `VPS_USER` and `VPS_SSH_KEY`
repository secrets, pulls the latest code and rebuilds the container behind
Traefik. If the runner cannot reach the server, run the manual fallback above
from a host with access.

### After every deploy

Browser-verify the live site: the change renders, the **EN/TR toggle works**,
and there are no console errors. The site is low-risk static, but the live
page is the brand's front door — confirm it visually.

## Branch / PR conventions

- Default branch: **`master`**. Branch protection requires 1 review
  (admin bypass allowed for the solo owner).
- Always pass the repo flag to `gh`:
  `gh ... -R ahmetabdullahgultekin/rolling-cat`.
- Content changes that touch the live page can be merged + deployed once
  browser-verified.

## Planning

- `TODO.md` — prioritized backlog (P0–P3).
- `ROADMAP.md` — long-range vision, phases, and the professionalization plan.
