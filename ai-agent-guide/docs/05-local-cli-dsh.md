# 05 本地 AI CLI 工具与离线模型入门

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](../README.md)

除了网页端聊天和低代码平台，现代 AI 最高效的用法之一是在本地终端（CLI）直接让 AI 帮你读文件夹、改代码、跑命令，或者在本机完全离线运行轻量模型。本篇以 Windows 11（PowerShell）为主，兼顾 macOS/Linux 说明。

## 一、三类本地 AI 使用方式对比

| 类型 | 代表工具 | 算力/模型在哪 | 最适合什么场景 |
| --- | --- | --- | --- |
| 云端 API 驱动的终端 Agent | Gemini CLI、Claude Code、DeepSeek Harness 等 | 云端大模型 API（按量计费或订阅授权） | 检查本地文件夹、跨文件写/改代码、解释报错、接 MCP 自动化 |
| 本地离线小模型（SLM） | Ollama、Microsoft Foundry Local | 完全在你自己的电脑（CPU/GPU） | 隐私敏感资料处理、断网离线使用、低成本本地开发测试 |
| 本地图形化 Agent 工作台 | Dify（Docker）、n8n（Docker） | 可接云端 API 也可接本地 Ollama | 可视化拖拽编排、知识库问答与定时自动化 |

## 二、本地 AI CLI 工具通用安装与鉴权流程（Windows 11 PowerShell）

### 第 1 步：检查 Node.js 与网络环境

大多数 CLI 工具通过 `npm` / `npx` 分发。打开 PowerShell 检查：

```powershell
node -v
npm -v
```

如提示找不到命令，先安装 Node.js LTS（安装后重启 PowerShell）。若处于代理网络环境下，请确认终端能正常访问目标 API 域名（如遇超时或 SSL 报错，优先检查代理配置或 TUN 模式）。

### 第 2 步：安装与启动（通用思路）

- 通过全局安装或 `npx` 直接运行对应 CLI 工具，进入你想让 AI 协助的**具体项目文件夹**后再启动，而不是在系统盘根目录或整个用户主目录启动，这样既更安全也能避免无关文件干扰上下文。
- 例如：

```powershell
cd C:\Projects\my-demo
gemini
```

（实际命令名称以你安装的 CLI 官方文档为准。）

### 第 3 步：认证方式的常见坑（必看）

- 区分**“网页端会员订阅”**与**“API Key 计费”**：很多 AI 服务的网页端会员权益与开发者 API Key 鉴权是相互独立的通道。如果使用 API Key 认证，需要确保填入的是对应开发者控制台签发的有效 Key。
- 常见报错 `API_KEY_INVALID`：
  1. Key 复制时多带了空格、换行或引号。
  2. 环境变量名写错，或修改环境变量后没有新开 PowerShell 窗口。
  3. 当前账号下该 Key 已被禁用、过期或未开通对应 API 权限。
- **推荐做法**：不要把 API Key 写死在代码或公开仓库里，用环境变量或工具自带的安全登录命令配置。

### 第 4 步：日常高频用法与安全习惯

1. **只读探索**：让 AI “先浏览这个目录结构，用 5 条要点总结每个主要文件的作用，不要修改任何文件”。
2. **小步修改 + 审批**：让 AI 修改文件或运行终端命令前，保持人工确认（逐条检查 diff 再放行）。
3. **善用上下文控制**：任务切换时开启新会话或清空旧历史，避免无关日志拖慢响应和浪费 Token。
4. **接入 MCP**：需要让终端 Agent 操作外部工具或数据库时，参考 [03_MCP_协议配置与接入实操详解](./03-mcp-setup.md)。

## 三、本地离线模型运行入门（以 Foundry Local / Ollama 为例）

参考微软 [ai-agents-for-beginners 课程环境说明](https://microsoft.github.io/ai-agents-for-beginners/00-course-setup/)：

### 方式 A：Microsoft Foundry Local（Windows 11）

1. 在 PowerShell 用 `winget` 安装（macOS 可用 `brew install foundrylocal`）：

```powershell
winget install Microsoft.FoundryLocal
```

2. 查看可用模型并下载运行轻量模型：

```powershell
foundry model list
foundry model run phi-4-mini
```

3. **接入代码框架**：Foundry Local 会启动兼容 OpenAI 格式的本地接口，可以把支持 OpenAI 兼容端点的 Agent 框架（如 Microsoft Agent Framework）直接指向本地模型地址运行。

### 方式 B：Ollama（跨平台常用）

- 安装后可通过简单的命令行拉取并运行开源小模型，同时提供本地 HTTP 接口供 Dify、n8n 或 Python 脚本直接调用，非常适合用来测试提示词和学习 RAG 流程而不产生 API 费用。

## 四、DeepSeek Harness（dsh）完整使用样例

[DeepSeek Harness（dsh）](https://github.com/deepseek-ai/deepseek-harness) 是 DeepSeek 开源的 Agent 运行框架（MIT 协议，基于 Cordis “一切皆插件”架构）。它本身不是模型，而是一个可接入 DeepSeek、OpenAI、Anthropic 或任意 OpenAI 兼容 API（含本地 Ollama）的本地 Agent 工作台，提供 Web UI、桌面端、命令行 headless 模式、插件系统与 MCP 支持。

### 1. 环境准备与快速启动（Windows 11 PowerShell）

- 版本要求：需要 **Node.js `^22.19.0` 或 `>=24.0`**（最常见启动失败原因就是 Node 版本不够）。检查版本：

```powershell
node -v
```

- 直接运行（免全局安装）或全局安装后启动：

```powershell
npx @deepseek-ai/dsh web
```

（若想长期使用 `dsh` 命令，可先运行 `npm install -g @deepseek-ai/dsh`，再执行 `dsh web`；插件安装依赖 `pnpm`，需要时运行 `npm install -g pnpm`。）

- 默认会在浏览器打开 `http://127.0.0.1:3080`（若端口冲突可加 `--port 8080`）。
- 全本地离线联动 Ollama（可选）：如果已安装 Ollama，也可尝试官方联动命令 `ollama launch dsh`。

### 2. 首次打开 Web UI 必做的 3 步（少一步会无法发消息）

1. **配置模型（Settings → Models）：**
   - 可填入 DeepSeek API Key，也可点击 Add model provider 选择 OpenAI、Anthropic、Kimi、GLM 或自定义 OpenAI 兼容接口（填入 Base URL、API Key 和模型 ID）。
   - 保存后立即生效，无需重启；密钥会保存在本机 `$DSH_HOME/.credentials.yaml`（默认 `~/.dsh`）。
2. **选择工作区（Choose workspace）：**
   - **关键坑点**：新打开的 Web UI 默认没有选中工作区，输入框会处于锁定状态，必须先添加并选中一个项目文件夹才能发消息。
3. **发送第一条只读测试指令：**
   “Summarize this repository and identify its main packages.”（或中文：“先总结这个文件夹的目录结构和各主要文件的作用，不要修改任何文件。”）

### 3. 四个典型使用样例

- **样例 1：代码排障闭环（读文件 → 跑测试 → 修复 → 验证）**  
  在包含测试的 Python 项目工作区中发送：  
  “在这个工作区运行 pytest。找出测试失败的根本原因，做改动最小的修复，然后重新运行 pytest 并展示最终结果。”  
  打开界面上的 Trajectory 面板，可以逐步看到 Agent 读取文件、执行命令、修改代码和重跑验证的完整工具调用轨迹。

- **样例 2：联网搜索（内置能力）**  
  使用 DeepSeek API 时，Harness 已内置网页搜索能力，无需额外配置即可发送：  
  “Search the web for the latest open-source AI agent frameworks and summarize the top 3 with sources.”  
  在 Trajectory 中可确认它实际调用了 `web_search` 工具。

- **样例 3：命令行无界面（Headless）单次运行（适合脚本 / 批处理）**

```powershell
dsh --profile headless "run the tests and summarize any failures"
```

（常用模式还有 `dsh --profile acp` 供编辑器对接、`dsh --profile sdk` 供 Python SDK 调用，以及 `dsh plugin --profile web add <插件包名>` 安装插件。）

- **样例 4：在 dsh 中接入 MCP 工具**  
  **方式 A（原生插件配置）**：挂载 `@deepseek-ai/dsh-mcp-client` 插件，支持 `stdio`（本地进程）和 `streamable-http`（远程 URL）两种传输方式，配置好后工具会以 `mcp__<serverName>__<toolName>` 的命名自动注册（注：内置客户端仅传静态 headers，若远程服务需 OAuth 须先完成授权再填入 token）。示例（YAML 片段，接入本地 GitHub MCP）：

```yaml
- insert:
  - id: mcp-github
    name: '@deepseek-ai/dsh-mcp-client'
    config:
      serverName: github
      transport: stdio
      command: npx
      args: ['-y', '@modelcontextprotocol/server-github']
      env:
        GITHUB_TOKEN: !!js process.env.GITHUB_TOKEN
```

  **方式 B（可视化插件）**：也可安装社区插件（如 [dsh-mcp-manager](https://github.com/hyqhyq3/dsh-mcp-manager)），在 Web UI 的 Settings → MCP 页面可视化管理本地/远程 MCP 服务。

### 4. 使用 DeepSeek Harness 的三个避坑提示

- **Node.js 版本不足**：报错先查 `node -v`，升级到 `22.19+` 或 `24+`。
- **凭证文件勿泄露**：`~/.dsh/.credentials.yaml` 存有明文 API Key；若项目目录内存在 `.dsh/`，务必把它加入 `.gitignore`。
- **留意开发预览版变化**：dsh 目前仍处 Developer Preview 阶段，部分插件或配置字段可能随版本调整，升级前建议备份配置。

### 延伸参考

- [DeepSeek Harness 官方仓库](https://github.com/deepseek-ai/deepseek-harness)
- [DeepSeek Harness 用户指南（Web UI）](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/index.md)
- [DataCamp: DeepSeek Harness Tutorial](https://www.datacamp.com/tutorial/deepseek-harness)
- [Composio: Connect MCP Servers to DeepSeek Harness](https://composio.dev/content/how-to-connect-mcp-servers-to-deepseek-harness)

## 五、给新手的本地 AI 工具安全检查清单

- 绝不在系统关键目录（如 `C:\Windows`）以管理员权限让 AI 自动执行批量删除/修改命令。
- 使用任何第三方 CLI 或社区 MCP 工具前，先看清仓库来源、Star 数与所需权限。
- 涉及私人文档或账号凭证时，优先用**“只读 + 人工审批”**，必要时切换到本地离线模型处理。

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](../README.md)
