<a id="top"></a>

# AI 与 AI Agent 实用学习指南（总览与实操导航）

本指南涵盖通用大模型使用、提示词工程、AI Agent 核心机制与协议（Function Calling / MCP / A2A / Skills）、低代码平台（Dify / Coze / n8n）及本地 CLI / 离线模型，帮助你系统掌握从日常对话到工具自动化的全部核心用法。本文件为完整单页版，已将 6 篇实操详解全部合并在下方，点击目录链接即可页面内直达对应章节。内容整合自微软、Hugging Face、Datawhale、Anthropic 等开源课程。

## 主目录与内容说明

| 章节 | 内容说明 | 
| ----- | ----- | 
| **一、全局认知：AI 的四种使用层级** | 对比直接对话、知识增强、低代码工作流与 AI Agent 的适用边界 | 
| **二、通用大模型（LLM）使用基础** | 讲解 Token、上下文窗口、推理模型差异、能力边界与防幻觉习惯 | 
| **三、AI 提示词（Prompt Engineering）核心技巧** | 总结万能四要素模板与八大高频进阶提示词技巧 | 
| **四、AI Agent（智能体）专项系统课程总结** | 梳理核心组件、四种设计模式、核心协议对比、上下文工程与安全评估 | 
| **五、实操三大方向直达指南** | 索引 MCP 接入、低代码自动化与本地 CLI / 离线模型三篇详细教程 | 
| **六、权威开源课程对照表** | 汇总微软、Hugging Face、Datawhale、NirDiamant 等主流 GitHub 仓库 | 
| **七、四周轻量学习路线** | 给出按周推进的实操上手顺序 | 

## 实操详解快速导航（页内跳转）

| 编号与主题 | 页内直达 | 包含的详细实操内容 | 
| ----- | ----- | ----- | 
| **01 通用大模型与提示词工程** | [01\_通用大模型与提示词工程实操详解](#doc-01) | Token/上下文/推理模型参数、四步提问法、差/好提示词对比、10 套完整可复制模板 | 
| **02 AI Agent 核心模式与 Python** | [02_AI_Agent\_核心模式与Python上手教程](#doc-02) | Workflow vs. Agent 对比、ReAct/Plan-and-Solve/Reflection/Multi-Agent、上下文裁剪与压缩、Windows 11 Python 虚拟环境与最小代码 | 
| **03 MCP 协议配置与接入** | [03_MCP\_协议配置与接入实操详解](#doc-03) | stdio/Streamable HTTP/SSE 对比、CLI 一键添加与 JSON 配置示例、验证与排障表、安全底线 | 
| **04 低代码平台（Dify / Coze / n8n）** | [04\_低代码平台实操（Dify_Coze_n8n全步骤）](#doc-04) | Dify 6 步建 Agent 与知识库、Coze 5 步建 Bot、n8n 7 步工作流（含 Docker 与 Session ID 排错）、Dify + n8n 串联 | 
| **05 本地 AI CLI 与离线模型** | [05\_本地AI_CLI工具与离线模型入门](#doc-05) | Windows 11 CLI 终端 Agent 安装与 API Key 鉴权避坑、DeepSeek Harness（dsh）完整使用样例、Foundry Local / Ollama 离线运行与安全清单 | 
| **06 Gemini / ChatGPT / DeepSeek Harness MCP 教程** | [06_Gemini与ChatGPT_Windows端MCP连接调用详解](#doc-06) | ChatGPT Windows 桌面端、Google Antigravity / Gemini CLI（含 AutoCAD 示例）、Gemini Custom Apps 及 DeepSeek Harness（dsh）MCP 连接调用全步骤 | 

## 一、全局认知：AI 的四种使用层级

从简单到复杂，日常与工作中的 AI 使用方式可以分为四个层级：

| 层级 | 核心方式 | 你需要做什么 | 典型场景 | 
| ----- | ----- | ----- | ----- | 
| **L1 直接对话** | 网页端聊天、问答、改写、翻译 | 写清楚提示词，提供背景和约束 | 查资料、写邮件、润色文章、头脑风暴、学习答疑 | 
| **L2 知识与结构化增强** | 上传文档、联网搜索、RAG、JSON/表格输出 | 提供参考材料，限制回答边界和格式 | 精读 PDF/论文、核对材料、整理笔记、批量提数据 | 
| **L3 工作流与低代码** | 固定步骤编排（Dify、Coze、n8n） | 把任务拆成“输入 → 检索 → 生成 → 发送”节点 | 定时新闻摘要、知识库问答、表单自动处理 | 
| **L4 AI Agent（智能体）** | 接上工具、记忆和规划循环，多步自主执行 | 定义目标、权限边界、可用工具与验收标准 | 深度研究报告、终端改代码排障、跨应用协作 | 

核心原则：能用单次提示词解决的，不用复杂工作流；能用确定性工作流解决的，不轻易上全自主 Agent。复杂度越高，调试成本、耗费和出错风险也越高。

## 二、通用大模型（LLM）使用基础

* **核心机制（直觉版）**：大模型通过上下文预测下一个 Token 生成回复，语言流畅但有概率编造错误事实（幻觉）。上下文窗口装得越满，越容易遗忘中间约束。

* **普通模型 vs. 推理模型**：普通对话模型速度快，部分 API 支持调节 `temperature` 控制随机性；推理模型会在回答前做内部思考，适合数学、编程与复杂规划，许多现代推理模型 API 不再使用 `temperature`，而是改用推理强度与输出上限控制。

* **主要能力边界**：文本处理、代码辅助与排障、多模态（看图/图表/语音/图像编辑）、联网与深度研究、本地终端 Agent 与离线小模型。

* **防幻觉三个习惯**：（1）把原文/PDF 给 AI 并限制“仅依据材料回答，未提及写未提及”；（2）允许它回答“不确定”；（3）涉及关键数字、日期、代码接口和法规时自己复核原始来源。

详细参数说明、提问流程与 10 套可直接复制的模板，见子文档：[01\_通用大模型与提示词工程实操详解](#doc-01)。

## 三、AI 提示词（Prompt Engineering）核心技巧

好提示词的原则是：**具体胜过抽象，结构胜过长段散文。**

### 1. 万能四要素

* **角色/视角（Role）**：希望 AI 用什么专业身份或受众视角回答。

* **任务（Task）**：明确动词（总结、对比、提取、改写、挑错）。

* **背景与材料（Context/Data）**：贴上原文、目标读者和禁止臆造等约束。

* **输出格式（Format）**：指定表格、要点列表、JSON、Markdown 或邮件正文。

### 2. 八大高频技巧速查

| 技巧 | 核心用法 | 适用场景 | 
| ----- | ----- | ----- | 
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

* **核心组件**：大脑（LLM）、规划（Planning）、工具（Tools / Function Calling）、记忆与检索（Memory & RAG）、观察与反馈循环（Agent Loop）。

* **ReAct（边想边做）**：思考 → 调工具 → 看结果循环，最通用。

* **Plan-and-Solve（先规划再执行）**：先拆出完整步骤清单，再逐项执行。

* **Reflection / Metacognition（反思与元认知）**：执行后自我检查挑错并迭代修改。

* **Multi-Agent（多智能体协作）**：常见 Handoffs（交接控制权）与 Agent-as-Tool（主控统一调度子 Agent）两种协作方式，参考 [OpenAI Agents SDK 文档](https://openai.github.io/openai-agents-python/)。

### 2. 核心协议速查：Function Calling、MCP、A2A、Skills

| 协议/机制 | 解决什么问题 | 一句话类比 | 
| ----- | ----- | ----- | 
| **Function Calling** | 让模型按严格参数格式提出“我要调哪个函数” | 给模型一份菜单，让它按规范点菜 | 
| **MCP（Model Context Protocol）** | 统一模型/Agent 如何连接外部工具和数据源 | AI 世界的标准 USB 接口 | 
| **A2A（Agent-to-Agent）** | 解决不同框架/厂商的 Agent 之间如何通信与协作 | 智能体之间的对讲与分工协议 | 
| **Skills（技能包）** | 把专项指南/脚本打包，平时不占上下文，按需加载 | 给 Agent 准备的专业工具手册 | 

### 3. 上下文工程、安全与评估

* **上下文工程**：把指令、任务、RAG 证据、历史摘要与格式分区放置；长对话采用 Trimming（裁剪旧轮次）或 Compression（摘要压缩）。

* **安全底线**：不可逆操作（删文件、发邮件、付款、改库）必须保留人工确认（Human-in-the-Loop）；外部网页/邮件内容要防提示词注入（Prompt Injection）。

* **可观测性与评估**：记录每步工具调用、耗时、Token 与报错（Tracing），用固定测试集客观评估。

详细模式讲解、Python 虚拟环境与最小代码教程，见子文档：[02_AI_Agent\_核心模式与Python上手教程](#doc-02)。

## 五、实操三大方向直达指南

1. **MCP 工具接入**：了解 `stdio` / `Streamable HTTP` / `SSE` 传输方式、命令行添加与 JSON 写法、以及常见报错排查 → 打开 [03_MCP\_协议配置与接入实操详解](#doc-03)（官方参考：[MCP 官方文档](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-client)、[Google Antigravity MCP 文档](https://antigravity.google/docs/mcp/)）。

2. **低代码自动化搭建**：零代码/少代码用 Dify、Coze、n8n 搭知识库助手与定时自动化工作流，以及 Dify + n8n 串联 → 打开 [04\_低代码平台实操（Dify_Coze_n8n全步骤）](#doc-04)。

3. **本地 AI CLI 与离线模型**：在 Windows 11 PowerShell 下用 Gemini CLI 等终端 Agent 操作本地项目、避开 API Key 鉴权坑、DeepSeek Harness（dsh）完整使用样例、或用 Foundry Local / Ollama 离线运行小模型 → 打开 [05\_本地AI_CLI工具与离线模型入门](#doc-05)。

## 六、权威开源课程对照表

| 阶段目标 | 推荐仓库 | 特点 | 
| ----- | ----- | ----- | 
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

<a id="doc-01"></a>

## 01 通用大模型与提示词工程实操详解

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

本篇是“通用大模型（LLM）与提示词工程”的详细动手教程，带你从日常网页对话到 API 参数、防幻觉精读、多轮提示词链和全套高频模板，一次掌握几乎所有跟 AI 高效沟通的方法。

### 一、大模型核心参数与模型选择（避坑版）

使用网页端或调用 API 时，你只需要重点理解 4 个概念：

* **Token（词元）**：模型读和写文本的基本计费/长度单位。中文通常 1 个汉字约 0.5–1.5 个 Token，英文约 1 个单词 1.3 个 Token。

* **Context Window（上下文窗口）**：单次对话中模型能同时看到的总信息量（系统指令 + 对话历史 + 上传文件 + 输出）。塞得越满，模型越容易漏掉中间的约束条件。

* **Temperature（温度）与 Top-p**：用于普通对话模型控制随机性。提取数据、写代码、做事实问答时调低（0.0–0.3）；头脑风暴、创意写作时调高（0.7–1.0）。

* **普通对话模型 vs. 推理模型**：根据微软 [generative-ai-for-beginners 变更说明](https://github.com/microsoft/generative-ai-for-beginners) 提示，许多现代推理模型（如 GPT-5 系列）在 API 中不再支持 `temperature` / `top_p`，而是改用 `max_completion_tokens` / `max_output_tokens` 和推理强度（reasoning）控制；平时简单翻译、摘要优先用普通模型（更快更省钱），复杂数学推导、代码排障和多步规划再切到推理模型。

### 二、让回答质量翻倍的四步提问工作流

当你遇到一个稍微复杂的任务时，不要指望一句话就拿到完美答案，按下面 4 步推进：

1. **明确目标与边界**：用“角色 + 任务 + 背景/材料 + 输出格式”四要素写第一条提示词。

2. **隔离指令与材料**：只要有大段原文、报错日志或草稿，就用 XML 标签（如 `<text>...</text>`）或三引号包起来，防止模型把原文里的句子误当成新指令。

3. **要求分步或先澄清**：任务模糊时，先加一句“先不要急着给完整方案，列出还需要向我确认的 3–5 个问题”；任务需要逻辑推理时，加一句“先分步分析推理过程，再给出最终结论”。

4. **迭代挑刺与收敛**：拿到初稿后不要手动从头改，直接追问：“站在挑剔读者的角度，指出上面回答里最弱的 3 个点并给出修改后的完整版本。”

### 三、常见 AI 场景操作演示（差提示词 vs. 好提示词）

| 场景 | 差提示词（常见问题） | 好提示词（可直接复用） | 
| ----- | ----- | ----- | 
| **读长 PDF / 论文** | 帮我总结这篇 PDF（容易泛泛而谈或编造未提及数据） | 请仅依据上传的 PDF 回答，材料没提到的写“未提及”。依次输出：核心问题、研究方法、3 条关键数据结论、作者自述局限性。 | 
| **改写邮件** | 帮我把这封邮件改专业点（语气太夸张或擅自增删事实） | 请将 `<draft>` 改写为礼貌简洁的邮件，收件人是导师，必须保留“下周三下午 2 点”和“附件 PDF”，只输出一版正文与建议主题。 | 
| **查代码报错** | 这代码报错了怎么改（缺环境信息和改动边界） | 环境是 Windows 11 + Python 3.12。报错见 `<error>`，相关代码见 `<code>`。请先说直接原因，再给改动最小的修复代码并逐行解释。 | 
| **批量提信息** | 把这段会议记录整理一下（格式随意、漏项） | 从 `<text>` 中提取“决策事项 / 负责人 / 截止日期”，未提及填 `N/A`，直接输出 Markdown 表格，不要多余开场白。 | 

### 四、高频提示词模板库（完整版，复制替换 `[...]` 即可）

#### 模板 1：费曼学习法拆解新概念

```
请用零基础本科生也能听懂的语言解释 [概念名称]。请按以下结构输出：
1. 一句话核心直觉（附一个生活类比）
2. 它的 3 个关键组成或工作步骤
3. 一个最常见的误解及纠正
4. 给我出 2 道小测题（先不要给答案，等我回答后再批改）

```

#### 模板 2：严格防幻觉论文/文档精读

```
请仅依据 <text> 标签内的材料回答，未提及的内容直接写“材料未提及”，不要用外部知识补全：
1. 研究/文档想解决什么核心问题？
2. 使用了什么方法或实验设计？
3. 关键数据与结论是什么？
4. 材料提到的局限性或未解决问题有哪些？
<text>
（在此粘贴原文或上传文件）
</text>

```

#### 模板 3：职业/校园邮件定稿

```
请将下面草稿改写为一封礼貌、清晰、精炼的邮件。
- 收件人身份：[教授 / 导师 / 同事 / 客户]
- 期望语气：[正式得体 / 简洁直接 / 温和委婉]
- 必须保留的信息：[时间 / 链接 / 请求事项]
只给我一版可直接发送的正文（含建议主题行），不要解释修改过程。

<draft>
（粘贴草稿）
</draft>

```

#### 模板 4：Few-shot（少样本）固定风格改写

```
请学习下面两段示例的表达节奏和用词风格，然后把 <input> 改写成相同风格，保持原意不变：
示例 1：[原文] -> [目标风格版本]
示例 2：[原文] -> [目标风格版本]
<input>
（待改写内容）
</input>

```

#### 模板 5：报错定位与最小修改

```
我在运行 [操作系统 / 语言 / 框架] 时遇到以下报错。请按顺序回答：
1. 报错的直接原因是什么？
2. 最可能的 2–3 个触发场景
3. 给出改动最小的修复代码，并说明改了哪一行、为什么这么改
<error>
（粘贴完整报错）
</error>
<code>
（粘贴相关代码）
</code>

```

#### 模板 6：代码审查（Code Review）

```
请扮演资深工程师审查下面的代码，重点检查：逻辑 Bug、边界条件、性能瓶颈、安全隐患和可读性问题。输出为表格，列为：严重程度（高/中/低）、位置、问题描述、修改建议。
<code>
（粘贴代码）
</code>

```

#### 模板 7：非结构化文本转表格 / JSON

```
请从 <text> 中提取以下字段：[字段1、字段2、字段3]。若文中未提供某个字段，统一填 N/A。请直接输出合法的 [JSON / Markdown 表格]，不要附加多余开场白或解释。
<text>
（粘贴原文）
</text>

```

#### 模板 8：方案对比与决策权衡

```
我正在 [选项 A]、[选项 B]、[选项 C] 之间做选择，我的核心约束是 [预算 / 时间 / 目标]。请用表格对比它们在关键维度上的优缺点，并明确指出“在什么前提下选哪个最合适”，最后列出我还需要补查的 2 个关键事实。

```

#### 模板 9：反方辩手 / 挑错审查（Critique）

```
下面是我计划执行的方案。请你假设这个方案 3 个月后失败了，从最挑剔的角度倒推可能的原因、被我忽略的隐藏假设和执行风险，并给出对应的预防措施。
<plan>
（粘贴方案）
</plan>

```

#### 模板 10：元提示词（让 AI 帮你写提示词）

```
我想让 AI 帮我完成 [任务描述]，目标受众是 [受众]，常见痛点是 [输出太泛 / 格式乱 / 容易编造]。请为我设计一套可复用的高质量提示词模板（包含角色、任务、输入分隔符、约束和输出格式），并说明使用时需要我填入哪些变量。

```

### 五、参考延伸阅读

* [Anthropic Prompt Engineering 总览](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)

* [IBM Prompt Engineering 技巧](https://www.ibm.com/think/topics/prompt-engineering-techniques)

* [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners)

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

[返回顶部目录](#top)

<a id="doc-02"></a>

## 02 AI Agent 核心模式与 Python 上手教程

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

本篇带你把 AI Agent 的概念真正拆开看懂，并在 Windows 11（PowerShell，附 macOS/Linux 差异说明）下跑通第一个带工具调用的 Python Agent 环境。

### 一、核心概念一次理清：Workflow vs. Agent vs. Multi-Agent

| 形态 | 控制权在谁手里 | 核心特点 | 典型例子 | 
| ----- | ----- | ----- | ----- | 
| **Workflow（工作流）** | 开发者写死的流程图 | 步骤固定、可预测、成本稳定 | 每天定时抓新闻 → 摘要 → 发消息 | 
| **Single Agent（单智能体）** | 大模型动态决定下一步 | 通过“思考 → 调工具 → 看反馈”循环完成开放任务 | 自己搜索查资料并整理带引用的报告 | 
| **Multi-Agent（多智能体）** | 多个专业化 Agent 分工协作 | 常见 **Handoffs（交接控制权）** 和 **Agent-as-Tool（主控把子 Agent 当工具调用）** 两种模式 | 研究员 + 写手 + 审稿人协作写稿 | 

**关键区别**（参考 [OpenAI Agents SDK 文档](https://openai.github.io/openai-agents-python/)）：**Handoffs** 适合对话式分流（例如客服把账单问题转交给财务 Agent）；**Agent-as-Tool（Manager 中心调度）** 适合分析任务，主控 Agent 始终掌握全局并在最后统一汇总结果。

### 二、Agent 四大设计模式运转步骤

#### 1. ReAct（边想边做）

1. **Thought（思考）**：分析当前信息够不够回答用户问题。

2. **Action（行动）**：决定调用哪个工具、传入什么参数（JSON 格式）。

3. **Observation（观察）**：程序真正执行工具后，把结果塞回对话历史。

4. **循环迭代**：重复上述 3 步，直到模型认为信息足够并输出最终答案（或达到最大轮次上限 `MAX_TURNS`）。

#### 2. Plan-and-Solve（先规划再执行）

先让模型把大目标拆成步骤 1/2/3/4 清单，然后按清单逐项执行并在每步结束后更新状态。适合目标明确、依赖顺序清晰的任务（如生成完整项目方案）。

#### 3. Reflection（反思与元认知）

在初稿或代码生成后，再让同一或另一个评估视角按检查清单（正确性、边界条件、完整性）打分挑错，有问题就回炉修改，直到通过或达到重试上限。

#### 4. Multi-Agent 编排

* **并行分发**：主控 Agent 同时把 3 个独立子问题交给 3 个子 Agent 去查，大幅节省等待时间。

* **串行流水线**：上一个 Agent 的输出作为下一个 Agent 的输入（例如：大纲 Agent → 初稿 Agent → 润色 Agent）。

### 三、上下文工程与记忆管理实操要点

随着 Agent 循环次数增加，对话历史会迅速膨胀。实战中最常用的 3 个控制手段：

1. **上下文分区模板**：在 System Prompt 中固定划分 `[Role & Rules]`、`[Task]`、`[Evidence / RAG]`、`[Memory / History]`、`[Output Format]` 五个区块。

2. **Context Trimming（裁剪）**：只保留最近 N 轮完整消息，丢弃更早的无关内容；优点是零额外延迟、不引入摘要误差，缺点是可能忘记早期的约束。

3. **Context Compression（压缩/摘要）**：当轮次超过阈值时，把早期对话摘要成一段“已确认事实与决策”，同时原样保留最近几轮对话和工具返回。

### 四、Windows 11（PowerShell）Python Agent 快速上手步骤

#### 第 1 步：检查 Python 版本并创建独立虚拟环境

打开 PowerShell（macOS/Linux 打开终端），运行以下命令检查环境并初始化虚拟环境：

```
python --version
python -m venv .venv

```

激活虚拟环境：

* **Windows PowerShell**：运行 `.venv\Scripts\Activate.ps1`（如提示禁止运行脚本，可先执行 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`）

* **macOS / Linux**：运行 `source .venv/bin/activate`

#### 第 2 步：安装轻量 Agent 框架（二选一入门）

推荐新手先从轻量 SDK 体验“定义工具 + Agent 循环”：

* **OpenAI Agents SDK**：`pip install openai-agents`

* **Hugging Face smolagents**：`pip install smolagents`

#### 第 3 步：配置环境变量（切勿把密钥写死在代码里）

* **Windows PowerShell 临时设置（仅当前窗口有效）**：`$env:OPENAI_API_KEY="你的API_Key"`

* **macOS / Linux**：`export OPENAI_API_KEY="你的API_Key"`

* **长期项目规范**：推荐使用 `.env` 文件配合 `python-dotenv`，并把 `.env` 加入 `.gitignore` 防止密钥泄露。

#### 第 4 步：理解最小可运行 Agent 代码结构

用 OpenAI Agents SDK 举例，一个带自定义工具的最小 Agent 只需三块（工具定义、Agent 实例化、运行循环）：

```
from agents import Agent, Runner, function_tool

@function_tool
def multiply(a: float, b: float) -> float:
    return a * b

agent = Agent(
    name="MathHelper",
    instructions="遇到乘法计算时，必须调用 multiply 工具，不要心算。",
    tools=[multiply],
)

result = Runner.run_sync(agent, "请计算 7.814 乘以 103.892")
print(result.final_output)

```

#### 第 5 步：加一道安全护栏与上限控制

* **设置调用上限**：限制最大工具调用轮次，防止模型陷入死循环消耗大量 Token。

* **人工确认机制（Human-in-the-Loop）**：对删文件、发邮件、修改数据库等有副作用的工具，在执行前加入人工确认提示。

* **日志追踪（Tracing）**：在关键步骤打印或记录 Tracing 日志，清晰查看模型实际传给工具的参数和返回值。

### 五、推荐跟着练的开源课程路线

* **入门概念 + 实战（英文）**：[microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners)（18 节课，涵盖设计模式、RAG、MCP/A2A、本地 Agent）

* **免费体系课 + 认证（英文）**：[huggingface/agents-course](https://github.com/huggingface/agents-course)（实战 smolagents、LlamaIndex、LangGraph）

* **中文从零到一**：[datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)（16 章，手写范式 + 框架 + 综合案例）

* **生产级进阶**：[NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 与 [langchain-ai/langchain-academy](https://github.com/langchain-ai/langchain-academy)

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

[返回顶部目录](#top)

<a id="doc-03"></a>

## 03 MCP（Model Context Protocol）协议配置与接入实操详解

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

本篇手把手讲解 MCP（模型上下文协议）的架构、三种传输方式、JSON 配置文件写法、命令行添加步骤（覆盖 Windows 11 PowerShell 与 macOS/Linux）以及最常见的排障方法。

### 一、MCP 是什么？三句话讲透架构

* **统一开放标准**：MCP 是一个统一的开放标准，用来连接 AI 客户端（Host/Client，如 Claude Code、Claude Desktop、Antigravity 等）和外部工具/数据源（MCP Server，如本地文件系统、GitHub、数据库、搜索服务）。

* **Client–Server 交互流程**：客户端启动或连接 Server → 完成握手并读取可用工具列表 → 对话时模型决定调用哪个工具 → 客户端执行请求并把 JSON 结果返回给模型。

* **核心复用优势**：优势在于“**写一次、到处复用**”——同一个 MCP Server 可以接入不同支持 MCP 的客户端，而不用为每个工具单独写胶水代码。

### 二、三种传输方式对比

| 传输方式 | 运行位置 | 常见认证方式 | 适用场景与说明 | 
| ----- | ----- | ----- | ----- | 
| **stdio** | 本地子进程（由客户端拉起） | 环境变量（`--env` 或 `env` 字段） | 本地文件系统、Git、个人脚本、命令行工具；低延迟，是**本地默认模式** | 
| **Streamable HTTP** | 远程/云端服务器（URL） | OAuth 2.0（推荐）或 Bearer Token 请求头 | 连接云端 SaaS、企业 API 或托管 MCP 服务，是目前**远程标准方式** | 
| **SSE** | 远程服务器 | OAuth 2.0 或请求头 | 早期兼容方案，正逐步被 Streamable HTTP 取代，部分新客户端不再支持 | 

### 三、接入 MCP Server 的环境准备（Windows 11 PowerShell 为例）

在终端中先检查你需要的运行环境是否已在系统 PATH 中：

```
node -v
npx -v
python --version

```

* 大多数社区现成的本地 MCP Server 通过 `npx` 启动（需要 **Node.js 18+**）。

* 用 Python 写的 MCP Server 通常推荐使用 `uv`（参考 [MCP 官方 Build Client 文档](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-client)）。

* 如果只是接入远程 Streamable HTTP MCP Server，一般不需要本地安装 Node.js 或 Python。

### 四、两种最常用的配置方法

#### 方法 A：命令行一键添加（推荐新手）

1. **添加本地 stdio 文件系统工具**（以 Claude Code 为例，注意 `--` 后面跟实际启动命令）：

```
claude mcp add fs -- npx -y @modelcontextprotocol/server-filesystem C:\Users\你的用户名\Documents

```

（macOS / Linux 把路径换成 `/Users/你的用户名/Documents` 或实际目录）

2. **带环境变量和项目作用域**（只在当前项目目录生效，避免污染全局且不把 Token 写死进文件）：

```
claude mcp add my-server --scope project --env API_TOKEN=$env:API_TOKEN -- npx -y 你的MCP包名

```

3. **添加远程 Streamable HTTP 或 GitHub 服务**（如使用 Antigravity CLI 可参考 [Google Antigravity MCP 文档](https://antigravity.google/docs/mcp/)，也支持应用内 **Plugins > MCP Servers** 图形界面添加）：

```
agy mcp add -e GITHUB_PERSONAL_ACCESS_TOKEN=你的令牌 github -- npx -y @modelcontextprotocol/server-github

```

#### 方法 B：手动编辑 JSON 配置文件

不同客户端的配置文件路径常见为：

* **项目级**：项目根目录下的 `.mcp.json`（或工作区 `.agents/mcp_config.json`）

* **全局级**：用户目录下的 `mcp_config.json`（例如 `~/.gemini/config/mcp_config.json`）或 Claude Desktop 对应的配置文件

**本地 stdio Server 标准 JSON 结构示例：**

```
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

```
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

### 五、验证连接与调用工具 4 步检查

1. **重启或刷新**客户端的 MCP 连接。

2. 在会话中输入 `/mcp`（或打开 IDE/应用中的 **MCP Servers** 管理面板），确认目标 Server 状态为**已连接**，并检查它暴露出的工具列表。

3. 若服务器使用 OAuth 认证，点击 **Authenticate** 按提示在浏览器完成授权并回填授权码。

4. 用自然语言发起测试提问，例如：“*帮我列出 Documents 文件夹下最近修改的文件*”。首次调用时客户端通常会弹出审批提示，确认工具名和参数无误后再点允许。

### 六、常见报错与排障清单

| 常见现象 | 可能原因 | 解决方法 | 
| ----- | ----- | ----- | 
| **ENOENT / 找不到命令** | Node.js、npx、Python 或 uv 不在系统 PATH 中，或安装后未重启终端 | 重新安装或检查 PATH；重启 PowerShell / IDE 后再试 | 
| **JSON 解析失败** | 配置文件里多了尾随逗号，或 Windows 路径使用了单反斜杠 | 用正斜杠 `/` 或双反斜杠 `\\`，并用编辑器检查 JSON 语法 | 
| **首次连接很慢/超时** | npx 首次下载包及初始化服务通常需要数十秒 | 耐心等待首次初始化（通常不超过 30 秒） | 
| **401 / 403 认证失败** | Token 过期、环境变量未生效或缺少对应权限 | 重新生成/授权 Token，确认权限范围足够 | 
| **模型老选错工具** | 同时接入了太多无关的 MCP Server，工具描述塞满上下文 | 只启用当前项目真正用到的 **1–3 个** MCP Server | 

### 七、安全底线（必看）

* **严禁泄露密钥**：绝对不要把带有真实 API Key / Token 的 `.mcp.json` 提交到公开 GitHub 仓库。

* **保留高危操作审批**：对涉及删除文件、发送邮件、修改线上数据库、发起付款的工具，保持默认的人工确认（Ask）模式，不要随意开启全局自动放行。

* **最小作用域原则**：涉及某个具体项目的数据源，优先设为 `project` 作用域而不是全局作用域。

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

[返回顶部目录](#top)

<a id="doc-04"></a>

## 04 低代码平台实操（Dify / Coze / n8n 全步骤）

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

本篇覆盖三大最常用低代码 AI 平台的完整上手步骤：Dify（强知识库与 Agent 大脑）、Coze（零门槛中文助手）和 n8n（强跨应用工作流自动化），并说明怎么把 Dify 和 n8n 串联起来。

### 一、三平台分工选型速查表

| 平台 | 核心强项 | 最适合的场景 | 部署方式 | 
| ----- | ----- | ----- | ----- | 
| **Dify** | 可视化 Agent、RAG 知识库、多模型切换（支持 600+ LLM） | 私有文档问答、客服知识库、带检索与工具的对话应用 | 云端版或开源自托管（Docker） | 
| **Coze（扣子）** | 零门槛中文界面、插件生态丰富、多渠道一键发布 | 快速做个人学习助手、写作 Bot、轻量原型演示 | 主要为云端托管 | 
| **n8n** | 强工作流自动化、500+ 应用集成（Slack、Google Workspace、邮件、数据库等） | 定时任务、Webhook 触发、跨系统流转并嵌入 AI Agent 节点 | 云端版或开源自托管（Docker） | 

**选型口诀**：只想快速体验对话机器人选 **Coze**；要做高质量私有文档 RAG 问答选 **Dify**；要连接多个软件做定时/事件触发自动化选 **n8n**。

### 二、Dify 搭建第一个 AI Agent（完整 6 步）

参考 [Dify 官方 Agent 入门指南](https://dify.ai/blog/build-your-first-agent-in-dify)：

1. **新建 Agent**：登录 Dify，进入 Agents，点击 Create → Create from Blank，给 Agent 起名（例如“资料研究助手”）。

2. **选择模型并配置 API Key**：在模型设置里选择你要使用的模型（OpenAI、Gemini、Claude 或本地 Ollama 模型等）并填写凭证。

3. **编写系统指令（Instructions）**：明确写清角色、职责、规则和输出格式。示例：
   “你是我的资料研究助手。收到宽泛问题时先给出研究计划；比较方案时最多列 5 个选项；对可能变化的信息必须附带来源链接，没有依据的直接说明未提及。”

4. **添加工具（Tools）**：在 Tools 区点击 Add，从 Marketplace 搜索并添加搜索或插件工具；若工具要求 API Key，点击授权填入后保存。

5. **挂载知识库（可选 RAG）**：如果你有 PDF、Markdown 或学习笔记，进入“知识库”上传文档完成分段与向量索引，再回到 Agent 里勾选该知识库，让回答严格基于你的材料。

6. **预览测试与发布**：用 3 类问题测试（信息极少的宽泛问题、需要最新信息的问题、存在两个冲突约束的问题），在预览模式观察调用过程是否符合预期。没问题后即可发布为网页应用、嵌入网页或生成 API。

### 三、Coze（扣子）搭建第一个助手 Bot（完整 5 步）

1. **注册并创建 Bot**：打开 Coze 工作空间，点击“创建 Bot”，填写名称与简介。

2. **编写人设与回复逻辑**：用“角色 + 任务 + 约束 + 输出格式”写进左侧系统提示词，尽量分点写清楚“必须做什么 / 不要做什么”。

3. **添加插件与工作流**：在中间栏按需加入联网搜索、阅读网页、文档解析或自定义插件；如果任务步骤固定（例如“抓网页 → 摘要 → 翻中文 → 生成表格”），建一个 Workflow 节点串起来会比纯靠模型自由发挥更稳定。

4. **添加知识库（可选）**：上传常见问答、课程资料或表格，设置按段落切分，让 Bot 回答时优先检索知识库。

5. **调试与发布**：在右侧预览区多轮测试边界问题，确认无误后点击“发布”，可按需要选择发布渠道。

### 四、n8n 搭建第一个 AI Agent 工作流（完整 7 步）

参考 [n8n 新手工作流指南](https://workflows.so/blog/n8n-workflows-a-beginners-guide-to-building-your-first-automation)：

1. **准备运行环境（云端或 Windows 11 Docker）**：

   * **最省事**：直接注册 n8n Cloud 免费试用。

   * **本地免费自托管**：先安装并启动 Docker Desktop（Windows 11 默认使用 WSL2 后端），在 PowerShell 中运行以下命令：

```
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n

```

看到启动完成后，打开浏览器访问 `http://localhost:5678` 创建管理员账号。

2. **新建 Workflow 并添加触发器（Trigger）**：点击 Create Workflow，点 Add first step，练习阶段选 Manual Trigger 或 Chat Trigger；做每天定时任务可选 Schedule Trigger（如每天 7:00）。

3. **添加 AI Agent 节点**：点击右侧 `+` 号，选择 AI → AI Agent 节点并连在触发器后面。打开节点填写 System Message（角色与边界）。

4. **绑定模型与 Credentials（凭证）**：在 AI Agent 节点底部的 Model 插槽选择模型提供商（如 OpenAI、Gemini、Anthropic 等），点击 Create New Credential 粘贴 API Key 并保存。**不要把 API Key 写死在普通文本字段里**。

5. **挂载记忆节点（Memory）**：在 Memory 插槽选择 Simple Memory 并设置上下文窗口长度（如最近 5–10 轮）。**注意**：如果用聊天测试时报错 `Error in sub-node 'Simple Memory': No session ID found`，需要在触发器/聊天测试中确保传入有效的 Session ID，或使用 Chat Trigger 节点直接发起对话。

6. **挂载工具节点（Tools）**：在 Tool 插槽至少连一个工具，例如：

   * **Calculator**（避免大模型算错数学）

   * **HTTP Request**（调用任意外部 REST API）

   * **Vector Store Tool**（接入 Qdrant / Pinecone 或内置向量库做 RAG）

   * **邮件 / Slack / Telegram 通知节点**

7. **试运行与上线**：点击 Open Chat 或 Execute Workflow，观察画布上数据流向和哪个节点高亮执行。全部跑通后，打开右上角 Active 开关。

### 五、进阶组合：把 Dify 和 n8n 串联起来

当你需要“高质量的私有知识库/多轮推理”+“复杂的定时触发与跨软件通知”时，推荐组合架构：

1. 在 **Dify** 中把做好的 RAG Agent 或知识库问答应用发布为 API，拿到 API Endpoint 和 API Key。

2. 在 **n8n** 中配置 Schedule Trigger / Webhook / 邮件触发器 → 连接 HTTP Request 节点调用 Dify API → 把返回的结果写入表格/数据库或推送到聊天软件。

### 六、低代码避坑清单

* **凭证安全**：不要把密钥写进提示词或公开分享的 Workflow JSON 中，务必走平台的 Credentials 管理器。

* **灰度测试**：涉及发送外部邮件、群消息或写数据库的流程，先发给自己测试账号确认格式正确，再切到 Active 正式运行。

* **导入重绑**：在 n8n 里导出备份或导入别人的工作流 JSON 时，直接在画布 `Ctrl+V` 粘贴后，记得逐个重新绑定自己的 Credentials。

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

[返回顶部目录](#top)

<a id="doc-05"></a>

## 05 本地 AI CLI 工具与离线模型入门

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

除了网页端聊天和低代码平台，现代 AI 最高效的用法之一是在本地终端（CLI）直接让 AI 帮你读文件夹、改代码、跑命令，或者在本机完全离线运行轻量模型。本篇以 Windows 11（PowerShell）为主，兼顾 macOS/Linux 说明。

### 一、三类本地 AI 使用方式对比

| 类型 | 代表工具 | 算力/模型在哪 | 最适合什么场景 | 
| ----- | ----- | ----- | ----- | 
| 云端 API 驱动的终端 Agent | Gemini CLI、Claude Code、DeepSeek Harness 等 | 云端大模型 API（按量计费或订阅授权） | 检查本地文件夹、跨文件写/改代码、解释报错、接 MCP 自动化 | 
| 本地离线小模型（SLM） | Ollama、Microsoft Foundry Local | 完全在你自己的电脑（CPU/GPU） | 隐私敏感资料处理、断网离线使用、低成本本地开发测试 | 
| 本地图形化 Agent 工作台 | Dify（Docker）、n8n（Docker） | 可接云端 API 也可接本地 Ollama | 可视化拖拽编排、知识库问答与定时自动化 | 

### 二、本地 AI CLI 工具通用安装与鉴权流程（Windows 11 PowerShell）

#### 第 1 步：检查 Node.js 与网络环境

大多数 CLI 工具通过 `npm` / `npx` 分发。打开 PowerShell 检查：

```
node -v
npm -v

```

如提示找不到命令，先安装 Node.js LTS（安装后重启 PowerShell）。若处于代理网络环境下，请确认终端能正常访问目标 API 域名（如遇超时或 SSL 报错，优先检查代理配置或 TUN 模式）。

#### 第 2 步：安装与启动（通用思路）

* 通过全局安装或 `npx` 直接运行对应 CLI 工具，进入你想让 AI 协助的**具体项目文件夹**后再启动，而不是在系统盘根目录或整个用户主目录启动，这样既更安全也能避免无关文件干扰上下文。

* 例如：

```
cd C:\Projects\my-demo
gemini

```

（实际命令名称以你安装的 CLI 官方文档为准。）

#### 第 3 步：认证方式的常见坑（必看）

* 区分“网页端会员订阅”**与**“API Key 计费”：很多 AI 服务的网页端会员权益与开发者 API Key 鉴权是相互独立的通道。如果使用 API Key 认证，需要确保填入的是对应开发者控制台签发的有效 Key。

* 常见报错 `API_KEY_INVALID`：

  1. Key 复制时多带了空格、换行或引号。

  2. 环境变量名写错，或修改环境变量后没有新开 PowerShell 窗口。

  3. 当前账号下该 Key 已被禁用、过期或未开通对应 API 权限。

* **推荐做法**：不要把 API Key 写死在代码或公开仓库里，用环境变量或工具自带的安全登录命令配置。

#### 第 4 步：日常高频用法与安全习惯

1. **只读探索**：让 AI “先浏览这个目录结构，用 5 条要点总结每个主要文件的作用，不要修改任何文件”。

2. **小步修改 + 审批**：让 AI 修改文件或运行终端命令前，保持人工确认（逐条检查 diff 再放行）。

3. **善用上下文控制**：任务切换时开启新会话或清空旧历史，避免无关日志拖慢响应和浪费 Token。

4. **接入 MCP**：需要让终端 Agent 操作外部工具或数据库时，参考 [03_MCP\_协议配置与接入实操详解](#doc-03)。

### 三、本地离线模型运行入门（以 Foundry Local / Ollama 为例）

参考微软 [ai-agents-for-beginners 课程环境说明](https://microsoft.github.io/ai-agents-for-beginners/00-course-setup/)：

#### 方式 A：Microsoft Foundry Local（Windows 11）

1. 在 PowerShell 用 `winget` 安装（macOS 可用 `brew install foundrylocal`）：

```
winget install Microsoft.FoundryLocal

```

2. 查看可用模型并下载运行轻量模型：

```
foundry model list
foundry model run phi-4-mini

```

3. **接入代码框架**：Foundry Local 会启动兼容 OpenAI 格式的本地接口，可以把支持 OpenAI 兼容端点的 Agent 框架（如 Microsoft Agent Framework）直接指向本地模型地址运行。

#### 方式 B：Ollama（跨平台常用）

* 安装后可通过简单的命令行拉取并运行开源小模型，同时提供本地 HTTP 接口供 Dify、n8n 或 Python 脚本直接调用，非常适合用来测试提示词和学习 RAG 流程而不产生 API 费用。

### 四、DeepSeek Harness（dsh）完整使用样例

[DeepSeek Harness（dsh）](https://github.com/deepseek-ai/deepseek-harness) 是 DeepSeek 开源的 Agent 运行框架（MIT 协议，基于 Cordis “一切皆插件”架构）。它本身不是模型，而是一个可接入 DeepSeek、OpenAI、Anthropic 或任意 OpenAI 兼容 API（含本地 Ollama）的本地 Agent 工作台，提供 Web UI、桌面端、命令行 headless 模式、插件系统与 MCP 支持。

#### 1. 环境准备与快速启动（Windows 11 PowerShell）

* 版本要求：需要 **Node.js `^22.19.0` 或 `>=24.0`**（最常见启动失败原因就是 Node 版本不够）。检查版本：

```
node -v

```

* 直接运行（免全局安装）或全局安装后启动：

```
npx @deepseek-ai/dsh web

```

（若想长期使用 `dsh` 命令，可先运行 `npm install -g @deepseek-ai/dsh`，再执行 `dsh web`；插件安装依赖 `pnpm`，需要时运行 `npm install -g pnpm`。）

* 默认会在浏览器打开 `http://127.0.0.1:3080`（若端口冲突可加 `--port 8080`）。

* 全本地离线联动 Ollama（可选）：如果已安装 Ollama，也可尝试官方联动命令 `ollama launch dsh`。

#### 2. 首次打开 Web UI 必做的 3 步（少一步会无法发消息）

1. **配置模型（Settings → Models）：**

   * 可填入 DeepSeek API Key，也可点击 Add model provider 选择 OpenAI、Anthropic、Kimi、GLM 或自定义 OpenAI 兼容接口（填入 Base URL、API Key 和模型 ID）。

   * 保存后立即生效，无需重启；密钥会保存在本机 `$DSH_HOME/.credentials.yaml`（默认 `~/.dsh`）。

2. **选择工作区（Choose workspace）：**

   * **关键坑点**：新打开的 Web UI 默认没有选中工作区，输入框会处于锁定状态，必须先添加并选中一个项目文件夹才能发消息。

3. **发送第一条只读测试指令：**
   “Summarize this repository and identify its main packages.”（或中文：“先总结这个文件夹的目录结构和各主要文件的作用，不要修改任何文件。”）

#### 3. 四个典型使用样例

* **样例 1：代码排障闭环（读文件 → 跑测试 → 修复 → 验证）**

  在包含测试的 Python 项目工作区中发送：

  “在这个工作区运行 pytest。找出测试失败的根本原因，做改动最小的修复，然后重新运行 pytest 并展示最终结果。”

  打开界面上的 Trajectory 面板，可以逐步看到 Agent 读取文件、执行命令、修改代码和重跑验证的完整工具调用轨迹。

* **样例 2：联网搜索（内置能力）**

  使用 DeepSeek API 时，Harness 已内置网页搜索能力，无需额外配置即可发送：

  “Search the web for the latest open-source AI agent frameworks and summarize the top 3 with sources.”

  在 Trajectory 中可确认它实际调用了 `web_search` 工具。

* **样例 3：命令行无界面（Headless）单次运行（适合脚本 / 批处理）**

```
dsh --profile headless "run the tests and summarize any failures"

```

（常用模式还有 `dsh --profile acp` 供编辑器对接、`dsh --profile sdk` 供 Python SDK 调用，以及 `dsh plugin --profile web add <插件包名>` 安装插件。）

* **样例 4：在 dsh 中接入 MCP 工具**

  **方式 A（原生插件配置）**：挂载 `@deepseek-ai/dsh-mcp-client` 插件，支持 `stdio`（本地进程）和 `streamable-http`（远程 URL）两种传输方式，配置好后工具会以 `mcp__<serverName>__<toolName>` 的命名自动注册（注：内置客户端仅传静态 headers，若远程服务需 OAuth 须先完成授权再填入 token）。示例（YAML 片段，接入本地 GitHub MCP）：

```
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

#### 4. 使用 DeepSeek Harness 的三个避坑提示

* **Node.js 版本不足**：报错先查 `node -v`，升级到 `22.19+` 或 `24+`。

* **凭证文件勿泄露**：`~/.dsh/.credentials.yaml` 存有明文 API Key；若项目目录内存在 `.dsh/`，务必把它加入 `.gitignore`。

* **留意开发预览版变化**：dsh 目前仍处 Developer Preview 阶段，部分插件或配置字段可能随版本调整，升级前建议备份配置。

#### 延伸参考

* [DeepSeek Harness 官方仓库](https://github.com/deepseek-ai/deepseek-harness)

* [DeepSeek Harness 用户指南（Web UI）](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/index.md)

* [DataCamp: DeepSeek Harness Tutorial](https://www.datacamp.com/tutorial/deepseek-harness)

* [Composio: Connect MCP Servers to DeepSeek Harness](https://composio.dev/content/how-to-connect-mcp-servers-to-deepseek-harness)

### 五、给新手的本地 AI 工具安全检查清单

* 绝不在系统关键目录（如 `C:\Windows`）以管理员权限让 AI 自动执行批量删除/修改命令。

* 使用任何第三方 CLI 或社区 MCP 工具前，先看清仓库来源、Star 数与所需权限。

* 涉及私人文档或账号凭证时，优先用“只读 + 人工审批”，必要时切换到本地离线模型处理。

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

[返回顶部目录](#top)

<a id="doc-06"></a>

## 06 Gemini、ChatGPT 与 DeepSeek Harness Windows 端 MCP 连接调用教程（以 AutoCAD 为例）

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

本篇手把手讲解如何在 Windows 11 环境下，将 MCP Server 接入 **ChatGPT Windows 桌面应用**、**Gemini 生态（Google Antigravity / Gemini CLI 与 Gemini Custom Apps）** 以及 **DeepSeek Harness（dsh）**，并以开源社区的 **AutoCAD MCP** 为核心实操示例。

### 一、先看清一个关键前提：本地 stdio vs. 远程 HTTPS

不同客户端能连接的 MCP 类型不一样，提前看懂这张表可以少走很多弯路：

| 客户端 | 能否直连本地 stdio（如 AutoCAD） | 能否连远程 Streamable HTTP（HTTPS） | 配置入口 | 
| ----- | ----- | ----- | ----- | 
| **ChatGPT Windows 桌面应用（含 Codex）** | 支持 | 支持 | `Settings → MCP servers → Add server` | 
| **ChatGPT 网页版** | 不直接支持（需通过 Secure MCP Tunnel） | 支持（不同套餐权限不同） | `Plugins → + → Add custom MCP server` | 
| **Google Antigravity 桌面端 / CLI（agy）** | 支持 | 支持 | `Plugins → Installed → MCP Servers` 或 `mcp_config.json` | 
| **Gemini CLI** | 支持 | 支持 | `~/.gemini/settings.json` 或项目 `.gemini/settings.json` | 
| **Gemini 个人版 Custom Apps（Web/App）** | 不支持（无法访问本机 localhost） | 支持（需满足账号/地区等条件） | `Settings → Connected Apps → Custom apps` | 
| **DeepSeek Harness（dsh）** | 支持 | 支持 | `cordis.patch.yml`（`@deepseek-ai/dsh-mcp-client`）或 `Settings → MCP` 插件 | 

**关键结论**：AutoCAD MCP 通过 Windows 本机 COM/ActiveX 或文件 IPC 驱动本机 AutoCAD，属于本地 `stdio` 服务。因此它可以直接接入 ChatGPT Windows 桌面应用、Google Antigravity、Gemini CLI 以及 DeepSeek Harness（dsh）；但无法直接填进只接受公网 HTTPS URL 的 Gemini 个人版 Custom Apps。

### 二、前置准备：在 Windows 11 准备好 AutoCAD MCP 示例

社区目前常用的 Windows AutoCAD MCP 开源实现有：

* [thurdevv/acad-mcp](https://github.com/thurdevv/acad-mcp)：通过 Windows COM/ActiveX 驱动**完整版 AutoCAD**（不支持 AutoCAD LT），支持绘图、修改、图层、批量处理等，提供 `uvx acad-mcp` 启动方式，每次写入可单步 `Ctrl+Z` 撤销。

* [U-C4N/Autocad-MCP](https://github.com/U-C4N/Autocad-MCP)：Windows 下可接完整版 AutoCAD，无 AutoCAD 时也支持用 `ezdxf` 离线读写 DXF。

* [puran-water/autocad-mcp](https://github.com/puran-water/autocad-mcp)：通过 File IPC 方式支持 AutoCAD LT 2024+ 与完整版 AutoCAD。

以下统一以最简洁的 **`uvx acad-mcp`** 为例演示（以完整版 AutoCAD 为前提）：

1. 安装 `uv`（如尚未安装），打开 PowerShell 执行并检查版本：

```
uv --version
uvx --version

```

2. 先在 Windows 上手动打开**完整版 AutoCAD** 并打开一张测试用 DWG 图纸，**不要将 AutoCAD 最小化**（可以放在其他窗口后面）。

3. 先拿一张**备份测试图纸**做实验，不要直接在重要工程原图上试写操作。

**注**：如果你电脑上没有安装 AutoCAD，也可以把下面所有配置里的启动命令替换成任意本地 `stdio` MCP（例如文件读写工具 `npx -y @modelcontextprotocol/server-filesystem C:/Users/你的用户名/Documents`）跑通完全相同的流程。

### 三、ChatGPT Windows 桌面应用连接与调用 AutoCAD MCP

参考 [ChatGPT MCP 连接指南](https://peliqan.io/blog/chatgpt-mcp/) 与 [OpenAI 官方自定义 MCP 文档](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)：

#### 步骤 1：添加本地 MCP Server

1. 打开新版 **ChatGPT Windows 桌面应用**（集成 Chat、Work 与 Codex，MCP 配置与 Codex CLI / 扩展共享）。

2. 进入 **Settings → MCP servers**。

3. 点击 **Add server**。

4. 填写配置项：

   * **Name**：`autocad`（便于对话中识别）

   * **Transport（传输类型）**：选择 **STDIO**（连接本地进程）

   * **Command（启动命令）**：`uvx`

   * **Args（参数）**：`acad-mcp`

   * **可选环境变量（Env）**：`ACAD_MCP_LANG=en`（或按仓库说明设置）

5. 保存后点击 **Restart**（如界面提示重启应用，完全退出并重新打开）。

#### 步骤 2：验证连接与调用

1. 新建对话，在输入框输入 `/mcp` 查看当前已连接的服务器列表，确认 `autocad` 显示为已连接。

2. 先用**只读命令**测试连接是否正常：“检查当前打开的 AutoCAD 图纸状态，统计图纸里的图层、图块和对象数量，不要做任何修改。”

3. 确认读操作正常后，再测试简单的绘图操作（用测试图纸）：“新建红色图层 `TEST_WALL`，在原点附近画一个 4000×3000 的矩形，并告诉我执行结果。”

4. 写入或修改操作完成后，切回 AutoCAD 查看效果；不满意时可直接在 AutoCAD 按 `Ctrl+Z` 撤销。

**补充说明**：如果你用的是 **ChatGPT 网页版**（如企业/教育/Pro 套餐支持自定义 MCP 插件），需要在 **Plugins → + → Add custom MCP server** 中填写公网 HTTPS MCP 地址（或通过 OpenAI Secure MCP Tunnel 转发私网服务），无法直接填 `uvx acad-mcp`。

### 四、Gemini Windows 端连接与调用 MCP（两条路径）

#### 路径 A：接入本地 AutoCAD MCP（Google Antigravity / Gemini CLI）

因为 AutoCAD MCP 是本地 `stdio` 服务，在 Google 生态中需要通过 **Google Antigravity（桌面端 / agy CLI）** 或 **Gemini CLI** 来接入：

1. **Google Antigravity 桌面端 / CLI**（参考 [Google Antigravity MCP 文档](https://antigravity.google/docs/mcp/)）：

   * **图形界面**：打开 **Plugins → Installed → MCP Servers**（或编辑器侧边面板 `...` → MCP Servers → Manage MCP Servers → View raw config）。

   * **编辑全局配置**：打开 `~/.gemini/config/mcp_config.json`（或项目工作区 `.agents/mcp_config.json`），加入以下配置：

```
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

* **CLI 快速添加方式**：在 PowerShell 运行：

```
agy mcp add autocad -- uvx acad-mcp

```

* 在会话中输入 `/mcp` 检查 `autocad` 是否已连接并显示工具列表，然后即可用自然语言让它读取/绘制测试图纸（默认处于 Ask 审批模式，执行前会请你确认）。

2. **Gemini CLI**（适用于仍使用付费 API Key / Vertex AI / Code Assist Standard & Enterprise 授权的账号，参考 [Gemini CLI 设置指南](https://www.harshthummar.in/blog/gemini-cli-setup-guide)）：

   * 打开用户配置 `~/.gemini/settings.json`（Windows 路径通常是 `C:\Users\你的用户名\.gemini\settings.json`）或项目根目录 `.gemini\settings.json`。

   * 写入同样的 `mcpServers` 节点：

```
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

* 保存后重启 `gemini`，在交互窗口输入 `/mcp` 查看连接状态与工具清单，再用同样先读后写的提示词测试。

#### 路径 B：Gemini 个人版 App / 网页版接入远程 MCP（Custom Apps）

如果你使用消费级 **Gemini App / gemini.google.com**，它目前只支持通过 **URL 接入远程 HTTPS MCP**（需要满足官方条件：个人 Google 账号、年满 18 岁、美国地区、英文界面、开启 Gemini History）：

1. 在 Gemini 网页端打开 **Settings → Connected Apps → Custom apps**（或部分界面为 **Customize → Connectors → Custom**）。

2. 填入你的远程 MCP Server 的公网 HTTPS URL（例如 `https://你的远程MCP地址/mcp`），点击下一步。

3. 如服务器需要 OAuth 登录，在弹出的授权页完成登录并同意授权。

4. 在弹窗中确认同步到的工具列表，点击 **Connect** 完成绑定。

5. **调用技巧**：在新对话中先输入 **`@连接器名称`**（例如 `@Termalin` 或你起的名字），再写任务指令；否则模型可能不会主动触发该自定义 MCP 工具。

### 五、DeepSeek Harness（dsh）连接与调用 MCP 教程

[DeepSeek Harness（dsh）](https://github.com/deepseek-ai/deepseek-harness) 原生内置 MCP 客户端插件 `@deepseek-ai/dsh-mcp-client`，支持 **`stdio`（本地进程）** 和 **`streamable-http`（远程 URL）** 两种传输方式，且与所用模型无关（DeepSeek / OpenAI / Anthropic / 本地 Ollama 均可复用同一套 MCP 配置）。

#### 方法 A：原生插件 YAML 配置（官方推荐，适合固定服务）

参考 [Composio: Connect MCP Servers to DeepSeek Harness](https://composio.dev/content/how-to-connect-mcp-servers-to-deepseek-harness)：

1. **打开配置文件**：找到你对应 profile 的 patch 文件（一般位于 `$DSH_HOME/profiles/web/cordis.patch.yml`，默认 `$DSH_HOME` 为 `~/.dsh`，Windows 路径通常为 `C:\Users\你的用户名\.dsh\profiles\web\cordis.patch.yml`）。

2. **添加本地 stdio MCP Server**（示例 1：接入本机 AutoCAD MCP；每个插件实例对应一个 Server，`serverName` 必须唯一）：

```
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

```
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
| ----- | ----- | ----- | ----- | 
| `serverName` | 两者通用 | 是 | 工具命名空间（1–32 位字母/数字/下划线/短横线），必须唯一 | 
| `transport` | 两者通用 | 是 | `stdio` 或 `streamable-http` | 
| `command` / `args` / `env` / `cwd` | `stdio` | `command` 必填 | 启动命令、参数数组、环境变量及工作目录 | 
| `url` / `headers` | `streamable-http` | `url` 必填 | 远程 MCP 端点 URL 与鉴权请求头 | 
| `toolCallTimeoutMs` | 两者通用 | 否 | 单次工具调用超时时间（毫秒），默认 `60000` | 
| `failOnStartupError` | 两者通用 | 否 | 启动失败是否阻断整个 dsh，默认 `false` | 
| `reconnect.enabled` | 两者通用 | 否 | 断线自动重连开关，默认 `true` | 

5. **重启并验证工具注册**：

   * 重启 `dsh web`，确认配置无语法报错。

   * 命令行检查 MCP 配置是否已加载（PowerShell 可使用）：

```
dsh web --dump-config | Select-String -Pattern "mcp" -Context 0,3

```

（macOS / Linux 可用 `dsh web --dump-config | grep -A3 mcp`）

6. **在 Web UI 中调用 MCP 工具**：

   * 打开 `http://127.0.0.1:3080`，选好工作区后直接用自然语言提问。

   * 所有已挂载的 MCP 工具会自动以 **`mcp__<serverName>__<toolName>`** 的格式注册（例如 `mcp__autocad__*`）。

   * 调用时打开 **Trajectory** 面板即可看到实际调用的工具名、输入参数与返回 JSON；如涉及修改文件或执行写入，按权限策略在界面点确认放行。

#### 方法 B：使用可视化管理插件 dsh-mcp-manager（支持 GUI + OAuth）

如果你不想手改 YAML，或需要连接的远程 MCP 必须走浏览器 OAuth（PKCE + 动态客户端注册），可以安装社区插件 [hyqhyq3/dsh-mcp-manager](https://github.com/hyqhyq3/dsh-mcp-manager)（Windows 10/11 下会自动通过 `cmd.exe` 启动 stdio 命令，解决 `npx`/`uvx` 等 `.cmd` 垫片找不到的问题）：

1. 确认已安装 `pnpm`，在 PowerShell 执行插件安装（安装前注意核查插件与当前 dsh 版本的兼容范围）：

```
dsh plugin --profile web add dsh-mcp-manager

```

（若提示包名或需从 GitHub 安装，以该仓库 README 的最新安装命令为准。）

2. 重启 `dsh web`，打开浏览器进入 **Settings → MCP**。

3. 点击 **＋ Add MCP server**：

   * `Scope` 选择 Global（全部工作区）或 Workspace（仅当前工作区，配置写入 `.dsh/dshmm/mcp.json`）。

   * `Type` 选择 HTTP（支持 OAuth / 静态 Token 环境变量 / 无鉴权）或 stdio（填 command、args、env、cwd）。

4. 保存后 stdio 服务会自动拉起并连接；如需 OAuth，按界面引导在浏览器完成授权回调即可。

5. 可在页面顶部开启 `On-demand MCP tool calls`（按需加载工具调用），避免同时挂载太多 MCP 时撑满上下文窗口。

### 六、常见问题排查（Windows 11 专属）

| 现象 | 常见原因 | 解决方法 | 
| ----- | ----- | ----- | 
| **提示找不到 uvx** | 未安装 uv 或安装后未重启终端/桌面应用 | 安装 uv 后检查 PowerShell 中 `uvx --version`，完全退出并重启 ChatGPT / Antigravity / Gemini CLI | 
| **AutoCAD 连接失败或超时** | 使用了 AutoCAD LT（不支持 COM）、AutoCAD 未启动或被最小化 | 确认使用完整版 AutoCAD 并打开一张 DWG 图纸，取消窗口最小化；如用 LT 版可改用 `puran-water/autocad-mcp` 的 File IPC 方案 | 
| **JSON 配置保存后不生效** | 尾随逗号、单反斜杠转义错误，或未重启客户端 | Windows 路径改用 `/` 或 `\\`；保存前校验 JSON 语法并完全退出客户端重启 | 
| **工具已连上但对话不调用** | 权限未放行、连接器太多导致上下文混乱，或 Gemini Custom Apps 未用 `@` 指定 | 在聊天里先输入 `/mcp` 检查状态；Gemini Custom Apps 务必在提示词开头 `@连接器名称` | 
| **误改重要图纸** | 直接在原图上测试写操作 | 始终先在副本图纸上测试，先跑只读统计再跑绘图/修改，必要时在 AutoCAD 里 `Ctrl+Z` 撤销 | 

### 七、延伸参考

* [thurdevv/acad-mcp（GitHub）](https://github.com/thurdevv/acad-mcp)

* [U-C4N/Autocad-MCP（GitHub）](https://github.com/U-C4N/Autocad-MCP)

* [puran-water/autocad-mcp（GitHub）](https://github.com/puran-water/autocad-mcp)

* [OpenAI Help: Connecting custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

* [Google Antigravity MCP Docs](https://antigravity.google/docs/mcp/)

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](#top)

[返回顶部目录](#top)
