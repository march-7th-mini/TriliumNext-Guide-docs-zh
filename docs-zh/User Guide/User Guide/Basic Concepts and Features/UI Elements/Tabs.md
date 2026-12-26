# 标签页
<figure class="image image-style-align-center"><img style="aspect-ratio:1119/43;" src="Tabs_image.png" width="1119" height="43"></figure>

在 Trilium 中，标签页可以方便地在笔记之间切换。

## 布局

取决于<a class="reference-link" href="Vertical%20and%20horizontal%20layout.md">垂直与水平布局</a>：

*   对于垂直布局，标签页将放置在顶部，但位于<a class="reference-link" href="Note%20Tree.md">笔记树</a>的右侧。
*   对于水平布局，标签页将放置在顶部并占满整个宽度，位于[笔记树](Note%20Tree.md)上方，从而可以更舒适地显示更多标签页。

## 交互

*   要创建新标签页，请按最后一个标签页右侧的 <span class="tn-icon bx bx-plus"></span> 按钮。
*   右键单击或按住 <span class="tn-icon bx bx-plus"></span> 按钮会显示一个菜单，其中包含：
    *   _新建标签页_。
    *   如果存在任何<a class="reference-link" href="../Navigation/Workspaces.md">工作区</a>，则每个工作区对应一个条目，点击后会在新标签页中打开该工作区，并将其提升（hoist）到其中。
    *   _最近更改的笔记_：最多 15 条笔记，最近更改的排在最前，每条笔记的路径显示在右侧。已在标签页中打开的笔记不会列出，而在[提升的笔记](../Navigation/Note%20Hoisting.md)中只列出其后代笔记。选择一条笔记会在新标签页中打开它。
    *   _所有最近更改_，用于打开<a class="reference-link" href="Recent%20Changes.md">最近更改</a>对话框。
*   要关闭标签页，请按相应的 <span class="tn-icon bx bx-x"></span> 按钮。
*   右键单击标签页会显示其菜单，可用于固定、关闭或移动标签页。菜单末尾是 <span class="tn-icon bx bx-link"></span> _复制笔记链接_，它会复制该标签页中笔记的链接，该链接在其他应用程序中也可用（参见<a class="reference-link" href="../../Advanced%20Usage/App%20links.md">应用链接</a>）。
*   为了多任务处理，标签页可以与<a class="reference-link" href="Split%20View.md">分屏视图</a>一起使用。每个标签页可以包含一个或多个笔记，水平显示。
*   可以通过将标签页拖放到新位置来重新排序。
*   可以通过向上或向下拖动标签页，将现有标签页显示在新窗口中；新窗口会在鼠标光标下方打开，标签页位于指针下方。无法将标签页重新合并到另一个窗口中。

## 键盘交互

由于标签页是常用功能，因此可以使用多个键盘快捷键：

*   <kbd>Ctrl</kbd>+<kbd>T</kbd> 打开新标签页。
*   <kbd>Ctrl</kbd>+<kbd>W</kbd> 关闭当前标签页。
*   <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd> 重新打开上次关闭的标签页。
*   <kbd>Ctrl</kbd>+<kbd>Tab</kbd> 和 <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到下一个或上一个标签页。
*   <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Page Up</kbd> 和 <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Page Down</kbd> 将当前标签页向左或向右移动一个位置。固定的标签页保持在固定标签页之中，未固定的标签页保持在它们之后。
*   <kbd>Ctrl</kbd>+<kbd>1</kbd>、<kbd>Ctrl</kbd>+<kbd>2</kbd>，直到 <kbd>Ctrl</kbd>+<kbd>9</kbd>，用于激活第一个、第二个直到第九个标签页。
*   还有一个切换到最后一个标签页的快捷键，但默认未分配按键。

## 全屏

要以全屏显示 Trilium，请按 <kbd>F11</kbd> 或<a class="reference-link" href="Global%20menu.md">全局菜单</a>中的 <span class="tn-icon bx bx-expand-alt"></span> _全屏_ 按钮。在全屏状态下，标签栏会在<a class="reference-link" href="Right%20Sidebar.md">右侧边栏</a>切换按钮之前显示一个 <span class="tn-icon bx bx-exit-fullscreen"></span> _退出全屏_ 按钮；按下它可返回普通窗口。

## 后台标签页

当 Trilium 启动时，它会重新打开上次会话中的标签页。只有活动标签页会立即加载其笔记；其他每个标签页都会在你第一次切换到它时才加载其笔记。当打开许多标签页时（尤其是显示集合的标签页），这可以让启动保持快速。

这同样适用于在后台打开的标签页，例如通过中键单击或 <kbd>Ctrl</kbd>+单击链接打开的标签页。

## 移动端

<figure class="image image-style-align-right image_resized" style="width:34.12%;"><img style="aspect-ratio:1242/2688;" src="Tabs_IMG_1767.PNG" width="1242" height="2688"></figure>

<a class="reference-link" href="../../Installation%20%26%20Setup/Mobile%20Frontend.md">移动端前端</a>也支持标签页。

自 v0.102.0 起，通过按<a class="reference-link" href="Launch%20Bar.md">启动栏</a>中专用的标签页切换按钮来显示标签页。在此视图中，标签页以网格形式排列，并带有笔记内容的预览。在手机上，停留在笔记树上的标签页会改为显示它所在的文件夹，并高亮显示该标签页的笔记。只要启动栏的所有按钮都能容纳在屏幕上，在启动栏上向左或向右滑动就会直接切换到下一个或上一个标签页，页面会跟随手指移动，直到松开。

弹出窗口右上角的上下文菜单按钮可用于创建新标签页、重新打开上次关闭的标签页以及关闭所有标签页。

<a class="reference-link" href="Split%20View.md">分屏视图</a>也会在标签页切换器中有所体现，一个标签页中会显示两个标题。

> [!NOTE]
> v0.102.0 之前的版本也支持标签页，但它们直接显示在<a class="reference-link" href="Launch%20Bar.md">启动栏</a>上方。之所以决定采用更像移动端的标签页切换器，是因为原来的标签栏无法同时支持许多标签页，而新设计更符合移动应用程序处理标签页的方式。