# 静态网站
格式 _Static website_（在 API 中为 `share`）用于[从笔记生成网站](https://docs.triliumnotes.org/user-guide/advanced-usage/sharing/static-html)。Trilium 将每条笔记渲染为一个页面，因此大部分存储内容不在归档中，导入也无法恢复这些笔记。用于交换笔记的格式是 HTML 和 Markdown。

> [!WARNING]
> 在将此类归档放到 Web 服务器上之前，请删除 `!!!meta.json`。该文件包含笔记的标签，其中一个标签可能是明文密码。搜索索引和 `data` 文件夹也可能泄露比页面显示的更多信息。有关更多信息，请参阅[发布归档之前](#before-you-publish-an-archive)。

读者仍然可以接收此类归档，或将其用作纯文本来源。元数据具有与其他两种格式相同的字段，但文件、其路径及其内容不同。

## 识别格式

文本笔记的 `formatVersion` 和 `format` 与 HTML 格式相同。在来自 Trilium 的归档中，元数据中的[额外文件](Metadata%20file.md?bookmark=extra-files)显示了区别：

| 额外文件 | 归档格式 |
| --- | --- |
| `icon-color.svg` | 静态网站 |
| `navigation.html` | HTML |
| 无 | Markdown，或来自其他程序的归档 |

## 路径

顶层笔记的子笔记位于归档的根目录下，与顶层笔记的页面并列。元数据中顶层笔记有一个 `dirFileName`，但没有任何路径包含它：

| [示例](../Trilium%20ZIP%20export%20format.md?bookmark=the-garden-example)中的笔记 | HTML 格式 | 静态网站 |
| --- | --- | --- |
| Garden | `Garden.html` | `Garden.html`，以及同一页面再次作为 `index.html` |
| Plants | 仅文件夹 `Garden/Plants/` | `Plants.html` |
| Tomato | `Garden/Plants/Tomato.html` | `Plants/Tomato.html` |
| Watering plan | `Garden/Watering plan.json` | `Watering plan.html` |

除这个 `dirFileName` 外，所有文件夹都是路径的一部分。在来自移动应用或独立版本的归档中，这些文件的路径以 `/` 开头，读者在比较路径之前必须将其移除。

当顶层笔记的子笔记的标题与顶层笔记相同，或标题为 `index` 或 `404` 时，两个条目具有相同的名称。条目按树的顺序排列，网站的文件排在最后。例如，第一个 `index.html` 是子笔记的页面，第二个是起始页面。

## 笔记的文件

文件的基本名称是笔记自身拥有的标签 `#shareAlias` 的值。没有此标签时，它[与其他格式相同](Archive%20layout.md?bookmark=how-trilium-names-the-files)。

| 笔记或附件 | 文件 |
| --- | --- |
| Trilium 无法读取的[受保护笔记](Note%20content.md?bookmark=protected-notes) | 无 |
| MIME 类型以 `application/javascript` 开头的笔记 | 无页面。`.js` 文件包含存储的内容。 |
| 图片笔记或文件笔记 | 一个页面，以及旁边的笔记内容：`Leaf.html` 和 `Leaf.png` |
| 其他所有笔记，即使没有内容 | 一个页面：基本名称加 `.html`，例如标题为 `schedule.py` 时为 `schedule.py.html` |
| MIME 类型以 `image/`、`video/` 或 `audio/` 开头，或标题以 `.zip` 结尾的附件 | 未更改的内容。不添加或替换扩展名，因此标题为 `photo` 的图片为 `Soil_photo`。 |
| 任何其他附件 | 未更改的内容，但名称额外加上 `.html`：`Soil_guide.pdf.html` 是一个 PDF 文件。对于 MIME 类型 `application/javascript`，则为 `.js`。 |
| 克隆 | `.clone.html`，带有[其他格式](Archive%20layout.md?bookmark=clones)中的句子 |

对于图片笔记或文件笔记，元数据仅命名页面。页面通过其百分号编码的名称引用包含内容的文件，例如 `Bed%20plan.pdf`：在其 `<img>`、`<iframe>`、`<video>` 或 `<audio>` 元素的 `src` 中，或在其下载按钮的 `location.href='…'` 中。名称中的撇号不会被编码，因此按钮的地址在最后一个 `'` 处结束。名称开头的数字可能不同：标题相同时，页面 `1_Leaf.html` 可能属于 `Leaf.png`。

网站还需要不属于任何笔记的文件：`index.html`、`404.html`、`icon-color.svg`、`search-index.json`，以及文件夹 `assets` 和 `data`。元数据仅命名其中一部分。

## 页面包含的内容

页面是完整的 HTML 文档，内容周围是网站的导航。这些部分有助于读取页面的程序：

*   `<body>` 具有属性 `data-note-id`，其值为笔记的标识符。
*   ID 为 `content` 的元素在 `<h1 id="title">` 中包含标题，其后是渲染后的内容。

程序能取回的内容取决于笔记的类型：

| 笔记 | 其内容所在位置 |
| --- | --- |
| 文本笔记、Markdown 笔记 | 页面中只有渲染后的形式。链接和嵌入的笔记已被更改。 |
| 代码笔记 | 在页面中，作为 `pre.code-preview > code` 的文本。换行始终为换行符。空笔记没有此元素。 |
| MIME 类型以 `application/javascript` 开头的脚本 | 在其 `.js` 文件中，未更改 |
| 图片、文件 | 在页面旁边的文件中，未更改 |
| 画布、思维导图、Mermaid 图、关系图、电子表格、插件笔记 | 在 `data/blobs/notes/<note ID>.json` 中，字段 `content` 内 |
| 保存的搜索、AI对话、手写笔记 | 仅作为纯文本，在[搜索索引](#the-search-index)中 |

文件夹 `data/blobs/notes` 还包含看板、日历、仪表板、地理地图、演示文稿或表格中的笔记，以及其正下方笔记的存储内容。受保护笔记在那里缺失。对于二进制内容（如图片），字段 `content` 为 `null`。

文件夹 `data` 是网站内部的。它没有版本，其内容在 Trilium 的不同版本之间会变化。

## 搜索索引

`search-index.json` 包含所有笔记的文本，用于网站的搜索框。它是一个数组，为每个有页面或 `.js` 文件的笔记包含一个对象，按树的顺序排列。克隆以及 Trilium 无法读取的受保护笔记不在其中。

| 字段 | 内容 |
| --- | --- |
| `id` | 页面从归档根目录起的路径，百分号编码。它不是笔记的标识符。 |
| `title` | 笔记的标题 |
| `content` | 存储的内容，作为一行纯文本。对于二进制内容为空。 |
| `path` | 从文档顶部到该笔记的标题，两个空格之间用 `/` 分隔。它们包含不在归档中的笔记的标题。对于有多条路径的笔记，它是其中一条。 |

示例的五个对象中的两个：

```json
[
    {
        "id": "Garden.html",
        "title": "Garden",
        "content": "Everything about the garden. Start with the Tomato.",
        "path": "Garden"
    },
    {
        "id": "Plants/Basil.html",
        "title": "Basil",
        "content": "Grows well next to tomatoes.",
        "path": "Garden / Plants / Basil"
    }
]
```

Trilium 通过将内容作为 HTML 读取来生成文本，即使对于其他类型的笔记也是如此。代码笔记会丢失所有看起来像标签的内容。

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "search-index.json in the root of an archive in the share format",
  "type": "array",
  "description": "The pages that the search of the website finds.",
  "items": {
    "type": "object",
    "required": ["id", "title", "content", "path"],
    "properties": {
      "id": {
        "type": "string",
        "description": "The percent-encoded path of the page from the root of the archive.",
        "minLength": 1
      },
      "title": { "type": "string" },
      "content": {
        "type": "string",
        "description": "The stored content of the note, without tags."
      },
      "path": {
        "type": "string",
        "description": "The titles from the top of the note tree, such as Garden / Plants / Tomato."
      }
    }
  }
}
```

## 发布归档之前

归档可能包含比其页面显示的更多内容：

*   **元数据**包含笔记的标签和关系，还包含 [`#shareCredentials`](https://docs.triliumnotes.org/user-guide/advanced-usage/sharing) 的用户名和密码（明文）。网站不需要 `!!!meta.json`。
*   **带有标签 `#excludeFromExport` 的笔记**没有页面，但所有页面的导航都包含它们的标题，父笔记的页面包含其文本的开头。为防止这种情况，请在导出前也为它们添加标签 `#shareHiddenFromTree`。
*   **受保护笔记**在导出期间受保护会话打开时以未加密形式存在于归档中。它们的页面仅说明该笔记无法显示，但 `search-index.json` 包含其文本，其文件和附件可读。如果树中任何笔记受保护，ETAPI 会拒绝此格式的导出，状态为 400。
*   **搜索索引和文件夹 `data`** 包含页面显示较少的笔记的文本和属性，例如 AI对话。