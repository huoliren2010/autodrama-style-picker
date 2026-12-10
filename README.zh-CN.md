> [English](README.md) | 中文

# AutoDrama Telegram Mini App — 19 套画风卡片墙 & 在线交互教程

托管于独立公开静态仓库 `huoliren2010/autodrama-style-picker` → GitHub Pages 的纯静态 Telegram Mini App 套件（零密钥、GCP `e2-micro` 小主机 0 字节出站流量、无需 Telegram Premium）：

1. **`index.html` — 19 套零重复纯视觉画风卡片墙**：
   - 默认 2 列海报瀑布流 + 右上角一键切换 1 列贴边全高缩略图列表
   - 5 大纯视觉分类筛选（`全部 19` / `次世代 3D` / `2D 动漫` / `停格与沙雕` / `电影真人`）+ 全屏样张大图预览
   - 双通道回传锁定（底部键盘 `?entry=kb` 走 `sendData()`，消息内联 `?entry=inline` 走 `/start st_<key>` 深链）
2. **`guide.html` — 在线白话图文教程 & 交互式通道流程图**：
   - 6 条真实出片路线一键高亮（全部总览 / Nova API / Colab·AMD·Kaggle / Google Flow / 有图切通道 / 纯本机 Mac 海外工厂）+ 点击任意步骤卡片看大白话说明、费用与指令
   - 开拍前必设 vs 随时可改速查表、3 套黄金组合、有图后切通道手把手步骤、可实时搜索的指令速查表、防扣费护城河与本机 Flow 维护 FAQ。
