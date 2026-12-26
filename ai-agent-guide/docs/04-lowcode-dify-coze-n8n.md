# 04 低代码平台实操（Dify / Coze / n8n 全步骤）

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](../README.md)

本篇覆盖三大最常用低代码 AI 平台的完整上手步骤：Dify（强知识库与 Agent 大脑）、Coze（零门槛中文助手）和 n8n（强跨应用工作流自动化），并说明怎么把 Dify 和 n8n 串联起来。

## 一、三平台分工选型速查表

| 平台 | 核心强项 | 最适合的场景 | 部署方式 |
| --- | --- | --- | --- |
| **Dify** | 可视化 Agent、RAG 知识库、多模型切换（支持 600+ LLM） | 私有文档问答、客服知识库、带检索与工具的对话应用 | 云端版或开源自托管（Docker） |
| **Coze（扣子）** | 零门槛中文界面、插件生态丰富、多渠道一键发布 | 快速做个人学习助手、写作 Bot、轻量原型演示 | 主要为云端托管 |
| **n8n** | 强工作流自动化、500+ 应用集成（Slack、Google Workspace、邮件、数据库等） | 定时任务、Webhook 触发、跨系统流转并嵌入 AI Agent 节点 | 云端版或开源自托管（Docker） |

**选型口诀**：只想快速体验对话机器人选 **Coze**；要做高质量私有文档 RAG 问答选 **Dify**；要连接多个软件做定时/事件触发自动化选 **n8n**。

## 二、Dify 搭建第一个 AI Agent（完整 6 步）

参考 [Dify 官方 Agent 入门指南](https://dify.ai/blog/build-your-first-agent-in-dify)：

1. **新建 Agent**：登录 Dify，进入 Agents，点击 Create → Create from Blank，给 Agent 起名（例如“资料研究助手”）。
2. **选择模型并配置 API Key**：在模型设置里选择你要使用的模型（OpenAI、Gemini、Claude 或本地 Ollama 模型等）并填写凭证。
3. **编写系统指令（Instructions）**：明确写清角色、职责、规则和输出格式。示例：
   “你是我的资料研究助手。收到宽泛问题时先给出研究计划；比较方案时最多列 5 个选项；对可能变化的信息必须附带来源链接，没有依据的直接说明未提及。”
4. **添加工具（Tools）**：在 Tools 区点击 Add，从 Marketplace 搜索并添加搜索或插件工具；若工具要求 API Key，点击授权填入后保存。
5. **挂载知识库（可选 RAG）**：如果你有 PDF、Markdown 或学习笔记，进入“知识库”上传文档完成分段与向量索引，再回到 Agent 里勾选该知识库，让回答严格基于你的材料。
6. **预览测试与发布**：用 3 类问题测试（信息极少的宽泛问题、需要最新信息的问题、存在两个冲突约束的问题），在预览模式观察调用过程是否符合预期。没问题后即可发布为网页应用、嵌入网页或生成 API。

## 三、Coze（扣子）搭建第一个助手 Bot（完整 5 步）

1. **注册并创建 Bot**：打开 Coze 工作空间，点击“创建 Bot”，填写名称与简介。
2. **编写人设与回复逻辑**：用“角色 + 任务 + 约束 + 输出格式”写进左侧系统提示词，尽量分点写清楚“必须做什么 / 不要做什么”。
3. **添加插件与工作流**：在中间栏按需加入联网搜索、阅读网页、文档解析或自定义插件；如果任务步骤固定（例如“抓网页 → 摘要 → 翻中文 → 生成表格”），建一个 Workflow 节点串起来会比纯靠模型自由发挥更稳定。
4. **添加知识库（可选）**：上传常见问答、课程资料或表格，设置按段落切分，让 Bot 回答时优先检索知识库。
5. **调试与发布**：在右侧预览区多轮测试边界问题，确认无误后点击“发布”，可按需要选择发布渠道。

## 四、n8n 搭建第一个 AI Agent 工作流（完整 7 步）

参考 [n8n 新手工作流指南](https://workflows.so/blog/n8n-workflows-a-beginners-guide-to-building-your-first-automation)：

1. **准备运行环境（云端或 Windows 11 Docker）**：
   - **最省事**：直接注册 n8n Cloud 免费试用。
   - **本地免费自托管**：先安装并启动 Docker Desktop（Windows 11 默认使用 WSL2 后端），在 PowerShell 中运行以下命令：

```powershell
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

   看到启动完成后，打开浏览器访问 `http://localhost:5678` 创建管理员账号。

2. **新建 Workflow 并添加触发器（Trigger）**：点击 Create Workflow，点 Add first step，练习阶段选 Manual Trigger 或 Chat Trigger；做每天定时任务可选 Schedule Trigger（如每天 7:00）。
3. **添加 AI Agent 节点**：点击右侧 `+` 号，选择 AI → AI Agent 节点并连在触发器后面。打开节点填写 System Message（角色与边界）。
4. **绑定模型与 Credentials（凭证）**：在 AI Agent 节点底部的 Model 插槽选择模型提供商（如 OpenAI、Gemini、Anthropic 等），点击 Create New Credential 粘贴 API Key 并保存。**不要把 API Key 写死在普通文本字段里**。
5. **挂载记忆节点（Memory）**：在 Memory 插槽选择 Simple Memory 并设置上下文窗口长度（如最近 5–10 轮）。**注意**：如果用聊天测试时报错 `Error in sub-node 'Simple Memory': No session ID found`，需要在触发器/聊天测试中确保传入有效的 Session ID，或使用 Chat Trigger 节点直接发起对话。
6. **挂载工具节点（Tools）**：在 Tool 插槽至少连一个工具，例如：
   - **Calculator**（避免大模型算错数学）
   - **HTTP Request**（调用任意外部 REST API）
   - **Vector Store Tool**（接入 Qdrant / Pinecone 或内置向量库做 RAG）
   - **邮件 / Slack / Telegram 通知节点**
7. **试运行与上线**：点击 Open Chat 或 Execute Workflow，观察画布上数据流向和哪个节点高亮执行。全部跑通后，打开右上角 Active 开关。

## 五、进阶组合：把 Dify 和 n8n 串联起来

当你需要“高质量的私有知识库/多轮推理”+“复杂的定时触发与跨软件通知”时，推荐组合架构：

1. 在 **Dify** 中把做好的 RAG Agent 或知识库问答应用发布为 API，拿到 API Endpoint 和 API Key。
2. 在 **n8n** 中配置 Schedule Trigger / Webhook / 邮件触发器 → 连接 HTTP Request 节点调用 Dify API → 把返回的结果写入表格/数据库或推送到聊天软件。

## 六、低代码避坑清单

- **凭证安全**：不要把密钥写进提示词或公开分享的 Workflow JSON 中，务必走平台的 Credentials 管理器。
- **灰度测试**：涉及发送外部邮件、群消息或写数据库的流程，先发给自己测试账号确认格式正确，再切到 Active 正式运行。
- **导入重绑**：在 n8n 里导出备份或导入别人的工作流 JSON 时，直接在画布 `Ctrl+V` 粘贴后，记得逐个重新绑定自己的 Credentials。

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](../README.md)
