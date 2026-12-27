# 集合

集合是类型为 `book` 的笔记。标签 `#viewType` 选择其视图：`#viewType=board` 使其成为看板。该值是下表中附件的标题（不含 `.json`），或者是 `list` 或 `grid`，这两种没有附件。在来自 Trilium 的归档中，该标签通常缺失，因为集合从内置模板继承它：`~template=_template_board` 也会使其成为看板。两者都没有时，视图为 `grid`。其他设置也在标签中，并且集合曾拥有的每个视图各有一个附件。

| 附件的 `title` | 视图 | 内置模板 |
| --- | --- | --- |
| `board.json` | [看板](#board) | `_template_board` |
| `calendar.json` | [日历](#calendar) | `_template_calendar` |
| `dashboard.json` | [仪表板](#dashboard) | `_template_dashboard` |
| `geoMap.json` | [地理地图](#geo-map) | `_template_geo_map` |
| `presentation.json` | [演示文稿](#presentation) | `_template_presentation` |
| `table.json` | [表格](#table) | `_template_table` |
| `tasks.json` | [任务列表](#task-list) | `_template_tasks` |
| 无 | 列表 | `_template_list_view` |
| 无 | 网格 | `_template_grid_view` |
| `pdfHistory.json` | 不是集合的视图。它是文件笔记的附件，包含 [PDF 文件](#pdf-file) 中的阅读位置。 | 无 |

每个附件都恰好具有此标题、角色 `viewConfig` 和 MIME 类型 `application/json`。没有附件的视图具有默认设置，因此写入者可以省略所有此类附件。空文件或无效 JSON 会使集合显示为空白。对于这样的 `pdfHistory.json`，Trilium 完全不显示该 PDF 文件。

同时写入标签 `#viewType` 和指向视图内置模板（如 `_template_board`）的关系 `~template`。有了该关系，集合就具有其视图的图标，并且日历或地理地图的条目具有用于其日期或位置的字段。此时笔记树既不列出看板的卡片，也不列出演示文稿的幻灯片。如果看板或演示文稿没有子笔记，则省略该关系。有了该关系，[通过 ETAPI 导入](../Importing%20an%20archive.md?bookmark=differences-between-the-app-and-etapi) 会添加模板的示例笔记。

导入不会替换这些文件中的[标识符](../Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)，因此导入后某些设置不会生效。请省略以下部分：

*   `dashboard.json` 和 `presentation.json`。
*   按关系分组的看板的列。
*   `templates` 中指明归档中笔记的条目。

## 看板

示例：

```json
{
  "columns": [
    { "value": "", "displayName": "Ideas", "icon": "bx bx-bulb", "nested": true },
    { "value": "To do", "id": "k3TzWm8QpL1x", "color": "#e64d4d" },
    { "value": "Doing", "id": "Vb7nYc2RsD9e", "limit": 3, "orderBy": "attr:dueDate" },
    { "value": "Done", "collapsed": true, "orderBy": "title", "descendingOrder": true }
  ],
  "priorityViewColumns": [
    { "value": "High", "icon": "bx bx-up-arrow" },
    { "value": "Low" }
  ],
  "templates": ["type:text:text/html", "type:code:text/x-markdown"],
  "template": "type:text:text/html",
  "promotedAttributes": [
    { "name": "dueDate" },
    { "name": "effort", "hidden": true }
  ]
}
```

模式无法检查以下规则：

*   `columns` 仅用于按标签 `#status`（默认值）分组的看板。对于其他标签，字段名称是该标签加上 `ViewColumns`，例如 `priorityViewColumns`。对于关系，它还带有一个 `~`：`~ownerViewColumns`。
*   列表中的每一列只出现一次，`value` 与笔记中的完全一致。当用户更改列时，Trilium 会移除列表中不存在的空列。
*   `value` 不能包含 `&`、`<` 或 `>`，因为[安全导入](../Importing%20an%20archive.md?bookmark=safe-import)会更改卡片标签中的这些字符，但不会更改此文件中的字符。对于名为 _R&D_ 的列，请写 `{ "value": "RD", "displayName": "R&D" }`。
*   看板不需要 `#status` 的定义。如果缺失，Trilium 会在用户打开看板时根据此列表创建它。如果写入者添加了定义，它必须具有相同顺序的相同列。
*   `value` 为空的列是收件箱，用于没有值的笔记。仅当集合具有标签 `#board:showInbox` 时，看板才显示它。
*   直到 v0.105，`columns` 包含每个分组的列。如果此后没有人打开过看板，这种形式也存在于较新的归档中。此类文件没有以 `ViewColumns` 结尾的字段。
*   `promotedAttributes` 中的每个 `name` 都有一个适用于卡片的[定义](https://docs.triliumnotes.org/user-guide/advanced-usage/attributes/promoted-attributes)。Trilium 忽略所有其他名称，并且从不显示看板分组所用的标签。

模式：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "board.json: the columns and the settings of a board",
  "type": "object",
  "properties": {
    "columns": {
      "$ref": "#/$defs/columns",
      "description": "The columns of a board that is grouped by the label status, the default."
    },
    "templates": {
      "type": "array",
      "description": "What a new card can be made from. Default: a few note types.",
      "items": { "$ref": "#/$defs/templateId" }
    },
    "template": {
      "$ref": "#/$defs/templateId",
      "description": "The entry of templates that was used last. Default: the first one."
    },
    "promotedAttributes": {
      "type": "array",
      "description": "The attributes that the cards show, in this order. Others follow.",
      "items": { "$ref": "#/$defs/attribute" }
    },
    "filterQuery": { "type": "string", "description": "A search query that limits the cards." }
  },
  "patternProperties": {
    "^.+ViewColumns$": {
      "$ref": "#/$defs/columns",
      "description": "The columns of another grouping: priorityViewColumns, ~ownerViewColumns."
    }
  },
  "$defs": {
    "columns": {
      "type": "array",
      "description": "All columns, in order. Trilium later removes empty ones that are missing.",
      "items": { "$ref": "#/$defs/column" }
    },
    "column": {
      "type": "object",
      "properties": {
        "value": {
          "type": "string",
          "description": "The value of the label or the relation of the cards. Empty: the inbox."
        },
        "id": {
          "type": "string",
          "description": "Names the column in links. Trilium adds it when the user copies a link."
        },
        "displayName": { "type": "string", "description": "The heading, instead of value." },
        "icon": { "type": "string", "description": "The classes of an icon, such as bx bx-star." },
        "color": { "type": "string", "description": "A color, such as #e64d4d or teal." },
        "limit": {
          "type": "integer",
          "minimum": 1,
          "description": "The board marks a column with more cards. Default: no limit."
        },
        "orderBy": {
          "type": "string",
          "description": "default, manual, title, creationDate, or attr:<name of an attribute>."
        },
        "descendingOrder": { "type": "boolean" },
        "archived": { "type": "boolean" },
        "collapsed": { "type": "boolean" },
        "keepCollapsed": {
          "type": "boolean",
          "description": "Whether the column folds again after it was opened."
        },
        "nested": {
          "type": "boolean",
          "description": "Whether the inbox also has notes from below the children of the board."
        }
      },
      "required": ["value"]
    },
    "templateId": {
      "type": "string",
      "pattern": "^[A-Za-z]+:.+",
      "description": "type:<note type>:<MIME type> or template:<note ID of a template>."
    },
    "attribute": {
      "type": "object",
      "properties": {
        "name": { "type": "string", "description": "Without the prefix label: or relation:." },
        "hidden": { "type": "boolean", "description": "Default: false." }
      },
      "required": ["name"]
    }
  }
}
```

## 日历

示例：

```json
{
  "templates": ["type:text:text/html", "template:Market123456"],
  "template": "template:Market123456",
  "promotedAttributes": [
    { "name": "place" },
    { "name": "cost", "hidden": true }
  ]
}
```

模式无法检查以下规则：

*   `template` 是 `templates` 中的一个条目。
*   `promotedAttributes` 中的每个 `name` 都有一个适用于事件的定义。
*   `templates` 中的笔记具有标签 `#template`。

模式：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "calendar.json: the settings of a calendar",
  "type": "object",
  "properties": {
    "templates": {
      "type": "array",
      "description": "What a new event can be made from. Default: a text note.",
      "items": { "$ref": "#/$defs/templateId" }
    },
    "template": {
      "$ref": "#/$defs/templateId",
      "description": "The entry of templates that was used last. Default: the first one."
    },
    "promotedAttributes": {
      "type": "array",
      "description": "The attributes that the events show, in this order. Others are hidden.",
      "items": { "$ref": "#/$defs/attribute" }
    }
  },
  "$defs": {
    "templateId": {
      "type": "string",
      "pattern": "^[A-Za-z]+:.+",
      "description": "type:<note type>:<MIME type> or template:<note ID of a template>."
    },
    "attribute": {
      "type": "object",
      "properties": {
        "name": { "type": "string", "description": "Without the prefix label: or relation:." },
        "hidden": { "type": "boolean", "description": "Default: false." }
      },
      "required": ["name"]
    }
  }
}
```

## 仪表板

示例：

```json
{
  "widgets": {
    "Weather12345": { "x": 0, "y": 0, "w": 12, "h": 2 },
    "Plants123456": { "x": 0, "y": 2, "w": 7, "h": 5 },
    "Water1234567": { "x": 7, "y": 2, "w": 5, "h": 5 }
  }
}
```

模式无法检查以下规则：

*   `widgets` 中的每个键都是子笔记的标识符。
*   `x` 和 `w` 之和最多为 12，并且小组件不重叠。

模式：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "dashboard.json: the layout of a dashboard",
  "type": "object",
  "properties": {
    "widgets": {
      "type": "object",
      "description": "The widgets. Each key is the note ID of a child note of the dashboard.",
      "additionalProperties": { "$ref": "#/$defs/widget" }
    }
  },
  "$defs": {
    "widget": {
      "type": "object",
      "description": "The place of a widget on a grid of 12 columns.",
      "properties": {
        "x": {
          "type": "integer",
          "minimum": 0,
          "maximum": 11,
          "description": "The first column. The leftmost one is 0."
        },
        "y": { "type": "integer", "minimum": 0, "description": "The first row." },
        "w": {
          "type": "integer",
          "minimum": 1,
          "maximum": 12,
          "description": "The number of columns. Default: 4."
        },
        "h": {
          "type": "integer",
          "minimum": 1,
          "description": "The number of rows, 80 pixels each. Default: 3."
        }
      },
      "required": ["x", "y"]
    }
  }
}
```

## 地理地图

示例：

```json
{
  "view": {
    "center": { "lat": 45.7494, "lng": 21.2272 },
    "zoom": 13.5
  }
}
```

在许多其他地图程序中，例如 Leaflet，世界在缩放级别 0 时宽 256 像素，而不是 512。从它们的缩放级别中减去 1：它们的 10 在这里是 9。Trilium 本身直到 v0.104 都使用 Leaflet，并且不会转换旧地图的缩放级别。在有人移动这样的地图之前，其 `zoom` 是 Leaflet 的缩放级别，Trilium 显示它比之前近一个级别。

模式：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "geoMap.json: the part of a geo map that is shown",
  "type": "object",
  "properties": {
    "view": { "$ref": "#/$defs/view", "description": "The view of the world map." },
    "imageView": {
      "$ref": "#/$defs/view",
      "description": "The view of a map over an image, for a note with the relation map:image."
    }
  },
  "$defs": {
    "view": {
      "type": "object",
      "properties": {
        "center": {
          "description": "The point in the middle. Default: latitude 20, longitude 0.",
          "anyOf": [
            {
              "type": "object",
              "properties": {
                "lat": { "$ref": "#/$defs/latitude" },
                "lng": { "$ref": "#/$defs/longitude" }
              },
              "required": ["lat", "lng"]
            },
            {
              "type": "array",
              "description": "Latitude, longitude. Trilium reads this form, but writes the object.",
              "prefixItems": [{ "$ref": "#/$defs/latitude" }, { "$ref": "#/$defs/longitude" }],
              "minItems": 2,
              "maxItems": 2
            }
          ]
        },
        "zoom": {
          "type": "number",
          "description": "From 2 to 22 on the world map, which is 512 pixels wide at 0. Default: 2."
        }
      }
    },
    "latitude": { "type": "number", "minimum": -90, "maximum": 90 },
    "longitude": { "type": "number", "minimum": -180, "maximum": 180 }
  }
}
```

## 演示文稿

示例：

```json
{
  "currentSlideNoteId": "Tomato123456"
}
```

该笔记是一张幻灯片，它是演示文稿的子笔记，或者是此类子笔记的子笔记。

模式：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "presentation.json: the slide that a presentation opens on",
  "type": "object",
  "properties": {
    "currentSlideNoteId": {
      "type": "string",
      "pattern": "^[A-Za-z0-9_]+$",
      "description": "The note ID of the slide that was shown last. Default: the first slide."
    }
  }
}
```

## 表格

示例：

```json
{
  "tableData": {
    "columns": [
      { "title": "#", "width": 48, "visible": true },
      { "field": "title", "title": "Title", "width": 260, "visible": true },
      { "field": "labels.sunlight", "title": "Sunlight", "width": 120, "visible": true },
      { "field": "labels.height", "title": "Height", "width": 90, "visible": true },
      { "field": "relations.companion", "title": "Companion", "width": 150, "visible": true },
      { "field": "noteId", "title": "Note ID", "width": null, "visible": false }
    ],
    "sort": [
      { "column": "title", "dir": "asc" },
      { "column": "labels.height", "dir": "desc" }
    ]
  }
}
```

模式无法检查以下规则：

*   标题为 `#` 的列包含行号，并且是第一列。
*   每个其他 `field` 只出现一次，并指明一个适用于集合本身的[定义](https://docs.triliumnotes.org/user-guide/advanced-usage/attributes/promoted-attributes)，或诸如 `title` 之类的属性。Trilium 忽略仅行具有的定义。
*   `sort` 中的每个 `column` 都是某列的 `field`。最后一个条目具有最高优先级。

模式：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "table.json: the columns and the sorting of a table",
  "type": "object",
  "properties": {
    "tableData": {
      "type": "object",
      "properties": {
        "columns": {
          "type": "array",
          "description": "The columns in their order. The table adds missing ones at the end.",
          "items": { "$ref": "#/$defs/column" }
        },
        "sort": {
          "type": "array",
          "description": "The columns that sort the rows. The last entry has the highest priority.",
          "items": { "$ref": "#/$defs/sorter" }
        }
      }
    }
  },
  "$defs": {
    "column": {
      "type": "object",
      "properties": {
        "field": {
          "type": "string",
          "description": "title, noteId, dateCreated, dateModified, labels.<name>, relations.<name>"
        },
        "title": {
          "type": "string",
          "description": "The heading. Default: the current name of the column."
        },
        "width": {
          "type": ["number", "null"],
          "description": "The width in pixels. Null for a hidden column that was never shown."
        },
        "visible": { "type": "boolean" }
      },
      "anyOf": [
        { "required": ["field"] },
        {
          "description": "The column of the row numbers has no field.",
          "properties": { "title": { "const": "#" } },
          "required": ["title"]
        }
      ]
    },
    "sorter": {
      "type": "object",
      "properties": {
        "column": { "type": "string", "description": "The field of a column." },
        "dir": { "enum": ["asc", "desc"] }
      },
      "required": ["column", "dir"]
    }
  }
}
```

## 任务列表

示例：

```json
{
  "completedCollapsed": true
}
```

模式：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "tasks.json: the state of a task list",
  "type": "object",
  "properties": {
    "completedCollapsed": {
      "type": "boolean",
      "description": "Whether the group of completed tasks is folded. Default: false."
    }
  }
}
```

## PDF 文件

示例：

```json
{
  "files": [
    {
      "fingerprint": "9f2c4e7a1b3d5068f7e6c5b4a3928170",
      "page": 3,
      "zoom": "page-width",
      "scrollLeft": 0,
      "scrollTop": 842,
      "rotation": 0
    }
  ]
}
```

`fingerprint` 必须属于此 PDF 文件。它是 PDF 尾部中数组 `ID` 的第一个字符串，以小写十六进制数字表示。如果此字符串缺失、长度不是 16 字节或仅包含零字节，则它是文件前 1,024 字节的 MD5 哈希值。

模式：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "pdfHistory.json: the reading position in a PDF",
  "description": "The view history of PDF.js. Fields that are missing here belong to that project.",
  "type": "object",
  "properties": {
    "files": { "type": "array", "items": { "$ref": "#/$defs/file" } }
  },
  "$defs": {
    "file": {
      "type": "object",
      "properties": {
        "fingerprint": {
          "type": "string",
          "pattern": "^[0-9a-f]{32}$",
          "description": "Identifies the PDF: the first ID in its trailer, in hexadecimal digits."
        },
        "page": { "type": "integer", "minimum": 1 },
        "zoom": {
          "description": "The zoom in percent, or a name. Default: auto.",
          "anyOf": [
            { "type": "number", "minimum": 10, "maximum": 2500 },
            { "enum": ["auto", "page-actual", "page-fit", "page-width", "page-height"] }
          ]
        },
        "scrollLeft": {
          "type": "number",
          "description": "The left edge of the window, in points from the left edge of the page."
        },
        "scrollTop": {
          "type": "number",
          "description": "The top edge of the window, in points from the bottom edge of the page."
        },
        "rotation": { "enum": [0, 90, 180, 270] },
        "scrollMode": {
          "enum": [0, 1, 2, 3],
          "description": "0: vertical, 1: horizontal, 2: wrapped, 3: page by page."
        },
        "spreadMode": {
          "enum": [0, 1, 2],
          "description": "0: single pages, 1: odd spreads, 2: even spreads."
        }
      },
      "required": ["fingerprint"],
      "dependentRequired": { "page": ["scrollTop"] }
    }
  }
}
```