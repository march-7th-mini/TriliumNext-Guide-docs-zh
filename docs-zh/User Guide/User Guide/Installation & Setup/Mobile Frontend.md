# 移动端前端
<figure class="image image-style-align-right image_resized" style="width:33.52%;"><img style="aspect-ratio:1242/2688;" src="Mobile Frontend_IMG_1765.PNG" width="1242" height="2688"></figure>

Trilium 拥有一个针对触屏设备（智能手机和平板电脑）优化的移动端 Web 前端。它会在登录过程中根据浏览器检测自动激活。

与完整的桌面版本相比，移动端前端的功能较为有限。详情请参见下文。

## Android 应用

Trilium 在 [Google Play](https://play.google.com/store/apps/details?id=org.triliumnotes.trilium) 上提供 Android 应用。该应用显示本页所述的移动端前端，但会在设备上保留笔记的完整副本，因此可以离线使用。要与桌面应用或服务器共享笔记，请设置与运行相同版本 Trilium 的服务器的 <a class="reference-link" href="Synchronization.md">同步</a>。

每个版本的 APK 也附在其 [GitHub 发布页](https://github.com/TriliumNext/Trilium/releases/latest)上，供没有 Google Play 的设备使用。

## 布局基础

与桌面版本不同，移动版本的 UI 略有差异，旨在更好地适应手机受限的屏幕。

以下是桌面版本与移动版本之间差异的非详尽列表：

*   在手机上，<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>位于笔记下方。屏幕左上角的 <span class="tn-icon bx bx-chevron-left"></span> 按钮会将笔记滑开以显示笔记树，显示的是包含该笔记的文件夹，且该笔记处于高亮状态。从笔记树中打开笔记会将其滑回。
    *   要返回笔记而不再次打开它，请点击笔记树右上角带有 <span class="tn-icon bx bx-chevron-right"></span> 图标的标题，无论笔记树当前显示的是哪个文件夹。
    *   从屏幕左边缘滑动也会显示笔记树，但根据平台不同，系统或浏览器的返回手势可能会接管此操作。
    *   每个标签页都会记住它显示的是笔记树还是笔记，对于停留在笔记树上的标签页，还会记住笔记树所显示的文件夹。切换标签页会同时恢复这两者。一旦标签页再次显示其笔记，其笔记树会回到包含该笔记的文件夹。
    *   新标签页会在笔记树的根节点打开，如果有 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Navigation/Workspaces.md">工作区</a>和 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Navigation/Bookmarks.md">书签</a>，它们会列在其上方。在较宽的屏幕上，书签不会列在那里，因为启动栏的*书签*按钮中包含了它们。点击工作区可将标签页提升到其中。
    *   在 Android 应用中，系统返回手势或按钮会先关闭顶部的菜单或对话框，然后关闭 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a>中的设置页面，然后将笔记滑开以显示笔记树，然后在笔记树中向上移动一级。在笔记树顶部，它会使应用进入后台。
    *   在较宽的屏幕上，例如任意方向的平板电脑，笔记树会作为侧边栏显示在笔记旁边。启动栏的 <span class="tn-icon bx bx-chevrons-left"></span> 按钮可隐藏和显示它：横屏时位于启动栏底部，竖屏时位于启动栏起始处，此时启动栏停留在屏幕底部。该选择会与桌面版本的左侧面板一起被记住。当笔记树隐藏时，其边缘的 <span class="tn-icon bx bx-chevron-right"></span> 条会将其短暂地显示在笔记上方：点击笔记可再次隐藏它，或点击 <span class="tn-icon bx bx-chevrons-left"></span> 按钮使其保持显示。拖动笔记树与笔记之间的线可调整笔记树的大小；设备会在两种方向下保持该宽度，最大为屏幕的 60%。
    *   有子笔记的笔记会显示一个 <span class="tn-icon bx bx-chevron-right"></span>（在 iOS 上，前面会显示它列出的子笔记数量）：点击它会列出其子笔记，点击任何其他笔记则会打开它。在手机上，列出子笔记的笔记位于顶部，并带有其内容预览；点击它或其底部的*打开*可打开它。在较宽的屏幕上，点击有子笔记的笔记也会在笔记树旁边打开它，返回会在笔记树旁边打开该笔记的父笔记，而笔记树顶部的 <span class="tn-icon bx bx-plus"></span> 和 <span class="tn-icon bx bx-dots-horizontal-rounded"></span> 按钮会为其添加子笔记并打开其菜单。
    *   长按笔记可显示<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree/Note%20tree%20contextual%20menu.md">笔记树上下文菜单</a>。从该菜单在新标签页中打开笔记会使笔记树保持在屏幕上，因此你可以连续打开多个笔记。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Navigation/Quick%20search.md">快速搜索</a>栏也显示在笔记树顶部。
*   完整的<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Navigation/Search.md">搜索</a>功能可以从<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Global%20menu.md">全局菜单</a>或<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Launch%20Bar.md">启动栏</a>（如果已配置）触发。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Global%20menu.md">全局菜单</a>更短：省略了*新建窗口*和*键盘快捷键*，而*切换到桌面版本*位于*高级*下。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Launch%20Bar.md">启动栏</a>显示在屏幕底部。在较宽的屏幕上，例如横屏的平板电脑，它改为显示在屏幕左侧的垂直栏，<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Global%20menu.md">全局菜单</a>位于其顶部。
    *   在手机上，启动栏使用与桌面版本不同的图标配置。平板电脑显示桌面启动栏。有关如何配置它的更多信息，请参见专门的页面。
    *   在手机上，启动栏还包含<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notifications.md">通知</a>的 <span class="tn-icon bx bx-bell"></span> 铃铛。在平板电脑上，铃铛位于标签栏中。
*   大多数与笔记相关的操作都集中在笔记右上角的水平省略号图标中。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Right%20Sidebar.md">右侧边栏</a>被笔记面板取代，这是一个从屏幕底部打开的抽屉，通过那些省略号左侧的 <span class="tn-icon bx bx-dock-bottom"></span> 按钮打开。其标签页（大纲、属性、连接、AI对话和小组件）通过抽屉底部的栏切换。
    *   在较宽的屏幕上，例如任意方向的平板电脑，改为显示桌面版本的右侧边栏，覆盖在笔记上方：那些省略号左侧的 <span class="tn-icon bx bx-dock-right"></span> 按钮可显示它，屏幕右边缘的 <span class="tn-icon bx bx-chevron-left"></span> 条也可显示它。点击笔记可再次隐藏它。
*   在文本笔记中，格式工具栏位于屏幕底部。请参见下文的*编辑文本笔记*。
*   在 iOS 上，标题行、启动栏、格式工具栏、从屏幕底部打开的菜单以及（在手机上）短对话框的按钮是半透明的面板，悬浮在屏幕边缘之外，笔记会在标题行和启动栏下方滚动。在手机上，高度超过屏幕一半的对话框是不透明的，并附着在屏幕底部；在平板电脑上，对话框悬浮在屏幕中央，与桌面版相同。要使面板不透明，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → *外观* → *性能*，然后关闭*菜单、弹出窗口和面板的背景效果*。在 Android 上，该选项不显示，它们始终是不透明的。
*   当屏幕键盘打开时，右下角（键盘正上方）的 <span class="tn-icon bx bxs-keyboard"></span> 按钮可将其隐藏。在文本笔记中，该按钮位于格式工具栏的右端。当格式工具栏的菜单打开并取代键盘时，该按钮变为 <span class="tn-icon bx bx-x"></span>，用于关闭菜单并恢复键盘。这在所有笔记类型和所有文本字段中都有效，并且是在 iOS 应用中隐藏键盘的唯一方式，因为该平台的键盘没有*完成*按钮。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Tabs.md">标签页</a>归组在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Launch%20Bar.md">启动栏</a>中的标签页切换器下，标签页以全屏网格形式显示并带有预览以便于切换，还有重新打开已关闭标签页等额外选项。在手机上，停留在笔记树上的标签页会显示它所在的文件夹，并高亮该标签页的笔记，而不是笔记的预览。
    *   在较宽的屏幕上，例如横屏的平板电脑，标签页改为显示在笔记上方的标签栏中，与桌面版相同，后退和前进按钮位于它们之前。
    *   当启动栏位于屏幕底部时，在其任意位置向左或向右滑动可切换到下一个或上一个标签页，而无需打开切换器。这在标签页切换器位于启动栏中且启动栏的所有按钮都能容纳在屏幕上时有效；当它们无法容纳时，滑动会改为滚动启动栏。页面会跟随你的手指移动，并在手指到达屏幕边缘时到达另一个标签页：如果未滑过三分之一就松开，则停留在当前标签页，除非你快速滑动。超过第一个或最后一个标签页时，页面只会稍微拉伸，松开后会弹回。
*   自 v0.100.0 起，<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Split%20View.md">分屏视图</a>也可在移动视图中使用，但最多同时显示两个窗格。分屏是垂直显示而非水平显示。

## 编辑文本笔记

### 格式工具栏

在文本笔记中，格式工具栏作为单行位于屏幕底部，可横向滚动。它仅在你编辑文本时显示，当你隐藏键盘或移动到另一个字段（如笔记标题）时会隐藏。从左到右，它包含：

*   *撤销*和*重做*，因为屏幕键盘没有对应的按键。
*   一个高亮的按钮，显示光标所在的元素，例如*表格 ›*或*列表 ›*（当光标位于其中时）。请参见下文的*表格、图像和其他元素*和*列表*。
*   <span class="tn-icon cke cke-trilium-block-type"></span> 块类型按钮、<span class="tn-icon cke cke-plus"></span> 用于插入内容，以及 <span class="tn-icon cke cke-text"></span> 用于应用于文本的格式。
*   <span class="tn-icon cke cke-link"></span> 用于添加链接，<span class="tn-icon cke cke-paper-clip"></span> 用于附加文件。
*   缩进按钮，然后是 <span class="tn-icon cke cke-arrow-up"></span> 和 <span class="tn-icon cke cke-arrow-down"></span>，用于将当前块或选中的块向上或向下移动，就像键盘上的 <kbd>Alt</kbd>+<kbd>↑</kbd> 和 <kbd>Alt</kbd>+<kbd>↓</kbd> 一样。在表格内，它们改为移动行。
*   <span class="tn-icon bx bx-sort-alt-2"></span> 用于对列表、选中的段落或表格的行进行排序，请参见<a class="reference-link" href="../Note%20Types/Text/Sorting.md">排序</a>。
*   <span class="tn-icon cke cke-trilium-ai"></span> AI 助手按钮，在配置了提供商后显示，它会在屏幕底部以菜单形式打开其快捷操作，顶部为*询问 AI…*。

当键盘打开时，工具栏右端的 <span class="tn-icon bx bxs-keyboard"></span> 按钮可将其隐藏。

编辑器角落中解释光标下元素的提示（例如待办事项的状态及其快捷键）不会显示，无论*选项* → *文本笔记* → *功能*下的*内容提示*设置如何。

### 插入内容

<span class="tn-icon cke cke-plus"></span> 按钮会在屏幕底部以磁贴形式打开插入选项：

*   图像、表格和待办列表。
*   代码块、块引用和警示框。
*   较少使用的可折叠块、标签页、列、水平线、分页符、脚注、数学公式、绘图画布、Mermaid 图表、书签、链接和内容嵌入、特殊字符、表情符号、图标、日期/时间、模板和 Markdown 导入。

图像也位于回形针下，待办列表、代码块、块引用和警示框也位于块类型按钮中。

标有 <span class="tn-icon bx bx-chevron-right"></span> 的磁贴会打开一个选项列表：

*   *代码块*：语言。
*   *警示框*：其类型。
*   *插入表格*：表格的大小。
*   *列*：列数。
*   *脚注*：新脚注或对现有脚注的引用。
*   *日期/时间*：日期和时间的格式。
*   *插入文本片段*：要插入的模板。当没有模板时，它呈灰色。

### 块类型

<span class="tn-icon cke cke-trilium-block-type"></span> 块类型按钮会在屏幕底部以磁贴形式打开块类型，当前类型处于高亮状态：

*   段落和标题 2 至 6。
*   项目符号列表、编号列表和待办列表。
*   代码块、块引用和警示框。

在列表中选择段落或标题会将该项变回纯文本。块引用和警示框会包裹当前块而不是替换它，因此它们会与当前块一起高亮；再次选择可将其移除。

在行首输入 `-`、`1.` 或 `[ ]` 也会开始一个列表。

### 列表

当光标位于列表中时，*列表 ›* 按钮会跟在*撤销*和*重做*之后。其行包含：

*   缩进按钮、将项向上或向下移动的按钮以及排序列表的 <span class="tn-icon bx bx-sort-alt-2"></span> 按钮，与主行相同。
*   *列表类型*，它会以磁贴形式打开待办列表以及项目符号列表和编号列表的标记（如方块或罗马数字），标记按类别分组，当前标记处于高亮状态。选择另一种类别的磁贴也会将列表转换为该类别，例如将项目符号列表转换为编号列表，或将待办列表转换回项目符号列表。
*   在编号列表中，*起始于*，用于询问列表的起始编号，以及 <span class="tn-icon bx bx-sort-down"></span> *逆序*，当列表倒计数时处于高亮状态。
*   在待办列表中，每个任务状态对应一个按钮，后面是 <span class="tn-icon bx bx-pencil"></span> 用于编辑状态。

从块类型按钮、插入菜单或通过输入 `-`、`1.` 或 `[ ]` 开始列表时，会立即显示此行。一旦你点击返回按钮，它就会保持关闭，直到你开始另一个列表。

### 表格、图像和其他元素

当光标位于表格、图像、代码块、链接或其他在桌面版中有自己工具栏的元素中时，一个高亮的按钮会跟在*撤销*和*重做*之后，显示该元素的名称，例如*表格 ›*。它用元素的工具栏替换格式工具栏，该工具栏以一个可再次关闭它的返回按钮开头，随后是元素名称，再后是其工具。当光标离开该元素时，该按钮消失。

将元素作为整体选中（例如图像）或点击链接会立即显示其工具栏；点击返回按钮可返回格式工具栏。

代码块的工具栏还有减少和增加所选行缩进的按钮。

元素工具栏中带有选项列表的按钮（例如表格的列和行操作）会在屏幕底部以菜单形式打开该列表，其中开启或关闭的选项（例如表格的表头行）是一个开关。

### 格式化文本

应用于文本的格式（粗体、斜体、下划线、删除线、行内代码、上标和下标、键盘快捷键、字体大小和颜色，以及移除格式）位于单独的一行，随后是当前块的左对齐、居中、右对齐和两端对齐，当前对齐方式处于高亮状态。该行以 <span class="tn-icon cke cke-trilium-scissors"></span> 结尾，用于将选区剪切为子笔记。

*   点击 <span class="tn-icon cke cke-plus"></span> 按钮之后的 <span class="tn-icon cke cke-text"></span> 可显示它，点击其起始处的 <span class="tn-icon cke cke-previous-arrow"></span> 可返回主行。
*   选择文本会单独显示此行，一旦选区消失（例如当你开始输入时），它会返回主行，除非你在此期间自己打开或关闭了该行。

字体大小按钮会在屏幕底部以菜单形式打开大小列表，每个大小按其实际大小绘制，当前大小带有勾选标记。

单个颜色按钮取代了单独的文本颜色和背景颜色按钮。它会打开一个菜单，其中有一行用于文本颜色，一行用于背景颜色，每行都有一个移除颜色的单元格和一个打开设备取色器的单元格。

### 链接和附件

<span class="tn-icon cke cke-link"></span> 链接按钮取代了单独的链接和内部链接按钮。它会打开*添加链接*对话框，用于链接到笔记或网址；当光标位于链接内时，则打开*编辑链接*。该对话框不会自行打开键盘；点击笔记或地址字段以输入。同一按钮也位于文本格式行上（在内联样式之后），用于将选中的文本转换为链接。

<span class="tn-icon cke cke-paper-clip"></span> 按钮以列表形式打开*图像*、*相机*、*附加并嵌入文件*和*将文件附加为链接*：即桌面工具栏的菜单，外加*相机*。*相机*会打开设备的相机并插入拍摄的照片；其他选项会打开设备的文件选择器。

## 安装为 PWA

移动视图可以设置为 PWA。虽然这不提供任何离线功能，但它会以全屏方式显示应用程序，并使其易于通过手机的主屏幕访问。

> [!TIP]
> 在 Android 上，请考虑改用 [Android 应用](#android-app)，它也支持离线使用。

=== "<span class="tn-icon bx bxl-apple"></span> iOS 使用 Safari"

    1.  打开默认 Web 浏览器并访问你的 Trilium 实例。
    2.  登录。
    3.  按屏幕右下角的 \[…\] 按钮并选择分享。
    4.  向下滚动以显示完整项目列表，然后选择*添加到主屏幕*。
    5.  按*添加*，Web 应用即可使用。

=== "<span class="tn-icon bx bxl-chrome"></span> Android 使用 Google Chrome"

    > [!IMPORTANT]
    > Google Chrome 要求服务器通过 HTTPS 提供服务才能以全屏方式显示。如果使用 HTTP，应用将像普通网页一样显示（类似于书签）。

    1.  打开默认 Web 浏览器并访问你的 Trilium 实例。
    2.  登录。
    3.  按屏幕右上角的三个垂直点图标并选择*添加到主屏幕*。
    4.  选择*安装*选项。
    5.  选择一个合适的名称。
    6.  Web 应用将作为应用程序出现，而不是在主屏幕上。

=== "Android 使用 Brave"

    > [!IMPORTANT]
    > Brave 要求服务器通过 HTTPS 提供服务才能以全屏方式显示。如果使用 HTTP，应用将像普通网页一样显示（类似于书签）。

    1.  打开默认 Web 浏览器并访问你的 Trilium 实例。
    2.  登录。
    3.  按屏幕右下角的三个垂直点图标并选择*添加到主屏幕*。
    4.  按*安装*选项。
    5.  Web 应用将作为应用程序出现，而不是在主屏幕上。

=== "Samsung Browser"

    1.  打开默认 Web 浏览器并访问你的 Trilium 实例。
    2.  登录。
    3.  按屏幕右下角的汉堡菜单。
    4.  选择*添加到*，然后选择*主屏幕*。
    5.  按*添加*，Web 应用将出现在主页上。

## 分享到 Trilium

在 Android 上安装为 PWA 后，Trilium 会出现在系统的分享菜单中，因此可以从其他应用将链接、文本、图像和其他文件发送给它。分享的内容会保存到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notes/Note%20Inbox.md">笔记收件箱</a>，Trilium 会打开它创建的笔记：

*   文本或链接会变为文本笔记。分享的链接还会存储在 `#pageUrl` 标签中。
*   单个文件会变为图像笔记或文件笔记，直接放在收件箱中。
*   多个文件，或与文本一起分享的文件，会放在一个包含该文本的新文本笔记下。

以这种方式创建的每个笔记都带有 `#clipType=share` 标签，这会给分享的文本笔记一个 <span class="tn-icon bx bx-share"></span> 图标，除非该笔记有自己的 `#iconClass`。单次分享最多可携带 20 个文件。

> [!NOTE]
> 分享需要处于登录状态。如果会话已过期，请重新登录并再次分享。

## 通过桌面应用进行测试

如果你在没有专用[服务器安装](Server%20Installation.md)的情况下运行 Trilium，你仍然可以使用桌面应用测试移动应用。有关更多信息，请参见<a class="reference-link" href="Desktop%20Installation/Using%20the%20desktop%20application%20as%20a%20server.md">将桌面应用用作服务器</a>。要访问它，请转到 `http://<ip>:37840/login?mobile`。

## 强制使用移动/桌面前端

Trilium 会自动决定使用移动端还是桌面端前端。如果这不合适，你可以在**登录**页面使用 `?mobile` 或 `?desktop` 查询参数（注意：你可能需要先登出）。

或者，只需在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Global%20menu.md">全局菜单</a>中选择*切换到移动版本*。在移动版本中，改为在那里选择*高级* → *切换到桌面版本*。

## 脚本

你可以像普通前端一样使用<a class="reference-link" href="../Scripting.md">脚本</a>来改变行为。要使脚本笔记被执行，它们需要带有 `#run=mobileStartup` 标签。

也支持自定义<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Launch%20Bar.md">启动栏</a>小组件。[右侧窗格小组件](../Scripting/Frontend%20Basics/Custom%20Widgets/Right%20pane%20widget.md)显示在笔记面板的*小组件*标签页中。