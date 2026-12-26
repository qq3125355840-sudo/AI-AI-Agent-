# 02 AI Agent 核心模式与 Python 上手教程

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](../README.md)

本篇带你把 AI Agent 的概念真正拆开看懂，并在 Windows 11（PowerShell，附 macOS/Linux 差异说明）下跑通第一个带工具调用的 Python Agent 环境。

## 一、核心概念一次理清：Workflow vs. Agent vs. Multi-Agent

| 形态 | 控制权在谁手里 | 核心特点 | 典型例子 |
| --- | --- | --- | --- |
| **Workflow（工作流）** | 开发者写死的流程图 | 步骤固定、可预测、成本稳定 | 每天定时抓新闻 → 摘要 → 发消息 |
| **Single Agent（单智能体）** | 大模型动态决定下一步 | 通过“思考 → 调工具 → 看反馈”循环完成开放任务 | 自己搜索查资料并整理带引用的报告 |
| **Multi-Agent（多智能体）** | 多个专业化 Agent 分工协作 | 常见 **Handoffs（交接控制权）** 和 **Agent-as-Tool（主控把子 Agent 当工具调用）** 两种模式 | 研究员 + 写手 + 审稿人协作写稿 |

**关键区别**（参考 [OpenAI Agents SDK 文档](https://openai.github.io/openai-agents-python/)）：**Handoffs** 适合对话式分流（例如客服把账单问题转交给财务 Agent）；**Agent-as-Tool（Manager 中心调度）** 适合分析任务，主控 Agent 始终掌握全局并在最后统一汇总结果。

## 二、Agent 四大设计模式运转步骤

### 1. ReAct（边想边做）

1. **Thought（思考）**：分析当前信息够不够回答用户问题。
2. **Action（行动）**：决定调用哪个工具、传入什么参数（JSON 格式）。
3. **Observation（观察）**：程序真正执行工具后，把结果塞回对话历史。
4. **循环迭代**：重复上述 3 步，直到模型认为信息足够并输出最终答案（或达到最大轮次上限 `MAX_TURNS`）。

### 2. Plan-and-Solve（先规划再执行）

先让模型把大目标拆成步骤 1/2/3/4 清单，然后按清单逐项执行并在每步结束后更新状态。适合目标明确、依赖顺序清晰的任务（如生成完整项目方案）。

### 3. Reflection（反思与元认知）

在初稿或代码生成后，再让同一或另一个评估视角按检查清单（正确性、边界条件、完整性）打分挑错，有问题就回炉修改，直到通过或达到重试上限。

### 4. Multi-Agent 编排

- **并行分发**：主控 Agent 同时把 3 个独立子问题交给 3 个子 Agent 去查，大幅节省等待时间。
- **串行流水线**：上一个 Agent 的输出作为下一个 Agent 的输入（例如：大纲 Agent → 初稿 Agent → 润色 Agent）。

## 三、上下文工程与记忆管理实操要点

随着 Agent 循环次数增加，对话历史会迅速膨胀。实战中最常用的 3 个控制手段：

1. **上下文分区模板**：在 System Prompt 中固定划分 `[Role & Rules]`、`[Task]`、`[Evidence / RAG]`、`[Memory / History]`、`[Output Format]` 五个区块。
2. **Context Trimming（裁剪）**：只保留最近 N 轮完整消息，丢弃更早的无关内容；优点是零额外延迟、不引入摘要误差，缺点是可能忘记早期的约束。
3. **Context Compression（压缩/摘要）**：当轮次超过阈值时，把早期对话摘要成一段“已确认事实与决策”，同时原样保留最近几轮对话和工具返回。

## 四、Windows 11（PowerShell）Python Agent 快速上手步骤

### 第 1 步：检查 Python 版本并创建独立虚拟环境

打开 PowerShell（macOS/Linux 打开终端），运行以下命令检查环境并初始化虚拟环境：

```powershell
python --version
python -m venv .venv
```

激活虚拟环境：

- **Windows PowerShell**：运行 `.venv\Scripts\Activate.ps1`（如提示禁止运行脚本，可先执行 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`）
- **macOS / Linux**：运行 `source .venv/bin/activate`

### 第 2 步：安装轻量 Agent 框架（二选一入门）

推荐新手先从轻量 SDK 体验“定义工具 + Agent 循环”：

- **OpenAI Agents SDK**：`pip install openai-agents`
- **Hugging Face smolagents**：`pip install smolagents`

### 第 3 步：配置环境变量（切勿把密钥写死在代码里）

- **Windows PowerShell 临时设置（仅当前窗口有效）**：`$env:OPENAI_API_KEY="你的API_Key"`
- **macOS / Linux**：`export OPENAI_API_KEY="你的API_Key"`
- **长期项目规范**：推荐使用 `.env` 文件配合 `python-dotenv`，并把 `.env` 加入 `.gitignore` 防止密钥泄露。

### 第 4 步：理解最小可运行 Agent 代码结构

用 OpenAI Agents SDK 举例，一个带自定义工具的最小 Agent 只需三块（工具定义、Agent 实例化、运行循环）：

```python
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

### 第 5 步：加一道安全护栏与上限控制

- **设置调用上限**：限制最大工具调用轮次，防止模型陷入死循环消耗大量 Token。
- **人工确认机制（Human-in-the-Loop）**：对删文件、发邮件、修改数据库等有副作用的工具，在执行前加入人工确认提示。
- **日志追踪（Tracing）**：在关键步骤打印或记录 Tracing 日志，清晰查看模型实际传给工具的参数和返回值。

## 五、推荐跟着练的开源课程路线

- **入门概念 + 实战（英文）**：[microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners)（18 节课，涵盖设计模式、RAG、MCP/A2A、本地 Agent）
- **免费体系课 + 认证（英文）**：[huggingface/agents-course](https://github.com/huggingface/agents-course)（实战 smolagents、LlamaIndex、LangGraph）
- **中文从零到一**：[datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)（16 章，手写范式 + 框架 + 综合案例）
- **生产级进阶**：[NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 与 [langchain-ai/langchain-academy](https://github.com/langchain-ai/langchain-academy)

返回总目录：[AI 与 AI Agent 实用学习指南（总览与实操导航）](../README.md)
