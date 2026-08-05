<div align="center">

# Scale Image Tools

**Resize, crop, watermark, favicons and palettes — entirely in your browser.**

[**→ Open Scale Image Tools**](https://jasminder-chhabra.github.io/scale-image-tools/)

<img src="https://img.shields.io/badge/license-MIT-7C3AED?style=for-the-badge" alt="MIT">
<img src="https://img.shields.io/badge/dependencies-1-1B1530?style=for-the-badge" alt="One dependency">
<img src="https://img.shields.io/badge/works-offline-059669?style=for-the-badge" alt="Offline">

</div>

---

## Why

Uploading a client photo to a free image site means putting their content — and any GPS coordinates still embedded in it — on someone else's server. Everything here runs on a canvas in your own browser. No backend, no network calls at runtime.

## The tools

| Tool | What it does |
|---|---|
| **Resize** | Exact sizes or presets for Open Graph, Instagram, Stories, X, LinkedIn, YouTube and app icons. Cover / contain / stretch |
| **Crop** | Centre-crop to 1:1, 4:5, 16:9, 9:16, 3:2 or 1.91:1, keeping the largest possible area |
| **Rotate & flip** | 90° steps and mirroring |
| **Watermark** | Text watermark, six positions plus a tiled diagonal, with adjustable size and opacity |
| **Favicon pack** | Every size a site needs, plus a genuine multi-resolution `favicon.ico` — the file crawlers and WhatsApp still fetch, which SVG-only setups miss |
| **Palette** | Extracts dominant colours from an image |
| **Images → PDF** | One image per page, fitted or A4/Letter. Re-encodes WebP and other formats automatically, since PDF only embeds JPG and PNG |
| **Data URI** | Inline small images into CSS, with a warning once base64 overhead stops being worth it |
| **Strip metadata** | Removes EXIF, GPS and camera data by re-encoding. Do this before posting photos publicly |

## Privacy

No servers, no analytics, no cookies. The single dependency ([pdf-lib](https://pdf-lib.js.org/), MIT) is vendored into `vendor/`, and brand fonts are self-hosted — nothing phones home.

## Part of a set

- [Scale Tools](https://github.com/Jasminder-Chhabra/scale-tools) — PDF and everyday
- [Scale Dev Tools](https://github.com/Jasminder-Chhabra/scale-dev-tools) — developer utilities
- [Scale SEO Tools](https://github.com/Jasminder-Chhabra/scale-seo-tools) — SEO and business

## Licence

MIT.

---

<div align="center"><sub>Built and given away by <a href="https://scaleus.in">Scale Us Technologies</a>.</sub></div>
