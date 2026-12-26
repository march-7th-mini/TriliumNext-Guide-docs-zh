# 导出静态 HTML 用于网页发布

如<a class="reference-link" href="../Sharing.md">共享</a>中所述，Trilium 可以作为公共服务器运行，其中共享的笔记以只读模式显示。虽然这在大多数情况下可以正常工作，但通常并不适用于高流量网站，而且由于它运行在 Node.js 服务器上，可能会被利用。

另一种选择是生成静态 HTML 文件（就像其他静态站点生成器如 [MkDocs](https://www.mkdocs.org/) 一样）。由于普通的 HTML ZIP 导出不包含任何样式或附加功能，Trilium 提供了一种方式，将<a class="reference-link" href="../Sharing.md">共享</a>功能相同的布局和样式导出为静态 HTML 文件。

除了增强的安全性之外，这些 HTML 文件也很容易部署到“无服务器”部署环境（如 GitHub Pages 或 CloudFlare Pages）上，并且非常易于缓存。

> [!TIP]
> Trilium 的文档（位于 [docs.triliumnotes.org](https://docs.triliumnotes.org/)）就是使用此静态 HTML 文件导出功能构建的，然后自动部署到 CloudFlare Pages。
> 
> 该过程通过导入 Markdown 文档并通过脚本导出为静态网页格式来实现[自动化](https://github.com/TriliumNext/Trilium/blob/main/apps/edit-docs/src/build-docs.ts)。

## 与普通共享的区别

除了普通的<a class="reference-link" href="../Sharing.md">共享</a>之外，导出为静态 HTML 文件还有一些细微的差异：

*   URL 结构不同。普通共享的 URL 类似于 `example.com/share/noteid`，而静态导出的笔记遵循层级结构，例如 `docs.triliumnotes.org/user-guide/concepts/navigation/tree-concepts`。
*   `favicon.ico` 不会自动处理，需要在生成导出后在服务器上手动添加。
*   笔记的“最后更新”时间不可用。
*   搜索功能略有不同，因为普通搜索需要活动的 API 才能工作。在静态导出中，搜索仍然可用，但使用不同的机制，因此结果可能有所不同。
*   导出的页面不会要求输入 `#shareCredentials` 的用户名和密码。如果页面嵌入了带有凭据且位于导出范围之外的笔记，则会用一条消息替换该笔记的内容，除非导出的笔记具有相同的凭据。

## 与普通 .zip 导出的区别

*   文件/URL 的名称会优先使用 `shareAlias`，以实现简洁的 URL。
*   导出需要一个可用的 Web 服务器，因为由于使用了模块脚本，如果通过 Web 浏览器在本地访问，页面将无法正确渲染。
*   目录结构也略有不同：
    *   普通的 HTML 导出会生成一个索引文件和一个单独的目录。
    *   而静态导出时，顶层根级别成为索引文件，子目录则直接位于根目录下。
    *   这使得可以轻松发布到网站，而不必强制除根笔记之外的所有内容都放在子目录中。

## 本地测试

如前所述，导出的静态页面需要一个网站才能正常运行。为了在本地测试，需要使用 Web 服务器。

一个例子是使用基于 Node.js 的 [`http-server`](https://www.npmjs.com/package/http-server)，可以通过以下方式安装：

```
npm i -g http-server
```

安装完成后，只需：

1.  解压导出的 .zip 文件。
2.  在解压后的目录中运行 `http-server`。
3.  访问指示的地址（例如 [http://localhost:8080](http://localhost:8080)）。

## 自动化

要自动化导出（例如在计划任务中），请使用 <a class="reference-link" href="../ETAPI%20(REST%20API).md">ETAPI (REST API)</a>：导出端点使用 `format=share` 生成静态布局。

```sh
curl -H "Authorization: $ETAPI_TOKEN" -o export.zip "http://localhost:8080/etapi/notes/<noteId>/export?format=share"
```

该归档文件的结构与从 UI 导出的结构相同，因此可以用相同的方式解压和部署。如果子树包含受保护的笔记，ETAPI 会拒绝此导出。