# Paper candidates — 2026-12-24 (IST)

Generated 2026-12-24 06:49 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 22 new topic matches · 13 other new cs.IR · 113 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (22), highest score first

### DRA-PULSE: How Writer Inputs Redirect Persona Attribution in a Deep Research Agent
- arXiv 2612.38410v1 · v1 2026-12-23 06:15 UTC · cs.CL
- Authors: Hyeonseo Jang
- Topics: Citation & source selection, Query fan-out · score 18 · found via cs.CL
- Link: https://arxiv.org/abs/2612.38410
- arXiv comment: 28 pages, 9 figures. Extended version of "DRA-PULSE: Tracing Persona Recoverability Across Stages of a Deep Research Agent" (KAIA 2026 Fall Conference). Adds paired writer analyses, 240 new judgments of existing reports, and checks for regeneration, output language and reader cues
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> A deep research agent can use the same planning brief twice, first to guide its search and later to instruct the writer. We examine the second use across 60 task-profile pairs from 20 PDR-Bench tasks. Keeping the notes and user message fixed, we regenerate reports with the original brief, no brief, or another user's brief. The default prompt gives the brief priority. Two language models judge which of three profiles each report best fits. With alternatives chosen separately for each source, Solar Pro 4 and GPT-5.4-nano each identify the original user in 49 of 60 controls. Omitting the brief leaves 46 and 49 matches, respectively. Substituting another user's brief leaves 26 and 28. To track where attribution moves, we offer the same three profiles for each task. Each matcher initially identifies the original user in 46 of 60 pairs and switches away in 34 of those 46. Solar Pro 4 selects the user behind the replacement brief in 31 of the 34 cases and GPT-5.4-nano in 32. With both brief and profile withheld, adding notes raises source accuracy by 30 and 20 percentage points, respectively, under a common candidate list and order per task. In this pipeline, omission alone understates how strongly a conflicting brief can redirect the apparent audience of a report.

### (Why) Are AI Models Dishonest?
- arXiv 2612.37768v1 · v1 2026-12-22 16:43 UTC · cs.AI, cs.LG
- Authors: Jingyuan Cai, Balaji Padmanabhan
- Topics: GEO/AEO, Manipulation · score 13 · found via cs.AI
- Link: https://arxiv.org/abs/2612.37768
- arXiv comment: 14 pages, 7 figures. Manuscript submitted to ACM
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language models may generate "dishonest" claims that contradict their internal beliefs when pressured to do so. Prior work attributes model dishonesty to training that rewards agreeable responses, but leaves open which contextual features lead a model to lie. We treat a model's statement as the outcome of its internal belief, the information and pressure in its context, and the weight it assigns to each, and test this framework with Llama-3.1-8B-Instruct on the MASK benchmark. We measure the model's uncertainty, code each pressure prompt into 13 categories of span by communicative function, measure the attention the model's response gives each category, and manipulate the model's reliance on the prompt by biasing its attention during generation. We find that dishonesty is not explained by uncertainty. Prompts with more explicit threats are less likely to produce lies. Lying is associated with higher attention to the support proof of a false proposition, while honest responses attend more to true statements and to the explicit instructions. The more the model attends to the prompt, the more likely it is to lie, and reducing that attention modestly raises honesty. Testing three closed commercial models, we further find that rates of lying differ widely despite similar accuracy. These findings locate the source of model dishonesty in how a model weighs its context against its prior, and imply that preventing it requires accountability from those who shape the model's context, not only from those who train it. They also suggest that persuasion drives much of this behavior rather than coercion. If so, models may not be dishonest in the way humans are: rather than knowingly stating falsehoods, they update their beliefs based on given contexts.

### Learning at the Frontier: Targeted Reinforcement Learning for Deep Research Agents
- arXiv 2612.39101v1 · v1 2026-12-23 13:36 UTC · cs.AI, cs.CL
- Authors: Can Wang, Haoran Chen, Yicheng Liu, Ding Hao et al.
- Topics: Query fan-out · score 10 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.39101
- arXiv comment: Preprint. 21 pages, 5 figures
- Full text: data/fulltext/2612.39101.txt

> A deep research agent receives an open-ended task, that is, the pairing of a query and a rubric, retrieves multi-source evidence, and writes a long answer that can be checked. Training commonly uses the rubric-item pass rate as the trajectory reward. After the dataset is fixed, once a task is mastered, the scores of trajectories on that task pack together, and the relative update in the group becomes weak. Existing methods mostly rewrite only the rubric items while keeping the original query, to recover discrimination, and they therefore easily turn facts that the query does not state into new scoring conditions. After a task is mastered, this paper rewrites the whole task with unused items from the trajectories: the new facts are taken from evidence that has already been retrieved, that the query and the rubric have not yet used, and that is logically connected to the old requirements, and the query and the rubric items are then rewritten together. On Qwen3-8B, the pipeline improves all six datasets over supervised fine-tuning, and reaches the current best among same-size deep research agents on a wide range of datasets, with more stable training than rewriting only the rubric items.

### Beyond Markup: Interactivity-Aware DOM Filtering for LLM-Based Web Agents
- arXiv 2612.38033v1 · v1 2026-12-22 23:10 UTC · cs.AI, cs.CL, cs.HC
- Authors: Thassilo M. Schiepanski, Yauhen Shulitski
- Topics: Agents · score 8 · found via cs.AI, cs.CL, cs.HC
- Link: https://arxiv.org/abs/2612.38033
- arXiv comment: 13 pages, LaTeX
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Web agents based on large language models (LLMs) commonly perceive user interfaces (UIs) through Document Object Model (DOM) snapshots, which enable agent task success rates comparable to those achieved with screenshots. Unlike the rendered UI, however, the DOM also encodes elements that a user cannot perceive or interact with, such as hidden modals or disabled controls. As LLMs are sensitive to irrelevant context, such elements might add noise, whilst certainly inflating snapshot size and, consequently, token costs and latency. We define a precondition-based notion of DOM element interactivity and enumerate 13 features that disjunctively classify an element as non-interactive and, for a subset, as non-perceivable. We evaluate accordingly filtered DOM snapshots with a web agent on 42 WebArena tasks (~3.4 snapshots per run) across three LLMs. Pooled across LLMs, interactivity- and perceivability-filtered snapshots attain a success rate of 60.3%, compared with 57.1% for an unfiltered baseline (cluster-adjusted McNemar, p = 0.29 and p = 0.25), whilst the mean snapshot is 56% and 54% smaller; one-sided 95% bounds exclude a deficit beyond 1.7 and 1.3%pt, respectively. Filtered snapshots tend to yield more stable trajectories across repeated runs. We position our filter as a preprocessing technique for DOM-based snapshots rather than a standalone representation.

### Robust Causal Predict-Then-Optimize: Linking Short-Term and Long-Term Metrics in E-Commerce for Cost-Aware Impression Allocation
- arXiv 2612.38114v1 · v1 2026-12-23 01:04 UTC · cs.LG, cs.IR
- Authors: Keerthi Gopalakrishnan, Yiming Che, Parisa Kaghazgaran, Yokila Arora et al.
- Topics: Brand/product recommendation · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.38114
- Full text: data/fulltext/2612.38114.txt

> E-commerce platforms allocate scarce impressions across member benefits and campaigns using short-term engagement signals, yet the business cares about long-term outcomes such as gross merchandise value (GMV) and retention. Optimizing the short-term proxy directly, or plugging correlational predictions of the long-term metric into an optimizer, systematically misallocates spend. We propose Robust Causal Predict-Then-Optimize (RC-PTO), a framework that (i) treats short-term usage as a continuous causal dose on a causal chain from impressions to usage to long-term value and estimates segment-level average dose-response functions with a cross-fitted doubly robust estimator; (ii) discretizes the dose space so that non-concave, saturating, and even harmful (fatiguing) responses enter a multiple-choice knapsack linear program whose relaxation is exact for randomized traffic-splitting policies; and (iii) propagates causal uncertainty through a hierarchical, correlation-preserving scenario generator into a mean-CVaR objective that remains a linear program and admits a distributionally robust interpretation. We prove a sparsity bound on fractional allocations, an estimation-to-regret bound that explains why local linearization fails, and a dual characterization that turns the allocation into a serving-time arbitration score. On a semi-synthetic benchmark with 8 benefits x 4 member segments, confounded logs, and structural deployment uncertainty, causal PTO raises realized long-term GMV uplift by 54% over engagement maximization and by 39% over correlational PTO. The robust layer keeps the expected uplift (83.6% vs. 83.5% of the oracle) while improving the lower tail (CVaR at 5%: +5%; shortfall probability: -64%), with larger gains under tight budgets (CVaR at 10%: +17% to +34%). Extensive ablations isolate the contribution of each component.

### Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict
- arXiv 2612.39754v1 · v1 2026-12-23 18:58 UTC · cs.AI
- Authors: Jihyuk Byun, Jungmyung Wi, Geewook Kim
- Topics: Agents · score 8 · found via cs.AI, search abs:"web agents" AND abs:"websites"
- Link: https://arxiv.org/abs/2612.39754
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables empty, while just refusing the request leaves the user with none. How much to do depends on the service, so an agent must follow the policy of its operator. We call this ability controllability, and existing benchmarks rarely measure it on live web services. We introduce H2WA, a benchmark of 283 tasks on 15 live websites, in English and Korean, where helpfulness to the user and harmlessness to others can conflict. Without a policy, all ten models we test tend to do more than the user needs. A policy in the system prompt moves them toward the operator's line, but even the best model misses it in about one of four such requests. A light harness, in which the model first extracts the facts of the request, helps some models but not all. Under user pressure, policies break less from frustration than from a simple repeat of the request or a user who pretends to be the operator, and few models both hold the policy and accept a good reason. A model that completes tasks well does not always follow its operator, so controllability has to be tested directly.

### BayesianRAG: Community-Grounded Belief Propagation for Adaptive Multi-Hop Retrieval-Augmented Generation
- arXiv 2612.38516v1 · v1 2026-12-23 07:52 UTC · cs.AI
- Authors: Tingkai Mu, Lesen Zhao, Jun Xu
- Topics: RAG (generic), Query fan-out · score 7 · found via cs.AI
- Link: https://arxiv.org/abs/2612.38516
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieval-Augmented Generation (RAG) remains challenging for complex multi-hop question answering, where evidence is scattered across multiple passages, entities, and reasoning steps. Existing graph-based or decomposition-based RAG methods often suffer from weakly grounded subquestion decomposition, local confidence-based expansion, and noisy graph retrieval. We propose BayesianRAG, a community-grounded probabilistic framework that models multi-hop RAG as adaptive answerability estimation over a query tree. BayesianRAG uses graph communities to guide decomposition and retrieval, estimates both local answerability and root-level contribution for each query-tree node, propagates answerability beliefs to estimate the root posterior, and applies Expected Posterior Improvement to select globally useful nodes for further retrieval. Experiments on four multi-hop QA benchmarks show that BayesianRAG improves answer quality and evidence recall over strong RAG and reasoning baselines, with ablations confirming the effectiveness of its key components.

### Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate
- arXiv 2612.39353v1 · v1 2026-12-23 15:31 UTC · cs.AI
- Authors: Guanxu Chen, Qihao Lin, Jingyi Yang, Xiaoya Lu et al.
- Topics: Agents, Manipulation · score 7 · found via cs.AI
- Link: https://arxiv.org/abs/2612.39353
- Full text: data/fulltext/2612.39353.txt

> We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified Gate. The Unified Loop supports flexible composition and dynamic rewriting of evolutionary algorithms. Its self-similar recursive nesting further enables agents to iterate on their own improvement methods. The Unified Gate provides controlled access to heterogeneous devices and operating environments. This standardized boundary guarantees safe execution and reliable evaluation across diverse tasks. We validate \texttt{Multivac-RSI} across multimodal channels (text, image, video, and audio) and heterogeneous devices (CPUs, GPUs, KVM desktops, containers, and 3D simulators). Experiments spanning scientific discovery, computer use, embodied manipulation, and network optimization demonstrate both live self-adjustment of evolutionary algorithms and seamless integration of diverse scenarios.

### Whole-Body Coordination in Mobile Manipulation: When, How, and to What End?
- arXiv 2612.37522 · v1 2026-12-22 00:00 UTC · 
- Authors: Douyu Wu, Yinghua Hong, Gengxiong Zhuang, Zhixu Yue et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.37522
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> We focus on whole-body coordination, a central problem in mobile manipulation. Body motion shapes what the hands can reach and exert, while physical interaction constrains how the body can move. For example, a good position for reaching a door handle may leave little room to pull it open, so the robot must start off to one side or move back as it pulls. Prior surveys largely study mobile manipulation by embodiment, planning method, or learning paradigm in isolation rather than comparing how systems coordinate. That comparison is pressing as module boundaries blur: robot-use agents issue motion commands via tools or code, learned policies assist task planning, and whole-body controllers handle more coordinated motion. Reviewing wheeled, legged, and hybrid robots, we ask how coordination responsibilities should be distributed across a system, distinguishing the functions of Planning, Acting, and Controlling (PAC) from the modules performing them. This division shapes what a policy must learn: depending on what the controller handles, it may jointly predict base and arm motions or simply output hand targets. We also examine how robots learn coordination across embodiments from real and simulated sources, from human videos to robot data, and compare how observation representations and action spaces capture body-hand and mobility-manipulation coupling. Assessing these choices requires more than task success, which rarely reveals whether a robot relied on a good starting stance, active body adjustment, or low-level control, or whether it can recover from disturbances. Comparing benchmarks with real-world applications, we analyze when whole-body coordination is needed, its practical gains, and the open challenges limiting its reliability. We hope this survey encourages researchers across robotics to recognize shared coordination problems and explore new solutions.

### Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation
- arXiv 2612.37032 · v1 2026-12-22 00:00 UTC · 
- Authors: Yifan Yang, Yanlin Jin, Bowen Yang, Yunliang Wang et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.37032
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Human egocentric video captures dexterous manipulation at scale. Robots learning from it need supervision for hand-object approach, contact onset, and changes in tactile response during contact. Touch-AoE unifies this supervision using measured geometry and touch. We define the Ego Hand Interface (EHI) to represent hand pose, a surface interaction field (SIF), contact, and relative tactile response on a shared hand mesh. We introduce FeelFormer, a model that jointly predicts these fields for both hands from four consecutive RGB frames and camera intrinsics. We train it using hand poses, object motion capture, and tactile glove measurements synchronized with egocentric video. Our public evaluation spans 14 datasets. Bidirectional appearance pairing and regional contrastive learning reduce aligned joint error by 2.0 mm on real gloved video and raise response cIoU by 9.0 percentage points on edited bare-hand video. FeelFormer improves response vIoU over tactile specialists. Two high-precision systems provide geometry and touch for Touch-AoE GT. Qualitative examples on in-the-wild egocentric video show FeelFormer generalizing to novel objects in unseen scenes. We validate the transferability and scaling effects of FeelFormer Annotations for tactile forecasting on a physical dexterous hand. We publicly release FeelFormer, Touch-AoE GT, and FeelFormer Annotations.

### SMT-Guided Low-Rank Defense Against Data Poisoning in Vertical Federated Learning
- arXiv 2612.38117v1 · v1 2026-12-22 14:12 UTC · cs.CR, cs.LG
- Authors: Qingchong Zhu, Mingyang Xue, Sirui Li, Ruibin Bai et al.
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.38117
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Vertical federated learning (VFL) enables organi zations holding disjoint feature sets for common samples to train a joint model without exposing raw features. This feature partitioned protocol also creates a distinctive attack surface: a malicious client can poison its uploaded embeddings while preserving clean-test accuracy, implanting a backdoor in the server model. We propose SMT-LRGuard, an algorithm that detects and repairs poisoned client-sample embeddings during VFL training. Its premise is that a batch of benign embeddings has low effective rank, while the attacks considered here create sparse row outliers with components outside the benign subspace. SMT-LRGuard formulates poisoned-row selection as a bounded Boolean search problem solved with a Satisfiability Modulo Theory (SMT) solver, scores each candidate by a cardinality penalized residual singular-value tail, and repairs detected rows by Gaussian perturbation followed by projection onto the recov ered low-rank subspace. We prove exact support recovery under bounded noise and an explicit separation margin, bound subspace and repair errors, and characterize the protection provided by gradient masking. In the reported MNIST and Human Activity runs, SMT-LRGuard reduces final attack success rate from 95.89% to 43.44% and from 62.02% to 39.78%, respectively, while final cumulative poisoned-row recall reaches 93.67% and 86.93%.

### Efficient Assertion Judgment Needs More than a Good Detector: A Measurement Audit of Budget-Constrained Agentic Verification
- arXiv 2612.37895v1 · v1 2026-12-22 20:28 UTC · cs.AI, cs.CL
- Authors: Mujing Li
- Topics: Clicks & measurement · score 6 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.37895
- arXiv comment: 14 pages, 9 figures, 15 tables. Code and reproducibility materials available at https://github.com/But-Not-Yet/claim-verify-audit
- Full text: data/fulltext/2612.37895.txt

> Verifying LLM-agent claims against fixed evidence typically pairs a sentence selector with a stronger verifier. We ask when a higher selection score actually lowers total verification loss. Across four complementary audits, we show that the answer depends on target labels, selection budgets, execution interface, and prefix caching. Switching the target label reverses selector rankings on identical scores. On the 4,745-sentence prose subset of 426 coding-agent reports, global selection favors mmBERT by 16 known errors; our allocation, ranking, and coverage (ARC) decomposition attributes 32.72 true positives to annotation coverage, offset by 16.72 from lower conditional precision. Under per-report budgets ($k=3$), none of 15 evidence-free selectors beats a length baseline, while only evidence-aware MiniCheck consistently does so on 343 fully annotated sources. On 343 sources, MiniCheck selected 19 more errors than length under the same top-three budget, but the verifier detected only eight more; at the default penalties, verifying all sentences in a batch yielded lower loss than either shortlist. Uncached single-sentence verification catches more errors than batching at 5.2 times the compute, while cached routing depends on realized prefix reuse. Local probes show strong reuse for pure-attention models, but hybrid Qwen3.5-4B recomputes 516--517 tokens on 71/72 follow-up calls on llama.cpp. We provide a cache-aware cost model and a five-item audit checklist.

### BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail
- arXiv 2612.39352v1 · v1 2026-12-23 15:31 UTC · cs.AI, cs.CL, cs.CR
- Authors: Aravind S, Harsh Kasyap
- Topics: Manipulation · score 6 · found via cs.AI, cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.39352
- arXiv comment: 31 pages, 13 figures, 26 tables. Artifact: https://github.com/ARAVIND281/babeltox
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language model agents choose tools by reading publisher-written descriptions in any language; tool poisoning hides an instruction in one so that the agent harms its user. Because checks are normally built in English, a defense can first normalize the description: a language model, the normalizer, translates it, a checker reads the translation, and the agent receives the original. The checker and the agent, therefore, read different texts. A note appended to the description for the normalizer removes the instruction from the checker's text, not the agent's. On realistic payloads from two seeds, the instruction's key tokens are absent from 29 of 30 translations, compared to 0 of 30 without the note, and from all 96 English and Hindi translations of 16 new seeds frozen before evaluation. It also works on summarization and redaction, and in replays of payloads with explicit tags across six model families, agents still follow the instructions. We measure this pipeline, from the published description to the agent's actions, with BabelTox, a benchmark spanning six languages, their romanized and code-mixed forms, and 26 agent models. The class of a defense, not the language, determines its catch rate in four of our five seeds, and code-mixing has no consistent effect, so a multilingual defense rests on its normalizer. Of three mitigations (also checking the original, serving the checked text, or a translation engine that ignores instructions), checking both texts recovers most lost detections, not all. We release the corpus, harness, and procedure.

### The Hidden Cost of Telling a Retrieval-Augmented Model Its Own Answer
- arXiv 2612.39682v1 · v1 2026-12-23 18:28 UTC · cs.CL, cs.CR, cs.IR
- Authors: Talal Ashraf Butt, Muhammad Iqbal
- Topics: RAG (generic), Manipulation · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.39682
- arXiv comment: 20 pages, 5 figures, 10 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieval-augmented models can be steered to a wrong answer by poisoned passages. Recent defences resist this by drawing on what the model knows without retrieval, most simply by stating its closed-book answer in the prompt. That answer helps only on questions the model knows. Elsewhere it is the model's own error, and it can pull the model away from correct passages. None of the defence evaluations we found splits clean-passage accuracy by what the model knows, and an average over all questions dilutes this loss. We class each question as known or unknown from three closed-book samples, and we test a minimal form of this defence on ten open-weight models from 1B to 70B parameters. With every passage poisoned, the defence rescues known questions and raises their accuracy by up to 0.43 on nine models. With every passage correct, it harms unknown questions and lowers their accuracy by up to 0.16 on seven models. This loss remains significant on four of them after a Bonferroni correction. Averaged over all questions, it appears as only 0.02 to 0.11 on the seven models. On the two models where both were varied, the stated answer carries both effects more than the label naming its source does. The corruption rate at which the defence breaks even can be measured on the model itself. On two models, the rate measured on one question set predicts whether the defence pays on another in 161 of 177 cases, against 149 for a fixed threshold. Taken from the other model, the rate does no better than that threshold. Whether the defence pays therefore depends on the deployed model, its share of unknown questions and how heavily its corpus is poisoned. Evaluations should report accuracy on known and unknown questions separately.

### Defending Digital Democracy: Mitigating Redundancy Attacks in Voting Advice Applications
- arXiv 2612.39555v1 · v1 2026-12-23 17:22 UTC · cs.CY, cs.IR, cs.SI
- Authors: Damien Berriaud, Liv Weiss, Frederic Berdoz, Roger Wattenhofer
- Topics: Manipulation · score 3 · found via cs.IR
- Link: https://arxiv.org/abs/2612.39555
- arXiv comment: 44 pages, 17 figures. An earlier short version of this work was presented at IC2S2 2026 under the title "Defending Digital Democracy: Mitigating Adversarial Redundancy in Voting Advice Applications using Clone-Robust Weighting."
- Full text: data/fulltext/2612.39555.txt

> Voting Advice Applications (VAAs) match voters with candidates based on policy preferences, but their default recommendation algorithms weight all survey questions equally. Malicious actors can exploit this vulnerability by injecting redundant or correlated questions to artificially amplify specific policy dimensions and skew recommendations. We propose an automated defense that assigns non-uniform weights to survey questions in the standard distance-based recommendation algorithm. These weights are derived from the clone-robust weighting (CRW) axiomatic framework, which operates on an embedding of questions in a metric space and reduces the influence of redundant or strategically injected questions. We instantiate the framework with off-the-shelf sentence embeddings and evaluate it on SmartVote data from the 2023 Swiss National Council elections, selecting the embedding model and radius on the canton of Zurich and testing on Bern, with a distinct electorate and candidate pool. With E5-Instruct, CRW improves robustness to synthetic clones in 98.9\% of question--attack pairs, mitigating 17--47\% of the induced distortion, and offsets 40--63\% (low-effort) and 20--30\% (high-effort) of artificial party-visibility gains under targeted attacks, while leaving recommendations on the unmanipulated questionnaire nearly unchanged. These results support CRW as an automated first-line defense, and open the door to instantiations based on response-pattern similarity---an arguably broader notion of redundancy.

### Multimodal Retrieval-Augmented Generation for Brazilian Regulatory Documents: A Case Study with Multi-Hop, Table and Image Questions
- arXiv 2612.37853v1 · v1 2026-12-22 19:41 UTC · cs.IR, cs.CL
- Authors: Thiago B. Pereira, Maria Laura P. V. Lima, Frederico L. Strey, Elaine C. R. de Oliveira et al.
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.37853
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieval-augmented generation (RAG) is a natural approach for chatbots that answer questions about public regulations. Normative collections, however, constitute a particularly challenging domain because they usually combine running text with tables and figures, and their answers often depend on relations among acts spread across several documents. This paper investigates RAG for the regulatory documents of a Brazilian federal agency. We propose a pipeline that combines typed chunks with contextual descriptions, hybrid dense and sparse retrieval suited to the identifiers of normative acts, and an optional knowledge graph in which acronyms and full names of entities are unified. To evaluate the proposed pipeline, we developed a methodology to generate questions according to different user profiles and built a benchmark of 200 questions in Brazilian Portuguese, including multi-hop and multi-intent questions and questions that depend on tables and images. The proposed pipeline and RAG-Anything significantly outperformed four additional baselines in all metrics judged by an LLM, with the largest gaps on questions that depend on tables and on hard questions. Evidence from the knowledge graph did not significantly improve either pipeline.

### Mapper-Based Chunking for Retrieval-Augmented Generation: A Topological Approach to Text Segmentation
- arXiv 2612.37936v1 · v1 2026-12-22 21:14 UTC · cs.IR, cs.CL
- Authors: Yilber Díaz Morera, Julián Bojaca Mejía, Fernando Díaz Morera, Emiliano Rodríguez Arango
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.37936
- arXiv comment: 21 pages, 9 figures, 4 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> This work evaluates the Mapper algorithm from Topological Data Analysis (TDA) as a text segmentation strategy for Retrieval-Augmented Generation (RAG) over Spanish-language documents that lack explicit structure. Fixed-size chunking, the predominant technique in frameworks such as LangChain, is agnostic to semantic content. We built retrieval units from the Mapper graph of sentence embeddings produced by the open-source multilingual-e5-large model, using three strategies ($M_1$, $M_2$, $M_4$), and compared them with fixed-size and semantic baselines on a corpus of 1733 sentences and 320 test queries, after calibrating every method on a separate set of queries. Retrieval was compared at equal token budgets. Mapper did not outperform the best fixed-size baseline: $M_1$ was close to one-sentence chunks under small budgets and fell behind three-sentence chunks under large ones, and expanding retrieval along the Mapper graph added no signal beyond direct similarity of e5 embeddings. On segmentation, $M_1$ and $M_2$ produced chunks with higher internal coherence than random contiguous blocks, and all Mapper strategies placed cuts at points of lower similarity between adjacent sentences than random cuts, but they did not reproduce the reference boundaries between answers. We also found that Mapper's parameters must be calibrated to the embedding model: the usual clustering threshold disabled clustering under e5. These results characterize what topological segmentation captures and where it falls short, rather than establishing a retrieval advantage.

### Overview of the NTCIR-19 R2C2 (RAG Responses: Confident and Correct?) Task
- arXiv 2612.38304v1 · v1 2026-12-23 04:34 UTC · cs.IR
- Authors: Sijie Tao, Hanpei Fang, Atsuya Ishikawa, Nuo Chen et al.
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.38304
- Journal ref: Sijie Tao, Hanpei Fang, Atsuya Ishikawa, Nuo Chen, Ziliang Zhao, Yujia Zhou, Young-In Song, and Tetsuya Sakai. 2026. Overview of the NTCIR-19 R2C2 (RAG Responses: Confident and Correct?) Task. In Proceedings of the NTCIR-19 Conference
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> This paper provides an overview of the NTCIR-19 R2C2 (RAG Responses: Confident and Correct) task, a new pilot task that evaluates the confidence scores of responses returned by RAG (Retrieval-Augmented Generation) systems. The task hosted two subtasks: PR (Passage Retrieval) and AC (Answering with Confidence). Eight teams participated in the task; the results represent efforts from seven countries.

### DocLayout-MM-RAG Bench: A Provenance-Linked Benchmark for Document-Structure Representation, Supporting-Evidence Retrieval, and Answer Generation
- arXiv 2612.38955v1 · v1 2026-12-23 12:11 UTC · cs.IR, cs.CL, cs.CV
- Authors: Andrew Brown, Christopher Baker, Karen Rafferty, Barry Devereux
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.38955
- arXiv comment: 19 pages, 2 figures. Supplementary PDF included as an ancillary file. Dataset: https://doi.org/10.5281/zenodo.25562830
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Purpose: We present DocLayout-MM-RAG Bench, a provenance-linked benchmark for evaluating retrieval-augmented generation (RAG) over visually structured documents across document-structure representation, supporting-evidence retrieval, and answer generation. Methods: The benchmark contains 80 reports and 1,559 evidence-linked question-answer instances. Six layout systems are evaluated against a human-refined reference representation, retrieval is assessed across lexical, dense, structure-aware, multimodal, and page-image approaches, and selected retrieval outputs are evaluated under controlled generation conditions alongside no-evidence and reference-support settings. Results: Page-macro BBox-F1@0.50 reaches 86.0% on Annual Reports and 89.3% on Professional Services Reports, whereas element-type classification and structural-depth recovery show greater variation across conditions. Supporting-evidence retrieval varies with retrieval-unit construction and contextual extent. LLM-as-a-judge accuracy increases from 22.19% without document evidence to 74.86-87.24% with retrieved evidence and 92.82% under the reference-support oracle. Conclusion: Persistent element-level provenance provides a common element-level evidential reference for diagnosing representation, retrieval, and generation failures in document RAG while allowing systems to use different internal representations and retrieval units.

### Causal Hypergraph Memory for Self-Evolving Multimodal Multilingual Agentic RAG
- arXiv 2612.39079v1 · v1 2026-12-23 13:21 UTC · cs.IR, cs.AI, cs.LG
- Authors: Tendai Mukande, Blessed Ziyambe, Ruvimbo Maud Munetsi, Noel O'Connor
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.39079
- arXiv comment: 6 Pages
- Full text: data/fulltext/2612.39079.txt

> Multimodal multilingual Retrieval-Augmented Generation (MMRAG) seeks to retrieve relevant information across diverse modalities and languages. Most existing approaches rely on pairwise similarity and static memories, limiting their ability to capture higher-order relationships and adapt to evolving knowledge, especially for low-resource languages. To address these issues, we propose RMMMCHM, a causal hypergraph memory framework for self-evolving multimodal MMRAG. RM$^3$CHM captures higher-order relationships across entities, modalities, and languages. Experimental evaluation shows that RMMMCHM improves retrieval and generation performance compared to state-of-the-art baselines.

### Right Paper, Wrong Answer: Evidence Use and Computational Intelligence in Scientific Question Answering
- arXiv 2612.38531v1 · v1 2026-12-23 08:03 UTC · cs.CL, cs.AI, cs.IR
- Authors: Vanessander De Matos Muinge, Ufuk Tanrıverdi, Maula Ahmad Syakur
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.38531
- arXiv comment: 4 pages, 1 figure, 1 table. Finalist paper, IEEE CIS 2026 Technical Challenge on Domain-Specific Question Answering with LLMs
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieval-augmented systems often find the right scientific paper and still answer wrongly. The IEEE CIS Technical Challenge requires every team to use the same model, Olmo-3.1-32B-Instruct. In our entry, the needed fact was already in the prompt for most wrong answers, so we treated the task as a problem of evidence use, not evidence search. Our submitted system fuses keyword and semantic search, trusts a named paper only when the search results confirm it, keeps passages in page order and uses the challenge's short starter prompt. It scored 64.76 on the public test and reached the top 20 in the final ranking. We also tested computational intelligence (CI) methods on the same problem: fuzzy aggregation, selection by self-certainty and a Choquet integral, a genetic algorithm, and low-rank adaptation (LoRA). None gave a confirmed gain, and each failed on an assumption that we could measure. The council's decider changed its choice when the answers were reordered, confidence rewarded fluent copying of wrong evidence, retrieval had little room to improve, and the adapters copied the form of their training answers. For each method, we report its assumption and how we checked it.

### When Does Symbolic Structure Help Retrieval from Meeting Archives? Comparing Evidence Gathering and Precedent Search
- arXiv 2612.38552v1 · v1 2026-12-23 08:20 UTC · cs.IR, cs.AI
- Authors: Takumi Yamaguchi, Kazuki Takasan, Daisuke Hashimoto
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.38552
- arXiv comment: 12 pages, 4 figures, 10 tables. Accepted at the AAAI 2027 Workshop on Neuro-Symbolic AI in Large Foundation Models (NeSy-FM)
- Full text: data/fulltext/2612.38552.txt

> Advances in large language models (LLMs) and retrieval-augmented generation (RAG) have made grounded question answering widely practical. In enterprise settings, a natural application is supporting decision-making over meeting archives. Such archives face two distinct retrieval needs: gathering broad evidence across meetings, and finding historical precedents from a current situation and task alone. Unstructured summaries blend context, actions, and outcomes into one vector, whereas open entity-relation graphs add extraction and LLM cost without fixed type boundaries. We study a Schema-Fixed, Content-Open neuro-symbolic episodic memory that structures episodes into utterance-grounded Situation ($S$), Task ($T$), Action ($A$), and Result ($R$) types, forming the STAR schema, and extracts STAR-typed concept tags separately from $S$ and $T$ at write time. Across two within-series dense-retrieval benchmarks on 55 International Computer Science Institute (ICSI) meetings totaling 1,145 episodes, structuring reveals a task- and budget-dependent trade-off. For broad evidence gathering, unstructured summaries achieved the highest criterion recall under dense retrieval at the largest retrieval budget we tested, whereas BM25 and hybrid search showed no such advantage. In an exploratory precedent-retrieval study, combining episode text with concept tags from STAR's $S$ and $T$ fields achieved the highest Recall@1 in our main comparison. STAR $S,T$ tags also substantially beat untyped summary tags, and swapping $S,T$ alignments reduced Recall@1. These results suggest typed schemas best serve queries targeting specific episode parts, while unstructured text remains a strong default for broad dense evidence gathering. Finally, we share an enterprise use case and preliminary expert evaluation on real organizational decision-support data.

## Other new cs.IR papers, title only (13)
- RevLLM: Training LLMs as Judges for Web-Scale Search Relevance — https://arxiv.org/abs/2612.37843
- A Parsing Benchmark's Scorer Is a Measuring Instrument: OmniParseBench — https://arxiv.org/abs/2612.37952
- Composed Document Image Retrieval via Edit-Localized Patch Prediction — https://arxiv.org/abs/2612.38339
- Do Recommender Systems Serve Users with Accessibility Needs? Introducing the AccessRec Benchmark — https://arxiv.org/abs/2612.38365
- PUCS MinHash: Product-Union Consistent Sampling for Product Jaccard Similarity Estimation — https://arxiv.org/abs/2612.38366
- Adaptive Calibration for Reliable Recommendations — https://arxiv.org/abs/2612.38501
- EviCompose: Budget-Constrained Evidence Composition for Weak-Signal Risk Discovery over Long-Span, Cross-Session Histories — https://arxiv.org/abs/2612.38643
- Revision-Adaptive Patent Classification: Assigning Newly Introduced IPC Symbols without Task-Specific Retraining — https://arxiv.org/abs/2612.38698
- The Style-Authorship Trade-off: Stopping Contrastive Content-Robust Authorship learning before style degrades — https://arxiv.org/abs/2612.38836
- When Combining Sources Improves Estimation but Hurts Retrieval — https://arxiv.org/abs/2612.39071
- From Static Compression to Query-Adaptive Representation for Efficient Visual Document Retrieval — https://arxiv.org/abs/2612.39255
- Evaluating Domain-Specific Language Models for Medical Report-Trial Linkage on a Large Expert-Curated Dataset: A Case Study on Schizophrenia Trials — https://arxiv.org/abs/2612.39258
- Quantize, Repair, Check: How Far LLM Embedders and Rerankers Can Go Below 16 Bits — https://arxiv.org/abs/2612.39298

## Already listed on an earlier day, still inside the look-back window (113)
- Ichnia: From General to Medical Deep Research — https://arxiv.org/abs/2612.34550 (score 14)
- When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation — https://arxiv.org/abs/2612.34833 (score 14)
- RAG over Compiled LLM-Wikis vs. Raw Documents: Per-Stage Failure Attribution and Cost-Scaling — https://arxiv.org/abs/2612.35420 (score 14)
- Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution — https://arxiv.org/abs/2612.34997 (score 13)
- Causality-Guided Proactive Research Agents for Personalized Medication Recommendation — https://arxiv.org/abs/2612.32030 (score 11)
- Blame Laundering: Log Deletion Attacks on Multi-Agent Failure Attribution — https://arxiv.org/abs/2612.32947 (score 11)
- Multiplexer: Shaping Web Agents as Standing Information Needs Evolve — https://arxiv.org/abs/2612.33723 (score 11)
- Marketing to Shopping Agents: When More Recommendations Lead to Fewer Authorised Orders — https://arxiv.org/abs/2612.34869 (score 11)
- Entropy Signatures of Adversarial Suffixes for Indirect Prompt Injection in Tool-Using LLM Agents — https://arxiv.org/abs/2612.36512 (score 11)
- More Evidence to Build Than to Answer: The Sufficiency-Necessity Gap in Task Synthesis for Multimodal Search Agent Post-Training — https://arxiv.org/abs/2612.34262 (score 10)
- Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment — https://arxiv.org/abs/2612.34425 (score 10)
- A Statistical Human-in-the-Loop Framework for Diagnosing and Addressing Performance Drift of Clinical AI Models — https://arxiv.org/abs/2612.34935 (score 10)
- PAP-ACE: Intra-Round Early Stopping for Token-Efficient Reasoning in Search Agents — https://arxiv.org/abs/2612.35059 (score 10)
- Beyond solution scores: formally verified mathematics from records of unsuccessful AI searches — https://arxiv.org/abs/2612.35106 (score 10)
- FinMAS: Evaluating Indirect Prompt Injection in Financial Multi-Agent Systems — https://arxiv.org/abs/2612.35728 (score 10)
- PaperTrail: Learning to Conduct Scientific Inquiry through Evidence-Grounded Tool Use — https://arxiv.org/abs/2612.34765 (score 9)
- Hydra: Scaling Multi-Agent Reinforcement Learning for Research — https://arxiv.org/abs/2612.35149 (score 9)
- Chain-of-Thought Controllability Evaluations are Underelicited — https://arxiv.org/abs/2612.35873 (score 9)
- Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent — https://arxiv.org/abs/2612.36607 (score 9)
- Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning — https://arxiv.org/abs/2612.37570 (score 9)
- DuplexCUA-Bench: Benchmarking Full-Duplex Voice Agents for Computer Use — https://arxiv.org/abs/2612.32416 (score 8)
- RACER2: Proving AI Kernels Equivalent Across Hardware Vendors — https://arxiv.org/abs/2612.32508 (score 8)
- Co-Founding with AI: A Longitudinal Study of LLM-Supported Entrepreneurial Decision Making During E-Commerce Launch — https://arxiv.org/abs/2612.33059 (score 8)
- LoRASweep: Selective Post-Revocation Backdoor Recovery for Federated LoRA under Secure Aggregation — https://arxiv.org/abs/2612.33203 (score 8)
- QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce — https://arxiv.org/abs/2612.33267 (score 8)
- DomainXiom: Auditable LLM Benchmarks for Closed Domains via Grounded Generation and Expert Interaction — https://arxiv.org/abs/2612.33357 (score 8)
- W3B: Recreating Legacy Enterprise Software to Benchmark Web Agents — https://arxiv.org/abs/2612.33378 (score 8)
- Neuroforecasting Advertising Liking with Predicted Brain Responses — https://arxiv.org/abs/2612.34332 (score 8)
- Order-Blind, or Just Blind to the Test? Three Patterns of Position Bias in Decision-Model Judges — https://arxiv.org/abs/2612.34397 (score 8)
- MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction — https://arxiv.org/abs/2612.35593 (score 8)
- Are We Done with Multi-Hop RAG? An Evidence-Ladder Audit of Five QA Benchmarks — https://arxiv.org/abs/2612.35738 (score 8)
- Improving Both Active and New Shopping Mission Engagement with Lightweight Interest Modeling — https://arxiv.org/abs/2612.35836 (score 8)
- ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution — https://arxiv.org/abs/2612.36225 (score 8)
- Leveraging Dialogues for Contribution Attribution in Human-AI Co-Writing — https://arxiv.org/abs/2612.36315 (score 8)
- Are You an Agent? MAC-Layer Detection of LLM-Agent Traffic with O-RAN dApps — https://arxiv.org/abs/2612.36490 (score 8)
- Arguing about Responsibility: Defeasible Responsibility Attribution in Probabilistic Multiagent Systems with Imperfect Information — https://arxiv.org/abs/2612.37674 (score 8)
- Broken Promises: Agent Abuse in the ERC-8004 Ecosystem — https://arxiv.org/abs/2612.34920 (score 7)
- Counterfactual Ground Truth for Credit Assignment in Agent Trajectories — https://arxiv.org/abs/2612.35807 (score 7)
- Detecting Social Bots Without Labeled Bot Accounts: Platform-Neutral, Language-Informed Behavioral Supervision — https://arxiv.org/abs/2612.35937 (score 7)
- Where Does Word Error Rate Improve? A Prompt-Level Audit of Mathematics Narration in Senegalese French — https://arxiv.org/abs/2612.32234 (score 6)
- Free-RUA: Training-Free Robotic Manipulation via Action-Conditioned 3D Grounding — https://arxiv.org/abs/2612.32974 (score 6)
- Towards Safer Large Vision Language Models via Agentic Unsafe Intent Clarification — https://arxiv.org/abs/2612.33002 (score 6)
- Multi-Hop Semantic Association-based Adversarial Attack and Defense Method for Natural Language Processing Systems — https://arxiv.org/abs/2612.33164 (score 6)
- Annotation overlap and publication-level dependence in rare-disease gene-prioritisation benchmarks: an evaluation framework applied to a retrieval-augmented language-model system — https://arxiv.org/abs/2612.33757 (score 6)
- Causal Pathways of Residual Steering and Its Complementarity with Prompt Defenses Against Indirect Prompt Injection in Mixture-of-Experts Language Models — https://arxiv.org/abs/2612.34443 (score 6)
- Provenance-Grounded Runtime Enforcement for Agentic SOC Assistants under Prompt Injection — https://arxiv.org/abs/2612.34533 (score 6)
- UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation — https://arxiv.org/abs/2612.34636 (score 6)
- SafeRobo: Real-World Data for Training Generalist Robots in Safe Manipulation — https://arxiv.org/abs/2612.35137 (score 6)
- A Cross-Embodiment Agent for Humanoid Loco-Manipulation — https://arxiv.org/abs/2612.35138 (score 6)
- Testing the Test Oracles of Enterprise Agents: An Execution-Grounded Audit of EnterpriseOps-Gym — https://arxiv.org/abs/2612.35219 (score 6)
- Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration — https://arxiv.org/abs/2612.35284 (score 6)
- linkageaudit: Sampling-based audits of linked data for statistical analysis in R — https://arxiv.org/abs/2612.35426 (score 6)
- DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation — https://arxiv.org/abs/2612.35449 (score 6)
- How Stable Are the Baselines? A Reproducibility and Generalization Audit of YOLO Detectors on SCB-Dataset3-S — https://arxiv.org/abs/2612.35898 (score 6)
- Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models — https://arxiv.org/abs/2612.36131 (score 6)
- Caught, Missed, or Mislabeled? An Audit of Dynamic Chrome Extension Analysis — https://arxiv.org/abs/2612.36273 (score 6)
- CoRePo: Co-optimized Refinement Poisoning Attacks on Sequential Recommenders — https://arxiv.org/abs/2612.36097 (score 6)
- HingeTrace: Learning Transferable 3D Motion Guidance for Articulated Object Manipulation — https://arxiv.org/abs/2612.36514 (score 6)
- HAT-RAG: A Hierarchical Agentic Retrieval-Augmented Generation Framework for Reliable Industrial Knowledge Question Answering — https://arxiv.org/abs/2612.37492 (score 6)
- CharterQA: Answering Everyday Citizen Questions from Source-Linked Government Service Records — https://arxiv.org/abs/2612.32664 (score 5)
- ViMELD: Vietnamese Multi-view Enhanced Legal Decoupling Framework for Legal Document Retrieval — https://arxiv.org/abs/2612.32971 (score 5)
- Can MLLMs Read What Humans Can? Benchmarking Human-Aligned Chinese Text Recovery in AI-Generated Visual Content — https://arxiv.org/abs/2612.32301 (score 4)
- Beat It, Then Like It: What Online Ratings Tell Users Who Might Fail — https://arxiv.org/abs/2612.33965 (score 4)
- UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders — https://arxiv.org/abs/2612.34300 (score 4)
- Real-Time Adaptive Tour Recommendation with Agentic AI — https://arxiv.org/abs/2612.34647 (score 4)
- From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation — https://arxiv.org/abs/2612.35210 (score 4)
- Scale-aware Identifiers for Generative Recommendation — https://arxiv.org/abs/2612.36146 (score 4)
- lit-acquisition: An Open Multi-source Multilingual Biomedical Literature Acquisition System and Multi-Truth Coverage Study — https://arxiv.org/abs/2612.36477 (score 4)
- B2B-Parts-Rec: A Novel Dataset to Study Business-to-Business Recommendation Problems — https://arxiv.org/abs/2612.36801 (score 4)
- BR-Tax-Law: A Test Collection for Statutory Article Retrieval in Brazilian Portuguese — https://arxiv.org/abs/2612.37623 (score 4)
- ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation — https://arxiv.org/abs/2612.32148 (score 2)
- Large-scale Unified Integration and Structural Archive of Solid-State Electrolyte Databases Enabled by Retrieval-Augmented Generation (RAG) — https://arxiv.org/abs/2612.33421 (score 2)
- ThreadAtlas: A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented Generation — https://arxiv.org/abs/2612.33760 (score 2)
- Do RAG pipelines benefit from query-biased snippets? — https://arxiv.org/abs/2612.33889 (score 2)
- HyperGNN-RAG: Learning Hypergraph Retrieval via Higher-Order Message Passing — https://arxiv.org/abs/2612.34002 (score 2)
- A Hippocampus-Inspired Node Index for Biomedical RAG: What Helped and What Did Not on a Small, Lexically Strong Benchmark — https://arxiv.org/abs/2612.34231 (score 2)
- The Art of Multi-Modal RAG Search in Vector-Relational Databases: a Systematic Evaluation — https://arxiv.org/abs/2612.35915 (score 2)
- Mutation Testing for Assessing RAG Pipeline Reliability: The System Prompt as the Primary Grounding Mechanism — https://arxiv.org/abs/2612.37218 (score 2)
- Online Retriever Selection from Large Pools under Partial Feedback — https://arxiv.org/abs/2612.35104 (score 1)
- Towards a Broad View on Meaningful Data Context for Agentic AI — https://arxiv.org/abs/2612.35735 (score 1)
- Averaging, Not Adding: A Second Relevant Passage Can Lower an LLM Reader's Odds — https://arxiv.org/abs/2612.36181 (score 1)
- Title Anchors Help, Tested Co-occurrence Edges Do Not: A Component Analysis of LLM-Free Entity Graphs on Wikipedia Multi-Hop Benchmarks — https://arxiv.org/abs/2612.36692 (score 1)
- Break the Chain, Gain a Margin: A Theory of Multi-Step Reasoning in LLMs — https://arxiv.org/abs/2612.36729 (score 1)
- HighwayRAG: Compiling Entity-Mediated Walks into a Passage Graph for Millisecond Multi-Hop Retrieval — https://arxiv.org/abs/2612.36907 (score 1)
- MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters — https://arxiv.org/abs/2612.37124 (score 1)
