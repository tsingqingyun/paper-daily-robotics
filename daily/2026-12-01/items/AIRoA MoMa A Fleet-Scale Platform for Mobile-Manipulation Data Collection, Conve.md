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
url: "https://arxiv.org/abs/2611.40310v1"
published: "2026-11-30T02:53:17Z"
age_days: 1
score: 39
created: 2026-12-01
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习"]
---

# AIRoA MoMa: A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conversion, and VLA Pre-Training

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> AIRoA MoMa 把跨站点采集的移动操作录像和控制日志变成可筛选、可重组的训练步骤。它在遥操作时就记录每一步属于哪次任务、排第几、是否成功，再用 rebake 对齐并检查传感流。

## 问题

给货架补货需要底盘移动、机械臂抓取和放置互相衔接。桌面数据覆盖不了这些交接；跨站点收集的原始日志也常有掉帧、时间错位或指令与动作不符。只看已打包的数据集，很难追溯一段示范是怎么截取和筛掉的，也难把孤立步骤拼回同一次任务。[S4](https://arxiv.org/html/2611.40310v1#S1.p2.1)[S12](https://arxiv.org/html/2611.40310v1#S2.SS3.p1.1)[S24](https://arxiv.org/html/2611.40310v1#S3.SS4.p1.1)

### 用一个例子理解

理解用例（非论文实验）：遥操作机器人把毛巾从推车放进储物柜，采集时给靠近、取毛巾和放入柜子三步记下同一个执行编号。若中间一段的相机卡帧，转换器可把它筛掉，并让留下的两段保有原编号和序位。输出既能供单步训练，也能查明这次任务缺了哪一步。

## 创新点或方法

操作员按预定义任务链执行，录制时标记步骤边界、顺序和结果。rebake 将 ROS 日志一次解析成可查询的中间格式，先查信号，再按步骤切段、同步和筛选，最后导出 LeRobot 数据。从同一原始池，团队分别整理公开数据和内部训练集。训练从 π₀.₅ 出发，用内部集继续预训练，冻结语言骨干、适配视觉编码器并更新动作专家，再做下游微调。部署时策略用 RGB 和本体状态控制底盘、升降、手臂、头部和夹爪。[S22](https://arxiv.org/html/2611.40310v1#S3.SS3.p1.1)[S26](https://arxiv.org/html/2611.40310v1#S4.SS1.p1.1)–[S29](https://arxiv.org/html/2611.40310v1#S5.SS1.p1.1)[S34](https://arxiv.org/html/2611.40310v1#S6.p1.1)[S35](https://arxiv.org/html/2611.40310v1#S6.SS1.p1.1)

### 方法如何工作

1. 录制时用同一执行编号串起步骤，并记录起止、顺序和结果，使后续可单独选段。[S22](https://arxiv.org/html/2611.40310v1#S3.SS3.p1.1)
2. 把 ROS 原始流解码为可查询的表和视频，让质量检查能在正式打包前完成。[S27](https://arxiv.org/html/2611.40310v1#S4.SS2.p1.1)
3. 按记录边界切段并同步各传感流，用有效性检查和抽样目检筛掉坏片段，导出版本化的 LeRobot 数据。[S26](https://arxiv.org/html/2611.40310v1#S4.SS1.p1.1)
4. 从内部训练集继续训练 π₀.₅，使动作输出适配 HSR，再按指定初态评估微调后的单步执行。公开数据另经更严格的筛选。[S29](https://arxiv.org/html/2611.40310v1#S5.SS1.p1.1)[S34](https://arxiv.org/html/2611.40310v1#S6.p1.1)[S35](https://arxiv.org/html/2611.40310v1#S6.SS1.p1.1)（摘要）

### 必要术语

- SHT／PA：一次预定义任务及其中的单个步骤；共享执行编号和步骤序位让切段后的数据可以重新串起来。
- ROS bag：按时间记录机器人消息的原始日志；rebake 从中读取相机、状态和控制流。
- LeRobot episode：训练代码可直接读取的轨迹单元；本文用一个单元承载一个筛选后的步骤。

## 证据

原始池为 8 站点、56 台机器人、80,809 小时。公开 MoMa 5k 有 5,025 小时成功步骤，发布的检查点用 15,952 小时内部数据继续预训练。[S31](https://arxiv.org/html/2611.40310v1#S5.T2.4) 摘要报告微调策略在五项真机任务的 14 个步骤上成功 60/70 次（85.7%），每步从指定初态单独测试。所给材料缺少同条件下直接微调原版 π₀.₅ 的成绩，无法据此量化继续预训练带来的增益。

## 局限

作者明确说明公开集只含成功步骤，训练检查点的内部数据未公开，且语料来自单一机型，任务分布长尾、指令模板化。[S37](https://arxiv.org/html/2611.40310v1#S7.p2.1) 我会核查筛选后有多少公开任务链仍然完整，以及上一步的终态能否自然接上下一步。指定初态的逐步成功率无法直接回答完整工作流的成功率。

- **判断**：值得细读采集标注和 rebake，因为怎样保留任务上下文、怎样在打包前检出问题，比一个总体小时数更容易迁移到其他采集项目。

## 研究关联

给任务执行分配统一标识，再给每个步骤记下位置和结果，就能在筛掉坏片段后仍追溯上下文。这样的数据也能按站点或机器人留出，用同一批记录检验步骤学习和跨站点迁移。[S22](https://arxiv.org/html/2611.40310v1#S3.SS3.p1.1)

### 下一步读哪里

先读 [S22](https://arxiv.org/html/2611.40310v1#S3.SS3.p1.1)[S26](https://arxiv.org/html/2611.40310v1#S4.SS1.p1.1)[S27](https://arxiv.org/html/2611.40310v1#S4.SS2.p1.1)，检查边界如何记录、重复传感值如何标记，以及接入新机器人需要哪些消息类型。再对照 [S29](https://arxiv.org/html/2611.40310v1#S5.SS1.p1.1)[S31](https://arxiv.org/html/2611.40310v1#S5.T2.4)[S33](https://arxiv.org/html/2611.40310v1#S5.SS1.p2.1) 核查筛选对完整链的影响和公开集与内部集的关系。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习
- **筛选分数**：39
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2611.40310v1
- 获取时间：2026-12-01T05:14:53.701369+00:00
- [S1] [正文 · 正文段落 1](https://arxiv.org/html/2611.40310v1#p1.1)
- [S2] [AIRoA MoMa: A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conversion, and VLA Pre-Training · 正文段落 2](https://arxiv.org/html/2611.40310v1#S0.F1)
- [S3] [1. Introduction · 正文段落 3](https://arxiv.org/html/2611.40310v1#S1.p1.1)
- [S4] [1. Introduction · 正文段落 4](https://arxiv.org/html/2611.40310v1#S1.p2.1)
- [S5] [1. Introduction · 正文段落 5](https://arxiv.org/html/2611.40310v1#S1.p3.1)
- [S6] [1. Introduction · 正文段落 6](https://arxiv.org/html/2611.40310v1#S1.p4.1)
- [S7] [1. Introduction · 正文段落 9](https://arxiv.org/html/2611.40310v1#S1.I1.i2)
- [S8] [1. Introduction · 正文段落 10](https://arxiv.org/html/2611.40310v1#S1.I1.i3)
- [S9] [1. Introduction · 正文段落 11](https://arxiv.org/html/2611.40310v1#S1.I1.i4)
- [S10] [2.1. Real-Robot Data for Generalist Policies · 正文段落 12](https://arxiv.org/html/2611.40310v1#S2.SS1.p1.1)
- [S11] [2.2. Mobile-Manipulation Data and How It Is Collected · 正文段落 13](https://arxiv.org/html/2611.40310v1#S2.SS2.p1.1)
- [S12] [2.3. From Recordings to Training Data · 正文段落 14](https://arxiv.org/html/2611.40310v1#S2.SS3.p1.1)
- [S13] [2.3. From Recordings to Training Data · 正文段落 15](https://arxiv.org/html/2611.40310v1#S2.T1)
- [S14] [2.3. From Recordings to Training Data · 正文段落 16](https://arxiv.org/html/2611.40310v1#S2.T1.4)
- [S15] [2.3. From Recordings to Training Data · 正文段落 17](https://arxiv.org/html/2611.40310v1#S2.T1.5)
- [S16] [2.4. Task Structure and Contact Signals · 正文段落 18](https://arxiv.org/html/2611.40310v1#S2.SS4.p1.1)
- [S17] [3. Collection System · 正文段落 19](https://arxiv.org/html/2611.40310v1#S3.p1.1)
- [S18] [3.1. Robot and Teleoperation · 正文段落 22](https://arxiv.org/html/2611.40310v1#S3.SS1.p2.1)
- [S19] [3.1. Robot and Teleoperation · 正文段落 23](https://arxiv.org/html/2611.40310v1#S3.SS1.p3.1)
- [S20] [3.1. Robot and Teleoperation · 正文段落 24](https://arxiv.org/html/2611.40310v1#S3.F3)
- [S21] [3.1. Robot and Teleoperation · 正文段落 25](https://arxiv.org/html/2611.40310v1#S3.F4)
- [S22] [3.3. SHT/PA Structure Recorded During Collection · 正文段落 27](https://arxiv.org/html/2611.40310v1#S3.SS3.p1.1)
- [S23] [3.3. SHT/PA Structure Recorded During Collection · 正文段落 28](https://arxiv.org/html/2611.40310v1#S3.SS3.p2.1)
- [S24] [3.4. Defects Removed at the Source · 正文段落 29](https://arxiv.org/html/2611.40310v1#S3.SS4.p1.1)
- [S25] [4. Data Conversion: rebake · 正文段落 30](https://arxiv.org/html/2611.40310v1#S4.p1.1)
- [S26] [4.1. Pipeline · 正文段落 31](https://arxiv.org/html/2611.40310v1#S4.SS1.p1.1)
- [S27] [4.2. Robot-Agnostic Conversion · 正文段落 32](https://arxiv.org/html/2611.40310v1#S4.SS2.p1.1)
- [S28] [5. Datasets · 正文段落 34](https://arxiv.org/html/2611.40310v1#S5.p1.1)
- [S29] [5.1. From the Raw Pool to the Release · 正文段落 35](https://arxiv.org/html/2611.40310v1#S5.SS1.p1.1)
- [S30] [5.1. From the Raw Pool to the Release · 正文段落 36](https://arxiv.org/html/2611.40310v1#S5.T2)
- [S31] [5.1. From the Raw Pool to the Release · 正文段落 37](https://arxiv.org/html/2611.40310v1#S5.T2.4)
- [S32] [5.1. From the Raw Pool to the Release · 正文段落 39](https://arxiv.org/html/2611.40310v1#S5.F5)
- [S33] [5.1. From the Raw Pool to the Release · 正文段落 40](https://arxiv.org/html/2611.40310v1#S5.SS1.p2.1)
- [S34] [6. Continual Pre-Training of \pi_{0.5} · 正文段落 53](https://arxiv.org/html/2611.40310v1#S6.p1.1)
- [S35] [6.1. Training Recipe · 正文段落 54](https://arxiv.org/html/2611.40310v1#S6.SS1.p1.1)
- [S36] [7. Conclusion · 正文段落 61](https://arxiv.org/html/2611.40310v1#S7.p1.1)
- [S37] [7. Conclusion · 正文段落 62](https://arxiv.org/html/2611.40310v1#S7.p2.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/AIRoA MoMa A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conve.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robot policies are often pre-trained on diverse real-world demonstrations and then fine-tuned for individual tasks. For mobile manipulation tasks such as shelf restocking, demonstrations must capture both base motion and object handling. Collecting such data across sites requires consistent procedures, yet a finished dataset reveals little about how demonstrations were recorded, checked, and selected for training. We present the AIRoA MoMa (Mobile Manipulation) platform, which we used to collect over 80,000 hours of teleoperation data with 56 Toyota Human Support Robots across eight sites. We record the order and outcome of each step so users can select individual steps while retaining their task context. We release rebake, which converts ROS recordings into LeRobot episodes, and AIRoA MoMa 5k, a dataset of 5,025 hours of successful steps. We continually pre-trained the $π_{0.5}$ vision-language-action model on 15,952 hours of internal data and release the checkpoint and training code. Fine-tuned policies succeeded in 60 of 70 real-robot trials (85.7%) across 14 steps from five tasks, each tested from its designated initial state.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.40310v1
- Authors: Ryosuke Takanami, Petr Khrapchenkov, Jumpei Arima, Takuya Okubo, Genki Sano, Akinobu Mizutani, Tomohiro Motoda, Kensuke Chiyoma, Masafumi Takahashi, Akihito Goto, Yueh-Hua Wu, Hakaru Tamukoh, Hiroshi Bito, Yukiyasu Domae, Yusuke Iwasawa, Yutaka Matsuo, Tetsuya Ogata, Kei Ota, Tatsuya Matsushima
- Published: 2026-11-30T02:53:17Z
- Age days: 1

</details>
