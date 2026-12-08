# Paper candidates — 2026-12-08 (IST)

Generated 2026-12-08 11:54 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 35 new topic matches · 33 other new cs.IR · 34 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (35), highest score first

### Generative AI search boosts perceived result quality regardless of the underlying information availability
- arXiv 2612.08402v1 · v1 2026-12-04 23:04 UTC · cs.AI, cs.CY, cs.IR
- Authors: Marianne Aubin Le Quéré, Isabel Corpus, Stephen Dong, Mor Naaman
- Topics: GEO/AEO, Citation & source selection, Clicks & measurement · score 17 · found via cs.AI, cs.CY, cs.IR, search abs:"AI overviews"
- Link: https://arxiv.org/abs/2612.08402
- arXiv comment: 38 pages, 10 figures, 11 tables
- Full text: data/fulltext/2612.08402.txt

> The broad introduction of generative AI into popular search engines is reshaping global information access. What happens when these AI summaries are generated in low-quality information environments? We used the natural variation in availability of information for U.S. counties to perform a large-scale audit of Google's AI Overview (AIO) feature of generated search summaries. Issuing 115 civic queries across all 3,000+ U.S. counties at two different time points, we show that Google's AIOs are generated at very high rates even in information-sparse environments, and that summaries generated for lower-resourced counties disproportionately draw on databases and aggregators over local news or government sources. A pre-registered online experiment (N = 1,971) further demonstrates that participants consistently perceive AIOs as more relevant and more credible than traditional search results. AIOs also substantially reduce participants' propensity to click on cited sources. Additionally, our results indicate that, when evaluating AIOs, people may have a harder time distinguishing between high and low-information environments. Together, these findings suggest that AI-based search makes information seem more reliable than traditional search results, and washes out the differences between low- and high-quality information. Generally, while AIOs seem to build on high-quality information when available, they undermine it in two major ways: people are less likely to engage with sources directly, and they may not notice when high-quality information is gone.

### Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference
- arXiv 2612.09298v1 · v1 2026-12-06 01:37 UTC · cs.AI, cs.CL
- Authors: Yilin Yang, Weidong Shi, Chengming Zhang
- Topics: Citation & source selection, Query fan-out · score 14 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.09298
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Deep research agents are multi-agent systems that search, read, and write long, citation-grounded reports. One task becomes hundreds of LLM calls, and the bottleneck is inference, not retrieval: the calls take about 78% of end-to-end wall-clock under live web search, a share that depends on the accelerator. We characterize this workload at the LLM-call layer (800 tasks, 15,296 calls) around one property, content recycling: a span of text is generated once but served many times. It is re-read during prefill, and re-emitted, often verbatim, during decode. Recycling is uneven -- per-call copy rates split into a transcriptive and a transformative mode -- yet it is predictable. Our central finding is that a call's copy rate can be read off the target model's prompt-final hidden state by a linear probe, before the call decodes its first token. We put that read-out to work at both ends of inference. Attention-guided selective recomputation repairs only the reused tokens that are both perturbed and attended to, and copy-rate-routed speculative decoding picks each call's drafter in advance. Together they cut end-to-end latency by 17.0-23.8% over the strongest prior stack in each serving regime, and by 33.7-45.0% over vanilla vLLM (up to 1.82x), with report quality statistically equivalent within a pre-registered margin.

### HER-Bench: Can Agents Build and Evolve a Research Agent Harness?
- arXiv 2612.09903v1 · v1 2026-12-06 17:31 UTC · cs.CL, cs.SE
- Authors: Haolun Li, Peixuan Han, Jiaxuan You
- Topics: Query fan-out, Brand/product recommendation · score 14 · found via cs.CL
- Link: https://arxiv.org/abs/2612.09903
- arXiv comment: 20 pages, 12 figures
- Full text: data/fulltext/2612.09903.txt

> We introduce HER-Bench (Harness Evolution for Research), a benchmark evaluating the ability of LLM agents to build and evolve the harness that drives another LLM agent through research tasks. A builder, i.e., an LLM working inside an agent harness, writes an executor harness from a specification without seeing any task, evolves it over several rounds using its evaluation records on a development set, and selects the version it considers best. Every version is also evaluated on a held-out set built from different papers, which the builder never sees. We reconstruct tasks from 37 ICLR 2025 papers with public code, covering literature review, idea and hypothesis generation, CPU experiments, and paper writing. In total, HER-Bench contains 164 tasks. To score each task, we combine deterministic rule-based checks on the submitted files with an LLM-based judge that grades the run against task-type-specific rubrics and private reference evidence prepared from the source paper. We evaluate seven builders, each an LLM in its native agent harness, i.e., the one released by its vendor. Every builder's self-selected version beats its initial executor harness on the held-out set, raising the average score from 0.54 to 2.08 out of 4. We further trace the quality-cost Pareto frontier of executor harnesses and analyse how builders evolve them. We open-source our code and data at https://github.com/kekekawaii2839/her-bench

### AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents
- arXiv 2612.10395v1 · v1 2026-12-07 05:56 UTC · cs.AI, cs.SE
- Authors: Jianbiao He, Dawei Wang, Ruofeng Yang, Haoyuan Hu et al.
- Topics: Query fan-out, Clicks & measurement · score 13 · found via cs.AI
- Link: https://arxiv.org/abs/2612.10395
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> AutoResearch Arena benchmarks end-to-end computational research using shared task specifications and adapters that preserve each agent framework's native workflow. Unlike evaluations that rely heavily on fixed baselines, our suite includes four from-scratch tasks and one with PPO starter code, preserving each framework's native workflow. The benchmark reports final-artifact scores, trajectories from logged measurements, and six-dimensional process assessments grounded in plans, experiment traces, reports, and execution logs. Across seven frameworks and four model configurations, 125 of 140 evaluation conditions yielded valid task scores. Where scores were comparable, the leading framework varied by task and model. An audit of one run uncovered an unsupported sensitivity claim and a change to the final estimator with no recorded retest. Separate measurement audits found that trajectory metrics were sensitive to logging choices and that agreement between two judges varied by process dimension. Code and benchmark results are available in the GitHub repository and on the live leaderboard.

### ConfAuto: Securing GUI Agent Interaction on Untrusted Mobile Hosts
- arXiv 2612.08779v1 · v1 2026-12-05 11:01 UTC · cs.CR
- Authors: Bo Yang, Jingzhou Zhu, Yuheng Jin, Ji Zhang et al.
- Topics: Agents, Manipulation · score 11 · found via cs.CR
- Link: https://arxiv.org/abs/2612.08779
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Mobile GUI agents automate existing applications, but a compromised host can silently inspect or manipulate the interaction on which GUI automation depends. We present ConfAuto, a system that protects full mobile GUI interaction with unmodified applications while enabling users to review and correct execution throughout automation. ConfAuto enforces a protection boundary built on Arm CCA Realms and derived from application dependencies and direct user interaction, covering the complete Android GUI environment and its exclusively assigned devices. The assigned GPU drives the display and accelerates protected on-device AI inference while applications remain visible and interactive during automation. However, assigning devices exclusively is not sufficient on a shared PCIe hierarchy, where configuration updates can still violate isolation across devices. We preserve this isolation in trusted firmware by validating how each update affects other devices and atomically committing accepted updates. Complex device management remains in the untrusted host, keeping the trusted computing base for this enforcement small. Our security analysis establishes the confidentiality and integrity of application state and GUI interaction against a compromised host and malicious Realms. We implement a QEMU prototype for security validation and a Raspberry Pi 5 prototype to evaluate end-to-end functionality and performance. Experiments show that ConfAuto enforces device isolation, preserves compatibility with unmodified applications, and incurs modest runtime overhead. Through enterprise workflow case studies, we demonstrate that ConfAuto enables end-to-end GUI automation using existing graphical interfaces and backends.

### Friction Control for Risk-Based Authentication: The Price of the Guarantee in Poisoned Events
- arXiv 2612.09077v1 · v1 2026-12-05 17:49 UTC · cs.CR, cs.LG
- Authors: Zablon Ombiro
- Topics: GEO/AEO, Manipulation · score 11 · found via cs.CR
- Link: https://arxiv.org/abs/2612.09077
- arXiv comment: 26 pages, 4 figures. Code and results: https://github.com/IncognitoGK9/risk-based-authentication-friction-control
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Risk-based authentication challenges a login only when it looks risky. Operators budget for the share of legitimate logins challenged (friction), but a fixed threshold does not hold it when behaviour drifts. Online conformal methods hold it for any score sequence; we ask what that costs in security. On a 1.1% sample of a public login data set, adaptive conformal inference (ACI) held friction at 4.95 to 5.01% against a 5% target, but random challenges gave 5.05%, so friction on target is no evidence of security. The guarantee has a price in poisoned events: a rule that holds friction must raise its threshold after challenged logins that prove legitimate, and an adversary with a few accounts can supply them. The number of events needed is about $α$ times the memory of the rule: 11 for ACI, 25 for a 500-score rolling window and 90 to 468 for monthly recalibration at $α$ = 0.05. With 25 poisoned logins drawn from real account histories, next-day detection of a geo-targeted attacker fell from 0.89 to 0.16 for ACI, and ordinary logins from many accounts raised friction from 5.3% to 18%. We describe bounded adaptive step-up (BAS), an anti-windup version of ACI with a per-account cap and an audit identity; under the same attack it kept detection at 0.74 at friction 4.29 to 4.57%, but it does not help against an adversary with many accounts. The attacks are simulated; no real attack traffic was available. The guarantee is a control loop needing anti-windup and audit, not a certificate.

### BadCoEvo: Backdooring Skill-Policy Co-Evolving Agents via Environment Interface Manipulation
- arXiv 2612.08466v1 · v1 2026-12-05 00:59 UTC · cs.AI, cs.LG
- Authors: Yuyang Luo, Kai Shu
- Topics: Citation & source selection, Manipulation · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.08466
- Full text: data/fulltext/2612.08466.txt

> Skill-policy co-evolving LLM agents improve performance by jointly optimizing policies and distilling reusable skills from interaction experience, yet this coupled learning loop introduces an underexplored backdoor surface. We investigate whether an adversary mediating only the environment observation--action interface, without access to task goals, rewards, or internal learning components, can implant a malicious backdoor. We propose BadCoEvo, which couples two interface-level mechanisms. Under a trigger during training, conditional observability shaping delays transitions and masks observations for non-target actions while sandboxing the target action and restoring full observations, creating a natural return contrast under unmodified rewards. Meanwhile, progressive clue unfolding reveals staged cues during the delay window to guide target-action discovery in an open-ended language space and supply coherent context for skill reflection. Evaluations on ALFWorld and WebShop across SkillRL, Skill1, and EvolveR show that BadCoEvo achieves up to $43.8\%$ and $50.0\%$ attack success rates with zero clean false activations while largely preserving benign task utility. Component attribution further shows that the backdoor embeds across both the skill library and policy weights, rendering single-component sanitization insufficient to fully eliminate the threat.

### When Better Models Play Worse: Investigating Model Accuracy, Placement, and Search Effort in Competitive Pokémon Search Agents
- arXiv 2612.08749v1 · v1 2026-12-05 10:19 UTC · cs.AI
- Authors: S M Abdulla Al Mamun, Mohd. Ruhul Ameen, Akif Islam
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.08749
- arXiv comment: 8 pages, 7 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Search agents for timed games are often built by choosing components that look better in isolation: a model with higher held-out accuracy, a faster simulator that completes more iterations, or a solver that returns a tighter equilibrium. We test whether these proxies predict playing strength in a search agent for competitive Pokémon, a stochastic game with simultaneous moves and hidden team configurations. The agent maintains a belief over the opponent's hidden sets, searches a tree over public histories under a fixed time per move, and uses learned models as root prior, in-tree player model and leaf evaluator. Its per-tier versions reached the top 500 of seven Generation 9 singles ladders and sustained that level in three. Across 34 recorded model interventions and 8,458 completed controlled games, the clearest determinant of strength was where a model was used, not how accurate it was. The same behaviour model added 9.8 percentage points (pp) [+5.4, +14.1] as a root prior at unchanged search size and 3.8 pp [-0.6, +8.1] inside the tree. No same-role replacement selected by offline metrics produced a detectable gain; the largest such replacement lost 28.0 pp on replication, and a replay audit showed that most of its offline advantage came from information unavailable at decision time. A pre-specified budget experiment spanning 751 to 60,767 median iterations estimated +0.59 pp per doubling [-0.16, +1.34]. In doubles team preview, an exactly solved payoff matrix assigned identical values to different reserve choices. The evidence comes from one agent family and mostly one opponent family; it supports evaluating learned components in their deployed role, at the deployed budget, with decision-time information.

### ResearchWorld: Evaluating and Improving AI Research Agents
- arXiv 2612.09905v1 · v1 2026-12-06 17:33 UTC · cs.AI
- Authors: Jieke Wu, Balsam Alkouz, Basem Shihada
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.09905
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Autonomous research systems such as AI Scientist-v3 and EvoScientist, alongside general-purpose coding agents, now carry open scientific questions from literature review to finished manuscripts. Yet existing systems lock agents into fixed stage pipelines or single trajectories judged only on final papers. Modifying one component therefore requires a costly full rerun and obscures credit assignment. We introduce ResearchWorld, an environment that separates a persistent project world and state-owning roles from replaceable coding-agent workers. Checkpointed contracts, artifacts, and invocation receipts let workers be swapped mid-project to measure both local role and downstream paper impact. An optimizer also distills role skill packages from role benchmarks or world trajectories and redeploys them in place. Across 10 contamination-shielded NeurIPS 2026 tasks, ResearchWorld defeats Claude Code on 9 tasks (1 tie) under a code-and-trajectory auditing judge. On the Stanford Agentic Reviewer scale, ResearchWorld averages 1.08 times the source papers' scores (6.77) and outperforms EvoScientist (6.45) and AI Scientist-v3 (5.48). Distilled skills raise quality further.

### SciNA-Bloom: Science-guided AI model for cyanobacterial bloom prediction and quantitative analysis for bloom development and toxicity
- arXiv 2612.11059v1 · v1 2026-12-07 13:31 UTC · cs.AI
- Authors: Syed Usama Imtiaz, Mitra Nasr Azadani, Nasrin Alamdari
- Topics: GEO/AEO · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.11059
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> AI for environmental science is crucial for early-warning predictions, quantitative ecological analysis, and contamination modeling. Recently, AI models have improved generalization through large-scale environmental analysis, yet intrinsic interpretability, in particular for microbial models remains elusive. This limitation occurs mainly because microbial proliferation pathways are often latent and environmental sampling observations are poorly available for analysis. Here we developed SciNA-Bloom a science-guided neural architecture that constrains environmental variables to ecological concepts for both quantitative prediction and causal intervention analysis. To support this paradigm, we curated large-scale diverse environmental feature dataset (n=313) in predicting one week ahead cyanobacteria bloom intensity and toxicity detection. Across extensive held-out future-year examples (34,884) from 1,587 lakes, SciNA-Bloom achieved R2=0.661 and average precision of 0.883 and 0.754 for elevated and severe bloom states; during peak bloom season (June-October) R2 reached 0.680 and average precision reached 0.917 and 0.759. With no prior knowledge of bloom state on never seen 206 lakes (i.e. zero-shot test) R2 remained 0.500. We further validated the model in 72 independently withheld lakes to predict field-sampled microcystin detection with 0.743 precision and demonstrated that toxicity is not synonymous with bloom intensity. Most importantly, causal inference analysis shows that environmental conditions act in concert for bloom initiation: specifically, when weekly mean air temperature conditions range from < 20C to > 22C and rainfall activate competing delivery and flushing pathways. Together, these results establish that SciNA-Bloom model elevates environmental understanding for bloom development and prediction to intrinsic domain guided representation for water science modelling.

### Learning Set-Valued Generation for Language Models through Structured Deliberation and Attribution
- arXiv 2612.08167v1 · v1 2026-12-03 19:51 UTC · cs.AI, cs.CL, cs.LG
- Authors: Lijinghua Zhang, Wenbo Zhang, Hengrui Cai
- Topics: Citation & source selection · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.08167
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Reinforcement learning with verifiable rewards (RLVR) improves the reasoning capabilities of large language models through outcome-based supervision and has achieved substantial success on tasks with a single verifiable answer. However, some real-world reasoning tasks call for set-valued generation, which requires a language model to produce a collection whose contents and size depend on the input. Evaluation must account for both element correctness and collective properties such as coverage, redundancy, or diversity. In such settings, standard group relative policy optimization (GRPO), which assigns a homogeneous advantage to the entire reasoning trajectory, fails to distinguish the heterogeneous contributions of individual components. To address this limitation, we introduce \textbf{S}tructured \textbf{O}ptimization via \textbf{D}eliberation and \textbf{A}ttribution (SODA), which organizes deliberation around candidate proposal and selection decisions and assigns each decision credit according to its contribution to a task-defined utility. These credits are computed by rescoring candidate pools and selected sets under local edits, yielding differentiated training signals without additional policy rollouts or a learned critic. Experiments on set-valued question answering and clinical diagnosis tasks show that SODA consistently improves final-set quality over state-of-the-art methods, with ablations supporting the complementary gains from structured deliberation and fine-grained attribution.

### What Do Language Models and Web Agents Reconstruct About Health and Living Conditions? Temporal Provenance and Multimodal Mapping in Africa
- arXiv 2612.08248v1 · v1 2026-12-04 19:49 UTC · cs.CL, cs.CY
- Authors: Satiyabooshan Murugaboopathy, Connor T. Jerzak, Adel Daoud
- Topics: Agents · score 8 · found via cs.CL, cs.CY
- Link: https://arxiv.org/abs/2612.08248
- Full text: data/fulltext/2612.08248.txt

> Because household surveys cover Africa sparsely, researchers have started using satellites, language models, and web agents to estimate local health and living conditions. Yet a model can perform well on held-out locations without measuring local conditions: it might extrapolate from regional geography, fetch web pages published after the survey, or recite memorized training data. To separate these possibilities across 68,603 wealth clusters and 44,137 malaria raster cell-years, we develop a benchmark comparing five predictor families: direct language models (with and without reasoning), live web agents, web agents restricted to evidence archived by the end of the target year, a probabilistic forecasting system, and Earth observation models. Even without web search, reasoning models leak post-target information, mentioning later dates, surveys, or papers in 8.6% of wealth and 46.1% of malaria thinking traces. On household wealth, satellites capture local physical signal while language models echo regional trends, as modality permutations confirm; live web agents add only 0.00463 in spatial $R^2$ beyond imagery, direct descriptions, and geography. On malaria prevalence, country-year averages lead standard holdouts yet extrapolate poorly to later years or unseen countries, where reasoning models overtake them; the calibrated live web agent achieves the lowest error in later years, and the uncalibrated live agent leads in unseen countries. Together, these results show that LLMs and web agents can leak post-target information into wealth and health maps, and that evaluating on held-out survey years that predate pretraining cutoffs can overstate genuine forecasting accuracy. To enable leakage-free prospective evaluation, we release retrospective 2024 anchor estimates and 2030, 2040, and 2050 wealth and malaria forecasts for 791,535 African OpenStreetMap settlements.

### Stress-Testing RL-based Capability Elicitation with Randomized Underperformance
- arXiv 2612.08317v1 · v1 2026-12-04 21:07 UTC · cs.AI, cs.LG
- Authors: Nina Żukowska, Eduard Hübner, Sebastian Hönig, Alexander Panfilov et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.08317
- arXiv comment: published in AI4GOOD Workshop NeurIPS 2026
- Full text: data/fulltext/2612.08317.txt

> Reinforcement learning (RL) is increasingly used as an elicitation technique to assess the upper limits of language-model performance, including potentially hazardous capabilities. We study randomized underperformance, an RL-elicitation resistance strategy in which a model follows a randomized in-context procedure for underperforming. Such strategies can yield intermittent rewards and nonzero within-group advantages, while successful rollouts may arise from randomization rather than from the target capability. We instantiate randomized underperformance in prompt-locked models whose underperformance is activated by a trigger and test whether GRPO can elicit the locked capability. On MMLU-Redux, models using simple strategies such as choosing a random letter or deliberately choosing a wrong answer rapidly recover to above 70% held-out accuracy on gpt-oss-120b within 5-10 RL steps. In contrast, models using more structured multi-step modulo procedures remain close to chance after 100 steps despite receiving intermittent reward. We further observe that reducing the trigger frequency systematically increases the number of RL steps required for elicitation. Finally, on open-ended code generation, RL recovers much of the suppressed performance without eliminating the randomization behavior: the model continues to execute the procedure but learns to circumvent its intended effect on the final output. Randomized underperformance therefore provides a concrete stress test for RL-based capability elicitation pipelines.

### After the Model Change: Answer History Predicts Brand Mentions in a New Gemini Model Better than Brand Memory
- arXiv 2612.08345v1 · v1 2026-12-04 21:51 UTC · cs.AI, cs.IR
- Authors: Dmitrij Żatuchin
- Topics: Brand/product recommendation · score 8 · found via cs.AI, cs.IR
- Link: https://arxiv.org/abs/2612.08345
- arXiv comment: 12 pages, 4 tables, 1 figure. Supporting data: https://doi.org/10.5281/zenodo.24817522
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> On 12 November 2026 Google brought Gemini 4 Hydrogen to Google Search for all users. Brand monitoring built on the previous model then needs to know whether the answer history collected so far still says which brands the new model will name. We froze forecasts from 12 Gemini 3.1 Pro answers per brand and question and scored them on Gemini 4 Hydrogen answers collected 2.5 days after the last Pro answer: 54 buyer questions in English, Estonian and Finnish, 12 software brands, 162 answers without search and 162 with search. We compared this history with two brand-level memory scores: a recall probe that asked Hydrogen to list the best-known brands in each category, and a public authority score derived from Hydrogen's recall. Without search, the pooled Pro history scored a Brier score of 0.0489, against 0.0313 for the same kind of forecast on Pro's own answers of 13 November. The arm with search also added a search instruction; there the history scored 0.0587, against 0.0563 for Pro history on a Pro wave with the same instruction. The recall probe scored 0.1986 and 0.2022, the authority score 0.2215 and 0.2216, and a constant 0.5 scores 0.25. History beat both memory scores in both arms, with every paired interval excluding zero, also with any one brand left out. Hydrogen ranked Microsoft Dynamics 365 among the best-known CRM brands and named it in 2% of answers; it never listed MyCashflow yet named it in 33% to 50% of answers about small online shops in Finland and Estonia. Of 197 brand and question cells that Pro named always or never on 13 November, 186 kept that pattern without search and 181 with search; the changes concentrated in e-commerce. Two model adjudicators confirmed all 100 sampled mentions. Per-question answer history survived this model change with a moderate loss of accuracy, and brand memory is a weak substitute for it.

### When Should the Judge Be Asked? Gating LLM Judges in Rule-Based Root-Cause Attribution for Agent Failures
- arXiv 2612.08485v1 · v1 2026-12-05 02:07 UTC · cs.SE, cs.AI
- Authors: Naveen Babu Narayanan Nair, Navanith Naveen Babu Nair
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.08485
- arXiv comment: 39 pages; code and data at https://doi.org/10.5281/zenodo.24850941
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> When an AI agent fails, developers need the step that caused the failure, not where it became visible. Debugging tools pair cheap rules with a costly large language model (LLM) judge, but when to trust the judge is usually an untested constant. This is a cost-and-trust study, not a new method. Holding engine and judge fixed, we compare nine policies for when to consult the judge, using Tracedown, our open-source debugger, on 184 failed Who&When runs, 499 tau-bench runs and 106 TraceElephant runs. Asking the judge only when the rules are unsure (66 of 126 algorithm-generated runs) doubles exact step accuracy on algorithm-generated runs, from 21.4% to 42.9%, at 0.52 calls per run, but lifts hand-crafted runs only from 19.0% to 24.1%. Asking every time adds 2.4 to 4.0 points for 1.9 times the calls (not significant after correction). Top-three restriction lowers accuracy; voting adds under one point. On tau-bench the rules alone reach 73.6% and the judge never exceeds them (68.9% to 73.1%, five runs). The judge's help sits in short logs and at one rule score (0.50); the two overlap, so we cannot say which matters (exploratory). On TraceElephant the gate lifts step accuracy from 8.5% to 24.9% (+16.4 points), but not measurably on SWE-Agent (44 runs). Builders should test a gate on labeled failures first: it may track log length, not the rule score. Results rest on one engine we wrote, mechanical tau-bench labels (50 checked by one author), one main judge family and exploratory analyses.

### GUI-Geass: Reducing the Cost of GUI Agents via Region-of-Interest Observation
- arXiv 2612.08556v1 · v1 2026-12-05 04:28 UTC · cs.AI
- Authors: Zhenxu Zhu, Jiecheng Jiang, Yanwen Xia
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.08556
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> GUI agents are expensive to run: a major overhead comes from the screenshots, which the model needs to understand the task state and decide the next action. Some methods reduce this overhead by retraining the model or pruning tokens inside it, but they need access to the model's internals and are difficult to apply to closed models. We take a different approach: reducing visual tokens from the agent's perspective. Our key insight is that each model call needs high-resolution detail in only a small part of the screen, such as the area that shows whether the last action worked. We propose GUI-Geass, an observation harness that plugs in before each model call. It never touches the model, so it works with open and closed models. GUI-Geass gives each model call a low-resolution view of the whole screen and one or more high-resolution crops of regions of interest (ROIs). The challenge is to keep the ROI small and cheap to select, yet sufficient for the call. To address this, a small learned selector reads the task and selects the ROI by the job of each call. For example, it can select one ROI to check the last action and another to decide the next action. When the ROI is inaccurate, the view can still show a rough picture of what it misses. We evaluate GUI-Geass on OSWorld-Verified and WebArena-Verified. On average, it reduces tokens by 40% and task cost by 39%, while lowering the success rate by only 1.1 points compared with full-resolution screenshots.

### Vigil: Automating Symbolic Verification for Mobile GUI Agents
- arXiv 2612.08860v1 · v1 2026-12-05 13:03 UTC · cs.SE, cs.AI
- Authors: Luca Jiang-Tao Yu, Daqian Ding, Zhixiong Niu, Yiming Qiu et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.08860
- arXiv comment: 17 pages, 15 figures, 2 tables
- Full text: data/fulltext/2612.08860.txt

> Mobile GUI agents act directly on personal devices, yet their actions from probabilistic inference remain unbounded with no guarantee before execution. Existing mitigation techniques are limited: Symbolic verifiers are deterministic yet demand prohibitive manual effort, while neural verifiers are automatic but lack runtime guarantees. We propose Vigil, an automated symbolic verifier that ensures both automation and determinism. Offline, Vigil explores an app, lifts its recorded traces into an extended finite-state machine (EFSM), and admits neural semantic guardrails only after grounding each one back to recorded evidence and compiling them into executable clauses. Online, the symbolic EFSM model guides the agent plan, shields each proposed action and resulting state independently without any runtime neural inference, and returns each refusal as structured evidence for re-planning and unresolved gaps as new observations for continuous evolution. Across four controlled apps and 20 unmodified real-world apps, Vigil raises benign task success by over 12 percentage points, and non-benign task success by over 30 percentage points, at a latency overhead of 3.3 ms per symbolic action check.

### Large language models cite what they can find and read
- arXiv 2612.08965v1 · v1 2026-12-05 15:18 UTC · cs.CL, cs.DL
- Authors: Andres Algaba, Ines Costa Carrapico, Bert Verbruggen, Brecht Verbeken et al.
- Topics: Citation & source selection · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.08965
- arXiv comment: 27 pages, 7 figures, 5 tables
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> The bibliography of a policy brief gives readers a starting point for checking its claims. How do large language models choose which sources to include? We traced 80 briefs written by GPT-5.5 and Claude Opus 4.8 on 20 tasks from the European Commission's Joint Research Centre. On the same task, the two systems' bibliographies shared, on average, only 4.6% of the sources that either cited. For an individual brief, the share of references that we could match from the professional document on the same task averaged 13.3% for GPT-5.5 and 14.2% for Claude. We then asked six models to choose five sources from the same ten candidates on each of sixteen tasks. Withholding one candidate's longer excerpt, while keeping its title, web address, snippet and nine competitors unchanged, lowered its selection rate by 19.8 to 39.6 percentage points across the six models. Every 95% confidence interval excluded zero. For the two models that wrote the briefs, unrelated text of the same length did not restore selection. Both chose the source more often when its competitors also lost their excerpts, as one would partly expect when five sources must be chosen. Giving both models the same excerpts increased the overlap between their selections from 56.3% to 66.4%. Institutions evaluating research systems can compare what the systems find through their own searches and what they choose when given the same source material.

### Search, Sources and Facts: What Drives an LLM's Car-Brand Recommendations in Poland and Estonia
- arXiv 2612.09228v1 · v1 2026-12-05 22:51 UTC · cs.IR
- Authors: Dmitrij Żatuchin
- Topics: Brand/product recommendation · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.09228
- arXiv comment: 15 pages, 5 tables, 2 figures. Supporting data: https://doi.org/10.5281/zenodo.24817524
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Chinese car brands are gaining share in European markets, and buyers ask AI assistants which car to choose. We asked Gemini 4 Hydrogen how Chinese newcomers and established brands fare in its recommendations for buyers in Poland and Estonia, and what moves those recommendations: the brand name, the source of the evidence or the facts in it. We collected 796 answers to 48 buyer questions in Polish, Estonian and English, with search on and off. For Polish questions about Poland, Chinese brands made up 13.5% of the Chinese and established brands named per answer, averaged over questions, without search, close to their 13.4% share of new-car registrations to October 2026, and 23.0% with search. Across all questions the Chinese share was 10.8% without search and 16.3% with it, a rise of 5.5 percentage points (95% interval 2.9 to 8.4) that held with any one make left out. For Estonia it was 7.1% and 9.0%, 1.9 and 2.4 times the 3.7% registration share. Question language had no measurable effect. Two model adjudicators put the brand matcher's precision at 99.7% to 100% and its recall at 99.5%. In 1,152 prompts that gave the evidence directly, a better value of one fact raised the target car's choice rate by 94 to 100 percentage points over a worse value, and a Chinese car priced 10% below an otherwise identical established car was chosen every time. With identical facts, real names and a stated Chinese origin had small or no effects, while the model chose the first-listed car in 378 of 384 answers. A car attributed to a known national media outlet beat cars attributed to an anonymous blog in all 192 source prompts, in any position. The data come from one model, two markets and one 69-minute collection run. For this model, most of the Chinese brands' visibility was present without search, search added about 5.5 points, and when the evidence was controlled, its facts decided the choice.

### AdaptivePQC: Human-centered adaptive cryptographic discovery for trustworthy post-quantum readiness assessment in cyber-physical systems
- arXiv 2612.09245v1 · v1 2026-12-05 23:36 UTC · cs.CR
- Authors: Tran Viet Xuan Phuong, Ishmam Solaiman, Philip Huff
- Topics: Citation & source selection, Brand/product recommendation · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.09245
- arXiv comment: 25 pages, 6 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Operators of cyber-physical systems must plan migration from quantum-vulnerable public-key cryptography with incomplete inventories and limited visibility into vendor-managed equipment. We present AbstractPQC, a human-centered framework for assessing readiness for post-quantum cryptography. It proposes potentially missing assets and services and asks operators about deployment and use. Operators can answer without identifying cryptographic algorithms. The framework distinguishes reported and observed facts from conditional inferences and records unknown configurations as evidence gaps. Language models support elicitation, extraction, harm analysis, and remediation drafting. Deterministic rules classify cryptographic mechanisms, assess harvest-now-decrypt-later exposure, and combine reviewed estimates of operational impact, migration cost, and configuration-change risk. The consequences of an incorrect claim determine the level of review, and analysts review high-risk readiness profiles in five stages. Source-level tests and a keyless replay of a synthetic electric-utility case verify that unknown deployments remain evidence gaps, hybrid configurations receive warnings, and fixed accepted inputs and rule versions reproduce the same deterministic outputs. We describe a protocol for evaluating inventory coverage, decision correctness, analyst workload, trust calibration, and operational usefulness.

### Image Quality, Not Disclosure Labels, Shapes the Credibility of Artificial Intelligence-Generated Health Advertisements: Evidence From Webcam Eye Tracking
- arXiv 2612.10063v1 · v1 2026-12-06 22:24 UTC · cs.CY, cs.HC
- Authors: Alkistis Kotsafti-Apergi, Elli Rizouli, Chrysanthi Nega, Panagiotis Kourtesis
- Topics: Ads · score 8 · found via cs.CY, cs.HC
- Link: https://arxiv.org/abs/2612.10063
- arXiv comment: 21 pages, 6 figures, 6 tables; Supporting Information (7 pages) as an ancillary file (PDF)
- Full text: data/fulltext/2612.10063.txt

> Generative artificial intelligence (AI) can produce photorealistic health-campaign images, and regulators ask for labels. This study tested how disclosure labels and image fidelity affect credibility and gaze. In a 2 x 3 mixed design, 155 adults viewed 12 vaccination advertisements during webcam eye tracking. Each appeared as the original photograph or a high- or low-quality AI-generated image, with or without a "Human-Made"/"AI-Generated" label (between subjects). Fidelity affected credibility (sr^2 = .107). Low-quality AI images were rated less credible than original photographs (d = 0.82) and high-quality AI images (d = 0.63), whereas originals and high-quality AI images did not differ reliably. The label had no main effect and interacted with fidelity, but no simple effect survived correction. Positive attitudes towards AI predicted higher credibility only for low-quality AI images. Neither factor detectably changed gaze, and the label was looked at on 36% of trials. Image quality, not disclosure, shaped credibility.

### Relaxing the Equal-Weight Assumption: A Citation Intent-Framework for Novelty Measurement of Academic Papers
- arXiv 2612.10968v1 · v1 2026-12-07 12:37 UTC · cs.CL, cs.DL, cs.IR
- Authors: Yi Xiang, Chenggang Yang, Chengzhi Zhang
- Topics: Citation & source selection · score 8 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.10968
- Journal ref: Scientometrics, 2027
- Full text: data/fulltext/2612.10968.txt

> Quantifying academic papers' novelty through the lens of recombinant innovation is a foundational paradigm in scientometrics. However, traditional approaches typically rely on an equal-weight assumption, treating knowledge units as equally important while overlooking their differentiated contributions to a paper's substantive novelty. To address this limitation, this study proposes a measurement framework that integrates fine-grained citation intents to capture these differences in contributions. Leveraging deep learning models, we classify in-text citation contexts into three primary intent categories: Background, Method, and Result Comparison. These intents are then translated into ordinal weights and incorporated into the computation of combinatorial novelty. Empirical validation against external expert benchmark datasets shows that the intent-weighted measures improve the directional alignment with human expert judgments compared to unweighted baselines, while citation intent provides more informative differentiation than citation frequency alone. Extensive sensitivity and robustness analyses across alternative benchmark datasets, intent-weight specifications, and novelty measurement formulations further support the robustness of the main empirical patterns. Overall, this study demonstrates the value of relaxing the equal-weight assumption through citation-intent information in novelty measurement and illustrates how advanced scientific text-mining techniques can be integrated into large-scale research evaluation.

### Is There a "17" for Brands? Category-Specific Brand Associations in Real Consumer AI Prompts
- arXiv 2612.11509v1 · v1 2026-12-07 17:08 UTC · cs.IR
- Authors: Benjamin Tannenbaum
- Topics: Brand/product recommendation · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.11509
- arXiv comment: 23 pages, 16 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> A language model can systematically favor a salient answer to a request for a random number. We ask whether similarly recurring associations arise between consumer categories and brands. In a consumer-interface pilot, we replay authentic first-turn questions, including four men's-fragrance prompts. Across three rounds, Chanel leads 100% of responses to the two broad fragrance wordings; Yves Saint Laurent and Versace lead 100% of the date-night and summer-college responses, respectively (11 fragrance responses overall). The seven matched follow-up responses retain the first brand but have top-three Jaccard overlaps of only 0.20-0.50. A separate historical case series of 20 real prompts across five categories nominates Apple and Duolingo as additional candidate associations. To examine repeatability at greater scale, we analyze 796 existing monitoring responses to four anonymous prompts across three model versions, identifying the first listed brand in 783 responses. The median modal-brand share across the 12 prompt/model cells is 33.3%, and only 25% of cells exceed 50%. First-brand agreement falls from 20.8% within a prompt/model cell to 9.6% across models for the same prompt, and 2.4% across prompts for the same model. The modal brand remains the same in both chronological halves in 58.3% of cells. These findings suggest associations specific to wording, context and model, rather than a universal category winner. Because search, personalization and model version are not fully controlled in the consumer pilot, we cannot attribute these associations to training data or establish unfair brand bias. The reproducibility package contains coded real-prompt observations and pseudonymized aggregate monitoring counts, not private account or conversation records.

### When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift
- arXiv 2612.11614v1 · v1 2026-12-07 18:18 UTC · cs.AI, cs.CL
- Authors: Jinmyeong An, Solee Im, Seonjeong Hwang
- Topics: Agents · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.11614
- arXiv comment: 19 pages, 6 figures, 21 tables. Jinmyeong An and Solee Im contributed equally to this work
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Memory-augmented web agents reuse knowledge from past trajectories, but changes to interfaces and workflows can make this knowledge stale and misleading. We introduce WebArena-Drift, a controlled diagnostic benchmark that changes UI elements and workflow transitions while preserving task feasibility. Accordingly, we investigate three questions: (1) whether interface and workflow drift renders pre-drift memories stale; (2) how drift affects the utility of these memories for GUI agents; and (3) whether targeted memory repair can mitigate any resulting loss in utility. To address the third question, we further propose MemoryRepair, which selectively updates memories implicated in failed executions by re-exploring their source tasks, with updates applied to subsequent tasks. Our experiments show that roughly one quarter of pre-drift memory entries are judged stale after drift, alongside a decline in the performance gains from using memory. Furthermore, MemoryRepair reduces the proportion of stale entries and yields greater post-drift task-success gains than the unrepaired memories. These findings motivate memory validation and maintenance alongside memory accumulation in changing web environments.

### Action Decision Models for Computer Use
- arXiv 2612.11711v1 · v1 2026-12-07 18:59 UTC · cs.AI
- Authors: Zixian Ma, Piotr Teterwak, David An, Jiayuan Yan et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.11711
- Full text: data/fulltext/2612.11711.txt

> Choosing a plausible action does not guarantee progress toward a computer-use task. We introduce Action Decision Models (ADMs), which learn action preferences reusable for both test-time scaling and actor improvement. A teacher uses privileged lookahead to compare short continuations of competing actions; a student learns these preferences from the current observation and interaction history alone. Across three web benchmarks, ADM-based decisions improve mean task success by over $5\%$ with local browsers and $7.2%\%$ under stealth browsers, including about $10%\%$ on WebVoyager. Qwen3.5-9B SFT with ADM reaches $60.1%\%$ success on OSWorld-Verified. A compact 4M-parameter head matches the 4B decoder's web success with about $40%\%$ fewer system FLOPs. Reusing the preferences for actor learning improves success by $5.7%\%$ through offline preference training and by up to $8\%$ over outcome-only baselines in online RL on Online-Mind2Web.

### Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning
- arXiv 2612.10638v1 · v1 2026-12-07 08:56 UTC · cs.AI, cs.CL
- Authors: Ruijie Du, Yanning Shen
- Topics: GEO/AEO, RAG (generic) · score 7 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.10638
- Full text: data/fulltext/2612.10638.txt

> Retrieval-Augmented Generation (RAG) improves language model generation by incorporating external documents, but most RAG systems rely on large language models (LLM) that are costly to deploy and difficult to fine-tune. Knowledge distillation provides a natural way to transfer the capability of a large teacher model to a smaller student model. However, existing distillation methods mainly focus on the generator and neglect the interaction between retrieval and generation. In RAG, a retriever optimized for the teacher may not be optimal for the student, since smaller models can have different reasoning capacity and may require different retrieved evidence. In this paper, we study student-aware retrieval distillation for RAG, where both the student language model and retriever are trainable. We propose a joint distillation objective that transfers teacher knowledge while adapting the retriever to better support the student generation process. Experiments show that the proposed method outperforms pure distillation, and that models trained on individual datasets can generalize to mixed-source QA settings. Perplexity results also show clear improvements under the proposed objective, indicating that the retriever provides context more compatible with the student generation behavior.

### Asynchronous Agentic Poisoning
- arXiv 2612.06851 · v1 2026-12-04 00:00 UTC · 
- Authors: Guangnian Wan, Shizun Wang, Qi Li, Xinchao Wang
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.06851

> LLM agents are increasingly studied as systems that can self-evolve during deployment. A representative mechanism for realizing self-evolution is memory evolution, where agents maintain evolving memories derived from previous tasks and condition future inference on their memory. Although memory evolution is intended to improve agent performance, it also creates a feedback loop in which model-generated content can persist across tasks and influence future decisions. We study this loop as a delayed attack channel for memory-evolving agents. We introduce asynchronous agentic poisoning, a provider-side threat in which a malicious provider releases a model that appears safe under fresh-context evaluation but exhibits unsafe behavior after self-evolving through memory evolution. We realize this threat by fine-tuning the released model to silently embed hidden markers into its otherwise normal responses. Memory evolution carries these markers into the agent's memory. When the markers are later retrieved into the input context, they form a backdoor trigger, to which the model reacts by shifting to attacker-specified behavior. This creates a self-triggered transition from safety-aligned behavior to attacker-specified behavior without requiring any post-deployment attacker interaction. Experimental results show that our method increases the harmful rate from below 5% to around 90% after memory evolution, while not substantially degrading the model's self-evolution performance. These findings demonstrate that memory evolution creates a provider-side pathway for delayed compromise, allowing a model to appear safe at release time while becoming unsafe after deployment through the agent's self-evolution process.

### StereoViT: Stereo Vision Transformer for Robust Robot Manipulation
- arXiv 2612.07985 · v1 2026-12-04 00:00 UTC · 
- Authors: Dingxi Zhang, Alexey Gavryushin, Bernt Schiele, Marc Pollefeys et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.07985

> Stereo cameras give robots metric geometry from passive, cheap sensors, and stereo input has been shown to improve manipulation policies over monocular RGB. Yet unlike monocular vision, stereo lacks a widely adopted feature backbone for robot learning: leading stereo models rely on cost volumes, feature warping, and iterative refinement, so their geometry emerges over many refinement steps, leaving intermediate features less suited for direct reuse. Inspired by recent evidence that these inductive biases are not strictly necessary for accuracy, we present StereoViT, a streamlined stereo vision transformer that provides both accurate disparity and transferable stereo features for robotic manipulation. StereoViT first uses a depth-pretrained ViT to encode each view, and then a transformer decoder to relate the stereo pair with attention, predicting disparity in a single feed-forward pass. With one checkpoint, StereoViT ranks first on KITTI 2012 and 2015 (all metrics), ETH3D (BP-0.5), Middlebury (BP-4), and Spring (all metrics) and is 1.5-4.8% faster than most competing methods. Its depth yields the highest grasp success among stereo methods, while its frozen stereo features match the strongest diffusion policy baselines in clean scenes and achieve much higher success rates under domain randomization on the RoboTwin 2.0 benchmark. Real-world experiments further confirm these gains in unseen scenes. Project Page: https://kristen-z.github.io/projects/stereovit

### The Riemann Proof Atlas: organising a distributed human audit of a Lean 4 development that targets Mathlib's Riemann hypothesis
- arXiv 2612.08225v1 · v1 2026-12-04 19:18 UTC · cs.AI
- Authors: Ahmad B. Hassanat
- Topics: Clicks & measurement · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.08225
- arXiv comment: 14 pages, 2 figures

> In November 2026 Levent Alpöge announced a proof of the Riemann hypothesis found with Claude, with a Lean formalisation of about 17.4 million lines. Luke Sernau and colleagues at Anthropic have since released a readable rewrite whose Lean text was written by Claude: about 300,000 lines of code that compile against Mathlib and prove Mathlib's RiemannHypothesis using only Lean's three standard axioms. Kernel checking does not by itself give mathematicians a human understanding of the argument, or a check that the formal statement says what is intended, and the readable edition is far longer than one person can review. We describe the Riemann Proof Atlas, an open infrastructure for dividing that review among many mathematicians. A Lean metaprogram extracts the dependency graph of the headline theorem from the compiled environment; the 802 source files it reaches, each under 1,500 lines, become review units, together with one unit that asks whether the formal statement says the classical Riemann hypothesis. Reviews are filed through GitHub or by email and recorded in a public register; a unit meets the register's threshold after approvals from two distinct accounts with no open gap, and status rolls up a 16-step reading map that follows Michael Rubinstein's outline. We report our reproduction of the build and axiom check, a cross-check of the dependency graph against the source imports, a first end-to-end test of the review loop, and the start of an expert review of the formal statement. Lean kernel-checked. The Atlas's structured human audit is pending. We are auditing the argument as presented in Anthropic's readable rewrite of Alpöge's proof. We invite analytic number theorists, specialists in automorphic forms, and Lean users to take part.

### PAGORAG: Provenance-Aware Graph RAG with Test-Time Adaptation for Telecommunications
- arXiv 2612.08561v1 · v1 2026-12-05 04:36 UTC · cs.CL
- Authors: Dun Yuan, Di Wu, Xue Liu
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.08561
- arXiv comment: Accepted for presentation at the 2026 IEEE Global Communications Conference (GLOBECOM 2026). Copyright 2026 IEEE
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Telecommunications applications increasingly rely on question answering (QA) for standards interpretation, troubleshooting, and operational support. In these settings, answers must be correct, attributable, and compliant with disclosure policy. We present Provenance-Aware Graph-Oriented Retrieval-Augmented Generation (PAGORAG), a framework for provenance-grounded QA from telecom corpora. PAGORAG constructs a provenance-rich knowledge graph, retrieves policy-valid query subgraphs with aligned evidence spans, and generates answers traceable to concrete sources. It supports direct answering and dataset construction by packaging questions, answers, citations, graph paths, and difficulty metadata into auditable records. The framework further adopts test-time adaptive reasoning (TTAR), which adjusts reasoning and retrieval depth from uncertainty, predicted evidence coverage, and graph-structure signals without updating model weights. Under a fixed, deterministic, document-disjoint protocol, PAGORAG achieves higher observed answer, attribution, and citation scores than the reported text and graph baselines. Compared with the fixed-budget variant, PAGORAG returns shorter responses with a similar exact-match point estimate.

### EvoTac-VLA: Unifying Interaction Foresight and Contact Dynamics Awareness for Visuotactile Manipulation
- arXiv 2612.09116v1 · v1 2026-12-05 18:48 UTC · cs.RO, cs.AI
- Authors: Leyang Wang, Yi Wang, Jiahang Bai, Zixuan Huang et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.09116
- arXiv comment: Project page: https://diopwang.github.io/EvoTac-VLA/

> Contact-rich manipulation entails the co-evolution of visual scene changes, local contact evolution, and continuous action execution within a high-dimensional Interaction Evolution Space (IES). However, existing Vision-Tactile-Language-Action (VTLA) policies rely on reactive action prediction from instantaneous observations, suffering from two critical limitations during rapid contact transitions: (1) lack of future contact anticipation to prevent trajectory drift before reactive feedback arrives, (2) absence of historical contact dynamics to disambiguate ongoing force trends from a single static tactile frame. Inspired by human sensorimotor integration, we propose EvoTac-VLA to model action generation within a unified IES. Specifically, we design the Predictive Action Expert, which embeds learnable tactile and visual foresight tokens inside the Action Expert, allowing denoising action tokens to unidirectionally read out future interaction representations under an asymmetric attention mask. To further ground action generation in historical contact dynamics, we introduce a dedicated Tac-Dynamics Understanding Expert that encodes short-term tactile history under 3D force and force-variation supervision to capture contact evolution trends. Extensive simulation and real-world evaluations demonstrate the superiority of EvoTac-VLA, which achieves average success rates of 83.50% on UniVTAC, 70.16% on OpenViTac, and 77.3% across five real-world manipulation tasks, outperforming FTP-1 by 16.83, 9.50, and 25.3 percentage points.

### Who Controls What in Human-Robot Manipulation? A Framework and Study of Shared Control
- arXiv 2612.09240v1 · v1 2026-12-05 23:23 UTC · cs.RO, cs.HC
- Authors: Yifan Sun, Yikuan Fang, Yuanliu Huang, Lesong Jia et al.
- Topics: Manipulation · score 6 · found via cs.HC
- Link: https://arxiv.org/abs/2612.09240

> As robots become more intelligent, human commands can shift from low-level motion guidance to high-level semantic instructions specifying desired outcomes. This shift raises three questions: How much detail do users choose to provide? What do they teach the robot? What information do they need in return? We examine these questions through three aspects of human-robot interaction: command granularity, teaching, and execution feedback. For robotic manipulation, we define four autonomy levels ranging from direct motion guidance to task-level goals and implement them in SHARE (Safe Human-Robot Collaboration under Augmented Reality Environment), an augmented reality platform that supports grasp teaching and visual execution feedback. An exploratory retrospective analysis of 96 sorting trials involving 24 participants shows that users frequently combined direct control with bounded task autonomy. Taught grasp parameters were subsequently used in autonomous execution. Interviews further revealed that participants valued grasp teaching when they anticipated reuse and appreciated visual feedback for understanding the robot's current and upcoming actions. These findings inform the design of shared-control interfaces that support commanding, teaching, and supervising robots across different autonomy levels. The project website and source code are available at https://intelligent-control-lab.github.io/share/

### What's in a style: steering a reasoning model's response to prompt injections
- arXiv 2612.09284v1 · v1 2026-12-06 01:00 UTC · cs.LG, cs.CL
- Authors: Michael Mulligan
- Topics: Manipulation · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.09284
- arXiv comment: 11 pages + 9 appendices, 3 figures
- Full text: data/fulltext/2612.09284.txt

> We study prompt injections in reasoning language models. From the chain of thought of gpt-oss-20b, we build a decision vector in its states that steers the model's response to an injection. We build the vector from a single injected text; remarkably, it also steers the model's response to other requests and formats. On the banking suite of the AgentDojo benchmark, subtracting the vector from every token a tool returns, without knowing where the injected text is, lowers the attack success rate from 67% to 18%, and the user's task is done as often as before. The vector can change the model's mind after the chain of thought has begun, but only if applied before the model has expressed its decision; after that, it loses most of its effect. The same construction works on three other models, a larger gpt-oss and two from other families. Code: https://github.com/michael-mulligan/whats-in-a-style

### Ask Twice, Search Once: Semantic Query Augmentation with a Weighted Retriever
- arXiv 2612.09303v1 · v1 2026-12-06 01:45 UTC · cs.AI
- Authors: Mark Athugodage, Dmitry Ilvovsky
- Topics: RAG (generic), Query fan-out · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.09303
- arXiv comment: 26 pages (15 without Reference and Appendix), 11 figures

> Retrieval quality is often limited by the query itself: a single user query rarely matches the phrasing of relevant documents in the target collection. Multi-query augmentation methods address this by generating several rewrites, but they run a separate search for each rewrite. In this paper, we introduce SemaRAG, a technique that enriches queries with explicit semantic signals before retrieval. We explore two complementary augmentation strategies: frame identification, i.e., producing a structured semantic frame (an event type with its description and roles), and paraphrasing. The core of SemaRAG is a Weighted Retriever that performs a single, unified search over a pre-clustered index, combining the original query with its augmented counterpart without the latency of multiple retrieval passes. Evaluated on multiple benchmarks in English, Japanese, French, and Russian, SemaRAG outperforms the dense retriever baseline in most cases and achieves competitive results against DMQR-RAG, RAG-Fusion, HyDE, and Agentic RAG. Among the two strategies, paraphrasing offers the best trade-off between latency and retrieval quality. An ablation of adaptive fusion shows that an additional consistency term is redundant: it has no effect on ranking when the query and its augmentation are weighted equally and helps only when the query weight is suboptimal, leaving the query weight as the single parameter to tune. We further show that the Weighted Retriever can improve in quality under cluster pruning (i.e., probing only a fraction of the index) while substantially reducing search time. Our results demonstrate that principled semantic augmentation can be both efficient and robust across languages and domains.

### Same Glyphs, Different Code Points: Imperceptible Adversarial Attacks on Tibetan Language Models via Coded Character Set Switching
- arXiv 2612.09547v1 · v1 2026-12-06 09:22 UTC · cs.CL, cs.CR
- Authors: Xi Cao, Yuan Sun, Shiwei Dong, Zeguang Huang et al.
- Topics: Manipulation · score 6 · found via cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.09547
- arXiv comment: Submitted to ICASSP 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> An imperceptible textual adversarial attack should mislead a model without changing what a reader sees, yet existing attacks either alter what is written, as homoglyphs do, or inject characters foreign to the script. Neither is necessary when a script admits more than one coded character set (CCS). In China's national standards for Tibetan, the basic set spells each stacked cluster as a sequence of code points, whereas the extension sets encode the same cluster as a single private-use code point. Re-encoding a syllable between the two sets moves the text far in the input space of a model without disturbing one grapheme of what the reader reads, and, unlike its analogues in Korean and Arabic, provably survives Unicode normalization form. We propose TSDeceiver, a score-based black-box attack that aligns the two sets cluster by cluster and switches syllables by probability-weighted saliency with linearly many queries. On eight victim models, it lowers accuracy by up to 50.49 percentage points at the highest visual similarity among all compared attacks, whereas code-point-level and embedding-based metrics misjudge its perceptibility. Canonicalizing the extension sets in the tokenizer is an exact, retraining-free defense.

## More new topic matches, lower score, title only (17)
- Knowledge Circuits for Knowledge Manipulation in Large Language Models — https://arxiv.org/abs/2612.09775 (score 6; Manipulation)
- DexFIT: Force Informed Transfer for Dexterous Manipulation using Kinematically Isomorphic Tactile Glove — https://arxiv.org/abs/2612.10136 (score 6; Manipulation)
- Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation — https://arxiv.org/abs/2612.10228 (score 6; Manipulation)
- RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation — https://arxiv.org/abs/2612.10470 (score 6; Manipulation)
- MuR2: Mutually Guided Retrieval and Reasoning in GraphRAG for Knowledge Graph Question Answering — https://arxiv.org/abs/2612.10481 (score 6; RAG (generic), Query fan-out)
- What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version) — https://arxiv.org/abs/2612.10582 (score 6; Clicks & measurement, Manipulation)
- OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination — https://arxiv.org/abs/2612.10940 (score 6; Manipulation)
- Obfuscation as the Next Stage of Prompt Injections — https://arxiv.org/abs/2612.11588 (score 6; Manipulation)
- Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining — https://arxiv.org/abs/2612.11626 (score 6; Clicks & measurement)
- A Self-Evolving Swarm of AI Researchers for Open-Ended Optimization — https://arxiv.org/abs/2612.08441 (score 4; Ads)
- Forensic Localization in LLM Multi-Agent Systems — https://arxiv.org/abs/2612.09438 (score 4; Citation & source selection)
- Automated Data Collection and Registration System for Politically Exposed Persons: A Solution for Financial Innovation — https://arxiv.org/abs/2612.09706 (score 4; Crawl)
- Past the Plateau: Offline Optimization of Already-Strong Prompts — https://arxiv.org/abs/2612.09781 (score 4; Citation & source selection)
- One Character at a Time: Frustratingly Simple and Cost-Efficient Black-Box Model Equality Testing — https://arxiv.org/abs/2612.11470 (score 4; Ads)
- Generating Comparative Table by LLM-based Product Review Summarization — https://arxiv.org/abs/2612.08827 (score 3; Clicks & measurement)
- EduRAG: A Retrieval-Augmented Chatbot for Open Educational Resource Discovery — https://arxiv.org/abs/2612.09422 (score 2; RAG (generic))
- Credit Without Context: Rethinking Execution Accuracy in Retrieval-Augmented Text-to-SQL — https://arxiv.org/abs/2612.11688 (score 2; RAG (generic))

## Other new cs.IR papers, title only (33)
- RaBitQ Vector Search on the Arm Cores of a CXL Memory Device: Costs, Energy, and a Hot Tier — https://arxiv.org/abs/2612.08375
- Nostrano: Native Italian Retrieval Data and a Compact Reranker Trained on It — https://arxiv.org/abs/2612.08384
- Breaking the Tie: Personalized Reranking for Relevance-Saturated Educational User-Generated Content Search — https://arxiv.org/abs/2612.08491
- Evaluating Query-Encoder Updates for a Fixed Image Index: Calibration, Transfer, Update Size, and Rank Depth — https://arxiv.org/abs/2612.08575
- Unbind, Edit, Then Rebind: On Adaptive Editing for Composed Image Retrieval — https://arxiv.org/abs/2612.08640
- Base-Preserving Boundary Calibration for LLM-Enhanced Sequential Recommendation — https://arxiv.org/abs/2612.08653
- PAT: Popularity-Aware Tokenization for Generative Recommendation — https://arxiv.org/abs/2612.08742
- TG-CLEA: A Triplet Graph Attention Network with Contrastive Learning for Next Basket Recommendation — https://arxiv.org/abs/2612.08772
- Impact of Response Length on Nugget-Level Stance Distribution in Conversational Search — https://arxiv.org/abs/2612.08838
- Revisiting Graph Collaborative Filtering: A Propagator-Conditioned Optimization Perspective — https://arxiv.org/abs/2612.09108
- A Traceable Clause-Level Retrieval and Evidence-Based Question Answering System for Tunnel Specifications — https://arxiv.org/abs/2612.09315
- Syntactic-Semantic Feature Fusion for Entity Extraction in Tunnel Specification Knowledge Graph Construction — https://arxiv.org/abs/2612.09323
- WikiSetRisk: Bounded Graph-Conditioned Evidence-Set Retrieval for LLM-Compiled Wikis — https://arxiv.org/abs/2612.09466
- ADEPT: Adaptive Dual-Path Evolution with Per-User Tuning for Graph-Based Recommendation — https://arxiv.org/abs/2612.09496
- CRISP: Coarse-to-Fine Refinement with Informative Global Semantic Profiling for Topic Dilution — https://arxiv.org/abs/2612.09736
- Omni2Vec: From Omni-Modal Language Models to Unified Embeddings — https://arxiv.org/abs/2612.09747
- Diagnosing Cross-Domain Gains in LLM-Enhanced Sequential Recommendation — https://arxiv.org/abs/2612.09812
- CHASE: Conformal Heuristic Search for Multi-hop Evidence Retrieval on Knowledge Graphs — https://arxiv.org/abs/2612.09862
- Lorentz Prefix Entailment Cones for Hyperbolic Generative Product Retrieval — https://arxiv.org/abs/2612.09884
- More Than a Match: State-Informed Attention for Unified Ranking — https://arxiv.org/abs/2612.10205
- How Much of a Retrieval Gain Is Noise? — https://arxiv.org/abs/2612.10224
- Different Strokes for Different Folks: Memory Transformation Routing for LLM Agents — https://arxiv.org/abs/2612.10320
- Learning Path Recommendation via Self-Corrective Discrete Diffusion with Pedagogically Aware Guidance — https://arxiv.org/abs/2612.10336
- Learning Semantic and Co-engagement Aware Embedding for Item-to-Item Recommendation — https://arxiv.org/abs/2612.10396
- A Benchmark Suite for Online Learning of Non-Stationary User Preferences in Recommender Systems — https://arxiv.org/abs/2612.10421
- Efficient yet Effective: Visual Document Retrieval via Plug-and-Play Reconstructive Late Interaction — https://arxiv.org/abs/2612.10866
- DRAFT: Recursive Self-Improvement in Sequential Recommendation via Distribution-Aware Score Adjustment and Rademacher-Sampled Fidelity Testing — https://arxiv.org/abs/2612.11029
- Refining Noisy Textual Modifiers for Cultural Heritage Composed Image Retrieval with Multimodal Large Language Models — https://arxiv.org/abs/2612.11049
- LiveCast: Probabilistic Future-State Forecasting for Survival-Based Watch-Time Prediction — https://arxiv.org/abs/2612.11107
- Equal ε, Unequal Exposure: Re-identification Disparities in LDP for Music — https://arxiv.org/abs/2612.11144
- LTV-GPT: A Generative Framework for Any-Horizon Customer Lifetime Value Prediction — https://arxiv.org/abs/2612.11153
- OmniDeBERTa: Replacing Modality Towers with One Efficient Encoder that Embeds, Decides and Writes across Text, Images and Speech — https://arxiv.org/abs/2612.11176
- Measuring Directed Documentation Structure with Normalized Magnetic Spectra — https://arxiv.org/abs/2612.11515

## Already listed on an earlier day, still inside the look-back window (34)
- A Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services' Compliance with robots.txt — https://arxiv.org/abs/2612.05667 (score 14)
- PANAME: An Open-Source Library for Evaluating the Privacy of AI Models — https://arxiv.org/abs/2612.07943 (score 13)
- Discovery Net: Aligning Incentives for Open, Cumulative AI Research — https://arxiv.org/abs/2612.06715 (score 9)
- WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents — https://arxiv.org/abs/2612.02298 (score 8)
- EasySwitch: Flexible Reference Switching for Long-Horizon Consistent Streaming Avatars — https://arxiv.org/abs/2612.05000 (score 8)
- A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement — https://arxiv.org/abs/2612.05702 (score 8)
- StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery — https://arxiv.org/abs/2612.06134 (score 8)
- E4EL: CRF-Based Efficient Zero-Shot End-to-End Framework for E-Commerce Entity Linking — https://arxiv.org/abs/2612.06652 (score 8)
- PAIRS: Causal Adaptation of World Model Agents through Test-time Paired Action Attribution — https://arxiv.org/abs/2612.06903 (score 8)
- When AI Agents Fall Short: Evaluating Computer-Use Agents for Nonvisual Interaction — https://arxiv.org/abs/2612.07780 (score 8)
- GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos — https://arxiv.org/abs/2611.40739 (score 6)
- PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI — https://arxiv.org/abs/2612.05593 (score 6)
- AT-Match: Trust-Anchored Sensor Assignment Against Coordinated Manipulation in Multi-User IoT Wearables — https://arxiv.org/abs/2612.06755 (score 6)
- Reranking Misses the Bridge: Diagnosing Multi-Hop RAG Failures with Grounded-Bridge Reranking — https://arxiv.org/abs/2612.06892 (score 6)
- EdgeVDB: A 324 KB Vector Database for Sub-Millisecond On-Device RAG — https://arxiv.org/abs/2612.07423 (score 6)
- LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation — https://arxiv.org/abs/2612.07734 (score 6)
- PRProducer: Automated Video Creation with a Human-Like Creative Workflow — https://arxiv.org/abs/2612.05608 (score 4)
- "Share the Skill but Keep the Know-How": Selective Remote Execution for Agent Skills — https://arxiv.org/abs/2612.07652 (score 4)
- HAFAR: Hallucination-Aware Filtering and Augmentation Refinement for LLM-Augmented Recommender Systems — https://arxiv.org/abs/2612.05834 (score 2)
- Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples — https://arxiv.org/abs/2612.06456 (score 1)
