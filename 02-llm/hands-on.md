# 本地跑 LLM 实操指南

> "看了 10 小时课不如跑 1 小时代码。" — 这阶段最重要的产出。

## 目标

阶段 2 结束时,你应该:

- [ ] 在自己电脑上跑过至少 1 个开源 LLM
- [ ] 调过 temperature / top-p 等参数
- [ ] 写过 prompt(zero-shot / few-shot / CoT)
- [ ] 能解释推理流程的每个步骤

---

## 环境准备

### Mac (M1/M2/M3)

```bash
# Python 3.11
brew install python@3.11
python3.11 -m venv venv
source venv/bin/activate

# 核心包
pip install torch torchvision torchaudio    # M 芯片自动用 MPS
pip install transformers accelerate datasets
pip install jupyter notebook
pip install openai anthropic   # 调云端 API 用
```

### Mac Intel / Linux / Windows

```bash
# 同上,但 torch 安装可能要看 CUDA 版本
# 看 https://pytorch.org/get-started/locally/
```

### 内存要求

| 模型大小 | 量化方式 | 内存需求 |
|---|---|---|
| 7B | FP16 | ~14GB |
| 7B | INT8 | ~7GB |
| 7B | INT4 | ~4GB |
| 13B | INT4 | ~7GB |
| 70B | INT4 | ~35GB(高端 Mac Studio 才行)|

**Mac M2 8GB**: 跑 7B INT4 模型勉强
**Mac M2 16GB**: 跑 7B FP16 / 13B INT4
**Mac M2 32GB+**: 13B FP16 / 70B INT4

---

## 路径 1: 最简单 — Ollama

适合**完全没经验**,3 步跑起来。

```bash
# 1. 安装 Ollama
brew install ollama   # macOS
# 或访问 ollama.com 下载

# 2. 启动服务
ollama serve

# 3. 拉取并运行模型(新开终端)
ollama run llama3:8b           # Meta Llama 3 8B
# 或
ollama run qwen2.5:7b          # 阿里 Qwen 2.5 7B
# 或
ollama run deepseek-r1:7b      # DeepSeek R1
```

进入交互界面后,直接打字对话。

### Python 调用 Ollama

```python
import requests

response = requests.post(
    'http://localhost:11434/api/generate',
    json={
        'model': 'llama3:8b',
        'prompt': '解释什么是 Transformer?',
        'stream': False,
        'options': {
            'temperature': 0.7,
            'top_p': 0.9,
        }
    }
)

print(response.json()['response'])
```

---

## 路径 2: 标准 — Hugging Face Transformers

```python
from transformers import AutoTokenizer, AutoModelForCausalLM
import torch

# 选模型
model_name = "Qwen/Qwen2.5-7B-Instruct"   # 中文友好,推荐
# model_name = "meta-llama/Meta-Llama-3-8B-Instruct"

# 加载 Tokenizer + Model
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype=torch.float16,
    device_map="auto"
)

# 构造 Prompt
messages = [
    {"role": "system", "content": "你是一个 AI 工程师."},
    {"role": "user", "content": "解释什么是 Attention?"}
]
prompt = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)

# 推理
inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
outputs = model.generate(
    **inputs,
    max_new_tokens=512,
    temperature=0.7,
    top_p=0.9,
    do_sample=True
)

response = tokenizer.decode(outputs[0][inputs['input_ids'].shape[1]:], skip_special_tokens=True)
print(response)
```

---

## 实验任务清单

### 实验 1: temperature 对比

跑同一个 prompt,用不同 temperature:

```python
for t in [0.0, 0.3, 0.7, 1.0, 1.5]:
    output = generate(prompt="写一首关于猫的诗", temperature=t)
    print(f"\n--- temperature={t} ---\n{output}")
```

**观察**:
- temperature = 0:每次输出完全一致
- temperature = 1.0:有创意
- temperature = 1.5:开始胡说

### 实验 2: Zero-shot vs Few-shot

```python
# Zero-shot
prompt_zero = "判断情感(正面/负面):'今天好开心'"

# Few-shot
prompt_few = """
判断情感(正面/负面):

例子 1: '我升职了' → 正面
例子 2: '工作好累' → 负面
例子 3: '今天好开心' →
"""
```

**观察**: 给例子后准确率明显提升。

### 实验 3: Chain-of-Thought

```python
# 普通
prompt = "小明有 23 个苹果,吃了 5 个,又买了 8 个,送给小红 3 个,还剩几个?"

# CoT
prompt_cot = """
小明有 23 个苹果,吃了 5 个,又买了 8 个,送给小红 3 个,还剩几个?

让我们一步步思考:
"""
```

**观察**: CoT 让模型做数学题准确率大幅提升。

### 实验 4: 中文 vs 英文 prompt

同一任务,用中文 prompt 和英文 prompt 各跑一次,对比效果。

**通常**:
- Llama 系列 → 英文更好
- Qwen / DeepSeek → 中文更好
- GPT-4 / Claude → 两个都行

---

## API 调用对比(Cloud LLMs)

### OpenAI

```python
from openai import OpenAI

client = OpenAI(api_key="sk-...")
response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "user", "content": "Hello!"}
    ],
    temperature=0.7
)
print(response.choices[0].message.content)
```

### Anthropic Claude

```python
from anthropic import Anthropic

client = Anthropic(api_key="sk-ant-...")
message = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}]
)
print(message.content[0].text)
```

### 国内 API(更便宜 / 不用梯子)

- **DeepSeek**: [platform.deepseek.com](https://platform.deepseek.com) — 价格只有 OpenAI 1/10
- **通义千问**: [dashscope.aliyun.com](https://dashscope.aliyun.com)
- **智谱 GLM**: [open.bigmodel.cn](https://open.bigmodel.cn)
- **Kimi(月之暗面)**: [platform.moonshot.cn](https://platform.moonshot.cn)
- **豆包**: [console.volcengine.com](https://console.volcengine.com)

---

## 常见坑

### 1. 中国大陆访问 Hugging Face 慢

**解决**:
```bash
# 设置镜像
export HF_ENDPOINT=https://hf-mirror.com
```

或用 modelscope:

```python
from modelscope import AutoModelForCausalLM, AutoTokenizer
# 国内镜像,下载快
```

### 2. Out of Memory

**解决**:
- 用量化版(INT4 / INT8)
- 用更小的模型(3B → 7B)
- 用 Ollama(自动量化)

### 3. Tokenizer 不匹配

每个模型的 Tokenizer 不一样,**必须用配套的**:

```python
# 错:用 Llama 的 tokenizer 加载 Qwen
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3-8B")  # ❌
model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2.5-7B")     # ❌

# 对:同一个 model_name
tokenizer = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-7B")
model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2.5-7B")
```

---

## 项目模板

跑通基础后,做这个小项目作为阶段 2 的毕业作品:

### "我的本地 AI 助手"

要求:
- ✅ 本地 LLM(Llama 3 / Qwen / DeepSeek 任选)
- ✅ Streamlit 或 Gradio 写个 Web UI
- ✅ 支持多轮对话(传 history 进去)
- ✅ 支持调整 temperature / max_tokens
- ✅ 支持 system prompt 切换(写代码模式 / 写文章模式 / 翻译模式)

参考代码:看 Hugging Face 上的 [chatbot template](https://huggingface.co/spaces/templates)

完成后:
1. 录个 demo 视频
2. 写一篇公众号文章
3. 代码 push 到 GitHub(可以单独建一个 repo)

---

## 进入阶段 3 的标志

- [x] 跑通过至少 2 个不同的 LLM
- [x] 调过 temperature / top-p 看出区别
- [x] 自己写过 prompt(不是 Copy 别人的)
- [x] 有个能跑的 chatbot demo
- [x] 写了至少 1 篇相关文章

完成 ≥ 4 项 → 进入 [03-engineering/](../03-engineering/)
