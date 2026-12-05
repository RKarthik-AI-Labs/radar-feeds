# Paper candidates — 2026-12-05 (IST)

Generated 2026-12-05 01:11 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 12 new topic matches · 4 other new cs.IR · 127 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (12), highest score first

### A Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services' Compliance with robots.txt
- arXiv 2612.05667v1 · v1 2026-12-03 13:19 UTC · cs.CL
- Authors: David Hartmann, Hadi Asghari, Bettina Berendt, Arman Noroozian
- Topics: Clicks & measurement, Crawl · score 14 · found via cs.CL, search abs:"robots.txt"
- Link: https://arxiv.org/abs/2612.05667
- Full text: data/fulltext/2612.05667.txt

> Generative AI chatbot services increasingly answer user prompts by retrieving and synthesising web content, intensifying tensions over the bots that scour the open web. In the absence of other low-barrier technical solutions, the Robots Exclusion Protocol (robots.txt) remains the primary way for web publishers to grant or deny bots access to their content. This voluntary consent system is in crisis, yet prior evidence is largely observational, and to our knowledge no controlled audit of GenAI chatbot services' compliance exists. Moreover, providers now run separate pipelines for training data collection, search indexing, and prompt-time retrieval, so honouring a consent signal in one pipeline need not carry over to another. We ran a controlled honeypot audit of six chatbot services: we published 24 synthetic researcher profiles, each under one of four consent-signal settings, probed them daily through provider APIs for 120 days, and compared the responses with our server logs. Chatbot services do not all behave alike. Four of six providers largely honour consent signals present at publication, and when a restriction is lifted, several resume retrieval within days. One provider kept returning restricted content regardless. When consent is withdrawn, however, a case prior research has left unexplored, retrieval of already indexed content changes very little. Our server logs explain why: the agents that read the directive are often not the ones that fetch content to answer prompts. Consent can thus be given but not effectively withdrawn. We argue that this asymmetry matters for fairness and AI governance, as it places the burden of consent on content producers, who have the least technical leverage. We contribute a reusable honeypot method for auditing inference-time compliance.

### How soon AI crawlers fetch new pages: a paired comparison with Googlebot
- arXiv 2612.05157v1 · v1 2026-12-03 07:33 UTC · cs.DB, cs.IR, cs.NI
- Authors: Jens E. d'Hondt, Joe Walsh
- Topics: GEO/AEO, Crawl · score 13 · found via cs.IR
- Link: https://arxiv.org/abs/2612.05157
- arXiv comment: 12 pages, 2-column
- Full text: data/fulltext/2612.05157.txt

> A new page on a website, such as a product or an article, can enter an AI system's own index or training corpus only after the system's crawler has fetched it. How AI crawlers find and choose pages is undocumented, and the only published measurement of how soon they fetch new pages covers a single website. In this work, we measure whether and when eight AI crawlers and two search crawlers fetch a site's new pages, using a Kaplan-Meier analysis of the time to first fetch, paired with smartphone Googlebot on the same pages, on 2,677 Prerender customer accounts from February 2025 to September 2026. Within 30 days, the AI search crawlers reach 28 to 47% of the new pages on the median site and the training crawlers 31 to 65%, against 80 to 97% for Googlebot on the same pages, and the user-triggered fetcher ChatGPT-User reaches 22%. Most of what a crawler reaches, it reaches on the first day; by day 180 it adds 12 to 17 points, but the gap to Googlebot remains. The gap is not specific to new pages: each crawler reaches a site's established pages about as often as its new ones, it favors the pages Googlebot fetches most, and its reach does not grow on the same sites over 20 months. A bootstrap and a sign test over accounts find every gap significant. We conclude that AI crawlers fetch a smaller share of each site, chosen by importance, rather than reaching new pages late. Therefore, a page that is not among a site's most-fetched pages may stay out of an AI system's own index for months, while Google has it within days.

### MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures
- arXiv 2612.05121v1 · v1 2026-12-03 07:06 UTC · cs.AI, cs.CL
- Authors: Xiaohan Yu, Liyan Liu, Xiangnan Chen, Tao Xu et al.
- Topics: Query fan-out · score 10 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.05121
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Multimodal deep research agents extend internal knowledge with diverse external information sources. Their effectiveness depends on three core capabilities: visual grounding, cross-modal evidence seeking, and evidence organization and presentation. These capabilities underpin a broad spectrum of tasks, from targeted visual question answering to open-ended research. However, existing systems predominantly focus on task-specific optimization and predefined workflows, limiting their adaptability across tasks and environments. We present MMSearchArt, a unified multimodal deep research agent that develops these generalizable research capabilities to address heterogeneous information needs and satisfy task-specific requirements. To this end, we develop a vision-in-the-loop data synthesis framework that generates both visually objective answering and open-ended research tasks spanning diverse cross-modal reasoning patterns. We synthesize long-horizon tasks through dependency-aware compositional visual reasoning and employ environment-first synthesis to generate research tasks and rubrics from topic-specific workspaces. We further develop an effective post-training recipe integrating trajectory synthesis and quality assessment, mixed-task supervised fine-tuning, and mixed-task reinforcement learning across multiple harnesses. The reinforcement learning stages incorporate both rubrics based pointwise and pairwise reward signals to provide complementary feedback for policy optimization. Extensive evaluation on multimodal question-answering and open-ended research benchmarks demonstrates that MMSearchArt achieves state-of-the-art performance among frontier post-trained models and outperforms closed-source baselines.

### A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement
- arXiv 2612.05702v1 · v1 2026-12-03 13:45 UTC · cs.AI, cs.CL, cs.LG
- Authors: Junjie Wang, Yawen Wang, Mengzhuo Chen, Xiaofei Xie et al.
- Topics: Citation & source selection · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.05702
- arXiv comment: Accepted by TSE 2026
- Journal ref: IEEE Transactions on Software Engineering, vol. 52, no. 11, pp. 3406-3426, 2026
- Full text: data/fulltext/2612.05702.txt

> Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration. Their nondeterministic decisions and complex interactions can obscure the causes of failures in long execution trajectories, complicating diagnosis and repair. This survey reviews trajectory analysis for failure attribution and system enhancement in LLM agents. We examine 55 papers published between early 2025 and April 2026 across software engineering, artificial intelligence, and human-computer interaction. We organize the literature around five dimensions: failure taxonomy, failure attribution, system enhancement and optimization, trajectory monitoring and analysis tools, and datasets and benchmarks. The field has progressed from simple LLM prompting to causal inference, fine-tuned tracer models, and dynamic intervention, but step-level attribution accuracy remains limited and benchmarks still lack diversity. We identify four complementary taxonomic perspectives, four methodological paradigms for attribution, and three families of enhancement strategies. Our assessment of existing benchmarks highlights a shift toward full observability and annotation of unrecoverable failures. We outline how fault localization, program repair, and empirical methods from software engineering can help diagnose failures and improve LLM agents. We maintain a regularly updated collection of papers on LLM agent trajectory analysis at https://github.com/IcyFeather233/Awesome-LLM-Agent-Trajectory-Analysis.

### StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery
- arXiv 2612.06134v1 · v1 2026-12-03 17:36 UTC · cs.AI
- Authors: Jingyang Lu, Jingwei Zhang, Jialin Yu, Ting Liu et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.06134
- Full text: data/fulltext/2612.06134.txt

> Autonomous vulnerability discovery agents powered by large language models (LLMs) hold promise for auditing production codebases, yet enabling them to recursively self-improve (RSI) from their own execution trajectories faces three obstacles: (i) historical benchmark contamination that leaks ground-truth labels or inverts pre/post-fix polarity; (ii) a post-fix specificity collapse, where end-to-end agents achieve high pre-fix recall (74.84%-76.96%) but near-random post-fix specificity (39.22%-43.12%); and (iii) high-variance stochastic optimization, where a 14%-15% per-sample trajectory flip rate causes naive reflective evolution to overfit validation noise or trade recall for specificity. We introduce StageGate-RSI, a framework for evaluating and recursively self-improving such agents. First, we construct two zero-leakage paired benchmarks (PairVuln-Multi, 203 commit pairs; PairVuln-Single, 1,241 commit pairs) via a five-stage automated curation pipeline. Second, we decouple Stage-1 hypothesis generation from Stage-2 agentic verification using Teacher-Forced Hypothesis Cards. Third, we design a seven-slot RSI outer loop featuring four-quadrant contrastive pair reflection and a pre-registered multi-gate statistical defense protocol. Stage-decoupled attribution reveals that 56.9% of end-to-end post-fix false positives on PairVuln-Single stem from Stage-1 post-fix topic shift; pre-fix hypothesis forcing lifts post-fix specificity by 32.36 percentage points to 75.48% and paired accuracy by 14.25 points to 73.23%. Under location-only cards, about 70% of Stage-2 post-fix false alarms pivot to unrelated secondary code smells. Finally, our gated RSI outer loop neutralizes the Winner's Curse and threshold shifts, achieving a confirmed 2.26 percentage point search gain and a 1.83 point held-out validation gain (6.67 points specificity) via section-bounded base rubric evolution.

### HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation
- arXiv 2612.05107v1 · v1 2026-12-03 06:55 UTC · cs.RO, cs.AI
- Authors: Haoyuan Hu
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.05107
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> When a robot agent reviews its execution history, it may find that its existing skills cannot meet a task requirement. It can import established skills from the web to fill the gap. As the library grows, however, several skills may serve the same purpose, leaving the agent to decide which one suits the scene. We introduce HandoffSelect to address this choice. An outer agent retrieves, adapts, and tests external skills when it identifies a capability gap. An inner agent reads descriptions of competing skills from memory and uses an action-conditioned world model to generate video previews of their proposed actions. It compares the states these actions would leave for the next skill. In egg placement, for example, the arm can grasp the egg securely and still strike the holder lid as it moves. The agent can inspect the previews for this risk before selecting a skill. With online world-model selection, HandoffSelect averaged 60.5 points across ten simulated RoboDojo egg-holder layouts. In a separate evaluation, specializing a RoboJEPA-based prediction head for lid contact increased the number of windows with warnings before lid motion from 15/20 to 18/20. Average precision rose from 0.141 to 0.188, while the background false-alarm rate rose from 24.5% to 28.8%.

### Generation of Cryptography Algorithms Using AI Agents
- arXiv 2612.05468v1 · v1 2026-12-03 10:55 UTC · cs.AI, cs.CR
- Authors: Ashish Kundu, Ramana Kompella
- Topics: GEO/AEO, RAG (generic) · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.05468
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Designing a new cryptographic algorithm for a stated security requirement, such as resistance to a cryptanalytically relevant quantum computer (CRQC), is today an expert-driven and slow process. This paper introduces \emph{generative cryptography}: the automatic, or semi-automatic, generation of candidate cryptographic algorithms from a stated goal, the hardness assumptions the goal needs, and the hard mathematical problems that support those assumptions. In the semi-automatic mode, AI models act as a \emph{crypto copilot} that assists a human team. We define the elements of a cryptography artifact and describe a discovery pipeline in which assumptions, problems and algorithms are determined or generated and then validated using agentic frameworks, retrieval-augmented generation, fine-tuned models, automated testing, automated theorem proving, adversarial AI agents and human experts. We describe the generation as nineteen steps, from the interpretation of a request to the packaging and documentation of the algorithm, carried out by three cooperating multi-agent systems for generation, for testing and validation, and for patching. Each generated algorithm is represented according to a model of cryptography artifacts, with goals, assumptions and hard problems as graphs. We describe two methods of generative mathematics for finding hard problems, the second based on a problem graph and a partially ordered lattice of problems. We treat quantum-safe cryptography and AI-safe cryptography as separate requirements that depend on the threat model, and we survey machine-learning-based cryptanalysis from 1991 to November 2026. We discuss hallucination and bias as risks at every step. The paper is conceptual: it presents the idea, its structure and its open issues, and does not report an implementation.

### PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI
- arXiv 2612.05593v1 · v1 2026-12-03 12:39 UTC · cs.AI, cs.CR
- Authors: Max de Leeuw, Cristoffer Leite, Indika Kumara
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.05593
- arXiv comment: This work has been submitted to the Journal of Information Security and Applications (JISA) for review. For associated repository, see https://github.com/imperador/anomaly-detection-agentic-ai
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Agentic Artificial Intelligence (AI) has shifted from text generators to autonomous systems that can run unsupervised; calling external tools to retrieve information and executing tasks to achieve user-defined goals. While bringing unprecedented automation, they also introduce new security risks. Current defence approaches are insufficient against tool poisoning in the agent's planning phase, which derives a tool/task execution plan: Simple filters (e.g., regular expressions) miss context, agent isolation patterns trust metadata during plan creation, and attack detection methods need access to model weights. To improve the detection of tool poisoning attacks, this work introduces the first contextual anomaly detection approach for agentic AI planning by building on the Plan-then-Execute (Plan-and-Act) pattern, which separates task planning from its step-by-step execution. We first operationalise user intent using sentence embeddings and k-NN clustering, allowing the contextualisation of user prompts and execution plans. We then evaluate multiple features to quantify tool-name semantics, tool relevance, coherence, and tool frequency in agentic planning. We create a dataset of tool plans with anomalies by building on existing benchmarks and grafting attacks based on the MITRE ATLAS framework. After testing multiple candidate detectors, our selected approach achieves 91.7% True Positive Rate (TPR) at 5.1% False Positive Rate (FPR) with robust generalisation even to new prompts. This shows its viability for detecting tool poisoning in an Agentic AI environment and introduces an architecture that can serve as a foundation for more secure agentic systems.

### Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems
- arXiv 2612.05071v1 · v1 2026-12-03 06:19 UTC · cs.SE, cs.AI
- Authors: Meriem Mastouri, Emna Ksontini, Amine Barrak
- Topics: Ads · score 4 · found via search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.05071
- arXiv comment: 8 pages. Accepted at the AAAI 2027 Workshop on Agentic Software Engineering (AgenticSE). Replication package: https://doi.org/10.5281/zenodo.24770819
- Full text: data/fulltext/2612.05071.txt

> Large language model (LLM) agents are increasingly shaping software frameworks, benchmarks, and deployment platforms. However, the distinction between workflows and agents remains inconsistent, and little is known about how multi-agent systems are actually implemented, described, and deployed. In this paper, we conduct an empirical study of 443 open-source LangGraph systems that ship deployment artifacts. We examine their source-level architectures, compare implemented architectures with repository claims, and investigate how logical agents map to container deployments. Our findings reveal substantial gaps between claims and implementations. We find that 67.3% of systems are fixed workflows or single-agent applications, while 40.7% of systems making architectural claims overstate their agent multiplicity. Two-thirds of fixed-roster multi-agent systems hide agents beyond the outer graph, and only three systems assign an agent role its own container. Moreover, multi-agent systems are substantially more likely to execute model-generated code, often without isolation. These findings help researchers develop more representative benchmarks and datasets, practitioners assess agent architectures beyond advertised claims, and tool and platform developers design analysis and deployment solutions that better reflect real-world agentic systems.

### PRProducer: Automated Video Creation with a Human-Like Creative Workflow
- arXiv 2612.05608v1 · v1 2026-12-03 12:50 UTC · cs.CV
- Authors: Tingshu Mou, Jiayu Li, Xincheng Shuai, Wei Cheng et al.
- Topics: Ads · score 4 · found via search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.05608
- Full text: data/fulltext/2612.05608.txt

> Video creation is a creative process central to applications such as advertising, marketing, and digital storytelling. However, building an automated system that faithfully translates user intentions into editable video projects remains challenging. Although recent approaches employ video generation models and multimodal large language models to assist video creation, they often simplify professional editing workflows, limiting control over composition and subsequent editing. To address these limitations, we introduce PRProducer, an automated video creation system that follows the creative workflow of professional editors. Through four specialized components, PRProducer collects assets based on user instructions, organizes them into a nested sequence hierarchy, and formulates editing guidance for each asset according to the available content and editing goals. Conditioned on this guidance and the current composition, it predicts and executes tool calls to progressively compose an editable video project. To equip the system with tool-use capabilities, we construct CreativePR, a dataset of 10,504 video projects with annotated operation traces spanning diverse creation tasks and visual styles, enabling the model to learn professional editing procedures. Extensive experiments demonstrate that PRProducer outperforms existing methods across diverse video creation and composition tasks, enabling non-specialists to create high-quality, editable videos.

### Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning
- arXiv 2612.05414v1 · v1 2026-12-03 10:18 UTC · cs.IR, cs.AI, cs.CL
- Authors: Qunhui Zhang
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.05414
- arXiv comment: 14-page IEEE TKDE manuscript (arXiv AutoTeX pagination may differ) with 3 figures, 3 tables, and 1 algorithm; 3-page ancillary supplement at anc/supplement.pdf. Reproducibility artifact v1.1.0: https://github.com/WillCaptain/Ontology-RAG and https://doi.org/10.5281/zenodo.24773623
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Multi-hop retrieval-augmented generation confronts a sharp cost-accuracy dilemma: flat retrieval misses cross-document bridges, OpenIE Graph-RAG invokes tens of thousands of indexing LLM calls, parent-boosted containment trees monopolize single documents, and standard cross-encoders demote unstated second-hop passages. We present Ontology-RAG, a generic retrieval architecture built purely on Entitir's executable OntologyWorld and receiver-typed Outline VirtualSet algebra. With zero offline LLM calls, raw repositories compile into a normalized 12-definition subject-document ontology whose sentence-scoped SubjectMention incidences raise complete gold-chain connectivity to 88.1%, 69.1%, and 88.9% on MuSiQue, 2WikiMultiHopQA, and HotpotQA. Over this single ontology, Ontology-RAG exposes two modes: Light Mode evaluates one fixed VirtualSet expression across every corpus with zero query LLM calls via residual-gated bipartite propagation and lazy edge-sentence provenance in VirtualSet.rerank; Heavy Mode performs multi-round receiver-typed VirtualSet traversal with pre-execution Generic Constraints Projection (GCP) self-type (~this) inference and member-guided repair. Across 3,000 Wikipedia queries, Light Mode reaches 86.48% macro Recall@5 (+12.64 pp EM / +13.98 F1 in same-reader QA) and Heavy Mode reaches 94.81% Recall@5 (74.36 F1, 1,000 queries); on 2,255 MultiHop-RAG news queries, Light Mode transfers zero-shot at 78.45% Hits@4 (leading Inference at 83.33%) while ontology-free Entitir Hybrid+Rerank+Div. leads explicit-clause queries at 80.71%.

### HAFAR: Hallucination-Aware Filtering and Augmentation Refinement for LLM-Augmented Recommender Systems
- arXiv 2612.05834v1 · v1 2026-12-03 14:45 UTC · cs.IR, cs.LG
- Authors: Faisal Baber, Dmitry I. Ignatov, Majid Sohrabi
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.05834
- arXiv comment: 40 pages, 7 figures. Code: https://github.com/BaberFaisal/Hallucination-Aware-Filtering-for-LLM-Augmented-Recommender-Systems
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language models (LLMs) are increasingly used to generate synthetic user profiles that become training edges for recommender systems, yet the preference claims in these profiles are rarely checked against the user's own behaviour. We propose HAFAR (Hallucination-Aware Filtering and Augmentation Refinement), a pre-training filter that audits each LLM-generated claim against the user's own interaction history before any synthetic edge enters the training graph. HAFAR combines a four-category claim taxonomy (Supported, Contradicted, Unverifiable, Label-Unstable) built on an explicit evidence function, a per-user H-score, and a three-gate filter on user reliability, claim support, and cross-seed stability. On MovieLens-1M, naive augmentation raises Average Recommendation Popularity (ARP) by 62.1 units and lowers Long-Tail Coverage (LTC) by 0.025 (p < 0.001 for ARP), while normalised discounted cumulative gain (NDCG@10) rises by 0.009, so an accuracy-only comparison would select the harmful configuration. HAFAR removes 91.3% of the ARP increase, restores LTC to the no-augmentation level, and leaves NDCG@10 not significantly different from it (p = 0.45). On Amazon-Books, naive augmentation raises ARP by 17.7 units and lowers NDCG@10; the filtered condition reduces ARP below the baseline, but it also changes the item-selection rule and the training length, so we do not attribute that gain to filtering alone. In a three-period retraining simulation, the ARP excess of naive augmentation persists in every period on Amazon-Books and is confined to the first period on MovieLens-1M. The filter acts on the training data and needs no change to the recommender, although we evaluate LightGCN only.

## Other new cs.IR papers, title only (4)
- EchoMem: Evaluating Implicit Associations in Long-Term Conversational Assistants — https://arxiv.org/abs/2612.05380
- Bit-Aware Scaling Laws for Memory-Bounded Dense Retrieval — https://arxiv.org/abs/2612.05551
- REMAIN: Remembering Past the Context in Streaming Egocentric Video — https://arxiv.org/abs/2612.05562
- MESH: Towards Efficient and Accurate Multi-Hop Retrieval of Enterprise Information for Confidential AI Systems — https://arxiv.org/abs/2612.05915

## Already listed on an earlier day, still inside the look-back window (127)
- Who Gets Cited? A Game-Theoretic Approach to Generative Engine Optimization — https://arxiv.org/abs/2612.00972 (score 21)
- What Do Evaluations of LLM Defenses Report? An Audit of Papers on Jailbreak and Prompt Injection Defenses — https://arxiv.org/abs/2612.00254 (score 16)
- An Approach to the External Auditing of Query Fan-Out: Derived Queries, Sources, and Observability in Web-Search-Enabled LLM APIs — https://arxiv.org/abs/2612.03698 (score 16)
- Refetch times of AI crawlers: a paired comparison with Googlebot — https://arxiv.org/abs/2612.02670 (score 13)
- MedResearch: A Screening-Guided Agent for Medical Deep Research — https://arxiv.org/abs/2612.01212 (score 11)
- From Vendor-Neutral Request to Paid Backend: Procurement Integrity at the Commitment Boundary of AI Coding Agents — https://arxiv.org/abs/2612.02980 (score 11)
- Copanion: Towards a Trustworthy Autonomous Research Agent — https://arxiv.org/abs/2612.04936 (score 11)
- When Does Query Expansion Help Agent Memory? A Multi-Seed Study of Selective Expansion and Gate Reliability — https://arxiv.org/abs/2611.40323 (score 10)
- StreamDR: Benchmarking Deep Research on Streaming Video — https://arxiv.org/abs/2611.41405 (score 10)
- The Placebo Improvement: Stress-Testing False Claims by Autonomous Research Agents — https://arxiv.org/abs/2612.02507 (score 10)
- MExAS: Measuring Exhaustive Agentic Search — https://arxiv.org/abs/2611.41869 (score 10)
- Can Coding-Agent Leaderboards Tell Whether a Harness Advantage Is Model-Specific? An Audit of Terminal-Bench and SWE-bench — https://arxiv.org/abs/2612.00693 (score 10)
- Benchmarking Small Language Models for Legal Retrieval-Augmented Generation: Structural Validity, Citation Compliance, and Inference Efficiency — https://arxiv.org/abs/2612.01130 (score 10)
- Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents — https://arxiv.org/abs/2612.02456 (score 10)
- DR Tulu 2: Scaling Simulated Environments for Deep Research Agents — https://arxiv.org/abs/2612.02821 (score 10)
- AutoCache: Agentic Search for LLM Prefix Cache Compression — https://arxiv.org/abs/2612.03651 (score 10)
- Scalable Tokenization of Transactional Payment Data for Generative AI Modeling — https://arxiv.org/abs/2612.03736 (score 10)
- Restricted (Over)view: Audit of Google's and Bing's AI Summaries in the Context of Switzerland's "10 Million Initiative" — https://arxiv.org/abs/2612.03748 (score 10)
- Finbot: From Payment Ambiguity to Evidence-Grounded Answers — https://arxiv.org/abs/2611.40576 (score 8)
- Do VLMs Answer Without Looking? Quantifying Language Prior Bias via Shapley Attribution — https://arxiv.org/abs/2611.40609 (score 8)
- Wattribution: Every Joule, Every Layer - Tracing and Predicting the Energy of Language Models — https://arxiv.org/abs/2611.40821 (score 8)
- Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation — https://arxiv.org/abs/2611.41116 (score 8)
- TutorialGUI: Towards Generalizable GUI Agents via Tutorial-Driven Skill Learning — https://arxiv.org/abs/2611.41263 (score 8)
- Flowsh: An Information Flow-Controlled Shell for AI Agents — https://arxiv.org/abs/2611.41839 (score 8)
- Who Drew That Pixel? Fine-Grained Visual Attribution for Image-to-Code Generation and Editing — https://arxiv.org/abs/2612.00307 (score 8)
- What Load-Time Accessibility Checks Miss on Ad-Supported News Sites — https://arxiv.org/abs/2612.00612 (score 8)
- SPAR: Sparse-space Poisoning Attack on Retrieval-Augmented Generation Systems — https://arxiv.org/abs/2612.00859 (score 8)
- HybridSpec-CUA: Accelerating Long-Horizon Computer-Use Agents with Hybrid Interfaces via Irreversibility-Aware Speculation — https://arxiv.org/abs/2612.00870 (score 8)
- RADA: Residual-Aware Dual Adaptation for Online Traffic Allocation in E-Commerce — https://arxiv.org/abs/2612.01571 (score 8)
- AdLoop: An Agentic Feedback Loop for Domain-Specific LLMs Post-Training in Local-Life Service Advertising — https://arxiv.org/abs/2612.01814 (score 8)
- WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents — https://arxiv.org/abs/2612.02298 (score 8)
- Controlled Attribution for Selective Visual Reinspection in Multimodal LLMs — https://arxiv.org/abs/2612.02370 (score 8)
- SparseGUI: Accelerating Long-Horizon GUI Agents with Learned Sparse Attention — https://arxiv.org/abs/2612.02762 (score 8)
- CUAnything: Turning Programmatic Workflows into Computer-Use Environments — https://arxiv.org/abs/2612.02927 (score 8)
- Abductive Real-Crash Elicitation for Egocentric Safe Planning — https://arxiv.org/abs/2612.03231 (score 8)
- RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval — https://arxiv.org/abs/2612.03359 (score 8)
- Grounded Policy Learning for Computer Use Agents — https://arxiv.org/abs/2612.04357 (score 8)
- ANTIDOTE: A Defense Harness for Retrieval Diversification and Evidence Consolidation in Agentic Recommender Systems — https://arxiv.org/abs/2611.40294 (score 7)
- Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support — https://arxiv.org/abs/2611.41691 (score 7)
- Do AI Assistants Fetch Empty Pages More? A Pre-Specified Log Study of ChatGPT-User Fetches, Referred Visits and Index Crawls on a Long-Tail Site — https://arxiv.org/abs/2611.41860 (score 7)
- One Encoder, Many Nuances: Adding On-Device Text Classification Tasks in Closed Form — https://arxiv.org/abs/2612.00445 (score 7)
- Rethinking Active Perception with Passive VLMs — https://arxiv.org/abs/2612.03306 (score 7)
- Prompt Injection as a Systemic Vulnerability in LLM-Based Tools: Threat Models, Empirical Analysis, and Mitigation Strategies — https://arxiv.org/abs/2612.04847 (score 7)
- Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation — https://arxiv.org/abs/2611.40348 (score 6)
- SieveVL: A Sub-Billion Dual-Granularity Evidence Reranker and Localizer for Multimodal Retrieval-Augmented Generation — https://arxiv.org/abs/2611.40413 (score 6)
- RoboMATCH: Monitoring-Augmented Task and Control Hierarchy for Adaptive Multi-Timescale Coordination in Generalist Robot Manipulation — https://arxiv.org/abs/2611.40428 (score 6)
- Toward Robust, Contact-aware, and Autonomous Humanoid Loco-manipulation — https://arxiv.org/abs/2611.40646 (score 6)
- MIKASA-Robo-MMM: Evaluating Memory in Mobile Manipulation — https://arxiv.org/abs/2611.41642 (score 6)
- Source Exclusion and Datamarking in Scientific Claim Verification under Prompt Injection — https://arxiv.org/abs/2612.00409 (score 6)
- When the Question Changes the Grade: A Paired Benchmark and an Empirical Audit of Mathematical Answer Verifiers — https://arxiv.org/abs/2612.00605 (score 6)
- CoIntent: A Mixture of Intent-Skill Experts for Vision-Language Robotic Manipulation — https://arxiv.org/abs/2612.00805 (score 6)
- Now You See It, Now You Don't: Manipulating Perception and Attention in Code Vulnerability Detection LLM Agents — https://arxiv.org/abs/2612.00836 (score 6)
- GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation — https://arxiv.org/abs/2612.01342 (score 6)
- DQ-Flow: Depth-Supervised Query Flow Matching for Humanoid Whole-Body Loco-Manipulation — https://arxiv.org/abs/2612.01427 (score 6)
- Data Poisoning Attacks and Defenses to Local Differential Privacy Protocols: A Survey — https://arxiv.org/abs/2612.02541 (score 6)
- Different Threats Leave Different Traces: Conformal Multi-Expert Detection of Adversarial Attacks on Detection Transformers — https://arxiv.org/abs/2612.01937 (score 6)
- Supervise, Intervene, Improve: Interface Design for Human Oversight of Multiple Autonomous Robot Manipulators — https://arxiv.org/abs/2612.02316 (score 6)
- AETHON: Deterministic Pre-Inference Defense for LLM Prompt Injection — https://arxiv.org/abs/2612.02318 (score 6)
- Teacher Replay: Effective and Verifiable Auditing of Prompt Use in Distilled Language Models — https://arxiv.org/abs/2612.02822 (score 6)
- LLM-Compiled Wiki versus RAG for Classroom Question Answering — https://arxiv.org/abs/2612.02851 (score 6)
- DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation — https://arxiv.org/abs/2612.03165 (score 6)
- MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation — https://arxiv.org/abs/2612.03290 (score 6)
- OmniPreRank: Progressive Computation Reuse for Pre-Ranking as a Step towards Unified Ranking — https://arxiv.org/abs/2611.40289 (score 4)
- Trust Matters: Unbiased Interleaving for Ranker Selection Under User Trust Bias — https://arxiv.org/abs/2611.41307 (score 4)
- Scenario- and Value-Aware Model Scaling for Ad Ranking on Heterogeneous Traffic — https://arxiv.org/abs/2612.00834 (score 4)
- KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory — https://arxiv.org/abs/2612.01942 (score 4)
- GovernRAG: Governance of Retrieval and Response Generation — https://arxiv.org/abs/2612.02208 (score 4)
- VMFSTREAM: An Online Memory for Story Discovery That Adapts to the News Stream at Two Time Scales — https://arxiv.org/abs/2612.02360 (score 4)
- NavOCR: A Dataset Generator for Navigation-Relevant Text Detection in Mobile Robots — https://arxiv.org/abs/2612.03322 (score 4)
- An artist ranking system based on social media mining — https://arxiv.org/abs/2612.03582 (score 4)
- Exploratory Decoding: Navigating Continuous Behavioral Spaces for Diverse Open-Ended LLM Generation — https://arxiv.org/abs/2612.03587 (score 4)
- REAL: A Rubric- and Evidence-driven Agentic Labeling Framework for Search Relevance — https://arxiv.org/abs/2612.03806 (score 4)
- Good Papers: Telling Which Research Papers Are Worth Reading — https://arxiv.org/abs/2612.04552 (score 4)
- Efficient Business-Controllable Autoregressive Re-ranking for Industrial Recommendation — https://arxiv.org/abs/2612.04447 (score 3)
- CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users — https://arxiv.org/abs/2612.04785 (score 3)
- EGBO: Execution-Grounded Blueprint Optimization via Reinforcement Learning for RAG — https://arxiv.org/abs/2612.01200 (score 2)
- Generating Assignments for Domain-Specific Programming Languages with Retrieval-Augmented Generation — https://arxiv.org/abs/2612.02668 (score 2)
- Web-to-Table: A Comparison of RAG Pipelines for Web-based Table Completion — https://arxiv.org/abs/2612.03623 (score 2)
- Adapting Graph Construction with Learned Matrices for Cross-Modal Vector Search — https://arxiv.org/abs/2611.40712 (score 1)
- A Multi-Layer Reference-Free Completeness Framework for Retrieval Tuning in ESG KPI Extraction — https://arxiv.org/abs/2611.41053 (score 1)
- Ledger: Learned Budget Allocation For Approximate Nearest Neighbor Search — https://arxiv.org/abs/2611.41192 (score 1)
- Beyond Global Top-k: Certified Soft Aggregation over Semantic Facets — https://arxiv.org/abs/2612.00507 (score 1)
- Retrieval Fairness vs. Generation Fairness: An Analysis with Fair Ranking Data from NTCIR and TREC — https://arxiv.org/abs/2612.01339 (score 1)
- D-ACR: Dialogue-Aware Context Retrieval for Long-Term Conversational Memory — https://arxiv.org/abs/2612.01976 (score 1)
- Hierarchical Conditional Transition Memory for Generative Recommendation — https://arxiv.org/abs/2612.03251 (score 1)
- Hypergraph Reasoning and Clustering-based Aspect Enhancement for Explainable Recommendation — https://arxiv.org/abs/2612.03416 (score 1)
- ENCORE: Private Retrieval Beyond Vector Similarity — https://arxiv.org/abs/2612.03596 (score 1)
