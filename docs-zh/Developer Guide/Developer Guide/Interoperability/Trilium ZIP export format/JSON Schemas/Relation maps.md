# 关系图

类型为 `relationMap` 的笔记的数据文件包含其他笔记在图上的位置。它们之间的连线是这些笔记的关系，并不在文件中。

## 示例

```json
{
    "notes": [
        { "noteId": "Kp7wBn3JsD9f", "x": 100, "y": 120 },
        { "noteId": "Fm4zXo8RaP6k", "x": 460, "y": 120 }
    ],
    "transform": { "x": 0, "y": 0, "scale": 1 }
}
```

元数据中此图的笔记对象有两个属性，导入时需要[替换标识符](../Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)：

```json
[
    { "type": "relation", "name": "relationMapLink", "value": "Kp7wBn3JsD9f", "isInheritable": false, "position": 10 },
    { "type": "relation", "name": "relationMapLink", "value": "Fm4zXo8RaP6k", "isInheritable": false, "position": 20 }
]
```

## schema 无法检查的规则

*   没有笔记在图上出现两次。
*   每个 `noteId` 都是归档中某条笔记的标识符，或文档中已有某条笔记的标识符。用户打开时，Trilium 会从图中移除所有其他项。

## Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Content of a relation map note (type relationMap)",
  "type": "object",
  "required": ["notes", "transform"],
  "properties": {
    "notes": {
      "type": "array",
      "description": "The notes on the map, each once. The lines are relations between them.",
      "items": { "$ref": "#/$defs/placedNote" }
    },
    "transform": {
      "type": "object",
      "description": "The part of the map that is shown when the note opens.",
      "required": ["x", "y", "scale"],
      "properties": {
        "x": {
          "type": "number",
          "description": "The place of the origin of the map, in pixels from the left of the pane."
        },
        "y": {
          "type": "number",
          "description": "The place of the origin of the map, in pixels from the top of the pane."
        },
        "scale": {
          "type": "number",
          "description": "The zoom, 1 for 100%. The editor zooms from 0.3 to 2.",
          "exclusiveMinimum": 0
        }
      }
    }
  },
  "$defs": {
    "placedNote": {
      "type": "object",
      "required": ["noteId", "x", "y"],
      "properties": {
        "noteId": {
          "type": "string",
          "description": "The ID of the note. Trilium removes the entry of an unknown note.",
          "minLength": 1
        },
        "x": {
          "type": "number",
          "description": "The left edge of its box, in pixels at a zoom of 100%."
        },
        "y": {
          "type": "number",
          "description": "The top edge of its box, in pixels at a zoom of 100%."
        },
        "title": {
          "type": "string",
          "description": "The title when the note was put on the map. Trilium ignores it."
        }
      }
    }
  }
}
```