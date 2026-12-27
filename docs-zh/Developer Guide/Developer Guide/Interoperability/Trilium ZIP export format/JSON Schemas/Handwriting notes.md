# 手写笔记

手写笔记的数据文件是一幅包含墨迹、图片和文本框的绘图。该笔记的类型为 `code`，MIME 类型为 `application/vnd.triliumnotes.handwriting+json`。从未使用过的笔记其文件为空。

## 示例

```json
{
  "version": 4,
  "paper": "grid",
  "layout": "pages",
  "view": { "x": 397, "y": 420, "zoom": 1 },
  "pdfs": ["api/attachments/SeedCatalog1/open"],
  "sheets": [
    [794, 1123, 0, 0],
    [1122.5, 793.7]
  ],
  "objects": [
    {
      "o": "image", "id": "Vb3kQ8sLx1", "at": 1795003200000,
      "url": "api/attachments/LeafPhoto123/image/tomato%20leaf.png",
      "x": 440, "y": 60, "w": 300, "h": 200, "r": -4.5, "c": [0.1, 0, 0.75, 1]
    },
    {
      "id": "h4Kq9ZtB2x", "at": 1795003214500, "t": "h", "c": "#ffeb3b", "w": 30,
      "p": [780, 1100, 128, 1050, 6, 0, 1000, -8, 0]
    },
    {
      "id": "mT7cW0yRe5", "at": 1795003219800, "c": "#1971c2", "w": 4,
      "p": [900, 1900, 90, 40, 60, 45, 45, 70, 30, 50, -80, -10, 70, -130, -35, 85, -145, -40]
    },
    {
      "id": "a9XnJ2fDu6", "at": 1795003225100, "w": 3, "s": 1,
      "p": [3130, 2060, 128, 240, 8, 0, 230, -6, 0, 240, 10, 0]
    },
    {
      "o": "text", "id": "pL5gH1zSo8", "at": 1795003240000,
      "x": 122, "y": 170, "w": 300, "s": 24,
      "html": "<p>Sow tomatoes in <strong>March</strong></p>"
    },
    {
      "o": "note", "id": "Yc6uE4vNi3", "at": 1795003260000, "noteId": "Tomato123456",
      "x": 157, "y": 1200, "w": 480, "h": 320
    }
  ]
}
```

## 模式无法检查的规则

*   如果某个对象有 `r`，则 `version` 至少为 3；如果某张图片有 `c`，则为 4。否则为 2。
*   每个对象都有不同的 `id`。
*   在 `p` 中，前三个值是一个点。之后每组三个值都是相对于前一个点的差值。值的数量是三的倍数。
*   Trilium 在绘制笔画时会对其进行平滑处理。如果曲线上的点间距超过约 2 个单位（在 `p` 中为 20），墨迹会明显偏离这些点。
*   如果写入者的数据没有压力信息，可以为第一个点写入压力 128，之后所有差值写入 0，且不带 `s`。此时笔画各处宽度均为 `w`。
*   `url` 和 `pdfs` 指向同一笔记的附件。`/image/` 之后的部分是附件的标题，经过百分号编码。
*   导入[不会替换](../Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)显示笔记的框的 `noteId` 中的标识符。它会替换 `url`、`pdfs` 以及文本框链接中的标识符。
*   工作表的第三个值是 `pdfs` 中的索引，第四个是该 PDF 文件所具有的页码。
*   文件中的 `/`、`&` 和引号采用[导入所能识别的形式](../Links%20in%20an%20archive.md?bookmark=characters-in-json-files)。

## 模式

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Content of a Trilium handwriting note",
  "description": "Lengths are in CSS pixels at 100% zoom, except in the `p` of a stroke.",
  "type": "object",
  "properties": {
    "version": {
      "type": "integer",
      "description": "2, or 3 with a rotated object, or 4 with a cropped image.",
      "maximum": 4,
      "default": 2
    },
    "paper": {
      "type": "string",
      "enum": ["ruled", "grid", "dots", "isometric_grid", "isometric_dots", "blank"],
      "default": "ruled"
    },
    "layout": {
      "type": "string",
      "description": "A column of sheets, or a canvas without bounds.",
      "enum": ["pages", "infinite"],
      "default": "pages"
    },
    "view": {
      "type": "object",
      "description": "What the note shows when it opens: the point in the middle, and the zoom.",
      "properties": {
        "x": { "type": "number" },
        "y": { "type": "number" },
        "zoom": { "type": "number", "description": "1 for 100%.", "exclusiveMinimum": 0 }
      },
      "required": ["x", "y", "zoom"]
    },
    "pdfs": {
      "type": "array",
      "description": "The PDF attachments of this note whose pages lie on its sheets.",
      "items": { "type": "string", "pattern": "^api/attachments/[a-zA-Z0-9_]+/open$" }
    },
    "sheets": {
      "type": "array",
      "description": "The first sheets, from the top. All sheets after them are A4 (794 by 1123).",
      "items": { "$ref": "#/$defs/sheet" },
      "maxItems": 10000
    },
    "objects": {
      "type": "array",
      "description": "The strokes, images and boxes, from bottom to top within each kind.",
      "items": { "$ref": "#/$defs/object" }
    }
  },
  "$defs": {
    "sheet": {
      "type": "array",
      "description": "The width and the height, then the PDF and its page on the sheet, if any.",
      "prefixItems": [
        { "$ref": "#/$defs/sheetSide" },
        { "$ref": "#/$defs/sheetSide" },
        { "type": "integer", "description": "The index of the PDF in `pdfs`.", "minimum": 0 },
        { "type": "integer", "description": "The page, from 0.", "minimum": 0, "maximum": 9999 }
      ],
      "minItems": 2,
      "if": { "minItems": 3 },
      "then": { "minItems": 4 }
    },
    "sheetSide": { "type": "number", "minimum": 16, "maximum": 20000 },
    "size": { "type": "number", "exclusiveMinimum": 0 },
    "object": {
      "type": "object",
      "properties": {
        "o": {
          "type": "string",
          "description": "`image`, `text` or `note`. A stroke has none. Trilium hides other kinds."
        },
        "id": { "type": "string", "description": "Unique in the note." },
        "at": {
          "type": "number",
          "description": "When the object was made, in milliseconds since 1970-01-01 UTC."
        }
      },
      "allOf": [
        {
          "if": { "not": { "required": ["o"] } },
          "then": { "$ref": "#/$defs/stroke" }
        },
        {
          "if": { "properties": { "o": { "const": "image" } }, "required": ["o"] },
          "then": { "$ref": "#/$defs/image" }
        },
        {
          "if": { "properties": { "o": { "const": "text" } }, "required": ["o"] },
          "then": { "$ref": "#/$defs/textBox" }
        },
        {
          "if": { "properties": { "o": { "const": "note" } }, "required": ["o"] },
          "then": { "$ref": "#/$defs/noteBox" }
        }
      ]
    },
    "stroke": {
      "type": "object",
      "properties": {
        "t": {
          "type": "string",
          "description": "The highlighter. The pen has no `t`.",
          "const": "h"
        },
        "c": {
          "type": "string",
          "description": "A CSS color. A stroke without one has the text color of the theme.",
          "minLength": 1
        },
        "w": {
          "type": "number",
          "description": "The width at a pressure of one half.",
          "exclusiveMinimum": 0,
          "maximum": 60,
          "default": 3
        },
        "s": {
          "type": "integer",
          "description": "1 when the width follows the speed of the stroke, not the pressure.",
          "enum": [0, 1]
        },
        "k": {
          "type": "integer",
          "description": "How much the pressure changes the width, in percent.",
          "minimum": 0,
          "maximum": 100,
          "default": 60
        },
        "g": {
          "type": "string",
          "description": "The same for all pieces of a highlighter stroke that the eraser cut.",
          "minLength": 1
        },
        "p": {
          "type": "array",
          "description": "Triples of x, y and pressure. After the first, each holds the changes.",
          "items": { "type": "number", "description": "x, y in tenths, pressure of 0 to 255." },
          "minItems": 3
        }
      },
      "required": ["p"]
    },
    "image": {
      "type": "object",
      "properties": {
        "url": {
          "type": "string",
          "description": "An image attachment of this note, by its ID and its title.",
          "pattern": "^api/attachments/[a-zA-Z0-9_]+/image/[^/?#]*$"
        },
        "x": { "type": "number" },
        "y": { "type": "number" },
        "w": { "$ref": "#/$defs/size" },
        "h": { "$ref": "#/$defs/size" },
        "r": {
          "type": "number",
          "description": "The rotation around the middle, in degrees clockwise."
        },
        "c": {
          "type": "array",
          "description": "The part of the picture to show, in shares of its width and height.",
          "prefixItems": [
            { "type": "number", "description": "x", "minimum": 0, "exclusiveMaximum": 1 },
            { "type": "number", "description": "y", "minimum": 0, "exclusiveMaximum": 1 },
            { "type": "number", "description": "width", "exclusiveMinimum": 0, "maximum": 1 },
            { "type": "number", "description": "height", "exclusiveMinimum": 0, "maximum": 1 }
          ],
          "minItems": 4,
          "maxItems": 4
        }
      },
      "required": ["url", "x", "y", "w", "h"]
    },
    "textBox": {
      "type": "object",
      "properties": {
        "x": { "type": "number" },
        "y": { "type": "number" },
        "w": { "$ref": "#/$defs/size" },
        "s": {
          "$ref": "#/$defs/size",
          "description": "The font size, clamped to 4 to 400. Without one, that of text notes."
        },
        "r": {
          "type": "number",
          "description": "The rotation around the top left corner, in degrees clockwise."
        },
        "html": { "type": "string", "description": "The text, in the HTML of text notes." }
      },
      "required": ["x", "y", "w", "html"]
    },
    "noteBox": {
      "type": "object",
      "properties": {
        "noteId": {
          "type": "string",
          "description": "The note that the box shows.",
          "pattern": "^[a-zA-Z0-9_]+$"
        },
        "x": { "type": "number" },
        "y": { "type": "number" },
        "w": { "$ref": "#/$defs/size" },
        "h": { "$ref": "#/$defs/size" },
        "r": {
          "type": "number",
          "description": "The rotation around the top left corner, in degrees clockwise."
        }
      },
      "required": ["noteId", "x", "y", "w", "h"]
    }
  }
}
```