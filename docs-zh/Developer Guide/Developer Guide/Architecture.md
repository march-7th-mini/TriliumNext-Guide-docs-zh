# 架构
Trilium Notes 是一个以 TypeScript monorepo 构建的层级笔记应用。它支持多种部署模式（桌面、服务器、移动 Web），并具备同步、脚本、加密和富内容编辑等高级功能。

### 关键特性

*   **Monorepo 架构**：使用 pnpm workspaces 进行依赖管理
*   **多平台**：桌面（Electron）、服务器（Node.js/Express）和移动 Web
*   **TypeScript 优先**：整个代码库采用强类型
*   **基于插件**：可扩展的架构，支持笔记类型和 UI 组件
*   **离线优先**：无网络连接时仍具备完整功能
*   **支持同步**：内置同步协议，支持多设备使用

### 技术栈

*   **运行时**：Node.js（后端）、浏览器/Electron（前端）
*   **语言**：TypeScript、JavaScript
*   **数据库**：SQLite（better-sqlite3）
*   **构建工具**：
    *   客户端：Vite，
    *   服务器：ESBuild（打包）
    *   包管理器：pnpm
*   **UI 框架**：基于小组件的自定义系统（原生 HTML、CSS 和 JavaScript + jQuery），正在向 React/Preact 迁移。
*   **富文本**：CKEditor 5（已定制）
*   **代码编辑**：CodeMirror 6
*   **桌面**：Electron
*   **服务器**：Express.js

## 主要架构

即使在桌面模式下，Trilium 也遵循**客户端-服务器架构**，其中 Electron 在同一进程内同时运行后端服务器和前端客户端。

```
graph TB
    subgraph Frontend
        Widgets[Widgets<br/>System]
        Froca[Froca<br/>Cache]
        UIServices[UI<br/>Services]
    end
    
    subgraph Backend["Backend Server"]
        Express[Express<br/>Routes]
        Becca[Becca<br/>Cache]
        ScriptEngine[Script<br/>Engine]
        Database[(SQLite<br/>Database)]
    end
    
    Widgets -.-> API[WebSocket & REST API]
    Froca -.-> API
    UIServices -.-> API
    API -.-> Express
    API -.-> Becca
    API -.-> ScriptEngine
    Becca --> Database
    Express --> Database
    ScriptEngine --> Database
```

### 部署模式

1.  **桌面应用**
    *   Electron 封装，同时运行前端和后端
    *   本地 SQLite 数据库
    *   完整的离线功能
    *   跨平台（Windows、macOS、Linux）
2.  **服务器安装**
    *   Node.js 服务器，提供 Web 界面
    *   支持多用户
    *   可与桌面客户端同步
    *   支持 Docker 部署
3.  **移动 Web**
    *   优化的响应式界面
    *   通过浏览器访问
    *   需要服务器安装

## Monorepo 结构

Trilium 使用 **pnpm workspaces** 管理其 monorepo 结构，应用和包清晰分离。

```
trilium/
├── apps/                    # Runnable applications
│   ├── client/             # Frontend application (shared by server & desktop)
│   ├── server/             # Node.js server with web interface
│   ├── desktop/            # Electron desktop application
│   ├── web-clipper/        # Browser extension for web content capture
│   ├── db-compare/         # Database comparison tool
│   ├── dump-db/            # Database export tool
│   ├── edit-docs/          # Documentation editing tool
│   ├── build-docs/         # Documentation build tool
│   └── website/            # Marketing website
│
├── packages/               # Shared libraries
│   ├── commons/           # Shared interfaces and utilities
│   ├── ckeditor5/         # Custom rich text editor
│   ├── codemirror/        # Code editor customizations
│   ├── highlightjs/       # Language detection of code blocks
│   ├── share-theme/              # Shared note theme
│   ├── splitjs/                  # Split pane library
│   └── turndown-plugin-gfm/      # Markdown conversion
│
├── docs/                   # Documentation
├── scripts/                # Build and utility scripts
└── patches/                # Package patches (via pnpm)
```

### 包依赖关系

该 monorepo 使用 workspace 协议（`workspace:*`）处理内部依赖：

```
desktop → client → commons
server  → client → commons
client  → ckeditor5, codemirror, highlightjs
ckeditor5 → its in-tree plugins (src/plugins/)
```

## 安全概述

### 加密系统

**单笔记加密：**

*   笔记可单独保护
*   加密笔记使用 AES-128-CBC 加密。
*   独立的受保护会话管理

**受保护会话：**

*   限时访问受保护的笔记
*   自动超时
*   需要重新身份验证
*   前端：`protected_session.ts`
*   后端：`protected_session.ts`

### 身份验证

**密码身份验证：**

*   PBKDF2 密钥派生
*   每次安装使用独立盐值
*   哈希校验

**OpenID Connect：**

*   支持外部身份提供商
*   OAuth 2.0 流程
*   可配置的提供商

**TOTP（2FA）：**

*   基于时间的一次性密码
*   QR 码设置
*   备份代码

### 授权

**单用户模型：**

*   桌面：单用户（所有者）
*   服务器：每次安装单用户

**分享笔记：**

*   无需身份验证的公开访问
*   独立的 Shaca 缓存
*   只读访问

### CSRF 防护

**CSRF 令牌：**

*   状态变更操作所必需
*   令牌位于请求头或 Cookie 中
*   校验中间件

### 输入净化

**XSS 防护：**

*   使用 DOMPurify 进行 HTML 净化
*   CKEditor 内容过滤
*   CSP 响应头

**SQL 注入：**

*   仅使用参数化查询
*   Better-sqlite3 预编译语句
*   SQL 中不使用字符串拼接

### 依赖安全

**漏洞扫描：**

*   使用 Renovate bot 进行更新
*   集成 npm audit
*   覆盖有漏洞的子依赖