# 格式工具栏

Trilium 根据你的偏好，为文本笔记提供两种不同的编辑体验。

可以通过前往<a class="reference-link" href="../../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a>，然后查找<a class="reference-link" href="#root/_hidden/_options/_optionsTextNotes">文本笔记</a>部分来更改格式工具栏的类型。在其中查找*格式工具栏*类别。

## 浮动

浮动栏是一种更简约的选项，其中格式设置隐藏在两种不同的弹出窗口之后。

### 块级弹出窗口

第一个弹出窗口是块级弹出窗口。它会以一系列圆点的形式出现在你当前正在编辑的段落左侧。

点击此弹出窗口将显示特定于整个段落的格式选项，例如设置标题、列表、表格等。

这些圆点同时也是拖动手柄：拖动它们可以将段落、所有选中的段落，或选中的元素（如图像、表格或包含的笔记）移动到笔记中的其他位置。右键点击它们会打开一个菜单，用于复制对该段落或所选段落的引用，参见<a class="reference-link" href="Block%20references.md">块引用</a>。菜单的标题是它所作用的块的类型，例如*段落*、*表格*或*列表项*，当有多个块时则是块的数量。对于段落以外的单个块，标题末尾的 <span class="tn-icon bx bx-help-circle"></span> 按钮会在笔记旁边的分栏中打开其类型的帮助页面。其最前面的项目*在上方插入*和*在下方插入*会列出用于插入内容或将段落转换为其他块的<a class="reference-link" href="Slash%20Commands.md">斜杠命令</a>，并将所选命令添加到段落上方或下方的新段落中。对于列表项，则由*在上方插入项*、*在下方插入项*和*插入子项*取代，用于添加空项。之后，*剪切*和*复制*会将整个段落或所选段落放入剪贴板，即使只选中了部分文本也是如此；*剪切*还会将其移除。配置好 AI 提供商后，*AI 助手*紧随其后，其项目与工具栏的 <span class="tn-icon cke cke-trilium-ai"></span> 按钮相同，作用于整个段落或所选段落，而非所选文本，参见<a class="reference-link" href="In-editor%20AI%20assistant.md">编辑器内 AI 助手</a>。当选中多个段落或列表项时，菜单还会提供对它们排序的选项，参见<a class="reference-link" href="Sorting.md">排序</a>。其最后一项*删除*会立即删除该段落或所选段落，无需确认；<kbd>Ctrl</kbd>+<kbd>Z</kbd> 可将其恢复。

<figure class="image"><img style="aspect-ratio:1404/156;" src="2_Formatting toolbar_image.png" width="1404" height="156"></figure>

### 行内弹出窗口

行内弹出窗口会在选中文本时自动出现：

<figure class="image"><img style="aspect-ratio:1008/154;" src="1_Formatting toolbar_image.png" width="1008" height="154"></figure>

此处的所有选项仅应用于选中的文本部分，例如更改字体大小或将文本加粗。

## 固定

固定格式提供了一种更传统的编辑范式，通常在需要大量格式设置时很有用。

所有选项合并到一个工具栏中，显示在笔记上方。使用<a class="reference-link" href="../../Basic%20Concepts%20and%20Features/UI%20Elements/Split%20View.md">分栏视图</a>时，为节省空间只会提供一个工具栏，它作用于当前活动的笔记。

当前段落左侧的圆点序列仍作为拖动手柄显示：拖动它可以将段落、所有选中的段落，或选中的元素（如图像、表格或包含的笔记）移动到笔记中的其他位置。将其释放到第一个段落上方或最后一个段落下方，会将其移动到笔记的开头或末尾。点击或右键点击它会打开一个菜单，用于复制对该块的引用，参见<a class="reference-link" href="Block%20references.md">块引用</a>。该菜单的最后一项*删除*会删除拖动时会移动的块，无需确认；<kbd>Ctrl</kbd>+<kbd>Z</kbd> 可将其恢复。将鼠标悬停在拖动手柄上会为其移动的块添加底纹，并且在其菜单打开期间这些块会保持底纹状态：在表格内，这是当前单元格中的段落，当选中多个单元格时，则是整个表格。菜单的标题是带底纹块的类型，例如*段落*、*表格*或*列表项*，当有多个带底纹的块时则是块的数量。对于段落以外的单个块，标题末尾的 <span class="tn-icon bx bx-help-circle"></span> 按钮会在笔记旁边的分栏中打开其类型的帮助页面。其最前面的项目*在上方插入*和*在下方插入*会列出用于插入内容或将段落转换为其他块的<a class="reference-link" href="Slash%20Commands.md">斜杠命令</a>，并将所选命令添加到带底纹块上方或下方的新段落中；在其中一个菜单打开时输入可对其进行筛选。对于列表项，则由*在上方插入项*、*在下方插入项*和*插入子项*取代，用于添加空项：添加到该项上方、其下方及其嵌套项之后，或作为其第一个嵌套项。在表格单元格中，*在上方插入行*和*在下方插入行*紧随其后。之后，*剪切*和*复制*会将带底纹的块放入剪贴板，*剪切*还会将其移除。配置好 AI 提供商后，*AI 助手*紧随其后，其项目与工具栏的 <span class="tn-icon cke cke-trilium-ai"></span> 按钮相同，作用于带底纹的块，而非所选文本，参见<a class="reference-link" href="In-editor%20AI%20assistant.md">编辑器内 AI 助手</a>。当选中多个段落或列表项时，菜单还会提供对它们排序的选项，参见<a class="reference-link" href="Sorting.md">排序</a>。拖动手柄在移动端布局中不显示。

在空段落旁，圆点会变成一个 <span class="tn-icon cke cke-plus"></span> 按钮。点击它会以菜单形式打开用于插入内容或将段落转换为其他块的<a class="reference-link" href="Slash%20Commands.md">斜杠命令</a>，其顶部有一个用于筛选的输入框，而右键点击它仍会打开该块的菜单。

<figure class="image"><img style="aspect-ratio:1440/60;" src="Formatting toolbar_image.png" width="1440" height="60"></figure>

默认情况下，如果工具栏在屏幕上放不下，其余选项会归组到末尾的单个选项中。可以通过在*格式工具栏*部分勾选相应选项来在多行上显示项目。