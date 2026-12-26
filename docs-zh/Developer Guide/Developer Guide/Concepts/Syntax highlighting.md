# 语法高亮
## 代码的显示方式

CodeMirror（`packages/codemirror`）以两种形式之一高亮 Trilium 中的所有代码：

| 形式 | 位置 |
| --- | --- |
| 代码编辑器 | 代码笔记、Markdown 笔记的源码以及文本笔记的代码块，包括只读笔记中的代码块。 |
| 静态预览，即不含编辑器的 HTML | Markdown 笔记、AI对话、工具提示、笔记列表、演示文稿、打印的笔记、共享页面以及界面显示的代码，例如 AI 工具的输入。 |

`packages/codemirror/src/code_preview.ts` 中的 `renderCodePreview()` 负责渲染静态预览。仅高亮前 500 行或 50,000 个字符（参见 `packages/commons` 中的 `getSyntaxHighlightEnd()`）。

*   在应用程序中，`code_note_preview.ts` 中的 `renderCodeNotePreview()` 读取选项、渲染预览并缓存它。对于代码块，`syntax_highlight.ts` 中的 `showCodeBlock()` 将预览放入该块的元素中。`formatCodeBlocks()` 对已渲染笔记的所有代码块执行此操作，而 `CodeBlock` 组件则用于界面显示的代码。
*   在共享页面上，预览由 `packages/trilium-core/src/share/content_renderer.ts` 中的 `renderCode()` 和 `renderCodeBlock()` 渲染。

配色方案是 CodeMirror 主题，列于 `packages/codemirror` 中的 `color_themes.ts`。打印时使用选项中的浅色主题，共享页面则使用 VS Code 主题。

## 检测语言

Highlight.js（`packages/highlightjs`）仅检测未指定语言的代码块的语言。它不进行代码高亮，并且将来会被移除。

`apps/client/src/services/syntax_highlight.ts` 中的 `detectCodeLanguage()` 执行检测，它只读取代码的前 2,000 个字符。文本编辑器对以 `text-x-trilium-auto` 语言保存的代码块调用它，并将检测到的语言保存在笔记中。

## 定义 MIME 类型

为代码块或代码笔记支持新语言的第一步是定义 MIME 类型。转到 `packages/commons` 中的 `mime_type.ts` 并添加相应的条目：

```
{ title: "ABAP (SAP)", mime: "text/x-abap", mdLanguageCode: "abap" }
```

其中 `mdLanguageCode` 是该语言对 Markdown 友好的名称。

## 将语言添加到检测中

`packages/highlightjs` 中 `syntax_highlighting.ts` 的 `byMimeType` 记录需要为每个 MIME 类型提供一个条目。如果 Highlight.js 自带该语言，则导入它。否则，将其设置为 `null`：这样该语言永远不会被检测到，但可以被选择。

```
"application/dart": () => import("highlight.js/lib/languages/dart"),
"application/mbox": null,
```

## 将语言添加到 CodeMirror

> [!NOTE]
> 较新版本的 Trilium 使用 CodeMirror 6，因此插件必须与此版本兼容。

### 添加 MIME 类型映射

每个 MIME 类型的映射在 `packages/codemirror` 中的 `syntax_highlighting.ts` 里通过修改 `byMimeType` 记录来处理。

1.  官方模块：
    
    ```
    async () => (await import('@codemirror/lang-html')).html(),
    ```
2.  旧版模块（从 CodeMirror 5 移植）：
    
    ```
    "text/turtle": async () => (await import('@codemirror/legacy-modes/mode/turtle')).turtle, 
    ```
3.  集成到 Trilium 中的模块：
    
    ```
    "application/x-bat": async () => (await import("./languages/batch.js")).batch,
    ```

### 集成现有模块

*   在开头添加一条注释，指明原始源代码的链接。
*   某些导入可能需要更新：
    *   不要使用  
        `import { StreamParser, StringStream } from "@codemirror/stream-parser";`，而应使用  
        `import { StreamParser, StringStream } from "@codemirror/language";`