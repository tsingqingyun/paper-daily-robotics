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
url: "https://arxiv.org/abs/2612.17346v1"
published: "2026-12-10T18:59:58Z"
age_days: 2
score: 27
created: 2026-12-13
concepts: ["多模态基础模型", "智能体 Agent", "具身智能评测与基准"]
---

# Code as Pixels: Language Model Programs for Better Image Diffusion

> [!summary] 这篇论文到底做了什么（基于摘要）
> Code as Pixels 在扩散生成途中让代码智能体直接检查和修改图像。文字、数量和位置可用像素编辑来约束，扩散模型接着只对改动区域去噪。

## 问题

一张图可以看起来很自然，标题却拼错，物件也可能少一个或放错位置。自然语言可以说清需求，但很难约束具体字形、数量和坐标。直接调内部潜变量或注意力也难精确落笔，因为这些表示会把位置、外观和内容混在一起。

### 用一个例子理解

理解用例（非论文实验）：输入一条海报指令，要求标题精确写成“开放日”，底部摆三个等距图标。中途解码发现漏了一个图标，代码按坐标补上并修正标题。然后重编码，对改动区继续去噪，输出后逐字检查标题并数图标。

## 创新点或方法

普通生成过程中，中间图像通常不作为可编辑的工作对象。Code as Pixels 在一个中间时刻取模型对最终干净图像的一步估计，解码成像素，交给代码智能体查看并修改。再把修改后的图像编码回去，只在修改区域继续去噪。代码负责精确落点，生成器负责把局部纳入图像。整个过程发生在推理阶段，无需微调。摘要未说明修改区域如何确定，以及去噪怎样保住代码画出的精确结构。

### 方法如何工作

1. 生成到中间时刻，从当前状态估计干净图像，得到可以解码检查的结果。
2. 把估计解码为像素，交给代码智能体检查具体文字、对象或布局并执行修改。
3. 把修改后的图像编码回生成器，只对改动区域继续去噪，限制修补范围。
4. 解码出图。需要继续编辑时可再执行一轮；摘要只说明到此，停止条件未交代。

### 必要术语

- 一步干净估计：模型用当前含噪状态给出的干净图像预测；本文借它在途中看见可编辑的图。
- 重编码：把编辑后的像素转回模型内部表示；它让修改能接回去噪流程。
- 编辑漂移：多轮修改后原本应保留的内容逐渐变样；它是本文多轮编辑结果关注的现象。

## 证据

摘要报告，单轮文生图在 7 项基准中的 6 项达到开源最佳，整体超过 Qwen-Image 和 Nano-Banana-Pro。编辑方面，摘要称在 3 轮内，冻结模型能做单轮和无漂移的多轮编辑，并超过 Nano-Banana-2 和 GPT-Image-2。继续增加推理计算后，冻结的 MiniMax-H3-Image 被报告超过 Nano-Banana-3。摘要未给各基准名称、指标、逐项得分或同等计算预算下的比较，因此排名适用于摘要所报告的评测配置。

## 局限

摘要把部分收益放在增加推理计算的设置下。我的待核查问题是每轮要执行多少代码、解码与重编码开销多大，以及小字和细线经过局部去噪后是否仍精确。多轮无漂移也要看保护区域的定义和测量办法。

- **判断**：值得读到重编码和局部去噪的交界处，那里决定代码画出的结构能保留多少，未编辑区域又能锁住多少。

## 研究关联

当要求能写成可检查的条件，例如一行文字的拼写或图标的数量，就可以先问这些条件在哪个表示里最容易核对和修正。像素能让人直接检查位置与形状，剩下的工作是让模型修补局部外观，同时守住已经满足的条件。

### 下一步读哪里

查中间估计在哪个时间点解码、修改区怎样标记、区外像素怎样保持。看基准结果时对齐轮数、推理预算和编辑漂移的定义，再核查文字或计数是否有独立分数。

- **概念**：多模态基础模型 智能体 Agent 具身智能评测与基准
- **筛选分数**：27
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/Code as Pixels Language Model Programs for Better Image Diffusion.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Traditional computer graphics separates building a scene's layout and geometry from rendering it into pixels. By contrast, diffusion and flow-matching models dominate image generation and editing, yet struggle with text, layout, and structure. Natural language prompts cannot specify exact glyphs, counts, or spatial coordinates. Prior work steers generation in latent space via inversion, velocity editing, or attention manipulation, yet entangled latent representations remain hard to control. We argue that precise control belongs instead in explicit pixel space, and introduce Code as Pixels, a training-free framework that guides image diffusion with language model programs. At an intermediate step, we decode the one-step clean latent estimate for a coding agent to inspect and edit pixels, then re-encode and denoise only the modified region. In single-round text-to-image generation, Code as Pixels sets open-source state of the art on six of seven benchmarks, surpassing Qwen-Image and Nano-Banana-Pro overall. Within three refinement rounds, it enables frozen text-to-image models to perform single-turn and drift-free multi-turn editing without fine-tuning, surpassing Nano-Banana-2 and GPT-Image-2. Scaling test-time compute further lifts frozen MiniMax-H3-Image past proprietary Nano-Banana-3. Code as Pixels thus pairs deterministic code for precise control with diffusion for realistic generation and editing.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17346v1
- Authors: Hongyang Du, Yunfei Xie, Cheng Wan, Xiaoyan Cong, Shihang Gui, Shitian Zhao, Vitor Guizilini, Chen Wei, Junjie Ye, Yue Wang
- Published: 2026-12-10T18:59:58Z
- Age days: 2

</details>
