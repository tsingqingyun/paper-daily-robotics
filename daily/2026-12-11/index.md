---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: abstract
created: 2026-12-11
---

# 2026-12-11 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先看一个问题：机器人遇到目标移位、动作失败或新接触任务时，应该改低层动作的表达、让高层复核，还是直接复用已有动作？先读 GeoAct，弄清目标位置怎样直接进入控制计算。再读 RoboVerify，看同一个便宜模型能否用几何证据从多个补救动作里挑出可用的一个。若更关心灵巧手如何处理新任务，读 DaP，重点看不同演示里的接触动作怎样接起来。
> **趋势**：前五篇的共同线索：几篇工作都在把原本交给模型隐式处理的判断变成可单独检查的环节，例如用相机几何解码动作、用几何证据筛选补救动作、用预测偏差触发重新规划。FairACT 则把评测推进到动作端，直接记录机器人实际选了什么。

- **规模**：3753 个候选 → 24 篇入选；回填 0 篇
- **主题**：多模态基础模型 20、视觉语言动作模型 VLA 18、具身智能评测与基准 16、智能体 Agent 12、世界模型 10、机器人学习 6、Sim2Real 1
- **源异常**：3
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [RoboVerify: A Self-Verification Framework for Agentic Robotics](items/RoboVerify%20A%20Self-Verification%20Framework%20for%20Agentic%20Robotics.md)

> 机器人抓取失败后，RoboVerify 让同一个便宜模型先给出几个补救动作，再用代码算出的几何证据从中选一个。这样能利用模型偶尔给出的正确动作，降低只问一次带来的波动。

- **能借鉴什么**：如果同一失败场景多试几次就常能得到可行方案，优先值得解决的是怎么认出好方案。这个思路尤其适用于候选动作能用场景几何检验、且多次便宜调用的总成本仍可接受的任务。
- **值得读吗**：值得读到验证流程和等预算对照，因为能否筛出好动作决定了多次采样是否划算。

<details><summary>实验依据</summary>

据摘要，TakeOver-520 收集了 RoboDojo、RoboCasa 和 PolaRiS 三套仿真环境中 520 个实际发生的 pi0.5 失败案例。按恢复成功率衡量，RoboVerify 弥合了 DeepSeek-V4.1-Flash 与 GPT-6 Astra 之间 83% 的差距，成本为后者的约 1/7.4 至 1/10.3。真机完整任务成功率从 20.8% 升至 75.0%，摘要称接近强模型，但未给出其真机数值或任务分项。

</details>

### 2. [GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models](items/GeoAct%20Explicit%20Geometric%20Action%20Decoding%20for%20Vision-Language-Action%20Models.md)

> GeoAct 让机器人围绕当前目标的位置生成动作。模型预测沿目标相对方向走多少，相机几何负责把这些量转换成三维控制指令。

- **能借鉴什么**：当指令能较明确地指向某个物体，且目标定位和相机标定可靠时，可以把视角和坐标转换交给几何计算，让模型学习任务所需的运动幅度。这样即使演示里很少见到某个布局，解码仍能利用观测到的新位置。
- **值得读吗**：值得读到动作解码和扰动测试，看清几何负责了哪部分，以及目标位置是在什么时刻更新的。

<details><summary>实验依据</summary>

摘要称作者在多个仿真基准和真机任务上测试了 GeoAct，报告它在物体布局变化和机器人初始状态受扰时表现更好，并称模型仍然轻量。摘要没有给出基准名称、真机任务、对比模型、指标数值或模型规模，因此当前只能确认作者报告的改善方向。

</details>

### 3. [FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models](items/FairACT%20Evaluating%20Demographic%20Fairness%20in%20Vision-Language-Action%20Models.md)

> FairACT 用机器人的动作评估人口群体公平性，把机器人在仿真里做出的选择当作答案。它也让对应的视觉语言骨干看仿真画面作答，比较两类输出中的群体关联。

- **能借鉴什么**：如果机器人通过行动表达选择，评测就要读到行动结果。如果希望弄清机器人适配前后群体关联如何变化，可以保留同一问题和场景的两种输出，再检查它们在哪些条件下产生分歧。
- **值得读吗**：值得读到场景构造和动作判分规则，因为两者决定测到的是群体关联，还是场景与控制难度造成的偏差。

<details><summary>实验依据</summary>

据摘要，评测用 200 道属性问题覆盖 7 个主题类别。VLM 根据仿真画面预测答案，VLA 则在环境中执行，最终动作被解读为答案。作者报告所测先进 VLA 及其对应 VLM 骨干都存在较大人口群体差异。摘要没有交代模型名单、差异指标的算法、具体数值或不确定性，也未给出两类模型差异的方向是否一致。

</details>

### 4. [Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations](items/Hy-Embodied-Apexio-1.0%20Always-On%20Perceptual%20Embodied%20X-agent%20for%20Interactive%20Ope.md)

> Hy-Embodied-Apexio-1.0 让机器人持续感知、控制和预测，把复杂规划留到子目标完成或实际情况偏离预测时。控制循环直接读取已缓存的目标，因此每一步都能继续运行。

- **能借鉴什么**：持续运行的机器人可以把两种时钟分开设计。低层按控制所需频率持续运行，高层调用频率由环境变化和任务进度决定。这个做法适合动作时延敏感、同时又有较长等待阶段的任务。
- **值得读吗**：值得读到唤醒规则和连续运行对照，因为它们决定了省下的高层调用是否会拖慢关键事件的响应。

<details><summary>实验依据</summary>

据摘要，连续真机运行中，系统与定时轮询同为 95% 成功率，Sys2 输入词元速率降低 74%。测试中所有场景事件均被检测到，空场景待机唤醒率为 5%。不同规模的动作延迟为 7.8–28.1 毫秒，快于所比较的 VLA 和 WAM。RoboTwin 2.0 仿真中，旗舰模型在 Sys2 指导下平均成功率为 79.4%，Clean-to-Random 为 71.3%。另一项真机操作对比为 83.3% 对 pi0.5 的 66.7%。

</details>

### 5. [Dataset as Policy: Generalizing Dexterity through Agentic Composition](items/Dataset%20as%20Policy%20Generalizing%20Dexterity%20through%20Agentic%20Composition.md)

> Dataset as Policy（DaP）把灵巧手演示切成可以重组的接触动作，由代码智能体按新指令挑选并拼接。执行时用立体视觉和指尖触觉把旧动作适配到新物体，演示未覆盖的部分由智能体补写。

- **能借鉴什么**：任务整体没在演示中出现，也可以先检查它需要的抓、转、松等接触动作是否已经出现过。如果片段能可靠衔接和适配，已有数据就能在执行时直接派上用场，组合成功的轨迹还可以积累为下一轮训练数据。
- **值得读吗**：值得读到接触片段的连接和适配细节，能复用多少演示取决于这两步在真机上有多稳定。

<details><summary>实验依据</summary>

据摘要，片段来自公开的 300 小时遥操作数据，使用两只各有 22 个自由度的触觉手。真机测试包括拧开三种未见瓶子的盖子、在闪烁彩光下取放，以及完成数据中未出现的八阶段任务。汇总成功率为 80%，无接触片段的代码智能体为 18%，在同一数据集上微调的 VLA 为 0%。摘要还报告，用验证过的轨迹教会 VLA 一项新任务后，VLA 执行更快，未给出速度差。

</details>

## 扫读 7 篇

- [Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model](items/Gaia-VLA%20A%20Geometric%20Spatial-Adaptive%20Vision-Language-Action%20Model.md) — Gaia-VLA 想让机器人换了相机视角、物体也换了姿态时，仍知道手该往哪走。它先把外部画面里的区域几何换算到以夹爪为参照的坐标系，再用任务语义引导模型挑出对当前动作有用的信息。
- [Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners](items/Loss%20Goes%20Down%2C%20the%20Robot%20Picks%20the%20Wrong%20Bowl%20Embodied%20Priors%20Make%20Coding%20Agent.md) — PACE 让能改训练代码的智能体先看机器人在哪一步做错，再决定怎么训练。它用分阶段观察、反事实探测和配对验证，查出训练损失下降时仍可能发生的技能遗忘和选错目标。
- [Agentic Progress Estimation for Robotic Tasks](items/Agentic%20Progress%20Estimation%20for%20Robotic%20Tasks.md) — APE 通过检查夹爪、物体和接触是否发生了预期变化，判断机器人把任务做到哪一步。遇到失败时，它还给出失败时刻、失败类型和可恢复的切入点。
- [ContactFlow: A video action conditioning that transfers across embodiments](items/ContactFlow%20A%20video%20action%20conditioning%20that%20transfers%20across%20embodiments.md) — ContactFlow 用随时间移动的三维接触点告诉视频世界模型接下来会发生什么操作。人手和机器人只要能用相同方式作用于物体，就可以用同一种输入描述这段动作。
- [PRESAGE: Predictive RErouting for Safe Action GEneration](items/PRESAGE%20Predictive%20RErouting%20for%20Safe%20Action%20GEneration.md) — PRESAGE 给冻结的动作策略加一层避碰机制，根据障碍物的预测运动改走轨迹。它保护整条机械臂和手里拿着的物体，可以在动作生成时引导，也可以在执行时修正。
- [RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring](items/RobotArena%24%20infty%24%20360%20Open-World%20Robot%20Evaluation%20with%20Simulation-Native%20Agenti.md) — RobotArena∞ 360 用一张真实操作场景照片构建可交互的三维仿真，再让编码智能体把任务描述写成读取物理状态的评分程序。机器人做完后，程序能判断它是否成功，也能指出它做到哪一步。
- [Contact-Centric Intelligence for Physical AI: Action-Dependent Perception, Embodied Learning, and Predictive Robotic Manipulation](items/Contact-Centric%20Intelligence%20for%20Physical%20AI%20Action-Dependent%20Perception%2C%20Embodi.md) — 《Contact-Centric Intelligence for Physical AI》梳理机器人该怎样主动接触物体，再用触觉读数决定接下来的动作。综述把每次接触当作一次获取证据的机会，强调读数要结合当时的动作、传感器和机器人机构来解释。

## 其余存档 12 篇

- [CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs](items/CaP-Safe%20Benchmarking%20Adversarial%20Robustness%20of%20Agent-Generated%20Robot%20Programs.md) · 智能体 Agent 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- [EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation](items/EdgeWAM%20An%20Efficient%20One-Step%20World%20Action%20Model%20for%20Low-Cost%20Edge%20Device%20Manipu.md) · 多模态基础模型 视觉语言动作模型 VLA
- [vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics](items/vla-hip%20Real-Time%20Vision-Language-Action%20Inference%20on%20an%20AMD%20APU%20with%20HIP%20Kernel.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation](items/Hybrid%20Episodic-Recurrent%20Memory-Augmented%20Vision-Language-Action%20Models%20for%20Lon.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- [RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies](items/RoboMemo%20Semantic-Guided%20Online%20Memory%20for%20Long-Horizon%20Vision-Language-Action%20P.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA
- [EXSM: A Compiled Physical Self-Model Framework for Embodied Foundation Models](items/EXSM%20A%20Compiled%20Physical%20Self-Model%20Framework%20for%20Embodied%20Foundation%20Models.md) · 多模态基础模型 视觉语言动作模型 VLA
- [FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation](items/FlashVLA%20Wiener-Gated%20Asynchronous%20Event-VLA%20for%20High-Speed%2C%20Extreme%20Low-Light%2C.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models](items/A%20Benchmark%20for%20Zero-Shot%20Temporal%20Action%20Detection%20with%20Multimodal%20Large%20Langua.md) · 多模态基础模型 机器人学习 具身智能评测与基准
- [Steer-S1: Scaling World-Action Models via Steerability Pretraining](items/Steer-S1%20Scaling%20World-Action%20Models%20via%20Steerability%20Pretraining.md) · 多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习
- [World-to-Wrist: Task-Conditioned Future Wrist Modeling for Fine-Grained Robot Manipulation](items/World-to-Wrist%20Task-Conditioned%20Future%20Wrist%20Modeling%20for%20Fine-Grained%20Robot%20Man.md) · 多模态基础模型 视觉语言动作模型 VLA
- [Fast-RUA: Post-Training a Real-Time Robot-Use Agent](items/Fast-RUA%20Post-Training%20a%20Real-Time%20Robot-Use%20Agent.md) · 多模态基础模型 智能体 Agent 机器人学习 具身智能评测与基准
- [WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction](items/WorldScape%203.0%20Reality-Grounded%20Agentic%20World%20Models%20for%20Open-Ended%20Interaction.md) · 多模态基础模型 智能体 Agent 世界模型

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：3753
- 入选条目：24
- 回填已见条目：0
- 最高分论文：RoboVerify: A Self-Verification Framework for Agentic Robotics
- 最高分论文发布时间：Thu, 10 Dec 2026 00:00:00 -0500
- 主要技术对象分类：多模态基础模型 20、视觉语言动作模型 VLA 18、具身智能评测与基准 16、智能体 Agent 12、世界模型 10、机器人学习 6、Sim2Real 1
- 信息源错误：2
- 自动恢复信息源：1

### 自动恢复信息源

- arXiv Daily - Frontier Embodied AI Robotics Papers: primary failed: The read operation timed out (after 1 attempts); recovered via 4/4 configured fallback feeds

### 信息源错误

- Google DeepMind Blog: not well-formed (invalid token): line 1, column 0 (after 3 attempts)
- Microsoft Research Blog: <urlopen error EOF occurred in violation of protocol (_ssl.c:1129)> (after 3 attempts)

</details>
