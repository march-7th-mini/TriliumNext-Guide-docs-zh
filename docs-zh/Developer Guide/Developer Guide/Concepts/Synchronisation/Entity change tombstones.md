# 实体变更墓碑

当实体被擦除时，它在 `entity_changes` 中的行**不会**被删除——而是被标记。`erase#setEntityChangesAsErased` 设置 `isErased = true`，刷新 `utcDateChanged`，并通过 `putEntityChangeWithForcedChange` 重新推送该行。墓碑的作用是告诉每个对等节点“这个实体已经不存在了”；如果没有它，仍然持有该实体的对等节点会直接把它推回来。

## 墓碑永远不会被回收

它们没有垃圾回收机制。没有集群范围的已确认 ID 水位线，没有 TTL，也没有压缩过程。因此 `entity_changes` 表会随着**生命周期内的删除活动**单调增长，而不是随着用户当前拥有的数据量增长。

有两件事会放大这一问题：

*   **删除会级联。** 擦除一个笔记会同时为其分支、属性和修订版本留下墓碑（`erase#eraseNotes`），因此计数跟踪的是编辑和删除量，而不是笔记数量。
*   **完整的初始同步会重放整个历史。** 新客户端会拉取每一行，包括墓碑。没有快照或引导路径可以让它从当前状态开始。

2026 年观察到的一个真实数据库，在仅约 12 000 个存活实体（1 954 个笔记、7 200 个属性、644 个附件）的情况下，持有约 165 000 条实体变更——大约 **85% 是墓碑**。

## 为什么不能简单地删除它们

`content_hash#getEntityHashes` 将该标志折叠进每个扇区的哈希中：

```
entityHashMap[sector] = (entityHashMap[sector] || "") + hash + isErased;
```

因此，已擦除的行是对等节点比较的哈希的一部分。在一个实例上删除墓碑，会使其扇区哈希与任何仍然持有它们的对等节点产生分歧，`checkContentHashes` 随后会在几乎每个扇区上失败，而 `addEntityChangesForSector` 会重新推送这些扇区的**所有**行——包括已擦除的行，因为 `putEntityChange` 会保留 `isErased`。墓碑又回来了。

手动删除墓碑只有在所有实例上同时执行时才会生效，或者服务器是唯一存活的来源且每个客户端都被清空或全新安装（新设备没有墓碑可以推回）。请先备份，并且只在所有客户端都已同步完成后再执行。这是 ID 安全的：`entity_changes` 使用 `AUTOINCREMENT` 高水位标记，因此 ID 永远不会被重用。

`notifications` 的墓碑在任何情况下都必须保留，即使在没有任何对等节点的单一实例上也是如此。`classifyRaise()` 会拒绝这样一次 raise：其事件不比其 ID 的某个已擦除代次更新；而 `packages/trilium-core/src/services/notifications/store.ts` 中的 `getErasedTimes()` 会从墓碑中读取这些代次。没有它们，生产者会再次 raise 一个已被忽略的通知，使用相同的 `id` 和 `raisedAt`。视图也会读取它们：当某个 ID 的更新代次被擦除时，`isCovered()` 会隐藏该代次。

## 内置选项无济于事

*   **`fillEntityChanges`** 执行 `DELETE FROM entity_changes WHERE isErased = 0` 并重建存活行。墓碑不受影响，而重建的行会获得新 ID，这会导致对等节点重新拉取它们。
*   **`forceFullSync`** 将 `lastSyncedPull`/`lastSyncedPush` 重置为 0 并重新拉取所有内容，包括墓碑。这会让问题更糟。

## Blob 是一个例外

同样的壁垒在 blob 上早已遇到，并在 `erase#eraseUnusedBlobs` 中做了特殊处理，它直接清除它们的变更行而不是留下墓碑：

```
// blobs are not marked as erased in entity_changes, they are just purged completely
// this is because technically every keystroke can create a new blob and there would be just too many
sql.executeMany(`DELETE FROM entity_changes WHERE entityName = 'blobs' AND entityId IN (???)`, unusedBlobIds);
```

这个例外从未被推广，因此其他实体类型仍然会累积。被移除通知的组成部分是唯一的另一个例外。

## 被移除通知的组成部分

当一个通知被移除时，它的代次会像任何其他行一样保留一个墓碑。它的标记和私有文本会连同它们的实体变更一起，在每台设备上由 `packages/trilium-core/src/services/notifications/store.ts` 中的 `deleteParts()` 删除。它们不会留下墓碑。

被移除代次的标记或私有文本仍可能从持有它的设备到达。`sync_update.ts` 不会存储它，因为它的代次已被擦除，所以这些组成部分不会回来。更多信息请参见 <a class="reference-link" href="Notifications%20in%20the%20sync%20protocol.md">同步协议中的通知</a>。

## 实际影响所在

在原生客户端上这一成本是不可见的——better-sqlite3 处理几十万行毫无怨言。它只在 WASM 目标上才是致命的（浏览器中的独立版本，以及基于它构建的 Capacitor 移动应用），在那里 SQLite 同步运行，长事务会阻塞线程。这是较新目标暴露出来的潜在债务，而非它们创造的债务。

任何真正的修复都必须解决上述哈希耦合问题。可能的方向包括：一个允许协调回收的每实例已确认 ID 水位线；一条快照/引导路径，使新客户端不必重放历史；或者将 blob 清除推广到其他高变更率的实体类型。