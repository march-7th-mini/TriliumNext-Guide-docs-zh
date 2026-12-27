# 画布

类型为 `canvas` 的笔记的数据文件是一幅 [Excalidraw](https://docs.excalidraw.com/docs/codebase/json-schema) 格式的绘图。

## 示例

```json
{
  "type": "excalidraw",
  "version": 2,
  "elements": [
    {
      "id": "Kpt2xzHbTzhpZENGY434m", "type": "rectangle", "x": 0, "y": 0, "width": 240, "height": 120, "angle": 0,
      "strokeColor": "#1e1e1e", "backgroundColor": "#b2f2bb", "fillStyle": "solid",
      "strokeWidth": 2, "strokeStyle": "solid", "roughness": 1, "opacity": 100, "seed": 1,
      "roundness": null, "groupIds": [], "frameId": null, "boundElements": [], "locked": false, "version": 1,
      "link": "root/Plants123456"
    },
    {
      "id": "67y9Cmd0a51tcA3a7okGy", "type": "text", "x": 20, "y": 20, "width": 100, "height": 25, "angle": 0,
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent", "fillStyle": "solid",
      "strokeWidth": 2, "strokeStyle": "solid", "roughness": 1, "opacity": 100, "seed": 1,
      "roundness": null, "groupIds": [], "frameId": null, "boundElements": [], "locked": false, "version": 1,
      "link": null, "text": "Tomatoes", "originalText": "Tomatoes", "fontSize": 20,
      "fontFamily": 5, "lineHeight": 1.25, "textAlign": "left", "verticalAlign": "top",
      "containerId": null, "autoResize": true
    },
    {
      "id": "EjKF42fjLihih9h9y0IlH", "type": "image", "x": 280, "y": 0, "width": 160, "height": 120, "angle": 0,
      "strokeColor": "transparent", "backgroundColor": "transparent", "fillStyle": "solid",
      "strokeWidth": 2, "strokeStyle": "solid", "roughness": 1, "opacity": 100, "seed": 1,
      "roundness": null, "groupIds": [], "frameId": null, "boundElements": [], "locked": false, "version": 1,
      "link": null, "fileId": "4ba4505f000e7837cabf8ffbabe1570faa4d2536", "status": "saved", "scale": [1, 1], "crop": null
    }
  ],
  "files": {},
  "appState": { "scrollX": 100, "scrollY": 100, "zoom": { "value": 1 }, "gridModeEnabled": false }
}
```

该笔记还有一个角色为 `image` 的附件，即这张图片。其标题就是 `fileId`。

## 文本笔记中的绘图

文本笔记中的绘图是一个角色为 `file`、MIME 类型为 `application/vnd.excalidraw+json` 的附件，包含相同的 JSON。它还有一个字段 `frame`，表示绘图中可见的部分：

```json
{
  "type": "excalidraw",
  "version": 2,
  "elements": [
    {
      "id": "OJEzrSOAA7A3iwu49OJQP", "type": "arrow", "x": 0, "y": 0, "width": 160, "height": 40, "angle": 0,
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent", "fillStyle": "solid",
      "strokeWidth": 2, "strokeStyle": "solid", "roughness": 1, "opacity": 100, "seed": 1,
      "roundness": null, "groupIds": [], "frameId": null, "boundElements": [], "locked": false, "version": 1,
      "link": null, "points": [[0, 0], [160, 40]], "startArrowhead": null,
      "endArrowhead": "arrow", "startBinding": null, "endBinding": null, "elbowed": false
    },
    {
      "id": "tqCybqRolvNzl9IgtfCJt", "type": "image", "x": 180, "y": 10, "width": 60, "height": 60, "angle": 0,
      "strokeColor": "transparent", "backgroundColor": "transparent", "fillStyle": "solid",
      "strokeWidth": 2, "strokeStyle": "solid", "roughness": 1, "opacity": 100, "seed": 1,
      "roundness": null, "groupIds": [], "frameId": null, "boundElements": [], "locked": false, "version": 1,
      "link": null, "fileId": "895f5e0c2916b23aeedf2085d1839bb0759fa235", "status": "saved", "scale": [1, 1], "crop": null
    }
  ],
  "files": {
    "895f5e0c2916b23aeedf2085d1839bb0759fa235": {
      "id": "895f5e0c2916b23aeedf2085d1839bb0759fa235",
      "mimeType": "image/png",
      "dataURL": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAIAAAACCAIAAAD91JpzAAAAEElEQVR4nGP4z8DAxMDAAAAHCQEClNBcOwAAAABJRU5ErkJggg=="
    }
  },
  "appState": {},
  "frame": { "x": -20, "y": -20, "width": 280, "height": 110, "scale": 1 }
}
```

## 架构无法检查的规则

*   任意两个元素都不能有相同的 `id`，即使位于不同的画布中也是如此。随机文本是最安全的。如果用户选中一条线或一个箭头，然后在同一标签页中打开另一个画布，具有相同 `id` 的形状就无法被移动到那里。
*   在画布笔记中，`appState` 包含 `scrollX`、`scrollY`、`zoom` 和 `gridModeEnabled`。如果没有这些字段，画布会接管同一标签页中之前打开的画布的视图，其形状可能位于视野之外。
*   `fileId` 是 `files` 中的一个键，或者是同一笔记中角色为 `image` 的附件的标题。Trilium 对画布笔记使用附件，对文本笔记中的绘图通常使用 `files`。请使用图片的 SHA-1 哈希值。如果两个画布拥有不同图片但 `fileId` 相同，用户在一个标签页中打开的第二个画布会显示第一个画布的图片。
*   文本的 `width` 和 `height` 要足够大，因为 Trilium 不会测量文本，并会截断放不下的部分。高度为行数 × `fontSize` × `lineHeight`。对于宽度，最长行的每个字符按 0.6 × `fontSize` 计算，大写字母按 0.7，中文、日文或韩文字符按 1，emoji 按 1.4。
*   导入[不会替换](../Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)指向笔记的 `link` 中的标识符。

## 架构

为每个形状提供示例中的所有字段。Trilium 只会为用户在一个标签页中打开的第一个画布，以及用户在文本笔记中可编辑的绘图（带有 `data-editable="true"`）添加缺失的字段。例如，在该标签页的下一个画布中，没有 `angle` 的形状是不可见的，没有 `roughness` 的矩形、线或箭头也是如此。在用户无法编辑的绘图中，如果其中一个形状没有 `angle`，或者线或箭头没有 `roughness`，所有形状都会位于错误的位置。架构要求在这些情况下必需的字段。

旧版本的画布可能缺少其中一些字段，例如 `lineHeight`。在这种情况下，请使用 Excalidraw 的默认值：

| 字段 | 默认值 |
| --- | --- |
| `x`、`y`、`width`、`height`、`angle` | `0` |
| `groupIds` | 空数组 |
| `strokeColor`、`backgroundColor` | `#1e1e1e` 和 `transparent` |
| `strokeWidth`、`roughness` | `2` 和 `1` |
| `originalText` | `text` 的值 |
| `lineHeight` | `height` 除以行数再除以 `fontSize` |

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Content of a canvas note (type canvas) or of a drawing in a text note",
  "description": "A scene of Excalidraw, which has more fields. Only frame is Trilium's own.",
  "type": "object",
  "properties": {
    "type": {
      "type": "string",
      "description": "Always excalidraw. Other programs need it, Trilium does not."
    },
    "version": {
      "type": "integer",
      "description": "The version of the format of Excalidraw. Trilium writes 2."
    },
    "elements": {
      "type": "array",
      "description": "The shapes, from bottom to top.",
      "items": { "$ref": "#/$defs/element" }
    },
    "files": {
      "type": "object",
      "description": "The images that aren't attachments of the note, by fileId.",
      "additionalProperties": { "$ref": "#/$defs/file" }
    },
    "appState": {
      "type": "object",
      "properties": {
        "scrollX": { "type": "number" },
        "scrollY": { "type": "number" },
        "zoom": {
          "type": "object",
          "required": ["value"],
          "properties": {
            "value": {
              "type": "number",
              "description": "1 for 100%.",
              "exclusiveMinimum": 0
            }
          }
        },
        "gridModeEnabled": { "type": "boolean" },
        "viewBackgroundColor": { "type": "string", "description": "A CSS color." }
      }
    },
    "frame": {
      "type": "object",
      "description": "The part of a drawing that the text note shows. A canvas note has no frame.",
      "required": ["x", "y", "width", "height", "scale"],
      "properties": {
        "x": { "type": "number" },
        "y": { "type": "number" },
        "width": { "type": "number", "exclusiveMinimum": 0 },
        "height": { "type": "number", "exclusiveMinimum": 0 },
        "scale": {
          "type": "number",
          "description": "The size in the text note, 1 for 100%.",
          "exclusiveMinimum": 0
        }
      }
    }
  },
  "$defs": {
    "element": {
      "type": "object",
      "description": "A shape. Write all its fields, as Trilium does not always add missing ones.",
      "required": [
        "type", "id", "x", "y", "width", "height", "angle", "groupIds", "backgroundColor"
      ],
      "properties": {
        "type": {
          "type": "string",
          "description": "Such as rectangle, line, freedraw, text, image, or embeddable for a link."
        },
        "id": { "type": "string", "description": "Unique in the scene, and different from those of other canvases." },
        "index": {
          "type": ["string", "null"],
          "pattern": "^([aZ][0-9A-Za-z]|[bY][0-9A-Za-z]{2}|[cX][0-9A-Za-z]{3}|[dW][0-9A-Za-z]{4})([0-9A-Za-z]*[1-9A-Za-z])?$",
          "description": "A key for the order, such as a0. Leave it out in all elements, and Trilium creates it."
        },
        "x": { "type": "number" },
        "y": { "type": "number" },
        "width": { "type": "number" },
        "height": { "type": "number" },
        "angle": { "type": "number", "description": "The rotation in radians." },
        "groupIds": { "type": "array", "items": { "type": "string" } },
        "backgroundColor": { "type": "string", "description": "A CSS color, or transparent." },
        "strokeColor": { "type": "string", "description": "A CSS color." },
        "strokeWidth": { "type": "number" },
        "roughness": { "type": "number", "description": "0 to 2, from smooth to rough." },
        "isDeleted": { "type": "boolean" },
        "link": {
          "type": ["string", "null"],
          "description": "A web address, or root/<noteId> for a note."
        },
        "points": {
          "type": "array",
          "description": "The points of a line, relative to x and y.",
          "minItems": 2,
          "items": {
            "type": "array",
            "items": { "type": "number" },
            "minItems": 2
          }
        },
        "pressures": {
          "type": "array",
          "description": "The pen pressure at each point, or empty.",
          "items": { "type": "number" }
        },
        "text": { "type": "string", "description": "The text with all line breaks." },
        "originalText": {
          "type": "string",
          "description": "The text as the user typed it, without the breaks of long lines."
        },
        "fontSize": { "type": "number", "exclusiveMinimum": 0 },
        "fontFamily": { "type": "integer", "description": "The number of a font of Excalidraw." },
        "lineHeight": {
          "type": "number",
          "description": "The height of a line, as a factor of fontSize.",
          "exclusiveMinimum": 0
        },
        "fileId": {
          "type": ["string", "null"],
          "description": "The id in files, or the title of an image attachment of the note."
        }
      },
      "allOf": [
        {
          "if": { "properties": { "type": { "enum": ["rectangle", "diamond", "ellipse"] } } },
          "then": { "required": ["roughness"] }
        },
        {
          "if": { "properties": { "type": { "enum": ["line", "arrow"] } } },
          "then": { "required": ["points", "roughness"] }
        },
        {
          "if": { "properties": { "type": { "const": "freedraw" } } },
          "then": { "required": ["points", "pressures", "strokeWidth"] }
        },
        {
          "if": { "properties": { "type": { "const": "text" } } },
          "then": {
            "required": ["text", "originalText", "fontSize", "fontFamily", "lineHeight"]
          }
        },
        {
          "if": { "properties": { "type": { "const": "image" } } },
          "then": { "required": ["fileId"] }
        },
        {
          "if": { "properties": { "type": { "const": "embeddable" } } },
          "then": { "required": ["link", "roughness", "strokeColor"] }
        }
      ]
    },
    "file": {
      "type": "object",
      "required": ["id", "mimeType", "dataURL"],
      "properties": {
        "id": { "type": "string", "description": "The fileId of its elements." },
        "mimeType": { "type": "string" },
        "dataURL": {
          "type": "string",
          "description": "The image as data:<mimeType>;base64,<data>.",
          "pattern": "^data:[^;,]+;base64,"
        },
        "created": {
          "type": "number",
          "description": "In milliseconds since 1970-01-01 UTC."
        }
      }
    }
  }
}
```

## 库项目

画布的库为每个项目提供一个附件，其角色为 `canvasLibraryItem`，MIME 类型为 `application/json`。标题是 `id` 和 `name` 之间不加空格的组合，例如 `plant-symbolPlant`。如果没有 `name`，则是 `id` 加上单词 `undefined`。如果其中一个项目无效，Trilium 可能会在用户打开画布时删除库中的所有项目。

示例：

```json
{
  "id": "plant-symbol",
  "status": "unpublished",
  "created": 1798243200000,
  "name": "Plant",
  "elements": [
    {
      "id": "leaf",
      "type": "ellipse",
      "x": 0,
      "y": 0,
      "width": 60,
      "height": 40,
      "angle": 0
    },
    {
      "id": "stem",
      "type": "line",
      "x": 30,
      "y": 40,
      "width": 0,
      "height": 60,
      "angle": 0,
      "points": [[0, 0], [0, 60]],
      "roughness": 1
    }
  ]
}
```

架构：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Library item of a canvas (attachment with the role canvasLibraryItem)",
  "description": "An item of an Excalidraw library, one in each attachment.",
  "type": "object",
  "required": ["id", "elements"],
  "properties": {
    "id": {
      "type": "string",
      "description": "Unique in the library.",
      "minLength": 1
    },
    "elements": {
      "type": "array",
      "description": "The shapes, with the same fields as the elements of a canvas.",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["type", "x", "y", "width", "height"],
        "allOf": [
          {
            "if": { "properties": { "type": { "enum": ["line", "arrow", "freedraw"] } } },
            "then": { "required": ["points"] }
          },
          {
            "if": { "properties": { "type": { "const": "freedraw" } } },
            "then": { "required": ["pressures"] }
          },
          {
            "if": { "properties": { "type": { "const": "text" } } },
            "then": { "required": ["text", "fontSize", "fontFamily"] }
          }
        ]
      }
    },
    "status": {
      "type": "string",
      "enum": ["published", "unpublished"],
      "default": "unpublished"
    },
    "created": {
      "type": "number",
      "description": "In milliseconds since 1970-01-01 UTC."
    },
    "name": { "type": "string" }
  }
}
```