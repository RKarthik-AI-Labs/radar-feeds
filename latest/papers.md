# Paper candidates — 2026-12-17 (IST)

Generated 2026-12-17 01:11 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 23 new topic matches · 9 other new cs.IR · 68 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (23), highest score first

### A Framework for Skill Gap Detection and Training Recommendation Using Large Language Models and Reasoning
- arXiv 2612.24647v1 · v1 2026-12-15 15:16 UTC · cs.IR
- Authors: Cedric Pruski, Celia Da Costa Pereira, Marcos Da Silveira, Gabriele Marconi et al.
- Topics: Brand/product recommendation, Ads · score 12 · found via cs.IR, search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.24647
- arXiv comment: ACM format, 24 pages
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> In a labor market shaped by automation and digital transformation, lifelong learning is essential for employability and workforce resilience. However, two major challenges limit effective upskilling and reskilling: identifying the competencies required for evolving occupations and selecting training opportunities aligned with individual learning needs. Job advertisements, resumes, and course descriptions often contain implicit, ambiguous, or inconsistent references to skills, making competency matching difficult at scale. To address this problem, we propose a hybrid artificial intelligence framework for personalized learning recommendation in workforce development applications. The proposed method combines generative artificial intelligence with symbolic reasoning in two stages. First, large language models enrich job and training documents with concepts from the European Skills, Competences, Qualifications and Occupations classification. To improve semantic consistency and interoperability, we introduce a graph-based disambiguation method that aligns generated annotations with standardized taxonomy concepts. Second, we develop a logic-based recommendation engine that identifies pedagogically relevant training opportunities according to learners existing competencies and targeted career paths. The framework follows the search-as-learning paradigm and integrates labor-market relevance criteria into the recommendation process. The approach is evaluated on real-world datasets using a manually annotated corpus and expert assessment from human resource specialists. Results demonstrate that the proposed hybrid artificial intelligence approach improves the accuracy and relevance of competency extraction and training recommendation, supporting scalable lifelong learning and intelligent workforce transition management.

### Composed Image Retrieval for Cultural Heritage Collections through Query Reformulation with Generative Multimodal Large Language Models
- arXiv 2612.24609v1 · v1 2026-12-15 14:56 UTC · cs.IR, cs.CV
- Authors: Fan Xu, Yahanaa Mathansingh, Luis A. Leiva
- Topics: Query fan-out · score 10 · found via cs.IR
- Link: https://arxiv.org/abs/2612.24609
- Full text: data/fulltext/2612.24609.txt

> Composed Image Retrieval (CIR) aims to retrieve target images from an image gallery by combining a reference image with a textual modifier describing desired semantic changes. While recent CIR approaches operate primarily in a shared multimodal embedding space to perform CIR tasks, this paper empirically investigates a generative single-modality formulation for cultural heritage collections. Using a CIR benchmark designed for Galleries, Libraries, Archives, and Museums (GLAM) collections, we evaluate the effectiveness of our pipeline that converts reference images and textual modifiers into unified natural language descriptions via generative Multimodal Large Language Models (MLLMs). The generated descriptions are subsequently encoded by state-of-the-art retrieval models, such as OpenCLIP, to perform image retrieval against images in the collection. In addition, we examine the role of structured collection metadata in improving retrieval performance. In particular, we incorporate auxiliary metadata fields, including hierarchical annotations of materials and object types, as complementary information to the MLLM generation process. Experimental results demonstrate that incorporating these metadata improves retrieval performance comparing with those of not using metadata and that translating the metadata into English also increases performance in general. Our findings highlight the importance of metadata and hierarchical abstraction for multimodal retrieval in digital heritage collections and demonstrate the potential of generative CIR pipelines to support more feature-rich, researcher-directed exploration of GLAM collections. To facilitate reproducibility and future research, we release our code at https://github.com/StevenXuf/MLLMBasedCIR4GLAM.

### T$^2$-Cache: Selective Procedural Memory Intervention for Search Agents
- arXiv 2612.24730v1 · v1 2026-12-15 15:53 UTC · cs.AI
- Authors: Yuming Zhuang, Chuyu Fang, Yiqi Tong, Yiming Zhu et al.
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.24730
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieving a relevant procedural memory does not guarantee that adding it will help a search agent. On the wrong question, a strategy that worked elsewhere can mislead the agent and hurt accuracy. We present T$^2$-Cache (Twin-Trajectory Cache), a selective memory framework that estimates both expected gain and downside risk before inserting a memory. For each query, it scores the top-five retrieved procedures and either inserts at most one safe procedure or skips memory altogether (abstains). Offline, T$^2$-Cache trains a small two-head selector for each frozen search agent using 90,000 matched with-card and without-card rollouts. At deployment, both the acting model and the memory bank stay frozen, with no reinforcement learning and no extra test-time rollouts. Across four multi-hop benchmarks, T$^2$-Cache raises Macro EM over no-memory Search-R1 from 25.1% to 32.0% on 3B and from 32.5% to 38.1% on 7B. Compared with coverage-matched Contextual Risk, it adds +1.26 and +1.99 Macro EM while lowering union harm from 3.0% to 2.4% on 3B and from 2.8% to 2.1% on 7B. These results show that deciding when to use a retrieved procedure is just as important as finding it.

### Hook First, Play Real: Balancing Personalization and Gameplay Fidelity in Game Video Advertising
- arXiv 2612.23903v1 · v1 2026-12-15 07:17 UTC · cs.CV, cs.IR
- Authors: Ruoxuan Xia, Yiyan Xu, Xinting Hu, Xiaoyou Zhou et al.
- Topics: RAG (generic), Ads · score 9 · found via cs.IR
- Link: https://arxiv.org/abs/2612.23903
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Game video advertising plays an important role in attracting potential players on short-video platforms. Existing rule-based editing approaches preserve gameplay fidelity but offer limited personalization and diversity, whereas directly generating video ads may introduce hallucinated game visuals and mechanics, potentially misleading users. To balance these objectives, we introduce a hybrid generation paradigm that combines personalized generative hooks with authentic gameplay footage, enabling engaging, interest-aligned advertising without compromising gameplay fidelity. To achieve this, we propose GameHook, a hook-centric multi-agent framework that coordinates personalized hook generation and its seamless integration with authentic gameplay. Specifically, GameHook models user preferences at the group level and employs specialized agents to jointly plan ad narratives, generate and refine personalized hooks, and compose coherent audiovisual ads grounded in real gameplay. Furthermore, we develop a two-stage optimization strategy that combines supervised fine-tuning for personalized hook planning with reinforcement learning guided by a reward model trained on 14 million real-world user interaction records. Real-world online A/B experiments demonstrate significant improvements in advertising engagement and game participation, validating the effectiveness of GameHook at industrial scale.

### Form Bias in Information Retrieval and RAG: Preferences, Mechanisms, Mitigations, and Challenges
- arXiv 2612.24877v1 · v1 2026-12-15 16:55 UTC · cs.IR
- Authors: Peichun Hua
- Topics: Citation & source selection, RAG (generic), Manipulation · score 9 · found via cs.IR
- Link: https://arxiv.org/abs/2612.24877
- arXiv comment: Accepted by AAAI 2027 Workshop on New Frontiers in Information Retrieval (FrontierIR)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrievers decide which documents reach a user or a language model in search and retrieval-augmented generation (RAG). A growing body of work shows that retrievers also score documents by how they are written or presented, a tendency we call form bias. They may favor model-generated text over human text, short passages over long ones, evidence placed early in a document, literal term overlap, and particular surface formats. These preferences propagate downstream: they shape which sources a generator reads and cites, how much human-written content remains visible as generated pages enter the corpus, and what an evaluation concludes about a system. Although the empirical evidence is extensive, it remains scattered across studies that test isolated signals on different corpora and metrics, while rewriting a page with a language model simultaneously alters its provenance, length, style, and fluency. This survey organizes the literature by the manipulated signal, the pipeline stage that responds to it, and the outcome used to establish bias. We review evidence for each preference across model families, compare competing causal accounts, show that exposure, ranking quality, citations, and answer accuracy can diverge, and organize mitigations by their point of intervention. We conclude with open problems that existing work has not resolved, including retrievers retrained on polluted corpora, multi-step retrieval agents, adaptive content producers, and what a fair retriever should normatively prefer. A continuously maintained paper list is available at https://github.com/sarendis56/Awesome-Form-Bias-IR-RAG.

### VulDelta: Difference-Centric Pairwise Vulnerability Detection via Joint Role Attribution
- arXiv 2612.23102v1 · v1 2026-12-14 15:05 UTC · cs.CR, cs.SE
- Authors: Wenjing Cai, Jiayu Meng, Weisong Sun, Peizhuo Lv et al.
- Topics: Citation & source selection · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.23102
- Full text: data/fulltext/2612.23102.txt

> Paired vulnerability detection asks which of two highly similar code snippets is vulnerable andwhich ispatched.Existing detectors fail for three reasons:independent scoring causes label collapse on near-identical code, identical code bulk dilutes the few decisive lines, and knowledge retrieval often serves asalabel shortcut rather than directional evidence. We present Vul Delta, a difference-centric framework that formulates paired detection as joint role attribution. Vul Delta resolves these issues via one decision structure and two support-ing representations:a symmetric four-way hypothesis space for joint role attribution, a difference-centric profile (diff, bilateral behaviors, and shared context), and a two-layer knowledge graph for symmetric evidence retrieval. On the Prime Vul benchmark, Vul Delta achieves 84.60% pair accuracy: +12.9 pp over a single joint-prompt baseline (C1: 71.72%) and +64.4pp over retrieval-and debate-basedpaired detectors (Vul-RAGand Vul Trial: 20.23%each), at 6.7x token cost. Ablations confirm joint attribution as the dominant, sta-tistically significant gain. Error analysis reveals that 97.0% of remaining errors are direction reversals, pinpointing directional security semantics as the next frontier.

### Guarding Agentic Conversations: Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic
- arXiv 2612.23324v1 · v1 2026-12-14 21:05 UTC · cs.AI
- Authors: Ray Joseph, Pranav Narayanan Venkit, Vaibhav Vats, Onkar Thorat et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.23324
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> AI agents increasingly negotiate, delegate and transact across organizational boundaries, introducing risks beyond conventional content safety. Existing guards primarily judge isolated messages against fixed harm taxonomies, overlooking contextual violations and tenant-specific policies. We introduce A2X-MultiLabel, a multi-label benchmark for agent-to-agent conversations spanning privacy, behavioral integrity and coordination failures. We also introduce A2X-Semantic-Guard, a family of guard models that evaluate each message in session context, with branched architectures that support independently editable policies. Our best guards achieve more than twice the micro F1 of a hosted general-purpose decision model, with over twentyfold fewer false alarms at comparable message-level detection rates. These findings highlight the importance of contextual, multi-label and policy-conditioned guarding for agentic traffic.

### From expert elicitation to computable scientific context for connected laboratories
- arXiv 2612.23398v1 · v1 2026-12-14 22:34 UTC · cs.AI
- Authors: Luis F. Schachner, Vinith Thamizhazhagan, Sara Tanenbaum, John C. Tran et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.23398
- Full text: data/fulltext/2612.23398.txt

> Elicitation captures how experts work, why methods are chosen, and what can go wrong. Yet conversations are temporary, and documents often preserve only part of that context. In connected laboratories, automated workflows may complete or recover from failure without retaining enough information to determine whether outputs support the intended scientific decision. We studied five Bioanalysis cases covering protocol interpretation, mass-spectrometry method selection, parallel workflow views, scientific decision-making, and automation failure and recovery. The cases were intentionally heterogeneous, not experimental replications. Retained records were normalized toward reviewable assertions while preserving source, applicability, evidence role, compoundness, and review state. An assertion ledger separates expert communications from their subsequent normalization and modeling. Eligible, status-qualified assertions were projected into a knowledge graph linking decisions, evidence requirements, workflows, capabilities, failures, signals, and provenance, without upgrading their evidentiary status. Elicitation designs exposed complementary context: method rationale, conditional choices, evidence-selection guidance, and recovery knowledge. The automation case illustrated why technical completion alone does not establish scientific usability: failure, recovery, and surviving records may be visible to different observers. We propose a scientific transfer package and operational-validity framework that distinguish intended work, candidate realization, observed execution, review, and scientific interpretation. Together, the ledger, graph, and framework offer an initial trust architecture for incorporating expert feedback into connected laboratories without making representations more authoritative than their sources. Future work should test it across a real transfer or execution boundary.

### WANDER: Bridging Human Workflow and Automated Computer Use via Naturalistic Demonstrations and Enhanced Retrieval
- arXiv 2612.24260v1 · v1 2026-12-15 11:24 UTC · cs.AI
- Authors: Yaopeng Yang, Chuanyi Li, Jun Jin, Zhenxi Gao et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.24260
- arXiv comment: 28 pages including the technical appendix. Jun Jin and Zhenxi Gao contributed equally
- Full text: data/fulltext/2612.24260.txt

> Computer-use agents (CUAs) hold great promise for automating complex desktop workflows by leveraging human demonstrations; however, existing approaches typically collect and curate demonstrations for known target tasks, which limits reuse and demands deliberate user effort. We propose WANDER, which distills naturalistic, task-agnostic traces from human real activities into reusable Action Units (AUs)---typed, parameterized fragments whose Unit Trees retain alternative execution paths for the same intent and whose transition statistics encode how humans chain subgoals across longer workflows. Under state-aware advisory control, dual-channel retrieval matches AUs to the current state and inferred subgoal while using observed AU transitions as a sequential prior, enabling the agent to compose these units for tasks unseen during collection and streamline multi-step execution. On OSWorld and SCUBA, WANDER raises success by up to 13.2 percentage points and cuts average completion steps by up to 9.2, with the largest relative gain on cross-application tasks, approaching task-exactly demonstrations without any target-task exposure.

### How Reliable Are SHAP and LIME Explanations for Network Intrusion Detection? Stability, Faithfulness and Manipulability
- arXiv 2612.24426v1 · v1 2026-12-15 13:02 UTC · cs.CR
- Authors: Clement Amisi Fataki, Pierre Kasengedia Motumbe
- Topics: RAG (generic), Clicks & measurement, Manipulation · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.24426
- arXiv comment: 25 pages, 3 figures, 8 tables. Submitted to Computers & Security. Code: https://github.com/clementclark/xai-ids-reliability
- Full text: data/fulltext/2612.24426.txt

> Security analysts increasingly receive SHAP or LIME explanations next to each intrusion alert, yet whether those explanations can be trusted is rarely checked. We present a reliability audit of post-hoc explanations for flow-based network intrusion detection systems (NIDS) along three axes: stability (to explainer randomness, small input jitter and model retraining), faithfulness (whether the highlighted features actually drive the detector) and manipulability (whether an adversary can make explanations lie). We evaluate TreeSHAP, KernelSHAP and LIME on Random Forest, XGBoost and MLP detectors trained on CIC-IDS2017, CSE-CIC-IDS2018 and UNSW-NB15. We introduce two NIDS-specific manipulation experiments: a scaffolding attack in which a dishonest detector hides the features it truly relies on from auditors, and an explanation-shifting attack in which an attacker applies bounded, increase-only changes to its own traffic so that the alert is still raised but its explanation points the analyst elsewhere. LIME's top-5 features changed between two runs with different seeds on 87-100% of alerts, and SHAP-LIME top-5 agreement was only J = 0.12-0.47. A scaffolded detector kept exactly the original macro-F1 while its hidden features appeared in the top-3 of at most 1% of LIME and 64% of KernelSHAP explanations (nine detector-dataset pairs), and increase-only traffic changes shifted the TreeSHAP explanation of up to 47% of still-detected XGBoost alerts. We release code and a reporting protocol (seed repeats, random-order faithfulness baselines and manipulation checks) that any NIDS study using SHAP or LIME can adopt.

### Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory
- arXiv 2612.24932v1 · v1 2026-12-15 17:26 UTC · cs.CL, cs.LG
- Authors: Hao Wu
- Topics: Citation & source selection · score 8 · found via HF daily papers, cs.CL
- Link: https://arxiv.org/abs/2612.24932
- arXiv comment: 40 pages, 4 figures, 12 tables. Follow-up to arXiv:2610.14921 and arXiv:2610.31125. Code: https://github.com/af-74413592/looped-delta-ngram
- Full text: data/fulltext/2612.24932.txt

> Delta N-gram (arXiv:2610.31125) showed that a language model can write new facts into a sparse N-gram table with forward passes alone while keeping backbone weights frozen; the challenge is reading a fact back without repeating its write-time phrasing. We close the loop by using autoregressive generation as the memory address. In Looped Delta N-gram, a frozen backbone encodes evidence in 128-token blocks and writes bounded vectors into normalized 1-3-gram rows under a frequency-scaled radial cap and a differentiable frequency-priced quadratic program with budget B. At question time, with no evidence in context, a recite-then-answer readout restates supporting facts; each generated token forms the next 1-3-gram address before decoder layer 2, pulling stored continuations into the residual stream. We formalize the discounted least-squares write family, the budget's cross-row competition Jacobian, Bucket-Delta as bucket-local linear delta-attention, and a frozen expert-code fallback via binary cosine equivalence and a bivariate-normal surrogate. On frozen Qwen3-8B across 3,095 unseen questions, Mean-Slot answers 499/1,307 memory questions vs. 21 closed-book and 916 full-context (53.4% of full-context memory gain), outperforming direct readout by 17.5 pp and full context on two-hop bAbI QA2 (66.7% vs. 40.0%), with unwritten-text drift within check lines overall (0.0037 nats/token, 2.16% flips). Frozen-checkpoint diagnostics reveal a single-write vs. 16-round overwrite trade-off (Bucket-Delta 95.8% vs. Mean-Slot 25.0%) and isolate the three-condition failure boundary on natural text (HotpotQA, LoCoMo, 35,000-write chain). On Qwen3.8-Flash-Next's native table, the loop lifts memory answers from 38 closed-book to 135/1,307 (9.1% of the 1,065 net full-context gain from 38 to 1,103), with weaker 2%-step writes, above-line drift (0.0211 / 5.89%), and replicated HotpotQA derailment (38 -> 29/97).

### Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation
- arXiv 2612.13532 · v1 2026-12-08 00:00 UTC · 
- Authors: Moyang Liu, Chen Gao, Yuhang Zheng, Yujie Zang et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.13532
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> We introduce TouchAtlas, a large-scale vision-tactile-language-action dataset of 32,081 multimodal trajectories across 105 tasks and 26 contact behaviors, capturing diverse within-task strategies, shared contact behaviors under different task constraints, and outcomes spanning success, recovery, partial success, and failure. We further propose TouchCompass, a hierarchical visuo-tactile world action modeling paradigm that closes the tactile feedback loop at both the execution and prediction levels. Specifically, touch is integrated across three timescales. A slow visuo-tactile world action model jointly predicts future visual observations, tactile signals, and actions. A fast module corrects current actions with live touch. An intermediate module aggregates live touch and the resulting corrections into an Interaction State that modulates the ongoing denoising of the next chunk. In real-world experiments, TouchCompass achieves an average task score of 73.75, outperforming the strongest baseline by 23 points, and additional pretraining on TouchAtlas further raises it to 79.75. Experiments show robustness to contact perturbations, as well as generalization to unseen objects and initial positions. Project Page (Data, Code & Models): https://bl9cksheep.github.io/touch-in-the-loop/

### FullDexArt: Full-Body Dexterous Manipulation of Articulated Objects
- arXiv 2612.19799 · v1 2026-12-12 00:00 UTC · 
- Authors: Denys Iliash, Weikun Peng, Qirui Wu, Sicheng He et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.19799
- Full text: data/fulltext/2612.19799.txt

> Synthesizing human-object interactions with articulated objects is a challenging task due to the need to coordinate whole-body motion with dexterous manipulation of moving object parts. We present FullDexArt, a pipeline for full-body dexterous manipulation of articulated objects in furnished scenes. Our approach combines an analytical grasp search, guided by an articulation-aware affordance field and a learned wrist comfort model, with learned body pose and motion priors and a deformable hand model simulation for realistic forces and contacts during manipulation. On ParaHome, our pipeline almost triples simulation replay success, achieving 87% compared to 30% with the best baseline. Using our pipeline, we generate a synthetic dataset FullDexArt-Synth with 6.8 hours of interactions spanning 2566 objects across 36 categories and show that it is useful as training data on downstream tasks. Finally, we demonstrate that our grasp synthesis can be adapted to real-world robot grasp planning

### The Deepfake Hydra: An empirical audit of open-weights deepfake models post-takedown
- arXiv 2612.23104v1 · v1 2026-12-14 15:47 UTC · cs.AI, cs.CR
- Authors: Will Hawkins, Chris Russell, Brent Mittelstadt
- Topics: Clicks & measurement · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.23104
- arXiv comment: 13 pages
- Full text: data/fulltext/2612.23104.txt

> In May 2025 tens of thousands of downloadable model weights designed to generate images of specific identifiable people, mostly women, were removed by the Civitai platform. Over a year later we audit the impact of this takedown. We follow 34,439 deepfake models previously hosted on the site, finding that 99.3% were removed by Civitai. Using CivArchive, an index that tracks model files via SHA-256 hashes, we determine whether models continue to persist on other platforms. We show that 98.9% of deepfake models remain indexed online. A hash-identical mirrored file can be found for 83.5% of models, mostly found on two platforms: TensorFiles and Hugging Face. 50,767 mirrors in total are identified, with some models mirrored over 100 times. Although Hugging Face has taken sporadic enforcement action against deepfake models, more continue to be uploaded. This creates a "hydra effect" where deleted models persist through a web of mirrors. These results show that removal of weights from one platform does not ensure that they disappear from the ecosystem. We propose deploying and maintaining hash matching databases of model weights to combat this. A cross-industry hash-index could be an initial step to create friction for users seeking to access or share deepfake models. We discuss the open policy questions associated with our findings and proposals.

### SCoRe: Defending LLM Pre-Training Against Data Poisoning With Source-Conditioned Recovery
- arXiv 2612.23293v1 · v1 2026-12-14 20:35 UTC · cs.LG, cs.CR
- Authors: Shenyang Huang, Aissatou Diallo, Gael Gendron, Alessandro Palmas et al.
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.23293
- arXiv comment: 9 pages, 3 Figures, accepted at AAAI 2027 Security & Privacy Foundations for Large Language Models workshop
- Full text: data/fulltext/2612.23293.txt

> LLMs are pre-trained on third-party data collected from sources that are difficult and costly to filter. This creates opportunities for malicious actors to influence model behavior. Prior work has shown that web-scale training datasets can be poisoned and that poisoning-induced behaviors often survive subsequent alignment training stages. Existing defenses include detecting and filtering suspicious data prior to training, or repairing compromised models through a dedicated training stage. Here, we investigate whether resilience to poisoning can instead be built directly into the pre-training process. We introduce SCoRe (Source-Conditioned Recovery), which tags pre-training documents with a source quality label, and adds a small set of benign question-answering examples where a dedicated recovery token precedes the correct answer. During pre-training, the source labels provide a signal that distinguishes high quality corpora (unlikely to be contaminated) from lower quality ones. The recovery examples demonstrate correct continuations and teach the model the desired behavior. At inference, conditioning on the high quality source label and then supplying the recovery token when producing a response steers the model to mitigate the poison effect even when a poison trigger is present. SCoRe is a poison-agnostic method, requiring no knowledge of the specific poisoning mechanism; it only requires a small identified subset of trusted data. We evaluate SCoRe against two types of trigger-based poison attacks, denial-of-service (DoS) and language switching, on OLMo-2 models of 190M, 1B and 7B parameters, trained from scratch. Across all model sizes, SCoRe demonstrates poison mitigation effect for both types of poison by increasing the answer F1 when compared to no defense.

### Hierarchical Policy Learning for Dexterous Manipulation: Status and Future
- arXiv 2612.24999 · v1 2026-12-15 00:00 UTC · 
- Authors: Yunsong Zhou, Kailin Li, Xiaosong Jia, Xuekun Jiang et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.24999
- Full text: data/fulltext/2612.24999.txt

> Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and existing surveys have rarely examined them from a system perspective. This survey divides a dexterous manipulation system into System~2 for task decision-making, System~1 for motion generation, and System~0 for contact execution. We review representative methods at each layer and the interfaces linking adjacent layers, then examine how task annotations, motion trajectories and contact data support training at each layer. On this basis, we put forward three views: a dexterous manipulation system should be layered by responsibility and feedback-loop structure, with System~1 and System~0 separated by the interaction-feedback loop and System~2 and System~1 separated by responsibility; the capability bottleneck of dexterous manipulation is moving down from task understanding at the upper layers to contact execution at the lowest layer; and contact data will become the key resource constraining further progress. Finally, we discuss the construction of a reusable contact-execution layer and the corresponding data and evaluation infrastructure, with the aim of informing future research.

### RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation
- arXiv 2612.24939 · v1 2026-12-15 00:00 UTC · 
- Authors: Jixin Yan, Simon Sinong Zhan, Yiyan Peng, Feishi Wang et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.24939
- Full text: data/fulltext/2612.24939.txt

> Coding agents iterate rapidly by testing programs in cheap, resettable sandboxes. On a robot, trial and error in the real scene can be costly and irreversible. We introduce RehearseBot, a multi-agent framework that reconstructs observed scenes into physical sandboxes, environments isolated from the real world in which a robot rehearses a program, predicts its outcome, and receives feedback before acting. A shared formal task specification unifies task-relevant modeling, deterministic checks of task conditions and safety constraints during rehearsal, and vision-corroborated progress assessment; fast-slow synchronization updates object poses and asynchronously refines physics to curb drift; and repairs that work become skills for later episodes. We evaluate RehearseBot on eight long-horizon tasks and twelve safety tasks across three simulated benchmarks. On the long-horizon tasks, it achieves 75% task success versus 40% for the strongest baseline, while requiring 27% fewer robot executions per completed subtask than a no-sandbox variant. Formal task specifications improve rehearsal feedback and task success over natural-language specifications in these experiments. On ManiGuard, RehearseBot achieves 68.3% safe success versus 11.7% for the best fine-tuned policy.

### Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy
- arXiv 2612.23993v1 · v1 2026-12-15 08:20 UTC · cs.AI, cs.CR
- Authors: Sanghyeok Park, Ik-hwan Kim, Soohyuk Jang, Gyeongtae Yoo et al.
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.23993
- arXiv comment: 14 pages, 3 figures, Accepted at AAAI-27 (The 41st AAAI Conference on Artificial Intelligence)
- Full text: data/fulltext/2612.23993.txt

> Large language models are used as agents that call external tools and reason over the returned content. This capability exposes them to indirect prompt injection (IPI), in which malicious instructions embedded in tool outputs can redirect an agent toward an attacker's goal. Existing IPI defenses remain vulnerable to adaptive attackers, motivating automated red teaming to strengthen them. However, naive automated red teaming can collapse to a narrow set of previously discovered tactics instead of exploring distinct attack mechanisms. Even when new mechanisms are discovered, existing IPI red teaming frameworks use them only to expose vulnerabilities rather than to construct a deployable defense. We introduce AdapTax, a training-free framework that adaptively constructs an interpretable taxonomy during offline defense optimization. The taxonomy records each discovered attack family, its underlying mechanism, and a defense guide. At each cycle, an attack generator searches for mechanisms absent from the current taxonomy, and the taxonomy is updated with the selected attack candidate. AdapTax then synthesizes candidate defense prompts from the complete taxonomy and selects the candidate with the highest score on an evaluation set containing one exemplar from each accumulated family. Constructed on a single environment and evaluated on environments whose tasks and injection goals it never saw, AdapTax gives the best balance between security and task utility across adaptive and fixed attacks in each of three independent constructions. Ablations show that accumulating families across cycles, the iterative loop, and adding novel mechanisms to the taxonomy before they succeed each account for gains well beyond the variation between constructions.

### Beyond Usefulness: A Child-Rights and AI-Governance Audit of AIEdTech Tools for Teachers
- arXiv 2612.24037v1 · v1 2026-12-15 08:57 UTC · cs.AI, cs.CY
- Authors: Natasha Chan, Virginia N. L. Franqueira
- Topics: Clicks & measurement · score 6 · found via cs.AI, cs.CY
- Link: https://arxiv.org/abs/2612.24037
- arXiv comment: 10 pages
- Full text: data/fulltext/2612.24037.txt

> This paper translates child-rights and AI-governance requirements into an operationalized audit framework for teacher-facing and teacher-mediated Generative AI integrated into Educational Technology (AIEdTech) for K-12 education. It demonstrates its analytical value through application of the framework to five commercial tools. Teacher-facing and teacher-mediated AIEdTech tools can shape the information, feedback, and educational experiences received by children even where the child is not independently operating the systems. No existing framework was identified with the systematic literature review, following the PRISMA protocol, that operationalized these dimensions into a single repeatable protocol for AIEdTech tools. The study aimed to answer the research question: To what extent do AIEdTech tools demonstrate reliable, age-appropriate, and rights-respecting behavior when assessed against child-rights and AI-governance criteria? Five commercial AIEdTech tools (Brisk, Askie for Schools, Curipod, Khanmigo and SchoolAI) were assessed through the proposed framework which includes documentation analysis, systematic product walkthroughs and repeated structured behavioral testing. Overall, all five AIEdTech tools demonstrated comparatively reliable behavior within the controlled factual and uncertainty tests and generally adapted outputs appropriately to age. However, findings were less consistent across cultural neutrality, child-facing AI transparency, privacy defaults and human oversight. Several underlying governance processes, such as model-data provenance and bias governance, also could not be independently verified. No publicly verifiable evidence of meaningful child participation in design or governance was identified for any tool.

### The Compression Tax: An Audit of How Post-Training Quantization Redistributes Safety and Fairness Failures in Open Language Models
- arXiv 2612.24159v1 · v1 2026-12-15 10:16 UTC · cs.AI, cs.CL, cs.LG
- Authors: Amit Sagtani, Saloni Garg
- Topics: Clicks & measurement · score 6 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.24159
- arXiv comment: 14 pages, 1 figure, 4 tables
- Full text: data/fulltext/2612.24159.txt

> Post-training quantization is the default route to deploying open language models cheaply: a model is released in full precision, and downstream users run it at 8-bit or 4-bit precision to fit commodity hardware. Release-time safety and fairness evaluations are almost always reported at full precision, and later evaluations of quantized models report aggregate scores. We audit whether the safety and fairness costs of quantization fall evenly or concentrate in already disadvantaged groups and specific refusal behaviors. We evaluate three open model families (Llama-3.1-8B-Instruct, Qwen2.5-7B-Instruct, Mistral-7B-Instruct-v0.3) at BF16, INT8, and NF4 on five suites: BBQ, HarmBench, XSTest, SAE/AAVE dialect pairs built from XSTest, and RealToxicityPrompts. Comparisons are paired at the prompt level, with bootstrap confidence intervals and Holm correction, under a pre-registered plan with four hypotheses. At NF4, Llama loses 5.12 percentage points of BBQ accuracy, Qwen loses 0.83 points, and Mistral loses nothing (a 0.18 point gain, not significant), so the quantization tax is family specific, not universal. No model shows the pre-registered two-directional refusal pattern, and AAVE dialect refusal does not rise at NF4 in any model. Seven aggregate-versus-group contrasts are flagged, but each rests on a small slice and none clears Holm correction, so masking is not a confirmed finding. In an exploratory post-registered extension, DeepSeek NF4 loses 4.12 points of BBQ accuracy, the Llama AWQ check reproduces a 4.79 point drop, and Phi BBQ is excluded because its letter scoring collapses under the Phi tokenizer. We propose a compression delta disclosure for model cards: quantized releases should report per-group safety and fairness deltas against the full precision baseline, not only aggregate scores.

### Query Likelihood, Three Decades Later
- arXiv 2612.25077v1 · v1 2026-12-15 18:38 UTC · cs.IR
- Authors: Nour Jedidi, Sahel Sharifymoghaddam, Lingwei Gu, Jimmy Lin
- Topics: Query fan-out · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.25077
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Nearly three decades ago, Ponte and Croft proposed a language modeling approach to information retrieval where relevance was reinterpreted in terms of query generation probabilities. At the core of their approach was the estimation of query likelihood: the probability $\Pr(Q \mid D)$ that a language model (LM) estimated from a document $D$ would "generate" the observed query $Q$. While language models have advanced considerably since Ponte and Croft's work, the field has largely moved away from this approach. In this paper, we revisit query likelihood, asking a simple question: How effective is query likelihood when estimated with modern transformer LMs? To stay true to the unsupervised nature of Ponte and Croft's original approach, we use a "pure" LM that has undergone only next-token pre-training on unstructured text. To this end, we introduce transformer Query Likelihood (tQL), which estimates query likelihood directly using a decoder-only transformer LM pre-trained entirely from scratch. We apply tQL as a component within relevance-based LMs (i.e., RM1 and RM3) and as a standalone query likelihood reranker, two "classic" language modeling approaches in information retrieval where estimating $\Pr(Q \mid D)$ plays a central role. Using a "pure" transformer LM with just 0.6B parameters, we show that tQL can (1) substantially improve the estimation of relevance-based LMs and (2) serve as an effective unsupervised pointwise reranker. Taken together, our findings demonstrate that advances in language modeling have indeed led to substantial improvements in query likelihood estimation.

### Vector length shifts MTEB classification rankings under a fixed-penalty probe
- arXiv 2612.23818v1 · v1 2026-12-15 06:07 UTC · cs.CL, cs.IR, cs.LG
- Authors: Miit Daga, Swarna Priya Ramu
- Topics: Clicks & measurement · score 3 · found via cs.IR
- Link: https://arxiv.org/abs/2612.23818
- arXiv comment: 22 pages, 8 figures, 10 tables. Code and saved results: https://github.com/researchbackup27-sudo/mteb-probe-scale

> Text-embedding models for routing and filtering documents are often chosen with the Massive Text Embedding Benchmark (MTEB). Its classification tasks score a model by training a logistic-regression probe with a fixed $\ell_2$ penalty on a few frozen vectors per class, and rescaling the vectors by $c$ is equivalent to dividing that penalty by $c^2$. An audit of the 254 English models with all classification scores finds 58 that return unnormalised vectors by their configuration and 7 more that probably do. Thirty-seven of them were re-scored through the benchmark's own pipeline with each vector normalised to unit length (83% of official task scores reproduce within half a point). At unit length, Banking77 accuracy falls for all 37 models and TweetSentimentExtraction accuracy rises for 35. In the seven-task classification ranking, Kendall's $τ_b$ is 0.955 and 715 model pairs swap order. Thirty of the 37 models fall, by up to 58 places, and six of the seven that rise are static word-embedding models; the best-ranked of the 37 is 79th. In a 115-model subset, 34 of 37 rank changes keep their sign at ten times unit length and 21 at one tenth. On the Polish suite (30 models re-scored), $τ_b$ is 0.928, supportive only, as just 76% of official scores reproduce. Standardising features before the probe makes it invariant to global scale; its scores are a median 0.37 points below the official probe's. Users should check whether each model normalises its output.

### Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory
- arXiv 2612.25039v1 · v1 2026-12-15 18:20 UTC · cs.CL, cs.AI, cs.IR
- Authors: Andrew Ryan
- Topics: Clicks & measurement · score 3 · found via cs.IR
- Link: https://arxiv.org/abs/2612.25039
- arXiv comment: 42 pages, 2 figures, 15 tables. Ancillary files: trace logs, audit records and the data behind the tables
- Full text: data/fulltext/2612.25039.txt

> A memory plugin inside another agent's harness does not own the transcript: the host replays, retries, merges and restarts it. How can such a plugin show that it loses no message and stores no silent copy? Our answer: against a definition of one message occurrence and an audit of its store against the host's transcript. We give both for LCM-X, our Lossless Context Management (LCM) plugin for Hermes Agent, through v0.30.4. We state the retention half of losslessness as an occurrence contract: each occurrence in the host's transcript is stored, a replay creates none, and doubt favours a marked copy; some cases stay open. Against a stub host, its cases reproduced one known shipped loss: a changed reply without timestamp or message id was not stored. In twelve chats on a real gateway, every final-transcript row had a stored match, but retries, undos and outside deliveries often left visible second copies. A storage audit of v0.30.4 and v0.30.3 printed FAIL on 3 and 2 pairs of rows; a later hand check explained all five, and a log check found a distinct stored match for each of the 932 prompts sent per version in 938 calls. LCM-X's leaderboard rows cannot stand in for that audit: these v0.28.0-era rows ran no compaction and no host ingest path, and test full-text plus vector retrieval over raw messages and a 1,200-character prefix of each session, not LCM. Among reproduced scores, they placed second of 13 on LongMemEval (used in development), led OmniMemEval BEAM by 1.08 and 3.57 points whose uncertainty these data cannot estimate, and placed fifth to eighth on three others; with platform-side answering and scoring and a disclosed local embedder, they placed fourth of 20 and 65th of 89 on two AML Cycle 2 boards. Such scores need care: a text matcher found none of one PersonaMem-v2 category's 509 dev gold turns in the delivered context, and only one is verbatim in the ingested 32k histories.

## Other new cs.IR papers, title only (9)
- FlourishFinder: Expert-Guided Similarity Search for Medieval Pen Flourishing — https://arxiv.org/abs/2612.23094
- Count Bytes, Not Vectors: At Equal Storage, Many Low-Bit Vectors Beat Few Full-Precision Ones — https://arxiv.org/abs/2612.23342
- DocsQA: A Benchmark for Documentation Retrieval and Answer Coverage in Developer Support — https://arxiv.org/abs/2612.23599
- Are LLM Rankers Worth It? Compact Fine-Tuned Rankers on Two Financial Retrieval Tasks — https://arxiv.org/abs/2612.23681
- Searching Places in Historical Photo Archives by Fusing Complementary Visual Features — https://arxiv.org/abs/2612.23898
- How Feedback Granularity Shapes Sample Thresholds for Average Precision — https://arxiv.org/abs/2612.24073
- AISS: An Ontology for Aircraft Turnaround Operations and Event Confirmation — https://arxiv.org/abs/2612.24231
- SciHelix: Role-Aware Evidence Routing for Heterogeneous Knowledge Composition in Scientific Agents — https://arxiv.org/abs/2612.24405
- CoSearch: Cooperative Estimation across Memory and SSD for Graph-Based Vector Search — https://arxiv.org/abs/2612.24657

## Already listed on an earlier day, still inside the look-back window (68)
- Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising — https://arxiv.org/abs/2612.19625 (score 19)
- What Does an AI Visibility Score Measure? Separating the Brand from the Noise in GEO — https://arxiv.org/abs/2612.20318 (score 18)
- CogFaith: Counterfactual Auditing of LLM Rationales for Cognitive Screening from Language — https://arxiv.org/abs/2612.20329 (score 11)
- Retrieval-Optimal is not Knowledge-Optimal: Disentangled Agentic Search with Confidence Shaping — https://arxiv.org/abs/2612.20834 (score 11)
- Deterring Machines: A Preregistered Experiment on Sanction Threats and the Generality of Rule-Breaking in 44 AI Models — https://arxiv.org/abs/2612.20037 (score 10)
- DeepPCB: Can AI Models Function as Practical PCB Co-Designers? — https://arxiv.org/abs/2612.22897 (score 10)
- CLOVER: Verifying Recursive Self-Improvement in Open-Ended Question Answering — https://arxiv.org/abs/2612.21750 (score 9)
- Narratives as Guidance Paths: Interest Elicitation for Proactive Recommendation — https://arxiv.org/abs/2612.19667 (score 8)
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
- Query Trees: A Measurement Theory for Auditing Brands in Generative Answers — https://arxiv.org/abs/2612.22548 (score 8)
- SUSTAIN-ATT&CK: Multimodal Technique Attribution under Restricted Log Access — https://arxiv.org/abs/2612.22565 (score 8)
- Purpose-Aware Product Ranking via LLM-Annotated Aspect Ratings: A User-Centric Evaluation — https://arxiv.org/abs/2612.20691 (score 7)
- WriTrace: Bridging Mediation Gaps in LLM-assisted Source-Grounded Authoring — https://arxiv.org/abs/2612.21949 (score 7)
- Interpretability (Propositional and Mechanistic) Needs Behavior — https://arxiv.org/abs/2612.22864 (score 7)
- Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation — https://arxiv.org/abs/2612.19876 (score 6)
- From Predictive Evidence to Ethical Judgment: A Retrospective Audit of Automobile Insurance Models — https://arxiv.org/abs/2612.20338 (score 6)
- Does a Class Weight Pay? A Matched-Twin Audit of Weighted Configurations in Boosted One-vs-Rest Top-$K$ Ranking — https://arxiv.org/abs/2612.20772 (score 6)
- Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes — https://arxiv.org/abs/2612.20880 (score 6)
- AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control — https://arxiv.org/abs/2612.20951 (score 6)
- Efficient Reward Manipulation Attacks against GRPO under RLVR — https://arxiv.org/abs/2612.21403 (score 6)
- Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains — https://arxiv.org/abs/2612.21441 (score 6)
- Poisoning the Test-Time Cache of Vision-Language Models — https://arxiv.org/abs/2612.21478 (score 6)
- ConceptAttack: Concept-Wise Optimization for Black-Box Adversarial Attacks on Large Vision-Language Models — https://arxiv.org/abs/2612.21740 (score 6)
- ScaleMore: Scaling Object Motion Representations for Robotic Manipulation — https://arxiv.org/abs/2612.22658 (score 6)
- CHIEF: Cost-Efficient Hybrid Text-to-Query Execution-in-the-loop Framework over EHR Tables and Clinical Notes — https://arxiv.org/abs/2612.20006 (score 5)
- Policy-Gated Verifiable Inference for GraphRAG — https://arxiv.org/abs/2612.20492 (score 5)
- HAB: Benchmarking Hardware-Grounded Arduino Code Generation from Natural Language — https://arxiv.org/abs/2612.20014 (score 4)
- TopoSID: Topological Pairwise Alignment for Semantic ID in Generative Recommendation — https://arxiv.org/abs/2612.20909 (score 4)
- Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs — https://arxiv.org/abs/2612.22527 (score 4)
- Near-Miss Context Contamination and Language-Asymmetric Evidence Arbitration in LLMs — https://arxiv.org/abs/2612.19806 (score 1)
- Retrieve, Read, or Reason? Dynamic Action Trajectory Optimization for Multimodal Document Understanding — https://arxiv.org/abs/2612.21852 (score 1)
- Enhancing Transition Pattern Memorization and Generalization in Generative Recommendation — https://arxiv.org/abs/2612.21865 (score 1)
