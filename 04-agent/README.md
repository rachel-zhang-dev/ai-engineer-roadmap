# 阶段 4: AI Agent

> 「2024 是 LLM 的年,2025-2026 是 Agent 的年。」

## 什么是 Agent

简单说,Agent = LLM + 工具调用 + 多轮思考。

```
传统 LLM 调用:
  用户输入 → LLM → 输出   (一次性,无记忆,无外部能力)

Agent 模式:
  用户输入
     ↓
  ┌────────────────────┐
  │ LLM 思考: 我需要做什么? │
  │   ↓                   │
  │ 选择工具: 搜索 / 计算 / API│
  │   ↓                   │
  │ 执行 → 观察结果       │
  │   ↓                   │
  │ 再思考: 完成了吗?       │
  │   └─ 是 → 输出最终结果   │
  │   └─ 否 → 回到上面      │
  └────────────────────┘
```

---

## 这阶段做什么

完成阶段 4 后,你应该能做出一个**真正帮你完成工作的 AI**(不只是聊天)。

### 4 周计划

#### Week 1: Agent 概念 + ReAct 模式

- [ ] 读 ReAct 论文(精读视频 1h)
- [ ] 理解 Tool Use 的本质(LLM 怎么"调用"工具)
- [ ] 跑通最简单的 Agent 例子(LangChain Agent quickstart)

**产出**: 一篇文章《Agent 到底是什么?给程序员的解释》

#### Week 2: LangGraph 框架

- [ ] LangGraph 官方教程跟一遍
- [ ] 理解 State / Node / Edge / Graph 的关系
- [ ] 写一个简单的 ReAct Agent

**产出**: 一个能用的 LangGraph demo(notebook)

#### Week 3: Multi-Agent

- [ ] AutoGen / CrewAI 至少跑通一个
- [ ] 理解 Multi-agent 的几种模式:
  - Supervisor(主管)
  - Pipeline(流水线)
  - Swarm(协作)
- [ ] **实战**: 多 Agent 协作完成一个任务

**产出**: 一个 multi-agent demo

#### Week 4: 「工作流自动化 Agent」毕业项目

- [ ] 选你日常工作中最烦的一件事
- [ ] 用 Agent 自动化它
- [ ] 部署 + 自己用 1 周
- [ ] 总结经验

**产出**: 一个真正能日常使用的 Agent

---

## 文件导航

| 文件 | 内容 |
|---|---|
| [frameworks.md](./frameworks.md) | Agent 框架对比(LangGraph / AutoGen / CrewAI 等) |
| [projects.md](./projects.md) | 推荐 Agent 项目 + 灵感库 |

---

## 核心概念

### Agent vs RAG vs Workflow

| 模式 | 特点 | 例子 |
|---|---|---|
| **简单 RAG** | 检索 + 生成,1 次调用 | "答关于公司文档的问题" |
| **Workflow** | 固定流程,多次 LLM 调用 | "解析邮件 → 分类 → 回复" |
| **Agent** | LLM 自主决策下一步 | "帮我订机票"(自己查、自己定)|

**判断标准**: 流程是预定义的(workflow)还是 LLM 决定的(agent)?

### Tool Use(工具调用)

LLM 本身不能调 API、不能查数据库,但通过 Tool Use,**它能"知道"该调什么**。

```python
# 定义工具
tools = [
    {"name": "search_web", "description": "搜索网页", "parameters": {...}},
    {"name": "send_email", "description": "发邮件", "parameters": {...}},
]

# LLM 调用(OpenAI / Anthropic 都支持)
response = llm.invoke(
    messages=[{"role": "user", "content": "帮我查今天的天气然后发给老板"}],
    tools=tools
)

# response 里会告诉你 "请调用 search_web('今天天气')"
# 你的代码真去调,然后把结果回填给 LLM,继续
```

### 5 种 Agent 模式

#### 1. ReAct(Reasoning + Acting)

最经典模式。LLM 一边思考一边行动。

```
Thought: 我需要先查天气
Action: search_web("今天天气")
Observation: 今天上海 25°C 多云
Thought: 已经查到,可以发邮件
Action: send_email(...)
Observation: 邮件发送成功
Thought: 任务完成
Final Answer: 已经发送
```

#### 2. Plan-and-Execute

先做完整计划,再依次执行。适合长任务。

#### 3. Reflexion(自反思)

执行 → 评估自己 → 调整 → 再执行。

#### 4. Multi-Agent

多个 Agent 协作:
- **Supervisor**: 一个老板 + 多个下属
- **Pipeline**: 流水线传递
- **Debate**: 多个 Agent 辩论得出共识

#### 5. Hierarchical Agent

Agent 嵌套 Agent。每层负责不同抽象级别。

---

## 常见误区

### 1. ❌ Agent 是万能的

Agent **会迷路、会幻觉、会重复调用工具**。
80% 的实际项目用 workflow 就够了,不需要 agent。

**判断**: 流程能写死就写死。Agent 用在"流程无法预知"的地方。

### 2. ❌ Multi-Agent 比单 Agent 强

Multi-agent 是**指数级的复杂度增长**。

- 2 个 agent 协作 = 4 倍复杂
- 5 个 agent 协作 = 几乎不可控

**经验**: 先用 1 个 agent 解决,实在不行再上 multi。

### 3. ❌ Agent 跑得起来就完事了

真正的难点是:
- 让它**稳定**(同样输入同样输出)
- 让它**可观测**(知道为什么挂了)
- 让它**便宜**(每个任务多少 tokens)
- 让它**安全**(不会把数据库 drop 了)

---

## 工程化 Agent 必懂的概念

### 1. Memory(记忆)

- **Short-term**: 对话历史(放在 context window 里)
- **Long-term**: 持久化(向量库 / 数据库)
- **Episodic**: 任务级别的记忆
- **Semantic**: 概念知识

### 2. Tool Registry(工具注册)

- 工具不能太多(20+ 后 LLM 选不准)
- 工具描述要清晰(描述决定选择准确率)
- 工具要原子化(一个工具做一件事)

### 3. Guardrails(护栏)

- 输入校验(用户输入是否安全)
- 工具白名单(不能调危险操作)
- 输出校验(LLM 输出是否符合预期)
- Rate limiting(避免 LLM 失控调用)

### 4. Human-in-the-Loop

关键步骤需要人类确认:

```python
# 比如发邮件前停下来
if action == "send_email":
    approval = ask_human(f"Will send email: {action_input}. Approve?")
    if not approval:
        return "User cancelled"
```

---

## 阶段 4 完成检验

- [ ] 跑通过 LangGraph 至少 3 个例子
- [ ] 自己写过一个有 ≥ 3 个工具的 Agent
- [ ] 理解 ReAct / Plan-Execute 区别
- [ ] 有一个能日常使用的 Agent 项目
- [ ] 写过 2 篇以上 Agent 主题文章

---

## 你的"毕业作品"

阶段 4 结束 = roadmap 完成。

**毕业作品要求**:
- 1 个能跑、能用、能解决实际问题的 AI Agent
- 部署到能访问的 URL
- 开源到 GitHub
- 写一篇深度技术文章

完成这些,你就是合格的 **AI 应用工程师**。
