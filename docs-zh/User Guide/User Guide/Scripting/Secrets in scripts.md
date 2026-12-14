# 脚本中的密钥

后端脚本可以使用 `api.secrets` 将密码和访问令牌保存在<a class="reference-link" href="../Advanced%20Usage/Keyring.md">密钥环</a>中。只有在设备上批准其代码后，脚本才能读取这些密钥。

## 在脚本中使用密钥

后端脚本必须先启用；请参阅<a class="reference-link" href="Security.md">安全性</a>。

1.  创建一个类型为 _JavaScript (Trilium backend)_ 的<a class="reference-link" href="../Note%20Types/Code.md">代码</a>笔记。
2.  为笔记添加 `#secret=apiToken` [标签](../Advanced%20Usage/Attributes/Labels.md)。该标签指定了脚本所使用的密钥名称。
3.  将以下代码粘贴到笔记中。后端脚本只能在 `async` 函数内部使用 `await`。最后一行会在日志中显示其错误。

    ```javascript
    (async () => {
        api.log(await api.secrets.has("apiToken"));
    })().catch((error) => api.log(error.message));
    ```
4.  转到<a class="reference-link" href="../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → _高级_。在 _脚本密钥_ 卡片中，按 `apiToken` 旁边的 <span class="tn-icon bx bx-edit"></span> _设置..._。输入值并按 _保存_。Trilium 之后不会再显示它。
5.  按 <span class="tn-icon bx bx-show"></span> _审查_ 来阅读代码。然后按 _批准..._ 并确认。有关如何确认，请参阅<a class="reference-link" href="../Advanced%20Usage/Keyring.md">密钥环</a>。
6.  回到笔记中，按 <span class="tn-icon bx bx-play"></span> _执行脚本_ 按钮。编辑器下方的日志会显示 `true`。如果脚本失败并显示 `not-approved`，请按照第 5 步进行批准。

现在脚本可以在请求中使用该密钥了。将代码替换为下面的代码，并将 URL 替换为你的服务地址。更改后的代码需要重新批准，如第 5 步所述。

```javascript
(async () => {
    const token = await api.secrets.get("apiToken");
    if (token === null) {
        throw new Error("Set the apiToken secret in Options → Advanced.");
    }

    const response = await fetch("https://api.example.com/v1/items", {
        headers: { Authorization: `Bearer ${token}` }
    });
    api.log(response.status);
})().catch((error) => api.log(error.message));
```

`api.secrets` 还具有 `has()`、`getNames()`、`set()` 和 `delete()`。请参阅<a class="reference-link" href="Script%20API/Backend%20API.md">后端 API</a>。

## 批准

*   一次批准涵盖脚本的代码以及每个笔记的属性。
*   对脚本进行任何更改后，都需要重新批准。在此之前，每次调用 `api.secrets` 都会失败并显示 `not-approved`，并且 Trilium 会显示通知。
*   脚本旁边的徽章会显示 _已批准_、_等待批准_ 或 _自批准后已更改_。
*   要撤回批准，请按 <span class="tn-icon bx bx-shield-x"></span> _撤回_。
*   密钥和批准属于单个设备。在服务器和桌面上运行的脚本需要在每个设备上分别设置其密钥和批准。
*   带有[受保护笔记](../Basic%20Concepts%20and%20Features/Notes/Protected%20Notes.md)的脚本只能在受保护会话打开时被批准。在服务器上，这仅在 `TRILIUM_KEYRING_CONFIRMATION=page` 时有效。

## 将密钥发送到单个服务

密钥可以绑定到单个服务。然后 `api.secrets.fetch()` 会在请求中携带该密钥发送到该服务，因此你的脚本无需读取密钥。

1.  在密钥的对话框中，开启 _使用 api.secrets.fetch() 发送_。
2.  输入服务的 _源_，例如 `https://api.example.com`。
3.  选择密钥的放置位置：请求头（默认为 `Authorization`，带有 `Bearer` 前缀），或查询参数。
4.  可选地，将其限制到某个 _路径前缀_ 和某些 _方法_。

然后像这样发送请求：

```javascript
(async () => {
    const response = await api.secrets.fetch("apiToken", {
        path: "/v1/items",
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ title: "Sent from Trilium" })
    });
    api.log(response.status, response.body);
})().catch((error) => api.log(error.message));
```

*   `fetch()` 会拒绝发往其他源、超出路径前缀或使用其他方法的请求。它不会跟随重定向。
*   这些限制仅适用于 `fetch()`。已批准的代码仍然可以通过 `api.secrets.get()` 读取密钥。
*   要更改目标，请按 <span class="tn-icon bx bx-edit"></span> _替换..._ 并重新输入值。

## 限制

*   只有后端脚本可以使用 `api.secrets`。前端脚本通过 `api.runOnBackend()` 运行的代码也不能使用它。
*   一个密钥最多可容纳 64 KiB，一个脚本最多可使用 50 个密钥。
*   `fetch()` 每分钟最多发送 60 个请求，每个请求最多等待 30 秒。
*   已批准的脚本可以对其读取的值执行任何操作，例如将其记录到日志中。请仅批准你信任的代码。
*   批准可以阻止已更改的脚本读取你的密钥。但它无法阻止恶意的后端代码，因为后者可以访问 Trilium 所能访问的一切。