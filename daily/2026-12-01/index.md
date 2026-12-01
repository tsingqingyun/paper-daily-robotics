---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: mixed
created: 2026-12-01
---

# 2026-12-01 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先看一个部署问题：机器人任务失败后，怎么分辨是选错了下一步、找错了接触点，还是手没有到位？先读 ATLAS，看它怎样用同一批尝试分别修正场景理解和控制误差。再读 AWAM，看预测结果如何在动作执行前触发改计划。若失败主要随物体朝向变化，读 Eq.Bot 的动作恢复部分，检查策略输入和输出是否用了同一套坐标变换。
> **趋势**：前五篇的共同线索：ATLAS、AWAM 和 Eq.Bot 都把容易出错的中间量单独拿出来处理，分别是接触目标与手部偏差、意图的预测后果、观测与动作之间的坐标变换。Robo-EMG 和 AIRoA MoMa 则从采集端着手，把肌肉活动或步骤顺序与结果记录下来，让训练能利用原本容易丢失的信息。

- **规模**：2525 个候选 → 24 篇入选；回填 0 篇
- **主题**：具身智能评测与基准 18、多模态基础模型 18、视觉语言动作模型 VLA 18、机器人学习 11、世界模型 9、智能体 Agent 9、Sim2Real 1
- **源异常**：1
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video](items/ATLAS%20Agentic%20Harness%20for%20Whole-Body%20Intelligence%20from%20Human%20Video.md)

> ATLAS 让人形机器人用一段相关的人类视频和一句指令学习新任务：保留示范里的全身配合，把走路路线和手的接触位置按现场重排。执行时，手伸偏了就学着补偿，找错目标或误判成功则交给智能体复查。

- **能借鉴什么**：手抓空时，可以分别检查目标接触点是否选对，以及手是否到了那个点。只要已有跟踪器大体能复现示范里的身体配合，就值得先测试对齐后的参考动作，再决定是否需要学习手部补偿。
- **值得读吗**：值得细读快环如何从尝试日志学到手部补偿，再对照真机捡拾实验看补偿在什么误差范围内奏效。

<details><summary>实验依据</summary>

SIMPLE 仿真的 XMovePick、XMoveBendPick、BendPick 分别成功 29/30、28/30、30/30，距各任务最佳所列基线至多差一次。基线每任务用 100 条机器人示范微调。作者指出箱子容许厘米级偏差，这组成绩主要体现动作重排的效果。[S27](https://arxiv.org/html/2611.39194v1#S3.T1.3)[S28](https://arxiv.org/html/2611.39194v1#S3.T1)[S31](https://arxiv.org/html/2611.39194v1#S4.SS2.SSS0.Px2.p1.1) 真机捡三种地面物体时，带在线修正的成功率为 63%，无修正为 25%（摘要，[S10](https://arxiv.org/html/2611.39194v1#S1.p5.1)）。楼梯取物和白板写字也有真机演示。[S5](https://arxiv.org/html/2611.39194v1#S0.F1)[S26](https://arxiv.org/html/2611.39194v1#S3.F5)

</details>

### 2. [AWAM-0: Agentic World Action Model for Embodied Intelligence](items/AWAM-0%20Agentic%20World%20Action%20Model%20for%20Embodied%20Intelligence.md)

> AWAM-0 让机器人先提出下一步操作，再用世界动作模型预测这一步可能造成的结果。预测提示有问题就重想，执行后的实际反馈也能触发改计划。

- **能借鉴什么**：如果后续步骤依赖某个具体状态，可以把它写成当前意图的审查条件。例如先检查交接后另一只手是否还能接近物体。这样就能检验世界预测是否改变了操作决策，而不只看预测画面是否逼真。
- **值得读吗**：值得读到意图审查规则和消融，因为这两处才能说明预测反馈在什么情况下改变了实际决策。

<details><summary>实验依据</summary>

RoboDojo 表 1 按得分／成功率汇报，AWAM 平均为 20.08／14.26，OpenWAM 为 17.18／11.92。AWAM 的长程和记忆两栏更高，精度和泛化两栏低于 OpenWAM。[S32](https://arxiv.org/html/2611.39553v1#S6.T1)[S33](https://arxiv.org/html/2611.39553v1#S6.T1.2.1) 双臂 BiCoord 的平均整任务成功率表值为 AWAM 38.2、AWAM-Pro 54.7、FastWAM 29.2、Harness+WAM 24.4。[S35](https://arxiv.org/html/2611.39553v1#S6.T2)[S36](https://arxiv.org/html/2611.39553v1#S6.T2.2.1) 节选也提到真机评测，但缺少可单独归于真机的任务成绩和试验数。[S7](https://arxiv.org/html/2611.39553v1#S1.I1.i4)[S30](https://arxiv.org/html/2611.39553v1#S6.p3.1)

</details>

### 3. [Robo-EMG: A Teleoperator EMG Dataset for Learning Robot Manipulation Policies](items/Robo-EMG%20A%20Teleoperator%20EMG%20Dataset%20for%20Learning%20Robot%20Manipulation%20Policies.md)

> Robo-EMG 用遥操作员的肌电信号给机器人策略加一道训练题：除了学示范动作，还要从常规观测中预测对应的肌电特征。部署时移除这道预测分支，机器人照常用图像、指令和自身状态出动作。

- **能借鉴什么**：采集时能测、部署时难测的信号，也可以拿来训练。这个思路适用于额外信号与动作阶段有稳定联系、而常规观测保留了可学习线索的情况。时间对齐本身值得当成实验变量。
- **值得读吗**：值得读到对齐和损失权重实验，因为它们直接检验了额外监督该怎么接进原有动作训练。

<details><summary>实验依据</summary>

同一 π₀.₅ 骨干在 ALOHA 上测试九项任务，每项 50 次，以满足任务完成条件的比例计分。仅学动作、额外预测逐通道激活、额外预测编码向量的平均成功率分别为 40.9%、47.1%、58.9%。[S19](https://arxiv.org/html/2611.39508v1#S4.p1.1)–[S24](https://arxiv.org/html/2611.39508v1#S4.T2.5) 五项真机任务的对齐对照中，按任务选窗口得 68.0%，两个固定窗口得 58.4% 和 53.6%。[S28](https://arxiv.org/html/2611.39508v1#S4.SS2.p3.1) 摘要还报告遮挡、其他骨干和仿真视觉扰动下有收益，节选未给出这些比较的具体增幅。

</details>

### 4. [AIRoA MoMa: A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conversion, and VLA Pre-Training](items/AIRoA%20MoMa%20A%20Fleet-Scale%20Platform%20for%20Mobile-Manipulation%20Data%20Collection%2C%20Conve.md)

> AIRoA MoMa 把跨站点采集的移动操作录像和控制日志变成可筛选、可重组的训练步骤。它在遥操作时就记录每一步属于哪次任务、排第几、是否成功，再用 rebake 对齐并检查传感流。

- **能借鉴什么**：给任务执行分配统一标识，再给每个步骤记下位置和结果，就能在筛掉坏片段后仍追溯上下文。这样的数据也能按站点或机器人留出，用同一批记录检验步骤学习和跨站点迁移。[S22]
- **值得读吗**：值得细读采集标注和 rebake，因为怎样保留任务上下文、怎样在打包前检出问题，比一个总体小时数更容易迁移到其他采集项目。

<details><summary>实验依据</summary>

原始池为 8 站点、56 台机器人、80,809 小时。公开 MoMa 5k 有 5,025 小时成功步骤，发布的检查点用 15,952 小时内部数据继续预训练。[S31](https://arxiv.org/html/2611.40310v1#S5.T2.4) 摘要报告微调策略在五项真机任务的 14 个步骤上成功 60/70 次（85.7%），每步从指定初态单独测试。所给材料缺少同条件下直接微调原版 π₀.₅ 的成绩，无法据此量化继续预训练带来的增益。

</details>

### 5. [Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation](items/Eq.Bot%20Model-Agnostic%20Canonicalization%20for%20Equivariant%20Robotic%20Manipulation.md)

> Eq.Bot 先把观测转到策略熟悉的标准朝向，让原策略预测一次，再把抓取位置和手腕姿态转回现场坐标。物体转了一个角度时，它希望动作也跟着转同样的角度。

- **能借鉴什么**：当任务规则对某类整体旋转保持一致，数据就可以先合到同一朝向来学。判断这招能不能接进现有策略，先核对动作究竟在哪个坐标系里表达，以及它是绝对目标还是相对增量。
- **值得读吗**：值得细读动作恢复表和等变条件，因为能否复用这个方法取决于输出怎么换坐标，以及朝向估计能否保持一致。

<details><summary>实验依据</summary>

仿真比较覆盖 Ravens、LIBERO、VLABench 和 RoboTwin 2.0，分别对照对应的原策略。[S24](https://arxiv.org/html/2611.40348v1#S5.SS2.p1.1) 例如 Ravens 未见形状装箱在 100 条示范下，完成度得分为 CLIPORT 32.0%、OptNet 50.0%、DirNet 51.0%。[S17](https://arxiv.org/html/2611.40348v1#S5.T1)[S18](https://arxiv.org/html/2611.40348v1#S5.T1.7.1) 真机在 UR5e 上测试放物体、装箱和叠块，摘要报告有改善。所给节选缺少真机任务逐项成绩、测试次数和具体延迟，不能从 Ravens 的得分推算这些量。[S21](https://arxiv.org/html/2611.40348v1#S5.SS1.p2.1)[S22](https://arxiv.org/html/2611.40348v1#S5.SS1.p3.1)[S35](https://arxiv.org/html/2611.40348v1#Sx5.p3.1)

</details>

## 扫读 7 篇

- [Flow2Act: Learning to Act through Geometrically Grounded Motion Anticipation](items/Flow2Act%20Learning%20to%20Act%20through%20Geometrically%20Grounded%20Motion%20Anticipation.md) — Flow2Act 让机器人在出手前先估计眼前的场景点接下来会往哪儿动。它把学习这种预测的内部状态直接交给 VLA 的动作生成器。
- [PhysiOmniDuplex-Bench: A Benchmark for Embodied Interactive Agents in Real-World Physical Environments](items/PhysiOmniDuplex-Bench%20A%20Benchmark%20for%20Embodied%20Interactive%20Agents%20in%20Real-World.md) — PhysiOmniDuplex-Bench 测服务智能体能否在有物体、说话和动作同时发生的场景里，把请求理解对、接话接准并办完。它用固定音视频回放比较可观察反应，并给出了人和任务状态会随系统行动改变的闭环协议。
- [QuadArm-VLA: Shaping Vision-Language-Action Systems for General Quadrupedal Whole-Body Loco-Manipulation](items/QuadArm-VLA%20Shaping%20Vision-Language-Action%20Systems%20for%20General%20Quadrupedal%20Whole.md) — QuadArm-VLA 让背着机械臂的四足机器人学会边挪身子边操作。它先用全身控制器发现腿、机身和手臂怎样配合，再把配合方式写进一个便于 VLA 发指令的控制接口。
- [Agentic Robotics: A Functional Perspective](items/Agentic%20Robotics%20A%20Functional%20Perspective.md) — Agentic Robotics: A Functional Perspective 用一项任务如何被观察、决策、执行和纠正来读机器人研究。它尤其关注机器人怎样利用行动反馈，以及实验中哪些能力其实由外部信息或执行支持提供。
- [FreeAct: Demonstration-Free Robot Adaptation via Action-Grounded Generated Videos](items/FreeAct%20Demonstration-Free%20Robot%20Adaptation%20via%20Action-Grounded%20Generated%20Videos.md) — FreeAct 用生成视频帮助已有 VLA 适应新环境，省去在目标环境逐条录制专家示范。它先用真实机器人视频学出与末端和夹爪运动对齐的动作词表，再用这套词表给生成视频打标签。
- [Parameter-Efficient Multi-Task Reinforcement Learning for Vision-Language-Action Models](items/Parameter-Efficient%20Multi-Task%20Reinforcement%20Learning%20for%20Vision-Language-Action.md) — PE-RL 冻结 VLA 主体，只用一个小适配器做强化学习后训练。它让适配器沿预训练权重的主要输入方向起步，并在训练中根据策略实际改变了多少来调节更新。
- [SimVLA 2.0: Instruction-Conditioned Control without Language Pretraining](items/SimVLA%202.0%20Instruction-Conditioned%20Control%20without%20Language%20Pretraining.md) — SimVLA 2.0 测的是，面对一批反复出现的操作任务，机器人是否还需要语言预训练。它把指令映射成从动作监督中学出的编码，再和预训练视觉特征一起生成动作。

## 其余存档 12 篇

- [Demo2Skill: Equipping Robo-Use Agents with Dexterous Skills through Demonstration and Simulation](items/Demo2Skill%20Equipping%20Robo-Use%20Agents%20with%20Dexterous%20Skills%20through%20Demonstration.md) · 多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 Sim2Real
- [GenVLA: Execution-Conditioned Parameter Generation for Vision-Language-Action Policies](items/GenVLA%20Execution-Conditioned%20Parameter%20Generation%20for%20Vision-Language-Action%20Pol.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [Pixel Code Policy: Discovering Simple Visuomotor Programs from Demonstrations](items/Pixel%20Code%20Policy%20Discovering%20Simple%20Visuomotor%20Programs%20from%20Demonstrations.md) · 智能体 Agent 机器人学习 具身智能评测与基准
- [Rewarding Success as Risk: Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard](items/Rewarding%20Success%20as%20Risk%20Auditing%20an%20Evaluator%20Revision%20in%20an%20Embodied%20VLA%20Safe.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [PruneCheck: Closed-Loop Selection for Safe Pruning of Vision-Language-Action Policies](items/PruneCheck%20Closed-Loop%20Selection%20for%20Safe%20Pruning%20of%20Vision-Language-Action%20Poli.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [Planning as Likelihood Evaluation: A Score-Based Theory of Joint-Embedding World Models](items/Planning%20as%20Likelihood%20Evaluation%20A%20Score-Based%20Theory%20of%20Joint-Embedding%20World.md) · 智能体 Agent 世界模型 具身智能评测与基准
- [Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds](items/Self-Improving%20Embodied%20Agents%20Making%20the%20Leap%20from%20Virtual%20to%20Real%20Worlds.md) · 智能体 Agent
- [Unlocking Hidden Skills of Generalist Robot Policies by Steering Them in the Right Direction](items/Unlocking%20Hidden%20Skills%20of%20Generalist%20Robot%20Policies%20by%20Steering%20Them%20in%20the%20Rig.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [WorldAug: Augmenting Robot Demonstrations through Physical-World Randomization and Controlled Perturbations](items/WorldAug%20Augmenting%20Robot%20Demonstrations%20through%20Physical-World%20Randomization%20an.md) · 多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [An Empirical Study of Data-Loading Bottlenecks (and Non-Bottlenecks) in Robotic Imitation Learning](items/An%20Empirical%20Study%20of%20Data-Loading%20Bottlenecks%20%28and%20Non-Bottlenecks%29%20in%20Robotic.md) · 机器人学习 具身智能评测与基准
- [DFM-WAM: Discrete Flow Matching World-Action Models from Pretraining to Post-Training](items/DFM-WAM%20Discrete%20Flow%20Matching%20World-Action%20Models%20from%20Pretraining%20to%20Post-Trai.md) · 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [Sight: Anchoring Execution Intent in Robotic Policies](items/Sight%20Anchoring%20Execution%20Intent%20in%20Robotic%20Policies.md) · 世界模型 视觉语言动作模型 VLA

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：2525
- 入选条目：24
- 回填已见条目：0
- 最高分论文：ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video
- 最高分论文发布时间：2026-11-29T00:55:22Z
- 主要技术对象分类：具身智能评测与基准 18、多模态基础模型 18、视觉语言动作模型 VLA 18、机器人学习 11、世界模型 9、智能体 Agent 9、Sim2Real 1
- 信息源错误：1
- 自动恢复信息源：0

### 信息源错误

- Google DeepMind Blog: not well-formed (invalid token): line 1, column 0 (after 3 attempts)

</details>
