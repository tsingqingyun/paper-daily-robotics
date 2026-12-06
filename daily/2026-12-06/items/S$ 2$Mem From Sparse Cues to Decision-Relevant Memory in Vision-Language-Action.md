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
url: "https://arxiv.org/abs/2612.06133v1"
published: "2026-12-03T17:35:14Z"
age_days: 2
score: 36
created: 2026-12-06
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> S²Mem 帮机器人记住只出现过一瞬、后来却会改变动作的画面。它在旧帧即将被淘汰时挑出值得保留的事件，还在训练时要求模型从记忆里恢复被遮住的历史特征。

## 问题

长程操作中，决定最后该拿哪个物体的线索可能早已离开视野。给策略增加历史输入也未必有用，因为演示中的大多数动作看当前画面就能猜对，常规动作微调很少惩罚模型忽视历史，甚至可能削弱它原本读懂旧画面的能力。

### 用一个例子理解

理解用例（非论文实验）：相机起初拍到左盒亮灯，后来灯熄灭，两个盒子看起来完全一样。亮灯帧在离开近期窗口时被存入关键帧库，策略到分拣阶段读取那段信息，再伸手取左盒。

## 创新点或方法

模型同时保有近期画面、压缩后的机器人自身运动历史和动态关键帧库。近期帧即将移出窗口时，结合视觉线索和事后可见的运动判断要不要留下。训练时用 LoRA 限制视觉语言模型的更新，完整微调动作专家，并训练记忆查询恢复被遮住的旧事件的冻结 DINOv2 特征。执行时，策略读取积累的记忆来选动作。摘要未说明关键帧评分公式或动作模块如何读取记忆。

### 方法如何工作

1. 保留近期画面，并压缩机器人自身运动历史，让系统既有局部细节也能参考更长的动作轨迹。
2. 旧帧要退出窗口时，用视觉线索和随后发生的运动判断是否存入关键帧库，让短暂事件有机会留下。
3. 训练时遮住部分历史事件，让记忆查询恢复其视觉特征，给稀少的历史依赖动作补充学习信号。
4. 用受限的视觉语言模型更新和完整的动作专家微调连接记忆与动作，执行时从保留的历史中取证。

### 必要术语

- 本体感知：机器人对自身关节或姿态的测量；在本文中提供可压缩的运动历史。
- LoRA：用小规模可训练更新适配原模型；在本文中限制视觉语言模型的改动范围。
- 冻结 DINOv2 特征：由参数固定的视觉模型生成的表示；在本文中作为历史事件重建的目标。

## 证据

摘要报告，RoboTwin-MeM 成功率 96.3%，比 EventVLA 高 21.1 个百分点。RMBench 为 85.3%（+17.5 个百分点），两台双臂平台的七个真机设置为 80.9%（+41.4 个百分点），后两项未指明增幅对应的基线。反事实替换视觉历史时，目标切换准确率为 92.0%，直接检验了测试条件下动作是否随历史变化。

## 局限

历史替换支持被干预的历史输入会影响这些试次的选目标，三个训练和记忆设计各自贡献多少仍需看消融。我还会核查关键帧库对极短线索和更长任务是否稳定，七个真机设置只覆盖已测试的条件。

- **判断**：值得读到关键帧保留规则和历史替换协议，这两处能回答它存住了什么、动作又怎样受那段历史影响。

## 研究关联

测记忆策略时，可以设计当前画面相同、先前线索不同的成对试次。总体成功率可能被大量只看当前画面就能解决的样本拉高，而目标是否随历史切换更能区分模型有没有用到那条线索。

### 下一步读哪里

先查哪些视觉与运动信号触发留帧、记忆库装满时怎样淘汰。再看反事实实验是否固定当前视图和其他输入，以及分别移除重建目标和受限微调后，目标切换会怎样变。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：36
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/S$ 2$Mem From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1) decisive visual cues are fleeting during execution, and (2) most demonstrated actions are predictable from the current view alone, causing standard action fine-tuning to erode historical readout and action reliance. To tackle this dual-sparsity challenge, we propose S$^2$Mem, a memory framework that enables VLA policies to retain, interpret, and actively act upon past visual evidence. Specifically, S$^2$Mem addresses this challenge through three key designs: (1) Multi-Scale Event Memory, which combines a recent visual window, discrete cosine transform (DCT)-encoded proprioceptive history, and a dynamic keyframe bank to retain critical frames at eviction using visual cues and retrospective motion; (2) Representation-Preserving Adaptation, which constrains Vision-Language Model (VLM) updates via Low-Rank Adaptation (LoRA) while fully adapting the action expert to preserve historical readout without auxiliary visual question answering (VQA) or subtask text supervision; and (3) Masked Past-Event Reconstruction, which trains memory queries to recover frozen DINOv2 features of masked historical events to compensate for sparse action supervision. Among the compared methods, S$^2$Mem achieves state-of-the-art performance, with success rates of 96.3% on RoboTwin-MeM, where it outperforms EventVLA by 21.1 percentage points (pp), as well as 85.3% on RMBench (+17.5 pp) and 80.9% across seven real-world settings on two bimanual platforms (+41.4 pp). Furthermore, counterfactual visual-history interventions yield 92.0% target-switch accuracy, confirming closed-loop reliance on past visual evidence.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.06133v1
- Authors: Jiahang Bai, Leyang Wang, Zixuan Huang, Wenxuan Guo, Xutao Sun, Kaixi Ying, Xiaowen Qin, Ze Chen, Erjin Zhou, Yixing Gao
- Published: 2026-12-03T17:35:14Z
- Age days: 2

</details>
