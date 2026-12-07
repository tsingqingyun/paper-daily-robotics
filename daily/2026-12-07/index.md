---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: mixed
created: 2026-12-07
---

# 2026-12-07 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先看怎么定位错误动作的来源，再决定改采样、改训练数据，还是加一道执行检查。先读《动作历史覆盖视觉》的注意力交换实验，看视觉信息明明还在时，历史动作怎样左右输出。做接触装配就读 TACMI 的候选打分，看触觉能从现有动作里挑出什么。若问题出在模仿策略越跑越偏，就读 UniKey 的回退补采，看同样多的示范该花在哪些状态上。
> **趋势**：前五篇的共同线索：几篇论文都把干预放在具体出错的地方。TACMI 和 Pass-Critic 在执行前分别检查接触状态和任务进度，UniKey 回到偏离发生的位置补示范，《动作历史覆盖视觉》只对受历史干扰的动作通道加反事实监督。

- **规模**：2545 个候选 → 24 篇入选；回填 0 篇
- **主题**：机器人学习 16、具身智能评测与基准 15、世界模型 13、多模态基础模型 10、智能体 Agent 10、视觉语言动作模型 VLA 7、AI 核心知识地图 1、Sim2Real 1
- **源异常**：1
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval](items/Act%20with%20Sight%2C%20Verify%20by%20Touch%20Adapting%20VLAs%20to%20Object%20Insertion%20via%20Tactile%20Me.md)

> 插销碰到孔沿时，图像很难告诉机器人该往哪儿微调。TACMI 让 VLA 先给出几个动作，再用当前力和触觉去示范库里逐个比对，挑出最符合眼下接触状态的候选。

- **能借鉴什么**：如果一种传感器只在任务的某一段提供决定性信息，可以先用它做动作选择。例如接近目标时让原策略照常提议动作，接触后才用局部物理信号判断该执行哪一个。这个设计值得尝试的前提是，原策略偶尔已经能生成所需的纠偏动作。
- **值得读吗**：值得读到记忆构建和在线查询，尤其要弄清同一个首步动作如何随接触状态改变排名，这比只看插入成功率更容易判断方法能否迁移。

<details><summary>实验依据</summary>

UR5e 真机测试五种销，每种形状每个条件做 32 次，完全插到底才算成功。与用相同示范微调、直接执行单次采样结果的 VLA 相比，TACMI 将方销成功率从 65.6% 提到 84.4%，圆销从 84.4% 提到 100.0%。库中未见的三角、五边形和星形销分别提高 28.1、28.2 和 56.2 个百分点 [S7](https://arxiv.org/html/2612.05625v1#S1.p5.1)[S30](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px1.p1.1)[S32](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px2.p1.1)[S37](https://arxiv.org/html/2612.05625v1#S5.I2.i1)。这支持同一装配设置下向新几何形状迁移，测试使用 2 毫米插入公差，且未额外施加横向偏移 [S32](https://arxiv.org/html/2612.05625v1#S5.SS1.SSS0.Px2.p1.1)。

</details>

### 2. [Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies](items/Pass-Critic%20A%20Phase-Semantic%20Critic%20with%20Online-to-Offline%20Memory%20for%20Deployed%20V.md)

> Pass-Critic 给 VLA 的候选动作判断时机和可行性，区分能推进、做早了、已经做过和做不了，再决定是否替换默认动作。Dual Memory 把执行后的反馈留给同一任务的后续轮次，用来改进判断和候选生成。

- **能借鉴什么**：判断器的输出可以直接服务于控制决策。只要阶段完成与否能从观测判断，就可以先用阶段关系筛掉时机不对的动作，再对可执行的动作排序。四类判断的消融比单纯对比贪心解码更能说明这一步的作用。
- **值得读吗**：值得读到语义输出消融和顺序部署对照，因为前者检验四类判断的贡献，后者才单独回答跨轮复用值多少。

<details><summary>实验依据</summary>

定量结果来自四个仿真基准。仅用 Pass-Critic，相比 π₀.₅ 单次解码，RoboTwin 2.0 成功率从 43.5% 到 58.5%，LIBERO-10 从 93.0% 到 97.5%，CALVIN 平均完成链长从 3.65 到 4.08，ManiSkill3 的监督微调和强化学习微调策略分别从 55.0% 到 62.0%、从 80.0% 到 86.0% [S16](https://arxiv.org/html/2612.05317v1#Sx3.T1.1)[S20](https://arxiv.org/html/2612.05317v1#Sx4.SSx2.SSS0.Px2.p1.1)[S33](https://arxiv.org/html/2612.05317v1#Sx4.SSx4.SSS0.Px4.p1.1)。RoboTwin 同候选的消融中，标量输出为 49.5%，四类判定为 56.5% [S23](https://arxiv.org/html/2612.05317v1#Sx4.T2.1) [S24](https://arxiv.org/html/2612.05317v1#Sx4.T2) [S25](https://arxiv.org/html/2612.05317v1#Sx4.SSx3.p2.1)。另一个顺序部署协议里，双记忆把匹配的无记忆控制器从 59.0% 提到 61.1% [S21](https://arxiv.org/html/2612.05317v1#Sx4.SSx2.SSS0.Px3.p1.1)[S31](https://arxiv.org/html/2612.05317v1#Sx4.T4)。

</details>

### 3. [When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents](items/When%20Action%20History%20Overrides%20Vision%20Understanding%20and%20Mitigating%20Late-Layer%20Cop.md)

> 《When Action History Overrides Vision》发现，游戏智能体即使仍编码着视觉目标的方向，后层注意力也能让它沿用过时动作。作者用成对的动作历史训练 LoRA，并把反事实损失只加到需要改变的动作通道。

- **能借鉴什么**：模型里读得出某条视觉信息，和这条信息能左右最终动作，是两个问题。若智能体说得出目标变了却仍重复旧动作，可以先固定画面、干预历史相关输出，再决定是否需要重训视觉模块。若冲突集中在一个动作维度，也可以把额外训练信号限制在该维度。
- **值得读吗**：值得先读头输出交换，再追到训练样本构造和通道掩码，因为它们决定这种定位和修正能否用于其他动作失败。

<details><summary>实验依据</summary>

摘要覆盖三个 2B–9B 的 VLA 骨干。对微调后的 OpenHA-7B，在相同镜头片段中换入冲突历史对应的头输出，使 20 次中的 19 次转错方向，反向交换恢复全部 20 次。匹配训练预算下，三个骨干的转换准确率均提高，摘要未给分模型数值。Minecraft 闭环测试中，OpenHA-7B 解出 27 个世界中的 21 个，仅用真实历史训练的对照为 12 个。迁移到 ViZDoom 时，Minecraft 训练的 GameScaling-2B 适配器把对空射击从 51.1% 降到 4.6%，未做 Doom 微调。以上均为摘要结果，场景和动作指标各自独立。

</details>

### 4. [UniKey: Keypoints as a Unified Interface for Scalable Data Generation and Policy Learning](items/UniKey%20Keypoints%20as%20a%20Unified%20Interface%20for%20Scalable%20Data%20Generation%20and%20Policy.md)

> UniKey 用同一套三维关键点描述任务目标、定位策略从哪一步跑偏，并让规划器在仿真中从那一步补一条纠错示范。把这些片段加入训练集，策略就能练到自己实际会遇到的偏离状态。

- **能借鉴什么**：专家预算可以优先花在策略自己制造的困难状态上。同一条几何约束既能检查目标有没有完成，也能交给规划器求恢复动作，省去了另写一套失败规则。仿真能准确恢复历史状态、规划器又能从中途接手时，这种数据分配尤其值得试。
- **值得读吗**：值得读到首次偏离的定位和等动作步数对照，因为这篇最可复用的是补哪段数据、从哪一帧开始补。

<details><summary>实验依据</summary>

比较覆盖 ACT、Diffusion Policy 和 π₀.₅，任务包括挂杯、翻摆鞋和依次摆餐具的仿真及 xArm 7 真机版本，以及十项 RoboTwin 仿真任务 [S35](https://arxiv.org/html/2612.05265v1#S4.SS1.SSS0.Px1.p1.1) [S36](https://arxiv.org/html/2612.05265v1#S4.SS1.SSS0.Px2.p1.1) [S37](https://arxiv.org/html/2612.05265v1#S4.SS1.SSS0.Px3.p1.1)。两组从同一数据和检查点出发，每轮新增相同数量的专家动作步。密集采样补完整轨迹，UniKey 补实际偏离处的片段。每个检查点用仿真 100 次、真机 20 次运行的任务成功率衡量 [S37](https://arxiv.org/html/2612.05265v1#S4.SS1.SSS0.Px3.p1.1)[S47](https://arxiv.org/html/2612.05265v1#A0.SS4.SSS1.p2.1)。摘要报告数据效率是密集采样的 2.65 倍，仿真和真机表现接近满分。节选未给倍率的计算口径和逐任务成功率。

</details>

### 5. [DexNDF: Object-Aware Geometric Dexterous Hand Priors](items/DexNDF%20Object-Aware%20Geometric%20Dexterous%20Hand%20Priors.md)

> DexNDF 给定物体和机械手，估计当前手指姿态离合理抓姿有多远，并给出该朝哪里修。它用各手型的适配器接入共享距离场，再沿关节角的几何做去噪或采样。

- **能借鉴什么**：距离场的梯度可以给优化器指出姿态该往哪改，同一个场也能给生成结果和控制候选打分。在动作本来就有角度几何、任务又需要同时保留多种合理解时，可以把这类先验作为规划或控制的一个输入。
- **值得读吗**：值得读到抓姿池和方向监督，再追新手对齐实验。前两处决定场学到什么，后一处决定换手时到底需要准备哪些数据。

<details><summary>实验依据</summary>

整体覆盖六种训练手型和一种未见手型 [S1](https://arxiv.org/html/2612.06306v1#abstract1.1)。去噪表的四手均值中，DexNDF 的关节位置误差为 13.7 毫米，NRDF、HaNDF、HMP 分别为 17.3、15.9、17.4 毫米 [S20](https://arxiv.org/html/2612.06306v1#S4.T1) [S21](https://arxiv.org/html/2612.06306v1#S4.T1.16.1) [S22](https://arxiv.org/html/2612.06306v1#S4.SS0.SSS0.Px3.p1.1)。基于 HOT3D 的 MuJoCo 预测控制中，Allegro 的跟踪成功率由 SPIDER 的 25.0% 到加入 DexNDF 的 30.4% [S31](https://arxiv.org/html/2612.06306v1#S4.T4.5.1) [S32](https://arxiv.org/html/2612.06306v1#S4.SS1.SSS0.Px4.p1.1)。配对强化学习模仿中，相比 ManipTrans 的平均增益为 5.20 个百分点，相比加入 NRDF 的增益区间跨零 [S35](https://arxiv.org/html/2612.06306v1#S4.T1a) [S36](https://arxiv.org/html/2612.06306v1#S4.T1a.5)。节选还报告 Sharpa 迁移有收益，但未给该表的具体数值 [S41](https://arxiv.org/html/2612.06306v1#S4.SS7.p1.1) [S42](https://arxiv.org/html/2612.06306v1#S4.T6a)。

</details>

## 扫读 7 篇

- [WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning](items/WAX%20Grounding%20World-Action%20Representation%20for%20Cross-Embodiment%20Robot%20Learning.md) — WAX 让人和不同机器人先用同一种语言描述动作，也就是手或夹爪在空间里怎么移动，再用目标机器人的关节数据学习具体怎么动。它还让动作生成模块读取预测的未来画面特征，使预计会发生的变化参与动作决策。
- [StyleWarp: Phase-Aligned Gait Models for Stylized, Velocity-Controllable Robot Locomotion](items/StyleWarp%20Phase-Aligned%20Gait%20Models%20for%20Stylized%2C%20Velocity-Controllable%20Robot%20Lo.md) — StyleWarp 让机器人用少量动画步态学会按指定速度走，同时保留角色的步态风格。它先对齐不同样例的落脚和离地时刻，再让控制策略在仿真里练习跟随由此生成的步态。
- [One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit](items/One%20Memory%2C%20Three%20Interfaces%20Aligned%20Latent%20Codes%20for%20Shared%20World%20Memory%20and%20th.md) — BindGram 让生成、语言问答和动作接口读写同一份世界记忆，原有骨干保持冻结。它约束各接口写入的编码彼此对齐，使一个接口更新的状态能被另一个接口正确读出。
- [Dual-Channel Human Intervention Learning and Variable Residual Authority for Frozen-VLA Residual RL](items/Dual-Channel%20Human%20Intervention%20Learning%20and%20Variable%20Residual%20Authority%20for%20Fro.md) — DC-HIL 把人工接管拆成两条训练信号，一条教冻结 VLA 的修正策略该怎么改，另一条教评分器降低对接管前动作的评价。VRA 再根据人工修正有多常超限，学习修正策略能改多大幅度。
- [Imitation Policies Fail Between Contacts: From Target Capability to Data Requirements](items/Imitation%20Policies%20Fail%20Between%20Contacts%20From%20Target%20Capability%20to%20Data%20Requirem.md) — DEMAND 用示范在接触开始附近覆盖了哪些状态，预测模仿策略能否走完两次接触之间的运动。它把预测换成采集计划，给出达到目标成功率所需的数据量，并指出哪些接触前状态值得补。
- [Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning](items/Agentic%20Hill%20Climbing%20Test-Time%20Policy%20Optimization%20for%20Robot%20Learning.md) — Agentic Hill Climbing 用 Agentic Test-Time Policy Optimization 找出机器人策略失败时可以局部修正的动作，再让策略通过学习吸收改进。搜索时会检查修正结束后原策略能不能接着做，部署时由改进后的策略实时控制。
- [HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation](items/HandoffSelect%20External%20Skill%20Retrieval%20and%20World-Model-Guided%20Selection%20for%20Robo.md) — HandoffSelect 在技能库缺能力时从网上补技能，在库里有多个候选时则先预演再选。它比较的是各候选执行后给下一项技能留下的场景，例如盖子会不会挡住接下来的放置动作。

## 其余存档 12 篇

- [RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos](items/RoboLINE%20Learning%20Interaction-Aware%20Navigation%20from%20Egocentric%20Human%20Videos.md) · 多模态基础模型 世界模型 机器人学习 具身智能评测与基准
- [RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model](items/RoboMo%20Bridging%20Humanoid%20Motion%20Generation%20and%20Whole-Body%20Dynamics%20via%20a%20Motion-.md) · 智能体 Agent 世界模型 机器人学习
- [Scaling Neural Network Verification with Distributed $αβ$-CROWN](items/Scaling%20Neural%20Network%20Verification%20with%20Distributed%20%24%CE%B1%CE%B2%24-CROWN.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [Efficient Online Robotic Reinforcement Learning with Explicit Manifold Alignment](items/Efficient%20Online%20Robotic%20Reinforcement%20Learning%20with%20Explicit%20Manifold%20Alignment.md) · 世界模型 机器人学习 具身智能评测与基准
- [ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors](items/ADLIB%20Agentic%20Motion%20Adaptation%20on%20Demand%20for%20Humanoid%20Loco-Manipulation%20with%20Im.md) · 多模态基础模型 智能体 Agent 世界模型
- [How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference](items/How%20to%20Peel%20with%20a%20Knife%20Aligning%20Fine-Grained%20Manipulation%20with%20Human%20Preferenc.md) · 智能体 Agent 世界模型 机器人学习 具身智能评测与基准
- [Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](items/Scaling%20Laws%20for%20End-to-End%20LeVJEPA%20Pretraining%20Compute-%20and%20Data-Efficient%20Repr.md) · AI 核心知识地图
- [The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences](items/The%20Camera%20Changes%20the%20Image%2C%20Not%20the%20Physics%20Learning%20Robot%20Policies%20from%20View-.md) · 世界模型 机器人学习 具身智能评测与基准
- [Quantity-Aware Planning and Grasping for Efficient Multi-Food Packing](items/Quantity-Aware%20Planning%20and%20Grasping%20for%20Efficient%20Multi-Food%20Packing.md) · 智能体 Agent 具身智能评测与基准
- [DexTacHIL-RL: Task-Constrained Human Intervention for Visuo-Tactile Dexterous Reinforcement Learning](items/DexTacHIL-RL%20Task-Constrained%20Human%20Intervention%20for%20Visuo-Tactile%20Dexterous%20Rei.md) · 机器人学习
- [From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training](items/From%20Visual%20Questions%20to%20Execution%20Learning%20Embodied%20Agents%20via%20Evidence-Grounde.md) · 多模态基础模型 智能体 Agent 机器人学习 具身智能评测与基准
- [CAMEO: Context-Aware Multimodal End-to-End Optimal Control](items/CAMEO%20Context-Aware%20Multimodal%20End-to-End%20Optimal%20Control.md) · 多模态基础模型 世界模型 机器人学习 具身智能评测与基准

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：2545
- 入选条目：24
- 回填已见条目：0
- 最高分论文：Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval
- 最高分论文发布时间：2026-12-03T12:58:02Z
- 主要技术对象分类：机器人学习 16、具身智能评测与基准 15、世界模型 13、多模态基础模型 10、智能体 Agent 10、视觉语言动作模型 VLA 7、AI 核心知识地图 1、Sim2Real 1
- 信息源错误：1
- 自动恢复信息源：0

### 信息源错误

- Google DeepMind Blog: not well-formed (invalid token): line 1, column 0 (after 3 attempts)

</details>
