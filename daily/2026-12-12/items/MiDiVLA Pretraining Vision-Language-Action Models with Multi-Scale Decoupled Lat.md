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
url: "https://arxiv.org/abs/2612.16918v1"
published: "2026-12-10T15:22:19Z"
age_days: 1
score: 35
created: 2026-12-12
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA"]
---

# MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos

> [!summary] 这篇论文到底做了什么（基于摘要）
> MiDiVLA 让没有动作标注的互联网视频也能给机器人策略提供训练信号。它把关键的帧间变化集中到最粗的编码尺度，再用学出来的隐动作给视频打伪标签。

## 问题

训练视觉语言动作模型通常需要大量遥操作轨迹，因为视频能让模型看到物体怎么动，却没有记录机械臂发过什么指令。直接编码前后帧也有难处：物体位移、纹理和视角变化都可能进入表示。作者观察到，动作信息还会分散在多个量化尺度上，直接挑一层充当动作标签，很难知道它保留了多少有用变化。

### 用一个例子理解

理解用例（非论文实验）：输入两段把杯子推向垫子的视频，杯子的花纹和拍摄角度不同。粗尺度编码试着留下杯子朝垫子移动这件事，时间组合分支鼓励相邻推移片段具有可复用的表示。输出是给视频片段预训练用的隐动作标签，随后用带控制指令的机器人样本适配策略。

## 创新点或方法

MiDiVLA 先从多个粗细尺度编码帧间变化，再用退化约束把时间上关键的变化集中到最粗尺度。按作者的观察，约束加在其他尺度时，动作信息还有上游路径可走，最粗尺度没有这条路径，因此更容易把信息集中起来。这里的压缩旨在削弱外观细节，同时留下动作相关变化。时间组合分支进一步鼓励编码能跨帧复用。训练时先学习这种隐动作，再把它当作视频伪标签预训练 VLA，最后用有限机器人数据适配。摘要未说明部署时是否还调用隐动作编码器。

### 方法如何工作

1. 把视频里的变化编码到多个粗细尺度，给后续约束提供可以分工的表示。
2. 约束最粗尺度，让关键变化尽量留在那里，减少动作线索绕到上游尺度的机会。
3. 用时间组合分支鼓励可跨帧复用的变化，降低表示对个别画面细节的依赖。摘要只说明到此。
4. 把学到的隐动作用作视频伪标签，再用机器人数据适配预训练策略，使训练最终落到实际控制任务上。

### 必要术语

- 量化尺度：用不同粗细的离散编码描述变化；本文用它区分动作信息可能落在哪一级。
- 隐动作：从画面变化推得的内部动作表示；本文用它给没有控制记录的视频打标签。
- 动作泄漏：本来想集中到某一级的动作线索被其他尺度携带；本文据此选择约束的位置。

## 证据

摘要称，MiDiVLA 在 LARY 上的平均表示质量有竞争力，在以机器人为中心的划分上尤其突出，但没有给出具体分数、指标名或对手。用 EgoDex 预训练后，SimplerEnv 仿真的平均成功率从 52.1% 升到 64.6%，四项 Franka 真机任务的平均成功率从 38.7% 升到 61.7%。摘要未交代起始分数对应的完整配置，数字支持所报告设置中的收益，单凭它们难以分清粗尺度约束和时间组合分支的各自贡献。

## 局限

作者明确指出动作线索有跨尺度分散的问题。对结果仍值得核查的是，遇到相机移动或由旁人引起的物体变化时，编码是否仍能保留可供机器人学习的变化。真机证据覆盖四项 Franka 任务，跨机器人形态能否迁移仍待核查。

- **判断**：值得读到尺度约束和消融实验，因为最可借鉴的设计判断是约束应该放在哪一级。

## 研究关联

如果要从视频制造动作监督，可以先问动作线索实际落在哪些尺度、约束加下去后它还能往哪儿走。这个检查比凭分辨率直觉选一层更具体，尤其适合有多条信息传递路径的编码器。

### 下一步读哪里

先查各尺度动作信息的测量办法和施加约束前后的变化。再查粗尺度放置与时间组合分支是否分别做了消融，以及成功率对照是否匹配预训练数据和机器人适配预算。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-12/MiDiVLA Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Lat.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-language-action (VLA) models are promising for general-purpose robotic manipulation, but their reliance on large-scale teleoperated trajectories limits scalability. We propose \textbf{MiDiVLA}, a framework for learning latent actions from unlabeled Internet videos through multi-scale decoupled dynamics modeling. The framework is motivated by two empirical observations: (1) action information is distributed across multiple quantization scales rather than confined to any individual scale, and (2) scale-specific constraints can reshape this distribution, and the coarsest scale is the only placement with no upstream path for action leakage, which yields the clearest localization. MiDiVLA therefore applies a degeneration constraint to concentrate temporally critical dynamics at the coarsest scale, where compression suppresses appearance-specific information while preserving action-relevant transitions. A temporal composition branch further promotes reusable transition dynamics over frame-specific artifacts. The resulting latent actions provide pseudo-labels for VLA pretraining on Internet videos, followed by adaptation with limited robot data. We evaluate MiDiVLA on LARY, SimplerEnv, and four real-world Franka manipulation tasks. MiDiVLA achieves competitive average representation quality on LARY, with particular strength on robot-centric splits. With EgoDex pretraining, it improves average success from 52.1\% to 64.6\% in SimplerEnv and from 38.7\% to 61.7\% on the Franka tasks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16918v1
- Authors: Weiyu Zhao, Haozhe Xie, Shuo Yang, Sizhe Zhao, Huan Wang, Shuigen Wang, Qinglin Liu, Chenyang Wang, Shengping Zhang, Xiangyang Ji
- Published: 2026-12-10T15:22:19Z
- Age days: 1

</details>
