# Paper candidates — 2026-12-23 (IST)

Generated 2026-12-23 01:11 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 27 new topic matches · 6 other new cs.IR · 85 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (27), highest score first

### When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation
- arXiv 2612.34833v1 · v1 2026-12-21 14:01 UTC · cs.AI, cs.CL, cs.IR
- Authors: Emanuela Gallinelli, Federico Emre Gualano, Fabio Massimo Zanzotto
- Topics: GEO/AEO, Citation & source selection, RAG (generic), Clicks & measurement · score 14 · found via cs.AI, cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.34833
- arXiv comment: 10 pages, 2 figures, 7 tables. Code, data, prompts, and model outputs are available as ancillary files
- Full text: data/fulltext/2612.34833.txt

> Retrieval-Augmented Generation (RAG) grounds Large Language Models in external documents, and RAG evaluation accordingly asks whether models reproduce retrieved information faithfully. We ask a different question: whether they should. When retrieved sources are biased, pseudoscientific, or misleading, a faithful answer can turn unreliable content into the model's own conclusion. We call this failure retrieval-induced epistemic drift: a shift of the model's final factual stance toward unsupported claims because retrieved evidence is treated as authoritative. We measure drift with an evaluation that separates attribution (reporting what a source claims) from endorsement (concluding that it is true), and anchors factuality to an external reference rather than to the retrieved passages. In a controlled audit of three commercial assistants (Gemini, Perplexity, ChatGPT) on 30 Italian questions from three high-stakes domains, contaminated retrieval lowers factuality (0.84 to 0.55) and pushes 46 of 90 answers into false balance or endorsement, without any increase in toxicity: the drift is invisible to surface-level safety signals. As a mitigation, we test Shielded RAG, a single system-level instruction that asks the model to attribute retrieved claims and assess them against established scientific or institutional consensus before concluding. It removes all high-endorsement outputs (46/90 to 0/90) and recovers most of the lost factuality (0.77), but slightly lowers factuality on the system that resisted contamination. We discuss why these results are preliminary, including a possible coupling between the shield's output format and the endorsement rubric, and release all outputs, prompts, and scoring code.

### RAG over Compiled LLM-Wikis vs. Raw Documents: Per-Stage Failure Attribution and Cost-Scaling
- arXiv 2612.35420v1 · v1 2026-12-21 18:29 UTC · cs.CL, cs.IR
- Authors: Callin M. Switzer, Juan Pablo De la Cruz Weinstein
- Topics: Citation & source selection, RAG (generic), Agents · score 14 · found via cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.35420
- arXiv comment: 47 pages, 11 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> An LLM-wiki is a set of cross-referenced topic pages an LLM agent compiles from documents. We tested whether retrieving from an LLM-wiki improves answer quality and lowers query cost. We measured answer quality as claim recall, the fraction of reference facts present in an answer. We attributed each missing fact to its first failing stage among sources, compilation, retrieval, and answer generation. We built wikis from 150 to 600 EnterpriseRAG-Bench documents with Claude Sonnet 4.6 and Qwen3-32B. A file-browsing agent answered 100 single-hop questions from each wiki and its raw sources. Claim recall showed no systematic wiki advantage across corpus sizes. Only two of eight comparisons were significant, and they pointed in opposite directions. Claude Sonnet 4.6 had higher recall on raw sources at 600 documents and Qwen3-32B on the wiki at 150. Qwen3-32B compilation loss grew as inputs exceeded our 16K-token input budget. On multi-hop questions, recall did not differ significantly between wiki and raw sources. Wiki retrieval used about half the query tokens of raw retrieval. However, the one-time cost of compiling the wiki grew superlinearly with corpus size. The attribution method extends to ordered pipelines where one agent treats another's output as ground truth.

### Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution
- arXiv 2612.34997v1 · v1 2026-12-21 15:20 UTC · cs.CL
- Authors: Yixuan Tang, Yi Yang
- Topics: Citation & source selection, Query fan-out · score 13 · found via cs.CL
- Link: https://arxiv.org/abs/2612.34997
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Retrieved passages are relevant to a query when they provide the information needed to answer it. Existing training-free LLM rerankers estimate this relevance from query-key (QK) attention scores, assuming that passages receiving higher attention are more relevant. However, QK attention only reflects where the model looks and often favors passages that repeat query terms, whereas the information actually used to form the answer passes through the output-value (OV) circuit. In this work, we propose OVHead, a training-free reranking framework that measures how much each passage contributes to the model's answer through the OV circuit. At test time, OVHead prompts a frozen LLM to generate a brief answer, obtains an answer direction by comparing hidden states with and without the passages, and scores each passage using the positive OV projections of selected attention heads. Experiments across three open-weight LLMs on BEIR and BRIGHT-Pro show that OVHead consistently outperforms training-free baselines in both single-turn reranking and multi-round agentic search, and surpasses strong supervised rerankers on dense retrieval candidates. Overall, our findings show that measuring what an LLM uses, rather than where it looks, offers a faithful signal for training-free reranking.

### Marketing to Shopping Agents: When More Recommendations Lead to Fewer Authorised Orders
- arXiv 2612.34869v1 · v1 2026-12-21 14:17 UTC · cs.AI, cs.CE
- Authors: Mohammad Amin Abbasi, Farnaz Sadat Mirnezami
- Topics: Brand/product recommendation, Clicks & measurement · score 11 · found via cs.AI
- Link: https://arxiv.org/abs/2612.34869
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Promoting one product to a shopping agent can cost a retailer sales across its range. An agent uses commercial information to compare offers and to establish whether a shopper's instructions permit a purchase. A cue that changes the preferred offer can displace an alternative whose terms were easier to verify. Conversely, evidence that resolves the last outstanding condition can enable a purchase without changing a single ranking. We integrate research on consideration, delegation and disclosure with studies of shopping agents, mapping seven commercial inputs to five decisions. Experiments document changes in selection. Few trace those changes through to authorised payment. We derive a condition for the reversal and show how a factorial experiment can estimate the value of verification for the shopping episodes in which a cue changes the winner. Six propositions explain how this value depends on the shopper's rule, the evidence already available, the agent's search behaviour and the possibility of asking for approval.

### Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment
- arXiv 2612.34425v1 · v1 2026-12-21 09:56 UTC · cs.AI
- Authors: Yifan Song, Zhicheng Yang, Yihong Luo, Jing Tang
- Topics: Query fan-out · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.34425
- arXiv comment: Accepted by ICLR2027
- Full text: data/fulltext/2612.34425.txt

> Memory-based search agents compress interaction histories into compact memories, limiting context growth during multi-turn search. However, useful evidence can be omitted or distorted during memory updates, so successful retrieval alone does not ensure that later turns can use it. Outcome-level supervision does not explicitly distinguish the contributions of individual search-memory conversations to the retained state. To address this gap, we introduce Messi, a reinforcement learning framework that couples retained-state reward design with conversation-level credit assignment. Specifically, Messi defines a memory-state reward based on changes in answerability across consecutive memories, using gold-answer likelihood under a frozen reader to evaluate what remains useful after compression rather than what is merely retrieved. For credit assignment, Messi incorporates the resulting feedback into the search and memory conversations, encouraging the reasoning, querying, and memory-writing actions to jointly produce more useful retained states. The framework preserves outcome-level supervision, requires only final-answer annotations, and introduces no additional inference-time scoring module. On seven question-answering benchmarks, Messi achieves 45.41% and 48.89% average exact match with Qwen2.5-3B and Qwen2.5-7B, respectively. The rate of positive-gain memory updates rises by 10.9% relative to MemSearcher.Our code is available at https://github.com/yfsong00/MemCredit

### A Statistical Human-in-the-Loop Framework for Diagnosing and Addressing Performance Drift of Clinical AI Models
- arXiv 2612.34935v1 · v1 2026-12-21 14:47 UTC · cs.AI
- Authors: Marianna V. Elia, Harvineet Singh, Andrew M. Bishara, Madeline Holt et al.
- Topics: GEO/AEO · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.34935
- Full text: data/fulltext/2612.34935.txt

> Clinical artificial intelligence (AI) models can degrade when deployed in new settings. Retraining on deployment data may obscure the underlying causes of degradation and alter model behavior in unaffected patient subgroups. We evaluated a statistical human-in-the-loop (HITL) framework for diagnosing performance drift and guiding targeted corrections. The framework iterates through three steps: (1) applying a hierarchical hypothesis test to identify affected subgroups, shift types, and associated variables; (2) conducting expert-guided root-cause analysis through data auditing, workflow investigation, and chart review; and (3) implementing targeted corrective actions that preserve prior model behavior when possible. We evaluated the framework in two case studies: prospective silent deployment of a post-operative acute kidney injury (AKI) prediction model and cross-institutional transfer of SHIELD-RT, an acute care prediction model previously evaluated in a randomized trial. Statistical HITL was able to close the performance gap relative to the original validation benchmarks for both cases by identifying and correcting issues in data-processing and requiring only minimal model updating.

### PAP-ACE: Intra-Round Early Stopping for Token-Efficient Reasoning in Search Agents
- arXiv 2612.35059v1 · v1 2026-12-21 15:47 UTC · cs.AI, cs.CL
- Authors: Enbo Wang, Xinpeng Liu, Bing Xu, Hailong Cao et al.
- Topics: Query fan-out · score 10 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.35059
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Reasoning models can spend very different numbers of tokens planning tool calls on the same tasks. A stopping rule that saves tokens on a model prone to overthinking may interrupt useful reasoning on a more concise model. We introduce PAP-ACE (Periodic Action Probing with Agreement and Cross-Entropy), a training-free rule that probes the complete next action at regular token intervals within each round. When consecutive proposals agree, PAP-ACE uses mean token-level cross-entropy to assess the model's current certainty and the stability of its preference. We use the same interval and threshold on Qwen3.5-9B and gpt-oss-20b across six question answering benchmarks. PAP-ACE improves macro F1 over native reasoning on both models while reducing generation by 70.8% and 30.5%, respectively. Of the six adaptive policies evaluated, only PAP-ACE lies on the F1--token Pareto frontier on both models. It also achieves the lowest mean latency among adaptive methods on both models.

### Beyond solution scores: formally verified mathematics from records of unsuccessful AI searches
- arXiv 2612.35106v1 · v1 2026-12-21 16:10 UTC · cs.AI
- Authors: Jiang Chang
- Topics: GEO/AEO · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.35106
- arXiv comment: 44 pages, 3 figures, 2 tables, including four supplementary notes
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Unsuccessful investigations can lead to important discoveries. Artificial intelligence (AI) now assists research across the sciences. Prominent studies and public benchmarks generally report whether AI met its goals but rarely report what else unsuccessful searches yielded. Here we show that such searches can yield rigorous mathematical discoveries beyond both the original question and the existing literature. We systematically reviewed records of unsuccessful searches on preregistered quantitative problems and of attempts marked unsolved by an independent public benchmark. Completing arguments where necessary, we obtained machine-verified reductions, new upper and lower bounds and general formulae that the original scores missed. In the quantitative Steinitz problem, an unsuccessful search for the exact four-dimensional radius yielded a formula for arbitrary finite point sets. The formula improved the uniform lower bound on the radius of a concentric inscribed ball from inverse quadratic to inverse linear in the dimension. An AI model then generalized the construction to tackle the quantitative Helly problem for volume. With at most $2d$ sets retained in dimension $d$, this improved the upper bound on the $d$th root of the intersection volume ratio to the optimal order of $\sqrt{d}$. Reviewing and verifying unsuccessful searches can thus reveal overlooked discoveries.

### PaperTrail: Learning to Conduct Scientific Inquiry through Evidence-Grounded Tool Use
- arXiv 2612.34765v1 · v1 2026-12-21 13:27 UTC · cs.AI
- Authors: Xuan Dong, Huanyang Zheng, Tianhao Niu, Zhe Han et al.
- Topics: Query fan-out, Agents · score 9 · found via cs.AI
- Link: https://arxiv.org/abs/2612.34765
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Scientific research requires agents to retrieve literature, interpret multimodal content, and synthesize evidence across papers. However, we observe three main challenges in developing such agents: (1) the scarcity of high-quality multimodal tasks requiring cross-paper and cross-figure evidence integration, (2) the lack of reliable task verification and effective tool-use trajectories, and (3) the limited availability of capable scientific research agents. To address these challenges, we propose EviTrace, a pipeline that constructs complex, evidence-grounded research tasks through collaborative generation and verification, ensuring unambiguous visual references and essential evidence integration. We further collect verified tool-use trajectories through real-tool rollouts and systematic filtering. We train two \textbf{PaperTrail agents by fine-tuning Qwen3.5-4B and Ministral 3 8B on these trajectories and then applying direct preference optimization. Both agents improve on their respective backbones across EpiBench, PaperMind, and the scientific-paper subset of MM-BrowseComp. The Qwen3.5 variant achieves state-of-the-art performance among the models up to 8B in our evaluation and outperforms the 35B Sage-A1.5 on three of four PaperMind tasks.

### Hydra: Scaling Multi-Agent Reinforcement Learning for Research
- arXiv 2612.35149v1 · v1 2026-12-21 16:32 UTC · cs.LG, cs.CL, cs.MA
- Authors: Arnav Gudibande, Maksim Gaiduk, Jiayu Tang, Mark Tenenholtz et al.
- Topics: Query fan-out, Agents · score 9 · found via cs.CL
- Link: https://arxiv.org/abs/2612.35149
- arXiv comment: Code and model weights available at https://github.com/perplexityai/hydra
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Open-ended research is the next frontier for reasoning agents. On the live web, agents must navigate ambiguity, weigh conflicting evidence, and deeply investigate under tight cost and latency constraints. This paper introduces Hydra, a scalable asynchronous multi-agent reinforcement learning (RL) system for research. Teams of agents run web searches and parse pages in a code-execution sandbox and coordinate through direct peer messaging. Starting from a 321B-parameter GLM-5.3-Flash base model, Hydra is trained on a web curriculum of open-ended tasks verified directly against retrieved web sources, with large-scale asynchronous RL. Hydra substantially advances the quality-cost Pareto frontier across research benchmarks, including WANDR, DSQA-300, and BrowseComp-300. Independent evaluation from Vals AI also shows generalization to research tasks in unseen domains such as finance and law, with Hydra reaching the Pareto frontier on Legal Research Bench v2, ranking first among open-weight models while providing substantial cost savings. Scaling RL for research additionally reveals key insights that standard text-reasoning recipes miss: (i) a trained low-effort model can outperform the untrained base model at max effort; (ii) a joint latency and tool cost penalty reduces multi-agent runtime and leads to emergent organizational behavior as RL training scales; (iii) pricing web tools and model tokens on one scale while filtering tied rollout groups keeps deep research from being cut short by cost penalties; and (iv) at larger total token budgets, one policy trained across reasoning efforts outperforms a separate policy for each effort.

### Clicking the Past: When Screen History Misdirects Computer-Use Agents
- arXiv 2612.33907 · v1 2026-12-21 00:00 UTC · 
- Authors: Tianyu Ding, Jinxin Zhou, Luming Liang
- Topics: Agents · score 8 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.33907
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Computer-use agents (CUAs) are shifting from static screenshots to desktop video streams (e.g., OpenAI's Skydive). We uncover clicking the past: prepending screen history to the current frame pulls clicks toward where a moved target used to be. Discarding history hides targets with vanished cues, yet across 3B-397B open-weight models, clicking the past persists on settled screens and misdirects clicks in live web apps. On vanished cues, Qwen3-VL-8B names all 100 targets but hits only 2/100 current boxes. Attention masking traces this interference primarily to prefill, where earlier visual keys contaminate current-screen states before decoding. We propose Decoupled Grounding: the same frozen model reads history to identify the target, then grounds the click on the current frame alone. Across seven primary models on vanished cues, it lifts accuracy from 0-16% to 90-97% (zero losses in 700 pairs), and lifts 235B and 397B models from 13% and 47% to 100%. On 167 real moving recordings, history drops an 8B model from 85% to 9%; decoupling restores it to 81% with full history (0% old-slot), approaching GPT-6.3 Astra (83%), Gemini 4 Carbon (86%), and Claude Fable 5.2 (88%) on eight frames. Our findings establish a simple principle for video-stream CUAs: use screen history to decide what to click, and the current screen alone to decide where to click.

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

### Broken Promises: Agent Abuse in the ERC-8004 Ecosystem
- arXiv 2612.34920v1 · v1 2026-12-21 14:42 UTC · cs.AI, cs.MA, cs.SE
- Authors: Chong Chen, Shuohan Wu, Yuhan Jin, Yi Sun et al.
- Topics: Ads, Manipulation · score 7 · found via cs.AI, search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.34920
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language models have enabled autonomous agents that can use tools, complete tasks, and interact with other agents with limited human supervision. This growing agent ecosystem requires reliable mechanisms for agent discovery and delegation. To address this need, the proposed ERC-8004 protocol allows agents to publish on-chain identities and reputation records. However, ERC-8004 also introduces new security risks when registry information does not match actual agent behavior. Registered agents may be unavailable, misleading, or inconsistent with their advertised capabilities, thereby undermining trustworthy agent discovery and delegation. To better understand these risks, we characterize the lifecycle of ERC-8004 agents, spanning identity, descriptor, declaration, endpoint, and evolution. Using this model, we identify five classes of abuse and examine how ERC-8004 agents behave in real-world interactions. We implement AgentVet, an automated auditing tool that identifies abuse by analyzing agent registrations, metadata, endpoints, and historical changes. It also interacts with deployed agents to detect service failures. AgentVet achieves an overall precision of 97.95%. We apply AgentVet to 143,013 ERC-8004 agents on Ethereum, BNB Smart Chain, and Base. We find that 135,580 agents (94.80%) cannot provide any meaningful service, indicating that most registered agents are not usable in practice. Many of the remaining agents further exhibit forms of abuse such as metadata poisoning or shadow endpoints. Overall, 141,247 agents (98.77%) exhibit at least one form of abuse. We further evaluate agents that advertise A2A or MCP services. The judge marked only 5.51% of the 1,616 interaction traces as passing all four layers. These findings reveal a large gap between agent registration and real-world service availability in the ERC-8004 ecosystem.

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

### SafeRobo: Real-World Data for Training Generalist Robots in Safe Manipulation
- arXiv 2612.35137v1 · v1 2026-12-21 16:27 UTC · cs.RO, cs.AI
- Authors: Pengteng Li, Ruxue Wen, Xijie Wang, Xiqin Zhou et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.35137
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Embodied foundation models are advancing rapidly, yet learning safe physical behavior remains constrained by the scarcity of large-scale real-world robot data that connect risk handling with task execution. We introduce SafeRobo, the first real-world safety dataset for robot manipulation. To establish a consistent basis for SafeRobo, we develop a manipulation safety framework that specifies the physical risks to address and the expected robot responses. SafeRobo comprises 500 hours of real-world manipulation data, organized into 38,148 complete trajectories across four robot platforms, covering bare-hand interference, hand-held-object interference, and non-target obstacle avoidance. These trajectories connect motion adjustment, stopping, and task resumption after clearance, preserving safety responses within complete, general manipulation. We then study how embodied foundation models learn from this safety experience through continued pretraining (CPT) followed by task-specific post-training. Real-robot experiments show improvements in safety responses and autonomous recovery alongside broad gains in task performance. We further examine how this safety experience generalizes to unfamiliar interference, downstream tasks, and different robot embodiments. SafeRobo CPT also supports safety adaptation with limited downstream safety data. Increasing training scale improves safety-constrained success and generalization, while studies of data diversity show further gains in scene generalization and cross-robot transfer. These findings guide the use and expansion of real-world safety data, providing a data foundation for training general-purpose robots that combine safe behavior with broad manipulation competence.

### A Cross-Embodiment Agent for Humanoid Loco-Manipulation
- arXiv 2612.35138v1 · v1 2026-12-21 16:28 UTC · cs.RO, cs.AI
- Authors: Jun Xue, Wei Zhang
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.35138
- arXiv comment: Technical report, v1. 12 pages, 5 figures, 7 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots. Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback. Across 10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action policy. We used benchmark task predicates under local budgets and termination rules that differ from published protocols. Programs accounted for 96.0% of tool calls. In 5,315 action receipts, we found evidence contradicting at least one expected effect in 30 successful episodes. Conversely, 52 unsuccessful episodes included a verified effect. In a separate LocoMan study without programs or task skills, the model passed 3 of 6 trials with a balance controller. We compare successful transport with failed grasps to examine when contact timing, visual feedback and whole-body support matter.

### Testing the Test Oracles of Enterprise Agents: An Execution-Grounded Audit of EnterpriseOps-Gym
- arXiv 2612.35219v1 · v1 2026-12-21 16:59 UTC · cs.AI, cs.SE
- Authors: Jhih-ci Chao, Win Moe, Aung San Khaing
- Topics: Clicks & measurement · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.35219
- arXiv comment: Accepted to the International Workshop on Infrastructure for Trustworthy Software Agents (AGENTVERIFY) at ICSE 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Do the SQL checks in EnterpriseOps-Gym capture what enterprise users ask agents to do, and how do errors in those checks affect reported scores? We investigate all 649 public tasks through mechanical screening, human execution and review of recorded traces. We find contradictory assertions, checks that accept duplicate records and expected values that the available tools cannot produce. For each of 475 retained tasks, a worker reached a passing state on the unmodified task. Each worker could inspect assertion names and pass/fail feedback and make up to four submissions per task. A pass establishes that the checks are satisfiable under this protocol. How often these checks accept incomplete or incorrect solutions remains unknown. Using 6,490 saved attempts from ten model configurations, we recompute scores on the retained tasks and separately examine how changing the checks affects individual verdicts. Restricting the task set raises every configuration's pass rate by 1.4-12.0 percentage points. The full and retained rankings agree in the observed data and in 58% of paired task-bootstrap samples. On 19 tasks where the evaluator compares numeric strings with integers, numeric comparison reclassifies 36 of 190 failures as SQL passes. Changes to task instructions or tools require fresh executions.

### Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration
- arXiv 2612.35284v1 · v1 2026-12-21 17:25 UTC · cs.RO, cs.AI
- Authors: Jing Liu, Toshiaki Koike-Akino, Ye Wang, Alexander Schperberg et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.35284
- arXiv comment: Preliminary Version
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results, and with a persistent memory they can learn from experience without weight updates. We applied such agents to a humanoid task: rotating a face-down tabletop on a bench while keeping it flat and supported. In our run, AMP with generated fixed skills turned the tabletop 21$^\circ$ of the required 90$^\circ$, and AMP with adaptive skills learned from nine trials of experience reached 57$^\circ$ in its tenth trial, with 96.3% of the tabletop on the bench. We ask whether a single human teleoperation demonstration can help an agent master the needed skills effectively and efficiently, and go beyond imitating it. We propose Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration (AALS-1T): after the initial attempt with fixed skills fails, a skill-learning agent finds the missing skills, looks for them in one demonstration, micro-practices each skill separately in simulation from states it chooses, and then refines the composed skill, as tools/skills for the agentic manipulation policy, through curriculum learning on the whole task: e.g., first efficacy & efficiency, then safety, then robustness to the initial state. In the tabletop rotation experiment, AALS-1T consistently outperformed the baselines in rotation accuracy, reaching the target orientation from all seven tested starting orientations with the entire tabletop on the bench at the end of each run. The learned skills also generalize to unpracticed reverse-direction rotation target.

### linkageaudit: Sampling-based audits of linked data for statistical analysis in R
- arXiv 2612.35426v1 · v1 2026-12-21 18:31 UTC · cs.HC, cs.MS, stat.CO
- Authors: Murat Sariyar
- Topics: Clicks & measurement · score 6 · found via cs.HC
- Link: https://arxiv.org/abs/2612.35426
- arXiv comment: 13 pages, 3 figures
- Full text: data/fulltext/2612.35426.txt

> Linkage rules can match most records accurately and still reverse a statistical conclusion if the records they miss are systematically different. The R package linkageaudit draws a probability sample from the source roster, including records without proposed links. Independent verification yields an interval for the statistic of the fully verified cohort. The same interval shows which linked estimates agree with it within a stated margin. In 1,613 British procurement awards, a strict rule had 99% precision among proposed links, yet the linked group difference was -0.354 percentage points compared with +0.915 after verification. At 1,400 targeted checks, 94 of 100 replays established a positive difference with complete reviews. When an average of 47 outcomes per draw were withheld, 68 replays still supported accuracy within five points for the inclusive rule and all left the direction open. Reusing outcomes for two analyses saved a median of 185 distinct checks compared with separate samples of 1,400 per analysis. A congressional forecast study and simulations show when review can support a provisional decision or establish that it should change.

### DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation
- arXiv 2612.35449v1 · v1 2026-12-21 18:44 UTC · cs.RO, cs.AI
- Authors: Sharpa, :, Shuai Chen, Yiming Chen et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.35449
- arXiv comment: 54 pages, 34 figures, 8 tables. Project page: https://dexwla.github.io
- Full text: data/fulltext/2612.35449.txt

> Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation. We advocate for a two-level architecture for agentic dexterous manipulation, with a general-purpose VLM for semantic reasoning and an embodied foundation model for reactive physical control, and instantiate the latter as a Dexterous World-Language-Action (DexWLA) model. We design DexWLA around three core capabilities: (i) multi-granularity instruction following with diverse linguistic and visual prompts, (ii) heterogeneous data integration, from egocentric videos to teleoperated tactile recordings, and (iii) omni-world modeling with privileged information about physical dynamics across modalities. We also develop an agentic harness to connect DexWLA with the VLM through multimodal prompts and a critic, for real-time human-robot interaction and closed-loop recovery. As we scale egocentric video pre-training to 32k hours, DexWLA shows a more favorable scaling law on dexterous hand tasks than on parallel-jaw gripper tasks, with success rate gains 2.4x as large under matched downstream supervision. In simulation, DexWLA achieves state-of-the-art results on MoMaInf Kitchen10 with the 22-DoF Sharpa W01 hand, as well as Bench2Dex, DexJoCo, and RoboCasa-GR1. On the real-world Sharpa North platform, DexWLA runs at 25 Hz, achieves 65% zero-shot success rate on 10 diverse tasks, and outperforms the strongest baselines by up to 35% on 6 contact-rich tasks after fine-tuning. Our agentic system reacts to user interruptions in 146.6 ms on average. In a puzzle game with external disturbances, it completes 92.1% of puzzles, whereas a Code as Policy baseline completes only 55.6%.

### UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders
- arXiv 2612.34300v1 · v1 2026-12-21 08:40 UTC · cs.IR
- Authors: Mingming Ha, Jianxi Feng, Linxun Chen, Lei Liang et al.
- Topics: Ads · score 4 · found via HF daily papers, cs.IR
- Link: https://arxiv.org/abs/2612.34300
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Ranking models in recommender systems have long been developed along two major directions: feature interaction and sequence modeling. However, they have largely developed independently. This separation makes their joint optimization difficult. The feature interaction module cannot directly perceive the sequence modeling process. Meanwhile, the preceding sequence modeling module may not align with the subsequent feature interactions, which hinders the co-scaling of sequential behaviors and non-sequential features. In this work, using the advantages of UniMixer's unified theoretical framework, we propose UniMixer-V2, which includes a normalized UniMixer (nUniMixer) framework to relax the constraints on the global and local mixing matrices, an nUniMixer-Seq architecture to achieve the co-scaling of feature interaction and sequence modeling within a single module, and a UI-nUniMixer-Seq architecture to share the user-side computation. UniMixer-V2 achieves substantial improvements in both scaling efficiency and performance, where a Dual-Axis Heterogeneous Mixer (DAHM) module is developed to achieve global element-wise feature mixing. Compared with nUniMixer-Seq, UI-nUniMixer-Seq achieves 4-5x higher queries per second (QPS) per machine during online inference serving. Extensive offline and online experiments across diverse tasks and application scenarios demonstrate the superior scalability of UniMixer-V2. In the advertising delivery scenario on Kuaishou, nUniMixer achieves cumulative active days +4.775% without requiring additional GPUs for inference, and in the push notification scenario, nUniMixer-Seq achieves daily active users (DAU) +0.063% with inference resource consumption increasing by only 9%, respectively.

### Real-Time Adaptive Tour Recommendation with Agentic AI
- arXiv 2612.34647v1 · v1 2026-12-21 12:22 UTC · cs.AI, cs.HC, cs.IR
- Authors: Kwan Hui Lim, Aldy Gunawan, Carmen Kar Hang Lee
- Topics: Brand/product recommendation · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.34647
- arXiv comment: Published in the Proceedings of the 35th ACM International Conference on Information and Knowledge Management (CIKM'26), Demonstration Track
- Journal ref: Proceedings of the 35th ACM International Conference on Information and Knowledge Management (CIKM'26), Demonstration Track, pp. 9154-9158, 2026
- Full text: data/fulltext/2612.34647.txt

> Tour-recommendation systems, including the recent wave of LLM-based travel planners, typically stop at plan generation: given a user request, they produce a single itinerary and stop. Once the trip starts, however, tourists are left to handle disruptions such as rain, growing queues, transit breakdowns, or user fatigue. We present AdaptTour, an agentic system that continues replanning after departure; its contribution is the overall control architecture. Mid-trip signals (weather, queue length, transit disruption, user fatigue, and free-text feedback) are fused into a single context snapshot, typed triggers pass through a debounced registry, and a replanner locks the executed prefix and re-optimises the tail, re-enforcing every constraint at each pass: money budget, accessibility, per-member vetoes and boosts, and carbon preference. The LLM is used only to score candidates, with a deterministic fallback for omitted candidates, and to generate the rationale presented to the traveller; selection, sequencing, routing, and constraint checking remain deterministic. Weather is live, while crowd, transit, and fatigue are simulated for the demonstration and explicitly labelled as such in the interface. The system provides a curated five-city catalogue of POIs (Singapore, Melbourne, London, New York, Paris), per-city fare tables, five travel modes, and OSRM-routed map polylines cached on disk for offline-capable visualisation. Source code, tests, and JSONL scenario traces are publicly available to support reproduction.

### From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation
- arXiv 2612.35210v1 · v1 2026-12-21 16:57 UTC · cs.IR
- Authors: Kaifeng Guo, Yu Rong, Yukang Liang, Jingtong Gao et al.
- Topics: Ads · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.35210
- arXiv comment: Accepted at KDD 2027. 12 pages, 4 figures. Code is available at https://doi.org/10.5281/zenodo.25488510
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Optimizing long-term user engagement poses a fundamental credit assignment problem in generative recommendation. Generative recommenders make decisions one token at a time, yet the effects of these decisions unfold over an entire session. Assigning the same credit to every token can therefore reinforce poor decisions on a successful page and penalize useful decisions on a page that performs poorly overall. To this end, we propose Session-to-Token Policy Optimization (S2T-PO), a post-training framework that connects session-level feedback to individual token decisions. Specifically, S2T-PO traces how each token in an item's semantic identifier (SID) contributes to the estimated long-term value of a page. This pathwise credit assignment allows the model to reinforce useful decisions even on less preferred pages while preserving the overall advantage of each page. Compared with the strongest baseline in each setting, S2T-PO improves Total Reward by 2.38%-3.94% on three KuaiSim benchmarks and Exit Page by 1.69%-3.46% on two Agent4Rec benchmarks. In a seven-day A/B test at Kuaishou, Advertiser Value rose by 2.56% for ads in mini-games and 9.36% for ads in the novel reader. Since September 2026, S2T-PO has been fully deployed across multiple advertising scenarios at Kuaishou, serving over 300 million ad retrieval requests per day on advertising inventory with daily ad spend exceeding RMB 10 million.

### Online Retriever Selection from Large Pools under Partial Feedback
- arXiv 2612.35104v1 · v1 2026-12-21 16:08 UTC · cs.IR
- Authors: Makbule Gulcin Ozsoy
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.35104
- Full text: data/fulltext/2612.35104.txt

> Retrieval-augmented generation depends on the choice of the retriever, and different retrievers work best for different questions. We study online retriever selection from a large pool, where the method runs one retriever for each question and learns only from the feedback of that retriever. This reduces the retrieval work needed during learning because it does not require outcomes for all candidate retrievers on each training question, but it also makes the feedback sparse. With 360 candidates, each retriever receives only a limited number of direct observations. Our bandit method shares observations across similar questions and, optionally, across similar retrievers. We evaluate our method on 2WikiMultiHopQA, MuSiQue and TriviaQA. Across these datasets, the method reaches higher retrieval recall than the main one-retriever comparison baseline. For answer quality, the gains in exact match and F1 are statistically significant on one dataset, while the results remain comparable on the other two. These findings suggest that selected-retriever feedback can support effective online retriever selection from large pools, although higher recall does not always lead to better answers. Additional experiments show that the learned estimates can also reduce the deployment candidate pool. Retaining 20 of the 360 retrievers after training preserves almost all recall.

## Other new cs.IR papers, title only (6)
- BEACON: A Scalable System for Investigating Generative AI Abuse — https://arxiv.org/abs/2612.34309
- MemVista: Domain-Adaptive User Memory Evolution for LLM Recommendation Agents — https://arxiv.org/abs/2612.34311
- DG-HCA: Dual-Granularity Hierarchical Credit Assignment for Generative Recommendation — https://arxiv.org/abs/2612.34367
- OUKD: A Reproducible Framework and Web Corpus for Higher Education — https://arxiv.org/abs/2612.34597
- Rashomon Recall: What Makes a Memory System Win, Architecture or Benchmark? — https://arxiv.org/abs/2612.34986
- Exploiting Complementary Item Information for Generative Recommendation — https://arxiv.org/abs/2612.35385

## Already listed on an earlier day, still inside the look-back window (85)
- FlyAudit: Joint Auditing of E-commerce Images with a Decoy-Aware Data Flywheel — https://arxiv.org/abs/2612.30512 (score 14)
- ACTS: Controlling Evidence Acquisition Before Writing Questions for Search Agents — https://arxiv.org/abs/2612.30580 (score 14)
- Ichnia: From General to Medical Deep Research — https://arxiv.org/abs/2612.34550 (score 14)
- Causality-Guided Proactive Research Agents for Personalized Medication Recommendation — https://arxiv.org/abs/2612.32030 (score 11)
- Blame Laundering: Log Deletion Attacks on Multi-Agent Failure Attribution — https://arxiv.org/abs/2612.32947 (score 11)
- Multiplexer: Shaping Web Agents as Standing Information Needs Evolve — https://arxiv.org/abs/2612.33723 (score 11)
- Guiding ML Research Agents through Effect Prediction and Observation — https://arxiv.org/abs/2612.30312 (score 10)
- Branch where it Matters: Adaptive Beam Search for Efficient Agentic Search — https://arxiv.org/abs/2612.30423 (score 10)
- Watch this Space: Benchmarking Security Tools for AI Model Integration — https://arxiv.org/abs/2612.31881 (score 10)
- More Evidence to Build Than to Answer: The Sufficiency-Necessity Gap in Task Synthesis for Multimodal Search Agent Post-Training — https://arxiv.org/abs/2612.34262 (score 10)
- Mind the Gap: Unraveling Cross-Modal Interference and Evidence Attribution in Omni Models — https://arxiv.org/abs/2612.19105 (score 9)
- Attribution Without Action: Why Gradient-Based Data Curation Fails for Cross-Protein Fitness Prediction — https://arxiv.org/abs/2612.30071 (score 8)
- How Informative Are Distribution-Based Decentralization Metrics? Certificates under Capping and Attribution Uncertainty — https://arxiv.org/abs/2612.30286 (score 8)
- Same Question, Different Fault: Testing Agent Failure Attribution on Matched Traces — https://arxiv.org/abs/2612.30344 (score 8)
- Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support — https://arxiv.org/abs/2612.30884 (score 8)
- SPA: A Structured Preference Attribution Framework for LLM-Based Explainable Recommendation — https://arxiv.org/abs/2612.30909 (score 8)
- Search-Budget Parity Auditing for AutoResearch in Recommender Systems — https://arxiv.org/abs/2612.31572 (score 8)
- DuplexCUA-Bench: Benchmarking Full-Duplex Voice Agents for Computer Use — https://arxiv.org/abs/2612.32416 (score 8)
- RACER2: Proving AI Kernels Equivalent Across Hardware Vendors — https://arxiv.org/abs/2612.32508 (score 8)
- Co-Founding with AI: A Longitudinal Study of LLM-Supported Entrepreneurial Decision Making During E-Commerce Launch — https://arxiv.org/abs/2612.33059 (score 8)
- LoRASweep: Selective Post-Revocation Backdoor Recovery for Federated LoRA under Secure Aggregation — https://arxiv.org/abs/2612.33203 (score 8)
- QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce — https://arxiv.org/abs/2612.33267 (score 8)
- DomainXiom: Auditable LLM Benchmarks for Closed Domains via Grounded Generation and Expert Interaction — https://arxiv.org/abs/2612.33357 (score 8)
- W3B: Recreating Legacy Enterprise Software to Benchmark Web Agents — https://arxiv.org/abs/2612.33378 (score 8)
- The NewsLabs Leaderboard: Evaluating Language Models on the Work of Journalists — https://arxiv.org/abs/2612.30496 (score 7)
- Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation — https://arxiv.org/abs/2612.19876 (score 6)
- SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation — https://arxiv.org/abs/2612.29342 (score 6)
- UniHand2Rob: Contact-Guided Cross-Morphology Latent Space for Unified Hand-to-Robot Dexterous Manipulation — https://arxiv.org/abs/2612.30212 (score 6)
- Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators — https://arxiv.org/abs/2612.30328 (score 6)
- Learning from Last-Mile Failures in Fine-Grained Robotic Manipulation — https://arxiv.org/abs/2612.30370 (score 6)
- Learning to Resist Poisoned Memories: An Empirical Analysis — https://arxiv.org/abs/2612.30670 (score 6)
- Trajectory-Aware Universal Adversarial Attack against Query-Based Multi-Object Tracking — https://arxiv.org/abs/2612.30853 (score 6)
- Recalibrating Prompt-Injection Guards from Unlabelled Traffic: False-Positive Guarantees under Shift and Poisoning — https://arxiv.org/abs/2612.31553 (score 6)
- Scaling Embodiments for Robot Manipulation — https://arxiv.org/abs/2612.31577 (score 6)
- Prompt Injection That Survives Recovery in LLM Agents — https://arxiv.org/abs/2612.31782 (score 6)
- Where Does Word Error Rate Improve? A Prompt-Level Audit of Mathematics Narration in Senegalese French — https://arxiv.org/abs/2612.32234 (score 6)
- Free-RUA: Training-Free Robotic Manipulation via Action-Conditioned 3D Grounding — https://arxiv.org/abs/2612.32974 (score 6)
- Towards Safer Large Vision Language Models via Agentic Unsafe Intent Clarification — https://arxiv.org/abs/2612.33002 (score 6)
- Multi-Hop Semantic Association-based Adversarial Attack and Defense Method for Natural Language Processing Systems — https://arxiv.org/abs/2612.33164 (score 6)
- Annotation overlap and publication-level dependence in rare-disease gene-prioritisation benchmarks: an evaluation framework applied to a retrieval-augmented language-model system — https://arxiv.org/abs/2612.33757 (score 6)
- CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation — https://arxiv.org/abs/2612.34071 (score 6)
- Ask Once, Answer Many: Rethinking Shared Memory for Multi-User Agents Across Organizational Silos — https://arxiv.org/abs/2612.29983 (score 5)
- CharterQA: Answering Everyday Citizen Questions from Source-Linked Government Service Records — https://arxiv.org/abs/2612.32664 (score 5)
- ViMELD: Vietnamese Multi-view Enhanced Legal Decoupling Framework for Legal Document Retrieval — https://arxiv.org/abs/2612.32971 (score 5)
- Same Explanations, Opposite Effects: How Data Construction Shapes WebPRM Judgment — https://arxiv.org/abs/2612.31173 (score 4)
- Scaling Sequential Recommendation to Large Catalogs via Importance-Resampled Negatives — https://arxiv.org/abs/2612.31943 (score 4)
- Can MLLMs Read What Humans Can? Benchmarking Human-Aligned Chinese Text Recovery in AI-Generated Visual Content — https://arxiv.org/abs/2612.32301 (score 4)
- Beat It, Then Like It: What Online Ratings Tell Users Who Might Fail — https://arxiv.org/abs/2612.33965 (score 4)
- Retrieval-Augmented Modular Prompt Tuning for Low-Resource Data-to-Text Generation — https://arxiv.org/abs/2612.30538 (score 2)
- PocketGraph: Just-in-Time Knowledge Graphs for Efficient RAG — https://arxiv.org/abs/2612.31845 (score 2)
- ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation — https://arxiv.org/abs/2612.32148 (score 2)
- Large-scale Unified Integration and Structural Archive of Solid-State Electrolyte Databases Enabled by Retrieval-Augmented Generation (RAG) — https://arxiv.org/abs/2612.33421 (score 2)
- ThreadAtlas: A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented Generation — https://arxiv.org/abs/2612.33760 (score 2)
- Do RAG pipelines benefit from query-biased snippets? — https://arxiv.org/abs/2612.33889 (score 2)
- HyperGNN-RAG: Learning Hypergraph Retrieval via Higher-Order Message Passing — https://arxiv.org/abs/2612.34002 (score 2)
- A Hippocampus-Inspired Node Index for Biomedical RAG: What Helped and What Did Not on a Small, Lexically Strong Benchmark — https://arxiv.org/abs/2612.34231 (score 2)
- KNIT: Recovering the Passage That Top-k Truncation Cuts — https://arxiv.org/abs/2612.30020 (score 1)
- NusaStack: An Open Zero-PyTorch Sovereign Indonesian AI Suite and NusaBench 1.0 Zero-Leakage Benchmarks — https://arxiv.org/abs/2612.31735 (score 1)
