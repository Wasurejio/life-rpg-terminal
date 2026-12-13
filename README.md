# LIFE-OS // 个人战术 RPG 终端

零成本、零外部运行时依赖的离线优先（Offline-First）个人生活管理 PWA，支持通过 iPhone Safari「分享 → 添加到主屏幕」以接近原生应用的 `standalone` 模式运行。

## 核心特性
- **零依赖纯原生前端**：单页自包含 HTML + CSS + SVG + JavaScript，无外部 CDN 或字体请求，飞行模式下亦可秒开。
- **委托管理（Quests）**：支持「每日委托（跨天自动重置）」与「主线任务」，提供筛选、新建、删除与浮动数值反馈。
- **五维属性面板（Stats）**：`STR 体能` / `INT 智识` / `FOC 专注` / `VIT 作息` / `CHA 探索` 实时 SVG 五维雷达图、弹性属性条、近 7 日经验柱状图与战术勋章墙。
- **资产与收支（Assets）**：支持支出/收入快速录入、快捷金额、分类标签、按月收支结余统计、支出结构占比与流水明细管理，配合本地 `localStorage` + JSON 一键导入/导出备份。
- **双主题切换**：支持「战术黑（`#0B0D10` + `#B8F200`）」与「莱茵白（`#F2F3EE` + `#76BD00`）」及 Web Audio 合成拟音。

## 工程结构
- `index.html` — 主应用（含内联样式、SVG 与交互逻辑）
- `manifest.json` — PWA 应用清单
- `sw.js` — 离线 Service Worker（HTML/清单采用 Network-First，静态资源 Cache-First，当前版本：`life-os-v6`）
- `icon.svg` / `icon-512.png` / `apple-touch-icon.png` — 应用与 iOS 主屏幕图标
- [PROJECT_HANDOFF.md](./PROJECT_HANDOFF.md) — 项目里程碑与长期开发规范

## iPhone 装机方式
1. 在 Safari 打开线上部署地址（GitHub Pages 或 Cloudflare Pages）。
2. 点击底部「分享」按钮 → 选择「添加到主屏幕」。
3. 从桌面图标启动即可全屏离线运行。
