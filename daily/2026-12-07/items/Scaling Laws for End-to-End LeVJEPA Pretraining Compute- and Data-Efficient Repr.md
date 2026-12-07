---
type: update-item
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: abstract
explanation_version: teaching-v1
reading_status: skimmed
needs_fulltext: true
summary_method: codex-abstract-explanatory
source: "arXiv Daily - Frontier Embodied AI Robotics Papers"
url: "https://arxiv.org/abs/2612.06223v1"
published: "2026-12-03T18:29:31Z"
age_days: 3
score: 27
created: 2026-12-07
concepts: ["AI 核心知识地图"]
---

# Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning

> [!summary] 这篇论文到底做了什么（基于摘要）
> LeVJEPA 的研究回答了一个训练预算问题：视频表征模型要继续做大时，新增算力该用来加参数还是加数据？作者分别拟合了重复使用数据和主要使用新数据时的规律，两种情况下都发现新增算力更偏向扩大模型。

## 问题

视频 JEPA 在表示空间做预测，但训练者仍得决定编码器多大、视频用多少，以及同一批数据要看几遍。训练数据有限时，常会重复看同一批视频。重复训练下得到的预算配比未必适用于不断补充新视频的情形。另一个问题是，预训练测试损失下降，是否伴随下游任务可用的能力。

### 用一个例子理解

理解用例（非论文实验）。团队手里有一批仓库视频，可以多训练几个轮次，也可以每轮加入新拍片段。先根据数据供应选择对应的训练条件，再用小规模试验比较几组编码器大小和视频用量，得到在给定算力下优先尝试的配比，最后用实际操作任务的表现核验。

## 创新点或方法

研究的改动在实验设计。作者先在允许多遍使用数据的条件下训练到收敛，拟合规模和测试损失的关系，再在名义上一遍、以新数据为主的条件下另拟一条规律。这样可以分别估计两种训练条件下，给定算力该如何分配给模型和数据。作者再把不同规模的预训练测试损失与下游表现对照。摘要未说明下游评估使用冻结编码器还是进一步微调，也未给出拟合公式和算力计算细节。

### 方法如何工作

1. 改变视频编码器的参数规模并测预训练测试损失，得到不同规模的比较点。
2. 在允许重复看数据的条件下训练到收敛，拟合这一条件下的损失变化。
3. 用名义上一遍且以新数据为主的条件另做拟合，以便比较两种数据使用方式。
4. 用拟合规律推算给定算力下的模型与数据配比，并用下游任务检查较低损失是否伴随更高表现。

### 必要术语

- JEPA：在学习到的表示空间中做预测的架构；LeVJEPA 将这种思路用于视频表征学习。
- 缩放律：根据试验拟合出的规模与损失关系；本文针对两种数据使用条件分别估计。
- 计算最优配比：在给定算力下让估计损失最低的模型和数据组合；这里用它回答新增预算怎么分配。

## 证据

摘要给出的范围是 550 万至 10.1 亿参数的编码器，预训练视频约 17 万小时。作者报告，随规模变化，测试损失与图像识别、视频理解和机器人操作的下游表现强相关。两种拟合都把新增算力更多分给模型规模，主要使用新数据时，计算最优数据量近似随模型大小的平方根增长。摘要未给拟合误差、相关系数、下游分数或具体既有规律的对照。结论适用于所研究的模型族和训练范围，损失与下游表现的相关性本身无法确立因果。

## 局限

新数据实验在摘要中是名义上一遍，且只是以新数据为主。我的待核查问题是重复比例如何计算，以及平方根关系对拟合区间和数据混合是否敏感。能否沿用到更大的模型或不同视频分布，还需要额外证据。

- **判断**：值得读到拟合方法、算力记账和下游评估协议。用于预算估算时，这些条件与指数本身同样重要。

## 研究关联

如果视频供应是约束，算力规划时值得把增加新数据和多看几遍旧数据分开算。两种训练条件有各自的拟合规律，可以用来形成实验配比的起点，再用本任务的下游指标检查该配比是否合适。

### 下一步读哪里

先核查算力、数据量、名义一遍和收敛的定义，以及新数据比例如何统计。随后看拟合误差和对数据区间的敏感性。下游部分要确认各规模是否使用同一评估协议，以及机器人操作是在仿真还是真机上测的。

- **概念**：AI 核心知识地图
- **筛选分数**：27
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-07/Scaling Laws for End-to-End LeVJEPA Pretraining Compute- and Data-Efficient Repr.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

The Joint-Embedding Predictive Architecture (JEPA) is a new paradigm of machine learning that learns and predicts in representation space rather than input space, and has thus received wide interest due to its promise in vision and robotics. However, until now, there has been no systematic study of how JEPA pretraining scales. In this work, we study a video JEPA model, LeVJEPA, and derive its scaling laws for encoders of 5.5M--1.01B parameters pretrained on approximately 170,000 hours of video data. We establish an empirical scaling law for training to convergence, a protocol that reflects the current practice of training for more than one pass over data mixtures due to the limited amount of available data. We show that the test loss correlates strongly with downstream performance on tasks across image recognition, video understanding, and robotic manipulation as a function of scale, indicating that the reduction in test loss predicted by our scaling law translates into improved capabilities. We further study the limit of fresh data by fitting a scaling law over one nominal pass, composed mostly of fresh data, and make contact with scaling laws found in the prior literature. Both scaling laws show that LeVJEPA is data efficient, more so on fresh data, and that its compute-optimal allocation assigns a larger share of additional compute to model size than to data. On fresh data, the compute-optimal data size grows nearly as the square root of the model size, suggesting that training on fresh data at larger scales may be possible with aggressive scaling of model parameters, which becomes more useful as fresh data become harder to obtain.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.06223v1
- Authors: Andy Zeyi Liu, Haoran Sun, Yagiz Devre, Lukas Kuhn, Michael Li, Lucas Maes, Lucas Baker, Randall Balestriero, John Sous
- Published: 2026-12-03T18:29:31Z
- Age days: 3

</details>
