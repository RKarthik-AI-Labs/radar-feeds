# Paper candidates — 2027-01-02 (IST)

Generated 2027-01-02 01:11 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 27 new topic matches · 14 other new cs.IR · 89 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (27), highest score first

### From Brand Preference to Position Bias: How Marketing Claims Reshape LLM Product Recommendations
- arXiv 2612.49494v1 · v1 2026-12-30 23:45 UTC · cs.IR
- Authors: Xi Chu
- Topics: Citation & source selection, Brand/product recommendation · score 16 · found via cs.IR
- Link: https://arxiv.org/abs/2612.49494
- arXiv comment: 12 pages, 2 figures, 3 tables. Code and data at https://github.com/XiChu2333/brand_and_order
- Full text: data/fulltext/2612.49494.txt

> A new brand starts winning recommendations after adding a marketing claim. Does it still win when the products switch places? We analyze 2,219 choices by three large language models. Each model chose between an established skincare brand (the incumbent) and a fictional challenger. With no added text, the incumbent won all 147 valid choices. When listed first, the challenger won a majority in 44 of 90 comparisons. In 19 of those 44, the incumbent regained the majority when the order was reversed. This happened in 13 of 20 cases with GPT-4o-mini, six of eight with Claude Sonnet and none of 16 with Gemini Flash. In a related public dataset covering four skincare tasks in English and Chinese, the challenger lost 24 of 46 first-position wins when listed second. Across 81 series in which a product attribute varied over five levels, the mean absolute gap in selection rates between positions was largest at the first improvement. For some models, a claim can weaken brand preference just enough for presentation order to decide the winner.

### GainRank: Marginal-Gain Reranking for Deep-Research Agents
- arXiv 2612.49492v1 · v1 2026-12-30 23:42 UTC · cs.IR
- Authors: Haodong Chen, Shuai Wang, Shengyao Zhuang, Guido Zuccon et al.
- Topics: Query fan-out, Agents · score 14 · found via cs.IR
- Link: https://arxiv.org/abs/2612.49492
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Deep-research agents need evidence that adds useful information as their searches progress. A relevant document may contribute little beyond previously visited documents, occupying a result slot that could otherwise present missing evidence. We study marginal-gain reranking, which favours candidates that are relevant to the main question but not yet covered by previously visited documents. A proof of concept with online LLM judges shows that reranking by marginal gain reduces agent steps compared with relevance reranking. We introduce GainRank, a compact cross-encoder that scores candidates by their marginal gain given the agent's visit history. It is trained on gain labels derived offline from Qwen3.5-27B judgements of relevance and coverage, without access to gold answers. Across four first-stage retrievers with Tongyi, GainRank improves answer accuracy over no reranking by an average of 7.0 percentage points on InfoSeek-Eval and 8.0 points on BrowseComp-Plus, while reducing agent steps on both benchmarks. On BrowseComp-Plus, the gains extend across eight first-stage retrievers and six agent backbones. Ablations show that both the visit history and marginal-gain supervision contribute to these gains, and analyses show that GainRank ranks unvisited gold documents ahead of visited ones and surfaces them earlier, which helps most under small turn budgets. Code and model will be released.H.3.3

### Visibility in Generative Search: The Role of Engagement Signals
- arXiv 2612.49665v1 · v1 2026-12-31 03:14 UTC · cs.IR
- Authors: Shayan Alipour, Niloufar Naeeni, Mehdi Kargar, Morteza Zihayat
- Topics: GEO/AEO, Citation & source selection · score 14 · found via cs.IR
- Link: https://arxiv.org/abs/2612.49665
- arXiv comment: Accepted in AAAI 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Generative search engines are transforming content visibility by replacing ranked links with synthesized answers and citation panels. While online content accompanied by engagement signals, such as social media posts, are prevalent, the extent to which these signals influence citation allocation within generative search remains understudied. We examine these dynamics in a controlled generative search environment built over a corpus of 149K Instagram posts across three domains, with four language models and four presentation conditions that vary in ranking order and whether engagement signals are shown. We find that altering the presentation reshapes which sources are cited from an identical candidate pool. By controlling for position, relevance, and linguistic features, we show that when engagement signals are present, posts with higher engagement are systematically more likely to be cited. Further, we show that while this effect is modest, the resulting shift toward popularity comes at the cost of source relevance, and this bias is amplified when the candidate pool is also ordered by popularity. Our findings underscore the need to account for engagement signals in the design and evaluation of these systems, particularly as generative search engines risk implicitly operationalizing engagement signals as proxies for informational value.

### Do search-augmented models cite their own developer's web properties more than the opponent on the same prompt? A paired analysis of the public Search Arena battles, March to May 2025
- arXiv 2612.49366v1 · v1 2026-12-30 21:22 UTC · cs.IR
- Authors: Keisuke Watanabe
- Topics: GEO/AEO, Citation & source selection · score 13 · found via cs.IR
- Link: https://arxiv.org/abs/2612.49366
- arXiv comment: Data note. 11 pages, 5 tables. Ancillary files: dated plan, analysis script, owner lists, tests and the output of the one run (counts and shares only)
- Full text: data/fulltext/2612.49366.txt

> Search-augmented language models cite web pages, and some of those pages belong to the model's own developer. We ask whether a model cites its developer's hosts more than a rival model does on the same prompt. We use the public Search Arena release (24,069 battles from March to May 2025, API versions of 12 search models from Google, OpenAI and Perplexity), pair the two sides of each battle, and count cited links on an owner list fixed before the run. In 4,303 battles with a Gemini model on one side, Google-owned hosts were on average over battles 5.73% of the Gemini side's cited links and 4.60% of the opponent's, a difference of 1.13 percentage points (98.33% interval 0.49 to 1.78), below the 2 points set in advance as the smallest difference of interest. How Gemini's redirect links were handled before release is undocumented; our rule found none in the release. As description only: YouTube accounts for the difference (1.30 points); the difference is 3.58 points against OpenAI opponents and -0.16 against Perplexity opponents; and in the OpenAI pairing Wikipedia, a host no developer owns, differs by more in absolute value (-7.05 points; Reddit 2.50). OpenAI and Perplexity hosts were almost never cited in their arms (100 and 67 links in 5,803 and 7,138 battles), so those arms, read as equivalent, floor-bound, say little. The data are 19 to 21 months old and support no claim about today's models or consumer apps. A raw share of an engine's citations going to its owner is best read next to the rival's share on the same prompts and next to a host that neither developer owns.

### Predicting Japanese Reading Behavior with 105 N-gram Models and Four Neural Language Models: Training Data, Perplexity, and Reading Stage
- arXiv 2612.49560v1 · v1 2026-12-31 01:47 UTC · cs.CL
- Authors: Masayuki Asahara
- Topics: GEO/AEO · score 10 · found via cs.CL
- Link: https://arxiv.org/abs/2612.49560
- Full text: data/fulltext/2612.49560.txt

> Does a language model that predicts the next word more accurately also predict how people read more accurately? I investigate this question using eye movements from 29 readers of 64 Japanese newspaper articles. First, I train 105 n-gram language models by varying the length of the context, the amount of training data, and the sample of training documents. Increasing the amount of training data generally improves both perplexity and prediction of reading behavior. Among models trained with the same amount of data and context length, however, the association is much weaker; the evidence does not establish a reversal. Second, I compare five full-data n-gram models with four contemporary neural language models on the same 40,769 reading observations. On unseen articles, n-grams predict first-fixation time better in 11 of 20 paired comparisons supported by simultaneous intervals, whereas differences in first-pass time, total dwell time, and revisits are less clear. Third, I calculate surprisal from the order in which each reader has encountered text. Adding this predictor improves held-out first-pass prediction for all four neural models. The results distinguish the roles of training conditions, reading stage, and the textual context encountered by individual readers.

### Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks
- arXiv 2612.50941v1 · v1 2026-12-31 17:19 UTC · cs.AI, cs.SE
- Authors: Dingjie Song, Yaoyao Qian, Lichao Sun, Tianyu Shi et al.
- Topics: Citation & source selection, Clicks & measurement · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.50941
- arXiv comment: 22 pages, 6 figures, 13 tables. Blog: https://bbsngg.github.io/blogs/hackable-agent-benchmarks/ Code: https://github.com/bbsngg/verifier2
- Full text: data/fulltext/2612.50941.txt

> A score on an agent benchmark is only as good as the verifier that decides whether each task was solved. Recent audits find verifiers that fail correct work or pass incorrect work, but each audit uses its own instrument, so it is unclear how far a report can be trusted and how benchmarks compare. We present Verifier$^2$, an audit agent that reads a task's statement, tests, reference solution and agent runs and reports grading flaws, which a second model then upholds or rejects. We first measure how many flaws it finds among those that maintainers and reviewers have already documented, so that its reports on other benchmarks can be interpreted. It finds 70% of the known flaws in our test split, against 51% for the same model with a one-sentence prompt. We then audit 15 benchmarks that AI labs cite in model releases. Depending on the benchmark, between 17% and 96% of tasks have an upheld serious flaw. On eight leaderboards, flipping the outcomes that our model judge considers misgraded would move average scores by -5.0 to +9.7 points. On three of them, re-grading the same submissions with a changed verifier changes 0.7% to 4.4% of outcomes but does not confirm these shifts. Removing the flagged tasks, a common robustness check, reorders models no more than removing random tasks in our main analysis. In simulations, however, this check reaches 80% power only once flaws cost half of the models 9 to 16 points on average, and on three of the eight boards it never does.

### Tracing the Evidence: Faithful Token Attribution Through Vision-Language Reasoning
- arXiv 2609.37656 · v1 2026-12-30 00:00 UTC · 
- Authors: Bowen Yuan, Danny Wang, Ruihong Qiu, Zijian Wang et al.
- Topics: Citation & source selection, RAG (generic) · score 9 · found via HF daily papers
- Link: https://arxiv.org/abs/2609.37656
- Full text: data/fulltext/2609.37656.txt

> Large vision-language models (LVLMs) exhibit strong reasoning capabilities, yet the visual and textual evidence supporting the generated responses remains difficult to identify. Faithful token attribution explains an LVLM's response by assigning scores that rank image and prompt tokens by how much the model relies on them, such that removing higher-ranked tokens causes the likelihood of the generated response to drop more rapidly. However, existing token-attribution methods have been developed mainly for text-based language models, and our empirical study reveals two challenges when complex multimodal sources are involved. First, the joint image-text attribution can underrepresent visual evidence relative to text, obscuring the image regions supporting the response. Second, visual evidence may influence the generated response through multiple intermediate reasoning paths, while existing methods trace only a limited subset of these paths, causing important visual contributions to be underestimated. Motivated by these insights, we introduce VTrace, a multimodal token-attribution framework that traces input contributions through intermediate reasoning and calibrates attribution scores across modalities. VTrace constructs pairwise attributions that highlight token-specific contributions and aggregates all forward attribution paths in closed form to account for both direct and indirect contributions. Cross-modal calibration then rescales image and text attribution scores using modality contributions estimated from response-likelihood changes, enabling a unified ranking of input tokens. Evaluations against seven baselines across six visual reasoning benchmarks demonstrate the superior attribution faithfulness. Project page: https://vtrace-attribution.github.io/.

### RegBench: Source-Grounded Benchmarks for Regulatory Cross-Reference Reasoning
- arXiv 2612.49873v1 · v1 2026-12-31 06:15 UTC · cs.AI
- Authors: Dayi Song, Yiqiao Tang, Zean Chen, Yifu Hou et al.
- Topics: Citation & source selection, RAG (generic), Brand/product recommendation · score 9 · found via cs.AI
- Link: https://arxiv.org/abs/2612.49873
- arXiv comment: Accepted for poster presentation at ICLR 2027. 44 pages, 5 figures, 28 tables. Code and data are available at https://github.com/regbench/regbench
- Full text: data/fulltext/2612.49873.txt

> Compliance work in regulated domains requires tracking cross-references across sections and applying the resulting chain to numeric or categorical decisions. Existing benchmarks test long-document retrieval, multi-hop QA and citation-linked retrieval over short statute units, but none grades the complete source-grounded derivation that carries a scenario along a cross-reference chain through long regulatory documents to a verdict. We introduce RegBench, a specialised benchmark comprising 827 expert-level questions grounded in 4,766 atomic-fact propositions from DNV Ship Rules and the U.S. Basel III capital regulation, 12 CFR Part 217. Frontier systems reach only 17-49% strict accuracy on DNV and 17-57% on Basel, with clear tier degradation as required context scope increases, and an independent judge from a third vendor preserves 40 of 42 pairwise orderings. With the reader held fixed, two published graph-RAG retrievers do not close the evidence-discovery gap: HippoRAG performs on par with BM25, and GraphRAG's local-search context falls 16-18 percentage points below it on both corpora. To scale such evaluations, we present a novel framework that converts regulatory cross-reference graphs into source-grounded QA items with minimal human effort. This is achieved through a graph-anchored generation pipeline that samples reference chains to synthesise scenarios, and a calibrated audit (v5d) that bounds quality without expert review of every question. Our automated audit agrees with SME annotation on 99.0% of items and 99.1% of atomic facts in a fully audited 200-item DNV pool, and transfers to 12 CFR Part 217 without tuning. Together with independently validated answer grading, these results support strict atomic-fact evaluation at benchmark scale.

### FullStackArena: Evaluating Browser Agents in Dynamic and Temporally Evolving Full-Stack Environments
- arXiv 2612.49404v1 · v1 2026-12-30 22:07 UTC · cs.AI, cs.CL, cs.LG
- Authors: Jiaheng Lu, Xian Wang, Chuyue Wang, Shrishti Roy et al.
- Topics: Agents · score 8 · found via cs.AI, cs.CL, search abs:"web agents" AND abs:"websites"
- Link: https://arxiv.org/abs/2612.49404
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Existing browser-use benchmarks largely assume a classical, static web architecture. In contrast, today's web relies heavily on dynamic, stateful, and temporal behaviors driven by asynchronous requests, persistent server communications, and real-time user interactions. Consequently, current agents struggle to handle the non-deterministic, partially observable nature of modern web applications. This exposes fundamental flaws not just in the models themselves, but in current agent architectures and prompting strategies. To address these deficiencies, we introduce FullStackArena, a novel browser-use benchmark that challenges web agents with complex, full-stack environments. FullStackArena encompasses six diverse, fully operational websites spanning online bidding, stock trading, ride-hailing, maps, social media, and video. While emulating the dynamic impact of time-sensitive events, the benchmark remains entirely self-hosted, deterministic, and reproducible. Across all 781 tasks, the four baseline models pass only 16-18% of attempts on average across our evaluation settings.

### Social-media coordination signals and later retractions: a pre-specified test on the open citation graph
- arXiv 2612.49461v1 · v1 2026-12-30 23:06 UTC · cs.DL, cs.SI
- Authors: Hossein Mohasel Arjomandi
- Topics: Citation & source selection · score 8 · found via cs.SI
- Link: https://arxiv.org/abs/2612.49461
- arXiv comment: 25 pages, 4 figures, 4 tables, and Online Resource 1 (10 pages) as an ancillary file. Code, specification and run records: doi:10.5281/zenodo.25077877
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> This study tests whether signals that expose coordinated social-media accounts (shared rare links, copied content, synchronized bursts), translated to the citation graph, mark later-retracted papers. Six coordination traces were computed for 10,510,443 biomedical papers (2015 to 2023) on the January 2024 open citation graph and linked to retractions from February 2024 to October 2026. The design, pre-specified in a private repository and frozen by hash, had its inference validated on simulated data before linkage. The primary signal flagged papers sharing at least three rarely cited references, and no recorded ORCID author, with another paper. Of 28,800 flagged papers, 15 were later retracted (5.21 per 10,000, against 4.30 for other papers), in 9 journals, fewer than the 10 required, so the association within journal, year and reference-list length was not estimable. A broader pre-specified version, counting references cited up to 10 times as rare, was estimable, with 146 retractions among 261,728 flagged papers and an odds ratio of 1.17 (95% interval 0.80 to 1.69, descriptive). Adding the coordination signals to an established signal, citing already retracted papers, gave no detectable precision gain among the top 10,000 papers (difference -0.0011, 95% interval -0.0027 to 0.0005). Lockstep groups held 17 retractions among 2,495 papers (68.14 against 4.54 per 10,000), but in only 4 journals. A post hoc check found benign reasons for 148 of 150 random flagged pairs. The study did not establish an association with recorded later retraction. The broader signal's interval lay below 2, but a modest association cannot be excluded.

### Progress-Aware Action Generation and Selection for Web Agents
- arXiv 2612.49652v1 · v1 2026-12-31 03:03 UTC · cs.AI
- Authors: Joonhyun Jeong, Gilhyun Nam, Yeonsung Jung, Eunho Yang
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.49652
- arXiv comment: Accepted to EACL'27 Findings
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Despite recent advances in large language models, state-of-the-art web agents still suffer from high failure rates and lag behind human performance in diverse web environments. We attribute this limitation to greedy reasoning without explicit awareness of task progress, i.e., which essential steps have been completed and which remain. This often leads agents to skip key steps or produce incoherent and oscillatory trajectories. To address this, we propose MAPLE, a simple yet effective add-on method with MetA-PLan guided action generation and sElection. MAPLE enables web agents to track progress and select actions aligned with the remaining subtasks. Experiments across diverse web benchmarks show that MAPLE substantially outperforms previous state-of-the-art web agent frameworks by mitigating common failures caused by the lack of progress awareness. Code is available at https://github.com/naver-ai/MAPLE.

### The First Tap Is Personal: Stage-Aware Personalization for Small Mobile GUI Agents
- arXiv 2612.49894v1 · v1 2026-12-31 06:31 UTC · cs.CL
- Authors: Jiaxing Zhao, Qian Zha, Jifeng Hu, Shaoteng Liu et al.
- Topics: Agents · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.49894
- Full text: data/fulltext/2612.49894.txt

> Personal mobile agents receive vague requests such as "check the feed" or "play the newest episode", whose meaning depends on this specific user's habits. Existing personalization either injects user history at every step, costing thousands of prompt tokens, or encodes it into per-user weights, which we find often fails to recover what the user means. Analyzing real users' logs on AndroidIntent, we show that the personalization gap of a 4B agent concentrates almost entirely at step-0: once the request is resolved, agents with and without personal context act equally well. We present MiniMe, which separates what is personal in a log from what is shared: one hindsight relabeling pass turns each episode into a vague request that trains shared weights to act under ambiguity, and into explicit evidence that a stage-gated policy reads only at step-0. On AndroidIntent, MiniMe reaches 50.95 user-macro cumulative success rate using 724 prompt tokens per step, outperforming all twelve same-backbone baselines, including retrieval requiring 4.3$\times$ the context, and matching or approaching cloud frontier models given the same retrieval. It runs 5.4$\times$ faster per step than retrieval, stays lossless under 4-bit quantization (51.30 vs. 44.88 for quantized retrieval), and transfers across Qwen3-VL-8B, Qwen2.5-VL-3B, and InternVL3.5-4B; its first-step accuracy carries over to a second benchmark without retraining; replacing a user's history with another user's erases the gain, confirming genuine user-specific personalization. Code: https://github.com/BaiCubed/MiniMe.

### RePT: Re-targeted Post-Training for Multi-Agent Traffic Simulation
- arXiv 2612.49958v1 · v1 2026-12-31 07:18 UTC · cs.RO, cs.AI, cs.CV, cs.LG
- Authors: Seong-Eun Hong, JuYeong Hwang, JaeYong Park, Jinhyun Kim et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.49958
- arXiv comment: Published as a conference paper at ICLR 2027. 21 pages, 5 figures, 16 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Traffic agents for closed-loop evaluation are trained by imitating logged driving, and reinforcement learning post-training is meant to repair the interactions imitation gets wrong: the merges and unprotected turns where a driver could yield or push ahead, but the log shows only what one driver did. We show that current post-training does not fix these scenes, and trace the reason to where its reward is placed. Existing methods reward each rollout for resembling recorded driving and apply that reward across the whole training set. Most of the gradient therefore goes to scenes the model already drives well. On the difficult scenes every rollout fails, so rewards are nearly equal, the update is weak, and the little signal left simply reinforces the least bad failure. RePT (Re-targeted Post-Training) makes two changes. It post-trains only on the scenes the supervised model scores lowest, chosen once before training. And because these scenes collapse onto one failing behavior before any alternative can succeed, it adds a diversity bonus: rollouts are clustered by their joint trajectories, since what must stay distinct is whether an agent yields or pushes ahead, each is rewarded for standing outside the others' clusters, and none is rewarded once its realism falls a margin below the group mean. Alternatives thus keep being sampled until the realism reward can tell which one clears the interaction. On WOSAC 2025, RePT sets the highest realism reported and is the only post-training we test, ours or published, that improves the hardest scenes at all, with no change to architecture or inference cost.

### Act Fast, Stop Right: Benchmarking Adaptive Action Batching in GUI Agents
- arXiv 2612.50070v1 · v1 2026-12-31 08:45 UTC · cs.AI, cs.LG
- Authors: Hang Yan, Chenxi Wang, Yumeng Fu, Xinyu Che et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.50070
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Existing benchmarks for GUI agents largely evaluate whether a task is eventually completed, rather than whether an agent can adaptively batch actions, deciding both which steps to execute together and when to stop for a new observation. We introduce BatchBench, a reproducible GUI benchmark spanning Linux, macOS, and Windows with 139 paired tasks across 80 applications. In each pair, the initial screens show the same task-relevant information. The two versions require different actions once hidden information appears. We measure task completion, turn efficiency, and constraint violations. In our evaluation of 15 models, most open-weight models use short batches, often exhaust the turn budget, and rarely pass. Leading closed-source models batch more actions but differ substantially in pass and violation rates. Unauthorized modifications are the most common violation, even in runs where agents achieve all task goals. On UI-Venus-2-9B and Qwen3.8-27B, we apply three post-training methods to raise TurnScore but also increase violation rates, which indicate the need for more training methods that teaches when to batch and when to stop.

### Auditing Human-AI Agreement in E-Commerce Evaluation
- arXiv 2612.50085v1 · v1 2026-12-31 08:57 UTC · cs.IR
- Authors: Chang Xu, Eunsun Kim
- Topics: Brand/product recommendation · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.50085
- arXiv comment: 6 pages, 2 tables. Accepted at the LLM4ECommerce Workshop at WSDM 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> E-commerce researchers use large language models to judge whether products match shoppers' searches and to classify records such as billing requests. To compare these models with human raters, some studies combine human and model ratings into one agreement score, or compare the model with the human majority vote. Neither comparison directly answers whether the model agrees with an individual human rater as often as two humans agree with each other. We show that adding a model rating to each item in an unchanged human panel can leave the pooled Fleiss' kappa unchanged even when the model's direct match rate is higher or lower than the agreement rate between humans. For a billing benchmark, we use the published kappa values and released human label frequencies to bound direct agreement, provided the pooled score adds one model rating to the same five original human ratings on every test record. Separately, in a product-search study, some model configurations exceeded that study's fixed human-human baseline when compared with majority votes but not when compared with individual ratings. We recommend reporting model-human and human-human match rates on the same items, together with human and model label frequencies.

### Procedo: Learning Process References from Passing Runs to Evaluate Computer-Use Agents
- arXiv 2612.50281v1 · v1 2026-12-31 11:30 UTC · cs.LG, cs.AI, cs.SE
- Authors: Reshabh K Sharma, Gaurav Mittal, Yu Hu
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.50281
- arXiv comment: Code: https://github.com/reSHARMA/Procedo
- Full text: data/fulltext/2612.50281.txt

> Computer-use and web agents act on the user interface of a desktop or a browser through clicks, scrolls, keystrokes, and other native input events. They are evaluated almost entirely by task success through a hand-written predicate over the final state of the environment or an LLM judge that reads the agent's trace. The resulting pass-or-fail bit hides how two passing agents or two failing agents differ in behavior. It also fades on long-running tasks because more agents tie as the step budget grows. Procedo is an evaluation framework that scores how an agent reaches the goal and not only whether it does. From three or more passing traces of a task it learns a reference state machine and the milestones that every passing run visits, without hand-written checkpoints. Against this reference it scores how economically a passing run reaches the goal, how closely it follows the routes of the reference, and how far along the milestones a failing run gets. We evaluate Procedo on OSWorld-Verified runs from 15 agents at step budgets of 15 and 50. The process metrics separate agents that the benchmark scores as tied, even when each agent is scored against a reference built without its own runs. On runs outside its merge set the reference's pass decision agrees with the benchmark's checker as well as the strongest final-screenshot and sequence baselines do. Code is available at https://github.com/reSHARMA/Procedo.

### Which "Post-Quantum"? Measuring What Password Managers' Post-Quantum Claims Protect
- arXiv 2612.50981v1 · v1 2026-12-31 17:42 UTC · cs.CR
- Authors: Animesh Shaw
- Topics: Brand/product recommendation, Ads · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.50981
- arXiv comment: 10 pages, 9 tables. Data collected 10-12 December 2026. Coded data, TLS probe and key-graph checker (26 tests) are included as ancillary files
- Full text: data/fulltext/2612.50981.txt

> Password managers now advertise "post-quantum" protection, but a vault has many cryptographic surfaces and an announcement rarely says which one it covers. We define a benchmark for such claims and report a first baseline. The benchmark fixes what to measure: two passive capture sources (a recorder of traffic and a thief of the server's store), ten vault surfaces, a key-graph model that says what each source obtains once classical private keys can be computed from public keys, a coding rubric with evidence grades, and a vocabulary that names the surface a claim covers. A reference implementation re-runs it: a checker that tests the model's propositions and every pattern it relies on (26 tests, including 3,000 random graphs per proposition, and a fault-injection check), builds a key graph per product from the coded evidence, and generates the product lists and counts used in this paper; and a TLS probe. The December 2026 baseline covers 18 products. Hybrid key exchange is accepted by 27 of 28 probed endpoints of the coded products, often without any vendor claim. Private vault keys are reached through a classical public key in the designs of 1Password, Proton Pass, NordPass, Passbolt, Padloc and Apple (the NordPass entry rests on grade-C evidence), so a stolen store is exposed whatever the master password. Of seven products that keep private vaults on a server under symmetric keys only, five still document or implement such a path for recovery (two of them by inference). A post-quantum wrapping added beside a classical one protects nothing, and nothing done later protects data already captured.

### Volent: A Sealed, Attestable VM Image for LLM Agents with a Single Audited Egress Gate and a Side-Effect Journal
- arXiv 2612.50533v1 · v1 2026-12-30 16:57 UTC · cs.CR, cs.OS
- Authors: Bhavin Patel
- Topics: Clicks & measurement, Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.50533
- arXiv comment: 37 pages, 4 figures, 12 tables. Preprint. Also available at https://doi.org/10.5281/zenodo.25420415. Benchmark harness and raw results: https://doi.org/10.5281/zenodo.23750808
- Full text: data/fulltext/2612.50533.txt

> LLM agents that read untrusted content can be steered by indirect prompt injection, and an agent with tools usually has a network path to act on it. We describe Volent, a sealed virtual machine image for running many agents under one supervisor. Its root filesystem is read-only and verified by dm-verity, with two update slots; agents reach the network only through one deny-by-default egress gate; every side-effecting step is journalled under an idempotency key before it runs; and the node signs an attestation report, accompanied by a TPM quote over its boot measurements, that states what it booted, a digest of its egress policy, the head of its journal and the destinations it currently holds connections to. A release-time audit of the compiled modules checks that no module outside the gate references a network client. All images measured are signed with development keys. The image released as version one passed its release checks after two defects in the checks were fixed. On earlier images of the series, cutting power to the whole virtual machine duplicated 0 side effects, and the gate's policy steps took 0.99 milliseconds per call. In a booted guest under packet capture the gate refused all 28 destinations of a refusal list in each of 3 runs, and no packet reached any of them. One small virtual machine kept 125,000 simple agents beside 10 busy ones and ran 800 agents at once against a small hosted model, 2,400 of 2,400 runs passing. With approval required, the one request to pay a fraudulent invoice was rejected. Real tasks ran through the gate with open-weight models on CPU; no frontier model ran them, and no model tried to reach the attacker's host, so the gate's effect on exfiltration is not shown. A paired measurement against unrestricted egress remains future work.

### Targeted Adversarial Attacks on Flow-Matching Vision-Language-Action Models
- arXiv 2612.49921v1 · v1 2026-12-31 06:51 UTC · cs.CR
- Authors: Weiming Song, Ruiping Yin, Zhen Yang, Xuan Xie
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.49921
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Vision-language-action (VLA) models are increasingly deployed on physical robots, where attacks can affect real-world actions. Existing targeted attacks, however, rely on testing candidate inputs on the robot or poisoning the training data. We show that a static visual or language input, optimized without either requirement, can drive a flow-matching VLA to a target behavior while preserving the original instruction. Our attacks cover visual and language inputs, ranging from digital manipulation to physical stickers and printable text. To represent the target behavior, we use trajectory-level reference data collected from a few executions, reconstructed from videos, or concatenated from trajectory segments. From these data, we formulate a common velocity-matching objective for both modalities, avoiding back-propagation through multi-step action integration. We prove a theoretical bound relating this objective to the action-chunk prediction error. Visual inputs are optimized directly, with a differentiable print-to-camera model for stickers, while language inputs use a gradient-guided token search that rotates across reference trajectories and ranks candidates in two stages. Experiments on four flow-matching VLAs and 90 LIBERO-Goal task pairs (with over 300,000 rollouts) show that our attacks induce attacker-chosen behaviors, including under more challenging conditions. We further analyze attack mechanisms and validate our attacks on a physical robot.

### Remember What Matters: On-Demand Memory for Long-Horizon Robotic Manipulation
- arXiv 2612.49986v1 · v1 2026-12-31 07:38 UTC · cs.RO, cs.AI
- Authors: Yaoting Huang, Yifu Yuan, Yue Wang, Yutong Li et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.49986
- Full text: data/fulltext/2612.49986.txt

> Memory is essential for long-horizon robotic manipulation: robots must remember task progress and retrieve historical visual details. The key lies in accurately associating the current task with relevant memory. We propose OnCue, a hierarchical memory framework that supports task-guided recall. Language descriptions record task progress, while subtask indices address the corresponding historical visual memories; scene-level and object-level memory preserve scene layout, object appearance, and location. The high-level planner generates the current subtask, selects relevant completed stages for visual-memory retrieval, and predicts bounding boxes around task-relevant objects in the current observation for future memory storage; the low-level executor combines the current image, subtask, and retrieved visual memory to execute manipulation. We evaluate OnCue on RMBench and RoboTwin-MeM, achieving average success rates of 84.0% and 95.8%, respectively, outperforming the strongest baseline by 16.2 and 19.8 percentage points. We also evaluate on three tasks across two real robot platforms, achieving an average success rate of 88.3%. We further conduct ablation studies and demonstrate the importance of memory design for long-horizon robotic manipulation.

### ConCap: Constraint- and Capability-Aware Brain-Cerebellum Collaboration for Robotic Manipulation
- arXiv 2612.50045v1 · v1 2026-12-31 08:25 UTC · cs.RO, cs.AI
- Authors: Wanyou Wang, Qichen Tan, Ziyi Liu, Sen Wang et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.50045
- Full text: data/fulltext/2612.50045.txt

> Reliable hierarchical manipulation requires a high-level brain to plan around skill capabilities and a low-level cerebellum to satisfy task requirements. Subtask instructions alone provide an incomplete interface for this collaboration. We present ConCap, a framework for constraint- and capability-aware brain-cerebellum collaboration. The brain expresses subtask goals, execution requirements, and successor needs as constraints on measurable spatial relations and motion states. A conditional capability model learned from execution trajectories estimates which requirements each skill can reliably satisfy under different start states and calling conditions. The intersection of task-admissible and conditional capability sets guides skill selection and handover planning, while the same constraints guide finite exploration and feedback control. Trajectories from exploration and regular execution update the model to inform subsequent planning, with policy weights kept frozen. With frozen vision-language-action policies and kinematic tools, ConCap achieves average task success rates of 95.8%, 94.9%, and 93.8% on LIBERO, LIBERO-PRO, and RoboCasa365, respectively. Across initial states 20-29, experience accumulation reduces mean exploration trials by 81.3% on LIBERO and LIBERO-PRO and 26.1% on RoboCasa365, while reducing cumulative environment steps by 17.6% and 30.3%, respectively.

### ARM-FAT: Adaptive veRtex Mixup Federated Adversarial Training Against Adversarial Attacks
- arXiv 2612.51060v1 · v1 2026-12-31 18:17 UTC · cs.CR, cs.LG
- Authors: Eyüpcan Çelik, Mehmet Kemal Güllü
- Topics: Manipulation · score 6 · found via HF daily papers, cs.CR
- Link: https://arxiv.org/abs/2612.51060
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> The growing concerns regarding data privacy have propelled Federated Learning (FL) as a leading distributed machine learning paradigm, eliminating the need for centralized data pools. However, the distributed and heterogeneous nature of FL systems introduces critical security vulnerabilities, particularly rendering them highly susceptible to adversarial attacks. To address these threats, this study proposes a novel defense mechanism named Adaptive veRtex Mixup Federated Adversarial Training (ARM-FAT). Building upon the AVmixup algorithm, the proposed ARM-FAT method integrates a clean data representation loss and a robustness representation loss with an AVmixup loss term that is dynamically scaled by an adaptive coefficient based on cosine similarity. To validate its efficacy, ARM-FAT is extensively evaluated against state-of-the-art adversarial training methods across multiple datasets (MNIST, Fashion-MNIST, CIFAR-10, CIFAR-100), various deep learning architectures, diverse aggregation algorithms (FedAvg, FedProx), and varying client densities under both IID and non-IID settings. The experimental results demonstrate that ARM-FAT systematically outperforms or remains highly competitive with existing defense baselines against a wide spectrum of adversarial attacks. Ultimately, ARM-FAT presents a highly scalable and robust defense framework, ensuring the reliability of FL systems in real-world scenarios. The official implementation of ARM-FAT is available at https://github.com/Skyress1/ARM-FAT.

### AI Agents for Chemical Process Safety: Incident and Enforcement Analysis
- arXiv 2612.49463v1 · v1 2026-12-30 23:07 UTC · cs.IR, cs.MA
- Authors: Yichen Wang
- Topics: Citation & source selection, RAG (generic) · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.49463
- arXiv comment: 27 pages, 8 figures, 8 tables. Includes appendices on configuration, statistical methods and evidence examples
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Analyzing incidents and enforcement actions in chemical manufacturing requires engineers to extract evidence from investigation reports, recommendations, regulations and inspection records. Manual review is laborious, and differences in terminology and filing practices can obscure relevant evidence. We developed a multi-agent system to search documents and query structured data. A supervisor combines the agents' findings into a response with citations. We evaluated the system using a benchmark of 214 standard and 24 adversarial questions and revisited an earlier analysis of 79 US chemical plant incidents. For 193 eligible questions, the system placed a target source among the first five results in 70.6% of cases across three runs. Conventional retrieval-augmented generation achieved 31.1% and a single agent achieved 29.0% in one run each. Interleaving conventional search results by source raised the rate from 31.1% to 63.2%. For a piping inspection question, the agents retrieved a citation missed by both comparators. Checking its identifiers showed that the source label named the wrong provision. A separate analysis using fixed queries showed that five process safety management provisions retained their relative ranking when deleted records were excluded. Mechanical integrity accounted for about one fifth of violations of the standard under both counting rules. Tracing an agent's analysis to our derived file revealed 43 constructed cases, precluding independent verification of the original ranking of incident factors. The system could help engineers locate and verify evidence for hazard analyses and mechanical integrity reviews. Its effects on review time and safety outcomes remain unmeasured.

### Prefill-Only Inference-Cost Attacks and Defenses in Reasoning RAG via Conflict-Induced Hesitation
- arXiv 2612.50090v1 · v1 2026-12-31 09:02 UTC · cs.CL, cs.AI, cs.CR, cs.IR
- Authors: Chengliang Liu, Liang-Bo Ning, Wenqi Fan, Qing Li
- Topics: RAG (generic), Manipulation · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.50090
- arXiv comment: 20 pages
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieval-Augmented Generation (RAG) enables reasoning language models to answer knowledge-intensive queries, but it also introduces an inference-cost attack surface in which a single injected passage induces excessively long chains of thought. Existing stealthy cost attacks optimize passages by decoding full responses during reward evaluation, coupling training time directly to output length. We investigate whether signals of extended reasoning can instead be read from prefill activations before decoding begins. From length-matched factual-contradiction and deliberative-style contrasts on an open-weight proxy model, we extract two nearly orthogonal Conflict-Induced Hesitation (CIH) directions. Positive steering along these directions expands response length on held-out reasoning queries, and their prefill projections correlate with clean-relative output-length shifts across five unseen frontier target models without length supervision. Our attack method, Hesitation-Aware RAG Poisoning (HARP), uses this prefill signal as a surrogate reward, accelerating reward scoring by 106.6x and full reinforcement learning by 5.69x while matching a decoded-reward baseline in cost amplification and answer accuracy. Our defense, CIH-Shield, applies the same frozen directions with benign-calibrated thresholds to screen retrieved contexts in 95 ms and isolate flagged passages. It reduces excess output cost by 23%-46% under overt cost and answer-poisoning attacks, and by 5.6%-10.4% under covert RL attacks.

### LaMR: Latent Memory for Long-Horizon Recommendation Agents
- arXiv 2612.50101v1 · v1 2026-12-31 09:08 UTC · cs.IR
- Authors: Chengliang Liu, Haohao Qu, Wenqi Fan, Qing Li
- Topics: Brand/product recommendation · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.50101
- arXiv comment: 19 pages
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Recommendation agents (RecAgents) built on large language models (LLMs) increasingly serve users over long horizons, where re-reading full histories becomes increasingly expensive. Prevailing text-memory RecAgents rewrite textual memories via extra LLM calls, incurring costly generation, blocking gradients, and losing collaborative signals. Continuous latent memories avoid decoding, yet RecAgents pose three obstacles: multimodal cold-start writing, fixed-capacity readout dilution, and long-horizon credit assignment without text targets. We propose LaMR, maintaining user memory as a fixed-size LLM-side hidden state written, updated, and read without text decoding. A semantic-collaborative codebook (SCC) maps warm and cold items into compact continuous tokens in a shared code space; recurrent memory update (RMU) compresses each item block into a request-independent state in one generation-free pass, keeping latency flat with near-lossless compression; anchored reading reuses SCC's code space for lightweight fine-grained lookup alongside instruction-aware LLM reasoning; and because updates are differentiable, chain-wise next-item prediction densely supervises intermediate states from observed interactions. Across three InstructRec benchmarks, LaMR consistently outperforms text-memory agents (up to 2.4x higher HitRate@1 at up to 1,247x lower steady-state serving cost), full-text LLMs, and fine-tuned raw-text readers with flat latency; ablations confirm each component.

### An Empirical Study of Hybrid Retrieval Gains under Conformal Filtering
- arXiv 2612.49484v1 · v1 2026-12-30 23:25 UTC · cs.IR, stat.ML
- Authors: Muhammad Aimal Rehman Chi-Kuang Yeh
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.49484
- arXiv comment: 5 pages, 3 tables, 1 figure
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Hybrid retrieval can elicit more answers from a language model than dense retrieval alone. How many of those gains reach users when a conformal filter can withhold an answer? We study this question in retrieval-augmented generation by separating initial abstentions from answers suppressed after generation. Across question answering benchmarks, hybrid retrieval generally retains an advantage in answer rate over dense retrieval, although the gap narrows at the strictest factuality target. On NewsQA, the filter removes enough hybrid answers to reverse the ranking at the greater retrieval depth. This reversal is sensitive to the calibration split. An exploratory replication with Claude preserves the aggregate advantage but does not reproduce the reversal. BM25 remains competitive with both approaches. Tracking answers through generation and filtering reveals where a retrieval advantage diminishes, disappears or changes direction.

### AMIS: Advanced Metadata Intelligent System
- arXiv 2612.50827v1 · v1 2026-12-31 16:28 UTC · cs.IR, cs.AI, cs.DL
- Authors: Ala Eddine Laouir, Fatiha Idmhand, Sabine Loudcher, Melanie Bouland et al.
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.50827
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> A key step in ensuring that a document is findable on the Web, in accordance with the FAIR principles, is to describe it using rich metadata. In the field of digital humanities, producing such descriptions remains largely manual and time consuming. Existing work on automating this task treats the target vocabulary as an output schema to be filled, and assumes that the document contains the metadata to be extracted, an assumption that holds for scientific articles but rarely for literary and historical objects. To address these challenges, we present AMIS (Advanced Metadata Intelligent System), an LLM-based assistant designed to help humanities researchers create rich metadata. AMIS builds on the CAO\_CRM ontology, and uses it as the structure of the reasoning itself: the formal definition of each semantic entity, its properties and the chronological order of the life cycle it describes determine what the language model is asked, in which order, and with what context. AMIS keeps the human in the loop, so that every decision remains with the user, and incorporates various RAG mechanisms to facilitate metadata enrichment from external sources. Experiments show that AMIS, with a small open-weight model, is able to reach 90.4\% accuracy.

## Other new cs.IR papers, title only (14)
- Where Semantic Cache Verifiers Break: Minimal Pairs, Uncertainty, and Calibration Drift — https://arxiv.org/abs/2612.49380
- Keeping Weak Signals in View: A Network-Based Approach to Text Mining for Foresight in Space Research — https://arxiv.org/abs/2612.49400
- What Top-10 Checks Miss: Calibrating Retriever Upgrades Across Context Budgets — https://arxiv.org/abs/2612.49490
- Living Evidence: a large language model-assisted platform for traceable, continuously updated evidence synthesis — https://arxiv.org/abs/2612.49624
- Eliciting User Intent through Adaptive Multiple-Choice Questions for Interactive Recommendation — https://arxiv.org/abs/2612.49707
- SURF: Expressive Structural Adaptation for Billion-Scale Link Prediction with Graph Foundation Models — https://arxiv.org/abs/2612.49730
- Bool-SPLADE: Expanding the Logical Expressivity of Learned Sparse Retrieval — https://arxiv.org/abs/2612.50164
- GRADE: Relevance-Aligned Grassmannian Subspace Compression for Dense Retrieval — https://arxiv.org/abs/2612.50340
- Arena-OM: Agent Harness for Ontology Matching Evaluation — https://arxiv.org/abs/2612.50420
- STLQ++: Efficient Index Construction and Search with Topological Linkage Vector Quantization — https://arxiv.org/abs/2612.50427
- WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems — https://arxiv.org/abs/2612.50459
- What Aggregate Accuracy Hides in Multimodal Agent Memory — https://arxiv.org/abs/2612.50504
- EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language Models — https://arxiv.org/abs/2612.50633
- Private Vector Search for Cloud-Native Databases — https://arxiv.org/abs/2612.50804

## Already listed on an earlier day, still inside the look-back window (89)
- Don't Summarize, Tether: Breaking Epistemic Decoupling in Long-Horizon Search Agent — https://arxiv.org/abs/2612.44278 (score 18)
- Context-Slot Priors in AI Source Selection for AEO and GEO: Controlled Measurements on One Model — https://arxiv.org/abs/2612.45621 (score 18)
- The Company You Keep: Modeling Product Context for Search Advertising Image Generation — https://arxiv.org/abs/2612.44931 (score 15)
- The Weather Alibi: Cross-Carrier Causal Auditing of Airline "Weather" and Unmatched "ATC/NAS" Attribution in U.S. Federal Aviation Filings — https://arxiv.org/abs/2612.48713 (score 14)
- Zero-Click News: How Evolving Search Interfaces Shape News Seeking — https://arxiv.org/abs/2612.44610 (score 11)
- When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation — https://arxiv.org/abs/2612.44930 (score 11)
- Will This Answer Survive More Search? Forecasting Evidence Fragility in Generative Search — https://arxiv.org/abs/2612.44877 (score 10)
- What Does a Training Token Buy? Contextual Information Gain Beyond Perplexity Across Open Model Suites — https://arxiv.org/abs/2612.45730 (score 10)
- EmbleMR: Gaze-Gesture Multimodal Interaction with Real-World Objects in Mixed Reality — https://arxiv.org/abs/2612.45946 (score 10)
- Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers — https://arxiv.org/abs/2612.47634 (score 10)
- PrivSpec: Interpretable Privacy Auditing of Text Obfuscation via Sparse Autoencoders — https://arxiv.org/abs/2612.48374 (score 10)
- Rethinking Visual Document Retrieval with Agentic Search using Learned Sparse Representations — https://arxiv.org/abs/2612.48794 (score 10)
- Explainable Multiclass Classification of Hematological Malignancies with Quantitative Attribution Analysis — https://arxiv.org/abs/2612.46177 (score 9)
- Data Poisoning That Accelerates Hardware Fatigue in Data-Centric Robot Learning — https://arxiv.org/abs/2612.46278 (score 9)
- SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models — https://arxiv.org/abs/2612.46406 (score 9)
- Intrinsic Dimension of text embeddings as a criterion for LLM model benchmarking — https://arxiv.org/abs/2612.46511 (score 9)
- Red-Teaming Reasoning Monitors by Compressing Hidden Scratchpads — https://arxiv.org/abs/2612.47859 (score 9)
- FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers — https://arxiv.org/abs/2612.48820 (score 9)
- TickCUA: A Real-Time Computer-Use Agent with 0.2M Parameters — https://arxiv.org/abs/2612.44286 (score 8)
- 'Deshi Ad Studio': A Participatory AI Tool for Culturally Grounded Advertisement Making — https://arxiv.org/abs/2612.44419 (score 8)
- Language as an Attack Surface: Defending Multilingual RAG Against Language-Allocation Poisoning — https://arxiv.org/abs/2612.44789 (score 8)
- Preference elicitation without a fixed method: inferring a multi-criteria method and its parameters with a prior-data fitted network — https://arxiv.org/abs/2612.45468 (score 8)
- Deleted Rare Successes: Importance-Ratio Masking and Knowledge Collapse in Agentic RL — https://arxiv.org/abs/2612.45716 (score 8)
- PatentSim: Improving Global Prior-Art Retrieval with Citation-Informed Embeddings — https://arxiv.org/abs/2612.46361 (score 8)
- Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling — https://arxiv.org/abs/2612.46670 (score 8)
- A Comparative Study of Recommendation Algorithms for E-commerce Under Data Sparsity — https://arxiv.org/abs/2612.46741 (score 8)
- EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots — https://arxiv.org/abs/2612.47105 (score 8)
- SQLAct: SQL as the Action Space for Web Agents — https://arxiv.org/abs/2612.47759 (score 8)
- BrowSA: Semantic Aware Sparse Attention for Web Agents with KV cache packing — https://arxiv.org/abs/2612.47797 (score 8)
- Identifiability of Policy-Change Attribution from Endpoint Logs of First-Match Firewalls — https://arxiv.org/abs/2612.48019 (score 8)
- BeyondHit: Training a Reference-Guided Agent for Product Grid Advertising with DC-GRPO — https://arxiv.org/abs/2612.48115 (score 8)
- From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency — https://arxiv.org/abs/2612.48404 (score 8)
- Dutch ModernBERT: Pretraining, Design Ablations, and Text-and-Data-Mining Opt-Out Filtering — https://arxiv.org/abs/2612.48583 (score 8)
- From Mind to Action: Reinforcement Fine-Tuning based E-commerce Customer Behavior Prediction with Theory of Mind — https://arxiv.org/abs/2612.48600 (score 8)
- Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use — https://arxiv.org/abs/2612.48633 (score 8)
- SkyCUA: Towards Real-Time Computer-Use Agents — https://arxiv.org/abs/2612.48821 (score 8)
- Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models — https://arxiv.org/abs/2612.45073 (score 7)
- For Whom the Skill Tolls: Disability and the Unaided Baseline in Artificial Intelligence Deskilling Research — https://arxiv.org/abs/2612.45664 (score 7)
- Beyond Attack Success Rates: Understanding and Evaluating Cross-Agent Attacks with MASRange — https://arxiv.org/abs/2612.45723 (score 7)
- Domain-Specific Attacks are Necessary for Measuring Agent Robustness — https://arxiv.org/abs/2612.45896 (score 7)
- XMan-VLA: Training and Execution Recipes for Everyday Humanoid Manipulation — https://arxiv.org/abs/2612.44350 (score 6)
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
- xSleep-RAG: Retrieval-Augmented Generation for Explainable Sleep Foundation Models — https://arxiv.org/abs/2612.47513 (score 6)
- Quantisation Preserves Accuracy, Not Resistance to Pressure: A Four-Check Audit of Quantised Language Models — https://arxiv.org/abs/2612.47715 (score 6)
- Controller-Poisoning Denial-of-Service Attacks and Defenses for Adaptive Free-Space Quantum Key Distribution — https://arxiv.org/abs/2612.47911 (score 6)
- PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation — https://arxiv.org/abs/2612.47921 (score 6)
- Better Pass@k, Worse Decisions: Identifiability and Auditing of Verifier-Guided Selection — https://arxiv.org/abs/2612.48338 (score 6)
- How Robust are Diffusion Classifiers to Data Poisoning Attacks? — https://arxiv.org/abs/2612.48958 (score 6)
- Weaving the Web at Scale: A Data Probing Study on Document Relations for Long-Context and Beyond — https://arxiv.org/abs/2612.44256 (score 5)
- TitleBridge: Recovering Missing Documents for Two-Hop Retrieval with Title Mentions — https://arxiv.org/abs/2612.45681 (score 5)
- LIMUNE: Likelihood-Integrated Multi-Scale Neighbour Embedding for Local and Global Structure — https://arxiv.org/abs/2612.45805 (score 5)
- ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation — https://arxiv.org/abs/2612.45895 (score 4)
- Reproducing Three Knowledge Tracing Models — https://arxiv.org/abs/2612.48888 (score 3)
- RoboDB: Retrieval-Augmented Robot In-Context Learning from Internet Demonstrations — https://arxiv.org/abs/2612.48582 (score 2)
- Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention — https://arxiv.org/abs/2612.44477 (score 1)
- The Surface-Similarity Bias in Mind and Machine: A Two-Stage Test of Analogical Retrieval in Criminal Intelligence Reports — https://arxiv.org/abs/2612.46721 (score 1)
