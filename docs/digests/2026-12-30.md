# arXiv 每日摘要 · 2026-12-30

> 自动抓取，方向：图像复原 / 低层视觉、大语言模型、具身智能。数据来自 arXiv API，仅收录最近两天提交的论文，标题与摘要保留英文原文。

## 图像复原 / 低层视觉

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

### [Learning Adaptive Metadata for Generative Space-Time Video Super-Resolution](http://arxiv.org/abs/2612.45600v1)

- 作者：Mingzhen Li, Jiaqi Guo, Haohong Wang, Aggelos K. Katsaggelos
- 提交：2026-12-28 · 分类 cs.CV · arXiv:2612.45600v1

Space-time video super-resolution (STVSR) reconstructs high-resolution, high-frame-rate video from sparse, degraded pixels, but a generative receiver cannot reliably recover source-specific structure that was never transmitted.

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

### [Trojan Workers in Decentralized LLM Inference](http://arxiv.org/abs/2612.47153v1)

- 作者：Niccolò Ronchetti
- 提交：2026-12-29 · 分类 cs.LG · arXiv:2612.47153v1

Decentralized AI worms such as Akvan shard an open-weight large language model (LLM) across compromised edge and IoT devices to generate exploits without a central server or kill switch.

### [PixelWorld: Physically Consistent Video Generation with Pixel Programming](http://arxiv.org/abs/2612.47147v1)

- 作者：Siyuan Ma, Ruotian Peng, Yuntian Wang, YuAn Wang, Yu Qi 等 14 人
- 提交：2026-12-29 · 分类 cs.AI · arXiv:2612.47147v1

Video generators produce visually realistic videos, yet still struggle with physical consistency. To better model physics, recent hybrid approaches decouple 3D simulation from diffusion rendering, but 3D scene construction can distort geometry or materials and downstream diffusion can still alter the prescribed motion.…

### [Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models](http://arxiv.org/abs/2612.47121v1)

- 作者：Akshit Srivastava, Pin-Yu Chen
- 提交：2026-12-29 · 分类 cs.LG · arXiv:2612.47121v1

Large Language Models (LLMs) are widely used for distributed inference, where separate instances of the model, each serving their own users, such as LLM-powered devices across a hospital's wards or agents from a multi-agent system.

### [EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots](http://arxiv.org/abs/2612.47105v1)

- 作者：Xiangru Jian, Zhiang Wu, Lingwei Gu, Wei Pang, Jimmy Lin 等 6 人
- 提交：2026-12-29 · 分类 cs.CL · arXiv:2612.47105v1

Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update. Existing CUAs generate repetitive outputs during decoding and rely on fixed post-action delays, making them inefficient and leaving the GPU underutilized.

### [Extraction of Adverse Drug Events Using Knowledge-enhanced Transformer-based Models](http://arxiv.org/abs/2612.47103v1)

- 作者：Yu Geng, Li Liu, William K. Cheung
- 提交：2026-12-29 · 分类 cs.CL · arXiv:2612.47103v1

Adverse drug events (ADEs) pose a significant challenge to patient safety and call for advanced methods to identify and extract them from clinical notes. We investigate two innovative approaches to improving ADE extraction.

### [Rethinking Evaluation Awareness in LLMs: What are we Measuring?](http://arxiv.org/abs/2612.47083v1)

- 作者：Darpan Aswal
- 提交：2026-12-29 · 分类 cs.CL · arXiv:2612.47083v1

Large language models can often recognise when they are being evaluated and deceptively `hide' their capabilities, undermining human oversight. Recent work monitors and steers this evaluation awareness (EA) with standard interpretability tools.

### [Shall be machined: A Framework for Reliable Generative AI over Industrial Governance Documentation](http://arxiv.org/abs/2612.47078v1)

- 作者：Dario Garigliotti, Bjarte Johansen, Jakob Vigerust Kallestad, Jan Arne Telle
- 提交：2026-12-29 · 分类 cs.CL · arXiv:2612.47078v1

A highly increasing interest for exploiting Generative AI has placed large language models (LLMs) at the center of many current solutions to a variety of information access and cognitive offloading tasks.

### [Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding](http://arxiv.org/abs/2612.47059v1)

- 作者：Jikai Wang, Mingliang Zhang, Haolin Chu, Zixv Jiang, Tianyu Liu 等 12 人
- 提交：2026-12-29 · 分类 cs.CL · arXiv:2612.47059v1

Speculative decoding accelerates large language model inference by pairing a lightweight drafter with parallel target verification. In long-context scenarios, high acceptance depends on distant context, creating a memory-context trade-off: O(1) sliding-window drafters discard long-range evidence, whereas full-history d…

### [DyBenchEval: A Comprehensive Evaluation Suite for Measuring LLM-as-Dynamic-Benchmarker](http://arxiv.org/abs/2612.47046v1)

- 作者：Pei Ke, Jingye Wang, Maolin Sun, Lan Wang, Haitao Peng 等 10 人
- 提交：2026-12-29 · 分类 cs.CL · arXiv:2612.47046v1

Dynamic benchmarking is an essential research direction in the evaluation of large language models (LLMs) to avoid data contamination. Although existing works have proposed LLM-based methods for dynamic benchmarking, a unified paradigm for performance comparison among different LLMs remains lacking, which hinders resea…

### [Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input](http://arxiv.org/abs/2612.46915v1)

- 作者：Jiwei Fang, Zhirui Fang, Xiu Li
- 提交：2026-12-29 · 分类 cs.AI · arXiv:2612.46915v1

Reasoning models spend substantial compute on long chains of thought yet freeze their input key-value cache after prefill, reading the prompt only once. Across four reasoning models, adding candidate facts cuts multi-hop accuracy by 10.4-24.0 percentage points.

### [MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory](http://arxiv.org/abs/2612.46914v1)

- 作者：Aditya Jain, Anmol Pandey, Liang Chen
- 提交：2026-12-29 · 分类 cs.CR · arXiv:2612.46914v1

Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid provenance to a real record in a real tenant, the agent's downstream recall of the event described by those fragments may fabricate facts across…

### [Safe in Words, Not in Deeds: Measuring the Stated-to-Enacted Safety Gap in Agentic Systems](http://arxiv.org/abs/2612.46899v1)

- 作者：Jingxian Shuai, Xiaobin Tan, Qirui Chen, Xufei Su, Quanxu Zhou 等 7 人
- 提交：2026-12-29 · 分类 cs.AI · arXiv:2612.46899v1

As large language models (LLMs) increasingly power agentic systems, evaluating whether stated safeguards carry over to tool-mediated execution becomes important. This paper studies the stated-to-enacted Safety Gap: a discrepancy between an agent's stated safety stance and its enacted behavior.

## 具身智能

### [When and How to Apply Visual Instructions for Vision-Language-Action Models](http://arxiv.org/abs/2612.46896v1)

- 作者：Aleksander Wojsz, Franciszek Sobota, Marek Cygan, Markus Wulfmeier, Mateusz Wyszyński
- 提交：2026-12-29 · 分类 cs.RO · arXiv:2612.46896v1

Vision-Language-Action (VLA) models require precise task instructions to reliably control robots. Visual instructions can reduce the ambiguity of language inputs and improve steerability by marking targets directly in camera images, but their effectiveness depends on when and how targets are marked.

### [Aligned by Default, Divergent on Request:Human LLM Judgments of Social Touch for Embodied AI](http://arxiv.org/abs/2612.46877v1)

- 作者：Hiroki Ishizuka, Chiaki Ishiguro
- 提交：2026-12-29 · 分类 cs.HC · arXiv:2612.46877v1

Embodied AI agents must decide when and how to touch people. An explicit request for touch expresses a person's preference but does not make every form of touch appropriate. We investigated whether large language models (LLMs) adjust their social touch judgments in response to such requests in the same way humans do.

### [Keep What You Know, Fix As You Go: Evolving Vision-Language-Action Models Beyond Demonstrations](http://arxiv.org/abs/2612.46774v1)

- 作者：Mingxi Jiang, Zikang Chen, Xinran Yu, Yasutaka Narazaki, Ziying Song
- 提交：2026-12-29 · 分类 cs.RO · arXiv:2612.46774v1

Self-training from verifiable outcome rewards has substantially improved the reasoning capabilities of large language models, yet directly applying this paradigm to recursive self-improvement (RSI) of generalist Vision-Language-Action (VLA) policies often induces performance degradation and skill forgetting.

### [RegICL: In-Context Robot Learning with Region-Level Retrieval](http://arxiv.org/abs/2612.46574v1)

- 作者：Ningwei Bai, Zonghao Yan, Jiarui Li, Liuhaichen Yang, Bojun Long 等 8 人
- 提交：2026-12-29 · 分类 cs.RO · arXiv:2612.46574v1

In-context robot policies adapt to new tasks by conditioning on retrieved demonstrations, without parameter updates. Whole-image retrieval, however, does not indicate which object to manipulate or where it is.

### [DuoFrame: Steering Vision-Language-Action Models Towards Robust Spatial Grounding](http://arxiv.org/abs/2612.46521v1)

- 作者：Yanyan Zhang, Xinpeng Li, Wang Yang, Chaoda Song, Shouren Wang 等 10 人
- 提交：2026-12-29 · 分类 cs.RO · arXiv:2612.46521v1

Vision-Language-Action (VLA) models offer flexible robotic manipulation, yet struggle with altered or missing spatial cues including viewpoint shifts and occlusions.

### [When the Gate Does Not Gate: Bounded Memory Injection with Normalized Direction for Vision-Language-Action Models](http://arxiv.org/abs/2612.46477v1)

- 作者：Huawei Ji, Siting Wang, Yuanhao Sun, Lei Ren, Kun Zhan 等 8 人
- 提交：2026-12-29 · 分类 cs.AI · arXiv:2612.46477v1

Memory-dependent manipulation requires robots to act on visual cues that are no longer observable. Existing memory-augmented vision-language-action (VLA) models retrieve history from an external memory bank and add it to the current representation as a gated residual.

### [Deixis: Following Counterfactual Robot Instructions through Two Points](http://arxiv.org/abs/2612.46275v1)

- 作者：Zijie Jin, Shuai Zhao, Chaomin Huang, Haoran Tao, Tianchi Xu 等 8 人
- 提交：2026-12-29 · 分类 cs.RO · arXiv:2612.46275v1

Vision-language-action models fine-tuned on robot demonstrations often ignore the instruction. Asked to pick up a ramekin where they were trained to move a bowl, they move the bowl. Deixis, named after words like "this" that refer by pointing, passes the instruction to the policy only as two points.

### [AlterVLA: A Vision-Language-Action Model with Latent Temporal Change Prediction for Autonomous Driving](http://arxiv.org/abs/2612.46243v1)

- 作者：Yihuan Wang, Zhiqi Xia, Zihe Wang, Yuqi Fan, Junjie Yao 等 10 人
- 提交：2026-12-29 · 分类 cs.AI · arXiv:2612.46243v1

Anticipating scene evolution can improve autonomous driving, but predicting complete future representations may devote modeling capacity to visual content already available in current observations.

### [BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications](http://arxiv.org/abs/2612.46224v1)

- 作者：Dahui Gao, Kewei Shi, Meishan Guo, Lu Liu, Ruonan Wu 等 69 人
- 提交：2026-12-29 · 分类 cs.RO · arXiv:2612.46224v1

High task success rates alone do not guarantee that Physical AI systems are ready for real-world deployment. Practical applications also demand high-quality task execution, efficiency, cost-effectiveness, safety, stability, and continual learning.

### [Can Embodied Agents Proactively Take Socially Appropriate Actions?](http://arxiv.org/abs/2612.46056v1)

- 作者：Yuto Shibata, Ryo Hachiuma, Liwei Jiang, Yu-Chiang Frank Wang, Yoshimitsu Aoki 等 6 人
- 提交：2026-12-29 · 分类 cs.CV · arXiv:2612.46056v1

General-purpose robots in homes share space with people whose behavior may call for a response, so the robots should act in a socially appropriate way while carrying out their tasks. For example, a robot should stop its task when a person collapses and check on them, or return the greeting when a person waves at it.

### [HomeHazard3D: Benchmarking Robot Safety and Reliabilityin Reconstructed 3D Household Scenes](http://arxiv.org/abs/2612.46049v1)

- 作者：Zhuowen Yin, Hongwei Wen, Zirui Wu, Jixiang Zhou, Chongyang Liu 等 8 人
- 提交：2026-12-29 · 分类 cs.RO · arXiv:2612.46049v1

Recent advances in embodied intelligence have significantly enhanced the perception, reasoning, and physical interaction capabilities of robotic systems. However, evaluating the risks and reliability of these models in complex household environments remains challenging, as robotic interactions can lead to hazardous con…

### [TCR-ARM: Tactile Context Representation and Action Refinement for Contact-Rich Robotic Manipulation](http://arxiv.org/abs/2612.46047v1)

- 作者：Shilin Zhu, Xincheng Yang, Haonan Jiang, Hang Sheng, Jingyi Wu 等 10 人
- 提交：2026-12-29 · 分类 cs.RO · arXiv:2612.46047v1

Contact-rich robotic manipulation depends on touch to resolve contact states that vision alone may fail to reveal. Yet tactile information should not influence control uniformly.

---

本期共收录 33 篇。
