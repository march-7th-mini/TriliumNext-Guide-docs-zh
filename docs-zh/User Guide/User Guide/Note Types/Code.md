# 代码

Trilium 支持创建“代码”笔记，即包含某种形式化代码的笔记——无论是编程语言（C++、JavaScript）、结构化数据（JSON、XML）还是其他类型的代码（CSS 等）。

这在以下几个方面很有用：

*   程序员可以将代码片段存储为带语法高亮的笔记
*   JavaScript 代码笔记可以在 Trilium 内部执行，以实现一些额外功能
    *   我们将此类 JavaScript 代码笔记称为“脚本”——参见 <a class="reference-link" href="../Scripting.md">脚本</a>
*   JSON、XML 等可用于存储结构化数据（通常与脚本配合使用）

对于可嵌入 [文本](Text.md) 笔记的较短代码片段，请参见 [代码块](Text/Developer-specific%20formatting/Code%20blocks.md)。

<figure class="image"><img style="aspect-ratio:1152/720;" src="Code_demo.webp" width="1152" height="720"></figure>

## 创建代码笔记

在[笔记树](../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md)中，右键点击一个笔记并选择*插入子笔记*或*在其后插入笔记*，然后：

*   要创建纯文本代码笔记，选择*代码*。
*   要创建指定语言的代码笔记，将鼠标悬停在*代码*上并选择语言。列表显示在选项中启用的语言（见下文），末尾是*配置代码笔记...*，点击可打开这些选项。

## 调整代码笔记的语言

要更改代码笔记的语言，请在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Status%20bar.md">状态栏</a>中查找 <span class="tn-icon bx bx-code"></span> 图标。点击后会显示可用语言列表（可根据下文进行自定义）。该菜单还包含一个搜索栏用于快速筛选，以及用于在视觉上区分某些编程语言的图标。

在<a class="reference-link" href="../Installation%20%26%20Setup/Mobile%20Frontend.md">移动端前端</a>上，相同的列表位于<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a> → *笔记设置* → *更改语言模式*。

## 调整语言列表

Trilium 支持多种语言的语法高亮，但默认只显示其中一部分。要更改提供的语言，请前往<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → *代码笔记*，找到*下拉菜单中可用的 MIME 类型*。在此你可以：

*   通过按下 <span class="tn-icon bx bx-plus"></span> *添加其他语言*按钮来添加语言，该按钮还会显示剩余语言数量，然后选择语言。选择时，将鼠标悬停在语言上可查看其是否具有语法高亮。
*   按下语言旁边的 <span class="tn-icon bx bx-x"></span> 按钮，或选中它并按 <kbd>Delete</kbd>，将其从列表中移除。*纯文本*无法移除。
*   通过*语法高亮*徽章查看哪些语言具有语法高亮。

无论在哪里选择语言，语言列表的顺序都相同：<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Status%20bar.md">状态栏</a>中的语言菜单、创建笔记时的*代码*子菜单，以及代码块的语言。默认情况下，列表按字母顺序排序，*纯文本*排在首位。要使用自定义顺序：

1.  关闭该部分顶部的*按字母顺序排序*开关。
2.  按住语言旁边显示的 **\=** 手柄，然后向上或向下拖动。或者，选中一种语言并按 <kbd>Ctrl</kbd>+<kbd>↑</kbd> 或 <kbd>Ctrl</kbd>+<kbd>↓</kbd>。

重新打开*按字母顺序排序*不会丢弃你的顺序：下次关闭该开关时会再次使用。

请注意，语言列表不会立即刷新，你需要手动[刷新应用程序](../Troubleshooting/Refreshing%20the%20application.md)。

语言列表也与[文本](Text.md)笔记的[代码块](Text/Developer-specific%20formatting/Code%20blocks.md)功能共享。

## 自动换行

长行可以显示为多行：

*   全局应用于所有代码笔记，从<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → *代码笔记*。
*   针对特定笔记，前往<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a>中的菜单，选择*自动换行*并选择适当的选项：
    *   *自动*，遵循代码笔记的全局自动换行设置。
    *   *开启*或*关闭*，无论全局选项如何，都更改此笔记的自动换行状态。

> [!NOTE]
> 自动换行也可以通过 `#wrapLines` [标签](../Advanced%20Usage/Attributes/Labels.md)在笔记级别进行调整，该标签也可以被继承。

## 行号

每行开头的数字可以从<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → *代码笔记* → *编辑器* → *行号*中隐藏。该设置适用于每个代码编辑器，例如 [Markdown](Markdown.md) 笔记的源代码，以及不显示编辑器的代码（见下文*配色方案*）。

被包含的代码笔记或嵌入的代码文件可以通过其*更多操作*菜单中的*行号*子菜单自行显示或隐藏行号，参见<a class="reference-link" href="Text/Include%20Note.md">包含笔记</a>。其*自动*条目遵循该设置。

## 使用状态栏调整选项

编辑器底部的状态栏显示光标位置、当前缩进设置和语言。

光标位置显示为*行*（Ln）和*列*（Col），均从 1 开始计数。一个制表符按其显示宽度计为多列，因此列与光标在屏幕上的位置一致。选中文本时，*已选中*显示选中的字符数，每个换行计为一个字符。

点击缩进指示器会打开一个包含三个部分的菜单：

1.  *缩进使用* — 在空格和制表符之间切换（`#indentWithTabs`）。如果启用了针对笔记的覆盖设置，会出现“重置为默认值”选项。
2.  *显示宽度* — 从预设宽度（1、2、3、4、6、8）中选择。更改会保存为针对笔记的 `#tabWidth` 标签。
3.  *重新缩进内容为* — 将现有缩进转换为不同的样式。例如，将文件从 4 个空格重新缩进为 2 个空格，或从空格转换为制表符。这会重写每行的前导空白，同时保留对齐余量。

点击语言指示器可以更改笔记的 MIME 类型。与*笔记类型*选择器一样，输入可以缩小语言列表的范围。

相同的两个菜单位于代码笔记或文本笔记中包含的代码文件的工具栏中，参见<a class="reference-link" href="Text/Include%20Note.md">包含笔记</a>。

### 重新缩进

当你重新缩进内容时，编辑器会：

*   使用当前样式测量每行前导空白的视觉列宽
*   计算缩进级别和任何对齐余量
*   以目标样式重建前导空白
*   保留非前导空白、空行和没有缩进的内容

## 转换文本

要更改选中的行或文本，右键点击选区并打开*转换*。其命令分为三组：

*   *升序排序*、*降序排序*、*随机打乱行*、*反转行顺序*和*去重行*，后者保留每行的第一个副本。
*   *去除前导空白*、*去除尾部空白*和*去除两端空白*分别移除每行开头、末尾或两端的空白。*移除空行*还会移除仅含空白的行。
*   *转为大写*、*转为小写*、*转为句首大写*、*转为标题大写*和*移除变音符号*。

前两组的命令会更改选区触及的每一行，即使是部分触及。第三组的命令仅更改选中的文本。每次更改都可以通过 <kbd>Ctrl</kbd>+<kbd>Z</kbd> 一步撤销。

*   排序按值读取数字、日期和时间，就像对表格排序一样（参见<a class="reference-link" href="Text/Tables.md">表格</a>），并忽略字母大小写和缩进。空行排在最后。
*   *转为句首大写*将文本转为小写，并将每个句子和每行的第一个单词大写。*转为标题大写*将每个单词大写，但“of”和“the”等次要单词除外，它们保持小写，除非位于句首或句尾。
*   *移除变音符号*将 `é`、`ș` 和 `ł` 等字母转换为 `e`、`s` 和 `l`，并移除希伯来语和阿拉伯语的元音符号。`ß` 和 `æ` 等字母保持不变。
*   排序和大小写更改遵循<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → *语言与地区* → *默认内容语言*中设置的语言。例如，在土耳其语中，大写 `i` 为 `İ`。

## Vim 键位绑定

代码笔记可以使用 Vim 风格的键位绑定进行编辑，它模仿 [Vim](https://www.vim.org/) 文本编辑器的按键。要启用它们，请前往<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → *代码笔记* → *编辑器*，然后打开*Vim 键位绑定*。该选项仅适用于当前设备。

*   如果你不熟悉 Vim，请从<a class="reference-link" href="Text/Vim%20mode/Vim%20beginner%20guide.md">Vim 入门指南</a>开始。
*   有关按键和命令，请参见<a class="reference-link" href="Text/Vim%20mode/Vim%20full%20reference.md">Vim 完整参考</a>。其中标记为**仅文本笔记**的行不适用于代码笔记。

文本笔记有自己的 Vim 模式，具有自己的选项和设置：参见<a class="reference-link" href="Text/Vim%20mode.md">Vim 模式</a>。

## 配色方案

自 Trilium 0.94.0 起，可以通过前往<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → 代码笔记，找到*外观*部分来自定义代码笔记的颜色。

不显示编辑器的代码笔记或代码文件（例如在<a class="reference-link" href="Text/Include%20Note.md">包含笔记</a>中、<a class="reference-link" href="../Collections.md">集合</a>的卡片上或工具提示中）使用与编辑器相同的颜色和行号。打印输出使用*浅色主题*。[共享页面](../Advanced%20Usage/Sharing.md)使用 VS Code 浅色或深色主题，跟随页面的模式。

文本笔记的代码块有相同的配色方案可供选择，但在其自己的设置中。有关更多信息，请参见<a class="reference-link" href="Text/Developer-specific%20formatting/Code%20blocks.md">代码块</a>。

> [!NOTE]
> 无法添加新主题（至少目前如此），因为主题是在 JavaScript 中定义的，而不是在 CSS 级别。如果你找到想要使用的 CodeMirror 6（不是 5）主题，请告诉我们，我们可能会考虑将其添加到默认主题集中。

## 下载代码笔记

要将代码笔记保存为文件，请在<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20menu.md">笔记菜单</a>或<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Note%20Tree.md">笔记树</a>的上下文菜单中选择*下载*。文件按原样保存笔记内容，其名称以笔记语言的扩展名结尾，菜单会在*下载*旁边显示该扩展名，例如 Python 的 `.py`。如果标题已经以该扩展名结尾，则不会再次添加。对于有子笔记的笔记，在桌面上，文件位于*导出*下，以其语言命名（如*Python*），与其他格式并列。

## 编程连字

如果你在代码笔记中看到 `!=` 显示为 `≠` 或 `->` 显示为 `→`，那些是*字体连字*：默认等宽字体将某些字符对绘制为单个符号。Trilium 不会更改底层文本（不同于具有<a class="reference-link" href="Text/Automatic%20replacements.md">自动替换</a>的文本笔记），复制出来会得到 `!=` 和 `->`。

可以通过<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a>*→ 外观 → 字体 → 编程连字*将其关闭。

## 虚拟键盘行为

使用虚拟键盘时，键盘建议和更正的控制方式如下：

*   对于 <a class="reference-link" href="Markdown.md">Markdown</a> 和纯文本代码笔记，自动更正为**开启**，自动大写也是如此。
*   对于所有其他代码笔记，自动更正为关闭，以避免输入代码时出现问题。

> [!NOTE]
> 并非所有浏览器和平台都遵循此值，因此键盘建议可能会出现但不自动更正，或者浏览器可能忽略此设置并仍然自动更正。