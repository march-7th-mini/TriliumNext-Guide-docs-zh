# 任务管理器
任务管理器是 [demo notes](../Database.md) 中的一个[提升属性](../Attributes/Promoted%20Attributes.md)和[脚本](../../Scripting.md)展示。

> [!TIP]
> 如需在不使用脚本的情况下管理任务，请使用<a class="reference-link" href="../../Collections/Task%20List.md">任务列表</a>，这是一个支持截止日期、提醒和重复任务的集合。

## 演示

![](Task%20Manager_task-manager.png)

任务管理器管理未完成（TODO）任务和已完成任务（doneDate 属性非空）。未完成任务进一步按位置和任意标签分类——每当您更改任务笔记中的标签属性时，该任务就会自动移动到相应的位置。

任务管理器还与[日记笔记](Day%20Notes.md)集成——笔记会被[克隆](../../Basic%20Concepts%20and%20Features/Notes/Cloning%20Notes.md)到日记笔记中，同时克隆到 todoDate 笔记和 doneDate 笔记（带有“TODO”或“DONE”的[前缀](../../Basic%20Concepts%20and%20Features/Navigation/Tree%20Concepts.md)）。

## 实现

新任务在 TODO 笔记中创建，该笔记具有指向任务模板的 `~child:template` [关系](../Attributes.md)（参见[属性继承](../Attributes/Attribute%20Inheritance.md)）。

### 属性

任务模板定义了若干[提升属性](../Attributes/Promoted%20Attributes.md)——todoDate、doneDate、tags、location。重要的是，它还定义了 `~runOnAttributeChange` 关系——在属性变更时运行的[事件](../../Scripting/Backend%20scripts/Backend%20Events.md)处理器。这个[脚本](../../Scripting.md)处理例如当我们填写 doneDate 属性时的情况——这意味着任务已完成，应移动到“Done”笔记并从 TODO、位置和标签中移除。

### 新建任务按钮

还有一个“按钮”笔记，其中包含简单的脚本，用于添加一个按钮以在 TODO 笔记中创建新笔记（任务）。

```
api.addButtonToToolbar({
    title: 'New task',
    icon: 'check',
    shortcut: 'alt+n',
    action: async () => {
        // creating notes is backend (server) responsibility so we need to pass
        // the control there
        const taskNoteId = await api.runOnBackend(async () => {
            const todoRootNote = await api.getNoteWithLabel('taskTodoRoot');
            const {note} = await api.createNote(todoRootNote.noteId, 'new task', '');

            return note.noteId;
        });

        // we got an ID of newly created note and we want to immediatelly display it
        await api.activateNewNote(taskNoteId);
    }
});
```

### CSS

在上面的演示截图中，您可能会注意到 TODO 任务显示为红色，而 DONE 任务显示为绿色。

这是通过以下 CSS [代码笔记](../../Note%20Types/Code.md)实现的，它定义了额外的 CSS 类：

```
span.fancytree-node.todo .fancytree-title {
    color: red !important;
}

span.fancytree-node.done .fancytree-title {
    color: green !important;
}
```

这个[代码笔记](../../Note%20Types/Code.md)带有 `#appCss` [标签](../Attributes.md)，Trilium 在启动时会识别它并将其作为 CSS 加载到应用程序中。

此功能的第二部分基于上述事件处理器，它根据任务状态为任务分配 `#cssClass` 标签，值为“done”或“todo”。