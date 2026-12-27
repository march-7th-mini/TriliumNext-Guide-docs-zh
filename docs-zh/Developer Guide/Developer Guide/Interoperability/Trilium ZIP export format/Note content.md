# 笔记内容
笔记的数据文件包含其内容。对于文本笔记，它是一个 HTML 页面或 Markdown 文件，由导出功能根据存储的内容生成。对于所有其他类型，它就是 Trilium 存储的原样内容，在两种格式中相同。只有在 [Markdown 笔记](#markdown-notes)中，Trilium 才会将某些标识符替换为路径。

## 笔记类型

笔记对象的 `type` 和 `mime`，以及文本笔记的 `format`，决定了数据文件包含什么。文件的扩展名则不然。

| `type` | `mime` | 数据文件 | 更多信息 |
| --- | --- | --- | --- |
| `text` | `text/html` | [HTML 页面](#html-files)或 [Markdown](#markdown-files) | [文本笔记](https://docs.triliumnotes.org/user-guide/note-types/text) |
| `code` | 语言的类型，例如 `text/x-python` | 源代码 | [代码笔记](https://docs.triliumnotes.org/user-guide/note-types/code) |
|  | `text/x-markdown`、`text/markdown` 或 `text/x-gfm` | [Markdown 笔记的源代码](#markdown-notes) | [Markdown 笔记](https://docs.triliumnotes.org/user-guide/note-types/markdown) |
|  | `application/vnd.triliumnotes.handwriting+json` | JSON | [手写](https://docs.triliumnotes.org/user-guide/note-types/handwriting)、[模式](JSON%20Schemas/Handwriting%20notes.md) |
| `file` | 文件的类型 | 文件 | [文件](https://docs.triliumnotes.org/user-guide/note-types/file) |
| `image` | 图片的类型 | 图片 | [图片](https://docs.triliumnotes.org/user-guide/note-types/text/images) |
| `canvas` | `application/json` | Excalidraw 的 JSON | [画布](https://docs.triliumnotes.org/user-guide/note-types/canvas)、[模式](JSON%20Schemas/Canvas.md) |
| `mermaid` | `text/vnd.mermaid` 或 `text/mermaid`，两者含义相同 | 图表的源代码 | [Mermaid 图表](https://docs.triliumnotes.org/user-guide/note-types/mermaid-diagrams) |
| `mindMap` | `application/json` | Mind Elixir 的 JSON | [思维导图](https://docs.triliumnotes.org/user-guide/note-types/mindmap)、[模式](JSON%20Schemas/Mind%20maps.md) |
| `relationMap` | `application/json` | JSON | [关系图](https://docs.triliumnotes.org/user-guide/note-types/relation-map)、[模式](JSON%20Schemas/Relation%20maps.md) |
| `spreadsheet` | `application/json` 或 `text/x-spreadsheet` | Univer 的 JSON。导入也接受 [CSV 文件或 Excel 文件](JSON%20Schemas/Spreadsheets.md)。 | [电子表格](https://docs.triliumnotes.org/user-guide/note-types/spreadsheets)、[模式](JSON%20Schemas/Spreadsheets.md) |
| `llmChat` | `application/json` | JSON | [AI 对话](https://docs.triliumnotes.org/user-guide/llm)、[模式](JSON%20Schemas/AI%20chats.md) |
| `book` | 空 | 通常为空。该笔记是一个集合，其设置位于标签和[附件](#attachments)中。如果有内容，则是 Trilium 存储的 HTML，没有外围页面，也没有路径。 | [集合](https://docs.triliumnotes.org/user-guide/collections)、[模式](JSON%20Schemas/Collections.md) |
| `search` | `application/json` 或空 | 通常为空。搜索内容位于标签 `#searchString` 中。 | [保存的搜索](https://docs.triliumnotes.org/user-guide/note-types/saved-search) |
| `webView`、`render`、`noteMap` | 空 | 通常为空。笔记的标签和关系（如 `#webViewSrc` 和 `~renderNote`）描述了它显示的内容。 | [Web 视图](https://docs.triliumnotes.org/user-guide/note-types/webview)、[渲染笔记](https://docs.triliumnotes.org/user-guide/note-types/render-note)、[笔记图](https://docs.triliumnotes.org/user-guide/note-types/note-map) |
| `plugin` | 插件定义的类型 | 插件存储的内容 | [插件](https://docs.triliumnotes.org/user-guide/advanced-usage/plugins) |
| `launcher`、`doc`、`contentWidget` | 通常为空 | 通常为空。这些笔记是 Trilium 界面的一部分。带有标签 `#scriptInLauncherContent` 的启动器包含脚本。 | [内置笔记](https://docs.triliumnotes.org/user-guide/advanced-usage/hidden-notes) |

最后一列指向用户指南中关于该笔记类型的页面，以及其内容的 JSON Schema。对于内容中的引用，适用以下规则：

*   **文本笔记或 Markdown 笔记中的图片**使用[其文件的路径](Links%20in%20an%20archive.md?bookmark=writing-links)，而不是以 `api/` 开头的地址。
*   **关系图**需要[名称为 `relationMapLink` 的关系](Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)，用于指向其上属于归档的笔记。
*   **在某些其他类型中**，例如思维导图和画布，指向笔记的链接在导入后无法使用，因为导入[不会替换标识符](Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)。出于同样的原因，写入者必须将 AI 对话或电子表格中的图片以 `data:` 地址的形式放入内容中。在来自 Trilium 的归档中，这些图片是附件。

### 特殊情况

*   **矛盾**：如果 `type` 和 `mime` 不匹配，以 `type` 为准。例如，由 Markdown 文件生成的文本笔记可以具有 `mime` `text/markdown`，尽管其数据文件是 HTML。
*   **其他内容**：当用户更改笔记的类型时，Trilium 会保留内容。Web 视图仍可能保留其作为文本笔记时的文本，画布的文件也可能是 HTML。读取器在无法解析数据文件时不应停止。
*   **空文件**：对于带有 JSON 的笔记，空文件通常意味着尚未有人编辑过该笔记。对于文件、图片或附件，它可能意味着导出时内容缺失。例如，移动应用仅在用户打开大文件时才下载它们。
*   **未知类型**：读取器可以按原样保留数据文件，连同标题、类型和 MIME 类型。导入仅接受此表中的类型，以及其中某些类型的[旧名称](../Trilium%20ZIP%20export%20format.md?bookmark=versions)。具有其他类型的笔记会变成文本笔记，其内容按 HTML 读取。程序可以在类型为 `file` 的笔记中存储其自有格式，并使用其自己的 MIME 类型。
*   **文件名**：标签 `#originalFileName` 包含用户创建文件笔记或图片笔记时所依据的文件的名称。导入不会创建它，因此写入者应添加此标签。

## HTML 文件

在 HTML 格式中，文本笔记的数据文件是一个完整的页面：

```html
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="../../style.css">
    <base target="_parent">
    <title data-trilium-title>Tomato</title>
  </head>
  <body>
    <div class="content">
      <h1 data-trilium-h1>Tomato</h1>
      <div class="ck-content">
        <h2>Planting</h2>
        <p><img src="Tomato_seedling.png"></p>
        <p>Water as in the <a href="../Watering%20plan.json">plan</a>.</p>
      </div>
    </div>
  </body>
</html>
```

笔记的内容位于 `<div class="ck-content">` 内部。其周围的一切都是为浏览器准备的。标题在页面中出现两次，但笔记本身的内容中并不包含它。

**要读取内容**，请遵循以下步骤。[v0.60 之前的归档](../Trilium%20ZIP%20export%20format.md?bookmark=versions)中的页面有所不同。

1.  如果页面有元素 `<h1 data-trilium-h1>`，则内容是第一个 `<div class="ck-content">` 的内部 HTML。如果没有 HTML 解析器，则取从此标签到文件中倒数第二个 `</div>` 之间的文本。
2.  如果没有此元素，则整个文件就是内容。当笔记本身是一个完整的 HTML 页面时，以及来自其他程序的归档中，就是这种情况。
3.  移除两端的空白。

结果是 Trilium 存储的 HTML，但有三处不同：链接是[路径](Links%20in%20an%20archive.md)，列表项的 `data-list-item-id` 属性缺失，并且块之间存在换行和空格。这些空白在那里没有意义。在段落、表格单元格和 `<pre>` 内部，文本保持不变。

**要写入文本笔记**，仅包含内容的文件就足够了：

```html
<h2>Planting</h2>
<p>Water as in the <a href="../Watering%20plan.json">plan</a>.</p>
```

只有当人们在浏览器中打开文件时，才需要外围页面。如果文件具有 `<html>`、`<head>` 和 `<body>` 标签及其结束标签，导入只取 `<body>` 内部的内容。不要在 `<html>` 之前写任何内容，也不要在 `</html>` 之后写任何内容，因为那里的 `<!DOCTYPE html>` 或注释可能会留在笔记中。从 body 中，如果标题和两个 `<div>` 元素具有与上面完全相同的格式（相同的属性、相同的顺序），导入会移除它们。内容本身不得包含 `<div class="content">` 或 `<div class="ck-content">`，因为导入也会移除这些。

省略标题，从 `<h2>` 开始，因为 `<h1>` 保留给笔记的标题。导入会移除文本为标题的 `<h1>`，并将任何其他 `<h1>` 改为 `<h2>`。它只识别没有属性且仅包含文本的 `<h1>`。使用[安全导入](Importing%20an%20archive.md?bookmark=safe-import)时，所有其他 `<h1>` 也会变成 `<h2>`。接下来的层级也会相应下移，直到笔记没有的第一个层级。如果内容中没有这样的 `<h1>`，所有标题保持其层级。笔记的标题来自元数据，绝不来自文件的内容。

## Markdown 文件

在 Markdown 格式中，文本笔记的数据文件是 Markdown。`format` 为 `markdown`，而 `mime` 仍为 `text/html`：

```markdown
# Tomato
## Planting

![](Tomato_seedling.png)

Water as in the [plan](../Watering%20plan.json).
```

第一行包含标题。如果内容本身以一级标题开头，Trilium 会省略它，因此第一个标题并不总是标题。此行以回车符和换行符结尾，所有其他行仅以换行符结尾。没有文本的笔记的文件为空。

方言是 [GitHub Flavored Markdown](https://github.github.com/gfm/)，带有一些补充和一处差异：只有 `~~text~~` 会被删除线，单个 `~` 是普通字符。这与 Markdown 笔记中相同，[支持的语法](https://docs.triliumnotes.org/user-guide/concepts/import-export/markdown/supported-syntax)中有示例。只有双括号链接（如 `[[<note ID>]]`）在 Markdown 文件中[无法使用](Links%20in%20an%20archive.md?bookmark=writing-links)。导出会写入以下形式：

| 内容 | 形式 |
| --- | --- |
| 高亮文本 | `==text==` |
| LaTeX 公式 | 行内为 `$x^2$`，块级为 `$$x^2$$`。在行内，第一个 `$` 后不能有空格，最后一个 `$` 前不能有空格，且最后一个 `$` 后不能紧跟数字，因此 `$5 and $6` 是普通文本。 |
| 待办事项 | `- [ ]` 和 `- [x]`。方括号中的任何其他字符是另一个[任务状态](../Exported%20content%20with%20extended%20task%20states.md)的符号，例如 `- [/]`。用户可以定义更多状态，其名称不在归档中。带有无符号状态的列表是 HTML 元素。导入只知道其导入目标文档的符号，默认为 `/`、`?` 和 `-`。带有其他符号的项会变成普通列表项。 |
| 警示框 | 第一行为 `> [!NOTE]` 的引用，或使用 `TIP`、`IMPORTANT`、`CAUTION` 或 `WARNING` 的相同形式 |
| 标签页 | `=== "Title"`，然后是标签页的内容，缩进四个空格。`===! "Title"` 直接在另一个标签页块之后开始新的标签页块。 |
| Mermaid 图表 | 语言为 `mermaid` 的代码块 |
| 其他笔记链接到的块 | 带有属性 `data-trilium-block-id` 的[锚点](../Markdown%20references.md) |
| Markdown 无法表达的内容 | HTML 元素。示例包括带有 `reference-link` 类的链接、嵌入的笔记、位于 `<figure>` 中或带有尺寸的图片、可折叠块、旁注、列、彩色文本以及没有表头行的表格。 |

某些 HTML 元素与 HTML 格式中的不同：

*   旁注、列、彩色文本和 `<mark>` 的内容是 Markdown。旁注或列的开始标签后跟一个空行，其结束标签前也有一个空行。
*   所有其他元素的内容是 HTML，Markdown 字符前没有 `\`。因此，解析器会更改 `<sub>`、`<sup>`、`<kbd>` 和 `<a>` 内的文本，例如 `__init__`。代码块中的空行在那里具有 `&#10;` 的形式，因为空行会结束[一个 HTML 块](https://spec.commonmark.org/0.31.2/#html-blocks)。
*   没有属性的 `<aside>` 位于右侧并带有颜色。在 HTML 格式中，它居中且没有颜色。更多信息请参见[旁注块](https://docs.triliumnotes.org/user-guide/concepts/import-export/markdown/supported-syntax#aside-blocks)。
*   `<details>` 没有类，而 `<table>` 通常不在 `<figure class="table">` 中。

**要读取文件**，从元数据中获取标题。如果第一行是 `#`、一个空格、标题和一个回车符，请在解析文件之前移除它。Trilium 不会转义标题，因此解析器可能会将标题中的字符解释为 Markdown。然后使用带有这些补充的 Markdown 解析器，它也接受 HTML。在普通文本中，导出会在具有 Markdown 含义的字符前写入 `\`，但不会在 `==` 和 `~~` 前写入。它在网址中也是如此：`https://example.com/a_b` 变成 `https://example.com/a\_b`。如果你的解析器将这样的地址转换为链接，请从中移除 `\`。

**要写入文件：**

*   将 `format` 设置为 `markdown`。没有此字段，导入会将文件作为 HTML 读取。
*   省略包含标题的行，并使用 2 到 6 级作为标题。如果存在不是标题的一级标题，导入会将所有标题下移一级。
*   在普通文本中，在 `$`、`==`、`[[` 和电子邮件地址的 `@` 前写入 `\`，如 `\$5` 和 `a\==b`。并非每个 Markdown 库都这样做。否则，`$5 or 6$` 会变成公式，`a==b && c==d` 会变成高亮文本，`[[x]]` 会变成指向不存在笔记的链接，而地址会变成[导入会破坏](Links%20in%20an%20archive.md?bookmark=what-the-import-changes)的链接。
*   在单独一行的 HTML 标签（如 `<aside>` 或 `</aside>`）与其后的 Markdown 之间留一个空行。如果缺少空行，Markdown 不会被解析。
*   行尾的两个空格或一个 `\` 会产生换行。单独的换行不会。
*   导入会以与[安全导入](Importing%20an%20archive.md?bookmark=safe-import)相同的方式清理 Markdown 文件中的 HTML，即使安全导入已禁用。
*   将标签写入元数据，而不是 YAML front matter。在带有元数据的归档中，front matter 会变成文本。

### Markdown 格式丢失的内容

Markdown 文件缺少文本笔记的以下部分，而 HTML 格式会保留它们：

*   下划线、字体和字号、对齐和缩进，以及部分文本的语言。
*   列表的标记、分页符、脚注、空段落和空列表项，以及哪些标题和列表项处于折叠状态。
*   代码块和图表的设置，例如框的大小、行号和显示模式。
*   带有表头行的表格的颜色、边框、大小、合并单元格和表头列。如果表头行的某个单元格跨越多列，则没有解析器能识别该表格，其行会变成文本。
*   所有表格的宽度和位置。标题会变成表格下方的段落。
*   只有一个单元格的表格，以及两个嵌套表格中的外层表格。它们的文本会保留。
*   紧邻字母或数字的斜体文本，如 `un_believ_able`。首字符或末字符是紧邻字母或数字的标点符号的粗体或删除线文本，如 `**Note:**text`。此时 Markdown 的字符会留在文本中。
*   没有标题的嵌入笔记或文件，如果同一引用、警示框、列表项、旁注、列或标签页中没有其他内容。

### Markdown 笔记

_Markdown 笔记_是源代码为 Markdown 的代码笔记。它具有 `type` `code` 和 `mime` `text/x-markdown`、`text/markdown` 或 `text/x-gfm`，但没有 `format`。其数据文件是用户所写的源代码，在两种格式中相同，没有额外的标题行。Trilium 仅将 `[text](address)` 和 `![description](address)` 中笔记和附件的地址替换为[路径](Links%20in%20an%20archive.md?bookmark=links-in-markdown-notes)。代码、注释和公式中的地址不会被替换。直到 v0.109.0，Trilium 也会替换它们。此类地址后的标题（如 `[text](address "title")`）会丢失。

## 附件

附件文件包含附件的内容，没有任何更改，除了[其编码](#character-encoding)。元数据中的 `role` 显示附件的用途：

| 角色 | 内容 |
| --- | --- |
| `image` | 笔记内容中的图片，或[图表或绘图的图片](#pictures-of-notes)。第二类的标题以 `-export.svg` 或 `-export.png` 结尾。对于[文本笔记内的绘图](JSON%20Schemas/Canvas.md?bookmark=drawings-in-text-notes)，它是绘图的 `attachmentId` 加上 `.svg`。 |
| `file` | 内容链接到或嵌入的文件 |
| `favicon`、`coverImage` | [链接预览](https://docs.triliumnotes.org/user-guide/note-types/text/link-previews)的两张图片 |
| `viewConfig` | [集合](JSON%20Schemas/Collections.md)的显示方式，或 PDF 文件的状态，以 JSON 表示 |
| `canvasLibraryItem` | [画布](JSON%20Schemas/Canvas.md?bookmark=library-items)库中的形状，以 JSON 表示 |
| `transcript` | 会议的[转录](JSON%20Schemas/Transcripts%20and%20icon%20packs.md?bookmark=transcript)，以 JSON 表示 |
| `importSource` | Trilium 的另一个导入器据以创建笔记的文件 |

角色为 `image` 或 `file` 的附件可能是遗留物。当用户从内容中移除图片时，Trilium 默认仍会保留该附件 30 天，并将其导出。此时笔记的内容不会引用它。

脚本和其他程序可以使用自己的角色。读取器会保留具有未知角色的附件。角色为 `tocCache` 的附件从不在归档中，因为 Trilium 可以重新创建它们。

### 笔记的图片

对于某些类型的笔记，Trilium 会存储内容的图片，用于在列表和其他笔记中显示。该图片是笔记的一个附件，角色为 `image`，具有固定标题。笔记的内容不会引用它。

| 笔记 | 附件的标题 | MIME 类型 |
| --- | --- | --- |
| 画布 | `canvas-export.svg` | `image/svg+xml` |
| 手写笔记 | `handwriting-export.svg` | `image/svg+xml` |
| Mermaid 图表 | `mermaid-export.svg` | `image/svg+xml` |
| 思维导图 | `mindmap-export.svg` | `image/svg+xml` |
| 插件笔记（如果插件绘制图片） | `plugin-export.svg` | `image/svg+xml` |
| 电子表格 | `spreadsheet-export.png` | `image/png` |

## 受保护的笔记

归档中包含[受保护的笔记](https://docs.triliumnotes.org/user-guide/concepts/notes/protected-notes)的哪些内容取决于导出方式：

*   如果用户已在应用中输入密码，且受保护会话仍处于打开状态，则内容在归档中**未加密**。元数据中没有任何内容表明该笔记曾受保护，导入会创建一个普通笔记。
*   否则，以及在通过 ETAPI 进行的导出中始终如此，笔记对象的标题为 `[protected]`，没有 `dataFileName`，且其受保护的附件缺失。笔记对象仍包含其类型、属性和子项。没有子项的受保护笔记既没有数据文件也没有文件夹，因此导入会将其省略。真实标题仍可能存在于归档中，作为另一个笔记中链接的文本。

如果用户在受保护会话打开时将一个归档导入到受保护的笔记之下，Trilium 会保护新笔记，但不会保护其附件。因此，之后的导出可能包含标题为 `[protected]` 的笔记的附件。

## 字符编码

包含文本的文件为 UTF-8。Trilium 不添加字节顺序标记，但代码笔记的文本可以以字节顺序标记开头。读取器可以忽略它。

Trilium v0.109.0 在导出和导入中都将所有具有文本 MIME 类型的内容作为文本读取。这也适用于文件笔记、图片笔记和附件，例如类型为 `text/csv`、`application/json` 或 `image/svg+xml` 的。

文本 MIME 类型是所有以 `text/` 开头的类型，以及 `application/javascript`、`application/x-javascript`、`application/json`、`application/x-sql`、`application/inkml+xml`、`application/vnd.excalidraw+json` 和 `image/svg+xml`。如果笔记的类型为 `text`、`code`、`relationMap`、`search`、`render`、`book`、`mermaid`、`canvas`、`webView` 或 `plugin`，其内容也是文本。在这些文件中，无效的 UTF-8 字节会被替换为 U+FFFD。字节顺序标记会被移除，最迟在导入时。

所有其他文件的字节永远不会被更改。如果文件的确切字节很重要，请使用不在此列表中的 MIME 类型，例如 `application/octet-stream`。

导入也会读取带有字节顺序标记 `FF FE` 的 UTF-16，但文件笔记、图片笔记和附件除外。