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
url: "https://arxiv.org/abs/2612.35449"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 47
created: 2026-12-25
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> DexWLA 让通用视觉语言模型负责理解人想做什么，让专门训练的灵巧手模型负责根据现场变化快速调整动作。论文还发现，扩大人类第一视角视频预训练，对灵巧手的帮助比对平行夹爪更大。

## 问题

灵巧操作需要同时处理多个手指的位置、接触和物体运动。如果每个动作都等通用 VLM 推理，计算开销很大。如果预先生成一串动作直接执行，物体一旦滑动，机器人又来不及修正。难点在于保留高层理解能力，同时让底层控制及时响应。

### 用一个例子理解

理解用例（非论文实验）：用户要求把积木插进指定槽位。上层识别目标并给出视觉提示，DexWLA 控制手指抓取和对齐。积木被碰歪后，系统根据新观察判断当前操作偏离目标，调整抓姿再继续插入。

## 创新点或方法

作者把决策分成两层。通用 VLM 处理语义推理，通过文字或视觉提示把任务交给 DexWLA，后者负责快速控制。训练时，DexWLA 接触从人类第一视角视频到遥操作触觉记录的不同数据，还利用有关物理变化的额外信息学习跨模态世界建模。它需要理解不同细致程度的指令，使上层既能交代目标，也能提供更具体的提示。执行时，系统通过多模态提示和评价器连接两层，以便发现问题后恢复操作。具体训练目标和恢复触发条件，摘要未说明。

### 方法如何工作

1. 把不同粒度的文字和视觉提示与操作经验结合，让控制模型能够接收多种形式的任务要求。
2. 利用人类视频、遥操作和触觉记录学习物体与手的变化，为控制提供物理经验。
3. 执行时由通用 VLM 解释用户目标，再由 DexWLA 根据当前观察产生动作。
4. 评价器参与检查执行情况，让系统在受到打断或干扰后能够重新调整。

### 必要术语

- 灵巧手：具有多个可独立运动关节的机械手；本文研究其复杂接触控制。
- 特权信息：训练时能够获得的额外环境信息；本文用于学习物理动态，具体内容未说明。
- 零样本：针对目标任务不再专门训练就直接测试；用于衡量已有能力能否迁移。
- 控制频率：每秒更新控制的次数；本文用它衡量底层模型响应的速度。

## 证据

据摘要，第一视角视频预训练扩大到 3.2 万小时后，在下游监督匹配时，灵巧手的成功率增益是平行夹爪的 2.4 倍。作者报告在 MoMaInf Kitchen10、Bench2Dex、DexJoCo 和 RoboCasa-GR1 仿真评测中取得最优结果。真机 Sharpa North 上，DexWLA 以 25 Hz 运行，10 项任务零样本成功率为 65%，微调后在 6 项接触密集任务上最多领先最强基线 35%。系统响应用户打断平均耗时 146.6 毫秒。受外部干扰的拼图测试中，完成率为 92.1%，Code as Policy 为 55.6%。

## 局限

2.4 倍描述的是增益之比，不能读成灵巧手最终成功率高出 2.4 倍。摘要也未说明最多领先 35% 的计算口径。我还会检查两种末端执行器的任务难度和起始成绩是否可比，以及拼图恢复有多少来自评价器。

- **判断**：值得精读预训练规模对照和受干扰测试，这两部分分别回答了数据怎么用、分层系统遇到意外能否继续工作。

## 研究关联

如果操作失败经常发生在接触后的短时间内，值得分别测量高层理解指令的速度、底层修正动作的频率和受干扰后的恢复能力。这样才能判断应该改进哪一层。

### 下一步读哪里

优先找灵巧手与夹爪的完整学习曲线，再核查物理特权信息在训练和部署时分别怎样使用，以及关闭评价器后的恢复表现。

- **概念**：多模态基础模型 智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：47
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/DexWLA Scaling Embodied Foundation Models for Agentic Dexterous Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.35449v2 Announce Type: replace Abstract: Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation. We advocate for a two-level architecture for agentic dexterous manipulation, with a general-purpose VLM for semantic reasoning and an embodied foundation model for reactive physical control, and instantiate the latter as a Dexterous World-Language-Action (DexWLA) model. We design DexWLA around three core capabilities: (i) multi-granularity instruction following with diverse linguistic and visual prompts, (ii) heterogeneous data integration, from egocentric videos to teleoperated tactile recordings, and (iii) omni-world modeling with privileged information about physical dynamics across modalities. We also develop an agentic harness to connect DexWLA with the VLM through multimodal prompts and a critic, for real-time human-robot interaction and closed-loop recovery. As we scale egocentric video pre-training to 32k hours, DexWLA shows a more favorable scaling law on dexterous hand tasks than on parallel-jaw gripper tasks, with success rate gains 2.4x as large under matched downstream supervision. In simulation, DexWLA achieves state-of-the-art results on MoMaInf Kitchen10 with the 22-DoF Sharpa W01 hand, as well as Bench2Dex, DexJoCo, and RoboCasa-GR1. On the real-world Sharpa North platform, DexWLA runs at 25 Hz, achieves 65% zero-shot success rate on 10 diverse tasks, and outperforms the strongest baselines by up to 35% on 6 contact-rich tasks after fine-tuning. Our agentic system reacts to user interruptions in 146.6 ms on average. In a puzzle game with external disturbances, it completes 92.1% of puzzles, whereas a Code as Policy baseline completes only 55.6%.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.35449
- Authors: Sharpa, :, Shuai Chen, Yiming Chen, Yiyang Chen, Zhongxi Chen, Zhijie Deng, Xiaoyang Du, Haotian He, Xiao Huang, Jiachun Jin, Jiacheng Li, Yaping Li, Zhanhui Lin, Xiangcheng Liu, Zhihong Liu, Haonan Wang, Yiqing Wang, Xiaoqian Wu, Ziheng Xi, Xiao Xia, Wei Xiao, Congsheng Xu, Yi Yang, Mingzhe Ye, Wenchao Yue, Qi Zhang, Zhisheng Zheng, Jianbo Zhou, Zetong Zhou
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
