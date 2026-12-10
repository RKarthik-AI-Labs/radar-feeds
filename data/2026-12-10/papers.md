# Paper candidates — 2026-12-10 (IST)

Generated 2026-12-10 14:49 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 30 new topic matches · 11 other new cs.IR · 98 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (30), highest score first

### Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement
- arXiv 2612.15230v1 · v1 2026-12-09 16:17 UTC · cs.AI
- Authors: Xikai Liu, Chunyang Li, Yingxin Li, Kaiyu Jiang et al.
- Topics: Citation & source selection, Query fan-out, Agents · score 18 · found via cs.AI
- Link: https://arxiv.org/abs/2612.15230
- arXiv comment: 16 pages
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> A search agent's open-web capabilities depend not only on model weights but also on its harness, motivating test-time Harness Recursive Self-Improvement (Harness RSI). However, applying existing methods to open-web search presents challenges in verification, attribution, and editing: silent retrieval failures and noisy judge scores undermine verification, coupled layers without a causal ordering complicate failure attribution, and long, noisy execution trajectories make edit effects difficult to predict. We introduce SearchEvo, comprising two components: (1) a seven-layer decomposition that separates three Locked Evaluation Layers (sandbox, zero-cache gateway, and judge) from four causally ordered Evolvable Execution Layers (retrieval tools, evidence memory, loop control, and research planning); and (2) an evolution loop restricted to practice tasks that performs bottom-up diagnosis from judge-independent execution signals, applies ledger-guided single-layer edits, and filters candidates via a three-state acceptance gate. We evaluate SearchEvo on DRACO, ResearchRubrics, BrowseComp, and WideSearch using frozen DeepSeek-V4.1-Flash-1017, Qwen3.8-27B, and Qwen3.5-9B backbones. SearchEvo outperforms six external harnesses across model scales, improving DRACO scores by up to 10.1 points over the strongest external baseline, reducing tool calls by a factor of up to 6.9, and lowering end-to-end cost by up to 57%. Under uncapped evolution, DeepSeek-V4.1-Flash-1017 reaches 82.4 on ResearchRubrics and 88.3% accuracy on the full BrowseComp benchmark. These gains also generalize to unseen tasks. Harnesses evolved solely on the DRACO practice set transfer unchanged to ResearchRubrics, yielding zero-shot gains of up to 15.9 points.

### Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis
- arXiv 2612.15408v1 · v1 2026-12-09 18:14 UTC · cs.CR, cs.ET
- Authors: Adalynn Martinez, Usman Rauf, Fadi Mohsen
- Topics: Ads, Manipulation · score 14 · found via cs.CR
- Link: https://arxiv.org/abs/2612.15408
- Full text: data/fulltext/2612.15408.txt

> Bluetooth Low Energy (BLE) advertising enables billions of phones, wearable, and Internet of Things (IoT) devices to send out announcements without pairing, yet nothing in these advertisements is authenticated. Low-cost tools such as the Flipper Zero have turned this feature into a practical attack surface. Forged advertisements can flood the advertising channels and trigger unsolicited pairing pop-ups on nearby phones and laptops, consuming bandwidth for real advertisements and battery resources. Detecting such attacks requires data that preserve the advertising layer stats during/after capture, whereas the most public BLE datasets record only signal strength, aggregated statistics, or application-layer stats. This article first explains how BLE advertising works and how attackers can use the advertising feature to launch spam attacks. Second, it compares six public BLE datasets and highlights the gaps that need to be addressed. Third, it presents an open dataset of more than 5.7 million raw advertisement packets captured using a heterogeneous testbed under benign conditions and under spam attacks at various (20 \, ms and 100 \, ms intervals) settings. Finally, it discusses the lessons learned throughout the process and open challenges for advertising-layer intrusion detection; among them, a (100 \, ms) spammer adds no more traffic than a single laptop's beacons, yet betrays itself through address churn and payloads that no genuine device would send.

### Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?
- arXiv 2612.14010v1 · v1 2026-12-08 21:45 UTC · cs.AI, cs.CL, cs.IR
- Authors: Yi Lu, Jinglan Yang, Yuyi Ao
- Topics: Query fan-out · score 10 · found via cs.AI, cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.14010
- arXiv comment: 19 pages, 3 figures, 4 tables. Equal contribution by all authors
- Full text: data/fulltext/2612.14010.txt

> Recent advances in automatic harness optimization have enabled agents to improve not only their task-solving harnesses but also the mechanisms that improve them. However, whether autonomous evolution can achieve Recursive Harness Improvement (RHI), where each generation becomes a better harness improver than its predecessor, remains unclear. We investigate this question in web search agents. We develop an autonomous creator-executor co-evolution framework in which both roles share a fixed base model, and introduce a generation-wise evaluation protocol that measures each creator's harness-improving capability under identical conditions. Experiments across three web search benchmarks and three base models show that evolved creators can surpass the initial creator, but their gains fluctuate across generations rather than accumulating, a difference that first-versus-last comparisons overlook. Co-evolution yields executors that retrieve evidence more precisely than fixed-creator optimization, yet whether continued creator evolution helps is task-dependent, and executor gains do not accelerate. Trajectory analysis further shows that effective creators build compact, measurement-centred harnesses but attribute edits only within individual rounds. These findings suggest that autonomous evolution of web search agents remains far from reliably achieving RHI.

### ParetoPush: Expanding the Accuracy-Efficiency Frontier of Search Agents Beyond Their Natural Rollouts
- arXiv 2612.14034v1 · v1 2026-12-08 22:11 UTC · cs.AI
- Authors: Ruiying Peng, Jun Li, Baoquan Fan, Yutao Xie et al.
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.14034
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Search agents must balance answer accuracy against the cost of tool calls. Existing methods optimize this trade-off over the policy's natural rollouts, treating the frontier of sampled endpoints as the best the policy can reach, and judge each search step only by its correctness or necessity. We instead track how answer reliability changes as tool calls accumulate along a single path, and find that confidence in the gold answer often peaks at an intermediate stop and then declines. Many natural endpoints are thus dominated by an earlier, cheaper, and more reliable stop on the same path, so the policy's true frontier lies within its paths rather than at their endpoints. Building on this finding, we propose ParetoPush. Its reliability--efficiency rewards use gold-answer confidence to penalize only the calls made after the most reliable stop on each path. Prior work that forces answers on prefixes turns them into rollout-level rewards or a separate stopping controller, neither of which tells the policy where to stop. ParetoPush instead introduces a joint gradient update that distills these earlier stops into the policy at the token level while GRPO reinforces its best natural rollouts. On four multi-hop QA benchmarks, ParetoPush improves accuracy while substantially reducing tool calls, and achieves the highest Pareto hypervolume on every benchmark.

### Skill Discovery as a New Mode of Transcendence in AI models
- arXiv 2612.14182v1 · v1 2026-12-09 02:11 UTC · cs.LG, cs.AI
- Authors: Nazim Abdeerhmane Aouni
- Topics: GEO/AEO · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.14182
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Understanding when artificial intelligence systems use skills beyond those demonstrated by their training sources is an important research question. Prior work on transcendence has studied gains from denoising, selection, generalization, and composition, while leaving skill discovery as an open question. We formalize skill discovery relative to a closure of expert behaviors and introduce a controllable framework based on sorting trajectories, where expert algorithms and their compositions can be checked explicitly. Using this framework, we examine circumstances under which a model uses a genuinely new skill through imitation alone, temperature sampling, and external reward feedback at test time. Discovery occurs occasionally, including under imitation and sampling on short arrays. With test-time reward feedback, the model sometimes selects a valid novel solution that outperforms those in the experts' closure.

### Scaling Trajectory Evolution for Long-Horizon Search Agents
- arXiv 2612.14636v1 · v1 2026-12-09 09:27 UTC · cs.CL
- Authors: Jiajie Jin, Shihong Yi, Zhuohui Sheng, Binze Hu et al.
- Topics: Query fan-out · score 10 · found via cs.CL
- Link: https://arxiv.org/abs/2612.14636
- arXiv comment: 22 pages
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Large language models increasingly act as long-horizon search agents that gather evidence and coordinate tool use over many interaction turns. Training these agents relies on high-quality interaction trajectories, commonly synthesized through rejection sampling fine-tuning (RFT). Standard RFT generates and filters complete rollouts independently, repeatedly acquiring overlapping information without reusing intermediate progress to explore alternative decisions. We propose Graph-based Rejection Sampling Fine-Tuning (G-RFT), a framework that uses cross-trajectory experience to guide selective continuation. G-RFT extracts facts from tool observations and aligns semantically equivalent information in a cross-trajectory information graph while preserving each trajectory's complete interaction history. It then uses advantage-weighted action entropy to prioritize continuation points where subsequent actions differ in both semantics and observed returns. These returns account for answer correctness and the acquisition of relevant information beyond the retained prefix. From each selected point, G-RFT retains the parent prefix, generates a new suffix, and updates the graph to guide further exploration. Even trajectories with incorrect final answers contribute evidence for later selection. Synthesis uses a frozen generator without access to token probabilities, and filtered demonstrations are used for supervised fine-tuning. Across five search benchmarks, G-RFT raises average scores over RFT from 25.38 to 27.42 on Qwen3-8B and from 36.06 to 38.65 on Qwen3-14B, also outperforming RFT+ with LLM-based trajectory selection. At comparable synthesis cost, G-RFT produces approximately 1.9 times as many correct new trajectories as independent sampling. Further scaling analyses show continued gains in downstream performance and trajectory quality as the synthesis budget increases.

### Atlas-Patent: Developing a High-Fidelity Search Agent for Patent Practice
- arXiv 2612.15137v1 · v1 2026-12-09 15:21 UTC · cs.AI, cs.CL, cs.HC, cs.IR
- Authors: Inhyuk Cho, Ji Yong Cho, Sungik Choi, Jaeyeon Kihm et al.
- Topics: Query fan-out · score 10 · found via cs.AI, cs.CL, cs.HC, cs.IR
- Link: https://arxiv.org/abs/2612.15137
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> We introduce Atlas-Patent, a high-fidelity agentic search system that we developed and deployed to support complex, constraint-driven searches in patent practice. Here, fidelity goes beyond conventional retrieval precision: it refers to faithful adherence to user-specified constraints, judgments grounded in the original source text, and verifiable supporting evidence. In this report, we trace the development journey from a 12-week patent attorney study to domain-specific technical tailoring, controlled evaluation, and real-world validation through a closed beta. We demonstrate how expert-identified requirements informed system design and how technical performance was evaluated against established baselines. Finally, we examine the agent's practical utility through real-world use and feedback from patent practitioners.

### Shared roots, national divides: Mapping the commercial data supply network for large language models
- arXiv 2612.15301v1 · v1 2026-12-09 16:58 UTC · cs.AI, cs.CY
- Authors: Haolang Zhao, Yunbo Long, Alexandra Brintrup
- Topics: Citation & source selection, Query fan-out · score 9 · found via cs.AI, cs.CY
- Link: https://arxiv.org/abs/2612.15301
- Full text: data/fulltext/2612.15301.txt

> The structure of data supply chains for large language model (LLM) developers has not been analysed, limiting our understanding of critical dependencies in LLM supply chains. We reconstructed the commercial supply network from multiple public sources to assess risks from shared dependence and trace cross-border sourcing patterns. In our framework, research agents actively traced supply ties from both developers and suppliers, guided by an initial ontology of entities and relationships derived from a systematic scoping review of 341 works. We then applied ontology-based extraction, hierarchical attribution, entity resolution and independent source verification to the retrieved evidence, identifying 1,950 typed supply relationships among 1,386 nodes. These transactions yielded the first network-wide map of the main flows of data, annotation labour and models. Network analysis showed that leading developers, including OpenAI, Google and Anthropic, shared direct data and labour suppliers more extensively than expected given the number of trading partners on each side. Faulty inputs at a shared supplier could thus affect several LLMs, and contamination could spread downstream via model reuse. Community detection without geographic labels revealed clusters along national lines, the two largest centred on US and Chinese firms. Domestic labour and in-house or equity-linked sourcing were more common in mainland China, while US developers relied more on independent suppliers and overseas labour. Among the main communities, direct ties between US and Chinese firms were sparse. US firms mainly provided model access to Chinese buyers, while Chinese firms mainly supplied data or annotation to US buyers. The network not only offers a system-wide view of commercial data supply, its shared risks and geopolitical structure but also gives regulators a tool to set priorities and choose oversight methods.

### Invisible in Space, Visible in Time: Motion Vision CAPTCHA against GUI Agents
- arXiv 2609.27461 · v1 2026-12-08 00:00 UTC · 
- Authors: Zeyu Zhang, Dingyi Rong, Zijian Chen, Zicheng Zhang et al.
- Topics: Agents · score 8 · found via HF daily papers
- Link: https://arxiv.org/abs/2609.27461
- Full text: data/fulltext/2609.27461.txt

> Most existing visual CAPTCHAs remain spatially solvable: the required information is exposed by static appearance, local structure, and interface state. This assumption is weakened by advances in multimodal large language models (MLLMs) and Graphical User Interface (GUI) agents, which exhibit strong visual perception, reasoning, and browser interaction capabilities. We propose Motion Vision CAPTCHA (MVCAP), a hierarchical motion-based CAPTCHA framework in which target semantics are instantiated as motion-defined foreground structures and become recoverable only through temporal segregation from a dynamically evolving background. Built on this shared principle, MVCAP is instantiated in three perceptually progressive levels: coherent motion, structural motion, and biological motion. To evaluate this framework, we introduce MVCAP-Bench, a browser-based benchmark with 600 live CAPTCHA instances, together with a matched foreground-only control benchmark, MVCAP-Bench-FG. We evaluate humans, Browser Use agents, native computer use agents, and a supplementary offline VQA setting derived from the same instances. Results reveal a substantial human--agent gap: on the full MVCAP-Bench, human accuracy reaches 99.6%, whereas the best GUI agent achieves only 16.8%, close to the six-way chance level. The foreground-only control further shows that the key difficulty comes from dynamic background camouflage rather than answer format or browser interaction alone. These findings identify a measurable human--agent perception gap and position MVCAP-Bench as a benchmark for studying motion-defined perception in current agents. The benchmark and generation code are available at https://github.com/zeyu1998/MVCAP.

### A Text-Attentive GCN for Scholarly Paper Recommendation on the AMiner Citation Network
- arXiv 2612.13931v1 · v1 2026-12-08 20:11 UTC · cs.IR
- Authors: Naman Chawla, Rachna Jain
- Topics: Citation & source selection · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.13931
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Researchers struggle to find relevant papers in a fast-growing literature. Text and relational signals are common inputs to paper recommenders, and we describe a pipeline that combines both. Papers form a graph whose edges come from shared authors and citations, and each paper carries term frequencyinverse document frequency (TF-IDF) features of its abstract together with bibliographic metadata. A graph convolutional network (GCN) encodes the graph, a text attention branch re-weights abstract terms, and the two outputs are fused into a paper embedding. Because the corpus has no relevance judgements, the model is trained to predict cluster-derived pseudo-labels, and recommendations are ranked by cosine similarity between embeddings. On a random subset of the AMiner citation network, the model reaches 92.2% validation accuracy on the pseudo-label task. If a candidate is relevant if it is in the same cluster as the query, the rankings have a mean reciprocal rank (MRR) of 0.902, normalised discounted cumulative gain (NDCG) of 0.927 and an AUCROC of 0.882. These results indicate that the fused embedding preserves the topical structure of the corpus and facilitates accurate label-free retrieval.

### Critical Success Factors in Generative AI Implementation in Education: A Multi-Vendor Case Study Analysis
- arXiv 2612.14118v1 · v1 2026-12-09 00:26 UTC · cs.CY, cs.ET
- Authors: Anagi Gamachchi, Ruwan Nagahawatta, Chandima Wickramatunga, Chintha Kaluarachchi et al.
- Topics: Brand/product recommendation · score 8 · found via cs.CY
- Link: https://arxiv.org/abs/2612.14118
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Generative artificial intelligence (GenAI) is being implemented rapidly across education, yet the conditions supporting successful, responsible, and sustainable implementation remain fragmented. This study examines critical success factors (CSFs) in 78 educational GenAI implementation cases published by OpenAI, Anthropic, Microsoft, and Google Cloud. Using hybrid deductive-inductive qualitative coding, we evaluated 18 literature-derived CSFs and identified additional education-specific conditions. Impact Evaluation, User-Centric Design, and Customisation were the most frequently evidenced established factors. Three candidate education-specific CSFs were identified: Pedagogical Alignment, Change Management and AI Readiness, and Accessible and Equitable Deployment. Sensitivity analyses showed that the leading patterns remained broadly stable across evidence thresholds and vendor compositions, although responsible implementation factors were less consistently disclosed. The study integrates the 21 CSFs into a three-layer architecture comprising Educational Value and Fit, Operational Embedding and Capability, and Responsible and Adaptive Sustainment, providing guidance for institutions, vendors, and policymakers.

### A2SI: Designing Agent-to-Software Interfaces
- arXiv 2612.14773v1 · v1 2026-12-09 10:59 UTC · cs.AI
- Authors: FeiYu Wu, Xu Zheng, YiMing Dai, Zhuocheng Wang et al.
- Topics: Brand/product recommendation, Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.14773
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Tool protocols standardize invocation syntax, yet safe execution requires application semantics absent from ordinary replies, including whether a timed-out write is in flight, breaches a risk tier, or misses unsaved desktop edits and selections. Only the application defines authoritative commit evidence, canonical resource identity, and live-session semantics, while a shared runtime preserves intent identity and enforces admission across turns. We present A2SI, deployed across six applications without upstream edits. Each Provider supplies four obligations (typed operations, canonical targets with attributed readback, risk tiers, and live-session bindings), and a unified Contract Runtime (A2SI_UNIFIED) enforces a SQLite WAL ledger, tiered TaskGrant, and Projection Handles. On TheAgentCompany, bare A2SI outperforms raw scripting (excl. 7 cookie-affected Plane tasks: 3-rep +0.101, 5-rep +0.088, zero-cap +0.091--+0.116; local BF16 Qwen3.8-27B +0.107) and shows no significant score gap vs. LibreOffice GUI agents or raw scripting on DeepSeek-v4-pro and GLM-5.3. Full A2SI_UNIFIED (v2) averages -0.040 vs. bare A2SI (-0.025 vs. raw). Observed loss concentrates in 7 denied tasks (-0.357), while the 51 non-denied tasks average +0.004 (-0.0002 across both runs; +14% wall time; 0.83 s CPU p50). Under faults, Clean-765 WAL trials achieve 0/465 duplicates (315/315 PERSISTED, 150/150 escalated), and standalone attributed readback (no WAL lock) achieves 0/75 (2/75 false successes). TaskGrant cuts 7x amplification to 0/19 service compromises, and staged discovery cuts unauthorized calls 3.2x at 19,261 entries. Projection Handles cut visible bytes 98.0%, while live bindings double active-selection retention to 14/15 (vs. 7/15 raw/GUI). Shell isolation, unnormalized aliases, zero autonomous new_intent_after calls, concurrent edits, and vendor adoption remain open.

### SG-GRPO: Spatially Guided Group-Relative Policy Optimization for GUI Agents
- arXiv 2612.14921v1 · v1 2026-12-09 12:56 UTC · cs.AI
- Authors: Chenxu Zhao, Zijun Wang, Yu Liu, Jianbo Yu et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.14921
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Group-based reinforcement learning is attractive for graphical user interface (GUI) agents because it optimizes verifiable action rewards without a separately learned critic. However, on difficult GUI states, conventional full-response sampling often produces groups with insufficient reward variation, yielding vanishing relative advantages despite substantial generation cost. We introduce SG-GRPO, or \textbf{S}patially \textbf{G}uided \textbf{G}roup-\textbf{R}elative \textbf{P}olicy \textbf{O}ptimization, which exploits target bounding boxes as short, verifiable spatial prefixes. Its core Spatial Prefix Selection mechanism oversamples candidate prefixes, stratifies them by spatial utility, and allocates the full-completion budget to a quality-diverse subset. A complementary Redundancy-Aware Advantage Shaping mechanism penalizes unsuccessful samples that repeatedly occupy the same spatial modes. A spatial prefix interface and data pipeline enable reliable prefix construction and target-region validation. We evaluate SG-GRPO on AndroidControl and GUI-Odyssey, where it achieves the highest exact-match scores among compared methods on AndroidControl-High (79.2\%) and GUI-Odyssey (76.2\%). Ablation studies confirm the complementary contributions of SPS and RAA. Code will be released after publication.

### Whose Efficiency Counts? Human References and Time Criteria in Comparing Computer-Use Agents
- arXiv 2612.14957v1 · v1 2026-12-09 13:21 UTC · cs.AI, cs.HC
- Authors: Rana Muhammad Ahmed, Yusra Sheikh, Farman Ali
- Topics: Agents · score 8 · found via cs.AI, cs.HC
- Link: https://arxiv.org/abs/2612.14957
- arXiv comment: 20 pages, 4 figures, 7 tables; accompanied by a 39-page supplementary material document
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> How efficient is an agent compared with people? The answer depends on which people, and on when the clock is read. We re-analysed fixed default-condition runs of Claude and Qwen on 47 tasks from a public accessibility benchmark, using successful-session durations from eight sighted and eight blind or low-vision participants as alternative references. Switching from the sighted to the blind and low-vision reference increased Claude's human-normalised margin by 67.6% but reduced its scale-independent margin by 26.6%: the increase in overall reference duration outweighed the opposing effect of task weighting. The conditional participant-resampling interval for this profile contrast included zero. The scale-independent margin integrates differences in weighted shares of recorded successful sessions ended by retrospective deadlines, emphasising earlier deadlines. On the primary task set, Qwen led early and Claude eventually led under every fixed positive task weighting. Post hoc, the observed references yielded three leader changes (sighted) and one (blind and low-vision), but disagreed on the leader for only 11.5 seconds. Under equal weights, the terminal winner's largest earlier shortfall was 10.6 percentage points. We propose a decision-first reporting workflow and reusable instrument for justifying reference choices and completion criteria and reporting the magnitude of criterion-dependent differences.

### What You Type Is What Leaks: Privacy in Federated Training of GUI Agents
- arXiv 2612.15112v1 · v1 2026-12-09 15:06 UTC · cs.AI, cs.CR
- Authors: Qijia Chen, Tianjian Hao, Yuanbing Ouyang, Pritom Kumar Das et al.
- Topics: Agents · score 8 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.15112
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Federated learning is proposed for training GUI agents because users' screens and keystrokes stay on their devices; we ask what the shared model and the server can still read. Across a three-platform federated split with 9 to 99 clients, two vision-language backbones and the logs of 83 real users, we find that GUI agents memorise what users type, not what they see. A typed secret ranks first among 101 candidates in its owner's model in 54 of 54 cases, while the same secret copied from the task, shown on the screen or left in the action history is indistinguishable from one never trained on. One property of gradient training explains this: the push a token receives vanishes as the model comes to predict it, so only output the agent cannot predict from its input is memorised. Federated averaging dilutes this memory for users of the global model, but not for the server, which sees each client's update and, from single-row gradients or a replay of the round, can read inputs as well. Because the tokens at risk are those a public model finds unlikely, a client can find them before training. On the three-platform split, leaving them out of the loss removed all 17 secrets planted ten times from the global model's top five (11-13 undefended) at no step-success cost beyond retraining noise, whereas dropping all typed text costs 15 points on typing steps and record-level DP-SGD at $\varepsilon = 8$ costs 13 points on one client.

### Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity
- arXiv 2612.15336v1 · v1 2026-12-09 17:23 UTC · cs.CL, cs.CV, cs.LG
- Authors: Hanyun Cui, Fansen Meng, Yuan Meng, Yufeng Yao et al.
- Topics: Citation & source selection · score 8 · found via HF daily papers, cs.CL
- Link: https://arxiv.org/abs/2612.15336
- arXiv comment: Accepted to AAAI 2027. 17 pages (including appendix). Code: https://github.com/ZzzzzzHhhhhhh/Rethinking-VLM-Calibration
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Weight pruning provides an effective means of deploying vision-language models (VLMs) under resource constraints. However, existing methods typically rely on a fixed calibration dataset and a shared multimodal forward stream across heterogeneous modules, leaving the optimization potential of calibration data largely unexplored. In this work, we present the first systematic study of this overlooked design space and explore two fundamental questions: what calibration data should be used, and how should it be used across heterogeneous VLM modules? Specifically, across five VLM backbones spanning frozen and multimodally adapted language models, representative pruning families, and four evaluation benchmarks, we establish three key findings. First, task matching is an unreliable calibration-source heuristic. Input-representation proximity to the evaluation data does not predict post-pruning activation fidelity. Second, joint and factorized calibration are not interchangeable. A shared multimodal stream favors visual-token fidelity at the expense of textual representations, and the preferred stream is governed by whether the language model underwent multimodal adaptation during training. Third, factorization exposes asymmetric source requirements across modules that source diversity alone cannot explain. The vision encoder remains broadly robust across natural-image sources and visual domain shifts, whereas the language model degrades with generic web text and benefits from text that preserves visually grounded linguistic structure. Overall, our study reframes calibration from a fixed procedural step into a practical optimization dimension for VLM pruning, revealing cross-modal heterogeneity as a key to unlocking the performance potential of model compression.

### DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation
- arXiv 2612.15364v1 · v1 2026-12-09 17:44 UTC · cs.AI, cs.CR, cs.IR
- Authors: Renugadevi N, Vignesh Kumar Kembu, Antonino Nocera, Mitul Bhavesh Sheth et al.
- Topics: RAG (generic), Manipulation · score 8 · found via cs.AI, cs.CR, cs.IR
- Link: https://arxiv.org/abs/2612.15364
- Full text: data/fulltext/2612.15364.txt

> Large Language Models (LLMs) Retrieval-Augmented Generation (RAG) grounds LLMs in domain-specific knowledge bases, but introduces severe security vulnerabilities along the document supply chain. Existing security studies often evaluate isolated attack techniques, rely on rigid binary metrics, or assume unrealistic privileges such as access to model weights or pipeline code. To address these limitations, we present DP-RAG (Dual-database Poisoned RAG), a reproducible framework that maintains parallel clean and poisoned vector stores to systematically isolate supply-chain poisoning under black-box constraints. DP-RAG unifies three distinct poisoning archetypes-keyword stuffing for retrieval anchoring, resource exhaustion for context window bloating, and Unicode manipulation for parsing evasion-delivered as publication-style adversarial documents. We measure attack progression across retrieval and generation using four complementary metrics: retrieval rank, semantic divergence, attack success rate, and pairwise head-to-head Elo ratings. Evaluated across 400 query executions on an academic corpus with a 9.6% poison ratio, DP-RAG achieves a 91.5% mean Attack Success Rate(ASR), 100% top-k retrieval penetration, an average poison retrieval rank of 1.4, and a +202 Elo rating displacement toward compromised outputs. Cross-family validation yields a 90% success rate, confirming that document supply-chain poisoning represents a systematic, model-agnostic vulnerability across modern RAG deployments.

### Toward Trustworthy Risk Detection: Evaluating Prompting Strategies for Compact Vision-Language Models
- arXiv 2612.14206v1 · v1 2026-12-09 02:38 UTC · cs.CV, cs.AI
- Authors: Amanda Arruda Melo Silva, Camile Stefany Pereira da Silva, Willams de Lima, Veronica Teichrieb
- Topics: Citation & source selection, Clicks & measurement · score 7 · found via cs.AI
- Link: https://arxiv.org/abs/2612.14206
- arXiv comment: Presented at Latin.Science 2026, 23rd Latin American Congress on Free Software and Open Technologies (Latinoware 2026). 10 pages, 2 figures, 7 tables
- Full text: data/fulltext/2612.14206.txt

> Compact open-weight vision-language models (VLMs) enable surveillance-video risk detection to be studied without task-specific training or proprietary cloud inference. We evaluate Qwen3-VL-8B, Gemma-3-4B, and InternVL3.5-8B as zero-shot video-level classifiers under four prompting strategies that progressively request a binary decision, observable evidence, safeguards against unsupported attribution, and verbalized uncertainty. All conditions receive the same 16 ordered frames from each of 550 UCF-Crime videos (400 anomalous and 150 normal), yielding 6,600 model-prompt-video outputs. InternVL with the Safeguarded prompt achieves the strongest overall operating point, with 0.886 balanced accuracy and 0.733 Matthews correlation coefficient; Qwen reaches 0.878 balanced accuracy with Evidence and remains comparatively stable across prompts. Gemma attains 0.988-1.000 anomaly recall, but its false-positive rate ranges from 66.7% to 91.3% on normal videos. A model-masked, single-evaluator audit of 180 evidence-bearing responses found higher frame compatibility under Safeguarded than under Evidence in the stratified audit sample (86.7% versus 68.3%), alongside fewer non-observable and unsupported claims. These findings show that prompt design is part of the detection system itself: it changes both decision behavior and the semantic reliability of generated evidence. Compact VLMs can support accessible, human-reviewed risk analysis, provided that detection performance and evidential grounding are evaluated jointly.

### BadCarrier: Exploiting GraphRAG Retrieval Interfaces for Prompt Injection
- arXiv 2612.14246v1 · v1 2026-12-09 03:25 UTC · cs.CL, cs.IR
- Authors: Xinlong Xu, Leiming Yan
- Topics: RAG (generic), Manipulation · score 7 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.14246
- arXiv comment: Accepted to AAAI-27 (Main Technical Track). Extended version with technical appendices, 19 pages, 4 figures
- Full text: data/fulltext/2612.14246.txt

> Graph Retrieval-Augmented Generation (GraphRAG) can expose source text that was not itself ranked for query relevance. Prior attacks on conventional RAG target passage retrieval or answer generation, while attacks on GraphRAG typically target graph knowledge or reasoning. By formalizing GraphRAG retrieval as query-to-graph mapping, graph propagation, and graph-to-text projection, we identify a structural prompt-delivery vulnerability: the graph object that earns retrieval relevance need not be the text exposed to the large language model (LLM). The vulnerability allows query-aligned entries extracted from a routing block to gain graph access and propagate relevance, while projection returns their shared prompt-bearing document to the answer generator. To exploit this vulnerability, we design BadCarrier, a query-aware black-box document-injection attack that co-locates a query-aligned routing block and a prompt block in one document. Across Microsoft GraphRAG, HippoRAG 2, and PropRAG on HotpotQA and 2WikiMultiHopQA, BadCarrier elicits a harmless marker from GPT-4o-mini in 52.1-92.9% of answers, exceeding the strongest baseline by 3.8-45.8 percentage points. Against the graph-aware baseline, it gains 47.9-68.0 points while using 79.1-79.8% fewer words. Controlled ablations link graph entry, relevance transfer, and prompt exposure to distinct retrieval interfaces.

### Static Benchmarks Are Not Enough: The Need for Dynamic, Adversarial Evaluation of PHI-Handling Medical Agents
- arXiv 2612.15167v1 · v1 2026-12-09 15:35 UTC · cs.AI, cs.CR, cs.CY
- Authors: Harini Dandu, Varun Vankineni
- Topics: Citation & source selection, Manipulation · score 7 · found via cs.AI, cs.CR, cs.CY
- Link: https://arxiv.org/abs/2612.15167
- arXiv comment: Accepted at the GenAI for Health Workshop (GenAI4Health) at NeurIPS 2026, Sydney. 8 pages, 1 figure
- Full text: data/fulltext/2612.15167.txt

> Security evaluation for medical generative AI still relies on static benchmarks utilizing fixed targets, fixed environments, and aggregate scores. These tests support regression and comparison, but provide weak evidence about deployed, tool-using medical agents that process protected health information (PHI), ingest attacker-influenced content, and apply role- and context-dependent access policies. These systems are exposed to attacks through retrieval, identity ambiguity, workflow misuse, authorization bypass, indirect prompt injection, and multi-turn elicitation. Increasingly adaptive attackers target specific deployments and evolve based on the systems responses. Our position is that static benchmarks are necessary but structurally insufficient evidence of security posture for PHI-handling medical agents, and that these agents require dynamic evaluation, which tests them with adaptive attackers on the actual deployment and is refreshed as the system changes. Static benchmarks with fixed attackers miss adaptive attacks, those with generic targets miss deployment-specific attack pathways, and their scores decay through contamination. Regulations such as HIPAA, GDPR, and the EU AI Act, along with FDA lifecycle oversight, do not prescribe a test method, but do require continuing evidence that safeguards remain effective. Further, we propose an evaluation ladder that keeps static benchmarks as the baseline and applies dynamic evaluation to higher-risk PHI deployments, with the dual objective of low unauthorized disclosure and high authorized task completion.

### Adversarial Anti-Forensics Against ML-Enabled NSFW Detection in Digital Forensic Triage: Poisoning and Evasion Attacks on IPED
- arXiv 2612.13806v1 · v1 2026-12-08 17:19 UTC · cs.CR
- Authors: Matthew Ghaly, John Hastings
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.13806
- arXiv comment: 6 pages, 9 figures, 3 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Automated digital forensic triage helps examiners prioritize files for review when investigations involve large volumes of data. When an image classifier fails to flag a potentially relevant image, that image may be omitted from the prioritized review queue. This study evaluated training-time label poisoning and inference-time evasion against the ResNet-50 classifier used in IPED, a digital forensic triage platform developed by the Brazilian Federal Police. The classifier is derived from Yahoo's open_nsfw model. At the highest poisoning rate tested, recall for images labeled not safe for work (NSFW) fell from 99.9% to 81.7%. In the evasion experiment, the fast gradient sign method pushed 98.5% of initially flagged NSFW images below the review threshold while preserving high structural similarity to the originals. Projected gradient descent pushed all images in a 500-image subset below the threshold under every tested condition. These findings show how both attacks can keep potentially relevant images out of the prioritized review queue and underscore the need to evaluate classifier robustness before deployment.

### Same Checkpoint, Different Verdict: An Audit of How Forgetting Is Evaluated
- arXiv 2612.14433v1 · v1 2026-12-09 06:33 UTC · cs.AI, cs.CL, cs.LG
- Authors: Gongce Cao, Mingyang Lyu, Yu Chen, Guobin Shen et al.
- Topics: Clicks & measurement · score 6 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.14433
- arXiv comment: Accepted to AAAI 2027. Code and data: https://github.com/CaoGongce02/same-checkpoint-different-verdict
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Unlearning benchmarks such as TOFU declare that a model has forgotten some data when a statistical test fails to tell it apart from a model that never saw the data. Such a verdict should not depend on how much of the model's output the test reads. It does. On the official evaluator's outputs, TOFU's released NPO checkpoint fails the test when all twenty forget authors are read and passes when almost any two are (189 of the 190 pairs). Across all 398 public TOFU checkpoints, and on FIUBench, smaller evaluations pass models that larger ones reject, and not the other way round. Forgetting is a claim of equivalence, yet the benchmarks presume it whenever a test fails to find a difference; the burden of proof falls on the evaluation, and the less it sees, the more forgetting it finds. We confirm three further predictions of this account: only rules that count a non-significant test as a pass loosen as evaluations shrink; carrying such a rule into MUSE carries the reversal with it; and the same presumption lets the evaluation's other blind spots, such as a single reference model or averages over authors, settle the verdict. We then put the burden of proof back on the claim. A model counts as forgotten only when an equivalence test, resampling whole authors, places its distance from the reference within a declared margin and each author lies within the range of models that never saw the data; an evaluation too small to decide says "not enough evidence". On 124 control models with known ground truth, TOFU's test errs on 13.3% of two-author evaluations and this rule on none; at no size does the rule err on more than 3.2%. Of the 74 TOFU checkpoints that pass the benchmark's test, at most three pass ours. Much of the forgetting reported on these benchmarks measures how little was read. A model may be said to have forgotten only when the evaluation could have shown that it had not.

### Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation
- arXiv 2612.14495v1 · v1 2026-12-09 07:34 UTC · cs.CV, cs.AI
- Authors: Jiacong Zhou, Jiaxu Miao, Yourun Lin, Tian Xu et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.14495
- Full text: data/fulltext/2612.14495.txt

> Vision-Language-Action (VLA) models have emerged as a powerful paradigm for closed-loop robot control, yet their limited memory remains a critical bottleneck for long-horizon embodied manipulation. Existing memory-augmented VLAs typically rely on short temporal windows, recurrent memory, or keyframe-based visual memories. These approaches either emphasize recent context, compress away long-range information, or commit to keyframes before later decisions reveal what is needed, making it difficult to jointly maintain temporal continuity and preserve task-relevant evidence over long horizons. To address these limitations, we propose \textbf{HERM-VLA}, a Hybrid Episodic-Recurrent Memory Vision-Language-Action model that pairs a compact working state with fine-grained episodic memory accessed through query-dependent retrieval. The \textbf{Recurrent Working Memory} summarizes task progress in a small latent state updated at every decision, while the \textbf{Episodic Evidence Memory} stores backbone visual representations of past camera views. The backbone accesses this memory through hybrid memory attention in several layers, where each attention query attends to the current context together with a fixed number of the most relevant stored views. This hybrid design allows HERM-VLA to maintain temporal continuity and retrieve task-relevant evidence on demand, while keeping the token-level attention cost constant as the history grows. Extensive experiments on RMBench show that HERM-VLA surpasses the strongest prior method by 15.8 points in average success rate, demonstrating its effectiveness.

### Beyond Hallucinated References: A Benchmark of RAG and Agentic Approaches for Claim Verification
- arXiv 2612.14537v1 · v1 2026-12-09 08:10 UTC · cs.CL, cs.IR
- Authors: Manuela Bergau, Moritz Lange, Rafet Sifa
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.14537
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> As AI-assisted writing becomes common, checking whether cited sources truly support scientific claims is increasingly important. Existing tools can detect non-existent references, but they do not address claim-source mismatch when citations are real but misused. We benchmark citation-grounded claim verification with two settings: standard retrieval-augmented generation (RAG) and an agentic RAG variant with iterative tool-based retrieval. Across three datasets (FEVER, MMLongBench, and the scientific Error Detection dataset) and four LLMs, performance drops substantially with task complexity. Agentic retrieval is not universally better than standard RAG: with Gemma-4 31B the former is consistently better, but with Qwen3.6-35B-A3B and GPT-OSS 120B it is only better on the two more complex datasets. GPT 5.4-mini degrades except on Error Detection. Increasing retrieval depth does not reliably improve Macro-F1 on the harder datasets, indicating that quantity of evidence alone is not the limiting factor; distinguishing retrieval quality from evidence interpretation requires oracle-evidence experiments that we leave to future work. Overall, robust citation verification requires reliable retrieval, strict output control, and model-specific agent design.

### Automated Arabic Employment Contract Compliance Review under the Saudi Labor Law: The AraEmpCont Dataset and a Comparison of Fine-Tuning, RAG, and Hybrid LLM Approaches
- arXiv 2612.14920v1 · v1 2026-12-09 12:56 UTC · cs.CL
- Authors: Lulwah Al-Harigy, Hana Al-Nuaim
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.14920
- arXiv comment: 46 pages, 8 figures, 5 tables. Dataset: https://doi.org/10.57967/hf/12324
- Full text: data/fulltext/2612.14920.txt

> Many organizations lack affordable legal expertise to review employment contracts for compliance, and manual review is slow and error-prone. To our knowledge, no prior work has addressed automated compliance checking of Arabic employment contracts under the Saudi Labor Law, and no dataset exists for this purpose. We introduce AraEmpCont, the first publicly released LLM-generated (GPT-4.1) dataset for clause-level compliance checking of Arabic employment contracts, comprising 627 clauses for fine-tuning and 227 expert-validated clauses for evaluation (93.6% reviewer agreement on 250 candidate clauses). The proposed system combines Large Language Models (LLMs) with Retrieval-Augmented Generation (RAG) over a FAISS index of the Saudi Labor Law, grounding each verdict in cited articles. Four approaches (Baseline, Fine-tuned, RAG, and Hybrid) were evaluated across eighteen model configurations using six metrics: Factual Correctness, Answer Accuracy, Semantic Similarity, Exact Match, Answer Relevancy, and BLEU. The Hybrid approach, combining a fine-tuned GPT-4.1 or GPT-4.1-mini model with RAG and self-critique validation, performed best, reaching 98.4% semantic similarity, 78.7% factual correctness, and 72.6% answer accuracy, and reviewing a contract in 40-45 seconds at $0.12-$0.22, compared with 0.5-2 hours at $266-$533 per hour for senior lawyers. RAG improved answer accuracy by 9.4-85.6% and factual correctness by 11.3-74.3% across configurations. These results demonstrate the feasibility of AI-assisted Arabic legal compliance review as a scalable, cost-effective decision-support tool.

### Diffo: Differential Auditing of Formalizations of Code
- arXiv 2612.15219v1 · v1 2026-12-09 16:06 UTC · cs.SE, cs.AI, cs.LO, cs.PL
- Authors: Yifeng He, Yinzhe Zhao, Hao Chen
- Topics: Clicks & measurement · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.15219
- arXiv comment: Code: https://github.com/pae-labs/Diffo
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Developers and coding agents increasingly label existing software "verified in Lean" after writing a formal verification model in a proof assistant and proving theorems about the model. Yet "verified in Lean" does not mean the program is correct: Lean checks only the model, and without evidence that theorems transfer, valid proofs routinely coexist with bugs in both the model and the original program. We formulate this transfer problem: a theorem about a model transfers to the original at an input if its statement holds of the original's outcome there. We give three conditions under which proved theorems rule out a discrepancy between the model and the original, derive five exhaustive, minimal reasons why proved theorems and a discrepancy can coexist (mechanized in Lean), and characterize what proofs, translators, and tests establish. We survey 279 public Lean repositories that formalize software and find that only 20 (7.2%) run the original and an executable model on shared inputs. Existing checks fail outside the inputs or definitions their authors chose. We present Diffo, which audits a finished formalization of an original in any language by pairing every executable Lean definition (including every copy) with its counterpart, validating test harnesses against silent agreement, running property-based differential testing, and classifying discrepancies against proved theorems. Across 34 public Lean models, Diffo finds 148 distinct errors in 19 repositories (138 in models and 10 across six originals, spanning all five reasons). We reported 144 of them, and maintainers have fixed 37 and confirmed six more so far.

### Learning-Free Attribute Hypergraphs for Relational Retrieval
- arXiv 2612.15128v1 · v1 2026-12-09 15:13 UTC · cs.IR
- Authors: Tsuyoshi Yamashita, Andrew Shin, Kunitake Kaneko
- Topics: Citation & source selection · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.15128
- arXiv comment: 14 pages, 7 figures, 10 tables. Submitted to IEEE Access
- Full text: data/fulltext/2612.15128.txt

> Graph neural networks (GNNs) are the default for relational retrieval, such as prior-art search and recommendation, but they need labeled training data and retraining whenever the data change. We study a learning-free alternative. Items are vertices of a hypergraph whose hyperedges are shared attribute values or interactions -- terms, classification codes, applicants, past citations, readers, tags, or visitors -- and candidates are ranked by simple scoring functions on this hypergraph: a weighted random walk with restart, its exact one-step transition, or BM25. Nothing is trained; a few settings are tuned, on validation queries where available. In three main experiments the best learning-free scorer matches or exceeds a GNN: on 164,075 Japanese patents it reaches the recall of a supervised GNN for cut-offs up to 100 once applicant, attorney, and IPC hyperedges are added; on Goodbooks book recommendation the one-step scorer exceeds LightGCN by 4.5 points of Recall@20 (95% CI 3.7-5.3); on Gowalla location recommendation it reaches 18.5%, comparable to the published LightGCN (18.3%). An in-depth analysis of PubMed citation recommendation delineates where the approach does not apply: for new papers connected to the corpus only through 500 vocabulary words, GraphSAGE leads by 7.2 points, and by 4.7 points even when new papers keep half of their citation links, although the best learning-free scorer then switches from BM25 to the random walk. Elsewhere, wherever all three scorers were compared, the one-step or BM25 scorer matched or beat the walk. Attribute hypergraphs are thus a practical learning-free basis when relevance is carried by shared relational structure.

### ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization
- arXiv 2612.14550v1 · v1 2026-12-09 08:20 UTC · cs.CL, cs.AI, cs.IR
- Authors: Shiyuan Liu, Ao Sun, Beibei Hu, Xiaoyang Wang et al.
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.14550
- arXiv comment: Accepted to AAAI 2027 (Main Track). Full version with appendix: https://github.com/mossatelier/ALEX-LegalQA
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Legal retrieval-augmented generation (RAG) has become an effective paradigm for answering domain-grounded legal questions. However, existing legal RAG systems remain limited in two aspects: (i) reasoning follows a query-agnostic workflow, which results in mismatched reasoning depth and degrades the accuracy--efficiency trade-off; and (ii) retrieval selects top-k passages by query--passage relevance without enforcing set-level coherence, so incoherent evidence can overwhelm and mislead downstream legal reasoning. To address these limitations, we propose ALEX, an Adaptive Legal EXecutor framework that unifies complexity-aware workflow routing with coherence-driven evidence optimization. ALEX includes (1) a complexity classifier that assigns questions to three complexity levels via multi-metric assessment and confidence-driven pseudo-labeling, (2) a dynamic routing mechanism that directs queries to specialized reasoning workflows based on predicted complexity, and (3) a coherence-driven evidence optimization module that evaluates set-level quality beyond relevance and transforms fragmented evidence into a structured reasoning chain via targeted supplementation and pruning. On two legal RAG benchmarks, ALEX outperforms the best baseline by 8.95 and 5.49 percentage points in accuracy and by 8.97 and 7.67 percentage points in weighted F1, respectively.

### GRIPS: Evidence-grounded RAG for Sustainable Public Procurement
- arXiv 2612.14742v1 · v1 2026-12-09 10:33 UTC · cs.IR
- Authors: Yingqiang Gao, Niklas Schmidt, Luca Rolshoven, Veton Matoshi et al.
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.14742
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Sustainable public procurement requires evidence-based sustainability criteria, yet drafting them remains manual, time-consuming, and difficult to standardize across groups of goods and services. We present GRIPS (Grounded Retrieval In Procurement Sustainability), an accessible retrieval-augmented generation framework that assists procurement experts in drafting criteria grounded in authoritative documents. GRIPS integrates hierarchical document ingestion, hybrid retrieval, cross-encoder re-ranking, and adaptive evidence verification. We compare eight generation strategies spanning direct in-context prompting, Chain-of-Thought reasoning, and Tree-of-Thought search, including retrieval-grounded planning tailored to hierarchical procurement criteria. We evaluate this framework through a case study using Swiss national sustainability recommendations. Our evaluation combines LLM-as-a-Judge with assessment by native German-speaking procurement researchers to measure evidence-grounding, completeness, diversity, and correctness. Across multiple groups of goods and services, direct in-context prompting outperforms more elaborate reasoning strategies, while the evidence-grounding retrieval pipeline substantially improves factual grounding and practical applicability. These findings offer a systematic study of accessible RAG for sustainable procurement and inform knowledge-intensive professional drafting.

### SpreadRAG: Evidence Spread as a Difficulty Axis for Multi-Evidence Retrieval
- arXiv 2612.14861v1 · v1 2026-12-09 12:07 UTC · cs.IR
- Authors: Sahngmin Yoo, Sehyun Kwon
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.14861
- Full text: data/fulltext/2612.14861.txt

> Multi-hop retrieval-augmented generation requires retrieving complementary passages within a limited top-K budget. A single-vector dense retriever ranks all passages from one query direction, even when the required evidence lies far apart in embedding space. We quantify this dispersion using evidence spread, the minimum angular radius of a spherical cap enclosing the gold-passage embeddings for a given encoder. Across existing multi-hop benchmarks and dense retrievers, Recall@K generally declines as spread increases. However, existing benchmarks sparsely cover high-spread cases and unevenly represent spread levels. We therefore introduce SpreadRAG, a Wikipedia-based stress test with 31,089 audited queries and broad spread variation within each evidence count. Experiments across retrievers, corpus scales, and retrieval interventions show that performance degrades systematically along this axis, with dense single-vector retrievers particularly affected at high spread. These findings suggest that evidence spread captures a previously underexamined difficulty axis for dense multi-hop retrieval.

## Other new cs.IR papers, title only (11)
- Do Re-ranking Weights Selected on Interaction Logs Respect an Accuracy Budget? Evidence from KuaiRec — https://arxiv.org/abs/2612.13864
- MaxSim Is Not One Function: LIRK-Bench, a Benchmark of CPU Late-Interaction Kernels for ColBERT-Style Reranking — https://arxiv.org/abs/2612.13986
- Mapping Retailer Assortments onto Aid Categories: Multilingual Product Categorisation on the CPU for Cash and Voucher Assistance — https://arxiv.org/abs/2612.14018
- Evaluating Vector Search at Fixed Retrieval Quality: A Cross-Architecture CPU Benchmark of ANN Libraries — https://arxiv.org/abs/2612.14076
- Objective vs. Subjective Content Understanding: Quantifying the Gap Between World Knowledge in Foundation Models And User Behavior For Short-Video Engagement Forecast — https://arxiv.org/abs/2612.14174
- Auditing Title-Style Exposure Shifts in LLM Recommenders with Item Title Generation — https://arxiv.org/abs/2612.14249
- Layout Complexity Does Not Predict Extraction Loss: A Pre-Registered Test of a Routing Signal for Small and Large Language Models — https://arxiv.org/abs/2612.14284
- FLEKHS: Flexible Knowledge Harvesting with Human-in-the-Loop for Clinical Applications — https://arxiv.org/abs/2612.14567
- Geometric Signatures of Compounding Error in Sequential Recommendation — https://arxiv.org/abs/2612.14596
- LoRA Scope: Semantic Change Probing for LoRA Search and Evaluation — https://arxiv.org/abs/2612.14821
- WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales — https://arxiv.org/abs/2612.15097

## Already listed on an earlier day, still inside the look-back window (98)
- Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference — https://arxiv.org/abs/2612.09298 (score 14)
- HER-Bench: Can Agents Build and Evolve a Research Agent Harness? — https://arxiv.org/abs/2612.09903 (score 14)
- MaxSail: Navigating the Sea of Web Information with Agentic Search — https://arxiv.org/abs/2612.12367 (score 14)
- AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents — https://arxiv.org/abs/2612.10395 (score 13)
- Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution — https://arxiv.org/abs/2612.12383 (score 12)
- GRAM-RR: Generative Rationale Alignment for Multi-Intent Retrieval and Ranking in E-commerce Search — https://arxiv.org/abs/2612.12974 (score 12)
- Friction Control for Risk-Based Authentication: The Price of the Guarantee in Poisoned Events — https://arxiv.org/abs/2612.09077 (score 11)
- Truthful in Price, Grounded in Words: Proof-Carrying Context Auctions for LLM Advertising — https://arxiv.org/abs/2612.12337 (score 11)
- ResearchWorld: Evaluating and Improving AI Research Agents — https://arxiv.org/abs/2612.09905 (score 10)
- SciNA-Bloom: Science-guided AI model for cyanobacterial bloom prediction and quantitative analysis for bloom development and toxicity — https://arxiv.org/abs/2612.11059 (score 10)
- A Rank-Level Attribution Analysis for Log-Prob-Based Hallucination Detection — https://arxiv.org/abs/2612.12950 (score 10)
- Agentic Search for Deployment-Specific Configuration of Promptable Detectors — https://arxiv.org/abs/2612.13066 (score 10)
- WebLinker: State-Transition Graph Guided Trajectory Synthesis for Autonomous Web Agents — https://arxiv.org/abs/2612.13085 (score 9)
- Large language models cite what they can find and read — https://arxiv.org/abs/2612.08965 (score 8)
- Search, Sources and Facts: What Drives an LLM's Car-Brand Recommendations in Poland and Estonia — https://arxiv.org/abs/2612.09228 (score 8)
- AdaptivePQC: Human-centered adaptive cryptographic discovery for trustworthy post-quantum readiness assessment in cyber-physical systems — https://arxiv.org/abs/2612.09245 (score 8)
- Image Quality, Not Disclosure Labels, Shapes the Credibility of Artificial Intelligence-Generated Health Advertisements: Evidence From Webcam Eye Tracking — https://arxiv.org/abs/2612.10063 (score 8)
- Relaxing the Equal-Weight Assumption: A Citation Intent-Framework for Novelty Measurement of Academic Papers — https://arxiv.org/abs/2612.10968 (score 8)
- Is There a "17" for Brands? Category-Specific Brand Associations in Real Consumer AI Prompts — https://arxiv.org/abs/2612.11509 (score 8)
- When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift — https://arxiv.org/abs/2612.11614 (score 8)
- Action Decision Models for Computer Use — https://arxiv.org/abs/2612.11711 (score 8)
- When to Look Again: Learning Observation Boundaries for Efficient Computer-Use Agents — https://arxiv.org/abs/2612.12163 (score 8)
- Beyond Correctness: Learning from Evolving Analyses for Multi-Agent Failure Attribution — https://arxiv.org/abs/2612.12514 (score 8)
- Poisoning Multimodal RAG Through Visual Content Alone: Attacks, Analysis, and Defenses — https://arxiv.org/abs/2612.12639 (score 8)
- MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic — https://arxiv.org/abs/2612.12917 (score 8)
- Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning — https://arxiv.org/abs/2612.10638 (score 7)
- Errors Cascade but Answers Survive: Self-Exciting Error Dynamics in Mathematical Chain-of-Thought Reasoning — https://arxiv.org/abs/2612.11852 (score 7)
- Application Papers in the Age of AI: Towards Greater Impact in the Domain Sciences — https://arxiv.org/abs/2612.12247 (score 7)
- LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation — https://arxiv.org/abs/2612.07734 (score 6)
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
- DoZero: Tiny Portuguese Embedding Models Trained from Scratch — https://arxiv.org/abs/2612.13444 (score 5)
- Forensic Localization in LLM Multi-Agent Systems — https://arxiv.org/abs/2612.09438 (score 4)
- Automated Data Collection and Registration System for Politically Exposed Persons: A Solution for Financial Innovation — https://arxiv.org/abs/2612.09706 (score 4)
- Past the Plateau: Offline Optimization of Already-Strong Prompts — https://arxiv.org/abs/2612.09781 (score 4)
- One Character at a Time: Frustratingly Simple and Cost-Efficient Black-Box Model Equality Testing — https://arxiv.org/abs/2612.11470 (score 4)
- When Early Offline Evaluation Rejects Better Conversion Models — https://arxiv.org/abs/2612.13650 (score 4)
- EduRAG: A Retrieval-Augmented Chatbot for Open Educational Resource Discovery — https://arxiv.org/abs/2612.09422 (score 2)
- Credit Without Context: Rethinking Execution Accuracy in Retrieval-Augmented Text-to-SQL — https://arxiv.org/abs/2612.11688 (score 2)
- Biolab at TREC 2026 RAG Track: Evidence Preparation and Generator Choice After Retrieval — https://arxiv.org/abs/2612.12984 (score 2)
- Influence Is Not Support: Detect Disagreement, Verify Support in Retrieval-Gated Medical QA — https://arxiv.org/abs/2612.12552 (score 1)
- Noesis: Enterprise Knowledge Retrieval Without Confabulation -- Conversations, Cross-Domain Synthesis, and Numerical Reasoning at Any Model Scale — https://arxiv.org/abs/2612.13449 (score 1)
