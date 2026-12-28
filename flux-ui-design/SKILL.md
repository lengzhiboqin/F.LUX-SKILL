---
name: flux-ui-design
description: "F.LUX 前端设计风格与界面实现技能。设计和实现任何前端页面、落地页、工作台、Dashboard、多步向导、弹窗/抽屉时使用，产出统一的高级感设计系统：紫/梅子色系（取自运营方案落地系统）、浅色与暗黑双主题、毛玻璃透明层次、大版落地页与 bento 布局、渐进式页面切换与点击动画、线性流程引导、中文人话文案。触发场景：设计前端 / 做一个页面 / 改 UI / 界面太简陋 / 要更高级 / 毛玻璃 / 暗黑浅色主题 / 落地页 / 后台工作台 / 动效 / 前端风格统一 / flux-ui-design。"
license: "F.LUX 内部可复用前端设计规范，可用于 F.LUX 各项目；基准示例见 flux-pm v2 的 prototype/v2-demo。"
---

# F.LUX 前端设计风格（flux-ui-design）

一套经过真实项目确认的高级感前端设计语言：**紫/梅子色系 + 毛玻璃透明层次 + 大版落地页排版 + bento 布局 + 渐进式动效 + 明暗双主题 + 线性流程引导**。

> 核心体验来自 `flux-pm v2` 的已确认 Demo；完整可运行基准见 [`references/golden-demo.html`](references/golden-demo.html)（单文件离线可开，含登录、工作台、5 步主线、暗黑/浅色主题、全部动效）。也可以直接在线打开同一个 Demo：https://lengzhiboqin.github.io/flux-pm/prototype/v2-demo/

## 什么时候用

- 新做一个前端页面 / 落地页 / 登录页 / 工作台 / 后台 Dashboard / 向导表单 / 弹窗抽屉。
- 现有界面“看起来简陋、像模板后台”，需要整体提升高级感。
- 需要统一风格：紫/梅子色系、明暗双主题、毛玻璃、渐变动效、线性引导。
- 关键词：设计前端、UI 优化、高级感、毛玻璃、暗黑主题、浅色主题、落地页、bento、交互动画、flux-ui-design。

## 核心原则（必须遵守）

1. **先高级，再简约**：先建立有设计感的视觉系统（玻璃层次、光晕、排版、精致细节），再做减法——每屏只保留一个主操作，减少同屏控件与文字墙，敢于留白。
2. **毛玻璃与纵深**：导航、侧栏、卡片、抽屉、弹窗、步骤条用半透明玻璃 + `backdrop-filter` + 细高光描边 + 轻阴影；背景放紫/玫红氛围光晕、细网格/噪点，内容浮在玻璃层上。
3. **大版落地页排版**：首屏有 hero 感——大字号标题、渐变高亮关键词、眉题、说明文、悬浮玻璃产品预览卡/进度卡；不要居中小卡片 + 纯色块的模板后台。
4. **巧思布局**：bento 网格、不对称分栏、渐变描边卡片、悬浮导览条、进度环/分段步骤条、叠层玻璃卡片；不要所有控件平均铺满。
5. **渐进式动效**：页面/步骤切换有“旧页淡出 + 新页子元素依次入场”的过渡；按钮点击有按压/波纹/聚光；进度、数字、勾选、主题切换都要有动画；尊重 `prefers-reduced-motion`。
6. **线性流程引导**：复杂任务拆成清晰步骤条（如 ① 写想法 → ② 理清需求 → ③ 确认计划 → ④ 等待开发 → ⑤ 验收结果），单屏聚焦、一个主按钮、可回看/回退；用可收起的推荐路线导览条告诉用户“现在第几步、下一步做什么”。
7. **明暗双主题**：浅色（紫白纸感）与暗黑（深紫夜感）都要完整好看，不是简单反色；顶部放太阳/月亮切换并记忆选择。
8. **中文人话文案**：面向不懂技术的用户，主流程不出现 Gitee/PR/token/Worker/Job/仓库/接口等开发术语；状态用人话（等你确认、AI 正在做、等你验收、已退回）。
9. **离线与性能**：不依赖外网 CDN/字体/图片；图标用内联线性 SVG；动效只用 CSS / Web Animations / View Transitions，优先 transform/opacity。
10. **可读性优先**：玻璃层不能牺牲对比度；可见文字 ≥14px；1440 桌面与 390 窄屏都不横向溢出。

## 设计系统（Tokens）

可直接复制 [`references/design-tokens.css`](references/design-tokens.css)（含完整的浅色 `:root` 与 `[data-theme="dark"]` 变量、基础玻璃/按钮/卡片类与常用 keyframes）。

核心色板速览：

| 角色 | 浅色 | 暗黑 |
|---|---|---|
| 背景纸色 `--paper` | `#f9f3fb` | `#100d18` |
| 卡片 `--card` | `#fffbfe` | `#1a1525` |
| 主文字 `--ink` | `#3b2a38` | `#f2ecf6` |
| 次文字 `--muted` | `#82707f` | `#9c90ac` |
| 主色 `--accent` | `#a538c2` | `#cf7bf5` |
| 主色深 `--accent-strong` | `#7c2fa8` | `#b45ae3` |
| 主色极深 `--accent-deep` | `#5e1f8e` | `#8a2fbe` |
| 浅主色底 `--accent-weak` | `#f6e9f8` | `#2b1e3d` |
| 玫红辅助 `--soft` | `#f274c8` | `#f27bcb` |
| 分隔线 `--line` | `#eed6ef` | `#332a42` |
| 成功 / 失败 / 警告 | `#3f7d5a` / `#c62828` / `#b7791f` | `#7fe0a8` / `#ff8b8b` / `#f3bb6b` |
| 主渐变 `--accent-grad` | `linear-gradient(135deg,#a538c2,#7c2fa8)` | `linear-gradient(135deg,#b84fe0,#8a2fbe)` |
| 品牌渐变 `--brand-grad` | `linear-gradient(120deg,#8e2fbb,#bb45b5 55%,#e26cb4)` | `linear-gradient(120deg,#b84fe0,#e26cb4 60%,#ff9ed2)` |

- 玻璃变量：`--glass` / `--glass-2` / `--glass-3`、`--glass-border`、`--glass-edge`、`--glass-hi`、`--shadow*`、`--side-bg`、`--overlay`。
- 圆角：`--radius-sm: 12px`、`--radius: 18px`、`--radius-lg: 26px`、`--radius-xl: 34px`。
- 字体：`"Segoe UI Variable Display", "Segoe UI", "PingFang SC", "Microsoft YaHei UI", "Microsoft YaHei", "Hiragino Sans GB", system-ui, sans-serif`。
- 缓动：`--ease: cubic-bezier(.2,.7,.2,1)`、`--ease-out: cubic-bezier(.16,1,.3,1)`。

## 页面类型模板

### 1. 登录页 / Landing
- 大版非对称构图：左侧（或上方）大标题 56–72px，关键词用品牌渐变文字；眉题用大写英文小字 + 中文小标；下方一句说明 + 3–4 个玻璃胶囊标签 + 2–3 步价值点。
- 右侧/旁边是悬浮玻璃产品预览（需求卡、AI 追问卡、进度球、完成提示条），带轻微浮动/旋转渐变描边。
- 登录卡本身是毛玻璃（`--glass-2` + blur），主按钮用 `--accent-grad` 渐变、按压缩放 + 波纹；输入框可见焦点环。
- 背景：大直径紫粉 blob 缓慢漂移 + 细网格 + 局部径向光。

### 2. 工作台 / 我的项目
- App shell：毛玻璃侧栏（logo、主导航、项目列表、底部用户）+ 顶栏（面包屑/页面标题 + 主题切换 + 账号/重置等轻控件）；移动端侧栏变抽屉。
- 内容区：眉题 + 大号问候/标题 + 一句副标题；**推荐下一步**玻璃横幅（进度环 + 本步标题 + 一句说明 + 一个主按钮）；bento 项目卡片网格（2–3 列，渐变描边/角标/悬浮浮起）；右侧统计卡（待处理/进行中）。
- 每张卡片只承载一个清晰信息点；hover 有轻微上浮、聚光或边框流动。

### 3. 多步向导 / 主线流程
- 顶部玻璃步骤条：5 步，当前步渐变高亮，已完成打勾并渐变填充；次级 Tab 弱化为胶囊/下划线。
- 推荐路线导览条：显示“第 X 步 / 共 5 步 · 下一步做什么”，一个“继续体验 →”主按钮，可收起。
- 主内容是一张大玻璃卡：眉题 + 问题/标题 + 进度“第 1/3 题”+ 大字号选项卡片（选中旋转渐变描边 + 勾）；单题一屏、选完自动进入下一题。
- 底部固定玻璃操作条：左侧辅助说明/上一步，右侧一个主按钮（渐变）+ 可选次按钮（幽灵/危险）；移动端不遮挡内容。

### 4. 结果 / 验收 / 详情
- 大标题 + 一句话说明；流程小步骤（理解需求 → 改代码 → 运行检查 → 完成）用圆形勾 + 渐变连线。
- 结果卡两栏：左“完成说明”，右“检查结果”（全通过用绿色玻璃胶囊）；底部“接受结果”主按钮 + “退回重做”次按钮；可展开“改动细节”（默认收起）。
- 接受后给明显完成反馈（光环/勾/轻粒子），并给出下一步。

### 5. 管理 / 设置
- 保持同一设计语言：玻璃面板、胶囊状态、轻量表格/列表；危险操作（禁用/撤销）用 `--bad` 描边或文字，不用大面积红。
- 弹窗/抽屉：玻璃背景 + blur 遮罩 + 轻微缩放/上移入场；Esc 可关、焦点回到触发按钮。

## 组件与动效配方

详细 HTML/CSS/JS 代码见 [`references/patterns.md`](references/patterns.md)。要点：

- **玻璃卡**：`background: var(--glass-2); backdrop-filter: blur(22px) saturate(150%); border: 1px solid var(--glass-border); box-shadow: var(--shadow-soft); border-radius: var(--radius-lg);`。
- **渐变描边卡**：外层 `background: linear-gradient(...) padding-box, var(--brand-grad) border-box; border: 1px solid transparent`，或伪元素 conic-gradient 旋转描边；hover 时加强。
- **按钮**：主按钮 `background: var(--accent-grad)` + 轻内高光 + hover 提亮/上移 1px + active `scale(.98)`；点击位置生成圆形波纹（rippleOut）；鼠标移动时卡片/按钮做 radial spotlight（`--mx/--my`）。
- **主题切换**：`document.documentElement.dataset.theme = 'dark'|'light'`，`localStorage` 记忆；支持时用 `document.startViewTransition` 做一次圆形扩散/淡入切换，否则 CSS 过渡。
- **页面/步骤切换**：`startViewTransition` 或给旧视图加 `ghostOut`（淡出模糊上移）、新视图子元素加 `riseIn` 并 `animation-delay: calc(var(--i) * 55ms)`；不清空状态。
- **步骤条进度**：已完成/当前段用 `--accent-grad` + `flowBar` 流动渐变；数字/百分比可用动画增长。
- **AI 状态**：思考用渐变流光文字/shimmer 条/脉动点；完成后 Toast 滑入（玻璃胶囊、深色底/浅色底都要清晰）。
- **弹窗/抽屉**：遮罩 `backdrop-filter: blur(6px)` + `var(--overlay)`；面板 `modalIn`/`drawerIn`（translateY/scale 12–24px + opacity，220–260ms `--ease-out`）。
- **减弱动画**：`@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: .01ms !important; transition-duration: .01ms !important; scroll-behavior: auto !important; } }`；`startViewTransition` 前检查 `matchMedia`。

## 线性流程引导规范

- 任何多步任务先画出 3–5 步步骤条，用动词短语（“写想法 / 理清需求 / 确认计划 / 等待开发 / 验收结果”），配一句副标题说明这一步做什么。
- 当前步骤永远只有一个**主按钮**；次操作放左侧/文字链/幽灵按钮；禁用态给明确原因（“先选一个答案”）。
- 操作后自动推进（如选项选完自动下一题、确认需求后自动出计划），不要用户自己找 Tab；保留“上一步/回看”。
- 主流程之外的导航（概览/想法/任务/成员/产品）作为次级 Tab，视觉弱化；不要让它们打断主线。
- 等待/异步状态要可见且有人话进度（排队中 / AI 正在做 / 等你验收），完成后有明确下一步。

## 文案与排版

- 面向非技术用户：主流程禁用 Gitee、PR、分支、token、Worker、Job、仓库、接口等术语；需要时放到“管理员/高级”里并解释成人话。
- 标题短而有力；按钮用动词 + 结果（“确认，开始规划开发”“接受结果”“退回重做”）；错误提示说清怎么改。
- 中文正文 14–15px、行高 1.6；小标签 11–12px 可加字距/大写英文配合；数字用 `tabular-nums`。
- 状态标签用胶囊玻璃（成功/警告/危险/中性），不要大面积纯色块。

## 使用流程（给 Agent）

1. **确认场景**：要做什么页面/流程、用户是谁、主题（默认浅色 + 可切暗黑）、是否移动端。
2. **复制 token**：把 `references/design-tokens.css` 的 `:root` 与 `[data-theme="dark"]` 加入项目样式；如项目已有设计系统，用等价变量映射，不要另起一套风格。
3. **选模板与参考**：先看 `references/golden-demo.html` 的对应页面和 `references/patterns.md` 的配方；新项目可从 `references/starter-shell.html` 起步。
4. **实现与自查**：按“验收清单”逐项检查；用浏览器截浅色 + 暗黑 + 390 宽三组图，自己先看是否“高级、不简陋、不像模板后台”，再交付。

## 必须避免（反模式）

- ❌ 默认蓝白后台模板：纯白底 + 亮蓝按钮 + 普通卡片堆叠。
- ❌ 只把背景改黑当作暗黑主题；玻璃、边框、光晕、阴影不适配。
- ❌ 大面积廉价渐变、刺眼高饱和撞色、重投影、过多圆角/描边。
- ❌ 一屏堆满按钮、说明文字墙、所有信息平铺；缺少主操作。
- ❌ 只有静态页面、没有点击/切换/进度动效（或动效卡顿、夸张弹跳）。
- ❌ 在普通用户流程中出现技术黑话；使用原生 `alert/confirm/prompt`。
- ❌ 依赖外网字体、CDN、图片；写死小字体（<14px）或窄屏溢出。

## 验收清单

- [ ] 第一眼像有设计感的现代产品落地页/工作台，不像模板后台。
- [ ] 浅色/暗黑两套主题都完整；切换平滑并记忆；文字对比度足够。
- [ ] 毛玻璃层次、背景光晕/网格、渐变描边、精致排版与留白明显可见。
- [ ] 页面/步骤切换有渐进过渡；按钮/选项/进度/完成有动效；`prefers-reduced-motion` 已处理。
- [ ] 复杂流程有线性步骤条 + 唯一主按钮 + 可回看/回退；次级导航弱化。
- [ ] 主流程无技术黑话，中文人话、状态清晰、错误可操作。
- [ ] 1440 与 390 宽无横向溢出；可见文字 ≥14px；键盘焦点可见。
- [ ] 离线/本地可运行，无外网资源请求；无控制台报错；无原生弹窗。

## 本技能包文件

| 文件 | 用途 |
|---|---|
| `SKILL.md` | 本说明：原则、规范、使用流程、验收清单 |
| `references/design-tokens.css` | 可直接复制的浅色/暗黑 token、玻璃/按钮/卡片基础类、keyframes |
| `references/patterns.md` | 各组件与动效的 HTML/CSS/JS 配方 |
| `references/starter-shell.html` | 最小可运行起步页（玻璃侧栏 + hero + bento + 步骤条 + 主题切换 + 动效） |
| `references/golden-demo.html` | flux-pm v2 已确认完整 Demo（最权威的视觉与交互基准，含全部场景与两套主题） |

> 设计来源：`flux-pm v2` 已确认 Demo；配色取自 F.LUX 运营方案落地系统（浅色/暗黑紫梅色系）；布局与组件灵感参考 shadcn UI Kit 的现代 SaaS/落地页语言（只取设计语言，不复制其模板）。
