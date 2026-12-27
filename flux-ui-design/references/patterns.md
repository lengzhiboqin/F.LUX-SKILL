# flux-ui-design 组件与动效配方

> 所有代码默认使用 [`design-tokens.css`](design-tokens.css) 的变量；完整效果见 [`golden-demo.html`](golden-demo.html) 和 [`starter-shell.html`](starter-shell.html)。

## 1. 背景氛围（紫粉光晕 + 网格 + 噪点）

```css
.aurora-bg {
  position: fixed; inset: 0; z-index: -1; overflow: hidden; pointer-events: none;
  background:
    linear-gradient(180deg, var(--bg-1), var(--bg-2));
}
.aurora-bg::before {
  content: ""; position: absolute; inset: 0;
  background-image:
    linear-gradient(var(--grid-line) 1px, transparent 1px),
    linear-gradient(90deg, var(--grid-line) 1px, transparent 1px);
  background-size: 68px 68px;
  mask-image: radial-gradient(circle at 50% 20%, #000 0%, transparent 75%);
}
.blob { position: absolute; border-radius: 50%; filter: blur(70px); animation: blobDrift 16s var(--ease) infinite alternate; }
.blob-a { width: 520px; height: 520px; background: var(--blob-a); top: -160px; left: -120px; }
.blob-b { width: 460px; height: 460px; background: var(--blob-b); top: 120px; right: -140px; animation-delay: -6s; }
.blob-c { width: 420px; height: 420px; background: var(--blob-c); bottom: -180px; left: 32%; animation-delay: -11s; }
```

## 2. App Shell：毛玻璃侧栏 + 顶栏

```html
<div class="shell">
  <aside class="side glass">
    <div class="brand"><span class="brand-mark">⚡</span><div><b>flux-pm</b><small>TEAM WORKSPACE</small></div></div>
    <nav class="side-nav">
      <a class="active">我的项目</a>
      <a>下一步</a>
    </nav>
    <div class="side-foot">五步主线 · 写想法 → 理清需求 → 确认计划 → 等待开发 → 验收结果</div>
  </aside>
  <div class="main">
    <header class="topbar glass">
      <div class="crumb">我的项目</div>
      <div class="top-actions">
        <button class="icon-btn" id="themeBtn" aria-label="切换主题">☾</button>
        <button class="btn btn-ghost">重置演示</button>
      </div>
    </header>
    <main class="canvas"><!-- 页面内容 --></main>
  </div>
</div>
```

```css
.shell { display: grid; grid-template-columns: 264px minmax(0, 1fr); min-height: 100vh; }
.side { position: sticky; top: 18px; align-self: start; height: calc(100vh - 36px); margin: 18px 0 18px 18px; border-radius: var(--radius-lg); padding: 20px 16px; display: flex; flex-direction: column; gap: 18px; }
.side-nav a { display: flex; align-items: center; gap: 10px; padding: 10px 12px; border-radius: 14px; color: var(--ink-2); text-decoration: none; font-weight: 600; }
.side-nav a.active { color: var(--accent-strong); background: var(--accent-weak); box-shadow: inset 0 0 0 1px var(--line-2); }
.main { padding: 18px 24px 40px; min-width: 0; }
.topbar { position: sticky; top: 18px; z-index: 20; display: flex; align-items: center; justify-content: space-between; padding: 10px 14px 10px 20px; border-radius: 999px; }
.icon-btn { width: 38px; height: 38px; border-radius: 50%; border: 1px solid var(--hairline); background: var(--glass); cursor: pointer; }
@media (max-width: 900px) {
  .shell { grid-template-columns: 1fr; }
  .side { display: none; }
  .side.open { display: flex; position: fixed; inset: 12px auto 12px 12px; width: 264px; z-index: 60; }
}
```

## 3. 玻璃卡片与渐变描边卡

```css
/* 普通玻璃卡用 tokens 里的 .card；渐变描边卡： */
.card-gradient {
  position: relative; border-radius: var(--radius-lg); padding: 22px;
  background: var(--glass-2);
  -webkit-backdrop-filter: blur(22px) saturate(150%); backdrop-filter: blur(22px) saturate(150%);
  box-shadow: var(--shadow-soft);
  transition: transform .25s var(--ease), box-shadow .25s var(--ease);
}
.card-gradient::before {
  content: ""; position: absolute; inset: 0; border-radius: inherit; padding: 1px;
  background: var(--brand-grad);
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor; mask-composite: exclude;
  opacity: .55; pointer-events: none;
}
.card-gradient:hover { transform: translateY(-3px); box-shadow: var(--shadow-lift); }
.card-gradient:hover::before { opacity: 1; }
```

## 4. 按钮：渐变 + 按压 + 波纹 + 聚光

```html
<button class="btn btn-primary spotlight">继续体验 →</button>
```

```js
// 波纹：点击位置生成一圈扩散
document.addEventListener('pointerdown', (e) => {
  const btn = e.target.closest('.btn, .ripple');
  if (!btn) return;
  const r = btn.getBoundingClientRect();
  const i = document.createElement('i');
  i.className = 'ripple-dot';
  i.style.left = `${e.clientX - r.left}px`;
  i.style.top = `${e.clientY - r.top}px`;
  btn.appendChild(i);
  i.addEventListener('animationend', () => i.remove());
});
// 聚光：卡片/按钮跟随鼠标的径向高光
document.addEventListener('pointermove', (e) => {
  const el = e.target.closest('.spotlight, .card-gradient');
  if (!el) return;
  const r = el.getBoundingClientRect();
  el.style.setProperty('--mx', `${e.clientX - r.left}px`);
  el.style.setProperty('--my', `${e.clientY - r.top}px`);
});
```

```css
.btn { position: relative; overflow: hidden; }
.ripple-dot { position: absolute; width: 12px; height: 12px; margin: -6px 0 0 -6px; border-radius: 50%; background: rgba(255,255,255,.55); pointer-events: none; animation: rippleOut .55s var(--ease-out) forwards; }
.spotlight::after {
  content: ""; position: absolute; inset: 0; border-radius: inherit; pointer-events: none; opacity: 0;
  background: radial-gradient(180px circle at var(--mx, 50%) var(--my, 50%), var(--spot), transparent 65%);
  transition: opacity .25s var(--ease);
}
.spotlight:hover::after { opacity: 1; }
```

## 5. 步骤条（5 步线性主线）

```html
<ol class="steps glass-strong">
  <li class="done"><span class="dot">✓</span><div><b>写想法</b><small>一句话就够</small></div></li>
  <li class="current"><span class="dot">2</span><div><b>理清需求</b><small>AI 追问 + 需求卡</small></div></li>
  <li><span class="dot">3</span><div><b>确认计划</b><small>阶段与开始开发</small></div></li>
</ol>
```

```css
.steps { display: grid; grid-template-columns: repeat(5, 1fr); gap: 10px; list-style: none; margin: 0; padding: 12px 14px; border-radius: var(--radius-lg); }
.steps li { display: flex; align-items: center; gap: 10px; padding: 8px 10px; border-radius: 14px; color: var(--muted); position: relative; }
.steps li b { display: block; font-size: 13px; }
.steps li small { font-size: 11px; color: var(--muted); }
.steps .dot { width: 26px; height: 26px; flex: 0 0 26px; border-radius: 50%; display: grid; place-items: center; font-size: 12px; font-weight: 700; background: var(--track); color: var(--muted); }
.steps li.done .dot { background: var(--accent-grad); color: #fff; }
.steps li.current { background: var(--accent-weak); color: var(--accent-strong); }
.steps li.current .dot { background: var(--accent-grad); color: #fff; box-shadow: 0 0 0 4px var(--accent-weak); }
.steps li::after { content: ""; position: absolute; left: 44px; right: 8px; bottom: 6px; height: 2px; border-radius: 2px; background: var(--track); opacity: .6; }
.steps li.done::after, .steps li.current::after {
  background: linear-gradient(90deg, var(--accent), var(--soft), var(--accent));
  background-size: 200% 100%; animation: flowBar 3s linear infinite;
}
```

## 6. 进度环（SVG）

```html
<svg class="ring" viewBox="0 0 36 36" width="58" height="58" aria-hidden="true">
  <circle cx="18" cy="18" r="15.5" fill="none" stroke="var(--ring-track)" stroke-width="3"/>
  <circle class="ring-bar" cx="18" cy="18" r="15.5" fill="none" stroke="url(#g)" stroke-width="3"
          stroke-linecap="round" stroke-dasharray="97.4" stroke-dashoffset="60" transform="rotate(-90 18 18)"/>
  <defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="var(--accent)"/><stop offset="1" stop-color="var(--soft)"/></linearGradient></defs>
</svg>
```

用 JS 更新 `strokeDashoffset = C * (1 - progress)`（`C = 2πr ≈ 97.4`），进度变化时给 `transition: stroke-dashoffset .8s var(--ease-out)`。

## 7. 单题 AI 追问卡（一题一屏）

```html
<section class="card question-card">
  <div class="q-top"><span class="eyebrow">第 2 步 · 理清需求</span><span class="pill accent">第 1 / 3 题</span></div>
  <h2>提醒谁？</h2>
  <p class="muted">选一个最接近你想法的答案，选完会自动进入下一题。</p>
  <button class="option"><span class="key">A</span>后台所有处理人</button>
  <button class="option"><span class="key">B</span>指定负责人</button>
  <button class="option"><span class="key">C</span>仅当前在线的人</button>
</section>
```

```css
.question-card { padding: 30px 34px; border-radius: var(--radius-xl); position: relative; overflow: hidden; }
.question-card::before { content: ""; position: absolute; inset: 0; background: radial-gradient(520px circle at 92% 0%, var(--accent-weak), transparent 70%); pointer-events: none; }
.question-card h2 { font-size: clamp(28px, 3.4vw, 40px); letter-spacing: -.03em; margin: 8px 0 6px; }
.option { width: 100%; display: flex; align-items: center; gap: 14px; padding: 16px 18px; margin-top: 10px; border-radius: var(--radius); border: 1px solid var(--hairline); background: var(--glass); cursor: pointer; font-weight: 600; transition: transform .2s var(--ease), border-color .2s, background-color .2s; }
.option:hover { transform: translateX(3px); border-color: var(--accent); background: var(--glass-2); }
.option.selected { border-color: transparent; background: linear-gradient(var(--card), var(--card)) padding-box, var(--brand-grad) border-box; border: 1px solid transparent; }
.option .key { width: 30px; height: 30px; border-radius: 10px; display: grid; place-items: center; background: var(--accent-weak); color: var(--accent-strong); font-weight: 700; }
```

## 8. 推荐路线导览条

```html
<div class="guide glass-strong">
  <div class="guide-main"><span class="pill accent">● 推荐路线</span><b>第 2 步 / 共 5 步</b><span>下一步：回答问题，生成需求卡</span></div>
  <div class="guide-actions"><button class="btn btn-primary">继续体验 →</button><button class="btn btn-ghost">收起</button></div>
</div>
```

```css
.guide { display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; padding: 10px 12px 10px 16px; border-radius: 999px; }
.guide-main { display: flex; align-items: center; gap: 10px; font-size: 13px; min-width: 0; }
.guide-main span:last-child { color: var(--muted); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
```

## 9. 弹窗、抽屉、Toast

```css
.backdrop { position: fixed; inset: 0; z-index: 80; background: var(--overlay); -webkit-backdrop-filter: blur(6px); backdrop-filter: blur(6px); animation: fadeIn .2s var(--ease) both; display: grid; place-items: center; }
.modal { width: min(520px, calc(100vw - 32px)); padding: 24px; border-radius: var(--radius-lg); background: var(--glass-3); border: 1px solid var(--glass-border); box-shadow: var(--shadow); -webkit-backdrop-filter: blur(28px) saturate(160%); backdrop-filter: blur(28px) saturate(160%); animation: modalIn .26s var(--ease-out) both; }
.drawer { position: fixed; top: 12px; right: 12px; bottom: 12px; width: min(480px, calc(100vw - 24px)); padding: 24px; border-radius: var(--radius-lg); background: var(--glass-3); border: 1px solid var(--glass-border); box-shadow: var(--shadow); animation: drawerIn .26s var(--ease-out) both; }
.toast { position: fixed; left: 50%; bottom: 28px; z-index: 90; transform: translateX(-50%); padding: 10px 16px; border-radius: 999px; background: var(--ink); color: var(--paper); font-size: 13px; box-shadow: var(--shadow); animation: toastIn .28s var(--ease-out) both; }
```

## 10. 明暗主题切换（含 View Transition）

```js
const root = document.documentElement;
const saved = localStorage.getItem('flux.theme');
if (saved === 'dark' || saved === 'light') root.dataset.theme = saved;
const prefersDark = matchMedia('(prefers-color-scheme: dark)').matches;
if (!saved && prefersDark) root.dataset.theme = 'dark';

function setTheme(next) {
  const apply = () => { root.dataset.theme = next; localStorage.setItem('flux.theme', next); };
  const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (!document.startViewTransition || reduce) { apply(); return; }
  document.startViewTransition(apply);
}
document.getElementById('themeBtn')?.addEventListener('click', () => {
  setTheme(root.dataset.theme === 'dark' ? 'light' : 'dark');
});
```

## 11. 页面 / 步骤切换渐进过渡

```css
.view-enter { animation: riseIn .42s var(--ease-out) both; }
.view-enter > * { animation: riseIn .45s var(--ease-out) both; animation-delay: calc(var(--i, 0) * 55ms); }
.view-leave { animation: ghostOut .22s var(--ease) both; pointer-events: none; }
```

```js
function swapView(container, renderNext) {
  const old = container.firstElementChild;
  const next = renderNext();
  if (!old || matchMedia('(prefers-reduced-motion: reduce)').matches) {
    container.replaceChildren(next); return;
  }
  next.classList.add('view-enter');
  Array.from(next.children).forEach((el, i) => el.style.setProperty('--i', i));
  old.classList.add('view-leave');
  container.appendChild(next);
  old.addEventListener('animationend', () => old.remove(), { once: true });
  setTimeout(() => old.remove(), 260);
}
```

## 12. AI 思考 / 进度流光

```css
.ai-thinking {
  display: inline-flex; align-items: center; gap: 8px; padding: 7px 12px; border-radius: 999px;
  background: var(--glass-2); border: 1px solid var(--hairline); font-size: 12px; color: var(--ink-2);
}
.ai-thinking i { width: 6px; height: 6px; border-radius: 50%; background: var(--accent); animation: dotPulse 1.2s var(--ease) infinite; }
.ai-thinking i:nth-child(2) { animation-delay: .18s; }
.ai-thinking i:nth-child(3) { animation-delay: .36s; }
@keyframes dotPulse { 0%, 100% { opacity: .25; transform: scale(.8); } 50% { opacity: 1; transform: scale(1.2); } }
.shimmer { background: linear-gradient(90deg, var(--track) 25%, var(--glass-3) 50%, var(--track) 75%); background-size: 200% 100%; animation: shimmer 1.6s linear infinite; border-radius: 8px; }
```

## 13. 验收固定操作条

```css
.action-bar {
  position: sticky; bottom: 14px; z-index: 30; display: flex; align-items: center; justify-content: space-between; gap: 12px;
  margin-top: 16px; padding: 12px 14px 12px 20px; border-radius: 999px;
  background: var(--glass-2); border: 1px solid var(--glass-border); box-shadow: var(--shadow);
  -webkit-backdrop-filter: blur(26px) saturate(160%); backdrop-filter: blur(26px) saturate(160%);
}
.action-bar .hint { color: var(--ink-2); font-size: 13px; }
.action-bar .actions { display: flex; gap: 10px; }
@media (max-width: 640px) { .action-bar { border-radius: var(--radius); flex-direction: column; align-items: stretch; } .action-bar .actions { justify-content: flex-end; } }
```

## 14. 响应式与可读性要点

- 断点建议：`1180px`（双栏收窄）、`900px`（侧栏抽屉化）、`640px`（单列/按钮组换行）。
- 主内容最大宽度 `min(1240px, 100%)`，居中留白；卡片网格 `repeat(auto-fit, minmax(280px, 1fr))`。
- 可见文字最小 14px；小标签 11–12px 仅用于辅助信息；正文行高 ≥1.6。
- 固定操作条/Toast 不得遮挡主按钮与关键文本；窄屏留出底部安全间距。
- 所有交互元素有 `:focus-visible`；图标按钮带 `aria-label`；弹窗关闭后焦点回到触发点。
