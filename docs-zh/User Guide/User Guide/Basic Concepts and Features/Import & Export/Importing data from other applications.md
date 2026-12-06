# 从其他应用程序导入数据
从 v0.104.0 版本开始，Trilium 的导入器扩展到了针对特定应用程序的导入。与标准的 HTML 或 <a class="reference-link" href="Markdown.md">Markdown</a> 导入/导出不同，这些导入器是为支持特定应用程序的功能和笔记结构而量身定制的。

## 支持的应用程序

*   <a class="reference-link" href="Importing%20data%20from%20other%20applications/Microsoft%20OneNote.md">Microsoft OneNote</a>，通过使用 Microsoft Graph 连接你的账户。
*   <a class="reference-link" href="Importing%20data%20from%20other%20applications/Notion.md">Notion</a>，通过 ZIP 导出。
*   <a class="reference-link" href="Importing%20data%20from%20other%20applications/Google%20Keep.md">Google Keep</a>，通过来自 _Google Takeout_ 的 ZIP 导出（Keep 没有专用的导出机制）。
*   <a class="reference-link" href="Importing%20data%20from%20other%20applications/Evernote.md">Evernote</a>，通过 ENEX 导出。
*   <a class="reference-link" href="Importing%20data%20from%20other%20applications/Anytype.md">Anytype</a>，通过 JSON 导出。
*   <a class="reference-link" href="Importing%20data%20from%20other%20applications/Obsidian.md">Obsidian</a>，通过库的 ZIP 包。
*   <a class="reference-link" href="Importing%20data%20from%20other%20applications/Samsung%20Notes.md">Samsung Notes</a>，通过其自有文件（`.sdocx`）。

来自 [RNote](https://rnote.flxzt.net/)（`.rnote` 文件）和 [Xournal++](https://xournalpp.github.io/)（`.xopp` 文件，以及来自 Xournal 的 `.xoj` 文件）的绘图无需自己的导入器：像导入其他任何文件一样导入该文件，它就会成为一个<a class="reference-link" href="../../Note%20Types/Handwriting.md">手写</a>笔记。每种导入所保留的内容在该页面的 _从 RNote 导入_ 和 _从 Xournal++ 导入_ 下有所描述。

## 从另一个应用程序导入数据

要从某个应用程序导入，有两种方式可以访问导入对话框：

*   在<a class="reference-link" href="../UI%20Elements/Note%20Tree.md">笔记树</a>中，右键点击一个笔记并选择 _导入到笔记_。
*   在<a class="reference-link" href="../UI%20Elements/Note%20menu.md">笔记菜单</a>中，选择 _导入文件_。

顶部会显示一个受支持应用程序的列表，每个都有各自的配置。只需点击其中一个，然后按照屏幕上的说明操作即可。

## 致谢

*   Trilium 的导入器受 Obsidian 的 [Importer 插件](https://github.com/obsidianmd/obsidian-importer)（依据 MIT 许可证授权）启发，例如关于 OneNote 连接流程或 Notion ID 管理方面。