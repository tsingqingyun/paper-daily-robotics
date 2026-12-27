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
url: "https://arxiv.org/abs/2612.39846v1"
published: "2026-12-23T19:12:18Z"
age_days: 3
score: 39
created: 2026-12-27
concepts: ["多模态基础模型", "Sim2Real", "具身智能评测与基准"]
---

# Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space

> [!summary] 这篇论文到底做了什么（基于摘要）
> Spatial Coding First Exam 考察视觉语言模型能否看一张照片，写出一个尺寸和位置接近真实世界、可以运行的三维场景程序。它还让机器人在重建场景里规划动作，检查空间理解究竟能不能用。

## 问题

模型能看出杯子在桌上，并不意味着它知道杯子距离机械臂多远、桌面有多高。机器人规划需要这些带实际尺度的几何信息。单独考察深度预测，又难以判断模型能否把物体身份、空间布局和外观组织成可执行的场景。

### 用一个例子理解

理解用例（非论文实验）：输入一张桌面照片，模型写出桌子、杯子和挡在前面的盒子的尺寸与位置。运行程序后，规划器计算一条绕开盒子的抓取路径，再检查执行时是否发生碰撞。

## 创新点或方法

作者把空间理解变成编写三维程序的任务，再从几何、语义和视觉三个方面检查程序重建出的场景。评测还比较仅使用彩色图像和额外提供深度信息的重建方式，并把重建结果交给下游任务使用。这是一项评测工作，摘要没有说明是否对参评模型额外训练，也没有交代程序接口和深度辅助的具体实现。

### 方法如何工作

1. 给模型输入真实场景图像，要求它输出可执行的三维程序，让空间判断有可检查的结果。
2. 运行程序得到重建场景，分别检查几何尺寸、物体语义和视觉外观，定位不同类型的错误。
3. 改变是否提供深度信息，比较重建误差和仿真任务成功率，检验额外几何信息的用途。
4. 在真实场景对应的重建环境里规划轨迹，再交给实体机器人执行，检查规划结果能否落地。

### 必要术语

- 度量空间：位置和距离具有实际尺度；机器人据此计算运动距离和碰撞风险。
- AbsRel：预测深度与真实深度之差的绝对值除以真实深度后取平均；越小代表相对误差越低。
- δ₁：预测深度与真实深度的比值落在规定范围内的像素占比；越高说明达标的像素越多。
- Real2Sim2Real：把现实场景重建到仿真中，再将仿真规划结果带回现实；用于检查重建结果的实际用途。

## 证据

据摘要，在六个数据集上，GPT-6.3 Astra 仅凭单张未标定 RGB 图像，在 AbsRel 和 δ₁ 两项宏平均指标上均优于受测的五个专用深度模型。驾驶、室内和桌面三个仿真领域中，深度辅助均降低了平均几何误差，提高了汇总任务成功率。另有真机操作实验表明，重建场景中规划的轨迹可以迁移到现实。摘要未给出具体误差、成功率、真机试验次数及语义和视觉评分。

## 局限

宏平均领先不能推出每个数据集都领先，更不能推出整个三维场景都更准确。真机迁移证明了可行性，深度辅助在真机上能带来多少收益仍需核查。

- **判断**：值得细读评测协议和下游实验，尤其要弄清单图深度成绩与可执行场景质量之间的关系。

## 研究关联

值得借鉴的是把重建误差和任务表现放在一起测。如果目标是抓取，可以进一步检查哪些位置误差会导致抓空，从而决定应该优先改善哪部分几何信息。

### 下一步读哪里

先查单图预测是否允许尺度对齐，以及程序如何转换成深度图。再看深度辅助前后是否使用同一规划器，以及真机实验如何统计失败。

- **概念**：多模态基础模型 Sim2Real 具身智能评测与基准
- **筛选分数**：39
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/Spatial Coding First Exam Evaluating Native Spatial Coding of VLMs in Metric Spa.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

We introduce Spatial Coding First Exam, a benchmark for evaluating the native spatial coding capabilities of vision-language models (VLMs) in metric space. The benchmark assesses the ability of VLMs to reconstruct real-world scenes as executable 3D programs across driving, indoor, and tabletop environments, jointly evaluating geometric, semantic, and visual fidelity. Our results show that GPT-6.3 Astra, given a single uncalibrated RGB image, outperforms all five evaluated dedicated depth models in both macro-average AbsRel and $δ_1$ across six datasets. To establish the practical relevance of spatial coding, we further conduct Sim2Sim2Sim and Real2Sim2Real experiments. Across all three simulated domains, depth-assisted reconstruction reduces mean geometric errors and improves aggregate downstream task success rates compared with RGB-only reconstruction. Real2Sim2Real further demonstrates that trajectories planned in reconstructed scenes can be successfully transferred to physical robotic manipulation tasks. These findings highlight the importance of metric-scale spatial coding for spatial understanding and embodied intelligence.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.39846v1
- Authors: Wanshui Gan, Jinghao Yan, Kaixu Chen, Xinyu Lian, Qiao Yu, Junjie Liu, Jinlong Jiang, Yingxiang Xu, Xueyuan Wei, Yixuan Yang, Xudong Xu, Peizhou Cao, Tao Lu, Linna Yin, Zhaoyang Lyu, Tianfan Xue, Bin Zhao, Chunhua Shen, Weinan Zhang
- Published: 2026-12-23T19:12:18Z
- Age days: 3

</details>
