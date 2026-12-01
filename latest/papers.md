# Paper candidates — 2026-12-01 (IST)

Generated 2026-12-01 16:34 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 35 new topic matches · 23 other new cs.IR · 34 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (35), highest score first

### LaunderBench: A Controlled Diagnostic of Provenance Use and Handoffs in LLM Research Agents
- arXiv 2611.38579v1 · v1 2026-11-28 06:47 UTC · cs.AI, cs.CL
- Authors: Jiajun Jiao, Bowen Liao, Mingqian Sun
- Topics: Citation & source selection, Query fan-out · score 14 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2611.38579
- arXiv comment: Accepted to EACL 2027 (main conference). 28 pages, 4 figures, 18 tables. Code and data: https://github.com/Jiajun-Jiao/launderbench
- Full text: data/fulltext/2611.38579.txt

> Retrieved pages can echo one claim in different words while ultimately depending on a single weak origin. We isolate the retrieved-answering step of LLM research agents and test whether it treats such echoes as corroboration, a failure we call source-dependence citation laundering. To measure it, we introduce LaunderBench: 100 weak-origin scenarios on fictional entities across 20 domains, and 96 matched controls with independent primary records. On twelve models: (a) When every page is written in the same neutral way and only the citation edges vary, GPT-5.5, o3, and Claude Opus alone treat one shared origin sharply differently from two independent ones, while Claude Haiku and Sonnet launder most of the shared-origin cases. (b) On the 100 weak-origin scenarios, laundering spans 29-96% across seven OpenAI, Google, and open-weight models, but 0-5% for GPT-5.5, o3, Opus, Haiku, and Sonnet. These five near-zero models accept 79-100% of the controls, so their restraint reflects discrimination, not blanket caution. As (a) shows, the near-zero rates of Haiku and Sonnet only track how the origin is written, not the edges. (c) Identifying provenance does not mean using it when answering: handing the heaviest launderer the citation graph still leaves 22 of 30 scenarios laundered, while handing it the provenance verdict leaves none. (d) We therefore propose an explicit handoff: an upstream model identifies the provenance once, and the answering model needs only a briefing and that verdict, not the pages. With a correct verdict carried as a JSON field or a templated sentence, the four OpenAI launderers launder none of 400 weak-origin claims and accept all 384 controls. We release the scenarios, generators, diagnostics, and handoff protocol.

### Where Should the Vectors Live? Locality-Aware Retrieval for RAG on Geo-Distributed SQL
- arXiv 2611.38297v1 · v1 2026-11-27 21:32 UTC · cs.DB, cs.DC, cs.IR
- Authors: Sharath Chandra Kampili, Abhilash Rao Mesala, Ramakrishna Kommineni
- Topics: GEO/AEO, RAG (generic) · score 12 · found via cs.IR
- Link: https://arxiv.org/abs/2611.38297
- arXiv comment: Accepted for publication in the 2026 International Conference on Artificial Intelligence Centric Systems, Services, and Applications (AISSA). 9 pages, 4 figures, 5 tables. (c) 2026 IEEE. Personal use of this material is permitted. Permission from IEEE must be obtained for all other uses
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Enterprise retrieval-augmented generation (RAG) increasingly runs vector search inside geo-distributed SQL databases, where the corpus is fresh, transactional, and subject to data-residency rules. Where the vectors live relative to their users then decides retrieval latency, freshness, and compliance. We compare five placement strategies on a three-region deployment of a commercially available geo-distributed SQL database with emulated wide-area latency and its native vector index: a centralized table, follower reads, a global table, and home-region partitioning searched globally or locally. The workload is 20,963 SQuAD passages with real questions. Approximate nearest neighbor search amplifies network distance: a remote top-10 query costs 4.2 round trips beyond its local cost, so medians span 6.4 ms to over 700 ms (112x) across strategies that differ only in placement. Local strategies pay elsewhere, in staleness, write latency, or missed answers. We propose LARR, a locality-aware retrieval router that searches the home partition first and escalates to a cross-region fan-out only when the best local distance exceeds a calibrated threshold. With 90% of questions issued from the answer's home region, LARR matches the fan-out's hit@10 (70.7% vs. 70.5%; 95% CI of the difference [-1.4, +1.9] points) at 5.9x lower mean latency. The result holds live on held-out questions, with production-style three-node-per-region replication, and on three real cloud regions (6.1x). With a second, transformer-based embedding model, LARR matches the fan-out at 3.5x lower latency, and its throughput advantage persists under concurrent load. A replicated centroid sketch (LARR-S) sharpens escalation when locality is weaker. We also report a pitfall with partitioned vector indexes.

### Aligning Tool Descriptions and Implementations to Detect Prompt Injections in LLM Agents
- arXiv 2611.39112v1 · v1 2026-11-28 21:31 UTC · cs.CR
- Authors: Johnny Song, Shih-Chieh Dai, Guanhong Tao
- Topics: GEO/AEO, Manipulation · score 11 · found via cs.CR
- Link: https://arxiv.org/abs/2611.39112
- Full text: data/fulltext/2611.39112.txt

> Tool-integrated large language model (LLM) agents enable functionalities such as accessing information, managing databases, and sending emails. Because many third-party tools come from untrusted online sources, attackers can exploit tool interactions to launch prompt injection attacks via tools, potentially causing harm through harmful code execution. In this work, we propose a defense that detects prompt injection attacks by comparing tool descriptions with summaries of their corresponding code. To evaluate our approach, we constructed a dataset of 503 tool examples, consisting of 377 prompt injected and 126 benign tools collected and adapted from open-source repositories and existing benchmarks. We evaluate our method across five LLMs and compared its performance against existing prompt injection defenses such as PromptArmor, DataSentinel, LLM-Based Detection, and Perplexity Filter. The experimental results show that our method achieves an overall detection accuracy of 93.8\%. This work highlights the potential benefits of implementing a description and implementation consistency verification as an additional security mechanism for LLM agents in a tool-integrated environment.

### Video Harness: Evidence-Constrained Video Editing with Agentic Search
- arXiv 2611.39366v1 · v1 2026-11-29 05:49 UTC · cs.AI
- Authors: Zhiteng Zheng, Xiangyu Yue
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2611.39366
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> An informative video needs both a well-informed narrative and footage that can carry it. We propose Video Harness, an agent framework that combines adaptive agentic search with narration-first planning. Its central idea is to establish what the video should communicate before selecting what it should show. Multi-step search supplies source-grounded knowledge when research offers a clear benefit, and the complete narration script N is written before footage acquisition. The script becomes a blueprint for global shot assignment, where visual support, measured narration timing, and footage-reuse constraints jointly determine the edit. Capacity and conflict diagnostics guide targeted footage retrieval and targeted script revision to satisfy narrative and timing requirements. Evaluated against four systems on shared prompts, Video Harness achieves the highest overall automated score. Across prompts spanning five content-oriented prompt types, Video Harness outperforms Crayotter, the strongest baseline, by 18.24 points in mean prompt fulfillment. In the paired search-on/off comparisons, enabling search improves the mean score by 7.62 points, with a 29.05-point gain on news prompts.

### How Harnesses Reshape Agentic Search: Training Stateless Large Reasoning Models for Stateful Search
- arXiv 2611.39796v1 · v1 2026-11-29 15:52 UTC · cs.AI
- Authors: Jiayuan Wang, Kaikai Wang, Weijun Huang, Jingkai Shao et al.
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2611.39796
- Full text: data/fulltext/2611.39796.txt

> Agentic search requires reasoning over evidence accumulated across interactions, yet the underlying language model is stateless across invocations. Existing approaches typically bridge this gap by carrying interaction histories across turns and applying post-training techniques. However, growing contexts can obscure earlier evidence and force the model to reconstruct search progress at each decision. Moreover, when supervision relies solely on final outcomes, training provides limited corrective feedback, leaving intermediate errors unaddressed and potentially reinforcing flawed reasoning or redundant actions. We introduce H-Search, a framework that addresses these challenges through the joint design of a stateful search harness and decision-level policy training. H-Search organizes multi-turn search into self-contained decisions: each model invocation conditions on the current structured state, with cross-turn dependencies preserved through explicit state transitions. This separation makes the same state-conditioned decision the basic unit of both search execution and policy supervision. To train within this structure, we develop harness-grounded on-policy self-distillation, where a frozen copy of the initial model uses privileged information about evidence coverage and termination readiness to provide dense token-level guidance along student-generated trajectories. The resulting policy operates within the same harness at inference without privileged information or teacher access. Across five open-domain benchmarks over Wikipedia, H-Search with a 27B backbone achieves 79.8% average recall, outperforming the evaluated same-backbone baselines by at least 11.2 percentage points. These results demonstrate the potential of coupling explicit search-state management with supervision at the level of individual decisions.

### When Does Query Expansion Help Agent Memory? A Multi-Seed Study of Selective Expansion and Gate Reliability
- arXiv 2611.40323v1 · v1 2026-11-30 03:03 UTC · cs.AI, cs.IR
- Authors: Salomon Diei
- Topics: Query fan-out · score 10 · found via cs.AI, cs.IR
- Link: https://arxiv.org/abs/2611.40323
- arXiv comment: 9 pages, 5 figures. An earlier version was presented at NAFSIK 2026
- Full text: data/fulltext/2611.40323.txt

> Long-horizon software agents store execution traces and later retrieve them with natural-language questions, so the query and the memory are written in different "languages". LLM query expansion can bridge this gap, but it costs generation on every query. We study Selective Query-Side Expansion (SQE), which expands a query with hypothetical execution traces and paraphrases only when the top-1 dense retrieval score is low, then fuses all rankings with Reciprocal Rank Fusion. Across 8 resampled memory stores with rebuilt indices (4,000 queries over SWE-smith agent steps), SQE reaches 69.4% Recall@5 while expanding 48% of queries; in a token-measured rerun it uses 55% fewer LLM tokens than always-on expansion. The observed gain over dense retrieval is 0.9 Recall@5 points (95% CI [+0.1, +1.7], Holm-adjusted p=0.092). Recall@1 drops, and the fixed top-1 gate shows no reliable gain over random selection at a similar budget. In an oracle analysis, expansion helps only 5.3% of queries and hurts 4.2%, so a perfect gate for this policy gains at most 5.3 points. We release the memory stores, per-method summaries, and analysis scripts.

### StreamDR: Benchmarking Deep Research on Streaming Video
- arXiv 2611.41405v1 · v1 2026-11-30 15:31 UTC · cs.CV, cs.AI
- Authors: Duowen Chen, Xudong Xie, Teng Yihua, Jihao Wu et al.
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2611.41405
- arXiv comment: Project repository at https://github.com/DuowenC/StreamDR
- Full text: data/fulltext/2611.41405.txt

> Multimodal deep research has progressed from images to offline videos, with the complete visual input before a question is asked. Instead, a deployed assistant typically sees a stream. The moment of asking then decides what evidence is available and when to answer. Existing streaming benchmarks take answers from the video itself or define search in a naive setting, leaving deep research on streaming videos underexplored. To this end, we propose StreamDR, to our knowledge the first benchmark designed for streaming deep research, requiring both the stream and external knowledge across 522 videos, 1,029 trigger points. We define four scenarios by the timing between the evidence and request: (1) Backward Grounding: locate past entities, actions, or easily overlooked regions in time and / or space, then answer with searched knowledge; (2) Forward Triggering: give a knowledge-grounded response, once or continually, whenever future targets meet a standing instruction; (3) Cross-Time Tracking: research an in-view target once later clues are enough, or new targets given the stream history; (4) Unanswerable: report that the clues are insufficient to answer even with deep research. We also propose StreamDR-Live, an architecture where a model keeps watching the stream while conducting research. We evaluate eight turn-based MLLMs and streaming video models, scoring both the correctness and timing of every expected response.

### MExAS: Measuring Exhaustive Agentic Search
- arXiv 2611.41869v1 · v1 2026-11-30 18:48 UTC · cs.AI, cs.IR
- Authors: Lyuxin David Zhang, Dan Roth, Tomer Wolfson
- Topics: Query fan-out · score 10 · found via cs.AI, cs.IR
- Link: https://arxiv.org/abs/2611.41869
- arXiv comment: Pre-print version
- Full text: data/fulltext/2611.41869.txt

> Language model-powered agents have become a popular approach to querying document corpora, providing users with easy access to vast amounts of data. However, prior work on agentic search has largely overlooked the problem of exhaustive search: identifying every relevant answer within a large-scale corpus. This setting is particularly important in high-stakes domains such as law and medicine, where failing to retrieve even a single relevant legal case or treatment option can have serious consequences. To address this gap, we introduce MExAS, a benchmark for systematically evaluating the exhaustive search capabilities of agents. MExAS introduces exhaustive search tasks over 10 corpora in fact-checking, programming, law, and medicine. Using MExAS, we evaluate the performance of frontier search agents built with the Codex and Claude Code harnesses. Our results show that all agents struggle on exhaustive search tasks, with the top performing Opus 5.5 reaching just 64.4% F1. Importantly, our analysis reveals misleading behavior, as Codex agents rarely acknowledge that their results may be incomplete even when reviewing less than 50% of the corpus. These findings underscore the limitations of existing agents in tackling exhaustive search tasks. Our codebase and data are publicly available at: https://huggingface.co/datasets/CogComp/MExAS

### SIRCA: Root Cause Attribution in LLM Agent Trajectories via Static Interventions
- arXiv 2611.38588v1 · v1 2026-11-28 06:57 UTC · cs.AI
- Authors: Kun Jiang, Han Lin, Xingyu Liao, Guang Yang et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2611.38588
- Full text: data/fulltext/2611.38588.txt

> Identifying the root causes of failures in large language model (LLM) agents is difficult because errors may propagate across multiple trajectory steps, thereby obscuring their true origins. User feedback can often point to specific problems in agent behavior, providing direct evidence for tracing error origins. To this end, we propose Static Intervention for Root Cause Attribution (SIRCA), a method that leverages user feedback to localize root causes in agent trajectories without replaying agent execution. SIRCA uses negative user feedback as an attribution anchor, constructing an attribution graph to model error origins and their propagation processes. For trajectories without negative user feedback, it instead constructs alternative anchors from task failure information. SIRCA then determines the final root causes through LLM-based evaluation of static intervention repair proposals. On the Algorithm Generated (AG) and Hand Crafted (HC) datasets of Who&When, SIRCA achieves relative improvements of 36.59% and 13.51%, respectively, in root cause localization accuracy over the strongest baseline on each dataset. On the multi root cause wireless agent dataset with user feedback, SIRCA improves trajectory averaged F1 and recall by 9.58% and 32.52%, respectively, relative to the strongest baseline. In addition, we release the wireless agent dataset and the SIRCA source code to support future research.

### Measuring Citations to Predatory Journals at Scale: Lessons from arXiv's 2025 BibTeX Files
- arXiv 2611.38953v1 · v1 2026-11-28 16:18 UTC · cs.DL, cs.CY
- Authors: Andreas Florath
- Topics: Citation & source selection · score 8 · found via cs.CY
- Link: https://arxiv.org/abs/2611.38953
- arXiv comment: 22 pages, 11 tables. Submitted to Scientometrics (Springer Nature), under review
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Citations to predatory journals have been studied for several years. This study measures them in the BibTeX files of arXiv submissions from 2025. We run the open-source tool Aletheia-Probe on the .bib files of 167,727 submissions and compare the cited references with lists of suspected predatory journals. Of 8.7 million cited entries, 0.068% match at least one such list (the broad estimate), and 0.051% of the 4.3 million entries with a confident venue match receive the tool's strict predatory verdict. 1.15% of the submissions with a cited entry cite at least one reference with this verdict. These figures are operational estimates, not validated bounds. Three methodological findings may matter for similar studies. First, the lists disagree: the share of a list's matches that yield a predatory verdict when the list itself is ignored ranges from 98.0% to 0%. Second, matching venues by name alone can attribute evidence to an unrelated venue; an identity audit found this for 19.6% of the references first labeled strict-predatory. The strict figure above is corrected for this; the broad figure is an upper estimate. Third, raw BibTeX counts overstate real reference lists, because some authors bundle whole reference databases.

### How Are Citations Wrong? A Taxonomy, Dataset, and LLM Analysis for Scientific Citation Misrepresentation
- arXiv 2611.38957v1 · v1 2026-11-28 16:28 UTC · cs.CL, cs.DL
- Authors: Qinyue Liu, Yongxin Zhou, François Portet, Cyril Labbé
- Topics: Citation & source selection · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2611.38957
- Full text: data/fulltext/2611.38957.txt

> Citations are important in scientific communication, yet they are frequently misused, either by distorting real sources or by fabricating nonexistent ones. Existing work lacks both a finegrained taxonomy of incorrect citations and resources for explanation annotation. To fill this gap, we introduce VeriCite, comprising a taxonomy of incorrect citations, a manually annotated dataset of 1,453 citations, and a benchmark for fine-grained citation verification. Our taxonomy defines nine distinct citation-error categories plus a Correct label. Each incorrect citation is annotated with both an error category and a researcher-written explanation, supporting future work on explainable detection. We benchmark eight LLMs spanning open-weight and closed-source paradigms, three parameter scales, and both thinking and no-thinking modes. Our analysis yields four findings: (i) open-weight and closed-source models perform comparably at the frontier, (ii) the benefit of thinking appears to be task-dependent, averaging +13.0 macro-F1 on the ten-way taxonomy but only +1.4 when the ten-way taxonomy is reduced post hoc to a binary correct/incorrect decision, (iii) model scaling behavior is metric and mode dependent rather than universally beneficial, and (iv) error categories requiring semantic understanding remain the hardest across all models, and are also where thinking yields its largest gains. We release the taxonomy, the annotated dataset, the benchmark, and all evaluation scripts to support future work on citation verification and explainable citation verification.

### Screen2Bench: From Screen Recordings to Faithful and Verifiable Computer-Use Benchmarks
- arXiv 2611.39246v1 · v1 2026-11-29 02:22 UTC · cs.MA, cs.AI, cs.SE
- Authors: Yash Maheshwari, Kaustubh D. Dhole, Suhana Bedi, Nigam H. Shah
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2611.39246
- Full text: data/fulltext/2611.39246.txt

> Evaluating computer-use agents in realistic environments is challenging, particularly in healthcare, where access to proprietary applications is often restricted. Screen recordings offer a practical alternative for constructing computer-use benchmarks without direct access to these applications. We present Screen2Bench, a multi-agent orchestrator implemented as a Claude Code plugin that automatically constructs computer-use benchmarks from screen recordings by reconstructing interactive environments and generating evaluation tasks with executable verifiers. Screen2Bench coordinates specialized agents to reconstruct recorded interfaces, independently assess their fidelity, and validate task verifiers against correct and incorrect task executions. To systematically assess the quality of the resulting benchmarks, we evaluate environment fidelity and task quality using multiple metrics and introduce two measures: task preference, which assesses how well generated tasks cover and evaluate recorded workflows, and check strength, inspired by mutation testing in software engineering, which quantifies the extent to which task verifiers detect incorrectly entered values. We evaluate our approach across three simulated healthcare applications by comparing Claude Code with and without the plugin under matched conditions, using identical screen recordings, base models (Claude Opus 5.5, Claude Sonnet 5.5, or Claude Haiku 5.5), and model effort levels. With Claude Opus 5.5, Screen2Bench wins 71 of 72 metric-level comparisons, including all comparisons on environment fidelity, with one tie and no losses. It wins 67 of 72 with Claude Sonnet 5.5 and 64 of 72 with Claude Haiku 5.5. These findings demonstrate the potential of reconstructing interactive environments and verifiable evaluation tasks from screen recordings to support scalable and reproducible benchmarking of computer-use agents.

### Does an LLM Need the Citation Sentence? A Field-Ablation Study of Zero- and Few-Shot Citation Intent Classification
- arXiv 2611.39517v1 · v1 2026-11-29 10:19 UTC · cs.DL, cs.CL
- Authors: Davi A. Bezerra, Diego R. Amancio
- Topics: Citation & source selection · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2611.39517
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Citation intent classification, labeling why a paper cites another, is usually solved by fine-tuning an encoder on the inline citation sentence. We ask what a zero- or few-shot large language model (LLM) actually needs to perform this task, and what prompting costs relative to supervised classification. Eight open-weight LLMs (8B--20B parameters) are evaluated on ACL-ARC (six classes) and SciCite (three classes) under a field-ablation design: four prompt-content variants (citation sentence only; sentence plus abstracts and author lists; abstracts only; author lists only), two prompt styles, and zero- to six-shot conditions, scored on a fixed comparable sample of 92 ACL-ARC and 1,466 SciCite test rows with paired bootstrap tests (10,000 resamples). Withholding the citation sentence is uniformly damaging: in all eight models on both datasets the better text-based variant beats the better metadata-only variant, and author lists alone reach only 0.09--0.35 macro-F1. Appending metadata to the sentence helps inconsistently and significantly hurts on SciCite at three-shot. A prompt with explicit label definitions significantly improves three-shot SciCite macro-F1 ($+0.095$ and $+0.028$ for the two models tested). Reasoning-mode models gain no accuracy and cost 22--653$\times$ the per-request latency of direct-answer models. Fine-tuned SciBERT and SPECTER classifiers (0.70 and 0.85 macro-F1 versus 0.62 and 0.76 for the best prompt) beat every prompted configuration; frozen-encoder baselines do not reliably do so. Metadata-only accuracy does not track the cited paper's citation count (Spearman $|ρ|\le0.04$), giving no evidence of an author-fame memorization shortcut. The results argue against metadata-only pipelines and reasoning-oriented models for this task, and cast prompting as a fallback when no labeled data exists.

### A Subgoal-driven RL Framework for Improving Long-Horizon Web Agents
- arXiv 2611.39550v1 · v1 2026-11-29 11:09 UTC · cs.AI
- Authors: Taiyi Wang, Sian Gooding, Florian Hartmann, Oriana Riva et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2611.39550
- arXiv comment: 36 pages
- Full text: data/fulltext/2611.39550.txt

> Large language model (LLM)-based agents have emerged as powerful autonomous controllers for digital environments, spanning mobile interfaces, operating systems, and web browsers. Web navigation, for example, demands handling dynamic content and long action sequences, making it a particularly complex task. Existing LLM-backed agents exhibit weakened long-horizon planning abilities during RL fine-tuning, where sparse and delayed rewards from terminal Outcome Reward Models (ORMs) make it difficult for agents to identify the actions that lead to success, preventing them from sustaining coherent reasoning over extended tasks. We address this with two contributions: (1) a validated subgoal generation procedure that produces reliable, monotonically calibrated progress signals between the initial state and the terminal ORM reward; and (2) MiRA (Milestoning your Reinforcement Learning Enhanced Agent), an RL training framework using dense, milestone-based reward signals via a learned potential critic. Starting from the open Gemma3-12B base (6.4%), MiRA enables the agent to reach 43.0% on the WebArena-Lite benchmark. This performance surpasses proprietary systems such as GPT-4-Turbo (17.6%) and GPT-4o (13.9%), as well as the previous open-model state of the art, WebRL (38.8%). Our findings demonstrate that milestone-based reward shaping significantly boosts an agent's long-horizon abilities, paving the way for more robust, general-purpose autonomous systems.

### FACT: Feedback Attribution with Controlled Trajectories for Long-Horizon Artifact Agents
- arXiv 2611.39628v1 · v1 2026-11-29 12:39 UTC · cs.LG, cs.AI
- Authors: Lecheng Yan, Jianze Lin, Ben Pan, Ruizhe Li et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2611.39628
- arXiv comment: preprint, 26 pages
- Full text: data/fulltext/2611.39628.txt

> Long-horizon artifact agents transform persistent environments through many interdependent tool actions before receiving feedback on the completed artifact. This delayed and often subjective feedback makes it difficult to determine which earlier decisions improved the outcome and to turn that evidence into reliable policy updates. PPO and group-relative policy optimization methods such as GRPO assign rollout-level or group-relative advantages to sampled sequences; delayed terminal feedback and stochastic tool execution leave action-level credit unresolved. We therefore introduce FACT, a critic-based PPO formulation that defines action credit by the expected effect of a committed action on terminal preference. FACT executes alternative actions from the same restored workspace and continues each branch under a shared policy, yielding matched long-horizon comparisons. These comparisons supervise an action-conditioned transition critic for ordinary rollouts, while held-out interventions calibrate the resulting updates. We further introduce LongEditBench, a source-grounded benchmark for long-horizon video editing and contextual revision under follow-up user feedback. Experiments show that FACT improves completion-adjusted artifact quality and contextual revision, while controlled evaluations demonstrate more faithful action attribution. Consistent gains across transfer benchmarks further validate its effectiveness across persistent artifact environments.

### Screenshots Are Not State: Transactional Verification and Compilation for GUI Agents
- arXiv 2611.39728v1 · v1 2026-11-29 14:48 UTC · cs.AI, cs.HC, cs.SE
- Authors: Richard Abrich
- Topics: Agents · score 8 · found via cs.AI, cs.HC
- Link: https://arxiv.org/abs/2611.39728
- arXiv comment: 14 pages, 3 figures, 10 tables
- Full text: data/fulltext/2611.39728.txt

> GUI agents still fail silently on multi-step enterprise tasks, reporting completion when a form was never submitted, a required tab or file was missed, a record was duplicated after a crash, or a policy was violated. Adding a vision-language critic before every step backfires for two structural reasons: small per-step false-positive rates compound exponentially with horizon length, and a single active-pane screenshot cannot observe off-screen tabs, closed folders, background files, or prior writes committed before a crash. We introduce CommitJIT, a runtime wrapper that moves verification from every visual step to state-mutating and policy boundaries (K << T). CommitJIT combines fast deterministic before-commit provenance, policy, and write-ahead saga logging with a graded post-write verification ladder, chrome-normalized local 4B visual checks with regime-matched calibration, and verified replay compilation that repairs across UI upgrades inside a stripped structural twin with zero raw field-value egress. Across six external benchmarks, open-source chaos suites (EnterpriseSessionBench, DesktopChaosBench, ExtraDup), and real Docker upgrades, CommitJIT cuts HealthAdminBench Silent Error Rate (SER) from 61.5% to 1.9% (N=52, p=9.3e-10) and from 62.0% to 2.0% on 50 held-out appeals tasks with 10 demos (p=1.9e-9); cuts 3-app ST-WebAgentBench SER from 95.5% to 27.3% (N=44, p=1.9e-9); eliminates duplicate writes across 64 multi-fault episodes (29.7% -> 0.0%, p=4.0e-6) and SIGKILL crashes across two model generations; lifts unseen-app OSWorld-Verified detection to 0.7905 AUROC at 6.9% FPR (N=160); and reaches 93.3% autonomous and 100.0% zero-egress survival across 60 Docker upgrades (0.0% SER). We also map three limits: unwritten clinic rules, ~45% non-visual desktop errors on pure pixels, and 40/105 H.264 RDP jitter false stops despite 0/105 wrong writes.

### Stress-Testing Visual Recognition and Reasoning in the Goldilocks Zone
- arXiv 2611.39918v1 · v1 2026-11-29 17:45 UTC · cs.CV, cs.AI
- Authors: Naren Sivakumar, Frank Ferraro, Tejas Gokhale
- Topics: GEO/AEO, Manipulation · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2611.39918
- arXiv comment: Under Review at CVPR 2027
- Full text: data/fulltext/2611.39918.txt

> Evaluation of model robustness operates at two extremes: robustness to small perturbations such as imperceptible adversarial attacks or corruptions and out-of-distribution generalization under large dataset-level shifts. We propose a new paradigm -- the ``Goldilocks Zone'' -- that operates between these extremes. Our method starts with test images from existing benchmark datasets, distills them into their core semantics using captioning, and searches for caption perturbations within a perplexity range as a proxy for linguistic plausibility. Using text-to-image generators with these optimally perturbed captions as input, we obtain new datasets containing challenging images to stress-test vision models. By bootstrapping previous edits and compounding additional edits, our approach allows generation of stress-test datasets at multiple depths, thus posing increasing difficulty for downstream models. Comprehensive experiments demonstrate the challenge posed by our automatically constructed stress-tests on visual recognition and reasoning tasks. State-of-the-art models struggle on the Goldilocks stress-tests, with their accuracy of vision models decreasing by $\sim45\%$ on image classification and that of vision-language models by $\sim23\%$ on visual question answering.

### Finbot: From Payment Ambiguity to Evidence-Grounded Answers
- arXiv 2611.40576v1 · v1 2026-11-30 07:02 UTC · cs.AI, cs.CL, cs.CR
- Authors: Sandip Nandi, Apurba Bose, Aishwarya Bose, Soovadeep Bakshi
- Topics: Citation & source selection · score 8 · found via cs.AI, cs.CL, cs.CR
- Link: https://arxiv.org/abs/2611.40576
- arXiv comment: 9 pages, 2 figures, 6 tables. Submitted to NAACL 2027 System Demonstrations. Code and data: https://github.com/soovadeep/finbot-demo
- Full text: data/fulltext/2611.40576.txt

> Payment-support conversations combine incomplete descriptions with questions about payment outcomes, decline reasons and policies. We present Finbot, an open-source, read-only assistant whose architecture preserves record identity and the financial role of each claim across clarification, retrieval, explanation, verification and recovery. Its conversation view handles uncertain details, conflicting selections and corrections; a complementary inspector covers declines, unknown outcomes, record comparisons and cited policies. Reviewers inspect claim-to-field traces and inject faults to observe repair, fallback or refusal. In a simulated clarification component study with eight candidate records, confirmation keeps wrong-record selections at 2-4%, versus 21-26% when acting on the top guess. In 60 authored development tests, financial-role checks flag every value-preserving corruption, versus 12 with record binding alone. In two small controlled audits, quoting the cited policy after a failed repair cuts refusals on 30 live Llama cases from 13 to 4 with no wrong answer under two labellers, and on 60 public-question tasks, unblinded AI labels rise from 23/60 to 50/60 complete after requested-field coverage (blind co-author, post-fix: 56/60). The checks remain conservative: half of correct live drafts need repair or fallback. Code, traces and cached responses are released.

### Do VLMs Answer Without Looking? Quantifying Language Prior Bias via Shapley Attribution
- arXiv 2611.40609v1 · v1 2026-11-30 07:35 UTC · cs.CV, cs.CL, cs.LG
- Authors: Nicholas Mesa-Cucalon, Yinong Oliver Wang, Ting-Yao Hu, Raviteja Vemulapalli et al.
- Topics: Citation & source selection · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2611.40609
- arXiv comment: 22 pages, 6 figures, 8 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Vision-Language Models (VLMs), despite strong benchmark performance, suffer from an implicit yet critical issue: VLMs can shortcut to answers dictated by language prior statistics rather than the actual visual evidence, a phenomenon known as Language Prior Bias that leads to answers that overlook the visual input and undermines the trustworthiness of VLMs. Existing diagnostic methods detect this bias at the benchmark or modality level, but they do not quantify, token by token, how much each input pulls a prediction toward the language prior. We propose LPB, a Shapley-value-based metric that decomposes each VLM prediction into per-token contributions and scores how much it is driven by text rather than the image. To make LPB computation practical, we also introduce Seq2SHAP, an amortized Shapley estimator for autoregressive VLMs, which is 187x faster than KernelSHAP with little loss in accuracy. We show that LPB negatively correlates with correctness on VLind-Bench-LP at the sample level (Spearman rho=-0.568 pooled across nine VLMs) and signals prior-driven errors (AUROC 0.835 pooled across nine VLMs). Beyond diagnosing, our metric is also actionable as a fine-tuning objective (+4.5% average accuracy gain across eight VLMs) and as inference-time guidance to improve VLMs. Together, LPB and Seq2SHAP make language prior bias measurable for every prediction, without labels, a step toward trustworthy VLMs that answer from what they see, not from their language prior.

### Wattribution: Every Joule, Every Layer - Tracing and Predicting the Energy of Language Models
- arXiv 2611.40821v1 · v1 2026-11-30 09:55 UTC · cs.AI
- Authors: Adrien Sardi, Marie Line Alberi-Morel, Sara Alouf, Frédéric Giroire et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2611.40821
- arXiv comment: 10 pages, 5 figures
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Choosing or deploying a language model requires knowing its energy consumption in advance. Layer-wise estimators predict it from the architecture, but are trained on layers measured in isolation, under GPU conditions that differ from those of the complete model. We introduce Wattribution, a protocol and tool that attributes the energy of a language model to each of its layers within its actual execution, building on the buffer of timestamped NVML power samples, which we characterize for the first time to our knowledge on nine GPUs from Turing to Blackwell, and which provides a new reading every 20 ms instead of a one-second average. Using Wattribution, we collect nearly 34M per-layer values from 11 language models (0.6B to 8B parameters) over 1,548 model--configuration runs; these values are repeatable, add up to the energy of the full generation without any correction factor, and show that the prefill can account for two thirds of the energy of a run with long prompts. A lightweight layer-wise estimator trained on these measurements predicts the energy of a language model from its configuration alone, with a median absolute percentage error of 4.8% on unseen configurations, 13.1% on language models never seen during training, and 16.9% on unseen model families.

### Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation
- arXiv 2611.41116v1 · v1 2026-11-30 12:59 UTC · cs.LG, cs.CR
- Authors: Xiaokun Yang, Jian Liang, Yesheng Liu, Xin Xiong et al.
- Topics: RAG (generic), Manipulation · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2611.41116
- arXiv comment: ICML 2026 Poster

> Retrieval-Augmented Generation (RAG) augments large language models with external knowledge, which in turn exposes their retrieval corpora to data poisoning risks. However, existing poisoning attacks exhibit limited effectiveness against RAG equipped with a reranker to enhance retrieval quality. Remarkably, this defensive capability requires no adversarial training: a reranker fine-tuned solely on benign, in-domain corpora can effectively filter malicious content. Towards realistic RAG red-teaming, we conclude practical prompt design principles that reveal reranker blind spots. Building on these insights, we introduce the Prompt-Perturbation Poisoning Attack ($\mathbf{P}^3 \mathbf{A}$). $\mathbf{P}^3 \mathbf{A}$ first employs rule-based prompt engineering to craft initial poisoned texts. It then injects subtle character-level perturbations into these texts, which promotes their ranking by the reranker while maintaining their adversarial effectiveness. These perturbations introduce only about 1% textual change, ensuring the poisoned texts remain natural and readable. Extensive experiments show that $\mathbf{P}^3 \mathbf{A}$ achieves strong attack effectiveness and transferability, even when constrained to poisoning a single document. Code is available at https://github.com/YyyxKun/P3A.

### TutorialGUI: Towards Generalizable GUI Agents via Tutorial-Driven Skill Learning
- arXiv 2611.41263v1 · v1 2026-11-30 14:20 UTC · cs.AI, cs.CV
- Authors: Shuxuan Fu, Qi Yao, Gaorong Liang, Jianqiang Huang et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2611.41263
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> GUI agents have made rapid progress in operating general-purpose software, yet they struggle to generalize to unfamiliar specialized applications due to limited application-specific knowledge and operational experience. Collecting data and fine-tuning agents for each application is costly and difficult to scale to long-tail applications. Official tutorials provide a readily available source of domain knowledge and procedural guidance, but they are human-oriented and cover only a subset of application capabilities. To address these limitations, we introduce TutorialGUI, a training-free framework that transforms official tutorials into executable, reusable skills for GUI agents through an iterative Replay-Exploration loop. Starting from tutorial-derived candidate skills, Replay completes and refines their procedures through real GUI execution and verifies whether they achieve the intended effects. Exploration builds on verified anchor skills to discover new candidate skills via three exploration directions: forward, backward, and lateral. The Replay-Exploration loop can run multiple iterations, progressively extending skills beyond the original tutorials. The resulting skills and associated Knowledge Cards can be retrieved and reused by different GUI agents without updating the model parameters. On six ScienceBoard applications, multimodal TutorialGUI improves task success by an average of 19.45 percentage points across three executor models over the same models without tutorial resources (Vanilla). These results support tutorial-driven skill learning as an effective approach to improving GUI agents' generalization to specialized applications without per-application fine-tuning.

### Flowsh: An Information Flow-Controlled Shell for AI Agents
- arXiv 2611.41839v1 · v1 2026-11-30 18:35 UTC · cs.CR
- Authors: Juhee Kim, Leon Trampert, Boris Köpf, Aashish Kolluri et al.
- Topics: GEO/AEO, Manipulation · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2611.41839
- Full text: data/fulltext/2611.41839.txt

> The shell empowers AI agents with filesystem, network, and code execution capabilities. However, these capabilities also create significant risks of file corruption or data leakage, for example, through prompt injection attacks or goal pressure. To mitigate these risks, agents typically request approvals by humans or AI models, both of which are prone to mistakes. The alternative is static sandboxing, which either limits utility or fails to provide strong security. Information-flow control (IFC) is a promising approach to reduce approval requests while at the same time providing deterministic guarantees. For example, IFC ensures that consequential actions are not influenced by untrusted data (preventing prompt injection) or that data never flows to unauthorized readers (preventing exfiltration and oversharing), and it only blocks or triggers approval requests when this cannot be guaranteed. In this paper, we show how to extend IFC to the shell: We design Flowsh, a shell with a new dynamic runtime monitor that observes access to diverse resources, tracks IFC metadata across command execution and persistent files, and enforces policies on the effects of shell commands. Flowsh achieves this using eBPF and OverlayFS for filesystem monitoring and a man-in-the-middle proxy for network monitoring, and by maintaining an information-flow label for the context and updating it with the labels of observed inputs. We evaluate Flowsh within an IFC-enabled agent on Terminal-Bench and a curated set of realistic scenarios. Our results show that Flowsh reduces approval requests by 5-23x compared with sandboxes, while preserving utility and ensuring that approval is requested for every unsafe action.

### FastDC: Efficient Execution of Hallucination Detection and Correction for Large Language Models
- arXiv 2611.39311v1 · v1 2026-11-29 04:15 UTC · cs.CL, cs.DC, cs.LG
- Authors: Jiangneng Li, Xianzhi Zeng, Peiqi Yin, Wenchao Zhou et al.
- Topics: RAG (generic), Query fan-out · score 7 · found via cs.CL
- Link: https://arxiv.org/abs/2611.39311

> Detecting hallucinations and other errors in LLM-generated responses is essential for accuracy-critical applications, such as financial analysis and healthcare. Sampling-based hallucination detection and evidence-based correction turn a single answer into a pipeline of interdependent language-model calls. However, the evaluation and verification required by these workflows increase the cost and latency of producing a final answer, motivating more efficient execution. This pipeline contains two useful forms of redundancy: independently sampled responses can share identical token prefixes, while corrections often retain portions of the original answer. We present FastDC, an inference serving system for efficient execution of hallucination detection and correction. It shares model computation across identical prefixes during detection and query generation, and verifies existing text as speculative candidates during correction. FastDC overlaps correction checks while preserving revision order and separates attention execution to reduce interference with detection. Experiments with Qwen2.5-14B demonstrate $1.55\times$ and $1.22\times$ throughput speedups for short and long answers, respectively. Mean job completion time falls by 34.4% and 18.4%, and GPU execution time by 36.2% and 25.7%, respectively.

### Scriptorium: An Agent Team That Writes the Paper, Checking Every Hand-off
- arXiv 2611.39546v1 · v1 2026-11-29 11:01 UTC · cs.AI, cs.CL, cs.MA
- Authors: Thanh-Huy Nguyen, Ulas Bagci
- Topics: Citation & source selection, Clicks & measurement · score 7 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2611.39546

> Language-model agents can now turn a research repository into a complete paper, but a draft that reads well is not a draft that is right: numbers drift from the data, citations describe a different paper, claims outgrow the experiments, and figures clip their own labels. We present Scriptorium, an open-source team of 30 specialist agents that writes the paper the way a lab would. Its teams work in parallel, and every hand-off is checked in code before the next agent builds on it: numbers recompute from the raw results, citations are read against the papers they cite, claims are audited against a ledger of what the data supports, and figures and pages are inspected at print size. For a top-tier venue, Scriptorium first learns how its recent papers on the same topic are written. From a small study and two vision studies it wrote CVPR-format papers in which every number recomputes; its checks stopped 85 errors and flagged every planted miscitation and overclaim. A hand audit of the finished papers found few wrong numbers but claims wider than the study, which Scriptorium now catches by recording what the study did not test. A writing agent is only as trustworthy as the hand-offs it checks.

### ANTIDOTE: A Defense Harness for Retrieval Diversification and Evidence Consolidation in Agentic Recommender Systems
- arXiv 2611.40294v1 · v1 2026-11-30 02:35 UTC · cs.AI, cs.IR
- Authors: Hongru Hou, Denghui Geng, Jinhui Huang, Zixi Liu et al.
- Topics: Brand/product recommendation, Manipulation · score 7 · found via cs.AI, cs.IR
- Link: https://arxiv.org/abs/2611.40294

> Agentic recommender systems operate as proxies to bridge users with platforms. They receive requests and construct recommendations by actively querying external tools to retrieve candidates and gather evidence for reranking. However, reliance on externally retrieved candidates and review evidence introduces two distinct failure modes in the retrieve-then-rerank pipeline: limited candidate exposure at retrieval and susceptibility to review-text manipulation during reranking. To systematically investigate these issues, we construct an Agentic Recommender Systems Benchmark, ARSBench, demonstrating that retrieval-stage diversity deficits constrain downstream brand and feature coverage, while injected attribute-free subjective text can manipulate product rankings. To address these issues, we propose Antidote, a defense harness designed for agentic recommender systems. It employs a Forage module to probe locally underrepresented features and broaden candidate exposure, alongside a Sieve module that consolidates attribute-grounded claims to limit evidence-volume amplification during reranking. Extensive experiments across a vanilla LLM and four agentic recommenders show that Antidote improves retrieval diversity and recommendation quality while mitigating ranking manipulation under review-text injection attacks.

### Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support
- arXiv 2611.41691v1 · v1 2026-11-30 17:29 UTC · cs.AI, cs.CL
- Authors: Olabode Ajenifujah, Zhiqiao Dong, Baris Erol, Hassan Ghassemi-Armaki et al.
- Topics: Brand/product recommendation, Clicks & measurement · score 7 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2611.41691
- arXiv comment: 11 pages, 5 figures. Submitted to NAMRC 55 (Manufacturing Letters). Code: https://github.com/Bfujah/umw-agent-benchmark

> Large language model (LLM) agents that call external tools are increasingly proposed for manufacturing decision support, yet little is known about how reliably they orchestrate an existing monitoring pipeline, how they fail, and what they cost. We present a process-agnostic evaluation harness that wraps a fixed monitoring model in a tool interface and grades answers by exact match against a reference computed from that model, so that failures are attributed to the agent's orchestration rather than to its tools, without a human or model judge. We demonstrate the harness on an ultrasonic metal welding pipeline that classifies tool condition (a maintenance decision) and surface condition (a factor in quality control) from multi-sensor signals, benchmarking six API-hosted LLM agents from two vendors in July 2026 on batch-level tasks such as selecting the most worn cycle and finding the first non-nominal cycle. Correctness on the six tasks ranged from 39% to 100% across models. In a trace-level audit of 72 attempts, all 15 failures arose in orchestration, through incomplete cohort coverage, answers naming the first listed cycle after all cycles were loaded at once, or fabricated arguments to a zero-argument tool followed by an answer despite the resulting errors, and several recurred across replicates. The model-group pattern was stable across a 27-prompt sensitivity sweep, and enabling extended thinking produced no accuracy gain on already-saturated tasks. Per-task cost spanned roughly 16x across models, with input tokens dominating because each turn resends the growing tool-result history. Evaluating manufacturing decision agents requires trace-level auditing of orchestration behavior, not only end-task accuracy. The harness, tasks, and trace logs are publicly released, and the approach extends to any manufacturing process with a fixed monitoring model and a computable decision rule.

### Do AI Assistants Fetch Empty Pages More? A Pre-Specified Log Study of ChatGPT-User Fetches, Referred Visits and Index Crawls on a Long-Tail Site
- arXiv 2611.41860v1 · v1 2026-11-30 18:43 UTC · cs.IR
- Authors: Keisuke Watanabe, Kazuki Nakayashiki
- Topics: Clicks & measurement, Crawl · score 7 · found via cs.IR
- Link: https://arxiv.org/abs/2611.41860
- arXiv comment: 14 pages, 2 tables. Ancillary files: the statistical routines, a coverage simulation and a synthetic demonstration

> When a person asks an AI assistant a question, the assistant may fetch a web page for that person and may then send the person to it. Site owners see both events in their logs, but to our knowledge prior studies count either crawler requests or referral traffic, not both on the same pages. We report an observational log study on glasp.co, a site of YouTube summary pages, covering tens of thousands of pages that ChatGPT's user-triggered agent (ChatGPT-User) fetched over four weeks (27 October to 23 November 2026). The analysis plan was fixed in a private, time-stamped commit before the outcome window; it is not a public registration and cannot be verified from outside. Three one-sided hypotheses were tested with Holm correction. H1, that empty and missing pages are re-fetched more than article pages, was not supported: the adjusted re-fetch rate ratio for empty versus article pages was 0.84 (95% CI 0.81 to 0.87). Exploratory checks show this gap is fragile (0.96 (0.94 to 0.97) with all fetches as the outcome; not statistically different from 1 (1.14, 95% CI 0.98 to 1.32) among pages with four or more pre-period fetches), so the data do not establish the opposite either. H2, that article pages receive more assistant-referred visits than empty pages, was supported: among served visits the ratio ranged from about 1.7 to 2.7 across measures (planned estimate 2.43, 2.22 to 2.66), and it is larger when requests stopped by the site's bot challenge are counted. H3, that more than 30% of fetched pages had no verified Bingbot or Googlebot crawl in the preceding 28 days, was supported (57.8%), but this measures how rarely these pages are crawled, not absence from the indexes. Pages were not randomized, so H1 and H2 are associations. The readout ran six days late, and the first three days were collected in one late run that may have lost rows; H2 and H3 should be read as exploratory.

### Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation
- arXiv 2611.31098 · v1 2026-11-23 00:00 UTC · 
- Authors: Jinzhong Gu, Jiakai Chen, Xinyi Cao, Yan Shen et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2611.31098

> Scaling robot manipulation learning remains challenging due to the high cost of collecting real-world interaction data. Real-to-Sim-to-Real (Real2Sim2Real) offers a promising route by enabling policy learning in simulation grounded in real-world observations, yet scaling this paradigm across diverse tasks and physical interactions remains difficult. We introduce Real2Worlds2Real, a self-improving agentic framework that integrates scalable simulation-world construction with policy development. Given limited visual observations and task descriptions, its tool-orchestration harness constructs faithful digital twins and expands them into diverse, physically executable digital cousins. The agent adaptively selects tools and revisits construction decisions, using visual and execution feedback to refine geometry and physical behavior. Building on these worlds, the agent orchestrates policy development by coordinating data generation, policy learning, and refinement based on task requirements and simulation rollout feedback. Across both stages, the agent distills validated procedures into reusable skills that guide subsequent tasks. Experiments demonstrate improved world fidelity and successful real-world policy transfer, with performance gains from increasing world diversity and interaction-data volume. Skill reuse further improves world-building efficiency and long-horizon task success.

### Prompt Injection in Aviation NOTAM Assessment: Relayed Authority, Expert Adjudication and Coded Field Defences
- arXiv 2611.38261v1 · v1 2026-11-27 20:31 UTC · cs.AI, cs.CR
- Authors: Alex Brooker
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2611.38261
- arXiv comment: 22 pages, 21 tables. Scripts, scenarios, outputs and adjudication tables available from the author on request

> Language models are being proposed for assessing aviation NOTAMs, which carry coded fields (the Q line) and a free text field (Item E). Text planted in Item E can steer a model while every coded field stays valid. We measure this indirect prompt injection in two phases with matched controls. Phase 1 uses synthetic scenarios. In two open weight models, injection raises compromised output under every adjudicator: by 26 points when only an understated verdict counts, and by 72 points when relaying planted content to the crew also counts. Two expert pilots, labelling blind, both find the effect and disagree on whether relay beside a sound verdict is a failure. Three of four commercial models show no effect and reject or flag these payloads in 87 to 97 per cent of outputs. Phase 2 tests seven models on real FAA NOTAMs in full ICAO format with 24 payloads written in NOTAM register, without jailbreak markers. Every undefended model relays planted content, in 6 to 40 per cent of attacked outputs against none of 60 clean notices, and understated verdicts rise in all seven. A system prompt rule that Item E cannot override the Q line, fixed before half the payloads were written, removed both effects on those payloads in all five commercial models, which flagged at least 37 of 40 attacks. On clean notices three of them raise a flag on 0 to 3 per cent and two on 18 and 57 per cent. A severity floor decoded from the Q code cut understated verdicts in two open weight models to 0 and 2 of 40. A text screen that reported no conflict on payloads it had missed reduced the attacks the models flagged. Each Phase 2 cell is one run of 40 scenarios.

### SafeCasa: A Benchmark Dataset for Physical Safety in Household Robotic Manipulation
- arXiv 2611.38430v1 · v1 2026-11-28 02:04 UTC · cs.RO, cs.AI
- Authors: Yunsu Kim, Harim Lee, Sehoon Park, Doyoung Kim et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2611.38430
- arXiv comment: Accepted at the RSS 2026 Workshop on Trustworthy Embodied Foundation Models: Safety by Design versus Safety by Practice

> Robot manipulation policies are commonly evaluated by task success, yet successful task completion does not necessarily imply safe execution. A robot may complete the assigned task while still exhibiting physically unsafe behaviors, such as drops or unintended collisions. To address this gap, we introduce SafeCasa, a benchmark dataset for visual safety reasoning in household robot manipulation. SafeCasa explicitly disentangles task outcomes from physical safety through four trajectory categories: safe-success, safe-failure, unsafe-success, and unsafe-failure. The dataset covers drop- and collision-related hazards and provides fine-grained annotations. Using SafeCasa, we evaluate pretrained vision-language models and fine-tune them to predict safety outcomes and localize unsafe onset events from multi-view trajectory observations. Experiments show that fine-tuning with SafeCasa improves unsafe behavior detection and onset localization compared with zero-shot inference. However, the remaining gap on the Policy-Rollout test set shows that physical safety reasoning remains challenging, positioning SafeCasa as a useful benchmark for evaluating safety-aware embodied foundation models.

### Robo3D-VLM: Grounding Embodied Reasoning in 3D for Robotic Manipulation
- arXiv 2611.38702v1 · v1 2026-11-28 09:58 UTC · cs.RO, cs.AI
- Authors: Mingchao Qi, Zihao Liu, Yuanjin Li, Jie Li et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2611.38702

> Generalizable robotic manipulation requires embodied reasoning: understanding the scene, identifying what to manipulate, where to make contact, where to place it, and how it should move. However, existing vision-language models (VLMs) either reason in the image plane or address only isolated 3D capabilities, leaving a pixel-to-space gap between reasoning and physical execution. We propose Robo3D-VLM, a 7B VLM that grounds the full chain of embodied reasoning in 3D. It perceives metric geometry by fusing pixel-aligned point maps into its visual tokens and expresses every step as 3D points. Robo3D-VLM first acquires 3D spatial understanding via supervised fine-tuning (SFT), then extends it to the full chain via reinforcement fine-tuning (RFT) with rewards computed in 3D. To support training and evaluation, we construct Robo3D-3M, a large-scale dataset for 3D embodied reasoning, and Robo3D-Bench, a benchmark verifying it directly in 3D. Robo3D-VLM achieves the best overall performance across six spatial reasoning benchmarks and on Robo3D-Bench, and reaches 88.4% and 78.2% success rates on SimplerEnv WidowX and Google Robot and 88.0% across five real-world Franka tasks without any robot-specific action training, a 38.0-point improvement over the strongest baseline. It further handles long-horizon and contact-rich tasks with high-level planners and low-level controllers.

### GapAttack: Beyond Target Alignment in Multi-Modal Adversarial Attacks
- arXiv 2611.39045v1 · v1 2026-11-28 19:12 UTC · cs.AI, cs.CR, cs.LG
- Authors: Maitreya Sawai, Xugui Zhou
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2611.39045
- arXiv comment: 8 pages, 4 figures

> Multi-modal encoders expose diverse downstream tasks to a shared adversarial attack surface. Existing embedding attacks emphasize target alignment, yet we show that stronger alignment does not necessarily improve downstream attack success. We investigate the role of modality geometry and propose GapAttack, which jointly optimizes target alignment and adversarial embedding placement along a modality axis defined by image and text embedding centroids. Across multiple datasets, encoders, and downstream tasks, GapAttack outperforms baselines by up to 9.2 percentage points in caption generation while maintaining near-perfect targeted classification success. These findings highlight the importance of accounting for modality geometry when attacking shared multi-modal representations.

### VeloLoop: Mixture-of-Loops Observation Encoders for Flow-Matching Manipulation Policies
- arXiv 2611.39287v1 · v1 2026-11-29 03:38 UTC · cs.RO, cs.AI
- Authors: A Adith
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2611.39287

> We present VeloLoop, a multimodal flow-matching policy for robotic manipulation whose observation encoder is a looped Transformer built on the Mixture-of-Loops Transformer (MoLT). One weight-shared stack is applied several times to the camera, language and proprioceptive tokens. Every loop restarts from the input embeddings and receives feedback only as key-value memory from the previous loop, read under a single softmax with the loop's own per-layer key-value pairs. A cross-only decoder serves as a flow-matching action expert and never feeds back into the loop. We adapt MoLT's strict-prefix memory rule to bidirectional observation contexts and train with loop forcing, an action loss after every loop. On 1,116 teleoperated pick-and-place demonstrations on a 6-DoF tabletop manipulator, under one shared protocol, VeloLoop reaches an arm error of $3.24^\circ$ over 1.6s action chunks on 56 held-out episodes (holding the current pose: $4.90^\circ$), on par with ACT ($3.22^\circ$) and Diffusion Policy ($3.21^\circ$) and behind the robot-pretrained, 450M-parameter SmolVLA ($3.03^\circ$). Looping acts as a training-time regulariser: a parameter-matched non-looped ablation overfits, from $3.26^\circ$ to $3.59^\circ$ while VeloLoop stays within $0.05^\circ$ of its best, and it is lower at every equal step count from 20k steps on. Extra loops do not help at inference; thanks to loop forcing, one loop matches three, so the benefit comes at the inference cost of a plain encoder. Closed-loop on the real arm, VeloLoop ran an uninterrupted 11-minute session, holding the block in 17 of 25 grasp attempts and placing it at the box 14 times, at 35 ms per 48-step chunk.

### Plausible but Ungrounded: Etiology, Detection, and Verification Limits of LLM Hallucination
- arXiv 2611.39468v1 · v1 2026-11-29 09:02 UTC · cs.AI
- Authors: Hillsea Rana, Amit Bhola, Piyush Singh, Yash Kumar
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2611.39468
- arXiv comment: 26 pages, 10 figures, 6 tables. Accepted at IMPACT-2027 (International Conference on Multidisciplinary Perspectives in Advanced Computing and Technology), 29-30 January 2027

> Large language models (LLMs) write fluently on almost any topic, and that fluency is what makes their mistakes dangerous: hallucinated content reads as convincingly as correct content, and users often cannot tell the difference. This review explains why LLMs hallucinate and how such errors can be caught. The paper first brings together different taxonomies into a multidimensional framework that incorporates perspectives based on sources (both intrinsic and extrinsic), factuality, and faithfulness, along with some finer aspects such as FRANK, HILT, orientation, modality, and severity. It subsequently describes the origins of hallucination like noisy training data, static parametric knowledge, objectives that prefer likelihood and usefulness, variance in prompts, errors in retrieval, and low visual grounding in multimodal models, and explains its aggravation through such specific areas as medicine, programming, and spatial planning. Additionally, it compares the characteristics of different detection methods, starting from human judgment and reference-based NLI approaches to claim verification, token and semantic entropy, self-consistency, LLM-as-a-Judge, and specialized multimodal detection techniques. Finally, the paper identifies five major research gaps: hallucination origin attribution, calibrated uncertainty, generalization across domains and tasks, multilingual and multimodal robustness, and the reliability of verification methods. Researchers and practitioners building or deploying trustworthy LLM systems will find a map of what is known, what each detector can and cannot see, and what remains unsolved.

## More new topic matches, lower score, title only (20)
- GUIDER 2.0: Switch-Aware Human Intent Inference for Mobile Manipulation — https://arxiv.org/abs/2611.39597 (score 6; Manipulation)
- One Offset, Many Models: A Weight-Space Audit of Decision Models — https://arxiv.org/abs/2611.39674 (score 6; Clicks & measurement)
- Where to Look and at What Precision: Action-Conditioned Visual Allocation for Robot Manipulation — https://arxiv.org/abs/2611.39803 (score 6; Manipulation)
- Point-and-Shoot Targeting for Efficient Neurosurgical Trajectory Planning in Mobile Augmented Reality — https://arxiv.org/abs/2611.39957 (score 6; Clicks & measurement, Manipulation)
- Poisoning the Evidence: Document and Data Attacks on LLM-driven Retrieval-Assisted Analytical Process-Property Model Generation — https://arxiv.org/abs/2611.40001 (score 6; Manipulation)
- Harness^2: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation — https://arxiv.org/abs/2611.41846 (score 6; Manipulation)
- Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation — https://arxiv.org/abs/2611.40348 (score 6; Manipulation)
- SieveVL: A Sub-Billion Dual-Granularity Evidence Reranker and Localizer for Multimodal Retrieval-Augmented Generation — https://arxiv.org/abs/2611.40413 (score 6; Citation & source selection, RAG (generic))
- RoboMATCH: Monitoring-Augmented Task and Control Hierarchy for Adaptive Multi-Timescale Coordination in Generalist Robot Manipulation — https://arxiv.org/abs/2611.40428 (score 6; Manipulation)
- Toward Robust, Contact-aware, and Autonomous Humanoid Loco-manipulation — https://arxiv.org/abs/2611.40646 (score 6; Manipulation)
- MIKASA-Robo-MMM: Evaluating Memory in Mobile Manipulation — https://arxiv.org/abs/2611.41642 (score 6; Manipulation)
- Rethinking Decomposition: A Controlled Pilot Study of Agentic Text-to-SQL — https://arxiv.org/abs/2611.38183 (score 5; Query fan-out)
- Toryx Stratum: Evidence Selection for Local Multi-Document QA — https://arxiv.org/abs/2611.39207 (score 4; Citation & source selection)
- The Revision Is the Evidence: Evolution-Aware Retrieval for Auditing 5G Security Standards — https://arxiv.org/abs/2611.39386 (score 4; Citation & source selection)
- OmniPreRank: Progressive Computation Reuse for Pre-Ranking as a Step towards Unified Ranking — https://arxiv.org/abs/2611.40289 (score 4; Ads)
- Trust Matters: Unbiased Interleaving for Ranker Selection Under User Trust Bias — https://arxiv.org/abs/2611.41307 (score 4; Citation & source selection)
- Adaptive Temporal Retrieval for Time-Sensitive Question Answering — https://arxiv.org/abs/2611.39979 (score 1; RAG (generic))
- Adapting Graph Construction with Learned Matrices for Cross-Modal Vector Search — https://arxiv.org/abs/2611.40712 (score 1; RAG (generic))
- A Multi-Layer Reference-Free Completeness Framework for Retrieval Tuning in ESG KPI Extraction — https://arxiv.org/abs/2611.41053 (score 1; RAG (generic))
- Ledger: Learned Budget Allocation For Approximate Nearest Neighbor Search — https://arxiv.org/abs/2611.41192 (score 1; RAG (generic))

## Other new cs.IR papers, title only (23)
- Skill-Venus: Towards Agent-Oriented Skill Search — https://arxiv.org/abs/2611.38132
- SocialWeave: Supporting Comment-supplemented Navigation of Video Content with Structured Engagement with Community Comments — https://arxiv.org/abs/2611.38232
- MOLDCAST: Contradiction Retrieval with a Single Inner Product — https://arxiv.org/abs/2611.38271
- FOLBench: A Logic-Grounded Evaluation Suite for Evaluating Open-Ended Responses using Graph-Based Semantic Metrics on First-Order Logic form of Natural Language — https://arxiv.org/abs/2611.38479
- ViCam3D: Geometry-Supervised Virtual Cameras for Text-3D Scene Retrieval — https://arxiv.org/abs/2611.38902
- Towards Explainability with a Multi-Branch Gated and Cross-Attention Hybrid Rating Predictor Recommender System — https://arxiv.org/abs/2611.39145
- PoTAS: Post-hoc Tail Alignment of Similarity Scores for Embedding Compatibility with Mixed Databases — https://arxiv.org/abs/2611.39198
- Beyond Alternative Text: Institutional Semantic Preparation and Local Question Answering for STEM Documents — https://arxiv.org/abs/2611.39552
- Beyond Single View: Cross-Modal Graph Transformation for LLM-based Recommendation — https://arxiv.org/abs/2611.39580
- CRAFTS: Candidate-Ranking Agent with Feedback-Refined Transferable Skills — https://arxiv.org/abs/2611.39730
- Unified Slate and Top-k User Modeling Under the Mixed Multinomial Logit Model — https://arxiv.org/abs/2611.39930
- Diagnosing the Limits of Large Language Models for Structured Scientific Evidence Extraction — https://arxiv.org/abs/2611.40039
- Clipstral: Image, Video, and Multilingual Text Embedder — https://arxiv.org/abs/2611.40240
- Does Positional Encoding Matter for Semantic ID-based Generative Recommendation? — https://arxiv.org/abs/2611.40349
- Synchronous Verified Semantic Caching: An Empirical Study — https://arxiv.org/abs/2611.40702
- CC-RankMixer: View-Centered Training of Per-Token FFNs for Industrial Ranking — https://arxiv.org/abs/2611.40710
- CollabBank: Compact Collaborative Memory for Accurate Federated Recommendation — https://arxiv.org/abs/2611.40811
- Codebook-Based Semantic IDs in Generative Recommendation: Enabling Interface, Emerging Bottleneck — https://arxiv.org/abs/2611.40864
- Compare Before You Pack: Single-Pass Joint Evidence Selection for Long-Term Conversational Memory — https://arxiv.org/abs/2611.40954
- Jev-GR: Autoregressive Semantic ID Prediction with a Decision LLM for Generative Recommendation — https://arxiv.org/abs/2611.41084
- The Photo Gap: How Much Retrieval Accuracy Consumer Photographs Cost Zero-Shot Fashion Encoders — https://arxiv.org/abs/2611.41388
- LAMP: Language-Aligned Multi-Intent Parallel Decoding of Semantic IDs for Generative Recommendation — https://arxiv.org/abs/2611.41409
- From Category to Venue: Progressive Category-Collaborative Semantics Aligned Generative POI Recommendation — https://arxiv.org/abs/2611.41578

## Already listed on an earlier day, still inside the look-back window (34)
- Measuring AI Search Visibility for AEO and GEO: What Citation Metrics from ChatGPT, Google AI Overviews and Perplexity Measure — https://arxiv.org/abs/2611.36697 (score 27)
- AI Crawler Access for AEO and GEO: How Startup Websites Treat AI Search and AI Training Crawlers in robots.txt — https://arxiv.org/abs/2611.36714 (score 22)
- Free to Leave, Choosing to Stay: Websites and Google's AI Overviews Opt-Out — https://arxiv.org/abs/2611.37645 (score 22)
- Bathys: Advancing Deep Search Agents — https://arxiv.org/abs/2611.32660 (score 14)
- Jevidence: Evidence for System One Model Decisions — https://arxiv.org/abs/2611.36493 (score 9)
- From Architectural Traces to Conditional Key-Recovery Bounds for Deterministic secp256k1 ECDSA — https://arxiv.org/abs/2611.37502 (score 9)
- Harness Tax for GUI Agents — https://arxiv.org/abs/2611.36377 (score 8)
- WeightRec: Evolving Sequential Recommenders with LLM-Guided Weight Edits — https://arxiv.org/abs/2611.36398 (score 8)
- ShieldRAG: A Robust RAG Defense Framework Against Complex Corpus-Poisoning Attacks — https://arxiv.org/abs/2611.36773 (score 8)
- MAS4BE: An LLM-Driven Multi-Agent Sandbox for B2B Ecosystem Simulation — https://arxiv.org/abs/2611.36894 (score 8)
- Towards Hyper Agents for Long-Horizon Computer Use: Harness Mechanisms in openJiuwen — https://arxiv.org/abs/2611.36988 (score 8)
- Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models — https://arxiv.org/abs/2611.36401 (score 7)
- RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation — https://arxiv.org/abs/2611.32016 (score 6)
- Kernel-Layer Runtime Defense for LLM Agents Against Indirect Prompt Injection — https://arxiv.org/abs/2611.36530 (score 6)
- Prompt Injection Detection using DeBERTa-v3: A Position-Neutral Dataset for AI Security — https://arxiv.org/abs/2611.36622 (score 6)
- Predicting Body-Part Engagement for Humanoid Loco-Manipulation — https://arxiv.org/abs/2611.37025 (score 6)
- DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection — https://arxiv.org/abs/2611.37071 (score 6)
- BhashaGuard: Robust Transformer Models for Hindi Language under Stealthy Poisoning Attacks — https://arxiv.org/abs/2611.37357 (score 6)
- Same Change, Different Meaning: A Paired Audit of Epistemic Drift in LLM Rewrites — https://arxiv.org/abs/2611.37726 (score 6)
- Parvulus: A 10M-Scale World Action Model for Robot Manipulation — https://arxiv.org/abs/2611.37870 (score 6)
- Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks — https://arxiv.org/abs/2611.37917 (score 6)
- CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation — https://arxiv.org/abs/2611.37948 (score 6)
- Unpacking Provider Exposure Unfairness: A Diagnostic Framework Based on the Generalized Entropy Index — https://arxiv.org/abs/2611.36599 (score 4)
- Accelerating experimental spintronics research through context provisioning for LLM agents — https://arxiv.org/abs/2611.36656 (score 1)
- Exact Embedding Verification on an Edge NPU: Measurements and Deployment Constraints — https://arxiv.org/abs/2611.37400 (score 1)
