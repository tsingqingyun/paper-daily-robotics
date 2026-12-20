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
url: "https://arxiv.org/abs/2612.29037v1"
published: "2026-12-17T16:11:43Z"
age_days: 2
score: 31
created: 2026-12-20
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising

> [!summary] 这篇论文到底做了什么（基于摘要）
> DirectAct 让机器人看完当前场景后，一次就预测出接下来的一段动作。它保留原来的模型结构，只改变动作模块的输入和训练目标，在多项测试中取得了接近十步去噪的控制成功率。

## 问题

机器人通常需要连续预测一段动作，例如机械臂接下来怎样移动、何时闭合夹爪。常用的流匹配方法从噪声出发，反复调用动作模块修正结果，拖慢了控制。直接把原方法的计算步数砍到一步，又可能明显降低成功率。问题在于，预测动作本身是否需要这么多轮计算？

### 用一个例子理解

理解用例（非论文实验）：给机械臂一张桌面图像和“拿起红杯子”的指令。模型理解杯子的位置后，动作专家从置零的动作内容输入出发，一次输出靠近杯子、下降和闭合夹爪的一段控制指令。

## 创新点或方法

传统方法训练模型学习怎样逐步把噪声变成示范动作。DirectAct 保留负责理解场景的主干和动作专家，把投影后的动作内容嵌入置零，让模型依据场景等条件直接预测整段动作，训练时用机器人示范提供监督。这样，模型从训练开始就在练习一次给出最终答案。推理时只需一次前向计算，省去随机采样和逐步积分，也无需另一个教师模型教它。Fast-WAM 原本的视频预测任务仍然保留。

### 方法如何工作

1. 用原有主干处理场景和任务条件，保留模型已有的感知能力。
2. 把投影后的动作内容嵌入置零，去掉需要逐步修正的随机动作起点。
3. 训练时直接比较预测动作段与示范动作段，让一次计算承担完整预测任务。
4. 推理时调用一次动作专家得到整段动作，再通过闭环控制根据新观测继续决策。

### 必要术语

- 动作块（action chunk）：连续多个时刻的动作组成的一段序列；本文一次预测整段。
- 流匹配（flow matching）：学习如何把初始噪声逐渐变成目标样本；传统动作专家需要沿这个变化过程多次计算。
- 动作专家：模型中负责生成机器人控制指令的部分；本文保留其架构并改变训练方式。

## 证据

摘要报告，两种架构内部均匹配训练数据和预算。在 Fast-WAM 的 RoboTwin 仿真中，常规单步流匹配和 MeanFlow 的平均成功率均落后十步基线超过 12 个百分点，DirectAct 落后不到 0.25 个百分点。在 π 风格 VLA 的 LIBERO 测试中，它落后最优方法 0.5 个百分点。四项 Franka 真机任务的平均成功率也与十步方法接近。动作专家加速 7.74～9.47 倍，整个策略加速 1.19～1.98 倍，单次训练更新成本相近。

## 局限

摘要特别指出，多路线测试中，每个场景只有一条示范路线时，DirectAct 表现相当或更好。我会继续核查同一场景存在多条相互冲突的示范路线时，确定性预测会不会给出一条不可执行的折中路线。四项真机任务也不足以覆盖所有操作类型。

- **判断**：值得精读训练目标和多路线实验，尤其要弄清楚什么样的示范分布允许机器人放心省掉去噪。

## 研究关联

如果已有一个表现不错但运行太慢的动作模型，值得先保留主干、数据和训练预算，单独替换动作生成目标。这能直接检验迭代采样究竟贡献了多少控制能力，也比同时更换网络和数据更容易解释结果。

### 下一步读哪里

我会先核查动作监督的具体损失和动作表示，再看多路线实验怎样改变示范分布，最后对照动作专家与整套策略的耗时，判断实际部署能省多少时间。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：31
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-20/DirectAct Action Experts Can Just Predict the Action Chunk without Denoising.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Flow-matching action experts in world action models (WAMs) and vision-language-action models (VLAs) typically generate action chunks through iterative denoising. Can direct prediction reduce computation while preserving control performance? We introduce DirectAct, a deterministic approach that preserves the architecture of both the conditioning backbone and the action expert. We set the projected action content embeddings to zero and directly supervise the full action chunk using robot demonstrations. DirectAct requires a single forward pass, with no noise sampling, velocity integration, or teacher distillation. We compare action generation methods in two Mixture-of-Transformers (MoT) models, Fast-WAM and a $π$-style VLA based on $π_{0.5}$. We match training data and budgets within each setting and retain the video prediction objective in Fast-WAM. On Fast-WAM/RoboTwin, both one-step integration of conventional flow matching and MeanFlow trail the ten-step baseline by over 12 percentage points in mean success rate, whereas DirectAct falls short by less than 0.25 points. On $π$-style VLA/LIBERO, DirectAct trails the best method by just 0.5 percentage points. With Fast-WAM, DirectAct and ten-step flow matching achieve similar mean success rates across four real-world Franka tasks. On RoboTwin, DirectAct also reaches high closed-loop success rates earlier in training than the ten-step baseline. In controlled multi-route tests, DirectAct achieves comparable or higher closed-loop success than ten-step flow matching when each scene has one demonstrated route. Relative to ten-step flow matching, DirectAct speeds up the action expert by $7.74$ to $9.47\times$ and the full policy by $1.19$ to $1.98\times$ at a similar cost per training update. In both architectures, direct prediction combines strong control performance with efficient learning and inference without iterative denoising.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.29037v1
- Authors: Yuanhao Guo, Junhao Tan, Hejun Zhang, Boxuan Dong, Bin Xiao, Junyi Hu, Zhenxiong Tan, Weihao Yu
- Published: 2026-12-17T16:11:43Z
- Age days: 2

</details>
