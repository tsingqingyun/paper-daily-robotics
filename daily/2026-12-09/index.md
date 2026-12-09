---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: mixed
created: 2026-12-09
---

# 2026-12-09 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先解决的问题是，机器人换了场景、视角或遇到遮挡后，怎样判断它究竟丢了什么信息。先看 Humanoid World，学怎么用分阶段指标定位长任务在哪一步中断。想了解怎样给现有策略补上运动预判，读 AnyWM 的轨迹消融。想知道模型给出的空间答案是否真的左右动作，读 SpaVLA 的答案干预。
> **趋势**：前五篇的共同线索：几篇论文都把成功率拆到具体条件下解释。机器人实验分别控制换场景、动态遮挡、空间指代和相机位姿，端边云综述则把同样的追问延伸到执行链路，要求记录信息到达时是否仍然可用，以及任务最终有没有完成。

- **规模**：2550 个候选 → 24 篇入选；回填 0 篇
- **主题**：多模态基础模型 17、具身智能评测与基准 16、视觉语言动作模型 VLA 16、世界模型 14、智能体 Agent 9、机器人学习 9、Sim2Real 3
- **源异常**：1
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](items/Humanoid%20World%20A%20Comprehensive%20Benchmark%20for%20Humanoid%20Loco-Manipulation%20from%20Sim.md)

> Humanoid World 用真实房间的扫描和经过物理校验的物体搭出仿真环境，让人形机器人练习边走边操作。Humanoid Composer 把任务拆成可逐段验证的动作，生成训练示范，也让长任务可以按阶段检查。

- **能借鉴什么**：对长任务，可以把成功条件写成一串可观测的物体状态，同时报告整项成功率和首次失败前的进度。这样两个终点成绩相同的策略，也能按各自卡在抓取、搬运还是放置来选下一轮要补的数据。
- **值得读吗**：值得读到评测协议和跨房间任务的阶段结果，尤其是看同一个完成率如何掩盖不同的失误位置。

<details><summary>实验依据</summary>

标准仿真对比六种策略、十项任务，每个策略和任务组合跑 50 次，成功率按是否在时限内达到目标计算。[S20](https://arxiv.org/html/2612.11498v1#S3.SS5.p1.1)[S25](https://arxiv.org/html/2612.11498v1#S5.T3.5.1) [S26](https://arxiv.org/html/2612.11498v1#S5.T3.6) [S27](https://arxiv.org/html/2612.11498v1#S5.p1.1) [S28](https://arxiv.org/html/2612.11498v1#S5.SS1.p1.1) [S29](https://arxiv.org/html/2612.11498v1#S5.SS1.p2.1) H2 双手开瓶中，ACT 达 78%，两个 VLA 和 Fast-WAM 为 10%–42%。搬篮子的六种策略换到未见仿真场景后均为 0%。[S25](https://arxiv.org/html/2612.11498v1#S5.T3.5.1)[S32](https://arxiv.org/html/2612.11498v1#S5.T4.5) 最长的跨房间任务里，两种 VLA 各只完成 2/50 次。真机 G1 上，两种 VLA 零样本迁移到三项基础任务，脚踏桶投放则在用十条真机示范微调后成功。[S7](https://arxiv.org/html/2612.11498v1#S1.tab1.13)

</details>

### 2. [AnyWM: One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion](items/AnyWM%20One%20World%20Model%20Reads%20Any%20VLA%27s%20Trajectory%20to%20Anticipate%20Hidden%20Motion.md)

> AnyWM 让机器人在移动物体被挡住时提前伸手，到它即将出现的位置等候。它把现有 VLA 的动作轨迹切成短段，读出大致动作意图，再结合近期多视角画面重生成轨迹。

- **能借鉴什么**：如果多种控制模型已经能给出有用的动作提议，轨迹本身就可以作为共享接口。值得借鉴的是让同一段示范对应多种模型的提议，借此训练一个能利用共同意图的修正器。前提是动作格式可对齐，提议里也确实留有可用信息。
- **值得读吗**：值得读到输入消融和留出 VLA 的实验，可判断轨迹提议有多少增益，以及更换基座后还剩多少。

<details><summary>实验依据</summary>

Peekaboo 的 33 项仿真任务都要抓取经过遮挡的移动目标。六种 VLA 分别与自身加 AnyWM 的版本对照，完全微调组平均成功率从 52.9% 升到 78.2%，轻度微调组从 11.8% 升到 72.0%，每种微调程度各用一套共享权重。未参与 AnyWM 训练的 GR00T N1.7 在完全微调组从 69.8% 升到 78.0%。[S6](https://arxiv.org/html/2612.11135v1#S1.p4.1)[S17](https://arxiv.org/html/2612.11135v1#S4.SS1.p3.1) [S18](https://arxiv.org/html/2612.11135v1#S4.SS2.p1.1) [S19](https://arxiv.org/html/2612.11135v1#S4.SS2.p2.1)[S26](https://arxiv.org/html/2612.11135v1#S4.SS3.p3.1) 真机传送带分拣中，SmolVLA 单独运行平均为 23.3%，加 AnyWM 后为 76.7%，两者均有同一机器人上的示范数据用于微调。[S29](https://arxiv.org/html/2612.11135v1#S4.T5)[S30](https://arxiv.org/html/2612.11135v1#S4.T5.2)[S34](https://arxiv.org/html/2612.11135v1#S4.SS5.p1.1)

</details>

### 3. [SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation](items/SpaVLA%20From%20Explicit%203D%20Spatial%20Understanding%20to%20Robotic%20Manipulation.md)

> SpaVLA 先根据画面和指令明确机器人该拿哪个物体、该放到哪里，再让动作模块利用这个答案生成动作。它用和示范轨迹对齐的空间问答来教模型解指代，并把几何特征送进视觉语言模型。

- **能借鉴什么**：如果指令执行容易错在选对象，可以让模型输出一个可直接检查的目标答案，再干预这个答案，观察机器人是否跟着改选。这样可以把‘理解错了’和‘理解对了但手没做对’变成两个能分别检验的问题。
- **值得读吗**：值得读到答案如何进入动作专家，以及干预答案后动作如何变化，这比单看空间问答分数更能解释它怎么工作。

<details><summary>实验依据</summary>

同一检查点在 MMSI-Bench 和 MindCube 的问答准确率为 48.6% 和 95.1%。仿真操作中，Google Robot 的 Visual Matching 成功率为 83.1%，20 项 SimplerEnv-Spatial 的平均成功率为 65.6%，最强适配基线 InternVLA-M1 为 37.3%。[S6](https://arxiv.org/html/2612.11628v1#S1.p5.1)[S9](https://arxiv.org/html/2612.11628v1#S1.I1.i4)[S18](https://arxiv.org/html/2612.11628v1#S5.T2.7.1) [S19](https://arxiv.org/html/2612.11628v1#S5.T2) [S20](https://arxiv.org/html/2612.11628v1#S5.T2.14.1) 最终配置省去答案后，空间操作成功率为 58.4%。[S27](https://arxiv.org/html/2612.11628v1#S5.T3)[S28](https://arxiv.org/html/2612.11628v1#S5.SS3.SSS0.Px1.p2.p1.1) Franka 真机上，面包重新排列且视角部分被挡时，SpaVLA 成功率为 83.3%，π₀.₅ 和 InstructVLA 分别为 44.4% 和 55.6%。[S22](https://arxiv.org/html/2612.11628v1#S5.F6) [S23](https://arxiv.org/html/2612.11628v1#S5.SS2.p1.1) [S24](https://arxiv.org/html/2612.11628v1#S5.SS2.p2.1)

</details>

### 4. [VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning](items/VM-VLA%20Viewpoint-Robust%20Monocular%20Vision-Language-Action%20Model%20via%20Multi-View%20Re.md)

> VM-VLA 让单相机机器人在相机挪位后还能继续操作。训练时补出同一场景的新视角，让模型练习从一张图预测另一张，并学习用粗略相对视角调整动作，部署时视觉输入仍是一张 RGB 图。

- **能借鉴什么**：当部署只能装一台相机，额外机位仍可以在采集时用来提供监督。可以先做一个只随机混入各机位图像的对照，再检查要求模型预测同一时刻的另一视图，能否提供额外收益。
- **值得读吗**：值得读到 LIBERO 的逐项消融和真机协议，前者量出各步骤的增益，后者说明实际测试换过哪些机位。

<details><summary>实验依据</summary>

LIBERO 仿真中，原机位和新机位平均任务成功率分别为 84.6% 和 77.3%，同样用多视角数据训练的 π₀.₅ 为 76.6% 和 18.4%。RLBench 十项任务的新机位均值为 42.7%，对应最强对照 MoLeVLA 为 18.7%。[S21](https://arxiv.org/html/2612.10381v1#S3.T1.1) [S22](https://arxiv.org/html/2612.10381v1#S3.T1) [S23](https://arxiv.org/html/2612.10381v1#S4.T2.1) [S24](https://arxiv.org/html/2612.10381v1#S4.T2)[S41](https://arxiv.org/html/2612.10381v1#A3.SS1.p1.1) LIBERO 逐项加入合成视角、重建和位姿条件，新视角成功率从仅混入实拍多视角的 16.0% 依次升至 51.7%、71.2% 和 77.3%。[S30](https://arxiv.org/html/2612.10381v1#S4.T4.1)[S31](https://arxiv.org/html/2612.10381v1#S4.T4) SO-101 真机三项任务中，新机位均值为 77.8%，多视角训练的 π₀.₅ 为 25.6%。[S27](https://arxiv.org/html/2612.10381v1#S4.T3.1)[S28](https://arxiv.org/html/2612.10381v1#S4.T3)[S35](https://arxiv.org/html/2612.10381v1#S4.SS4.p1.1)

</details>

### 5. [End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions](items/End-Edge-Cloud%20Split%20Computing%20for%20LLMs%2C%20VLMs%2C%20VLAs%2C%20and%20Agentic%20AI%20Systems%2C%20Orc.md)

> 这篇端边云拆分计算综述研究感知、推理和执行分布在不同设备时，怎么保证整项任务顺利完成。它的分析方法把计算放置、跨层传输、状态管理和运行时调度放进同一条执行链。

- **能借鉴什么**：设计拆分点时，可以给每条跨设备消息标记它基于何时的状态、最迟什么时候能用，以及过期后本地还能怎么执行。这样能发现一种常见漏项，某个模型阶段变快了，但整个工作流仍可能因为等待远端结果而耽误任务。
- **值得读吗**：值得读到任务依赖和评测章节，用来审查一个端边云系统是否把通信、等待和恢复的代价都算进结果。

<details><summary>实验依据</summary>

证据来自所综述工作的分析模型、仿真、回放、硬件测量和真实部署，节选未给出统一环境下的汇总成绩。[S10](https://arxiv.org/html/2612.10434v1#S2.SS3.p2.1)[S31](https://arxiv.org/html/2612.10434v1#S8.SS4.p1.1) [S32](https://arxiv.org/html/2612.10434v1#S8.SS4.p2.1) [S33](https://arxiv.org/html/2612.10434v1#S8.SS4.p3.1) 例如 [S33](https://arxiv.org/html/2612.10434v1#S8.SS4.p3.1) 引用 EmbodiedIntentBench 的仿真无人机任务回放，离线目标召回率 87.5% 的配置完成 16 种任务条件中的 1 种，召回率 78.5% 的配置完成 14 种。这个对比支持在该回放中同时看识别和任务完成，节选未交代两套配置的具体差异，无法据此确定造成差距的单一因素。

</details>

## 扫读 7 篇

- [RoboWorld100: Learning and Evaluating Robot World Models from Diverse Play](items/RoboWorld100%20Learning%20and%20Evaluating%20Robot%20World%20Models%20from%20Diverse%20Play.md) — RoboWorld100 用人操作机器人时的多样交互来训练世界模型，再检查模型是否会随输入动作预测出合理的变化。它还把策略放进模型里运行和训练，检验预测能否支撑策略评估与改进。
- [ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer](items/ReEmbody%20Cross-Embodiment%20Robot%20Learning%20via%20Zero-Shot%20Data%20Transfer.md) — ReEmbody 把旧机器人的演示变成能训练新机器人的数据。它从旧演示提取物体关系、接触和时序，指导智能体为新机器人重做动作，再生成对应的相机画面。
- [RoboDeliberator: Benchmarking Agentic Cognitive Capabilities in Interactive Embodied Tasks](items/RoboDeliberator%20Benchmarking%20Agentic%20Cognitive%20Capabilities%20in%20Interactive%20Embod.md) — RoboDeliberator 把人形机器人智能体的测试分成基本交互、单项能力和多步协作。结合执行轨迹看分数，可以追查智能体究竟卡在找信息、记信息、判断物理关系，还是确认动作结果。
- [DiscoFlow: Disentangled Component Flow Matching with Relational Flow Alignment for Bimanual Manipulation](items/DiscoFlow%20Disentangled%20Component%20Flow%20Matching%20with%20Relational%20Flow%20Alignment%20fo.md) — DiscoFlow 让双臂机器人的各运动部件保有各自的动作生成过程，同时在训练中约束这些过程彼此协调。这样每个部件的动作可以单独取出，也能保留协作所需的关系。
- [GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation](items/GEAR-Nav%20Geometric%20Energy-Guided%20Aggregation%20and%20Refinement%20for%20Vision-Language.md) — GEAR-Nav 用第一视角视频里的三维几何教机器人修改导航路径，即使视频没有动作标注或目标路线。部署时，模型从 RGB 和导航目标出发，反复修正自己采样的路径。
- [OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](items/OneExo%20From%20One%20Demonstration%20to%20Generalizable%20Humanoid%20Loco-Manipulation%20with%20E.md) — OneExo 从每项任务的一次真实操作示范出发，在数字孪生里生成包含走路和动手的全身轨迹。它还用训练时可见的外部视角教策略理解身体与场景的相对位置，部署时只用机载观测和本体感知。
- [Camera-Agnostic Robot Navigation via Cross-Embodiment Transfer](items/Camera-Agnostic%20Robot%20Navigation%20via%20Cross-Embodiment%20Transfer.md) — 这篇的相机无关导航规划器用每条相机射线的几何信息处理针孔和鱼眼画面，再让规划器考虑车辆与机器人的差异。这样就能把汽车导航数据和机器人导航数据放在一起训练。

## 其余存档 12 篇

- [LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator](items/LinearEWM%20Linear-Time%20Action-Conditioned%20Embodied%20World%20Model%20as%20Robot%20Simulator.md) · 世界模型 Sim2Real 具身智能评测与基准
- [Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?](items/Patch%2C%20Don%27t%20Retrain%20Can%20LLM%20Agents%20Program%20the%20Weights%20of%20a%20Complex%20Robot%20Polic.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA
- [Behavior-Aligned Embodied Visual Restoration for Vision-Language-Action Models in Smoke-Obscured Environments](items/Behavior-Aligned%20Embodied%20Visual%20Restoration%20for%20Vision-Language-Action%20Models%20i.md) · 多模态基础模型 视觉语言动作模型 VLA
- [AnyContrast: Representing Anything with General-Purpose Contrastive Supervision](items/AnyContrast%20Representing%20Anything%20with%20General-Purpose%20Contrastive%20Supervision.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [W-MoE: Predictive World-Model-Grounded Routing for Residual Flow Skill Experts](items/W-MoE%20Predictive%20World-Model-Grounded%20Routing%20for%20Residual%20Flow%20Skill%20Experts.md) · 多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA
- [ELLSA-Bench: Towards Omnimodal Benchmarking of Closed-Loop Human-Scene-Robot Interaction](items/ELLSA-Bench%20Towards%20Omnimodal%20Benchmarking%20of%20Closed-Loop%20Human-Scene-Robot%20Inte.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- [EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation](items/EMBODY%20From%20Egocentric%20Human%20Demonstrations%20to%20Whole-Body%20Humanoid%20Loco-Manipula.md) · 智能体 Agent 机器人学习
- [RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation](items/RoboCodeVerse%20Scaling%20Sim-Verified%20Articulated%20Assets%20as%20Code%20for%20Robot%20Manipula.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [Code as DAgger: Teaching Robot Policies to Recover through Agentic Coding](items/Code%20as%20DAgger%20Teaching%20Robot%20Policies%20to%20Recover%20through%20Agentic%20Coding.md) · 智能体 Agent 机器人学习
- [From Hesitation to Decision: Guiding Robotic Actions through Introspective Attention Dynamics](items/From%20Hesitation%20to%20Decision%20Guiding%20Robotic%20Actions%20through%20Introspective%20Attent.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA
- [SURA: A Modular and Reconfigurable Architecture for Heterogeneous Surface and Underwater Robotic Systems](items/SURA%20A%20Modular%20and%20Reconfigurable%20Architecture%20for%20Heterogeneous%20Surface%20and%20Und.md) · 世界模型 具身智能评测与基准
- [KPE-AC: Kinetic Path Energy for Adaptive Chunking in Vision-Language-Action Models](items/KPE-AC%20Kinetic%20Path%20Energy%20for%20Adaptive%20Chunking%20in%20Vision-Language-Action%20Model.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：2550
- 入选条目：24
- 回填已见条目：0
- 最高分论文：Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World
- 最高分论文发布时间：2026-12-07T17:05:02Z
- 主要技术对象分类：多模态基础模型 17、具身智能评测与基准 16、视觉语言动作模型 VLA 16、世界模型 14、智能体 Agent 9、机器人学习 9、Sim2Real 3
- 信息源错误：1
- 自动恢复信息源：0

### 信息源错误

- Google DeepMind Blog: not well-formed (invalid token): line 1, column 0 (after 3 attempts)

</details>
