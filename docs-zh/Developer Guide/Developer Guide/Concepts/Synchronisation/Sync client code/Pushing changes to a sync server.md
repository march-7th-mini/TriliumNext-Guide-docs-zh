# 将更改推送到同步服务器
推送会发送上次推送之后产生的实体更改，每个更改都带有其数据行。该请求在同步协议页面上的[推送更改](https://docs.triliumnotes.org/developer-guide/concepts/sync#pushing-changes)中进行了描述。

代码来自<a class="reference-link" href="../Sync%20client%20code.md">同步客户端代码</a>的示例程序。Rust 和 Python 使用下划线书写函数名，例如 `push_changes()`。

## 生成记录

推送将每个更改作为一条记录携带，形式与拉取相同：实体更改位于 `entityChange` 中，数据行位于 `entity` 中。

=== "TypeScript"

    ```typescript
    /** The record of a local change, with its row unless the row was removed, or null. */
    function makeRecord(connection: DatabaseSync, change: EntityChange): ChangeRecord | null {
        if (change.isErased === 1) {
            return { entityChange: change };
        }
        const keyColumn = TABLES[change.entityName][0];
        const row = connection.prepare(
            `SELECT * FROM ${change.entityName} WHERE ${keyColumn} = ?`).get(change.entityId);
        if (row === undefined) {
            return null;
        }
        return { entityChange: change, entity: row as Record<string, unknown> };
    }
    ```

=== "Kotlin"

    ```kotlin
    /** The record of a local change, with its row unless the row was removed, or null. */
    fun makeRecord(connection: Connection, change: Map<String, Any?>): JsonObject? {
        val changeJson = mutableMapOf<String, JsonElement>()
        for ((column, value) in change) {
            changeJson[column] = toJsonValue(value)
        }
        if (change["isErased"] == 1) {
            return JsonObject(mapOf("entityChange" to JsonObject(changeJson)))
        }

        val table = change["entityName"] as String
        val keyColumn = TABLES.getValue(table)[0]
        val row = queryRow(connection, "SELECT * FROM $table WHERE $keyColumn = ?",
            listOf(change["entityId"]))
        if (row == null) {
            return null
        }
        val rowJson = mutableMapOf<String, JsonElement>()
        for ((column, value) in row) {
            rowJson[column] = toJsonValue(value)
        }
        return JsonObject(mapOf(
            "entityChange" to JsonObject(changeJson),
            "entity" to JsonObject(rowJson)
        ))
    }
    ```

=== "Swift"

    ```swift
    /// The record of a local change, with its row unless the row was removed, or nil.
    func makeRecord(_ connection: Connection, _ change: Row) -> Row? {
        if change["isErased"] as? Int == 1 {
            return ["entityChange": change]
        }
        let table = change["entityName"] as? String ?? ""
        let keyColumn = TABLES[table]?[0] ?? ""
        let row = queryRow(connection, "SELECT * FROM \(table) WHERE \(keyColumn) = ?",
            [change["entityId"]])
        guard let found = row else {
            return nil
        }
        return ["entityChange": change, "entity": found]
    }
    ```

=== "Rust"

    ```rust
    /// The record of a local change, with its row unless the row was removed, or None.
    fn make_record(connection: &Connection, change: &Row) -> Result<Option<Value>> {
        if number(change, "isErased") == 1 {
            return Ok(Some(json!({ "entityChange": change })));
        }
        let table = text(change, "entityName");
        let key_column = get_columns(&table).unwrap_or(&["?"])[0];
        let sql = format!("SELECT * FROM {} WHERE {} = ?", table, key_column);
        let row = query_row(connection, &sql, params![text(change, "entityId")])?;
        match row {
            Some(row) => Ok(Some(json!({ "entityChange": change, "entity": row }))),
            None => Ok(None),
        }
    }
    ```

=== "Python"

    ```python
    def make_record(connection, change):
        """The record of a local change, with its row unless the row was removed, or None."""
        if change["isErased"] == 1:
            return {"entityChange": dict(change)}
        key_column = TABLES[change["entityName"]][0]
        row = connection.execute(
            f"SELECT * FROM {change['entityName']} WHERE {key_column} = ?",
            [change["entityId"]]).fetchone()
        if row is None:
            return None
        return {"entityChange": dict(change), "entity": dict(row)}
    ```

*   删除操作发送时不带其数据行。
*   数据行已不存在的更改不会被发送，与 Trilium 中一致。

## 推送

=== "TypeScript"

    ```typescript
    /** Pushes the local changes to the sync server, and returns how many it sent. */
    async function pushChanges(connection: DatabaseSync, session: Session): Promise<number> {
        let count = 0;
        while (true) {
            const lastPushed = getSetting(connection, "lastSyncedPush", "0");
            const changes = connection.prepare(
                "SELECT * FROM entity_changes WHERE isSynced = 1 AND id > ? ORDER BY id LIMIT ?")
                .all(Number(lastPushed), BATCH_SIZE) as EntityChange[];
            if (changes.length === 0) {
                return count;
            }

            const records: ChangeRecord[] = [];
            for (const change of changes) {
                if (change.instanceId === session.serverInstanceId) {
                    continue;
                }
                const record = makeRecord(connection, change);
                if (record !== null) {
                    records.push(record);
                }
            }
            if (records.length > 0) {
                await callServer(session, "PUT", "/api/sync/update",
                                 { entities: records, instanceId: INSTANCE_ID });
                count = count + records.length;
            }
            setSetting(connection, "lastSyncedPush", String(changes[changes.length - 1].id));
        }
    }
    ```

=== "Kotlin"

    ```kotlin
    /** Pushes the local changes to the sync server, and returns how many it sent. */
    fun pushChanges(connection: Connection, session: Session): Int {
        var count = 0
        while (true) {
            val lastPushed = getSetting(connection, "lastSyncedPush", "0")
            val changes = queryRows(connection,
                "SELECT * FROM entity_changes WHERE isSynced = 1 AND id > ? ORDER BY id LIMIT ?",
                listOf(lastPushed.toLong(), BATCH_SIZE))
            if (changes.isEmpty()) {
                return count
            }

            val records = mutableListOf<JsonObject>()
            for (change in changes) {
                if (change["instanceId"] == session.serverInstanceId) {
                    continue
                }
                val record = makeRecord(connection, change)
                if (record != null) {
                    records.add(record)
                }
            }
            if (records.isNotEmpty()) {
                callServer(session, "PUT", "/api/sync/update", JsonObject(mapOf(
                    "entities" to JsonArray(records),
                    "instanceId" to JsonPrimitive(INSTANCE_ID)
                )))
                count = count + records.size
            }
            setSetting(connection, "lastSyncedPush", changes.last()["id"].toString())
        }
    }
    ```

=== "Swift"

    ```swift
    /// Pushes the local changes to the sync server, and returns how many it sent.
    func pushChanges(_ connection: Connection, _ session: Session) async throws -> Int {
        var count = 0
        while true {
            let lastPushed = Int(getSetting(connection, "lastSyncedPush", "0")) ?? 0
            let changes = queryRows(connection,
                "SELECT * FROM entity_changes WHERE isSynced = 1 AND id > ? ORDER BY id LIMIT ?",
                [lastPushed, BATCH_SIZE])
            guard let lastChange = changes.last else {
                return count
            }

            var records: [Row] = []
            for change in changes {
                if change["instanceId"] as? String == session.serverInstanceId {
                    continue
                }
                if let record = makeRecord(connection, change) {
                    records.append(record)
                }
            }
            if !records.isEmpty {
                _ = try await callServer(session, "PUT", "/api/sync/update",
                    ["entities": records, "instanceId": INSTANCE_ID])
                count = count + records.count
            }
            setSetting(connection, "lastSyncedPush", String(lastChange["id"] as? Int ?? 0))
        }
    }
    ```

=== "Rust"

    ```rust
    /// Pushes the local changes to the sync server, and returns how many it sent.
    fn push_changes(connection: &Connection, session: &Session) -> Result<i64> {
        let mut count = 0;
        loop {
            let last_pushed: i64 = get_setting(connection, "lastSyncedPush", "0")?.parse()?;
            let changes = query_rows(connection,
                "SELECT * FROM entity_changes WHERE isSynced = 1 AND id > ? ORDER BY id LIMIT ?",
                params![last_pushed, BATCH_SIZE])?;
            let last_change = match changes.last() {
                Some(change) => number(change, "id"),
                None => return Ok(count),
            };

            let mut records = Vec::new();
            for change in &changes {
                if text(change, "instanceId") == session.server_instance_id {
                    continue;
                }
                if let Some(record) = make_record(connection, change)? {
                    records.push(record);
                }
            }
            if !records.is_empty() {
                count = count + records.len() as i64;
                call_server(session, "PUT", "/api/sync/update", Some(&json!({
                    "entities": records,
                    "instanceId": *INSTANCE_ID
                })))?;
            }
            set_setting(connection, "lastSyncedPush", &last_change.to_string())?;
        }
    }
    ```

=== "Python"

    ```python
    def push_changes(connection, session):
        """Pushes the local changes to the sync server, and returns how many it sent."""
        count = 0
        while True:
            last_pushed = get_setting(connection, "lastSyncedPush", "0")
            changes = connection.execute(
                "SELECT * FROM entity_changes WHERE isSynced = 1 AND id > ? ORDER BY id LIMIT ?",
                [int(last_pushed), BATCH_SIZE]).fetchall()
            if len(changes) == 0:
                return count

            records = []
            for change in changes:
                if change["instanceId"] == session["serverInstanceId"]:
                    continue
                record = make_record(connection, change)
                if record is not None:
                    records.append(record)
            if len(records) > 0:
                call_server(session, "PUT", "/api/sync/update",
                            {"entities": records, "instanceId": INSTANCE_ID})
                count = count + len(records)
            set_setting(connection, "lastSyncedPush", str(changes[-1]["id"]))
    ```

*   程序发送 `lastSyncedPush` 之后的更改，每次 `BATCH_SIZE` 条，即 100 条。Trilium 每次最多发送 1,000 条。
*   带有同步服务器实例 ID 的更改来自拉取，因此程序不会将其发回。
*   请求体中的 `instanceId` 是程序的实例 ID。同步服务器在其下存储更改，并在程序的拉取中排除它们。
*   对于每次推送，同步服务器在一个事务中应用更改，并返回 `204 No Content`。
*   程序在每次推送后保存 `lastSyncedPush`，包括它遗漏的更改。同步服务器拒绝的更改会停留在该位置之后，因此下次推送不会再次发送它。要发送它，请修正该数据行并记录一个新的实体更改，如<a class="reference-link" href="../Notifications%20in%20the%20sync%20protocol.md">同步协议中的通知</a>中所述。
*   由于程序不存储 blob，它从不在推送之前上传 blob 的内容。

同步服务器在存储通知表的每个更改之前都会对其进行检查，并跳过它拒绝的更改，如<a class="reference-link" href="../Notifications%20in%20the%20sync%20protocol.md">同步协议中的通知</a>中所述。