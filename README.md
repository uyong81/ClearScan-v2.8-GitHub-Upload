# ClearScan v2.8 — Precision Scanning

GitHub Pages-ready offline-first document scanner. Replace the root files in the existing repo with this package.

## New in 2.8
- Binding-aware hybrid edge suggestions: paper segmentation plus robust straight-line fitting. Supports manual binding side hint (left/right/top/bottom). If uncertain, inset manual crop is provided rather than silently cropped. Binding dewarping is not included.
- Larger 4× 208-pixel magnifier (184 CSS pixels on phones), reduced sensitivity with optional fine drag (40%), four nudge buttons.
- Four enhancement modes: Smart Enhance, Monochrome, Natural Colour and Original. Legacy processing functions kept internally for backward compatibility but removed from the UI.
- Removed duplicated Add pages, Place photo and Add A4 sheet controls from the top, preserving primary bottom dock buttons.
- Updated header icon, version title, PWA manifest and cache.
- A4 Studio, watermark, Scan Inspector and PDF features retained.

## Deploy
Extract files into the **root** of `uyong81/ClearScan-v2-GitHub-Upload` and commit to `main`. GitHub Pages serves at `https://uyong81.github.io/ClearScan-v2-GitHub-Upload/`. Clear cached application files or reinstall the PWA if needed.

## Important limitations
This is a lightweight browser-only robust line reconstruction, not a deep-learning page-segmentation model. Binding teeth, cluttered backgrounds, curved pages and book gutters may still require manual crop adjustment. No information is uploaded to a server. Multi-page PDF memory limitations remain.
