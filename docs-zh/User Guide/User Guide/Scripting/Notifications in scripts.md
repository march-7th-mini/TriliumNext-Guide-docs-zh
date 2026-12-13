# 脚本中的通知
脚本可以在铃铛中发出通知，为通知添加按钮，并显示其工作进度。前端脚本和后端脚本都通过 `api.notifications` 发出通知。按钮被按下时运行的函数称为处理器，仅存在于前端脚本中。

下面的教程分四步构建一个小示例。其后的章节介绍细节。每个方法和字段也列在 <a class="reference-link" href="Script%20API/Frontend%20API.md">前端 API</a> 和 <a class="reference-link" href="Script%20API/Backend%20API.md">后端 API</a> 中。

要创建、查找或移除笔记的提醒，脚本使用 `api.createReminder()`、`api.searchForReminders()`、`api.getReminders()` 和 `api.removeReminder()` 方法。随后 Trilium 会自行显示这些提醒的通知。更多信息请参阅 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notifications/Reminders.md">提醒</a> 中的 _脚本中的提醒_ 一节。

## 教程

每一步都在类型为 _JavaScript (Trilium frontend)_ 的 <a class="reference-link" href="../Note%20Types/Code.md">代码</a> 笔记中运行：粘贴代码并按下 <span class="tn-icon bx bx-play"></span> _执行脚本_ 按钮。尝试时请保持 _常规_ 通知类别处于开启状态，因为已关闭类别的通知会被丢弃。

### 第 1 步：创建通知

```javascript
await api.notifications.create({
    title: "My first notification",
    description: "Raised by a frontend script."
});
```

铃铛会将此通知计为新通知。打开铃铛，可在列表顶部找到它，标记为来自你的脚本，并带有指向脚本笔记的链接。除非 _静默_ 已开启，否则还会显示一条浮层提示。

### 第 2 步：指向笔记并添加按钮

用以下脚本替换原脚本，但先不要运行：

```javascript
const today = await api.getTodayNote();

await api.notifications.create({
    id: `guide:journal:${today.noteId}`,
    title: "Time to write in your journal",
    noteId: today.noteId,
    type: "persistent",
    handler: "guide:journal",
    actions: [
        { id: "write", caption: "Write now", icon: "bx bx-pencil" },
        { id: "skip", caption: "Skip today", icon: "bx bx-x" }
    ]
});
```

*   `noteId` 使通知关联到今天的日记笔记。
*   `actions` 是按钮，最多五个。`handler` 指定运行这些按钮的函数名称，该函数在第 3 步注册。在注册该名称的处理器之前，按钮保持隐藏。
*   `type: "persistent"` 使通知保留，直到其处理器将其移除。_全部清除_ 会将其留在列表中。
*   `id` 使第二次运行替换此通知，而不是再添加一个。

### 第 3 步：处理通知及其按钮

创建第二个前端代码笔记，粘贴此处理器并执行它。然后运行第 2 步中的脚本。

```javascript
api.notifications.registerActionHandler("guide:journal", async ({ action, notification }) => {
    // A click on the notification itself, or on its toast.
    if (action === null) {
        await api.activateNote(notification.noteId);
        return;
    }

    if (action.id === "write") {
        await api.activateNote(notification.noteId);
        // Change the description and the buttons.
        return {
            update: {
                description: "Press Done when you've finished.",
                actions: [ { id: "done", caption: "Done", icon: "bx bx-check" } ]
            }
        };
    }

    if (action.id === "done" || action.id === "skip") {
        // Remove the notification.
        return { dismiss: true };
    }
});
```

通知现在显示 _立即撰写_ 和 _跳过今天_。点击通知会打开今天的笔记。_立即撰写_ 也会打开它，并将按钮替换为 _完成_。_完成_ 和 _跳过今天_ 会移除通知。

处理器接收一个包含两个字段的对象：

*   `action` 是被按下的按钮，包含其 `id`；若点击的是通知本身，则为 `null`。
*   `notification` 是通知，包含其所有字段。它是只读的：要更改通知，请返回 `{ update: … }`。

一旦注册了处理器，点击通知本身不再自动打开其笔记：由处理器决定，如 `action === null` 分支所示。处理器的返回值决定通知的后续处理：

| 返回值 | 效果 |
| --- | --- |
| 无 | 标准通知被标记为已读。持久通知保持原样。 |
| `{ dismiss: true }` | 通知被移除。 |
| `{ update: { … } }` | 通知被更改。该对象接受与 `update()` 相同的字段。 |

处理器仅在其脚本运行的窗口中有效，且仅在 Trilium 重新加载之前有效。要在每次启动时在每个窗口中注册它，请为处理器的笔记添加标签 `#run=frontendStartup` 和 `#run=mobileStartup`（参见 <a class="reference-link" href="Frontend%20Basics/Frontend%20Events.md">前端事件</a>）。

### 第 4 步：在工作运行时显示进度

在前端代码笔记中运行以下代码，并在运行时打开铃铛：

```javascript
const progress = api.notifications.createTransientNotification({
    title: "Preparing the journal summary",
    progress: 0
});

try {
    for (let step = 1; step <= 4; step++) {
        // Replace this delay with one step of your work.
        await new Promise((resolve) => setTimeout(resolve, 750));
        progress.setProgress(step / 4);
        progress.setProgressLabel(`${step} of 4`);
    }
} finally {
    progress.dismiss();
}
```

列表顶部会出现一张带进度条的卡片。四步之后卡片消失，且不显示浮层提示。

这是一个瞬态通知：它在操作运行时显示，且从不存储或同步。`createTransientNotification()` 立即返回其句柄，无需 `await`。在 `finally` 中调用 `dismiss()`，以便即使工作失败卡片也会消失。

## 通知的字段

| 字段 | 描述 |
| --- | --- |
| `title` | 标题。当设置了 `noteId` 时可以省略：此时显示笔记的标题。 |
| `description` | 标题下方的较长文本。 |
| `icon` | 图标类，例如 `bx bx-calendar`。默认情况下，当设置了 `noteId` 或 `link` 时使用笔记的图标，否则使用类别的图标。 |
| `noteId` | 通知所关联的笔记。点击会打开它。 |
| `link` | 笔记内的位置，作为内部链接，例如 `#root/abc123?block=xyz`。用它代替 `noteId`。 |
| `attentionLevel` | `low`、`medium`（默认）或 `high`。 |
| `category` | `general`（默认）、`reminder` 或 `security`。用户可以关闭每个类别。 |
| `type` | `standard`（默认）或 `persistent`，后者保留直到其处理器将其移除。 |
| `actions` | 最多五个按钮，每个包含 `id`、`caption` 和可选的 `icon`。 |
| `handler` | 运行按钮的处理器名称。 |
| `id` | 你为通知指定的 ID，以便稍后更改或移除它。 |
| `tag` | 一组通知共享的名称，用于通过 `getByTag()` 查找它们。 |

所有文本均为纯文本：HTML 按原样显示，不会被渲染。

注意力级别决定通知的醒目程度：

*   `low`：仅在铃铛上计数。
*   `medium`：显示 10 秒的浮层提示，并播放声音。
*   `high`：显示无计时器的浮层提示，用户关闭或阅读通知时关闭，播放声音，并通过已启用的 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notifications/Notification%20channels.md">通知渠道</a> 转发。

无论注意力级别如何，渠道也会转发 `reminder` 类别的持久通知。

用户设置优先：_静默_ 会暂停浮层提示和声音，_声音提醒_ 会关闭声音。通常，将 `high` 保留给真正需要关注的内容，因为它可以到达用户的手机。

## 更新和移除通知

为通知指定 `id` 以便稍后操作。ID 可以使用字母、数字和 `_ . : -`，最多 100 个字符。然后选择合适的方式：

*   要就地更改通知，请使用其 ID 调用 `update()`。其他内容不变：不显示新的浮层提示，已读通知保持已读。
*   要用新通知替换它，请使用相同的 `id` 且不带 `raisedAt` 再次调用 `create()`。新通知为未读，并像任何新通知一样提醒。
*   要从多个设备或多次运行中发出一个事件，请在所有地方使用相同的 `id` 和相同的 `raisedAt` 调用 `create()`。第一次调用存储通知，后续调用返回已存储的通知。一旦用户将其移除，它们返回 `null`。参见下面的 _多个设备上的一个事件_。
*   要移除通知，请使用其 ID 调用 `dismiss()`。

```javascript
await api.notifications.create({
    id: "export-status",
    title: "Export finished",
    description: "12 notes were exported."
});

// Change the description. This shows no new toast.
await api.notifications.update("export-status", { description: "14 notes were exported." });

// Remove the notification.
await api.notifications.dismiss("export-status");
```

*   `update()` 仅更改你传入的字段。空字符串会清除文本，如 `{ description: "" }`。当没有通知具有该 ID 时，它解析为 `null`。
*   通知始终指明发出它的脚本，即使另一个脚本更新了它。对于由 <a class="reference-link" href="../Note%20Types/Render%20Note.md">渲染笔记</a> 运行的脚本，它改为指明渲染笔记，其链接打开渲染笔记。
*   `getById(id)` 返回通知，或 `null`。
*   `getByTag(tag)` 返回具有该 `tag` 的每个通知，最新的在前。多个通知可以共享一个标签。

这些方法返回的通知还会告知其 `state`：`pending`（新）、`seen` 或 `read`。

## 从后端脚本发出通知

后端脚本使用相同的 `api.notifications`，但没有 `registerActionHandler()` 和 `getActionHandler()`。在后端脚本中发出的通知仍然可以有按钮：前端脚本注册它们的处理器，如第 3 步所示。

后端脚本不能在顶层使用 `await`。不带它调用方法：每次调用立即生效。

```javascript
const count = api.searchForNotes("#todo").length;

api.notifications.create({
    title: `${count} notes still have a #todo label`,
    attentionLevel: "low"
});
```

在列表中，通知链接到发出它的脚本笔记。后端脚本默认禁用；参见 <a class="reference-link" href="Security.md">安全</a>。

## 更多关于按钮和处理器

*   在按钮应生效的每个窗口中注册处理器。在未注册处理器的位置，按钮隐藏，持久通知改为提供 _仍然忽略_。
*   以你的脚本命名处理器，如 `guide:journal`。名称使用与 ID 相同的字符，以 `trilium:` 开头的名称保留给 Trilium。
*   处理器会为每个指明它的通知运行，包括由其他脚本或其他程序发出的通知。在处理器更改笔记之前，建议检查 `notification.producer`。它是 `script:` 后跟后端脚本笔记的 ID，前端脚本为 `client`，或 `etapi:` 后跟 ETAPI 令牌的 ID。
*   如果处理器抛出错误，通知保持原样，浮层提示说明操作失败，错误位于浏览器控制台中。
*   如果通知在处理器运行期间发生变化，例如在另一台设备上，返回的更新会被丢弃。返回的移除仅移除处理器收到的通知，而不是期间再次发出的通知。
*   在桌面应用中，一旦某个 Trilium 窗口注册了处理器，[系统通知](../Basic%20Concepts%20and%20Features/Notifications.md) 也会显示按钮。按下按钮会打开 Trilium 并在该窗口中运行处理器，与在列表中按下按钮相同。没有标题的按钮，如关于受保护笔记的通知上的按钮，仅出现在列表中。

## 操作笔记

处理器通常操作通知所关联的笔记：它将任务标记为完成，或移除使脚本发出提醒的标签。`notification.noteId` 保存该笔记的 ID。

前端脚本使用 `api.setLabel()`、`api.removeLabel()`、`api.setRelation()` 和 `api.removeRelation()` 设置和移除笔记的属性。每个方法首先接收笔记的 ID，且都不需要后端脚本。

此示例提醒你标记为 `#remind` 的笔记，例如任务。首先，注册处理器：将其放入带有标签 `#run=frontendStartup` 和 `#run=mobileStartup` 的前端代码笔记中，并执行一次。

```javascript
api.notifications.registerActionHandler("guide:task", async ({ action, notification }) => {
    const { noteId } = notification;

    // A click on the notification itself, or on its toast.
    if (action === null) {
        await api.activateNote(noteId);
        return;
    }

    if (action.id === "start") {
        await api.setLabel(noteId, "status", "In progress");
        return {
            update: {
                description: "In progress.",
                actions: [ { id: "done", caption: "Done", icon: "bx bx-check" } ]
            }
        };
    }

    if (action.id === "done") {
        await api.setLabel(noteId, "status", "Done");
        await api.removeLabel(noteId, "remind");
        return { dismiss: true };
    }
});
```

然后为一个测试笔记添加 `#remind` 标签，保持 _提醒_ 通知类别开启，并从另一个前端代码笔记发出提醒：

```javascript
// Keep only the notes that own #remind: removeLabel() can't remove an inherited one.
const tasks = (await api.searchForNotes("#remind"))
    .filter((task) => task.hasOwnedLabel("remind"));

for (const task of tasks) {
    await api.notifications.create({
        id: `guide:task:${task.noteId}`,
        noteId: task.noteId,
        description: `Status: ${task.getLabelValue("status") ?? "not started"}.`,
        category: "reminder",
        type: "persistent",
        handler: "guide:task",
        actions: [
            { id: "start", caption: "Start", icon: "bx bx-play" },
            { id: "done", caption: "Done", icon: "bx bx-check" }
        ]
    });
}
```

每个通知显示其任务的标题，因为它没有自己的 `title`。_开始_ 将任务的 `#status` 标签设置为 _进行中_，并在通知上只留下 _完成_。_完成_ 将 `#status` 设置为 _完成_，移除 `#remind` 以便下次运行不再提醒你该任务，并移除通知。如果任务是 <a class="reference-link" href="../Collections/Kanban%20Board.md">看板</a> 上的卡片，该看板按 _状态_ 对其卡片分组（看板默认如此），并具有 _进行中_ 和 _完成_ 列，则卡片会移动到该列。

须知：

*   `api.setLabel()` 设置笔记拥有的标签的值，或在笔记不拥有任何标签时添加该标签。`api.removeLabel()` 移除笔记拥有的该名称的标签，或仅移除你传入值的标签。继承的标签保持原样。
*   `api.setRelation(noteId, name, targetNoteId)` 和 `api.removeRelation()` 对关系执行相同操作。
*   提供不带 `#` 或 `~` 的名称：`api.setLabel(noteId, "status")`，而不是 `"#status"`。
*   每次调用在更改到达前端后解析，因此之后 `api.getNote()` 返回的笔记会显示它。`api.getNote()` 和 `api.searchForNotes()` 给出的笔记可以读取，如 `task.getLabelValue("status")` 所做，且仅通过这些方法更改。
*   如果调用失败，处理器失败：通知保持原样，浮层提示说明操作失败。每个属性更改单独保存，因此如果后续更改失败，较早的更改保持已保存。

## 更多关于进度

*   `progress` 从 `0` 到 `1`。负值，如 `-1`，为长度未知的工作显示移动条。没有 `progress` 时不显示条。
*   句柄为每个字段都有设置器：`setTitle()`、`setDescription()`、`setIcon()`、`setProgress()`、`setProgressLabel()` 和 `setActions()`。空字符串会清除文本。
*   你可以根据需要频繁调用设置器。Trilium 会分组更改，每秒最多发送几次更新。
*   瞬态通知在与脚本连接到同一服务器或桌面应用的每个窗口中显示，其他地方不显示。前端脚本也可以仅在其自己的窗口中显示它，如下所述。
*   它在脚本调用 `dismiss()` 时结束。如果前端脚本的窗口先关闭，它约一分钟后结束。后端脚本的在其服务器或桌面应用重启时结束。

### 仅在一个窗口中显示进度

当前端脚本同时在多个窗口中运行时，例如带有 `#run=frontendStartup` 的脚本，每个窗口都会显示所有窗口的进度卡片。要仅在运行脚本的窗口中显示卡片，请将 `{ scope: "window" }` 作为第二个参数传入：

```javascript
const progress = api.notifications.createTransientNotification({
    title: "Preparing the journal summary",
    progress: 0
}, { scope: "window" });
```

*   其他窗口不显示该卡片。
*   卡片在脚本调用 `dismiss()` 时结束，或在其窗口重新加载或关闭时结束。
*   没有第二个参数时，作用域为 `"shared"`：每个窗口都显示卡片。
*   只有前端脚本可以使用 `window` 作用域，因为后端脚本没有窗口。

### 取消按钮

瞬态通知也可以有按钮。其处理器可以位于同一脚本中，因为通知仅在脚本运行时存在。以下脚本使用 `window` 作用域，因此进度卡片及其取消按钮仅在启动运行的窗口中显示。即使同时运行多次也能工作：一个处理器服务于一个窗口的所有运行，并通过通知的 ID 找到要停止的运行。

```javascript
// The cancel functions of the runs in progress, by notification ID. They are kept on
// `window`, so that every run in this window shares them.
if (!window.guideCancels) {
    window.guideCancels = new Map();
}
const cancels = window.guideCancels;

api.notifications.registerActionHandler("guide:progress", ({ action, notification }) => {
    const cancel = cancels.get(notification.id);
    if (action && action.id === "cancel" && cancel) {
        cancel();
    }
});

const progress = api.notifications.createTransientNotification({
    title: "Preparing the journal summary",
    progress: 0,
    actions: [ { id: "cancel", caption: "Cancel", icon: "bx bx-x" } ],
    handler: "guide:progress"
}, { scope: "window" });

let isCancelled = false;
cancels.set(progress.id, () => {
    isCancelled = true;
});

try {
    for (let step = 1; step <= 4 && !isCancelled; step++) {
        await new Promise((resolve) => setTimeout(resolve, 750));
        progress.setProgress(step / 4);
    }
} finally {
    cancels.delete(progress.id);
    progress.dismiss();
}
```

对于瞬态通知，处理器接收的 `notification` 其 `type` 为 `"transient"`。返回的 `{ dismiss: true }` 或 `{ update: … }` 仅在创建通知的窗口中有效。

### 来自后端脚本的进度

后端脚本同步运行，列表仅在该次运行完成后才接收更改。因此，在同一次运行中创建并移除的通知永远不会显示。在后端脚本中，瞬态通知用于运行之后继续的工作，例如使用 `fetch()` 发出的请求：

```javascript
// Replace the URL with the address of the data you need.
const url = "https://example.com/data.json";

const progress = api.notifications.createTransientNotification({
    title: "Downloading data",
    progress: -1
});

fetch(url)
    .then((response) => {
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        return response.json();
    })
    .then((data) => api.log(`Downloaded ${Object.keys(data).length} entries.`))
    .catch((e) => api.log(`The download failed: ${e.message}`))
    .finally(() => progress.dismiss());
```

在后端脚本中，当 Trilium 拒绝更改时，`createTransientNotification()` 和设置器会抛出错误，例如显示过多瞬态通知时的 `transient-limit`。

## 多个设备上的一个事件

计划的后端脚本，例如带有 `#run=daily` 的脚本，会在你的每台设备上运行，每次运行都会发出自己的通知。要获得单个通知，请仅在一台设备上运行脚本，使用 `#runOnInstance` 标签（参见 <a class="reference-link" href="Backend%20scripts/Backend%20Events.md">后端事件</a>）。

当设备按设计发出同一事件时，请在所有地方为其指定相同的 `id` 和相同的 `raisedAt`：Trilium 随后显示一个通知。`raisedAt` 是事件发生的时间，以 UTC 表示，格式为 `YYYY-MM-DD HH:mm:ss.SSSZ`，最多在未来一小时。请注意，在其 `raisedAt` 之后超过 10 分钟发出的通知不显示浮层提示。

## 关于受保护笔记的通知

关于受保护笔记的通知是 _敏感的_：其文本被加密，仅在受保护会话打开时显示。在会话之外，通知显示通用标题，如 _提醒_。

*   默认情况下，`title` 和 `description` 成为私有文本。按钮的标题、`progressLabel` 和 `link` 的参数被省略，因此按钮显示 _操作 1_、_操作 2_ 等。
*   要同时显示公开文本，请将私有文本作为 `protectedTitle` 和 `protectedDescription` 传入。其他字段，包括 `title` 和 `description`，则按原样保持公开，因此不要在其中重复私有文本。
*   仅当发出通知时受保护会话已打开，私有文本才会被保存。否则，它会被丢弃。
*   `sensitive: true` 使任何通知变为敏感，且敏感通知保持敏感。
*   `id`、`tag` 和 `link` 以纯文本形式存储在所有设备上。用笔记 ID 和日期构建它们，并避免在其中包含私有信息。

有关受保护会话，请参阅 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notes/Protected%20Notes.md">受保护笔记</a>。

## 限制和错误

*   后端脚本每分钟最多发出或更新 30 个通知，每天最多 500 个。所有前端脚本共享一个这样的预算。当脚本达到每日限制时，列表会说明。
*   一个通知最多可容纳 8 KiB 的文本和操作。
*   服务器或桌面应用同时最多显示来自脚本和其他程序的 15 个瞬态通知，每个最多 2 KiB。其中最多 10 个可来自一个后端脚本，或来自所有前端脚本的总和。除此之外，每个窗口最多显示 10 个 `window` 作用域的瞬态通知。
*   当用户关闭了通知的类别时，`create()` 解析为 `null`，且不存储任何内容。

`create()`、`update()` 和 `dismiss()` 会以错误拒绝，其消息为短代码：

| 代码 | 含义 |
| --- | --- |
| `invalid-input` | 字段的类型、值或长度错误。 |
| `reserved-name` | ID、标签或处理器以 `trilium:` 开头。 |
| `too-large` | 通知大于 8 KiB。 |
| `budget`、`daily-budget` | 脚本发出的通知过多。 |
| `full` | 设备已容纳尽可能多的通知。 |
| `raised-ahead` | `raisedAt` 在未来超过一小时。 |

在前端脚本中，将 `try`/`catch` 放在 `await` 周围。在后端脚本中，使用 `.catch()`：

```javascript
api.notifications.create({ title: "The report is ready" })
    .catch((e) => api.log(`The notification was refused: ${e.message}`));
```

## 编写渠道脚本

渠道脚本将高优先级通知和提醒转发到你选择的位置。它是一个带有 `#notificationChannel` 标签的 JavaScript 笔记，用户在设置中启用它（参见 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notifications/Notification%20channels.md">通知渠道</a>）。

Trilium 为每个转发的通知运行一次脚本，并在 `api` 中提供三个额外字段：

| 字段 | 描述 |
| --- | --- |
| `api.notification` | 通知：`title`、`description`、`category`、`attentionLevel`、`raisedAt`、`noteId` 和 `key`。 |
| `api.delivery` | 本次尝试：`key`、`attempt`（第一次为 `1`）和 `signal`，后者在 30 秒后中止。 |
| `api.channelSettings` | 渠道笔记的标签，与启用渠道时相同。例如，`#topic=alerts` 对应 `api.channelSettings.topic`。 |

当脚本无错误完成时，通知即被送达。如果后端脚本抛出错误，Trilium 会在 1、5 和 30 分钟后重试。如果前端脚本抛出错误，通知不会发送，且 Trilium 不会重试。对于异步工作，后端脚本返回其 promise，前端脚本可以使用 `await`。

此后端渠道发送到 ntfy，主题位于渠道笔记的 `#topic` 标签中：

```javascript
const { title, description } = api.notification;

return fetch("https://ntfy.sh/", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
        topic: api.channelSettings.topic,
        title,
        message: description || title
    }),
    signal: api.delivery.signal
}).then((response) => {
    if (!response.ok) {
        throw new Error(`ntfy answered with HTTP ${response.status}`);
    }
});
```

须知：

*   将 `api.delivery.signal` 传递给脚本等待的对象。在脚本完成之前，渠道不接受其他通知。
*   `api.notification.key` 对于发送一个通知的每次尝试都相同，因此接收方可以用它跳过重复。
*   从 `api.channelSettings` 读取设置，而不是用 `getLabelValue()`，后者也会返回继承的标签。`api.channelSettings` 仅包含用户在启用渠道时审阅的内容。
*   关于受保护笔记的通知到达时没有 `noteId`，仅包含其公开文本，且仅在用户在渠道设置中允许时。
*   对脚本或其笔记标签的任何更改都会停止渠道，直到用户再次启用它。
*   后端渠道仅在启用后端脚本的地方运行，即在转发的设备上。

## 另请参阅

*   <a class="reference-link" href="Script%20API/Frontend%20API.md">前端 API</a> 和 <a class="reference-link" href="Script%20API/Backend%20API.md">后端 API</a> 了解每个方法和字段。
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notifications.md">通知</a> 了解用户看到的内容。
*   <a class="reference-link" href="../Advanced%20Usage/ETAPI%20(REST%20API)/Notifications%20through%20ETAPI.md">通过 ETAPI 发送通知</a> 了解从其他程序发出通知。