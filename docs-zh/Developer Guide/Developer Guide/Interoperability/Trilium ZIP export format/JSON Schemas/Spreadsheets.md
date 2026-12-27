# 电子表格

类型为 `spreadsheet` 的笔记的数据文件包含一个 [Univer](https://docs.univer.ai/) 格式的工作簿。

简单的表格不需要这个 JSON。类型为 `spreadsheet` 的笔记的数据文件也可以是 CSV 文件或 Excel 文件，导入时会进行转换。此时笔记的 `mime` 为 `text/csv` 或 `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`。

## 示例

```json
{
  "version": 1,
  "workbook": {
    "sheetOrder": ["plants"],
    "styles": { "head": { "bl": 1, "bg": { "rgb": "#dbeafe" } } },
    "sheets": {
      "plants": {
        "id": "plants",
        "name": "Plants",
        "cellData": {
          "0": {
            "0": { "v": "Plant", "t": 1, "s": "head" },
            "1": { "v": "Count", "t": 1, "s": "head" }
          },
          "1": {
            "0": { "v": "Tomato", "t": 1 },
            "1": { "v": 12, "t": 2 }
          },
          "2": {
            "0": { "v": "Basil", "t": 1 },
            "1": { "v": 30, "t": 2 }
          },
          "3": {
            "0": { "v": "Total", "t": 1 },
            "1": { "f": "=SUM(B2:B3)", "v": 42, "t": 2 }
          }
        }
      }
    }
  }
}
```

## 架构无法检查的规则

*   每个工作表的 `id` 与其在 `sheets` 中的键相同。`sheetOrder` 包含每个工作表的 `id`，且不包含其他内容。
*   每个为字符串的 `s` 都是 `styles` 的一个键。
*   `rowCount` 和 `columnCount` 足够容纳所有单元格。若没有它们，工作表有 1,000 行和 20 列，用户看不到其外的单元格。
*   在 `f` 中带有公式的单元格也在 `v` 中带有其结果。如果结果未知，`v` 必须缺失，而不是 `null`。如果工作簿中至少有一个公式没有 `v`，Trilium 在显示笔记时会计算所有公式，并在用户能够在此编辑笔记时存储结果。在此之前，CSV 文件和搜索对此单元格没有任何内容。如果每个公式都有 `v`，则 `null` 或错误的结果会一直保留，直到有人更改该公式所使用的单元格。
*   导入[不会替换图片的标识符](../Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)。写入者必须将图片存储为 `data:` 地址，且 `imageSourceType` 为 `BASE64`，而不是作为附件。

## 架构

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Content of a spreadsheet note (type spreadsheet)",
  "type": "object",
  "required": ["version", "workbook"],
  "properties": {
    "version": {
      "type": "integer",
      "description": "Trilium writes 1.",
      "minimum": 0
    },
    "workbook": { "$ref": "#/$defs/workbook" }
  },
  "$defs": {
    "workbook": {
      "type": "object",
      "description": "A workbook of the library Univer, which has more fields than these.",
      "required": ["sheets"],
      "properties": {
        "sheets": {
          "type": "object",
          "description": "The sheets, by ID.",
          "additionalProperties": { "$ref": "#/$defs/sheet" }
        },
        "sheetOrder": {
          "type": "array",
          "description": "The IDs of all sheets, in the order of their tabs.",
          "items": { "type": "string" },
          "uniqueItems": true
        },
        "styles": {
          "type": "object",
          "description": "The formats that cells refer to, by ID.",
          "additionalProperties": { "type": ["object", "null"] }
        },
        "resources": {
          "type": "array",
          "description": "The data of the plugins of Univer, such as images, filters and rules.",
          "items": {
            "type": "object",
            "required": ["name", "data"],
            "properties": {
              "name": { "type": "string" },
              "data": { "type": "string", "description": "JSON as text." }
            }
          }
        }
      }
    },
    "sheet": {
      "type": "object",
      "required": ["id", "name", "cellData"],
      "properties": {
        "id": { "type": "string", "description": "The same as its key." },
        "name": { "type": "string" },
        "cellData": {
          "type": "object",
          "description": "The rows, by row number from 0.",
          "propertyNames": { "$ref": "#/$defs/index" },
          "additionalProperties": {
            "type": "object",
            "description": "The cells of a row, by column number from 0.",
            "propertyNames": { "$ref": "#/$defs/index" },
            "additionalProperties": { "$ref": "#/$defs/cell" }
          }
        },
        "hidden": {
          "type": "integer",
          "description": "1 or 2 for a hidden sheet.",
          "enum": [0, 1, 2],
          "default": 0
        },
        "rowCount": { "type": "integer", "minimum": 1, "default": 1000 },
        "columnCount": { "type": "integer", "minimum": 1, "default": 20 }
      }
    },
    "index": { "type": "string", "pattern": "^(0|[1-9][0-9]*)$" },
    "cell": {
      "type": "object",
      "properties": {
        "v": {
          "type": ["string", "number", "boolean", "null"],
          "description": "The value, or the last result of the formula."
        },
        "t": {
          "type": ["integer", "null"],
          "description": "The type of v: 1 text, 2 number, 3 boolean, 4 a number kept as text.",
          "enum": [1, 2, 3, 4, null]
        },
        "f": {
          "type": ["string", "null"],
          "description": "The formula, such as =SUM(B2:B3)."
        },
        "s": {
          "type": ["string", "object", "null"],
          "description": "The ID of a style, or the style itself."
        },
        "p": {
          "type": ["object", "null"],
          "description": "The formatted text of the cell, as a document of Univer."
        }
      }
    }
  }
}
```