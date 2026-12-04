# Neon SEO & Performance Optimization Report

Target site: **https://aravaconstrucciones.com** (`hostinger-deploy` static site + commit `4dee7ae`).  
Branch: `seo/neon-optimizations` (base: `hostinger-deploy`, built on top of `fix/home-json-ld`).

---

## Summary of Changes

### 1. Meta Titles, Descriptions, Open Graph & Headings
- Expanded concise internal page `<title>` and `<meta name="description">` tags into descriptive, local-intent titles (51–59 chars) and descriptions (143–156 chars) using only facts already published on the site, keeping `og:title` and `og:description` synchronized on all six public pages:
  - `/` — `Aravá Construcciones · Vivienda nueva en Armenia y Circasia`
  - `/nosotros` — `Nosotros · Constructora en Armenia, Quindío · Aravá`
  - `/proyectos` — `Proyectos · Vivienda nueva en Armenia y Circasia · Aravá`
  - `/portafolio` — `Portafolio · Obras entregadas en Armenia y Pereira · Aravá`
  - `/compra-exterior` — `Compra vivienda en el Quindío desde el exterior · Aravá`
  - `/contacto` — `Contacto · Salas de ventas en Armenia y Circasia · Aravá`
  - `404.html` — `Página no encontrada · Aravá Construcciones` (keeps `noindex`).
- Clarified homepage headings: updated the primary `<h1>` to `Vivienda nueva en el Quindío` and the historical carousel `<h2>` to `Obras de nuestra trayectoria` to clearly differentiate active sales projects (`proyectos.html`) from delivered portfolio works (`portafolio.html`).

### 2. Internal Links & Anchors
- Verified all Montes de Bremen links point to `https://montesdebremen.com/es` (zero legacy Vercel URLs).
- Added semantic `id` anchors to all 19 portfolio works on `portafolio.html` (`#san-simon` … `#clinica-el-prado`) with `scroll-margin-top: 108px` in `css/site.css`, and updated all 19 footer "Portafolio / Trayectoria" links across all 7 HTML files to jump directly to each project card.
- Added contextual internal cross-links:
  - `index.html`: added a `Conoce nuestra historia` CTA (`nosotros.html`) under the trajectory metrics.
  - `proyectos.html`: added sales-room CTAs (`contacto.html#visitanos`) for Montes de Bremen and Hito 18, plus a contextual link to `compra-exterior.html`.
  - `compra-exterior.html`: linked Hito 18 (`proyectos.html#hito18`) and Montes de Bremen (`proyectos.html#bremen`) in step 01.
  - `contacto.html`: linked Hito 18, Montes de Bremen, and `compra-exterior.html` inside the WhatsApp sales section (with accessible `--sage` hover contrast on dark surfaces in `css/site.css`).
  - `portafolio.html`: linked the trajectory intro to `nosotros.html`.
- Preserved `*.html` internal links per `README.md` so disk/`python3 -m http.server` previews continue to work, while keeping pretty URLs (without `.html` or trailing slash) in `canonical`, `og:url`, `sitemap.xml`, and JSON-LD. *(Note: if Hostinger-only clean URLs are desired later, internal links can be switched to `/`, `/nosotros`, etc. alongside a `.htaccess` `/*.html` → `/*` 301 rule so `/index.html` links avoid a 301 hop.)*

### 3. Technical SEO (`canonical`, `sitemap.xml`, `robots.txt`, `.htaccess`)
- Verified all 6 public pages carry matching pretty-URL `canonical` and `og:url` tags (`/`, `/nosotros`, `/proyectos`, `/portafolio`, `/compra-exterior`, `/contacto`).
- Updated `sitemap.xml` with truthful `<lastmod>2026-12-04</lastmod>` timestamps on all 6 canonical pretty URLs.
- Kept `robots.txt` (`Allow: /` + `Sitemap: https://aravaconstrucciones.com/sitemap.xml`) and `.htaccess` completely intact.

### 4. Structured Data (JSON-LD) & Local SEO
All JSON-LD blocks use strictly facts visible on each page — no `sameAs` social URLs, no invented company headquarters street address, no invented hours/emails/reviews.
- `index.html`: extended PR #1's `WebSite` + `GeneralContractor` (`Aravá Construcciones S.A.S.`, NIT `901.575.973-7`, Armenia/Quindío base, sales WhatsApp `+57-313-625-9484` / `https://wa.me/573136259484`) with `areaServed` (Armenia, Circasia, Quindío), raster `image` (`hero-poster.jpg`, keeping `logo` as `arava-logo.svg`), top-level `telephone`, and a linked `WebPage` node.
- `nosotros.html`: added `AboutPage`, `BreadcrumbList`, and `GeneralContractor` reference.
- `proyectos.html`: added `CollectionPage`, `BreadcrumbList`, and `ItemList` with `ApartmentComplex` entries for Montes de Bremen (`https://montesdebremen.com/es`) and Hito 18 (`https://hito18.com`, project location `Carrera 18 # 29 Norte, Armenia`).
- `portafolio.html`: added `CollectionPage`, `BreadcrumbList`, and `ItemList` of the 19 listed trajectory works with their fragment URLs.
- `compra-exterior.html`: added `WebPage`, `BreadcrumbList`, `HowTo` (the 4 visible steps), and the 2 clearly labelled sales points (`Place`).
- `contacto.html`: added `ContactPage`, `BreadcrumbList`, `GeneralContractor` reference, and the 2 sales rooms modelled as clearly labelled sales points (`Place`: `Sala de ventas en Armenia — Hito 18` at `Carrera 18 #29 Norte 00, Hito 18 Coliving Studios` and `Sala de ventas en Circasia — Montes de Bremen` at `Cl. 6 #15-25, junto a la Casa de la Cultura`, with their exact Google Maps `hasMap` URLs).

### 5. Images, Alt Text, Lazy Loading & Core Web Vitals
- **`favicon.svg`**: removed 56 paths clipped outside `viewBox="238 284 430 416"` (invisible subtitle/wordmark glyphs), reducing size from **47.6 KB → 0.9 KB (-98.1%)** with zero pixel difference verified via headless Chrome render comparison. Official brand SVGs in `assets/brand/` were left untouched per `README.md`.
- **Responsive WebP variants & compression**:
  - Added mobile vertical hero variants (`hero-vertical-{640,820,1024}.webp`, `night-vertical-640.webp`, `pool-vertical-640.webp`).
  - Added desktop intermediate `1360w` hero/project variants (`hero-1360`, `courtyard-1360`, `night-1360`, `terrace-1360`, `environment-1360`, `pool-1360`, `torre-noche-1360`) bridging the `1024w` → `1600w` gap for 1280–1366 px screens.
  - Added `480w` gallery/card variants (`pool-480`, `interior-480`, `terrace-480`, `hito-18-torre-noche-480`, `coworking-480`, `hito-18-piscina-480`, `bremen-conjunto-480`).
  - Re-encoded heavy Bremen square/conjunto renders (`hero-cuadro-{640,820}`, `courtyard-cuadro-{640,820}`, `bremen-conjunto-{640,768}`) from their largest sources with WebP `method=6`, and lightly optimized `assets/salas/tarjeta-armenia.webp` and `tarjeta-circasia.webp` in place (preserving the single-file 960×640 workflow documented in `README.md`).
- **Alt text & `decoding="async"`**:
  - Kept brand logo `alt="Aravá Proyectos & Construcciones"` and illustrative render descriptions on sales room cards intact.
  - Enriched hero, gallery, and portfolio `alt` attributes with project names and cities already shown on the page; made the 12 team portraits on `nosotros.html` distinct (`1 de 12` … `12 de 12`) without inventing names or roles.
  - Added `decoding="async"` to all non-LCP images across all 7 HTML files.
- **Core Web Vitals (`js/site.js`, `css/site.css`, font preloads)**:
  - Eliminated initial forced synchronous reflows in `js/site.js` by reading `window.scrollY` before mutating `<html>` classes and deferring the floating WhatsApp `IntersectionObserver` measurement into `requestAnimationFrame` before toggling `.is-hidden`.
  - Changed homepage hero slide 2–5 hydration in `js/site.js` from eager batch-loading all 4 hidden slides on `window.load` to just-in-time hydration of the next slide shortly before transition (or immediately on dot click), and deferred desktop hero video loading to idle time (`requestIdleCallback`).
  - Added `<link rel="preload" as="font" type="font/woff2" crossorigin>` for the two local WOFF2 fonts (`gantari-latin.woff2`, `open-sans-latin.woff2`) and metric-adjusted fallback `@font-face` rules (`Gantari Fallback`, `Open Sans Fallback`) in `css/site.css`, reducing CLS to `0` across all pages.

---

## Lighthouse Measurements (Local Static Server)

Measured with **Lighthouse 13.7.0** (`--chrome-flags="--headless=new --no-sandbox --disable-gpu"`) against a local Python static server with pretty-URL resolution (note: local `http.server` does not emit LiteSpeed gzip/brotli or `.htaccess` cache headers, so live Hostinger transfer sizes will be smaller still).

### Mobile (default Lighthouse simulated 4G / Moto G Power)

| Page | Perf (Before → After) | A11y | Best Practices | SEO | LCP (Before → After) | TBT (Before → After) | CLS (Before → After) | Transfer KB (Before → After) | Forced Reflow |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `/` | 100 → **100** | 100 | 100 | 100 | 1.1 s → 1.2 s | 0 ms → **0 ms** | 0 → **0** | 1218 → **862 KB** (-29%) | Pass → **Pass** |
| `/nosotros` | 94 → **96** | 100 | 100 | 100 | 3.1 s → **2.9 s** | 0 ms → **0 ms** | 0 → **0** | 537 → **480 KB** (-11%) | Pass → **Pass** |
| `/proyectos` | 98 → **98** | 100 | 100 | 100 | 2.4 s → 2.4 s | 50 ms → **0 ms** | 0.008 → **0** | 635 → **578 KB** (-9%) | Fail → **Pass** |
| `/portafolio` | 100 → **99** | 100 | 100 | 100 | 1.7 s → 1.9 s | 0 ms → **0 ms** | 0.001 → **0** | 453 → **415 KB** (-8%) | Pass → **Pass** |
| `/compra-exterior` | 95 → **96** | 100 | 100 | 100 | 3.0 s → **2.8 s** | 0 ms → **0 ms** | 0.001 → **0** | 558 → **476 KB** (-15%) | Pass → **Pass** |
| `/contacto` | 97 → **98** | 100 | 100 | 100 | 2.5 s → **2.4 s** | 110 ms → **0 ms** | 0 → **0** | 629 → **579 KB** (-8%) | Fail → **Pass** |

### Desktop (`--preset=desktop`)

| Page | Perf (Before → After) | A11y | Best Practices | SEO | LCP (Before → After) | TBT (Before → After) | CLS (Before → After) | Transfer KB (Before → After) | Forced Reflow |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `/` | 100 → **100** | 100 | 100 | 100 | 0.3 s → 0.3 s | 10 ms → **0 ms** | 0 → **0** | 6794 → **6022 KB** (-11%) | Fail → **Pass** |
| `/nosotros` | 100 → **100** | 100 | 100 | 100 | 0.8 s → **0.7 s** | 0 ms → **0 ms** | 0 → **0** | 794 → **632 KB** (-20%) | Pass → **Pass** |
| `/proyectos` | 100 → **100** | 100 | 100 | 100 | 0.7 s → **0.6 s** | 0 ms → **0 ms** | 0.002 → **0** | 729 → **497 KB** (-32%) | Pass → **Pass** |
| `/portafolio` | 100 → **100** | 100 | 100 | 100 | 0.5 s → **0.4 s** | 0 ms → **0 ms** | 0.001 → **0** | 496 → **427 KB** (-14%) | Pass → **Pass** |
| `/compra-exterior` | 99 → **100** | 100 | 100 | 100 | 0.9 s → **0.7 s** | 0 ms → **0 ms** | 0.001 → **0** | 884 → **694 KB** (-21%) | Pass → **Pass** |
| `/contacto` | 100 → **100** | 100 | 100 | 100 | 0.7 s → **0.6 s** | 0 ms → **0 ms** | 0 → **0** | 704 → **588 KB** (-16%) | Pass → **Pass** |

### Deployment Note
When preparing the Hostinger deployment ZIP (per `README.md`), include the newly added WebP variants in `assets/bremen/` and `assets/hito18/` along with the updated HTML, CSS, JS, `favicon.svg`, and `sitemap.xml`, and purge the Hostinger CDN cache after upload.
