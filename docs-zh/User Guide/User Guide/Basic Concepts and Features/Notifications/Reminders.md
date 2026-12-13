# 提醒

提醒会在你为笔记设置的日期和时间显示通知，例如用于预约、截止日期或生日。对于有结束时间的事件，提醒还可以显示关于结束的通知。

通知会显示在按下 <span class="tn-icon bx bx-bell"></span> 铃铛后打开的面板中，同时还会显示一个带声音的浮层提示。它会一直留在面板中，直到你作出回应。你的每台设备都会自行显示提醒，因此它们也能离线工作。有关通知的更多信息，请参见<a class="reference-link" href="../Notifications.md">通知</a>。

## 创建提醒

对于定义了 `#startDate` 的日历事件，添加 `#reminder` 标志。通知随后会在事件开始时出现。

对于其他笔记，在标签中指定日期：

```
#reminder="2027-03-16 09:00"
```

在 2027 年 3 月 16 日 09:00，Trilium 会显示一条带有笔记标题的通知。有关添加标签的更多信息，请参见<a class="reference-link" href="../../Advanced%20Usage/Attributes/Labels.md">标签</a>。

一条笔记可以有多个提醒。为每个提醒各添加一个 `#reminder` 标签。

> [!WARNING]
> 提醒存储在标签中，即使是在[受保护的笔记](../Notes/Protected%20Notes.md)上，标签也不会被加密。对于受保护的笔记，设置为*发送公开文本*的通知渠道还会发送提醒的日期及其 `#notificationGroup`。[共享笔记](../../Advanced%20Usage/Sharing.md)的标签也能被其访问者读取。因此，建议不要在提醒中写入私人信息。

## 编写提醒

`#reminder` 的值按以下顺序包含这些部分：

```
#reminder="<date> <time> -> <end> <options> | <description>"
```

只有日期是必需的。其他每个部分都可以省略。

*   **日期**：年、月、日，例如 `2027-03-16`。
*   **时间**：24 小时制的时间，例如 `09:00` 或 `17:30`。没有时间的提醒会在 09:00 显示，这可以在设置中更改。
*   **结束**：事件的结束，位于箭头之后，例如 `-> 10:30`，或对于另一天结束的情况为 `-> 2027-03-18 17:00`。箭头也可以写作 `→`。
*   **选项**：改变提醒工作方式的词，用空格分隔。参见下表。
*   **描述**：`|` 字符之后的文本，它会成为通知的文本。没有描述时，通知会显示提醒的日期和时间。

| 选项 | 示例 | 描述 |
| --- | --- | --- |
| `notifyBeforeStart` | `notifyBeforeStart=1d` | 提前给定的时长显示关于开始的通知。使用 `off` 时，开始没有通知。 |
| `notifyBeforeEnd` | `notifyBeforeEnd=on` | 添加关于事件结束的通知：使用 `on` 时在结束时，或提前给定的时长。 |
| `priority` | `priority=high` | 通知要求的关注程度：`low`、`medium` 或 `high`。参见下方的*优先级*。 |
| `snooze` | `snooze=30m` | *稍后提醒*按钮建议的时长。没有它时，会建议设置中的*默认稍后提醒*。 |
| `askForReschedule` | `askForReschedule` | 在你按下*忽略*后询问新日期。参见下方的*将提醒移到新日期*。 |
| `RRULE:` | `RRULE:FREQ=WEEKLY` | 重复提醒。参见下方的*重复提醒*。 |

时长是一个数字后跟 `m` 表示分钟、`h` 表示小时或 `d` 表示天，例如 `15m`、`2h` 或 `1d`。单位可以组合，例如 `1h30m` 或 `1d12h`。在 `#reminder` 的值内部，书写时长时不要带空格：`1h30m`，而不是 `1h 30m`。

Trilium 会忽略它不认识的词，因此拼写错误的选项不会产生效果。如果 Trilium 完全无法读取某个提醒，例如因为其日期不存在，它会在你保存标签后立即显示通知*无法读取此笔记的提醒*。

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

要在截止日期前一天的 09:00 收到提醒：

```
#reminder="2027-03-20 notifyBeforeStart=1d | Send the report"
```

要在 10:00 至 11:30 的会议开始前 10 分钟收到提醒，并在会议结束时再次收到提醒：

```
#reminder="2027-03-16 10:00 -> 11:30 notifyBeforeStart=10m notifyBeforeEnd=on"
```

要在订阅结束前 30 天收到提醒，而在开始时没有提醒：

```
#reminder="2027-01-01 -> 2027-12-31 notifyBeforeStart=off notifyBeforeEnd=30d | Renew the subscription"
```

此提醒会在 2027 年 12 月 1 日 09:00 显示其通知。

要在音乐会前一晚收到提醒，并在 90 分钟前再次收到提醒：

```
#reminder="2027-03-18 20:00 notifyBeforeStart=1d | Concert tomorrow evening"
#reminder="2027-03-18 20:00 notifyBeforeStart=1h30m | Leave for the concert"
```

要在每周一、周三和周五的 08:45 收到提醒，并让*稍后提醒*建议 5 分钟：

```
#reminder="2027-01-04 08:45 RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR snooze=5m | Stand-up meeting"
```

要在每年 3 月 7 日 09:00 收到提醒，即生日前一周：

```
#reminder="1990-03-14 RRULE:FREQ=YEARLY notifyBeforeStart=7d | Buy a gift for John"
```

要在域名到期前 30 天收到提醒，并在*忽略*后询问下一个到期日期：

```
#reminder="2027-06-30 notifyBeforeStart=30d askForReschedule | Renew the domain name"
```

要收到一个会一直留在屏幕上直到你关闭的浮层提示：

```
#reminder="2027-03-16 08:00 priority=high | Take the medication"
```

要在通知标题前加一个词，添加 `#notificationGroup` 标签。在标题为“Electricity”的笔记上，这些标签会在 3 月 22 日 09:00 显示通知*Bills: Electricity*：

```
#reminder="2027-03-25 notifyBeforeStart=3d | Pay the electricity bill"
#notificationGroup=Bills
```

要为父笔记下的所有笔记赋予相同的分组，改为在父笔记上添加 `#notificationGroup(inheritable)=Bills`。

## 关于开始和结束的通知

一个提醒可以为事件显示两条通知：一条关于其开始，一条关于其结束。`notifyBeforeStart` 和 `notifyBeforeEnd` 选项接受相同的值：

| 值 | 通知 |
| --- | --- |
| `on` | 在事件开始时，或在其结束时。 |
| 一个时长，例如 `10m` 或 `1d` | 提前该时长。 |
| `off` | 没有通知。 |

没有 `notifyBeforeStart` 时，关于开始的通知会在事件开始时出现。除非你添加 `notifyBeforeEnd`，否则结束没有通知。如果两个选项都是 `off`，提醒不显示任何通知。

`notifyBeforeEnd` 仅适用于有结束的事件：箭头之后的部分，或日历事件的 `#endDate` 或 `#endTime` 标签。对于没有结束的事件，Trilium 会忽略此选项。当开始没有时间时，事件需要有一个晚于其开始日期的结束日期，并且 Trilium 不会在结束中使用时间。它随后会从事件最后一天的 09:00 开始计算关于结束的通知，这是没有时间的提醒所显示的时间。

没有描述时，通知的文本会说明其内容：

| 提醒通知关于 | 通知 | 文本 |
| --- | --- | --- |
| 仅开始 | 关于开始 | *Scheduled for Mar 16, 2027, 10:00 AM.* |
| 开始和结束 | 关于开始 | *Starts at Mar 16, 2027, 10:00 AM.* |
| 开始和结束，或仅结束 | 关于结束 | *Ends at Mar 16, 2027, 11:30 AM.* |

当提醒没有时间时，文本只有日期，例如*Ends on Dec 31, 2027.*。日期的格式遵循<a class="reference-link" href="../UI%20Elements/Options.md">选项</a> → *语言与地区* → *日期与数字格式*。

有描述时，仅通知开始的提醒只显示描述。如果提醒还通知结束，每条通知会先显示表中的文本，然后显示描述，以便你区分这两条通知。

## 优先级

`priority` 选项设置提醒的通知要求的关注程度：

| 优先级 | 通知 |
| --- | --- |
| `low` | 仅出现在通知面板中，没有浮层提示，也没有声音。 |
| `medium` | 显示 10 秒的浮层提示，并带有声音。这是默认值。 |
| `high` | 显示一个会一直留在屏幕上直到你关闭的浮层提示。 |

已启用的通知渠道会转发提醒的通知，无论其优先级如何，例如通过电子邮件。有关更多信息，请参见<a class="reference-link" href="Notification%20channels.md">通知渠道</a>。

提醒的两条通知（关于开始的和关于结束的）优先级相同。

如果你在提醒的某条通知正在等待回应时更改优先级，该通知会保持其优先级。新的优先级从该提醒的下一条通知开始适用。

## 重复提醒

要重复提醒，添加一条以 `RRULE:` 开头的规则。在日历事件上，该规则是 `#recurrence` 标签的值，<a class="reference-link" href="../../Collections/Calendar.md">日历</a>的*重复*下拉菜单会为你写入该值。

提醒支持此下拉菜单创建的规则：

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

`BYDAY` 的日期为 `MO`、`TU`、`WE`、`TH`、`FR`、`SA` 和 `SU`。

`RRULE:` 前缀是必需的。在 `#reminder` 的值中，没有该前缀的规则会被忽略，就像 Trilium 不认识的任何词一样，提醒只会出现一次。

其他规则尚不能提醒，例如“每月第二个星期二”、带例外的规则，或没有 `RRULE:` 前缀的 `#recurrence` 标签。日历仍会显示这样的事件。当你为提醒保存这样的规则时，Trilium 会显示通知*尚不支持此笔记的提醒重复规则*。但是，规则是更早写入的事件不会显示此通知。如果重复事件不提醒，请检查其 `#recurrence` 标签是否以 `RRULE:` 开头。

重复提醒一次只显示一条通知。当你忽略它时，只有该日期完成，下一个日期会照常提醒。如果你在下一个日期之前没有回应通知，下一个日期会替换它。

每月在 29 日、30 日或 31 日重复的提醒会跳过没有该日的月份。每年在 2 月 29 日重复的提醒只在闰年出现。

## 日历事件的提醒

在<a class="reference-link" href="../../Collections/Calendar.md">日历</a>的事件上，`#reminder` 标志使用事件的日期，来自其 `#startDate`、`#startTime`、`#endDate`、`#endTime` 和 `#recurrence` 标签。当你在日历中移动事件时，提醒会随之移动。该标志在日历之外也有效，适用于任何定义了 `#startDate` 的笔记。

此类提醒的选项是它们自己的标签：

| 标签 | 描述 |
| --- | --- |
| `#reminder:notifyBeforeStart` | 关于开始的通知何时出现：`on` 表示在开始时，一个时长如 `1d` 表示提前一天，或 `off` 表示没有通知。要多次收到通知，多次添加此标签，例如 `7d` 和 `on` 表示提前一周和在开始时。 |
| `#reminder:notifyBeforeEnd` | 添加关于事件结束的通知：`on` 表示在结束时，或提前一个时长。此标签也可以多次添加。 |
| `#reminder:priority` | 通知的优先级：`low`、`medium` 或 `high`。 |
| `#reminder:snooze` | *稍后提醒*按钮建议的时长。 |
| `#reminder:askForReschedule` | 在你按下*忽略*后询问新日期。新日期会移动事件。 |
| `#reminder:description` | 通知的文本。 |

### 日历中每个事件的提醒

要让日历中的每个事件都提醒，将标签添加到日历笔记并使其可继承（参见<a class="reference-link" href="../../Advanced%20Usage/Attributes/Attribute%20Inheritance.md">属性继承</a>）。例如，对于生日日历：

```
#reminder(inheritable)
#reminder:notifyBeforeStart(inheritable)=1d
#notificationGroup(inheritable)=Birthday
```

3 月 14 日一个每年重复的“John Smith”事件随后会在每年 3 月 13 日 09:00 显示通知*Birthday: John Smith*。

在你添加 `#reminder` 时已经结束的事件不会提醒，因此将其添加到现有日历不会为其过去的事件显示通知。

要阻止单个事件提醒，在其笔记上添加 `#reminder=off`。

要仅跳过单个事件两条通知中的一条，在其笔记上添加 `#reminder:notifyBeforeStart=off` 或 `#reminder:notifyBeforeEnd=off`。`off` 标签在任何位置都生效：如果日历有该标签，事件笔记上的时长不会再次启用该通知。

## 提醒到期时

当提醒到期时，其通知会显示笔记的标题和提醒的描述。要回应它，使用其按钮之一：

*   要稍后再次收到提醒，按下*稍后提醒*。保留建议的时长或输入另一个，例如 `10m`、`2h` 或 `1d`。通知会在该时间后回来。
*   当你完成时，按下*忽略*。

无论哪种方式，通知都会作为已读条目留在列表中，说明提醒被稍后提醒到何时，或它已被忽略。

如果提醒通知开始和结束，它会显示两条通知。它们各有自己的按钮，回应其中一条不会回应另一条。

其他程序也可以回应提醒，参见<a class="reference-link" href="../../Advanced%20Usage/ETAPI%20(REST%20API)/Notifications%20through%20ETAPI.md">通过 ETAPI 发送通知</a>。

要打开笔记，点击通知。这不会回应提醒，因此通知会保留其按钮。

你可以在你的任何设备上回应提醒，回应会应用于所有设备。

对于受保护的笔记，通知会隐藏笔记的标题和提醒的描述，直到你进入受保护会话。在此之前，它只显示提醒的日期及其 `#notificationGroup`。

### 将提醒移到新日期

使用 `askForReschedule` 选项时，Trilium 会在你按下*忽略*后询问新日期。像在标签中一样输入日期，例如 `2028-06-30`，如有需要可带时间。Trilium 会将新日期写入标签，提醒会在该日期再次出现。要让提醒保持已忽略状态，改为关闭提示。

当提醒通知开始和结束，Trilium 只会在你忽略最后安排的通知后询问新日期。这通常是关于结束的通知。稍后提醒某条通知不会改变哪一条来询问。新日期是事件的新开始，结束会移动相同的量。另一条通知如果当时处于稍后提醒状态，不会回来，因为新日期使提醒成为一个新的提醒。

如果提醒无法移到该日期，Trilium 会说明并询问另一个日期。例如，对于开始和结束日期保存在同一标签中的日历事件，当新日期会使其在另一天结束时，就会发生这种情况。保留提示显示的日期会使提醒保持已忽略状态，与关闭提示相同。

这对于跟踪到期日期很有用，例如域名或护照等文件的到期日期。当提醒出现时，续期，然后按下*忽略*。提示会询问你新的到期日期，因此你不必自己编辑笔记。

对于日历事件，新日期也会移动事件，以及使用其日期的其他提醒。重复提醒不会询问新日期，因为其下一个日期已经设定。

如果其他笔记使用日历事件的日期，*忽略*不会询问新日期，因为新日期也会移动那些笔记。当事件有子笔记并在可继承标签中保留其日期，或另一条笔记使用 `template` 或 `inherit` 关系使用该事件时，就是这种情况。要移动事件和那些笔记，在日历中或其属性中更改其日期。

### 在 Trilium 关闭期间到期的提醒

如果提醒到期时 Trilium 已关闭，或计算机处于睡眠状态，提醒会在你下次打开 Trilium 时显示。不会为每个提醒显示浮层提示和声音，而是由一个浮层提示说明有多少提醒在等待。此浮层提示不计入 `low` 优先级的提醒。对于重复提醒，只显示最新的日期。

如果你使用同步服务器，可以在其上配置通知渠道。渠道会转发所有提醒，例如通过电子邮件，或通过 webhook 作为你手机上的推送通知，即使你的设备上 Trilium 已关闭。有关更多信息，请参见<a class="reference-link" href="Notification%20channels.md">通知渠道</a>。

你在通知时间之后添加的提醒会立即出现在通知面板中，只要事件尚未开始，或如果它有结束则尚未结束。对于没有时间的提醒，这在其当天结束前有效。例如，在几小时后开始的事件前一天添加的提醒会立即出现。

## 更改或移除提醒

当你更改提醒的日期、时间、重复，或使用 `notifyBeforeStart` 或 `notifyBeforeEnd` 更改其通知时间时，Trilium 会将其视为新的提醒。先前的*稍后提醒*或*忽略*随后不再适用于它。对于关于结束的通知，当你更改事件的结束时也会发生这种情况。如果旧提醒正在等待回应，其通知会被一个说明*此提醒已更改*的条目替换。

当你移除提醒、归档其笔记，或更改设置中的时区时，也会出现相同的条目。

## 查找提醒

要查找在某个日期或某个日期范围内有提醒的笔记，在搜索中使用 `note.reminder`。例如，`note.reminder = TODAY -> TODAY+6` 查找未来七天内带有提醒的笔记。有关更多信息，请参见<a class="reference-link" href="../Navigation/Search.md">搜索</a>。

## 脚本中的提醒

[脚本](../../Scripting.md)可以用四个方法创建、查找和移除提醒。前端和后端脚本具有相同的方法。在前端脚本中，每个方法返回一个 promise，因此在其前面使用 `await`。

*   `api.createReminder(noteId, fields)` 向笔记添加提醒，作为 `#reminder` 标签。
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

笔记会获得标签 `#reminder="2027-03-16 14:30 notifyBeforeStart=30m | Dentist appointment"`。如果笔记已有具有相同日期、时间和重复、并在相同时间之一通知的提醒，则会更改该提醒，而不是添加第二个。

提醒的字段为：

| 字段 | 描述 |
| --- | --- |
| `startDate` | 日期，例如 `2027-03-16`。它是必需的。对于重复提醒，这是其第一个日期。 |
| `startTime` | 时间，例如 `14:30`。 |
| `endDate`、`endTime` | 事件的结束。 |
| `recurrence` | 重复提醒的规则，例如 `RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR`。 |
| `description` | 通知的文本。 |
| `notifyBeforeStartMinutes` | 通知在开始前多少分钟出现。默认值为 `0`，即开始时。`false` 跳过此通知。1,440 分钟为一天，因此 `1440` 表示前一天同一时间。 |
| `notifyBeforeEndMinutes` | 关于结束的通知在结束前多少分钟出现，`0` 表示结束时。默认值为 `false`，表示没有关于结束的通知。提醒需要有结束。 |
| `priority` | `"low"`、`"medium"` 或 `"high"`。默认值为 `"medium"`。 |
| `snoozeMinutes` | *稍后提醒*按钮建议多少分钟。 |
| `askForReschedule` | `true` 表示在*忽略*后询问新日期。 |
| `trackOngoingProgress` | 它尚无效果。Trilium 的后续版本将使用它。 |

要从前端脚本列出未来七天的提醒：

```javascript
const reminders = await api.searchForReminders("TODAY -> TODAY+6");

for (const reminder of reminders) {
    const note = await api.getNote(reminder.noteId);
    api.log(reminder.occurrence.date + " " + note.title);
}
```

范围的写法与搜索中的 `note.reminder` 相同。每个结果都有提醒的字段和一个 `occurrence`，即找到的日期。重复提醒只出现一次，带有其在范围内的第一个日期。通知开始和结束的提醒会出现两次，每条通知一次。结果的 `notifyBefore` 字段为 `"start"` 或 `"end"`。选项为：

*   `includeDismissed: true` 还会返回已经忽略的日期。
*   `includeAdvanceNotification: true` 还会在其通知的计算时间找到提醒：开始减去 `notifyBeforeStartMinutes`，或结束减去 `notifyBeforeEndMinutes`。
*   `startsAfter` 为每个提醒返回在给定时间之后开始的第一个日期。例如，`startsAfter: "NOW"` 返回每个提醒的下一个日期，并跳过已经开始的事件。`NOW` 和 `TODAY` 遵循运行脚本的设备的时钟，当你从服务器在浏览器中打开 Trilium 时，该设备就是服务器。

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

一条笔记可以为同一个提醒有两个标签，例如两个具有相同日期和时间的标签。只使用第一个，移除它会使第二个生效。因此，示例在每次移除后再次读取提醒。移除日历事件的提醒会保留事件的日期。如果事件从其日历获得提醒，则向事件添加 `#reminder=off`。

如果方法无法完成其请求，它会抛出一个错误，其消息说明原因，例如 `invalid-date`。有关每个方法、选项和错误，请参见<a class="reference-link" href="../../Scripting/Script%20API/Frontend%20API.md">前端 API</a>和<a class="reference-link" href="../../Scripting/Script%20API/Backend%20API.md">后端 API</a>。

> [!WARNING]
> 提醒的描述像任何提醒一样存储在标签中，因此即使是在受保护的笔记上也不会被加密。此外，作为自定义请求处理器运行并创建提醒的脚本，允许任何能访问其地址的人在你的所有设备上显示通知，并将它们发送到你的通知渠道。

## 配置

要更改提醒的设置，转到<a class="reference-link" href="../UI%20Elements/Options.md">选项</a> → *通知*，找到*提醒*卡片。这些设置应用于你的所有设备。

*   *时区*：所有提醒的日期和时间的时区。Trilium 会自动设置它，来自你首次打开它的设备的时区。你的所有设备都使用此时区，即使它们位于另一个时区。在未设置时区时，不显示任何提醒。
*   *全天提醒*：没有时间的提醒显示的时间。默认值为 09:00。
*   *默认稍后提醒*：当提醒未设置自己的时长时，*稍后提醒*按钮建议的时长。默认值为 10 分钟。

要禁用所有提醒，在*通知类别*卡片中禁用*提醒*。当你再次启用它时，期间到期的提醒会出现在通知面板中。

## AI 对话中的提醒

当*笔记访问*开启时，你可以让 AI 对话提醒你某事、列出你的提醒、稍后提醒或忽略等待中的提醒，或移除提醒。你还可以要求在事件结束时收到通知，或要求优先级。在每次更改之前，对话会请求你的批准，除非其权限模式允许更改在不询问的情况下运行。有关更多信息，请参见<a class="reference-link" href="../../AI.md">AI</a>。

对于日历事件，AI 会区分两类请求：

*   “在异地活动前一天提醒我”会给事件自己的提醒。此提醒随事件移动。
*   “明天提醒我关于异地活动的事”会在事件笔记上添加一个单独的明天提醒。事件保留其日期。

AI 不会更改受保护的笔记，因此它无法向受保护的笔记添加提醒。

## 由导入、脚本和 AI 添加的提醒

任何能向你的笔记添加标签的东西也可以添加提醒，例如脚本，或使用 <a class="reference-link" href="../../Advanced%20Usage/ETAPI%20(REST%20API).md">ETAPI (REST API)</a> 的程序。脚本也可以使用上文*脚本中的提醒*中描述的方法。导入和 AI 模型有限制：

*   开启*安全导入*的导入会将归档的提醒标签保存为禁用状态，带有 `disabled:` 前缀，例如 `#disabled:reminder`（参见<a class="reference-link" href="../Active%20content.md">活动内容</a>）。但是，导入到会提醒的日历中的笔记会像其其他事件一样提醒。
*   AI 模型作为属性设置的提醒标签也会保存为禁用状态。要创建或移除提醒，AI 改为使用其提醒工具，如上文*AI 对话中的提醒*所述。

要启用禁用的提醒，编辑其标签并移除 `disabled:` 前缀。

## 限制

*   提醒显示在 Trilium 内部，而不是作为操作系统的通知。在移动应用上，它们仅在应用打开时显示。
*   通知面板中最多可同时有 100 个提醒等待回应，包括稍后提醒的。通知开始和结束的提醒在其两条通知都等待时计为两个。这不限制你可以创建多少提醒。当更多到期时，Trilium 会显示通知*更多提醒已到期*。要查看其他提醒，忽略面板中的一些提醒。
*   带有 `#template` 标签的[已归档笔记](../Notes/Archived%20Notes.md)和[模板](../../Advanced%20Usage/Templates.md)不会提醒。