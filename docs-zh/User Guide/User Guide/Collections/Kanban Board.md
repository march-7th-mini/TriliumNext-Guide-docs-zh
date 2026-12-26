# 看板

<figure class="image"><img style="aspect-ratio:1152/720;" src="Kanban Board_demo.webp" width="1152" height="720"></figure>

看板视图让你可以将子笔记作为卡片排列在[看板](https://en.wikipedia.org/wiki/Kanban_board)上。

如果你想按到期时间而不是按状态查看任务，请使用<a class="reference-link" href="Task%20List.md">任务列表</a>。

## 创建看板

在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>中右键单击现有笔记，选择*插入子笔记* → *集合* → *看板*。

## 工作原理

首次创建*看板*类型的集合时，会创建几个子笔记，每个子笔记都设置了 `#status` 标签。然后，看板会根据每个笔记的状态属性值对其进行分组。

笔记会递归显示，因此即使是孙笔记及更深层嵌套的笔记也会显示。但是，与<a class="reference-link" href="Table.md">表格</a>不同，笔记不会以层级结构显示。

要限制看板的查看深度，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → *看板属性*，设置*最大嵌套深度*（位于*包含的笔记*部分下），或者在看板笔记上应用 `#maxNestingDepth` 标签：`0` 仅显示子笔记，`1` 还会显示其子笔记，依此类推。如果不设置值，则显示所有层级。

## 使用列

### 创建列

你可以通过按最后一列之后的 <span class="tn-icon bx bx-plus"></span>_添加列*按钮来创建新列。

输入新名称（不能与其他列重名），可选地通过按文本框开头的圆圈选择图标，然后按 (+) 按钮或 <kbd>Enter</kbd>。单击或点击文本框外部，或按 <kbd>Esc</kbd> 将其关闭。

也可以通过上下文菜单添加列：

*   要在看板末尾添加列，请右键单击看板的空白区域，然后选择 <span class="tn-icon bx bx-columns"></span>_添加新列*。
*   要在现有列旁边添加列，请打开其列菜单，然后选择 <span class="tn-icon bx bx-columns"></span>_添加新列* → *之前*（<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Enter</kbd>）或*之后*（<kbd>Ctrl</kbd>+<kbd>Enter</kbd>）。

看板设置完成后，可以隐藏*添加列*按钮。为此，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → *看板属性*，关闭*显示"添加列"按钮*（位于*常规*部分下），或者在看板笔记上应用 `#board:hideAddColumn` 标签。仍然可以通过上述上下文菜单添加列。

### 重新排列列

列的顺序可以随时更改。有以下几种方法：

*   **使用触摸或鼠标：** 触摸并按住列标题，或用鼠标单击并按住它。将列向左或向右拖动，直到到达所需位置，然后松开。
*   **使用键盘：** 当键盘焦点位于列内任意位置时，可以使用以下组合键。如果列标题本身获得焦点，可以省略 <kbd>Alt</kbd>：
    *   <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Right</kbd>：将列向右移动。
    *   <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Left</kbd>：将列向左移动。
    *   <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Home</kbd>：将其设为第一列。
    *   <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>End</kbd>：将其设为最后一列。
*   *使用列菜单：* 打开列菜单，使用 <span class="tn-icon bx bx-horizontal-left"></span> *移动列*子菜单。

### 重命名列和重新着色列

要更改列的名称，请打开列菜单并选择 <span class="tn-icon bx bx-edit-alt"></span> *重命名列*，或在选中列标题时按 <kbd>F2</kbd>。

在同一菜单中，你可以使用菜单底部的调色板为列着色。

### 折叠和展开列

#### 折叠

列可以被折叠（最小化），以在屏幕上占用更少的空间，使看板看起来不那么杂乱。这对于不常用的列特别有用，或者当你只想关注少数几列而将其他列隐藏起来时。

要折叠列：

*   **使用鼠标：** 双击列标题。
*   **使用触摸：** 点击列标题，然后按侧边工具栏上的 <span class="tn-icon bx bx-collapse-horizontal"></span> 按钮。
*   **使用键盘：** 将焦点放在列标题上，然后按 <kbd>Space</kbd>。

或者，你可以使用列菜单中的 <span class="tn-icon bx bx-collapse-horizontal"></span> *折叠列*命令。

列折叠后，其卡片不再可见，但该列仍然可以接收来自其他列的卡片：

*   **将卡片放到折叠的列上：** 卡片将被移动到该列（如果启用了手动排序，则放在底部）。
*   **将卡片悬停在折叠的列上几秒钟：** 该列将展开，允许你将卡片放到所需位置（如果启用了手动排序），或在决定是否放下之前查看其他卡片。
*   **使用键盘将卡片移动到折叠的列：** 该列将临时展开以显示移动的卡片。然后你可以继续将选中的卡片向上或向下移动，或移动到另一列。

折叠的列仍然可以重新排序，其菜单仍然可用。

折叠的列会垂直显示其标题，从下往上读取。如果看板上的任何列标题包含中文、日文或韩文字符，则所有折叠列的标题改为从上往下读取，以便这些字符保持正立。

#### 展开

你可以通过以下方式恢复折叠的列，使其内容再次可见：

*   **使用鼠标：** 单击折叠的列。
*   **使用触摸：** 点击折叠的列，然后按侧边工具栏上的 <span class="tn-icon bx bx-expand-horizontal"></span> 按钮。
*   **使用键盘：** 将焦点移到折叠的列上，然后按 <kbd>Space</kbd>。

#### 保持列折叠

默认情况下，列一旦展开，就会保持展开状态。但是，你可以配置列在完成操作后再次折叠。要激活此行为，请打开列菜单并勾选 <span class="tn-icon bx bx-lock-alt"></span> *保持列折叠*。

配置为保持折叠的列会像其他折叠列一样展开，但只是临时的，直到另一个列获得焦点。

#### 折叠和展开所有列

你可以使用 <span class="tn-icon bx bx-collapse-alt"></span>（折叠）和 <span class="tn-icon bx bx-expand-alt"></span>（展开）按钮一次性展开或折叠所有列。在桌面端，这些按钮位于屏幕底部；在移动端界面中，它们位于标题栏中。

### 对列内的卡片进行排序

默认情况下，列中的卡片通过上下移动手动排序。你也可以使用每列的可自定义条件自动排序。要自定义排序选项，请打开列菜单 → *排序*。以下选项可用：

*   <span class="tn-icon bx bx-collection"></span> *看板默认*：使用默认排序顺序（新看板初始为手动排序）。
*   <span class="tn-icon bx bx-move-vertical"></span> *手动*：通过手动上下移动卡片进行排序。
*   <span class="tn-icon bx bx-text"></span> *标题*：按标题对卡片排序。
*   <span class="tn-icon bx bx-calendar-plus"></span> *创建日期和时间*：按每张卡片所代表笔记的创建日期和时间对卡片排序。如果卡片是从现有笔记创建的，则日期和时间将与该笔记的原始创建日期和时间一致，而不是卡片添加到看板的时间。
*   任何自定义属性：任何卡片属性（参见<a class="reference-link" href="../Advanced%20Usage/Attributes.md">属性</a>）都可以用作排序条件。
*   <span class="tn-icon bx bx-sort-up"></span> *升序*：从最小到最大排序（A 到 Z，0 到 9，或从最旧到最新）。
*   <span class="tn-icon bx bx-sort-down"></span> *降序*：按相反顺序排序，从最大到最小。

> [!IMPORTANT]
> 切换离开手动排序后，你设置的卡片顺序会被保留。当你切换回手动排序时，卡片将按照你排列的顺序显示。

#### 卡片属性的排序方式

当卡片按属性排序时，它们按照以下规则排序：

| 属性类型 | 排序顺序（升序） |
| --- | --- |
| 文本、多行文本、URL、电子邮件、电话 | A 到 Z，0 到 9 |
| 数字 | 最小 → 最大 |
| 日期、日期和时间 | 最旧 → 最新 |
| 时间 | 最早的小时（最接近 0）→ 最晚的小时（最接近 24） |
| 复选框 | 未选中 → 已选中 |
| 选择 | 选项声明的顺序。<br>例如，声明了"低"、"中"和"高"选项的选择属性将按如下顺序排序：低 → 中 → 高。 |
| 颜色 | 灰色 → 彩色。颜色按其色轮[色相](https://en.wikipedia.org/wiki/Hue)角度（从 0° 到 360°）排序。 |

关系属性按目标笔记的标题排序。

未设置值的属性卡片始终排在列的末尾，无论排序顺序是升序还是降序。如果属性包含多个值，则仅使用第一个值进行排序。

#### 配置默认排序选项

每个新列都使用*看板默认*排序选项，新看板初始设置为手动排序。但是，默认值可以更改为任何其他排序条件和方向。要配置它，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → *看板属性* → *默认卡片顺序*（位于*常规*部分下）。

更改默认值后，所有设置为*看板默认*排序选项的列都将遵循新的排序选项。

使用*看板默认*以外排序选项的列不会受到新默认值的影响。要覆盖所有列以使用默认排序选项，请使用*看板属性*中的*将所有列的排序选项重置为默认值*命令。

> [!WARNING]
> 在看板上使用 `#sorted` 属性**不再推荐**，因为它适用于每一列并阻止手动排序。请改用 `#board:sortColumns`，它专为看板集合设计，可以取以下值之一：`title`、`creationDate` 或 `attr:_<属性名>_`，例如 `#board:sortColumns=attr:dueDate`。使用 `#board:sortColumnsDescending` 标签将切换为降序。

### 设置限制

对于每一列，你可以限制其包含的卡片数量（也称为 WIP 限制）。一旦超过限制，该列会显示视觉警告，指示其已超出限制。

要启用限制，请转到列菜单 → <span class="tn-icon bx bx-tachometer"></span> *设置限制*，然后：

*   打开*超出列容量时警告*开关。
*   在*列中最大卡片数量*文本框中输入所需的限制。
*   按*设置限制*按钮。

已达到限制的列仍然可以接受新卡片。由于 Trilium 的工作方式，不支持阻止新卡片，而且很可能永远不会支持：卡片是常规笔记，用于将它们分组到列中的属性可以在应用中的任何位置设置，而不受看板控制。因此，强制执行限制将无法保持一致。

### 归档列

如果你想在不删除列的情况下将其从看板中隐藏，可以通过打开列菜单 → <span class="tn-icon bx bx-archive-in"></span> *归档列*来归档它。归档列不会在其卡片对应的笔记上设置已归档标志（参见<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notes/Archived%20Notes.md">已归档笔记</a>）。

要再次显示已归档的列，请转到 <span class="tn-icon bx bx-cog"></span> *集合选项*并切换 <span class="tn-icon bx bx-archive-in"></span> *显示已归档笔记*，或在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → *看板属性*（位于*包含的笔记*部分下）中打开*显示已归档卡片和列*。已归档的列将显示为淡化状态。要恢复某一列，请打开其列菜单并选择 <span class="tn-icon bx bx-archive-out"></span> *取消归档列*。

### 删除列

你可以通过打开列菜单 → <span class="tn-icon bx bx-trash"></span> *删除列*，或在列标题获得焦点时按 <kbd>Delete</kbd>，然后确认来删除列。这会从看板中移除该列，并取消该列中每张卡片所代表笔记的分组属性。如果该列包含卡片，确认对话框还会提供删除其笔记而不是保留它们的选项。

收件箱列不会以这种方式删除。其菜单项为 <span class="tn-icon bx bx-trash"></span> *移除收件箱列*，在其标题上按 <kbd>Delete</kbd> 会隐藏收件箱而不更改任何卡片。

### 收件箱列

收件箱列是一个特殊的列，包含未分配到其他列的卡片。当你将包含子笔记的现有集合切换为看板集合时，它特别有用。收件箱列将所有子笔记转换为卡片，你可以快速将它们分发到其他列中。它还可以充当待办事项列表，你可以在其中保留最终可能成为看板一部分的新卡片。

收件箱列默认隐藏。要显示它，请转到 <span class="tn-icon bx bx-cog"></span> *集合选项*并切换*显示收件箱列*。收件箱列通过其透明背景来区分。它始终是第一列，无法移动。它不支持卡片限制。除此之外，它的操作与常规列相同：其标题、图标和颜色可以更改；可以手动或自动排序；也可以折叠。

你也可以通过在看板笔记上应用 `#board:showInbox` 标签来显示收件箱列（阅读更多关于<a class="reference-link" href="../Advanced%20Usage/Attributes.md">属性</a>的内容）。

可选地，收件箱列还可以列出看板集合子树中的嵌套笔记。要启用此功能，请打开列菜单并勾选 <span class="tn-icon bx bx-subdirectory-right"></span> *包含嵌套笔记*。

### 更改列的宽度

看板列有三种预定义宽度：窄（默认）、中、宽。要更改宽度，请打开<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → *看板属性* → *列宽*（位于*常规*部分下）。此选项适用于看板上的每一列，移动版除外。

同样的选项也可以通过看板笔记上的 `#board:columnWidth` 标签（阅读更多关于<a class="reference-link" href="../Advanced%20Usage/Attributes.md">属性</a>的内容）获得，它接受"`narrow`"、"`medium`"或"`wide`"作为值。

你还可以使用自定义应用 CSS（阅读更多关于<a class="reference-link" href="../Theme%20development/Custom%20app-wide%20CSS.md">自定义应用级 CSS</a>的内容）重新定义这三种宽度，并按如下方式分配所需的像素值：

```
#trilium-app {
  --board-column-width-narrow: 275px;
  --board-column-width-medium: 325px;
  --board-column-width-wide: 400px;
}
```

## 使用卡片

### 创建新卡片

要创建新卡片，请按每列底部的 <span class="tn-icon bx bx-plus"></span>_新卡片*按钮。要在特定卡片的上方或下方创建新卡片，请右键单击或按住该卡片，然后从上下文菜单中选择 <span class="tn-icon bx bx-list-plus bx-flip-vertical"></span> *在上方插入新卡片*或 <span class="tn-icon bx bx-list-plus"></span> *在下方插入新卡片*。或者，按 <kbd>Shift</kbd> + <kbd>Enter</kbd> 在获得焦点的卡片上方创建新卡片，或按 <kbd>Enter</kbd> 在其下方创建。

接下来，输入新卡片的标题，然后按 <span class="tn-icon bx bx-plus-circle"></span> 按钮或 <kbd>Enter</kbd> 完成。点击或单击文本框外部的任意位置将其关闭。你还可以选择不同的图标和卡片模板。要了解有关卡片模板的更多信息，请参见卡片模板（了解有关<a class="reference-link" href="../Advanced%20Usage/Templates.md">模板</a>的更多信息）。

卡片创建后，你可以点击或单击它，或按 <kbd>Space</kbd> 来编辑笔记内容。

使用 <span class="tn-icon bx bx-plus"></span> *新卡片*按钮时，卡片始终创建在列的末尾。要在列的顶部创建卡片，请右键单击或按住 <span class="tn-icon bx bx-plus-circle"></span> 按钮并选择 <span class="tn-icon bx bx-vertical-top"></span> *在顶部创建*。使用键盘快捷键时，将焦点放在列标题上并按 <kbd>Enter</kbd> 在列的开头创建新卡片，或按 <kbd>Shift</kbd> + <kbd>Enter</kbd> 在末尾创建。

### 将现有笔记添加为卡片

知识库中的任何笔记都可以表示为看板上的卡片。要将现有笔记添加到看板，请创建新卡片但不要输入标题。而是按 <span class="tn-icon bx bx-folder-open"></span> 按钮。或者，使用列菜单中的 <span class="tn-icon bx bx-folder-open"></span> *将现有笔记添加为卡片*命令。

在打开的对话框中，按名称搜索笔记，然后按*添加到列*按钮将其插入。或者，你可以从树中拖动任何笔记并将其放到看板上的所需位置。

如果目标笔记已经在看板集合的子树中，它将已经列在**收件箱列**中。

> [!IMPORTANT]
> 添加到看板的笔记是克隆的，而不是复制的。这意味着在看板上对其标题、内容和属性的更改也会反映在其原始位置。有关更多信息，请参见<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notes/Cloning%20Notes.md">克隆笔记</a>。

### 选择多张卡片

使用看板时，你可能需要一次对多张卡片执行操作，例如将它们移动到另一列、设置属性或颜色、删除它们或归档它们。

你可以通过以下方式选择多张卡片：

*   **使用鼠标和键盘：**
    *   要将卡片添加到选择中，请按住 <kbd>Ctrl</kbd> 并单击该卡片。对其他卡片重复此操作，直到选中所有所需卡片。按住 <kbd>Ctrl</kbd> 再次单击已选中的卡片将取消选择。
    *   如果要选择的卡片在列中形成连续序列，请按住 <kbd>Shift</kbd>，单击序列中的第一张卡片，然后单击最后一张卡片。
    *   按 <kbd>Esc</kbd> 清除选择。
*   **在移动端：**
    1.  要进入选择模式，请点击屏幕顶部的 <span class="tn-icon bx bx-select-multiple"></span> 按钮。标题栏中将出现选择工具栏，显示"已选择 0 张卡片"。
    2.  点击要选择的卡片。如果再次点击已选中的卡片，将取消选择。要选择列中的所有卡片，请按选择工具栏上的 <span class="tn-icon bx bx-list-check"></span> 按钮。要清除选择，请按 <span class="tn-icon bx bx-x"></span> 按钮。
    3.  使用侧边工具栏对选中的卡片应用操作。
*   **仅使用键盘：**
    *   要将当前获得焦点的卡片添加到选择中，请按 <kbd>Ctrl</kbd> + <kbd>Space</kbd>。对其他要选择的卡片重复此操作。在已选中的卡片上再次按 <kbd>Ctrl</kbd> + <kbd>Space</kbd> 将取消选择。
    *   要选择列中的连续卡片序列，请按住 <kbd>Shift</kbd> 并使用 <kbd>Up</kbd> 和 <kbd>Down</kbd> 方向键扩大或缩小选择范围。
    *   要选择焦点所在列中的每张卡片，请按 <kbd>Ctrl</kbd> + <kbd>A</kbd>。同样的操作也可从列菜单中获得，即 <span class="tn-icon bx bx-selection"></span>_选择所有卡片*。
    *   按 <kbd>Esc</kbd> 清除选择。

### 在列之间移动卡片

要将一张或多张卡片移动到另一列，请使用以下方法之一：

#### 使用触摸或鼠标

触摸并按住卡片，或用鼠标单击并按住它，然后将其拖动到所需的列。如果该列使用手动排序，你还可以将卡片相对于其他卡片进行定位。

> [!TIP]
> 要将卡片拖到看板外部，例如拖到笔记树、另一个分屏或另一个窗口，请按住 <kbd>Ctrl</kbd> 然后开始拖动。

如果目标列已折叠，你可以将卡片放到其标题上以将其移动到该列（如果手动排序，则放在末尾），而无需展开它。但是，如果你想在放下之前查看其卡片，请将卡片悬停在该列上几秒钟；该列随后将展开。

> [!TIP]
> **你可以快速将卡片放到列的开头或末尾。**
> 
> 当显示"作为第一张卡片放下"提示时，将卡片放到列上方，使其成为该列的第一张卡片。或者，当显示"作为最后一张卡片放下"提示时，将其放到列下方，使其成为最后一张卡片。

#### 使用键盘

你还可以使用键盘快捷键在列之间移动选中的卡片：

*   <kbd>Ctrl</kbd> + <kbd>Right</kbd>：移动到下一列。
*   <kbd>Ctrl</kbd> + <kbd>Left</kbd>：移动到上一列。
*   <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Right</kbd>：移动到最后一列。
*   <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Left</kbd>：移动到第一列。

#### 使用上下文菜单

要快速将卡片移动到另一列，请打开卡片的上下文菜单并选择目标列。菜单列出前七列；在较宽的看板上，其余列归组在*更多…*下。

### 对列内的卡片重新排序

除非列使用手动以外的排序选项，否则列内的卡片可以自由重新排序。要重新定位卡片，请按照**在列之间移动卡片**部分所述拖动它，并将其放到所需位置。

或者，你可以使用键盘快捷键移动选中的卡片：

*   <kbd>Ctrl</kbd> + <kbd>Up</kbd>：向上移动。
*   <kbd>Ctrl</kbd> + <kbd>Down</kbd>：向下移动。
*   <kbd>Ctrl</kbd> + <kbd>Home</kbd>：移动到列的顶部。
*   <kbd>Ctrl</kbd> + <kbd>End</kbd>：移动到列的末尾。

如果选择了多张卡片，则仅当选择由连续卡片序列组成时，键盘快捷键才有效。

### 编辑卡片

看板上的每张卡片都是常规笔记。要编辑与卡片关联的笔记，请单击或点击该卡片，或在选中卡片时按 <kbd>Space</kbd>。笔记将在快速编辑对话框中打开，你可以在其中进行修改。你还可以使用卡片上下文菜单中的 <span class="tn-icon bx bx-link-external"></span> *打开笔记*子菜单在新标签页、分屏或窗口中打开笔记。要在桌面版的新标签页中打开笔记，你也可以直接单击或点击 <span class="tn-icon bx bx-link-external"></span> *打开笔记*菜单项，而无需打开其子菜单。

要更改卡片的标题或图标，请使用以下方法之一：

*   **使用鼠标：** 将鼠标指针放在卡片上，然后单击 <span class="tn-icon bx bx-rename"></span> 按钮。
*   **在移动端：** 按住卡片直到侧边工具栏出现，然后点击 <span class="tn-icon bx bx-rename"></span> 按钮。
*   **使用键盘：** 选择卡片，然后按 <kbd>F2</kbd>。
*   *使用上下文菜单：* 打开卡片的上下文菜单并选择 <span class="tn-icon bx bx-rename"></span> *编辑标题和图标*。

然后你可以输入新名称并选择另一个图标。要将键盘焦点从标题字段移到图标选择器，请按 <kbd>Shift</kbd> + <kbd>Tab</kbd>。点击或单击卡片外部的任意位置，或按 <kbd>Enter</kbd> 应用更改。按 <kbd>Esc</kbd> 放弃更改。

每张卡片都可以用不同的颜色着色。打开卡片的上下文菜单并选择所需的颜色。如果未分配颜色，卡片将继承列的颜色。

> [!IMPORTANT]
> 卡片的标题、图标和颜色与对应笔记的相同。如果该笔记存在于树中的多个位置，则在看板上对其标题、图标或颜色的任何更改也将应用于那些位置，而不仅仅是在看板上。

### 归档卡片

可以使用卡片上下文菜单中的 <span class="tn-icon bx bx-archive-in"></span> *存档笔记*命令在不删除卡片的情况下将其从看板中隐藏。

要再次显示已归档的卡片，请转到 <span class="tn-icon bx bx-cog"></span> *集合选项*并切换 <span class="tn-icon bx bx-archive-in"></span> *显示已归档笔记*，或在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → *看板属性*（位于*包含的笔记*部分下）中打开*显示已归档卡片和列*。已归档的卡片将显示为淡化状态。要恢复某张卡片，请打开其上下文菜单并选择 <span class="tn-icon bx bx-archive-out"></span> *取消归档笔记*。

> [!WARNING]
> 归档卡片会在其笔记上设置 `#archived` 标志。如果该笔记存在于树中的多个位置，它将在那些位置也显示为已归档。阅读更多关于<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notes/Archived%20Notes.md">已归档笔记</a>的内容。

### 删除卡片

你可以使用卡片上下文菜单中的 <span class="tn-icon bx bx-trash"></span> *删除笔记…*命令，或按 <kbd>Shift</kbd> + <kbd>Delete</kbd>，从看板中移除一张或多张卡片并删除其关联的笔记。在移动端，按住卡片直到侧边工具栏出现，然后点击 <span class="tn-icon bx bx-trash"></span> 按钮。

#### 从看板中移除卡片而不删除笔记

要从看板的列中移除卡片同时保留其笔记，请打开卡片的上下文菜单并选择 <span class="tn-icon bx bx-task-x"></span> *从列中移除*，或按 <kbd>Delete</kbd>。在移动端，按住卡片直到侧边工具栏出现，然后点击 <span class="tn-icon bx bx-task-x"></span> 按钮。

启用收件箱列时，此命令不可用。相反，将卡片拖动到收件箱列以实现相同的结果。

笔记保留在看板集合中，但未分配到任何列。要再次在看板上看到它，请启用收件箱列。

> [!NOTE]
> 在底层，移除卡片只是取消笔记的分组属性。

### 使用自定义卡片属性

默认情况下，卡片的正面显示最少的信息集：标题、图标和颜色。在某些情况下，这可能无法一目了然地提供足够的有用信息。你可以扩展卡片以显示额外信息，称为卡片属性，例如到期日期、优先级、完成状态或你需要的任何其他信息。卡片属性使用与<a class="reference-link" href="../Advanced%20Usage/Attributes/Promoted%20Attributes.md">提升属性</a>相同的原则。

#### 创建新属性

要创建新属性，请按照以下步骤操作：

1.  转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → *看板属性*，找到*卡片属性*部分，然后按 <span class="tn-icon bx bx-plus"></span> *创建新属性*按钮。
2.  输入属性的名称。这是 Trilium 使用的内部名称，因此不要使用空格或特殊字符。
3.  选择类型（文本、数字、复选框等）。
4.  设置显示名称。这是卡片上显示的名称。
5.  按*保存并关闭*。

> [!NOTE]
> 对于每个新创建的属性，Trilium 会在看板集合笔记上创建一个属性定义。卡片显示在看板笔记上声明为可继承的属性，以及卡片从其他地方获得定义的任何属性，例如通过<a class="reference-link" href="../Advanced%20Usage/Templates.md">模板</a>或其克隆到的另一个父笔记。仅由卡片定义的属性列在看板自身属性之后。

以下是你可以为用于跟踪任务的典型看板定义的属性示例：

| 属性名称 | 属性类型 | 属性显示名称 |
| --- | --- | --- |
| dueDate | 日期和时间 | 到期日期 |
| priority | 选择（选项：低、中、高、紧急） | 优先级 |
| done | 复选框 | 已完成 |

#### 修改自定义属性的值

要设置自定义属性的值，请单击或点击卡片，然后在对话框标题中输入或选择所需的值。

对于"选择"、"复选框"、"日期"、"日期和时间"或"时间"类型的属性，你可以使用卡片上下文菜单中*属性*部分下的选项快速更改值。日期属性的子菜单提供*未设置*以清除值，以及日期选择器：用于选择任意日期的日历，其下方有*今天*、*明天*和*下周*（下周的第一天，根据一周第一天的选项设置）按钮。使用箭头或鼠标滚轮更改月份，单击某天进行设置。要到达较远的月份，请单击日期上方的月份和年份以选择月份，然后选择年份。从键盘上，方向键按天和周移动，<kbd>Page Up</kbd> 和 <kbd>Page Down</kbd> 按月移动，<kbd>Backspace</kbd> 转到月份然后转到年份，<kbd>Enter</kbd> 设置日期；<kbd>Tab</kbd> 移到按钮，<kbd>←</kbd> 和 <kbd>→</kbd> 在它们之间移动，<kbd>↑</kbd> 返回日历。

"日期和时间"属性的子菜单有相同的日历，旁边有用于选择时间的列。如果你选择时间而没有选择日期，日期将设置为今天。"时间"属性的子菜单只有列。选择日期或时间尚未设置值：按 <span class="tn-icon bx bx-check"></span> 按钮设置它，或按 <span class="tn-icon bx bx-x"></span> 按钮保持原值。从键盘上，<kbd>Tab</kbd> 在日历、列和按钮之间移动，<kbd>↑</kbd> 和 <kbd>↓</kbd> 更改列的值。

#### 重新排序、隐藏、重新定义和删除自定义属性

转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → *看板属性*。在*卡片属性*部分下，你可以：

*   按住属性旁边显示的 **\=** 手柄，然后向上或向下拖动项目以重新排序属性。这决定了属性在卡片上显示的顺序。
*   关闭开关以从卡片正面隐藏属性。编辑卡片时该属性仍然可用。对于当前分组属性，开关被禁用。
*   按 <span class="tn-icon bx bxs-edit"></span> 按钮修改属性的定义。
*   按 <span class="tn-icon bx bx-trash"></span> 按钮从看板集合中的每个笔记删除该属性及其所有值。

卡片从模板或另一个父笔记获得的属性可以在此处重新排序和隐藏，但不能修改或删除。请在定义它们的笔记上编辑它们。

如果卡片定义了名称相同但类型或选择选项不同的属性，例如通过两个不同的模板，或者卡片用自己的定义覆盖了看板的定义，则该属性被标记为*多重定义*。此类属性按文本排序，不会出现在卡片的上下文菜单中。

### 管理卡片模板

创建新卡片时，Trilium 默认提供四个模板：*文本*、*Markdown*、*画布*和*电子表格*。你可以自定义此列表以包含其他笔记类型或具有预定义占位符内容和预填卡片属性的自定义模板。

要自定义卡片模板，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → *看板属性*，找到*卡片模板*。在这里你可以：

*   通过按 <span class="tn-icon bx bx-list-plus"></span> *添加现有模板*按钮，然后选择所需的笔记类型或模板，包含知识库中已创建的笔记类型或笔记模板。
*   通过按 <span class="tn-icon bx bx-plus"></span> *创建新模板*按钮创建新模板。模板编辑器将打开，你可以在其中定义图标、标题、默认属性值和默认内容。笔记模板将作为看板集合的子笔记创建。
*   按 <span class="tn-icon bx bx-x"></span> 按钮从列表中移除模板。模板仅从列表中移除，不会从知识库中删除。你可以使用 <span class="tn-icon bx bx-list-plus"></span> *添加现有模板*再次添加它。
*   按 <span class="tn-icon bx bx-dots-vertical-rounded"></span> 按钮打开下拉菜单，让你编辑、在新窗口中打开、复制或删除模板。此按钮仅对自定义笔记模板可见。
*   按住模板旁边显示的 **\=** 手柄，然后向上或向下拖动项目以重新排序模板。这决定了创建新卡片时模板在模板下拉列表中列出的顺序。你可以将最常用的模板移到顶部以便更快访问。

### 对卡片进行分组

在看板上，卡片被分组到列中。卡片所属的列由**分组属性**的值决定，该属性是卡片笔记的常规属性。

默认情况下，看板使用**状态**属性作为分组属性。当你将卡片移动到名为"等待客户"的列时，卡片的 Status 属性被设置为"等待客户"。

> [!NOTE]
> 在底层，Status 属性在看板集合笔记上以名称 `status` 声明。它是一个可继承且提升的选择类型属性。每个选择选项成为一列，看板上创建的每个新列都会扩展选项列表。

#### 创建新的分组属性

要快速创建新的分组属性：

1.  打开看板标题中的 <span class="tn-icon bx bx-category-alt"></span> *分组依据*下拉菜单，选择 <span class="tn-icon bx bx-plus"></span> *创建新属性*。
2.  填写*名称*字段。这是 Trilium 内部使用的，因此不要使用空格或特殊字符。
3.  输入*显示名称*。这是下拉列表中显示的属性名称。
4.  按*保存并关闭*。

> [!TIP]
> 由于分组属性是常规卡片属性，你也可以在*看板属性*中创建它。确保将属性类型设置为"选择"。

#### 切换分组属性

切换分组属性可以让你按优先级、类别或任何其他自定义分组属性查看卡片。你可以随时使用看板标题中的 <span class="tn-icon bx bx-category-alt"></span> *分组依据*下拉菜单切换分组属性。你也可以使用 `#board:groupBy=<_属性名_>` 标签进行更改。

> [!WARNING]
> 手动排序列中卡片的顺序对应于它们在看板集合子树中的位置。这意味着卡片顺序在所有视图中共享，无论分组属性如何。在一个视图中重新排序笔记也会在使用不同分组属性的其他视图中重新排序它们。

#### 删除分组属性

要删除分组属性，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → *看板属性*，在*卡片属性*部分下找到该属性，然后按相应的 <span class="tn-icon bx bx-trash"></span> 按钮。

#### 按关系分组

更高级的用例是按[关系](../Advanced%20Usage/Attributes/Relations.md)分组。

在此模式下：

*   列表示关系的*目标笔记*。
*   创建新列时，你选择笔记而不是输入列名称。
*   列图标与目标笔记匹配。
*   在列之间移动笔记会更改它们的关系。
*   重命名现有列会更改该列中所有笔记的目标笔记。

使用关系而不是标签有几个好处：

*   笔记的状态或分组在看板外部可见，例如在<a class="reference-link" href="../Note%20Types/Note%20Map.md">笔记地图</a>上。
*   列从目标笔记获取其标题和图标，因此在树中的任何位置重命名该笔记都会重命名该列。

要使用关系进行分组：

1.  从头创建看板，而不是从模板创建。
2.  分配 `#viewType=board #hidePromotedAttributes` 以模拟默认模板。
3.  将 `#board:groupBy` 设置为关系的名称，**包括** `~` **前缀**（例如 `~status`）。
4.  可选地，使用<a class="reference-link" href="../Advanced%20Usage/Attributes/Promoted%20Attributes.md">提升属性</a>使在笔记内更改状态更容易：
    
    ```
    #relation:status(inheritable)="promoted,alias=Status,single"
    ```

## 搜索和筛选看板

你可以使用看板顶部的搜索框搜索卡片。输入关键词，然后按搜索字段中的 <span class="tn-icon bx bx-search"></span> 按钮或按 <kbd>Enter</kbd>。仅显示标题、内容或属性值与查询匹配的卡片。没有结果的列将临时折叠，为匹配的卡片腾出空间。按搜索字段中的 <span class="tn-icon bx bx-x"></span> 按钮清除搜索并再次显示所有卡片。

### 高级筛选

如果你需要细化视图以仅显示匹配常规文本搜索之外的特定条件的卡片，你可以使用 Trilium 的搜索查询语法。以下是一些示例查询：

仅显示**优先级**属性设置为"低"的卡片：

```
#priority=Low
```

仅显示**问题类别**设置为"软件"且**站点**设置为"办公室"或"工厂"的卡片：

```
#issueCategory="Software" AND (#site="Office" OR #site="Factory")
```

仅显示**到期日期**在未来七天内且尚未标记为**已完成**的卡片：

```
#dueDate >= TODAY AND #dueDate <= TODAY+7 AND #!done
```

即使关闭标签页，筛选器也会保留。当你重新打开集合时，筛选器保持活动状态，直到你使用 <span class="tn-icon bx bx-x"></span> 按钮清除搜索查询。

## 链接到列或卡片

你可以创建一个链接，打开看板并指向特定的列或卡片。打开列菜单或卡片的上下文菜单，选择 <span class="tn-icon bx bx-copy"></span> *复制引用*，然后将链接粘贴到需要的位置。

在文本笔记中，粘贴的链接显示其所指向的列或卡片的标题、图标和颜色。在 Markdown 或代码笔记中，则粘贴纯链接地址。打开链接会将看板滚动到该列或卡片并使其获得焦点。该链接在粘贴到另一个应用程序中时也有效（参见<a class="reference-link" href="../Advanced%20Usage/App%20links.md">应用链接</a>）。如果该列属于不同的分组属性，看板会先切换到该属性。

## 只读看板

标记为[只读](../Basic%20Concepts%20and%20Features/Notes/Read-Only%20Notes.md)的看板仅显示其卡片。它没有添加卡片或列的按钮，列和卡片标题无法重命名，列图标无法更改。卡片和列无法通过键盘拖动、移动或删除，从笔记树拖入的笔记也不会被添加。卡片或列的上下文菜单仅保留不更改任何内容的条目，例如打开笔记或 <span class="tn-icon bx bx-copy"></span>_复制引用*，并且看板自身的菜单不会打开。卡片仍然可以按另一个属性分组，但选择不会被保存，也无法创建新的分组属性。