# 核心通知渠道

核心通知渠道是一种界面，它拥有实例当前的通知，并对这些通知进行操作：它跟踪每一次变更，将通知标记为已查看或已读，关闭通知并运行其按钮。带有面板和弹出提示的铃铛就是一个核心通知渠道，ETAPI 适配器和桌面应用的系统通知也是如此。

## 两种渠道

Trilium 有两种通知渠道，它们回答两个不同的问题：

|  | 普通渠道 | 核心渠道 |
| --- | --- | --- |
| 问题 | 无人查看时通知谁 | 当前有什么，用于展示和响应 |
| 示例 | Webhook、电子邮件渠道、带有 `#notificationChannel` 的代码笔记 | 每个窗口中的 `trilium:panel`、服务器上的 `trilium:etapi`、桌面应用中的 `trilium:desktop` |
| 通知 | `high` 级别的通知以及类别为 `reminder` 的 `persistent` 通知，各一次，最迟在其 `raisedAt` 之后 23 小时 | 整个视图和瞬态通知，伴随每一次变更 |
| 方向 | 单向，发送到 Trilium 外部的接收者 | 双向：它可以标记、关闭和按下 |
| 创建者 | 用户作为同步记录创建，或由脚本创建 | 内置代码在其运行时启动时创建 |
| 文本 | 公开 | 公开，或面板还可获得私有文本 |

普通渠道在用户指南的 _通知渠道_ 页面中描述。关闭的应用仍然由普通渠道处理，因为核心渠道需要运行中的宿主。

## 宿主

每个运行时都有一个宿主，渠道注册到驱动其界面的运行时的宿主上：

| 宿主 | 文件 | 工作方式 | 实例 |
| --- | --- | --- | --- |
| 前端宿主 | `apps/client/src/services/notification_core_channels.ts` | 窗口的 store，`services/notifications.ts` | 每个窗口一个 |
| 后端宿主 | `packages/trilium-core/src/services/notifications/core_channels.ts` | `NotificationService`，通过 feed 监视器（`feed_watcher.ts`） | 每个后端一个 |

`registerCoreChannel(channel)` 立即连接渠道并返回移除它的函数。注册了相同 `id` 的第二个渠道会被拒绝，请求 `session` 文本的后端渠道也会被拒绝。在 core 中，`registerCoreChannel()` 由 `services/notifications/index.ts` 导出。只有内置代码才能注册渠道：脚本和插件都没有相应的 API。

后端的窗口不是该后端的渠道。它们通过 REST 和 WebSocket 保持为其客户端。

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

*   `public` 不包含敏感通知的私有文本，也不包含受保护笔记的标题，即使在受保护会话打开时也是如此。每个后端渠道以及窗口外的每个界面都采用此范围，因为通知中心或锁屏会保留其显示的内容。
*   `session` 仅存在于窗口中。它是面板显示的文本，在窗口拥有私有文本时包含私有文本。

feed、alert 和 `describe()` 都遵循渠道的范围。commons 的 `readNotificationText()` 是两个范围的文本规则。

### 端口

| 成员 | 作用 |
| --- | --- |
| `getFeed()` | 返回宿主当前的 feed。 |
| `subscribe(listener)` | 在宿主每次唤醒时调用监听器。返回取消订阅的函数。 |
| `setState(refs, state)` | 将各代标记为 `seen` 或 `read`。 |
| `dismiss(refs, reason)` | `user` 表示 _移除_，会保留持久通知。`force` 表示 _仍然关闭_。 |
| `markMatching(filter, state, reach?)` | 标记过滤器选中的所有通知。_全部标记为已读_ 传入 `{}`。 |
| `dismissMatching(filter, reach?)` | 关闭过滤器选中的标准通知。_全部清除_ 传入 `{}`。 |
| `getActions(notification)` | 返回通过此宿主按下时可运行的操作。 |
| `invoke(target, action, options?)` | 运行按钮，或对 `null` 运行默认操作。 |

一次调用接受任意数量的 ref，并只读取它们一次。宿主将它们拆分为其传输的批次。

前端端口返回 Promise，并添加 `whenComplete()`、`describe()`、`hasDefaultAction()`、`hasHandler()` 和 `setSilent()`。后端端口是同步的，在调用者的事务中运行，并添加 `getFeed({ nowMs })`、`getView({ nowMs })`、`find(id, { nowMs })` 和 `wakeIfDue({ nowMs, monotonicMs })`。它还有 `confirmAlert(key)` 和 `releaseAlert(key)`，用于[结束声明](#alerts-of-a-backend-channel)。

### feed 及其变更

feed 包含视图（最新的在前）、瞬态通知（最早的在前）、`pendingCount`、`unreadCount`、`progress`、`hasIndeterminateProgress`、`isComplete`、`limits` 和 `isSilent`。它是冻结的，其中的所有内容也是。宿主会保留字段未变更的每个通知的对象，跨重新加载也是如此，因此界面通过引用比较通知。

在每次唤醒时，监听器会收到一个 `NotificationFeedChange`：新的 feed、`cause`（`load`、`live` 或 `failed`）、`isViewWake`、`areHandlersChanged`，以及按 `id` 列出的变更条目：

*   `added`：视图之前未显示的 `id`。
*   `replaced`：`id` 的新一代，带有不同的 `raisedAt`。瞬态通知永远不会被替换。
*   `updated`：同一代但字段不同，例如其文本、图标、进度、操作、状态或私有文本。
*   `removed`：视图不再显示该 `id` 的任何一代。

未发现任何差异的唤醒会给出两个空列表。监听器在订阅时不会被调用，因此它先读取 `getFeed()`。

### 警报

后端决定哪个通知获得警报。它首先将警报提供给自己的渠道，然后连同其渠道声明的内容一起发送到每个窗口。每个宿主按 `alertRank` 从高到低依次向其渠道提供警报，每个渠道一轮。每个渠道获得 `offer.earlier`，即之前渠道所声明的内容。

在窗口中，一轮在以下最先发生者处结束：声明、`presentAlert()` 结束，或一秒。在后端，一轮是同步的：它在声明时结束，或在 `presentAlert()` 返回时结束，不等待其返回的 Promise。轮次结束后，`claim()` 返回 `false`，`offer.signal` 被中止。

*   在任何副作用之前声明：在 `claim()` 返回 `true` 之前不显示或发出任何声音，一旦返回 `false` 则完全不显示任何内容。
*   在窗口中，声明是最终的。声明后失败的显示会被记录，警报不会再次提供。后端渠道则[结束其声明](#alerts-of-a-backend-channel)。
*   显示按照渠道的节奏跟随声明。在显示之前再次从 feed 读取该代，一旦它离开 feed 或不再待处理则不显示任何内容。
*   `isSilent` 和 `isSoundOn` 约束每个渠道：设备静音时不进行任何打断，静音时或声音警报关闭时不发出声音。

面板的等级为 0 且排在最后，因此它代替未声明的渠道。在桌面应用的窗口中，`offer.earlier` 从后端声明的内容开始，因此对于后端渠道显示的警报，面板不显示弹出提示。连接到桌面应用的浏览器运行在另一台设备上，因此它从零开始并显示其弹出提示。

### 后端渠道的警报

后端渠道在其轮次之后显示警报，因此其对 `isShown` 的声明稍后结束，方式有以下三种：

*   `port.confirmAlert(key)` 报告系统已显示该警报。
*   `port.releaseAlert(key)` 交还警报。后端再次将警报发送到窗口，带有 `isReoffer: true` 和 `claimed: { isSounded: true }`，因此其面板显示弹出提示但不响铃。
*   如果在 10 秒内既未调用，声明视为已释放。`offer.settlesAtMs` 是这 10 秒的终点，基于 `performance.now()` 的时钟，渠道在此之后不显示该声明的任何内容。

对于渠道未声明的键，或声明已结束的键，两个调用都返回 `false`。在 `confirmAlert()` 返回 `false` 后，窗口已显示弹出提示，因此渠道关闭其显示的内容。移除渠道会释放其声明。渠道也可以在其轮次中调用它们：后端仅在最后一轮之后才对声明的结束采取行动。

后端渠道声明的提醒仅在声明被确认时才计为已公告。Trilium 关闭期间到期的提醒摘要走相同路径。当后端渠道呈现警报时，即使没有窗口打开，后端也会向其提供摘要。

### 按下

按钮通过其在操作中的位置来标识，即 `{ index, id }`，因为两个操作可以共享一个 ID。通过 ref（`{ id, raisedAt }`）的按下还携带显示该按钮的通知的 `revision`。宿主使用 commons 的 `checkPress()` 对照其 feed 显示的代来检查按下，并以 `ActionOutcome` 回答：`opened`、`handled`、`no-handler`、`not-found`、`stale` 或 `failed`。

宿主运行其自身运行时的处理器。窗口运行其 store 的 `registerActionHandler()` 注册的处理器。后端运行 `packages/trilium-core/src/services/notifications/actions.ts` 中的后端处理器，只有内置代码才能注册。提醒在那里注册 `trilium:reminders`，使用 `services/reminders/answers.ts` 的 `answerPress()`，它与 ETAPI 路由和 AI 工具共享提醒的命令路径。后端没有可打开的内容，因此通过后端端口的点击回答 `no-handler`。按下停留在其宿主的运行时中：桌面应用自行将系统通知上的[按下转发](#the-built-in-channels)到窗口。

## 标记

标记在每个界面上的含义相同，因为它会同步并阻止普通渠道：

*   显示通知不标记任何内容。
*   `seen` 用于用户面前展示过并已放下的通知，例如在视图中显示一秒的卡片，或用户关闭的弹出提示或系统通知。
*   `read` 用于用户打开或回答的通知。默认操作会自行将其标记为已读。

## 内置渠道

| 渠道 | 文件 | 文本 | 操作者 |
| --- | --- | --- | --- |
| `trilium:panel` | `apps/client/src/widgets/notifications/panel_channel.ts` | `session` | `user` |
| `trilium:etapi` | `apps/server/src/etapi/notifications.ts` | `public` | `program` |
| `trilium:desktop` | `apps/desktop/src/services/system_notifications/channel.ts` | `public` | `user` |
| `trilium:desktop-companion` | `apps/client/src/services/desktop_notifications.ts` | `public` | `user` |

`trilium:panel` 是铃铛、面板、卡片、弹出提示和声音。`widgets/react/hooks/notifications.ts` 的钩子读取其 feed，面板的任何文件都不导入 store。

`trilium:etapi` 提供 ETAPI 的列表、其长轮询、标记和关闭。它对提醒的回答调用提醒自身的命令，这些命令命名的是卡片而非按钮。

`trilium:desktop` 从桌面应用的主进程将警报显示为系统通知，因此即使所有窗口都隐藏时也能工作。它是一个等级为 100 的后端渠道。它声明 `isShown`，在声音警报开启且应用没有窗口在屏幕上时也声明 `isSounded`。系统通知显示通知的公开文本，即 `readNotificationText()` 为 `public` 范围给出的内容，绝不显示其私有文本，因为系统可能在崩溃后将其保留在历史记录中。敏感通知会添加打开 Trilium 的提示。它还显示窗口报告的每个处理器的按钮以及进度。

`trilium:desktop-companion` 在桌面应用的每个窗口中运行。它向其窗口的主进程报告处理器，运行主进程传递给它的点击和按钮，并绘制主进程请求的图标。对于系统通知上的按下，主进程显示一个窗口并将按下传递给它。然后按下通过该窗口的宿主运行，如同按下面板中的卡片一样。处理器随后可以请求更多信息，例如提醒请求稍后提醒的时长。当窗口重新加载或崩溃时，主进程仅在 companion 尚未开始运行按下时才将按下传递给另一个窗口，因此一次按下永远不会运行处理器两次。

## 编写界面

1.  选择驱动界面的运行时，以及文本范围：`public`，除非界面绘制在窗口内部。
2.  在 `connect()` 中，读取 `port.getFeed()`，然后订阅并根据每次变更更新界面。返回取消订阅的函数。
3.  要呈现警报，为渠道设置大于 0 的 `alertRank` 并实现 `presentAlert()`：决定、声明、然后显示。读取 `offer.earlier` 以不干扰之前渠道声明的内容。在后端，用 `confirmAlert()` 或 `releaseAlert()` 结束每个 `isShown` 声明。
4.  按上述含义标记 `seen` 和 `read`，并通过 `port.invoke()` 按下。
5.  在其运行时启动的地方注册渠道。使用动态 `import()` 加载仅某些外壳需要的代码，并检查 `pnpm dev:check-startup` 以发现变为急切的模块。

对于测试，真实宿主上的假渠道覆盖契约的一个用例：客户端的 `notification_core_channels.spec.ts`，以及 core 中的 `core_channels.spec.ts` 和 `feed_watcher.spec.ts`，它们在服务器和独立运行器下运行。面板的测试使用 `apps/client/src/test/fake_notification_host.ts` 模拟宿主。对于 `trilium:desktop`，其模块旁边的测试使用假的 `Notification` 类模拟 `electron`，该类记录其选项并发出测试请求的事件。