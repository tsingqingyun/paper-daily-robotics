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
url: "https://arxiv.org/abs/2612.28344v1"
published: "2026-12-17T10:24:57Z"
age_days: 2
score: 36
created: 2026-12-20
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> GrimoDex 让编程智能体在仿真里反复试抓，结合机械手结构和触觉反馈修改程序，最后留下能独立运行的控制代码。换一双手时，很多检查接触的方法可以复用，具体用哪几根手指承重往往得重新试。

## 问题

夹爪闭合通常只需控制一个方向，多指手却要决定由哪些手指和掌面支撑物体。能把汤勺举起来的抓法，手腕倾斜时可能就会失稳。视觉容易被遮挡，触觉贴片又未必覆盖真正承重的位置，导致智能体很难判断抓取为什么失败。[S4](https://arxiv.org/html/2612.28344v1#S1.p1.1) [S5](https://arxiv.org/html/2612.28344v1#S1.p2.1)

### 用一个例子理解

理解用例（非论文实验）：让双手把带柄量杯里的豆子倒进碗。第一次试跑能提杯，倾斜时杯柄却在指间转动。智能体检查触觉和手指位置，修改程序让另一根手指托住杯柄下方。测试时程序重新定位量杯，按固定抓法执行并检查接触。

## 创新点或方法

开发阶段，智能体读取机械臂和手的物理信息，利用通用手势、感知和运动工具编写程序，在并行仿真中试跑，根据接触情况和任务进度修改抓法。任务专用经验单独保存，可复用的判断方法写进共享手册或代码库。测试时冻结程序和抓取阈值，每轮重新测量相机、桌面和物体位置，直接运行代码，无需再调用语言模型。[S16](https://arxiv.org/html/2612.28344v1#S3.p1.1)[S19](https://arxiv.org/html/2612.28344v1#S3.SS1.p1.1) [S20](https://arxiv.org/html/2612.28344v1#S3.SS2.p1.1) [S21](https://arxiv.org/html/2612.28344v1#S3.SS2.p2.1) [S22](https://arxiv.org/html/2612.28344v1#S3.SS3.p4.1)

### 方法如何工作

1. 读取当前机械手的结构和可用手势，选择能相互施力的手指，提出候选抓法。
2. 在仿真中执行接近、闭合、握紧和使用物体的动作，观察哪些接触在负载变化后失效。
3. 根据触觉、关节状态和任务进度修改程序，必要时利用桌面或固定装置分担重量。
4. 把可复用的接触检查写入通用工具，把特定抓法和验证阈值写进最终程序。
5. 测试时重新估计现场几何，执行冻结的程序，使动作能够随物体位置变化而调整。

### 必要术语

- 代码即策略：用可执行程序表达机器人如何观察、判断和行动；测试时程序本身负责控制。
- 物体中心抓取：围绕物体形状和使用方式设计手指接触；决定不同操作阶段怎样支撑负载。
- 动作原语：可以重复调用的基础控制操作；让不同任务共享运动和接触检查代码。

## 证据

Bench2Dex 仿真覆盖 26 项双臂任务和 12 种臂手组合，每项任务在 4 类环境条件下各测 50 回合 [S24](https://arxiv.org/html/2612.28344v1#S4.SS1.p1.1)。GrimoDex 平均成功率为 80.3%，TouchWAM-preview 为 69.3%，PyRUA-Dex 为 60.6% [S18](https://arxiv.org/html/2612.28344v1#S3.T1.10.1)。分任务差异很大，盛汤达到 96.5%，最佳基线为 33.5%，平衡酒杯却只有 31.5%，最佳基线为 77.0% [S25](https://arxiv.org/html/2612.28344v1#S4.SS3.p1.1)。整体领先并不意味着每种接触操作都更可靠。

## 局限

作者把真机验证列为后续工作 [S28](https://arxiv.org/html/2612.28344v1#S6.p3.1)。跨构型成绩来自针对任务开发的程序，不能解读成同一份控制代码直接适配陌生机械手。榜单各方法使用的示范、触觉和跨任务经验也不同，单靠排名无法分离这些因素的贡献。

- **判断**：值得精读抓取程序的修改过程和失败案例，尤其是如何判断某条经验能跨机械手复用。

## 研究关联

跨机械手迁移时，值得优先复用判断动作是否成功的方法。例如利用手指关节偏移检测放置时的接触，可以做成通用停止条件。具体手指姿态则根据新手的结构和物体受力重新确定。[S21](https://arxiv.org/html/2612.28344v1#S3.SS2.p2.1)[S27](https://arxiv.org/html/2612.28344v1#S6.p2.1)

### 下一步读哪里

先看 [S19](https://arxiv.org/html/2612.28344v1#S3.SS1.p1.1) [S20](https://arxiv.org/html/2612.28344v1#S3.SS2.p1.1) [S21](https://arxiv.org/html/2612.28344v1#S3.SS2.p2.1) [S22](https://arxiv.org/html/2612.28344v1#S3.SS3.p4.1) 分清智能体开发时能获得的信息与冻结程序能读取的信息，再对照 [S25](https://arxiv.org/html/2612.28344v1#S4.SS3.p1.1)[S27](https://arxiv.org/html/2612.28344v1#S6.p2.1) 核查触觉、环境支撑和人工提示各自的消融幅度，以及开发每项任务需要多少次试跑。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：36
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.28344v1
- 获取时间：2026-12-20T00:12:57.781953+00:00
- [S1] [正文 · 正文段落 1](https://arxiv.org/html/2612.28344v1#p1.1)
- [S2] [GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation? · 正文段落 2](https://arxiv.org/html/2612.28344v1#abstract1.1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.28344v1#S1.F1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.28344v1#S1.p1.1)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2612.28344v1#S1.p2.1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.28344v1#S1.p3.1)
- [S7] [1 Introduction · 正文段落 7](https://arxiv.org/html/2612.28344v1#S1.p4.1)
- [S8] [1 Introduction · 正文段落 9](https://arxiv.org/html/2612.28344v1#S1.I1.i2)
- [S9] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.28344v1#S1.I1.i3)
- [S10] [1 Introduction · 正文段落 12](https://arxiv.org/html/2612.28344v1#S1.p5.1)
- [S11] [2.1 Robot-use Agents and Code-as-Policy · 正文段落 13](https://arxiv.org/html/2612.28344v1#S2.SS1.p1.1)
- [S12] [2.2 Cross-embodiment dexterous manipulation · 正文段落 14](https://arxiv.org/html/2612.28344v1#S2.SS2.p1.1)
- [S13] [2.3 Grasp stability and environmental constraints · 正文段落 15](https://arxiv.org/html/2612.28344v1#S2.SS3.p1.1)
- [S14] [2.3 Grasp stability and environmental constraints · 正文段落 16](https://arxiv.org/html/2612.28344v1#S2.SS3.p2.1)
- [S15] [2.3 Grasp stability and environmental constraints · 正文段落 17](https://arxiv.org/html/2612.28344v1#S2.F2)
- [S16] [3 Methodology · 正文段落 18](https://arxiv.org/html/2612.28344v1#S3.p1.1)
- [S17] [3 Methodology · 正文段落 19](https://arxiv.org/html/2612.28344v1#S3.T1)
- [S18] [3 Methodology · 正文段落 20](https://arxiv.org/html/2612.28344v1#S3.T1.10.1)
- [S19] [3.1 Information boundary · 正文段落 21](https://arxiv.org/html/2612.28344v1#S3.SS1.p1.1)
- [S20] [3.2 Skill interface: task-specific and general skills · 正文段落 22](https://arxiv.org/html/2612.28344v1#S3.SS2.p1.1)
- [S21] [3.2 Skill interface: task-specific and general skills · 正文段落 23](https://arxiv.org/html/2612.28344v1#S3.SS2.p2.1)
- [S22] [3.3 Physical layer and object-centric grasps · 正文段落 27](https://arxiv.org/html/2612.28344v1#S3.SS3.p4.1)
- [S23] [3.3 Physical layer and object-centric grasps · 正文段落 28](https://arxiv.org/html/2612.28344v1#S3.F3)
- [S24] [4.1 Protocol · 正文段落 29](https://arxiv.org/html/2612.28344v1#S4.SS1.p1.1)
- [S25] [4.3 Per-task results · 正文段落 36](https://arxiv.org/html/2612.28344v1#S4.SS3.p1.1)
- [S26] [6 Conclusion · 正文段落 55](https://arxiv.org/html/2612.28344v1#S6.p1.1)
- [S27] [6 Conclusion · 正文段落 56](https://arxiv.org/html/2612.28344v1#S6.p2.1)
- [S28] [6 Conclusion · 正文段落 57](https://arxiv.org/html/2612.28344v1#S6.p3.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-20/GrimoDex How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipu.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Recent work has shown that robot-use agents (RUA) can develop policies for gripper-based manipulation through online exploration and recursive self-improvement (RSI). Yet it remains unclear how far RUA can reach in dexterous manipulation across embodiments. A central challenge is that coordinating multiple fingers for stable manipulation requires physical knowledge of each dexterous hand, which varies across embodiments, and inference of contact states that vision alone cannot reliably reveal. To bridge this gap, we present GrimoDex, a physically grounded RUA framework for cross-embodiment dexterous manipulation that follows the code-as-policy (CaP) paradigm. Our key idea is to guide exploration across embodiments with physical knowledge while leveraging tactile feedback to refine policies. GrimoDex combines this knowledge with object-agnostic gestures and robot-agnostic primitives to discover object-centric grasps and accumulate reusable skills across tasks. At test time, the resulting policies run as standalone programs without demonstrations or language model calls. Across all 26 contact-rich bimanual tasks and 12 arm--hand configurations in Bench2Dex, GrimoDex achieves the state-of-the-art success rate of 80.3%, outperforming all the existing vision-language-action models, world action models, and RUA on the leaderboard. Our primary aim, however, is to understand what determines this performance. By tracing policy revisions across trials and conducting targeted ablations, we derive four insights into what enables and limits RUA in dexterous manipulation. At this early stage of RUA research, we hope our findings guide efforts to scale dexterous manipulation for agentic robots with fewer human demonstrations and that our programs can in turn generate demonstrations for cross-embodiment policy learning.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.28344v1
- Authors: Wenhui Huang, Tianyu Li, Yuman Gao, Daoyuan Zhu, Jianfei Yang
- Published: 2026-12-17T10:24:57Z
- Age days: 2

</details>
