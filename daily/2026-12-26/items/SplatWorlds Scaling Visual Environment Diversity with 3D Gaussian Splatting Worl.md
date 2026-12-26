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
url: "https://arxiv.org/abs/2612.40948"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 42
created: 2026-12-26
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> SplatWorlds 把机器人与物体的交互记录下来，再把同一段交互放进许多不同的三维场景。最省钱的地方在于，换一个视觉环境时，可以复用已经采集好的操作过程。

## 问题

机器人可能在熟悉的厨房里抓得很准，换了台面、背景和房间布局就失败。要让策略见过更多环境，逐个场地收集真机演示很贵。摘要指出，已有合成方法也难同时兼顾画面真实感、场景多样性、生成规模和速度。这里真正想省掉的是每换一个环境就要重复完成的工作。

### 用一个例子理解

理解用例（非论文实验）：先记录机械臂从桌上拿起积木放进盒子的过程。保持桌面和盒子的相对位置不变，把这段过程分别放进木质厨房和白色实验室，得到画面不同、动作标签相同的训练样本。

## 创新点或方法

作者把静态场景与动态交互拆开。先自动生成多样的三维高斯场景，并转成机器人可操作的环境。机器人和物体之间符合物理约束的交互只需先采集一次，之后离线把交互与不同环境重新组合，形成策略训练样本。这样做的依据是，许多背景变化并不要求重新计算抓取过程。推理时由训练好的策略执行操作，摘要未说明部署时需要在线重建场景。

### 方法如何工作

1. 生成多样的三维静态场景，并转成可用于机器人操作的环境，为复用交互准备不同背景。
2. 采集符合物理约束的机器人与物体交互，保留可重复使用的动态过程。
3. 离线把交互放入多个场景，生成视觉条件不同的样本，减少重复采集。
4. 用重组数据训练策略，再分别检查未见环境和真机操作成绩，判断视觉多样性是否转化为成功率收益。

### 必要术语

- 3D Gaussian Splatting（3DGS）：用许多带位置、形状和颜色的高斯元素表示三维场景；本文用它生成并呈现多样环境。
- 交互种子：一段可复用的机器人与物体交互记录；它提供不同环境样本共有的动态过程。
- 边际生成成本：已有场景和交互之后，再多生成一个样本的代价；论文的速度优势按这个口径报告。

## 证据

摘要报告，单张 H20 上离线重组每个样本耗时 3.2 秒，相比二维世界模型 Cosmos 3，新增样本的生成速度为其 2,076.8 倍。SplatWorlds-1K 包含 1,116 个操作环境。在来自四种未见环境来源的基准上，使用该数据训练的 π₀.₅ 平均成功率为 82.7%，最佳 RoboSplat 设置为 72.4%。另在有限真机数据条件下，加入合成数据后真机成功率从 72.2% 升至 91.1%。两组成绩对应不同评测。

## 局限

速度数字只覆盖新增样本的重组成本，不能直接当作整个数据生产流程的加速比。另一个要核查的问题是，桌面高度、碰撞关系或遮挡改变后，哪些交互还能有效复用。

- **判断**：值得精读离线重组和计时口径，能否复用交互、前期成本能否摊薄，直接决定这套方法适不适合迁移。

## 研究关联

如果手头已有可靠的操作演示，但背景过于单一，可以先判断哪些场景变化不影响接触过程。把这部分变化放到离线数据生成阶段，一段演示就能覆盖更多视觉条件。

### 下一步读哪里

先找交互记录包含哪些状态、场景如何对齐、遮挡怎样处理。再看计时是否包含场景生成和首次采集，并核查真机对照组的数据量、任务种类及训练预算。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：42
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/SplatWorlds Scaling Visual Environment Diversity with 3D Gaussian Splatting Worl.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.40948v1 Announce Type: cross Abstract: Vision-language-action (VLA) models and visuomotor policies have advanced robot manipulation, yet their generalization to unseen environments remains limited by the lack of environment diversity in training data. Real-world data collection is costly, while existing synthetic data generation approaches often struggle to simultaneously achieve environment diversity, visual realism, scalability, and efficiency. We introduce SplatWorlds, a generative robot data engine built on 3D Gaussian Splatting (3DGS) world model that efficiently scales visual environment diversity. Our key insight is to decouple static visual environments from dynamic robot-object interactions. SplatWorlds automatically generates diverse and visually realistic 3DGS scenes, converts them into robot manipulation environments, collects physics-grounded interaction seeds once, and reuses them across multiple environments through low-cost offline environment recomposition. On a single H20 GPU, offline recomposition takes 3.2 seconds per sample, providing a $2{,}076.8\times$ marginal speedup over the 2D world model Cosmos 3. Moreover, we construct SplatWorlds-1K with 1,116 3DGS manipulation environments for diverse robot data synthesis, and SplatWorlds-Benchmark for policy evaluation across four unseen environment sources. Across these environments, $\pi_{0.5}$ trained on SplatWorlds data achieves an average success rate of 82.7%, compared with 72.4% for the best RoboSplat setting. When combined with limited real-world data, SplatWorlds further improves the real-world success rate of $\pi_{0.5}$ from 72.2% to 91.1%. These results demonstrate efficient scaling of environment diversity and improved cross-environment generalization.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40948
- Authors: Wenzhi He, Yang Li
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
