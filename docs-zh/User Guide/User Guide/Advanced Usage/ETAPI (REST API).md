# ETAPI (REST API)
> [!TIP]
> 如需快速入门，请参阅 <a class="reference-link" href="ETAPI%20(REST%20API)/API%20Reference.md">API 参考</a>。

ETAPI 是 Trilium 的公共/外部 REST API。自 Trilium v0.50 起可用。

## API 客户端

作为直接调用 API 的替代方案，有一些客户端库可以简化这一过程

*   [trilium-py](https://github.com/Nriver/trilium-py)，你可以使用 Python 与 Trilium 通信。

## 获取令牌

所有 REST API 操作都必须使用令牌进行身份验证。你可以从 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _ETAPI_ 获取此令牌，也可以通过 `/auth/login` REST 调用以编程方式获取（参见[规范](https://github.com/TriliumNext/Trilium/blob/main/apps/server/src/assets/etapi.openapi.yaml)）。启用[多因素身份验证](../Installation%20%26%20Setup/Server%20Installation/Multi-factor%20authentication%20with%20TOTP.md)后，`/auth/login` 还需要在 `totpToken` 中提供一次性密码或恢复代码。

令牌会一直有效，直到在 <a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _ETAPI_ 中删除它，或通过 `/auth/logout` 注销。更改密码不会撤销令牌（包括通过 `/auth/login` 获取的令牌），因此脚本在密码更改后仍可继续工作。

## 身份验证

### 通过 `Authorization` 请求头

```
GET https://myserver.com/etapi/app-info
Authorization: ETAPITOKEN
```

其中 `ETAPITOKEN` 是上一步获取的令牌。

为了兼容各种工具，也可以使用 `Bearer ETAPITOKEN` 格式指定 `Authorization` 请求头的值（自 0.93.0 起）。

### 基本身份验证

自 v0.56 起，你也可以使用基本身份验证格式：

```
GET https://myserver.com/etapi/app-info
Authorization: Basic BATOKEN
```

*   其中 `BATOKEN = BASE64(username + ':' + password)` —— 这是标准的 Basic Auth 序列化
*   其中 `username` 为 "etapi"
*   而 `password` 是上述生成的 ETAPI 令牌。

基本身份验证旨在与仅支持基本身份验证的工具配合使用。

## 使用 Bash 脚本进行交互

可以编写简单的 Bash 脚本与 Trilium 交互。例如，以下是如何获取笔记的 HTML 内容：

```
#!/usr/bin/env bash

# Configuration
TOKEN=z1vA4fkGxjOR_ZXLrZeqHEFOv65yV3882iFCRtNIK9k9iWrHliITNSLQ=
SERVER=http://localhost:8080

# Download a note by ID
NOTE_ID="i6ra4ZshJhgN"
curl "$SERVER/etapi/notes/$NOTE_ID/content" -H "Authorization: $TOKEN" 
```

请确保替换以下值：

*   `TOKEN` 替换为你的 ETAPI 令牌。
*   `SERVER` 替换为正确的协议、主机名和端口，指向你的 Trilium 实例。
*   `NOTE_ID` 替换为要下载的现有笔记 ID。

另一个示例，要获取笔记的 .zip 导出并将其放入名为 `out` 的目录，只需将脚本中的最后一条语句替换为：

```
curl -H "Authorization: $TOKEN" \
	-X GET "$SERVER/etapi/notes/$NOTE_ID/export" \
    --output "out/$NOTE_ID.zip"
```

## 上传二进制内容

JSON 请求体只能携带文本，因此 `POST /etapi/attachments` 的 `content` 字段会原样存储它接收到的字符串。要上传图片、PDF 或任何其他二进制文件，请将原始字节以 `application/octet-stream` 内容类型发送到内容端点。笔记的内容（`PUT /etapi/notes/{noteId}/content`）也是如此。

要将文件附加到笔记，请先创建不带内容的附件，然后将文件上传到该附件：

```
ATTACHMENT_ID=$(curl -s -X POST "$SERVER/etapi/attachments" \
    -H "Authorization: $TOKEN" \
    -H "Content-Type: application/json" \
    -d "{\"ownerId\": \"$NOTE_ID\", \"role\": \"file\", \"mime\": \"application/pdf\", \"title\": \"report.pdf\", \"position\": 10}" \
    | jq -r .attachmentId)

curl -X PUT "$SERVER/etapi/attachments/$ATTACHMENT_ID/content" \
    -H "Authorization: $TOKEN" \
    -H "Content-Type: application/octet-stream" \
    --data-binary @report.pdf
```

请使用 `--data-binary` 而不是 `-d`，后者会去除文件中的换行符。对于图片，请将 `role` 设置为 `image`，并将 `mime` 设置为图片的类型，例如 `image/png`。

## 通知

使用 ETAPI，程序可以发出、读取和删除通知。它们还可以显示任务的进度，并等待新通知到达。有关更多信息，请参阅 <a class="reference-link" href="ETAPI%20(REST%20API)/Notifications%20through%20ETAPI.md">通过 ETAPI 发送通知</a>。