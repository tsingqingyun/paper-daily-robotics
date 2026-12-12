---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: mixed
created: 2026-12-12
---

# 2026-12-12 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先看机器人执行时发现原计划不再合适，该用什么信号决定何时重算、何时改变动作。先读 IGAC，看夹爪反馈如何改变重规划间隔，以及短间隔为什么也会吃亏。接着读 VSAS/AVS，看一次策略调用里的视觉特征和注意力如何用于发现并打破重复动作。如果主要问题是推理期间目标还在移动，优先读 WM4VLA，尤其是固定策略和调度、只替换输入画面的对照。
> **趋势**：前五篇的共同线索：这些论文把执行失败拆成了可分别干预的问题，包括重规划太晚、策略反复做无效动作、避障后缺少前进方向，以及局部误差传到后续动作。多篇在冻结主策略的情况下比较执行方法，DoS-VLA 则把教师在关键时刻实际执行的修正动作变成学生的训练数据。

- **规模**：2566 个候选 → 24 篇入选；回填 0 篇
- **主题**：多模态基础模型 19、视觉语言动作模型 VLA 17、具身智能评测与基准 15、智能体 Agent 11、世界模型 9、机器人学习 8、Sim2Real 2
- **源异常**：1
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies](items/How%20Far%20Next%20Interaction-Guided%20Adaptive%20Action%20Chunking%20for%20Vision-Language-Act.md)

> IGAC 让机器人根据动作候选的分歧和实际抓取反馈，决定一段预测动作该执行几步。动作仍由原策略给出，IGAC 改的是何时重新观察和规划。

- **能借鉴什么**：调执行长度时，可以同时问两个问题。计划里的动作有多一致？上一段执行的结果有多可信？如果硬件能稳定提供夹爪读数和腕部图像，这两个答案可以直接用于决定下一次观察的时机。
- **值得读吗**：值得读方法第 3 节和主结果表。重点看阶段估计如何变成预算和长度下界，以及这种调度在哪些任务组赢过固定长度。

<details><summary>实验依据</summary>

同用 GR00T N1.5，LIBERO 平均成功率从默认固定长度的 90.9% 到 93.2%，高于 AAC 的 92.6%。RoboCasa 从 57.6% 到 61.9%，略低于 AutoHorizon 的 62.1%。LIBERO-Pro 强位置扰动下，GR00T 各方法在最高一档均为 0%。PiPER 真机做放香蕉、叠杯和叠方块，每项每方法 20 次。IGAC 成功 48/60 次，原策略 39/60，AutoHorizon 47/60。真机结果说明这套调度可在所测任务中使用，与最接近的基线只差一次成功。[S20](https://arxiv.org/html/2612.16123v1#S4.T1.5.1) [S23](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS3.Px3.p1.1) [S28](https://arxiv.org/html/2612.16123v1#S4.T2.5.1) [S34](https://arxiv.org/html/2612.16123v1#S4.F7) [S36](https://arxiv.org/html/2612.16123v1#S4.SS2.SSS1.p1.1) [S37](https://arxiv.org/html/2612.16123v1#S4.SS2.SSS3.p1.1)

</details>

### 2. [LoopROS: A Deployable Embodied Recursive Self-Improvement Framework Based on Logical and Physical Constraints](items/LoopROS%20A%20Deployable%20Embodied%20Recursive%20Self-Improvement%20Framework%20Based%20on%20Logi.md)

> LoopROS 把示范拆成可检查、可局部修改的动作段，执行偏离时从当前状态修补。一次试验中的修正可以连同适用条件存下来，供后续试验调用。

- **能借鉴什么**：一条可复用的经验至少需要带上触发条件和验证结果。对能分段、每段又能观察完成状态的操作，可以借鉴这种记录方式，让下次试验判断该不该用上次的补救动作。
- **值得读吗**：值得细读第 3 节及消融。最值得追的是一条修正怎样从现场恢复变成带使用条件的经验，跨回合收益则要结合对应对照判断。

<details><summary>实验依据</summary>

RoboDojo 仿真覆盖 42 项任务，按五类汇总。LoopROS 成功率 80.33%、得分 83.88，最强全套智能体基线 PhysEvo 为 62.00%、68.14。[S3](https://arxiv.org/html/2612.16642v1#S0.F1) [S30](https://arxiv.org/html/2612.16642v1#S3.T1) [S31](https://arxiv.org/html/2612.16642v1#S3.T1.5) [S32](https://arxiv.org/html/2612.16642v1#S4.SS1.p1.1) [S33](https://arxiv.org/html/2612.16642v1#S4.SS1.p2.1) 另一个十任务子集上，完整系统成功率 83%，去掉逻辑约束后为 56%，去掉物理约束后为 37%，同时去掉为 11%。这支持两部分都对所测配置有贡献。[S36](https://arxiv.org/html/2612.16642v1#S4.T2) [S37](https://arxiv.org/html/2612.16642v1#S4.T2.5) 真机节选展示了操作和更换目标后的适应，目标切换图注给出每轮 20 回合，具体前后成功率和同条件基线需查正文。[S38](https://arxiv.org/html/2612.16642v1#S4.F6) [S39](https://arxiv.org/html/2612.16642v1#S4.F7)

</details>

### 3. [Visual State-Attention Stagnation for Detecting and Escaping VLA Failures](items/Visual%20State-Attention%20Stagnation%20for%20Detecting%20and%20Escaping%20VLA%20Failures.md)

> VSAS 用视觉特征和动作注意力同时长期少变来识别机器人卡住的迹象。AVS 在下一次决策中放大近期细微的视觉变化，尝试让原策略换一种动作。

- **能借鉴什么**：如果部署能读到模型内部特征，可以把相邻决策之间的变化用作在线诊断。静态动作置信度很难区分一次合理尝试和一连串重复尝试，时间变化提供了另一条线索。
- **值得读吗**：值得先读第 3 节和干预消融。检测有跨策略对照，复现 AVS 则要认真核查能否读写所需的内部张量。

<details><summary>实验依据</summary>

检测在 LIBERO-ID 的四个策略上，AUROC 均至少为 98.8%，在名义 10% 误报率下的检出率也领先所比方法。RoboCasa365 上，π₀.₅ 和 GR00T N1.5 的 AUROC 分别比 SAFE-MLP 高 17.9 和 10.4 个百分点。[S16](https://arxiv.org/html/2612.16143v1#S5.SS1.p1.1) [S17](https://arxiv.org/html/2612.16143v1#S5.SS1.p2.1) [S20](https://arxiv.org/html/2612.16143v1#S5.SS1.p3.1) [S22](https://arxiv.org/html/2612.16143v1#S5.SS2.p2.1) AVS 让四个策略的 LIBERO-ID 成功率提升 1.5–2.1 个百分点，在 LIBERO-Plus 的两个策略上分别提升 2.0 和 1.4 个百分点。UR10e 四项桌面任务每项每种设置 24 次，GR00T N1.7 平均成功率由 49.0% 到 65.6%。该真机数字衡量的是干预后的任务完成。[S18](https://arxiv.org/html/2612.16143v1#S5.T4) [S19](https://arxiv.org/html/2612.16143v1#S5.T4.6.1) [S20](https://arxiv.org/html/2612.16143v1#S5.SS1.p3.1) [S24](https://arxiv.org/html/2612.16143v1#S5.SS2.p3.1)

</details>

### 4. [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models](items/DoS-VLA%20Distilling%20Optimized%20Safety%20Policies%20into%20Vision-Language-Action%20Models.md)

> DoS-VLA 先让带避障约束的教师在原动作被挡时朝当前阶段目标前进，再让学生模仿教师实际执行的动作。学生训练时更常看到避障修正和阶段切换，部署时直接用视觉、指令和本体状态出动作。

- **能借鉴什么**：安全过滤器可以同时给出可行范围和任务推进方向。把它当教师时，可以记录实际纠偏动作，增加关键片段的训练曝光，再分别量避碰与完成率，判断学生学到了多少。
- **值得读吗**：值得读教师目标和学生采样公式。先弄清任务方向怎样进入约束优化，再用口径一致的留出结果判断蒸馏收益。

<details><summary>实验依据</summary>

SafeLIBERO 仿真含 16 项操作、两个障碍难度。教师安全成功率为 64.25%。表 1 混合训练、验证和测试初始状态，学生安全成功率 66.94%，任务成功率 81.00%，避碰率 72.94%。AEGIS 避碰率 85.00%、安全成功率 29.50%，SafeDojo 安全成功率 51.44%。安全成功要求完成且无违规。[S9](https://arxiv.org/html/2612.17024v1#S1.p5.1) [S30](https://arxiv.org/html/2612.17024v1#S4.T1) [S31](https://arxiv.org/html/2612.17024v1#S4.T1.8.1) [S32](https://arxiv.org/html/2612.17024v1#S4.T1.9) [S33](https://arxiv.org/html/2612.17024v1#S4.SS1.SSS0.Px3.p1.1) [S38](https://arxiv.org/html/2612.17024v1#A4.p1.1) 均匀采样基线在摘要为 64.50%，引言的测试汇总为 65.94%，两处口径需核对。真机仅有称量舟放置和倒液的定性比较。[S1](https://arxiv.org/html/2612.17024v1#abstract1.1) [S9](https://arxiv.org/html/2612.17024v1#S1.p5.1) [S34](https://arxiv.org/html/2612.17024v1#S4.SS5.p1.1) [S35](https://arxiv.org/html/2612.17024v1#S4.SS5.p2.1)

</details>

### 5. [Real-Time VLAs with World Model Foresight](items/Real-Time%20VLAs%20with%20World%20Model%20Foresight.md)

> WM4VLA 在机械臂执行上一段动作时，预测下一段接手那一刻的画面，再让 VLA 据此规划。它只生成目标时刻的画面，尽量缩短预测本身带来的额外等待。

- **能借鉴什么**：如果物体在推理期间会明显移动，可以把动作实际开始的时刻当作视觉输入的时间基准。仿真中换成真实未来帧的对照也提供了一种诊断办法，用来估计视觉时差还有多少改进空间。
- **值得读吗**：值得细读调度、世界模型加速和换帧消融。这个方案的取舍在于，预测得更准带来的收益能否覆盖预测增加的时延。

<details><summary>实验依据</summary>

Kinetix 仿真中，同一冻结策略在 VLA 延迟 8 步、世界模型延迟 1 步时，求解率为 68.3%，朴素异步约 36%。Meta-World MT50 固定策略和调度、只换输入画面的对照中，旧帧、预测帧和真实未来帧的平均成功率分别为 47.56%、55.91%、60.53%。[S32](https://arxiv.org/html/2612.17132v1#S5.SS2.SSSx1.p1.1) [S39](https://arxiv.org/html/2612.17132v1#S5.SS3.SSS0.Px1.p1.1) Franka 传送带抓取每方法 50 次，WM4VLA 成功 31 次、RTC 成功 26 次，成功试验平均用时分别为 18.04 秒和 19.72 秒。[S30](https://arxiv.org/html/2612.17132v1#S5.SS1.SSS0.Px3.p1.1) [S35](https://arxiv.org/html/2612.17132v1#S5.T3.1) [S36](https://arxiv.org/html/2612.17132v1#S5.T3) 单张 RTX 4090 上，世界模型延迟从 4.18 秒降至 31.3 毫秒，VLA 延迟另测为 63.7 毫秒。[S1](https://arxiv.org/html/2612.17132v1#abstract1.1) [S29](https://arxiv.org/html/2612.17132v1#S5.SS1.SSS0.Px2.p1.1)

</details>

## 扫读 7 篇

- [MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos](items/MiDiVLA%20Pretraining%20Vision-Language-Action%20Models%20with%20Multi-Scale%20Decoupled%20Lat.md) — MiDiVLA 让没有动作标注的互联网视频也能给机器人策略提供训练信号。它把关键的帧间变化集中到最粗的编码尺度，再用学出来的隐动作给视频打伪标签。
- [Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning](items/Learn%2C%20Then%20Edit%20LLM-Agent%20Weight-Space%20Programming%20for%20Continual%20VLA%20Learning.md) — ALTER 先用 LoRA 让机器人策略学会新任务，再让语言模型代理编写权重编辑程序。程序要做到新任务用得上这份更新，旧任务尽量沿用原来的策略。
- [GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models](items/GeoRefiner%20Geometry-Conditioned%20Plug-and-Play%20Action%20Refinement%20for%20Vision-Langu.md) — GeoRefiner 给已有 VLA 加一个动作修正模块。基础模型先给出动作，修正模块再根据与任务相关的几何关系预测偏差该怎么补。
- [SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery](items/SAVER%20Leveraging%20Successful%20Demonstrations%20for%20Anomaly%20Diagnosis%20and%20Factor-Guid.md) — SAVER 用成功示范来判断机器人执行是否偏离、偏离涉及哪些物理因素，再从成功经验中选一个局部恢复目标。整套干预在运行时完成，底层 VLA 无需重训。
- [Interactive Navigation for Open-Vocabulary Object Goals in Cluttered Environments](items/Interactive%20Navigation%20for%20Open-Vocabulary%20Object%20Goals%20in%20Cluttered%20Environment.md) — INOVG 让机器人按开放词汇找物体时，先借助与目标用途相关的地标决定去哪里搜。遇到挡路物体时，它会选择性地与物体交互，尝试让目标重新可达。
- [Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models](items/Edge-Expert%20VLA%20Efficient%20Multi-View%20Integration%20for%20Vision-Language-Action%20Mode.md) — 多装相机能帮助机器人看清遮挡，但让大模型逐路处理画面很贵。EE-VLA 让每台额外相机各用一个轻量模块把画面压成一个向量，直接交给动作生成器。
- [REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation](items/REUSE%20REgrasping%20for%20USE%20in%20Task-Conditioned%20In-Hand%20Manipulation.md) — REUSE 让机械手拿起工具后，再判断当前握法能否完成指定用途。需要调整时才在手内换握法，最终用工具是否完成任务来检验这一步。

## 其余存档 12 篇

- [GeoAlign-WAM: A 4D World Action Model for Generalizable and Robust Robot Manipulation Using Video Foundation Prior](items/GeoAlign-WAM%20A%204D%20World%20Action%20Model%20for%20Generalizable%20and%20Robust%20Robot%20Manipula.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [Learning Latent Skills for Hierarchical World Models](items/Learning%20Latent%20Skills%20for%20Hierarchical%20World%20Models.md) · 世界模型
- [From My Robot to Yours: Turning Local Experience into Transferable Robot Skills](items/From%20My%20Robot%20to%20Yours%20Turning%20Local%20Experience%20into%20Transferable%20Robot%20Skills.md) · 多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 Sim2Real 具身智能评测与基准
- [Brain-VPA: A Unified Eight-Part Cortico-Cerebellar Architecture for Multi-Rate Embodied Control](items/Brain-VPA%20A%20Unified%20Eight-Part%20Cortico-Cerebellar%20Architecture%20for%20Multi-Rate%20Em.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA Sim2Real 具身智能评测与基准
- [PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](items/PyRUA-Coder%201.0%20Towards%20a%20Real-Time%20Open-World%20Robot-Use%20Agent.md) · 多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models](items/FocalRoute%20Where%20to%20Focus%2C%20What%20to%20Preserve%20for%20Visual%20Token%20Compression%20in%20Visi.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA
- [TouchMeter: Grounding Robotic Reward Models in Physical Interaction Events](items/TouchMeter%20Grounding%20Robotic%20Reward%20Models%20in%20Physical%20Interaction%20Events.md) · 多模态基础模型 机器人学习
- [CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies](items/CodeScaff%20From%20Agent-Written%20Programs%20to%20Zero-Shot%20Mobile%20Bimanual%20Visuomotor%20Po.md) · 智能体 Agent 机器人学习 具身智能评测与基准
- [TrackBack: Improving Humanoid Motion Executability via Closed-Loop Execution Feedback](items/TrackBack%20Improving%20Humanoid%20Motion%20Executability%20via%20Closed-Loop%20Execution%20Feed.md) · 世界模型 具身智能评测与基准
- [BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy](items/BodyHarness%20An%20Efficient%20Path%20Toward%20General-Purpose%20Humanoid%20Autonomy.md) · 多模态基础模型 智能体 Agent 世界模型 具身智能评测与基准
- [Showing Its Hand: Gradient Inversion Attacks Against Vision-Language-Action Models](items/Showing%20Its%20Hand%20Gradient%20Inversion%20Attacks%20Against%20Vision-Language-Action%20Model.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 机器人学习
- [FoosBench: A Real-Robot Adversarial Benchmark](items/FoosBench%20A%20Real-Robot%20Adversarial%20Benchmark.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：2566
- 入选条目：24
- 回填已见条目：0
- 最高分论文：How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies
- 最高分论文发布时间：2026-12-10T04:53:33Z
- 主要技术对象分类：多模态基础模型 19、视觉语言动作模型 VLA 17、具身智能评测与基准 15、智能体 Agent 11、世界模型 9、机器人学习 8、Sim2Real 2
- 信息源错误：1
- 自动恢复信息源：0

### 信息源错误

- Google DeepMind Blog: not well-formed (invalid token): line 1, column 0 (after 3 attempts)

</details>
