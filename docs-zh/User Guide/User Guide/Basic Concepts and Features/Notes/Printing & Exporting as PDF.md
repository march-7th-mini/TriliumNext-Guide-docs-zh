# 打印与导出为 PDF
<figure class="image"><img style="aspect-ratio:2023/1488;" src="Printing &amp; Exporting as PDF_image.png" width="2023" height="1488"><figcaption>v0.103.0 中引入的打印预览功能截图。</figcaption></figure>

Trilium 允许将笔记打印到真实打印机，或通过<a class="reference-link" href="../../Collections.md">集合</a>为单个笔记或多个笔记生成结构化的 PDF。

请注意，目前并非所有笔记类型都可打印。我们计划在未来扩大支持的笔记类型范围。

打印和导出为 PDF 并非完美。由于技术限制，有时甚至是浏览器或 Electron 的故障，文本在某些情况下可能会被截断。

## 在桌面上打印笔记或导出为 PDF

> [!NOTE]
> v0.103.0 之前的版本有两个不同的选项，一个用于打印，另一个用于导出为 PDF。随着打印预览的引入，这些功能已统一。

在 Trilium 桌面应用程序上，可以将笔记导出为 PDF。要打印笔记：

*   按下<a class="reference-link" href="../UI%20Elements/Note%20menu.md">笔记菜单</a>中的菜单按钮并选择*打印…*。
*   若要将笔记保存为 PDF 文件，请在<a class="reference-link" href="../UI%20Elements/Note%20menu.md">笔记菜单</a>或<a class="reference-link" href="../UI%20Elements/Note%20Tree.md">笔记树</a>的上下文菜单中选择*导出* → *PDF…*。这会打开相同的打印预览，但选中的是*另存为 PDF* 而非默认打印机。
*   或者，也可以通过[键盘快捷键](../Keyboard%20Shortcuts.md)（默认未分配）或通过[命令面板](../Navigation/Jump%20to%20%26%20command%20palette.md)触发打印。

接下来将触发打印预览屏幕。

### 打印预览与打印选项

打印预览对话框允许调整以下打印选项：

*   要使用的打印机
    *   *另存为 PDF* 会生成结构化的 PDF（保留目录，文本可选中）。请优先使用此选项，而非操作系统自带的其他虚拟 PDF 打印机。
*   页面方向：*纵向*（默认）或*横向*。
*   页面大小
*   将整个内容缩放 10% 到 200% 以更好地适应页面。
*   页边距，可以完全移除，或对四条边分别单独调整。
*   仅打印部分页面。各个页码用冒号分隔，并支持基于连字符的范围（例如 3-5 表示第 3 到第 5 页）。

其他交互：

*   *使用系统对话框打印*允许设置 Trilium 中原本不可用的更多选项。

如果笔记无法使用当前选项渲染，或 30 秒内没有进展，预览将被错误消息替换。请调整选项后重试。

> [!NOTE]
> 此处的大多数选项（打印机和要打印的页面除外）通过<a class="reference-link" href="../../Advanced%20Usage/Attributes.md">属性</a>在笔记级别管理（例如 `#printLandscape`、`#printPageSize`、`#printScale`、`#printMargins`）。
> 
> 这意味着打印同一笔记时，打印设置将被恢复。没有可为所有笔记配置的默认设置，但可以通过[可继承属性](../../Advanced%20Usage/Attributes/Attribute%20Inheritance.md)实现。

## 在浏览器中打印

此功能允许打印笔记。它既适用于桌面客户端，也适用于网页端。

要打印笔记，请点击<a class="reference-link" href="../UI%20Elements/Note%20menu.md">笔记菜单</a>并选择*打印/导出为 PDF…*。根据笔记的大小和类型，这可能需要几秒钟。之后你将跳转到系统/浏览器打印对话框。

在服务器或 PWA（移动端）上，由于技术限制，该选项不可用，将被隐藏。

## 报告渲染问题

如果你在生成的 PDF 文件中遇到任何视觉问题（例如表格无法正确适应、文本被截断等），请随时[报告问题](../../Troubleshooting/Reporting%20issues.md)。在这种情况下，最好提供一个示例笔记（点击 <span class="tn-icon cke cke-three-vertical-dots"></span> 按钮，选择*导出* → *此笔记及子笔记* → *文本为 HTML*）。请确保不要意外泄露任何个人信息。

考虑调整字体大小并使用[分页符](../../Note%20Types/Text/Insert%20buttons.md)来绕过布局问题。

> [!TIP]
> 虽然应用程序的浏览器版本不提供直接导出为 PDF 的功能，但仍可以通过选择*打印*选项并选择“保存为 PDF”作为打印机（取决于浏览器）来生成 PDF。通常，Mozilla Firefox 具有更好的打印能力。

### 自动打开文件

导出 PDF 后，它会自动使用系统默认应用程序打开以便预览。

请注意，如果你在 Linux 上使用 GNOME 桌面环境，有时默认应用程序可能看起来不正确（例如在 GIMP 中打开）。这是因为使用了 GNOME 的“推荐应用程序”列表。

要解决此问题，你可以通过此命令行更改 PDF 的推荐应用程序。首先，通过 `gio mime application/pdf` 列出可用的应用程序，然后设置所需的应用程序。例如使用 GNOME 的 Evince：

```
gio mime application/pdf
```

## 打印多个笔记

自 v0.100.0 起，可以通过<a class="reference-link" href="../../Collections.md">集合</a>一次打印多个笔记：

1.  首先创建一个集合。
2.  将其配置为使用<a class="reference-link" href="../../Collections/List%20View.md">列表视图</a>。
3.  正常打印该集合笔记。

生成的集合将包含该集合的所有子笔记，同时保持层级结构。

> [!NOTE]
> 打印或导出为 PDF 时并非支持所有笔记类型。遇到不支持的笔记时，它会被跳过。最后，如果有任何笔记被跳过，将显示一条消息，并可以查看被跳过笔记的完整列表。*约束与限制*中描述的相同限制同样适用。

## 键盘快捷键

可以通过前往<a class="reference-link" href="../UI%20Elements/Options.md">选项</a>中的*键盘快捷键*，为以下操作分配按键组合，从而通过键盘触发打印和导出为 PDF：

*   *打印活动笔记*
*   *将活动笔记导出为 PDF*

## 约束与限制

打印时并非支持所有<a class="reference-link" href="../../Note%20Types.md">笔记类型</a>，在这种情况下，*打印*和*导出为 PDF* 选项将被禁用。

*   对于<a class="reference-link" href="../../Note%20Types/Text.md">文本</a>笔记，无论当前主题如何，字体、背景和表格颜色均以浅色主题的色调打印（参见<a class="reference-link" href="../../Note%20Types/Text/General%20formatting.md">常规格式</a>）。
*   <a class="reference-link" href="../../Note%20Types/Text.md">文本</a>和<a class="reference-link" href="../../Note%20Types/Markdown.md">Markdown</a> 笔记的代码块以语法高亮打印，使用<a class="reference-link" href="../UI%20Elements/Options.md">选项</a> → *文本笔记* → *代码块*中的*浅色主题*，无论当前主题如何。仅当同一部分中开启了*行号*时才会显示行号，长行始终自动换行。
*   <a class="reference-link" href="../../Note%20Types/Code.md">代码</a>笔记以语法高亮打印，使用<a class="reference-link" href="../UI%20Elements/Options.md">选项</a> → *代码笔记* → *外观*中的*浅色主题*，无论当前主题如何。除非*代码笔记* → *编辑器* → *行号*被关闭，否则会显示行号。
*   <a class="reference-link" href="../../Note%20Types/Render%20Note.md">渲染笔记</a>按其显示的样子打印，一旦设置了其 `~renderNote` 关系，就不会再次运行其脚本。
*   <a class="reference-link" href="../../Note%20Types/Handwriting.md">手写</a>笔记按其显示的样子打印，墨迹清晰且文本可选中：其每一页打印在相同大小的页面上，或者无限画布打印在与其内容大小相同的单页上。打印预览中不提供页面方向、缩放和页边距；打印机会将页面适配到所选纸张大小。请参阅该页面上的*打印*部分。
*   对于<a class="reference-link" href="../../Collections.md">集合</a>，支持以下内容：
    *   <a class="reference-link" href="../../Collections/List%20View.md">列表视图</a>，允许一次打印多个笔记同时保留层级结构（类似于一本书）。
    *   <a class="reference-link" href="../../Collections/Presentation.md">演示</a>，其中显示每张幻灯片/子笔记。
        *   每张幻灯片打印在其自己的页面上，外观与演示中相同。*另存为 PDF* 使每页与幻灯片大小相同；打印机会将幻灯片以横向打印在所选页面大小上，并缩放以适应。打印预览中不提供页面方向、缩放和页边距。
        *   支持大多数笔记类型，尤其是具有图像表示的类型，如<a class="reference-link" href="../../Note%20Types/Canvas.md">画布</a>和<a class="reference-link" href="../../Note%20Types/Mind%20Map.md">思维导图</a>。
    *   <a class="reference-link" href="../../Collections/Table.md">表格</a>，其中表格以适合打印的方式渲染。
        *   过于复杂的表格（尤其是具有多列的表格）可能无法正确适应，但得益于分页，支持具有大量行的表格。
        *   考虑以横向模式打印，或在导出为 PDF 时使用 `#printLandscape`。
    *   其余集合类型不受支持，但我们计划在某个时候添加对所有集合类型的支持。
*   <a class="reference-link" href="../Navigation/Search.md">保存的搜索</a>将其结果打印为列表，可以是*搜索预览*或*列表*视图。
*   不再支持使用<a class="reference-link" href="../../Theme%20development/Custom%20app-wide%20CSS.md">自定义应用级 CSS</a>进行打印，而是需要使用自定义的 `printCss` 关系（见下文）。

## 自定义打印 CSS

作为高级用例，可以自定义用于打印的 CSS，例如调整字体、大小或页边距。请注意，<a class="reference-link" href="../../Theme%20development/Custom%20app-wide%20CSS.md">自定义应用级 CSS</a>不适用于打印。

为此：

*   创建一个 CSS [代码笔记](../../Note%20Types/Code.md)。
*   在要打印的笔记上，应用 `~printCss` 关系指向新创建的 CSS 代码笔记。
*   要将 CSS 应用于多个笔记，请考虑使用[可继承属性](../../Advanced%20Usage/Attributes/Attribute%20Inheritance.md)或<a class="reference-link" href="../../Advanced%20Usage/Templates.md">模板</a>。

例如，将文档的字体从主题或用户定义的字体更改为衬线字体：

```
body {
	--print-font-family: serif;
    --print-font-size: 11pt;
}
```

> [!IMPORTANT]
> 修改 `--print-font-family` 时，请确保更改在 `body` 级别而非 `:root` 级别进行，否则由于优先级规则将不会生效。

备注：

*   可以通过使用多个 `~printCss` 关系添加多个 CSS 笔记。
*   如果指向 `printCss` 的笔记没有正确的笔记类型或 mime 类型，它将被忽略。
*   如果从使用<a class="reference-link" href="../../Theme%20development/Custom%20app-wide%20CSS.md">自定义应用级 CSS</a>的先前版本迁移，无需 `@media print {`，因为该样式表仅用于打印。

## 底层原理

打印和导出为 PDF 使用相同的机制：笔记在单独的网页中单独渲染，然后发送到浏览器或 Electron 应用程序以进行打印或导出为 PDF。

渲染单个笔记的网页实际上可以在 Web 浏览器中访问。例如 `http://localhost:8080/#root/WWRGzqHUfRln/RRZsE9Al8AIZ?ntxId=0o4fzk` 变为 `http://localhost:8080/?print#root/WWRGzqHUfRln/RRZsE9Al8AIZ`。

在 Web 浏览器中访问打印笔记可以方便地进行调试，以了解为什么某个笔记渲染不佳。渲染机制与<a class="reference-link" href="Note%20List.md">笔记列表</a>中使用的机制类似。