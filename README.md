> [中文](README.zh-CN.md) | English

# AutoDrama Telegram Mini App — Visual Style Picker

Static, zero-egress Telegram Mini App hosting 21 compressed WebP style covers (`covers/*.webp`), a 2-column masonry poster gallery (with 1-column list toggle), category filtering, and fullscreen 2K preview.

- **Hosting**: Public GitHub Pages (`https://huoliren2010.github.io/autodrama-style-picker/`), zero GCP VM traffic, zero Telegram Premium requirement.
- **Return Bridge**: Supports both Reply Keyboard `Telegram.WebApp.sendData(...)` (`?entry=kb`) and Inline Button deep-link `/start st_<key>` (`?entry=inline&bot=<username>`).
- **Security**: Pure static HTML + sample cover images only. Never store tokens, credentials, or private project data here.
