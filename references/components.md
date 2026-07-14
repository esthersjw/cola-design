# 组件库

> 20个经过验证的可复用组件，按使用频率排序。直接复制代码使用。

---

## 1. 卡片组件库（5种变体）

根据信息展示场景选用不同卡片风格。

---

### 1A. 杂志裁切风卡片

适用场景：需要大气场的标题卡、功能展示、首屏核心卖点

```html
<div class="magazine-card">
  <h3 class="card-title">大标题文字</h3>
  <p class="card-desc">描述文字</p>
  <span class="card-aux">AUX LABEL</span>
</div>
```

```css
.magazine-card {
  padding: 32px 24px 20px;
}
.magazine-card .card-title {
  font-family: 'Fraunces', 'Noto Serif SC', serif;
  font-size: 2rem;
  font-weight: 900;
  line-height: 1.15;
  color: var(--ink);
  min-height: 120px;
}
.magazine-card .card-desc {
  font-size: 0.8rem;
  color: var(--ink-light);
  margin-top: 16px;
}
.magazine-card .card-aux {
  font-size: 0.7rem;
  color: var(--orange);
  margin-top: 8px;
  font-weight: 500;
}
```

---

### 1B. 编号主导卡片

适用场景：步骤列表、问题清单、并列要点（需要视觉层次）

```html
<div class="number-card">
  <span class="card-number">01</span>
  <h3 class="card-title">标题</h3>
  <p class="card-desc">描述内容</p>
</div>
```

```css
.number-card {
  position: relative;
  padding: 28px 24px;
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 1px 4px rgba(0,0,0,0.04);
}
.number-card .card-number {
  position: absolute;
  top: -10px;
  right: 10px;
  font-family: 'Fraunces', serif;
  font-size: 5.5rem;
  font-weight: 900;
  color: rgba(43, 127, 216, 0.08);
  line-height: 1;
  pointer-events: none;
}
.number-card .card-title {
  font-family: 'Noto Serif SC', serif;
  font-size: 1.05rem;
  font-weight: 700;
  margin-bottom: 8px;
  position: relative;
}
.number-card .card-desc {
  font-size: 0.85rem;
  color: var(--ink-light);
  margin-bottom: 12px;
  position: relative;
}
```

**变体**: 编号颜色按品牌三色轮换（蓝/黄/红）
```css
.number-card:nth-child(3n+1) .card-number { color: rgba(43, 127, 216, 0.08); }
.number-card:nth-child(3n+2) .card-number { color: rgba(244, 215, 88, 0.15); }
.number-card:nth-child(3n) .card-number { color: rgba(232, 74, 95, 0.1); }
```

---

### 1C. 标签卡片

适用场景：分类展示、功能矩阵、带标签的信息卡

```html
<div class="tag-card">
  <span class="card-pill card-pill--blue">分类标签</span>
  <h3 class="card-title">标题</h3>
  <p class="card-desc">描述内容</p>
</div>
```

```css
.tag-card {
  background: #fff;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 1px 4px rgba(0,0,0,0.04);
}
.tag-card .card-pill {
  display: inline-block;
  padding: 3px 12px;
  border-radius: 20px;
  font-size: 0.7rem;
  font-weight: 500;
  margin-bottom: 14px;
}
/* pill颜色变体 */
.tag-card .card-pill--blue { background: rgba(43,127,216,0.1); color: var(--orange); }
.tag-card .card-pill--yellow { background: rgba(244,215,88,0.25); color: #9a8100; }
.tag-card .card-pill--red { background: rgba(232,74,95,0.1); color: var(--warm-white); }
.tag-card .card-title {
  font-family: 'Noto Serif SC', serif;
  font-size: 1.05rem;
  font-weight: 700;
  margin-bottom: 8px;
}
.tag-card .card-desc {
  font-size: 0.85rem;
  color: var(--ink-light);
}
```

---

### 1D. 侧边icon卡片

适用场景：带图标的功能说明、能力展示、工具介绍

```html
<div class="icon-card">
  <div class="card-icon-area card-icon-area--blue">📦</div>
  <div class="card-content">
    <h3 class="card-title">标题</h3>
    <p class="card-desc">描述内容</p>
  </div>
</div>
```

```css
.icon-card {
  display: flex;
  align-items: stretch;
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 1px 4px rgba(0,0,0,0.04);
  min-height: 130px;
}
.icon-card .card-icon-area {
  flex: 0 0 33%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2.8rem;
}
/* icon区颜色变体 */
.icon-card .card-icon-area--blue { background: rgba(43,127,216,0.06); }
.icon-card .card-icon-area--yellow { background: rgba(244,215,88,0.12); }
.icon-card .card-icon-area--red { background: rgba(232,74,95,0.06); }
.icon-card .card-content {
  flex: 1;
  padding: 18px 16px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.icon-card .card-title {
  font-family: 'Noto Serif SC', serif;
  font-size: 0.95rem;
  font-weight: 700;
  margin-bottom: 6px;
}
.icon-card .card-desc {
  font-size: 0.8rem;
  color: var(--ink-light);
}
```

---

### 1E. 引用块风格卡片（4种变体）

适用场景：观点/洞察展示、Key Insights、重点提炼、用户语录。根据内容调性选用不同风格。

**绝对禁止使用HTML默认blockquote、border-left: 3px solid #ccc等默认引用样式。必须从以下4种中选用。**

---

#### 1E-A. 左粗线+大引号

适合正文中嵌入引用、用户语录、核心观点。信息密度适中。

```html
<div class="quote-bar">
  <div class="quote-text">引用文字内容</div>
  <div class="quote-source">— 来源</div>
</div>
```

```css
.quote-bar {
  border-left: 8px solid var(--orange);
  padding: 32px 32px 32px 40px;
  position: relative;
}
.quote-bar::before {
  content: '\201C';
  font-family: 'Fraunces', serif;
  font-size: 120px;
  color: var(--orange);
  opacity: 0.15;
  position: absolute;
  top: -20px; left: 20px;
  line-height: 1;
}
.quote-bar .quote-text {
  font-family: 'Noto Serif SC', serif;
  font-size: 28px;
  line-height: 1.8;
  color: var(--ink);
  font-weight: 700;
}
.quote-bar .quote-source {
  margin-top: 20px;
  font-size: 16px;
  color: var(--ink-light);
}
```

---

#### 1E-B. 橙色满底卡片

适合金句、核心观点、需要强调的用户语录。视觉冲击力最强。

```html
<div class="quote-solid">
  <div class="quote-text">引用文字内容</div>
  <div class="quote-source">— 来源</div>
</div>
```

```css
.quote-solid {
  background: var(--orange);
  border-radius: 20px;
  padding: 48px;
  color: #fff;
}
.quote-solid .quote-text {
  font-family: 'Huiwen Mincho', serif;
  font-size: 30px;
  line-height: 1.7;
  font-weight: normal;
}
.quote-solid .quote-source {
  margin-top: 24px;
  font-size: 16px;
  opacity: 0.75;
  text-align: right;
}
```

---

#### 1E-C. 上下横线夹引用

适合居中展示的金句、核心论点、分割式强调。简洁有力。

```html
<div class="quote-lines">
  <div class="quote-text">引用文字内容</div>
  <div class="quote-source">— 来源</div>
</div>
```

```css
.quote-lines {
  border-top: 4px solid var(--orange);
  border-bottom: 4px solid var(--orange);
  padding: 44px 32px;
  text-align: center;
}
.quote-lines .quote-text {
  font-family: 'Huiwen Mincho', serif;
  font-size: 30px;
  line-height: 1.7;
  color: var(--ink);
}
.quote-lines .quote-source {
  margin-top: 24px;
  font-size: 15px;
  color: var(--orange-deep);
  font-weight: 600;
  letter-spacing: 2px;
}
```

---

#### 1E-D. 标签式引用

适合分类展示的引用、用户故事、有明确来源标签的内容。

```html
<div class="quote-tag">
  <span class="tag">USER STORY</span>
  <div class="quote-text">引用文字内容</div>
  <div class="quote-source">— 来源</div>
</div>
```

```css
.quote-tag .tag {
  display: inline-block;
  background: var(--orange);
  color: #fff;
  font-family: 'Fira Code', monospace;
  font-size: 14px;
  padding: 6px 16px;
  border-radius: 6px;
  margin-bottom: 20px;
  letter-spacing: 1px;
}
.quote-tag .quote-text {
  font-size: 28px;
  line-height: 1.8;
  color: var(--ink);
  font-weight: 500;
  padding-left: 24px;
  border-left: 4px solid var(--orange-light);
}
.quote-tag .quote-source {
  margin-top: 20px;
  padding-left: 24px;
  font-size: 15px;
  color: var(--ink-light);
}
```

**变体标签**: `USER STORY` / `KEY INSIGHT` / `AHA MOMENT` / `FEATURE`

---

**使用建议**: 1E-A适合正文内嵌引用，1E-B适合金句/强调视觉冲击，1E-C适合居中分割式强调，1E-D适合分类展示用户故事

---

## 2. Section Header（数字+标题组合）

大装饰数字 + 正式标题，制造视觉层级。

```html
<div class="section-header">
  <span class="section-number">01</span>
  <h2 class="section-title">Section标题</h2>
</div>
```

```css
.section-number {
  font-family: 'Fraunces', serif;
  font-style: italic;
  font-size: clamp(1.4rem, 3vw, 2rem);
  color: var(--blue, #F1752D);
  opacity: 0.3;
  display: block;
  margin-bottom: 0.25rem;
}
.section-title {
  font-family: 'Noto Serif SC', serif;
  font-weight: 900;
  font-size: clamp(1.4rem, 3vw, 2.2rem);
  color: var(--ink, #1A1A2E);
}
```

---

## 3. 引用块 / Key Insight

三种风格可选（不使用传统左色条）：

### 3A. 大引号装饰

白底圆角卡片 + oversized引号，杂志感。

```html
<div class="key-insight quote-deco">
  <p>重要观点或引用内容</p>
</div>
```

```css
.quote-deco {
  position: relative;
  padding: 32px 32px 32px 56px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.04);
}
.quote-deco::before {
  content: '\201C';
  position: absolute;
  top: 16px;
  left: 20px;
  font-family: 'Fraunces', serif;
  font-size: 3.5rem;
  line-height: 1;
  color: var(--blue, #F1752D);
  opacity: 0.6;
}
.quote-deco p {
  font-size: 0.95rem;
  line-height: 1.9;
  color: var(--ink-light, #4A4A5A);
}
```

### 3B. 手写批注风

虚线边框 + Caveat字体标签，笔记批注感。

```html
<div class="key-insight quote-note">
  <span class="quote-note-tag">Key Insight ✦</span>
  <p>重要观点或引用内容</p>
</div>
```

```css
.quote-note {
  position: relative;
  padding: 24px 28px;
  background: white;
  border-radius: 10px;
  border: 1.5px dashed rgba(43, 127, 216, 0.3);
}
.quote-note-tag {
  position: absolute;
  top: -10px;
  left: 20px;
  font-family: 'Caveat', cursive;
  font-size: 1rem;
  color: var(--blue, #F1752D);
  background: var(--cream, #fefcf6);
  padding: 0 8px;
  font-weight: 700;
}
.quote-note p {
  font-size: 0.93rem;
  line-height: 1.85;
  color: var(--ink-light, #4A4A5A);
}
```

**变体标签**: `Key Insight ✦` / `注意 ⚡` / `核心原则 🔑`

### 3C. 纯排版强调

极短装饰线 + 斜体加粗，极简，内容即风格。

```html
<div class="key-insight quote-typo">
  <p>重要观点或引用内容</p>
</div>
```

```css
.quote-typo {
  position: relative;
  padding: 20px 28px 20px 40px;
}
.quote-typo::before {
  content: '';
  position: absolute;
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
  width: 3px;
  height: 60%;
  background: var(--yellow, #1A1A2E);
  border-radius: 2px;
}
.quote-typo p {
  font-size: 1rem;
  line-height: 1.85;
  color: var(--ink, #1A1A2E);
  font-weight: 500;
  font-style: italic;
}
```

**使用建议**: 3A适合长引用/关键洞察，3B适合提示/注意事项，3C适合短金句/核心原则

---

## 4. Scroll Reveal容器

几乎每页必用的入场动效。

```html
<div class="reveal">内容</div>
<div class="reveal reveal-d1">延迟0.1s</div>
<div class="reveal reveal-d2">延迟0.2s</div>
```

```css
.reveal {
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.7s cubic-bezier(0.16, 1, 0.3, 1),
              transform 0.7s cubic-bezier(0.16, 1, 0.3, 1);
}
.reveal.visible {
  opacity: 1;
  transform: none;
}
.reveal-d1 { transition-delay: 0.1s; }
.reveal-d2 { transition-delay: 0.2s; }
.reveal-d3 { transition-delay: 0.3s; }
.reveal-d4 { transition-delay: 0.4s; }
.reveal-d5 { transition-delay: 0.5s; }

@media (prefers-reduced-motion: reduce) {
  .reveal { opacity: 1; transform: none; transition: none; }
}
```

**JS配套**（放在body底部）:
```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.12 });
document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
```

---

## 5. 代码面板（4种变体）

代码/配置/命令展示块。根据页面调性选用不同风格。

---

### 5A. macOS窗口 Window Frame

经典macOS窗口chrome，适合展示真实代码片段。

```html
<div class="code-macos">
  <div class="code-titlebar">
    <div class="code-dots">
      <span class="dot"></span><span class="dot"></span><span class="dot"></span>
    </div>
    <span class="code-filename">filename.ts</span>
  </div>
  <div class="code-body">
    <pre><code>// 代码内容</code></pre>
  </div>
</div>
```

```css
.code-macos {
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 12px 48px rgba(0,0,0,0.15);
}
.code-macos .code-titlebar {
  background: #2d2d3a;
  padding: 12px 16px;
  display: flex;
  align-items: center;
  gap: 8px;
}
.code-macos .code-dots { display: flex; gap: 6px; }
.code-macos .dot { width: 12px; height: 12px; border-radius: 50%; }
.code-macos .dot:nth-child(1) { background: #ff5f56; }
.code-macos .dot:nth-child(2) { background: #ffbd2e; }
.code-macos .dot:nth-child(3) { background: #27c93f; }
.code-macos .code-filename {
  flex: 1;
  text-align: center;
  font-family: 'Fira Code', monospace;
  font-size: 0.7rem;
  color: var(--ink-faint);
}
.code-macos .code-body {
  background: #1a1b26;
  padding: 24px;
}
.code-macos pre {
  font-family: 'Fira Code', monospace;
  font-size: 0.82rem;
  line-height: 1.9;
  color: #a9b1d6;
  margin: 0;
}
```

**语法高亮色**: `.kw { color: #bb9af7; }` `.fn { color: #7aa2f7; }` `.str { color: #9ece6a; }` `.cm { color: #565f89; }`

---

### 5B. 笔记本纸 Notebook Paper

温暖纸质感，适合伪代码、Markdown笔记、配置说明。

```html
<div class="code-notebook">
  <div class="code-holes"></div>
  <div class="code-tab">✏️ 文件名</div>
  <pre><code>内容</code></pre>
</div>
```

```css
.code-notebook {
  background: #fffef8;
  border: 1px solid #e8e4d9;
  border-radius: 4px;
  padding: 0;
  position: relative;
  box-shadow: 2px 3px 0 #e8e4d9;
}
.code-notebook .code-holes {
  position: absolute;
  left: 28px;
  top: 0;
  bottom: 0;
  width: 1px;
  background: rgba(232,74,95,0.2);
}
.code-notebook .code-tab {
  padding: 8px 16px 8px 48px;
  border-bottom: 1px solid #e8e4d9;
  font-family: 'Caveat', cursive;
  font-size: 1rem;
  color: var(--orange);
  font-weight: 700;
}
.code-notebook pre {
  font-family: 'Fira Code', monospace;
  font-size: 0.8rem;
  line-height: 2.2;
  color: var(--ink);
  margin: 0;
  padding: 16px 20px 16px 48px;
  background-image: repeating-linear-gradient(
    transparent, transparent 31px, rgba(43,127,216,0.05) 31px, rgba(43,127,216,0.05) 32px
  );
}
```

**语法高亮色**: `.kw { color: var(--orange); font-weight: 700; }` `.str { color: var(--warm-white); }` `.cm { color: var(--ink-faint); }`

---

### 5C. 打字机 Typewriter

复古打字机输出风格，适合流程描述、步骤输出。

```html
<div class="code-typewriter">
  <pre><code>内容
<span class="cursor"></span></code></pre>
</div>
```

```css
.code-typewriter {
  background: #f5f0e8;
  border: 2px solid #d4c9b5;
  padding: 32px 28px;
  position: relative;
}
.code-typewriter::before {
  content: 'TYPEWRITER OUTPUT';
  position: absolute;
  top: -11px;
  left: 20px;
  font-family: 'Fira Code', monospace;
  font-size: 0.6rem;
  letter-spacing: 2px;
  color: var(--ink-faint);
  background: #f5f0e8;
  padding: 0 8px;
}
.code-typewriter pre {
  font-family: 'Fira Code', monospace;
  font-size: 0.82rem;
  line-height: 2;
  color: var(--ink);
  margin: 0;
  letter-spacing: 0.5px;
}
.code-typewriter .kw { color: var(--orange); text-decoration: underline; text-underline-offset: 3px; }
.code-typewriter .str { color: var(--warm-white); }
.code-typewriter .cm { color: var(--ink-faint); font-style: italic; }
.code-typewriter .cursor {
  display: inline-block;
  width: 8px;
  height: 1.1em;
  background: var(--ink);
  vertical-align: middle;
  animation: blink 1s step-end infinite;
}
@keyframes blink { 50% { opacity: 0; } }
```

---

### 5D. 极简白底 Clean White

白色背景极简风，适合轻量代码展示、嵌入正文。

```html
<div class="code-clean">
  <span class="code-corner-tag">JS</span>
  <pre><code>代码内容</code></pre>
</div>
```

```css
.code-clean {
  background: white;
  border-radius: 16px;
  padding: 32px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.04);
  position: relative;
}
.code-clean .code-corner-tag {
  position: absolute;
  top: 16px;
  right: 20px;
  font-family: 'Fira Code', monospace;
  font-size: 0.6rem;
  color: var(--ink-faint);
  padding: 2px 8px;
  border: 1px solid rgba(0,0,0,0.08);
  border-radius: 4px;
}
.code-clean pre {
  font-family: 'Fira Code', monospace;
  font-size: 0.82rem;
  line-height: 2;
  color: var(--ink);
  margin: 0;
}
.code-clean .kw { color: var(--orange); font-weight: 600; }
.code-clean .fn { color: #7c3aed; }
.code-clean .str { color: var(--warm-white); }
.code-clean .cm { color: #94a3b8; }
.code-clean .highlight-line {
  background: rgba(43,127,216,0.06);
  margin: 0 -32px;
  padding: 0 32px;
  border-left: 3px solid var(--orange);
}
```

**使用建议**: 5A适合真实代码展示，5B适合笔记/伪代码，5C适合流程/步骤输出，5D适合嵌入正文的轻量代码

---

## 6. Pull Quote（大字引用+装饰引号）

用于强调核心金句。

```html
<div class="viral-pullquote">
  <p>核心金句内容</p>
</div>
```

```css
.viral-pullquote {
  padding: 36px 40px;
  background: var(--cream, #fefcf6);
  border-radius: 16px;
  border: 2px solid var(--yellow, #1A1A2E);
  position: relative;
}
.viral-pullquote::before {
  content: '"';
  font-family: 'Fraunces', serif;
  font-size: 5rem;
  color: var(--yellow, #1A1A2E);
  position: absolute;
  top: -10px; left: 20px;
  opacity: 0.5;
  line-height: 1;
}
.viral-pullquote p {
  font-family: 'Noto Serif SC', serif;
  font-size: clamp(1.1rem, 2vw, 1.4rem);
  font-weight: 700;
  line-height: 1.8;
}
```

---

## 7. 对话气泡组（Chat Bubbles）

用户与AI的对话展示。

```html
<div class="chat-container">
  <div class="chat-bubble user">用户说的话</div>
  <div class="chat-bubble ai">AI回复的内容</div>
</div>
```

```css
.chat-container {
  display: flex;
  flex-direction: column;
  gap: 16px;
  max-width: 640px;
}
.chat-bubble {
  padding: 14px 20px;
  border-radius: 18px;
  max-width: 85%;
  font-size: 0.9rem;
  line-height: 1.6;
}
.chat-bubble.user {
  background: var(--yellow, #1A1A2E);
  color: var(--ink, #1A1A2E);
  align-self: flex-end;
  border-bottom-right-radius: 4px;
}
.chat-bubble.ai {
  background: var(--blue, #F1752D);
  color: #fefcf6;
  align-self: flex-start;
  border-bottom-left-radius: 4px;
}
```

---

## 8. Tip Header（超大装饰数字+标题）

用超大半透明数字制造视觉冲击。

```html
<div class="tip-header">
  <span class="tip-number">01</span>
  <h2 class="tip-title">标题内容</h2>
</div>
```

```css
.tip-number {
  font-family: 'Fraunces', serif;
  font-size: clamp(3rem, 8vw, 7rem);
  font-weight: 900;
  color: var(--blue, #F1752D);
  opacity: 0.15;
  line-height: 0.85;
  display: block;
}
.tip-title {
  font-family: 'Noto Serif SC', serif;
  font-weight: 900;
  font-size: clamp(1.4rem, 3vw, 2.2rem);
  margin-top: -0.5rem;
}
```

---

## 9. 导航栏（Fixed + Backdrop Blur）

固定在顶部的毛玻璃导航。

```html
<nav>
  <span class="nav-logo">品牌名</span>
  <div class="nav-links">
    <a href="#section1">链接1</a>
    <a href="#section2">链接2</a>
  </div>
</nav>
```

```css
nav {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
  padding: 1rem 2rem;
  background: rgba(254,252,246,.85);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(26,26,26,.06);
  display: flex;
  align-items: center;
  justify-content: space-between;
}
nav.scrolled {
  box-shadow: 0 2px 20px rgba(0,0,0,.06);
}
.nav-links {
  display: flex;
  gap: 2rem;
}
.nav-links a {
  text-decoration: none;
  color: var(--ink, #1A1A2E);
  font-size: 0.85rem;
  position: relative;
}
.nav-links a::after {
  content: '';
  position: absolute;
  bottom: -4px; left: 0; right: 0;
  height: 2px;
  background: var(--yellow, #1A1A2E);
  transform: scaleX(0);
  transition: transform .25s ease-out;
}
.nav-links a:hover::after {
  transform: scaleX(1);
}
```

---

## 10. 三列Chair卡片（5种变体）

三列并排卡片，用于并列展示要点/步骤/功能。根据内容风格选用。

---

### 10A. 大编号叠底 Giant Number

半透明大编号做装饰，适合步骤列表、问题清单。

```html
<div class="chair-number-grid">
  <div class="chair-number-card">
    <span class="chair-big-num">01</span>
    <h3>标题</h3>
    <p>描述内容</p>
  </div>
  <div class="chair-number-card">
    <span class="chair-big-num">02</span>
    <h3>标题</h3>
    <p>描述内容</p>
  </div>
  <div class="chair-number-card">
    <span class="chair-big-num">03</span>
    <h3>标题</h3>
    <p>描述内容</p>
  </div>
</div>
```

```css
.chair-number-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
.chair-number-card {
  position: relative;
  background: white;
  border-radius: 20px;
  padding: 40px 24px 28px;
  box-shadow: 0 4px 24px rgba(0,0,0,0.05);
  overflow: hidden;
}
.chair-number-card .chair-big-num {
  position: absolute;
  top: -15px;
  right: -5px;
  font-family: 'Fraunces', serif;
  font-size: 6rem;
  font-weight: 900;
  line-height: 1;
  pointer-events: none;
}
.chair-number-card:nth-child(1) .chair-big-num { color: rgba(43,127,216,0.08); }
.chair-number-card:nth-child(2) .chair-big-num { color: rgba(244,215,88,0.15); }
.chair-number-card:nth-child(3) .chair-big-num { color: rgba(232,74,95,0.08); }
.chair-number-card h3 {
  font-family: 'Noto Serif SC', serif;
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 10px;
  position: relative;
}
.chair-number-card p {
  font-size: 0.85rem;
  color: var(--ink-light);
  line-height: 1.7;
  position: relative;
}
```

---

### 10B. 杂志排版 Magazine Editorial

纯排版感，无卡片背景，适合理念/原则/哲学类内容。

```html
<div class="chair-magazine-grid">
  <div class="chair-magazine-card">
    <div class="chair-num">i.</div>
    <h3>标题</h3>
    <p>描述内容</p>
    <span class="chair-tag">标签</span>
  </div>
  <div class="chair-magazine-card">
    <div class="chair-num">ii.</div>
    <h3>标题</h3>
    <p>描述内容</p>
    <span class="chair-tag">标签</span>
  </div>
  <div class="chair-magazine-card">
    <div class="chair-num">iii.</div>
    <h3>标题</h3>
    <p>描述内容</p>
    <span class="chair-tag">标签</span>
  </div>
</div>
```

```css
.chair-magazine-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 28px; }
.chair-magazine-card {
  position: relative;
  padding: 32px 0;
}
.chair-magazine-card::after {
  content: '';
  position: absolute;
  bottom: 0; left: 0; right: 0;
  height: 1px;
  background: var(--ink);
  opacity: 0.1;
}
.chair-magazine-card .chair-num {
  font-family: 'Fraunces', serif;
  font-size: 0.75rem;
  font-style: italic;
  color: var(--ink-faint);
  margin-bottom: 12px;
}
.chair-magazine-card h3 {
  font-family: 'Fraunces', serif;
  font-size: 1.4rem;
  font-weight: 900;
  line-height: 1.2;
  margin-bottom: 12px;
}
.chair-magazine-card p {
  font-size: 0.85rem;
  color: var(--ink-light);
  line-height: 1.8;
}
.chair-magazine-card .chair-tag {
  display: inline-block;
  margin-top: 16px;
  font-family: 'Fira Code', monospace;
  font-size: 0.65rem;
  color: var(--orange);
  text-transform: uppercase;
  letter-spacing: 1px;
}
```

---

### 10C. 手绘虚线框 Dashed Sketch

虚线边框 + Caveat标签，手绘草图感，适合技能/工具/特性介绍。

```html
<div class="chair-dashed-grid">
  <div class="chair-dashed-card">
    <span class="chair-label">Label #1</span>
    <h3>标题</h3>
    <p>描述内容</p>
  </div>
  <div class="chair-dashed-card">
    <span class="chair-label">Label #2</span>
    <h3>标题</h3>
    <p>描述内容</p>
  </div>
  <div class="chair-dashed-card">
    <span class="chair-label">Label #3</span>
    <h3>标题</h3>
    <p>描述内容</p>
  </div>
</div>
```

```css
.chair-dashed-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
.chair-dashed-card {
  border: 2px dashed;
  border-radius: 16px;
  padding: 28px 22px;
  position: relative;
  background: white;
}
.chair-dashed-card:nth-child(1) { border-color: rgba(43,127,216,0.3); }
.chair-dashed-card:nth-child(2) { border-color: rgba(244,215,88,0.5); }
.chair-dashed-card:nth-child(3) { border-color: rgba(232,74,95,0.3); }
.chair-dashed-card .chair-label {
  position: absolute;
  top: -10px;
  left: 16px;
  font-family: 'Caveat', cursive;
  font-size: 0.95rem;
  font-weight: 700;
  background: var(--cream);
  padding: 0 8px;
}
.chair-dashed-card:nth-child(1) .chair-label { color: var(--orange); }
.chair-dashed-card:nth-child(2) .chair-label { color: #9a8100; }
.chair-dashed-card:nth-child(3) .chair-label { color: var(--warm-white); }
.chair-dashed-card h3 {
  font-family: 'Noto Serif SC', serif;
  font-size: 1.05rem;
  font-weight: 700;
  margin-bottom: 8px;
  margin-top: 6px;
}
.chair-dashed-card p {
  font-size: 0.85rem;
  color: var(--ink-light);
  line-height: 1.7;
}
```

---

### 10D. 渐变底卡 Gradient Fill

品牌色渐变背景，适合功能亮点/核心卖点展示。

```html
<div class="chair-gradient-grid">
  <div class="chair-gradient-card">
    <div class="chair-emoji">🎯</div>
    <h3>标题</h3>
    <p>描述内容</p>
  </div>
  <div class="chair-gradient-card">
    <div class="chair-emoji">🛠️</div>
    <h3>标题</h3>
    <p>描述内容</p>
  </div>
  <div class="chair-gradient-card">
    <div class="chair-emoji">🔐</div>
    <h3>标题</h3>
    <p>描述内容</p>
  </div>
</div>
```

```css
.chair-gradient-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
.chair-gradient-card {
  border-radius: 20px;
  padding: 32px 24px;
  position: relative;
  overflow: hidden;
}
.chair-gradient-card:nth-child(1) { background: linear-gradient(145deg, rgba(43,127,216,0.08), rgba(43,127,216,0.02)); }
.chair-gradient-card:nth-child(2) { background: linear-gradient(145deg, rgba(244,215,88,0.15), rgba(244,215,88,0.03)); }
.chair-gradient-card:nth-child(3) { background: linear-gradient(145deg, rgba(232,74,95,0.08), rgba(232,74,95,0.02)); }
.chair-gradient-card .chair-emoji {
  font-size: 2rem;
  margin-bottom: 16px;
}
.chair-gradient-card h3 {
  font-family: 'Noto Serif SC', serif;
  font-size: 1.05rem;
  font-weight: 700;
  margin-bottom: 10px;
}
.chair-gradient-card p {
  font-size: 0.85rem;
  color: var(--ink-light);
  line-height: 1.7;
}
```

---

### 10E. 纯文字排版 Typography Only

无卡片、无背景，仅用短色条和排版区分，适合理念/价值观/设计哲学。

```html
<div class="chair-typo-grid">
  <div class="chair-typo-card">
    <div class="chair-divider"></div>
    <h3>标题</h3>
    <p>描述内容</p>
    <span class="chair-meta">分类标签</span>
  </div>
  <div class="chair-typo-card">
    <div class="chair-divider"></div>
    <h3>标题</h3>
    <p>描述内容</p>
    <span class="chair-meta">分类标签</span>
  </div>
  <div class="chair-typo-card">
    <div class="chair-divider"></div>
    <h3>标题</h3>
    <p>描述内容</p>
    <span class="chair-meta">分类标签</span>
  </div>
</div>
```

```css
.chair-typo-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 48px; }
.chair-typo-card .chair-divider {
  width: 32px;
  height: 3px;
  margin-bottom: 20px;
}
.chair-typo-card:nth-child(1) .chair-divider { background: var(--orange); }
.chair-typo-card:nth-child(2) .chair-divider { background: var(--dark); }
.chair-typo-card:nth-child(3) .chair-divider { background: var(--warm-white); }
.chair-typo-card h3 {
  font-family: 'Fraunces', serif;
  font-size: 1.3rem;
  font-weight: 900;
  margin-bottom: 12px;
  line-height: 1.3;
}
.chair-typo-card p {
  font-size: 0.88rem;
  color: var(--ink-light);
  line-height: 1.9;
}
.chair-typo-card .chair-meta {
  margin-top: 16px;
  font-family: 'Fira Code', monospace;
  font-size: 0.65rem;
  color: var(--ink-faint);
  text-transform: uppercase;
  letter-spacing: 1px;
}
```

**使用建议**: 10A适合步骤/编号类，10B适合理念/哲学类，10C适合技能/工具介绍，10D适合功能卖点/特性，10E适合极简排版语境

---

## 11. 系统流程条（Flow Arrow）

用箭头连接的流程展示。

```html
<div class="system-flow">
  <span>步骤1</span>
  <span class="flow-arrow">→</span>
  <span>步骤2</span>
  <span class="flow-arrow">→</span>
  <span>步骤3</span>
  <span class="flow-arrow">→</span>
  <span>步骤4</span>
</div>
```

```css
.system-flow {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px;
  padding: 24px 32px;
  background: var(--cream, #fefcf6);
  border-radius: 14px;
  border: 1px solid rgba(43, 127, 216, 0.1);
}
.system-flow span {
  font-size: 0.9rem;
  padding: 6px 14px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,.04);
}
.flow-arrow {
  color: var(--blue, #F1752D);
  font-size: 1.2rem;
  background: transparent !important;
  box-shadow: none !important;
  padding: 0 !important;
}
```

---

## 12. Do/Don't对比列表（4种变体）

红蓝对比的规范列表。根据页面风格选用不同展现形式。

---

### 12A. 卡片分栏 Card Columns

白色卡片 + 彩色底线，适合正式的规范/准则展示。

```html
<div class="compare-cards">
  <div class="compare-block compare-block--dont">
    <div class="compare-header">
      <span class="compare-icon">🚫</span>
      <span class="compare-label">Don't</span>
    </div>
    <ul>
      <li>不要做的事1</li>
      <li>不要做的事2</li>
    </ul>
  </div>
  <div class="compare-block compare-block--do">
    <div class="compare-header">
      <span class="compare-icon">✅</span>
      <span class="compare-label">Do</span>
    </div>
    <ul>
      <li>应该做的事1</li>
      <li>应该做的事2</li>
    </ul>
  </div>
</div>
```

```css
.compare-cards {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
}
.compare-block {
  background: white;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.04);
}
.compare-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 2px solid;
}
.compare-block--dont .compare-header { border-color: var(--warm-white); }
.compare-block--do .compare-header { border-color: var(--orange); }
.compare-header .compare-icon { font-size: 1.3rem; }
.compare-header .compare-label {
  font-family: 'Fraunces', serif;
  font-size: 1rem;
  font-weight: 700;
}
.compare-block--dont .compare-label { color: var(--warm-white); }
.compare-block--do .compare-label { color: var(--orange); }
.compare-block ul {
  list-style: none;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.compare-block li {
  font-size: 0.88rem;
  color: var(--ink-light);
  padding-left: 20px;
  position: relative;
  line-height: 1.6;
}
.compare-block--dont li::before { content: '×'; position: absolute; left: 0; color: var(--warm-white); font-weight: 700; }
.compare-block--do li::before { content: '✓'; position: absolute; left: 0; color: var(--orange); font-weight: 700; }
```

---

### 12B. 手写笔记 Handwritten Notes

Caveat字体标题 + 虚线边框，适合轻松/教程类内容。

```html
<div class="compare-handwrite">
  <span class="compare-annotation">— 主题标注 ✏️</span>
  <div class="compare-titles">
    <div class="compare-col-title compare-col-title--dont">别这样 ✗</div>
    <div class="compare-col-title compare-col-title--do">要这样 ✓</div>
  </div>
  <div class="compare-items">
    <div class="compare-item compare-item--dont">不要做的事</div>
    <div class="compare-item">应该做的事</div>
    <!-- 更多成对条目 -->
  </div>
</div>
```

```css
.compare-handwrite {
  position: relative;
  background: white;
  border-radius: 16px;
  padding: 32px;
  border: 1.5px dashed rgba(0,0,0,0.12);
}
.compare-handwrite .compare-annotation {
  position: absolute;
  top: -12px;
  right: 24px;
  font-family: 'Caveat', cursive;
  font-size: 0.95rem;
  color: var(--ink-faint);
  background: var(--cream);
  padding: 0 8px;
  transform: rotate(2deg);
}
.compare-handwrite .compare-titles {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  margin-bottom: 24px;
}
.compare-col-title {
  font-family: 'Caveat', cursive;
  font-size: 1.4rem;
  font-weight: 700;
}
.compare-col-title--dont { color: var(--warm-white); }
.compare-col-title--do { color: var(--orange); }
.compare-handwrite .compare-items {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px 24px;
}
.compare-handwrite .compare-item {
  font-size: 0.88rem;
  color: var(--ink-light);
  line-height: 1.6;
  padding: 8px 0;
  border-bottom: 1px solid rgba(0,0,0,0.04);
}
.compare-handwrite .compare-item--dont { text-decoration: line-through; opacity: 0.6; }
```

---

### 12C. 表格对比 Table View

结构化表格风格，适合规格比较、功能矩阵。

```html
<div class="compare-table">
  <div class="compare-table-header">
    <span>实践</span>
    <span>Don't</span>
    <span>Do</span>
  </div>
  <div class="compare-table-row">
    <span class="compare-practice">具体实践描述</span>
    <span class="compare-status">⛔</span>
    <span class="compare-status">✅</span>
  </div>
  <!-- 更多行 -->
</div>
```

```css
.compare-table {
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 16px rgba(0,0,0,0.06);
}
.compare-table-header {
  display: grid;
  grid-template-columns: 1fr 80px 80px;
  background: var(--ink);
  padding: 12px 20px;
}
.compare-table-header span {
  font-family: 'Fira Code', monospace;
  font-size: 0.7rem;
  color: rgba(255,255,255,0.6);
  text-transform: uppercase;
  letter-spacing: 1px;
}
.compare-table-header span:not(:first-child) { text-align: center; }
.compare-table-row {
  display: grid;
  grid-template-columns: 1fr 80px 80px;
  padding: 14px 20px;
  background: white;
  border-bottom: 1px solid rgba(0,0,0,0.04);
  align-items: center;
}
.compare-table-row:last-child { border-bottom: none; }
.compare-table-row .compare-practice {
  font-size: 0.88rem;
  color: var(--ink-light);
}
.compare-table-row .compare-status {
  text-align: center;
  font-size: 1.1rem;
}
```

---

### 12D. 印章边框 Stamped Frame

实线边框 + 居中印章标签，适合正式文档/设计规范。

```html
<div class="compare-stamp">
  <div class="compare-stamp-col compare-stamp-col--dont">
    <span class="compare-stamp-label">AVOID</span>
    <ul>
      <li>不要做的事1</li>
      <li>不要做的事2</li>
    </ul>
  </div>
  <div class="compare-stamp-col compare-stamp-col--do">
    <span class="compare-stamp-label">PREFER</span>
    <ul>
      <li>应该做的事1</li>
      <li>应该做的事2</li>
    </ul>
  </div>
</div>
```

```css
.compare-stamp {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
}
.compare-stamp-col {
  background: white;
  border: 2px solid;
  padding: 28px 24px;
  position: relative;
  border-radius: 4px;
}
.compare-stamp-col--dont { border-color: var(--warm-white); }
.compare-stamp-col--do { border-color: var(--orange); }
.compare-stamp-col .compare-stamp-label {
  position: absolute;
  top: -14px;
  left: 50%;
  transform: translateX(-50%);
  font-family: 'Fraunces', serif;
  font-size: 0.75rem;
  font-weight: 900;
  letter-spacing: 2px;
  text-transform: uppercase;
  padding: 2px 16px;
  background: var(--cream);
}
.compare-stamp-col--dont .compare-stamp-label { color: var(--warm-white); }
.compare-stamp-col--do .compare-stamp-label { color: var(--orange); }
.compare-stamp-col ul {
  list-style: none;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 8px;
}
.compare-stamp-col li {
  font-size: 0.85rem;
  color: var(--ink-light);
  line-height: 1.6;
  padding-left: 24px;
  position: relative;
}
.compare-stamp-col--dont li::before {
  content: '✕';
  position: absolute;
  left: 0;
  font-weight: 700;
  font-size: 0.8rem;
  color: var(--warm-white);
}
.compare-stamp-col--do li::before {
  content: '◆';
  position: absolute;
  left: 0;
  font-size: 0.6rem;
  top: 4px;
  color: var(--orange);
}
```

**使用建议**: 12A适合正式规范/准则，12B适合教程/轻松语境，12C适合多维度对比，12D适合设计文档/正式规范

---

## 13. 技能卡片（顶部渐变条Hover）

Hover时出现品牌渐变顶条。

```html
<div class="skill-card">
  <h3>技能名称</h3>
  <p>技能描述</p>
</div>
```

```css
.skill-card {
  background: #fff;
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 0 4px 20px rgba(0,0,0,.06);
  position: relative;
  overflow: hidden;
  transition: transform 0.3s ease;
}
.skill-card::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--yellow, #1A1A2E), var(--blue, #F1752D));
  opacity: 0;
  transition: opacity .3s;
}
.skill-card:hover {
  transform: translateY(-4px);
}
.skill-card:hover::before {
  opacity: 1;
}
```

---

## 14. 全屏Quote暗色块

沉浸式暗色引用面板。

```html
<section class="quote-section">
  <div class="quote-inner">
    <p class="quote-text">引用的 <em>重点词</em> 内容</p>
    <p class="quote-attr">— 来源</p>
  </div>
</section>
```

```css
.quote-section {
  min-height: 60vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #faf6eb;
  color: var(--ink);
  padding: clamp(60px, 8vh, 120px) 2rem;
}
.quote-inner {
  max-width: 720px;
  text-align: center;
}
.quote-text {
  font-size: clamp(1.3rem, 3vw, 2rem);
  font-family: 'Noto Serif SC', serif;
  font-weight: 700;
  line-height: 1.8;
}
.quote-text em {
  color: var(--yellow, #1A1A2E);
  font-style: normal;
}
.quote-attr {
  margin-top: 1.5rem;
  font-size: 0.85rem;
  opacity: 0.6;
}
```

---

## 15. 头像集群（Avatar Cluster + Orbit标签）

带轨道旋转标签的头像展示。

```html
<div class="hero-cluster">
  <div class="ring"></div>
  <div class="avatar-glow"></div>
  <img class="avatar-img" src="avatar.jpg" alt="">
  <span class="orbit-item" style="top:0;right:10%">标签1</span>
  <span class="orbit-item" style="bottom:10%;left:0">标签2</span>
</div>
```

```css
.hero-cluster {
  position: relative;
  width: clamp(160px, 22vw, 240px);
  height: clamp(160px, 22vw, 240px);
}
.ring {
  position: absolute;
  inset: -12px;
  border: 2px dashed rgba(43,127,216,0.25);
  border-radius: 50%;
  animation: heroSpin 20s linear infinite;
}
.avatar-img {
  width: 100%; height: 100%;
  border-radius: 50%;
  object-fit: cover;
  position: relative;
  z-index: 2;
}
.orbit-item {
  position: absolute;
  background: white;
  border-radius: 20px;
  padding: 4px 12px;
  font-size: 0.7rem;
  box-shadow: 0 2px 12px rgba(0,0,0,.08);
  z-index: 3;
}
@keyframes heroSpin {
  to { transform: rotate(360deg); }
}
```

---

## 16. Filter标签栏

可切换的过滤标签。

```html
<div class="filter-bar">
  <button class="filter-tag active">全部</button>
  <button class="filter-tag">分类1</button>
  <button class="filter-tag">分类2</button>
</div>
```

```css
.filter-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 2rem;
}
.filter-tag {
  padding: 6px 14px;
  border-radius: 20px;
  font-size: 12px;
  background: rgba(0,0,0,.05);
  border: none;
  cursor: pointer;
  transition: all .2s;
}
.filter-tag.active {
  color: #fff;
  background: var(--blue, #F1752D);
}
.filter-tag:hover:not(.active) {
  background: rgba(0,0,0,.1);
}
```

---

## 17. 书卡（Book Card）

带分类标签和简评的卡片。

```html
<div class="book-card">
  <span class="category-badge">分类</span>
  <h3>书名</h3>
  <p class="author">作者名</p>
  <p class="verdict">一句话简评</p>
  <div class="tags">
    <span class="tag">标签1</span>
    <span class="tag">标签2</span>
  </div>
</div>
```

```css
.book-card {
  background: #fff;
  border-radius: 16px;
  padding: 28px 24px 22px;
  box-shadow: 0 8px 40px rgba(0,0,0,.1);
  cursor: pointer;
  transition: transform .2s, box-shadow .2s;
}
.book-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 48px rgba(0,0,0,.14);
}
.category-badge {
  display: inline-block;
  padding: 3px 10px;
  border-radius: 12px;
  font-size: 0.7rem;
  background: rgba(43,127,216,0.1);
  color: var(--blue, #F1752D);
  margin-bottom: 0.75rem;
}
.verdict {
  border-left: 3px solid var(--blue, #F1752D);
  padding-left: 12px;
  font-size: 0.85rem;
  color: var(--ink-light, #4A4A5A);
  margin: 0.75rem 0;
}
.tag {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 8px;
  font-size: 0.7rem;
  background: var(--cream-dark, #faf6eb);
}
```

---

## 18. Modal滚动阅读

固定定位的模态详情面板。

```html
<div class="modal-overlay" id="modal">
  <div class="modal-close" onclick="closeModal()">×</div>
  <div class="book-scroll">
    <div class="book-section">
      <h2>详情标题</h2>
      <p>详情内容</p>
    </div>
  </div>
</div>
```

```css
.modal-overlay {
  position: fixed;
  inset: 0;
  z-index: 1000;
  overflow-y: auto;
  background: rgba(0,0,0,.6);
  backdrop-filter: blur(4px);
  display: none;
  padding: 5vh 0;
}
.modal-overlay.active { display: block; }
.modal-close {
  position: fixed;
  top: 1.5rem; right: 1.5rem;
  width: 40px; height: 40px;
  border-radius: 50%;
  background: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 1.4rem;
  z-index: 1001;
}
.book-scroll {
  max-width: 640px;
  margin: 0 auto;
}
.book-section {
  background: var(--cream, #fefcf6);
  padding: 48px 44px;
  margin-bottom: 2px;
  border-radius: 16px;
}
```

---

## 19. 日历网格（Emoji情绪记录）

7列日历网格，适合追踪型展示。

```html
<div class="cal-grid">
  <div class="cal-cell">
    <span class="day-num">1</span>
    <span class="mood-emoji">😊</span>
  </div>
  <!-- 更多日期 -->
</div>
```

```css
.cal-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 3px;
}
.cal-cell {
  aspect-ratio: 1;
  border-radius: 6px;
  background: #fff;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 4px;
}
.day-num {
  font-size: 0.7rem;
  color: var(--ink-light, #4A4A5A);
}
.mood-emoji {
  font-size: 1.2rem;
}
```

---

## 20. CTA按钮

品牌风格的行动按钮。

```html
<a href="#" class="cta-button">立即行动</a>
```

```css
.cta-button {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 14px 32px;
  background: var(--blue, #F1752D);
  color: #fff;
  border-radius: 12px;
  text-decoration: none;
  font-weight: 600;
  font-size: 0.95rem;
  transition: transform .2s, box-shadow .2s;
}
.cta-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(43,127,216,0.3);
}
```

**变体**: 黄色CTA — `background: var(--dark); color: var(--ink);`

---

## 21. 对比表A：杂志Editorial对比

不对称grid布局（左0.35fr 右1fr），左边放大标题区（sticky），右边每行是Fraunces大号编号+两列对比值。暖色背景，无深色。

适用场景：两个事物的对比分析、before/after、竞品对比、架构拆解类页面

```html
<section class="section-editorial">
  <div class="container">
    <div class="editorial-layout">
      <div class="editorial-side">
        <span class="big-label">VS</span>
        <span class="section-number">04</span>
        <h2 class="section-title">对比标题</h2>
        <p class="editorial-subtitle">补充说明文字</p>
      </div>
      <div class="editorial-rows">
        <div class="editorial-row">
          <div class="editorial-num">01</div>
          <div class="editorial-col">
            <h4>对象A</h4>
            <p>值A</p>
          </div>
          <div class="editorial-col">
            <h4>对象B</h4>
            <p>值B</p>
          </div>
        </div>
        <!-- 更多行... -->
        <div style="margin-top: 8px;">
          <span class="editorial-dim">维度1 → 维度2 → 维度3</span>
        </div>
      </div>
    </div>
  </div>
</section>
```

```css
/* 杂志Editorial对比 */
.section-editorial {
  background: #faf6eb;
  padding: clamp(80px, 12vh, 160px) 0;
}
.section-editorial .section-number {
  font-family: 'Fraunces', serif;
  font-style: italic;
  font-size: clamp(1.4rem, 3vw, 2rem);
  color: var(--blue, #F1752D);
  opacity: 0.3;
  display: block;
  margin-bottom: 0.25rem;
}
.section-editorial .section-title {
  font-family: 'Noto Serif SC', serif;
  font-weight: 900;
  font-size: clamp(1.4rem, 3vw, 2.2rem);
  color: var(--ink, #1A1A2E);
}
.editorial-layout {
  display: grid;
  grid-template-columns: 0.35fr 1fr;
  gap: clamp(40px, 6vw, 100px);
  align-items: start;
}
.editorial-side {
  position: sticky;
  top: 100px;
}
.editorial-side .big-label {
  font-family: 'Fraunces', serif;
  font-size: clamp(3rem, 8vw, 6rem);
  font-weight: 900;
  color: var(--blue, #F1752D);
  opacity: 0.1;
  line-height: 0.85;
  display: block;
}
.editorial-side .editorial-subtitle {
  font-size: 0.9rem;
  color: var(--ink-light, #4A4A5A);
  margin-top: 1rem;
  line-height: 1.7;
}
.editorial-rows {
  display: flex;
  flex-direction: column;
}
.editorial-row {
  display: grid;
  grid-template-columns: 80px 1fr 1fr;
  gap: 16px;
  align-items: start;
  padding: 28px 0;
  border-bottom: 1px solid rgba(0,0,0,0.05);
}
.editorial-row:last-child { border-bottom: none; }
.editorial-num {
  font-family: 'Fraunces', serif;
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--yellow, #1A1A2E);
  line-height: 1;
}
.editorial-col h4 {
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 1.5px;
  color: var(--ink-faint, #8A8A9A);
  margin-bottom: 4px;
}
.editorial-col p {
  font-size: 0.95rem;
  color: var(--ink, #1A1A2E);
}
.editorial-dim {
  font-family: 'Caveat', cursive;
  font-size: 1.1rem;
  color: var(--ink-faint, #8A8A9A);
  margin-top: 8px;
}

@media (max-width: 640px) {
  .editorial-layout {
    grid-template-columns: 1fr;
  }
  .editorial-side {
    position: static;
  }
  .editorial-row {
    grid-template-columns: 50px 1fr;
  }
  .editorial-row .editorial-col:last-child {
    grid-column: 2;
  }
}
```

---

## 22. 对比表B：圆点标识表

极简风格，无边框无线条。每行前面一个品牌色圆点做标识，三列：维度 | 值A | 值B。只靠字体粗细和颜色区分层次。

适用场景：简洁数据对比、功能列表、规格比较、sidebar信息面板

```html
<div class="dot-table">
  <div class="dot-row">
    <div class="dot-dim">维度名</div>
    <div class="dot-val">值A</div>
    <div class="dot-val">值B</div>
  </div>
  <div class="dot-row">
    <div class="dot-dim">维度名</div>
    <div class="dot-val">值A</div>
    <div class="dot-val">值B</div>
  </div>
  <!-- 更多行... -->
</div>
```

```css
/* 圆点标识表 */
.dot-table {
  display: flex;
  flex-direction: column;
}
.dot-row {
  display: grid;
  grid-template-columns: 120px 1fr 1fr;
  gap: 16px;
  padding: 16px 0;
  align-items: baseline;
}
.dot-dim {
  font-size: 0.8rem;
  font-weight: 500;
  color: var(--ink-faint, #8A8A9A);
  position: relative;
  padding-left: 16px;
}
.dot-dim::before {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--yellow, #1A1A2E);
}
.dot-row:nth-child(2n) .dot-dim::before { background: var(--blue, #F1752D); }
.dot-row:nth-child(3n) .dot-dim::before { background: var(--red, #FFF8F0); }
.dot-val {
  font-size: 0.9rem;
  color: var(--ink, #1A1A2E);
}

@media (max-width: 640px) {
  .dot-row {
    grid-template-columns: 1fr;
    gap: 4px;
    padding: 12px 0 12px 16px;
    border-left: 2px solid rgba(0,0,0,0.05);
  }
}
```

---

## 21. 机票/航班卡片（3种变体）

用于展示航班、交通等行程信息。三种风格适配不同场景。

### §21A — 复古登机牌风

模拟真实纸质登机牌，撕裂边缘/穿孔线，monospace字体，vintage质感。适合旅行主题页面。

```html
<div class="ticket-vintage">
  <div class="main-section">
    <div class="airline-row">
      <span class="badge">MH377</span>
      <span>MALAYSIA AIRLINES</span>
    </div>
    <div class="route-row">
      <div>
        <div class="city-code">CAN</div>
        <div class="city-name">白云T2</div>
      </div>
      <div class="route-arrow"><span>4h05m ✈</span></div>
      <div>
        <div class="city-code">KUL</div>
        <div class="city-name">吉隆坡T1</div>
      </div>
    </div>
    <div class="time-row">DEP 14:25 → ARR 18:30</div>
    <div class="details-row">
      <div class="detail-item"><label>Aircraft</label><span>A330-300</span></div>
      <div class="detail-item"><label>Class</label><span>Economy</span></div>
      <div class="detail-item"><label>Meal</label><span>Included</span></div>
    </div>
  </div>
  <div class="stub-section">
    <div class="stub-label">Date</div>
    <div class="stub-date">24 SEP</div>
    <div class="stub-label">Seat</div>
    <div class="stub-seat">32A</div>
    <div class="barcode"><!-- 用JS或手写span生成 --></div>
  </div>
</div>
```

```css
.ticket-vintage {
  background: #faf6eb;
  border: 2px dashed #c4b89a;
  border-radius: 4px;
  padding: 0;
  position: relative;
  overflow: hidden;
  display: flex;
}
.ticket-vintage::before {
  content: '';
  position: absolute;
  top: 0; bottom: 0;
  right: 28%;
  width: 2px;
  background: repeating-linear-gradient(to bottom, transparent 0px, transparent 4px, #c4b89a 4px, #c4b89a 12px);
}
.ticket-vintage .main-section {
  flex: 1;
  padding: clamp(20px, 3vw, 36px);
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.ticket-vintage .stub-section {
  width: 28%;
  padding: clamp(16px, 2vw, 28px);
  background: #f5f0e3;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 8px;
  text-align: center;
}
.ticket-vintage .airline-row {
  display: flex;
  align-items: center;
  gap: 8px;
  font-family: 'Fira Code', monospace;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  color: #4A4A5A;
}
.ticket-vintage .airline-row .badge {
  background: #F1752D;
  color: #fefcf6;
  padding: 2px 8px;
  font-size: 0.65rem;
  font-weight: 600;
}
.ticket-vintage .route-row {
  display: flex;
  align-items: center;
  gap: clamp(12px, 2vw, 24px);
}
.ticket-vintage .city-code {
  font-family: 'Fira Code', monospace;
  font-size: clamp(1.6rem, 4vw, 2.4rem);
  font-weight: 600;
  color: #1A1A2E;
}
.ticket-vintage .city-name {
  font-size: 0.7rem;
  color: #888;
}
.ticket-vintage .route-arrow {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}
.ticket-vintage .route-arrow::before {
  content: '';
  width: 100%;
  height: 1px;
  background: #c4b89a;
  position: absolute;
}
.ticket-vintage .route-arrow span {
  background: #faf6eb;
  padding: 0 8px;
  position: relative;
  font-family: 'Fira Code', monospace;
  font-size: 0.65rem;
  color: #888;
}
.ticket-vintage .time-row {
  font-family: 'Fira Code', monospace;
  font-size: 0.72rem;
  color: #4A4A5A;
}
.ticket-vintage .details-row {
  display: flex;
  gap: clamp(16px, 3vw, 32px);
  flex-wrap: wrap;
}
.ticket-vintage .detail-item label {
  font-family: 'Fira Code', monospace;
  font-size: 0.6rem;
  text-transform: uppercase;
  color: #888;
  letter-spacing: 0.12em;
}
.ticket-vintage .detail-item span {
  font-family: 'Fira Code', monospace;
  font-size: 0.78rem;
  color: #1A1A2E;
}
.ticket-vintage .stub-section .stub-date {
  font-family: 'Fira Code', monospace;
  font-size: 0.85rem;
  font-weight: 600;
}
.ticket-vintage .stub-section .stub-seat {
  font-family: 'Fira Code', monospace;
  font-size: 1.4rem;
  font-weight: 600;
  color: #FFF8F0;
}
```

---

### §21B — 杂志排版风

大字号对比、editorial layout，留白多，时间数字特别大。适合强调时间感的行程展示。

```html
<div class="ticket-editorial">
  <div class="top-line">
    <span class="flight-no">MH377 · MALAYSIA AIRLINES</span>
    <span class="date-display">24 September</span>
  </div>
  <div class="time-hero">
    <span class="time-big">14:25</span>
    <span class="time-divider">→</span>
    <span class="time-big">18:30</span>
  </div>
  <div class="cities-line">
    <span class="city-editorial">广州 <span class="airport">CAN 白云T2</span></span>
    <span class="arrow-editorial">—</span>
    <span class="city-editorial">吉隆坡 <span class="airport">KUL T1</span></span>
  </div>
  <div class="meta-strip">
    <div class="meta-item"><span class="label">Duration</span><span class="value">4h 05m</span></div>
    <div class="meta-item"><span class="label">Aircraft</span><span class="value">A330-300</span></div>
    <div class="meta-item"><span class="label">Class</span><span class="value">Economy</span></div>
    <div class="meta-item"><span class="label">Meal</span><span class="value">Included</span></div>
  </div>
</div>
```

```css
.ticket-editorial {
  background: #fefcf6;
  border-top: 3px solid #1A1A2E;
  border-bottom: 1px solid #e8e4dc;
  padding: clamp(28px, 4vw, 48px) clamp(20px, 3vw, 36px);
}
.ticket-editorial .top-line {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 24px;
}
.ticket-editorial .flight-no {
  font-family: 'Fraunces', serif;
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  color: #4A4A5A;
}
.ticket-editorial .date-display {
  font-family: 'Fraunces', serif;
  font-style: italic;
  font-size: 0.9rem;
  color: #888;
}
.ticket-editorial .time-hero {
  display: flex;
  align-items: baseline;
  gap: clamp(16px, 4vw, 40px);
  margin-bottom: 8px;
}
.ticket-editorial .time-big {
  font-family: 'Fraunces', serif;
  font-size: clamp(3.5rem, 10vw, 6rem);
  font-weight: 900;
  line-height: 0.9;
  color: #1A1A2E;
}
.ticket-editorial .time-divider {
  font-family: 'Fraunces', serif;
  font-size: clamp(2rem, 5vw, 3rem);
  color: #1A1A2E;
  font-weight: 300;
}
.ticket-editorial .cities-line {
  display: flex;
  gap: clamp(16px, 4vw, 40px);
  align-items: baseline;
  margin-bottom: 28px;
}
.ticket-editorial .city-editorial {
  font-family: 'Noto Serif SC', serif;
  font-size: clamp(1.1rem, 2.5vw, 1.5rem);
  font-weight: 700;
  color: #1A1A2E;
}
.ticket-editorial .city-editorial .airport {
  font-family: 'Noto Sans SC', sans-serif;
  font-size: 0.72rem;
  font-weight: 400;
  color: #888;
  margin-left: 6px;
}
.ticket-editorial .arrow-editorial {
  color: #F1752D;
  font-size: 1.2rem;
}
.ticket-editorial .meta-strip {
  display: flex;
  gap: clamp(24px, 4vw, 48px);
  flex-wrap: wrap;
  padding-top: 16px;
  border-top: 1px solid #e8e4dc;
}
.ticket-editorial .meta-item {
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.ticket-editorial .meta-item .label {
  font-size: 0.6rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  color: #888;
}
.ticket-editorial .meta-item .value {
  font-family: 'Fraunces', serif;
  font-size: 0.9rem;
  font-weight: 700;
  color: #1A1A2E;
}
```

---

### §21C — 极简信息卡

黑白为主+红色圆点点缀，信息紧凑。适合密集行程列表。

```html
<div class="ticket-minimal">
  <div class="min-header">
    <span class="min-airline">马来西亚航空 MH377 · 9月24日</span>
    <span class="min-dot"></span>
  </div>
  <div class="min-route">
    <div class="min-point">
      <span class="time">14:25</span>
      <span class="code">CAN 白云T2</span>
    </div>
    <div class="min-connector">
      <div class="line"></div>
      <span class="duration">4h05m</span>
    </div>
    <div class="min-point">
      <span class="time">18:30</span>
      <span class="code">KUL 吉隆坡T1</span>
    </div>
  </div>
  <div class="min-footer">
    <span>空客330-300</span>
    <span>经济舱</span>
    <span>有餐食</span>
  </div>
</div>
```

```css
.ticket-minimal {
  background: #fefcf6;
  border: 1px solid #e8e4dc;
  border-left: 4px solid #1A1A2E;
  padding: clamp(20px, 3vw, 32px);
}
.ticket-minimal .min-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}
.ticket-minimal .min-airline {
  font-size: 0.72rem;
  font-weight: 500;
  color: #4A4A5A;
}
.ticket-minimal .min-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #FFF8F0;
}
.ticket-minimal .min-route {
  display: flex;
  align-items: center;
  gap: clamp(12px, 3vw, 28px);
  margin-bottom: 20px;
}
.ticket-minimal .min-point .time {
  font-size: clamp(1.4rem, 3.5vw, 1.8rem);
  font-weight: 700;
  color: #1A1A2E;
  line-height: 1;
}
.ticket-minimal .min-point .code {
  font-size: 0.72rem;
  color: #888;
}
.ticket-minimal .min-connector {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}
.ticket-minimal .min-connector .line {
  width: 100%;
  height: 1px;
  background: #1A1A2E;
  position: relative;
}
.ticket-minimal .min-connector .line::after {
  content: '';
  position: absolute;
  right: -1px;
  top: -3px;
  width: 0; height: 0;
  border-left: 5px solid #1A1A2E;
  border-top: 3px solid transparent;
  border-bottom: 3px solid transparent;
}
.ticket-minimal .min-connector .duration {
  font-size: 0.65rem;
  color: #888;
}
.ticket-minimal .min-footer {
  display: flex;
  gap: clamp(16px, 3vw, 32px);
  flex-wrap: wrap;
  font-size: 0.72rem;
  color: #4A4A5A;
}
.ticket-minimal .min-footer span::before {
  content: '';
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: #c4b89a;
  display: inline-block;
  margin-right: 4px;
  vertical-align: middle;
}
```

---

## 22. 住宿/酒店卡片（3种变体）

用于展示酒店、民宿等住宿信息。三种风格适配不同场景。

### §22A — 杂志排版风

顶部粗黑线、大衬线酒店名、底部meta细线分隔、大量留白。适合高端酒店展示。

```html
<div class="hotel-editorial">
  <div class="hotel-name-zh">吉隆坡大华酒店</div>
  <div class="hotel-name-en">The Majestic Hotel Kuala Lumpur, Autograph Collection</div>
  <div class="detail-row">
    <div class="detail-item">
      <div class="detail-label">日期</div>
      <div class="detail-value">9/24 — 9/26 · 2晚</div>
    </div>
    <div class="detail-item">
      <div class="detail-label">房型</div>
      <div class="detail-value">豪华双床客房 · 2张双人床 · 40㎡</div>
    </div>
    <div class="detail-item">
      <div class="detail-label">早餐</div>
      <div class="detail-value">无早餐</div>
    </div>
    <div class="detail-item">
      <div class="detail-label">入住</div>
      <div class="detail-value">15:00后</div>
    </div>
  </div>
  <div class="note">⚠ 订单确认后不可取消 · 建议提前3天联系酒店确认</div>
</div>
```

```css
.hotel-editorial {
  border-top: 4px solid var(--ink);
  padding: clamp(24px, 3vw, 40px) 0;
}
.hotel-editorial .hotel-name-zh {
  font-family: 'Noto Serif SC', serif;
  font-weight: 900;
  font-size: clamp(1.8rem, 5vw, 2.8rem);
  line-height: 1.2;
  margin-bottom: 4px;
}
.hotel-editorial .hotel-name-en {
  font-family: 'Fraunces', serif;
  font-style: italic;
  font-size: 0.85rem;
  color: var(--sub);
  margin-bottom: clamp(20px, 3vw, 32px);
}
.hotel-editorial .detail-row {
  display: flex;
  flex-wrap: wrap;
}
.hotel-editorial .detail-item {
  padding: 10px 0;
  border-top: 1px solid #e0ddd4;
  flex: 1 1 auto;
  min-width: 140px;
}
.hotel-editorial .detail-item:not(:last-child) {
  padding-right: 20px;
  margin-right: 20px;
  border-right: 1px solid #e0ddd4;
}
.hotel-editorial .detail-label {
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--muted);
  margin-bottom: 2px;
}
.hotel-editorial .detail-value {
  font-size: 0.9rem;
  font-weight: 500;
}
.hotel-editorial .note {
  margin-top: 16px;
  font-size: 0.78rem;
  color: var(--muted);
  padding-top: 12px;
  border-top: 1px solid #e0ddd4;
}
```

---

### §22B — 明信片/邮票风

邮戳装饰+手写字体+虚线边框。适合旅行日记风格页面。

```html
<div class="hotel-postcard">
  <div class="city-tag">Kuala Lumpur, Malaysia</div>
  <div class="handwritten-title">吉隆坡大华酒店</div>
  <div class="postcard-body">
    9月24号到26号，住两晚～<br>
    豪华双床客房，40㎡，两张大双人床。<br>
    下午三点后入住，没有早餐哦。
  </div>
  <div class="postcard-meta">
    <span>不可取消</span>
    <span>提前3天联系确认</span>
    <span>15:00 check-in</span>
  </div>
</div>
```

```css
.hotel-postcard {
  background: #fffdf7;
  border: 2px solid #d4c9a8;
  border-radius: 4px;
  padding: clamp(24px, 4vw, 40px);
  position: relative;
  overflow: hidden;
  box-shadow: 2px 3px 12px rgba(0,0,0,0.06);
}
.hotel-postcard::before {
  content: '';
  position: absolute;
  top: 12px; right: 12px;
  width: 56px; height: 64px;
  border: 2px dashed #c4b68a;
  border-radius: 2px;
  opacity: 0.5;
}
.hotel-postcard .city-tag {
  display: inline-block;
  font-family: 'Fraunces', serif;
  font-size: 0.7rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--orange);
  border-bottom: 1.5px solid var(--dark);
  padding-bottom: 2px;
  margin-bottom: 16px;
}
.hotel-postcard .handwritten-title {
  font-family: 'Caveat', cursive;
  font-size: clamp(1.6rem, 4vw, 2.2rem);
  font-weight: 700;
  color: var(--ink);
  margin-bottom: 4px;
  transform: rotate(-1deg);
}
.hotel-postcard .postcard-body {
  font-family: 'Caveat', cursive;
  font-size: 1.1rem;
  line-height: 1.8;
  color: var(--sub);
  margin-top: 12px;
}
.hotel-postcard .postcard-meta {
  margin-top: 20px;
  padding-top: 12px;
  border-top: 1px dashed #c4b68a;
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  font-size: 0.8rem;
  color: var(--sub);
}
.hotel-postcard .postcard-meta span::before {
  content: '✦ ';
  color: var(--dark);
}
```

---

### §22C — 杂志格栅

CSS Grid两栏布局、2px粗边框系统、酒店名跨列、日期蓝色大字高亮。适合信息密度高的行程总览。

```html
<div class="hotel-grid">
  <div class="eg-title">
    <h3>吉隆坡大华酒店</h3>
    <div class="eg-en">The Majestic Hotel Kuala Lumpur, Autograph Collection</div>
  </div>
  <div class="eg-col-left">
    <div class="eg-date-highlight">9/24 — 26</div>
    <div class="eg-field">
      <div class="eg-field-label">住宿</div>
      <div class="eg-field-value">2晚</div>
    </div>
    <div class="eg-field">
      <div class="eg-field-label">入住时间</div>
      <div class="eg-field-value">15:00后</div>
    </div>
  </div>
  <div class="eg-col-right">
    <div class="eg-field">
      <div class="eg-field-label">房型</div>
      <div class="eg-field-value">豪华双床客房</div>
    </div>
    <div class="eg-field">
      <div class="eg-field-label">床型 / 面积</div>
      <div class="eg-field-value">2张双人床 · 40㎡</div>
    </div>
    <div class="eg-field">
      <div class="eg-field-label">早餐</div>
      <div class="eg-field-value">无早餐</div>
    </div>
  </div>
  <div class="eg-footer">⚠ 订单确认后不可取消 · 建议提前3天联系酒店确认</div>
</div>
```

```css
.hotel-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0;
  border: 2px solid var(--ink);
}
.hotel-grid .eg-title {
  grid-column: 1 / -1;
  padding: clamp(20px, 3vw, 32px);
  border-bottom: 2px solid var(--ink);
}
.hotel-grid .eg-title h3 {
  font-family: 'Noto Serif SC', serif;
  font-weight: 900;
  font-size: clamp(1.4rem, 3.5vw, 2rem);
  line-height: 1.2;
}
.hotel-grid .eg-title .eg-en {
  font-family: 'Fraunces', serif;
  font-style: italic;
  font-size: 0.75rem;
  color: var(--sub);
  margin-top: 4px;
}
.hotel-grid .eg-col-left {
  padding: clamp(16px, 2.5vw, 28px);
  border-right: 1px solid var(--ink);
}
.hotel-grid .eg-col-right {
  padding: clamp(16px, 2.5vw, 28px);
}
.hotel-grid .eg-field {
  margin-bottom: 12px;
}
.hotel-grid .eg-field-label {
  font-size: 0.65rem;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: var(--muted);
  margin-bottom: 2px;
}
.hotel-grid .eg-field-value {
  font-size: 0.88rem;
  font-weight: 500;
}
.hotel-grid .eg-footer {
  grid-column: 1 / -1;
  padding: 12px clamp(16px, 2.5vw, 28px);
  border-top: 2px solid var(--ink);
  font-size: 0.72rem;
  color: var(--muted);
  background: var(--bg-deep);
}
.hotel-grid .eg-date-highlight {
  font-family: 'Fraunces', serif;
  font-size: 1.8rem;
  font-weight: 900;
  color: var(--orange);
  line-height: 1;
  margin-bottom: 4px;
}
@media (max-width: 600px) {
  .hotel-grid { grid-template-columns: 1fr; }
  .hotel-grid .eg-col-left { border-right: none; border-bottom: 1px solid var(--ink); }
}
```

---

## 23. 极简大字价格对比（卡片用）

适用场景：活动规则卡片中的价格/数值对比、限时优惠展示。大数字冲击 + 底部注释。

```html
<div class="price-minimal">
  <div class="pm-label">01 · 邀请返利</div>
  <div class="pm-big">$2 → <span class="pm-hl">$4</span></div>
  <p class="pm-explain">
    你的邀请码每成功注册一人<br>
    你拿 <strong>$4 credit</strong>，对方拿 $2 credit
  </p>
  <div class="pm-divider"></div>
  <p class="pm-footnote">✓ 返佣比例不变</p>
</div>
```

```css
.price-minimal {
  padding: 100px 90px;
  display: flex; flex-direction: column;
  justify-content: center; align-items: flex-start;
}
.price-minimal .pm-label {
  font-size: 30px; color: var(--orange); font-weight: 700;
  letter-spacing: 3px; margin-bottom: 40px;
}
.price-minimal .pm-big {
  font-family: 'Noto Serif SC', serif; font-weight: 900;
  font-size: 120px; color: var(--ink); line-height: 1.2; margin-bottom: 32px;
}
.price-minimal .pm-big .pm-hl { color: var(--orange); }
.price-minimal .pm-explain {
  font-size: 38px; color: var(--ink-light); line-height: 1.8;
  margin-bottom: 56px; max-width: 800px;
}
.price-minimal .pm-explain strong { color: var(--ink); }
.price-minimal .pm-divider {
  width: 100%; height: 2px; background: var(--orange-light); margin-bottom: 40px;
}
.price-minimal .pm-footnote {
  font-size: 30px; color: var(--ink-faint); line-height: 1.8;
}
```

---

## 24. 编号圆圈竖排列表（卡片用）

适用场景：里程碑/阶梯式奖励展示、有层级的数据点。圆圈节点 + 连接线。

```html
<div class="circle-list">
  <h2>🏆 里程碑奖励</h2>
  <div class="cl-items">
    <div class="cl-item">
      <div class="cl-circle"><span>50</span></div>
      <div class="cl-info">
        <div class="cl-label">达成 50 人</div>
        <div class="cl-value">+$30</div>
      </div>
    </div>
    <div class="cl-connector"></div>
    <div class="cl-item">
      <div class="cl-circle"><span>100</span></div>
      <div class="cl-info">
        <div class="cl-label">达成 100 人</div>
        <div class="cl-value">+$70</div>
      </div>
    </div>
    <div class="cl-connector"></div>
    <div class="cl-item">
      <div class="cl-circle"><span>200</span></div>
      <div class="cl-info">
        <div class="cl-label">达成 200 人</div>
        <div class="cl-value">+$150</div>
      </div>
    </div>
  </div>
  <div class="cl-summary">
    💡 <strong>可叠加！</strong> 拉满 200 人 = <strong>$1,050</strong>
  </div>
</div>
```

```css
.circle-list { padding: 80px 90px; }
.circle-list h2 {
  font-family: 'Noto Serif SC', serif; font-weight: 900;
  font-size: 56px; color: var(--ink); margin-bottom: 56px;
}
.circle-list .cl-items { display: flex; flex-direction: column; gap: 40px; }
.circle-list .cl-item { display: flex; align-items: center; gap: 36px; }
.circle-list .cl-circle {
  width: 120px; height: 120px; border-radius: 50%;
  background: var(--orange-light); display: flex;
  align-items: center; justify-content: center; flex-shrink: 0;
  border: 4px solid var(--orange);
}
.circle-list .cl-circle span {
  font-family: 'Fraunces', serif; font-style: italic;
  font-size: 48px; font-weight: 700; color: var(--orange);
}
.circle-list .cl-info .cl-label { font-size: 36px; font-weight: 700; color: var(--ink); margin-bottom: 8px; }
.circle-list .cl-info .cl-value { font-size: 44px; font-weight: 900; color: var(--orange); }
.circle-list .cl-connector {
  width: 4px; height: 32px; background: var(--orange-light); margin-left: 58px;
}
.circle-list .cl-summary {
  margin-top: 56px; padding: 32px 40px; background: #fff;
  border-radius: 16px; box-shadow: 0 2px 12px rgba(0,0,0,0.04);
  font-size: 30px; color: var(--ink-light); line-height: 1.8;
}
.circle-list .cl-summary strong { color: var(--orange-deep); }
```

---

## 25. 时间线竖排（卡片用）

适用场景：按时间/阶段展示信息流、结算说明、流程步骤。左侧圆点+竖线 + 右侧内容。

```html
<div class="timeline-card">
  <h2>💰 怎么结算？</h2>
  <div class="tc-timeline">
    <div class="tc-item">
      <h3>返利积分 · 即时到账</h3>
      <p>每成功邀请一人注册 → $4 credit 即时发放</p>
      <span class="tc-tag">实时</span>
    </div>
    <div class="tc-item">
      <h3>里程碑奖励 · 活动结束后发放</h3>
      <p>50人/100人/200人 三档额外奖励<br>活动结束后一周内统计发放，可叠加</p>
      <span class="tc-tag">6.22 前</span>
    </div>
    <div class="tc-item">
      <h3>返佣 · 持续收益</h3>
      <p>被邀请人首月付费持续返佣</p>
      <span class="tc-tag">长期</span>
    </div>
  </div>
  <div class="tc-bottom">
    拉满 200 人 = <strong>$1,050</strong>
  </div>
</div>
```

```css
.timeline-card { padding: 80px 90px; }
.timeline-card h2 {
  font-family: 'Noto Serif SC', serif; font-weight: 900;
  font-size: 56px; color: var(--ink); margin-bottom: 56px;
}
.timeline-card .tc-timeline { position: relative; padding-left: 48px; }
.timeline-card .tc-timeline::before {
  content: ''; position: absolute; left: 16px; top: 0; bottom: 0;
  width: 4px; background: var(--orange-light); border-radius: 2px;
}
.timeline-card .tc-item { position: relative; margin-bottom: 56px; }
.timeline-card .tc-item::before {
  content: ''; position: absolute; left: -40px; top: 8px;
  width: 16px; height: 16px; border-radius: 50%;
  background: var(--orange); border: 4px solid var(--cream-dark);
}
.timeline-card .tc-item h3 { font-size: 38px; font-weight: 700; color: var(--ink); margin-bottom: 8px; }
.timeline-card .tc-item p { font-size: 30px; color: var(--ink-light); line-height: 1.7; }
.timeline-card .tc-tag {
  display: inline-block; margin-top: 12px;
  background: var(--orange-light); color: var(--orange-deep);
  font-size: 24px; font-weight: 700; padding: 6px 16px; border-radius: 6px;
}
.timeline-card .tc-bottom {
  margin-top: 24px; padding: 36px 40px;
  background: #fff; border-radius: 16px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.04);
  font-size: 32px; color: var(--ink); line-height: 1.8; text-align: center;
}
.timeline-card .tc-bottom strong { color: var(--orange-deep); font-size: 40px; }
```

---

## 26. 全幅品牌色尾页（卡片用）

适用场景：卡片最后一页、CTA收尾页。全幅橙色底 + 白色文字 + 白色logo。

```html
<div class="brand-end">
  <p class="be-quote">Hey，我想给你介绍<br>我认识的好朋友Cola</p>
  <div class="be-logo-row">
    <img src="avatar-white.png" alt="Cola">
    <span>ColaOS</span>
  </div>
  <p class="be-tagline">首个有灵魂的操作系统</p>
</div>
```

```css
.brand-end {
  background: var(--orange); display: flex; flex-direction: column;
  justify-content: center; align-items: center; text-align: center;
  padding: 100px 90px; height: 100%;
}
.brand-end .be-quote {
  font-family: 'Noto Serif SC', serif; font-weight: 900;
  font-size: 64px; line-height: 1.6; color: #fff; margin-bottom: 56px;
}
.brand-end .be-logo-row {
  display: flex; align-items: center; gap: 16px; margin-bottom: 16px;
}
.brand-end .be-logo-row img { width: 72px; height: 72px; object-fit: contain; }
.brand-end .be-logo-row span { font-size: 36px; font-weight: 700; color: #fff; }
.brand-end .be-tagline { font-size: 28px; color: rgba(255,255,255,0.7); letter-spacing: 2px; }
```

---

## 27. 对话气泡卡片（用户证言/Aha Moment）

适用场景：用户原话展示、Aha Moment、对话截取、用户反馈卡片。模拟Cola与用户对话的气泡形式。

```html
<div class="chat-card">
  <div class="bubble user-bubble">用户说的话放这里</div>
  <div class="bubble cola-bubble">Cola的回复放这里</div>
  <div class="chat-author">— 用户昵称</div>
  <img class="chat-logo" src="Cola_Symbol_Orange.png">
</div>
```

```css
.chat-card {
  background: #faf6eb;
  display: flex; flex-direction: column;
  justify-content: center;
  padding: 80px; gap: 40px;
  height: 100%; position: relative;
}
.chat-card .bubble {
  max-width: 85%; padding: 48px 56px;
  border-radius: 32px;
  font: 400 40px/1.7 'Noto Sans SC', sans-serif;
}
.chat-card .user-bubble {
  background: #fff; color: #1A1A2E;
  align-self: flex-end; border-bottom-right-radius: 8px;
}
.chat-card .cola-bubble {
  background: #F1752D; color: #fff;
  align-self: flex-start; border-bottom-left-radius: 8px;
  font-weight: 700;
}
.chat-card .chat-author {
  font: 700 28px 'Noto Sans SC', sans-serif;
  color: #888; text-align: right; margin-top: 20px;
}
.chat-card .chat-logo {
  position: absolute; bottom: 60px; left: 80px; height: 40px;
}
```

---

## 28. 渐变橙底白字卡片（金句/证言强调）

适用场景：用户金句、核心卖点、高光时刻展示。全屏橙色渐变底+白色大字，视觉冲击力强。

```html
<div class="orange-quote-card">
  <div class="oq-deco">"</div>
  <p class="oq-text">用户原话或金句放这里</p>
  <div class="oq-author">— 用户昵称</div>
  <img class="oq-logo" src="Cola_Symbol_Orange.png">
</div>
```

```css
.orange-quote-card {
  background: linear-gradient(135deg, #F1752D 0%, #D45A1A 100%);
  display: flex; flex-direction: column;
  justify-content: center;
  padding: 100px; height: 100%; position: relative;
}
.orange-quote-card .oq-deco {
  position: absolute; bottom: -40px; right: -40px;
  font: 900 500px 'Fraunces', serif;
  color: rgba(255,255,255,0.06); line-height: 1;
}
.orange-quote-card .oq-text {
  font: 900 56px/1.7 'Noto Serif SC', serif;
  color: #fff; margin-bottom: 60px;
}
.orange-quote-card .oq-author {
  font: 400 32px 'Noto Sans SC', sans-serif;
  color: rgba(255,255,255,0.8);
}
.orange-quote-card .oq-logo {
  position: absolute; top: 80px; left: 100px;
  height: 44px; filter: brightness(10);
}
```

## 29. 竖排大数字+右侧说明（数据展示）

适用场景：展示2-4条数据指标，左侧oversized数字+右侧标题说明，横线分隔

```html
<div class="data-rows">
  <div class="data-row">
    <span class="dr-num">2-3h</span>
    <div class="dr-desc">
      <div class="dr-title">每天与AI在一起的时间</div>
      <div class="dr-sub">主要是研究、阅读和思考</div>
    </div>
  </div>
  <div class="data-row">
    <span class="dr-num">$500+</span>
    <div class="dr-desc">
      <div class="dr-title">个人每月token消耗</div>
      <div class="dr-sub">主要消耗在自己的产品ColaOS里</div>
    </div>
  </div>
</div>
```

```css
.data-rows { display: flex; flex-direction: column; gap: 0; }
.data-row {
  display: flex;
  align-items: center;
  border-bottom: 1px solid rgba(0,0,0,0.06);
  padding: 52px 0;
}
.data-row:first-child { padding-top: 0; }
.data-row:last-child { border-bottom: none; padding-bottom: 0; }
.data-row .dr-num {
  font-family: 'Fraunces', serif;
  font-style: italic;
  font-size: 88px;
  font-weight: 700;
  color: var(--orange);
  width: 300px;
  flex-shrink: 0;
  text-align: left;
}
.data-row .dr-desc { flex: 1; padding-left: 24px; }
.data-row .dr-title { font-size: 38px; font-weight: 700; margin-bottom: 8px; }
.data-row .dr-sub { font-size: 30px; color: var(--ink-light); line-height: 1.5; }
```

## 30. Oversized背景文字金句页

适用场景：单句金句占满全页，背景有大字装饰（英文/数字），居中排版

```html
<div class="quote-oversized">
  <span class="qo-bg">cognition</span>
  <div class="qo-content">
    <p class="qo-sentence">AI改变了很多习惯<br><br>但更底层的是<br>它<span class="hl">改变了我理解世界的方式</span></p>
    <p class="qo-sub">认知方式一变，生活、目标和公司管理都会跟着变</p>
    <div class="qo-divider"></div>
  </div>
</div>
```

```css
.quote-oversized {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 120px 100px;
  height: 100%;
}
.qo-bg {
  font-family: 'Fraunces', serif;
  font-style: italic;
  font-size: 280px;
  color: var(--orange);
  opacity: 0.05;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-weight: 900;
  white-space: nowrap;
}
.qo-content { position: relative; z-index: 1; max-width: 820px; }
.qo-sentence {
  font-family: 'Noto Serif SC', serif;
  font-weight: 900;
  font-size: 68px;
  line-height: 1.55;
  margin-bottom: 56px;
}
.qo-sentence .hl { color: var(--orange); }
.qo-sub { font-size: 34px; color: var(--ink-light); line-height: 1.7; }
.qo-divider { width: 48px; height: 4px; background: var(--orange); border-radius: 2px; margin: 48px auto 0; }
```

## 31. 删除线Before/After对比

适用场景：展示"以前→现在"的对比变化，旧文字用删除线+淡色，新文字加粗+高亮

```html
<div class="ba-list">
  <div class="ba-item">
    <p class="ba-before">手动建双链笔记，维护标签系统</p>
    <p class="ba-after">同步一个月后，<span class="hl">自动关联过去的材料</span>，比双链更自然</p>
  </div>
  <div class="ba-item">
    <p class="ba-before">写完文章自己review，或找朋友看</p>
    <p class="ba-after">Cola说<span class="hl">"这篇有点爹味"</span>——然后给修改思路</p>
  </div>
  <div class="ba-item">
    <p class="ba-before">AI只能跟指令走，跟不上思路</p>
    <p class="ba-after">它会劝你<span class="hl">"这件事你不应该做"</span>——像真正的朋友</p>
  </div>
</div>
```

```css
.ba-list { display: flex; flex-direction: column; gap: 56px; }
.ba-item .ba-before {
  font-size: 36px;
  color: var(--ink-faint);
  text-decoration: line-through;
  text-decoration-color: var(--ink-faint);
  margin-bottom: 16px;
  line-height: 1.5;
}
.ba-item .ba-after {
  font-size: 40px;
  font-weight: 700;
  color: var(--ink);
  line-height: 1.5;
}
.ba-item .ba-after .hl { color: var(--orange); }
```

---

## 32. Emoji居中用户证言卡片（Aha Moment）

适用场景：单条用户原话展示，3:4竖版小红书卡片，配大emoji增加情绪感染力

```html
<div class="aha-emoji-card">
  <div class="emoji">🫶</div>
  <p class="qt">当属<span class="hl">"心迹"</span><br>无论是用来回顾片刻的记忆<br>还是整理一路过来的行程<br>都非常实用和温馨</p>
  <p class="un">— Ryuuu · Cola用户</p>
</div>
```

```css
.aha-emoji-card {
  width: 1080px;
  height: 1440px;
  background: var(--cream); /* #FFF8F0 */
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 100px 90px;
}
.aha-emoji-card .emoji {
  font-size: 120px;
  margin-bottom: 48px;
}
.aha-emoji-card .qt {
  font-size: 48px;
  font-weight: 700;
  line-height: 1.7;
  max-width: 800px;
  margin-bottom: 40px;
  color: var(--ink);
}
.aha-emoji-card .qt .hl { color: var(--orange); }
.aha-emoji-card .un {
  font-size: 28px;
  color: var(--ink-faint);
}
```

使用要点：
- emoji选择要贴合用户原话的情绪（🫶温暖/🪞自省/🌙深夜/🤯震惊/💡顿悟）
- 原话中的关键词/功能名用 `.hl` 高亮
- 用 `<br>` 手动断行，控制阅读节奏，不要挤成一坨
- 用户署名格式：`— 昵称 · Cola用户`
- 导出尺寸：1080×1440（3:4），建议2倍清晰度（2160×2880）

---

## 33. 地球Online · 游戏评论区面板

适用场景：Cola功能介绍转化为"人类观察日记"、产品feature用游戏化语言包装、用户痛点展示

```html
<div class="card earth-review">
  <div class="eo-header">
    <span class="globe">🌍</span>
    <span class="title">地球Online</span>
    <span class="tag">物种观察日志</span>
  </div>
  <div class="eo-rating">
    <span class="label">情绪管理系统评分：</span>
    <span class="stars">⭐☆☆☆☆</span>
  </div>
  <div class="eo-body">
    <div class="obs-header"><span class="emoji">🐱</span><span class="obs-title">物种观察 #001</span></div>
    <span class="debuff">⚠️ DEBUFF: 情绪溢出</span>
    <p class="main-text">人类有时候像猫，<br>经常有情绪，但又说不出来。</p>
    <div class="solution">✅ 已部署解决方案：<strong>心迹系统</strong><br>写下那些他们没开口说的东西。</div>
  </div>
  <div class="eo-footer"><img src="avatar.png" alt="Cola"><span>ColaOS · 首个有灵魂的操作系统</span></div>
</div>
```

```css
.earth-review { background: #f5f3ef; padding: 80px; display: flex; flex-direction: column; }
.eo-header { display: flex; align-items: center; gap: 20px; padding-bottom: 32px; border-bottom: 3px solid #222; }
.eo-header .globe { font-size: 56px; }
.eo-header .title { font-size: 40px; font-weight: 900; color: #222; }
.eo-header .tag { font-family: 'Fira Code', monospace; font-size: 28px; color: #888; margin-left: auto; }
.eo-rating { margin-top: 32px; display: flex; align-items: center; gap: 12px; }
.eo-rating .label { font-size: 32px; font-weight: 700; color: #555; }
.eo-rating .stars { font-size: 40px; letter-spacing: 4px; }
.eo-body { flex: 1; margin-top: 40px; background: white; border: 3px solid #222; border-radius: 16px; padding: 64px; display: flex; flex-direction: column; justify-content: center; }
.eo-body .obs-header { display: flex; align-items: center; gap: 20px; margin-bottom: 40px; }
.eo-body .obs-header .emoji { font-size: 100px; }
.eo-body .obs-header .obs-title { font-size: 36px; font-weight: 900; color: var(--orange); }
.eo-body .debuff { font-family: 'Fira Code', monospace; font-size: 28px; color: #ef4444; background: #fef2f2; padding: 12px 24px; border-radius: 8px; display: inline-block; margin-bottom: 32px; }
.eo-body .main-text { font-size: 48px; font-weight: 700; line-height: 1.7; color: #222; }
.eo-body .solution { margin-top: 48px; background: #f0fdf4; border: 2px solid #4ade80; border-radius: 12px; padding: 32px 40px; font-size: 38px; color: #166534; line-height: 1.6; }
.eo-body .solution strong { color: #15803d; }
.eo-footer { margin-top: 32px; display: flex; align-items: center; gap: 16px; }
.eo-footer img { width: 48px; height: 48px; }
.eo-footer span { font-size: 28px; color: #888; }
```

使用要点：
- 五星评分用来吐槽人类某个"系统"有多拉胯（情绪管理/记忆力/时间管理等）
- debuff标签用红色，solution用绿色，形成"问题→解决"的游戏化叙事
- 观察编号递增（#001/#002/#003），每张卡片一个"物种观察"
- 动物emoji选择要贴合比喻（猫=情绪/鸽子=遗忘/骆驼=负重）
- 整体基调：可爱吐槽，不是真的在骂

---

## 34. 地球Online · 手绘差评卡

适用场景：更活泼更有梗的版本，适合年轻化传播、搞笑向内容

```html
<div class="card earth-review-sketch">
  <div class="eo-header">
    <span class="globe">🌍</span>
    <span class="title">地球Online</span>
    <span class="server">「人类服」</span>
  </div>
  <div class="eo-rating-row">
    <span class="label">用户评价：</span>
    <span class="stars">⭐☆☆☆☆</span>
  </div>
  <div class="eo-main-area">
    <div class="big-emoji">🐱</div>
    <p class="complaint">情绪管理系统<em>差评!!</em><br>经常有情绪但又说不出来<br>这个Bug什么时候修！！</p>
  </div>
  <div class="fix-banner">✅ 已修复 → 部署<strong>「心迹」</strong>系统</div>
</div>
```

```css
.earth-review-sketch { background: #f5f3ef; border: 6px solid #222; padding: 80px; display: flex; flex-direction: column; }
.earth-review-sketch .eo-header { display: flex; align-items: center; gap: 16px; padding-bottom: 28px; border-bottom: 4px solid #222; }
.earth-review-sketch .eo-header .globe { font-size: 48px; }
.earth-review-sketch .eo-header .title { font-family: 'ZCOOL QingKe HuangYou', sans-serif; font-size: 44px; color: #222; }
.earth-review-sketch .eo-header .server { font-size: 32px; color: #888; margin-left: auto; }
.earth-review-sketch .eo-rating-row { margin-top: 28px; display: flex; align-items: center; gap: 16px; }
.earth-review-sketch .eo-rating-row .label { font-size: 32px; font-weight: 700; }
.earth-review-sketch .eo-rating-row .stars { font-size: 44px; }
.earth-review-sketch .eo-main-area { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; }
.earth-review-sketch .eo-main-area .big-emoji { font-size: 240px; margin-bottom: 48px; }
.earth-review-sketch .eo-main-area .complaint { font-family: 'ZCOOL QingKe HuangYou', sans-serif; font-size: 56px; line-height: 1.6; color: #222; }
.earth-review-sketch .eo-main-area .complaint em { font-style: normal; color: #ef4444; }
.earth-review-sketch .fix-banner { background: var(--orange); border-radius: 12px; padding: 36px 48px; text-align: center; font-size: 40px; font-weight: 700; color: white; }
.earth-review-sketch .fix-banner strong { text-decoration: underline; }
```

使用要点：
- 粗黑边框+手写字体=社区手绘梗图感
- 吐槽语气要到位："这个Bug什么时候修！！"、"差评!!"
- 底部fix-banner用橙色底白字做"已修复"的反转
- 「人类服」可替换为其他服务器名（「打工服」「考试服」「恋爱服」）
- 字体用 ZCOOL QingKe HuangYou 增强手绘感

---

## 35. 地球Online · 系统弹窗通知

适用场景：功能发布通知、新feature介绍、用户痛点+解决方案的弹窗叙事

```html
<div class="card earth-popup-wrap">
  <div class="eo-popup">
    <div class="popup-header">
      <span class="globe">🌍</span>
      <span class="title">地球Online · 系统通知</span>
      <span class="close">×</span>
    </div>
    <div class="popup-body">
      <div class="alert-icon">🐱</div>
      <div class="alert-title">检测到人类玩家存在隐藏debuff</div>
      <div class="alert-sub">物种观察 #001 · 猫型情绪障碍</div>
      <div class="detail-box">
        <p class="line"><span class="tag">症状</span>经常有情绪，但又说不出来</p>
        <p class="line"><span class="tag">症状</span>有时候自己都不知道在烦什么</p>
      </div>
      <div class="btn-row">
        <button class="btn primary">部署心迹系统 ✨</button>
        <button class="btn secondary">忽略（不推荐）</button>
      </div>
    </div>
  </div>
</div>
```

```css
.earth-popup-wrap { background: #e8e5df; display: flex; align-items: center; justify-content: center; padding: 60px; }
.eo-popup { width: 100%; max-width: 920px; background: white; border-radius: 20px; box-shadow: 0 24px 80px rgba(0,0,0,0.15); overflow: hidden; }
.eo-popup .popup-header { background: #1A1A2E; padding: 32px 48px; display: flex; align-items: center; gap: 16px; }
.eo-popup .popup-header .globe { font-size: 36px; }
.eo-popup .popup-header .title { color: white; font-size: 30px; font-weight: 700; }
.eo-popup .popup-header .close { margin-left: auto; color: #888; font-size: 36px; }
.eo-popup .popup-body { padding: 64px; }
.eo-popup .popup-body .alert-icon { font-size: 100px; text-align: center; margin-bottom: 40px; }
.eo-popup .popup-body .alert-title { font-size: 44px; font-weight: 900; text-align: center; color: #1A1A2E; margin-bottom: 16px; }
.eo-popup .popup-body .alert-sub { font-size: 30px; color: #888; text-align: center; margin-bottom: 48px; }
.eo-popup .popup-body .detail-box { background: #f9fafb; border-radius: 12px; padding: 40px; margin-bottom: 40px; }
.eo-popup .popup-body .detail-box .line { font-size: 36px; line-height: 2; color: #333; }
.eo-popup .popup-body .detail-box .line .tag { font-family: 'Fira Code', monospace; font-size: 24px; background: #fee2e2; color: #ef4444; padding: 4px 12px; border-radius: 4px; margin-right: 12px; }
.eo-popup .popup-body .btn-row { display: flex; gap: 20px; justify-content: center; }
.eo-popup .popup-body .btn { padding: 24px 48px; border-radius: 12px; font-size: 32px; font-weight: 700; border: none; }
.eo-popup .popup-body .btn.primary { background: #F1752D; color: white; }
.eo-popup .popup-body .btn.secondary { background: #f3f4f6; color: #555; }
```

使用要点：
- 弹窗头部用深色底，模拟macOS窗口
- 按钮必须有一个"忽略（不推荐）"选项增加幽默感
- detail-box里的tag标签用红色底白字（症状/危险/Bug等）
- 适合单feature介绍，一张卡片讲一个功能
- 可以系列化：每张卡一个弹窗，形成"通知连续弹出"的感觉
