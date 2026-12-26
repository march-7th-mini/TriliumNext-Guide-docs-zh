# 笔记菜单
<figure class="image image-style-align-right image_resized" style="width:25.95%;"><img style="aspect-ratio:402/988;" src="Note menu_image.png" width="402" height="988"></figure>

笔记菜单包含针对当前笔记的各种操作和配置。它位于<a class="reference-link" href="Note%20buttons.md">笔记按钮</a>区域（在<a class="reference-link" href="../Notes/Title.md">标题</a>的右侧）。

每个分屏都有各自的笔记菜单，作用于该分屏中显示的笔记。不适用于当前笔记的条目仍会列出，但会显示为灰色；而仅存在于某些笔记的条目（在_笔记专属条目_中描述）只会在那些笔记上出现。

## 导航笔记

这些条目是菜单顶部的一排图标，每个图标都有一个简短的标题。将鼠标悬停在上面会显示其完整名称和键盘快捷键。在手机上的快速编辑中，由于只剩下_查找_，它会作为普通条目列出。

*   <span class="tn-icon bx bx-file-find"></span> _查找_ 打开<a class="reference-link" href="../Navigation/Search%20in%20note.md">在笔记中搜索</a>栏，用于在当前笔记中查找和替换文本。在桌面应用程序中，同一栏可通过 <kbd>Ctrl</kbd>+<kbd>F</kbd> 打开。
    *   它适用于<a class="reference-link" href="../../Note%20Types/Text.md">文本</a>、<a class="reference-link" href="../../Note%20Types/Code.md">代码</a>、<a class="reference-link" href="../../Note%20Types/Mind%20Map.md">思维导图</a>和<a class="reference-link" href="../../Note%20Types/Spreadsheets.md">电子表格</a>笔记、<a class="reference-link" href="../../Collections.md">集合</a>、PDF 文件，以及任何以<a class="reference-link" href="../../Advanced%20Usage/Note%20source.md">笔记源码</a>形式显示的笔记。
*   <span class="tn-icon bx bx-paperclip"></span> _附件_ 将笔记切换到其<a class="reference-link" href="../Notes/Attachments.md">附件</a>列表，在那里可以上传、打开、下载、重命名或删除附件。
*   <span class="tn-icon bx bxs-network-chart"></span> _笔记地图_ 在弹出窗口中打开当前笔记的笔记地图，显示其链接和层级结构（参见<a class="reference-link" href="../../Advanced%20Usage/Note%20Map%20(Link%20map%2C%20Tree%20map).md">笔记地图（链接地图、树状地图）</a>），与<a class="reference-link" href="Right%20Sidebar.md">右侧边栏</a>中<a class="reference-link" href="Right%20Sidebar/Connections%20tab.md">连接选项卡</a>里地图的展开按钮相同。

## 笔记属性

此部分中的开关会立即生效：

*   <span class="tn-icon bx bx-share-alt"></span> _共享_ 通过<a class="reference-link" href="../../Advanced%20Usage/Sharing.md">共享</a>功能发布笔记，将其克隆到_共享笔记_树中。
    *   关闭它会从该树中移除克隆。如果该笔记仅作为共享笔记存在，Trilium 会要求确认，因为取消共享会将其删除。
    *   该开关在根笔记、_共享笔记_笔记本身以及系统笔记上不可用。
*   <span class="tn-icon bx bx-lock-alt"></span> _保护笔记_ 对笔记进行加密，使其成为<a class="reference-link" href="../Notes/Protected%20Notes.md">受保护的笔记</a>之一。如果没有活动的受保护会话，Trilium 会先要求输入密码。仅影响当前笔记，不影响其子笔记。
*   <span class="tn-icon bx bx-bookmark"></span> _书签_ 将笔记添加到显示在<a class="reference-link" href="Launch%20Bar.md">启动栏</a>中的<a class="reference-link" href="../Navigation/Bookmarks.md">书签</a>，或从中移除。
*   <span class="tn-icon bx bx-copy-alt"></span> _模板_ 将笔记标记为<a class="reference-link" href="../../Advanced%20Usage/Templates.md">模板</a>之一（通过添加 `#template` 标签），使其在创建新笔记时可用。
*   <span class="tn-icon bx bx-expand-horizontal"></span> _全宽_ 通过添加 `#fullContentWidth` 标签，让笔记使用窗口的整个宽度，而不是<a class="reference-link" href="Content%20width.md">内容宽度</a>中设置的限制。对于始终以全宽显示的笔记类型，不会列出此项。
*   <span class="tn-icon bx bx-sun"></span> _始终浅色_ 通过添加 `#alwaysLight` 标签，使<a class="reference-link" href="../../Note%20Types/Canvas.md">画布</a>、<a class="reference-link" href="../../Note%20Types/Spreadsheets.md">电子表格</a>或<a class="reference-link" href="../../Note%20Types/Handwriting.md">手写</a>笔记的内容在深色主题下保持浅色，而窗口的其余部分保持深色。仅对这些笔记类型列出。

此部分中的两个子菜单：

*   <span class="tn-icon bx bx-file"></span> _笔记类型_ 将笔记的类型更改为任意<a class="reference-link" href="../../Note%20Types.md">笔记类型</a>；当前类型会被勾选。如果笔记已有内容，Trilium 会先要求确认，因为内容通常不会保留。<a class="reference-link" href="../../Note%20Types/Converting%20between%20note%20types.md">在笔记类型之间转换</a>。
    *   对于<a class="reference-link" href="../../Note%20Types/Code.md">代码</a>笔记，语言则在<a class="reference-link" href="Status%20bar.md">状态栏</a>中选择。
*   <span class="tn-icon bx bx-edit-alt"></span> _可编辑_ 控制笔记何时以只读方式打开（参见<a class="reference-link" href="../Notes/Read-Only%20Notes.md">只读笔记</a>）：
    *   _自动_（默认）：笔记可编辑，除非它足够长以至于自动以只读方式打开。
    *   _只读_：笔记始终以只读方式打开，但在按下_编辑笔记_后仍可编辑。
    *   _始终可编辑_：无论长度如何，笔记始终可编辑。

## 导入、导出和打印

*   <span class="tn-icon bx bx-import"></span> _导入文件_ 打开导入对话框，将文件作为当前笔记的子笔记导入。参见<a class="reference-link" href="../Import%20%26%20Export.md">导入与导出</a>。在<a class="reference-link" href="../../Note%20Types/Saved%20Search.md">保存的搜索</a>笔记上不可用。
*   <span class="tn-icon bx bx-export"></span> _导出_ 列出导出格式，可导出笔记及其所有后代，或仅导出笔记本身；没有子笔记的笔记只提供后者。在没有子笔记的代码笔记上，_下载_ 会取代_导出_，将笔记保存为文件。参见<a class="reference-link" href="../Import%20%26%20Export.md">导入与导出</a>。
*   <span class="tn-icon bx bx-printer"></span>_打印…_（桌面端）或_打印/导出为 PDF…_（浏览器端）用于打印笔记或将其保存为 PDF 文件。在桌面端，_导出_ → _PDF…_ 会打开打印预览并选中_另存为 PDF_。参见<a class="reference-link" href="../Notes/Printing%20%26%20Exporting%20as%20PDF.md">打印与导出为 PDF</a>，其中包括哪些笔记类型和集合可以打印。
*   <span class="tn-icon bx bx-link"></span> _复制笔记链接_ 复制指向该笔记的链接，粘贴到其他应用程序中同样有效。参见<a class="reference-link" href="../../Advanced%20Usage/App%20links.md">应用链接</a>。

<a class="reference-link" href="../../Note%20Types/Mermaid%20Diagrams.md">Mermaid 图表</a>、<a class="reference-link" href="../../Note%20Types/Mind%20Map.md">思维导图</a>和<a class="reference-link" href="../../Note%20Types/Canvas.md">画布</a>笔记，以及将其绘制为图片的插件笔记类型，会在_导出_下列出其图片、_SVG_ 和 _PNG_；而<a class="reference-link" href="../../Note%20Types/Spreadsheets.md">电子表格</a>则列出 _Excel_（`.xlsx`）和 _CSV_（`.csv`）。打开的画布还会列出_图片…_，它会打开带有更多选项（如深色或透明背景）的导出对话框。

## 修订版本

这些条目管理笔记的<a class="reference-link" href="../Notes/Note%20Revisions.md">笔记修订版本</a>：

*   <span class="tn-icon bx bx-history"></span>_笔记修订版本…_ 打开修订版本对话框，在那里可以预览、与当前版本比较、下载或恢复以前的版本。其旁边的箭头会打开立即保存修订版本的条目。在移动端，点击它会打开这些条目，其中_笔记修订版本…_排在第一位。
    *   <span class="tn-icon bx bx-save"></span>_保存修订版本_ 立即保存笔记的修订版本，而不是等待下一次自动快照。
    *   <span class="tn-icon bx bx-purchase-tag"></span>_保存命名修订版本…_ 同样立即保存修订版本，但会先要求输入更改的简短描述，该描述会显示在修订版本对话框中。

## 笔记专属条目

以下条目仅在某些笔记上出现：

*   <span class="tn-icon bx bx-pencil"></span>_编辑笔记_ 在笔记当前为只读时出现在菜单顶部。它启用编辑，直到笔记关闭。
*   <span class="tn-icon bx bx-align-justify"></span>_自动换行_ 在<a class="reference-link" href="../../Note%20Types/Code.md">代码</a>笔记、<a class="reference-link" href="../../Note%20Types/Mermaid%20Diagrams.md">Mermaid 图表</a>以及在预览旁显示其源码的插件笔记类型上出现在菜单顶部，用于设置此笔记中长行是否换行：
    *   _自动_（默认）遵循<a class="reference-link" href="Options.md">选项</a> → _代码笔记_ → _在代码笔记中换行_。
    *   _开_ 和 _关_ 通过设置 `#wrapLines` 标签，仅对此笔记覆盖该设置。
*   <span class="tn-icon bx bx-paperclip"></span>_转换为附件_ 出现在没有子笔记且只有一个父笔记（该父笔记为<a class="reference-link" href="../../Note%20Types/Text.md">文本</a>笔记）的图片笔记上。确认后，它会将图片转换为其父笔记的附件并在那里打开。参见<a class="reference-link" href="../Notes/Attachments.md">附件</a>。
*   <span class="tn-icon bx bx-note"></span>_转换为文本笔记_ 出现在包含 Word、OpenDocument Text 或 RTF 文档的<a class="reference-link" href="../../Note%20Types/File.md">文件</a>笔记上。确认后，Trilium 会保存一个修订版本并将文档转换为可编辑的<a class="reference-link" href="../../Note%20Types/Text.md">文本</a>笔记。参见<a class="reference-link" href="../../Note%20Types/Converting%20between%20note%20types.md">在笔记类型之间转换</a>。
*   <span class="tn-icon bx bx-detail"></span>_重新渲染笔记_ 出现在<a class="reference-link" href="../../Note%20Types/Render%20Note.md">渲染笔记</a>上，再次运行其脚本以刷新输出。
*   <span class="tn-icon bx bx-cog"></span>_看板属性_ 出现在<a class="reference-link" href="../../Collections/Kanban%20Board.md">看板</a>上，用于配置其列、卡片属性和卡片模板。
*   <span class="tn-icon bx bx-cog"></span>_日历属性_ 出现在创建事件的<a class="reference-link" href="../../Collections/Calendar.md">日历</a>上，用于配置其事件模板。
*   <span class="tn-icon bx bx-cog"></span>_地理地图属性_ 出现在<a class="reference-link" href="../../Collections/Geo%20Map.md">地理地图</a>上，用于配置其地图设置以及[图片地图](../../Collections/Geo%20Map/Image%20maps.md)的图片。
*   <span class="tn-icon bx bx-cog"></span>_表格属性_ 出现在<a class="reference-link" href="../../Collections/Table.md">表格</a>上，用于配置它显示哪些笔记。

## 高级

<span class="tn-icon bx bx-wrench"></span>_高级_ 子菜单将较少使用的操作归为一组：

*   <span class="tn-icon bx bx-file-find"></span>_在外部打开_（仅桌面应用程序）将笔记保存到临时文件，并在操作系统关联的应用程序中打开它。Trilium 会监视该文件：每次保存时，打开它的窗口中的通知会提供将修改后的版本上传回笔记的选项，同时将当前内容保留为修订版本。操作系统会作为程序运行的文件（如 `.exe`、`.bat`、`.ps1` 或 `.lnk` 文件）不会被打开；_打开方式…_ 仍可在你选择的应用程序中打开它。在<a class="reference-link" href="../../Collections.md">集合</a>和<a class="reference-link" href="../../Note%20Types/Saved%20Search.md">保存的搜索</a>笔记上不可用。
*   <span class="tn-icon bx bx-customize"></span>_打开方式…_（仅桌面应用程序）与_在外部打开_类似，但允许你选择用于打开文件的应用程序。参见下方的[打开方式](#open-with)。
*   <span class="tn-icon bx bx-code"></span>_笔记源码_ 显示<a class="reference-link" href="../../Advanced%20Usage/Note%20source.md">笔记源码</a>，即笔记存储时的确切内容。
*   <span class="tn-icon bx bxl-markdown"></span>_转换为 Markdown 笔记_（在文本笔记上）和_转换为文本笔记_（在 Markdown 笔记上）在富文本和 Markdown 之间切换笔记。确认后，Trilium 会保存一个修订版本并转换内容；该修订版本允许在丢失某些格式时回退。参见<a class="reference-link" href="../../Note%20Types/Converting%20between%20note%20types.md">在笔记类型之间转换</a>。
*   <span class="tn-icon bx bx-collapse-alt"></span>_压缩图片_ 打开一个对话框，用于减小笔记中图片的大小。它会列出找到的图片及其占用的空间，并提供以下选项：
    
    *   调整大于所选尺寸的图片的大小。
    *   保留或压缩 JPEG 图片。
    *   保留、优化或将 PNG 图片转换为 JPEG。
    *   _同时处理子笔记_，以包含此笔记下方笔记中的图片。
    
    压缩无法撤销。图片也可以在上传时自动压缩，参见<a class="reference-link" href="../../Note%20Types/Text/Images.md">图片</a>。
*   <span class="tn-icon bx bx-text"></span>_查看 OCR 文本_（在图片和文件笔记上）显示通过<a class="reference-link" href="../../Advanced%20Usage/Text%20Extraction%20(OCR).md">文本提取（OCR）</a>从笔记中提取的文本。如果笔记尚未处理，对话框会提供_处理 OCR_。
*   <span class="tn-icon bx bx-world"></span>_在服务器上打开笔记_（仅桌面应用程序，在配置了<a class="reference-link" href="../../Installation%20%26%20Setup/Synchronization.md">同步</a>时列出）在 Web 浏览器中打开同步服务器上的同一笔记。

## 打开方式

_高级_ 子菜单中的 <span class="tn-icon bx bx-customize"></span>_打开方式…_ 会在你选择的应用程序中打开笔记，而不是操作系统关联其类型的应用程序。与_在外部打开_一样，Trilium 会将笔记保存到临时文件、监视它，并提供将修改后的版本上传回笔记的选项。该条目仅在桌面应用程序中可用；附件也提供相同的操作。

*   在 Windows 上，系统的_打开方式_对话框会列出已安装的应用程序。
*   在 Linux 上，应用程序选择器来自桌面门户（`xdg-desktop-portal`），因此在 Flatpak 中也能使用。
*   在 Flathub 版本中，_在外部打开_也通过桌面门户进行，根据系统策略，在首次打开某文件类型的几次可能会显示应用程序选择器；_打开方式…_ 则始终显示它。
*   在 macOS 上，会在_应用程序_文件夹中打开文件选择器；笔记会在你选择的应用程序中打开，与 Finder 中的_打开方式_ → _其他…_ 相同。

如果无法显示应用程序选择器（例如 Linux 上没有运行桌面门户），Trilium 会报告错误而不是打开文件。_在外部打开_仍会在默认应用程序中打开它。

### 在 Linux 上向选择器添加应用程序

门户只列出为该文件类型注册的应用程序。文本编辑器通常注册为纯文本但不注册为 HTML，因此在打开文本笔记（保存为 HTML 文件）时它们不会出现。

要在不更改默认应用程序的情况下让编辑器出现，请在 `~/.config/mimeapps.list` 的 `[Added Associations]` 下添加它，使用编辑器的 `.desktop` 文件名：

```ini
[Added Associations]
text/html=org.gnome.TextEditor.desktop;
```

大多数文件管理器的_用其他应用程序打开_条目会添加相同的行。

## 提醒

<span class="tn-icon bx bx-alarm"></span>_设置提醒…_ 在对话框中打开笔记的提醒，可在其中添加、更改和移除提醒。参见<a class="reference-link" href="../Notifications/Reminders.md">提醒</a>。

## 删除笔记

<span class="tn-icon bx bx-trash"></span>_删除笔记_ 为当前笔记及其子树打开删除对话框。对话框会列出将被删除的笔记和将被断开的关系，并提供以下选项：

*   如果笔记在其他位置被克隆，也删除该笔记的其他克隆。否则，只移除当前位置，笔记保留在其他位置。参见<a class="reference-link" href="../Notes/Cloning%20Notes.md">克隆笔记</a>。
*   _永久擦除_ 而不是通常的软删除。此操作无法撤销。

未擦除而删除的笔记可以恢复，参见<a class="reference-link" href="../Notes/Restoring%20Deleted%20Notes.md">恢复已删除的笔记</a>。

## 限制

*   笔记菜单在启动器上不可用。
*   在<a class="reference-link" href="Options.md">选项</a>和应用内帮助的笔记上，大多数条目显示为灰色，因为这些笔记无法被导入、删除或拥有修订版本。两者之中，只有应用内帮助可以导出，参见<a class="reference-link" href="../Import%20%26%20Export.md">导入与导出</a>。
*   [笔记属性](#note-properties)部分仅在显示笔记本身时列出，而不是其<a class="reference-link" href="../Notes/Attachments.md">附件</a>或<a class="reference-link" href="../../Advanced%20Usage/Note%20source.md">笔记源码</a>。
*   在<a class="reference-link" href="../Navigation/Quick%20edit.md">快速编辑</a>中，不会列出_笔记地图_、_全宽_和_转换为附件_。

## 移动端支持

在<a class="reference-link" href="../../Installation%20%26%20Setup/Mobile%20Frontend.md">移动端前端</a>上，笔记菜单从屏幕底部以面板形式打开。除了上述条目外，它还包含桌面布局放在其他位置的项：

*   面板最顶部图标行中还有两个图标，从左到右依次为 <span class="tn-icon bx bx-dock-right"></span> _新建分屏_、_笔记地图_、_查找_ 和 <span class="tn-icon bx bx-plus"></span> _子笔记_：当选项卡中没有分屏时，_新建分屏_ 会打开一个<a class="reference-link" href="Split%20View.md">分屏视图</a>；_子笔记_ 则在当前笔记下创建笔记。
*   图标行下方的_反链_和_笔记路径_，用于打开<a class="reference-link" href="../../Note%20Types/Text/Links/Backlinks.md">反链</a>和笔记的其他位置。
*   其下方的 <span class="tn-icon bx bx-paperclip"></span> _附件_ 和 <span class="tn-icon bx bx-list-check"></span> _属性_，分别打开笔记的附件和属性，并显示笔记拥有的数量。Trilium 为自身生成的系统附件不计为附件，笔记内容创建的链接不计为属性。在笔记无法编辑的地方，_属性_不可用。在移动端，_附件_列在这里而不是图标行中。
*   笔记类型的自定义按钮（例如<a class="reference-link" href="../../Note%20Types/File.md">文件</a>上的 <span class="tn-icon bx bx-folder-open"></span>_上传新修订版本_）。文件或图片的_下载_位于_导出_的位置。
*   _关闭此窗格_，位于<a class="reference-link" href="Split%20View.md">分屏视图</a>的第二个笔记上。
*   <span class="tn-icon bx bx-slider-alt"></span> _笔记设置_，位于_保护笔记_下方，它在单独的页面上打开_共享_和_书签_，然后是_笔记类型_、_模板_和_全宽_，以及笔记的语言：<a class="reference-link" href="../../Note%20Types/Text.md">文本</a>笔记上的内容语言（参见<a class="reference-link" href="../../Note%20Types/Text/Content%20language%20%26%20Right-to-left%20support.md">内容语言与从右到左支持</a>），以及<a class="reference-link" href="../../Note%20Types/Code.md">代码</a>笔记上的代码语言。_可编辑_的选项列在该页面末尾，位于各自的标题下，而不是在进一步的子菜单中。
*   <span class="tn-icon bx bx-info-circle"></span> _笔记信息_，位于_笔记设置_下方，它在单独的页面上打开笔记的日期、类型、ID 和大小，最后是_显示相似笔记_（参见<a class="reference-link" href="../Navigation/Similar%20Notes.md">相似笔记</a>）。