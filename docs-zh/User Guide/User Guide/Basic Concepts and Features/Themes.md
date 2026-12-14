# 主题
## 默认主题

Trilium 自带几个预装的配色主题，默认是浅色主题。要切换到深色主题或任何其他可用主题，请导航到 <span class="tn-icon bx bx-cog"></span> 选项菜单（可通过左上角的应用图标访问），选择外观选项卡，然后选择你偏好的主题。<a class="reference-link" href="UI%20Elements/Global%20menu.md">全局菜单</a>的 _主题_ 子菜单也会切换主题和配色方案。

<figure class="image"><img style="aspect-ratio:1616/720;" src="Themes_demo-dark.webp" width="1616" height="720"></figure>

当深色主题处于激活状态时，Trilium 会请求 Dark Reader 浏览器扩展不要再次将页面变暗。Dark Reader 仍会将浅色主题变暗。从深色主题切换到浅色主题后，请重新加载页面（<kbd>Ctrl</kbd>+<kbd>R</kbd>），以便 Dark Reader 再次生效。

## 电子墨水屏

电子纸屏幕刷新缓慢且无法显示细腻的明暗过渡，因此过渡效果、阴影和半透明面板会呈现为污迹和闪烁。在此类设备上，请转到 <span class="tn-icon bx bx-cog"></span> 选项 → _外观_ → _电子墨水屏显示_，然后开启 _电子墨水屏模式_。该模式会以纯浅色主题显示应用，用白色表面替代所选主题，并同时关闭过渡和动画、阴影以及背景效果，无论 _性能_ 设置如何，开启时都会隐藏它们。在按页排版的笔记中，页面周围的区域也是白色的，且每个页面都有黑色轮廓。纸张的线条和圆点以纯灰色绘制。在手机尺寸的屏幕上，从左侧边缘滑动不会打开笔记树，因为书写时搁在该边缘的手掌会误触发它；标题行开头的 _笔记树_ 按钮和系统返回按钮仍可打开它。登录页面也遵循该模式。该设置是按设备生效的，因此相同的笔记在其他屏幕上会保留其效果。在 Onyx Boox 平板电脑上安装移动应用时，它会从首次设置屏幕起自动开启该模式；也可以照常将其关闭。

## 创建自定义 CSS 主题

Trilium 支持自定义用户主题，允许你个性化应用的外观。要创建自定义主题，请按照以下步骤操作：

1.  **创建 CSS 代码笔记**：首先创建一个类型为 `CSS` 的新[代码笔记](../Note%20Types/Code.md)。
2.  **使用** `#appTheme` **标注**：向笔记添加[属性](../Advanced%20Usage/Attributes.md) `#appTheme=my-theme-name`，其中 `my-theme-name` 是自定义主题的名称。
3.  **定义样式**：在笔记中编写自定义 CSS。

<details open="">
    <summary>自定义主题示例</summary>
    <pre><code class="language-text-x-trilium-auto">@font-face {
  font-family: 'Raleway';
  font-style: normal;
  font-weight: 400;
  src: url('/custom/fonts/raleway.woff2') format('woff2');
}&#10;
:root {
    --main-font-family: 'Raleway' !important;
    --main-font-size: normal;
    --tree-font-family: inherit;
    --tree-font-size: normal;
    --detail-font-family: inherit;
    --detail-font-size: normal;
    --detail-text-font-family: 'Garamond' !important;&#10;
    --main-background-color: #404552;
    --main-text-color: #AFB8C6;
    --main-border-color: #AFB8C6;
    --accented-background-color: #383C4A;
    --more-accented-background-color: #2F343F;
    --header-background-color: #383C4A;
    --button-background-color: #2F343F;
    --button-disabled-background-color: #404552;
    --button-border-color: #333;
    --button-text-color: #AFB8C6;
    --button-border-radius: 2px;
    --primary-button-background-color: #6c757d;
    --primary-button-text-color: white;
    --primary-button-border-color: #6c757d;
    --muted-text-color: #86919F;
    --input-text-color: #AFB8C6;
    --input-background-color: #404552;
    --hover-item-text-color: white;
    --hover-item-background-color: #4877B1;
    --active-item-text-color: white;
    --active-item-background-color: #4877B1;
    --menu-text-color: #AFB8C6;
    --menu-background-color: #383C4A;
    --tooltip-background-color: #383C4A;
    --link-color: lightskyblue;
    --modal-background-color: #404552;
    --modal-backdrop-color: black;
    --scrollbar-thumb-color: rgba(175, 184, 198, 0.5);
}&#10;
body .note-detail-text {
    font-size: 120%;
}&#10;
body .CodeMirror {
    filter: invert(100%) hue-rotate(180deg);
}</code></pre>
    <p>&nbsp;</p>
</details>

 

### 激活自定义主题

创建自定义主题后：

1.  转到“菜单” -> “选项”（<span class="tn-icon bx bx-cog"></span>）-> “外观”。
2.  在主题选择下拉列表中，你应该会看到自定义主题以你通过 `#appTheme` [标签](../Advanced%20Usage/Attributes.md)提供的名称列出。
3.  选择你的自定义主题以激活它。

你的自定义主题也会列在<a class="reference-link" href="UI%20Elements/Global%20menu.md">全局菜单</a> → _主题_ 下，并带有其笔记的图标。

如果你对主题进行了更改，请按 Ctrl + R 重新加载前端并应用更新。

### 共享和导入主题

自定义主题可以导出为 `.tar` 归档文件，并可与其他用户共享。但是，从不受信任的来源导入主题时要谨慎，因为它们可能包含可执行脚本，从而带来安全风险。

演示文档中提供了一个示例用户主题 _Steel Blue_。

![Steel Blue 主题](Themes_steel-blue.png)

### 将自定义 CSS 用于特定目的

除了完整主题外，Trilium 还允许使用不绑定到主题的自定义 CSS。这在脚本场景中特别有用，你可能希望修改特定的 UI 元素，例如更改树视图中笔记的颜色。

### 应用自定义 CSS

要使用自定义 CSS：

1.  **创建 CSS 代码笔记**：创建一个类型为 `CSS` 的新<a class="reference-link" href="../Note%20Types/Code.md">代码</a>笔记。
2.  **添加** `appCss` **标签**：使用 `#appCss` [标签](../Advanced%20Usage/Attributes.md)标注笔记。
3.  **编写 CSS**：将自定义 CSS 规则添加到笔记中。

例如：

```
/* Custom CSS to style specific elements */
.tree-item {
    color: #ff6347; /* Change tree item color */
}
```

当 Trilium 的前端启动时，所有带有 `appCss` 标签的笔记都会自动包含在 HTML 页面的 style 元素中。

进行更改后，请按 Ctrl + R 重新加载前端并应用新样式。

![](Themes_image.jpg)

### 为树中的特定笔记设置样式

要为树中的某些笔记应用特定样式：

*   **使用** `cssClass` **属性**：向笔记添加 `cssClass` [属性](../Advanced%20Usage/Attributes.md)，并为其分配一个表示所需 CSS 类的值。
*   **定义** `iconClass`：你还可以使用 `iconClass` 属性为笔记定义自定义图标，可从 [Box Icons](https://boxicons.com) 或你自己的自定义类中选择。

例如，如果你想为特定类型的笔记设置样式，例如包含 PNG 图像的笔记，可以使用 `type-image mime-image-png` 等类来定位它们。

### 用户提供的主题

有一个用户创建的主题画廊，展示了 Trilium 社区开发的各种自定义内容。有关更多信息，请查看<a class="reference-link" href="Themes/Theme%20Gallery.md">主题画廊</a>。

### 资源路径管理

在自定义主题或 CSS 中引用图像等内置资源时，你可以使用 `vX` 别名来避免硬编码版本号。例如，无需指定 `/assets/v0.57.0-beta/images/icon-grey.png`，你可以使用 `/assets/vX/images/icon-grey.png`，以保持主题与 Trilium 未来版本的兼容性。