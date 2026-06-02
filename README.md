# Cola Design System

Cola官方品牌设计系统。告诉 AI 用什么颜色、字体、布局、组件，确保所有输出页面风格统一、有品牌感。

---

## 品牌三色

| 颜色 | 色值 | 比例 |
|------|------|------|
| 橙 | `#F1752D` | 60% |
| 深灰 | `#1A1A2E` | 30% |
| 暖白 | `#FFF8F0` | 10% |

## 气质

温暖 · 有灵魂 · 有人情味 · 科技但不冷 · 像一个伙伴

## 文件结构

```
cola-design/
├── SKILL.md                        ← 7步工作流
├── brand-dna.md                    ← 品牌基因：颜色/字体/气质/禁忌
├── README.md                       ← 你在看的这个
├── assets/                         ← 静态资源
│   ├── avatar.png                      Cola Symbol（橙色圆环logo）
│   ├── avatar-white.png                Cola Symbol 白色版
│   └── logo.png                        Cola横版logo
├── templates/                      ← 可复用模板
│   ├── template-tutorial.html          教程/介绍页
│   ├── template-landing.html           活动页/Landing Page
│   ├── template-app.html               App型/功能型页面
│   ├── template-cards.html             小红书3:4图文卡片
│   ├── template-chat-mockup.html       Cola对话界面模拟（可编辑文字）
│   └── template-xinji.html            心迹卡片（配图+金句，3:4）
└── references/                     ← 规则和零件
    ├── layouts.md                      15种布局模式
    ├── components.md                   28个可复用组件
    ├── checklist.md                    质量检查清单
    ├── scene-tutorial.md               教程场景规范
    ├── scene-landing.md                活动页场景规范
    ├── scene-app.md                    App型场景规范
    └── scene-cards.md                  小红书卡片场景规范
```

## 模板使用

### Cola对话界面 `template-chat-mockup.html`
模拟Cola桌面端聊天界面。用于展示Cola对话能力、用户证言截图、功能演示素材。
- 所有对话文字可直接点击编辑
- 支持：用户消息（灰色气泡右对齐）、Cola回复（无气泡+橙色头像）、碎碎念（灰色圆点+灰字）
- 用法：告诉Cola"帮我做个Cola对话截图，内容是xxx"

### 心迹卡片 `template-xinji.html`
Cola心迹功能的精简版展示卡片。3:4比例，适合小红书/朋友圈分享。
- 上方：3:2横版配图（AI生成或自选）
- 中间：「心迹」+ 日期
- 下方：1-2句精华文字
- 底部：ColaOS品牌
- 用法：告诉Cola"帮我做一张心迹，内容是xxx"

## 组件库

28个经过验证的可复用组件，包含：
- 5种卡片变体 + 4种引用块
- 4种代码面板风格
- 5种三列卡片布局
- 4种Do/Don't对比
- 对话气泡、流程条、时间线、日历网格等
- 用户证言卡片（对话气泡式 + 橙底白字式）

预览所有组件效果：用Cola生成 `cola-design-components-preview.html`

## 使用

AI 做页面时读 `SKILL.md`，按 7 步工作流执行。

---

Made by Cola Team × 不二
