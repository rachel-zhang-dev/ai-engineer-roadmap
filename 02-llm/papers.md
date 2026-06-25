# 必读论文(精选,只挑 5+5)

> 不是要让你成为研究员,而是让你"懂行"。

## 核心 5 篇(必读)

### 1. Attention Is All You Need (2017) — Transformer 起源

- **作者**: Vaswani et al., Google
- **链接**: [arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)
- **核心贡献**: 提出 Transformer 架构,**抛弃 RNN/CNN,纯 Attention**
- **为什么必读**: 这是后面所有 LLM 的基础
- **怎么读**:
  1. 先看李沐讲解视频(1h)
  2. 再看《Illustrated Transformer》博客
  3. 最后扫一遍原 paper(主要看图)

### 2. GPT-3: Language Models are Few-Shot Learners (2020)

- **作者**: Brown et al., OpenAI
- **链接**: [arxiv.org/abs/2005.14165](https://arxiv.org/abs/2005.14165)
- **核心贡献**: 175B 参数大力出奇迹,**In-context learning** 概念提出
- **为什么必读**: ChatGPT 之前的核心论文,理解"scaling laws"
- **重点**:
  - Few-shot / One-shot / Zero-shot 区别
  - In-context learning 为什么神奇

### 3. InstructGPT (2022) — RLHF 起点

- **论文标题**: Training language models to follow instructions with human feedback
- **链接**: [arxiv.org/abs/2203.02155](https://arxiv.org/abs/2203.02155)
- **核心贡献**: SFT + RLHF 三阶段流程,**ChatGPT 的直接前身**
- **为什么必读**: 现代 LLM 训练范式的源头
- **重点**:
  - SFT、Reward Model、PPO 三步
  - 为什么 RLHF 让模型"听话"

### 4. LoRA: Low-Rank Adaptation (2021)

- **作者**: Microsoft
- **链接**: [arxiv.org/abs/2106.09685](https://arxiv.org/abs/2106.09685)
- **核心贡献**: 用少量参数 Fine-tune 大模型
- **为什么必读**: 中小公司微调大模型的事实标准
- **重点**:
  - 为什么低秩矩阵分解管用
  - QLoRA 是怎么进一步省显存的

### 5. RAG: Retrieval-Augmented Generation (2020)

- **论文标题**: Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks
- **链接**: [arxiv.org/abs/2005.11401](https://arxiv.org/abs/2005.11401)
- **核心贡献**: 检索 + 生成结合,**给 LLM 补外部知识**
- **为什么必读**: 阶段 3 的核心范式,工程化最常见
- **重点**:
  - Retriever + Generator 架构
  - 为什么 RAG 比 Fine-tune 更便宜

---

## 进阶 5 篇(选读)

### 6. Chain-of-Thought Prompting (2022)

- **链接**: [arxiv.org/abs/2201.11903](https://arxiv.org/abs/2201.11903)
- **核心**: 让 LLM "think step by step",效果暴涨
- **重点**: 为什么 CoT 对数学题特别有效

### 7. ReAct: Synergizing Reasoning and Acting (2022)

- **链接**: [arxiv.org/abs/2210.03629](https://arxiv.org/abs/2210.03629)
- **核心**: Reasoning + Acting,**Agent 的鼻祖思路**
- **重点**: Thought / Action / Observation 循环

### 8. Constitutional AI (Anthropic, 2022)

- **链接**: [arxiv.org/abs/2212.08073](https://arxiv.org/abs/2212.08073)
- **核心**: AI 给 AI 训练反馈(RLAIF),减少人工标注
- **重点**: 跟 RLHF 的区别

### 9. DPO: Direct Preference Optimization (2023)

- **链接**: [arxiv.org/abs/2305.18290](https://arxiv.org/abs/2305.18290)
- **核心**: 不用 reward model,直接用偏好数据
- **重点**: 跟 RLHF 的对比

### 10. Mixture of Experts (MoE) 综述

- **代表论文**: GShard / Switch Transformer / Mixtral
- **核心**: 多个"专家"网络分工,Mixtral / GPT-4 等都用了
- **重点**: 为什么 MoE 模型推理便宜

---

## 怎么读论文(给程序员的方法)

### Karpathy 推荐的"三遍法"

#### 第一遍(5 分钟):**只看 4 个东西**

1. Title + Abstract
2. Introduction(最后一段:贡献总结)
3. 所有 Figure 标题
4. Conclusion

**目的**: 这论文在解决什么问题,大概用什么方法。

#### 第二遍(30 分钟):**看主要内容,跳过数学**

- 跳过推导细节
- 重点看:Method 的高层思路 + Experiments 结果

**目的**: 大致明白怎么做的。

#### 第三遍(2 小时,选读):**啃数学**

只在你**真的需要复现**时才做。

---

## 论文以外的阅读

### Blog Post(比论文好读)

| 网站 | 内容 |
|---|---|
| [Jay Alammar](https://jalammar.github.io/) | 经典论文可视化解读 |
| [Lil'Log](https://lilianweng.github.io/) | OpenAI 工程师的深度文章 |
| [Sebastian Raschka](https://sebastianraschka.com/blog/) | LLM 工程实践 |
| [Hugging Face Blog](https://huggingface.co/blog) | 跟着工业界跑 |

### Release Notes(追新)

| 公司 | 链接 |
|---|---|
| OpenAI | [openai.com/blog](https://openai.com/blog) |
| Anthropic | [anthropic.com/news](https://www.anthropic.com/news) |
| Meta AI | [ai.meta.com/blog](https://ai.meta.com/blog) |
| Google DeepMind | [deepmind.google/blog](https://deepmind.google/discover/blog/) |
| Mistral | [mistral.ai/news](https://mistral.ai/news/) |
| DeepSeek | [deepseek.com](https://www.deepseek.com/) |

### Twitter / X 必关注

- @karpathy(Karpathy)
- @ylecun(Yann LeCun)
- @sama(Sam Altman)
- @AnthropicAI
- @AndrewYNg
- @huggingface

---

## 记笔记的方法

每读完一篇论文,写一份"3 句话总结":

```
论文名:____
1. 它解决了什么问题?
2. 它的核心方法是什么?
3. 它的局限性 / 后续工作?
```

把这些总结放在这个 repo 里,作为长期备忘。
