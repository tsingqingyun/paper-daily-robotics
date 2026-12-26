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
url: "https://arxiv.org/abs/2606.17598"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 43
created: 2026-12-26
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# MuseVLA: Adaptive Multimodal Sensing for Robotic Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> MuseVLA 让机器人先决定该用什么传感器、测哪个对象，再把测量结果整理成能与相机画面对应的图像，据此执行动作。这样，机器人就有机会处理仅凭外观无法判断的温度、声音和隐藏物体。

## 问题

假设桌上有两个外观一样的杯子，任务要求拿走较热的那个。只看 RGB 画面的策略可能连判断依据都没有，增加视觉训练数据也无法保证补上缺失的温度信息。接入更多传感器又带来两个具体困难，模型要理解格式各异的读数，训练时还要承担同步采集多种信号的成本。

### 用一个例子理解

理解用例（非论文实验）：指令是“把较凉的杯子递给我”。机器人看到两只杯子，选择测温并把目标指向这两只杯子，得到能区分各自温度的图像，再选中较凉的一只并生成抓取动作。

## 创新点或方法

MuseVLA 把额外感知设计成按需调用的工具。执行任务时，模型先根据指令和画面生成传感器标记及目标描述，决定调用哪种设备、关注什么对象。专门的处理程序把读数转换成与当前场景对应的传感器图像，主模型再结合这些信息生成动作。这样，接入不同设备时可以把读数处理留在主模型之外。训练数据方面，作者给已有 RGB 视频合成配套的传感器图像。摘要未交代合成依据、调用决策的监督方式或真实数据占比。

### 方法如何工作

1. 读入指令和 RGB 画面，判断完成任务还需要哪种物理信息。
2. 生成传感器标记和目标描述，让设备选择与测量对象都有明确依据。
3. 把选定设备的读数转成与场景对应的图像，使主模型能够结合视觉内容解释读数。
4. 根据补充后的观测生成操作动作。摘要未说明一次任务中能否多次调用设备。

### 必要术语

- 传感器标记：表示要调用哪种设备的符号；在本文中负责选择感知方式。
- Grounded sensor image：能把传感器读数与具体场景或对象对应起来的图像；在本文中统一不同设备的输出。
- 零样本：不针对测试任务追加训练就直接执行；这里用于考察学到的感知方式能否用于新任务。

## 证据

摘要报告了真机灵巧手实验，涵盖按温度抓取放置、循声寻找物体、借助雷达取回隐藏物体。平均成功率为 80.6%，作者报告显著优于纯 RGB 和多传感器 VLA 基线。摘要还称未见任务上的零样本表现较强，但未给出各基线分数、分任务成绩或零样本成功率，无法判断哪类感知贡献最大。

## 局限

真机结果说明整套方法能工作，但尚不能把收益单独归给按需调用。我会核查对照组是否使用相同设备和训练数据，以及选错传感器、测错对象后能否重新判断。

- **判断**：值得细读传感器调用和数据合成两部分，尤其要弄清合成读数如何保持与真实物体的对应关系。

## 研究关联

当任务只在部分时刻需要额外信息时，可以把“现在缺什么证据、该测哪里”纳入动作决策。尤其值得借鉴的是统一读数的表达形式，让主模型能沿用已有的视觉处理能力。

### 下一步读哪里

先查目标描述怎样定位到实际测量对象，再看声音、温度和雷达读数分别怎样转成图像。最后对照真实采集与合成数据的消融实验，核查未见任务究竟换了物体、指令还是感知与动作的组合。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：43
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/MuseVLA Adaptive Multimodal Sensing for Robotic Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2606.17598v3 Announce Type: replace-cross Abstract: Humans use diverse senses to interact with the world, while most Vision-Language-Action (VLA) models for robotics rely solely on RGB observations. This limits their ability to perceive physical properties that are difficult or impossible to infer from RGB cameras, such as temperature, sound, or radar response. We present MuseVLA, an adaptive multimodal sensing VLA model that integrates novel sensors as on-demand tools for robotic manipulation. Given a task instruction and visual context, MuseVLA first generates a sensor token and target description that select the sensing modality to invoke and what to attend to, analogous to a tool call with arguments. It then converts the selected sensor measurement into a grounded sensor image, a unified intermediate representation that encodes heterogeneous readings for multimodal fusion and action generation. This design decouples sensor-specific processing from the VLA backbone, enabling efficient integration of diverse modalities. To reduce costly multisensory data collection, our data synthesis pipeline augments existing RGB videos with grounded sensor images for generalization to unseen sensor-guided tasks. We evaluate MuseVLA on a real-world robot across challenging dexterous hand manipulation tasks that require multimodal sensing inputs, including temperature-guided pick-and-place, audio-driven object search, and radar-assisted hidden object retrieval. MuseVLA achieves 80.6% success rate on average, outperforming RGB-only and multisensory VLA baselines significantly, and exhibits strong zero-shot capabilities on unseen tasks. The project page is available at https://microsoft.github.io/MuseVLA/.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2606.17598
- Authors: Xingyuming Liu, Ruichun Ma, Heyu Guo, Qixiu Li, Qingwen Yang, Lin Luo, Shiqi Jiang, Chenren Xu, Jiaolong Yang, Baining Guo
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
