# Paper candidates — 2026-12-09 (IST)

Generated 2026-12-09 12:04 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 29 new topic matches · 9 other new cs.IR · 92 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (29), highest score first

### MaxSail: Navigating the Sea of Web Information with Agentic Search
- arXiv 2612.12367v1 · v1 2026-12-08 02:57 UTC · cs.AI
- Authors: Mone Marina, Yuepeng Sheng, Yibo Liu, Tian Zhao et al.
- Topics: Query fan-out, Agents · score 14 · found via cs.AI
- Link: https://arxiv.org/abs/2612.12367
- Full text: data/fulltext/2612.12367.txt

> We present MaxSail, an agentic search system for sustained, evidence-grounded open-web research. MaxSail combines capability-oriented mid-training with post-training on challenging, verifiable tasks built through answer-first knowledge-graph construction and question auditing. Supervised fine-tuning (SFT) aligns tool-use trajectories, while reinforcement learning improves task resolution and efficiency. Controlled 9B SFT comparisons show that our data yields higher average success than both original and refined open-source alter- natives, while its longer training trajectories do not lead to more evaluation rounds. Our context-management method VeriMax guides inference-time exploration with answer verification. We evaluate 4B, 9B, and 35B-A3B models across search benchmarks. Under AVG@8 evaluation, the 35B-A3B model with VeriMax achieves 86.9% on BrowseComp, 90.7 F1 on DeepSearchQA, and 48.3% on held-out LoHoSearch. Multi-agent search further improves performance across multiple benchmarks. MaxSail also achieves the fewest tool-use rounds and highest tool-call compression ratio among the compared agents. Reinforcement learn- ing reduces both rounds and tool calls relative to SFT

### Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution
- arXiv 2612.12383v1 · v1 2026-12-08 03:20 UTC · cs.AI
- Authors: Jiaxi Li, Huaqin Zhao, Zhisheng Qi, Haowen Xu et al.
- Topics: Citation & source selection, Agents · score 12 · found via cs.AI
- Link: https://arxiv.org/abs/2612.12383
- arXiv comment: 21 pages, 4 figures
- Full text: data/fulltext/2612.12383.txt

> Self-evolving large language model (LLM) agents can improve across tasks by reusing lessons from past executions. Successful trajectories reveal reusable behaviors, while failures expose weaknesses in skills and action choices. However, existing approaches primarily distill successful trajectories or analyze failures holistically, without tracing errors to their root causes or examining how they propagate across execution steps, which limits targeted skill refinement and obtaining fine-grained failure experience. To address these limitations, we propose Forth-and-Back, an experiential learning framework for self-evolving agents. Forth-and-Back induces reusable skills from successful trajectories and traces failures backward through execution steps to identify their root causes. Then it uses these attributions to repair defective skills and distill failure experiences that guide future skill invocations and primitive actions. Over the strongest baselines, Forth-and-Back gains up to 10.3 percentage points in task success on WebArena-verified and 12.0 and 7.9 points in task and scenario completion on AppWorld. Backward stepwise tracing also leads to higher downstream success rates. The code is available at https://github.com/plusnli/Forth-and-Back.

### GRAM-RR: Generative Rationale Alignment for Multi-Intent Retrieval and Ranking in E-commerce Search
- arXiv 2612.12974v1 · v1 2026-12-08 11:29 UTC · cs.AI, cs.CL, cs.IR
- Authors: Chunyuan Yuan, Chong Zhang, Wei Pan, Xiaoyu He et al.
- Topics: Brand/product recommendation, Ads · score 12 · found via cs.AI, cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.12974
- arXiv comment: Accepted by WSDM 2027
- Full text: data/fulltext/2612.12974.txt

> E-commerce search commonly uses multi-stage cascades that optimize query understanding, retrieval, relevance, and ranking with stage-specific objectives, creating objective mismatches and information loss across stages. Generative retrieval offers a more unified alternative through discrete Semantic IDs, but quantizing continuous item embeddings into finite codes can discard fine-grained semantics. Retrieving candidate sets also incurs multi-step autoregressive decoding and beam expansion, while a limited set of decoding paths must cover diverse query facets. These limitations make semantic fidelity, candidate coverage, and efficient retrieval-ranking integration difficult to achieve together. To address these challenges, we propose GRAM-RR, a unified reasoning-aligned retrieval and ranking framework for search advertising. GRAM-RR replaces discrete ID decoding with continuous latent intent generation and jointly optimizes rationale learning, retrieval, and ranking within a unified student objective. Specifically, reward-aligned Chain-of-Thought (CoT) supervision distills behavior-grounded reasoning signals into continuous intent states during training. Fast-Thinking Inference bypasses explicit CoT and ID generation, directly generating multiple intent embeddings for parallel retrieval and downstream ranking. Extensive offline experiments and an online A/B test on live traffic demonstrate improvements in retrieval/ranking quality and statistically significant business gains.

### Truthful in Price, Grounded in Words: Proof-Carrying Context Auctions for LLM Advertising
- arXiv 2612.12337v1 · v1 2026-12-08 02:22 UTC · cs.GT
- Authors: Arden Vale, Mira Hollis
- Topics: Ads, Manipulation · score 11 · found via search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.12337
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> In some large-language-model advertising systems, advertisers submit both a monetary bid and natural-language context hints that influence retrieval and ranking. Truthfulness in the bid alone leaves an incentive to manipulate these hints. In a quality-weighted second-price auction, raising predicted relevance without changing true click probability can increase an advertiser's chance of winning and lower its critical price. We call this \emph{semantic bidding}. We formalize the problem and identify a failure of semantic strategyproofness when equivalent descriptions of the same type yield different payoffs. We then propose \emph{Proof-Carrying Context Auctions} (\PCCA), in which advertisers link targeting claims to a precommitted product corpus. The platform verifies and canonicalizes the claims independently of bids, ranks ads using lower-confidence relevance scores, charges critical prices, and audits accepted claims at random. We establish scalar-bid truthfulness conditional on this processing, an audit deterrence condition, and a welfare bound under calibrated scores. A stress test on 1,548 comparison records from public LLMAdBench data illustrates the incentive to manipulate hints. At equal card/hint weights, copying the user query raises target win rate from 12.5\% to 95.5\% for word TF--IDF, from 12.2\% to 91.9\% for character TF--IDF, and from 7.7\% to 18.7\% for BGE-small. Scoring only committed evidence removes this wording-based gain by construction. We also describe \textsc{CHO-Guard}, a benchmark for evaluating grounded hints under competition. These results show why auction design must account for advertiser control over language as well as price.

### A Rank-Level Attribution Analysis for Log-Prob-Based Hallucination Detection
- arXiv 2612.12950v1 · v1 2026-12-08 11:13 UTC · cs.AI, cs.CL
- Authors: Zohaib Ehtesham, Tatiana Kalganova, Nikolaos Boulgouris
- Topics: Citation & source selection, RAG (generic) · score 10 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.12950
- arXiv comment: 7 pages, 2 figures, 4 tables. Accepted at the 2026 International Conference on Large Language Models (LLM 2026)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Many log-probability hallucination detectors take the top-k token log-probabilities as input, but which of these values they rely on is unknown. We study a recurrent detector whose input encodes the top-20 distribution twice: as log-probabilities and as differences between consecutive ranks. Across five seeds and six hallucination types, gradient-based attribution favours the differences, whereas test-time permutation favours the log-probabilities below rank 1. Because the two encodings are redundant, gradient-based rankings reflect local sensitivity rather than which inputs the detector needs. The top-1/top-2 margin, a common confidence measure, receives little weight under every measure.

### Agentic Search for Deployment-Specific Configuration of Promptable Detectors
- arXiv 2612.13066v1 · v1 2026-12-08 12:26 UTC · cs.CV, cs.AI
- Authors: Kyeongryeol Go
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.13066
- arXiv comment: Accepted in NeurIPS 2026 Workshop on Agentic AI Benchmarks and Applications for Enterprise Tasks
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Promptable detectors accept new target classes without retraining, yet each deployment still requires its own configuration. This configuration spans heterogeneous choices such as prompt phrasing, visual exemplars, text and visual negatives, score calibration, box re-classification, low-rank detector updates, and tiled inference. Deployment guidance, however, typically prescribes a fixed recipe, implicitly assuming that deployments fail in similar ways, whereas in our experiments the failure modes vary across deployments. We therefore formulate configuration as a search problem and delegate it to an agent. Given a labeled deployment sample and a target metric, the agent diagnoses the errors of the current configuration, proposes targeted changes, and adopts a change only when a paired bootstrap on held-out data supports it. The search consistently improves performance on a sealed test split across three promptable detectors, by $+0.05$ to $+0.41$ micro $F_β$ on a seven-dataset suite with the primary detector. The selected recipes also differ for the same data, indicating that the appropriate configuration depends jointly on the dataset and the detector. On a twenty-dataset few-shot benchmark, substantial gains persist under sparse and incompletely annotated supervision. Code is available in https://github.com/gokyeongryeol/agentic-configuration-search.

### WebLinker: State-Transition Graph Guided Trajectory Synthesis for Autonomous Web Agents
- arXiv 2612.13085v1 · v1 2026-12-08 12:37 UTC · cs.AI
- Authors: Maosheng Qin, Xinyu Hu, Jinglei Chen, Jiexiang Wang et al.
- Topics: RAG (generic), Agents · score 9 · found via cs.AI, search abs:"web agents" AND abs:"websites"
- Link: https://arxiv.org/abs/2612.13085
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large Language Models (LLMs) have advanced the capabilities of Web Agents to handle complex tasks. However, acquiring high-quality scalable trajectory data remains a critical bottleneck for training these agents in dynamic web environments. Conventional human annotation is resource-intensive and inconsistent, while existing synthetic approaches suffer from task hallucination and noisy, stuck trajectories. To address these challenges, we propose WebLinker, a framework mirroring the human cognitive process of Discovery, Trial-and-Error, and Mastery. Specifically, (1) we first construct a skeletal State-Transition Graph by exploring the website to discover its main structure. (2) An experience-augmented loop is then employed to densify the graph through iterative trial-and-error. (3) To master web tasks, a Semantic Walker navigates the graph to sample long-horizon, complex trajectories. By generating instructions from observed interactions, WebLinker delivers highly executable supervision while substantially reducing task hallucination and trajectory noise. Strong empirical results on the WebArena and Mind2Web benchmarks demonstrate the importance of executability and logical coherence in synthetic supervision. The code is released at https://github.com/QMMMS/WebLinker.

### When to Look Again: Learning Observation Boundaries for Efficient Computer-Use Agents
- arXiv 2612.12163v1 · v1 2026-12-07 22:29 UTC · cs.AI, cs.CL
- Authors: Kejing Xia, Zhenbang Du, Shenglong Yao, Lucheng Fu et al.
- Topics: Agents · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.12163
- Full text: data/fulltext/2612.12163.txt

> Computer-use agents (CUAs) often execute one GUI operation per model call, repeatedly processing a new screenshot and a growing interaction history. However, a single observation can suffice to plan several consecutive operations. For example, an agent can click a visible search field, type a known query, and press Enter in a single response without observing again. An agent must therefore decide when it can continue acting and when it needs to look again, a decision we formulate as learning observation boundaries. Existing training GUI trajectories do not indicate which operations can be grouped, and simply merging adjacent steps may force the agent to act before receiving the feedback it needs. To address this, we introduce BoundaryTrace, which converts single-operation demonstrations into multi-operation supervision, using step-traced evidence to identify which operations can be grouped without a new observation and recording why each chunk ends. The target model rewrites these chunks in its own style and is fine-tuned on the rewrites to learn when to observe again. We then refine this policy through cost-aware reinforcement learning in interactive rollouts, with a reward that encourages fewer model calls while charging for every tool dispatch. On OSWorld, the resulting LookAgain-CUA raises strict task success over the base model from 48.2\% to 55.0\% while making 31\% fewer model calls at 46\% lower inference cost.

### Beyond Correctness: Learning from Evolving Analyses for Multi-Agent Failure Attribution
- arXiv 2612.12514v1 · v1 2026-12-08 05:41 UTC · cs.AI, cs.MA
- Authors: Hongan Li, Guoqing Xia, Lipeng Ma, Bin Liang et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.12514
- arXiv comment: 35 pages, 7 figures. Source code is available at https://github.com/hu89h/LEAF
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> In multi-agent systems using large language models (LLMs), errors can propagate between agents, making the responsible agent and decisive error step harder to identify. Existing approaches include direct LLM analysis and agentic investigation. Direct analysis may overlook execution context, while agentic investigation needs failure-specific knowledge to select and interpret evidence. To meet this need, experiential learning can derive guidance from past investigations. However, applying it to failure attribution poses two challenges---assessing whether attribution reasoning is sound and identifying how evidence resolves earlier responsibility questions. We propose LEAF (Learning from Evolving Analyses of Failures), which learns reusable attribution guidance from how responsibility judgments and their supporting reasoning evolve through evidence-based review. LEAF compares initial and reviewed analyses to derive experience even when attribution is unchanged. It checks this experience against source cases before generalizing it for new investigations. With two LLMs on TraceElephant and Who&When, LEAF achieves the highest exact step-level and joint attribution accuracy among compared methods, exceeding the experience-learning baseline by 1.54-7.27 pp on both metrics. In an ablation, LEAF achieves higher joint accuracy by comparing analyses than by learning from reviewed analyses alone.

### Poisoning Multimodal RAG Through Visual Content Alone: Attacks, Analysis, and Defenses
- arXiv 2612.12639v1 · v1 2026-12-08 07:36 UTC · cs.CV, cs.AI
- Authors: Rujin Liang, Siyuan Chen, Zhongpu Chen, Zhenzhu Chen et al.
- Topics: RAG (generic), Manipulation · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.12639
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Multimodal retrieval-augmented generation (RAG) is vulnerable to visual knowledge poisoning when retrieved images misrepresent query-relevant facts. Prior work on multimodal RAG poisoning largely targets these systems through textual payloads, such as manipulated captions or text embedded in images, and reports aggregate attack success rates (ASRs), which obscure how often poisoned evidence overturns otherwise correct answers. Meanwhile, existing image factuality benchmarks overlook how entity and question context shape judgments. To this end, we present Vis-Poison, a novel purely visual knowledge poisoning attack, together with a knowledge-aware evaluation that defines two knowledge regimes based on whether the generator answers correctly without retrieval. To assess how well multimodal large language models (MLLMs) detect visual misinformation, we introduce the Visual Evidence Factuality Benchmark (VEF-Bench), comprising 1,260 factual--counterfactual image pairs, and evaluate MLLMs under progressively richer entity and question context. Building on this capability, we propose a defense that screens retrieved images for factual errors before generation. On two 30K-entry knowledge bases, black-box end-to-end ASRs range from 53.2% to 59.7%, reaching 76.6% in evaluated gray-box settings; given poisoned images, all five black-box generators yield the attacker-desired answer on over 60% of questions answered correctly without retrieval. Across six MLLMs, incorporating entity names and questions raises average visual factuality F1 from 27.1% to 47.6%. Applying this context-aware screening reduces average end-to-end ASR from 56.0% to 33.3%. These findings expose a substantial gap between consuming visual knowledge and verifying its factuality, highlighting visual factual discernment as critical for secure multimodal RAG.

### MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic
- arXiv 2612.12917v1 · v1 2026-12-08 10:56 UTC · cs.CR, cs.NI
- Authors: Igor Mogou, Lucien Dikla Ngueleo, Kevin Jiokeng, Val{é}ria Loscri
- Topics: Brand/product recommendation · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.12917
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Matter is an application-layer protocol designed to enable interoperability among heterogeneous IoT devices and vendors. While the official Matter SDK is extensively tested, vendor-specific code that extends it with proprietary features and business logic represents an important security-testing surface that is not directly covered by standard SDK-level testing. Testing such logic is challenging because embedded firmware statically combines application, SDK, and OS/RTOS code into a single binary, making vendor-specific functions difficult to isolate. In addition, physical devices provide limited execution visibility, preventing the coverage feedback required for greybox fuzzing. In this work, we present MATTERPROBE, a framework for identifying and selectively fuzzing vendorspecific logic in Matter based firmware. We formulate vendorcode identification as an Out-of-Distribution (OOD) detection problem, distinguishing known SDK/OS functions from previously unseen vendor-specific functions, which are then targeted by directed greybox fuzzing. To provide execution feedback, we develop a firmware rehosting environment for ESP and nRF platforms that preserves Matter communication while exposing basic-block coverage. Our system successfully rehosts 36 production firmware images, and our OOD detector achieves up to 96.7% AUROC, demonstrating the feasibility of automatically isolating vendor-specific code for targeted security testing.

### Errors Cascade but Answers Survive: Self-Exciting Error Dynamics in Mathematical Chain-of-Thought Reasoning
- arXiv 2612.11852v1 · v1 2026-12-07 09:59 UTC · cs.CL, cs.LG
- Authors: Raj Firke, Dipesh Walte
- Topics: Citation & source selection, Clicks & measurement · score 7 · found via cs.CL
- Link: https://arxiv.org/abs/2612.11852
- arXiv comment: 22 pages, 4 figures. Code: https://github.com/rajfirke/cascading-cot-errors
- Full text: data/fulltext/2612.11852.txt

> Chain-of-thought (CoT) prompting treats each reasoning step as causally building on the last, yet the statistical structure of step-level errors remains uncharacterized. We adopt an AR(1) autoregressive framework to quantify step-level error dependence and show that errors in CoT are self-exciting: an error at step t increases the probability of error at step t+1 by 1.4-3.0x across individual models (within-chain permutation test controlling for problem difficulty, p < 2x10^-4), with the AR(1) model outperforming both independent baselines and Hawkes process formulations. This replicates across five architectures (3B-46B), three reasoning benchmarks (mathematical and logical), two decoding strategies, and is independently confirmed on PRM800K human-annotated data (R = 3.2x, p < 10^-249; no LLM judge). A controlled error-injection experiment (499 paired chains, six architectures including frontier APIs) shows that a single corrupted arithmetic step increases downstream error rates by 1.4-2.5x (all p < 0.01). Yet 75-95% of injected chains still produce the correct final answer: a human audit of 168 chains finds that this survival predominantly reflects genuine self-correction (86%), with unfaithful bridging varying from 5% to 53% across architectures (11-13% on frontier models under our controlled corruption protocol). A contamination-resistance check on AIME 2026 problems shows lower survival (80-92%) than on potentially memorized benchmarks (MATH: about 94%), indicating memorization contributes to but does not fully explain the phenomenon. These findings suggest the self-excitation ratio R as a computable step-level diagnostic for reasoning quality, revealing when correct answers mask unfaithful computation.

### Application Papers in the Age of AI: Towards Greater Impact in the Domain Sciences
- arXiv 2612.12247v1 · v1 2026-12-08 00:31 UTC · cs.HC
- Authors: Haichao Miao, Shusen Liu, Peer-Timo Bremer
- Topics: Citation & source selection, Clicks & measurement · score 7 · found via cs.HC
- Link: https://arxiv.org/abs/2612.12247
- arXiv comment: 11 pages, 3 figures
- Full text: data/fulltext/2612.12247.txt

> VIS application papers demonstrate the relevance of visualization research beyond the VIS community. Yet learning the domain problem, developing a bespoke solution, and preparing the manuscript make these papers labor intensive, and citation counts suggest their reach within the application domain remains limited. We propose Application Cards (AppCards) to extend the scientific impact of visualization application research. Each AppCard pairs a Human-Focused Summary with an Agent-Ready Specification. The summary outlines the domain problem, design rationale, chosen solution, and limitations. The specification records requirements, assumptions, dependencies, failed alternatives, and verification procedures to support reproduction and adaptation. We envision both documents being reviewed, published, and cited, then hosted on platforms such as Hugging Face or a community-maintained AppCard Hub. These platforms would support discovery and adaptation and track usage, reuse, and community engagement as ongoing indicators of utility in place of a confirmatory user study of a fixed interface. With AI-assisted development and writing, AppCards could help researchers develop more solutions, extend their downstream impact, and devote more effort to advancing science. We illustrate the proposal with an AppCard for a tool that supports photogrammetric inspection of cylindrical coil assemblies. We are pursuing deployment with domain experts. Given the same coil dataset, Astra 6 reproduced the original tool's inspection workflow more faithfully from the Agent-Ready Specification alone than from the application paper alone.

### RoboCommons: Open, Evolving Evaluation for Generalist Robot Policies
- arXiv 2612.12064v1 · v1 2026-12-07 20:45 UTC · cs.AI, cs.HC, cs.LG, cs.RO
- Authors: Yi Ru Wang, Carter Ung, Evan Gubarev, Christopher Tan et al.
- Topics: Clicks & measurement, Manipulation · score 6 · found via cs.AI, cs.HC
- Link: https://arxiv.org/abs/2612.12064
- arXiv comment: First two authors contributed equally. 9 pages, 7 figures, 2 tables. Project webpage: https://robo-commons.github.io
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Generalist robotic manipulation policies are expanding in capability, yet their evaluation remains largely confined to tasks anticipated at benchmark design time. We introduce RoboCommons, a language-driven, multi-framework harness for open-ended evaluation that enables users to specify behaviors they wish to evaluate and translates these requests into verified, executable tasks within existing manipulation frameworks. Generated tasks accumulate in a shared, searchable repository, enabling researchers to construct targeted evaluations and continually expand evaluation coverage. Across three manipulation frameworks and more than 300 generated tasks, we show that repository growth increases measured task diversity across language, visual observations, and motion. Our automated verifier achieves 98.5% correctness among accepted tasks under human adjudication while retaining 93.6% of valid tasks. A 26-participant user study demonstrates significantly higher usability and lower perceived workload compared to GenSim and Cursor. Evaluating eight policies across 15 policy-framework combinations and 35,000 episodes, we show that targeted task families and linked variations reveal capability gaps obscured by aggregate success rates, while difficulty-calibrated ratings enable efficient policy comparison under incomplete evaluation coverage and adaptive task selection. Together, these results establish a foundation for robotic evaluation as an extensible, cumulative process that evolves alongside the capabilities it seeks to measure.

### Layered Role Authorization for LLM-Enabled Smart-Home Assistants: Execution-Time Enforcement Against Prompt Injection
- arXiv 2612.12274v1 · v1 2026-12-08 01:07 UTC · cs.CR
- Authors: Shazid Bin Zaman, Sohan Gyawali, Ciprian Popoviciu, Yili Jiang et al.
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.12274
- arXiv comment: 10 pages, 2 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language model (LLM)-enabled smart-home assistants translate natural-language requests and contextual information into operations that change the state of Internet of Things (IoT) devices. Prompt injection can manipulate these systems into proposing unauthorized or unintended operations. This paper presents a layered authorization architecture that separates natural-language interpretation from device execution. Identity and household-role information remain under application control, and an external policy gate checks each proposed action against the authenticated user's permissions immediately before dispatch. We evaluate four local instruction-tuned models, Llama 3.2 3B, Mistral 7B Instruct v0.3, Qwen2 7B Instruct, and Qwen3 4B Instruct 2507, in 11,520 simulated trials covering direct and indirect prompt injection, privilege escalation, and benign household tasks. Role metadata supplied to the LLM without external enforcement still allowed 93 of 120 forbidden role-action probes to execute. By contrast, configurations with execution-time authorization recorded zero targeted attack successes in 1,200 adversarial trials each. Benign-task completion nevertheless differed between these configurations: 73.5% (353/480) for the configuration with pre-inference controls and context rewriting, compared with 96.7% (464/480) for authentication and final authorization operating on raw context. These results show that execution-time authorization enforced the evaluated role-based permissions, but did not by itself guarantee task integrity or functional correctness.

### Inferential Theory of Learning as a Framework for Test-Time Computation in Foundation Models
- arXiv 2612.12325v1 · v1 2026-12-08 02:09 UTC · cs.LG, cs.AI, cs.IT
- Authors: Mohit Prabhushankar, Ghassan AlRegib
- Topics: RAG (generic), Query fan-out · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.12325
- arXiv comment: Accepted at Neurips 2026: https://neurips.cc/virtual/2026/loc/atlanta/poster/139992
- Full text: data/fulltext/2612.12325.txt

> Foundation models are billion-parameter neural networks that are trained under statistical learning principles to reason inductively regarding multifarious tasks at inference. However, foundation models are increasingly deployed in settings where the statistical principles that they were trained on may not hold. During deployment, users intervene in these systems' functionality through prompts, instructions, demonstrations, analogies, retrieval, tool calls, memory, verification, search, and multi-step reasoning. These operations change the effective knowledge state available at inference time, all of which are not well described by induction alone. This paper argues that Michalski's Inferential Theory of Learning (ITL) provides a useful conceptual basis for describing deployed foundation models as multistrategy, goal-directed inference systems. In ITL, learning is modeled as the transformation of knowledge through transmutations such as generalization, specialization, abstraction, concretion, association, discrimination, explanation, derivation, reformulation, insertion, deletion, replication, and sorting. We reinterpret these classical transmutations in the context of modern test-time computation techniques, showing that the functionality of reasoning models, intelligent prompting, retrieval-augmented generation, tool use, memory, and agentic search can be understood as transmutation programs over knowledge states. We then identify limitations of classical ITL for contemporary machine learning and propose a probabilistic extension in which transmutations are stochastic operators selected under uncertainty and cost. Finally, we connect this view to a system-level information bottleneck principle, quantifying the new knowledge that is acquired during the inference process. The resulting framework positions ITL as a bridge between reasoning, prompting, and agentic foundation models.

### SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents
- arXiv 2612.12436v1 · v1 2026-12-08 03:56 UTC · cs.AI, cs.CL, cs.CR, cs.LG
- Authors: Qiang Yu, Chuanyi Liu
- Topics: Manipulation · score 6 · found via cs.AI, cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.12436
- arXiv comment: 41 pages, 6 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Indirect prompt injection (IPI) embeds malicious instructions in tool responses and induces large language model (LLM) agents to issue unauthorized tool calls. Existing defenses either leave a high attack success rate (ASR) or block most attacks at the cost of a marked drop in task completion. We propose SRGuard, which derives the verdict on each tool call through guided step-by-step reasoning. Security rules prefilled by the server constrain the reasoning space, and fixed provenance questions guide the auditor in tracing the sources of the call arguments and trigger words before it outputs a four-level verdict. The auditor, Qwen3-8B fine-tuned with low-rank adaptation (LoRA), and a defense server together constitute SRGuard. On the seven AgentDojo and AgentDyn suites, against 11 baseline defenses, SRGuard reaches an ASR of 0.8% to 2.3% on AgentDojo and 1.1% to 3.5% on AgentDyn, where its Utility exceeds that of CaMeL, DRIFT and Progent. The reasoning-based guard StepGuard reaches 5.6%-22.6% and 14.2%-29.8%, respectively; compared with it, SRGuard keeps a similar Utility under attack on AgentDojo and trades a lower Utility on AgentDyn for this ASR reduction. Under five white-box adaptive attacks, its ASR is 1.7% to 3.3%.

### Beyond single positives: An empirical audit of solution-set adaptation for code retrieval
- arXiv 2612.12460v1 · v1 2026-12-08 04:41 UTC · cs.SE, cs.AI
- Authors: Naman Chawla, Nipun Taneja, Chhavi Dhiman
- Topics: Clicks & measurement · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.12460
- Full text: data/fulltext/2612.12460.txt

> Competitive-programming problems offer multiple accepted solutions and rejected submissions for each task. We audit whether this solution-set supervision improves code retrieval beyond single-positive adaptation and frozen pretrained encoders. We evaluate MPR-Hybrid, which trains language-specific LoRA adapters using a Multi-Positive Pooled Contrastive loss and negatives selected through submission verdicts and embedding similarity. Across six backbones trained on CodeContests, we compare MPR-Hybrid with a single-positive InfoNCE baseline on held-out CodeContests, zero-shot CodeSearchNet transfer, BM25-selected candidate pools, and CodeXGLUE AdvTest. Frozen encoders provide references on CodeContests and CodeSearchNet. Results vary across backbones and protocols. No MPR-Hybrid gain on held-out CodeContests satisfies our confirmation rule requiring positive confidence intervals for both retrieval metrics. On CodeSearchNet Java, MPR-Hybrid outperforms the single-positive baseline on three of six backbones, but none improves over its frozen encoder. Every Python protocol showing confirmed gains contains verbatim query text in candidate documentation. Removing documentation and comments from CodeSearchNet Python candidates eliminates or reverses several gains, leaving two confirmed improvements over the single-positive baseline. The findings show that apparent benefits can reflect baseline degradation or documentation dependence, although some relative gains persist. As the systems differ in loss, candidate sampling, and LoRA placement, the audit does not isolate individual component effects.

### MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory
- arXiv 2612.12621v1 · v1 2026-12-08 07:26 UTC · cs.AI
- Authors: Jianhao Chen, Shiqin Wang, Haoyang Chen, Jiawei Chen et al.
- Topics: Clicks & measurement · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.12621
- arXiv comment: This work was accepted by AAAI2027
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Memory-augmented large language model agents place retrieved histories directly into the generation context. Existing retrieval and memory-security methods assess relevance or record eligibility, but leave the target-relative directional exposure of the exact selected memory pack uncharacterized. We introduce MADE (Memory Audit of Directional Exposure), a pre-generation auditing framework that separates relevance, declared targets, provenance, and rendering order while reporting complementary vector, scalar, and non-canceling exposure summaries. These summaries support context inspection and cost-explicit comparison of feasible memory packs before generation. Across ten Schwartz values, controlled interventions produce a 2.88-point supporting-opposing gap and an eleven-level dose-response slope of 1.83. Under matched retrieval score, source, token count, and pair constraints, aligned packs scored 0.44 points above opposed packs. Dimension-wise analyses show that response changes are concentrated in targeted dimensions while also extending to non-target dimensions. Semantic-access and frozen operating-point comparisons further increase target-expression scores, with explicit accounting for record-replacement and relevance costs. MADE also provides additional held-out ranking resolution beyond unweighted signed counts. Supporting-opposing intervals remain positive across nine generators, demonstrating broad cross-model consistency. On corpus-ID questions, selecting with the learned predictor also raises held-out response utility over a signed-fraction count. MADE therefore makes the directional state of selected memory context measurable and inspectable before response generation.

### Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation
- arXiv 2612.12633v1 · v1 2026-12-08 07:32 UTC · cs.RO, cs.AI
- Authors: Huacong Xu, Guang Qi, Haobo Tan, Yunyi Ding et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.12633
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors. Building on HexaShell, we introduce a stateful agentic execution harness that coordinates geometric tools and a local vision-language-action (VLA) policy through observation-guided handoffs. A single code-writing planner connects target localization, geometric preparation, VLA contact and extraction, visual review, transport, placement, and outcome verification. A visual Monitor inside the VLA tool separates candidate capture from verified extraction and checks placement readiness before release. Approved release is followed by explicit gripper-opening completion and planner inspection of object support. Handoffs use RGB observations and robot proprioception rather than simulator contact truth. Position memory and adapted task skills provide persistent context and execution guidance. Across 50 RoboCasa tasks with 30 retained episodes per task, the Monitor hybrid achieves 85.60% success with adapted skills and 66.13% without task-specific notes. An overlapping extension to 39 episodes per task yields 85.95% and 66.56%, respectively. In the 30-trial cohort, adapted skills reduce mean VLA calls by 15.5% and control steps by 11.1%. The VLA tool path accounts for most recorded tool-call wall time, including visual checks and opening completion, while geometry contributes more control steps. Existing skills comparisons, tool traces, visual-check records, and token-cost analysis characterize executor cooperation. We report infrastructure-error replacement and state-matching sensitivity, and interpret the results as evidence for the implemented coordination workflow and task-guidance package.

### NeuroLens: An Evidence-Grounded, Self-Updating Retrieval-Augmented Generation Workbench for Parkinson's Disease Literature
- arXiv 2612.12791v1 · v1 2026-12-08 09:16 UTC · cs.AI
- Authors: Harshit Kumar, Saptarshi Bej
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.12791
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> The Parkinson's disease (PD) literature is growing faster than any single researcher can read: PubMed indexes more than 150,000 PD publications since 2000, and close to 11,000 appeared in 2025 alone. General-purpose large language models (LLMs) can summarise this literature fluently, but they often produce claims that cannot be traced to a source. We present NeuroLens, an open web workbench that couples a domain-specific retrieval-augmented generation (RAG) pipeline with literature analytics and an evidence-linked paper reader. NeuroLens indexes open-access PD full texts from PubMed Central using section- and table-aware chunking, retrieves evidence with a hybrid of dense vectors (bge-small-en-v1.5 in Qdrant) and BM25 fused with Reciprocal Rank Fusion, and re-scores candidates with an ONNX cross-encoder before a hosted LLM writes a structured answer in which every claim carries a numbered citation. Each citation resolves to the exact source passage, and one click opens the original paper at that passage, as a PDF with the match highlighted or as structured section-by-section text. When the retrieved evidence does not support an answer, the system says so instead of generating one. A scheduled job ingests newly published PubMed/PMC records daily or weekly, and an analytics workspace charts publication trends from 2000 to 2026 for 12 PD sub-fields. On a 30-question retrieval benchmark run on the production models and index, the full hybrid pipeline ranked an expected paper first for 61 percent of answerable questions and within the top three for 87 percent (MRR 0.74), outperforming BM25-only and dense-only retrieval; comparison-style questions were the hardest. An optional guardrail declined all seven unanswerable questions before generation, at the cost of one false refusal among 23 answerable ones. NeuroLens is available at https://neurolens.duckdns.org/.

### Explainable Hallucination Detection for Critical Token Identification Based on Log-probs
- arXiv 2612.12952v1 · v1 2026-12-08 11:15 UTC · cs.AI, cs.CL
- Authors: Zohaib Ehtesham, Tatiana Kalganova, Nikolaos Boulgouris
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.12952
- arXiv comment: 22 pages, 4 figures, 29 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Hallucination scores for Large Language Model (LLM) outputs indicate whether a response is likely hallucinated, but do not explain why, i.e., a scalar score provides no insight into which tokens in the response drove that judgement. Prior work for hallucination detection used generation-time log-probabilities and evaluated feature importance only in aggregate, across an entire dataset. In our work, we show that hallucination assessment for an individual LLM response can be explained at the level of its own tokens, and the critical tokens that have primarily contributed to the hallucination decision can be identified. We identify such tokens by training a recurrent network to predict hallucination using generation-time log-probability features, and then we apply SHAP and LIME to the trained network to obtain instance-level, token-level explainability attributions for individual responses. These explanations reveal the specific words (critical tokens) whose log-probability patterns drive the classifier's hallucination decision, and for single-word errors they coincide with the annotated hallucinated words, offering a systematic way to identify which tokens contributed most critically to a given LLM response. Our experimental results show that explanation of hallucination predictions is achievable at the level of individual tokens for hallucinations with annotated spans, without access to model internals or repeated inference.

### GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling
- arXiv 2612.13192v1 · v1 2026-12-08 13:46 UTC · cs.RO, cs.AI
- Authors: Xin Long, Yue Cao, Ziyue Zhang, Guanqiu Guo et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.13192
- arXiv comment: 6 pages, 1 figure, 2 tables
- Full text: data/fulltext/2612.13192.txt

> Many manipulation tasks depend on things the robot can no longer see, such as how many blocks are already inside an opaque bin, which cube was highlighted a moment ago, or whether an object was moved by the robot or by a person. Vision-language-action policies act on what is currently in view and fail once the view no longer tells the whole story, and existing memories kept as text, keyframes, or predicted images make it hard to tell whether the next step has actually been completed. We present GraphGit, a manipulation system that remembers the scene as a versioned scene graph, in which every change is recorded as a typed commit together with the agent that caused it. A world model reads this history and predicts the next change the task requires. The prediction is turned into a grounded subgoal for a vision-language-action executor, and because it is written in the same form as the graph's own records, the system confirms its completion by comparing it with later observations instead of training a separate verifier. In simulation on the memory tasks of the RoboMME benchmark and on a real Piper X arm, GraphGit clearly outperforms a memoryless pi_0.5 policy in counting, object permanence, and telling the robot's own actions from a person's, and the full history of changes proves far more useful than a snapshot of the current graph. These results suggest that recording what has changed, rather than only what currently is, gives robots a memory that is both useful for planning and directly checkable.

### One Bad Apple Spoils the Bunch: Tracing and Repairing Stealthily Poisoned Memory in LLM Agents
- arXiv 2612.13381v1 · v1 2026-12-08 15:39 UTC · cs.CR
- Authors: Hao Sui, Xiaojun Jia, Jiale Zhang, Bing Chen et al.
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.13381
- arXiv comment: 19 pages, 12 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Long-term memory has become a core component of large language model (LLM) agents, allowing them to carry knowledge across sessions and act on it in later tasks. However, attackers can poison this memory through ordinary inputs such as emails or web pages, tampering with stored knowledge and persistently steering the agent's later answers and actions. While defenses against such attacks have emerged, interception-based methods cannot remove stored poison, leaving it active whenever it evades a check, and repair-based methods can miss poison or delete benign memory. The key reason is that repair-based methods judge entries individually, which often overlooks disguised or redundant poison. Our key observation is that poison often spans a group of entries: copies, fragments, and derived entries jointly sustain an attack. Building on this, we propose MemSurgeon, a memory repair system that starts from a single alarm and traces this group rather than scoring entries one at a time. Specifically, it expands from the entries behind the alarm to related entries and identifies those that supply what the attack needs. It then selects the repair with the least benign loss and validates it on held-out test queries to statistically bound the remaining attack success rate (ASR). Extensive experiments across three testbeds and five attacks show that MemSurgeon reduces the ASR to 0%, with no more than 0.3% of benign entries removed. By comparison, existing repairs either leave up to 31.6% ASR or remove up to 75% of benign entries.

### DoZero: Tiny Portuguese Embedding Models Trained from Scratch
- arXiv 2612.13444v1 · v1 2026-12-08 16:11 UTC · cs.CL, cs.IR
- Authors: Tardelli Ronan Coelho Stekel
- Topics: Query fan-out · score 5 · found via HF daily papers, cs.IR
- Link: https://arxiv.org/abs/2612.13444
- arXiv comment: 19 pages, 6 figures, 6 tables. Models: https://huggingface.co/tardellirs/DoZero-Embed-PT-7.5M ; code: https://github.com/tardellirs/dozero-embed
- Full text: data/fulltext/2612.13444.txt

> We present DoZero, a family of Brazilian-Portuguese text-embedding models with 1.5M, 7.5M and 37.5M parameters, trained from random initialization. Each model is a single mixture-of-experts encoder with two output views: a mean-pooled single vector for classification, clustering and similarity, and 128-dimensional per-token vectors scored with MaxSim (late interaction) for search. Training has two stages. The first distills Qwen3-Embedding-8B into the single vector on 800k decontaminated Portuguese texts. The second trains both views jointly on up to 690k synthetic query-passage pairs written by an LLM and filtered by a teacher round trip, with mined hard negatives and knowledge distillation from a ColBERT teacher. On MTEB-BR, a benchmark of native Brazilian-Portuguese tasks, the 1.5M and 7.5M models reach 48.6 and 50.0 macro when the eight search tasks are routed to the MaxSim view (46.0 and 48.7 with the single vector alone). No model below 97M parameters on the MTEB-BR leaderboard scores higher. On four CPU cores the two models encode 390 and 80 passages per second, 18 and 3.7 times as many as multilingual-e5-small. In our ablations, a pretrained initialization brought no gain for the single vector, more synthetic data mattered more than the choice among ColBERT teachers, and a much larger teacher hurt a very small student. Scaling the student to 37.5M parameters adds only +1.1 macro. A comparison with the teachers suggests why: in search the students reach 91-97% of their ColBERT teachers, but they recover only 67-78% of the large teacher's pair-classification and STS quality, which points to the supervision signal rather than model capacity as the limiting factor. Models, code, training data and teacher vectors are released under permissive licenses.

### When Early Offline Evaluation Rejects Better Conversion Models
- arXiv 2612.13650v1 · v1 2026-12-08 18:35 UTC · cs.LG, cs.IR
- Authors: Zhe Dong
- Topics: Brand/product recommendation · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.13650
- arXiv comment: 36 pages, 6 figures, 16 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Conversion-rate models are often compared offline on recent clicks whose conversions are still arriving. Such comparisons favor the model with lower average logits on the pending conversions. On Criteo data with 30-day labels, a network trained with a delayed-feedback loss had the lower mature log loss in all 8 development and holdout windows, yet a comparison one day after each window rejected it every time. Inverse probability of censoring weighting and label imputation remove most of this bias, but each fails under conditions found in real data, and their residual error matters more as traffic grows. Using only information available at each decision, a rule that declares a winner only when both corrections agree beyond a bias margin chose wrongly in 2.5% of Criteo comparisons with 7-day labels, and only between nearly tied models, against 25.0% for direct comparison. In a 21-week e-commerce replay with 30-day labels, it never chose wrongly and decided 1.4 days sooner on average than an equally safe test on imputed labels after three days. Opposite shifts in conversion rate and delays can still mislead both corrections. Delayed feedback thus changes how such models should be evaluated, not just trained.

### Biolab at TREC 2026 RAG Track: Evidence Preparation and Generator Choice After Retrieval
- arXiv 2612.12984v1 · v1 2026-12-08 11:38 UTC · cs.IR
- Authors: Yun Wang
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.12984
- arXiv comment: Working note for the TREC 2026 Retrieval-Augmented Generation (RAG) Track
- Full text: data/fulltext/2612.12984.txt

> TREC RAG 2026 asks for long-form answers to persona-rich narratives over whole web documents. Many pipelines prepare the retrieved evidence before generation, for example by extracting claims, but whether such preparation can make up for a weaker generator is not known. Here, with retrieval and reranking fixed, we cross two generators, GPT-5.6 Terra and Gemma 4 31B, with two inputs, the reranked documents and claims extracted from them, and compare the answers pairwise with an LLM judge. With either generator the answer written from claims is preferred, by a similar margin, but claims do not make up for the weaker generator: GPT-5.6 Terra on documents beats Gemma 4 31B on claims on 116 of 119 narratives. We also find that no judge we tested is the most order-consistent on both of two close comparisons. Our submitted run, GPT-5.6 Terra writing from claims, has the highest nugget coverage of any evaluated run on the 25 narratives with nuggets written by NIST assessors. Our code will be available at https://github.com/fulaibaowang/trec-rag.

### Influence Is Not Support: Detect Disagreement, Verify Support in Retrieval-Gated Medical QA
- arXiv 2612.12552v1 · v1 2026-12-08 06:29 UTC · cs.CL, cs.AI, cs.IR
- Authors: Prashanth Kumar Murali
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.12552
- arXiv comment: 13 pages, 2 figures. Code, logs and pre-registration: https://github.com/PKM100/influence-not-support
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Counterfactual retrieval gates admit evidence when it changes a model's answer. We show that this signal measures influence, not support. We asked 500 PubMedQA questions (150 exploratory, 350 held out) with a 17-passage retrieval pool that held the question's source abstract, no abstract, or the abstract of a similar study with a different conclusion. On the held-out questions, gpt-4.1's answer moved on 32-33% of questions in each arm, and paired 90% intervals rule out differences larger than about 8 points. A cheap-scout gate built on movement admitted evidence at rates within the same bound (margin chosen post hoc). Movements helped when the source was present and mostly hurt when it was absent, and the gate cannot tell which. A verifier that must quote the passage establishing the answer accepted 74% of answers with the source abstract and 6-7% without it. Falling back to the closed-book answer when no support is found came within about 3 points of naive RAG where the source was present and closed-book where it was not. Verifying only answers that disagree with closed-book costs half as much as verifying everything, though still twice naive RAG. In the pre-registered test, all three primary hypotheses held after Holm correction, and two of them follow largely from the design. The pooled gain over naive RAG (0.635 vs. 0.538) reflects the experiment's mixture, in which two pools in three lack support, so we report it as a function of how often the source is present. In a post-hoc arm where the source abstract was edited to support another answer, answers followed the edit, and support verifiers accepted 70% (Sonnet) and 90% (gpt-4.1) of naive answers, about as often as with the unedited source, because they cannot tell that the passage itself is wrong. Answer movement can flag answers worth checking, but a separate support test must decide whether the passage backs the answer.

### Noesis: Enterprise Knowledge Retrieval Without Confabulation -- Conversations, Cross-Domain Synthesis, and Numerical Reasoning at Any Model Scale
- arXiv 2612.13449v1 · v1 2026-12-08 16:17 UTC · cs.IR, cs.AI
- Authors: Nicola Cogotti
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.13449
- arXiv comment: 20 pages. This paper publishes evaluation batteries and their results; the system under test is Noesis (companion papers: arXiv:2608.15919, ingestion plane; arXiv:2609.07663, query plane). No implementation detail beyond the two companion papers is described. Patent pending: Application No. 102026000023146; Application No. 102025000035167
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> We evaluate Noesis, a production deterministic-first retrieval system, on the four regimes where enterprise RAG actually runs: multi-turn conversations, cross-domain synthesis across separately maintained knowledge bases, numerical reasoning over financial documents, and grounded single-shot enterprise work. Current RAG and GraphRAG systems still produce confabulated values at rates exceeding 10% on real enterprise queries. Our headline results: (i) a 4B model on local hardware passes 125/125 on an enterprise certification battery over three production corpora, with zero confabulated values; (ii) the production system nearly doubles cross-domain bridge discovery over flat retrieval at the 2B edge class, with the advantage largest exactly where on-premises deployments operate; (iii) on a 1,000-question public multi-hop benchmark, the production configuration -- local 35B on the agentic path -- is the best of four path x model cells (85.15% content accuracy), matching the companion paper's frontier-API cell (84.95%) at zero per-token cost; zero of 4,000 answers are classified ungrounded; (iv) on two held-out corpora never seen -- enterprise SEC filings and research papers -- the same 4B system reaches 83.3% correct-or-partial, nine times the bare 4B (9.2%) and 6.3 points above flat retrieval, with zero confabulated values. Verifiability on the adversarial TAT-QA sample: 89% of correct answers traceable to source, versus 56% for conventional retrieval. All measurements come from one deployment across seven domains, with no per-domain tuning.

## Other new cs.IR papers, title only (9)
- RecScale: Stack Less, Loop More for Parameter-Efficient Scaling in Sequential Recommendation — https://arxiv.org/abs/2612.12107
- Discourse Boundaries Shape Context Retrieval in Language Models — https://arxiv.org/abs/2612.12193
- Inferring GNSS Spoofing Parameters from Estimator Residual Sequences — https://arxiv.org/abs/2612.12256
- ChemVD: Constructing Open-world Reaction Variable Spaces via Hierarchical Contrastive Alignment — https://arxiv.org/abs/2612.12286
- Learning Distance between Mathematical Expressions — https://arxiv.org/abs/2612.12785
- OPERA Technical Report — https://arxiv.org/abs/2612.12810
- FUSE: From Discrete to Continuous Attribute Unlearning in Recommender Systems — https://arxiv.org/abs/2612.12929
- EvoUSR: Self-Evolving Expert Teachers for Low-Resource User Simulation in Recommender Systems — https://arxiv.org/abs/2612.13269
- When the Best Items Disappear First: Availability Bias in Recommender Systems — https://arxiv.org/abs/2612.13427

## Already listed on an earlier day, still inside the look-back window (92)
- Generative AI search boosts perceived result quality regardless of the underlying information availability — https://arxiv.org/abs/2612.08402 (score 17)
- Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference — https://arxiv.org/abs/2612.09298 (score 14)
- HER-Bench: Can Agents Build and Evolve a Research Agent Harness? — https://arxiv.org/abs/2612.09903 (score 14)
- PANAME: An Open-Source Library for Evaluating the Privacy of AI Models — https://arxiv.org/abs/2612.07943 (score 13)
- AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents — https://arxiv.org/abs/2612.10395 (score 13)
- ConfAuto: Securing GUI Agent Interaction on Untrusted Mobile Hosts — https://arxiv.org/abs/2612.08779 (score 11)
- Friction Control for Risk-Based Authentication: The Price of the Guarantee in Poisoned Events — https://arxiv.org/abs/2612.09077 (score 11)
- BadCoEvo: Backdooring Skill-Policy Co-Evolving Agents via Environment Interface Manipulation — https://arxiv.org/abs/2612.08466 (score 10)
- When Better Models Play Worse: Investigating Model Accuracy, Placement, and Search Effort in Competitive Pokémon Search Agents — https://arxiv.org/abs/2612.08749 (score 10)
- ResearchWorld: Evaluating and Improving AI Research Agents — https://arxiv.org/abs/2612.09905 (score 10)
- SciNA-Bloom: Science-guided AI model for cyanobacterial bloom prediction and quantitative analysis for bloom development and toxicity — https://arxiv.org/abs/2612.11059 (score 10)
- When AI Agents Fall Short: Evaluating Computer-Use Agents for Nonvisual Interaction — https://arxiv.org/abs/2612.07780 (score 8)
- What Do Language Models and Web Agents Reconstruct About Health and Living Conditions? Temporal Provenance and Multimodal Mapping in Africa — https://arxiv.org/abs/2612.08248 (score 8)
- Stress-Testing RL-based Capability Elicitation with Randomized Underperformance — https://arxiv.org/abs/2612.08317 (score 8)
- After the Model Change: Answer History Predicts Brand Mentions in a New Gemini Model Better than Brand Memory — https://arxiv.org/abs/2612.08345 (score 8)
- When Should the Judge Be Asked? Gating LLM Judges in Rule-Based Root-Cause Attribution for Agent Failures — https://arxiv.org/abs/2612.08485 (score 8)
- GUI-Geass: Reducing the Cost of GUI Agents via Region-of-Interest Observation — https://arxiv.org/abs/2612.08556 (score 8)
- Vigil: Automating Symbolic Verification for Mobile GUI Agents — https://arxiv.org/abs/2612.08860 (score 8)
- Large language models cite what they can find and read — https://arxiv.org/abs/2612.08965 (score 8)
- Search, Sources and Facts: What Drives an LLM's Car-Brand Recommendations in Poland and Estonia — https://arxiv.org/abs/2612.09228 (score 8)
- AdaptivePQC: Human-centered adaptive cryptographic discovery for trustworthy post-quantum readiness assessment in cyber-physical systems — https://arxiv.org/abs/2612.09245 (score 8)
- Image Quality, Not Disclosure Labels, Shapes the Credibility of Artificial Intelligence-Generated Health Advertisements: Evidence From Webcam Eye Tracking — https://arxiv.org/abs/2612.10063 (score 8)
- Relaxing the Equal-Weight Assumption: A Citation Intent-Framework for Novelty Measurement of Academic Papers — https://arxiv.org/abs/2612.10968 (score 8)
- Is There a "17" for Brands? Category-Specific Brand Associations in Real Consumer AI Prompts — https://arxiv.org/abs/2612.11509 (score 8)
- When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift — https://arxiv.org/abs/2612.11614 (score 8)
- Action Decision Models for Computer Use — https://arxiv.org/abs/2612.11711 (score 8)
- Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning — https://arxiv.org/abs/2612.10638 (score 7)
- EdgeVDB: A 324 KB Vector Database for Sub-Millisecond On-Device RAG — https://arxiv.org/abs/2612.07423 (score 6)
- LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation — https://arxiv.org/abs/2612.07734 (score 6)
- The Riemann Proof Atlas: organising a distributed human audit of a Lean 4 development that targets Mathlib's Riemann hypothesis — https://arxiv.org/abs/2612.08225 (score 6)
- PAGORAG: Provenance-Aware Graph RAG with Test-Time Adaptation for Telecommunications — https://arxiv.org/abs/2612.08561 (score 6)
- EvoTac-VLA: Unifying Interaction Foresight and Contact Dynamics Awareness for Visuotactile Manipulation — https://arxiv.org/abs/2612.09116 (score 6)
- Who Controls What in Human-Robot Manipulation? A Framework and Study of Shared Control — https://arxiv.org/abs/2612.09240 (score 6)
- What's in a style: steering a reasoning model's response to prompt injections — https://arxiv.org/abs/2612.09284 (score 6)
- Ask Twice, Search Once: Semantic Query Augmentation with a Weighted Retriever — https://arxiv.org/abs/2612.09303 (score 6)
- Same Glyphs, Different Code Points: Imperceptible Adversarial Attacks on Tibetan Language Models via Coded Character Set Switching — https://arxiv.org/abs/2612.09547 (score 6)
- Knowledge Circuits for Knowledge Manipulation in Large Language Models — https://arxiv.org/abs/2612.09775 (score 6)
- DexFIT: Force Informed Transfer for Dexterous Manipulation using Kinematically Isomorphic Tactile Glove — https://arxiv.org/abs/2612.10136 (score 6)
- Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation — https://arxiv.org/abs/2612.10228 (score 6)
- RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation — https://arxiv.org/abs/2612.10470 (score 6)
- MuR2: Mutually Guided Retrieval and Reasoning in GraphRAG for Knowledge Graph Question Answering — https://arxiv.org/abs/2612.10481 (score 6)
- What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version) — https://arxiv.org/abs/2612.10582 (score 6)
- OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination — https://arxiv.org/abs/2612.10940 (score 6)
- Obfuscation as the Next Stage of Prompt Injections — https://arxiv.org/abs/2612.11588 (score 6)
- Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining — https://arxiv.org/abs/2612.11626 (score 6)
- "Share the Skill but Keep the Know-How": Selective Remote Execution for Agent Skills — https://arxiv.org/abs/2612.07652 (score 4)
- A Self-Evolving Swarm of AI Researchers for Open-Ended Optimization — https://arxiv.org/abs/2612.08441 (score 4)
- Forensic Localization in LLM Multi-Agent Systems — https://arxiv.org/abs/2612.09438 (score 4)
- Automated Data Collection and Registration System for Politically Exposed Persons: A Solution for Financial Innovation — https://arxiv.org/abs/2612.09706 (score 4)
- Past the Plateau: Offline Optimization of Already-Strong Prompts — https://arxiv.org/abs/2612.09781 (score 4)
- One Character at a Time: Frustratingly Simple and Cost-Efficient Black-Box Model Equality Testing — https://arxiv.org/abs/2612.11470 (score 4)
- Generating Comparative Table by LLM-based Product Review Summarization — https://arxiv.org/abs/2612.08827 (score 3)
- EduRAG: A Retrieval-Augmented Chatbot for Open Educational Resource Discovery — https://arxiv.org/abs/2612.09422 (score 2)
- Credit Without Context: Rethinking Execution Accuracy in Retrieval-Augmented Text-to-SQL — https://arxiv.org/abs/2612.11688 (score 2)
