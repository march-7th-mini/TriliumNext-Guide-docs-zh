# 笔记地图
<figure class="image image_resized" style="width:72.68%;"><img style="aspect-ratio:1311/1271;" src="Note Map_image.png" width="1311" height="1271"></figure>

笔记地图是一种笔记类型，用于显示同名功能的独立版本：<a class="reference-link" href="../Advanced%20Usage/Note%20Map%20(Link%20map%2C%20Tree%20map).md">笔记地图（链接图、树图）</a>。有关笔记地图如何工作及其显示内容的更多信息，请参阅该页面。

创建后，笔记地图以两种视图显示其根笔记：笔记之间的_链接_，以及其子树的_层级结构_。链接为子树内的链接，<span class="tn-icon bx bx-dots-vertical-rounded"></span> 菜单中的_范围_可将其更改为链接到根笔记的笔记。默认打开时显示子树内的链接。

## 根笔记

根笔记定义了图的起始点，关系和层级结构均由此派生。

有三种可能的根笔记：

*   默认根笔记是笔记地图的父笔记。
*   要改用当前[提升的笔记](../Basic%20Concepts%20and%20Features/Navigation/Note%20Hoisting.md)，请将 `mapRootNoteId` 标签设置为 `hoisted`。
*   要改用特定笔记，请将 `mapRootNoteId` 设置为所需笔记的<a class="reference-link" href="../Advanced%20Usage/Note%20ID.md">笔记 ID</a>。

## 自定义

笔记地图可通过以下<a class="reference-link" href="../Advanced%20Usage/Attributes/Labels.md">标签</a>进行自定义：

| 标签 | 描述 |
| --- | --- |
| `#mapIncludeRelation` | 要从笔记地图中包含的关系名称，以逗号分隔。 |
| `#mapExcludeRelation` | 要从笔记地图中排除的关系名称，以逗号分隔。 |
| `#mapType` | 绘制地图的视图：`rootLinks` 表示根笔记周围的链接，`link` 表示子树内的链接（默认），`tree` 表示层级结构。也可通过地图上方的按钮设置。 |
| `#mapDepth` | 链接视图从根笔记出发跟随链接的层数，从 `1` 到 `5`（默认为 `2`）。也可从地图本身设置，参见<a class="reference-link" href="../Advanced%20Usage/Note%20Map%20(Link%20map%2C%20Tree%20map).md">笔记地图（链接图、树图）</a>。 |
| `#mapShowAllNotes` | 无论包含多少笔记都绘制地图，而不是在超过 4,000 个时先询问。 |
| `#mapRootNoteId` | 地图根笔记的 ID，或 `hoisted`。更多信息请参阅上文的根笔记部分。 |