# 03 MCP（Model Context Protocol）协议配置与接入实操详解

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](../README.md)

本篇手把手讲解 MCP（模型上下文协议）的架构、三种传输方式、JSON 配置文件写法、命令行添加步骤（覆盖 Windows 11 PowerShell 与 macOS/Linux）以及最常见的排障方法。

## 一、MCP 是什么？三句话讲透架构

- **统一开放标准**：MCP 是一个统一的开放标准，用来连接 AI 客户端（Host/Client，如 Claude Code、Claude Desktop、Antigravity 等）和外部工具/数据源（MCP Server，如本地文件系统、GitHub、数据库、搜索服务）。
- **Client–Server 交互流程**：客户端启动或连接 Server → 完成握手并读取可用工具列表 → 对话时模型决定调用哪个工具 → 客户端执行请求并把 JSON 结果返回给模型。
- **核心复用优势**：优势在于“**写一次、到处复用**”——同一个 MCP Server 可以接入不同支持 MCP 的客户端，而不用为每个工具单独写胶水代码。

## 二、三种传输方式对比

| 传输方式 | 运行位置 | 常见认证方式 | 适用场景与说明 |
| --- | --- | --- | --- |
| **stdio** | 本地子进程（由客户端拉起） | 环境变量（`--env` 或 `env` 字段） | 本地文件系统、Git、个人脚本、命令行工具；低延迟，是**本地默认模式** |
| **Streamable HTTP** | 远程/云端服务器（URL） | OAuth 2.0（推荐）或 Bearer Token 请求头 | 连接云端 SaaS、企业 API 或托管 MCP 服务，是目前**远程标准方式** |
| **SSE** | 远程服务器 | OAuth 2.0 或请求头 | 早期兼容方案，正逐步被 Streamable HTTP 取代，部分新客户端不再支持 |

## 三、接入 MCP Server 的环境准备（Windows 11 PowerShell 为例）

在终端中先检查你需要的运行环境是否已在系统 PATH 中：

```powershell
node -v
npx -v
python --version
```

- 大多数社区现成的本地 MCP Server 通过 `npx` 启动（需要 **Node.js 18+**）。
- 用 Python 写的 MCP Server 通常推荐使用 `uv`（参考 [MCP 官方 Build Client 文档](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-client)）。
- 如果只是接入远程 Streamable HTTP MCP Server，一般不需要本地安装 Node.js 或 Python。

## 四、两种最常用的配置方法

### 方法 A：命令行一键添加（推荐新手）

1. **添加本地 stdio 文件系统工具**（以 Claude Code 为例，注意 `--` 后面跟实际启动命令）：

```powershell
claude mcp add fs -- npx -y @modelcontextprotocol/server-filesystem C:\Users\你的用户名\Documents
```

（macOS / Linux 把路径换成 `/Users/你的用户名/Documents` 或实际目录）

2. **带环境变量和项目作用域**（只在当前项目目录生效，避免污染全局且不把 Token 写死进文件）：

```powershell
claude mcp add my-server --scope project --env API_TOKEN=$env:API_TOKEN -- npx -y 你的MCP包名
```

3. **添加远程 Streamable HTTP 或 GitHub 服务**（如使用 Antigravity CLI 可参考 [Google Antigravity MCP 文档](https://antigravity.google/docs/mcp/)，也支持应用内 **Plugins > MCP Servers** 图形界面添加）：

```powershell
agy mcp add -e GITHUB_PERSONAL_ACCESS_TOKEN=你的令牌 github -- npx -y @modelcontextprotocol/server-github
```

### 方法 B：手动编辑 JSON 配置文件

不同客户端的配置文件路径常见为：

- **项目级**：项目根目录下的 `.mcp.json`（或工作区 `.agents/mcp_config.json`）
- **全局级**：用户目录下的 `mcp_config.json`（例如 `~/.gemini/config/mcp_config.json`）或 Claude Desktop 对应的配置文件

**本地 stdio Server 标准 JSON 结构示例：**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:/Users/你的用户名/Documents"
      ]
    }
  }
}
```

**远程 Streamable HTTP Server 标准 JSON 结构示例**（使用 `serverUrl` 字段，具体字段名以对应客户端文档为准）：

```json
{
  "mcpServers": {
    "my-remote-api": {
      "serverUrl": "https://你的远程服务地址/mcp",
      "headers": {
        "Authorization": "Bearer 你的令牌"
      }
    }
  }
}
```

**提示**：在 Windows 的 JSON 路径中，建议用正斜杠 `/` 或双反斜杠 `\\`，不要用单个反斜杠 `\`，否则会触发 JSON 转义报错。

## 五、验证连接与调用工具 4 步检查

1. **重启或刷新**客户端的 MCP 连接。
2. 在会话中输入 `/mcp`（或打开 IDE/应用中的 **MCP Servers** 管理面板），确认目标 Server 状态为**已连接**，并检查它暴露出的工具列表。
3. 若服务器使用 OAuth 认证，点击 **Authenticate** 按提示在浏览器完成授权并回填授权码。
4. 用自然语言发起测试提问，例如：“*帮我列出 Documents 文件夹下最近修改的文件*”。首次调用时客户端通常会弹出审批提示，确认工具名和参数无误后再点允许。

## 六、常见报错与排障清单

| 常见现象 | 可能原因 | 解决方法 |
| --- | --- | --- |
| **ENOENT / 找不到命令** | Node.js、npx、Python 或 uv 不在系统 PATH 中，或安装后未重启终端 | 重新安装或检查 PATH；重启 PowerShell / IDE 后再试 |
| **JSON 解析失败** | 配置文件里多了尾随逗号，或 Windows 路径使用了单反斜杠 | 用正斜杠 `/` 或双反斜杠 `\\`，并用编辑器检查 JSON 语法 |
| **首次连接很慢/超时** | npx 首次下载包及初始化服务通常需要数十秒 | 耐心等待首次初始化（通常不超过 30 秒） |
| **401 / 403 认证失败** | Token 过期、环境变量未生效或缺少对应权限 | 重新生成/授权 Token，确认权限范围足够 |
| **模型老选错工具** | 同时接入了太多无关的 MCP Server，工具描述塞满上下文 | 只启用当前项目真正用到的 **1–3 个** MCP Server |

## 七、安全底线（必看）

- **严禁泄露密钥**：绝对不要把带有真实 API Key / Token 的 `.mcp.json` 提交到公开 GitHub 仓库。
- **保留高危操作审批**：对涉及删除文件、发送邮件、修改线上数据库、发起付款的工具，保持默认的**人工确认（Ask）**模式，不要随意开启全局自动放行。
- **最小作用域原则**：涉及某个具体项目的数据源，优先设为 `project` 作用域而不是全局作用域。

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](../README.md)
