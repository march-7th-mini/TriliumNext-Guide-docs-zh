# Markdown
Trilium 一直通过其[导入功能](../Basic%20Concepts%20and%20Features/Import%20%26%20Export/Markdown.md)支持 Markdown，但文件要么被转换为<a class="reference-link" href="Text.md">文本</a>笔记（转换为 Trilium 的内部 HTML 格式），要么保存为仅带语法高亮的<a class="reference-link" href="Code.md">代码</a>笔记。

此笔记类型为分栏视图，即源代码和文档预览并排显示。有关更多信息，请参阅<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20types%20with%20split%20view.md">带分栏视图的笔记类型</a>。

## 设计理念

此笔记类型的目标是填补一个空白：渲染 Markdown 但不改变其结构或空白字符，否则这些内容在导入/导出过程中不可避免地会发生变化。

尽管 Markdown 现在通过预览机制得到了特殊处理，但 Trilium 的核心仍然是所见即所得编辑器，因此 Markdown 不会取代文本笔记。

> [!NOTE]
> 关于 Markdown 实现的功能请求会被考虑，但如果超出 Trilium 的范畴，则不会被实现。Markdown 集成的核心方面之一是复用应用程序其他功能中已有的组件。

## 功能

### 源代码视图窗格

*   Markdown 语法的语法高亮。
*   代码块内代码的嵌套语法高亮，包括 ` ```mermaid ` 块中的<a class="reference-link" href="Mermaid%20Diagrams.md">Mermaid 图表</a>。
*   编辑较大文档时，预览会随源代码编辑器一起滚动。

### 预览窗格

Trilium 的 Markdown 格式支持以下功能，并会显示在预览窗格中：

*   所有标准和 GitHub 风格语法（基本格式、表格、块引用）。
*   也支持基本 HTML（例如使用 `<details>` 和 `<summary>` 的可折叠块）。脚本、`<style>` 块和表单会被排除。
*   带语法高亮的代码块。
    
    *   必须指定语言才能应用语法高亮（例如 ` ```js `）。
    *   代码块将遵循<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _文本笔记_ → _代码块_ 中的配色方案、自动换行、行号和制表符宽度。
*   <a class="reference-link" href="Text/Block%20quotes%20%26%20admonitions.md">块引用与警示框</a>
*   <a class="reference-link" href="Text/Math%20Equations.md">数学公式</a>（行内和块级）
*   使用 ` ```mermaid ` 的<a class="reference-link" href="Mermaid%20Diagrams.md">Mermaid 图表</a>
*   <a class="reference-link" href="Text/Include%20Note.md">包含笔记</a>（没有内置的 Markdown 语法，但 HTML 语法可以正常工作）：
    
    ```html
    <figure class="include-note" data-note-id="vJDjQm0VK8Na" data-box-size="expandable">
        <figcaption>An optional caption, with <strong>HTML</strong> formatting</figcaption>
    </figure>
    ```
    
    *   标题是可选的。HTML 块内不会处理 Markdown，因此请使用 HTML 标签格式化标题。
    *   以 `<section class="include-note">` 编写的包含（早期版本的语法）仍然有效。
    *   这些也可以通过 `/include` 命令或专用键盘快捷键（默认未分配）快速创建。
*   通过其 HTML 语法或类似 _Wikilinks_ 的格式（仅<a class="reference-link" href="../Advanced%20Usage/Note%20ID.md">笔记 ID</a>）实现的<a class="reference-link" href="Text/Links/Internal%20(reference)%20links.md">内部（引用）链接</a>：
    
    ```
    [[Hg8TS5ZOxti6]]
    ```
*   带扩展任务状态的待办事项列表：
    
    <table class="ck-table-resized" style="border-style:none;">
        <colgroup>
            <col style="width:80.6%;">
            <col style="width:19.4%;">
        </colgroup>
        <tbody>
            <tr>
                <td><pre><code class="language-text-x-markdown">- [ ] None
    - [/] Doing
    - [X] Done
    - [?] Maybe
    - [-] Cancelled</code></pre></td>
                <td><figure class="image image-style-align-right"><img style="aspect-ratio:218/221;" src="Markdown_image.png" width="218" height="221"></figure></td>
            </tr>
        </tbody>
    </table>
    
    任务状态是可自定义的：你可以重新排序它们、创建具有不同颜色和符号的新状态，或删除不需要的状态。有关更多详细信息，请参阅<a class="reference-link" href="../Advanced%20Usage/Customizing%20to-do%20task%20states.md">自定义待办任务状态</a>。
    
    请注意，任务状态不是“None”和“Done”的待办事项是 Trilium 特有的，可能无法与其他 Markdown 软件良好配合。
*   也通过相应的 Markdown 语法支持<a class="reference-link" href="Text/Footnotes.md">脚注</a>：
    
    ```
    This is [^1], while this is [^2].
    
    [^1]: the first footnote
    [^2]: the second footnote
    ```
    
    *   这些也可以使用 `/footnote` 命令快速创建。
*   <a class="reference-link" href="Text/Aside%20blocks.md">旁注块</a>将内容放在右侧的灰色框中，正文环绕其排列（其他位置和颜色请参阅<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Import%20%26%20Export/Markdown/Supported%20syntax.md">支持的语法</a>）。将 `<aside>` 标签写在单独的行上，内容周围留空行，内容按 Markdown 读取：
    
    ```
    <aside>
    
    A **side note** at the right of the text.
    
    </aside>
    ```
*   用于<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notes/Printing%20%26%20Exporting%20as%20PDF.md">打印与导出为 PDF</a> 的分页符：
    
    ```
    <div class="page-break"></div>
    ```
*   高亮（背景色）既支持 `==` Markdown 语法，也支持 Trilium 中的规范 HTML 表示：
    
    ```
    ==highlighted==
    <span style="background-color:#e5e64d;--tn-background:#e5e64d;">Highlighted</span>
    ```

### 链接

支持多种类型的链接：

*   可以使用标准 Markdown 语法编写 Web URL：
    
    ```
    [Wikipedia](https://www.wikipedia.org)
    ```
*   指向其他笔记的[引用链接](Text/Links/Internal%20\(reference\)%20links.md)，具有动态标题，可通过手动输入笔记 ID 或通过 _添加链接_ 对话框实现：
    
    ```
    [[B9oMG6rFvvfq]]
    ```
*   自 v0.108.0 起，你可以[链接](Text/Links/Internal%20\(reference\)%20links.md)到文本或 Markdown 笔记中的[标题](Text/Block%20references.md)或[锚点](Text/Anchors.md)。_添加链接_ 对话框和 `@` 列表会在笔记 ID 之后写入链接目标：
    
    ```
    [[B9oMG6rFvvfq?block=a1b2c3d4]]
    [[B9oMG6rFvvfq?bookmark=setup]]
    ```
*   笔记 ID 也可以连同笔记的路径一起写入，就像其地址中那样（从根开始的笔记 ID，用斜杠分隔）。对于[克隆笔记](../Basic%20Concepts%20and%20Features/Notes/Cloning%20Notes.md)，这指定了链接在树中打开的位置。路径是可选的：粘贴的链接会保留它，而 `@` 列表、`[[` 和 _添加链接_ 对话框只写入笔记 ID：
    
    ```
    [[root/J0ynNYniExjS/B9oMG6rFvvfq]]
    [[J0ynNYniExjS/B9oMG6rFvvfq?block=a1b2c3d4]]
    ```
*   指向其他笔记的[引用链接](Text/Links/Internal%20\(reference\)%20links.md)，带自定义文本：
    
    ```
    [This is a link](#root/LhtnZxtVsUMp)
    ```

要创建链接，可以：

*   使用上述语法手动输入。
*   按 <kbd>Ctrl</kbd>+<kbd>L</kbd> 或输入 `/link` 命令，使用 _添加链接_ 对话框。

<a class="reference-link" href="Text/Link%20Previews.md">链接预览</a>也会被渲染，但目前没有自动插入它们的机制，必须从<a class="reference-link" href="Text.md">文本</a>笔记中复制。

### 引用锚点

自 v0.108.0 起，你可以链接到或摘录 Markdown 笔记中的块，例如标题或段落。Trilium 用引用锚点标记该块。在编辑器中，它显示为一个带有锚点图标的小标签（<span class="tn-icon bx bx-anchor"></span>）。该标签在预览中隐藏。

当你移动块或更改其文本时，锚点会保持链接和摘录正常工作。如果你移除锚点，所有指向它的链接和摘录都会失效。

当你从 _添加链接_ 对话框或 `@` 列表链接到标题时，Trilium 会添加锚点。当你将文本笔记转换为 Markdown 时，它也会为被引用的块添加锚点。

要复制引用，请在块中选择文本并打开上下文菜单。在 _复制_ 下，选择 _复制对此块的引用_。如果你的选择跨越多个块，请选择 _复制对这些块的引用_。如果块已经有标签，你可以单击它并选择 _复制引用_。有关如何将引用粘贴为链接或摘录，请参阅<a class="reference-link" href="Text/Block%20references.md">块引用</a>。

对多个块的引用使用两个锚点。一个标记第一个块，另一个标记最后一个块。引用包括这两个块以及它们之间的所有内容。

#### 在锚点周围编辑

*   在标签旁边按 <kbd>Backspace</kbd> 或 <kbd>Delete</kbd> 会跳过标签并删除相邻的文本。
*   如果你用 <kbd>Enter</kbd> 拆分一行，锚点会留在第一行。
*   单独一行的标签标记其下方的块，例如代码块。请将标签和块保持在一起。如果你在标签行的末尾按 <kbd>Enter</kbd>，编辑器会在标签上方插入新行。
*   当你剪切和粘贴文本时，其锚点会随之移动。当你在同一笔记内复制和粘贴时，引用仍指向原始内容，因为副本没有锚点。
*   变暗的标签不起作用。例如，如果一个块有两个锚点，只有第一个有效。
*   要移除锚点，请单击其标签并选择 _移除引用_。

_添加链接_ 对话框会列出[你自己命名的锚点](Text/Anchors.md)。引用锚点不会出现在该列表中。

### 键盘快捷键

Markdown 笔记共享<a class="reference-link" href="Text.md">文本</a>笔记的一些键盘快捷键：

*   _剪切到笔记_（<kbd>Ctrl</kbd>+<kbd>X</kbd>），将所选内容剪切到新的子笔记中。
*   _添加链接_（<kbd>Ctrl</kbd>+<kbd>L</kbd>），显示用于创建外部链接或引用链接的对话框。
*   _日期/时间_（<kbd>Alt</kbd>+<kbd>T</kbd>），遵循与文本笔记相同的格式。
*   _包含笔记_（默认未分配），触发与文本笔记相同的插入笔记对话框。

此外，还提供以下格式设置键盘快捷键：

*   <kbd>Ctrl</kbd>+<kbd>B</kbd> 切换**粗体**。
*   <kbd>Ctrl</kbd>+<kbd>I</kbd> 切换_斜体_。
*   <kbd>Ctrl</kbd>+<kbd>M</kbd> 将当前选择包裹在行内数学公式（`$`）中。
*   <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>X</kbd> 切换~~删除线~~。

### 图片与附件

可以通过四种不同的方法将图片插入文档：

*   直接拖放到编辑器区域。
*   从剪贴板粘贴图片。
*   粘贴对另一个[附件](../Basic%20Concepts%20and%20Features/Notes/Attachments.md)的引用（例如 _复制引用到剪贴板_ 按钮）。
*   使用 `/image` 斜杠命令。

对附件的图片引用如下所示：

```
![Name.jpeg](api/attachments/z50RceuHXe9J/image/image)
```

### 自动补全

#### 斜杠命令

与<a class="reference-link" href="Text.md">文本</a>笔记一样，Markdown 笔记支持部分斜杠命令：

*   插入当前日期和时间（`/date`）。
*   [包含](Text/Include%20Note.md)另一个笔记（`/include`）。
*   上传并插入图片（`/image`）。
*   插入笔记链接（`/link`）。
*   插入数学公式块（`/math`）。
*   插入[脚注](Text/Footnotes.md)（`/footnote`）。
*   插入 [Mermaid](Mermaid%20Diagrams.md) 图表（`/mermaid`），每个示例模板对应一个变体（例如 `/mermaid:flowchart`）。
*   插入可折叠块（`/collapsible`）。
*   插入[选项卡](../Basic%20Concepts%20and%20Features/Import%20%26%20Export/Markdown/Supported%20syntax.md)（`/tabs`）。
*   插入[旁注块](Text/Aside%20blocks.md)（`/aside`），即放置在右侧、文本环绕其排列的灰色框。
*   插入用于打印的分页符（`/page-break`）。
*   插入表格（`/table`）。
*   创建警示框（例如 `/tip`、`/note`、`/important`、`/caution`、`/warning`）。
*   插入任务项（`/todo:<state>`，例如 `/todo:done`），每个已配置的任务状态对应一个。
*   从你的 Markdown/纯文本代码片段笔记中插入代码片段（`/snippet:<name>`）。

列表按标题显示每个命令，与文本笔记中一样。输入命令的标题、其关键字（如上所列）或相关词（如 `latex` 或 `grid`）即可找到它。

请注意，斜杠命令仅在代码块和行内代码之外有效。

#### 使用 `@` 或 `[[` 链接笔记

与<a class="reference-link" href="Text.md">文本</a>笔记一样，在行首或空格后输入 `@` 会打开笔记搜索。选择笔记后，会将已输入的内容替换为类似 Wikilinks 格式的链接（`[[noteId]]`），预览会将其显示为带有笔记标题的<a class="reference-link" href="Text/Links/Internal%20(reference)%20links.md">内部（引用）链接</a>。

搜索基于 `@` 之后输入的所有内容（包括空格），因此可以输入诸如 `@My meeting notes` 这样的标题；按 <kbd>Esc</kbd> 关闭列表并继续输入。如果没有匹配的笔记，列表会提供创建新笔记的选项，作为 Markdown 笔记的子笔记或放在收件箱中；笔记创建后会插入链接。

你也可以直接开始输入链接：`[[` 会打开相同的列表，自行闭合括号会关闭它。要更改现有链接的指向，请将光标放在其中并选择另一个笔记。

自 v0.108.0 起，选择笔记后链接会立即建立。链接后跟一个 ¶，列表会显示链接可以指向笔记中的哪些位置：_链接到笔记（默认）_、其标题和锚点。

*   要将链接指向标题或锚点，请在 ¶ 之后输入其名称的一部分，然后按 <kbd>Enter</kbd> 或 <kbd>Tab</kbd>。链接随后会在笔记 ID 之后携带其目标，例如 `[[noteId?block=a1b2c3d4]]`。
*   要保留指向整个笔记的链接，请在 _链接到笔记（默认）_ 上按 <kbd>Enter</kbd>，或按 <kbd>Esc</kbd>。在 ¶ 之后立即按 <kbd>Backspace</kbd> 或输入空格也会达到相同效果。
*   ¶ 不属于笔记。在其后输入的文本会保留，除非选择了标题或锚点。

你可以链接到文本和 Markdown 笔记中的标题和锚点。从列表创建的笔记会直接链接，无需此步骤。要为所有笔记跳过此步骤，请在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _文本笔记_ → _功能_ 下关闭 _建议要链接到的标题和锚点_。

与斜杠命令一样，`@` 和 `[[` 在代码块和行内代码中不起作用。

#### 粘贴笔记链接

粘贴笔记链接时，会将其作为带有笔记完整路径的 Wikilink（`[[root/…/noteId]]`）插入，而不是作为其地址或标题，因此指向[克隆笔记](../Basic%20Concepts%20and%20Features/Notes/Cloning%20Notes.md)的链接会保留其复制时的位置。这涵盖在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>中复制的笔记（多个笔记会变成多个链接，用逗号分隔）、_复制笔记链接_、复制的[块引用](Text/Block%20references.md)、标题或锚点，以及从其他应用程序粘贴的<a class="reference-link" href="../Advanced%20Usage/App%20links.md">应用链接</a>地址。链接会保留其指向的标题、块或锚点。

与其他文本一起粘贴的内容、指向网页的链接，以及在代码块或行内代码中粘贴的任何内容都会按原样粘贴。

在编辑器中，`[[noteId]]` 链接的显示方式与文本笔记中的引用链接相同：笔记的图标和标题，后跟其指向的标题、锚点、PDF 页面或注释，或看板列。指向看板卡片的链接会显示该卡片，指向附件的链接会显示该附件。无需查找 ID 即可知道链接指向何处。单击它或将光标移到其旁边，会以书写形式显示链接以便编辑。代码块和行内代码中的链接保持原样。

#### 代码块语言自动补全

从 v0.104.0 开始，输入 \`\`\` 插入代码块时会自动打开一个具有语法高亮的建议语言类型列表。

语言列表与<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a>中为<a class="reference-link" href="Code.md">代码</a>笔记设置的列表一致，并非 Trilium 支持的完整语言列表。

### 其他功能

*   <a class="reference-link" href="Text/Table%20of%20contents.md">目录</a>将根据 Markdown 级别的标题显示在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Right%20Sidebar.md">右侧边栏</a>中。
*   包含在<a class="reference-link" href="Text.md">文本</a>笔记中的 Markdown 笔记会显示其源代码、预览或两者，并且可以就地编辑。请参阅<a class="reference-link" href="Text/Include%20Note.md">包含笔记</a>中的 _包含的 Markdown_。

### 共享笔记

当 Markdown 笔记被[公开共享](../Advanced%20Usage/Sharing.md)时，它会像<a class="reference-link" href="Text.md">文本</a>笔记一样以扩展格式渲染。

前面描述的大多数功能都应受支持。如果你遇到任何问题，欢迎[报告](../Troubleshooting/Reporting%20issues.md)并附上示例 Markdown 文件。

## 创建 Markdown 笔记

有两种方法可以创建 Markdown 笔记：

1.  创建新笔记（例如在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>中）并选择类型 _Markdown_，就像所有其他笔记类型一样。
2.  创建类型为<a class="reference-link" href="Code.md">代码</a>的笔记，并选择语言为 _Markdown_ 或 _GitHub-Flavored Markdown_。这保持了与引入此功能之前现有笔记的兼容性。

> [!NOTE]
> 新的 Markdown 笔记类型与 Markdown 类型的代码笔记之间没有区别；在内部，两者都表示为具有以下 MIME 类型之一的<a class="reference-link" href="Code.md">代码</a>笔记：
> 
> *   `text/markdown`
> *   `text/x-markdown`
> *   `text/x-gfm`（GitHub Flavored Markdown）

## 导入/导出

### 导入

默认情况下，导入单个 Markdown 文件时会自动将其转换为<a class="reference-link" href="Text.md">文本</a>笔记。要避免这种情况并将其作为 Markdown 笔记导入：

*   右键单击<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>并选择 _导入到笔记_。
*   正常选择文件。
*   取消勾选 _如果从元数据中无法确定，则将 HTML、Markdown 和 TXT 作为文本笔记导入_。

导入 Trilium ZIP 时，由于其中的元信息，会保留 Markdown 类型而不会转换为文本笔记。

### 导出

导出 Markdown 文件时，扩展名会保留，内容与源代码视图中相同（除了一些小例外，例如附件的处理）。

将 Markdown 文件导出为 ZIP 时，选择 HTML 或 Markdown 作为导出格式没有区别，因为这只会影响<a class="reference-link" href="Text.md">文本</a>笔记。

如果 Markdown 笔记包含附件，ZIP 导出会重写附件链接，将其替换为指向附件的相对路径。导入时，链接会被重写回来。

## 文本笔记与 Markdown 笔记之间的转换

<a class="reference-link" href="Text.md">文本</a>笔记可以转换为 Markdown 笔记，反之亦然。请参阅<a class="reference-link" href="Converting%20between%20note%20types.md">在笔记类型之间转换</a>。

## 同步滚动与块高亮

在编辑窗格中滚动时，预览窗格会尝试同步其位置，以便更轻松地查看预览。

此外，预览中与源代码视图中光标位置匹配的块会略微高亮显示。

目前同步仅单向进行，滚动预览不会同步编辑器的位置。

此功能目前无法禁用；如果滚动感觉分散注意力，可以考虑临时切换到编辑器模式，准备好后再切换到预览模式。

> [!NOTE]
> 此同步滚动功能基于块，但它是尽力提供的，因为我们底层的 Markdown 库本身不支持此功能，因此我们必须实现自己的算法。欢迎[报告问题](../Troubleshooting/Reporting%20issues.md)，但请始终提供示例 Markdown 文件以便能够重现。