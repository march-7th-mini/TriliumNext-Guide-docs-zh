# 笔记类型
Trilium 的核心功能之一是它支持多种类型的笔记，具体取决于需要。

## 通过笔记树创建不同类型的笔记

Trilium 中的默认笔记类型（例如创建新笔记时）是<a class="reference-link" href="Note%20Types/Text.md">文本</a>，因为它适用于一般用途。

要创建不同类型的笔记，请前往<a class="reference-link" href="Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>，右键单击要放置新笔记的现有笔记，然后选择：

*   _在此之后插入笔记_，将新笔记放在所选笔记的下方。
*   _插入子笔记_，将笔记作为所选笔记的子笔记插入。

较少创建的笔记类型，<a class="reference-link" href="Note%20Types/Saved%20Search.md">保存的搜索</a>、<a class="reference-link" href="Note%20Types/Render%20Note.md">渲染笔记</a>、<a class="reference-link" href="Note%20Types/Web%20View.md">网页视图</a>和<a class="reference-link" href="Note%20Types/Note%20Map.md">笔记地图</a>，位于 _更多_ 子菜单中。

![](Note%20Types_image.png)

## 通过添加链接或新建标签页创建不同类型的笔记

*   在<a class="reference-link" href="Note%20Types/Text.md">文本</a>笔记中添加[链接](Note%20Types/Text/Links.md)时，输入新笔记所需的标题并按 Enter。之后会询问笔记的类型。
*   同样，在创建新标签页时，输入所需的标题并按 Enter。

笔记类型从与笔记树相同的菜单中选择，包括其子菜单（代码语言、代码片段、集合以及较少创建的笔记类型）和搜索框：输入以缩小列表范围，然后按 <kbd>Enter</kbd> 创建第一个匹配项。直接按 <kbd>Enter</kbd> 会创建一个文本笔记。

## 更改笔记的类型

可以在笔记创建后通过<a class="reference-link" href="Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → _笔记类型_ 来更改笔记的类型。此功能也可用于编辑[笔记的源代码](Advanced%20Usage/Note%20source.md)。

> [!NOTE]
> 请注意，通常只有在笔记为空时才建议更改笔记类型

## 支持的笔记类型

Trilium 支持以下笔记类型：

| 笔记类型 | 描述 |
| --- | --- |
| <a class="reference-link" href="Note%20Types/Text.md">文本</a> | 默认的笔记类型，支持富文本格式、图片、警示框和从右到左的文本支持。 |
| <a class="reference-link" href="Note%20Types/Code.md">代码</a> | 使用等宽字体，可用于存储比文本笔记更大的代码块或纯文本，并具有更好的语法高亮。 |
| <a class="reference-link" href="Note%20Types/Saved%20Search.md">保存的搜索</a> | 存储关于搜索的信息（搜索文本、条件等）以供后续使用。例如，可用于快速筛选大量笔记。搜索可以轻松触发。 |
| <a class="reference-link" href="Note%20Types/Relation%20Map.md">关系图</a> | 允许轻松创建笔记及其之间的关系。主要用于关系型数据，例如家谱。 |
| <a class="reference-link" href="Note%20Types/Note%20Map.md">笔记地图</a> | 显示笔记之间的关系，无论是通过关系还是其层级结构。 |
| <a class="reference-link" href="Note%20Types/Render%20Note.md">渲染笔记</a> | 用于<a class="reference-link" href="Scripting.md">脚本</a>，它显示另一个笔记的 HTML 内容。这允许显示任何类型的内容，前提是有脚本在背后生成它。 |
| <a class="reference-link" href="Collections.md">集合</a> | 将笔记的子笔记显示为网格、列表，或更特殊的场景：日历。              <br>  <br>通常用于方便阅读短笔记。 |
| <a class="reference-link" href="Note%20Types/Mermaid%20Diagrams.md">Mermaid 图表</a> | 显示条形图、流程图、状态图等图表。需要一些技术知识，因为图表是用专门的格式编写的。 |
| <a class="reference-link" href="Note%20Types/Canvas.md">画布</a> | 用于图表和草图的白板，带有可编辑的形状、箭头和文本。使用与 [excalidraw.com](https://excalidraw.com) 相同的技术。 |
| <a class="reference-link" href="Note%20Types/Handwriting.md">手写</a> | 横线、网格或点线纸张页面，可用笔书写，具有压感墨水和手绘形状可转换为整洁形状的功能。 |
| <a class="reference-link" href="Note%20Types/Web%20View.md">网页视图</a> | 显示外部网页的内容，类似于浏览器。 |
| <a class="reference-link" href="Note%20Types/Mind%20Map.md">思维导图</a> | 通过将想法放置在层级布局中，便于头脑风暴。 |
| <a class="reference-link" href="Collections/Geo%20Map.md">地理地图</a> | 将笔记的子笔记显示为地理地图，一个用例是规划假期。它甚至对轨迹有基本支持。也可以从中创建笔记。 |
| <a class="reference-link" href="Note%20Types/File.md">文件</a> | 表示上传的文件，例如 PDF、图片、视频或音频文件。 |