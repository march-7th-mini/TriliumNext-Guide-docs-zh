# 同步

Trilium 在设备之间同步文档：桌面应用、移动应用和服务器安装。每个设备保留自己的数据库副本。一个安装是同步服务器，其他设备与它同步。

*   设备可以在离线时更改文档。它的更改会在下次同步时到达其他设备。
*   只有自上次同步以来的更改会被传输。
*   当两个设备更改同一行时，较晚的更改获胜。Trilium 不会合并两个版本，也不会显示冲突。
*   受保护笔记的标题和内容在传输时是加密的，与它们存储时一样。

要查看同步实际发出的请求，请用<a class="reference-link" href="Synchronisation/Tracing%20a%20sync.md">跟踪同步</a>记录一次同步。

同步客户端的代码（TypeScript、Kotlin、Swift、Rust 和 Python）位于<a class="reference-link" href="Synchronisation/Sync%20client%20code.md">同步客户端代码</a>。

## 同步架构

```mermaid
graph TB
    Desktop1[Desktop 1<br/>Client]
    Desktop2[Desktop 2<br/>Client]

    subgraph SyncServer["Sync Server"]
        SyncService[Sync routes<br/>- Login<br/>- Push and pull<br/>- Content check]
        SyncDB[(Database<br/>entity_changes)]
    end

    Desktop1 -->|HTTP requests| SyncService
    Desktop2 -->|HTTP requests| SyncService
    SyncService --> SyncDB
```

*   客户端发送每个请求，同步服务器只负责应答。服务器从不联系其客户端，因此客户端会在自己下一次同步时收到其他设备的更改。
*   服务器安装通常是同步服务器。桌面应用的内置服务器也可以作为另一个桌面应用的同步服务器，如用户指南中的[同步](https://docs.triliumnotes.org/user-guide/setup/synchronization)所述。
*   WebSocket 不会将设备彼此连接。它将后端与其自己的窗口连接，如 [WebSocket 更新](#websocket-更新)所述。

## 核心概念

### 实体变更

同步表中每一行的每次更改都会作为实体变更记录在 `entity_changes` 表中：

| 列 | 描述 |
| --- | --- |
| `id` | 变更的位置。SQLite 为行编号，一行的新变更会获得新的 `id`。 |
| `entityName` | 被更改行的表：`notes`、`branches`、`attributes`、`revisions`、`attachments`、`blobs`、`options`、`etapi_tokens`，或通知的四个表之一。`note_reordering` 记录笔记子项的新顺序。 |
| `entityId` | 被更改行的键。对于 `note_reordering`，是父笔记的 ID。 |
| `hash` | 行值的哈希，[内容检查](#检查内容)会对其进行比对。 |
| `isErased` | 当行被擦除（即永久删除）时为 `1`。 |
| `changeId` | 12 个随机字母和数字，每次更改都是新的。 |
| `componentId` | 做出更改的界面组件，或 `NA`。 |
| `instanceId` | 做出更改或通过同步发送更改的 Trilium 实例。每个实例在启动时选择一个新的 ID。 |
| `isSynced` | 当变更同步时为 `1`。仅对每个设备自己保留的选项为 `0`。 |
| `utcDateChanged` | 行更改的时间，以 UTC 表示。 |

每一行只有一个实体变更，因为 `entityName` 和 `entityId` 的组合是唯一的。当行再次更改时，Trilium 会替换其实体变更，并赋予新的 `id`。`recent_notes` 表没有实体变更，也不同步。

表的实体类在 `hashedProperties` 中列出 `hash` 覆盖的值。Trilium 在每个值后写入 `|`，并为已删除的行添加 `|deleted`。`hash` 是该文本的 Base64 SHA-1 的前 10 个字符。大多数表不将日期包含在内。对于 blob，`hash` 是其 `blobId`、内容及其文本表示的完整 Base64 SHA-1，如<a class="reference-link" href="Synchronisation/Content%20hashing.md">内容哈希</a>所述。

### 同步位置

每个设备保留两个位置，作为不同步的选项：

*   `lastSyncedPull` 是设备拉取的同步服务器最后一个实体变更的 `id`。
*   `lastSyncedPush` 是设备推送的最后一个本地实体变更的 `id`。

同步协议本身有一个版本，在此版本的 Trilium 中为 42。客户端与其同步服务器必须使用相同的版本。

### 变更跟踪

Trilium 在同一事务中写入实体变更及其行。`AbstractBeccaEntity.save()` 调用 `packages/trilium-core/src/services/entity_changes.ts` 中的 `putEntityChange()`。直接用 SQL 写入行的代码也必须写入其实体变更，否则该行不会同步。

## 同步协议

### 一次同步运行

客户端按轮次运行这些步骤，直到内容检查通过：

1.  `GET /api/setup/status`：客户端检查同步服务器是否使用相同版本的同步协议。如果服务器还没有数据库，客户端首先用 `POST /api/setup/sync-seed` 向其发送文档的身份信息。
2.  `POST /api/login/sync`：客户端[登录](#登录)。
3.  `PUT /api/sync/update`：客户端[推送](#推送更改)其更改。没有要推送的更改时，它不发送请求。
4.  `GET /api/sync/changed`：客户端[拉取](#拉取更改)服务器的更改。
5.  `PUT /api/sync/update`：客户端再次推送。
6.  `POST /api/sync/finished`。
7.  `GET /api/sync/check`：[内容检查](#检查内容)。如果自上次通过的检查以来没有任何更改，客户端会跳过它。

检查失败会开始另一轮。在最后一轮之后，客户端发送 `POST /api/sync/converged`，然后下载[延迟的 blob](#拉取更改)。

新客户端的首次同步发出了这些请求：

```
GET  /api/setup/sync-seed
GET  /api/setup/status
POST /api/login/sync
GET  /api/sync/changed
GET  /api/sync/changed
POST /api/sync/finished
GET  /api/sync/check
POST /api/sync/converged
POST /api/sync/blob-sizes
GET  /api/sync/blobs/BGGWzT9mhxZhkqFcFLgY
```

最后一个请求对 16 个延迟的 blob 中的每一个重复。客户端没有发送推送，因为新客户端没有自己的更改。

### 登录

客户端在设置期间获得文档密钥。通过 `GET /api/setup/sync-seed`，它发送同步服务器的密码，并接收选项 `documentId` 和 `documentSecret`。没有数据库的同步服务器则相反，通过 `POST /api/setup/sync-seed` 从客户端获取它们。

在每一轮，客户端用密钥登录：

```
POST /api/login/sync
{"timestamp":"2026-12-08 13:48:48.117Z","syncVersion":42,"hash":"keD4F56fDJH5STDNkRgn3PTvatVpyNjppYFQv4Jvqnk=","pullCursor":0}
```

同步服务器应答：

```
{"instanceId":"3NDK34z0BJMQ","maxEntityChangeId":2287,"blobUploads":true}
```

*   `hash` 是 `timestamp` 的 HMAC-SHA256，以文档密钥为密钥，采用 Base64。
*   当 `timestamp` 与同步服务器的时钟相差超过 5 分钟，或 `syncVersion` 与其自身不同时，登录失败。
*   `pullCursor` 是客户端的 `lastSyncedPull`。高于同步服务器最新实体变更的游标表明其数据目录被恢复、移动或回滚。服务器随后暂停向[通知渠道](https://docs.triliumnotes.org/user-guide/concepts/notifications/channels)转发通知，直到用户在通知设置中确认。确认后，不超过已确认值的游标在 48 小时内不会暂停任何内容。更多信息，请参见<a class="reference-link" href="Synchronisation/Notifications%20in%20the%20sync%20protocol.md">同步协议中的通知</a>。
*   应答设置会话 cookie，客户端在后续请求中发送它。同步路由只接受此登录创建的会话。
*   `instanceId` 是同步服务器的实例 ID。如果它是客户端的实例 ID，则客户端被配置为与自身同步，同步会因错误而停止。
*   `maxEntityChangeId` 是同步服务器最新的实体变更。如果 `lastSyncedPull` 更高，客户端会将其降低到此值。客户端随后会错过它尚未拥有的、直到此值的实体变更。其中之一可能是暂停通知，服务器在应答之前会发出它。内容检查会找到它们的扇区，Trilium 会再次将它们排队。
*   当服务器在推送之前接受大 blob 的内容时，`blobUploads` 为 `true`。

<a class="reference-link" href="Synchronisation/Sync%20client%20code/Logging%20in%20to%20a%20sync%20server.md">登录到同步服务器</a>以五种语言展示了设置和登录。

### 推送更改

`PUT /api/sync/update` 发送 `lastSyncedPush` 之后的实体变更，每次最多 1,000 个。主体是一个 JSON 对象，包含 `entities`（变更记录）和 `instanceId`（客户端的实例 ID）。记录的形式与拉取中相同。

*   删除在不带其行的情况下发送。行已不存在的更改不会被发送。
*   在同步服务器上，每个推送的更改都会获得自己的 `id`。
*   客户端省略它从同步服务器拉取的更改：它们的 `instanceId` 是服务器的实例 ID。
*   超过 1,000,000 个 UTF-16 代码单元的主体通过[分页](#分页推送)发送，带有 `pageCount`、`pageIndex` 和 `requestId` 标头。客户端的每个请求都有这些标头。
*   如果 `blobUploads` 为 `true`，则对其 blob 大小没有限制的设备会先[上传其 blob](#上传-blob)（大于 32 KiB 的）。它使用 `PUT /api/sync/blobs/:blobId`，推送会指明上传，而不是携带内容。
*   同步服务器在一个事务中应用推送的更改，并应答 `204 No Content`。

推送的代码位于<a class="reference-link" href="Synchronisation/Sync%20client%20code/Pushing%20changes%20to%20a%20sync%20server.md">推送更改到同步服务器</a>。

#### 分页推送

Trilium 将请求的 JSON 文本切成 1,000,000 个 UTF-16 代码单元的分页，并以 UTF-8 将每个分页作为独立请求发送。这些分页共享一个 `requestId`，`pageCount` 是它们的数量，`pageIndex` 从 0 开始计数。多个分页中的一页类型为 `text/plain`，单页请求为 `application/json`。同步服务器对推送的每个分页应答 `204 No Content`。它单独解码每个分页，并将其添加到之前分页的文本中。在最后一个分页时，它解析文本并应用推送。它会丢弃下一个分页在 20 分钟内未到达的推送。

*   每个分页必须包含完整的字符。基本多语言平面之外的字符（如 🎉）占用两个 UTF-16 代码单元，UTF-8 无法单独编码其中之一。如果切割落在它们之间，字符会丢失：例如，Node.js 会将每一半作为 U+FFFD 发送。同步服务器用替换字符存储该行，并保留客户端计算的哈希，因此内容检查不会发现该更改。要保持此类字符完整，请将切割移到它之前，或在切割文本之前将其写为 JSON 转义，例如 🎉 的 `\ud83c\udf89`。
*   按顺序发送分页，每个分页在前一个分页的应答之后。发送两次的分页会被添加两次，这可能会在无错误的情况下更改推送的值。如果某个分页失败，请从第 0 页重新发送推送，并使用新的 `requestId`。

此推送被切成两个短分页以展示形式。切割落在 🎉 的两个代码单元之间，因此它移到了 🎉 之前：

```
PUT /api/sync/update
Content-Type: text/plain
pageCount: 2
pageIndex: 0
requestId: Z0lBypTUd6

{"entities":[{"entityChange":{"entityName":"notifications","entityId":"xnAjcmf1wAiG0mxevac59","hash":"ybdS0ajk/7","isErased":0,"changeId":"p0TeCrHoBs91","componentId":"NA","instanceId":"WireExample1","isSynced":1,"utcDateChanged":"2026-12-08 15:41:44.061Z"},"entity":{"notificationId":"xnAjcmf1wAiG0mxevac59","id":"myapp:export","raisedAt":"2026-12-08 15:41:44.061Z","tag":null,"noteId":null,"category":"general","type":"standard","attentionLevel":"low","isSensitive":0,"producer":"myapp","content":"{\"v\":1,\"title\":\"
```

```
PUT /api/sync/update
Content-Type: text/plain
pageCount: 2
pageIndex: 1
requestId: Z0lBypTUd6

🎉 The export finished\"}","utcDateCreated":"2026-12-08 15:41:44.061Z","utcDateModified":"2026-12-08 15:41:44.061Z"}}],"instanceId":"WireExample1"}
```

同步服务器存储了标题 `🎉 The export finished`。

#### 上传 blob

上传 blob 的设备会在推送之前，用 `PUT /api/sync/blobs/:blobId` 发送每个大于 32 KiB 的 blob 的内容。主体是字节形式的内容，文本采用 UTF-8，以 `application/octet-stream` 发送。大于 1,000,000 字节的 blob 会分页发送，这些分页共享一个 `requestId`。

在推送中，blob 的记录不带其内容。它有 `contentEncoding: "uploaded"` 和 `uploadId`（上传的 `requestId`）。同步服务器从上传中获取内容。当它没有此 blob 且此 ID 的上传时，它会以 `400` 拒绝整个推送。它会丢弃 20 分钟内没有推送指明的上传。

同步服务器应用的推送会耗尽它的上传：使用相同 `uploadId` 的第二次推送会得到 `400`。当推送失败或其应答未到达时，请使用新的上传 ID 再次上传其 blob，然后再次发送推送。

同步服务器仅在行的实体变更仍具有此 `changeId` 时跳过它已应用的更改，如[应用更改](#应用更改)所述。在该行的另一次更改之后，由其他规则决定。此时 `note_reordering` 记录会再次被应用，无论日期如何，其顺序会替换其后到来的顺序。因此，如果推送有 `note_reordering` 记录，请在再次发送推送之前先拉取。如果拉取返回同一父笔记的 `note_reordering` 记录，则自上次拉取以来同步服务器上的顺序已更改。在再次发送你的顺序之前，决定保留两个顺序中的哪一个。

此上传发送了一个 40,000 字节的 blob，推送指明了它：

```
PUT /api/sync/blobs/hXyG1UY1g9VL4ZGUb4pC
Content-Type: application/octet-stream
pageCount: 1
pageIndex: 0
requestId: znKnGnAPC0
```

```
PUT /api/sync/update
Content-Type: application/json
pageCount: 1
pageIndex: 0
requestId: XkkP0destP

{
  "entities": [
    {
      "entityChange": {
        "entityName": "blobs",
        "entityId": "hXyG1UY1g9VL4ZGUb4pC",
        "hash": "rpi+NKjVOC8/DtwX22bJH1ofiOY=",
        "isErased": 0,
        "changeId": "83XmnPs3sXQJ",
        "componentId": "NA",
        "instanceId": "WireExample1",
        "isSynced": 1,
        "utcDateChanged": "2026-12-08 15:11:23.456Z"
      },
      "entity": {
        "blobId": "hXyG1UY1g9VL4ZGUb4pC",
        "content": null,
        "textRepresentation": null,
        "dateModified": "2026-12-08 17:11:23.456+0200",
        "utcDateModified": "2026-12-08 15:11:23.456Z"
      },
      "contentEncoding": "uploaded",
      "uploadId": "znKnGnAPC0"
    }
  ],
  "instanceId": "WireExample1"
}
```

### 拉取更改

```
GET /api/sync/changed?instanceId=LzQZErIyao7D&lastEntityChangeId=0&logMarkerId=FQvm1HgplV&deferBlobsOver=32768&contentAsText=1
```

同步服务器应答 `lastEntityChangeId` 之后的实体变更，每个都带有其行。此应答有 1,663 条记录，示例保留了其中一条：

```json
{
  "entityChanges": [
    {
      "entityChange": {
        "id": 3,
        "entityName": "notes",
        "entityId": "root",
        "hash": "wpQYh93lLP",
        "isErased": 0,
        "changeId": "dz0qvXvCHCsK",
        "componentId": "NA",
        "instanceId": "3NDK34z0BJMQ",
        "isSynced": 1,
        "utcDateChanged": "2026-12-08 13:48:35.012Z"
      },
      "entity": {
        "noteId": "root",
        "title": "root",
        "isProtected": 0,
        "type": "text",
        "mime": "text/html",
        "blobId": "z4PhNX7vuL3xVChQ1m2A",
        "isDeleted": 0,
        "deleteId": null,
        "dateCreated": "2026-12-08 15:48:35.009+0200",
        "dateModified": "2026-12-08 15:48:35.012+0200",
        "utcDateCreated": "2026-12-08 13:48:35.009Z",
        "utcDateModified": "2026-12-08 13:48:35.012Z"
      }
    }
  ],
  "lastEntityChangeId": 2287,
  "outstandingPullCount": 0,
  "reminderHolds": {
    "version": "5Zu946ky.1",
    "notes": []
  }
}
```

*   查询中的 `instanceId` 是客户端的实例 ID。同步服务器省略此实例推送的更改。
*   应答可能大于 8 MiB。同步服务器会添加记录，直到其估计大小超过 8 MiB，并且仍会添加超过此大小的记录。例如，9 MiB 的二进制 blob 以 Base64 形式出现在略超过 12 MiB 的应答中。要将大 blob 的内容排除在应答之外，请发送 `deferBlobsOver` 或 `maxBlobContentSize`。
*   客户端在一个事务中应用每个应答，连同其新的 `lastSyncedPull`（即 `lastEntityChangeId`）。在应用应答时，客户端已经请求下一个应答。
*   没有记录的应答结束拉取。其 `lastEntityChangeId` 仍可能高于 `lastSyncedPull`，因为同步服务器跳过了客户端推送的更改。客户端也会保存它。
*   已擦除的行不带 `entity`。
*   `deferBlobsOver=32768` 请求大于 32 KiB 的 blob 不带其内容。运行结束后，客户端用 `GET /api/sync/blobs/:blobId` 下载它们，一次四个，最小的优先。对其 blob 大小有限制的设备（如移动应用）会发送 `maxBlobContentSize`。它会保留此类 blob 但不带其内容。
*   使用 `contentAsText=1` 时，内容为有效 UTF-8 的 blob 会作为字符串出现，其记录有 `"contentEncoding": "utf8"`。其他内容以 Base64 出现。
*   `outstandingPullCount` 估计此应答之后剩余的实体变更数量。客户端将其显示为拉取的进度。
*   `reminderHolds` 列出同步服务器暂缓其提醒的笔记，直到更改它们的设备完成同步。更多信息，请参见<a class="reference-link" href="Synchronisation/Reminders%20in%20the%20sync%20protocol.md">同步协议中的提醒</a>。
*   `logMarkerId` 是一个随机值，出现在两个实例的日志中，用于配对它们的行。

<a class="reference-link" href="Synchronisation/Sync%20client%20code/Pulling%20changes%20from%20a%20sync%20server.md">从同步服务器拉取更改</a>以五种语言展示了拉取以及下一节的规则。

### 应用更改

Trilium 按以下规则应用每个拉取或推送的更改：

1.  与本地实体变更具有相同 `changeId` 的更改已被应用，会被跳过。
2.  未知表的更改会被跳过。
3.  接收设备自己保留的选项行会被拒绝。
4.  通知的四个表有自己的规则，如<a class="reference-link" href="Synchronisation/Notifications%20in%20the%20sync%20protocol.md">同步协议中的通知</a>所述。例如，已移除的通知永远不会回来，无论日期如何。
5.  提醒标签 `reminder:state` 和 `reminder:activated` 的两行按其值合并，如<a class="reference-link" href="Synchronisation/Reminders%20in%20the%20sync%20protocol.md">同步协议中的提醒</a>所述。
6.  对于其他所有更改，[较晚的更改获胜](#较晚的更改获胜)。
7.  行与其实体变更一起存储，位于发送它的设备的实例 ID 下。已擦除的行会被删除。

具有表没有的列的行会被跳过。不带内容的 blob 永远不会替换具有内容的本地 blob。

`note_reordering` 不是表。其实体变更记录笔记子项的新顺序：`entityId` 是父笔记，`entity` 将此笔记下未删除的分支的 ID 映射到它们的 `notePosition`。接收方将每个位置写入 `branches`，无论日期如何，并存储实体变更。其 `hash` 为 `N/A`，内容检查会忽略它。ETAPI 的 `POST /etapi/refresh-note-ordering/root` 写入了此更改：

```json
{
  "entityChange": {
    "id": 2297,
    "entityName": "note_reordering",
    "entityId": "root",
    "hash": "N/A",
    "isErased": 0,
    "changeId": "Dv6oipUVpdjY",
    "componentId": "etapi",
    "instanceId": "dPeBn5frfFd9",
    "isSynced": 1,
    "utcDateChanged": "2026-12-08 15:11:23.429Z"
  },
  "entity": {
    "root_CnyyoyMeStea": 10,
    "root_TAZ6yqUumC63": 20,
    "root_8XbsRek8b2Az": 30,
    "root__hidden": 999999999
  }
}
```

### 检查内容

同步服务器根据其实体变更的哈希，为每个表的每个扇区计算哈希，如<a class="reference-link" href="Synchronisation/Content%20hashing.md">内容哈希</a>所述。扇区将 `entityId` 以相同字符开头的实体变更分组。`GET /api/sync/check` 返回这些哈希，按表和扇区，以及服务器最新的实体变更：

```
{"entityHashes":{"blobs":{"0":"+zWz71bfKyjk5W2DzB45UW/oX9Q=","1":"CHuYdlIW5Npn+PwzGVl7hgsNbW8=",…},"notes":{…},…},"maxEntityChangeId":2287}
```

客户端计算相同的哈希并进行比较。它仅在已拉取和推送所有内容时才进行比较。<a class="reference-link" href="Synchronisation/Sync%20client%20code/Computing%20and%20comparing%20hashes.md">计算和比较哈希</a>以五种语言计算并比较它们。

对于每个不同的扇区，客户端和服务器首先检查它们的实体变更，服务器使用 `POST /api/sync/check-entity-changes`。然后双方再次将扇区的实体变更排队，服务器使用 `POST /api/sync/queue-sector/:entityName/:sector`，下一轮交换它们。在同一扇区第三次检查失败后，同步会因错误而停止。

### 完成一次运行

*   `POST /api/sync/finished` 将同步服务器的数据库标记为已初始化。这仅在新同步服务器的首次同步之后才重要。
*   `POST /api/sync/converged` 发送 `{"instanceId":"LzQZErIyao7D","lastSyncedPush":1685}`：客户端的推送到此位置为止已完成。同步服务器随后停止暂缓这些推送所更改笔记的提醒。

## 冲突解决

### 较晚的更改获胜

当设备收到它也更改过的行的更改时，它会比较两个实体变更的 `utcDateChanged`：

*   如果接收到的更改日期晚于本地日期或与之相等，则接收到的更改获胜。
*   日期晚于当前时间的接收更改视为当前时间，其实体变更以当前时间存储。
*   日期晚于当前时间的本地更改会失败，无论接收到的更改日期如何。
*   当本地更改获胜且不同时，设备会再次将其排队，以便其下一次推送将其发送到其他设备。

例如，在时钟显示 12:00 的设备上，日期为 11:59 的接收更改会替换日期为 12:05 的本地更改。

整行获胜。Trilium 不会合并同一行两次更改的值。

### 删除和擦除

删除笔记会将其行上的 `isDeleted` 设置为 `1`。这是与其他任何更改一样的更改，较晚的更改获胜。默认 7 天后（`eraseEntitiesAfterTimeInSeconds` 选项），Trilium 会擦除已删除的行：删除它们，并在其实体变更上将 `isErased` 设置为 `1`。其他设备在收到这些实体变更时会擦除相同的行。

Trilium 永远不会删除已擦除行的实体变更。更多信息，请参见<a class="reference-link" href="Synchronisation/Entity%20change%20tombstones.md">实体变更墓碑</a>。blob 是例外：每个设备在计算内容检查的哈希之前，会擦除其未使用的 blob 及其实体变更。

### 受保护笔记

受保护笔记的标题和内容以加密形式存储，其修订和附件也是如此。同步协议按存储原样发送行，因此这些值在传输时是加密的。笔记的其他列（如 `type` 和 `dateModified`）及其属性和分支不加密。设备只需要密码来打开受保护会话，而不需要同步。内容检查比较实体变更的哈希，这些哈希随更改一起传输，因此也不需要受保护会话。

## 通知

自同步协议版本 42 起，通知也会同步，涉及四个表：`notifications`、`notification_marks`、`notification_private_texts` 和 `notification_channel_records`。它们的规则与其他表不同。已移除的通知永远不会回来，无论日期如何，已移除通知的标记不会被存储。`notification_deliveries` 表不同步。同步客户端必须为这些表遵循的规则在<a class="reference-link" href="Synchronisation/Notifications%20in%20the%20sync%20protocol.md">同步协议中的通知</a>中。

## 提醒

提醒不会为同步协议添加表。每个实例自行发出提醒的通知。当设备应用相同的时区规则时，通知的副本具有相同的键，因此它们作为一行同步。应答是笔记的标签，同步按值合并其中两个标签。当同步不完整时，实例不会为其更改的笔记发出提醒。同步客户端必须为提醒遵循的规则在<a class="reference-link" href="Synchronisation/Reminders%20in%20the%20sync%20protocol.md">同步协议中的提醒</a>中。

## 同步状态

启动栏中的同步状态遵循后端在同步期间发送的消息：

| 状态 | 含义 |
| --- | --- |
| 进行中 | 推送或拉取正在运行。 |
| 已连接，所有更改已同步 | 上次同步已完成，设备已推送其所有更改。 |
| 已连接，有未完成的更改 | 上次同步已完成，但设备有尚未推送的更改。 |
| 连接失败 | 上次同步失败，无论设备是否有尚未推送的更改。 |
| 未知 | 自窗口打开以来尚未开始同步。 |

点击同步状态会启动同步。

## 性能

*   只有同步位置之后的实体变更会被传输。
*   同步服务器在拉取应答的估计大小超过 8 MiB 后停止添加记录，客户端一次最多推送 1,000 个实体变更。
*   在客户端应用拉取应答时，它已经请求下一个应答。
*   大于 32 KiB 的 blob 在运行结束后下载，一次四个。
*   服务器安装会压缩其应答，例如使用 Brotli。桌面应用的内置服务器不会。
*   同步服务器保留内容检查的哈希，直到下一次实体变更。
*   如果自上次通过的检查以来没有任何更改，运行会跳过内容检查。

要测量同步，请用<a class="reference-link" href="Synchronisation/Tracing%20a%20sync.md">跟踪同步</a>记录一次同步。

## 错误处理

### 网络错误

当无法访问同步服务器时，Trilium 会记录错误，将同步状态显示为失败，并在下一次运行时重试。每次失败的运行会在使用配置的代理和不使用它之间切换。

### 内容不匹配

当一个扇区在一次运行中经过三次检查后仍然不同时，同步会停止。Trilium 显示 toast _同步已停止_，日志会指明表和扇区。下一次运行会重试。

一次运行也会在 50 轮后停止，错误为“同步在 50 轮后未收敛”。

### 一致性检查

Trilium 还会检查其数据库的一致性，例如检查笔记缺失的分支。当同步不完整时，`syncIncomplete` 选项为 `true`，一致性检查会等到同步收敛。

## 同步配置

### 选项

同步设置是不同步的选项。它们位于_选项_ → _同步_中：

| 选项 | 描述 |
| --- | --- |
| `syncServerHost` | 同步服务器的地址。在不同步的设备（如同步服务器本身）上为空。 |
| `syncServerTimeout` | 请求的超时时间，以秒为单位。默认 120。 |
| `syncProxy` | 用于向同步服务器发送请求的代理。 |

`config.ini` 的 `[Sync]` 部分或其环境变量会覆盖这些选项，如用户指南中的[配置](https://docs.triliumnotes.org/user-guide/advanced-usage/configuration)所述。地址 `disabled` 会关闭同步，例如在同步的数据库副本上。

### 身份验证

设备只需要同步服务器的密码来进行设置，以获取文档密钥。之后，它在每次同步时用文档密钥登录。如果同步服务器有第二因素，设置还需要第二因素的代码。

## 同步 API 端点

同步路由位于 `packages/trilium-core/src/routes/api/sync.ts`，登录路由位于 `apps/server/src/routes/api/login.ts`。客户端在 `packages/trilium-core/src/services/sync.ts` 中运行同步，双方使用 `sync_update.ts` 应用更改。

| 路由 | 用途 |
| --- | --- |
| `GET /api/setup/status` | 服务器的同步版本，以及它是否有数据库。 |
| `GET /api/setup/sync-seed` | 文档密钥，用于密码。 |
| `POST /api/setup/sync-seed` | 文档密钥，发送到没有数据库的同步服务器。 |
| `POST /api/login/sync` | 登录。 |
| `PUT /api/sync/update` | 推送。 |
| `GET /api/sync/changed` | 拉取。 |
| `PUT /api/sync/blobs/:blobId` | 大 blob 的内容，在指明它的推送之前。 |
| `POST /api/sync/blob-sizes` | 延迟 blob 的大小，以便先下载最小的。 |
| `GET /api/sync/blobs/:blobId` | 延迟 blob 的内容。 |
| `POST /api/sync/finished` | 一轮的结束。 |
| `GET /api/sync/check` | 内容检查的哈希。 |
| `POST /api/sync/check-entity-changes` | 在扇区再次排队之前检查实体变更。 |
| `POST /api/sync/queue-sector/:entityName/:sector` | 再次排队的扇区实体变更。 |
| `POST /api/sync/converged` | 一次运行的结束。 |

在具有数据库的同步服务器上，这些路由需要同步登录的会话，设置路由和登录除外。

## WebSocket 更新

WebSocket 将后端与其自己的窗口连接。在每个事务（包括同步的事务）之后，后端在 `frontend-update` 消息中将其事务的实体变更发送到其窗口。在同步期间，它还会发送消息 `sync-pull-in-progress`、`sync-push-in-progress`、`sync-finished`、`sync-failed` 和 `sync-hash-check-failed`，同步状态会显示这些消息。

## 同步调度

### 自动同步

每个桌面应用、服务器安装和移动应用都按计时器运行同步：启动后 5 秒，然后每 60 秒。一次只能运行一个。在没有同步服务器的设备（如同步服务器本身）上，运行不会做任何事情。

### 手动同步

*   点击启动栏中的同步状态会启动同步。
*   在_选项_ → _高级_中，_同步_卡片有两个按钮：
    *   _强制同步_将两个同步位置都设置为 0，并启动同步。设备随后会再次拉取和推送每个实体变更。
    *   _填充更改_会为所有行再次写入实体变更。其他设备随后会再次拉取它们。已擦除行的实体变更保持原样。

## 故障排除

*   **同步版本不匹配：** 登录失败，提示“同步版本不匹配”。在所有设备上运行相同版本的 Trilium。
*   **时钟相差太远：** 当设备与同步服务器的时钟相差超过 5 分钟时，登录失败。校正设备的时钟。
*   **与自身同步：** 同步停止，提示“同步服务器具有实例 ID …，这也是本地 ID”。同步服务器的地址指向设备本身。
*   **同步已停止：** 某个扇区与同步服务器持续不同。日志会指明表和扇区。_选项_ → _高级_中的_填充更改_和_强制同步_会再次发送实体变更。

## 安全注意事项

### 传输中的数据

受保护笔记的标题和内容在传输时是加密的。其他笔记、受保护笔记的属性和分支以及数据库的其余部分按存储原样传输。因此，建议通过 HTTPS 访问同步服务器。更多信息，请参见用户指南中的 [HTTPS (TLS)](https://docs.triliumnotes.org/user-guide/setup/server/https)。

### 身份验证

*   登录证明客户端拥有文档密钥，而不发送它。时间戳将记录的登录的使用限制在 5 分钟内。
*   拥有文档密钥的程序无需密码即可登录同步服务器。数据库的每个副本都有此密钥，因此 `document.db` 的副本必须与密码一样保密。
*   登录路由会限制其请求的速率。

### 每个同步服务器一个文档

同步服务器持有一个文档。设备只能使用此文档的文档密钥登录，该密钥在设置期间获得。