# Markdown
Trilium 在导入和导出时都支持 Markdown，同时尽可能保持兼容性。

## 导入

### 剪贴板导入

如果你只想从剪贴板导入一小段 Markdown，可以从编辑器块菜单中操作：

![](Markdown_markdown-inline-import.gif)

### 文件导入

你也可以从文件中导入 Markdown 文件：

*   单个 Markdown 文件（扩展名为 .md）
*   整个 Markdown 文件树（打包为 [.zip](https://en.wikipedia.org/wiki/Tar_\(computing\)) 归档）
    *   Markdown 文件需要打包成 ZIP 归档，因为浏览器无法读取目录，只能读取单个文件。
    *   你可以使用例如 [7-zip](https://www.7-zip.org) 将 Markdown 文件目录打包成 ZIP 文件

![](Markdown_markdown-file-import.gif)

## 导出

### 子树导出

要导出某个笔记及其所有子笔记，请在笔记树中右键点击它，或打开笔记菜单，然后选择 _导出_ → _此笔记及子笔记_ → _文本为 Markdown_。结果是一个 ZIP 归档，其文件夹结构遵循子树的结构。

### 单笔记导出

要仅导出一个笔记而不包含其子笔记，请改为选择 _导出_ → _仅此笔记_ → _文本为 Markdown_。结果是一个单独的 `.md` 文件，笔记中的图片会嵌入其中，因此可以在任何地方显示。

### 导出受保护的笔记

如果你想导出受保护的笔记，请先进入受保护会话！这将以未加密的形式导出笔记，因此如果你重新导入到 Trilium，请确保重新保护这些笔记。

## 支持的语法

参见专门页面：<a class="reference-link" href="Markdown/Supported%20syntax.md">支持的语法</a>