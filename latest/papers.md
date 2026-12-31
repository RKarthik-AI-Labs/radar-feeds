# Paper candidates — 2026-12-31 (IST)

Generated 2026-12-31 08:31 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 24 new topic matches · 8 other new cs.IR · 83 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (24), highest score first

### The Weather Alibi: Cross-Carrier Causal Auditing of Airline "Weather" and Unmatched "ATC/NAS" Attribution in U.S. Federal Aviation Filings
- arXiv 2612.48713v1 · v1 2026-12-30 15:58 UTC · cs.CY
- Authors: Joseph Call
- Topics: Citation & source selection, Clicks & measurement · score 14 · found via cs.CY
- Link: https://arxiv.org/abs/2612.48713
- arXiv comment: 10 pages, 5 figures, 3 tables. Reproducible code and 28 result tables available at https://github.com/jbcallv/skyalibi
- Full text: data/fulltext/2612.48713.txt

> Under U.S. Department of Transportation (DOT) rules, airlines owe meal vouchers, hotels, and rebooking for controllable Air Carrier disruptions, yet avoid liability when citing Extreme Weather or the National Aviation System (NAS). We audit 26,354,274 U.S. domestic flights across the 60 busiest airports (2019 and May 2021-December 2025), aligned in UTC with NOAA ASOS sensors, 343,164 Convective SIGMETs, 68,808 FAA ground-stop/GDP advisories, and FAA aircraft registrations. Stripping late-inbound cascades leaves 21.04 million flights across four physical weather tiers; comparing rivals inside identical (Date x Origin x Dest x 2h UTC x Aircraft Class) cells via CMH matching and Absorbed HDFE panels yields four findings. First, 74.2% of mild-weather claims occur while every rival flies cleanly (67.6% with >=2 rivals; 71.3% with >=3, vs. 35.1% in severe storms). Second, mild-weather attribution spikes at Allegiant (+7.83/1k), Frontier (+4.05/1k), Spirit (+3.08/1k), and American (+1.18/1k; +1.63/1k first-wave), while mild-weather leaders show zero excess in real storms. Third, Pure Unmatched ATC/NAS (zero FAA hold) is 8-10x larger (109,630 flights in 2025; ~1.24M excess pax/yr), including a gate-delayed channel (~501k pax/yr) led by Allegiant, Spirit, and Alaska; at LAX, SkyWest's Delta-branded clear-sky weather claims fell 95.5% after Terminal 3 opened. Fourth, after DOT's September 2022 dashboard, eight of ten carriers shifted 3h+ disruptions from Air Carrier into Weather. All headline findings pass 500-rep permutation falsification (4.80% Type-I error).

### Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers
- arXiv 2612.47634v1 · v1 2026-12-30 03:03 UTC · cs.AI, cs.CL, cs.IR
- Authors: Seungwon Ha, Mujeen Sung, Donghee Choi
- Topics: Query fan-out · score 10 · found via cs.AI, cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.47634
- arXiv comment: To be submitted to SIGIR 2027
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Query expansion helps retrieval by adding external knowledge to the query. Knowledge graphs (KGs) offer such knowledge as individual facts. However, expansion knowledge is often appended to the query. The appended text can dilute the original query and cause query drift, a shift away from the original intent. Gains are therefore unstable, and performance degrades on many queries. Existing KG-based query expansion methods share this problem: they condense the retrieved facts into a single passage that is appended to the query or interpolated with its embedding, and they either disturb the query or bring only small gains. We propose KG-Steer, a novel training-free method that uses activation steering to add KG knowledge to the query inside the retriever instead of in its input. For each query, KG-Steer groups retrieved triples into knowledge units and asks a large language model to score how useful each unit is for retrieval. KG-Steer then builds one steering vector per unit and adds the score-weighted sum of the vectors to the retriever's hidden representation of the query. On four benchmarks with four dense retrievers, KG-Steer achieves the best retrieval score in 12 of 16 settings and the best robustness index, which compares the numbers of improved and degraded queries, in 12. Appending the same knowledge as text is less effective in most settings, which shows that how the knowledge is added matters, not only what is added.

### PrivSpec: Interpretable Privacy Auditing of Text Obfuscation via Sparse Autoencoders
- arXiv 2612.48374v1 · v1 2026-12-30 12:43 UTC · cs.CL, cs.CR, cs.LG
- Authors: Zixuan Zhang, Jinxin Zuo, Jinxiang Pang, Yueming Lu et al.
- Topics: Citation & source selection, Clicks & measurement · score 10 · found via cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.48374
- arXiv comment: 22 pages (13-page main paper, 9-page appendix), 9 figures, 17 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> As large language models (LLMs) advance in contextual reasoning, publicly released unstructured texts containing sensitive information, such as clinical notes, industrial logs, and social media posts, face growing inference-time privacy risks, demanding reliable measurement of text obfuscation efficacy and residual leakage. However, existing auditing methods, including surface matching, black-box LLM judges, and dense representation probes, generalize poorly to unseen obfuscators or open-vocabulary secrets and fail to provide interpretable localization of the semantic concepts or text spans driving exposure. We present PrivSpec, an interpretable privacy auditing framework built on pretrained sparse autoencoders (SAEs) that combines format-aligned counterfactual controls with privacy-specificity weighting to isolate secret-related sparse concepts while suppressing background context and positional sink noise without manual rules. Reusing the same frozen features and weights in a single forward pass, PrivSpec applies unsupervised log-compressed aggregation to jointly output risk scores and annotation-free token-level attribution for compliance review and targeted remediation. Across two independent auditing backbones and multilingual benchmarks, PrivSpec improves open-vocabulary risk ranking by up to 6.5 percentage points in ROC-AUC over regularized dense linear probes and achieves up to 0.947 ROC-AUC under zero-retraining transfer to unseen obfuscators while avoiding the score collapse of supervised probes. Its token-level attribution also improves implicit quasi-identifier localization by 12.8 percentage points over dense projection and guides iterative redaction to reduce attack success rate on compromised texts from 100% to 35%-55%, while its risk scoring attains 80%-90% high-risk triage precision under a 10% review budget.

### Rethinking Visual Document Retrieval with Agentic Search using Learned Sparse Representations
- arXiv 2612.48794v1 · v1 2026-12-30 16:32 UTC · cs.IR
- Authors: Tz-Huan Hsu, Jimmy Lin
- Topics: Query fan-out · score 10 · found via cs.IR
- Link: https://arxiv.org/abs/2612.48794
- arXiv comment: 9 pages, 3 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Visual document retrieval is dominated by dense retrievers that map textual queries and page images into a shared embedding space for semantic matching. While learned sparse retrievers may offer greater search efficiency and require less storage than their dense counterparts, a substantial gap in one-shot retrieval effectiveness remains. Motivated by prior findings that more capable agents can narrow the effectiveness gap between lexical and dense retrieval in textual agentic search, we ask: Is learned sparse retrieval with inverted indexes sufficient for agentic search over visual documents? We extend Piika, a BM25-based search agent for text, to retrieve page images from an inverted index of learned sparse representations and to crop them for fine-grained inspection. We show that Piika with GPT-6.1-Terra and V-SPLADE-Efficient is competitive with strong one-shot dense baselines on ViDoRe v1 and surpasses them on the more challenging ViDoRe v2 and out-of-distribution query sets. Piika achieves its largest gains over one-shot V-SPLADE-Efficient on sets containing non-English queries, where the effectiveness gap between sparse and dense retrieval is widest. Overall, our results suggest that learned sparse retrieval with inverted indexes is sufficient for effective agentic search over visual documents.

### Red-Teaming Reasoning Monitors by Compressing Hidden Scratchpads
- arXiv 2612.47859v1 · v1 2026-12-30 06:27 UTC · cs.AI, cs.CR
- Authors: Matan Shtepel, Andrew Ilyas
- Topics: GEO/AEO, Citation & source selection · score 9 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.47859
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> One of the most promising defenses against misaligned AI systems is to detect when they misbehave by monitoring their reasoning. Evaluating the robustness of reasoning monitors requires eliciting AI models to perform covert, misaligned actions that can be used to stress-test monitors. Thus far, existing methods (e.g., prompt optimization, finetuning) largely fail at eliciting successful evasion at a level greater than plain prompting. In this paper, we study the landscape of unmonitorability elicitations. We propose Scratchpad Compression, an RL-based method that achieves substantially higher successful evasion scores than all other elicitations we test, allowing for more effective red-teaming of misbehavior monitors.

### FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers
- arXiv 2612.48820v1 · v1 2026-12-30 16:40 UTC · cs.CL, cs.IR
- Authors: Angqing Jiang, Jianlyu Chen, Changxiong Liu, Peisheng Jin et al.
- Topics: Citation & source selection, Query fan-out · score 9 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.48820
- arXiv comment: 19 pages, 5 figures
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Scientific discovery depends on high-quality ideation targeting open knowledge gaps. Yet as literature expands, conventional search over unstructured collections narrows exploration, especially for AI research agents that must repeatedly synthesize fragmented sources within finite context windows. Here we introduce FrontierScholar, a hierarchical literature wiki that shifts agents from paper-centric retrieval to knowledge-centric exploration. Offline, it distills papers into structured pages, organizes them into a multi-level research tree, and synthesizes cross-paper progress and open gaps. Online, agents navigate this hierarchy through a lightweight interface, moving from broad domains to specific research lines and underlying papers. Compared with web search and specialized baselines, FrontierScholar improves paper-search recall, report citation coverage, and the novelty of proposed ideas. Human-validated re-evaluation shows that search benchmarks omit valid papers and that hierarchical navigation recovers relevant literature missed by existing retrieval methods while maintaining high precision. FrontierScholar thus provides a stronger foundation for autonomous scientific discovery.

### SQLAct: SQL as the Action Space for Web Agents
- arXiv 2612.47759v1 · v1 2026-12-30 05:02 UTC · cs.AI, cs.DB
- Authors: Renjie Liu, Jinkun Lin, Ding Ding, Zhuohan Gu et al.
- Topics: Agents · score 8 · found via cs.AI, search abs:"web agents" AND abs:"websites"
- Link: https://arxiv.org/abs/2612.47759
- arXiv comment: 14 pages, 11 figures, 4 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> LLM-based web agents carry out user tasks on websites through UI actions, code, site-specific tools, or compiled programs. However, none of these action spaces is both expressive, i.e., able to express almost any task that a website supports, and succinct, i.e., the intent of a task easily maps onto a short sequence of actions. As a result, existing agents either yield long trajectories or fail to express unseen tasks, leading to low success rates, high latency, and high cost. Our key insight is that many websites are backed by databases, so the tasks on them are representable as SQL statements. Based on this insight, we present SQLAct, a web agent paradigm whose action space is SQL. SQLAct models a website as virtual web tables through a table spec, which binds SQL operations to the actions of the website and is generated automatically by a builder agent, once for each website. At run time, the agent works in a loop whose only action is a SQL statement, and a web SQL engine executes each statement on the live website with query optimizations such as predicate pushdown, order pushdown, and incremental replay. On all 1,344 tasks of WebArena and WebChoreArena with 5 LLMs, SQLAct forms a new Pareto frontier of success rate, cost, and latency. With each model, it achieves the highest success rate on both benchmarks. Overall, SQLAct beats the strongest baselines in success rate by up to 5.2 percentage points while running 2.5x to 3x faster at as little as 1/5 of the cost. The source code is available at https://github.com/Liu-rj/SQLAct.

### BrowSA: Semantic Aware Sparse Attention for Web Agents with KV cache packing
- arXiv 2612.47797v1 · v1 2026-12-30 05:31 UTC · cs.AI, cs.CL, cs.DC
- Authors: Jiaheng Lu, Shiqi He, Xian Wang, Xuting Liu et al.
- Topics: Agents · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.47797
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Browser agents re-read tens of thousands of tokens of serialized DOM at every step, yet only a small fraction of that context influences the next action. Sparse attention can skip the rest, but existing methods drag in irrelevant neighbors and/or put substantial pressure on the hardware. We observe that web pages, system prompts, and action histories already carry semantic boundaries through HTML and other structured formats. BrowSA exploits these boundaries twice. It selects among chunks defined by the prompt's semantic boundaries and ranks them with a score calibrated for unequal chunk lengths. A placement stage then packs these chunks into physical KV pages, so the units the scorer selects are the units the kernel fetches. BrowSA reduces decode attention latency by up to 68% over dense attention while matching or exceeding its task success on WebVoyager, GAIA, and Online-Mind2Web.

### Identifiability of Policy-Change Attribution from Endpoint Logs of First-Match Firewalls
- arXiv 2612.48019v1 · v1 2026-12-30 08:48 UTC · cs.CR
- Authors: Özkan Canay, Cem Özkurt, Fatmir Garri
- Topics: Citation & source selection · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.48019
- arXiv comment: 21 pages, 5 figures, 8 tables. Submitted to IET Information Security
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Firewall logs can record the action and deciding rule before and after a policy change committed at once, but not intermediate policies with only some edits applied. Attributing a fixed model's error change to individual edits depends on what endpoint logs identify, which this paper characterizes for first-match rule lists under commuting single-slot mutations. A symbolic evaluator reads the endpoint log, change grammar, traffic weights and model predictions. It brackets every coalition risk through a status and an action channel, identifying it when neither is open. Where the grammar realizes every assignment the evaluator leaves open, as unconstrained-region grammars do, non-identification occurs exactly at open channels, and under a rank condition Shapley values are identified exactly when all coalition risks are. Predictions frozen before the census held over 60.2 million stratum-world evaluations of three larger grammars, with no census criterion violated, negative controls detecting planted violations and an independent verifier agreeing. Exact grammar realizability narrowed share bounds materially beyond a cellwise first-match box in 28% to 46% of problems, below the prespecified 50%. Standard incomplete-game completion classes, applied to the centered risk game, were infeasible on 46% to 91% of them. On a controlled benchmark, a log-only estimator and two tuned tree ensembles failed the locked attribution gates, and a prespecified test did not show the predicted link between rule overlap and error. The setting is synthetic grammars with complete, noise-free endpoint logs; a motivating enterprise audit whose logs lacked rule identifiers in 90.5% of records lies outside it.

### BeyondHit: Training a Reference-Guided Agent for Product Grid Advertising with DC-GRPO
- arXiv 2612.48115v1 · v1 2026-12-30 09:47 UTC · cs.AI
- Authors: Peng Shi, Shiyu Tian, Jiajin He, Tong Guo et al.
- Topics: Ads · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.48115
- arXiv comment: Preprint, 14 pages (8 pages main text, 6 pages supplement), 7 figures, 5 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Commercial advertising needs many grid layouts for one item while keeping its claims factual. Historical successful ads (hits) offer reusable creative structure -- settings, layouts, narrative choices -- but their product-specific content cannot be reused directly. We present BeyondHit, which organizes historical ads into a graph of clusters linked by shared creative attributes and generates alternative nine-panel ads for a target product. A language policy is the only trained component: it selects a first reference from the graph, reads an updated menu, decides whether to stop or add a second reference, then writes a grounded nine-panel plan for a frozen renderer. References supply structure; target records supply the facts. Training this policy from a whole-grid outcome is hard: one trajectory-level reward covers both a short reference decision and a long plan, and the stop action is too rare to appear in ordinary rollout groups. We therefore introduce distribution-corrected group relative policy optimization (DC-GRPO). Constructed groups cover every legal second-turn label; a selection contrast weights label means by probed policy mass, and a within-label contrast compares the two continuations under each label. These signals are routed to the second-action token and planning tokens, with an optional panel-level term routing each panel's score to its description. After 50 updates at matched trajectory budgets, DC-GRPO stops after one reference on 47 of 279 validation products, whereas GRPO and a fivefold action-advantage control stop on none. Products that switched to stopping had higher initial reference overlap, and on nine held-out disagreement pairs one-reference grids covered the selling-point checklist in nine of nine cases versus four of nine two-reference grids. DC-GRPO thus makes the second-turn reference decision learnable with comparable offline return to GRPO.

### From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency
- arXiv 2612.48404v1 · v1 2026-12-30 13:07 UTC · cs.AI, cs.CL, cs.IR
- Authors: Zida Liang, Shuhang Chen, Wencai Ye, Chaoyi Wang et al.
- Topics: Brand/product recommendation, Ads · score 8 · found via cs.AI, cs.CL, cs.IR, search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.48404
- arXiv comment: Project page: https://github.com/Greek-Guardian/KADllm
- Full text: data/fulltext/2612.48404.txt

> Pretrained large language models (LLMs) offer new opportunities for industrial generative retrieval by generating semantic identifiers (SIDs) directly from user context. However, adapting them to production systems presents three challenges: acquiring domain knowledge and recommendation capabilities while preserving general-purpose abilities, effectively leveraging long textual user profiles under limited input budgets, and supporting high-throughput candidate generation. To address these challenges, we propose KAD, a unified LLM-based framework for industrial generative retrieval. First, WideTuning expands pretrained feed-forward networks with trainable channels to provide additional adaptation capacity. Combined with multi-task continued pretraining and retrieval supervised fine-tuning, it supports SID grounding, domain knowledge acquisition, and personalized retrieval while aiming to limit degradation of pretrained capabilities. Second, we compress long global user profiles into a small set of soft tokens and introduce InterGate, a lightweight interaction-driven gating mechanism that dynamically weights each soft token through intermediate-layer residual fusion. Third, GRBeam enables efficient wide-beam SID generation for hybrid-attention LLMs by exploiting stateless suffix replay to reduce decoding-state memory overhead. An online A/B test on Kuaishou shows that KAD increases revenue by 2.23% in e-commerce advertising scenarios. KAD is now deployed across these scenarios on the Kuaishou App, serving over 400 million users daily. Project page: https://github.com/Greek-Guardian/KADllm.

### Dutch ModernBERT: Pretraining, Design Ablations, and Text-and-Data-Mining Opt-Out Filtering
- arXiv 2612.48583v1 · v1 2026-12-30 14:58 UTC · cs.CL
- Authors: Yeb Havinga
- Topics: Crawl · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.48583
- arXiv comment: 8 pages, 2 figures, 4 tables. Code: https://github.com/yhavinga/mbert-jax ; Models: https://huggingface.co/collections/yhavinga/dutch-modernbert-dmbert-6ad88daa5fd4ce2106e7901a
- Full text: data/fulltext/2612.48583.txt

> We present dmbert, four 1,024-token Dutch ModernBERT encoders (230M and 317M parameters) pretrained from scratch in JAX/Flax for ~162B tokens on either Dutch CulturaX or an opt-out-filtered Dutch FineWeb-2 subset that excludes domains with machine-readable text-and-data-mining (TDM) reservations and redacts personal-data patterns. Pre-registered 230M ablations show that a minimal recipe---15% single-token masking, a two-pass warmup-stable-decay schedule, and float32 attention logits with a $10^{-4}$ masked-token z-loss for bfloat16 stability---matches or outperforms more complex span-denoiser mixtures, multi-head denoisers, low-masking cooldowns, instruction-masked decay phases, and corpus rehydration on downstream fine-tuning. At 230M parameters, training on opt-out-filtered FineWeb-2 rather than CulturaX lowers NLI, QA, and NER scores by 1.7--3.0 points (roughly half from corpus choice and half from opt-out filtering); scaling on the exact same filtered corpus to 317M recovers nearly the entire gap, yielding an openly accessible Dutch encoder with no measurable training-document memorization.

### From Mind to Action: Reinforcement Fine-Tuning based E-commerce Customer Behavior Prediction with Theory of Mind
- arXiv 2612.48600v1 · v1 2026-12-30 15:04 UTC · cs.CL
- Authors: Chunkit Chan, Yifan Gao, Xin Liu, Xiaoman Pan et al.
- Topics: Brand/product recommendation · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.48600
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Theory of Mind (ToM), the ability to infer and attribute mental states of others, is a fundamental aspect of human cognition and decision-making. In e-commerce environments, understanding customer mental states is essential for supporting diverse tasks including recommendation and sentiment analysis. However, existing approaches largely rely on task-specific architectures and shallow behavioral patterns, overlooking the structured mental-state reasoning that underlies customer decisions. To address this gap, we introduce ECommerceToM, the comprehensive Theory-of-Mind benchmark for evaluating latent mental-state reasoning in e-commerce customer behavior understanding. ECommerceToM systematically annotates customer mental states using a Belief-Desire-Intention (BDI) framework and supports evaluation across six diverse tasks derived from the ECInstruct benchmark. Building on this benchmark, we further propose a BDI-enhanced reinforcement fine-tuning (RFT) framework that incorporates structured mental-state supervision to improve reasoning and transferability across e-commerce tasks in ECInstruct. Empirical results demonstrate that explicitly modeling customer mental states consistently improves performance over state-of-the-art baselines across diverse tasks in ECInstruct, particularly under in-domain and out-of-distribution settings involving unseen products and instructions within the e-commerce domain.

### Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use
- arXiv 2612.48633v1 · v1 2026-12-30 15:23 UTC · cs.CL, cs.LG
- Authors: Zhixiang Wei, Yongxiang Hua, Yunhang Shen, Zhangquan Chen et al.
- Topics: Agents · score 8 · found via HF daily papers, cs.CL
- Link: https://arxiv.org/abs/2612.48633
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> We present Youtu-VL-GUI, an open GUI-only computer-use agent that uses a compact model and controls macOS, Windows, and Ubuntu through screenshots, a mouse, and a keyboard alone. Large language models are increasingly asked not only to answer questions but to operate computers, and existing efforts follow two routes: CLI-oriented agents act through shells, scripts, and command-line tools, whereas GUI-oriented agents perceive the screen and act with a mouse and keyboard. We pursue the GUI route because it requires nothing beyond the interface software already offers to humans, while placing the agent on a shared screen that the user can watch, interrupt, and correct. Open models, however, still trail closed systems under GUI-only control, and their strongest published results often rely on shells or application APIs, which leaves open how far the screen alone can take an open model. We build tasks whose outcome a program can check, and apply supervised fine-tuning to selected turns of verified demonstrations, progressing from short to long contexts. We train on live desktops with reinforcement learning and use prefix trees to assign credit to individual turns. One harness drives data collection, training, and evaluation through the same interaction loop. Under GUI-only evaluation, Youtu-VL-GUI delivers competitive performance across all three desktop platforms while activating a small fraction of the parameters used by the strongest open-source agents. On macOS, it leads the open-source models in our comparison with scores of 75.0% on MacAgentBench and 89.6% on MacArena. On Ubuntu, it records the strongest GUI-only score in that comparison on the long-horizon workflows of OSWorld2.1 (56.1%), and on Windows it reaches 67.5% on Windows Agent Arena, remaining competitive with open-source models an order of magnitude larger.

### SkyCUA: Towards Real-Time Computer-Use Agents
- arXiv 2612.48821v1 · v1 2026-12-30 16:41 UTC · cs.CL
- Authors: Yuhan Guo, Pengfei Wang, Qiankun Shi, Feng Ji et al.
- Topics: Agents · score 8 · found via HF daily papers, cs.CL
- Link: https://arxiv.org/abs/2612.48821
- arXiv comment: Project page: https://accio-org.github.io/SkyCUA ; Code: https://github.com/Accio-org/SkyCUA ; Models: https://huggingface.co/collections/Accio-Lab/skycua
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Computer-use agents rely on vision-language models to map screenshots to actions. Generating a reasoning trace before every click delays execution. We introduce SkyCUA, a dual-speed framework that learns direct action prediction while preserving explicit reasoning on a shared frozen backbone. First, learned thinking slots and structured heads let a fast policy predict clicks in one forward pass. Second, we distill a slow teacher's pre-action hidden state into the fast action slot so the fast policy can act without generating a rationale. Third, fast-slow collaboration routes difficult steps to the frozen model to act and leave a short plan for subsequent fast steps. SkyCUA reduces response times on reactive tasks and in real-time games. Across desktop, web, and mobile web tasks, it consistently reduces inference time and outperforms native reasoning on most multi-step benchmarks.

### TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation
- arXiv 2612.47800 · v1 2026-12-30 00:00 UTC · 
- Authors: Chak-Wing Mak, Zewen Yang, Xiaojie Zhang, Guanyu Zhu et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.47800
- Full text: data/fulltext/2612.47800.txt

> Complex robotic manipulation requires interpreting visual scenes and reasoning over physical interactions whose consequences compound across steps, yet existing benchmarks largely focus on short-horizon skills where actions remain weakly coupled. We introduce TOWER, a physically grounded benchmark for contact-rich, long-horizon bimanual manipulation, in which actions alter object contacts, structural stability, and the feasibility of subsequent interactions. Built on repeatable Jenga structures, TOWER defines six configurable task families spanning bimanual coordination and tool use across twelve two- and three-layer configurations, with 6,000 teleoperated real and 6,000 scripted simulated demonstrations. A measurement-grounded Real2Sim pipeline calibrates scene geometry, camera views, robot dynamics, and contact friction to construct aligned simulated counterparts for scalable evaluation. Evaluating four policy architectures across 48 paired real-sim settings (960 human-scored rollouts), our progress and disturbance metrics uncover substantial partial completion (11.9%-77.5%) hidden by zero binary task success, lower progress in five of six tasks at greater height, and strong real-sim correspondence (Pearson r = 0.880, normalized MMRV 0.1217). TOWER provides a unified, reproducible testbed for studying how policies respond to interaction-induced structural change and supports systematic policy evaluation across reality and simulation. Project materials are available at https://tower-benchmark.com.

### xSleep-RAG: Retrieval-Augmented Generation for Explainable Sleep Foundation Models
- arXiv 2612.47513v1 · v1 2026-12-30 00:29 UTC · cs.CL
- Authors: Young-Seok Kweon, Gi-Hwan Shin
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.47513
- arXiv comment: 7 pages, 2 figures, 4 tables. Accepted at the 15th International Winter Conference on Brain-Computer Interface (BCI 2027)
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Sleep is essential to human health. Recent sleep foundation models use overnight polysomnography (PSG) to predict a range of diseases and have shown strong predictive performance. Even with strong performance across a cohort, individual risk scores can be difficult to interpret and trust without clinical context and supporting evidence. To provide this context, we propose xSleep-RAG, a retrieval-augmented generation framework that connects disease scores from a pretrained sleep foundation model with relevant clinical literature. The model uses a PSG recording and the subject's age and sex to produce a separate score for each disease. When a user asks about the six-year risk of a particular disease, xSleep-RAG extracts the disease name and uses embedding-based retrieval and reranking to identify the corresponding model output. It then selects the corresponding score, searches PubMed for studies on sleep and the requested disease, and ranks the retrieved articles by relevance. A language model uses the selected score and retrieved abstracts to produce a qualitative risk statement and a separate clinical explanation with citations. On the Sleep Heart Health Study dataset, disease extraction achieved 98.92% accuracy and medical entity linking achieved 100% accuracy among correctly extracted queries. Using the five highest-ranked articles, xSleep-RAG achieved 79.40% citation recall, 60.92% citation precision, and 68.94% citation F1. xSleep-RAG thus adds clinical context to sleep-based disease predictions through explanations that cite the supporting literature.

### Quantisation Preserves Accuracy, Not Resistance to Pressure: A Four-Check Audit of Quantised Language Models
- arXiv 2612.47715v1 · v1 2026-12-30 04:11 UTC · cs.CL, cs.SE
- Authors: Janhavi Khindkar, Maria Lomaeva
- Topics: Clicks & measurement · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.47715
- arXiv comment: Oral at the 5th Workshop on Deployable AI (DAI 2027), AAAI-27. 13 pages, 8 figures, 7 tables. Code: https://github.com/Jank14/DeployableAI
- Full text: data/fulltext/2612.47715.txt

> Industries often prefer quantised models to the full-precision ones in production due to their hardware, energy and latency costs. They also maintain the original performance of the model, which is traditionally measured with accuracy. In this work, we challenge this assumption with a four-check audit of how quantised variants behave under pressure, which is especially important for deployment in safety-critical areas. Across 61 quantised files of seven open-weight Llama and Qwen models (1B to 32B), many files give in to a user's wrong suggestion more or less often than their full-precision model. Accuracy hides this behaviour, because answers flip in both directions and cancel out: for 4-bit files, accuracy changes by 0.6 points in the median, the share of wrong answers under pressure by 4.0. The change is not explained by lost confidence, is specific to the user's suggestion, and shows up again when the user keeps pushing over several turns. The effect is smaller in the 32B model, although the 32B model itself, unlike the 3B-8B models, often gives in on moral questions (MoralChoice). For most GGUF files we tested, the change is no larger than what random weight errors of the same size produce. Nothing breaks inside the compressed files: they still encode that the suggestion is wrong, while the weights of a few layers make the reaction to it stronger or weaker and intact heads pass it on. This is why neither an accuracy test nor a weight-error number can catch these changes, and why we argue for a behavioural audit before deployment. Additionally, we show that provenance matters: official quantised releases are not always the best choice.

### Controller-Poisoning Denial-of-Service Attacks and Defenses for Adaptive Free-Space Quantum Key Distribution
- arXiv 2612.47911v1 · v1 2026-12-30 07:24 UTC · quant-ph, cs.CR
- Authors: Murtuza Lemonwala, Laxima Niure Kandel
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.47911
- arXiv comment: 5 pages, 3 figures, 3 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Adaptive controllers let quantum key distribution (QKD) track changing free-space links by choosing each block's dimension, acceptance thresholds and key length from the public data of earlier blocks. Because every block remains a fixed-length protocol, a wrong channel model costs key but never secrecy. We show that an eavesdropper can make the model wrong on purpose. By disturbing a few blocks, she poisons the controller's turbulence estimate and recalibration, and it then runs the clean blocks that follow with pessimistic settings. On a simulated aircraft-to-ground high-dimensional QKD link, against a published finite-key feed-forward controller left unchanged, disturbing 5% of blocks removes 11-22% of the key per pass, 2.8-5.0 times the key of the disturbed blocks themselves. A light source aimed at the receiver suffices, and a 10% partial intercept already doubles its own cost. A linear-response model built from single-block impulse responses predicts the amplification from the controller's memory, and reveals a daytime dimension lock-out: one disturbed block can keep the controller off a good dimension for the rest of the pass. We propose bounded updates on the turbulence and count estimates: they keep the security argument, fire 4.3 times per clean 160-block pass at no measurable key cost, reduce an attacker's per-block influence to that of an honest fluctuation, remove 44-96% of the excess loss, and cut amplification to 1.4-1.9 for every one of six controller designs tested. Secrecy is never at risk; availability is, and adaptive QKD must be designed for it.

### PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation
- arXiv 2612.47921v1 · v1 2026-12-30 07:31 UTC · cs.RO, cs.AI, cs.LG
- Authors: Yizhuo Wu, Bingxuan Li, Huan Zhang
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.47921
- arXiv comment: Project website: https://premo-motion.github.io/
- Full text: data/fulltext/2612.47921.txt

> Vision-language models (VLMs) have recently shown strong promise for robot control, yet existing approaches rely on slow, coarse text-command generation. In this work, we demonstrate that the frozen VLM already encodes the intended arm trajectory in its hidden states prior to decoding. To read this trajectory hierarchically, we introduce PreMo-Tok, a prefix-executable, coarse-to-fine B-spline tokenization in which every prefix decodes into a complete trajectory. Probing through this representation reveals that deep hidden states capture both the destination and the global path of the intended motion. Executed directly, these trajectories achieve a success rate on LIBERO comparable to that of the VLM's own text commands. Building on these findings, we propose PreMo, which reads this coarse trajectory in a single prefill pass and lets a lightweight, geometry-conditioned policy supply the finer levels by continuing the same token sequence. On LIBERO, PreMo improves the success rate by 8.8 percentage points over the text-generating agent built on the same VLM and harness while reducing time to success by 54%. It also transfers zero-shot to unseen tasks and environments, including real-world manipulation, achieving a 93.3% success rate across four tasks on a physical robot.

### Better Pass@k, Worse Decisions: Identifiability and Auditing of Verifier-Guided Selection
- arXiv 2612.48338v1 · v1 2026-12-30 12:17 UTC · cs.AI, cs.CL
- Authors: Yuhan Rui, Guanyu Zhu, Dongsheng Hou, Yanqiao Chen et al.
- Topics: Clicks & measurement · score 6 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.48338
- arXiv comment: 38 pages (8 pages main text, 6 figures, 4 main tables; appendices A-H)
- Full text: data/fulltext/2612.48338.txt

> Increasing the number of samples makes it more likely that a language model generates a correct answer. Yet, when a verifier selects among these samples, the probability of returning a correct answer can decrease. Can a better reranker always resolve this discrepancy? We show that, in fast-to-slow cascades, even an oracle reranker at $k=32$ can perform worse than the same cascade at $k=1$. When wrong candidates pass verification alone, they trigger an early exit and block a reliable fallback, creating an error floor that no fixed-gate reranker can repair. We formalize these limits through sharp partial-identification bounds from aggregate $\mathrm{pass}@k$ curves and an exact accuracy ceiling for all fixed-gate rerankers. Because querying one label per task cannot certify whether the best fixed-gate reranker can outperform the same cascade at $k=1$, we introduce First-Hit Maclaurin Audit (FH-Audit). On each audited task, FH-Audit shuffles accepted candidates and reveals gold labels until the first correct hit, yielding finite-sample sign certification without full-batch grading. Across LiveCodeBench, MATH-500, and EvalPlus, FH-Audit reduces expected gold labels by 71-96% and rules out all fixed-gate rerankers on 22/42 zero-price and 38/42 priced configurations (248/336 certified signs with zero errors). When selecting among existing priced policies, zero-label pruning with 80-label calibration improves held-out utility by +5.7 to +81.2 pp.

### How Robust are Diffusion Classifiers to Data Poisoning Attacks?
- arXiv 2612.48958v1 · v1 2026-12-30 17:44 UTC · cs.LG, cs.CR
- Authors: Mohammad Hosseinpour, Mohammad Mahmoody
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.48958
- arXiv comment: 23 pages, 7 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Diffusion classifiers (DCs) classify based on class-conditional reconstruction errors and have demonstrated promising robustness to test-time adversarial attacks. However, their robustness to training-time poisoning has been unexplored beyond specific settings. In this work, we initiate a systematic study of the robustness of DCs to data poisoning. We first evaluate DCs against targeted clean-label, backdoor, and indiscriminate poisoning attacks using accuracy-matched ResNets as a baseline. We find that both targeted clean-label and backdoor attacks are considerably less successful when applied to DCs fine-tuned from clean checkpoints, and indiscriminate poisoning is also less successful in both white-box and black-box (ResNet-to-DC transfer) settings. On the other hand, DCs do not exhibit the same level of resistance to random label flipping, since in this scenario the corrupted labels cannot be eliminated through denoising. Second, we examine why DCs are more robust against poisoning. We find that poisoning causes much smaller shifts in the decision margins of DCs than in ResNets, even though DCs do not have wider clean margins. We also offer evidence that this smaller margin shift cannot be fully explained by stochastic gradient obfuscation. Third, inspired by these findings, we propose DiffPoison, a targeted clean-label attack designed specifically for the DC's reconstruction-based decision mechanism. DiffPoison achieves representation collisions across multiple U-Net layers, at different noise levels. We test DiffPoison across datasets and DC architectures. With 2% poisoned CIFAR-10 training data at $\ell_\infty=16/255$, it flips 28/50 targets, whereas existing targeted clean-label attacks succeed on at most 7/50 targets. Furthermore, on CIFAR-100, at the attack budget of $\ell_\infty=16/255$, it flips 28/50 targets, compared to at most 20/50 for other attacks.

### Reproducing Three Knowledge Tracing Models
- arXiv 2612.48888v1 · v1 2026-12-30 17:10 UTC · cs.LG, cs.CY, cs.IR
- Authors: Haiwei Yu
- Topics: Clicks & measurement · score 3 · found via cs.IR
- Link: https://arxiv.org/abs/2612.48888
- arXiv comment: 10 pages, 2 figures, 13 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Offline AUC is informative only if a model cannot see the answer that it is asked to predict. We rerun three recent knowledge tracing (KT) models from released code, KeenKT, FINER and DenoiseKT, with sparseKT and AT-DKT as anchors from IR venues, and trace three routes by which an answer reaches its own prediction. Network: two paths in KeenKT read the current and later answers. Retrained with both closed, KeenKT loses its lead over AKT on ASSISTments 2015 (9.32 points published, 19.92 in our runs, -0.64 after the repair) and on ASSISTments 2009; the maintainers have since closed both paths. Lookup: FINER's precomputed lookup depends on the current answer. On its bundled data, FINER falls from 8.44 points above DKT to 0.19 below when retrained without this dependence, and its own case table shows the matching pattern on five of six datasets. Sibling rows: on EdNet, scoring every concept row instead of each question once raises AUC by 26.61-28.31 points, mostly because the rows repeat the answer. Directions reproduce more often than scores: 13 of 16 published gains match in direction, and five of eight score checks lie within one point (post hoc), one of them within two seed SDs. No paper states its protocol fully enough for an exact comparison. The three gains that changed sign under our tuning, DenoiseKT's on NIPS34, were published as at most 0.13 points. A prefix audit of untrained networks finds the network paths but not the cached lookup. We give one check per route, for KT and for recommenders with cached features.

### RoboDB: Retrieval-Augmented Robot In-Context Learning from Internet Demonstrations
- arXiv 2612.48582v1 · v1 2026-12-30 14:57 UTC · cs.RO, cs.IR
- Authors: Wenqi Jiang, Qi Wen
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.48582
- Full text: data/fulltext/2612.48582.txt

> Frontier models such as GPT-6 Astra and Claude Opus 5.6 have shown strong robotics capabilities, controlling real robots directly without robot-specific training. While they already perform well on simple tasks, recent work shows that on more complex tasks they benefit from in-context learning with demonstrations of the same task, collected beforehand on the same robot in the same scene. In this paper, we show that robots can instead benefit from experience retrieved from internet-scale robot data, an approach we call Robot RAG. Specifically, we build RoboDB, a database that cleans and indexes robot episodes from more than 11K datasets on Hugging Face. At execution time, a robot-use agent (RUA) queries RoboDB with its task instruction and a photo of its scene, and selects the useful ones among the retrieved episodes, which were recorded on other robots. It then reasons about how this experience carries over to its own scene before it acts. On several real-world tasks with an SO-101 arm, demonstrations retrieved from the internet significantly improve task success, from 47% to 67%, and raise the mean progress score from 70 to 84.

## Other new cs.IR papers, title only (8)
- ATLAS - Actionable Topic Learning At Scale: Distilling LLM Expertise into Actionable Insights — https://arxiv.org/abs/2612.47363
- Reason2Vec: Dense Retrievers Can Teach Themselves with LLM Reasoning — https://arxiv.org/abs/2612.47471
- SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory — https://arxiv.org/abs/2612.47959
- Choosing Pseudonym Scope for Text Deduplication — https://arxiv.org/abs/2612.47996
- Replacing Serial Denoising with Parallel Mixtures for Generative Recommendation — https://arxiv.org/abs/2612.48268
- CMR: Content-Anchored Selective Memory Retrieval for Long-Sequence Recommendation — https://arxiv.org/abs/2612.48366
- Simeron Recall pairs dual-plane retrieval with encrypted and one-bit memory — https://arxiv.org/abs/2612.48768
- Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts — https://arxiv.org/abs/2612.48925

## Already listed on an earlier day, still inside the look-back window (83)
- Don't Summarize, Tether: Breaking Epistemic Decoupling in Long-Horizon Search Agent — https://arxiv.org/abs/2612.44278 (score 18)
- Context-Slot Priors in AI Source Selection for AEO and GEO: Controlled Measurements on One Model — https://arxiv.org/abs/2612.45621 (score 18)
- The Company You Keep: Modeling Product Context for Search Advertising Image Generation — https://arxiv.org/abs/2612.44931 (score 15)
- Decision Models in Web Crawling: A Case Study on Low-Resource Languages — https://arxiv.org/abs/2612.43458 (score 13)
- Zero-Click News: How Evolving Search Interfaces Shape News Seeking — https://arxiv.org/abs/2612.44610 (score 11)
- When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation — https://arxiv.org/abs/2612.44930 (score 11)
- What Makes Robot Motion Hesitant? Producing and Perceiving Hesitancy in Robotic Manipulators — https://arxiv.org/abs/2612.43010 (score 10)
- Will This Answer Survive More Search? Forecasting Evidence Fragility in Generative Search — https://arxiv.org/abs/2612.44877 (score 10)
- What Does a Training Token Buy? Contextual Information Gain Beyond Perplexity Across Open Model Suites — https://arxiv.org/abs/2612.45730 (score 10)
- EmbleMR: Gaze-Gesture Multimodal Interaction with Real-World Objects in Mixed Reality — https://arxiv.org/abs/2612.45946 (score 10)
- Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning — https://arxiv.org/abs/2612.37570 (score 9)
- Explainable Multiclass Classification of Hematological Malignancies with Quantitative Attribution Analysis — https://arxiv.org/abs/2612.46177 (score 9)
- Data Poisoning That Accelerates Hardware Fatigue in Data-Centric Robot Learning — https://arxiv.org/abs/2612.46278 (score 9)
- SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models — https://arxiv.org/abs/2612.46406 (score 9)
- Intrinsic Dimension of text embeddings as a criterion for LLM model benchmarking — https://arxiv.org/abs/2612.46511 (score 9)
- Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict — https://arxiv.org/abs/2612.39754 (score 8)
- VERDICT: Verification-based Diagnosis via Causal Topology for Multi-Agent Failure Attribution — https://arxiv.org/abs/2612.43098 (score 8)
- Same Website, Different Implementations: Rethinking Robustness of Web Agents — https://arxiv.org/abs/2612.43324 (score 8)
- Responsible Consumption as an Information and Communication Problem for Search Engines — https://arxiv.org/abs/2612.43558 (score 8)
- TickCUA: A Real-Time Computer-Use Agent with 0.2M Parameters — https://arxiv.org/abs/2612.44286 (score 8)
- 'Deshi Ad Studio': A Participatory AI Tool for Culturally Grounded Advertisement Making — https://arxiv.org/abs/2612.44419 (score 8)
- Language as an Attack Surface: Defending Multilingual RAG Against Language-Allocation Poisoning — https://arxiv.org/abs/2612.44789 (score 8)
- Preference elicitation without a fixed method: inferring a multi-criteria method and its parameters with a prior-data fitted network — https://arxiv.org/abs/2612.45468 (score 8)
- Deleted Rare Successes: Importance-Ratio Masking and Knowledge Collapse in Agentic RL — https://arxiv.org/abs/2612.45716 (score 8)
- PatentSim: Improving Global Prior-Art Retrieval with Citation-Informed Embeddings — https://arxiv.org/abs/2612.46361 (score 8)
- Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling — https://arxiv.org/abs/2612.46670 (score 8)
- A Comparative Study of Recommendation Algorithms for E-commerce Under Data Sparsity — https://arxiv.org/abs/2612.46741 (score 8)
- EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots — https://arxiv.org/abs/2612.47105 (score 8)
- Do Adversarially Robust Models Produce Better Explanations? An Empirical Study of Spatial Grounding and Explanation Stability — https://arxiv.org/abs/2612.42755 (score 7)
- The Shape of Robustness: Understanding and Mitigating Corpus Poisoning Through Embedding Geometry — https://arxiv.org/abs/2612.42831 (score 7)
- Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models — https://arxiv.org/abs/2612.45073 (score 7)
- For Whom the Skill Tolls: Disability and the Unaided Baseline in Artificial Intelligence Deskilling Research — https://arxiv.org/abs/2612.45664 (score 7)
- Beyond Attack Success Rates: Understanding and Evaluating Cross-Agent Attacks with MASRange — https://arxiv.org/abs/2612.45723 (score 7)
- Domain-Specific Attacks are Necessary for Measuring Agent Robustness — https://arxiv.org/abs/2612.45896 (score 7)
- GRAM: Geometric Relational Action Model for Robotic Manipulation — https://arxiv.org/abs/2612.40603 (score 6)
- CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object — https://arxiv.org/abs/2612.42946 (score 6)
- Who Guards the Guardrail? Stress-Testing Step-Level Agent Monitors against Prompt Injection — https://arxiv.org/abs/2612.43005 (score 6)
- Evaluating the Robustness of MCP Vulnerability Patches Against Tool-Poisoning Attacks — https://arxiv.org/abs/2612.43034 (score 6)
- DexTacMimic: Toward Long-Horizon Dexterous Manipulation via Touch World Modeling — https://arxiv.org/abs/2612.43260 (score 6)
- Auditing Prosodic Faithfulness in Audio-LLM Speech Emotion Explanations — https://arxiv.org/abs/2612.43503 (score 6)
- CalIF: Semantic Steering for Prompt Injection Security with Probabilistic Guarantees — https://arxiv.org/abs/2612.43636 (score 6)
- XMan-VLA: Training and Execution Recipesfor Everyday Humanoid Manipulation — https://arxiv.org/abs/2612.44350 (score 6)
- Forged Proprioception: Measurement-Forgery Prompt Injection in Vision-Language-Action Policies — https://arxiv.org/abs/2612.44514 (score 6)
- ActBridge Agent: Task-Agnostic Code-as-Action for Bimanual Manipulation — https://arxiv.org/abs/2612.44558 (score 6)
- Analysing foreign information manipulation and interference (FIMI) and disinformation with MISP — https://arxiv.org/abs/2612.44631 (score 6)
- TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory — https://arxiv.org/abs/2612.45072 (score 6)
- In-Space Servicer Reinforcement Learning Locomanipulation: Simulation Training and Ground Testing — https://arxiv.org/abs/2612.45080 (score 6)
- Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models — https://arxiv.org/abs/2612.45380 (score 6)
- Why Memorize When You Can Mutate? A Stateless Defense Against Query-Based Black-Box Adversarial Attacks via Learned Model Diversity — https://arxiv.org/abs/2612.45480 (score 6)
- CanaryIPI: Turning Model Susceptibility into a Defense against Visual Indirect Prompt Injection — https://arxiv.org/abs/2612.46006 (score 6)
- Delete-to-Deceive: Weaponizing Prompt Injection Sanitizers in LLM Agents — https://arxiv.org/abs/2612.46389 (score 6)
- When Do LLM Agents Reproduce Human Social Structure? An Identifiability Audit of Generative Social Simulators — https://arxiv.org/abs/2612.46719 (score 6)
- RoboX: Scaffolding End-to-End Training for Robot Manipulation Agents — https://arxiv.org/abs/2612.46910 (score 6)
- SAGE-I: Salience-Aware, Geometry-Free Compression of Multi-Vector Document Indexes — https://arxiv.org/abs/2612.42790 (score 5)
- Auditing RAG and Agent-Memory Evaluations with Measured Error Rates — https://arxiv.org/abs/2612.43880 (score 5)
- Weaving the Web at Scale: A Data Probing Study on Document Relations for Long-Context and Beyond — https://arxiv.org/abs/2612.44256 (score 5)
- TitleBridge: Recovering Missing Documents for Two-Hop Retrieval with Title Mentions — https://arxiv.org/abs/2612.45681 (score 5)
- LIMUNE: Likelihood-Integrated Multi-Scale Neighbour Embedding for Local and Global Structure — https://arxiv.org/abs/2612.45805 (score 5)
- ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation — https://arxiv.org/abs/2612.45895 (score 4)
- Small Vectors, Lost Meaning: Why Embedding Compression Reverses Fine-Grained Decisions that Benchmarks Miss — https://arxiv.org/abs/2612.43014 (score 1)
- Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention — https://arxiv.org/abs/2612.44477 (score 1)
- The Surface-Similarity Bias in Mind and Machine: A Two-Stage Test of Analogical Retrieval in Criminal Intelligence Reports — https://arxiv.org/abs/2612.46721 (score 1)
