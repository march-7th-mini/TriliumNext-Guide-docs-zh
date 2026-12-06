# 导入与导出

要导入笔记：

*   最简单的导入方式是直接将文件或压缩包拖放到<a class="reference-link" href="UI%20Elements/Note%20Tree.md">笔记树</a>中。
    *   这会自动检测某些格式，例如 <a class="reference-link" href="Import%20%26%20Export/Importing%20data%20from%20other%20applications/Obsidian.md">Obsidian</a>。
    *   _安全导入_ 会自动开启，以防止意外运行外来脚本。
*   要配置导入，有一个专用对话框，可从<a class="reference-link" href="UI%20Elements/Note%20Tree.md">笔记树</a> → _导入到笔记_ 或<a class="reference-link" href="UI%20Elements/Note%20menu.md">笔记菜单</a> → _导入到笔记_ 访问。
    *   此功能允许为其他应用（如 <a class="reference-link" href="Import%20%26%20Export/Importing%20data%20from%20other%20applications/Obsidian.md">Obsidian</a> 或 <a class="reference-link" href="Import%20%26%20Export/Importing%20data%20from%20other%20applications/Microsoft%20OneNote.md">Microsoft OneNote</a>）提供专用的导入器。
    *   _安全导入_ 以及其他选项可从底部的折叠 _选项_ 区域进行配置。

要导出笔记，请在<a class="reference-link" href="UI%20Elements/Note%20Tree.md">笔记树</a>中右键单击该笔记并选择 _导出_，或在<a class="reference-link" href="UI%20Elements/Note%20menu.md">笔记菜单</a>中选择 _导出_。选择格式后导出即开始。对于有子笔记的笔记，子菜单会在两个标题下列出格式：

*   _此笔记及子笔记_ 导出该笔记及其整个子树，格式为 _文本为 HTML_、_文本为 Markdown_、_静态网站_ 或 _OPML 大纲_。除 OPML 大纲是单个文件外，其余均为 ZIP 压缩包。
*   _仅此笔记_ 仅导出该笔记，为单个文件（_文本为 HTML_ 或 _文本为 Markdown_），或对于文本笔记为 _Word_。

对于没有子笔记的笔记，子菜单仅列出 _仅此笔记_ 的格式，不带标题。

<a class="reference-link" href="../Note%20Types/File.md">文件</a>或图片笔记有 _下载_ 项而非 _导出_，它会按上传时的原样保存文件；若有子笔记，则位于 _仅此笔记_ 下。<a class="reference-link" href="../Note%20Types/Code.md">代码</a>笔记按原样保存而非转换，因此它没有 _仅此笔记_ 的格式，而是有一个 _下载_ 项，显示所保存文件的扩展名，例如 Python 的 `.py`。有子笔记的代码笔记则具有通常的 _导出_ 子菜单，其文件位于 _仅此笔记_ 下，以语言命名（如 _Python_）。桌面端的代码笔记也是如此，还可另存为 PDF：其文件和 _PDF…_ 位于 _导出_ 下。

集合（见<a class="reference-link" href="../Collections.md">集合</a>）、<a class="reference-link" href="../Note%20Types/Note%20Map.md">笔记地图</a>、<a class="reference-link" href="../Note%20Types/Render%20Note.md">渲染笔记</a>或<a class="reference-link" href="../Note%20Types/Web%20View.md">网页视图</a>显示其他笔记、脚本输出或网页，自身没有内容，因此 _仅此笔记_ 下没有格式。没有子笔记时其 _导出_ 项被禁用，有子笔记时 _导出_ 仅列出 _此笔记及子笔记_ 的格式。在桌面端，可打印的渲染笔记或集合（如演示文稿、列表或表格）则具有 _导出为 PDF…_，或有子笔记时位于 _仅此笔记_ 下的 _PDF…_。

<a class="reference-link" href="../Note%20Types/Saved%20Search.md">保存的搜索</a>的 _导出_ 项被禁用，因为搜索保存在其属性中，其下列出的笔记是搜索结果而非子笔记。仍可从<a class="reference-link" href="UI%20Elements/Note%20menu.md">笔记菜单</a>的打印项打印或另存为 PDF。

## 支持的格式

Trilium 原生支持以下格式的导入和导出。

*   HTML：
    *   这是 Trilium 使用的主要格式，其中标准标签用于表示基本格式和布局（例如 `<strong>`、`<table>`、`<pre>`）。
    *   请注意 HTML 并非标准化格式，因此某些更特定的功能（如警示框或<a class="reference-link" href="../Note%20Types/Text/Links/Internal%20(reference)%20links.md">内部（引用）链接</a>）可能不被其他应用支持。
    *   笔记也可导出为[可用于网页发布的静态 HTML](../Advanced%20Usage/Sharing/Exporting%20static%20HTML%20for%20web%20publishing.md)。
*   <a class="reference-link" href="Import%20%26%20Export/Markdown.md">Markdown</a>
    *   大部分格式得以保留，见<a class="reference-link" href="Import%20%26%20Export/Markdown/Supported%20syntax.md">支持的语法</a>。
*   OPML（大纲交换格式）
    *   同时支持用于纯文本的 OPML v1.0 和支持 HTML 的 v2.0。

单个<a class="reference-link" href="../Note%20Types/Text.md">文本</a>笔记也可导出为 Word 文档（`.docx`）：选择 _导出_ 然后 _Word_，对于有子笔记的笔记它位于 _仅此笔记_ 下。文档保留文本颜色、高亮、字体大小、标题、列表、链接、图片、分页符以及带单元格颜色、边框和列宽的表格，因此在 Microsoft Word、Google Docs 或 LibreOffice 中看起来相同。正文使用 Calibri 11pt 及 Word 通常的段落间距，标题为粗体。指向其他笔记的链接变为纯文本，图表和嵌入笔记会被省略。导入的 Word 文档会成为<a class="reference-link" href="../Note%20Types/File.md">文件</a>笔记，<a class="reference-link" href="UI%20Elements/Note%20menu.md">笔记菜单</a>可将其转换为文本笔记：见<a class="reference-link" href="../Note%20Types/Converting%20between%20note%20types.md">在笔记类型之间转换</a>。

> [!NOTE]
> Word 文档导出目前被视为测试版，正如其在 _导出_ 子菜单中的徽章所示。其输出和 Word 模板在稳定之前可能会发生变化。

要导出为现有 Word 文档的格式（例如贵公司使用的表单），请将该文档导入为<a class="reference-link" href="../Note%20Types/File.md">文件</a>笔记，并将 `~docxTemplate` [关系](../Advanced%20Usage/Attributes/Relations.md)指向它。导出的笔记随后替换该文档的正文，并从其中获取其他所有内容：其字体和标题样式、页眉和页脚、页面大小和边距以及嵌入字体。编辑器的字体大小从模板的正文文本测量。使该关系可继承，或将其放在[模板](../Advanced%20Usage/Templates.md)上，以便子树中的每个笔记都以相同方式导出。模板正文中的任何内容都会被省略，仅使用其最后一节的页面设置。

要保留模板正文的一部分（如封面页或签名块），请在笔记应出现的位置单独一行输入 `{{content}}`。笔记随后仅替换该行，正文的其余部分保持不变。整行会被替换，因此其上的任何其他文本都会丢失。笔记的文本采用该行的样式和格式（如其字体和大小），编辑器的字体大小从中测量；标题保留模板的标题样式。

要从其他应用（如 OneNote、Notion 等）导入，见<a class="reference-link" href="Import%20%26%20Export/Importing%20data%20from%20other%20applications.md">从其他应用导入数据</a>。

## 最大导入大小

v0.104.0 之前的版本有 250 MiB 的上传限制，可通过 `TRILIUM_NO_UPLOAD_LIMIT` 环境变量绕过；在 v0.104.0 中此限制已被移除。

尽管如此，**单个项目**（无论是<a class="reference-link" href="../Note%20Types/File.md">文件</a>、<a class="reference-link" href="Notes/Attachments.md">附件</a>还是<a class="reference-link" href="../Note%20Types/Text.md">文本</a>笔记）的最大大小仍有限制。该限制约为 374 MiB，由<a class="reference-link" href="../Installation%20%26%20Setup/Synchronization.md">同步</a>协议决定。尝试导入如此大的文件将被拒绝。

在大型导入或导出期间，内存消耗可能会激增，但会保持在 2 GB 左右。已用约 21k 笔记的 2.4 GB 数据库测试。

> [!IMPORTANT]
> 对于<a class="reference-link" href="../Installation%20%26%20Setup/Desktop%20Installation.md">桌面安装</a>，有两种不同的导入机制：
> 
> *   从<a class="reference-link" href="UI%20Elements/Note%20Tree.md">笔记树</a>进行的快速导入。
> *   导入对话框（通过右键单击笔记树 → _导入到笔记_ 或从<a class="reference-link" href="UI%20Elements/Note%20menu.md">笔记菜单</a>）。
> 
> 处理大文件（数 GB）时，优先使用导入对话框，因为它有特殊机制确保直接从磁盘读取文件而非再次上传。

## 导出根笔记

根笔记是最顶层的笔记。导出它的行为与其他笔记相同：在<a class="reference-link" href="UI%20Elements/Note%20Tree.md">笔记树</a>中右键单击它并选择 _导出_。

从 v0.104.0 开始，导入根笔记时，它将作为现有根笔记的子笔记导入。此行为确保导入不会更改或覆盖现有笔记。

你可以使用树的<a class="reference-link" href="UI%20Elements/Note%20Tree/Multiple%20selection.md">多选</a>轻松将笔记移动到根上，并删除多余的根笔记。

<table>
    <thead>
        <tr>
            <th scope="col">之前</th>
            <th scope="col">之后</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><ul><li>root<ul><li>one</li><li>two</li></ul></li></ul></td>
            <td><ul><li>root (existing)<ul><li>root (from import)<ul><li>one</li><li>two</li></ul></li></ul></li></ul></td>
        </tr>
    </tbody>
</table>

> [!TIP]
> 与其导出完整 ZIP（包括根笔记），不如考虑使用[备份](../Installation%20%26%20Setup/Backup.md)。备份始终包含整个结构，以及 ZIP 导出所没有的附加信息：保留笔记 ID、包含选项/令牌，并更好地处理<a class="reference-link" href="Notes/Protected%20Notes.md">受保护的笔记</a>。

## 导出用户指南

应用内用户指南可像任何其他笔记一样导出：在<a class="reference-link" href="UI%20Elements/Note%20Tree.md">笔记树</a>中右键单击其某个页面或章节并选择 _导出_，或使用<a class="reference-link" href="UI%20Elements/Note%20menu.md">笔记菜单</a> → _导出_。

*   使用 _此笔记及子笔记_ 导出章节时，会将每个页面的图片和文件写为其附件。导入该压缩包会创建一个可编辑的普通副本，其图片和页面之间的链接均可正常工作。
*   使用 _仅此笔记_ 导出单个页面时，会将其图片嵌入导出的文件中。