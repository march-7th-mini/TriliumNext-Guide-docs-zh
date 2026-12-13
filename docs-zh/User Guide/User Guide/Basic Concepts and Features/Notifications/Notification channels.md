# 通知渠道
通知渠道会将重要通知转发到 Trilium 之外，例如通过电子邮件，或转发到可在手机上显示通知的推送服务。

## 设置电子邮件渠道

电子邮件渠道会通过您电子邮件账户的邮件服务器，将每条通知以纯文本电子邮件的形式发送。请参阅<a class="reference-link" href="Notification%20channels/Email%20channels.md">电子邮件渠道</a>。

## 设置 webhook

webhook 会将每条通知发送到一个网址。许多推送服务都接受 webhook，例如 ntfy 和 Pushover。

1.  转到<a class="reference-link" href="../UI%20Elements/Options.md">选项</a> → _通知_，找到 _渠道_ 卡片。如果您使用同步服务器，请在浏览器中打开服务器上的 Trilium，并在那里设置 webhook：只有服务器会保存 webhook 的地址。
2.  按 <span class="tn-icon bx bx-broadcast"></span> _添加 webhook..._，然后输入 _渠道标题_。
3.  在 _正文模板_ 下，按 _ntfy_、_Pushover_ 或 _Generic JSON_ 从模板开始，或留空以将通知作为 JSON 发送。模板为空时才会显示这些按钮。请参阅下方的 _编写正文模板_。
4.  在 _地址_ 下，输入服务的 _URL_。将访问令牌和其他凭据放在 _请求头_ 或 _密钥值_ 中，绝不要放在模板中：模板会同步到您的所有设备，而地址及其凭据会保留在您输入它们的设备的<a class="reference-link" href="../../Advanced%20Usage/Keyring.md">密钥环</a>中。
5.  按 _保存_。
6.  打开新 webhook 的开关。在对话框中，检查 _宽限时间_ 和 _受保护的笔记_ 设置，然后按 _启用_。
7.  按 <span class="tn-icon bx bx-paper-plane"></span> _发送测试通知_，并确认测试通知已送达。

## 哪些内容会被转发

*   渠道会转发高优先级通知，例如 Trilium 的安全通知。它们还会转发所有<a class="reference-link" href="Reminders.md">提醒</a>，无论其优先级如何。
*   渠道会先等待其宽限时间，默认为 5 分钟。如果您在这段时间内在 Trilium 中看到或阅读了该通知，则不会转发。将宽限时间设置为零可跳过等待，即使对于您已经看到过的通知也是如此。
*   _受保护的笔记_ 决定渠道会收到关于受保护笔记的通知中的哪些内容：_不发送任何内容_（默认）或 _发送公开文本_。受保护的文本和笔记本身永远不会被发送。
*   如果发送失败，Trilium 稍后会重试，渠道会显示最后一次错误。

## 管理渠道

_渠道_ 卡片会显示每个渠道及其状态，以及它已发送、跳过或发送失败的通知数量。

*   要检查渠道是否正常工作，请按 <span class="tn-icon bx bx-paper-plane"></span> _发送测试通知_。
*   要更改渠道的设置、电子邮件渠道的邮件设置，或 webhook 的模板和地址，请按 <span class="tn-icon bx bx-edit"></span> _编辑_。当您替换 webhook 的 URL 或更改其正文模板时，请重新输入 URL 及其凭据，并发送测试。这样可以防止新模板将您的凭据发送到其他地方。
*   要停止渠道，请关闭其开关。
*   要删除电子邮件渠道或 webhook，请按 <span class="tn-icon bx bx-trash"></span> _删除_。要移除脚本渠道，请删除其笔记或其 `#notificationChannel` 标签。

当渠道需要您注意时，Trilium 会发出通知：

*   渠道自行停止转发，例如因为其脚本发生了变化。
*   已启用的电子邮件渠道或 webhook 在负责转发的设备上没有地址，例如在密钥环重置之后。
*   渠道持续失败：登录被拒绝、安全连接失败，或所有尝试在一小时内均失败。
*   已启用的电子邮件渠道或 webhook 的目标已被替换。如果不是您所做的更改，请检查该渠道。

当负责转发的设备的<a class="reference-link" href="../../Advanced%20Usage/Keyring.md">密钥环</a>处于锁定状态时，电子邮件渠道和 webhook 不会发送任何内容，_渠道_ 卡片会显示此状态。它们的通知会等待，直到密钥环解锁。

如果 webhook 提示其正文模板已更改，例如在另一台设备上编辑之后，它不会发送任何内容。请按 _输入凭据..._，并重新输入 URL 及其凭据。

## 恢复或移动之后

在数据库从备份恢复、移动或回滚之后，Trilium 会暂停转发，以免再次发送旧通知。常规转发会等待您在下面最后一步中做出选择，但测试发送仍然有效。要恢复：

1.  检查您的电子邮件渠道和 webhook。恢复会带回备份中保存的地址和邮件设置，而移动到另一台计算机则会将其留下，除非密钥环也一起移动（请参阅<a class="reference-link" href="../../Advanced%20Usage/Keyring.md">密钥环</a>）。如果 webhook 显示 _未设置地址。_，或电子邮件渠道显示 _未设置邮件设置。_，请按 <span class="tn-icon bx bx-edit"></span> _编辑_ 并重新输入它们。
2.  如果渠道显示 _再次启用..._，请按它，检查该渠道并再次启用。在此之前，即使测试成功，该渠道也不会转发任何内容。如果您不再需要它，请改为按 _禁用_。
3.  按 <span class="tn-icon bx bx-paper-plane"></span> _发送测试通知_ 以检查每个电子邮件渠道和 webhook。
4.  在 _渠道_ 卡片中，按 _发送待发内容_ 以转发等待中的通知，或按 _跳过待发内容_ 以丢弃它们。

## 使用脚本作为渠道

脚本渠道是一个 JavaScript 笔记，它以自己特有的方式转发通知。

*   要创建一个脚本渠道，请创建一个类型为 _JavaScript (Trilium 后端)_ 或 _JavaScript (Trilium 前端)_ 的<a class="reference-link" href="../../Note%20Types/Code.md">代码</a>笔记，并向其添加 `#notificationChannel` [标签](../../Advanced%20Usage/Attributes/Labels.md)。
*   要启用它，请打开其开关。对话框会显示该渠道将运行的所有内容，因此您可以在按 _启用_ 之前进行检查。
*   如果脚本或其笔记的标签之后发生变化，渠道会停止并显示 _自启用以来已更改_。按 _检查..._ 查看更改内容并再次启用。
*   后端脚本仅在启用了后端脚本的位置运行（请参阅<a class="reference-link" href="../../Scripting/Security.md">安全</a>）。前端脚本仅在 Trilium 窗口打开时转发。

要编写脚本，请参阅<a class="reference-link" href="../../Scripting/Notifications%20in%20scripts.md">脚本中的通知</a>。

## 编写正文模板

正文模板是 webhook 发送的 JSON。其文本值中的占位符会被通知的字段替换：

| 占位符 | 替换为 |
| --- | --- |
| `{{title}}` | 标题。 |
| `{{description}}` | 描述。 |
| `{{category}}` | 类别：`general`、`reminder` 或 `security`。 |
| `{{attentionLevel}}` | 优先级：`high`，对于提醒则为 `low`、`medium` 或 `high`。 |
| `{{raisedAt}}` | 通知的时间，以 UTC 表示。 |
| `{{noteId}}` | 通知所涉及笔记的 ID。 |
| `{{key}}` | 一个在重试发送时保持不变的 ID，以便接收方可以跳过重复项。 |
| `{{secret.name}}` | 名为 `name` 的密钥值，例如 `{{secret.token}}`。 |

占位符仅在带引号的文本值内有效，在键或数字中无效。

此模板发送到 ntfy。主题是名为 `topic` 的密钥值，URL 是 `https://ntfy.sh/`，或您自己的 ntfy 服务器的地址：

```json
{
    "topic": "{{secret.topic}}",
    "title": "{{title}}",
    "message": "{{description}}",
    "priority": 4
}
```

## 发送到本地网络

默认情况下，webhook 仅通过 HTTPS 发送到公共地址。要发送到您自己网络上的服务，例如 NAS 上的 ntfy 服务器，请在 _本地网络_ 下打开 _专用网络_。_此计算机（回环）_ 允许发送到与 Trilium 同一计算机上的服务。纯 HTTP 仅适用于这些本地地址。

要使所有渠道都无法访问本地网络，请在 `config.ini` 的 `[Notifications]` 部分设置 `allowLocalNetworkWebhooks=false`，或将 `TRILIUM_NOTIFICATIONS_ALLOW_LOCAL_NETWORK_WEBHOOKS` 环境变量设置为 `false`。尽管名称如此，它涵盖 webhook、电子邮件渠道以及脚本中的 `api.secrets.fetch()`（请参阅<a class="reference-link" href="../../Scripting/Secrets%20in%20scripts.md">脚本中的密钥</a>）。此时 _本地网络_ 选项将不再显示。为电子邮件命名且无需登录的中继仍可访问：请参阅<a class="reference-link" href="Notification%20channels/Email%20channels.md">电子邮件渠道</a>。