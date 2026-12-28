# ZCR — Zehnix ClearRoad

Real-time fog and low-light road camera enhancer that runs completely offline on your phone via WebGL. Zero uploads, zero tracking, zero ads.

Part of the **Zehnix** ecosystem: https://zehnix-hub.pages.dev/

## Key Upgrades
- **Headlight Glare Guard:** Robust 96th-percentile trimmed airlight estimator + soft highlight knee compression so oncoming LED headlights don't darken the road.
- **Reduced GPU Stalls:** Throttled airlight sampling with immediate refresh on camera/preset changes.
- **Full Quality Processing:** Crisp full-resolution WebGL shaders (default up to 1280px, optional 1920px HD toggle inside Tune) with zero forced downgrades.
- **Offline-First PWA:** `manifest.json`, Service Worker (`sw.js`), strict Cloudflare Pages `_headers` CSP, and home-screen shortcuts (`Dense Fog`, `Night Boost`, `Lane Assist`).
- **Pro Camera Controls:** Stop/Back, Switch Camera/Lens, Zoom & Exposure sliders (where supported by browser), and one-tap high-res Snapshot capture (with optional subtle ZCR watermark).
- **Zero Tracking & Clean Branding:** All third-party analytics/tags and foreign links removed. Bilingual **English + Urdu** (`dir="rtl"`) interface.

## Deploy on Cloudflare Pages (GitHub Codespaces)
Upload `zcr-zehnix-clearroad.zip` into your repo root in Codespaces and run:

```bash
unzip -o zcr-zehnix-clearroad.zip -d . && rm -f zcr-zehnix-clearroad.zip && git add -A && git commit -m "feat: deploy ZCR (Zehnix ClearRoad) PWA" && git push
```

Note: If your Cloudflare Pages subdomain is different from `https://zehnix-clearroad.pages.dev/`, update the URL in `index.html`, `robots.txt`, and `sitemap.xml`.
