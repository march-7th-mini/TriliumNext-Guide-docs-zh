# 提醒

提醒会在你为笔记设置的日期和时间显示通知，例如用于预约、截止日期或生日。对于有结束时间的事件，提醒还可以显示关于结束的通知。Trilium 还可以在任务到期时通知你。请参阅下方的[到期日期](#due-dates)。

通知会显示在按下 <span class="tn-icon bx bx-bell"></span> 铃铛后打开的面板中，同时还会显示一个带声音的 toast 提示。它会一直留在面板中，直到你作出回应。你的每台设备都会各自显示提醒，因此它们也可以离线工作。有关通知的更多信息，请参阅 <a class="reference-link" href="../Notifications.md">通知</a>。

## 创建提醒

要为笔记设置提醒，请在<a class="reference-link" href="../UI%20Elements/Note%20menu.md">笔记菜单</a>的*提醒*下、<a class="reference-link" href="../UI%20Elements/Note%20Tree/Note%20tree%20contextual%20menu.md">笔记树上下文菜单</a>中，或右键单击指向该笔记的链接所打开的菜单中，选择 <span class="tn-icon bx bx-alarm"></span> *设置提醒…*。当笔记没有提醒时，提醒对话框会打开一个新的提醒；否则会打开其提醒列表。请参阅下方的[提醒对话框](#the-reminders-dialog)。

对于定义了 `#startDate` 的日历事件，添加 `#reminder` 标志。通知会在事件开始时到来。在<a class="reference-link" href="../../Collections/Calendar.md">日历</a>中，你也可以单击该事件，并在其弹出窗口中打开*提醒*。

对于其他笔记，请在标签中指定日期：

```
#reminder="2027-03-16 09:00"
```

在 2027 年 3 月 16 日 09:00，Trilium 会显示一个带有笔记标题的通知。有关添加标签的更多信息，请参阅 <a class="reference-link" href="../../Advanced%20Usage/Attributes/Labels.md">标签</a>。

一个笔记可以有多个提醒。为每个提醒添加一个 `#reminder` 标签。

> [!WARNING]
> 提醒存储在标签中，即使在[受保护的笔记](../Notes/Protected%20Notes.md)上，标签也不会被加密。对于受保护的笔记，设置为*发送公开文本*的通知渠道还会发送提醒的日期及其 `#notificationGroup`。[共享笔记](../../Advanced%20Usage/Sharing.md)的标签也可以被其访问者读取。因此，建议不要在提醒中写入私人信息。

## 提醒对话框

该对话框列出笔记的提醒和到期日期：首先是日历事件的提醒和任务的到期日期，然后是笔记的 `#reminder` 和 `#due` 标签。每一行显示提醒的日期和时间，然后是它如何重复，对于重复提醒还显示其下一个日期，最后是它的描述（如果有）。徽章会提供关于提醒的更多信息：

*   *到期日期*：这是笔记的到期日期，而不是另一个提醒。请参阅[到期日期](#due-dates)。
*   *已过期*：提醒的最后一个日期已过。提醒会留在列表中，以便你可以将其移到新日期。
*   *已忽略*：你忽略了其通知，且尚未到达更晚的日期。
*   *已延后*：你延后了其通知。徽章的提示会给出通知再次出现的时间。
*   *任务已关闭*：任务已完成或已取消，因此其提醒不显示通知。请参阅[任务的提醒](#reminders-of-tasks)。
*   *无效*：无法读取 `#reminder` 或 `#due` 标签的值。该行会显示该值而不是日期。请在笔记的属性中更改它，或将其删除。

所有通知均已关闭的提醒会显示一个 <span class="tn-icon bx bx-alarm-off"></span> 图标。它会留在笔记上，但不显示通知。

要更改提醒，请按它的 <span class="tn-icon bx bx-edit"></span> 按钮；要移除它，请按它的 <span class="tn-icon bx bx-trash"></span> 按钮。要添加提醒，请按列表末尾的 <span class="tn-icon bx bx-plus"></span> *添加另一个提醒*。

在新提醒表单的顶部，选择*提醒*或*到期日期*。提醒表单包含以下字段：

*   *开始日期*：提醒开始的日期和时间。没有时间时，提醒持续整天。
*   *重复*：提醒如何重复，字段与日历事件的相同。新提醒仅支持这些字段可以设置的规则。
*   *开始时通知*：关于开始的通知何时到来。可以是*关闭*。
*   *结束日期*：提醒结束的日期和时间。结束是可选的，且不能早于开始。持续整天的提醒在某个日期结束，没有时间。更改开始会按相同幅度移动结束，保持持续时间不变。
*   *结束时通知*：关于结束的通知何时到来。可以是*关闭*。此通知需要结束时间，对于新提醒为*关闭*。
*   描述，它将成为通知的文本。描述是可选的。
*   *更多选项*，位于其自身卡片中的一行。按下它会显示*优先级*和*请求重新安排*，详见[编写提醒](#writing-a-reminder)。*跟踪进行中的进度*是即将推出的功能，因此表单中还没有它。

在桌面上，*开始日期*和*结束日期*字段并排显示。它们下方的日历会更改所选字段的日期和时间。选中*开始日期*时，日历下方会显示*重复*和*开始时通知*。选中*结束日期*时，则改为显示*结束时通知*。

到期日期没有结束时间。因此，其表单包含*到期日期*、*重复*和*通知*字段、描述，以及*更多选项*下的*优先级*和*请求重新安排*。

*创建*保存新提醒，*保存*保存对现有提醒的更改，*删除*将其移除。新提醒保存为笔记的 `#reminder` 标签，新到期日期保存为 `#due` 标签，写法如[编写提醒](#writing-a-reminder)中所述。

该对话框还可以通过事件的标签来编辑日历事件的提醒。对于此类提醒，更改日期或时间也会将事件移到新日期。*删除*会移除事件的提醒标签，当提醒来自日历时还会添加 `#reminder=off`。事件的日期保持不变。如果在此期间提醒发生了变化，或其他笔记使用了其标签，Trilium 会显示一条消息并且不删除任何内容。任务的到期日期也以相同方式工作：新日期会更改任务的到期日期，而*删除*只移除其通知。

## 编写提醒

`#reminder` 的值按以下顺序包含这些部分：

```
#reminder="<date> <time> -> <end> <options> | <description>"
```

只有日期是必需的。其他每个部分都可以省略。

*   **日期**：年、月、日，例如 `2027-03-16`。
*   **时间**：24 小时制的时间，例如 `09:00` 或 `17:30`。没有时间的提醒会在 09:00 显示，这可以在设置中更改。
*   **结束**：事件的结束，位于箭头之后，例如 `-> 10:30`，或对于另一天结束的情况为 `-> 2027-03-18 17:00`。箭头也可以写作 `→`。
*   **选项**：改变提醒工作方式的单词，用空格分隔。请参阅下表。
*   **描述**：`|` 字符之后的文本，它将成为通知的文本。没有描述时，通知会显示提醒的日期和时间。

| 选项 | 示例 | 描述 |
| --- | --- | --- |
| `notifyBeforeStart` | `notifyBeforeStart=1d` | 提前给定的时长显示关于开始的通知。使用 `off` 时，开始没有通知。 |
| `notifyBeforeEnd` | `notifyBeforeEnd=on` | 添加关于事件结束的通知：使用 `on` 时在结束时，或提前给定的时长。 |
| `priority` | `priority=high` | 通知要求的关注程度：`low`、`medium` 或 `high`。请参阅下方的*优先级*。 |
| `snooze` | `snooze=30m` | *延后*打开的列表中*自定义*的起始时长。没有它时，*自定义*从 10 分钟开始。 |
| `askForReschedule` | `askForReschedule` | 在你按下*忽略*后请求新日期。请参阅下方的*将提醒移到新日期*。 |
| `RRULE:` | `RRULE:FREQ=WEEKLY` | 重复提醒。请参阅下方的*重复提醒*。 |

时长是一个数字后跟 `m`（分钟）、`h`（小时）或 `d`（天），例如 `15m`、`2h` 或 `1d`。单位可以组合，例如 `1h30m` 或 `1d12h`。在 `#reminder` 的值内部，书写时长时不要加空格：`1h30m`，而不是 `1h 30m`。

Trilium 会忽略它无法识别的单词，因此拼写错误的选项不会产生效果。如果 Trilium 完全无法读取某个提醒，例如因为其日期不存在，它会在你保存标签后立即显示通知*无法读取此笔记的一个提醒*。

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

要在 10:00 至 11:30 的会议开始前 09:50 收到提醒，并在结束时再次提醒：

```
#reminder="2027-03-16 10:00 -> 11:30 notifyBeforeStart=10m notifyBeforeEnd=on"
```

要在订阅结束前 30 天收到提醒，而在开始时不要提醒：

```
#reminder="2027-01-01 -> 2027-12-31 notifyBeforeStart=off notifyBeforeEnd=30d | Renew the subscription"
```

此提醒会在 2027 年 12 月 1 日 09:00 显示其通知。

要在音乐会前一晚收到提醒，并在 90 分钟前再次提醒：

```
#reminder="2027-03-18 20:00 notifyBeforeStart=1d | Concert tomorrow evening"
#reminder="2027-03-18 20:00 notifyBeforeStart=1h30m | Leave for the concert"
```

要在每周一、周三和周五 08:45 收到提醒，且*延后*建议 5 分钟：

```
#reminder="2027-01-04 08:45 RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR snooze=5m | Stand-up meeting"
```

要在每年 3 月 7 日 09:00 收到提醒，即生日前一周：

```
#reminder="1990-03-14 RRULE:FREQ=YEARLY notifyBeforeStart=7d | Buy a gift for John"
```

要在域名到期前 30 天收到提醒，并在*忽略*后请求下一个到期日期：

```
#reminder="2027-06-30 notifyBeforeStart=30d askForReschedule | Renew the domain name"
```

要收到一个会一直留在屏幕上直到你关闭的 toast 提醒：

```
#reminder="2027-03-16 08:00 priority=high | Take the medication"
```

要在通知标题前加一个词，请添加 `#notificationGroup` 标签。在标题为“Electricity”的笔记上，这些标签会在 3 月 22 日 09:00 显示通知*Bills: Electricity*：

```
#reminder="2027-03-25 notifyBeforeStart=3d | Pay the electricity bill"
#notificationGroup=Bills
```

要为父笔记下的所有笔记设置相同的分组，请在父笔记上添加 `#notificationGroup(inheritable)=Bills`。

## 开始和结束的通知

一个提醒可以为事件显示两个通知：一个关于开始，一个关于结束。`notifyBeforeStart` 和 `notifyBeforeEnd` 选项接受相同的值：

| 值 | 通知 |
| --- | --- |
| `on` | 在事件开始时，或结束时。 |
| 时长，例如 `10m` 或 `1d` | 提前该时长。 |
| `off` | 无通知。 |

没有 `notifyBeforeStart` 时，关于开始的通知会在事件开始时到来。除非添加 `notifyBeforeEnd`，否则结束没有通知。如果两个选项都是 `off`，提醒不显示通知。

`notifyBeforeEnd` 仅适用于有结束时间的事件：箭头之后的部分，或日历事件的 `#endDate` 或 `#endTime` 标签。对于没有结束时间的事件，Trilium 会忽略此选项。当开始没有时间时，事件需要在其开始日期之后有一个结束日期，且 Trilium 不使用结束中的时间。此时它会从事件最后一天的 09:00 开始计算关于结束的通知，这也是没有时间的提醒显示的时间。

没有描述时，通知的文本会说明它关于什么：

| 提醒通知关于 | 通知 | 文本 |
| --- | --- | --- |
| 仅开始 | 关于开始 | *Scheduled for Mar 16, 2027, 10:00 AM.* |
| 开始和结束 | 关于开始 | *Starts at Mar 16, 2027, 10:00 AM.* |
| 开始和结束，或仅结束 | 关于结束 | *Ends at Mar 16, 2027, 11:30 AM.* |

当提醒没有时间时，文本只有日期，例如 *Ends on Dec 31, 2027.* 日期格式遵循 <a class="reference-link" href="../UI%20Elements/Options.md">选项</a> → *语言和地区* → *日期和数字格式*。

有描述时，仅通知开始的提醒只显示描述。如果提醒还通知结束，则每个通知先显示表中的文本，然后显示描述，以便你可以区分这两个通知。

## 优先级

`priority` 选项设置提醒的通知要求的关注程度：

| 优先级 | 通知 |
| --- | --- |
| `low` | 仅出现在通知面板中，没有 toast 也没有声音。 |
| `medium` | 显示 toast 10 秒，并带声音。这是默认值。 |
| `high` | 显示一个会一直留在屏幕上直到你关闭的 toast。 |

已启用的通知渠道会转发提醒的通知，无论其优先级如何，例如通过电子邮件。有关更多信息，请参阅 <a class="reference-link" href="Notification%20channels.md">通知渠道</a>。

提醒的两个通知（关于开始的和关于结束的）优先级相同。

如果你在提醒的某个通知等待回应时更改优先级，该通知会保持其优先级。新优先级从提醒的下一个通知开始生效。

## 重复提醒

要重复提醒，请添加以 `RRULE:` 开头的规则。在日历事件上，规则是 `#recurrence` 标签的值，<a class="reference-link" href="../../Collections/Calendar.md">日历</a>的*重复*下拉列表会为你写入它。在任务上，规则是 `#taskRecurrence` 标签的值，任务详情中的*重复*会写入它。

提醒支持此下拉列表创建的规则：

| 规则 | 重复 |
| --- | --- |
| `RRULE:FREQ=DAILY` | 每天。 |
| `RRULE:FREQ=WEEKLY` | 每周，在该日期所在的星期几。 |
| `RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR` | 每周一、周三和周五。 |
| `RRULE:FREQ=WEEKLY;INTERVAL=2` | 每两周。 |
| `RRULE:FREQ=MONTHLY` | 每月，在该日期所在的日。 |
| `RRULE:FREQ=YEARLY` | 每年，在该日期。 |
| `RRULE:FREQ=WEEKLY;COUNT=10` | 每周，共 10 次。 |
| `RRULE:FREQ=DAILY;UNTIL=20271231T235959` | 每天，直到 2027 年 12 月 31 日结束。 |

`BYDAY` 的日期是 `MO`、`TU`、`WE`、`TH`、`FR`、`SA` 和 `SU`。

`RRULE:` 前缀是必需的。在 `#reminder` 的值中，没有它的规则会像 Trilium 无法识别的任何单词一样被忽略，提醒只会出现一次。

其他规则尚不能提醒，例如“每月的第二个星期二”、写入了 `EXDATE` 例外的规则，或没有 `RRULE:` 前缀的 `#recurrence` 标签。日历仍会显示此类事件。当你为提醒保存此类规则时，Trilium 会显示通知*尚不支持此笔记提醒的重复规则*。但是，规则是更早写入的事件不会显示此通知。如果重复事件不提醒，请检查其 `#recurrence` 标签是否以 `RRULE:` 开头。

重复提醒一次只显示一个通知。当你忽略它时，只有该日期完成，下一个日期照常提醒。如果你在下一个日期之前没有回应通知，下一个日期会替换它。

日历事件会跳过其 `#recurrenceException` 标签的日期（<a class="reference-link" href="../../Collections/Calendar.md">日历</a>中的*跳过发生*会添加它们），其提醒也会跳过它们。跳过已显示通知的日期会撤回该通知。这些标签仅适用于事件的 `#reminder` 标志，不适用于写在 `#reminder` 值中的提醒，也不适用于到期日期。

每月在 29 日、30 日或 31 日重复的提醒会跳过没有该日的月份。每年在 2 月 29 日重复的提醒只在闰年出现。

## 日历事件的提醒

在<a class="reference-link" href="../../Collections/Calendar.md">日历</a>的事件上，`#reminder` 标志使用事件的日期，来自其 `#startDate`、`#startTime`、`#endDate`、`#endTime` 和 `#recurrence` 标签。当你在日历中移动事件时，提醒会随之移动。该标志在日历之外也有效，适用于任何定义了 `#startDate` 的笔记。

此类提醒的选项是其自身的标签。日历中事件的弹出窗口会为你设置最常见的选项：*提醒*和*结束时提醒*及其时间、*请求重新安排*和*优先级*，其中*普通*为 `medium`。*跟踪进行中的进度*是即将推出的功能，因此弹出窗口还没有它。

| 标签 | 描述 |
| --- | --- |
| `#reminder:notifyBeforeStart` | 关于开始的通知何时到来：`on` 表示开始本身，时长如 `1d` 表示提前一天，或 `off` 表示无通知。要通知多次，请多次添加此标签，例如 `7d` 和 `on` 表示提前一周和开始时。 |
| `#reminder:notifyBeforeEnd` | 添加关于事件结束的通知：`on` 表示结束本身，或提前的时长。此标签也可以多次添加。 |
| `#reminder:priority` | 通知的优先级：`low`、`medium` 或 `high`。 |
| `#reminder:snooze` | *延后*打开的列表中*自定义*的起始时长。 |
| `#reminder:askForReschedule` | 在你按下*忽略*后请求新日期。新日期会移动事件。 |
| `#reminder:description` | 通知的文本。 |
| `#reminder:trackOngoingProgress` | 即将推出的功能，将显示事件已进行了多久。目前尚无效果。 |

### 日历中每个事件的提醒

要使日历中的每个事件都提醒，请在日历的设置中，在*提醒范围*下打开*每个事件的开始*或*每个事件的结束*（请参阅 <a class="reference-link" href="../../Collections/Calendar.md">日历</a>）。这些开关会向日历笔记添加 `#reminder` 标签并使其可继承。*日历属性*对话框的*提醒默认值*部分有相同的开关，还会为所有事件设置通知时间、标题前缀、优先级和其他选项。

这些标签也可以手动添加到日历笔记，作为可继承标签（请参阅 <a class="reference-link" href="../../Advanced%20Usage/Attributes/Attribute%20Inheritance.md">属性继承</a>）。例如，对于生日日历：

```
#reminder(inheritable)
#reminder:notifyBeforeStart(inheritable)=1d
#notificationGroup(inheritable)=Birthday
```

3 月 14 日每年重复的事件“John Smith”随后会在每年 3 月 13 日 09:00 显示通知*Birthday: John Smith*。

当你添加 `#reminder` 时已经结束的事件不会提醒，因此将其添加到现有日历不会为其过去的事件显示通知。

要阻止单个事件提醒，请向其笔记添加 `#reminder=off`。

要仅跳过单个事件的两个通知之一，请向其笔记添加 `#reminder:notifyBeforeStart=off` 或 `#reminder:notifyBeforeEnd=off`。`off` 标签在任何位置都生效：如果日历有该标签，事件笔记上的时长不会再次启用该通知。

## 到期日期

Trilium 可以在任务到期时通知你。通知会说明时间，例如 *Due on Dec 25, 2026.* 在按下 <span class="tn-icon bx bx-bell"></span> 铃铛后打开的面板中，它会显示剩余时间以及日期，例如 *Due in 3 days (Dec 25, 2026)*。在到期日期时，这会变为橙色的 *Due now*。之后，已过去的时间会以红色显示，例如 *2 hours overdue (since Dec 25, 2026, 02:30 PM)*。延后通知不会移动到期日期，因此通知再次出现时可能已经逾期。

除了*延后*和*忽略*，通知还有一个设置任务状态的按钮。请参阅下方的[设置任务状态](#setting-the-state-of-a-task)。

新的<a class="reference-link" href="../../Collections/Task%20List.md">任务列表</a>会通知其所有任务的到期日期。你可以在其选项中关闭整个列表的通知，或在任务详情中关闭单个任务的通知。有关更多信息，请参阅 <a class="reference-link" href="../../Collections/Task%20List.md">任务列表</a>。

这些设置使用 `#due` 标志。它适用于任何定义了 `#dueDate` 的笔记，并使用笔记的 `#dueDate`、`#dueTime` 和 `#taskRecurrence` 标签。当你更改任务的到期日期时，通知会随之移动。

对于其他笔记，请在标签中指定日期，方式与 `#reminder` 相同：

```
#due="2026-12-25 notifyBeforeStart=1d RRULE:FREQ=MONTHLY | Pay the invoice"
```

此到期日期会在每月 24 日 09:00 显示通知。

`#due` 标志的选项是其自身的标签：

| 标签 | 描述 |
| --- | --- |
| `#due:notifyBeforeStart` | 通知何时到来：`on` 表示到期日期本身，时长如 `1d` 表示提前一天，或 `off` 表示无通知。要通知多次，请多次添加此标签。 |
| `#due:priority` | 通知的优先级：`low`、`medium` 或 `high`。 |
| `#due:snooze` | *延后*打开的列表中*自定义*的起始时长。 |
| `#due:askForReschedule` | 在你按下*忽略*后请求新的到期日期。 |
| `#due:description` | 通知在到期日期下方显示的文本。 |

到期日期没有结束时间。因此，箭头之后的结束、`notifyBeforeEnd` 和 `trackOngoingProgress` 不能与它一起使用。

要阻止单个任务在其任务列表通知每个任务时通知，请向该任务的笔记添加 `#due=off`。

## 任务的提醒

已完成或已取消的任务不显示通知，无论是其到期日期还是其他提醒。这适用于任何带有 `#taskState` 标签的笔记，当其状态为*已取消*或算作已完成时。有关状态的更多信息，请参阅 <a class="reference-link" href="../../Advanced%20Usage/Customizing%20to-do%20task%20states.md">自定义待办任务状态</a>。

*   当你完成或取消一个通知正在等待回应的任务时，通知会消失。已延后的通知不会再次出现。
*   当你重新打开任务时，其下一个通知会照常到来。在此期间经过的日期不会显示。
*   对于重复的到期日期，只有当前日期被完成或跳过。任务会在下一个日期再次通知，即使它仍被标记为已完成或已取消。
*   任何其他重复的提醒在任务重新打开之前不显示通知。

## 提醒到期时

当提醒到期时，其通知会显示笔记的标题和提醒的描述。要回应它，请使用其按钮之一：

*   要稍后再次提醒，请按*延后*并在打开的列表中选择时长，从*5 分钟*到*下周*。通知会在该时间后再次出现。*明天*和*下周*会在一天中的同一时间带回它。对于其他时长，请选择*自定义*并设置分钟、小时、天或月的数量。它从提醒的延后时长开始，如果提醒未设置则从 10 分钟开始。月数会在该月的同一天、一天中的同一时间带回通知。数字字段下方会打开一个时长选择器。在字段中，按 <kbd>F4</kbd> 关闭或再次打开选择器，按 <kbd>Page Down</kbd> 或 <kbd>Page Up</kbd> 切换到下一个或上一个单位。
*   当你完成时，按*忽略*。
*   当任务到期时，你还可以按*标记为…*并选择任务的新状态。请参阅下方的[设置任务状态](#setting-the-state-of-a-task)。

在每种情况下，通知都会作为已读条目留在列表中，说明提醒延后到何时，或已被忽略。

如果提醒同时通知开始和结束，它会显示两个通知。每个都有自己的按钮，回应其中一个不会回应另一个。

其他程序也可以回应提醒，请参阅 <a class="reference-link" href="../../Advanced%20Usage/ETAPI%20(REST%20API)/Notifications%20through%20ETAPI.md">通过 ETAPI 发送通知</a>。

要打开笔记，请单击通知。这不会回应提醒，因此通知会保留其按钮。

你可以在任何设备上回应提醒，回应会应用于所有设备。

对于受保护的笔记，通知会隐藏笔记的标题和提醒的描述，直到你进入受保护会话。在此之前，它只显示提醒的日期及其 `#notificationGroup`。

### 设置任务状态

关于任务到期日期的通知有第三个按钮 <span class="tn-icon bx bx-checkbox-checked"></span> *标记为…*。按下它并选择状态，例如*已完成*或*进行中*。Trilium 会设置任务的状态并忽略通知。

在每个状态下，列表会显示选择它时还会发生什么：

*   如果任务重复，*已完成*会完成通知的日期，*已取消*会跳过它。在两种情况下，任务都会移到下一个日期并重新打开。有关更多信息，请参阅 <a class="reference-link" href="../../Collections/Task%20List.md">任务列表</a>。
*   如果关于任务到期日期的其他通知正在等待，它们也可以被忽略。
*   如果任务保持打开，例如使用*进行中*，列表会显示同一到期日期何时会再次通知。这发生在任务有更晚的通知，或你延后的通知时。

在任务移到下一个日期后，会显示一条包含该日期的消息，并带有*撤销*按钮。*撤销*会恢复任务，但通知保持已忽略。

关于 `#due` 标签中日期（例如 `#due="2026-12-25"`）的通知没有此按钮，因为该日期与任务的到期日期是分开的。

### 将提醒移到新日期

使用 `askForReschedule` 选项时，按下*忽略*会打开*重新安排提醒*对话框。在其顶部，*为此提醒更新计划*开关处于打开状态。其下方是[提醒对话框](#the-reminders-dialog)的*开始日期*和*结束日期*字段，没有其他字段。选择新的开始并按*保存*。Trilium 会忽略通知并将新日期写入标签，提醒会在该日期再次出现。

要在不设置新日期的情况下忽略提醒，请关闭*为此提醒更新计划*并按*保存*。开关关闭时，日期字段会隐藏。如果你改为关闭对话框，提醒不会被忽略：其通知会带着按钮留在列表中，以便你稍后回应。

对于有结束时间的提醒，*结束日期*字段为空，其占位符显示新的开始加上提醒的长度。如果你将字段留空，结束会按与开始相同的幅度移动，因此长度保持不变。要为提醒设置另一个结束，请在字段中设置它。

当提醒同时通知开始和结束时，Trilium 只会在你忽略最后安排的通知后才请求新日期。这通常是关于结束的通知。延后通知不会改变哪一个会请求。另一个通知如果当时被延后，不会再次出现，因为新日期使提醒成为一个新的提醒。

如果新的开始已经过去，Trilium 会说明这一点，对话框保持打开，以便你选择另一个日期。在接受到新日期之前，提醒不会被忽略。当你只更改结束时，例如延长已经开始的事件，新的结束不能已经过去。如果提醒无法移到新日期，对话框也会保持打开。例如，对于开始和结束日期保存在同一标签中的日历事件，当新日期会使其在另一天结束时就会发生这种情况。在不更改日期的情况下按*保存*会忽略提醒并保留其日期，与关闭开关相同。

这对于跟踪到期日期很有用，例如域名或护照等文件的到期日期。当提醒到来时，续期，然后按*忽略*。对话框会询问你新的到期日期，因此你不必自己编辑笔记。

对于日历事件，新日期也会移动事件，以及使用其日期的其他提醒。对于任务的到期日期，它会更改任务的到期日期。重复提醒不会请求新日期，因为其下一个日期已经设置。

如果其他笔记使用日历事件的日期，*忽略*不会请求新日期，因为新日期也会移动那些笔记。当事件有子笔记并在可继承标签中保存其日期，或另一个笔记使用 `template` 或 `inherit` 关系使用该事件时，就是这种情况。要移动事件和那些笔记，请在日历或其属性中更改其日期。

### Trilium 关闭期间到期的提醒

如果提醒到期时 Trilium 已关闭或计算机处于睡眠状态，则在你下次打开 Trilium 时会显示该提醒。不会为每个提醒显示 toast 和声音，而是由一个 toast 说明有多少提醒在等待。此 toast 不计入 `low` 优先级的提醒。对于重复提醒，只显示最新的日期。

如果你使用同步服务器，可以在其上配置通知渠道。这些渠道会转发所有提醒，例如通过电子邮件，或通过 webhook 作为手机上的推送通知，即使你的设备上 Trilium 已关闭。有关更多信息，请参阅 <a class="reference-link" href="Notification%20channels.md">通知渠道</a>。

在其通知时间之后添加的提醒会立即出现在通知面板中，只要事件尚未开始，或者如果它有结束时间则尚未结束。对于没有时间的提醒，这在其当天结束之前都有效。例如，在几小时后开始的事件前一天设置的提醒会立即出现。

## 更改或移除提醒

要更改或移除提醒，请使用[提醒对话框](#the-reminders-dialog)，或更改或删除其标签。

当你更改提醒的日期、时间、重复方式，或使用 `notifyBeforeStart` 或 `notifyBeforeEnd` 更改其通知时间时，Trilium 会将其视为新提醒。之前的*延后*或*忽略*随后不再适用于它。对于关于结束的通知，当你更改事件的结束时也会发生这种情况。如果旧提醒正在等待回应，其通知会被一个说明*此提醒已更改*的条目替换。

当你移除提醒、归档其笔记，或在设置中更改时区时，也会出现相同的条目。

## 查找提醒

要在一个列表中查看所有笔记的提醒，请打开<a class="reference-link" href="Reminder%20list.md">提醒列表</a>。

要查找在某个日期或某个日期范围内有提醒的笔记，请在搜索中使用 `note.hasReminderFor()`。例如，`note.hasReminderFor(TODAY -> TODAY+6)` 会查找未来七天内有提醒的笔记。要查找在某个日期到期的笔记，请使用 `note.isDueOn()`。有关更多信息，请参阅 <a class="reference-link" href="../Navigation/Search.md">搜索</a>。

在桌面上的<a class="reference-link" href="../UI%20Elements/Note%20Tree.md">笔记树</a>中，有提醒的笔记标题后会跟随一个 <span class="tn-icon bx bx-alarm"></span> 图标。图标的颜色显示提醒的状态：

| 颜色 | 状态 |
| --- | --- |
| 绿色 | 提醒已设置，正在等待其下一个通知。 |
| 红色 | 通知时间已过，且提醒尚未延后或忽略。 |
| 黄色 | 提醒已延后。 |
| 灰色 | 提醒已忽略。 |

图标的提示会给出通知的日期和时间。使用 `notifyBeforeStart=1d` 时，这是事件的前一天。对于已延后的提醒，提示还会给出提醒再次出现的时间。

如果笔记有多个提醒，图标会显示最需要关注的那个：红色，然后是黄色、绿色和灰色。已忽略的重复提醒是绿色，因为它正在等待下一个日期。当笔记的所有提醒都关闭，或你是在其事件之后添加它们时，笔记没有图标。任务的到期日期在通知开启时具有相同的图标。已完成或已取消的任务没有图标，除非其到期日期重复。

## 脚本中的提醒

[脚本](../../Scripting.md)可以使用四个方法创建、查找和移除提醒。前端和后端脚本具有相同的方法。在前端脚本中，每个方法返回一个 promise，因此请在其前使用 `await`。

*   `api.createReminder(noteId, fields)` 向笔记添加提醒，作为 `#reminder` 标签，或添加到期日期，作为 `#due` 标签。
*   `api.searchForReminders(range, options)` 返回在某个日期范围内有日期的提醒。
*   `api.getReminders(noteId)` 返回笔记的提醒。
*   `api.removeReminder(reminder)` 移除其他方法之一返回的提醒。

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

笔记会获得标签 `#reminder="2027-03-16 14:30 notifyBeforeStart=30m | Dentist appointment"`。如果笔记已有一个具有相同日期、时间和重复方式且在相同时间之一通知的提醒，则会更改该提醒，而不是添加第二个。

提醒的字段是：

| 字段 | 描述 |
| --- | --- |
| `class` | `"reminder"`，或对于到期日期为 `"due"`。默认是 `"reminder"`。到期日期没有结束时间，因此不接受 `endDate`、`endTime`、`notifyBeforeEndMinutes` 和 `trackOngoingProgress`。 |
| `startDate` | 日期，例如 `2027-03-16`。它是必需的。对于重复提醒，这是其第一个日期。 |
| `startTime` | 时间，例如 `14:30`。 |
| `endDate`、`endTime` | 事件的结束。 |
| `recurrence` | 重复提醒的规则，例如 `RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR`。 |
| `description` | 通知的文本。 |
| `notifyBeforeStartMinutes` | 通知在开始前多少分钟到来。默认是 `0`，即开始本身。`false` 跳过此通知。1,440 分钟是一天，因此 `1440` 表示前一天同一时间。 |
| `notifyBeforeEndMinutes` | 关于结束的通知在结束前多少分钟到来，`0` 表示结束本身。默认是 `false`，表示没有关于结束的通知。提醒需要结束时间。 |
| `priority` | `"low"`、`"medium"` 或 `"high"`。默认是 `"medium"`。 |
| `snoozeMinutes` | *延后*打开的列表中*自定义*的起始分钟数。 |
| `askForReschedule` | `true` 表示在*忽略*后请求新日期。 |
| `trackOngoingProgress` | 即将推出的功能，将显示事件已进行了多久。目前尚无效果。 |

要从后端脚本列出未来七天的提醒：

```javascript
const reminders = await api.searchForReminders("TODAY -> TODAY+6");

for (const reminder of reminders) {
    const note = await api.getNote(reminder.noteId);
    api.log(reminder.occurrence.date + " " + note.title);
}
```

范围的写法与搜索中 `note.hasReminderFor()` 的值相同。每个结果都有提醒的字段和一个 `occurrence`，即找到的日期。重复提醒只出现一次，带有其在范围内的第一个日期。同时通知开始和结束的提醒出现两次，每个通知一次。结果的 `notifyBefore` 字段是 `"start"` 或 `"end"`。如果笔记是已完成或已取消的任务，则当提醒不显示通知时，结果的 `isSuppressed` 字段为 `true`。选项有：

*   `class` 使用 `"reminder"` 仅返回提醒，或使用 `"due"` 仅返回到期日期。没有它时，两者都返回。
*   `includeDismissed: true` 还会返回已忽略的日期。
*   `includeAdvanceNotification: true` 还会在计算出的通知时间查找提醒：开始减去 `notifyBeforeStartMinutes`，或结束减去 `notifyBeforeEndMinutes`。
*   `startsAfter` 为每个提醒返回在给定时间之后开始的第一个日期。例如，`startsAfter: "NOW"` 返回每个提醒的下一个日期，并跳过已经开始的事件。`NOW` 和 `TODAY` 遵循运行脚本的设备的时钟，当你从服务器在浏览器中打开 Trilium 时，该设备就是服务器。

要从后端脚本移除当前笔记的所有提醒：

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

一个笔记可以为同一个提醒有两个标签，例如两个具有相同日期和时间的标签。只使用第一个，移除它会启用第二个。因此，示例在每次移除后重新读取提醒。移除日历事件的提醒会保留事件的日期。如果事件从其日历获得提醒，则会向事件添加 `#reminder=off`。同样，任务会保留其到期日期，如果其任务列表通知每个任务，则会获得 `#due=off`。

如果方法无法完成所请求的操作，它会抛出一个错误，其消息说明原因，例如 `invalid-date`。有关每个方法、选项和错误，请参阅<a class="reference-link" href="../../Scripting/Script%20API/Frontend%20API.md">前端 API</a>和<a class="reference-link" href="../../Scripting/Script%20API/Backend%20API.md">后端 API</a>。

> [!WARNING]
> 提醒的描述像任何提醒一样存储在标签中，因此即使在受保护的笔记上也不会被加密。此外，作为自定义请求处理程序运行并创建提醒的脚本，允许任何能访问其地址的人在你的所有设备上显示通知，并将其发送到你的通知渠道。

## 配置

要更改提醒的设置，请转到 <a class="reference-link" href="../UI%20Elements/Options.md">选项</a> → *通知*，找到*提醒*卡片。这些设置适用于你的所有设备。

*   *时区*：所有提醒的日期和时间的时区。Trilium 会根据你打开它的第一台设备的时区自动设置它。你的所有设备都使用此时区，即使它们位于另一个时区。未设置时区时，不显示任何提醒。
*   *全天提醒*：没有时间的提醒显示的时间。默认是 09:00。

要禁用所有提醒，请在*通知类别*卡片中禁用*提醒*。当你再次启用它时，在此期间到期的提醒会出现在通知面板中。

## AI 对话中的提醒

当*笔记访问*开启时，你可以要求 AI 对话提醒你某事、列出你的提醒、延后或忽略正在等待的提醒，或移除提醒。你还可以要求在任务到期时或事件结束时通知，或设置优先级。在每次更改之前，对话会请求你的批准，除非其权限模式允许更改在不询问的情况下运行。有关更多信息，请参阅 <a class="reference-link" href="../../AI.md">AI</a>。

对于日历事件，AI 会区分两种请求：

*   “在团建活动前一天提醒我”会为事件设置其自己的提醒。此提醒会随事件移动。
*   “明天提醒我团建活动”会在事件笔记上为明天添加一个单独的提醒。事件保留其日期。

AI 不会更改受保护的笔记，因此无法向受保护的笔记添加提醒。

## 由导入、脚本和 AI 添加的提醒

任何可以向你的笔记添加标签的东西也可以添加提醒，例如脚本，或使用 <a class="reference-link" href="../../Advanced%20Usage/ETAPI%20(REST%20API).md">ETAPI (REST API)</a> 的程序。脚本还可以使用上文*脚本中的提醒*中描述的方法。导入和 AI 模型有限制：

*   开启*安全导入*的导入会将归档的提醒标签（包括 `#due`）保存为禁用状态，带有 `disabled:` 前缀，例如 `#disabled:reminder`（请参阅 <a class="reference-link" href="../Active%20content.md">活动内容</a>）。但是，导入到会提醒的日历中的笔记会像其其他事件一样提醒。同样，导入到通知每个任务的任务列表中的任务也会通知。
*   AI 模型作为属性设置的提醒标签也会保存为禁用状态。要创建或移除提醒，AI 会改用其提醒工具，如上文*AI 对话中的提醒*中所述。

要启用已禁用的提醒，请编辑其标签并移除 `disabled:` 前缀。

## 限制

*   提醒显示在 Trilium 内部，而不是作为操作系统的通知。在移动应用上，它们仅在应用打开时显示。
*   通知面板中最多可同时有 100 个提醒等待回应，包括已延后的。同时通知开始和结束的提醒在其两个通知都等待时计为两个。这不限制你可以创建多少个提醒。当更多提醒到期时，Trilium 会显示通知*更多提醒已到期*。要查看其他提醒，请忽略面板中的一些提醒。
*   带有 `#template` 标签的[已归档笔记](../Notes/Archived%20Notes.md)和[模板](../../Advanced%20Usage/Templates.md)不会提醒。