# Scene: 产品通知/更新公告卡片 (3:4)

> 适用于产品更新、版本发布、功能上线等通知类图文卡片。统一排版风格，所有内容页视觉一致，末页大字金句+链接+邀请码。

---

## 触发场景

用户说"做更新公告卡片"、"产品发布图文"、"版本通知卡片"、"changelog 图文"、"功能上线通知"等。

---

## 📐 卡片规格

继承 `scene-cards.md` 的基础规格：
- 尺寸：1080×1440px (3:4)
- 最多18张
- 单个HTML文件，html2canvas + JSZip 导出
- 导出脚本与 `scene-cards.md` 完全一致

---

## 📝 结构模板（三段式）

### 第一页：理念/愿景页

传达这次更新背后的思考，不是功能罗列，而是"为什么"。

**排版规范：**
- 左对齐
- 大引号装饰（Fraunces 200px，opacity 0.12）
- 正文：Noto Serif SC，44px，font-weight 700，line-height 1.9
- 高亮关键词用橙色 `var(--orange)`
- 手动断句：每行控制在合理长度，避免孤字（单个字落到下一行）
- 段落之间用 `<br><br>` 分隔
- 右下角淡色页码装饰（Fraunces italic 100px，opacity 0.1）

**断句原则：**
- 语义完整的短句为一行
- 不要让一个字单独留在下面一行
- 关键概念（如产品定位）可以单独起一行做强调
- 实际宽度约 920px max-width

---

### 中间页（2~N-1）：功能/内容页

**所有中间页使用完全统一的排版风格，不做差异化。**

**排版规范：**
- 顶部：badge 标签（Fira Code 24px，白字，圆角6px，padding 8px 24px）
  - 颜色轮换：`var(--orange)` / `var(--ink)` / `var(--orange-deep)` 交替使用
- 标题：Noto Serif SC 72px，font-weight 900
- 副标题：Noto Sans SC 38px，`var(--ink-light)`，margin-bottom 48px
- 内容区：色块交替行布局
  - 奇数行：`background: rgba(241,117,45,0.04)`，border-radius 12px
  - 偶数行：透明
  - 每行：emoji 图标 40px + 文字 40px，padding 32px 36px
  - 关键词加粗用 `var(--orange-deep)` 颜色
- 右上角淡色页码装饰（Fraunces italic 120px，opacity 0.12）
- 全部左对齐

**内容页之间的区分仅靠：**
1. badge 颜色不同
2. badge 文字不同（FEATURE 01 / FEATURE 02 / IMPORTANT / AND MORE 等）
3. 内容本身

**严格禁止：**
- ❌ 不同内容页用不同的排版布局
- ❌ 卡片式、网格式、双列等其他布局
- ❌ 深色背景
- ❌ 居中对齐

---

### 末页：金句页

大字金句撑满画面 + 底部链接和邀请码。

**排版规范：**
- 金句分2~3行，每行一句
  - 主句：Noto Serif SC 120px，font-weight 900，`var(--ink)`
  - 高亮句：Noto Serif SC 108px，font-weight 900，`var(--orange)`（包括标点也是橙色）
  - 行间距 margin-bottom 24px
- 金句区域 flex:1 + justify-content: center 垂直居中
- 底部信息（margin-top: auto 贴底）：
  - Try：**cola.app**（Fira Code 42px，橙色，letter-spacing 3px）
  - Code：**邀请码**（Fira Code 42px，橙色，letter-spacing 3px）
  - 标签文字 36px，`var(--ink-light)`
- 全部左对齐

**金句写作原则：**
- 从正文中提炼最核心的一句话
- 拆成2~3个短句，有节奏感
- 至少一行用橙色做视觉高亮
- 标点符号跟随所在行的颜色（橙色行的逗号也是橙色）

---

## 🎨 全局统一规范

### 背景色
**所有页面统一使用 `#FFF8F0`（var(--cream)），无例外。**

### 对齐
**所有页面全部左对齐，无例外。**

### 字体
- 标题/金句：Noto Serif SC (900)
- 正文/副标题：Noto Sans SC (400/500/700)
- badge/代码/链接：Fira Code (500/600/700)
- 装饰性引号/数字：Fraunces (italic)

### 颜色使用
- 主背景：`#FFF8F0`
- 正文：`var(--ink)` = `#1A1A2E`
- 副文字：`var(--ink-light)` = `#4A4A5A`
- 强调/高亮：`var(--orange)` = `#F1752D`
- 加粗关键词：`var(--orange-deep)` = `#D45A1A`
- 交替行底色：`rgba(241,117,45,0.04)`
- 装饰元素：orange + opacity 0.1~0.15

---

## ✅ Checklist（做完自查）

- [ ] 所有页面背景是否统一为 `#FFF8F0`
- [ ] 所有页面是否左对齐
- [ ] 中间页排版是否完全统一（色块交替行）
- [ ] 是否有孤字（单字落在行尾）
- [ ] 末页金句是否撑满画面（字足够大）
- [ ] 末页是否有 Try + Code 信息
- [ ] 金句中橙色行的标点是否也是橙色
- [ ] badge 颜色是否有轮换变化
- [ ] 导出功能是否正常（html2canvas + JSZip）
- [ ] 总张数 ≤ 18
