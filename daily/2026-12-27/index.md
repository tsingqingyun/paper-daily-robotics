---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: mixed
created: 2026-12-27
---

# 2026-12-27 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先想清楚一个问题：机器人在陌生环境里做错动作，究竟是因为没见过这种画面、没理解空间关系，还是没学过出错后怎么继续？我会先读 GRAM，看作者如何通过替换输入特征，查出策略实际上忽略了几何信息。再读 MF-OPD，理解为什么让专家指导学生自己走到的状态，比反复学习专家示范更有效。最后读 STARS*，看一个更工程化的答案：把需要适应变化的接近动作与需要精确重复的接触动作分开，分别解决。
> **趋势**：前五篇的共同线索：这批论文共同关注一个问题：怎样让训练信号更直接地约束机器人最终要做的动作。GRAM 显式监督手与目标的空间关系，MF-OPD 在学生实际遇到的状态上纠错，ORIGIN-0 则把动作预测和动作后果预测放进同一个预训练目标。

- **规模**：1762 个候选 → 24 篇入选；回填 0 篇
- **主题**：具身智能评测与基准 21、世界模型 18、多模态基础模型 17、机器人学习 12、视觉语言动作模型 VLA 12、智能体 Agent 9、Sim2Real 2
- **源异常**：1
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model](items/STARS%20Staged%20Agentic%20Robotic%20Disassembly%20System%20with%20a%20Self-Improving%20Frontier%20M.md)

> STARS* 把拆主板分成两段：大模型负责找到零件并把夹爪送到合适的位置，预先写好的程序负责真正拆卸。模型在一块主板上根据实测误差反复修改自己的操作笔记和代码，换主板时直接复用，全程不更新模型权重。

- **能借鉴什么**：值得借鉴的是先实测下游动作能容忍多大的定位误差，再把这个范围当作上游控制的成功标准。对于接触流程相对固定、零件布局经常变化的任务，这能明确区分失败究竟发生在定位还是执行。
- **值得读吗**：值得精读方法和主板 E 的对照实验，尤其是作者怎样把一次示范变成有明确容差、可以独立验证的操作程序。

<details><summary>实验依据</summary>

UR5e 真机上，STARS* 在重新摆放的源主板上接近成功 51/51，在五块陌生主板上成功率为 64.6%，由微调后的 π₀.₅ 完成最后一段接近的方案为 3.2%[S18](https://arxiv.org/html/2612.40330v1#S3.T1.2)[S25](https://arxiv.org/html/2612.40330v1#S4.SS3.p1.1)。最有说服力的是主板 E 的同模型对照，使用 CALIPER 后成功率从 7.6% 升至 66.2%，平均最终距离从 20.6 毫米降至 5.9 毫米，每次成功任务耗时减少 94%、token 减少 50%[S23](https://arxiv.org/html/2612.40330v1#S4.SS1.p1.1)[S26](https://arxiv.org/html/2612.40330v1#S4.SS3.p2.1)。

</details>

### 2. [SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation](items/SplatWorlds%20Scaling%20Visual%20Environment%20Diversity%20with%203D%20Gaussian%20Splatting%20Worl.md)

> SplatWorlds 让机器人只在物理仿真里做一次成功操作，再把这段操作放进许多不同的三维场景。它保留原来的动作标签，只重新生成机器人看到的环境，从而低成本增加训练画面的多样性。

- **能借鉴什么**：如果已有一批可靠动作，但机器人换背景就失败，可以优先复用轨迹、增加观察条件。这样还能设计更干净的实验，在动作标签不变时检验策略是否依赖桌面纹理、房间布局等无关线索。
- **值得读吗**：值得精读数据生成流程和真机混合训练结果，尤其适合判断增加视觉多样性能够解决哪些错误、哪些仍需真实交互数据。

<details><summary>实验依据</summary>

作者从 500 个场景得到 1,116 个操作环境[S20](https://arxiv.org/html/2612.40948v1#S3.SS2.SSS0.Px3.p1.1)。单张 H20 上，离线重组每条样本用时 3.2 秒，相对 Cosmos 3 的边际加速为 2,076.8 倍[S11](https://arxiv.org/html/2612.40948v1#S1.p6.1)[S28](https://arxiv.org/html/2612.40948v1#S4.T1.1)。四类陌生环境的仿真基准中，π₀.₅ 平均成功率为 82.7%，最佳 RoboSplat 设置为 72.4%（摘要）。在三个陌生真实环境中，每任务使用 50 条真机示范时成功率为 72.2%，再加入 900 条 SplatWorlds 合成轨迹后为 91.1%，混入 RoboSplat 数据则为 77.8%[S30](https://arxiv.org/html/2612.40948v1#S4.SS6.p1.1) [S31](https://arxiv.org/html/2612.40948v1#S4.SS6.p2.1) [S32](https://arxiv.org/html/2612.40948v1#S4.T6.1) [S33](https://arxiv.org/html/2612.40948v1#S4.T6) [S34](https://arxiv.org/html/2612.40948v1#S4.F5) [S35](https://arxiv.org/html/2612.40948v1#S4.SS6.p3.1)。

</details>

### 3. [GRAM: Geometric Relational Action Model for Robotic Manipulation](items/GRAM%20Geometric%20Relational%20Action%20Model%20for%20Robotic%20Manipulation.md)

> GRAM 发现，机器人即使拿到了深度信息，也可能只凭预测的未来画面决定怎么动。它要求模型先表示手在哪里、要抓放在哪里、两者相差多少，再把这些关系变成候选动作轨迹，让几何信息真正参与控制。

- **能借鉴什么**：给模型增加深度图后，最先应该验证的是它有没有使用这些信息。逐类替换输入，再观察动作变化和闭环成功率，是一个可复用的诊断方法。如果额外信息被忽略，可以尝试直接监督它与控制相关的中间结果。
- **值得读吗**：这篇最值得细读的是特征替换实验和几何监督设计，它们把“模型有三维输入”和“模型会据此调整动作”区分得很清楚。

<details><summary>实验依据</summary>

最关键的诊断是替换特征。把另一条轨迹的几何特征换给直接拼接几何信息的 DIAL，动作和成功率变化很小，替换视觉目标却影响明显[S35](https://arxiv.org/html/2612.40603v1#S5.SS3.p2.1)。在桌面降低 10 厘米的仿真消融中，DIAL 成功率为 31.0%，加入几何特征后为 35.5%，训练时随机屏蔽视觉目标后为 55.0%，GRAM 达到 69.0%[S36](https://arxiv.org/html/2612.40603v1#S5.SS3.p3.1)。IRON 真机上，改变桌高时 GRAM 与 DIAL 的成功率为 66% 和 38%，改变物体与容器相对高度时为 78% 和 40%[S25](https://arxiv.org/html/2612.40603v1#S5.SS1.p2.1)[S29](https://arxiv.org/html/2612.40603v1#S5.T2.6.1)。

</details>

### 4. [MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs](items/MF-OPD%20On-Policy%20Distillation%20for%20Multi-Task%20Flow%20VLAs.md)

> MF-OPD 把多个单任务专家的能力教给一个机器人策略。它先让学生自己动手，记录实际遇到的局面，再让对应专家离线指导学生如何生成动作，专家意见不稳定时就少学一点。

- **能借鉴什么**：如果已有可靠专家，部署时却只能维护一个多任务策略，最值得优先收集的可能是学生走偏后看到的画面。真机消融显示，补上这些状态的监督，比单独调整教师权重带来的差异更大。
- **值得读吗**：值得精读训练算法和真机消融，特别是它怎样分开处理昂贵的环境采集与可以反复执行的策略更新。

<details><summary>实验依据</summary>

RoboTwin 2.0 的四项困难仿真任务中，MF-OPD 平均成功率为 80.3%，单任务专家平均为 80.8%，固定专家示范蒸馏为 71.8%，联合监督微调为 64.8%[S34](https://arxiv.org/html/2612.41128v1#S3.T1.1)[S36](https://arxiv.org/html/2612.41128v1#S4.SS3.SSS0.Px2.p1.1)。PiPER 真机测试扫码、倒薯片和扫垃圾，每项每种方法试验 20 次。MF-OPD 平均成功率为 80.0%，比联合微调高 33.3 个百分点，比离策略蒸馏高 28.3 个百分点。去掉学生观测缓存后降至 53.3%，去掉教师置信度加权后为 73.3%[S37](https://arxiv.org/html/2612.41128v1#S4.SS4.SSS0.Px1.p1.1) [S38](https://arxiv.org/html/2612.41128v1#S4.SS4.SSS0.Px2.p1.1) [S39](https://arxiv.org/html/2612.41128v1#S4.SS5.p1.1) [S40](https://arxiv.org/html/2612.41128v1#S4.T3.1) [S41](https://arxiv.org/html/2612.41128v1#S4.T3) [S42](https://arxiv.org/html/2612.41128v1#S4.SS5.SSS0.Px1.p1.1)。

</details>

### 5. [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](items/ORIGIN-0%20Embracing%20Action-Centric%20Physical%20AI%20Pretraining.md)

> ORIGIN-0 尝试让驾驶、导航和机械臂共享一种预训练方法。它用 RAW 从连续观测中推断发生了什么动作，再学习只看当前状态就预测动作及其后果，整个过程无需生成未来画面的像素。

- **能借鉴什么**：最有用的思路是按数据能提供的监督分配训练目标。没有控制标签的视频仍能训练状态变化和潜在动作预测。有失败记录时，还可以关闭模仿该动作的目标，保留学习其后果的机会[S14]。
- **值得读吗**：值得精读 RAW 的训练目标和梯度消融，跨领域统一预训练的主张则应结合单领域对照与下游适配成本继续判断。

<details><summary>实验依据</summary>

作者用约 28,000 小时跨领域数据从头预训练约 10 亿参数的模型。驾驶方面，Waymo WOD-E2E 开环微调后 RFS 为 8.22，AlpaSim 零样本平均场景得分为 85.2。操作任务经过后训练，LIBERO-Plus 成功率为 78.1%，RoboTwin 2.0 两种设置平均为 73.69%[S9](https://arxiv.org/html/2612.40796v1#S1.p5.1)。同架构、同训练预算的消融中，完整 RAW 的五秒操作轨迹平均位移误差中位数为 8.127 厘米，普通端到端策略为 8.259 厘米，切断动作解码器输入端的梯度后为 10.406 厘米[S20](https://arxiv.org/html/2612.40796v1#S6.T12) [S21](https://arxiv.org/html/2612.40796v1#S6.T12.4) [S22](https://arxiv.org/html/2612.40796v1#S6.SS4.SSS3.p1.1) [S23](https://arxiv.org/html/2612.40796v1#S6.I2.i1)。

</details>

## 扫读 7 篇

- [Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space](items/Spatial%20Coding%20First%20Exam%20Evaluating%20Native%20Spatial%20Coding%20of%20VLMs%20in%20Metric%20Spa.md) — Spatial Coding First Exam 考察视觉语言模型能否看一张照片，写出一个尺寸和位置接近真实世界、可以运行的三维场景程序。它还让机器人在重建场景里规划动作，检查空间理解究竟能不能用。
- [MoRA-World: A World Robots Can Practice In](items/MoRA-World%20A%20World%20Robots%20Can%20Practice%20In.md) — MoRA-World 用三维信息约束视频生成，让机器人能在模拟环境里看到自己动作带来的变化。它的 OMP 方法还能把一次示范改写成可反复规划的任务程序，为不同布局生成训练数据。
- [GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents](items/GroundedRUA%20Local%20Physical%20Grounding%20for%20Long-Horizon%20Robot-Use%20Agents.md) — GroundedRUA 给冻结的大模型配上几项局部物理计算，让机器人在行动前检查能否完成动作，行动后检查目标是否真的实现。这样，失败时可以针对没做到的那一步修正，也能避免修复过程中破坏已经完成的工作。
- [R3M-WAM: Rethinking End-to-End Memory Supervision for History-Dependent Robotic Manipulation](items/R3M-WAM%20Rethinking%20End-to-End%20Memory%20Supervision%20for%20History-Dependent%20Robotic%20M.md) — R3M-WAM 研究为什么机器人明明有记忆，遇到相似画面时仍会选错动作。它让记忆额外承担预测动作表示和未来特征的任务，给模型更明确的理由去保留影响后续决策的往事。
- [AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation](items/AWKN-Mark%20A%20Stage-Level%20Benchmark%20for%20Whole-Body%20Humanoid%20Loco-Manipulation%20with.md) — AWKN-Mark 把人形机器人的长任务拆成能根据物理条件自动判定的阶段，记录机器人究竟走到了哪里。它还用真机成绩检查仿真中的策略排名是否可信。
- [WAM Beats VLA on Most Tasks in a Controlled Comparison](items/WAM%20Beats%20VLA%20on%20Most%20Tasks%20in%20a%20Controlled%20Comparison.md) — W-WAM 在训练机器人动作的同时，要求模型预测未来画面，部署时仍然可以看着当前画面直接出动作。在这组受控比较中，拿掉预测视频的训练任务，它对 Q-VLA 的优势就消失了。
- [RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](items/RUA-R1%20Scaling%20Reinforcement%20Learning%20across%20Heterogeneous%20Simulators%20for%20Robot-.md) — RUA-R1 让机器人在多个仿真器里自己试错，并随能力变化调整练习内容。训练越久，持续加入不同物理条件和难度合适的任务，越有助于避免在熟悉环境里反复练习却不再进步。

## 其余存档 12 篇

- [EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation](items/EquiKey%20Object-Centric%20SE%283%29-Equivariant%20Keypose%20Guidance%20for%20One-Shot%20VLA%20Adapt.md) · 多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions](items/Rethinking%20Scene%20Graphs%20in%20the%20Foundation%20Model%20Era%20From%20Visual%20Relations%20to%20Wor.md) · 多模态基础模型 智能体 Agent 具身智能评测与基准
- [Semi-Supervised Inverse Dynamics Models: Labeling Human Videos with Robot Actions](items/Semi-Supervised%20Inverse%20Dynamics%20Models%20Labeling%20Human%20Videos%20with%20Robot%20Actions.md) · 世界模型 机器人学习 具身智能评测与基准
- [Blink: Efficient Egocentric Video Labeling for Robot Foundation Models](items/Blink%20Efficient%20Egocentric%20Video%20Labeling%20for%20Robot%20Foundation%20Models.md) · 多模态基础模型 视觉语言动作模型 VLA
- [From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets](items/From%20Parts%20to%20Sim%20Bottom-Up%20Autoregressive%20Generation%20of%20Sim-Ready%203D%20Assets.md) · 世界模型 机器人学习 Sim2Real 具身智能评测与基准
- [WorldPACE: Physically Aligned Post-Training for Reliable World Modeling](items/WorldPACE%20Physically%20Aligned%20Post-Training%20for%20Reliable%20World%20Modeling.md) · 智能体 Agent 世界模型 具身智能评测与基准
- [SuTaR: Surrogate-Guided Tactile Residual Learning for Vision-Language-Action Models](items/SuTaR%20Surrogate-Guided%20Tactile%20Residual%20Learning%20for%20Vision-Language-Action%20Mode.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf](items/From%20Policies%20to%20Systems%20Characterizing%20and%20Optimizing%20Embodied%20AI%20Execution%20wit.md) · 世界模型 具身智能评测与基准
- [QuickGameBench: Benchmarking AI Systems That See, Think, and Act in Realtime](items/QuickGameBench%20Benchmarking%20AI%20Systems%20That%20See%2C%20Think%2C%20and%20Act%20in%20Realtime.md) · 多模态基础模型 智能体 Agent 具身智能评测与基准
- [$η_0$: On the Emergence of Robot Use Capabilities in Agentic Models](items/%24%CE%B7_0%24%20On%20the%20Emergence%20of%20Robot%20Use%20Capabilities%20in%20Agentic%20Models.md) · 多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA
- [What Should We Collect Next? Budget-Aware Data Mixture Allocation for Policy Hill Climbing](items/What%20Should%20We%20Collect%20Next%20Budget-Aware%20Data%20Mixture%20Allocation%20for%20Policy%20Hill.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [Motion World Models for Robot Control](items/Motion%20World%20Models%20for%20Robot%20Control.md) · 世界模型 机器人学习 具身智能评测与基准

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：1762
- 入选条目：24
- 回填已见条目：0
- 最高分论文：STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model
- 最高分论文发布时间：2026-12-24T05:19:15Z
- 主要技术对象分类：具身智能评测与基准 21、世界模型 18、多模态基础模型 17、机器人学习 12、视觉语言动作模型 VLA 12、智能体 Agent 9、Sim2Real 2
- 信息源错误：1
- 自动恢复信息源：0

### 信息源错误

- Google DeepMind Blog: not well-formed (invalid token): line 1, column 0 (after 3 attempts)

</details>
