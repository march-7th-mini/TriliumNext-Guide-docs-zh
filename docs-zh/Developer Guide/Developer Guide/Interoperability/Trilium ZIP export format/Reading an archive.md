# 读取归档

要读取归档，你需要一个 ZIP 库和一个 JSON 解析器，对于文本笔记还需要一个 HTML 或 Markdown 解析器。不需要 Trilium 本身。

## 读取归档的步骤

1.  **通过中央目录打开 ZIP 文件**。大多数库默认就是这样做的。从文件开头读取的库（例如 Java 的 `ZipInputStream`）在遇到空文件时可能会失败，因为[其大小不在数据前面](Archive%20layout.md?bookmark=zip-file-features)。
2.  **从根目录读取 `!!!meta.json`**，将其按 UTF-8 解码并解析。没有此文件的归档不是 Trilium 导出。
3.  **检查版本。** 如果 `appVersion` 是 Trilium 的某个发行版，例如 `0.109.0`，它表明了[版本之间的差异](../Trilium%20ZIP%20export%20format.md?bookmark=versions)中哪些适用，即使 `formatVersion` 是 `2`。在这样的归档中，元数据里多出的文件 `icon-color.svg` 意味着该归档是[静态网站](Static%20website.md)，适用其他规则。如果该字段是[其他文本](Metadata%20file.md?bookmark=top-level-fields)或缺失，则版本未知。此时按这些页面的规则读取归档，并忽略未知字段。
4.  **读取笔记树**，如[下文](#reading-the-tree-of-notes)所述，并收集笔记及其[分支](../Trilium%20ZIP%20export%20format.md?bookmark=terms)。
5.  **按类型读取每个笔记的内容**，参见[按类型](Note%20content.md?bookmark=note-types)。对于文本笔记，[HTML 文件](Note%20content.md?bookmark=html-files)和 [Markdown 文件](Note%20content.md?bookmark=markdown-files)中有相应步骤。
6.  **将内容中的链接替换**为你程序中的链接。在所有笔记都已知后再做，因为链接可能指向后面才出现的笔记。[查找链接的目标](Links%20in%20an%20archive.md?bookmark=finding-the-target-of-a-link)中有相关规则。
7.  **获取你的程序可以使用的属性**。用户指南列出了许多在 Trilium 中有含义的[标签](https://docs.triliumnotes.org/user-guide/advanced-usage/attributes/labels)和[关系](https://docs.triliumnotes.org/user-guide/advanced-usage/attributes/relations)。其余大部分是用户自行选择的。笔记的某些属性[不在其笔记对象中](#inherited-attributes)。

## 读取笔记树

此过程访问每个笔记一次，以及笔记的每个分支。它从 `read(metadata.files, "", nothing)` 开始：

```
read(objects, folder, parent):
    for each object in objects, in their order:
        if object.noImport is true:
            continue with the next object

        add a branch: the note object.noteId below parent, with object.prefix
        if object.isClone is true:
            continue with the next object

        add a note with the fields of object
        if object has dataFileName:
            its content is the file folder + object.dataFileName
        for each attachment in object.attachments:
            the content of the attachment is the file folder + attachment.dataFileName
        if object has children:
            read(object.children, folder + object.dirFileName + "/", object.noteId)
```

*   `folder` 在根处为空，否则以 `/` 结尾。对于顶层笔记，`parent` 是 `nothing`，因此由你的程序决定此笔记放在哪里。
*   没有 `dataFileName` 的笔记对象是内容为空的笔记。如果其标题是 `[protected]`，则内容未知，因为 Trilium [无法读取该笔记](Note%20content.md?bookmark=protected-notes)。对于某些没有 `dataFileName` 的笔记，ZIP 文件中[根本没有条目](Archive%20layout.md?bookmark=files-and-folders-of-a-note)，因此应从元数据中获取笔记，而不是从条目中获取。
*   `dataFileName` 对应的文件缺失是另一种情况，因为此时[内容已丢失](#irregular-archives)。
*   克隆对象只为其笔记添加一个分支。该笔记在每个父节点下都有相同的子节点。
*   每个笔记只读取一次。如果你的程序不能让一个笔记位于两个父节点下，请保留笔记对象的分支，因为链接指向此对象的文件。

## 继承的属性

元数据只包含笔记自身拥有的属性。笔记还会[继承](https://docs.triliumnotes.org/user-guide/advanced-usage/attributes/attribute-inheritance)其上方笔记及其模板的属性。如果这些笔记在归档中，你可以计算继承的属性。

顶层笔记上方的笔记的属性，以及归档之外的模板的属性，是缺失的。例如，看板通常只有关系 `~template=_template_board`。使笔记成为看板的标签 `#viewType=board` 位于这个[内置模板](JSON%20Schemas/Collections.md)中。内置模板是[隐藏笔记](https://docs.triliumnotes.org/user-guide/advanced-usage/hidden-notes)，因此很少出现在归档中。如果缺失的模板是用户的笔记，那么关系 `~template` 也会缺失。

## 不规则的归档

如果[导出失败](../Trilium%20ZIP%20export%20format.md?bookmark=exporting-and-importing)，ZIP 文件的末尾可能缺失。ZIP 库无法打开这样的文件，因此应将归档报告为不完整。

来自 Trilium 的归档还可能有以下问题。读取器不得因其中之一而停止：

| 问题 | 处理方法 |
| --- | --- |
| 元数据指定了一个不在归档中的文件。 | 将内容报告为缺失，并保留该笔记。 |
| 归档中有一个不在元数据中的文件。 | 忽略该文件。 |
| 某个字段、类型或角色未知。 | 忽略该字段，并保留笔记或附件及其内容。 |
| 某个关系或链接指向不在归档中的笔记。 | 保留关系的名称和值，以及链接的文本。 |
| `dirFileName` 为空。这发生在有子节点且标题无法给出可用名称的笔记上：`???`、空标题，或 Windows 保留的名称，如 `CON`。 | 在元数据路径和条目名称中，将连续的多个 `/` 视为一个，并移除开头的 `/`。在链接中，先处理每个 `../` 再做此操作，因为无名文件夹在那里算作一层。笔记自身的地址可以是其上方文件夹的路径，末尾加一个 `/`。 |
| 多个对象具有相同的路径。 | 按[其位置](#objects-with-the-same-path)查找每个对象的条目。 |
| 元数据中的名称含有半个 emoji，例如 `\ud83c`。这发生在 Markdown 格式中 Trilium 缩短长标题时。这半个位于 `dirFileName` 末尾，但在文件名内部，如 `…\ud83c_photo.png`。 | 在比较名称之前，像条目名称中那样将这半个替换为 U+FFFD。 |
| 两个条目仅大小写不同。 | 两者都读取。不要在 Windows 或 macOS 上解压这样的归档，因为一个文件会替换另一个。 |

直接从 ZIP 文件读取条目。如果先解压它们，会有更多上述问题产生影响，而且名称超过文件系统允许长度会导致错误。

### 具有相同路径的对象

在以下情况下，多个对象具有相同的路径：

*   在 HTML 格式中，顶层笔记的数据文件或文件夹与[供浏览器使用的文件](Archive%20layout.md?bookmark=files-for-a-browser)之一同名。诸如 `index`、`navigation.html` 和 `style.css` 之类的标题可能导致这种情况。
*   某个笔记的标题如 `1_Tomato`，且排在两个标题为 `Tomato` 的笔记之后。
*   `dirFileName` 为空。
*   顶层笔记的数据文件名为 `!!!meta.json`，例如标题为 `!!!meta` 的 JSON 代码笔记。如果有两个此名称的条目，第一个是元数据。只有一个时，它可能是笔记的内容，此时元数据丢失。

此时归档中有一个或多个此名称的条目：

*   **多个条目**按[树的顺序](Archive%20layout.md?bookmark=entry-order)排列，与对象一致。第一个条目属于第一个对象，依此类推。按名称查找条目的 ZIP 库只会返回其中一个。
*   **单个条目**属于具有此路径的最后一个对象，它可能是一个额外文件。其他对象的内容缺失。

## 安全性

归档可能来自任何人，因此请遵循以下规则：

*   **解压**：如果你无法直接从 ZIP 文件读取条目，请将它们解压到一个新的空文件夹中。只在那里创建普通文件和文件夹，不要创建符号链接。不要覆盖文件，因为[多个条目可能具有相同的名称](#objects-with-the-same-path)。
*   **路径**：在解压文件之前，在每个 `/` 和每个 `\` 处拆分其名称，并去掉空的部分。如果其中某部分是 `..`，或以盘符开头（如 `C:`），则拒绝该名称。然后将各部分在你的文件夹下拼接，并检查结果路径仍在其内部。部分内部的点号是允许的，如 `Wait... what.html`。
*   **大小**：限制解压数据的总大小和条目数量，因为一个小的 ZIP 文件可能包含数 GB 的数据。在来自 Trilium 的归档中，没有文件大于[笔记的最大内容](Archive%20layout.md?bookmark=zip-file-features)。
*   **HTML**：Trilium 在导出笔记时不会清理 HTML。在显示之前，请使用只保留允许的元素和属性的库进行清理。仅移除 `<script>` 元素和事件处理器是不够的，因为链接也可能执行代码，如 `javascript:alert(1)`。这也适用于 Markdown 文件中的 HTML、SVG 图片以及某些 JSON 格式中的文本。
*   **脚本**：绝不要运行代码笔记的内容。在 Trilium 中，诸如 `#run` 之类的[标签和关系](Importing%20an%20archive.md?bookmark=safe-import)会启动它们。