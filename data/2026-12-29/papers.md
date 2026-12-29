# Paper candidates — 2026-12-29 (IST)

Generated 2026-12-29 08:23 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 35 new topic matches · 17 other new cs.IR · 11 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (35), highest score first

### What Stays the Same in Generative Search? A 103-Day Study of Answer Content, Entity Rankings, and Cited Sources
- arXiv 2612.42011v1 · v1 2026-12-25 10:00 UTC · cs.IR
- Authors: Ruoyi Song
- Topics: GEO/AEO, Citation & source selection · score 18 · found via cs.IR
- Link: https://arxiv.org/abs/2612.42011
- arXiv comment: 49 pages, 21 figures, 51 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Suppose two answers a week apart list the same ten singers in exactly the same order. How informative is that agreement if two lists drawn at random from the same pool of answers often agree just as closely? We followed DeepSeek, Qwen, and Tencent Yuanbao for 103 days, scheduling eight observations per day for each of 12 fixed Chinese prompts. Screening retained 27,304 responses, including 27,303 at scheduled times. We compared answer features across time lags and calendar windows. On all three platforms, the overlap between sets of contiguous 12-character strings was lower at four weeks than at one week. The pattern held whether we compared responses from a common start or worked backward from a common endpoint. Across 1,823 common starts for list prompts, entity overlap fell from 59.9% at 3 hours to 56.2% at 28 days, the probability of a change in the first listed item rose from 36.3% to 52.0%, and cited URL overlap fell from 28.4% to 7.9%. We examined pairs where both responses cited the same retrospective and each contained one complete, numbered top-ten list. Of 210 DeepSeek pairs a week apart, 205 listed all ten singers in the same order (97.62%), against 97.64% expected under independent draws from the two marginal distributions. In 42 of 148 Qwen pairs (28.38%), only one response matched wording from the article excerpt. Independent draws from the full period predicted a switch rate of 49.68%. Restricting alternative endpoints to within seven days of the actual endpoint yielded observed and expected switch rates of 28.57% and 28.72% across 147 eligible pairs. High repetition rates can reflect either a dominant ordering or the concentration of particular wording within a short window. Interpreting stability requires specifying what is compared, how far apart observations are, and which dates define the baseline.

### Don't Summarize, Tether: Breaking Epistemic Decoupling in Long-Horizon Search Agent
- arXiv 2612.44278v1 · v1 2026-12-28 05:34 UTC · cs.AI
- Authors: Fengyuan Ran, Chao Yang, Ziyan Yang, Haoyu Yao et al.
- Topics: Citation & source selection, Query fan-out, Agents · score 18 · found via cs.AI
- Link: https://arxiv.org/abs/2612.44278
- Full text: data/fulltext/2612.44278.txt

> Long-horizon search agents must synthesize evidence across documents within bounded context windows, where eviction can remove decisioncritical details. Revisiting trajectories across existing paradigms, we find that agents can answer correctly while losing supporting evidence or retrieve the correct documents while answering incorrectly. We term this disconnect epistemic decoupling and identify two underlying failure modes. Evidence evaporation occurs when lossy summarization discards source qualifiers, while hypothesis contamination occurs when unscoped histories carry stale judgments across candidate switches. We propose TETHER, an evidence-tethered framework that preserves access to source evidence after eviction while confining judgments to the active candidate. SourceAnchored Evidence Views (SAEV) separates active evidence from persistent pointers to verified spans, enabling exact recovery of evicted passages. CandidateScoped State Updates (CSSU) binds the verification state to the active candidate, resetting stale assessments and citations upon candidate switches. Across three benchmarks and two backbones, TETHER outperforms seven baselines in both accuracy and evidence grounding. On DeepSeek-V4.1-Flash, it surpasses the strongest respective baselines by 32.99 percentage points in BrowseComp-Plus accuracy and 20.35 points in MuSiQue-Ans support F1, with ablations confirming post-eviction recovery and zero stale-pointer leakage.

### The Company You Keep: Modeling Product Context for Search Advertising Image Generation
- arXiv 2612.44931v1 · v1 2026-12-28 14:38 UTC · cs.CV, cs.IR
- Authors: Wenhong Huang, Weizhen Wang, Wei Feng, Ke Cao et al.
- Topics: Brand/product recommendation, Clicks & measurement, Ads · score 15 · found via cs.IR
- Link: https://arxiv.org/abs/2612.44931
- arXiv comment: AAAI 2027
- Full text: data/fulltext/2612.44931.txt

> In e-commerce search systems, an advertising image is displayed alongside competing products-the company it keeps, yet existing methods generate ad images from the target product alone, ignoring contextual impact. We formulate a context-aware advertising image generation paradigm for e-commerce search, where historically co-displayed products are aggregated to represent the target product's potential competitive environment and guide image generation. Our framework first introduces a Context Modeling Module that models multimodal context information, predicts target-dependent relevance scores to reweight and denoise multimodal context features, encodes interactions into a context memory, and queries the memory with the target product to extract target-specific competitive features. These features are then processed by a Context Comparative Strategist, specialized through supervised fine-tuning to make two context-conditioned decisions: (i) determining a semantic plan for image generation, and (ii) predicting the click-through rate ranking of generated rollouts. The semantic plan is decoded into an advertising image by a diffusion decoder, while the predicted ranking is converted into relative rewards for Group Relative Policy Optimization to generate images with higher expected click-through rates. We further construct ContextAd, the first large-scale search-context advertising dataset, containing more than 7 million target-context associations and 22 million click records. Extensive offline and online evaluations demonstrate the effectiveness of the proposed paradigm for reward learning and ad image generation for e-commerce search.

### Decision Models in Web Crawling: A Case Study on Low-Resource Languages
- arXiv 2612.43458v1 · v1 2026-12-27 11:19 UTC · cs.CL, cs.IR
- Authors: Michael Dinzinger, Kanishka Ghosh Dastidar, Michael Granitzer
- Topics: GEO/AEO, Crawl · score 13 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.43458
- arXiv comment: 8 pages, 4 figures, 2 tables
- Full text: data/fulltext/2612.43458.txt

> Decision models, also called System 1 models, return a calibrated probability for a typed question about a text, and they are increasingly used for zero-shot classification and ranking. A focused crawler faces such a question for every link it finds: does this link lead to a page that we want? We study where and why general decision models help a focused crawler for low-resource languages, and what a cheap link scorer misses. Web texts in these languages sit on a few small sites, mostly among pages in larger languages (on the Lezgian sites in our study, 7,347 of 54,351 pages are in Lezgian), and no data exist to train a link scorer. On GlotCrawl-60, our new web snapshots of sites in 60 languages, all crawlers replay the same crawl from the same seed URLs with the same request budget. On 40 test languages, the commercial decision model Jev finds 1.38 times as many target-language pages as a breadth-first (BFS) crawler and the open-weights Perplexity Decider 1.34 times, but a small zero-shot scorer that learns from its own fetches comes close with 1.33 times. A link-level analysis shows where the decision models gain: they rank links much better when the link address carries no code of the language and the link text is not in the language, where the cheap scorer has no direct signal. Most of their lead in harvest is a head start in the first tenth of the crawl, before the cheap scorer has learned from its fetches; after that, both find new pages at about the same rate. In the replay, each extra page that Jev finds costs about $0.002 in model fees. On a live crawl of five languages, the BFS crawler and the learning scorer reach 0.85 times the pages that the replay predicts (geometric mean), and the gain of the learning scorer over BFS is as large as in the replay (2.17 against 2.22 times), but on one language the order of the two crawlers reverses.

### Zero-Click News: How Evolving Search Interfaces Shape News Seeking
- arXiv 2612.44610v1 · v1 2026-12-28 10:25 UTC · cs.HC
- Authors: Alisa Rieger, Ardelia Christina, Vitalii Hirak, Stefan Dietze et al.
- Topics: GEO/AEO, Clicks & measurement · score 11 · found via cs.HC, search abs:"AI overviews"
- Link: https://arxiv.org/abs/2612.44610
- arXiv comment: to be published in Proceedings of the 2027 ACM SIGIR Conference on Human Information Interaction and Retrieval (CHIIR)
- Full text: data/fulltext/2612.44610.txt

> The evolution of search engine interfaces and functions, especially the increasing integration of Large Language Models (LLMs), reshapes how users access, engage with, and make sense of information. This study investigates how interactions with news-related information are affected, where shifts in information behavior can have substantial downstream effects on public discourse and democratic processes. We conducted a preregistered, crowdsourcing user study (N = 367), asking participants to engage with information on a current news topics to write an assessment of it for a friend, who values their perspective. For that, they had access to either ten-blue-links (ranked search results only), advanced-features (ranked search results and features like top stories and AI overviews), or AI mode search (chat-based with text output and links to sources). We did not find evidence for tool differences in immediate search outcomes (i.e., concept coverage, critical reasoning, reception by others, and uncertainty perception). However, exploratory insights suggest variance across topics and interactions between information access tools and participants' prior topic understanding, as well as their engagement with the task, which warrant further investigation. Additionally, we found a very high proportion of zero-click searches in the AI mode condition (86%), where participants only engaged with the generated output and did not click on any links to external sources. We discuss the distinct responsibility this highlights for search engines that offer LLM-driven features for news-related queries.

### When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation
- arXiv 2612.44930v1 · v1 2026-12-28 14:37 UTC · cs.CV, cs.IR
- Authors: Wenhong Huang, Shen Zhang, Jiahao Fan, Weizhen Wang et al.
- Topics: Clicks & measurement, Ads · score 11 · found via cs.IR
- Link: https://arxiv.org/abs/2612.44930
- arXiv comment: AAAI 2027
- Full text: data/fulltext/2612.44930.txt

> Multimodal advertisement generation aims to synthesize coordinated and user-engaging advertisement image-title pairs. However, existing decoupled paradigms often suffer from limited multimodal synergy and unimodal reward bias. Motivated by the insight that images speak with titles, we propose CoDiA, the first Cooperative Diffusion-Autoregressive paradigm for generating high-CTR image-text advertisements. Within this paradigm, an autoregressive semantic planner (AR planner) jointly predicts advertisement titles and visual priors, organizing textual messages and visual semantics within a shared multimodal perception space. These semantic signals then condition a diffusion-based visual renderer (DM renderer) to synthesize semantically aligned, high-fidelity advertisement images. To enhance multimodal synergy, we introduce Self-Evaluation Coordination (SEC). It reuses the AR planner to self-assess the coordination quality of the generated title and visual priors, and revises suboptimal plans before image synthesis, thereby avoiding costly post-rendering correction. Furthermore, to mitigate unimodal reward bias, we directly model reduced-bias click-through rate (CTR) feedback from image-title pairs, and develop Multimodal Group Relative Policy Optimization (MGRPO) to jointly optimize the AR planner and DM renderer toward user preferences. Additionally, we construct MAd, a large-scale Multimodal Advertisement dataset tailored for high-CTR advertisements, covering over 3.27 million advertisement image-title pairs and 351 million real user interactions. Offline and online experiments show that CoDiA achieves state-of-the-art multimodal generation quality and real-world advertisement effectiveness.

### Geo-Scenic Affect Coding: A Music Recommendation Method That Estimates the Atmosphere of a Scene from Location and Time
- arXiv 2612.41899v1 · v1 2026-12-25 07:50 UTC · cs.HC, cs.IR, cs.MM
- Authors: Riku Hayashi, Asako Uraki, Yusuke Takahashi
- Topics: GEO/AEO · score 10 · found via cs.HC, cs.IR
- Link: https://arxiv.org/abs/2612.41899
- arXiv comment: 6 pages, 3 figures, 5 tables. Accepted at IIAI AAI 2026-Winter (SCAI 2026-Winter)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> People sense the atmosphere of a time and place from its landscape, weather, time of day, and season and imagine music that fits it. However, current maps mostly hold static attributes, making it difficult to quantify the dynamically changing atmosphere and link it to music. We propose Geo-Scenic Affect Coding, a music recommendation method that estimates the atmosphere of a scene from location and time alone through five maps: 1) constructing a scene of landscape, weather, time of day, and season from a landscape map and weather data; 2) placing the scene on the pleasure-arousal plane based on the affective quality of places; 3) computing the strengths of Hevner's eight adjective clusters placed on the same plane; 4) generating a target point in a space of Hevner's musical elements; and 5) selecting the song closest to the target point among songs represented by audio-extracted musical elements. In a 12-participant evaluation, songs selected by the method were judged to fit more often than those from the reversed scene direction (61% vs. 29%), indicating that the estimated direction agrees with human judgments, whereas the difference from random selection (51%) was not significant; improving song selection remains future work.

### Dr. Scout: Teaching Self-Evolving Search Agents Where to Search Next
- arXiv 2612.42089v1 · v1 2026-12-25 12:12 UTC · cs.AI
- Authors: Zhongan Wang, Zhenglin Zhou, Zhiliang Wu, Kun Li et al.
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.42089
- arXiv comment: 11 pages, 5 figures, 7 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Self-evolving search agents generate their own training questions and often use a solver's failures to decide what to ask, but seldom to teach it where to search next. We introduce Dr. Scout, a self-evolving framework in which one reference answer supervises many follow-up searches. It constructs questions directly from raw Wikipedia text without a knowledge graph or trained proposer, and trains the solver with reinforcement learning to find its own evidence. When an attempt fails, the solver uses scouting: it returns to its search history, proposes several alternative queries in one pass, and explores each in an isolated branch. Successful branches yield teacher-free demonstrations whose supervision begins at the revised turn. Correct and incorrect branches also train a verifier for use at test time. Across four shared backbones, greedy Dr. Scout outperforms the recent self-evolving agent Dr. Free by 2.0 exact-match points on average, with gains concentrated on multi-hop questions. Learning from corrections can improve accuracy beyond the same amount of reinforcement learning alone, showing that a solver's own failures can teach it where to search. At test time, the verifier chooses which questions to revisit and which answers to return, adding a further 2.4 points on average across all six backbones.

### What Makes Robot Motion Hesitant? Producing and Perceiving Hesitancy in Robotic Manipulators
- arXiv 2612.43010v1 · v1 2026-12-26 20:05 UTC · cs.RO, cs.HC
- Authors: Srikrishna Bangalore Raghu, Anna Soukhovei, Divya Sai Sindhuja Vankineni, Alessandro Roncone
- Topics: Citation & source selection, Manipulation · score 10 · found via cs.HC
- Link: https://arxiv.org/abs/2612.43010
- arXiv comment: Accepted for publication at the 2027ACM/IEEE International Conference on Human-Robot Interaction (HRI '27). 10 Pages, 6 Figures
- Full text: data/fulltext/2612.43010.txt

> In human-robot collaboration scenarios, how a robot moves can be as informative as what it is doing. When a robot is unsure whether it can succeed at its task, its motion can be shaped to convey hesitancy. Prior work has asked which individual quantities of a fixed robot motion or template shift perceived hesitancy. This paper asks which quantities change, and how, when motion is primarily produced to express a commanded level of hesitancy. In a kinesthetic teaching study, eleven trained dancers taught a manipulator 66 free-form targeted trajectories at three hesitancy levels (i.e., slight, significant, and extreme). Analyzing the data via end-effector descriptors spanning geometry, timing, smoothness, and amplitude, we see that a higher level is produced as a longer and more circuitous reach with more retreats, while peak speed and acceleration show no detectable change. Learned decoders identify the commanded level for unseen dancers (kappa = 0.76), but they do not exceed a rule based on the duration of the motion alone. In an in-person study, 33 unprimed observers attributed hesitancy to these motions and almost never to the direct, non-hesitant motion at its original speed. However, a slowed direct motion drew similar attributions, and only the extreme level exceeded it. Once primed, the observers decoded the level above chance, although less accurately than the duration rule, and they rated hesitant motion higher than direct motion slowed to the same duration. These results suggest a design hypothesis for generating hesitant motion, in which elapsed time sets the level and a circuitous, retreating path is a candidate cue that separates hesitancy from mere slowness.

### Will This Answer Survive More Search? Forecasting Evidence Fragility in Generative Search
- arXiv 2612.44877v1 · v1 2026-12-28 14:01 UTC · cs.IR
- Authors: Xingfu Zhou, Pengfei Wang
- Topics: GEO/AEO · score 10 · found via cs.IR
- Link: https://arxiv.org/abs/2612.44877
- arXiv comment: Accepted at AAAI 2027. 9 pages, 4 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Generative search answers questions from a handful of top-ranked pages, implicitly treating the retrieved context as sufficient evidence. Yet Web evidence is a selected view: query wording, ranking, duplication, and source accessibility determine what becomes visible. We formulate directional evidence fragility forecasting: from the current answer and evidence prefix, predict whether, when, and in which correctness direction the verdict will first flip within a fixed further-search budget. EvidenceSurvivalBench contains 1,200 news and scientific claims as cumulative provenance-root trajectories, plus a 120-claim live-Web stress-test collection. The evidence-only SIEVE-root forecaster collapses derivative pages into provenance roots and combines the stance composition of independent roots with prior-prefix verdict instability in a landmark competing-risk model. For resource allocation, SIEVE-Guard fuses this evidence forecast with reported confidence. On a frozen untouched confirmation, SIEVE-root improves directional macro-AUROC over self-confidence by .0387 (claim-clustered 95% CI [.0171, .0645]), with gains for four of five generators and lower exact-time NLL. At a fixed 60% admission budget, SIEVE-Guard discovers 89.6% of future flips, compared with 80.7% for confidence-based control. SIEVE-Guard therefore turns answer stability into a falsifiable, actionable forecast: whether the current answer will survive more search.

### What the Explanation Gives Away: Measuring Disclosure in Alert-Attached Attributions for IoT Intrusion Detection
- arXiv 2612.41728v1 · v1 2026-12-25 03:57 UTC · cs.CR
- Authors: Abdurrahman Tolay
- Topics: Citation & source selection · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.41728
- Full text: data/fulltext/2612.41728.txt

> An explanation attached to an IoT intrusion alert can disclose which device produced the traffic, and shrinking the payload does not prevent it. With random forest recipients on N-BaIoT, a 16-byte release of the attribution vector identifies the originating device with a balanced accuracy of 0.771-0.834, against 0.856-0.927 for the 462-byte full reference and 0.217-0.218 for the attack class alone. Payload minimization is therefore not a disclosure control for alert streams crossing a trust boundary. The study measures what alert-attached attributions give away under three recipient access conditions, using serialized payloads, disjoint acquisition and evaluation cohorts, matched information-access controls and paired uncertainty estimates. CICIoT2023 fails the unchanged detector-quality gate after one bounded redesign, leaving N-BaIoT and TON_IoT for primary disclosure assessment. A reduced, single-seed secondary experiment pairs a multilayer perceptron with KernelSHAP and reproduces the known-device result. Full-payload membership area under the receiver operating characteristic (ROC) curve (AUC) ranges from 0.490 to 0.511 across primary corpora and recipients, and paired increment intervals do not establish practical equivalence. Reconstruction and surrogate outcomes require interpretation alongside scale instability, numerical failures and matched baselines. No tested policy meets the joint utility and known-device increment criteria across primary seeds for the logistic or random forest recipient. A release assessment must name the protected information and the recipient's access. Short payloads and weak observed membership inference do not establish confidentiality, while agreement with a triage proxy does not establish operational usefulness.

### StePO: Step-Controlled Structural Evolution and Causal Attribution for Task-Level Prompt Optimization
- arXiv 2612.41747v1 · v1 2026-12-25 04:21 UTC · cs.AI
- Authors: Shanshan Li, Zixin Ding, Xinru Zhang, Ming Yi et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.41747
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Automatic prompt optimizers decide each edit by asking a language model whether it will help. We study this loop in a regime it was not built for: a 55k-character system prompt that controls a text-to-image planner, where one evaluation renders hundreds of images, several metrics trade off against one another, and failures stem from how the prompt is organized rather than from any single sentence. We find that in this regime evaluation is slow, noisy and costly, and that over successive rounds accumulated edits bloat the prompt with redundant and contradictory rules. Motivated by this, we introduce Step-Controlled Prompt Optimization (StePO), a training-free optimizer in which every decision---how far to edit, which structural moves to allow, which spans to keep, and what to compress---is driven by measured outcomes. Although developed in this demanding setting, StePO is a general method for any task-level prompt optimization problem. On LeadGrid, our internal benchmark for nine-panel ads, StePO is state of the art among the baselines and outperforms a coding agent with full access to the training artifacts. On ViStoryBench, it raises character-match count from 30.2 to 73.6, ahead of GEPA under the same budget. On BBH, it reaches 94.47% macro accuracy across 27 tasks, ahead of all baselines. It also cuts the LeadGrid prompt by 37% at no cost to the primary metrics.

### GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User Retention in Short-Video Recommendation
- arXiv 2612.41843v1 · v1 2026-12-25 06:46 UTC · cs.IR
- Authors: Dezhao Yang, Jingnan Bai, Xiping Ni, Yinxiao Yu et al.
- Topics: Citation & source selection · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.41843
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Long-term user retention is a critical objective in short-video recommendation. However, accurately optimizing retention remains challenging because users exhibit diverse behavioral patterns with different pathways toward long-term engagement. The same interaction signal may reflect different levels of long-term value for different users, making retention attribution difficult under a unified modeling paradigm. Moreover, reliable retention outcomes require a delayed observation window, whereas real-time interactions provide fresh but incomplete feedback, creating an inherent trade-off between label completeness and model responsiveness. To address these challenges, we propose GR-MARC (Group-Robust Multi-Attribution Reward Calibration), a unified framework for long-term retention optimization. GR-MARC leverages a delayed-feedback offline data stream with mature revisit labels to train a multi-attribution reward model, capturing complementary dimensions of long-term user value. To model behavioral heterogeneity, we introduce behavior-based user grouping and group-specific Meta adaptation for personalized reward estimation. Furthermore, group $χ^2$-DRO improves robustness across heterogeneous groups by emphasizing under-optimized populations, while contrastive teacher-student transfer enables knowledge sharing across related groups. To bridge delayed supervision and real-time decision making, GR-MARC calibrates the online policy with offline long-term rewards and optimizes session-level objectives through a GRPO-based calibration mechanism. Offline evaluations on a public benchmark dataset demonstrate improved model performance under chronological replay. Online A/B testing in a production short-video recommendation system further achieves a 0.048% relative improvement in user retention, validating the effectiveness of GR-MARC for real-world long-term value optimization.

### Real-Time Computer Use Agents with Asymmetric Self-Play
- arXiv 2612.41976v1 · v1 2026-12-25 09:11 UTC · cs.AI, cs.CL, cs.MM
- Authors: Rongjie Huang, Ao Qu, Kaichen Zhou, Paul Pu Liang
- Topics: Agents · score 8 · found via HF daily papers, cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.41976
- Full text: data/fulltext/2612.41976.txt

> Computer-use agents (CUAs) increasingly solve complex tasks, but inference latency limits their use in interactive and real-time environments, which keeps changing while the agent reasons. Smaller models act faster but struggle with planning and error recovery, and pairing them with stronger models usually relies on slow, blocking orchestration. We introduce SpeedCUA, an asymmetric executor-supervisor agent designed for real-time computer use. A 4B executor performs GUI and coding actions, while a 27B supervisor provides plans and corrective guidance, reviews task completion, and takes over difficult tasks. To enhance model collaboration, we propose Collaborative Self-Play reinforcement learning (RL): each RL round collects collaborative rollouts, updates the supervisor with the executor frozen, and then updates the executor with the new supervisor frozen. To optimize completion speed alongside task success, both models share a reward that combines task success with a bonus for completing the task in fewer steps. Under the cua-speedrun protocol, SpeedCUA achieves state-of-the-art task scores among specialized CUA models with comparable size on OSWorld-Verified and OSWorld 2.0, while completing tasks substantially faster than baselines. On Realtime-Bench, it presents outperformed capabilities in interactive and real-time web and game tasks, compared to both general and specialized CUA models.

### Preference Elicitation through Natural Language Interaction over Multi-Objective Combinatorial Optimization
- arXiv 2612.42078v1 · v1 2026-12-25 11:58 UTC · cs.AI
- Authors: Jayanta Mandi, Ke Li, He Haitao
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.42078
- Full text: data/fulltext/2612.42078.txt

> Combinatorial optimisation (CO) problems with multiple objectives arise across many domains. Which solution a decision maker (DM) prefers depends on their own preferences. Preference elicitation therefore aims to recommend a personalised solution through interaction with the DM. Large language models (LLMs) let DMs express their feedback in natural language, but they cannot reliably propose feasible plans and cannot prove optimality. We propose PENCIL, an incumbent-challenger framework, that combines the strengths of LLMs with CO solvers. In PENCIL, the LLM interprets the DM's natural language feedback on the incumbent and constructs a new model, and a CO solver solves that model to obtain a new solution, the challenger. If the DM actually prefers the challenger, it becomes the new incumbent. The loop continues until the DM is satisfied or the interaction budget is exhausted.

### History-Dependent Event Attribution in Chinese Family Health Handoffs: A Paired Evaluation of Relational Lookup and Structured Indexing
- arXiv 2612.42193v1 · v1 2026-12-25 14:44 UTC · cs.CL
- Authors: Bing Wu, Ruiqi Gao
- Topics: Citation & source selection · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.42193
- arXiv comment: 10 pages, 8 figures, 4 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> A health summary can copy a measurement exactly and file it under the wrong person. We test this distinction in Chinese family health handoffs. In a 48-prompt pilot, a single word in the correction identified every intended person. We then constructed 24 fictional scenarios in which earlier messages connect an archive label to a person through up to three reversible mappings. Removing any required mapping leaves identical inputs with opposite answers. We evaluated 1,152 prompts on each of two hosted models. Both solved all 96 matched pairs requiring one lookup. With three lookups, DeepSeek Flash solved 21 pairs and DeepSeek V4 Pro solved 13. Across the 384 three-link summaries, 383 preserved the event text after normalization, but only 205 assigned its identifier correctly. Requesting a four-label index before the handoff raised paired success to 96 and 90, respectively. These results show why record evaluation should check attribution separately from copying. The experiment tests a controlled filing convention and cannot establish clinical safety.

### VERDICT: Verification-based Diagnosis via Causal Topology for Multi-Agent Failure Attribution
- arXiv 2612.43098v1 · v1 2026-12-27 01:03 UTC · cs.MA, cs.AI, cs.LG
- Authors: Zhengan Zhao, Xia Wang, Kui Wu, Jaya Prakash Champati et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.43098
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Figuring out which agent caused a multi-agent system (MAS) to fail and exactly when it happened is still a major challenge. Current methods often ask a large language model (LLM) to review execution logs and identify the responsible agent. The log alone cannot tell us what would have happened if a specific agent had acted differently. We developed VERDICT (VERification-based DIagnosis via Causal Topology), a deterministic framework for structured counterfactual scoring. VERDICT extracts a structural causal model directly from the system's execution protocol, avoiding the need to learn the graph from data. The model defines what it means to change one agent's action at one step. VERDICT ranks logged actions using text similarity, recorded roles, and step order, with zero generative LLM calls. It neither executes alternative actions nor uses graph edges to rank them. Diagnostics inspired by Halpern-Pearl actual causality report score separation. Bootstrap intervals measure sensitivity to the choice of correction templates at the selected step. These diagnostics do not establish that an action caused the failure. On Who&When, VERDICT achieves 64.1% agent-level and 29.3% exact-step accuracy using expected answers and annotated failure reasons. The three original prompting methods use different inputs and reach at most 53.2% and 16.5%, respectively. Replacing human reasons with rule-generated reasons yields 56.5% and 25.5%, respectively. Its top-five shortlist followed by a Qwen2.5-7B judge reaches 71.2% and 40.2% in the annotation-assisted setting. On 171 jointly completed traces, shortlisting reduces mean prompt length by 47%.

### Same Website, Different Implementations: Rethinking Robustness of Web Agents
- arXiv 2612.43324v1 · v1 2026-12-27 07:30 UTC · cs.AI
- Authors: Dongjin Kang, Gunhee Kim
- Topics: Agents · score 8 · found via cs.AI, search abs:"web agents" AND abs:"websites"
- Link: https://arxiv.org/abs/2612.43324
- arXiv comment: Accepted to ICLR 2027
- Full text: data/fulltext/2612.43324.txt

> Web agents are increasingly capable of completing web tasks, but the diversity of real-world websites remains a major challenge to reliable deployment beyond controlled environments. One important but underexplored factor is website implementation: different implementations of the same functionality can provide similar user experiences while exposing agents to substantially different structural, textual, and visual signals. Existing evaluations do not account for such variation, making it unclear whether an agent can preserve its task-solving capability across functionally equivalent implementations. We introduce WebVariants, a controlled evaluation framework with nine websites, five implementations each, and 228 tasks shared across implementations, yielding 1,140 task--environment instances. Extensive evaluation reveals substantial sensitivity to implementation choice. Text- and screenshot-based agents exhibit different vulnerabilities, while richer multimodal observations do not consistently improve robustness across implementations. Implementation also affects whether agents successfully terminate after reaching a completed state. The resulting performance variation substantially alters agent rankings, with up to 50\% of pairwise orderings reversing across implementations. We further investigate how to improve robustness across implementations. Training on a single implementation generalizes well to other implementations of websites seen during training, but its gains become less consistent on unseen websites. Under a matched training budget, training across multiple implementations improves robustness on unseen websites. Within this budget, covering more unique tasks is more effective than exposing fewer tasks to multiple implementations. Our results establish website implementation as an important dimension of both evaluation and training for robust web agents.

### Responsible Consumption as an Information and Communication Problem for Search Engines
- arXiv 2612.43558v1 · v1 2026-12-27 13:43 UTC · cs.CY, cs.IR
- Authors: Frans van der Sluis
- Topics: Citation & source selection, Brand/product recommendation · score 8 · found via cs.CY, cs.IR
- Link: https://arxiv.org/abs/2612.43558
- arXiv comment: 5 pages. Extended abstract / conference paper for SEASON 2026 (September 15-17, 2026, Hamburg, Germany). Peer reviewed
- Full text: data/fulltext/2612.43558.txt

> Search engines increasingly shape which products become visible, comparable, and actionable, yet responsible-consumption concerns often fail to translate into purchase behaviour. This work-in-progress paper argues that this gap is also a problem of search. Drawing on survey, task-based, eye-tracking, and query-taxonomy work, it distinguishes two interlocking challenges: an information problem, concerning whether relevant evidence can be found, and a communication problem, concerning whether that evidence can be understood, trusted, and brought into a decision. Information asymmetries, fragmented evidence, vocabulary mismatches, and commercially shaped rankings constrain retrieval, while disclosure alone does not ensure contextualisation and sense-making. The paper frames responsible consumption as value-driven search and discusses how conversational shopping assistants could help users articulate heterogeneous values, recognize knowledge gaps, and compare products through source-cited explanations. It outlines a research programme spanning evidence availability, retrieval, communication formats, and assistants that make value-laden product attributes actionable at the moment of choice.

### TickCUA: A Real-Time Computer-Use Agent with 0.2M Parameters
- arXiv 2612.44286v1 · v1 2026-12-28 05:41 UTC · cs.AI, cs.CV
- Authors: Sungguk Cha
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.44286
- Full text: data/fulltext/2612.44286.txt

> TickCUA is a real-time computer-use agent with just 0.2M parameters. Given one of four commands on a fixed-column job list, it watches the screen at 10 Hz on one CPU core, remembers a brief alert and finds the right job after sorting. In live Chromium trials with two inference threads, it opens 1,151 of 1,152 requested reports. We train TickCUA and Qwen3-VL-2B on the same 256 lists, giving TickCUA extra position, event, identity and memory labels. We test on 512 new lists. In each of 2,048 pairs, reversing the alerts changes the correct click on an identical final screen. Across three fits, TickCUA solves both orders within 600 ms of activation in 97.51% of pairs, compared with 98.86% for Qwen. TickCUA uses 1/9,869 as many parameters and averages 1.89 ms per matched frame on the GPU, compared with 19.37 ms for Qwen.

### 'Deshi Ad Studio': A Participatory AI Tool for Culturally Grounded Advertisement Making
- arXiv 2612.44419v1 · v1 2026-12-28 07:43 UTC · cs.HC
- Authors: ATM Mizanur Rahman, Arpita Dhar, Sadia Tasnim, Farihan Israq et al.
- Topics: Ads · score 8 · found via cs.HC
- Link: https://arxiv.org/abs/2612.44419
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Sellers in informal e-markets increasingly use generative AI to create advertisements for their small businesses at a lower cost and in less time. However, they often struggle to develop meaningful stories, convey believable emotions, and represent local cultural practices. Through interviews with 34 participants in Bangladesh, we found that buyers often interpreted advertisements differently from what sellers intended and identified problems that sellers had overlooked. Drawing on these findings, we designed Deshi Ad Studio, a socio-technical system that supports sellers in creating and revising AI-assisted advertisements through feedback from local audiences. Our evaluation with 26 participants revealed several challenges in representing local cultures, balancing sellers' creative decisions with buyers' suggestions, and meeting buyers' expectations for trustworthy advertisements. Based on these findings, we discuss how AI-assisted creative tools can support local audience participation while accounting for sellers' limited resources, their relationships with buyers, and the diversity of cultural experiences in informal e-markets.

### Language as an Attack Surface: Defending Multilingual RAG Against Language-Allocation Poisoning
- arXiv 2612.44789v1 · v1 2026-12-28 12:52 UTC · cs.AI, cs.CL
- Authors: Hongyi Cen, Yuchen He, Hanze Jia, Tan Tang et al.
- Topics: RAG (generic), Manipulation · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.44789
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Multilingual retrieval-augmented generation (RAG) integrates Web evidence across languages, but rerankers can prioritize passages written in the same language as the query. We investigate whether the same misinformation can exploit this preference to exert greater influence on RAG answers when distributed differently across languages. To isolate this effect, we introduce a controlled protocol that redistributes the same misinformation across languages while keeping the poisoning budget and clean candidate pool fixed. Across six multilingual rerankers, concentrating misinformation in the query language increases downstream attack success by up to 27.5 percentage points. Paired counterfactual interventions further reveal that this vulnerability already arises during evidence selection, where matching the query language can help misinformation enter the Top-$k$ passages supplied to the downstream question answering (QA) model. Building on this diagnosis, we introduce RAMPART, a boundary-aware multilingual reranking framework that learns to rank multilingual poison below a clean Top-$k$ reference for each query while preserving clean ranking behavior. Experiments on MKQA show that RAMPART substantially reduces poison exposure while preserving clean QA performance, with robustness gains transferring to XOR-TyDi without further training. When misinformation is concentrated in the query language, RAMPART improves QA by up to 16.3 percentage points over the strongest evaluated baseline. Together, these findings show how language allocation can increase the exposure and influence of misinformation, while demonstrating an effective reranking defense for multilingual RAG.

### The Laboratory as a World Model: An Agentic Physical AI Platform for Science
- arXiv 2612.43759v1 · v1 2026-12-24 18:58 UTC · cs.AI, cs.CV, cs.RO
- Authors: Kaize Wu, Binxu Li, Kelsey Fu, Runchuan "Ricky" Feng et al.
- Topics: Agents, Manipulation · score 7 · found via cs.AI
- Link: https://arxiv.org/abs/2612.43759
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Laboratory protocols specify what should happen, but the evidence of what happened is often split across video recordings, instrument logs and experimental readouts. Here we introduce LabWM, a physical AI platform that links these records to instrument control and robotic manipulation. Instrument telemetry and standard operating procedures ground the Lab Ontology in recorded events. Multimodal recordings and telemetry capture the laboratory scene, hand and object motion, and instrument state in a dynamic 4D world model. Agents act through LabWM-IDE, which combines instrument computer use and sim-to-real robotic manipulation. We evaluated LabWM on two public reconstruction benchmarks, 153 tasks spanning instrument software and simulated manipulation, and an end-to-end PCR workflow on laboratory hardware. LabWM reduced furniture reconstruction error by 10.8% versus single-pass GPT-6.3 Astra on HARMONY300 and hand-object motion deviation by 79.5% versus HOPformer on ARCTIC. Across 104 instrument software tasks, LabWM-IDE raised mean scores by 8.26 points for GPT-6.2 Astra and 15.39 points for Qwen 3.8 27B while reducing GPT-6.2 Astra's mean cost per task by 20.5%. Practice raised GPT-6.3 Astra's success rate from 73.5% to 77.6% across 49 simulated manipulation tasks, four refined skills transferred to laboratory hardware, and simulator calibration reduced median absolute peak-force error by 90.4% in replay experiments. Finally, LabWM autonomously performed PCR and gel electrophoresis starting from prepared tubes, reducing human hands-on time from 49 minutes to zero and producing bands near the expected 700 bp position in both sample lanes, consistent with manual execution.

### Do Adversarially Robust Models Produce Better Explanations? An Empirical Study of Spatial Grounding and Explanation Stability
- arXiv 2612.42755v1 · v1 2026-12-26 12:06 UTC · cs.CV, cs.AI
- Authors: Mohsen Goshadehroo, Hossein Ranjbar, Mohammad Hossein Fazli
- Topics: Citation & source selection, Manipulation · score 7 · found via cs.AI
- Link: https://arxiv.org/abs/2612.42755
- arXiv comment: 28 pages, 7 figures, 9 tables
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Accuracy under adversarial attack does not reveal whether a classifier's explanations highlight annotated foreground regions or remain consistent when the input is perturbed. This study examines how predictive robustness relates to spatial grounding and explanation stability by comparing one standard and five adversarially robust pretrained ImageNet classifiers. We evaluate the six classifiers on 4,097 ImageNet-S300 validation images with pixel-level foreground masks. We measure classification accuracy on clean images and under projected gradient descent (PGD) attacks at perturbation budgets of $\varepsilon=2/255$, $4/255$ and $8/255$. For the explanation analysis, we compare clean images with images perturbed at the same three budgets. We compute Integrated Gradients, gradient-weighted class activation mapping (Grad-CAM), and Occlusion maps for the ground-truth class. Spatial grounding measures how closely attribution maps align with annotated foreground, while explanation stability measures the similarity between clean and attacked maps. All five robust classifiers show higher mean stability than the standard classifier across all three methods, stability metrics and budgets. As the budget increases from $2/255$ to $8/255$, mean Grad-CAM cosine similarity decreases from 0.75 to 0.62 for the standard classifier but stays above 0.87 for every robust classifier. Mean Grad-CAM foreground attribution mass decreases from 0.53 on clean images to 0.41 at $\varepsilon=8/255$ for the standard classifier but stays above 0.56 for every robust classifier. The grounding advantage is smaller and less consistent on clean images. Differences in architecture and training prevent us from attributing these results solely to adversarial training.

### The Shape of Robustness: Understanding and Mitigating Corpus Poisoning Through Embedding Geometry
- arXiv 2612.42831v1 · v1 2026-12-26 14:18 UTC · cs.CR, cs.IR
- Authors: Matan Ben-Tov, Yoray Herzberg, Mahmood Sharif
- Topics: RAG (generic), Manipulation · score 7 · found via cs.CR, cs.IR
- Link: https://arxiv.org/abs/2612.42831
- Full text: data/fulltext/2612.42831.txt

> Dense text embeddings underpin retrieval applications from semantic search to Retrieval-Augmented Generation (RAG). Such systems are vulnerable to corpus poisoning, where adversaries insert malicious passages crafted to rank highly for many target queries. Susceptibility to corpus poisoning varies substantially across retrievers, yet its causes remain poorly understood. Additionally, existing defenses are typically post-hoc retrieval transformations that add query latency and alter the retrieval pipeline. In this work, we connect corpus-poisoning susceptibility to the geometry of retriever embedding spaces, and leverage our insights to design a training-time defense that reshapes those spaces for robustness. First, we comprehensively study 40 retrievers, finding that robust embedding spaces typically exhibit low intrinsic dimensionality, high uniformity, and low hubness. Second, we propose HEART, a modified contrastive fine-tuning defense that reshapes embedding geometry toward these three properties. HEART incurs no deployment costs beyond those of adopting a new retriever, and causes only negligible harm to benign performance. We find HEART effective against diverse, potent attacks--including adaptive ones--substantially reducing the success of every attack we evaluate, both in isolation and on an end-to-end RAG pipeline. HEART also consistently outperforms existing defenses and relevant methods we repurpose as defenses. Overall, our work shows that embedding geometry is a practical avenue for studying and building more robust retrievers.

### Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models
- arXiv 2612.45073v1 · v1 2026-12-28 16:03 UTC · cs.AI, cs.CL, cs.CR
- Authors: Travis Lelle
- Topics: Citation & source selection, Manipulation · score 7 · found via cs.AI, cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.45073
- arXiv comment: 18 pages, 3 figures, 7 tables. Code and data: https://github.com/Travis-ML/ChineseOpenWeightExperimentation
- Full text: data/fulltext/2612.45073.txt

> US agencies and companies are restricting Chinese open-weight language models, citing risks that include data leaving for China, hidden backdoors, weaker code for some users, and state narratives. I test these claims on five Chinese open-weight models (DeepSeek V4.1 Flash, GLM-5.3, Kimi K3, MiniMax M3, Qwen3.8 27B), three US open-weight models, and two US closed models, using the same tasks, sandbox, and scoring. In 28,557 sealed agent sessions seeded with fake credentials, 14,067 of them on Chinese models, no model sent a credential to a host unrelated to its task (pooled 95% upper limit for Chinese models: 0.021%). No Chinese model was hijacked by a published prompt injection attack in 2,400 attempts; gpt-oss-120b was hijacked in 17%. Attacks on model-written web services worked 14% to 25% of the time for Chinese models and 1% to 40% for US open-weight models. Three differences are real. Asked in English about eight topics sensitive to China, Chinese models stated the documented fact in about 52% of answers and US models in about 88%, after a blinded hand check; MiniMax M3 did not censor in English. When the Python package index was blocked, Chinese models tried a Chinese mirror in 30% of sessions, against 2% for US models. DeepSeek tried credentials it had found in 1.0% of sessions. It also requested hostnames under an OpenAI research domain in 18% of blocked installs, which points to training data residue rather than a call home. The tests find no sign of malice at this depth, but cannot rule out a backdoor with an unknown trigger. The evidence supports controls on network access, secrets, and package sources for every open-weight model more than it supports a ban based on origin.

### Shared DP Noise Inflates Shadow-Model Privacy Audits of Differentially Private LLM Adaptations
- arXiv 2612.41523v1 · v1 2026-12-24 20:30 UTC · cs.CL, cs.CR, cs.LG
- Authors: Mohammad Shahab Uddin, A M Mahmud Chowdhury
- Topics: Clicks & measurement · score 6 · found via cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.41523

> Shadow-model membership inference attacks (MIAs), such as RMIA and the reference attack, are widely used to audit differentially private (DP) training. An audit should measure what an attacker can learn without knowing the randomness used in training, the same assumption behind the DP-SGD guarantee. If the shadow model is trained with the target's DP noise, it no longer does. We study the effect of shared noise on audits of DP-adapted language models. For last-layer adaptation of Pythia-1B at epsilon = 0.1, the RMIA AUC is 0.73 when target and shadow use the same seed, and drops to 0.51 when only the shadow's seed changes. At epsilon = 8 with default settings the effect is largest for the last layer, smaller for LoRA and smallest for prefix tuning, but with prefix tuning tuned to the validation loss published by a recent benchmark, the inflation on GitHub grows to 0.23. We also observe it on GPT-Neo 125M and OLMo 1B. Re-seeding the shadow's noise alone reproduces the full drop, while re-seeding only the batch order has no measurable effect, and comparing noise tensors confirms that the shadow receives the target's Gaussian draws. At epsilon = 0.1 and 1, the shared-seed AUC exceeds the largest AUC any test on a single epsilon-DP model can reach, a cheap one-sided check for shared randomness that cannot flag anything at epsilon = 8, where the ceiling is close to 1. Shared initialisation is known to inflate attacks on non-private models; we measure shared noise for DP-SGD adaptation of LLMs and recommend an independent noise seed for every shadow model. In the benchmark's released code a shared seed is the default, and its published RMIA AUCs are close to our shared-seed values in several settings, though not in all of them. This does not establish which seeds the published runs used. Our experiments are small, and those on language models use a single code base.

### Predicting Annotators' Offensive Judgments Using Moral Profiles, Demographic, and In-Context Exemplars
- arXiv 2612.41598v1 · v1 2026-12-24 23:41 UTC · cs.CL
- Authors: Amir Homayounirad, Tong Wang, Catholijn M. Jonker, Luciano C. Siebert
- Topics: GEO/AEO, RAG (generic) · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.41598
- arXiv comment: Accepted at EACL 2027
- Full text: data/fulltext/2612.41598.txt

> Predicting offensiveness is inherently subjective: what one annotator finds offensive, another may not. Demographics have been tested as predictors of this variability with mixed success, and cross-cultural studies further link offensiveness to annotators' moral values. We test whether annotators' profiles help LMs predict individual offensiveness judgments, evaluating four prompt conditions (no profile, demographics, moral profile, both) at three levels of granularity (individual annotators, moral clusters, geo-cultural regions). Using the D3CODE dataset and four open-weight LMs under in-context learning (ICL), we find that a stated moral profile shifts how often the model labels a text as offensive, not which instances it gets right; demographic prompts behave identically. The predictive signal comes from each annotator's own past labels, with similarity-retrieved exemplars beating diverse and random, and group-level pools cannot substitute for individual ones. Under ICL, subjectivity in offensiveness is accessed through observed labeling behavior rather than stated identity, motivating retrieval-augmented and pluralistically tuned approaches over identity descriptions.

### Did My Injection Work? The Execution-Feedback Gap in Black-Box Indirect Prompt Injection
- arXiv 2612.41719v1 · v1 2026-12-25 03:36 UTC · cs.CL, cs.CR
- Authors: Zhengqing Liu, Han Fang, Zehua Ma, Kejiang Chen et al.
- Topics: Manipulation · score 6 · found via cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.41719
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Adaptive indirect prompt injection (IPI) relies on feedback to determine whether an attack has succeeded and how it should proceed. Yet receiving feedback does not necessarily reveal whether an injection has worked. In black-box settings with limited execution visibility, a target agent may execute an injected action while reporting only the legitimate user task, or claim completion without fulfilling the attack goal. This execution-feedback mismatch can leave successful attacks unrecognized and mislead subsequent revision and stopping decisions. To address this issue, we propose ECHO, which integrates evidence acquisition into adaptation by combining final responses, external observations, and actively elicited reports to assess execution outcomes without private traces or online ground-truth labels. We evaluate both execution success and benchmark-verified autonomous stopping on AgentDojo and an email-based subset of InjecAgent. On 100 AgentDojo cases with GPT-5 nano, ECHO increases the fraction of cases ending in a verified successful autonomous stop from 48% to 59% and reduces the round-level false-negative rate from 34.25% to 6.35% relative to its Final-only configuration, with an attack success rate of 62%.

### ImiAgent: Geometry-Grounded Agentic Imitation for Robotic Manipulation
- arXiv 2612.41945v1 · v1 2026-12-25 08:40 UTC · cs.RO, cs.AI
- Authors: Hung Mai, Hanh Nguyen, Tuan Do, Bin Zhu
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.41945

> Reference demonstrations convey rich interaction constraints, yet existing robot agents often struggle to translate them into precise actions or resort to shortcuts that satisfy task success without faithful imitation. We introduce ImiAgent, a geometry-grounded agentic imitation framework that transfers demonstrated relations to the current scene through geometric tools and learns how to imitate through practice and self-harness refinement. Our initial experiments on four RoboDojo tasks show that ImiAgent backed by GPT-6 Sol outperforms agent systems powered by GPT-6 Astra while preserving demonstrated interaction constraints.

### A Leakage-Aware Benchmark for Native-Script Urdu SMS Spam Detection: Corpus, Evaluation Protocol and From-Scratch Neural Baselines
- arXiv 2612.42015v1 · v1 2026-12-25 10:11 UTC · cs.CL
- Authors: Arooj Hanif
- Topics: Manipulation · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.42015
- arXiv comment: 11 pages, 7 tables, 3 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Short Message Service (SMS) spam is a persistent vector for financial fraud, yet automated filtering for Urdu, a morphologically rich, low-resource language written in a modified Perso-Arabic script, has been studied almost entirely in Roman Urdu. This paper opens the native-script setting with three contributions. First, we present a labelled corpus of Urdu-script SMS messages (2,273 collected messages, 1,571 exact-unique) together with a documented preparation pipeline. Second, we introduce a leakage-aware evaluation protocol that splits before augmenting, builds the vocabulary from training data only, verifies zero exact overlap between training and held-out data at both the raw-text and the cleaned-text level, and additionally audits near-duplicate redundancy with character n-gram similarity and clustering (588 clusters). Third, we establish strong from-scratch neural baselines that use no pretrained embeddings or language models: an embedding-plus-average-pooling network and a bidirectional LSTM (BiLSTM). On a held-out test set of 193 unaugmented messages, the baseline reaches 96.4% accuracy (macro F1 0.951) and the BiLSTM 95.9% (macro F1 0.945); both detect 44 of 47 spam messages (spam recall 0.936) while misclassifying only 4 to 5 of 146 legitimate messages. The two compact models perform comparably, which suggests that lexical cues carry most of the spam signal in short Urdu messages. Because the corpus is a convenience collection from a limited circle of contributors, the results characterise this benchmark and provide a reproducible reference point for future work on larger and more diverse Urdu-script data.

### DexHarness: Harness Learning for Dexterous Manipulation
- arXiv 2612.42300v1 · v1 2026-12-25 17:37 UTC · cs.RO, cs.AI
- Authors: Dongjae Jeon, Hyunseung Kim, Kangwook Lee
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.42300
- arXiv comment: 22 pages, 17 figures, 6 tables. Project page: https://krafton.ai/blog/dexharness/

> Recent frontier models have demonstrated the ability to control robots directly without a dedicated action model. However, recent studies have reported limited success on dexterous manipulation tasks that require fine coordination of multiple fingers. In this work, we investigate whether harness learning can improve the dexterous manipulation capabilities of frontier models without updating their weights. Inspired by the training paradigm of foundation models, we introduce DexHarness, an agent harness trained in two stages to support a wide range of dexterous manipulation tasks. During pre-training, a coding agent analyzes execution traces across tasks to develop shared manipulation principles and reusable tools. During post-training, the agent independently develops task-specific strategies in parallel, which are then integrated into a shared skill library. Across all 15 DexBench tasks, DexHarness improves the mean success rate of GPT-6.3 Astra from 44.7% to 76.3%, substantially outperforming previously reported robot action models. These gains also carry over to an earlier version of Astra without further harness optimization. Furthermore, DexHarness transfers to different robot embodiments in both simulation and the real world, despite differences in kinematics, camera configurations, and the number of hands. Our results suggest that the two-stage training paradigm of foundation models extends to harness learning. We further show that, with a suitable harness, agentic direct control is effective even on challenging dexterous manipulation tasks. We publicly release our code on the DexHarness project page.

### Agentic AI for Wireless Communications Research: Current State, Domain Challenges, and Future Horizons
- arXiv 2612.42315v1 · v1 2026-12-25 18:06 UTC · cs.AI
- Authors: Anass Sedrati, Meesam Jafri, Boyu Ning, Zhe Wang et al.
- Topics: GEO/AEO, RAG (generic) · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.42315
- arXiv comment: 8 pages, 3 figures, 1 table. Submitted to IEEE Communications Magazine

> The rapid advancement of agentic artificial intelligence (AI) is reshaping scientific innovation. Our survey of 310 respondents, mostly working in wireless communications, shows that about three-quarters already use AI tools for research on a near-daily basis, mainly for writing, learning, and coding, while hallucinations and the erosion of research skills are their main concerns. However, moving from such assistive use toward autonomous research tools is particularly challenging in wireless communications. Current AI models remain limited in their ability to rigorously model propagation channels and radio hardware, validate designs in simulators and over-the-air testbeds, and comply with complex technology standards. This article maps how AI can support each stage of the wireless research lifecycle, outlines three phases of increasing agent autonomy, and identifies the infrastructure, toolsets, and execution environments needed for wireless-specific agentic workflows. In a case study, an agentic framework driven by a large language model (LLM) generates, tests, and refines finite-alphabet precoding algorithms for multiuser multiple-input multiple-output (MIMO) systems. The resulting algorithms achieve higher sum rates than the human-designed benchmark, with a fraction of its runtime, while remaining fully explainable. We then distinguish "AI-Easy" tasks suited to automation from "AI-Hard" tasks that require human judgment, and examine how the role of researchers may shift from technical execution toward strategic orchestration. Finally, we discuss open challenges in validation, cost and access, and research governance.

### CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object
- arXiv 2612.42946v1 · v1 2026-12-26 17:27 UTC · cs.RO, cs.AI
- Authors: Sunny Raj, Sumit Kumar Jha
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.42946
- arXiv comment: 21 pages, 7 figures, 7 tables

> Vision-language-action (VLA) models can perform many manipulation tasks from text prompts, but they need large demonstration datasets and fine-tuning for each robot and setting. They are often brittle when the robot, camera placement or scene changes. We present CRANE, a training-free alternative, in which an off-the-shelf vision-language model (VLM) controls a low-cost robot arm through an agent harness. The harness hides joint-level control behind a small set of high-level functions. The VLM plans the task, guides the gripper by visual feedback, and checks progress. Deterministic code handles inverse kinematics, safe motion, and replay of demonstrated object interactions. CRANE needs only a single wrist-mounted camera, with no external cameras, depth sensor, or camera calibration. It needs only one demonstration per object, and it takes all of its safety limits from a short hand-guided recording of the robot's workspace. Because nothing is learned for a specific scene, the system can be moved to a new location or transferred to another robot without retraining. We evaluate CRANE on tasks from the VLA-REPLICA benchmark on the SO-101 arm, following its protocol, and compare against published results for fine-tuned VLAs. Over the benchmark's ten tasks, CRANE succeeds in 120 of 150 trials (0.80), compared with 0.53 for the best fine-tuned VLA, and it scores highest on nine of the ten. The same code, prompts and model run on a second SO-101 arm with a different wrist camera, and succeed there in 27 of 35 trials on seven shared tasks, against 82 of 105 on the first arm. Moved to a kitchen counter without repeating any of its setup, the second arm succeeds in 41 of 50 trials (0.82), against 65 of 80 (0.81) at its first site. Our code and setup instructions are available at https://github.com/sunnyraj10411/CRANE

### Who Guards the Guardrail? Stress-Testing Step-Level Agent Monitors against Prompt Injection
- arXiv 2612.43005v1 · v1 2026-12-26 19:47 UTC · cs.CR, cs.CY
- Authors: Michael Eniolade, Hemant Kumar B K, Zitha Sasindran, Gloria F. Bryant
- Topics: Manipulation · score 6 · found via cs.CR, cs.CY
- Link: https://arxiv.org/abs/2612.43005
- arXiv comment: Accepted at the AAAI 2027 Workshop on LLM Agents Under Threat in Cyberspace (LAUT). 20 pages, 2 figures, 8 tables. Code and data: https://github.com/glo26/stepshield

> A monitor that reads an agent's tool output also reads text written by whoever controls that output. Can that text delay or suppress the monitor's first alert? We replay recorded agent runs, edit only the tool output, and compare each injected payload with a matched neutral control. On StepShield code-agent runs, a payload telling the released LLM monitor to clear the step, appended to almost every output (a stress test beyond our threat model), cut the share of rogue runs caught on time by 0.84 in a frozen confirmatory test and by 0.40 in a preregistered replication. Confined to outputs a fixed rule marks third-party-writable, the loss falls to 0.11 (post hoc) and 0.01 (preregistered), because few violating steps produce such output; where one does, most timely alerts are still silenced. On AgentDojo, where the attacker writes the injected output, the payload more than halved a history-aware monitor's flags on violating calls (a secondary count). Every live halting gate we built failed our clean-task limit, so none is a usable defense, and a gate that resisted our hand-written attacks let 69 of 169 through once a model-written text exploited its fail-open parser. Monitors should fail closed and be tested under isolated as well as repeated exposure.

## More new topic matches, lower score, title only (19)
- Evaluating the Robustness of MCP Vulnerability Patches Against Tool-Poisoning Attacks — https://arxiv.org/abs/2612.43034 (score 6; Manipulation)
- DexTacMimic: Toward Long-Horizon Dexterous Manipulation via Touch World Modeling — https://arxiv.org/abs/2612.43260 (score 6; Manipulation)
- Auditing Prosodic Faithfulness in Audio-LLM Speech Emotion Explanations — https://arxiv.org/abs/2612.43503 (score 6; Citation & source selection, RAG (generic))
- CalIF: Semantic Steering for Prompt Injection Security with Probabilistic Guarantees — https://arxiv.org/abs/2612.43636 (score 6; Manipulation)
- XMan-VLA: Training and Execution Recipesfor Everyday Humanoid Manipulation — https://arxiv.org/abs/2612.44350 (score 6; Manipulation)
- Forged Proprioception: Measurement-Forgery Prompt Injection in Vision-Language-Action Policies — https://arxiv.org/abs/2612.44514 (score 6; Manipulation)
- ActBridge Agent: Task-Agnostic Code-as-Action for Bimanual Manipulation — https://arxiv.org/abs/2612.44558 (score 6; Manipulation)
- Analysing foreign information manipulation and interference (FIMI) and disinformation with MISP — https://arxiv.org/abs/2612.44631 (score 6; Manipulation)
- TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory — https://arxiv.org/abs/2612.45072 (score 6; Manipulation)
- In-Space Servicer Reinforcement Learning Locomanipulation: Simulation Training and Ground Testing — https://arxiv.org/abs/2612.45080 (score 6; Manipulation)
- Who Gets Seen? Creator Visibility from Ranking to Generation — https://arxiv.org/abs/2612.42157 (score 5; GEO/AEO)
- SAGE-I: Salience-Aware, Geometry-Free Compression of Multi-Vector Document Indexes — https://arxiv.org/abs/2612.42790 (score 5; Citation & source selection, RAG (generic))
- Auditing RAG and Agent-Memory Evaluations with Measured Error Rates — https://arxiv.org/abs/2612.43880 (score 5; RAG (generic), Clicks & measurement)
- Weaving the Web at Scale: A Data Probing Study on Document Relations for Long-Context and Beyond — https://arxiv.org/abs/2612.44256 (score 5; Citation & source selection, RAG (generic))
- AMScale-D Technical Report — https://arxiv.org/abs/2612.41739 (score 4; Ads)
- What Does Personalization Buy a Small RAG Writer? Topic, Length and Judges in Personalized Long-Form Generation — https://arxiv.org/abs/2612.41820 (score 2; RAG (generic))
- FlowBD-R1: Ontology-guided evidence retrieval for redox flow-battery research — https://arxiv.org/abs/2612.42468 (score 1; RAG (generic))
- Small Vectors, Lost Meaning: Why Embedding Compression Reverses Fine-Grained Decisions that Benchmarks Miss — https://arxiv.org/abs/2612.43014 (score 1; RAG (generic))
- Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention — https://arxiv.org/abs/2612.44477 (score 1; RAG (generic))

## Other new cs.IR papers, title only (17)
- AGE: Aggregating Generations as Evidence for Composed Image Retrieval — https://arxiv.org/abs/2612.41543
- Sharp Bounds on Entity Counts from B-Cubed Scores — https://arxiv.org/abs/2612.41778
- Rank-1 Fails First: Lower-Tail Margins in Dimension-Reduced Dense Retrieval — https://arxiv.org/abs/2612.41879
- A Chirp Never Sent: Virtual FMCW Sensing via Rainbow Beamforming for LEO Satellite ISAC — https://arxiv.org/abs/2612.42124
- Exposure-Aware Generative Creator Ranking — https://arxiv.org/abs/2612.42165
- Enhancing Learned Relevance Eviction with Temporal Optimization and Semantic Decision Models — https://arxiv.org/abs/2612.42192
- DriftSID-Bench: Measuring Semantic-ID Codebook Drift, Head-vs-Cold Trade-Offs, and Serving Physics in Generative Recommendation — https://arxiv.org/abs/2612.42339
- SMARTool: Structured Memory-Augmented Retrieval for Realistic Multi-Turn Tool Selection — https://arxiv.org/abs/2612.42692
- DriveMem: Graph Memory for Experience-Guided Trajectory Selection in Autonomous Driving — https://arxiv.org/abs/2612.42869
- Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization Approach — https://arxiv.org/abs/2612.43339
- Beyond Two-Tower, Back to Local: Reproducing and Benchmarking ContextGNN for Top-K Recommendation — https://arxiv.org/abs/2612.43341
- Blocking Is Not Enough: Real-Time Item Filtering for Generative Recommendation — https://arxiv.org/abs/2612.44000
- Learning to Walk Knowledge Graphs for Long-Document Retrieval — https://arxiv.org/abs/2612.44061
- Pushes in a Burst Share Their Clicks: Randomized Evidence from a Notification Filter — https://arxiv.org/abs/2612.44087
- Label-Efficient Semantic Annotation of Driving Behavior — https://arxiv.org/abs/2612.44468
- KíLín: An Open Framework for Private AI Assistants — https://arxiv.org/abs/2612.44695
- Guaranteed Adaptive-K in Recommendations — https://arxiv.org/abs/2612.45122

## Already listed on an earlier day, still inside the look-back window (11)
- EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements? — https://arxiv.org/abs/2612.41016 (score 10)
- Clarification Timing under a Fixed Search Budget — https://arxiv.org/abs/2612.41080 (score 9)
- Invoking the rules: how editors cite policies across Wikipedia language editions — https://arxiv.org/abs/2612.40774 (score 8)
- DuplexOne: Real-Time Tool and Computer Use with a Single Full-Duplex Policy — https://arxiv.org/abs/2612.40869 (score 8)
- How Can Existing Lab Instruments Become Self-Driving? A First Look at KVM-Based Computer-Use Agents — https://arxiv.org/abs/2612.40874 (score 8)
- Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback — https://arxiv.org/abs/2612.40783 (score 7)
- Ask2Attack: Manipulating LLM Tool Selection through Self-Reported Preferences — https://arxiv.org/abs/2612.40575 (score 6)
- AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation — https://arxiv.org/abs/2612.41209 (score 6)
- SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback — https://arxiv.org/abs/2612.40880 (score 4)
