# Maths, CS & AI Compendium（数学、计算机科学与 AI 知识纲要）

[English](README.md) | 中文

<img src="images/logo.png" alt="Logo" style="border-radius: 30px; width: 100%;">

**在线阅读**：[henryndubuaku.github.io/maths-cs-ai-compendium](https://henryndubuaku.github.io/maths-cs-ai-compendium/)

<a href="https://trendshift.io/repositories/21344?utm_source=repository-badge&amp;utm_medium=badge&amp;utm_campaign=badge-repository-21344" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/repositories/21344" alt="HenryNdubuaku%2Fmaths-cs-ai-compendium | Trendshift" width="250" height="55"/></a>

## 概览
大多数教材把好想法埋在繁重的符号之下，跳过直觉，默认你已经懂了一半内容，而且在 AI 这样快速演进的领域很快就会过时。这是一本开源、不走寻常路的教材，从零开始讲解数学、计算机科学与人工智能。写给那些想要真正理解这些东西的好奇实践者，而不是只为应付考试或面试的人。

## 背景
过去几年在 AI/ML 领域工作期间，我在笔记本里记满了"直觉优先、结合真实场景、不含糊其辞"的数学、计算与 AI 概念解释。2025 年，几位朋友用这些笔记准备 DeepMind、OpenAI、Nvidia 等公司的面试。他们都被录取了，目前都在各自岗位上表现亮眼。同时我去年进入了 Y Combinator。所以我把这些内容分享给所有人。

## MCP Server
本仓库包含一个 MCP server，可以让任何 AI assistant（Claude Code、Cursor、VS Code 等）把本纲要当作知识库使用。它需要本地克隆本仓库。附带用于教学目的的工具与示例实现。

## 目录

| # | 章节 | 内容概要 | 状态 |
|---|---------|---------|--------|
| 01 | [Vectors（向量）](chapter%2001%20-%20vectors/01.%20vector%20spaces.zh.md) | 空间、大小、方向、norms、metrics、dot/cross/outer products、basis、duality | 已上线 |
| 02 | [Matrices（矩阵）](chapter%2002%20-%20matrices/01.%20matrix%20properties.zh.md) | properties、特殊类型、operations、linear transformations、decompositions（LU、QR、SVD） | 已上线 |
| 03 | [Calculus（微积分）](chapter%2003%20-%20calculus/01.%20differential%20calculus.zh.md) | derivatives、integrals、multivariate calculus、Taylor approximation、optimisation 与 gradient descent | 已上线 |
| 04 | [Statistics（统计学）](chapter%2004%20-%20statistics/01.%20fundamentals.zh.md) | 描述性 measures、sampling、central limit theorem、hypothesis testing、confidence intervals | 已上线 |
| 05 | [Probability（概率）](chapter%2005%20-%20probability/01.%20counting.zh.md) | counting、conditional probability、distributions、Bayesian methods、information theory | 已上线 |
| 06 | [Machine Learning（机器学习）](chapter%2006%20-%20machine%20learning/01.%20classical%20machine%20learning.zh.md) | classical ML、gradient methods、deep learning、reinforcement learning、distributed training | 已上线 |
| 07 | [Computational Linguistics（计算语言学）](chapter%2007%20-%20computational%20linguistics/01.%20linguistic%20foundations.zh.md) | syntax、semantics、pragmatics、NLP、language models、RNNs、CNNs、attention、transformers、text diffusion、text OCR、MoE、SSMs、现代 LLM 架构、NLP evaluation | 已上线 |
| 08 | [Computer Vision（计算机视觉）](chapter%2008%20-%20computer%20vision/01.%20image%20fundamentals.zh.md) | image processing、object detection、segmentation、video processing、SLAM、CNNs、vision transformers、diffusion、flow matching、VR/AR | 已上线 |
| 09 | [Audio & Speech（音频与语音）](chapter%2009%20-%20audio%20and%20speech/01.%20digital%20signal%20processing.zh.md) | DSP、ASR、TTS、voice 与 acoustic activity detection、diarisation、source separation、active noise cancellation、wavenet、conformer | 已上线 |
| 10 | [Multimodal Learning（多模态学习）](chapter%2010%20-%20multimodal%20learning/01.%20multimodal%20representations.zh.md) | fusion strategies、contrastive learning、CLIP、VLMs、image/video tokenisation、cross-modal generation、unified architectures、world models | 已上线 |
| 11 | [Autonomous Systems（自主系统）](chapter%2011%20-%20autonomous%20systems/01.%20perception.zh.md) | perception、robot learning、VLAs、self-driving cars、space robots | 已上线 |
| 12 | [Graph Neural Networks（图神经网络）](chapter%2012%20-%20graph%20neural%20networks/01.%20geometric%20deep%20learning.zh.md) | geometric deep learning、graph theory、GNNs、graph attention、Graph Transformers、3D equivariant networks | 已上线 |
| 13 | [Computing & OS（计算与操作系统）](chapter%2013%20-%20computing%20and%20OS/01.%20discrete%20maths.zh.md) | discrete maths、computer architecture、operating systems、concurrency、parallelism、programming languages | 已上线 |
| 14 | [Data Structures & Algorithms（数据结构与算法）](chapter%2014%20-%20data%20structures%20and%20algorithms/00.%20foundations.zh.md) | Big O、recursion、backtracking、DP、arrays、hashing、linked lists、stacks、trees、graphs、sorting、binary search | 已上线 |
| 15 | [Production Software Engineering（生产级软件工程）](chapter%2015%20-%20production%20software%20engineering/01.%20linux%20and%20CMD.zh.md) | Linux、Git、codebase design、testing、CI/CD、Docker、model serving、MLOps、monitoring、coding agents 的最佳用法 | 已上线 |
| 16 | [SIMD & GPU Programming（SIMD 与 GPU 编程）](chapter%2016%20-%20SIMD%20and%20GPU%20programming/00.%20why%20C%2B%2B%20and%20how%20ML%20frameworks%20work.zh.md) | 面向 ML 的 C++、frameworks 工作原理、hardware fundamentals、ARM NEON/I8MM/SME2、x86 AVX、GPU/CUDA、Triton、TPUs、RISC-V、Vulkan、WebGPU | 已上线 |
| 17 | [AI Inference（AI 推理）](chapter%2017%20-%20AI%20inference/01.%20quantisation.zh.md) | quantisation、efficient architectures、serving and batching、edge inference、speculative decoding、cost optimisation | 已上线 |
| 18 | [ML Systems Design（ML 系统设计）](chapter%2018%20-%20ML%20systems%20design/01.%20systems%20design%20fundamentals.zh.md) | systems fundamentals、cloud computing、distributed systems、ML lifecycle、feature stores、A/B testing、recommendation/search/ads/fraud 设计示例 | 已上线 |

## 前言

新生儿的大脑就像一个刚初始化的 neural network，从真实世界的数据与经验中不断训练，直至成年……并一直持续下去。拥有对法语的卓越理解力和完美口音，意味着曾接触到卓越的法语与完美的口音。类似地，出色的 AI 研究者与工程师拥有优秀的解题能力，意味着他们摄入了高质量的知识并积累了丰富的经验。

Kvashchev 实验是一项长期的塞尔维亚研究，表明持续三年、高强度的创造性问题解决训练能显著提升智力，尤其是 fluid intelligence，可增加 10-15 个 IQ 点。确实存在天生高 IQ 这种事，就像高质量的 weight initialisation 能带来更好的训练，自然与 nurture 对比的实验也印证了这一点。

然而，高 IQ 个体真正拥有的唯一优势，只是更快地学习/识别模式的能力。但只要反复使用某个模式，任何概念都绝对可学。Charles Darwin 被他的老师和父亲认为是个非常普通、甚至中下的学生。他自认不够机敏，觉得自己像个"处理器很慢"的人，需要时间来慢慢吸收数据。

3-10 岁期间，我学业表现优异，不记笔记也不复习就能自然掌握概念。11-13 岁时我有些自负，靠这套方法跌到了 80 人班级的下半区。到了 14-15 岁，我开始像普通学生那样读书，在中学最后一个学期拿到第一。早期学校课程与天生的 IQ 契合得很好，但真实世界的能力靠的是高质量的知识摄入与执行强度。

事实上，学业表现好的学生大多只是更用功，而现有教育体系是为学得快的人设计的。本纲要提供了一条圆润、彼此贯通的知识脉络，帮助这个世界上的"Darwin 们"更好地学习。你只需要初等数学和基础 Python 编程，其余都会在过程中自然习得——读下去，相信这个过程！

## 如何更好地学习

大学第一学期，我同时修了 17 门课，成绩并不理想，于是我用了一套方法：

**阶段一**：课后累积式阅读
每节课后、睡前阅读当天的材料。下一次课从头读到当前进度结尾，再用额外查阅填补知识缺口。这能让你的大脑把模式串联起来。

**阶段二**：考前影子阅读
读每个 slide/笔记的小标题，合上书，然后想象并写下对那个概念的解释。只重读你没记住的部分，类似机器学习里的 masked-language modelling。重读之后，最终用代码把这个概念实现一遍。你会为每个概念建立肌肉记忆。

这对那些不太自信的朋友效果很好。事实上，其中一位朋友在涵盖 Hessians 与 Optimisation 的高等工程数学课上超过了我。她现在在一家大型石油天然气公司工作。灵魂的意愿比我们所处的这具身体更重要（Rosenthal 实验）。

## Henry Ndubuaku 是谁？

去看 GitHub 主页！

## 引用
```bibtex
@book{ndubuaku2025compendium,
  title     = {Maths, CS & AI Compendium},
  author    = {Henry Ndubuaku},
  year      = {2026},
  publisher = {GitHub},
  url       = {https://github.com/HenryNdubuaku/maths-cs-ai-compendium}
}
```
