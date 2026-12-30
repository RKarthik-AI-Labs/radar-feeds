# Paper candidates — 2026-12-30 (IST)

Generated 2026-12-30 07:24 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 3 new topic matches · 0 other new cs.IR · 3 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (3), highest score first

### GRAM: Geometric Relational Action Model for Robotic Manipulation
- arXiv 2612.40603 · v1 2026-12-24 00:00 UTC · 
- Authors: Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.40603
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided. To address this limitation, we propose a Geometric Relational Action Model (GRAM), a unified model that integrates geometric perception, relational modeling, and action proposal generation. Building on geometric features, GRAM explicitly decouples the modeling of task-relevant geometry for interacting entities and constructs relations between them. These relational representations are then decoded into action proposals to guide action generation. This design effectively mitigates shortcut learning, enabling the policy to adaptively exploit both visual world modeling and geometric reasoning. We further introduce RoboCasa-Geom to systematically evaluate spatial generalization, including interpolation and extrapolation as well as combinatorial and relational generalization, with controlled variations in lateral position, depth, and height. GRAM achieves leading performance on the RoboCasa GR1 Tabletop benchmark, its out-of-distribution variants, and RoboCasa-Geom. Experiments on a real-world IRON humanoid robot further demonstrate its effectiveness in spatial reasoning.

### Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation
- arXiv 2612.45387 · v1 2026-12-28 00:00 UTC · 
- Authors: Yu-Yang Sheng, Chang-Hsun Wu, Kuei-Chun Wang, Hung-Kai Chung et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.45387
- Full text: data/fulltext/2612.45387.txt

> Multi-robot manipulation requires robots to coordinate their actions while reliably performing their individual operations. Existing approaches often face a trade-off between decentralized policies that preserve per-robot controllers but lack global coordination context, and centralized policies that model team interactions but tightly couple coordination with joint action generation. In this paper, we introduce a multi-robot manipulation framework built on the principle of Look Ahead Together, Act Locally. Our method separates coordination from control through a shared predictive Brain and individual Action Experts. Given all robots' observations and a language instruction, the Brain learns a shared prediction of the collaborative future through alignment with future multi-view 3D features, and derives corresponding guidance for each Action Expert. The frozen Brain then guides independently adapted single-robot policies, enabling coordinated action while preserving their modularity. Experiments on RoboFactory and bimanual tasks in RoboTwin 2.0 demonstrate 86.8% and 73.5% average success rates, respectively, consistently outperforming decentralized and centralized baselines while preserving a modular interface that enables individual experts to be replaced without retraining the Brain or other controllers.

### Gamma-Zero (γ_0): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation
- arXiv 2612.44265 · v1 2026-12-28 00:00 UTC · 
- Authors: Jiakun Zheng, Zehao Yu, Feng Jian, Jiyuan Shi et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.44265
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects. Learning such coordination across diverse tasks and environments remains challenging, particularly given the cost of collecting large-scale whole-body demonstrations. In this report, we present γ_0, a coarse-to-fine world-action model for humanoid whole-body loco-manipulation. Our approach builds on the observation that the same hand-object interaction can be realized through different whole-body motions. This flexibility allows us to learn interaction priors from large-scale egocentric human demonstrations and use them to guide whole-body motion generation. γ_0 operates at three levels of abstraction. System 2 jointly predicts future egocentric video and interaction trajectories to indicate the high-level intent. Then System 1 generates the coordinated whole-body motion for humanoid robots that realize the anticipated interactions. The resulting motions are translated to low-level motor commands by System 0 via a high-frequency whole-body humanoid controller. Within a single denoising process, interaction-mediated asymmetric attention gives System 1 access to visual context only through the evolving interaction states of System 2. We train γ_0 on over 11,000 hours of egocentric manipulation demonstrations with varying levels of motion annotation. Extensive evaluations on LocoManiLab and HumanoidArena demonstrate the competitive performance of γ_0 across diverse humanoid loco-manipulation tasks, particularly those requiring sustained coordination between locomotion and object manipulation. In real-world experiments on the physical robot, γ_0 outperforms all evaluated baselines, demonstrating its ability to coordinate whole-body movements across successive interactions in everyday environments.

## Other new cs.IR papers, title only (0)

## Already listed on an earlier day, still inside the look-back window (3)
- Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning — https://arxiv.org/abs/2612.37570 (score 9)
- Real-Time Computer Use Agents with Asymmetric Self-Play — https://arxiv.org/abs/2612.41976 (score 8)
- Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models — https://arxiv.org/abs/2612.45073 (score 7)
