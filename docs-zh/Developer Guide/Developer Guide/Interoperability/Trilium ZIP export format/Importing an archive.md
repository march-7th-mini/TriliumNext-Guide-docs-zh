# 导入归档

在导入过程中，Trilium 会在*选中的笔记*下创建归档中的笔记。用户在应用中选择该笔记，而发往 ETAPI 的请求会在地址中包含其标识符。以下规则决定了导入 Trilium v0.109.0 的结果，其他程序也可以用同样的方式导入归档。

## Trilium 如何导入归档

```mermaid
flowchart TD
    meta["1. Read !!!meta.json"] --> loop
    subgraph loop["2. For each entry, in the order of the ZIP file"]
        entry{"What is it?"}
        entry -- "folder" --> folder["Create its note without<br/>content, unless it exists"]
        entry -- "data file" --> note["Create the note, or write<br/>the content into it"]
        entry -- "clone file" --> clone["Add another branch<br/>to the note"]
        entry -- "attachment file" --> attachment["Add the attachment<br/>to its note"]
        entry -- "extra file" --> skip["Ignore it"]
    end
    loop --> links["3. Read the links out of the content"]
    links --> attributes["4. Add the labels and relations"]
```

1.  Trilium 首先在归档的根目录中查找 `!!!meta.json`，即使它不是第一个条目。如果没有此文件，则适用[其他规则](#archives-without-metadata)。
2.  然后它按 ZIP 文件的顺序读取条目，并[根据路径](Metadata%20file.md?bookmark=finding-the-object-of-a-path)找到每个条目对应的对象。笔记的数据文件或文件夹条目会创建该笔记，以先出现者为准。克隆文件会为其笔记添加一个分支，附件文件会添加该附件。多余的文件会被忽略。没有对应条目的笔记不会被创建。Trilium 还会转换内容，例如[文本笔记的页面](Note%20content.md?bookmark=html-files)，并将[新链接](Links%20in%20an%20archive.md?bookmark=what-the-import-changes)写入其中。
3.  当所有笔记都存在后，Trilium 会在其内容中查找链接，并创建属于这些链接的[关系](#attributes)。
4.  最后，它会添加元数据中的属性。因此，关系可以引用归档中稍后出现的笔记。

## 新标识符

每个笔记和每个附件都会获得一个新的标识符，即使归档来自同一个文档。导入绝不会覆盖已存在的笔记，同一归档的第二次导入会创建第二份副本。归档中的 `root` 笔记也会变成普通笔记。归档中相同的标识符总是获得相同的新标识符，因此关系、克隆和链接保持连接。[其他类型笔记中的引用](Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)列出了保留旧标识符的引用。

Trilium 不会报告哪个笔记获得了哪个标识符。通过 ETAPI 导入的程序可以用自己的标签找到它们：

1.  在归档中，为每个笔记添加一个标签，其值为该笔记在归档中的标识符，例如 `#exampleId=Kp7wBn3JsD9f`。
2.  导入后，在新的顶层笔记下搜索该标签：`GET /etapi/notes?search=%23exampleId&includeArchivedNotes=true&ancestorNoteId=<note ID>`。顶层笔记的新标识符是导入响应中的 `note.noteId`。搜索也会找到顶层笔记，并返回每个笔记的新 `noteId` 和标签。标签包括继承的标签，例如来自笔记模板的标签。只使用其自身 `noteId` 为该笔记的标签。如果归档中的模板有子笔记，ETAPI 也会将它们[复制](#differences-between-the-app-and-etapi)到其他笔记，连同此标签一起。忽略在归档中没有子笔记的笔记下的结果。
3.  替换新笔记的内容和标签中的旧标识符。

## 位置和日期

除顶层笔记外，所有笔记都保留元数据中的位置。导入会忽略顶层笔记的 `notePosition`，并将此笔记放在所选笔记的最后一个子笔记之后。所选笔记拥有或继承的两个标签会改变位置：

*   `#newNotesOnTop` 将顶层笔记放在第一个子笔记之前。
*   `#sorted` 将顶层笔记与其他子笔记一起排序。如果导入的笔记从所选笔记继承了此标签，Trilium 也会对它们排序。然而，在应用中，位于其文件夹最后一个新笔记之后的克隆会保留元数据中的位置。

归档中的 `#sorted` 标签[还有另一个效果](#differences-between-the-app-and-etapi)。

所有笔记的创建日期和修改日期都是导入时间。元数据中没有日期，导入也不使用 ZIP 条目的日期。[找到新标识符](#new-identifiers)的程序可以在之后通过请求 `PATCH /etapi/notes/<note ID>` 设置日期。其字段 `dateCreated` 使用本地时间，例如 `2026-12-26 12:01:58.669+0200`。字段 `utcDateCreated` 和 `utcDateModified` 使用 UTC 时间，例如 `2026-12-26 10:01:58.669Z`。

## 属性

**导出和导入**都会省略这些属性：

*   名称为 `internalLink` 和 `imageLink` 的关系。导入会从内容中创建它们。
*   标签 `reminder:state`、`reminder:activated` 和 `reminder:mark`，它们是[提醒的状态](../Interacting%20with%20reminders.md)。

**导出**还会省略：

*   指向不在归档中的笔记的关系，但指向 `root` 和以 `_` 开头的标识符除外。
*   名称为 `internalBookmark` 的标签，因为导入会从内容中创建它们。如果写入者添加了这样的标签，导入后笔记会有两个该标签。

**导入**会做更多更改：

*   如果关系的目标在归档中，Trilium 会将目标的新标识符写入该关系。指向归档外笔记的关系仅在文档中存在该笔记时保留，因此关系可以将新笔记与现有笔记连接起来。使用[安全导入](#safe-import)时，这仅对以 `_` 开头的标识符有效。
*   导入会省略关系 `includeNoteLink` 和 `relationMapLink`，并从内容中创建新的关系。写入者可以省略 `includeNoteLink`，但不能省略 `relationMapLink`：导入会从中读取[它在关系映射中替换哪些标识符](Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)。
*   在名称中，除字母、数字、`_` 和 `:` 外的每个字符都会变成 `_`。
*   [安全导入](#safe-import)会更改名称和值。

如果所选笔记拥有或继承名称以 `child:` 开头的标签或关系，顶层笔记会获得它们但去掉这部分名称：`#child:color` 变成 `#color`。其下的笔记仅在属性可继承时才会获得它们。

## 安全导入

*安全导入*保护用户免受来自他人的归档中的[活动内容](https://docs.triliumnotes.org/user-guide/concepts/active-content)的影响。在导入对话框中，它默认开启，并且当用户将文件拖放到笔记树上时始终开启。通过 ETAPI 的导入从不使用它。然而，每次导入都会以相同方式清理 [Markdown 文件](Note%20content.md?bookmark=markdown-files)中的 HTML。

| 内容 | 更改 |
| --- | --- |
| 类型为 `text` 和 `book` 的笔记中的 HTML | Trilium 会移除不在其列表中的元素、属性和样式，例如 `<iframe>`、`<svg>` 和 `onclick`。被移除元素内的文本会保留，包括脚本的代码。[允许的 HTML](#allowed-html) 中有该列表。带有 [Trilium 未知协议](Links%20in%20an%20archive.md?bookmark=what-the-import-changes)的地址也会被移除。 |
| 运行代码、从网络加载页面或发出通知的属性 | 名称会加上前缀 `disabled:`，如 `#disabled:run`。在用户移除前缀之前，该属性没有效果。[禁用的属性](#disabled-attributes)中有这些名称。 |
| 指向归档外笔记的关系 | 它们会被省略，包括指向 `root` 的关系。只有标识符以 `_` 开头的目标会被保留。 |
| 所有属性的值 | 它们被当作 HTML 读取：`&` 变成 `&amp;`，`<` 变成 `&lt;`，`>` 变成 `&gt;`。HTML 字符名称前的 `&` 可能变成该字符：`?page=2&section=4` 变成 `?page=2§ion=4`。除非 Trilium 在笔记中允许，否则所有看起来像标签的内容都会被移除。这些字符的其他形式都无法阻止这一点。 |

安全导入不会更改标题、附件或其他类型的内容，包括脚本的源代码。

### 禁用的属性

安全导入会为这些名称添加前缀 `disabled:`：

*   标签：`run`、`widget`、`customRequestHandler`、`customResourceProvider`、`notificationChannel`、`shareRaw`、`titleTemplate`、`template:titleTemplate`、`webViewSrc`、`iconPack`、`docName`、`docUrl`、`scriptInLauncherContent`、`notificationGroup`、`reminder` 和 `due`，以及 `reminder:` 或 `due:` 之后的标签 `notifyBeforeStart`、`priority`、`snooze`、`askForReschedule` 和 `description`，如 `reminder:snooze`。在 `reminder:` 之后，还有 `notifyInAdvance`、`notifyBeforeEnd` 和 `trackOngoingProgress`。
*   关系：`runOnNoteCreation`、`runOnNoteTitleChange`、`runOnNoteChange`、`runOnNoteContentChange`、`runOnNoteDeletion`、`runOnBranchCreation`、`runOnBranchChange`、`runOnBranchDeletion`、`runOnChildNoteCreation`、`runOnAttributeCreation`、`runOnAttributeChange`、`widget`、`renderNote`、`searchScript`、`script`、`configWidget`、`shareJs`、`shareHtml` 和 `shareTemplate`。

大小写无关，并且这些名称在 `child:` 之后也会被禁用。

### 允许的 HTML

默认情况下，安全导入保留这些元素：

```
a abbr acronym address area article aside audio b bdi bdo big blockquote br button caption cite code
col colgroup data dd del details dfn div dl dt em en-media fieldset figcaption figure footer form
h1 h2 h3 h4 h5 h6 header hgroup hr i img input ins kbd label legend li main map mark menu meter nav
noscript ol option p picture pre progress q rp s samp section small span strike strong sub summary
sup table tbody td template textarea tfoot th thead time tr track tt u ul var video wbr
```

较旧笔记可能拥有的两个元素不在列表中：`<font>`，以及用于公式的 `<script type="math/tex">`。用户可以在选项中更改该列表。如果文档创建于 v0.104.0 之前，列表中没有 `<u>`，因此带下划线的文本会失去下划线。

只有这些属性和样式会保留：

| 元素 | 属性 | 样式 |
| --- | --- | --- |
| 所有 | `class`、`style`、`title`、`src`、`href`、`hash`、`alt`、`align`、`center`、`disabled`，以及所有以 `data-` 开头的名称 | `color`、`background-color`、`--tn-color`、`--tn-background`、`margin-left`、`padding-left`、`text-align` 和 `list-style-type` |
| `<a>`、`<h2>`、`<li>` | `id` |  |
| `<ol>` | `start`、`reversed` |  |
| `<img>` | `width`、`height` | `width`、`height`、`aspect-ratio` |
| `<figure>` |  | `width`、`height`、`float`、`--include-note-width`、`--include-note-height` |
| `<table>` |  | `border`、`border-color`、`border-style`、`border-width`、`--tn-border-color` |
| `<td>`、`<th>` | `colspan`、`rowspan`，以及 `<th>` 的 `scope` | 与 `<table>` 相同，以及 `padding`、`vertical-align`、`height` |
| `<col>` |  | `width` |
| `<details>` | `open` |  |
| `<input>` | `type`、`checked` |  |
| `<div>` |  | 值为 `always` 的 `page-break-before` 和 `page-break-after` |
| `<aside>`、`<section>`、`<pre>` |  | 用户调整过大小的部分的大小：`<aside>` 的 `--aside-width`，`<section>` 和 `<pre>` 的 `--include-note-width`，`<pre>` 的 `--include-note-height` |

*   颜色的形式为 `#e64d4d`、`rgb(230,77,77)` 或 `hsl(30,75%,60%)`。Trilium 会移除其他形式，例如 `red` 或 `rgba(230,77,77,0.5)`。
*   长度是带 `px`、`em` 或 `%` 的数字，例如 `40px`。在表格单元格中，`border-width`、`padding` 和 `height` 也可以带 `pt`，但 `border` 不行。
*   字体（`font-family`）、列表的 `arabic-indic` 数字、`lang`、`dir` 以及所有其他属性或样式都会被移除。用于大小的类，例如 `text-big`，会保留。

## 应用与 ETAPI 之间的差异

|  | 在应用中 | 通过 ETAPI |
| --- | --- | --- |
| [安全导入](#safe-import) | 默认开启 | 从不 |
| [元数据之外的文件](#files-outside-the-metadata) | [此表](#archives-without-metadata)中所有类型的笔记 | 图片、Mermaid 或文件笔记 |
| 带有关系 `~template` 的笔记 | 导入不会从模板添加任何内容。 | 没有子笔记的笔记会获得其模板子笔记的副本。没有内容的笔记会获得模板的内容、类型和 MIME 类型。对于带有内置模板的集合，只有子笔记会产生差异。 |
| 带有反向关系的关系的[定义](https://docs.triliumnotes.org/user-guide/advanced-usage/attributes/promoted-attributes) | 只创建归档中的关系。 | 如果定义在元数据中位于关系之前，导入也会创建反向关系。来自 Trilium 的归档已经包含两个方向，因此导入后其中一个会被重复。 |
| 归档中带有标签 `#sorted` 的笔记 | 子笔记保留其位置，直到之后的更改对它们排序。 | 导入会对子笔记排序。 |
| 对新笔记做出反应的脚本，例如所选笔记的 `~runOnChildNoteCreation` | 如果[后端脚本已启用](https://docs.triliumnotes.org/user-guide/scripts/security)，它们会运行。 | 它们在相同条件下运行。 |
| 对新属性做出反应的脚本 | 它们不会运行。 | 它们在相同条件下运行。 |

导入对话框的其他选项，例如*压缩图片*，对元数据中带有 `title` 的笔记没有效果。然而，如果用户禁用*读取 .zip、.enex 和 .opml 归档的内容*，归档会变成一个文件笔记。

## 导入失败时

将大型归档导入到一个新的空笔记下，因为这样你可以一起删除其所有笔记。

Trilium 分批保存笔记。在每个文件之后，如果当前批次至少有 200 个 ZIP 文件条目或 50 MiB，它会保存当前批次。最后一个批次可以更小。当所有笔记都保存后，Trilium 会添加元数据中的属性。

错误只会撤销当前批次。较早批次的笔记会留在文档中，带有其内容但没有元数据中的属性。这些属性中的错误可能会让所有笔记留在文档中。

在导入修正后的归档之前，删除失败导入留下的笔记。如果你使用了应用，请先重启 Trilium，因为它可能仍显示未保存的笔记。

[排查导入问题](Writing%20an%20archive.md?bookmark=troubleshooting-an-import)列出了消息及其原因。Trilium 无法导入它写出的每一个归档：[不规则名称](Reading%20an%20archive.md?bookmark=irregular-archives)，以及带有 HTML 实体的标题如 `Q&amp;A`，也可能导致导入停止。

## 元数据之外的文件

*   在归档的根目录中，此类文件会按照[无元数据归档的规则](#archives-without-metadata)变成顶层笔记旁边的笔记，但 `.sdocx` 文件会变成文件笔记。文件夹也会变成笔记，其文件按 ZIP 文件的顺序作为其下的笔记。
*   在元数据的文件夹中，此类文件或文件夹会导致导入因错误而停止。

根目录中名称为 `__MACOSX` 的文件和文件夹会被忽略。

## 无元数据的归档

没有 `!!!meta.json` 的 ZIP 文件只包含文件和文件夹。导入会为它们各自创建一个笔记。对于只有文本和文件、没有克隆或附件的程序来说，这是最简单的方式。它仅在用户在应用中导入归档时有效。通过 ETAPI 的导入需要元数据。如果缺少元数据，HTML 和 Markdown 文件会变成文件笔记。

| 文件 | 在应用中，使用默认选项 | 通过 ETAPI |
| --- | --- | --- |
| HTML 和 Markdown | 文本笔记 | 文件笔记 |
| 纯文本、JSON、CSS，以及某些编程语言，如 JavaScript、Python 和 C | 代码笔记 | 文件笔记 |
| `.csv` 和 `.xlsx` | 电子表格 | 文件笔记 |
| RNote 和 Xournal++ 的绘图 | 手写笔记 | 文件笔记 |
| Samsung Notes 的 `.sdocx` | 文本笔记或手写笔记 | 文本笔记或手写笔记 |
| 图片 | 图片笔记 | 图片笔记 |
| Mermaid 图表，`.mmd` 或 `.mermaid` | Mermaid 笔记 | Mermaid 笔记 |
| 其他所有内容，如 `.pdf`、`.xml`、`.yaml` 或 `.java` | 文件笔记 | 文件笔记 |

*   **标题**来自文件名。某些格式会移除扩展名，如 HTML、Markdown、PDF 和 CSV。在应用中，`_` 会变成空格。
*   **相同名称**：文件夹中的两个文件不能仅在被移除的扩展名上不同。例如，`report.md` 和 `report.pdf` 会变成一个笔记，内容为第二个文件的内容。
*   **树**遵循文件夹结构。如果文件的扩展名被移除，同名的文件和文件夹，如 `Trip.md` 和 `Trip`，会变成一个带子笔记的笔记。文件必须在 ZIP 文件中位于文件夹之前。没有此类文件的文件夹会变成一个没有内容的文本笔记。文件夹的名称不能以被移除的扩展名结尾，如 `.md`。
*   **顺序**：文件夹中笔记的顺序按字母排列，有子笔记的笔记在前。根目录中的笔记按 ZIP 文件的顺序排列。
*   **链接**：文件之间使用相对路径的链接在导入后有效。图片是独立的笔记，文本笔记用 `![](photo.png)` 或 `<img src="photo.png">` 显示它。
*   **属性**来自 Markdown 文件的 YAML front matter，前提是用户在应用中导入它们。`tag: beach` 变成标签 `#tag=beach`。
*   **Obsidian 仓库**是一个例外。如果 ZIP 文件在其根目录或其唯一的顶层文件夹中有 `.obsidian` 文件夹，并且用户将其拖放到笔记树上，Trilium 会使用[其 Obsidian 导入器](https://docs.triliumnotes.org/user-guide/concepts/import-export/import-from-apps/obsidian)，并采用其他规则。