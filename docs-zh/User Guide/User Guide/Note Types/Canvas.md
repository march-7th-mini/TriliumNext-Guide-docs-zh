# 画布
<figure class="image"><img style="aspect-ratio:1152/720;" src="Canvas_demo.webp" width="1152" height="720"></figure>

画布笔记是用于在无限画布上绘制图表和草图的白色画板，基于 Excalidraw 库构建。形状、箭头和文本在绘制后仍可编辑：附着在形状上的箭头会随形状移动而跟随，文本可以放置在形状内部。也可以使用鼠标、触控笔或手指进行手绘。

> [!TIP]
> 对于以手写为主的笔记，可以考虑使用 <a class="reference-link" href="Handwriting.md">手写</a> 笔记，它提供带横线的纸张页面，并在大量墨迹下仍保持流畅响应。

## 交互

*   可以从 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> 将笔记切换为[只读](../Basic%20Concepts%20and%20Features/Notes/Read-Only%20Notes.md)。

## 导出

在 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> 或 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a> 的上下文菜单中选择 _导出_，即可将画布下载为 _SVG_（矢量）或 _PNG_（栅格）格式（以浅色绘制在其背景上），或下载为其自身的 _画布_ 文件（`.excalidraw`）。未打开的画布将按其上次保存时的状态绘制。如需更多选项（例如深色或透明图片），请使用画布工具栏中 <span class="tn-icon bx bx-category"></span> _更多工具_ 菜单里的 _导出图片_。

## 画笔宽度

画笔以属性面板中所选 _描边宽度_ 的一半进行绘制，这适合手写。若要改为按完整宽度绘制，请在 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _其他_ 中关闭 _细画笔描边_。已绘制的笔画会保持其宽度。

## 嵌入笔记

自 v0.104.0 起，画布支持以类似于 <a class="reference-link" href="Text/Include%20Note.md">包含笔记</a> 功能用于 <a class="reference-link" href="Text.md">文本</a> 笔记的方式嵌入笔记。

要嵌入笔记：

*   从 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a> 中将项目拖到画布上。
*   手动操作：选择 _更多工具_ → _网页嵌入_ 并粘贴笔记的链接（例如 `root/MujWAc9fQ1nj`）。

在画布中嵌入笔记遵循与 <a class="reference-link" href="Text/Include%20Note.md">包含笔记</a> 相同的规则：某些笔记会渲染为图片（例如 <a class="reference-link" href="Mind%20Map.md">思维导图</a>），而某些则会完全交互式渲染，例如 <a class="reference-link" href="../Collections.md">集合</a>。

## 链接到笔记

1.  在 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a> 中右键单击要链接的笔记，然后选择 _高级 → 复制笔记路径到剪贴板_。
2.  在画布笔记中，右键单击某个元素并选择 _添加链接_（或按 <kbd>Ctrl</kbd>+<kbd>K</kbd>）。粘贴链接并按 <kbd>Enter</kbd>。
3.  元素右上角将出现一个 <span class="tn-icon bx bx-link-external"></span> 图标，点击后将导航到链接的笔记。

## 在文本笔记中绘图

若要在 <a class="reference-link" href="Text.md">文本</a> 笔记内部绘图而非使用独立笔记，请通过 <span class="tn-icon cke cke-plus"></span>_插入_ 菜单中的 <span class="tn-icon bx bx-chalkboard"></span>_绘图画布_ 插入绘图画布。参见 <a class="reference-link" href="Text/Include%20Note.md">包含笔记</a> 中的 _绘图画布_。