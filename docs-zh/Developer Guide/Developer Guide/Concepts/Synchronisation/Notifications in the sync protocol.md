# 同步协议中的通知

自同步协议版本 42 起,Trilium 会在设备之间同步通知。四张通知表作为实体变更随笔记一起传输。同步客户端在每次拉取时接收它们的变更,并推送自己所做的变更。

这些变更遵循各自的规则。已移除的通知永远不会回来,即使之后另一台设备上发生了变更。较新的事件不会改变通知:新行会替换它。这些行也可能以任意顺序到达。如果客户端只应用笔记的日期规则,就可能保留用户在另一台设备上已移除的通知。

代码示例以 TypeScript、Kotlin、Swift、Rust 和 Python 实现这些规则,每种语言一个标签页。同步客户端的其余部分(例如登录和拉取)见 <a class="reference-link" href="Sync%20client%20code.md">同步客户端代码</a>。这些表、它们的键和哈希在 <a class="reference-link" href="../../Interoperability/Interacting%20with%20notifications%20at%20the%20database%20level.md">在数据库层面与通知交互</a> 中描述。

> [!TIP]
> 本页面向与 Trilium 同步的程序。仅引发或读取通知的程序不需要同步协议,因为同步协议会把整个文档交给客户端。对于这类程序,建议使用 ETAPI,即 Trilium 的 REST API。更多信息请参阅用户指南中的 [通过 ETAPI 使用通知](https://docs.triliumnotes.org/user-guide/advanced-usage/etapi/notifications)。

## 表

| 表 | 其实体变更的 `entityId` | 移除 |
| --- | --- | --- |
| `notifications` | `notificationId`,即代的键 | `isErased` 设为 `1` 的实体变更 |
| `notification_marks` | `markId` | 随其代一起删除,没有实体变更 |
| `notification_private_texts` | `notificationId` | 随其代一起删除,没有实体变更 |
| `notification_channel_records` | `recordId` | 无:记录永远不会被移除 |

同步协议版本 42 添加了这些表。其他版本的客户端无法登录:它会收到 `400`,并附带以下消息:

```
Non-matching sync versions, local is version 42, remote is 41. It is recommended to run same version of Trilium on both sides of sync.
```

`notification_deliveries` 表不同步。它只存在于每台设备本地。

运行内容检查的同步客户端必须存储这四张表,即使它不显示通知。否则,其扇区的哈希会与同步服务器的哈希不同。示例程序使用 Trilium 的列创建它们,并在 `TABLES` 中列出这些列:

=== "TypeScript"

    ```typescript
    /** The tables that the program stores, with their columns. The first column is the key. */
    const TABLES: Record<string, string[]> = {
        notifications: [
            "notificationId", "id", "raisedAt", "tag", "noteId", "category", "type",
            "attentionLevel", "isSensitive", "producer", "content", "utcDateCreated",
            "utcDateModified"
        ],
        notification_marks: ["markId", "notificationId", "kind", "utcDateCreated"],
        notification_private_texts: ["notificationId", "content", "utcDateCreated", "utcDateModified"],
        notification_channel_records: [
            "recordId", "channelId", "kind", "content", "utcDateCreated", "utcDateModified"
        ]
    };

    /** The tables of the notifications, and a short copy of the notes. */
    const NOTIFICATION_SCHEMA = `
    CREATE TABLE IF NOT EXISTS notifications (
        notificationId TEXT NOT NULL PRIMARY KEY, id TEXT NOT NULL, raisedAt TEXT NOT NULL,
        tag TEXT, noteId TEXT, category TEXT NOT NULL, type TEXT NOT NULL,
        attentionLevel TEXT NOT NULL, isSensitive INT NOT NULL, producer TEXT NOT NULL,
        content TEXT NOT NULL, utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notification_marks (
        markId TEXT NOT NULL PRIMARY KEY, notificationId TEXT NOT NULL, kind TEXT NOT NULL,
        utcDateCreated TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notification_private_texts (
        notificationId TEXT NOT NULL PRIMARY KEY, content TEXT NOT NULL,
        utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notification_channel_records (
        recordId TEXT NOT NULL PRIMARY KEY, channelId TEXT NOT NULL, kind TEXT NOT NULL,
        content TEXT NOT NULL, utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notes (
        noteId TEXT NOT NULL PRIMARY KEY, title TEXT NOT NULL, isProtected INT NOT NULL,
        isDeleted INT NOT NULL);
    `;
    ```

=== "Kotlin"

    ```kotlin
    /** The tables that the program stores, with their columns. The first column is the key. */
    val TABLES = mapOf(
        "notifications" to listOf(
            "notificationId", "id", "raisedAt", "tag", "noteId", "category", "type",
            "attentionLevel", "isSensitive", "producer", "content", "utcDateCreated",
            "utcDateModified"
        ),
        "notification_marks" to listOf("markId", "notificationId", "kind", "utcDateCreated"),
        "notification_private_texts" to listOf(
            "notificationId", "content", "utcDateCreated", "utcDateModified"
        ),
        "notification_channel_records" to listOf(
            "recordId", "channelId", "kind", "content", "utcDateCreated", "utcDateModified"
        )
    )

    /** The tables of the notifications, and a short copy of the notes. */
    val NOTIFICATION_SCHEMA = listOf(
        """CREATE TABLE IF NOT EXISTS notifications (
            notificationId TEXT NOT NULL PRIMARY KEY, id TEXT NOT NULL, raisedAt TEXT NOT NULL,
            tag TEXT, noteId TEXT, category TEXT NOT NULL, type TEXT NOT NULL,
            attentionLevel TEXT NOT NULL, isSensitive INT NOT NULL, producer TEXT NOT NULL,
            content TEXT NOT NULL, utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL)""",
        """CREATE TABLE IF NOT EXISTS notification_marks (
            markId TEXT NOT NULL PRIMARY KEY, notificationId TEXT NOT NULL, kind TEXT NOT NULL,
            utcDateCreated TEXT NOT NULL)""",
        """CREATE TABLE IF NOT EXISTS notification_private_texts (
            notificationId TEXT NOT NULL PRIMARY KEY, content TEXT NOT NULL,
            utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL)""",
        """CREATE TABLE IF NOT EXISTS notification_channel_records (
            recordId TEXT NOT NULL PRIMARY KEY, channelId TEXT NOT NULL, kind TEXT NOT NULL,
            content TEXT NOT NULL, utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL)""",
        """CREATE TABLE IF NOT EXISTS notes (
            noteId TEXT NOT NULL PRIMARY KEY, title TEXT NOT NULL, isProtected INT NOT NULL,
            isDeleted INT NOT NULL)"""
    )
    ```

=== "Swift"

    ```swift
    /// The tables that the program stores, with their columns. The first column is the key.
    let TABLES = [
        "notifications": [
            "notificationId", "id", "raisedAt", "tag", "noteId", "category", "type",
            "attentionLevel", "isSensitive", "producer", "content", "utcDateCreated",
            "utcDateModified"
        ],
        "notification_marks": ["markId", "notificationId", "kind", "utcDateCreated"],
        "notification_private_texts": [
            "notificationId", "content", "utcDateCreated", "utcDateModified"
        ],
        "notification_channel_records": [
            "recordId", "channelId", "kind", "content", "utcDateCreated", "utcDateModified"
        ]
    ]
    let TABLE_NAMES = [
        "notifications", "notification_marks", "notification_private_texts",
        "notification_channel_records"
    ]

    /// The tables of the notifications, and a short copy of the notes.
    let NOTIFICATION_SCHEMA = """
        CREATE TABLE IF NOT EXISTS notifications (
            notificationId TEXT NOT NULL PRIMARY KEY, id TEXT NOT NULL, raisedAt TEXT NOT NULL,
            tag TEXT, noteId TEXT, category TEXT NOT NULL, type TEXT NOT NULL,
            attentionLevel TEXT NOT NULL, isSensitive INT NOT NULL, producer TEXT NOT NULL,
            content TEXT NOT NULL, utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
        CREATE TABLE IF NOT EXISTS notification_marks (
            markId TEXT NOT NULL PRIMARY KEY, notificationId TEXT NOT NULL, kind TEXT NOT NULL,
            utcDateCreated TEXT NOT NULL);
        CREATE TABLE IF NOT EXISTS notification_private_texts (
            notificationId TEXT NOT NULL PRIMARY KEY, content TEXT NOT NULL,
            utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
        CREATE TABLE IF NOT EXISTS notification_channel_records (
            recordId TEXT NOT NULL PRIMARY KEY, channelId TEXT NOT NULL, kind TEXT NOT NULL,
            content TEXT NOT NULL, utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
        CREATE TABLE IF NOT EXISTS notes (
            noteId TEXT NOT NULL PRIMARY KEY, title TEXT NOT NULL, isProtected INT NOT NULL,
            isDeleted INT NOT NULL);
        """
    ```

=== "Rust"

    ```rust
    /// The tables that the program stores, with their columns. The first column is the key.
    const TABLES: [(&str, &[&str]); 4] = [
        ("notifications", &[
            "notificationId", "id", "raisedAt", "tag", "noteId", "category", "type",
            "attentionLevel", "isSensitive", "producer", "content", "utcDateCreated",
            "utcDateModified",
        ]),
        ("notification_marks", &["markId", "notificationId", "kind", "utcDateCreated"]),
        ("notification_private_texts", &[
            "notificationId", "content", "utcDateCreated", "utcDateModified",
        ]),
        ("notification_channel_records", &[
            "recordId", "channelId", "kind", "content", "utcDateCreated", "utcDateModified",
        ]),
    ];

    /// The tables of the notifications, and a short copy of the notes.
    const NOTIFICATION_SCHEMA: &str = "
    CREATE TABLE IF NOT EXISTS notifications (
        notificationId TEXT NOT NULL PRIMARY KEY, id TEXT NOT NULL, raisedAt TEXT NOT NULL,
        tag TEXT, noteId TEXT, category TEXT NOT NULL, type TEXT NOT NULL,
        attentionLevel TEXT NOT NULL, isSensitive INT NOT NULL, producer TEXT NOT NULL,
        content TEXT NOT NULL, utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notification_marks (
        markId TEXT NOT NULL PRIMARY KEY, notificationId TEXT NOT NULL, kind TEXT NOT NULL,
        utcDateCreated TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notification_private_texts (
        notificationId TEXT NOT NULL PRIMARY KEY, content TEXT NOT NULL,
        utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notification_channel_records (
        recordId TEXT NOT NULL PRIMARY KEY, channelId TEXT NOT NULL, kind TEXT NOT NULL,
        content TEXT NOT NULL, utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notes (
        noteId TEXT NOT NULL PRIMARY KEY, title TEXT NOT NULL, isProtected INT NOT NULL,
        isDeleted INT NOT NULL);
    ";
    ```

=== "Python"

    ```python
    # The tables that the program stores, with their columns. The first column is the key.
    TABLES = {
        "notifications": [
            "notificationId", "id", "raisedAt", "tag", "noteId", "category", "type",
            "attentionLevel", "isSensitive", "producer", "content", "utcDateCreated",
            "utcDateModified"
        ],
        "notification_marks": ["markId", "notificationId", "kind", "utcDateCreated"],
        "notification_private_texts": [
            "notificationId", "content", "utcDateCreated", "utcDateModified"
        ],
        "notification_channel_records": [
            "recordId", "channelId", "kind", "content", "utcDateCreated", "utcDateModified"
        ]
    }

    # The tables of the notifications, and a short copy of the notes.
    NOTIFICATION_SCHEMA = """
    CREATE TABLE IF NOT EXISTS notifications (
        notificationId TEXT NOT NULL PRIMARY KEY, id TEXT NOT NULL, raisedAt TEXT NOT NULL,
        tag TEXT, noteId TEXT, category TEXT NOT NULL, type TEXT NOT NULL,
        attentionLevel TEXT NOT NULL, isSensitive INT NOT NULL, producer TEXT NOT NULL,
        content TEXT NOT NULL, utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notification_marks (
        markId TEXT NOT NULL PRIMARY KEY, notificationId TEXT NOT NULL, kind TEXT NOT NULL,
        utcDateCreated TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notification_private_texts (
        notificationId TEXT NOT NULL PRIMARY KEY, content TEXT NOT NULL,
        utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notification_channel_records (
        recordId TEXT NOT NULL PRIMARY KEY, channelId TEXT NOT NULL, kind TEXT NOT NULL,
        content TEXT NOT NULL, utcDateCreated TEXT NOT NULL, utcDateModified TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS notes (
        noteId TEXT NOT NULL PRIMARY KEY, title TEXT NOT NULL, isProtected INT NOT NULL,
        isDeleted INT NOT NULL);
    """
    ```

*   `TABLES` 中每张表的第一列是键。存储拉取行和生成推送记录的函数从 `TABLES` 读取列。
*   `notes` 表是笔记的简短副本,在 [客户端从其他表保留的内容](#what-a-client-keeps-from-other-tables) 中描述。

## 记录

拉取和推送把每个变更作为一条记录传输:其 `entityChange` 中的实体变更,以及其 `entity` 中的行。下面是一条通知,即客户端从同步服务器拉取到的样子:

```json
{
  "entityChange": {
    "id": 2288,
    "entityName": "notifications",
    "entityId": "YvyXuAX8TzMM0mx4hxbk0",
    "hash": "K6pB9wrhxd",
    "isErased": 0,
    "changeId": "q2LfX7kT9vNa",
    "componentId": "NA",
    "instanceId": "Hm4sPq8ZtR2c",
    "isSynced": 1,
    "utcDateChanged": "2026-12-01 09:30:00.000Z"
  },
  "entity": {
    "notificationId": "YvyXuAX8TzMM0mx4hxbk0",
    "id": "myapp:backup",
    "raisedAt": "2026-12-01 09:30:00.000Z",
    "tag": null,
    "noteId": null,
    "category": "general",
    "type": "standard",
    "attentionLevel": "high",
    "isSensitive": 0,
    "producer": "myapp",
    "content": "{\"v\":1,\"title\":\"The backup failed\",\"description\":\"The disk is full.\",\"icon\":\"bx bx-hdd\"}",
    "utcDateCreated": "2026-12-01 09:30:00.000Z",
    "utcDateModified": "2026-12-01 09:30:00.000Z"
  }
}
```

*   `entity` 包含该表的所有列,且不含其他列。`isSensitive` 是数字 `0` 或 `1`,与表中一致,`NULL` 列为 `null`。
*   移除没有 `entity`。
*   `id`、`changeId` 和 `instanceId` 在每个服务器和每次运行中都不同。在同步服务器上,推送的变更会获得新的 `id`。
*   Swift 示例按字母顺序写入 `content` 的字段,因此它的行有另一个 `content`,以及另一个哈希。
*   关于键和哈希,请参阅 [键如何计算](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#how-the-key-is-computed) 和 [哈希如何计算](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#how-the-hash-is-computed)。私有文本的哈希由 `notificationId` 和 `content` 计算,通道记录的哈希由 `recordId`、`channelId`、`kind` 和 `content` 计算。

## 登录

登录时,同步客户端发送 `pullCursor`,即其上次拉取的位置。高于同步服务器最新实体变更的位置,意味着其数据目录被恢复、移动或回滚。服务器随后暂停向 [通知通道](https://docs.triliumnotes.org/user-guide/concepts/notifications/channels) 转发通知。它会引发通知 _通知转发已暂停_,并在用户在通知设置中确认之前不转发任何内容。

*   服务器仅在其转发启动后才检查游标。转发在服务器加载数据后启动。
*   用户确认后,不超过已确认游标的游标在 48 小时内不会触发暂停。
*   不发送 `pullCursor` 的客户端无法触发此检查。建议发送它,正如 <a class="reference-link" href="Sync%20client%20code/Logging%20in%20to%20a%20sync%20server.md">登录同步服务器</a> 中的 `logIn()` 所做的那样。
*   同步服务器在应答登录之前引发此通知,因此其实体变更不高于 `maxEntityChangeId`。Trilium 自己的客户端会把其上次拉取的位置降低到 `maxEntityChangeId`,示例程序也是如此,因此两者都不会拉取此通知。内容检查随后会发现其扇区不同,Trilium 的客户端会再次排队该扇区。下一轮会交换该通知。示例程序不排队扇区,因此它在每次同步时都会报告此扇区。

## 应用变更

Trilium 按以下规则、按此顺序应用这四张表的每个变更。客户端必须以相同方式应用它们,以便每台设备保留相同的行:

1.  客户端已应用的变更会被跳过:它与本地实体变更具有相同的 `changeId`。
2.  对标记、私有文本或通道记录的移除会被拒绝。只有代可以被移除。
3.  对于代,移除胜过任何其他变更,无论日期如何。
4.  已移除的代的标记或私有文本不会被存储。
5.  对于任何其他变更,较晚的 `utcDateChanged` 获胜。
6.  行及其实体变更存储在同步服务器的实例 ID 下。

<a class="reference-link" href="Sync%20client%20code/Pulling%20changes%20from%20a%20sync%20server.md">从同步服务器拉取变更</a> 中的 `applyChange()` 应用规则 1、5 和 6,与所有表一样。在规则 1 和 5 之间,它调用 `applyNotificationRules()`,后者应用规则 2 到 4:

=== "TypeScript"

    ```typescript
    /**
     * Applies the rules that the notification tables have before the date rule. Returns what it did,
     * or null when the date rule decides.
     */
    function applyNotificationRules(connection: DatabaseSync, record: ChangeRecord,
                                    localChange: EntityChange | null, session: Session,
                                    now: string): string | null {
        const change = record.entityChange;
        if (change.isErased === 1 && change.entityName !== "notifications") {
            return `Skipped the removal of a row of ${change.entityName}: ${change.entityId}`;
        }

        if (change.entityName === "notifications" && localChange !== null) {
            if (localChange.isErased === 1 && change.isErased === 0) {
                requeueChange(connection, localChange);
                return `Kept the local removal: ${change.entityId}`;
            }
            if (change.isErased === 1 && localChange.isErased === 0) {
                const what = describeChange(connection, record);
                eraseRow(connection, change.entityName, change.entityId);
                storeEntityChange(connection, change, session, now);
                return `Received ${what}`;
            }
        }
        if (change.entityName === "notification_marks"
            || change.entityName === "notification_private_texts") {
            if (isRemoved(connection, change.entityId.substring(0, 21))) {
                return `Dropped a change of a removed notification: ${change.entityId}`;
            }
        }
        return null;
    }

    /** Whether a generation was removed in the local database. */
    function isRemoved(connection: DatabaseSync, key: string): boolean {
        const change = getEntityChange(connection, "notifications", key);
        return change !== null && change.isErased === 1;
    }
    ```

=== "Kotlin"

    ```kotlin
    /**
     * Applies the rules that the notification tables have before the date rule. Returns what it did,
     * or null when the date rule decides.
     */
    fun applyNotificationRules(connection: Connection, change: EntityChange, row: JsonObject?,
                               localChange: EntityChange?, session: Session, now: String): String? {
        if (change.isErased == 1 && change.entityName != "notifications") {
            return "Skipped the removal of a row of ${change.entityName}: ${change.entityId}"
        }

        if (change.entityName == "notifications" && localChange != null) {
            if (localChange.isErased == 1 && change.isErased == 0) {
                requeueChange(connection, localChange)
                return "Kept the local removal: ${change.entityId}"
            }
            if (change.isErased == 1 && localChange.isErased == 0) {
                val what = describeChange(connection, change, row)
                eraseRow(connection, change.entityName, change.entityId)
                storeEntityChange(connection, change, session, now)
                return "Received $what"
            }
        }
        if (change.entityName == "notification_marks"
            || change.entityName == "notification_private_texts") {
            if (isRemoved(connection, change.entityId.substring(0, 21))) {
                return "Dropped a change of a removed notification: ${change.entityId}"
            }
        }
        return null
    }

    /** Whether a generation was removed in the local database. */
    fun isRemoved(connection: Connection, key: String): Boolean {
        val change = getEntityChange(connection, "notifications", key)
        return change != null && change.isErased == 1
    }
    ```

=== "Swift"

    ```swift
    /// Applies the rules that the notification tables have before the date rule. Returns what it
    /// did, or nil when the date rule decides.
    func applyNotificationRules(_ connection: Connection, _ change: Row, _ row: Row?,
                                _ localChange: Row?, _ session: Session, _ now: String) -> String? {
        let table = change["entityName"] as? String ?? ""
        let key = change["entityId"] as? String ?? ""
        let isErased = change["isErased"] as? Int ?? 0
        if isErased == 1 && table != "notifications" {
            return "Skipped the removal of a row of " + table + ": " + key
        }

        if let local = localChange, table == "notifications" {
            let isLocallyErased = local["isErased"] as? Int ?? 0
            if isLocallyErased == 1 && isErased == 0 {
                requeueChange(connection, local)
                return "Kept the local removal: " + key
            }
            if isErased == 1 && isLocallyErased == 0 {
                let what = describeChange(connection, change, row)
                eraseRow(connection, table, key)
                storeEntityChange(connection, change, session, now)
                return "Received " + what
            }
        }
        if table == "notification_marks" || table == "notification_private_texts" {
            if isRemoved(connection, String(key.prefix(21))) {
                return "Dropped a change of a removed notification: " + key
            }
        }
        return nil
    }

    /// Whether a generation was removed in the local database.
    func isRemoved(_ connection: Connection, _ key: String) -> Bool {
        let change = getEntityChange(connection, "notifications", key)
        return change?["isErased"] as? Int == 1
    }
    ```

=== "Rust"

    ```rust
    /// Applies the rules that the notification tables have before the date rule. Returns what it
    /// did, or None when the date rule decides.
    fn apply_notification_rules(connection: &Connection, change: &Row, row: Option<&Row>,
                                local_change: Option<&Row>, session: &Session,
                                now: &str) -> Result<Option<String>> {
        let table = text(change, "entityName");
        let key = text(change, "entityId");
        let is_erased = number(change, "isErased");
        if is_erased == 1 && table != "notifications" {
            return Ok(Some(format!("Skipped the removal of a row of {}: {}", table, key)));
        }

        if let Some(local_change) = local_change {
            if table == "notifications" {
                let is_locally_erased = number(local_change, "isErased");
                if is_locally_erased == 1 && is_erased == 0 {
                    requeue_change(connection, local_change)?;
                    return Ok(Some(format!("Kept the local removal: {}", key)));
                }
                if is_erased == 1 && is_locally_erased == 0 {
                    let what = describe_change(connection, change, row)?;
                    erase_row(connection, &table, &key)?;
                    store_entity_change(connection, change, session, now)?;
                    return Ok(Some(format!("Received {}", what)));
                }
            }
        }
        if table == "notification_marks" || table == "notification_private_texts" {
            if is_removed(connection, &key[..21])? {
                return Ok(Some(format!("Dropped a change of a removed notification: {}", key)));
            }
        }
        Ok(None)
    }

    /// Whether a generation was removed in the local database.
    fn is_removed(connection: &Connection, key: &str) -> Result<bool> {
        let change = get_entity_change(connection, "notifications", key)?;
        match change {
            Some(change) => Ok(number(&change, "isErased") == 1),
            None => Ok(false),
        }
    }
    ```

=== "Python"

    ```python
    def apply_notification_rules(connection, record, local_change, session, now):
        """Applies the rules that the notification tables have before the date rule.

        Returns what it did, or None when the date rule decides.
        """
        change = record["entityChange"]
        if change["isErased"] == 1 and change["entityName"] != "notifications":
            return f"Skipped the removal of a row of {change['entityName']}: {change['entityId']}"

        if change["entityName"] == "notifications" and local_change is not None:
            if local_change["isErased"] == 1 and change["isErased"] == 0:
                requeue_change(connection, local_change)
                return f"Kept the local removal: {change['entityId']}"
            if change["isErased"] == 1 and local_change["isErased"] == 0:
                what = describe_change(connection, record)
                erase_row(connection, change["entityName"], change["entityId"])
                store_entity_change(connection, change, session, now)
                return f"Received {what}"
        if change["entityName"] in ["notification_marks", "notification_private_texts"]:
            if is_removed(connection, change["entityId"][:21]):
                return f"Dropped a change of a removed notification: {change['entityId']}"
        return None

    def is_removed(connection, key):
        """Whether a generation was removed in the local database."""
        change = get_entity_change(connection, "notifications", key)
        return change is not None and change["isErased"] == 1
    ```

*   `applyNotificationRules()` 返回 `sync` 命令打印的行,或在日期规则适用时返回 `null`。
*   对于标记和私有文本,`entityId` 的前 21 个字符是代的键。
*   `isRemoved()` 读取代的实体变更,该变更在移除后仍然保留。
*   Trilium 还会检查它收到的这四张表的每个变更,如 [同步服务器拒绝的内容](#what-the-sync-server-refuses) 所述。规则 2 是示例程序中唯一的检查,因为同步服务器在写入或接收行时已检查过它们。

### 移除获胜

当客户端拉取已存储的代的移除时,它会删除该代,无论日期如何。它还会删除该代的标记和私有文本及其实体变更。`eraseRow()` 删除已擦除的行,对于代会调用 `deleteNotificationParts()`:

=== "TypeScript"

    ```typescript
    /** Deletes the marks and the private text of a generation, with their entity changes. */
    function deleteNotificationParts(connection: DatabaseSync, key: string): void {
        for (const letter of ["s", "r", "x"]) {
            connection.prepare("DELETE FROM notification_marks WHERE markId = ?").run(key + letter);
            connection.prepare(
                "DELETE FROM entity_changes WHERE entityName = 'notification_marks'"
                + " AND entityId = ?").run(key + letter);
        }
        connection.prepare("DELETE FROM notification_private_texts WHERE notificationId = ?")
            .run(key);
        connection.prepare(
            "DELETE FROM entity_changes WHERE entityName = 'notification_private_texts'"
            + " AND entityId = ?").run(key);
    }
    ```

=== "Kotlin"

    ```kotlin
    /** Deletes the marks and the private text of a generation, with their entity changes. */
    fun deleteNotificationParts(connection: Connection, key: String) {
        for (letter in listOf("s", "r", "x")) {
            execute(connection, "DELETE FROM notification_marks WHERE markId = ?",
                listOf(key + letter))
            execute(connection,
                "DELETE FROM entity_changes WHERE entityName = 'notification_marks'" +
                    " AND entityId = ?", listOf(key + letter))
        }
        execute(connection, "DELETE FROM notification_private_texts WHERE notificationId = ?",
            listOf(key))
        execute(connection,
            "DELETE FROM entity_changes WHERE entityName = 'notification_private_texts'" +
                " AND entityId = ?", listOf(key))
    }
    ```

=== "Swift"

    ```swift
    /// Deletes the marks and the private text of a generation, with their entity changes.
    func deleteNotificationParts(_ connection: Connection, _ key: String) {
        for letter in ["s", "r", "x"] {
            execute(connection, "DELETE FROM notification_marks WHERE markId = ?", [key + letter])
            execute(connection,
                "DELETE FROM entity_changes WHERE entityName = 'notification_marks'"
                + " AND entityId = ?", [key + letter])
        }
        execute(connection, "DELETE FROM notification_private_texts WHERE notificationId = ?",
            [key])
        execute(connection,
            "DELETE FROM entity_changes WHERE entityName = 'notification_private_texts'"
            + " AND entityId = ?", [key])
    }
    ```

=== "Rust"

    ```rust
    /// Deletes the marks and the private text of a generation, with their entity changes.
    fn delete_notification_parts(connection: &Connection, key: &str) -> Result<()> {
        for letter in ["s", "r", "x"] {
            let mark_id = key.to_string() + letter;
            connection.execute("DELETE FROM notification_marks WHERE markId = ?", params![mark_id])?;
            connection.execute(
                "DELETE FROM entity_changes WHERE entityName = 'notification_marks'
                 AND entityId = ?", params![mark_id])?;
        }
        connection.execute("DELETE FROM notification_private_texts WHERE notificationId = ?",
                           params![key])?;
        connection.execute(
            "DELETE FROM entity_changes WHERE entityName = 'notification_private_texts'
             AND entityId = ?", params![key])?;
        Ok(())
    }
    ```

=== "Python"

    ```python
    def delete_notification_parts(connection, key):
        """Deletes the marks and the private text of a generation, with their entity changes."""
        for letter in ["s", "r", "x"]:
            connection.execute("DELETE FROM notification_marks WHERE markId = ?", [key + letter])
            connection.execute(
                "DELETE FROM entity_changes WHERE entityName = 'notification_marks'"
                " AND entityId = ?", [key + letter])
        connection.execute("DELETE FROM notification_private_texts WHERE notificationId = ?", [key])
        connection.execute(
            "DELETE FROM entity_changes WHERE entityName = 'notification_private_texts'"
            " AND entityId = ?", [key])
    ```

然后客户端存储移除的实体变更。每台设备删除相同的实体变更,因此内容检查仍然匹配。

当客户端拉取已移除的代的行时,它会保留移除。它用 `requeueChange()` 以新的变更 ID 再次记录移除。其下一次推送随后会把移除发送给仍持有该行的设备。

Trilium 永远不会删除移除的实体变更,客户端也绝不能删除。更多信息请参阅 <a class="reference-link" href="Entity%20change%20tombstones.md">实体变更墓碑</a>。

### 乱序到达的行

*   标记或私有文本可能在其代之前到达。例如,当设备在标记之后重写代时,代会获得比标记更新的实体变更。客户端存储该标记,而代会在同一次拉取或之后的拉取中到达。
*   较旧的代可能在较新的代之后到达,例如来自离线设备。客户端会存储它,但只显示每个 ID 的 [最新代](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#finding-the-current-generations)。Trilium 会在其清理过程中移除较旧的代,客户端会在之后的同步中拉取此移除。
*   日期晚于当前时间一小时以上的代,在其时间距当前不足一小时之前不会显示。例如,日期为 14:00 的代可以从 13:00 起出现。

### 客户端从其他表保留的内容

从其他表的变更中,示例程序保留两样东西:

=== "TypeScript"

    ```typescript
    /** Keeps the categories that the user disabled, from the option that synchronizes them. */
    function keepOption(connection: DatabaseSync, record: ChangeRecord): void {
        const row = record.entity;
        if (row !== undefined && row.name === "notificationDisabledCategories") {
            setSetting(connection, "disabledCategories", row.value as string);
        }
    }

    /** Keeps the columns of a note that the program needs for the notifications about it. */
    function keepNote(connection: DatabaseSync, record: ChangeRecord): void {
        const row = record.entity;
        if (record.entityChange.isErased === 1 || row === undefined) {
            connection.prepare("DELETE FROM notes WHERE noteId = ?")
                .run(record.entityChange.entityId);
            return;
        }
        connection.prepare(
            "INSERT OR REPLACE INTO notes (noteId, title, isProtected, isDeleted)"
            + " VALUES (?, ?, ?, ?)")
            .run(row.noteId as string, row.title as string, row.isProtected as number,
                 row.isDeleted as number);
    }

    /** Keeps what the program needs from the changes of other tables. */
    function keepOtherChange(connection: DatabaseSync, record: ChangeRecord): void {
        if (record.entityChange.entityName === "options") {
            keepOption(connection, record);
        } else if (record.entityChange.entityName === "notes") {
            keepNote(connection, record);
        }
    }
    ```

=== "Kotlin"

    ```kotlin
    /** Keeps the categories that the user disabled, from the option that synchronizes them. */
    fun keepOption(connection: Connection, row: JsonObject?) {
        if (row != null && row["name"]?.jsonPrimitive?.content == "notificationDisabledCategories") {
            setSetting(connection, "disabledCategories", row.getValue("value").jsonPrimitive.content)
        }
    }

    /** Keeps the columns of a note that the program needs for the notifications about it. */
    fun keepNote(connection: Connection, change: EntityChange, row: JsonObject?) {
        if (change.isErased == 1 || row == null) {
            execute(connection, "DELETE FROM notes WHERE noteId = ?", listOf(change.entityId))
            return
        }
        execute(connection,
            "INSERT OR REPLACE INTO notes (noteId, title, isProtected, isDeleted)" +
                " VALUES (?, ?, ?, ?)",
            listOf(toSqlValue(row["noteId"]), toSqlValue(row["title"]),
                toSqlValue(row["isProtected"]), toSqlValue(row["isDeleted"])))
    }

    /** Keeps what the program needs from the changes of other tables. */
    fun keepOtherChange(connection: Connection, change: EntityChange, row: JsonObject?) {
        if (change.entityName == "options") {
            keepOption(connection, row)
        } else if (change.entityName == "notes") {
            keepNote(connection, change, row)
        }
    }
    ```

=== "Swift"

    ```swift
    /// Keeps the categories that the user disabled, from the option that synchronizes them.
    func keepOption(_ connection: Connection, _ row: Row?) {
        if let found = row, found["name"] as? String == "notificationDisabledCategories" {
            setSetting(connection, "disabledCategories", found["value"] as? String ?? "[]")
        }
    }

    /// Keeps the columns of a note that the program needs for the notifications about it.
    func keepNote(_ connection: Connection, _ change: Row, _ row: Row?) {
        guard let found = row, change["isErased"] as? Int == 0 else {
            execute(connection, "DELETE FROM notes WHERE noteId = ?", [change["entityId"]])
            return
        }
        execute(connection,
            "INSERT OR REPLACE INTO notes (noteId, title, isProtected, isDeleted)"
            + " VALUES (?, ?, ?, ?)",
            [found["noteId"], found["title"], found["isProtected"], found["isDeleted"]])
    }

    /// Keeps what the program needs from the changes of other tables.
    func keepOtherChange(_ connection: Connection, _ change: Row, _ row: Row?) {
        let table = change["entityName"] as? String ?? ""
        if table == "options" {
            keepOption(connection, row)
        } else if table == "notes" {
            keepNote(connection, change, row)
        }
    }
    ```

=== "Rust"

    ```rust
    /// Keeps the categories that the user disabled, from the option that synchronizes them.
    fn keep_option(connection: &Connection, row: Option<&Row>) -> Result<()> {
        if let Some(row) = row {
            if text(row, "name") == "notificationDisabledCategories" {
                set_setting(connection, "disabledCategories", &text(row, "value"))?;
            }
        }
        Ok(())
    }

    /// Keeps the columns of a note that the program needs for the notifications about it.
    fn keep_note(connection: &Connection, change: &Row, row: Option<&Row>) -> Result<()> {
        let row = match row {
            Some(row) if number(change, "isErased") == 0 => row,
            _ => {
                connection.execute("DELETE FROM notes WHERE noteId = ?",
                                   params![text(change, "entityId")])?;
                return Ok(());
            }
        };
        connection.execute(
            "INSERT OR REPLACE INTO notes (noteId, title, isProtected, isDeleted)
             VALUES (?, ?, ?, ?)",
            params![text(row, "noteId"), text(row, "title"), number(row, "isProtected"),
                    number(row, "isDeleted")])?;
        Ok(())
    }

    /// Keeps what the program needs from the changes of other tables.
    fn keep_other_change(connection: &Connection, change: &Row, row: Option<&Row>) -> Result<()> {
        let table = text(change, "entityName");
        if table == "options" {
            keep_option(connection, row)?;
        } else if table == "notes" {
            keep_note(connection, change, row)?;
        }
        Ok(())
    }
    ```

=== "Python"

    ```python
    def keep_option(connection, record):
        """Keeps the categories that the user disabled, from the option that synchronizes them."""
        row = record.get("entity")
        if row is not None and row["name"] == "notificationDisabledCategories":
            set_setting(connection, "disabledCategories", row["value"])


    def keep_note(connection, record):
        """Keeps the columns of a note that the program needs for the notifications about it."""
        row = record.get("entity")
        if record["entityChange"]["isErased"] == 1 or row is None:
            connection.execute("DELETE FROM notes WHERE noteId = ?",
                               [record["entityChange"]["entityId"]])
            return
        connection.execute(
            "INSERT OR REPLACE INTO notes (noteId, title, isProtected, isDeleted)"
            " VALUES (?, ?, ?, ?)",
            [row["noteId"], row["title"], row["isProtected"], row["isDeleted"]])


    def keep_other_change(connection, record):
        """Keeps what the program needs from the changes of other tables."""
        if record["entityChange"]["entityName"] == "options":
            keep_option(connection, record)
        elif record["entityChange"]["entityName"] == "notes":
            keep_note(connection, record)
    ```

*   选项 `notificationDisabledCategories` 列出用户禁用的类别。客户端在引发之前读取它,因为 Trilium 不会引发此类类别的通知。
*   借助 `notes` 表的简短副本,示例程序可以判断通知是否关于受保护的笔记。此类通知是 [敏感](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#sensitive-notifications) 的。已存储笔记的同步客户端已经拥有这些列。

## 推送变更

### 同步服务器拒绝的内容

同步服务器在存储这四张表的每个变更之前,会用本地写入的检查来检查它。即使它拒绝某个变更,也会应答 `204 No Content`。它只会在日志中写入一行,例如:

```
ERROR: Skipped a synced change of notifications "YvyXuAX8TzMM0mx4hxbk0": invalid-content.
```

| 代码 | 原因 |
| --- | --- |
| `invalid-row` | 缺少或多余一列,或值的类型错误或不被允许。例如,`isSensitive` 是 `false` 而不是 `0`,或日期不是 Trilium 的格式。 |
| `invalid-key` | `notificationId` 不是 `id` 和 `raisedAt` 的键,`markId` 与代和种类不匹配,或 `entityId` 不是该行的键。 |
| `invalid-content` | `content` 无效,例如缺少 `"v": 1`。 |
| `missing-row` | 非移除的变更没有行。 |
| `erasure-refused` | 该变更移除了标记、私有文本或通道记录。 |

被拒绝的变更在同步服务器上缺失,因此下一次内容检查会发现差异。Trilium 自己的客户端随后会再次发送该扇区,并在第三次检查失败后以内容哈希不匹配停止同步。因此,客户端必须检查它写入的行。更多信息请参阅 [写入前的检查](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#checks-before-writing)。

示例程序会打印不同的扇区,并以状态 1 退出:

```
These sectors differ from the sync server: notifications/Y
```

上次推送的位置已经越过被拒绝的变更,因此下一次推送不会再次发送它。要发送它,请修正该行,并用修正后行的哈希记录新的实体变更。`changeContent()` 会为代的内容完成这两件事,示例程序的 `change` 命令会使用它:

=== "TypeScript"

    ```typescript
    /** Changes the content of a generation, and keeps its marks. */
    function changeContent(connection: DatabaseSync, row: NotificationRow, content: Content): void {
        checkContent(content);
        let date = nowInMilliseconds();
        const storedDate = toMilliseconds(row.utcDateModified);
        if (date <= storedDate) {
            date = storedDate + 1;
        }

        const changedRow: NotificationRow = { ...row };
        changedRow.content = toJson(content);
        changedRow.utcDateModified = toDateText(date);
        connection.prepare(
            "UPDATE notifications SET content = ?, utcDateModified = ? WHERE notificationId = ?")
            .run(changedRow.content, changedRow.utcDateModified, row.notificationId);
        writeEntityChange(connection, "notifications", row.notificationId,
                          getNotificationHash(changedRow), 0, changedRow.utcDateModified);
    }
    ```

=== "Kotlin"

    ```kotlin
    /** Changes the content of a generation, and keeps its marks. */
    fun changeContent(connection: Connection, row: NotificationRow, content: JsonObject) {
        checkContent(content)
        var date = nowInMilliseconds()
        val storedDate = toMilliseconds(row.utcDateModified)
        if (date <= storedDate) {
            date = storedDate + 1
        }

        val changedRow = row.copy(content = toJson(content), utcDateModified = toDateText(date))
        execute(connection,
            "UPDATE notifications SET content = ?, utcDateModified = ? WHERE notificationId = ?",
            listOf(changedRow.content, changedRow.utcDateModified, row.notificationId))
        writeEntityChange(connection, "notifications", row.notificationId,
            getNotificationHash(changedRow), 0, changedRow.utcDateModified)
    }
    ```

=== "Swift"

    ```swift
    /// Changes the content of a generation, and keeps its marks.
    func changeContent(_ connection: Connection, _ row: NotificationRow, _ json: String) throws {
        try checkContent(json)
        var date = nowInMilliseconds()
        let storedDate = toMilliseconds(row.utcDateModified) ?? 0
        if date <= storedDate {
            date = storedDate + 1
        }

        var changedRow = row
        changedRow.content = json
        changedRow.utcDateModified = toDateText(date)
        execute(connection,
            "UPDATE notifications SET content = ?, utcDateModified = ? WHERE notificationId = ?",
            [changedRow.content, changedRow.utcDateModified, row.notificationId])
        writeEntityChange(connection, "notifications", row.notificationId,
            getNotificationHash(changedRow), 0, changedRow.utcDateModified)
    }
    ```

=== "Rust"

    ```rust
    /// Changes the content of a generation, and keeps its marks.
    fn change_content(connection: &Connection, row: &Row, content: &Row) -> Result<()> {
        check_content(content)?;
        let mut date = now_in_milliseconds();
        let stored_date = to_milliseconds(&text(row, "utcDateModified")).unwrap_or(0);
        if date <= stored_date {
            date = stored_date + 1;
        }

        let mut changed_row = row.clone();
        changed_row.insert("content".to_string(), json!(to_json(content)));
        changed_row.insert("utcDateModified".to_string(), json!(to_date_text(date)));
        connection.execute(
            "UPDATE notifications SET content = ?, utcDateModified = ? WHERE notificationId = ?",
            params![text(&changed_row, "content"), text(&changed_row, "utcDateModified"),
                    text(row, "notificationId")])?;
        write_entity_change(connection, "notifications", &text(row, "notificationId"),
                            &get_notification_hash(&changed_row), 0,
                            &text(&changed_row, "utcDateModified"))
    }
    ```

=== "Python"

    ```python
    def change_content(connection, row, content):
        """Changes the content of a generation, and keeps its marks."""
        check_content(content)
        date = now_in_milliseconds()
        stored_date = to_milliseconds(row["utcDateModified"])
        if date <= stored_date:
            date = stored_date + 1

        changed_row = dict(row)
        changed_row["content"] = to_json(content)
        changed_row["utcDateModified"] = to_date_text(date)
        connection.execute(
            "UPDATE notifications SET content = ?, utcDateModified = ? WHERE notificationId = ?",
            [changed_row["content"], changed_row["utcDateModified"], row["notificationId"]])
        write_entity_change(connection, "notifications", row["notificationId"],
                            get_notification_hash(changed_row), 0, changed_row["utcDateModified"])
    ```

在 `change` 命令修正了包含控制字符(同步服务器曾拒绝)的描述之后,下一次 `sync` 打印了:

```
Changes sent: 1
The notifications match the sync server.
```

### Trilium 对推送的通知做什么

Trilium 对推送的行所做的工作与对拉取的行相同:

*   **清理。** Trilium 会移除被较新或已移除的代覆盖的代,以及笔记已删除的通知。它最多保留 200 条标准通知。它在 10 秒内没有变更批次到达时运行,最迟在第一个批次后 2 分钟。它还会在 Trilium 启动时以及每小时运行。
*   **受保护的笔记。** Trilium 会重写关于受保护笔记的通知,或带有 `sensitive` 标记且 `isSensitive` 为 `0` 的通知。它会移除标题、描述、进度标签、按钮的说明文字和链接的参数。然后将 `isSensitive` 设为 `1`,并写入 `sensitive` 标记。对于 `isSensitive` 为 `1` 的通知,Trilium 也会写入 `sensitive` 标记。
*   **Toast。** 对于最近 10 分钟内引发的待处理 `medium` 或 `high` 通知,Trilium 会在其打开的窗口中显示 toast。
*   **通知通道。** 已启用的通知通道可以转发 `high` 通知,或类别为 `reminder` 的 `persistent` 通知(任意级别),最迟在其 `raisedAt` 之后 23 小时。通道会先等待其宽限时间,默认 5 分钟。如果宽限时间结束时通知已有已见或已读标记,通道不会发送它。

清理和重写会写入变更,客户端会在下一次同步时拉取它们。

## 内容检查

内容检查像其他表一样覆盖这四张表,如 <a class="reference-link" href="Content%20hashing.md">内容哈希</a> 所述。移除会在每台设备上删除标记和私有文本的实体变更,因此它们会在每台设备上离开哈希。

## 在同步客户端中写入通知

为了在其本地数据库中引发、更改、标记和移除通知,示例程序使用 <a class="reference-link" href="../../Interoperability/Interacting%20with%20notifications%20at%20the%20database%20level.md">在数据库层面与通知交互</a> 中的函数:`raiseNotification()`、`changeContent()`、`writeMark()` 和 `removeNotification()`。关于它们的规则,请参阅 [引发通知](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#raising-a-notification) 以及该页面的后续章节。每个函数都会记录该行的实体变更,下一次推送会发送它。

有两处与该页面不同:

*   禁用的类别来自客户端 [从拉取中保留](#what-a-client-keeps-from-other-tables) 的选项,而不是来自 `options` 表。
*   `removeNotification()` 调用 `eraseRow()`,拉取也会使用它。

## 另请参阅

*   <a class="reference-link" href="../../Interoperability/Interacting%20with%20notifications%20at%20the%20database%20level.md">在数据库层面与通知交互</a>,了解表、键、哈希和引发规则。
*   <a class="reference-link" href="Reminders%20in%20the%20sync%20protocol.md">同步协议中的提醒</a>,了解提醒卡片及其答案标签。
*   <a class="reference-link" href="../Synchronisation.md">同步</a>,了解同步协议。
*   <a class="reference-link" href="Sync%20client%20code.md">同步客户端代码</a>,了解同步客户端其余部分的代码。
*   <a class="reference-link" href="Content%20hashing.md">内容哈希</a> 和 <a class="reference-link" href="Entity%20change%20tombstones.md">实体变更墓碑</a>。
*   用户指南中的 [通知](https://docs.triliumnotes.org/user-guide/concepts/notifications) 和 [通知通道](https://docs.triliumnotes.org/user-guide/concepts/notifications/channels),了解用户看到和做的事情。