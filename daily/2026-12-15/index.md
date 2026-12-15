---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: mixed
created: 2026-12-15
---

# 2026-12-15 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先解决的问题是，如何把已有的视频知识、仿真经验和机器人执行反馈，变成能在陌生场景中可靠工作的控制能力。建议先读 Lento，看看仅改变动作接口，为什么就能让相同训练数据发挥更大作用。再读 VTA，理解视频模型如何负责规划、控制模型如何负责纠偏，以及两者之间仍有多大差距。最后读 GLA，研究没有机器人动作标签的人类视频究竟能教会策略什么。
> **趋势**：前五篇的共同线索：几篇论文共同关注机器人学习中间环节的设计。GLA 和 VTA 分别把视频转成训练监督和执行计划，Lento 则限制动作的表达方式。EmbodiChain 和 Thinker-RSI 进一步讨论如何重复利用执行记录，让同一次交互同时服务于决策、预测和纠错。

- **规模**：2672 个候选 → 24 篇入选；回填 0 篇
- **主题**：具身智能评测与基准 15、多模态基础模型 13、机器人学习 13、世界模型 12、视觉语言动作模型 VLA 12、智能体 Agent 11、Sim2Real 1
- **源异常**：0
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [EmbodiChain: Generative Simulation and Model Learning for Physical AI](items/EmbodiChain%20Generative%20Simulation%20and%20Model%20Learning%20for%20Physical%20AI.md)

> EmbodiChain 让机器人在不断变化的仿真场景里练习同一个任务，并把每次练习同时用来学习怎么行动、行动后世界会怎样变化。关键是把任务的成功条件独立出来，让机器人、场景和执行动作都可以更换。

- **能借鉴什么**：最值得借鉴的是把成功条件做成独立、可复用的检查程序。这样扩充场景时，可以同时筛掉执行失败的示范，并判断新策略在哪个阶段开始出错。对于需要批量生成训练轨迹的任务，这比单纯增加场景数量更关键。
- **值得读吗**：值得细读任务执行和数据记录部分，尤其适合学习如何组织可复用的仿真实验。平台性能和真机收益则需要补看结果再判断。

<details><summary>实验依据</summary>

评测涵盖操作、移动、跨机器人任务执行和经验生成，指标包括仿真吞吐量、物理误差、有效动作比例、恢复成本、策略成功率和预测误差。[S33](https://arxiv.org/html/2612.18550v1#S4.p1.1) [S34](https://arxiv.org/html/2612.18550v1#S4.T5.3) 作者也提到已有应用研究涉及真机迁移。[S10](https://arxiv.org/html/2612.18550v1#S1.p9.1) 但提供的是评测设计和定性总结，没有具体成绩或对应基线，无法量化它比其他仿真平台快多少，也无法判断生成数据能带来多少真机收益。

</details>

### 2. [Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces](items/Lento%201.0%20Unlocking%20Real-time%20Generalist%20Robot-Use%20Agents%20via%20Minimal-Complete%20I.md)

> Lento 1.0 发现，让视觉语言模型控制机器人时，给它太多编程自由反而可能更难学。它用 Min ARI 保留定位、移动、抓取和反馈纠错所需的动作，把输出统一成短代码，让模型集中学习该对什么物体做什么。

- **能借鉴什么**：如果模型经常知道该抓什么，却写出错误调用，值得先把等价动作统一成一种表达，并让训练数据包含真实的失败和恢复，再考虑扩大模型。这里的受控实验说明，接口本身就能显著改变有限数据的学习效果。
- **值得读吗**：今天最值得优先精读的一篇，重点看表4，因为它把定位方式、动作表达和闭环数据的作用拆开验证了。

<details><summary>实验依据</summary>

仅用匹配的 LIBERO 数据训练，在 LIBERO、LIBERO-Pro、RoboLab、VLABench 上，Qwen 自由编程的平均成功率为24.45%，换成 Min ARI 后为51.00%。直接预测像素为29.46%，离线拼装动作训练为14.08%。这些是受控消融，不能当成完整模型成绩。[S15](https://arxiv.org/html/2612.18627v1#S4.T4) [S16](https://arxiv.org/html/2612.18627v1#S4.T4.5.1) [S17](https://arxiv.org/html/2612.18627v1#S4.SS3.p1.1) [S18](https://arxiv.org/html/2612.18627v1#S4.SS3.SSS0.Px1.p1.1) [S19](https://arxiv.org/html/2612.18627v1#S4.SS3.SSS0.Px2.p1.1)[S22](https://arxiv.org/html/2612.18627v1#S11.p1.1) 完整模型还测试了三种真机。静态 Franka 任务在8张 H100 上扣除网络耗时后端到端延迟为0.89秒。[S21](https://arxiv.org/html/2612.18627v1#S8.T8.5.1)

</details>

### 3. [A Generalist via Latent Actions for Real-World Robot Manipulation](items/A%20Generalist%20via%20Latent%20Actions%20for%20Real-World%20Robot%20Manipulation.md)

> GLA 用大量没有机器人控制标签的视频学习操作，再用有动作记录的机器人数据学习如何真正执行。关键是 MVP-LAM v2 能把不同视角拍到的同一次操作归纳成一个共享的动作编码。

- **能借鉴什么**：扩充视频数据前，值得先检查学到的编码是否保留了实际动作信息。例如，同一次拉抽屉从不同角度看，编码是否一致，同时能否区分拉开和推回。这样的检查能帮助判断新增视频究竟提供了动作知识，还是主要增加了视觉变化。
- **值得读吗**：值得精读潜动作教师和预训练消融，尤其要弄清为什么增加机器人动作数据反而可能损害零样本能力。

<details><summary>实验依据</summary>

对比包括 UniVLA、π₀系列、GR00T-N1系列和 MolmoAct2。[S23](https://arxiv.org/html/2612.18079v1#S5.SS1.p1.1) 在预训练未覆盖的 OMY 单臂和 AI Worker 双臂真机上，任务微调后的平均进度为80%，新视角下为80%，新环境下为59%。经过多任务后训练，在四个保留任务上无需专项微调，平均进度为80%。这些指标允许部分完成。[S29](https://arxiv.org/html/2612.18079v1#S5.SS3.p1.1) [S30](https://arxiv.org/html/2612.18079v1#S5.F6) [S31](https://arxiv.org/html/2612.18079v1#S5.SS3.SSS4.p1.1) [S32](https://arxiv.org/html/2612.18079v1#S5.SS3.SSS4.p2.1) 仿真消融还发现，仅用机器人动作预训练会降低零样本表现，加入潜动作监督后得到恢复。[S35](https://arxiv.org/html/2612.18079v1#S5.SS4.p2.1)

</details>

### 4. [Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation](items/Visual%20Thought%20Action%20Model%20Grounding%20Video%20Foundation%20Models%20for%20Generalizable.md)

> VTA 先让视频模型想象机器人应该怎样完成一段操作，再把视频压缩成控制器可以反复读取的计划记忆。机器人每次纠偏只需结合记忆和实时画面，无须重新生成整段视频。

- **能借鉴什么**：可以把规划质量和执行能力分别测量。若生成视频已经正确展示抓取方式，真机却持续失败，接下来值得优先补充接触操作示范、反馈训练或控制精度测试。继续增加视频生成能力未必能解决这个瓶颈。
- **值得读吗**：值得精读联合训练和失败案例，尤其是为什么控制误差必须反向塑造计划记忆，这比单看视频生成效果更能解释方法。

<details><summary>实验依据</summary>

RoboDojo-Open 仿真中，约20小时适配后，生成视频的指令遵循率为88.13%，实际任务平均成功率为31.50%，去掉强化学习为7.00%。[S32](https://arxiv.org/html/2612.19032v1#S5.SS1.SSS0.Px3.p1.1) [S33](https://arxiv.org/html/2612.19032v1#S5.T1) [S34](https://arxiv.org/html/2612.19032v1#S5.T1.4.1) RoboTwin 随机场景成功率为83.80%，对照 PatchWAM 为66.72%。[S36](https://arxiv.org/html/2612.19032v1#S5.T2.4) AgileX NERO 真机五个未见任务上，VTA 成功率81%，Astra 直接控制为84%，平均完成时间从约15分钟缩短到25秒。两者每项分别测试20次和5次。[S7](https://arxiv.org/html/2612.19032v1#S1.p5.1)[S31](https://arxiv.org/html/2612.19032v1#S5.SS1.SSS0.Px2.p1.1)

</details>

### 5. [Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot](items/Thinker-RSI%20A%20Self-Improving%20Agentic%20Harness%20for%20Humanoid%20Robot.md)

> Thinker-RSI 让人形机器人在执行前预览候选动作的后果，执行后检查实际结果，并把经验分别用来改进决策规则和训练动作模型。它最巧的地方是，失败记录也能成为有用的训练数据。

- **能借鉴什么**：失败轨迹该怎么用，取决于训练目标。一次抓空不适合直接教策略模仿，却能教预测模型理解这种抓法会产生什么后果，也能提醒高层决策在抬手前确认是否抓牢。按学习目标分流执行记录，可以保留更多有用信息。
- **值得读吗**：值得读经验如何筛选和复用，以及全身动作评测部分。要判断递归自改进是否长期有效，还需查看分轮实验和两个循环各自的贡献。

<details><summary>实验依据</summary>

Walker C1 的 MuJoCo 下蹲实验覆盖六种目标条件，每种有五组配对初始扰动。加入手臂逆运动学修正后，手腕执行位置误差从36.33厘米降到3.41厘米，但直接用全身逆运动学可达2.11厘米。修正方案的骨盆下降误差则更低，为1.84厘米，对照为7.71厘米。[S31](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p1.1) [S32](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p2.1) [S33](https://arxiv.org/html/2612.18668v1#S4.T6) [S34](https://arxiv.org/html/2612.18668v1#S4.T6.2) [S35](https://arxiv.org/html/2612.18668v1#S4.T6.3) [S36](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p3.1) 作者还测试了 RoboDojo、RoboColiseum、DexJoCo 和真机任务，但节选没有给出双循环逐轮改进的成功率，现有数字主要支持动作修正的作用。

</details>

## 扫读 7 篇

- [Rethinking Exploration in Online RL with Diffusion-Based Robot Policies](items/Rethinking%20Exploration%20in%20Online%20RL%20with%20Diffusion-Based%20Robot%20Policies.md) — 机器人想通过实际尝试改进动作，随机性太多反而很难试出有效变化。PACE-GRPO 让扩散策略确定性地生成动作，只在一小段执行时间内，给连续动作施加方向一致的偏移。
- [Beyond Task Success in Language-Conditioned Robotics](items/Beyond%20Task%20Success%20in%20Language-Conditioned%20Robotics.md) — Beyond Task Success 追问机器人完成任务时究竟听懂了多少。两项研究分别发现，模型可能把指令里的词记成固定动作线索，而控制器选择动作的方式也会改变它遵循指令的程度。
- [PLAMI: Efficient Robot Agents for Long-Horizon Manipulation](items/PLAMI%20Efficient%20Robot%20Agents%20for%20Long-Horizon%20Manipulation.md) — PLAMI 让一个通用智能体负责拆任务、看进度和处理失败，平时把动作交给冻结的 VLA。只有发现执行出了问题，它才决定让策略重试，还是亲自做局部修正。
- [ArcheOne-3D: Grounding Any 3D Object in the Wild](items/ArcheOne-3D%20Grounding%20Any%203D%20Object%20in%20the%20Wild.md) — ArcheOne-3D 让模型看一张图、读一句指令，直接给出目标物体在三维空间中的包围框。它还可以读取深度信息，帮助判断物体的位置和范围。
- [RISC-3D: Reconstructing Interactive 3D Scenes from Real-World Captures](items/RISC-3D%20Reconstructing%20Interactive%203D%20Scenes%20from%20Real-World%20Captures.md) — RISC-3D 把实景扫描得到的静态三维画面变成机器人能在里面推、拿、开门的仿真场景。关键是先判断每个物体怎样运动、靠什么支撑，再分别重建并校正接触关系。
- [ReCaP: Resumable Code as Policy with On-Demand LLM Recovery](items/ReCaP%20Resumable%20Code%20as%20Policy%20with%20On-Demand%20LLM%20Recovery.md) — ReCaP 让机器人平时按写好的程序干活，遇到异常才请大语言模型救场。关键在于程序记得自己做到了哪一步，模型处理完异常就能交还控制权，机器人不用从头再来。
- [SLEEVE: Robot-Gated Interventions from Critic Value Trends in Reinforcement Learning](items/SLEEVE%20Robot-Gated%20Interventions%20from%20Critic%20Value%20Trends%20in%20Reinforcement%20Learn.md) — SLEEVE 让训练中的机器人观察自己最近一段时间的动作评分。如果评分没有上升，就主动请人接手，直接复用强化学习已有的价值网络。

## 其余存档 12 篇

- [MCL-VLA: Multiple Choice Driving with Vision-Language-Action Models](items/MCL-VLA%20Multiple%20Choice%20Driving%20with%20Vision-Language-Action%20Models.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [Sim-to-Real Policy Repair using Weight-Space Programming](items/Sim-to-Real%20Policy%20Repair%20using%20Weight-Space%20Programming.md) · 世界模型 机器人学习 Sim2Real
- [Neural Motion Generator: Learning Ordered Multi-Goal Motion without Demonstrations](items/Neural%20Motion%20Generator%20Learning%20Ordered%20Multi-Goal%20Motion%20without%20Demonstration.md) · 机器人学习 具身智能评测与基准
- [NetVLA: Networked Vision-Language-Action Models for Coordinated Multi-Robot Manipulation](items/NetVLA%20Networked%20Vision-Language-Action%20Models%20for%20Coordinated%20Multi-Robot%20Manip.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA
- [EgoREACH: A Real-World Egocentric Dataset of Actions, Camera Trajectories, and 3D Hand Poses at Work](items/EgoREACH%20A%20Real-World%20Egocentric%20Dataset%20of%20Actions%2C%20Camera%20Trajectories%2C%20and%203D.md) · 世界模型 机器人学习
- [Residual Velocity Steering: Adapting Frozen Flow VLAs Beyond Demonstrations](items/Residual%20Velocity%20Steering%20Adapting%20Frozen%20Flow%20VLAs%20Beyond%20Demonstrations.md) · 多模态基础模型 视觉语言动作模型 VLA 机器人学习
- [Learning Stable Visual Tokens for Predictive Robot Control](items/Learning%20Stable%20Visual%20Tokens%20for%20Predictive%20Robot%20Control.md) · 智能体 Agent 具身智能评测与基准
- [BoCon: An Extremely Low-Cost Universal Robot Teleoperation Framework](items/BoCon%20An%20Extremely%20Low-Cost%20Universal%20Robot%20Teleoperation%20Framework.md) · 世界模型 机器人学习
- [BAIR at CDC 2026](items/BAIR%20at%20CDC%202026.md) · 智能体 Agent 世界模型 机器人学习 具身智能评测与基准
- [WorldMemory: Unifying Recall and Prediction in World Action Models](items/WorldMemory%20Unifying%20Recall%20and%20Prediction%20in%20World%20Action%20Models.md) · 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- [$Σ$-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration](items/%24%CE%A3%24-0%20Learning%20Humanoid%20Dexterous%20Whole-Body%20Manipulation%20from%20Any%20Demonstration.md) · 机器人学习
- [Man in the Middle of the Robot: Action-in-Transit Attacks on Chunked Remote Vision-Language-Action Inference](items/Man%20in%20the%20Middle%20of%20the%20Robot%20Action-in-Transit%20Attacks%20on%20Chunked%20Remote%20Visio.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：2672
- 入选条目：24
- 回填已见条目：0
- 最高分论文：EmbodiChain: Generative Simulation and Model Learning for Physical AI
- 最高分论文发布时间：2026-12-11T14:13:04Z
- 主要技术对象分类：具身智能评测与基准 15、多模态基础模型 13、机器人学习 13、世界模型 12、视觉语言动作模型 VLA 12、智能体 Agent 11、Sim2Real 1
- 信息源错误：0
- 自动恢复信息源：0

</details>
