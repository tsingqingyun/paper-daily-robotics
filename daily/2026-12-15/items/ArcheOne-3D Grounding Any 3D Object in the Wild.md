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
url: "https://arxiv.org/abs/2612.19038v1"
published: "2026-12-11T18:59:59Z"
age_days: 3
score: 33
created: 2026-12-15
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# ArcheOne-3D: Grounding Any 3D Object in the Wild

> [!summary] 这篇论文到底做了什么（基于摘要）
> ArcheOne-3D 让模型看一张图、读一句指令，直接给出目标物体在三维空间中的包围框。它还可以读取深度信息，帮助判断物体的位置和范围。

## 问题

机器人听到“拿靠近桌沿的那个盒子”，既要分辨指的是哪个盒子，又要知道它在空间里占多大范围。以二维图像理解为主的多模态模型，即便能指出正确的画面区域，也难以直接提供物理交互需要的三维位置和尺寸。

### 用一个例子理解

理解用例（非论文实验）：画面里有两个纸盒，指令是“找出显示器后面的纸盒”。模型先根据物体关系确定目标，再结合画面和可选深度信息，输出包住该纸盒的三维框，供后续程序读取。

## 创新点或方法

作者把语言理解和三维定位放进同一项预测任务，让模型根据指令直接输出结构化三维框。为支持训练，作者在类别标签和二维提示等常规任务之外，设计了四类自然语言指令定位任务，覆盖语义推理和空间理解，并构建相应数据集。推理时输入图像与指令，可额外提供深度图，输出一个或多个目标框。摘要未说明三维框的坐标编码、深度融合方式、训练损失，以及下游 VLA 如何使用该模型。

### 方法如何工作

1. 把图像、深度图、三维框与指令回答组织成训练数据，让语言描述有对应的空间监督。
2. 通过多类定位任务训练模型，使它既能根据语义选择对象，也能处理空间关系。具体训练流程在摘要中未说明。
3. 推理时读取图像和自然语言指令，必要时利用额外深度信息，判断指令指向哪些物体。
4. 直接输出结构化三维框，使程序能够读取目标的空间位置和范围。

### 必要术语

- 三维指代定位：根据一句话找出所指物体并确定其三维范围，是本文的核心任务。
- 三维包围框：在空间中包住物体的盒子，用于表示目标的位置和尺寸。具体参数格式待核查。
- 深度图：记录画面各处距离信息的图。本文允许把它作为额外输入，辅助空间判断。

## 证据

摘要列出的数据规模为 85.8 万张图像及对应深度图、469 万个三维框、850 万组指令回答，平均每张图 5.47 个框。作者在七类指令、四个定位基准上评估，报告优于专用单目三维定位模型和空间理解模型，但未给出具体定位指标与分项差距。基于它构建的 VLA 在 RoboTwin2.0 上成功率提高 4.2%（摘要），原文未明确这是相对增幅还是百分点。

## 局限

下游成功率提高说明这套模型在所测设置中有帮助。要判断收益有多少来自三维定位训练，还得核查对照组的数据量、模型规模和深度输入是否一致。摘要没有提供真机验证依据。

- **判断**：建议先读任务构造和三维框表示，再看下游对照实验，它们决定了这套空间能力能否迁移到新的操作任务。

## 研究关联

值得借鉴的是让模型输出可单独检查的空间结果。机器人抓错东西时，可以先看框是否选中了正确对象，再看位置、大小是否合理，从而把指令理解错误与空间估计误差分开排查。

### 下一步读哪里

核查四类新增任务分别要求哪些推理，三维框采用什么坐标系和尺度。再对照纯图像与额外输入深度时的结果，并确认 RoboTwin2.0 的基线、增幅口径及 VLA 接入方式。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：33
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/ArcheOne-3D Grounding Any 3D Object in the Wild.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Multimodal large language models (MLLMs) have established a general-purpose interface for visual-language understanding, enabling strong performance across various vision tasks. However, most existing MLLMs remain fundamentally 2D-centric. These paradigms are insufficient for spatial intelligence systems that must interact with the physical world, where instructions should relate to objects in 3D. We present ArcheOne-3D, a 3D-native MLLM that extends the MLLM paradigm from 2D image-language understanding to instruction-guided 3D object grounding. Given an image and a natural-language instruction, ArcheOne-3D identifies the objects referred to by the instruction and directly outputs structured 3D bounding boxes. Moreover, it can interpret depth input to further enhance spatial perception. To support this capability, we introduce four natural language instruction-based 3D grounding tasks alongside conventional tasks using labels and 2D prompts, covering semantic reasoning and spatial understanding. We build a large-scale dataset spanning these tasks, containing 858K images and depth maps, 4.69M 3D boxes, and 8.50M instruction-response pairs, with an average of 5.47 boxes per image. Extensive experiments across seven instruction types and four grounding benchmarks show that ArcheOne-3D outperforms specialist monocular 3D grounding models and spatial understanding models, demonstrating strong instruction understanding and spatial localization capabilities. Notably, VLA models built on ArcheOne-3D improve the success rate on RoboTwin2.0 by 4.2%, highlighting its potential for downstream task transformation. The code is available at https://github.com/ArcheOne-AI/ArcheOne-3D.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.19038v1
- Authors: Dingkang Liang, Sifan Tu, Yilin Zhao, Luofei Tan, Xin Zhou, Xianjin Wu, Yiran Guan, Xiang Bai
- Published: 2026-12-11T18:59:59Z
- Age days: 3

</details>
