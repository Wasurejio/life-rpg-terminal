# MUSE // 个人助理终端

轻量、离线优先、零外部运行依赖的个人助理 PWA Web App（支持 iPhone「添加到主屏幕」全屏独立运行）。

- **在线访问**: https://wasurejio.github.io/life-rpg-terminal/
- **仓库地址**: https://github.com/Wasurejio/life-rpg-terminal

## 核心三大模块

1. **待办 (`TASKS`)**
   - 支持 **每日重复**（跨天自动重置完成状态）与 **单次待办**
   - 分类筛选（全部 / 每日 / 单次 / 已完成）与模块标签（日常 / 减脂 / 财务）
2. **健康与减脂 (`HEALTH`)**
   - 减脂进度看板：BMI 自动计算与区间徽章、起始体重 / 当前体重 / 目标体重进度条、已减与距目标差值
   - SVG 体重趋势折线图（含目标参考虚线与近期称重历史删改）
   - 快捷体重录入（含 `±0.1kg / ±0.2kg / -0.5kg` 微调）与减脂目标配置
3. **资产与记账 (`ASSETS`)**
   - 按月浏览收支流水：本月流出、流入、净结余与预算剩余状态
   - 支出 / 收入快捷记账、分类占比条、流水筛选删除与 JSON 备份导出/导入/重置

## 工程结构

- `index.html` — 完整前端应用（Fairy H.D.D. 暗夜蓝 / 昼间白双主题、桌面/平板响应式工作区与左侧固定导航栏、`1/2/3` 快捷键、移动端底部悬浮 Dock、内联样式、SVG 图表、WebAudio 音效与离线状态机）
- `manifest.json` — PWA 清单（名称 `MUSE // 个人助理终端`、`standalone` 全屏显示、图标映射）
- `sw.js` — Service Worker 离线缓存（`life-os-v14`，HTML/Manifest 采用 Network-First + 自动刷新，图标采用 Cache-First）
- `icon.svg` / `icon-512.png` / `apple-touch-icon.png` — MUSE 二游潮流电子表情屏应用图标资源
