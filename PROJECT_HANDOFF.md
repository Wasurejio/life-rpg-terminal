# LIFE-OS // 个人战术 RPG 终端 — 项目交接与长期执行文档

> **文档生成时间**：2026-12-13  
> **当前阶段**：v1 本地交互预览与可部署 PWA 工程已就绪，待用户验收反馈后执行 Cloudflare 首次上线与 iPhone 真机装机。

---

## 1. 项目目标与背景

### 1.1 项目定位
- **项目名称**：`LIFE-OS // 个人战术 RPG 终端`（`LIFE-OS // RL-04`）
- **核心目标**：为 **Windows 开发 + iPhone 使用** 的个人场景，打造一款**零成本、零广告、可离线运行、外观接近原生 iOS 应用**的现实生活游戏化（RPG）任务与属性管理终端。

### 1.2 用户痛点与项目起源
- **硬件与成本约束**：主力机为 Windows PC，日常移动设备为 iPhone；没有 macOS 编译环境，不希望购买云服务器，也不打算为了个人自用软件购买每年 688 元的苹果开发者账号或高价 AI 视频/代码重度订阅。
- **能力验证与选型演进**：
  1. 本次对话从 AI 模型与工具生产力对比切入，明确了“普通用户无需为重度工程型付费订阅焦虑，AI 最大杠杆在于直接把创意变成可精确控制、零后续成本复用的代码产品”。
  2. 通过两个纯代码前端原型验证了不用 AI 生图/生视频额度即可实现的工业级动效上限：
     - **莱茵生命风 60fps 科技开场动画**（Canvas 2D + 3D 透视投影 + 弹簧物理 + Web Audio 合成音效）；
     - **流萤插画 2.5D 动态壁纸着色器**（WebGL 1.0 UV 分区位移 + 呼吸/眨眼/风吹/视差 + 大气粒子）。
  3. 确定通过 **PWA（渐进式网页应用）+ Cloudflare 免费托管** 彻底打通 Windows 到 iPhone 的零成本发版路径。
  4. 最终选定**现实生活「RPG 任务 & 属性面板」**作为首个落地应用，将早睡、饮水、锻炼、深度学习、番茄专注等日常行为包装成游戏化的日常委托、主线任务、五维雷达图与信用点奖励体系。

---

## 2. 已确定的方案、架构与关键决策

| 决策维度 | 最终选定方案 | 决策原因与关键考量 |
| :--- | :--- | :--- |
| **应用形态** | **离线优先 PWA**（iPhone Safari「分享 → 添加到主屏幕」） | 免 Mac、免苹果开发者账号年费、免 7 天自签重签；支持 `standalone` 全屏无地址栏、Safe-Area 刘海/灵动岛适配与离线运行。 |
| **前端技术栈 (v1)** | **纯原生内联 HTML + CSS + SVG + JavaScript**（零外部 CDN） | 杜绝海外 CDN 阻断与弱网白屏，确保 iPhone 开飞行模式也能秒开；所有图标、五维雷达图、专注圆环与弹窗均为内联矢量/DOM 实现。 |
| **本地持久化** | **`localStorage` (`life_os_rpg_v1`) + JSON 导入/导出** | 零后端即可完整保存全部任务、属性、连击天数、7 日走势与奖励商店，同时提供一键导出/导入备份防丢。 |
| **托管与云端路线** | **Cloudflare 免费托管**（已接入 Cloudflare 插件） | 静态资源托管永久免费、自动 HTTPS；后续若需 Windows ↔ iPhone 云端同步，可平滑升级接入 Cloudflare Workers + KV / D1。 |
| **部署 CLI 策略** | 新 Cloudflare 项目优先使用官方 **`cf` CLI** | 遵循 Cloudflare 技能规范；本机 Node `v26.14.0` 已满足 `cf` 对 Node 22.18+ 的运行要求（当前尚未安装 `cf`，将在部署阶段按需安装）。 |
| **视觉与交互风格** | **莱茵生命工业科技 HUD + 弹性动效** | 支持「战术黑 `#0B0D10` + 荧光绿 `#B8F200` + 警示橙 `#FF4D1A`」与「莱茵白 `#F2F3EE` + `#76BD00` + `#FF4D1A`」一键切换；使用切角（`clip-path`）、弹簧阻尼贝塞尔曲线（`cubic-bezier(0.22, 1.4, 0.36, 1)`）与 Web Audio API 合成拟音。 |
| **游戏化数值闭环** | `委托 / 专注副本` → `EXP / 五维属性 / CR` → `属性雷达 / 补给站` | 五维属性固定为 `STR 体能`、`INT 智识`、`FOC 专注`、`VIT 作息`、`CHA 探索`；去除繁冗的等级/头衔晋升体系，聚焦今日委托完成度、连击天数（`streak`）与信用点奖励闭环。 |

---

## 3. 当前进度与已有产出（代码 / 文件 / 链接）

### 3.1 本地环境与账号连通状态
- **本地运行环境**（已检测）：
  - 可用工具：`node v26.14.0`、`npm`、`npx`、`git`、`python` / `python3`
  - 未安装工具：`cf`、`wrangler`、`gh`、`ffmpeg`
- **Cloudflare 接入状态**：
  - 已安装插件 `antigravity-plugins-partners/plugin/cloudflare`
  - Cloudflare MCP `whoami` 验证通过，已连接账号：`<configured-cloudflare-account>`

### 3.2 可部署 PWA 主工程（已同步至云端 `/home/antigravity/life-rpg-terminal`，原 Windows 路径 `<local-windows-workspace>/life-rpg-terminal`）
该目录下 6 个文件构成完整可部署的离线 PWA 工程，已通过 `JSON.parse`、`node --check` 与 JS 语法检查：

| 文件 | 作用说明 | 链接 |
| :--- | :--- | :--- |
| `index.html` | 完整应用主页面（HUD 面板、委托页、属性页、专注与补给页、本地存档管理、SW 注册） | [index.html](file:///home/antigravity/life-rpg-terminal/index.html) |
| `manifest.json` | PWA 应用清单（`LIFE-OS // 个人RPG终端`，`standalone` 模式，暗夜主题色 `#0B0D10`，含 SVG/PNG 图标） | [manifest.json](file:///home/antigravity/life-rpg-terminal/manifest.json) |
| `sw.js` | 离线缓存 Service Worker（`CACHE_NAME = 'life-os-v3'`，Cache-First 策略与旧缓存清理） | [sw.js](file:///home/antigravity/life-rpg-terminal/sw.js) |
| `icon.svg` | 512×512 莱茵生命几何风格矢量图标 | [icon.svg](file:///home/antigravity/life-rpg-terminal/icon.svg) |
| `icon-512.png` | 512×512 PNG 应用图标（PWA/跨平台兼容） | [icon-512.png](file:///home/antigravity/life-rpg-terminal/icon-512.png) |
| `apple-touch-icon.png` | 180×180 PNG iOS 桌面图标（全出血 `#0B0D10` 背景适配 SpringBoard 圆角裁剪） | [apple-touch-icon.png](file:///home/antigravity/life-rpg-terminal/apple-touch-icon.png) |

### 3.3 交互预览与前期技术原型（Artifacts）

| 产出名称 | 说明 | 链接 |
| :--- | :--- | :--- |
| `life_rpg_preview.html` | LIFE-OS v1 侧边栏手机屏比例交互预览版（无 SW 依赖，使用 `life_os_rpg_preview_v1` 存储键） | [life_rpg_preview.html](./artifacts/life_rpg_preview.html) |
| `rhine_lab_intro.html` | 12 秒 60fps 莱茵生命风纯代码科技开场动画（含进度拖拽、Web Audio 音效与 WebM 导出） | [rhine_lab_intro.html](./artifacts/rhine_lab_intro.html) |
| `firefly_live.html` | 基于用户上传流萤插画的 WebGL 1.0 2.5D 动态着色器原型（含全身/特写切换、风力调节、WebM 导出） | [firefly_live.html](./artifacts/firefly_live.html) |

### 3.4 当前功能清单状态

| 模块 | 状态 | 已实现 / 待补充细节 |
| :--- | :---: | :--- |
| 操作员 HUD 面板 | 已完成 | 代号点击修改、累计 XP 徽标、今日委托完成进度条、连击天数、累计完成次数、信用点展示（已按反馈移除等级与头衔晋升弹窗） |
| 委托系统（`QUESTS`） | 已完成 | 全部/每日/主线/已完成筛选、6 条预设任务、新建委托、跨天自动重置、浮动 `+XP/+CR` 跳字、删除 |
| 属性统计（`STATS`） | 已完成 | SVG 五维能力雷达图、5 条弹性属性进度条、近 7 日经验柱状图、6 枚动态战术勋章 |
| 专注与补给（`FOCUS`） | 已完成 | 25m/15m/45m/`10s 演示` 倒计时圆环、通关结算 `+50 FOC / +40 CR`、补给商店、自定义奖励、JSON 导入/导出/重置 |
| iOS PNG 桌面图标适配 | 已完成 | 已生成 `apple-touch-icon.png`（180×180）与 `icon-512.png`（512×512），并同步更新 `index.html`、`manifest.json` 与 `sw.js`（`life-os-v3`） |
| Cloudflare 线上部署 | 待完成 | 尚未创建线上 Worker/Pages 站点与完成 iPhone 真机「添加到主屏幕」验收 |

---

## 4. 未完成事项与后续里程碑计划

### M1 · v1 体验验收与 iOS 装机前准备（当前进行中）
- [ ] 收集用户对 `index.html` / 预览版的手感与界面微调需求（如预设任务、属性命名、数值平衡、配色细节）。
- [x] 从 `icon.svg` 导出或生成 iOS 兼容的 **180×180 PNG (`apple-touch-icon.png`)** 与 **512×512 PNG (`icon-512.png`)**，同步更新 `index.html`、`manifest.json` 与 `sw.js` 缓存列表（`life-os-v2`），确保 iPhone 主屏幕图标清晰显示。

### M2 · Cloudflare 首次部署与 iPhone 真机闭环
- [ ] 按项目规范部署至 Cloudflare（安装 `cf` CLI 或通过 Cloudflare MCP/Pages 部署静态工程），拿到线上 HTTPS 地址。
- [ ] 在 iPhone Safari 真机打开并执行 **「分享 → 添加到主屏幕」**，验收：
  - 全屏无地址栏、顶部灵动岛/底部手势条安全区无遮挡；
  - 开启飞行模式后离线打开与读写正常；
  - 评估默认免费子域名（`*.workers.dev` / `*.pages.dev`）在日常网络下的打开速度，如确需国内完全免代理直连再评估绑定个人域名。

### M3 · 日常使用增强与个性化（v1.2）
- [ ] 支持**原地编辑**已有委托和奖励条目，以及自定义奖励删除功能。
- [ ] 增加**补给兑换流水记录**、**专注历史列表**与**月度自律热力图**。
- [ ] **视觉联动可选包**：允许在设置中上传一张个人喜欢的角色立绘并存入本地（IndexedDB），复用 `firefly_live.html` 的轻量化 2.5D 呼吸/视差效果作为专注模式或面板背景。

### M4 · 多端云同步与通知提醒（v2.0 长期可选）
- [ ] 利用已接入的 Cloudflare 生态（Workers + KV 或 D1），增加带简易口令鉴权的个人云端同步接口，实现 Windows 浏览器与 iPhone 主屏幕 PWA 数据互通。
- [ ] 探索 iOS 16.4+ PWA Web Push，实现每日任务截止前提醒或专注倒计时结束通知。

---

## 5. 长期执行需要遵守的规范、约束和偏好

### 5.1 成本与依赖铁律
1. **坚持零固定成本**：优先利用 Cloudflare 免费额度与纯浏览器本地存储，不引入需要长期月付的第三方数据库或商用 SDK。
2. **零外部运行时依赖（核心 PWA）**：主应用 `index.html` 保持自包含（内联 CSS/JS/SVG），不引入外部字体或 CDN 脚本，确保国内网络与离线环境的绝对可用性。

### 5.2 PWA 缓存与发版同步规范
1. **每次修改必升缓存版本号**：只要改动了 `index.html`、`manifest.json` 或图标文件，**必须同步递增 `sw.js` 中的 `CACHE_NAME`**（例如 `life-os-v1` → `life-os-v2`），否则 iPhone 已安装的主屏幕 App 会长期命中旧缓存而看不到更新。
2. **源码与预览一致**：若在后续迭代中修改功能，需注意保持主工程 `scratch/life-rpg-terminal/index.html` 为权威版本，预览页按需同步。
3. **数据结构向后兼容**：新增 `state` 字段时必须在 `loadState()` 中做好默认值合并（`{ ...createDefaultState(), ...parsed }`），不得破坏用户已积累的本地存档。

### 5.3 Cloudflare 开发与安全约束
1. **遵循已加载的 Cloudflare 规则与 `cf-cli` 技能**：
   - 新项目未存在 `wrangler.*` 配置时优先使用 `cf` CLI；
   - 保持 Workers `compatibility_date` 为最新日期；
   - 若上线后端同步 Worker，需配置 `observability.enabled = true` 与 `observability.traces.enabled = true`。
2. **禁止泄露敏感凭据**：任何 Cloudflare API Token、KV/D1 密钥或个人同步口令严禁明文写入前端 HTML 或公开仓库；后端写接口必须先加鉴权再上线。

### 5.4 本地工作区与平台习惯
1. **建议工作区**：后续继续开发本项目时，建议在 IDE 中将 `<local-windows-workspace>/life-rpg-terminal` 设为活动工作区。
2. **Windows PowerShell 5.1 兼容**：运行本地校验/部署命令时使用分号 `;` 与 `$LASTEXITCODE` 检查，不使用 bash 风格的 `&&` / `||`。
3. **设计语言与沟通偏好**：
   - 视觉延续**莱茵生命工业科技风（高对比、切角边框、等宽数字、弹簧回弹、低信息噪音）**，界面操作保持单手拇指热区友好与 ≥12px 可读字号；
   - 协作方式保持**先跑通可交互原型、再按真机体验微调**，对纯代码能力与 AI 生成边界保持清晰务实的预期管理。
