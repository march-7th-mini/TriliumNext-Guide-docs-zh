# 打印与导出为 PDF
笔记打印由 `note_detail.js` 中的 `printActiveNoteEvent` 方法处理。导出为 PDF 的工作方式类似。

## 工作原理

打印和导出为 PDF 使用相同的机制：笔记会在一个单独的网页中单独渲染，然后发送到浏览器或 Electron 应用程序，用于打印或导出为 PDF。

渲染单个笔记的网页实际上可以在网页浏览器中访问。例如 `http://localhost:8080/#root/WWRGzqHUfRln/RRZsE9Al8AIZ?ntxId=0o4fzk` 会变成 `http://localhost:8080/?print#root/WWRGzqHUfRln/RRZsE9Al8AIZ`。

在网页浏览器中访问打印笔记可以方便地进行调试，以了解某个笔记为何渲染效果不佳。渲染机制与<a class="reference-link" href="#root/0ESUbbAxVnoK">笔记列表</a>中使用的机制类似。

## 语法高亮

代码块的语法高亮同样受支持：

*   代码以静态 CodeMirror 预览的形式显示，与其他没有编辑器的代码位置相同。
*   始终使用选项中的浅色主题，以避免打印时出现深色背景。
*   <a class="reference-link" href="Syntax%20highlighting.md">语法高亮</a>由内容渲染器处理。