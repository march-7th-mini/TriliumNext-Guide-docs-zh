# 密钥环

密钥环存储电子邮件渠道、Webhook 和后端脚本的密码与访问令牌。每台服务器和每个桌面应用都有各自的密钥环。其中的机密永远不会同步到其他设备。

要查看密钥环，请前往 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _高级_。_密钥环_ 卡片显示其状态以及其中保存的机密数量。_脚本的机密_ 卡片列出使用机密的脚本；请参阅 <a class="reference-link" href="../Scripting/Secrets%20in%20scripts.md">脚本中的机密</a>。

独立应用和移动应用没有密钥环。

## 机密的保存方式

*   机密以加密形式存储在数据库中。
*   用于打开机密的密钥位于 <a class="reference-link" href="../Installation%20%26%20Setup/Data%20directory.md">数据目录</a> 中的 `keyring.json` 里。
*   数据库的备份或副本仅以加密形式保存机密。

请妥善保管 `keyring.json`。没有它，机密将无法打开。

> [!WARNING]
> 在纯 HTTP 下，你输入的内容会以未加密的方式通过网络传输，包括机密。Trilium 会在此类字段旁显示提示。为避免此问题，请设置 <a class="reference-link" href="../Installation%20%26%20Setup/Server%20Installation/HTTPS%20(TLS).md">HTTPS (TLS)</a>。

## 保护密钥

_密钥环_ 卡片的 _密钥_ 行显示密钥的保护方式：

*   _密钥文件_：没有任何保护。任何能读取数据目录的人都能打开你的机密。
*   _密码_：由密码保护密钥。
*   _操作系统密钥环_：由操作系统的密钥环保护密钥。

在桌面上，操作系统的密钥环保护密钥。无需任何设置。如果操作系统没有密钥环（例如没有 GNOME Keyring 或 KWallet 的 Linux），Trilium 会将密钥以未保护的形式保存在 `keyring.json` 中。此时你可以像在服务器上一样用密码保护它。

在服务器上，密钥默认没有保护，该行显示 _密钥文件_。要用密码保护密钥：

1.  选择一个至少 8 个字符的密码。
2.  将其放入 `TRILIUM_KEYRING_PASSWORD` 环境变量。或将其放入一个文件，并将 `TRILIUM_KEYRING_PASSWORD_FILE` 设置为该文件的路径。
3.  重启 Trilium。此后，密码将保护密钥。

Trilium 每次启动都需要该密码。没有它，密钥环将保持锁定。

> [!TIP]
> 将密码文件保存在数据目录之外。这样，数据目录的副本就不会同时包含两者。

### 使用 Docker

在 `docker-compose.yml` 中，将密码作为 secret 传入。将密码放入 `keyring_password.txt`，与 `docker-compose.yml` 放在一起：

```yaml
services:
  trilium:
    environment:
      - TRILIUM_KEYRING_PASSWORD_FILE=/run/secrets/keyring_password
    secrets:
      - keyring_password

secrets:
  keyring_password:
    file: ./keyring_password.txt
```

### 使用 systemd

将密码作为服务的凭据加载：

```toml
[Service]
LoadCredential=keyring_password:/etc/trilium/keyring_password
Environment=TRILIUM_KEYRING_PASSWORD_FILE=%d/keyring_password
```

### 更改密码

启动一次 Trilium，在 `TRILIUM_KEYRING_PASSWORD` 中设置新密码，在 `TRILIUM_KEYRING_PASSWORD_PREVIOUS` 中设置旧密码。该次启动后，移除旧密码。

### 环境变量

Trilium 仅从环境读取这些变量，不读取 `config.ini`。

| 变量 | 作用 |
| --- | --- |
| `TRILIUM_KEYRING_PASSWORD` | 保护密钥的密码。至少 8 个字符。 |
| `TRILIUM_KEYRING_PASSWORD_FILE` | 保存密码的文件。用它代替 `TRILIUM_KEYRING_PASSWORD`，不要同时使用两者。 |
| `TRILIUM_KEYRING_PASSWORD_PREVIOUS` | 旧密码，用于更改后的一次启动。`TRILIUM_KEYRING_PASSWORD_PREVIOUS_FILE` 从文件中读取它。 |
| `TRILIUM_KEYRING_PROTECTOR` | `file`、`password` 或 `os`，用于选择密钥的保护方式。要停止使用密码，请在密码仍设置的情况下以 `file` 启动一次。 |
| `TRILIUM_KEYRING_CONFIRMATION` | 服务器确认批准和重置的方式：`console`（默认）或 `page`。见下文。 |

## 确认批准和重置

批准脚本和重置密钥环需要在设备本身上进行确认。这样，脚本或网页就无法自行执行这些操作。你有 5 分钟时间进行确认。

*   **在桌面上**，窗口会显示你要确认的内容，并弹出对话框要求你确认。按 _批准_ 或 _重置_。如果你并未发起此操作，请按 _取消_。
*   **在服务器上**，Trilium 会在其控制台中打印一个代码。它还会将你要确认的内容写入数据目录中的一个文件。读取该文件，然后在对话框中输入代码并按 _确认_。

服务器控制台如下所示：

```
Keyring: a change waits for confirmation.
  Change:  approve the code of script:pBSaiS1dhWJr
  Review:  keyring-confirm-W5AQ7KXN3B2M.txt
  Code:    9TQH4MZ2XC
```

使用 [Docker](../Installation%20%26%20Setup/Server%20Installation/1.%20Installing%20the%20server/Using%20Docker.md) 时，运行 `docker compose logs trilium` 查看控制台。该文件位于 `trilium-data` 文件夹中。

### 在页面中确认

如果你无法读取服务器控制台，请以 `TRILIUM_KEYRING_CONFIRMATION=page` 启动服务器。此时对话框会要求输入你的 Trilium 密码，如果你使用了[第二因素](../Installation%20%26%20Setup/Server%20Installation/Multi-factor%20authentication%20with%20TOTP.md)，还会要求输入其代码。

> [!WARNING]
> 使用 `page` 时，页面中的脚本以及知道你的密码的同步对等方也能进行确认。在能读取控制台时，请优先使用控制台中的代码。

## 密钥环锁定时

锁定的密钥环无法使用。需要机密的电子邮件渠道、Webhook 和脚本将停止工作，Trilium 会显示通知。渠道的通知会等待密钥环解锁。

_密钥环_ 卡片会说明锁定原因，例如缺少密码或缺少 `keyring.json`。修复原因并重启 Trilium。如果密钥或其密码永久丢失，请重置密钥环。

## 重置密钥环

重置会移除此设备上的所有机密、所有批准以及密钥。当 `keyring.json` 或其密码丢失时使用此操作。

1.  在 _密钥环_ 卡片中，按 _重置..._ 并确认。
2.  对于每个 Webhook，重新输入其 URL、标头和机密值。请参阅 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notifications/Notification%20channels.md">通知渠道</a>。
3.  对于每个电子邮件渠道，重新输入其邮件设置，并重新登录 OAuth 2.0。请参阅 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notifications/Notification%20channels/Email%20channels.md">电子邮件渠道</a>。
4.  重新设置脚本的机密。请参阅 <a class="reference-link" href="../Scripting/Secrets%20in%20scripts.md">脚本中的机密</a>。
5.  在此设备上重新审查并批准每个脚本。

## 备份和迁移到另一台计算机

*   恢复的备份会带回其中保存的机密，仍处于加密状态。要打开它们，Trilium 需要匹配的 `keyring.json`，如果你设置了密码，还需要该密码。请将 `keyring.json` 的副本与备份分开保存。
*   恢复后，每个脚本都需要重新批准。
*   要连同机密一起迁移 Trilium，请将 `keyring.json` 与数据库一起复制。如果你使用了密码，请在新计算机上设置相同的密码。

由操作系统保护的密钥只能在其自己的计算机上打开。要迁移它：

1.  在旧计算机上，以设置了 `TRILIUM_KEYRING_PASSWORD` 的方式启动一次 Trilium，例如从终端启动。
2.  检查 _密钥环_ 卡片的 _密钥_ 行是否显示 _密码_。
3.  将 `keyring.json` 和数据库复制到新计算机。
4.  在新计算机上，以相同的 `TRILIUM_KEYRING_PASSWORD` 和 `TRILIUM_KEYRING_PROTECTOR=os` 启动一次 Trilium。操作系统随后会再次保护密钥。此后，Trilium 不再需要这两个变量。

如果旧计算机已无法打开密钥，请在新计算机上重置密钥环并重新输入机密。

## 另请参阅

*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notifications/Notification%20channels.md">通知渠道</a>
*   <a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notifications/Notification%20channels/Email%20channels.md">电子邮件渠道</a>
*   <a class="reference-link" href="../Scripting/Secrets%20in%20scripts.md">脚本中的机密</a>