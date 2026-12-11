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
url: "https://arxiv.org/abs/2612.14599"
published: "Thu, 10 Dec 2026 00:00:00 -0500"
age_days: 0
score: 43
created: 2026-12-11
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> GeoAct 让机器人围绕当前目标的位置生成动作。模型预测沿目标相对方向走多少，相机几何负责把这些量转换成三维控制指令。

## 问题

普通 VLA 从图像和指令直接预测控制命令。图像特征可能已经反映物体移位，但动作模型仍要自己学会位置变化该对应怎样的机器人运动。演示布局如果比较固定，模型就可能学到依赖布局的动作，在目标移动后调整不到位。

### 用一个例子理解

理解用例（非论文实验）：机械臂要移向桌上的杯子，新的画面显示杯子比原先靠右。TTS 从画面和指令中选出杯子，GAD 按新位置确定图像里的移动方向，再把预测的移动量和深度变化换成机械臂的三维控制命令。

## 创新点或方法

GeoAct 改了动作专家要输出的东西。TTS 先从指令和观测里选出交互目标，为动作提供参考位置。GAD 再按目标在图像中的位置定义运动方向，由动作专家预测运动幅度，结合深度变化和相机内外参解码出三维控制命令。训练时，动作专家学习这种目标相对的运动表示。推理时，解码使用当时选出的目标位置。摘要未说明训练标签如何构造、目标以什么频率更新。

### 方法如何工作

1. 联合读取指令和图像，选出当前要交互的物体，为动作确定参考位置。
2. 以该目标位置定义图像平面上的运动方向，使布局变化能直接改变解码所用的方向。
3. 用动作专家的预测确定移动幅度，形成图像位移并结合深度变化。
4. 用相机内外参将这些量转换成三维控制命令，让机器人能够沿实际空间方向运动。

### 必要术语

- 目标相对动作：运动方向以交互目标的位置为参考；GeoAct 用它把目标移位直接传给解码过程。
- 相机内参和外参：内参描述空间点如何投影到图像，外参描述相机与其他坐标系的相对位姿；本文用两者将图像位移和深度变化转换为控制指令。

## 证据

摘要称作者在多个仿真基准和真机任务上测试了 GeoAct，报告它在物体布局变化和机器人初始状态受扰时表现更好，并称模型仍然轻量。摘要没有给出基准名称、真机任务、对比模型、指标数值或模型规模，因此当前只能确认作者报告的改善方向。

## 局限

摘要强调的是布局和初始状态扰动。布局改变后从头执行，以及执行中目标突然移动，是两种不同的检验。我会核查真机测了哪一种、位移有多大，以及遮挡造成目标跟错时误差如何进入控制指令。

- **判断**：值得读到动作解码和扰动测试，看清几何负责了哪部分，以及目标位置是在什么时刻更新的。

## 研究关联

当指令能较明确地指向某个物体，且目标定位和相机标定可靠时，可以把视角和坐标转换交给几何计算，让模型学习任务所需的运动幅度。这样即使演示里很少见到某个布局，解码仍能利用观测到的新位置。

### 下一步读哪里

先核查 TTS 返回什么形式的目标位置，GAD 如何定义方向和处理深度变化。再查布局与初始状态扰动是否分开测量，以及是否有仅替换动作表示的对照来判断收益来源。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：43
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-11/GeoAct Explicit Geometric Action Decoding for Vision-Language-Action Models.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.14599v1 Announce Type: new Abstract: Vision-language-action (VLA) models provide an important foundation for generalist robot manipulation. Existing methods typically predict control commands conditioned on visual and language features. Although visual features retain information about changes in target position, the action expert must implicitly learn to translate this information into robot motion. Generated actions can therefore depend on demonstration layouts and struggle to adjust to target position changes during execution. We propose GeoAct, an Explicit Geometric Action Decoding framework that changes the action expert's output representation and decoding to generate motion relative to the interaction target. It consists of two connected modules. Task-related target selection (TTS) selects interaction targets from instructions and observations, providing a reference position for action generation. Geometric action decoding (GAD) defines image-plane motion directions relative to the target, uses the action expert's predictions to determine movement magnitudes, and converts the resulting image displacement and depth change into three-dimensional control commands using camera intrinsics and extrinsics. Thus, the action expert learns motion relative to the target, allowing actions to adjust as its position changes. Extensive experiments across multiple simulation benchmarks and real-world robot tasks demonstrate the superiority of our proposed method, particularly in adapting to changes in object layouts and perturbations to the robot's initial state, while maintaining a lightweight model.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.14599
- Authors: Jiahui Zhang, Dingran Dong, Yanfang Li, Jianhui Zhang, Liqi Yan, Bin Lin, Chao Yang, Pan Li
- Published: Thu, 10 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
