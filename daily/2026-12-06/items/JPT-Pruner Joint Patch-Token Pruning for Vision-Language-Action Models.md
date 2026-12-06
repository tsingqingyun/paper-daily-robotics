---
type: update-item
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: abstract
explanation_version: teaching-v1
reading_status: skimmed
needs_fulltext: true
summary_method: codex-abstract-explanatory
source: "arXiv Daily - Frontier Embodied AI Robotics Papers"
url: "https://arxiv.org/abs/2612.05108v1"
published: "2026-12-03T06:56:23Z"
age_days: 2
score: 37
created: 2026-12-06
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> JPT-Pruner 用上一帧的注意力预测当前帧哪里值得算，分别在视觉编码前删图像块、在语言模型前删视觉 token。它可以直接用在已有 VLA 上，无需重新训练。

## 问题

机器人每次根据相机画面决定动作时，视觉编码器先处理图像块，语言模型再处理视觉 token。提前删块能省掉编码计算，却可能在模型看清之前丢掉关键细节。等编码完再删 token，通常更能保住任务表现，但编码开销已经付掉了。

### 用一个例子理解

理解用例（非论文实验）：机械臂对准杯柄时，上一轮注意力集中在杯柄边缘。视角稍微移动后，系统在新画面中找到对应区域，保留附近图像块做编码，再筛一次送入语言模型的视觉 token，最后由原策略给出下一步对准动作。

## 创新点或方法

如果先完整跑一遍当前画面来找重要区域，就会抵消一部分剪枝收益。JPT-Pruner 在推理时拿到上一轮已有的语言模型注意力，用跨观测视觉匹配把重要性转到当前画面，再分别决定编码前保留多少图像块、进语言模型前保留多少 token。两个预算独立设置，因此可以按实际瓶颈选择剪哪一级。摘要未说明首帧如何处理，也未交代匹配算法。

### 方法如何工作

1. 取上一轮语言模型的注意力图，得到上一画面中可用于筛选的区域重要性。
2. 匹配相邻观测中的视觉内容，把重要性转到当前画面，避免为评分额外跑一次完整推理。
3. 按图像块预算筛选当前输入，让视觉编码器少处理一些内容。
4. 按独立的 token 预算筛选编码输出，再由原 VLA 给出动作。

### 必要术语

- 图像块：把画面切出的局部区域；在本文中可以在视觉编码前删掉。
- 视觉 token：模型用来表示视觉内容的向量；在本文中可在进语言模型前再筛一轮。

## 证据

摘要报告，在 π₀.₅ 的四组 LIBERO 仿真任务上，相对未剪枝模型，仅剪 token 平均每回合节省 51.73% FLOPs，成功率下降 0.02 个百分点。仅剪图像块的视觉编码开销最低，两级一起剪则让视觉编码开销接近减半，成功率下降 0.40 个百分点。全链路延迟也有改善，摘要未给幅度。另有 OpenVLA-OFT 和真机评测，摘要未给具体任务或数值。

## 局限

作者明确指出，编码前剪枝会损失信息。我会核查突然入镜的物体或遮挡解除时，上一帧的注意力是否来得及覆盖新线索。LIBERO 的节省幅度不能直接套用到实际机器人上。

- **判断**：如果你在给现有 VLA 降延迟，值得读到匹配算法和分段计时，确认收益能否覆盖匹配本身的开销。

## 研究关联

如果连续画面里决定动作的区域通常能对应上，上一次前向计算就能为下一次筛选输入。落地时可以先分段测延迟，再决定主要压缩视觉编码还是语言模型的输入。

### 下一步读哪里

先查首帧如何初始化，以及场景突变时如何补回被遗漏的区域。再看延迟是否计入匹配开销、各阶段分别花了多久，以及真机上同等成功率下每次决策能省多少时间。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：37
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/JPT-Pruner Joint Patch-Token Pruning for Vision-Language-Action Models.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Visual pruning in vision-language-action (VLA) models faces a trade-off: pruning patches before the visual encoder (VE) reduces encoding cost but causes information loss, whereas pruning tokens before the large language model (LLM) better preserves task performance but leaves VE computation unchanged. To balance these trade-offs, we propose JPT-Pruner, a training-free framework that jointly prunes patches before the VE and tokens before the LLM using independent retention budgets, without modifying the VLA architecture. Specifically, we use the LLM attention maps from the previous observation to predict the patch and token importance maps of the current observation through inter-observation visual matching. The predicted importance maps guide both patch and token pruning without extra full-token inference passes. On four LIBERO suites with $π_{0.5}$, JPT-Pruner (token-only) saves 51.73% of average per-episode FLOPs with a success rate (SR) drop of only 0.02 percentage points; JPT-Pruner (patch-only) achieves the lowest VE cost; and JPT-Pruner (joint) nearly halves the unpruned model's VE cost with an SR drop of 0.40 percentage points. Latency measurements confirm full-pipeline speedups. Further evaluations on OpenVLA-OFT and a real robotic platform support the applicability of our method across models and in real-world settings. Code will be publicly released.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05108v1
- Authors: Zhengxin Li, Chongzhen Tian, Hui Yuan, Longyue Qian, Tao Zhou, Jinglin Zhang
- Published: 2026-12-03T06:56:23Z
- Age days: 2

</details>
