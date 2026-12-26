# 画布
<figure class="image"><img style="aspect-ratio:1152/720;" src="Canvas_demo.webp" width="1152" height="720"></figure>

画布笔记是用于在无限画布上绘制图表和草图的画板，基于 Excalidraw 库构建。形状、箭头和文本在绘制后仍可编辑：附着在形状上的箭头会随形状移动而跟随，文本也可以放置在形状内部。也可以使用鼠标、手写笔或手指进行手绘。

> [!TIP]
> 对于以手写为主的笔记，可以考虑使用<a class="reference-link" href="Handwriting.md">手写</a>笔记，它提供带横线的纸张页面，并且在大量墨迹的情况下仍能保持流畅。

## 交互

画布的控件悬浮在绘图之上，位置与<a class="reference-link" href="Handwriting.md">手写</a>笔记中相同：

*   顶部工具栏包含 <span class="tn-icon bx bx-lock-alt"></span> 锁定按钮（在每个形状绘制后保持所选工具），以及各种工具：手形、选择、形状、画笔、文本、橡皮擦和激光笔。每个工具的提示会显示其键盘快捷键。在较窄的画布中（例如手机上），形状、激光笔和锁定按钮会移入一个 _形状_ 菜单，其按钮显示当前正在使用的工具。
*   工具之后的 <span class="tn-icon bx bx-plus"></span> _插入_ 菜单可添加 _图片..._、_笔记..._（见下文 _嵌入笔记_）、_链接到笔记..._（见下文 _链接到笔记_）、框架、网页嵌入，或从 Mermaid 转换而来的图表。
*   工具栏末尾的 <span class="tn-icon bx bx-dots-vertical-rounded"></span> _更多操作_ 菜单可设置 _画布背景_，其中 _透明_ 会透过绘图显示笔记的背景，还有 _始终浅色_（见下文 _深色主题_）。它还包含 _转换为手写笔记..._（见<a class="reference-link" href="Handwriting.md">手写</a>）。
*   <span class="tn-icon bx bx-undo"></span> 撤销和 <span class="tn-icon bx bx-redo"></span> 重做按钮位于左下角。
*   缩放控件位于右下角：缩小、缩放级别（按下时重置缩放）、放大、<span class="tn-icon bx bx-target-lock"></span> 缩放以适应（将整个绘图纳入视图），以及 <span class="tn-icon bx bx-fullscreen"></span> 全屏。在手机上，请改用双指捏合缩放。它们之前的 _显示快捷键提示_ 按钮（在画布足够宽时显示）列出画布的键盘快捷键；<kbd>?</kbd> 打开 Excalidraw 自带的全部快捷键列表。
*   右上角的 <span class="tn-icon bx bx-library"></span> 库按钮打开形状库（见下文 _库_）。
*   <kbd>Ctrl</kbd>+<kbd>F</kbd> 或<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a>中的 _查找_ 会在侧边栏中打开画布搜索，用于查找绘图中的文本。
*   可以从<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a>切换笔记的[只读](../Basic%20Concepts%20and%20Features/Notes/Read-Only%20Notes.md)状态。只读画布仅显示缩放控件。

## 深色主题

在深色主题下，画布会以明暗颜色互换的方式显示绘图，使以深色墨迹绘制的图表保持可读。若要让绘图保持其绘制时的颜色，请在工具栏的 <span class="tn-icon bx bx-dots-vertical-rounded"></span> _更多操作_ 菜单或<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a>中开启 _始终浅色_。它会设置 `#alwaysLight` 标签，因此也可以被某个笔记下的所有画布继承。添加到绘图中的图片在深色主题下保持其颜色，但在 _始终浅色_ 开启时会显示为变暗。

新画布是透明的，会显示笔记的背景。较旧的画布通常具有白色背景，深色主题会将其显示为黑色；在 _画布背景_ 中选择 _透明_ 即可透过它显示笔记。

## 导出

在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a>或<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>的上下文菜单中选择 _导出_，可将画布下载为 _SVG_（矢量）或 _PNG_（栅格），以其背景上的浅色绘制，或下载为其自身的 _画布_ 文件（`.excalidraw`）。未打开的画布按其上次保存的状态绘制。如需更多选项（例如深色或透明图片或其缩放比例），请在画布打开时于笔记菜单中选择 _导出_ → _图片…_；对于文本笔记内的绘图，请使用其工具栏 <span class="tn-icon bx bx-dots-vertical-rounded"></span> _更多操作_ 菜单中的 _导出图片_。

## 画笔宽度

画笔以属性面板中所选 _描边宽度_ 的一半进行绘制，这适合手写。若要改为按完整宽度绘制，请在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _其他_ 中关闭 _细画笔描边_。已绘制的笔画会保持其宽度。

## 库

库保存可复用的形状和绘图，并与画布一同保存。要将形状添加到库中，请选中它们，右键单击并选择 _添加到库_。要放置项目，请使用 <span class="tn-icon bx bx-library"></span> 按钮打开库，然后将项目拖到画布上。

要添加由 Excalidraw 社区发布的库，请在库中按下 _浏览库_。Trilium 会列出 [libraries.excalidraw.com](https://libraries.excalidraw.com) 的库，包括预览、作者、下载次数以及创建和更新日期。按名称、描述或作者搜索，然后按下 _添加_ 将库放入画布。该列表需要连接到 libraries.excalidraw.com。

## 嵌入笔记

自 v0.104.0 起，画布支持以类似于<a class="reference-link" href="Text.md">文本</a>笔记的<a class="reference-link" href="Text/Include%20Note.md">包含笔记</a>功能的方式嵌入笔记。

要嵌入笔记：

*   从<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>中，将项目拖到画布上。一起拖动的多个笔记会堆叠在放置点周围。
*   从工具栏中选择 <span class="tn-icon bx bx-plus"></span> _插入_ → _笔记..._ 并查找笔记，它会出现在视图中央。

在画布中嵌入笔记遵循与<a class="reference-link" href="Text/Include%20Note.md">包含笔记</a>相同的规则：某些笔记会渲染为图片（例如<a class="reference-link" href="Mind%20Map.md">思维导图</a>），而某些则会完全交互式渲染，例如<a class="reference-link" href="../Collections.md">集合</a>。

图片笔记或图片的文件笔记会改为变成绘图中的图片，并链接到该笔记。与嵌入笔记不同，它会显示在导出的图片、打印件和共享页面中，并且可以裁剪和翻转。该图片是一份副本：之后对图片笔记的更改不会传到画布中。

## 链接到笔记

要链接到笔记，请在工具栏中选择 <span class="tn-icon bx bx-plus"></span> _插入_ → _链接到笔记..._ 并查找笔记：

*   选中形状时，形状会链接到该笔记。
*   未选中任何内容时，笔记的标题会作为链接到它的文本添加到视图中央。之后重命名笔记不会更改该文本，但链接仍然有效。

链接元素右上角会出现一个 <span class="tn-icon bx bx-link-external"></span> 图标，点击时会打开该笔记。若要不通过对话框链接到笔记，请右键单击元素，选择 _添加链接_（或按 <kbd>Ctrl</kbd>+<kbd>K</kbd>），然后粘贴笔记的路径，该路径可通过<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>上下文菜单中的 _高级_ → _复制笔记路径_ 复制。

## 在文本笔记中绘图

若要在<a class="reference-link" href="Text.md">文本</a>笔记内绘图而不是使用单独的笔记，请在 <span class="tn-icon cke cke-plus"></span>_插入_ 菜单中使用 <span class="tn-icon bx bx-chalkboard"></span>_绘图画布_ 插入绘图画布。参见<a class="reference-link" href="Text/Include%20Note.md">包含笔记</a>中的 _绘图画布_。