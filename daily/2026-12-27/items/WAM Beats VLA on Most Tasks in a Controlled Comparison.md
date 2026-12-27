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
url: "https://arxiv.org/abs/2612.41454v1"
published: "2026-12-24T18:59:52Z"
age_days: 2
score: 35
created: 2026-12-27
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# WAM Beats VLA on Most Tasks in a Controlled Comparison

> [!summary] 这篇论文到底做了什么（基于摘要）
> W-WAM 在训练机器人动作的同时，要求模型预测未来画面，部署时仍然可以看着当前画面直接出动作。在这组受控比较中，拿掉预测视频的训练任务，它对 Q-VLA 的优势就消失了。

## 问题

想知道视频生成模型和视觉语言模型谁更适合控制机器人，直接比较已有系统很难得到答案。它们往往连动作预测网络、训练数据和训练安排都不同，成功率差距可能来自其中任何一项。

### 用一个例子理解

理解用例（非论文实验）：机器人要把杯子推到桌边。训练时输入当前画面和指令，模型既学手该往哪推，也学杯子随后会出现在何处。部署时看到杯子的位置，直接输出推动动作。

## 创新点或方法

作者分别用 Qwen3-VL-8B 和 Wan2.2-TI2V-5B 搭建 Q-VLA 与 W-WAM，后者另有冻结的 5.7B 文本编码器。两边各自训练一个结构相同的 638M 参数动作网络，使用相同示范和训练安排。关键区别是标准 W-WAM 训练时还要预测未来画面，让模型学习当前操作之后场景会怎样变化。推理时两边都直接根据当前观察生成动作，无须先生成一段视频。

### 方法如何工作

1. 为两种骨干配上同结构的动作网络，减少控制模块差异对比较的影响。
2. 用同一批示范学习动作，W-WAM 同时学习预测后续画面，获得关于场景变化的训练信号。
3. 部署时省去未来画面预测，让两种策略都从当前观察直接生成动作。
4. 再撤掉 W-WAM 的视频监督重新比较，检查优势是否仍然存在。

### 必要术语

- 视频监督：用示范中的后续画面作为预测目标；让模型在学习动作时也学习场景变化。
- 流匹配：训练模型把噪声逐步变成目标样本；两种策略都用这种方式生成机器人动作。

## 证据

据摘要，在 LIBERO、RoboTwin、RoboCasa 三个仿真基准的 114 项任务中，W-WAM 赢 62 项、平 20 项，三个基准总体成功率均领先。领先幅度从 LIBERO 的 1.05 个百分点扩大到两个扰动版本的 6.43 和 9.08 个百分点。四项真机任务中，常规条件为 78% 对 72%，有干扰物时为 40% 对 26.67%。最关键的消融覆盖六种基准和数据规模设置，视频监督带来 10.65 至 16.00 个百分点的增益，去掉后全部落后于 Q-VLA。

## 局限

消融有力支持视频监督对这套 W-WAM 的作用，但两种预训练骨干仍有差异，不能据此断言所有视频骨干都优于视觉语言骨干。真机只覆盖四项任务，摘要也未给出试验次数和波动范围。

- **判断**：值得精读视频监督消融和扰动实验，它们比标题里的胜负更能指导下一次训练设计。

## 研究关联

如果部署时无法承担视频生成开销，仍值得在训练时利用示范中本来就有的后续画面。可以先固定动作网络和数据，只改变是否预测未来，检验这种额外监督是否值得。

### 下一步读哪里

先核查视频预测损失怎样影响动作网络，再看训练计算量是否可比。摘要还报告让动作网络在训练和推理时都读取未来视频信息能再增 0.50 至 4.67 个百分点，值得对照其推理时延。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/WAM Beats VLA on Most Tasks in a Controlled Comparison.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA and W-WAM, on the same robot demonstrations and training schedules. Following Fast-WAM, W-WAM predicts future frames only during training, so both policies generate actions directly from the current observation at inference. W-WAM beats Q-VLA on most tasks: it wins 62 of 114 tasks across LIBERO, RoboTwin, and RoboCasa, with 20 ties, and achieves higher overall success on all three benchmarks. Under perturbations, it wins 29 of 40 tasks on LIBERO-Plus and 32 of 40 on LIBERO-Pro, and its lead in overall success grows from 1.05 percentage points on LIBERO to 6.43 and 9.08, respectively. Across four real-world tasks, W-WAM completes 78% of standard trials versus 72% for Q-VLA, and 40% versus 26.67% with distractors. The gap also widens with more data: on RoboCasa, doubling the demonstrations while halving the epochs raises W-WAM success from 60.25% to 64.92%, while Q-VLA declines from 57.25% to 51.50%. The advantage comes from video supervision: it raises success by 10.65-16.00 points across six benchmark and data-scale settings, and without it W-WAM trails Q-VLA in all six. Letting W-WAM's action expert also attend to future video tokens during both training and inference adds a further 0.50-4.67 points over standard W-WAM. Code repository: https://github.com/iPPLab/WAM-vs-VLA

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.41454v1
- Authors: Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan, Weihao Yu
- Published: 2026-12-24T18:59:52Z
- Age days: 2

</details>
