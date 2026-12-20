# 提醒

提醒会在你为笔记设置的日期和时间显示通知，例如用于预约、截止日期或生日。对于有结束时间的事件，提醒也可以显示关于结束的通知。

通知会显示在按下 <span class="tn-icon bx bx-bell"></span> 铃铛后打开的面板中，同时也会以带声音的弹出提示显示。它会一直留在面板中，直到你作出回应。你的每台设备都会各自显示提醒，因此它们也能离线工作。有关通知的更多信息，请参阅 <a class="reference-link" href="../Notifications.md">通知</a>。

## 创建提醒

要为笔记设置提醒，请在<a class="reference-link" href="../UI%20Elements/Note%20menu.md">笔记菜单</a>、<a class="reference-link" href="../UI%20Elements/Note%20Tree/Note%20tree%20contextual%20menu.md">笔记树上下文菜单</a>，或右键单击指向该笔记的链接所打开的菜单中，选择 <span class="tn-icon bx bx-alarm"></span> _设置提醒…_。当笔记没有提醒时，提醒对话框会打开一个新提醒；否则会打开其提醒列表。请参阅下方的[提醒对话框](#the-reminders-dialog)。

对于定义了 `#startDate` 的日历事件，添加 `#reminder` 标志。通知会在事件开始时到来。在<a class="reference-link" href="../../Collections/Calendar.md">日历</a>中，你也可以单击该事件，并在其弹出窗口中打开 _提醒_。

对于其他笔记，请在标签中指定日期：

```
#reminder="2027-03-16 09:00"
```

在 2027 年 3 月 16 日 09:00，Trilium 会显示一条带有笔记标题的通知。有关添加标签的更多信息，请参阅 <a class="reference-link" href="../../Advanced%20Usage/Attributes/Labels.md">标签</a>。

一条笔记可以有多个提醒。为每个提醒各添加一个 `#reminder` 标签。

> [!WARNING]
> 提醒存储在标签中，而标签不会被加密，即使在[受保护的笔记](../Notes/Protected%20Notes.md)上也是如此。对于受保护的笔记，设置为 _发送公开文本_ 的通知渠道也会发送提醒的日期及其 `#notificationGroup`。[共享笔记](../../Advanced%20Usage/Sharing.md)的标签也可以被其访问者读取。因此，建议不要在提醒中写入私人信息。

## 提醒对话框

该对话框列出笔记的提醒：先是日历事件的提醒，然后是笔记的 `#reminder` 标签。每一行显示提醒的日期和时间，然后是它的重复方式，对于重复提醒还会显示其下一个日期，最后是它的描述（如果有）。徽章会提供关于提醒的更多信息：

*   _已过期_：提醒的最后一个日期已过。提醒会留在列表中，以便你可以将其移到新日期。
*   _已忽略_：你忽略了它的通知，且尚未到达更晚的日期。
*   _已延后_：你延后了它的通知。徽章的提示会给出通知再次到来的时间。
*   _无效_：无法读取 `#reminder` 标签的值。该行会显示该值而不是日期。请在笔记的属性中修改它，或将其删除。

两个通知都关闭的提醒会显示一个 <span class="tn-icon bx bx-alarm-off"></span> 图标。它会留在笔记上，但不显示通知。

要更改提醒，请按它的 <span class="tn-icon bx bx-edit"></span> 按钮；要移除它，请按它的 <span class="tn-icon bx bx-trash"></span> 按钮。要添加提醒，请按列表末尾的 <span class="tn-icon bx bx-plus"></span> _添加另一个提醒_。

提醒的表单包含以下字段：

*   _开始日期_：提醒开始的日期和时间。没有时间时，提醒持续整天。
*   _重复_：提醒的重复方式，字段与日历事件相同。新提醒仅支持这些字段可以设置的规则。
*   _开始时通知_：关于开始的通知何时到来。可以为 _关闭_。
*   _结束日期_：提醒结束的日期和时间。结束是可选的，且不能早于开始。持续整天的提醒以日期结束，没有时间。更改开始会按相同幅度移动结束，从而保持时长不变。
*   _结束时通知_：关于结束的通知何时到来。可以为 _关闭_。此通知需要结束时间，对于新提醒默认为 _关闭_。
*   描述，它会成为通知的文本。描述是可选的。
*   _更多选项_，位于其自身卡片中的一行。按下它会显示 _优先级_、_跟踪进行中的进度_ 和 _请求重新安排_，详见[编写提醒](#writing-a-reminder)。

在桌面端，_开始日期_ 和 _结束日期_ 字段并排显示。它们下方的日历会更改所选字段的日期和时间。选中 _开始日期_ 时，日历下方会显示 _重复_ 和 _开始时通知_。选中 _结束日期_ 时，则改为显示 _结束时通知_。

_创建_ 保存新提醒，_保存_ 保存对现有提醒的更改，_删除_ 将其移除。新提醒会保存为笔记的 `#reminder` 标签，写法如[编写提醒](#writing-a-reminder)中所述。

该对话框也会通过事件的标签来编辑日历事件的提醒。对于此类提醒，更改日期或时间也会将事件移到新日期。_删除_ 会移除事件的提醒标签，当提醒来自日历时还会添加 `#reminder=off`。

## 编写提醒

`#reminder` 的值按以下顺序包含这些部分：

```
#reminder="<date> <time> -> <end> <options> | <description>"
```

只有日期是必需的。其他每个部分都可以省略。

*   **日期**：年、月、日，例如 `2027-03-16`。
*   **时间**：24 小时制的时间，例如 `09:00` 或 `17:30`。没有时间的提醒会在 09:00 显示，该时间可在设置中更改。
*   **结束**：事件的结束，位于箭头之后，例如 `-> 10:30`，或对于另一天结束的情况为 `-> 2027-03-18 17:00`。箭头也可以写作 `→`。
*   **选项**：改变提醒工作方式的单词，以空格分隔。请参阅下表。
*   **描述**：`|` 字符之后的文本，它会成为通知的文本。没有描述时，通知会显示提醒的日期和时间。

| 选项 | 示例 | 描述 |
| --- | --- | --- |
| `notifyBeforeStart` | `notifyBeforeStart=1d` | 按给定时长提前显示关于开始的通知。使用 `off` 时，开始没有通知。 |
| `notifyBeforeEnd` | `notifyBeforeEnd=on` | 添加关于事件结束的通知：使用 `on` 时在结束时，或按给定时长提前。 |
| `priority` | `priority=high` | 通知需要多少关注：`low`、`medium` 或 `high`。请参阅下方的 _优先级_。 |
| `snooze` | `snooze=30m` | _延后_ 打开的列表中 _自定义_ 的起始时长。没有它时，_自定义_ 从 10 分钟开始。 |
| `askForReschedule` | `askForReschedule` | 在你按下 _忽略_ 后请求新日期。请参阅下方的 _将提醒移到新日期_。 |
| `RRULE:` | `RRULE:FREQ=WEEKLY` | 重复提醒。请参阅下方的 _重复提醒_。 |

时长是一个数字后跟 `m`（分钟）、`h`（小时）或 `d`（天），例如 `15m`、`2h` 或 `1d`。单位可以组合，例如 `1h30m` 或 `1d12h`。在 `#reminder` 的值内部，书写时长时不要加空格：写 `1h30m`，而不是 `1h 30m`。

Trilium 会忽略它不认识的单词，因此拼写错误的选项不会产生效果。如果 Trilium 完全无法读取某个提醒，例如因为其日期不存在，它会在你保存标签后立即显示通知 _无法读取此笔记的一个提醒_。

### 示例

要在 2027 年 3 月 16 日 09:00 收到提醒：

```
#reminder="2027-03-16"
```

要在 14:30 收到提醒，并带有描述：

```
#reminder="2027-03-16 14:30 | Call the dentist"
```

要在 14:00 收到提醒，即预约前半小时：

```
#reminder="2027-03-16 14:30 notifyBeforeStart=30m | Dentist appointment"
```

要在截止日期前一天 09:00 收到提醒：

```
#reminder="2027-03-20 notifyBeforeStart=1d | Send the report"
```

要在 10:00 至 11:30 的会议开始前 09:50 收到提醒，并在结束时再次收到提醒：

```
#reminder="2027-03-16 10:00 -> 11:30 notifyBeforeStart=10m notifyBeforeEnd=on"
```

要在订阅结束前 30 天收到提醒，且不在开始时提醒：

```
#reminder="2027-01-01 -> 2027-12-31 notifyBeforeStart=off notifyBeforeEnd=30d | Renew the subscription"
```

此提醒会在 2027 年 12 月 1 日 09:00 显示通知。

要在音乐会前一晚收到提醒，并在 90 分钟前再次收到提醒：

```
#reminder="2027-03-18 20:00 notifyBeforeStart=1d | Concert tomorrow evening"
#reminder="2027-03-18 20:00 notifyBeforeStart=1h30m | Leave for the concert"
```

要在每周一、周三和周五 08:45 收到提醒，且 _延后_ 建议 5 分钟：

```
#reminder="2027-01-04 08:45 RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR snooze=5m | Stand-up meeting"
```

要在每年 3 月 7 日 09:00 收到提醒，即生日前一周：

```
#reminder="1990-03-14 RRULE:FREQ=YEARLY notifyBeforeStart=7d | Buy a gift for John"
```

要在域名到期前 30 天收到提醒，并在 _忽略_ 后请求下一个到期日期：

```
#reminder="2027-06-30 notifyBeforeStart=30d askForReschedule | Renew the domain name"
```

要收到一个会一直留在屏幕上直到你关闭它的弹出提示：

```
#reminder="2027-03-16 08:00 priority=high | Take the medication"
```

要在通知标题前加一个词，请添加 `#notificationGroup` 标签。在标题为“Electricity”的笔记上，这些标签会在 3 月 22 日 09:00 显示通知 _Bills: Electricity_：

```
#reminder="2027-03-25 notifyBeforeStart=3d | Pay the electricity bill"
#notificationGroup=Bills
```

要为父笔记下的所有笔记赋予相同的分组，请在父笔记上改为添加 `#notificationGroup(inheritable)=Bills`。

## 开始和结束的通知

一个提醒可以为事件显示两条通知：一条关于开始，一条关于结束。`notifyBeforeStart` 和 `notifyBeforeEnd` 选项取相同的值：

| 值 | 通知 |
| --- | --- |
| `on` | 在事件开始时，或结束时。 |
| 时长，例如 `10m` 或 `1d` | 按该时长提前。 |
| `off` | 无通知。 |

没有 `notifyBeforeStart` 时，关于开始的通知会在事件开始时到来。除非添加 `notifyBeforeEnd`，否则结束没有通知。如果两个选项都是 `off`，提醒不显示通知。

`notifyBeforeEnd` 仅对具有结束的事件有效：箭头之后的部分，或日历事件的 `#endDate` 或 `#endTime` 标签。对于没有结束的事件，Trilium 会忽略此选项。当开始没有时间时，事件需要在其开始日期之后有一个结束日期，且 Trilium 不会在结束中使用时间。此时它会从事件最后一天的 09:00 开始计算关于结束的通知，这也是没有时间的提醒所显示的时间。

没有描述时，通知的文本会说明它关于什么：

| 提醒通知关于 | 通知 | 文本 |
| --- | --- | --- |
| 仅开始 | 关于开始 | _Scheduled for Mar 16, 2027, 10:00 AM._ |
| 开始和结束 | 关于开始 | _Starts at Mar 16, 2027, 10:00 AM._ |
| 开始和结束，或仅结束 | 关于结束 | _Ends at Mar 16, 2027, 11:30 AM._ |

当提醒没有时间时，文本只有日期，例如 _Ends on Dec 31, 2027._ 日期格式遵循 <a class="reference-link" href="../UI%20Elements/Options.md">选项</a> → _语言与地区_ → _日期与数字格式_。

有描述时，仅通知开始的提醒只显示描述。如果提醒也通知结束，则每条通知先显示表中的文本，然后显示描述，以便你区分两条通知。

## 优先级

`priority` 选项设置提醒的通知需要多少关注：

| 优先级 | 通知 |
| --- | --- |
| `low` | 仅出现在通知面板中，没有弹出提示，也没有声音。 |
| `medium` | 显示弹出提示 10 秒，并带声音。这是默认值。 |
| `high` | 显示一个会一直留在屏幕上直到你关闭它的弹出提示。 |

已启用的通知渠道会转发提醒的通知，无论其优先级如何，例如通过电子邮件。有关更多信息，请参阅 <a class="reference-link" href="Notification%20channels.md">通知渠道</a>。

提醒的两条通知（关于开始的和关于结束的）优先级相同。

如果你在提醒的某条通知等待回应时更改优先级，该通知会保持其优先级。新优先级从该提醒的下一条通知开始生效。

## 重复提醒

要重复提醒，请添加以 `RRULE:` 开头的规则。在日历事件上，该规则是 `#recurrence` 标签的值，<a class="reference-link" href="../../Collections/Calendar.md">日历</a>的 _重复_ 下拉菜单会为你写入它。

提醒支持该下拉菜单创建的规则：

| 规则 | 重复 |
| --- | --- |
| `RRULE:FREQ=DAILY` | 每天。 |
| `RRULE:FREQ=WEEKLY` | 每周，在该日期所在的星期几。 |
| `RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR` | 每周一、周三和周五。 |
| `RRULE:FREQ=WEEKLY;INTERVAL=2` | 每两周。 |
| `RRULE:FREQ=MONTHLY` | 每月，在该日期的日。 |
| `RRULE:FREQ=YEARLY` | 每年，在该日期。 |
| `RRULE:FREQ=WEEKLY;COUNT=10` | 每周，共 10 次。 |
| `RRULE:FREQ=DAILY;UNTIL=20271231T235959` | 每天，直到 2027 年 12 月 31 日结束。 |

`BYDAY` 的日期为 `MO`、`TU`、`WE`、`TH`、`FR`、`SA` 和 `SU`。

`RRULE:` 前缀是必需的。在 `#reminder` 的值中，没有该前缀的规则会被忽略，就像 Trilium 不认识的任何单词一样，提醒只会到来一次。

其他规则尚不能提醒，例如“每月的第二个星期二”、写入了 `EXDATE` 例外的规则，或没有 `RRULE:` 前缀的 `#recurrence` 标签。日历仍会显示此类事件。当你为提醒保存此类规则时，Trilium 会显示通知 _尚不支持此笔记中某个提醒的重复规则_。不过，规则是更早写入的事件不会显示此通知。如果重复事件不提醒，请检查其 `#recurrence` 标签是否以 `RRULE:` 开头。

重复提醒一次只显示一条通知。当你忽略它时，只有该日期完成，下一个日期会照常提醒。如果你在下一个日期到来前没有回应通知，下一个日期会替换它。

日历事件会跳过其 `#recurrenceException` 标签的日期（<a class="reference-link" href="../../Collections/Calendar.md">日历</a>中的 _跳过此实例_ 会添加这些标签），其提醒也会跳过它们。跳过已显示通知的日期会撤回该通知。这些标签仅适用于事件的 `#reminder` 标志，不适用于写在 `#reminder` 值中的提醒。

每月在 29 日、30 日或 31 日重复的提醒会跳过没有该日的月份。每年在 2 月 29 日重复的提醒只在闰年到来。

## 日历事件的提醒

在<a class="reference-link" href="../../Collections/Calendar.md">日历</a>的事件上，`#reminder` 标志使用事件的日期，来自其 `#startDate`、`#startTime`、`#endDate`、`#endTime` 和 `#recurrence` 标签。当你在日历中移动事件时，提醒会随之移动。该标志也可在日历之外使用，适用于任何定义了 `#startDate` 的笔记。

此类提醒的选项是各自的标签。日历中事件的弹出窗口会为你设置最常见的选项：_提醒_ 和 _结束时提醒_ 及其时间、_跟踪进行中的进度_、_请求重新安排_ 和 _优先级_，其中 _普通_ 即 `medium`。

| 标签 | 描述 |
| --- | --- |
| `#reminder:notifyBeforeStart` | 关于开始的通知何时到来：`on` 表示开始时本身，时长如 `1d` 表示提前一天，`off` 表示无通知。要通知多次，请多次添加此标签，例如 `7d` 和 `on` 表示提前一周和开始时。 |
| `#reminder:notifyBeforeEnd` | 添加关于事件结束的通知：`on` 表示结束时本身，或提前的时长。此标签也可以多次添加。 |
| `#reminder:priority` | 通知的优先级：`low`、`medium` 或 `high`。 |
| `#reminder:snooze` | _延后_ 按钮建议的时长。 |
| `#reminder:askForReschedule` | 在你按下 _忽略_ 后请求新日期。新日期会移动事件。 |
| `#reminder:description` | 通知的文本。 |
| `#reminder:trackOngoingProgress` | 用于显示事件已进行到何种程度。目前尚无效果。 |

### 日历中每个事件的提醒

要让日历中的每个事件都提醒，请在日历的设置中，于 _提醒范围_ 下打开 _事件开始_ 或 _事件结束_（请参阅 <a class="reference-link" href="../../Collections/Calendar.md">日历</a>）。这些开关会向日历笔记添加 `#reminder` 标签并使其可继承。_日历属性_ 对话框的 _提醒默认值_ 部分有相同的开关，还会为所有事件设置通知时间、标题前缀、优先级和其他选项。

这些标签也可以手动添加到日历笔记，作为可继承标签（请参阅 <a class="reference-link" href="../../Advanced%20Usage/Attributes/Attribute%20Inheritance.md">属性继承</a>）。例如，对于生日日历：

```
#reminder(inheritable)
#reminder:notifyBeforeStart(inheritable)=1d
#notificationGroup(inheritable)=Birthday
```

3 月 14 日每年重复的事件“John Smith”随后会在每年 3 月 13 日 09:00 显示通知 _Birthday: John Smith_。

添加 `#reminder` 时已经结束的事件不会提醒，因此将其添加到现有日历不会为其过去的事件显示通知。

要阻止单个事件提醒，请向其笔记添加 `#reminder=off`。

要仅跳过单个事件两条通知中的一条，请向其笔记添加 `#reminder:notifyBeforeStart=off` 或 `#reminder:notifyBeforeEnd=off`。`off` 标签无论在哪里都会生效：如果日历有该标签，事件笔记上的时长不会重新启用该通知。

## 提醒到期时

当提醒到期时，其通知会显示笔记的标题和提醒的描述。要回应它，请使用其按钮之一：

*   要稍后再次提醒，请按 _延后_ 并在打开的列表中选择时长，从 _5 分钟_ 到 _下周_。通知会在该时间后再次到来。_明天_ 和 _下周_ 会在一天中的同一时间带回它。要使用其他时长，请选择 _自定义_ 并设置分钟、小时、天或月的数量。它从提醒的延后时长开始，如果提醒未设置则从 10 分钟开始。月数会在同一天的同一时间带回通知。在数字字段中，按 <kbd>F4</kbd> 打开时长选择器，按 <kbd>Page Down</kbd> 或 <kbd>Page Up</kbd> 切换到下一个或上一个单位。
*   完成后，按 _忽略_。

无论哪种方式，通知都会作为已读条目留在列表中，说明提醒延后到何时，或已被忽略。

如果提醒同时通知开始和结束，它会显示两条通知。每条都有自己的按钮，回应其中一条不会回应另一条。

其他程序也可以回应提醒，请参阅 <a class="reference-link" href="../../Advanced%20Usage/ETAPI%20(REST%20API)/Notifications%20through%20ETAPI.md">通过 ETAPI 发送通知</a>。

要打开笔记，请单击通知。这不会回应提醒，因此通知会保留其按钮。

你可以在任意设备上回应提醒，回应会应用于所有设备。

对于受保护的笔记，通知会隐藏笔记的标题和提醒的描述，直到你进入受保护会话。在此之前，它只显示提醒的日期及其 `#notificationGroup`。

### 将提醒移到新日期

使用 `askForReschedule` 选项时，按下 _忽略_ 会打开 _重新安排提醒_ 对话框。其顶部的 _为此提醒续订计划_ 开关处于打开状态。其下是[提醒对话框](#the-reminders-dialog)的 _开始日期_ 和 _结束日期_ 字段，没有其他字段。选择新的开始并按下 _保存_。Trilium 会忽略该通知并将新日期写入标签，提醒会在该日期再次到来。

要在不设置新日期的情况下忽略提醒，请关闭 _为此提醒续订计划_ 并按下 _保存_。开关关闭时，日期字段会被隐藏。如果你改为关闭对话框，提醒不会被忽略：其通知会带着按钮留在列表中，以便你稍后回应。

对于有结束的提醒，_结束日期_ 字段为空，其占位符显示新的开始加上提醒的时长。如果你将该字段留空，结束会按与开始相同的幅度移动，从而保持时长不变。要为提醒设置另一个结束，请在该字段中设置。

当提醒同时通知开始和结束时，Trilium 只会在你忽略最后安排的通知后才请求新日期。这通常是关于结束的通知。延后通知不会改变由哪一条来请求。另一条通知如果此时被延后则不会再次到来，因为新日期会使提醒成为一个新提醒。

如果新的开始已经过去，Trilium 会说明这一点，对话框会保持打开，以便你选择另一个日期。在接受新日期之前，提醒不会被忽略。当你只更改结束时，例如延长已经开始的事件，新的结束不能已经过去。如果提醒无法移到新日期，对话框也会保持打开。例如，对于开始和结束日期保存在同一标签中的日历事件，当新日期会使其在另一天结束时就会发生这种情况。在不更改日期的情况下按下 _保存_ 会忽略提醒并保留其日期，与关闭开关相同。

这对于跟踪到期日期很有用，例如域名或护照等文档的到期日期。当提醒到来时，续订它，然后按下 _忽略_。对话框会向你询问新的到期日期，因此你不必自己编辑笔记。

对于日历事件，新日期也会移动事件，以及使用其日期的其他提醒。重复提醒不会请求新日期，因为其下一个日期已经设置。

如果其他笔记使用日历事件的日期，_忽略_ 不会请求新日期，因为新日期也会移动那些笔记。当事件有子笔记并在可继承标签中保存其日期时，或当另一条笔记通过 `template` 或 `inherit` 关系使用该事件时，就是这种情况。要移动该事件和那些笔记，请在日历或其属性中更改其日期。

### 在 Trilium 关闭期间到期的提醒

如果提醒到期时 Trilium 已关闭，或计算机处于睡眠状态，则提醒会在你下次打开 Trilium 时显示。不会为每个提醒显示弹出提示和声音，而是由单个弹出提示说明有多少提醒在等待。此弹出提示不计入 `low` 优先级的提醒。对于重复提醒，只显示最新的日期。

如果你使用同步服务器，可以在其上配置通知渠道。这些渠道会转发所有提醒，例如通过电子邮件，或通过 webhook 作为手机上的推送通知，即使你的设备上的 Trilium 已关闭。有关更多信息，请参阅 <a class="reference-link" href="Notification%20channels.md">通知渠道</a>。

你在通知时间之后添加的提醒会立即出现在通知面板中，只要事件尚未开始，或者如果它有结束则尚未结束。对于没有时间的提醒，这在其当天结束前都有效。例如，在几小时后开始的事件前一天设置的提醒会立即出现。

## 更改或移除提醒

要更改或移除提醒，请使用[提醒对话框](#the-reminders-dialog)，或更改或删除其标签。

当你更改提醒的日期、时间、重复方式，或通过 `notifyBeforeStart` 或 `notifyBeforeEnd` 更改其通知时间时，Trilium 会将其视为新提醒。先前的 _延后_ 或 _忽略_ 随后不再适用于它。对于关于结束的通知，当你更改事件的结束时也会如此。如果旧提醒正在等待回应，其通知会被一个写着 _此提醒已更改_ 的条目替换。

当你移除提醒、归档其笔记，或在设置中更改时区时，也会出现相同的条目。

## 查找提醒

要查找在某个日期或某个日期范围内有提醒的笔记，请在搜索中使用 `note.reminder`。例如，`note.reminder = TODAY -> TODAY+6` 会查找接下来七天内有提醒的笔记。有关更多信息，请参阅 <a class="reference-link" href="../Navigation/Search.md">搜索</a>。

在桌面端的<a class="reference-link" href="../UI%20Elements/Note%20Tree.md">笔记树</a>中，有提醒的笔记标题后会跟着一个 <span class="tn-icon bx bx-alarm"></span> 图标。图标的颜色显示提醒的状态：

| 颜色 | 状态 |
| --- | --- |
| 绿色 | 提醒已设置，正在等待其下一条通知。 |
| 红色 | 通知时间已过，且提醒尚未延后或忽略。 |
| 黄色 | 提醒已延后。 |
| 灰色 | 提醒已忽略。 |

图标的提示会给出通知的日期和时间。使用 `notifyBeforeStart=1d` 时，这是事件的前一天。对于已延后的提醒，提示还会给出提醒再次到来的时间。

如果一条笔记有多个提醒，图标会显示最先需要关注的那个：红色，然后是黄色、绿色和灰色。已忽略的重复提醒是绿色，因为它正在等待其下一个日期。当笔记的所有提醒都关闭时，或当你是在其事件之后添加它们时，笔记没有图标。

## 脚本中的提醒

[脚本](../../Scripting.md)可以使用四个方法创建、查找和移除提醒。前端和后端脚本具有相同的方法。在前端脚本中，每个方法返回一个 promise，因此请在其前使用 `await`。

*   `api.createReminder(noteId, fields)` 向笔记添加提醒，作为 `#reminder` 标签。
*   `api.searchForReminders(range, options)` 返回在某个日期范围内有日期的提醒。
*   `api.getReminders(noteId)` 返回笔记的提醒。
*   `api.removeReminder(reminder)` 移除由其他方法之一返回的提醒。

要从后端脚本向当前笔记添加提醒：

```javascript
const reminder = api.createReminder(api.currentNote.noteId, {
    startDate: "2027-03-16",
    startTime: "14:30",
    description: "Dentist appointment",
    notifyBeforeStartMinutes: 30
});

api.log("Created: " + reminder.definition);
```

笔记会获得标签 `#reminder="2027-03-16 14:30 notifyBeforeStart=30m | Dentist appointment"`。如果笔记已有一个日期、时间和重复方式相同且在相同时间之一通知的提醒，则会更改该提醒，而不是添加第二个。

提醒的字段为：

| 字段 | 描述 |
| --- | --- |
| `startDate` | 日期，例如 `2027-03-16`。它是必需的。对于重复提醒，这是其第一个日期。 |
| `startTime` | 时间，例如 `14:30`。 |
| `endDate`、`endTime` | 事件的结束。 |
| `recurrence` | 重复提醒的规则，例如 `RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR`。 |
| `description` | 通知的文本。 |
| `notifyBeforeStartMinutes` | 通知在开始前多少分钟到来。默认值为 `0`，即开始时本身。`false` 跳过此通知。1,440 分钟为一天，因此 `1440` 表示前一天同一时间。 |
| `notifyBeforeEndMinutes` | 关于结束的通知在结束前多少分钟到来，`0` 表示结束时本身。默认值为 `false`，表示没有关于结束的通知。提醒需要有结束。 |
| `priority` | `"low"`、`"medium"` 或 `"high"`。默认值为 `"medium"`。 |
| `snoozeMinutes` | _延后_ 按钮建议的分钟数。 |
| `askForReschedule` | 为 `true` 时在 _忽略_ 后请求新日期。 |
| `trackOngoingProgress` | 目前尚无效果。Trilium 的后续版本将使用它。 |

要从前端脚本列出接下来七天的提醒：

```javascript
const reminders = await api.searchForReminders("TODAY -> TODAY+6");

for (const reminder of reminders) {
    const note = await api.getNote(reminder.noteId);
    api.log(reminder.occurrence.date + " " + note.title);
}
```

范围的写法与搜索中的 `note.reminder` 相同。每个结果包含提醒的字段和一个 `occurrence`，即找到的日期。重复提醒只出现一次，带有其在范围内的第一个日期。同时通知开始和结束的提醒会出现两次，每条通知各一次。结果的 `notifyBefore` 字段为 `"start"` 或 `"end"`。选项为：

*   `includeDismissed: true` 也会返回已被忽略的日期。
*   `includeAdvanceNotification: true` 也会在其通知的计算时间查找提醒：开始减去 `notifyBeforeStartMinutes`，或结束减去 `notifyBeforeEndMinutes`。
*   `startsAfter` 为每个提醒返回在给定时间之后开始的第一个日期。例如，`startsAfter: "NOW"` 返回每个提醒的下一个日期，并跳过已经开始的事件。`NOW` 和 `TODAY` 遵循运行脚本的设备的时钟；当你从服务器在浏览器中打开 Trilium 时，该设备就是服务器。

要从后端脚本移除当前笔记的每个提醒：

```javascript
const noteId = api.currentNote.noteId;

let reminders = api.getReminders(noteId);
while (reminders.length > 0) {
    const isRemoved = api.removeReminder(reminders[0]);
    if (!isRemoved) {
        break;
    }
    reminders = api.getReminders(noteId);
}
```

一条笔记可以为同一个提醒拥有两个标签，例如两个日期和时间相同的标签。只使用第一个，移除它会令第二个生效。因此，示例在每次移除后都会再次读取提醒。移除日历事件的提醒会保留事件的日期。如果事件从其日历获得提醒，则会向事件添加 `#reminder=off`。

如果方法无法完成所请求的操作，它会抛出一个错误，其消息说明原因，例如 `invalid-date`。有关每个方法、选项和错误，请参阅 <a class="reference-link" href="../../Scripting/Script%20API/Frontend%20API.md">前端 API</a> 和 <a class="reference-link" href="../../Scripting/Script%20API/Backend%20API.md">后端 API</a>。

> [!WARNING]
> 提醒的描述像任何提醒一样存储在标签中，因此不会被加密，即使在受保护的笔记上也是如此。此外，作为自定义请求处理程序运行并创建提醒的脚本，会让任何能访问其地址的人在你的所有设备上显示通知，并将其发送到你的通知渠道。

## 配置

要更改提醒的设置，请转到 <a class="reference-link" href="../UI%20Elements/Options.md">选项</a> → _通知_，找到 _提醒_ 卡片。这些设置适用于你的所有设备。

*   _时区_：所有提醒的日期和时间的时区。Trilium 会根据你打开它的第一台设备的时区自动设置它。你的所有设备都使用此时区，即使它们位于另一个时区。未设置时区时，不显示任何提醒。
*   _全天提醒_：没有时间的提醒所显示的时间。默认值为 09:00。

要禁用所有提醒，请在 _通知类别_ 卡片中禁用 _提醒_。当你再次启用它时，期间到期的提醒会出现在通知面板中。

## AI 对话中的提醒

当 _笔记访问_ 打开时，你可以让 AI 对话提醒你某事、列出你的提醒、延后或忽略正在等待的提醒，或移除提醒。你也可以请求在事件结束时通知，或请求优先级。在每次更改之前，对话会请求你的批准，除非其权限模式允许更改在不询问的情况下运行。有关更多信息，请参阅 <a class="reference-link" href="../../AI.md">AI</a>。

对于日历事件，AI 会区分两类请求：

*   “在团建前一天提醒我”会为事件设置其自己的提醒。此提醒会随事件移动。
*   “明天提醒我团建的事”会在事件的笔记上为明天添加一个单独的提醒。事件保持其日期。

AI 不会更改受保护的笔记，因此它无法向受保护的笔记添加提醒。

## 由导入、脚本和 AI 添加的提醒

任何能向你的笔记添加标签的东西也可以添加提醒，例如脚本，或使用 <a class="reference-link" href="../../Advanced%20Usage/ETAPI%20(REST%20API).md">ETAPI (REST API)</a> 的程序。脚本也可以使用上文 _脚本中的提醒_ 中所述的方法。导入和 AI 模型有限制：

*   打开 _安全导入_ 的导入会将归档的提醒标签保存为禁用状态，带有 `disabled:` 前缀，例如 `#disabled:reminder`（请参阅 <a class="reference-link" href="../Active%20content.md">活动内容</a>）。不过，导入到会提醒的日历中的笔记会像其其他事件一样提醒。
*   AI 模型作为属性设置的提醒标签也会保存为禁用状态。要创建或移除提醒，AI 会改用其提醒工具，如上文 _AI 对话中的提醒_ 中所述。

要启用已禁用的提醒，请编辑其标签并移除 `disabled:` 前缀。

## 限制

*   提醒在 Trilium 内部显示，而不是作为操作系统的通知。在移动应用上，它们仅在应用打开时显示。
*   最多可有 100 个提醒同时在通知面板中等待回应，包括已延后的。同时通知开始和结束的提醒在其两条通知都等待时计为两个。这不限制你可以创建多少个提醒。当更多提醒到期时，Trilium 会显示通知 _更多提醒已到期_。要查看其他提醒，请忽略面板中的一些提醒。
*   带有 `#template` 标签的[已归档笔记](../Notes/Archived%20Notes.md)和[模板](../../Advanced%20Usage/Templates.md)不会提醒。