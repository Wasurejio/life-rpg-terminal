# MUSE // 个人助理终端 — 长期维护与交接文档

> 本文档用于在仓库与会话间同步 **MUSE // 个人助理终端** 的核心架构、存储协议、发布流程与开发规范。

## 1. 项目概览

- **项目名称**: MUSE // 个人助理终端（`MUSE`）
- **定位**: 离线优先个人助理 PWA（专注三大核心模块：**待办 / 健康减脂 / 资产记账**）
- **在线地址**: https://wasurejio.github.io/life-rpg-terminal/
- **GitHub 仓库**: https://github.com/Wasurejio/life-rpg-terminal (`main` 分支部署 GitHub Pages)
- **存储键值**: `localStorage['life_os_rpg_v1']`（完全本地持久化，支持旧版存档无缝迁移）

## 2. 核心架构清单

| 文件 | 职责 | 关键约定 |
| --- | --- | --- |
| `index.html` | 单文件终端应用（HTML + CSS + JS） | 零外部 CDN/字体依赖；Fairy H.D.D. 暗夜蓝 / 昼间白双主题；字号 >= 12px；响应式布局（`>=1100px` 左侧固定边栏+垂直导航+`1/2/3` 快捷键，`>=760px` 双列卡片网格，移动端底部悬浮 Dock） |
| `manifest.json` | PWA 安装配置 | `display: standalone`，`short_name: MUSE`，`start_url: ./index.html` |
| `sw.js` | Service Worker 离线缓存 | 当前版本 **`life-os-v14`**；HTML/Manifest 走 Network-First，`controllerchange` 自动重载 |
| `icon.svg` / `icon-512.png` / `apple-touch-icon.png` | PWA & iOS 桌面图标 | MUSE 二游潮流电子表情屏标识；PNG 尺寸 `512x512` 与 `180x180` |

## 3. 模块状态

| 模块 | Tab ID | 核心能力 | 当前状态 |
| --- | --- | --- | --- |
| **顶部 HUD 简报** | `#museBriefing` | 动态汇总今日剩余待办、减脂差值、本月预算余量；点击三枚状态胶囊可直达对应模块 | 已上线 |
| **待办 (`TASKS`)** | `#tabTasks` | 每日重复（跨日自动重置）与单次待办，按 `日常 / 减脂 / 财务` 分类与状态筛选 | 已上线 |
| **健康减脂 (`HEALTH`)** | `#tabHealth` | BMI 评估、减脂进度条、SVG 体重趋势折线图（含目标线）、最近称重删改、快捷微调、目标配置弹窗 | 已上线 |
| **资产记账 (`ASSETS`)** | `#tabLedger` | 月度收支汇总、月预算管理、支出/收入快速录入、分类占比条、流水筛选删除与 JSON 存档导入/导出 | 已上线 |

## 4. 存储协议与迁移规范

- 核心数据结构：
  - `operatorName`: 助理称呼（默认 `'MUSE // 个人助理'`）
  - `monthlyBudget`: 月支出预算（默认 `3000`，最低 `100`）
  - `health`: `{ heightCm, startWeightKg, targetWeightKg, weightLogs: { 'YYYY-MM-DD': number } }`
  - `quests`: `[{ id, title, type: 'daily' | 'once', cat: 'todo' | 'health' | 'finance', done }]`
  - `ledger`: `[{ id, kind: 'expense' | 'income', amount, category, note, date, createdAt }]`
- `normalizeState()` 须保持对历史版本备份及旧版 `localStorage` 数据的向后兼容：
  - 旧版 `OPERATOR // 01` 默认称呼自动升级为 `MUSE // 个人助理`，自定义称呼予以保留
  - 旧版 `quests[].type === 'main'` 迁移为 `'once'`，旧 `attr` 映射至 `todo / health / finance` 并剥离残留字段
  - 旧版 `metrics.body` 自动迁移至 `health.*`（旧版 `sleepLogs` 字段安全忽略），`metrics.monthlyBudget` 提升至顶层 `monthlyBudget`
  - 用户主动清空得到的 `{}` 日志对象必须保留，不得回填演示默认值

## 5. 发布与同步工作流

1. 修改 `index.html` 或 `manifest.json` 时，**必须**同步递增 `sw.js` 中的 `CACHE_NAME`（如 `life-os-v14` → `life-os-v15`）。
2. 检查仓库内不得包含任何个人隐私信息（手机号、个人邮箱等）或失效模块残留。
3. 使用 Node 语法检查与 Playwright 无头浏览器校验桌面端（`1440×900`）、平板端（`900×1000`）及移动端（`390×844`）暗夜蓝/昼间白双主题三页签排版、零横向溢出与核心交互。
4. 同步镜像副本 `/home/antigravity/life-rpg-terminal/` 与 `/home/antigravity/PROJECT_HANDOFF.md`（若环境存在）后推送 GitHub `main` 并确认 GitHub Pages 构建为 `built`。
