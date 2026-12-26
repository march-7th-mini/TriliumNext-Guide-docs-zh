# 同步协议中的提醒

提醒不会在同步协议中新增任何表。它们的卡片是通知，通过通知表传输。它们的回答是笔记的标签，通过 `attributes` 传输。其中两个标签，`reminder:state` 和 `reminder:activated`，遵循各自的规则：同步会合并它们的值，而不是比较它们的日期。此外，在同步尚未完成时，实例不会为同步所更改的笔记触发提醒。

Trilium 如何触发提醒，以及其通知包含哪些内容，在 <a class="reference-link" href="../../Interoperability/Interacting%20with%20reminders.md">与提醒交互</a> 中描述。

> [!TIP]
> 本页面向与 Trilium 同步的程序。仅读取或回答提醒的程序不需要同步协议。对于此类程序，建议使用 ETAPI，如用户指南中的[通过 ETAPI 发送通知](https://docs.triliumnotes.org/user-guide/advanced-usage/etapi/notifications)所述。

## 同步协议中的卡片

每个运行提醒服务的实例都会自行触发其卡片：服务器、每个桌面应用以及移动应用。各实例计算出相同的 `id`。当它们应用相同的时区规则时，也会计算出相同的 `raisedAt`。于是卡片的各个副本具有相同的键 `notificationId`，同步将它们存储为 `notifications` 中的一行。一次生成以其 `raisedAt` 为日期，因此各副本也具有相同的 `utcDateChanged`。在日期相等时，同步带来的行会替换本地行，与其他表一样。通知的[应用变更](https://docs.triliumnotes.org/developer-guide/concepts/sync/notifications-in-the-sync-protocol#applying-a-change)规则同样适用于卡片和其他通知。

设备运行时的时区数据可能比其他设备更旧或更新，例如在某国家更改其规则之后。两台这样的设备可能相隔一小时触发同一发生：同一 `id` 的两次生成，具有两个键。同步之后，每台设备保留较晚的生成。对任一次生成的*忽略*都会在所有设备上覆盖该发生。稍后提醒只有在它结束于另一次生成被触发之后时，才会覆盖另一次生成。

以下是服务器存储的一张卡片，拉取时在 `entity` 中携带：

```json
{
  "notificationId": "DSZJL4N7v1l30mxgjcgio",
  "id": "trilium:reminders:ktdSKvmnRbxriIUO319j",
  "raisedAt": "2026-12-09 19:43:00.000Z",
  "tag": "trilium:reminders:Q068ABu6PyJn:20261209T2138",
  "noteId": "a67axFRB64BQ",
  "category": "reminder",
  "type": "persistent",
  "attentionLevel": "medium",
  "isSensitive": 0,
  "producer": "trilium:reminders",
  "content": "{\"v\":1,\"description\":\"Ends at Dec 9, 2026, 09:48 PM.\\nWeekly planning\",\"handler\":\"trilium:reminders\",\"actions\":[{\"id\":\"snooze\",\"caption\":\"Snooze\",\"icon\":\"bx bx-alarm-snooze\"},{\"id\":\"dismiss\",\"caption\":\"Dismiss\",\"icon\":\"bx bx-check\"}]}",
  "utcDateCreated": "2026-12-09 19:43:00.000Z",
  "utcDateModified": "2026-12-09 19:43:00.000Z"
}
```

*   同步客户端接收任何实例触发的卡片，以及替换它们的条目。
*   这些行是 Trilium 自己的通知，因此客户端按接收到的原样存储它们，不会触发、更改或移除它们。关于此规则，参见[写入数据库](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#writing-to-the-database)。
*   要回答一张卡片，同步客户端通过 ETAPI 或内部 API 将回答发送给某个实例，并使用该实例列出的 `raisedAt`。该实例写入回答，下一次同步将其带给客户端。

## 提醒服务的标签

提醒服务在提醒的笔记上写入三个标签：

| 标签 | Trilium 写入时机 | 每个标签对应 |
| --- | --- | --- |
| `reminder:state` | 用户回答卡片时。 | 提醒键。 |
| `reminder:activated` | 移除关闭提醒的标签或关系时，例如 `#reminder=off` 或 `#archived`。当[已关闭的任务](https://docs.triliumnotes.org/developer-guide/interacting-with-reminders#closed-tasks)再次打开时，Trilium 也会写入它。 | 记录的种类，以及该记录是否可继承。对于已关闭的任务，每条记录各一个。 |
| `reminder:mark` | Trilium 撤回用户标记为已见或已读的卡片时。 | 提醒键的发生、行和标记。 |

*   这些标签各自具有计算得出的 `attributeId`，因此写入相同标签的每个实例都会写入同一行。
*   它们的 `position` 为 0。只有激活记录可以继承，正如它所记录的标签那样。
*   只有 Trilium 写入它们。同步客户端不得写入、更改或移除它们：伪造的状态可以在所有设备上使提醒静默，伪造的记录可以隐藏某个发生。

这些值中的键、发生和时间在[卡片的生成](https://docs.triliumnotes.org/developer-guide/interacting-with-reminders#generations-of-a-card)中描述，哈希在[ID 如何计算](https://docs.triliumnotes.org/developer-guide/interacting-with-reminders#how-the-ids-are-computed)中描述。

### 状态标签

`reminder:state` 存储对某个提醒键的卡片的最后一次回答：

```
value       = key " " occurrence " dismissed " answered " " at
            | key " " occurrence " snoozed " answered " " until " " at

occurrence  = YYYY-MM-DD | YYYY-MM-DD "T" HH:mm
answered    = YYYY-MM-DDTHH:mm:ss.SSSZ
at          = YYYY-MM-DDTHH:mm:ss.SSSZ
until       = YYYY-MM-DDTHH:mm:ssZ

attributeId = hash([ "v1", "reminder:state", noteId, key ])
```

| 部分 | 内容 |
| --- | --- |
| `occurrence` | 被回答发生的开始时间，按提醒时区的时钟。 |
| `answered` | 被回答卡片的 `raisedAt`。 |
| `until` | 稍后提醒结束的时间，精确到整秒。 |
| `at` | 用户回答的时间。 |

以下是*忽略*之后某个提醒的标签：

```json
{
  "attributeId": "qAr6qE3QaDizmTYGaPcC",
  "noteId": "U6SdJmLKsbXd",
  "type": "label",
  "name": "reminder:state",
  "value": "1lJsrbW1KHOK 2026-12-09T21:40 dismissed 2026-12-09T19:37:04.000Z 2026-12-09T19:38:13.619Z",
  "position": 0,
  "utcDateModified": "2026-12-09 19:38:13.620Z",
  "isDeleted": 0,
  "deleteId": null,
  "isInheritable": 0
}
```

在*忽略*之前，同一行的值是一次一分钟的稍后提醒：

```
1lJsrbW1KHOK 2026-12-09T21:40 snoozed 2026-12-09T19:35:00.000Z 2026-12-09T19:37:04Z 2026-12-09T19:36:03.051Z
```

*   只有符合此格式的值才有效。稍后提醒还要求 `until` 至少比 `answered` 晚一秒，且最多比 `at` 晚 368 天。
*   Trilium 只读取计算得出的 `attributeId` 下、位于其自身笔记上、且带有该提醒键的标签。
*   具有新键的提醒（例如在其日期更改之后）具有新的状态标签。旧标签不再有效。

为找出两个值中的*较晚回答*，Trilium 按以下顺序比较：

1.  发生：较晚者胜出。
2.  `at`：较晚者胜出。
3.  键，然后是种类，作为文本：较大者胜出。例如，`snoozed` 胜过 `dismissed`。
4.  整个值作为文本，按 UTF-16 代码单元：较大者胜出。

回答覆盖其键中发生早于被回答发生的卡片。如果回答是*忽略*，或是 `until` 晚于该卡片的稍后提醒，它也覆盖被回答发生的卡片。Trilium 用条目替换回答所覆盖的卡片。

从稍后提醒返回的卡片（带有 `return` 标签或带有 `at` 的 `back` 标签）只被按上述顺序晚于该稍后提醒的回答所覆盖。例如，与稍后提醒具有相同 `at` 的*忽略*不会覆盖该卡片，因为 `snoozed` 胜过 `dismissed`。晚一毫秒的*忽略*会覆盖它。此类卡片的标签没有 `answered`，因此顺序的第 4 步无法适用。在第 1 至第 3 步中与稍后提醒相等的回答（例如具有相同 `at` 的另一次稍后提醒）不会覆盖该卡片，即使它结束得更晚。

### 激活记录

`reminder:activated` 记录关闭提醒的标签或关系被移除的时间。Trilium 随后不会触发相关提醒中在此时间之前结束的发生，因此移除 `#reminder=off` 不会带回它存在期间到期的提醒。

```
value       = kind " " time
kind        = "longhand" | "all" | "self" | "start" | "end"
            | "due:longhand" | "due:start"
time        = YYYY-MM-DDTHH:mm:ss.SSSZ

attributeId = hash([ "v1", "reminder:activated", noteId, kind, isInheritable ])
```

`isInheritable` 是 JSON 值 `true` 或 `false`，`time` 是移除该行的写入的日期。

| 被移除的行 | 种类 | 记录覆盖 |
| --- | --- | --- |
| `#reminder=off` | `longhand` | 日历事件的提醒，关于开始和结束。 |
| `#reminder:notifyBeforeStart=off` | `start` | 日历事件的提醒，关于开始。 |
| `#reminder:notifyBeforeEnd=off` | `end` | 日历事件的提醒，关于结束。 |
| `#due=off` | `due:longhand` | 来自 `#dueDate` 标签的到期日期。 |
| `#due:notifyBeforeStart=off` | `due:start` | 来自 `#dueDate` 标签的到期日期。 |
| `#archived` | `all` | 所有提醒。 |
| `#template` | `self` | 仅其自身笔记的提醒。 |
| `~template` 或 `~inherit` | 旧目标赋予该笔记的内容 | 与种类相同。 |

### 已关闭任务的记录

任务关闭期间，其 `#taskState` 标签显示这一点，标签的日期显示自何时起。当任务再次打开时，没有标签显示该任务曾被关闭。因此 Trilium 也会在 `reminder:activated` 标签中记录它：

```
value        = "closing-ended " began " " ended
             | "closing-began " began
began, ended = YYYY-MM-DDTHH:mm:ss.SSSZ

attributeId  = hash([ "v1", "reminder:activated", noteId, value, false ])
```

| 记录 | 含义 |
| --- | --- |
| `closing-ended` | 任务从 `began` 到 `ended` 处于关闭状态。Trilium 不会触发它省略的、且在此时间内结束的发生。在此时间内结束的稍后提醒视为*忽略*。 |
| `closing-began` | 任务自 `began` 起处于关闭状态，尽管关闭它的标签更旧。例如，用户移除任务的打开状态，任务随后从其项目取得关闭状态。 |

*   `attributeId` 由整个值计算得出，因此每条记录都有自己的一行。没有写入会更改记录，Trilium 也不会移除更早时间的记录。
*   这些记录永不可继承，且仅在其所属的笔记上有效。
*   Trilium 在与任务变更相同的事务中、且在该变更之前写入记录，因此同步会先发送该记录。

### 标记标签

`reminder:mark` 保留被撤回卡片的 `seen` 或 `read` 标记，以便卡片返回时保留其标记：

```
value       = key " " occurrence " " line " " mark
mark        = "seen" | "read"

attributeId = hash([ "v1", "reminder:mark", noteId, key, occurrence, line, mark ])
```

`occurrence` 的写法与状态标签中相同，`line` 的写法与标签中相同：九位三十六进制数字。

## 应用这些标签的变更

当同步带来一行 `reminder:state` 或 `reminder:activated` 时，Trilium 按以下步骤将其与相同 `attributeId` 的本地行比较：

1.  如果其中一行已删除，或者两行不是同名的标签，则[较晚的变更胜出](https://docs.triliumnotes.org/developer-guide/concepts/sync#the-later-change-wins)。
2.  有效的值胜过无效的值。两个无效的值，以及两个相等的值，按日期规则处理。
3.  否则，较大的值胜出：对于状态标签是较晚的回答，对于激活记录是较晚的时间，然后是作为文本的较大值。
4.  如果胜出者同时具有较晚的 `utcDateChanged`，则日期规则一致。传入的胜出者照常存储，本地的胜出者保留。
5.  否则，Trilium 以新日期存储胜出者：另一行日期之后一毫秒，或同步时间（如果更晚）。该行以及接收实例的新实体变更都携带此日期，因此下一次推送会将胜出者发送给其他实例。

*   标记标签和已关闭任务的记录无需合并：写入它们的每个实例都会将相同的值写入同一行。
*   从不写入这些标签的同步客户端可以按日期规则存储它们。同步服务器为合并后的值标注的日期晚于它所替换的值，因此较晚的变更始终是合并后的那个。
*   这些行像任何属性一样被哈希，因此内容检查也会比较它们。保留与同步服务器不同值的客户端会在其扇区的内容检查中失败。

## 等待完整同步

同步的一半可能带来事件的新日期，却没有关闭其提醒的标签。为避免从这种状态触发提醒，实例不会为同步所更改的笔记触发任何提醒，直到同步完成。以下行的变更会使笔记等待：

*   提醒的标签：`#reminder` 及其 `reminder:` 参数、`#due` 及其 `due:` 参数、`#notificationGroup`，以及提醒服务的三个标签。
*   `#archived` 和 `#template`。
*   事件日期的标签：`#startDate`、`#startTime`、`#endDate`、`#endTime` 和 `#recurrence`，重命名它们的 `#calendar:` 标签（例如 `#calendar:startDate`），以及这些标签所命名的标签，还有 `#recurrenceException`。
*   任务的标签：`#dueDate`、`#dueTime`、`#taskRecurrence`、`#taskSeries` 和 `#taskState`。
*   `template` 和 `inherit` 关系。
*   分支。

`notes` 表的变更从不会使笔记等待。

变更会使其*源笔记*等待：变更前后属性的所有者，或变更前后分支的子笔记。当某个父笔记等待时，笔记也会等待；或者当它通过 `template` 或 `inherit` 关系取得的笔记等待时，依此类推向上。例如，当模板的变更等待时，使用该模板的每个笔记也会等待。

任务状态的定义是笔记 `_taskStates` 下的笔记。定义的变更可能同时关闭或打开许多任务。因此，当这些变更之一到达时，`_taskStates` 是源笔记，并且每个带有 `#taskState` 标签（自有或继承）的笔记都随之等待：

*   定义上，或定义从中取得标签的笔记上，`#stateId`、`#isCompleted`、`#markdownSymbol`、`#iconClass` 或 `#archived` 标签的变更，或 `template` 或 `inherit` 关系的变更。
*   这些笔记的分支，或定义顺序的变更。

在同步服务器上，带有此类变更的推送会将其源笔记以及随之等待的笔记的提醒保持最多一小时。当推送的客户端在其运行的内容检查通过后，使用该推送的 `instanceId` 及其 `lastSyncedPush` 发送 `POST /api/sync/converged` 时，保持结束。同步服务器不会为被保持的笔记触发卡片，并保持该笔记的卡片：不弹出提示，也不发送到通知渠道。

`GET /api/sync/changed` 的回答包含 `reminderHolds`，即其他客户端的推送所保持的笔记：

```json
"reminderHolds": {
  "version": "5Zu946ky.1",
  "notes": []
}
```

*   `notes` 将每个被保持的源笔记列为其 `noteId` 与剩余保持毫秒数的一对，例如 `["U6SdJmLKsbXd", 3540000]`。发起请求的客户端的推送被排除在外。
*   列出的笔记之下的笔记，以及通过 `template` 或 `inherit` 关系取得它的笔记，也会等待，尽管列表没有列出它们。当 `_taskStates` 在列表中时，每个带有 `#taskState` 标签的笔记都会等待。
*   当较晚回答的 `notes` 省略了较早回答列出的某个笔记时，客户端会保持该笔记等待，直到其自身的同步完成，无论剩余时间多少。该保持所覆盖的推送的行仍可能在后续回答中传来。空的 `notes` 数组会以这种方式保持较早列表中的每个笔记等待。
*   使用查询参数 `reminderHoldsVersion`（设置为上次收到的 `version`）时，只要列表不变，客户端就会得到不含 `notes` 的回答。此类回答不省略任何笔记：客户端保留其列表以及每个保持的结束时间。
*   没有提醒功能的版本的同步服务器不发送 `reminderHolds`，也不保持任何笔记。
*   根据其同步的数据向用户发出警报的客户端应应用这些规则。否则，它可能在仅部分应用的变更上发出警报。若不发出警报，客户端可以忽略 `reminderHolds`。
*   推送变更的客户端在每次运行结束时发送 `POST /api/sync/converged`。否则，同步服务器会在一小时内不触发其推送笔记的提醒。每次启动时选择新 `instanceId` 的客户端（如 Trilium 所做的那样）会保留每个曾推送的启动的 ID。在下一次运行结束时，它为每个这样的 ID 发送一次请求。

## 另请参阅

*   <a class="reference-link" href="../../Interoperability/Interacting%20with%20reminders.md">与提醒交互</a>，了解卡片、其标签、回答和搜索结果。
*   <a class="reference-link" href="Notifications%20in%20the%20sync%20protocol.md">同步协议中的通知</a>，了解通知表的规则。
*   用户指南中的[提醒](https://docs.triliumnotes.org/user-guide/concepts/notifications/reminders)。