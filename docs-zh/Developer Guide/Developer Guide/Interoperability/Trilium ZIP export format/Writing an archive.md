# 编写归档

如果你只有文本和文件，并且用户在应用中导入该归档，你可以使用[不带元数据的 ZIP 文件](Importing%20an%20archive.md?bookmark=archives-without-metadata)。在所有其他情况下，例如克隆、附件、关系或通过 ETAPI 导入，请添加元数据 `!!!meta.json`。该归档可以比 Trilium 生成的归档更简单：导入会忽略若干字段，文本笔记可以是一段纯 HTML。

## 一个小型归档

该归档在主页面包含[示例](../Trilium%20ZIP%20export%20format.md?bookmark=the-garden-example)中的四个笔记，但使用了不同的标识符、属性和文本。_Plants_ 没有自己的内容，_Tomato_ 有一张图片，最后一行是一个克隆，即 _Tomato_ 的第二个[分支](../Trilium%20ZIP%20export%20format.md?bookmark=terms)：

```
Garden
    Plants
        Tomato
    Watering plan
    2026 - Tomato
```

该归档比 Trilium 写出的归档更简单。名称使用数字，因为[来自标题的名称](Archive%20layout.md?bookmark=file-and-folder-names)需要更多注意。克隆文件为空，并且没有供浏览器使用的文件。有一点该归档比 Trilium 写出的更多：克隆对象有一个 [`notePosition`](#positions-of-notes-and-clones)。

该 ZIP 文件按以下顺序包含这些条目：

| 条目 | 内容 |
| --- | --- |
| `!!!meta.json` | 元数据 |
| `1.html` | _Garden_ 的内容 |
| `1/2/` | 无内容。此文件夹条目在导入读取 _Tomato_ 之前创建 _Plants_，它没有数据文件。_Garden_ 有数据文件，因此 `1/` [不需要条目](Archive%20layout.md?bookmark=entry-order)。 |
| `1/2/3.html` | _Tomato_ 的内容 |
| `1/2/3-1.png` | _Tomato_ 的图片，一个 PNG 文件 |
| `1/4.json` | _Watering plan_ 的内容 |
| `1/5.html` | 一个空文件。Trilium 在读取此条目时创建克隆。没有它，导入仍会成功，但 _Tomato_ 只位于 _Plants_ 之下。 |

`!!!meta.json`：

```json
{
    "formatVersion": 2,
    "appVersion": "Example Writer 1.0",
    "files": [
        {
            "noteId": "vR8tLq2MxZ4c",
            "title": "Garden",
            "type": "text",
            "mime": "text/html",
            "format": "html",
            "notePosition": 10,
            "isExpanded": true,
            "attributes": [
                { "type": "label", "name": "year", "value": "2026", "isInheritable": true, "position": 10 }
            ],
            "dataFileName": "1.html",
            "dirFileName": "1",
            "children": [
                {
                    "noteId": "Hd3kPy7WuN5s",
                    "title": "Plants",
                    "type": "text",
                    "mime": "text/html",
                    "format": "html",
                    "notePosition": 10,
                    "dirFileName": "2",
                    "children": [
                        {
                            "noteId": "Kp7wBn3JsD9f",
                            "title": "Tomato",
                            "type": "text",
                            "mime": "text/html",
                            "format": "html",
                            "notePosition": 10,
                            "dataFileName": "3.html",
                            "attachments": [
                                {
                                    "attachmentId": "Yc5hVg6TqE1u",
                                    "title": "seedling.png",
                                    "role": "image",
                                    "mime": "image/png",
                                    "position": 10,
                                    "dataFileName": "3-1.png"
                                }
                            ]
                        }
                    ]
                },
                {
                    "noteId": "Fm4zXo8RaP6k",
                    "title": "Watering plan",
                    "type": "code",
                    "mime": "application/json",
                    "notePosition": 20,
                    "attributes": [
                        { "type": "relation", "name": "plant", "value": "Kp7wBn3JsD9f", "isInheritable": false, "position": 10 }
                    ],
                    "dataFileName": "4.json"
                },
                {
                    "isClone": true,
                    "noteId": "Kp7wBn3JsD9f",
                    "title": "Tomato",
                    "prefix": "2026",
                    "notePosition": 30,
                    "dataFileName": "5.html"
                }
            ]
        }
    ]
}
```

`1.html`：

```html
<p>Start with the <a href="1/2/3.html">tomatoes</a>.</p>
```

`1/2/3.html`：

```html
<h2>Planting</h2>
<p><img src="3-1.png"></p>
<p>Water as in the <a href="../4.json">plan</a>.</p>
```

`1/4.json`：

```json
{ "Tomato": "daily" }
```

## Markdown 格式的小型归档

对于 Markdown 格式，在每个类型为 `text` 的笔记对象中将 `format` 设为 `markdown`，包括 _Plants_，并保持 `mime` 为 `text/html`。为文本笔记的数据文件使用扩展名 `.md`，在 `dataFileName` 和链接中都要如此。将空的克隆文件保留在 `1/5.html`。[任何名称都可以](Archive%20layout.md?bookmark=clones)，尽管 Trilium 自身使用以 `.clone.md` 结尾的名称。其他一切保持不变。

`1.md`：

```markdown
Start with the [tomatoes](1/2/3.md).
```

`1/2/3.md`：

```markdown
## Planting

![](3-1.png)

Water as in the [plan](../4.json).
```

## 编写归档的步骤

1.  **为每个笔记和每个附件分配一个标识符。** 使用 12 个随机的字母和数字。导入会[替换它们](Importing%20an%20archive.md?bookmark=new-identifiers)，因此它们只需在归档内互不相同即可。不要使用 `root`，也不要以 `_` 开头。
2.  **选择文件的名称**，遵循[名称规则](Archive%20layout.md?bookmark=file-and-folder-names)。
3.  **编写每个笔记的内容**，使用[其类型的格式](Note%20content.md)。以 UTF-8 编写文本，不带字节顺序标记。这也适用于文件笔记、图片笔记和附件的文件，如果它们的 MIME 类型是文本类型，例如 `text/csv`：[其他编码会损坏它们](Note%20content.md?bookmark=character-encoding)。在 JSON 文件中，以导入能够识别的形式编写 [`/`、`&` 和引号](Links%20in%20an%20archive.md?bookmark=characters-in-json-files)。许多 JSON 库默认不会这样做。
4.  **替换笔记之间的链接**，使用[相对路径或标识符](Links%20in%20an%20archive.md?bookmark=writing-links)。
5.  **编写元数据。** 使用 [JSON Schema](Metadata%20file.md?bookmark=json-schema) 验证它。然后检查[下面的条件](#checklist)，因为 schema 无法发现所有错误。例如，如果没有小型归档中的条目 `1/2/`，元数据仍然有效，但导入会因错误而停止。
6.  **编写 ZIP 文件**，其条目按[导入所需的顺序](Archive%20layout.md?bookmark=entry-order)排列。
7.  **将归档导入**到 Trilium 的测试安装中，一次在应用中使用 _安全导入_，如果用户通过 ETAPI 导入，则再通过 ETAPI 导入一次。两者[更改的内容不同](Importing%20an%20archive.md?bookmark=differences-between-the-app-and-etapi)。导入小型归档后，_Tomato_ 位于 _Plants_ 之下，并作为 _2026 - Tomato_ 位于 _Garden_ 之下。两者打开的是同一个笔记，该笔记显示其图片，并有一个打开 _Watering plan_ 的链接。

## 笔记和克隆的位置

按顺序为每个笔记的子项分配位置 10、20、30 等。包括克隆，尽管 Trilium 自身不会为它们写入位置。如果克隆没有 `notePosition`，其位置是导入已创建的子项的最高位置加 10，但至少为 10。克隆随后可能处于错误的位置。

## 未使用的附件

笔记的内容将附件用作图片、链接或嵌入。在 Markdown 笔记中，嵌入不算作使用，因此还要写入指向该文件的链接，如 `[text](path)`。另一个笔记中的链接也不算，因为另一个笔记会获得[附件的副本](Links%20in%20an%20archive.md?bookmark=what-the-import-changes)。[Trilium 会移除](https://docs.triliumnotes.org/user-guide/concepts/notes/attachments)内容未使用的附件。此规则适用于角色 `image`、`file`、`favicon` 和 `coverImage`，并取决于笔记：

| 笔记 | Trilium 何时移除未使用的附件 |
| --- | --- |
| 文本笔记、Markdown 笔记、思维导图、手写笔记 | 默认在导入后 30 天 |
| 画布、电子表格 | 用户首次更改笔记后 30 天 |
| 所有其他类型 | 从不 |

因此，如果文本笔记只是收集文件，请将它们存储为文件笔记。Trilium 从不移除以下附件：

*   **图表或绘图的图片**，例如 `mermaid-export.svg`。Trilium 在列表和其他笔记中显示它。当用户打开画布、Mermaid 图表或手写笔记时，Trilium 会创建缺失的图片。对于思维导图或电子表格，它仅在用户更改笔记时才这样做。没有图片时，笔记在其父项列表中的卡片为空，或对电子表格显示损坏的图片。你可以添加图片以防止这种情况。[笔记的图片](Note%20content.md?bookmark=pictures-of-notes)列出了每种类型的标题。
*   **具有 Trilium 未知角色的附件。** 程序可以在具有自己角色的附件中保存自己的数据，例如 `exampleData`。用户仅在笔记的附件列表中看到它，Trilium 会随笔记再次导出它。

## 修改归档

你也可以从 Trilium 读取归档、修改它并再次写出。其他一切保持原样，包括 `appVersion`，因为文件仍然具有该版本的形式。

每次更改后，ZIP 文件仍然需要其条目按[导入所需的顺序](Archive%20layout.md?bookmark=entry-order)排列：每个笔记在其父项之后，每个克隆文件在其笔记之后。最简单的方法是将所有克隆文件写在末尾。

| 更改 | 要做什么 |
| --- | --- |
| 新标题 | 更改笔记对象及其克隆对象的 `title`。文件可以保留其名称。在 Markdown 格式中，文本笔记的数据文件通常以[包含标题的一行](Note%20content.md?bookmark=markdown-files)开头。删除这一行，因为导入会将旧标题变成标题。 |
| 新笔记 | 为此笔记遵循[这些步骤](#steps-for-writing-an-archive)。 |
| 笔记移动 | 将其对象移入新父项的 `children`，并将其文件及其下所有内容移入此父项的文件夹。如果文件夹已有同名文件，请选择另一个名称。然后更改被移动文件中的链接，以及所有指向它们的链接。省略 `notePath`，导入不会读取它。 |
| 笔记的新克隆 | 添加[克隆对象](Metadata%20file.md?bookmark=clone-objects)及其文件。在元数据中，克隆对象可以位于笔记对象之前。 |
| 笔记被移除 | 移除其对象、文件、克隆对象，以及所有指向它的链接和关系。对其下的笔记也这样做。如果这些笔记之一保留了克隆，则该笔记保留：将其对象和文件移到该克隆的父项之下，如 _笔记移动_ 一行所述。该对象接管克隆对象的 `prefix`。然后移除克隆对象。 |

*   **链接**：移动的笔记会更改许多相对路径。在文本笔记中，指向笔记的链接可以具有[另一种形式](Links%20in%20an%20archive.md?bookmark=writing-links)，`#root/<note ID>`，它不依赖于笔记在树中的位置。Markdown 笔记中的链接、指向附件的链接以及所有图片都需要路径。
*   **位置**：如果笔记的子项发生变化，为所有子项分配[新的 `notePosition`](#positions-of-notes-and-clones)。在每个有克隆的文件夹中也这样做，因为 Trilium 的克隆对象没有位置。
*   **获得第一个子项的笔记**还需要字段 `children` 和 `dirFileName`。
*   **没有子项的笔记**需要数据文件，可以为空。否则，导入会遗漏它们。这适用于失去最后一个子项的笔记，以及 Trilium 归档中[仅在元数据中](Archive%20layout.md?bookmark=files-and-folders-of-a-note)存在的笔记。
*   归档中已有的**名称**可以保留，即使它们不遵循[名称规则](Archive%20layout.md?bookmark=file-and-folder-names)。只有包含 `&amp;` 等实体的名称以及[不规则名称](Reading%20an%20archive.md?bookmark=irregular-archives)会阻止导入。
*   **供浏览器使用的文件**：`navigation.html` 列出所有笔记。重新编写它，或移除[这三个文件](Archive%20layout.md?bookmark=files-for-a-browser)及其对象。
*   **导入会丢失的链接**，例如 `mailto:` 地址，也存在于 Trilium 的归档中。[导入更改的内容](Links%20in%20an%20archive.md?bookmark=what-the-import-changes)列出了它们。

## 检查清单

**元数据**

*   `!!!meta.json` 位于归档的根目录，并且符合 [schema](Metadata%20file.md?bookmark=json-schema)。
*   每个 `noteId` 恰好有一个笔记对象，并且每个克隆对象都有一个具有其 `noteId` 的笔记对象。
*   没有 `attachmentId` 出现两次。没有笔记的标识符是 `root` 或以 `_` 开头。
*   没有笔记在同一父项下有两个分支，也没有笔记位于自身之下。
*   如果笔记的顺序很重要，每个克隆对象都有一个 [`notePosition`](#positions-of-notes-and-clones)。
*   每个关系的值是归档中某个笔记的 `noteId`，或[文档已有的笔记](Importing%20an%20archive.md?bookmark=attributes)的标识符，例如 `_template_board`。
*   每个关系映射为映射上的归档中每个笔记都有一个 [`relationMapLink`](Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)，对其他笔记则没有。
*   没有标签的名称为 `internalBookmark`，因为[导入会创建它](Importing%20an%20archive.md?bookmark=attributes)。

**文件**

*   归档中的每个文件和文件夹条目都在元数据中，并且元数据中的每个 `dataFileName` 都有对应的文件。
*   所有文件和文件夹的名称都遵循[名称规则](Archive%20layout.md?bookmark=file-and-folder-names)。
*   每个没有子项的笔记都有一个数据文件（可以为空），且没有文件夹条目。每个有子项的笔记都有一个数据文件、一个文件夹条目，或两者都有。
*   在 ZIP 文件中，笔记的数据文件或文件夹条目位于其子项的文件和文件夹条目之前，也位于其克隆文件之前。
*   没有文件超过 [391,643,136 字节](Archive%20layout.md?bookmark=zip-file-features)。

**内容**

*   对于数据文件为 Markdown 的每个文本笔记，`format` 为 `markdown`。
*   `href` 和 `src` 中的路径经过百分号编码。
*   没有链接以 `mailto:`、`tel:` 或其他不带 `//` 的方案开头，因为[导入会丢失它](Links%20in%20an%20archive.md?bookmark=what-the-import-changes)。
*   在 Trilium 会移除[未使用附件](#unused-attachments)的笔记类型中，内容使用了每个角色为 `image` 或 `file` 的附件，图表和绘图的图片除外。
*   JSON 数据文件中的 `/`、`&` 和引号采用[导入能够识别的形式](Links%20in%20an%20archive.md?bookmark=characters-in-json-files)。`!!!meta.json` 可以有任何有效形式。

## 导入故障排除

前八行显示导入的错误消息，这些消息也出现在 Trilium 的日志中。在其他情况下，导入结束时不报错。

| 导入结果 | 原因 |
| --- | --- |
| `Parent note '…' was not found.` | 子项位于其父项的数据文件或文件夹条目之前，或父项两者都没有。消息中的标识符是新的，因此不在归档中。 |
| `Cannot find parentNoteId for '…'` | 文件位于元数据描述的文件夹中，但元数据没有命名该文件。一个额外的文件，例如 `.DS_Store`，就足够了。 |
| `Missing parent note ID.` | 对于元数据未命名的文件夹条目也是如此。一个例子是没有子项的笔记的文件夹条目，其对象没有 `dirFileName`。 |
| `Unable to resolve mime type.` | 笔记对象没有字段 `mime`。空字符串是有效的。 |
| `'role' must be given to initialize a Attachment entity` | 附件对象没有 `role`。对于 `title` 和 `mime`，消息相同。 |
| `Cannot read properties of undefined (reading 'startsWith')`，或 `Cannot save relation '…'` | 关系没有 `value`。 |
| `Unable to parse spreadsheet file.` | [电子表格](JSON%20Schemas/Spreadsheets.md)的数据文件不是其 `mime` 所承诺的 Excel 文件。 |
| `Unable to determine first note.` | 归档中没有任何元数据笔记的文件或文件夹条目。 |
| 文件变成以名称为标题、没有属性的笔记 | `!!!meta.json` 不在归档的根目录。当打包的是解压后归档的文件夹而不是其内容时，会发生这种情况。 |
| 归档变成一个文件笔记 | 其名称不以 `.zip` 结尾，或用户在导入对话框中禁用了读取归档。 |
| 笔记或附件缺失 | 元数据命名了它，但其文件不在归档中。 |
| 顶层笔记旁边有额外的笔记 | 归档根目录中的文件或文件夹条目不在元数据中。 |
| 笔记具有其附件的内容 | 附件对象没有 `attachmentId`。 |
| 笔记没有属性，或它与下面的笔记一起缺失 | 克隆文件位于此笔记的数据文件或文件夹条目之前。它是此笔记的克隆，或直接位于此笔记之下的克隆。 |
| 克隆缺失 | 其文件不在归档中，或笔记在同一父项下已有分支。 |
| 克隆处于错误的位置 | 其克隆对象没有 `notePosition`。 |
| 图片未显示 | `src` 中的路径未指向元数据中的任何文件：其大小写不同、以 `/` 开头、带有参数，或名称中的 `%` 未写成 `%25`。另一个原因是附件的角色不是 `image`。 |
| 链接打开不存在的笔记 | `href` 中的路径未指向元数据中的任何文件。路径区分大小写。 |
| 关系映射上的笔记不存在 | 关系映射没有 `relationMapLink` 关系。 |
| 标签带有前缀 `disabled:`，或值已更改 | [安全导入](Importing%20an%20archive.md?bookmark=safe-import)更改了它们。 |