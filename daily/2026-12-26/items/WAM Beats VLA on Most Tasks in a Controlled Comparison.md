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
url: "https://arxiv.org/abs/2612.41454"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 35
created: 2026-12-26
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# WAM Beats VLA on Most Tasks in a Controlled Comparison

> [!summary] 这篇论文到底做了什么（基于摘要）
> WAM vs VLA 尽量统一动作预测模块、机器人数据和训练安排，比较视频模型与视觉语言模型谁更会控制机器人。最值得注意的是，W-WAM 训练时学习预测未来画面，部署时只看当前观测就能直接出动作。

## 问题

已有比较经常同时更换预训练骨干、动作预测模块和训练数据。即使世界动作模型胜出，也很难知道优势来自视频训练、动作模块设计，还是看过更多机器人示范。作者希望把这些因素尽量拆开。

### 用一个例子理解

理解用例（非论文实验）：给两种模型同一段把红杯放进盒子的示范。训练时两者都学机械臂动作，W-WAM 还要预测杯子随后出现在哪里。部署时桌上多了一个蓝杯，两者都只看当前画面和指令，直接输出抓取动作。

## 创新点或方法

Q-VLA 使用 Qwen3-VL-8B，W-WAM 使用 Wan2.2-TI2V-5B 和冻结的 5.7B 文本编码器。两边各自训练一个设计相同、参数量为 638M 的流匹配动作模块，使用相同机器人示范和训练安排。标准 W-WAM 在训练时额外预测未来视频，迫使模型学习当前状态之后可能发生什么。推理时两边都直接从当前观测生成动作。作者还移除视频监督重新比较，以检验这项训练任务的贡献。

### 方法如何工作

1. 选择规模相近的两种预训练骨干，配上相同设计且分别训练的动作模块，减少动作架构带来的差异。
2. 用相同示范和训练安排学习动作，同时让标准 W-WAM 预测未来画面，加入对后续场景的监督。
3. 部署时两种策略都根据当前观测直接生成动作，比较常规场景和扰动场景的任务成功率。
4. 移除 W-WAM 的视频监督再次训练，观察相对优势是否仍然存在，以判断辅助目标的贡献。

### 必要术语

- VLA：根据视觉观测和语言指令生成动作的模型，本文的 Q-VLA 使用视觉语言骨干。
- WAM：把世界变化的学习与动作预测结合起来的模型，本文的标准版本只在训练时预测未来画面。
- 动作专家：专门负责生成机器人动作的模块，两边使用相同设计以减少比较中的干扰因素。
- 视频监督：用示范中真实出现的后续画面作为预测目标，为动作学习提供额外训练信号。

## 证据

据摘要，在 LIBERO、RoboTwin 和 RoboCasa 共 114 个任务中，W-WAM 赢了 62 个，另有 20 个平局，三个基准的总体成功率均更高。它在 LIBERO 上领先 1.05 个百分点，在扰动版 LIBERO-Plus 和 LIBERO-Pro 上分别领先 6.43 和 9.08 个百分点。四个真机任务中，标准条件下两者成功率为 78% 和 72%，加入干扰物后为 40% 和 26.67%。最关键的消融是，六种基准与数据规模设置中，视频监督带来 10.65 至 16.00 个百分点的提升，去掉后 W-WAM 在六种设置中都落后于 Q-VLA。

## 局限

两种骨干的架构和预训练经历仍然不同。消融较有力地说明视频监督帮助了这里的 W-WAM，但没有证明所有视频骨干都优于视觉语言骨干。摘要也未给出两者训练算力和部署延迟的实测对比。

- **判断**：今天优先精读这篇的消融实验，去掉视频监督后胜负反转，比单看赢了多少任务更能指导训练目标的选择。

## 研究关联

如果训练数据包含连续视频，可以先尝试把未来画面预测作为辅助训练目标，同时保留部署时直接输出动作的路径。消融结果给出了具体理由，也说明评估时值得单独加入干扰物，常规场景可能低估两种训练方式的差距。

### 下一步读哪里

先核查视频损失与动作损失怎样加权、移除视频监督后训练预算是否一致。再看额外允许动作模块读取未来视频符号的变体，其相对标准 W-WAM 另有 0.50 至 4.67 个百分点的收益（摘要），需要结合推理成本判断。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/WAM Beats VLA on Most Tasks in a Controlled Comparison.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.41454v1 Announce Type: cross Abstract: Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA and W-WAM, on the same robot demonstrations and training schedules. Following Fast-WAM, W-WAM predicts future frames only during training, so both policies generate actions directly from the current observation at inference. W-WAM beats Q-VLA on most tasks: it wins 62 of 114 tasks across LIBERO, RoboTwin, and RoboCasa, with 20 ties, and achieves higher overall success on all three benchmarks. Under perturbations, it wins 29 of 40 tasks on LIBERO-Plus and 32 of 40 on LIBERO-Pro, and its lead in overall success grows from 1.05 percentage points on LIBERO to 6.43 and 9.08, respectively. Across four real-world tasks, W-WAM completes 78% of standard trials versus 72% for Q-VLA, and 40% versus 26.67% with distractors. The gap also widens with more data: on RoboCasa, doubling the demonstrations while halving the epochs raises W-WAM success from 60.25% to 64.92%, while Q-VLA declines from 57.25% to 51.50%. The advantage comes from video supervision: it raises success by 10.65-16.00 points across six benchmark and data-scale settings, and without it W-WAM trails Q-VLA in all six. Letting W-WAM's action expert also attend to future video tokens during both training and inference adds a further 0.50-4.67 points over standard W-WAM. Code repository: https://github.com/iPPLab/WAM-vs-VLA

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.41454
- Authors: Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan, Weihao Yu
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
