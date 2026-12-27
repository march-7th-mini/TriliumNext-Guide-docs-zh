# 思维导图

类型为 `mindMap` 的笔记的数据文件是采用 [Mind Elixir](https://github.com/SSShooter/mind-elixir-core) 库格式的导图。

## 示例

```json
{
  "nodeData": {
    "id": "garden",
    "topic": "Garden",
    "children": [
      {
        "id": "plants",
        "topic": "Plants",
        "direction": 0,
        "children": [
          { "id": "tomato", "topic": "Tomato", "hyperLink": "#root/Tomato123456" },
          {
            "id": "basil",
            "topic": "Basil",
            "image": {
              "url": "api/attachments/BasilPhoto12/image/basil.png",
              "width": 120,
              "height": 90
            }
          }
        ]
      },
      {
        "id": "water",
        "topic": "Water",
        "direction": 1,
        "icons": ["bx bx-droplet"],
        "memo": "<p>In the morning.</p>"
      }
    ]
  },
  "direction": 2,
  "arrows": [{ "id": "arrow1", "label": "daily", "from": "water", "to": "tomato" }],
  "summaries": [
    { "id": "summary1", "label": "Good neighbors", "parent": "plants", "start": 0, "end": 1 }
  ]
}
```

## 模式无法检查的规则

*   每个节点都有不同的 `id`。箭头的 `from` 和 `to`，以及摘要的 `parent`，都是某个节点的 `id`。
*   在摘要中，`start` 不大于 `end`，且 `end` 小于 `parent` 的子节点数量。
*   图片 `url` 中的附件属于同一篇笔记。`/image/` 之后的部分是其标题，经过百分号编码。
*   导入[不会替换](../Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)指向笔记的 `hyperLink` 中的标识符。
*   该文件[以导入所查找的形式](../Links%20in%20an%20archive.md?bookmark=characters-in-json-files)包含 `/`。

## 模式

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Content of a mind map note (type mindMap)",
  "description": "The format of the library Mind Elixir, which has more fields than these.",
  "type": "object",
  "required": ["nodeData", "direction"],
  "properties": {
    "nodeData": {
      "$ref": "#/$defs/node",
      "description": "The node in the center. The other nodes are its descendants."
    },
    "direction": {
      "type": "integer",
      "description": "The side of the branches: 0 left, 1 right, 2 left and right, 3 below. Without it, the map can take over the side of another map.",
      "enum": [0, 1, 2, 3]
    },
    "arrows": {
      "type": "array",
      "items": { "$ref": "#/$defs/arrow" }
    },
    "summaries": {
      "type": "array",
      "items": { "$ref": "#/$defs/summary" }
    }
  },
  "$defs": {
    "node": {
      "type": "object",
      "required": ["id", "topic"],
      "properties": {
        "id": {
          "type": "string",
          "description": "Unique in the map.",
          "minLength": 1
        },
        "topic": { "type": "string", "description": "The text of the node." },
        "children": {
          "type": "array",
          "items": { "$ref": "#/$defs/node" }
        },
        "expanded": {
          "type": "boolean",
          "description": "false hides the children.",
          "default": true
        },
        "direction": {
          "type": "integer",
          "description": "The side of a child of the center, if the map has both: 0 left, 1 right.",
          "enum": [0, 1]
        },
        "style": {
          "type": "object",
          "description": "CSS properties, such as color, background, fontSize and fontWeight."
        },
        "branchColor": {
          "type": "string",
          "description": "The CSS color of the lines to the node and its children."
        },
        "icons": {
          "type": "array",
          "description": "Icons as CSS classes, such as bx bx-star, or emoji.",
          "items": { "type": "string" }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": ["string", "object"],
            "required": ["text"],
            "properties": {
              "text": { "type": "string" }
            }
          }
        },
        "hyperLink": {
          "type": "string",
          "description": "A web address, or #root/<noteId> for a note."
        },
        "image": { "$ref": "#/$defs/image" },
        "memo": {
          "type": "string",
          "description": "The memo of the node, as HTML. Only Trilium has this field."
        }
      }
    },
    "image": {
      "type": "object",
      "required": ["url", "width", "height"],
      "properties": {
        "url": {
          "type": "string",
          "description": "Usually api/attachments/<attachmentId>/image/<title>."
        },
        "width": { "type": "number", "exclusiveMinimum": 0 },
        "height": { "type": "number", "exclusiveMinimum": 0 },
        "fit": {
          "type": "string",
          "description": "How the image fills its box, as in the CSS property object-fit.",
          "enum": ["fill", "contain", "cover"]
        }
      }
    },
    "arrow": {
      "type": "object",
      "description": "An arrow between any two nodes.",
      "required": ["id", "from", "to"],
      "properties": {
        "id": { "type": "string", "description": "Unique among the arrows." },
        "label": { "type": "string" },
        "from": { "type": "string", "description": "The ID of the first node." },
        "to": { "type": "string", "description": "The ID of the second node." },
        "delta1": {
          "$ref": "#/$defs/offset",
          "description": "The control point of the curve near the first node."
        },
        "delta2": {
          "$ref": "#/$defs/offset",
          "description": "The control point of the curve near the second node."
        },
        "bidirectional": { "type": "boolean" },
        "style": { "type": "object" }
      }
    },
    "offset": {
      "type": "object",
      "required": ["x", "y"],
      "properties": {
        "x": { "type": "number" },
        "y": { "type": "number" }
      }
    },
    "summary": {
      "type": "object",
      "description": "A bracket around neighboring children of a node.",
      "required": ["id", "parent", "start", "end"],
      "properties": {
        "id": { "type": "string", "description": "Unique among the summaries." },
        "label": { "type": "string" },
        "parent": { "type": "string", "description": "The ID of the node with the children." },
        "start": {
          "type": "integer",
          "description": "The index of the first child, from 0.",
          "minimum": 0
        },
        "end": {
          "type": "integer",
          "description": "The index of the last child, not smaller than start.",
          "minimum": 0
        },
        "style": { "type": "object" }
      }
    }
  }
}
```