# 与提醒交互

提醒是由笔记的标签定义的通知，例如 `#reminder="2026-12-09 21:40 | Call the dentist"`。当提醒到期时，Trilium 会发出一个带有*稍后提醒*和*忽略*按钮的通知。其他程序可以显示这些通知、应答它们，并在提醒到期之前搜索某个日期范围内的提醒。关于用户如何编写提醒以及用户看到什么，请参阅用户指南中的[提醒](https://docs.triliumnotes.org/user-guide/concepts/notifications/reminders)。

没有单一设备负责发出提醒。服务器以及每个桌面应用或移动应用都会根据相同的同步标签自行发出提醒，因此提醒在离线状态下也能工作。当各设备应用相同的时区规则时，通知的各个副本是相同的，并会合并为一个。了解 Trilium 如何构建这些通知的程序可以识别它们、应答它们，并找到搜索结果所预测的那一个。

> [!TIP]
> 要从程序应答提醒，ETAPI 是最简单的方式。更多信息请参阅用户指南中的[通过 ETAPI 发送通知](https://docs.triliumnotes.org/user-guide/advanced-usage/etapi/notifications)。

## 长写法与简写法

笔记通过两种语法之一来定义提醒：

*   *长写法*是在日历事件（带有 `#startDate` 标签的笔记）上的一个不带值的 `#reminder` 标签。提醒从事件的标签中获取日期：`#startDate`、`#startTime`、`#endDate`、`#endTime` 和 `#recurrence`，并跳过其 `#recurrenceException` 标签所指定的日期（`YYYY-MM-DD`，每个日期一个）。被跳过的日期仍然计入 `COUNT`，且例外不属于键的一部分，因此跳过一个日期会保留其他发生实例的状态。它的选项是独立的标签，例如 `#reminder:notifyBeforeStart=1d`。笔记也可以继承这些标签，例如日历赋予其所有事件的 `#reminder`。
*   *简写法*是带值的 `#reminder` 标签，例如 `#reminder="2027-03-16 14:30 | Call the dentist"`。该值包含提醒的日期和选项。只有拥有该标签的笔记才有此提醒。

当提醒的日期与某个集合（例如[日历](https://docs.triliumnotes.org/user-guide/collections/calendar)的事件）共享时，建议使用长写法。此时日历和提醒读取相同的标签。当用户在日历中移动事件时，提醒随之移动，而在*忽略*时给出的新日期也会移动事件。

对于用户显式创建、且不得更改集合的提醒，建议使用简写法。日历不读取 `#reminder` 标签的值，因此不会显示该提醒。在*忽略*时给出的新日期只更改此标签，即使是在事件的笔记上也是如此。

这两种语法应答关于会议的不同请求：

*   "在会议前一天提醒我"是使用 `#reminder:notifyBeforeStart=1d` 的长写法。它随会议移动。
*   "明天提醒我关于这个会议"是在会议笔记上使用明天日期的简写法。会议保持其日期。

一个笔记可以同时具有两种语法。Trilium 为每个[键](#how-the-ids-are-computed)保留一个通知，并且优先读取长写法。关于开始的两个通知如果具有相同的开始时间、重复规则和提前时间，且没有 `anchorId=` 项，则它们具有相同的键。对于关于结束的通知，结束时间也必须相同。当简写法的通知具有长写法通知的键时，Trilium 保留长写法的通知（包括其描述、优先级和稍后提醒），并忽略简写法的通知。如果简写法的另一个通知的键不同，它仍然有效。例如，在一个从 09:00 到 10:00 的事件的长写法旁边，一个从 09:00 到 11:00 的简写法会保留其关于结束的通知，但不保留关于开始的通知。要保留简写法的所有通知，请给它其他提前时间，或给它一个 `anchorId=` 项，例如 `anchorId=call`，这会改变其键。

更多信息请参阅用户指南中的[编写提醒](https://docs.triliumnotes.org/user-guide/concepts/notifications/reminders#writing-a-reminder)和[日历事件的提醒](https://docs.triliumnotes.org/user-guide/concepts/notifications/reminders#reminders-for-calendar-events)。

## Trilium 如何发出提醒

每个 Trilium 实例都运行一个*提醒服务*：服务器安装、每个桌面应用、移动应用，以及在浏览器中运行的独立版本。打开服务器的浏览器不运行提醒服务。它显示服务器的通知。

提醒服务读取笔记的提醒标签。它按照提醒设置的时区计算每个提醒何时到期。当提醒到期时，服务发出一个*卡片*：一个带有*稍后提醒*和*忽略*按钮的通知。应答之后，一个不带按钮的*条目*会取代卡片。

标签和提醒设置是同步的，因此每个实例计算出的卡片相同，具有相同的 `id`。除非设备之间的时区规则不同，否则它还会计算出相同的 `raisedAt`。每个实例在自己的数据库中发出卡片。然后同步像交换任何其他通知一样交换卡片：

```mermaid
flowchart TD
    Labels[("Reminder labels and settings,<br/>synchronized to every instance")]

    subgraph Instance["Each instance: the server, a desktop app, the mobile app"]
        Read["The reminder service reads<br/>the reminders of a note"]
        Due{"Is an occurrence due?"}
        Stored{"Is its card, or a later<br/>generation, already stored?"}
        Raise["Raise the card:<br/>id from the note and the reminder,<br/>raisedAt = the due time"]
        Wait["Wait until it is due"]
        Keep["Keep the stored card"]
    end

    Others["The other instances"]

    Labels --> Read
    Read --> Due
    Due -- "No" --> Wait
    Due -- "Yes" --> Stored
    Stored -- "Yes" --> Keep
    Stored -- "No" --> Raise
    Raise -- "Sync" --> Others
    Others -- "Sync: the same card, with the same<br/>notificationId if the rules of<br/>the time zone are the same" --> Stored
```

这些规则使卡片的各个副本保持一致：

*   **所有副本共用一行。** Trilium 根据 `id` 和 `raisedAt` 计算一个代的键 `notificationId`。因此卡片的所有副本具有相同的键，同步将它们存储为一行。这些副本还具有相同的日期，即卡片的 `raisedAt`。如果两个实例在同步之前都发出了卡片，同步带来的行会替换本地行，因为本地行描述的是同一张卡片。
*   **时区规则不同时产生两个代。** 设备使用其运行时（如 Node.js 或浏览器）的时区数据转换到期时间。如果该数据比另一设备上的更旧或更新（例如某国更改了规则之后），两个设备可能会相差一小时发出同一个发生实例。两个副本具有相同的 `id`，但 `raisedAt` 值不同，因此它们是两个代，其条目的键也不同。同步之后，每个设备保留较晚的代。对任一代的*忽略*都会在所有设备上覆盖该发生实例。稍后提醒只有在稍后提醒结束时间晚于另一代的发出时间时，才会覆盖另一代。
*   **不会第二次发出。** 在发出卡片之前，服务读取其 `id` 已存储的各个代。如果卡片已存储（例如因为同步带来了它），或者已存储了较晚的代，则服务不发出任何内容。
*   **所有副本共用一个应答。** 应答会在笔记上写入标签 `reminder:state`。同步会合并此标签的值，而不是比较它们的日期，因此每个实例保留相同的应答。然后每个实例用自己的条目替换其卡片，条目比卡片晚一毫秒。所有副本的条目也具有相同的键。
*   **同步不完整时不发出。** 对于同步更改过的笔记，实例在同步完成之前不发出任何内容。启动之后或计算机唤醒时，带有同步服务器的实例最多等待一分钟进行同步。在此之前，它不会发出超过一分钟前到期的提醒，因为另一设备可能已经应答了它。
*   **检查之前不发出警报。** 当实例的提醒服务尚未确认卡片时（例如同步在服务读取其笔记之前带来的卡片），该卡片处于*暂挂*状态。实例会在列表中列出暂挂的卡片，但不显示 toast、不播放声音，也不将卡片发送到通知渠道。

通过 ETAPI 或内部 API 与某个实例通信的程序，看到的是该实例的卡片。通过同步协议，程序从同步服务器接收卡片（作为 `notifications` 表的行）以及应答的标签。更多信息请参阅<a class="reference-link" href="../Concepts/Synchronisation/Reminders%20in%20the%20sync%20protocol.md">同步协议中的提醒</a>。

## 识别提醒通知

提醒的卡片和条目通过 ETAPI、内部 API 以及数据库中具有以下字段：

| 字段 | 值 |
| --- | --- |
| `producer` | `trilium:reminders` |
| `id` | `trilium:reminders:` 后跟 20 个字母和数字。参见[通知 ID](#the-notification-id)。 |
| `tag` | 提醒及其发生实例。参见[卡片的代](#generations-of-a-card)。 |
| `category` | `reminder` |
| `noteId` | 其标签定义提醒的笔记。 |
| `type` | 卡片为 `persistent`，条目为 `standard`。 |
| `attentionLevel` | 对于卡片，为提醒的优先级：`low`、`medium`（默认）或 `high`。对于条目，为 `low`。 |
| `handler`、`actions` | 对于卡片，处理程序为 `trilium:reminders`，动作为 `snooze` 和 `dismiss`。条目两者都没有。 |

生产者 `trilium:reminders` 还会发出两种通知，它们没有 `tag`：

| `id` | Trilium 发出它的时机 |
| --- | --- |
| `trilium:reminders:fault:` 后跟 20 个字母和数字 | 笔记的某个提醒标签无法读取，或者它使用了提醒不支持的重复规则。Trilium 仅对最近十分钟内保存的标签发出它。 |
| `trilium:reminders:more` | 到期的提醒数量超过了可同时等待应答的 100 个。 |

这两种通知都是 `standard` 和 `low`。生产者 `trilium:reminders` 的一个代只有在它的 `tag` 具有[卡片的代](#generations-of-a-card)中所述格式时，才是卡片或条目。

通知渠道会转发级别为 `high` 的通知，以及类别为 `reminder` 的任意级别的 `persistent` 通知。因此它们会转发每张卡片（无论其提醒的优先级如何），但不转发条目和通知。在 `reminder` 类别中发出自己的 `persistent` 通知的程序，其通知也会以相同方式被转发。

这张卡片在布加勒斯特时间 21:38 到期，内部 API 列出如下：

```json
{
    "notificationId": "YKvQX2gAtpUk0mxgj611c",
    "id": "trilium:reminders:BLV3KNthUpAgyXYHh3mX",
    "raisedAt": "2026-12-09 19:38:00.000Z",
    "updatedAt": "2026-12-09 19:38:00.000Z",
    "revision": "UfXFT+JOrjxK+mO/T0EgzeXacwA=",
    "category": "reminder",
    "type": "persistent",
    "attentionLevel": "medium",
    "state": "pending",
    "producer": "trilium:reminders",
    "tag": "trilium:reminders:5xoGSdjpyw4u:20261209T2138",
    "noteId": "a67axFRB64BQ",
    "description": "Starts at Dec 9, 2026, 09:38 PM.\nWeekly planning",
    "actions": [
        { "id": "snooze", "caption": "Snooze", "icon": "bx bx-alarm-snooze" },
        { "id": "dismiss", "caption": "Dismiss", "icon": "bx bx-check" }
    ],
    "handler": "trilium:reminders"
}
```

*   ETAPI 列出相同的字段，但不含 `notificationId` 和 `revision`。
*   卡片没有 `title`，因为其笔记没有 `#notificationGroup`。参见[卡片的内容](#the-content-of-a-card)。

## 通知 ID

提醒的每个通知都有一个 `id`。它的所有发生实例以及它们的所有代都共享此 `id`。例如，每日提醒昨天的条目和今天的卡片具有相同的 `id`，今天的卡片会替换列表中昨天的条目。

一个既通知事件开始又通知事件结束的提醒有两个 `id`，每个通知一个。

每个实例都根据相同的同步值计算 `id`，因此所有实例计算出相同的 `id`。以下值会改变它：

*   笔记。
*   提醒的开始时间、其重复规则，以及其提前时间 `notifyBeforeStart` 或 `notifyBeforeEnd`。
*   `#reminder` 标签的 `anchorId=` 项（如果标签有的话）。
*   对于关于结束的通知，事件的结束时间。
*   提醒的时区，以及对于没有时间的提醒，全天提醒的时间。两者都在设置的*提醒*卡片中。

描述、优先级、稍后提醒时长、分组和 `askForReschedule` 选项不会改变 `id`。

当 `id` 改变时，Trilium 会将旧 `id` 中仍在等待应答的卡片替换为一个写着*此提醒已更改*的条目。键的改变也会启动一个新提醒，不保留旧提醒的应答。时区或全天时间的改变会保留键，因此提醒的应答仍然有效。

关于 Trilium 如何计算 `id`，参见[ID 如何计算](#how-the-ids-are-computed)。

## 卡片的代

每当通知发生变化时，Trilium 都会写入该通知的一个新代，具有相同的 `id`，如[通知的代](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#generations-of-a-notification)中所述。对于提醒，Trilium 在发出卡片时、用户应答时、稍后提醒结束时以及提醒更改时写入新代。列表显示每个 `id` 的最新代，如[查找当前代](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#finding-the-current-generations)中所述。

一个代的 `tag` 说明该代是什么：

```
card      = "trilium:reminders:" key ":" occurrence
due       = card
return    = card ":" at
back      = card [ ":" at ] ":back:" line
snoozed   = card ":snoozed:" until ":" at
dismissed = card ":dismissed:" at
withdrawn = card [ ":" at ] ":withdrawn:" line [ ":seen" | ":read" ]
```

| 部分 | 内容 |
| --- | --- |
| `key` | 12 个字母和数字，用于在其笔记中标识该提醒。参见[ID 如何计算](#how-the-ids-are-computed)。 |
| `occurrence` | 发生实例的开始时间，按提醒时区的时钟：`YYYYMMDD`，或对于带时间的提醒为 `YYYYMMDDTHHmm`。关于事件结束的通知在此处也包含事件的开始时间。 |
| `at` | 用户应答的时间。在 `return` 标签中，以及在包含它的 `back` 或 `withdrawn` 标签中，为用户对卡片执行稍后提醒的时间。 |
| `until` | 稍后提醒结束的时间。 |
| `line` | 最先被撤回的卡片的 `raisedAt`。重新出现的卡片保留它。 |

`at`、`until` 和 `line` 是采用 `notificationId` 末尾格式的时间：自 1970 年以来的毫秒数，以 36 进制表示，前面补零至 9 个字符。

| 形式 | 是 | `raisedAt` | Trilium 写入它的时机 |
| --- | --- | --- | --- |
| `due` | 卡片 | 发生实例的到期时间。 | 发生实例到期。 |
| `return` | 卡片 | `until` | 稍后提醒结束。 |
| `back` | 卡片 | `withdrawn` 条目之后一毫秒。 | 被撤回的卡片再次有效，例如因为用户将其日期改回。 |
| `snoozed` | 条目 | 卡片之后一毫秒。 | 卡片被稍后提醒。 |
| `dismissed` | 条目 | 卡片之后一毫秒。 | 卡片被忽略。 |
| `withdrawn` | 条目 | 卡片之后一毫秒。 | 等待中的卡片的提醒已更改或被移除，`#recurrenceException` 跳过了卡片的日期，提醒设置已更改，或者 Trilium 在没有其提醒的情况下暂挂了卡片至少一小时。`seen` 或 `read` 保留卡片的标记。 |

*   只有卡片等待应答。条目没有按钮，Trilium 将其标记为已读。
*   条目的标签重复了应答，因此程序无需读取应答标签即可读取应答。
*   当同步带来另一设备给出的应答时，实例也会写入 `snoozed` 或 `dismissed` 条目。每个实例都在其卡片之后一毫秒写入其条目，因此卡片各副本的条目具有相同的键。

一个 21:40 的提醒（提前时间为 5 分钟）的卡片经历了以下代：

| 事件 | `raisedAt` | `tag` |
| --- | --- | --- |
| 卡片到期。 | `2026-12-09 19:35:00.000Z` | `trilium:reminders:1lJsrbW1KHOK:20261209T2140` |
| 用户在 19:36:03.051 UTC 将其稍后提醒一分钟。 | `2026-12-09 19:35:00.001Z` | `trilium:reminders:1lJsrbW1KHOK:20261209T2140:snoozed:0mxgj4tts:0mxgj3isr` |
| 稍后提醒结束。 | `2026-12-09 19:37:04.000Z` | `trilium:reminders:1lJsrbW1KHOK:20261209T2140:0mxgj3isr` |
| 用户忽略卡片。 | `2026-12-09 19:37:04.001Z` | `trilium:reminders:1lJsrbW1KHOK:20261209T2140:dismissed:0mxgj6bjn` |

`0mxgj4tts` 是 19:37:04 UTC，`0mxgj3isr` 是 19:36:03.051 UTC。Trilium 将稍后提醒的结束时间向上取整到整秒。

## 卡片的内容

| 字段 | 内容 |
| --- | --- |
| `title` | 有 `#notificationGroup` 标签时，为分组和笔记的标题，例如 `Work: Team meeting`。没有分组时，卡片没有标题，Trilium 改为显示笔记的标题。建议程序也这样做。 |
| `description` | 提醒的描述。没有描述时，为包含事件日期的句子，例如*计划于 2026 年 12 月 9 日 21:43*。对于同时通知结束的提醒，此句子总是排在最前，例如*开始于……*或*结束于……*，后跟换行后的描述。 |

条目的描述为*稍后提醒至*加上提醒时区中的时间、*已忽略*或*此提醒已更改*。

*   发出卡片的实例使用 `locale` 选项的语言写入标题和描述，日期按 `formattingLocale` 格式化。建议不要从描述中读取日期。日期在 `tag` 中。
*   Trilium 将提醒的描述截断为 500 个字符，分组截断为 100 个字符，笔记标题截断为 200 个字符。
*   对于[受保护的笔记](https://docs.triliumnotes.org/user-guide/concepts/notes/protected-notes)，笔记标题和提醒描述是私密的。公开的 `title` 只有分组，公开的 `description` 只有带日期的文本。其他文本在 `protectedTitle` 和 `protectedDescription` 中，ETAPI 从不返回它们。提醒的标签未加密，因此分组和日期仍可到达通知渠道。更多信息请参阅[敏感通知](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#sensitive-notifications)。
*   [搜索](#searching-for-reminders)读取标签，因此对于受保护的笔记，它返回提醒的描述，而公开卡片省略了该描述。显示公开卡片的程序（例如手表上的应用）显示卡片中的文本，而不从搜索中补全它。

## 应答卡片

要应答卡片，程序需指明其代，即其 `id` 和 `raisedAt`，与接收应答的实例列出它们时一致。程序计算出的或在另一设备上读取的 `raisedAt` 可能指向另一个代。此时 Trilium 在一个事务中写入：

1.  应答，写入笔记的标签 `reminder:state`。
2.  一个条目取代卡片，比卡片晚一毫秒，标记为已读。
3.  对于带新日期的*忽略*，写入提醒的新日期。Trilium 在写入任何内容之前会检查新日期。

被拒绝的新日期不会应答任何内容：卡片保持原样，提醒保留其旧日期。因此，Trilium 自己的客户端在 `date-passed` 或 `date-unwritable` 之后保持其对话框打开，以便用户选择其他日期。通过 `/api/` 请求，对于不再等待的卡片执行带新日期的*忽略*会以 `stale` 失败：另一个应答替换了卡片，或者提醒已更改。然后程序再次读取卡片和提醒。

`GET /api/reminders/notification/{id}` 给出提醒的 `start`，例如 `2026-12-16 14:30`，对于有结束时间的提醒，还给出其 `end`，写法与 `#reminder` 标签的箭头之后相同：`15:00`、`2026-12-18` 或 `2026-12-18 09:00`。`POST /api/reminders/dismiss` 以相同形式接受新日期，且 `end` 只能与 `start` 一起使用。没有 `end` 时，结束时间移动与开始时间相同的量，与通过 ETAPI 时相同。新的开始时间不得已过。保持开始时间而只更改结束时间的请求，需要一个新的尚未过去的结束时间。

应答在所有实例上生效，与按下按钮相同。如果用户关闭了*提醒*类别，Trilium 会移除卡片而不是替换它。如果提醒在最近一分钟内已写入 30 个通知，通过 `/api/` 请求的应答也会移除卡片。在这两种情况下，应答仍然有效。如果提醒在最近一分钟内已写入 30 个通知，ETAPI 会拒绝应答，此时 Trilium 不写入任何内容。

稍后提醒在给定时长后结束。其天数按提醒时区的日历日计算，其小时和分钟按实际时间计算。Trilium 将结束时间向上取整到整秒。稍后提醒的时长从一分钟到 366 天。

以下请求应答卡片：

| 请求 | 请求体 | 应答 |
| --- | --- | --- |
| `GET /etapi/notifications/{id}/reminder` |  | 卡片的按钮会做什么。 |
| `POST /etapi/notifications/{id}/snooze` | `raisedAt`，以及可选的 `duration` | `{ "answer": "snoozed", "occurrence", "until" }` |
| `POST /etapi/notifications/{id}/dismiss` | `raisedAt`，以及可选的 `start` | `{ "answer": "dismissed", "occurrence" }`，以及提醒移动时的 `start` |
| `GET /api/reminders/notification/{id}` |  | `{ "snooze", "asksForReschedule", "isEntryDate" }`，以及提醒的 `start` 和 `end` |
| `POST /api/reminders/snooze` | `id`、`raisedAt` 和 `duration` | 状态 204。 |
| `POST /api/reminders/dismiss` | `id` 和 `raisedAt`，以及可选的 `start` 和 `end` | 状态 204。 |

ETAPI 请求在用户指南的[应答提醒](https://docs.triliumnotes.org/user-guide/advanced-usage/etapi/notifications#answering-reminders)中描述。应答需要令牌的两个通知权限：`notifications:read` 和 `notifications:write`。没有 `notifications:read` 时，应答会得到 404 `REMINDER_NOT_FOUND`，即使对于等待中的卡片也是如此。没有 `notifications:write` 时，会得到 403 `PERMISSION_DENIED`。

`/api/` 请求是 Trilium 自己客户端的请求。它们需要已登录用户的会话和 CSRF 令牌，如[内部 API 参考](https://docs.triliumnotes.org/user-guide/advanced-usage/internal-api/api-reference)中所述。

这两类请求的应答方式不同：

| 情况 | ETAPI | `/api/` |
| --- | --- | --- |
| 列表在此 `id` 下没有显示提醒的任何代。 | 404 `REMINDER_NOT_FOUND` | 状态 204，或对于带新日期的*忽略*为 409 `stale`。不应答任何内容。 |
| 列表显示了另一个代或一个条目。 | 409 `REMINDER_NOT_WAITING` | 状态 204，或对于带新日期的*忽略*为 409 `stale`。不应答任何内容。 |
| 同步带来了对此卡片的应答，而实例尚未替换卡片。 | 409 `REMINDER_NOT_WAITING` | 卡片被应答。两个应答中较晚的一个有效。 |
| 限制 | 所有程序合计每分钟 10 次应答。如果提醒在最近一分钟内已写入 30 个通知，则不应答。超过限制时为 429 `REMINDER_BUDGET`，且不应答任何内容。 | 无。 |
| 稍后提醒的 `duration` | 可选。没有时，使用*稍后提醒*按钮建议的时长。 | 必需。 |
| 新日期 | *忽略*请求中的 `start`。 | *忽略*请求中的 `start`，以及可选的新 `end`。 |

`/api/` 请求不会告知它们是否应答成功。例如，服务器对此请求返回了 `204`，因为它指明的卡片是在 19:35:00.000 发出的，而不是在 19:34:00.000。卡片保持原样：

```
POST /api/reminders/snooze
{"id":"trilium:reminders:te2m5S0sMV2N10UrNXn5","raisedAt":"2026-12-09 19:34:00.000Z","duration":"1m"}
```

在 `/api/` 请求之后读取列表显示的是当前状态（所有设备共享），而不是该请求的结果。另一设备可能在此期间应答了卡片，此时列表中的条目就是它的应答。当*提醒*类别关闭或提醒在最近一分钟内已写入 30 个通知时，应答也可能在没有条目的情况下移除卡片。因此，在 `/api/` 请求之后，程序并不总能判断自己的应答是否有效。通过 ETAPI，请求的状态会给出结果。

建议程序按以下步骤应答卡片：

1.  找到卡片。对于用户在程序显示的卡片上给出的应答，就是该卡片：保留其 `id` 和 `raisedAt`，即使程序稍后再次发送应答也是如此。对于尚未绑定到卡片的闹钟，按[查找搜索结果的卡片](#finding-the-card-of-a-search-result)中所述找到当前卡片。
2.  通过 ETAPI，先读取 `GET /etapi/notifications/{id}/reminder`。仅当 `isWaiting` 为 `true` 且 `raisedAt` 是程序找到的那个代时才应答。同步可能在实例替换卡片之前带来覆盖卡片的应答，而卡片的标签不会显示这一点。对于自动应答（例如对本地闹钟的应答），还要检查 `isHeld` 为 `false`，且响应包含 `start` 和 `notifyBefore`。只有当实例拥有此 `id` 的提醒时，响应才包含它们。否则，稍后再检查。`/api/` 视图没有这些字段，因此通过 `/api/` 请求时，只对程序使用实例当前选项计算出的 `id` 进行自动应答。
3.  用其 `id` 和 `raisedAt` 应答卡片。
4.  检查结果。通过 ETAPI，状态 200 表示应答有效，409 `REMINDER_NOT_WAITING` 表示卡片已在别处被应答或已更改。429 `REMINDER_BUDGET` 表示未应答任何内容。等待，按第 2 步再次检查卡片，并用相同的 `raisedAt` 再次发送相同的应答。通过 `/api/` 请求，结果可能保持未知。
5.  如果卡片已在别处被应答，放弃程序自己的应答。另一个应答在所有设备上有效。如果列表显示相同 `id` 的较新卡片（例如稍后提醒返回的卡片），则改为显示它，并让用户应答它。

### 其他请求

*   **标记。** ETAPI 不标记 Trilium 自己的通知。Trilium 的客户端使用 `POST /api/notifications/state` 将卡片标记为已见或已读，与任何通知相同。标记不会应答卡片，卡片保留其按钮。
*   **移除。** ETAPI 不移除 Trilium 自己的通知。`POST /api/notifications/dismiss` 在理由为 `user` 时移除条目，但拒绝卡片（卡片是持久的）。在理由为 `handler` 或 `force` 时，它移除卡片而不应答。此时没有实例会再次发出该代，也不会存储应答。建议改为应答卡片。
*   **写入应答标签。** 只有 Trilium 写入标签 `reminder:state`、`reminder:activated` 和 `reminder:mark`。ETAPI 以 400 `ATTRIBUTE_RESERVED_NAME` 拒绝它们，属性的 `/api/` 路由也拒绝它们，属性编辑器也会省略它们。要读取它们，参见<a class="reference-link" href="../Concepts/Synchronisation/Reminders%20in%20the%20sync%20protocol.md">同步协议中的提醒</a>。

## 暂挂的卡片

当实例的提醒服务尚未确认卡片时，实例会暂挂该卡片：

*   更改卡片笔记的同步尚未完成。
*   卡片通过同步到达，而服务尚未读取其笔记。
*   同步移除了卡片的提醒。同步的其余部分可能带回提醒，因此 Trilium 暂挂卡片。它在一小时后撤回卡片，或者在带有同步服务器的设备上，在该小时后的第一次完整同步时撤回。

实例在其列表中显示暂挂的卡片，但不显示 toast 或声音，其通知渠道也不转发它。ETAPI 在 `GET /etapi/notifications/{id}/reminder` 的 `isHeld` 字段中返回此状态。条目始终具有 `"isHeld": true`，因为服务只确认卡片。`/api/` 列表没有此字段。

建议向用户发出警报的程序（例如手机或手表上的应用）跳过暂挂的卡片，稍后再检查它们。

## 搜索提醒

搜索返回在某个日期范围内有发生实例的提醒，且发生在 Trilium 发出其卡片之前。Trilium 仅根据标签计算结果。结果说明提醒何时通知，而不是 Trilium 是否会发出卡片。

标签未加密，因此即使在受保护的笔记上，结果也包含提醒的描述：在 `description` 中，以及在 `#reminder` 标签的 `definition` 中。该笔记的公开卡片省略此文本，如[卡片的内容](#the-content-of-a-card)中所述。

| 请求 | 参数 | 应答 |
| --- | --- | --- |
| `GET /etapi/reminders` | 在查询字符串中。 | `{ "results": [...] }` |
| `POST /api/reminders/search` | `range`，以及 `params` 中的其他参数。 | 结果数组。 |
| 脚本中的 `api.searchForReminders(range, params)` |  | 结果数组。 |

这三个请求运行相同的搜索，因此其结果相同。参数为：

| 参数 | 描述 |
| --- | --- |
| `range` | 必需。日期，写法与[按提醒日期搜索](https://docs.triliumnotes.org/user-guide/concepts/navigation/search#search-by-reminder-date)中相同，例如 `2026-12-09 -> 2026-12-15`。 |
| `includeDismissed` | `true` 也会返回被最后一个应答覆盖的发生实例。 |
| `includeAdvanceNotification` | `true` 也会按通知时间查找发生实例，而不仅按事件时间。 |
| `startsAfter` | 对每个提醒，返回在此日期或时间的最后一分钟之后开始的第一个发生实例。 |
| `ancestorNoteId`、`ancestorDepth` | 将搜索限制到子树，与搜索笔记时相同。 |
| `orderBy`、`orderDirection` | 按笔记的属性对结果排序，而不是按其发生实例排序。 |
| `limit` | 结果的最大数量。它计算的是结果数，而不是笔记数。`0` 表示无限制。 |

以下规则决定搜索返回什么：

*   **提醒的每个通知一个结果。** 结果包含范围内最早的有效发生实例。每日提醒在一周的范围内出现一次。要查找其后续发生实例，请再次搜索，并将 `startsAfter` 设置为上一个结果中的发生实例。
*   **与范围重叠的事件。** 如果发生实例的事件与范围重叠，则该发生实例在范围内。事件从其开始持续到其结束（不含结束本身），且至少一分钟。范围包含其两端。因此结果可能开始于范围之前：搜索 3 月 16 日和 17 日会返回从 3 月 10 日到 20 日的旅行，其发生实例为 3 月 10 日。其通知时间也在范围之前，因此安排闹钟的程序会将 `notifyDate` 和 `notifyTime` 与其自己的窗口进行比较。
*   **一个事件的两个通知。** 既通知事件开始又通知事件结束的提醒，每个通知各有一个结果，`notifyBefore` 设置为 `start` 或 `end`。每个通知有自己的应答，并找到自己最早的发生实例，因此两个结果可能具有不同的发生实例，其中一个可能缺失。例如，用户忽略了 3 月 16 日每日会议关于开始的通知。搜索 3 月 16 日和 17 日会返回 3 月 16 日的结束和 3 月 17 日的开始。将事件的两个结果配对的程序会比较它们的 `occurrence`。
*   **实例的时钟。** `TODAY` 和 `NOW` 遵循运行搜索的实例的时钟，而不是提醒时区。位于其他时区的程序应改用日期，例如 `2026-12-09 -> 2026-12-22`。
*   **应答。** 没有 `includeDismissed` 时，如果提醒的最后一个应答覆盖了某个发生实例（被忽略的发生实例及其之前的，或稍后提醒的发生实例之前的），则该发生实例不计入。被稍后提醒的发生实例仍然计入。
*   **顺序。** 结果按其发生实例的开始时间排序，没有时间的提醒在其当天排在最前。开始时间相同的结果按笔记排序，然后按定义排序，然后关于开始的通知在前，然后按提前时间排序。
*   **没有提醒的笔记。** 已归档的笔记、模板以及在所有路径上都隐藏的笔记没有提醒，因此搜索从不返回它们。

在 12 月 9 日至 10 日之间的一次搜索于布加勒斯特时间 21:28 运行。其结果中有以下两个，对应一个从 21:38 到 21:48 的会议，它在开始时以及结束前 5 分钟通知：

```json
{
    "noteId": "a67axFRB64BQ",
    "definition": "reminder:a67axFRB64BQ@2026-12-09 21:38 -> 2026-12-09 21:48 notifyBeforeEnd=5m | Weekly planning",
    "notifyBefore": "start",
    "startDate": "2026-12-09",
    "startTime": "21:38",
    "endDate": "2026-12-09",
    "endTime": "21:48",
    "description": "Weekly planning",
    "notifyBeforeEndMinutes": 5,
    "occurrence": {
        "date": "2026-12-09",
        "time": "21:38",
        "notifyDate": "2026-12-09",
        "notifyTime": "21:38",
        "isDismissed": false
    }
}
```

```json
{
    "noteId": "a67axFRB64BQ",
    "definition": "reminder:a67axFRB64BQ@2026-12-09 21:38 -> 2026-12-09 21:48 notifyBeforeEnd=5m | Weekly planning",
    "notifyBefore": "end",
    "startDate": "2026-12-09",
    "startTime": "21:38",
    "endDate": "2026-12-09",
    "endTime": "21:48",
    "description": "Weekly planning",
    "notifyBeforeEndMinutes": 5,
    "occurrence": {
        "date": "2026-12-09",
        "time": "21:38",
        "notifyDate": "2026-12-09",
        "notifyTime": "21:43",
        "isDismissed": false
    }
}
```

同一次搜索还返回了一个 08:00 的每日提醒，其发生实例为 12 月 9 日。Trilium 没有为该发生实例发出卡片，因为该提醒是当天晚些时候添加的。对于 12 月 10 日的发生实例，搜索需要 `startsAfter`：

```json
"occurrence": {
    "date": "2026-12-10",
    "time": "08:00",
    "notifyDate": "2026-12-10",
    "notifyTime": "08:00",
    "isDismissed": false
}
```

### 结果的字段

| 字段 | 描述 |
| --- | --- |
| `noteId` | 提醒的笔记。 |
| `notifyBefore` | `start` 或 `end`：结果所涉及的通知。 |
| `definition` | 定义提醒的标签：长写法为 `reminder:<noteId>`，具有该值的简写法标签为 `reminder:<noteId>@<value>`。提醒的两个通知具有相同的 `definition`。它会在标签更改时改变，因此建议不要存储它。 |
| `startDate`、`startTime`、`endDate`、`endTime` | 提醒的日期，与其标签所写一致。对于重复提醒，`startDate` 是系列的第一个日期。 |
| `recurrence` | 重复规则，带有 `RRULE:` 前缀。 |
| `description` | 提醒的描述。 |
| `notifyBeforeStartMinutes`、`notifyBeforeEndMinutes` | 每个通知的提前时间，以分钟为单位，每天为 1,440 分钟。`false` 表示通知关闭。没有该字段时，关于开始的通知在开始时发出，且没有关于结束的通知。长写法的结果只有其自身通知的提前时间：另一个通知的字段缺失或为 `false`。 |
| `priority` | `low` 或 `high`。没有该字段时为 `medium`。 |
| `snoozeMinutes`、`askForReschedule`、`trackOngoingProgress` | 提醒的其他选项（如果有）。 |
| `occurrence.date`、`occurrence.time` | 搜索找到的发生实例的开始时间。没有时间的提醒没有 `time`。 |
| `occurrence.notifyDate`、`occurrence.notifyTime` | *通知时间*：开始时间，或对于关于结束的通知为结束时间，减去提前时间。 |
| `occurrence.isDismissed` | 如果提醒的最后一个应答覆盖了该发生实例，则为 `true`。 |

结果没有字段表示 Trilium 为其发出的卡片的 `id`。要找到该卡片，参见[查找搜索结果的卡片](#finding-the-card-of-a-search-result)。

### 结果不保证什么

搜索只读取标签和应答。Trilium 仍可能不发出卡片，或稍后发出：

*   Trilium 从不发出在提醒生效之前（例如在标签添加之前）就已结束的发生实例，如上面的每日提醒。在其通知时间之后添加的提醒仍会出现，只要其事件尚未开始，或者如果它有结束时间，则尚未结束。
*   未设置提醒时区时，或*提醒*类别关闭时，Trilium 不发出任何内容。
*   卡片可能延迟到达，例如在同步之后、超过 100 个提醒等待时，或 Trilium 在一分钟内发出超过 20 张卡片时。

## 时间

提醒的所有日期都按提醒时区的时钟，即 `reminderTimeZone` 选项，例如 `Europe/Bucharest`。Trilium 从用户首次打开 Trilium 的设备上获取它，用户可以在设置的*提醒*卡片中更改它。每个设备都使用它。发生实例、搜索结果的通知时间以及标签中的发生实例都按此钟写入。

没有时间的提醒在全部天提醒的时间通知，即 `reminderAllDayTime` 选项，默认为 09:00。其关于结束的通知在事件最后一天的该时间发出。

有两个时间描述通知何时到来：

*   *通知时间*是搜索结果的 `notifyDate` 和 `notifyTime`。它是开始时间，或对于关于结束的通知为结束时间，减去提前时间，按提醒时区的钟。对于没有时间的提醒，开始时间是其第一天的全天时间，结束时间是其最后一天的全天时间。
*   *到期时间*是 Trilium 发出卡片的时刻，即其 `due` 代的 `raisedAt`。Trilium 按提醒时区的钟减去提前时间的天数。然后将其转换为 UTC，并按实际时间减去提前时间的小时和分钟。

这两个时间相等，除非提醒时区的钟在它们之间发生变化。例如，在布加勒斯特，钟在 2027 年 3 月 28 日从 03:00 移到 04:00。一个从 04:30 到 05:30、在结束前 3 小时通知的会议，其通知时间为 02:30。到期时间是 05:30 之前 3 个实际小时，即布加勒斯特钟的 01:30，`2027-03-27 23:30:00.000Z`。

*   钟上出现两次的时间（钟向后移动时）取第一次。不存在的时间（钟向前移动时）按间隙长度向后推。
*   结果以分钟给出提前时间，因此 `1d` 和 `24h` 的提前时间都给出 1,440。然而，`1d` 是日历日，`24h` 是 24 个实际小时，因此在钟变化时它们的到期时间相差一小时。仅凭结果无法区分它们。结果的 `definition` 显示 `#reminder` 标签按原样书写的值。

## 查找搜索结果的卡片

结果没有其卡片的 `id`。在程序为结果应答卡片或保留其 `id` 之前，它必须确定地识别卡片。笔记、发生实例和到期时间缩小了候选范围，但并不总是只剩一个：

*   笔记的两个 `#reminder` 标签可能仅因 `anchorId=` 项而不同，例如 `2027-03-16 10:00 anchorId=a1` 和 `2027-03-16 10:00 anchorId=a2`。它们的结果具有相同的发生实例、相同的通知时间和相同的 `notifyBefore`。只有它们的键不同：`BWrgXJlYsIgG` 和 `hJGs8el0seZ1`。
*   事件关于开始和关于结束的通知在其标签中具有相同的发生实例。它们的到期时间也可能相等，例如从 10:00 到 11:00 的会议在开始时通知，以及在其结束前一小时通知。
*   长写法的两个提前时间可能给出相同的分钟数，例如 `#reminder:notifyBeforeStart=1d` 和 `#reminder:notifyBeforeStart=24h`。它们的结果在每个字段上都相等，但它们的键不同。
*   提醒时区或全天提醒时间更改后，提醒的 `id` 会改变，但其键和发生实例保持不变。在 Trilium 撤回它之前，旧 `id` 的卡片可能留在列表中，处于暂挂状态，具有与结果相同的键和发生实例。对该卡片的应答对新 `id` 也有效，因为 Trilium 按提醒的键存储应答。

有两样东西可以确定地识别卡片：

*   **其 `id`，由其键计算得出。** 键在 `tag` 中，位于 `trilium:reminders:` 之后。对于简写法的结果，`definition` 包含其标签的值。按[编写提醒](https://docs.triliumnotes.org/user-guide/concepts/notifications/reminders#writing-a-reminder)中所述读取此值，可得到 Trilium 计算键所用的值，如[ID 如何计算](#how-the-ids-are-computed)中所述。结果的其他字段不够：它们没有 `anchorId`，且其以分钟计的提前时间无法区分 `1d` 和 `24h`，而这两者给出不同的键。长写法的 `definition` 中没有值，因此其键来自事件的标签。只有当事件的其他通知不给出相等结果时，结果才能确定地具有这些键之一。程序根据键，使用接收应答的实例的 `reminderTimeZone` 和 `reminderAllDayTime` 选项计算 `id`。
*   **程序先前识别出的 `id`**，无论是通过计算还是因为用户选择了卡片。只要提醒和实例的两个选项不变，`id` 在通知的所有代中保持不变。

要找到结果的卡片：

1.  取生产者 `trilium:reminders` 中 `noteId` 为结果的 `noteId` 的各个代。
2.  保留 `tag` 具有结果的发生实例（其 `date` 和 `time`，不含 `-` 和 `:`）的各个代。例如，`2026-12-09` 和 `21:38` 给出 `20261209T2138`。
3.  保留 `id` 为结果的 `id`（由其键计算或先前识别）的各个代。
4.  如果只剩一个代且它是卡片（`due`、`return` 或 `back`），按[应答卡片](#answering-a-card)中所述检查它是否在等待，并用其 `raisedAt` 应答它。从那时起，闹钟绑定到此卡片，重试会发送相同的 `raisedAt`。如果它是条目，则该发生实例已被应答，或提醒已更改。
5.  如果程序没有结果的 `id`，或者剩下多个代，则不要自动应答。向用户显示卡片以供选择，或让闹钟保持未应答。计算笔记的键并不总是足够。对于长写法的提前时间 `1d` 和 `24h`，程序会计算两个键，但无法判断结果具有哪一个。
6.  如果没有代剩下，则列表在此次读取时没有匹配项。Trilium 可能稍后发出卡片，例如在同步之后。它也可能永不发出：该发生实例可能因在提醒生效之前结束而被跳过，可能在没有应答的情况下被移除，或者被较晚的代或较晚的发生实例替换。

不要在卡片存在之前应答它。ETAPI 以 404 `REMINDER_NOT_FOUND` 拒绝应答，`/api/` 请求则忽略它。

对于[搜索提醒](#searching-for-reminders)中会议的两个结果，`definition` 的值为 `2026-12-09 21:38 -> 2026-12-09 21:48 notifyBeforeEnd=5m | Weekly planning`。关于开始的通知的键为 `["v1","","2026-12-09T21:38","","0m"]`，即 `5xoGSdjpyw4u`。关于结束的通知的键为 `["v1","","2026-12-09T21:38","","5m","end","2026-12-09T21:48"]`，即 `Q068ABu6PyJn`。在时区 `Europe/Bucharest` 下，第一个的 `id` 是 `["v1","a67axFRB64BQ","5xoGSdjpyw4u","Europe/Bucharest",""]` 的哈希，同样的方法给出第二个的 `id`。服务器发出了这两张卡片：

| `notifyBefore` | `id` | `raisedAt` | `tag` |
| --- | --- | --- | --- |
| `start` | `trilium:reminders:BLV3KNthUpAgyXYHh3mX` | `2026-12-09 19:38:00.000Z` | `trilium:reminders:5xoGSdjpyw4u:20261209T2138` |
| `end` | `trilium:reminders:ktdSKvmnRbxriIUO319j` | `2026-12-09 19:43:00.000Z` | `trilium:reminders:Q068ABu6PyJn:20261209T2138` |

## 参考

### ID 如何计算

Trilium 使用相同的哈希计算提醒的键及其通知的 `id`。要计算一组值的哈希：

1.  将列表写成不带空格的 JSON 数组，与 JavaScript 中 `JSON.stringify()` 的写法相同。例如，`["v1","","2026-12-09T21:40","","5m"]`。
2.  计算此文本（以 UTF-8 书写）的 SHA-512 哈希。
3.  将哈希的前 15 个字节编码为 Base64。
4.  将 `+` 替换为 `X`，将 `/` 替换为 `Y`。结果有 20 个字符。

这些是代的键的前几步，如[键如何计算](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#how-the-key-is-computed)中所述。根据此哈希：

```
key   = first 12 characters of hash([ "v1", anchorId, start, rule, leadTime ])
        for the notification about the start
key   = first 12 characters of hash([ "v1", anchorId, start, rule, leadTime, "end", end ])
        for the notification about the end
id    = "trilium:reminders:" + hash([ "v1", noteId, key, zone, allDayTime ])
```

| 值 | 格式 |
| --- | --- |
| `anchorId` | `#reminder` 标签的 `anchorId=` 项，没有时为 `""`。 |
| `start` | 提醒的开始时间，`2026-12-09` 或 `2026-12-09T21:40`，小时为两位数。对于重复提醒，为其第一个日期。 |
| `rule` | 带有 `RRULE:` 前缀的重复规则，周围无空格且为大写，没有时为 `""`。 |
| `leadTime` | 以天和分钟表示的提前时间，按 Trilium 的写法：在开始或结束时为 `0m`，`5m`，`1h30m` 为 `90m`，`1d`，`1d30m`。 |
| `end` | 对于关于结束的通知，为第一个发生实例的结束时间：带时间的提醒为 `2027-03-16T11:30`，不带时间的提醒为最后一天，例如 `2027-03-18`。 |
| `noteId` | 提醒的笔记。 |
| `zone` | `reminderTimeZone` 选项，按存储值。 |
| `allDayTime` | 对于没有时间的提醒，为 `reminderAllDayTime` 选项，按存储值。对于带时间的提醒，为 `""`。 |

Trilium 在应用提醒规则（例如继承和日历的标签）之后从标签读取这些值。本页不描述这些规则，因此从标签计算键的程序必须遵循相同的规则。

### 测试值

| 值 | 结果 |
| --- | --- |
| `hash(["v1","","2026-12-14T09:00","RRULE:FREQ=WEEKLY","1d"])` | `Ti1BW4YRgX2k1X69oUVQ`，因此键为 `Ti1BW4YRgX2k`。 |
| `hash(["v1","johnSmith001","Ti1BW4YRgX2k","Europe/Bucharest",""])` | `LqsYCpX8a1kYYuwOgOao`，因此 `id` 为 `trilium:reminders:LqsYCpX8a1kYYuwOgOao`。 |
| `hash(["v1","johnSmith001","Ti1BW4YRgX2k","Europe/Bucharest","09:00"])` | `9Q0Bszs1Ibp6oKWmpdgj` |
| `hash(["v1","","2027-03-16T10:00","","0m","end","2027-03-16T11:30"])` | `9MjwJ3tk1lDCBvWNu9k6`，因此关于结束的通知的键为 `9MjwJ3tk1lDC`。 |
| `hash(["v1","","2026-12-09T21:40","","5m"])` | `1lJsrbW1KHOKyNMMNsv9`，因此[卡片的代](#generations-of-a-card)中卡片的键为 `1lJsrbW1KHOK`。 |
| `hash(["v1","U6SdJmLKsbXd","1lJsrbW1KHOK","Europe/Bucharest",""])` | `te2m5S0sMV2N10UrNXn5`，即该卡片的 `id`。 |

### `/api/` 请求的代码

被拒绝的提醒 `/api/` 请求只返回一个 `code`，例如 `{"code":"read-only"}`：

| 状态 | `code` | 含义 |
| --- | --- | --- |
| 400 | `invalid-input` | 缺少字段，或字段的类型或格式错误。 |
| 400 | `date-passed` | 提醒的新日期已过。 |
| 400 | `date-unwritable` | 提醒无法移动到该日期。 |
| 409 | `not-initialized` | 数据库尚未就绪。 |
| 409 | `read-only` | 数据库为只读，因此应答会丢失。 |
| 409 | `stale` | 带新日期的*忽略*的卡片不再等待：另一个应答替换了它，或提醒已更改。 |
| 409 | `no-reschedule` | 提醒不接受新日期。 |
| 500 |  | 其他错误，Trilium 会将其写入日志。 |

## 另请参阅

*   用户指南中的[提醒](https://docs.triliumnotes.org/user-guide/concepts/notifications/reminders)和[通过 ETAPI 发送通知](https://docs.triliumnotes.org/user-guide/advanced-usage/etapi/notifications)。
*   <a class="reference-link" href="Interacting%20with%20notifications%20at%20the%20database%20level.md">在数据库层面与通知交互</a>，了解通知的表和代。
*   <a class="reference-link" href="../Concepts/Synchronisation/Reminders%20in%20the%20sync%20protocol.md">同步协议中的提醒</a>，了解应答标签以及同步如何合并它们。