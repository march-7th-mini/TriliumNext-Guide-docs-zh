# JSON Schema

Trilium 将某些笔记的内容存储为 JSON。程序可以使用这些 schema 在写入归档之前或读取归档之后检查此类文件：

| 文件 | 在归档中的位置 | Schema |
| --- | --- | --- |
| `!!!meta.json` | 根目录 | [元数据文件](Metadata%20file.md?bookmark=json-schema) |
| AI 对话 | 类型为 `llmChat` 的笔记的数据文件 | [AI 对话](JSON%20Schemas/AI%20chats.md) |
| 画布 | 类型为 `canvas` 的笔记的数据文件，或 MIME 类型为 `application/vnd.excalidraw+json` 的附件 | [画布](JSON%20Schemas/Canvas.md) |
| 手写 | MIME 类型为 `application/vnd.triliumnotes.handwriting+json` 的 `code` 笔记的数据文件 | [手写笔记](JSON%20Schemas/Handwriting%20notes.md) |
| 思维导图 | 类型为 `mindMap` 的笔记的数据文件 | [思维导图](JSON%20Schemas/Mind%20maps.md) |
| 关系图 | 类型为 `relationMap` 的笔记的数据文件 | [关系图](JSON%20Schemas/Relation%20maps.md) |
| 电子表格 | 类型为 `spreadsheet` 的笔记的数据文件 | [电子表格](JSON%20Schemas/Spreadsheets.md) |
| `board.json`、`table.json` 及其他 | 角色为 `viewConfig` 的附件 | [集合](JSON%20Schemas/Collections.md) |
| 库项目 | 角色为 `canvasLibraryItem` 的附件 | [库项目](JSON%20Schemas/Canvas.md?bookmark=library-items) |
| 转录 | 角色为 `transcript` 的文本笔记的附件 | [转录](JSON%20Schemas/Transcripts%20and%20icon%20packs.md?bookmark=transcript) |
| 图标包 | 带有标签 `#iconPack` 的笔记的数据文件 | [图标包](JSON%20Schemas/Transcripts%20and%20icon%20packs.md?bookmark=icon-pack) |
| `search-index.json` | [静态网站](Static%20website.md)的根目录 | [搜索索引](Static%20website.md?bookmark=the-search-index) |

以下规则适用于所有这些 schema：

*   schema 使用 JSON Schema draft 2020-12。它们描述的是 Trilium v0.109.0 可以无问题读取的文件。来自旧版本的文件可能缺少某个必填字段，因此读取器不得以此为由拒绝该文件。
*   它们接受未描述的字段，因为每个版本的 Trilium 都可能添加一些字段。读取器必须忽略此类字段，而修改文件的程序必须保留它们。只有元数据的 schema 会拒绝这些字段。
*   从未编辑过的笔记具有空的数据文件，它不是有效的 JSON。读取器在解析文件之前必须检查这种情况。
*   某些字符必须[以导入时能够找到的形式](Links%20in%20an%20archive.md?bookmark=characters-in-json-files)写入。

schema 只检查形式。各页面还列出了 schema 无法检查的规则。