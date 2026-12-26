# 应用链接

应用链接是以 `trilium://` 开头的地址，可从其他应用（如任务管理器、文档或脚本）中打开[桌面应用](../Installation%20%26%20Setup/Desktop%20Installation.md)里的笔记、搜索或日记笔记。

> [!IMPORTANT]
> 链接中的值必须进行 URL 编码：空格写作 `%20`，`#` 写作 `%23`，`/` 写作 `%2F`。从 Trilium 复制的链接已经过编码；这一点仅对手动编写的链接有影响，例如搜索或看板列的名称。

## 打开笔记

`trilium://notes/<noteId>` 打开具有该<a class="reference-link" href="Note%20ID.md">笔记 ID</a>的笔记。

链接也可以给出笔记在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>中的路径，即从某个祖先到该笔记本身、以斜杠分隔的笔记 ID 列表：

*   `trilium://notes/root/<parentId>/<noteId>` 打开位于树中该位置的笔记。
*   `trilium://notes/<parentId>/<noteId>` 打开位于该父笔记下的笔记。

这与 Trilium 在其他地方使用的笔记路径相同：在浏览器中，笔记的地址以 `#root/<parentId>/<noteId>` 结尾。

### 复制笔记链接

*   在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a>、[标签页](../Basic%20Concepts%20and%20Features/UI%20Elements/Tabs.md)的菜单或<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Breadcrumb.md">面包屑</a>的上下文菜单中选择 _复制笔记链接_。可在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _快捷键_ 中为 _复制笔记链接_ 分配键盘快捷键（默认未设置）。
*   在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>中右键点击笔记，选择 _高级_ → _复制笔记链接_。
*   在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>中用 <kbd>Ctrl</kbd>+<kbd>C</kbd> 复制笔记。与 _复制笔记链接_ 不同，将其作为纯文本粘贴会得到笔记的标题而不是地址。
*   编辑笔记时，右键点击[内部链接](../Note%20Types/Text/Links/Internal%20\(reference\)%20links.md)并选择 _复制链接_，即可复制指向其目标的链接，无需打开它。
*   若要手动编写链接，可在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>中使用 _高级_ → _复制笔记路径_，并将开头的 `#` 替换为 `trilium://notes/`，或仅使用笔记的 ID。

在桌面应用中，这些操作复制的是带有笔记完整路径的应用链接。在浏览器中，它们复制的是笔记的网页地址。当粘贴到接受格式化文本的应用（如文字处理器或电子邮件）中时，复制的链接会显示笔记的标题。

### 在 ID 与路径之间选择

*   仅含 ID 的链接在笔记移动后仍然有效，对于在树中只有单一位置的笔记来说已经足够。
*   对于[克隆笔记](../Basic%20Concepts%20and%20Features/Notes/Cloning%20Notes.md)（它出现在树中的多个位置），路径很重要：路径决定显示其中哪一个位置。
*   如果路径不再存在（例如因为某个祖先被移动），链接仍然有效：Trilium 会在该笔记的其他位置打开它。

### 打开链接时会发生什么

*   Trilium 窗口会来到前台。如果打开了多个窗口，链接会在最近使用的那个窗口中打开。
*   如果某个[标签页](../Basic%20Concepts%20and%20Features/UI%20Elements/Tabs.md)已经显示该笔记，Trilium 会切换到它。否则笔记会在新标签页中打开，且不进行[提升](../Basic%20Concepts%20and%20Features/Navigation/Note%20Hoisting.md)。
*   如果 Trilium 未运行，它会先启动，然后打开笔记。
*   如果数据库中不存在该笔记，Trilium 会显示错误。

## 打开笔记中的某个位置

指向笔记的链接也可以指向其内部的某个位置，笔记打开后 Trilium 会滚动到该位置。从这些位置复制的链接在其他应用中同样有效。

### 块

`trilium://notes/<noteId>?block=<blockId>` 会滚动到文本笔记的某个[块](../Note%20Types/Text/Block%20references.md)并高亮它，就像 Trilium 内部的块引用一样。块范围写作 `?block=<firstBlockId>:<lastBlockId>`。

要复制它，可在块手柄的菜单中选择 _复制引用_，或在文本的 _复制_ 子菜单中选择 _复制此块的引用_。文本笔记的标题也可通过<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Right%20Sidebar/Outline%20tab.md">大纲标签页</a>中的 _复制引用_ 以相同方式复制。

_将引用粘贴为链接_ 和 _将引用粘贴为摘录_ 也接受指向块的应用链接，即使是从其他应用复制的。

### 锚点

`trilium://notes/<noteId>?bookmark=<anchor>` 会在某个[锚点](../Note%20Types/Text/Anchors.md)处打开文本笔记，或在某个书签处打开 Word 或 OpenDocument Text 文件。要复制它，点击锚点并在其浮动工具栏中选择 _复制锚点引用链接_。

### 文档的标题

`trilium://notes/<noteId>?heading=<headingId>` 会在某个标题处打开 PDF、Word、OpenDocument Text 或 EPUB 文件。要复制它，在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Right%20Sidebar/Outline%20tab.md">大纲标签页</a>中选择该标题上的 _复制引用_。这也适用于作为笔记[附件](../Basic%20Concepts%20and%20Features/Notes/Attachments.md)的文档（见下文）。

### PDF 页面与注释

`trilium://notes/<noteId>?page=<pageNumber>` 会在某一页打开 PDF，`trilium://notes/<noteId>?page=<pageNumber>&annotation=<annotationId>` 会在某个注释处打开 PDF。要复制它们，请使用<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Right%20Sidebar/Outline%20tab.md">大纲标签页</a>中列出的页面和注释。

### 看板列与卡片

`trilium://notes/<noteId>?column=<column>` 和 `trilium://notes/<noteId>?card=<cardNoteId>` 会打开[看板](../Collections/Kanban%20Board.md)并高亮该列或卡片。要复制它们，在列或卡片的上下文菜单中选择 _复制引用_。

### 附件

`trilium://notes/<noteId>?viewMode=attachments&attachmentId=<attachmentId>` 会打开笔记并显示其某个文件[附件](../Basic%20Concepts%20and%20Features/Notes/Attachments.md)。要复制它，在附件的菜单中选择 _复制引用到剪贴板_。

## 搜索笔记

`trilium://search?q=<search>` 会显示搜索结果，就像在[搜索](../Basic%20Concepts%20and%20Features/Navigation/Search.md)栏中输入的一样。来自链接的搜索共用一个标签页，每次都会替换前一次；若要保留搜索，选择 _保存到笔记_。搜索内容必须进行 URL 编码：`trilium://search?q=meeting%20notes%20%23todo` 搜索 `meeting notes #todo`。单独的 `trilium://search` 会打开空搜索。

这对于从外部搜索 Trilium 的启动器或脚本很有用。

## 打开日记笔记

`trilium://calendar/days/today` 会打开今天的日记笔记（见<a class="reference-link" href="Advanced%20Showcases/Day%20Notes.md">日记笔记</a>），如果它尚不存在则创建它，就像 _今天_ 启动器一样。这对于指向日记的桌面快捷方式很方便。

`trilium://calendar/days/<YYYY-MM-DD>` 会打开该日期的笔记，例如 `trilium://calendar/days/2026-12-20`。与今天的笔记不同，其他日期的笔记不会自动创建：如果它不存在，Trilium 会提示并提供 _创建_ 按钮。

## 将应用链接粘贴到 Trilium 中

将地址为应用链接的链接粘贴到<a class="reference-link" href="../Note%20Types/Text.md">文本</a>笔记中，会将其转换为指向该笔记的[内部链接](../Note%20Types/Text/Links/Internal%20\(reference\)%20links.md)。作为纯文本粘贴的应用链接会保持为文本。

## 哪些安装可以打开链接

操作系统会将 `trilium://` 链接发送给已注册处理此类链接的 Trilium 安装：

| 安装方式 | 是否打开链接 |
| --- | --- |
| Windows 安装程序 | 是。Trilium 每次启动时都会注册自身，卸载时会移除注册。 |
| macOS（`.dmg`） | 是，应用位于 _应用程序_ 文件夹后即可。 |
| Linux `.deb` 和 `.rpm` 包 | 是。 |
| 来自 Flathub 的 Flatpak | 是。 |
| AppImage | 仅当 AppImage 管理器（如 Gear Lever 或 AppImageLauncher）将其集成到桌面时。 |
| 便携版（Windows 和 Linux 上的 `.zip`） | 否。请改为在命令行中传递链接（见下文）。 |

当多个安装都能打开链接时，由操作系统决定哪一个接收它们。在 Windows 上，是最后启动的那个安装。在 Linux 上，运行 `xdg-mime default <name>.desktop x-scheme-handler/trilium` 来选择，其中 `<name>.desktop` 是该安装的桌面文件（`.deb` 和 `.rpm` 包为 `trilium.desktop`，Flatpak 为 `org.triliumnotes.Trilium.desktop`）。

## 从命令行打开链接

如果某个安装无法自行打开链接，可以改为将链接作为参数传递给 Trilium 可执行文件，这在脚本中同样有效：

```sh
trilium "trilium://notes/<noteId>"
```

如果 Trilium 已在运行，新进程会将链接传递给正在运行的实例并退出。

## 安全性

任何应用或网页都可以打开 `trilium://` 链接，因此应用链接只会打开内容：它绝不会编辑、移动或删除笔记。唯一的例外是 `trilium://calendar/days/today`，它会在今天的日记笔记缺失时创建它，就像 _今天_ 启动器一样。指向其他日期的链接会先通过 _创建_ 按钮询问。

## 故障排除

如果点击链接没有任何反应：

*   检查该安装是否能够打开链接（见[哪些安装可以打开链接](#which-installations-open-links)）。在 Windows 上，安装或更新后启动一次 Trilium，以便它重新注册自身。
*   在 Linux 上，`xdg-mime query default x-scheme-handler/trilium` 会显示哪个桌面文件接收链接。如果它没有显示任何内容，或显示的是另一个安装，请按上文所述用 `xdg-mime default` 选择一个。
*   Trilium 会忽略无法读取的链接，且不会来到前台。要确认这一点，请检查[后端日志](../Troubleshooting/Error%20logs/Backend%20\(server\)%20logs.md)（<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Global%20menu.md">全局菜单</a>中的 _高级_ → _后端日志_）中是否有以 "Ignored an app link that is not valid" 开头的行。

## 限制

*   应用链接仅在桌面应用中有效。在浏览器中，页面地址本身就是指向笔记的链接。
*   应用链接无法创建或更改笔记，也不会向打开它们的应用返回任何内容（不支持 `x-callback-url`）。
*   Trilium 内部的链接可以包含比上文列出的更多的内容，例如用于笔记源码的 `?viewMode=source`。应用链接会丢弃这些内容，以及任何无效的值（例如不是数字的页码），并照常打开笔记。
*   链接不标识它所属的数据库。由于笔记在与同一服务器同步的每个实例上都保持相同的 ID，因此同一链接在所有这些实例上都有效。
*   Trilium 无法理解的链接（例如不以 `trilium://notes/`、`trilium://search` 或 `trilium://calendar/days/` 开头的链接）会被忽略并记录到后端日志中。