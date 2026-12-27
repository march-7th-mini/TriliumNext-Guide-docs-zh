# 归档布局

一个归档就是一个 ZIP 文件。元数据 `!!!meta.json` 和顶层笔记的文件位于其根目录，所有其他笔记的文件则位于文件夹中。元数据列出了每个文件，因此读取器永远不必猜测某个文件属于哪个笔记。

## 笔记的文件和文件夹

一个笔记对象最多有三种文件，全部位于同一个文件夹中：

| 文件 | 元数据中的名称 | 内容 |
| --- | --- | --- |
| 数据文件 | 笔记的 `dataFileName` | 笔记的内容，采用[其类型的格式](Note%20content.md) |
| 附件文件 | 附件的 `dataFileName` | 附件的内容 |
| 文件夹 | 笔记的 `dirFileName` | 其所有子笔记的文件 |

顶层笔记的文件位于归档的根目录。任何其他文件的路径由它上方每个笔记的 `dirFileName`（从顶层笔记开始）加上该文件的名称组成。下图展示了[示例](../Trilium%20ZIP%20export%20format.md?bookmark=the-garden-example)中四个对象的情况。方框是元数据中的对象，虚线箭头指向它们在 ZIP 文件中的条目：

```mermaid
flowchart TD
    garden["Garden<br/>dataFileName: Garden.html<br/>dirFileName: Garden"]
    plants["Plants<br/>dirFileName: Plants"]
    tomato["Tomato<br/>dataFileName: Tomato.html"]
    photo["attachment of Tomato<br/>dataFileName: Tomato_seedling.png"]
    garden -- "children" --> plants
    plants -- "children" --> tomato
    tomato -- "attachments" --> photo
    garden -.-> gardenFile[/"Garden.html"/]
    garden -.-> gardenFolder[/"Garden/"/]
    plants -.-> plantsFolder[/"Garden/Plants/"/]
    tomato -.-> tomatoFile[/"Garden/Plants/Tomato.html"/]
    photo -.-> photoFile[/"Garden/Plants/Tomato_seedling.png"/]
```

例如，_Tomato_ 位于 _Garden_ 和 _Plants_ 之下，因此其图片的路径是 `Garden/Plants/Tomato_seedling.png`。`Garden` 和 `Plants` 是这两个笔记的 `dirFileName`，而 `Tomato_seedling.png` 是该附件的 `dataFileName`。

并非每个笔记都拥有所有这些文件：

*   有子笔记但没有自身内容的笔记（例如 _Plants_）没有数据文件。它仍然有文件夹和附件文件。
*   既没有内容也没有子笔记的笔记有一个空的数据文件，或者一个没有文本的页面。
*   [受保护的笔记](Note%20content.md?bookmark=protected-notes)如果没有子笔记且 Trilium 无法读取它，则既没有数据文件也没有文件夹。对于没有内容且其子笔记全部被排除在导出之外的笔记，情况也是如此。两者都存在于元数据中，其附件文件仍可能位于归档中。

对写入方来说，最简单的方法是为每个笔记都提供一个数据文件，如果笔记没有内容，该文件为空。

## 条目顺序

Trilium 按照树的顺序写入 ZIP 文件的条目：

1.  `!!!meta.json`。
2.  顶层笔记的数据文件，然后是它的附件文件，然后是它的文件夹条目。
3.  顶层笔记的子笔记，一个接一个。每个子笔记都有相同的组成部分：数据文件、附件文件、文件夹条目，然后是它自己的子笔记。
4.  [供浏览器使用的文件](#files-for-a-browser)。

使用 ZIP 文件中央目录的读取器不依赖此顺序。然而，导入在读取条目的同时创建笔记，因此它依赖此顺序：

*   笔记的数据文件或文件夹条目必须位于其子笔记的文件和文件夹之前。例如，在[小型归档](Writing%20an%20archive.md?bookmark=a-small-archive)中，文件夹条目 `1/2/` 位于 `1/2/3.html` 之前。
*   每个笔记都需要一个数据文件或一个文件夹条目。如果两者都没有，导入会以错误停止，或者结束时缺少该笔记及其下方的笔记。如果笔记有数据文件和子笔记，则文件夹条目是可选的。
*   文件夹条目的名称以 `/` 结尾。没有任何 `dirFileName` 指向的文件夹条目会停止导入，或者在归档根目录下成为[一个额外的笔记](Importing%20an%20archive.md?bookmark=files-outside-the-metadata)。因此，没有子笔记的笔记需要一个数据文件，该文件可以为空。
*   [克隆文件](#clones)必须位于其笔记的数据文件或文件夹条目之后。
*   附件文件的顺序无关紧要。

> [!WARNING]
> 不要用通用程序（例如 Windows 文件资源管理器）解压归档后再重新打包。这些程序会改变顺序，或者遗漏文件夹条目。Trilium 随后会拒绝该归档，或者导入时不报错但丢失标签、关系和笔记。要修改归档，请[编写一个新的归档](Writing%20an%20archive.md?bookmark=changing-an-archive)。

## 文件和文件夹名称

文件的名称并不表明文件包含什么：一个包含 Python 代码的笔记可以是 `backup.dat`，一个 PDF 可以是 `Report v1.2`。读取器从元数据中获取名称，其中笔记对象的[类型和 MIME 类型](Note%20content.md?bookmark=note-types)描述了内容。

写入方可以选择任何遵循以下规则的名称：

*   在每个文件夹中，所有数据文件、附件、文件夹、克隆和[额外文件](Metadata%20file.md?bookmark=extra-files)的名称都不同，即使忽略字母大小写也是如此。
*   名称不为空，不含 `/` 或 `\`，且开头或结尾没有空格。
*   名称不含 `&`，因为导入会替换条目名称中的实体（如 `&amp;`），但不会替换元数据中的实体。
*   ASCII 之外的字母在元数据和 ZIP 文件中相同，包括其 Unicode 形式。作为单个字符的 `é` 与带组合重音的 `e` 不同。
*   在根目录下，任何名称都不能是 `!!!meta.json` 或 `__MACOSX`。

使用由字母和数字组成的短名称（如 `n12.html` 和 `n12`），而不是笔记的标题。这样的名称可以避免特殊字符、长名称和相同标题带来的所有问题。笔记的标题位于元数据中，导入仅在缺少 `title` 时才使用文件名。

## 克隆

笔记的每个额外分支都有一个克隆对象和一个小型克隆文件。在来自 Trilium 的归档中，此文件的名称以 `.clone.html` 或 `.clone.md` 结尾。写入方可以选择任何名称，因此读取器仅通过 `isClone` 来识别克隆。该文件只包含标题和一句面向打开它的人的话，其中带有指向笔记本身的链接：

```html
<p>This is a clone of a note. Go to its <a href="Plants/Tomato.html">primary location</a>.</p>
```

读取器忽略克隆文件的内容，因为克隆对象拥有所有数据。写入方必须创建此文件，因为导入在读取其条目时创建克隆。该文件可以为空。如果条目缺失，导入会成功但不包含此克隆。笔记的子笔记仅位于其笔记对象之下。

## 供浏览器使用的文件

HTML 格式的归档在解压后可以在浏览器中查看。为此，它有三个不是笔记的文件：

| 文件 | 内容 |
| --- | --- |
| `index.html` | 起始页：一个带导航的框架，以及一个带第一个有数据文件的笔记的框架 |
| `navigation.html` | 笔记树，以嵌套的链接列表形式呈现 |
| `style.css` | 笔记和导航的样式表 |

元数据将它们列为[额外文件](Metadata%20file.md?bookmark=extra-files)，因此导入会忽略它们，读取器也必须忽略它们。写入方可以省略它们。Markdown 格式没有这些文件。

如果顶层笔记的标题是 `index`、`navigation` 或 `style.css`，其文件或文件夹可能与这些文件之一[同名](Reading%20an%20archive.md?bookmark=objects-with-the-same-path)。导入随后会用该文件的内容替换顶层笔记的内容。

## ZIP 文件特性

任何使用中央目录的 ZIP 库都可以读取这些归档。以下特性对写入方或自行处理 [ZIP 格式](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT)的程序很重要：

| 特性 | 来自 Trilium 的归档 | 来自其他程序的归档 |
| --- | --- | --- |
| 压缩 | Deflate（方法 8）。已经压缩的内容（如图片、视频和 PDF 文件）以存储方式（方法 0）保存。 | 导入仅读取这两种方法。 |
| 名称编码 | UTF-8。如果名称包含 ASCII 之外的字符，则设置其通用标志的第 11 位。 | 对于此类名称，也必须设置此位。如果没有该位，导入会猜测编码，可能出错。 |
| 文件夹 | 没有内容的条目，其名称以 `/` 结尾 | 相同。导入仅查看名称，而不查看条目的属性。在路径内部，它还将 `\` 读取为分隔符，但在末尾不这样处理。 |
| 大小和校验和 | 中央目录始终包含它们。桌面应用和服务器在压缩条目的数据之后写入它们，并设置标志的第 3 位。它们对空文件也这样做，尽管其方法为 0。所有其他条目在数据之前包含它们。 | 两种方式都可以。 |
| ZIP64 | 从 65,536 个条目或 4 GiB 起 | 导入会读取它。 |
| 条目日期 | 笔记最后更改时的 UTC 时间。其附件和文件夹的条目具有相同的日期。所有其他条目具有导出时间。在来自移动应用和独立版本的归档中，每个条目具有导出的本地时间。 | 导入会忽略它。 |
| 加密 | 从不 | 导入无法读取加密的归档。 |

如果某个条目解压后超过 391,643,136 字节，导入会以错误停止。这是笔记或附件可以拥有的最大内容大小。

## Trilium 如何命名文件

程序仅在赋予文件与 Trilium 相同的名称时才需要这些规则：

1.  基础名称是笔记的标题。如果分支有前缀，则基础名称是前缀、两个空格之间的 `-` 以及标题。
2.  Trilium 移除字符 `/ ? < > \ : * | "` 以及控制字符 U+0000 到 U+001F 和 U+0080 到 U+009F，然后移除末尾的点和空格。Windows 保留的名称（如 `CON` 或 `nul.txt`）会变为空。结果被截断为 UTF-8 的 255 字节，然后截断为 200 个 UTF-16 代码单元。
3.  数据文件的基础名称两端没有空白，末尾没有点，并带有[扩展名](#extensions)。如果基础名称为空，则由 `note` 代替。
4.  附件文件的基础名称是其笔记的基础名称、`_` 以及附件的标题。Trilium 从此标题中移除相同的字符，并以相同方式添加扩展名。
5.  文件夹使用原样的基础名称，不添加扩展名。在规则 2 的截断之后，它可能以空格或点结尾。
6.  Trilium 比较同一文件夹中所有数据文件、附件、克隆和文件夹的名称，包括其扩展名且不区分大小写。如果名称已被使用，新名称会在前面加上数字：`1_Same.html`，然后是 `2_Same.html`。如果较早笔记的标题已经给出了此名称，则省略数字：在 `1_Same` 和 `Same` 之后，另一个 `Same` 变为 `2_Same.html`。获得数字的名称不算作已使用，因此后来标题为 `1_Same` 的笔记会再次获得名称 `1_Same.html`。在 HTML 格式归档的根目录下，标题为 `index` 的顶层笔记的文件夹是 `1_index`，标题为 `navigation` 的则是 `0_navigation`。
7.  数据文件或附件的名称会再次截断，使其连同 Trilium 添加的扩展名在内最多为 UTF-8 的 255 字节。开头的数字会额外占用。

### 扩展名

第一个适用的行决定结果：

| 笔记或附件 | 扩展名 |
| --- | --- |
| 类型 `text` | `.html`，或在 Markdown 格式中为 `.md` |
| MIME 类型 `text/javascript` 或 `application/x-javascript` | `.js` |
| 类型 `canvas`，或 MIME 类型 `application/json` | `.json` |
| MIME 类型 `image/png`、`image/jpeg`、`image/jpg`、`image/gif`、`image/bmp`、`image/webp`、`image/avif`、`image/svg+xml`、`image/svg`、`image/x-icon` 或 `image/vnd.microsoft.icon` | 该格式的扩展名，例如 `.jpg`。它会替换另一种图片格式的扩展名：类型为 `image/jpeg` 的 `photo.png` 变为 `photo.jpg`，但 `photo.jpeg` 保持不变。 |
| 名称已经含有点（作为第一个字符除外） | 不添加：`script.py` 保持为 `script.py`，`Release 1.0` 保持为 `Release 1.0`。对于附件，笔记标题中的点也算，如 `Release 1.0_data`。 |
| MIME 类型 `text/x-markdown`、`text/markdown` 或 `text/x-gfm` | `.md` |
| 类型 `plugin` | 插件定义的扩展名（如果插件已安装） |
| MIME 类型 `text/mermaid` 或 `text/x-regex` | `.txt` |
| MIME 类型 `text/x-ini` | `.ini` |
| 其他所有情况 | npm 包 [mime-types](https://www.npmjs.com/package/mime-types) 为该 MIME 类型（不含其参数）提供的第一个扩展名，例如 `.pdf`。如果没有，则为 `.dat`，大多数编程语言都是如此。 |

标题已经具有的扩展名不会再次添加。