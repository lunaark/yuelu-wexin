---
name: yuelu-wexin
description: 月鹿公众号排版 skill — Markdown → 微信 inline-style HTML（v2 亮米白视觉体系），含品牌栏、章节标题、金句卡、信息清单、独占配图（默认无图注）、月鹿 3D 结尾引导图
trigger: "yuelu-wexin 排版"
---

# yuelu-wexin — 月鹿公众号排版（v2）

## 排版核心规则

**Claude 直接手写 inline-style HTML**，禁止用任何 formatter 脚本。

完整组件参考模板：`yuelu-layout-v2-wechat.html`（本目录下，已通过浏览器验证，可直接抄结构）。

### 写法规范
- 单层 `<section>` 包装，**不再用 v1 的绿底双层包装**——顶部品牌栏代替整页边框
- ⚠️ **最外层 `<section>` 不要写死 `background:#FBF8F2`**（2026-06-15 起）：微信暗黑模式不会把这个亮米白底反色，会显示成脏灰补丁。最外层留空背景、跟随微信底色（亮模式白 / 暗模式黑都能正常反色）。亮米白氛围靠**局部色块**（金句卡、清单卡、标签）承载，不靠整页底色。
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
| 淡橘衬底 | `#E8C9A6` | 章节大数字（2026-06-15 由 #F5E3D7 加深，避免暗黑模式糊） |
| 标签底 | `#FBE9DC` | 行内 tag 底色 |

正文：`font-size:16px; line-height:1.9; letter-spacing:0.02em; color:#3B362E`，段间距 `margin:0 0 24px 0`（章节末段 `36px`）。
字体栈：`-apple-system,'PingFang SC','Hiragino Sans GB','Microsoft YaHei',sans-serif`。

## 组件规格（结构抄模板，这里记关键决策）

1. **顶部品牌栏**：内联 SVG logo（22px，源 `yuelu-mark.svg`，去掉背景 rect 直接内联）+「月鹿造物 · AI时代独立创作者笔记」13px `#857E70` 字距 .18em，下接 1px `#E7ECE4` 细线。橘点用真字符 `·`（中点），`color:#D2693C`，不要用 `inline-block` 的小 span（微信编辑器会过滤掉不显示）。
   ⚠️ 微信支持内联 SVG（结尾动画已验证），**不需要转 PNG 上传素材库**；PNG 版（`files 2/yuelu-mark-176.png`）仅作备用。
2. **章节标题**：淡橘斜体大数字 + 负 margin 紧凑两行替代 absolute——
   ```html
   <section style="margin:38px 0 22px 0;">
     <section style="font-family:Georgia,'Times New Roman',serif;font-style:italic;font-weight:800;font-size:64px;line-height:1;color:#E8C9A6;margin:0 0 -34px 0;">1</section>
     <h2 style="font-size:21px;font-weight:700;color:#3B362E;letter-spacing:0.04em;margin:0;padding-left:30px;line-height:1.5;">标题</h2>
   </section>
   ```
   Georgia 微信端可能回退系统衬线斜体，可接受；负 margin 若被过滤，退化为两行也成立。
3. **信息清单**：暖奶杏 `#F7EDDE` 圆角 12px 卡。每条目一个 `<section>`，**悬挂缩进 `padding-left:32px + text-indent:-32px`**，序号是真实 span（Georgia 斜体 18px 火橘，`width:32px;text-indent:0`），条目间 `border-bottom:1px dashed #E5D5BE`，末条无线。
4. **金句卡**：暖黑 `#33291F` 底、圆角 14px。左上大引号是真实元素（`&ldquo;` Georgia 44px 火橘，`line-height:1;height:32px` 的 section）。高亮文字 `#F0A06B`。**全文只允许出现一次。**
5. **正文配图（方案D，主力）**：图独占段落、`width:100%;border-radius:10px;display:block`。**默认不加图注**（2026-06-13 起）——月鹿 3D 配图自带手写标注，再加图注重复啰嗦，图之间靠留白分隔即可。竖版图两张并排：父容器 `font-size:0;text-align:center`，两图 `display:inline-block;width:48.5%`，间距 10px。仅当用户明确要求图注、或图本身无任何文字需说明时，才加居中图注（13.5px `#857E70`，前置橘色小短杠 18×2.5px 圆角 span）。
6. **分隔符**：居中内联 SVG logo（30px），两侧 72px 渐变细线 span（渐变端点用 `#FBF8F2`，不用 transparent），上下 26px。
7. **行内强调**：重点句 `color:#B4502A;font-weight:600`；工具名/专名 tag：`display:inline-block;background:#FBE9DC;color:#B4502A;border-radius:5px;padding:0 7px;font-size:15px`。
8. **底部签名**：1px `#E7ECE4` 细线 +「月鹿造物 · 不会代码也能造物」。**logo 与顶部品牌栏保持一致**（2026-06-15 起）——直接内联 22px SVG（`vertical-align:-6px`），**不要套灰圆圈徽章**（`#F3F6F2` 圆圈在暗黑模式下突兀，且和顶部不统一）。

## 设计纪律（硬规则）

- 禁止"彩色左竖线 + 圆形角标 + 浅色块"三件套同时出现（AI 模板感重灾区）
- 莫兰迪绿只做细节，火橘负责视觉重音，暖黑全文唯一（金句卡）
- 小鹿 IP 配图遵守角色母设（`articles/16-2026-06-07-GPT四格漫画/月鹿角色母设-v1.md`）：橙色月牙角、苔绿月牙斜挎包、奶白本体、橙雀斑永不可变

## 图片处理

- Markdown 的 `![alt](path)` 转为方案D结构（图 + 橘杠图注）
- 不在一段里连放两张横图——读者要喘气；竖图允许两张并排
- 素材来源：`articles/素材库/`（含 `3D月鹿IP/` 动作图集：打字、思考、翻车、庆祝、阅读、指路、喝茶、造物、提灯、记笔记、喊停、拍手、惊讶、竖拇指、挥手）或各期文章目录下的真实截图/GIF
- **嵌入卡片/彩色背景时一律用 `3D月鹿IP/透明底/` 的去背景版本**；白底原图只用于独占段落的方案D配图。新图抠图：`python3 remove_bg.py 文件名`（rembg isnet 模型）
- IP 动作图生成脚本：`articles/素材库/3D月鹿IP/generate_poses.py`（GPT-Image-2，含角色母设基础 prompt，新增动作往 POSES 里加）

### 信息图卡（破长文配图）

长文中关键部分插入「信息图 + IP 人物」卡片，模板：`articles/素材库/配图卡模板/infocards-demo.html`，四种卡型：
1. **步骤流程卡** — 教程步骤段落前（暖奶杏步骤块 + 橘色箭头 + 指路鹿）
2. **划重点卡** — 核心结论（暖黑底 + 火橘 tag + 喊停鹿，全文深色块预算与金句卡共享，注意别超量）
3. **对比卡** — A vs B 论证（暖奶杏 vs 浅绿灰双栏 + 思考鹿）
4. **章节过渡卡** — 长文中段喘气（淡橘大数字 + 喝茶鹿）

工作流：复制模板改文案 → Chrome 截图卡片元素（900px 宽）→ 当作普通配图插入方案D结构。卡片内部不受微信 CSS 限制（最终是图片），flex/grid 随便用。
分工原则：**要精确文字的信息卡用 HTML 模板；头图/氛围图用 GPT 整图直出**（`生图API参考.md`）。
- 真实文章中图片需先上传公众号素材库再替换 src；**禁止 base64 大图**（编辑器会卡）

## 文章末尾结构（必须项）

每篇文章排版完成后，在正文末尾、底部签名之前，**插入结尾引导图**。

**默认方案（2026-06-13 起）：月鹿 3D 静态引导图，图本身已引导互动，不加任何文案。**

```html
<section style="margin:36px 0 10px 0;">
  <img src="配图/结尾引导图.png" style="display:block;width:100%;border-radius:14px;" alt="">
</section>
```

- 引导图内容：月鹿挥手 + 三个 3D 图标（红爱心「点个赞」/ 苔绿铃铛「点关注」/ 橙气泡「说两句」），扁横幅构图（约 21:9，别太高）。用 yuelu-illust skill 图生图生成（wave-挥手 垫底），中文标注逐字校对。
- **不要在引导图下面再加文案**：禁止「你的每一次互动，都是我继续写下去的动力」这类催互动+煽情的模板句（见月鹿红线 [[feedback-no-cta-ending]]）。署名只在最底部页脚出现一次，别和引导图区重复「月鹿造物」。

> 备选：旧版 SVG SMIL 动画（`ending-guide-animation.html`）会动但无月鹿、风格不统一，已不作默认；仅当明确要「会动的结尾」时用。

## 发布前检查清单

转换完成后用真机预览检查（**亮模式 + 暗模式都要看**）：
1. 清单悬挂缩进是否保持（换行后文字不顶到序号下方）
2. 虚线分隔是否显示
3. 金句卡圆角 + 大引号位置（引号是真字符 `“` 不是 `&ldquo;`）
4. 章节大数字与标题的叠加效果（负 margin 是否存活；暗黑下大数字不糊）
5. **暗黑模式专项**：最外层无写死背景（不脏灰）、章节大数字不和标题糊、底部 logo 不突兀、浅底卡片内容仍可读

> 实战踩坑记录（2026-06-15 配图skill那篇）：`&ldquo;` 实体在微信显示成字符串、写死 `#FBF8F2` 底暗黑变脏灰、`#F5E3D7` 大数字暗黑糊、底部灰圆圈 logo 与顶部不一致——四个都已修正并写进上面规范。
