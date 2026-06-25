# 阶段 2: LLM 基础

> 「不需要从头训练大模型,但要理解它怎么工作的。」

## 这阶段不学什么 / 学什么

**不学:**
- ❌ 从头训练一个 LLM(没那个算力,也没那个必要)
- ❌ Transformer 的全部数学推导(知道有就行,工程师不是研究员)
- ❌ 各种最新论文(看不完,挑核心的)

**要学:**
- ✅ Transformer 架构的**直觉理解**(为什么 Attention 这么强)
- ✅ 主流模型家族:GPT / Llama / Qwen / Mistral / Claude
- ✅ 关键技术:**预训练 / SFT / RLHF / RLAIF / DPO**
- ✅ 推理参数:temperature / top-p / top-k / max_tokens
- ✅ 跑通一个本地 LLM(Llama 3 8B 或 Qwen 7B)

---

## 4 周计划

### Week 1: Transformer 直觉(理解为主)

**目标**: 能用人话讲清楚 Attention 是什么。

- [ ] Andrej Karpathy 的《Let's build GPT》视频 (1.5h)
  → [YouTube](https://www.youtube.com/watch?v=kCc8FmEb1nY)(必看,排第一)
- [ ] 3Blue1Brown《Transformer》系列(2h)
- [ ] 李沐《论文精读·Attention is All You Need》(1h)
- [ ] 读《Illustrated Transformer》(Jay Alammar 的博客)
  → [Link](https://jalammar.github.io/illustrated-transformer/)

**产出**: 一篇文章《写给程序员的 Attention 解释 ── 不用数学》

### Week 2: LLM 训练流程(全貌理解)

**目标**: 能讲清楚 GPT-4 是怎么训出来的。

```
预训练 (Pre-training)
   ↓ 互联网海量文本,无监督学习,几个月+几万 GPU
SFT (Supervised Fine-Tuning)
   ↓ 人工标注的高质量对话,几万到几十万条
RLHF (Reinforcement Learning from Human Feedback)
   ↓ 人类偏好反馈训练 reward model + PPO
DPO / RLAIF (替代或补充 RLHF)
   ↓ 直接偏好优化,更简单
最终模型
```

- [ ] InstructGPT 论文精读(李沐讲解版,1h)
- [ ] RLHF 入门:Hugging Face 博客《Illustrating RLHF》
- [ ] Anthropic 的 Constitutional AI 论文

**产出**: 一张「LLM 训练流程」详细图

### Week 3: 主流模型 & 推理实操

**目标**: 在本地跑起来一个 LLM。

- [ ] 用 Ollama 下载 Llama 3 8B / Qwen 2.5 7B
- [ ] 用 transformers 库跑推理
- [ ] 调参实验:temperature 从 0 → 1.5,看输出变化
- [ ] 调参实验:top-p / top-k 的不同组合

**产出**:
- Jupyter notebook(跑通本地推理,git 仓库里)
- 文章《我在 M2 Mac 上跑 Llama 3,踩了 7 个坑》

### Week 4: 关键概念串联

**目标**: 概念词汇过一遍,能跟同行无障碍交流。

- [ ] Tokenizer / Token / Vocab 是什么关系
- [ ] Context Window / KV Cache / Flash Attention 是什么
- [ ] Quantization(量化):FP32 / FP16 / INT8 / INT4 区别
- [ ] LoRA / QLoRA / PEFT 是什么意思
- [ ] Embedding / Vector / Vector DB 的关系
- [ ] Mixture of Experts(MoE)是什么

**产出**: 一个「LLM 工程师术语速查表」(可发公众号)

---

## 文件导航

| 文件 | 内容 |
|---|---|
| [courses.md](./courses.md) | 推荐课程清单 |
| [papers.md](./papers.md) | 必读论文(只挑 5 篇核心的) |
| [hands-on.md](./hands-on.md) | 本地跑模型的实操指南 |

---

## 关键认知(过来人提醒)

### 1. LLM 工程师 ≠ LLM 研究员

研究员关心: 怎么让模型更强(算法、训练、数据)
工程师关心: 怎么用现有模型解决问题(Prompt / RAG / Fine-tuning / Agent)

**作为转型程序员,直接走"工程师"路线就好,不要陷进论文海。**

### 2. 不要重复造轮子

- ❌ 自己实现 Attention(浪费时间)
- ✅ 看一遍懂原理,然后用 PyTorch 的现成实现

### 3. 实操比理论重要 10 倍

- ❌ 看了 10 小时课但没跑过代码
- ✅ 跑通 1 个 LLM 本地推理 + 写一篇文章

### 4. 中文资源够用

- ❌ 必须看 Stanford CS224N 英文原版
- ✅ 李沐 / 李宏毅 / Karpathy(YouTube 中字) → 中文资源完全够用

---

## 阶段 2 完成检验

完成这阶段后,你应该能:

- [ ] 在 10 分钟内,跟非技术朋友讲清楚"ChatGPT 是怎么工作的"
- [ ] 在本地跑通至少 1 个开源 LLM
- [ ] 解释 Prompt / Token / Context Window / Embedding 这些词
- [ ] 知道 SFT / RLHF / DPO 的区别
- [ ] 在工作中能跟 AI 工程师对话不掉链子

完成 ≥ 4 项 = 可以进入阶段 3。
