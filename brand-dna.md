# Brand DNA — Cola的品牌基因

> 所有场景、所有页面共享的底层规范。无论哪种设计风格，都不能违背此文件的核心约束。

---

## 🎨 品牌三色

| 色名 | 色值 | 用途 |
|------|------|------|
| 橙 | `#F1752D` | 主色调、标题、超链接、重点标记、CTA |
| 深灰 | `#1A1A2E` | 辅色、正文、深色面板、沉稳对比 |
| 暖白 | `#FFF8F0` | 背景底色、留白区域、温暖底色 |

三色比例原则：橙60% · 深灰30% · 暖白10%

### 扩展色

| 色名 | 色值 | 用途 |
|------|------|------|
| 浅橙 | `#FFE0CC` | 浅色背景、hover状态、soft高亮 |
| 深橙 | `#D45A1A` | 深色强调、高亮块、badges |
| 棕 | `#8B4513` | 辅助装饰、次要标签 |

---

## 🟠 Logo & 头像规范

Cola的视觉识别：

- **圆形Logo/头像** — `assets/avatar.png`（Cola Symbol，圆形，适用于个人介绍区、头像集群、署名等）
- **横版Logo** — `assets/logo.png`（Cola横版logo，适用于页面底部、导航栏、页脚等）

### 使用规则
- 需要头像/圆形标识时用 `assets/avatar.png`
- 需要横版品牌标识时用 `assets/logo.png`
- 不允许修改Logo颜色或比例
- **❗ Logo不加圆框/border** — 直接展示avatar.png，不要给它加任何border、圆形边框、投影。PNG本身已经是圆形的，直接放就行。

---

## 🔤 字体基因

### 核心原则
- **标题用衬线，正文用无衬线** — 混搭产生节奏
- **中英文搭配** — 英文做装饰/标签，中文承载内容
- **字号对比极端** — 大的要很大，小的要真的小

### 推荐字体池

| 场景 | 推荐 | 备注 |
|------|------|------|
| 英文装饰/标题 | `Fraunces` (italic) | 有品质的衬线体 |
| 英文手写/轻松 | `Caveat` | 手绘感、标注、注释 |
| 英文等宽/终端 | `Fira Code` | 技术/终端场景专用 |
| 中文标题首选 | `Huiwen Mincho`（汇文明朝体） | 品牌真正使用的标题字体，需本地ttf文件 |
| 中文标题备选 | `Noto Serif SC` (900) | 无本地字体时的衬线体fallback |
| 中文正文 | `Noto Sans SC` + 系统栈 | 跨平台无衬线 |
| 中文正文系统栈 | `-apple-system, 'PingFang SC', 'Helvetica Neue', sans-serif` | 本地渲染最快 |

### 字号系统（fluid sizing）
- Hero大标题: `clamp(2.8rem, 7vw, 5.5rem)`
- Section标题: `clamp(1.6rem, 4vw, 2.6rem)`
- 卡片标题: `1.15rem ~ 1.4rem`
- 正文: `16px`
- 辅助文字: `0.78rem ~ 0.85rem`
- 大装饰数字: `clamp(3rem, 8vw, 7rem)` + `opacity: 0.12~0.2`

---

## ✨ 气质关键词

设计出来的东西应该让人觉得：

- **温暖** — 有人情味，不是冰冷的工具感
- **有灵魂** — 背后有思考、有态度，不是流水线产出
- **有人情味** — 像一个朋友在跟你说话
- **科技但不冷** — 技术产品也能有温度
- **像一个伙伴** — 不是服务商，是并肩的人

---

## 🎨 配色扩展原则

当三色不够用时：

- 背景永远偏暖：`#FFF8F0`（主背景）、`#faf6eb`（深奶）
- 文字永远非纯黑：用 `#1A1A2E`（墨色）或 `#1a1a1a`
- 次要文字：`#4A4A5A`、`#555`、`#888`
- 绝不用纯黑 `#000` 或纯白 `#fff`
- 暗色场景底色：`#1A1A2E`、`#151821`（暖调暗底）
- 径向渐变制造层次，不用纯平色

---

## 🚫 通用禁忌清单

| 类型 | 禁止 |
|------|------|
| 配色 | 不要用蓝色作为主色（那是不二的）、cyan、neon、纯黑白、AI常用的冷灰蓝调、**黑色/深色底色的卡片页面（3:4图文场景禁止使用深色底色）** |
| 字体 | Inter/Roboto/Arial等overused字体（除非明确是终端风格辅助字体）、monospace充当"技术感" |
| 布局 | 所有section居中、千篇一律卡片网格、cards嵌套cards |
| 动效 | bounce/elastic、animate width/height、无限循环动画 |
| 装饰 | glassmorphism、圆角矩形+阴影千篇一律、渐变文字、AI光效、**品牌三色渐变条（橙→深灰→暖白的水平渐变线）** |
| 整体 | 看起来像AI生成的通用模板、generic Landing Page模板感 |
| 图片 | AI生成的stock photo风、过度滤镜、无意义装饰图 |
| 默认样式 | HTML默认blockquote、默认border-left引用块、无样式ul/ol列表、默认table——所有组件必须从components.md选用，绝不允许浏览器默认渲染 |

### 自检问题
做完设计后问自己：
1. 这个页面截图发到Twitter上，会不会被人评论"又是AI做的"？
2. 能不能一眼认出这是"Cola的"？
3. 有没有哪个部分让你觉得"见过很多次了"？

---

## 📐 通用间距原则

- Section之间: `clamp(80px, 12vh, 160px)`
- 内容块之间: `clamp(40px, 6vw, 100px)`
- 卡片内padding: `clamp(28px, 3vw, 44px)`
- 元素间gap: `clamp(24px, 3vw, 48px)`
- 全部用 `clamp()` 做fluid sizing
- `max-width: 1300px` + `margin: 0 auto` 约束内容宽度

---

## 📱 响应式通用规则

- 断点: 900px（两栏→单栏）、600px（字号微缩）
- 移动端是"重新排列"不是"缩小"
- 尊重 `prefers-reduced-motion`
- 移动端不隐藏内容——adapt不amputate

---

## 🔍 细节规范

- **选中文本高亮**: `::selection { background: #FFE0CC; color: #1a1a1a; }`
- **对话气泡配色**（如有对话场景）：Cola=橙底白字 `#F1752D`，用户=暖白底深色字 `#FFF8F0`
- **链接悬停**: 用浅橙底色块或下划线，不用变色

---

*This is the foundation. Every scene file builds on top of this.*
