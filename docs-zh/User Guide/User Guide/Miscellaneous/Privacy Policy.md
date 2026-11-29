# 隐私政策
本政策涵盖桌面端、服务器端、Web（独立）版和 Android 端的 Trilium Notes，以及 Trilium Web Clipper 和 Android 端的 Trilium Sender。

## 摘要

Trilium 不会从你的安装中收集任何数据。没有分析、没有遥测、没有崩溃报告，也没有广告。Trilium 项目不运行任何接收你的笔记或使用情况的服务。你的笔记保留在你安装 Trilium 的设备和服务器上，并且仅在你自行设置的实例之间传输（例如同步服务器）。

## Trilium Notes

### 你的数据存储在哪里

*   在桌面端和服务器端，笔记存储在安装数据目录中的数据库文件里。
*   在 Web（独立）版和 Android 应用中，笔记存储在设备上浏览器或应用的私有存储中。

项目没有此数据的副本，也无法访问它。

### 自动网络活动

*   桌面端和服务器端版本会定期向 GitHub（[https://api.github.com/repos/TriliumNext/Trilium/releases/latest](https://api.github.com/repos/TriliumNext/Trilium/releases/latest)）询问是否有新的稳定版本发布。这仅进行检查；不会下载或安装任何内容。你可以在 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _其他_ 中将其关闭。Web 版和 Android 应用不会检查更新。
*   桌面端版本会根据其设置中所选的语言按需下载拼写检查词典。

### 你发起的网络活动

某些功能仅在您使用时才会联系其他服务：

*   **同步**会将你的笔记发送到你配置的同步服务器。连接使用你自己的服务器；项目不参与其中。
*   **AI 功能**会将你与其分享的提示和笔记内容发送到你配置的 AI 提供商，并受该提供商隐私政策的约束。在你设置提供商之前，这些功能处于关闭状态。
*   **地理地图**从配置的瓦片提供商（默认为 OpenStreetMap 或 VersaTiles）加载地图瓦片。与任何地图一样，这些请求会暴露你正在查看的区域。
*   **Web 视图笔记、嵌入的图片和链接**会从你放入笔记中的地址加载内容。

### Android 权限

Android 应用请求：

*   **互联网**，用于同步及上述功能。
*   **位置**（大致和精确），仅当你在地理地图上按下定位按钮时。你的位置用于在设备上将地图居中，不会被存储或发送给项目。拒绝该权限只会禁用该按钮。

### Google Play

当你从 Google Play 安装 Android 应用时，Google 会处理下载，并可能根据 [Google 的隐私政策](https://policies.google.com/privacy) 收集数据。项目仅收到 Google Play Console 提供给每位开发者的汇总统计数据（例如安装次数）。

## Trilium Web Clipper

Trilium Web Clipper 不会收集或发送任何数据，即没有分析、没有遥测等。它仅将你剪藏的页面和所选内容发送到你连接的 Trilium 实例。

## Trilium Sender for Android

Trilium Sender for Android 不会收集或发送任何数据，即没有分析、没有遥测等。它仅将你与其分享的内容发送到你连接的 Trilium 实例。

## 联系方式

有关本政策的问题可以在 [GitHub](https://github.com/TriliumNext/Trilium/issues) 上提出。