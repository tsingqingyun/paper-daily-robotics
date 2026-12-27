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
url: "https://arxiv.org/abs/2612.40796v1"
published: "2026-12-24T11:18:07Z"
age_days: 2
score: 40
created: 2026-12-27
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# ORIGIN-0: Embracing Action-Centric Physical AI Pretraining

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> ORIGIN-0 尝试让驾驶、导航和机械臂共享一种预训练方法。它用 RAW 从连续观测中推断发生了什么动作，再学习只看当前状态就预测动作及其后果，整个过程无需生成未来画面的像素。

## 问题

语言模型擅长理解指令，但语言预训练没有直接教它动作会造成什么物理变化。视频生成模型能预测未来，却可能花大量计算还原与控制无关的外观。更麻烦的是，汽车和机械臂的相机布局、采样频率、控制维度都不同，普通视频又没有机器人动作标签，难以放进同一套训练流程。

### 用一个例子理解

理解用例（非论文实验）：输入一段手把抽屉拉开的无动作标签视频。模型从前后画面提取与拉动相关的潜在动作，学习预测抽屉接下来会打开。再利用带机械臂控制记录的示范学习输出实际运动指令，执行时仅凭当前观察预测该怎么拉。

## 创新点或方法

RAW 的关键是让模型训练时可以回头看，执行时学会向前猜。训练时，逆动力学编码器根据前后状态提取一个潜在动作。模型用它预测下一状态，同时学习只凭当前状态预测这个潜在动作。有真实控制记录时，还要求解码器还原实际控制指令。WoT 将多路传感器、机器人自身状态和任务指令压缩为固定数量的表示，结合空间位置与物理时间处理不同设备的数据。部署时生成一段动作只需当前及历史观测，无需未来画面，也无需运行前向动力学预测器。[S8](https://arxiv.org/html/2612.40796v1#S1.p4.1)[S14](https://arxiv.org/html/2612.40796v1#S3.F1)[S16](https://arxiv.org/html/2612.40796v1#S3.SS0.SSS0.Px7.p1.1)

### 方法如何工作

1. 把不同相机、传感器和指令编码到共享状态中，用空间与时间信息保留观测之间的对应关系。
2. 训练时同时查看前后状态，提取能够解释这次变化的潜在动作，为无控制标签的视频建立学习目标。
3. 利用当前状态与潜在动作预测下一状态，有控制记录时再还原真实动作，让内部表示与物理控制建立联系。
4. 训练另一个预测器仅凭当前状态猜出潜在动作，使模型在看不到未来的情况下也能做决策。
5. 执行时将预测出的潜在动作解码成设备可用的控制序列，需要多段未来轨迹时再调用动力学模型递推。

### 必要术语

- 潜在动作：模型从状态变化中学习到的紧凑动作表示；它可以从视频中提取，再通过解码器对应到设备控制指令。
- RAW：联合学习状态表示、动作和动作后果的训练方式；让有动作标签和无动作标签的数据共享部分训练目标。
- World Transformer（WoT）：共同处理空间、时间和动作信息的网络；负责适配不同传感器布局和控制序列。
- 停止梯度：允许一个表示充当学习目标，同时阻止该项误差沿目标分支反向更新；本文用它约束未来状态和潜在动作的预测。

## 证据

作者用约 28,000 小时跨领域数据从头预训练约 10 亿参数的模型。驾驶方面，Waymo WOD-E2E 开环微调后 RFS 为 8.22，AlpaSim 零样本平均场景得分为 85.2。操作任务经过后训练，LIBERO-Plus 成功率为 78.1%，RoboTwin 2.0 两种设置平均为 73.69%[S9](https://arxiv.org/html/2612.40796v1#S1.p5.1)。同架构、同训练预算的消融中，完整 RAW 的五秒操作轨迹平均位移误差中位数为 8.127 厘米，普通端到端策略为 8.259 厘米，切断动作解码器输入端的梯度后为 10.406 厘米[S20](https://arxiv.org/html/2612.40796v1#S6.T12) [S21](https://arxiv.org/html/2612.40796v1#S6.T12.4) [S22](https://arxiv.org/html/2612.40796v1#S6.SS4.SSS3.p1.1) [S23](https://arxiv.org/html/2612.40796v1#S6.I2.i1)。

## 局限

作者明确把基于未来轨迹搜索的规划留给后续工作[S16](https://arxiv.org/html/2612.40796v1#S3.SS0.SSS0.Px7.p1.1)。现有结果表明同一预训练方案可以用于多个领域，但节选没有给出足以隔离跨领域数据贡献的对照，也没有提供上述操作成绩对应的真机验证。开环误差下降不能直接推导出闭环成功率提高。

- **判断**：值得精读 RAW 的训练目标和梯度消融，跨领域统一预训练的主张则应结合单领域对照与下游适配成本继续判断。

## 研究关联

最有用的思路是按数据能提供的监督分配训练目标。没有控制标签的视频仍能训练状态变化和潜在动作预测。有失败记录时，还可以关闭模仿该动作的目标，保留学习其后果的机会[S14](https://arxiv.org/html/2612.40796v1#S3.F1)。

### 下一步读哪里

从 [S14](https://arxiv.org/html/2612.40796v1#S3.F1) 的三个训练目标入手，逐一确认哪些数据可用、哪些梯度被截断。再读 [S16](https://arxiv.org/html/2612.40796v1#S3.SS0.SSS0.Px7.p1.1) 区分直接出动作与多步预测，最后结合 [S20](https://arxiv.org/html/2612.40796v1#S6.T12) [S21](https://arxiv.org/html/2612.40796v1#S6.T12.4) [S22](https://arxiv.org/html/2612.40796v1#S6.SS4.SSS3.p1.1) [S23](https://arxiv.org/html/2612.40796v1#S6.I2.i1) 检查不同目标对操作和驾驶误差的影响。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：40
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.40796v1
- 获取时间：2026-12-27T02:30:27.203549+00:00
- [S1] [正文 · 正文段落 1](https://arxiv.org/html/2612.40796v1#p1.2)
- [S2] [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining · 正文段落 2](https://arxiv.org/html/2612.40796v1#abstract1.1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.40796v1#S1.p1.1.1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.40796v1#S1.p1.1.2)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2612.40796v1#S1.T1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.40796v1#S1.T1.6.1)
- [S7] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.40796v1#S1.p3.1)
- [S8] [1 Introduction · 正文段落 9](https://arxiv.org/html/2612.40796v1#S1.p4.1)
- [S9] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.40796v1#S1.p5.1)
- [S10] [2.1 Self-Supervised Representation Learning · 正文段落 17](https://arxiv.org/html/2612.40796v1#S2.SS1.p1.1)
- [S11] [2.1 Self-Supervised Representation Learning · 正文段落 18](https://arxiv.org/html/2612.40796v1#S2.SS1.p2.1)
- [S12] [2.1 Self-Supervised Representation Learning · 正文段落 19](https://arxiv.org/html/2612.40796v1#S2.SS1.p3.1)
- [S13] [2.3 Latent World Models · 正文段落 24](https://arxiv.org/html/2612.40796v1#S2.SS3.p2.1)
- [S14] [3 Action-Centric Objective: RAW Learning in Latent Space · 正文段落 26](https://arxiv.org/html/2612.40796v1#S3.F1)
- [S15] [3 Action-Centric Objective: RAW Learning in Latent Space · 正文段落 39](https://arxiv.org/html/2612.40796v1#S3.SS0.SSS0.Px5.p1.3)
- [S16] [3 Action-Centric Objective: RAW Learning in Latent Space · 正文段落 47](https://arxiv.org/html/2612.40796v1#S3.SS0.SSS0.Px7.p1.1)
- [S17] [4 Physics-Native Architecture: From ViT to WoT · 正文段落 49](https://arxiv.org/html/2612.40796v1#S4.p1.1)
- [S18] [6.1 Implementation Details · 正文段落 135](https://arxiv.org/html/2612.40796v1#S6.T5)
- [S19] [6.4.3 Ablations on Training Objectives · 正文段落 187](https://arxiv.org/html/2612.40796v1#S6.F17)
- [S20] [6.4.3 Ablations on Training Objectives · 正文段落 188](https://arxiv.org/html/2612.40796v1#S6.T12)
- [S21] [6.4.3 Ablations on Training Objectives · 正文段落 189](https://arxiv.org/html/2612.40796v1#S6.T12.4)
- [S22] [6.4.3 Ablations on Training Objectives · 正文段落 190](https://arxiv.org/html/2612.40796v1#S6.SS4.SSS3.p1.1)
- [S23] [6.4.3 Ablations on Training Objectives · 正文段落 191](https://arxiv.org/html/2612.40796v1#S6.I2.i1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/ORIGIN-0 Embracing Action-Centric Physical AI Pretraining.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action models, world-action models, and action-conditioned world models. Beneath this fragmentation lies a foundational question: what learning objective and architecture make Physical AI scalable? Just as language-centric next-token prediction underpins MLLMs, this research explores the same rationale for physical intelligence, i.e., action-centric learning. Through self-supervised next-latent prediction over physical interaction sequences while decoding actions alone without pixel generation, a self-contained objective unifies representation learning, world modeling, and policy pretraining in latent space---a paradigm we term Representation-Action-World (RAW) learning. Realizing this principle demands a physics-native architecture beyond the abstractions of Digital AI. We introduce World Transformer (WoT), a space-time-action backbone featuring native 4D modeling across arbitrary sensors, ViT-free multimodal latent fusion towards scalable encoding, and arbitrary-dimensional, variable-length action chunk generation for heterogeneous embodiments. Together, they give rise to ORIGIN-0, the first physics-native foundation model pretrained in a truly end-to-end regime---entirely from scratch, without knowledge distillation, and in a single stage---powered by a universal data engine unifying 28,000 hours of driving, manipulation, navigation, and egocentric data. At a compact 1B-parameter scale, ORIGIN-0 transfers seamlessly across autonomous driving and embodied applications. To our knowledge, it is the first end-to-end Joint-Embedding Predictive Architecture (JEPA) to achieve frontier performance on non-toy, multi-domain Physical AI benchmarks, establishing a shared foundation across diverse tasks and embodiments.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40796v1
- Authors: Zikang Zhou, Chantong Wang, Hongxin Chen, Liang Zhong, Yangxin Wu, Yiming Wan, Bin Zhang, Ruixiang Sun, Yi Sun, Kai Liang, Ruoyu Chen, Hua Hu, Xingtai Gui, Chuangrong Chen, Jianming Li, Hao Sun, Haokun Wang, Linjunhao Xiao, Lu Zhang, Wei Zhang, Zhaoyuan Zou, Zichao Guo, Peiliang Li, Xiaozhi Chen
- Published: 2026-12-24T11:18:07Z
- Age days: 2

</details>
