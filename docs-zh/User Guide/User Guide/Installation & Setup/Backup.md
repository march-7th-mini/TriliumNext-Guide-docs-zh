# 备份
Trilium 支持简单的备份方案，它会在以下事件发生时保存<a class="reference-link" href="../Advanced%20Usage/Database.md">数据库</a>的副本：

*   每天一次
*   每周一次
*   每月一次
*   在数据库迁移到新版本之前

因此，你总共最多会有 4 个来自不同时间点的备份，这应该能保护你免受各种问题的影响。这些备份默认存储在 [数据目录](Data%20directory.md) 中的 `backup` 目录下。

这只是一个非常基础的备份方案，我们鼓励你添加一些更好的备份方案——例如将<a class="reference-link" href="../Advanced%20Usage/Database.md">数据库</a>备份到云端/不同的计算机等。

请注意，<a class="reference-link" href="Synchronization.md">同步</a> 本身也提供了一些备份能力，因为它会将数据分发到其他计算机。

## 创建备份

=== "<span class="tn-icon bx bx-desktop"></span> 在桌面应用和 Web 客户端上"

    1.  转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _备份_，然后按下 _立即备份_ 按钮。
    2.  备份创建过程可能需要一些时间，尤其是对于较大的数据库。备份完成后会通过通知告知你。
    3.  备份将以 `backup-now` 的名称保存在 _现有备份_ 列表中，你可以在那里下载它。

=== "<span class="tn-icon bx bx-globe"></span> 在独立客户端上"

    1.  转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _备份_，然后按下 _下载备份_ 按钮。
    2.  系统会提示你重启应用。确认后，应用将自动重启。
    3.  设置 _备份名称_ 或 _密码_（两者均可选），然后按下 _继续_。
    4.  按下 _生成并下载_ 按钮，等待下载完成。
    5.  确认下载已保存到你的设备后，按下 _完成_ 以结束操作

## 下载备份

*   **桌面和 Web 客户端**：要下载现有备份，请导航到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _备份_ → _现有备份_，然后选择 _下载_（<span class="tn-icon bx bx-download"></span>）。
*   **独立客户端**：此版本不支持自动备份。你可以通过转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _备份_ → _下载备份_ 来手动创建并下载备份。

当服务器使用在较早版本中设置的第二因素时，下载备份会要求你输入密码和一次性密码。请参阅<a class="reference-link" href="Server%20Installation/Multi-factor%20authentication%20with%20TOTP.md">使用 TOTP 的多因素身份验证</a>中的 _升级之后_ 部分。

## 恢复备份

*   **对于新的 Trilium 实例**：在设置新的 Trilium 实例时，使用设置菜单中的 _从备份恢复_ 选项来引导你恢复现有备份。
*   **对于现有的 Trilium 实例**：要恢复备份并替换当前数据库，请转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _备份_，然后点击 _恢复备份_。系统会提示你重启应用以开始恢复过程。重启后，你可以选择在覆盖现有数据库之前先对其进行备份。注意：对于 Web 客户端，请使用重新开始功能（<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _数据库_ → _重新开始_（<span class="tn-icon bx bx-reset"></span>））切换到设置界面并恢复备份。

接下来，从你的设备中选择备份文件（.db 或 .tnbackup）。Web 客户端针对处理大型备份进行了优化，并且对不稳定的网络状况具有韧性，与桌面应用类似。

如果你的数据库已加密，系统会提示你输入用于加密备份文件的密码。没有正确的密码，解密和恢复将无法进行。

恢复备份可能需要一些时间，具体取决于其大小。完成后，Trilium 将打开刚刚恢复的数据库。

### 恢复备份的替代方法

假设你想恢复每周备份（仅支持 .db 格式，此方法不支持 .tnbackup 文件），操作方法如下：

*   找到 Trilium 使用的[数据目录](Data%20directory.md)——简单的方法是打开左上角"菜单"中的"关于 Trilium Notes"（<span class="tn-icon bx bx-info-circle"></span>），查看"数据目录"
    *   下文我将用 `~/trilium-data` 指代数据目录
*   找到 `~/trilium-data/backup/backup-weekly.db`——这就是<a class="reference-link" href="../Advanced%20Usage/Database.md">数据库</a>备份。
*   此时停止/终止 Trilium
*   删除 `~/trilium-data/document.db`、`~/trilium-data/document.db-wal` 和 `~/trilium-data/document.db-shm`（后两个文件是自动生成的）
*   将此 `~/trilium-data/backup/backup-weekly.db` 复制并重命名为 `~/trilium-data/document.db`
*   确保该文件可写，例如使用 `chmod 600 document.db`
*   再次启动 Trilium

> [!WARNING]
> 如果你已配置同步，那么你需要在同步集群的所有成员上执行此操作，否则较旧版本（已恢复的备份）的文档将被检测到并同步到较新版本。

## 在 Trilium 中更改备份位置（仅桌面版）

从 0.105 版本开始，Trilium 桌面客户端允许用户更改存储备份的目录。按照以下步骤指定自定义备份目录：

1.  导航到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _备份_ → _备份位置_。
2.  点击 _选择位置_ 按钮。
3.  选择文件系统上的任何可写目录。根据你的操作系统，这可能包括网络共享。

设置自定义目录后，所有手动和自动备份都将保存在那里。如果所选目录变得不可用，备份可能会失败或回退到默认位置。

> [!TIP]
> 在使用不安全的备份位置时，为了更好的隐私保护，你可以启用备份加密，这样在没有正确密码的情况下备份文件将无法读取。

## 备份加密

Trilium 可以保护数据库备份的全部内容，确保除非提供正确的密码，否则无法读取。这对于将备份存储在不安全的位置（如网络共享、未加密的外部驱动器或云服务）特别有用。

加密的数据库备份使用 Trilium 备份容器（.tnbackup）格式，该格式依赖于 AES-256-GCM。这种认证加密模式会打乱数据并生成一个标签以确认数据未被篡改。密码本身并不直接用作密钥；它通过 scrypt 进行处理，这是一种设计为缓慢且内存密集型的密钥派生函数，使得即使使用强大的硬件也难以进行暴力密码猜测。每个备份还会获得一个随机的 16 字节盐值，确保相同的密码永远不会产生相同的加密密钥两次。此外，关键元数据（如块顺序、长度和头部标志）通过"附加认证数据"以密码学方式绑定到加密中，防止诸如重排、截断或拼接等未被检测到的篡改。

### 启用备份加密

要在桌面应用中为自动备份启用加密：

1.  转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _备份_ → _备份选项_。
2.  点击 _开启加密_ 并设置密码。

启用加密后，所有新创建的备份（自动和手动）都将使用指定的密码加密。在启用加密之前创建的备份将保持未加密状态。

你可以随时使用 _更改密码_ 按钮更改密码。新密码将应用于更改后创建的备份。

要禁用加密，请取消勾选<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _备份_ → _启用加密_。这将忘记密码。

恢复加密备份会使打开它的密码成为备份密码。恢复未加密的备份会保留已存储的密码，因此后续备份仍将加密。

> [!NOTE]
> 在某些系统上，可能没有可供 Trilium 安全存储加密密码的密钥环。在这种情况下，加密选项将被禁用。

## 备份压缩

数据库备份可以选择压缩以最小化存储占用。此方法主要在数据库主要由文本内容组成时有效。然而，媒体文件（图像、视频、音频）以及 PDF、ODF 和 DOCX 文件在其原始格式中已经压缩，不会从进一步压缩中受益。

压缩备份使用 Trilium 备份容器（.tnbackup）存储，采用 RFC 1952 GZIP 压缩。

> [!WARNING]
> **注意：** 压缩会增加创建和恢复备份所需的时间。它还可能导致自动备份期间 CPU 使用率升高，在电池供电的设备上可能更快耗尽电池。仅在必要时启用此选项。

### 启用备份压缩（仅桌面版）

要为新的自动和手动备份启用压缩，请导航到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _备份_ → _备份选项_，并将 _启用压缩_ 切换为开启。

## 禁用备份

虽然不推荐，但可以在[数据目录](Data%20directory.md)中的 `config.ini` 中禁用备份：

```
[General]
... some other configs
# set to true to disable backups (e.g. because of limited space on server)
noBackup=true
```

你也可以查看[配置](../Advanced%20Usage/Configuration%20\(config.ini%20or%20environment%20variables\).md)文件，以将所有 `config.ini` 值作为环境变量提供。

参见[示例配置](https://github.com/TriliumNext/Trilium/blob/master/config-sample.ini)。