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
url: "https://arxiv.org/abs/2612.05625v1"
published: "2026-12-03T12:58:02Z"
age_days: 3
score: 32
created: 2026-12-07
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习"]
---

# Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> 插销碰到孔沿时，图像很难告诉机器人该往哪儿微调。TACMI 让 VLA 先给出几个动作，再用当前力和触觉去示范库里逐个比对，挑出最符合眼下接触状态的候选。

## 问题

预抓取的销要完全插进匹配的孔。靠近孔口主要看位置，接触后的轻微偏斜却可能卡住，而对齐、倾斜和退回在图像里很相似。预训练 VLA 缺少力和触觉输入，少量示范微调后，细小的纠偏动作仍可能很少被选中。把新传感通道直接塞进策略，也可能扰动已经学会的行为 [S3](https://arxiv.org/html/2612.05625v1#S1.p2.1)[S6](https://arxiv.org/html/2612.05625v1#S1.p4.1)。

### 用一个例子理解

理解用例（非论文实验）。销碰到孔沿，一侧指尖压力升高。VLA 给出继续下压、略向左摆和小幅回撤三个候选。把同一份接触读数分别配给三个首步目标，若左摆的查询向量最接近库中已有的纠偏片段，机器人就执行左摆，再根据新的观测重选。

## 创新点或方法

作者把判断接触的工作放到策略外面。训练时，同一批示范一边用 LoRA 微调 π₀.₅，一边训练 MAT3 编码器并建立触觉库。推理时，固定的 VLA 根据图像、语言和机器人状态采样动作序列。TACMI 把每条序列的首个目标分别与同一份当前力、触觉和历史配对，用查询向量到库中最近片段的距离给候选打分。这样，画面里区分不开的微调，可以借接触信号分出先后 [S14](https://arxiv.org/html/2612.05625v1#S3.SS1.p1.1) [S15](https://arxiv.org/html/2612.05625v1#S3.SS2.p1.1) [S16](https://arxiv.org/html/2612.05625v1#S3.SS2.p2.1) [S17](https://arxiv.org/html/2612.05625v1#S3.SS3.p1.1) [S18](https://arxiv.org/html/2612.05625v1#S4.SS1.p1.1) [S19](https://arxiv.org/html/2612.05625v1#S4.SS2.p1.1)[S22](https://arxiv.org/html/2612.05625v1#S4.SS4.p2.2)。

### 方法如何工作

1. 用同批示范微调 π₀.₅，并把接触片段另行编码入库，让动作生成和接触打分各用自己需要的记录。
2. 每轮采样多个动作序列，把每条序列的首个目标与同一份接触读数和历史配对，让候选在相同条件下可比。
3. 按查询向量到库中最近片段的距离选出候选，执行首个目标，只把获胜动作写入持续历史，下一轮再读新的接触状态。

### 必要术语

- 触觉原语：接触期间的一小段动作，例如摆正或退出；它是库里供查询比对的示范片段。
- 动作块：策略一次给出的一串末端位姿目标和夹爪指令；TACMI 用首个目标评分，所述插销实验执行一步就重规划。

## 证据

UR5e 真机测试五种销，每种形状每个条件做 32 次，完全插到底才算成功。与用相同示范微调、直接执行单次采样结果的 VLA 相比，TACMI 将方销成功率从 65.6% 提到 84.4%，圆销从 84.4% 提到 100.0%。库中未见的三角、五边形和星形销分别提高 28.1、28.2 和 56.2 个百分点 [S7](https://arxiv.org/html/2612.05625v1#S1.p5.1)[S30](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px1.p1.1)[S32](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px2.p1.1)[S37](https://arxiv.org/html/2612.05625v1#S5.I2.i1)。这支持同一装配设置下向新几何形状迁移，测试使用 2 毫米插入公差，且未额外施加横向偏移 [S32](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px2.p1.1)。

## 局限

作者指出，正确动作没被采到时，选择器也无从补救，近邻距离也没有校准成成功概率。研究只覆盖一个 VLA 家族、一种阵列触觉传感器和一种接触任务 [S22](https://arxiv.org/html/2612.05625v1#S4.SS4.p2.2)[S24](https://arxiv.org/html/2612.05625v1#S4.SS5.p2.2)[S40](https://arxiv.org/html/2612.05625v1#S6.p2.1)。我会核查相同候选预算下其他排序规则的表现，以及正确动作出现的频率，才能判断提升有多少来自触觉排序，并检验作者关于低概率动作被选中的解释。

- **判断**：值得读到记忆构建和在线查询，尤其要弄清同一个首步动作如何随接触状态改变排名，这比只看插入成功率更容易判断方法能否迁移。

## 研究关联

如果一种传感器只在任务的某一段提供决定性信息，可以先用它做动作选择。例如接近目标时让原策略照常提议动作，接触后才用局部物理信号判断该执行哪一个。这个设计值得尝试的前提是，原策略偶尔已经能生成所需的纠偏动作。

### 下一步读哪里

对照 [S19](https://arxiv.org/html/2612.05625v1#S4.SS2.p1.1) 和 [S22](https://arxiv.org/html/2612.05625v1#S4.SS4.p2.2) 看示范入库时为什么遮住动作 token、在线查询时为什么露出候选动作。结合 [S18](https://arxiv.org/html/2612.05625v1#S4.SS1.p1.1)[S32](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px2.p1.1) 核查只评首个目标、执行一步就重规划的做法，以及候选数量对推理延迟的影响。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习
- **筛选分数**：32
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.05625v1
- 获取时间：2026-12-07T00:10:13.762637+00:00
- [S1] [Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval · 正文段落 1](https://arxiv.org/html/2612.05625v1#abstract1.1)
- [S2] [I INTRODUCTION · 正文段落 2](https://arxiv.org/html/2612.05625v1#S1.p1.1)
- [S3] [I INTRODUCTION · 正文段落 3](https://arxiv.org/html/2612.05625v1#S1.p2.1)
- [S4] [I INTRODUCTION · 正文段落 4](https://arxiv.org/html/2612.05625v1#S1.F1)
- [S5] [I INTRODUCTION · 正文段落 5](https://arxiv.org/html/2612.05625v1#S1.p3.1)
- [S6] [I INTRODUCTION · 正文段落 6](https://arxiv.org/html/2612.05625v1#S1.p4.1)
- [S7] [I INTRODUCTION · 正文段落 7](https://arxiv.org/html/2612.05625v1#S1.p5.1)
- [S8] [I INTRODUCTION · 正文段落 8](https://arxiv.org/html/2612.05625v1#S1.p6.1)
- [S9] [I INTRODUCTION · 正文段落 9](https://arxiv.org/html/2612.05625v1#S1.F2)
- [S10] [I INTRODUCTION · 正文段落 10](https://arxiv.org/html/2612.05625v1#S1.F3)
- [S11] [II-A VLA Adaptation for Contact-Rich Manipulation · 正文段落 11](https://arxiv.org/html/2612.05625v1#S2.SS1.p1.1)
- [S12] [II-B Non-Parametric Memory for Robot Learning · 正文段落 12](https://arxiv.org/html/2612.05625v1#S2.SS2.p1.1)
- [S13] [II-C Inference-Time Policy Steering · 正文段落 13](https://arxiv.org/html/2612.05625v1#S2.SS3.p1.1)
- [S14] [III-A Task, observations and actions · 正文段落 14](https://arxiv.org/html/2612.05625v1#S3.SS1.p1.1)
- [S15] [III-B Task adaptation of the VLA · 正文段落 15](https://arxiv.org/html/2612.05625v1#S3.SS2.p1.1)
- [S16] [III-B Task adaptation of the VLA · 正文段落 17](https://arxiv.org/html/2612.05625v1#S3.SS2.p2.1)
- [S17] [III-C Encoding force-tactile representation · 正文段落 18](https://arxiv.org/html/2612.05625v1#S3.SS3.p1.1)
- [S18] [IV-A Overview · 正文段落 22](https://arxiv.org/html/2612.05625v1#S4.SS1.p1.1)
- [S19] [IV-B Constructing tactile memory · 正文段落 23](https://arxiv.org/html/2612.05625v1#S4.SS2.p1.1)
- [S20] [IV-C Generating and aligning candidates · 正文段落 24](https://arxiv.org/html/2612.05625v1#S4.SS3.p1.1)
- [S21] [IV-C Generating and aligning candidates · 正文段落 26](https://arxiv.org/html/2612.05625v1#S4.SS3.p1.2)
- [S22] [IV-D Encoding and selecting candidates · 正文段落 33](https://arxiv.org/html/2612.05625v1#S4.SS4.p2.2)
- [S23] [IV-E Execution interface and scope · 正文段落 35](https://arxiv.org/html/2612.05625v1#S4.SS5.p2.1)
- [S24] [IV-E Execution interface and scope · 正文段落 37](https://arxiv.org/html/2612.05625v1#S4.SS5.p2.2)
- [S25] [V EXPERIMENTS · 正文段落 38](https://arxiv.org/html/2612.05625v1#S5.p1.1)
- [S26] [V EXPERIMENTS · 正文段落 39](https://arxiv.org/html/2612.05625v1#S5.I1.ix1.p1.1)
- [S27] [V EXPERIMENTS · 正文段落 40](https://arxiv.org/html/2612.05625v1#S5.I1.ix2.p1.1)
- [S28] [V EXPERIMENTS · 正文段落 41](https://arxiv.org/html/2612.05625v1#S5.I1.ix3.p1.1)
- [S29] [V EXPERIMENTS · 正文段落 42](https://arxiv.org/html/2612.05625v1#S5.I1.ix4.p1.1)
- [S30] [Hardware and Control · 正文段落 43](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px1.p1.1)
- [S31] [Hardware and Control · 正文段落 45](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px1.p2.1)
- [S32] [Tasks and Pegs · 正文段落 46](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px2.p1.1)
- [S33] [Tasks and Pegs · 正文段落 47](https://arxiv.org/html/2612.05625v1#S5.F5)
- [S34] [Data Collection · 正文段落 48](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px3.p1.1)
- [S35] [Training details · 正文段落 49](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px4.p1.1)
- [S36] [Training details · 正文段落 50](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px4.p2.1)
- [S37] [Compared conditions · 正文段落 54](https://arxiv.org/html/2612.05625v1#S5.I2.i1)
- [S38] [Failure taxonomy · 正文段落 61](https://arxiv.org/html/2612.05625v1#S5.I3.i1)
- [S39] [VI CONCLUSION · 正文段落 75](https://arxiv.org/html/2612.05625v1#S6.p1.1)
- [S40] [VI CONCLUSION · 正文段落 76](https://arxiv.org/html/2612.05625v1#S6.p2.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-07/Act with Sight, Verify by Touch Adapting VLAs to Object Insertion via Tactile Me.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-language-action (VLA) models remain brittle on contact-rich manipulation. Object insertion requires force and tactile feedback, which is absent from the image-action corpora that pretrain VLA models. We ask how to supply force and tactile modality to a pretrained VLA from tens of demonstrations. Fine-tuning the VLA alone is not sufficient: vision and language priors come from web-scale corpora, while each tactile sample requires a physical contact event on real hardware, so tens of demonstrations fall orders of magnitude short of what would shift the pretrained action distribution. The corrective motions within insertion settle in the tail of that distribution. To address this, we propose TACMI (TACtile Memory for Inspecting VLA Actions), a test-time verifier that supplies force and tactile feedback from outside the policy. TACMI stores tactile primitives from past demonstrations as force-tactile embeddings in a non-parametric memory, and re-ranks the candidate actions a policy generates by nearest-neighbor distance to the stored primitives under the current contact state. The policy never reads touch. On real-robot peg-in-hole insertion, we compare the fine-tuned VLA with and without the verifier. TACMI raises success from 65.6% to 84.4% on a demonstrated peg shape and from 18.8% to 75.0% on a shape absent from the memory. We believe that TACMI, a test-time verifier, is a promising route to equipping pretrained policies with modalities their pretraining never supplied.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05625v1
- Authors: Takuma Tsukakoshi, Yang-Sen Lin, Toshihiko Fukushima, Masashi Hamaya, Mai Nishimura
- Published: 2026-12-03T12:58:02Z
- Age days: 3

</details>
