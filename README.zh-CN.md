> [English](README.md) | 中文

# AutoDrama Telegram Mini App — 可视化画风选单

纯静态、零小主机流量的 Telegram Mini App，内置 21 套实拍压缩 WebP 画风封面（`covers/*.webp`），默认采用 **2 列瀑布流封面海报卡片**，支持右上角一键切换 **单列左图右文列表**、分类快筛及全屏大图预览。

- **免费零流量托管**：部署于独立公开 GitHub Pages 仓库（`https://huoliren2010.github.io/autodrama-style-picker/`），不经过 GCP `e2-micro` 小主机，且无需 Telegram Premium。
- **双通道无缝回传**：底部键盘打开时通过 `Telegram.WebApp.sendData(...)` 一键回传并关闭；消息内按钮打开时通过 `openTelegramLink` 触发 `/start st_<key>` 自动绑定当前剧组画风。
- **安全边界**：仅包含公开示例封面图与纯前端选单代码，严禁放入任何 Token、密钥或私人剧本数据。
