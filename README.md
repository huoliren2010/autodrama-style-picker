> [中文](README.zh-CN.md) | English

# AutoDrama Telegram Mini App — Visual Style Picker & Interactive Tutorial

Static Telegram Mini App bundle hosted via GitHub Pages (`huoliren2010/autodrama-style-picker`, zero credentials, zero GCP `e2-micro` VM egress, no Telegram Premium required):

1. **`index.html` — Visual Style Picker (19 Zero-Overlap Visual Styles)**:
   - Default 2-column masonry poster-card gallery + top-right 1-column full-height thumbnail list toggle
   - 5 pure visual category filters (`All 19`, `Next-Gen 3D`, `2D Anime`, `Stop-Motion & Comedy`, `Live-Action Cinema`) + fullscreen preview modal
   - Dual Telegram return bridge (`?entry=kb` `sendData()` + `?entry=inline` `openTelegramLink("/start st_<key>")`)
2. **`guide.html` — Interactive Plain-Chinese Tutorial & Pipeline Map**:
   - Interactive 6-route pipeline visualizer (click any route to highlight its exact path; click any card for plain-language explanation, cost, and commands)
   - Pre-shoot checklist (what must be set upfront vs what can be hot-switched mid-run), 3 golden workflow combos, `/stop` & `/resume` + single-shot repair guides, live-searchable Telegram command reference, and billing-guard / local-worker maintenance FAQ.
