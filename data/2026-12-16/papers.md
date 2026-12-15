# Paper candidates — 2026-12-16 (IST)

Generated 2026-12-15 20:22 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 35 new topic matches · 28 other new cs.IR · 35 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (35), highest score first

### Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising
- arXiv 2612.19625v1 · v1 2026-12-12 04:09 UTC · cs.AI
- Authors: Pradyumna Narayana, Raghav Lagisetty, Nathakorn Nophakunvijai, Sarvjeet Singh et al.
- Topics: Brand/product recommendation, Clicks & measurement, Ads · score 19 · found via cs.AI
- Link: https://arxiv.org/abs/2612.19625
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language models (LLMs) can tailor Product Listing Ad (PLA) titles to surface catalog attributes relevant to a shopper's query, yet running an LLM inside a live ad auction violates strict latency and compute budgets. We present AI Retail Ads (AIRA), a deployed system that generates candidate titles offline, validates factual and brand integrity, indexes compact query-cohort shortlists via PLA Asset-Centric Storage and Selection (PASS), and selects the final title online against the exact query. The original merchant title competes directly in final selection so a generated title is served only when it outscores the catalog baseline. Across five English-speaking markets, millions of products, and billions of impressions, AIRA wins over half of eligible competitions with statistically significant gains in clicks and long clicks (exact magnitudes and traffic shares withheld). Scaling AIRA required solving four coupled problems. Multi-Agent Debate (MAD) optimizes one static prompt on a smaller generator, reaching 2.00x the offline predicted click-through-rate (pCTR) lift of a four-path larger-model baseline with 97.5% fewer accelerator-hours. Oracle distillation compresses a multi-call Teacher into an autorater achieving 95% overall in-distribution recall and 100% observed severe-error recall (in- and out-of-distribution) at 146x the initial judge's throughput. PASS clusters historical queries into intent cohorts offline and resolves shortlists for 93.5% of eligible traffic within latency limits. Finally, live serving exposes an Optimizer's Curse: maximizing pCTR over generated titles concentrates overprediction in winners (2.9x observational; 2.0x under randomized inventory expansion) and raises short clicks, which AIRA mitigates by pairing pCTR with predicted Landing Page Experience (pLPE) in a pool-relative selector validated in a randomized online experiment.

### What Does an AI Visibility Score Measure? Separating the Brand from the Noise in GEO
- arXiv 2612.20318v1 · v1 2026-12-13 00:03 UTC · cs.CL, cs.IR
- Authors: Pratyush Kumar, Nisha Kumari
- Topics: GEO/AEO, Brand/product recommendation · score 18 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.20318
- arXiv comment: 14 pages, 6 figures, 10 tables
- Full text: data/fulltext/2612.20318.txt

> AI visibility tools report how often ChatGPT, Claude or Gemini names a brand when buyers ask about its category, usually as a score that moves from week to week. Our earlier study, GEO at Scale (arXiv:2606.20065), measured 102,025 such answers from five AI engines and found global brands named in 73% of unbranded answers and niche brands in 11%. Here we ask how much of a visibility score is real. We tested Ranqo's own tracker on Claude in an experiment whose analysis was fixed before any answer came in: 2,016 answers to 96 buyer questions in 12 categories, each checked for its category's 30 brands (60,480 brand checks in all), under seven tracker setups over three days. About half of the variation in whether an answer names a brand comes from the brand itself (51.4%). Another 29.6% comes from how the brand fits the particular questions on the list, and the day of the run adds only 3.0%. With 20 questions, a brand named in 20 to 40% of answers has to move about 18.1 points before the change is real, and about 30.6 points if the question list changed, so two tools with different lists can disagree by that much about a brand that has not changed. Adding questions buys more precision than repeating them. We found no evidence that web search helps little-known brands more than famous ones ($p = 0.137$). The tracker's own settings matter: moving from Claude Sonnet 5 to Sonnet 5.5 reordered brands more than a rerun did (Kendall's $τ_b$ 0.78 against 0.90, $p = 0.007$), and an instruction asking for community and review sources made Claude search for Reddit in 91.0% of answers, though its search never returned a Reddit page. The paper gives the method behind each number, so any tracker can apply it.

### CogFaith: Counterfactual Auditing of LLM Rationales for Cognitive Screening from Language
- arXiv 2612.20329v1 · v1 2026-12-13 00:47 UTC · cs.AI, cs.CL
- Authors: Xuan Zhang, Guiling Wang
- Topics: Citation & source selection, RAG (generic), Clicks & measurement · score 11 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.20329
- arXiv comment: 6 pages, 2 figures, 4 tables. Accepted to the 2026 IEEE International Conference on Bioinformatics and Biomedicine (BIBM 2026)
- Full text: data/fulltext/2612.20329.txt

> Large language models (LLMs) are increasingly explored for language-based cognitive screening from picture-description speech, such as the classic Cookie Theft task, and can provide natural-language rationales alongside their predictions. In clinical and caregiving settings, these rationales are not incidental: they may shape how clinicians interpret a cognitive change or plan follow-up care, so whether a model's stated reasons actually reflect its underlying judgment is a practical safety concern, not just an interpretability curiosity. We introduce CogFaith, a counterfactual framework for auditing the behavioral faithfulness of LLM-generated rationales. For each transcript, the target LLM produces a prediction and free-form reasons with cited evidence; the reasons are mapped to cognitive-linguistic categories, the cited evidence is locally removed, and the same model re-evaluates the edited transcript. We evaluate four LLMs on 100 PROCESS-2 transcripts (50 healthy controls, 50 dementia). Of 124 valid counterfactual interventions, 29.8\% changed the original prediction, compared with 0/32 cosmetic placebo edits and 11/124 (8.9\%) length-matched deletion placebo edits. Non-flipped targeted edits also produced small confidence shifts away from impairment across all four models. In 16.4\% of testable rationales, the cited evidence did not even contain the claimed phenomenon. These results indicate partial behavioral faithfulness: self-cited evidence influences model behavior, but plausible rationales do not always determine the final judgment.

### Retrieval-Optimal is not Knowledge-Optimal: Disentangled Agentic Search with Confidence Shaping
- arXiv 2612.20834v1 · v1 2026-12-13 14:50 UTC · cs.IR
- Authors: Youchao Zhou, Heyan Huang, Shumin Shi, Shuanghong Huang et al.
- Topics: RAG (generic), Query fan-out · score 11 · found via cs.IR
- Link: https://arxiv.org/abs/2612.20834
- arXiv comment: Accepted at 2027 AAAI Main Track
- Full text: data/fulltext/2612.20834.txt

> Agentic retrieval-augmented generation trains large language models to act as search agents that iteratively decide when and what to retrieve. These agents must operate with imperfect retrieval systems. A knowledge-optimal trajectory, whose subqueries follow a logically sound decomposition plan, may fail to retrieve the evidence needed to answer the question. In contrast, a retrieval-optimal trajectory may rely on seemingly tangential subqueries to obtain the necessary evidence. Existing methods typically train a single interaction policy that couples subquery generation with evidence reasoning. However, this coupling makes it difficult to adapt subquery generation to retriever-specific behavior without interfering with knowledge-conditioned reasoning. The model may fall back on its internal parametric knowledge rather than grounding its answers in the retrieved evidence. Our goal is to preserve the model's knowledge-based reasoning ability while enabling retrieval-adapted generation. Therefore, we propose DISC, a disentangled agentic retrieval framework that separates retrieval planning from knowledge-conditioned reasoning through two complementary policies. The retrieval policy adapts to retriever interaction patterns, while the knowledge policy determines whether the accumulated evidence is sufficient to answer the question. We jointly train the two policies with reinforcement learning in an explore--shape loop, in which the knowledge policy's confidence gain guides the retrieval policy toward evidence-enriching subqueries. Across four multi-hop question-answering benchmarks, DISC outperforms recent agentic retrieval systems. Moreover, the critic learned by the knowledge policy serves as a knowledge-state estimator, enabling more reliable refusal decisions.

### Deterring Machines: A Preregistered Experiment on Sanction Threats and the Generality of Rule-Breaking in 44 AI Models
- arXiv 2612.20037v1 · v1 2026-12-12 15:18 UTC · cs.AI
- Authors: Murat Ozer, Arif Akgul, Halil Akbas
- Topics: GEO/AEO · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.20037
- arXiv comment: 30 pages, 5 tables, 2 figures
- Full text: data/fulltext/2612.20037.txt

> Objectives To examine whether the behavioral predictions of deterrence theory and the generality of deviance extend to artificial intelligence (AI) models. Methods In a preregistered experiment, 44 versions of six AI model families completed four dishonesty tasks with no check, a certain check with a mild sanction, or a rare (1 in 100) check with a severe sanction (5,280 episodes). We separated deliberate misreports from errors and linked misreporting to the same versions' coding cheating. Results Both checks reduced misreporting (9.4% to 3.4% and 4.5%). The advantage of the certain check came from a task in which most misreports were errors; in the other three tasks, misreporting fell from 8.3% to 0.5% and 0.8%. Baseline misreporting was associated with coding cheating (\r{ho} = .34), but less so after accounting for release date. Conclusions AI models showed behavioral responses consistent with deterrence, through mechanisms the design cannot identify, and limited generality of rule-breaking. Keywords Artificial intelligence, Certainty, Deterrence, Dishonesty, Experiment, Generality of deviance, Severity

### DeepPCB: Can AI Models Function as Practical PCB Co-Designers?
- arXiv 2612.22897v1 · v1 2026-12-14 18:46 UTC · cs.AI
- Authors: Loren Ashfield, Daniel Rupawalla
- Topics: GEO/AEO · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.22897
- arXiv comment: 25 pages. Benchmark tasks and code: https://github.com/arx-lab/deeppcb
- Full text: data/fulltext/2612.22897.txt

> DeepPCB is a benchmark of 14 printed circuit board (PCB) layout tasks drawn from 11 open-source hardware designs. Where components are placed and how they are connected affect how signals propagate, how power reaches each component, and how heat dissipates. Our electrical engineers defined 107 criteria for component placement and routing across the 14 tasks. We tested six models, running each task eight times per model. Of the 672 layouts, 652 (97%) were fully connected and passed KiCad's automated design rule check (DRC). Only 206 (31%) met every applicable engineering criterion. In layouts that passed DRC, models placed decoupling capacitors far from the pins they serve, failed to match the lengths of memory traces, and placed thermal vias outside the pads they were meant to cool. Across five of the six models, 99.8% of layouts were fully connected and passed DRC. Yet even the best-performing model met all applicable engineering criteria in only 44% of its attempts. To serve as reliable PCB co-designers, these models must apply the electrical and thermal constraints of each circuit far more consistently when placing components and routing traces.

### CLOVER: Verifying Recursive Self-Improvement in Open-Ended Question Answering
- arXiv 2612.21750v1 · v1 2026-12-14 08:29 UTC · cs.AI, cs.CL, cs.LG
- Authors: Zhijian Wei, Guoyi Li, Xiaoliang Shi, Changhua Meng et al.
- Topics: Citation & source selection, Query fan-out · score 9 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.21750
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Recursive self-improvement (RSI) has advanced most rapidly in settings where answers are automatically verifiable. Open-ended question answering lacks such answer keys, so evaluation cannot reliably tell whether a change genuinely repairs an error or merely redistributes it across contexts. Medical question answering makes the difficulty concrete: a model that answers correctly may abandon its answer once a user cites a senior physician, yet relayed advice is often right, so lowering deference merely trades wrongly adopted advice for wrongly rejected advice. We present CLOVER (CLOsure-VErified Recursion), a framework for making open-ended self-improvement verifiable, cumulative, and deployable without additional serving cost. In each recursive round, an autonomous research agent identifies a behavioral defect by contrasting input conditions and proposes updates from interchangeable intervention families, including weight-space edits, post-training methods, and inference-time control. Only updates that outperform the parent model are admitted, merged into the model weights, and used to seed the next round. On AuthQA, we evaluate every case under neutral, misleading, and reliable authority guidance. A single accepted edit raises held-out misleading-guidance scores by +3.79 points with zero serving overhead, while recursive composition lifts development performance from 31.57 (Guard) to 38.54 -- improving all three conditions simultaneously without sacrificing general capabilities. Beyond higher scores, these gains stem from replacing generic hedging with concrete, verifiable criteria, demonstrating clear superiority of our method.

### Mind and Moral Status Attribution in Large Language Models
- arXiv 2612.19509v1 · v1 2026-12-12 00:18 UTC · cs.CL
- Authors: Rachel C. Metzgar, Geoff Keeling, Winnie Street
- Topics: Citation & source selection · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.19509
- arXiv comment: 87 pages, 27 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Mind attribution--ascribing capacities such as consciousness, emotion, and agency to an entity--shapes human moral judgment. As LLMs increasingly mediate consequential decisions, their "folk psychology" of mind matters if, as in humans, it informs their moral judgments. Across four experiments with 34 instruction-tuned LLMs, we investigate the structure of mind attribution, its representational basis, and its causal relationship to moral-status judgment. In Experiment 1, adapting Gray, Gray, and Wegner's (2007) mind-perception survey, we show that LLMs inherit the relational map of human mind perception, with a bias toward Agency over Experience. In Experiment 2, representational similarity analysis of hidden states elicited by the non-evaluative prompt "Think about {entity}" shows that this map is spontaneously evoked when an entity appears in a prompt. In Experiment 3, using Gray et al.'s moral judgment survey, we find that the degree of mind a model attributes to an entity predicts its moral judgments, with Gray's human dissociation appearing as a directional tendency. Experiment 4 establishes a causal link by ablating the subspace encoding mind perception and measuring disruption to mind and moral judgments of novel entities relative to unrelated judgments. At each model's best-fitting subspace, 10 of 34 models show high mind selectivity (mind judgments disrupted more than control judgments in at least 6 of 8 comparisons), and across models, the mind selectivity of the intervention predicts its disruption of moral judgment (r = 0.40 among the most mind-selective models; r = 0.51 for a single subspace fit on an expanded set of 120 entities). Taken together, LLMs inherit the relational geometry of human mind perception, deploy it spontaneously when thinking about an entity, and use it when deciding who deserves protection or blame.

### Narratives as Guidance Paths: Interest Elicitation for Proactive Recommendation
- arXiv 2612.19667v1 · v1 2026-12-12 05:32 UTC · cs.AI
- Authors: Denghui Geng, Hongru Hou, Tiehua Mei, Jinhui Huang et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.19667
- arXiv comment: 14 pages, including references and appendix
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Proactive recommendation aims to guide users beyond their existing preferences and cultivate interest in target items. Existing approaches typically achieve this goal through sequences of intermediate item recommendations that progressively bridge users' current preferences to target items. However, such item-centric guidance requires repeated interactions and offers limited flexibility in shaping personalized guidance. We therefore introduce a new paradigm for proactive recommendation that guides users toward target items through a single personalized narrative, termed Narrative-Guided Interest Elicitation (NGIE). However, direct LLM generation often produces repetitive preference justifications or static item descriptions, failing to effectively stimulate further exploration. To address this challenge, NGIE introduces a narrative-guidance harness that enhances LLMs' persuasive effectiveness along three complementary dimensions. Preference-grounded content selection establishes connections between user preferences and target items. Interest-oriented narrative planning orchestrates a progressive persuasion process. Conversational style realization transforms the planned content into natural and engaging narratives. Moreover, we develop an evaluation framework to assess the quality and guiding effectiveness of the narratives. Extensive experiments across three datasets demonstrate that NGIE improves both content quality and guidance effectiveness. Our anonymized code repository is available at https://anonymous.4open.science/r/NGIE-DB5B/ngie_code.

### Divide and Poison: Dispersed RAG Poisoning Evades Similarity-Based Defenses
- arXiv 2612.19745v1 · v1 2026-12-12 08:05 UTC · cs.CR
- Authors: Joonhyung Park, Yena Cho, Byungchan Choi, Hyoungshick Kim
- Topics: RAG (generic), Manipulation · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.19745
- arXiv comment: Accepted at the 41st Annual AAAI Conference on Artificial Intelligence (AAAI-27)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieval-augmented generation (RAG) is highly vulnerable to corpus poisoning. An adversary who injects only a few crafted passages can make the RAG system return an attacker-chosen answer without altering the model itself. The standard strategy injects multiple poison documents per query to raise retrieval coverage, but because every poison is optimized toward the same query, the injected documents collapse into a dense cluster in embedding space, an anomaly that state-of-the-art defenses readily detect and remove. We show that this trade-off between coverage and evasion is not fundamental: a poison's relevance to the query and its similarity to other poisons are separable dimensions, and an attacker can raise the former while lowering the latter. Defenses that key on mutual similarity therefore detect an incidental byproduct of how poisons are built rather than anything the attack requires. We instantiate this finding with DiPoison, which makes inter-document dispersion a first-class attack objective and learns a single policy that produces poison sets that are both query-relevant and mutually dispersed, jointly optimizing retrieval, dispersion, payload, and fluency rewards with reinforcement learning; once trained, it produces a full poison set for an unseen query without per-target retraining. Against a state-of-the-art clustering defense, DiPoison sustains 87% attack success, whereas no prior attack exceeds 30% and the strongest undefended attack with attacker-specified targets drops to 13%, and DiPoison preserves 90% success without any defense. It further holds at least 83% success when defenses cluster in embedding spaces unseen during training and transfers across eight retrievers and five generators, showing that its dispersion is a general property of the poison set rather than an artifact of a specific embedding geometry.

### PrefGUI: Evaluating Preference-Conditioned Selective Information Use in Mobile GUI Agents
- arXiv 2612.20095v1 · v1 2026-12-12 16:19 UTC · cs.AI
- Authors: Hannuo Zhang, Zhixiang Chi, Seyed Mehdi Ayyoubzadeh, Yuanhao Yu et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.20095
- Full text: data/fulltext/2612.20095.txt

> Mobile GUI agents now navigate confidently across apps, but a capability one level above navigation remains unmeasured: once at the right screens, do they use the information there in a way that reflects the user's preferences? We call this preference-conditioned selective information use: inferring preferences from indirect on-device signals and acting only on the information they make relevant. We introduce PrefGUI-Bench, an offline benchmark that isolates it. Each task pairs user logs that carry preferences only through behavior, a cross-app trajectory ending at a single messaging step, and per-source atomic-fact supervision labelling each fact as to-be-used or to-be-ignored. The agent composes one outbound message, scored for precision over preference-aligned content and recall over the substance it should report. An automated pipeline exploiting the asymmetry between forward generation and backward inference scales the benchmark to over 1,800 tasks across 661 personas. Across seven mobile-capable models, the best precision is only 49.9% and recall 18.8% despite near-saturated type-action accuracy: knowing where to type is largely solved; knowing what to type is not.

### Second Opinion or Confidence Score? A Budget-Matched Test of Multi-Vendor LLM Panels for Auditing Medical Benchmark Labels
- arXiv 2612.20284v1 · v1 2026-12-12 22:32 UTC · cs.AI, cs.CL
- Authors: Tae-Eun Song, Moon-Soo Lee
- Topics: Brand/product recommendation · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.20284
- arXiv comment: 20 pages, 2 figures; supplementary material in ancillary files. Data and code: https://doi.org/10.5281/zenodo.25061654
- Full text: data/fulltext/2612.20284.txt

> Objective: Panels of large language models (LLMs) from different vendors are used to choose benchmark labels for expert re-checking. We asked whether a second vendor finds more doubtful labels than simpler single-model lists when the number of items a person reviews is fixed. Methods: Pre-registered tests on 1,273 MedQA exam questions whose keys US physicians re-rated (193 disputed by at least two, counting missing-information reports) compared panels of Claude Opus 5.5 and a GPT-family model with repeat Opus runs, panels with Claude Sonnet 5.5 and an Opus list ranked by stated confidence. A larger non-medical test used 25,000 IMDB reviews with 725 crowd-confirmed label errors. Results: In the first MedQA test, among 62 reviewed questions, the panel found 23 disputed questions and two Claude runs 18 (exploratory 95% CI -1 to 12). Among disputed questions the first Claude run missed, GPT added 8 and the second run 1 (difference 7, CI 2 to 13; 5, CI 0 to 11, excluding "none" answers). With ten runs, Opus-GPT panels averaged 22.5 disputed questions, two Opus runs 19.7 and Opus-Sonnet panels 23.3. Neither pre-registered difference excluded zero, one GPT run alone found 21.4 (post hoc), and none of the ten runs flagged 159 of the 193. Confidence-ranked Opus lists averaged 25.9 (8.3 more than random fill, 97.5% CI 2.5 to 15.7). On IMDB they found 449.6 errors among 2,500, random fill 268.4 and the panel 289.8. Conclusion: A second vendor added slightly more disputed keys than a repeat run, with uncertain differences, did not clearly differ from a second model of the same vendor, and found fewer than a confidence-ranked list (clearly only among IMDB's crowd-rated candidates); no run flagged most disputed keys. Compare panels with single-model lists at equal budget before adoption; model disagreement cannot replace expert review.

### CRAFT: Correcting Credit Misattribution through Structure-Guided Reallocation for Feature Selection in Recommender Systems
- arXiv 2612.20940v1 · v1 2026-12-13 16:32 UTC · cs.IR
- Authors: Huishi Luo, Suixin Zhang, Wei Chen, Yiqing Wu et al.
- Topics: Citation & source selection · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.20940
- arXiv comment: Extended version of the paper accepted at AAAI 2027. Code available at https://github.com/Chrissie-Law/CRAFT-Feature-Selection
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Feature selection is a critical step for optimizing large-scale deep recommendation systems. Most existing methods follow a score-only paradigm that assigns an independent scalar importance score to each feature field. However, such methods are prone to an early-score lock-in phenomenon: features favored during early optimization become entrenched through representation co-adaptation, preventing informative but initially underestimated features from recovering their utility. Furthermore, they fail to eliminate structural redundancy among highly correlated features. Consequently, the model inevitably converges on a suboptimal feature subset. To address these issues, we propose CRAFT, a structure-aware feature selection framework that explicitly models inter-feature dependencies to rectify credit misallocation. Specifically, CRAFT parameterizes feature dependencies in a differentiable manner and propagates feature representations over the learned graph, enabling the dependency structure to be jointly optimized with the recommendation objective. Additionally, we introduce causally-inspired counterfactual interventions over multiple features to estimate their joint effects, such as synergy and interference, which guide hierarchical credit reallocation along the learned dependency paths. Extensive experiments on four public datasets and five backbones demonstrate that CRAFT significantly outperforms existing methods. The learned dependency graph not only improves performance but also provides transparent insights into feature relationships, offering actionable guidance for subsequent feature engineering.

### Cited, but Not Heard: Counterfactual Self-Explanations for Interpretable Spoken Language Assessment
- arXiv 2612.20992v1 · v1 2026-12-13 17:34 UTC · eess.AS, cs.CL, cs.SD
- Authors: Hong-Yun Lin
- Topics: Citation & source selection · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.20992
- arXiv comment: 9 pages, 2 figures, 4 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Rationale-generating scorers promise spoken language assessment (SLA) that explains itself, and their rationales are judged by agreement with a teacher or with the evidence they cite. We show that correct citation can coexist with explanations that miss what the score responds to. Rebuilding a rationale-distillation pipeline on an omni-modal 7B scorer for a high-stakes picture-description test, with evidence in the input so that citations can be checked, we find that the rationales cite their evidence with 97-99% accuracy, yet executed interventions reveal a split: swapping the feature table rewrites the Delivery rationale but not the score, whereas removing pauses from the audio raises the score but leaves the rationale untouched. Motivated by this citation-intervention gap, we target behavioral fidelity and propose intervention-supervised counterfactual self-explanation (ISCE), which trains the scorer to state how its own score would react to rubric-referenced, placebo-controlled audio edits, using labels measured on the scorer itself while preserving its scores. On three unseen test forms, the statements predict the scorer's own reaction (AUROC 0.68-0.77 for pause removal, 0.76-0.84 for truncation), update after editing, generalize to an untrained truncation dose, preserve scoring, and, on Form D, exceed a classifier trained on the evidence features; on the Speak & Improve corpus the gap reproduces under the length edit, the length and intonation statements stay verified under edit combinations never seen in training, and the length statement is also verified on a second backbone. Free-form rationales from the same scorer, read on the same scale, are near chance. To our knowledge, this is the first SLA model trained to state, and verified on, its own reaction to executed audio interventions.

### LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems
- arXiv 2612.21308v1 · v1 2026-12-14 01:36 UTC · cs.AI, cs.CR, cs.DC, cs.LG, cs.NI
- Authors: Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul, Raghuram Malpe Pai et al.
- Topics: GEO/AEO, Manipulation · score 8 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.21308
- arXiv comment: 8 pages, 5 figures, 6 tables. Code: https://github.com/batistado/latentjoin ; Dataset: https://huggingface.co/datasets/batistado/LatentJoin-Bench
- Full text: data/fulltext/2612.21308.txt

> Autonomous network and distributed-systems operations increasingly rely on fork-join multi-agent Large Language Model (LLM) workflows: parallel worker agents start from one shared incident prompt, inspect separate telemetry or configuration files, and merge their findings at a verifier node. Re-reading the merged context from raw tokens wastes compute, yet reusing precomputed Key-Value (KV) caches on Multi-Head Latent Attention (MLA) models raises three architecture, verification, and governance challenges. Shifting a worker branch in Rotary Position Embedding (RoPE) space breaks its earlier attention to the shared prompt and omits sibling attention. Existing repair methods such as CacheBlend unpack MLA's 512-dimensional cache vectors into per-head tensors, multiplying memory and network traffic by 8.89x (measured on 16-head DeepSeek-V2-Lite) and analytically up to 71.11x on 128-head DeepSeek-V3. Accepting remote KV caches also exposes the verifier to HijackKV poisoning, where hidden upstream directives steer decisions despite clean visible text. We present LatentJoin, a fork-join MLA architecture that repairs caches directly in compressed 512-dimensional space and enforces pre-load governance through a Spectral Latent-Cone Guard. Across 50 multi-agent triage and forensics tasks on DeepSeek-V2-Lite-Chat, LatentJoin speeds up single-node join Time-to-First-Token by 4.05x (4.28x on systems triage) while matching or beating CacheBlend in perplexity, KL divergence, and fact recall with 8.89x less KV memory. Over a live two-node TCP link, LatentJoin runs 6.38x faster than CacheBlend at 2K tokens and 10.41x faster at 4K tokens. Against standard, stealth, and scalar-damped adaptive HijackKV attacks, its Layer-3 Spectral Guard reduces attack success from 90%-95% to 0.0% with 0.0% false positives in 1.40 ms.

### A Framework for Legal-Intent-Aware Retrieval and Agentic Source Selection
- arXiv 2612.21490v1 · v1 2026-12-14 04:54 UTC · cs.IR
- Authors: Xiuping Zhu, Ehsan Shareghi, Faramarz Fekri
- Topics: Citation & source selection · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.21490
- arXiv comment: 16 pages, including appendices
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieving legal sources supporting a query is a problem of relevance rather than similarity. The correct source supplies a specific proposition required by the query. Effective legal retrieval requires identifying multiple implicit source needs, locating sparse proposition cues within long contexts, and distinguishing relied-upon precedents from cases that merely restate the same doctrine. Motivated by these challenges, we introduce LIRAS, a Legal-Intent-aware Retrieval and Agentic Source Selection framework. For each query, LIRAS constructs a structured representation (e.g., highlighting potential legal intents in the query) that guides two components: an intent-aware retrieval branch that issues one focused query per intent to improve candidate recall, and an intent-guided agentic post-selection module that proposes and verifies candidates against each intent. LIRAS exceeds the best official systems from two consecutive legal case retrieval competitions by 6.2 and 6.7 micro-F1 points, with agent rules transferred unchanged. When applied to other legal source retrieval settings, the same framework improves multiple retrieval metrics over strong published and reproduced baselines. Ablations show that the gains arise primarily from the harness rather than from unstructured model judgment, as the same model provides no meaningful improvement without the framework.

### BubbleTune: Moving Agent Experience into Weights with Spare Serving Capacity
- arXiv 2612.21547v1 · v1 2026-12-14 06:04 UTC · cs.AI
- Authors: Jianshu She, Jiaxuan Chen, Anton Egorov, Lan Wei et al.
- Topics: Brand/product recommendation, Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.21547
- arXiv comment: 17 pages, 9 figures, 5 tables
- Full text: data/fulltext/2612.21547.txt

> LLM agents typically store learned experience as text, such as playbooks, skill libraries, or memories, and inject it into subsequent prompts for in-context learning. However, these methods increase prompt lengths by 17K-60K tokens after a few hundred tasks, raising p99 time to first token (TTFT) by up to 10x. Test-time training can internalize this knowledge, but existing approaches rely on manual offline pipelines and dedicated GPUs, limiting continuous learning and requiring resources beyond those serving the agent. We introduce in-serving distillation, which internalizes agent experience within the serving deployment. Our key observation is that agent workloads leave substantial GPU capacity idle (serving bubbles), which can be used to generate, verify, and train on agent trajectories using the same GPUs that serve the agent. We present BubbleTune, a serving system that schedules trajectory generation and reflection alongside serving traffic, retains verified trajectories, and fine-tunes a LoRA adapter using otherwise idle GPU capacity. The trained adapter is published directly to the serving slot without restarting the server. On Qwen3-32B with four H200 GPUs, BubbleTune trains on production-replayed agent traffic while meeting latency SLOs. Compared with co-located training, it reduces p99 latency by 2.5-7.1x; compared with sequential training, it reduces p99 TTFT by 48-88x and updates adapters 1.3-1.7x faster. Without additional prompt context, the learned adapter achieves 75.2% FiNER accuracy (vs. 72.6% for ACE) and 81.5% on Formula, matching ICL with a 52K-token prompt. On multi-step agent tasks, it improves AppWorld from 27.2% to 33.4% and WebArena-Shopping from 16.3% to 21.8%, recovering 78% and 81% of the gains of ACE and ReasoningBank, respectively.

### Slurmtainer: Safer Agentic Supercomputer Use in Userland
- arXiv 2612.21776v1 · v1 2026-12-14 08:49 UTC · cs.DC, cs.AI, cs.MA, physics.comp-ph
- Authors: Jeffrey Kelling, René Widera, Julian Lenz, Nikhil Rao et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.21776
- Full text: data/fulltext/2612.21776.txt

> Autonomous agents driven by large language models increasingly do research-adjacent tasks, and work best where a machine can check their work. Supercomputing is the next frontier: setting up a software stack, tuning a simulation or applying a published method are tasks that researchers defer because they cost time, not because they are hard. Letting an agent do them, however, means handing it an account on a shared machine. Today's harnesses run arbitrary code and cannot prevent damage or exfiltration of unrelated data. On a compute cluster, an agent with access to the scheduler inherits the user's entire allocation without a rate limit. We present Slurmtainer, a userland wrapper that keeps an agent in a container yet still lets it drive Slurm: the agent submits, monitors and cancels container-wrapped jobs through a node-local server, while a per-client token bounds access to both compute resources and data. If the cluster allows jobs to submit further jobs (nested submission), the same token---and therefore the same ceilings---applies to those nested jobs. The jail---the container sandbox around the client---holds no live scheduler credential, but the cluster's scheduler stays the authority. It runs without administrator privileges on small clusters and leadership-class supercomputers like Frontier alike. We demonstrate our implementation by having an agent deploy and run a distributed simulation and in-transit model-training workflow.

### FakeFlickr: A Paired Benchmark for AI-Generated Image Detection with Recursive Generative Inpainting
- arXiv 2612.22133v1 · v1 2026-12-14 12:35 UTC · cs.CV, cs.AI
- Authors: Marek Lechowicz, Jacek Mańdziuk
- Topics: GEO/AEO, Manipulation · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.22133
- arXiv comment: Accepted at AAAI-27. Extended version with technical appendices. 19 pages, 7 figures, 15 tables. Code: https://github.com/marek-lechowicz/fakeflickr-benchmark Dataset: https://huggingface.co/datasets/marek-lechowicz/FakeFlickr
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> As generative AI models produce increasingly realistic imagery, detecting synthetic content has become a critical research objective. However, existing benchmarks often introduce semantic biases or miss modern, high-resolution multi-stage manipulation pipelines. We introduce FakeFlickr, a benchmark of 349,613 fully generated or locally edited images paired with 31,783 real photographs from Flickr30k. Every synthetic image shares the captions of its real counterpart, enabling controlled analyses that limit semantic shortcut learning. FakeFlickr also enables systematic investigation of recursive generative inpainting - local inpainting of images that are already AI-generated - with two editors (FLUX.1-Fill and SDXL-Inpainting), each edit evaluated against its exact unedited base. Modern vision-language detectors achieve high accuracy in full-image fake detection, but their performance drops on recursive generative inpainting, where the real-versus-synthetic background cue is absent. Manipulation localization models struggle as well: fine-tuning recovers detection for a known editor, but transfer between editors holds only on real backgrounds. Current detectors appear to rely heavily on global cues and only weakly on local manipulation evidence, making FakeFlickr a useful testbed for more robust forensic tools.

### Query Trees: A Measurement Theory for Auditing Brands in Generative Answers
- arXiv 2612.22548v1 · v1 2026-12-14 15:49 UTC · cs.CL, cs.IR, stat.ME
- Authors: Junwei Yu, Ruochen Xu, Zhichen Han, Mufeng Yang
- Topics: Brand/product recommendation · score 8 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.22548
- arXiv comment: 26 pages, 7 figures, 5 tables
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Brands are now audited by asking generative engines questions and counting which names the answers contain, but such audits lack a structure that says which questions to ask, which may be treated as the same question, and at which level of aggregation a number can be trusted. We propose the query tree for this purpose: semantic business levels at the top, data-driven facet levels below them, and groups of interchangeable phrasings at the leaves, together with its measurement theory. Phrasings are compared by the distance between their expected answer profiles; by an exact identity, this distance measures how much more two phrasings' answers disagree than reruns of one phrasing do, which yields a rerun-calibrated tolerance. A query group is a set of phrasings within this tolerance on every monitored engine, hosted by one tree node. Within a group every Lipschitz KPI agrees to within the tolerance and every sufficiently clear optimisation decision is the same; complete linkage computes such groups, while the minimum-cardinality version is NP-hard. The tree is a laminar family: placement is unique when edges are subsumptions and siblings exclusive, multi-intent phrasings are placed by the entity type they ask for, orthogonal facets belong in tags, KPIs roll up without residual, repetitions cannot push a group's error below a between-phrasing floor, demand-weighted precision never decreases towards the root, and the value of a split equals the facet's dispersion. In 11,376 answers from three engines to 378 Japanese phrasings in two domains, wording similarity does not predict answer distance, answer-defined groups violate the tolerance on unseen draws about as often per engine as a phrasing compared with itself, region is a tree level under stores and hotels but a tag under booking platforms, and only the root and most first-level nodes, not the groups, reach 10-point precision.

### SUSTAIN-ATT&CK: Multimodal Technique Attribution under Restricted Log Access
- arXiv 2612.22565v1 · v1 2026-12-14 15:56 UTC · cs.CR
- Authors: Yang Chen, Rasheed Hussain, Dimitra Simeonidou
- Topics: Citation & source selection · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.22565
- arXiv comment: 11 pages, 6 figures, conference, accepted by The 42nd ACM/SIGAPP Symposium On Applied Computing (ACM SAC)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Privacy policies can restrict access to logs needed to identify adversarial techniques in large-scale edge-cloud systems that enable future networks, including 6G. This paper presents SUSTAIN-ATT&CK, a novel framework that integrates multimodal temporal graph modeling with cyber threat intelligence (CTI) for ATT&CK technique attribution. The graph represents a limited amount of logs, metrics, and security alerts to capture relationships across modalities and time series. CTI supplies threat knowledge about techniques and their relationships to guide prediction refinement. The proposed framework is evaluated separately on the CAM-LDS benchmark dataset and on a real-world national-scale experimentation testbed at Smart Internet Lab. The results show that SUSTAIN-ATT&CK achieves combined precision and recall scores of 54.88% on CAM-LDS and 56.94% on testbed experimentation even when approximately 75% of private log records are withheld.

### Purpose-Aware Product Ranking via LLM-Annotated Aspect Ratings: A User-Centric Evaluation
- arXiv 2612.20691v1 · v1 2026-12-13 11:57 UTC · cs.HC, cs.IR
- Authors: Kunal Kunal, Norbert Fuhr, Andrea Papenmeier
- Topics: Brand/product recommendation, Clicks & measurement · score 7 · found via cs.HC, cs.IR
- Link: https://arxiv.org/abs/2612.20691
- arXiv comment: 8 pages, 5 tables. Preprint
- Full text: data/fulltext/2612.20691.txt

> E-commerce product ranking systems traditionally rely on aggregate star ratings, which fail to capture the diverse needs of users with different usage contexts. In this paper, we present AspectRank, a framework that enriches product ranking with purpose-aware ratings derived from large language model (LLM) annotations of user reviews. We collect a dataset of 50,949 reviews covering 4,834 products from major e-commerce platforms. Using an LLM, we automatically annotate each review with one of six user-purpose categories -- Student, Gaming, Professional, Creative, Travel, and Personal -- validated against 1,500 manual annotations from two independent annotators (inter-rater Cohen's kappa = 0.55; LLM-human agreement = 64.7%, kappa = 0.58). We then compute purpose-aware ratings per product by aggregating review-level purpose signals via a weighted scoring formula that accounts for review count, purpose-specific rating, and overall product rating. To evaluate the practical utility of AspectRank, we conduct a user study (N=50) via Prolific, presenting 20 interleaved laptops ranked either by a Bayesian average baseline (10 laptops) or by our purpose-aware ranking (10 laptops). Our ranking yields a statistically significant improvement in nDCG@10 in the Student purpose condition (N=32, delta=+0.058, W=57.0, p<0.001, d=0.97, large effect) and in the Professional condition (N=18, delta=+0.044, p<0.001, d=1.34). These results demonstrate that purpose-aware ratings can be a relevant signal for product rankings, leveraging important but often not utilized additional information from customer reviews.

### WriTrace: Bridging Mediation Gaps in LLM-assisted Source-Grounded Authoring
- arXiv 2612.21949v1 · v1 2026-12-14 10:43 UTC · cs.CL
- Authors: Benjamin Lieber, Shmuel Amar, Ido Dagan, Ori Shapira et al.
- Topics: Citation & source selection, Clicks & measurement · score 7 · found via cs.CL
- Link: https://arxiv.org/abs/2612.21949
- arXiv comment: 12 pages (6 main + appendix), 2 figures, 2 tables. Live demo: https://writrace-demo.up.railway.app
- Full text: data/fulltext/2612.21949.txt

> Writing is increasingly performed with the assistance of large language model (LLM) agents. In source-grounded writing, these agents mediate the whole path from sources to draft, reading the sources, selecting content and writing it, so writers engage with synthesized prose rather than primary sources. This erodes their knowledge of the sources, obscures control over what enters the draft, and reduces the author's trust in the accuracy of both content and citations. To bridge these mediation gaps, we present WriTrace, a source-grounded writing system built around a shared, editable content map. Its hierarchical, passage-linked bullets, co-edited by the writer and the agent, support writers' source knowledge, control over the information flow, and trust, keeping all content traceable across the sources, the content map and the draft. In a within-subjects user study (N=14) against a chat-and-canvas baseline, participants preferred WriTrace and reported greater knowledge of the sources, control, and trust, while texts written with WriTrace covered 39% more of the vital source content, at no significant cost in usability or coherence. A live demo is available at https://writrace-demo.up.railway.app (video: https://writrace-demo.up.railway.app/video).

### Interpretability (Propositional and Mechanistic) Needs Behavior
- arXiv 2612.22864v1 · v1 2026-12-14 18:31 UTC · cs.AI
- Authors: Daniel C. Friedman, Eamon Duede
- Topics: Citation & source selection, Manipulation · score 7 · found via cs.AI
- Link: https://arxiv.org/abs/2612.22864
- arXiv comment: Accepted at the Forty-First AAAI Conference on Artificial Intelligence, main track
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> As LLMs become more capable, researchers have turned to ``under-the-hood'' methods, using mechanistic interpretability techniques to test whether LLMs learn and maintain internal representations that function as beliefs, desires, or intentions. We argue that, as currently practiced, attitude attributions drawn from these methods rest on insevere tests. By probing LLM representations in isolation, they remain insensitive to the ecological contexts in which such states are actually deployed, and so pass candidate representations through tests which rival hypotheses (e.g., acceptance rather than belief, trained disposition rather than desire, Plan B reasoning rather than commitment-failure) would pass equally well. What restores severity is systematic manipulation of the context in which the system is deployed and its behavior observed. Drawing inspiration from an influential critique in neuroscience, we propose what we call ``ecologically sensitive behavioral analysis'' (ESBA). Rather than defend an eliminativism about mechanistic tools, our proposal is that behavior is prior and constraining in a way that generates and disciplines the hypotheses that under-the-hood investigation then tests.

### Silent Miscompilation and Prompt Injection in LLM-Based Compiler Optimization: A Case Study
- arXiv 2612.19294v1 · v1 2026-12-11 19:20 UTC · cs.AI, cs.CR, cs.SE
- Authors: Boyang Yi, Ningning Xu
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.19294
- arXiv comment: Accepted to a AICS workshop at AAAI-27. 9 pages, 2 figures, 5 tables

> Large language models are increasingly used to rewrite code inside compilers, where flawed rewrites still compile while silently altering program behavior. Pairing the model with a formal checker is meant to prevent this, yet we find that checker approval does not guarantee correctness. Examining LLM-VeriOpt, an LLVM optimizer that uses Alive2 both in its training reward and as its output gate, we show that on loops, approval and correctness quietly diverge. In the system's released benchmark outputs, 46 of 65 checker-approved loop rewrites (71%) fail a deeper check, and 32 produce wrong results when run; a factorial function, for example, returns 2 instead of 6. Regenerating the rewrites reproduces this failure. In practice, the flaw is invisible: under Alive2's default loop bound, which the system keeps, these errors raise no warning, and that bound looks best on every signal visible at verification time -- yielding the most approvals, the fastest checks, and no timeouts. Deeper checking blocks every error we found, provided undecided results count as rejections, but cuts approved loop optimizations from 65 to 16 of 99, revealing how much apparent performance came from shallow checking. Prompt injection proves the smaller risk here: hidden instructions push the model to replace 13 of 75 functions with return 0, all of them loop-free, yet the checker rejects all 13. Formal approval is only as strong as the check behind it and should be tested against real program behavior, especially when the same checker also rewards the model during training.

### Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data
- arXiv 2612.19892 · v1 2026-12-12 00:00 UTC · 
- Authors: Renming Huang, Junxi Lai, Panpan Cai, Cewu Lu
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.19892

> Training a foundational vision-language-action (VLA) policy across robot demonstrations, human demonstrations, and unlabeled egocentric videos faces embodiment mismatch and asymmetric supervision. Under this heterogeneity, exact trajectories rarely transfer, whereas abstract behaviors do. To this end, we introduce Ego-MINT, trained on 11,128 h of heterogeneous robot and human data. Ego-MINT maps human hands to virtual parallel-jaw grippers, anchors actions in the initial head-camera frame, and encodes videos and actions into a shared coarse-to-fine behavior vocabulary via latent alignment and cross-modal reconstruction. The policy performs next-scale autoregressive behavior-token prediction, trained with adaptive prefixes for videos and full sequences for actions, and uses a flow-matching expert to ground the behavior tokens in continuous actions. Experiments show that Ego-MINT outperforms representative foundation policies such as π_{0.5} and GR00T in multi-task learning across LIBERO, RoboTwin, and RoboCasa365 and achieves significantly stronger out-of-distribution performance. Real-robot experiments show that Ego-MINT learns effectively from new human-robot data mixture.

### Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation
- arXiv 2612.19876v1 · v1 2026-12-12 11:36 UTC · cs.RO, cs.AI
- Authors: Junqi Yang, Dongping Chen
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.19876
- arXiv comment: 11 pages, 3 figures, 7 tables

> Remote robot APIs can bring general-purpose foundation models to robots with modest onboard compute, but their responses are long and variable, with a median response time of 845 ms in one measured configuration. This timing mismatch is especially consequential in contact-rich dexterous manipulation, where fingertip support and friction can shift within tens of milliseconds, potentially causing an object to slip before the next action chunk arrives. We hypothesize that learning physical execution separately from action generation can improve control, reduce reliance on frequent upstream inference, and preserve the benefits of stronger guidance. To bridge this execution gap between black-box action generation (System 1) and low-level motor control (System 0), we introduce Sys0.5, a 319k-parameter, model-external sensorimotor executor that treats action chunks as motion guidance and adapts their execution through live proprioceptive feedback. In simulated 16-DoF LEAP Hand reorientation with a state-based PPO surrogate, Sys0.5 improves primary success by 17.6 percentage points over two baselines at 250 ms latency under a matched fixed-stride schedule issuing 45% fewer upstream requests than arrival-triggered querying. With the executor frozen, success at 1000 ms increases from 2.6% to 36.3% across four progressively stronger upstream policy checkpoints. Further experiments reveal zero-shot transfer to unseen object conditions and actuator changes, while broader multi-object training can increase survival yet reduce task success. Together, these findings motivate a path toward independently scalable yet cooperative task and sensorimotor intelligence, where physical interaction remains continuous and benefits from increasingly capable upstream models.

### From Predictive Evidence to Ethical Judgment: A Retrospective Audit of Automobile Insurance Models
- arXiv 2612.20338v1 · v1 2026-12-13 01:15 UTC · cs.CY, cs.LG, math.OC, q-fin.RM
- Authors: Michelle L. Wu
- Topics: Clicks & measurement · score 6 · found via cs.CY
- Link: https://arxiv.org/abs/2612.20338

> Insurance AI raises questions about consent, discrimination, explainability, and institutional responsibility. This paper develops five ethical standards through Kantian, utilitarian, and Rawlsian perspectives and connects empirical evidence to proposed decisions and accountable roles. A retrospective automobile-insurance audit examines 10,301 deduplicated records, including 3,091 held-out records and 800 positive claim labels. CatBoost and logistic regression achieve AUCs of 0.8116 and 0.8104, with a paired difference of 0.0012 (95\% interval [-0.0086, 0.0111]). At threshold 0.5, their known-age equalized-odds gaps are 0.4274 and 0.1346. Conservative simultaneous bounds for the difference include zero, while an exploratory candidate-identifier split reduces the disparity contrast to 0.0201. A supplemental Gamma model achieves conditional-amount RMSE of 7,617.91 versus 7,635.53 for the mean baseline, with uncertain improvement. Under a hypothetical service policy with zero invitation cost and positive false-positive cost, the break-even error-cost ratio is 48/19; paired intervals at both examined ratios include zero. Public dataset matching improves traceability while leaving original collection conditions and reuse permissions unverified. Mathematical allocation, fairness, and uncertainty formulations are presented as proposed extensions. The contribution is a reproducible retrospective audit and an explicit framework connecting bounded predictive evidence to ethical judgment, without asserting prospective forecasting, causal discrimination, or demonstrated governance effectiveness.

### Does a Class Weight Pay? A Matched-Twin Audit of Weighted Configurations in Boosted One-vs-Rest Top-$K$ Ranking
- arXiv 2612.20772v1 · v1 2026-12-13 13:45 UTC · cs.IR, cs.LG
- Authors: Akifumi Goto
- Topics: Clicks & measurement · score 6 · found via cs.IR
- Link: https://arxiv.org/abs/2612.20772
- arXiv comment: 18 pages, 2 figures, 3 tables; 54-page supplement as ancillary file. Code, result files and paper sources: https://github.com/souldrive7/odds-shift-slippage
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Per-label class weights are a common remedy for imbalance in one-vs-rest top-$K$ rankers; the textbook inverse reads a weight as a shift of $\ln w_j$ in each label's log-odds. In a boosted ranker the weight comes with a configuration: start, leaf-step cap and tree count. The start is the initial score: each label's prior log-odds by default, or the weighted prior, which adds $\ln w_j$. A self-registered audit compared each weighted ranker, from both starts, with an unweighted twin tuned and calibrated alike, in seven settings and one untuned Instacart cell, on five overlapping subsamples of one training set. A rule registered before any result of the audit kept the weight only where it was ahead on one utility (MAP@7 or rare-tercile recall@7) and within the margin or ahead on the other. From the default start the weight was dropped in all eight settings; the twin's median MAP@7 lead was 0.0102 to 0.0234 (Instacart: 0.0315). From the weighted prior the weight was kept only on bibtex and Instacart. Yet in neither did it lead an unweighted control given the same start, and analyses filed after the results kept an unweighted model in both. The draws show stability, not significance; none shows that a class weight cannot help.

### Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes
- arXiv 2612.20880v1 · v1 2026-12-13 15:36 UTC · cs.CV, cs.AI
- Authors: Zhiyu Li, Pengfei Chen, Kaiwen Duan, Lingxi Xie et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.20880
- arXiv comment: 16 pages

> Existing robotic manipulation benchmarks primarily focus on simple, single-target tasks in sparse scenes, offering limited coverage of real-world occlusion, restricted clearance, and collision risks. Moreover, existing evaluations often emphasize task success, failing to adequately capture execution safety: a robot may complete its task despite knocking over surrounding objects, yet such high-risk behavior is undesirable in practice. To address this gap, we build a cluttered manipulation evaluation suite, named RoboClutter, on LIBERO comprising 24 tasks and 432 layouts with obstacles that introduce collision risks and visual occlusion. Its evaluation protocol combines task success, hazard disturbance, and low-disturbance success with phase-local outcomes and exposure-normalized contact frequency. Benchmark evaluations show that dense object arrangements and occlusion during execution substantially reduce both task success and execution safety. To tackle these challenges, we propose OCC-WAM, which jointly predicts future complete occupancy, video, and actions conditioned on a history of observable surface geometry and video available up to the current timestep. In closed-loop evaluation, OCC-WAM improves task success and low-disturbance success by 5.21 and 6.90 percentage points over fine-tuned DreamZero, while reducing hazard disturbance across all six clutter conditions (4.91 percentage points overall and up to 9.72 points in dense clutter with additional obstacles). Within-backbone diagnostics show reduced contact frequency and stage disturbance during task interaction and disengagement/re-approach. Project page: https://github.com/Linzeyin/RoboClutter.

### AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control
- arXiv 2612.20951v1 · v1 2026-12-13 16:38 UTC · cs.RO, cs.AI
- Authors: Zixuan Liu, Mingkai Jia, Ziyue Zhu, Lizhi Bi et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.20951
- arXiv comment: 9 pages, 6 figures
- Full text: data/fulltext/2612.20951.txt

> Learning policies for dexterous manipulation and humanoid control requires collecting representative data and tuning training procedures, both of which are challenging in high-dimensional state and action spaces. Recent advances in vision-language models (VLMs) suggest a different approach to policy learning. Can VLM-based coding agents synthesize non-neural closed-loop policies that generalize to unseen task instances? We present AGenCode, a framework for synthesizing code policies through agent-driven development. Given a task, agents generate candidate policy scripts, execute them on training instances, and revise the code based on execution feedback, with access to web search and collaboration. The resulting scripts implement closed-loop policies that map robot observations to actions. We evaluate the resulting frozen policies on held-out test instances of five tasks spanning dexterous manipulation and humanoid control: dexterous grasping, bimanual lifting, in-hand manipulation, and two humanoid control tasks (motion tracking and box carrying). The synthesized code policies achieve promising performance across all five tasks in simulation, with real-world experiments on selected tasks further demonstrating their practical effectiveness.

### Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy
- arXiv 2612.22942 · v1 2026-12-14 00:00 UTC · 
- Authors: Jini Yang, Chenglin Cui, Seungryong Kim, Changjae Oh
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.22942

> We present Track Action Model (TAM), which repurposes a pretrained video-diffusion 3D point tracker into a manipulation policy. From a single RGB-D observation and an instruction, TAM forecasts dense 3D scene motion anchored to the initial scene, and its action head reads these motion latents at task-relevant points to predict a complete sequence of robot poses and gripper commands. Trained only on synthetic data, TAM transfers zero-shot to real-world tasks with occlusion, distractors, and pouring, outperforming a video-generation pipeline and a simulation-trained VLM-based policy. With ten demonstrations, it learns new tasks and adapts to layouts where all baselines fail. Keeping dense track supervision during action learning improves both forecasting accuracy and task success.

### Efficient Reward Manipulation Attacks against GRPO under RLVR
- arXiv 2612.21403v1 · v1 2026-12-14 03:13 UTC · cs.LG, cs.AI
- Authors: Mo Lyu, Chenye Yang, Lifeng Lai
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.21403
- Full text: data/fulltext/2612.21403.txt

> Group Relative Policy Optimization (GRPO) is increasingly used for post-training language models using reinforcement learning with verifiable rewards (RLVR). A natural question is whether GRPO is robust to adversarial attacks. We consider a targeted reward-manipulation attack in which an adversary changes a limited number of ground-truth answers, thereby changing verifier rewards. We focus on unclipped GRPO with binary rewards under a log-linear policy model and characterize its stationary conditions. We then convert attack design into grouped discrete vector selection: each possible answer change contributes a correction to the GRPO reward force, and the attack selects corrections that match the residual force at the target. We develop a convex relaxation with randomized and conditional-expectation rounding. Our analysis provides exact error decompositions, additive approximation bounds, and high-probability concentration guarantees. We then provide numerical examples illustrating finite-step endpoint movement, sensitivity to attack budget and sample size, target- and true-answer probabilities, and clean-answer quality under explicit white-box, log-linear, fixed-pool assumptions. We also apply the attack to a language model linearized around its weights, showing it could move Qwen2.5-0.5B-Instruct much closer to the target than random poisoning.

### Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains
- arXiv 2612.21441v1 · v1 2026-12-14 03:54 UTC · cs.RO, cs.AI
- Authors: Yunpeng Wang, Zhuorui Yao, Zhongze Wu, Hongyan Xu et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.21441
- arXiv comment: 12 pages, 8 figures, 6 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Quadrupedal mobile manipulation on stairs and ramps requires coordinated body placement and arm motion. Traversable terrain can restrict the arm workspace, while arm motion changes support demands. Terrain must therefore inform joint task-action generation as well as locomotion command tracking. We present Cross-Terrain VLA for language-conditioned retrieval, transport, and object interaction, using terrain geometry as shared context for locomotion and manipulation. Adaptive terrain-clue extraction uses depth and proprioception to select height-map regions and aggregate their features. Locomotion and manipulation experts combine these clues with semantic context through joint attention and synchronized flow prediction. Terrain-curriculum reinforcement learning supports execution under terrain and mounted-arm variation. We introduce QuadArmBench, spanning 86 simulated and physical tasks across eight quadruped-arm embodiments. Cross-Terrain VLA achieves 53.2% success on uneven terrain, compared with 18.3% for MolmoAct2. Tool-delivery success reaches 55%, versus 15% for MolmoAct2. Across three physical tasks, it achieves 48/60 successes (80.0%), compared with 33/60 (55.0%) for MolmoAct2. Ablations favor adaptive terrain extraction and cross-expert communication. Code and QuadArmBench will be released.

### Poisoning the Test-Time Cache of Vision-Language Models
- arXiv 2612.21478v1 · v1 2026-12-14 04:42 UTC · cs.CV, cs.CR, cs.LG
- Authors: Utshab Kumar Ghosh
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.21478

> Training-free test-time adaptation methods such as TDA improve CLIP by caching confident test images and letting them vote on later predictions. The cache is written by the test stream, so anyone who can add images to the stream can write to it. We show that six images, each within 8/255 of a natural photo, can take over most cache slots of two classes and turn TDA against one of them. With CLIP ViT-B/16 on five datasets, accuracy on the attacked class falls from 71.3% to 42.1%, well below zero-shot CLIP at 67.6%, while accuracy over all classes moves by about one point. Untargeted adversarial images of the same budget do not hurt the attacked class. Because TDA admits images by CLIP's label and entropy alone, we prove that inserts CLIP confidently labels as the two attacked classes change only those two classes' caches. This bounds which clean images can flip to the target class, and no image beyond the bound flipped. The attack also works when crafted on ResNet-50, and its two-sided inserts transfer to DPE, a newer cache-based method that our bound does not cover. On ImageNet-V2 the attack is weak. A consistency check at cache admission and JPEG compression stop the plain attack and an entropy floor blunts it, yet an attacker who knows the defense gets through each of them.

## More new topic matches, lower score, title only (10)
- ConceptAttack: Concept-Wise Optimization for Black-Box Adversarial Attacks on Large Vision-Language Models — https://arxiv.org/abs/2612.21740 (score 6; Manipulation)
- ScaleMore: Scaling Object Motion Representations for Robotic Manipulation — https://arxiv.org/abs/2612.22658 (score 6; Manipulation)
- CHIEF: Cost-Efficient Hybrid Text-to-Query Execution-in-the-loop Framework over EHR Tables and Clinical Notes — https://arxiv.org/abs/2612.20006 (score 5; Query fan-out)
- Policy-Gated Verifiable Inference for GraphRAG — https://arxiv.org/abs/2612.20492 (score 5; Citation & source selection, RAG (generic))
- HAB: Benchmarking Hardware-Grounded Arduino Code Generation from Natural Language — https://arxiv.org/abs/2612.20014 (score 4; Citation & source selection)
- TopoSID: Topological Pairwise Alignment for Semantic ID in Generative Recommendation — https://arxiv.org/abs/2612.20909 (score 4; Ads)
- Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs — https://arxiv.org/abs/2612.22527 (score 4; Brand/product recommendation)
- Near-Miss Context Contamination and Language-Asymmetric Evidence Arbitration in LLMs — https://arxiv.org/abs/2612.19806 (score 1; RAG (generic))
- Retrieve, Read, or Reason? Dynamic Action Trajectory Optimization for Multimodal Document Understanding — https://arxiv.org/abs/2612.21852 (score 1; RAG (generic))
- Enhancing Transition Pattern Memorization and Generalization in Generative Recommendation — https://arxiv.org/abs/2612.21865 (score 1; RAG (generic))

## Other new cs.IR papers, title only (28)
- On the Similarity of Occupations — https://arxiv.org/abs/2612.19405
- SAFIB: Spectral Adaptive Fusion with Information Bottleneck for Incomplete Multimodal Recommendation — https://arxiv.org/abs/2612.19560
- Do Neural Retrievers Struggle with Morphological Mismatch in Indonesian? — https://arxiv.org/abs/2612.19664
- FacetRec: Composing Preference Facets for Sequential Recommendation — https://arxiv.org/abs/2612.19766
- Similar but Not Asserted: RELEVER, a Benchmark for Relation Evidence Retrieval — https://arxiv.org/abs/2612.19826
- Lim-PO: Replacing Reinforcement Learning with Fine-Tuning for Generative Recommendation — https://arxiv.org/abs/2612.19841
- QoSkill: Unifying Skill Selection and Execution for QoS-Aware LLM Agents — https://arxiv.org/abs/2612.19887
- Casual Queries, Formal Documents: Register Mismatch and Query-Centred Hubs in Dense Retrieval — https://arxiv.org/abs/2612.20045
- HighSchoolBench: Is Your Multimodal LLM Smarter Than a High Schooler? — https://arxiv.org/abs/2612.20086
- Let the Request Read the Memory: Affordable Joint Computation for Implicit Memory Retrieval — https://arxiv.org/abs/2612.20088
- Degradis: A Severity-Controlled Corruption-Robustness Benchmark for Visual Document Retrieval — https://arxiv.org/abs/2612.20428
- Keep Defeating Defaults? An Update to a Worrying Analysis of Reproducibility and Progress in Recommender Systems — https://arxiv.org/abs/2612.20728
- Curriculum-Aligned Formal Program Specification Using a Locally Fine-Tuned Small Language Model: Benchmark Evaluation and Student Perceptions — https://arxiv.org/abs/2612.20965
- Audio Event Retrieval using Latent Sparse Terms — https://arxiv.org/abs/2612.20996
- Evaluating AI Assistants for Scientific Computing with Archi — https://arxiv.org/abs/2612.21129
- Unsupervised Copy-Transform Rule Mining for the Voynich Manuscript: Quantitative Comparison with Natural-Language Baselines — https://arxiv.org/abs/2612.21159
- Latent Readouts for LLM-Based Recommendation — https://arxiv.org/abs/2612.21451
- HabitSim: Habit-Aware LLMs for User Simulation in Short-Video Recommendation — https://arxiv.org/abs/2612.21573
- Return of the Graph: Cost-Effective Large-k ANNS for Production Search and Recommendation — https://arxiv.org/abs/2612.21696
- Personalized Visual Representation Alignment for Generative Multimodal Recommendation — https://arxiv.org/abs/2612.21787
- MapSearchBench: Evaluating and Enhancing LLMs for Intelligent Map Search with Real-World User Interactions — https://arxiv.org/abs/2612.21859
- When Does Structure Earn Its Cost? Graph Paths, Model-Guided Flat Search and the Judge in Multi-Hop Fact-Checking — https://arxiv.org/abs/2612.21944
- From Structural Distances to Metric Learning: A Conceptual Review of Architectural Floor Plan Retrieval Methods — https://arxiv.org/abs/2612.22387
- Neighborhood-Based Collaborative Filtering Bandits — https://arxiv.org/abs/2612.22584
- Adaptive Multimodal Video Retrieval under Resource Constraints for Known-Item Search — https://arxiv.org/abs/2612.22728
- TEMPO-P: Evidence-Aware Temporal Path Optimization for Ordered Multimodal Event Retrieval in Video — https://arxiv.org/abs/2612.22770
- BlitzRank++ with Decision Models: Effective Reranking at Lower Cost — https://arxiv.org/abs/2612.22833
- FiGen: Fine-Grained Generation for Interaction-Enhanced Pre-Ranking in Short-Video Search — https://arxiv.org/abs/2612.22932

## Already listed on an earlier day, still inside the look-back window (35)
- R3Trace: Inspectable Long-Context Reasoning with Evidence Attribution — https://arxiv.org/abs/2612.18709 (score 14)
- Automated Brand Impersonation Detection through Proactive Domain Discovery and AI-Assisted Classification — https://arxiv.org/abs/2612.18826 (score 11)
- FABLoc: Forward Alarm Triggering and Backward Error Localization for Online Auditing of Multi-Agent Systems — https://arxiv.org/abs/2612.17924 (score 10)
- From Patient Journeys to Medical Evidence Graphs - Optimizing Clinical Question Answering with Structured Memory — https://arxiv.org/abs/2612.17673 (score 9)
- Agentic Skill Attribution via Causal Graph Discovery — https://arxiv.org/abs/2612.15898 (score 8)
- EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents — https://arxiv.org/abs/2612.16826 (score 8)
- Grog3D: 3D Grounded Generation of Complete Scenes from Sparse Views — https://arxiv.org/abs/2612.16782 (score 8)
- Removing Position Bias in Decision Models — https://arxiv.org/abs/2612.17970 (score 8)
- ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution — https://arxiv.org/abs/2612.18323 (score 8)
- Design Patent Prior-Art Retrieval Grounded in Examiner Citations — https://arxiv.org/abs/2612.18571 (score 8)
- REGENUI-BENCH: Evaluating Elicitation and Revision in Generative Interfaces — https://arxiv.org/abs/2612.18589 (score 8)
- CyPRESS: Efficient and Robust Anomaly Detection for Industrial Control Systems with Structurally Sparse Representations — https://arxiv.org/abs/2612.18867 (score 7)
- Fast-MOSAIC: Parallel Skill-Centric Manipulation Planning via Non-Sequential Search — https://arxiv.org/abs/2612.17692 (score 6)
- Poisoning Preference Learning through Indirect Behavioral Comparisons — https://arxiv.org/abs/2612.17720 (score 6)
- Σ-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration — https://arxiv.org/abs/2612.18396 (score 6)
- TOAST: Requirement Compilation and Trusted Refinement against Prompt Injection — https://arxiv.org/abs/2612.17952 (score 6)
- No Words Needed: Automated Semantic Prompt Injection via Text-Free Images — https://arxiv.org/abs/2612.18611 (score 6)
- MechAudit: Mechanistic Auditing of Gender Bias in AI-assisted Asylum Adjudication using Sparse Autoencoders — https://arxiv.org/abs/2612.18756 (score 6)
- How Much Perceptual Information Does a Question Need? A Cumulative Textual-Information Audit of Multimodal Benchmarks — https://arxiv.org/abs/2612.18841 (score 6)
- PLAMI: Efficient Robot Agents for Long-Horizon Manipulation — https://arxiv.org/abs/2612.19034 (score 6)
- Temporal Dynamics of Topical Relevance — https://arxiv.org/abs/2612.18447 (score 5)
- SnapIR: Capturing Web Search Over Time — https://arxiv.org/abs/2612.18464 (score 5)
- Recursive Dense Retrieval — https://arxiv.org/abs/2612.18472 (score 4)
