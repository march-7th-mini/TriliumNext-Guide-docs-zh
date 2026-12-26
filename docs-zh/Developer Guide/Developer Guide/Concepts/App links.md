# 应用链接

应用链接是一个 `trilium://` 地址，操作系统将其交给桌面应用程序，后者随后打开该链接所指的笔记。[用户指南页面](https://docs.triliumnotes.org/user-guide/advanced-usage/app-links)从用户视角描述了链接格式；本页描述应用程序如何接收和处理链接，以及如何测试它。

主进程侧是 `apps/desktop/src/services/app_links.ts`。客户端侧是 `apps/client/src/services/app_links.ts` 中的 `openAppLink()`，由 `apps/client/src/desktop_startup.ts` 中的 `startDesktop()` 在第一个链接到达时加载。

## 链接如何到达应用程序

操作系统通过以下三种方式之一传递链接，`setupAppLinks()` 监听所有方式：

| 情况 | 链接到达的位置 |
| --- | --- |
| Trilium 未运行（Windows、Linux） | 新进程的 `process.argv` 中。 |
| Trilium 已在运行（Windows、Linux） | 第二个进程在 `app.requestSingleInstanceLock()` 处失败并退出。Electron 将其命令行传递给运行中进程的 `second-instance` 事件。 |
| macOS，无论是否运行 | `app` 的 `open-url` 事件中。 |

`setupAppLinks()` 在 `main()` 的前导部分运行，位于 `app.ready` 之前，因为 macOS 可能在该事件之前发出 `open-url`。

`findAppLink()` 返回第一个 scheme 为应用链接 scheme 的参数。其他参数（可执行文件、Chromium 开关）被忽略。

## 从链接到打开的笔记

1.  **链接被暂存。** `receiveAppLink()` 将其添加到 `pendingLinks`。冷启动的链接在任何窗口存在之前很久就会到达。
2.  **窗口报告其正在监听。** 客户端在 `startDesktop()` 中调用 `window.electronApi.window.onOpenAppLink()`，此时 `startAppAroundLayout()` 已恢复标签页。预加载脚本订阅 `open-app-link` 通道，然后发送 `app-links-ready`。主进程将该窗口的 `webContents` 记录为正在监听，直到其页面开始加载另一个文档（主框架中的 `did-start-navigation`，而非 hash 变化），例如重新加载时。在此期间到达的链接会为新客户端的 `app-links-ready` 保留。
3.  **链接被读取。** `parseAppLink()` 将链接转换为 `AppLinkTarget`（`packages/commons/src/lib/app_links.ts` 中的 `getAppLinkTarget()`）：笔记（`kind: "note"`，包含其笔记路径和保存其参数的视图作用域，参见下方的链接格式）、搜索（`kind: "search"`，包含其查询）或日记笔记（`kind: "day"`，包含 `today` 或日期）。对于无法读取的链接，它返回 `null`。无法读取的链接会被记录并丢弃。
4.  **选择窗口。** `getListeningWindow()` 如果最后聚焦的窗口的客户端正在监听，则取该窗口，否则取主窗口。如果两者都不在监听，链接保持暂存状态。
5.  **发送目标。** 主进程通过 `windowService.showAndFocusWindow()` 提升窗口，并通过 `webContents.focus()` 给予页面键盘焦点，然后通过 `open-app-link` 发送 `AppLinkTarget`。仅提升窗口会使页面没有键盘焦点，因此链接落到的位置（例如看板卡片）不会显示为聚焦状态。
6.  **客户端打开目标。** `apps/client/src/services/app_links.ts` 中的 `openAppLink()` 使用 `openLinkSearch` 命令（`RootCommandExecutor.openLinkSearchCommand()`）运行搜索，`#?searchString=` 地址也使用该命令。它通过 `POST /api/special-notes/link-search-note`（`special_notes.ts` 中的 `openLinkSearchNote()`）将搜索笔记 `_linkSearch` 设置为该查询，然后在显示它的标签页中运行，或在新标签页中打开。日记笔记交给 `openDayNote()`。对于笔记，`openNotePath()` 使用 `froca.getNote()` 检查笔记是否存在，如果不存在则显示错误提示。否则调用 `tabManager.activateOrOpenNote()`，激活显示该笔记的标签页或打开新标签页，当链接指定块时带上视图作用域。对于已显示该笔记的标签页，它使用视图作用域调用 `noteContext.setNote()`，通过 `useLinkTargetLanding()` 落到块上，与内部链接的行为相同。没有视图作用域时，通过克隆笔记的另一个父级到达的笔记路径会将该标签页移动到那里。

设置窗口（首次运行、无数据库）从不订阅，因此此时收到的链接保持暂存状态。

## 链接格式

```
trilium://notes/<noteId>
trilium://notes/<ancestor>/…/<noteId>
```

*   主机名指定资源类型（`notes`）。笔记 ID 永远不是主机名，因为 URL 的主机名不区分大小写，而笔记 ID 区分大小写。
*   路径是笔记路径，与 Web 应用程序地址中 `#` 之后的路径相同。客户端使用 `resolveNotePath()`（`apps/client/src/services/tree.ts`）解析它，该函数接受完整路径、路径的尾部部分或仅 ID，并在祖先不再匹配时回退到最佳路径。
*   故意不使用分支 ID 来指定树中的位置。移动笔记会删除其分支，因此这样的链接会失效，而且无法从分支 ID 可靠地恢复笔记 ID。
*   每个段都必须通过 `isValidEntityId()`。百分号编码的段会被拒绝。
*   `packages/commons/src/lib/app_links.ts` 中的 `getNotePathFromAppLink()` 和 `buildNoteAppLink()` 为桌面应用程序、客户端和文本编辑器读写该格式。链接使用模式匹配读取，而非 `new URL()`，因为旧版浏览器会将具有自有 scheme 的 URL 的主机名留在路径中。
*   日记笔记是 `trilium://calendar/days/today` 或 `trilium://calendar/days/<YYYY-MM-DD>`，由 `getDayFromAppLink()` 读取，它会拒绝日历中不存在的日期（如 `2026-02-30`）。
*   搜索是 `trilium://search?q=<query>`（空搜索为 `trilium://search`），由 `getSearchFromAppLink()` 读取。查询会被解码，最多 1024 个字符且不含控制字符；主机名之后除 `/` 之外还有其他内容的搜索链接不是搜索链接。
*   在查询参数中，`getAppLinkTarget()` 仅保留 `AppLinkViewScope` 列出的内容，每个值都会被解码并检查：`block` 使用 `parseBlockRange()`，`heading` 和 `bookmark` 不含控制字符，三者均最多 1024 个字符，`page` 为从 1 开始的整数，`annotation`（仅与 `page` 一起）为存储在 PDF 中的注释 ID（`^\d+R\d*$`），`column` 同 `heading`，`card` 使用 `isValidEntityId()`，`attachmentId`（与 `viewMode=attachments` 一起）使用 `isValidEntityId()`。指向 PDF 标题的链接同时携带 `page`，指向附件的链接携带两个附件参数。

### 开发构建的 scheme

当 `TRILIUM_ENV` 为 `dev` 时，`getAppLinkScheme()` 返回 `trilium-dev`，否则返回 `trilium`。因此开发构建永远不会接管已安装 Trilium 的链接，并忽略 `trilium://` 链接。

## 剪贴板上的链接

在笔记树中复制的笔记会作为引用链接进入系统剪贴板，以便粘贴到文本笔记中。该链接的地址也可在其他应用程序中使用：

*   `apps/client/src/services/clipboard.ts` 中的 `copy()` 使用 `getPortableHref()` 重写 `#root/…` 地址：在桌面应用程序中为应用链接，其页面（`trilium-app://app/`）无法被其他应用程序打开，在浏览器中为页面地址。剪贴板上的纯文本保持为笔记标题。
*   文本编辑器在粘贴时将两种形式都转回 `#root/…`，位于 `packages/ckeditor5/src/plugins/referencelink.ts` 的 `inputTransformation` 监听器中：页面地址使用 `getCopiedNoteLinkHref()`，应用链接使用 `getAppLinkHref()`。它接受两种 scheme，因此从已安装 Trilium 复制的链接可以粘贴到开发构建中，反之亦然。
*   _复制笔记链接_ 位于树菜单、面包屑空白端的菜单、标签页菜单（`tab_row.ts`）和笔记菜单（`NoteActions.tsx`）中，也是键盘操作 `copyNoteLink`（无默认快捷键，`RootCommandExecutor.copyNoteLinkCommand()`，复制命令上下文中的笔记）。两个上下文菜单在项的处理器中、点击内部进行复制，这是剪贴板写入所需要的。
*   菜单中的 _复制笔记链接_ 调用 `apps/client/src/services/clipboard_ext.ts` 中的 `copyNoteLinkWithToast()`。它写入相同的引用链接，地址作为纯文本。两种复制都使用完整笔记路径命名笔记；对于用 <kbd>Ctrl</kbd>+<kbd>C</kbd> 复制的笔记，即其父级的最佳路径（`getBestNotePathString()`）后跟该笔记。
*   内部链接菜单中的 _复制链接_（`apps/client/src/menus/link_context_menu.ts` 中的 `getCopyItem()`，由右键菜单使用，并且在正在编辑的笔记中链接的 _更多操作_ 菜单的 `actions` 中排在首位，`getLinkToolbarEntries()`）使用 `calculateHash()` 从该链接的笔记路径和视图作用域构建链接，添加 `calculateHash()` 在窗口地址中省略的 `bookmark`，并通过 `copyReferenceWithToast()` 以 `isPortable` 复制。共享页面没有此项。
*   从大纲标签页的 PDF 部分复制的页面或注释通过 `copyReferenceWithToast()` 以 `isPortable` 处理，它从 `#root/…?page=…` 加载链接标题，然后将 `getPortableNoteHref()` 的地址作为链接和纯文本写入。看板卡片或列以相同方式复制（`board/context_menu.ts`）。列引用的标签（`columnTitle`、`columnIcon`、`columnColor`）保留在复制的链接中供文本编辑器绘制，但打开链接时不读取。
*   通过 _复制引用到剪贴板_ 复制的文件附件通过 `apps/client/src/services/attachment_actions.ts` 中的 `copyAttachmentReference()` 处理，它构建 `#<所有者的最佳路径>?viewMode=attachments&attachmentId=…` 并以 `isPortable` 调用 `copyReferenceWithToast()`。图片附件仍然复制图片本身（`image.ts` 中的 `copyImageReferenceToClipboard()`），因为该复制旨在作为图片粘贴到另一个笔记中。
*   通过 _复制锚点引用链接_ 复制的锚点通过文本编辑器的 `clipboard.copyReference` 回调处理，客户端用 `apps/client/src/services/clipboard_ext.ts` 中的 `copyReferenceLinkWithToast()` 填充它：插件（`copy_anchor_link.ts`）传递 `#root/…?bookmark=…` 链接及其标题，客户端将 `getPortableNoteHref()` 的地址作为链接和纯文本写入。
*   从大纲标签页复制的标题通过 `apps/client/src/services/link_target_copy.ts` 中的 `copyTargetReference()` 处理，它将 `getPortableNoteHref()` 的地址放入剪贴板的两半。对于文本或 Markdown 笔记，标题是一个块（`?block=`）；对于有缓存目录的文档，是 `?heading=`，PDF 带 `page`，附件带附件参数。
*   复制的块引用通过 `apps/client/src/services/block_reference.ts` 中的 `copyReferenceLink()` 处理，文本和 Markdown 笔记均如此。其引用链接和纯文本都获得 `getPortableNoteHref()` 的地址，包括查询参数。_将引用粘贴为链接_ 和 _粘贴为摘录_ 使用 `getClipboardBlockReference()` 读取剪贴板，其 `parseBlockReferenceHref()` 在解析之前使用 `getNoteHashFromAppLink()` 将应用链接转换为 `#root/…`。
*   `getAppLinkHref()` 调用 `getNoteHashFromAppLink()`，后者保留应用链接的查询参数，因此粘贴的块链接会保留它们。没有 `root` 的粘贴应用链接（`trilium://notes/<noteId>`）变为 `#root/<noteId>`。

## 处理链接的规则

链接是来自应用程序外部的输入：任何网页或程序都可以让操作系统打开一个链接，而用户并无此意。

*   原始链接永远不会到达渲染进程。`parseAppLink()` 在主进程中验证它，只发送解析后的值。
*   仅用于导航的链接立即生效。链接绝不能在未经用户在应用程序中确认的情况下更改数据，也绝不能运行脚本。唯一的例外是今天的日记笔记，`openDayNote()` 在缺失时创建它，与 _今天_ 启动器相同：链接只设置日期，重复执行不会创建更多内容。任何其他日期的笔记仅在存在时打开（对 `#dateNote` 调用 `searchForNotes()`）；缺失的笔记会提供 _创建_ 按钮，因此触发链接的页面无法用空笔记填满日记。搜索写入一个笔记，即 `_search` 下的 `_linkSearch`，在缺失时创建：每个链接替换其标题、查询和祖先，并移除所有其他选项和操作，因此链接只搜索它指定的内容。_保存到笔记_ 保存其副本（`saveLinkSearchNote()`）而非移动它，因此下一个链接不会影响已保存的搜索。
*   链接通过 `JSON.stringify()` 写入日志，以保持在一行内。
*   `deliverAppLinks()` 捕获其错误。`app` 或 `ipcMain` 监听器中的抛出会使主进程崩溃。

## 添加新类型的链接

1.  将字段添加到 `AppLinkViewScope`，或将新类型添加到 `AppLinkTarget`，并在 `getAppLinkTarget()` 中读取它们。拒绝任何无效内容而不是传递它。
2.  从 `deliverAppLinks()` 将解析后的值发送到窗口。新通道需要在 `packages/commons/src/lib/electron_api_interface.ts` 中添加方法，在 `apps/desktop/src/preload.ts` 中实现，并在 `preload.spec.ts` 中添加用例。
3.  在客户端中处理它，紧邻 `openNotePath()`。
4.  在 `app_links.spec.ts` 中覆盖解析器和传递，并在用户指南页面上描述该链接。

## 向操作系统注册

每种包类型以自己的方式声明 scheme。scheme 是 `packages/commons/src/lib/app_links.ts` 中的 `APP_LINK_SCHEME`，forge 配置导入它；桌面文件中直接写出它。

| 包 | 位置 |
| --- | --- |
| Windows（Squirrel.Windows） | 运行时：`registerAppLinkScheme()` 在每次启动时调用 `app.setAsDefaultProtocolClient()`，因为每次更新都会将可执行文件移动到新的版本化目录。它跳过便携副本（应用目录之上没有 `Update.exe`）和开发运行（`app.isPackaged`）。`main.ts` 中的 `handleSquirrelEvent()` 在 `--squirrel-uninstall` 时调用 `unregisterAppLinkScheme()`。 |
| macOS | `apps/desktop/electron-forge/forge.config.ts` 中的 `packagerConfig.protocols`，`@electron/packager` 将其写入 `Info.plist` 的 `CFBundleURLTypes`。 |
| `.deb`、`.rpm` 和 Forge `.flatpak` | `baseLinuxMakerConfigOptions` 中的 `mimeType`，`desktop.ejs` 将其写为 `MimeType=x-scheme-handler/trilium;`。桌面数据库由 `desktop-file-utils` 的 dpkg 和 RPM 触发器刷新，因此这些包不为此运行脚本。 |
| Flathub | `apps/desktop/flatpak/org.triliumnotes.Trilium.desktop` 中的 `MimeType=`，清单从检出目录安装它。 |
| AppImage | `apps/desktop/scripts/build-appimage.sh` 写入的桌面文件中的 `MimeType=`。只有在 AppImage 管理器安装该文件后才生效。 |

每个桌面文件已在 `Exec=` 中通过 `%U` 传递链接，`trilium.sh`（Flathub）转发其参数。

## 尚未构建的功能

*   **创建笔记**（`new` 动词，快速捕获到收件箱），需要在应用程序中确认。

## 测试

### 单元测试

```sh
pnpm --filter desktop test app_links preload.spec main.spec
pnpm --filter client test desktop_startup services/app_links tab_manager services/clipboard.spec
pnpm --filter @triliumnext/commons test app_links
pnpm --filter @triliumnext/ckeditor5 test referencelink
```

| 测试文件 | 覆盖内容 |
| --- | --- |
| `apps/desktop/src/services/app_links.spec.ts` | `findAppLink()`、`parseAppLink()`、Windows 上的注册（`registerAppLinkScheme()`、`unregisterAppLinkScheme()`）、开发构建的 scheme、在窗口监听之前以及重新加载期间暂存链接、窗口的选择以及发送失败。 |
| `apps/desktop/src/preload.spec.ts` | `onOpenAppLink()` 订阅然后发送 `app-links-ready`，并传递目标。 |
| `apps/desktop/src/main.spec.ts` | `main()` 调用 `setupAppLinks()`。 |
| `apps/client/src/desktop_startup.spec.ts` | 客户端仅在成功启动后订阅，并将链接交给 `openAppLink()`。 |
| `apps/client/src/services/app_links.spec.ts` | `openAppLink()`：带位置的笔记、缺失的笔记、搜索、今天的笔记、已存在的日期，以及缺失日期的 _创建_ 提示。 |
| `apps/client/src/components/root_command_executor.spec.ts` | `openLinkSearchCommand()`：为链接搜索打开新标签页，或在显示它的标签页中重新运行。 |
| `packages/trilium-core/src/services/special_notes.spec.ts` | `openLinkSearchNote()` 重用 `_linkSearch`，重置其选项，并在删除后重新创建；`saveSearchNote()` 保存其副本。 |
| `apps/client/src/components/tab_manager.spec.ts` | 使用 ID 和笔记路径的 `activateOrOpenNote()`，包括通过克隆笔记的另一个父级的路径。 |
| `packages/commons/src/lib/app_links.spec.ts` | `getNotePathFromAppLink()`、`getAppLinkTarget()`（块、标题、锚点、搜索、日记、页面、附件）、`getNoteHashFromAppLink()` 和 `buildNoteAppLink()`。 |
| `apps/client/src/services/clipboard.spec.ts` | 复制的笔记在浏览器、桌面应用程序和开发构建中获得的地址。复制的笔记通过其完整笔记路径链接。 |
| `apps/client/src/services/clipboard_ext.spec.ts` | `copyNoteLinkWithToast()`：浏览器中的地址和桌面应用程序中的应用链接，均带完整路径；以及 `copyReferenceLinkWithToast()` 和带 `isPortable` 的 `copyReferenceWithToast()`。 |
| `apps/client/src/services/link_target_copy.spec.ts` | 从大纲标签页复制的标题：浏览器中的页面地址，桌面应用程序中带所有参数的应用链接。 |
| `apps/client/src/services/attachment_actions.spec.ts` | `copyAttachmentReference()`：所有者的最佳路径，作为便携引用复制。 |
| `apps/client/src/menus/link_context_menu.spec.ts` | 内部链接菜单中的 _复制链接_ 复制带其所指位置的便携链接，包括锚点。 |
| `apps/client/src/services/block_reference.spec.ts` | 复制的块或标签页引用：浏览器中的页面地址，桌面应用程序中的应用链接，链接和纯文本均如此。`getClipboardBlockReference()` 读取应用链接。 |
| `packages/ckeditor5/src/plugins/referencelink.spec.ts` | 粘贴的应用链接变为指向该笔记的链接，包含其所指的块。 |

`app_links.ts` 将暂存的链接保存在模块状态中，因此 `app_links.spec.ts` 使用 `vi.resetModules()` 为每个测试加载模块的新副本。

### 无需注册的手动测试

在 Windows 和 Linux 上，操作系统通过以链接作为参数启动应用程序来处理已注册的 scheme。因此手动传递参数会执行与选择链接相同的代码。

1.  启动开发构建：
    
    ```sh
    pnpm desktop:start
    ```
2.  在第二个终端中，使用链接再次启动它。使用 `trilium-dev` scheme 和开发数据库（`apps/desktop/data`）中笔记的 ID：
    
    ```sh
    pnpm --filter desktop dev "trilium-dev://notes/<noteId>"
    ```

第二个进程退出，第一个进程记录 `Opening app link: "trilium-dev://notes/<noteId>"`，将其窗口带到前台并打开该笔记。

*   要测试冷启动，只运行第二个命令。
*   要测试笔记路径，使用 `trilium-dev://notes/root/<parentId>/<noteId>`。
*   要测试缺失的笔记，使用不存在的 ID：窗口显示错误提示。
*   始终给链接加引号。`scripts/electron-start.mts` 会给转发给 Electron 的参数加引号，但运行 `pnpm` 的 shell 仍会在 `&` 处拆分未加引号的链接。

这不涵盖 macOS，在 macOS 上链接通过 `open-url` 到达而非作为参数；请使用打包构建检查该路径（见下文）。

目前还没有端到端测试。`apps/desktop/e2e/support.ts` 使用 `electron.launch({ args })` 启动构建的应用程序，因此冷启动测试可以将链接添加到 `args` 并断言活动标签页。

### 检查包

包只有在安装后才注册 scheme，因此检查每个产物声明的内容，然后用操作系统打开链接：

*   `.deb`：`dpkg-deb --fsys-tarfile <file>.deb | tar -xO ./usr/share/applications/trilium.desktop` 显示 `MimeType=` 行。安装后，`xdg-mime query default x-scheme-handler/trilium` 返回 `trilium.desktop`，`xdg-open "trilium://notes/root"` 打开 Trilium。
*   `.rpm`：`rpm -qp --dump <file>.rpm` 列出桌面文件；`rpm2cpio <file>.rpm | cpio -i --to-stdout ./usr/share/applications/trilium.desktop` 显示其内容。
*   Flathub：在 `pnpm desktop:flathub-build` 之后，测试构建注册 `org.triliumnotes.Trilium.Test.desktop`；在 `xdg-open` 之前用 `xdg-mime default` 选择它，因为发布构建也已注册。
*   macOS：`plutil -p "Trilium Notes.app/Contents/Info.plist"` 显示带 scheme 的 `CFBundleURLTypes`。应用放入 _应用程序_ 后，`open "trilium://notes/root"` 打开它。
*   Windows：已安装的应用启动一次后，`HKEY_CURRENT_USER\Software\Classes\trilium\shell\open\command` 保存当前版本的路径。在命令提示符中运行 `start trilium://notes/root` 打开它。