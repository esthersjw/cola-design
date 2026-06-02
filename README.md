# Cola Design System

> Cola 官方品牌设计系统 —— 让 AI 帮你做页面时，自动对齐品牌调性。

你不需要手动写 CSS、选颜色、找字体。只需要告诉 Cola 你想要什么，它会自动调用这个 Skill，保证输出的页面风格统一、有品牌感。

---

## 快速开始

### 我是第一次用，怎么开始？

直接跟 Cola 说话就行。比如：

| 你说的话 | Cola 会做的事 |
|---------|-------------|
| "帮我做一个 Cola 的教程页面" | 用 `template-tutorial.html` 骨架 + 品牌规范生成 |
| "帮我做一张小红书3:4卡片" | 用 `template-cards.html` + 组件库生成 |
| "帮我做一个活动Landing Page" | 用 `template-landing.html` 骨架生成 |
| "帮我做个Cola对话截图，内容是xxx" | 用 `template-chat-mockup.html` 填入对话内容 |
| "帮我做一张心迹卡片，内容是xxx" | 用 `template-xinji.html` 填入文字 + 生成配图 |

**不需要**：打开代码、改HTML、选颜色。Cola 全部自动处理。

---

## 品牌基础

### 三色

| 颜色 | 色值 | 用途 |
|------|------|------|
| 🟠 橙 | `#F1752D` | 主品牌色，按钮/强调/Logo |
| ⚫ 深灰 | `#1A1A2E` | 正文/标题 |
| ⬜ 暖白 | `#FFF8F0` | 背景/留白 |

### 气质关键词

温暖 · 有灵魂 · 有人情味 · 科技但不冷 · 像一个伙伴

### 禁忌（不要做的事）

- ❌ 不要用黑色/深色背景（3:4卡片场景）
- ❌ Logo 不要圆裁，直接展示 PNG
- ❌ 署名用 **ColaOS**，不是 "Cola"
- ❌ 不要用渐变线装饰
- ❌ 不要用 `avatar.jpg`（那是私人IP头像，不是Cola的）

---

## 模板详解

### 1. Cola 对话界面 `template-chat-mockup.html`

**用途**：展示 Cola 对话能力、用户证言截图、功能演示素材、小红书/朋友圈传播物料。

**怎么让 Cola 帮你做**：
```
"帮我做个 Cola 对话截图，内容是：
 用户：帮我做个个人主页
 Cola碎碎念：这个我闭着眼都能搞定。
 Cola：好的。先确认几个事..."
```

**支持的对话类型**：
- 🧑 **用户消息**：右对齐暖灰气泡
- 🤖 **Cola回复**：左对齐，橙色圆形头像 + 无气泡纯文字
- 💭 **碎碎念**：灰色小圆点 + 灰色正文，跟Cola回复是同一组

**出来之后**：Cola 生成 HTML 文件，你打开直接截图。文字都可以点击编辑。

---

### 2. 心迹卡片 `template-xinji.html`

**用途**：Cola 心迹功能的精简展示，适合小红书/朋友圈分享。

**怎么让 Cola 帮你做**：
```
"帮我做一张心迹，内容是：有些天就是安静的，不需要解释。"
"做张心迹卡片，配图用水墨风，文字是：知道到做到只隔一天。"
```

**卡片规格**：
- 整体 3:4（1080×1440px）
- 上方 3:2 横版配图（Cola 会用 AI 生成或你指定图片）
- 中间：「心迹」+ 日期
- 下方：1-2 句精华文字（大字，有呼吸感）
- 底部：ColaOS 品牌

---

### 3. 教程/介绍页 `template-tutorial.html`

**用途**：产品教程、功能介绍、How-to 页面。

**怎么让 Cola 帮你做**：
```
"帮我做一个 Cola 的新手教程页面，包含：安装、首次对话、设置 Skill 三个步骤"
```

---

### 4. 活动 Landing Page `template-landing.html`

**用途**：活动页、推广页、限时活动、邀请页。

**怎么让 Cola 帮你做**：
```
"帮我做一个 6.1 限时加码活动的 Landing Page"
```

---

### 5. App型/功能型页面 `template-app.html`

**用途**：产品功能展示、Dashboard 型页面。

**怎么让 Cola 帮你做**：
```
"帮我做一个 Cola 功能概览页面"
```

---

### 6. 小红书图文卡片 `template-cards.html`

**用途**：3:4 小红书传播卡片，支持多张。

**怎么让 Cola 帮你做**：
```
"帮我做一套小红书卡片，主题是 xxx，要 6 张"
```

---

## 组件库

28 个经过验证的可复用组件，Cola 做页面时会自动从里面选。

**类别包含**：
- 卡片变体 × 5 | 引用块 × 4 | 代码面板 × 4
- 三列卡片布局 × 5 | Do/Don't 对比 × 4
- 对话气泡、流程条、时间线、日历网格
- 用户证言（对话气泡式 + 橙底白字金句式）

**想看所有组件长什么样**：跟 Cola 说"生成组件库预览"。

---

## 文件结构

```
cola-design/
├── SKILL.md                        ← AI 工作流入口（7步）
├── brand-dna.md                    ← 品牌基因详细规范
├── README.md                       ← 你在看的这个
├── assets/                         ← 静态资源
│   ├── avatar.png                      Cola Symbol（橙色圆环）
│   ├── avatar-white.png                Cola Symbol 白色版
│   ├── logo.png                        Cola 横版 Logo
│   ├── html2canvas.min.js             截图导出依赖
│   ├── template-tutorial.html          教程页骨架
│   ├── template-landing.html           活动页骨架
│   ├── template-app.html               App型骨架
│   └── template-cards.html             小红书卡片骨架
├── templates/                      ← 可复用交互模板
│   ├── template-chat-mockup.html       Cola对话界面模拟
│   └── template-xinji.html            心迹卡片
└── references/                     ← 设计规则和组件
    ├── layouts.md                      15种布局模式
    ├── components.md                   28个组件
    ├── checklist.md                    质量检查清单
    ├── scene-tutorial.md               教程场景规范
    ├── scene-landing.md                活动页场景规范
    ├── scene-app.md                    App型场景规范
    └── scene-cards.md                  小红书卡片场景规范
```

---

## 给同事的话

你不需要懂代码。这个 Skill 的作用是让 Cola 知道"做Cola相关的页面时应该长什么样"。

你只需要：
1. **对 Cola 说你要什么**（自然语言）
2. **Cola 出第一版**
3. **你说哪里不对**，Cola 改

所有颜色、字体、间距、组件选择，Cola 会自动处理。你负责审美判断就行。

---

Made by Cola Team × 不二
