# gsfl-old-site — archived OLD getsoldfl.com front-end (design reference)

This repo is an **archived static capture of the OLD getsoldfl.com WordPress / Elementor
front-end**, captured **2026-06-04**. It exists purely as **design reference** — in
particular as **input for Google Stitch**, which had trouble working from screenshots and
needed the actual HTML/CSS/JS.

> ⚠️ This is **NOT** the live production site. The live `getsoldfl.com` now serves a new
> Astro/Cloudflare Pages build (a separate repo). This capture is the *previous*
> WordPress site, preserved here for reference only. Nothing in this repo is deployed.

## What this is

- **Source**: OLD WordPress/EasyWP site (meta generator: WordPress 7.0, Elementor 3.26.4,
  Site Kit by Google), captured from the origin IP while it still served the WP build.
- **Capture method**: `wget --mirror --page-requisites --convert-links --adjust-extension`
  (HTML + CSS + JS + fonts + images, links rewritten for offline viewing) plus headless
  Chrome full-page screenshots.
- **Secret audit**: the captured content was audited before publishing — it is rendered
  public marketing HTML and contains **no API tokens, keys, credentials, or private
  endpoints**. Public analytics identifiers (Google Tag Manager, Facebook Pixel
  `1409577270205427`) and standard public WordPress REST artifacts (`wp-json` oembed
  nonces, `admin-ajax.php`) are present and are intentionally kept — these are public by
  design and are not secrets.

## Contents

| Path | What |
|------|------|
| `mirror/` | Offline-rewritten wget mirror (HTML + CSS + JS + fonts + images). 7 pages. |
| `screenshots/` | Full-page PNGs — 7 pages × 2 viewports (desktop `*-1440.png` / mobile `*-390.png`). |
| `page-inventory.txt` | Source page list (from the Yoast sitemap). |
| `CAPTURE-NOTES.txt` | Capture provenance + sanity checks proving this is the OLD WP design. |

## The 7 pages (route → on-disk HTML path)

Point Stitch / your tooling straight at these files:

| Route | HTML file |
|-------|-----------|
| `/` | `mirror/getsoldfl.com/index.html` |
| `/how-it-works/` | `mirror/getsoldfl.com/how-it-works/index.html` |
| `/how-we-buy-houses/` | `mirror/getsoldfl.com/how-we-buy-houses/index.html` |
| `/we-buy-houses-fort-lauderdale/` | `mirror/getsoldfl.com/we-buy-houses-fort-lauderdale/index.html` |
| `/about/` | `mirror/getsoldfl.com/about/index.html` |
| `/lead/` | `mirror/getsoldfl.com/lead/index.html` |
| `/privacy-policy/` | `mirror/getsoldfl.com/privacy-policy/index.html` |

> Note: `mirror/` also contains wget artifacts — `index.html?p=NNN.html` permalink
> variants and a `www.getsoldfl.com/index.html` duplicate of the home page. The canonical
> page paths are the seven listed above.

## Viewing locally

The mirror's links are rewritten for offline use, so you can open the HTML files directly
in a browser, or serve the directory:

```sh
cd mirror/getsoldfl.com && python3 -m http.server 8000
# then open http://localhost:8000/
```
