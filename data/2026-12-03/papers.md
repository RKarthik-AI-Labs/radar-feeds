# Paper candidates — 2026-12-03 (IST)

Generated 2026-12-02 22:08 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 32 new topic matches · 16 other new cs.IR · 72 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (32), highest score first

### Who Gets Cited? A Game-Theoretic Approach to Generative Engine Optimization
- arXiv 2612.00972v1 · v1 2026-12-01 04:59 UTC · cs.AI
- Authors: Luyang Zhang, Jialu Wang, Beibei Li
- Topics: GEO/AEO, Citation & source selection, Manipulation · score 21 · found via cs.AI, search abs:"generative engine optimization"
- Link: https://arxiv.org/abs/2612.00972
- Full text: data/fulltext/2612.00972.txt

> Generative search gives publishers an incentive to optimize their sources for visibility, and a source can become more visible by changing how it looks rather than by improving what it says. Existing defenses against generative engine optimization (GEO) are static: publishers can arbitrage them once the policy is set. We introduce Nash-GEO, a game-theoretic method for designing platform policies that reward useful supporting material over presentation manipulation. The platform searches for publisher edits that gain citation exposure under its policy and uses those responses to refine the policy. We prove that a presentation edit offers no citation advantage on any engine if the platform removes it before generation. If such edits cost anything, no publisher benefits from making them, regardless of others' actions. Once citation positions are full, GEO redistributes exposure rather than creating it: even if every publisher optimizes, total exposure cannot increase. Across multiple generative engines, the policy reduces manipulation's advantage over adding supporting material from 4.99% to 0.51% for two search-generated strategies, and to 2.32% when additional strategies are tested. Adding supporting material outperforms presentation editing alone by 7.0%, with an advantage on every engine. These findings show how generative search platforms can shape competition among publishers by rewarding content improvements over presentation manipulation.

### What Do Evaluations of LLM Defenses Report? An Audit of Papers on Jailbreak and Prompt Injection Defenses
- arXiv 2612.00254v1 · v1 2026-11-30 19:31 UTC · cs.CL
- Authors: Abrar Alotaibi, Muhammad Shahid Jabbar, Sadam Al-Azani, Moataz Ahmed
- Topics: Citation & source selection, Clicks & measurement, Manipulation · score 16 · found via cs.CL
- Link: https://arxiv.org/abs/2612.00254
- arXiv comment: Online Resource 1 is included as an ancillary file. Codes, evidence and scripts: https://github.com/AbrarAlotaibi/llm-defense-evaluation-audit
- Full text: data/fulltext/2612.00254.txt

> Defenses against jailbreak and prompt injection attacks on large language models are compared by their attack success rates, which mean little if the paper does not say how they were measured. To see how they are evaluated, we coded three groups of papers from one search of arXiv and Scopus: all arXiv papers with 100 or more citations, and random samples of the other arXiv papers and of Scopus papers not on arXiv. One language model coded each paper on 24 fields from its full text, with a quote for every code, a second model reviewed the codes, and one author verified every code against the paper and accepted 99.0% of them. Of the 217 included papers, 198 evaluate at least one defense. Most test only against static attacks (63% of the highly cited papers, 68% of the arXiv sample and 96% of the Scopus-only sample), and few use an attack designed against the defense (16%, 11% and 0%). Where a judge decides success, the authors validate it in only 32%, 32% and 10%, and repeated runs are reported in only 26%, 22% and 25%. On these practices the highly cited papers do not differ clearly from the random sample, although they more often state the attacker, test a closed model and release code. In three deployment scenarios, at most 27% of the applicable papers report everything the scenario needs. We compare the results with an independent review, propose a nine-item reporting checklist, and release all codes with evidence.

### MedResearch: A Screening-Guided Agent for Medical Deep Research
- arXiv 2612.01212v1 · v1 2026-12-01 07:51 UTC · cs.AI
- Authors: Chunze Yang, Qidong Liu, Wenjie Zhao, Jiusong Ge et al.
- Topics: RAG (generic), Query fan-out · score 11 · found via cs.AI
- Link: https://arxiv.org/abs/2612.01212
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Medical deep research collects evidence that meets predefined eligibility criteria and synthesizes it into reports to support medical decision-making. A well-supported report, however, does not ensure comprehensive coverage of eligible evidence. Task-trained methods require additional supervision, while training-free methods reuse existing models but often use screening mainly to select sources rather than guide subsequent actions. Acting on screening judgments poses two challenges: exclusions may be incorrect, and the amount of undiscovered eligible evidence is unknown. To face these challenges, we introduce MedResearch, a training-free agent built around Screen-to-Steer: screening judgments guide both evidence retention and subsequent agent actions. Its Protocol Reader reassesses first-pass exclusions with additional text from the same source; Eligibility Memory preserves the resulting judgments and search progress; and the Search Controller uses this state to direct further retrieval, trigger one-shot recovery, or stop. The retained evidence is then synthesized into a structured research report, with all model weights kept frozen throughout execution. Experiments on MetaSyn and CLEF show higher evidence-selection recall and F1 than the evaluated RAG and deep research baselines, alongside consistent gains in conclusion-direction alignment and expert-assessed synthesis quality. Ablations and evidence-flow analysis further highlight the complementary roles of reassessment, memory, and action control in collecting and retaining evidence for synthesis. Code is available at https://github.com/Pureeeee/MedResearch.

### Can Coding-Agent Leaderboards Tell Whether a Harness Advantage Is Model-Specific? An Audit of Terminal-Bench and SWE-bench
- arXiv 2612.00693v1 · v1 2026-12-01 01:34 UTC · cs.AI, cs.MA
- Authors: Yuanyuan Tan, Yingxin Jia, Youwen Zhu, Weijia Han et al.
- Topics: Brand/product recommendation, Clicks & measurement · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.00693
- arXiv comment: Agent Evaluation Science Symposium 2026
- Full text: data/fulltext/2612.00693.txt

> Does a coding-agent harness help one model more than another? The answer is a difference of differences: two models, each run under two harnesses, with comparable runs in all four cells. We audit two public leaderboards and find that their public records cannot certify this comparison for any top-20 entry. On Terminal-Bench 2.0, 9 of the 17 single-model entries in the top 20 lie in a complete square, against 8 of 13 on SWE-bench Verified. None of these entries has a square whose four submissions fall within 30 days and record matching harness versions, and every per-task contrast we could inspect mixes protocols. The gaps sit in the newest entries: none of the six recent single-model Terminal-Bench top-20 entries has a square, against 9 of 11 older ones. Reusing submitted scores, five more model-harness runs on Terminal-Bench (six under stricter vendor constraints) and three on SWE-bench Verified give every single-model top-20 entry a square. A clean comparison under one protocol needs at least 28 and 20 runs. We give both designs and show how to report the task-paired uncertainty of the resulting comparisons.

### Benchmarking Small Language Models for Legal Retrieval-Augmented Generation: Structural Validity, Citation Compliance, and Inference Efficiency
- arXiv 2612.01130v1 · v1 2026-12-01 06:57 UTC · cs.AI, cs.CL, cs.IR, cs.LG
- Authors: Bhavya Yajush Awasthi, Amit Khaparde
- Topics: Citation & source selection, RAG (generic) · score 10 · found via cs.AI, cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.01130
- arXiv comment: 13 pages, 4 tables, 2 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieval-augmented generation (RAG) can condition language-model responses on external evidence, but its usefulness in legal settings depends on more than fluent text generation. This study benchmarks five small language models (SLMs) in a local legal RAG pipeline using BM25 retrieval over the FIRE 2019 Artificial Intelligence for Legal Assistance (AILA) corpus and inference through llama.cpp. For each query, the system retrieves prior case documents, constructs a constrained prompt, and evaluates the generated response for structural usability, citation behaviour, and inference efficiency. Citation-grounded response rate is defined as the proportion of queries for which a structurally usable response contains at least one citation to a retrieved document; citation precision separately measures the proportion of extracted citations that refer to retrieved documents. Neither measure verifies whether a cited case substantively supports a legal claim. Qwen2.5-1.5B achieved a structural usability rate of 1.00 but a citation-grounded response rate of 0.16. Llama-3.2-1B achieved a structural usability rate of 0.92 and the highest mean end-to-end throughput (6.21 tokens/s), while Phi-3 Mini Q4 had the highest citation-grounded response rate (0.38) but the greatest mean time to first token (69.11 s). These results show that structural usability, citation behaviour, and inference efficiency are distinct properties of local SLM-based legal RAG. The study provides a controlled comparison under a shared retrieval and generation protocol and highlights the need to evaluate citation behaviour separately from fluency and latency.

### Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents
- arXiv 2612.02456v1 · v1 2026-12-01 18:59 UTC · cs.AI
- Authors: John Lau, Ziheng Tan, Chenyu Lu, Sing Wing Shu et al.
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.02456
- arXiv comment: 23 pages, 15 figures, 11 tables
- Full text: data/fulltext/2612.02456.txt

> Agentic search enables agents to discover relevant sources and acquire evidence to support reasoning, planning, and decision-making. End-to-end evaluations combine these abilities, making failures after source discovery difficult to diagnose. As such, we introduce InSite-Bench, comprising 802 tasks across 145 real-world websites. Each task specifies a starting URL and source boundary for studying evidence acquisition within a site. We measure task success across representative large language models (LLMs) and agent harnesses and inspect selected trajectories for acquisition failures. Our analysis shows that agents can reach the right resource yet fail to inspect the views or moments needed to answer the question. These findings point to evidence selection and observation coverage as practical targets for improving search agents and motivate examining acquisition behavior alongside answer quality. We will open-source the evaluation code soon. The benchmark dataset is available at https://huggingface.co/datasets/John1208/InSite-Bench.

### Who Drew That Pixel? Fine-Grained Visual Attribution for Image-to-Code Generation and Editing
- arXiv 2612.00307v1 · v1 2026-11-30 20:20 UTC · cs.AI, cs.CL, cs.CV
- Authors: Hexuan Wang, Zixian Ma, Ranjay Krishna, Jaemin Cho
- Topics: Citation & source selection · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.00307
- arXiv comment: Project page: render-attribution.github.io
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Reinforcement learning for image-to-code generation typically rewards the overall visual similarity between rendered outputs and reference images. However, methods such as GRPO assign the same advantage to every token in a program, giving code that draws an element correctly the same learning signal as code that draws it incorrectly. To address this, we introduce render attribution, which traces rendered elements back to their source code, enabling fine-grained visual feedback. During training, we decompose the reference and rendered images into individual elements, match them one-to-one based on geometric similarity, and assign element-specific advantages to the responsible code tokens, even across shared definitions. Across five benchmarks (VFIG-Bench, VFIG-OOD, SVG-Bench Emoji, DaTikZ-v3, and Design2Code) spanning SVG, TikZ, and HTML with three different starting models, our method outperforms GRPO (e.g., 23% lower LPIPS on VFIG-Bench), improving all 28 benchmark-metric comparisons with at most 1.3% additional training-step time. With an additional code-aware reward and corresponding credit assignment, it also better preserves code structure and improves editability. As an agent tool, render attribution improves LPIPS by 17% at the same turn budget even for a frontier agent (Claude Sonnet 5.5), and lets an open 27B agent surpass its 16-turn result in four turns with 84% fewer tokens. By linking rendered elements to their code, render attribution turns visual feedback into precise guidance for learning and editing.

### What Load-Time Accessibility Checks Miss on Ad-Supported News Sites
- arXiv 2612.00612v1 · v1 2026-12-01 00:27 UTC · cs.SE, cs.HC
- Authors: Muhammad Hassnain
- Topics: Citation & source selection, Brand/product recommendation · score 8 · found via cs.HC
- Link: https://arxiv.org/abs/2612.00612
- arXiv comment: 8 pages, 9 figures, 1 table. Code and data: https://github.com/muhammad-hassnain/ad-a11y-after-load
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Visually impaired users rely on screen readers to browse the web. These screen readers need web pages, including the third-party ads they carry, to be accessible. To meet accessibility guidelines such as WCAG, industry tests pages with automated checkers. These checkers usually audit a page once, at load, and only its top-level document. On ad-supported pages, these two choices miss failures: ads keep loading as the user scrolls, and they render in cross-origin frames that such checks do not reach. We built a test harness that audits each page before and after a minute of scripted use, repeats every visit with ad vendors blocked, and audits inside every cross-origin frame. On 2,298 news sites, we find that load-time checks miss real failures: after a minute of use, 40.7% of sites fail rules that did not fail at load, often only inside frames. Ads drive much of this: blocking them reduces new failures on far more sites than it increases them, and the effect grows with the number of ad vendors a site loads. Matching failing markup against ad patterns, a cheaper alternative to blocking, works for missing names but misattributes failures of page structure. On 36.0% of sites, a visible cross-origin frame from an ad vendor or an embed fails a WCAG rule that the publisher cannot fix. We discuss what this means for testing practice, failure attribution and WCAG conformance claims.

### SPAR: Sparse-space Poisoning Attack on Retrieval-Augmented Generation Systems
- arXiv 2612.00859v1 · v1 2026-12-01 03:46 UTC · cs.CR
- Authors: Qingyuan Zheng, Min Ren, Saihui Hou, Huijia Wu et al.
- Topics: RAG (generic), Manipulation · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.00859
- arXiv comment: 13 pages, 5 figures. A 4-page supplement is available as an ancillary file
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieval-Augmented Generation (RAG) mitigates large language model hallucinations and provides up-to-date and domain-specific knowledge by retrieving facts from external databases, but this architecture introduces a severe attack surface for knowledge poisoning. To ensure a more secure deployment of RAG systems, it is crucial to explore the boundaries of the vulnerability. However, existing poisoning attacks suffer from a dilution effect, where co-retrieved clean relevant documents provide factual information that overrides poisoned content during the generation, neutralizing the attack. This forces existing attacks to inject more poisoned documents to remain effective. Beyond the dilution effect, placing poisoned payloads within crowded semantic clusters exposes existing attacks to higher rates of unintended recall, as semantically related but distinct non-target queries frequently fetch these poisoned documents, significantly compromising their stealthiness. We introduce a Sparse-space Poisoning Attack on RAG Systems, an approach that exploits the inherent sparsity of high-dimensional embedding spaces for adversarial RAG poisoning. By isolating these poisoned documents into sparse regions in the embedding space with minimal relevant clean documents, SPAR effectively mitigates the dilution effect while reducing unintended recall. SPAR outperforms baselines by an average of 22% in attack success rate under the highly challenging single-document injection setting and maintains an 8% lead in multi-document settings. Notably, the adversarial payloads demonstrate strong transferability to unseen black-box retrievers. We also evaluate several existing defenses, revealing that SPAR remains highly effective and exposing the need for new defense methods.

### HybridSpec-CUA: Accelerating Long-Horizon Computer-Use Agents with Hybrid Interfaces via Irreversibility-Aware Speculation
- arXiv 2612.00870v1 · v1 2026-12-01 03:54 UTC · cs.AI, cs.SE
- Authors: Le Zhou, Xichong Zhang, Zirui Tang, Linyun Liu et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.00870
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Long-horizon computer-use tasks with hybrid interfaces combine GUI interaction with command-line execution, incurring substantial overhead from repeated model inference and tool use. Speculative execution can reduce this overhead, but calls may change the environment before review. Existing designs speculate only on read-only calls, which interrupts hybrid workflows at nearly every step, or rely on snapshots and rollback, which a shared live environment does not provide. We introduce HybridSpec-CUA, an irreversibility-aware speculation framework that places review boundaries by irreversibility rather than by state change. A weak model proposes tool calls, pre-execution checks withhold calls with explicit indicators of irreversible risk, and other calls, including some state-changing ones, remain eligible for speculation. Periodic review assesses progress from observed outcomes, and final-response review checks whether the evidence supports termination; at each boundary the strong model jointly evaluates executed and pending calls, releases accepted candidates, and corrects deviations from the current state without assuming rollback. Compared with using the strong model throughout execution, HybridSpec-CUA reduces strong-model token usage by $87.8\%$ on OSWorld 2.0 and $84.7\%$ on WeaveBench, with task scores 2.24 and 1.69 points lower, and achieves a 1.27$\times$ speedup on OSWorld 2.0. The strong model's role thus shifts from stepwise generation to reviewing a trajectory advanced by the weak model.

### RADA: Residual-Aware Dual Adaptation for Online Traffic Allocation in E-Commerce
- arXiv 2612.01571v1 · v1 2026-12-01 11:24 UTC · cs.LG, cs.IR
- Authors: Kaiyuan Liu, Ying Song, Haiyang Dou, Yijing Wang et al.
- Topics: Brand/product recommendation · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.01571
- arXiv comment: 12 pages, 3 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Traffic steering in large-scale e-commerce can be formulated as an online matching problem that minimizes platform-wide transaction-value loss while satisfying periodic platform objectives, such as new-product incubation and support for high-potential supply. Existing approaches, however, often suffer from myopic request-level problem formulations, high computational overhead, and limited foresight into future fulfillment needs. These limitations become particularly pronounced under traffic shifts caused by frequent promotions, seasonality, and changing user trends. We propose RADA (Residual-Aware Dual Adaptation), a lightweight first-order dual-based framework that decouples request-time decisions from periodic dual updates. The learned dual variables are interpreted as the marginal costs of global constraints. RADA extends stochastic dual descent with adaptive preconditioning and a residual-aware correction mechanism, enabling efficient multi-constraint adaptation while preserving lightweight serving in production. We provide theoretical guarantees on regret and constraint satisfaction under a stochastic input model. Extensive offline replay evaluations across heterogeneous traffic regimes, together with a large-scale online A/B test on Taobao, demonstrate significant improvements. Compared with the production benchmark, RADA achieves a 12.7% relative increase in the target-supply paid-order share and a statistically significant 0.13% increase in overall search GMV. The system has remained deployed in production for nine months and has supported traffic-steering campaigns across multiple business cycles, further demonstrating its robustness and practical value at scale.

### AdLoop: An Agentic Feedback Loop for Domain-Specific LLMs Post-Training in Local-Life Service Advertising
- arXiv 2612.01814v1 · v1 2026-12-01 13:44 UTC · cs.IR
- Authors: Long Zhang, Mengting Li, Hao Jiang, Sheng Yu et al.
- Topics: Ads · score 8 · found via cs.IR, search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.01814
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language models (LLMs) often struggle to make reliable decisions in specialized domains where key concepts and decision rules are underrepresented in general-domain corpora. Local-life advertising exemplifies this challenge: sparse ad cues leave critical business semantics---such as the actual decision maker and fulfillment constraints---implicit. Adapting LLMs to acquire such semantics requires labor-intensive cycles of supervision construction, evaluation, error analysis, and data revision, motivating agent-based methods that automate data synthesis, refinement, and weakness discovery. However, these methods either generate supervision in a single pass without evaluation-driven revision or operate within predefined training, evaluation, and task spaces and rely on diagnostics based on task-level error categories or free-form capability descriptions. Consequently, they cannot form an end-to-end feedback loop that starts from raw business signals, localizes weaknesses at the business-semantic level, and reconstructs supervision accordingly. We present AdLoop, a closed-loop post-training framework in which four specialized agents construct supervision and diagnostic benchmarks from raw business signals, localize field-level weaknesses, and reconstruct supervision through feedback. The Ad Understanding Card serves as a shared semantic interface across agents, mapping cross-task failures to actionable semantic fields that guide supervision reconstruction. Card-Chain Learning (CCL) further uses the Ad Card as output-side intermediate supervision before the final answer. On LocalAds-Bench, AdLoop improves Qwen3-8B accuracy from 60.24% to 69.67%, outperforming Llama-3.3-70B and most of the proprietary models evaluated under the same protocol, while incurring only a 0.44% average drop from the base model across five general-capability benchmarks.

### WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents
- arXiv 2612.02298v1 · v1 2026-12-01 17:43 UTC · cs.AI
- Authors: Chenting Xu, Chuang Peng, Zilin Guo, Qiang Lin et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.02298
- arXiv comment: 51 pages, 9 figures, 50 tables
- Full text: data/fulltext/2612.02298.txt

> Long-horizon browser tasks require agents to gather live evidence across websites, carry intermediate values across steps, and synthesize structured artifacts. However, agents may rely on parametric knowledge rather than page content, thus producing plausible yet unsupported results. Furthermore, answer-only grading misses such failures in the execution process. Therefore, we address this with WebRelay, a plan-first, phrase-last synthesis framework that locks cross-site routes, deliverables, and trajectory-checkable requirements over a 517-site typed information-flow graph before a language model chooses entities and phrases goals, yielding 3,549 tasks. From this pool, we curate LH-LiveWeb, 100 human-audited live-web tasks across 100 distinct hosts with page-grounded, drift-tolerant answer keys, evaluated across artifact, process, and answer layers from recorded trajectories and screenshots. To unify execution, training, and evaluation, we develop BrowseHarness, an integrated browser infrastructure that pairs consistent live interaction with grounding gates filtering covert execution shortcuts from teacher trajectories. On LH-LiveWeb, seven frontier models achieve 45.0% to 70.0% strict success, averaging 56.7%, whereas answer-only grading overstates performance by 18 to 33 percentage points. Comparing four agent harnesses across the same five frontier models reveals a performance spread of nearly 20 points, with BrowseHarness ranking highest in mean delivery and performing on par with the best in strict success. Fine-tuning Qwen3.5-9B and Qwen3.5-27B solely on 733 verified WebRelay trajectories lifts strict success from 10.3% and 14.7% to 35.0% and 57.3%, placing the 27B model within the frontier range, and these gains transfer to three external web benchmarks.

### Controlled Attribution for Selective Visual Reinspection in Multimodal LLMs
- arXiv 2612.02370v1 · v1 2026-12-01 18:24 UTC · cs.CV, cs.AI
- Authors: Chenghao Yue, Yu Luo, Yuanlong Zhang
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.02370
- Full text: data/fulltext/2612.02370.txt

> Multimodal large language models typically apply one visual processing path to questions with sharply different evidence requirements. A localized second view can reveal small objects or text, but it can also add cost, remove global context, or induce a generic second-pass effect. Accuracy gains alone therefore leave the source of improvement ambiguous. We present a controlled study of selective visual reinspection for frozen multimodal models. Active utility records repairs of incorrect direct answers and harms to correct ones, while matched controls replace the question-conditioned crop with a repeated original image, center crop, or random crop. On the pooled detail-centric family, localized reinspection outperforms all three controls under cluster-aware tests, while confidence routing concentrates positive utility on selected examples. A fixed-answerer intervention raises InternVL3 accuracy when its self-predicted crop is replaced by a Qwen-predicted crop, indicating that localization quality is a major bottleneck on V*. MMVP and Diagram+Table reveal generic reconsideration and lost-context failure modes. Reinspection helps when the acquired view supplies relevant evidence without removing necessary context. The code is publicly available at https://github.com/detimage123/SVR.

### One Encoder, Many Nuances: Adding On-Device Text Classification Tasks in Closed Form
- arXiv 2612.00445v1 · v1 2026-11-30 22:11 UTC · cs.AI
- Authors: Sayan Rakshit
- Topics: Brand/product recommendation, Manipulation · score 7 · found via cs.AI
- Link: https://arxiv.org/abs/2612.00445
- Full text: data/fulltext/2612.00445.txt

> On-device virtual assistants run dozens of lightweight text classifiers--spanning intent detection, topic routing, sentiment analysis, and spam filtering---and the standard engineering solution is to train, store, and maintain one separate neural model per task. In this paper, we show that a single vocabulary-free encoder of 1.1,MB can serve all of them simultaneously and extend to brand-new tasks without a single gradient step. Each task owns a 1,KB low-rank similarity lens; when a new task arrives, its lens is solved in closed form from just 20 labelled examples per class. The central technical obstacle is that a compact hashed encoder knows nothing about words absent from its initial training tasks. We overcome this bottleneck by pre-filling the shared hash table via sparse least squares against a sentence-embedding teacher's word vectors, and then distilling that teacher over a general English corpus during multi-task training. Across eight public benchmarks, one shared encoder matches or outperforms eight separate models (93.1 vs.\ 92.1 average over the seven classification tasks) while cutting total storage across all eight tasks from 7,960 to 1,096,KB. Added from 20 shots per class, unseen tasks come within about one point of a TF-IDF classifier trained on the same shots and substantially outperform per-task neural models trained from scratch, while trailing a $7\times$ larger static embedding model. On spoken utterances (SLURP transcribed with Whisper), an ASR-invariance objective improves intent accuracy across every word-error-rate band. Finally, we present an honest baseline audit showing that simple TF-IDF classifiers beat several published tiny-model numbers when per-task memory is unconstrained, and we release code that reproduces every table on a single free GPU.

### Source Exclusion and Datamarking in Scientific Claim Verification under Prompt Injection
- arXiv 2612.00409v1 · v1 2026-11-30 21:45 UTC · cs.AI, cs.DB, cs.IR, cs.LG, cs.SE
- Authors: Kainan Zhou, Janet Sung, Lu Yi, Zhaoyi Li et al.
- Topics: Manipulation · score 6 · found via cs.AI, cs.IR, cs.SI
- Link: https://arxiv.org/abs/2612.00409
- arXiv comment: 7 pages, 9 tables, 1 graphs. Accepted at BigData 2026. Author accepted manuscript. Reproducibility artifact: https://michal-choras.com/disa/
- Full text: data/fulltext/2612.00409.txt

> Can a fact verifier lose the evidence for a conclusion even when the relevant abstract stays in view? We study this question on 20 SciFact claims, keeping two abstracts fixed and varying a third source, a procedural note. Qwen3-8B initially returns the correct verdict and a complete annotated rationale for 15 claims. A direct exclusion note leads to target-source omission and a wrong verdict on 11 of those 15. Adding a safety warning to the command yields 6 such failures. Marking all source text and adding system guidance lowers the counts to 5 and 1, respectively. Under the combined note, all six original failures disappear, but a different claim fails. Clean verdicts stay the same even as one correct answer loses its full rationale and another gains one. All six truncated responses across 160 validation calls exhaust the output budget before closing the reasoning block. A lexical ranker, Best Matching 25 (BM25), finds a complete rationale in its top three sentences on 82 of 100 additional clean claims. It also does so on the clean packets for 10 of the 11 direct-note failures. In those cases the verifier later omits a source whose supporting passage is readily located.

### When the Question Changes the Grade: A Paired Benchmark and an Empirical Audit of Mathematical Answer Verifiers
- arXiv 2612.00605v1 · v1 2026-12-01 00:23 UTC · cs.AI
- Authors: Feilian Huang, Yujia Liu
- Topics: Clicks & measurement · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.00605
- Full text: data/fulltext/2612.00605.txt

> A mathematical answer can satisfy one version of a problem and fail another even when the reference and candidate answers stay fixed. We use this property to evaluate four learned judges on 84 condition-changing pairs across seven task families. We also vary the candidate while holding the problem fixed. Qwen3-4B gave the valid candidate a higher Yes-minus-No score in 77 of 84 pairs, yet at its default threshold it graded both sides correctly in only 30. A threshold chosen on the other six families raised this to 34. In a separate audit of 853 archived responses, an algebraic parser accepted two hexadecimal numerals that differ by 48. Comparing numerals in the requested base corrected five decisions on the discovery split. On 291 responses to unseen questions, both pipelines agreed with 246 publisher labels. These results distinguish three abilities that an aggregate accuracy score can obscure: detecting a change in requirements, acting on it at a decision threshold, and interpreting the mathematical object being graded.

### CoIntent: A Mixture of Intent-Skill Experts for Vision-Language Robotic Manipulation
- arXiv 2612.00805v1 · v1 2026-12-01 03:00 UTC · cs.RO, cs.AI
- Authors: Min-Jae Kim, ChangJu Lee, Seongmin Kim, Jinuk Jeong et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.00805
- arXiv comment: 9 pages, 10 figures, 5 tables. Submitted to IEEE Robotics and Automation Letters (RA-L)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Many real-world manipulation tasks require a robot to satisfy several control objectives at once, and their relative importance changes as the task progresses. Hierarchical policies that execute one stage-wise skill at a time fix this balance inside each skill, so every new combination of objectives requires new demonstrations. We present CoIntent, which defines Intent Skills that each address a single control objective and uses a Skill Router to mix them with state-dependent continuous weights. Intent Skills are trained with reinforcement learning, reused across tasks, and added to the library only when an objective cannot be expressed by the existing skills. From the language instruction and the current observation, the Skill Router infers the task and its progress and sets the mixing ratio over all skills at every step. On four manipulation tasks, CoIntent performs all tasks with a single policy (one per tray transport speed) and achieves higher success rates than imitation-learning and VLA-based policies trained on the same data. It also better retains its performance when the position and shape of the target change, which we attribute to each skill regenerating its fine-grained motion from the current state. Finally, because the Skill Router assigns weight only to the skills it needs, the library can be extended with new skills while the existing skills remain unchanged.

### Now You See It, Now You Don't: Manipulating Perception and Attention in Code Vulnerability Detection LLM Agents
- arXiv 2612.00836v1 · v1 2026-12-01 03:20 UTC · cs.CR
- Authors: Shanquan Yang, Boyu Kuang, Chunyi Zhou, Yifeng Zheng et al.
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.00836
- arXiv comment: Our artifact is available at https://github.com/dierye/PAMA_public.git
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Emerging code vulnerability detection agents (VDAs) enhance conventional LLM-based vulnerability detectors (LLM-VDs) by using tools to acquire program structure, non-local context, or vulnerability knowledge, enabling reasoning beyond initial prompts. However, whether this perception augmentation provides adversarial robustness remains unknown. Our pilot evaluation reveals that tool augmentation reduces the average evasion rate of existing attacks from 61.19% against LLM-VDs to 25.43% against LLM-VDAs. This poses a new challenge: effective attacks must manipulate both the underlying LLM and the agent's code-dependent acquisition and integration of supplementary information. We uncover a coupled attack surface spanning VDA perception and LLM attention. Attacker-controlled semantic anchors influence what supplementary information a VDA acquires and associates with vulnerable code, while dispersed vulnerability cues and plausible safety semantics redirect the LLM toward an incorrect hypothesis. Based on this insight, we present PAMA (Perception and Attention Manipulation Attack), a black-box attack framework that jointly targets both layers. PAMA composes four strategies that manipulate lexical anchors, vulnerability-related logic, non-executable context, and defensive semantics. It systematically explores their combinations, infers the victim's perception mode, and selects a mode-matched combination while validating syntax, perturbation magnitude, and vulnerability preservation. PAMA achieves a 60.98% average evasion rate across diverse LLM-VDAs, outperforming the strongest baseline by 25.23%. It generalizes across four underlying LLMs and generates adversarial samples that are hardest for human evaluators to detect. Furthermore, PAMA is highly cost-efficient, requiring only 17,706.36 tokens per attack (2.7 to 5.8 less than baselines).

### GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation
- arXiv 2612.01342v1 · v1 2026-12-01 09:12 UTC · cs.RO, cs.AI, cs.CV
- Authors: Chengzhi Zhao, Hongbo Duan, Yueyang Weng, Xiaopeng Zhang et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.01342
- arXiv comment: CoRL 2026, Project website: \url{https://xyz1206.github.io/GSWAM/
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> World action models (WAMs) provide a promising learning paradigm for robotic manipulation by jointly modeling future observations and robot actions. However, most existing methods operate in 2D image spaces, making it difficult to explicitly capture spatial scene dynamics, maintain cross-view geometric consistency, and effectively align visual observations with robot actions. To address this, we propose GSWAM, a world action model based on 3D Gaussian Splatting (3DGS), which jointly models scene dynamics and robot actions in a unified 3D space. We first compress 3DGS scenes into geometrically consistent latent representations using a Gaussian variational autoencoder (GSVAE). Furthermore, we align scenes and actions within a shared 3D-anchored space, enabling GSWAM to explicitly model the joint distribution between 3D scene dynamics and robot actions. Based on this representation, we design a 3D-anchor-based spatial diffusion transformer to model spatial interactions between scenes and actions. To accommodate their different generative characteristics, we further employ decoupled flow timesteps for the two modalities, allowing the model to jointly learn scene-action generation and action-conditioned future scene prediction. Experiments on both simulated and real-world robotic manipulation tasks demonstrate that GSWAM outperforms representative existing methods in both action generation and future scene prediction.

### DQ-Flow: Depth-Supervised Query Flow Matching for Humanoid Whole-Body Loco-Manipulation
- arXiv 2612.01427v1 · v1 2026-12-01 09:51 UTC · cs.RO, cs.AI
- Authors: Xinyi Liao, Yibo Wang, Hongyi Chen, Kairan Yao et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.01427
- arXiv comment: 8 pages, 5 figures
- Full text: data/fulltext/2612.01427.txt

> Humanoid loco-manipulation requires a robot to coordinate object manipulation with whole-body motions, which continuously change the viewpoint and body configuration, making it challenging for visuomotor policies to maintain reliable execution. To address these challenges, we present an integrated framework that couples a hybrid whole-body execution interface with \textbf{DQ-Flow}, a depth-supervised visuomotor policy for reference generation. The execution interface combines RL-based tracking of root and knee/ankle references with direct waist-arm and gripper commands, and synchronizes these control paths during asynchronous replanning. DQ-Flow predicts references for this interface from RGB observations and proprioception. During training, learnable depth and action queries interact over a shared RGB-proprioceptive spatiotemporal representation, while auxiliary depth supervision encourages query features to capture geometric information useful for action generation. The resulting query representation conditions a flow-matching U-Net through a residual adapter. Depth is only used for training, and we just need a single head-mounted RGB stream and proprioception at deployment. We evaluate the full system on four real-world loco-manipulation tasks using a 27-DoF humanoid, with task-specific policies trained from 100 demonstrations per task. DQ-Flow achieves 61/80 strict successes (76.25\%), compared to 36/80 (45.00\%) for FM U-Net (Base) under the same control and execution settings. A matched $2\times2$ ablation shows complementary benefits from depth supervision and query conditioning, with their combination achieving the best overall performance. Experiments demonstrate reliable whole-body execution under asynchronous replanning across the evaluated real-world humanoid loco-manipulation tasks.

### Different Threats Leave Different Traces: Conformal Multi-Expert Detection of Adversarial Attacks on Detection Transformers
- arXiv 2612.01937v1 · v1 2026-12-01 14:42 UTC · cs.CV, cs.AI
- Authors: Amirhossein Nazeri, Pierluigi Pisu
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.01937
- arXiv comment: 32 pages
- Full text: data/fulltext/2612.01937.txt

> Whole-image perturbations and adversarial patches can make detection transformers, such as DETR and its high-performance successor DINO, miss or fabricate objects. We find that the two threats leave traces in different parts of the detector. Whole-image perturbations displace the decoder queries, whereas patch-induced shifts are near-orthogonal or opposite to them, so classifiers trained on whole-image attacks detect withheld patches poorly, although a patch remains visible as local texture in the backbone features. We therefore propose a detector built from experts that each operate where the attack leaves its trace. Scoring every decoder query, including the no-object queries, against a clean class-conditional density detects whole-image attacks without any attack data. A gated-attention set classifier (GASC) over the same queries detects whole-image attack families withheld from training at 0.970-0.983. For patches, a texture-anomaly expert compares backbone features with clean features, and a re-encoding expert measures how the output changes under JPEG re-encoding, both fitted on clean images only. Finally, our conformal multi-expert detector (CMED) fuses the experts and the GASC in one test with a preset clean false-alarm rate. On KITTI and BDD100K, CMED detects withheld patch families and unseen patch instances at 0.818-0.966 and 0.951-0.994 AUROC, respectively, and keeps whole-image detection at 0.967-0.986. On paired test images it outperforms the patch defenses PAD, NutNet and Jedi in every setting, and the diffusion-based EPS-AD on every patch setting. EPS-AD scores higher only on BDD100K perturbations of one grey level, at the cost of oversensitivity to random noise of the same budget; with noise as a second negative class, CMED is better in all six one-grey-level settings. CMED also detects attacks on DINO (0.947-0.954) with no attack generated on it.

### Supervise, Intervene, Improve: Interface Design for Human Oversight of Multiple Autonomous Robot Manipulators
- arXiv 2612.02316v1 · v1 2026-12-01 17:51 UTC · cs.RO, cs.HC
- Authors: Enes Ulas Dincer, Gokay Toga, Atilla Alp Yavuz, Alexandra Nick et al.
- Topics: Manipulation · score 6 · found via cs.HC
- Link: https://arxiv.org/abs/2612.02316
- arXiv comment: 11 pages, 10 figures. Project website: https://supervise-intervene-improve.github.io
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Selective intervention could enable one operator to support multiple autonomous manipulators while collecting demonstrations for policy learning. This requires scene understanding, effective corrections, and timely assistance, yet these requirements are rarely evaluated together. We present Supervise-Intervene-Improve, a risk-informed framework connecting supervision, corrective control, and intervention-data collection. Three independent studies with 72 participants compare Desktop-RGB, VR-RGB, and VR-PointCloud supervision; Kinesthetic Teaching, Motion Controller, and FACTR corrective control; and fleets of one to nine robots. As implemented, VR-PointCloud supported higher recovery and shorter corrections than both RGB interfaces. Kinesthetic Teaching achieved higher recovery than Motion Controller in the primary analysis, qualified by preparation costs and sensitivity checks. Larger fleets reduced coverage and delayed assistance; throughput increased descriptively without a detectable primary omnibus effect. Policies fine-tuned with intervention data achieved higher success rates than the base policies on both manipulation tasks. Together, these findings connect effective supervision and timely corrective assistance with subsequent policy improvement, providing a path toward closing the Supervise-Intervene-Improve loop.

### AETHON: Deterministic Pre-Inference Defense for LLM Prompt Injection
- arXiv 2612.02318v1 · v1 2026-12-01 17:52 UTC · cs.AI, cs.CL, cs.CR
- Authors: Leonardo Bruscagini de Lima, Jorge Valverde-Rebaza, Alexandre de Barros Barreto, Yuzo Iano
- Topics: Manipulation · score 6 · found via cs.AI, cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.02318
- arXiv comment: Accepted for publication in proceedings of the: \textit{Brazilian Technology Symposium} (BTSym 2026). Access the research repository: https://github.com/leobrusc/aethon_repo
- Full text: data/fulltext/2612.02318.txt

> Pre-inference defenses provide a lightweight and model-agnostic approach to mitigating prompt injection attacks in Large Language Model (LLM) applications. However, their practical reliability depends not only on detecting adversarial inputs, but also on preserving legitimate requests across heterogeneous data distributions. This paper investigates this challenge through AETHON, a deterministic pre-inference middleware combining rule-based detection with a calibrated TF-IDF/logistic-regression classifier. We extend the analysis of a previously reported experimental evaluation comprising 546 training prompts, 116 calibration prompts, and 7,064 external observations across four benchmarks, without introducing new model inference or experimental runs. Despite achieving an AUROC of 0.9515 on validation data, the detector exhibited substantial degradation under distribution shift, reaching an external macro AUROC of 0.5500. At the selected operating threshold, AETHON achieved a dataset-macro true-positive rate of 0.8098, accompanied by a false-positive rate of 0.6924. Moreover, 69.9% of benign NotInject prompts were incorrectly rejected, while the heuristic layer provided no additional detections beyond the supervised classifier. By distinguishing dataset-macro from pooled evaluation, examining the contribution of individual detection layers, and characterizing threshold-transfer failures, this study exposes critical limitations of conventional guardrail evaluation. The findings establish practical requirements for calibration governance, false-positive control, and reproducible security assessment, positioning AETHON as an efficient and auditable experimental framework while demonstrating why deployment readiness cannot be inferred from computational efficiency or in-domain detection performance alone.

### Scenario- and Value-Aware Model Scaling for Ad Ranking on Heterogeneous Traffic
- arXiv 2612.00834v1 · v1 2026-12-01 03:20 UTC · cs.IR, cs.LG
- Authors: Cuiwen Che, Wangbin Sun, Xiaolong Zhai, Xin Shi et al.
- Topics: Ads · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.00834
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Scaling up dense parameters has become an effective way to improve industrial ranking models. In advertising, however, a single ranking model often serves highly heterogeneous traffic: in Tencent's advertising system, over ten thousand ad slots span diverse platforms, scenarios, and media, and the top 20% of requests account for over 80% of revenue. Under such traffic, uniform scaling is both costly, because inference cost grows across all requests while incremental revenue concentrates in a few slots, and less effective, because weakly represented scenario signals are diluted as the model grows. We propose Moira, a framework that co-designs model expressiveness and inference-resource allocation. Its Multi-Scenario Mixer (MoMixer) injects scenario information at tokenization and into every block through scenario-aware gating and token prefixes, and sparsifies token mixing to keep sparse scenario features from being dominated. Moira jointly trains a full and a lite branch over a shared embedding table and routes each request by the commercial value of its ad slot, reserving the full branch's capacity for high-value requests while serving low-value traffic at low cost. Offline, MoMixer outperforms RankMixer and RankUp at comparable parameters and floating-point operations (FLOPs) and yields token representations of higher effective rank. Online, Moira scales the ranking model to 16.7 times the parameters of the production baseline while increasing total serving resources by only 11.7%, and a 12-day A/B test shows a 1.96% gain in overall gross merchandise value (GMV). Moira is now fully deployed in production.

### KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory
- arXiv 2612.01942v1 · v1 2026-12-01 14:44 UTC · cs.LG, cs.CL, cs.IR
- Authors: Lin Zhu, Jiahao Hui, Junxiu Chen, Xining Ran et al.
- Topics: Ads · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.01942
- arXiv comment: 22 pages, 11 figures. Project page: https://china10s.github.io/KuaFu-Credit-Reward-Penalty-Decoupling-and-Turn-Level-Differencing-for-Credit-Assignment/
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Advertising, recommendation, and commercial agents require reusable user understanding, yet implicit user behavior is noisy and fragmented. Lifelong user memory distills this behavior into traceable facts and incrementally aggregates them into structured memory objects. This is a long-horizon, multi-turn decision-making task. Conventional GRPO assigns a shared trajectory-level reward, obscuring individual turns' contributions, carrying over scores from inherited memory, and entangling quality with penalties. We propose KuaFu-Credit, a reward-penalty-decoupled framework for turn-level credit assignment through differencing. Each turn's advantage combines a trajectory-level baseline with separately normalized quality and penalty differences. Counterfactual differencing re-evaluates the previous turn's memory objects using the current turn's input, holding the evaluation input fixed to reduce contamination from inherited memory and noise from changing inputs. A penalty-weight curriculum counteracts collapse to empty memory output, while span credit further refines advantages at the memory-object level. Experiments on an SFT-tuned Qwen3.5-4B model ablate turn-level differencing, dual-axis decoupling, and the curriculum, and compare against ProxMO. The benefits depend strongly on task difficulty: KuaFu-Credit leads on moderately difficult tasks, while its curriculum variant overtakes it on longer tasks. Removing differencing or axis decoupling harms key-information retention on long trajectories. In downstream incremental evaluation, KuaFu-Credit improves over the SFT base model by 1.8 percentage points, rising to 3.0 points with the curriculum; removing axis decoupling instead reduces performance by 0.7 points. These results support structured credit assignment for long-horizon memory construction with dense rewards and no natural stage boundaries.

### GovernRAG: Governance of Retrieval and Response Generation
- arXiv 2612.02208v1 · v1 2026-12-01 16:55 UTC · cs.IR
- Authors: Madhav Sunil, Tasneem AS
- Topics: RAG (generic), Manipulation · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.02208
- arXiv comment: 18 pages, 5 numbered tables (Table 4 has two panels), 1 figure
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Industrial maintenance assistants use Retrieval-Augmented Generation (RAG) to answer questions from equipment manuals, standard operating procedures, inspection reports, and troubleshooting records. Access-aware retrieval, document versioning, evidence tracking, grounding checks, and abstention address individual failure modes, but do not jointly preserve the scope of a human deployment approval as sources and their derived indexes change. GovernRAG introduces a governance layer with two contracts. The Knowledge-Scope Contract records an immutable deployment snapshot of approved document and chunk identifiers, source-file hashes, logical index manifests, and retrieval settings. Dense and sparse retrieval are restricted to this snapshot before evidence reaches the reranker or language model. A source or index mismatch marks the contract stale and blocks inference until human reapproval. The Grounding Contract assesses evidence sufficiency, checks claims against retrieved context, allows one repair attempt, and otherwise abstains. We evaluated GovernRAG in a pilot comprising a ten-query poisoned-knowledge experiment and forty live requests across four retrieval configurations. Each unrestricted configuration (dense and hybrid) returned 9 out-of-scope chunks among 50 retrieved results and crossed the approved boundary in 6 of 10 live queries. No out-of-scope chunks were observed for human-scoped retrieval or GovernRAG. GovernRAG detected all five simulated fingerprint mutations. The heuristic verifier abstained on 4 of 8 answerable queries, reducing task success to 50.0%. The pilot supports the feasibility of approval-bound retrieval governance and identifies verifier quality as the main practical limitation.

### VMFSTREAM: An Online Memory for Story Discovery That Adapts to the News Stream at Two Time Scales
- arXiv 2612.02360v1 · v1 2026-12-01 18:14 UTC · cs.IR, cs.CL, cs.LG
- Authors: Manuel Couto
- Topics: Citation & source selection · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.02360
- arXiv comment: 13 pages, 3 figures, 5 tables, plus 6 pages of supplementary material (1 figure, 4 tables)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Online story discovery groups news articles into stories as they arrive. We present vmfstream, an online memory operating at two time scales: a one-time offline adaptation of its sentence encoder on the events of a disjoint year, and gradient-free updates of von Mises-Fisher nodes that accumulate and forget sufficient statistics with every incoming article. With one configuration chosen on a development stream and one run per test set, it reaches B-cubed F1 0.899, 0.861 and 0.877 on News14, WCEP18 and WCEP19, above SCStory and HRSTORY on every metric and test set, though with event labels SCStory does not use. It trains nothing on the stream: on one CPU thread it runs three times faster than SCStory on a GPU, with 1.3 MB of state against 260 to 480 MB. To remove the need for labelled development data, it can instead choose its granularity daily from the silhouette of its clusters, reaching the same level at over a hundred times the cost. With nothing trained, it beats every training-free baseline. LLM-generated node narrations let an LLM reader assign held-out articles at least as well as the human summary, though not significantly better than keywords, and 92% of their claims are entailed by the cited exemplars.

### EGBO: Execution-Grounded Blueprint Optimization via Reinforcement Learning for RAG
- arXiv 2612.01200v1 · v1 2026-12-01 07:43 UTC · cs.IR
- Authors: Yujun Lin, Pengfei Jiao, Dalin Zhang, Yuling Wang
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.01200
- arXiv comment: 11 pages, 5 figures, 2 tables. Accepted at WSDM 2027 (Main Track)
- Full text: data/fulltext/2612.01200.txt

> Retrieval-augmented generation (RAG) depends on effective use of retrieved evidence. Once evidence availability is fixed, how that evidence is organized becomes a distinct, reasoner-dependent optimization target. We hold retrieved evidence and the downstream reasoner fixed, optimizing only a compact planner that generates structured reasoning blueprints. Useful blueprints are non-unique, making single-reference supervision incomplete, while evaluating each rollout requires costly frozen-reasoner execution. We propose Execution-Grounded Blueprint Optimization (EGBO), an RL framework that decouples one-time execution calibration from repeated policy optimization. Before RL, an SFT-initialized planner samples candidate blueprints for each training question; the frozen reasoner executes each candidate once, and the realized utilities form a static, question-local cache. During RL, question-local similarity matching transfers these cached utilities to new rollouts as an execution-grounded proxy reward, combined with task and structure signals under standard GRPO. This design updates only the planner and requires no additional reasoner calls inside the policy-optimization loop. Across six QA datasets and two frozen reasoners, EGBO achieves the strongest aggregate performance among the evaluated RAG pipelines and improves macro-average EM and F1 over the strictly matched Base-GRPO control under both reasoners. Under controlled HotpotQA distractor injection, EGBO maintains higher answer accuracy and produces shorter complete planner outputs. At ten distractors, automatic reference-alignment diagnostics detect fewer positive distractor references for EGBO than Base-GRPO (0.86 vs. 2.33 per example), with high annotated support-chain retention (0.980 vs. 0.991). These observations concern complete blueprints, which include planner-generated answers as well as structured evidence.

### Beyond Global Top-k: Certified Soft Aggregation over Semantic Facets
- arXiv 2612.00507v1 · v1 2026-11-30 22:57 UTC · cs.IR, cs.DB
- Authors: Jiacheng Ding, Xiaofei Zhang
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.00507
- arXiv comment: 10 pages, 2 figures, 3 tables. Accepted to WSDM 2027 (Findings). Code: https://github.com/graphuofm/bruce/tree/wsdm27

> Search, recommendation and RAG applications increasingly ask aggregate questions of semantically retrieved content, such as the average rating of reviews about battery life per category. The standard pipeline answers them with one global top-k vector search followed by aggregation. We show that a single global ranked list is a poor plan for this query shape: it guarantees neither facet coverage nor bounded omitted weight. On a 1.35M-review catalogue with 33 categories, a top-100 retrieval answers only ten, because semantically similar items concentrate in few facets, not because the budget is small. Per-facet (grouped) retrieval repairs coverage and is our strongest baseline, but it still reports no error bound. We treat grouped relevance-weighted (softmax) aggregation as a database operator: per group a Nadaraya-Watson kernel regression estimator, evaluated with the max-shifted online softmax accumulator under exact predicates. We contribute (i) an overflow-safe mergeable execution with 40 bytes of state per facet, where plain SQL fails differently in two engines and PostgreSQL aborts on underflow even in the textbook max-shifted rewrite; (ii) incremental maintenance in which insertion and ordinary deletion are constant-time state updates, four to five orders of magnitude cheaper than recomputation, while deleting a facet's anchor costs one pass over that facet; and (iii) a deterministic per-facet error bound, the omitted softmax weight times the group's value range, with a plan that proposes a truncation from a sketch, verifies it against the true omitted mass, and repairs any facet that misses. Measured in our engine on three corpora (Amazon Reviews, StackExchange, IMDb), every delivered answer met its declared error budget. A row-count analysis assuming a score-ordered per-facet candidate generator shows the same bound could certify answers while reading 0.6-9.3% of the rows.

### Retrieval Fairness vs. Generation Fairness: An Analysis with Fair Ranking Data from NTCIR and TREC
- arXiv 2612.01339v1 · v1 2026-12-01 09:11 UTC · cs.IR
- Authors: Hanpei Fang, Sijie Tao, Tetsuya Sakai
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.01339
- arXiv comment: Accepted as a full paper at the 42nd ACM/SIGAPP Symposium On Applied Computing (ACM SAC 2027)

> Fairness in Information Retrieval (IR) is typically evaluated over retrieved rankings, but Retrieval-Augmented Generation (RAG) changes how retrieved information is ultimately presented to users. Recent work has shown that generation-stage fairness can differ from retrieval-stage fairness, yet it remains unclear whether fairness relationships among retrieval runs are preserved after generation. We study this question using participant runs from the NTCIR FairWeb-1/2 tasks and the TREC 2021/2022 Fair Ranking tracks. Using the Group Fairness and Relevance (GFR) framework, we measure group fairness (GF) at both the retrieval and generation stages across 14 open-source generators from five model families. Topics with higher retrieval-stage GF generally have higher generation-stage GF, but generation-stage GF is lower on average across all datasets. Moreover, generation can change the fairness-based ordering of retrieval runs, such that a run that is fairer at retrieval is not always fairer after generation. The retrieval--generation GF gap also varies with model size, but larger models do not consistently yield smaller gaps. These findings show that retrieval-stage fairness alone is insufficient to characterize the fairness of RAG outputs.

### D-ACR: Dialogue-Aware Context Retrieval for Long-Term Conversational Memory
- arXiv 2612.01976v1 · v1 2026-12-01 14:59 UTC · cs.AI, cs.IR
- Authors: Nayoung Choi, Jonathan Zhang, Jinho D. Choi
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.01976
- arXiv comment: Accepted to EACL 2027 Findings
- Full text: data/fulltext/2612.01976.txt

> AI assistants now accumulate conversation history spanning days, months, or years, making retrieval of past context essential for grounded responses. Users may seek specific details from prior interactions, either explicitly through history search or implicitly during ongoing conversations. Unlike typical document retrieval in RAG settings, dialogue history forms a coherent sequential discourse in which the meaning of an utterance depends on its surrounding context. Existing approaches construct dialogue retrieval units through segmentation, summarization, or hybrid memory construction, but these units are constructed offline and therefore cannot adapt to the information needs expressed by the current query. We propose D-ACR (Dialogue-Aware Context Retrieval), which dynamically identifies relevant segments at query time via KadaneDial, our adaptation of Kadane's maximum-subarray algorithm to the dialogue domain. Across four conversational memory benchmarks and four backbone LLMs, D-ACR achieves the highest retrieval hit and recall while retrieving fewer turns than other strong methods, and maintains stable performance regardless of the backbone LLM.

## Other new cs.IR papers, title only (16)
- Approximate Reverse Indexing for Ephemeral Content Retrieval — https://arxiv.org/abs/2612.00284
- LeanExplore Bench: A Benchmark for Lean 4 Declaration Search — https://arxiv.org/abs/2612.00494
- Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design — https://arxiv.org/abs/2612.00528
- SiftMax: Progressive MaxSim Reranking with Quantization Bounds for Multi-vector Retrieval — https://arxiv.org/abs/2612.00706
- Agent-R: Making More Evidence Matter in Agentic Multi-Path Recommendation — https://arxiv.org/abs/2612.01134
- Structure Diffusion Quantization: Learning Stable Coarse-to-Fine Semantic IDs for Generative Recommendation — https://arxiv.org/abs/2612.01219
- Yuanbao-Reranker v1.5: Joint Pruning of FFN Width, Attention Heads, and Layer — https://arxiv.org/abs/2612.01429
- Semantic IDs Are Interfaces: Stability-Constrained Evolution for Continual Generative Recommendation — https://arxiv.org/abs/2612.01572
- Aligning Where It Matters: Critical-Branch Preference Optimization for LLM-based Generative Recommendation — https://arxiv.org/abs/2612.01649
- BASIS: Bridging Hard and Soft Semantic IDs for Graph-based Recommendation — https://arxiv.org/abs/2612.01761
- Weighted Intra-Text Coherence as a Measure of Topic Models' Interpretability — https://arxiv.org/abs/2612.01863
- Constraint-Gated Recommendation for Patient-Oriented Health Recommender Systems: A Unified Formal Framework and a Simulation Study — https://arxiv.org/abs/2612.01939
- Personalized Query Suggestion via Reinforcement Learning with a Production Search Engine in the Loop — https://arxiv.org/abs/2612.02013
- Select Sentences, Not Reasoning Chains: Efficient Evidence Completion via Selective Feedback Retrieval — https://arxiv.org/abs/2612.02064
- Symbolic Category Entropy: A New Entropy Metric for Order-Sensitive Narrative Semantics — https://arxiv.org/abs/2612.02310
- OpenEmbed: A Family of Frontier Multimodal Embedding Models with Open Data, Code, and Weights — https://arxiv.org/abs/2612.02432

## Already listed on an earlier day, still inside the look-back window (72)
- LaunderBench: A Controlled Diagnostic of Provenance Use and Handoffs in LLM Research Agents — https://arxiv.org/abs/2611.38579 (score 14)
- Aligning Tool Descriptions and Implementations to Detect Prompt Injections in LLM Agents — https://arxiv.org/abs/2611.39112 (score 11)
- Video Harness: Evidence-Constrained Video Editing with Agentic Search — https://arxiv.org/abs/2611.39366 (score 10)
- How Harnesses Reshape Agentic Search: Training Stateless Large Reasoning Models for Stateful Search — https://arxiv.org/abs/2611.39796 (score 10)
- When Does Query Expansion Help Agent Memory? A Multi-Seed Study of Selective Expansion and Gate Reliability — https://arxiv.org/abs/2611.40323 (score 10)
- StreamDR: Benchmarking Deep Research on Streaming Video — https://arxiv.org/abs/2611.41405 (score 10)
- MExAS: Measuring Exhaustive Agentic Search — https://arxiv.org/abs/2611.41869 (score 10)
- SIRCA: Root Cause Attribution in LLM Agent Trajectories via Static Interventions — https://arxiv.org/abs/2611.38588 (score 8)
- Measuring Citations to Predatory Journals at Scale: Lessons from arXiv's 2025 BibTeX Files — https://arxiv.org/abs/2611.38953 (score 8)
- How Are Citations Wrong? A Taxonomy, Dataset, and LLM Analysis for Scientific Citation Misrepresentation — https://arxiv.org/abs/2611.38957 (score 8)
- Screen2Bench: From Screen Recordings to Faithful and Verifiable Computer-Use Benchmarks — https://arxiv.org/abs/2611.39246 (score 8)
- Does an LLM Need the Citation Sentence? A Field-Ablation Study of Zero- and Few-Shot Citation Intent Classification — https://arxiv.org/abs/2611.39517 (score 8)
- A Subgoal-driven RL Framework for Improving Long-Horizon Web Agents — https://arxiv.org/abs/2611.39550 (score 8)
- FACT: Feedback Attribution with Controlled Trajectories for Long-Horizon Artifact Agents — https://arxiv.org/abs/2611.39628 (score 8)
- Screenshots Are Not State: Transactional Verification and Compilation for GUI Agents — https://arxiv.org/abs/2611.39728 (score 8)
- Stress-Testing Visual Recognition and Reasoning in the Goldilocks Zone — https://arxiv.org/abs/2611.39918 (score 8)
- Finbot: From Payment Ambiguity to Evidence-Grounded Answers — https://arxiv.org/abs/2611.40576 (score 8)
- Do VLMs Answer Without Looking? Quantifying Language Prior Bias via Shapley Attribution — https://arxiv.org/abs/2611.40609 (score 8)
- Wattribution: Every Joule, Every Layer - Tracing and Predicting the Energy of Language Models — https://arxiv.org/abs/2611.40821 (score 8)
- Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation — https://arxiv.org/abs/2611.41116 (score 8)
- TutorialGUI: Towards Generalizable GUI Agents via Tutorial-Driven Skill Learning — https://arxiv.org/abs/2611.41263 (score 8)
- Flowsh: An Information Flow-Controlled Shell for AI Agents — https://arxiv.org/abs/2611.41839 (score 8)
- FastDC: Efficient Execution of Hallucination Detection and Correction for Large Language Models — https://arxiv.org/abs/2611.39311 (score 7)
- Scriptorium: An Agent Team That Writes the Paper, Checking Every Hand-off — https://arxiv.org/abs/2611.39546 (score 7)
- ANTIDOTE: A Defense Harness for Retrieval Diversification and Evidence Consolidation in Agentic Recommender Systems — https://arxiv.org/abs/2611.40294 (score 7)
- Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support — https://arxiv.org/abs/2611.41691 (score 7)
- Do AI Assistants Fetch Empty Pages More? A Pre-Specified Log Study of ChatGPT-User Fetches, Referred Visits and Index Crawls on a Long-Tail Site — https://arxiv.org/abs/2611.41860 (score 7)
- Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation — https://arxiv.org/abs/2611.31098 (score 6)
- SafeCasa: A Benchmark Dataset for Physical Safety in Household Robotic Manipulation — https://arxiv.org/abs/2611.38430 (score 6)
- Robo3D-VLM: Grounding Embodied Reasoning in 3D for Robotic Manipulation — https://arxiv.org/abs/2611.38702 (score 6)
- GapAttack: Beyond Target Alignment in Multi-Modal Adversarial Attacks — https://arxiv.org/abs/2611.39045 (score 6)
- VeloLoop: Mixture-of-Loops Observation Encoders for Flow-Matching Manipulation Policies — https://arxiv.org/abs/2611.39287 (score 6)
- Plausible but Ungrounded: Etiology, Detection, and Verification Limits of LLM Hallucination — https://arxiv.org/abs/2611.39468 (score 6)
- GUIDER 2.0: Switch-Aware Human Intent Inference for Mobile Manipulation — https://arxiv.org/abs/2611.39597 (score 6)
- One Offset, Many Models: A Weight-Space Audit of Decision Models — https://arxiv.org/abs/2611.39674 (score 6)
- Where to Look and at What Precision: Action-Conditioned Visual Allocation for Robot Manipulation — https://arxiv.org/abs/2611.39803 (score 6)
- Point-and-Shoot Targeting for Efficient Neurosurgical Trajectory Planning in Mobile Augmented Reality — https://arxiv.org/abs/2611.39957 (score 6)
- Poisoning the Evidence: Document and Data Attacks on LLM-driven Retrieval-Assisted Analytical Process-Property Model Generation — https://arxiv.org/abs/2611.40001 (score 6)
- Harness^2: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation — https://arxiv.org/abs/2611.41846 (score 6)
- Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation — https://arxiv.org/abs/2611.40348 (score 6)
- SieveVL: A Sub-Billion Dual-Granularity Evidence Reranker and Localizer for Multimodal Retrieval-Augmented Generation — https://arxiv.org/abs/2611.40413 (score 6)
- RoboMATCH: Monitoring-Augmented Task and Control Hierarchy for Adaptive Multi-Timescale Coordination in Generalist Robot Manipulation — https://arxiv.org/abs/2611.40428 (score 6)
- Toward Robust, Contact-aware, and Autonomous Humanoid Loco-manipulation — https://arxiv.org/abs/2611.40646 (score 6)
- MIKASA-Robo-MMM: Evaluating Memory in Mobile Manipulation — https://arxiv.org/abs/2611.41642 (score 6)
- Toryx Stratum: Evidence Selection for Local Multi-Document QA — https://arxiv.org/abs/2611.39207 (score 4)
- The Revision Is the Evidence: Evolution-Aware Retrieval for Auditing 5G Security Standards — https://arxiv.org/abs/2611.39386 (score 4)
- OmniPreRank: Progressive Computation Reuse for Pre-Ranking as a Step towards Unified Ranking — https://arxiv.org/abs/2611.40289 (score 4)
- Trust Matters: Unbiased Interleaving for Ranker Selection Under User Trust Bias — https://arxiv.org/abs/2611.41307 (score 4)
- Adaptive Temporal Retrieval for Time-Sensitive Question Answering — https://arxiv.org/abs/2611.39979 (score 1)
- Adapting Graph Construction with Learned Matrices for Cross-Modal Vector Search — https://arxiv.org/abs/2611.40712 (score 1)
- A Multi-Layer Reference-Free Completeness Framework for Retrieval Tuning in ESG KPI Extraction — https://arxiv.org/abs/2611.41053 (score 1)
- Ledger: Learned Budget Allocation For Approximate Nearest Neighbor Search — https://arxiv.org/abs/2611.41192 (score 1)
