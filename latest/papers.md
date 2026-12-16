# Paper candidates — 2026-12-16 (IST)

Generated 2026-12-16 11:54 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 7 new topic matches · 0 other new cs.IR · 0 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (7), highest score first

### A Framework for Skill Gap Detection and Training Recommendation Using Large Language Models and Reasoning
- arXiv 2612.24647v1 · v1 2026-12-15 15:16 UTC · cs.IR
- Authors: Cedric Pruski, Celia Da Costa Pereira, Marcos Da Silveira, Gabriele Marconi et al.
- Topics: Brand/product recommendation, Ads · score 12 · found via search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.24647
- arXiv comment: ACM format, 24 pages
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> In a labor market shaped by automation and digital transformation, lifelong learning is essential for employability and workforce resilience. However, two major challenges limit effective upskilling and reskilling: identifying the competencies required for evolving occupations and selecting training opportunities aligned with individual learning needs. Job advertisements, resumes, and course descriptions often contain implicit, ambiguous, or inconsistent references to skills, making competency matching difficult at scale. To address this problem, we propose a hybrid artificial intelligence framework for personalized learning recommendation in workforce development applications. The proposed method combines generative artificial intelligence with symbolic reasoning in two stages. First, large language models enrich job and training documents with concepts from the European Skills, Competences, Qualifications and Occupations classification. To improve semantic consistency and interoperability, we introduce a graph-based disambiguation method that aligns generated annotations with standardized taxonomy concepts. Second, we develop a logic-based recommendation engine that identifies pedagogically relevant training opportunities according to learners existing competencies and targeted career paths. The framework follows the search-as-learning paradigm and integrates labor-market relevance criteria into the recommendation process. The approach is evaluated on real-world datasets using a manually annotated corpus and expert assessment from human resource specialists. Results demonstrate that the proposed hybrid artificial intelligence approach improves the accuracy and relevance of competency extraction and training recommendation, supporting scalable lifelong learning and intelligent workforce transition management.

### Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory
- arXiv 2612.24932 · v1 2026-12-15 00:00 UTC · 
- Authors: Hao Wu
- Topics: Citation & source selection · score 8 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.24932
- Full text: data/fulltext/2612.24932.txt

> Delta N-gram (arXiv:2610.31125) showed that a language model can write new facts into a sparse N-gram table with forward passes alone while keeping backbone weights frozen; the challenge is reading a fact back without repeating its write-time phrasing. We close the loop by using autoregressive generation as the memory address. In Looped Delta N-gram, a frozen backbone encodes evidence in 128-token blocks and writes bounded vectors into normalized 1-3-gram rows under a frequency-scaled radial cap and a differentiable frequency-priced quadratic program with budget B. At question time, with no evidence in context, a recite-then-answer readout restates supporting facts; each generated token forms the next 1-3-gram address before decoder layer 2, pulling stored continuations into the residual stream. We formalize the discounted least-squares write family, the budget's cross-row competition Jacobian, Bucket-Delta as bucket-local linear delta-attention, and a frozen expert-code fallback via binary cosine equivalence and a bivariate-normal surrogate. On frozen Qwen3-8B across 3,095 unseen questions, Mean-Slot answers 499/1,307 memory questions vs. 21 closed-book and 916 full-context (53.4% of full-context memory gain), outperforming direct readout by 17.5 pp and full context on two-hop bAbI QA2 (66.7% vs. 40.0%), with unwritten-text drift within check lines overall (0.0037 nats/token, 2.16% flips). Frozen-checkpoint diagnostics reveal a single-write vs. 16-round overwrite trade-off (Bucket-Delta 95.8% vs. Mean-Slot 25.0%) and isolate the three-condition failure boundary on natural text (HotpotQA, LoCoMo, 35,000-write chain). On Qwen3.8-Flash-Next's native table, the loop lifts memory answers from 38 closed-book to 135/1,307 (9.1% of the 1,065 net full-context gain from 38 to 1,103), with weaker 2%-step writes, above-line drift (0.0211 / 5.89%), and replicated HotpotQA derailment (38 -> 29/97).

### Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation
- arXiv 2612.13532 · v1 2026-12-08 00:00 UTC · 
- Authors: Moyang Liu, Chen Gao, Yuhang Zheng, Yujie Zang et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.13532
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> We introduce TouchAtlas, a large-scale vision-tactile-language-action dataset of 32,081 multimodal trajectories across 105 tasks and 26 contact behaviors, capturing diverse within-task strategies, shared contact behaviors under different task constraints, and outcomes spanning success, recovery, partial success, and failure. We further propose TouchCompass, a hierarchical visuo-tactile world action modeling paradigm that closes the tactile feedback loop at both the execution and prediction levels. Specifically, touch is integrated across three timescales. A slow visuo-tactile world action model jointly predicts future visual observations, tactile signals, and actions. A fast module corrects current actions with live touch. An intermediate module aggregates live touch and the resulting corrections into an Interaction State that modulates the ongoing denoising of the next chunk. In real-world experiments, TouchCompass achieves an average task score of 73.75, outperforming the strongest baseline by 23 points, and additional pretraining on TouchAtlas further raises it to 79.75. Experiments show robustness to contact perturbations, as well as generalization to unseen objects and initial positions. Project Page (Data, Code & Models): https://bl9cksheep.github.io/touch-in-the-loop/

### Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data
- arXiv 2612.19892 · v1 2026-12-12 00:00 UTC · 
- Authors: Renming Huang, Junxi Lai, Panpan Cai, Cewu Lu
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.19892
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Training a foundational vision-language-action (VLA) policy across robot demonstrations, human demonstrations, and unlabeled egocentric videos faces embodiment mismatch and asymmetric supervision. Under this heterogeneity, exact trajectories rarely transfer, whereas abstract behaviors do. To this end, we introduce Ego-MINT, trained on 11,128 h of heterogeneous robot and human data. Ego-MINT maps human hands to virtual parallel-jaw grippers, anchors actions in the initial head-camera frame, and encodes videos and actions into a shared coarse-to-fine behavior vocabulary via latent alignment and cross-modal reconstruction. The policy performs next-scale autoregressive behavior-token prediction, trained with adaptive prefixes for videos and full sequences for actions, and uses a flow-matching expert to ground the behavior tokens in continuous actions. Experiments show that Ego-MINT outperforms representative foundation policies such as π_{0.5} and GR00T in multi-task learning across LIBERO, RoboTwin, and RoboCasa365 and achieves significantly stronger out-of-distribution performance. Real-robot experiments show that Ego-MINT learns effectively from new human-robot data mixture.

### Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy
- arXiv 2612.22942 · v1 2026-12-14 00:00 UTC · 
- Authors: Jini Yang, Chenglin Cui, Seungryong Kim, Changjae Oh
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.22942
- Full text: data/fulltext/2612.22942.txt

> We present Track Action Model (TAM), which repurposes a pretrained video-diffusion 3D point tracker into a manipulation policy. From a single RGB-D observation and an instruction, TAM forecasts dense 3D scene motion anchored to the initial scene, and its action head reads these motion latents at task-relevant points to predict a complete sequence of robot poses and gripper commands. Trained only on synthetic data, TAM transfers zero-shot to real-world tasks with occlusion, distractors, and pouring, outperforming a video-generation pipeline and a simulation-trained VLM-based policy. With ten demonstrations, it learns new tasks and adapts to layouts where all baselines fail. Keeping dense track supervision during action learning improves both forecasting accuracy and task success.

### ScaleMore: Scaling Object Motion Representations for Robotic Manipulation
- arXiv 2612.22658 · v1 2026-12-14 00:00 UTC · 
- Authors: Shouwang Huang, Zihui Zhang, Jinxi Li, Hao Li et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.22658
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> World action models often struggle with synthesizing redundant pixels rather than modeling object physical dynamics. To address this, we introduce ScaleMore, a new framework that shifts the focus from pixel generation to spatiotemporal, object-centric motion generation. Our approach comprises three key components: 1) an embodiment-agnostic spatiotemporal motion representation extracting object dynamics from 3D foundation models without cross-embodiment alignment; 2) a large-scale motion pretraining paradigm on unannotated, multi-source videos that exhibits predictable empirical scaling laws; and 3) a joint motion-action post-training integrating motion priors into downstream robot policies via bidirectional attention. By enabling anticipated object dynamics to guide action generation, ScaleMore significantly improves physical reasoning and control. Extensive experiments across diverse simulated and real-world manipulation benchmarks demonstrate that grounding robot policies in scalable object motion representations yields superior generalization and execution performance.

### Hierarchical Policy Learning for Dexterous Manipulation: Status and Future
- arXiv 2612.24999 · v1 2026-12-15 00:00 UTC · 
- Authors: Yunsong Zhou, Kailin Li, Xiaosong Jia, Xuekun Jiang et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.24999
- Full text: data/fulltext/2612.24999.txt

> Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and existing surveys have rarely examined them from a system perspective. This survey divides a dexterous manipulation system into System~2 for task decision-making, System~1 for motion generation, and System~0 for contact execution. We review representative methods at each layer and the interfaces linking adjacent layers, then examine how task annotations, motion trajectories and contact data support training at each layer. On this basis, we put forward three views: a dexterous manipulation system should be layered by responsibility and feedback-loop structure, with System~1 and System~0 separated by the interaction-feedback loop and System~2 and System~1 separated by responsibility; the capability bottleneck of dexterous manipulation is moving down from task understanding at the upper layers to contact execution at the lowest layer; and contact data will become the key resource constraining further progress. Finally, we discuss the construction of a reusable contact-execution layer and the corresponding data and evaluation infrastructure, with the aim of informing future research.

## Other new cs.IR papers, title only (0)

## Already listed on an earlier day, still inside the look-back window (0)
