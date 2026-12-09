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
url: "https://arxiv.org/abs/2612.11135v1"
published: "2026-12-07T13:58:24Z"
age_days: 1
score: 44
created: 2026-12-09
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# AnyWM: One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> AnyWM 让机器人在移动物体被挡住时提前伸手，到它即将出现的位置等候。它把现有 VLA 的动作轨迹切成短段，读出大致动作意图，再结合近期多视角画面重生成轨迹。

## 问题

抓一个穿过遮挡物的目标，等它重新出现才开始移动，可能已经错过抓取窗口。把动态预测写进 VLA 内部，会依赖特定模型的结构或特征。有些外挂也能重写动作，但要给每种 VLA 单独训练。直接共用整条轨迹也有难点，同一个抓取意图可能被不同 VLA 表达成平滑的小步或较大的跳步。[S3](https://arxiv.org/html/2612.11135v1#S1.p1.1) [S4](https://arxiv.org/html/2612.11135v1#S1.p2.1) [S5](https://arxiv.org/html/2612.11135v1#S1.p3.1)[S10](https://arxiv.org/html/2612.11135v1#S2.p2.1)

### 用一个例子理解

理解用例（非论文实验）：一个零件滑到挡板后，单看最后一帧会让机械手追向入口。AnyWM 读取这条伸手轨迹和零件消失前的多视角画面，输出一段改为先向另一侧移动、再准备闭合夹爪的动作。

## 创新点或方法

AnyWM 只从 VLA 取候选动作轨迹，同时读取近期多视角视频和指令哈希。轨迹意图分解器 TID 把轨迹切成短段，按运动内容分给共享专家，再用注意力联系前后片段和不同动作维度。训练时，先缓存多种 VLA 在同一示范帧的输出，让不同轨迹对应同一条人类示范动作。推理时，当前 VLA 先提议怎么动，AnyWM 再结合视觉历史重生成动作，无需修改 VLA。[S5](https://arxiv.org/html/2612.11135v1#S1.p3.1)[S8](https://arxiv.org/html/2612.11135v1#S1.I1.i2)[S11](https://arxiv.org/html/2612.11135v1#S3.SS1.p2.2) [S12](https://arxiv.org/html/2612.11135v1#S3.SS2.p3.1) [S13](https://arxiv.org/html/2612.11135v1#S3.SS3.p1.1) [S14](https://arxiv.org/html/2612.11135v1#S3.SS5.p1.1)

### 方法如何工作

1. 收集同一示范时刻的多种 VLA 候选轨迹，让动作重生成器对照同一个人类动作目标学习。
2. 把候选轨迹切成短段，按片段内容选专家，再联系前后动作，辨认整条轨迹准备做什么。
3. 编码近期多视角帧以提取运动线索，用指令签名区分动作外形相似但目标不同的任务。
4. 把轨迹意图和场景变化一起交给生成器，输出考虑目标未来位置的机器人动作。

### 必要术语

- 轨迹意图分解器（TID）：从连续动作的短片段读出候选动作的用途；在本文中让不同 VLA 共用一套轨迹处理模块。
- 共享专家：按短段中的运动内容选择的处理模块；在本文中同类动作可由同一模块处理。
- 指令签名：对指令文本做哈希得到的代码；在本文中帮助区分候选轨迹相似的不同任务。

## 证据

Peekaboo 的 33 项仿真任务都要抓取经过遮挡的移动目标。六种 VLA 分别与自身加 AnyWM 的版本对照，完全微调组平均成功率从 52.9% 升到 78.2%，轻度微调组从 11.8% 升到 72.0%，每种微调程度各用一套共享权重。未参与 AnyWM 训练的 GR00T N1.7 在完全微调组从 69.8% 升到 78.0%。[S6](https://arxiv.org/html/2612.11135v1#S1.p4.1)[S17](https://arxiv.org/html/2612.11135v1#S4.SS1.p3.1) [S18](https://arxiv.org/html/2612.11135v1#S4.SS2.p1.1) [S19](https://arxiv.org/html/2612.11135v1#S4.SS2.p2.1)[S26](https://arxiv.org/html/2612.11135v1#S4.SS3.p3.1) 真机传送带分拣中，SmolVLA 单独运行平均为 23.3%，加 AnyWM 后为 76.7%，两者均有同一机器人上的示范数据用于微调。[S29](https://arxiv.org/html/2612.11135v1#S4.T5)[S30](https://arxiv.org/html/2612.11135v1#S4.T5.2)[S34](https://arxiv.org/html/2612.11135v1#S4.SS5.p1.1)

## 局限

作者报告的零样本针对未参与 AnyWM 训练的 VLA，真机分拣用了约六小时本机示范。仿真计入推理时间，AnyWM 在所用 GPU 上额外约需 70 ms。[S17](https://arxiv.org/html/2612.11135v1#S4.SS1.p3.1)[S19](https://arxiv.org/html/2612.11135v1#S4.SS2.p2.1)[S34](https://arxiv.org/html/2612.11135v1#S4.SS5.p1.1) 我会核查遮挡期间目标若突然改速，预判在多大延迟下仍来得及。

- **判断**：值得读到输入消融和留出 VLA 的实验，可判断轨迹提议有多少增益，以及更换基座后还剩多少。

## 研究关联

如果多种控制模型已经能给出有用的动作提议，轨迹本身就可以作为共享接口。值得借鉴的是让同一段示范对应多种模型的提议，借此训练一个能利用共同意图的修正器。前提是动作格式可对齐，提议里也确实留有可用信息。

### 下一步读哪里

用 [S21](https://arxiv.org/html/2612.11135v1#S4.T3.2)[S31](https://arxiv.org/html/2612.11135v1#S4.SS4.p1.1) 看换成随机轨迹和去掉指令签名分别损失多少，再用 [S32](https://arxiv.org/html/2612.11135v1#S4.SS4.p2.1)[S33](https://arxiv.org/html/2612.11135v1#S4.SS4.p3.1) 看留出 X-VLA 和更换轨迹编码器的结果。接入前要核查不同基座的动作坐标、控制频率和轨迹长度如何对齐。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：44
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.11135v1
- 获取时间：2026-12-09T00:12:46.471372+00:00
- [S1] [AnyWM: One World Model Reads Any VLA’s Trajectory to Anticipate Hidden Motion · 正文段落 1](https://arxiv.org/html/2612.11135v1#abstract1.1)
- [S2] [AnyWM: One World Model Reads Any VLA’s Trajectory to Anticipate Hidden Motion · 正文段落 2](https://arxiv.org/html/2612.11135v1#S0.F1)
- [S3] [I Introduction · 正文段落 3](https://arxiv.org/html/2612.11135v1#S1.p1.1)
- [S4] [I Introduction · 正文段落 4](https://arxiv.org/html/2612.11135v1#S1.p2.1)
- [S5] [I Introduction · 正文段落 5](https://arxiv.org/html/2612.11135v1#S1.p3.1)
- [S6] [I Introduction · 正文段落 6](https://arxiv.org/html/2612.11135v1#S1.p4.1)
- [S7] [I Introduction · 正文段落 8](https://arxiv.org/html/2612.11135v1#S1.I1.i1)
- [S8] [I Introduction · 正文段落 9](https://arxiv.org/html/2612.11135v1#S1.I1.i2)
- [S9] [I Introduction · 正文段落 10](https://arxiv.org/html/2612.11135v1#S1.I1.i3)
- [S10] [II Related Work · 正文段落 12](https://arxiv.org/html/2612.11135v1#S2.p2.1)
- [S11] [III-A Problem Setting and Overview · 正文段落 22](https://arxiv.org/html/2612.11135v1#S3.SS1.p2.2)
- [S12] [III-B Trajectory Intent Decomposer · 正文段落 26](https://arxiv.org/html/2612.11135v1#S3.SS2.p3.1)
- [S13] [III-C Scene Dynamics from Multi-View History · 正文段落 28](https://arxiv.org/html/2612.11135v1#S3.SS3.p1.1)
- [S14] [III-E Training on Mixed VLAs · 正文段落 30](https://arxiv.org/html/2612.11135v1#S3.SS5.p1.1)
- [S15] [IV-A The Peekaboo Benchmark · 正文段落 39](https://arxiv.org/html/2612.11135v1#S4.T1)
- [S16] [IV-A The Peekaboo Benchmark · 正文段落 41](https://arxiv.org/html/2612.11135v1#S4.T2)
- [S17] [IV-A The Peekaboo Benchmark · 正文段落 44](https://arxiv.org/html/2612.11135v1#S4.SS1.p3.1)
- [S18] [IV-B Setup · 正文段落 45](https://arxiv.org/html/2612.11135v1#S4.SS2.p1.1)
- [S19] [IV-B Setup · 正文段落 46](https://arxiv.org/html/2612.11135v1#S4.SS2.p2.1)
- [S20] [IV-C Comparison Experiments · 正文段落 47](https://arxiv.org/html/2612.11135v1#S4.T3)
- [S21] [IV-C Comparison Experiments · 正文段落 48](https://arxiv.org/html/2612.11135v1#S4.T3.2)
- [S22] [IV-C Comparison Experiments · 正文段落 49](https://arxiv.org/html/2612.11135v1#S4.T4)
- [S23] [IV-C Comparison Experiments · 正文段落 50](https://arxiv.org/html/2612.11135v1#S4.T4.2)
- [S24] [IV-C Comparison Experiments · 正文段落 51](https://arxiv.org/html/2612.11135v1#S4.SS3.p1.1)
- [S25] [IV-C Comparison Experiments · 正文段落 52](https://arxiv.org/html/2612.11135v1#S4.SS3.p2.1)
- [S26] [IV-C Comparison Experiments · 正文段落 53](https://arxiv.org/html/2612.11135v1#S4.SS3.p3.1)
- [S27] [IV-C Comparison Experiments · 正文段落 54](https://arxiv.org/html/2612.11135v1#S4.SS3.p4.1)
- [S28] [IV-D Ablation Studies · 正文段落 55](https://arxiv.org/html/2612.11135v1#S4.F4)
- [S29] [IV-D Ablation Studies · 正文段落 56](https://arxiv.org/html/2612.11135v1#S4.T5)
- [S30] [IV-D Ablation Studies · 正文段落 57](https://arxiv.org/html/2612.11135v1#S4.T5.2)
- [S31] [IV-D Ablation Studies · 正文段落 58](https://arxiv.org/html/2612.11135v1#S4.SS4.p1.1)
- [S32] [IV-D Ablation Studies · 正文段落 59](https://arxiv.org/html/2612.11135v1#S4.SS4.p2.1)
- [S33] [IV-D Ablation Studies · 正文段落 60](https://arxiv.org/html/2612.11135v1#S4.SS4.p3.1)
- [S34] [IV-E Real-Robot Experiment · 正文段落 61](https://arxiv.org/html/2612.11135v1#S4.SS5.p1.1)
- [S35] [V Conclusion · 正文段落 62](https://arxiv.org/html/2612.11135v1#S5.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-09/AnyWM One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

When a ball rolls into a tunnel, a person does not wait for it to come out, but reaches for the exit. Vision-language-action (VLA) models, despite rapid progress in general-purpose manipulation, still struggle with such objects that keep moving while temporarily out of sight. The robot must infer the object's motion before it disappears, move in advance to where it will reappear, and grasp it the moment it does. We present AnyWM, a standalone world model that enables any VLA to manipulate such objects without modifying the VLA. VLAs differ widely inside, yet the action trajectory they output is a language they all share. AnyWM takes only this trajectory from the VLA, observes how the scene is evolving, and regenerates actions that account for where the object will be. At its core is our Trajectory Intent Decomposer, which reads from a trajectory what the VLA intends to do. Rather than learning a separate representation for each VLA, it breaks every trajectory into short motion segments and processes each with experts selected by the motion it contains, so that all VLAs share the same experts. A trajectory from an unseen VLA is then a new combination of familiar segments and can be understood without further training. For evaluation we design Peekaboo, a benchmark of 33 tasks in which every target must pass through an occluder before it can be grasped. At each tuning extent, a single set of AnyWM weights improves all six VLAs we evaluate. Average success rises from 52.9% to 78.2% for fully fine-tuned VLAs, and from 11.8% to 72.0% for VLAs that have barely been fine-tuned. AnyWM also generalizes zero-shot to GR00T N1.7, a VLA absent from its training, raising its success rate from 69.8% to 78.0%. With AnyWM, a real robot sorts parcels on a conveyor with an average success rate of 76.7%.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.11135v1
- Authors: Chongkei Chang, Zhidong Deng
- Published: 2026-12-07T13:58:24Z
- Age days: 1

</details>
