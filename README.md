# yuelu-wexin

月鹿公众号排版 Skill —— Markdown → 微信公众号 inline-style HTML（v2 亮米白视觉体系）

## 效果

- 品牌栏 + 章节大数字标题 + 金句卡 + 信息清单 + 独占配图
- 全部 inline style，复制粘贴到公众号编辑器即可
- 适配微信暗黑模式

## 安装

把这个仓库链接发给 Claude Code 或 Codex：

```
帮我安装这个排版 skill：https://github.com/lunaark/yuelu-wexin
```

AI 会自动把文件放到正确位置。

## 使用

写完文章后，对 AI 说：

```
用 /yuelu-wexin 帮我排版这篇文章
```

AI 会按照亮米白视觉体系输出 inline-style HTML，直接粘贴到公众号编辑器。

## 导入公众号

HTML 不能直接粘贴到公众号编辑器，需要借助浏览器插件：

1. Chrome/Edge 应用商店安装「壹伴」插件（免费）
2. 打开公众号后台，编辑器工具栏会多出壹伴按钮
3. 点「HTML」按钮 → 粘贴代码或导入文件 → 插入

## 文件说明

| 文件 | 用途 |
|------|------|
| `SKILL.md` | Skill 规则定义（设计 Token、组件规格、写法规范） |
| `yuelu-layout-v2-wechat.html` | 完整排版模板（可直接预览） |
| `yuelu-mark.svg` | 月鹿 logo（内联 SVG） |
| `ending-guide-animation.html` | 文章结尾引导动画（SVG SMIL） |

## 自定义配色

不喜欢亮米白？修改 `SKILL.md` 里的「设计 Token」表格即可。把色值换成你喜欢的，AI 会按新配色排版。

## License

MIT
