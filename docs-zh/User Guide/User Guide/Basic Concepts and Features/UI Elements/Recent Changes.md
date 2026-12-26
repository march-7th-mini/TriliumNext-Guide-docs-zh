# 最近更改
<figure class="image image-style-align-center image_resized" style="width:50%;"><img style="aspect-ratio:988/572;" src="Recent Changes_image.png" width="988" height="572"></figure>

## 访问最近更改

*   要查看所有文档的更改概览，请按 <a class="reference-link" href="Launch%20Bar.md">启动栏</a> 中的 <span class="tn-icon bx bx-history"></span> 按钮。
    *   如果存在[提升的笔记](../Navigation/Note%20Hoisting.md)或[工作区](../Navigation/Workspaces.md)，最近更改列表将仅限于提升的笔记或工作区的后代。
    *   右键单击或长按该按钮，会列出最多 15 个最近更改且未在标签页中打开的笔记。选择某个笔记会在新标签页中打开它。
*   要将最近更改列表限制为某个笔记及其后代，请在<a class="reference-link" href="Note%20Tree/Note%20tree%20contextual%20menu.md">笔记树上下文菜单</a> → 高级中查找相应选项。
*   右键单击或长按<a class="reference-link" href="Tabs.md">标签页</a>栏的 <span class="tn-icon bx bx-plus"></span> 按钮，会列出最近更改且未在标签页中打开的笔记。该菜单底部的_所有最近更改_会打开此对话框。

## 交互

*   已更改的笔记将按时间倒序显示（最新更新在前），并按天分组。
    *   要改为按月或按年分组，请按对话框右上角的 <span class="tn-icon bx bx-dots-horizontal-rounded"></span> 按钮，并在_分组依据_下选择_月_或_年_。Trilium 会记住所选的分组方式。
    *   当更改按月或按年分组时，每次更改的日期会连同时间一起显示。
*   会显示笔记的标题以及笔记路径。单击笔记标题或其所在行的任意其他位置，会关闭对话框并导航到该笔记。
*   已删除的笔记也会列在此处，显示其删除时间。按旁边的_取消删除_链接即可恢复它们。

## 折叠分组

为了快速找到某一天、某个月或某一年，列表可以只显示其分组的标题。

*   要折叠分组，请按住 <kbd>Ctrl</kbd> 并用鼠标滚轮向下滚动，或在触控板或触摸屏上捏合。
*   要再次展开分组，请单击某个标题。该分组的更改随后会显示在列表顶部。按住 <kbd>Ctrl</kbd> 向上滚动，或张开两根手指，也会展开分组。

## 键盘导航

*   按 <kbd>Tab</kbd> 会将焦点移入列表，然后依次遍历所选更改的链接。
*   <kbd>↑</kbd> 和 <kbd>↓</kbd> 选择上一条和下一条更改。<kbd>Page Up</kbd> 和 <kbd>Page Down</kbd> 按页移动，<kbd>Home</kbd> 和 <kbd>End</kbd> 选择第一条和最后一条更改。
*   按 <kbd>Enter</kbd> 会打开所选更改的笔记，效果与单击其所在行相同。
*   当分组处于折叠状态时，相同的按键会在标题之间移动，按 <kbd>Enter</kbd> 会展开所选标题处的分组。