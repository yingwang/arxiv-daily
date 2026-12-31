# arXiv 每日摘要 · 2026-12-31

> 自动抓取，方向：图像复原 / 低层视觉、大语言模型、具身智能。数据来自 arXiv API，仅收录最近两天提交的论文，标题与摘要保留英文原文。

## 图像复原 / 低层视觉

### [RestoreJev: Learning Agentic Image Restoration with System One Decisions](http://arxiv.org/abs/2612.49100v1)

- 作者：Song Fei, Tian Ye, Sicheng Yang, Wenxue Li, Lei Zhu
- 提交：2026-12-30 · 分类 cs.CV · arXiv:2612.49100v1

Real-world photographs often exhibit interacting degradations, making restoration quality sensitive to the order of operations. For many restoration agents, planning with language or vision-language models and testing candidate tools introduce substantial inference latency.

### [BeamLearner: Learnable apodization and super-resolution for delay-and-sum beamforming](http://arxiv.org/abs/2612.48023v1)

- 作者：Christopher Hahne
- 提交：2026-12-30 · 分类 cs.CV · arXiv:2612.48023v1

This study examines when learned receive apodization improves microbubble localization and B-mode image reconstruction. BeamLearner is a differentiable delay-and-sum beamformer that uses delayed channel signals to predict how much each receive element contributes to each pixel.

### [Frame-of-Reference Collapse: FoR-Aware Text-to-Image Generation via Frame-Decoupled Contrastive Caption Optimization](http://arxiv.org/abs/2612.47005v1)

- 作者：Juncheng Zhou, Yizhuo Jia, Zexuan Yan, Yicheng Bao, Kunquan Li 等 8 人
- 提交：2026-12-29 · 分类 cs.CV · arXiv:2612.47005v1

Modern text-to-image diffusion models control image layout precisely, yet systematically fail when prompts specify directions relative to human anatomy or an oriented object, collapsing the subject's intrinsic Frame of Reference (FoR) into the camera frame.

### [DCR-360: Geometry-Aware and Transferable Correction for Compressed Omnidirectional Super-Resolution](http://arxiv.org/abs/2612.46459v1)

- 作者：Jintong Hu, Zhenyu Hu, Jiayue Liu, Xiaoyue Wang, Guo Wang
- 提交：2026-12-29 · 分类 cs.CV · arXiv:2612.46459v1

Panoramic images and videos have two distinctive geometric properties under equirectangular projection (ERP). Horizontal periodicity connects the left and right image boundaries, while latitude-dependent distortion changes the apparent shape of local structures.

### [Singularity-Free Spectral Straightening for One-Step Super-Resolution](http://arxiv.org/abs/2612.46153v1)

- 作者：Hanyu Xie, Liuqian Wang
- 提交：2026-12-29 · 分类 cs.CV · arXiv:2612.46153v1

One-step mean-flow models (MeanFlow) enable efficient image super-resolution (SR) by learning interval-averaged velocity fields. However, existing methods use frequency-agnostic linear white-noise interpolation, ignoring the stark disparity in conditional uncertainty from low-resolution (LR) inputs across spatial frequ…

### [Adversarial-Only Super-Resolution Can Be Faithful to the Input](http://arxiv.org/abs/2612.45904v1)

- 作者：Dong-Wook Kim, Seung-Won Jung
- 提交：2026-12-29 · 分类 cs.CV · arXiv:2612.45904v1

In unconditional generation, generative adversarial networks (GANs) are trained with the adversarial loss alone. In tasks with a ground-truth image such as super-resolution (SR), however, L1 has been relied on for faithfulness to the input and the perceptual loss for perceptual quality, with the adversarial loss as an…

## 大语言模型

### [When a Load-Balancing Loss Rewards Dead Experts: Sharp Global Geometry of Switch Routing](http://arxiv.org/abs/2612.49105v1)

- 作者：Kehan Liu, Zhaoyun Chen, Jingxi Wu, Xinqi Chen, Xianquan Yan
- 提交：2026-12-30 · 分类 cs.LG · arXiv:2612.49105v1

Top-1 mixture-of-experts routers are commonly regularized by the Switch auxiliary loss $L_{\rm sw}=N\sum_i f_iP_i$, which couples hard expert frequencies $f$ with mean soft routing probabilities $P$. It is widely believed that the loss attains its minimum value of 1 under uniform routing.

### [Understanding Hidden-State Structure for Latent Communication in Multi-Agent LLMs](http://arxiv.org/abs/2612.49102v1)

- 作者：Weibo Li, Xiyang Hu
- 提交：2026-12-30 · 分类 cs.AI · arXiv:2612.49102v1

Latent communication methods for multi-agent LLMs often split hidden states into shared and private components, yet how agents' internal representations differ, how shared context reshapes them, and whether private-labeled features capture agent-specific information remain unclear.

### [Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation](http://arxiv.org/abs/2612.49083v1)

- 作者：Anikait Singh, Chelsea Finn, Aviral Kumar, Rémi Munos
- 提交：2026-12-30 · 分类 cs.LG · arXiv:2612.49083v1

Large language model (LLM) agents are increasingly deployed in open-ended environments where task objectives are under-specified and no task-specific evaluator is available.

### [Concept Trajectories for Auditing Undesirable Behavior in Long-Form Generation](http://arxiv.org/abs/2612.49062v1)

- 作者：Xuemin Yu, Ankur Garg, A. B. Siddique, Samira Ebrahimi Kahou, Hassan Sajjad
- 提交：2026-12-30 · 分类 cs.CL · arXiv:2612.49062v1

Large language models (LLMs) can exhibit undesirable behaviors during long-form generation, yet it remains difficult to audit how behavior-associated signals unfold over the response.

### [Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench](http://arxiv.org/abs/2612.49047v1)

- 作者：Chuyu Ma, Shangzhe Ning, Weiyu Ma, Zikang Li, Xinyu Cui 等 6 人
- 提交：2026-12-30 · 分类 cs.AI · arXiv:2612.49047v1

Deep reinforcement learning produces strong game players that are hard to audit or repair, while hand-written rules are inspectable yet bounded by manual authoring complexity.

### [AGAM: Alignment-Gated Momentum For Deep Learning Optimization](http://arxiv.org/abs/2612.49043v1)

- 作者：Omar AlSuwaidi, Mohamed AlHajri, Yusra Abdulrahman
- 提交：2026-12-30 · 分类 cs.LG · arXiv:2612.49043v1

Momentum-based optimizers underpin modern deep learning training, relying on accumulated past gradients to provide a reliable descent direction. In practice, however, changing local loss geometry and mini-batch noise routinely violate this assumption, causing an optimizer's proposed update direction to become misaligne…

### [Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions](http://arxiv.org/abs/2612.49042v1)

- 作者：Zihan Chen, Di Zhu, Zixuan Li, Lei Nico Zheng
- 提交：2026-12-30 · 分类 cs.CL · arXiv:2612.49042v1

AI agents built on large language models (LLMs) stop to ask clarifying questions when a request is underspecified. Often the question is a multiple-choice menu. The agent writes the options itself, usually puts its favourite first, and may mark it as recommended.

### [Recalibrated Routing for LLM Judges: Optimizing Classification Metrics On A Budget](http://arxiv.org/abs/2612.49041v1)

- 作者：Viet Vu, Lihua Lei, Zhenyu Zhao, Xiaoman Luo, Sui Huang
- 提交：2026-12-30 · 分类 cs.AI · arXiv:2612.49041v1

Routing is important in LLM-as-a-judge research because it combines models with different comparative strengths in a cost-effective manner. In practice, performance of such routers is often measured using interpretable classification metrics such as precision, recall, and F1 score; however, existing methods typically o…

### [Three Bits Are Enough: Training-Free Transform Coding of the Key-Value Cache](http://arxiv.org/abs/2612.49014v1)

- 作者：Juan Aparicio, Xavier Barber, Juanjo Milla
- 提交：2026-12-30 · 分类 stat.ML · arXiv:2612.49014v1

The key-value (KV) cache dominates the memory of long-context inference and is increasingly stored and shared across memory tiers. We present FaP, a training-free transform coder for the KV cache.

### [Letting LLMs' Own Predictions Guide Context Compression through Attention Write Projections](http://arxiv.org/abs/2612.48986v1)

- 作者：Yong Zhang, Zhuochun Li, Kainan Liu, Zhigen Li, Ning Cheng 等 9 人
- 提交：2026-12-30 · 分类 cs.AI · arXiv:2612.48986v1

Context compression shortens the inputs of large language models (LLMs) while preserving task-relevant information. Attention weights indicate where a model attends but reveal little about what it writes into the residual stream or how these writes relate to its prediction.

### [Large Language Models as Short-Answer Markers: Reference Answers, Rater Bias and the Human Agreement Ceiling on Public Benchmarks](http://arxiv.org/abs/2612.48971v1)

- 作者：K. M. S. S. Kumarasingha, M. M. S. M. Hansana, W. M. D. M. Wickramasinghe, W. B. S. Sameepa, R. W. M. S. M. Rasingolla 等 10 人
- 提交：2026-12-30 · 分类 cs.AI · arXiv:2612.48971v1

Short answers have traditionally been marked manually, which is slow and varies between markers. Large language models (LLMs) are increasingly used to automate this task, yet their agreement with human markers is rarely compared with the agreement between human markers, adjusted for trivial answers or examined for syst…

### [Pretraining and Fine-Tuning Behaviour Language Models for Goal-Conditioned Control](http://arxiv.org/abs/2612.48956v1)

- 作者：Piotr Bednarski, Maciej Pająk, Przemek Witaszczyk
- 提交：2026-12-30 · 分类 cs.AI · arXiv:2612.48956v1

Large language models are pretrained on next-token prediction and refined by reinforcement learning, a procedure that does not require the data to be language. We apply it to the behaviour of an agent and ask whether the resulting model can control the agent.

## 具身智能

### [Do We Need Agents at Test Time? Rethinking Agentic Vision-and-Language Navigation](http://arxiv.org/abs/2612.49133v1)

- 作者：Liwei Zhu, Sen Wang, Leyan Zhou, Yunfei Bao, Miao Kang 等 7 人
- 提交：2026-12-30 · 分类 cs.RO · arXiv:2612.49133v1

Does adaptive navigation require a planning agent at test time? Existing agentic vision-and-language navigation (VLN) methods rely on online reasoning to orchestrate skills, verify task progress, and recover from deviations.

### [Dual-Sim: Interlocked Physical-Generative World Simulator for Robotic Manipulation](http://arxiv.org/abs/2612.48815v1)

- 作者：Chen Gao, Ke Jin, Yuhang Zheng, Xiangrun Meng, Tianye Zhou 等 14 人
- 提交：2026-12-30 · 分类 cs.RO · arXiv:2612.48815v1

Action-conditioned video world models, i.e., world simulators, predict future videos of a robot executing given actions, offering a photorealistic environment for robotic manipulation.

### [VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code](http://arxiv.org/abs/2612.48731v1)

- 作者：Hongcheng Gao, Zelin Zheng, Alex Zhou, Jay Zhu, Shijia Ge 等 12 人
- 提交：2026-12-30 · 分类 cs.RO · arXiv:2612.48731v1

Current approaches to reinforcing physical understanding in multimodal large language models (MLLMs) follow two tracks: physical question answering (QA) training and agentic robot training.

### [Bridging Wings, Legs, and Fins: A Transformation-Free Drone for Spatial Intelligence](http://arxiv.org/abs/2612.48680v1)

- 作者：Michael Qian Vergnolle, Yunyue Wei, Jinhao Xu, Wanying Cao, Meili Vergnolle 等 6 人
- 提交：2026-12-30 · 分类 cs.RO · arXiv:2612.48680v1

Flight opens three-dimensional space to drones, yet the surfaces and media they encounter offer possibilities that flight alone cannot fully exploit. A central challenge in aerial multimodal robotics is to combine the functions of wings, legs, and fins without the added mass of separate locomotion mechanisms or the del…

### [Successor Targets for Representation Alignment in Decoder-Free World Models](http://arxiv.org/abs/2612.48464v1)

- 作者：Zeqiang Zhang, Zhao Yang, Fabian Wurzberger, Vincent François-Lavet, Arne Peter Raulf 等 6 人
- 提交：2026-12-30 · 分类 cs.LG · arXiv:2612.48464v1

A representation-learning target commits a world model to a temporal horizon, yet current objectives rarely require latent states to capture structure that stays stable over long timescales: reconstruction and embedding-alignment objectives ground the target in the current frame, and predictive variants look one step a…

### [When the Robot's Eye is Captured: Diagnosing and Suppressing Object-Anchored Visual Shortcuts in Deployed Robot Foundation Models](http://arxiv.org/abs/2612.48454v1)

- 作者：Xiyue Xu, Xuanhan Wang, Taotao Lu, Duo Peng, Pengpeng Zeng 等 9 人
- 提交：2026-12-30 · 分类 cs.RO · arXiv:2612.48454v1

Robot foundation models (RFMs) have made remarkable progress in general-purpose robotic manipulation, yet our empirical analysis shows that such models acquire object-anchored visual shortcuts, driven by the frequent co-occurrence of affordance-rich objects with contact-rich actions in training data.

### [Interject: Measuring the Value of Interrupting a Robot Policy](http://arxiv.org/abs/2612.48327v1)

- 作者：Ziying Song, Zejian Kang, Lei Yang, Lin Liu, Shaoqing Xu 等 11 人
- 提交：2026-12-30 · 分类 cs.RO · arXiv:2612.48327v1

A language model can correct a vision-language-action (VLA) policy at run time, but an episode that succeeds after a correction does not show that the correction helped. The policy may have recovered on its own, and the supervisor may only know its tasks.

### [AVeG: Agentic Generation of Verifiable and Task-Aware Simulation Environments for Embodied AI](http://arxiv.org/abs/2612.48312v1)

- 作者：Rongkang Chen, Yuchen Kang, Lei Yi
- 提交：2026-12-30 · 分类 cs.RO · arXiv:2612.48312v1

3D simulation environments are essential infrastructure for embodied AI, where rapid iteration demands generating environments at scale. Yet expanding coverage across diverse inputs, multi-room layouts, and long-tail domains often breaks prompt fidelity, functional organization, or task feasibility.

### [CR-VLA: Compression-Robust Vision-Language-Action Models for Remote Deployment](http://arxiv.org/abs/2612.48262v1)

- 作者：Chang Wu, Yuqi Zhu, Gang He, Jiahao Shi, Guancheng Quan 等 7 人
- 提交：2026-12-30 · 分类 cs.RO · arXiv:2612.48262v1

Under limited bandwidth, remotely deployed Vision-Language-Action (VLA) models often require visual compression to meet runtime frequency demands, which inevitably degrades perception and manipulation performance.

### [Adversarially Robust Failure Monitoring for Vision--Language--Action Policies](http://arxiv.org/abs/2612.48217v1)

- 作者：Amirmohammad Farzaneh, Osvaldo Simeone
- 提交：2026-12-30 · 分类 stat.ML · arXiv:2612.48217v1

Vision-language-action (VLA) policies map camera images and natural-language instructions to robot actions, enabling a single model to perform a wide range of manipulation tasks.

### [VisuoSelf: Embodied Self-Recognition via Visuomotor Contingencies](http://arxiv.org/abs/2612.48206v1)

- 作者：Yunfei Feng, Chunyi Li, Shengyu Guo, Rui Qing, Jianbo Zhang 等 7 人
- 提交：2026-12-30 · 分类 cs.RO · arXiv:2612.48206v1

Multimodal large language models (MLLMs) are evaluated mainly on external abilities such as perception, reasoning, and task success, while internal capacities such as sense of agency remain little examined.

### [ESD: Beyond Data and Model Scaling for Embodied Self-Driving](http://arxiv.org/abs/2612.48132v1)

- 作者：Zixiang Ren, Dongxin Fu, Zhengzhi Yu, Xiaolei Chen, Haifeng Shi 等 11 人
- 提交：2026-12-30 · 分类 cs.RO · arXiv:2612.48132v1

Scaling end-to-end (E2E) autonomous driving typically relies on expanding dataset volume or online model capacity. Under standard trajectory imitation, however, each logged scene is supervised primarily by a single executed ego trajectory, leaving spatial context, short-horizon traffic dynamics, and multi-objective beh…

---

本期共收录 30 篇。
