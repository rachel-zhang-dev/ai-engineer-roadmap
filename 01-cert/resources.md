# 备考资源(免费 + 高质量)

> 不报培训班的自学路线,全部资源免费 / 极低成本。

## 一、核心视频课程

### 入门级(0-1 个月)

| 课程 | 平台 | 时长 | 备注 |
|---|---|---|---|
| **吴恩达《机器学习》** | Coursera / B 站 | 40h | 经典,必看,B 站有中字 |
| **吴恩达《深度学习专项》** | Coursera | 60h | 比上面深,看完做 ML 不愁 |
| **李宏毅《机器学习》(台大)** | YouTube / B 站 | 50h | 中文,讲得活泼,推荐 |
| **李沐《动手学深度学习》** | B 站 | 50h | PyTorch 实战,代码导向 |
| **斯坦福 CS229** | 官网 / B 站 | 40h | 数学推导多,有数学基础推荐 |

### 速通版(适合赶时间)

| 课程 | 时长 | 备注 |
|---|---|---|
| **3Blue1Brown《神经网络》系列** | 1.5h | 4 集,可视化超强,必看 |
| **StatQuest《机器学习基础》** | 10h | 短小精悍,YouTube 频道 |

---

## 二、书籍(免费在线版)

### 必看

| 书 | 链接 | 备注 |
|---|---|---|
| **《动手学深度学习》(李沐)** | [d2l.ai/zh](https://d2l.ai/zh-v2/) | 中文免费,代码+理论结合 |
| **《机器学习》(周志华)西瓜书** | (实体书) | 国内经典 |
| **《统计学习方法》(李航)** | (实体书) | 数学推导扎实 |
| **《深度学习》(花书)** | [deeplearningbook.org](https://www.deeplearningbook.org/) | 英文,Goodfellow,大部头 |

### 速查

| 书 | 用途 |
|---|---|
| **《Hands-On Machine Learning》(Aurélien Géron)** | 工程实操指南 |
| **《Python 机器学习》(Sebastian Raschka)** | sklearn 实战 |

---

## 三、文档 & 教程

### 官方文档

- **scikit-learn**: [scikit-learn.org/stable](https://scikit-learn.org/stable/) — 教程章节很好
- **PyTorch**: [pytorch.org/tutorials](https://pytorch.org/tutorials/) — 60min Blitz 必看
- **Hugging Face**: [huggingface.co/learn/nlp-course](https://huggingface.co/learn/nlp-course) — NLP 免费课程,极推

### 中文社区资源

- **机器之心**: [jiqizhixin.com](https://www.jiqizhixin.com) — 论文翻译 + 行业新闻
- **量子位**: 关注公众号
- **新智元**: 关注公众号
- **PaperWeekly**: 论文解读

---

## 四、数据标注工具实操

### 必须跑通至少 1 个

| 工具 | 适合任务 | 难度 |
|---|---|---|
| **LabelStudio** | 通用(图像/文本/音频) | ⭐ 入门首选 |
| **CVAT** | 视频/复杂图像 | ⭐⭐ 视频标注最强 |
| **Doccano** | NLP(NER/分类/关系) | ⭐ 极简,推荐 NLP |
| **LabelImg** | 图像分类/检测 | ⭐ Python 写的,简单 |

### 实操建议

1. 选 LabelStudio 跑通(最通用)
2. 找 50-100 张猫狗图,标记 bounding box
3. 导出 COCO 格式
4. 写一篇笔记记录流程 → **可以发公众号** ✅

---

## 五、真题 & 模拟题

### 注意

- ⚠️ 国家职业技能鉴定**不公开真题**,网上流传的多是"机经"或"押题"
- ⚠️ 不要相信"内部资料""押题准 90%"等宣传
- ✅ 报名时评价机构会提供"考试大纲"和"复习指南",这是官方资料

### 可以做的练习

| 来源 | 类型 |
|---|---|
| **评价机构的官方复习材料** | 必看,最重要 |
| **国家职业技能鉴定中心题库** | 部分免费 |
| **牛客网 ML 题库** | 笔试题练手 |
| **力扣 ML 标签** | 算法题 |

---

## 六、实操环境搭建(必做)

### 选 1:本地

```bash
# Python 环境
brew install python@3.11   # macOS

# 创建虚拟环境
python3.11 -m venv venv
source venv/bin/activate

# 核心包
pip install jupyter numpy pandas scikit-learn matplotlib
pip install torch torchvision torchaudio
pip install transformers datasets

# 标注工具
pip install label-studio
label-studio start    # 浏览器打开 http://localhost:8080
```

### 选 2:云端(零配置)

| 平台 | 免费额度 | 备注 |
|---|---|---|
| **Google Colab** | 免费 T4 GPU 限时 | 最常用 |
| **Kaggle Notebooks** | 免费 30h/周 GPU | 数据集多 |
| **百度 AI Studio** | 免费 GPU | 国内访问快 |
| **阿里天池** | 免费 GPU | 比赛多 |

---

## 七、Cheat Sheet(考前一晚)

打印这几张,考前看一眼:

1. **scikit-learn algorithm cheat-sheet** — 算法选择决策树
   [scikit-learn.org/stable/tutorial/machine_learning_map](https://scikit-learn.org/stable/tutorial/machine_learning_map/)

2. **Microsoft Azure ML cheat sheet** — 类似上面

3. 自己整理的 [exam-knowledge.md](./exam-knowledge.md) 的二、三、四节

---

## 八、关注的人(B 站 / 知乎)

| 名字 | 平台 | 内容 |
|---|---|---|
| **李沐 mu_li** | B 站 | 动手学深度学习作者,论文精读系列必看 |
| **3Blue1Brown** | YouTube | 数学可视化 |
| **Andrej Karpathy** | YouTube | OpenAI 前员工,LLM 教程超棒 |
| **机器之心 Pro** | 公众号 / 知乎 | 深度报道 |
| **林子雨** | 知乎 | AI 基础 |

---

## 学习节奏建议

```
Week 1:  3Blue1Brown 神经网络(1.5h)+ 李宏毅 ML 前 10 节
Week 2:  李沐《动手学》前 5 章 + LabelStudio 实操
Week 3:  CNN/RNN/Transformer 章节 + 真题练习
Week 4:  做完所有真题 + 错题复盘 + 模拟考
```

---

## 总预算

| 项目 | 金额 |
|---|---|
| 报名费 | 500 元 |
| 网课(全免费) | 0 元 |
| 书(可借/电子版) | 0-100 元 |
| 算力(Colab 免费) | 0 元 |
| **总投入** | **500-600 元** |
| **预期收益(补贴)** | **2600 元** |
| **净赚** | **2000+ 元** |
