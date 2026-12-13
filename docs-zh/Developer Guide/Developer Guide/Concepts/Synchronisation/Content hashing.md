# 内容哈希

每个实体的变更都携带其所在行的哈希值。在一次同步运行结束时，内容检查会将每个扇区的哈希值与同步服务器上的哈希值进行比较。该检查在[检查内容](https://docs.triliumnotes.org/developer-guide/concepts/sync#checking-the-content)中描述。<a class="reference-link" href="Sync%20client%20code/Computing%20and%20comparing%20hashes.md">计算并比较哈希</a>使用 TypeScript、Kotlin、Swift、Rust 和 Python 计算这些哈希值。

## 行的哈希

表的实体类在 `hashedProperties` 中列出哈希所覆盖的值。`packages/trilium-core/src/becca/entities/abstract_becca_entity.ts` 中的 `AbstractBeccaEntity.generateHash()` 按以下步骤计算哈希：

1.  按照 `hashedProperties` 的顺序，在每个值之后写入一个 `|`。`NULL` 值写为 `null`，布尔值写为 `true` 或 `false`。
2.  对于已删除的行，追加 `|deleted`。
3.  将文本规范化为 Unicode 形式 NFC。
4.  计算以 UTF-8 写入的文本的 SHA-1 哈希，并以 Base64 编码。
5.  保留前 10 个字符。

大多数表不将其日期纳入哈希。通知表的值列在[哈希如何计算](https://docs.triliumnotes.org/developer-guide/notifications-at-the-database-level#how-the-hash-is-computed)中。

blob 是一个例外。`packages/trilium-core/src/services/blob.ts` 中的 `calculateContentHash()` 按以下步骤计算其哈希：

1.  使用 `toString()` 将存储的内容转换为文本。文本内容保持不变。在运行服务器和桌面应用的 Node.js 上，二进制内容是一个 `Buffer`。其 `toString()` 将其按 UTF-8 解码，每个无效序列用 U+FFFD 替代。
2.  写入 `blobId`、一个 `|` 和此文本。如果 `textRepresentation` 不为空，则追加一个 `|` 及其值。
3.  将文本规范化为 Unicode 形式 NFC。
4.  计算以 UTF-8 写入的文本的 SHA-1 哈希，并以 Base64 编码，保留全部 28 个字符。

该哈希来自存储的内容，而非拉取时其 Base64 形式。它也与 blob ID 不同：`blobId` 是内容 SHA-512 摘要的 Base64 的前 20 个字符，其中 `+` 用 `X` 表示，`/` 用 `Y` 表示。

例如，在 Node.js 26 上，8 个字节 `89 50 4E 47 0D 0A 1A 0A` 的 blob ID 为 `64tUiRYWcurEhWK5HkS5`，哈希为 `THW4NNumLMz7Tvf/Kdb2gYQ/Otc=`。在普通的 `Uint8Array` 中，相同的字节给出的哈希为 `TFEFWaOVlLNzDmkEcv//en2vjBI=`，因为其 `toString()` 写入的是它们的数字，即 `137,80,78,71,13,10,26,10`。

受保护笔记、修订或附件的 blob 是一个例外：其 `blobId` 来自前缀 `t$[nvQg7q)&_ENCRYPTED_?M:Bf&j3jr_` 后接未加密内容的摘要。其存储的内容是加密的，其哈希来自此加密内容。接收方保留随 blob 一起传来的 `blobId`，而不从内容计算它。

## 扇区的哈希

`packages/trilium-core/src/services/content_hash.ts` 中的 `getEntityHashes()` 按以下步骤计算每个扇区的哈希：

1.  取出 `isSynced` 为 `1` 的实体变更，`note_reordering` 的除外，按 `entityId` 排序。
2.  先按表分组，再按 `entityId` 的第一个字符（即扇区）分组。
3.  将该扇区每个实体变更的 `hash` 后接其 `isErased`（`0` 或 `1`），依次写入。
4.  将扇区的文本规范化为 Unicode 形式 NFC。
5.  计算以 UTF-8 写入的文本的 SHA-1 哈希，并以 Base64 编码。

*   已擦除行的哈希不会更新，因此其后跟随 `isErased`。
*   在计算哈希之前，每个设备会擦除其未使用的 blob 及其实体变更。擦除 blob 不会同步。
*   Trilium 仅在其实体变更发生变化后才重新计算哈希。
*   四个通知表与其他表一样进行哈希。当通知被移除时，每个设备会删除其标记及其私有文本的实体变更。它们随后会在每个设备上离开哈希。