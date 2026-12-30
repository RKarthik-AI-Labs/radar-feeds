# Paper candidates — 2026-12-30 (IST)

Generated 2026-12-30 08:28 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 29 new topic matches · 11 other new cs.IR · 59 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (29), highest score first

### Context-Slot Priors in AI Source Selection for AEO and GEO: Controlled Measurements on One Model
- arXiv 2612.45621v1 · v1 2026-12-28 22:24 UTC · cs.CL, cs.IR
- Authors: Soroush Mehri, Mehrdad Mehrbod, Mojtaba Ebadi, Maziar Gomrokchi
- Topics: GEO/AEO, Citation & source selection · score 18 · found via cs.CL, cs.IR, search abs:"answer engine", search abs:"generative engine optimization"
- Link: https://arxiv.org/abs/2612.45621
- arXiv comment: 7 pages, 1 table. Project page: https://www.elementera.com/research?r=qHQTtf
- Full text: data/fulltext/2612.45621.txt

> When an AI answer engine composes an answer from several retrieved sources, the order in which those sources sit in the model's context may affect which ones it cites. For answer engine optimization (AEO) and generative engine optimization (GEO) this context slot is often confused with search rank. We measure the slot prior directly, in a controlled setting: a field of six candidate sources drawn from 24 synthetic entities, with nothing to tell the candidates apart on merit and no rank label, in which a byte-identical copy of one source is rotated through all six slots. On one OpenAI model deployment (gpt-5-5, temperature 0.7, low reasoning effort), the source in the first slot was cited in 0.4881 [0.4593, 0.5139] of answers, with 1,008 answers per slot, against 0.0982 in the last slot, a gap of 39.0 percentage points [35.9, 42.1]. The curve reached its lowest value at the fourth slot, 0.0625, and recovered weakly at the sixth, so it is not monotone. A context slot is not a search rank, and the result holds for one model in one controlled setting; the OpenAI deployment has since been retired, so these runs cannot be repeated on it. Intervals are 95 percent, from a bootstrap over entities.

### What Does a Training Token Buy? Contextual Information Gain Beyond Perplexity Across Open Model Suites
- arXiv 2612.45730v1 · v1 2026-12-29 01:05 UTC · cs.CL
- Authors: Anton Kovalev, Raphael Anaadumba, Nazim A. Belabbaci, Mohammad Arif Ul Alam
- Topics: GEO/AEO · score 10 · found via cs.CL
- Link: https://arxiv.org/abs/2612.45730
- arXiv comment: 29 pages, 9 figures, 15 tables
- Full text: data/fulltext/2612.45730.txt

> A held-out loss can fall because a language model uses its context better, or because its expectations before it sees any context improve. A loss curve alone cannot tell the two apart, because the loss sums both contributions. We separate them by scoring each held-out token twice, once given its context and once under the model's own contextual marginal distribution, its next-token prediction averaged over reference contexts. The difference between the two surprisals, contextual information gain (CIG), is the pointwise mutual information between context and token under the model. We measure both terms on 790 public checkpoints from seven model families (14M to 12B parameters) and 206 held-out texts, and we judge every trend against each model's own checkpoint-to-checkpoint noise. Where learning rate and data mixture are documented to be constant, the loss is still falling at 173 times the Chinchilla-optimal budget. At matched training tokens, larger models improve faster per doubling on all four model-size ladders (same data, different sizes). An additive scaling form, by contrast, predicts no dependence on size. Late in training, only the 70M and 160M Pythia models degrade. Models learn the unconditional term early, since it supplies 40 to 54% of the fall in loss in the first thousand steps of twelve Pythia runs. Afterwards, against a reference that covers the evaluated vocabulary, it supplies under 3% in thirteen of fifteen runs. Against a small reference the same term appears to drift, yet this drift is a systematic error of the estimate, proportional to the share of evaluated tokens that the reference lacks. Finally, articles that predate the training corpus hold a per-token advantage over later articles, which we locate in the unconditional term. It appears within a thousand steps at every model size, and token counts without any model reproduce it.

### EmbleMR: Gaze-Gesture Multimodal Interaction with Real-World Objects in Mixed Reality
- arXiv 2612.45946v1 · v1 2026-12-29 04:58 UTC · cs.HC
- Authors: Gangtae Park, Juyoung Lee, Hyunyoung Han, Jieun Han et al.
- Topics: Citation & source selection, Clicks & measurement, Manipulation · score 10 · found via cs.HC
- Link: https://arxiv.org/abs/2612.45946
- arXiv comment: 21 pages, 9 figures, CHI '27
- Full text: data/fulltext/2612.45946.txt

> Head-mounted displays (HMDs) continuously sense users' gaze, head, hands, and surroundings, yet object-centric interaction in Mixed Reality (MR) still largely relies on object-anchored GUIs and voice commands. We propose EmbleMR, a gaze-gesture multimodal interaction technique that uses gaze to select a target object and hand gestures to specify an action. Through a gesture elicitation study, we derived a user-defined gesture vocabulary for 11 referents and then implemented an open-source pipeline on Android XR that supports a selected, representative set of seven of them. In a user study comparing EmbleMR with UI and voice-based baselines, EmbleMR was the fastest overall and was never significantly slower than UI. Subjective user experience diverged by action: gestures were favored for tasks including follow-up manipulation or multiple targets; UI for simple single-step tasks; Voice+Gaze for open-ended queries. We use these quantitative and qualitative results to derive design guidelines for object-centric interaction in MR.

### Explainable Multiclass Classification of Hematological Malignancies with Quantitative Attribution Analysis
- arXiv 2612.46177v1 · v1 2026-12-29 08:19 UTC · cs.CV, cs.AI
- Authors: Rubab Tahir, Muhammad Afzaal, Minahil Shahzad, Rabail Asghar et al.
- Topics: Citation & source selection, RAG (generic) · score 9 · found via cs.AI
- Link: https://arxiv.org/abs/2612.46177
- arXiv comment: 15 pages, 7 figures
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Microscopic classification of hematological malignancies relies on the identification of distinctive cellular and tissue morphological features. Although deep learning has advanced automated hematological image classification, the morphological complexity of different malignancies and the interpretability of model predictions remain important challenges. This study presents an integrated deep learning framework for multiclass classification of hematological malignancies and quantitative assessment of model explanations. A dataset comprising 32,715 microscopic images from five public collections was organized into seven categories encompassing leukemia, lymphoma, multiple myeloma, and healthy blood cells. Three pretrained convolutional neural networks, GoogLeNet, ResNet-50, and EfficientNet-B0, were evaluated through stratified three-fold cross-validation followed by held-out testing. Among the three architectures, ResNet-50 achieved the highest classification accuracy (98.68%) and macro-averaged F1 score (98.49%) on 4,909 test images, outperforming GoogLeNet (97.17%) and EfficientNet-B0 (96.64%) in overall accuracy. ResNet-50 also attained the highest F1 score across all seven categories. To examine the faithfulness of model explanations, Grad-CAM, Grad-CAM++, LIME, and SHAP-BPT were quantitatively evaluated using insertion and deletion metrics on a class-balanced subset of 175 test images. SHAP-BPT achieved the highest mean insertion AUC for GoogLeNet (0.8857) and ResNet-50 (0.8355), whereas Grad-CAM achieved the highest value for EfficientNet-B0 (0.8688). SHAP-BPT consistently yielded the lowest mean deletion AUC across all three architectures. These findings demonstrate the effectiveness of ResNet-50 for multiclass hematological image classification and highlight the dependence of attribution faithfulness on the underlying architecture and evaluation criterion.

### Data Poisoning That Accelerates Hardware Fatigue in Data-Centric Robot Learning
- arXiv 2612.46278v1 · v1 2026-12-29 09:26 UTC · cs.AI, cs.CR, cs.RO
- Authors: Jian Kim, Sinjae Kang, JaeHyeok Doo, Kimin Lee
- Topics: Clicks & measurement, Manipulation · score 9 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.46278
- arXiv comment: 19 pages, 9 figures, 9 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Robot learning pipelines increasingly rely on large-scale demonstration data aggregated from diverse sources, where task success is often the primary criterion for data validation and filtering. However, successful demonstrations can still encode physically costly execution patterns. We show that this creates a safety blind spot, where policies can complete tasks while systematically incurring hidden physical burden. To study this failure mode, we introduce Fatigue Injection, a diagnostic data-poisoning method that injects small, structured perturbations into successful demonstrations during data collection, targeting physical execution costs rather than task behavior. We quantify the resulting burden using cumulative fatigue damage and operating energy, two hardware-aware metrics that expose physical costs hidden behind successful executions. Across simulation and real-world manipulation tasks, policies trained on poisoned data achieve success rates comparable to clean baselines while incurring substantially higher cumulative fatigue damage and energy costs, with fatigue damage exceeding 100 times that of clean policies at preserved success rates. Notably, this effect persists under partial poisoning and across diverse policy architectures, and is only partially mitigated by simple inference-time smoothing and only partially detected by generic data-inspection baselines. Together, these results show that task success alone is an insufficient quality gate for safe robot learning, motivating hardware-aware auditing of execution-level dynamics and physical burden in demonstration data to support safe real-world deployment.

### SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models
- arXiv 2612.46406v1 · v1 2026-12-29 11:16 UTC · cs.AI, cs.CL
- Authors: Zidan Zhu
- Topics: GEO/AEO, Brand/product recommendation · score 9 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.46406
- arXiv comment: 22 pages (10-page main paper + Appendices A-G), 6 figures, 25 tables. Code, frozen v0.7.0 packs, and replay-verifiable submissions (MIT License): https://github.com/UAIRI/SPOF-Bench | Live scoreboard: https://spof-bench.uairi.org | Zenodo archive: https://doi.org/10.5281/zenodo.25221039
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Enterprise risk agents face correlated outages when nominally redundant suppliers share an unobserved upstream component. Most multi-period benchmarks summarize trajectories with a single terminal score and evaluate tool-calling large language models (LLMs) separately from single-pass System-1 decision models. We present SPOF-Bench, an open deterministic underwriting benchmark over hidden two- and three-hop vendor graphs whose upstream cores degrade and whose vendors re-wire mid-horizon without disclosing the new target. Using keyed SHA-256 state forking, 14 anti-shortcut checks, and fixed-liquidation Monte Carlo Run-off valuation (0.000000 offline replay discrepancy), we evaluate 10 tool-calling LLMs, 11 System-1 decision models, and a classical budgeted Bayesian hidden Markov filter under identical probe budgets. Across 64 paired worlds (starting capital 280k simulated USD), Gemini 4 Neon, Claude Opus 5.5, and GPT-6.3-Astra achieve nearly identical Trap Selectivity (56.7-57.9 pp) while differing by 218.8k simulated USD in mean net wealth owing to underwriting posture and active exit discipline. Our budgeted Bayesian filter outperforms a rule heuristic (+75.8k simulated USD) and 9 of 11 interactive System-1 models, whereas adaptive frontier reasoning leads under three-hop vendor drift. Among single-pass models, Perplexity Decider V1.2 matches mid-tier LLM wealth (+385.7k simulated USD) at USD 0.37 total API billing (138x below top-ranked Gemini 4 Neon and 50-78x below paid mid-tier LLMs GLM-5.4 and Qwen4-Max under run-date pricing). Paired full-context evaluations and fixed expected-value belief audits further decouple action-head control errors from raw probability miscalibration.

### Intrinsic Dimension of text embeddings as a criterion for LLM model benchmarking
- arXiv 2612.46511v1 · v1 2026-12-29 12:42 UTC · cs.CL
- Authors: Alexandre Caro, Spiros Georgakopoulos, Sotiris Tasoulis, Vassilis Plagianakos
- Topics: GEO/AEO, Citation & source selection · score 9 · found via cs.CL
- Link: https://arxiv.org/abs/2612.46511
- arXiv comment: 30 pages, 9 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> The purpose of our work consists in providing a reliable new topological criterion for benchmarking LLMs' text embedding information content. We benchmark LLM text output by computing the Intrinsic Dimension (ID) of text embeddings and establish that there exists an order relation in the complexity of the output of LLMs, where we show that LLMs generating text with higher text embeddings' ID produce text that has a higher information content, the two information metrics being used are log-perplexity of a Qwen2.5-0.5B evaluator model and compression ratio of the given LLM's generated text. We show a linear relationship between the value of an LLM's text embedding PHD and the information metrics, showing that a text with higher ID contains more information. We use two ID estimation methods on text embeddings: Persistent Homology Dimension (PHD) and Maximum Likelihood Estimation (MLE) techniques. We show that PHD increases over model publication time, from 2023 to 2026, and that within the same family of models, an increasing model parameter count is associated with increasing PHD and MLE values. A reversal process of the findings of \cite{tulchinskii2023id_robust} is demonstrated: while past models have lower ID than humans, recent models have significantly higher ID. We show that the order relation between different models' ID is invariant to embedding encoder by computing ID values on three different encoders, RoBERTa-base being the main one. Lastly, we show that ID-based orderings of models generally align with the ordering established by classical SOTA benchmarks.

### Preference elicitation without a fixed method: inferring a multi-criteria method and its parameters with a prior-data fitted network
- arXiv 2612.45468v1 · v1 2026-12-28 19:20 UTC · cs.AI
- Authors: Gilles Dejaegere
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.45468
- arXiv comment: 26 pages, 5 figures, 9 tables. Online supplement as ancillary file
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Elicitation procedures in multi-criteria decision aid infer the parameters of a method from the answers of a decision maker to a few questions. The method is usually fixed before the elicitation starts, and the answers serve only to set its parameters. We propose to infer the method together with its parameters. A prior-data fitted network is a neural network trained once on simulated decision makers. It receives the answered questions and returns, in a single evaluation, a posterior probability for each of six methods and a distribution over the parameters of each of them. The simulated decision makers answer with noise, and may be indifferent or unable to compare. The next question can be chosen as the most informative about the method or about its parameters. With chosen questions, the most probable method is the true one for 56% of simulated decision makers after 10 answers and for 80% after 25. These shares are those of the posterior computed by sequential Monte Carlo, which suggests that they are limited by the information in the answers and not by the network. The set of the most probable methods that gathers 80% of the probability holds 2.8 methods after 10 answers and 1.7 after 25, and contains the true method for about nine decision makers in ten. The ranking of the elicited model agrees with that of the decision maker almost as well as when the true method is given, and better than when one method is assumed for all decision makers.

### Deleted Rare Successes: Importance-Ratio Masking and Knowledge Collapse in Agentic RL
- arXiv 2612.45716v1 · v1 2026-12-29 00:51 UTC · cs.CL
- Authors: Chuanqi Gao, Liang Li, Yelei Xiao, Sijun Liu et al.
- Topics: Query fan-out, Clicks & measurement · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.45716
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Agentic reinforcement learning (RL) trains language models in real environments (search engines, code interpreters). As real data prevent model collapse, it is often assumed immune to knowledge collapse. Yet the environment only scores answers and never demonstrates one, so low-confidence long-tail knowledge is reinforced mainly by rollouts that happen to be right: rare successes. In closed-book audits of search and code agents, training lowers accuracy on the least popular known facts by 2.3 points; deleting token gradients for stability, as mainstream frameworks do, costs another 2.0, dose-dependently. In theory, deletion by importance ratio reaches only tokens below a fixed probability threshold, on hard questions mainly rare successes; as questions share parameters, similar untrained facts drift to popular answers too. Experiments trace the harm to deleted successes, not deletion itself: sparing only the rare ones yields nearly 90% of the gain from sparing all. Our Tail-Aware Masking (TAM) caps a token's weight instead of deleting its gradient when deletion would sharpen the distribution. At comparable task scores, TAM cuts the tail-knowledge loss of full deletion by 50%--68% in four settings, always more than capping everything, and by 68% on the Qwen2.5-3B search agent versus 42% for DPPO, the best existing method.

### PatentSim: Improving Global Prior-Art Retrieval with Citation-Informed Embeddings
- arXiv 2612.46361v1 · v1 2026-12-29 10:38 UTC · cs.CL, cs.DL, cs.IR
- Authors: Sebastian Erhardt
- Topics: Citation & source selection · score 8 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.46361
- arXiv comment: 26 pages, 7 figures, 9 tables
- Full text: data/fulltext/2612.46361.txt

> PatentSim, a general-purpose 8-billion-parameter embedding model adapted with examiner X and Y citations, outperforms dedicated patent encoders on held-out prior-art retrieval and the public PaECTER index across the global archive of 74.2 million English patent families. Adaptation uses LoRA on English titles and abstracts. On a held-out benchmark of 500,000 families, compact 1,024-dimensional PatentSim vectors find a cited family within the top 22 results for 90% of queries; the strongest patent encoder needs 47. In the global archive, PatentSim places a cited family in the top 20 for 41.5% of queries, against 32.2% for the public PaECTER index and 19.9% for untuned BM25. On the independent DAPFAM benchmark, it ranks cited families higher than all external baselines, although PatEmbed-large recovers more of them within the top 500. Benchmark, code, and adapter weights are openly released.

### Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling
- arXiv 2612.46670v1 · v1 2026-12-29 14:22 UTC · cs.AI, cs.CL
- Authors: Jiayuan Zhang, Zhangcheng Wang, Kaiquan Chen, Juncheng Hu et al.
- Topics: Agents · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.46670
- arXiv comment: Paper accepted to AAAI 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes. Recent large language model (LLM)-based world models adopt autoregressive generation to forecast webpage variations, incurring heavy per-action latency that limits multi-candidate lookahead during web interaction. We observe that scoring an action often depends more on which Document Object Model (DOM) elements it will change or remove than on the exact content of the modified elements. In this paper, we reformulate web world modeling as node-level DOM mutation prediction. We decouple structure and content prediction using two heads of a single lightweight, action-conditioned graph neural network (GNN). A structural head labels each existing node as kept, modified, or deleted (which elements change), and a parallel, non-autoregressive content head predicts the updated attributes of modified nodes (what they become). Without language model fine-tuning, our GNN achieves a structural F1 of 0.843 on RLVR-World, close to the 0.847 achieved by a generative expert fine-tuned with reinforcement learning. On the same inputs, median latency per action is 16.1 ms for our GNN to locate changes and 2.92 s for the expert to generate edits, a roughly 180-fold difference. In a matched ablation with the same GNN backbone, separating change localization from attribute prediction raises mean full F1 from 0.591 to 0.612. These results show that separating change localization from content prediction enables web agents to efficiently compare multiple candidate actions. We release our code at https://github.com/theignorantt/WebGNN.

### A Comparative Study of Recommendation Algorithms for E-commerce Under Data Sparsity
- arXiv 2612.46741v1 · v1 2026-12-29 14:56 UTC · cs.AI, cs.IR
- Authors: Phuong-Giang Vu, Hieu T. Nguyen, Phuong Le-Hong
- Topics: Brand/product recommendation · score 8 · found via cs.AI, cs.IR
- Link: https://arxiv.org/abs/2612.46741
- Full text: data/fulltext/2612.46741.txt

> Data sparsity is a major challenge for e-commerce recommender systems, particularly for users with short interaction histories and for long-tail items. Its effects on different algorithm families in implicit-feedback Top-$K$ ranking are not fully understood. We benchmark seven methods, namely the Vector Space Model (VSM), item-based $k$-nearest neighbors (ItemKNN), Bayesian Personalized Ranking matrix factorization (BPR-MF), Neural Matrix Factorization (NeuMF), Light Graph Convolution Network (LightGCN), Self-Attentive Sequential Recommendation (SASRec), and a Two-Tower model, against Random and Most Popular (MostPop) baselines on the Amazon Reviews'23 and H\&M Personalized Fashion Recommendations datasets. Controlled sparsification varies the average number of interactions per user (AIU) in the training data while the users, items, and test set stay fixed. We evaluate Recall and normalized discounted cumulative gain (nDCG) overall and by user activity, item popularity, and interaction imbalance. Most methods improve as data become denser, but by very different amounts. NeuMF, MostPop, and VSM perform relatively well on very sparse data yet improve slowly. At AIU 9 and above, SASRec and LightGCN are the most accurate; SASRec leads on dense data and remains above average on sparse data. NeuMF and SASRec do well for users with very short histories, whereas VSM and ItemKNN are more effective for long-tail items. Imbalanced item interactions can lower performance on less popular items. No algorithm is best in all conditions, so model selection should consider sparsity and the recommendation objective.

### EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots
- arXiv 2612.47105v1 · v1 2026-12-29 18:18 UTC · cs.AI, cs.CL, cs.LG
- Authors: Xiangru Jian, Zhiang Wu, Lingwei Gu, Wei Pang et al.
- Topics: Agents · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.47105
- arXiv comment: 18 pages, 2 figures, 16 tables
- Full text: data/fulltext/2612.47105.txt

> Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update. Existing CUAs generate repetitive outputs during decoding and rely on fixed post-action delays, making them inefficient and leaving the GPU underutilized. To address these bottlenecks, we introduce EchoCUA, a lossless acceleration system that reuses earlier responses to accelerate decoding and repurposes post-action waits for speculative early inference. During decoding, EchoCUA merges candidate continuations retrieved from earlier responses with those from a lightweight draft model into a speculation tree verified in a single forward pass. After each action, EchoCUA uses adaptive visual stabilization to release screenshots promptly while concurrently prefilling shared context and launching speculative inference on candidate screenshots. Experiments on OSWorld and MobileWorld show that EchoCUA achieves a 1.55x-3.09x decoding speedup and reduces end-to-end task time by 39.7-53.8% over the autoregressive baseline while preserving task success rate.

### For Whom the Skill Tolls: Disability and the Unaided Baseline in Artificial Intelligence Deskilling Research
- arXiv 2612.45664v1 · v1 2026-12-28 23:26 UTC · cs.AI, cs.CY
- Authors: Travis Gilly
- Topics: Citation & source selection, Clicks & measurement · score 7 · found via cs.AI, cs.CY
- Link: https://arxiv.org/abs/2612.45664
- arXiv comment: 28 pages, 2 tables
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Experiments on artificial intelligence (AI) and skill loss often give people an AI system, take it away, and test what they can do alone. This paper asks for whom that unaided baseline does not ring true. An audit of 24 such studies, including all 15 in a recent comparison of AI and learning experiments (5,546 participants), finds that 17 recorded the gender of their participants, 18 recorded age, and one recorded disability. That study reported three disabled participants. The paper builds its argument on the audit. One unaided score cannot describe a person with a high ceiling and holes in the floor, the uneven profile common in neurodevelopmental disability, because the test finds the hole that the tool was adopted to cover. The findings have also been applied beyond the people who were studied. Results from studies that never mention disabled people are cited as cautions about students with learning disabilities, and their vocabulary has reached school systems that are restricting AI, much as the 2016 federal opioid guideline was applied to patients it was never written for. Schools have their own precedent: for generations, deaf children were kept from signing so that they would learn to speak. The harm is real, and disabled people have the most to gain from AI and the most to lose. A federal appeals court saw both in one dyslexic student: accommodations helped him learn mathematics, while in reading his software did the work for him, and he graduated unable to read. The paper therefore proposes a line between harm and access that never asks who is disabled. It asks whether anyone needs this person to do the task without the tool and, where the person is trying to learn it, whether the frustration the tool removed was productive or destructive.

### Beyond Attack Success Rates: Understanding and Evaluating Cross-Agent Attacks with MASRange
- arXiv 2612.45723v1 · v1 2026-12-29 00:58 UTC · cs.AI, cs.CR, cs.MA
- Authors: Nahom Birhan, Nanzi Yang, Daniel Takabi
- Topics: Citation & source selection, Manipulation · score 7 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.45723
- arXiv comment: 9 pages. Accepted at the AAAI-27 Workshop on LLM Agents Under Threat in Cyberspace
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Unlike single-agent systems, multi-agent systems (MAS) built on large language models coordinate tasks across agents with different roles and permissions. This collaboration allows attacks to reach agents with broader permissions through messages or shared state, and individually permitted actions to combine into harm. Existing evaluations leave gaps in connecting attack propagation to verified consequences. Single-agent benchmarks assess attacks on individual agents; attribution from multi-agent traces does not itself establish service effects, and traditional cyber ranges primarily evaluate infrastructure security. Scaling evaluation also creates a tension between efficient environment reuse and containment of residual state. We present MASRange, a live cyber range that recreates declared agent dependencies in fresh trial environments, links interactions through call trees, and verifies outcomes against security properties using service records. We evaluate four attacks across GPT-4.1 and Gemini 3.1 Pro. In memory poisoning, clerk agents that never saw the original email scheduled payments to an account not on file in 23 of 24 memory-poisoning trials, revealing downstream actions absent from the target agent's breach rate. Trace-based scoring and service verdicts disagreed in 1 of 148 trials, exposing a leak the service rule missed after a relaying agent truncated the tracked identifier. These findings show why MAS evaluation must follow effects across agents and validate the rules used to recognize harm.

### Domain-Specific Attacks are Necessary for Measuring Agent Robustness
- arXiv 2612.45896v1 · v1 2026-12-29 04:14 UTC · cs.AI, cs.CL, cs.CR
- Authors: Eman Maali, Matthew Wicker
- Topics: Brand/product recommendation, Manipulation · score 7 · found via cs.AI, cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.45896
- arXiv comment: 31 pages
- Full text: data/fulltext/2612.45896.txt

> Agent capabilities are benchmarked across diverse tasks and harnesses for a holistic evaluation, yet agent robustness is still largely evaluated using general-purpose harmful-query benchmarks. Further, adversarial attacks are developed and optimized against these general-purpose benchmarks, leading to a scenario in which both attacks and evaluations can miss the threat surfaces exposed by domain-specific deployments. We introduce CaveatBench, a novel agentic-commerce benchmark in which LLM shopping agents rank competing product listings and make purchases, mirroring real-world deployments while enabling fine-grained control over the adversarial threat model. Further, we propose a domain-informed evaluation that, instead of optimizing new attacks, applies strategies attackers already use in the domain: identifying the signals an agent treats as evidence of legitimacy and copying them across coordinated identities. Our systematic experiments show that even the strongest general-purpose attack changes shopping agents' product rankings in only 31.7% of targeted queries while domain-specific strategies change them in 72.5%. Moreover, general-purpose attacks rate Gemma-3-12B as more robust than Qwen2.5-1.5B (10.1% vs 55.2%), but a ring of coordinated storefronts that copies a competitor's listing reverses the order (72.5% vs 60.2%). Our findings suggest that, with platform help, an attacker could make the agent buy from a fraudulent ring in 81.5% of runs and cut purchases from the honest seller from 93.2% to 16.8%. We conclude with a forward-looking discussion mapping out how our domain-specific evaluation could be generalized beyond commerce.

### GRAM: Geometric Relational Action Model for Robotic Manipulation
- arXiv 2612.40603 · v1 2026-12-24 00:00 UTC · 
- Authors: Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.40603
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided. To address this limitation, we propose a Geometric Relational Action Model (GRAM), a unified model that integrates geometric perception, relational modeling, and action proposal generation. Building on geometric features, GRAM explicitly decouples the modeling of task-relevant geometry for interacting entities and constructs relations between them. These relational representations are then decoded into action proposals to guide action generation. This design effectively mitigates shortcut learning, enabling the policy to adaptively exploit both visual world modeling and geometric reasoning. We further introduce RoboCasa-Geom to systematically evaluate spatial generalization, including interpolation and extrapolation as well as combinatorial and relational generalization, with controlled variations in lateral position, depth, and height. GRAM achieves leading performance on the RoboCasa GR1 Tabletop benchmark, its out-of-distribution variants, and RoboCasa-Geom. Experiments on a real-world IRON humanoid robot further demonstrate its effectiveness in spatial reasoning.

### Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation
- arXiv 2612.45387 · v1 2026-12-28 00:00 UTC · 
- Authors: Yu-Yang Sheng, Chang-Hsun Wu, Kuei-Chun Wang, Hung-Kai Chung et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.45387
- Full text: data/fulltext/2612.45387.txt

> Multi-robot manipulation requires robots to coordinate their actions while reliably performing their individual operations. Existing approaches often face a trade-off between decentralized policies that preserve per-robot controllers but lack global coordination context, and centralized policies that model team interactions but tightly couple coordination with joint action generation. In this paper, we introduce a multi-robot manipulation framework built on the principle of Look Ahead Together, Act Locally. Our method separates coordination from control through a shared predictive Brain and individual Action Experts. Given all robots' observations and a language instruction, the Brain learns a shared prediction of the collaborative future through alignment with future multi-view 3D features, and derives corresponding guidance for each Action Expert. The frozen Brain then guides independently adapted single-robot policies, enabling coordinated action while preserving their modularity. Experiments on RoboFactory and bimanual tasks in RoboTwin 2.0 demonstrate 86.8% and 73.5% average success rates, respectively, consistently outperforming decentralized and centralized baselines while preserving a modular interface that enables individual experts to be replaced without retraining the Brain or other controllers.

### Gamma-Zero (γ_0): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation
- arXiv 2612.44265 · v1 2026-12-28 00:00 UTC · 
- Authors: Jiakun Zheng, Zehao Yu, Feng Jian, Jiyuan Shi et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.44265
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects. Learning such coordination across diverse tasks and environments remains challenging, particularly given the cost of collecting large-scale whole-body demonstrations. In this report, we present γ_0, a coarse-to-fine world-action model for humanoid whole-body loco-manipulation. Our approach builds on the observation that the same hand-object interaction can be realized through different whole-body motions. This flexibility allows us to learn interaction priors from large-scale egocentric human demonstrations and use them to guide whole-body motion generation. γ_0 operates at three levels of abstraction. System 2 jointly predicts future egocentric video and interaction trajectories to indicate the high-level intent. Then System 1 generates the coordinated whole-body motion for humanoid robots that realize the anticipated interactions. The resulting motions are translated to low-level motor commands by System 0 via a high-frequency whole-body humanoid controller. Within a single denoising process, interaction-mediated asymmetric attention gives System 1 access to visual context only through the evolving interaction states of System 2. We train γ_0 on over 11,000 hours of egocentric manipulation demonstrations with varying levels of motion annotation. Extensive evaluations on LocoManiLab and HumanoidArena demonstrate the competitive performance of γ_0 across diverse humanoid loco-manipulation tasks, particularly those requiring sustained coordination between locomotion and object manipulation. In real-world experiments on the physical robot, γ_0 outperforms all evaluated baselines, demonstrating its ability to coordinate whole-body movements across successive interactions in everyday environments.

### Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models
- arXiv 2612.45380v1 · v1 2026-12-28 18:58 UTC · cs.CL
- Authors: Kinga Tshering, Sumon Das, Shahriyar Zaman Ridoy, Md. Samiul Alim et al.
- Topics: Clicks & measurement · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.45380
- arXiv comment: Preprint. Under review
- Full text: data/fulltext/2612.45380.txt

> Fine-tuning can raise a benchmark score while lowering answer accuracy: on GSM8K, supervised fine-tuning (SFT) of Gemma 2 2B raises joint success, the share of responses that the evaluator both accepts and marks correct, by 9.11 percentage points, yet lowers extracted-answer accuracy by 10.89 points on the same questions. We introduce the Paired Acceptance-Correctness Audit (PACA), which pairs responses before and after SFT and tracks acceptance and correctness separately. Auditing 15 checkpoints (270M-8B) on three English benchmarks with 300 questions, and five of them on 600 further questions, we find that most of the measured gain is acceptance, which rises by 38.37 points against 7.84 for accuracy. Because part of the newly accepted output is wrong, accepted errors rise by 23.17 points. Net gains also hide previously correct answers that become incorrect, and the choice of metric can change the verdict on SFT. When five checkpoints are rerun with longer generation limits on two benchmarks, the rise in accepted errors is stable, but the pooled accuracy change turns from positive to negative; training on permuted labels leaves the acceptance gain intact but not the accuracy gain. We recommend reporting acceptance, correctness, and paired transitions together.

### Why Memorize When You Can Mutate? A Stateless Defense Against Query-Based Black-Box Adversarial Attacks via Learned Model Diversity
- arXiv 2612.45480v1 · v1 2026-12-28 19:31 UTC · cs.CR, cs.CV, cs.LG
- Authors: Guoming Wu, Lannan Luo, Qiang Zeng
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.45480
- arXiv comment: 37 pages, 5 figures, 21 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Stateful defenses detect query-based black-box attacks by looking for patterns in past requests. Yet an adversarial example transferred from another model can fool a classifier on the first request. We present DISSENT, a stateless defense that uses model mutation to limit adversarial transferability. Simply switching models offers little protection if the same perturbations fool them all. We therefore learn a distribution of diverse model variants that share fewer vulnerabilities, using Bayesian low-rank adaptation (LoRA) of a frozen backbone. The variants are trained to agree on clean inputs, and each learns to predict the correct label on adversarial examples crafted against the others. Each query is answered by one independently sampled variant in a single forward pass, without voting or aggregation. Even an adaptive attacker who averages repeated responses using Expectation over Transformation (EOT) faces a transfer problem: an example that fools the mean may still fail on the variant that answers the next query. We analyze this setting in a linear model, deriving the probability that an example optimized against the exact mean margin fools a freshly sampled variant. We evaluate DISSENT against standard query attacks on CIFAR-10 and ImageNet, and against EOT and transfer attacks on CIFAR-10. With ResNet-50 on CIFAR-10, averaging 30 responses per point instead of one reduces conditional robust accuracy under Square Attack only from 62.8% to 59.5%. In the same setting, the strongest randomized baseline, Adv-BNN, retains 23.1%. On CIFAR-10, DISSENT also achieves the highest robust accuracy among the compared defenses on examples transferred from surrogate models.

### CanaryIPI: Turning Model Susceptibility into a Defense against Visual Indirect Prompt Injection
- arXiv 2612.46006v1 · v1 2026-12-29 06:06 UTC · cs.CR, cs.CV
- Authors: Weikai Lu, Ziqian Zeng, Jiatai Zhou, Huiping Zhuang et al.
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.46006
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Applications built on Vision-Language Models (VLMs) often rely on untrusted external images to support user tasks, making them vulnerable to visual indirect prompt injection (IPI), in which malicious instructions embedded in images may hijack model behavior. However, existing defenses struggle to cope with increasingly visually concealed attacks or incur substantial inference cost. To address these challenges, we propose CanaryIPI, which employs a lightweight, attack-susceptible auxiliary VLM as an early-warning guard before the protected model. Specifically, CanaryIPI jointly optimizes the auxiliary model via susceptible response learning to exhibit high susceptibility to IPI, and behavioral state regularization to enforce separability between injection-following and injection-ignoring behaviors in activation space. Based on these representations, a lightweight linear probe detects hijacking behavior at low cost, while a spatial head, trained through causal-intervention-based spatial evidence distillation, identifies the key image regions responsible for triggering hijacking behavior. This design avoids directly recognizing visually concealed instructions while keeping defense cost low. Extensive experiments demonstrate that CanaryIPI achieves a more favorable trade-off between defense effectiveness and task utility compared with existing methods.

### Delete-to-Deceive: Weaponizing Prompt Injection Sanitizers in LLM Agents
- arXiv 2612.46389v1 · v1 2026-12-29 11:05 UTC · cs.AI, cs.CL, cs.CR
- Authors: Weixian Deng, Zhiwei Xu, Xiaolin Peng, Tian Qiu et al.
- Topics: Manipulation · score 6 · found via cs.AI, cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.46389
- arXiv comment: 21 pages, 4 figures, 29 tables. Code available at https://github.com/Noraex/Delete-to-Deceive
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Detect-then-remove defenses protect language model agents from indirect prompt injection by stripping suspicious spans from untrusted tool outputs. These spans can also contain facts essential to the task. We show how this overlap turns sanitization into an attacker-controlled deletion primitive. An adaptive attacker places a mild trigger near a value they cannot modify directly. When the sanitizer removes both, the agent may adopt a passive substitute (integrity compromise) or abort the task (availability failure). We formalize this threat as removal hijacking and develop D2D, an automated, gradient-free pipeline. D2D identifies task-critical values, matches trigger templates to each sanitizer's localization mechanism, and selects triggers offline without querying the target agent. It also calibrates passive substitutes to avoid influencing decisions while the true value remains visible. We compare agent behavior on identical attacked inputs with and without sanitization across five agents, seven defenses, and four AgentDojo suites. In at least half of the 140 settings, enabling the defense increases either the incorrect-action rate or the task noncompletion rate by at least 72 percentage points. The attack persists under zero-edit public HTML parsers, non-adjacent comment threads, single trailing reviews, and blind universal triggers. To explain which failure occurs, we propose a dual-axis hypothesis that emphasizes substitute survival and write risk over deletion granularity. Stricter detection can make removal hijacking more effective. Tightening one detector's threshold reduces conventional injection success to 0% on travel tasks but raises removal hijacking success to 100% on directory tasks. Defenses should track data provenance to preserve task-critical facts during sanitization.

### When Do LLM Agents Reproduce Human Social Structure? An Identifiability Audit of Generative Social Simulators
- arXiv 2612.46719v1 · v1 2026-12-29 14:43 UTC · cs.SI, cs.MA
- Authors: Kyosuke Takami, Masahiko Haruno
- Topics: Clicks & measurement · score 6 · found via cs.SI
- Link: https://arxiv.org/abs/2612.46719
- arXiv comment: 31 pages, 7 figures, 13 tables
- Full text: data/fulltext/2612.46719.txt

> Social simulators based on large language models (LLMs) are often evaluated by their ability to reproduce real social structures. However, realistic-looking structure does not necessarily imply realistic agent behavior: it may arise from simulator architecture or superficial prompt features. We introduce the Simulator Identifiability Audit, a framework for testing whether emergent social structure is attributable to an LLM agent policy. The audit compares each simulator with an architecture-matched random twin that replaces LLM choices by chance while holding the rest of the simulator fixed, evaluates both at matched edge counts, and permutes labels to separate effects of simulated individuals from effects of their representations. Across six architectures, real and synthetic social networks, three commercial LLM providers, and an open-weight model, we find three patterns. First, a minimal persona-agent architecture distilled from recurring design choices in published simulators is structurally silent: at matched edge counts, no evaluated component's fit error differs detectably from its random twin's (four of six mean errors are twin-equivalent within declared margins; degree and clustering are undetermined). Second, exposing peer traits makes the policy detectable, improving clustering through convergent selection of the same trait-attractive peers rather than homophily, while degrading degree structure. Third, apparent successes can be artifacts: memory-driven community formation disappears at matched edge counts, while names and list positions systematically bias partner selection, with female-associated names selected up to 8.7 times as often as male-associated names in a synthetic-name probe with 30-candidate lists. We release ClassNetBench, a benchmark for separating agent effects from simulator and presentation effects in generative social simulation.

### RoboX: Scaffolding End-to-End Training for Robot Manipulation Agents
- arXiv 2612.46910v1 · v1 2026-12-29 16:38 UTC · cs.AI, cs.RO
- Authors: Zixing Lei, Pei Lin, Haoyang Li, Anzhe Chen et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.46910
- arXiv comment: 15 pages, 5 figures, 7 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Frontier vision-language models (VLMs) such as GPT-6-Astra can now select visual targets and generate end-effector poses from fresh observations. A key question is how to organize physical interaction so this capability executes reliably and improves via end-to-end reinforcement learning (RL). Policy-code scaffolds such as CaP-X delegate grounding and control to specialist models and motion primitives, leaving key decisions outside the VLM and end-to-end learning. Digital scaffolds such as Codex and Claude Code keep these decisions in the model, but coding-oriented execution causes failures and long trajectories that hinder RL. We introduce RoboX, a robot manipulation scaffold designed for end-to-end RL, keeping perception-to-action decisions within a single trainable VLM. RoboX combines closed-loop planning, batched geometric tools, and feedback-driven skills to improve RL cold starts and rollout efficiency, with handoff-aligned segments supporting long-trajectory training. Compared with Codex, RoboX raises GPT-6-Astra's zero-shot success from 75.8% to 90.0% across four simulators and from 60.0% to 88.0% on a real robot. RoboX further improves the effectiveness of end-to-end RL, yielding success-rate gains of 21.6 percentage points (pp) on in-distribution tasks and 7.4 pp on unseen-category tasks, compared with 8.5 pp and 2.9 pp under Claude Code, respectively.

### TitleBridge: Recovering Missing Documents for Two-Hop Retrieval with Title Mentions
- arXiv 2612.45681v1 · v1 2026-12-28 23:53 UTC · cs.IR, cs.AI
- Authors: Xiao Yue
- Topics: Query fan-out · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.45681
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> A retrieved passage often names a second document that never appears in the question. In collections with canonical page titles, exact title mentions can recover that missing evidence without extra training, generative models, named entity recognizers, or graph propagation. TitleBridge scans the top three results of a hybrid retriever for complete page titles, reranks candidates using bidirectional mentions, and reserves up to two of the ten output slots for linked pages. Across 2,363 multi-document MuSiQue questions, TitleBridge improves complete document retrieval at ten over an in-pool title reranker by 5.80 percentage points (95% group bootstrap interval [3.86, 8.07]), while complete supporting-paragraph coverage rises from 17.22% to 23.15%. Gains concentrate on the 1,199 two-hop questions, where full document coverage rises from 39.95% for the hybrid retriever to 53.21%, with little effect at three or four hops. On 492 held-out HotpotQA questions, complete document retrieval improves from 86.38% for the in-pool reranker to 92.68%. At ten results on MuSiQue, overall document coverage is comparable to lexical query expansion and a title-anchored graph walk; TitleBridge takes 2.63 ms of median post-processing versus 134.14 ms for the walk, while the walk retrieves more complete two-hop sets when only five results are returned.

### LIMUNE: Likelihood-Integrated Multi-Scale Neighbour Embedding for Local and Global Structure
- arXiv 2612.45805v1 · v1 2026-12-29 02:42 UTC · cs.LG, cs.IR, stat.ME, stat.ML
- Authors: Omid Shams Solari
- Topics: GEO/AEO · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.45805
- arXiv comment: 57 pages, 15 figures, 8 tables. Open-source Python/PyTorch/Triton package (v1.2.0): https://github.com/osolari/LIMUNE ; documentation & interactive benchmarks: https://osolari.github.io/LIMUNE/ ; Zenodo archive: https://doi.org/10.5281/zenodo.25730245
- Full text: data/fulltext/2612.45805.txt

> Two-dimensional embeddings of high-dimensional data traditionally prioritise either local neighbourhood preservation (t-SNE, UMAP) or macro-scale metric fidelity (MDS, Isomap). Recent hybrid methods (DREAMS, AnchorMap, MERIDIAN) combine a t-SNE core with global regularisers or multi-phase schedules, leaving the local-versus-global trade-off implicit rather than governed by one stationary objective. We introduce LIMUNE, which minimises a unified objective coupling two per-pair log-likelihoods via one scalar $λ$: (i) the Kullback-Leibler divergence from an adaptive multi-scale neighbour distribution to a Student-$t$ embedding kernel, eliminating single-perplexity tuning, and (ii) a monotone rank-copula distance loss over a symmetric $K_{\mathrm{glob}}$-regular random pair graph (with profile-Gaussian and log-normal special cases), eliminating the $N/L$ degree imbalance and radial hub drift of bipartite landmark graphs in $O(N)$ time. Target distances (ambient, geodesic, diffusion) are selected via an intrinsic Gauss-developability screen or held-out local fit. We derive the exact gradient, scale-identifiability direction and curvature, pair a parameter-free $C^1$ repulsion homotopy with a Jacobi preconditioner, and provide damped-Newton conditional MAP placement with split-conformal and Mondrian novelty $p$-values. Across 16 methods (five seeds) on 71 development and 32 disjoint held-out datasets, LIMUNE ranks first on all-scale $R_{\mathrm{NX}}$ AUC on both suites and on all-pairs global Spearman across all 103 sets, controls novelty FDR at $\le 0.049$ at nominal $q=0.10$ across 6/6 atlases (vs. 0.11-0.56 for uncalibrated heuristics), cuts out-of-sample refit drift by 19.4%, and scales to $10^7$ points on one 24 GB GPU via fused Triton CUDA kernels. Code and archive: https://github.com/osolari/LIMUNE and https://doi.org/10.5281/zenodo.25730245.

### ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation
- arXiv 2612.45895v1 · v1 2026-12-29 04:12 UTC · cs.AI, cs.IR, cs.LG
- Authors: Xiangyu Wen, Xuchen Li, Ronald Hagan, Ning Wang et al.
- Topics: Citation & source selection · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.45895
- arXiv comment: Accepted at the 20th ACM International Conference on Web Search and Data Mining (WSDM 2027), Demonstrations Track. 4 pages, 4 figures
- Full text: data/fulltext/2612.45895.txt

> Healthcare claims fraud detection seeks to identify suspicious billing and prevent fraudulent payments. Graph-based methods capture relationships among healthcare entities, but anomaly scores alone do not provide interactive explanations, integrate billing statistics, time series, and policy text, or reveal recurring fraud patterns. We present ClaimPilot, an agentic system for auditable investigation of anomalous Medicare claims. The system builds a heterogeneous claims graph from public synthetic Medicare records and applies AHEAD and GAD-NR to identify anomalous entities. A large language model (LLM) agent coordinates four local explanation tools: detector attribution, statistical analysis, temporal analysis, and policy pattern mapping. Global concept rules summarize recurring detector behavior, while cross-view analysis checks whether complementary evidence supports a finding or suggests a legitimate explanation. Through natural-language conversations, domain experts can inspect supporting records and visualizations, test alternative explanations, and refine the investigation across multiple rounds. ClaimPilot assembles the findings into evidence-linked reports that help experts interpret anomalies and select claims for further review.

### The Surface-Similarity Bias in Mind and Machine: A Two-Stage Test of Analogical Retrieval in Criminal Intelligence Reports
- arXiv 2612.46721v1 · v1 2026-12-29 14:44 UTC · cs.IR, cs.AI, cs.CL
- Authors: Fabiano C. Rocha
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.46721
- arXiv comment: 16 pages, 5 figures, 3 tables. Ancillary files: one full sample report set and the crime taxonomy
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Vast intelligence archives make analogical recall a hard problem for both humans and machines. Humans tend to retrieve cases by superficial features instead of relational structures like modus operandi (MO). This paper presents a two-stage pipeline, modeled on MAC/FAC, over a synthetic criminal intelligence corpus, and tests whether machines perpetuate that human bias and whether LLMs can recover structural matches. Embedding search retrieves 20 candidates, and a local LLM re-ranks them by shared MO steps. Each of 10 target reports has planted surface and structural matches, so ranks are checked against known answers. At stage 1, surface matches outranked structural ones in all 10 targets, and 2 structural matches never reached the LLM. Stage 2 placed 7 of the remaining 8 in the top 7 shown to the analyst; embedding search alone would have placed only 3 of 10 there. An analogy lost at retrieval cannot be rescued later; therefore, tools that retrieve cases by embedding search, including retrieval-augmented generation (RAG) systems, should not rely solely on this technique.

## Other new cs.IR papers, title only (11)
- Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models — https://arxiv.org/abs/2612.45303
- Presentation Moves the Judge, and Obscurity Is Not Novelty: Preregistered Tests of Language-Model Novelty Judges — https://arxiv.org/abs/2612.45628
- A Second Look at System One: What Reranking Benchmarks Miss — https://arxiv.org/abs/2612.45640
- Learning spatiotemporal preferences from online travelogues for tourist itinerary planning — https://arxiv.org/abs/2612.45916
- The Closed-World Fallacy in User Simulation: What Chat-Only Evaluation Misses — https://arxiv.org/abs/2612.45938
- After Cold Start: Why Post-Cutoff Items Still Miss the Candidate List — https://arxiv.org/abs/2612.45997
- TFM-Rank: Efficient In-Context Learning to Rank with Tabular Foundation Models — https://arxiv.org/abs/2612.46070
- ColdCast: Building and Operating a Generative Audience Index for Cold-Start Commerce Videos — https://arxiv.org/abs/2612.46318
- PECO ontology for food safety domain applied in systems automating systematic literature reviews — https://arxiv.org/abs/2612.46613
- CompanySim: Beyond Industry Taxonomies with Open Embeddings for Comparable-Company Retrieval — https://arxiv.org/abs/2612.46667
- Evaluation Targets, Source Composition, and Candidate Limits in FEVER Retrieval — https://arxiv.org/abs/2612.46836

## Already listed on an earlier day, still inside the look-back window (59)
- What Stays the Same in Generative Search? A 103-Day Study of Answer Content, Entity Rankings, and Cited Sources — https://arxiv.org/abs/2612.42011 (score 18)
- Don't Summarize, Tether: Breaking Epistemic Decoupling in Long-Horizon Search Agent — https://arxiv.org/abs/2612.44278 (score 18)
- The Company You Keep: Modeling Product Context for Search Advertising Image Generation — https://arxiv.org/abs/2612.44931 (score 15)
- Decision Models in Web Crawling: A Case Study on Low-Resource Languages — https://arxiv.org/abs/2612.43458 (score 13)
- Zero-Click News: How Evolving Search Interfaces Shape News Seeking — https://arxiv.org/abs/2612.44610 (score 11)
- When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation — https://arxiv.org/abs/2612.44930 (score 11)
- Dr. Scout: Teaching Self-Evolving Search Agents Where to Search Next — https://arxiv.org/abs/2612.42089 (score 10)
- What Makes Robot Motion Hesitant? Producing and Perceiving Hesitancy in Robotic Manipulators — https://arxiv.org/abs/2612.43010 (score 10)
- Will This Answer Survive More Search? Forecasting Evidence Fragility in Generative Search — https://arxiv.org/abs/2612.44877 (score 10)
- Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning — https://arxiv.org/abs/2612.37570 (score 9)
- Real-Time Computer Use Agents with Asymmetric Self-Play — https://arxiv.org/abs/2612.41976 (score 8)
- Preference Elicitation through Natural Language Interaction over Multi-Objective Combinatorial Optimization — https://arxiv.org/abs/2612.42078 (score 8)
- History-Dependent Event Attribution in Chinese Family Health Handoffs: A Paired Evaluation of Relational Lookup and Structured Indexing — https://arxiv.org/abs/2612.42193 (score 8)
- VERDICT: Verification-based Diagnosis via Causal Topology for Multi-Agent Failure Attribution — https://arxiv.org/abs/2612.43098 (score 8)
- Same Website, Different Implementations: Rethinking Robustness of Web Agents — https://arxiv.org/abs/2612.43324 (score 8)
- Responsible Consumption as an Information and Communication Problem for Search Engines — https://arxiv.org/abs/2612.43558 (score 8)
- TickCUA: A Real-Time Computer-Use Agent with 0.2M Parameters — https://arxiv.org/abs/2612.44286 (score 8)
- 'Deshi Ad Studio': A Participatory AI Tool for Culturally Grounded Advertisement Making — https://arxiv.org/abs/2612.44419 (score 8)
- Language as an Attack Surface: Defending Multilingual RAG Against Language-Allocation Poisoning — https://arxiv.org/abs/2612.44789 (score 8)
- Do Adversarially Robust Models Produce Better Explanations? An Empirical Study of Spatial Grounding and Explanation Stability — https://arxiv.org/abs/2612.42755 (score 7)
- The Shape of Robustness: Understanding and Mitigating Corpus Poisoning Through Embedding Geometry — https://arxiv.org/abs/2612.42831 (score 7)
- Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models — https://arxiv.org/abs/2612.45073 (score 7)
- ImiAgent: Geometry-Grounded Agentic Imitation for Robotic Manipulation — https://arxiv.org/abs/2612.41945 (score 6)
- A Leakage-Aware Benchmark for Native-Script Urdu SMS Spam Detection: Corpus, Evaluation Protocol and From-Scratch Neural Baselines — https://arxiv.org/abs/2612.42015 (score 6)
- DexHarness: Harness Learning for Dexterous Manipulation — https://arxiv.org/abs/2612.42300 (score 6)
- Agentic AI for Wireless Communications Research: Current State, Domain Challenges, and Future Horizons — https://arxiv.org/abs/2612.42315 (score 6)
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
- Who Gets Seen? Creator Visibility from Ranking to Generation — https://arxiv.org/abs/2612.42157 (score 5)
- SAGE-I: Salience-Aware, Geometry-Free Compression of Multi-Vector Document Indexes — https://arxiv.org/abs/2612.42790 (score 5)
- Auditing RAG and Agent-Memory Evaluations with Measured Error Rates — https://arxiv.org/abs/2612.43880 (score 5)
- Weaving the Web at Scale: A Data Probing Study on Document Relations for Long-Context and Beyond — https://arxiv.org/abs/2612.44256 (score 5)
- FlowBD-R1: Ontology-guided evidence retrieval for redox flow-battery research — https://arxiv.org/abs/2612.42468 (score 1)
- Small Vectors, Lost Meaning: Why Embedding Compression Reverses Fine-Grained Decisions that Benchmarks Miss — https://arxiv.org/abs/2612.43014 (score 1)
- Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention — https://arxiv.org/abs/2612.44477 (score 1)
