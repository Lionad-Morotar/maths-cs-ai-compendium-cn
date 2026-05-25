# 数学、计算机科学与人工智能概览

<img src="images/logo.png" alt="Logo" style="border-radius: 30px; width: 100%;">

**在线阅读**：[henryndubuaku.github.io/maths-cs-ai-compendium](https://henryndubuaku.github.io/maths-cs-ai-compendium/)

## 概述
大多数教科书把好想法埋没在繁琐的符号下，跳过直觉解释，默认你已经掌握了一半内容，而且在人工智能这样快速发展的领域很快就会过时。这是一本开放、非传统的教科书，从零开始涵盖数学、计算机科学和人工智能。面向渴望深入理解本质的好奇实践者，而不仅仅是为了应付考试或面试。

## 背景
过去几年在 AI/ML（Artificial Intelligence / Machine Learning）领域工作中，我记满了笔记本——以直觉为先、结合真实场景、不敷衍了事地解释数学、计算机科学和人工智能概念。2025 年，几位朋友用这些笔记准备 DeepMind、OpenAI、Nvidia 等公司的面试。他们全都通过了，目前在自己的岗位上表现出色。与此同时，我去年进入了 Y Combinator。所以现在我把这些分享给大家。

## MCP 服务器
本仓库包含一个 MCP（Model Context Protocol）服务器，允许任何 AI 助手（Claude Code、Cursor、VS Code 等）将本概览作为知识库使用。需要在本地克隆本仓库。附带用于教育目的的工具和示例实现。

## 目录

| # | 章节 | 摘要 | 状态 |
|---|------|------|------|
| 01 | [Vectors](chapter%2001%3A%20vectors/01.%20vector%20spaces.md) | 空间、模、方向、范数（Norm）、度量、点积/叉积/外积、基、对偶性 | 已发布 |
| 02 | [Matrices](chapter%2002%3A%20matrices/01.%20matrix%20properties.md) | 性质、特殊类型、运算、线性变换、分解（LU、QR、SVD） | 已发布 |
| 03 | [Calculus](chapter%2003%3A%20calculus/01.%20differential%20calculus.md) | 导数、积分、多元微积分（Multivariate Calculus）、泰勒近似、优化与梯度下降 | 已发布 |
| 04 | [Statistics](chapter%2004%3A%20statistics/01.%20fundamentals.md) | 描述性统计量、抽样、中心极限定理（Central Limit Theorem）、假设检验、置信区间 | 已发布 |
| 05 | [Probability](chapter%2005%3A%20probability/01.%20counting.md) | 计数、条件概率、分布、贝叶斯方法、信息论（Information Theory） | 已发布 |
| 06 | [Machine Learning](chapter%2006%3A%20machine%20learning/01.%20classical%20machine%20learning.md) | 经典机器学习、梯度方法、深度学习、强化学习（Reinforcement Learning）、分布式训练 | 已发布 |
| 07 | [Computational Linguistics](chapter%2007%3A%20computational%20linguistics/01.%20linguistic%20foundations.md) | 句法、语义、语用学、NLP、语言模型、RNN、CNN、注意力机制、Transformer、文本扩散、文本 OCR、MoE、SSM、现代大语言模型架构、NLP 评估 | 已发布 |
| 08 | [Computer Vision](chapter%2008%3A%20computer%20vision/01.%20image%20fundamentals.md) | 图像处理、目标检测、分割、视频处理、SLAM、CNN、视觉 Transformer、扩散模型、Flow Matching、VR/AR | 已发布 |
| 09 | [Audio & Speech](chapter%2009%3A%20audio%20and%20speech/01.%20digital%20signal%20processing.md) | 数字信号处理（DSP）、语音识别（ASR）、语音合成（TTS）、语音与声学活动检测、说话人分离、源分离、主动降噪、WaveNet、Conformer | 已发布 |
| 10 | [Multimodal Learning](chapter%2010%3A%20multimodal%20learning/01.%20multimodal%20representations.md) | 融合策略、对比学习（Contrastive Learning）、CLIP、视觉语言模型（VLM）、图像/视频分词、跨模态生成、统一架构、世界模型 | 已发布 |
| 11 | [Autonomous Systems](chapter%2011%3A%20autonomous%20systems/01.%20perception.md) | 感知、机器人学习、视觉-语言-动作模型（VLA）、自动驾驶、太空机器人 | 已发布 |
| 12 | [Graph Neural Networks](chapter%2012%3A%20graph%20neural%20networks/01.%20geometric%20deep%20learning.md) | 几何深度学习（Geometric Deep Learning）、图论、GNN、图注意力、Graph Transformer、3D 等变网络 | 已发布 |
| 13 | [Computing & OS](chapter%2013%3A%20computing%20and%20OS/01.%20discrete%20maths.md) | 离散数学、计算机体系结构、操作系统、并发（Concurrency）、并行性、编程语言 | 已发布 |
| 14 | [Data Structures & Algorithms](chapter%2014%3A%20data%20structures%20and%20algorithms/00.%20foundations.md) | Big O、递归、回溯、动态规划（DP）、数组、哈希、链表、栈、树、图、排序、二分搜索 | 已发布 |
| 15 | [Production Software Engineering](chapter%2015%3A%20production%20software%20engineering/01.%20linux%20and%20CMD.md) | Linux、Git、代码库设计、测试、CI/CD、Docker、模型服务、MLOps、监控、编码智能体的最佳使用方式 | 已发布 |
| 16 | [SIMD & GPU Programming](chapter%2016%3A%20SIMD%20and%20GPU%20programming/00.%20why%20C%2B%2B%20and%20how%20ML%20frameworks%20work.md) | 面向 ML 的 C++、框架工作原理、硬件基础、ARM NEON/I8MM/SME2、x86 AVX、GPU/CUDA、Triton、TPU、RISC-V、Vulkan、WebGPU | 已发布 |
| 17 | [AI Inference](chapter%2017%3A%20AI%20inference/01.%20quantisation.md) | 量化（Quantisation）、高效架构、服务与批处理、边缘推理、投机解码（Speculative Decoding）、成本优化 | 已发布 |
| 18 | [ML Systems Design](chapter%2018%3A%20ML%20systems%20design/01.%20systems%20design%20fundamentals.md) | 系统基础、云计算、分布式系统、ML 生命周期、特征存储、A/B 测试、推荐/搜索/广告/欺诈系统设计示例 | 已发布 |
| 19 | 应用 AI | 金融、医疗健康、蛋白质、药物研发中的 AI | 即将发布 |
| 20 | 前沿 AI | 量子 ML、神经形态 ML、去中心化 AI、太空数据中心、脑机接口 | 即将发布 |

## 前言

新生婴儿的大脑是一个刚初始化的神经网络（Neural Network），从真实世界的数据和经验中训练，直到成年……乃至永远。对法语的卓越理解加上完美口音，意味着接触到了卓越的法语和完美的口音。同样地，优秀的 AI 研究员和工程师具备出色的解题能力，意味着他们消费了高质量的知识并积累了丰富的实践经验。

Kvashchev 实验是一项长期的塞尔维亚研究，证明了持续三年的创造性问题解决密集训练可以显著提升智力，尤其是流体智力（Fluid Intelligence），增加 10-15 个 IQ 点。确实存在天生高 IQ 的情况，就像优质的权重初始化会带来更好的训练效果一样，这已被先天与后天的实验研究结果所证实。

然而，高 IQ 个体真正的唯一优势是更快地学习/识别模式的能力。但通过反复使用某个模式，任何概念都是绝对可学的。查尔斯·达尔文被他的老师和父亲认为是一个非常平庸、甚至低于平均水平的学生。他自认为不够机敏，觉得自己像一个"慢处理器"，需要时间来消化数据。

在 3-10 岁期间，我的学业表现很好，自然而然地掌握概念，从不记笔记也不复习。11-13 岁时我有些自满，靠着这种方式掉到了 80 人班级的后半段。14-15 岁时，我开始像普通学生一样读书，在中学最后一个学期拿到了第一名。早期学校课程与天生智商配合良好，但现实世界中的才能是由高质量的知识消费和执行强度驱动的。

事实上，大多数学业优秀的学生只是更加用功，但学术体系是为快速学习者设计的。本概览提供了全面且知识脉络连贯的内容流，旨在为这个世界的"达尔文"们提供更好的学习体验。你只需要基础数学和基本的 Python 编程能力，其余的一切都可以在阅读中掌握——相信自己，享受这个过程！

## 如何更高效地学习

大学第一学期，我同时修了 17 门课，成绩不太好，于是我用了一种方法：

**第一阶段**：课后累积阅读
课后、睡前阅读每个材料。下一次上课时，从头开始复习直到当前进度，然后通过额外研究填补知识空白。这能让你的大脑建立模式之间的联系。

**第二阶段**：考试前影子阅读
阅读每张幻灯片/笔记的小标题，合上书本，然后想象并写下对该概念的解释。只重新阅读你遗漏的部分，类似于机器学习中的掩码语言建模（Masked Language Modelling）。重新阅读后，最终用代码实现该概念。你为每个概念建立了肌肉记忆。

这个方法对我那些不太自信的朋友效果非常好。事实上，其中一位朋友在高级工程数学模块中超过了我，我们在那门课中学习了海森矩阵（Hessians）和优化。她现在在一家大型石油天然气公司工作。灵魂的意愿比我们所使用的躯体更为重要（罗森塔尔实验）。

## Henry Ndubuaku 是谁？

请看 GitHub 个人主页！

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
