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
url: "https://arxiv.org/abs/2606.11129"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 40
created: 2026-12-25
concepts: ["智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# WorldOlympiad: Can Your World Model Survive a Triathlon?

> [!summary] 这篇论文到底做了什么（基于摘要）
> WorldOlympiad 把视频世界模型分成三项来考，分别检查物理规律是否合理、换个视角后空间结构是否一致，以及连续下达动作指令时场景能否正确延续。这样能看清一个画面逼真的模型究竟在哪种能力上出错。

## 问题

生成视频看起来流畅、内容符合文字描述，仍可能出现物体无故移动、转动镜头后空间布局改变，或者下一段视频忘了上一段动作结果。以视觉质量、语义匹配或短期连贯性为主的评测，很难区分这些错误。对于需要连续交互的世界模型，这些差别会直接影响生成结果能否作为后续决策的依据。

### 用一个例子理解

理解用例（非论文实验）：给世界模型一段桌面视频，要求推一下小球、绕到桌子侧面，再把球拨回来。物理项目检查球受到推动后的运动，几何项目检查换视角后桌子和障碍物的位置，交互项目检查下一段是否从球实际停下的位置继续。

## 创新点或方法

作者把不同错误拆开测。物理项目先分离视频中的物体，再让多模态大模型依据可解释的规则，判断力学、热现象和材料行为是否合理。几何项目用高斯泼溅从视频重建场景，检查结构、跨视角一致性和相机运动轨迹。交互项目则检查模型是否遵循复杂动作提示，以及相邻视频片段之间的状态变化是否连贯。这是一套评测方法，摘要没有描述对被测世界模型进行额外训练的流程。

### 方法如何工作

1. 在游戏、机器人和现实视频场景中收集模型生成结果，使评测能够覆盖不同用途。
2. 分离物体并依据具体物理规则检查其变化，定位违反物理常识的片段。
3. 从生成视频重建三维场景，检验不同视角能否共同解释同一个空间。
4. 对照动作指令检查连续片段，判断模型是否执行了要求并保留之前的行动后果。

### 必要术语

- 物理忠实度：生成的变化符合物理规律的程度；用于检查物体行为是否可信。
- 高斯泼溅：用大量带位置、形状和颜色的三维元素表示场景；本文借它检查视频中的空间结构。
- 多模态大模型裁判：让能读懂图像和文字的模型按规则作出评价；参与物理项目判分。
- 交互忠实度：生成环境对动作指令作出正确且持续响应的程度；用于检查长程控制是否有效。

## 证据

据摘要，评测覆盖游戏、机器人和一般现实场景视频，作者在多个先进模型上观察到物理推理、三维一致性及长程交互方面的不足。摘要列出了各项检查内容，但没有给出模型名单、数据规模、具体指标公式、各模型得分或与人工判断的一致率。因此可以了解评测能诊断哪些问题，暂时无法据此判断哪类模型最好、哪项短板最严重。

## 局限

评测工具本身也可能制造误差。例如物体分割错误会影响物理判断，三维重建失败也可能来自遮挡或视角不足。我会核查作者怎样区分生成错误和测量错误。机器人场景视频上的成绩也不能直接换算成真机控制成功率。

- **判断**：值得细读指标定义和评测可靠性验证，尤其适合准备挑选世界模型的人，摘要中的定性结果还不足以支持模型选型。

## 研究关联

如果要用生成视频支持动作规划，可以根据用途选择验收项目。涉及推动和碰撞时先查物理规律，需要移动视角寻找物体时重点查几何一致性，需要连续执行操作时再查跨片段状态是否保留。这样的结果更容易指导后续改进。

### 下一步读哪里

优先核查物理规则如何转成可重复的判分条件，几何重建失败如何计分，以及交互测试能否区分画面平滑和动作执行正确。再找人工标注与自动评分的对照。

- **概念**：智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：40
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/WorldOlympiad Can Your World Model Survive a Triathlon.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2606.11129v3 Announce Type: replace Abstract: We introduce WorldOlympiad, a benchmark for diagnosing video-based world models across physical faithfulness, geometric consistency, and interaction fidelity. While existing benchmarks often focus on visual quality, semantic alignment, or short-term temporal coherence, they provide limited insight into whether generated videos obey physical rules, preserve coherent 3D structure, and sustain controllable interactions over long horizons. To address this gap, WorldOlympiad decomposes world-model evaluation into three complementary dimensions. The physical track uses object segmentation and MLLM-as-judge to assess whether generated videos follow interpretable rules in mechanics, thermal phenomena, and material properties. The geometry track reconstructs generated videos with Gaussian splatting and evaluates structural consistency, cross-view coherence, and camera-trajectory alignment. The interaction track assesses whether generated rollouts follow complex action prompts and maintain smooth, coherent transitions across consecutive video chunks. WorldOlympiad further covers three major downstream scenarios, including gaming, robotics, and general real-world videos, capturing diverse challenges from interactive control and embodied manipulation to open-domain motion and camera dynamics. Together, these tracks and scenarios form a scalable and interpretable evaluation suite that exposes failure modes beyond generic video quality. Experiments on state-of-the-art models reveal substantial gaps in physical reasoning, 3D consistency, and long-horizon interaction, underscoring the need for more structured evaluation protocols for generative world models.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2606.11129
- Authors: Yuke Zhao, Weijie Wang, Wangbo Zhao, Zeyu Zhang, Dakai An, Akide Liu, Yinghao Yu, Jiasheng Tang, Fan Wang, Wei Wang, Bohan Zhuang
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
