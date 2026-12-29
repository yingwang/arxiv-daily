# arXiv 每日摘要 · 2026-12-29

> 自动抓取，方向：图像复原 / 低层视觉、大语言模型、具身智能。数据来自 arXiv API，仅收录最近两天提交的论文，标题与摘要保留英文原文。

## 图像复原 / 低层视觉

### [Continuous Diffusion-based Raw Noise Augmentation for Image Denoising](http://arxiv.org/abs/2612.44835v1)

- 作者：Hao Wang, Fu-Jen Tsai, Yi-An Chen, Hsuan-Yu Shih, Hong-Yu Chen 等 7 人
- 提交：2026-12-28 · 分类 cs.CV · arXiv:2612.44835v1

Image denoising aims to remove unwanted noise from captured images. Existing denoising models typically improve performance through sophisticated architectural designs. However, effective data augmentation methods for image denoising have been largely overlooked.

### [FA-TPGDiff: Fine-Grained and Adaptive Triple-Prior Guided Diffusion for Image Restoration](http://arxiv.org/abs/2612.44740v1)

- 作者：Yanjie Tu, Qingsen Yan, Wei Tang, Axi Niu, Haokui Zhang 等 6 人
- 提交：2026-12-28 · 分类 cs.CV · arXiv:2612.44740v1

All-in-one image restoration aims to address multiple types of image degradation with a single model. However, existing methods struggle to characterize degradation effects while maintaining the consistency of semantic and structural representations between clean and degraded images.

### [RenderMark: Watermarking Provenance from LLM-Generated Code to Video](http://arxiv.org/abs/2612.44411v1)

- 作者：Zhenyu Liu, Zheng Gao, Xiaoyu Li, Feng Xu, Xun Li 等 8 人
- 提交：2026-12-28 · 分类 cs.CR · arXiv:2612.44411v1

Large language models increasingly produce explainer videos and animated charts by writing programs that a renderer executes. After rendering, only the video circulates, so a watermark in the source code that leaves the frames unchanged cannot be checked.

### [Weight-Space Programming for Super-Resolution under Unknown Imaging Degradations](http://arxiv.org/abs/2612.44284v1)

- 作者：Zhuangzi Li, Xu Gong
- 提交：2026-12-28 · 分类 cs.CV · arXiv:2612.44284v1

Blind super-resolution requires restoring low-resolution images produced by unknown degradations. Conventional approaches build robustness during training by fitting a single set of weights to a broad distribution of degradations.

## 大语言模型

### [Trading Off Autonomy and Learning with Adaptive LLM Cascades](http://arxiv.org/abs/2612.45373v1)

- 作者：Yilun Hua, Yoav Artzi
- 提交：2026-12-28 · 分类 cs.LG · arXiv:2612.45373v1

We present an adaptive system where two models, a large teacher and a small student, form a cascade in an online deployment scenario. As the queries stream in, a router decides whether the teacher model is needed for each query.

### [SWWC-BNF: A Computable Six-Writings Formalism for Chinese Word-Level Morphology, from In-Context Learning to Fine-Tuned Internalization in LLMs](http://arxiv.org/abs/2612.45349v1)

- 作者：Li Weigang, Felipe Ofugi Hara, Ana Sofia Schweizer Silvestre, Jaqueline Vasconcelos Braga, Claudio Reis Rodrigues 等 6 人
- 提交：2026-12-28 · 分类 cs.CL · arXiv:2612.45349v1

Large language models (LLMs) read Chinese compounds as subword tokens, leaving the relation between characters implicit: jisuan 'to calculate' and suanji 'to scheme' share their characters but not their structure.

### [RoPE-Filter: Identifying Long-Range Dependencies for Long-Context Data Selection](http://arxiv.org/abs/2612.45342v1)

- 作者：Suyu Zhang, Pengtao Ma, Jinlin Yu, Junhao Feng, Yakun Hu 等 10 人
- 提交：2026-12-28 · 分类 cs.CL · arXiv:2612.45342v1

Long-context modeling is a core capability of large language models. Continued pretraining on long-context data is a standard approach for extending model context windows.

### [Probabilistic Reasoning Over Visual Evidence for Compositional VQA](http://arxiv.org/abs/2612.45335v1)

- 作者：Maxwell Nickell, Zhi Tu, Jimson Huang, Tianyi Zhang
- 提交：2026-12-28 · 分类 cs.CV · arXiv:2612.45335v1

Training-free compositional methods answer visual questions by chaining pretrained vision and language models to collect intermediate evidence and compose answers.

### [Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions](http://arxiv.org/abs/2612.45306v1)

- 作者：Sabrine Ennaji, Daria Smirnova, Maddie Gibbons, Peter Garraghan
- 提交：2026-12-28 · 分类 cs.CR · arXiv:2612.45306v1

LLM agents may execute out-of-scope actions: tool calls permitted at the capability level but violating task-specific authorization constraints, whether induced by adversarial manipulation or spontaneous overreach. Policy guards may rely on evidence selected by the agent itself.

### [FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on Production Inference Engines](http://arxiv.org/abs/2612.45300v1)

- 作者：Yifei Wu, Luping Wang, Jiyu Luo, Weigao Chen, Haoran Geng 等 8 人
- 提交：2026-12-28 · 分类 cs.DC · arXiv:2612.45300v1

Testing a local edit to a scheduler, memory pool, or GPU kernel on a serving engine costs minutes of cold restarts as workers reload unchanged weights and recapture CUDA graphs.

### [Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs](http://arxiv.org/abs/2612.45291v1)

- 作者：Ivaxi Sheth, Padmanabh Pande, Diana Maria Avram, Hugo D Lopes, Mugurel-Ionut Andreica
- 提交：2026-12-28 · 分类 cs.CL · arXiv:2612.45291v1

Conversational assistants built on large language models (LLMs) store memories from past interactions to personalize their responses. Managing this memory involves four stages: addition, update, retrieval, and utilization. Most prior work focuses on the first three stages.

### [Extracting a Bit More from Microscaling Formats](http://arxiv.org/abs/2612.45276v1)

- 作者：Ian Colbert, Ryan Swann, Vage Egiazarian, Erik Schultheis, Alireza Khodamoradi 等 7 人
- 提交：2026-12-28 · 分类 cs.LG · arXiv:2612.45276v1

LLM serving can benefit from low-precision data formats that reduce memory requirements and accelerate computation, but reducing precision can degrade model quality.

### [Decorum: Rule Evolution in Multi-Agent Forums](http://arxiv.org/abs/2612.45269v1)

- 作者：Anthony Baez, Max Holschneider, Tawab Safi
- 提交：2026-12-28 · 分类 cs.MA · arXiv:2612.45269v1

Recent work has found that teams of LLM agents can far outperform single agents at a wide range of tasks, yet it remains unclear what is the optimal way to organize these teams of agents.

### [LARGE-TRE: Robot Task Planning with Behavior Trees through Large Language Model Fine-Tuning and Genetic Programming](http://arxiv.org/abs/2612.45266v1)

- 作者：Azizjon Kobilov, Peizhuo Yu, Jianglin Lan
- 提交：2026-12-28 · 分类 cs.RO · arXiv:2612.45266v1

Autonomous robots operating in unpredictable environments need to generate effective task plans quickly. However, automatically producing high-quality plans for complex tasks remains challenging.

### [SinhalaLM: A Compute-Efficient Language Model Trained from Scratch for Sinhala](http://arxiv.org/abs/2612.45263v1)

- 作者：Chamara Vishwajith, Kalupahana Liyanage Kushan Sudheera, Dineth Jayakody
- 提交：2026-12-28 · 分类 cs.CL · arXiv:2612.45263v1

Mainstream multilingual Large Language Models (LLMs) still offer limited support for low-resource languages such as Sinhala. We present SinhalaLM, a 32.85M-parameter decoder-only language model trained from scratch on a Sinhala corpus using a compute-aware sizing heuristic.

### [Millisecond Retrieval, Second-Scale Answers: Measuring and Reducing Latency in Hybrid Document-Tabular RAG](http://arxiv.org/abs/2612.45247v1)

- 作者：Marawan Yakout, Tannistha Maiti
- 提交：2026-12-28 · 分类 physics.geo-ph · arXiv:2612.45247v1

We measure where the response time of a hybrid retrieval-augmented generation (RAG) system goes, and reduce it. Moqtarineen, whose name means coupled or linked together in Arabic, is a high-performance Rust engine that routes each question to vector retrieval, to SQL analytics behind a pluggable backend, or to both, fo…

## 具身智能

### [PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](http://arxiv.org/abs/2612.45377v1)

- 作者：Chongyu Fan, Gaowen Liu, Ramana Rao Kompella, Sijia Liu
- 提交：2026-12-28 · 分类 cs.RO · arXiv:2612.45377v1

Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control. End-to-end policies, i.e., vision-language-action models (VLAs) and world-action models (WAMs), entangle 3D geometry and kinematics inside their weights and degrade under spatial perturba…

### [ABot-Sim 0: From Sim-Ready 3D Assets to Real-World Robotic Manipulation](http://arxiv.org/abs/2612.45318v1)

- 作者：Yumin Liu, Zeyu Shen, Zhiming Sun, Luyang Tang, Zijian Wang 等 35 人
- 提交：2026-12-28 · 分类 cs.RO · arXiv:2612.45318v1

Learning manipulation policies that generalize across objects and environments requires diverse interaction data at scale. Real-world data collection is costly due to the substantial robot time, skilled labor, and repeated scene setup involved.

### [$η_0$-RL Towards General Embodied Intelligence](http://arxiv.org/abs/2612.45317v1)

- 作者： OpenETA Team
- 提交：2026-12-28 · 分类 cs.RO · arXiv:2612.45317v1

Building embodied agents that generalize reliably across tasks, environments, and robots has long centered on specialist policies trained from robot demonstrations.

### [Consciousness in the Light of a Theory of Brain Function](http://arxiv.org/abs/2612.45134v1)

- 作者：Christoph von der Malsburg
- 提交：2026-12-28 · 分类 q-bio.NC · arXiv:2612.45134v1

This conceptual article argues that consistency is a central principle of brain function and a bridge between neural activity and consciousness. Drawing on the Cooperative Net Architecture, it describes how mutually supportive neural patterns can stabilize representations, link sensory information across modalities, an…

### [S$^2$Ctrl: Speculative Steering for Non-Blocking VLA Control](http://arxiv.org/abs/2612.45130v1)

- 作者：Chujie Wang, Yuhao Pan, Sibo He, Zien Wang, Wenchao Xu 等 7 人
- 提交：2026-12-28 · 分类 cs.RO · arXiv:2612.45130v1

General-purpose vision-language models (VLMs) offer strong semantic understanding and reasoning, yet their high inference latency and potential for harmful interventions limit their deployment in real-time robot control.

### [AlphaBrain 2.0: A Brain-Inspired Embodied Foundation Model with Ultra-Long Memory and Safe Control](http://arxiv.org/abs/2612.45040v1)

- 作者： AI2 Robotics XLab Team
- 提交：2026-12-28 · 分类 cs.RO · arXiv:2612.45040v1

Scaling generalist vision-language-action (VLA) foundation models to diverse robots and long-horizon real-world tasks requires more than raw data volume. Existing policies remain constrained by noisy, unaligned multi-source trajectories that cap pretraining quality, closed language-only interfaces isolated from plannin…

### [Assessing Embodiment of an Ankle Exoskeleton: Can Wearable Robotic Assistance Preserve Agency?](http://arxiv.org/abs/2612.45039v1)

- 作者：Paula Ferreira González, Iván Ortiz, Andrés Chavarrias, Giovanni Corvini, Juan C Moreno 等 7 人
- 提交：2026-12-28 · 分类 cs.RO · arXiv:2612.45039v1

Wearable robots assist movement and support motor rehabilitation. Their effectiveness depends not only on mechanical performance but on how naturally users perceive and integrate the device into their own body, a phenomenon known as embodiment.

### [VLMotion: Geometry-Grounded Foundation-Model Planning for Training-Free Robotic Manipulation](http://arxiv.org/abs/2612.44968v1)

- 作者：Yichen Liu, Guoqing Ma, Yuming Dai, Canyang Zhao, Ziheng Li 等 7 人
- 提交：2026-12-28 · 分类 cs.RO · arXiv:2612.44968v1

Pretrained vision-language models (VLMs) are increasingly used as training-free, closed-loop agents for language-conditioned robotic manipulation, yet acting reactively step by step from global 2D views leaves them with weak 3D spatial grounding, limited detail near contact regions, and repeated trial-and-error retries…

### [The Shipwrecked Sailor's Challenge: 15 Questions that Spatial Mapping Theories Should Support](http://arxiv.org/abs/2612.44923v1)

- 作者：Paria Mehrani, Markus D. Solbach, John K. Tsotsos
- 提交：2026-12-28 · 分类 cs.RO · arXiv:2612.44923v1

There is great interest recently in world models, specifically, the ways in which intelligent systems represent the external world and use that representation to reason, plan, act and affect real environments. Tolman's seminal cognitive map had the same intent and spawned a wealth of ideas.

### [Safety Doesn't Translate: Cross-Lingual Safety Degradation in VLM-Controlled Robots](http://arxiv.org/abs/2612.44887v1)

- 作者：Dmitrii Korotaev, Ilya Rogatov, Mikhail Sadovskiy, Alina Tomkevich, Anna Antipova 等 7 人
- 提交：2026-12-28 · 分类 cs.CL · arXiv:2612.44887v1

Vision-language models (VLMs) increasingly serve as planners for embodied agents, translating natural language into physical actions, yet their safety is developed and evaluated almost exclusively in English.

### [HERON-E0: Scaling Unified Skill Learning for Humanoid Loco-Manipulation](http://arxiv.org/abs/2612.44790v1)

- 作者：Puyue Wang, Zhiliang Zhu, Zijie Yang, Zihao Zhang, Yixuan Liu 等 19 人
- 提交：2026-12-28 · 分类 cs.RO · arXiv:2612.44790v1

Humanoid loco-manipulation requires whole-body skills that can be learned across embodiments and transferred across tasks. We rethink the design of hierarchies in embodied systems and propose HERON-E0, a unified framework for humanoid loco-manipulation.

### [RoboFlywheel: Towards a Data-Centric Foundation for Embodied AI](http://arxiv.org/abs/2612.44705v1)

- 作者：Bo Zhao, Chaojian Li, Cong Yan, Ding Pan, Feiran Wu 等 34 人
- 提交：2026-12-28 · 分类 cs.RO · arXiv:2612.44705v1

As embodied intelligence cycles through new model architectures and training paradigms, one question remains fundamental: what makes embodied data effective? We present RoboFlywheel, an open, reproducible, and continuously evolving data-centric foundation for embodied AI research.

---

本期共收录 28 篇。
