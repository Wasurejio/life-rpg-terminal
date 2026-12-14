# Fairy // 个人助理终端 — 长期维护与交接文档

> 本文档用于在仓库与会话间同步 **Fairy // 个人助理终端** 的核心架构、存储协议、发布流程与开发规范。

## 1. 项目概览

- **项目名称**: Fairy // 个人助理终端（`Fairy`）
- **定位**: 离线优先个人助理 PWA，支持零服务器免费私有 GitHub Gist 多端同步（专注三大核心模块：**待办 / 健康减脂 / 每日食谱**）
- **在线地址**: https://wasurejio.github.io/life-rpg-terminal/
- **GitHub 仓库**: https://github.com/Wasurejio/life-rpg-terminal (`main` 分支部署 GitHub Pages)
- **存储键值**:
  - 业务存档：`localStorage['life_os_rpg_v1']`（纯本地离线持久化，支持旧版存档无缝迁移与 Gist 云同步；Gist 文件沿用 `muse-terminal-state.json`）
  - 私密配置：`localStorage['muse_secrets_v1']`（沿用旧版键值以无缝保留已保存密钥；仅存放本机 GitHub Sync Token、Gist ID 与 AI API Key，绝不写入公开仓库、私有 Gist 存档或普通 JSON 导出备份）

## 2. 核心架构清单

| 文件 | 职责 | 关键约定 |
| --- | --- | --- |
| `index.html` | 单文件终端应用（HTML + CSS + JS） | 零外部 CDN/字体依赖；Fairy H.D.D. 暗夜蓝 / 昼间白双主题；字号 >= 12px；响应式布局（`>=1100px` 左侧固定边栏+垂直导航+`1/2/3` 快捷键，`>=760px` 双列卡片网格，移动端底部悬浮 Dock） |
| `manifest.json` | PWA 安装配置 | `display: standalone`，`short_name: Fairy`，`start_url: ./index.html` |
| `sw.js` | Service Worker 离线缓存 | 当前版本 **`life-os-v17`**；同源 HTML/Manifest 走 Network-First（`controllerchange` 自动重载），跨域 GitHub/AI 请求直接放行 |
| `icon.svg` / `icon-512.png` / `apple-touch-icon.png` | PWA & iOS 桌面图标 | Fairy 蓝色同心光学圆环标识；PNG 尺寸 `512x512` 与 `180x180` |

## 3. 模块状态

| 模块 | Tab ID | 核心能力 | 当前状态 |
| --- | --- | --- | --- |
| **顶部 HUD 简报** | `#fairyBriefing` | 动态汇总今日剩余待办、减脂进度、今日饮食打卡与热量摄入；点击三枚状态胶囊可直达对应模块 | 已上线 |
| **待办 (`TASKS`)** | `#tabTasks` | 每日重复（跨日自动重置）与单次待办，按 `日常 / 减脂 / 饮食` 分类与状态筛选 | 已上线 |
| **健康减脂 (`HEALTH`)** | `#tabHealth` | BMI 评估、减脂进度条、SVG 体重趋势折线图（含目标线）、最近称重删改、快捷微调、目标配置弹窗 | 已上线 |
| **每日食谱 (`DIET`)** | `#tabDiet` | 联动体重热量与蛋白/碳水/脂肪推算、外卖/食堂/便利店减脂食谱库与避坑提示、我的食谱自定义录入与 AI 热量/营养素拆解核算（含手动记卡）、三餐及饮水打卡、BYOK AI 定制与饮食顾问、免费 Gist 同步及 JSON 导入/导出 | 已上线 |
| **云同步与 AI 弹窗** | `#syncModal` / `#aiModal` | 私有 Secret Gist 自动建库/增量 ETag 轮询/防抖推送、`FAIRYCFG1:` 跨端配置码（向下兼容 `MUSECFG1:`）、DeepSeek/Gemini/OpenAI 兼容接口配置与连通测试 | 已上线 |

## 4. 存储协议与迁移规范

- 核心数据结构（`life_os_rpg_v1`）：
  - `updatedAt`: 毫秒时间戳（用于私有 Gist 多端合并比较）
  - `operatorName`: 助理称呼（默认 `'Fairy // 个人助理'`）
  - `health`: `{ heightCm, startWeightKg, targetWeightKg, weightLogs: { 'YYYY-MM-DD': number } }`
  - `diet`: `{ scene: 'all'|'外卖'|'食堂'|'便利店', customKcal: number|null, preference, water: { date, cups }, plans: { 'YYYY-MM-DD': { source, note, meals } }, customLogs: { 'YYYY-MM-DD': [{ id, slot, text, totalKcal, protein, carbs, fat, items, comment, source, counted }] }, aiAdvice: { date, question, answer } }`
  - `quests`: `[{ id, title, type: 'daily' | 'once', cat: 'todo' | 'health' | 'diet', done }]`
- `normalizeState()` 须保持对历史版本备份及旧版 `localStorage` 数据的向后兼容：
  - 旧版 `OPERATOR // 01` 与 `MUSE // 个人助理` 默认称呼自动升级为 `Fairy // 个人助理`，自定义称呼予以保留
  - 旧版 `quests[].type === 'main'` 迁移为 `'once'`，旧 `finance` / `FIN` / `FOC` 映射至 `'todo'`，旧 `FIT / SLP / STR / VIT` 映射至 `'health'`
  - 旧版 `metrics.body` 自动迁移至 `health.*`；旧版 `ledger` 与 `monthlyBudget` 字段安全清理，保留用户既有体重记录与待办列表
  - 用户主动清空得到的 `{}` 日志对象必须保留，不得回填演示默认值

## 5. 发布与同步工作流

1. 修改 `index.html` 或 `manifest.json` 时，**必须**同步递增 `sw.js` 中的 `CACHE_NAME`（如 `life-os-v17` → `life-os-v18`），并确保跨域 API 请求不走 SW 缓存拦截。
2. 检查仓库内不得包含任何个人隐私信息、真实 API Key/Token 或失效记账/睡眠模块残留。
3. 使用 Node 语法检查与 Playwright 无头浏览器校验桌面端（`1440×900`）、平板端（`900×1000`）及移动端（`390×844`）双主题三页签排版、零横向溢出、旧存档迁移、Mock AI 响应及 Mock Gist 同步安全性。
4. 同步镜像副本 `/home/antigravity/life-rpg-terminal/` 与 `/home/antigravity/PROJECT_HANDOFF.md`（若环境存在）后推送 GitHub `main` 并确认 GitHub Pages 构建为 `built`。
