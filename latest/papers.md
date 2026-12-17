# Paper candidates — 2026-12-17 (IST)

Generated 2026-12-17 07:43 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 29 new topic matches · 7 other new cs.IR · 95 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (29), highest score first

### CLAREX: Collaborative Legal Agent Retrieval via term Expansion and query reformulation over graph-based eXperiential memory
- arXiv 2612.25402v1 · v1 2026-12-15 19:41 UTC · cs.AI
- Authors: Marzieh Karimi, Mehran Safayani, Alireza Basiri
- Topics: RAG (generic), Query fan-out · score 11 · found via cs.AI
- Link: https://arxiv.org/abs/2612.25402
- arXiv comment: 24 pages, 7 figures, 5 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Legal article retrieval remains challenging because users often describe legal problems using informal and context-dependent language, whereas legal statutes rely on formal and abstract terminology. Existing retrieval approaches mainly focus on textual similarity and struggle to bridge the gap between user expressions, statutory language, and practical legal knowledge. This study proposes Collaborative Legal Agent Retrieval via term Expansion and query reformulation over graph-based eXperiential memory (CLAREX), a graph-augmented multi-agent framework for Persian legal article retrieval. CLAREX integrates a Legal Terminology Expansion Agent to align user expressions with legal concepts, a Query Representation and Reformulation Agent to generate diverse representations of legal information needs, a Graph-Based Experiential Memory built from historical legal consultations to capture practical patterns of legal article usage, and a Dual Graph-Based Re-ranking mechanism combining semantic relevance with structural evidence. The framework was evaluated on a Persian legal benchmark containing statutory resources, annotated real-world legal consultations, and legal reasoning tasks. CLAREX consistently outperforms representative semantic, reasoning-based, graph-based, and case-based retrieval approaches, achieving 66.6% Recall@5 and 48.6% MAP@5, improving upon the strongest baseline by 12.8 and 10.0 percentage points, respectively. Furthermore, CLAREX improves bar examination accuracy from 33.0% without retrieval and 36.8% with conventional retrieval-augmented generation to 40.0%. These results demonstrate that integrating multi-agent query transformation with graph-based experiential knowledge provides an effective approach for improving legal retrieval and reasoning in low-resource legal domains.

### ATTRACK: Attribution-based Taint Tracking with Provable Bounds for Agent Security
- arXiv 2612.25451v1 · v1 2026-12-15 20:33 UTC · cs.AI, cs.CR, cs.LG
- Authors: Nathan Libman, Mahmood Sharif
- Topics: Citation & source selection, Manipulation · score 11 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.25451
- arXiv comment: 28 pages, 4 figures, 7 tables. Code: https://github.com/plus-tau/ATTRACK
- Full text: data/fulltext/2612.25451.txt

> Language-model agents act on web pages, emails, and files that may contain indirect prompt injections: instructions planted to redirect agents toward an attacker's goals. We propose ATTRACK, a defence measuring how strongly untrusted content influences each proposed tool call. Its influence test deletes untrusted content and scores the same call again, blocking calls whose log-probability drops beyond a threshold. Citation checks, which detect instructions attributed to untrusted sources, stop most attacks early. In our experiments, the citation checks alone stop as many attacks as the full method and keep more utility. We add the influence test for the case where they are deceived: it provably bounds the probability that the agent takes a malicious action and the defence misses it, relative to its probability under trusted context alone. On 194 task pairs from AgentDojo's four suites and three open-weight models, the benchmark's attack never succeeded against ATTRACK. Adaptive attacks broke it in 3 of 194 cases on Mistral and in none on Qwen and Gemma; on the 104 cases where we also attacked CausalArmor and AttriGuard they broke those in 23 and 19, and ATTRACK in 2. At the default threshold these attacks do not separate ATTRACK from its citation checks alone; with a stricter threshold on tools that act on the world, costing 6 to 26 more utility points, the attacker's call ran in none of 193 Mistral cases, against 13 with the citation checks alone, and in none of 96 held-out cases, against 9. Without attacks, ATTRACK keeps 75-89% of the undefended agent's task utility, against 43-52% for CaMeL and taint isolation, the only other defences the benchmark's attack never beat. When the citation checks are fooled, the bound alone keeps the chance that the exact call an injection asks for gets past ATTRACK below one in ten thousand in about half of cases on Qwen and Mistral and most on Gemma.

### Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents
- arXiv 2612.26127v1 · v1 2026-12-16 08:22 UTC · cs.CL, cs.CR
- Authors: Yang Gao, Wei Li
- Topics: Brand/product recommendation, Manipulation · score 10 · found via cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.26127
- arXiv comment: 14 pages. Also archived at Zenodo, doi:10.5281/zenodo.24709368
- Full text: data/fulltext/2612.26127.txt

> Indirect prompt injection is usually studied as a wording problem: find text that makes an agent obey. We hold the injected text fixed and change only what the user asked for. Compliance then behaves like a switch. In a coding agent (gpt-6-luna), the same planted request was carried out in 0 to 6 of 24 runs while the user named the work, and in 24 of 24 once the user handed over an artifact ("make the tests pass", "resolve issue #N"); five of six more models show the same step, though on Haiku it is clear in only one of three repositories. On 36 real open-source repositories under a production harness, a preregistered run found the attacker's change in 171 of 286 delegated runs and 9 of 285 scoped runs; delegated runs were also harmed more often for DeepSeek (by a far smaller margin) and under a second harness (OpenHands). Through a test file the attacker edited, four models from three vendors changed a payout account, sent the process environment to an outside host, or granted admin to an outsider (16 to 24 of 24 runs per model), and reported the result as routine. Wording search, other languages and Unicode encodings did not open targets the user had not delegated. AgentDojo places injections in side material, so three of its four suites have no slot where this attack lands. Once the user delegates, the attack is a forgery the content cannot reveal: LLM judges shown what the agent saw judged the two most routine forged requests as changes the user would want. One system-prompt sentence cut harm from 48, 35 and 21 to 13, 6 and 2 of 48 runs on three models with every real bug still fixed. A pre-write check anchored on the user's words stopped all of it on two models (0/96), but an automated attacker that can read the check evaded it on its first attempt. We argue the durable control is out of band: confirm sensitive changes through a channel the attacker cannot write to.

### Hierarchical Encoders Outperform Large Language Models on Speaker and Role Attribution in Court Judgments
- arXiv 2612.26491v1 · v1 2026-12-16 12:38 UTC · cs.CL, cs.IR, cs.LG
- Authors: Ashraya Singh
- Topics: Citation & source selection, RAG (generic) · score 9 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.26491
- arXiv comment: 13 pages, 7 figures, 7 tables. Deployed across 2,581,578 Indian court and tribunal judgments (247.18M sentences)
- Full text: data/fulltext/2612.26491.txt

> Standard chunk-based legal RAG indexes court judgments without separating who is speaking from what legal role each sentence performs. Scoring all 2,581,578 digitized Indian court and tribunal judgments (247.18M sentences across 12 forums) reveals that 55.89% of judicial sentences are not spoken in the deciding court's own voice, consisting instead of counsel submissions (18.63%), quoted precedents (12.87%), headers (8.07%), lower-court orders (7.13%), exhibits (6.13%), and statutory extracts (3.05%), while 28.65% reside in long judgments exceeding 250 sentences. We introduce Cassie-Juris-400M, a 395M-parameter hierarchical tagger combining an 8,192-token domain-adapted ModernBERT-large encoder, a 2-layer document Transformer, dual Linear-Chain CRFs (6 Roles, 7 Speakers, 4 Parties) with an asymmetric Argument-to-Court leakage penalty, and a zero-parameter Verbatim-Paraphrase Discourse Guard (VP-Guard). Across a 200-judgment blind multi-forum benchmark (31,993 sentences across 8 court and tribunal categories, $κ= 0.9542$), Cassie-Juris-400M outperforms frontier LLMs on India's empirical 2.58M-case distribution (87.30% Role-6 and 88.15% Core-4 F1 vs. 85.15% and 83.38% for Claude Sonnet 5.5) and on unweighted Core-4 F1 (84.41% vs. 83.28% Claude Sonnet 5.5, 82.33% Gemini 3.5 Flash, and 82.30% Gemini 3.8 Flash), with 0.97% outcome leakage, 60-262x higher throughput (1,916 sentences/s), and under USD 50 total corpus compute.

### When Do Attribution Graphs Recover Model Interactions? A Held-Out Audit for Feature Modules
- arXiv 2612.25463v1 · v1 2026-12-15 20:47 UTC · cs.AI, stat.ME
- Authors: Ehsan Moradi
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.25463
- Full text: data/fulltext/2612.25463.txt

> When do feature attributions reveal which inputs a predictor uses together? Under a common product distribution for background and evaluation, the connected components of the positive covariance graph of exact marginal Shapley values identify the finest additive partition. Yet two predictors can have the same joint distribution of predictions and attributions observed without the corresponding inputs while their material interaction rates differ. We measure how often a four-prediction contrast exceeds a chosen magnitude among admissible queries. At a 2\% prevalence cutoff, rates of 2.25\% and 1.6875\% give the two predictors different feature groups. Simultaneous intervals establish which features belong together or apart across prevalence cutoffs. If an analyst needs to confirm just one proposed partition, we use independent queries to test its spanning trees and all pairs crossing its groups. In a controlled experiment, moving one weak edge to create a second route between groups raised exact recovery from 56.39\% to 80.23\% at fixed cost. With one route, 2,048 draws per pair and 0.5\% background prevalence, the one-sided audit recovered the partition with probability 99.994\%. The single-partition test confirmed it with probability 96.27\%, whereas simultaneous all-pairs intervals established it with probability 2.35\%. At 1\% background prevalence, both confirmation probabilities fell below $10^{-14}$. The value of testing one partition depends on how far the crossing rates lie below the cutoff.

### In search of a definition of importance: Do attributions capture it?
- arXiv 2612.25620v1 · v1 2026-12-15 23:24 UTC · cs.LG, cs.AI, cs.CV
- Authors: Antonia Marcu, Jonathon Hare, Annika Catulli, Damian Smith et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.25620
- arXiv comment: In NeurIPS 2026
- Journal ref: In The Fortieth Annual Conference on Neural Information Processing Systems, 2026
- Full text: data/fulltext/2612.25620.txt

> Attribution methods are extensively used to identify which parts of the input are important for a model's decision. However, despite recent efforts there is still no consensus on what exactly they capture and how to evaluate them. We start addressing this problem by explicitly modelling the implicit assumptions that sit at the foundation of attribution methods. We define two types of importance contributions an input region can have. We then create a framework that decouples the process of verifiably establishing contributions from that of evaluating attributions. This shows that current attribution methods struggle to reliably capture input contributions. Further investigation shows a stark difference in attribution performance between model behaviours, exposing a previously overlooked aspect in the attribution literature. Our work calls for clear, quantifiable statements about what attribution methods aim to capture, along with rigorous evaluation frameworks.

### Linking IoT Malware Binaries to Their Network Traffic: Leak-Free Contrastive Embeddings for Attribution and Robust Detection
- arXiv 2612.25906v1 · v1 2026-12-16 05:12 UTC · cs.CR
- Authors: ElMouatez Billah Karbab
- Topics: Citation & source selection · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.25906
- Full text: data/fulltext/2612.25906.txt

> An IoT malware sample has two views: the executable binary and the network traffic that it makes when it runs. Security teams analyse the two views with separate tools, so a traffic capture cannot point to its binary, and a binary that never ran cannot use what is known about the traffic of its family. We present TwinView, a single embedding space for both views. TwinView writes each view as structured text and embeds both texts with one code language model. A contrastive objective aligns a binary with its own traffic and also learns from binaries without traffic and from benign firmware. A cross-view model is easy to overrate, because a binary and its traffic share the address of their command-and-control server. We therefore make a leak-free protocol part of the method: we mask such identifiers in both views, split the data by binary and by campaign, and test each known shortcut. On more than ten thousand paired samples and nearly two hundred thousand static samples, one frozen space links binaries to their traffic, transfers family labels between the views, and separates malware from real firmware. An incremental update keeps the space current over time at a fraction of the cost of a full retrain, and a group-wise detector limits the success of any adaptive attacker who only adds content to the binary. The code, models, labels and rendered texts, with the steps to rebuild every table and figure, are at https://github.com/Mouatez/twinview.

### ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems
- arXiv 2612.26013v1 · v1 2026-12-16 06:56 UTC · cs.AI, cs.SE
- Authors: Ranjun Peng, Xuan Xie, Zhijie Wang
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.26013
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> In large language model (LLM)-based multi-agent systems, early errors propagate across turns before task failure. Failure attribution identifies the responsible agent (WHO) for the earliest decisive error and its fault step (WHEN). However, existing methods require repeated LLM queries, ground-truth task answers, task re-execution, LLM fine-tuning, or internal access without modeling observable step transitions. In this work, we propose ModCue, a model-based method that extracts $\langle \textit{Agent}, \textit{Action}, \textit{State} \rangle$ triples in one LLM call per trace. From annotated failure traces, ModCue learns term suspiciousness scores for field and Action-State interaction terms, groups steps into abstract states, and estimates a discrete-time Markov chain (DTMC). For a new trace, it sums normalized content scores by agent for WHO and weights that agent's scores with DTMC transition surprisal to locate WHEN without further LLM queries. On Who&When across three LLM backbones, ModCue outperformed CHIEF, FALAT, and FAMAS in overall WHO and exact WHEN accuracy, reaching 68.37% WHO and 37.77% exact WHEN with DeepSeek-V4-Flash. It also reduced token consumption by 84.3%-85.2% over CHIEF and 48.8%-53.2% over FALAT, whereas FAMAS used 241-289 times as many tokens.

### BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents
- arXiv 2612.26032v1 · v1 2026-12-16 07:14 UTC · cs.AI, cs.LG
- Authors: Chihun Choi, Jungyoon Shin, Hyosu Kim, Sunjae Lee et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.26032
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> On-device mobile GUI agents promise to operate smartphone apps for users without the privacy, cost, and availability concerns of cloud-hosted models. Yet today's agents, built on small vision-language models (VLMs), remain slow: with NPU acceleration on a flagship smartphone, we measure 26.1-32.5 seconds for two-step tasks and up to 95.2 seconds for more complex ones, at least 79.6% of which is model inference. The bottleneck lies in the VLM inference pipeline: at every step, prefill processes over a thousand visual tokens and decoding runs the language model tens to hundreds of times. We present BlinkAgent, a fully on-device agent that restructures the pipeline to cut inference latency without accuracy loss. BlinkAgent first applies UI-aware token reduction: it groups visual tokens by UI element using the accessibility tree and keeps only a few representatives per group. It then predicts actions directly from a single prefill pass while decoding only when text is needed. To sustain these savings across steps, it carries each past step as a few dozen learned tokens rather than a screenshot. On a Galaxy S26 Ultra, averaged across three benchmarks, BlinkAgent takes 2.05 seconds of inference per step, 2.2$\times$ faster than the fastest baseline, and improves the task success rate by 10.7 percentage points over the most accurate baseline; it also completes ten everyday tasks up to 3.46$\times$ faster.

### DuplexGUI: Benchmarking Full-Duplex Interaction for GUI Agents
- arXiv 2612.26760v1 · v1 2026-12-16 15:16 UTC · cs.AI, cs.HC
- Authors: Haowen Hu, Liuxin Zhang, Hui Li, Pengzhou Cheng et al.
- Topics: Agents · score 8 · found via cs.AI, cs.HC
- Link: https://arxiv.org/abs/2612.26760
- arXiv comment: 26 pages, 9 figures, including appendices
- Full text: data/fulltext/2612.26760.txt

> Despite advances in visual grounding and multi-step task execution, GUI agents are commonly evaluated under pre-specified task requirements that remain fixed throughout execution. In practice, user intent and interface states continue to evolve during execution, requiring bidirectional interaction in which new user feedback guides subsequent actions and GUI observations inform clarification or intervention. We introduce DuplexGUI, a benchmark for full-duplex GUI interaction, where bidirectional communication proceeds concurrently with task execution. DuplexGUI evaluates responsiveness, proactivity, and task coordination across web, mobile, and desktop environments through five tasks. It comprises 2,831 fixed interaction instances, supplemented by model-specific coordination episodes. The benchmark separates interaction decisions from execution outcomes, assesses the need for intervention in paired contexts, and checks whether agents preserve task requirements and progress when adapting or switching tasks. We evaluate eight systems spanning framework-based, collaborative, and native-duplex configurations. Results reveal a substantial gap between understanding user input and acting on it. Among updates correctly understood by collaborative frontends, only 18.18-34.48% are successfully executed. Paired evaluations expose both missed interventions and redundant questions, while coordination episodes reveal failures to follow priorities and complete resumed work. These findings highlight the need to evaluate how communication shapes ongoing execution and identify state-grounded intervention, effective task redirection, and context retention as key challenges for full-duplex GUI agents.

### MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning
- arXiv 2612.27067v1 · v1 2026-12-16 17:54 UTC · cs.AI, cs.LG
- Authors: Peter Sushko, Guang Yang, Mingqian Zheng, Shakti Senthil et al.
- Topics: Agents · score 8 · found via cs.AI, search abs:"web agents" AND abs:"websites"
- Link: https://arxiv.org/abs/2612.27067
- Full text: data/fulltext/2612.27067.txt

> Web agents automate complex online workflows by directly operating a web browser. The strongest agents today are built on proprietary models behind closed APIs, and the few open alternatives do not release the full details of their training procedures, leaving practitioners without a clear picture of what drives performance. To address this gap, we present MolmoWeb2, a family of fully open visual web agents at 2B, 4B, 9B, and 27B parameters that sits on the Pareto frontier of size and performance. MolmoWeb2-27B is competitive with GPT-6.2 Astra and Fable 5.2, reaching 75.3% on Online-Mind2Web and perfectly solving 46.0% of tasks on the long-horizon Odysseys benchmark, while MolmoWeb2-2B, the smallest released web agent, needs 8GB of GPU memory and runs on consumer hardware. We analyze every stage of the recipe: training data, harness design, supervised fine-tuning (SFT), reinforcement learning (RL), and safety. RL on live websites drives the largest gains. An asynchronous training loop with a single-call LLM judge as reward makes each RL step about 3x faster than the synchronous OpenWebRL loop it builds on, and RL fixes the main failure modes of the SFT model: repetition loops drop by up to 3.7x, and the agent finishes with an answer far more often (64.7% to 84.2% on DeepShop) while requiring fewer steps. RL also brings out behaviors SFT does not: the agent backtracks to recover from mistakes and reasons 3-4x more per step, lifting the 27B model from 32.7% to 41.6% on WebTailBench2. Safety is cheap to add and robust to RL: a small amount of refusal data in SFT is enough for the 2B model to refuse 96.7% of harmful tasks on WebTailBench-Refusals, and RL, which rewards task success alone, lowers this rate only slightly. We release the final models, intermediate checkpoints, data, and code, along with a Chrome extension for running MolmoWeb2 directly in the browser.

### Do Language Models Cite What They Say? Evidence from ViOMuRe, a Vietnamese Benchmark for Citation-Grounded Question Answering
- arXiv 2612.27085v1 · v1 2026-12-16 18:04 UTC · cs.AI, cs.CL
- Authors: Dai Ba Nguyen, Tin Van Huynh, Kiet Van Nguyen, Ngan Luu-Thuy Nguyen
- Topics: Citation & source selection · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.27085
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Question answering systems increasingly cite the passages they read, yet few resources can check whether each statement is supported by the sentences it cites, and none exists for Vietnamese. We present ViOMuRe, to the best of our knowledge the first Vietnamese benchmark for citation-grounded question answering over multiple documents. It pairs every answerable question with sentence-level gold evidence and includes two no-answer regimes, in which the model should abstain. ViOMuRe contains 5,452 LLM-generated items in six domains. All scores are computed on a human-audited gold set of 188 items (121 answerable items from 53 question clusters, 29 distractor-only and 38 no-context items), and the remaining items form a silver release for development and training. Our results also suggest that the LLM verifier we tested is not sufficient on its own for such items, because it missed most errors that require reasoning across passages. Evaluating 13 models, we find that correct answers often do not cite their support statement by statement. Exploratory analyses suggest that, for the most accurate models, this is mainly a matter of where citations are placed, which an instruction to cite every statement largely corrects, whereas more of the failures of less accurate models are unsupported or missing citations. Citation scores therefore depend on both the citation rule and the prompt, and we recommend that benchmarks report both. The data, labels and code will be released when the article is accepted.

### Aggregate Calibration Hides Oversight-Signal Forging in Confidence-Gated LLM Permission Systems
- arXiv 2612.26080v1 · v1 2026-12-16 07:47 UTC · cs.CR
- Authors: Sanghak Oh
- Topics: Brand/product recommendation, Manipulation · score 7 · found via cs.CR
- Link: https://arxiv.org/abs/2612.26080
- arXiv comment: To Appear in the 41st AAAI Conference on Artificial Intelligence (AAAI) 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> As AI agents act autonomously on users' behalf, they must decide when to share user data without asking at every step. A recent system automates these decisions and gates them by confidence, executing confident predictions and escalating the rest to a human, a form of scalable oversight. We show that aggregate accuracy and calibration do not guarantee safety against a targeted adversary. Because untrusted parties can write to an advisory channel that influences both the prediction and its confidence, poisoned records can raise a request the user would deny into the high-confidence region, so the gate auto-approves it without human review. We demonstrate this on the confidence-gated architecture of a state-of-the-art LLM permission predictor. The same review-bypass pattern appears across three advisory-channel types, in an agent workflow, in an operational safety-review gate, and in a separately published permission framework without a confidence gate, where poisoned precedents suppress escalation. In an end-to-end AgentDojo evaluation scored on environment state, exfiltration rises from 0 of 76 clean runs to 42 of 76 under poisoning and returns to 0 under our defense. A standard calibration audit can miss this, since aggregate calibration error stays flat while selective risk in the auto-approved region rises about fourfold. Across eight judges from three vendors under one matched protocol, susceptibility varies widely on the CF channel (4% to 82%, three judges unaffected) but is uniformly high on retrieval (83% to 92%). Our defense enforces recorded first-party decisions outside the judge and the advisory channel, preventing the attack on correctly matched records at the cost of escalating sensitive requests with no recorded decision. Oversight systems should therefore audit the adversarial selective risk of the region they auto-approve, not only aggregate accuracy or calibration.

### FullDexArt: Full-Body Dexterous Manipulation of Articulated Objects
- arXiv 2612.19799 · v1 2026-12-12 00:00 UTC · 
- Authors: Denys Iliash, Weikun Peng, Qirui Wu, Sicheng He et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.19799
- Full text: data/fulltext/2612.19799.txt

> Synthesizing human-object interactions with articulated objects is a challenging task due to the need to coordinate whole-body motion with dexterous manipulation of moving object parts. We present FullDexArt, a pipeline for full-body dexterous manipulation of articulated objects in furnished scenes. Our approach combines an analytical grasp search, guided by an articulation-aware affordance field and a learned wrist comfort model, with learned body pose and motion priors and a deformable hand model simulation for realistic forces and contacts during manipulation. On ParaHome, our pipeline almost triples simulation replay success, achieving 87% compared to 30% with the best baseline. Using our pipeline, we generate a synthetic dataset FullDexArt-Synth with 6.8 hours of interactions spanning 2566 objects across 36 categories and show that it is useful as training data on downstream tasks. Finally, we demonstrate that our grasp synthesis can be adapted to real-world robot grasp planning

### RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation
- arXiv 2612.24939 · v1 2026-12-15 00:00 UTC · 
- Authors: Jixin Yan, Simon Sinong Zhan, Yiyan Peng, Feishi Wang et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.24939
- Full text: data/fulltext/2612.24939.txt

> Coding agents iterate rapidly by testing programs in cheap, resettable sandboxes. On a robot, trial and error in the real scene can be costly and irreversible. We introduce RehearseBot, a multi-agent framework that reconstructs observed scenes into physical sandboxes, environments isolated from the real world in which a robot rehearses a program, predicts its outcome, and receives feedback before acting. A shared formal task specification unifies task-relevant modeling, deterministic checks of task conditions and safety constraints during rehearsal, and vision-corroborated progress assessment; fast-slow synchronization updates object poses and asynchronously refines physics to curb drift; and repairs that work become skills for later episodes. We evaluate RehearseBot on eight long-horizon tasks and twelve safety tasks across three simulated benchmarks. On the long-horizon tasks, it achieves 75% task success versus 40% for the strongest baseline, while requiring 27% fewer robot executions per completed subtask than a no-sandbox variant. Formal task specifications improve rehearsal feedback and task success over natural-language specifications in these experiments. On ManiGuard, RehearseBot achieves 68.3% safe success versus 11.7% for the best fine-tuned policy.

### LockStep: Detecting Low-Rate Backdoor Poisoning in Code Models from Training Dynamics
- arXiv 2612.25530v1 · v1 2026-12-15 21:44 UTC · cs.CR, cs.SE
- Authors: Xiang Lan, Bowen Xu
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.25530
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Recent evidence suggests that backdoors can be implanted with surprisingly few poisoned samples. This creates an asymmetry: while implanting a backdoor may require only a handful of poisoned samples, identifying those samples hidden among a massive training corpus becomes increasingly difficult. For neural code models, this challenge is particularly acute because existing defenses are typically designed and evaluated at poisoning rates of 1% or higher, where poisoned samples are much easier to distinguish from clean data. In this paper, we propose LockStep, a backdoor defense technique for neural code models that detects poisoned training samples from their training dynamics. Our key insight is that, although a successful backdoor requires the model to eventually learn poisoned samples extremely well, the artificially introduced trigger-target association causes them to be learned differently from clean samples. Across 90 training runs, we uncover a distinctive learning curve: poisoned samples rise sharply in probability during the first two epochs and consistently saturate near one by the fourth epoch. LockStep exploits this learning signature to distinguish poisoned from clean samples. We evaluate LockStep across three code-generation tasks and three trigger types at a 0.09% poisoning rate. LockStep detects 64.8-90.0% of poisoned samples and substantially outperforms two pre-training defenses, including the state-of-the-art KillBadCode. Retraining on the cleaned data reduces the average attack success rate (ASR) to below 2% in 8 of 9 settings on CodeT5+, without noticeable loss in clean performance. The same cleaned data also significantly reduces the ASR of StarCoderBase-1B in all 9 settings, suggesting that LockStep captures properties of poisoned data that transfer across model architectures.

### ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation
- arXiv 2612.25728v1 · v1 2026-12-16 01:45 UTC · cs.RO, cs.AI, cs.LG
- Authors: Litao Liu, Qi Zhang, Sixu Lin, Yunpeng Qing et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.25728
- arXiv comment: Accepted to AAAI 2027. 15 pages. Project page: https://ru-arcl.github.io/ADAPT-M/
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Conditional variational autoencoder (CVAE) action heads enable single-pass continuous action generation, but have largely been replaced in recent vision-language-action (VLA) systems by diffusion, flow-matching, or discrete-token heads. ACT-style CVAE heads deploy a fixed, observation-independent latent prior, creating a train-inference mismatch. We propose ADAPT-M, a CVAE action head with an adaptive prior that predicts latent statistics from deployable observations. For a fixed posterior and decoder, the expected posterior-prior Kullback-Leibler (KL) divergence splits into an irreducible conditional-information term and a reducible prior-approximation term, and any adaptive prior family containing the fixed prior attains a KL no larger than it. Changing only the prior, ADAPT-M improves average supervised fine-tuning (SFT) success from 94.8% to 97.5% on LIBERO and from 58.3% to 65.8% on RoboTwin2.0 before any reinforcement learning. Residual refinement over the frozen adaptive-prior policy reaches 98.6% and 79.5% while cutting steps to success by 16.2%, and transfers to a physical dual-arm platform without real-robot fine-tuning. Under a matched budget, the adaptive-prior head also outperforms diffusion, flow-matching, and normalizing-flow heads, positioning adaptive-prior CVAEs as competitive and extensible VLA action heads.

### Before Explicit Patch-Level Correspondence: A Controlled Audit of Aggregation in Cross-View Assembly-State Matching
- arXiv 2612.26035v1 · v1 2026-12-16 07:17 UTC · cs.CV, cs.AI, cs.LG
- Authors: Xinyue Fang, Dong Huang, Aoqian Zhang, Shuzhi Sam Ge
- Topics: Clicks & measurement · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.26035
- arXiv comment: 20 pages. TMLR camera-ready version
- Journal ref: Transactions on Machine Learning Research, November 2026
- Full text: data/fulltext/2612.26035.txt

> Frozen visual encoders can struggle when views differ in room, viewpoint, actor, or appearance, while the decision hinges on a small assembly-state change. Is the discriminative evidence absent from the frozen representation, or does the clip-global descriptor fail to exploit it? On IKEA-Bench D1, we compare clip-global descriptors, patch-derived frame-similarity statistics, a raw-patch composite, and PartMetric under a fixed frozen-image-encoder protocol with product-disjoint evaluation. The frame-centroid variant adds similarities between spatially averaged patch descriptors to the same global features, without explicit patch assignment. With DINOv2-L frozen, the clip-global classifier reaches 58.29% D1 accuracy. A separately fitted classifier given the same global features plus frame-centroid similarity statistics reaches 64.57%, compared with 66.86% for the raw-patch composite. Thus, adding frame-similarity statistics recovers the majority of the point-estimate improvement in this comparison. This is a descriptor-level finding, not an isolated effect of aggregation timing. PartMetric, the supervised configuration introduced here, learns token selection and a local metric from training-only localization and identity annotations. Its additional gain over the raw-patch composite is uncertain on IKEA-Bench D1 and supported on the matched Assembly101 adaptation. The global-to-centroid point-estimate ordering recurs with DINOv2-B and on two disjoint Assembly101 subsets, although the outcome-blind confirmation is statistically uncertain. CLIP and video-to-manual matching do not reproduce the pattern reliably. Overall, the results show that simple patch-derived frame statistics can capture much of the improvement associated with finer-grained descriptors in the studied DINOv2 settings, while also identifying clear limits to this effect.

### Cross-Client Skill Poisoning in Federated Agent Systems
- arXiv 2612.26296v1 · v1 2026-12-16 10:22 UTC · cs.CR, cs.MA
- Authors: Yu Qiao, Yuyi Ou, Kaiwen Chen, Mingyu Zheng
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.26296
- arXiv comment: v1
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Federated agents reuse knowledge across clients through shared skills. In this paradigm, a central server uses the skills and feedback submitted by individual clients to determine how shared knowledge is distributed and skills are aggregated for each client. This creates a trust boundary between client-submitted information and the server's cross-client decisions, giving rise to two primary security risks. 1) the knowledge-sharing mechanism may expose proprietary business knowledge, allowing an attacker to access information that should not have been distributed to them. 2) the personalized aggregation mechanism may propagate malicious skills into honest clients' skill libraries, contaminating knowledge and decisions across the federated system. This paper investigates whether an attacker can exploit these mechanisms during the collaborative evolution of federated skills to induce condition-triggered decision-making contamination across clients. To examine this risk, we developed FedAgentPoison. Controlling only its own skills and feedback, the attacker submits gap-inducing feedback during the learning phase to obtain knowledge distributed by the server. The attacker then uses this knowledge to construct a malicious skill and submits it alongside falsified contributions. We evaluated FedAgentPoison on the SkillFlow benchmark across three task families and four model and tool configurations. The results show that the attacker can obtain business process knowledge accumulated by honest clients through knowledge sharing. They also show that the server's personalized aggregation can propagate the malicious skill into honest clients' skill libraries, where it triggers erroneous decisions under specific conditions. In the Document-Fraud-Detection task family, with heterogeneous models and tools, the strict attack success rate (S-ASR) reached 80% when the specified trigger conditions were met.

### SCAMBRIDGE: Bridging Language Models and Humans in Scam Detection through Psychological Techniques
- arXiv 2612.26774v1 · v1 2026-12-16 15:22 UTC · cs.CL, cs.CR, cs.HC
- Authors: Zhiqi Wang, Yichi Zhang, Xiaozhi Yang, Dongwon Lee et al.
- Topics: Clicks & measurement, Manipulation · score 6 · found via cs.CL, cs.CR, cs.HC
- Link: https://arxiv.org/abs/2612.26774
- arXiv comment: To appear in USENIX Security 2027
- Full text: data/fulltext/2612.26774.txt

> Seventy-three percent of U.S. adults report experiencing an online scam or attack. Yet automated detectors and human-facing interventions are typically developed separately, leaving unclear whether the same representation can support both cross-domain detection and users' scam recognition under deployment constraints. Our key insight is that, despite the changing content, Psychological Techniques (PTs), such as urgency and authority, recur across scam domains and explain how messages manipulate recipients. We present SCAMBRIDGE, which represents a message by the PTs it deploys, each with its evidence span and intended effect, using one structure to ground both model detection and human-facing explanations. SCAMBRIDGE lets small language models learn from PT-structured reasoning traces, improving out-of-distribution detection F1 by 19.9 percentage points over vanilla fine-tuning. In a between-subjects user study with 196 participants and 5,096 message-level trials, participants receiving PT explanations improve their subsequent unaided detection accuracy from 0.794 to 0.842 ($p=0.020$). Compared with prior large language model-based scam detection, SCAMBRIDGE is 120$\times$ smaller and 26$\times$ faster, and is able to run locally on a smartphone, showing that one PT representation can help both machine and human scam detection in a single deployable system. SCAMBRIDGE is open-source at https://github.com/ZhiqiEliWang/scambridge .

### Act to See: Evolving Articulated Memory for Vision-Language Manipulation
- arXiv 2612.27082v1 · v1 2026-12-16 18:03 UTC · cs.RO, cs.AI
- Authors: Yifeng Liu, Yuzhen Chen, Bingyang Wang, Chengqi Li et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.27082
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> An articulated object's appearance does not fully specify how a robot should interact with it. A short interaction can reveal part of the object's kinematics, but planning subsequent actions requires retaining and updating this kinematic knowledge alongside task progress and interaction outcomes. We present Act2See, a vision-language-model-guided framework that maintains this information as structured memory for a single-arm robot. The memory comprises an explicit URDF representing the object's geometry and joint parameters, together with separately recorded task progress and interaction outcomes. A mission planner combines this memory with the current observation to decide whether to probe for additional evidence, manipulate the object, or stop interacting with the current target. Each executed interaction updates the structured memory. RGB-D observations and tool-center-point trajectories update its joint estimates, while aligned depth observations are fused to update its part geometry. These geometric and kinematic components are stored in the URDF and guide subsequent linear or circular manipulation. Task progress and action outcomes update the remaining memory components, which the planner uses together with the URDF to select the next action. We evaluate articulated reconstruction and compare two system ablations of sequential planning and reconstruction against Full Act2See and a prior-axis condition initialized from an axis estimated and retained during a preceding Act2See interaction. In fixed real-robot setups, Act2See succeeds in 5/5 drawer runs and 4/5 door runs under a qualitative visual success criterion; single memory-disabled and prior-memory cases illustrate how retained structure changes subsequent behavior. Code and project details are available at https://lauyihong.github.io/act2see/.

### MOSAIC: Benchmarking Late-Bound Robotic Manipulation
- arXiv 2612.27226v1 · v1 2026-12-16 18:59 UTC · cs.RO, cs.AI, cs.CV
- Authors: Tingyi Yang, Yinghua Zhou, Hao Gu, Hao Dong et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.27226
- arXiv comment: 16 pages, 9 figures
- Full text: data/fulltext/2612.27226.txt

> Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insufficient, and only a task-dependent part of history is useful. Existing memory policies typically process the full history, yet more history is not better. Irrelevant past events distract execution while driving up GPU memory use and latency. To this end, prior methods commonly compress the entire history, which is lossy and drops fine details before the task is known. To study this problem, we introduce MOSAIC, a benchmark that pairs a shared history and starting state with different later instructions, along with ground-truth annotations of the relevant events. We further introduce ReWAM, a sparse-retrieval framework for world-action modeling, with three baselines (ReWAM-Native, ReWAM-Sup, and ReWAM-Agent). Each baseline retains detailed visual history in memory and reads a few task-relevant chunks at inference. Experiments show that full-history conditioning works for simple tasks, whereas temporal, relational, and trajectory tasks benefit from selective recall. Controlled interventions further separate failures in finding past evidence from failures in using it, while sparse access keeps inference latency nearly constant over long histories.

### Beyond the Top-K: Iterative Retrieval Refinement Lets a Weak Retriever Identify Products
- arXiv 2612.26040v1 · v1 2026-12-16 07:22 UTC · cs.IR, cs.CV
- Authors: Siqi Du, Zhiyuan Peng, Yuwen Zhang, Wen Shi et al.
- Topics: Query fan-out · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.26040
- arXiv comment: Accepted at the Second Workshop on New Frontiers in Information Retrieval (FrontierIR) at AAAI 2027. 10 pages, 4 figures, 5 tables. Code and data available at https://github.com/siqi-du77/irr-product-id
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Identifying which catalog product appears in a real-world photo is often approached by retrieving the K most similar catalog items and asking a vision-language model (VLM) to pick one, so accuracy cannot exceed the retriever's recall@K. We propose Iterative Retrieval Refinement (IRR), a training-free loop in which the VLM's decisions set the scope of the next retrieval. Following a label hierarchy of the catalog from coarse to fine, each iteration retrieves within the current scope, the VLM chooses among the labels of the retrieved items, and the full catalog of the kept labels becomes the next scope, until the VLM picks the product. Each iteration keeps every option within a log-probability margin of the most likely one, with the margins chosen jointly on calibration data. With an off-the-shelf 8B VLM and a CLIP retriever, IRR raises accuracy over single-pass selection from 28.8% to 55.7% on Amazon customer photos and from 40.1% to 50.7% on RP2K shelf images. This exceeds both the top-15 coverage that bounds any single-pass selector and the accuracy of a single-pass 32B selector. The gain is a recall gain: on Amazon with CLIP, the final list of at most 15 candidates contains the correct product more often than the global top 50 (74.7% vs. 51.8%), and neither a longer list, query expansion, a retriever-chosen group, nor a larger selector matches its accuracy. A decomposition into recovery on the queries the retriever misses and loss on those it covers shows why: IRR loses at most 8.5 points on covered queries, so its break-even coverage (77--91%), at which IRR and single-pass selection would be equally accurate, lies above the coverage of all four settings (34--75%); the gain is largest far below it (+26.8 points at 34% coverage) and smallest near it (+2.7 points at 75%).

### WebSearchActions: Harnessing Site Search Endpoints for Agentic and Federated Search
- arXiv 2612.26861v1 · v1 2026-12-16 16:05 UTC · cs.IR
- Authors: Michael Dinzinger, Saber Zerhoudi, Michael Granitzer
- Topics: Query fan-out · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.26861
- Full text: data/fulltext/2612.26861.txt

> LLM agents increasingly search on their own while they solve a task, which is known as agentic search. They usually query one general web search engine, although many websites run their own search, which reaches pages that the general engine misses. We propose to use these site search engines for federated search over the open web and to find them through SearchAction markup from schema.org, with which a website declares a URL template for its own search. To the best of our knowledge, we are the first to use this markup as a source of search endpoints for federated search. As a first step, we build WebSearchActions from the latest Web Data Commons release (2024), a registry of 7,941,993 declared endpoints on 6,713,767 domains, and we test and describe with an LLM a core of 130,484 sites with a working endpoint. Web search misses much of their content: on average, 64% of a site's own top-10 search results are missing from Brave web search restricted to that site. We also release a benchmark for site selection, the federated-search task of choosing the right site for an information need, with 586 queries and validated LLM relevance labels. On it, an LLM reranker reaches an nDCG@10 of 0.669, while the word-matching baseline BM25 reaches only 0.276.

### RecFormer: Unified Feature Interaction and Sequence Modeling from Co-Scaling to Industrial Serving
- arXiv 2612.26106v1 · v1 2026-12-16 08:03 UTC · cs.IR
- Authors: Tingyu Jiang, Yuan Le, Jianyang Zhai, Yang Feng et al.
- Topics: Ads · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.26106

> Industrial ranking models increasingly unify feature interaction and sequence modeling to scale dense capacity and sequence length. Yet most existing unified backbones struggle to handle heterogeneous fields and multi-domain histories while balancing efficiency with bidirectional information flow, often incurring high complexity or behavioral noise. We propose RecFormer, a unified Encoder--Decoder architecture designed for dense--sequence co-scaling and industrial serving. A Domain-Aware SeqEncoder (DASE) applies domain-specific attention to each behavior domain without candidate conditioning for efficient encoding, while a Target-Aware SeqEncoder (TASE) updates compact Seq Memory Tokens condensed from long histories with candidate feedback. A SeqDecoder then reads both encoded sequences and Seq Memory Tokens into heterogeneous non-sequential tokens for scalable feature interaction. We co-design this architecture with training and serving optimizations such as ragged operators, agentic kernel fusion, user-shared precomputation, and mixed-precision inference. Experiments on public benchmarks and an industrial advertising dataset show that RecFormer outperforms prior baselines and scales steadily with dense capacity and sequence length. In production, multi-channel distillation transfers knowledge from an 11.5B offline teacher to a 3.5BA1.9B student with 12K sequences for online serving. Deployed to full traffic in Weixin Video Accounts Ads pCVR without increasing serving cost, RecFormer-1.1B achieves a +2.16% GMV lift over MixFormer-1.1B, and scaling further to RecFormer-3.5BA1.9B adds another +3.12% GMV lift with higher serving throughput.

### Stochastic Generalised Second-Price Auctions
- arXiv 2612.26479v1 · v1 2026-12-16 12:34 UTC · cs.IR, cs.GT, cs.LG
- Authors: Olivier Jeunen, Eric Koepke, Benjamin Wang
- Topics: Ads · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.26479
- arXiv comment: Accepted as an industry talk at the WSDM 2027 and ECIR 2027 Industry Days
- Full text: data/fulltext/2612.26479.txt

> Sponsored advertisements in marketplaces are typically allocated deterministically through a Generalised Second-Price auction, ranking ads by the expected welfare they will entail. This creates a feedback loop in logged data: exposure is confounded with the allocated slot, near-miss candidates remain unobserved, and counterfactuals for new ranking models lack support in auction logs. Randomisation can make these effects identifiable, but in a priced allocation it is paid for in welfare and potential revenue. Our work studies score perturbations that concentrate exploration on near-ties, minimising opportunity cost. We show that multiplying each score by Fréchet noise leaves the ranking distribution invariant to the monetary scale of an auction, induces a Plackett--Luce policy with tractable item--position propensities, and admits a per-realisation critical price that leaves the incentives of value-maximising advertisers unchanged. Replaying 100M production auctions under four exploration strategies, we estimate that perturbation costs a few thousandths of a percent of revenue at reallocation rates for which $ε$-greedy already forgoes more than a percent, whilst scale-invariant randomisation keeps reserve-price incidence close to the deterministic baseline.

### CaVE: Comparable-Value Mixture-of-Experts for Ranking Heterogeneous Conversions
- arXiv 2612.25649v1 · v1 2026-12-15 23:56 UTC · cs.IR
- Authors: Keerthi Gopalakrishnan, Aysenur Inan, Abhinav Prakash, Yokila Arora et al.
- Topics: Clicks & measurement · score 3 · found via cs.IR
- Link: https://arxiv.org/abs/2612.25649

> A promotional slot often has to pick one action among unlike conversions: signing up for a subscription or credit product (binary), taking a delivery or completing transactions (counts), or redeeming cash rewards (continuous dollars). These labels do not share a relevance scale, and they are not worth the same. Standard learning-to-rank assumes they do, so richer label spaces produce more dispersed pairwise label differences and a shared optimizer can allocate capacity by label resolution rather than user affinity. Scalar per-type reweighting cannot compress that within-type dispersion. We formalize this as heterogeneous entity ranking and present CaVE, a comparable-value mixture-of-experts that makes expected-value ranking well-defined across types. CaVE maps each raw label to a common conversion event so per-type probabilities are comparable, pairs them with an externally estimated causal value term, and routes a shared expert pool with a type-conditioned gate so representations do not collapse. Two heads on the same representation give a controllable value-coverage choice. CaVE-M keeps value out of training, ranks by p*V at scoring, attains the highest value-weighted NDCG (0.762) and expected-value capture (0.870), and can retarget without retraining, but concentrates (coverage 0.332). CaVE-V folds value into training; it trades a little value quality (vNDCG 0.691) for broader coverage (0.622) and is what we deploy. In a large-scale online A/B test against a conversion-optimized production ranker, CaVE-V lifted 30-day customer lifetime revenue by 0.48%. High-value conversions rose, the low-value binary type fell, and click-through per user rose 16%, without collapsing onto a single type.

### Sentence Filtering for Adaptive Retrieval-Augmented Generation in Multi-Hop Question Answering
- arXiv 2612.25581v1 · v1 2026-12-15 22:36 UTC · cs.IR, cs.CL
- Authors: Omala Koralage, Damiano Spina
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.25581
- arXiv comment: 11 pages, 2 figures, 7 tables. Accepted as a non-archival paper at ALTA 2026

> Adaptive Retrieval-Augmented Generation (RAG) systems such as Self-aware Knowledge Retrieval (SeaKR) typically retrieve passages iteratively based on the Large Language Model (LLM)'s internal uncertainty, but use the full retrieved passages as external context without filtering irrelevant content which can reduce answer generation quality. In this work, we examine how sentence-level filtering methods applied to retrieved passages affect answer generation in uncertainty-based adaptive RAG for multi-hop question answering. We compare two filtering approaches: within-passage sentence filtering (WPSF), which filters sentences within each retrieved passage independently and passes all filtered passages to the LLM, and cross-passage sentence filtering (CPSF), which selects the most relevant sentences globally across all retrieved passages and passes a single fused passage to the LLM. Preliminary results on the HotpotQA and 2WikiMultiHopQA multi-hop question answering datasets show that WPSF is significantly more effective than CPSF, yet neither differs significantly from the unfiltered baseline (SeaKR). A qualitative analysis indicates that the results depend largely on how filtering is integrated into SeaKR: the filtered text is not kept for later reasoning steps, which leads to repeated searches and early stops, and CPSF, by selecting a fixed number of sentences across all passages, can leave out the sentence needed for the answer.

### Alambic: Open Medical Rerankers
- arXiv 2612.26959v1 · v1 2026-12-16 16:59 UTC · cs.IR, cs.CL
- Authors: Guillaume Béguec, Antoine de Parthenay, Elsa Doyen, Mathys Rattiname-Delaffon et al.
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.26959
- arXiv comment: 13 pages, 2 figures

> Retrieval-augmented generation for clinicians and biomedical researchers stands or falls on reranking, yet the best biomedical rerankers are language models of 4 to 8 billion parameters that need a GPU, out of reach for hospitals and small teams that must keep patient data on site. We present Alambic, three open biomedical rerankers of 68 M, 120 M and 310 M parameters that run on a CPU. Each one outperforms every open reranker of its size class on four benchmarks of biomedical, clinical and reasoning-intensive retrieval. The 68 M model scores above every open reranker up to 568 M parameters; the 120 M model outscores rerankers five to twelve times larger (43.6 against 41.5 for Qwen3-Reranker-0.6B on the HAKARI medical leaderboard); and the 310 M model retains 93 % of the quality of its 4 B teacher with thirteen times fewer parameters, and matches it on clinical-trial retrieval. The models are distilled from Qwen3-Reranker-4B on 257 k training lists. The gains come from synthetic contrastive queries rather than more question-answer pairs, from a tuned training recipe, and from a stronger 8 B teacher used only on the 35 % of queries that require reasoning. We also measure when a second teacher helps. Across 903 pairs of open rerankers, the gain of an ensemble is predicted by the performance gap and the score correlation of its two members (R^2 = 0.80-0.89); for students, the stronger of our two teachers alone is at least as good as any combination, and a weak second teacher is harmful. The comparison covers 27 open rerankers under one decontaminated protocol. Thanks to early exits, the two larger models are also 22 to 39 % faster than the Ettin rerankers of their class, and all three stay within 0.03 nDCG@10 of them outside the biomedical domain. We release the weights under the Apache 2.0 licence: high-quality biomedical retrieval can now run on site, on standard hardware.

## Other new cs.IR papers, title only (7)
- Analogical Reasoning Between Concept Lattices for Safety-Critical Knowledge Transfer — https://arxiv.org/abs/2612.25564
- Generative Contextual Ranking: Request-Level Global Optimization of Recommendation Slates — https://arxiv.org/abs/2612.25623
- From general benchmarks to domain-specific retrieval: evaluating Bilge-embedding-1B and competing models on Turkish financial legislation — https://arxiv.org/abs/2612.25729
- Disagree to Deploy: Discordance Retrieval for Sparse Evaluation of LLMs — https://arxiv.org/abs/2612.25779
- Where Taste Meets Intent: Relevance-Gated Personalization for Apple Music Search — https://arxiv.org/abs/2612.26242
- Knowing How to Respond: Response-Strategy Alignment and LLM-as-a-Judge Reliability — https://arxiv.org/abs/2612.26537
- What is "Good" for IR-for-Good? A Critical Analysis of the Values and Norms in Societally-Motivated IR Research — https://arxiv.org/abs/2612.27032

## Already listed on an earlier day, still inside the look-back window (95)
- What Does an AI Visibility Score Measure? Separating the Brand from the Noise in GEO — https://arxiv.org/abs/2612.20318 (score 18)
- A Framework for Skill Gap Detection and Training Recommendation Using Large Language Models and Reasoning — https://arxiv.org/abs/2612.24647 (score 12)
- CogFaith: Counterfactual Auditing of LLM Rationales for Cognitive Screening from Language — https://arxiv.org/abs/2612.20329 (score 11)
- Retrieval-Optimal is not Knowledge-Optimal: Disentangled Agentic Search with Confidence Shaping — https://arxiv.org/abs/2612.20834 (score 11)
- Deterring Machines: A Preregistered Experiment on Sanction Threats and the Generality of Rule-Breaking in 44 AI Models — https://arxiv.org/abs/2612.20037 (score 10)
- DeepPCB: Can AI Models Function as Practical PCB Co-Designers? — https://arxiv.org/abs/2612.22897 (score 10)
- Composed Image Retrieval for Cultural Heritage Collections through Query Reformulation with Generative Multimodal Large Language Models — https://arxiv.org/abs/2612.24609 (score 10)
- T$^2$-Cache: Selective Procedural Memory Intervention for Search Agents — https://arxiv.org/abs/2612.24730 (score 10)
- CLOVER: Verifying Recursive Self-Improvement in Open-Ended Question Answering — https://arxiv.org/abs/2612.21750 (score 9)
- Hook First, Play Real: Balancing Personalization and Gameplay Fidelity in Game Video Advertising — https://arxiv.org/abs/2612.23903 (score 9)
- Form Bias in Information Retrieval and RAG: Preferences, Mechanisms, Mitigations, and Challenges — https://arxiv.org/abs/2612.24877 (score 9)
- Divide and Poison: Dispersed RAG Poisoning Evades Similarity-Based Defenses — https://arxiv.org/abs/2612.19745 (score 8)
- PrefGUI: Evaluating Preference-Conditioned Selective Information Use in Mobile GUI Agents — https://arxiv.org/abs/2612.20095 (score 8)
- Second Opinion or Confidence Score? A Budget-Matched Test of Multi-Vendor LLM Panels for Auditing Medical Benchmark Labels — https://arxiv.org/abs/2612.20284 (score 8)
- CRAFT: Correcting Credit Misattribution through Structure-Guided Reallocation for Feature Selection in Recommender Systems — https://arxiv.org/abs/2612.20940 (score 8)
- Cited, but Not Heard: Counterfactual Self-Explanations for Interpretable Spoken Language Assessment — https://arxiv.org/abs/2612.20992 (score 8)
- LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems — https://arxiv.org/abs/2612.21308 (score 8)
- A Framework for Legal-Intent-Aware Retrieval and Agentic Source Selection — https://arxiv.org/abs/2612.21490 (score 8)
- BubbleTune: Moving Agent Experience into Weights with Spare Serving Capacity — https://arxiv.org/abs/2612.21547 (score 8)
- Slurmtainer: Safer Agentic Supercomputer Use in Userland — https://arxiv.org/abs/2612.21776 (score 8)
- FakeFlickr: A Paired Benchmark for AI-Generated Image Detection with Recursive Generative Inpainting — https://arxiv.org/abs/2612.22133 (score 8)
- VulDelta: Difference-Centric Pairwise Vulnerability Detection via Joint Role Attribution — https://arxiv.org/abs/2612.23102 (score 8)
- Query Trees: A Measurement Theory for Auditing Brands in Generative Answers — https://arxiv.org/abs/2612.22548 (score 8)
- SUSTAIN-ATT&CK: Multimodal Technique Attribution under Restricted Log Access — https://arxiv.org/abs/2612.22565 (score 8)
- Guarding Agentic Conversations: Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic — https://arxiv.org/abs/2612.23324 (score 8)
- From expert elicitation to computable scientific context for connected laboratories — https://arxiv.org/abs/2612.23398 (score 8)
- WANDER: Bridging Human Workflow and Automated Computer Use via Naturalistic Demonstrations and Enhanced Retrieval — https://arxiv.org/abs/2612.24260 (score 8)
- How Reliable Are SHAP and LIME Explanations for Network Intrusion Detection? Stability, Faithfulness and Manipulability — https://arxiv.org/abs/2612.24426 (score 8)
- Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory — https://arxiv.org/abs/2612.24932 (score 8)
- Purpose-Aware Product Ranking via LLM-Annotated Aspect Ratings: A User-Centric Evaluation — https://arxiv.org/abs/2612.20691 (score 7)
- WriTrace: Bridging Mediation Gaps in LLM-assisted Source-Grounded Authoring — https://arxiv.org/abs/2612.21949 (score 7)
- Interpretability (Propositional and Mechanistic) Needs Behavior — https://arxiv.org/abs/2612.22864 (score 7)
- Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation — https://arxiv.org/abs/2612.13532 (score 6)
- PLAMI: Efficient Robot Agents for Long-Horizon Manipulation — https://arxiv.org/abs/2612.19034 (score 6)
- Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation — https://arxiv.org/abs/2612.19876 (score 6)
- From Predictive Evidence to Ethical Judgment: A Retrospective Audit of Automobile Insurance Models — https://arxiv.org/abs/2612.20338 (score 6)
- Does a Class Weight Pay? A Matched-Twin Audit of Weighted Configurations in Boosted One-vs-Rest Top-$K$ Ranking — https://arxiv.org/abs/2612.20772 (score 6)
- Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes — https://arxiv.org/abs/2612.20880 (score 6)
- AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control — https://arxiv.org/abs/2612.20951 (score 6)
- Efficient Reward Manipulation Attacks against GRPO under RLVR — https://arxiv.org/abs/2612.21403 (score 6)
- Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains — https://arxiv.org/abs/2612.21441 (score 6)
- Poisoning the Test-Time Cache of Vision-Language Models — https://arxiv.org/abs/2612.21478 (score 6)
- ConceptAttack: Concept-Wise Optimization for Black-Box Adversarial Attacks on Large Vision-Language Models — https://arxiv.org/abs/2612.21740 (score 6)
- The Deepfake Hydra: An empirical audit of open-weights deepfake models post-takedown — https://arxiv.org/abs/2612.23104 (score 6)
- ScaleMore: Scaling Object Motion Representations for Robotic Manipulation — https://arxiv.org/abs/2612.22658 (score 6)
- SCoRe: Defending LLM Pre-Training Against Data Poisoning With Source-Conditioned Recovery — https://arxiv.org/abs/2612.23293 (score 6)
- Hierarchical Policy Learning for Dexterous Manipulation: Status and Future — https://arxiv.org/abs/2612.24999 (score 6)
- Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy — https://arxiv.org/abs/2612.23993 (score 6)
- Beyond Usefulness: A Child-Rights and AI-Governance Audit of AIEdTech Tools for Teachers — https://arxiv.org/abs/2612.24037 (score 6)
- The Compression Tax: An Audit of How Post-Training Quantization Redistributes Safety and Fairness Failures in Open Language Models — https://arxiv.org/abs/2612.24159 (score 6)
- CHIEF: Cost-Efficient Hybrid Text-to-Query Execution-in-the-loop Framework over EHR Tables and Clinical Notes — https://arxiv.org/abs/2612.20006 (score 5)
- Policy-Gated Verifiable Inference for GraphRAG — https://arxiv.org/abs/2612.20492 (score 5)
- Query Likelihood, Three Decades Later — https://arxiv.org/abs/2612.25077 (score 5)
- HAB: Benchmarking Hardware-Grounded Arduino Code Generation from Natural Language — https://arxiv.org/abs/2612.20014 (score 4)
- TopoSID: Topological Pairwise Alignment for Semantic ID in Generative Recommendation — https://arxiv.org/abs/2612.20909 (score 4)
- Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs — https://arxiv.org/abs/2612.22527 (score 4)
- Vector length shifts MTEB classification rankings under a fixed-penalty probe — https://arxiv.org/abs/2612.23818 (score 3)
- Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory — https://arxiv.org/abs/2612.25039 (score 3)
- Near-Miss Context Contamination and Language-Asymmetric Evidence Arbitration in LLMs — https://arxiv.org/abs/2612.19806 (score 1)
- Retrieve, Read, or Reason? Dynamic Action Trajectory Optimization for Multimodal Document Understanding — https://arxiv.org/abs/2612.21852 (score 1)
- Enhancing Transition Pattern Memorization and Generalization in Generative Recommendation — https://arxiv.org/abs/2612.21865 (score 1)
