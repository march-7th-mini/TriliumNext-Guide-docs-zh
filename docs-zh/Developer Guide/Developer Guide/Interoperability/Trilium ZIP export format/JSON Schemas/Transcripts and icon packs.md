# 转录文本与图标包

有两种特殊类型的笔记拥有自己的 JSON：带有会议转录文本的文本笔记，以及带有图标包图标的笔记。

## 转录文本

桌面应用可以[记录会议中说的话](https://docs.triliumnotes.org/user-guide/transcription)。转录文本是文本笔记的一个附件，其角色为 `transcript`，MIME 类型为 `application/json`，标题任意。

示例：

```json
{
  "version": 1,
  "startedAt": "2026-10-14T09:30:00.000Z",
  "speakers": { "system:1": "Ben" },
  "utterances": [
    {
      "source": "microphone",
      "offsetMs": 1200,
      "durationMs": 1800,
      "text": "Good morning, can you hear me?"
    },
    {
      "source": "system",
      "offsetMs": 3400,
      "durationMs": 1500,
      "speaker": 1,
      "text": "Yes, good morning."
    },
    {
      "source": "system",
      "offsetMs": 6000,
      "durationMs": 2500,
      "speaker": 2,
      "text": "Let us start with the garden plan."
    }
  ]
}
```

模式：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Transcript of a meeting (attachment with the role transcript)",
  "type": "object",
  "required": ["version", "utterances"],
  "properties": {
    "version": { "type": "integer", "const": 1 },
    "startedAt": {
      "type": "string",
      "description": "When the recording started. Without a valid time, Trilium shows the offsets.",
      "format": "date-time"
    },
    "speakers": {
      "type": "object",
      "description": "The names of the speakers, by microphone, system:1, system:2 and so on.",
      "propertyNames": { "pattern": "^(microphone|system:[0-9]+)$" },
      "additionalProperties": { "type": "string" }
    },
    "utterances": {
      "type": "array",
      "description": "The pieces of speech. Trilium sorts them by offsetMs.",
      "items": { "$ref": "#/$defs/utterance" }
    }
  },
  "$defs": {
    "utterance": {
      "type": "object",
      "required": ["source", "offsetMs", "text"],
      "properties": {
        "source": {
          "type": "string",
          "description": "microphone for the user, system for all others.",
          "enum": ["microphone", "system"]
        },
        "offsetMs": {
          "type": "number",
          "description": "The time from startedAt to the start of the speech, in milliseconds."
        },
        "durationMs": {
          "type": "number",
          "description": "The length of the speech in milliseconds."
        },
        "speaker": {
          "type": "integer",
          "description": "Which of the others speaks, from 1. It is missing when it isn't known."
        },
        "text": { "type": "string" }
      }
    }
  }
}
```

## 图标包

带有标签 `#iconPack` 的笔记的数据文件列出了一个字体的图标。`type` 为 `code` 或 `file`，`mime` 为 `application/json`。更多信息请参见[创建图标包](https://docs.triliumnotes.org/user-guide/theme-development/creating-icon-pack)。

> [!WARNING]
> 在导入之前请验证该文件。如果缺少 `icons` 字段，Trilium 的界面将无法再启动。

示例：

```json
{
  "icons": {
    "garden-leaf": { "glyph": "\ue900", "terms": ["leaf", "plant"] },
    "garden-drop": { "glyph": "\ue901", "terms": ["drop", "water"] }
  },
  "metrics": { "ascent": 0.875, "descent": 0.125 }
}
```

模式无法检查以下规则：

*   `#iconPack` 的值是该包 CSS 类的前缀，例如 `garden`。它只包含字母、数字、`_` 和 `-`，并以字母开头。它不能是 `bx`、`cke`、`tn-brand` 或其他包的前缀。
*   前缀和图标名称都不能是 Trilium 界面使用的类，例如 `table` 或 `collapse`。每个名称都应以该前缀开头，如 `garden-leaf`。
*   字体是该笔记的一个附件，其角色为 `file`，MIME 类型为 `font/woff2`、`font/woff` 或 `font/ttf`。它包含每个 `glyph` 所指的字符。
*   [安全导入](../Importing%20an%20archive.md?bookmark=safe-import)会禁用该标签，因此用户必须在导入后启用该图标包。

模式：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Manifest of an icon pack (content of a note with the label iconPack)",
  "type": "object",
  "required": ["icons"],
  "properties": {
    "icons": {
      "type": "object",
      "description": "The icons, by name. The name is the CSS class after the prefix of the pack.",
      "propertyNames": { "pattern": "^(-?([a-zA-Z_]|[^\\x00-\\x7F])|--)([a-zA-Z0-9_-]|[^\\x00-\\x7F])*$" },
      "additionalProperties": {
        "type": "object",
        "required": ["glyph", "terms"],
        "properties": {
          "glyph": {
            "type": "string",
            "description": "The character of the icon in the font, or its CSS escape."
          },
          "terms": {
            "type": "array",
            "description": "Words to find the icon by. The first is its name in the icon picker.",
            "items": { "type": "string" }
          }
        }
      }
    },
    "metrics": {
      "type": "object",
      "description": "The box of the glyphs above and below the baseline, in parts of the em.",
      "required": ["ascent", "descent"],
      "properties": {
        "ascent": { "type": "number", "minimum": 0, "maximum": 2 },
        "descent": { "type": "number", "minimum": 0, "maximum": 2 }
      }
    }
  }
}
```