# Paper candidates — 2026-12-02 (IST)

Generated 2026-12-02 01:11 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 2 new topic matches · 0 other new cs.IR · 0 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (2), highest score first

### Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation
- arXiv 2611.31098 · v1 2026-11-23 00:00 UTC · 
- Authors: Jinzhong Gu, Jiakai Chen, Xinyi Cao, Yan Shen et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2611.31098
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Scaling robot manipulation learning remains challenging due to the high cost of collecting real-world interaction data. Real-to-Sim-to-Real (Real2Sim2Real) offers a promising route by enabling policy learning in simulation grounded in real-world observations, yet scaling this paradigm across diverse tasks and physical interactions remains difficult. We introduce Real2Worlds2Real, a self-improving agentic framework that integrates scalable simulation-world construction with policy development. Given limited visual observations and task descriptions, its tool-orchestration harness constructs faithful digital twins and expands them into diverse, physically executable digital cousins. The agent adaptively selects tools and revisits construction decisions, using visual and execution feedback to refine geometry and physical behavior. Building on these worlds, the agent orchestrates policy development by coordinating data generation, policy learning, and refinement based on task requirements and simulation rollout feedback. Across both stages, the agent distills validated procedures into reusable skills that guide subsequent tasks. Experiments demonstrate improved world fidelity and successful real-world policy transfer, with performance gains from increasing world diversity and interaction-data volume. Skill reuse further improves world-building efficiency and long-horizon task success.

### Harness^2: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation
- arXiv 2611.41846 · v1 2026-11-30 00:00 UTC · 
- Authors: Zekai Li, Jiayi Yu, Jinlu Zhang, Leyao Wei et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2611.41846
- Full text: data/fulltext/2611.41846.txt

> Robot agents built on vision-language models (VLMs) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact. These agents improve by rewriting prompts, programs, and skill libraries around fixed models and generic tools, but what fine-grained tasks lack cannot be written: perception precise to the millimeter, and control fast and reliable enough for contact. These capabilities must be trained, and training them for each task is still human engineering. We present Harness^2, in which a coding agent takes over this engineering. In simulation, the agent builds the harness that a VLM deploys: it trains a visuomotor skill for each stage of the task that the VLM cannot control, and a visual localizer for each stage that it cannot perceive precisely. The skills learn from experts trained with reinforcement learning, and the agent is used off the shelf with a method note that is the same for every task. On eight fine-grained RoboDojo tasks, Harness^2 raises average success to 69.0% from 38.5% for the best previous performance per task; on a real dual-arm robot, without real-robot demonstrations, it outperforms a VLA trained on 100 real demonstrations per task on both insertion tasks.

## Other new cs.IR papers, title only (0)

## Already listed on an earlier day, still inside the look-back window (0)
