# CLAUDE.md — rollingcat-website

Guidance for AI agents (and humans) working in this repo. Read this first.

## What this is

The public marketing/portfolio site for **RollingCat Software**
(https://rollingcatsoftware.com) — the solo software brand of Ahmet Abdullah
Gültekin. It is **one hand-written `index.html`** (~110 KB) with **all CSS and
JavaScript inline**. No framework, no bundler, no build step, no runtime
dependency. The simplicity is the product statement.

## Hard constraints (do not violate)

- **Keep it static. NEVER dockerize this site.** Explicit owner rule — it stays
  a static file set on Hostinger shared hosting. No containers, no server-side
  runtime, no Node/PHP backend.
- **No build step / no framework** unless a review explicitly calls for one and
  it's low-risk. New capability is added as inline HTML/CSS/JS. (A *build-time-
  only* static generator is a deliberate future option — see ROADMAP Phase 6 —
  but the deployed output must stay plain static files.)
- **Bilingual parity.** Every user-facing string ships an EN + TR pair via the
  inline `data-en` / `data-tr` toggle. Keep the counts balanced on every
  content PR (currently 113 / 113 — check with
  `grep -o data-en index.html | wc -l` vs `data-tr`).
- **Reversible changes.** This is the brand's front door. Prefer one-line,
  easily-revertible edits; browser-verify before merging.

## Repository layout

| File | Purpose | Ships to live host? |
|------|---------|---------------------|
| `index.html` | The entire site (inline CSS + JS) | **yes** |
| `.htaccess` | Security headers (incl. CSP), caching, gzip | **yes** |
| `sitemap.xml`, `robots.txt` | Crawl directives | **yes** |
| `og-image.png` | 1200×630 social card | **yes** |
| `humans.txt`, `security.txt`, `.well-known/security.txt` | Credits + RFC 9116 | **yes** |
| `.github/workflows/deploy-hetzner.yml` | Automatic deploy | no (excluded) |
| `README.md`, `CLAUDE.md`, `ROADMAP.md`, `TODO.md` | Project docs | **no** (excluded) |
| `docs/` | Review / planning docs | **no** (excluded) |

## Deploy mechanism

- **Primary path: `.github/workflows/deploy-hetzner.yml`** on push to `master`.
  It connects to the production server with the `VPS_HOST`, `VPS_USER` and
  `VPS_SSH_KEY` secrets, pulls the latest code and rebuilds the container.
- **Fallback:** if the runner cannot reach the server, run the same steps from
  a host with SSH access: `git pull origin master` and
  `docker compose -f docker-compose.prod.yml up -d --build`.
- **What ships:** the Docker image copies the repository and removes
  `Dockerfile`, `nginx.conf`, `docker-compose.prod.yml`, `.dockerignore`,
  `deploy.sh`, `CLAUDE.md`, `README.md`, `ROADMAP.md`, `TODO.md`, `LICENSE`,
  `docs`, `.github`, `.gitignore` and `.htaccess` before serving. Planning docs
  never reach the live site; keep new root-level docs out of the image by
  adding them to that removal list.

## `.htaccess` quoting gotcha (IMPORTANT)

Hostinger's Apache **leaks literal backslashes** into `Header` directive values
when you use escaped inner quotes. When editing `.htaccess` `Header` lines, use
a **single double-quoted outer delimiter with no escaped inner quotes**. The
CSP value is the canonical safe example: its directives use *single* quotes for
keywords (`'self'`, `'unsafe-inline'`) inside one pair of double quotes — never
write `\"...\"` inside a header value.

## Stack notes

- **Fonts:** Bunny Fonts (`fonts.bunny.net`) — a GDPR/KVKK-compliant, EU-hosted,
  cookieless drop-in for Google Fonts (same `css2?family=...` API; no visitor IP
  sent to Google). Both the font CSS and woff2 files come from the one
  `fonts.bunny.net` origin, which is therefore listed in the CSP `style-src` and
  `font-src`. Only the weights actually used are requested (400/500/600/700) with
  `display=swap`. (Self-hosting woff2 is the deeper Phase 4 option if SRI /
  zero-third-party is ever required.)
- **No third-party JavaScript** is loaded from any CDN — zero versioned-library
  CVE surface.
- **SEO:** canonical + hreflang (x-default/en/tr on one URL), OG + Twitter cards
  (with `image:alt`), four JSON-LD nodes (Person/Organization/WebSite/
  ProfilePage). Keep `sitemap.xml` `lastmod` and JSON-LD `dateModified` wired to
  real change dates.
- **a11y:** skip link (surfaced on focus), `aria-expanded`/`aria-controls`
  mobile menu, language-aware toggle `aria-label`, `aria-hidden` decorative
  icons, `:focus-visible` rings, WCAG-AA text contrast, and a **no-JS /
  reduced-motion fallback** (scroll-reveal content stays visible when JS is off —
  the hidden state is gated on an `html.js` class set before paint). Preserve
  all of this when editing.

## Working conventions

- Default branch: **`master`**. Branch protection requires 1 review; admin
  bypass is allowed for the solo owner. No CI gate.
- Always pass the repo flag to `gh`: **`gh ... -R ahmetabdullahgultekin/rolling-cat`**.
- Conventional commits. End every commit message with the required
  `Co-Authored-By` trailer.
- **Browser-verify every live change** (renders, EN/TR toggle works, no console
  errors) before considering it done.
- See `ROADMAP.md` for the phased plan and `TODO.md` for the prioritized backlog.
