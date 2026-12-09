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
url: "https://arxiv.org/abs/2612.10381v1"
published: "2026-12-07T05:43:31Z"
age_days: 1
score: 41
created: 2026-12-09
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> VM-VLA 让单相机机器人在相机挪位后还能继续操作。训练时补出同一场景的新视角，让模型练习从一张图预测另一张，并学习用粗略相对视角调整动作，部署时视觉输入仍是一张 RGB 图。

## 问题

如果示范总从固定机位拍，策略可能把图里的特定外观和位置当成动作依据。相机重装后，任务和物体布局照旧，图上投影却变了。直接把几个额外机位混入训练只能覆盖稀疏的角度，也未必让模型把不同画面对应到同一个空间布局。[S8](https://arxiv.org/html/2612.10381v1#S1.p3.1)[S18](https://arxiv.org/html/2612.10381v1#S3.SS4.p1.1)

### 用一个例子理解

理解用例（非论文实验）：让机械臂把积木放进托盘。训练时以斜前方图像为输入，练习推断同一时刻侧面的画面，同时学习示范中的放置动作。相机后来改装到侧上方，策略从这一张新画面和指令输出抓放动作。

## 创新点或方法

VM-VLA 用预训练三维模型合成示范的新视角，填补离散机位之间的空档。再给模型一张输入图和目标相对位姿，让它重建同一时刻的另一视图，迫使图像表征保留跨视角能用的空间线索。动作预测还结合粗略的相对视角估计。推理时撤掉合成与重建模块，视觉输入维持单张 RGB。粗视角分支在部署时如何得到估计，所给节选未交代清楚。[S10](https://arxiv.org/html/2612.10381v1#S1.p5.1)[S16](https://arxiv.org/html/2612.10381v1#S2.F2)[S42](https://arxiv.org/html/2612.10381v1#A5.F4)

### 方法如何工作

1. 把同一示范时刻的主视图和辅助视图对齐，使不同画面能共享同一个动作标签。
2. 用三维模型生成更多机位的图像，扩大训练时会见到的投影变化。
3. 从单张图重建另一个已知相对位姿的视图，让编码器学习保留跨视角可用的空间信息。
4. 训练动作模块利用粗视角条件处理剩余的视角差异，再用单张图在未见机位测试操作。

### 必要术语

- 新视角合成：用已知图像生成另一机位的画面；在本文中用于补充训练图像。
- 跨视角重建：给一张图和目标位姿，预测同一时刻另一机位会看到什么；在本文中用作训练表征的辅助监督。
- 相对视角条件：对当前视角相对主机位变化的粗略描述；在本文中供动作预测使用。

## 证据

LIBERO 仿真中，原机位和新机位平均任务成功率分别为 84.6% 和 77.3%，同样用多视角数据训练的 π₀.₅ 为 76.6% 和 18.4%。RLBench 十项任务的新机位均值为 42.7%，对应最强对照 MoLeVLA 为 18.7%。[S21](https://arxiv.org/html/2612.10381v1#S3.T1.1) [S22](https://arxiv.org/html/2612.10381v1#S3.T1) [S23](https://arxiv.org/html/2612.10381v1#S4.T2.1) [S24](https://arxiv.org/html/2612.10381v1#S4.T2)[S41](https://arxiv.org/html/2612.10381v1#A3.SS1.p1.1) LIBERO 逐项加入合成视角、重建和位姿条件，新视角成功率从仅混入实拍多视角的 16.0% 依次升至 51.7%、71.2% 和 77.3%。[S30](https://arxiv.org/html/2612.10381v1#S4.T4.1)[S31](https://arxiv.org/html/2612.10381v1#S4.T4) SO-101 真机三项任务中，新机位均值为 77.8%，多视角训练的 π₀.₅ 为 25.6%。[S27](https://arxiv.org/html/2612.10381v1#S4.T3.1)[S28](https://arxiv.org/html/2612.10381v1#S4.T3)[S35](https://arxiv.org/html/2612.10381v1#S4.SS4.p1.1)

## 局限

作者指出，RLBench 上需要精细控制或精确对齐的任务仍然难做。[S43](https://arxiv.org/html/2612.10381v1#A6.SS2.p1.1) 常规仿真主要逐一改变机位分量，而且测试位姿落在增强覆盖范围内。更大偏移使用 LIBERO-Goal 单独验证，真机证据来自一台 SO-101 的三项任务。组合位姿变化和严重遮挡的效果仍值得核查。[S29](https://arxiv.org/html/2612.10381v1#S4.SS3.p1.1)[S34](https://arxiv.org/html/2612.10381v1#S4.T5)[S35](https://arxiv.org/html/2612.10381v1#S4.SS4.p1.1)[S40](https://arxiv.org/html/2612.10381v1#A1.SS1.p1.1)

- **判断**：值得读到 LIBERO 的逐项消融和真机协议，前者量出各步骤的增益，后者说明实际测试换过哪些机位。

## 研究关联

当部署只能装一台相机，额外机位仍可以在采集时用来提供监督。可以先做一个只随机混入各机位图像的对照，再检查要求模型预测同一时刻的另一视图，能否提供额外收益。

### 下一步读哪里

先读 [S16](https://arxiv.org/html/2612.10381v1#S2.F2)[S42](https://arxiv.org/html/2612.10381v1#A5.F4) 理清重建的输入和监督，再用 [S30](https://arxiv.org/html/2612.10381v1#S4.T4.1)[S31](https://arxiv.org/html/2612.10381v1#S4.T4)[S41](https://arxiv.org/html/2612.10381v1#A3.SS1.p1.1) 核对仅混入相同机位数据的对照。复现时重点查第 3.5 节的相对位姿估计从哪里来，以及是否依赖部署前标定。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：41
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.10381v1
- 获取时间：2026-12-09T00:12:47.866886+00:00
- [S1] [VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning · 正文段落 1](https://arxiv.org/html/2612.10381v1#abstract1.1)
- [S2] [VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning · 正文段落 2](https://arxiv.org/html/2612.10381v1#p1.1)
- [S3] [VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning · 正文段落 3](https://arxiv.org/html/2612.10381v1#p1.2)
- [S4] [VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning · 正文段落 4](https://arxiv.org/html/2612.10381v1#p1.3)
- [S5] [VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning · 正文段落 5](https://arxiv.org/html/2612.10381v1#S0.F1)
- [S6] [1 Introduction · 正文段落 7](https://arxiv.org/html/2612.10381v1#S1.p1.1)
- [S7] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.10381v1#S1.p2.1)
- [S8] [1 Introduction · 正文段落 9](https://arxiv.org/html/2612.10381v1#S1.p3.1)
- [S9] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.10381v1#S1.p4.1)
- [S10] [1 Introduction · 正文段落 11](https://arxiv.org/html/2612.10381v1#S1.p5.1)
- [S11] [1 Introduction · 正文段落 12](https://arxiv.org/html/2612.10381v1#S1.p6.1)
- [S12] [1 Introduction · 正文段落 13](https://arxiv.org/html/2612.10381v1#S1.I1.i1)
- [S13] [1 Introduction · 正文段落 14](https://arxiv.org/html/2612.10381v1#S1.I1.i2)
- [S14] [1 Introduction · 正文段落 15](https://arxiv.org/html/2612.10381v1#S1.I1.i3)
- [S15] [2.1 Monocular Vision-Language-Action · 正文段落 16](https://arxiv.org/html/2612.10381v1#S2.SS1.p1.1)
- [S16] [2.1 Monocular Vision-Language-Action · 正文段落 17](https://arxiv.org/html/2612.10381v1#S2.F2)
- [S17] [2.2 Multi-Camera Vision-Language-Action · 正文段落 18](https://arxiv.org/html/2612.10381v1#S2.SS2.p1.1)
- [S18] [3.4 Cross-View Reconstruction · 正文段落 29](https://arxiv.org/html/2612.10381v1#S3.SS4.p1.1)
- [S19] [3.4 Cross-View Reconstruction · 正文段落 34](https://arxiv.org/html/2612.10381v1#S3.SS4.p4.1)
- [S20] [3.4 Cross-View Reconstruction · 正文段落 37](https://arxiv.org/html/2612.10381v1#S3.F3)
- [S21] [3.4 Cross-View Reconstruction · 正文段落 38](https://arxiv.org/html/2612.10381v1#S3.T1.1)
- [S22] [3.4 Cross-View Reconstruction · 正文段落 39](https://arxiv.org/html/2612.10381v1#S3.T1)
- [S23] [4 Experiments · 正文段落 52](https://arxiv.org/html/2612.10381v1#S4.T2.1)
- [S24] [4 Experiments · 正文段落 53](https://arxiv.org/html/2612.10381v1#S4.T2)
- [S25] [4.1 Training Details · 正文段落 54](https://arxiv.org/html/2612.10381v1#S4.SS1.p1.1)
- [S26] [4.1 Training Details · 正文段落 55](https://arxiv.org/html/2612.10381v1#S4.F4)
- [S27] [4.1 Training Details · 正文段落 56](https://arxiv.org/html/2612.10381v1#S4.T3.1)
- [S28] [4.1 Training Details · 正文段落 57](https://arxiv.org/html/2612.10381v1#S4.T3)
- [S29] [4.3 Novel-view Evaluation · 正文段落 59](https://arxiv.org/html/2612.10381v1#S4.SS3.p1.1)
- [S30] [4.3 Novel-view Evaluation · 正文段落 60](https://arxiv.org/html/2612.10381v1#S4.T4.1)
- [S31] [4.3 Novel-view Evaluation · 正文段落 61](https://arxiv.org/html/2612.10381v1#S4.T4)
- [S32] [4.3 Novel-view Evaluation · 正文段落 62](https://arxiv.org/html/2612.10381v1#S4.SS3.p2.1)
- [S33] [4.3 Novel-view Evaluation · 正文段落 63](https://arxiv.org/html/2612.10381v1#S4.T5.1)
- [S34] [4.3 Novel-view Evaluation · 正文段落 64](https://arxiv.org/html/2612.10381v1#S4.T5)
- [S35] [4.4 Real-world Experiments · 正文段落 66](https://arxiv.org/html/2612.10381v1#S4.SS4.p1.1)
- [S36] [4.4 Real-world Experiments · 正文段落 67](https://arxiv.org/html/2612.10381v1#S4.SS4.p2.1)
- [S37] [4.5 Ablation Study · 正文段落 68](https://arxiv.org/html/2612.10381v1#S4.SS5.p1.1)
- [S38] [4.5 Ablation Study · 正文段落 69](https://arxiv.org/html/2612.10381v1#S4.F5)
- [S39] [5 Conclusion · 正文段落 73](https://arxiv.org/html/2612.10381v1#S5.p1.1)
- [S40] [A.1 Novel-view Evaluation · 正文段落 82](https://arxiv.org/html/2612.10381v1#A1.SS1.p1.1)
- [S41] [C.1 Multi-view Training Setting · 正文段落 93](https://arxiv.org/html/2612.10381v1#A3.SS1.p1.1)
- [S42] [E.2 Cross-view Reconstruction Quality · 正文段落 117](https://arxiv.org/html/2612.10381v1#A5.F4)
- [S43] [F.2 RLBench Task-wise Performance · 正文段落 129](https://arxiv.org/html/2612.10381v1#A6.SS2.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-09/VM-VLA Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Re.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Monocular Vision-Language-Action (VLA) policies offer a simple and deployable interface for robot manipulation, requiring only a single RGB image at inference time. However, they remain highly sensitive to camera viewpoint changes. Even when the scene and language instruction remain unchanged, shifts in camera pose can substantially degrade task performance. This sensitivity arises because fixed-view demonstrations can encourage policies to rely on view-specific appearance cues. We propose VM-VLA, a viewpoint-robust monocular VLA framework that leverages multi-view information during training while preserving the standard single-image inference interface. VM-VLA increases viewpoint diversity through novel-view observations generated by a pretrained 3D foundation model, encourages geometry-aware representations with cross-view reconstruction, and conditions action prediction on coarse relative viewpoint changes. Together, these training signals enable a monocular policy to benefit from multi-view geometric cues without requiring additional cameras at test time. Across two simulation benchmarks and real-world robot experiments, VM-VLA consistently improves performance under the original camera viewpoint, as well as robustness to unseen viewpoints, outperforming existing VLA baselines while retaining the simplicity of standard monocular VLA inference.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.10381v1
- Authors: Hoonhee Cho, Jae-Young Kang, Youngho Kim, Taeyeop Lee, Minjun Kang, Kuk-Jin Yoon
- Published: 2026-12-07T05:43:31Z
- Age days: 1

</details>
