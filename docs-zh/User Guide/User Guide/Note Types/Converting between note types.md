# 在笔记类型之间转换

笔记的类型可以转换为另一种：

*   <a class="reference-link" href="Text.md">文本</a>笔记转换为 <a class="reference-link" href="Markdown.md">Markdown</a> 笔记
*   Markdown 笔记转换为文本笔记
*   包含 Word、OpenDocument Text 或 RTF 文档的<a class="reference-link" href="File.md">文件</a>笔记转换为文本笔记
*   <a class="reference-link" href="Canvas.md">画布</a>笔记转换为<a class="reference-link" href="Handwriting.md">手写</a>笔记

转换之前会自动保存一个修订版本，因此如果转换产生了不理想的结果，你可以从中恢复原始版本或找回任何丢失的元素。阅读更多关于<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notes/Note%20Revisions.md">笔记修订</a>的内容。

## 转换单个笔记

### Markdown 转换为文本笔记

Markdown 笔记可以转换为文本笔记，格式保真度的损失可以忽略不计。

为此，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → _高级_，然后选择 _转换为文本笔记_。

### 文本笔记转换为 Markdown

> [!WARNING]
> 由于 Markdown 不支持文本笔记的所有功能，此转换在格式方面是有损的：某些格式可能会丢失，某些不支持的元素甚至可能被丢弃。强烈建议你在转换后检查内容，查看是否有任何信息可能已经丢失。

要将文本笔记转换为 Markdown，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → _高级_，然后选择 _转换为 Markdown 笔记_。

### 文档转换为文本笔记

包含 Word（`.docx`）、OpenDocument Text（`.odt`）或 RTF 文档的<a class="reference-link" href="File.md">文件</a>笔记可以转换为文本笔记，以便其内容可以在 Trilium 中编辑。为此，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a>并选择 _转换为文本笔记_。

转换会保留标题、段落及其对齐方式、粗体、斜体及其他文本格式、文本和高亮颜色、列表、链接、表格及其列宽、单元格颜色、边框、内边距、垂直对齐、行高和合并单元格、分页符，以及图片（图片会成为笔记的附件）。比文档正文更大或更小的文本会获得编辑器中最接近的字号（_极小_、_小_、_大_ 或 _特大_）。笔记标题中的扩展名会被移除。在 Word 文档中，Word 在表格单元格文本周围留下的空白会添加到单元格的内边距中，以便其行保持高度。文档的字体及其标题的颜色不会被保留，以便笔记像其他任何文本笔记一样遵循主题；要在导出笔记时恢复它们，请将原始文档用作其 Word 模板（参见<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Import%20%26%20Export.md">导入与导出</a>）。事先保存的修订版本包含原始文件，因此可以从<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notes/Note%20Revisions.md">笔记修订</a>中下载或恢复。

### 画布转换为手写

> [!WARNING]
> 画布上的手绘笔迹、文本和图片会被保留。形状、线条和箭头会变成无法再编辑的图片，而框架和嵌入的笔记会被移除。

用于手写的<a class="reference-link" href="Canvas.md">画布</a>笔记可以转换为<a class="reference-link" href="Handwriting.md">手写</a>笔记。为此，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a>并选择 _转换为手写笔记_。有关转换保留的内容，请参见<a class="reference-link" href="Handwriting.md">手写</a>。

## 转换多个笔记

文本笔记和 Markdown 笔记之间的转换也可以使用<a class="reference-link" href="../Advanced%20Usage/Bulk%20Actions.md">批量操作</a>对整个子树或一组多个笔记执行。