# 通过 ETAPI 发送通知

其他程序可以使用 <a class="reference-link" href="../ETAPI%20(REST%20API).md">ETAPI (REST API)</a> 发出、读取、标记和移除通知。它们还可以显示正在运行的任务的进度，并等待新通知到达。例如，备份任务可以报告备份失败。

关于用户看到的内容，请参阅 <a class="reference-link" href="../../Basic%20Concepts%20and%20Features/Notifications.md">通知</a>。<a class="reference-link" href="API%20Reference.md">API 参考</a> 描述了每个字段和每个响应。

下面的示例是使用 `curl` 和 `jq` 的 Bash 命令。在运行它们之前，请在两个变量中设置你的 ETAPI 令牌和 Trilium 实例的地址：

```sh
TOKEN=z1vA4fkGxjOR_ZXLrZeqHEFOv65yV3882iFCRtNIK9k9iWrHliITNSLQ=
SERVER=http://localhost:8080
```

## 发出通知

```sh
curl -X POST "$SERVER/etapi/notifications" \
    -H "Authorization: $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"id": "backup", "tag": "backup", "title": "The backup failed", "description": "The disk is full.", "attentionLevel": "high"}'
```

通知会出现在按下铃铛后打开的面板中。除非开启了*静默*，否则还会显示一个 toast 提示。在列表中，会提及*通过 ETAPI* 以及 ETAPI 令牌的名称。建议为每个程序使用不同的令牌，并使用你能识别的名称。

最常用的字段有：

| 字段 | 描述 |
| --- | --- |
| `title` | 通知的标题。如果设置了 `noteId`，可以省略它，此时会显示笔记的标题。 |
| `description` | 较长的文本，显示在标题下方。 |
| `id` | 你选择的 ID，用于稍后读取、更改或移除该通知。如果缺失，Trilium 会生成一个。 |
| `tag` | 一组通知共享的名称，用于一起列出或移除它们。 |
| `noteId` | 通知所涉及的笔记。点击通知会打开此笔记。该笔记必须存在。 |
| `attentionLevel` | `low`、`medium`（默认值）或 `high`。 |
| `category` | `general`（默认值）、`reminder` 或 `security`。用户可以在设置中关闭每个类别。 |
| `type` | `standard`（默认值）或 `persistent`。持久通知会一直留在列表中，直到某个请求或其处理程序将其移除。 |

其他字段（如 `link`、`progress` 和 `actions`）的工作方式与 <a class="reference-link" href="../../Scripting/Notifications%20in%20scripts.md">脚本中的通知</a> 中所述相同。请注意，按钮（`actions`）只有在某个前端脚本注册了它们的 `handler` 时才会显示。

*   ID 或标签可以包含字母、数字以及字符 `_ . : -`，最多 100 个字符。
*   使用相同的 `id` 再次发出通知，会用一个新的未读通知替换旧通知。
*   如果多个程序发出通知，建议每个程序的 ID 以其名称开头，例如 `backup:failed`。否则，两个程序可能会互相替换对方的通知。
*   程序可能会发送相同的请求两次，例如在网络错误之后。为了确保通知只存储一次，还要发送 `raisedAt`，其值为事件发生的时间，格式如下一节所示。
*   仅对真正需要关注的内容使用 `high`。已启用的 <a class="reference-link" href="../../Basic%20Concepts%20and%20Features/Notifications/Notification%20channels.md">通知渠道</a> 会转发此类通知，例如转发到你的手机。它们还会转发 `reminder` 类别的持久通知，无论其 `attentionLevel` 为何。转发的通知不会提及是哪个程序发出的，因此建议在标题或描述中写明程序名称。

## 读取通知

要读取单个通知，请使用其 ID：

```sh
curl "$SERVER/etapi/notifications/backup" -H "Authorization: $TOKEN"
```

```json
{
    "id": "backup",
    "raisedAt": "2026-12-01 09:30:00.000Z",
    "updatedAt": "2026-12-01 09:30:00.000Z",
    "state": "pending",
    "type": "standard",
    "category": "general",
    "attentionLevel": "high",
    "producer": "etapi:evnnmvHTCgIn",
    "tag": "backup",
    "title": "The backup failed",
    "description": "The disk is full."
}
```

*   `state` 表示用户对该通知做了什么：`pending`（新）、`seen` 或 `read`。
*   `producer` 表示发出通知的来源。对于程序，它是 `etapi:` 后跟其令牌的 ID。以 `trilium:` 开头的值属于 Trilium 自身的通知。

要列出通知（从最新到最旧）：

```sh
curl "$SERVER/etapi/notifications?tag=backup" -H "Authorization: $TOKEN"
```

通知位于响应的 `notifications` 字段中。不带参数时，列表包含所有通知。参数可以组合使用：

| 参数 | 仅列出满足以下条件的通知 |
| --- | --- |
| `tag` | 具有此标签 |
| `category` | 属于此类别 |
| `state` | 处于此状态：`pending`、`seen` 或 `read` |

## 将通知标记为已看到或已读

```sh
curl -X PATCH "$SERVER/etapi/notifications/backup" \
    -H "Authorization: $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"state": "read"}'
```

*   `seen` 会将通知从铃铛上显示的数字中移除。`read` 将其标记为已读，等同于点击其旁边的圆点。
*   通知不能回到更早的状态。例如，已读通知不能再次变为新通知。
*   要标记一组通知，请向列表发送相同的请求，并使用选择该组的参数，例如 `"$SERVER/etapi/notifications?tag=backup"`。要标记所有通知，请使用 `?all=true`。
*   Trilium 自身的通知（例如其安全提示）可以读取，但不能标记或移除。针对组的请求会跳过它们。提醒则会被应答，如下文*应答提醒*所述。

> [!NOTE]
> 通知渠道在转发通知前会等待几分钟。如果程序在此期间标记或移除了该通知，渠道将不会转发它。因此，只标记用户不再需要看到的通知。

## 更改通知

只要通知是使用相同的令牌发出的，同一个请求也可以更改通知的文本、图标、进度和按钮：

```sh
curl -X PATCH "$SERVER/etapi/notifications/backup" \
    -H "Authorization: $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"description": "The disk is full. The next try is at 22:00."}'
```

更改通知不会显示新的 toast，已读通知会保持已读。空字符串会清除文本。要更改其他字段（例如关注级别），请重新发出该通知。

## 移除通知

要移除单个通知：

```sh
curl -X DELETE "$SERVER/etapi/notifications/backup" -H "Authorization: $TOKEN"
```

要移除一组通知，请使用与列表相同的参数选择它：

```sh
curl -X DELETE "$SERVER/etapi/notifications?tag=backup" -H "Authorization: $TOKEN"
```

*   针对组的请求必须使用 `tag`、`category` 或 `state` 来选择它。要清空整个列表（等同于*全部清除*），请使用 `?all=true`。
*   移除组不会移除持久通知。要移除其中一个，请使用其 ID。

## 查找提醒

程序可以查找日期在某个日期范围内的 <a class="reference-link" href="../../Basic%20Concepts%20and%20Features/Notifications/Reminders.md">提醒</a>。例如，列出未来七天内的提醒（包括已忽略的）：

```sh
curl -G "$SERVER/etapi/reminders" \
    -H "Authorization: $TOKEN" \
    --data-urlencode "range=TODAY -> TODAY+6" \
    --data-urlencode "includeDismissed=true"
```

```json
{
    "results": [
        {
            "noteId": "aBcDeFgHiJkL",
            "definition": "reminder:aBcDeFgHiJkL@2027-03-16 14:30 notifyBeforeStart=30m | Dentist",
            "notifyBefore": "start",
            "startDate": "2027-03-16",
            "startTime": "14:30",
            "description": "Dentist",
            "notifyBeforeStartMinutes": 30,
            "occurrence": {
                "date": "2027-03-16",
                "time": "14:30",
                "notifyDate": "2027-03-16",
                "notifyTime": "14:00",
                "isDismissed": false
            }
        }
    ]
}
```

*   范围的写法与搜索中 `note.hasReminderFor()` 的值相同，例如 `2027-03-16`、`2027-03` 或 `TODAY -> TODAY+6`。`TODAY` 和 `NOW` 遵循服务器的时钟。
*   `--data-urlencode` 会对箭头和 `+` 号进行编码。原样发送的 `+` 会作为空格到达。
*   每个结果都是一个提醒，其字段与脚本中相同，并带有在 `occurrence` 中找到的日期。一个既在事件开始时又在结束时通知的提醒会作为两个结果返回，每个通知一个，且 `notifyBefore` 为 `start` 或 `end`。每个结果在 `occurrence.notifyDate` 和 `occurrence.notifyTime` 中都有其自身通知的计算日期和时间。关于字段以及 `includeAdvanceNotification` 和 `startsAfter` 选项，请参阅 <a class="reference-link" href="../../Basic%20Concepts%20and%20Features/Notifications/Reminders.md">提醒</a> 的*脚本中的提醒*一节。
*   结果包括会通知的截止日期，其 `"class": "due"`。要仅获取这些，请添加参数 `class=due`；要仅获取其他提醒，请使用 `class=reminder`。
*   带有 `"isSuppressed": true` 的结果属于已完成或已取消的任务。在任务再次打开之前，它不会显示通知。
*   参数 `ancestorNoteId`、`ancestorDepth`、`orderBy`、`orderDirection` 和 `limit` 的工作方式与搜索笔记时相同。`limit` 计算的是提醒数，而不是笔记数。

程序通过使用 `POST /etapi/attributes` 向笔记添加 `#reminder` 标签来创建提醒，并通过删除该标签来移除它。对于截止日期，它使用 `#due` 标签。

## 应答提醒

程序可以应答 <a class="reference-link" href="../../Basic%20Concepts%20and%20Features/Notifications/Reminders.md">提醒</a> 的通知，与使用*稍后提醒*和*忽略*按钮相同。例如，程序可以在手表上显示你的提醒，并从那里将它们稍后提醒。

等待应答的提醒有一个以 `trilium:reminders` 开头的 `handler`。要列出这些通知：

```sh
curl -s "$SERVER/etapi/notifications?category=reminder" -H "Authorization: $TOKEN" \
    | jq '.notifications[] | select(.handler // "" | startswith("trilium:reminders")) | {id, raisedAt, title}'
```

要应答提醒，请在地址中发送其 `id`，并在请求中发送其 `raisedAt`。在下面的示例中，`ID` 保存提醒的 `id`：

```sh
ID=trilium:reminders:Xb7qkK2mWcZ1aP0yT4sE
```

如果提醒在此期间已被应答（例如在另一台设备上），Trilium 会拒绝该请求。这样，程序永远不会应答用户尚未看到的较新通知，也永远不会覆盖在其他地方给出的应答。

### 稍后提醒

```sh
curl -X POST "$SERVER/etapi/notifications/$ID/snooze" \
    -H "Authorization: $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"raisedAt": "2026-12-14 07:00:00.000Z", "duration": "1h"}'
```

```json
{ "answer": "snoozed", "occurrence": "2026-12-14T09:00", "until": "2026-12-14 08:00:01.000Z" }
```

*   `duration` 的写法与标签中相同，例如 `10m`、`1h30m` 或 `2d`。如果不提供，提醒将按其自身的稍后提醒时长进行稍后提醒；如果没有，则为 10 分钟。
*   `until` 是提醒再次出现的时间。

### 忽略提醒

```sh
curl -X POST "$SERVER/etapi/notifications/$ID/dismiss" \
    -H "Authorization: $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"raisedAt": "2026-12-14 07:00:00.000Z"}'
```

带有 `askForReschedule` 选项的提醒在*忽略*后会要求提供新日期。程序可以在同一个请求中作为 `start` 发送新日期：

```sh
curl -X POST "$SERVER/etapi/notifications/$ID/dismiss" \
    -H "Authorization: $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"raisedAt": "2026-12-14 07:00:00.000Z", "start": "2027-06-30 09:00"}'
```

*   `start` 的写法与标签中的日期相同，为 `YYYY-MM-DD`，如有需要可加上时间 `HH:mm`。时区是提醒的时区，在设置的*提醒*卡片中设置。
*   新日期必须在未来，并且提醒必须能够接受它。例如，开始和结束日期保存在同一个标签中的日历事件不能被移动，使其在另一天结束。如果日期被拒绝，提醒不会被忽略，因此程序可以要求另一个日期。
*   如果 `start` 是提醒已有的日期，则提醒只会被忽略，应答中没有 `start`。
*   重复提醒或没有 `askForReschedule` 的提醒不接受 `start`。日历事件或其他笔记也使用其日期的任务也不接受：即具有子笔记并在可继承标签中保存日期的任务，或被其他笔记通过 `template` 或 `inherit` 关系使用的任务。新日期也会移动那些笔记。在提醒刚被更改后（例如编辑了其日期），`start` 也会被拒绝，直到 Trilium 更新了通知。再次读取该提醒：如果它仍在等待，则可以在不提供新日期的情况下忽略它。
*   对于既在开始时又在结束时通知的提醒，只有最后调度的通知接受 `start`，通常是关于结束的那个。对另一个的稍后提醒不会改变这一点。要检查通知，请读取其 `asksForReschedule`。

### 设置任务的状态

关于任务截止日期的通知还有*标记为…*按钮，在其 `actions` 中列为 `mark`。程序无法通过 ETAPI 按下此按钮。相反，请忽略提醒，然后设置笔记的 `#taskState` 标签，例如设置为 `done`。如果顺序相反，Trilium 会拒绝忽略提醒，因为已完成的任务不显示通知。

### 读取提醒

要了解按钮会做什么，请读取通知的提醒：

```sh
curl "$SERVER/etapi/notifications/$ID/reminder" -H "Authorization: $TOKEN"
```

```json
{
    "id": "trilium:reminders:Xb7qkK2mWcZ1aP0yT4sE",
    "raisedAt": "2026-12-14 07:00:00.000Z",
    "noteId": "Kq2PSoZsLnPx",
    "class": "reminder",
    "occurrence": "2026-12-14T09:00",
    "isWaiting": true,
    "isHeld": false,
    "snooze": "10m",
    "asksForReschedule": true,
    "isEntryDate": false,
    "notifyBefore": "start",
    "start": "2026-12-14 09:00",
    "zone": "Europe/Bucharest"
}
```

| 字段 | 描述 |
| --- | --- |
| `class` | `reminder`，或截止日期的 `due`。如果提醒在显示后被更改或移除，则为 `null`。 |
| `isWaiting` | 如果提醒正在等待应答，则为 `true`。当列表仍显示按钮但来自另一台设备的应答刚刚到达时、当提醒的任务刚刚完成时，或当提醒刚刚失去此日期时（例如通过 `#recurrenceException`），它可能为 `false`。 |
| `snooze` | 稍后提醒请求没有 `duration` 时使用的时长。 |
| `asksForReschedule` | 如果忽略请求接受 `start`，则为 `true`。对于既在开始时又在结束时通知的提醒，只有最后调度的通知接受它。 |
| `start` | 提醒的当前日期。 |
| `notifyBefore` | `start` 或 `end`：通知是关于事件的开始还是结束。 |
| `isEntryDate` | 如果日期属于日历事件或是任务的截止日期，则为 `true`。新日期随后会移动该事件或截止日期及其所有提醒。 |
| `answer`、`until` | 对于已被应答的提醒：`snoozed` 及其再次出现的时间，或 `dismissed`。 |
| `isHeld` | 当 Trilium 阻止提醒显示 toast 和发送到通知渠道时（例如在同步过程中），为 `true`。已被应答的提醒始终为 `true`。 |

*   应答适用于所有设备，与按下按钮相同。
*   通常通知会作为已读条目留在列表中，说明它是如何被应答的。如果*提醒*类别被关闭，则通知会被移除。应答仍然有效，但之后对此通知的请求将找不到任何内容。
*   如果两台设备同时应答同一个提醒，列表中的条目可能显示未胜出的应答。`answer` 始终显示有效的应答。
*   提醒不能通过 ETAPI 标记或移除。请应答它们。
*   建议将提醒转发到其他地方（例如手机）的程序跳过 `"isHeld": true` 的提醒，并在稍后再次检查它们。
*   所有程序合计每分钟最多可应答 10 个提醒；当 Trilium 同时显示许多提醒时，数量会更少。

## 等待新通知

对通知做出反应的程序不需要每隔几秒请求一次列表。相反，它可以请求一次，Trilium 会在有变化时立即应答：

1.  每个包含列表的应答也有一个 `version`。
2.  在下一个请求中发送此 `version`，并添加 `wait`，值为秒数，最多 60。
3.  Trilium 会在列表变化时立即应答。如果在此期间没有变化，它会以状态 `204` 和无内容应答。
4.  从第 2 步重复。

下面的脚本会在每次变化时打印新通知：

```sh
#!/usr/bin/env bash

# Configuration
TOKEN=z1vA4fkGxjOR_ZXLrZeqHEFOv65yV3882iFCRtNIK9k9iWrHliITNSLQ=
SERVER=http://localhost:8080

if ! command -v jq > /dev/null; then
    echo "This script needs jq. Please install it first." >&2
    exit 1
fi

# The version of the list that the script saw last. Empty at the start.
VERSION=""

while true; do
    # Ask for the new notifications. Trilium waits up to 50 seconds for a change.
    STATUS=$(curl -s -o answer.json -w "%{http_code}" --max-time 60 \
        -H "Authorization: $TOKEN" \
        "$SERVER/etapi/notifications?state=pending&version=$VERSION&wait=50")

    if [ "$STATUS" = "200" ]; then
        # The list changed. Remember its version, then print the notifications.
        VERSION=$(jq -r '.version' answer.json)
        jq -r '.notifications[] | "\(.raisedAt)  \(.title // "(no title)")"' answer.json
    elif [ "$STATUS" = "204" ]; then
        # Nothing changed in 50 seconds. Ask again.
        continue
    else
        # Trilium could not be reached, or it refused the request. Try again later.
        echo "The request failed with status $STATUS. Trying again in 30 seconds." >&2
        sleep 30
    fi
done
```

请务必替换 `TOKEN` 和 `SERVER` 的值。

*   应答始终包含由参数选择的整个列表，而不仅仅是新通知。
*   标记为已看到的通知不再出现在 `state=pending` 列表中。然而，这并不能保证程序只处理每个通知一次，因为程序的另一个副本可能已经收到了它。如果这很重要，请存储程序已处理的每个通知的 `id` 和 `raisedAt`。
*   请将 `wait` 保持在 Trilium 前面任何反向代理的超时时间之下，通常为 60 秒。给请求本身比 `wait` 稍多一点时间，如脚本中的 `--max-time 60` 所做的那样。
*   如果状态不是 `200` 或 `204`，请在下一个请求前等待一段时间，如脚本所做的那样。

## 显示进度

对于需要一段时间的任务，程序可以显示进度通知。它出现在列表顶部，带有进度条。它不显示 toast，也从不存储。

```sh
# Show the notification, or update it. The last part of the address is an ID of your choice.
curl -X PUT "$SERVER/etapi/transient-notifications/photo-import" \
    -H "Authorization: $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"title": "Importing photos", "progress": 0.4, "progressLabel": "40 of 100"}'

# Remove it when the task is done.
curl -X DELETE "$SERVER/etapi/transient-notifications/photo-import" -H "Authorization: $TOKEN"
```

*   `progress` 从 `0` 到 `1`。负值（例如 `-1`）会显示动画进度条，用于长度未知的工作。
*   通知会在最后一次 `PUT` 后一分钟消失。在任务运行期间，每 20 到 30 秒再次发送它，即使没有任何变化。
*   它只显示在连接到服务器或接收请求的桌面应用的窗口中。它不会同步到其他设备。
*   只有创建它的令牌才能更改或移除它。

## 受保护的笔记

ETAPI 从不返回关于[受保护的笔记](../../Basic%20Concepts%20and%20Features/Notes/Protected%20Notes.md)的通知的私有文本。此类通知具有 `"sensitive": true`。

要发出关于受保护笔记的通知，请仅发送其 `noteId`，不带标题或描述。这样，当受保护会话打开时，通知会显示笔记的标题。如果你确实发送了标题或描述，它们只会在受保护会话中显示，并且如果请求到达时受保护会话未打开，它们会丢失。

## 限制和错误

*   每个令牌每分钟最多可发出或更改 30 个通知，每天最多 500 个。标记和移除通知不计入这些限制。
*   一个通知最多可包含 8 KiB 的文本和按钮。进度通知最多可包含 2 KiB。
*   每个令牌同时最多可显示 10 个进度通知，并最多有 10 个等待新通知的请求。
*   所有程序合计每分钟最多可应答 10 个提醒；当 Trilium 同时显示许多提醒时，数量会更少。

当请求失败时，应答包含 `code` 和 `message`。最常见的代码是：

| 状态 | 代码 | 含义 |
| --- | --- | --- |
| 400 | `PROPERTY_NOT_ALLOWED`、`PROPERTY_VALIDATION_ERROR` | 字段或参数未知，或其值错误。消息会提及是哪一个。 |
| 400 | `NOTIFICATION_INVALID_INPUT` | 通知没有 `title`、`noteId` 或 `link`。 |
| 400 | `NOTIFICATION_RESERVED_NAME` | ID、标签或处理程序以 `trilium:` 开头，或请求试图标记、更改或移除 Trilium 自身的通知（包括提醒）。 |
| 400 | `REMINDER_DATE_PASSED` | 提醒的新日期在过去。 |
| 400 | `REMINDER_DATE_UNWRITABLE` | 提醒无法移动到该日期。 |
| 404 | `NOTIFICATION_NOT_FOUND` | 没有具有此 ID 的通知。 |
| 404 | `REMINDER_NOT_FOUND` | 没有具有此 ID 的提醒，或它已被应答并从列表中移除。 |
| 409 | `NOTIFICATION_CATEGORY_OFF` | 用户已关闭通知的类别，因此它未被存储。 |
| 409 | `NOTIFICATION_NOT_OWNER` | 通知由其他来源发出，因此其文本无法更改。对于进度通知，这意味着另一个令牌已使用此 ID。 |
| 409 | `NOTIFICATION_TRANSIENT_LIMIT` | 当前显示的进度通知过多。 |
| 409 | `REMINDER_NOT_WAITING` | 提醒已被应答，或它已更改。请再次读取它。 |
| 409 | `REMINDER_NO_RESCHEDULE` | 提醒不接受新日期，或它刚刚被更改。请再次读取它。 |
| 429 | `NOTIFICATION_BUDGET`、`NOTIFICATION_DAILY_BUDGET`、`NOTIFICATION_WAIT_LIMIT`、`REMINDER_BUDGET` | 请求过多。在发送下一个请求前等待一段时间。 |

<a class="reference-link" href="API%20Reference.md">API 参考</a> 列出了每个请求的所有可能应答。

## 另请参阅

*   <a class="reference-link" href="../../Scripting/Notifications%20in%20scripts.md">脚本中的通知</a>，了解通知的其他字段、其按钮及其处理程序。
*   <a class="reference-link" href="../../Basic%20Concepts%20and%20Features/Notifications/Notification%20channels.md">通知渠道</a>，用于在 Trilium 之外发送重要通知。