# 计算和比较哈希

每次实体变更都带有其所在行的哈希。在一次同步运行结束时，内容检查会将每个扇区的哈希与同步服务器的哈希进行比较。哈希在<a class="reference-link" href="../Content%20hashing.md">内容哈希</a>中描述，检查则在[检查内容](https://docs.triliumnotes.org/developer-guide/concepts/sync#checking-the-content)中描述，位于关于同步协议的页面上。

代码来自<a class="reference-link" href="../Sync%20client%20code.md">同步客户端代码</a>的示例程序。Rust 和 Python 使用下划线书写函数名，例如 `get_sector_hashes()`。

## 行的哈希

=== "TypeScript"

    ```typescript
    /** The SHA-1 hash of a text, in Base64, after the text is normalized to NFC. */
    function getSha1(text: string): string {
        return createHash("sha1").update(text.normalize("NFC"), "utf8").digest("base64");
    }

    /** The hash of a row, computed from its values in the order of its table. */
    function getHash(values: (string | boolean | null)[]): string {
        let text = "";
        for (const value of values) {
            if (value === null) {
                text = text + "|null";
            } else {
                text = text + "|" + String(value);
            }
        }
        return getSha1(text).substring(0, 10);
    }
    ```

=== "Kotlin"

    ```kotlin
    /** The SHA-1 hash of a text, in Base64, after the text is normalized to NFC. */
    fun getSha1(text: String): String {
        val normalized = Normalizer.normalize(text, Normalizer.Form.NFC)
        val digest = MessageDigest.getInstance("SHA-1").digest(normalized.toByteArray(Charsets.UTF_8))
        return Base64.getEncoder().encodeToString(digest)
    }

    /** The hash of a row, computed from its values in the order of its table. */
    fun getHash(values: List<Any?>): String {
        var text = ""
        for (value in values) {
            if (value == null) {
                text = text + "|null"
            } else {
                text = text + "|" + value.toString()
            }
        }
        return getSha1(text).substring(0, 10)
    }
    ```

=== "Swift"

    ```swift
    /// The SHA-1 hash of a text, in Base64, after the text is normalized to NFC.
    func getSha1(_ text: String) -> String {
        let normalized = text.precomposedStringWithCanonicalMapping
        let digest = Insecure.SHA1.hash(data: Data(normalized.utf8))
        return Data(digest).base64EncodedString()
    }

    /// The hash of a row, computed from its values in the order of its table.
    func getHash(_ values: [String?]) -> String {
        var text = ""
        for value in values {
            if let value = value {
                text = text + "|" + value
            } else {
                text = text + "|null"
            }
        }
        return String(getSha1(text).prefix(10))
    }
    ```

=== "Rust"

    ```rust
    /// The SHA-1 hash of a text, in Base64, after the text is normalized to NFC.
    fn get_sha1(text: &str) -> String {
        let normalized: String = text.nfc().collect();
        BASE64.encode(Sha1::digest(normalized.as_bytes()))
    }

    /// The hash of a row, computed from its values in the order of its table.
    fn get_hash(values: &[Option<&str>]) -> String {
        let mut text = String::new();
        for value in values {
            match value {
                Some(value) => text = text + "|" + value,
                None => text = text + "|null",
            }
        }
        get_sha1(&text)[..10].to_string()
    }
    ```

=== "Python"

    ```python
    def get_sha1(text):
        """The SHA-1 hash of a text, in Base64, after the text is normalized to NFC."""
        text = unicodedata.normalize("NFC", text)
        digest = hashlib.sha1(text.encode("utf-8")).digest()
        return base64.b64encode(digest).decode("ascii")


    def get_hash(values):
        """The hash of a row, computed from its values in the order of its table."""
        text = ""
        for value in values:
            if value is None:
                text = text + "|null"
            elif value is True:
                text = text + "|true"
            elif value is False:
                text = text + "|false"
            else:
                text = text + "|" + str(value)
        return get_sha1(text)[:10]
    ```

*   `getSha1()` 在计算其 UTF-8 字节的哈希之前，会像 Trilium 那样将文本规范化为 Unicode 形式 NFC。
*   `getHash()` 按顺序接收哈希所覆盖的值，并在每个值之前写入一个 `|`：`NULL` 值写为 `null`，布尔值写为 `true` 或 `false`。
*   每个表的值及其顺序各不相同。关于通知表，请参阅[哈希是如何计算的](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#how-the-hash-is-computed)。

## 扇区的哈希

=== "TypeScript"

    ```typescript
    /** The hash of each sector of each table, computed as the sync server does. */
    function getSectorHashes(connection: DatabaseSync): Record<string, Record<string, string>> {
        const texts: Record<string, Record<string, string>> = {};
        const rows = connection.prepare(
            "SELECT entityName, entityId, hash, isErased FROM entity_changes"
            + " WHERE isSynced = 1 AND entityName != 'note_reordering' ORDER BY entityId").all();
        for (const row of rows) {
            const table = row.entityName as string;
            const sector = (row.entityId as string).substring(0, 1);
            if (texts[table] === undefined) {
                texts[table] = {};
            }
            if (texts[table][sector] === undefined) {
                texts[table][sector] = "";
            }
            texts[table][sector] = texts[table][sector] + row.hash + row.isErased;
        }

        const hashes: Record<string, Record<string, string>> = {};
        for (const table of Object.keys(texts)) {
            hashes[table] = {};
            for (const sector of Object.keys(texts[table])) {
                hashes[table][sector] = getSha1(texts[table][sector]);
            }
        }
        return hashes;
    }
    ```

=== "Kotlin"

    ```kotlin
    /** The hash of each sector of each table, computed as the sync server does. */
    fun getSectorHashes(connection: Connection): Map<String, Map<String, String>> {
        val texts = mutableMapOf<String, MutableMap<String, String>>()
        val rows = queryRows(connection,
            "SELECT entityName, entityId, hash, isErased FROM entity_changes" +
                " WHERE isSynced = 1 AND entityName != 'note_reordering' ORDER BY entityId")
        for (row in rows) {
            val table = row["entityName"] as String
            val sector = (row["entityId"] as String).substring(0, 1)
            val sectors = texts.getOrPut(table) { mutableMapOf() }
            sectors[sector] = (sectors[sector] ?: "") + row["hash"] + row["isErased"]
        }

        val hashes = mutableMapOf<String, Map<String, String>>()
        for ((table, sectors) in texts) {
            val sectorHashes = mutableMapOf<String, String>()
            for ((sector, text) in sectors) {
                sectorHashes[sector] = getSha1(text)
            }
            hashes[table] = sectorHashes
        }
        return hashes
    }
    ```

=== "Swift"

    ```swift
    /// The hash of each sector of each table, computed as the sync server does.
    func getSectorHashes(_ connection: Connection) -> [String: [String: String]] {
        var texts: [String: [String: String]] = [:]
        let rows = queryRows(connection,
            "SELECT entityName, entityId, hash, isErased FROM entity_changes"
            + " WHERE isSynced = 1 AND entityName != 'note_reordering' ORDER BY entityId")
        for row in rows {
            let table = row["entityName"] as? String ?? ""
            let sector = String((row["entityId"] as? String ?? "").prefix(1))
            let hash = row["hash"] as? String ?? ""
            let isErased = String(row["isErased"] as? Int ?? 0)
            texts[table, default: [:]][sector, default: ""] += hash + isErased
        }

        var hashes: [String: [String: String]] = [:]
        for (table, sectors) in texts {
            for (sector, text) in sectors {
                hashes[table, default: [:]][sector] = getSha1(text)
            }
        }
        return hashes
    }
    ```

=== "Rust"

    ```rust
    /// The hash of each sector of each table, computed as the sync server does.
    fn get_sector_hashes(connection: &Connection) -> Result<SectorHashes> {
        let mut texts: SectorHashes = BTreeMap::new();
        let rows = query_rows(connection,
            "SELECT entityName, entityId, hash, isErased FROM entity_changes
             WHERE isSynced = 1 AND entityName != 'note_reordering'
             ORDER BY entityId", params![])?;
        for row in rows {
            let table = text(&row, "entityName");
            let sector = text(&row, "entityId")[..1].to_string();
            let sectors = texts.entry(table).or_default();
            let sector_text = sectors.entry(sector).or_default();
            sector_text.push_str(&text(&row, "hash"));
            sector_text.push_str(&number(&row, "isErased").to_string());
        }

        let mut hashes = BTreeMap::new();
        for (table, sectors) in texts {
            let mut sector_hashes = BTreeMap::new();
            for (sector, sector_text) in sectors {
                sector_hashes.insert(sector, get_sha1(&sector_text));
            }
            hashes.insert(table, sector_hashes);
        }
        Ok(hashes)
    }
    ```

=== "Python"

    ```python
    def get_sector_hashes(connection):
        """The hash of each sector of each table, computed as the sync server does."""
        texts = {}
        rows = connection.execute(
            "SELECT entityName, entityId, hash, isErased FROM entity_changes"
            " WHERE isSynced = 1 AND entityName != 'note_reordering' ORDER BY entityId").fetchall()
        for row in rows:
            table = row["entityName"]
            sector = row["entityId"][:1]
            if table not in texts:
                texts[table] = {}
            if sector not in texts[table]:
                texts[table][sector] = ""
            texts[table][sector] = texts[table][sector] + row["hash"] + str(row["isErased"])

        hashes = {}
        for table in texts:
            hashes[table] = {}
            for sector in texts[table]:
                hashes[table][sector] = get_sha1(texts[table][sector])
        return hashes
    ```

*   `note_reordering` 的实体变更被排除在外，与同步服务器上的做法一致。示例程序中从未有过这类变更。
*   `isErased`（`0` 或 `1`）跟在每个实体变更的哈希之后，因为已擦除行的哈希不会被更新。

## 与同步服务器比较

=== "TypeScript"

    ```typescript
    /** The sectors of the stored tables whose hashes differ from those of the sync server. */
    function findDifferences(localHashes: Record<string, Record<string, string>>,
                             serverHashes: Record<string, Record<string, string>>): string[] {
        const differences: string[] = [];
        for (const table of Object.keys(TABLES)) {
            const local = localHashes[table] ?? {};
            const server = serverHashes[table] ?? {};
            const sectors = new Set([...Object.keys(local), ...Object.keys(server)]);
            for (const sector of [...sectors].sort()) {
                if (local[sector] !== server[sector]) {
                    differences.push(table + "/" + sector);
                }
            }
        }
        return differences;
    }

    /**
     * Compares the stored tables with the sync server. Returns null when the server has changes that
     * the program hasn't pulled yet.
     */
    async function compareWithServer(connection: DatabaseSync,
                                     session: Session): Promise<string[] | null> {
        const result = await callServer(session, "GET", "/api/sync/check", null);
        const lastPulled = Number(getSetting(connection, "lastSyncedPull", "0"));
        if (lastPulled < result.maxEntityChangeId) {
            return null;
        }
        return findDifferences(getSectorHashes(connection), result.entityHashes);
    }
    ```

=== "Kotlin"

    ```kotlin
    /** The sectors of the stored tables whose hashes differ from those of the sync server. */
    fun findDifferences(localHashes: Map<String, Map<String, String>>,
                        serverHashes: JsonObject): List<String> {
        val differences = mutableListOf<String>()
        for (table in TABLES.keys) {
            val local = localHashes[table] ?: mapOf()
            val server = mutableMapOf<String, String>()
            val serverJson = serverHashes[table]
            if (serverJson is JsonObject) {
                for ((sector, hash) in serverJson) {
                    server[sector] = hash.jsonPrimitive.content
                }
            }
            val sectors = (local.keys + server.keys).sorted()
            for (sector in sectors) {
                if (local[sector] != server[sector]) {
                    differences.add(table + "/" + sector)
                }
            }
        }
        return differences
    }

    /**
     * Compares the stored tables with the sync server. Returns null when the server has changes that
     * the program hasn't pulled yet.
     */
    fun compareWithServer(connection: Connection, session: Session): List<String>? {
        val result = callServer(session, "GET", "/api/sync/check", null)?.jsonObject
            ?: throw SyncException("The sync server sent no hashes.")
        val lastPulled = getSetting(connection, "lastSyncedPull", "0").toLong()
        if (lastPulled < result.getValue("maxEntityChangeId").jsonPrimitive.long) {
            return null
        }
        return findDifferences(getSectorHashes(connection),
            result.getValue("entityHashes").jsonObject)
    }
    ```

=== "Swift"

    ```swift
    /// The sectors of the stored tables whose hashes differ from those of the sync server.
    func findDifferences(_ localHashes: [String: [String: String]],
                         _ serverHashes: Row) -> [String] {
        var differences: [String] = []
        for table in TABLE_NAMES {
            let local = localHashes[table] ?? [:]
            let server = serverHashes[table] as? [String: String] ?? [:]
            let sectors = Set(local.keys).union(server.keys).sorted()
            for sector in sectors {
                if local[sector] != server[sector] {
                    differences.append(table + "/" + sector)
                }
            }
        }
        return differences
    }

    /// Compares the stored tables with the sync server. Returns nil when the server has changes that
    /// the program hasn't pulled yet.
    func compareWithServer(_ connection: Connection, _ session: Session) async throws -> [String]? {
        let result = try await callServer(session, "GET", "/api/sync/check", nil)
        let lastPulled = Int(getSetting(connection, "lastSyncedPull", "0")) ?? 0
        if lastPulled < result["maxEntityChangeId"] as? Int ?? 0 {
            return nil
        }
        return findDifferences(getSectorHashes(connection), result["entityHashes"] as? Row ?? [:])
    }
    ```

=== "Rust"

    ```rust
    /// The sectors of the stored tables whose hashes differ from those of the sync server.
    fn find_differences(local_hashes: &SectorHashes, server_hashes: &Value) -> Vec<String> {
        let mut differences = Vec::new();
        for (table, _) in TABLES {
            let mut local = BTreeMap::new();
            if let Some(sectors) = local_hashes.get(table) {
                local = sectors.clone();
            }
            let mut server = BTreeMap::new();
            if let Some(sectors) = server_hashes[table].as_object() {
                for (sector, hash) in sectors {
                    server.insert(sector.clone(), hash.as_str().unwrap_or("").to_string());
                }
            }
            let mut sectors = BTreeSet::new();
            sectors.extend(local.keys().cloned());
            sectors.extend(server.keys().cloned());
            for sector in sectors {
                if local.get(&sector) != server.get(&sector) {
                    differences.push(format!("{}/{}", table, sector));
                }
            }
        }
        differences
    }

    /// Compares the stored tables with the sync server. Returns None when the server has changes
    /// that the program hasn't pulled yet.
    fn compare_with_server(connection: &Connection,
                           session: &Session) -> Result<Option<Vec<String>>> {
        let result = call_server(session, "GET", "/api/sync/check", None)?;
        let last_pulled: i64 = get_setting(connection, "lastSyncedPull", "0")?.parse()?;
        if last_pulled < result["maxEntityChangeId"].as_i64().unwrap_or(0) {
            return Ok(None);
        }
        Ok(Some(find_differences(&get_sector_hashes(connection)?, &result["entityHashes"])))
    }
    ```

=== "Python"

    ```python
    def find_differences(local_hashes, server_hashes):
        """The sectors of the stored tables whose hashes differ from those of the sync server."""
        differences = []
        for table in TABLES:
            local = local_hashes.get(table, {})
            server = server_hashes.get(table, {})
            sectors = set(local.keys()) | set(server.keys())
            for sector in sorted(sectors):
                if local.get(sector) != server.get(sector):
                    differences.append(table + "/" + sector)
        return differences


    def compare_with_server(connection, session):
        """Compares the stored tables with the sync server.

        Returns None when the server has changes that the program hasn't pulled yet.
        """
        result = call_server(session, "GET", "/api/sync/check", None)
        last_pulled = int(get_setting(connection, "lastSyncedPull", "0"))
        if last_pulled < result["maxEntityChangeId"]:
            return None
        return find_differences(get_sector_hashes(connection), result["entityHashes"])
    ```

*   `GET /api/sync/check` 在 `entityHashes` 中按表和按扇区返回同步服务器的哈希，并在 `maxEntityChangeId` 中返回其最新的实体变更。
*   `compareWithServer()` 仅在程序已拉取全部内容时才进行比较，与 Trilium 的做法一致。Trilium 还会等到推送完全部内容。示例程序在同一轮中、检查之前进行推送。
*   `findDifferences()` 比较程序所存储的表。仅一方拥有的扇区也会被视为不同。
*   对于每个不同的扇区，Trilium 会在双方重新将该扇区的实体变更排入队列，下一轮再交换它们。示例程序仅打印这些扇区，并以状态码 1 退出。