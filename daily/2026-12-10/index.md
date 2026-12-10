---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: mixed
created: 2026-12-10
---

# 2026-12-10 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先追问一个问题：怎样判断机器人该继续当前动作、换个动作，还是把这次失败变成训练数据？先读 VAGA，看怎样从视频找到阶段切换，再用标注训练高层策略。接着读 CoEvoDAgger，看怎样把失败附近的一小段纠正变成可学的数据，同时检查旧技能有没有掉。最后读 PreFlight，把同一冻结策略的配对结果和事后重采样诊断对照起来，弄清运行时能改什么、该何时改。
> **趋势**：前五篇的共同线索：这些工作开始把误差定位到可单独检查的环节，例如子任务切换的时刻、候选动作的后果、仿真参数的联合偏差，以及空间纠正持续的时间。相应的评测也把时间对齐、纠错成功和整局任务完成分开，便于判断收益实际出在哪一步。

- **规模**：2555 个候选 → 24 篇入选；回填 0 篇
- **主题**：多模态基础模型 22、视觉语言动作模型 VLA 20、具身智能评测与基准 18、世界模型 15、智能体 Agent 13、机器人学习 5、Sim2Real 3
- **源异常**：1
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](items/VAGA%20Towards%20Scalable%20Subtask%20Supervision%20for%20Robot%20Foundation%20Models.md)

> VAGA 给只有整段指令的机器人视频补上带起止时间的子任务。它先找手臂、夹爪等部位运动方式改变的时刻，再让视觉语言模型根据这些时刻附近的画面，把多个动作事件合成一句可执行的指令。

- **能借鉴什么**：给长视频做步骤监督时，可以先问“哪些瞬间能证明任务进了一步”，再决定给模型看哪些画面。当接触、松手等证据短暂且可见时，这比单纯增加均匀采样帧更有针对性。
- **值得读吗**：值得读到事件聚合和标注评测，重点看短暂的物理事件怎样变成训练可用的时间边界。

<details><summary>实验依据</summary>

VAGA-Bench 包含来自 13 个数据集的 150 条人工标注演示。对比直接 VLM 标注、Refiner、RoboAtom-Anno 和 Flora，VAGA 四项时间指标均领先，F1@0.5 为 65.57%，mIoU 为 64.51%。在 RoboTwin 的 500 局仿真里，高低层联合系统成功率为 39.0%，对比整段指令 35.4%、Refiner 37.0%、RoboAtom 35.6%。作者还报告世界模型的子任务终态预测成功率更高，节选未给具体分数。[S5](https://arxiv.org/html/2612.13611v1#S1.p4.1)[S11](https://arxiv.org/html/2612.13611v1#S3.SS4.p1.1) [S12](https://arxiv.org/html/2612.13611v1#S3.SS4.p2.1) [S13](https://arxiv.org/html/2612.13611v1#S3.T1) [S14](https://arxiv.org/html/2612.13611v1#S3.T1.5)[S20](https://arxiv.org/html/2612.13611v1#S4.SS1.p4.1) [S21](https://arxiv.org/html/2612.13611v1#S4.T2) [S22](https://arxiv.org/html/2612.13611v1#S4.T2.5)

</details>

### 2. [RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model](items/RoboAct-WorldVLA%20Reinforcing%20Action%20Generation%20with%20a%20Latent%20Action-Understandin.md)

> RoboAct-WorldVLA 在机器人执行前比较几段候选动作。它预测每段动作会怎样改变当前交互，用语言目标和预测不确定性打分，只执行选中动作的开头一截。

- **能借鉴什么**：动作生成器能给出多种可行动作时，值得把“能否采到好动作”和“能否把好动作排到前面”分别测量。如果任务进展能由紧凑特征辨别，就可以直接用这些特征比较后果，省去生成未来画面的步骤。
- **值得读吗**：值得读到候选终点预测和评分公式，并对照等预算消融检查收益来自哪里。

<details><summary>实验依据</summary>

RLBench 的十项仿真任务涵盖插接、堆叠等操作，平均成功率为 86.0%，表中 TGM-VLA 为 83.8% [S25](https://arxiv.org/html/2612.12818v1#S4.p3.1)[S27](https://arxiv.org/html/2612.12818v1#S4.T1.5.1)。ManiSkill3 中，相对各自微调基线，OpenVLA、Dita、CogACT 的平均成功率分别增加 5.8、4.0、3.6 个百分点 [S28](https://arxiv.org/html/2612.12818v1#S4.p4.1) [S29](https://arxiv.org/html/2612.12818v1#S4.T2) [S30](https://arxiv.org/html/2612.12818v1#S4.T2.6.1)。JAKA 和 NexArm 的真机设置只用离线训练，仍在执行时排序候选。摘要报告所评估骨干平均提升 3.6–9.0 个百分点，所给真机节选缺少逐任务成功率和试验次数。[S1](https://arxiv.org/html/2612.12818v1#abstract1.1)[S23](https://arxiv.org/html/2612.12818v1#S4.p1.1)

</details>

### 3. [RoboRAS: A Unified Calibration and Domain Randomization System for Zero-Shot Sim-to-Real](items/RoboRAS%20A%20Unified%20Calibration%20and%20Domain%20Randomization%20System%20for%20Zero-Shot%20Sim-.md)

> RoboRAS 用机载传感器和标定板估计真实机器人与仿真的差异，再用 SAEP 把这些差异及其不确定性转换成仿真里可以联合随机化的参数。策略在这种仿真里训练，随后直接上真机。

- **能借鉴什么**：标定可以交付一组彼此相关、能用留出数据检查的训练扰动。当仿真只能调部分参数时，值得比较这些参数在任务工作区里造成的效果，判断可调项能补偿多少硬件差异。
- **值得读吗**：值得读到 SAEP 的投影和残差处理，再看真机对照，弄清哪些标定误差能转化为有效训练扰动。

<details><summary>实验依据</summary>

标定覆盖 Piper 双臂、Luna 轮式臂和 RP1 人形平台。Piper、Luna 相对开源工具的重投影误差降低 27%–84%，报告的闭环末端三维误差由 68.52 降到 7.34 mm [S18](https://arxiv.org/html/2612.12589v1#S4.SS1.p1.1)。摘要称名义 90% 区间的覆盖率从低于 2% 升至 93.3%。真机迁移只在 Piper 上测了 ACT 抓取放置，每方案 100 次，SAEP 达到 88%，报告称优于手调随机化、过窄后验和直接截断。[摘要][S17](https://arxiv.org/html/2612.12589v1#S4.p1.1) [S18](https://arxiv.org/html/2612.12589v1#S4.SS1.p1.1) [S19](https://arxiv.org/html/2612.12589v1#S4.SS2.p2.1)

</details>

### 4. [CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation](items/CoEvoDAgger%20A%20Self-Improving%20Agentic%20DAgger%20Framework%20for%20Robot%20Manipulation.md)

> CoEvoDAgger 让仿真教师从学生的失败现场试修，修坏了就回滚，局部修好就交回控制。教师用成败分支积累修复代码，学生用经过重放验证的短纠正和自己的续做片段训练，部署时独立行动。

- **能借鉴什么**：失败分支适合教教师下一次如何试修，学生则只需要可重放的修复动作及后续行为。当仿真能保存和恢复状态时，同一次搜索就能为两种学习提供不同监督。
- **值得读吗**：值得重点读交回控制和片段监督，再看固定数据池消融，判断哪些训练选择对保存旧技能有帮助。

<details><summary>实验依据</summary>

RoboCasa365 两轮后，独立运行的 π₀.₅ 在八项任务上较原策略提升 5.0 个百分点（见过的厨房）和 10.8 个百分点（留出厨房），四项保留任务平均成功率也升高。等新增轨迹预算下，两种厨房的目标任务均值均超过只学自身成功轨迹与 ASPIRE 全程接管。四项未见任务上，更新技能库的教师比静态教师纠错更成功，每次纠错 API 成本低 12.6%。真机抽屉整局为 20% 对 0%，每策略每任务 10 次，摘要另报告叠碗抓取改善。[S1](https://arxiv.org/html/2612.13474v1#abstract1.1)[S6](https://arxiv.org/html/2612.13474v1#S1.p5.1)[S15](https://arxiv.org/html/2612.13474v1#S3.T2) [S16](https://arxiv.org/html/2612.13474v1#S3.T2.8.1)[S30](https://arxiv.org/html/2612.13474v1#S4.SS2.p1.1)[S36](https://arxiv.org/html/2612.13474v1#S4.SS4.p3.1)

</details>

### 5. [PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies](items/PreFlight%20Agent%20Review%20and%20Inference-Time%20Guidance%20for%20Frozen%20Vision-Language-Ac.md)

> PreFlight 让智能体指出夹爪该靠近哪里、在哪个阶段修正，再由适配器把这个提示加进冻结 VLA 的动作采样。它只执行短前缀，看到新画面后再决定是否继续引导。

- **能借鉴什么**：给已有动作技能加空间提示时，可以把提示的有效期当成控制参数。执行日志还可以帮助定位错误究竟出在选错目标、引导被拒绝，还是命令确实变了但动作仍失败。
- **值得读吗**：值得读到附录 I 的同权重对照和作用范围消融，单看摘要会错过两套配对协议给出的不同结果。

<details><summary>实验依据</summary>

三套仿真中，GPT-Astra-Medium 配对评测的完成率分别为 94.4%、52.4%、75.0%，同权重原生对照为 45.20%、10.00%、35.63%，按任务聚类的差值区间均在零以上 [S35](https://arxiv.org/html/2612.12919v1#A9.p1.1) [S36](https://arxiv.org/html/2612.12919v1#A9.T18) [S37](https://arxiv.org/html/2612.12919v1#A9.T18.6)。另一个每任务三对的 Terra 协议中，RoboCasa365 总量差异落在原生波动范围内 [S23](https://arxiv.org/html/2612.12919v1#S4.p1.1)[S33](https://arxiv.org/html/2612.12919v1#A6.p1.1)。固定视觉目标后移除阶段和动作步限制，八项 RoboTwin 任务成功率从 85.0% 降至 33.8% [S38](https://arxiv.org/html/2612.12919v1#A9.SS1.p1.1) [S39](https://arxiv.org/html/2612.12919v1#A9.SS1.p2.1)。六次原生重采样在 16 个失败状态中事后找到 10 个可成功状态，62.5% 是事后挑选率。[S1](https://arxiv.org/html/2612.12919v1#abstract1.1)

</details>

## 扫读 7 篇

- [PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding](items/PrototypeBench%20Real-World%20Robot%20Evaluation%20with%20Reproducible%20Scenes%2C%20Automated%20S.md) — PrototypeBench（PBench）用可复位的物理场景重复考机器人，再按视频检查它做对了几步、有没有违规。它还单独测试视频模型能否从整段录像中找出并判对关键事件。
- [PhysGuide: Steering Robotic Actions through Active Physical Perception](items/PhysGuide%20Steering%20Robotic%20Actions%20through%20Active%20Physical%20Perception.md) — PhysGuide 让机器人在选动作前先动手测量会影响任务的物性。语言模型决定什么时候调用探测工具，拿到估计值后选动作，并根据执行反馈更新决定。
- [GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling](items/GraphGit%20A%20Robotic%20Manipulation%20System%20with%20Scene-Graph%20Memory%20and%20Checkable%20Wor.md) — GraphGit 把场景变化连同执行者记录下来，让机器人能利用已经看不见的事件规划下一步。预测的变化和观察到的变化用同一种格式表示，所以可以直接比较两者来检查子目标。
- [ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies](items/ProxyPilot%20Render-Aware%20Physical%20Adversarial%20Patches%20for%20Robot%20Policies.md) — ProxyPilot 检查视觉对抗扰动在机器人通过相机观察实体场景时是否仍会影响动作。论文在仿真和一台实体机器人上报告了任务受到干扰的证据，下面从防御评测角度解读。
- [vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics](items/vla-hip%20Real-Time%20Vision-Language-Action%20Inference%20on%20an%20AMD%20APU%20with%20HIP%20Kernel.md) — vla-hip 在 AMD Ryzen AI Max+ 395 的集成 GPU 上，用适合单次 VLA 推理的小矩阵算子加速动作生成。它同时检查输出是否接近独立参考实现，以及机器人接到动作后能否完成仿真任务。
- [Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation](items/Observation-Guided%20Coordination%20of%20Geometry%20and%20Local%20VLA%20Policies%20for%20Long-Hori.md) — 基于 HexaShell 的混合执行方案让几何工具负责准备、搬运和放置，让局部 VLA 处理接触与取出。视觉 Monitor 检查物体是否真的取出、是否可以松爪，规划器再确认松爪后物体有支撑。
- [Kinex: One Self-Improving Agent for Every Robot](items/Kinex%20One%20Self-Improving%20Agent%20for%20Every%20Robot.md) — Kinex 让代码智能体通过统一的设备接口、运行时和时钟来操作机器人。它还能把经验保存为独立执行的任务程序，或者保存为模型遇到新任务时可调用的工具和技能。

## 其余存档 12 篇

- [Structured Experience Distillation for VLA Self-Improvement](items/Structured%20Experience%20Distillation%20for%20VLA%20Self-Improvement.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews](items/Embodied%20Veto%20for%20Vision-Language-Action%20Policies%20Training-Free%20Runtime%20Subtask.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- [State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning](items/State-Aware%20Adaptive%20Task%20Synthesis%20for%20Goal-Oriented%20Multimodal%20Planning.md) · 多模态基础模型 智能体 Agent 世界模型 Sim2Real 具身智能评测与基准
- [Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](items/Controlling%20Robot%20Behavior%20at%20Inference%20Time%20Weights-based%20SAE%20Steering%20in%20Visio.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- [VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms](items/VLA-HIL%20Hardware-Aware%20Closed-Loop%20Evaluation%20of%20VLA%20Policies%20on%20Embedded%20Platfo.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- [Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training](items/Knowing%20Where%20It%20Matters%20Branching%20Off%20Demonstrations%20for%20On-Policy%20and%20Correcti.md) · 多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis](items/WorldAA%20A%20Unified%20Framework%20for%20World%20Model%20Evaluation%20and%20Capability%20Analysis.md) · 多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- [ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models](items/ActRefiner%20Spatially%20Grounded%20Action%20Conditioning%20for%20Precise%20Action%20Following%20i.md) · 多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- [PIVOT: Policy Improvement via Trust-Region Optimization from Deployment Experience](items/PIVOT%20Policy%20Improvement%20via%20Trust-Region%20Optimization%20from%20Deployment%20Experienc.md) · 多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study](items/Task-Level%20Compute%20Energy%20of%20Asynchronous%20VLA%20Execution%20A%20Preregistered%20Real-Rob.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [FlashRUA: Fast and Safe Robot-Use Agents via Action--Stop Decoupling](items/FlashRUA%20Fast%20and%20Safe%20Robot-Use%20Agents%20via%20Action--Stop%20Decoupling.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA
- [MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling](items/MoBridge%20Learning%20Transferable%20Latent%20Actions%20for%20Cross-Embodiment%20World%20Modelin.md) · 世界模型

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：2555
- 入选条目：24
- 回填已见条目：0
- 最高分论文：VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models
- 最高分论文发布时间：2026-12-08T18:02:58Z
- 主要技术对象分类：多模态基础模型 22、视觉语言动作模型 VLA 20、具身智能评测与基准 18、世界模型 15、智能体 Agent 13、机器人学习 5、Sim2Real 3
- 信息源错误：1
- 自动恢复信息源：0

### 信息源错误

- Google DeepMind Blog: not well-formed (invalid token): line 1, column 0 (after 3 attempts)

</details>
