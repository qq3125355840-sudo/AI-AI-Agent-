# 06 Gemini、ChatGPT 与 DeepSeek Harness Windows 端 MCP 连接调用教程（以 AutoCAD 为例）

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](../README.md)

本篇手把手讲解如何在 Windows 11 环境下，将 MCP Server 接入 **ChatGPT Windows 桌面应用**、**Gemini 生态（Google Antigravity / Gemini CLI 与 Gemini Custom Apps）** 以及 **DeepSeek Harness（dsh）**，并以开源社区的 **AutoCAD MCP** 为核心实操示例。

## 一、先看清一个关键前提：本地 stdio vs. 远程 HTTPS

不同客户端能连接的 MCP 类型不一样，提前看懂这张表可以少走很多弯路：

| 客户端 | 能否直连本地 stdio（如 AutoCAD） | 能否连远程 Streamable HTTP（HTTPS） | 配置入口 |
| --- | --- | --- | --- |
| **ChatGPT Windows 桌面应用（含 Codex）** | 支持 | 支持 | `Settings → MCP servers → Add server` |
| **ChatGPT 网页版** | 不直接支持（需通过 Secure MCP Tunnel） | 支持（不同套餐权限不同） | `Plugins → + → Add custom MCP server` |
| **Google Antigravity 桌面端 / CLI（agy）** | 支持 | 支持 | `Plugins → Installed → MCP Servers` 或 `mcp_config.json` |
| **Gemini CLI** | 支持 | 支持 | `~/.gemini/settings.json` 或项目 `.gemini/settings.json` |
| **Gemini 个人版 Custom Apps（Web/App）** | 不支持（无法访问本机 localhost） | 支持（需满足账号/地区等条件） | `Settings → Connected Apps → Custom apps` |
| **DeepSeek Harness（dsh）** | 支持 | 支持 | `cordis.patch.yml`（`@deepseek-ai/dsh-mcp-client`）或 `Settings → MCP` 插件 |

**关键结论**：AutoCAD MCP 通过 Windows 本机 COM/ActiveX 或文件 IPC 驱动本机 AutoCAD，属于本地 `stdio` 服务。因此它可以直接接入 ChatGPT Windows 桌面应用、Google Antigravity、Gemini CLI 以及 DeepSeek Harness（dsh）；但无法直接填进只接受公网 HTTPS URL 的 Gemini 个人版 Custom Apps。

## 二、前置准备：在 Windows 11 准备好 AutoCAD MCP 示例

社区目前常用的 Windows AutoCAD MCP 开源实现有：

- [thurdevv/acad-mcp](https://github.com/thurdevv/acad-mcp)：通过 Windows COM/ActiveX 驱动**完整版 AutoCAD**（不支持 AutoCAD LT），支持绘图、修改、图层、批量处理等，提供 `uvx acad-mcp` 启动方式，每次写入可单步 `Ctrl+Z` 撤销。
- [U-C4N/Autocad-MCP](https://github.com/U-C4N/Autocad-MCP)：Windows 下可接完整版 AutoCAD，无 AutoCAD 时也支持用 `ezdxf` 离线读写 DXF。
- [puran-water/autocad-mcp](https://github.com/puran-water/autocad-mcp)：通过 File IPC 方式支持 AutoCAD LT 2024+ 与完整版 AutoCAD。

以下统一以最简洁的 **`uvx acad-mcp`** 为例演示（以完整版 AutoCAD 为前提）：

1. 安装 `uv`（如尚未安装），打开 PowerShell 执行并检查版本：

```powershell
uv --version
uvx --version
```

2. 先在 Windows 上手动打开**完整版 AutoCAD** 并打开一张测试用 DWG 图纸，**不要将 AutoCAD 最小化**（可以放在其他窗口后面）。
3. 先拿一张**备份测试图纸**做实验，不要直接在重要工程原图上试写操作。

**注**：如果你电脑上没有安装 AutoCAD，也可以把下面所有配置里的启动命令替换成任意本地 `stdio` MCP（例如文件读写工具 `npx -y @modelcontextprotocol/server-filesystem C:/Users/你的用户名/Documents`）跑通完全相同的流程。

## 三、ChatGPT Windows 桌面应用连接与调用 AutoCAD MCP

参考 [ChatGPT MCP 连接指南](https://peliqan.io/blog/chatgpt-mcp/) 与 [OpenAI 官方自定义 MCP 文档](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)：

### 步骤 1：添加本地 MCP Server

1. 打开新版 **ChatGPT Windows 桌面应用**（集成 Chat、Work 与 Codex，MCP 配置与 Codex CLI / 扩展共享）。
2. 进入 **Settings → MCP servers**。
3. 点击 **Add server**。
4. 填写配置项：
   - **Name**：`autocad`（便于对话中识别）
   - **Transport（传输类型）**：选择 **STDIO**（连接本地进程）
   - **Command（启动命令）**：`uvx`
   - **Args（参数）**：`acad-mcp`
   - **可选环境变量（Env）**：`ACAD_MCP_LANG=en`（或按仓库说明设置）
5. 保存后点击 **Restart**（如界面提示重启应用，完全退出并重新打开）。

### 步骤 2：验证连接与调用

1. 新建对话，在输入框输入 `/mcp` 查看当前已连接的服务器列表，确认 `autocad` 显示为已连接。
2. 先用**只读命令**测试连接是否正常：“检查当前打开的 AutoCAD 图纸状态，统计图纸里的图层、图块和对象数量，不要做任何修改。”
3. 确认读操作正常后，再测试简单的绘图操作（用测试图纸）：“新建红色图层 `TEST_WALL`，在原点附近画一个 4000×3000 的矩形，并告诉我执行结果。”
4. 写入或修改操作完成后，切回 AutoCAD 查看效果；不满意时可直接在 AutoCAD 按 `Ctrl+Z` 撤销。

**补充说明**：如果你用的是 **ChatGPT 网页版**（如企业/教育/Pro 套餐支持自定义 MCP 插件），需要在 **Plugins → + → Add custom MCP server** 中填写公网 HTTPS MCP 地址（或通过 OpenAI Secure MCP Tunnel 转发私网服务），无法直接填 `uvx acad-mcp`。

## 四、Gemini Windows 端连接与调用 MCP（两条路径）

### 路径 A：接入本地 AutoCAD MCP（Google Antigravity / Gemini CLI）

因为 AutoCAD MCP 是本地 `stdio` 服务，在 Google 生态中需要通过 **Google Antigravity（桌面端 / agy CLI）** 或 **Gemini CLI** 来接入：

1. **Google Antigravity 桌面端 / CLI**（参考 [Google Antigravity MCP 文档](https://antigravity.google/docs/mcp/)）：
   - **图形界面**：打开 **Plugins → Installed → MCP Servers**（或编辑器侧边面板 `...` → MCP Servers → Manage MCP Servers → View raw config）。
   - **编辑全局配置**：打开 `~/.gemini/config/mcp_config.json`（或项目工作区 `.agents/mcp_config.json`），加入以下配置：

```json
{
  "mcpServers": {
    "autocad": {
      "command": "uvx",
      "args": ["acad-mcp"],
      "env": {
        "ACAD_MCP_LANG": "en"
      }
    }
  }
}
```

   - **CLI 快速添加方式**：在 PowerShell 运行：

```powershell
agy mcp add autocad -- uvx acad-mcp
```

   - 在会话中输入 `/mcp` 检查 `autocad` 是否已连接并显示工具列表，然后即可用自然语言让它读取/绘制测试图纸（默认处于 Ask 审批模式，执行前会请你确认）。

2. **Gemini CLI**（适用于仍使用付费 API Key / Vertex AI / Code Assist Standard & Enterprise 授权的账号，参考 [Gemini CLI 设置指南](https://www.harshthummar.in/blog/gemini-cli-setup-guide)）：
   - 打开用户配置 `~/.gemini/settings.json`（Windows 路径通常是 `C:\Users\你的用户名\.gemini\settings.json`）或项目根目录 `.gemini\settings.json`。
   - 写入同样的 `mcpServers` 节点：

```json
{
  "mcpServers": {
    "autocad": {
      "command": "uvx",
      "args": ["acad-mcp"],
      "env": {
        "ACAD_MCP_LANG": "en"
      }
    }
  }
}
```

   - 保存后重启 `gemini`，在交互窗口输入 `/mcp` 查看连接状态与工具清单，再用同样先读后写的提示词测试。

### 路径 B：Gemini 个人版 App / 网页版接入远程 MCP（Custom Apps）

如果你使用消费级 **Gemini App / gemini.google.com**，它目前只支持通过 **URL 接入远程 HTTPS MCP**（需要满足官方条件：个人 Google 账号、年满 18 岁、美国地区、英文界面、开启 Gemini History）：

1. 在 Gemini 网页端打开 **Settings → Connected Apps → Custom apps**（或部分界面为 **Customize → Connectors → Custom**）。
2. 填入你的远程 MCP Server 的公网 HTTPS URL（例如 `https://你的远程MCP地址/mcp`），点击下一步。
3. 如服务器需要 OAuth 登录，在弹出的授权页完成登录并同意授权。
4. 在弹窗中确认同步到的工具列表，点击 **Connect** 完成绑定。
5. **调用技巧**：在新对话中先输入 **`@连接器名称`**（例如 `@Termalin` 或你起的名字），再写任务指令；否则模型可能不会主动触发该自定义 MCP 工具。

## 五、DeepSeek Harness（dsh）连接与调用 MCP 教程

[DeepSeek Harness（dsh）](https://github.com/deepseek-ai/deepseek-harness) 原生内置 MCP 客户端插件 `@deepseek-ai/dsh-mcp-client`，支持 **`stdio`（本地进程）** 和 **`streamable-http`（远程 URL）** 两种传输方式，且与所用模型无关（DeepSeek / OpenAI / Anthropic / 本地 Ollama 均可复用同一套 MCP 配置）。

### 方法 A：原生插件 YAML 配置（官方推荐，适合固定服务）

参考 [Composio: Connect MCP Servers to DeepSeek Harness](https://composio.dev/content/how-to-connect-mcp-servers-to-deepseek-harness)：

1. **打开配置文件**：找到你对应 profile 的 patch 文件（一般位于 `$DSH_HOME/profiles/web/cordis.patch.yml`，默认 `$DSH_HOME` 为 `~/.dsh`，Windows 路径通常为 `C:\Users\你的用户名\.dsh\profiles\web\cordis.patch.yml`）。
2. **添加本地 stdio MCP Server**（示例 1：接入本机 AutoCAD MCP；每个插件实例对应一个 Server，`serverName` 必须唯一）：

```yaml
- insert:
  - id: mcp-autocad
    name: '@deepseek-ai/dsh-mcp-client'
    config:
      serverName: autocad
      transport: stdio
      command: uvx
      args: ['acad-mcp']
      env:
        ACAD_MCP_LANG: en
```

（如果要接 GitHub MCP，只需把 `command`/`args` 换成 `npx` 与 `['-y', '@modelcontextprotocol/server-github']`，并在 `env` 中写 `GITHUB_TOKEN: !!js process.env.GITHUB_TOKEN`。）

3. **添加远程 streamable-http MCP Server**（示例 2）：

```yaml
- insert:
  - id: mcp-remote-demo
    name: '@deepseek-ai/dsh-mcp-client'
    config:
      serverName: remote_demo
      transport: streamable-http
      url: https://你的远程MCP地址/mcp
      headers:
        Authorization: !!js "'Bearer ' + process.env.MY_MCP_TOKEN"
```

**注意**：官方内置 `@deepseek-ai/dsh-mcp-client` **不直接运行浏览器 OAuth 登录**，仅支持传递静态请求头（`headers`）。如果远程服务需要 OAuth，请先在外部完成授权取得 Token 后再传入。

4. **关键配置字段速查**：

| 字段 | 适用传输方式 | 必填 | 作用说明 |
| --- | --- | --- | --- |
| `serverName` | 两者通用 | 是 | 工具命名空间（1–32 位字母/数字/下划线/短横线），必须唯一 |
| `transport` | 两者通用 | 是 | `stdio` 或 `streamable-http` |
| `command` / `args` / `env` / `cwd` | `stdio` | `command` 必填 | 启动命令、参数数组、环境变量及工作目录 |
| `url` / `headers` | `streamable-http` | `url` 必填 | 远程 MCP 端点 URL 与鉴权请求头 |
| `toolCallTimeoutMs` | 两者通用 | 否 | 单次工具调用超时时间（毫秒），默认 `60000` |
| `failOnStartupError` | 两者通用 | 否 | 启动失败是否阻断整个 dsh，默认 `false` |
| `reconnect.enabled` | 两者通用 | 否 | 断线自动重连开关，默认 `true` |

5. **重启并验证工具注册**：
   - 重启 `dsh web`，确认配置无语法报错。
   - 命令行检查 MCP 配置是否已加载（PowerShell 可使用）：

```powershell
dsh web --dump-config | Select-String -Pattern "mcp" -Context 0,3
```

   （macOS / Linux 可用 `dsh web --dump-config | grep -A3 mcp`）

6. **在 Web UI 中调用 MCP 工具**：
   - 打开 `http://127.0.0.1:3080`，选好工作区后直接用自然语言提问。
   - 所有已挂载的 MCP 工具会自动以 **`mcp__<serverName>__<toolName>`** 的格式注册（例如 `mcp__autocad__*`）。
   - 调用时打开 **Trajectory** 面板即可看到实际调用的工具名、输入参数与返回 JSON；如涉及修改文件或执行写入，按权限策略在界面点确认放行。

### 方法 B：使用可视化管理插件 dsh-mcp-manager（支持 GUI + OAuth）

如果你不想手改 YAML，或需要连接的远程 MCP 必须走浏览器 OAuth（PKCE + 动态客户端注册），可以安装社区插件 [hyqhyq3/dsh-mcp-manager](https://github.com/hyqhyq3/dsh-mcp-manager)（Windows 10/11 下会自动通过 `cmd.exe` 启动 stdio 命令，解决 `npx`/`uvx` 等 `.cmd` 垫片找不到的问题）：

1. 确认已安装 `pnpm`，在 PowerShell 执行插件安装（安装前注意核查插件与当前 dsh 版本的兼容范围）：

```powershell
dsh plugin --profile web add dsh-mcp-manager
```

（若提示包名或需从 GitHub 安装，以该仓库 README 的最新安装命令为准。）

2. 重启 `dsh web`，打开浏览器进入 **Settings → MCP**。
3. 点击 **＋ Add MCP server**：
   - `Scope` 选择 Global（全部工作区）或 Workspace（仅当前工作区，配置写入 `.dsh/dshmm/mcp.json`）。
   - `Type` 选择 HTTP（支持 OAuth / 静态 Token 环境变量 / 无鉴权）或 stdio（填 command、args、env、cwd）。
4. 保存后 stdio 服务会自动拉起并连接；如需 OAuth，按界面引导在浏览器完成授权回调即可。
5. 可在页面顶部开启 `On-demand MCP tool calls`（按需加载工具调用），避免同时挂载太多 MCP 时撑满上下文窗口。

## 六、常见问题排查（Windows 11 专属）

| 现象 | 常见原因 | 解决方法 |
| --- | --- | --- |
| **提示找不到 uvx** | 未安装 uv 或安装后未重启终端/桌面应用 | 安装 uv 后检查 PowerShell 中 `uvx --version`，完全退出并重启 ChatGPT / Antigravity / Gemini CLI |
| **AutoCAD 连接失败或超时** | 使用了 AutoCAD LT（不支持 COM）、AutoCAD 未启动或被最小化 | 确认使用完整版 AutoCAD 并打开一张 DWG 图纸，取消窗口最小化；如用 LT 版可改用 `puran-water/autocad-mcp` 的 File IPC 方案 |
| **JSON 配置保存后不生效** | 尾随逗号、单反斜杠转义错误，或未重启客户端 | Windows 路径改用 `/` 或 `\\`；保存前校验 JSON 语法并完全退出客户端重启 |
| **工具已连上但对话不调用** | 权限未放行、连接器太多导致上下文混乱，或 Gemini Custom Apps 未用 `@` 指定 | 在聊天里先输入 `/mcp` 检查状态；Gemini Custom Apps 务必在提示词开头 `@连接器名称` |
| **误改重要图纸** | 直接在原图上测试写操作 | 始终先在副本图纸上测试，先跑只读统计再跑绘图/修改，必要时在 AutoCAD 里 `Ctrl+Z` 撤销 |

## 七、延伸参考

- [thurdevv/acad-mcp（GitHub）](https://github.com/thurdevv/acad-mcp)
- [U-C4N/Autocad-MCP（GitHub）](https://github.com/U-C4N/Autocad-MCP)
- [puran-water/autocad-mcp（GitHub）](https://github.com/puran-water/autocad-mcp)
- [OpenAI Help: Connecting custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
- [Google Antigravity MCP Docs](https://antigravity.google/docs/mcp/)

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](../README.md)
