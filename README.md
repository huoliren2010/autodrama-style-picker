> [中文](README.zh-CN.md) | English

# AutoDrama Telegram Mini App — Visual Style Picker

Static Telegram Mini App hosting **19 zero-overlap visual style covers** (verified against real in-episode footage across all 24 Hongguo reference dramas, with genre pacing packs decoupled into automatic background overlays; compressed `540px` WebP covers with zero GCP `e2-micro` VM egress and no Telegram Premium requirement).

## Features
- Default **2-column masonry poster-card gallery** + top-right **1-column full-height thumbnail list toggle**
- **5 pure visual category filters**: `All 19`, `Next-Gen 3D`, `2D Anime`, `Stop-Motion & Comedy`, `Live-Action Cinema`
- Fullscreen cover preview modal with style tags, real-episode references, and 1-tap style lock
- Dual return bridge to the Telegram Bot:
  - Launched from Reply Keyboard (`?entry=kb`): `Telegram.WebApp.sendData(...)` -> `handle_web_app_data`
  - Launched from Inline Button (`?entry=inline`): `Telegram.WebApp.openTelegramLink("https://t.me/<bot>?start=st_<key>")`

## Deployment
Published via GitHub Pages from the dedicated public static repository `huoliren2010/autodrama-style-picker` (strictly static files, zero credentials).
