# 元数据文件

`!!!meta.json` 是位于归档根目录下的一个 UTF-8 编码的 JSON 文件。它描述笔记树，包括笔记的类型、属性和顺序，并列出包含每个笔记内容和附件的文件。本页介绍 `formatVersion` 2，即 Trilium v0.109.0 写入和读取的版本。如果没有此文件，Trilium 会将归档视为[一个普通 ZIP 文件](Importing%20an%20archive.md?bookmark=archives-without-metadata)。

## 结构

```mermaid
classDiagram
    direction LR
    class Metadata {
        formatVersion
        appVersion
        files
    }
    class Note {
        noteId
        title, type, mime, format
        notePosition, prefix, isExpanded
        dataFileName, dirFileName
        attributes, attachments, children
    }
    class Clone {
        isClone: true
        noteId, title, prefix
        notePosition, dataFileName
    }
    class ExtraFile {
        noImport: true
        dataFileName
    }
    class Attribute {
        type, name, value
        isInheritable, position
    }
    class Attachment {
        attachmentId
        title, role, mime, position
        dataFileName
    }
    Metadata *-- "1" Note : files
    Metadata *-- "0..*" ExtraFile : files
    Note *-- "0..*" Note : children
    Note *-- "0..*" Clone : children
    Note *-- "0..*" ExtraFile : children
    Note *-- "0..*" Attribute : attributes
    Note *-- "0..*" Attachment : attachments
    Clone ..> Note : the same noteId
```

`files` 是树的顶层：导出的笔记（本页称之为*顶层笔记*），以及其后的额外文件。笔记的 `children` 是下一层级。这两个数组中的每个对象都是以下三种之一：

| 种类 | 识别方式 | 含义 |
| --- | --- | --- |
| 额外文件 | `noImport` 为 `true` | 不属于任何笔记的文件，例如[浏览器的起始页](Archive%20layout.md?bookmark=files-for-a-browser) |
| 克隆对象 | `isClone` 为 `true` | 一个笔记的又一个分支，该笔记的笔记对象位于归档的其他位置 |
| 笔记对象 | 两者皆非 | 一个笔记，以及属于它的一切 |

Trilium 按照它显示笔记的顺序写入 `children`。导入时遵循 `notePosition`，而不是数组的顺序。在 Trilium 生成的归档中，当从上到下读取树时，克隆对象总是出现在具有相同 `noteId` 的笔记对象之后。导入仅在[ZIP 文件的条目](Archive%20layout.md?bookmark=entry-order)方面需要此顺序。

在下表中，*必需*列显示写入者是否必须写入该字段。对于可选字段，它还显示当字段缺失时导入所采用的值。[JSON Schema](#json-schema) 更为严格，因此能发现更多错误：它还要求笔记的 `title` 和 `type`、每个文本笔记的 `format` 以及标签的 `value`。除非描述中说明何时不写入，否则 Trilium 本身会写入每个字段。

## 顶层字段

| 字段 | 类型 | 必需 | 内容 |
| --- | --- | --- | --- |
| `formatVersion` | 整数 | 是 | 格式版本：`2`。导入不读取它，但其他读取器会读取。 |
| `appVersion` | 字符串 | 否 | Trilium 的版本，例如 `0.109.0`。其他程序可以写入自己的名称和版本。 |
| `files` | 数组 | 是 | 顶层笔记，以及其后的额外文件。JSON Schema 在此处只接受一个笔记。 |

## 笔记对象

| 字段 | 类型 | 必需 | 内容 |
| --- | --- | --- | --- |
| `isClone` | 布尔值 | 否，`false` | `false` |
| `noteId` | 字符串 | 是 | 笔记的[标识符](#identifiers) |
| `notePath` | 字符串数组 | 否 | 从顶层笔记到本笔记的标识符。导入不读取它。 |
| `title` | 字符串 | 否，[文件名](Importing%20an%20archive.md?bookmark=archives-without-metadata) | 标题，可以为空。Trilium 无法读取的[受保护笔记](Note%20content.md?bookmark=protected-notes)的标题为 `[protected]`。 |
| `notePosition` | 整数 | 否，位于父笔记已有笔记之后 | 笔记在其父笔记的子项中的排序键，按升序排列。可以为负数。导入对顶层笔记忽略此字段。 |
| `prefix` | 字符串或 `null` | 否，无前缀 | [分支前缀](https://docs.triliumnotes.org/user-guide/concepts/notes/cloning/branch-prefix)，Trilium 在此父笔记下显示于标题之前 |
| `isExpanded` | 布尔值 | 否，`false` | 树是否显示该笔记的子项 |
| `type` | 字符串 | 否，`text` | [笔记类型](Note%20content.md?bookmark=note-types) |
| `mime` | 字符串 | 是 | 内容的 MIME 类型。对于没有内容的类型，为空字符串。 |
| `attributes` | 数组 | 否，无属性 | 笔记自身的标签和关系，以[属性对象](#attribute-objects)表示。笔记继承的属性不在此列表中。 |
| `format` | 字符串 | 对于 Markdown 格式的文本笔记为必需。其他文本笔记为 `html`。 | 文本笔记数据文件的格式：`html` 或 `markdown`。Trilium 仅为文本笔记写入此字段。JSON Schema 要求每个文本笔记都有此字段，并拒绝其他所有类型使用此字段。使用 `markdown` 时，导入也会将大多数其他类型的内容转换为 HTML。 |
| `dataFileName` | 字符串 | 对于没有子项的笔记为必需。如果字段在具有子项的笔记中缺失，则该笔记导入时没有内容。 | [数据文件](Archive%20layout.md?bookmark=files-and-folders-of-a-note)的名称。文件可以为空。当笔记有子项但没有内容时，或者当 Trilium 无法读取受保护笔记时，Trilium 会省略此字段。 |
| `attachments` | 数组 | 否，无附件 | [附件对象](#attachment-objects)。Trilium 按 `attachmentId` 排序，但其顺序没有意义。 |
| `dirFileName` | 字符串 | 与 `children` 一起 | 包含子项文件的[文件夹](Archive%20layout.md?bookmark=files-and-folders-of-a-note)的名称。只有具有子项的笔记才有此字段。 |
| `children` | 数组 | 否，无子项 | 树的下一层级。只有具有子项的笔记才有此字段。如果导出省略了所有子项，则列表为空。 |

## 克隆对象

| 字段 | 类型 | 必需 | 内容 |
| --- | --- | --- | --- |
| `isClone` | 布尔值 | 是 | `true` |
| `noteId` | 字符串 | 是 | 笔记对象的 `noteId` |
| `notePath` | 字符串数组 | 否 | 从顶层笔记到本克隆的标识符 |
| `title` | 字符串 | 否 | 笔记的标题 |
| `prefix` | 字符串或 `null` | 否，无前缀 | 克隆的分支前缀 |
| `notePosition` | 整数 | 否，但推荐 | 克隆在其父笔记的子项中的排序键，按升序排列。Trilium 不为克隆写入此字段。如果没有此字段，克隆[可能位于错误的位置](Writing%20an%20archive.md?bookmark=positions-of-notes-and-clones)。 |
| `isExpanded` | 布尔值 | 否，`false` | 树是否显示克隆下方的子项。Trilium 不为克隆写入此字段。 |
| `dataFileName` | 字符串 | 是 | [克隆文件](Archive%20layout.md?bookmark=clones)的名称 |
| `type`、`format` | 字符串 | 否 | 它们描述克隆文件而非笔记，因此 `type` 始终为 `text` |

笔记的属性、附件和子项仅存在于其笔记对象中。克隆对象永远没有 `children`，尽管 Trilium 在克隆下方显示相同的子项。

## 额外文件

| 字段 | 类型 | 必需 | 内容 |
| --- | --- | --- | --- |
| `noImport` | 布尔值 | 是 | `true` |
| `dataFileName` | 字符串 | 是 | 文件的名称 |

写入者可以用此类对象添加自己的文件，例如 `README.txt`。对于根目录下的文件，对象位于 `files` 中。对于笔记文件夹中的文件，对象位于该笔记的 `children` 中。额外文件不能位于自己的文件夹中：对于 `assets/logo.png`，导入会为文件夹和文件创建笔记。

## 属性对象

| 字段 | 类型 | 必需 | 内容 |
| --- | --- | --- | --- |
| `type` | 字符串 | 是 | `label` 或 `relation` |
| `name` | 字符串 | 是 | 名称，不含 Trilium 显示在其前的 `#` 或 `~`。名称以 `label:` 或 `relation:` 开头的标签是另一个属性的[定义](https://docs.triliumnotes.org/user-guide/advanced-usage/attributes/promoted-attributes)。 |
| `value` | 字符串 | 对于关系为必需。没有值的标签获得空值。 | 标签的值，或关系目标的 `noteId` |
| `isInheritable` | 布尔值 | 否，`false` | 此笔记下方的笔记是否[继承](https://docs.triliumnotes.org/user-guide/advanced-usage/attributes/attribute-inheritance)该属性 |
| `position` | 整数 | 否，但属性的顺序可能改变 | 笔记属性中的排序键。数组的顺序没有意义。 |

[属性](Importing%20an%20archive.md?bookmark=attributes)列出了导出省略的内容以及导入更改的内容。

## 附件对象

| 字段 | 类型 | 必需 | 内容 |
| --- | --- | --- | --- |
| `attachmentId` | 字符串 | 是 | 附件的[标识符](#identifiers) |
| `title` | 字符串 | 是 | 标题，通常是文件名，例如 `seedling.png` |
| `role` | 字符串 | 是 | 附件的用途：`image`、`file` 或[笔记类型的角色](Note%20content.md?bookmark=attachments) |
| `mime` | 字符串 | 是 | MIME 类型 |
| `position` | 整数 | 否，位于笔记已有附件之后 | 笔记附件中的排序键 |
| `dataFileName` | 字符串 | 是 | 包含内容的文件的名称，与笔记的数据文件位于同一文件夹中 |

## 标识符

`noteId` 和 `attachmentId` 连接归档的各个部分。关系、克隆对象和[某些链接](Links%20in%20an%20archive.md?bookmark=links-in-text-notes)通过标识符指定笔记。

标识符来自创建归档的文档。大多数标识符有 12 个字母和数字。标识符可以包含 4 到 128 个来自 `A-Z`、`a-z`、`0-9` 和 `_` 的字符。请使用随机字符，因为导入对少数词语（例如 `constructor`）会失败。

`root` 是每个文档顶部的笔记，以 `_` 开头的标识符属于[Trilium 自行创建的笔记](https://docs.triliumnotes.org/user-guide/advanced-usage/hidden-notes)。关系可以引用这样的笔记，即使该笔记不在归档中。然而，[安全导入](Importing%20an%20archive.md?bookmark=safe-import)会省略对 `root` 的关系。对于归档外的其他笔记，请参见[属性](Importing%20an%20archive.md?bookmark=attributes)。

标识符在归档之外没有意义。导入会[替换所有标识符](Importing%20an%20archive.md?bookmark=new-identifiers)。

## 查找路径对应的对象

[从树开始](Reading%20an%20archive.md?bookmark=reading-the-tree-of-notes)的读取器已经拥有每个对象的完整路径。它可以将这些路径写入表中，并在其中查找路径对应的对象。这也适用于[同名文件夹](Reading%20an%20archive.md?bookmark=objects-with-the-same-path)。

导入则从文件开始，按以下步骤查找每个路径对应的对象：

1.  移除路径开头和结尾的 `/`。在其余部分的每个 `/` 处分割，并以元数据的 `files` 作为初始列表。
2.  对于路径的每个部分，在列表中查找第一个 `dataFileName` 或 `dirFileName` 与该部分匹配的对象。对于下一部分，此对象的 `children` 即为列表。
3.  如果没有对象匹配最后一部分，则在列表中所有笔记对象的 `attachments` 中搜索此 `dataFileName`。此时路径指向一个附件文件。
4.  如果没有任何匹配，则该文件不在元数据中。

比较区分大小写。

## 示例

这是[示例](../Trilium%20ZIP%20export%20format.md?bookmark=the-garden-example)的元数据，换行比文件中少：

```json
{
    "formatVersion": 2,
    "appVersion": "0.109.0",
    "files": [
        {
            "isClone": false,
            "noteId": "Garden123456",
            "notePath": [ "Garden123456" ],
            "title": "Garden",
            "notePosition": 10,
            "prefix": null,
            "isExpanded": false,
            "type": "text",
            "mime": "text/html",
            "attributes": [
                {
                    "type": "label",
                    "name": "iconClass",
                    "value": "bx bx-leaf",
                    "isInheritable": false,
                    "position": 10
                }
            ],
            "format": "html",
            "dataFileName": "Garden.html",
            "attachments": [],
            "dirFileName": "Garden",
            "children": [
                {
                    "isClone": false,
                    "noteId": "Plants123456",
                    "notePath": [ "Garden123456", "Plants123456" ],
                    "title": "Plants",
                    "notePosition": 10,
                    "prefix": null,
                    "isExpanded": true,
                    "type": "text",
                    "mime": "text/html",
                    "attributes": [
                        {
                            "type": "label",
                            "name": "label:sunlight",
                            "value": "promoted,single,text",
                            "isInheritable": true,
                            "position": 10
                        }
                    ],
                    "format": "html",
                    "attachments": [],
                    "dirFileName": "Plants",
                    "children": [
                        {
                            "isClone": false,
                            "noteId": "Tomato123456",
                            "notePath": [ "Garden123456", "Plants123456", "Tomato123456" ],
                            "title": "Tomato",
                            "notePosition": 10,
                            "prefix": null,
                            "isExpanded": false,
                            "type": "text",
                            "mime": "text/html",
                            "attributes": [
                                {
                                    "type": "label",
                                    "name": "sunlight",
                                    "value": "full",
                                    "isInheritable": false,
                                    "position": 10
                                }
                            ],
                            "format": "html",
                            "dataFileName": "Tomato.html",
                            "attachments": [
                                {
                                    "attachmentId": "Photo1234567",
                                    "title": "seedling.png",
                                    "role": "image",
                                    "mime": "image/png",
                                    "position": 10,
                                    "dataFileName": "Tomato_seedling.png"
                                }
                            ]
                        },
                        {
                            "isClone": false,
                            "noteId": "Basil1234567",
                            "notePath": [ "Garden123456", "Plants123456", "Basil1234567" ],
                            "title": "Basil",
                            "notePosition": 20,
                            "prefix": null,
                            "isExpanded": false,
                            "type": "text",
                            "mime": "text/html",
                            "attributes": [
                                {
                                    "type": "relation",
                                    "name": "companion",
                                    "value": "Tomato123456",
                                    "isInheritable": false,
                                    "position": 10
                                }
                            ],
                            "format": "html",
                            "dataFileName": "Basil.html",
                            "attachments": []
                        }
                    ]
                },
                {
                    "isClone": false,
                    "noteId": "Water1234567",
                    "notePath": [ "Garden123456", "Water1234567" ],
                    "title": "Watering plan",
                    "notePosition": 20,
                    "prefix": null,
                    "isExpanded": false,
                    "type": "code",
                    "mime": "application/json",
                    "attributes": [],
                    "dataFileName": "Watering plan.json",
                    "attachments": []
                },
                {
                    "isClone": true,
                    "noteId": "Tomato123456",
                    "notePath": [ "Garden123456", "Tomato123456" ],
                    "title": "Tomato",
                    "prefix": "2026",
                    "dataFileName": "2026 - Tomato.clone.html",
                    "type": "text",
                    "format": "html"
                }
            ]
        },
        { "noImport": true, "dataFileName": "navigation.html" },
        { "noImport": true, "dataFileName": "index.html" },
        { "noImport": true, "dataFileName": "style.css" }
    ]
}
```

## JSON Schema

下面的 schema 使用 JSON Schema draft 2020-12，专为写入者创建的元数据而设计。Trilium v0.109.0 的元数据也是有效的，除了少数[不规则归档](Reading%20an%20archive.md?bookmark=irregular-archives)，例如具有空 `dirFileName` 的情况。

除了额外文件的对象外，schema 拒绝本页未列出的字段。然而，读取器必须忽略未知字段。schema 无法比较不同位置的值：[检查清单](Writing%20an%20archive.md?bookmark=checklist)列出了其他条件。

```json
{
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "title": "Metadata of a Trilium ZIP export (!!!meta.json)",
    "type": "object",
    "required": [ "formatVersion", "files" ],
    "additionalProperties": false,
    "properties": {
        "formatVersion": { "const": 2 },
        "appVersion": {
            "description": "The version of Trilium, or of the program, that wrote the archive.",
            "type": "string"
        },
        "files": {
            "description": "The top note, and after it the extra files.",
            "type": "array",
            "minItems": 1,
            "prefixItems": [ { "$ref": "#/$defs/note" } ],
            "items": { "$ref": "#/$defs/extraFile" }
        }
    },
    "$defs": {
        "treeObject": {
            "type": "object",
            "if": { "$ref": "#/$defs/isExtraFile" },
            "then": { "$ref": "#/$defs/extraFile" },
            "else": {
                "if": { "$ref": "#/$defs/isCloneObject" },
                "then": { "$ref": "#/$defs/clone" },
                "else": { "$ref": "#/$defs/note" }
            }
        },
        "isExtraFile": {
            "type": "object",
            "required": [ "noImport" ],
            "properties": { "noImport": { "const": true } }
        },
        "isCloneObject": {
            "type": "object",
            "required": [ "isClone" ],
            "properties": { "isClone": { "const": true } }
        },
        "note": {
            "description": "A note, with everything that belongs to it.",
            "type": "object",
            "required": [ "noteId", "title", "type", "mime" ],
            "additionalProperties": false,
            "properties": {
                "isClone": { "const": false },
                "noteId": { "$ref": "#/$defs/entityId" },
                "notePath": { "$ref": "#/$defs/notePath" },
                "title": { "type": "string" },
                "notePosition": { "$ref": "#/$defs/notePosition" },
                "prefix": { "$ref": "#/$defs/prefix" },
                "isExpanded": { "type": "boolean" },
                "type": {
                    "enum": [
                        "text", "code", "file", "image", "search", "noteMap", "relationMap", "render",
                        "canvas", "mermaid", "book", "webView", "mindMap", "spreadsheet", "llmChat",
                        "plugin", "launcher", "doc", "contentWidget"
                    ]
                },
                "mime": { "type": "string" },
                "attributes": { "type": "array", "items": { "$ref": "#/$defs/attribute" } },
                "format": { "$ref": "#/$defs/format" },
                "dataFileName": { "$ref": "#/$defs/fileName" },
                "attachments": { "type": "array", "items": { "$ref": "#/$defs/attachment" } },
                "dirFileName": { "$ref": "#/$defs/fileName" },
                "children": { "type": "array", "items": { "$ref": "#/$defs/treeObject" } }
            },
            "dependentRequired": {
                "children": [ "dirFileName" ],
                "dirFileName": [ "children" ]
            },
            "anyOf": [
                { "required": [ "dataFileName" ] },
                { "required": [ "dirFileName" ] },
                {
                    "description": "A protected note without children, exported without its content.",
                    "properties": { "title": { "const": "[protected]" } }
                }
            ],
            "if": { "properties": { "type": { "const": "text" } } },
            "then": { "required": [ "format" ] },
            "else": { "properties": { "format": false } }
        },
        "clone": {
            "description": "Another branch of a note that has its own object elsewhere.",
            "type": "object",
            "required": [ "isClone", "noteId", "dataFileName" ],
            "additionalProperties": false,
            "properties": {
                "isClone": { "const": true },
                "noteId": { "$ref": "#/$defs/entityId" },
                "notePath": { "$ref": "#/$defs/notePath" },
                "title": { "type": "string" },
                "notePosition": { "$ref": "#/$defs/notePosition" },
                "prefix": { "$ref": "#/$defs/prefix" },
                "isExpanded": { "type": "boolean" },
                "type": { "const": "text" },
                "format": { "$ref": "#/$defs/format" },
                "dataFileName": { "$ref": "#/$defs/fileName" }
            }
        },
        "extraFile": {
            "description": "A file that the import skips.",
            "type": "object",
            "required": [ "noImport", "dataFileName" ],
            "properties": {
                "noImport": { "const": true },
                "dataFileName": { "type": "string", "minLength": 1 }
            }
        },
        "attribute": {
            "type": "object",
            "required": [ "type", "name", "value" ],
            "additionalProperties": false,
            "properties": {
                "type": { "enum": [ "label", "relation" ] },
                "name": {
                    "description": "Letters and digits of any script, _ and :. The pattern only finds wrong ASCII characters.",
                    "type": "string",
                    "pattern": "^[^\\s!-/;-@\\[-^`{-~]+$"
                },
                "value": { "type": "string" },
                "isInheritable": { "type": "boolean" },
                "position": { "type": "integer" }
            },
            "if": { "properties": { "type": { "const": "relation" } } },
            "then": { "properties": { "value": { "$ref": "#/$defs/entityId" } } }
        },
        "attachment": {
            "type": "object",
            "required": [ "attachmentId", "title", "role", "mime", "dataFileName" ],
            "additionalProperties": false,
            "properties": {
                "attachmentId": { "$ref": "#/$defs/entityId" },
                "title": { "$ref": "#/$defs/notBlank" },
                "role": { "$ref": "#/$defs/notBlank" },
                "mime": { "$ref": "#/$defs/notBlank" },
                "position": { "type": "integer" },
                "dataFileName": { "$ref": "#/$defs/fileName" }
            }
        },
        "entityId": {
            "description": "The ID of a note or of an attachment.",
            "type": "string",
            "pattern": "^[A-Za-z0-9_]{4,128}$"
        },
        "notePath": {
            "description": "The note IDs from the top note to this one, both included.",
            "type": "array",
            "items": { "$ref": "#/$defs/entityId" },
            "minItems": 1
        },
        "notePosition": {
            "description": "Sorts the notes of one folder, in ascending order.",
            "type": "integer"
        },
        "prefix": {
            "description": "The branch prefix, or null.",
            "type": [ "string", "null" ]
        },
        "format": {
            "description": "The format of the data file of a text note.",
            "enum": [ "html", "markdown" ]
        },
        "fileName": {
            "description": "The name of a file or folder, without its path. At most 255 bytes in UTF-8.",
            "type": "string",
            "minLength": 1,
            "maxLength": 255,
            "pattern": "^[^/\\\\]+$"
        },
        "notBlank": { "type": "string", "pattern": "\\S" }
    }
}
```