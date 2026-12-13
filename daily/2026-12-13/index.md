---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: mixed
created: 2026-12-13
---

# 2026-12-13 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先看机器人怎样把任务意图变成可执行动作，以及该在哪一步处理误差。想做跨硬件复用，先读 CanonMimic，固定训练机体和网络的对照能看出统一接口带来了多少收益。想让语言模型参与抓取，读 ReasonGrasp，看模型如何在几何模块给出的选项里落实任务约束。想判断多采样值不值，读 MIRAI，把连续任务的完成数和每段动作的推理延迟一起看。
> **趋势**：前五篇的共同线索：这组论文都在改造决策前的信息，但处理的是不同的瓶颈。CanonMimic 统一跨机体的物理含义，ReasonGrasp 把语义判断限制在可见的抓取候选上，SafeHive 找回当前画面之外的历史风险，MIRAI 和 CDO 则分别在潜在动作空间和条件空间处理多种可能性。

- **规模**：2666 个候选 → 24 篇入选；回填 0 篇
- **主题**：具身智能评测与基准 12、世界模型 11、智能体 Agent 10、多模态基础模型 8、机器人学习 8、视觉语言动作模型 VLA 3、AI 核心知识地图 1
- **源异常**：0
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids](items/CanonMimic%20A%20Canonical%20Interface%20for%20Zero-Shot%20Motion%20Tracking%20on%20Unseen%20Humanoi.md)

> CanonMimic 让同一个控制器在没训练过的人形机器人上跟踪全身动作。它先统一各机器人的观测和指令含义，再用真实机型的模型与生成机体训练策略，让策略根据身体参数调整动作。

- **能借鉴什么**：做跨硬件控制时，可以先问同一个输入值或输出值在各平台上是否触发同一种物理变化。能靠规则消除的差异可以在训练前处理，再把生成数据用在质量、执行器和关节拓扑这些确实需要策略适应的地方。
- **值得读吗**：值得读到接口规则和固定机体、固定网络的消融，因为这两处能解释跨机体提升从哪里来。

<details><summary>实验依据</summary>

仿真中，16 个训练未见机体各跟踪 9,049 段留出动作，以骨盆高度和倾斜是否越过阈值判定失败 [S32](https://arxiv.org/html/2612.17317v1#S4.T2)[S36](https://arxiv.org/html/2612.17317v1#S5.SS1.p1.1) [S37](https://arxiv.org/html/2612.17317v1#S5.SS1.p2.1) [S38](https://arxiv.org/html/2612.17317v1#S5.SS1.p3.1)。在相同训练流程中，MorphMimic 网络只用模板机体时通过率为 53.4%，加入生成机体后为 69.9%，再统一接口后为 90.2%，换成完整 CanonMimic 后为 94.4% [S10](https://arxiv.org/html/2612.17317v1#S1.p8.1)[S40](https://arxiv.org/html/2612.17317v1#S5.SS1.p5.1) [S41](https://arxiv.org/html/2612.17317v1#S5.SS2.p1.1)。固定作者网络和机体，只改接口时，未参与开发的测试组从 87.6% 升到 92.3%。这支持接口在该配置下有独立贡献，也显示全部未见机体的汇总收益不能照搬到测试组 [S37](https://arxiv.org/html/2612.17317v1#S5.SS1.p2.1)[S43](https://arxiv.org/html/2612.17317v1#S5.SS3.p2.1)。

</details>

### 2. [ReasonGrasp: Grounded Vision-Language Reasoning for Constraint-Aware and Multi-Stage Task-Oriented Grasping](items/ReasonGrasp%20Grounded%20Vision-Language%20Reasoning%20for%20Constraint-Aware%20and%20Multi-St.md)

> ReasonGrasp 让机器人按接下来的用途选抓法，还能判断是否得先清障。几何模块先生成抓取候选，视觉语言模型看着叠在原图上的候选筛选，必要时再由稳定性模型排序。

- **能借鉴什么**：如果语言能说清该避开什么部位，而定位必须精确，可以把模型的输出改成对可检查候选的取舍。这样，失败后就能分别查几何模块有没有给出合适选项、语言模型有没有把它误删，以及夹取最终有没有滑落。
- **值得读吗**：值得读到候选如何画进图里以及逐阶段消融，这才能判断它在降低定位错误、语义误判和执行失败上各做了什么。

<details><summary>实验依据</summary>

摘要报告 88 个离线实例和 124 次独立真机试验，平台是自建六自由度 Delta 并联机器人。标准抓取的感知与真机执行成功率为 90% 和 82%，带约束时为 87.5% 和 83.33%，需要前置操作时为 91.67% 和 75.00%。感知候选由专家评定，但节选未给全判据 [S28](https://arxiv.org/html/2612.16436v1#S4.SS4.p1.1)。标准场景选题对齐 FoundationGrasp [S22](https://arxiv.org/html/2612.16436v1#S4.I1.i1)，[S29](https://arxiv.org/html/2612.16436v1#S5.SS1.p4.1) 也提到逐阶段对照，但所给材料缺各架构的具体成绩和各类真机试验分母，因此能确认这套流程在所测任务上实际运行过，尚难量化候选叠图本身减少了多少错误。

</details>

### 3. [Spatially-Grounded Lifelong Memory for Safe Task Planning of Embodied Agents](items/Spatially-Grounded%20Lifelong%20Memory%20for%20Safe%20Task%20Planning%20of%20Embodied%20Agents.md)

> SafeHive 让机器人在连续做任务时，记住眼下看不见的风险。它把物体和关系挂到空间地标上，执行前按计划查找相关记忆，发现风险就把理由交给规划模型重排动作。

- **能借鉴什么**：若风险来自先前发生过的事，值得保留能定位、也能随动作更新的物体关系。评估时应单独统计同一次执行里既完成任务又满足安全条件的比例，否则总体完成率和违规率可能掩盖两种结果是否出现在同一批执行中。
- **值得读吗**：值得读到关系怎样随动作更新，以及洗衣任务的三条指标曲线，因为它们分别决定方法能记住什么、改进算不算安全完成。

<details><summary>实验依据</summary>

仿真把 IS-Bench 改成第一视角 RGB-D 的连续任务，三种场景各报告十次运行的结果。相对 Base、CoT、SaP 和去掉图记忆的版本，SafeHive 在三个场景的最终完成率和安全完成率最高，违规率最低。比如洗衣序列中，SafeHive 与 SaP 的完成率约为 69% 对 55%，违规率约为 11% 对 22%，安全完成率却只差约两个百分点 [S17](https://arxiv.org/html/2612.16165v1#S5.SS1.SSS1.p1.1) [S18](https://arxiv.org/html/2612.16165v1#S5.F4) [S19](https://arxiv.org/html/2612.16165v1#S5.SS2.p1.1)[S23](https://arxiv.org/html/2612.16165v1#S5.SS2.p4.1)。十次真机运行的汇总中，其他方法的安全完成率在任务 2 后停滞，SafeHive 到任务 5 仍有新增安全完成 [S22](https://arxiv.org/html/2612.16165v1#S5.F5)[S25](https://arxiv.org/html/2612.16165v1#S5.SS3.p1.1)。这些对照支持记忆在所测任务链中有用，收益大小随任务而变。

</details>

### 4. [Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models](items/Think%20Like%20Doctor%20Strange%20Marginalizing%20over%20Imagined%20Futures%20in%20Latent%20World-Ac.md)

> MIRAI 用不带动作标签的视频预训练，再用带动作标签的示教学会控制机器人。执行时它预测多个可能的未来，把每个未来转成潜在动作，选出与其他候选平均最接近的那个来生成连续控制指令。

- **能借鉴什么**：如果视觉上的多个合理未来对应相近的下一步动作，可以先把未来投影到动作空间，再看哪些动作彼此一致。这样既容许画面细节不同，又能减少一次异常预测对控制的影响。它尤其适合能容忍额外推理时间的决策。
- **值得读吗**：值得精读推理时的候选选择与单未来对照，尤其是 CALVIN 的收益能否抵得上实际控制周期里的延迟。

<details><summary>实验依据</summary>

仿真 LIBERO 四套任务平均成功率为 98.8%，对比 π₀.₅ 的 96.9% 和 LingBot-VA 的 98.5% [S26](https://arxiv.org/html/2612.16972v1#S4.T1) [S27](https://arxiv.org/html/2612.16972v1#S4.T1.8)。无需额外微调的 LIBERO-Plus 达 79.3%，十个未来比单未来提高 1.6 个百分点 [S28](https://arxiv.org/html/2612.16972v1#S4.SS1.SSS0.Px2.p1.1) [S29](https://arxiv.org/html/2612.16972v1#S4.T2) [S30](https://arxiv.org/html/2612.16972v1#S4.T2.11)。CALVIN ABC→D 中，多未来把平均连续完成数从 3.73 提到 4.34，VPP 为 4.33 [S1](https://arxiv.org/html/2612.16972v1#abstract1.1)[S32](https://arxiv.org/html/2612.16972v1#S4.T3) [S33](https://arxiv.org/html/2612.16972v1#S4.T3.8.1)。摘要还报告 PiPER 机械臂六项操作平均成功率 85.0% [S7](https://arxiv.org/html/2612.16972v1#S1.p6.1)[S34](https://arxiv.org/html/2612.16972v1#S4.SS2.p1.1)，节选未提供逐项真机基线。单未来对照直接检验了多采样的收益，跨模型排名则反映整套系统的表现。

</details>

### 5. [CDO: Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Generation](items/CDO%20Conditioning%20Deformation%20Operators%20for%20Adaptive%20Multi-Task%20Trajectory%20Genera.md)

> CDO 只用分开的单任务轨迹训练，就让同一个生成器在执行时交织探索、导航和动态避障。它根据场景连续调整送入生成器的条件，使绕障时也能保留原来的导航目标。

- **能借鉴什么**：当不同技能可以共享同一种轨迹输出、冲突又集中在局部决策时，可以从条件表示入手学组合。评估时同时看无碰撞到达的目标数与碰撞率，能区分真正边走边躲和主要靠少走来降低碰撞。
- **值得读吗**：值得读到分布外消融和真机设置，可据此判断输入调制在什么难度范围内有用，以及实机结果依赖怎样的状态估计。

<details><summary>实验依据</summary>

标准仿真中，机器人在连续探索并前往刷新的目标时要避让静态和动态障碍。对比离线、扩散、在线和分层 RL 基线，CDO 五种子平均成功率为 94.9%，无碰撞到达目标数为 3.96，EDMP 为 3.61。CDO 的静态和动态碰撞率分别为 3.4% 和 2.0% [S27](https://arxiv.org/html/2612.16581v1#Sx5.T1.1) [S28](https://arxiv.org/html/2612.16581v1#Sx5.T1) [S29](https://arxiv.org/html/2612.16581v1#Sx5.T2.1) [S30](https://arxiv.org/html/2612.16581v1#Sx5.T2) [S31](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p1.1) [S32](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p2.1) [S33](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p3.1) [S34](https://arxiv.org/html/2612.16581v1#Sx5.SSx2.p1.1)。最难的分布外条件下，完整模型成功率为 55.0%，去掉算子后为 40.4%，支持算子在该实验中的贡献 [S29](https://arxiv.org/html/2612.16581v1#Sx5.T2.1) [S30](https://arxiv.org/html/2612.16581v1#Sx5.T2)。真机无需测试时调参，动捕场四类场景共 40 次成功 38 次，车库另展示了依靠机载估计连续到达目标，节选未给车库汇总成功率 [S32](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p2.1)[S35](https://arxiv.org/html/2612.16581v1#Sx5.SSx2.p4.1) [S36](https://arxiv.org/html/2612.16581v1#Sx5.F4) [S37](https://arxiv.org/html/2612.16581v1#Sx5.T3.1)。

</details>

## 扫读 7 篇

- [Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent](items/Unified-RUA%20Unifying%20Multimodal%20Reasoning%20and%20Continuous%20Trajectory%20Generation%20i.md) — Unified-RUA 让同一个视觉语言模型决定是立即行动，还是先推理、调用工具。需要行动时，它借用冻结语言输出层中的专用词表，一次前向就解出一段连续轨迹。
- [Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation](items/Warp%20Your%20View%2C%20Rethink%20Your%20Action%20Geometry-Predictive%20VLA%20for%20Fine-Grained%20UAV.md) — WarpGeo-VLA 先草拟无人机下一段动作，再用当前图像和深度推算照此飞行会看到什么。模型一边预测候选视角的深度，一边根据预测修正动作。
- [SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering](items/SEAL%20An%20Auditable%20Evidence-Bottleneck%20Pipeline%20for%20Surgical%20Video%20Question%20Answe.md) — SEAL 在回答手术视频问题之前，先把与问题有关的证据整理成可检查的提示。回答模型同时看原视频和这份提示。
- [What to Follow in In-Context Imitation Learning](items/What%20to%20Follow%20in%20In-Context%20Imitation%20Learning.md) — OPTIC 把机器人示范里的物体线索和位置线索故意拆开，检查模仿策略到底跟哪一个。所测策略在两种线索共同出现的训练设定下更倾向跟位置，改变训练配对会改变这种倾向。
- [Preserving Open-Vocabulary Semantics in Binary Head One-Stage Detectors](items/Preserving%20Open-Vocabulary%20Semantics%20in%20Binary%20Head%20One-Stage%20Detectors.md) — DASH 把单阶段开放词汇检测头做轻，并在训练时把物体裁剪图的语义教给检测头实际读取的图像位置。它的二值版本 BiDASH 在手机上加快了检测头运算，同时减少了新类别识别的损失。
- [NeuSOGA2.5D: Multi-View Neuro-Symbolic Implicit Geometric Abstraction](items/NeuSOGA2.5D%20Multi-View%20Neuro-Symbolic%20Implicit%20Geometric%20Abstraction.md) — NeuSOGA2.5D 用少量已标定的视图重建封闭三维实体。它先从各视图的深度中找出外轮廓和孔，再用限制过冲的样条拟合深度，把这些边界写成可直接求值的多项式表示。
- [Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance](items/Training-Free%20Agent-Object%20Interaction%20Video%20Generation%20via%20Target%20Grounding%20and.md) — AMG 和 BLG 让冻结的图生视频模型从一张图生成指定物体的交互。AMG 在生成早期引导模型找对目标，BLG 再调节运动信号，让接触和操纵更可能持续下去。

## 其余存档 12 篇

- [Code as Pixels: Language Model Programs for Better Image Diffusion](items/Code%20as%20Pixels%20Language%20Model%20Programs%20for%20Better%20Image%20Diffusion.md) · 多模态基础模型 智能体 Agent 具身智能评测与基准
- [DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](items/DriveVerse%20Agentic%20Driving%20World%20Modeling%20for%20Generation%2C%20Simulation%20and%20Evaluat.md) · 多模态基础模型 智能体 Agent 世界模型 具身智能评测与基准
- [STARFlow Policy: Learning Robot Actions with Normalizing Flows](items/STARFlow%20Policy%20Learning%20Robot%20Actions%20with%20Normalizing%20Flows.md) · 机器人学习
- [Live Imitation: Robot Learning in Minutes](items/Live%20Imitation%20Robot%20Learning%20in%20Minutes.md) · 机器人学习
- [PhysHow: Grounding Procedural Knowledge into Physical Experience](items/PhysHow%20Grounding%20Procedural%20Knowledge%20into%20Physical%20Experience.md) · 智能体 Agent 世界模型 机器人学习 具身智能评测与基准
- [PhAIL: Real-Robot Policy Benchmarking from First Principles](items/PhAIL%20Real-Robot%20Policy%20Benchmarking%20from%20First%20Principles.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [AssetWeave: Closing the Asset-to-Data Loop for Contact-Rich Robot Learning](items/AssetWeave%20Closing%20the%20Asset-to-Data%20Loop%20for%20Contact-Rich%20Robot%20Learning.md) · 智能体 Agent 世界模型 机器人学习
- [REVEAL: Agentic In-Hand Manipulation for Visual Exploration](items/REVEAL%20Agentic%20In-Hand%20Manipulation%20for%20Visual%20Exploration.md) · 智能体 Agent
- [BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion](items/BriLL%20Bridging%20the%20Perception%20Gap%20in%20LiDAR%20Height%20Maps%20for%20Humanoid%20Locomotion.md) · 世界模型 具身智能评测与基准
- [Asynchronous Sim-Real Co-training for On-Policy Robot Learning with Limited Real Hardware](items/Asynchronous%20Sim-Real%20Co-training%20for%20On-Policy%20Robot%20Learning%20with%20Limited%20Real.md) · 世界模型 机器人学习
- [Kinematic Modeling of Bio-Inspired Hybrid Gough-Stewart Manipulator via Deep-Learning Methods](items/Kinematic%20Modeling%20of%20Bio-Inspired%20Hybrid%20Gough-Stewart%20Manipulator%20via%20Deep-Lea.md) · AI 核心知识地图
- [Equations, Not Networks: LLM-Written Robot Models for Data-Efficient Control from One Video](items/Equations%2C%20Not%20Networks%20LLM-Written%20Robot%20Models%20for%20Data-Efficient%20Control%20from.md) · 智能体 Agent 世界模型 机器人学习 具身智能评测与基准

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：2666
- 入选条目：24
- 回填已见条目：0
- 最高分论文：CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids
- 最高分论文发布时间：2026-12-10T18:57:20Z
- 主要技术对象分类：具身智能评测与基准 12、世界模型 11、智能体 Agent 10、多模态基础模型 8、机器人学习 8、视觉语言动作模型 VLA 3、AI 核心知识地图 1
- 信息源错误：0
- 自动恢复信息源：0

</details>
