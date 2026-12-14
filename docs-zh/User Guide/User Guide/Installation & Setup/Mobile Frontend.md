# 移动端前端
<figure class="image image-style-align-right image_resized" style="width:33.52%;"><img style="aspect-ratio:1242/2688;" src="Mobile Frontend_IMG_1765.PNG" width="1242" height="2688"></figure>

Trilium 拥有一个针对触屏设备（智能手机和平板电脑）优化的移动端 Web 前端。它会在登录过程中根据浏览器检测自动激活。

与完整的桌面版相比，移动端前端的功能较为有限。详情请参阅下文。

## Android 应用

Trilium 在 [Google Play](https://play.google.com/store/apps/details?id=org.triliumnotes.trilium) 上以 Android 应用的形式提供。该应用展示的正是本页所述的移动端前端，但会在设备上保留完整的笔记副本，因此可以离线使用。要与桌面应用或服务器共享笔记，请与运行相同版本 Trilium 的服务器设置<a class="reference-link" href="Synchronization.md">同步</a>。

每个版本的 APK 也会附在其 [GitHub release](https://github.com/TriliumNext/Trilium/releases/latest) 中，供没有 Google Play 的设备使用。

## 布局基础

与桌面版不同，移动版的 UI 略有不同，旨在更好地适应手机有限的屏幕空间。

以下是桌面版与移动版之间差异的非详尽列表：

*   在手机上，<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>位于笔记下方。屏幕左上角的 <span class="tn-icon bx bx-chevron-left"></span> 按钮会将笔记滑开以显示笔记树，定位到包含该笔记的文件夹，并高亮显示该笔记。从笔记树中打开笔记会将其滑回。
    *   若要在不重新打开笔记的情况下返回该笔记，请点击笔记树右上角带有 <span class="tn-icon bx bx-chevron-right"></span> 图标的标题，无论笔记树当前显示的是哪个文件夹。
    *   从屏幕左边缘滑动也会显示笔记树，但根据平台不同，系统或浏览器的返回手势可能会接管该操作。
    *   每个标签页都会记住它之前显示的是笔记树还是笔记，对于停留在笔记树上的标签页，还会记住笔记树所显示的文件夹。切换标签页会同时恢复这两者。一旦标签页再次显示其笔记，其笔记树就会回到包含该笔记的文件夹。
    *   新标签页会在笔记树的根节点打开，<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Navigation/Workspaces.md">工作区</a>和<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Navigation/Bookmarks.md">书签</a>（如果有）列在其上方。在较宽的屏幕上，书签不会列在那里，因为启动栏的 _书签_ 按钮中存放着它们。点击一个工作区可将该标签页提升到其中。
    *   在 Android 应用中，系统返回手势或按钮会先关闭顶部的菜单或对话框，然后关闭<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a>中的设置页面，接着将笔记滑开以显示笔记树，然后在笔记树中向上返回一级。在笔记树顶部，它会让应用进入后台。
    *   在较宽的屏幕上，例如任意方向的平板电脑，笔记树会改为作为笔记旁边的侧边栏显示。启动栏的 <span class="tn-icon bx bx-chevrons-left"></span> 按钮可隐藏和显示它：横屏时位于启动栏底部，竖屏时位于启动栏起始处，此时启动栏保持在屏幕底部。该选择会与桌面版的左侧窗格一起被记住。当笔记树隐藏时，其边缘的 <span class="tn-icon bx bx-chevron-right"></span> 条带会在笔记上方短暂显示它：点击笔记可再次隐藏它，或点击 <span class="tn-icon bx bx-chevrons-left"></span> 按钮使其保持显示。拖动笔记树与笔记之间的线可调整笔记树大小；设备会在任一方向保持该宽度，最多为屏幕的 60%。
    *   带有子笔记的笔记会显示一个 <span class="tn-icon bx bx-chevron-right"></span>（在 iOS 上，前面会显示它列出的子笔记数量）：点击它会列出其子笔记，点击任何其他笔记则会打开它。在手机上，列出子笔记的笔记位于顶部，并带有其内容预览；点击它，或点击其底部的 _打开_，即可打开它。在较宽的屏幕上，点击带有子笔记的笔记也会在笔记树旁边打开它，返回会打开笔记树旁边该笔记的父笔记，笔记树顶部的 <span class="tn-icon bx bx-plus"></span> 和 <span class="tn-icon bx bx-dots-horizontal-rounded"></span> 按钮会向其添加子笔记并打开其菜单。
    *   长按笔记可显示<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree/Note%20tree%20contextual%20menu.md">笔记树上下文菜单</a>。从该菜单在新标签页中打开笔记会使笔记树保持在屏幕上，因此你可以连续打开多个笔记。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Navigation/Quick%20search.md">快速搜索</a>栏也显示在笔记树顶部。
*   完整的<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Navigation/Search.md">搜索</a>功能可从<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Global%20menu.md">全局菜单</a>或<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Launch%20Bar.md">启动栏</a>（如果已配置）触发。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Global%20menu.md">全局菜单</a>更简短：省略了 _新建窗口_ 和 _键盘快捷键_，而 _切换到桌面版_ 位于 _高级_ 下。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Launch%20Bar.md">启动栏</a>显示在屏幕底部。在较宽的屏幕上，例如横屏的平板电脑，它改为屏幕左侧的垂直栏，<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Global%20menu.md">全局菜单</a>位于其顶部。
    *   在手机上，启动栏使用的图标配置与桌面版不同。平板电脑显示桌面版启动栏。有关如何配置它的更多信息，请参阅专门页面。
    *   在手机上，启动栏还包含<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notifications.md">通知</a>的 <span class="tn-icon bx bx-bell"></span> 铃铛。在平板电脑上，铃铛位于标签栏中。
*   大多数与笔记相关的操作都集中在笔记右上角的水平点图标中。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Right%20Sidebar.md">右侧边栏</a>被笔记面板取代，这是一个从屏幕底部打开的抽屉，通过那些点左侧的 <span class="tn-icon bx bx-dock-bottom"></span> 按钮打开。其标签页（大纲、属性、连接、AI对话和小组件）通过抽屉底部的栏切换。
    *   在较宽的屏幕上，例如任意方向的平板电脑，会改为显示桌面版的右侧边栏，覆盖在笔记上方：那些点左侧的 <span class="tn-icon bx bx-dock-right"></span> 按钮可显示它，屏幕右边缘的 <span class="tn-icon bx bx-chevron-left"></span> 条带也可显示它。点击笔记可再次隐藏它。
*   在文本笔记中，格式工具栏位于屏幕底部。请参阅下方的 _编辑文本笔记_。
*   在 iOS 上，标题行的按钮、启动栏、格式工具栏、从屏幕底部打开的菜单，以及手机上的短对话框，都是浮动在屏幕边缘之外的半透明窗格，笔记会在标题行和启动栏下方滚动。在手机上，高度超过屏幕一半的对话框是不透明的，并改为附着在屏幕底部；在平板电脑上，对话框像桌面版一样浮动在屏幕中央。要使窗格变为不透明，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _外观_ → _性能_，然后关闭 _菜单、弹出窗口和面板的背景效果_。在 Android 上，该选项不显示，它们始终是不透明的。
*   当屏幕键盘打开时，键盘正上方右下角的 <span class="tn-icon bx bxs-keyboard"></span> 按钮可隐藏它。在文本笔记中，该按钮位于格式工具栏的右端。当格式工具栏的菜单代替键盘打开时，该按钮会变为 <span class="tn-icon bx bx-x"></span>，用于关闭菜单并恢复键盘。这在每种笔记类型和每个文本字段中都有效，并且是在 iOS 应用中隐藏键盘的唯一方式，因为该键盘没有 _完成_ 按钮。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Tabs.md">标签页</a>分组在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Launch%20Bar.md">启动栏</a>中的标签页切换器下，标签页以带预览的全屏网格显示以便于切换，还有重新打开已关闭标签页等附加选项。在手机上，停留在笔记树上的标签页会显示它所在的文件夹，并高亮显示该标签页的笔记，而不是显示笔记预览。
    *   在较宽的屏幕上，例如横屏的平板电脑，标签页改为显示在笔记上方的标签栏中，与桌面版一样，后退和前进按钮位于它们之前。
    *   当启动栏位于屏幕底部时，在其上任意位置向左或向右滑动可切换到下一个或上一个标签页，而无需打开切换器。当标签页切换器位于启动栏中且该栏的所有按钮都能显示在屏幕上时，此功能有效；当它们无法全部显示时，滑动会改为滚动该栏。页面会跟随你的手指，当你的手指到达屏幕边缘时，页面会到达另一个标签页：在到达三分之一之前松开可停留在当前标签页，除非你快速滑动。超过第一个或最后一个标签页时，页面只会稍微拉伸，松开后会弹回。
*   自 v0.100.0 起，<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Split%20View.md">分屏视图</a>也可在移动视图中使用，但最多同时显示两个窗格。分屏改为垂直显示，而不是水平显示。

## 编辑文本笔记

### 格式工具栏

在文本笔记中，格式工具栏作为单行位于屏幕底部，可横向滚动。它仅在你编辑文本时显示，当你隐藏键盘或移动到其他字段（例如笔记标题）时会隐藏。从左到右，它包含：

*   _撤销_ 和 _重做_，因为屏幕键盘没有对应的按键。
*   一个高亮按钮，标明光标所在的元素，例如 _表格 ›_ 或 _列表 ›_（当光标位于其中时）。请参阅下方的 _表格、图片和其他元素_ 以及 _列表_。
*   <span class="tn-icon cke cke-trilium-block-type"></span> 块类型按钮、用于插入内容的 <span class="tn-icon cke cke-plus"></span>，以及用于应用于文本的格式的 <span class="tn-icon cke cke-text"></span>。
*   用于添加链接的 <span class="tn-icon cke cke-link"></span> 和用于附加文件的 <span class="tn-icon cke cke-paper-clip"></span>。
*   缩进按钮，然后是 <span class="tn-icon cke cke-arrow-up"></span> 和 <span class="tn-icon cke cke-arrow-down"></span>，它们将当前块或选中的块向上或向下移动，就像键盘上的 <kbd>Alt</kbd>+<kbd>↑</kbd> 和 <kbd>Alt</kbd>+<kbd>↓</kbd> 一样。在表格内部，它们改为移动行。
*   <span class="tn-icon cke cke-trilium-ai"></span> AI 助手按钮，在配置了提供商后显示，它会将快速操作作为菜单在屏幕底部打开，顶部为 _询问 AI…_。

当键盘打开时，工具栏右端的 <span class="tn-icon bx bxs-keyboard"></span> 按钮可隐藏它。

编辑器角落中解释光标下元素的提示（例如待办事项的状态及其快捷键）不会显示，无论 _选项_ → _文本笔记_ → _功能_ 下的 _内容提示_ 设置如何。

### 插入内容

<span class="tn-icon cke cke-plus"></span> 按钮会将插入项作为磁贴显示在屏幕底部：

*   图片、表格和待办列表。
*   代码块、块引用和警示框。
*   较少见的可折叠块、标签页、分栏、水平线、分页符、脚注、数学公式、绘图画布、Mermaid 图表、书签、链接和内容嵌入、特殊字符、表情符号、图标、日期/时间、模板和 Markdown 导入。

图片也在回形针下，待办列表、代码块、块引用和警示框也在块类型按钮中。

标有 <span class="tn-icon bx bx-chevron-right"></span> 的磁贴会打开选项列表：

*   _代码块_：语言。
*   _警示框_：其类型。
*   _插入表格_：表格的大小。
*   _分栏_：列数。
*   _脚注_：新建脚注或对现有脚注的引用。
*   _日期/时间_：日期和时间的格式。
*   _插入文本片段_：要插入的模板。当没有模板时，它会变灰。

### 块类型

<span class="tn-icon cke cke-trilium-block-type"></span> 块类型按钮会将块类型作为磁贴显示在屏幕底部，并高亮显示当前类型：

*   段落和标题 2 到 6。
*   项目符号列表、编号列表和待办列表。
*   代码块、块引用和警示框。

在列表中选择段落或标题会将该项变回纯文本，代码块也是如此。块引用和警示框会包裹当前块而不是替换它，因此它们会与当前块一起高亮显示；再次选择可移除它。

在行首输入 `-`、`1.` 或 `[ ]` 也会开始一个列表。

### 列表

当光标位于列表中时，_列表 ›_ 按钮会跟在 _撤销_ 和 _重做_ 之后。其行包含：

*   缩进按钮以及将项向上或向下移动的按钮，与主行相同。
*   _列表类型_，它会将待办列表以及项目符号列表和编号列表的标记（例如方块或罗马数字）作为磁贴打开，标记位于各自类型下方，并高亮显示当前标记。选择另一种类型的磁贴也会将列表转换为该类型，例如将项目符号列表转换为编号列表，或将待办列表转换回项目符号列表。
*   在编号列表中，_起始于_ 会询问列表的起始编号，以及 <span class="tn-icon bx bx-sort-down"></span> _逆序_，当列表倒计数时会高亮显示。
*   在待办列表中，每个任务状态都有一个按钮，后面跟着用于编辑状态的 <span class="tn-icon bx bx-pencil"></span>。

从块类型按钮、插入菜单或通过输入 `-`、`1.` 或 `[ ]` 开始列表时，会立即显示此行。点击返回按钮后它会保持关闭，直到你开始另一个列表。

### 表格、图片和其他元素

当光标位于表格、图片、代码块、链接或桌面版中拥有自己工具栏的其他元素中时，一个标明该元素的高亮按钮（例如 _表格 ›_）会跟在 _撤销_ 和 _重做_ 之后。它会用该元素的工具栏替换格式工具栏，该工具栏以一个可再次关闭它的返回按钮开头，后面是该元素的名称，再后面是其工具。当光标离开该元素时，该按钮会消失。

整体选择元素（例如图片）或点击链接会立即显示其工具栏；点击返回按钮可返回格式工具栏。

元素工具栏中带有选项列表的按钮（例如表格的列和行操作）会将该列表作为菜单在屏幕底部打开，其中开启或关闭的选项（例如表格的表头行）是一个开关。

### 格式化文本

应用于文本的格式（粗体、斜体、下划线、删除线、行内代码、上标和下标、键盘快捷键、字体大小和颜色，以及移除格式）位于单独的一行，后面是当前块的左对齐、居中、右对齐和两端对齐，并高亮显示当前对齐方式。该行以 <span class="tn-icon cke cke-trilium-scissors"></span> 结尾，用于将所选内容剪切为子笔记。

*   点击 <span class="tn-icon cke cke-plus"></span> 按钮之后的 <span class="tn-icon cke cke-text"></span> 可显示它，点击其起始处的 <span class="tn-icon cke cke-previous-arrow"></span> 可返回主行。
*   选择文本会单独显示此行，一旦选择消失（例如当你开始输入时），它就会返回主行，除非你在此期间自己打开或关闭了该行。

字体大小按钮会将大小列表作为菜单在屏幕底部打开，每个大小都按其大小绘制，并勾选当前大小。

单个颜色按钮取代了单独的文本颜色和背景颜色按钮。它会打开一个菜单，其中一行用于文本颜色，一行用于背景颜色，每行都有一个移除颜色的单元格和一个打开设备颜色选择器的单元格。

### 链接和附件

<span class="tn-icon cke cke-link"></span> 链接按钮取代了单独的链接和内部链接按钮。它会打开 _添加链接_ 对话框，用于链接到笔记或网址，当光标位于链接内时则打开 _编辑链接_。该对话框不会自行打开键盘；点击笔记或地址字段即可输入。同一个按钮也位于文本格式行上，在内联样式之后，用于将所选文本转换为链接。

<span class="tn-icon cke cke-paper-clip"></span> 按钮会将 _图片_、_相机_、_附加并嵌入文件_ 和 _将文件作为链接附加_ 作为列表打开：即桌面版工具栏的菜单，并添加了 _相机_。_相机_ 会打开设备的相机并插入拍摄的照片；其他项会打开设备的文件选择器。

## 安装为 PWA

移动视图可以设置为 PWA。虽然这不提供任何离线功能，但它会以全屏显示应用，并使其易于通过手机的主屏幕访问。

> [!TIP]
> 在 Android 上，请考虑改用 [Android 应用](#android-app)，它也支持离线使用。

=== "<span class="tn-icon bx bxl-apple"></span> iOS 使用 Safari"

    1.  打开你的默认 Web 浏览器并访问你的 Trilium 实例。
    2.  登录。
    3.  按屏幕右下角的 \[…\] 按钮并选择共享。
    4.  向下滚动以显示完整项目列表，然后选择 _添加到主屏幕_。
    5.  按 _添加_，该 Web 应用即可使用。

=== "<span class="tn-icon bx bxl-chrome"></span> Android 使用 Google Chrome"

    > [!IMPORTANT]
    > Google Chrome 要求服务器通过 HTTPS 提供服务才能全屏显示。如果使用 HTTP，应用将像普通网页一样显示（类似于书签）。

    1.  打开你的默认 Web 浏览器并访问你的 Trilium 实例。
    2.  登录。
    3.  按屏幕右上角的三个垂直点图标并选择 _添加到主屏幕。_
    4.  选择 _安装_ 选项。
    5.  选择一个合适的名称。
    6.  该 Web 应用将作为应用出现，而不是在主屏幕上。

=== "Android 使用 Brave"

    > [!IMPORTANT]
    > Brave 要求服务器通过 HTTPS 提供服务才能全屏显示。如果使用 HTTP，应用将像普通网页一样显示（类似于书签）。

    1.  打开你的默认 Web 浏览器并访问你的 Trilium 实例。
    2.  登录。
    3.  按屏幕右下角的三个垂直点图标并选择 _添加到主屏幕_。
    4.  按 _安装_ 选项。
    5.  该 Web 应用将作为应用出现，而不是在主屏幕上。

=== "Samsung Browser"

    1.  打开你的默认 Web 浏览器并访问你的 Trilium 实例。
    2.  登录。
    3.  按屏幕右下角的汉堡菜单。
    4.  选择 _添加到_，然后选择 _主屏幕_。
    5.  按 _添加_，该 Web 应用将出现在主页上。

## 分享到 Trilium

在 Android 上安装为 PWA 后，Trilium 会出现在系统的分享菜单中，因此可以从其他应用将链接、文本、图片和其他文件发送给它。共享的内容会保存到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notes/Note%20Inbox.md">笔记收件箱</a>，Trilium 会打开它创建的笔记：

*   文本或链接会变成文本笔记。共享的链接还会存储在 `#pageUrl` 标签中。
*   单个文件会变成图片笔记或文件笔记，直接放在收件箱中。
*   多个文件，或与文本一起共享的文件，会放在一个包含该文本的新文本笔记下。

以这种方式创建的每个笔记都带有 `#clipType=share` 标签，这会给共享的文本笔记一个 <span class="tn-icon bx bx-share"></span> 图标，除非该笔记有自己的 `#iconClass`。单次分享最多可携带 20 个文件。

> [!NOTE]
> 分享需要登录。如果会话已过期，请重新登录并再次分享。

## 通过桌面应用测试

如果你在没有专用[服务器安装](Server%20Installation.md)的情况下运行 Trilium，你仍然可以使用桌面应用测试移动应用。有关更多信息，请参阅<a class="reference-link" href="Desktop%20Installation/Using%20the%20desktop%20application%20as%20a%20server.md">将桌面应用用作服务器</a>。要访问它，请转到 `http://<ip>:37840/login?mobile`。

## 强制使用移动端/桌面端前端

Trilium 会自动决定使用移动端还是桌面端前端。如果这不合适，你可以在**登录**页面使用 `?mobile` 或 `?desktop` 查询参数（注意：你可能需要先注销）。

或者，只需在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Global%20menu.md">全局菜单</a>中选择 _切换到移动版_。在移动版中，则改为在那里选择 _高级_ → _切换到桌面版_。

## 脚本

你可以像普通前端一样使用<a class="reference-link" href="../Scripting.md">脚本</a>更改行为。要使脚本笔记被执行，它们需要带有 `#run=mobileStartup` 标签。

也支持自定义<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Launch%20Bar.md">启动栏</a>小组件。[右侧窗格小组件](../Scripting/Frontend%20Basics/Custom%20Widgets/Right%20pane%20widget.md)显示在笔记面板的 _小组件_ 标签页中。