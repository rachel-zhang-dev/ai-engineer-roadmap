# Agent 框架对比

> 2026 年主流的 Agent 框架,你只需要深入掌握 1-2 个。

## TL;DR

- **新手 → 生产**: 直接学 **LangGraph**(LangChain 出品,主流)
- **多 Agent 协作**: 学 **AutoGen**(微软)或 **CrewAI**
- **个人项目轻量**: **OpenAI Assistants API** 或 **直接 function calling**

---

## 1. LangGraph ⭐⭐⭐⭐⭐ (主推)

### 简介

- **出品**: LangChain 团队
- **核心思想**: 把 Agent 表达成**图(Graph)**
  - Node = 一个步骤(LLM 调用 / 工具调用 / 自定义函数)
  - Edge = 步骤之间的流转
  - State = 在节点间传递的状态

### 优点

- ✅ 工业级稳定性
- ✅ 可视化调试(LangSmith 集成)
- ✅ 支持人类介入、回滚、checkpoint
- ✅ 文档详尽

### 缺点

- ⚠️ 抽象层多,学习曲线 1-2 周

### 例子

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, Annotated, Sequence
from langchain_core.messages import BaseMessage

class State(TypedDict):
    messages: Annotated[Sequence[BaseMessage], add_messages]

def call_model(state):
    return {"messages": [model.invoke(state["messages"])]}

def should_continue(state):
    if state["messages"][-1].tool_calls:
        return "tools"
    return END

workflow = StateGraph(State)
workflow.add_node("agent", call_model)
workflow.add_node("tools", ToolNode(tools))
workflow.set_entry_point("agent")
workflow.add_conditional_edges("agent", should_continue)
workflow.add_edge("tools", "agent")

app = workflow.compile()
```

### 学习资源

- [LangGraph 官方教程](https://langchain-ai.github.io/langgraph/)
- LangChain Academy 的 LangGraph 课程(免费)
- 油管搜索 "LangGraph tutorial"

---

## 2. AutoGen ⭐⭐⭐⭐ (Multi-agent 之王)

### 简介

- **出品**: 微软
- **核心思想**: 多个 Agent 用"对话"协作

### 优点

- ✅ Multi-agent 最成熟
- ✅ 内置对话模式
- ✅ 微软研究院出品,有学术背景

### 缺点

- ⚠️ 文档不如 LangChain
- ⚠️ 跑起来比较"慢"(多个 Agent 反复对话)
- ⚠️ 2024 大改了一次架构,旧代码可能不能跑

### 例子

```python
import autogen

config = {"model": "gpt-4o", "api_key": "..."}

assistant = autogen.AssistantAgent(
    name="Coder",
    llm_config=config,
)

user_proxy = autogen.UserProxyAgent(
    name="User",
    human_input_mode="NEVER",
    code_execution_config={"work_dir": "coding"},
)

user_proxy.initiate_chat(
    assistant,
    message="写一个 Python 脚本计算斐波那契数列"
)
```

### 学习资源

- [microsoft.github.io/autogen](https://microsoft.github.io/autogen/)

---

## 3. CrewAI ⭐⭐⭐⭐ (Multi-agent 易学)

### 简介

- **核心思想**: 模拟"团队",有角色、有任务、有流程
- 比 AutoGen 易学

### 优点

- ✅ 概念直观(Agent / Task / Crew)
- ✅ 上手快(半天)
- ✅ Yaml 配置友好

### 例子

```python
from crewai import Agent, Task, Crew

researcher = Agent(
    role="Researcher",
    goal="Find latest news on AI",
    backstory="...",
    tools=[search_tool]
)

writer = Agent(
    role="Writer",
    goal="Write a blog post",
    backstory="...",
)

task1 = Task(description="Search top 3 AI news", agent=researcher)
task2 = Task(description="Write blog based on research", agent=writer)

crew = Crew(agents=[researcher, writer], tasks=[task1, task2])
result = crew.kickoff()
```

### 学习资源

- [docs.crewai.com](https://docs.crewai.com/)

---

## 4. OpenAI Assistants API / Swarm ⭐⭐⭐

### Assistants API

- **出品**: OpenAI
- **特点**: 不用自己写循环,OpenAI 全部托管
- **缺点**: 黑盒、贵、只能用 OpenAI 模型

### Swarm(2024 年 OpenAI 实验项目)

- **特点**: 极简的 Multi-agent 框架
- **状态**: 实验性,不建议生产用,但代码值得读

---

## 5. 直接 Function Calling(不用框架)

### 适合场景

- 简单任务(单轮工具调用)
- 想最大控制
- 不想引入框架学习成本

### 例子

```python
from openai import OpenAI
import json

client = OpenAI()

tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get weather",
        "parameters": {...}
    }
}]

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "What's the weather?"}],
    tools=tools
)

# 自己处理 tool call 循环
if response.choices[0].message.tool_calls:
    for tool_call in response.choices[0].message.tool_calls:
        # 执行工具
        # 把结果传回去
        ...
```

### 缺点

- 多轮逻辑要自己写
- 错误处理要自己写
- 复杂场景就乱了

---

## 6. 其他值得知道的

| 框架 | 特点 | 推荐度 |
|---|---|---|
| **LlamaIndex Agents** | RAG-first 的 agent | ⭐⭐⭐ |
| **Pydantic AI** | 类型安全,新兴 | ⭐⭐⭐ |
| **Atomic Agents** | 极简,模块化 | ⭐⭐ |
| **AgentBench** | 评估框架 | ⭐⭐(评估用) |
| **PocketFlow** | 中文社区流行 | ⭐⭐ |
| **MetaGPT** | 国产,模拟软件公司 | ⭐⭐⭐ |
| **AutoGPT** | 老牌但已过气 | ⭐(历史价值) |
| **BabyAGI** | 老牌但已过气 | ⭐(历史价值) |

---

## 选择决策树

```
你要做什么?
├── 1 个 Agent 解决问题
│   ├── 简单(1-3 个工具) → 直接 Function Calling
│   └── 复杂(分支 / 循环 / 状态) → LangGraph
├── 多个 Agent 协作
│   ├── 同质(都是分析师) → CrewAI
│   ├── 异质(角色差异大) → AutoGen
│   └── 复杂工作流 → LangGraph(用 multi-node)
└── 演示 / 玩具
    └── OpenAI Assistants API(零代码)
```

---

## 我的建议路径

### 阶段 4 Week 1-2

**专注 LangGraph**

理由:
1. LangChain 团队出品,生态最好
2. 工业界最主流
3. 文档质量高
4. 简历加分(99% 的招聘看 LangGraph 经验)

### 阶段 4 Week 3

**试一个 multi-agent 框架**

二选一:
- 时间紧 → CrewAI(快上手)
- 想深入 → AutoGen(更强大)

### 阶段 4 Week 4

**只用一个框架,做毕业项目**

不要在毕业项目上学新框架。用最熟的搞定。

---

## 进度自检

- [ ] LangGraph quickstart 跑通
- [ ] 用 LangGraph 写一个有 ≥ 3 工具的 ReAct Agent
- [ ] 用 LangGraph 写一个有条件分支的 Agent
- [ ] 用 LangGraph + LangSmith 调试过一次
- [ ] 至少试用过 CrewAI 或 AutoGen

完成 ≥ 4 项 = LangGraph 入门成功。
