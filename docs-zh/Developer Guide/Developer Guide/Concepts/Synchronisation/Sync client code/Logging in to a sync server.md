# 登录到同步服务器
同步客户端在设置过程中使用同步服务器的密码获取文档密钥。然后它在每次同步运行时使用该密钥登录。请求及其应答在关于同步协议的页面 [登录](https://docs.triliumnotes.org/developer-guide/concepts/sync#logging-in) 中描述。

代码来自 <a class="reference-link" href="../Sync%20client%20code.md">同步客户端代码</a> 的示例程序。Rust 和 Python 使用下划线书写函数名，例如 `log_in()`。

## 获取文档密钥

=== "TypeScript"

    ```typescript
    /** Gets the document secret from the sync server, with the password. */
    async function getDocumentSecret(): Promise<string> {
        const credentials = Buffer.from("trilium:" + PASSWORD, "utf8").toString("base64");
        const answer = await sendRequest("GET", "/api/setup/sync-seed", null,
                                         { "trilium-cred": credentials });
        const seed = JSON.parse(answer.text);
        if (seed.syncVersion !== SYNC_VERSION) {
            throw new Error(`The sync server uses version ${seed.syncVersion} of the sync protocol,`
                            + ` and this program version ${SYNC_VERSION}.`);
        }
        for (const option of seed.options) {
            if (option.name === "documentSecret") {
                return option.value;
            }
        }
        throw new Error("The sync server sent no document secret.");
    }
    ```

=== "Kotlin"

    ```kotlin
    /** Gets the document secret from the sync server, with the password. */
    fun getDocumentSecret(): String {
        val credentials = Base64.getEncoder()
            .encodeToString(("trilium:" + PASSWORD).toByteArray(Charsets.UTF_8))
        val answer = sendRequest("GET", "/api/setup/sync-seed", null,
            mapOf("trilium-cred" to credentials))
        val seed = Json.parseToJsonElement(answer.text).jsonObject
        val syncVersion = seed.getValue("syncVersion").jsonPrimitive.int
        if (syncVersion != SYNC_VERSION) {
            throw SyncException("The sync server uses version $syncVersion of the sync protocol," +
                " and this program version $SYNC_VERSION.")
        }
        for (option in seed.getValue("options").jsonArray) {
            val name = option.jsonObject.getValue("name").jsonPrimitive.content
            if (name == "documentSecret") {
                return option.jsonObject.getValue("value").jsonPrimitive.content
            }
        }
        throw SyncException("The sync server sent no document secret.")
    }
    ```

=== "Swift"

    ```swift
    /// Gets the document secret from the sync server, with the password.
    func getDocumentSecret() async throws -> String {
        let credentials = Data(("trilium:" + PASSWORD).utf8).base64EncodedString()
        let answer = try await sendRequest("GET", "/api/setup/sync-seed", nil,
            ["trilium-cred": credentials])
        let seed = try readObject(answer.text)
        let syncVersion = seed["syncVersion"] as? Int ?? 0
        if syncVersion != SYNC_VERSION {
            throw SyncError(message: "The sync server uses version \(syncVersion) of the sync"
                + " protocol, and this program version \(SYNC_VERSION).")
        }
        for option in seed["options"] as? [Row] ?? [] {
            if option["name"] as? String == "documentSecret" {
                return option["value"] as? String ?? ""
            }
        }
        throw SyncError(message: "The sync server sent no document secret.")
    }
    ```

=== "Rust"

    ```rust
    /// Gets the document secret from the sync server, with the password.
    fn get_document_secret() -> Result<String> {
        let credentials = BASE64.encode("trilium:".to_string() + PASSWORD);
        let answer = send_request("GET", "/api/setup/sync-seed", None,
                                  &[("trilium-cred", &credentials)])?;
        let seed: Value = serde_json::from_str(&answer.text)?;
        let sync_version = seed["syncVersion"].as_i64().unwrap_or(0);
        if sync_version != SYNC_VERSION {
            return Err(format!("The sync server uses version {} of the sync protocol, and this \
                                program version {}.", sync_version, SYNC_VERSION).into());
        }
        if let Some(options) = seed["options"].as_array() {
            for option in options {
                if option["name"] == "documentSecret" {
                    return Ok(option["value"].as_str().unwrap_or("").to_string());
                }
            }
        }
        Err("The sync server sent no document secret.".into())
    }
    ```

=== "Python"

    ```python
    def get_document_secret():
        """Gets the document secret from the sync server, with the password."""
        credentials = base64.b64encode(("trilium:" + PASSWORD).encode("utf-8")).decode("ascii")
        text, cookie = send_request("GET", "/api/setup/sync-seed", None,
                                    {"trilium-cred": credentials})
        seed = json.loads(text)
        if seed["syncVersion"] != SYNC_VERSION:
            raise RuntimeError(f"The sync server uses version {seed['syncVersion']} of the sync"
                               f" protocol, and this program version {SYNC_VERSION}.")
        for option in seed["options"]:
            if option["name"] == "documentSecret":
                return option["value"]
        raise RuntimeError("The sync server sent no document secret.")
    ```

*   密码放在 `trilium-cred` 请求头中，形式为名称、冒号和密码的 Base64 编码，例如 `trilium:practice-password`。名称无关紧要。
*   应答中包含服务器的同步版本（程序会检查它），以及选项 `documentId` 和 `documentSecret`。
*   如果同步服务器启用了第二因素，设置过程还需要第二因素的验证码。程序不会发送验证码。

## 登录

=== "TypeScript"

    ```typescript
    /** Logs in to the sync server, and sends the position of the last pull. */
    async function logIn(connection: DatabaseSync): Promise<Session> {
        const timestamp = toDateText(nowInMilliseconds());
        const secret = getSetting(connection, "documentSecret", "");
        const hash = createHmac("sha256", secret).update(timestamp, "utf8").digest("base64");
        const pullCursor = Number(getSetting(connection, "lastSyncedPull", "0"));

        const answer = await sendRequest("POST", "/api/login/sync", {
            timestamp: timestamp,
            syncVersion: SYNC_VERSION,
            hash: hash,
            pullCursor: pullCursor
        }, {});
        const result = JSON.parse(answer.text);
        if (pullCursor > result.maxEntityChangeId) {
            setSetting(connection, "lastSyncedPull", String(result.maxEntityChangeId));
        }
        return { cookie: answer.cookie, serverInstanceId: result.instanceId };
    }
    ```

=== "Kotlin"

    ```kotlin
    /** Logs in to the sync server, and sends the position of the last pull. */
    fun logIn(connection: Connection): Session {
        val timestamp = toDateText(nowInMilliseconds())
        val secret = getSetting(connection, "documentSecret", "")
        val mac = Mac.getInstance("HmacSHA256")
        mac.init(SecretKeySpec(secret.toByteArray(Charsets.UTF_8), "HmacSHA256"))
        val digest = mac.doFinal(timestamp.toByteArray(Charsets.UTF_8))
        val pullCursor = getSetting(connection, "lastSyncedPull", "0").toLong()

        val answer = sendRequest("POST", "/api/login/sync", JsonObject(mapOf(
            "timestamp" to JsonPrimitive(timestamp),
            "syncVersion" to JsonPrimitive(SYNC_VERSION),
            "hash" to JsonPrimitive(Base64.getEncoder().encodeToString(digest)),
            "pullCursor" to JsonPrimitive(pullCursor)
        )), mapOf())
        val result = Json.parseToJsonElement(answer.text).jsonObject
        val maxEntityChangeId = result.getValue("maxEntityChangeId").jsonPrimitive.long
        if (pullCursor > maxEntityChangeId) {
            setSetting(connection, "lastSyncedPull", maxEntityChangeId.toString())
        }
        return Session(answer.cookie, result.getValue("instanceId").jsonPrimitive.content)
    }
    ```

=== "Swift"

    ```swift
    /// Logs in to the sync server, and sends the position of the last pull.
    func logIn(_ connection: Connection) async throws -> Session {
        let timestamp = toDateText(nowInMilliseconds())
        let secret = getSetting(connection, "documentSecret", "")
        let key = SymmetricKey(data: Data(secret.utf8))
        let code = HMAC<SHA256>.authenticationCode(for: Data(timestamp.utf8), using: key)
        let pullCursor = Int(getSetting(connection, "lastSyncedPull", "0")) ?? 0

        let answer = try await sendRequest("POST", "/api/login/sync", [
            "timestamp": timestamp,
            "syncVersion": SYNC_VERSION,
            "hash": Data(code).base64EncodedString(),
            "pullCursor": pullCursor
        ], [:])
        let result = try readObject(answer.text)
        let maxEntityChangeId = result["maxEntityChangeId"] as? Int ?? 0
        if pullCursor > maxEntityChangeId {
            setSetting(connection, "lastSyncedPull", String(maxEntityChangeId))
        }
        return Session(cookie: answer.cookie,
                       serverInstanceId: result["instanceId"] as? String ?? "")
    }
    ```

=== "Rust"

    ```rust
    /// Logs in to the sync server, and sends the position of the last pull.
    fn log_in(connection: &Connection) -> Result<Session> {
        let timestamp = to_date_text(now_in_milliseconds());
        let secret = get_setting(connection, "documentSecret", "")?;
        let mut mac = Hmac::<Sha256>::new_from_slice(secret.as_bytes())?;
        mac.update(timestamp.as_bytes());
        let digest = mac.finalize().into_bytes();
        let pull_cursor: i64 = get_setting(connection, "lastSyncedPull", "0")?.parse()?;

        let answer = send_request("POST", "/api/login/sync", Some(&json!({
            "timestamp": timestamp,
            "syncVersion": SYNC_VERSION,
            "hash": BASE64.encode(digest),
            "pullCursor": pull_cursor
        })), &[])?;
        let result: Value = serde_json::from_str(&answer.text)?;
        let max_entity_change_id = result["maxEntityChangeId"].as_i64().unwrap_or(0);
        if pull_cursor > max_entity_change_id {
            set_setting(connection, "lastSyncedPull", &max_entity_change_id.to_string())?;
        }
        Ok(Session {
            cookie: answer.cookie,
            server_instance_id: result["instanceId"].as_str().unwrap_or("").to_string(),
        })
    }
    ```

=== "Python"

    ```python
    def log_in(connection):
        """Logs in to the sync server, and sends the position of the last pull."""
        timestamp = to_date_text(now_in_milliseconds())
        secret = get_setting(connection, "documentSecret", "")
        digest = hmac.new(secret.encode("utf-8"), timestamp.encode("utf-8"), hashlib.sha256).digest()
        pull_cursor = int(get_setting(connection, "lastSyncedPull", "0"))

        text, cookie = send_request("POST", "/api/login/sync", {
            "timestamp": timestamp,
            "syncVersion": SYNC_VERSION,
            "hash": base64.b64encode(digest).decode("ascii"),
            "pullCursor": pull_cursor
        }, {})
        result = json.loads(text)
        if pull_cursor > result["maxEntityChangeId"]:
            set_setting(connection, "lastSyncedPull", str(result["maxEntityChangeId"]))
        return {"cookie": cookie, "serverInstanceId": result["instanceId"]}
    ```

*   `logIn()` 使用文档密钥通过 HMAC-SHA256 对当前时间进行签名。如果程序与同步服务器的时钟相差超过 5 分钟，登录就会失败。
*   `pullCursor` 是上次拉取的位置。当它高于同步服务器最新的实体变更时，服务器可以暂停转发通知。相关条件在 <a class="reference-link" href="../Notifications%20in%20the%20sync%20protocol.md">同步协议中的通知</a> 中描述。
*   `maxEntityChangeId` 是同步服务器最新的实体变更。该值低于上次拉取的位置，说明服务器的数据目录被恢复、移动或回滚过。此时 `logIn()` 会像 Trilium 那样将位置下调到 `maxEntityChangeId`。如果没有这一步，后续拉取会跳过服务器的新实体变更，直到它们的 ID 超过旧位置。
*   重置之后，程序仍然会遗漏截至 `maxEntityChangeId` 之前未拉取的实体变更。其中之一可能是服务器在本次登录期间发出的暂停通知。随后内容检查会报告这些扇区。Trilium 自己的客户端会重新排队这些扇区，并在下一轮交换它们。程序不会这样做，因此它会在每次同步时报告这些扇区。
*   会话保留应答中的 cookie，以及 `instanceId`，即同步服务器的实例 ID。`pushChanges()` 使用它来排除程序已拉取的变更。