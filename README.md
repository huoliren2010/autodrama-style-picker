> [中文](README.zh-CN.md) | English

# AutoDrama Telegram Mini App — Unified Console, Visual Style Picker & Interactive Tutorial

Static Telegram Mini App bundle hosted via GitHub Pages (`huoliren2010/autodrama-style-picker`, zero credentials, zero GCP `e2-micro` VM egress, no Telegram Premium required):

1. **`console.html` — Unified Two-Tab Collapsible Configuration Console (`/console` & `/remake`)**:
   - **Tab 1 (`Short-Drama Defaults`)**: 6 default-collapsed step sections (Series/Mode/Style/Aspect/Lock-Face → 7 Image Channels → Video Compute + 5 Live Colab Engines + `Tela` / `RelayVSR 2×` / Daily 10:00 Auto-Grab → Nova 4 Tiers + 6 Model Locks → Google Flow Strategy → Captions/BGM/AI Disclosure/Publish), plus an isolated post-production drawer for `/resume`, `/fixlip`, and `/flow_one`.
   - **Tab 2 (`Video Remake Workspace`)**: Strictly isolated `07_remake_tasks/` Module 11 (`MiniMax-H3 Ref2VA`) 5-step collapsible config with local video/image preview & cloud URL inputs (no AI character-gen mode; supports local upload, URL, cast library, or keep original subject).
   - Dual Telegram return bridge (`?entry=kb` full JSON via `sendData()` + `?entry=inline` compact deep-link `/start cf_...|rm_...|pe_...`), with deep-link `?tab=&step=` pre-expansion from `/models`, `/gpu`, `/engine`, `/flow`, `/project`, and `/remake`.
2. **`index.html` — Visual Style Picker (19 Zero-Overlap Visual Styles)**:
   - Default 2-column masonry poster-card gallery + top-right 1-column full-height thumbnail list toggle
   - 5 pure visual category filters (`All 19`, `Next-Gen 3D`, `2D Anime`, `Stop-Motion & Comedy`, `Live-Action Cinema`) + fullscreen preview modal
   - Dual Telegram return bridge (`?entry=kb` `sendData()` + `?entry=inline` `openTelegramLink("/start st_<key>")`)
3. **`guide.html` — Interactive Plain-Chinese Tutorial & Pipeline Map**:
   - Interactive 6-route pipeline visualizer (click any route to highlight its exact path; click any card for plain-language explanation, cost, and commands)
   - Pre-shoot checklist (what must be set upfront vs what can be hot-switched mid-run), 3 golden workflow combos, `/stop` & `/resume` + single-shot repair guides, live-searchable Telegram command reference, and billing-guard / local-worker maintenance FAQ.
