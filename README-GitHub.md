# Typst Resume Template / Typst 简历模板

一个紧凑、纯文字优先的 Typst 简历模板，适合生成 A4 PDF。它适合学生、研究助理、分析师、求职者和早期职业人士：你可以像写代码一样编辑简历，并在 VS Code 中实时预览 PDF。

A compact, text-first Typst resume template for A4 PDF output. It is designed for students, research assistants, analysts, job seekers, and early-career professionals who want to edit a resume as source code and preview the PDF in VS Code.

## Features / 特点

- 使用 Typst 进行源码化简历编辑
- Clean A4 PDF layout / 干净的 A4 PDF 版式
- Dense one-page friendly spacing / 适合压缩到一页的紧凑间距
- No tables or grid-heavy layout / 不依赖表格或复杂网格
- Chinese and English mixed text support / 支持中英文混排
- Easy section and entry helpers / 提供简单的分节和经历条目函数
- Works well with the VS Code Tinymist Typst extension / 适配 VS Code 的 Tinymist Typst 插件

## Files / 文件说明

- `resume-public.typ`：简历正文文件，从这里开始填写内容。
- `resume-template-public.typ`：样式和版式模板，控制字体、页边距、行距和标题样式。

- `resume-public.typ`: the resume content file. Start here.
- `resume-template-public.typ`: the style and layout template. It controls fonts, margins, spacing, and section styles.

## Quick Start / 快速开始

1. 安装 [Typst](https://typst.app/) 或 VS Code 插件 `Tinymist Typst`。
2. 打开 `resume-public.typ`。
3. 替换里面的占位内容。
4. 在 VS Code 中预览，或导出 PDF。

1. Install [Typst](https://typst.app/) or the VS Code extension `Tinymist Typst`.
2. Open `resume-public.typ`.
3. Replace the placeholder content.
4. Preview in VS Code or export the PDF.

使用 Typst CLI 一次性生成 PDF：

Compile once with Typst CLI:

```powershell
typst compile resume-public.typ resume.pdf
```

实时监听并自动重新生成：

Live rebuild:

```powershell
typst watch resume-public.typ resume.pdf
```

## Editing Content / 编辑内容

主文件使用几个简单的辅助函数。

The main file uses a few simple helper functions.

顶部姓名和联系方式：

Header with name and contact information:

```typst
#resume-header(
  "Your Name / 你的姓名",
  "Phone | Email | LinkedIn | GitHub",
)
```

分节标题：

Section title:

```typst
#section("Education / 教育经历")
```

完整经历条目：

Full entry:

```typst
#cv-entry(
  "20XX.09-20XX.06",
  "University or Organization / 学校或机构名称",
  "Program, City / 项目或专业，城市",
  "Role or Degree / 角色或学位",
)[
  - First bullet. / 第一条经历描述。
  - Second bullet. / 第二条经历描述。
]
```

短条目可以使用 `#compact-entry(...)`。荣誉、技能、总结等短段落可以使用 `#note-line[...]`。

Use `#compact-entry(...)` for short one-line experiences. Use `#note-line[...]` for awards, skills, and summary sections.

## Customizing Style / 修改样式

打开 `resume-template-public.typ`，可以调整：

Open `resume-template-public.typ` to adjust:

- Page margins / 页边距：`#set page(...)`
- Font stack and size / 字体和字号：`#set text(...)`
- Paragraph rhythm / 段落节奏：`#set par(...)`
- Bullet indentation and spacing / 项目符号缩进和间距：`#set list(...)`
- Section title style / 分节标题样式：`#let section(title) = [...]`

如果中文显示不理想，可以修改中文回退字体：

If Chinese text does not render as expected, change the fallback CJK font:

```typst
font: ("Times New Roman", "SimSun")
```

Windows 常见中文字体包括：

Common Windows Chinese fonts include:

```text
SimSun
KaiTi
FangSong
Microsoft YaHei
DengXian
```

## Privacy Note / 隐私提醒

发布自己的简历前，请检查是否包含电话号码、邮箱、学校 ID、精确地址、未公开项目、内部公司名称、客户名称或其他敏感信息。

Before publishing your own resume, check for private information such as phone numbers, email addresses, school IDs, exact addresses, unpublished projects, internal company names, client names, or other sensitive details.

## License / 许可证

你可以自由使用、修改和分享这个模板。如果你要发布成公开 GitHub 仓库，建议添加一个明确的 license 文件，例如 MIT License。

You can use, modify, and share this template freely. If you publish it as a public GitHub repository, consider adding a clear license file, such as the MIT License.
