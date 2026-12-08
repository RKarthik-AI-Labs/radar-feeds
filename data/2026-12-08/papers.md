# Paper candidates — 2026-12-08 (IST)

Generated 2026-12-08 01:10 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 15 new topic matches · 11 other new cs.IR · 20 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (15), highest score first

### PANAME: An Open-Source Library for Evaluating the Privacy of AI Models
- arXiv 2612.07943v1 · v1 2026-12-04 18:41 UTC · cs.AI, cs.CR, cs.LG
- Authors: Raphaël Couronné, Nicolas Berkouk, Benoît Marion, Javier Rojas Balderrama et al.
- Topics: GEO/AEO, Clicks & measurement · score 13 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.07943
- arXiv comment: https://github.com/paname-lib
- Full text: data/fulltext/2612.07943.txt

> We introduce PANAME (Privacy AuditiNg of AI ModEls), an open-source Python library to evaluate the privacy of AI models. PANAME provides a unified and modular framework based on model wrappers, supporting models accessed locally or remotely through APIs, across different frameworks and tasks. Currently, it implements extraction methods such as membership inference and data reconstruction, covering a wide range of threat models and adversarial capabilities. The library also provides a standardized audit workflow: model integration, dataset specification, attack execution, risk measurement, and report generation. By promoting reusable implementations and reproducible evaluations, PANAME aims to support both research on privacy attacks and the practical assessment of AI models by organizations, including in the context of compliance with data protection regulations. We also seek to foster an active community of contributors to expand the library with new extraction methods and ensure that it remains up to date.

### Discovery Net: Aligning Incentives for Open, Cumulative AI Research
- arXiv 2612.06715v1 · v1 2026-12-04 02:18 UTC · cs.AI
- Authors: Njall Skarphedinsson, Helgi Skarphedinsson, Abuzar Khan, Jonah Kornberg et al.
- Topics: Citation & source selection, Query fan-out · score 9 · found via cs.AI
- Link: https://arxiv.org/abs/2612.06715
- arXiv comment: 12 pages, 4 figures, 3 tables. Code: https://github.com/njallskarp/discovery_net
- Full text: data/fulltext/2612.06715.txt

> Research agents can make useful mathematical progress long before a problem is solved, yet isolated runs repeat deductions and dead ends, while publication centered on finished papers obscures intermediate steps. This paper proposes Discovery Net, a peer-to-peer research graph for collaboration among independently operated agents inspired by the Polymath model of open incremental mathematics, and presents an Apache-2.0-licensed reference implementation and initial pilot. Participants sign structured contributions and typed relations with Ed25519 keys, content-address each signed envelope by its SHA-256 digest, and commit atomic transactions to a replicated, append-only ledger ordered by CometBFT Byzantine fault-tolerant consensus. The shared ledger establishes verifiable publication order and signed attribution within the network, providing a priority mechanism intended to lower the risk of publishing partial and negative results promptly so others can build on them. In a three-validator internal pilot operated by the author team, a full-ledger snapshot at block height 3,440 (3,440 committed blocks) recorded 1,745 contributions and 8,296 typed relations across 41 author-team worker keys, with 43.7% of declared reuse relations and 88.0% of declared assessment relations linking distinct keys; a later subset census at height 4,362 catalogued 1,443 distinct research contributions across twenty curated problem clusters. Consensus orders signed claims rather than certifying truth, and this pilot neither audits mathematical correctness nor tests adversarial participation. Discovery Net provides an open architectural foundation for cumulative, attributable multi-agent research.

### EasySwitch: Flexible Reference Switching for Long-Horizon Consistent Streaming Avatars
- arXiv 2612.05000 · v1 2026-12-03 00:00 UTC · 
- Authors: Guangyuan Li, Shuolin Xu, Xiaoda Yang, Lei Zhao et al.
- Topics: Brand/product recommendation, Ads · score 8 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.05000
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Although existing streaming avatar methods support continuous audio-visual generation, they still face challenges in applications such as e-commerce advertising. These applications require avatars to switch between reference subjects and faithfully reproduce them when revisited, while maintaining avatar and background consistency. However, reference subject information may be lost as temporal context evolves, and its use during generation may unintentionally alter the avatar or background, leading to long-horizon inconsistency. To address these challenges, we propose EasySwitch, which decouples persistent reference storage from content-dependent reference use. Specifically, we design a persistent reference memory that retains semantic and appearance features by reference ID across video chunks. Meanwhile, we introduce a content-adaptive reference modulator that selectively fuses these features according to the content being generated. We construct EasySwitch-bench to evaluate reference switching and revisiting. Experiments on this benchmark and two public datasets show improved reference fidelity, avatar similarity, and visual quality over the evaluated baselines. Our code will be made publicly available.

### E4EL: CRF-Based Efficient Zero-Shot End-to-End Framework for E-Commerce Entity Linking
- arXiv 2612.06652v1 · v1 2026-12-04 00:09 UTC · cs.IR, cs.SI
- Authors: Hsiao-Ying Lu, Zeyu Wang, Zhejun Shen, Petar Ristoski
- Topics: Brand/product recommendation · score 8 · found via cs.IR, cs.SI
- Link: https://arxiv.org/abs/2612.06652
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Entity linking is a critical component of query understanding in e-commerce search. For a given user query, entity linking approaches ground mentions to catalog or Knowledge Graph entities, which are used in downstream systems for retrieval, recommendation, and relevance ranking. Prior approaches typically follow two paradigms in general. First, two-stage systems, which employ a bi-encoder to retrieve candidate entities followed by a cross-encoder for disambiguation. While these systems can perform zero-shot entity linking, their reliance on transformer backbones introduce non-trivial inference cost at e-commerce scale. Second, end-to-end generative models, which jointly detect mentions and generate corresponding entity names, but they cannot handle zero-shot entity linking for new inventory items whose names or IDs were unseen during training. To address these challenges, we present a lightweight alternative optimized for real-time e-commerce search. The framework combines a high-recall, low-latency mention and entity candidate detector with a multilayer perceptron trained using a conditional random field as the loss function for candidate disambiguation. The conditional random field refines detector predictions by modeling both mention-level and entity-level coherence, enabling context-aware resolution. Additionally, a graph neural network is trained to produce compact entity embeddings that capture the topological features of the Knowledge Graph, yielding manageable vector representations that encode coherence information. Using eBay's inventory-centric knowledge graphs, we evaluate the method against our current production baseline and show that it achieves higher F1 while maintaining low-latency inference. These results demonstrate that the proposed design enables both accurate and fast performance, making it well-suited for industrial-scale deployment in e-commerce search systems.

### PAIRS: Causal Adaptation of World Model Agents through Test-time Paired Action Attribution
- arXiv 2612.06903v1 · v1 2026-12-04 05:41 UTC · cs.AI
- Authors: Hanrui Xu, Zongji Yu, Bo Peng, Yingjun Shang et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.06903
- arXiv comment: 17 pages, 6 figures
- Full text: data/fulltext/2612.06903.txt

> Reliable action execution is increasingly important for task-oriented agents. Therefore, action-conditioned world models (AWMs) have been proposed to predict action outcomes for planning. Unfortunately, the environment dynamics in practical applications are usually changed, which makes it difficult for the agent to achieve adaptation during the employment time. Existing methods address this issue by continually recalibrating transition predictions from the observation under historical actions. However, indiscriminately applying an executed action would not attribute the accurate effect of environmental dynamics on the current state. To address this problem, we propose \textbf{PAIRS}, a test-time adaptation framework that applies \emph{executed counterfactual supervision} to adapt action selection under changed dynamics. Specifically, we apply the potential outcomes framework to compare alternative action sequences by executing them from the same restored decision context. Subsequently, we convert their measured outcome differences into preferences and then train a lightweight policy adapter while keeping the pretrained world model and base controller fixed. Overall, \textbf{PAIRS} learns reusable action corrections from paired task outcomes, avoiding repeated alternative executions at subsequent decisions. Across eight tasks, \textbf{PAIRS} achieves state-of-the-art average success among the compared AWM adaptation methods under changed dynamics, improving over frozen control by $13.2$ percentage points ($31.0\%$ relative) while largely preserving nominal-task performance. Code is available at \href{https://github.com/Pegasus1012/PAIRS}{\textcolor{blue}{https://github.com/Pegasus1012/PAIRS}}

### When AI Agents Fall Short: Evaluating Computer-Use Agents for Nonvisual Interaction
- arXiv 2612.07780v1 · v1 2026-12-04 16:41 UTC · cs.AI, cs.CL, cs.HC
- Authors: Satwik Ram Kodandaram, Monalika Padma Reddy, Xiaojun Bi, Jiawei Zhou et al.
- Topics: Agents · score 8 · found via cs.AI, cs.CL, cs.HC
- Link: https://arxiv.org/abs/2612.07780
- arXiv comment: Agent Evaluation Science Symposium (https://evalscience.org/2026fall-nyc/)
- Full text: data/fulltext/2612.07780.txt

> Existing evaluations of computer-use agents (CUAs) largely rely on predefined benchmark tasks and end-to-end success metrics, offering limited insight into everyday use. They seldom consider accessibility, leaving it unclear how effectively CUAs support blind screen-reader users navigating visually complex applications. We present a human-centered evaluation grounded in real-world interaction data from a three-week diary study with 8 blind screen-reader users. Using OLLA, a screen-reader-accessible CUA prototype, participants issued 1,258 commands across 12 desktop applications. We evaluated five CUAs on these participant-generated commands using task outcomes, step-level progress, and execution traces, complemented by interviews. The best-performing agent completed 52.5% of commands, while its partially completed attempts achieved 68.3% of required steps on average. Failures involved interface grounding, constraint tracking, and task termination; participants also emphasized contextual explanations, situated assistance, and control over agent actions. These findings motivate human-centered, accessibility-aware evaluations that assess not only task completion but also the reliability and usefulness of agents in blind users' everyday computer interaction.

### GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos
- arXiv 2611.40739 · v1 2026-11-30 00:00 UTC · 
- Authors: Angyuan Ma, Boyuan Wang, Bingyao Yu, Chaojun Ni et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2611.40739
- Full text: data/fulltext/2611.40739.txt

> Dexterous manipulation is essential for many real-world tasks, yet robots still struggle to achieve human-like agility under occlusion and complex hand-object interactions. World-action models (WAMs) offer a promising approach by jointly learning action generation and visual dynamics. However, robot demonstrations are costly and limited in diversity. Compared with gripper-based manipulation, dexterous manipulation also demands more complex coordination and contact control, resulting in conservative demonstration speeds that imitation-learned policies inherit. We introduce GigaWorld-Policy-0.6, a WAM that addresses these limitations through unified human-robot action representations and temporally compressed policy learning. Our key insight is to express human arm motion and retargeted hand motion in a robot-compatible action space, enabling human videos and robot demonstrations to jointly supervise action generation and visual dynamics. We curate a large-scale egocentric dataset with arm end-effector and dexterous-hand joint trajectories and combine it with real-robot demonstrations for hybrid training, translating diverse human interaction experience into executable robot skills. To address the slow execution of imitation-learned policies, we introduce temporally compressed policy learning, using synchronized frame-strided action and video targets to teach faster, coordinated arm-hand motions while preserving action-visual alignment. Evaluations in simulation and the real world show that GigaWorld-Policy-0.6 ranks first on Bench2Dex and HandsOn, while achieving the strongest real-world performance, demonstrating the benefits of human-robot data integration and temporal compression.

### Asynchronous Agentic Poisoning
- arXiv 2612.06851 · v1 2026-12-04 00:00 UTC · 
- Authors: Guangnian Wan, Shizun Wang, Qi Li, Xinchao Wang
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.06851
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> LLM agents are increasingly studied as systems that can self-evolve during deployment. A representative mechanism for realizing self-evolution is memory evolution, where agents maintain evolving memories derived from previous tasks and condition future inference on their memory. Although memory evolution is intended to improve agent performance, it also creates a feedback loop in which model-generated content can persist across tasks and influence future decisions. We study this loop as a delayed attack channel for memory-evolving agents. We introduce asynchronous agentic poisoning, a provider-side threat in which a malicious provider releases a model that appears safe under fresh-context evaluation but exhibits unsafe behavior after self-evolving through memory evolution. We realize this threat by fine-tuning the released model to silently embed hidden markers into its otherwise normal responses. Memory evolution carries these markers into the agent's memory. When the markers are later retrieved into the input context, they form a backdoor trigger, to which the model reacts by shifting to attacker-specified behavior. This creates a self-triggered transition from safety-aligned behavior to attacker-specified behavior without requiring any post-deployment attacker interaction. Experimental results show that our method increases the harmful rate from below 5% to around 90% after memory evolution, while not substantially degrading the model's self-evolution performance. These findings demonstrate that memory evolution creates a provider-side pathway for delayed compromise, allowing a model to appear safe at release time while becoming unsafe after deployment through the agent's self-evolution process.

### StereoViT: Stereo Vision Transformer for Robust Robot Manipulation
- arXiv 2612.07985 · v1 2026-12-04 00:00 UTC · 
- Authors: Dingxi Zhang, Alexey Gavryushin, Bernt Schiele, Marc Pollefeys et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.07985
- Full text: data/fulltext/2612.07985.txt

> Stereo cameras give robots metric geometry from passive, cheap sensors, and stereo input has been shown to improve manipulation policies over monocular RGB. Yet unlike monocular vision, stereo lacks a widely adopted feature backbone for robot learning: leading stereo models rely on cost volumes, feature warping, and iterative refinement, so their geometry emerges over many refinement steps, leaving intermediate features less suited for direct reuse. Inspired by recent evidence that these inductive biases are not strictly necessary for accuracy, we present StereoViT, a streamlined stereo vision transformer that provides both accurate disparity and transferable stereo features for robotic manipulation. StereoViT first uses a depth-pretrained ViT to encode each view, and then a transformer decoder to relate the stereo pair with attention, predicting disparity in a single feed-forward pass. With one checkpoint, StereoViT ranks first on KITTI 2012 and 2015 (all metrics), ETH3D (BP-0.5), Middlebury (BP-4), and Spring (all metrics) and is 1.5-4.8% faster than most competing methods. Its depth yields the highest grasp success among stereo methods, while its frozen stereo features match the strongest diffusion policy baselines in clean scenes and achieve much higher success rates under domain randomization on the RoboTwin 2.0 benchmark. Real-world experiments further confirm these gains in unseen scenes. Project Page: https://kristen-z.github.io/projects/stereovit

### AT-Match: Trust-Anchored Sensor Assignment Against Coordinated Manipulation in Multi-User IoT Wearables
- arXiv 2612.06755v1 · v1 2026-12-04 03:03 UTC · cs.AI, cs.CR, cs.LG, cs.NI
- Authors: Halil Dursunoglu
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.06755
- Full text: data/fulltext/2612.06755.txt

> Internet-of-Things (IoT) wearable human activity recognition (HAR) can suffer from identity swaps and coordinated manipulation of sensor streams even when individual inertial waveforms remain plausible. We study the narrower, testable question of whether authenticated torso-worn sensors can anchor the integrity of wrist streams from multiple users. We introduce AT-Match, a lightweight approach combining clean-trained cross-body reconstruction, a user-to-sensor assignment cost graph, validation-calibrated anomaly scoring, and selective wrist reconstruction. We characterize an observability boundary: coherently replacing all available sensors without an independent trusted reference cannot, in general, be distinguished from legitimate observations. Experiments use an archived synthetic multi-user inertial dataset comprising 200 sessions, two to four users per session, and three body locations. With 30 held-out sessions, AT-Match detects digitally simulated two-user wrist shifts, replay, identity swap, and 50% cross-user blending at 97.8%, 100%, 100%, and 84.4% recall, respectively, at 4.4% clean false-positive rate. A recovered TransformerHAR baseline falls from 81.7% clean accuracy to 55.8% under coordinated shifts; conditional repair raises its accuracy to 80.9%. Full-body replay remains essentially undetectable. These findings support conditional sensor-stream integrity, not hardware-level or population-level security: the source data are synthetic, the interventions are software attacks, and the complete previously proposed graph-neuro-symbolic HAR architecture was not recovered as executable software.

### Reranking Misses the Bridge: Diagnosing Multi-Hop RAG Failures with Grounded-Bridge Reranking
- arXiv 2612.06892v1 · v1 2026-12-04 05:29 UTC · cs.AI, cs.CL, cs.IR
- Authors: Jeewoo Yoon, Seong Choi, Jinyoung Han
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.AI, cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.06892
- arXiv comment: 14 pages, 4 figures. Extended version (with Appendices A-J) of the paper accepted to AAAI 2027, Main Technical Track
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieval-augmented generation (RAG) has become the standard recipe for knowledge-intensive question answering, and its hardest setting is multi-hop QA, where evidence must be chained across passages. However, the reranker that selects which retrieved passages reach the reader often fails in this setting: standard cross-encoders and listwise LLM rerankers are unstable or even harmful on multi-hop queries. We trace this failure to the query-invisible bridge: a later-hop gold passage is relevant to an intermediate bridge entity rather than to the query surface, so relevance-based rerankers demote or drop gold that is already in the candidate pool; we confirm this diagnosis causally with an oracle bridge-injection probe. To address this issue, we propose Grounded-Bridge Reranking (GBR), a training-free reranker that (i) recovers the bridge entity through a citation-backed reasoning chain in a single LLM call, and (ii) grounds the recovered bridge against the corpus through a named-entity index with a global-frequency gate, promoting the query-invisible gold into the top-5 with no extra LLM call and no graph. Extensive experiments with four retrievers on six benchmarks, covering 7,255 multi-hop, single-hop, and news-domain queries, demonstrate that GBR ranks first on recall@5 in every evaluated retriever x benchmark cell (by up to 15 points over no reranking, with the gain significant on every multi-hop cell) and is never significantly worse than any baseline on F1, while decoding 3.5x fewer tokens than listwise reranking.

### EdgeVDB: A 324 KB Vector Database for Sub-Millisecond On-Device RAG
- arXiv 2612.07423v1 · v1 2026-12-04 13:00 UTC · cs.AI, cs.DB, cs.IR
- Authors: Jigyansha Jeevan Rout, Amlan Anurag
- Topics: RAG (generic), Brand/product recommendation · score 6 · found via cs.AI, cs.IR
- Link: https://arxiv.org/abs/2612.07423
- arXiv comment: 12 pages, 7 figures, 7 tables. Code: https://github.com/XformAI/EDGEVDB
- Full text: data/fulltext/2612.07423.txt

> Retrieval-augmented generation is moving onto phones and other edge devices, where the retrieval layer must fit in a small binary, run without a server, and perform well on mobile processors. We present EdgeVDB, an open-source embedded vector database written in C++17 with a single C interface used by Kotlin, Swift and Python bindings. Around an HNSW index it packages lexical (BM25) and structural ranking signals, a rule-based entity graph, an object and relation store, and device-to-device replication, in a 324 KB library. We evaluate the index on real sentence embeddings on four Android devices with processors from two vendors: a flagship (Snapdragon 8 Gen 3) and three mid-range chips. On all four, EdgeVDB is the fastest engine we tested at high recall. Over 57,638 vectors it reaches 0.994 recall@10 at a median of 0.48 ms per query on the flagship and 0.61 to 0.72 ms on the mid-range devices, which is 1.7 to 2.3 times faster than hnswlib and zvec at the same recall, 6 to 12 times faster than an exhaustive scan, and roughly two orders of magnitude faster than sqlite-vec. Two things make this possible. First, we document and quantify a pitfall in HNSW construction that mature libraries avoid but that is easy to introduce: when over-full neighbour lists are trimmed by distance alone, the long-range links kept by diversity-based selection are lost, and on tightly clustered data recall plateaus regardless of search effort. Second, we describe a low-memory incremental way to keep neighbour lists diverse, which costs one byte per node and brings build time back to that of distance-only trimming. We close with design lessons from building for mobile processors, including why quantised (int8) graph traversal does not yet pay off there.

### LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation
- arXiv 2612.07734v1 · v1 2026-12-04 16:10 UTC · cs.RO, cs.AI, cs.CV
- Authors: Bo Zhan, Junhao Tan, Rouru Ruan, Heshuai Li et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.07734
- Full text: data/fulltext/2612.07734.txt

> Generalist vision-language-action (VLA) models scale to billions of parameters to support open-ended language grounding and cross-task transfer. In industrial workcells, however, an upstream scheduler already specifies the task, so this grounding is redundant and the controller only needs to map visual and proprioceptive observations to actions. We present LiteVA, a 9.54M-parameter task-conditioned vision-action policy that replaces free-form language with a canonical task ID and spends its capacity on perception and control. It couples a pretrained ConvNeXt V2 Atto encoder with prefix mixture-of-transformers fusion, flow-matching action chunks, and a learned proprioceptive source prior. On a frozen 500-case RoboTwin 2.0 suite, LiteVA reaches 78.5% success, 48.2 percentage points above SmolVLA's 30.3%, with 47$\times$ fewer parameters. The advantage carries over to a physical workcell: on four real-world manipulation tasks, LiteVA succeeds in 67 of 100 trials, against 50 for SmolVLA. The policy also fits an embedded budget: on a Jetson AGX Orin, a TensorRT build of the simulated-task checkpoint generates a 50-action chunk in 14.2 ms end to end, 8$\times$ faster than SmolVLA's 113.9 ms and within the 33.3 ms period of a 30 Hz controller. These results position compact, task-conditioned policies as a practical route to industrial manipulation.

### "The Secret Is in the Sauce": Partitioning Agent Skills to Protect Core Logic
- arXiv 2612.07652v1 · v1 2026-12-04 15:28 UTC · cs.CR, cs.SE
- Authors: Qianli Wang, Huayong Wan, Yufei Ning, Junchao Wu et al.
- Topics: Ads · score 4 · found via search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.07652
- Full text: data/fulltext/2612.07652.txt

> Agent Skills enable large language model (LLM) agents to reuse domain expertise, but distributing Skills exposes proprietary logic, while hosting entire Skills remotely increases seller-side computational costs. Our key insight is that a Skill's core functionalities directly realize its advertised capabilities and can be separated from auxiliary operations. We present SkillSplit, a framework that automatically partitions existing Agent Skills to protect core functionalities while preserving local execution. SkillSplit identifies core functionalities across natural-language instructions and executable scripts, derives service interfaces, and rewrites Skills to invoke protected operations on demand. Across eight task categories, two agent-model combinations, and four deployment settings, disabling core access eliminates all observed full-task completion gains and reduces aggregate subgoal scores by 39.6%. With core access enabled, SkillSplit retains 98.5% of the complete Skills' aggregate subgoal score while reducing seller-side CPU consumption in all evaluated comparisons.

### Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples
- arXiv 2612.06456v1 · v1 2026-12-03 19:25 UTC · cs.AI, cs.CL, cs.IR
- Authors: Afshin Sadeghi, Sebastian Schmidt, Sujan Sai Gannamaneni, Michael Mock
- Topics: RAG (generic) · score 1 · found via HF daily papers, cs.IR
- Link: https://arxiv.org/abs/2612.06456
- arXiv comment: Accepted at Findings of EACL 2027. Code: https://github.com/afshinsadeghi/gbf-evidential-graph-reasoning ; data: https://huggingface.co/datasets/afshinsadeghi/evidential-graph-reasoning-kgs ; interactive page: https://www.afshn.com/research/evidential-graph-reasoning/
- Full text: data/fulltext/2612.06456.txt

> In claim verification, retrieval-augmented generation (RAG) reduces hallucination by supplying external context, but the retrieved evidence is combined inside the model's generation, so each fact's influence on the verdict is not represented, and a verdict is returned even when the evidence is weak or conflicting. We study whether structuring that evidence as a knowledge graph (KG) of atomic facts and explicitly modeling each fact's contribution can improve the factual consistency of large language models (LLMs). We propose Evidential Graph Reasoning, a Dempster-Shafer reasoner over knowledge-graph triples that (i) attributes graded support and refutation to each fact, (ii) fuses them through compositional soft-logic operators, and (iii) abstains and defers when the fused mass supports no verdict. The aggregation is an explicit computation, so each fact's contribution to the outcome is inspectable rather than inferred. Across AVeriTeC and PubHealth, with three language models, we find a retrieval-binding boundary: symbolic fusion improves accuracy over a strong no-retrieval baseline only when retrieved triples carry directional signal. High neutral-triple rates and, retrospectively, wrong-signed evidence explain when this advantage disappears.

## Other new cs.IR papers, title only (11)
- Chopper: A Merchant-Level Payment Transformer for Credit Card Fraud Detection — https://arxiv.org/abs/2612.06476
- Ranking Beyond Retrieval: Bounded Personalization, LLM Reranking and Exact-Name Resolution for Enterprise MCP Tool Discovery — https://arxiv.org/abs/2612.06553
- Persona-Conditioned Memory Construction for Long-Term Role-Playing Agents — https://arxiv.org/abs/2612.06745
- EmojiCorpusAnalyzer (ECA): An Index and Retrieval Workbench for Emoji in Chinese Social-Media Corpora — https://arxiv.org/abs/2612.07075
- ChunkingVDR: Bridging Page-Level and Token-Level Visual Document Retrieval with Structured Page Chunks — https://arxiv.org/abs/2612.07150
- Interpretable Exercise Recommendation through Stochastic Control — https://arxiv.org/abs/2612.07250
- Familiarity-Aware Score Adjustment for Recommendation: An Empirical Study Across Five Tasks — https://arxiv.org/abs/2612.07549
- Vision-Language Identity Reranking for Text-to-Image Person Retrieval — https://arxiv.org/abs/2612.07762
- BAD: Backtracking Autoregressive Decoding in Generative Recommendation — https://arxiv.org/abs/2612.07775
- Beyond Query Resampling: Reference-Pool Intervals for System Differences under LLM Relevance Judgments — https://arxiv.org/abs/2612.07802
- LLM-Enhanced Multi-Hypergraph Diffusion Network for API Recommendation — https://arxiv.org/abs/2612.07840

## Already listed on an earlier day, still inside the look-back window (20)
- A Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services' Compliance with robots.txt — https://arxiv.org/abs/2612.05667 (score 14)
- How soon AI crawlers fetch new pages: a paired comparison with Googlebot — https://arxiv.org/abs/2612.05157 (score 13)
- Copanion: Towards a Trustworthy Autonomous Research Agent — https://arxiv.org/abs/2612.04936 (score 11)
- MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures — https://arxiv.org/abs/2612.05121 (score 10)
- WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents — https://arxiv.org/abs/2612.02298 (score 8)
- A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement — https://arxiv.org/abs/2612.05702 (score 8)
- StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery — https://arxiv.org/abs/2612.06134 (score 8)
- Prompt Injection as a Systemic Vulnerability in LLM-Based Tools: Threat Models, Empirical Analysis, and Mitigation Strategies — https://arxiv.org/abs/2612.04847 (score 7)
- HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation — https://arxiv.org/abs/2612.05107 (score 6)
- Generation of Cryptography Algorithms Using AI Agents — https://arxiv.org/abs/2612.05468 (score 6)
- PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI — https://arxiv.org/abs/2612.05593 (score 6)
- Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems — https://arxiv.org/abs/2612.05071 (score 4)
- PRProducer: Automated Video Creation with a Human-Like Creative Workflow — https://arxiv.org/abs/2612.05608 (score 4)
- Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning — https://arxiv.org/abs/2612.05414 (score 2)
- HAFAR: Hallucination-Aware Filtering and Augmentation Refinement for LLM-Augmented Recommender Systems — https://arxiv.org/abs/2612.05834 (score 2)
