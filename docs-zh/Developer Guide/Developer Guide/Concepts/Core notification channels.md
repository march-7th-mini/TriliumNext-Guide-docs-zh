# 核心通知通道

核心通知通道是一种表面，它持有实例当前的通知并对其采取操作：它跟随每一次变更，将通知标记为已见或已读，关闭通知并运行其按钮。带面板和弹出提示的铃铛是一个，ETAPI 适配器和桌面应用的系统通知也是。

## 两种通道

Trilium 有两种通知通道，它们回答两个不同的问题：

|  | 普通通道 | 核心通道 |
| --- | --- | --- |
| 问题 | 无人查看时通知谁 | 当前有什么，用于展示和响应 |
| 示例 | webhook、邮件通道、带 `#notificationChannel` 的代码笔记 | 每个窗口中的 `trilium:panel`、服务器上的 `trilium:etapi`、桌面应用中的 `trilium:desktop` |
| 通知 | `high` 通知以及类别为 `reminder` 的 `persistent` 通知，各一次，最迟在其 `raisedAt` 之后 23 小时 | 整个视图和瞬态通知，随每次变更 |
| 方向 | 单向，发往 Trilium 外部的接收者 | 双向：标记、关闭和按下 |
| 创建者 | 用户（作为同步记录）或脚本 | 内置代码，在其运行时启动时 |
| 文本 | 公开 | 公开，或对面板还包括私有文本 |

普通通道在用户指南的 _通知通道_ 页面中描述。关闭的应用仍由普通通道负责，因为核心通道需要运行中的宿主。

## 宿主

每个运行时都有一个宿主，通道注册到驱动其表面的运行时的宿主：

| 宿主 | 文件 | 通过什么工作 | 实例 |
| --- | --- | --- | --- |
| 前端宿主 | `apps/client/src/services/notification_core_channels.ts` | 窗口的 store，`services/notifications.ts` | 每个窗口一个 |
| 后端宿主 | `packages/trilium-core/src/services/notifications/core_channels.ts` | `NotificationService`，通过 feed 监视器（`feed_watcher.ts`） | 每个后端一个 |

`registerCoreChannel(channel)` 立即连接通道并返回移除它的函数。使用已注册 `id` 的第二个通道会被拒绝，请求 `session` 文本的后端通道也会被拒绝。在 core 中，`registerCoreChannel()` 由 `services/notifications/index.ts` 导出。只有内置代码才能注册通道：脚本和插件都没有相应的 API。

后端的窗口不是该后端的通道。它们通过 REST 和 WebSocket 保持为其客户端。

## 契约

两个宿主共享的类型和规则位于 `packages/commons/src/lib/notification_core_channels.ts`。

```typescript
interface CoreNotificationChannel<P extends CoreNotificationPort> {
    readonly id: string;                    // "trilium:<surface>" for a built-in one
    readonly actor: "user" | "program";     // who presses through it
    readonly text: "public" | "session";    // which text it gets
    readonly alertRank?: number;            // the panel has 0
    connect(port: P): void | (() => void);
    presentAlert?(alert: NotificationAlert, offer: AlertOffer): void | Promise<void>;
}
```

### 文本范围

*   `public` 不包含敏感通知的私有文本，也不包含受保护笔记的标题，即使受保护会话已打开也是如此。每个后端通道以及窗口之外的每个表面都采用它，因为通知中心或锁屏会保留它所显示的内容。
*   `session` 仅存在于窗口中。它是面板显示的文本，在窗口拥有私有文本时也包括私有文本。

feed、alert 和 `describe()` 遵循通道的范围。commons 的 `readNotificationText()` 是两个范围的文本规则。

### 端口

| 成员 | 作用 |
| --- | --- |
| `getFeed()` | 给出宿主当前的 feed。 |
| `subscribe(listener)` | 在宿主每次唤醒时调用监听器。返回取消订阅的函数。 |
| `setState(refs, state)` | 将各代标记为 `seen` 或 `read`。 |
| `dismiss(refs, reason)` | `user` 是 _移除_，会留下持久通知。`force` 是 _仍然关闭_。 |
| `markMatching(filter, state, reach?)` | 标记过滤器选中的每个通知。_全部标记为已读_ 传入 `{}`。 |
| `dismissMatching(filter, reach?)` | 关闭过滤器选中的标准通知。_全部清除_ 传入 `{}`。 |
| `getActions(notification)` | 当此宿主的处理器运行时，给出该通知的操作。处理器仍可拒绝其中之一。 |
| `invoke(target, action, options?)` | 运行按钮，或对 `null` 运行默认操作。 |

一次调用接受任意数量的 ref，并只读取它们一次。宿主将它们拆分为其传输的批次。

前端端口返回 Promise，并添加 `whenComplete()`、`describe()`、`hasDefaultAction()`、`hasHandler()` 和 `setSilent()`。它还有 `render()` 和 `getRenderHookFilters()`，用于访问窗口的[渲染钩子](#render-hooks)。后端端口是同步的，在调用者的事务中运行，并添加 `getFeed({ nowMs })`、`getView({ nowMs })`、`find(id, { nowMs })` 和 `wakeIfDue({ nowMs, monotonicMs })`。它还有 `confirmAlert(key)` 和 `releaseAlert(key)`，用于[结束声明](#alerts-of-a-backend-channel)。

### feed 及其变更

feed 持有视图（最新的在前）、瞬态通知（最早的在前）、`pendingCount`、`unreadCount`、`progress`、`hasIndeterminateProgress`、`isComplete`、`limits` 和 `isSilent`。它是冻结的，其中的一切也是。宿主会保留字段未变的每个通知的对象，跨重载也是如此，因此表面通过引用比较通知。

在每次唤醒时，监听器收到一个 `NotificationFeedChange`：新的 feed、一个 `cause`（`load`、`live` 或 `failed`）、`isViewWake`、`areHandlersChanged`，以及按 `id` 列出的变更条目：

*   `added`：视图之前未显示的 `id`。
*   `replaced`：`id` 的新一代，具有另一个 `raisedAt`。瞬态通知从不被替换。
*   `updated`：同一代但另一个字段发生变化，例如其文本、图标、进度、操作、状态或私有文本。
*   `removed`：视图不再显示该 `id` 的任何一代。

未发现任何差异的唤醒会给出两个空列表。监听器在订阅时不会被调用，因此它先读取 `getFeed()`。在窗口中，变更还带有 `areRenderHooksChanged`，当渲染钩子被注册、替换或移除后为 true。

### 警报

后端决定哪个通知获得警报。它先将警报提供给自己的通道，然后连同其通道所声明的内容发送给每个窗口。每个宿主按 `alertRank` 从高到低，逐个轮次将警报提供给其通道。每个通道获得 `offer.earlier`，即它之前的通道所声明的内容。

在窗口中，一个轮次在以下首个事件时结束：声明、`presentAlert()` 结束，或一秒。在后端，轮次是同步的：它在声明时结束，或在 `presentAlert()` 返回时结束，不等待它返回的 Promise。轮次之后，`claim()` 返回 `false`，且 `offer.signal` 被中止。

*   在任何副作用之前声明：在 `claim()` 返回 `true` 之前不显示也不发声，一旦返回 `false` 则什么都不做。
*   在窗口中，声明是最终的。声明之后失败的显示会被记录，且警报不会再次提供。后端通道则[结束其声明](#alerts-of-a-backend-channel)。
*   显示按通道的节奏跟随声明。在显示之前再次从 feed 读取该代，一旦它离开 feed 或不再处于待处理状态则不显示任何内容。
*   `isSilent` 和 `isSoundOn` 约束每个通道：设备静音时不进行任何打断，静音时或声音警报关闭时不发声。

面板的等级为 0 且排在最后，因此它代表未声明的通道。在桌面应用的窗口中，`offer.earlier` 从后端所声明的内容开始，因此对于后端通道显示的警报，面板不显示弹出提示。连接到桌面应用的浏览器运行在另一台设备上，因此它从零开始并显示其弹出提示。

### 后端通道的警报

后端通道在其轮次之后显示警报，因此其对 `isShown` 的声明稍后以三种方式之一结束：

*   `port.confirmAlert(key)` 报告系统已显示该警报。
*   `port.releaseAlert(key)` 归还警报。后端再次将警报发送给窗口，带有 `isReoffer: true` 和 `claimed: { isSounded: true }`，因此其面板显示弹出提示但不响铃。
*   若 10 秒内两者都未调用，声明视为已释放。`offer.settlesAtMs` 是这 10 秒的结束时间，基于 `performance.now()` 的时钟，通道在此之后不显示该声明的任何内容。

对于通道未声明或声明已结束的 key，两个调用都返回 `false`。在 `confirmAlert()` 返回 `false` 之后，窗口已显示弹出提示，因此通道关闭它所显示的内容。移除通道会释放其声明。通道也可以在其轮次中调用它们：后端仅在最后一个轮次之后才对声明的结束采取行动。

后端通道声明的提醒仅在声明被确认时才计为已宣布。Trilium 关闭期间到期的提醒摘要走相同的路径。当后端通道呈现警报时，即使没有窗口打开，后端也会将摘要提供给它。

### 按下

按钮由其操作中的位置命名，`{ index, id }`，因为两个操作可以共享一个 ID。通过 ref（`{ id, raisedAt }`）的按下还携带显示该按钮的通知的 `revision`。宿主使用 commons 的 `checkPress()` 对照其 feed 显示的代检查按下，并以 `ActionOutcome` 回答：`opened`、`handled`、`no-handler`、`not-found`、`stale` 或 `failed`。

宿主运行其自身运行时的处理器。窗口运行由其 store 的 `registerActionHandler()` 注册的处理器。后端运行 `packages/trilium-core/src/services/notifications/actions.ts` 中的后端处理器，只有内置代码才能注册它们。提醒在那里注册其两个类别的处理器，`trilium:reminders` 和 `trilium:reminders:due`，使用 `services/reminders/answers.ts` 的 `answerPress()`，它与 ETAPI 路由和 AI 工具共享提醒的命令路径。它拒绝到期日期的 `mark` 按钮，因为只有窗口规划任务的状态。后端没有可打开的内容，因此通过后端端口的点击回答 `no-handler`。按下停留在其宿主的运行时中：桌面应用自行将其系统通知上的按下[转发](#the-built-in-channels)到窗口。

## 标记

标记从每个表面含义相同，因为它会同步并阻止普通通道：

*   显示通知不标记任何内容。
*   `seen` 用于用户曾置于面前并放下的通知，例如在视图中停留一秒的卡片，或用户关闭的弹出提示或系统通知。
*   `read` 用于用户打开或回答的通知。默认操作会自行将其标记为已读。

## 渲染钩子

渲染钩子是窗口的一个函数，它改变窗口的表面显示通知的方式。它可以更改标题、描述、图标、进度以及进度的标签。钩子还可以向卡片的标题和描述添加类。存储的通知保持不变，其按钮也是如此。

对于在提升之后发生变化的信息（例如距离事件还剩的时间），使用渲染钩子。新文本保留存储文本的上下文并加以补充。要更改存储的文本，请改为调用 `update()`。

只有客户端的内置代码才能注册渲染钩子，使用 `apps/client/src/services/notifications.ts` 的 `registerRenderHook()`。例如，此钩子向备份的通知添加一行，显示备份已运行多少分钟：

```typescript
const remove = notificationStore.registerRenderHook({
    name: "trilium:backup:elapsed",
    filter: { tag: "trilium:backup:running" },
    isLiveOnly: true,
    render({ notification, rendition, nowMs }) {
        if (notification.type === "transient") {
            return null;
        }
        const raisedAtMs = Date.parse(notification.raisedAt.replace(" ", "T"));
        const minutes = Math.floor((nowMs - raisedAtMs) / 60_000);
        const elapsed = t("backup.running-for", { count: minutes });
        return { description: [ rendition.description, elapsed ].filter(Boolean).join("\n") };
    }
});
```

到期日期的卡片是应用中的示例。`apps/client/src/services/reminder_cards.ts` 中的钩子写入剩余时间和日期，例如 _3 天后到期（2026 年 12 月 25 日）_，替换存储文本的第一行（该行只有日期）。下面的行保持不变。它的类仅设置这一行的颜色，因为卡片在它自己的元素 `notification-card-description-lead` 中绘制描述的第一行。

`registerRenderHook()` 返回的函数移除该钩子。面板中的卡片在每次注册和每次移除时重新绘制。

| 字段 | 含义 |
| --- | --- |
| `name` | 控制台中钩子的名称。同名的第二个钩子替换第一个。 |
| `filter` | 钩子应用到的通知，按 `tag`、`tagPrefix` 或 `handler`。它至少包含这些字段之一，且通知必须匹配给出的每个字段。 |
| `isLiveOnly` | 结果是否会自行过期。只有随时间推移重新绘制通知的表面才应用此类钩子。 |
| `render()` | 返回包含要更改字段的补丁，或返回 `null` 表示不做更改。 |

类型和规则位于 `packages/commons/src/lib/notification_render_hooks.ts`。指定 `trilium:` 标签或处理器的过滤器仅选择 Trilium 自身的通知。

### 渲染钩子返回什么

`render()` 获得通知、表面的文本范围、当前时间 `nowMs`，以及 _rendition_，即表面到目前为止显示的内容。它必须同步且快速，因为它在面板每次绘制时运行。它还必须纯净：只读取它获得的内容和永不变化的内容。

*   补丁的字段通过与提升字段相同的检查。若其中之一失败，整个补丁被拒绝。带有未知字段（如 `actions`）的补丁也会被拒绝。
*   `null` 移除描述、进度或其标签。标题和图标可以替换，但不能移除。
*   类不能以 `notification-` 开头，因为面板通过这些类找到卡片的各部分。
*   多个钩子可以选择同一个通知。它们按注册顺序运行，每个作用于前一个的 rendition。
*   抛出异常或其补丁被拒绝的钩子不做任何更改。控制台会命名它一次，其他钩子仍会运行。

### 渲染钩子的应用位置

| 表面 | 钩子 | 何时重新绘制 |
| --- | --- | --- |
| 面板中的卡片，包括瞬态通知的卡片 | 全部 | 每分钟、feed 每次变更时，以及钩子被注册或移除时 |
| 弹出提示 | 不带 `isLiveOnly` 的 | 当其通知变更时 |
| 桌面应用的系统通知 | 不带 `isLiveOnly` 的 | 当其通知所显示的内容变更时 |

`port.describe()` 给出钩子的结果，因此显示描述的表面无需为其编写自己的代码。ETAPI、普通通道和 _复制通知消息_ 使用存储的文本。

当钩子的结果依赖于不随通知变化而变化的内容（例如时间或通知是否已读）时，它需要 `isLiveOnly`。否则，系统通知可能会显示旧文本数天。

### 系统通知上的渲染钩子

桌面应用的主进程没有渲染钩子，因此它询问窗口：

1.  每个窗口将其渲染钩子的过滤器连同其处理器报告给主进程。
2.  在主进程显示某个过滤器选中的通知之前，它将通知的 _base_ 发送给一个窗口。base 是系统通知在没有钩子时显示的内容。
3.  窗口应用其钩子并以补丁回答。主进程按相同规则检查补丁，并显示结果。

若 400 毫秒内没有回答，主进程显示 base。它仅在 base 变化时再次询问窗口，因为 Windows、GNOME 和 KDE 每次重新显示通知时都会显示其横幅。主进程从不就敏感通知询问窗口。

## 内置通道

| 通道 | 文件 | 文本 | 行为者 |
| --- | --- | --- | --- |
| `trilium:panel` | `apps/client/src/widgets/notifications/panel_channel.ts` | `session` | `user` |
| `trilium:etapi` | `apps/server/src/etapi/notifications.ts` | `public` | `program` |
| `trilium:desktop` | `apps/desktop/src/services/system_notifications/channel.ts` | `public` | `user` |
| `trilium:desktop-companion` | `apps/client/src/services/desktop_notifications.ts` | `public` | `user` |

`trilium:panel` 是铃铛、面板、卡片、弹出提示和声音。`widgets/react/hooks/notifications.ts` 的钩子读取其 feed，面板的任何文件都不导入 store。

`trilium:etapi` 提供 ETAPI 的列表、其长轮询、标记和关闭。它对提醒的回答调用提醒自身的命令，这些命令命名卡片而非按钮。

`trilium:desktop` 从桌面应用的主进程将警报显示为系统通知，因此即使所有窗口都隐藏时也能工作。它是等级为 100 的后端通道。它声明 `isShown`，并在声音警报开启且应用没有窗口在屏幕上时也声明 `isSounded`。系统通知显示通知的公开文本，即 `readNotificationText()` 对 `public` 范围给出的内容，从不显示其私有文本，因为系统可能在崩溃后将其保留在历史记录中。敏感通知会添加打开 Trilium 的提示。它还显示窗口报告的每个处理器的按钮，以及进度。窗口可以通过渲染钩子[更改其显示的内容](#render-hooks-on-a-system-notification)。

`trilium:desktop-companion` 在桌面应用的每个窗口中运行。它将其窗口的处理器和渲染钩子报告给主进程。它运行主进程传递给它的点击和按钮，绘制主进程请求的图标，并对主进程询问的通知应用渲染钩子。对于系统通知上的按下，主进程显示一个窗口并将按下传递给它。按下随后通过该窗口的宿主运行，如同按下面板中的卡片一样。处理器随后可以请求更多内容，例如提醒请求稍后提醒的时长。当窗口重载或崩溃时，主进程仅在 companion 尚未开始运行该按下时才将其传递给另一个窗口，因此一次按下绝不会运行处理器两次。

## 编写表面

1.  选择驱动该表面的运行时，以及文本范围：`public`，除非表面绘制在窗口内。
2.  在 `connect()` 中，读取 `port.getFeed()`，然后订阅并根据每次变更更新表面。返回取消订阅的函数。
3.  要呈现警报，给通道一个大于 0 的 `alertRank` 并实现 `presentAlert()`：决定、声明，然后显示。读取 `offer.earlier` 以不干扰更早通道所声明的内容。在后端，用 `confirmAlert()` 或 `releaseAlert()` 结束每个 `isShown` 的声明。
4.  按上述含义标记 `seen` 和 `read`，并通过 `port.invoke()` 按下。
5.  在其运行时启动处注册通道。用动态 `import()` 加载只有部分外壳需要的代码，并检查 `pnpm dev:check-startup` 以发现变为急切的模块。

对于测试，真实宿主上的假通道覆盖契约的一个用例：客户端的 `notification_core_channels.spec.ts`，以及 core 中的 `core_channels.spec.ts` 和 `feed_watcher.spec.ts`，它们在服务器和独立运行器下运行。面板的测试用 `apps/client/src/test/fake_notification_host.ts` 模拟宿主。对于 `trilium:desktop`，其模块旁的测试用假的 `Notification` 类模拟 `electron`，该类记录其选项并发出测试请求的事件。commons 中的 `notification_render_fixtures.ts` 的用例覆盖渲染钩子。commons、`trilium:desktop-companion` 和 `trilium:desktop` 的测试读取相同的用例，因此卡片和系统通知显示相同的内容。