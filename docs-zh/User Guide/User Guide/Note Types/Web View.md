# Web 视图
## 配置

Web 视图需要知道要渲染哪个 URL，可以通过设置 `webViewSrc` [标签](../Advanced%20Usage/Attributes.md)来提供，例如：

```
#webViewSrc="https://www.wikipedia.org"
```

该 URL 必须包含完整的协议，即 `http://` 或 `https://`。对于任何其他地址（例如相对地址、`data:` 或 `javascript:`），笔记会要求输入 URL，而不是加载它。

在浏览器中，由 Trilium 自身提供的页面（例如共享笔记）会在无法访问你的会话的情况下加载。

## 服务器端与 Electron 上的 Web 视图

当通过浏览器而非桌面应用程序访问 Trilium 时，Web 视图仍会尝试渲染所需网页的内容。但是，由于它运行在浏览器中，与桌面版相比存在不少限制。

更具体地说，相当多的网站反对被嵌入到其他网站中（技术上它们具有非允许性的 `X-Frame-Options` 响应头）。Trilium 无法绕过这一点，因此页面将直接渲染失败。

你可以通过右键单击 Trilium 网页 → 检查（元素），然后在“控制台”标签页中查看类似以下的错误来进行诊断：

*   `Refused to display 'https://www.google.com/' in a frame because it set 'X-Frame-Options' to 'sameorigin'.`
*   `Refused to frame 'https://duckduckgo.com/' because an ancestor violates the following Content Security Policy directive: "frame-ancestors 'self' https://html.duckduckgo.com".`

有一些网站确实可以渲染，例如 `wikipedia.org`。

请注意，我们还在服务器端应用了一些沙箱限制，因此如果你遇到除上述无法解决的 `X-Frame-Options` 之外的任何问题，欢迎报告。

在桌面端，使用的是另一种技术，它绕过了 `iframe`（`webview`）的限制。

## 嵌入到其他笔记类型中

从 v0.104.0 开始，Web 视图可以嵌入到其他笔记类型中：

*   <a class="reference-link" href="../Collections/Dashboard.md">仪表板</a>
*   <a class="reference-link" href="Canvas.md">Canvas</a>
*   <a class="reference-link" href="Text.md">文本</a>笔记，通过<a class="reference-link" href="Text/Include%20Note.md">包含笔记</a>。