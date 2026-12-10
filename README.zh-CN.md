> [English](README.md) | 中文

# AutoDrama Telegram Mini App — 可视化画风选单

纯静态 Telegram Mini App，内置 **19 套实帧核验、零重复的纯视觉画风封面**（已按 24 部红果原剧真实正片抽帧完成视觉去重，并补齐「国风烟火写实 3D」「2D 熊猫头沙雕」「亚洲现代写实真人短剧」，原 5 大红果题材退居后台作自动分镜节奏叠加包；全部封面压缩为 `540px` WebP，GCP `e2-micro` 小主机 0 字节出站流量、无需 Telegram Premium）。

## 核心特性
- 默认 **2 列海报瀑布流卡片墙** + 右上角一键切换 **1 列贴边全高缩略图列表**
- **5 大纯视觉分类筛选**：`全部 19`、`次世代 3D`、`2D 动漫`、`停格与沙雕`、`电影真人`
- 点击缩放按钮或底栏「看大图」支持 **全屏样张预览 + 一键永久锁定到当前剧组**
- 双通道自动回传 Telegram Bot：
  - 底部常驻键盘打开（`?entry=kb`）：`Telegram.WebApp.sendData(...)` → `handle_web_app_data`
  - 消息内联按钮打开（`?entry=inline`）：`Telegram.WebApp.openTelegramLink("https://t.me/<bot>?start=st_<key>")`

## 部署方式
由独立公开静态仓库 `huoliren2010/autodrama-style-picker` 托管至 GitHub Pages（仅包含静态页面、JSON 与压缩封面图，零密钥）。
