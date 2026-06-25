# AI 工程师工具栈

> 这份清单按"先后使用顺序"排列。不需要全部学,挑当下用得到的。

## 1. 编排框架(必学 1 个)

### LangChain ⭐⭐⭐⭐⭐(主流)

- **地位**: 事实标准,工程化最常见
- **链接**: [python.langchain.com](https://python.langchain.com)
- **优点**:
  - 生态最丰富
  - 文档完整
  - 各种 integration
- **缺点**:
  - 抽象太多,学习曲线陡
  - API 变化频繁
- **何时用**: 90% 的项目第一选择

### LlamaIndex ⭐⭐⭐⭐

- **地位**: RAG 场景最强
- **链接**: [llamaindex.ai](https://www.llamaindex.ai)
- **优点**:
  - RAG 相关功能更深
  - 适合"知识库 + 问答"场景
- **何时用**: 重 RAG 场景

### LangGraph(LangChain 出品) ⭐⭐⭐⭐⭐

- **地位**: Agent 时代主推
- **链接**: [langchain-ai.github.io/langgraph](https://langchain-ai.github.io/langgraph/)
- **优点**:
  - 基于图(graph)的工作流编排
  - 适合复杂 Agent / Multi-agent
- **何时用**: 阶段 4 重点学

### Haystack ⭐⭐⭐

- **特点**: 偏 RAG / 搜索场景
- **何时用**: 企业级 RAG

---

## 2. 向量数据库(Vector DB)

### 开发期(本地 / 免运维)

| 工具 | 特点 |
|---|---|
| **Chroma** | 最简单,Python 包装,开发首选 |
| **FAISS** | Meta 开源,纯算法库,内存中 |
| **Qdrant** | Rust 写的,有 Docker 版 |

### 生产环境

| 工具 | 特点 | 价格 |
|---|---|---|
| **Pinecone** | 老牌商业 | $70+ / 月 |
| **Weaviate** | 开源 + 云 | 免费起步 |
| **Milvus** | 国产,Zilliz 公司 | 开源免费 |
| **PostgreSQL + pgvector** | 在 Postgres 里加向量 | 几乎免费 |
| **Qdrant Cloud** | 商业版 | 免费 1GB |

**经验**:
- 开发:Chroma
- 生产:**pgvector**(没毛病,跟你现有 Postgres 集成,便宜)
- 大规模:Milvus / Pinecone

---

## 3. Embedding 模型

### 商业 API

| 模型 | 维度 | 价格 |
|---|---|---|
| **OpenAI text-embedding-3-small** | 1536(可调小) | $0.02/1M tokens |
| **OpenAI text-embedding-3-large** | 3072 | $0.13/1M |
| **Cohere embed-v3** | 1024 | $0.10/1M |

### 国产 / 开源

| 模型 | 备注 |
|---|---|
| **BGE-M3**(智源研究院) | 中文最强之一,开源,支持长文本 |
| **bge-large-zh-v1.5** | 中文经典 |
| **m3e-base** | 智源,适合中文 |
| **通义千问 text-embedding-v3** | 阿里 API |
| **DeepSeek embedding** | 价格便宜 |

**经验**:
- 英文项目:OpenAI embedding-3-small(便宜够用)
- 中文项目:BGE-M3(开源,自部署免费)
- 想省钱:阿里 / DeepSeek API

---

## 4. LLM API 服务商

### 国际

| 服务 | 模型代表 | 价格(input,USD/1M) |
|---|---|---|
| **OpenAI** | GPT-4o / GPT-4o-mini | $5 / $0.15 |
| **Anthropic** | Claude 3.5 Sonnet / Haiku | $3 / $0.25 |
| **Google** | Gemini 1.5 Pro / Flash | $1.25 / $0.075 |
| **Mistral** | Large / Small | $2 / $0.20 |

### 国内(便宜 + 不用梯子)

| 服务 | 模型代表 | 价格(input,RMB/1M) |
|---|---|---|
| **DeepSeek** | V3 / R1 | ¥1 / ¥0.5 |
| **通义千问** | Qwen-Max / Plus | ¥40 / ¥0.8 |
| **智谱 GLM** | GLM-4-Plus | ¥50 |
| **月之暗面 Kimi** | k1.5 / 128k | ¥12 / ¥60 |
| **豆包** | doubao-pro-32k | ¥0.8 |

**经验**:
- 试验阶段:**DeepSeek**(便宜 30 倍以上)
- 生产:看场景,简单任务 DeepSeek / 豆包,复杂的 GPT-4 / Claude
- **混用**: 不同场景用不同模型,自己写 router

---

## 5. 可观测性(LLM Observability)

### LangSmith(LangChain 出品)

- **链接**: [smith.langchain.com](https://smith.langchain.com)
- **价格**: 免费 5000 traces/月,够个人用
- **作用**:
  - 看每次 LLM 调用的输入输出
  - 看延迟、成本、错误
  - 做 dataset 和 evaluation
- **推荐度**: ⭐⭐⭐⭐⭐ 必装

### Langfuse(开源)

- **链接**: [langfuse.com](https://langfuse.com)
- **特点**: 可自托管,免费
- **推荐度**: ⭐⭐⭐⭐ 想自己部署用这个

### Helicone

- **链接**: [helicone.ai](https://www.helicone.ai)
- **特点**: 一行代码接入,做 proxy

---

## 6. 提示词 / 模板管理

| 工具 | 特点 |
|---|---|
| **LangSmith Hub** | 社区共享 prompt 模板 |
| **Promptflow**(Microsoft) | VS Code 集成 |
| **PromptLayer** | Prompt 版本控制 |

**经验**: 早期把 prompt 写代码里就好;团队 ≥ 3 人或 prompt ≥ 50 个,再用专门的工具。

---

## 7. UI / 前端

### Web UI 快速搭建

| 工具 | 适合 |
|---|---|
| **Streamlit** | Python 党最爱,1 小时搭好 |
| **Gradio** | Hugging Face 出品,适合 demo |
| **Chainlit** | 专为 LLM chat 设计 |
| **Next.js + Vercel AI SDK** | 严肃产品 |

### Chatbot 模板

- **OpenWebUI**: 开源的 ChatGPT-like UI,可接各种后端
- **AnythingLLM**: 一键 RAG 系统
- **Cherry Studio**: 桌面客户端

---

## 8. 部署平台

### 个人 / 早期项目

| 平台 | 价格 | 特点 |
|---|---|---|
| **Vercel** | 免费 / $20 | 前端 + Serverless,部署快 |
| **Railway** | $5+ | 全栈,Docker 友好 |
| **Render** | $7+ | 类似 Heroku |
| **Hugging Face Spaces** | 免费 | Demo 首选 |
| **Modal Labs** | 免费 $30/月 | GPU 部署,按需付费 |

### 国内

| 平台 | 备注 |
|---|---|
| **阿里云函数计算** | 适合 Serverless LLM |
| **腾讯云 Serverless** | 类似 |
| **微信云开发** | 跟你的小程序集成最方便 |

---

## 9. 测试 / 评估

### 工具

- **DeepEval**: pytest-like 框架,LLM evaluation
- **Promptfoo**: A/B 测试不同 prompt
- **RAGAS**: 专门评估 RAG 系统
- **LangSmith Evaluation**: 集成在 LangSmith 里

---

## 10. 开发工作流

### IDE

- **Cursor** ⭐⭐⭐⭐⭐ — 你已经在用
- **VS Code + GitHub Copilot** — 老牌
- **Windsurf** — Cursor 竞品

### 调试 LLM 输出

- **JSON output 校验**: pydantic / instructor
- **structured output**: OpenAI 的 strict mode

```python
from pydantic import BaseModel
from instructor import patch
from openai import OpenAI

client = patch(OpenAI())

class UserInfo(BaseModel):
    name: str
    age: int

user = client.chat.completions.create(
    model="gpt-4o-mini",
    response_model=UserInfo,
    messages=[{"role": "user", "content": "John is 25"}]
)
# user 自动是 UserInfo 类型,有校验
```

---

## 我给程序员的"最小工具栈"

如果只学这几个,够 80% 的项目了:

```
LLM API:     DeepSeek + OpenAI(混用)
Framework:   LangChain (Python)
Vector DB:   Chroma(开发)+ pgvector(生产)
Embedding:   text-embedding-3-small
UI:          Streamlit
Observability: LangSmith
部署:        Modal / Vercel
```

---

## 阶段 3 期间动手清单

- [ ] 注册 DeepSeek API,跑通第一个调用
- [ ] 注册 LangSmith,挂上日志
- [ ] 跑通 LangChain RAG 例子
- [ ] 用 Streamlit 做一个 chatbot UI
- [ ] 部署到 Modal 或 Vercel

完成这 5 步,你就是合格的 AI 工程师入门。
