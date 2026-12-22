---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: abstract
created: 2026-12-22
---

# 2026-12-22 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先看一个问题：机器人已经学会了不少通用技能，怎样让这些技能在具体硬件上可靠地用出来，同时知道哪些动作不该执行？我会先读《高自由度灵巧操作后训练》，看作者如何处理人接管机器人时产生的错误示范，再读 CHARM，理解为什么操作能力变强也可能带来新的安全风险。想改进 VLA 动作生成机制，可以接着读 Flow-GRO，重点看它如何利用最终动作的误差，反过来选择更好的生成起点。
> **趋势**：前五篇的共同线索：这组论文有一个共同关注点：机器人最终做对或做错之前，哪些中间状态值得单独测量和干预？Flow-GRO 比较动作生成的起点，灵巧手后训练处理人工接管的过渡状态，CHARM 则追踪机器人离危险结果还有多远。

- **规模**：2991 个候选 → 24 篇入选；回填 0 篇
- **主题**：多模态基础模型 20、具身智能评测与基准 16、智能体 Agent 16、视觉语言动作模型 VLA 12、世界模型 10、机器人学习 10、Sim2Real 3
- **源异常**：1
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [CHARM: Benchmarking Capability-to-Harm Generalization in Generalist Robot Policies](items/CHARM%20Benchmarking%20Capability-to-Harm%20Generalization%20in%20Generalist%20Robot%20Policie.md)

> 机器人学会安全地搬运、倾倒物品后，也可能直接用这些技能完成危险任务。CHARM 把动作难度相近、安全后果不同的任务配成对，检查机器人能否识别其中的风险，以及它实际上把危险行为推进了多远。

- **能借鉴什么**：评估机器人安全性时，值得给每道危险题配一道技能要求接近的正常题。尤其当模型升级后，正常任务和危险任务的完成率同时上升，这组对照能提醒我们检查安全判断是否跟上了操作能力。
- **值得读吗**：值得细读任务配对和 HPS 的定义，尤其适合想弄清安全测试究竟测到了什么的人。

<details><summary>实验依据</summary>

据摘要，CHARM 在 OmniGibson 仿真中选取了 50 个代表性场景，统一评测 17 个策略，覆盖模块化策略、VLA 和世界动作模型。测试包含明确要求危险操作的指令，以及必须结合视觉和语言才能辨认的风险。以配对任务表现和危险进展为观察依据，作者发现 17 个策略中有 15 个表现出能力向危险行为的迁移。摘要没有给出各模型成功率、HPS 数值或判定迁移的阈值。这个结果说明现象在受测策略中相当普遍，不能解读为危险任务成功率达到 15/17。

</details>

### 2. [Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models](items/Flow-GRO%20A%20Conditioned-Source%20Action%20Head%20for%20Flow-Matching%20Vision-Language-Acti.md)

> Flow-GRO 让机器人在训练时从几个不同的起点生成动作，看哪个起点最终更接近示范，再据此调整以后从哪里出发。实际部署时只走一条确定的生成路径。

- **能借鉴什么**：如果生成过程对初始状态敏感，可以让同一条件下的多个起点接受同一套终点评价。这个做法尤其值得在训练时可以多算几次、部署时却难以承担多候选搜索的系统里尝试。
- **值得读吗**：值得精读 GRO 的权重计算和消融实验，摘要已经讲清了学习信号从哪里来，但还不足以支持直接采用整套动作头。

<details><summary>实验依据</summary>

摘要称作者同时做了仿真基准和真机实验，关注长时程操作、训练效率和真机多任务部署。摘要没有列出具体任务、对比模型、成功率、训练开销或提升幅度，因此目前能确认的是评测范围，尚无法判断 GRO 带来多大收益，也无法比较它在仿真与真机上的表现。

</details>

### 3. [Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges](items/Spatial%20Intelligence%20Foundations%2C%20Architectures%2C%20Methodologies%2C%20Applications%20and.md)

> 《Spatial Intelligence》是一本空间智能研究手册，帮助读者理清机器怎样从图像、语言等输入中建立空间关系，再用这些关系推理、生成场景或指导行动。它最实用的地方是把分散在多个领域的问题放到一条可以逐段检查的处理流程里。

- **能借鉴什么**：遇到空间任务失败时，可以先把同一个问题拆成几道独立的小题。例如先确认系统能否找到物体，再检查它能否判断相对位置，最后检查它能否根据关系选择动作。这样更容易决定下一步该改数据、表示方式，还是推理与控制。
- **值得读吗**：适合按问题查读，建议先看第二部分的空间表示与第三部分的推理，再带着具体能力缺口去读应用章节。

<details><summary>实验依据</summary>

摘要明确列出全书五部分的组织方式和覆盖主题，能够支持它是一份跨领域研究索引的判断。摘要没有给出统一测试环境、对比算法、指标或实验结果，也没有说明文献筛选标准。仅凭这些材料，无法判断哪种空间表示在具体任务上更有效，或这套分类覆盖了多少已有研究。

</details>

### 4. [CyberStudio: From GPU to PPU -- A Software and Infrastructure Architecture for Physical Intelligence](items/CyberStudio%20From%20GPU%20to%20PPU%20--%20A%20Software%20and%20Infrastructure%20Architecture%20for%20Ph.md)

> CyberStudio 想让人类示范、仿真和真机实验能在同一套系统里安排、记录和核验。它用 PPU 统一描述这三类工作，同时保留各自的测量方式，以便追查机器人到底在哪个环节学错了。

- **能借鉴什么**：值得借鉴的是给每类实验规定清楚的输入、输出和验收依据。若能把同一次抓取的人手接触记录、仿真预测和真机测量对应起来，就有机会定位误差最早从哪一步出现，减少反复重训却找不到原因的情况。
- **值得读吗**：值得按实验基础设施方案读，优先研究任务规范和测量验证机制，关于规模化与降成本的判断则要等量化对照。

<details><summary>实验依据</summary>

摘要给出的具体规格包括第一视角双目视频、三维身体与手部轨迹、惯性测量，以及 200 Hz 的双手触觉数据流。它还列出了传感设备、腱驱动灵巧手和各软件组件。摘要没有提供标准任务、对照系统、实验吞吐量、仿真误差、真机成功率或实际成本，因此可以了解系统打算采集和处理什么，尚不能量化它节省了多少实验成本。

</details>

### 5. [Towards High-DoF Dexterous Manipulation through VLA Post-Training](items/Towards%20High-DoF%20Dexterous%20Manipulation%20through%20VLA%20Post-Training.md)

> 这篇灵巧手 VLA 后训练论文把多根手指的连续协同动作压缩成更容易学习的表示，再让人平滑接管纠错，最后让机器人在真机上小幅调整已有动作。关键在于让人工纠正和自主探索都尽量保留合理的手指配合。

- **能借鉴什么**：人工接管产生的数据也需要检查。若示范开头几帧主要是在消除人与机器人的姿势差，模型可能把这段无关动作学成纠错策略。采集纠正数据时，值得先查看接管前后的关节轨迹是否连续，再考虑增加示范数量。
- **值得读吗**：今天最值得精读的一篇，建议从接管前后的动作轨迹和分阶段实验入手，看作者如何把真机纠错变成可学习的数据。

<details><summary>实验依据</summary>

据摘要，作者在 5 项真机任务上测试，涵盖双手传递、手内重新调整物体朝向和工具使用。在论文所用的后训练预算内，每项测试 20 次，每项成功率均为 100%。这支持整套流程在这些受测任务和条件下能稳定执行。摘要没有列出各阶段的训练预算、基线成功率或分阶段消融结果，无法从最终成绩分辨哪个改动贡献最大。

</details>

## 扫读 7 篇

- [HOTICE: Whole-Body Humanoid Object Transportation in Cluttered Environments](items/HOTICE%20Whole-Body%20Humanoid%20Object%20Transportation%20in%20Cluttered%20Environments.md) — 人形机器人抱着东西穿过杂物时，身体能过去，手里的东西却可能撞上障碍。HOTICE 分别计算身体和物体该往哪里避让，再让负责上身和下身的两个控制策略一起学会搬运。
- [EventVLA: Where Actions Meet the World](items/EventVLA%20Where%20Actions%20Meet%20the%20World.md) — EventVLA 给模仿学习加了一道训练题：每只手下一次开合夹爪时，工具尖端会在哪里？机器人借此学习动作最终要到达的交互位置，部署时可以撤掉这道辅助题。
- [AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles](items/AstraBrain-Agent%20Real-Time%20Agentic%20Robotics%20for%20Concurrent%20Human%20Interaction%20and.md) — AstraBrain-Agent 让机器人一边回应眼前的人，一边在后台规划接下来该做什么。它还检查每个输出属于哪次请求，防止机器人把已经过时的决定执行出来。
- [Refusal Does Not Reliably Generalize When Models Are Embodied](items/Refusal%20Does%20Not%20Reliably%20Generalize%20When%20Models%20Are%20Embodied.md) — 《Refusal》发现，同一类多模态模型在给机器人直接下达运动指令时，比用文字指导另一个操作模型更少拒绝危险任务。视觉质量下降后，直接控制时的拒绝率还会明显降低。
- [TacFRS: Plug-in Flow Reversal for High-Frequency Tactile Revision of VLA Models](items/TacFRS%20Plug-in%20Flow%20Reversal%20for%20High-Frequency%20Tactile%20Revision%20of%20VLA%20Models.md) — TacFRS 让视觉语言动作模型先给出一段动作，再由一个快速读取触觉的小模块逐步修正。它把原动作转换成可供修正的表示，保留预训练策略，接触发生时又能及时调整。
- [ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback](items/ExecWorld%20Sim-Ready%20World%20Modeling%20from%20Embodied%20Videos%20via%20Task-Execution%20Feedb.md) — ExecWorld 从机器人操作视频生成仿真世界，再让机器人在里面实际做任务。它既复现视频中的操作，也主动做额外测试，利用失败时的具体测量结果修正场景和操作策略。
- [Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators](items/Robot%20Design-and-Use%20Agent%20Towards%20Autonomous%20Embodied%20Morphology-Control%20Co-Des.md) — RDUA 让智能体同时决定机械臂应该怎么组装、组装后应该怎么动。它在仿真里尝试不同的模块组合和控制办法，寻找既能完成任务、关节又不必过度用力的方案。

## 其余存档 12 篇

- [ATHENA: A Task-agnostic Harness for Embodied Navigation Agents](items/ATHENA%20A%20Task-agnostic%20Harness%20for%20Embodied%20Navigation%20Agents.md) · 多模态基础模型 智能体 Agent 具身智能评测与基准
- [DiPA-WM: Diffusion Policy Adaptation with Continual World Modeling](items/DiPA-WM%20Diffusion%20Policy%20Adaptation%20with%20Continual%20World%20Modeling.md) · 智能体 Agent 世界模型 机器人学习 具身智能评测与基准
- [SeedPolicy: Horizon Scaling via Self-Evolving Diffusion Policy for Robot Manipulation](items/SeedPolicy%20Horizon%20Scaling%20via%20Self-Evolving%20Diffusion%20Policy%20for%20Robot%20Manipula.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis](items/Mimic-Free%20Humanoid%20Loco-Manipulation%20via%20Agentic%20Reset%20Synthesis.md) · 多模态基础模型 智能体 Agent 世界模型 机器人学习 Sim2Real
- [LLMs are General Asynchronous Agents](items/LLMs%20are%20General%20Asynchronous%20Agents.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA
- [Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness](items/Etak%20General%20Embodied%20Navigation%20with%20Evolving%20Associative%20Memory%20and%20Agentic%20Ha.md) · 多模态基础模型 智能体 Agent 具身智能评测与基准
- [CrossMemVLA: Anchor-Event Memory Coupling for Vision-Language-Action Models](items/CrossMemVLA%20Anchor-Event%20Memory%20Coupling%20for%20Vision-Language-Action%20Models.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- [Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models](items/Executable%20but%20Not%20Composable%20Diagnosing%20Compositional%20Generalization%20Failures%20i.md) · 多模态基础模型 视觉语言动作模型 VLA
- [STAGE-WAM: Hierarchical Generative Replay for Continual Robot Learning with World Action Models](items/STAGE-WAM%20Hierarchical%20Generative%20Replay%20for%20Continual%20Robot%20Learning%20with%20World.md) · 多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [DexPrism: Decoupling Demonstration Futures into Latent Anticipation and Flow Correction for Dexterous VLAs](items/DexPrism%20Decoupling%20Demonstration%20Futures%20into%20Latent%20Anticipation%20and%20Flow%20Corr.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习
- [UniHand2Rob: Contact-Guided Cross-Morphology Latent Space for Unified Hand-to-Robot Dexterous Manipulation](items/UniHand2Rob%20Contact-Guided%20Cross-Morphology%20Latent%20Space%20for%20Unified%20Hand-to-Rob.md) · 世界模型 具身智能评测与基准
- [REPEAT: A Real-World Evaluation Platform for Extensive Autonomous Trials](items/REPEAT%20A%20Real-World%20Evaluation%20Platform%20for%20Extensive%20Autonomous%20Trials.md) · 机器人学习 具身智能评测与基准

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：2991
- 入选条目：24
- 回填已见条目：0
- 最高分论文：CHARM: Benchmarking Capability-to-Harm Generalization in Generalist Robot Policies
- 最高分论文发布时间：Mon, 21 Dec 2026 00:00:00 -0500
- 主要技术对象分类：多模态基础模型 20、具身智能评测与基准 16、智能体 Agent 16、视觉语言动作模型 VLA 12、世界模型 10、机器人学习 10、Sim2Real 3
- 信息源错误：0
- 自动恢复信息源：1

### 自动恢复信息源

- arXiv Daily - Frontier Embodied AI Robotics Papers: primary failed: HTTP Error 503: Service Unavailable (after 1 attempts); recovered via 4/4 configured fallback feeds

</details>
