# Paper candidates — 2026-12-11 (IST)

Generated 2026-12-11 17:03 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 29 new topic matches · 7 other new cs.IR · 113 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (29), highest score first

### SAHM: Semantic Arabic Hybrid Model for Optimized Query Expansion
- arXiv 2612.16540v1 · v1 2026-12-10 11:04 UTC · cs.AI
- Authors: Azza Allahim, Asma Cherif, Abdessamad Imine
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.16540
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> This paper presents SAHM (Semantic Arabic Hybrid Model), a novel framework that addresses these challenges through a multifaceted approach to Arabic semantic query expansion. SAHM seamlessly integrates the richness of English ontological knowledge with available Arabic linguistic resources while implementing mechanisms to mitigate query drift. At SAHM's core is a fine-tuned ARABERT model that identifies and extracts salient terms from original queries, effectively reducing drift potential. We complement this with a specialized machine translation component optimized specifically for cross-lingual information retrieval contexts, ensuring high-fidelity Arabic-English term mapping. SAHM leverages dual expansion pathways: (1) an ontology-based module that transforms Arabic terms into SPARQL queries for DBpedia knowledge extraction, and (2) a linguistic expansion module incorporating both paradigmatic relationships from Arabic WordNet and distributional semantics from Arabic word embeddings. The framework employs Cuckoo Search optimization to select the optimal subset of expansion terms, balancing semantic enrichment with relevance preservation. Comprehensive evaluation through ablation studies demonstrates the significant contribution of each SAHM component. Comparative analysis against multiple large language models (LLMs), Google search results, existing Arabic query expansion techniques, and state-of-the-art English frameworks confirms SAHM's superior performance across diverse metrics.

### MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search
- arXiv 2612.17347v1 · v1 2026-12-10 18:59 UTC · cs.AI, cs.CV, cs.IR
- Authors: Kartik Narayan, Tian Cao, Zhen Yang, Peng Zhou et al.
- Topics: Query fan-out · score 10 · found via cs.AI, cs.IR
- Link: https://arxiv.org/abs/2612.17347
- arXiv comment: Dataset will be released soon
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using images primarily as retrieval cues rather than integral components of reasoning. This setup fails to capture challenges such as cross-image evidence aggregation, visual disambiguation, and reasoning over distributed visual context. To quantify these limitations, we introduce MI-MMSearch, a benchmark of 339 questions spanning 1-image, 2-image, and 3-image settings. Our tasks require joint reasoning over interconnected visual and textual evidence distributed across multiple images and external knowledge sources, preventing reliance on single-image or text-only shortcuts. The evaluations of state-of-the-art multimodal search agents on our benchmark reveals significant performance degradation as image cardinality increases, exposing failures in cross-image grounding, planning, and multimodal tool use. These findings highlight the need for deeper integration of visual evidence in future MLLM-based research agents.

### Understanding Business Values and Challenges to Design an Innovative Agentic AI Solution in FinTech Data Governance
- arXiv 2612.16198v1 · v1 2026-12-10 06:17 UTC · cs.AI, cs.CY, cs.MA
- Authors: Rafsun Sheikh, Shah J Miah
- Topics: GEO/AEO, Citation & source selection · score 9 · found via cs.AI, cs.CY
- Link: https://arxiv.org/abs/2612.16198
- arXiv comment: 35 pages, 7 figures, 5 tables. The artefact (TRIAG), its benchmark evaluation, cost analysis, and practitioner workshop were first reported in Sheikh and Miah (2026) (https://doi.org/10.1016/j.iswa.2026.200653)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> The shift from reactive Generative AI models to autonomous Agentic AI offers a fundamental change in Information Systems practice. This is also adopted in high-stakes Financial Risk Compliance operations that face significant sociotechnical and algorithmic vulnerabilities. Current FinTech workflows and isolated single-agent models struggle to handle the strong emergence and generative novelty in multi-agent ecosystems, leading to a notable attribution gap regarding legal liability and epistemic authority. Using an enhanced Design Science Research approach this study designs a new adaptive tri-agent agentic AI artefact featuring unique complexity-based routing model that stochastically switches internal capabilities between specialized agents, managed by a Multi-Agent Reinforcement Learning. Empirical results from automated evaluations and industry workshops show the artefact achieves a 96% reduction in computational inference costs compared to monolithic models (a result first reported in Sheikh & Miah, 2026). The study also addresses technostress by formalizing a deliberate redesign of the human-AI configuration through agent-specific Key Performance Indicators and Standard Operating Procedures. The artefact is TRIAG (Tri-Reinforced Infused Generative Agents); this paper extends it with complexity-based routing and derives design requirements, principles and features from it.

### Open-Ended Autonomous Model Research for Recommendation Systems
- arXiv 2612.16576v1 · v1 2026-12-10 11:36 UTC · cs.AI, cs.LG
- Authors: Ziqi Chen, Mohamed Hammad
- Topics: Query fan-out, Brand/product recommendation · score 9 · found via cs.AI
- Link: https://arxiv.org/abs/2612.16576
- arXiv comment: Accepted by NeurIPS 2026 Autonomous Machine Learning Research workshop
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> We present RECTHRY (Recommendation Three-tier Hypothesis-driven Research system), an autonomous agent for open-ended model development in recommender systems. Most LLM research agents are driven by scalar search signals that dictate whether search is progressing and what to explore next. Yet recommender-model trials are costly, and a score conflates the underlying idea with its implementation, training configuration, and evaluation noise: a low score can obscure a promising idea, while a high score need not indicate a genuine gain. RECTHRY is instead driven by explicit hypotheses, where trial scores serve as evidence to strengthen or weaken the hypotheses they test. It organizes search into three tiers: hypotheses about performance bottlenecks, ideas describing concrete interventions, and executable candidates pairing implementations with training configurations. To overcome the training-time bottleneck, RECTHRY runs in a batch-wise loop: each round applies explicit modeling operators to propose a coordinated batch of ideas and candidates, evaluates them in parallel, and synthesizes outcomes to update hypotheses. A shared lineage graph records these operator transitions and links trial outcomes across all three tiers, providing structured memory for cross-round reasoning while making the search interpretable and steerable for human researchers to add or revise hypotheses and ideas. Across three public benchmarks (250 trials each), RECTHRY outperforms all LLM-based agents on two sequential retrieval tasks and remains competitive on watch-time prediction. We also applied RECTHRY to a production recommendation model, where it discovered modeling changes that improved performance.

### Fingerprints Run in the Family: Open-World Lineage Attribution of Generative Models
- arXiv 2611.36977 · v1 2026-11-27 00:00 UTC · 
- Authors: Tianle Chen, Yuwen Tan, Wenqi Wang, Lingxiao Li et al.
- Topics: Citation & source selection · score 8 · found via HF daily papers
- Link: https://arxiv.org/abs/2611.36977
- Full text: data/fulltext/2611.36977.txt

> Many new image generators are fine-tuned from a small number of base models. While most image forensics methods focus on whether an image is real or generated, they do not tell us which generator produced it or how it relates to other models. Here we study this problem in an open-world setting: given a set of outputs, can we identify the registered generator or model family that produced them, or detect that they came from an unseen generator? We introduce LineagePrint, which projects frozen forensic features onto a subspace that separates registered generators and averages them into one fingerprint per set. We use outputs processed in the same way as the test set to center the fingerprint and calibrate the threshold for flagging unseen generators. On sets of 8 images, LineagePrint separates 29 unseen models from 12 registered generators with an AUROC of 0.89 across ten processing pipelines. The strongest out-of-distribution baseline reaches 0.82 with the same set averaging and centering. LineagePrint also outperforms the baselines on a second image dataset and on speech across codecs, and the false-alarm rate stays close to the target. Light descendants and weight merges are often attributed to their base model, while heavy style fine-tunes rarely are. Using the distance to a base model's fingerprint, we verify family membership for 25 documented relatives with an AUROC of 0.92. Models with the same architecture can have different fingerprints: Playground v2, trained from scratch on the SDXL architecture, is as far from SDXL as from SD1 and SD2. Changing only the decoder switches the attribution from SD1 to SD2. By contrast, SDXL, FLUX.1, and SD3.5 are still attributed to their original families when they use another family's autoencoder.

### What the DOM Forgets: Provenance, Relevance, and Browser-Agent Security
- arXiv 2612.15715v1 · v1 2026-12-09 19:24 UTC · cs.AI, cs.CR
- Authors: Hyejun Jeong, Peter Snyder, Yan Zhu, Hamed Haddadi et al.
- Topics: Brand/product recommendation, Agents · score 8 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.15715
- Full text: data/fulltext/2612.15715.txt

> Browser agents operate on browsers optimized around human limitations, despite facing very different constraints. Humans need browsers to be fast and highly interactive, and often struggle to make accurate security decisions from the single URL presented in the address bar. As a result, browsers discard enormous amounts of information that is too costly or confusing for human users, including which actors created or edited which elements in the page. The different trade-offs faced by agentic browsers make it practical to track this per-element edit history and use it to make better security and privacy decisions. We propose ProvDOM, an agent-optimized system for improving agentic security in two steps. First, ProvDOM tracks which actors (i.e., script origins) created and edited each element on the page. This is achieved by instrumenting the browser's execution runtime, and so is transparent to the webpage. Second, a task-conditioned relevance scorer identifies which page content the user's task needs, so that irrelevant content can be filtered out before it reaches the agent. We then demonstrate that ProvDOM protects against attacks that current systems fail to defend against. We define a category of attack we call In-Page State Forgery, in which an attacker rewrites task-relevant portions of the page to alter an agent's decision-making, exploiting multi-principal composition against agents fed a representation built for humans. ProvDOM records which actors created or modified each element, hence it can identify when a third-party script directly edits first-party content. Across four attacks on WebArena-Verified shopping tasks, our strongest enforcement policy reduces attack success from 72.7-96.4% without a defense, to at most 10.5%, while keeping benign task success at 79.2% (84.7% undefended).

### RoLGaL: Robust Learning for CVR Prediction via Guardrail-Guided Labeling
- arXiv 2612.15876v1 · v1 2026-12-09 22:47 UTC · cs.LG, cs.IR, stat.ML
- Authors: Xiaoli Gao, Qiuping Xu, Amir Roshankar, Rong Jin
- Topics: Citation & source selection, Ads · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.15876
- arXiv comment: AdKDD workshop at KDD2026
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Modern ads ranking systems update models daily or hourly to track shifting user behavior. However, continual training exposes CVR prediction to heterogeneous and non-stationary label noise from accidental clicks, delayed attribution, and system artifacts. Such noisy updates can overwrite stable user preference patterns, leading to catastrophic forgetting. We introduce RoLGaL (Robust Learning with Guardrail-Guided Labeling), a framework for robust continual CVR training. RoLGaL combines label diffusion, guardrail-guided correction, and a multi-head auxiliary architecture to construct adjusted labels for auxiliary supervision. Rather than replacing the serving target, RoLGaL applies these adjusted labels solely to an auxiliary task, improving representation robustness while preserving primary-head calibration and adding zero inference latency. On the Criteo Attribution dataset, RoLGaL improves AUC by 0.25% and reduces LogLoss by 0.55%. Under simulated label corruption, it achieves 0.31% and 0.34% AUC lifts at 1% and 5% noise, respectively. In large-scale A/B testing at a leading advertising platform, RoLGaL achieves a statistically significant 0.23% lift in a primary revenue-related business metric with zero inference overhead, and has since been deployed across 10+ production CVR models.

### Agentic Skill Attribution via Causal Graph Discovery
- arXiv 2612.15898v1 · v1 2026-12-09 23:28 UTC · cs.AI, stat.ML
- Authors: Yuzhu Mao, Liang Zhao
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.15898
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> As large language model (LLM) agents are deployed in increasingly complex interactive environments, reusable skill documents have emerged as a modular way to store procedural knowledge. These documents can be incorporated into the agent's input context as needed. However, recent benchmarks reveal that even carefully crafted skill documents can contain redundant or harmful chunks that degrade task performance. This motivates the problem of agentic skill attribution, which asks how individual skill chunks influence task success. To address this problem, this paper proposes Skill Attribution via Causal Discovery (SACD), a framework that recovers the skill-behavior-outcome attribution pathway by modeling agent-environment interactions as a heterogeneous graph over task contexts, skill chunks, agent behaviors, and task success. SACD collects both skill-level and behavior-level interventional data to mitigate confounding in observational rollouts, and adapts differentiable causal discovery to jointly learn the underlying causal structure and mechanisms. The learned model supports two attribution settings: post-hoc diagnosis, which identifies beneficial, harmful, or neutral chunks based on the behaviors promoted within executed trajectories, and pre-hoc prediction, which estimates skill-induced behavior and outcome distributions prior to execution. Across multiple benchmarks, SACD's post-hoc diagnosis enables harmful-chunk removal that improves success rates by 20.3% on average, and neutral-chunk pruning that compresses skill text by 31.5% with negligible performance loss. In pre-hoc settings, SACD also consistently outperforms correlation-based and standard causal discovery baselines in behavior and outcome prediction. These results highlight SACD's potential for interpreting, auditing, and improving agent skill documents.

### JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models
- arXiv 2612.16321 · v1 2026-12-10 00:00 UTC · 
- Authors: Sule Bai, Ximan Liu, Shi-Yu Tian, Guoqing Yang et al.
- Topics: Brand/product recommendation · score 8 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.16321
- Full text: data/fulltext/2612.16321.txt

> Multimodal large language models are core infrastructure for online retail, powering visual search, shopping assistance, content moderation, and quality inspection. Real-world e-commerce requires both strong general capabilities for noisy open-world scenes and deep domain expertise for shoppers, merchants, and platforms, yet strict latency and cost constraints make hundred-billion-parameter models impractical at scale. We introduce JoyAI-Retail-VL, a retail multimodal model family balancing domain mastery, general capability, and efficiency: a flagship 27B Dense, an efficient 35B-A3B MoE, and a compact 4B Dense model for low-latency, high-concurrency serving. We build JoyAI-Retail-VL across data, training, and infrastructure. For data, we cover heterogeneous scenarios via a three-level capability-to-task hierarchy, curated and validated proprietary e-commerce data, and realistic noise augmentation. For training, to tackle imbalanced task difficulty and cross-business consolidation conflicts, we design a progressive recipe of domain-adaptive mid-training, iterative supervised fine-tuning, reinforcement learning, and multi-business on-policy distillation to incorporate new capabilities while preserving existing ones. For infrastructure, we boost multimodal training throughput via asynchronous workload decoupling and dynamic sequence packing while adapting to domestic AI accelerators. On our in-house e-commerce benchmark, JoyAI-Retail-VLBench (11 categories, 59 test sets, 13,109 questions), JoyAI-Retail-VL-27B ranks first overall in both thinking and non-thinking modes. All three sizes outperform size-matched open-weight baselines on general benchmarks and downstream e-commerce fine-tuning tasks. JoyAI-Retail-VL is deployed across tens of business units and hundreds of teams, handling billions of requests on its shared serving platform.

### CUPA: Direct Uplift Learning with LLM Counterfactual Profiles for Advertiser Rebate Allocation
- arXiv 2612.16098v1 · v1 2026-12-10 04:31 UTC · cs.AI, cs.LG
- Authors: Ke Chen, Kai Wang, Boning Xu, Yi Mao et al.
- Topics: Ads · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.16098
- arXiv comment: 11 pages, 2 figures, 8 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Online platforms widely use incentives to influence user decisions, making uplift modeling key to identifying individuals whose behavior is most likely to change under an intervention. Existing studies mainly focus on consumer-facing promotions such as coupons, discounts, and cashback. In contrast, we study a less-explored advertiser-side incentive setting, where an advertising platform encourages advertisers to adopt budget-increase recommendations through pop-up reminders and conditional rebates on advertising expenditure. The resulting decision requires identifying advertisers whose adoption is genuinely increased by the incentive, rather than those who would adopt naturally, despite sparse outcomes and absent counterfactual feedback. We propose CUPA, an LLM-augmented uplift learning framework. CUPA introduces a direct post-incentive response-uplift decomposition, which jointly predicts the adoption probability under incentive and the conditional average treatment effect through separate response and uplift heads. This parameterization makes uplift an explicit learning target rather than a noisy difference between independently estimated potential outcomes. To supervise the otherwise unobserved uplift, we use an LLM to reason about each advertiser under incentivized and non-incentivized scenarios and construct paired counterfactual response profiles. We further refine the LLM-induced pairwise preferences using factual residuals from a cross-fitted doubly robust score, producing dense yet behaviorally grounded supervision for the uplift head. We evaluate CUPA on 1,074,601 industrial advertiser-incentive records and further validate it on IHDP, a semi-synthetic benchmark with ground-truth treatment effects. CUPA consistently outperforms baselines on industrial uplift prioritization and achieves the best treatment-effect estimation and ranking among compared methods on IHDP.

### Unknown Sources, Known Ancestors: Benchmarking Hierarchical Open-Set Synthetic Image Source Attribution
- arXiv 2612.16110v1 · v1 2026-12-10 04:44 UTC · cs.CV, cs.AI
- Authors: Meiling Li, Pietro Bongini, Kai Zeng, Zhenxing Qian et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.16110
- arXiv comment: Under Review
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Passive synthetic image source attribution (SIA) seeks to identify the generating source from observable forensic evidence. However, source identity is hierarchical: an unseen generator instance may still belong to a known family and generation paradigm. Existing benchmarks primarily adopt fixed-granularity labels, limiting the evaluation of what remains attributable under source novelty. To address this gap, we introduce HieraSIA-Bench, comprising 1.828 million synthetic images from 183 generator instances across 54 families and 3 generation paradigms. Our hierarchical evaluation protocol distinguishes known instances (Known), unseen instances within known families (U-L3), and unseen families within known paradigms (U-L2). We systematically evaluate classifier-based and reference-based approaches under sample-only source access, assessing valid-ancestor identification, unknown-source rejection, full-path correctness, and cross-level prediction consistency. Experiments reveal that strong known-source identification does not guarantee reliable ancestor recovery: a classifier achieving 97.14\% family-level accuracy on Known queries attains only 39.98\% on U-L3. At a 95\% known-validation acceptance target, its full-path correctness reaches only 7.81\% on U-L3 and 11.22\% on U-L2. Moreover, independently inferred reference-based predictions can be hierarchically inconsistent even when derived from shared evidence. These findings demonstrate that hierarchical attribution reliability cannot be adequately characterized by isolated identification and rejection metrics. The HieraSIA-Bench dataset is available \href{https://huggingface.co/datasets/Meilinger00/HieraSIA-Bench}{here}.

### State-Grouped Task Memory and Repeated Reads in LLM Agents for Batch Verification
- arXiv 2612.16239v1 · v1 2026-12-10 07:00 UTC · cs.AI, cs.CL
- Authors: Zehua Zhang, Han Zhang, Shiyuan Wang, Weilun Liu et al.
- Topics: Ads · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.16239
- arXiv comment: 13 pages, 4 figures. Reproducibility code and data are included as ancillary files. Han Zhang, Shiyuan Wang, Weilun Liu, Yifan Yang, and Lanyu Li contributed equally and share second authorship
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> When a language-model agent clears recent tool history, it may reread candidate pages it already scanned. We compare checklists with entries in ID order and state counts to checklists with the same facts under state headings. In 96 Claude Haiku 5.5 continuations on 12 synthetic invoice and ticket batches, we scripted shared scan prefixes and cleared history after two or four pages. Grouping reduced mean exact rereads of cleared pages over the next 20 tool calls from 10.21 to 4.73 per run (paired difference -5.48, descriptive 95% interval [-6.85,-4.06]). Almost all of the difference came after the first call. By call 160, 43/48 grouped and 30/48 count-augmented runs had finished cleanly. Most additional completions came from invoice batches.

### Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter
- arXiv 2612.16433v1 · v1 2026-12-10 09:37 UTC · cs.AI, cs.CL, cs.CV
- Authors: Jiaxuan Luo, Xiangxi Shi, Yingxin Jia, Wenqi Zheng et al.
- Topics: Agents · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.16433
- arXiv comment: 40 pages, 7 figures, 32 tables
- Full text: data/fulltext/2612.16433.txt

> Public graphical user interface (GUI) agent benchmarks almost never test pixel memory, remembering how a visual item looked once off screen, so scores cannot tell when costly screenshots beat text. A task tests pixel memory only when a visual item cannot be reopened and no text recorded at the time suffices. Auditing 5,152 tasks across 14 benchmarks, we find that every visual item outside MemU-Bench can be reopened; even within MemU-Bench, none of its five unrecoverable visual tasks keeps a pixel advantage over frontier task-blind captions. Still, a published screenshot memory (DualMem) beats captions on AndroTMem. We show this gain reflects trajectory context rather than item pixels, with annotated earlier screens adding nothing over nearby steps. By contrast, on our paired suite of unrecoverable visual items, drawn or photographed, screenshots far outscore optical character recognition (OCR) and unrelated screens, and DualMem's retrieved screenshots overtake captions on visual items. Task-blind captions fail on subtle differences unless frontier models list measurable attributes, and once the source screen shows 12 products, even detailed frontier captions costing more tokens than the screenshot trail it by about 20 points for frontier and open readers alike. The lead over OCR holds for live agents in an Android emulator. Testing pixel memory requires unrecoverable visual items on realistically dense screens, revealed as relevant only off screen, with OCR, attribute-listing caption, and neighbour controls.

### One Model, Two Query Worlds: Unifying Keyword and Natural-Language Query Understanding at NetEase Cloud Music
- arXiv 2612.16518v1 · v1 2026-12-10 10:43 UTC · cs.IR
- Authors: Huiyun Liu, Zhongtian Hua, Cuirong Sun, Hanrui Wang et al.
- Topics: Query fan-out, Clicks & measurement · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.16518
- Full text: data/fulltext/2612.16518.txt

> NetEase Cloud Music serves short keyword queries via a BERT-based Main Search pipeline with limited rewriting, and natural-language requests via MusicMind using high-latency external LLMs weak on long-tail music entities. Unifying both faces three challenges: (1) asymmetric signals, as Main Search lacks expansion labels while MusicMind has sparse query-level consumption logs; (2) cross-source disparities in volume, difficulty, and annotation noise; and (3) misalignment between semantic plausibility and retrieval utility, where end-to-end RL risks degrading core parsing. We introduce OneModel, a self-hosted 4B generative model unifying core query parsing (intent, structured constraints, core keywords) and multi-path semantic expansion in one schema. It bridges both interfaces via verified broad-query expansion synthesis and gated consumption-prior retrieval, and injects catalog knowledge through music-domain continual pretraining (CPT) with a probe-guided curriculum that prioritizes hard examples while downweighting suspected noise. Finally, field-isolated Group Relative Policy Optimization (GRPO) restricts policy updates to expansion tokens while penalizing core-parsing drift, optimizing expansions with live retrieval and post-search consumption feedback. Offline, CPT and curriculum fine-tuning lift Main Search intent accuracy from 87.63% to 93.20% and MusicMind entity F1 by 2.30% relative; field-isolated GRPO raises expansion consumption coverage from 13.68% to 19.65% while keeping Main Search core parsing stable. Online, OneModel boosts Main Search CTR by 0.32% overall (+3.30% on broad queries) within a ~ 200ms latency budget, and raises MusicMind Effective Consumption Rate by 19.18% relative (28.37% to 33.81%) while cutting latency from 1--2s to ~ 500ms.

### Let the Weak Judge: Annotation-Free Process Rewards for Multimodal E-commerce Relevance
- arXiv 2612.16666v1 · v1 2026-12-10 12:41 UTC · cs.AI, cs.IR, cs.LG
- Authors: Hongjie Zheng, Jiahao Chao, Zhiqiang Liu, Yan Shao et al.
- Topics: Brand/product recommendation · score 8 · found via cs.AI, cs.IR
- Link: https://arxiv.org/abs/2612.16666
- arXiv comment: 19 pages, 7 figures, 11 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Outcome-only reinforcement learning can improve final-label accuracy without making discriminative multimodal reasoning evidence-grounded. In tasks with a small label space, GRPO can exploit lexical shortcuts and fabricate forced associations: rhetorically plausible links that reach a target label without a supporting cross-modal evidence chain. Process reward models (PRMs) address this problem in principle, but usually require costly step-level annotations and can mis-score policy traces outside their training distribution. We propose WISE-GRPO, an annotation-free process reward based on evidence recoverability. At each intermediate step, we mask the policy's upfront answer and ask an independent weak-model committee to continue from the reasoning prefix. The prefix is rewarded only when the evidence it contains lets the committee recover the ground-truth label. An answer-first policy and a think-first evaluator prevent answer leakage, while progressive weights emphasize the integrative decisions near the end of the task template. Across four e-commerce benchmarks and two multimodal backbones, WISE-GRPO achieves the best accuracy among the evaluated methods in all eight settings, improving over outcome-only GRPO by +1.5 to +4.8 accuracy points. Analyses show that the reward tracks evidence rather than surface form and reduces forced-association behavior, without step-level human annotation.

### EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents
- arXiv 2612.16826v1 · v1 2026-12-10 14:25 UTC · cs.AI, cs.CL
- Authors: Nicholas Kluge Corrêa, Anna Höpfner, Aniket Sen
- Topics: Agents · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.16826
- Full text: data/fulltext/2612.16826.txt

> Benchmarks for tool-using agents should measure task performance, not fact recall, lenient grading, or luck with a working search engine. We introduce EvidenceQuest, a benchmark of 120 Brazilian Portuguese web-agent tasks built around four requirements: capability isolation, evaluation verifiability, grader reliability, and environmental reproducibility. Tasks are woven from chains of evidence in long-lived public sources and filtered with closed-book probes; numeric answers are scored by a typed, deterministic grader without an LLM judge (99.0% agreement with human review on 300 audited answers); and a frozen snapshot serves all tools offline, so runs replay exactly. Across 26 models, scores range from 0% to 99.2%, while thirteen models without tools solve only 2.7% of attempts. Local and live scores correlate at r=0.99, yet live search endpoints can substantially affect performance (degraded in five of ten live runs, costing one model up to 15 points), making live results less reliable and reproducible. Reasoning yields mixed results: in eleven of thirteen model pairs, its larger generation budget degrades accuracy. We release the tasks, harness, snapshot, and all traces for community use and further development.

### SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery
- arXiv 2612.16278v1 · v1 2026-12-10 07:42 UTC · cs.RO, cs.AI, cs.CV
- Authors: Boxiang Wang, Huizhi Chen, Zhiquan Wang, Zhaolin Yuan et al.
- Topics: Citation & source selection, Manipulation · score 7 · found via cs.AI
- Link: https://arxiv.org/abs/2612.16278
- arXiv comment: 10 pages, 5 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Recent advances in vision-language-action (VLA) models have demonstrated strong generalization in robotic manipulation, yet long-horizon execution remains vulnerable to perception and control disturbances. Existing monitors detect anomalies but lack physical attribution, while rollback recovery can discard valid progress. Moreover, failure annotations remain costly despite the availability of successful demonstrations. To address these challenges, we propose a runtime diagnosis-to-recovery framework, that leverages successful executions as both priors for learning execution consistency and references for corrective recovery. We construct pseudo-inconsistent samples from successful trajectories to learn joint execution consistency, while independently modeling factor-wise marginal deviations. At runtime, joint consistency scoring detects execution anomalies, while calibrated marginal evidence identifies the affected physical factors. The resulting diagnosis guides recovery target selection from successful execution experience, enabling targeted local corrections while preserving valid task progress. Extensive experiments on LIBERO-10, SimplerEnv, and real-world manipulation tasks demonstrate that SAVER achieves 92.70\% ROC-AUC on LIBERO-10, outperforming the strongest reported baseline by 12.50 percentage points, and 84.13\% factor-level attribution accuracy, while improving end-to-end task success from 85.46\% to 92.24\% without retraining the underlying VLA policy.

### Current Data and Evaluation Practice Fail to Show Whether Content-Based Detection of LLM-Era Bots Works
- arXiv 2612.16595v1 · v1 2026-12-10 11:53 UTC · cs.AI, cs.SI
- Authors: Nan Li, Bo Kang, Tijl De Bie
- Topics: Crawl, Manipulation · score 7 · found via cs.AI, cs.SI
- Link: https://arxiv.org/abs/2612.16595
- Full text: data/fulltext/2612.16595.txt

> LLM-generated content is increasingly common on social media, rising concern over large-scale manipulation through advanced bots. AI-detectors are remarkably effective at detecting LLM-generated texts, and thus hold promise for detecting such social media bots. However, the length of social media posts is often well below the threshold above which AI-detectors are reliable. For this reason, social media bot detectors also exploit other modalities, such as network connectivity, profile information, and measures of coordination between suspected accounts. Although the use of such other modalities is important, we argue it is important to assess how much the text modality by itself can contribute to LLM-era bot detection, as a function of the number of posts available. Understanding this is important to enable the design of bot detection systems that maximally exploit post texts, and that are robust against current or future campaigns that better evade detection through other modalities. Unfortunately, we find that the currently available benchmark datasets and evaluation practices are insufficient for assessing how effective LLM-era bot detectors are at exploiting post texts. We put forward four criteria any useful benchmark dataset must satisfy, and find that none of the existing ones satisfy all four. Furthermore, we suggest five design choices that must be made in an evaluation pipeline. To enable robust interpretation of the evaluation result, these must be reported, but that is rarely done in practice. We conclude our paper with concrete improvements in evaluation practices of text-based LLM-era bot detectors.

### Sink-Scoped Control and Recovery for LLM Agents under Indirect Prompt Injection
- arXiv 2612.15592v1 · v1 2026-12-07 05:32 UTC · cs.AI, cs.CR
- Authors: Geonwoo Kim, Taehyeon Yun, Dongho Kim, Yuji Lim et al.
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.15592
- arXiv comment: 8 pages, 2 figures. Accepted for publication at the 42nd ACM/SIGAPP Symposium on Applied Computing (SAC 2027)
- Full text: data/fulltext/2612.15592.txt

> Indirect prompt injection can redirect tool-using LLM agents toward unintended execution targets. Blocking unsafe actions may prevent misuse but also disrupt legitimate tasks, while trusted targets need not be task-correct. We present sink-scoped provenance-aware minting, a runtime that checks authority-bearing tool arguments and recovers rejected values through trusted-reference resolution or candidate-based state matching, without an external judge LLM. We evaluate the approach using ScopeBench, a controlled benchmark with simulated tools that separates fixed-action replay (SinkPoison) from live recovery under varying trusted-source conditions (RecoveryBoundary). Across five planners in SinkPoison, minting with recovery achieves 100.0% clean and attacked utility with 0.0% unsafe execution under supplied trusted mappings, whereas blocking-only policies eliminate task completion. In the three-planner live comparison, resolver access enables complete attacked utility, while state matching can select wrong but trusted targets despite zero malicious-target execution. In the evaluated no-source condition, execution is withheld at a clean-utility cost. These findings highlight the need to evaluate recovery through both task completion and target correctness.

### MobileRUA: An Agent Framework for Household Mobile Manipulation
- arXiv 2612.14377 · v1 2026-12-09 00:00 UTC · 
- Authors: Zetian Song, Yijin Wang, Qize Yu, Yue Chen et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.14377
- Full text: data/fulltext/2612.14377.txt

> Household mobile manipulation alternates between cross-room search and bimanual manipulation. Driving this loop with one multimodal large language model (M-LLM) faces three obstacles: constrained workspaces obscure reachability in egocentric views, slow inference precludes high-frequency control, and local views lose room context. We present MobileRUA, a generalist robot-use agent (RUA) framework coupling spatial prompts, offline language priors, and two-tier primitives. MobileRUA projects single-arm reachability masks onto the head view for stance and arm choice, builds a truncated signed distance field (TSDF) map online via simultaneous localization and mapping (SLAM), and pairs goal-level and motion-level primitives to reduce queries while preserving low-level control. Without per-task training or routing, MobileRUA (GPT-6.2-sol) achieves a 0.5485 Q-score and 42.00% success rate on 100 BEHAVIOR-1K tasks, exceeding RoboHarness V2 (0.4572, 26.00%), and reaches a 70.5 five-dimension average on 37 RobotAgentBench tasks, surpassing Codex / Astra 6.2 (62.3).

### LabFixer: A Policy-Agnostic Execution Framework for Reliable Embodied Manipulation in Biomedical Laboratories
- arXiv 2612.16223v1 · v1 2026-12-10 06:45 UTC · cs.RO, cs.AI
- Authors: Zhaohui Du, Huanbo Jin, Jiaming Gu, Quan Lu et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.16223
- arXiv comment: 13 pages,6 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Embodied AI aims to translate perception and task understanding into physical actions, yet biomedical laboratories pose particular challenges: transparent containers, reflective surfaces, and complex instruments complicate visual grounding and precise interaction. Consequently, even capable manipulation policies may fail to achieve intended physical outcomes when small localization or alignment errors cause missed grasps, misplaced objects, or unintended contact. To address this challenge, we introduce LabFixer, a training-free, policy-agnostic execution framework that grounds, monitors, and corrects physical actions generated by existing manipulation policies. Given task instructions and scene observations, vision-language models identify manipulation targets and construct verifiable RGB-D locators. A calibrated spatial offset then maps visual landmarks to actual manipulation points. During execution, a Monitor detects deviations at task-critical action boundaries. When necessary, a bounded Corrector temporarily takes control to realign the end effector, while a Completer verifies the resulting physical state before handing control back to the original policy. This design enables different manipulation policies to share a common execution mechanism without fine-tuning the base policies or training additional recovery strategies. Across 17 tasks on two scientific laboratory simulation platforms, Pipette and LabUtopia, LabFixer improves the average success rates of five manipulation policies by 29.43 and 15.11 percentage points, respectively. The median computation times of its RGB-D locator and Corrector are 4.74 ms and 2.34 ms, respectively. These results demonstrate the value of an independent physical execution layer for improving the reliability of embodied manipulation.

### Informing the Base Policy with Manipulator State for Coordinated Quadrupedal Loco-Manipulation
- arXiv 2612.16279v1 · v1 2026-12-10 07:42 UTC · cs.RO, cs.AI
- Authors: Siyuan Li, Qinqin Xiao, Zhiyong Lu, Xingyu Dai et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.16279
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Loco-manipulation policy learning for quadrupedal manipulators is an important yet challenging problem that requires whole-body coordination. A common learning-based paradigm is hierarchical: a base policy is trained for locomotion and paired with an arm controller, on top of which a higher-level policy generates base and manipulator commands. Such a base policy tracks only its own motion command and has limited awareness of the manipulator state, which limits whole-body coordination. We propose to inform the base policy with the manipulator state from two complementary perspectives: (i) a compact five-dimensional arm-to-base message, comprising the remaining end-effector displacement, its magnitude, and the arm's manipulability, which tells the base what the arm still needs to do and how well it can do it; and (ii) a graded manipulability reward, defined relative to a fixed reference, which penalizes low-capability arm configurations and gives the base an incentive to act on this information. In command-tracking experiments, the informed base policy yields better whole-body coordination than existing methods, with substantially more accurate end-effector tracking and improved base command tracking. On the dynamic object grasping benchmark, replacing only the base policy of the state-of-the-art method DQ-Net with the informed one raises the grasp success rate of the vision-based policy by 17.68%, averaged over four difficulty levels. Ablation studies confirm that the two components are complementary, and real-world experiments validate the effectiveness of our method.

### Kinematic Modeling of Bio-Inspired Hybrid Gough-Stewart Manipulator via Deep-Learning Methods
- arXiv 2612.16574v1 · v1 2026-12-10 11:34 UTC · cs.RO, cs.AI
- Authors: Mohammad Montazeri, Parsa Namazian, Mehdi Tale Masouleh, Mohammadreza Nayeri et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.16574
- arXiv comment: 8 pages, 12 figures. Presented at the 13th RSI International Conference on Robotics and Mechatronics (ICRoM 2025), Tehran, Iran, December 16-18, 2025
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Kinematics in the scope of robotics refers to the study of motion without reference to the causes of motion, focusing on the governing relationship between joint-space parameters and the task-space parameters. The main purpose of this paper is to solve the kinematics of a serial chain of bio-inspired Gough-Stewart parallel robots, which have the potential capability of modeling natural actuators such as the human leg. In this study, a novel neural network model is introduced that can be used as an alternative to existing modeling approaches by implementing an innovative network architecture. To achieve this, a dataset is generated within the hypothetical workspace of the Gough-Stewart Manipulator (GSM) using the simple independent inverse kinematics equations at first. By feeding this dataset into the network, the model is trained to obtain the pose of the workpiece of a unit Gough-Stewart manipulator according to the given lengths of its six actuators and the geometry of its two plates. Then, by concatenating this model for an arbitrary number of Stewart segments, the forward kinematics solution of any Serially-Connected Gough-Stewart Platform (SCGP) is achieved. Finally, the results obtained from direct kinematics model are validated through several case studies and compared with prior models in the literature. By discussing the applications of the serial-parallel Gough-Stewart mechanism in biomechanics and natural actuator modeling, it is concluded that the proposed model is suitable for both medical and industrial use.

### REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation
- arXiv 2612.16579v1 · v1 2026-12-10 11:38 UTC · cs.RO, cs.AI, cs.CV, cs.LG
- Authors: Wolin Liang, Yirui Yuan, Chenxu Zhang, Zhoutou Liu et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.16579
- arXiv comment: 10 pages, 5 figures. Supplementary material included as ancillary file
- Full text: data/fulltext/2612.16579.txt

> A dexterous hand can change how it holds a tool after picking it up, and tool use often requires it: a claw hammer picked for striking must be rotated in the hand before it can pry, closed scissors must be opened before cutting, and a pencil held eraser-end forward must be flipped before writing. Task-oriented grasping chooses a grasp once, before the pick; in-hand reorientation is given its goal. Neither judges whether the grasp already in the hand fits the instructed use. We study task-conditioned in-hand regrasping: given the use and the current grasp, judge whether the grasp affords the use, and if not, change it in hand. We present REUSE (REgrasping for USE) and a simulated benchmark with three tools. A vision-language model (VLM), fine-tuned on grasp states labeled by simulator predicates, makes the judgment from a third-person and a wrist view; reinforcement-learning teachers, chained backward from the final use, pick, regrasp, and use the tools; and the regrasp is distilled into a vision-language-action (VLA) policy. We test the step by the use that follows it. From grasps that a teacher delivers, using the tool directly succeeds from 50.2% of the hammer and 46.7% of the pencil starts, and always regrasping from 50.0% and 44.3%; judging first raises this to 99.7% and 89.7%, within 1.3 points of an oracle decision. The hammer is always delivered in the strike grasp, so the instruction alone decides; the pencil grasp must be read from the images, and without the wrist view the pencil falls to 42.8%. When the VLA takes the step by itself, the use succeeds from 97.0% and 75.9%. For scissors, whose regrasp is harmless when it is not needed, always opening the jaw is best (98.9% against 94.3% without the step). A general-purpose multimodal model answers 28.9% of the planner's test questions, the planner 77.1%.

### MEDA: Medical-Oriented Activation Editing for Hallucination Mitigation in Medical Large Vision-Language Model
- arXiv 2612.16740v1 · v1 2026-12-10 13:18 UTC · cs.CV, cs.AI
- Authors: Tianbo Wang, Yuqing Ma, Lingyan Meng, Zhange Zhang et al.
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.16740
- Full text: data/fulltext/2612.16740.txt

> Despite notable advances in automated medical image interpretation, Medical Large Vision-Language Models (Med-LVLMs) continue to suffer from severe hallucinations, posing critical safety risks in clinical deployment. Editing LVLM activations has shown promise for mitigating hallucination with minimal cost. However, due to the requirements of medical domain expertise, existing methods struggle to capture imaging manifestations and diagnostic principles that are critical for clinical interpretation, thereby limiting their effectiveness. To address these limitations, we propose the first MEDical-oriented Activation Editing (MEDA) method by integrating Query-decisive Manifestation Steering (QMS) and Principle-driven Diagnosis Induction (PDI) to promote Med-LVLM's expertise elicitation. Specifically, QMS retrieves positive query-decisive imaging manifestations as trusted guidance for activation steering, while PDI constructs positive principle-embedded diagnostic prompts to induce expert-like clinical reasoning. Extensive experiments across multiple modalities demonstrate that MEDA efficiently improves the response factuality for both VQA and report generation tasks, achieving up to 10.6\% improvement on IU-Xray, while exhibiting generalization and few-shot robustness for practical application.

### When Can One Medical Term Stand for Another?Sense and Substitution in a Language Model Audit of WHO-MeSH Pairs
- arXiv 2612.17121v1 · v1 2026-12-10 17:09 UTC · cs.AI, cs.CL
- Authors: Ruiqi Liu, Yanlan Kang, William Cheng-Chung Chu
- Topics: Clicks & measurement · score 6 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.17121
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Whether one medical term can stand for another depends on the reading a passage supports. We formalize substitution on a specified reading, distinguish ontological collapse (conflating referents) from qualification erasure (dropping source conditions), and show how one exact link expands reachability in a terminology graph. We audit seven language-model checkpoints on links between the World Health Organization's traditional Chinese medicine terminology and Medical Subject Headings (MeSH). Of 117 held-out pairs across 41 concept families, 18 carry labels agreed on by two authors and 99 retain rule-derived labels. Exact name or alias matching recovers all 41 reference-positive pairs in the cross-lingual protocol and 40 in English, with no reference-negative matches in either. Yet rankings remain sensitive to wording. With source input and backend fixed, switching only the candidate sentence frame from Chinese to English raises Mistral-7B-Instruct's ROC AUC from 51.7% to 70.1%, while a linear readout of the shared pre-candidate states remains at 82.5%. At development-fitted Youden cutoffs in the original protocol, false acceptance exceeds false rejection at all seven checkpoints, with four point-wise 95% family-bootstrap intervals for the difference excluding zero. Even a stricter cutoff for Qwen2.5B-Qwen14B Base admits a substitution that narrows allergic rhinitis to its seasonal subtype. Editors should record the intended sense and the passage that licenses each substitution.

### MatScout: Evidence-Grounded Materials Property Extraction from Scientific Literature
- arXiv 2612.16907v1 · v1 2026-12-10 15:15 UTC · cs.IR, cs.AI, cs.CL
- Authors: Ehsan Qader, Mikhail Lazarev, Denis Derkach
- Topics: Query fan-out · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.16907
- arXiv comment: 12 pages, 3 figures, 2 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> We present MatScout, an evidence-grounded framework for retrieving and extracting quantitative materials properties from scientific literature. MatScout separates evidence acquisition, schema-guided extraction, aggregation, validation, and targeted repair, enabling retrieval and extraction performance to be evaluated independently. We evaluate property extraction on 22 manually curated bulk and two-dimensional materials using 14-property schemas, and separately evaluate Search Agent ranking on a manually judged literature-retrieval benchmark using X2DB-selected materials. The retrieval benchmark comprises 12 material-property queries and 120 judged candidate documents, achieving Hit@1 of 0.917, Hit@5 of 1.000, MRR of 0.958, and nDCG@10 of 0.915. A repair ablation increases property coverage from 50.0% to 61.9%. In the full extraction benchmark, Manual + Repair achieves 88.3% coverage and 56.8% numerical accuracy, compared with 67.2% and 49.8% for GPT-5.6. Method-specific computational-reference comparisons further show that numerical agreement depends on scientific context. Overall, the results show that strong retrieval and increased schema completeness do not necessarily guarantee numerically reliable extraction, motivating separate evaluation of retrieval, extraction, and repair.

### A Four-Layer Neurosymbolic Hyperontology Architecture for Local Retrieval-Augmented Generation: Integrating Syntactic n-Grams, Soft Cosine Similarity, Meaning-Text Lexical Functions, and Arithmetic Congruence Indexing
- arXiv 2612.16054v1 · v1 2026-12-10 03:47 UTC · cs.CL, cs.AI, cs.IR
- Authors: Christian Efraín Maldonado-Sifuentes, Olga Kolesnikova, Grigori Sidorov, Alexander Gelbukh et al.
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.16054
- arXiv comment: 12 pages, 3 figures, 2 tables. Code and reproducible Colab notebooks (v0.5.0): https://github.com/christianemaldonadomti/auto-hyperontology
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieval-Augmented Generation (RAG) with local language models faces a structural trade-off: flat lexical chunking preserves surface wording on single-document lookup but loses n-ary clinical co-occurrence and cross-study synthesis, whereas pairwise knowledge graphs fragment multi-argument mechanisms and conflate opposite polarities. We present a Four-Layer Neurosymbolic Hyperontology Architecture (auto-hyperontology v0.5.0) governed by a formal Orthogonality Invariant partitioning four symbolic representational tiers (not neural network layers): (i) Layer 1, dependency-based syntactic n-grams (sn-grams) serialized via bifurcated bracket-and-comma metalanguage and scored with a Positive Semi-Definite (PSD) Soft Cosine Measure; (ii) Layer 2, canonicalization via 65 Simple Standard Meaning-Text Theory (MTT) Lexical Functions (LFs) with bilingual support-verb promotion, polarity tagging, and symbolic-domain bypass; (iii) Layer 3, attributed n-ary hyperedges with polarity-preserving canonical merging; and (iv) Layer 4, lossless Chinese Remainder Theorem (CRT) congruence keys over coprime moduli (997, 97, 31, 13), prime-jump traversal, normalized scoring R_lambda, and token-budgeted attribute pruning. We evaluate on PubMedQA across two teacher compilers (qwen38flash and medgemma2:26b) and run a five-system ablation across standard PubMedQA, multi-hop synthesis, and adversarial refusal using independent model families (Teacher: medgemma2:26b, Student: intuyt:macro, Blind Judge: qwen3:30b-a3b). On standard PubMedQA, the full four-layer model achieves ~94% Faithfulness, ~96% Correctness, and 100% Decision Accuracy, outperforming BM25 (~82%/82%/83%) and v0.4.0 (~76%/77%/100%) while collapsing 95% bootstrap CIs from +/-25% to +/-3%, reaching 91.7% multi-hop correctness (+10.0 pts over BM25) and Pareto-dominating v0.4.0 and the cosine-only (S=I) ablation at ~96% composite quality.

### Can Coding Agents Build Search Engines?
- arXiv 2612.16984v1 · v1 2026-12-10 15:59 UTC · cs.AI, cs.CL, cs.IR
- Authors: Jianlyu Chen, Bingyu Yan, Haoran Jin, Niklas Muennighoff et al.
- Topics: RAG (generic) · score 1 · found via HF daily papers, cs.IR
- Link: https://arxiv.org/abs/2612.16984
- arXiv comment: 43 pages, 7 figures, 14 tables
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Can coding agents autonomously build effective and efficient search engines in real-world scenarios? To systematically investigate this question, we introduce Search-Engine Bench, the first benchmark for evaluating coding agents' capabilities in search engine development and optimization. Search-Engine Bench comprises 47 realistic tasks spanning the modern search stack, including building and optimizing search pipelines, training backbone models, and developing retrieval-augmented generation systems. Each task separates interactive development on public validation data from isolated evaluation on private held-out queries. We further evaluate representative proprietary and open-weight LLMs paired with widely used coding-agent harnesses. Our experimental results show that, although coding agents can produce executable solutions on most runs, substantial limitations remain in adapting to task-specific requirements, balancing search quality against latency and resource constraints, effectively leveraging validation feedback, and generalizing to unseen queries. These findings highlight key directions for advancing coding agents in autonomous search engine development. We publicly release the complete benchmark data and evaluation toolkit to facilitate future research, and welcome community contributions to continuously expand the benchmark.

## Other new cs.IR papers, title only (7)
- GitHubAD: A Full-History Test Collection for Tracing Vulnerabilities to Their Fixing Commits — https://arxiv.org/abs/2612.16034
- How to Train Your Recommender: Ensuring Long-term Fairness — https://arxiv.org/abs/2612.16045
- EpiParamAgent: Automating Systematic Reviews of Epidemiological Parameters — https://arxiv.org/abs/2612.16120
- Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance — https://arxiv.org/abs/2612.16177
- What Gets Lost in a Handoff? Query Awareness and Information Reuse Across Questions — https://arxiv.org/abs/2612.16320
- Fill in the Blanks: Efficient Cloze-Based User Profiling for Personalized Recommendation — https://arxiv.org/abs/2612.16498
- Beyond Asset Recurrence: Transition-Specific Evaluation for Signed Next-Basket Recommendation — https://arxiv.org/abs/2612.16568

## Already listed on an earlier day, still inside the look-back window (113)
- Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement — https://arxiv.org/abs/2612.15230 (score 18)
- HER-Bench: Can Agents Build and Evolve a Research Agent Harness? — https://arxiv.org/abs/2612.09903 (score 14)
- MaxSail: Navigating the Sea of Web Information with Agentic Search — https://arxiv.org/abs/2612.12367 (score 14)
- Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis — https://arxiv.org/abs/2612.15408 (score 14)
- AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents — https://arxiv.org/abs/2612.10395 (score 13)
- Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution — https://arxiv.org/abs/2612.12383 (score 12)
- GRAM-RR: Generative Rationale Alignment for Multi-Intent Retrieval and Ranking in E-commerce Search — https://arxiv.org/abs/2612.12974 (score 12)
- Truthful in Price, Grounded in Words: Proof-Carrying Context Auctions for LLM Advertising — https://arxiv.org/abs/2612.12337 (score 11)
- ResearchWorld: Evaluating and Improving AI Research Agents — https://arxiv.org/abs/2612.09905 (score 10)
- SciNA-Bloom: Science-guided AI model for cyanobacterial bloom prediction and quantitative analysis for bloom development and toxicity — https://arxiv.org/abs/2612.11059 (score 10)
- A Rank-Level Attribution Analysis for Log-Prob-Based Hallucination Detection — https://arxiv.org/abs/2612.12950 (score 10)
- Agentic Search for Deployment-Specific Configuration of Promptable Detectors — https://arxiv.org/abs/2612.13066 (score 10)
- Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents? — https://arxiv.org/abs/2612.14010 (score 10)
- ParetoPush: Expanding the Accuracy-Efficiency Frontier of Search Agents Beyond Their Natural Rollouts — https://arxiv.org/abs/2612.14034 (score 10)
- Skill Discovery as a New Mode of Transcendence in AI models — https://arxiv.org/abs/2612.14182 (score 10)
- Scaling Trajectory Evolution for Long-Horizon Search Agents — https://arxiv.org/abs/2612.14636 (score 10)
- Atlas-Patent: Developing a High-Fidelity Search Agent for Patent Practice — https://arxiv.org/abs/2612.15137 (score 10)
- WebLinker: State-Transition Graph Guided Trajectory Synthesis for Autonomous Web Agents — https://arxiv.org/abs/2612.13085 (score 9)
- Shared roots, national divides: Mapping the commercial data supply network for large language models — https://arxiv.org/abs/2612.15301 (score 9)
- Image Quality, Not Disclosure Labels, Shapes the Credibility of Artificial Intelligence-Generated Health Advertisements: Evidence From Webcam Eye Tracking — https://arxiv.org/abs/2612.10063 (score 8)
- Relaxing the Equal-Weight Assumption: A Citation Intent-Framework for Novelty Measurement of Academic Papers — https://arxiv.org/abs/2612.10968 (score 8)
- Is There a "17" for Brands? Category-Specific Brand Associations in Real Consumer AI Prompts — https://arxiv.org/abs/2612.11509 (score 8)
- When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift — https://arxiv.org/abs/2612.11614 (score 8)
- Action Decision Models for Computer Use — https://arxiv.org/abs/2612.11711 (score 8)
- When to Look Again: Learning Observation Boundaries for Efficient Computer-Use Agents — https://arxiv.org/abs/2612.12163 (score 8)
- Beyond Correctness: Learning from Evolving Analyses for Multi-Agent Failure Attribution — https://arxiv.org/abs/2612.12514 (score 8)
- Poisoning Multimodal RAG Through Visual Content Alone: Attacks, Analysis, and Defenses — https://arxiv.org/abs/2612.12639 (score 8)
- MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic — https://arxiv.org/abs/2612.12917 (score 8)
- A Text-Attentive GCN for Scholarly Paper Recommendation on the AMiner Citation Network — https://arxiv.org/abs/2612.13931 (score 8)
- Critical Success Factors in Generative AI Implementation in Education: A Multi-Vendor Case Study Analysis — https://arxiv.org/abs/2612.14118 (score 8)
- A2SI: Designing Agent-to-Software Interfaces — https://arxiv.org/abs/2612.14773 (score 8)
- SG-GRPO: Spatially Guided Group-Relative Policy Optimization for GUI Agents — https://arxiv.org/abs/2612.14921 (score 8)
- Whose Efficiency Counts? Human References and Time Criteria in Comparing Computer-Use Agents — https://arxiv.org/abs/2612.14957 (score 8)
- What You Type Is What Leaks: Privacy in Federated Training of GUI Agents — https://arxiv.org/abs/2612.15112 (score 8)
- Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity — https://arxiv.org/abs/2612.15336 (score 8)
- DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation — https://arxiv.org/abs/2612.15364 (score 8)
- Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning — https://arxiv.org/abs/2612.10638 (score 7)
- Errors Cascade but Answers Survive: Self-Exciting Error Dynamics in Mathematical Chain-of-Thought Reasoning — https://arxiv.org/abs/2612.11852 (score 7)
- Application Papers in the Age of AI: Towards Greater Impact in the Domain Sciences — https://arxiv.org/abs/2612.12247 (score 7)
- Toward Trustworthy Risk Detection: Evaluating Prompting Strategies for Compact Vision-Language Models — https://arxiv.org/abs/2612.14206 (score 7)
- BadCarrier: Exploiting GraphRAG Retrieval Interfaces for Prompt Injection — https://arxiv.org/abs/2612.14246 (score 7)
- Static Benchmarks Are Not Enough: The Need for Dynamic, Adversarial Evaluation of PHI-Handling Medical Agents — https://arxiv.org/abs/2612.15167 (score 7)
- DexFIT: Force Informed Transfer for Dexterous Manipulation using Kinematically Isomorphic Tactile Glove — https://arxiv.org/abs/2612.10136 (score 6)
- Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation — https://arxiv.org/abs/2612.10228 (score 6)
- RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation — https://arxiv.org/abs/2612.10470 (score 6)
- MuR2: Mutually Guided Retrieval and Reasoning in GraphRAG for Knowledge Graph Question Answering — https://arxiv.org/abs/2612.10481 (score 6)
- What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version) — https://arxiv.org/abs/2612.10582 (score 6)
- OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination — https://arxiv.org/abs/2612.10940 (score 6)
- Obfuscation as the Next Stage of Prompt Injections — https://arxiv.org/abs/2612.11588 (score 6)
- Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining — https://arxiv.org/abs/2612.11626 (score 6)
- RoboCommons: Open, Evolving Evaluation for Generalist Robot Policies — https://arxiv.org/abs/2612.12064 (score 6)
- Layered Role Authorization for LLM-Enabled Smart-Home Assistants: Execution-Time Enforcement Against Prompt Injection — https://arxiv.org/abs/2612.12274 (score 6)
- Inferential Theory of Learning as a Framework for Test-Time Computation in Foundation Models — https://arxiv.org/abs/2612.12325 (score 6)
- SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents — https://arxiv.org/abs/2612.12436 (score 6)
- Beyond single positives: An empirical audit of solution-set adaptation for code retrieval — https://arxiv.org/abs/2612.12460 (score 6)
- MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory — https://arxiv.org/abs/2612.12621 (score 6)
- Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation — https://arxiv.org/abs/2612.12633 (score 6)
- NeuroLens: An Evidence-Grounded, Self-Updating Retrieval-Augmented Generation Workbench for Parkinson's Disease Literature — https://arxiv.org/abs/2612.12791 (score 6)
- Explainable Hallucination Detection for Critical Token Identification Based on Log-probs — https://arxiv.org/abs/2612.12952 (score 6)
- GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling — https://arxiv.org/abs/2612.13192 (score 6)
- One Bad Apple Spoils the Bunch: Tracing and Repairing Stealthily Poisoned Memory in LLM Agents — https://arxiv.org/abs/2612.13381 (score 6)
- Adversarial Anti-Forensics Against ML-Enabled NSFW Detection in Digital Forensic Triage: Poisoning and Evasion Attacks on IPED — https://arxiv.org/abs/2612.13806 (score 6)
- Same Checkpoint, Different Verdict: An Audit of How Forgetting Is Evaluated — https://arxiv.org/abs/2612.14433 (score 6)
- Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation — https://arxiv.org/abs/2612.14495 (score 6)
- Beyond Hallucinated References: A Benchmark of RAG and Agentic Approaches for Claim Verification — https://arxiv.org/abs/2612.14537 (score 6)
- Automated Arabic Employment Contract Compliance Review under the Saudi Labor Law: The AraEmpCont Dataset and a Comparison of Fine-Tuning, RAG, and Hybrid LLM Approaches — https://arxiv.org/abs/2612.14920 (score 6)
- Diffo: Differential Auditing of Formalizations of Code — https://arxiv.org/abs/2612.15219 (score 6)
- DoZero: Tiny Portuguese Embedding Models Trained from Scratch — https://arxiv.org/abs/2612.13444 (score 5)
- One Character at a Time: Frustratingly Simple and Cost-Efficient Black-Box Model Equality Testing — https://arxiv.org/abs/2612.11470 (score 4)
- When Early Offline Evaluation Rejects Better Conversion Models — https://arxiv.org/abs/2612.13650 (score 4)
- Learning-Free Attribute Hypergraphs for Relational Retrieval — https://arxiv.org/abs/2612.15128 (score 4)
- Credit Without Context: Rethinking Execution Accuracy in Retrieval-Augmented Text-to-SQL — https://arxiv.org/abs/2612.11688 (score 2)
- Biolab at TREC 2026 RAG Track: Evidence Preparation and Generator Choice After Retrieval — https://arxiv.org/abs/2612.12984 (score 2)
- ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization — https://arxiv.org/abs/2612.14550 (score 2)
- GRIPS: Evidence-grounded RAG for Sustainable Public Procurement — https://arxiv.org/abs/2612.14742 (score 2)
- Influence Is Not Support: Detect Disagreement, Verify Support in Retrieval-Gated Medical QA — https://arxiv.org/abs/2612.12552 (score 1)
- Noesis: Enterprise Knowledge Retrieval Without Confabulation -- Conversations, Cross-Domain Synthesis, and Numerical Reasoning at Any Model Scale — https://arxiv.org/abs/2612.13449 (score 1)
- SpreadRAG: Evidence Spread as a Difficulty Axis for Multi-Evidence Retrieval — https://arxiv.org/abs/2612.14861 (score 1)
