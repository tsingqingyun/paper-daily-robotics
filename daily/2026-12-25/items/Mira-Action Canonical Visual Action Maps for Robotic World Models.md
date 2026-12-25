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
url: "https://arxiv.org/abs/2612.36781"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 35
created: 2026-12-25
concepts: ["世界模型", "具身智能评测与基准"]
---

# Mira-Action: Canonical Visual Action Maps for Robotic World Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> Mira-Action 把机器人动作画成一串与视频逐像素对齐的坐标图，让视频模型能看懂机器人哪一部分正在往哪里移动。模型也能反过来预测这些图，再由解码器把图变成机器人可执行的指令。

## 问题

视频模型从大量画面中学到了运动和交互规律，但机器人通常接收关节角度等少量控制数字。一个关节转动后，画面里哪些部位会动、怎样动，模型得自己建立联系。换一种机械臂，控制数字的含义还可能随之改变。

### 用一个例子理解

理解用例（非论文实验）输入一段机械臂合拢夹爪的视频。模型给左右指尖表面标出各自在参考姿态中的坐标，连续几帧里两组标记在画面上逐渐靠近。求解器根据这些对应关系估计夹爪开合变化，输出相应的控制序列。

## 创新点或方法

Mira-Action 给机器人表面各点一个稳定的身份。先规定一个固定参考姿态，再让当前图像中每个有效的机器人像素记录对应表面点在参考姿态中的归一化坐标。机械臂移动后，同一个表面点出现在新的像素位置，记录的坐标仍然相同。训练时，坐标图既可以作为条件，让模型预测动作带来的未来画面，也可以作为预测目标，让模型从视频恢复动作，或同时预测未来画面和动作图。推理时，可用学好的神经解码器，或利用表面对应关系、无需额外训练的优化求解器，把预测图转回控制指令。

### 方法如何工作

1. 选定机器人参考姿态，为表面点确定固定坐标，使不同时间和视角下的同一点能被认出。
2. 把这些坐标写入当前画面对应的机器人像素，得到与视频对齐的动作表示。
3. 把连续坐标图用作输入条件或学习目标，让模型建立身体运动与未来画面之间的联系。
4. 对需要执行的预测图进行解码，利用学习到的映射或表面对应关系，恢复特定机器人的动作。

### 必要术语

- 规范坐标图（CCM）：每个机器人像素记录其对应表面点在固定参考姿态中的位置；本文用它表示机器人身体如何运动。
- 表面对应关系：识别不同画面中哪些像素来自机器人身上的同一点；优化求解器据此反推运动。
- 跨本体训练：让不同身体结构的机器人共享训练过程；本文统一视觉表示，同时保留各机型自己的动作解码方式。

## 证据

摘要称，在 RoboTwin2.0 仿真中，视频预测、动作恢复和策略表现均有改善。真机操作实验显示模型能应对视觉干扰和物体位置变化。另有 RGB 与坐标图配对预训练实验，为扩大训练规模提供了初步依据。摘要没有给出基线名称、各项指标数值、真机任务数量或不同训练规模的收益，无法据此估算实际改进幅度。

## 局限

稳定的表面身份能帮助建立对应关系，但遮挡时仍可能有多种关节姿态符合可见画面。我会核查求解器需要哪些机器人几何和相机信息，以及跨机器人训练时每种机型要额外准备多少数据。

- **判断**：值得精读坐标图的构造和逆向求解过程，这两处决定了视觉表示能否准确、及时地变成可执行动作。

## 研究关联

如果想让多种机器人共享视频训练数据，可以把共同学习的部分放在可见的身体运动上，把每台机器特有的控制方式留给最后的解码环节。这样就能分别检查视觉预测错在哪里，以及动作转换又引入了多少误差。

### 下一步读哪里

先弄清训练用坐标图怎样得到，再看神经解码与优化求解在误差、速度、遮挡下的差别。最后核查跨机型实验是否包含未见机器人，以及新机型的解码器如何获得。

- **概念**：世界模型 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/Mira-Action Canonical Visual Action Maps for Robotic World Models.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.36781v2 Announce Type: replace Abstract: Pretrained video diffusion models provide rich priors over motion and interaction, but low-dimensional, embodiment-specific robot commands lack direct alignment with their visual representations. We introduce Mira-Action, a visual action representation that expresses robot motion as sequences of pixel-aligned canonical coordinate maps (CCMs). Each valid robot pixel stores the normalized coordinates of its corresponding surface point in a fixed reference pose, providing consistent surface encoding across time and views independently of texture and illumination. Mira-Action serves as both a conditioning signal for action-conditioned world modeling and a prediction target for robot action prediction. This formulation supports action recovery from RGB videos and joint prediction of future videos and visual action maps. Predicted maps are converted into executable actions through either a learned neural decoder or an optimization-based solver, with the latter exploiting canonical surface correspondences without additional training. Mira-Action also provides a common visual format for cross-embodiment training, with robot-specific action decoding. Experiments on RoboTwin2.0 demonstrate improved video prediction, action recovery, and policy performance. Real-world manipulation experiments demonstrate robustness to visual distractors and changes in object position. Additional RGB-CCM pretraining experiments further suggest that Mira-Action is scalable. Project Page: https://vast-eden.ai/?p=mira-action

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.36781
- Authors: Zeyuan He, Tianjia Liu, Yang-Tian Sun, Zehuan Huang, Rui Wang, Yan-Pei Cao, Li Jiang, Xiaojuan Qi
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
