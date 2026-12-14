# Fairy // 个人助理终端

轻量、离线优先、零外部运行依赖的个人助理 PWA Web App（支持 iPhone「添加到主屏幕」全屏独立运行，以及免费 GitHub Gist 多端云同步）。

- **在线访问**: https://wasurejio.github.io/life-rpg-terminal/
- **仓库地址**: https://github.com/Wasurejio/life-rpg-terminal

## 核心三大模块

1. **待办 (`TASKS`)**
   - 支持 **每日重复**（跨天自动重置完成状态）与 **单次待办**
   - 分类筛选（全部 / 每日 / 单次 / 已完成）与模块标签（日常 / 减脂 / 饮食）
2. **健康与减脂 (`HEALTH`)**
   - 减脂进度看板：BMI 自动计算与区间徽章、起始体重 / 当前体重 / 目标体重进度条、已减与距目标差值
   - SVG 体重趋势折线图（含目标参考虚线与近期称重历史删改）
   - 快捷体重录入（含 `±0.1kg / ±0.2kg / -0.5kg` 微调）与减脂目标配置
3. **每日食谱 (`DIET` · 外卖与食堂减脂)**
   - 自动联动「健康减脂」中的身高/体重计算每日推荐热量与蛋白/碳水/脂肪目标（支持手动自定义热量）
   - 内置外卖、食堂与便利店减脂餐库（含点餐备注指南与避坑提醒），支持三餐/加餐打卡、喝水计数与场景筛选
   - 支持 **自带 API Key（BYOK）实时接入 AI**（DeepSeek / Google Gemini / OpenAI / 硅基流动 / OpenRouter / 自定义中转），一键生成今日定制食谱、单餐 AI 替换、**我的食谱自定义录入与 AI 热量/蛋白/碳水/脂肪拆解核算**（含手动记卡）及饮食急救提问
4. **零服务器免费云端实时同步**
   - 通过个人名下 **私有 GitHub Secret Gist** 实现手机与电脑近实时自动同步（`If-None-Match` ETag 20 秒前台轮询 + 切屏自动拉取 + 变更防抖推送）
   - 支持 `FAIRYCFG1:` 跨端配置口令一键复制导入（向下兼容旧版 `MUSECFG1:`）；GitHub Token 与 AI API Key 仅保存于本机浏览器 `localStorage['muse_secrets_v1']`（沿用兼容键值），绝不进入公开仓库或普通备份文件

## 工程结构

- `index.html` — 完整前端应用（Fairy H.D.D. 暗夜蓝 / 昼间白双主题、桌面/平板响应式工作区与左侧固定导航栏、`1/2/3` 快捷键、移动端底部悬浮 Dock、内联样式、SVG 图表、WebAudio 音效、本地食谱/AI 引擎与 Gist 同步）
- `manifest.json` — PWA 清单（名称 `Fairy // 个人助理终端`、`standalone` 全屏显示、图标映射）
- `sw.js` — Service Worker 离线缓存（`life-os-v17`，同源 HTML/Manifest 采用 Network-First + 自动刷新，跨域 GitHub/AI API 请求直接放行）
- `icon.svg` / `icon-512.png` / `apple-touch-icon.png` — Fairy 蓝色同心光学圆环应用图标资源
