# Trilium ZIP 导出格式

Trilium 将[笔记](https://docs.triliumnotes.org/user-guide/concepts/notes)及其后代导出为 ZIP 归档。在 HTML 和 Markdown 导出中，`!!!meta.json` 描述[笔记树](https://docs.triliumnotes.org/user-guide/concepts/navigation/tree-concepts)及其[标签和关系](https://docs.triliumnotes.org/user-guide/advanced-usage/attributes)，并列出包含其内容和[附件](https://docs.triliumnotes.org/user-guide/concepts/notes/attachments)的文件。有些笔记[仅出现在元数据中](Trilium%20ZIP%20export%20format/Archive%20layout.md?bookmark=files-and-folders-of-a-note)。

其他程序可以在没有 Trilium 的情况下读取此类归档，或写入一个 Trilium 可导入的归档。本指南涵盖该格式的版本 2，即 Trilium v0.109.0 中的实现。[版本](#versions)列出了此版本之前和之后的变化。

> [!TIP]
> 使用归档来交换笔记。若要保留整个文档及其修订和设置，请使用[备份](Trilium%20Backup%20Container%20\(.tnbackup\)%20file%20format.md)或[数据库](https://docs.triliumnotes.org/user-guide/advanced-usage/database)。若要向运行中的 Trilium 添加单个笔记，[ETAPI](https://docs.triliumnotes.org/user-guide/advanced-usage/etapi) 比归档更简单。

## 从哪里开始

| 目标 | 页面 |
| --- | --- |
| 读取归档，例如将其转换为另一种格式 | [读取归档](Trilium%20ZIP%20export%20format/Reading%20an%20archive.md) |
| 创建 Trilium 可导入的归档 | [写入归档](Trilium%20ZIP%20export%20format/Writing%20an%20archive.md)，从[一个小型完整归档](Trilium%20ZIP%20export%20format/Writing%20an%20archive.md?bookmark=a-small-archive)开始 |
| 修改来自 Trilium 的归档 | [修改归档](Trilium%20ZIP%20export%20format/Writing%20an%20archive.md?bookmark=changing-an-archive) |
| 在导入前检查归档 | [元数据的 JSON Schema](Trilium%20ZIP%20export%20format/Metadata%20file.md?bookmark=json-schema)和[检查清单](Trilium%20ZIP%20export%20format/Writing%20an%20archive.md?bookmark=checklist) |

## Garden 示例

这些页面使用一个小的笔记树作为示例：

```mermaid
flowchart TD
    garden["Garden<br/>a text note"] --> plants["Plants<br/>a text note without content"]
    garden --> plan["Watering plan<br/>a code note with JSON"]
    garden -- "with the prefix 2026" --> tomato
    plants --> tomato["Tomato<br/>a text note"]
    plants --> basil["Basil<br/>a text note"]
    tomato -. "attachment" .-> photo["seedling.png"]
```

_Tomato_ 在树中出现两次：在 _Plants_ 下，以及在 _Garden_ 下（Trilium 在那里将其显示为 _2026 - Tomato_）。两条_分支_都指向同一个笔记，但每条分支都有自己的父节点，并且可以有自己的前缀。第二条分支是一个[克隆](https://docs.triliumnotes.org/user-guide/concepts/notes/cloning)。_Plants_ 仅对两个笔记进行分组，本身没有文本。

_Garden_ 导出为 HTML 时包含以下文件，按此顺序排列：

```
!!!meta.json                         the metadata of all notes
Garden.html                          the content of Garden
Garden/                              the folder with the children of Garden
Garden/Plants/                       the folder with the children of Plants
Garden/Plants/Tomato.html            the content of Tomato
Garden/Plants/Tomato_seedling.png    the attachment of Tomato
Garden/Plants/Basil.html             the content of Basil
Garden/Watering plan.json            the content of Watering plan
Garden/2026 - Tomato.clone.html      the clone of Tomato below Garden
navigation.html                      a tree of links, for a browser
index.html                           the start page, for a browser
style.css                            the styles of the pages
```

[元数据文件](Trilium%20ZIP%20export%20format/Metadata%20file.md?bookmark=example)包含此归档的完整 `!!!meta.json`。

## 指南和参考页面

**处理归档**

*   [读取归档](Trilium%20ZIP%20export%20format/Reading%20an%20archive.md)：读取笔记树、处理不规则归档，并遵循安全规则。
*   [写入归档](Trilium%20ZIP%20export%20format/Writing%20an%20archive.md)：写入一个小型完整归档、修改归档，并查找错误的原因。
*   [导入归档](Trilium%20ZIP%20export%20format/Importing%20an%20archive.md)：Trilium 如何从归档创建笔记，以及它会更改什么。

**格式**

*   [归档布局](Trilium%20ZIP%20export%20format/Archive%20layout.md)：文件和文件夹、它们的名称和顺序。
*   [元数据文件](Trilium%20ZIP%20export%20format/Metadata%20file.md)：`!!!meta.json` 的每个字段及其 JSON Schema。
*   [笔记内容](Trilium%20ZIP%20export%20format/Note%20content.md)：所有类型笔记的文件，以及文本笔记的 HTML 和 Markdown。
*   [归档中的链接](Trilium%20ZIP%20export%20format/Links%20in%20an%20archive.md)：文件之间如何相互引用。
*   [静态网站](Trilium%20ZIP%20export%20format/Static%20website.md)：用于 Web 服务器的格式。
*   [JSON Schema](Trilium%20ZIP%20export%20format/JSON%20Schemas.md)：用于 Trilium 以 JSON 存储的笔记类型。

## 术语

*   **归档**：ZIP 文件。**条目**是其中的一个文件或文件夹。
*   **元数据**：`!!!meta.json` 的内容。**笔记对象**、**克隆对象**和**附件对象**是其中的 JSON 对象。
*   **顶层笔记**：被导出的笔记。归档中的所有其他笔记都在其下方。
*   **分支**：笔记与其在树中某个父节点之间的链接。更多信息，请参阅[树概念](https://docs.triliumnotes.org/user-guide/concepts/navigation/tree-concepts)。
*   **克隆**：笔记的附加分支。笔记本身在归档中只出现一次，其每个克隆都有一个小的_克隆文件_。
*   **数据文件**：包含笔记内容的文件。
*   **Markdown 文件**：Markdown 格式的文本笔记的数据文件。**Markdown 笔记**是另一回事：一种源为 Markdown 的代码笔记，在所有格式中都是如此。
*   **附件**：属于笔记的文件，例如其文本中的图片。
*   **额外文件**：不属于任何笔记的文件。
*   **标签**和**关系**：两种[属性](https://docs.triliumnotes.org/user-guide/advanced-usage/attributes)。这些页面用 `#` 写标签，如 `#color`，用 `~` 写关系，如 `~template`。
*   **标识符**：笔记的 `noteId` 或附件的 `attachmentId`。
*   **文档**：包含用户所有笔记的数据库。Trilium 在每个文档中创建[内置笔记](https://docs.triliumnotes.org/user-guide/advanced-usage/hidden-notes)，例如模板。
*   **导出**和**导入**：Trilium 中写入和读取归档的部分。
*   **读取器**和**写入器**：除 Trilium 之外读取或写入归档的程序。

词语_必须_和_不得_标记程序必须做什么，以便另一方可以使用归档。建议是带有原因的指示，例如“使用随机字符，因为导入对少数几个词会失败”。

## 导出格式

用户为文本笔记选择一种格式。界面和 API 对格式有不同的名称：

| 在 Trilium 中 | 在 ETAPI 中 | 文本笔记 | 可导入 |
| --- | --- | --- | --- |
| _文本作为 HTML_ | `html` | HTML 页面，带有供浏览器使用的导航 | 是，几乎无损失 |
| _文本作为 Markdown_ | `markdown` | Markdown 文件。[部分格式会丢失。](Trilium%20ZIP%20export%20format/Note%20content.md?bookmark=what-the-markdown-format-loses) | 是 |
| _静态网站_ | `share` | 供 Web 服务器使用的渲染页面 | 否。导入无法恢复笔记。相反，它会将网站的渲染页面和其他文件转换为笔记。 |

HTML 格式和 Markdown 格式具有相同的元数据和相同的文件，除了文本笔记、克隆和[供浏览器使用的文件](Trilium%20ZIP%20export%20format/Archive%20layout.md?bookmark=files-for-a-browser)之外。除非页面另有说明，本指南描述这两种格式。第三种格式有自己的页面，[静态网站](Trilium%20ZIP%20export%20format/Static%20website.md)。_OPML 大纲_是同一菜单中的另一个选项，不是 ZIP 归档。

## 归档不包含的内容

*   笔记的[修订](https://docs.triliumnotes.org/user-guide/concepts/notes/note-revisions)及其创建日期。最后更改日期仅是 [ZIP 条目](Trilium%20ZIP%20export%20format/Archive%20layout.md?bookmark=zip-file-features)的日期，来自移动应用和独立版本的归档也没有该日期。
*   自身带有标签 `#excludeFromExport` 的笔记，以及仅位于其下方的笔记。
*   Trilium 的设置。
*   [隐藏笔记](https://docs.triliumnotes.org/user-guide/advanced-usage/hidden-notes)，例如内置模板，除非顶层笔记是其中之一，或者用户已将它们放入导出的树中。
*   [受保护笔记](Trilium%20ZIP%20export%20format/Note%20content.md?bookmark=protected-notes)的标题和内容，除非在应用中导出期间受保护会话处于打开状态。
*   笔记在导出树之外的分支。因此，归档不会显示笔记是否被[共享](https://docs.triliumnotes.org/user-guide/advanced-usage/sharing)或[添加书签](https://docs.triliumnotes.org/user-guide/concepts/navigation/bookmarks)，因为 Trilium 通过隐藏笔记下方的分支来实现这一点。
*   指向不在归档中的笔记的[关系](Trilium%20ZIP%20export%20format/Importing%20an%20archive.md?bookmark=attributes)，除了指向 `root` 和内置笔记的关系。指向此类笔记的[链接](Trilium%20ZIP%20export%20format/Links%20in%20an%20archive.md?bookmark=links-in-text-notes)会保留，并带有笔记的标识符。

## 导出和导入

**在应用中**，用户在带有子笔记的笔记菜单中通过 _导出_ → _此笔记及子笔记_ 导出归档，并通过 _导入到笔记_ 导入归档。更多信息，请参阅[导入与导出](https://docs.triliumnotes.org/user-guide/concepts/import-export)。

**程序**可以通过 [ETAPI](https://docs.triliumnotes.org/user-guide/advanced-usage/etapi)（Trilium 的 REST API）执行这两种操作。服务器和桌面应用具有此 API，但移动应用和完全在浏览器中运行的_独立版本_没有。每个请求都需要一个令牌，用户在 _选项_ → _ETAPI_ 中创建。

| 请求 | 结果 |
| --- | --- |
| `GET /etapi/notes/<note ID>/export?format=html` | 以该笔记为顶层笔记的归档。`root` 是整棵树。`format` 为 `html`、`markdown` 或 `share`，缺失时为 `html`。 |
| `POST /etapi/notes/<note ID>/import` | 在该笔记下方导入归档。请求体是 ZIP 文件，最大 524,288,000 字节。其内容类型为 `application/zip` 或 `application/octet-stream`，而不是 `multipart/form-data`。响应状态为 201，并包含一个 JSON 对象，其字段 `note` 为新的顶层笔记。 |

通过 ETAPI 的导入从不使用[安全导入](Trilium%20ZIP%20export%20format/Importing%20an%20archive.md?bookmark=safe-import)，该功能保护用户免受来自他人的归档中的脚本影响。它还与在应用中的导入有[其他差异](Trilium%20ZIP%20export%20format/Importing%20an%20archive.md?bookmark=differences-between-the-app-and-etapi)。

在这些示例中，`$TOKEN` 是令牌：

```sh
curl --fail --max-time 600 -H "Authorization: $TOKEN" -o garden.zip \
    "http://localhost:8080/etapi/notes/Garden123456/export?format=html"

curl -H "Authorization: $TOKEN" -H "Content-Type: application/zip" --data-binary @garden.zip \
    "http://localhost:8080/etapi/notes/root/import"
```

*   **错误的请求**返回状态 400、401 或 404，以及带有字段 `message` 的 JSON 对象。如果没有 `--fail` 选项，`curl` 会将该对象写入 ZIP 文件。
*   **稍后失败的导出**不会返回错误。响应从不开始，或者状态为 200 并在归档中间停止。在两种情况下，连接都保持打开。带有标签 `#excludeFromExport` 的笔记也会发生这种情况。为请求设置时间限制，并检查 ZIP 文件是否完整。
*   **失败的导入**返回状态 400 或 500，以及带有字段 `message` 的 JSON 对象。

## 版本

自 Trilium v0.60.0 以来，所有归档中的 `formatVersion` 都是 `2`，尽管后续版本添加了字段并更改了细节。因此，读取器必须忽略未知字段，并可以使用 `appVersion` 来识别较旧的归档。

来自较旧版本的归档具有以下差异：

| 写入版本 | 差异 |
| --- | --- |
| 至 v0.109.0 | 代码内部的地址也可以是路径。例如，关于 HTML 的代码块具有 `href="Tomato.html"`，尽管该笔记具有 `href="#root/Tomato123456"`。 |
| 至 v0.107 | 链接没有[目标中的位置](Trilium%20ZIP%20export%20format/Links%20in%20an%20archive.md?bookmark=places-in-a-note)。指向另一个笔记附件的链接指向该笔记。在指向笔记自身附件的链接中，文件名未进行百分号编码，如 `<a href="Bills_Invoice #12.pdf">`。首先将整个地址与附件名称进行比较，就像对图片一样。 |
| 至 v0.106 | HTML 文件在段落内也有换行和缩进。将两个词之间的所有空白视为一个空格，`<pre>` 中除外。 |
| 至 v0.105 | 属性包含关系 `internalLink` 和 `imageLink`。它们重复了内容中的链接。 |
| 至 v0.104 | 对于相同的视图，[地理地图](Trilium%20ZIP%20export%20format/JSON%20Schemas/Collections.md?bookmark=geo-map)的 `zoom` 比现在高 1。 |
| 至 v0.103 | 显示另一个笔记的图表或绘图的图片具有其数据文件的路径，而该文件不是图片。该图片是另一个笔记的附件，例如 `mermaid-export.svg`。 |
| v0.47 至 v0.103 | 数据文件和附件的名称被截断为 30 个字符，不包括 Trilium 添加的扩展名。 |
| v0.94 至 v0.101 | 类型 `aiChat`，具有另一种形式的对话。现在，此类笔记是带有此 JSON 的 `code` 笔记。 |
| v0.91.4 至 v0.96 | 类型 `geoMap`。现在，此类笔记是 `book`，其 JSON 是[一个附件](Trilium%20ZIP%20export%20format/JSON%20Schemas/Collections.md?bookmark=geo-map)。 |
| 至 v0.60 | 没有附件。文本笔记的图片是其下方的图片笔记。 |
| 至 v0.59 | `formatVersion` 为 `1`。[文本笔记的页面](Trilium%20ZIP%20export%20format/Note%20content.md?bookmark=html-files)没有 `<title>`，其 `<h1>` 没有属性。内容从第一个 `<h1>` 之后开始，到页面的结束标签之前结束。在 v0.59 中，它位于 `<h1>` 之后的 `<div class="ck-content">` 内。 |
| 至 v0.57 | 类型 `relationMap`、`noteMap` 和 `webView` 为 `relation-map`、`note-map` 和 `web-view`。 |
| 至 v0.45 | 保存的搜索的查询是其数据文件中的 JSON，而不是标签 `#searchString`。 |
| 至 v0.43 | 属性可以具有 `type` 为 `label-definition` 或 `relation-definition`，并以 JSON 作为其值。现在，它是诸如 `#label:status` 的标签。 |
| 至 v0.40 | 归档是 TAR 文件。 |

导入不读取 `formatVersion`。它读取所有这些版本的 ZIP 归档，并转换旧类型 `relation-map`、`note-map`、`web-view` 和 `geoMap`。类型为 `aiChat` 的笔记变为以 JSON 作为其文本的文本笔记。