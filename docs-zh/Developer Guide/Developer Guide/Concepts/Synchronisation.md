# 同步

Trilium 实现了一套**双向同步系统**，允许用户在多个设备（桌面客户端和服务器实例）之间同步笔记数据库。该同步协议旨在处理：

*   跨设备的并发修改
*   简单的冲突解决（不显示“合并冲突”提示）
*   部分同步（仅同步变更的实体）
*   受保护笔记的同步
*   高效的带宽利用

如需查看同步实际发出的请求，请通过<a class="reference-link" href="Synchronisation/Tracing%20a%20sync.md">追踪同步</a>来记录一次同步过程。

## 同步架构

```
graph TB
    Desktop1[Desktop 1<br/>Client]
    Desktop2[Desktop 2<br/>Client]
    
    subgraph SyncServer["Sync Server"]
        SyncService[Sync Service<br/>- Entity Change Management<br/>- Conflict Resolution<br/>- Version Tracking]
        SyncDB[(Database<br/>entity_changes)]
    end
    
    Desktop1 <-->|WebSocket/HTTP| SyncService
    Desktop2 <-->|WebSocket/HTTP| SyncService
    SyncService --> SyncDB
```

## 核心概念

### 实体变更

对任何实体（笔记、分支、属性等）的每次修改都会创建一条**实体变更**记录：

```
entity_changes (
    id,                    -- Auto-increment ID
    entityName,            -- 'notes', 'branches', 'attributes', etc.
    entityId,              -- ID of the changed entity
    hash,                  -- Content hash for integrity
    isErased,              -- If entity was erased (deleted permanently)
    changeId,              -- Unique change identifier
    componentId,           -- Unique component/widget identifier
    instanceId,            -- Process instance identifier
    isSynced,              -- Whether synced to server
    utcDateChanged         -- When change occurred
)
```

**关键属性：**

*   **changeId**：变更的全局唯一标识符（UUID）
*   **componentId**：生成该变更的组件/小组件的唯一标识符（可用于避免刷新正在编辑的小组件）
*   **instanceId**：每个进程唯一（重启后变化）
*   **hash**：实体数据的 SHA-256 哈希值，用于完整性校验

### 同步版本

每个 Trilium 安装都会跟踪：

*   **本地同步版本**：本地所见的最大变更 ID
*   **服务器同步版本**：服务器上的最大变更 ID
*   **实体版本**：每种实体类型的最后同步版本

### 变更跟踪

**当实体被修改时：**

```typescript
// apps/server/src/services/entity_changes.ts
function addEntityChange(entityName, entityId, entity) {
    const hash = calculateHash(entity)
    const changeId = generateUUID()
    
    sql.insert('entity_changes', {
        entityName,
        entityId,
        hash,
        changeId,
        componentId: config.componentId,
        instanceId: config.instanceId,
        isSynced: 0,
        utcDateChanged: now()
    })
}
```

**实体修改触发条件：**

*   笔记内容更新
*   笔记元数据变更
*   分支创建/删除/重排序
*   属性添加/移除
*   选项修改

## 同步协议

### 同步握手

**步骤 1：客户端发起同步**

```typescript
// Client sends current sync version
POST /api/sync/check
{
    "sourceId": "client-component-id",
    "maxChangeId": 12345
}
```

**步骤 2：服务器响应状态**

```typescript
// Server checks for changes
Response:
{
    "entityChanges": 567,        // Changes on server
    "maxChangeId": 12890,        // Server's max change ID
    "outstandingPushCount": 23   // Client changes not yet synced
}
```

**步骤 3：决策**

*   如果 `entityChanges > 0`：从服务器拉取变更
*   如果 `outstandingPushCount > 0`：向服务器推送变更
*   两者可以按顺序发生

### 拉取同步（服务器 → 客户端）

**客户端请求变更：**

```typescript
POST /api/sync/pull
{
    "sourceId": "client-component-id",
    "lastSyncedChangeId": 12345
}
```

**服务器响应：**

```typescript
Response:
{
    "notes": [
        { noteId: "abc", title: "New Note", ... }
    ],
    "branches": [...],
    "attributes": [...],
    "revisions": [...],
    "attachments": [...],
    "entityChanges": [
        { entityName: "notes", entityId: "abc", changeId: "...", ... }
    ],
    "maxChangeId": 12890
}
```

**客户端处理：**

1.  将实体变更应用到本地数据库
2.  更新 Froca 缓存
3.  更新本地同步版本
4.  触发 UI 刷新

### 推送同步（客户端 → 服务器）

**客户端发送变更：**

```typescript
POST /api/sync/push
{
    "sourceId": "client-component-id",
    "entities": [
        {
            "entity": {
                "noteId": "xyz",
                "title": "Modified Note",
                ...
            },
            "entityChange": {
                "changeId": "change-uuid",
                "entityName": "notes",
                ...
            }
        }
    ]
}
```

**服务器处理：**

1.  验证变更
2.  检查冲突
3.  将变更应用到数据库
4.  更新 Becca 缓存
5.  标记为已同步
6.  通过 WebSocket 广播给其他已连接的客户端

**冲突检测：**

```typescript
// Check if entity was modified on server since client's last sync
const serverEntity = becca.getNote(noteId)
const serverLastModified = serverEntity.utcDateModified

if (serverLastModified > clientSyncVersion) {
    // CONFLICT!
    resolveConflict(serverEntity, clientEntity)
}
```

## 冲突解决

### 冲突类型

**1. 内容冲突**

*   客户端和服务器同时修改了同一笔记内容
*   **解决方式**：基于 `utcDateModified` 的最后写入优先

**2. 结构冲突**

*   分支在一端被移动/删除，在另一端被修改
*   **解决方式**：墓碑记录、协调处理

**3. 属性冲突**

*   同一属性被不同方式修改
*   **解决方式**：最后写入优先

### 冲突解决策略

**最后写入优先：**

```typescript
if (clientEntity.utcDateModified > serverEntity.utcDateModified) {
    // Client wins, apply client changes
    applyClientChange(clientEntity)
} else {
    // Server wins, reject client change
    // Client will pull server version on next sync
}
```

**墓碑记录：**

*   已删除的实体在 `entity_changes` 中留下墓碑记录
*   防止已删除项目被重新同步
*   永久删除时 `isErased = 1`

### 受保护笔记同步

**挑战：** 加密内容在没有密码的情况下无法同步

**解决方案：**

1.  **加密同步**：内容以加密形式同步
2.  **哈希校验**：无需解密即可校验完整性
3.  **延迟解密**：仅在访问时解密

## 同步状态

### 连接状态

*   **已连接**：WebSocket 连接处于活动状态
*   **已断开**：未连接到同步服务器
*   **同步中**：正在主动传输数据
*   **冲突**：因冲突而暂停同步

### 实体同步状态

每个实体可以处于以下状态：

*   **已同步**：与服务器保持同步
*   **待处理**：本地变更尚未推送
*   **冲突**：检测到冲突变更

### UI 指示器

```typescript
// apps/client/src/widgets/sync_status.ts
class SyncStatusWidget {
    showSyncStatus() {
        if (isConnected && allSynced) {
            showIcon('synced')
        } else if (isSyncing) {
            showIcon('syncing-spinner')
        } else {
            showIcon('not-synced')
        }
    }
}
```

## 性能优化

### 增量同步

仅传输自上次同步以来发生变更的实体：

```
SELECT * FROM entity_changes 
WHERE id > :lastSyncedChangeId 
ORDER BY id ASC
LIMIT 1000
```

### 批处理

变更分批发送以减少往返次数：

```typescript
const BATCH_SIZE = 1000
const changes = getUnsyncedChanges(BATCH_SIZE)
await syncBatch(changes)
```

### 基于哈希的变更检测

```typescript
// Only sync if hash differs
const localHash = calculateHash(localEntity)
const serverHash = getServerHash(entityId)

if (localHash !== serverHash) {
    syncEntity(localEntity)
}
```

### 压缩

大型负载在传输前进行压缩：

```typescript
// Server sends compressed response
res.setHeader('Content-Encoding', 'gzip')
res.send(gzip(syncData))
```

## 错误处理

### 网络错误

向用户报告，同步将在间隔时间过后重试。

### 同步完整性检查

**哈希校验：**

```typescript
// Verify entity hash matches
const calculatedHash = calculateHash(entity)
const receivedHash = entityChange.hash

if (calculatedHash !== receivedHash) {
    throw new Error('Hash mismatch - data corruption detected')
}
```

**一致性检查：**

*   孤立分支检测
*   缺失父笔记
*   无效实体引用
*   循环依赖

## 同步服务器配置

### 服务器设置

**必需选项：**

```javascript
{
    "syncServerHost": "https://sync.example.com",
    "syncServerTimeout": 60000,
    "syncProxy": ""  // Optional HTTP proxy
}
```

**身份验证：**

*   用户名/密码 或
*   同步令牌（在服务器上生成）

## 同步 API 端点

位于：`apps/server/src/routes/api/sync.ts`

## WebSocket 同步更新

通过 WebSocket 进行实时同步：

```typescript
// Server broadcasts change to all connected clients
ws.broadcast('frontend-update', {
    lastSyncedPush,
    entityChanges
})

// Client receives and processed the information.
```

## 同步调度

### 自动同步

**桌面端：**

*   启动时同步
*   定期同步（可配置间隔，默认：60 秒）

**服务器端：**

*   实体修改时同步
*   通过 WebSocket 推送到已连接的客户端

### 手动同步

用户可以触发：

*   完整同步
*   立即同步
*   同步特定子树

## 故障排除

### 常见问题

**同步卡住：**

```
-- Reset sync state
UPDATE entity_changes SET isSynced = 0;
DELETE FROM options WHERE name LIKE 'sync%';
```

**哈希不匹配：**

*   检测到数据损坏
*   从备份重新同步
*   检查数据库完整性

**冲突循环：**

*   需要手动干预
*   导出冲突笔记
*   选择胜出版本
*   重新同步

## 安全注意事项

### 加密同步

*   受保护笔记以加密形式同步
*   网络上不传输明文
*   服务器无法读取受保护内容

### 身份验证

*   仅通过 HTTPS 传输用户名/密码
*   基于令牌的身份验证使用同步令牌
*   带 CSRF 保护的会话 Cookie

### 授权

*   用户只能同步自己的数据
*   不支持跨用户同步
*   同步服务器验证所有权

## 性能指标

**典型同步性能：**

*   1000 条变更：约 2-5 秒
*   10000 条变更：约 20-50 秒
*   初始完整同步（10 万条笔记）：约 5-10 分钟

**影响因素：**

*   网络延迟
*   数据库大小
*   受保护笔记数量
*   附件大小