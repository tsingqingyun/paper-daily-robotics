---
type: update-item
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: body-excerpts
explanation_version: teaching-v1
reading_status: skimmed
needs_fulltext: true
summary_method: codex-abstract-explanatory
source: "arXiv Daily - Frontier Embodied AI Robotics Papers"
url: "https://arxiv.org/abs/2612.28879v1"
published: "2026-12-17T15:07:48Z"
age_days: 2
score: 41
created: 2026-12-20
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "机器人学习"]
---

# Native-RUA: Learning to Use Robots Beyond Action Policies

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> Native-RUA 让视觉语言模型看着现场写一小段可执行的机器人程序，用相机几何算准物体位置，动作完成或出错后再决定下一步。这样，机器人既能连续做动作，也有机会发现自己抓空了、目标移位了。

## 问题

机器人把插头拿起来以后，插座可能已经被碰歪。短时动作策略擅长完成熟悉的运动，却难以临时改计划。已有智能体要么受外部分割和抓取工具的能力限制，要么让模型从图像直接猜运动距离。逐步推理还会打断运动，消耗大量上下文。[S4](https://arxiv.org/html/2612.28879v1#S1.p1.1) [S5](https://arxiv.org/html/2612.28879v1#S1.p3.1) [S6](https://arxiv.org/html/2612.28879v1#S1.p5.1)

### 用一个例子理解

理解用例（非论文实验）：让机器人把积木放进小盒。模型先定位积木并生成抓取程序，确认夹住后抬起。此时有人挪了盒子，模型从新画面重新计算盒口位置，再生成放置动作。

## 创新点或方法

作者把识别物体和计算距离分开。模型负责在图像上指出目标，标定好的相机负责恢复空间位置，程序再规定手相对物体怎样移动。训练先学习空间定位和控制代码，再用示范微调，对数字预测额外考虑偏差大小。最后交替进行在线强化学习和成功轨迹微调，失败时尽量避免误罚前面正确的定位。部署时模型按子目标写代码，由执行器监控接触和抓取状态。[S14](https://arxiv.org/html/2612.28879v1#S2.F2) [S15](https://arxiv.org/html/2612.28879v1#S3.SS1.p1.1) [S16](https://arxiv.org/html/2612.28879v1#S3.SS1.SSS0.Px2.p1.1) [S17](https://arxiv.org/html/2612.28879v1#S3.SS4.p1.1) [S18](https://arxiv.org/html/2612.28879v1#S3.SS4.SSS0.Px1.p1.1) [S19](https://arxiv.org/html/2612.28879v1#S3.SS4.SSS0.Px2.p1.1) [S20](https://arxiv.org/html/2612.28879v1#S3.E3) [S21](https://arxiv.org/html/2612.28879v1#S3.SS4.SSS0.Px3.p1.1) [S22](https://arxiv.org/html/2612.28879v1#S3.E4) [S23](https://arxiv.org/html/2612.28879v1#S3.SS4.SSS0.Px3.p1.2)

### 方法如何工作

1. 模型读取指令、相机画面和机械臂状态，找到当前要操作的物体及其图像位置。
2. 利用不同视角中对应的像素计算三维位置，据此生成相对物体的接近、抓取和抬升路径。
3. 执行器连续运行程序，检查是否夹住物体。发生滑脱或接触卡顿时中止剩余动作，避免错误继续扩大。
4. 把新画面、实际到达的位置和抓取状态交回模型，保留仍有效的坐标，重新测量可能变化的目标。

### 必要术语

- 三维锚点：物体上一个有实际空间坐标的参考点；机器人以它为起点计算运动路径。
- 执行回执：程序运行后返回的结构化记录；让模型知道动作实际完成到了哪里。
- 状态版本记忆：给观察信息标明它属于哪个场景状态；帮助模型识别可能已经过期的位置。

## 证据

仿真中，9B 模型在 RoboDojo 成功率为 51.3%，比最佳后训练 VLA 高 12.7 个百分点。仅用干净场景训练后，在 RoboTwin 2.0 随机场景达到 55.6%，比 π₀.₅ 高 9.6 个百分点。LIBERO 系列平均为 84.4% [S9](https://arxiv.org/html/2612.28879v1#S1.p8.1)。更能解释机制的是独立消融设置中，改用单视角平面投影后，平均成功率从 83.9% 降至 41.5% [S24](https://arxiv.org/html/2612.28879v1#S4.SS4.p1.1)[S32](https://arxiv.org/html/2612.28879v1#S4.SS4.SSS0.Px1.p1.1)。这支持精确空间测量在该设置中的作用。

## 局限

作者明确说明，后两个训练阶段仍按基准分别训练权重 [S34](https://arxiv.org/html/2612.28879v1#S6.SS0.SSS0.Px3.p1.1)。真机展示了双臂操作，但节选没有对应的重复试验成功率。仿真在模型推理期间还会暂停 [S16](https://arxiv.org/html/2612.28879v1#S3.SS1.SSS0.Px2.p1.1)，现实中持续移动的目标能否及时跟上值得核查。

- **判断**：值得细读运行时设计和空间消融，尤其适合弄清多步操作中定位误差与决策失误怎样分别处理。

## 研究关联

如果布局经常变化，但抓取方式基本稳定，可以把示范里的运动改写成相对物体的偏移。模型学习手该从哪里靠近，物体今天摆在哪里则留给现场测量。

### 下一步读哪里

先看 [S14](https://arxiv.org/html/2612.28879v1#S2.F2)[S16](https://arxiv.org/html/2612.28879v1#S3.SS1.SSS0.Px2.p1.1) 的代码执行与回执，再对照 [S32](https://arxiv.org/html/2612.28879v1#S4.SS4.SSS0.Px1.p1.1) [S33](https://arxiv.org/html/2612.28879v1#S4.SS4.SSS0.Px2.p1.1) 看空间表示的影响。接着核查旧坐标何时失效，以及关闭异常中断后，任务成功率和推理轮数分别怎样变化。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 机器人学习
- **筛选分数**：41
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.28879v1
- 获取时间：2026-12-20T00:12:52.077900+00:00
- [S1] [正文 · 正文段落 1](https://arxiv.org/html/2612.28879v1#p1.1)
- [S2] [正文 · 正文段落 2](https://arxiv.org/html/2612.28879v1#fig1)
- [S3] [Native-RUA: Learning to Use Robots Beyond Action Policies · 正文段落 3](https://arxiv.org/html/2612.28879v1#abstract1.1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.28879v1#S1.p1.1)
- [S5] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.28879v1#S1.p3.1)
- [S6] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.28879v1#S1.p5.1)
- [S7] [1 Introduction · 正文段落 9](https://arxiv.org/html/2612.28879v1#S1.p6.1)
- [S8] [1 Introduction · 正文段落 13](https://arxiv.org/html/2612.28879v1#S1.p7.1)
- [S9] [1 Introduction · 正文段落 14](https://arxiv.org/html/2612.28879v1#S1.p8.1)
- [S10] [1 Introduction · 正文段落 16](https://arxiv.org/html/2612.28879v1#S1.T1.3)
- [S11] [2.1 Vision-Language-Action and World-Action Models · 正文段落 19](https://arxiv.org/html/2612.28879v1#S2.SS1.SSS0.Px1.p1.1)
- [S12] [2.1 Vision-Language-Action and World-Action Models · 正文段落 20](https://arxiv.org/html/2612.28879v1#S2.SS1.SSS0.Px2.p1.1)
- [S13] [2.2 Design-Driven Agent Frameworks · 正文段落 22](https://arxiv.org/html/2612.28879v1#S2.SS2.p2.1)
- [S14] [2.3 Data-Driven Agent Models · 正文段落 26](https://arxiv.org/html/2612.28879v1#S2.F2)
- [S15] [3.1 Overview and Formulation · 正文段落 28](https://arxiv.org/html/2612.28879v1#S3.SS1.p1.1)
- [S16] [3.1 Overview and Formulation · 正文段落 30](https://arxiv.org/html/2612.28879v1#S3.SS1.SSS0.Px2.p1.1)
- [S17] [3.4 Model Training · 正文段落 42](https://arxiv.org/html/2612.28879v1#S3.SS4.p1.1)
- [S18] [3.4 Model Training · 正文段落 43](https://arxiv.org/html/2612.28879v1#S3.SS4.SSS0.Px1.p1.1)
- [S19] [3.4 Model Training · 正文段落 44](https://arxiv.org/html/2612.28879v1#S3.SS4.SSS0.Px2.p1.1)
- [S20] [3.4 Model Training · 正文段落 45](https://arxiv.org/html/2612.28879v1#S3.E3)
- [S21] [3.4 Model Training · 正文段落 46](https://arxiv.org/html/2612.28879v1#S3.SS4.SSS0.Px3.p1.1)
- [S22] [3.4 Model Training · 正文段落 47](https://arxiv.org/html/2612.28879v1#S3.E4)
- [S23] [3.4 Model Training · 正文段落 48](https://arxiv.org/html/2612.28879v1#S3.SS4.SSS0.Px3.p1.2)
- [S24] [4.4 Ablation Studies · 正文段落 76](https://arxiv.org/html/2612.28879v1#S4.SS4.p1.1)
- [S25] [4.4 Ablation Studies · 正文段落 77](https://arxiv.org/html/2612.28879v1#S4.F6)
- [S26] [4.4 Ablation Studies · 正文段落 78](https://arxiv.org/html/2612.28879v1#S4.F7)
- [S27] [4.4 Ablation Studies · 正文段落 79](https://arxiv.org/html/2612.28879v1#S4.F9.fig1.1)
- [S28] [4.4 Ablation Studies · 正文段落 80](https://arxiv.org/html/2612.28879v1#S4.F9.fig1)
- [S29] [4.4 Ablation Studies · 正文段落 81](https://arxiv.org/html/2612.28879v1#S4.F9.fig2.1)
- [S30] [4.4 Ablation Studies · 正文段落 82](https://arxiv.org/html/2612.28879v1#S4.F9.fig2)
- [S31] [4.4 Ablation Studies · 正文段落 83](https://arxiv.org/html/2612.28879v1#S4.F10)
- [S32] [4.4 Ablation Studies · 正文段落 84](https://arxiv.org/html/2612.28879v1#S4.SS4.SSS0.Px1.p1.1)
- [S33] [4.4 Ablation Studies · 正文段落 85](https://arxiv.org/html/2612.28879v1#S4.SS4.SSS0.Px2.p1.1)
- [S34] [6 Limitations and Future Work · 正文段落 93](https://arxiv.org/html/2612.28879v1#S6.SS0.SSS0.Px3.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-20/Native-RUA Learning to Use Robots Beyond Action Policies.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robot manipulation requires precise motion and the ability to revise a plan when the scene changes or a motion fails. Vision-language-action (VLA) and world-action models (WAMs) learn short-horizon actions. Robot-use agents extend pretrained vision-language models (VLMs) to multi-turn control, often delegating perception and grasping to external modules or producing step-level actions with limited access to calibrated 3D geometry. We present \textbf{Native-RUA}, an open-weight VLM post-trained to write executable Python subgoals from RGB views and robot state. The VLM localizes targets in 2D, and calibrated camera geometry lifts those points to 3D anchors for object-relative motion. Guarded execution returns fresh observations and structured receipts at subgoal completion or motion anomalies. State-versioned memory carries forward usable 3D anchors and marks older observations for refresh after the scene changes. We curate robot trajectories and train the VLM to use general robot primitives through continual pre-training, supervised fine-tuning (SFT), and iterative online reinforcement learning with consolidation SFT. Native-RUA-9B achieves 51.3\% success on RoboDojo, 55.6\% on randomized RoboTwin~2.0 scenes after clean-only training, and 84.4\% mean success across LIBERO, LIBERO-PRO, and LIBERO-Plus. Physical dual-arm demonstrations show the runtime operating on calibrated hardware. Keywords: Robot-use-agent, Agentic embodied intelligence.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.28879v1
- Authors: Zidong Wang, Bolun Wang, Zile Wang, Runjia Qian, Guanjie Chen, Fan Xie, Xiaoyang Tang, Yaokun Li, Yuhan Zhou, Xingyu Lai, Zeyu Lu, Xiangyuan Xue, Fan Wu, Yunyi Li, Zexiang Liu, Fei Kang, Mengyin An, Yaohui Wang, Wanli Ouyang, Yang Liu, Yangguang Li
- Published: 2026-12-17T15:07:48Z
- Age days: 2

</details>
