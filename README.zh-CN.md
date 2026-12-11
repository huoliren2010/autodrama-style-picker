> [English](README.md) | 中文

# AutoDrama Telegram Mini App — 统一配置中心、19 套画风墙与在线交互教程

托管于独立公开静态仓库 `huoliren2010/autodrama-style-picker` → GitHub Pages 的纯静态 Telegram Mini App 套件（零密钥、GCP `e2-micro` 小主机 0 字节出站流量、无需 Telegram Premium）：

1. **`console.html` — 双 Tab 折叠式统一配置中心（`/console` & `/remake`）**：
   - **Tab 1（`🎬 短剧默认配置`）**：6 大 Step 默认全收缩（剧组/4大垂类/画风/比例/锁脸 → 7 大生图通道 → 5 大算力路由 + 5 个实装 Colab 引擎 + `Tela`/`RelayVSR 2×`/每日 10:00 定时抢卡 → Nova 4 档位 + 6 模型强锁 → Google Flow 策略 → 字幕/配乐/AI 合规/发布），并在底部分区外独立抽屉收纳 `/resume`、`/fixlip`、`/flow_one` 售后精修。
   - **Tab 2（`🎭 视频复刻配置`）**：严格隔离于 `07_remake_tasks/` 的模块十一（`MiniMax-H3 Ref2VA`）5 步折叠配置，支持页内本地视频（2–15s 时长校验）/图直传预览或云端链接投喂，角色来源支持本地传图/图链接/角色库/不换人（不含 AI 现画）。
   - 双通道回传锁定（底部键盘 `?entry=kb` 走 `sendData()` 全量 JSON，消息内联 `?entry=inline` 走 `/start cf_...|rm_...|pe_...` 紧凑深链）；从 `/models`、`/gpu`、`/engine`、`/flow`、`/project`、`/remake` 跳转时自动展开对应 Step。
2. **`index.html` — 19 套零重复纯视觉画风卡片墙**：
   - 默认 2 列海报瀑布流 + 右上角一键切换 1 列贴边全高缩略图列表
   - 5 大纯视觉分类筛选（`全部 19` / `次世代 3D` / `2D 动漫` / `停格与沙雕` / `电影真人`）+ 全屏样张大图预览
   - 双通道回传锁定（底部键盘 `?entry=kb` 走 `sendData()`，消息内联 `?entry=inline` 走 `/start st_<key>` 深链）
3. **`guide.html` — 在线白话图文教程 & 交互式通道流程图**：
   - 6 条真实出片路线一键高亮（全部总览 / Nova API / Colab·AMD·Kaggle / Google Flow / 有图切通道 / 纯本机 Mac 海外工厂）+ 点击任意步骤卡片看大白话说明、费用与指令
   - 开拍前必设 vs 随时可改速查表、3 套黄金组合、有图后切通道手把手步骤、可实时搜索的指令速查表、防扣费护城河与本机 Flow 维护 FAQ。
