# 带扩展任务状态的导出内容
如果你是处理[从 Trilium 导出](Trilium%20ZIP%20export%20format.md)的 HTML 或 Markdown 内容的开发者，以下是任务状态存储方式的详细信息。

## HTML 笔记

Trilium 将任务状态标识符存储在待办事项列表 `<li>` 元素的 `data-trilium-task-state` 属性中。任务状态的标题也会一并包含，以提供后备的人类可读工具提示（即使未渲染自定义复选框时也会显示）。

```html
<ul class="todo-list">

  <li data-trilium-task-state="urgent" title="Urgent priority">
    <label class="todo-list__label">
      <input type="checkbox" disabled="disabled">
      	<span class="todo-list__label__description">
      		Replace the timing belt
      	</span>
    </label>
  </li>
  
</ul>
```

复选框字形、颜色及其他细节不存在于 HTML 标记中。它们在渲染时从 Trilium 隐藏子树中“任务状态”下的任务状态定义解析得出。

默认任务状态使用以下标识符：

| 标题 | 标识符 | 计为已完成 |
| --- | --- | --- |
| 无 | none | 否 |
| 进行中 | doing | 否 |
| 已完成 | done | 是 |
| 也许 | maybe | 否 |
| 已取消 | cancelled | 否 |

## Markdown 笔记

导出的 Markdown 笔记只需在复选框主体内携带与任务状态对应的 Markdown 符号，与编辑器中显示的一致。

```html
- [ ] None
- [/] Doing
- [X] Done
- [?] Maybe
- [-] Cancelled
```