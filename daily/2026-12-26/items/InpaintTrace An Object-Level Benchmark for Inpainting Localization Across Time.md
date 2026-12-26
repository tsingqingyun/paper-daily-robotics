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
url: "https://arxiv.org/abs/2612.40548"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 28
created: 2026-12-26
concepts: ["具身智能评测与基准"]
---

# InpaintTrace: An Object-Level Benchmark for Inpainting Localization Across Time

> [!summary] 这篇论文到底做了什么（基于摘要）
> InpaintTrace 检查检测器能否把图片里被生成模型改过的物体区域逐像素圈出来。它按编辑模型的发布时间安排测试，追踪检测器遇到新一代生成器时还能认出多少修改痕迹。

## 问题

生成式修补能把局部内容改得很自然，即使知道图片被编辑过，也很难画出修改边界。已有基准难以系统改变被修改物体的类别、面积和生成器，也不容易区分检测器究竟学会了通用定位，还是只熟悉某些编辑模型留下的痕迹。

### 用一个例子理解

理解用例（非论文实验）：一张街景照片里的背包被编辑工具换成了花盆。检测器读入成图，为每个像素输出可疑程度，再圈出预测修改区。把它与编辑时记录的背包轮廓比较，就能看出是否漏掉边缘或误圈了旁边的行人。

## 创新点或方法

作者从真实图片自动提取物体轮廓，按语义类别和掩码面积范围组织样本，再用不同模型编辑这些区域。评测按生成器发布顺序逐步纳入模型，分别检查已见和未见生成器上的定位表现。作者先直接测试公开权重，再用 InpaintTrace 微调 SparseViT。测试时检测器为像素判断被修改的可能性，并与目标区域比较。摘要未说明每一阶段如何划分训练数据及选定判分阈值。

### 方法如何工作

1. 从真实图片提取物体掩码，记录类别和面积，使不同大小、不同语义的编辑任务都得到覆盖。
2. 用多种生成器修改选中区域，得到可与掩码配对的测试图片。
3. 按生成器发布时间组织评测，区分检测器接触过的工具和新工具。
4. 让公开权重及微调后的模型预测修改区域，用像素排序和区域重叠指标检查定位质量。
5. 加入噪声等退化并转到外部数据集测试，观察哪些图像变化会削弱定位能力。

### 必要术语

- 掩码：标记图片中哪些像素属于目标区域的图；这里用于指定编辑位置和评价定位结果。
- 像素 AUROC：衡量被修改像素能否比未修改像素获得更高可疑分数；接近 0.5 表示排序接近随机。
- F1：综合衡量圈出的像素有多少正确、真正修改的像素有多少被找回；它会受判定阈值影响。
- IoU：预测区域与目标区域的交集面积除以并集面积；越高表示两者覆盖范围越接近。

## 证据

据摘要，数据含 6 个生成或编辑模型产生的 24,000 个物体级修改。5 组公开定位权重的像素 AUROC 为 0.487 至 0.530，接近随机排序。SparseViT 微调后，域内 F1 从 0.061 升至 0.442，像素 AUROC 从 0.530 升至 0.843。单项退化中高斯噪声影响最大。4 个外部基准上的表现随生成器和修改类型变化，其中 3 个 BR-Gen 测试集的平均像素 IoU 为 0.146。TGIF2 两个语义掩码子集的逐图平均 F1 为 0.27 和 0.26，均超过原权重的已发表成绩。

## 局限

域内微调收益明确，但摘要没有列出时间协议下每个新生成器的成绩，无法判断性能随代际变化的幅度。外部测试还用了不同指标，不能把 IoU 与域内 F1 直接相减来估算迁移损失。

- **判断**：优先读时间切分和跨生成器结果，判断检测器能否应对新工具，比单看域内微调涨幅更有用。

## 研究关联

如果检测器要长期面对不断更新的编辑工具，值得保留按发布时间划分的测试集。这样每次更新都能分别检查旧工具上的定位能力是否保留、新工具上的修改区域能否识别。

### 下一步读哪里

先核查同一原图是否跨越训练与测试集，再看各时间阶段已见和未见生成器的分项成绩。还需确认编辑工具改动掩码外像素时，评测如何界定真实修改范围。

- **概念**：具身智能评测与基准
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/InpaintTrace An Object-Level Benchmark for Inpainting Localization Across Time.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.40548v1 Announce Type: new Abstract: Generative inpainting can produce realistic image manipulations that are difficult to localize. Existing benchmarks offer limited support for systematically varying inpainting scenarios and testing generalization to unseen generators. We introduce InpaintTrace, a benchmark of 24,000 object-level manipulations produced by six inpainting and image-editing models. Object masks are automatically extracted from real-world images, and semantic categories and predefined mask-area ranges promote diversity and balance. A temporal evaluation protocol incorporates generators in release order to measure localization performance on both previously encountered and unseen models. On InpaintTrace, five publicly available localization checkpoints yield pixel-level AUROCs ranging from 0.487 to 0.530. Fine-tuning SparseViT on InpaintTrace raises its in-domain F1 score from 0.061 to 0.442 and pixel-level AUROC from 0.530 to 0.843. Gaussian noise causes the largest performance drop among the individual degradations tested. Across four external benchmarks, performance varies by generator and manipulation type. cross three BR-Gen test sets, SparseViT fine-tuned on InpaintTrace achieved a mean pixel-level IoU of 0.146. On the TGIF2 semantic-mask subsets, SparseViT achieves mean per-image F1 scores of 0.27 on fully regenerated FLUX.1 Dev images and 0.26 on Fill Dev images, exceeding the corresponding published scores for the original checkpoint. The dataset and code are available at https://github.com/MI-BioLab/InpaintTrace.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40548
- Authors: Serafino Pandolfini, Matteo Ferrara, Lorenzo Pellegrini, Davide Maltoni, Marco Ramilli, Daniele Bellavista
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
