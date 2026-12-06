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
url: "https://arxiv.org/abs/2612.05268v1"
published: "2026-12-03T08:51:17Z"
age_days: 2
score: 45
created: 2026-12-06
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> CrossWAM 让机械臂在没有目标机器人示范的情况下，换机械臂、换相机也能尝试同一任务。它预测去掉源机械臂外观的未来画面，执行一部分动作后，用新画面修正这一段里还没执行的动作。

## 问题

机器人外形一换，同一抓取动作在图像里可能完全不同；相机高度一变，同一物体位置也会投影到别的像素。常见做法在固定机器人和相机上微调，或者假定做跨机器人迁移时相机配置固定。若策略一次预测并执行整段动作，视角造成的偏差就可能一直积累到这一段结束 [S2](https://arxiv.org/html/2612.05268v1#S1.p1.1) [S3](https://arxiv.org/html/2612.05268v1#S1.F1) [S4](https://arxiv.org/html/2612.05268v1#S1.p2.1) [S5](https://arxiv.org/html/2612.05268v1#S1.p3.1)。

### 用一个例子理解

理解用例（非论文实验）。给换了高机位的机械臂一张桌面图和指令“把杯子放到杯垫上”。模型预测杯子的移动和夹爪轨迹，执行一小段后看到杯子比预测更靠左，校正器据此更新剩余动作，输出调整过的接近与放置指令。

## 创新点或方法

训练时，CrossWAM 给头部视角的未来视频补去源机械臂所在区域，用夹爪轨迹保留动作线索；腕部画面仍用原图。校正器用源机器人轨迹中对齐和错时的画面对训练，学习预测两状态之间的相对动作。部署时先预测视频和动作，再用执行后的观测对照预测，修改余下的动作。近处未来帧少做几步去噪，先交给校正器使用 [S6](https://arxiv.org/html/2612.05268v1#S1.p4.1)[S18](https://arxiv.org/html/2612.05268v1#S3.SS3.SSS0.Px1.p1.1) [S19](https://arxiv.org/html/2612.05268v1#S4.SS1.SSS0.Px2.p1.1)。

### 方法如何工作

1. 处理源机器人示范的头部视角未来画面，擦去机械臂外观并留下夹爪轨迹，形成视频预测目标。
2. 用源轨迹构造匹配与错时画面对，教校正器识别偏差并预测相对动作。
3. 在目标机器人上用当前图像和语言指令预测未来视频与动作段，让近帧提前可用。
4. 执行部分动作后取新观测，与对应预测比较，修正段内还没执行的动作。

### 必要术语

- 世界动作模型（WAM）：同时预测未来观测和动作的模型；在本文中，未来画面是执行时的反馈参照。
- 动作段：一次预测的一串动作；在本文中可以在执行中途修改尚未执行的部分。
- 视频修补：依据周围画面填补被遮去的区域；在本文中用于去掉训练视频里的源机械臂外观。
- 异步去噪：给不同时间的预测帧分配不同生成步数；在本文中让近期画面更早可用。

## 证据

RoboTwin 2.0 双臂仿真以默认相机下的 Aloha-AgileX 为源。换到未见 ARX 并降低相机，CrossWAM 成功率 56.7%，该列最强对照 34.6%；换到未见 Franka 并降低相机，成功率 28.5%，对照最高 13.7% [S20](https://arxiv.org/html/2612.05268v1#S4.T1) [S21](https://arxiv.org/html/2612.05268v1#S4.T1.10)。真机用 ARX 和未见的 Piper，跨四种条件相对预训练 Fast-WAM，抓放平均成功率从 67.5% 到 85.0%，擦白板从 30.0% 到 45.0% [S24](https://arxiv.org/html/2612.05268v1#S4.T2.8) [S25](https://arxiv.org/html/2612.05268v1#S4.F4)。首个预测视频延迟从 559 ms 到 288 ms，这项指标计到视频首次输出 [S27](https://arxiv.org/html/2612.05268v1#S4.T3.1) [S28](https://arxiv.org/html/2612.05268v1#S4.T3) [S29](https://arxiv.org/html/2612.05268v1#S4.SS4.SSS0.Px1.p1.1)。

## 局限

仿真消融支持两项设计在所测条件下配合有效，特征聚类只提供表征变化的线索 [S29](https://arxiv.org/html/2612.05268v1#S4.SS4.SSS0.Px1.p1.1) [S30](https://arxiv.org/html/2612.05268v1#S4.F6) [S31](https://arxiv.org/html/2612.05268v1#S4.SS4.SSS0.Px2.p1.1)。真机表覆盖的平台、任务和机位有限，所给节选未明确每个条件的试验次数。我会再核查夹爪轨迹转成目标机器动作时，对标定和控制接口有什么要求。

- **判断**：值得读到校正器的训练样本和组件消融，弄清为何换了外观以后，直接比较两幅画面反而可能误导控制。

## 研究关联

如果要用预测来修正动作，先检查预测与实拍之间最大的差异是不是你真想纠正的事。论文的 ARX 仿真消融里，只加校正器会掉分；先改未来画面的表示，再加校正器才在换视角时明显获益 [S27](https://arxiv.org/html/2612.05268v1#S4.T3.1) [S28](https://arxiv.org/html/2612.05268v1#S4.T3) [S29](https://arxiv.org/html/2612.05268v1#S4.SS4.SSS0.Px1.p1.1)。

### 下一步读哪里

先对照错时训练样本 [S18](https://arxiv.org/html/2612.05268v1#S3.SS3.SSS0.Px1.p1.1) 和组件消融 [S27](https://arxiv.org/html/2612.05268v1#S4.T3.1) [S28](https://arxiv.org/html/2612.05268v1#S4.T3) [S29](https://arxiv.org/html/2612.05268v1#S4.SS4.SSS0.Px1.p1.1)，再看真机表 [S24](https://arxiv.org/html/2612.05268v1#S4.T2.8) 中哪些列同时改变了机器人和机位。实现时重点查补画所需的掩码、目标动作坐标如何定义，以及多久修正一次最合适 [S35](https://arxiv.org/html/2612.05268v1#A4.T8)。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：45
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.05268v1
- 获取时间：2026-12-06T00:10:11.922226+00:00
- [S1] [CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation · 正文段落 1](https://arxiv.org/html/2612.05268v1#abstract1.1)
- [S2] [1 Introduction · 正文段落 2](https://arxiv.org/html/2612.05268v1#S1.p1.1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.05268v1#S1.F1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.05268v1#S1.p2.1)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2612.05268v1#S1.p3.1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.05268v1#S1.p4.1)
- [S7] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.05268v1#S1.I1.i1)
- [S8] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.05268v1#S1.I1.i3)
- [S9] [2 Related Work · 正文段落 11](https://arxiv.org/html/2612.05268v1#S2.p1.1)
- [S10] [2 Related Work · 正文段落 12](https://arxiv.org/html/2612.05268v1#S2.p2.1)
- [S11] [2 Related Work · 正文段落 13](https://arxiv.org/html/2612.05268v1#S2.p3.1)
- [S12] [2 Related Work · 正文段落 14](https://arxiv.org/html/2612.05268v1#S2.p4.1)
- [S13] [2 Related Work · 正文段落 15](https://arxiv.org/html/2612.05268v1#S2.p5.1)
- [S14] [3.1 Problem Formulation and Preliminary · 正文段落 18](https://arxiv.org/html/2612.05268v1#S3.SS1.p1.1)
- [S15] [3.1 Problem Formulation and Preliminary · 正文段落 19](https://arxiv.org/html/2612.05268v1#S3.E1)
- [S16] [3.1 Problem Formulation and Preliminary · 正文段落 20](https://arxiv.org/html/2612.05268v1#S3.SS1.p1.2)
- [S17] [3.1 Problem Formulation and Preliminary · 正文段落 22](https://arxiv.org/html/2612.05268v1#S3.SS1.p1.3)
- [S18] [Refiner training. · 正文段落 35](https://arxiv.org/html/2612.05268v1#S3.SS3.SSS0.Px1.p1.1)
- [S19] [Training details. · 正文段落 46](https://arxiv.org/html/2612.05268v1#S4.SS1.SSS0.Px2.p1.1)
- [S20] [Training details. · 正文段落 47](https://arxiv.org/html/2612.05268v1#S4.T1)
- [S21] [Training details. · 正文段落 48](https://arxiv.org/html/2612.05268v1#S4.T1.10)
- [S22] [Results. · 正文段落 53](https://arxiv.org/html/2612.05268v1#S4.SS3.SSS0.Px3.p1.1)
- [S23] [Results. · 正文段落 54](https://arxiv.org/html/2612.05268v1#S4.T2)
- [S24] [Results. · 正文段落 55](https://arxiv.org/html/2612.05268v1#S4.T2.8)
- [S25] [Results. · 正文段落 56](https://arxiv.org/html/2612.05268v1#S4.F4)
- [S26] [Component ablation. · 正文段落 57](https://arxiv.org/html/2612.05268v1#S4.F5)
- [S27] [Component ablation. · 正文段落 58](https://arxiv.org/html/2612.05268v1#S4.T3.1)
- [S28] [Component ablation. · 正文段落 59](https://arxiv.org/html/2612.05268v1#S4.T3)
- [S29] [Component ablation. · 正文段落 60](https://arxiv.org/html/2612.05268v1#S4.SS4.SSS0.Px1.p1.1)
- [S30] [Component ablation. · 正文段落 61](https://arxiv.org/html/2612.05268v1#S4.F6)
- [S31] [Embodiment-agnostic representation. · 正文段落 62](https://arxiv.org/html/2612.05268v1#S4.SS4.SSS0.Px2.p1.1)
- [S32] [5 Conclusion · 正文段落 64](https://arxiv.org/html/2612.05268v1#S5.p1.1)
- [S33] [B.2 Baseline evaluation details and clean-scene results · 正文段落 77](https://arxiv.org/html/2612.05268v1#A2.SS2.p2.1)
- [S34] [B.3 Comparison with cross-embodiment and camera-robustness methods · 正文段落 80](https://arxiv.org/html/2612.05268v1#A2.SS3.p1.1)
- [S35] [Refinement interval. · 正文段落 105](https://arxiv.org/html/2612.05268v1#A4.T8)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/CrossWAM Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Generalist robot policies, including vision-language-action (VLA) models and world-action models (WAMs), are typically pre-trained on data from many embodiments and then fine-tuned for one fixed robot, camera, and control interface. This coupling makes a trained policy difficult to reuse once the robot morphology or the camera configuration changes, even when the task and the underlying object dynamics are unchanged. We therefore study zero-shot cross-embodiment transfer, in which a policy trained on a single source embodiment must control robots never seen during training, under camera configurations never seen either, without collecting any target demonstration. Our starting point is that, how a task should unfold (how objects move and how contacts form) is largely independent of the robot that executes it, whereas the source robot's appearance is tightly bound to one particular arm and camera. Building on this observation, CrossWAM comprises three components. First, we make the imagined future of a world-action model embodiment-agnostic, removing the source arm by video inpainting and re-expressing its motion as an abstract gripper trace. Second, because a viewpoint change reprojects the same world state onto different pixels and thereby biases the predicted actions, we close the loop with an \textit{imagination--observation refiner} that compares the imagined future against what actually happened after execution and corrects the actions not yet executed. Third, an asynchronous denoising schedule assigns fewer denoising steps to near-future frames, reducing first-video latency by $48.5\%$. On the bimanual RoboTwin~2.0 benchmark, which jointly varies embodiment and camera pose, CrossWAM improves success rate by up to $22.1\%$ over the strongest prior method, and real-robot experiments on two platforms confirm that it transfers under simultaneous embodiment and viewpoint shift.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05268v1
- Authors: Qiwei Li, Jun Guo, Xicheng Gong, Nan Sun, Peiyan Li, Xinghang Li, Tao Kong, Yadong Mu, Jiahuan Zhou
- Published: 2026-12-03T08:51:17Z
- Age days: 2

</details>
