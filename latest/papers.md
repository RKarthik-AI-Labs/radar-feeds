# Paper candidates — 2026-12-18 (IST)

Generated 2026-12-18 06:41 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 32 new topic matches · 16 other new cs.IR · 108 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (32), highest score first

### Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis
- arXiv 2612.28290v1 · v1 2026-12-17 09:52 UTC · cs.AI, cs.LG
- Authors: Siqi Miao, Xuehan Xiong, Youbao Tang, Bo Wu et al.
- Topics: Query fan-out, Agents · score 14 · found via cs.AI
- Link: https://arxiv.org/abs/2612.28290
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Search lets agents investigate questions beyond their training data by combining evidence across pages. Post-training can teach agents to retain findings over long searches, judge when the evidence supports an answer, and choose tools and queries to fill gaps. Developing these skills, however, requires repeated, potentially costly searches and questions that remain challenging as the agent improves. We therefore train Cirrus-Search-35B from Qwen3.5-35B-A3B, using its own searches to refine the questions it trains on next. To reduce costs, we build a local environment that approximates live web search over 645 million documents so the agent can generalize to live search. During question synthesis, evidence graphs from hyperlinked Wikipedia articles supply clues, and local searches gauge question difficulty. We propose two synthesis loops for different training stages. A high-throughput loop screens drafts in batches, while a verification-guided loop checks each clue against its source. We use easier questions from the first loop for a cold start with SFT, then use asynchronous RL on harder questions. During RL, our outcome-gated reward credits only correct answers, based on how fully the final report covers graph-derived claims and how well context compression preserves those supported by evidence gathered so far. On our internal evaluation set, the first RL round raises accuracy from 46.8% after SFT to 69.6%. After the updated policy guides further synthesis, a second RL round brings it to 73.1%. Cirrus-Search-35B achieves 95.5% on fixed-corpus BrowseComp-Plus. With live search, it scores 85.6% on BrowseComp, 55.4% on text-only HLE with tools, and 88.0% on DeepSearchQA, placing it among the leading search agents with at most 35B parameters. Its multi-agent configuration, Cirrus-Search-35B-M, raises these scores to 89.1%, 59.4%, and 90.9%, respectively, rivaling many frontier models.

### daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently
- arXiv 2612.29038v1 · v1 2026-12-17 16:12 UTC · cs.CL
- Authors: Yikun Wang, Zhen Huang, Xuefeng Li, Chenglin Li et al.
- Topics: Query fan-out, Agents · score 14 · found via cs.CL
- Link: https://arxiv.org/abs/2612.29038
- arXiv comment: 33 pages, 18 figures
- Full text: data/fulltext/2612.29038.txt

> Deep research agents are increasingly important for solving complex, information-intensive tasks that require sustained search and evidence integration, and training on synthetic trajectories has enabled open-source agents to achieve performance competitive with proprietary systems. We ask: Can a small set of high-quality trajectories elicit strong deep research capabilities data efficiently through supervised fine-tuning alone? We introduce daVinci-Searcher, which combines scalable task synthesis with trajectory selection. Our Wikidata-based pipeline constructs challenging, verifiable multi-entity questions, using obfuscated entities and cross-entity constraints to control difficulty and encourage sustained search. We further identify looping reasoning in teacher trajectories, where excessively long assistant turns revisit the same hypotheses without progress. Supported by external judge evaluations, our loop-aware trajectory filtering uses maximum per-turn reasoning length as a proxy for looping and improves performance without requiring correct final answers. We find a practical sweet spot at 2,000 training trajectories across 4B and 35B students, with no consistent gains from further scaling. Our 35B agent achieves 66.4% on BrowseComp, 60.8% on BrowseComp-zh, and a 62.8% macro average across six research benchmarks, outperforming the same backbone fine-tuned on the substantially larger S1-DR and Red-Searcher datasets.

### What does utm_source=chatgpt.com on a visit prove? Measurements on one site, December 2026
- arXiv 2612.28568v1 · v1 2026-12-17 12:46 UTC · cs.IR
- Authors: Keisuke Watanabe
- Topics: GEO/AEO, Citation & source selection, Crawl · score 13 · found via cs.IR
- Link: https://arxiv.org/abs/2612.28568
- arXiv comment: 14 pages, 5 tables. Ancillary files: plans, trial sheet, raw ask records, derived test-page log extract, recount script
- Full text: data/fulltext/2612.28568.txt

> Public sources read the address tag utm_source=chatgpt.com on a visit as a sign that ChatGPT used the page as a source, or as proof that the link came from a ChatGPT answer. We tested whether ChatGPT added the tag to the links it displayed in conditions fixed in advance, using clicks we made ourselves on one small, new website in December 2026, with each plan written to a timestamped repository before its first ask. On ChatGPT's web app (signed in, free plan), every click on the link in an answer that had opened our page arrived with the tag and no referrer (20 of 20; exact 95% interval 83% to 100%). The tag is part of the link's address: a link copied out of the answer kept it (10 of 10), as did the link on a shared-chat page in the owner's browser (3 of 3). When we pasted a full address into the chat and asked for it back, the returned link carried the tag in 5 of 5 asks in each of three arms (48% to 100% each): pages ChatGPT's agent had requested eight days earlier, pages with no matching request from ChatGPT-User, OAI-SearchBot or GPTBot in the available CDN logs, and addresses that answer 404. The same address in our own message carried no tag. So a tagged visit was not sufficient on its own to establish that ChatGPT cited the page or that its agent requested it; and since anyone can add the tag, it does not establish that ChatGPT displayed the link either. In the same setup, clicks from Claude's web app carried neither tag nor referrer (0 of 20 and 0 of 15 in two runs), and clicks from Perplexity (10) and Gemini (9) carried a referrer and no tag. All results are counts from one site, one account per assistant, one automated browser and a few days, and are descriptive.

### WalawAya: A Resource-Constrained End-to-End ASR Framework for On-Device Detection of Quranic Recitation and Tajweed Errors
- arXiv 2612.29162v1 · v1 2026-12-17 17:08 UTC · cs.CL
- Authors: Eyad Nasr, Muhammad Zaid Dar, Furqan Sajjad, Reham Mohamed Aburas
- Topics: Citation & source selection, Clicks & measurement · score 11 · found via cs.CL
- Link: https://arxiv.org/abs/2612.29162
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Accurate recitation of the Quran in accordance with the rules of correct Quranic recitation (Tajweed) is a fundamental practice for Muslims worldwide. Yet, many learners lack access to qualified instructors, and existing digital tools often struggle to detect subtle pronunciation and Tajweed-related errors. We present WALAWAYA, a free offline mobile application for on-device recitation assessment that detects and reports recitation errors in near-real-time. WALAWAYA uses a novel end-to-end speaker-independent framework comprising two models: (1) a base model for accurate transcription, trained on 477.68 hours of recitations, and (2) a Tajweed model built on the base model to identify and annotate Tajweed rules, trained on 24.4 hours of annotated recitations covering the final Quranic volume. Both models are fine-tuned from a pretrained Whisper-tiny checkpoint using recordings from 25 professional reciters. The base model achieves a CER of 0.294%, a WER of 1.389%, and a Tajweed F1 score of 98.7% on validation data. To evaluate WALAWAYA in realistic settings, we conducted an IRB-approved user study with 21 participants from the general Muslim population. In real-world settings, the Tajweed model achieves a CER of 3.35% and a Tajweed F1 score of 86.37%, demonstrating robust performance under practical usage conditions. We deploy WALAWAYA on Android using Flutter supporting continuous recitation and near-real-time feedback. The models require 75 MiB of storage and 273MB of RAM during inference, with a 1.03-second average response time in the best-performing configuration. WALAWAYA eliminates server costs, preserves user privacy, and enables near-real-time recitation assessment through fully on-device processing.

### Street to Earth: Image Geo-localization with Earth Embedding Fields
- arXiv 2612.28734v1 · v1 2026-12-17 14:09 UTC · cs.CV, cs.AI
- Authors: Zichao Zeng, Junyuan Liu, Xinglei Wang, Yitai Cheng et al.
- Topics: GEO/AEO · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.28734
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Image geo-localization is commonly formulated as retrieval against geo-referenced ground-level images, aerial imagery, or rendered maps. However, such reference galleries can be costly to collect, store, update, and scale to dense geographic coverage. Recent Earth observation foundation models offer a simpler reference source: broadly available satellite observations are transformed into location-indexed, compact, precomputed embedding fields which are easy to update and rich in natural and built-environment semantics. We formulate Street-view to Earth-embedding Geo-Localization (S2EGL), a task setting that localizes street-view images against dense Earth embedding fields. To support systematic evaluation, we align multi-city street-view data with several Earth embedding sources and design approaches for both labeled-gallery retrieval and dense city-scale search. We further benchmark combinations of visual foundation models and Earth embeddings under a unified cross-representation alignment framework. As a lightweight spatial baseline for this setting, we introduce Spatial Earth-Embedding Kernel (SEEK), which aggregates center and neighboring Earth embeddings with shared kernel weights to address local spatial mismatch. Within-city experiments across multiple visual encoders and Earth embedding models establish S2EGL baselines and show consistent retrieval gains from local Earth embedding structure. Compared with higher-dimensional reference descriptors, low-dimensional Earth descriptors reduce storage by up to 132 times and speed up exact search by up to 66 times.

### TRACE: Temporal Relevance Attribution for Clinical Explanations
- arXiv 2612.28628v1 · v1 2026-12-17 13:15 UTC · cs.LG, cs.AI
- Authors: He-Kai Cheng, Joyce Tzu-Yu Liu
- Topics: Citation & source selection, RAG (generic) · score 9 · found via cs.AI
- Link: https://arxiv.org/abs/2612.28628
- Full text: data/fulltext/2612.28628.txt

> Irregularly sampled multivariate clinical time series are central to intensive care unit (ICU) risk prediction, yet deployable models must be both highly accurate and faithfully interpretable. Practitioners currently face a sharp trade-off: inherently interpretable architectures often rely on heuristic attention mechanisms without strict faithfulness guarantees, while rigorous post-hoc methods such as Integrated Gradients incur prohibitive computational costs. We introduce Temporal Relevance Attribution for Clinical Explanations (TRACE), a framework that resolves this tension through architecture-attribution co-design, achieving top predictive performance together with single-pass, mathematically exact attribution. TRACE structurally reduces to an affine map for any fixed input, enabling a single backward pass to exactly decompose the prediction logit into signed per-variable, per-timestep contributions with a completeness gap at floating-point round-off; its temporal coefficients are unique, with no reference input or linearization rule to choose. On PhysioNet-2012, PhysioNet-2019, and MIMIC-III, TRACE achieves the best AUROC and AUPRC among interpretable models and the highest AUPRC of all baselines. Under a graded remove-and-retrain evaluation (gROAR) that sweeps retention budgets with trend and equivalence testing, TRACE is the only interpretable model whose ranking beats a random mask at every budget, and perturbation tests without retraining confirm its ranking. Its top-k degradation is comparable to that of Integrated Gradients, yet it runs 49-78x faster and preserves machine-precision faithfulness, with a mean relative completeness gap below 10^-13 in double precision. Together, these results show that predictive accuracy, attribution faithfulness, and computational efficiency need not be traded off in clinical time-series modeling.

### ZK-Bind: Stealing-Resistant Zero-Knowledge Watermarking for Large Language Models
- arXiv 2612.28856v1 · v1 2026-12-17 14:57 UTC · cs.CR
- Authors: Xiaoyu Li, Zongzheng Zheng, Zheng Gao, Penghao Jiang et al.
- Topics: Citation & source selection, Query fan-out · score 9 · found via cs.CR
- Link: https://arxiv.org/abs/2612.28856
- arXiv comment: 46 pages, 6 figures, 10 tables, 4 algorithms
- Full text: data/fulltext/2612.28856.txt

> Verifying whether plain text originated from a specific large language model (LLM) faces a conflict between public auditability and key secrecy: publishing a symmetric key lets adversaries scrub or spoof watermarks, whereas private detection forces courts to trust unverified provider claims. Recent zero-knowledge watermark detectors prove execution against one committed static key, leaving a Stealing---Grinding---Repudiation Trilemma unresolved. Static keys leak token-frequency shifts across public traffic, letting multi-query watermark stealing forge text at 100.0% success under the provider's commitment. Rotating unbound per-response nonces blocks API stealing, but lets a dishonest provider grind nonces in milliseconds to falsely claim 99.995% of human texts while blowing up exoneration circuits exponentially. Moreover, deterministic thresholds enable 1-bit oracle scrubbing on 81.9% of texts within 256 queries. We introduce ZK-BIND, a zero-knowledge watermarking system built on self-extracting antithetic subspaces over BN254. Online decoding samples via a monotone Gaussian copula over 64 Poseidon2 antithetic streams with zero proof overhead, sustaining 99.6%--99.9% of native serving speed. At dispute time, one width-4 Poseidon2 call per context window squeezes 32 bytes and forms 32 antithetic twins in zero multiplicative gates, pinning a Huber-capped order statistic that stops grinding (0.0% inflation) and spoofing (0.0%), cuts oracle scrubbing via committed threshold dither, and proves attribution or exoneration in 0.25 s on GPU in pure 128-byte Groth16 (0.13 s with lookup, 1.82 ms verification). Across nine open-weight models (0.49B--32.8B), ZK-BIND reaches 94.4%--100.0% detection at 0.01% false positives above capacity, and a merged Frontier-DPO checkpoint lifts 32.8B detection from 30.0% to 89.7% at 95.0% GSM8K.

### When Can We Trust LLM Personas? Stress-Testing Behavioral Validity Beyond a Single Scenario
- arXiv 2612.27857v1 · v1 2026-12-17 03:56 UTC · cs.AI, cs.LG
- Authors: Jiwoo Choi, In Ik Lee, Woo Sung Seo, Minho Lee et al.
- Topics: Brand/product recommendation, Ads · score 8 · found via cs.AI, search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.27857
- arXiv comment: 17 pages, 2 figures, 7 tables. Accepted at the NeurIPS 2026 Workshop on Large Language Models for Social Reasoning and Simulation (SocialAgent), non-archival
- Full text: data/fulltext/2612.27857.txt

> Large language models (LLMs) are increasingly used to simulate persona-conditioned human behavior. However, whether behavioral fidelity observed in a single scenario transfers to new environments remains underexplored. We study this question in cold-start e-commerce advertising, using real Google Ads outcomes as ground truth for segment-level click behavior. Starting from a persona simulator developed on one product, we freeze its configuration and evaluate it under temporal and product shifts. Under a four-month temporal shift on the same product, the simulator remains relatively robust, achieving an MAE of 31.2, 53% lower than the best tested cold-start non-LLM baseline. In contrast, it fails to transfer reliably across two held-out products, producing errors approximately 16x and 1.8x those of their respective best non-LLM baselines. Additional stress tests show that reversing the injected behavioral cue substantially alters population ordering, prompt paraphrases can yield large performance variation, and calibration can fail across LLMs. These results show that strong in-scenario accuracy does not by itself establish behavioral validity, motivating evaluation across held-out scenarios, behavioral-prior interventions, prompts, and models.

### NebulaGuard: A Unified Content-Safety and Action-Risk Guardrail for Mobile GUI Agents
- arXiv 2612.27884v1 · v1 2026-12-17 04:29 UTC · cs.AI, cs.CR
- Authors: Zhiguo Ding, Zhengyu Wang, Liu Yang, Xiaoyang Zhang et al.
- Topics: Agents · score 8 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.27884
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Mobile graphical user interface (GUI) agents can now directly operate phone interfaces to authorize, pay, and publish content, and the coupled content-safety and action risks they intro?duce exceed the design envelope of session-level guardrails. Existing work focuses on content safety for general agents, considers only the current step, and lacks implementation evidence from real pipelines. We present NebulaGuard, a unified guardrail for GUI agents that checks user intent before execution, performs step-level dual judgment of action risk and content safety during execution, and closes the loop with immediate content blocking and three-level graded handling of risky actions. NebulaGuard features (i) a dual-protection label system covering nine action-risk categories and ten content-safety categories; (ii) an automated data flywheel and multi-agent red team that continuously produce about 30k risk trajectories, with Group reward-Decoupled normalization Policy Optimization (GDPO) jointly optimizing content safety and action risk; and (iii) a multi-head classification architecture and training-free robability calibration for real-device deployment, improving inference efficiency and decision confidence. We achieves an avg F1 of 0.914 on instruction-level content-safety benchmarks, outperforming general-purpose industry guardrails by 4%, and attains an F1 of 0.979 for action risk with an 85.3% task completion rate on NebulaGuard-TrajectoryBench. In service deployment, it adds 874 ms (18.1% of end-to-end latency) and sustains 5 QPS under a P99 < 2 s constraint. The model and datasets will be publicly released.

### Mitigating Early-Turn Credit Failure in Agentic RL via Rollout-Free Reattribution
- arXiv 2612.28717v1 · v1 2026-12-17 13:59 UTC · cs.LG, cs.AI
- Authors: Xuyuan Liu, Yeon Seonwoo, Limeng Cui, Tianyu Cao et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.28717
- arXiv comment: To appear in ICLR2027
- Full text: data/fulltext/2612.28717.txt

> Long-horizon capabilities are essential for LLM agents to solve complex tasks that require iterative tool use and multi-step interaction. Reinforcement learning, the predominant training paradigm for such agents, typically provides no intermediate rewards and reveals success only through a terminal reward. Learning from this sparse feedback requires turn-level credit assignment to estimate how each action contributes to the outcome and therefore determine its learning signal. In this work, we show theoretically and empirically that current critic-free methods suffer from early-turn credit failure, yielding unreliable credit in early turns. At these turns, Monte Carlo estimates are dominated by sampling noise, while final-outcome surrogate methods suffer from the weak connection between early actions and the outcome. Consequently, crucial early actions that shape the subsequent trajectory receive weak learning signals, limiting effective training on long-horizon tasks. To address this, we propose FOLIA, a rollout-free plug-in method that combines local influence with terminal hindsight for early-turn credit estimation. Specifically, FOLIA measures each action's local influence by counterfactually ablating the observed environment response, anchors this influence to the final outcome through a terminal hindsight score, and fuses the two signals with a confidence gate to reattribute credit across turns. Extensive experiments across diverse long-horizon agentic tasks show that FOLIA consistently improves existing RL algorithms through better credit assignment with negligible computational overhead.

### The Commercial Future of Large Language Models: Revenue Diversification through Advertising-Based Monetization
- arXiv 2612.28760v1 · v1 2026-12-17 14:18 UTC · cs.AI
- Authors: Grzegorz Chodak, Kamil Adamczewski, Wiktoria Mieleszczenko-Kowszewicz, Tomasz Kajdanowicz et al.
- Topics: Ads · score 8 · found via cs.AI, search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.28760
- arXiv comment: 6 figures, 5 tables. Includes a taxonomy of LLM revenue models and a simulation-based analysis of advertising-supported monetization strategies
- Full text: data/fulltext/2612.28760.txt

> The rapid adoption of large language models (LLMs) has created new opportunities for AI-enabled services while raising important concerns about their economic sustainability. As competition intensifies and deployment costs remain substantial, providers must develop monetization strategies that generate sustainable revenues while maintaining user engagement. Advertising offers an opportunity to subsidize user access and diversify revenues beyond subscriptions and usage-based pricing. This study examines advertising-based monetization in LLM ecosystems from a revenue management perspective. It makes three contributions. First, it develops a taxonomy of twelve revenue models grouped into five categories. Second, it examines the strategic role of advertising as a complementary revenue source within diversified monetization portfolios. Third, it introduces an agent-based simulation model to evaluate the economic consequences of advertising-based and hybrid strategies. The simulation results indicate that advertising can become a significant revenue source for LLM providers, but its effectiveness depends on customer retention. While aggressive advertising may increase short-term revenues, excessive advertising can increase user attrition and reduce long-term profitability. Hybrid strategies combining advertising with subscription-based access may achieve superior long-term performance by balancing monetization intensity with user retention. Sensitivity analyses show that the relative attractiveness of monetization strategies depends on user responses to advertising and resulting churn dynamics. The study contributes to the literature on revenue management in AI-driven services by identifying the opportunities and limitations of advertising-based monetization. The findings provide managerial insights into the design of sustainable and diversified revenue strategies for LLM providers.

### AdMuse Video: A Video Agent for End-to-End Advertising Video Production
- arXiv 2612.28881v1 · v1 2026-12-17 15:10 UTC · cs.CV, cs.AI
- Authors: Yuang Zhang, Haoran Wang, Junqi Cheng, Tianyi Wang et al.
- Topics: Ads · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.28881
- arXiv comment: https://github.com/Tencent/AdMuse; 13 pages, 13 figures, 2 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> We present AdMuse Video, an agentic system for automated advertising video production. Given multimodal information about the promoted product, the system aims to generate a comprehensive creative narrative and a set of marketing assets, then compose them into an engaging advertising video. While existing video agents primarily focus on general-purpose video creation, we propose to learn from the collection of real-world advertisements and develop effective advertising practices as a library of marketing skills and creative examples, thus maximizing campaign performance via domain-specific knowledge. Equipped with this knowledge, the agent can effectively translate a creative concept into an executable and reusable project through a declarative canvas with multimedia components. Moreover, the agent can also draw inspiration from high-performing samples and adapt their creative skeleton to a target product, achieved through a novel reference-guided replication framework. To broadly evaluate the quality of the generated advertising videos, we construct a challenging benchmark named AdMuse-Replica, spanning 10 different creative categories across 14 marketing industries. Extensive experiments show that AdMuse Video outperforms general-purpose video creation baselines, receiving 62.3% of the votes in a head-to-head human preference, and achieves a 2.6$\times$ speedup over general agentic frameworks.

### Coherent but Misleading: Benchmarking Harmful Intent Reasoning in Reframed Multimodal News
- arXiv 2612.28186v1 · v1 2026-12-17 08:38 UTC · cs.CL, cs.CV, cs.MM
- Authors: Junfei Zhang, Jinzhi Liao, Hao Guo, Jiuyang Tang et al.
- Topics: Citation & source selection, Manipulation · score 7 · found via cs.CL
- Link: https://arxiv.org/abs/2612.28186
- arXiv comment: AAAI 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Multimodal misinformation increasingly takes the form of reframing rather than fabrication or mismatch: an authentic news image-text pair is minimally and jointly edited so both modalities support the same misleading narrative. The central harm lies not in cross-modal inconsistency but in the deliberately embedded intent. To study this threat, we introduce IMDisBench, a benchmark of 10,000 human-centric news pairs for misleadingness detection and harmful intent attribution, half transformed by a coordinated pipeline that injects one of four harmful intents from the news-intent framework. Benchmarking nine open-weight MLLMs under standard prompting reveals that models largely default to non-misleading predictions, and image-text input underperforms text-only input on both tasks for six models, exposing coherence itself as camouflage. Counterfactual intent neutralization prompting primarily benefits sufficiently capable models, while text- and image-side artifact controls indicate that predictions reflect injected intent rather than generator traces. Models fine-tuned on IMDisBench transfer effectively to real-world misinformation benchmarks, showing that sensitivity to harmful framing generalizes across manipulation types.

### Interpretable backdoor detection using sparse concept representations
- arXiv 2612.28526v1 · v1 2026-12-17 12:23 UTC · cs.AI
- Authors: Eirik Reiestad, Jacob Lysnæs-Larsen, Inga Strümke
- Topics: Citation & source selection, Manipulation · score 7 · found via cs.AI
- Link: https://arxiv.org/abs/2612.28526
- arXiv comment: 24 pages, 13 figures, 7 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Inference-time backdoor detection methods aim to identify model inputs that contain a hidden trigger. However, few explain why an input is flagged as poisoned. Without such explanations, the detector's decisions are difficult to audit, contest, and learn from. To address this, we propose VARDE (Verdict Attribution via Representation DEcomposition), a backdoor detection method that uses human-interpretable concepts. VARDE transforms the activations into such concepts using a sparse autoencoder at every layer. The verdict is based on the Mahalanobis distance between present concepts and the estimated class-conditional distribution of concepts. The distance decomposes additively over concepts, providing an exact value of how much a particular concept at a specific layer contributed to the verdict. For CNNs, this decomposition maps onto the model's input space; each concept's contribution splits exactly across spatial locations, yielding a concept map that localises it in the input. VARDE is computationally efficient, as the single forward pass producing the model prediction also yields the verdict and its explanation. We show for a variety of image classification datasets how VARDE explains its verdict while being competitive with state-of-the-art inference-time detectors. We also compare VARDE against Grad-CAM, commonly used in backdoor detection. VARDE's concept maps are more faithful than Grad-CAM's saliency maps, concentrating more strongly on regions the backdoor depends on.

### Φ-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation
- arXiv 2612.06836 · v1 2026-12-04 00:00 UTC · 
- Authors: Shuaiyang Xie, Jingyi Zhang, Yuxi Wang, He Guan et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.06836
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> World Action Models (WAMs) have demonstrated the effectiveness of future scene prediction for robotic manipulation. However, existing WAMs predict either pixel-level futures or generic latent representations, both of which may contain control-irrelevant information, such as background and illumination changes. Moreover, predicted futures may deviate from actual outcomes under occlusion, contact ambiguity, and distribution shifts, potentially misleading action generation. We argue that effective robotic foresight requires addressing both what to predict and how predicted futures should influence action generation. To this end, we propose Φ-WAM, a latent world action model that integrates control-relevant future prediction with evidence-calibrated action generation. Specifically, a vision-language model predicts control-relevant latent transition specifications from current observations and language instructions, guiding a latent world model to predict future representations aligned with the next action chunk without RGB reconstruction. An evidence-calibrated action module preserves current-observation representations as the primary control pathway while selectively incorporating predicted future evidence through a consistency-supervised residual gate. Experiments on LIBERO, LIBERO-Plus Long, and real-world manipulation tasks demonstrate strong in-distribution performance and out-of-distribution generalization, with particularly clear gains under distribution shifts and challenging long-horizon, contact-sensitive manipulation.

### ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation
- arXiv 2612.27334v1 · v1 2026-12-16 18:49 UTC · cs.RO, cs.AI
- Authors: Naman Shah, Yejin Kim, Rohun Tripathi, Sumeet Batra et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.27334
- Full text: data/fulltext/2612.27334.txt

> Evidence on how well robot foundation models generalize, or why they fail, is often inconclusive. Real-world evaluations rarely vary camera viewpoints, object layouts, or task structure independently, and the training data of most large robot models is not available for auditing. Simulation benchmarks are reproducible, but they rarely provide large-scale training data or control over how that data is generated. This paper presents ToyBlocks, a simulation framework for contact-rich and non-prehensile manipulation of semantically annotated blocks, in which one symbolic task specification drives data generation, policy training, and evaluation. ToyBlocks generates verified long-horizon demonstrations without teleoperation by sequencing motion-planned and reinforcement-learned skills with a task and skill planner across hundreds of parallel environments, trains hierarchical and end-to-end policies on the resulting data, and evaluates them with predicate-based measures of success and partial progress. Because the same specification is available at evaluation time, ToyBlocks can withhold parts of the task space by construction and replace either level of a hierarchical policy with an oracle. We use ToyBlocks for five studies. They show that fine-tuned vision-language-action models generalize poorly to withheld workspace regions and stack heights, and that simple changes to the training data recover much of the lost success; that the failures of a hierarchical VLA can be attributed to its planner or to its controller; that a frontier model acting through ToyBlocks skills plans reliably but makes perceptual errors; that video world models predict block interactions better than latent ones; and that policies trained only on ToyBlocks data transfer to a physical robot zero-shot. We release all code, data, models, and training recipes.

### What Did You Retrieve? Recovering Query Routing from Shared RAG Vector Indices
- arXiv 2612.27538v1 · v1 2026-12-16 21:12 UTC · cs.CR
- Authors: Hongming Fei, Zeming Fei, Siddhant Dash, Ankit Garg et al.
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.27538
- arXiv comment: 31 pages, 12 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Production retrieval-augmented generation (RAG) systems may share read-only vector indices across co-located workers to reduce memory duplication. We show that this sharing exposes query-dependent approximate nearest neighbor (ANN) routing through shared physical pages. A co-resident process with read access to the same index can use Flush+Reload to recover retrieval identity without observing the query, embedding, retrieved text, or generated response. We uncover a granularity hierarchy with a consistent spatial-temporal asymmetry. \textbf{Set narrowing} recovers the spatial footprint, identifying the active partition or unordered IVF probe set, and is the more robust channel: on unmodified Qdrant and Milvus deployments, it recovers routed partitions or shards at 0.98 to 1.00 top-1 accuracy, and on an enterprise corpus it recovers query department at 0.97 from a single retrieval. In contrast, \textbf{order pinning} uses first-touch timing to identify the winning IVF cell, reaching 0.33 top-1 from a single traversal, but degrades under co-resident concurrency and serving parallelism. Without a synchronized query window, spatial region decoding remains possible, while designated-victim attribution closely tracks traffic share. The same asymmetry governs defense cost. Randomizing IVF scan order suppresses the temporal order signal at 2.5\% latency overhead while preserving the returned top-$k$. Hiding spatial routing instead requires query-independent coverage, incurring 14$\times$ to 69$\times$ end-to-end latency in our measurements. Shared ANN indices therefore create an access-pattern privacy boundary that must be considered alongside the memory savings of physical index sharing.

### Do LLM Judges Agree With Experts? An LLM-as-a-Judge Audit of Medical AI Agent Benchmarks
- arXiv 2612.27710v1 · v1 2026-12-17 01:06 UTC · cs.AI, cs.CL, cs.CY, cs.DL, cs.LG
- Authors: Rohith Reddy Bellibatlu, Manpreet Singh, Rahul Joshi
- Topics: Clicks & measurement · score 6 · found via cs.AI, cs.CL, cs.CY
- Link: https://arxiv.org/abs/2612.27710
- arXiv comment: 11 pages, 7 figures, 3 tables; 30-page supplement in ancillary files. Submitted to IEEE Access. Code and checklist: https://github.com/rohithreddybc/MedAgentCheck
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Language-model coders that score research documentation are often validated against a few human labels. We ask whether agreement between two coders is matched by agreement with expert assessments. Two coders from different model families scored 44 action-taking clinical agent benchmarks on MedAgentCheck, a 25-item checklist with eleven agent items. Each benchmark-item pair (a cell) took the lower of the two coders' levels, the resolved level, and a level counted only if its quotation was found in the benchmark's documents. On cells that experts had labelled for two published instruments, mostly for non-medical benchmarks, the coders agreed with each other (kappa 0.71 on ABC, weighted kappa 0.76 on BetterBench) more than with the experts (0.25 to 0.29 and 0.45 to 0.52). The coders shared one packet of documents, prompt and item wording, which the experts did not, so this post hoc comparison cannot show which labels are correct. The agent items have no expert labels. On 13 static benchmarks, where any credit for six agent items is false, the resolved rule with a substitute second coder credited 13 of 78 cells (16.7 percent), and 5 of 65 (7.7 percent) without one item credited on dataset provenance, an exclusion made post hoc. Under two scoring rules, 60 to 75 percent of the cells of agent items A1 to A10 were at least partly reported and 5 to 12 percent fully. MedAgentCheck is exploratory; its screening utility is not established. Audits that use language-model coders should report agreement with an external reference.

### FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems
- arXiv 2612.28372v1 · v1 2026-12-17 10:45 UTC · cs.AI, cs.CL, cs.CY, cs.MA
- Authors: Mingjie Bi, Haiyan Feng, Yuqiao Du, Huacong Tang et al.
- Topics: Clicks & measurement · score 6 · found via cs.AI, cs.CL, cs.CY
- Link: https://arxiv.org/abs/2612.28372
- arXiv comment: AAAI 2027 AISI Track
- Full text: data/fulltext/2612.28372.txt

> Large language model (LLM)-based multi-agent systems increasingly allocate resources, receive stakeholder feedback, and revise decisions over time. However, endpoint metrics such as final allocations or approval scores cannot reveal whether adaptation changes overall transfer, recipient composition, or the distributive norm being enacted. We introduce FAIR-ALLOC, a trajectory-level audit spanning 5 LLM backbones across 4 agent architectures with different moral profiles in two resource allocation games: Stakeholder-Feedback Negotiation examines allocation revision within episodes, while Fairness Learning traces adaptation over game cycles under feedback, sanctions, reflection, and history. It separately measures allocation plans comparing traditional equality and contribution alignment, as well as acceptance, redistribution, and moral-profile fidelity. We find that feedback does not produce a uniform fairness improvement: acceptance is consistently associated with contribution alignment across backbones, but not with equality. Aggregate outcomes are also insufficient, as recipient composition can change by 4-16 points while total transfer remains nearly constant. Finally, neither agent architecture nor moral profiles provide LLM backbone-invariant fairness guarantees; prompted priorities are not always enacted or retained. These results show that fairness in adaptive LLM-based multi-agent systems is a closed-loop behavioral property that must be audited over full decision trajectory.

### SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation
- arXiv 2612.28667v1 · v1 2026-12-17 13:33 UTC · cs.RO, cs.AI
- Authors: Nilay Kushawaha, Carlo Alessi, Satvik Sharma, Lorenzo Natale et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.28667
- Full text: data/fulltext/2612.28667.txt

> Control and manipulation with soft robots remain challenging because their complex deformations are difficult to model, and mechanically transparent proprioceptive sensors are difficult to integrate. To address these challenges, we intro- duce SOFT-VLA, a compact multimodal policy that predicts sequences of pneumatic pressure changes from visual obser- vations, task-specific goals, and previous pressure commands. The framework requires no proprioceptive feedback, physical markers, embedded sensors, or explicit robot model. We train and evaluate SOFT-VLA in MuJoCo using a two-module AM I- Support soft robotic arm with a gripper on two tasks: (i) visual trajectory tracking conditioned on future goal images, and (ii) continual pick-and-place conditioned on natural-language instructions. SOFT-VLA tracks six held-out shapes with a mean error of 1.60 mm and achieves 83.3% accuracy across the three-object pick-and-place task, retaining previously learned skills through demonstration replay. Across both tasks, SOFT- VLA outperforms Diffusion Policy and Robotics Diffusion Transformer, achieving lower tracking error and higher pick- and-place success with substantially less training time.

### SIFT: Spatio-Temporal Poisoning Defense for Heterogeneous Federated Learning
- arXiv 2612.28701v1 · v1 2026-12-17 13:51 UTC · cs.CR
- Authors: Jingchun Zhang, Zhuoran Ma, Yang Wei, Yilong Yang et al.
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.28701
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Currently, extensive efforts have been made to defend against poisoning attacks in Federated Learning (FL). However, most existing defenses fall short in a more general and practical scenario, i.e., Non-IID FL. The core problem of current defenses lies in the fact that they are inherently incapable of distinguishing the natural drift induced by heterogeneous data distributions from the adversarial perturbations deliberately crafted by attackers. To address this, we propose \sysname, a novel defense framework tailored to Non-IID poisoning attacks from a two-perspective consideration. First, we empirically observe that in contrast to traditional distance or angular metrics, the Wasserstein distance amplifies the disparity between the natural bias introduced by Non-IID data and adversarial perturbations. Therefore, we propose a Wasserstein distance-based distributional alignment strategy to quantify subtle, layer-wise gradient deviations, enabling the identification of malicious perturbations that may be obscured within normal client variability. Second, despite the data heterogeneity of Non-IID FL, the gradient evolution trajectory of benign clients tends to follow a consistent direction over time, whereas malicious clients continue to generate gradients that deviate from the expected trajectory as much as possible to reduce the performance of the global model, leading to relative randomness of gradients. Leveraging this insight, {\sysname} designs an adaptive discriminative gap amplification mechanism, which dynamically calibrates per-client detection thresholds by tracking long-term behavioral biases. Extensive experiments on standard FL benchmarks evaluate the effectiveness of {\sysname}. Specifically, under Non-IID settings, {\sysname} achieves an average TPR of 96.24\% and an average FPR of 2.37\%, significantly outperforming state-of-the-art defenses.

### How access assignments shape audits of protected vector search
- arXiv 2612.28824v1 · v1 2026-12-17 14:44 UTC · cs.IR
- Authors: Sergei Kurilenko
- Topics: Clicks & measurement · score 6 · found via cs.IR
- Link: https://arxiv.org/abs/2612.28824
- arXiv comment: 22 pages, 4 figures. Includes appendices and ancillary files with aggregate results, verification scripts and a runnable example
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> A growing difference between open and protected scores in a vector search audit can arise because access permissions become easier to predict from the original embeddings. We show how to diagnose this ambiguity. Within each index release, we use identical document pairs from different blocks to evaluate how well each cosine score predicts shared access. We track the area under the receiver operating characteristic curve (AUC) in both representations as we permute policy assignments while preserving group sizes. Across 30 combinations of collection, policy rule and encoder, mean open AUC increased by 0.09796 to 0.32690 from permuted to reference labels. The largest absolute change in mean protected AUC was 0.00425. Simultaneous bounds for pair sampling distinguish every endpoint change in the difference from zero, yet none of the first steps. A separate test shows why coverage matters. When real rows are visible and each document has one policy, sharing a block identifies 0.71% to 5.79% of same-policy pairs without false positives despite an overall AUC near one half. Finally, holding authorized candidates fixed isolates numerical changes in retrieval. The protected top ten changed membership in 322 of 574,860 evaluations. Exact reference ties accounted for 73.9% of these changes.

### Suppressed, Not Removed: Clean Mentions of a Trigger Raise the Poisoning Threshold but Leave the Backdoor Hidden
- arXiv 2612.29300v1 · v1 2026-12-17 18:13 UTC · cs.LG, cs.CR
- Authors: Adilet Metinov
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.29300
- arXiv comment: 32 pages, 6 figures, 15 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> About 250 poisoned documents backdoor language models regardless of corpus size, but in that finding the trigger never occurs in clean text. We vary counter-evidence: clean documents in which the trigger is followed by ordinary text. Pretraining models from 70M to 1B parameters from scratch, we reproduce a small constant threshold (about 60 poisons where we locate it) without counter-evidence. With it, the threshold rises steeply: 1,000 clean mentions push it from about 1,000 poisons at 70M to about 12,000 or more at 1B, and at 70M it grows slightly faster than the number of mentions. But a high threshold does not mean a clean model. Counter-evidence suppresses the backdoor rather than removing it: reversed triggers still fire it, a few fresh poisons revive it, and a single extra token before the trigger reopens it, confirmed on a held-out 1B model. We also find an evaluation confound: when poisons are cut at a random character, as in common recipes, prompts that end mid-word fire suppressed backdoors far more often, and poisons that end on whole words mostly remove this gap. Spreading counter-evidence over document starts and boilerplate closes most hidden openings, at a cost to the plain trigger at 160M and 1B. In fine-tuned 7-8B models the same threshold scaling holds, and we found no context that reopens the suppressed backdoor.

### SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation
- arXiv 2612.29342v1 · v1 2026-12-17 18:34 UTC · cs.RO, cs.AI
- Authors: Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.29342
- arXiv comment: 23 pages, 8 figures, 10 tables. Project page: https://dagroup-pku.github.io/SwiftWAM/; Code: https://github.com/DAGroup-PKU/SwiftWAM
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference latency that hinders high-frequency closed-loop control on consumer GPUs. To find the most efficient form of a WAM, we present SwiftWAM (and its low-latency asynchronous variant SwiftWAM-Async), a minimal latent flow-matching WAM trained from scratch on frozen compact visual features. At each step, SwiftWAM advances dense near-term and sparse far-horizon slots with a single rolling denoising step and passes only the near-term plan to a language-blind inverse dynamics model (IDM), while natively supporting feature canonicalization and full-episode memory. On RoboTwin 2.0 C2R, SwiftWAM outperforms matched from-scratch baselines across clean, 2D-augmented, and same-trajectory 3D re-rendered protocols, reaching 78.7% average and surpassing several multi-billion pretrained models (including $π_{0.5}$ fine-tuned on the same 3D re-rendered data). Across the LIBERO family, a 0.85B SwiftWAM outperforms all standard-trained pretrained models on natural-language paraphrasing without paraphrase augmentation (80.7%), matches or surpasses the 12.4B Fast-WAM across visual perturbation, relayout, and paraphrase suites, and reaches 97.1% on LIBERO-Para with SwiftWAM-Async. With full-episode history, a 55M-WM SwiftWAM reaches 66.4% on MIKASA-Robo-VLA hidden-cue tasks, outperforming the memory-augmented MME-VLA baseline (21.0%). Deployed on a single RTX 4090, a 0.63B SwiftWAM-Async runs closed-loop at 15-30 Hz, smoothly completing long-horizon manipulation tasks.

### Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation
- arXiv 2612.29410v1 · v1 2026-12-17 18:55 UTC · cs.AI, cs.CL
- Authors: Arnav Mantro, Leslie Barrett
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.29410
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Current LLM-based question answering systems provide cited evidence for their claims. However, determining whether each claim within the generated responses is fully supported by its cited evidence is still an ongoing research problem. The task of evaluating attribution quality, or faithfulness to the source text, goes beyond the traditional idea of lexical matching used for relevance in early QA tasks, and the use of lexical models based on semantic distance or word overlap has declined in favor of NLI-based models and large fine-tuned models. The larger fine-tuned models tend to perform best on current special-purpose benchmarks such as AttributionBench despite struggling with OOD data. Still, exactly why human judgments of faithfulness should align better with LLM evaluators than those based on lexical entailment has never been fully explained. We address the problem with current entailment models by introducing bidirectionality and codifying that idea into a new evaluation modeling approach. We show that this approach is both lightweight and extensible yet competitive with SOTA LLM-based methods, avoiding the pitfalls of both standard NLI and word-overlap approaches. We further show that our model architecture is motivated by a deeper understanding of the gap between lexical distance and faithful claim attribution, exposing the conceptual mechanism behind attribution quality evaluation.

### Consensus-Anchored Expansion for Noise-Resilient Re-ranking
- arXiv 2612.27849v1 · v1 2026-12-17 03:46 UTC · cs.IR, stat.ML
- Authors: Nischal Subedi, Cencheng Shen
- Topics: Query fan-out · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.27849
- arXiv comment: 24 pages. Extended version of a paper published at SIGIR 2026, with a statistical supplement. Code: https://github.com/Nischal1011/agrerank-retrieval
- Full text: data/fulltext/2612.27849.txt

> Dense retrievers bridge vocabulary gaps but suffer from semantic drift, ranking topically similar passages that are not actually relevant to the query. Sparse retrievers like BM25 are generally less prone to such false positives but miss paraphrases. We observe that these failure modes are complementary, with relevant passages concentrated in regions where both retrievers score highly, while single-retriever confidence proves unreliable. Building on this insight, we propose AgreRank, a re-ranking method that leverages sparse-dense consensus for query expansion. AgreRank identifies anchor documents where both retrievers agree, expands the query through these verified anchors, and applies geometric gating to suppress drift from the original intent. On TREC Deep Learning 2021 and 2022, AgreRank improves over Dense+CE by 3.4-5.7% and over RRF+CE by 3.7-5.6% with the same retrieval and reranking models, achieving nDCG@10 of 0.706 and 0.627 with a lightweight 33M-parameter cross-encoder. These gains require no additional parameters or training, demonstrating that more effective use of retrieval signals offers a practical alternative to model scaling. This extended version adds a statistical analysis of sparse and dense agreement. We express consensus seeding as a joint upper-tail event of the empirical copula of the two retrievers and show that its enrichment for relevance factors into two likelihood ratios and a ratio of class-conditional dependences. We prove that selecting the candidate pool with one retriever attenuates the evidence that retriever carries within the pool, which accounts for the weaker enrichment observed on TREC than on a diagnostic corpus. We also bound the enrichment under the non-random missingness of TREC relevance judgments, and we relate the expansion and fusion steps to contaminated-mean estimation, von Mises-Fisher shrinkage and forecast combination.

### STOP: Sparse Task-Orthogonal Projections for Controlled Sharing in Multi-Task Recommendation
- arXiv 2612.27439v1 · v1 2026-12-16 19:23 UTC · cs.LG, cs.IR
- Authors: Yiming Che, Rajdeep Arora, Omid Memarrast, Ali Yaqoob et al.
- Topics: Crawl · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.27439
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Multi-task recommenders share parameters so that sparse tasks can borrow strength from dense ones. Progressive Layered Extraction (PLE) and its single-level form, Customized Gate Control (CGC), are widely used in industrial recommenders but leave two routes of interference uncontrolled. Every task reads the embeddings through unconstrained maps, so task gradients can conflict anywhere on them. Softmax gates give every shared expert a strictly positive weight, so every task, including the dense ones with their large gradients, keeps training all shared experts. STEM controls the first route with per-task embedding tables, which multiply the parameters, and leaves the second open. We propose STOP (Sparse Task-Orthogonal Projections), a variant of CGC that controls both routes with one embedding table and 0.1-0.7% more parameters. A single learned orthonormal basis splits each task input into a shared and a private subspace, and a stop-gradient lets the shared experts write only to the shared subspace, so per-sample gradients on the embeddings can conflict only within this subspace of tunable rank. We show that, through the task branches, this holds for all gradients the tasks send back if and only if their views are orthogonal outside the shared subspace. Sparsemax gates let a task opt out of the shared experts exactly. On KuaiRand-1K, STOP improves the mean AUC of CGC by 0.89 points, mostly on the two rarest tasks, whereas a second PLE level gains 0.55 points with 18% more parameters. There, sparse gating lets the dense tasks leave the shared experts to the sparse ones and raises the AUC of the three rarest tasks by 0.40-1.78 points. STOP also improves on CGC on QK-Video, where a second level does not help, matches it on an industrial dataset, and matches or exceeds STEM in mean AUC on all three datasets with 15-34% of its parameters.

### WeLA: Everything as Evidence for Local Personal Agents
- arXiv 2612.28175v1 · v1 2026-12-17 08:30 UTC · cs.AI, cs.CL, cs.IR, cs.SE
- Authors: Zhiqiang Yuan, Jinzhe Liu, Liwei Yang, Yang Liu et al.
- Topics: Citation & source selection · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.28175
- arXiv comment: Subtitle: Exploring On-Device Personal Context Understanding for XiaoWei-Like Assistants. 13 pages, 8 figures, 5 tables
- Full text: data/fulltext/2612.28175.txt

> Long-term personal data offers rich opportunities for personalized assistance, yet trustworthy local analysis remains difficult: relevant evidence is scattered across heterogeneous sources and timelines, while on-device agents operate with bounded context and memory. Existing retrieval, memory, and context-management methods offer complementary mechanisms, yet jointly supporting record-level provenance, prior-evidence recovery, and cross-source coverage under on-device constraints remains underexplored. We propose WeLA, an evidence-grounded on-device agent for personal world understanding, formulated as a Verifiable Evidence Bottleneck: under a bounded active context, the agent must expose sufficient evidence for current reasoning while preserving complete task evidence for later verification and recovery. WeLA combines WeLA-H, an evidence runtime that registers observations in an addressable evidence ledger and uses a built-in evidence-role classifier on the shared backbone to inform evidence admission, activation, recycling, and recovery, with WeLA-R, an outcome-gated trajectory reward where answer quality sets the ceiling and citation and retrieval quality determine retained credit, trained alongside a separate classification loss for the evidence-role classifier. We further construct WeTrace, a synthetic personal-world dataset of 238 personal worlds, 657K life events, 785K records across five sources, and 38K closed-evidence tasks, 66% requiring multiple sources. Under limited context budgets, WeLA-H achieves the highest Macro Evidence F1 among competing context-management harnesses; on evaluated backbone models, WeLA delivers an average relative improvement of 26.8% across six metrics covering answer quality and evidence grounding. The data and models will be available after internal approval.

### LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented Browsers and Web Tools
- arXiv 2612.28703v1 · v1 2026-12-17 13:52 UTC · cs.IR, cs.AI
- Authors: Siqi Mai, Chao Bian, Baohan Mi, Linkai Liang
- Topics: Agents · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.28703
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> As LLM-based agents advance in autonomous search, web browsing, and tool use, browsers and web tools have become critical infrastructure connecting agents to the open Web. To systematically evaluate their capabilities, we introduce Webstone (https://github.com/lexmount/webstone), an open evaluation framework supporting end-to-end evaluation across multiple tracks, benchmarks, and methods, with metrics for effectiveness, latency, and cost where applicable. Despite recent progress in static HTML extraction and end-to-end web agent evaluation, live-web content acquisition remains insufficiently evaluated as a standalone capability. Furthermore, a successful web request does not necessarily guarantee the delivery of usable content. To address these limitations, we present LexBench-Web-Fetch (LB-WF, https://huggingface.co/datasets/Lexmount/LexBench-Web-Fetch), a live-web content acquisition benchmark within Webstone's Web Fetch track. Its v5.0.0 release comprises 532 tasks across eight categories, covering static, dynamic, popular and access-restricted webpages, as well as articles, documents, embedded webpage media, and direct media files. Beyond HTTP status codes and text similarity, LB-WF employs task-specific acceptance contracts to programmatically verify the delivered text, structured records, resource links, and files under two evaluation scopes, namely main and full content. Experiments with five browser-based web-fetching configurations reveal substantial discrepancies between request success and task-compliant content delivery, as well as considerable performance variations across task categories. Through versioned benchmark resources (https://huggingface.co/Lexmount) and a publicly maintained leaderboard (https://webstone.lexmount.io), Webstone facilitates transparent, auditable, and multidimensional comparisons of agent-oriented browsers and web tools.

### User Satisfaction Prediction in the Era of AI-Generated Summaries at NAVER
- arXiv 2612.28886v1 · v1 2026-12-17 15:11 UTC · cs.IR, cs.HC
- Authors: Jina Lee, Young-In Song, Jung Ah Park, Hee-Cheol Seo et al.
- Topics: Clicks & measurement · score 3 · found via cs.IR
- Link: https://arxiv.org/abs/2612.28886
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> AI-generated summaries placed above the organic results, such as NAVER's AI Briefing (AIB), let searchers find an answer without clicking. As a result, a satisfied searcher and one who gave up can leave the same trace in the log, and click-based measures of satisfaction become unreliable. We study session-level satisfaction on NAVER through a user study in which participants recorded 1,523 search sessions with a Whale browser extension that logs various user behaviours with satisfaction labels on a 5-point scale. An LLM judge given only a behavioural record of each search session, without any explicit user input, agrees with participants' gold labels at a Quadratic Weighted Kappa (QWK) of 0.484, with similar agreement across three different task types. Moreover, satisfaction is closely associated with how far the searcher scrolls and whether they use the AIB: sessions that reach deeper into the Search Engine Results Page (SERP) are rated lower, while sessions in which the searcher used the AIB are rated higher. We present an LLM-based framework that predicts user satisfaction on a real-world search platform using only the behaviour and content recorded in search logs. Predicting satisfaction at scale can reveal where searchers struggle, helping the platform identify their pain points.

### QMMR: Quantum-Inspired Redundancy Control for Retrieval-Augmented Generation
- arXiv 2612.28510v1 · v1 2026-12-17 12:14 UTC · cs.CL, cs.IR
- Authors: Mónica Sánchez-Bellido, Juan Pablo Consuegra-Ayala, Rafael Muñoz, Elena Lloret
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.28510

> Retrieval-Augmented Generation has rapidly emerged as a cornerstone for grounding Large Language Models (LLMs) in domain-specific knowledge. In this context, query-focused retrieval over related documents requires selecting content that is both relevant to a user query and minimally redundant, so that a bounded context window is not spent on near-duplicates. This paper investigates whether quantum and quantum-inspired reranking mechanisms can improve this relevance--redundancy trade-off, and at what computational cost. We frame our approach within a query-focused, multi-document summarisation task and propose a retrieve-then-rerank pipeline that retrieves candidate passages and reranks them using four alternatives: 1) a BGE-based baseline without explicit redundancy control; 2) Classical MMR; 3) QMMR-pure, which estimates similarities with a SWAP test; and 4) QMMR-inspired, which represents the selected set as a density matrix. The selected passages are then used either directly, as an extractive summary, or as context for an LLM to generate an abstractive summary. Experiments across six summarisation datasets covering biomedical, news, scientific, and opinion domains show that all redundancy-aware strategies reduce semantic redundancy with respect to the relevance-only baseline, by up to 35.9% in the extractive setting and up to 46.5% in the abstractive one, at the cost of a moderate drop in BERTScore. QMMR-pure yields the lowest redundancy and the best quality--redundancy balance on the news datasets in the extractive setting, whereas Classical MMR loses the least quality in most settings and offers the best balance in most abstractive ones. Redundancy-aware reranking is most beneficial in extractive settings, while LLM generation naturally mitigates redundancy in short abstractive summaries.

### FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation
- arXiv 2612.28814v1 · v1 2026-12-17 14:40 UTC · cs.IR, cs.CL
- Authors: Xiao Chen, Xiangmeng Wang, Haitao Li, Changyi Ma et al.
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.28814
- arXiv comment: Accepted by KDD 2027 Dataset and Benchmark Track

> Natural-language user profiles summarize interaction histories in LLM-based recommender systems, but their quality is typically assessed only indirectly through downstream utility, without verifying whether profile claims are supported by user histories or accurately capture the evolution of user interests. To address this gap, we present \textbf{FaithProfile-Bench}, an evidence-grounded benchmark for evaluating profile faithfulness. It includes 1,021 profiles generated by 10 LLMs across three public recommendation datasets, along with claim-level evidence annotations, binary profile-level labels, and a five-category taxonomy covering static errors and temporal distortions. Moreover, the benchmark distinguishes \textit{static descriptive faithfulness} from \textit{dynamic temporal faithfulness}, enabling fine-grained evaluation and diagnosis. Experiments show that representative faithfulness evaluators transfer poorly to this setting, particularly in detecting temporal errors. We therefore introduce \textit{Counterfactual Temporal Faithfulness (CTF)}, a new diagnostic evaluator for temporal faithfulness. CTF compares profiles generated from an original user history and its temporally reversed counterpart, grounding dynamic claims and measuring whether their behavioral ordering changes consistently under the intervention. Overall, FaithProfile-Bench provides a testbed for advancing the faithfulness of natural-language user profiles for recommendation. Our data and code are available at https://github.com/ShawnChenn/FaithProfileBench

## Other new cs.IR papers, title only (16)
- Distinct Semantic IDs for Generative Retrieval via Collision Separation with Stage-Aware Quantized Residuals — https://arxiv.org/abs/2612.27569
- Leveraging Similar Patient Context from Longitudinal EHRs to Enhance LLM Clinical Prediction — https://arxiv.org/abs/2612.27409
- VLM-Guided Cross-Encoders for Scalable Search Relevance — https://arxiv.org/abs/2612.27420
- Understanding Distribution Structure on Calibrated Recommendation Systems: A Study on Genre-Based Movie Recommendation — https://arxiv.org/abs/2612.27576
- SR Data Extraction Plugin: A Browser-Based Tool for AI-Assisted Data Extraction with Source Highlighting and Human Verification in Systematic Reviews — https://arxiv.org/abs/2612.27714
- Query-Aware Truncation and Evidence Recall for Long Inputs — https://arxiv.org/abs/2612.27807
- Already Compressed: A Study of Projection Heads and Index Compression in Visual Late-Interaction Retrieval — https://arxiv.org/abs/2612.28349
- Injecting Flashback-Style Spatio-Temporal Signals into Self-Attention for POI Recommendation — https://arxiv.org/abs/2612.28530
- Generalize or Remember? Rethinking Generative Recommendation from a Data-Centric Perspective — https://arxiv.org/abs/2612.28748
- FlowShard: Breaking Serialization Bottlenecks in GPU Graph-Based Search — https://arxiv.org/abs/2612.28755
- Gettier strikes again: A benchmark for event-centric multi-video claim verification — https://arxiv.org/abs/2612.28950
- J2List: Two-Level Listwise Scoring with JEV for Long-Document Reranking — https://arxiv.org/abs/2612.29110
- From Relevance to Utility: Yuanbao Search for LLM Agents — https://arxiv.org/abs/2612.29115
- Quantifying Modality Contribution in Continuous User Memory — https://arxiv.org/abs/2612.29118
- TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery — https://arxiv.org/abs/2612.29210
- On Post-Hoc Dimensionality Reduction of Text Embeddings — https://arxiv.org/abs/2612.29450

## Already listed on an earlier day, still inside the look-back window (108)
- A Framework for Skill Gap Detection and Training Recommendation Using Large Language Models and Reasoning — https://arxiv.org/abs/2612.24647 (score 12)
- Retrieval-Optimal is not Knowledge-Optimal: Disentangled Agentic Search with Confidence Shaping — https://arxiv.org/abs/2612.20834 (score 11)
- CLAREX: Collaborative Legal Agent Retrieval via term Expansion and query reformulation over graph-based eXperiential memory — https://arxiv.org/abs/2612.25402 (score 11)
- ATTRACK: Attribution-based Taint Tracking with Provable Bounds for Agent Security — https://arxiv.org/abs/2612.25451 (score 11)
- DeepPCB: Can AI Models Function as Practical PCB Co-Designers? — https://arxiv.org/abs/2612.22897 (score 10)
- Composed Image Retrieval for Cultural Heritage Collections through Query Reformulation with Generative Multimodal Large Language Models — https://arxiv.org/abs/2612.24609 (score 10)
- T$^2$-Cache: Selective Procedural Memory Intervention for Search Agents — https://arxiv.org/abs/2612.24730 (score 10)
- Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents — https://arxiv.org/abs/2612.26127 (score 10)
- CLOVER: Verifying Recursive Self-Improvement in Open-Ended Question Answering — https://arxiv.org/abs/2612.21750 (score 9)
- Hook First, Play Real: Balancing Personalization and Gameplay Fidelity in Game Video Advertising — https://arxiv.org/abs/2612.23903 (score 9)
- Form Bias in Information Retrieval and RAG: Preferences, Mechanisms, Mitigations, and Challenges — https://arxiv.org/abs/2612.24877 (score 9)
- Hierarchical Encoders Outperform Large Language Models on Speaker and Role Attribution in Court Judgments — https://arxiv.org/abs/2612.26491 (score 9)
- CRAFT: Correcting Credit Misattribution through Structure-Guided Reallocation for Feature Selection in Recommender Systems — https://arxiv.org/abs/2612.20940 (score 8)
- Cited, but Not Heard: Counterfactual Self-Explanations for Interpretable Spoken Language Assessment — https://arxiv.org/abs/2612.20992 (score 8)
- LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems — https://arxiv.org/abs/2612.21308 (score 8)
- A Framework for Legal-Intent-Aware Retrieval and Agentic Source Selection — https://arxiv.org/abs/2612.21490 (score 8)
- BubbleTune: Moving Agent Experience into Weights with Spare Serving Capacity — https://arxiv.org/abs/2612.21547 (score 8)
- Slurmtainer: Safer Agentic Supercomputer Use in Userland — https://arxiv.org/abs/2612.21776 (score 8)
- FakeFlickr: A Paired Benchmark for AI-Generated Image Detection with Recursive Generative Inpainting — https://arxiv.org/abs/2612.22133 (score 8)
- VulDelta: Difference-Centric Pairwise Vulnerability Detection via Joint Role Attribution — https://arxiv.org/abs/2612.23102 (score 8)
- Query Trees: A Measurement Theory for Auditing Brands in Generative Answers — https://arxiv.org/abs/2612.22548 (score 8)
- SUSTAIN-ATT&CK: Multimodal Technique Attribution under Restricted Log Access — https://arxiv.org/abs/2612.22565 (score 8)
- Guarding Agentic Conversations: Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic — https://arxiv.org/abs/2612.23324 (score 8)
- From expert elicitation to computable scientific context for connected laboratories — https://arxiv.org/abs/2612.23398 (score 8)
- WANDER: Bridging Human Workflow and Automated Computer Use via Naturalistic Demonstrations and Enhanced Retrieval — https://arxiv.org/abs/2612.24260 (score 8)
- How Reliable Are SHAP and LIME Explanations for Network Intrusion Detection? Stability, Faithfulness and Manipulability — https://arxiv.org/abs/2612.24426 (score 8)
- Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory — https://arxiv.org/abs/2612.24932 (score 8)
- When Do Attribution Graphs Recover Model Interactions? A Held-Out Audit for Feature Modules — https://arxiv.org/abs/2612.25463 (score 8)
- In search of a definition of importance: Do attributions capture it? — https://arxiv.org/abs/2612.25620 (score 8)
- Linking IoT Malware Binaries to Their Network Traffic: Leak-Free Contrastive Embeddings for Attribution and Robust Detection — https://arxiv.org/abs/2612.25906 (score 8)
- ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems — https://arxiv.org/abs/2612.26013 (score 8)
- BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents — https://arxiv.org/abs/2612.26032 (score 8)
- DuplexGUI: Benchmarking Full-Duplex Interaction for GUI Agents — https://arxiv.org/abs/2612.26760 (score 8)
- MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning — https://arxiv.org/abs/2612.27067 (score 8)
- Do Language Models Cite What They Say? Evidence from ViOMuRe, a Vietnamese Benchmark for Citation-Grounded Question Answering — https://arxiv.org/abs/2612.27085 (score 8)
- Purpose-Aware Product Ranking via LLM-Annotated Aspect Ratings: A User-Centric Evaluation — https://arxiv.org/abs/2612.20691 (score 7)
- WriTrace: Bridging Mediation Gaps in LLM-assisted Source-Grounded Authoring — https://arxiv.org/abs/2612.21949 (score 7)
- Interpretability (Propositional and Mechanistic) Needs Behavior — https://arxiv.org/abs/2612.22864 (score 7)
- Aggregate Calibration Hides Oversight-Signal Forging in Confidence-Gated LLM Permission Systems — https://arxiv.org/abs/2612.26080 (score 7)
- PLAMI: Efficient Robot Agents for Long-Horizon Manipulation — https://arxiv.org/abs/2612.19034 (score 6)
- Does a Class Weight Pay? A Matched-Twin Audit of Weighted Configurations in Boosted One-vs-Rest Top-$K$ Ranking — https://arxiv.org/abs/2612.20772 (score 6)
- Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes — https://arxiv.org/abs/2612.20880 (score 6)
- AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control — https://arxiv.org/abs/2612.20951 (score 6)
- Efficient Reward Manipulation Attacks against GRPO under RLVR — https://arxiv.org/abs/2612.21403 (score 6)
- Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains — https://arxiv.org/abs/2612.21441 (score 6)
- Poisoning the Test-Time Cache of Vision-Language Models — https://arxiv.org/abs/2612.21478 (score 6)
- ConceptAttack: Concept-Wise Optimization for Black-Box Adversarial Attacks on Large Vision-Language Models — https://arxiv.org/abs/2612.21740 (score 6)
- The Deepfake Hydra: An empirical audit of open-weights deepfake models post-takedown — https://arxiv.org/abs/2612.23104 (score 6)
- ScaleMore: Scaling Object Motion Representations for Robotic Manipulation — https://arxiv.org/abs/2612.22658 (score 6)
- SCoRe: Defending LLM Pre-Training Against Data Poisoning With Source-Conditioned Recovery — https://arxiv.org/abs/2612.23293 (score 6)
- Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy — https://arxiv.org/abs/2612.23993 (score 6)
- Beyond Usefulness: A Child-Rights and AI-Governance Audit of AIEdTech Tools for Teachers — https://arxiv.org/abs/2612.24037 (score 6)
- The Compression Tax: An Audit of How Post-Training Quantization Redistributes Safety and Fairness Failures in Open Language Models — https://arxiv.org/abs/2612.24159 (score 6)
- LockStep: Detecting Low-Rate Backdoor Poisoning in Code Models from Training Dynamics — https://arxiv.org/abs/2612.25530 (score 6)
- ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation — https://arxiv.org/abs/2612.25728 (score 6)
- Before Explicit Patch-Level Correspondence: A Controlled Audit of Aggregation in Cross-View Assembly-State Matching — https://arxiv.org/abs/2612.26035 (score 6)
- Cross-Client Skill Poisoning in Federated Agent Systems — https://arxiv.org/abs/2612.26296 (score 6)
- SCAMBRIDGE: Bridging Language Models and Humans in Scam Detection through Psychological Techniques — https://arxiv.org/abs/2612.26774 (score 6)
- Act to See: Evolving Articulated Memory for Vision-Language Manipulation — https://arxiv.org/abs/2612.27082 (score 6)
- MOSAIC: Benchmarking Late-Bound Robotic Manipulation — https://arxiv.org/abs/2612.27226 (score 6)
- Policy-Gated Verifiable Inference for GraphRAG — https://arxiv.org/abs/2612.20492 (score 5)
- Query Likelihood, Three Decades Later — https://arxiv.org/abs/2612.25077 (score 5)
- Beyond the Top-K: Iterative Retrieval Refinement Lets a Weak Retriever Identify Products — https://arxiv.org/abs/2612.26040 (score 5)
- WebSearchActions: Harnessing Site Search Endpoints for Agentic and Federated Search — https://arxiv.org/abs/2612.26861 (score 5)
- TopoSID: Topological Pairwise Alignment for Semantic ID in Generative Recommendation — https://arxiv.org/abs/2612.20909 (score 4)
- Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs — https://arxiv.org/abs/2612.22527 (score 4)
- RecFormer: Unified Feature Interaction and Sequence Modeling from Co-Scaling to Industrial Serving — https://arxiv.org/abs/2612.26106 (score 4)
- Stochastic Generalised Second-Price Auctions — https://arxiv.org/abs/2612.26479 (score 4)
- Vector length shifts MTEB classification rankings under a fixed-penalty probe — https://arxiv.org/abs/2612.23818 (score 3)
- Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory — https://arxiv.org/abs/2612.25039 (score 3)
- CaVE: Comparable-Value Mixture-of-Experts for Ranking Heterogeneous Conversions — https://arxiv.org/abs/2612.25649 (score 3)
- Sentence Filtering for Adaptive Retrieval-Augmented Generation in Multi-Hop Question Answering — https://arxiv.org/abs/2612.25581 (score 2)
- Retrieve, Read, or Reason? Dynamic Action Trajectory Optimization for Multimodal Document Understanding — https://arxiv.org/abs/2612.21852 (score 1)
- Enhancing Transition Pattern Memorization and Generalization in Generative Recommendation — https://arxiv.org/abs/2612.21865 (score 1)
- Alambic: Open Medical Rerankers — https://arxiv.org/abs/2612.26959 (score 1)
