# AI/大语言模型对话

类型为 `llmChat` 的笔记的数据文件是与 AI 模型的对话。新对话的文件为空，不是有效的 JSON。

## 示例

```json
{
  "version": 1,
  "messages": [
    {
      "id": "Rk4vT8wLq2Zn7Hx0",
      "role": "user",
      "content": "When do I sow the beans?",
      "createdAt": "2026-05-04T18:02:11.000Z"
    },
    {
      "id": "c9PdY3mUe6Jb1KsA",
      "role": "assistant",
      "content": [
        { "type": "text", "content": "Let me look at your garden plan." },
        {
          "type": "tool_call",
          "toolCall": {
            "id": "call_1",
            "toolName": "get_note_content",
            "input": { "noteId": "fH2kQ9xWbT4z" },
            "result": "{\"noteId\":\"fH2kQ9xWbT4z\",\"content\":\"Beans after the last frost\"}",
            "isError": false
          }
        },
        { "type": "text", "content": "**In May**, after the last frost. See [[fH2kQ9xWbT4z]]." }
      ],
      "createdAt": "2026-05-04T18:02:20.000Z",
      "usage": {
        "promptTokens": 1200,
        "completionTokens": 90,
        "totalTokens": 1290,
        "model": "Claude Sonnet 5.5",
        "provider": "anthropic"
      }
    }
  ],
  "selectedModel": "claude-sonnet-5-5",
  "selectedProvider": "anthropic",
  "enableWebSearch": false,
  "enableNoteTools": true
}
```

来自其他程序的对话只需要 `messages`。还要加上 `enableWebSearch` 和 `enableNoteTools`，通常设为 `false`。如果没有它们，对话会沿用同一标签页中之前打开的对话的这些设置。消息的 `content` 也可以是包含 Markdown 的字符串。

## 架构无法检查的规则

*   每条消息都有不同的 `id`，其中只包含字母和数字。
*   消息按对话顺序排列。Trilium 不会按 `createdAt` 对它们排序。
*   导入[不会替换](../Links%20in%20an%20archive.md?bookmark=references-in-other-types-of-notes)对话中笔记和附件的标识符。要显示图片，请把 `data:` 地址写入 `url`。这样用户能看到图片，但对话继续时模型不会收到它。
*   `selectedProviderId`、`permissionMode` 和 `allowedTools` 是用户的设置。请省略它们，以及 `selectedModel` 和 `selectedProvider`。如果用户尚未设置此模型，Trilium 不会发送下一个问题，直到用户选择另一个模型。

## 架构

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Content of an AI chat note (type llmChat)",
  "type": "object",
  "required": ["messages"],
  "properties": {
    "version": {
      "type": "integer",
      "description": "Trilium writes 1 and never reads it."
    },
    "messages": {
      "type": "array",
      "description": "The conversation, from the first message to the last.",
      "items": { "$ref": "#/$defs/message" }
    },
    "selectedModel": {
      "type": "string",
      "description": "The ID of the model that answers next, such as claude-sonnet-5-5."
    },
    "selectedProvider": {
      "type": "string",
      "description": "The type of the provider of that model, such as anthropic."
    },
    "selectedProviderId": {
      "type": "string",
      "description": "The ID of a provider in the options of one Trilium instance."
    },
    "enableWebSearch": { "type": "boolean" },
    "enableNoteTools": {
      "type": "boolean",
      "description": "Whether the model can use tools that read and change notes."
    },
    "enableExtendedThinking": { "type": "boolean" },
    "reasoningEffort": {
      "type": "string",
      "enum": ["none", "minimal", "low", "medium", "high", "xhigh", "max"]
    },
    "permissionMode": {
      "type": "string",
      "enum": ["always_ask", "ask_before_changes", "dont_ask"],
      "description": "Which tool calls wait until the user allows them."
    },
    "allowedTools": {
      "type": "array",
      "description": "The names of the tools that run without asking.",
      "items": { "type": "string" }
    }
  },
  "$defs": {
    "message": {
      "type": "object",
      "required": ["id", "role", "content", "createdAt"],
      "properties": {
        "id": {
          "type": "string",
          "description": "Unique in the chat. Quotes link only to an ID of letters and digits."
        },
        "role": {
          "type": "string",
          "enum": ["user", "assistant", "system"],
          "description": "Trilium itself writes only user and assistant."
        },
        "content": {
          "type": ["string", "array"],
          "description": "Markdown, or a list of blocks.",
          "items": { "$ref": "#/$defs/block" }
        },
        "createdAt": {
          "type": "string",
          "format": "date-time",
          "description": "The time in UTC, such as 2026-05-04T18:02:11.000Z."
        },
        "type": {
          "type": "string",
          "description": "error marks a failed reply, thinking marks reasoning in older chats."
        },
        "citations": {
          "type": "array",
          "description": "The sources of the reply.",
          "items": { "$ref": "#/$defs/citation" }
        },
        "usage": { "$ref": "#/$defs/usage" },
        "errorDetails": { "$ref": "#/$defs/errorDetails" },
        "highlights": {
          "type": "array",
          "items": { "$ref": "#/$defs/highlight" }
        }
      }
    },
    "block": {
      "oneOf": [
        { "$ref": "#/$defs/textBlock" },
        { "$ref": "#/$defs/toolCallBlock" },
        { "$ref": "#/$defs/imageBlock" },
        { "$ref": "#/$defs/fileBlock" }
      ]
    },
    "textBlock": {
      "type": "object",
      "required": ["type", "content"],
      "properties": {
        "type": {
          "enum": ["text", "thinking"],
          "description": "thinking marks the reasoning of the model."
        },
        "content": {
          "type": "string",
          "description": "Markdown."
        }
      }
    },
    "toolCallBlock": {
      "type": "object",
      "required": ["type", "toolCall"],
      "properties": {
        "type": { "const": "tool_call" },
        "toolCall": {
          "type": "object",
          "required": ["toolName", "input", "result"],
          "properties": {
            "id": { "type": "string" },
            "toolName": { "type": "string" },
            "input": {
              "type": ["object", "array", "string", "number", "boolean"],
              "description": "The arguments, normally an object. Anything else is a mistake of the model."
            },
            "result": {
              "type": "string",
              "minLength": 1,
              "description": "The output of the tool as text, often JSON."
            },
            "isError": { "type": "boolean" },
            "approval": {
              "const": "declined",
              "description": "Present when the user didn't allow the call."
            }
          }
        }
      }
    },
    "imageBlock": {
      "type": "object",
      "required": ["type", "url"],
      "properties": {
        "type": { "const": "image" },
        "url": {
          "type": "string",
          "description": "api/attachments/<attachmentId>/image/<title>, or a data: or web URL."
        },
        "attachmentId": { "$ref": "#/$defs/attachmentId" },
        "mime": { "type": "string" },
        "title": { "type": "string" }
      }
    },
    "fileBlock": {
      "type": "object",
      "required": ["type", "title", "url"],
      "properties": {
        "type": {
          "enum": ["file", "text_file"],
          "description": "The model gets a text_file as text and a file, such as a PDF, as it is."
        },
        "title": {
          "type": "string",
          "description": "The file name, which is the text of the link."
        },
        "url": {
          "type": "string",
          "description": "#root/<noteId>?viewMode=attachments&attachmentId=<ID>, or a web URL."
        },
        "attachmentId": { "$ref": "#/$defs/attachmentId" },
        "mime": { "type": "string" }
      }
    },
    "attachmentId": {
      "type": "string",
      "description": "The attachment of the chat note that the model gets."
    },
    "citation": {
      "type": "object",
      "properties": {
        "url": { "type": "string" },
        "title": { "type": "string" },
        "citedText": { "type": "string" }
      }
    },
    "usage": {
      "type": "object",
      "properties": {
        "promptTokens": { "type": "integer" },
        "completionTokens": { "type": "integer" },
        "totalTokens": { "type": "integer" },
        "cost": {
          "type": "number",
          "description": "The estimated price in US dollars."
        },
        "model": {
          "type": "string",
          "description": "The name of the model, as the chat shows it."
        },
        "provider": {
          "type": "string",
          "description": "The type of the provider, such as anthropic."
        }
      }
    },
    "errorDetails": {
      "type": "object",
      "description": "The answer of the provider to a request that failed.",
      "properties": {
        "statusCode": { "type": "integer" },
        "url": { "type": "string" },
        "responseBody": { "type": "string" }
      }
    },
    "highlight": {
      "type": "object",
      "required": ["id", "quotedText"],
      "properties": {
        "id": {
          "type": "string",
          "description": "Unique in the chat."
        },
        "quotedText": {
          "type": "string",
          "minLength": 1,
          "description": "The marked text as displayed, without the Markdown characters."
        },
        "start": {
          "type": "integer",
          "description": "The position of quotedText in the displayed text, in UTF-16 units."
        },
        "end": {
          "type": "integer",
          "description": "The position after quotedText."
        },
        "prefix": {
          "type": "string",
          "description": "Some text before quotedText, to find it when it occurs more than once."
        },
        "suffix": {
          "type": "string",
          "description": "Some text after quotedText."
        }
      }
    }
  }
}
```