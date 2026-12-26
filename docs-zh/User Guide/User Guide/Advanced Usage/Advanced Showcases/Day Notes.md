# 日记笔记

笔记记录中一个常见的模式是，许多笔记都会围绕某个特定日期展开——例如，你有一些需要在特定日期完成的任务，有某个日期的会议纪要，有你的想法等等，它们都围绕着发生的日期。因此，创建一个“日期工作区”来集中管理某个日期相关的所有笔记是很有意义的。

为此，Trilium 提供了“日记笔记”的概念。Trilium 会为每一天半自动地生成一条笔记。在这条笔记下，你可以保存所有相关的笔记。

选择一个已有的日记笔记，菜单栏中会包含一个日历小组件。选择任意一天即可为该天创建笔记。使用键盘时，方向键按天和按周移动，<kbd>Page Up</kbd> 和 <kbd>Page Down</kbd> 按月移动，<kbd>Home</kbd> 和 <kbd>End</kbd> 移动到当月的第一天和最后一天，<kbd>Enter</kbd> 选择该天。在触摸屏上，在日期上向左或向右滑动可移动到下个月或上个月。在日期上向下或向上滚动鼠标滚轮也可移动到下个月或上个月。

要快速到达较远的月份，点击日期上方的月份和年份。日历随后会显示该年的月份，点击年份则会显示年份列表。选择年份可查看其月份，选择月份可查看其日期。在显示月份时，方向键、鼠标滚轮和滑动可移动到上一年或下一年。按 <kbd>Backspace</kbd> 与点击月份和年份的效果相同：从日期视图进入月份视图，从月份视图进入年份视图。在每个视图中，<kbd>Page Up</kbd> 和 <kbd>Page Down</kbd> 的作用与方向键相同。

缩放也会在日期、月份和年份之间切换，而不改变月份。要从日期视图缩小到月份视图，再缩小到年份视图，请按住 <kbd>Ctrl</kbd> 并向下滚动鼠标滚轮，按 <kbd>Ctrl</kbd>+<kbd>-</kbd>，或在触控板或触摸屏上捏合。要重新放大，请向上滚动，按 <kbd>Ctrl</kbd>+<kbd>+</kbd>，或张开双指。在触摸屏上，一次捏合即可从日期视图一直缩小到年份视图。

要查看某天编辑过的笔记或提醒，请在日历中右键点击该天。在触摸屏上，请长按该天。菜单包含以下项目：

*   _此日编辑的笔记_ 会在新标签页中打开搜索，列出该天编辑过的笔记。
*   _此日的提醒_ 会在该天打开<a class="reference-link" href="../../Basic%20Concepts%20and%20Features/Notifications/Reminder%20list.md">提醒列表</a>。项目旁边的数字显示该天有多少条提醒。

这些项目也适用于整个月或整个年：在日历显示月份或年份时右键点击它，或右键点击日期上方的月份和年份。

日期上方的月份和年份的菜单还包含以下项目：

*   _选择今天_ 会打开今天的日记笔记，与在日历中点击今天相同。如果所选日期不是今天，则此项可用。
*   _跳转到所选日期_ 会显示包含所选日期的月份的日期，所选日期即当前打开的日记笔记的日期。如果日历显示的是其他月份或年份，则此项可用。

![](Day%20Notes_image.jpg)

这种模式之所以好用，还因为[克隆笔记](../../Basic%20Concepts%20and%20Features/Notes/Cloning%20Notes.md)功能——笔记可以出现在笔记树中的多个位置，因此除了出现在日记笔记下，还可以归类到其他笔记中。

## 结构

```mermaid
flowchart TD
    root["Journal<br>#calendarRoot"] --> year["2025"]
    year --> month["03 - March"]
    year -.->|"#enableQuarterNote"| quarter["Quarter note"]
    quarter -.-> month
    month --> day["09 - Monday"]
    month -.->|"#enableWeekNote"| week["Week note"]
    week -.-> day
```

日记笔记创建在“Journal”笔记下：有一个代表整个 2025 年的笔记，其下是“03 - March”，其中又包含“09 - Monday”。季度笔记和周笔记是介于其间的可选层级，下文会进行描述。这就是我们的“日记笔记”，其内容中包含一些文本，也有一些子笔记（其中一些来自[任务管理器](Task%20Manager.md)）。

日记笔记还可以拥有一个[提升属性](../Attributes/Promoted%20Attributes.md)，例如“weight”，你可以用它来跟踪每日体重。这些数据随后会用于[体重跟踪器](Weight%20Tracker.md)。

## 编辑过的笔记

打开日记笔记时，<a class="reference-link" href="../../Basic%20Concepts%20and%20Features/Notes/Title.md">标题</a>下方会出现一个可折叠区域，显示该天编辑过的笔记。

要查找在其他日期或某个日期范围内编辑过的笔记，请在搜索中使用 `note.isEditedOn()`。例如，`note.isEditedOn(TODAY-6 -> TODAY)` 会查找过去七天内编辑过的笔记。更多信息请参见<a class="reference-link" href="../../Basic%20Concepts%20and%20Features/Navigation/Search.md">搜索</a>。

## 周笔记和季度笔记

周笔记和季度笔记默认处于禁用状态，因为对某些人来说可能过于繁琐。要启用它们，你需要在根日历笔记上设置 `#enableWeekNote` 和 `#enableQuarterNote` 属性，该笔记通过 `#calendarRoot` 标签标识。周笔记受“一年中的第一周”选项的影响。请注意，如果你已经创建了一些周笔记，它不会自动更改现有的周笔记，可能会导致一些重复。

## 模板

Trilium 提供了[模板](../Templates.md)功能，它可以与日记笔记一起使用。

你可以在日记的根节点（通过 `#calendarRoot` 标签标识）上定义以下关系之一：

*   yearTemplate
*   quarterTemplate（如果设置了 `#enableQuarterNote`）
*   monthTemplate
*   weekTemplate（如果设置了 `#enableWeekNote`）
*   dateTemplate

这些都是关系。当 Trilium 为年、月或日期创建新笔记时，它会查看根节点，并将相应的 `~template` 关系附加到新创建的角色上。利用这一点，你可以例如创建包含每日例行事项复选框等的每日模板。

### 从旧模板用法迁移

如果你在 v0.93.0 版本之前一直使用 Journal，之前使用的模板模式很可能是 `~child:template=`。
要迁移到新系统：

1.  在日历根笔记中设置新的模板模式。
2.  使用[批量操作](../Bulk%20Actions.md)从 Journal（日历根）下的所有笔记中移除 `child:template` 和 `child:child:template`。
3.  确保所有旧模板模式都已完全移除，以防止与新设置冲突。

## 命名模式

你可以通过在根日历笔记（通过 `#calendarRoot` 标签标识）上定义 `#datePattern`、`#weekPattern`、`#monthPattern`、`#quarterPattern` 和 `#yearPattern` 属性来自定义生成的日记笔记的标题。命名模式的替换遵循向上兼容规则——每个层级可以使用自身及所有上层级的替换项。例如，`#monthPattern` 可以使用月、季度和年的替换项，而 `#weekPattern` 可以使用周、月、季度和年的替换项。但不能在 `#monthPattern` 中使用周的替换项。

### 日期模式

可以通过在根日历笔记（通过 `#calendarRoot` 标签标识）上定义 `#datePattern` 属性来自定义生成的日期笔记的标题。以下是可选值：

*   `{isoDate}` 生成 ISO 8061 格式的日期（例如 2025 年 3 月 9 日为“2025-03-09”）
*   `{dateNumber}` 生成数字，例如当月第 9 天为 `9`，第 11 天为 `11`
*   `{dateNumberPadded}` 生成补零的数字，例如当月第 9 天为 `09`，第 11 天为 `11`
*   `{ordinal}` 替换为序数日期（例如 1st、2nd、3rd）等
*   `{weekDay}` 生成完整的星期名称（例如 `Monday`）
*   `{weekDay3}` 替换为星期的前 3 个字母，例如 Mon、Tue 等
*   `{weekDay2}` 替换为星期的前 2 个字母，例如 Mo、Tu 等

默认值为 `{dateNumberPadded} - {weekDay}`

### 周模式

还可以通过根日历笔记上的 `#weekPattern` 属性来自定义生成的周笔记的标题。选项有：

*   `{weekNumber}` 生成数字，例如一年中的第 9 周为 `9`，第 11 周为 `11`
*   `{weekNumberPadded}` 生成补零的数字，例如一年中的第 9 周为 `09`，第 11 周为 `11`
*   `{shortWeek}` 生成简短的周字符串，例如一年中的第 9 周为 `W9`，第 11 周为 `W11`
*   `{shortWeek3}` 生成简短的周字符串，例如一年中的第 9 周为 `W09`，第 11 周为 `W11`

默认值为 `Week {weekNumber}`

### 月模式

还可以通过根日历笔记上的 `#monthPattern` 属性来自定义生成的月笔记的标题。选项有：

*   `{isoMonth}` 生成 ISO 8061 格式的月份（例如 2025 年 3 月为“2025-03”）
*   `{monthNumber}` 生成数字，例如九月为 `9`，十一月为 `11`
*   `{monthNumberPadded}` 生成补零的数字，例如九月为 `09`，十一月为 `11`
*   `{month}` 生成完整的月份名称（例如 `September` 或 `October`）
*   `{shortMonth3}` 替换为月份的前 3 个字母，例如 Jan、Feb 等
*   `{shortMonth4}` 替换为月份的前 4 个字母，例如 Sept、Octo 等

默认值为 `{monthNumberPadded} - {month}`

### 季度模式

还可以通过根日历笔记上的 `#quarterPattern` 属性来自定义生成的季度笔记的标题。选项有：

*   `{quarterNumber}` 生成数字，例如一年中的第 1 季度为 `1`
*   `{shortQuarter}` 生成简短的季度字符串，例如一年中的第 1 季度为 `Q1`

默认值为 `Quarter {quarterNumber}`

### 年模式

还可以通过根日历笔记上的 `#yearPattern` 属性来自定义生成的年笔记的标题。选项有：

*   `{year}` 生成完整的年份（例如 `2025`）

默认值为 `{year}`

## 实现

Trilium 通过[后端脚本 API](https://triliumnext.github.io/Notes/backend_api/BackendScriptApi.html) 对日记笔记提供了一些特殊支持——例如参见 getDayNote() 函数。

日（以及年、月）笔记创建时会带有一个标签——例如 `#dateNote="2025-03-09"`，其他脚本可以利用它来向日记笔记添加新笔记等。