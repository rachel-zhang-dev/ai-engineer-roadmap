# 阶段 3: AI 工程化

> 「LLM 的能力是天花板,工程化决定下限。」

## 这阶段在干什么

阶段 2 学完了 LLM 怎么工作。
阶段 3 要回答:**怎么把 LLM 变成一个产品 / 工作流?**

核心 4 件事:

1. **Prompt 工程**(零成本,效果最大)
2. **RAG**(检索增强)— 让 LLM 用你自己的数据
3. **Fine-tuning**(微调)— 让 LLM 适配你的场景
4. **部署 + 监控** — 让它能稳定提供服务

---

## 4 周计划

### Week 1: Prompt 工程进阶

**目标**: 能在不微调模型的情况下,通过 Prompt 解决 90% 的工程问题。

- [ ] 系统过一遍 Prompt 模式:
  - Zero-shot / Few-shot / Chain-of-Thought
  - ReAct(Reason + Act)
  - Self-Consistency
  - Tree of Thoughts
- [ ] OpenAI Cookbook 看完核心章节 — [github.com/openai/openai-cookbook](https://github.com/openai/openai-cookbook)
- [ ] **实战**: 用 Prompt 让 LLM 帮你做一件具体的工作(比如代码 review / 文章润色)

**产出**: 一篇文章《我用 Prompt 把每天的工作时间省了 1 小时》

### Week 2: RAG 实战

**目标**: 跑通一个能用的 RAG 系统。

- [ ] 理解 RAG 的核心组件:
  - Embedding(把文本转向量)
  - Vector DB(向量数据库)
  - Retriever(检索)
  - Generator(生成)
  - Reranker(重排,可选)
- [ ] 跑通 LangChain 的 RAG demo
- [ ] **实战项目**: 把你的所有公众号文章做成一个 RAG → "问蔓白"

**产出**:
- Personal-RAG 项目(单独 repo)
- 一篇 RAG 教程文章

### Week 3: Fine-tuning 入门

**目标**: 跑通一次 LoRA 微调。

- [ ] 理解 Fine-tuning 的 3 种方式:
  - Full Fine-tuning(全参数)
  - LoRA / QLoRA(低秩适配)
  - Prefix-Tuning(前缀微调)
- [ ] 用 Hugging Face 跑一次 LoRA(Qwen / Llama)
- [ ] 评估:微调前 vs 微调后效果

**产出**: 一份 fine-tuning notebook + 文章

### Week 4: 部署 + 监控

**目标**: 把你的 AI 应用部署到能稳定访问的状态。

- [ ] FastAPI 包装 LLM 服务
- [ ] Docker 容器化
- [ ] 部署到云(Vercel / Railway / 阿里云 / AWS)
- [ ] 加日志:用 LangSmith 或 Langfuse 记录 LLM 调用
- [ ] 加监控:成本 / 延迟 / 错误率

**产出**: 一个有 URL 能访问的 demo

---

## 文件导航

| 文件 | 内容 |
|---|---|
| [tools.md](./tools.md) | AI 工程师必备工具栈 |
| [projects.md](./projects.md) | 阶段 3 推荐项目 + 自检清单 |

---

## 核心概念

### Prompt 工程的"小窍门"

| 技巧 | 示例 |
|---|---|
| **指定角色** | "你是一个有 10 年经验的 Python 工程师" |
| **指定输出格式** | "输出 JSON,字段是 name / age" |
| **给例子(few-shot)** | "例子 1: ... 例子 2: ..." |
| **让它思考(CoT)** | "让我们一步步分析" |
| **拆任务** | 复杂任务拆成多次调用 |
| **限定范围** | "只回答关于 Python 的问题" |
| **输出结构化** | 用 JSON Schema 约束 |

### RAG vs Fine-tuning(经常被问)

|  | RAG | Fine-tuning |
|---|---|---|
| 目的 | 给 LLM **外部知识** | 让 LLM **学一种能力** |
| 例子 | "用我公司的文档答问题" | "用我们公司的语气写邮件" |
| 成本 | 低(只需 Embedding + 推理) | 中(需要 GPU 训练) |
| 时间 | 几小时实现 | 几天到几周 |
| 更新成本 | 数据变了 → 重新 embed,几分钟 | 数据变了 → 重新训练,几天 |
| 适合 | 知识类问答、最新信息 | 风格、特定任务格式 |
| 缺点 | 受限于检索质量 | 容易"灾难性遗忘"基础能力 |

**经验法则**: 先试 RAG,实在不行再 Fine-tuning。

### 工程化常见架构

```
用户问题
  ↓
[Prompt 模板]   ← 系统提示 + 输出格式约束
  ↓
[Retriever]     ← 检索相关知识(RAG)
  ↓
[LLM 调用]      ← GPT/Claude/Qwen
  ↓
[输出解析]      ← JSON 解析 / 格式校验
  ↓
[回写日志]      ← 监控 + 成本追踪
  ↓
用户结果
```

---

## 必须有的"工程感"

### 1. 把 LLM 当成一个 API,不是魔法

它会:
- ❌ 失败(timeout / 429 limit)
- ❌ 慢(几秒到几十秒)
- ❌ 贵(每次调用都要钱)
- ❌ 不稳定(同样的 prompt 不同的输出)

要做:
- ✅ 重试机制(指数退避)
- ✅ 异步调用(并发提速)
- ✅ 缓存(同 prompt 直接返回缓存)
- ✅ Fallback(主模型失败用备用)

### 2. Token 是货币

- 1000 tokens ≈ 750 中文字 ≈ 500 英文词
- GPT-4o: $5 / 1M input tokens
- Claude 3.5 Sonnet: $3 / 1M input
- DeepSeek V3: ¥1 / 1M input(便宜 30 倍)

**省 token 的方法**:
- 精简 system prompt
- 用 RAG 而不是把所有文档塞进 context
- 用 streaming(用户体验更好,但 tokens 同样消耗)
- 短 prompt 用便宜模型,复杂的才用 GPT-4

### 3. 评估比训练更重要

不要凭感觉判断"模型好不好",要有指标:

| 指标 | 怎么测 |
|---|---|
| **准确率** | 准备一个 test set,定期跑 |
| **延迟** | P50 / P95 / P99 |
| **成本** | 每个请求平均花多少钱 |
| **用户满意度** | thumbs up / down |

---

## 阶段 3 完成检验

- [ ] 跑通过 LangChain RAG demo
- [ ] 部署过一个能访问 URL 的 LLM 服务
- [ ] 写过至少 10 个不同场景的 Prompt
- [ ] 理解 Embedding / Vector DB 是什么
- [ ] 跑过一次 LoRA 微调(可选)

完成 ≥ 4 项 → 进入 [04-agent/](../04-agent/)
