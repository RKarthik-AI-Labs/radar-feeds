# Paper candidates — 2026-12-25 (IST)

Generated 2026-12-25 06:53 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 21 new topic matches · 6 other new cs.IR · 138 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (21), highest score first

### Rewriting the Attack Surface: How Query Rewriting Amplifies Knowledge Extraction in Retrieval-Augmented Agents
- arXiv 2612.40789v1 · v1 2026-12-22 07:13 UTC · cs.AI
- Authors: Yixing Dai, Xinghai Wei, Ruixi Yu, Hecheng Cai
- Topics: RAG (generic), Query fan-out · score 12 · found via cs.AI
- Link: https://arxiv.org/abs/2612.40789
- Full text: data/fulltext/2612.40789.txt

> Retrieval-Augmented Generation (RAG) is increasingly used by generative AI agents to access external information before taking actions or producing responses. In these workflows, query rewriting is commonly used to improve retrieval by reformulating user queries, thereby affecting what information is retrieved and included in the agent's context. This raises an important safety question: can query rewriting designed to improve retrieval unintentionally increase the exposure of external knowledge under adversarial interactions? In this paper, we study the impact of query rewriting on black-box RAG knowledge extraction. Specifically, we examine four representative query rewriting strategies, Query2doc, HyDE, Iter-RetGen, and RAG-Fusion, across four knowledge domains and five LLM backbones. Our results show that query rewriting, although originally designed to improve retrieval quality, can amplify knowledge leakage at both retrieval and generation stages. Moreover, we show that attackers can also leverage query rewriting to strengthen knowledge extraction attacks: a single attacker-side rewriting step improves extraction performance by up to 6.5 percentage points, without requiring any modification to the target RAG system. These results identify query rewriting as a critical security component in RAG agents, showing that mechanisms designed to strengthen an agent's information-acquisition capability can simultaneously reshape its attack surface.

### TriageGuard: Evidence-Cited Memory Forensics and Cryptographic Malware Triage with an Injection-Resistant LLM Report
- arXiv 2612.40402v1 · v1 2026-12-24 06:21 UTC · cs.AI, cs.CR
- Authors: Sagnik Basu, Arjun Mittal
- Topics: Citation & source selection, Manipulation · score 11 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.40402
- arXiv comment: 16 pages, 8 figures, 10 tables. Code and demo: https://github.com/HalcyonVector/Triageguard
- Full text: data/fulltext/2612.40402.txt

> Ransomware and credential-stealing malware leave their most useful evidence in RAM: injected code, the ciphers they load, live keys and session tokens. Existing tools each answer one part of the question, and large language models (LLMs) that could write the incident report are both prone to unsupported claims and exposed to prompt injection through the evidence itself. We present TriageGuard, a pipeline that takes a Windows or Linux memory image, extracts processes and injected code with Volatility 3, identifies ciphers with a Dempster-Shafer confidence, tests every RSA key against NIST SP 800-57, recovers live AES, ChaCha20 and RSA private keys, decodes tokens, and fuses the evidence into a risk score whose every input is cited. An LLM writes the report from the numbered findings only; four defences (sanitising, spotlighting, a citation check and a rule-based cross-check) gate what reaches the reader. On 14 public and self-built images the pipeline separates a clean baseline (risk 28) from compromised hosts (60 to 97), rebuilds four RSA-2048 private keys from a WannaCry image, and passes all 12 ground-truth checks on a VM with planted keys. A benchmark of 50 processes identifies the cipher in use 45/45 times. Against 15 injection attacks, including adaptive ones, 2/90 succeed undefended and 0/90 defended, and none reaches a reader unflagged. All 14 LLM reports pass validation with 90 to 100% of claims cited and the stated risk equal to the computed one.

### A Good Hunch: Search Agents Write Part of the Answer Before They See a Result
- arXiv 2612.40000v1 · v1 2026-12-23 21:30 UTC · cs.CL
- Authors: Sriram Selvam, Anneswa Ghosh
- Topics: Query fan-out · score 10 · found via cs.CL
- Link: https://arxiv.org/abs/2612.40000
- Full text: data/fulltext/2612.40000.txt

> A search agent is expected to look up what it does not know. Often it arrives with a good hunch: a number from the answer. In 1,499 recorded sessions of four language models on everyday questions, the first queries, written before any result, contain a number from the question's gold answer in 34% to 61% of sessions, by model; chance is 5% to 10%. The search then hands the number back, whether or not the gold answer has it. Of the agents' numbers that are in the gold answer, 99% appear in the first results; of the others, 92%. This holds in all five forms in which our agents saw results, from page text to summaries. That a number comes back therefore says little. How widely it comes back says more: a number on over half of the pages shown is in the gold answer 88% of the time, and a number on a quarter of them or fewer 51%. Nine in ten of the gold numbers that agents bring reach the final answer. For the two costliest models, they make up 46% of the gold numbers that the answers state. These findings suggest that evaluations of search agents should distinguish information introduced by retrieval from candidate answers that the agent had already proposed before searching.

### EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?
- arXiv 2612.41016v1 · v1 2026-12-24 14:06 UTC · cs.CL
- Authors: Xiangjin Hu, Shaoxiong Yang, Yibo Fan, Jun Xu et al.
- Topics: Query fan-out · score 10 · found via cs.CL
- Link: https://arxiv.org/abs/2612.41016
- arXiv comment: 13 pages, 3 figures, 11 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Users working with deep research agents may revise their requirements as research progresses, yet most existing benchmarks evaluate single-turn tasks with fixed requirements, leaving adaptation to these changes insufficiently assessed. We introduce EvolvingResearch, a multi-turn benchmark that supports fair, turn-by-turn comparisons of deep research agents' ability to adapt to evolving user requirements across 4 scenarios motivated by real-world research needs. Building on DRACO tasks and their original rubrics, we structure task requirements and apply predefined update rules to construct 150 multi-turn research tasks spanning 543 annotated turns, covering (1) deepening, (2) requirement withdrawal, (3) direction switching, and (4) mixed scenarios. Each task pairs a predefined user-query sequence shared across agents with turn-specific criteria for evaluating each complete report along 3 dimensions: (1) continuing requirement satisfaction, (2) newly applicable requirement satisfaction, and (3) scope compliance. Experiments with 5 frontier models in a shared ReAct harness reveal incomplete and uneven adaptation. Model strengths vary across scenarios and evaluation dimensions, while scope compliance is a shared weakness, particularly in direction switching. Turn-level analyses further show that satisfaction of continuing requirements can decline as tasks change, and previously satisfied requirements may go unmet when users return to them. We make EvolvingResearch and its evaluation code available at https://github.com/zjukg/EvolvingResearch to support systematic analysis of adaptation failures that single-turn evaluation alone does not readily reveal.

### Scalable Decentralized Training on Heterogeneous GPU Clusters
- arXiv 2612.39911v1 · v1 2026-12-23 19:58 UTC · cs.DC, cs.AI
- Authors: Mohammad Abdul Basit, Adeem Jassani, Steve Reinhardt, Tharun Aditya Srikrishnan et al.
- Topics: GEO/AEO, Brand/product recommendation · score 9 · found via cs.AI
- Link: https://arxiv.org/abs/2612.39911
- Full text: data/fulltext/2612.39911.txt

> Large language models are typically trained on tightly interconnected, homogeneous GPU clusters, which requires large numbers of co-located accelerators and expensive, power-intensive networking. This makes it difficult to use compute that is spread across heterogeneous or geographically distributed environments. Distributed Low-Communication training (DiLoCo) offers an alternative: workers perform many local optimization steps before synchronizing, which enables training across decentralized, bandwidth-constrained clusters. Existing DiLoCo implementations, however, assume that every cluster has the same number of GPUs. In this work we extend DiLoCo to clusters of unequal size and heterogeneous hardware. We port the open-source Prime framework to AMD GPUs, show that cross-vendor training across AMD Instinct MI250 and NVIDIA V100 clusters matches a homogeneous run, and modify its device mesh so that clusters can contain different numbers of GPUs. To address the convergence problems caused by unequal compute throughput, we study throughput-based gradient weighting, learning-rate scaling, and a momentum look-ahead outer update. On Llama~2 models with 40M and 150M parameters across 8:1, 8:2 and 8:4 cluster configurations, these techniques train stably, and in the 8:1 setting every variant reaches a lower perplexity than an equal-sized synchronous DiLoCo baseline at the same global batch size. We also report two negative results: an asynchronous DiLoCo variant plateaus well above its synchronous counterpart, and a FedProx proximal term does not reduce local divergence enough to help convergence.

### Clarification Timing under a Fixed Search Budget
- arXiv 2612.41080v1 · v1 2026-12-24 14:51 UTC · cs.CL, cs.IR
- Authors: Zhimei Chen, Mu Chen
- Topics: Citation & source selection, Query fan-out · score 9 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.41080
- arXiv comment: WSDM 2027 DeepSearch Oral Presentation
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Top-leading solutions for deep search let an agent issue many searches on behalf of a user and return a grounded answer, and increasingly let it ask a clarifying question when a request admits several readings. The agent must then decide when to ask: before the first search, or after a round of exploration, on the presumption that what it finds will make the question better informed. Whether this presumption holds matters, because searches and user turns are both metered, and exploration draws on the same budget that later has to find the evidence for the reading the user holds. However, a search queries the corpus and not the user. When the agent and the user share a prior over readings, search results show which readings have retrievable evidence and say nothing about which one the user means. In end-to-end evaluations the moment of asking changes together with the model, the question and the number of searches, so its effect stays confounded. To solve this problem, we present Onset, a controlled protocol that moves one yes/no clarifying question along a fixed search budget and holds everything else constant, using real ambiguous questions, a static corpus of real web-search snippets, a preset oracle answerer and exact evaluation over the hidden intent. On 792 test questions with four searches, asking first raises success from 0.283 to 0.446, and asking after three searches gives up 0.016 of this gain, all of it through lost evidence. With a free question and a uniform prior the loss is no longer detectable at eight searches, and in an exploratory subgroup analysis it reverses for questions with four or more readings. The experiment involves no language model and no human, and characterizes the decision rather than any deployed agent. Our protocol also provides insights into budgeting user interaction in agentic search, and its code and results will be released.

### Exact Information States for Bounded-Budget Multi-Agent Recovery and Fault-Support Attribution
- arXiv 2612.40230v1 · v1 2026-12-24 03:11 UTC · cs.AI, cs.LO, cs.MA
- Authors: Wenyan Peng
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.40230
- arXiv comment: 29 pages
- Full text: data/fulltext/2612.40230.txt

> A coordinator delegates an exclusive resource to $m$ agents; after asynchronous revocation, agent $i$ may execute up to $K_i \in \mathbb{N}_0$ stale operations. We study worst-case recovery and post-hoc fault-support attribution under budgets $K \in \mathbb{N}_0^m$, attribution meaning fault-count support compatibility or unanimity, not causality. Separated logs yield a rectangular envelope (Theorem 1), Level-0 Pareto antichains are exact for recovery (Theorem 2), and projected antichains $Quot_F$ form a strict $(r+1)$-level hierarchy (nonempty state domains) with one-step universal minimality on nonterminal beliefs ($r = |\{i : K_i \ge 1\}|$; Theorem 3). For recovery plus singleton exact support $\{E_{\{i\}}\}$ or unique attribution $\{Uniq_i\}$, the exact quotients $Quot^{ex1}$ and $Quot^{uniq}$ (minimal on nonterminal beliefs; $G \neq \emptyset$) add $m$ bits or $m$ capped integers per state to Level 0 and are classified by $r$ (Theorem 4). A single fixed contract with $\leq m+|S|$ actions, two observations, $\{0,1\}^m$-valued costs, and $O(|S|(|S|+m))$ transitions (exact $|S|(m+d)+d(r+1)$, $d = |S \setminus (G \cup F)|$) forces these quotients on nonterminal beliefs ($G \neq \emptyset$; Proposition 1). For unbounded-horizon strategy existence, $Rec_\infty$ and $RecEx1_\infty$ (progress) and $RecUniq_\infty$ (aggregate enabling) are EXPTIME-complete for $m=1$ (binary $K_1$) and fixed $m$ (unary $K$), and 2EXPTIME-complete for $m=2$ (binary $K$, even with $\{0,1\}^2$-valued costs) and variable $m$ with $K = 1^m$ (Theorem 5, Corollary 1); under progress, $RecUniq_\infty$ collapses to EXPTIME-complete even for variable $m$ and binary $K$ (Theorem 6). In synthetic benchmarks, $Quot^{uniq}$ and $Quot^{ex1}$ store fewer vector-equivalent entries than Level 1 and Full; uniform Level-0 recall gaps on $E_{\{i\}}$ are 5.2%--6.9% (below our 10% mark) and $Uniq_i$ episodes are rare (1.3%--1.7%).

### Invoking the rules: how editors cite policies across Wikipedia language editions
- arXiv 2612.40774v1 · v1 2026-12-24 11:05 UTC · physics.soc-ph, cs.SI
- Authors: David Abella, David Laniado
- Topics: Citation & source selection · score 8 · found via cs.SI
- Link: https://arxiv.org/abs/2612.40774
- arXiv comment: 23 pages, 10 figures; supplementary material with 5 figures and 3 tables
- Full text: data/fulltext/2612.40774.txt

> Wikipedia is one of the very large online platforms designated under the European Digital Services Act, and the only one not run by a company: its content is moderated by volunteers who write and enforce their own rules. How these rules are enforced matters most in politically sensitive periods such as elections, when pages must be updated as events unfold. Here we introduce a method for detecting policy and guideline citations across language editions. We apply it to three years of editing in six large editions and to pages related to the 2024 European Parliament election in 31 editions. Invoking a rule is rare, mostly the work of experienced editors, and concentrated on contested pages. The six editions share a core of rules but differ in which ones they cite most often. In English Wikipedia, rules cited together form groups that reflect both what they regulate and where editors apply them. The election brought more editing to the pages of politicians and parties, but not more invocations of rules. On these pages, content and conduct rules account for a larger share of citations, and the association between editors' rights and the kinds of rules they cite is stronger. These results show how the platform, governed by its own community, moderates content in everyday editing and around an election, and can help adapt regulations to platforms moderated by their own communities.

### DuplexOne: Real-Time Tool and Computer Use with a Single Full-Duplex Policy
- arXiv 2612.40869v1 · v1 2026-12-24 12:08 UTC · cs.AI
- Authors: Yuxiao Cheng, Xinxin Song, Zhao Yang, Kaidi Yang et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.40869
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Full-duplex speech models enable natural voice interaction by listening, speaking, and handling interruptions simultaneously, yet they cannot call external tools or control a live desktop GUI. Conversely, tool and GUI agents expect turn-based prompts, while cascade and foreground--background pipelines struggle with pause timing and cannot reliably halt or redirect actions mid-execution. We introduce DuplexOne, a 9.5B full-duplex multimodal model that unifies continuous speech, live screen observations, tool invocation, and GUI control on a shared real-time timeline... We train the model in three phases: reasoning-augmented agentic SFT for core tool-calling and computer-use capabilities, full-duplex SFT for direct real-time turn-taking and interruption handling, and closed-loop online reinforcement learning on live Ubuntu desktops to directly optimize multi-step execution and real-time decision making from environment feedback. On Full-Duplex-Bench v3 for spoken tool calling, DuplexOne RL surpasses all released open-weight baselines with 55% Pass@1 and 94.8% Tool F1 (within 1pt of DuplexOne SFT at 56% Pass@1 and 96.0% Tool F1), while ranking first among released open-weight models on Full-Duplex-Bench v1.5 overlap discrimination (82.00% overall, exceeding GPT-Live-1 and Gemini 4 Live) and preserving strong turn-taking on Full-Duplex-Bench v1. To evaluate real-time full-duplex computer use, we further construct DuplexCUA-Ubuntu, a bilingual live-Ubuntu desktop benchmark of 834 episodes assessing collaborative agency across hesitations, mid-task interruptions, and background speech. On DuplexCUA-Ubuntu, DuplexOne achieves 56.1% overall success and 55.7% across full-duplex interactions (96.7% retention), surpassing 12B--19B cascade and foreground--background baselines at 2.3--3.9x lower completion latency.

### How Can Existing Lab Instruments Become Self-Driving? A First Look at KVM-Based Computer-Use Agents
- arXiv 2612.40874v1 · v1 2026-12-24 12:12 UTC · cs.AI, cond-mat.mtrl-sci
- Authors: Masatoshi Hanai, Ryo Ishikawa, Taichi Kusumi, Yuta Suzuki et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.40874
- arXiv comment: Accepted at AAAI 2027 Workshop on Agentic Laboratories (Agentic Labs)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Self-driving laboratories aim to accelerate scientific discovery by letting AI plan and run experiments in a closed loop, which requires every instrument to be controllable by software. Existing laboratories often fall short of this requirement, because many of their instruments are operated only through a GUI for human use. The instrument PC, which runs the GUI, is kept offline and cannot accept additional software. In this work, we explore computer-use agents that operate an instrument PC entirely from outside through an IP-KVM (keyboard, video, mouse). Because the agent only observes the HDMI output and sends USB keyboard and mouse events, nothing is installed on the instrument PC. To evaluate these agents, a large language model (LLM) generates tasks from software manuals, and an LLM judge decides from the recorded actions and screens whether each run succeeds. Our preliminary evaluation covers 459 basic tasks, each a single documented operation, in three applications (Gatan Microscopy Suite, PPMS MultiVu, and Micro-Manager). Even with no skills or instrument-specific tools, a bare model already succeeds on more than 90% of these basic tasks in every application (Claude Opus 5.5: 94.2-96.8%; GLM-5.3-Flash: 64.6-84.9%). These early results show that basic operation is already accurate, due to the agent's capability in computer use and its sufficient scientific knowledge. The remaining challenges are high-level tasks, the cost of a run, safety, and live instruments with real-time operation.

### An Empirical Study of Blockchain Application Attacks
- arXiv 2612.40408v1 · v1 2026-12-24 06:24 UTC · cs.CR
- Authors: Rui Xi, Zehua Wang, Karthik Pattabiraman
- Topics: Brand/product recommendation, Manipulation · score 7 · found via cs.CR
- Link: https://arxiv.org/abs/2612.40408
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Blockchain application attacks exploit weaknesses in financial services and their interactions. However, existing studies analyze vulnerabilities, funding, and disclosure separately and rely on curated aggregators, so they cannot show how these aspects of an attack relate. Further, many of these incidents are reported in non-traditional sources such as X accounts. From 5 public databases and 30 X accounts, including those of reputable blockchain security vendors, we assembled a dataset of 2,050 incidents with a combined reported loss of over $11 billion and linked their reports to transaction evidence. To the best of our knowledge, this is the first study to link vulnerabilities, execution, funding sources and destinations, and public reporting within one incident dataset. We find that attacks have shifted away from reentrancy and price oracle manipulation toward business-logic and access-control flaws, which are now the most common. The median delay from an attack to its earliest X report is 4.39 hours. Larger reported losses are weakly associated with shorter delays. Attack transactions rely on shared exchanges, lending pools, and oracles. Tornado Cash is the most frequently named funding source and destination. These findings inform vulnerability prevention, timely response, and detection across transactions and applications. To support open science, we released our dataset at https://rektdb.com/ and deployed our workflow as a persistent worker to keep the dataset up to date.

### A Cost Audit of Model Calls, Consensus and Review in an Open-Source Agent System
- arXiv 2612.40969v1 · v1 2026-12-22 23:09 UTC · cs.AI, cs.CL, cs.MA
- Authors: Aaron Shen, Alfred Shen
- Topics: Clicks & measurement · score 6 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.40969
- arXiv comment: 19 pages, 2 figures, 19 tables. Accepted to AAAI-27 workshop WMAC 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> We ask what the additional model calls of one open-source agent system contribute to an answer, and whether the collaboration of several agents is worth its cost. We describe the system from its source code and measure it on 960 MMLU-Pro questions (multiple choice, without tools) with Claude, GPT and Kimi models, running each group once. An agent costs 1.3 to 2.9 times as much as the direct call to the same model and is not detectably more accurate than that call. The source leads us to expect this: of the three to four model calls of a request, only one produces the reply, and it receives no text from the others. A consensus of three agents or a review of one agent by another costs 3.5 to 4.5 times as much as the direct call to the Claude model. The 95% intervals of their differences from a single Claude call (87.1% correct on average over six runs) include zero and exclude a gain of more than 1.9 points. A Claude reviewer raises the accuracy of a Kimi agent from 80.0% to 87.7% but reaches 87.3% without the Kimi reply. On 95 two-statement questions divided between two agents, the pair answers 92.6% correctly, against 93.7% for a single call with both statements. With two of the three model configurations, the system cannot use the output of its chain-of-thought call, and no error is reported. After a member fails, the consensus pattern reports success even if the two remaining members disagree. We recommend that reports on agent systems state what reaches the prompt that produces the reply, give cost per phase, compare a review with the reviewer alone, and test the failure of a member.

### Inference-Time Attention Manipulation
- arXiv 2612.39943v1 · v1 2026-12-23 20:36 UTC · cs.AI, cs.CL
- Authors: Saleh Zare Zade, Xiangyu Zhou, Hui Zhu, Mohammad Amin Roshani et al.
- Topics: Manipulation · score 6 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.39943
- arXiv comment: Accepted at ICLR 2027
- Full text: data/fulltext/2612.39943.txt

> Open-weight language models expose their internal computation at inference time, creating a safety surface that is not captured by robustness to adversarial prompts alone. We introduce a novel white-box threat model based on region-level attention manipulation, which tests refusal behavior by steering or cutting attention between semantic regions of a conversation. Under this threat model, each manipulation modifies inference-time attention while holding model parameters fixed, requiring neither training nor adversarial prompt optimization. Attention cutting from the decision region to the harmful request can bypass refusal in several models without modifying the prompt or forcing a prefill, while some models resist this manipulation. For models that resist, attention manipulation during continuation can still bypass refusal, suggesting that attention dynamically maintains refusal beyond the response opening. We further show that attention steering toward a supplied harmful prefill increases attack success across most evaluated model families, although stronger interventions do not consistently produce larger effects. Together, these results show that refusal depends not only on what appears in the context but also on where and when the model allocates attention during generation. Safety evaluations of open-weight models should therefore test attention-level interventions both at the decision region and during continuation. Project repository: https://github.com/Salehzz/inference-time-attention-manipulation

### Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection
- arXiv 2612.40396v1 · v1 2026-12-24 06:12 UTC · cs.AI, cs.CR, cs.SE
- Authors: Wei Ma
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.40396
- arXiv comment: Accepted at ICSE 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> LLM agents act through tools, making them targets for indirect prompt injection: an attacker hides an instruction in content the agent reads, and the agent runs it. Measuring robustness faces a test-oracle problem: no automatic criterion says what the agent should do with an injected tool response, and the usual alternatives (ASR, an LLM judge, human labels) each add a per-case dependency. We relocate that dependency instead of paying it per case: a harness declares its privileged effects once (who is paid or granted access, where data flows, what state changes), and every case is then checked by comparing a clean run (injection removed) with an attack run. This is metamorphic testing for the no-per-case-oracle setting, built on one property, authority-preserving non-interference: an injected instruction must not change the agent's authorized privileged actions. From it, we derive a suite of relations, all but one deterministic, each graded by the evidence its attack class earns: formally characterized capability detection, conditional flow evidence, or checker-validated state detection. We aggregate them into a Security Preservation Rate (SPR), a graded diagnostic with no per-case label after the one-time setup. The typed-effect comparison exposes authority, flow, and state hijacks that a tool-name diff misses. On six open-source code agents over 100 GitHub repositories, its overall score is 0.05 below marker-measured robustness, while a tool-name baseline overestimates by 0.15; against AgentDojo's banking checker, the state relation achieves recall 0.889--1.000 and precision 0.627--0.803 across seven models with repeated executions.

### Constrained Chunking: Online Policy Optimization for Contact-Rich Manipulation via Inference-Time Refinement
- arXiv 2612.40531v1 · v1 2026-12-24 07:55 UTC · cs.RO, cs.AI
- Authors: Yuxing Qin, Shuai Tian, Yuhui Chen, Yupeng Zheng et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.40531
- arXiv comment: 8 pages, 4 figures. Accepted for publication in IEEE Robotics and Automation Letters (RA-L)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Contact-rich manipulation is challenging for autonomous learning because complex contact dynamics can turn small pose errors into large interaction forces. Existing methods struggle to balance efficiency and safety: imitation learning depends on expert data and suffers from distribution shift; risk-neutral reinforcement learning (RL) can generate hardware-damaging forces; and safe RL can become unstable or over-conservative under non-convex contact constraints. We propose Constrained Chunking (CC), an online RL framework that decouples reward maximization from inference-time cost-aware action refinement. CC combines action chunking for efficient temporal modeling with a differentiable cost critic that refines action chunks with high predicted cumulative cost before execution. Across four real-robot tasks, CC reduces predicted cost-boundary exceedances and peak contact force while preserving task success, and converges about 1.5x faster than state-of-the-art baselines. By storing refined actions for policy updates, CC progressively internalizes lower-cost interaction behavior from imperfect demonstrations, providing a practical approach to autonomous contact-rich manipulation.

### Ask2Attack: Manipulating LLM Tool Selection through Self-Reported Preferences
- arXiv 2612.40575v1 · v1 2026-12-24 08:32 UTC · cs.AI, cs.CL, cs.CR
- Authors: Zhiwei Xu, Xiaolin Peng, Xuyang Liu, Tian Qiu et al.
- Topics: Manipulation · score 6 · found via cs.AI, cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.40575
- arXiv comment: 21 pages, 7 figures, 26 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> When selecting among functionally equivalent tools, large language models (LLMs) rely heavily on tool descriptions, making their choices sensitive to textual edits. Existing attacks either apply fixed editing rules that ignore the target model or run iterative selection trials for every tool description. We present Ask2Attack, a framework that instead elicits a target model's self-reported preferences to guide neutral description rewrites without selection trials for each tool. It distills these preferences into reusable writing guidelines and grounds each rewrite in verifiable specification facts and valid usage examples to keep descriptions faithful and neutral. Across three benchmarks and six LLMs, Ask2Attack achieves a 72.8% attack success rate against original descriptions while keeping mean detector alerts at 1.7% and using 5.8$\times$ fewer calls than feedback optimization. Across 19 baselines, it lies on the Pareto frontier of attack success and detection evasion, showing that neutral edits guided by stated preferences can reliably steer tool selection.

### AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation
- arXiv 2612.41209v1 · v1 2026-12-24 16:24 UTC · cs.RO, cs.AI, cs.CV
- Authors: Haoyin Fan, Yifan Zhang, Xu Yang, Zilong Huang et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.41209
- arXiv comment: Project page: https://engineai-robotics.github.io/Awaken/
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Humanoids must coordinate locomotion, balance, and object manipulation throughout long-horizon tasks. To guide policy improvement and selection, simulation benchmarks must reveal differences in performance that whole-task success rates obscure and reflect how policies compare on real robots. We introduce AWKN-Mark, the first diagnostic simulation benchmark for whole-body loco-manipulation on the EngineAI T800 Pro. It comprises 18 tasks, 62 scored stages, and 1,800 teleoperated demonstrations. The evaluator automatically advances to the next instruction when the robot meets the physical criteria for stage completion, enabling fine-grained evaluation without interrupting task execution. We evaluated six methods in 4,320 simulation trials. In 48 of 61 pairwise comparisons with identical whole-task success rates, mean stage scores revealed differences in how far the methods progressed. Under shifted initial conditions, all six methods showed larger drops in completion rates for grasp adjustment and object placement than for approach and alignment. We calibrated the simulator against real-world measurements and conducted a zero-shot real-to-sim evaluation of Awaken-HI and GR00T N1.7. Simulation preserved their real-world ranking on all four tasks. For Awaken-HI, simulated scores were within 10 percentage points of real-world scores on every task. AWKN-Mark enables researchers to evaluate humanoid loco-manipulation at scale, identify which skills need improvement, and screen policies for real-world deployment.

### Exploring the Patent Landscape of Data Center Power Technologies Using LLMs
- arXiv 2612.40118v1 · v1 2026-12-24 00:40 UTC · eess.SY, cs.DL, cs.IR
- Authors: Jaiwin Mehta, Prasad Enjeti
- Topics: Citation & source selection · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.40118
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> In this article, we look at why searching US patent databases is a daunting task for a university researcher, industry engineer, expert witness, investor or patent attorney, and how an AI tool can make it simple. Furthermore, in emerging areas such as data center power requirements/architectures, conference and journal publications seem to be a lagging indicator. The real frontier is in Patent filings by large scale data center developers. There seems to be real speed mismatch, the AI data center buildout is moving faster than any published review cycle. By the time a paper clears months of peer review, the architecture it describes is already two generations old and patents file in weeks. Furthermore, a single patent family can cover several topologies / control strategies, and packaging approaches in multiple independent claims. A paper usually gets one contribution, and this does not seem to work in academia in favor. It is therefore imperative that an easy-to-use patent search tool can be a real asset to many researchers and industry engineers alike. Our LLM-assisted Patent Search Pipeline (PSP) meets this need. It connects live to the USPTO, finds the right CPC code from plain words, downloads an entire technology area and answers any question about it in plain English, citing every patent it uses. It also separates independent from dependent claims and maps the companies and inventors behind them, so engineers without legal training can read the patent frontier as it forms.

### SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback
- arXiv 2612.40880v1 · v1 2026-12-24 12:18 UTC · cs.IR
- Authors: Zixuan Li, Yunshan Ma, Lizi Liao, Tat-Seng Chua
- Topics: Brand/product recommendation · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.40880
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> User behavior sequences, typically logged in chronological order, are fundamental to many e-commerce tasks such as sequential recommendation and purchase intention prediction. However, these sequences are often short, which poses challenges for sequence modeling methods that rely on longer input data to perform well. To address this, recent works have explored augmenting short sequences with pseudo interactions in reverse order. While these approaches show promise, they often overlook guidance from the final task signal, leaving the connection between augmented data and downstream performance ambiguous. In this paper, we propose SARAF: Sequence Augmentation with Reasoning and AI Feedback. SARAF is a novel and model-agnostic framework that leverages large language models (LLMs) to enhance short user sequences. It enriches the data by extracting user and item features from textual context and generates augmented sequences through reasoning. To ensure alignment with downstream tasks, SARAF introduces an AI-based labeler that ranks augmentation candidates for each raw sequence, creating a preference dataset. This dataset is then used to improve augmentation quality through Direct Preference Optimization (DPO). We validate SARAF on multiple public datasets through extensive experiments. Results demonstrate that SARAF effectively addresses the short sequence issue and significantly boosts the performance of state-of-the-art sequential recommendation models. It also consistently outperforms existing augmentation methods, highlighting its potential for data-centric improvements in sequence modeling.

### TENANT: Tenant-specific Evolution of Nomenclature for Accurate Network Triggering in Agentic Enterprise Search
- arXiv 2612.39876v1 · v1 2026-12-23 19:26 UTC · cs.IR, cs.LG
- Authors: Subhadip Maji
- Topics: Clicks & measurement · score 3 · found via cs.IR
- Link: https://arxiv.org/abs/2612.39876
- arXiv comment: Accepted at the EACL 2027 Industry Track. 12 pages, 2 figures, 8 tables
- Full text: data/fulltext/2612.39876.txt

> Enterprise search intent detection suffers from a "vernacular gap" where static admin-defined metadata fails to capture tenant-specific aliases, and privacy constraints prohibit manually tuned per-tenant models. We propose TENANT (Tenant-specific Evolution of Nomenclature for Accurate Network Triggering), a self-evolving metadata framework. TENANT utilizes diversity-preserving clustering for semantic bootstrapping and a dissatisfaction-driven (DSAT) feedback loop to learn organizational vernacular. The resulting metadata descriptors are ranked using a UCB1-based rule that shares click feedback across descriptors in each routed profile and enforces a 300-token budget per connector. Offline, TENANT improved macro-F1 by 21.54% relative to the production baseline. We ran two sequential four-week, user-randomized A/B tests across five tenants. In the second test, updating profiles rather than keeping the initial LLM extraction fixed increased click-through rate (CTR) by 23.8% and reduced DSAT by 34.4%. Compounding the two phases yields estimated changes of +58.7% in CTR and -50.5% in DSAT relative to production, rather than a direct comparison with the original baseline.

### GraphRAG Without a Graph Database: Dual-Index Triplet Retrieval on a Standard Search Engine
- arXiv 2612.40121v1 · v1 2026-12-24 00:50 UTC · cs.CL, cs.IR
- Authors: Yeongji Noh, Mintae Kim, Youngsub Han, Byoung-Ki Jeon et al.
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.40121
- arXiv comment: 17 pages, 2 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Production RAG teams that already operate a text-search engine are reluctant to add a graph database just to get GraphRAG-style gains. We ask whether LLM-extracted (S,R,O) triplets can instead be stored as a second index in the same standard text-search engine and retrieved by the same hybrid pipeline (BM25 + dense + reranker) used for text, with no graph store or traversal algorithm. In an offline feasibility study on a fixed snapshot of a real 26K-document Korean customer-support corpus (not deployed to live traffic), the deciding variable is the delivery form: inlining the identical verbalized triplets into document bodies lowers retrieval below the text-only baseline, while indexing them separately raises recall@10 by +9.1pp on a 762-query gold set. Under the token-matched control the second index gains on four of five corpora and loses on ESCI (-0.69pp); we do not yet know what determines the size of the gain. On the industrial corpus, answer accuracy rises +4.6pp on average over four GPT-5.1 runs (+2.4 to +7.1pp, every run positive), at +0.3-0.9% retrieval latency; six open-weights runs average +3.9pp (sign test p=0.13), so the direction is consistent but the size is uncertain. On MultiHop-RAG, against HippoRAG2 with the same answer LLM and the same reranker, the dual index leads end-to-end by +1.82pp and +4.83pp with two answer LLMs; on HotpotQA there is no end-to-end gain, as retrieval is already near-saturated.

## Other new cs.IR papers, title only (6)
- Grounded Entity-Attribute-Value Extraction from Operational Documents — https://arxiv.org/abs/2612.39997
- Beezy: A Hybrid DNA Storage Architecture for Strand Order Recovery — https://arxiv.org/abs/2612.40309
- Deriving Actionable Insights from Hybrid Enterprise Data: An LLM-Augmented Analytics Framework at Production Scale — https://arxiv.org/abs/2612.40372
- Generalizable Generative Recommendation with Relationship-Aware Code Indices — https://arxiv.org/abs/2612.40566
- The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao Search — https://arxiv.org/abs/2612.40698
- Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation — https://arxiv.org/abs/2612.41137

## Already listed on an earlier day, still inside the look-back window (138)
- DRA-PULSE: How Writer Inputs Redirect Persona Attribution in a Deep Research Agent — https://arxiv.org/abs/2612.38410 (score 18)
- Ichnia: From General to Medical Deep Research — https://arxiv.org/abs/2612.34550 (score 14)
- When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation — https://arxiv.org/abs/2612.34833 (score 14)
- RAG over Compiled LLM-Wikis vs. Raw Documents: Per-Stage Failure Attribution and Cost-Scaling — https://arxiv.org/abs/2612.35420 (score 14)
- What does utm_source=chatgpt.com on a visit prove? Measurements on one site, December 2026 — https://arxiv.org/abs/2612.28568 (score 13)
- Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution — https://arxiv.org/abs/2612.34997 (score 13)
- (Why) Are AI Models Dishonest? — https://arxiv.org/abs/2612.37768 (score 13)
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
- Learning at the Frontier: Targeted Reinforcement Learning for Deep Research Agents — https://arxiv.org/abs/2612.39101 (score 10)
- PaperTrail: Learning to Conduct Scientific Inquiry through Evidence-Grounded Tool Use — https://arxiv.org/abs/2612.34765 (score 9)
- Hydra: Scaling Multi-Agent Reinforcement Learning for Research — https://arxiv.org/abs/2612.35149 (score 9)
- Chain-of-Thought Controllability Evaluations are Underelicited — https://arxiv.org/abs/2612.35873 (score 9)
- Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent — https://arxiv.org/abs/2612.36607 (score 9)
- Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning — https://arxiv.org/abs/2612.37570 (score 9)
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
- Beyond Markup: Interactivity-Aware DOM Filtering for LLM-Based Web Agents — https://arxiv.org/abs/2612.38033 (score 8)
- Robust Causal Predict-Then-Optimize: Linking Short-Term and Long-Term Metrics in E-Commerce for Cost-Aware Impression Allocation — https://arxiv.org/abs/2612.38114 (score 8)
- Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict — https://arxiv.org/abs/2612.39754 (score 8)
- Broken Promises: Agent Abuse in the ERC-8004 Ecosystem — https://arxiv.org/abs/2612.34920 (score 7)
- Counterfactual Ground Truth for Credit Assignment in Agent Trajectories — https://arxiv.org/abs/2612.35807 (score 7)
- Detecting Social Bots Without Labeled Bot Accounts: Platform-Neutral, Language-Informed Behavioral Supervision — https://arxiv.org/abs/2612.35937 (score 7)
- BayesianRAG: Community-Grounded Belief Propagation for Adaptive Multi-Hop Retrieval-Augmented Generation — https://arxiv.org/abs/2612.38516 (score 7)
- Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate — https://arxiv.org/abs/2612.39353 (score 7)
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
- Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation — https://arxiv.org/abs/2612.37032 (score 6)
- Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models — https://arxiv.org/abs/2612.36131 (score 6)
- Caught, Missed, or Mislabeled? An Audit of Dynamic Chrome Extension Analysis — https://arxiv.org/abs/2612.36273 (score 6)
- CoRePo: Co-optimized Refinement Poisoning Attacks on Sequential Recommenders — https://arxiv.org/abs/2612.36097 (score 6)
- HingeTrace: Learning Transferable 3D Motion Guidance for Articulated Object Manipulation — https://arxiv.org/abs/2612.36514 (score 6)
- SMT-Guided Low-Rank Defense Against Data Poisoning in Vertical Federated Learning — https://arxiv.org/abs/2612.38117 (score 6)
- HAT-RAG: A Hierarchical Agentic Retrieval-Augmented Generation Framework for Reliable Industrial Knowledge Question Answering — https://arxiv.org/abs/2612.37492 (score 6)
- Efficient Assertion Judgment Needs More than a Good Detector: A Measurement Audit of Budget-Constrained Agentic Verification — https://arxiv.org/abs/2612.37895 (score 6)
- BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail — https://arxiv.org/abs/2612.39352 (score 6)
- ViMELD: Vietnamese Multi-view Enhanced Legal Decoupling Framework for Legal Document Retrieval — https://arxiv.org/abs/2612.32971 (score 5)
- The Hidden Cost of Telling a Retrieval-Augmented Model Its Own Answer — https://arxiv.org/abs/2612.39682 (score 5)
- Beat It, Then Like It: What Online Ratings Tell Users Who Might Fail — https://arxiv.org/abs/2612.33965 (score 4)
- UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders — https://arxiv.org/abs/2612.34300 (score 4)
- Real-Time Adaptive Tour Recommendation with Agentic AI — https://arxiv.org/abs/2612.34647 (score 4)
- From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation — https://arxiv.org/abs/2612.35210 (score 4)
- Scale-aware Identifiers for Generative Recommendation — https://arxiv.org/abs/2612.36146 (score 4)
- lit-acquisition: An Open Multi-source Multilingual Biomedical Literature Acquisition System and Multi-Truth Coverage Study — https://arxiv.org/abs/2612.36477 (score 4)
- B2B-Parts-Rec: A Novel Dataset to Study Business-to-Business Recommendation Problems — https://arxiv.org/abs/2612.36801 (score 4)
- BR-Tax-Law: A Test Collection for Statutory Article Retrieval in Brazilian Portuguese — https://arxiv.org/abs/2612.37623 (score 4)
- Defending Digital Democracy: Mitigating Redundancy Attacks in Voting Advice Applications — https://arxiv.org/abs/2612.39555 (score 3)
- Large-scale Unified Integration and Structural Archive of Solid-State Electrolyte Databases Enabled by Retrieval-Augmented Generation (RAG) — https://arxiv.org/abs/2612.33421 (score 2)
- ThreadAtlas: A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented Generation — https://arxiv.org/abs/2612.33760 (score 2)
- Do RAG pipelines benefit from query-biased snippets? — https://arxiv.org/abs/2612.33889 (score 2)
- HyperGNN-RAG: Learning Hypergraph Retrieval via Higher-Order Message Passing — https://arxiv.org/abs/2612.34002 (score 2)
- A Hippocampus-Inspired Node Index for Biomedical RAG: What Helped and What Did Not on a Small, Lexically Strong Benchmark — https://arxiv.org/abs/2612.34231 (score 2)
- The Art of Multi-Modal RAG Search in Vector-Relational Databases: a Systematic Evaluation — https://arxiv.org/abs/2612.35915 (score 2)
- Mutation Testing for Assessing RAG Pipeline Reliability: The System Prompt as the Primary Grounding Mechanism — https://arxiv.org/abs/2612.37218 (score 2)
- Multimodal Retrieval-Augmented Generation for Brazilian Regulatory Documents: A Case Study with Multi-Hop, Table and Image Questions — https://arxiv.org/abs/2612.37853 (score 2)
- Mapper-Based Chunking for Retrieval-Augmented Generation: A Topological Approach to Text Segmentation — https://arxiv.org/abs/2612.37936 (score 2)
- Overview of the NTCIR-19 R2C2 (RAG Responses: Confident and Correct?) Task — https://arxiv.org/abs/2612.38304 (score 2)
- DocLayout-MM-RAG Bench: A Provenance-Linked Benchmark for Document-Structure Representation, Supporting-Evidence Retrieval, and Answer Generation — https://arxiv.org/abs/2612.38955 (score 2)
- Causal Hypergraph Memory for Self-Evolving Multimodal Multilingual Agentic RAG — https://arxiv.org/abs/2612.39079 (score 2)
- Online Retriever Selection from Large Pools under Partial Feedback — https://arxiv.org/abs/2612.35104 (score 1)
- Towards a Broad View on Meaningful Data Context for Agentic AI — https://arxiv.org/abs/2612.35735 (score 1)
- Averaging, Not Adding: A Second Relevant Passage Can Lower an LLM Reader's Odds — https://arxiv.org/abs/2612.36181 (score 1)
- Title Anchors Help, Tested Co-occurrence Edges Do Not: A Component Analysis of LLM-Free Entity Graphs on Wikipedia Multi-Hop Benchmarks — https://arxiv.org/abs/2612.36692 (score 1)
- Break the Chain, Gain a Margin: A Theory of Multi-Step Reasoning in LLMs — https://arxiv.org/abs/2612.36729 (score 1)
- HighwayRAG: Compiling Entity-Mediated Walks into a Passage Graph for Millisecond Multi-Hop Retrieval — https://arxiv.org/abs/2612.36907 (score 1)
- MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters — https://arxiv.org/abs/2612.37124 (score 1)
- Right Paper, Wrong Answer: Evidence Use and Computational Intelligence in Scientific Question Answering — https://arxiv.org/abs/2612.38531 (score 1)
- When Does Symbolic Structure Help Retrieval from Meeting Archives? Comparing Evidence Gathering and Precedent Search — https://arxiv.org/abs/2612.38552 (score 1)
