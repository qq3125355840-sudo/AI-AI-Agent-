# AI 与 AI Agent 实用学习指南（总览与实操导航）

本指南涵盖通用大模型使用、提示词工程、AI Agent 核心机制与协议（Function Calling / MCP / A2A / Skills）、低代码平台（Dify / Coze / n8n）及本地 CLI / 离线模型，帮助你系统掌握从日常对话到工具自动化的全部核心用法。具体动手步骤已拆分为 6 篇子文档（位于 [`./docs/`](./docs/) 目录），整合自微软、Hugging Face、Datawhale、Anthropic 等开源课程。

## 主目录与内容说明

| 章节 | 内容说明 |
| --- | --- |
| **一、全局认知：AI 的四种使用层级** | 对比直接对话、知识增强、低代码工作流与 AI Agent 的适用边界 |
| **二、通用大模型（LLM）使用基础** | 讲解 Token、上下文窗口、推理模型差异、能力边界与防幻觉习惯 |
| **三、AI 提示词（Prompt Engineering）核心技巧** | 总结万能四要素模板与八大高频进阶提示词技巧 |
| **四、AI Agent（智能体）专项系统课程总结** | 梳理核心组件、四种设计模式、核心协议对比、上下文工程与安全评估 |
| **五、实操三大方向直达指南** | 索引 MCP 接入、低代码自动化与本地 CLI / 离线模型三篇详细教程 |
| **六、权威开源课程对照表** | 汇总微软、Hugging Face、Datawhale、NirDiamant 等主流 GitHub 仓库 |
| **七、四周轻量学习路线** | 给出按周推进的实操上手顺序 |

## 实操子目录快速导航

| 编号与主题 | 子文档链接 | 包含的详细实操内容 |
| --- | --- | --- |
| **01 通用大模型与提示词工程** | [01_通用大模型与提示词工程实操详解](./docs/01-llm-and-prompt.md) | Token/上下文/推理模型参数、四步提问法、差/好提示词对比、10 套完整可复制模板 |
| **02 AI Agent 核心模式与 Python** | [02_AI_Agent_核心模式与Python上手教程](./docs/02-agent-python.md) | Workflow vs. Agent 对比、ReAct/Plan-and-Solve/Reflection/Multi-Agent、上下文裁剪与压缩、Windows 11 Python 虚拟环境与最小代码 |
| **03 MCP 协议配置与接入** | [03_MCP_协议配置与接入实操详解](./docs/03-mcp-setup.md) | stdio/Streamable HTTP/SSE 对比、CLI 一键添加与 JSON 配置示例、验证与排障表、安全底线 |
| **04 低代码平台（Dify / Coze / n8n）** | [04_低代码平台实操（Dify_Coze_n8n全步骤）](./docs/04-lowcode-dify-coze-n8n.md) | Dify 6 步建 Agent 与知识库、Coze 5 步建 Bot、n8n 7 步工作流（含 Docker 与 Session ID 排错）、Dify + n8n 串联 |
| **05 本地 AI CLI 与离线模型** | [05_本地AI_CLI工具与离线模型入门](./docs/05-local-cli-dsh.md) | Windows 11 CLI 终端 Agent 安装与 API Key 鉴权避坑、DeepSeek Harness（dsh）完整使用样例、Foundry Local / Ollama 离线运行与安全清单 |
| **06 Gemini / ChatGPT / DeepSeek Harness MCP 教程** | [06_Gemini与ChatGPT_Windows端MCP连接调用详解](./docs/06-windows-mcp-autocad-dsh.md) | ChatGPT Windows 桌面端、Google Antigravity / Gemini CLI（含 AutoCAD 示例）、Gemini Custom Apps 及 DeepSeek Harness（dsh）MCP 连接调用全步骤 |

## 一、全局认知：AI 的四种使用层级

从简单到复杂，日常与工作中的 AI 使用方式可以分为四个层级：

| 层级 | 核心方式 | 你需要做什么 | 典型场景 |
| --- | --- | --- | --- |
| **L1 直接对话** | 网页端聊天、问答、改写、翻译 | 写清楚提示词，提供背景和约束 | 查资料、写邮件、润色文章、头脑风暴、学习答疑 |
| **L2 知识与结构化增强** | 上传文档、联网搜索、RAG、JSON/表格输出 | 提供参考材料，限制回答边界和格式 | 精读 PDF/论文、核对材料、整理笔记、批量提数据 |
| **L3 工作流与低代码** | 固定步骤编排（Dify、Coze、n8n） | 把任务拆成“输入 → 检索 → 生成 → 发送”节点 | 定时新闻摘要、知识库问答、表单自动处理 |
| **L4 AI Agent（智能体）** | 接上工具、记忆和规划循环，多步自主执行 | 定义目标、权限边界、可用工具与验收标准 | 深度研究报告、终端改代码排障、跨应用协作 |

**核心原则：**能用单次提示词解决的，不用复杂工作流；能用确定性工作流解决的，不轻易上全自主 Agent。复杂度越高，调试成本、耗费和出错风险也越高。

## 二、通用大模型（LLM）使用基础

- **核心机制（直觉版）**：大模型通过上下文预测下一个 Token 生成回复，语言流畅但有概率编造错误事实（幻觉）。上下文窗口装得越满，越容易遗忘中间约束。
- **普通模型 vs. 推理模型**：普通对话模型速度快，部分 API 支持调节 `temperature` 控制随机性；推理模型会在回答前做内部思考，适合数学、编程与复杂规划，许多现代推理模型 API 不再使用 `temperature`，而是改用推理强度与输出上限控制。
- **主要能力边界**：文本处理、代码辅助与排障、多模态（看图/图表/语音/图像编辑）、联网与深度研究、本地终端 Agent 与离线小模型。
- **防幻觉三个习惯**：（1）把原文/PDF 给 AI 并限制“仅依据材料回答，未提及写未提及”；（2）允许它回答“不确定”；（3）涉及关键数字、日期、代码接口和法规时自己复核原始来源。

详细参数说明、提问流程与 10 套可直接复制的模板，见子文档：[01_通用大模型与提示词工程实操详解](./docs/01-llm-and-prompt.md)。

## 三、AI 提示词（Prompt Engineering）核心技巧

好提示词的原则是：**具体胜过抽象，结构胜过长段散文。**

### 1. 万能四要素

- **角色/视角（Role）**：希望 AI 用什么专业身份或受众视角回答。
- **任务（Task）**：明确动词（总结、对比、提取、改写、挑错）。
- **背景与材料（Context/Data）**：贴上原文、目标读者和禁止臆造等约束。
- **输出格式（Format）**：指定表格、要点列表、JSON、Markdown 或邮件正文。

### 2. 八大高频技巧速查

| 技巧 | 核心用法 | 适用场景 |
| --- | --- | --- |
| **Zero-shot（零样本）** | 不给例子，直接写清要求 | 简单翻译、总结、常识问答 |
| **Few-shot（少样本）** | 先给 1–3 组输入→输出示例 | 固定风格改写、分类打标、严格格式 |
| **Chain-of-Thought（CoT）** | 要求先分步推理，再给结论 | 逻辑题、排障、多因素权衡 |
| **分隔符（XML/三引号）** | 用 `<text>...</text>` 隔离指令与原文 | 长文档分析、防提示词注入 |
| **结构化输出** | 指定 JSON 或固定列表格 | 批量提取数据、接入程序/自动化 |
| **提示词链（Chaining）** | 拆多轮：大纲 → 初稿 → 核查润色 | 长报告、复杂策划 |
| **自我反思（Critique）** | 先出初稿，再以挑剔视角审查漏洞 | 重要邮件、代码审查、高风险决策 |
| **元提示词（Meta-Prompt）** | 让 AI 先帮你设计并优化提示词模板 | 不知如何描述需求、沉淀复用模板 |

参考延伸：[Anthropic Prompt Engineering 总览](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) 与 [IBM Prompt Engineering 技巧](https://www.ibm.com/think/topics/prompt-engineering-techniques)。

## 四、AI Agent（智能体）专项系统课程总结

普通聊天模型只能“回答”，AI Agent 则给大模型装上了工具、记忆和循环执行能力，让它能观察环境、调用工具、看返回结果并继续下一步。

### 1. 核心组件与四种设计模式

- **核心组件**：大脑（LLM）、规划（Planning）、工具（Tools / Function Calling）、记忆与检索（Memory & RAG）、观察与反馈循环（Agent Loop）。
- **ReAct（边想边做）**：思考 → 调工具 → 看结果循环，最通用。
- **Plan-and-Solve（先规划再执行）**：先拆出完整步骤清单，再逐项执行。
- **Reflection / Metacognition（反思与元认知）**：执行后自我检查挑错并迭代修改。
- **Multi-Agent（多智能体协作）**：常见 Handoffs（交接控制权）与 Agent-as-Tool（主控统一调度子 Agent）两种协作方式，参考 [OpenAI Agents SDK 文档](https://openai.github.io/openai-agents-python/)。

### 2. 核心协议速查：Function Calling、MCP、A2A、Skills

| 协议/机制 | 解决什么问题 | 一句话类比 |
| --- | --- | --- |
| **Function Calling** | 让模型按严格参数格式提出“我要调哪个函数” | 给模型一份菜单，让它按规范点菜 |
| **MCP（Model Context Protocol）** | 统一模型/Agent 如何连接外部工具和数据源 | AI 世界的标准 USB 接口 |
| **A2A（Agent-to-Agent）** | 解决不同框架/厂商的 Agent 之间如何通信与协作 | 智能体之间的对讲与分工协议 |
| **Skills（技能包）** | 把专项指南/脚本打包，平时不占上下文，按需加载 | 给 Agent 准备的专业工具手册 |

### 3. 上下文工程、安全与评估

- **上下文工程**：把指令、任务、RAG 证据、历史摘要与格式分区放置；长对话采用 Trimming（裁剪旧轮次）或 Compression（摘要压缩）。
- **安全底线**：不可逆操作（删文件、发邮件、付款、改库）必须保留人工确认（Human-in-the-Loop）；外部网页/邮件内容要防提示词注入（Prompt Injection）。
- **可观测性与评估**：记录每步工具调用、耗时、Token 与报错（Tracing），用固定测试集客观评估。

详细模式讲解、Python 虚拟环境与最小代码教程，见子文档：[02_AI_Agent_核心模式与Python上手教程](./docs/02-agent-python.md)。

## 五、实操三大方向直达指南

1. **MCP 工具接入**：了解 `stdio` / `Streamable HTTP` / `SSE` 传输方式、命令行添加与 JSON 写法、以及常见报错排查 → 打开 [03_MCP_协议配置与接入实操详解](./docs/03-mcp-setup.md)（官方参考：[MCP 官方文档](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-client)、[Google Antigravity MCP 文档](https://antigravity.google/docs/mcp/)）。
2. **低代码自动化搭建**：零代码/少代码用 Dify、Coze、n8n 搭知识库助手与定时自动化工作流，以及 Dify + n8n 串联 → 打开 [04_低代码平台实操（Dify_Coze_n8n全步骤）](./docs/04-lowcode-dify-coze-n8n.md)。
3. **本地 AI CLI 与离线模型**：在 Windows 11 PowerShell 下用 Gemini CLI 等终端 Agent 操作本地项目、避开 API Key 鉴权坑、DeepSeek Harness（dsh）完整使用样例、或用 Foundry Local / Ollama 离线运行小模型 → 打开 [05_本地AI_CLI工具与离线模型入门](./docs/05-local-cli-dsh.md)。

## 六、权威开源课程对照表

| 阶段目标 | 推荐仓库 | 特点 |
| --- | --- | --- |
| **零基础懂 AI 全貌** | [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 21 节课（Python/TS），覆盖 LLM、提示词、RAG、函数调用、低代码、安全与 LLMOps |
| **系统学 AI Agent（英文）** | [microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) | 18 节课，覆盖设计模式、Tool Use、RAG、MCP/A2A、上下文工程、记忆、Browser Use 与本地 Agent |
| **边做边学三大框架（带认证）** | [huggingface/agents-course](https://github.com/huggingface/agents-course) | 实战 smolagents、LlamaIndex、LangGraph，含评测排行榜 |
| **中文系统掌握 Agent** | [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 16 章，从零手写范式到低代码、框架、MCP、Agentic-RL 与综合案例 |
| **中文进阶工程设计** | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | 10 章，专注 Agent Loop、容错、上下文预算、长期记忆、自进化与沙盒电脑 |
| **查行业案例找灵感** | [ashishpatel26/500-AI-Agents-Projects](https://github.com/ashishpatel26/500-AI-Agents-Projects) | 500+ 行业用例与开源实现索引 |
| **Notebook 从入门到生产** | [NirDiamant/GenAI_Agents](https://github.com/NirDiamant/GenAI_Agents) / [agents-towards-production](https://github.com/NirDiamant/agents-towards-production) | 50+ 可运行教程，覆盖从入门机器人到 Docker/FastAPI/MCP 生产部署 |
| **深入大模型底层原理（可选）** | [datawhalechina/happy-llm](https://github.com/datawhalechina/happy-llm) | 中文开源，从 Transformer 讲到手写并训练小参数模型 |

## 七、四周轻量学习路线

1. **第 1 周**：打开子文档 01，把四要素模板和防幻觉技巧用到真实学习、读论文和写邮件中，沉淀 5–10 个常用模板。
2. **第 2 周**：打开子文档 05，熟悉至少一种本地 CLI Agent 或离线小模型（如 Foundry Local / Ollama），理解订阅与 API Key 通道区别。
3. **第 3 周**：打开子文档 04，在 Coze、Dify 或 n8n 里亲手搭出 1 个知识库问答或定时汇总流程。
4. **第 4 周**：打开子文档 02、03 和 06，用 Python 跑通第一个带工具调用的 Agent，并尝试接入 1 个本地或远程 MCP 工具。
