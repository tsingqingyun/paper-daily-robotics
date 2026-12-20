---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: mixed
created: 2026-12-20
---

# 2026-12-20 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天最值得追的问题是，机器人到底应该从数据里学什么，哪些信息可以在执行时重新测量，哪些经验能够跨任务复用？优先读 Native-RUA，弄清视觉推理怎样接上精确运动和失败恢复。接着读 GrimoDex，看换一双机械手后，哪些抓取经验还能沿用。如果更关心训练数据，读 EgoCraft，重点看它如何利用动作标签不可靠的人类视频，以及为什么更细的人手标注反而可能有害。
> **趋势**：前五篇的共同线索：几篇论文都在重新划分学习与执行的职责。Native-RUA 和 GrimoDex 把部分空间计算与接触判断交给运行时程序，EgoCraft 则在训练时区分每份数据究竟能可靠地教会模型什么。

- **规模**：1751 个候选 → 24 篇入选；回填 0 篇
- **主题**：具身智能评测与基准 17、世界模型 15、多模态基础模型 15、智能体 Agent 15、机器人学习 9、视觉语言动作模型 VLA 9、Sim2Real 2
- **源异常**：1
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [Native-RUA: Learning to Use Robots Beyond Action Policies](items/Native-RUA%20Learning%20to%20Use%20Robots%20Beyond%20Action%20Policies.md)

> Native-RUA 让视觉语言模型看着现场写一小段可执行的机器人程序，用相机几何算准物体位置，动作完成或出错后再决定下一步。这样，机器人既能连续做动作，也有机会发现自己抓空了、目标移位了。

- **能借鉴什么**：如果布局经常变化，但抓取方式基本稳定，可以把示范里的运动改写成相对物体的偏移。模型学习手该从哪里靠近，物体今天摆在哪里则留给现场测量。
- **值得读吗**：值得细读运行时设计和空间消融，尤其适合弄清多步操作中定位误差与决策失误怎样分别处理。

<details><summary>实验依据</summary>

仿真中，9B 模型在 RoboDojo 成功率为 51.3%，比最佳后训练 VLA 高 12.7 个百分点。仅用干净场景训练后，在 RoboTwin 2.0 随机场景达到 55.6%，比 π₀.₅ 高 9.6 个百分点。LIBERO 系列平均为 84.4% [S9](https://arxiv.org/html/2612.28879v1#S1.p8.1)。更能解释机制的是独立消融设置中，改用单视角平面投影后，平均成功率从 83.9% 降至 41.5% [S24](https://arxiv.org/html/2612.28879v1#S4.SS4.p1.1)[S32](https://arxiv.org/html/2612.28879v1#S4.SS4.SSS0.Px1.p1.1)。这支持精确空间测量在该设置中的作用。

</details>

### 2. [EgoCraft: A Recipe for Turning Human Experience into Robot Skills](items/EgoCraft%20A%20Recipe%20for%20Turning%20Human%20Experience%20into%20Robot%20Skills.md)

> EgoCraft 把人类第一视角视频拆成三种教材，分别教机器人手怎么动、画面接下来怎么变、东西在哪里。手腕轨迹不可靠的视频仍然能教后两项。

- **能借鉴什么**：处理来源混杂的示范时，可以逐项决定哪些标签值得信任。即使看不清手指，只要还能看清物体怎样移动，就可以保留视频来学习动作后果，避免让错误手势影响控制。
- **值得读吗**：值得精读数据处理和监督消融，尤其是如何决定一段视频可以参与哪些训练任务。

<details><summary>实验依据</summary>

仿真中，RoboCasa365 和 RoboCasa-GR1-Tabletop 的平均成功率分别为 58.56% 和 87.08% [S11](https://arxiv.org/html/2612.29351v1#S1.p6.1)。真机后训练覆盖 G02 上的 14 项任务，包括少样本、灵巧手和长流程操作，各组匹配训练步数和测试条件 [S34](https://arxiv.org/html/2612.29351v1#S6.p1.1) [S35](https://arxiv.org/html/2612.29351v1#S6.fig1.1) [S36](https://arxiv.org/html/2612.29351v1#S6.p3.1) [S37](https://arxiv.org/html/2612.29351v1#S6.p4.1) [S38](https://arxiv.org/html/2612.29351v1#S6.T3) [S39](https://arxiv.org/html/2612.29351v1#S6.T3.4)。作者提到与 π₀.₅ 比较 [S5](https://arxiv.org/html/2612.29351v1#S0.F1)，但节选未给出对应分数，无法判断领先幅度。一个明确的消融发现是，加入更细的人手表示反而降低了下游灵巧操作表现 [S43](https://arxiv.org/html/2612.29351v1#S8.p3.1)。

</details>

### 3. [SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation](items/SOFT-VLA%20Vision-Language-Action%20Policy%20for%20Proprioception-free%20Soft%20Robot%20Contro.md)

> SOFT-VLA 让气动软机械臂通过相机观察自己弯成什么样，再结合上一次发出的气压指令，决定接下来怎样充放气。它在仿真中完成了轨迹跟踪和按语言指令搬运物体。

- **能借鉴什么**：当内部状态难以测量时，可以先检查控制系统已经保存了哪些信息。把上一条执行指令与当前画面配对，可能帮助模型区分外形相似、运动趋势不同的状态，而且不需要额外安装传感器。
- **值得读吗**：值得读控制循环和实验协议，尤其要看清毫米级精度依赖怎样的目标输入，再判断能否迁移到真机。

<details><summary>实验依据</summary>

MuJoCo 中使用双模块 AM I-Support 软臂，三种策略使用相同示范和数据划分 [S28](https://arxiv.org/html/2612.28667v1#S4.p3.1)。在 6 种未见轨迹上，SOFT-VLA 的平均末端误差为 1.60±0.18 毫米，Diffusion Policy 为 2.80±0.28，RDT 为 6.46±1.03 毫米。连续学习 3 种物体后的抓放准确率分别为 83.3%、67.7%、50.0%。SOFT-VLA 两项任务每次训练分别耗时 12 和 23 分钟 [S31](https://arxiv.org/html/2612.28667v1#S4.SS1.p3.1) [S32](https://arxiv.org/html/2612.28667v1#S4.T1) [S33](https://arxiv.org/html/2612.28667v1#S4.T1.2)。这些结果支持它在该仿真设置下兼顾精度和训练效率。

</details>

### 4. [IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR](items/IMA-XR%20A%20Modular%20Architecture%20for%20Lifelong-Learning%20Motion%20Agents%20in%20XR.md)

> IMA-XR 讨论虚拟动作助手怎样一边实时互动，一边逐渐记住用户的动作习惯。它设想遇到陌生动作时先查相似示范，等交互结束后再把反复出现的动作训练成专门技能，完整系统尚未得到验证。

- **能借鉴什么**：实时交互系统可以把“现在能否借用一次示范”和“以后是否值得专门训练”分成两个决策。对偶尔出现的新动作先保留案例，有稳定重复需求时才投入训练和验证成本。
- **值得读吗**：适合选读系统接口和评测设计，用来规划原型实验，现阶段无法据此判断终身学习方案的实际收益。

<details><summary>实验依据</summary>

本文提供的是设计方案。此前工作在 Unity 中离线接入过 Motion-Agent，使用过包含 6 种普拉提动作的数据集，人形机器人执行测试使用的是录制示范 [S5](https://arxiv.org/html/2612.28180v1#S1.p5.1)。本文列出的手语、装配、工效学和康复均为设想场景 [S20](https://arxiv.org/html/2612.28180v1#S4.p1.1)。作者建议测量动作质量、接触合理性、实时性能和学习新技能所需的示范量等，但没有完整系统与基线的实测对比 [S30](https://arxiv.org/html/2612.28180v1#S5.SS4.p2.1) [S31](https://arxiv.org/html/2612.28180v1#S5.I1.i2) [S32](https://arxiv.org/html/2612.28180v1#S6.p2.1) [S33](https://arxiv.org/html/2612.28180v1#S6.p3.1) [S34](https://arxiv.org/html/2612.28180v1#S6.p4.1)。

</details>

### 5. [GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?](items/GrimoDex%20How%20Far%20Can%20Robot-Use%20Agents%20Reach%20in%20Cross-Embodiment%20Dexterous%20Manipu.md)

> GrimoDex 让编程智能体在仿真里反复试抓，结合机械手结构和触觉反馈修改程序，最后留下能独立运行的控制代码。换一双手时，很多检查接触的方法可以复用，具体用哪几根手指承重往往得重新试。

- **能借鉴什么**：跨机械手迁移时，值得优先复用判断动作是否成功的方法。例如利用手指关节偏移检测放置时的接触，可以做成通用停止条件。具体手指姿态则根据新手的结构和物体受力重新确定。[S21][S27]
- **值得读吗**：值得精读抓取程序的修改过程和失败案例，尤其是如何判断某条经验能跨机械手复用。

<details><summary>实验依据</summary>

Bench2Dex 仿真覆盖 26 项双臂任务和 12 种臂手组合，每项任务在 4 类环境条件下各测 50 回合 [S24](https://arxiv.org/html/2612.28344v1#S4.SS1.p1.1)。GrimoDex 平均成功率为 80.3%，TouchWAM-preview 为 69.3%，PyRUA-Dex 为 60.6% [S18](https://arxiv.org/html/2612.28344v1#S3.T1.10.1)。分任务差异很大，盛汤达到 96.5%，最佳基线为 33.5%，平衡酒杯却只有 31.5%，最佳基线为 77.0% [S25](https://arxiv.org/html/2612.28344v1#S4.SS3.p1.1)。整体领先并不意味着每种接触操作都更可靠。

</details>

## 扫读 7 篇

- [Act, Observe, Evolve: Dynamics-Grounded Real2Sim2Real for Adaptive Deformable Manipulation](items/Act%2C%20Observe%2C%20Evolve%20Dynamics-Grounded%20Real2Sim2Real%20for%20Adaptive%20Deformable%20Man.md) — AOE 让机器人把真实操作中遇到的困难带回模拟器，反复尝试不同动作，同时根据真实物体的反应修正模拟器。巧妙之处在于，策略还能反过来告诉建模过程，哪些物理误差最值得修。
- [PhyState: From RGB to Physics-Grounded 4D Latent World Models](items/PhyState%20From%20RGB%20to%20Physics-Grounded%204D%20Latent%20World%20Models.md) — PhyState 从普通彩色图像预测物体未来的三维位置、速度和碰撞。它先把画面压缩成适合推演运动的内部表示，再让这个表示向未来演化，省去逐帧生成画面的过程。
- [ATHENA: A Task-agnostic Harness for Embodied Navigation Agents](items/ATHENA%20A%20Task-agnostic%20Harness%20for%20Embodied%20Navigation%20Agents.md) — ATHENA 给视觉语言模型提供感知和移动两类工具，让模型自己决定什么时候仔细看、什么时候调用移动工具、什么时候直接走一步。这样，同一套控制方式就能处理听指令导航、找物品和按照片找地点等任务。
- [Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction](items/Pelican-Sim%202.0%20A%20Unified%20World%20Model%20Simulator%20for%20Open-World%20Embodied%20Interact.md) — Pelican-Sim 2.0 预测机器人移动和操作物体之后，眼前的场景会怎么变化。它把整体移动和局部操作分别表示成可组合的视频，再从历史画面中找回相关场景，帮助模型记住离开视野的物体。
- [Flow Policy Optimization with Steerable Editing](items/Flow%20Policy%20Optimization%20with%20Steerable%20Editing.md) — SFEdit 让机器人保留那些当前得分不高、稍微修正就能变好的候选动作。它用修正后的收益扣除改动成本，同时决定哪些动作值得经常生成，以及生成后该往哪里改。
- [Graph2Act-VLA: Enhancing Long-Horizon Manipulation with Object-Centric Graph Representations of Stage Goals](items/Graph2Act-VLA%20Enhancing%20Long-Horizon%20Manipulation%20with%20Object-Centric%20Graph%20Repr.md) — Graph2Act-VLA 让机器人先想清楚这一阶段结束时，各个物体应该在哪里、彼此怎么摆，再预测几处三维途经点，最后生成具体动作。这样既能给长任务提供明确的空间目标，又不用预测整张未来画面。
- [Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning](items/Spike-guided%20Distillation%20Enables%20Energy-Efficient%20Multimodal%20Reasoning.md) — SpikeVLM 让一个靠离散脉冲传递信息的小模型，学习大型视觉语言模型怎样理解图像和文字。关键是把一段时间里的脉冲汇总起来，再与教师模型的语义表示对齐。

## 其余存档 12 篇

- [WAMology: What Matters in World Action Modeling](items/WAMology%20What%20Matters%20in%20World%20Action%20Modeling.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [Metamorphysics: A GPU Physics Engine for Real2Sim2Real Robotics](items/Metamorphysics%20A%20GPU%20Physics%20Engine%20for%20Real2Sim2Real%20Robotics.md) · 世界模型 Sim2Real 具身智能评测与基准
- [Some Robots Downstairs: Do robots have a place in Sterile Processing?](items/Some%20Robots%20Downstairs%20Do%20robots%20have%20a%20place%20in%20Sterile%20Processing.md) · 智能体 Agent 具身智能评测与基准
- [DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising](items/DirectAct%20Action%20Experts%20Can%20Just%20Predict%20the%20Action%20Chunk%20without%20Denoising.md) · 多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [ForceLab: A Benchmark for Exploring Force Integration in Contact-Rich Manipulation](items/ForceLab%20A%20Benchmark%20for%20Exploring%20Force%20Integration%20in%20Contact-Rich%20Manipulatio.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](items/SwiftWAM%20Rolling%20Multi-Horizon%20Latent%20World-Action%20Models%20from%20Scratch%20for%20Real-.md) · 多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA
- [MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models](items/MA-BPTT%20Scaling%20Multi-Agent%20Reinforcement%20Learning%20with%20Differentiable%20World%20Mod.md) · 智能体 Agent 世界模型 机器人学习
- [DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network](items/DualWM%20Feature-Space%20Planning%20and%20Video%20Generation%20from%20a%20Single%20Diffusion%20Netwo.md) · 多模态基础模型 智能体 Agent 世界模型 具身智能评测与基准
- [CrossViewReasoner: Spatial Reasoning for Active Perception](items/CrossViewReasoner%20Spatial%20Reasoning%20for%20Active%20Perception.md) · 多模态基础模型 智能体 Agent 世界模型 具身智能评测与基准
- [Steer, Refine, and Select: Adapting Generative Policies for Robot Manipulation via Online RL](items/Steer%2C%20Refine%2C%20and%20Select%20Adapting%20Generative%20Policies%20for%20Robot%20Manipulation%20vi.md) · 世界模型 机器人学习 具身智能评测与基准
- [MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning](items/MEO-WM%20Multi-view%20Efficiency-Oriented%20World%20Model%20for%20Better%20Zero-Shot%20Robotic%20P.md) · 智能体 Agent 世界模型 具身智能评测与基准
- [RoboForcing: Streaming Action-Conditioned World Models across Embodiments](items/RoboForcing%20Streaming%20Action-Conditioned%20World%20Models%20across%20Embodiments.md) · 智能体 Agent 世界模型 具身智能评测与基准

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：1751
- 入选条目：24
- 回填已见条目：0
- 最高分论文：Native-RUA: Learning to Use Robots Beyond Action Policies
- 最高分论文发布时间：2026-12-17T15:07:48Z
- 主要技术对象分类：具身智能评测与基准 17、世界模型 15、多模态基础模型 15、智能体 Agent 15、机器人学习 9、视觉语言动作模型 VLA 9、Sim2Real 2
- 信息源错误：1
- 自动恢复信息源：0

### 信息源错误

- Google DeepMind Blog: not well-formed (invalid token): line 1, column 0 (after 3 attempts)

</details>
