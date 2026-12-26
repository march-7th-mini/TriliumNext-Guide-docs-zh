# 锚点
> [!NOTE]
> 此功能过去称为*书签*（因为这是我们使用的编辑器中的官方名称），但为了避免与<a class="reference-link" href="../../Basic%20Concepts%20and%20Features/Navigation/Bookmarks.md">书签</a>这一概念冲突，我们将其重命名为*锚点*。

锚点允许创建指向笔记特定部分的[链接](Links.md)，例如引用笔记中的某个特定标题或章节。

此功能在 TriliumNext v0.94.0 中引入，并在 v0.103.0 中得到增强，以支持跨笔记链接。

## 交互

*   创建锚点：
    *   将光标放置在要放置锚点的所需位置。
    *   在<a class="reference-link" href="Formatting%20toolbar.md">格式工具栏</a>中查找 <span class="tn-icon bx bx-plus"></span> 按钮，然后按 <span class="tn-icon cke cke-bookmark"></span> 按钮。
    *   或者，使用<a class="reference-link" href="Slash%20Commands.md">斜杠命令</a>并查找*锚点*。
*   在同一笔记中放置指向锚点的链接：
    *   将光标放置在链接的所需位置，或选择要转换为链接的文本。
    *   按 <kbd>Ctrl</kbd>+<kbd>K</kbd> 或<a class="reference-link" href="Formatting%20toolbar.md">格式工具栏</a>中的 <span class="tn-icon cke cke-link"></span> 按钮，然后在[_添加链接_对话框](Links.md)顶部选择*标题 / 锚点*。或者，在<a class="reference-link" href="Slash%20Commands.md">斜杠命令</a>中选择*链接到标题或锚点*，这会在该页面打开对话框。
    *   在*锚点*下，点击所需的锚点以勾选它。可选地，输入*链接标题*；如果没有，链接将显示锚点的名称。
    *   按 <kbd>Enter</kbd> 或*插入链接*以确认。
*   点击指向同一笔记锚点的链接会滚动到该锚点，并短暂高亮包含它的块，这在只读笔记和共享页面中均有效。在编辑时，点击链接会显示其弹出窗口，其中的*跳转到锚点*按钮执行相同操作，<kbd>Ctrl</kbd>+点击和双击也是如此。
*   要更改指向锚点的链接，将光标置于其中并按 <kbd>Ctrl</kbd>+<kbd>K</kbd>。自 v0.107.0 起，*编辑链接*对话框会在*标题 / 锚点*上打开，并勾选已链接的锚点。

> [!TIP]
> 要链接到同一笔记的标题，无需锚点：在同一对话框的*标题*下选择该标题即可。详情请参阅[链接到标题](Block%20references.md)。

## 跨笔记链接

Trilium v0.103.0 引入了跨笔记锚点，这使得可以创建指向该文档中特定锚点的<a class="reference-link" href="Links/Internal%20(reference)%20links.md">内部（引用）链接</a>。

### 与旧版本文档的兼容性

对于在 Trilium v0.103.0 之前创建的笔记，你可能会注意到锚点可能无法被识别。此限制是有意为之，以避免重新处理所有笔记来查找锚点。

要解决此问题，只需前往该笔记并进行任何更改（例如插入一个空格），这将触发链接的重新计算。

### 通过_添加链接_对话框链接到锚点

1.  使用上述相同流程在目标笔记中创建锚点。
2.  在另一个笔记中，按 <kbd>Ctrl</kbd>+<kbd>L</kbd> 插入内部链接。选择包含锚点的目标笔记。
3.  目标笔记的标题和锚点列在*链接标题*下方。在*链接到锚点*下，点击所需的锚点以勾选它。
4.  正常添加链接。

点击指向锚点的引用链接将自动滚动到所需部分。

### 通过 `@` 菜单链接到锚点

自 v0.108.0 起，在文本中输入 `@` 并选择目标笔记。然后输入锚点名称的一部分并按 <kbd>Enter</kbd>，或在*链接到锚点*下选择锚点。请参阅[就地链接](Links/Internal%20\(reference\)%20links.md)。

### 通过书签工具栏链接到锚点

1.  使用上述相同流程在目标笔记中创建锚点。
2.  点击锚点以显示锚点的浮动工具栏。
3.  点击 <span class="tn-icon cke cke-trilium-copy"></span> _复制锚点引用链接_按钮。
4.  前往要插入链接的笔记并按 <kbd>Ctrl</kbd>+<kbd>V</kbd>。

复制的链接在粘贴到其他应用程序中时也可用，它会在锚点处打开笔记（请参阅<a class="reference-link" href="../../Advanced%20Usage/App%20links.md">应用链接</a>）。

> [!NOTE]
> 仅使用此方法在两个文档之间插入<a class="reference-link" href="Links/Internal%20(reference)%20links.md">内部（引用）链接</a>。要链接到同一笔记上的锚点，请改用_添加链接_对话框（<kbd>Ctrl</kbd>+<kbd>K</kbd>）并在其顶部选择*标题 / 锚点*。