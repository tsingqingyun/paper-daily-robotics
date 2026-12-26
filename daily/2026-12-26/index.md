---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: abstract
created: 2026-12-26
---

# 2026-12-26 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先看一个问题：机器人换了环境、物体位置或感知条件之后，怎样才能继续做对动作？建议先读 GRAM，理解为什么给模型更多几何信息，它仍可能走捷径。再读 SplatWorlds，看怎样用同一批操作轨迹低成本地制造环境变化。如果更关心机器人如何获取相机看不到的信息，优先读 MuseVLA，它把选择传感器也变成了策略需要学习的决策。
> **趋势**：前五篇的共同线索：这组论文里有一个共同思路，把影响动作的因素拆开处理。MuseVLA 分开选择传感器与解释读数，SplatWorlds 分开静态环境与动态交互，GRAM 分开描述物体几何与建立物体关系。这样做也让实验更容易追问，机器人究竟在哪一种变化下出了错。

- **规模**：1933 个候选 → 24 篇入选；回填 0 篇
- **主题**：具身智能评测与基准 21、多模态基础模型 17、世界模型 12、视觉语言动作模型 VLA 12、智能体 Agent 10、机器人学习 9、Sim2Real 3
- **源异常**：3
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [MuseVLA: Adaptive Multimodal Sensing for Robotic Manipulation](items/MuseVLA%20Adaptive%20Multimodal%20Sensing%20for%20Robotic%20Manipulation.md)

> MuseVLA 让机器人先决定该用什么传感器、测哪个对象，再把测量结果整理成能与相机画面对应的图像，据此执行动作。这样，机器人就有机会处理仅凭外观无法判断的温度、声音和隐藏物体。

- **能借鉴什么**：当任务只在部分时刻需要额外信息时，可以把“现在缺什么证据、该测哪里”纳入动作决策。尤其值得借鉴的是统一读数的表达形式，让主模型能沿用已有的视觉处理能力。
- **值得读吗**：值得细读传感器调用和数据合成两部分，尤其要弄清合成读数如何保持与真实物体的对应关系。

<details><summary>实验依据</summary>

摘要报告了真机灵巧手实验，涵盖按温度抓取放置、循声寻找物体、借助雷达取回隐藏物体。平均成功率为 80.6%，作者报告显著优于纯 RGB 和多传感器 VLA 基线。摘要还称未见任务上的零样本表现较强，但未给出各基线分数、分任务成绩或零样本成功率，无法判断哪类感知贡献最大。

</details>

### 2. [SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation](items/SplatWorlds%20Scaling%20Visual%20Environment%20Diversity%20with%203D%20Gaussian%20Splatting%20Worl.md)

> SplatWorlds 把机器人与物体的交互记录下来，再把同一段交互放进许多不同的三维场景。最省钱的地方在于，换一个视觉环境时，可以复用已经采集好的操作过程。

- **能借鉴什么**：如果手头已有可靠的操作演示，但背景过于单一，可以先判断哪些场景变化不影响接触过程。把这部分变化放到离线数据生成阶段，一段演示就能覆盖更多视觉条件。
- **值得读吗**：值得精读离线重组和计时口径，能否复用交互、前期成本能否摊薄，直接决定这套方法适不适合迁移。

<details><summary>实验依据</summary>

摘要报告，单张 H20 上离线重组每个样本耗时 3.2 秒，相比二维世界模型 Cosmos 3，新增样本的生成速度为其 2,076.8 倍。SplatWorlds-1K 包含 1,116 个操作环境。在来自四种未见环境来源的基准上，使用该数据训练的 π₀.₅ 平均成功率为 82.7%，最佳 RoboSplat 设置为 72.4%。另在有限真机数据条件下，加入合成数据后真机成功率从 72.2% 升至 91.1%。两组成绩对应不同评测。

</details>

### 3. [GRAM: Geometric Relational Action Model for Robotic Manipulation](items/GRAM%20Geometric%20Relational%20Action%20Model%20for%20Robotic%20Manipulation.md)

> GRAM 让机器人分别描述要操作的物体和交互对象的几何特征，再根据两者的空间关系提出候选动作。它想解决一个容易被忽略的问题：即使给了模型几何信息，模型也可能继续凭熟悉的目标画面猜动作。

- **能借鉴什么**：给策略增加深度或三维特征后，如果换位置仍然失败，可以检查模型是否有一步必须把物体间关系转成动作。也可以固定物体外观、只改变相对位置，观察候选动作是否随之改变。
- **值得读吗**：值得优先细读关系如何变成候选动作，以及 RoboCasa-Geom 怎样设计位置变化，这两处最能帮助判断策略到底学会了什么。

<details><summary>实验依据</summary>

摘要称 GRAM 在 RoboCasa GR1 Tabletop、其分布外变体及新建的 RoboCasa-Geom 上表现领先。后者控制横向位置、深度和高度，考察范围内插值、范围外外推、新组合和新关系。作者还在真实 IRON 人形机器人上验证了空间推理能力。摘要没有给出具体指标值、基线名称、各类变化下的成绩或真机试验次数，因此只能确认作者报告的表现方向，不能估计优势大小。

</details>

### 4. [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](items/ORIGIN-0%20Embracing%20Action-Centric%20Physical%20AI%20Pretraining.md)

> ORIGIN-0 用 RAW 学习让模型预测交互接下来会变成什么内部状态，同时只把动作解码成实际输出，省去生成未来画面的步骤。它尝试用同一个训练目标学习感知、环境变化和控制。

- **能借鉴什么**：如果最终需要的是控制指令，可以先问预测未来时必须保留哪些信息。把预测目标设成内部状态，有机会把像素重建的负担拿掉。关键检验是，这些状态能否保留接触变化、距离和运动趋势等影响决策的细节。
- **值得读吗**：建议先读训练目标和跨领域消融，再决定是否深挖 WoT。摘要给出了清楚的研究方向，性能主张还缺可比较的数字。

<details><summary>实验依据</summary>

摘要报告，ORIGIN-0 约有 10 亿参数，使用 28,000 小时的驾驶、操作、导航及第一视角数据，从头开始单阶段训练，未使用知识蒸馏。作者称它在自动驾驶和具身任务的多领域基准上达到前沿水平，但未列出基准名称、对比模型、指标、成绩或真机与仿真划分。现有材料能说明训练规模和覆盖领域，无法量化跨领域迁移收益。

</details>

### 5. [Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space](items/Spatial%20Coding%20First%20Exam%20Evaluating%20Native%20Spatial%20Coding%20of%20VLMs%20in%20Metric%20Spa.md)

> Spatial Coding First Exam 要求视觉语言模型把看到的场景写成能运行、尺寸有实际单位的三维程序。它还追问，按这个重建场景规划的动作，放回原来的环境还能不能成功。

- **能借鉴什么**：评估空间理解时，可以让模型交付一个能实际运行的场景，再用同一套规划器测试它。这样既能检查尺寸估计，也能发现哪些看起来很小的误差会让抓取或避障失败。
- **值得读吗**：值得细读从重建到执行的评测设计，尤其是如何让几何误差和操作失败对应起来。单看深度排名容易错过这篇最有用的部分。

<details><summary>实验依据</summary>

摘要报告，在六个数据集上，仅输入单张未标定 RGB 图像的 GPT-6.3 Astra，在宏平均 AbsRel 和 δ₁ 两项深度指标上均优于受测的五个专用深度模型。在驾驶、室内和桌面三个仿真领域，深度辅助重建相较纯 RGB 重建降低了平均几何误差，并提高了汇总任务成功率。真实机器人实验还展示了在重建场景中规划的轨迹能转移到实体操作。摘要未给出具体分数、真机成功率或语义与外观成绩。

</details>

## 扫读 7 篇

- [MoRA-World: A World Robots Can Practice In](items/MoRA-World%20A%20World%20Robots%20Can%20Practice%20In.md) — MoRA-World 把三维仿真和视频生成结合起来，让机器人在虚拟环境中练习。它最巧的地方是用 OMP 把一次示范变成能在多种布局下执行的任务程序，再给仿真验证过的动作配上逼真的视觉观测。
- [AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation](items/AWKN-Mark%20A%20Stage-Level%20Benchmark%20for%20Whole-Body%20Humanoid%20Loco-Manipulation%20with.md) — AWKN-Mark 把人形机器人的长任务拆成连续计分的阶段，让两个都没完成任务的策略也能分出差别。它还用真机结果检查仿真能否选出表现更好的策略。
- [DFM-VLA: Iterative Action Refinement for Robot Manipulation via Discrete Flow Matching](items/DFM-VLA%20Iterative%20Action%20Refinement%20for%20Robot%20Manipulation%20via%20Discrete%20Flow%20Mat.md) — DFM-VLA 让机器人在生成动作时反复修改已经选过的动作符号。它用离散流匹配更新整段动作的概率分布，让后续推理有机会纠正早期判断。
- [Lift3D-VLA: Lifting VLA Models to 3D Geometry and Dynamics-Aware Manipulation](items/Lift3D-VLA%20Lifting%20VLA%20Models%20to%203D%20Geometry%20and%20Dynamics-Aware%20Manipulation.md) — Lift3D-VLA 让已有的二维视觉编码器直接看懂图像和三维点云，再通过重建当前形状、预测未来形状来学习物体怎样变化。它还让语言模型的多个层共同预测一段连续动作。
- [WAM Beats VLA on Most Tasks in a Controlled Comparison](items/WAM%20Beats%20VLA%20on%20Most%20Tasks%20in%20a%20Controlled%20Comparison.md) — WAM vs VLA 尽量统一动作预测模块、机器人数据和训练安排，比较视频模型与视觉语言模型谁更会控制机器人。最值得注意的是，W-WAM 训练时学习预测未来画面，部署时只看当前观测就能直接出动作。
- [Generalizable VLA Finetuning via Representation Anchoring and Language-Action Alignment](items/Generalizable%20VLA%20Finetuning%20via%20Representation%20Anchoring%20and%20Language-Action%20Al.md) — 机器人跟着示范学动作，学着学着可能把原来认识物体、理解指令的能力丢了。Anchor-Align 一边让微调后的模型保留原有视觉语言表征，一边让它用语言说清当前应该往哪个方向动。
- [From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets](items/From%20Parts%20to%20Sim%20Bottom-Up%20Autoregressive%20Generation%20of%20Sim-Ready%203D%20Assets.md) — 生成一个看起来像抽屉柜的三维模型容易，让抽屉能在仿真里正确拉开更难。From Parts to Sim 把细小的几何零件和真正一起运动的刚体分开表示，再从零件出发生成运动结构和物理属性。

## 其余存档 12 篇

- [Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions](items/Rethinking%20Scene%20Graphs%20in%20the%20Foundation%20Model%20Era%20From%20Visual%20Relations%20to%20Wor.md) · 多模态基础模型 智能体 Agent 具身智能评测与基准
- [Blink: Efficient Egocentric Video Labeling for Robot Foundation Models](items/Blink%20Efficient%20Egocentric%20Video%20Labeling%20for%20Robot%20Foundation%20Models.md) · 多模态基础模型 视觉语言动作模型 VLA
- [Semi-Supervised Inverse Dynamics Models: Labeling Human Videos with Robot Actions](items/Semi-Supervised%20Inverse%20Dynamics%20Models%20Labeling%20Human%20Videos%20with%20Robot%20Actions.md) · 世界模型 机器人学习 具身智能评测与基准
- [QuickGameBench: Benchmarking AI Systems That See, Think, and Act in Realtime](items/QuickGameBench%20Benchmarking%20AI%20Systems%20That%20See%2C%20Think%2C%20and%20Act%20in%20Realtime.md) · 多模态基础模型 智能体 Agent 具身智能评测与基准
- [Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections](items/Self-Evolving%20Agentic%20Verification%20of%20Driving%20VLAs%20via%20Action-Level%20Prior%20Correc.md) · 多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- [HumanoidVLN: A Physics-Grounded Simulator and Benchmark for Vision-Language Navigation Across Diverse Humanoid Embodiments](items/HumanoidVLN%20A%20Physics-Grounded%20Simulator%20and%20Benchmark%20for%20Vision-Language%20Navig.md) · 多模态基础模型 智能体 Agent 世界模型 机器人学习 Sim2Real 具身智能评测与基准
- [AffordanceWAM: Affordance-Aware Joint World-Action Modeling for Robot Manipulation](items/AffordanceWAM%20Affordance-Aware%20Joint%20World-Action%20Modeling%20for%20Robot%20Manipulatio.md) · 多模态基础模型 视觉语言动作模型 VLA
- [InpaintTrace: An Object-Level Benchmark for Inpainting Localization Across Time](items/InpaintTrace%20An%20Object-Level%20Benchmark%20for%20Inpainting%20Localization%20Across%20Time.md) · 具身智能评测与基准
- [Driving-OPD: Learning Complementary Driving Experts with Reward Variance-Aware RL and On-Policy Distillation](items/Driving-OPD%20Learning%20Complementary%20Driving%20Experts%20with%20Reward%20Variance-Aware%20RL.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models](items/DreamTamer%20From%20Lucky%20Samples%20to%20Reliable%20Futures%20in%20Action%20Conditioned%20World%20Mo.md) · 智能体 Agent 世界模型 机器人学习 具身智能评测与基准
- [RoboStressBench: Benchmarking VLM Robustness to Physical Visual Stress in Embodied Scenes](items/RoboStressBench%20Benchmarking%20VLM%20Robustness%20to%20Physical%20Visual%20Stress%20in%20Embodie.md) · 多模态基础模型 智能体 Agent 具身智能评测与基准
- [MDMR-Bench: A Multi-Dimensional Benchmark for Multi-Reference Image Generation](items/MDMR-Bench%20A%20Multi-Dimensional%20Benchmark%20for%20Multi-Reference%20Image%20Generation.md) · 具身智能评测与基准

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：1933
- 入选条目：24
- 回填已见条目：0
- 最高分论文：MuseVLA: Adaptive Multimodal Sensing for Robotic Manipulation
- 最高分论文发布时间：Fri, 25 Dec 2026 00:00:00 -0500
- 主要技术对象分类：具身智能评测与基准 21、多模态基础模型 17、世界模型 12、视觉语言动作模型 VLA 12、智能体 Agent 10、机器人学习 9、Sim2Real 3
- 信息源错误：2
- 自动恢复信息源：1

### 自动恢复信息源

- arXiv Daily - Frontier Embodied AI Robotics Papers: primary failed: Remote end closed connection without response (after 1 attempts); recovered via 1/4 configured fallback feeds; fallback errors: https://rss.arxiv.org/rss/cs.RO: IncompleteRead(261446 bytes read, 33598 more expected) (after 2 attempts) | https://rss.arxiv.org/rss/cs.AI: IncompleteRead(797696 bytes read, 73114 more expected) (after 2 attempts) | https://rss.arxiv.org/rss/cs.LG: IncompleteRead(732160 bytes read, 48409 more expected) (after 2 attempts)

### 信息源错误

- Google DeepMind Blog: not well-formed (invalid token): line 1, column 0 (after 3 attempts)
- MIT Technology Review AI: IncompleteRead(65536 bytes read) (after 3 attempts)

</details>
