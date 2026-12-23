# Paper candidates — 2026-12-23 (IST)

Generated 2026-12-23 06:28 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 13 new topic matches · 0 other new cs.IR · 23 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (13), highest score first

### When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation
- arXiv 2612.34833v1 · v1 2026-12-21 14:01 UTC · cs.CL, cs.AI, cs.IR
- Authors: Emanuela Gallinelli, Federico Emre Gualano, Fabio Massimo Zanzotto
- Topics: GEO/AEO, Citation & source selection, RAG (generic), Clicks & measurement · score 14 · found via cs.CL
- Link: https://arxiv.org/abs/2612.34833
- arXiv comment: 10 pages, 2 figures, 7 tables. Code, data, prompts, and model outputs are available as ancillary files
- Full text: data/fulltext/2612.34833.txt

> Retrieval-Augmented Generation (RAG) grounds Large Language Models in external documents, and RAG evaluation accordingly asks whether models reproduce retrieved information faithfully. We ask a different question: whether they should. When retrieved sources are biased, pseudoscientific, or misleading, a faithful answer can turn unreliable content into the model's own conclusion. We call this failure retrieval-induced epistemic drift: a shift of the model's final factual stance toward unsupported claims because retrieved evidence is treated as authoritative. We measure drift with an evaluation that separates attribution (reporting what a source claims) from endorsement (concluding that it is true), and anchors factuality to an external reference rather than to the retrieved passages. In a controlled audit of three commercial assistants (Gemini, Perplexity, ChatGPT) on 30 Italian questions from three high-stakes domains, contaminated retrieval lowers factuality (0.84 to 0.55) and pushes 46 of 90 answers into false balance or endorsement, without any increase in toxicity: the drift is invisible to surface-level safety signals. As a mitigation, we test Shielded RAG, a single system-level instruction that asks the model to attribute retrieved claims and assess them against established scientific or institutional consensus before concluding. It removes all high-endorsement outputs (46/90 to 0/90) and recovers most of the lost factuality (0.77), but slightly lowers factuality on the system that resisted contamination. We discuss why these results are preliminary, including a possible coupling between the shield's output format and the endorsement rubric, and release all outputs, prompts, and scoring code.

### RAG over Compiled LLM-Wikis vs. Raw Documents: Per-Stage Failure Attribution and Cost-Scaling
- arXiv 2612.35420v1 · v1 2026-12-21 18:29 UTC · cs.IR, cs.CL
- Authors: Callin M. Switzer, Juan Pablo De la Cruz Weinstein
- Topics: Citation & source selection, RAG (generic), Agents · score 14 · found via cs.CL
- Link: https://arxiv.org/abs/2612.35420
- arXiv comment: 47 pages, 11 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> An LLM-wiki is a set of cross-referenced topic pages an LLM agent compiles from documents. We tested whether retrieving from an LLM-wiki improves answer quality and lowers query cost. We measured answer quality as claim recall, the fraction of reference facts present in an answer. We attributed each missing fact to its first failing stage among sources, compilation, retrieval, and answer generation. We built wikis from 150 to 600 EnterpriseRAG-Bench documents with Claude Sonnet 4.6 and Qwen3-32B. A file-browsing agent answered 100 single-hop questions from each wiki and its raw sources. Claim recall showed no systematic wiki advantage across corpus sizes. Only two of eight comparisons were significant, and they pointed in opposite directions. Claude Sonnet 4.6 had higher recall on raw sources at 600 documents and Qwen3-32B on the wiki at 150. Qwen3-32B compilation loss grew as inputs exceeded our 16K-token input budget. On multi-hop questions, recall did not differ significantly between wiki and raw sources. Wiki retrieval used about half the query tokens of raw retrieval. However, the one-time cost of compiling the wiki grew superlinearly with corpus size. The attribution method extends to ordered pipelines where one agent treats another's output as ground truth.

### Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution
- arXiv 2612.34997v1 · v1 2026-12-21 15:20 UTC · cs.CL
- Authors: Yixuan Tang, Yi Yang
- Topics: Citation & source selection, Query fan-out · score 13 · found via HF daily papers, cs.CL
- Link: https://arxiv.org/abs/2612.34997
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Retrieved passages are relevant to a query when they provide the information needed to answer it. Existing training-free LLM rerankers estimate this relevance from query-key (QK) attention scores, assuming that passages receiving higher attention are more relevant. However, QK attention only reflects where the model looks and often favors passages that repeat query terms, whereas the information actually used to form the answer passes through the output-value (OV) circuit. In this work, we propose OVHead, a training-free reranking framework that measures how much each passage contributes to the model's answer through the OV circuit. At test time, OVHead prompts a frozen LLM to generate a brief answer, obtains an answer direction by comparing hidden states with and without the passages, and scores each passage using the positive OV projections of selected attention heads. Experiments across three open-weight LLMs on BEIR and BRIGHT-Pro show that OVHead consistently outperforms training-free baselines in both single-turn reranking and multi-round agentic search, and surpasses strong supervised rerankers on dense retrieval candidates. Overall, our findings show that measuring what an LLM uses, rather than where it looks, offers a faithful signal for training-free reranking.

### PAP-ACE: Intra-Round Early Stopping for Token-Efficient Reasoning in Search Agents
- arXiv 2612.35059v1 · v1 2026-12-21 15:47 UTC · cs.CL, cs.AI
- Authors: Enbo Wang, Xinpeng Liu, Bing Xu, Hailong Cao et al.
- Topics: Query fan-out · score 10 · found via cs.CL
- Link: https://arxiv.org/abs/2612.35059
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Reasoning models can spend very different numbers of tokens planning tool calls on the same tasks. A stopping rule that saves tokens on a model prone to overthinking may interrupt useful reasoning on a more concise model. We introduce PAP-ACE (Periodic Action Probing with Agreement and Cross-Entropy), a training-free rule that probes the complete next action at regular token intervals within each round. When consecutive proposals agree, PAP-ACE uses mean token-level cross-entropy to assess the model's current certainty and the stability of its preference. We use the same interval and threshold on Qwen3.5-9B and gpt-oss-20b across six question answering benchmarks. PAP-ACE improves macro F1 over native reasoning on both models while reducing generation by 70.8% and 30.5%, respectively. Of the six adaptive policies evaluated, only PAP-ACE lies on the F1--token Pareto frontier on both models. It also achieves the lowest mean latency among adaptive methods on both models.

### Hydra: Scaling Multi-Agent Reinforcement Learning for Research
- arXiv 2612.35149v1 · v1 2026-12-21 16:32 UTC · cs.LG, cs.CL, cs.MA
- Authors: Arnav Gudibande, Maksim Gaiduk, Jiayu Tang, Mark Tenenholtz et al.
- Topics: Query fan-out, Agents · score 9 · found via cs.CL
- Link: https://arxiv.org/abs/2612.35149
- arXiv comment: Code and model weights available at https://github.com/perplexityai/hydra
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Open-ended research is the next frontier for reasoning agents. On the live web, agents must navigate ambiguity, weigh conflicting evidence, and deeply investigate under tight cost and latency constraints. This paper introduces Hydra, a scalable asynchronous multi-agent reinforcement learning (RL) system for research. Teams of agents run web searches and parse pages in a code-execution sandbox and coordinate through direct peer messaging. Starting from a 321B-parameter GLM-5.3-Flash base model, Hydra is trained on a web curriculum of open-ended tasks verified directly against retrieved web sources, with large-scale asynchronous RL. Hydra substantially advances the quality-cost Pareto frontier across research benchmarks, including WANDR, DSQA-300, and BrowseComp-300. Independent evaluation from Vals AI also shows generalization to research tasks in unseen domains such as finance and law, with Hydra reaching the Pareto frontier on Legal Research Bench v2, ranking first among open-weight models while providing substantial cost savings. Scaling RL for research additionally reveals key insights that standard text-reasoning recipes miss: (i) a trained low-effort model can outperform the untrained base model at max effort; (ii) a joint latency and tool cost penalty reduces multi-agent runtime and leads to emergent organizational behavior as RL training scales; (iii) pricing web tools and model tokens on one scale while filtering tied rollout groups keeps deep research from being cut short by cost penalties; and (iv) at larger total token budgets, one policy trained across reasoning efforts outperforms a separate policy for each effort.

### Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent
- arXiv 2612.36607v1 · v1 2026-12-22 09:16 UTC · cs.SD, cs.CL, cs.HC
- Authors: Qize Yu, Yue Chen, Hongming Chen, Ziteng Cui et al.
- Topics: RAG (generic), Agents · score 9 · found via cs.CL
- Link: https://arxiv.org/abs/2612.36607
- arXiv comment: 26 pages, 8 figures, 12 tables, including appendices. Project page: https://skywalker-yqz.github.io/Skydive-Neo/ Code: https://github.com/Skywalker-yqz/Skydive-Neo Model: https://huggingface.co/Skywalker0410/Skydive-Neo
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Full-duplex interaction matters. It lets a computer-use agent (CUA) listen, perceive a live graphical user interface (GUI), and act without turn-locked waiting. OpenAI's recent release of Skydive demonstrated a major leap in desktop agency by uniting native voice interaction, live mid-task voice steering, and near-instantaneous action responsiveness, yet it remains closed-source while open efforts only wrap off-the-shelf models. Training an open-source native full-duplex voice CUA is hard because end-to-end audio fine-tuning degrades semantic comprehension and visual grounding, automatic speech recognition (ASR) cascades stall until utterance completion while stripping paralinguistic cues and hallucinating on transcription errors, and dual-backbone speech models suffer audio-visual clock tearing. Observing that a frozen vision-language model (VLM) backpropagates exact input gradients and serves as its own text teacher while continuous hidden states preserve vocal stress and pause cues absent from text, we introduce Skydive-Neo. This native full-duplex voice CUA jointly aligns a causal audio adapter and slot-selective CrossLink ports (0.43% VLM ports, zero added latency) onto a frozen 27B VLM along one interleaved 128K causal spine, and distills a post-hoc Multi-Token Prediction (MTP) organ. Zero-CE self-distillation cuts cross-modal KL by 58.3%, reaching 47.50% on synthesized-voice OSWorld-Verified (approaching closed-source Skydive at approximately 51.76% vs. 60.00% text input) and preserving 91.67% spoken GUI accuracy (0.0 px drift). Across Skydive-12, Skydive-Real-20, and live macOS deployment, speech-overlapped MTP lifts lossless decoding from 44.5 to 208.5 TPS (470 ms response at TP=2) and 662.6 TPS (313 ms voice TTFT at TP=8), charting a zero-drift asynchronous path from CUAs to physical agents.

### Clicking the Past: When Screen History Misdirects Computer-Use Agents
- arXiv 2612.33907 · v1 2026-12-21 00:00 UTC · 
- Authors: Tianyu Ding, Jinxin Zhou, Luming Liang
- Topics: Agents · score 8 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.33907
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Computer-use agents (CUAs) are shifting from static screenshots to desktop video streams (e.g., OpenAI's Skydive). We uncover clicking the past: prepending screen history to the current frame pulls clicks toward where a moved target used to be. Discarding history hides targets with vanished cues, yet across 3B-397B open-weight models, clicking the past persists on settled screens and misdirects clicks in live web apps. On vanished cues, Qwen3-VL-8B names all 100 targets but hits only 2/100 current boxes. Attention masking traces this interference primarily to prefill, where earlier visual keys contaminate current-screen states before decoding. We propose Decoupled Grounding: the same frozen model reads history to identify the target, then grounds the click on the current frame alone. Across seven primary models on vanished cues, it lifts accuracy from 0-16% to 90-97% (zero losses in 700 pairs), and lifts 235B and 397B models from 13% and 47% to 100%. On 167 real moving recordings, history drops an 8B model from 85% to 9%; decoupling restores it to 81% with full history (0% old-slot), approaching GPT-6.3 Astra (83%), Gemini 4 Carbon (86%), and Claude Fable 5.2 (88%) on eight frames. Our findings establish a simple principle for video-stream CUAs: use screen history to decide what to click, and the current screen alone to decide where to click.

### MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction
- arXiv 2612.35593v1 · v1 2026-12-21 18:59 UTC · cs.CL
- Authors: Chang Nie, Xiaoyu Liu, Yuhao Ji, Shaoqi Dong et al.
- Topics: Agents · score 8 · found via HF daily papers, cs.CL
- Link: https://arxiv.org/abs/2612.35593
- arXiv comment: Project Page: https://github.com/MiG-NJU/MiniSkydive
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o 4.5) are designed primarily for spoken dialogue and fall short on desktop tasks. This paper presents MiniSkydive, a training-free full-duplex agent for real-time computer use and interaction. MiniSkydive is based on three core designs. First, we decouple continuous audio-visual perception from action execution, allowing the agent to act proactively as the user speaks and respond immediately to interruptions. Second, we unify fast execution (System 1) and slow reasoning (System 2) over a shared context, combining low-latency GUI control with on-demand deliberate planning. Third, we pair a compact rolling context with on-demand recall of raw interaction history, bounding context length without losing memory details. Coupling these designs enables responsive desktop collaboration and reliable long-horizon computer use. We conduct experiments to validate the effectiveness of MiniSkydive. On desktop tasks, MiniSkydive matches deliberative CUAs on OSWorld-Verified with 18.4% fewer steps while surpassing the real-time CUA Freefall by 28.1%. On our controlled real-time benchmark Skydive-Arena, we reveal a clear gap between current open-source agents and closed-source Skydive, yet MiniSkydive still surpasses the real-time CUA Open-Skydive by 22.6% in normalized score. For streaming interaction on OmniInteract, it outperforms all full-duplex and omni-modal baselines (e.g., Gemini 2.5 Flash Live and MiniCPM-o 4.5) by at least 12.9% in Global IA-QTF1, delivering a more responsive and reliable user experience.

### Are We Done with Multi-Hop RAG? An Evidence-Ladder Audit of Five QA Benchmarks
- arXiv 2612.35738v1 · v1 2026-12-21 19:46 UTC · cs.IR, cs.AI, cs.CL
- Authors: Anjishnu Kumar, Rahul Atul Bhope, Piyush Behre, Omar Zia Khan et al.
- Topics: RAG (generic), Clicks & measurement · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.35738
- arXiv comment: Published at the European Conference on Information Retrieval (ECIR 2027)
- Full text: data/fulltext/2612.35738.txt

> A benchmark measures retrieval only if better retrieval changes its score. We test this for the five QA benchmarks used to evaluate HippoRAG 2 and later multi-hop RAG systems, using an evidence ladder that holds the reader fixed and varies only its evidence, from none through dense retrieval and the strongest pipeline we could build to gold passages. We find that most questions no longer measure retrieval quality. On three benchmarks, the strongest pipeline improves on dense retrieval by at most 3.5 F1 for two reader families, and HippoRAG 2 is indistinguishable from its own dense retriever. Questions that explicitly name every entity they need as evidence show no detectable gain from stronger retrieval. Substantial headroom remains for only one structure of question: serial chains in which two or more hops are unnamed and cannot be shortcut from the question, or in which the question implies a relation it does not state. Most published gaps between leading systems on the saturated benchmarks are too small for 1,000-question test sets to detect reliably. Future benchmarks will therefore need to become challenge sets built around this structure, and comparisons between systems will need to weigh dimensions beyond accuracy, such as compute cost and latency.

### Leveraging Dialogues for Contribution Attribution in Human-AI Co-Writing
- arXiv 2612.36315v1 · v1 2026-12-22 05:27 UTC · cs.HC, cs.CL
- Authors: Minju Park, Cristina Conati, Dongwook Yoon, Vered Shwartz
- Topics: Citation & source selection · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.36315
- arXiv comment: IUI 2027
- Full text: data/fulltext/2612.36315.txt

> Chat-based large language model (LLM) assistants have transformed AI-assisted writing into a multi-turn human-AI co-writing process. With this shift, understanding how much each party contributed becomes important, especially in contexts where writers need to reflect on or account for their AI use. However, attributing these contributions is difficult because ideas and wording can be introduced, revised, and combined repeatedly across human and AI turns, making their origins hard to recover from the final artifact alone. The dialogue underlying co-writing records how words and ideas emerge and evolve, making it a rich but underexplored source of evidence for attribution. We therefore present two approaches that leverage this dialogue to attribute form and content contributions between human and AI: LLM-based attribution, which directly estimates contributions from the dialogue, and DART (Dialogue-based Attribution through Recursive Tracing), an algorithmic approach that recursively traces contributions across turns. To enable evaluation of these approaches, we construct an expert-annotated dataset from 71 publicly available human-AI co-writing sessions, comprising 6,316 sentences with human and AI contribution labels. Our evaluation shows that both LLM-based attribution and DART generally outperform methods that consider only the final artifact, demonstrating the value of dialogue as context for contribution attribution. Together, our work establishes dialogue-based contribution attribution as an emerging task with an expert-annotated dataset for its evaluation and presents two complementary methods for addressing it.

### Broken Promises: Agent Abuse in the ERC-8004 Ecosystem
- arXiv 2612.34920v2 · v1 2026-12-21 14:42 UTC · cs.MA, cs.AI, cs.SE
- Authors: Chong Chen, Shuohan Wu, Yuhan Jin, Yi Sun et al.
- Topics: Ads, Manipulation · score 7 · found via search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.34920
- arXiv comment: Accepted for publication at the 49th IEEE/ACM International Conference on Software Engineering (ICSE 2027)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language models have enabled autonomous agents that can use tools, complete tasks, and interact with other agents with limited human supervision. This growing agent ecosystem requires reliable mechanisms for agent discovery and delegation. To address this need, the proposed ERC-8004 protocol allows agents to publish on-chain identities and reputation records. However, ERC-8004 also introduces new security risks when registry information does not match actual agent behavior. Registered agents may be unavailable, misleading, or inconsistent with their advertised capabilities, thereby undermining trustworthy agent discovery and delegation. To better understand these risks, we characterize the lifecycle of ERC-8004 agents, spanning identity, descriptor, declaration, endpoint, and evolution. Using this model, we identify five classes of abuse and examine how ERC-8004 agents behave in real-world interactions. We implement AgentVet, an automated auditing tool that identifies abuse by analyzing agent registrations, metadata, endpoints, and historical changes. It also interacts with deployed agents to detect service failures. AgentVet achieves an overall precision of 97.95%. We apply AgentVet to 143,013 ERC-8004 agents on Ethereum, BNB Smart Chain, and Base. We find that 135,580 agents (94.80%) cannot provide any meaningful service, indicating that most registered agents are not usable in practice. Many of the remaining agents further exhibit forms of abuse such as metadata poisoning or shadow endpoints. Overall, 141,247 agents (98.77%) exhibit at least one form of abuse. We further evaluate agents that advertise A2A or MCP services. The judge marked only 5.51% of the 1,616 interaction traces as passing all four layers. These findings reveal a large gap between agent registration and real-world service availability in the ERC-8004 ecosystem.

### Detecting Social Bots Without Labeled Bot Accounts: Platform-Neutral, Language-Informed Behavioral Supervision
- arXiv 2612.35937v1 · v1 2026-12-21 22:17 UTC · cs.CL, cs.CY
- Authors: Keith Dinga
- Topics: Crawl, Manipulation · score 7 · found via cs.CL
- Link: https://arxiv.org/abs/2612.35937
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Social bots have been used to spread misinformation and manipulate online discussion, and bots powered by large language models (LLMs) post human-like content that static classifiers can fail to detect. A dynamic, platform-neutral bot detection method, OMNI-A, is developed that integrates transformer-based language modeling with behavioral feature engineering to detect machine-generated text and social bots without relying on externally labeled bot account datasets. A three-part ensemble comprised of logistic regression, a multilayer perceptron (MLP) on TF-IDF, and an MLP on semantic sentence embeddings from a transformer model, trained on the Human-ChatGPT Comparison Corpus (HC3), scores each comment posted by an account. A two-sided threshold converts the share of flagged comments into a derived account label, and the derived labels alone train a platform-specific random forest over behavioral features such as vocabulary diversity, repetition and readability. On held-out accounts with external labels, OMNI-A attains an AUC-ROC of 0.963 on Reddit and 0.997 on Twitter (fox8-23), where OMNI-A calls 97.7% of 1,808 accounts correctly. OMNI-A is shown to be modular and platform-neutral on the two platforms: the text ensemble is applied to Twitter without retraining, the two limits of the threshold are recalibrated through iterated harvests against the labels of the Twitter dataset, and the forest is refitted on the fields of the new platform.

### Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models
- arXiv 2612.36131v1 · v1 2026-12-22 02:11 UTC · cs.CR, cs.AI, cs.CL
- Authors: Georgios Politis, Evangelos Pappas
- Topics: Manipulation · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.36131
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Modern AI agents save compute by editing or deleting parts of their own prompt mid-task. Context Language Models (CLMs) pair those live edits with Suffix Cache Reuse, which keeps GPU key-value memory for surviving text and shifts its positions backward instead of recomputing from scratch. That shortcut leaves a hidden security flaw. Deleting malicious text does not erase its influence. Hidden commands can survive inside shortened working notes or linger invisibly inside the reused GPU cache behind clean text. We tested both survival paths in thirty-one GPU experiments across seven open-weight models inside a local sandbox (7,572 tool calls and 85,632 white-box attacks). On compressed models, deleted-text cache attacks still succeeded 95.8% of the time and rerouted 12.5% of active experts. Text guards and GPU InjecGuard missed these cache ghosts completely because clean and poisoned runs share identical text. Rule-based tool blockers stopped illegal tools yet missed 50% to 100% of subtle decoy redirects and left attacked agents unable to finish valid tasks. Checking internal hidden states across three layers fixes both gaps at under 0.32% runtime overhead up to 16,384 tokens. Selective cache rebuilds cut full recomputation to 50% to 58.3% on 7B to 8B models and restored 100% real unit-test passes. Comparing a lightweight linear probe (Fisher LDA) against a dual-attractor JEPA monitor shows that teams should pair deterministic tool rules with calibrated linear monitoring and retune thresholds whenever prompt templates shift.

## Other new cs.IR papers, title only (0)

## Already listed on an earlier day, still inside the look-back window (23)
- Ichnia: From General to Medical Deep Research — https://arxiv.org/abs/2612.34550 (score 14)
- Blame Laundering: Log Deletion Attacks on Multi-Agent Failure Attribution — https://arxiv.org/abs/2612.32947 (score 11)
- Guiding ML Research Agents through Effect Prediction and Observation — https://arxiv.org/abs/2612.30312 (score 10)
- Branch where it Matters: Adaptive Beam Search for Efficient Agentic Search — https://arxiv.org/abs/2612.30423 (score 10)
- More Evidence to Build Than to Answer: The Sufficiency-Necessity Gap in Task Synthesis for Multimodal Search Agent Post-Training — https://arxiv.org/abs/2612.34262 (score 10)
- Mind the Gap: Unraveling Cross-Modal Interference and Evidence Attribution in Omni Models — https://arxiv.org/abs/2612.19105 (score 9)
- Same Question, Different Fault: Testing Agent Failure Attribution on Matched Traces — https://arxiv.org/abs/2612.30344 (score 8)
- Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support — https://arxiv.org/abs/2612.30884 (score 8)
- Search-Budget Parity Auditing for AutoResearch in Recommender Systems — https://arxiv.org/abs/2612.31572 (score 8)
- QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce — https://arxiv.org/abs/2612.33267 (score 8)
- DomainXiom: Auditable LLM Benchmarks for Closed Domains via Grounded Generation and Expert Interaction — https://arxiv.org/abs/2612.33357 (score 8)
- Order-Blind, or Just Blind to the Test? Three Patterns of Position Bias in Decision-Model Judges — https://arxiv.org/abs/2612.34397 (score 8)
- The NewsLabs Leaderboard: Evaluating Language Models on the Work of Journalists — https://arxiv.org/abs/2612.30496 (score 7)
- Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation — https://arxiv.org/abs/2612.19876 (score 6)
- SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation — https://arxiv.org/abs/2612.29342 (score 6)
- Where Does Word Error Rate Improve? A Prompt-Level Audit of Mathematics Narration in Senegalese French — https://arxiv.org/abs/2612.32234 (score 6)
- Towards Safer Large Vision Language Models via Agentic Unsafe Intent Clarification — https://arxiv.org/abs/2612.33002 (score 6)
- Multi-Hop Semantic Association-based Adversarial Attack and Defense Method for Natural Language Processing Systems — https://arxiv.org/abs/2612.33164 (score 6)
- Annotation overlap and publication-level dependence in rare-disease gene-prioritisation benchmarks: an evaluation framework applied to a retrieval-augmented language-model system — https://arxiv.org/abs/2612.33757 (score 6)
- CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation — https://arxiv.org/abs/2612.34071 (score 6)
- Causal Pathways of Residual Steering and Its Complementarity with Prompt Defenses Against Indirect Prompt Injection in Mixture-of-Experts Language Models — https://arxiv.org/abs/2612.34443 (score 6)
- Same Explanations, Opposite Effects: How Data Construction Shapes WebPRM Judgment — https://arxiv.org/abs/2612.31173 (score 4)
- Can MLLMs Read What Humans Can? Benchmarking Human-Aligned Chinese Text Recovery in AI-Generated Visual Content — https://arxiv.org/abs/2612.32301 (score 4)
