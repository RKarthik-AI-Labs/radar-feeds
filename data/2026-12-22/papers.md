# Paper candidates — 2026-12-22 (IST)

Generated 2026-12-22 07:36 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 35 new topic matches · 21 other new cs.IR · 69 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (35), highest score first

### Ichnia: From General to Medical Deep Research
- arXiv 2612.34550v1 · v1 2026-12-21 11:18 UTC · cs.AI
- Authors: The Ichnia Project Team
- Topics: Query fan-out, Agents · score 14 · found via HF daily papers, cs.AI
- Link: https://arxiv.org/abs/2612.34550
- arXiv comment: 23 pages
- Full text: data/fulltext/2612.34550.txt

> Deep research agents search iteratively to answer factual questions or synthesize evidence from multiple sources into reports. In medicine, these agents must assess the strength and applicability of evidence and determine when new findings warrant revising scientific understanding or clinical recommendations. We introduce Ichnia, a family of 35B-A3B agents for general (Ichnia-base) and medical (Ichnia-med) deep research. To preserve key information across context compression, both agents maintain a structured research state that records candidate answers, supporting and conflicting evidence, and open questions. Each state update is checked against tool outputs to maintain consistency and source traceability. Training combines supervised fine-tuning and reinforcement learning on multi-step research tasks, with trajectories selected for factual accuracy, evidence support, and search quality. Ichnia-med additionally draws on medical literature curated for relevance and timeliness and receives specialized training in medical evidence synthesis. Ichnia-base led agents below 40B parameters across six general benchmarks, scoring 88.1% on BrowseComp and 63.5% on the text-only subset of Humanity's Last Exam with tools. Ichnia-med scored 52.4/100 on MedProbeBench for guideline generation and 20.8/100 on GuideEvo-Bench for guideline revision, leading compact agents and outperforming two of three larger open-weight models on each benchmark. Analysis of execution traces showed that Ichnia reformulated queries in response to new clues and adjusted the balance between search and reading across tasks. We will open-source Ichnia-base and release a subset of our training data to support further research on medical evidence synthesis and guideline updates, helping connect emerging medical evidence with clinical practice.

### Causality-Guided Proactive Research Agents for Personalized Medication Recommendation
- arXiv 2612.32030v1 · v1 2026-12-19 07:05 UTC · cs.AI
- Authors: Xiaoyan Zhao, Xiang Li, Zipeng Zhan, Chunyuan Zheng et al.
- Topics: RAG (generic), Query fan-out · score 11 · found via cs.AI
- Link: https://arxiv.org/abs/2612.32030
- arXiv comment: 12 pages, 6 figures, 6 tables. KDD 2027
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Medication recommendation aims to support accurate, safe, and personalized prescribing from electronic health records (EHRs). Existing retrieval-augmented methods retrieve external evidence based on semantic relevance rather than its utility for medication decisions. As a result, clinically relevant evidence is often insufficient to distinguish among competing medications or resolve patient-specific uncertainty, limiting personalized decision-making. We therefore reformulate the task as a proactive deep-research process and propose MedDR, which plans patient-specific research objectives, iteratively acquires decision-oriented evidence, and generates evidence-grounded recommendations under drug-drug interaction (DDI) constraints. To train effective evidence acquisition, we introduce a necessity- and sufficiency-guided step-wise reward that measures the counterfactual contribution of each research step to the final medication decision and optimizes the research process with GRPO. Experiments on MIMIC-III and MIMIC-IV across four representative base recommenders demonstrate that MedDR consistently improves recommendation quality, maintains competitive medication safety, and produces evidence-grounded recommendations for personalized medication decisions. Our code is available at https://github.com/lixiang-222/MedDR.

### Blame Laundering: Log Deletion Attacks on Multi-Agent Failure Attribution
- arXiv 2612.32947v1 · v1 2026-12-20 07:05 UTC · cs.CL, cs.CR
- Authors: Jiajun Jiao
- Topics: Citation & source selection, Manipulation · score 11 · found via cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.32947
- arXiv comment: Preprint, under review. 49 pages, 7 figures, 30 tables. Code and data: https://github.com/Jiajun-Jiao/BlameLaundering
- Full text: data/fulltext/2612.32947.txt

> When a multi-agent collaboration fails, LLM judges audit its execution logs to identify the culprit. The agents provide these logs themselves, so an attacker agent may manipulate the audit. We introduce blame laundering: an attacker agent withholds the log of its fault and transfers the blame to an innocent agent. We test nine judges on 339 injected-fault traces from Who&When Pro and repeat the attack on 117 natural failures from Who&When: (a) On injected faults, withholding only the fault log transfers 54%-62% of correct audits, against 1%-9% for random deletion. On natural failures, it transfers 24%-62%, against 6%-19%. (b) The attacker does not even need to know where its fault is. It can simulate the audit on a local 30B model and choose the best deletion, which transfers 48%-58% for the eight API judges. (c) The judges can abstain but do so only 2%-21% of the time. Instead, they accuse the innocent agent with unchanged confidence. (d) Even when we state whose log is missing and let the judge accuse that agent, the attack transfers 29%-61%. Judges therefore need evidence outside the attacker's control. In a GSM8K application, a gateway logging every model call lets them identify the culprit again.

### Multiplexer: Shaping Web Agents as Standing Information Needs Evolve
- arXiv 2612.33723v1 · v1 2026-12-20 22:59 UTC · cs.AI, cs.HC
- Authors: Xiang Li, Yanna Lin, Yun Wang, Jian Zhao
- Topics: Agents, Manipulation · score 11 · found via cs.AI, cs.HC
- Link: https://arxiv.org/abs/2612.33723
- arXiv comment: Accepted to CHI 2027 (Proceedings of the 2027 CHI Conference on Human Factors in Computing Systems). 17 pages, 9 figures, 3 tables
- Full text: data/fulltext/2612.33723.txt

> Many knowledge tasks call for standing, periodic monitoring of continuously updated web sources. Existing monitoring tools and LLM-based agents can reduce this recurring effort by collecting information on users' behalf. However, keeping delegated monitoring aligned with users' evolving interests remains cumbersome: users have limited support for turning judgments made while browsing into configuration changes, previewing their effects before execution, and applying relevant changes across source-specific agents. We introduce Multiplexer, an agentic browser for configuring web agents on the pages they monitor. Multiplexer represents each web agent with a Parametric Agent Specification (PAS), a structured instruction that specifies its monitoring behavior in six agentic tokens. Users edit these tokens through direct manipulation, natural-language commands, or interactions with page items, and preview which items the agent covers. A within-subjects study (N=12) showed that Multiplexer enabled more accurate and efficient configuration than a prompt-based baseline, better supporting pre-execution verification and cross-agent coordination.

### Watch this Space: Benchmarking Security Tools for AI Model Integration
- arXiv 2612.31881v1 · v1 2026-12-19 03:20 UTC · cs.CR, cs.SE
- Authors: Xiang Guo, Timothée Riom, Shawn Rasheed, Elliott Wen et al.
- Topics: GEO/AEO · score 10 · found via cs.CR
- Link: https://arxiv.org/abs/2612.31881
- Full text: data/fulltext/2612.31881.txt

> Integrating models distributed through platforms such as Hugging Face into AI applications is an important part of the AI software supply chain. Following Hugging Face terminology, we call such an application a space. A space combines application code, a model artifact, and the libraries that load and deserialize the model. Each component exposes its own attack surface, and interactions be- tween components create additional attack surfaces. The presence of a vulnerable component alone does not show that a vulnera- bility is exploitable. This paper evaluates how effectively existing security tools assess whether vulnerabilities are exploitable when these components interact. We evaluate 11 security tools and a baseline personal-data detector on spaces covering 96 CVEs, 40 loading libraries, and 13 model formats. We evaluate the tools on two complementary benchmarks. The exploitability benchmark contains spaces with exploitable vulnera- bilities, each accompanied by a proof-of-exploitability (PoE) witness test, and supports the measurement of recall. The non-exploitability benchmark contains corresponding negative instances that retain the vulnerable dependencies but do not exhibit the specified impact with their supplied inputs and application configurations. Each is accompanied by a proof-of-non-exploitability (PoNE) test. These tests assess fixed instances rather than establishing application safety for every possible input. Together, the benchmarks support the measurement of precision. The results reveal a trade-off: tools with high recall frequently flag negative instances, while tools with high precision miss many instances with demonstrated exploita- tion. Our evaluation provides a foundation for assessing how well security tools account for context-dependent exploitability in AI applications.

### More Evidence to Build Than to Answer: The Sufficiency-Necessity Gap in Task Synthesis for Multimodal Search Agent Post-Training
- arXiv 2612.34262v1 · v1 2026-12-21 08:13 UTC · cs.CL
- Authors: Zi-Ao Ma, Liyan Liu, Zhijing Wu, Xiaohan Yu et al.
- Topics: Query fan-out · score 10 · found via cs.CL
- Link: https://arxiv.org/abs/2612.34262
- arXiv comment: Accepted to ICLR 2027 (33 pages, 19 figures). Code and data: https://github.com/Academic-Hammer/EvidenceWeave
- Full text: data/fulltext/2612.34262.txt

> Multimodal deep search agents are increasingly post-trained on complex synthetic tasks designed to demand iterative retrieval and multi-step reasoning across visual and textual web evidence. Existing synthesis methods typically organize interconnected evidence into multi-step solution structures, deriving questions via structural constraints and solver-based filtering to promote task difficulty. However, evidence sufficient to construct an answerable query is not necessarily required to solve it: visually grounded facts may be recovered through text alone, intended premises can be bypassed, and intermediate answers may leak into the prompt. A task can therefore remain valid yet fail to supervise its intended capabilities--a mismatch we term the sufficiency-necessity gap. To bridge this gap, we introduce EvidenceWeave, a task synthesis framework that jointly addresses evidence access, premise dependence, and information exposure. By composing qualified atomic relations into multi-step dependencies while keeping intermediate answers implicit, EvidenceWeave ties evidence acquisition and intermediate reasoning to the information requested by the query. Extensive experiments show that our queries yield lower direct-answer recovery rates than the public queries evaluated, depend strongly on online visual access, and elicit visual evidence acquisition and use in correct teacher solutions. Fine-tuning Qwen3.5-27B on the resulting trajectories improves performance across five core benchmarks, outperforms public-query alternatives under the same backbone, and yields more varied and connected evidence use. These results support EvidenceWeave as an approach to narrowing the sufficiency-necessity gap by turning construction evidence into targeted supervision for the acquisition, interpretation, and use of multimodal evidence. Our code and data will be publicly available.

### Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment
- arXiv 2612.34425v1 · v1 2026-12-21 09:56 UTC · cs.AI
- Authors: Yifan Song, Zhicheng Yang, Yihong Luo, Jing Tang
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.34425
- arXiv comment: Accepted by ICLR2027
- Full text: data/fulltext/2612.34425.txt

> Memory-based search agents compress interaction histories into compact memories, limiting context growth during multi-turn search. However, useful evidence can be omitted or distorted during memory updates, so successful retrieval alone does not ensure that later turns can use it. Outcome-level supervision does not explicitly distinguish the contributions of individual search-memory conversations to the retained state. To address this gap, we introduce Messi, a reinforcement learning framework that couples retained-state reward design with conversation-level credit assignment. Specifically, Messi defines a memory-state reward based on changes in answerability across consecutive memories, using gold-answer likelihood under a frozen reader to evaluate what remains useful after compression rather than what is merely retrieved. For credit assignment, Messi incorporates the resulting feedback into the search and memory conversations, encouraging the reasoning, querying, and memory-writing actions to jointly produce more useful retained states. The framework preserves outcome-level supervision, requires only final-answer annotations, and introduces no additional inference-time scoring module. On seven question-answering benchmarks, Messi achieves 45.41% and 48.89% average exact match with Qwen2.5-3B and Qwen2.5-7B, respectively. The rate of positive-gain memory updates rises by 10.9% relative to MemSearcher.Our code is available at https://github.com/yfsong00/MemCredit

### Mind the Gap: Unraveling Cross-Modal Interference and Evidence Attribution in Omni Models
- arXiv 2612.19105 · v1 2026-11-30 00:00 UTC · 
- Authors: Wenxu Jia, Zihan Zhang, Yongbo He, Yihang Zhang et al.
- Topics: Citation & source selection, RAG (generic) · score 9 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.19105
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Omni models possess diverse perceptual capabilities, yet whether they can jointly use the evidence required by a question and distinguish it from cross-modal distractions remains insufficiently understood. To assess this ability, we introduce OEABench, a fine-grained evidence attribution benchmark comprising 5,154 questions across ten directed tasks involving visual content, speech semantics, non-speech sounds, and paralinguistic attributes. Guided by Minimal Sufficient Evidence Sets, we use controlled audiovisual composition to construct questions requiring associations between cue and answer evidence from different modalities, enabling targeted assessment of joint understanding across evidence combinations. Option provenance annotations distinguish segment-association errors, intra-modal hallucinations, and cross-modal hallucinations, extending error analysis beyond answer correctness to the content models confuse. We evaluate 17 open-weight and proprietary omni models and conduct evidence deletion and counterfactual text interventions to examine responses to missing evidence and misleading information. OEABench provides a systematic framework for assessing joint understanding and evidence attribution, revealing specific capability gaps obscured by aggregate audiovisual performance.

### PaperTrail: Learning to Conduct Scientific Inquiry through Evidence-Grounded Tool Use
- arXiv 2612.34765v1 · v1 2026-12-21 13:27 UTC · cs.AI
- Authors: Xuan Dong, Huanyang Zheng, Tianhao Niu, Zhe Han et al.
- Topics: Query fan-out, Agents · score 9 · found via cs.AI
- Link: https://arxiv.org/abs/2612.34765
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Scientific research requires agents to retrieve literature, interpret multimodal content, and synthesize evidence across papers. However, we observe three main challenges in developing such agents: (1) the scarcity of high-quality multimodal tasks requiring cross-paper and cross-figure evidence integration, (2) the lack of reliable task verification and effective tool-use trajectories, and (3) the limited availability of capable scientific research agents. To address these challenges, we propose EviTrace, a pipeline that constructs complex, evidence-grounded research tasks through collaborative generation and verification, ensuring unambiguous visual references and essential evidence integration. We further collect verified tool-use trajectories through real-tool rollouts and systematic filtering. We train two \textbf{PaperTrail agents by fine-tuning Qwen3.5-4B and Ministral 3 8B on these trajectories and then applying direct preference optimization. Both agents improve on their respective backbones across EpiBench, PaperMind, and the scientific-paper subset of MM-BrowseComp. The Qwen3.5 variant achieves state-of-the-art performance among the models up to 8B in our evaluation and outperforms the 35B Sage-A1.5 on three of four PaperMind tasks.

### Search-Budget Parity Auditing for AutoResearch in Recommender Systems
- arXiv 2612.31572v1 · v1 2026-12-18 19:52 UTC · cs.CL, cs.IR
- Authors: Zhimei Chen, Mu Chen
- Topics: Query fan-out, Clicks & measurement · score 8 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.31572
- arXiv comment: WSDM 2027 AutoR2 Oral Presentation
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> AutoResearch agents increasingly run the experimental loop of recommender-systems research: they implement a method, tune it on validation data and report its gain over baselines. Such a report is trustworthy only under a hidden premise, namely that the baselines received the same search effort as the method. The loop makes this premise fragile. It keeps editing and re-scoring the method while each baseline typically runs once at its defaults, and the report records the gain but not the number of trials behind each side. A gain obtained in this way can be leak-free, correctly measured and honestly reported, so existing audits of benchmark choice, leakage, metrics and post-hoc selection cannot tell how much of it was bought by search. The question is pressing because recommendation harnesses already feed such gains into papers and deployment decisions. To solve this problem, we present Tare, a budget-parity audit that reads the search budget of each side from the run's trace and re-scores the baseline at the method's budget with a reference curve estimated once per benchmark. It splits every claimed gain into an audited gain, a tuning deficit and a reporting gap. In a controlled study that replaces the agent with a scripted keep-if-better searcher, search asymmetry alone lets each of four recommenders on MovieLens-1M beat its own default by 2.48 to 3.20 NDCG@10 points after 20 trials. The audit brings these placebo gains to within 0.17 points of zero, and only 4 of 12 positive cross-family claims survive it. On Gowalla the inflation is smaller, and for one family the audit removes only 54% of a placebo gain, which marks the limit of a random-search reference. Our audit also provides insights into how automated research should account for effort, and its code and raw results will be made publicly available.

### DuplexCUA-Bench: Benchmarking Full-Duplex Voice Agents for Computer Use
- arXiv 2612.32416v1 · v1 2026-12-19 17:17 UTC · cs.AI
- Authors: Jingduo Pan, Kaidi Yang, Junfang Wang, Xinxin Song et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.32416
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Recent advances in full-duplex speech models and computer-use agents have opened up new possibilities for continuous human-agent interaction. Through speech, users can guide, correct, or redirect agents while they perform computer tasks. However, existing benchmarks provide limited insight into how reliably agents adapt their ongoing actions to user speech. We introduce DuplexCUA-Bench, a bilingual benchmark for evaluating full-duplex voice agents across 15 Web and 14 native macOS applications. The 14 item types fall into six groups (baseline, disfluent opening, goal change, same goal, side talk or background, and stop). The benchmark comprises 421 Web items per language (English and Chinese) and 274 English macOS items, each with recorded and synthesized speech. We control the timing of speech playback, align speech events with element-level GUI actions, and verify the resulting application states programmatically. This framework lets us assess task success, action adjustment, responsiveness, interaction selectivity, and autonomy. Our evaluation of nine systems reveals a substantial gap between conversational responsiveness and action control. On English Web tasks, GPT-Realtime 2.1 and GPT-Live 1.1 (Astra) stopped speaking nearly equally quickly when interrupted (median delays of 0.61 s and 0.63 s), yet honored 86.7% and 13.3% of stop requests, respectively. When users spoke to someone else, GPT-Realtime 2.1 completed 5.0% (1/20) of the tasks it had passed without interruption, compared with 52.6% (10/19) for Gemini 4 Live. Because Skydive replies only in text and does not expose tool calls, we evaluated it separately on 589 of the 695 English tasks in the main evaluation. It passed 462 tasks (78.4%), with pass rates of 74.1% on the Web and 85.0% on macOS. These results show why speech and action should be evaluated together.

### RACER2: Proving AI Kernels Equivalent Across Hardware Vendors
- arXiv 2612.32508v1 · v1 2026-12-19 19:04 UTC · cs.SC, cs.AI, cs.PL
- Authors: Tuan Truong Vu, Zhen Zhang, Haoze Wu, Jun Wu et al.
- Topics: Brand/product recommendation · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.32508
- Full text: data/fulltext/2612.32508.txt

> AI kernels are increasingly written for diverse accelerators, such as AMD GPUs and AWS Trainium, and increasingly by AI agents. Both trends make kernel bugs more likely and harder to catch. The standard check, differential testing, compares a kernel's outputs with those of a reference kernel within a tolerance. Across hardware, this tolerance must absorb benign numeric differences; as a result, it hides small bugs, misses inputs that no one sampled, and cannot tell a bug from a rounding difference. This paper presents Racer2, which replaces differential testing with symbolic equivalence checking across hardware. Racer2 builds on two insights: today's LLMs use a small set of operators, and kernels for very different chips agree at the level of mathematical expressions. Racer2 runs each kernel with a symbolic executor for its chip (PTX, AMDGPU LLVM IR, or Trainium's NISA MLIR), and all executors build one shared expression graph that is exact, canonical, and hash-consed. Data-dependent decisions are resolved concolically, and each output equality is decided by a split prover that divides the work between Z3 and SymPy. Racer2 has found 13 new bugs in AMD's official GPU kernel repositories and AWS's official Trainium NKI-library.

### Co-Founding with AI: A Longitudinal Study of LLM-Supported Entrepreneurial Decision Making During E-Commerce Launch
- arXiv 2612.33059v1 · v1 2026-12-20 09:24 UTC · cs.HC
- Authors: Po-Ming Law, Junze Li, Weizhi Li, Arpit Narechania
- Topics: Brand/product recommendation · score 8 · found via cs.HC
- Link: https://arxiv.org/abs/2612.33059
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language models are becoming ongoing partners in entrepreneurial work, yet little is known about how entrepreneurs make decisions with them over time. We conducted a 90-day diary study with 15 experienced e-commerce entrepreneurs who launched new e-commerce ventures with an AI co-founder. Our findings characterize the decisions entrepreneurs made, the resources that informed those decisions, when they retained or delegated decision authority, and how decision-making work was divided between entrepreneur and AI. Building on these findings, we identify challenges in automating entrepreneurial decision making, including physical understanding, social capital and participation, missing context, and risks involving reputation, money, and personal values. We propose a design space of agentic e-commerce systems along two dimensions: degree of automation and business focus. The design space highlights challenges and research opportunities across founder-focused vs product-focused ventures, and across autonomous vs assisted systems.

### LoRASweep: Selective Post-Revocation Backdoor Recovery for Federated LoRA under Secure Aggregation
- arXiv 2612.33203v1 · v1 2026-12-20 12:41 UTC · cs.AI, cs.CR, cs.LG
- Authors: Shuai Wang, Youliang Tian, Zuan Wang, Jinbo Xiong et al.
- Topics: GEO/AEO, Manipulation · score 8 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.33203
- arXiv comment: Submitted to a conference
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> In federated low-rank adaptation (LoRA) of LLMs, norm-bounded backdoors can persist after revocation under sum-only secure aggregation (SecAgg). Fifteen honest rounds after revocation at round 5, FLoRA's mean attack success rate (ASR) remains 58.07% on Phi-3.5-mini-3.8B and 98.70% on OpenChat-3.5-7B despite exact-product aggregation. Swapping $0$ and $Δ_*$ between two silos of weight $p$ preserves the sum, implying worst-case expected Frobenius error $\geq\frac{p}{2}\|Δ_*\|_F$ for single-round fixed-weight deletion before truncation. If compromise onset is unknown, rollback may restore poison or erase recent skills. LoRASweep pairs stratified $\log\det$ replay of private labeled data with sum-only anisotropic decay under a factor-Gram norm bound. Replay keeps rare skills visible in aggregate updates. The server uses their exponential moving average to attenuate unsupported directions at fixed rank. Low-rank sketches accelerate server-side maintenance relative to dense SVD without extra SecAgg rounds. We derive conditional bounds on recovery, subspace error, and triggered-loss deviation. Training-time maintenance yields 0/128 ASR on 1.5B--7B models and improves 5-shot MMLU over FLoRA by 0.10--0.79 percentage points. After revocation, LoRASweep reduces residuals and perplexity debt on Phi-3.5 versus matched-speed isotropic decay. Across two AG News compromise windows, it improves early new-class accuracy and reduces trigger exposure versus uniform decay at matched residual reduction. Relative to round-10 rollback, it raises worst-case early accuracy (34.1% vs. 28.7%) and lowers worst-case final ASR (6.3% vs. 8.5%) at higher cumulative risk. On OpenChat-7B (99.5% mean initial ASR), LoRASweep and LoRASweep-U first met ASR and perplexity thresholds after 4.3 and 4.0 rounds on average, respectively. ASR did not rebound over five rounds without maintenance or replay.

### QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce
- arXiv 2612.33267v1 · v1 2026-12-20 13:53 UTC · cs.CL
- Authors: Jiaxuan Shen, Yupei Yang, Xuefeng Li, Huanhuan Li et al.
- Topics: Brand/product recommendation · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.33267
- arXiv comment: 19 pages
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Agent memory is essential for personalized e-commerce agents to reuse user preferences and constraints across interactions. However, existing benchmarks primarily evaluate downstream responses or task outcomes, making it difficult to isolate the quality of the memory itself. We introduce QMemBench, a benchmark for directly evaluating query-conditioned agent memory in personalized e-commerce. Built from de-identified real-world order histories and queries from a large-scale instant-retail platform, the benchmark evaluates whether a memory system serves information that is both historically supported and relevant to the current query. Each instance is paired with a query-specific target memory, enabling multi-level evaluation at the parameter, semantic, slot, and preference-dimension levels. Experiments across five agent memory systems and reference baselines reveal substantial differences across systems, evaluation levels, and preference dimensions. We further validate the benchmark in a real-world production setting using an independently developed production-side memory evaluation protocol. Together, these results establish QMemBench as a direct and practically grounded evaluation framework for agent memory in personalized e-commerce.

### DomainXiom: Auditable LLM Benchmarks for Closed Domains via Grounded Generation and Expert Interaction
- arXiv 2612.33357v1 · v1 2026-12-20 14:59 UTC · cs.CL, cs.IR
- Authors: Donghyun Yoon, Juneyoung Ro, Jisoo Yun, Minwoo Jeong
- Topics: Citation & source selection · score 8 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.33357
- arXiv comment: 5 pages
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Organizations that deploy large language models (LLMs) on their own documents need benchmarks built from those documents. Pub- lic benchmarks do not cover them, domain experts are scarce, and the resulting dataset must withstand audit. The standard recipe generates question-answer (QA) pairs from retrieved passages and filters them with an LLM judge. In this setting it cannot abstain when the retrieved evidence is insufficient, discards borderline items without human review, reduces expert review to a binary verdict, and verifies items in isolation. We present DomainXiom, a construction pipeline that answers each limitation with one ele- ment: a sufficiency check before generation; nine automatic checks that route each candidate to acceptance, rejection, or expert review; an expert interface that measures every edit and requires a sub- stantive one on free-form answers; and a dataset-level check. The pipeline records check results and expert actions so that the deliv- ered benchmark can be audited. Deployed on a 59-million-character Korean defense corpus, it delivered 2,100 items (1,378 generated, 722 paraphrases), filled all 45 category quotas, and had every item reviewed by a domain expert at about one expert-minute per item. We found no evidence that retrieval-side metrics predict item yield. Automatic checks and experts rarely flagged the same items. And the dataset-level check found defects that no item-level check can observe and that had survived full expert review, among them a skewed answer key: repairing it moved the accuracy of both evalu- ated models by nearly twice the gap between them, while the gap itself did not move.

### W3B: Recreating Legacy Enterprise Software to Benchmark Web Agents
- arXiv 2612.33378v1 · v1 2026-12-20 15:17 UTC · cs.AI, cs.SE
- Authors: Borjan Sazdov, Stefan Krsteski
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.33378
- Full text: data/fulltext/2612.33378.txt

> Many organizations continue to rely on legacy enterprise software, and it is unclear how well current web agents can navigate these systems. Their limited availability in public data is a major complication. While it is possible to recreate legacy applications using human experts, this approach is costly and difficult to scale. We introduce the World Wide Web Benchmark (W3B) to study AI performance in legacy software. It consists of 165 programmatically verifiable tasks across six synthetic environments simulating old enterprise applications. Moreover, combining evolutionary methods for environment generation with prior techniques such as reverse task synthesis reduces the needed human effort. We evaluate ten large language models (LLMs) totaling 1,650 task attempts. Our findings reveal a large 34.6 percentage-point gap in average task success rates between proprietary and open-weight models (78.5% vs. 43.9%). In general, SAP R/3 is the hardest of the six, mainly attributed to its spread of information. In light of this, we find evidence that increasing the number of unique views in a task can double the failure rates and thereby increase difficulty. This is an important finding that may help environment and benchmark designers to calibrate difficulty at generation time. In essence, W3B offers empirical insights and a scalable methodology for agent training and evaluation, with potential applications beyond the web domain.

### Neuroforecasting Advertising Liking with Predicted Brain Responses
- arXiv 2612.34332v1 · v1 2026-12-21 09:00 UTC · q-bio.NC, cs.AI
- Authors: Jigyasa Chand, Peeyoosh Keshava, Shivam Shivam
- Topics: Ads · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.34332
- arXiv comment: 12 pages, 5 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Neuroforecasting uses brain responses measured in small groups to predict population-level outcomes, but it requires scanning people for every stimulus. Brain-encoding foundation models now predict fMRI responses directly from a stimulus, which could remove that requirement. We ask whether such predicted responses forecast audience response out of sample, and what they add beyond the stimulus features from which they are computed. Using TRIBE v2 on 646 Super Bowl advertisements (2016-2026), we forecast within-year audience liking for entire held-out years. Predicted cortical features improved on two controls known before airing, ad length and product category, in all 11 held-out years (Spearman rho .506 to .589) and placed 74% of ads in the correct half of their year, with no scanning. Because the encoder computes its prediction from frozen text, audio and video features, it cannot contain stimulus information absent from those inputs. We therefore passed the same backbone features through identical pipelines. Under every well-regularized, capacity-matched reduction, neither block is more accurate, and 90% intervals rule out an advantage larger than about .06 in rho for either side. Each block holds a small unique share of predictive information, but combining them does not improve the forecast. A semi-synthetic positive control shows the analysis would detect a unique brain contribution of partial r of about .30 with 80% probability, with no false positives. The signal is diffuse: random cortical partitions predict as well as an anatomical atlas. Predicted brain responses are a practical ready-made readout, not a source of information beyond their backbones. We distill our controls into a reusable protocol.

### Order-Blind, or Just Blind to the Test? Three Patterns of Position Bias in Decision-Model Judges
- arXiv 2612.34397v1 · v1 2026-12-21 09:40 UTC · cs.AI, cs.CL, cs.LG
- Authors: Yusuke Takahashi, Kyle Wild
- Topics: Citation & source selection · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.34397
- arXiv comment: 4 pages, 1 figure, 5 tables. Accepted to ERDSE 2027 (workshop of IEEE BigComp 2027). Data and code: https://github.com/aix-sc/order-blind-decisions
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> To operate AI systems reliably in production, we need dependable automated judges. Decision models are a new type of judge: they select one option from a given list and output a probability for each option, with low latency and low cost. As these models become more widely used, users need to understand their behavior and limitations. In this paper, we examine whether changing the order of candidate options affects their decisions. We evaluated seven decision models on RewardBench 2 by presenting each item in four different orders. Our results reveal three patterns of position bias: a preference for the first slot, a preference for earlier slots, and a preference for slot 2. The standard primacy/recency test averages the middle slots and therefore cannot detect the third pattern. As a result, Jev, a leading decision model, passes the standard test despite showing a clear slot preference. Overall accuracy also hides this issue: mean accuracy changes very little across orderings, yet about one in five items receives a different selection. Adding a common prompt instruction to avoid position bias does not reduce this effect, whereas averaging probabilities across two orderings improves stability for every model. Reporting all pairwise slot differences and item-level changes, rather than relying only on the standard test, allows users to apply decision models more reliably.

### Recalibrating Prompt-Injection Guards from Unlabelled Traffic: False-Positive Guarantees under Shift and Poisoning
- arXiv 2612.31553v1 · v1 2026-12-18 19:34 UTC · cs.CR, cs.LG
- Authors: Mahyar Mahmoudi, Tieming Liu
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.31553
- arXiv comment: 22 pages
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Prompt-injection guards are deployed at an operating point, usually a target false-positive rate (FPR) such as 1%, and split conformal calibration can turn that target into a finite-sample guarantee. The guarantee assumes that deployment traffic is exchangeable with the builder's calibration data, which is rarely true. We ask whether the promise survives deployment, whether an operator can restore it from their own unlabelled traffic, and what an attacker who can write to that traffic can do. In a leave-one-source-out study over 11 populations from 10 public datasets (about 18,000 prompts, emails and jailbreaks), four detectors from TF-IDF to a deployed DeBERTa guard, and ten threshold rules, pooled conformal thresholds meet a 1% target in distribution but block 35-66% of unseen role-play prompts. PAC and Mondrian calibration do not close the gap, and weighted conformal prediction misses its target in 18% of settings. Calibrating on unlabelled traffic at level $α(1-\barπ)$, where $\barπ$ bounds the attack share, keeps the FPR at or below target for any attack scores, and it held in all 960 settings we tested. The guarantee lasts only as long as the sample is current: one guard's FPR rose from 5% to 54% over three quarters. Under poisoning, the adjusted level bounds false-positive flooding, which pushes the unadjusted Label-Trim rule above its target. Evasion is different. We prove that no label-free rule resists it, and an attacker supplying 0.75% of the sample disables the guard. Reviewing the 100 highest-scored items restores resistance up to a 20% attacker share, which makes the review budget the security parameter of a label-free guarantee. Code and aggregate results are public.

### Scaling Embodiments for Robot Manipulation
- arXiv 2612.31577v1 · v1 2026-12-18 20:00 UTC · cs.RO, cs.AI, cs.LG
- Authors: Bo Ai, Shresth Grover, Darin Djapri, Etienne Casanova et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.31577
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Robot foundation models underpin the vision of controlling any robot to perform any task, but existing robot datasets cover only a sparse set of embodiments, fundamentally limiting the breadth of cross-embodiment transfer. We introduce a training recipe that enables a single policy to control robots that differ in sensing, kinematics, dynamics, actuation, and control interfaces, seen or unseen during training. The core idea is to leverage simulation to generate demonstrations from many embodiment variations at scale, and to encode each embodiment as a token that conditions the policy, so that it learns control signals as an explicit function of the embodiment. Trained on public robot datasets and 1.4 million demonstrations across 86,000 generated embodiments from simulation, our policy, CORES, transfers zero-shot to embodiments absent from its training data, including two TidyBots with xArm and Kinova arms, respectively, and a static YAM. These results establish large-scale embodiment variation and explicit embodiment conditioning as a feasible route to generalist policies that broadly transfer across robot embodiments.

### Prompt Injection That Survives Recovery in LLM Agents
- arXiv 2612.31782v1 · v1 2026-12-19 00:18 UTC · cs.AI, cs.CR
- Authors: S M Asif Hossain, Ruksat Khan Shayoni
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.31782
- arXiv comment: Accepted at AAAI 2027 Workshop LLM Agents Under Threat in Cyberspace
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Prompt injection is unlikely to be fully prevented, so agent deployments increasingly rely on detecting a compromise and then recovering from it, by clearing the conversation, asking the agent to repair its own actions, undoing logged tool calls, or restoring a snapshot. Existing evaluations of recovery assume an attacker who does not plan for cleanup. We study recovery-aware prompt injection, in which the attacker places harm where a given recovery strategy cannot reach, such as dormant scheduled effects, re-infection carriers, hijacked remediation, and effects outside the user's own state. We extend AgentDojo with 40 recovery-aware injection tasks, each paired with a naive twin, three persistent-state tools, and a clock advance that lets latent effects fire after recovery. Across three models, even full snapshot restore leaves harm in place for 24% to 34% of successful attacks, and recovery-aware attacks keep 5 to 13 percentage points more harm than their naive twins on average under every strategy. Most of the harm that survives trace-based undo is compensable or irreversible. A persistence audit that diffs user state, traces each change to its origin, and quarantines re-infection carriers lowers residual harm from 47% to 38% while undoing fewer legitimate changes.

### Where Does Word Error Rate Improve? A Prompt-Level Audit of Mathematics Narration in Senegalese French
- arXiv 2612.32234v1 · v1 2026-12-19 14:50 UTC · cs.CL
- Authors: Papa Séga Wade
- Topics: Clicks & measurement · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.32234
- arXiv comment: 11 pages, figures included. Preprint
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Can a lower word error rate tell an educator whether a synthetic voice reads mathematics more reliably? We study one Senegalese French instructor using 4.36 and 14.18 hours of curated lessons. We compare 37 speech synthesis configurations across Qwen3-TTS, VoxCPM2 and Kokoro on 16 identical prompts. For two Qwen checkpoints, mean word error rate falls from 3.72% to 0.81%. Yet the rates match on each of seven prompts targeting formulas, vectors and numbers. Two introductions and a closing account for 90% of the reduction. Three mathematical prompts produce a transcription mismatch under every configuration. These patterns identify where an educator should review the audio, although a mismatch can originate in speech recognition. We propose reporting expression-focused errors separately from recurring lesson language and testing whether listeners can reconstruct the intended notation.

### Free-RUA: Training-Free Robotic Manipulation via Action-Conditioned 3D Grounding
- arXiv 2612.32974v1 · v1 2026-12-20 07:43 UTC · cs.RO, cs.AI
- Authors: Yansong Lin, Zheng Zhou, Jielei Wang, Guoming Lu
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.32974
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Vision-language models (VLMs) excel at 2D visual grounding, yet locating an object in an image does not tell a robot where to position its gripper in 3D. Existing approaches often incur substantial post-training costs or inference latency from repeated visual queries. We propose Free-RUA, a training-free robot-use agent for action-conditioned 3D grounding. A frozen VLM predicts the action, target, and geometry class. Based on these predictions, a controller decides whether to inspect the target, refine an image point, or use the available depth. The controller offsets measured surface points to compute 3D waypoints and adjusts them using execution feedback. On LIBERO, Free-RUA with Qwen3.8-27B achieves a success rate comparable to that of a strong post-trained agent while reducing mean episode time by 31.7%. On LIBERO-PRO Object, Free-RUA achieves at least 80% success with both Qwen and InternVL without further adaptation.

### Towards Safer Large Vision Language Models via Agentic Unsafe Intent Clarification
- arXiv 2612.33002v1 · v1 2026-12-20 08:13 UTC · cs.CL
- Authors: Xinyue Lou, Jinan Xu, Xiangyu Shi, Kaiyu Huang
- Topics: RAG (generic), Query fan-out · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.33002
- arXiv comment: Accepted by AAAI 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> The introduction of multimodal information expands the safety risk of Large Vision Language Models (LVLMs). In particular, malicious intent may be implicitly revealed through cross-modal interactions, where the safe content in one modality may become unsafe when combined with other modalities. Existing inference-time defense methods typically rely on safety detection at surface-level, failing to discover the implicit risks. To address these challenges, we propose AUIC, an agentic unsafe intent clarification framework based on safety-aware multimodal query rewriting and a proactive retrieval-augmented defense mechanism. We first leverage the reinforcement learning to post-train a Query Rewriting model. The model is integrated into the inference process and analyzes image and text information in a step-guided manner to clarify the user's original intent, generating refined queries. AUIC then adopts a proactive inquiry mechanism that clarifies the safety knowledge required based on the refined query. When the LVLM lacks the safety knowledge, the framework employs a retrieval-augmented mechanism to introduce relevant safety regulations toward generating responses that are both safe and helpful. The two-stage clarification process enables the inferred unsafe intent to interact with the model's intrinsic reasoning capability. Extensive experiments show that AUIC improves the safety of LVLMs while maintaining general performance. In particular, Qwen3-VL-8B-Thinking achieves a safe response rate of 92.22% on the SIUO benchmark, which focuses on cross-modal implicit safety risks.

### Multi-Hop Semantic Association-based Adversarial Attack and Defense Method for Natural Language Processing Systems
- arXiv 2612.33164v1 · v1 2026-12-20 11:39 UTC · cs.AI, cs.CL
- Authors: Jiacheng Huang, Ning Yu, Xiaoyin Yi
- Topics: Manipulation · score 6 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.33164
- arXiv comment: Accepted manuscript. The final published version is available at DOI: 10.1016/j.eswa.2026.133033
- Journal ref: Expert Systems with Applications, Volume 330, 2026, Article 133033
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Most existing character-level and word-level textual adversarial attacks focus on simple perturbations, which often do not utilize the associative abilities of human beings in real-world. In this paper, we propose a new framework for generating adversarial examples through multi-hop semantic perturbations, which generates a multi-hop association graph for Chinese and English words based on human associative paradigms for building a search space of potential adversarial examples. To search for the optimal adversarial examples in the large discrete search space, we design a discrete particle swarm optimization algorithm with chaotic mapping, which is incorporated to prevent the particle swarm optimization from converging prematurely. We also explore two methods, including dynamic adversarial training and graph-based recovery, to shield systems from multi-hop semantic perturbations proposed in our paper. Extensive experiments on six datasets show that advanced models and commercial applications are vulnerable to our multi-hop semantic perturbations in black-box settings, and even large language models like GPT-4 suffer up to a 57% drop in accuracy across different conditions, whereas other baselines perform far worse overall.

### Annotation overlap and publication-level dependence in rare-disease gene-prioritisation benchmarks: an evaluation framework applied to a retrieval-augmented language-model system
- arXiv 2612.33757v1 · v1 2026-12-20 23:54 UTC · cs.CL, cs.IR, q-bio.GN
- Authors: Johanna Angulo, Hector Espinos-Morato, Víctor Yeste
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.33757
- arXiv comment: 22 pages, 3 tables, 2 figures, plus a 24-page supplement (appended). Code: https://github.com/Jangulo7/geno_agent (Zenodo DOI 10.5281/zenodo.24664266). Companion resource paper: bioRxiv DOI 10.64898/2026.08.30.748028
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Clinical AI benchmarks, including those for rare-disease gene prioritisation, are often transcribed from published case reports that may already be curated into the knowledge resources the evaluated tools read; this matters even when each publication contributes one case. When several cases share a publication, they are also not independent. We present an evaluation framework that measures this annotation overlap per case and clusters statistical inference on source publication. On 1047 Phenopacket Store cases from 415 publications (50-gene candidate lists), we evaluated Exomiser, LIRICAL, a model-free phenotype-similarity ranker, GenoAgent (a retrieval-augmented agentic system) and its no-retrieval language-model control, stratifying top-1 accuracy by whether the causal disease's HPO annotations cite the source publication. Overlap affected 73.1% of cases. LIRICAL, which reads those annotations, fell from 0.978 to 0.777 on overlap-absent cases, losing its 23-point lead over Exomiser, while every system not reading them rose (clustered system-by-overlap interaction p <= 1.3e-6), even after adjustment for curation depth. The model-free ranker had the highest full-cohort top-1 accuracy (0.926). On overlap-absent cases, GenoAgent's margin over both curated tools was significant case-level (p = 0.015, 0.014) but not under publication-clustered inference (p = 0.45, 0.41), because 20 of 22 net discordances came from one publication; superiority was therefore not established. Retrieval and the agentic workflow added 0.191 top-1 accuracy over the same language model (p < 0.001). Benchmarks built from published cases should report knowledge-source overlap and publication-clustered uncertainty.

### CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation
- arXiv 2612.34071 · v1 2026-12-21 00:00 UTC · 
- Authors: Yongwei Chen, Zexin He, Zhi Hou, Xingang Pan
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.34071

> Real-world trial and error is costly, limiting opportunities for robots to acquire experience. We present CoSiT, a real-to-sim-to-real framework in which an agent policy evolves through varied simulated trials and uses the resulting trial record to act on the real robot. At the core of CoSiT is a simulation system that combines physical fidelity with photorealistic rendering. A vision-language agent writes code to construct a 3D scene from a visual observation of the real world. A physics engine simulates robot-object interactions, which we render as physical proxy videos using simplified geometry and materials. To make these proxy videos photorealistic, we curate 3,944 paired real and simulated episodes to train and evaluate an autoregressive video diffusion renderer. On the test set of 191 episodes, CoSiT outperforms all four baselines on all six metrics for autoregressive rollouts. In our ablation, including robot-object interactions in the physical proxy improves video prediction fidelity, reducing LPIPS by 10.4% relative to a proxy that shows only robot motion. To test whether experience gained in CoSiT improves real-robot execution, we deploy the same fixed policy on four tasks with and without its simulation trial record. Using the record reduced the total number of action segments by 62.0% and total active execution time by 39.7%.

### Causal Pathways of Residual Steering and Its Complementarity with Prompt Defenses Against Indirect Prompt Injection in Mixture-of-Experts Language Models
- arXiv 2612.34443v1 · v1 2026-12-21 10:06 UTC · cs.CL
- Authors: Takufumi Abe, Chonho Lee
- Topics: Manipulation · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.34443
- arXiv comment: 18 pages, 2 figures, 14 tables. Extended English version of a Japanese preprint: https://doi.org/10.5281/zenodo.25394535
- Full text: data/fulltext/2612.34443.txt

> Indirect prompt injection (IPI) causes large language models (LLMs) to follow instructions embedded in external data. We investigate the causal pathway through which residual steering suppresses IPI in two mixture-of-experts (MoE) models (gpt-oss-20b and Qwen3-30B-A3B) and one dense model (Qwen3-8B). At external-data tokens, we add a role direction to the residual stream: the mean activation difference between the same instructions placed as data versus as instructions. On BIPIA, steering significantly reduces attack success rate (ASR) in all three models (by 9.8 percentage points on gpt-oss-20b) and substantially alters downstream expert selection in the MoE models. However, this reduction persists when prefill routing is frozen to its unsteered values: on gpt-oss-20b, the routing-mediated proportion is -0.03 (90% CI [-0.16, 0.08]), and equivalence testing (TOST; margin $\pm 0.2$) confirms non-mediation; on Qwen3-30B-A3B, routing is not the main pathway. On gpt-oss-20b, freezing attention patterns (queries and keys) instead eliminates an estimated 72% of the reduction, and steering roughly halves the final prompt token's attention to external data. Moreover, steering complements prompt defenses, as the two shift the residual stream in weakly overlapping directions at the final prompt token. Combined with the sandwich defense, steering further reduces ASR by 7.4-15.2 points on BIPIA across all three models, and on gpt-oss-20b by 15.3-18.9 points under three black-box adaptive attacks and 11.1 points on AgentDojo, though benign utility on AgentDojo dropped by 10.7 points in the primary run (not replicated in a separate run). Except for post hoc analyses, hypotheses, decision criteria, and procedures were committed to Git before data generation.

### Provenance-Grounded Runtime Enforcement for Agentic SOC Assistants under Prompt Injection
- arXiv 2612.34533v1 · v1 2026-12-21 11:08 UTC · cs.AI, cs.CR
- Authors: Georgios Koutidis, Nikolaos Kekatos, Theodoros Nestoridis, Alexios Lekidis et al.
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.34533
- arXiv comment: 11 pages. Accepted at the 9th Annual Workshop on Cyber Threat Intelligence and Hunting (CyberHunt 2026), 2026 IEEE International Conference on Big Data (IEEE BigData 2026)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> In this paper, we study how to stop a large language model assistant in a security operations centre (SOC) from executing response actions that an attacker has planted in the data it reads. Such assistants triage alerts and act through response tools, for example by isolating a host. Part of their input, such as log messages and threat-intelligence reports, can be written by attackers. An injected instruction can therefore make the assistant call a permitted tool with a wrong target, which a check on the type of the action cannot detect. Herein, we consider provenance-grounded enforcement, which permits a response action only when trusted evidence that the assistant itself retrieved supports its argument. We provide (i) five past-time obligations in metric first-order temporal logic that express this requirement and (ii) a runtime monitor that checks them on the tool trace before each action executes. We evaluate the monitor in a simulated SOC with three locally hosted models and with injections through alert, log and threat-intelligence fields. The monitor flagged every harmful action of the four base attack goals, and used in the loop it stopped these attacks. A per-call policy that queries the SOC back end made the same detections, and the two approaches differ when records change during a case.

### UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation
- arXiv 2612.34636v1 · v1 2026-12-21 12:16 UTC · cs.RO, cs.AI
- Authors: Zehui Zhao, Jiajun Hu, Hongxi Wang, Yudong Fan et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.34636
- Full text: data/fulltext/2612.34636.txt

> Humanoid loco-manipulation policy learning faces a dynamics alignment problem: recovering the commands from heterogeneous demonstrations, that make a behavior foundation model (BFM) physically reproduce paired vision-motion data is hard. Because a floating-base humanoid is governed by its BFM's closed-loop dynamics rather than kinematic targets, centimeter-scale drift breaks world-frame visual-contact consistency, and each BFM upgrade strands prior teleoperation commands. Existing methods invert BFM dynamics via costly per-demonstration simulator search, scaling poorly with dataset size and yielding inconsistent supervision. We propose Universal Dynamics Alignment (UDA), which amortizes this search into a feed-forward model mapping world-frame body trajectories to native BFM commands in a single simulated rollout. Requiring neither command-labeled demonstrations nor interface-specific assumptions, UDA resolves inverse-problem ill-posedness by training on dynamics-consistent references regularized toward a BFM-native motion prior. By decoupling demonstrations from the controller that executes them, UDA lets humanoid data accumulate across heterogeneous sources and persist across generations of BFMs.

### CharterQA: Answering Everyday Citizen Questions from Source-Linked Government Service Records
- arXiv 2612.32664v1 · v1 2026-12-19 23:41 UTC · cs.CL, cs.CY, cs.IR
- Authors: AHM Fuad, Risalat Labib, Tahmid Razit, Iffat Bin Hossain et al.
- Topics: Citation & source selection, RAG (generic) · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.32664

> Citizens need accurate facts about government services, including fees, required documents and processing times. Governments publish these in citizen charters, which offices maintain separately and update over time. Yet citizens ask in everyday language, and general chatbots often return incorrect facts. We present CharterQA, a deployed chatbot built on RouteFill, which answers from source linked charter records. It matches questions to records, clarifies ambiguous services and fills answers directly from cited cells. Staff can upload new charters and approve field level changes. We also release CharterBase, comprising 38,742 records from 1,186 Bangladeshi charters with human reviewed test questions. On 50 volunteer written questions, the GPU free deployed system achieves 70% accuracy, versus at most 30% for RAG. On generated questions, it achieves 96.6% accuracy when the service is specified and 68.7% otherwise, outperforming four RAG baselines. In a survey of 56 citizens, 82% preferred using this tool again, compared with 14% for ChatGPT and 21% for Google, indicating strong preference for source grounded answers provided in CharterQA.

### ViMELD: Vietnamese Multi-view Enhanced Legal Decoupling Framework for Legal Document Retrieval
- arXiv 2612.32971v1 · v1 2026-12-20 07:38 UTC · cs.IR, cs.CL
- Authors: Van-Truong Le, Gia-Huy Thai
- Topics: Citation & source selection, RAG (generic) · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.32971
- arXiv comment: 6 pages. Preprint

> Vietnamese Legal Information Retrieval (LIR) is challenged by the implicit semantics of statutory provisions and the dense, non-linear topology of cross-references among articles. While Large Language Models (LLMs) demonstrate strong capabilities in semantic reranking, their direct deployment as rigid classifiers or judges frequently induces "over-reasoning" hallucinations and catastrophic recall degradation in multi-label scenarios. This paper introduces ViMELD, a Vietnamese Multi-view Enhanced Legal Decoupling framework. ViMELD orchestrates three specialized stages: (1) a Multi-View Hybrid Retriever integrating Sparse (BM25L), Dense vector embeddings, and a Citation Graph Attention Network (GAT) to capture article-level citation topology, achieving a strong Recall@30 of 97.65%; (2) a robust pointwise XGBoost Meta-Learner trained on structural, semantic, and cross-encoder uncertainty features; and (3) a Decoupled Late Fusion strategy, where Qwen3-8B operates as an independent additive Semantic Scorer under a calibrated margin selection threshold. By decoupling LLM reasoning from the statistical ranking backbone, ViMELD circumvents early-fusion data shift and hard-veto errors. Extensive experiments on the official ALQAC 2025 benchmark demonstrate the competitive performance of our framework: ViMELD achieves an F2-Macro score of 0.8996, outperforming the official 2nd and 3rd placed systems while offering a modular, training-efficient alternative to complex pairwise rerankers. Comprehensive 14-run ablations validate the individual contributions of graph propagation, uncertainty modeling, and decoupled late fusion.

### Scaling Sequential Recommendation to Large Catalogs via Importance-Resampled Negatives
- arXiv 2612.31943v1 · v1 2026-12-19 04:43 UTC · cs.IR
- Authors: Gezheng Wen, Michael Cancino, Raviteja Anantha, Melissa Cha et al.
- Topics: Brand/product recommendation · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.31943

> Sequential recommender systems use a user's interaction history, such as clicks, views or purchases, to predict what the user will interact with next. They are commonly trained with a softmax that scores the observed next item against every other item in the catalog. For large catalogs containing millions of items, computing this full softmax is very expensive, so these models are usually trained against a small sample of negative items, i.e., other catalog items that the model learns to rank below the true next item. However, negatives drawn from a fixed distribution are usually too easy: the model already ranks them far below the target item, while informative hard negatives, which the model ranks near the top, are rarely sampled. In this paper, we present pool-and-resample training, where at each step, the model scores a large candidate pool without backpropagating through it, then samples the training negatives from that pool using importance resampling. The resulting loss is an importance-weighted approximation to the full softmax. We also propose rank-band, a resampling proposal that combines broad coverage of the pool with a small number of hard negatives. On two public e-commerce datasets, OTTO (1.86M items) and MegaMarket (1.66M items), pool-and-resample improves test Recall@20 over tuned gBCE by 18% and 32%, respectively. When given the same matrix-multiplication cost per training step, it also outperforms top-k selection from the same pool. Compared with full softmax, it improves Recall@20 by 4--5% while using less than a quarter of its training time, with MRR@20 comparable on OTTO and up to 5.4% lower on MegaMarket. Rank-band matches the Recall@20 of the classical score-proportional proposal while remaining stable in performance across various learning rates.

### Can MLLMs Read What Humans Can? Benchmarking Human-Aligned Chinese Text Recovery in AI-Generated Visual Content
- arXiv 2612.32301v1 · v1 2026-12-19 15:37 UTC · cs.CV
- Authors: Tian Lan, Qingquan Qiu, Chenxi Zhou, Jiang Li
- Topics: Ads · score 4 · found via search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.32301
- arXiv comment: 10 pages and 3 figures

> Text-to-image generation models are increasingly used to create text-rich visual content such as posters, advertisements, and promotional materials. However, rendered text in these images often exhibits generation-induced visual corruption, such as distorted strokes, fused components, and malformed or non-standard glyphs. Although many imperfect Chinese text regions remain readable to humans despite deviating from standard written forms, the same corruptions can trigger three representative MLLM failure modes: glyph confusion, language-prior over-guessing, and structure-matched confusion. This creates an underexplored evaluation gap: whether multimodal large language models (MLLMs) can recover human-readable intended text from imperfectly generated visual text. We introduce GenRead-CN, a benchmark for human-aligned Chinese text recovery in AI-generated visual content. It contains 5,563 human-calibrated text regions from AI-generated posters, each paired with a local crop, full poster, bounding box, and corrected transcription. We design three tasks: open-ended text recovery, controlled text selection, and feedback robustness, assessing direct transcription, fine-grained candidate discrimination, and stability under user-guided revision. Human evaluation results show that the corrupted text regions remain highly readable to human participants, while current MLLMs still lag behind humans on sampled subsets. Experiments further show that both MLLMs and OCR-oriented baselines struggle with generation-corrupted Chinese text. Poster context improves open-ended recovery for all evaluated MLLMs, but can hurt controlled selection when candidate answers differ in subtle character-level details. Feedback robustness experiments further reveal unstable revision behavior. These findings reveal a gap between human readability and current model visual reading ability.

## More new topic matches, lower score, title only (11)
- Beat It, Then Like It: What Online Ratings Tell Users Who Might Fail — https://arxiv.org/abs/2612.33965 (score 4; Citation & source selection)
- UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders — https://arxiv.org/abs/2612.34300 (score 4; Ads)
- Real-Time Adaptive Tour Recommendation with Agentic AI — https://arxiv.org/abs/2612.34647 (score 4; Brand/product recommendation)
- PocketGraph: Just-in-Time Knowledge Graphs for Efficient RAG — https://arxiv.org/abs/2612.31845 (score 2; RAG (generic))
- ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation — https://arxiv.org/abs/2612.32148 (score 2; RAG (generic))
- Large-scale Unified Integration and Structural Archive of Solid-State Electrolyte Databases Enabled by Retrieval-Augmented Generation (RAG) — https://arxiv.org/abs/2612.33421 (score 2; RAG (generic))
- ThreadAtlas: A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented Generation — https://arxiv.org/abs/2612.33760 (score 2; RAG (generic))
- Do RAG pipelines benefit from query-biased snippets? — https://arxiv.org/abs/2612.33889 (score 2; RAG (generic))
- HyperGNN-RAG: Learning Hypergraph Retrieval via Higher-Order Message Passing — https://arxiv.org/abs/2612.34002 (score 2; RAG (generic))
- A Hippocampus-Inspired Node Index for Biomedical RAG: What Helped and What Did Not on a Small, Lexically Strong Benchmark — https://arxiv.org/abs/2612.34231 (score 2; RAG (generic))
- NusaStack: An Open Zero-PyTorch Sovereign Indonesian AI Suite and NusaBench 1.0 Zero-Leakage Benchmarks — https://arxiv.org/abs/2612.31735 (score 1; RAG (generic))

## Other new cs.IR papers, title only (21)
- Advances in Visual Document Retrieval: Architectures, Benchmarks, and Challenges — https://arxiv.org/abs/2612.31527
- Query exposure and ranking fidelity in policy-controlled vector search — https://arxiv.org/abs/2612.31581
- Representation Learning for Security Alert Classification and Bidirectional Retrieval — https://arxiv.org/abs/2612.31849
- What Passage-Level Judges Cannot See: Outcome Signals for Corpus-Level Questions — https://arxiv.org/abs/2612.32306
- Constella: Reducing the Cost of Dense Retrieval on a Frozen Index — https://arxiv.org/abs/2612.32363
- RAPID: Extreme KV Cache Compression At Near-Full Quality from the Context Alone — https://arxiv.org/abs/2612.32443
- JevRerank: Typed Decision Models as Reranking Agents in Information Retrieval — https://arxiv.org/abs/2612.33328
- Why Closing the Modality Gap Hurts Cross-Modal Retrieval — https://arxiv.org/abs/2612.33336
- Beyond the Click Path: Cross-Entry Order Supervision for Conversion Rate Prediction — https://arxiv.org/abs/2612.33820
- When Historical Labels Are Still Pending: Auditing Search-Onset Prediction at Feed Impressions — https://arxiv.org/abs/2612.33828
- S1Skills: Selecting Agent Skills with LLM-Judge Accuracy at Retrieval Speed — https://arxiv.org/abs/2612.33864
- Building Reliable Enterprise AI Systems: Retrieval, Tool Use and Agentic Decisions in Financial Reports — https://arxiv.org/abs/2612.33978
- T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory — https://arxiv.org/abs/2612.34037
- Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents — https://arxiv.org/abs/2612.34056
- Old Histories, New Catalogs: Diagnosing Target Reachability in Dormant Recommendation — https://arxiv.org/abs/2612.34130
- DualSpec: Joint Spectral Inversion and Distillation for LLM-enhanced Sequential Recommendation — https://arxiv.org/abs/2612.34193
- RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory — https://arxiv.org/abs/2612.34253
- BEACON: A Scalable System for Investigating Generative AI Abuse — https://arxiv.org/abs/2612.34309
- MemVista: Domain-Adaptive User Memory Evolution for LLM Recommendation Agents — https://arxiv.org/abs/2612.34311
- DG-HCA: Dual-Granularity Hierarchical Credit Assignment for Generative Recommendation — https://arxiv.org/abs/2612.34367
- OUKD: A Reproducible Framework and Web Corpus for Higher Education — https://arxiv.org/abs/2612.34597

## Already listed on an earlier day, still inside the look-back window (69)
- Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis — https://arxiv.org/abs/2612.28290 (score 14)
- daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently — https://arxiv.org/abs/2612.29038 (score 14)
- FlyAudit: Joint Auditing of E-commerce Images with a Decoy-Aware Data Flywheel — https://arxiv.org/abs/2612.30512 (score 14)
- ACTS: Controlling Evidence Acquisition Before Writing Questions for Search Agents — https://arxiv.org/abs/2612.30580 (score 14)
- What does utm_source=chatgpt.com on a visit prove? Measurements on one site, December 2026 — https://arxiv.org/abs/2612.28568 (score 13)
- NVIDIA-Labs Open Computer Agent (NOCA): Secure, Scalable Computer Use — https://arxiv.org/abs/2612.29645 (score 12)
- WalawAya: A Resource-Constrained End-to-End ASR Framework for On-Device Detection of Quranic Recitation and Tajweed Errors — https://arxiv.org/abs/2612.29162 (score 11)
- Street to Earth: Image Geo-localization with Earth Embedding Fields — https://arxiv.org/abs/2612.28734 (score 10)
- Guiding ML Research Agents through Effect Prediction and Observation — https://arxiv.org/abs/2612.30312 (score 10)
- Branch where it Matters: Adaptive Beam Search for Efficient Agentic Search — https://arxiv.org/abs/2612.30423 (score 10)
- TRACE: Temporal Relevance Attribution for Clinical Explanations — https://arxiv.org/abs/2612.28628 (score 9)
- ZK-Bind: Stealing-Resistant Zero-Knowledge Watermarking for Large Language Models — https://arxiv.org/abs/2612.28856 (score 9)
- Mitigating Early-Turn Credit Failure in Agentic RL via Rollout-Free Reattribution — https://arxiv.org/abs/2612.28717 (score 8)
- The Commercial Future of Large Language Models: Revenue Diversification through Advertising-Based Monetization — https://arxiv.org/abs/2612.28760 (score 8)
- AdMuse Video: A Video Agent for End-to-End Advertising Video Production — https://arxiv.org/abs/2612.28881 (score 8)
- Attribution Without Action: Why Gradient-Based Data Curation Fails for Cross-Protein Fitness Prediction — https://arxiv.org/abs/2612.30071 (score 8)
- How Informative Are Distribution-Based Decentralization Metrics? Certificates under Capping and Attribution Uncertainty — https://arxiv.org/abs/2612.30286 (score 8)
- Same Question, Different Fault: Testing Agent Failure Attribution on Matched Traces — https://arxiv.org/abs/2612.30344 (score 8)
- Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support — https://arxiv.org/abs/2612.30884 (score 8)
- SPA: A Structured Preference Attribution Framework for LLM-Based Explainable Recommendation — https://arxiv.org/abs/2612.30909 (score 8)
- Coherent but Misleading: Benchmarking Harmful Intent Reasoning in Reframed Multimodal News — https://arxiv.org/abs/2612.28186 (score 7)
- Interpretable backdoor detection using sparse concept representations — https://arxiv.org/abs/2612.28526 (score 7)
- The NewsLabs Leaderboard: Evaluating Language Models on the Work of Journalists — https://arxiv.org/abs/2612.30496 (score 7)
- Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation — https://arxiv.org/abs/2612.19876 (score 6)
- FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems — https://arxiv.org/abs/2612.28372 (score 6)
- SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation — https://arxiv.org/abs/2612.28667 (score 6)
- SIFT: Spatio-Temporal Poisoning Defense for Heterogeneous Federated Learning — https://arxiv.org/abs/2612.28701 (score 6)
- How access assignments shape audits of protected vector search — https://arxiv.org/abs/2612.28824 (score 6)
- Suppressed, Not Removed: Clean Mentions of a Trigger Raise the Poisoning Threshold but Leave the Backdoor Hidden — https://arxiv.org/abs/2612.29300 (score 6)
- SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation — https://arxiv.org/abs/2612.29342 (score 6)
- Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation — https://arxiv.org/abs/2612.29410 (score 6)
- Phase-Frame-Object: Pre-Execution Screening for One-Shot Imitation Learning in Robotic Manipulation — https://arxiv.org/abs/2612.29549 (score 6)
- When Signs Give the Orders: A Security Analysis of Tool Hijacking by Indirect Prompt Injection in Agentic Autonomous Driving — https://arxiv.org/abs/2612.29683 (score 6)
- UniHand2Rob: Contact-Guided Cross-Morphology Latent Space for Unified Hand-to-Robot Dexterous Manipulation — https://arxiv.org/abs/2612.30212 (score 6)
- Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators — https://arxiv.org/abs/2612.30328 (score 6)
- Learning from Last-Mile Failures in Fine-Grained Robotic Manipulation — https://arxiv.org/abs/2612.30370 (score 6)
- Learning to Resist Poisoned Memories: An Empirical Analysis — https://arxiv.org/abs/2612.30670 (score 6)
- Trajectory-Aware Universal Adversarial Attack against Query-Based Multi-Object Tracking — https://arxiv.org/abs/2612.30853 (score 6)
- Ask Once, Answer Many: Rethinking Shared Memory for Multi-User Agents Across Organizational Silos — https://arxiv.org/abs/2612.29983 (score 5)
- WeLA: Everything as Evidence for Local Personal Agents — https://arxiv.org/abs/2612.28175 (score 4)
- LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented Browsers and Web Tools — https://arxiv.org/abs/2612.28703 (score 4)
- Same Explanations, Opposite Effects: How Data Construction Shapes WebPRM Judgment — https://arxiv.org/abs/2612.31173 (score 4)
- User Satisfaction Prediction in the Era of AI-Generated Summaries at NAVER — https://arxiv.org/abs/2612.28886 (score 3)
- QMMR: Quantum-Inspired Redundancy Control for Retrieval-Augmented Generation — https://arxiv.org/abs/2612.28510 (score 2)
- FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation — https://arxiv.org/abs/2612.28814 (score 2)
- Retrieval-Augmented Modular Prompt Tuning for Low-Resource Data-to-Text Generation — https://arxiv.org/abs/2612.30538 (score 2)
- KNIT: Recovering the Passage That Top-k Truncation Cuts — https://arxiv.org/abs/2612.30020 (score 1)
