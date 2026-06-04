# Scene: 小红书图文卡片(3:4)

> 适用于将文章、教程、观点拆解为小红书图文卡片。单个HTML文件包含所有卡片,支持一键导出PNG。

---

## 触发场景

用户说“做图文卡片”、“小红书图文”、“文章转卡片”、“帮我转成图文”、“做卡片”、“转成图文”等。

---

## 📝 基于原文素材的图文制作流程（强制）

当图文内容来源于已有素材（访谈、文章、播客、演讲等）时，必须按以下流程执行，不允许跳过步骤直接出图：

### Step 0：素材提取
读完原文后，抽取适合做图文的具体段落/金句，列给用户确认。

### Step 1：拆页文案对齐
告诉用户每一页的内容规划：
- 这一页用了哪段原文（复制原文出来）
- 卡片上最终显示的文字是什么（精简/改写后的版本）
- 哪些是原话直接引用，哪些是改写概括

### Step 2：用户确认
用户说OK或调整措辞后，才进入设计环节。

### Step 3：做设计
确认后再动手做HTML。

**这个流程适用于所有基于原文素材的二创图文，包括但不限于：**
- 「创始人说」系列
- 访谈/播客拆解
- 文章转图文
- 用户反馈/UGC展示
- 行业报告拆解

---

## 📐 卡片规格

| 属性 | 值 |
|------|-----|
| 尺寸 | 1080×1440px(3:4) |
| 最多张数 | 18张(小红书上限) |
| 文件形式 | 所有卡片放一个HTML文件,每张一个 `div.card` |
| 导出方式 | 顶部固定"一键导出PNG"按钮(html2canvas CDN + JSZip CDN打包为zip一次性下载) |
| 浏览器预览 | `transform: scale(0.45); transform-origin: top center; margin-bottom: -792px` |
| 本地服务器 | 用 `python3 -m http.server 8765` 打开,确保html2canvas加载正常 |

### 导出脚本标准写法（必须使用）

```html
<script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/jszip@3.10.1/dist/jszip.min.js"></script>
<script>
async function exportAll() {
  const btn = document.querySelector('.export-bar button');
  btn.textContent = '导出中...';
  btn.disabled = true;
  await document.fonts.ready;
  const cards = document.querySelectorAll('.card');
  const zip = new JSZip();
  for (let i = 0; i < cards.length; i++) {
    const card = cards[i];
    const origTransform = card.style.transform;
    const origMargin = card.style.marginBottom;
    card.style.transform = 'none';
    card.style.marginBottom = '0';
    await new Promise(r => setTimeout(r, 100));
    const canvas = await html2canvas(card, {
      width: 1080,
      height: 1440,
      scale: 2,
      useCORS: true,
      allowTaint: true,
      backgroundColor: '#FFF8F0',
      logging: false
    });
    card.style.transform = origTransform || 'scale(0.45)';
    card.style.transformOrigin = 'top center';
    card.style.marginBottom = origMargin || '-792px';
    const blob = await new Promise(r => canvas.toBlob(r, 'image/png'));
    zip.file(`card-${String(i+1).padStart(2,'0')}.png`, blob);
  }
  const content = await zip.generateAsync({ type: 'blob' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(content);
  a.download = 'export.zip';
  a.click();
  btn.textContent = '📥 一键导出全部PNG';
  btn.disabled = false;
}
</script>
```

**关键点：**
- `document.fonts.ready`：等字体加载完再截图
- 每张截图前 `setTimeout(r, 100)`：让浏览器重绘完成
- `allowTaint: true`：允许跨域图片
- `backgroundColor: '#FFF8F0'`：显式指定背景色，防止透明底
- 保存并恢复原始transform/margin，不硬编码数值
- 按钮显示

---

## 🔤 字号规范(1080×1440画面)

| 用途 | 字号 | 说明 |
|------|------|------|
| 封面/金句大标题 | 72-96px | Noto Serif SC,冲击力 |
| 页面标题 | 48-60px | Noto Serif SC |
| 正文/列表项 | 36-42px | Noto Sans SC |
| 辅助说明 | 28-32px | 浅色、次要信息 |
| 小标签/badge | 24-28px | 大写字间距标签或小pill |
| 代码块内文字 | 28-32px | Fira Code |

---

## 📝 排版原则

### 密度控制
- **内容少的页**(封面、金句、小结)→ 字巨大、大量留白、视觉冲击
- **内容多的页**(对比、列表、代码结构)→ 杂志排版,信息密度合理但不拥挤
- 每页都要适配画面,内容撑满但有呼吸感

### 变化感
- 每页排版要有变化--不能所有页都一样的layout
- 深色面板页 / 浅色页 / 强调色面板穿插使用
- 大留白页和信息密度页交替

### 绝对禁忌
- ❌ 不要用左侧彩色竖线的卡片
- ❌ 不要用红色圆点前缀
- ❌ 不要千篇一律列表(每项前面一个圆点/数字的平铺排列)
- ❌ 不要HTML默认blockquote样式
- ❌ 不要所有页都用同一种layout
- ❌ **不要用黑色/深色底色的页面** - 3:4图文卡片不允许使用深色底色(#1A1A2E、#151821等)。包括之前的"深色面板页"概念,全部禁止。只用暖白/奶白/浅橙底色。
- ❌ **Logo不加圆框border** - avatar.png直接展示,不要给它加border、圆形边框、投影
- ❌ **不要用品牌三色渐变条** - 顶部/底部的"橙→深灰→暖白"渐变线条装饰,禁止使用。包括 `linear-gradient(90deg, var(--orange) 60%, var(--dark) 80%, var(--warm-white) 100%)` 这种写法,不允许出现在卡片上。
- ❌ **不要用左右双列并排卡片对比** - 两列卡片左右摆中间放vs的布局,太模板化,禁止。
- ❌ **不要用2×2四宫格居中布局** - 四个icon居中的grid布局,太丑太普通,禁止。

---

## 🧩 卡片结构模板

### P1 封面
- 大标题(84px)用汇文明朝体(Huiwen Mincho),关键词用深橙高亮块(`background: #D45A1A; color: #fff; padding: 4px 16px; border-radius: 6px`)
- 副标题(44px)一行显示,紧跟标题下方,`white-space: nowrap`
- 圆形头像(`avatar.png`,120px,**不加border**,直接展示png)
- 署名「Cola」44px + 介绍34px
- 整体边框:`border: 28px solid #F1752D`
- 背景加浅色网格质感(`background-image: linear-gradient(rgba(0,0,0,0.03) 1px, transparent 1px), linear-gradient(90deg, rgba(0,0,0,0.03) 1px, transparent 1px); background-size: 40px 40px`)
- 中间留白区域给用户放效果图/截图
- ❗ 不要加顶部或底部渐变色条

### P2-Pn 内容页
- 根据内容量决定排版密度
- 每页选择不同的排版手法(见下方推荐列表)
- 页码编号用 oversized 淡色装饰数字

### 最后一页 尾页
- 金句(oversized引号装饰 `"` ,Fraunces 200px,opacity 0.15)
- 圆形头像 + 署名「Cola」
- CTA:「关注 Cola」
- 一行小字:`你的AI伙伴 | 温暖有灵魂的科技`
- ❗ 不要加底部渐变色条(已禁止)

---

## 🎨 推荐排版手法

从V3验证通过的案例总结,按需组合:

| 手法 | 适用场景 | 要点 |
|------|----------|------|
| ~~深色面板~~ | ~~已禁止~~ | ~~3:4卡片不允许深色底,改用浅橙底+深色文字替代~~ |
| oversized编号 | 步骤/流程展示 | 极大(64-120px)极淡色(opacity 0.12)做背景装饰 |
| 色块交替行 | 对比/表格 | 暖底行(#faf6eb) vs 白底行(#fff) 交替 |
| 大箭头流程 | 步骤连接 | 蓝色箭头(48px)连接流程块 |
| 代码面板 | 代码/文件树/命令 | 深色底+Fira Code+三色圆点title bar |
| 金句装饰 | 核心观点/结尾 | oversized引号+白底圆角卡片 |
| 问题→解法对比行 | before/after | 左红底右蓝底,✗ vs ✓ 前缀 |
| 图标+文字横排 | 要点/优势列表 | emoji/icon左对齐+文字说明 |

---

## 🏷️ 品牌规范引用

- 所有颜色、字体、禁忌遵守 `brand-dna.md`
- 头像文件:`assets/avatar.png`
- 署名固定为:「Cola」
- 品牌三色比例:橙6 : 深灰3 : 暖白1
- 背景主色:暖白 `#FFF8F0` / 深奶 `#faf6eb`,深色面板用 `#1A1A2E`

---

## ✅ Checklist(做完自查)

- [ ] 每页字号是否适配手机阅读(标题≥48px,正文≥36px)
- [ ] 是否有丑的默认组件(竖线列表、红圆点、默认blockquote)
- [ ] 每页是否撑满画面(内容占满1080×1440,有呼吸感但不留大片空白)
- [ ] 页面之间排版是否有变化(不能连续3页同一layout)
- [ ] 品牌三色比例 6:3:1
- [ ] 头像和署名是否正确(圆形头像+「Cola」)
- [ ] 导出按钮是否工作(html2canvas本地文件 + JSZip CDN、exportAll打包zip一次性下载)
- [ ] 卡片是否居中显示(transform-origin: top center)
- [ ] 用localhost打开测试导出(file://协议下js加载受限)
- [ ] 总张数≤18
