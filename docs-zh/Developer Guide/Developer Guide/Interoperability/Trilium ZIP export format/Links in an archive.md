# 归档中的链接

在 Trilium 文档中，笔记的内容通过标识符引用其他笔记。在文本笔记和 Markdown 笔记中，导出会将其中大部分引用替换为相对路径，以便浏览器或 Markdown 查看器能够跟随它们。导入会将这些路径重新转换为引用。嵌入的笔记，以及所有其他类型笔记中的引用，则保留标识符。

## 文本笔记中的链接

`<note ID>` 和 `<attachment ID>` 代表[元数据](Metadata%20file.md?bookmark=identifiers)中的标识符。示例采用 HTML 格式。它们来自不同的文件，因此其路径从不同的文件夹开始。

| 目标 | 在归档中 |
| --- | --- |
| 一篇笔记 | `<a href="Plants/Tomato.html">`：其数据文件的路径。如果没有数据文件，则是其文件夹的路径，末尾不带 `/`。 |
| 笔记中的某个位置 | `<a href="Plants/Tomato.html?bookmark=late">`：相同的路径和[参数](#places-in-a-note) |
| 不在归档中的笔记 | `<a href="#root/<note ID>">`，与文档中相同。可以有多个标识符，之间用 `/` 分隔。最后一个是目标。 |
| 一个附件 | `<a href="Tomato_label.pdf">`：其文件的路径 |
| 作为该笔记附件的图片 | `<img src="Tomato_seedling.png">`：其文件的名称 |
| 显示图片笔记的图片 | `<img src="../Harbor.jpg">`：该图片笔记数据文件的路径 |
| 显示图表或绘图的图片 | `<img src="../Flow_mermaid-export.svg">`：另一篇笔记的某个附件的路径，该附件是[笔记的图片](Note%20content.md?bookmark=pictures-of-notes)。如果没有此附件，则是其数据文件的路径。 |
| 显示归档之外笔记的图片 | `<img src="api/images/<note ID>/<name>">`，与文档中相同 |
| 作为另一篇笔记附件的图片 | `<img src="api/attachments/<attachment ID>/image/<name>">`，与文档中相同 |
| 嵌入的笔记 | `<figure class="include-note" data-note-id="<note ID>">`：标识符。较旧的笔记使用具有相同属性的 `<section>`。 |
| 嵌入的附件 | `<figure class="include-note" data-attachment-id="<attachment ID>">`：标识符 |
| [链接预览](https://docs.triliumnotes.org/user-guide/note-types/text/link-previews)的图片 | `data-image` 和 `data-favicon`：某个附件文件的名称 |
| 其他地址，例如 `https://example.com` | 不变 |

带有 `reference-link` 类的链接在 Trilium 中显示其目标的当前标题。对于笔记中的某个位置，它还会显示该位置的名称，例如 `Tomato - Planting`。归档中的文本来自笔记最后一次编辑时的内容。

### 路径

路径相对于包含该链接的文件所在的文件夹。`../` 表示向上一级文件夹。路径中的每个名称都按 UTF-8 进行百分号编码：空格是 `%20`，`&` 是 `%26`。字符 `A-Z`、`a-z`、`0-9` 和 `-_.!~*'()` 不编码。

笔记自身的图片是一个例外。它们的地址仅是文件名，且 Trilium 不会对其进行完整编码：

| 地址 | 编码 | 示例 |
| --- | --- | --- |
| `src`、`data-image` 和 `data-favicon` | 无。在 HTML 文件中，连 `&` 都不编码。在 Markdown 文件中，它是 `&amp;`。 | `<img src="Ready to 100%_photo #1.png">` |
| [Markdown 文件](#links-in-the-markdown-format)中的 `![description](address)` | 仅空格为 `%20`。 | `![](Ready%20to%20100%_photo%20#1.png)` |
| [Markdown 笔记](#links-in-markdown-notes)中的 `![description](address)` | 无 | `![](Ready to 100%_photo #1.png)` |

因此，首先[将地址与附件的名称进行比较](#finding-the-target-of-a-link)。在 Markdown 文件中，解析器可能会更改地址，例如将 `%` 变为 `%25`。在 Markdown 笔记中，如果名称包含空格，解析器无法识别该图片。在解析 Markdown 笔记的源内容之前，请先做好准备：凡是在 `](` 和 `)` 之间出现附件的 `dataFileName` 的地方，都对该名称进行百分号编码。

### 笔记中的位置

`?` 之后的参数指向目标中的某个位置：

| 参数 | 位置 |
| --- | --- |
| `block` | 属性 `data-trilium-block-id` 中具有该值的[块](../Markdown%20references.md)，或从一块到另一块：`block=<first>:<last>` |
| `bookmark` | 在文本笔记或 Markdown 笔记中，一个锚点：`<a id="<name>"></a>` |
| `page`、`annotation`、`heading`、`bookmark` | 在 PDF 文件、办公文档或电子书中，文档中的某个位置。例如，`page=3` 是 PDF 文件的第三页。 |

这些值经过百分号编码：`?bookmark=set%20up` 指向 `<a id="set up"></a>`。在 HTML 中，`&amp;` 分隔两个参数。导出会省略所有其他参数，例如看板的列。

### Markdown 格式中的链接

在 [Markdown 文件](Note%20content.md?bookmark=markdown-files)中，链接和图片使用 Markdown 语法，即 `[text](path)` 和 `![description](path)`，路径相同。地址中的括号前有一个 `\`。导入还会将文本中的地址（例如 `https://example.com`）转换为链接。

Markdown 无法表达的部分是带有[第一个表格](#links-in-text-notes)中属性的 HTML 元素。这些包括带有 `reference-link` 类的链接、位于 `<figure>` 中或带有尺寸的图片、嵌入的笔记以及链接预览。在可折叠块中，以及在没有表头行的表格中，所有其他链接和图片也都是 HTML 元素。解析器[可能会更改](Note%20content.md?bookmark=markdown-files)带有 `reference-link` 类的链接的文本，因此请从文件的源内容中以 HTML 形式读取此文本。两种形式都要查找，但不要在代码和公式中查找，因为在那里 `[a](b)` 是普通文本。

### Markdown 笔记中的链接

在 [Markdown 笔记](Note%20content.md?bookmark=markdown-notes)中，导出仅替换 `[text](address)` 和 `![description](address)` 中的地址。所有其他引用保留标识符：HTML 元素、链接定义以及双方括号，例如 `[[<note ID>]]`、`![[<note ID>]]` 或 `[[root/<note ID>/<note ID>?block=<ID>]]`。`?` 之前的最后一个标识符是目标。

在那里，路径中的括号前没有 `\`，因此 Markdown 解析器会在 `1)%20Soil.md` 的 `1` 之后结束路径。在解析源内容之前，也要对这些路径中的括号进行百分号编码。路径在第一个能给出[元数据对象](Metadata%20file.md?bookmark=finding-the-object-of-a-path)的 `)` 处结束。

## 查找链接的目标

1.  对于图片（包括 `data-image` 和 `data-favicon` 中的图片），将整个地址与笔记的每个附件的 `dataFileName` 进行比较，先按原样比较，然后对两者都解码后再比较。不以编码字符开头的 `%` 不会被解码。如果其中一个名称匹配，则该附件就是目标。
2.  如果地址是 `#root`，或以 `#root/` 或 `#root?` 开头，则 `?` 之前的最后一个标识符是目标。单独的 `#root` 是笔记 `root`，即文档的顶部。参数 `attachmentId`（如果存在）指定目标的某个附件。该目标在归档中可能缺失。
3.  如果地址以 `#` 开头且后面是其他内容，则它指向同一笔记中的某个位置：`#late` 指向 `<a id="late"></a>`。先将名称与 `id` 按原样比较，然后再解码后比较。
4.  如果地址以协议方案开头（例如 `https:` 或 `mailto:`），或以 `//` 开头，则它不属于归档的一部分。
5.  否则，在第一个 `?` 或 `#` 处截断地址，并解码路径。从文件所在的文件夹开始跟随该路径，找到[此路径对应的对象](Metadata%20file.md?bookmark=finding-the-object-of-a-path)。以 `/` 结尾的路径指向一个文件夹。其目标是该文件夹中[`dirFileName` 为空](Reading%20an%20archive.md?bookmark=irregular-archives)的笔记。如果没有这样的笔记，则没有目标：Trilium 为[受保护的笔记](Note%20content.md?bookmark=protected-notes)写入了该链接，而它无法读取该笔记。
6.  如果不存在这样的对象，请查看地址的开头。在 `api/images/` 或 `api/attachments/` 之后，下一部分是笔记或附件的标识符，它在归档中可能缺失。其他所有地址在归档中都没有目标。

如果图片的目标是[另一篇笔记的图片](Note%20content.md?bookmark=pictures-of-notes)所在的附件，例如 `mermaid-export.svg`，则该图片显示的是这另一篇笔记。

## 编写链接

这些形式在导入后适用于两种格式的文本笔记：

| 要编写 | 使用 |
| --- | --- |
| 指向笔记的链接 | `href` 使用其数据文件的相对路径，或使用 `#root/<note ID>` 配合元数据中的 `noteId`。对于没有数据文件的笔记，使用其文件夹的路径，末尾不带 `/`。 |
| 指向笔记中某个位置的链接 | 同上，配合 `?bookmark=<name>` 或 `?block=<ID>`。这也适用于同一笔记中的位置。 |
| 指向附件的链接 | `href` 使用其文件的相对路径 |
| 指向网页的链接 | `href` 使用完整地址，例如 `https://example.com`。将电子邮件地址或电话号码写成文本，因为导入会[丢失诸如 `mailto:ana@example.com` 之类的链接](#what-the-import-changes)。在 Markdown 文件中，文本中的电子邮件地址需要在 `@` 前加[一个 `\`](Note%20content.md?bookmark=markdown-files)。 |
| 图片 | `src` 使用同一笔记某个附件文件的相对路径 |
| 显示另一篇笔记的图片 | `src` 使用图片笔记、图表或绘图的数据文件的相对路径 |
| 嵌入的笔记 | `<figure class="include-note" data-note-id="<note ID>" data-box-size="full">&nbsp;</figure>` |
| 嵌入的附件 | `<figure class="include-note" data-attachment-id="<attachment ID>" data-box-size="full">&nbsp;</figure>` |

*   路径和 `#root/<note ID>` 在导入后给出相同的链接。请使用路径，因为它在浏览器中也能工作。
*   `data-box-size="full"` 显示全部内容。其他值为 `compact`、`resizable` 和 `expandable`，[包含笔记](https://docs.triliumnotes.org/user-guide/note-types/text/include-note)中有相关说明。
*   对路径中的每个名称（即使在 `src` 中）以及每个参数的值进行百分号编码。仅保留 `A-Z`、`a-z`、`0-9`、`-`、`.`、`_` 和 `~` 不变。
*   仅在路径开头写 `../`。以 `/` 开头的路径不起作用。
*   名称中的字符必须与元数据中完全相同。大小写敏感，且作为单个字符的 `é` 与带组合重音的 `e` 不同。
*   在 HTML 中，属性使用小写字母、双引号，且 `=` 两侧不加空格。导入以文本方式查找它们，而不是使用 HTML 解析器。
*   在 Markdown 文件中，`[text](path)`、`[text](#root/<note ID>)` 和 `![description](path)` 同样有效。带有双方括号的链接（例如 `[[Tomato]]`）在带元数据的归档中不起作用。
*   在 Markdown 笔记中，仅使用 `[text](path)` 和 `![description](path)`，路径后不带标题，文本中不含 `]`。`[[<note ID>]]` 也可以，但 `#root/<note ID>` 只能用于 HTML 元素中。

## 导入会更改的内容

导入会以 Trilium 使用的形式写入每个链接，并使用新的标识符。在文本笔记和 Markdown 笔记中，以下情况会有不同的结果：

*   **不指向任何内容的路径**会变成指向不存在笔记的链接。原始地址会丢失。
*   **带有标识符的图片**，例如 `<img src="api/images/<note ID>/<name>">`，在文本笔记中会被当作这样的路径，即使该笔记在归档中也是如此。使用图片文件的相对路径可以正常工作。
*   **协议方案后没有直接跟 `//` 的地址**，例如 `mailto:ana@example.com`、`tel:112` 或 `onenote:https://example.com`，会被当作路径，因此也会丢失。对于包含字母以外字符的方案（例如 `s3://`）同样如此。在 Markdown 文件中，文本中的电子邮件地址也会如此，除非在 `@` 前有[一个 `\`](Note%20content.md?bookmark=markdown-files)。在 HTML 文件中，单引号可以保留地址，例如 `href='mailto:ana@example.com'`，但仅在未启用[安全导入](Importing%20an%20archive.md?bookmark=safe-import)时有效。
*   **Trilium 不认识的协议方案的地址**，例如 `vscode://file/a`，在文本笔记中会被安全导入移除，在 Markdown 文件中则每次导入都会被移除。仅保留链接的文本。在 Markdown 笔记中，地址会保留。Trilium 认识的方案示例有 `http`、`https`、`mailto`、`tel`、`file`、`ftp`、`obsidian` 和 `zotero`。
*   **包含不以编码字符开头的 `%` 的路径**不会被替换，且不指向任何内容。
*   **导出未完整编码的路径**也会丢失：[笔记自身图片](#paths)的地址（如果文件名包含 `%`），以及在 Markdown 笔记中所有包含括号的路径。修改归档的程序可以对这些字符进行百分号编码。
*   **另一篇笔记的附件**会被复制。链接或图片随后使用该副本，该副本属于包含链接的笔记。在 Markdown 笔记中，只有图片会使用它。指向[图表或绘图的图片](Note%20content.md?bookmark=pictures-of-notes)（例如 `mermaid-export.svg`）的图片不会获得副本，而是直接显示另一篇笔记本身。
*   **`#root/<note ID>?viewMode=attachments&attachmentId=<attachment ID>`** 会获得新的笔记 ID，但附件的 ID 保持不变。在 Markdown 笔记的 `[text](address)` 中，两者都保持不变。附件文件的相对路径在两种类型的笔记中都能工作。
*   **笔记中的源代码**在 Trilium v0.109.0 及更早版本中可能会发生变化。在文本笔记中，代码块中的 `href="..."` 和 `src="..."` 会像真实属性一样被更改。在 HTML 文件中，用 `&quot;` 代替引号可以防止这种情况，但仅在未启用安全导入时有效。在 Markdown 笔记中，所有看起来像链接的内容都会如此：`handlers[name](event)` 会变成 `handlers[name](#root/<new ID>)`。后续版本只更改真正的链接。
*   文本笔记中**来自网络的图片**会在导入后下载并成为附件，除非用户在选项中禁用了此功能。
*   文本笔记**内容中的图片**（以 `data:` 地址形式）会成为附件，但 SVG 图片除外。Trilium 可以减小它们的大小和质量。在 Markdown 笔记中，形式为 `![description](data:...)` 的图片会丢失。将图片作为附件写入以保持其不变。

## 其他类型笔记中的引用

除 Markdown 笔记中的路径外，这些笔记的内容在归档中保持 Trilium 存储时的样子，带有源文档的标识符。导入仅替换其中一部分：

| 笔记 | 引用 | 导入后 |
| --- | --- | --- |
| Markdown 笔记 | 路径、`[[<note ID>]]`，以及 HTML 元素中的 `data-note-id`、`data-attachment-id` 和 `href="#root/<note ID>"` | 新标识符 |
|  | `[text](#root/<note ID>)`、链接定义，以及以 `api/` 开头的地址，例如 `<img src="api/attachments/<attachment ID>/image/shot.png">` | 旧标识符 |
| 关系图 | 图上的笔记 | 新标识符，前提是关系图在元数据中有指向此笔记的 `relationMapLink` 关系 |
| 手写笔记 | 图片、PDF 文件和文本框中的链接 | 新标识符 |
|  | 显示笔记的框 | 旧标识符 |
| 思维导图 | 图片 | 新标识符 |
|  | 链接 | 旧标识符 |
| 画布 | 图片 | 无需更改，因为画布通过附件的标题找到它们 |
|  | 链接和嵌入的笔记 | 旧标识符 |
| 带有自身文本的集合 | 链接和嵌入的笔记 | 新标识符 |
|  | 图片 | 丢失。导出不会替换它们的地址，导入会将它们当作路径。 |
| 电子表格、AI 对话、Mermaid 图表、插件笔记 | 所有引用 | 旧标识符 |
| 脚本和其他代码 | 源代码中的所有标识符 | 旧标识符 |
| 任何笔记 | 关系的目标 | 新标识符 |
|  | 标签值中的标识符，例如 `#searchString` | 旧标识符 |
|  | 附件内容中的标识符，例如集合的设置或文本笔记中的绘图 | 旧标识符 |

旧标识符在另一个文档中不指向任何内容。在源文档中，它指向原始笔记，而不是导入的笔记。程序只能在[导入后替换它](Importing%20an%20archive.md?bookmark=new-identifiers)。

这些规则适用于创建这些类型笔记的写入程序：

*   思维导图或手写笔记的图片和文件必须位于其自身笔记对象的 `attachments` 中。
*   关系图必须与归档中位于图上的每篇笔记都有 `relationMapLink` 关系，且不与其他笔记有该关系。导入会在文件中的任何位置替换这些标识符，甚至在其他单词内部。12 个字符的随机标识符是安全的，但 `note` 或 `page1` 不是。
*   电子表格或 AI 对话的图片必须以 `data:` 地址形式存在于内容中，不带附件，也不带标识符。

### JSON 文件中的字符

导入在数据文件的文本中查找标识符，而不解析 JSON。因此，JSON 文件中的 `/` 和 `&` 必须保持原样，而不能写成 `\/` 或 `\u0026`。字符串中的引号必须是 `\"`，而不是 `\u0022`。