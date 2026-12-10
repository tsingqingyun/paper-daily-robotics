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
url: "https://arxiv.org/abs/2612.13011v1"
published: "2026-12-08T11:51:03Z"
age_days: 1
score: 32
created: 2026-12-10
concepts: ["世界模型"]
---

# MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling

> [!summary] 这篇论文到底做了什么（基于摘要）
> MoBridge 从一段操作中提取运动，再用目标初始画面、状态和身体类型生成目标场景里的操作视频。训练时，它用跨样本配对约束工作端怎么走，同时让目标的夹爪或手指按自身关节形式表达动作。

## 问题

把人手操作转到机械臂上时，需要保留任务相关的运动，还得适应新的外观、关节形式和镜头。只让模型重建原视频，模型即使重建得好，也可能把手的运动、物体变化、镜头移动和源画面的外观一起塞进同一份表示。换场景或换身体后，这份表示就可能连原场景的特征也一起带过去。

### 用一个例子理解

理解用例（非论文实验）。输入一段人手把方块从桌面移到托盘的视频，再给一张夹爪机器人的初始画面、状态和身体类型。模型把源操作的工作端运动交给目标条件专家，按夹爪的开合方式解释它，视频解码器再结合目标外观和相机条件生成一段夹爪搬运视频。

## 创新点或方法

在视频自重建之外，MoBridge 联合训练动作与相机轨迹重建，直接用预训练视频模型解码。Mixture-of-Transformers 用分组潜变量、掩码和受限注意力，限制主体运动、相机和目标外观三路信息怎样交互。训练时，目标条件专家用目标首帧、状态和身体类型解释源运动。跨配对动作监督保留源工具中心点运动，同时给目标提供适合自身的夹爪开合或手部关节监督。视频与相机损失仍各自做自重建。生成时用源运动、相机条件和目标外观组合出视频。摘要未说明视频解码器是否冻结，也未交代跨配对目标的具体推导规则。

### 方法如何工作

1. 用视频、动作和相机轨迹的重建信号共同训练潜在表示，给运动和相机信息各自提供约束。
2. 通过分组潜变量和有限的信息交互组织输入，让主体运动、相机和目标外观可以分别提供。
3. 把源运动交给带目标初始条件的专家，并用跨配对动作标签约束工作端运动及目标关节动作，让模型在训练时练习重新组合。
4. 生成时组合源运动、相机条件和目标外观，用预训练视频模型解码出目标场景的操作视频。

### 必要术语

- 潜在动作：模型内部用来表达运动的表示；文中把它作为不同场景和身体之间传递运动的接口。
- 工具中心点（TCP）：用来描述操作端如何移动的参考点；文中用它的运动作为跨配对时要保留的部分。
- 跨配对监督：把源运动与另一个样本的目标初始条件组合，并用导出的动作目标来训练；文中借此练习跨身体重组，无需录制对应的目标视频。

## 证据

摘要称，学出的接口可以组合主体运动、镜头运动和目标外观，用于跨场景和跨身体形态的视频生成。摘要未给出数据集、测试环境、比较对象、评价指标或量化结果。由此可以复述模型设计和作者报告的能力，但迁移保真度、成功范围，以及生成结果能否用于真机执行都需要另外核查。

## 局限

作者明确指出的是视频自重建可能把运动和外观等因素混在一起。我会核查工作端运动相同但抓取方式不同的任务，尤其是目标身体够不到原轨迹或接触条件改变时，生成视频能否保持动作合理。摘要给出的输出是视频，未交代仿真或真机闭环验证，也未给出可归因于分路设计的消融结果。

- **判断**：值得读到跨配对动作标签的构造细节，如果关心迁移质量，还要看跨身体实验怎样验证轨迹和关节动作。

## 研究关联

缺少成对的人手和机器人视频时，可以先问跨身体真正需要对齐的是什么。若任务主要依赖工作端的移动，就可以把这部分写成跨样本的动作约束，让不同身体各自表达如何开合或屈伸，省去为每个动作录制对应目标视频的要求。

### 下一步读哪里

先查源与目标坐标如何对齐，跨配对样本怎样选，目标的开合或关节标签如何导出。再查换相机、换外观和换身体是否分别评价，以及评估能否区分画面看起来自然与轨迹确实对齐。

- **概念**：世界模型
- **筛选分数**：32
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-10/MoBridge Learning Transferable Latent Actions for Cross-Embodiment World Modelin.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Transferring manipulation motion between human hands and robot arms requires preserving movement while adapting its appearance and articulation to a new scene and embodiment. Latent actions offer a unified interface, but video self-reconstruction alone can entangle body motion with source appearance, object dynamics, and camera changes. We present a latent-action world model that uses a pretrained video model directly as its decoder and jointly learns the latent interface through video, action, and camera-trajectory reconstruction. A Mixture-of-Transformers combines grouped latents, dual-mask feature conditioning, and restricted attention to separate body-motion and camera-conditioning paths from target-image appearance conditioning. A target-conditioned latent expert interprets source motion using the target's initial image, state, and embodiment. To train this recombination beyond self-reconstruction, cross-pair supervision preserves source tool-center-point (TCP) motion under target initial conditions while supervising target-specific gripper opening or hand articulation. These derived action targets require no recorded cross-embodiment video pairs; video and camera losses remain self-reconstruction objectives. The resulting interface supports composing source body motion, camera motion, and target appearance for cross-scene and cross-embodiment video generation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.13011v1
- Authors: Henglei Lv, Bailin Deng, Xiaoqiang Liu, Yan Zhou, Pengfei Wan, Lin Gao
- Published: 2026-12-08T11:51:03Z
- Age days: 1

</details>
