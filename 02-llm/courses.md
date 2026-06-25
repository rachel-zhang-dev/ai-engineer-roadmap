# LLM 学习课程清单

> 按推荐顺序排列。免费的优先,付费的标注价格。

## 必看(精选 5 个)

### 1. Andrej Karpathy 《Neural Networks: Zero to Hero》⭐⭐⭐⭐⭐

- **链接**: [YouTube](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ)
- **时长**: 约 25h
- **语言**: 英文(YouTube 有自动中字)
- **门槛**: 需要 Python 基础
- **核心收获**: 从零写一个 GPT-2 mini,理解 Transformer 全过程

**推荐顺序看:**
1. micrograd (1h) — 反向传播原理
2. makemore Part 1-5 (10h) — 语言模型逐步搭建
3. **Let's build GPT** (2h) — 直接搭一个 GPT ⭐(没时间就只看这个)
4. Let's build GPT-2 (4h) — 进阶
5. Let's build the GPT Tokenizer (2h) — Tokenizer

### 2. 吴恩达《Generative AI with LLMs》

- **链接**: [Coursera](https://www.coursera.org/learn/generative-ai-with-llms) / [B 站搜索](https://www.bilibili.com/)
- **时长**: 16h
- **价格**: Coursera 免费旁听 / 完整版 49 美元
- **核心收获**: LLM 全流程系统讲解(预训练 + Fine-tune + RLHF + 部署)

### 3. 吴恩达《LLM Specialization》系列短课(免费)

DeepLearning.AI 推出的一系列 1-2h 的短课,全部免费:

- ChatGPT Prompt Engineering for Developers
- LangChain for LLM Application Development
- LangChain: Chat with Your Data
- **Building Systems with the ChatGPT API** ⭐
- Functions, Tools and Agents with LangChain
- **Pretraining LLMs** ⭐
- Fine-tuning Large Language Models
- Reinforcement Learning from Human Feedback
- Quantization Fundamentals with Hugging Face

**链接**: [learn.deeplearning.ai](https://learn.deeplearning.ai/)

### 4. Hugging Face NLP Course(免费,质量极高)

- **链接**: [huggingface.co/learn/nlp-course](https://huggingface.co/learn/nlp-course)
- **时长**: 约 30h
- **核心收获**: NLP + Transformer + Hugging Face 生态实战
- **特点**: 中文版可选

### 5. 李沐《动手学深度学习》第 10、11 章

- **链接**: [d2l.ai/zh](https://d2l.ai/zh-v2/)
- **时长**: 10h
- **章节**: 第 10 章注意力机制 + 第 11 章 Transformer
- **核心收获**: 中文,代码 + 原理结合

---

## 论文精读视频(快速理解经典论文)

李沐的《论文精读》系列(B 站):

| 论文 | 时长 | 链接 |
|---|---|---|
| **Attention is All You Need**(Transformer) | 1h | B 站搜「李沐 Transformer 论文精读」 |
| **GPT-1/2/3** | 1.5h | 三篇连讲 |
| **BERT** | 1h | - |
| **InstructGPT**(RLHF 起点) | 1h | - |
| **LLaMA** | 1h | - |

**这 5 个看完,80% 的核心进展你都懂。**

---

## 速通版(适合赶时间)

如果你只有 10 小时,看这 4 个:

1. **3Blue1Brown《Attention is all you need》系列** (2h) — 可视化
2. **Karpathy《Let's build GPT》** (2h) — 实操
3. **李沐《Transformer 论文精读》** (1h) — 中文
4. **吴恩达《Generative AI with LLMs》第 1-3 周** (5h) — 全貌

---

## 中文社区课程

### 免费

- **百度 AI Studio** — 各种实战项目,免费 GPU
- **阿里天池** — 比赛 + 课程
- **datawhale** — 开源学习社区,组队学习

### 付费(谨慎评估)

⚠️ **不推荐**:
- 抖音 / 小红书上几百到几千的"零基础学 AI 大模型"课程 → 大多是套壳基础课
- 各种"7 天精通 LLM" → 不可能

✅ **可以考虑(如果你预算充裕)**:
- **极客时间**《大模型开发实战》系列(99-199 元) — 工程导向
- **MIT / Stanford 公开课**(免费 + 一些证书几十美元) — 名校背书

---

## 我的看课顺序建议

```
Week 1:  3Blue1Brown Attention 系列(2h) + Karpathy Let's build GPT(2h)
Week 2:  吴恩达《Generative AI with LLMs》第 1-2 周(8h)
Week 3:  Hugging Face NLP Course 前 5 章(10h)
Week 4:  李沐论文精读 5 篇(5h) + 自己跑代码(15h)
```

总耗时约 40-50 小时。每天 1-1.5 小时,4 周完成。

---

## 注意事项

### 不要陷入"课程完美主义"

❌ 想看完所有课程才开始动手
✅ 看一个章节 → 立刻去跑代码 → 再看下一个

### 不要追新

LLM 领域**每周都有新东西**。

- 你看的课可能是 2023 年录的
- 论文是 2017 年发的
- 但**核心思想不会过时**,先掌握主干

新的东西通过 Twitter / 公众号追,**不需要专门去学**。

### 关注 release notes 而不是论文

很多新东西(GPT-4o / Claude 3.5 / Llama 3 / DeepSeek V3)**没有论文,只有 blog post**。

学会读 OpenAI / Anthropic / Meta 的 release notes,比追论文实用。

---

## 复习节奏

每学完一周,做一次 retrieval practice:

1. 关掉视频,**白纸 + 笔**
2. 写下这周学到的 5 个关键概念
3. 用自己的话解释每个概念
4. 对照笔记,补全漏掉的

写不出来的部分 = 还没掌握,需要重新看。
