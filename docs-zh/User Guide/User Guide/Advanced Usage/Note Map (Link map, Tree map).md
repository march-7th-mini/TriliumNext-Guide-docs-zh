# 笔记地图（链接图、树状图）
笔记地图是笔记之间连接关系的可视化展示。这提供了对笔记结构（“网络”）的洞察。

笔记地图以两种视图展示一个笔记（即其根节点）：

*   **链接** 展示笔记之间的内部链接和关系。默认情况下，这些是与根笔记相互链接的笔记，最多可达选定的链接距离。它也可以改为展示根笔记子树内笔记之间的链接。
*   **层级** 展示根笔记下的笔记树。

## 访问笔记地图

笔记地图有多种形式：

*   当前笔记的链接图可在 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Right%20Sidebar.md">右侧边栏</a> 的 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Right%20Sidebar/Connections%20tab.md">连接选项卡</a> 中的 _链接图_ 部分找到。
    *   当前笔记的笔记地图（包含两种视图）可通过该部分的展开按钮，或通过 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → _笔记地图_ 在弹出窗口中打开。
*   要在全屏中显示笔记地图，有一个同名的[专用笔记类型](../Note%20Types/Note%20Map.md)。
*   要查看全局笔记地图（知识库根笔记的笔记地图，或[提升](../Basic%20Concepts%20and%20Features/Navigation/Note%20Hoisting.md)笔记的笔记地图），<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Launch%20Bar.md">启动栏</a> 中有一个专用的 _全局笔记地图_ 按钮。

## 术语和结构

*   每个笔记在图中表示为一个 _节点_，标题显示在其下方。
    *   当地图缩小时，仍可通过将鼠标悬停在节点上查看标题。
    *   笔记的[图标和颜色](../Basic%20Concepts%20and%20Features/Notes/Note%20Icons%20%26%20Colors.md)会被保留。
*   根节点是展示关系和层级结构的参考点。它绘制得比其他节点更大，使用主题的强调色，标题加粗。具有自身颜色的根笔记会保留其颜色，并在其周围显示一个强调色的圆环。
    *   在 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Right%20Sidebar.md">右侧边栏</a> 和笔记菜单的弹出窗口中，根节点是当前笔记。
    *   使用专用的 <a class="reference-link" href="../Note%20Types/Note%20Map.md">笔记地图</a> 笔记时，根笔记可以是父笔记、当前[提升](../Basic%20Concepts%20and%20Features/Navigation/Note%20Hoisting.md)的笔记或特定笔记。更多信息请参阅笔记类型文档。

## 交互

*   节点可以拖动，但释放后会回到原始位置。
    *   要让笔记保持在拖动后的位置，请按 _固定节点_ 按钮。笔记的位置不会被保存，因此导航到另一个笔记或重启应用程序后会恢复正常。
*   包含 500 个或更多笔记的地图会在显示前进行排列，期间显示进度，而不是在屏幕上逐渐稳定。在这样的地图中，拖动的节点会停留在释放的位置，其他节点不会移动为其腾出空间。
*   要查看地图绘制的流畅程度（例如在报告感觉缓慢之前），请按地图左上角的 <span class="tn-icon bx bx-dots-vertical-rounded"></span> 按钮并开启 _技术信息_。右上角的面板随后会每秒两次显示页面绘制的帧率和最慢帧的时间、绘制地图所需的时间、其中的笔记和关系数量、缩放比例以及绘制表面的尺寸。该信息会一直显示直到应用程序重新加载，在 <a class="reference-link" href="../Note%20Types/Handwriting.md">手写</a> 笔记中也会显示。
*   将鼠标悬停在节点上时，相邻的关系和节点会高亮显示。
*   节点之间的距离可通过左下角的滑块调整。同样，此值不会被保存。
*   要缩放，请使用鼠标滚轮、在触摸屏上捏合，或按右下角的 <span class="tn-icon bx bx-plus-circle"></span> 和 <span class="tn-icon bx bx-minus-circle"></span> 按钮。
    *   要将整个地图重新纳入视野，请按它们旁边的 <span class="tn-icon bx bx-scan"></span> _适应视图_ 按钮。
    *   缩放按钮在移动端不显示，移动端通过捏合缩放。_适应视图_ 按钮始终显示。
*   超过 4,000 个笔记的地图可能会使应用程序变慢，因此地图在绘制前会询问。地图上方的按钮仍然可用，因此可以先将地图缩小范围，例如使用较低的 _深度_ 或另一种视图。
    *   要绘制一次，请按 _显示地图_。导航到另一个笔记或更改地图后，询问会再次出现。
    *   要始终绘制此笔记的地图，请按 _始终显示_，这会在笔记上设置 `#mapShowAllNotes` 标签。该按钮在只读笔记上不显示。
    *   也可以通过地图左上角 <span class="tn-icon bx bx-dots-vertical-rounded"></span> 菜单中的 _笔记限制_ 开关关闭或重新开启该限制。在只读笔记上，该开关仅在导航到另一个笔记之前有效。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notes/Archived%20Notes.md">存档笔记</a> 通常会被笔记地图忽略以减少杂乱。有一个例外：如果根笔记也是已归档的，那么所有已归档的笔记也会显示。

## 视图

地图左上角的按钮可在两种视图之间切换：

*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Right%20Sidebar.md">右侧边栏</a> 始终显示与当前笔记直接链接的笔记的链接。
*   弹出窗口打开时显示当前笔记周围笔记的链接，并保持您选择的视图，直到您导航到另一个笔记。
*   <a class="reference-link" href="../Note%20Types/Note%20Map.md">笔记地图</a> 笔记和全局笔记地图打开时显示子树内的链接。您选择的视图会保存在笔记的 `#mapType` 标签中（`rootLinks` 表示根节点周围的链接，`link` 表示子树内的链接，`tree` 表示层级结构）；在只读笔记上，仅在导航到另一个笔记之前有效。

### 链接

<span class="tn-icon bx bx-network-chart"></span> _链接_ 视图绘制通过 <a class="reference-link" href="../Note%20Types/Text/Links/Internal%20(reference)%20links.md">内部（引用）链接</a> 和 <a class="reference-link" href="Attributes/Relations.md">关系</a> 连接的笔记。包含哪些笔记在地图左上角 <span class="tn-icon bx bx-dots-vertical-rounded"></span> 菜单的 _范围_ 下设置：根笔记周围的 _链接笔记_（最多可达选定的 _深度_），或其 _子树_ 的笔记。

#### 根笔记周围的笔记

<img src="Note Map (Link map, Tree map)_image.png" width="1425" height="1093">

这展示了根笔记以及通过 <a class="reference-link" href="../Note%20Types/Text/Links/Internal%20(reference)%20links.md">内部（引用）链接</a> 和 <a class="reference-link" href="Attributes/Relations.md">关系</a> 与其连接的笔记，无论方向如何：它链接到的笔记以及链接到它的笔记。它在笔记树中的位置不起作用，因此子笔记只有在被链接时才会显示。其他笔记应用程序将此视图称为局部图。

地图跟随链接最多距离根笔记两个链接（侧边栏中为一个链接）。在链接众多的知识库中，几跳就可以到达大多数笔记，因此可以调整地图跟随的链接数量：

*   要更改它，请按地图左上角的 <span class="tn-icon bx bx-dots-vertical-rounded"></span> 按钮并在 _深度_ 下选择一个值（针对 _链接笔记_ 范围显示）：_直接链接_ 表示一个链接距离的笔记，或 _最多 2 个链接距离_ 到 _最多 5 个链接距离_。在侧边栏中，请先展开地图。
*   该值保存在地图所属笔记的 `#mapDepth` 标签中（侧边栏和弹出窗口为当前笔记，否则为 <a class="reference-link" href="../Note%20Types/Note%20Map.md">笔记地图</a> 笔记本身），因此下次地图会以相同方式绘制。在只读笔记上，该值仅在导航到另一个笔记之前有效。
*   在静态 HTML 导出中，链接图保持导出时的深度，因此不显示 _范围_ 和 _深度_ 设置。

#### 子树内的笔记

在 _范围_ 下选择 _子树_ 会显示根笔记子树中的笔记以及它们之间的 <a class="reference-link" href="../Note%20Types/Text/Links/Internal%20(reference)%20links.md">内部（引用）链接</a> 和 <a class="reference-link" href="Attributes/Relations.md">关系</a>。子树外的笔记不会显示，即使子树中的笔记链接到它们，而没有任何链接的笔记会显示为一团未连接的点。

### 层级

<span class="tn-icon bx bx-sitemap"></span> _层级_ 视图展示根笔记子树的层级结构：

<figure class="image"><img style="aspect-ratio:1420/1490;" src="1_Note Map (Link map, Tree map)_image.png" width="1420" height="1490"></figure>

## 另请参阅

*   除了可从任何笔记访问的笔记地图功能外，还可以创建一个专用笔记来全屏显示关系。更多信息请参阅 <a class="reference-link" href="../Note%20Types/Note%20Map.md">笔记地图</a>。
*   <a class="reference-link" href="../Note%20Types/Relation%20Map.md">关系图</a> 是一个类似的概念，但有一些区别：
    *   笔记地图是自动生成的，而关系图必须手动创建
    *   关系图是一种笔记类型，而链接图只是虚拟可视化