---
name: yuelu-wexin
description: 月鹿公众号排版 skill —— Markdown 转微信 inline-style HTML，复制粘贴到公众号编辑器即用。亮米白视觉体系，含品牌栏、章节大数字标题、金句卡、信息清单、独占配图，已处理暗黑模式适配。当用户说「排版」「公众号排版」「排成公众号」「yuelu-wexin」时触发。
---

# yuelu-wexin — 月鹿公众号排版

**基本规则**：Claude 直接手写 inline-style HTML，禁止 formatter 脚本；结构抄模板文件 `yuelu-layout-v2-wechat.html`（本目录下，已通过浏览器验证，可直接抄结构）。

## 写法规范

- 单层 `<section>` 包装，不做整页边框——顶部品牌栏承担品牌识别
- ⚠️ **最外层 `<section>` 不要写死 `background:#FBF8F2`**：微信暗黑模式不会把这个亮米白底反色，会显示成脏灰补丁。最外层留空背景、跟随微信底色（亮模式白 / 暗模式黑都能正常反色）。亮米白氛围靠**局部色块**（金句卡、清单卡、标签）承载，不靠整页底色。
- 每个标签自带 `style="..."`，不用 class
- 不写 `<html>/<head>/<body>/<style>`，不用 `@media`
- 禁用：`position:absolute/fixed`、JS、外链字体、伪元素（`::before/::after` 一律改真实元素）、grid/flex
- 禁用 `rgba()` 半透明背景色（微信暗黑模式不反色透明色），一律用混色后的实色 hex
- ⚠️ **HTML 实体当心**：`&ldquo;`/`&rdquo;`/`&hellip;` 等实体在微信编辑器里可能不解析、原样显示成字符串。引号直接用真字符 `“ ” ‘ ’`，省略号用 `…`，不要用 HTML 实体。
- ⚠️ **暗黑模式会糊的浅色文字**：章节大数字别用太浅的衬底色（如 `#F5E3D7`），暗黑反色后会和标题糊在一起；用稍实一档的 `#E8C9A6`（亮模式仍是衬底感、暗模式不糊）。

## 设计 Token（所有颜色以此为准，不得新增）

| 名称 | 色值 | 用途 |
|---|---|---|
| 底色 | `#FBF8F2` | 页面背景（亮米白） |
| 墨色 | `#3B362E` | 正文 |
| 次要 | `#857E70` | 注释、图注 |
| 莫兰迪绿 | `#90A08C` | 细线、小元素（只做细节，禁止大面积/整页边框） |
| 浅绿 | `#E7ECE4` | 分隔线底 |
| 火橘 | `#D2693C` | 强调主色 |
| 深橘 | `#B4502A` | 行内强调文字 |
| 暖奶杏 | `#F7EDDE` | 清单卡底 |
| 暖黑 | `#33291F` | 金句卡（全文唯一深色块） |
| 淡橘衬底 | `#E8C9A6` | 章节大数字（不要换成更浅的色，避免暗黑模式糊） |
| 标签底 | `#FBE9DC` | 行内 tag 底色 |

正文：`font-size:16px; line-height:1.9; letter-spacing:0.02em; color:#3B362E`，段间距 `margin:0 0 24px 0`（章节末段 `36px`）。
字体栈：`-apple-system,'PingFang SC','Hiragino Sans GB','Microsoft YaHei',sans-serif`。

## 组件规格（结构抄模板，这里记关键决策）

1. **顶部品牌栏**：内联 SVG logo（22px，直接抄模板品牌栏里的内联 SVG 代码；`yuelu-mark.svg` 是源文件，包里没有它也不影响）+「月鹿造物 · AI时代独立创作者笔记」13px `#857E70` 字距 .18em，下接 1px `#E7ECE4` 细线。橘点用真字符 `·`（中点），`color:#D2693C`，不要用 `inline-block` 的小 span（微信编辑器会过滤掉不显示）。
   ⚠️ 微信支持内联 SVG（结尾动画已验证），**不需要转 PNG 上传素材库**。品牌栏 logo 和文字请换成你自己的：改模板里的内联 SVG，或直接写自己的品牌名文字即可。
2. **章节标题**：淡橘斜体大数字 + 负 margin 紧凑两行替代 absolute——
   ```html
   <section style="margin:38px 0 22px 0;">
     <section style="font-family:Georgia,'Times New Roman',serif;font-style:italic;font-weight:800;font-size:64px;line-height:1;color:#E8C9A6;margin:0 0 -34px 0;">1</section>
     <h2 style="font-size:21px;font-weight:700;color:#3B362E;letter-spacing:0.04em;margin:0;padding-left:30px;line-height:1.5;">标题</h2>
   </section>
   ```
   Georgia 微信端可能回退系统衬线斜体，可接受；负 margin 若被过滤，退化为两行也成立。
3. **信息清单**：暖奶杏 `#F7EDDE` 圆角 12px 卡。每条目一个 `<section>`，**悬挂缩进 `padding-left:32px + text-indent:-32px`**，序号是真实 span（Georgia 斜体 18px 火橘，`width:32px;text-indent:0`），条目间 `border-bottom:1px dashed #E5D5BE`，末条无线。
4. **金句卡**：暖黑 `#33291F` 底、圆角 14px。左上大引号是真实元素（真字符 `“`，Georgia 44px 火橘，`line-height:1;height:32px` 的 section——不要写 `&ldquo;` 实体，微信可能原样显示成字符串）。高亮文字 `#F0A06B`。**全文只允许出现一次。**
5. **正文配图（主力方案）**：图独占段落、`width:100%;border-radius:10px;display:block`。**默认不加图注**——配图若自带手写标注，再加图注重复啰嗦，图之间靠留白分隔即可。竖版图两张并排：父容器 `font-size:0;text-align:center`，两图 `display:inline-block;width:48.5%`，间距 10px。仅当用户明确要求图注、或图本身无任何文字需说明时，才加居中图注（13.5px `#857E70`，前置橘色小短杠 18×2.5px 圆角 span）。
6. **分隔符**：居中内联 SVG logo（30px），两侧 72px 渐变细线 span（渐变端点用 `#FBF8F2`，不用 transparent），上下 26px。
7. **行内强调**：重点句 `color:#B4502A;font-weight:600`；工具名/专名 tag：`display:inline-block;background:#FBE9DC;color:#B4502A;border-radius:5px;padding:0 7px;font-size:15px`。
8. **底部签名**：1px `#E7ECE4` 细线 +「月鹿造物 · 不会代码也能造物」（换成你自己的签名）。**logo 与顶部品牌栏保持一致**——直接内联 22px SVG（`vertical-align:-6px`），**不要套灰圆圈徽章**（浅灰圆圈在暗黑模式下突兀，且和顶部不统一）。

## 行内高亮使用指导

排版时必须主动寻找并标记重点句子，不能全篇平铺直叙。高亮频率要求：
- **每 2-3 个章节至少出现 1 处行内高亮**，全文不少于 3-4 处
- 适合高亮的内容：核心结论、反常识观点、一句话总结、读者最该记住的那句话
- 不适合高亮的：普通描述、过渡句、操作步骤
- 四级标记体系：tag 标签、粗体强调、金句卡（全文一次）、金句内高亮
- 段落开头的粗体强调也要积极使用，每章至少考虑是否需要一处

## 设计纪律（硬规则）

- 禁止"彩色左竖线 + 圆形角标 + 浅色块"三件套同时出现（AI 模板感重灾区）
- 莫兰迪绿只做细节，火橘负责视觉重音，暖黑全文唯一（金句卡）
- 如果配 IP 角色插图，建议保持角色母设一致（同一形象、同一配色贯穿全文），避免每张图角色都变样

## 图片处理

- Markdown 的 `![alt](path)` 转为图独占段落结构（默认无图注）
- 不在一段里连放两张横图——读者要喘气；竖图允许两张并排
- 配图由用户自备（真实截图、AI 生成图、自己的插画都可以），本 skill 只负责把图排进版式
- 真实文章中图片需先上传公众号素材库再替换 src；**禁止 base64 大图**（编辑器会卡）

## 文章末尾结构（可选）

如果你有自己的结尾引导图（品牌形象 + 点赞/关注/评论图标，扁横幅构图约 21:9），在正文末尾、底部签名之前插入：

```html
<section style="margin:36px 0 10px 0;">
  <img src="你的结尾引导图.png" style="display:block;width:100%;border-radius:14px;" alt="">
</section>
```

- **不要在引导图下面再加文案**：不写「你的每一次互动，都是我继续写下去的动力」这类催互动+煽情的模板句。署名只在最底部页脚出现一次，别和引导图区重复品牌名。

> 备选：SVG SMIL 动画结尾（`ending-guide-animation.html`）——微信支持 SMIL 动画（不支持 CSS keyframes），想要「会动的结尾」时可以抄它的结构。

## 发布前检查清单

转换完成后用真机预览检查（**亮模式 + 暗模式都要看**）：
1. 清单悬挂缩进是否保持（换行后文字不顶到序号下方）
2. 虚线分隔是否显示
3. 金句卡圆角 + 大引号位置（引号是真字符 `“` 不是 `&ldquo;`）
4. 章节大数字与标题的叠加效果（负 margin 是否存活；暗黑下大数字不糊）
5. **暗黑模式专项**：最外层无写死背景（不脏灰）、章节大数字不和标题糊、底部 logo 不突兀、浅底卡片内容仍可读

> 实战踩坑记录：`&ldquo;` 实体在微信显示成字符串、写死 `#FBF8F2` 底暗黑变脏灰、`#F5E3D7` 大数字暗黑糊、底部灰圆圈 logo 与顶部不一致——四个都已修正并写进上面规范。
