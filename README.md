# SerlinoLab — website concept

Homepage concept for SerlinoLab: Italian premium style, deep navy `#17162E`, gold accent `#C9A36A`, Cormorant Garamond + Jost.

## Contents

- `index.html` — responsive homepage (desktop, tablet and mobile in one page; mobile layout below 768 px, with a working burger menu)
- `assets/img/` — hero photo, logo, product photos
- `assets/press/` — "As featured in" press logos (white, transparent PNG)
- `design-source/` — original Claude Design source files (`.dc.html` artboards and `canvas.json`)

## Viewing

Open `index.html` in a browser, or enable GitHub Pages for the repository (Settings → Pages → Deploy from branch → `main` / root).

Fonts load from Google Fonts.

## Notes

- This is a static design concept, not a production storefront: links point to `#`, there is no cart logic.
- Product photos and press logos were taken from serlinolab.com; the hero photo comes from the Figma presentation.
- The logo is a 222 px raster export; replace `assets/img/logo-serlinolab.png` with an SVG for sharper rendering.

## Deploying on Vercel

The site is plain static HTML with no build step. In Vercel set Framework Preset to **Other** and leave Build Command and Output Directory empty.
