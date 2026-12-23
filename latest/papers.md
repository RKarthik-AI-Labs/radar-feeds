# Paper candidates — 2026-12-23 (IST)

Generated 2026-12-23 07:18 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 35 new topic matches · 10 other new cs.IR · 91 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (35), highest score first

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
- Topics: Citation & source selection, Query fan-out · score 13 · found via HF daily papers, cs.CL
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

### Entropy Signatures of Adversarial Suffixes for Indirect Prompt Injection in Tool-Using LLM Agents
- arXiv 2612.36512v1 · v1 2026-12-22 08:10 UTC · cs.AI, cs.CR, cs.LG
- Authors: Mohammed Alshaalan, Miguel R. D. Rodrigues
- Topics: GEO/AEO, Manipulation · score 11 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.36512
- arXiv comment: Extended version of the paper accepted at AAAI-27 (Main Technical Track). Code and data are available at https://github.com/cpdonline/cpd-online-agents
- Full text: data/fulltext/2612.36512.txt

> Tool-using large language model (LLM) agents are vulnerable to indirect prompt injection: an adversarial instruction hidden in a tool observation. We study defended cases where the bare injection fails but a fluent, optimization-based adversarial suffix induces an attacker-chosen tool call while evading a standard perplexity filter. We ask whether predictive entropy provides a pre-action screen that complements perplexity, without fitting detector weights. We test this with CPD Online, an entropy change-point monitor previously applied to direct user prompts, on untrusted tool observations across five attack-generation methods against Llama-3.1-8B, Qwen3-4B, and Ministral-3-8B. On fluent AdvPrompter attacks, adding CPD Online to a held-out mean- and windowed-perplexity screen raises recall by 21 and 30 percentage points on Llama3.1 and Ministral3 against broad benign traffic under the same 5% training-benign false-positive constraint. Detector-blind TAP attacks confirm transfer beyond AdvPrompter: against 1,208 benign outputs, CPD Online reaches 0.99, 0.92, and 0.97 AUROC on Llama3.1, Qwen3, and Ministral3, and exceeds every evaluated windowed-perplexity configuration on Llama3.1. Among IterInject attacks passing every evaluated perplexity threshold, CPD Online detects 90% on Qwen3 and 75% on Ministral3. Perplexity filters remain effective when suffixes contain locally improbable tokens; CPD Online can instead detect fluent suffixes whose anomaly appears as a sustained predictive-entropy shift. Finally, form-and-length-matched controls and likelihood-adaptive attacks reveal a boundary shared by these statistical monitors: they detect attack-induced distribution shifts, not malicious intent, so CPD Online is a screen for optimized suffixes rather than a general injection defense. In our same-tool tests, CPD adds no significant recall over perplexity.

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

### FinMAS: Evaluating Indirect Prompt Injection in Financial Multi-Agent Systems
- arXiv 2612.35728v1 · v1 2026-12-21 19:37 UTC · cs.AI, cs.CR, cs.MA
- Authors: Shuquan Wang, Erfan Pirmorad, Jack Ji
- Topics: Brand/product recommendation, Manipulation · score 10 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.35728
- arXiv comment: 17 pages, 6 figures, 11 tables. Accepted to the LLM Agents Under Threat in Cyberspace workshop at AAAI 2027 (non-archival)
- Full text: data/fulltext/2612.35728.txt

> LLM agents are increasingly deployed as teams, in which some agents read untrusted external data while more privileged agents take consequential actions. We ask how this division of labor changes a system's exposure to indirect prompt injection, where an attacker hides an instruction in the data an agent reads. We introduce FinMAS, a financial multi-agent-system security benchmark: 57 realistic agent tasks across five areas of finance, each paired with injection attacks and scored by a deterministic change in environment state. Every task runs over a single agent and three multi-agent topologies. To explain its results rather than only compare configurations, we factor attack success into reach, whether the injected instruction arrives at the privileged agent, and obedience, whether the agent then acts on it. Moving to a delegated team changes both: it lowers reach but raises obedience, because a relayed instruction arrives as a trusted colleague's request rather than as external data. On Claude Sonnet 4 this raises attack success from 36% to 73%. The obedience rise holds for two of the three models from different vendors (the third already obeys as a single agent), yet the two factors balance differently for each. Whether a team is safer or more exposed than one agent must therefore be measured on the configured system rather than inferred from a model's standalone robustness. Standard ported defenses reduce the attack but do not eliminate it.

### Hydra: Scaling Multi-Agent Reinforcement Learning for Research
- arXiv 2612.35149v1 · v1 2026-12-21 16:32 UTC · cs.LG, cs.CL, cs.MA
- Authors: Arnav Gudibande, Maksim Gaiduk, Jiayu Tang, Mark Tenenholtz et al.
- Topics: Query fan-out, Agents · score 9 · found via cs.CL
- Link: https://arxiv.org/abs/2612.35149
- arXiv comment: Code and model weights available at https://github.com/perplexityai/hydra
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Open-ended research is the next frontier for reasoning agents. On the live web, agents must navigate ambiguity, weigh conflicting evidence, and deeply investigate under tight cost and latency constraints. This paper introduces Hydra, a scalable asynchronous multi-agent reinforcement learning (RL) system for research. Teams of agents run web searches and parse pages in a code-execution sandbox and coordinate through direct peer messaging. Starting from a 321B-parameter GLM-5.3-Flash base model, Hydra is trained on a web curriculum of open-ended tasks verified directly against retrieved web sources, with large-scale asynchronous RL. Hydra substantially advances the quality-cost Pareto frontier across research benchmarks, including WANDR, DSQA-300, and BrowseComp-300. Independent evaluation from Vals AI also shows generalization to research tasks in unseen domains such as finance and law, with Hydra reaching the Pareto frontier on Legal Research Bench v2, ranking first among open-weight models while providing substantial cost savings. Scaling RL for research additionally reveals key insights that standard text-reasoning recipes miss: (i) a trained low-effort model can outperform the untrained base model at max effort; (ii) a joint latency and tool cost penalty reduces multi-agent runtime and leads to emergent organizational behavior as RL training scales; (iii) pricing web tools and model tokens on one scale while filtering tied rollout groups keeps deep research from being cut short by cost penalties; and (iv) at larger total token budgets, one policy trained across reasoning efforts outperforms a separate policy for each effort.

### Chain-of-Thought Controllability Evaluations are Underelicited
- arXiv 2612.35873v1 · v1 2026-12-21 21:27 UTC · cs.AI
- Authors: Sebastian Prasanna, Arun Jose, Jurgis Kemeklis
- Topics: GEO/AEO, Citation & source selection · score 9 · found via cs.AI
- Link: https://arxiv.org/abs/2612.35873
- Full text: data/fulltext/2612.35873.txt

> Chain-of-thought (CoT) monitoring can help oversee powerful AI models, but its reliability depends on models being unable to control their CoT to evade monitors. This capability, CoT controllability, is measured by testing whether models can follow constraints on the form of their reasoning (e.g., writing only in lowercase). We find that current evaluations are substantially underelicited. For seven of the eight reasoning models we test, the better of GEPA prompt optimization and few-shot prompting raises controllability on the constraints it was optimized on (e.g., Kimi K3: 5% to 46%), and for four of them on held-out constraints. Building on Donoway et al. (2025), we introduce Parameter-Constrained Finetuning (PCFT), which trains a small subset of LoRA parameters, limiting what training can teach so that gains more likely reflect elicitation of latent capability. Training just 1,000 randomly chosen parameters raises held-out controllability from 1% to 39% on gpt-oss-20b and from 4% to 31% on gpt-oss-120b. Elicited controllability can reduce monitorability: when gpt-oss-120b is told to hide its use of a hint on GPQA, PCFT lowers a CoT monitor's detection rate from 82% to 50%, while the optimized prompt reduces it to 71%. Because developers measure CoT controllability to judge CoT monitoring's robustness, evaluations that fail to elicit the capability will overstate its reliability. We therefore recommend that developers apply and report elicitation procedures for CoT controllability and other safety-relevant capabilities.

### Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent
- arXiv 2612.36607v1 · v1 2026-12-22 09:16 UTC · cs.CL, cs.HC, cs.SD
- Authors: Qize Yu, Yue Chen, Hongming Chen, Ziteng Cui et al.
- Topics: RAG (generic), Agents · score 9 · found via cs.CL, cs.HC
- Link: https://arxiv.org/abs/2612.36607
- arXiv comment: 26 pages, 8 figures, 12 tables, including appendices. Project page: https://skywalker-yqz.github.io/Skydive-Neo/ Code: https://github.com/Skywalker-yqz/Skydive-Neo Model: https://huggingface.co/Skywalker0410/Skydive-Neo
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Full-duplex interaction matters. It lets a computer-use agent (CUA) listen, perceive a live graphical user interface (GUI), and act without turn-locked waiting. OpenAI's recent release of Skydive demonstrated a major leap in desktop agency by uniting native voice interaction, live mid-task voice steering, and near-instantaneous action responsiveness, yet it remains closed-source while open efforts only wrap off-the-shelf models. Training an open-source native full-duplex voice CUA is hard because end-to-end audio fine-tuning degrades semantic comprehension and visual grounding, automatic speech recognition (ASR) cascades stall until utterance completion while stripping paralinguistic cues and hallucinating on transcription errors, and dual-backbone speech models suffer audio-visual clock tearing. Observing that a frozen vision-language model (VLM) backpropagates exact input gradients and serves as its own text teacher while continuous hidden states preserve vocal stress and pause cues absent from text, we introduce Skydive-Neo. This native full-duplex voice CUA jointly aligns a causal audio adapter and slot-selective CrossLink ports (0.43% VLM ports, zero added latency) onto a frozen 27B VLM along one interleaved 128K causal spine, and distills a post-hoc Multi-Token Prediction (MTP) organ. Zero-CE self-distillation cuts cross-modal KL by 58.3%, reaching 47.50% on synthesized-voice OSWorld-Verified (approaching closed-source Skydive at approximately 51.76% vs. 60.00% text input) and preserving 91.67% spoken GUI accuracy (0.0 px drift). Across Skydive-12, Skydive-Real-20, and live macOS deployment, speech-overlapped MTP lifts lossless decoding from 44.5 to 208.5 TPS (470 ms response at TP=2) and 662.6 TPS (313 ms voice TTFT at TP=8), charting a zero-drift asynchronous path from CUAs to physical agents.

### Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning
- arXiv 2612.37570v1 · v1 2026-12-22 17:42 UTC · cs.LG, cs.AI
- Authors: Shengda Fan, Zihao Tang, Shengze Huang, Murong Ma et al.
- Topics: Query fan-out, Agents · score 9 · found via cs.AI
- Link: https://arxiv.org/abs/2612.37570
- arXiv comment: Accepted at ICLR 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts inherited from preceding history and stochasticity in subsequent interactions. Empirical analysis further reveals that sharp value changes are concentrated at a small fraction of actions. Motivated by these observations, we propose FocalRL, which tackles long-horizon credit assignment through local action repair. Specifically, an LLM-based locator first identifies consequential errors in failed trajectories and generates rubrics specifying the desired corrections. Then, we restore the interaction state before each identified error and sample bounded local continuations, which are evaluated against the repair rubrics. We combine these rubric-scored local groups with outcome-scored full-trajectory groups for policy optimization, providing targeted supervision that mitigates history value offsets and reduces the influence of downstream stochasticity. Experimental results show that FocalRL outperforms GRPO and most related methods under same rollout budget on representative agentic search and coding benchmarks, including BrowseComp, GAIA, and SWE-bench Verified. Notably, our deep research agent built on Qwen3.5-9B achieves 57.9% accuracy on BrowseComp, setting a new state-of-the-art among sub-10B models. Our code is available at https://github.com/microsoft/FocalRL.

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
- arXiv 2612.35738v1 · v1 2026-12-21 19:46 UTC · cs.AI, cs.CL, cs.IR
- Authors: Anjishnu Kumar, Rahul Atul Bhope, Piyush Behre, Omar Zia Khan et al.
- Topics: RAG (generic), Clicks & measurement · score 8 · found via cs.AI, cs.CL, cs.IR
- Link: https://arxiv.org/abs/2612.35738
- arXiv comment: Published at the European Conference on Information Retrieval (ECIR 2027)
- Full text: data/fulltext/2612.35738.txt

> A benchmark measures retrieval only if better retrieval changes its score. We test this for the five QA benchmarks used to evaluate HippoRAG 2 and later multi-hop RAG systems, using an evidence ladder that holds the reader fixed and varies only its evidence, from none through dense retrieval and the strongest pipeline we could build to gold passages. We find that most questions no longer measure retrieval quality. On three benchmarks, the strongest pipeline improves on dense retrieval by at most 3.5 F1 for two reader families, and HippoRAG 2 is indistinguishable from its own dense retriever. Questions that explicitly name every entity they need as evidence show no detectable gain from stronger retrieval. Substantial headroom remains for only one structure of question: serial chains in which two or more hops are unnamed and cannot be shortcut from the question, or in which the question implies a relation it does not state. Most published gaps between leading systems on the saturated benchmarks are too small for 1,000-question test sets to detect reliably. Future benchmarks will therefore need to become challenge sets built around this structure, and comparisons between systems will need to weigh dimensions beyond accuracy, such as compute cost and latency.

### Improving Both Active and New Shopping Mission Engagement with Lightweight Interest Modeling
- arXiv 2612.35836v1 · v1 2026-12-21 20:49 UTC · cs.IR, cs.LG
- Authors: Hao Xu, Siyun Wang, Yuqing Pan, Harshal Chaudhari et al.
- Topics: Brand/product recommendation · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.35836
- arXiv comment: Accepted to the 20th ACM International Conference on Web Search and Data Mining (WSDM 2027)
- Full text: data/fulltext/2612.35836.txt

> Inspiring new shopping interests while improving engagement with active missions is important for customer lifetime value and business growth on e-commerce platforms. While recent practices increasingly rely on complex sequential ranking architectures to model evolving buyer interests, the serving cost and latency overhead can limit deployment at scale. We present a lightweight modeling approach, which improves both objectives simultaneously without expensive sequential components. Specifically, we propose MINT, a Mission-aware Interest Network with Temporal attention. MINT builds on the computational efficiency of Deep Interest Network (DIN), while introducing four elements for dual-mission modeling: 1) taxonomy-level multi-head interest representation to capture diverse user interests, 2) time-aware interest evolution through recency embeddings, 3) parallel interest towers over heterogeneous user activity histories, and 4) gated active and new mission engagement tasks. MINT has been evaluated through both offline and online experiments, and subsequently deployed into production. It increases both active and new mission engagement metrics. Alongside the performance gains, MINT shows comparable serving latency and cost to a baseline wide&deep network with last-N interaction embeddings. Our solution offers practical guidance for e-commerce platforms seeking to improve multi-mission engagement without sacrificing serving efficiency.

### ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution
- arXiv 2612.36225v1 · v1 2026-12-22 03:47 UTC · cs.AI
- Authors: Mingyu Li, Zhi Zheng, Hongzuo Shi, Xiaoguang Wu et al.
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.36225
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> LLM-based multi-agent systems increasingly rely on learnable orchestration to coordinate specialized agents for complex tasks. Self-evolving orchestration further seeks to improve the orchestration policy from accumulated execution experience, making effective credit assignment over past trajectories critical. However, a single task- or trajectory-level outcome cannot distinguish the heterogeneous effects of individual agent transitions: the same execution may contain useful, redundant, and harmful transitions. Inspecting local state changes provides finer-grained information, but a state change alone does not reveal whether a transition constitutes meaningful progress, since repetition or unsupported reasoning may also alter the execution state. Therefore, we propose ProcEvo, a framework for self-evolving multi-agent orchestration that performs transition-level process attribution. ProcEvo first compares the task states before and after each agent invocation to estimate its local effect. It then uses an external LLM to extract evidence for a checklist instantiated with the task, applying relevance, consistency, support, and advancement to assess the evidence. The resulting process evidence is converted into transition-level process credit and combined with terminal supervision to optimize the learnable orchestrator. Across evaluated subsets of MMLU-Pro, GSM-Hard, and GPQA Main, ProcEvo achieves an average accuracy of 72.76%, compared with 67.47% for the highest-averaging competing baseline. Component ablations and process-level analyses further highlight the distinct roles of progress estimation by comparing task states and checklist verification. Our code is available at https://github.com/LI-MAX72/ProcEvo.

### Leveraging Dialogues for Contribution Attribution in Human-AI Co-Writing
- arXiv 2612.36315v1 · v1 2026-12-22 05:27 UTC · cs.CL, cs.HC
- Authors: Minju Park, Cristina Conati, Dongwook Yoon, Vered Shwartz
- Topics: Citation & source selection · score 8 · found via cs.CL, cs.HC
- Link: https://arxiv.org/abs/2612.36315
- arXiv comment: IUI 2027
- Full text: data/fulltext/2612.36315.txt

> Chat-based large language model (LLM) assistants have transformed AI-assisted writing into a multi-turn human-AI co-writing process. With this shift, understanding how much each party contributed becomes important, especially in contexts where writers need to reflect on or account for their AI use. However, attributing these contributions is difficult because ideas and wording can be introduced, revised, and combined repeatedly across human and AI turns, making their origins hard to recover from the final artifact alone. The dialogue underlying co-writing records how words and ideas emerge and evolve, making it a rich but underexplored source of evidence for attribution. We therefore present two approaches that leverage this dialogue to attribute form and content contributions between human and AI: LLM-based attribution, which directly estimates contributions from the dialogue, and DART (Dialogue-based Attribution through Recursive Tracing), an algorithmic approach that recursively traces contributions across turns. To enable evaluation of these approaches, we construct an expert-annotated dataset from 71 publicly available human-AI co-writing sessions, comprising 6,316 sentences with human and AI contribution labels. Our evaluation shows that both LLM-based attribution and DART generally outperform methods that consider only the final artifact, demonstrating the value of dialogue as context for contribution attribution. Together, our work establishes dialogue-based contribution attribution as an emerging task with an expert-annotated dataset for its evaluation and presents two complementary methods for addressing it.

### Are You an Agent? MAC-Layer Detection of LLM-Agent Traffic with O-RAN dApps
- arXiv 2612.36490v1 · v1 2026-12-22 07:51 UTC · cs.AI
- Authors: Valerio Triolo, Emilio Paolini, Luca Valcarenghi
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.36490
- Full text: data/fulltext/2612.36490.txt

> Large Language Model (LLM) agents are a new kind of traffic source: they autonomously chain model calls and tool invocations, with no human in the loop between steps. A Radio Access Network (RAN) that recognizes this traffic could handle it with specific policies (e.g., dedicated scheduling or slicing). However, packet encryption, such as Encrypted Client Hello and DNS over HTTPS, prevents the gNB from using payload or server names for traffic classification. Nevertheless, the signature of an agent lies in its reasoning loop, which reacts to each response within milliseconds. Within the RAN, this rhythm is visible in the activity of the gNB at the level of individual MAC Protocol Data Units (PDUs), but is lost in the aggregated KPIs exported to O-RAN xApps. To capture it, we make two contributions. First, we implement in OpenAirInterface a custom E3 service model that streams one record per MAC PDU to an O-RAN dApp. Second, we design a dApp that classifies the traffic of each User Equipment (UE) as agent or non-agent in real time. To evaluate the dApp, we build a traffic dataset of live agents solving GAIA tasks, human chatbot sessions and Android applications. We compare four classifiers: XGBoost and a Multilayer Perceptron relying on handcrafted traffic statistics, and a Convolutional Neural Network (CNN) and a Transformer learning temporal patterns. With 30 s observation windows and a 5% false positive rate, the CNN achieves the highest detection rate (98.5%) and is the most robust to background traffic, maintaining a detection rate of 85.3% even at the highest background traffic intensity. XGBoost, instead, is the most robust to radio channel degradation, maintaining a detection rate above 87%. All four classifiers complete feature extraction and inference in less than 5 ms on a single CPU core, meeting the 10 ms real-time budget of dApps.

### Arguing about Responsibility: Defeasible Responsibility Attribution in Probabilistic Multiagent Systems with Imperfect Information
- arXiv 2612.37674v1 · v1 2026-12-22 18:36 UTC · cs.AI
- Authors: Chunyan Mu, Muhammad Najib, Nir Oren
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.37674
- arXiv comment: 29 pages, 4 figures. Full version of a paper accepted at AAMAS 2027
- Full text: data/fulltext/2612.37674.txt

> Responsibility attribution in probabilistic multi-agent systems is not purely causal: two agents may contribute equally to an undesirable outcome, yet deserve different responsibility verdicts because they had different information. We study responsibility in concurrent stochastic games with imperfect information, augmented with records of agents' perceptions. We separate causal contribution, measured by a Shapley-style counterfactual measure applied to policies and to individual acts on a realised run, from blameworthiness, determined defeasibly by an external adjudicator. The adjudicator observes the run and the recovered records, but not the agents' sensors, and assesses causation, fault (whether a foreseeably safer act was available), and foreseeability at each decision point. Conflicting records induce alternative scenarios, and the verdict is responsible, contested, or not responsible. Under stated conditions on the records, the verdict is sound, optimal behaviour never incurs responsibility, and agents have an incentive to retain records. Computationally, fault assessment reduces to partially observable Markov decision processes (POMDPs), and contribution assessment to decentralised POMDPs. With unrestricted sensing claims, determining the verdict is coNP- or NP-complete already for one-step runs.

### Broken Promises: Agent Abuse in the ERC-8004 Ecosystem
- arXiv 2612.34920v2 · v1 2026-12-21 14:42 UTC · cs.AI, cs.MA, cs.SE
- Authors: Chong Chen, Shuohan Wu, Yuhan Jin, Yi Sun et al.
- Topics: Ads, Manipulation · score 7 · found via cs.AI, search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.34920
- arXiv comment: Accepted for publication at the 49th IEEE/ACM International Conference on Software Engineering (ICSE 2027)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language models have enabled autonomous agents that can use tools, complete tasks, and interact with other agents with limited human supervision. This growing agent ecosystem requires reliable mechanisms for agent discovery and delegation. To address this need, the proposed ERC-8004 protocol allows agents to publish on-chain identities and reputation records. However, ERC-8004 also introduces new security risks when registry information does not match actual agent behavior. Registered agents may be unavailable, misleading, or inconsistent with their advertised capabilities, thereby undermining trustworthy agent discovery and delegation. To better understand these risks, we characterize the lifecycle of ERC-8004 agents, spanning identity, descriptor, declaration, endpoint, and evolution. Using this model, we identify five classes of abuse and examine how ERC-8004 agents behave in real-world interactions. We implement AgentVet, an automated auditing tool that identifies abuse by analyzing agent registrations, metadata, endpoints, and historical changes. It also interacts with deployed agents to detect service failures. AgentVet achieves an overall precision of 97.95%. We apply AgentVet to 143,013 ERC-8004 agents on Ethereum, BNB Smart Chain, and Base. We find that 135,580 agents (94.80%) cannot provide any meaningful service, indicating that most registered agents are not usable in practice. Many of the remaining agents further exhibit forms of abuse such as metadata poisoning or shadow endpoints. Overall, 141,247 agents (98.77%) exhibit at least one form of abuse. We further evaluate agents that advertise A2A or MCP services. The judge marked only 5.51% of the 1,616 interaction traces as passing all four layers. These findings reveal a large gap between agent registration and real-world service availability in the ERC-8004 ecosystem.

### Counterfactual Ground Truth for Credit Assignment in Agent Trajectories
- arXiv 2612.35807v1 · v1 2026-12-21 20:26 UTC · cs.AI, cs.LG
- Authors: Michael Glass, Shankar Subramanian, Gaetano Rossiello, Kavitha Srinivas et al.
- Topics: Citation & source selection, Manipulation · score 7 · found via cs.AI
- Link: https://arxiv.org/abs/2612.35807
- Full text: data/fulltext/2612.35807.txt

> How can we tell whether a method that assigns credit to the individual steps of an agent trajectory is assigning it correctly? Credit assignment is central to reinforcement learning for LLM agents, yet the credit signals in use, from LLM judges to outcome-conditioned likelihood ratios, are validated only indirectly through downstream task success. We construct counterfactual ground truth for real tool-using agents: a recorded trajectory is replayed at the boundary between the agent harness and the language model, branched after a chosen step, and continued live by the same policy, so the empirical success rate of the continuations estimates the value of the state after that step and the difference between consecutive steps estimates the advantage of the action taken. We release CreditBench, a component-level evaluation of credit assignment methods. It comprises 980 trajectories over three benchmarks of data analysis, data-lake question answering and spreadsheet manipulation, with value, advantage and cost labels on 2,589 steps and confidence intervals. We evaluate twelve credit assigners, including nine LLM judges, and compare the resulting method ranking with the ranking induced by the human step-correctness labels of AgentProcessBench. Given the outcome, the best judges recover the sign of a decisive step's advantage on 77-79% of the steps they commit to and locate the step that decided the run in 39% of trajectories, but no judge recovers the size of an advantage, and without the outcome sign accuracy falls to chance for most judges. Human correctness labels rank the judges like our attribution metrics (Kendall 0.6) and unlike our sign-accuracy metric (0.06). Human labels are a fair proxy for choosing a culprit finder and a poor one for choosing a training signal.

### Detecting Social Bots Without Labeled Bot Accounts: Platform-Neutral, Language-Informed Behavioral Supervision
- arXiv 2612.35937v1 · v1 2026-12-21 22:17 UTC · cs.CL, cs.CY
- Authors: Keith Dinga
- Topics: Crawl, Manipulation · score 7 · found via cs.CL
- Link: https://arxiv.org/abs/2612.35937
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Social bots have been used to spread misinformation and manipulate online discussion, and bots powered by large language models (LLMs) post human-like content that static classifiers can fail to detect. A dynamic, platform-neutral bot detection method, OMNI-A, is developed that integrates transformer-based language modeling with behavioral feature engineering to detect machine-generated text and social bots without relying on externally labeled bot account datasets. A three-part ensemble comprised of logistic regression, a multilayer perceptron (MLP) on TF-IDF, and an MLP on semantic sentence embeddings from a transformer model, trained on the Human-ChatGPT Comparison Corpus (HC3), scores each comment posted by an account. A two-sided threshold converts the share of flagged comments into a derived account label, and the derived labels alone train a platform-specific random forest over behavioral features such as vocabulary diversity, repetition and readability. On held-out accounts with external labels, OMNI-A attains an AUC-ROC of 0.963 on Reddit and 0.997 on Twitter (fox8-23), where OMNI-A calls 97.7% of 1,808 accounts correctly. OMNI-A is shown to be modular and platform-neutral on the two platforms: the text ensemble is applied to Twitter without retraining, the two limits of the threshold are recalibrated through iterated harvests against the labels of the Twitter dataset, and the forest is refitted on the fields of the new platform.

### SafeRobo: Real-World Data for Training Generalist Robots in Safe Manipulation
- arXiv 2612.35137v1 · v1 2026-12-21 16:27 UTC · cs.RO, cs.AI
- Authors: Pengteng Li, Ruxue Wen, Xijie Wang, Xiqin Zhou et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.35137

> Embodied foundation models are advancing rapidly, yet learning safe physical behavior remains constrained by the scarcity of large-scale real-world robot data that connect risk handling with task execution. We introduce SafeRobo, the first real-world safety dataset for robot manipulation. To establish a consistent basis for SafeRobo, we develop a manipulation safety framework that specifies the physical risks to address and the expected robot responses. SafeRobo comprises 500 hours of real-world manipulation data, organized into 38,148 complete trajectories across four robot platforms, covering bare-hand interference, hand-held-object interference, and non-target obstacle avoidance. These trajectories connect motion adjustment, stopping, and task resumption after clearance, preserving safety responses within complete, general manipulation. We then study how embodied foundation models learn from this safety experience through continued pretraining (CPT) followed by task-specific post-training. Real-robot experiments show improvements in safety responses and autonomous recovery alongside broad gains in task performance. We further examine how this safety experience generalizes to unfamiliar interference, downstream tasks, and different robot embodiments. SafeRobo CPT also supports safety adaptation with limited downstream safety data. Increasing training scale improves safety-constrained success and generalization, while studies of data diversity show further gains in scene generalization and cross-robot transfer. These findings guide the use and expansion of real-world safety data, providing a data foundation for training general-purpose robots that combine safe behavior with broad manipulation competence.

### A Cross-Embodiment Agent for Humanoid Loco-Manipulation
- arXiv 2612.35138v1 · v1 2026-12-21 16:28 UTC · cs.RO, cs.AI
- Authors: Jun Xue, Wei Zhang
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.35138
- arXiv comment: Technical report, v1. 12 pages, 5 figures, 7 tables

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

> Linkage rules can match most records accurately and still reverse a statistical conclusion if the records they miss are systematically different. The R package linkageaudit draws a probability sample from the source roster, including records without proposed links. Independent verification yields an interval for the statistic of the fully verified cohort. The same interval shows which linked estimates agree with it within a stated margin. In 1,613 British procurement awards, a strict rule had 99% precision among proposed links, yet the linked group difference was -0.354 percentage points compared with +0.915 after verification. At 1,400 targeted checks, 94 of 100 replays established a positive difference with complete reviews. When an average of 47 outcomes per draw were withheld, 68 replays still supported accuracy within five points for the inclusive rule and all left the direction open. Reusing outcomes for two analyses saved a median of 185 distinct checks compared with separate samples of 1,400 per analysis. A congressional forecast study and simulations show when review can support a provisional decision or establish that it should change.

### DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation
- arXiv 2612.35449v1 · v1 2026-12-21 18:44 UTC · cs.RO, cs.AI
- Authors: Sharpa, :, Shuai Chen, Yiming Chen et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.35449
- arXiv comment: 54 pages, 34 figures, 8 tables. Project page: https://dexwla.github.io
- Full text: data/fulltext/2612.35449.txt

> Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation. We advocate for a two-level architecture for agentic dexterous manipulation, with a general-purpose VLM for semantic reasoning and an embodied foundation model for reactive physical control, and instantiate the latter as a Dexterous World-Language-Action (DexWLA) model. We design DexWLA around three core capabilities: (i) multi-granularity instruction following with diverse linguistic and visual prompts, (ii) heterogeneous data integration, from egocentric videos to teleoperated tactile recordings, and (iii) omni-world modeling with privileged information about physical dynamics across modalities. We also develop an agentic harness to connect DexWLA with the VLM through multimodal prompts and a critic, for real-time human-robot interaction and closed-loop recovery. As we scale egocentric video pre-training to 32k hours, DexWLA shows a more favorable scaling law on dexterous hand tasks than on parallel-jaw gripper tasks, with success rate gains 2.4x as large under matched downstream supervision. In simulation, DexWLA achieves state-of-the-art results on MoMaInf Kitchen10 with the 22-DoF Sharpa W01 hand, as well as Bench2Dex, DexJoCo, and RoboCasa-GR1. On the real-world Sharpa North platform, DexWLA runs at 25 Hz, achieves 65% zero-shot success rate on 10 diverse tasks, and outperforms the strongest baselines by up to 35% on 6 contact-rich tasks after fine-tuning. Our agentic system reacts to user interruptions in 146.6 ms on average. In a puzzle game with external disturbances, it completes 92.1% of puzzles, whereas a Code as Policy baseline completes only 55.6%.

### Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models
- arXiv 2612.36131v1 · v1 2026-12-22 02:11 UTC · cs.AI, cs.CL, cs.CR
- Authors: Georgios Politis, Evangelos Pappas
- Topics: Manipulation · score 6 · found via cs.AI, cs.CL, cs.CR
- Link: https://arxiv.org/abs/2612.36131
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Modern AI agents save compute by editing or deleting parts of their own prompt mid-task. Context Language Models (CLMs) pair those live edits with Suffix Cache Reuse, which keeps GPU key-value memory for surviving text and shifts its positions backward instead of recomputing from scratch. That shortcut leaves a hidden security flaw. Deleting malicious text does not erase its influence. Hidden commands can survive inside shortened working notes or linger invisibly inside the reused GPU cache behind clean text. We tested both survival paths in thirty-one GPU experiments across seven open-weight models inside a local sandbox (7,572 tool calls and 85,632 white-box attacks). On compressed models, deleted-text cache attacks still succeeded 95.8% of the time and rerouted 12.5% of active experts. Text guards and GPU InjecGuard missed these cache ghosts completely because clean and poisoned runs share identical text. Rule-based tool blockers stopped illegal tools yet missed 50% to 100% of subtle decoy redirects and left attacked agents unable to finish valid tasks. Checking internal hidden states across three layers fixes both gaps at under 0.32% runtime overhead up to 16,384 tokens. Selective cache rebuilds cut full recomputation to 50% to 58.3% on 7B to 8B models and restored 100% real unit-test passes. Comparing a lightweight linear probe (Fisher LDA) against a dual-attractor JEPA monitor shows that teams should pair deterministic tool rules with calibrated linear monitoring and retune thresholds whenever prompt templates shift.

### Caught, Missed, or Mislabeled? An Audit of Dynamic Chrome Extension Analysis
- arXiv 2612.36273v1 · v1 2026-12-22 04:44 UTC · cs.CR
- Authors: Duong-Tien Tran, Phat T. Tran-Truong, Xuan-Bach Le, Duc-Ly Vu
- Topics: Clicks & measurement · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.36273
- arXiv comment: 14 pages, 1 figure, 7

> Malicious browser extensions are removed from the Chrome Web Store monthly, and public lists of their identifiers are widely used as ground truth in security research. Because static inspection is hindered by obfuscation and dynamically loaded payloads, executing extensions to observe runtime behaviour can directly expose hidden threats. Yet its empirical boundaries remain unclear; we investigate what dynamic analysis can and cannot detect in removed extensions, and why. We build XtLens, an open dynamic-analysis system for Manifest V3 extensions that runs each sample in an isolated container, stimulates it with targeted sites, authenticated bait pages, and its own UI, attributes network requests and page modifications to their origins, and scores behaviour for review. Evaluating XtLens on 632 real-world extensions (229 labelled malicious from public archives; 403 from the Chrome Web Store) reveals three findings. First, public aggregator lists are noisy ground truth: XtLens flags ~3% of aggregator-labelled extensions, and a two-rater audit shows 19 of 20 sampled misses contain no malicious logic in the analysed version, while no flagged aggregator sample was actual malware. Second, runtime analysis uncovers undisclosed privacy violations in active store extensions, including one (~300,000 users) exfiltrating every visited URL with a persistent identifier beyond its privacy policy, whereas benign flags largely reflect disclosed features such as URL reputation checks. Third, misses stem from coverage blind spots rather than sandbox evasion: closing these gaps raised detection on a fresh sealed set from 9 to 12 of 33 extensions, and from 6 to 9 of 12 with visible malicious code. Collectively, these results indicate [MISSING TEXT] removal rationale, and that behavioural scores are best used to prioritise human review.

### CoRePo: Co-optimized Refinement Poisoning Attacks on Sequential Recommenders
- arXiv 2612.36097v1 · v1 2026-12-22 05:10 UTC · cs.CR, cs.LG
- Authors: Tao Jin, Guohao Wang, Zhengwei Gu, Zeyu Wang et al.
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.36097
- arXiv comment: 9 figures

> Poisoning attacks threaten sequential recommender systems by injecting malicious user profiles into training data to promote target items. Existing autoregressive methods train surrogate generators and construct poisoning sequences using target-oriented next-item predictions. However, their attack-oriented design introduces two limitations: (1) during generator training, overly restrictive formulations of target-oriented objectives may distort the generator's learned preference structure, leading to unrealistic poisoning sequences; (2) during sequence generation, repeatedly selecting similar high-scoring items leads to homogeneous poisoning profiles. Together, these limitations reduce profile realism and diversity, thereby compromising both attack stealthiness and effectiveness. To address these challenges, we propose Co-optimized Refinement Poisoning (CoRePo), consisting of two components: Preference-Constrained Target Generation Optimization jointly trains the generator with the recommendation objective and a relaxed band-constrained attack objective that supports plausible next-item selection while limiting disruption to learned preferences. Controlled Candidate Refinement combines inter-sequence frequency penalization, representation-distance reranking, and target-aware validity filtering to reduce profile homogenization and promote target items across broader user preference groups. Experiments on three real-world datasets show that, with only 10% of user interaction sequences observable, CoRePo achieves a 48.81% average relative improvement in target-item HR@10 over the strongest baseline, with only a marginal impact on recommendation performance for genuine users.

### HingeTrace: Learning Transferable 3D Motion Guidance for Articulated Object Manipulation
- arXiv 2612.36514v1 · v1 2026-12-22 08:11 UTC · cs.RO, cs.AI, cs.CV
- Authors: Yihang Zhang, Shuai Yang, Boyun Zhang, Wenxu Jia et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.36514
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Intermediate representations offer a way to transfer the visual-semantic knowledge of pretrained vision-language models (VLMs) to robot manipulation by connecting task understanding with execution. We introduce HingeTrace, a hierarchical framework for articulated object manipulation that uses 3D part-keypoint trajectories as motion guidance. Focusing on hinged objects, the high-level predictor combines RGB observations, language instructions, initial keypoints, and point-cloud geometry to predict how the target part should move in 3D. These trajectories provide spatial guidance to a downstream execution policy. To extend motion prediction beyond visually simple simulation, we develop HingeForge, a Real-to-Sim pipeline that combines real scene photographs with controllable articulated assets, producing visually diverse observations and precise 3D motion labels without robot-action annotations. The predictor is jointly trained on simulation and these real-scene synthetic data. Experiments show that 3D trajectory supervision improves image-plane prediction accuracy over direct 2D prediction, while point-cloud input further improves 3D prediction in photographic scenes. HingeTrace also outperforms general-purpose VLM baselines in zero-shot tests with new backgrounds and asset appearances. In RLBench closed-loop manipulation, its predicted trajectories improve ACT success from 28.80% to 43.47%, demonstrating the value of learned 3D object-motion guidance for robot execution.

### HAT-RAG: A Hierarchical Agentic Retrieval-Augmented Generation Framework for Reliable Industrial Knowledge Question Answering
- arXiv 2612.37492v1 · v1 2026-12-22 17:08 UTC · cs.MA, cs.IR
- Authors: Hanqi Su, Chenrui Fan, Jay Lee
- Topics: Citation & source selection, RAG (generic) · score 6 · found via cs.IR
- Link: https://arxiv.org/abs/2612.37492
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> In modern manufacturing and industrial environments, engineers frequently need to consult large collections of technical documents to resolve domain-specific problems. This process demands significant time and expertise, becoming a major bottleneck for operational efficiency and workforce training. While large language models (LLMs) offer a promising interface for knowledge access, they often underperform on specialized industrial queries, cannot access external and proprietary domain-specific knowledge, and are prone to hallucination. These limitations highlight the need for personalized industrial knowledge systems that can effectively organize heterogeneous technical documents and deliver reliable, evidence-grounded answers. To this end, we propose HAT-RAG, a hierarchical agentic retrieval-augmented generation (RAG) framework that transforms unstructured document collections into a queryable knowledge base for industrial question answering (QA). It coordinates four specialized LLM agents to progressively organize documents, interpret queries, retrieve relevant content through coarse-to-fine filtering, and synthesize verified answers via iterative reasoning with cross-document evidence accumulation. The framework requires no additional model training or fine-tuning, facilitating its adaptation to different industrial knowledge domains. To support quantitative assessment of system reliability, an LLM-driven benchmark generation pipeline is developed for automated quality assessment with human-in-the-loop refinement. Experimental results on two complementary benchmarks, IndustrialQA covering diverse industrial systems and BioPrintQA focusing on 3D bioprinting, demonstrate that HAT-RAG outperforms existing RAG baselines, achieving accuracies of 96.00% and 87.65% and precisions of 97.06% and 92.25%, respectively.

## More new topic matches, lower score, title only (14)
- From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation — https://arxiv.org/abs/2612.35210 (score 4; Ads)
- Scale-aware Identifiers for Generative Recommendation — https://arxiv.org/abs/2612.36146 (score 4; Brand/product recommendation)
- lit-acquisition: An Open Multi-source Multilingual Biomedical Literature Acquisition System and Multi-Truth Coverage Study — https://arxiv.org/abs/2612.36477 (score 4; Citation & source selection)
- B2B-Parts-Rec: A Novel Dataset to Study Business-to-Business Recommendation Problems — https://arxiv.org/abs/2612.36801 (score 4; Brand/product recommendation)
- BR-Tax-Law: A Test Collection for Statutory Article Retrieval in Brazilian Portuguese — https://arxiv.org/abs/2612.37623 (score 4; Citation & source selection)
- The Art of Multi-Modal RAG Search in Vector-Relational Databases: a Systematic Evaluation — https://arxiv.org/abs/2612.35915 (score 2; RAG (generic))
- Mutation Testing for Assessing RAG Pipeline Reliability: The System Prompt as the Primary Grounding Mechanism — https://arxiv.org/abs/2612.37218 (score 2; RAG (generic))
- Online Retriever Selection from Large Pools under Partial Feedback — https://arxiv.org/abs/2612.35104 (score 1; RAG (generic))
- Towards a Broad View on Meaningful Data Context for Agentic AI — https://arxiv.org/abs/2612.35735 (score 1; RAG (generic))
- Averaging, Not Adding: A Second Relevant Passage Can Lower an LLM Reader's Odds — https://arxiv.org/abs/2612.36181 (score 1; RAG (generic))
- Title Anchors Help, Tested Co-occurrence Edges Do Not: A Component Analysis of LLM-Free Entity Graphs on Wikipedia Multi-Hop Benchmarks — https://arxiv.org/abs/2612.36692 (score 1; RAG (generic))
- Break the Chain, Gain a Margin: A Theory of Multi-Step Reasoning in LLMs — https://arxiv.org/abs/2612.36729 (score 1; RAG (generic))
- HighwayRAG: Compiling Entity-Mediated Walks into a Passage Graph for Millisecond Multi-Hop Retrieval — https://arxiv.org/abs/2612.36907 (score 1; RAG (generic))
- MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters — https://arxiv.org/abs/2612.37124 (score 1; RAG (generic))

## Other new cs.IR papers, title only (10)
- Rashomon Recall: What Makes a Memory System Win, Architecture or Benchmark? — https://arxiv.org/abs/2612.34986
- Exploiting Complementary Item Information for Generative Recommendation — https://arxiv.org/abs/2612.35385
- Does Reinforcement-Learned Reasoning Make LLM Rerankers Generalise? A Reproducibility Study of Rank-R1 — https://arxiv.org/abs/2612.36112
- TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval — https://arxiv.org/abs/2612.36145
- Counterfactual Sparse Matching for Shift-Robust Retrieval in Camera Networks — https://arxiv.org/abs/2612.36485
- Rank-Preserving Pruning and the Limits of Aggregate SLOs in Deadline-Constrained Multi-Evidence Retrieval — https://arxiv.org/abs/2612.36494
- BandRank: Interval-Anchored ListMLE for Threshold-Transferable Pointwise Reranking — https://arxiv.org/abs/2612.36574
- Read Grouping and the Capacity of DNA Storage Channels — https://arxiv.org/abs/2612.36958
- Supernova: Scaling Vector Search Evaluation to 10 Billion Vectors — https://arxiv.org/abs/2612.37646
- Personalized Flow Matching with Dual Preference Dynamics for Sequential Recommendation — https://arxiv.org/abs/2612.37739

## Already listed on an earlier day, still inside the look-back window (91)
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
- Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment — https://arxiv.org/abs/2612.34425 (score 10)
- Mind the Gap: Unraveling Cross-Modal Interference and Evidence Attribution in Omni Models — https://arxiv.org/abs/2612.19105 (score 9)
- PaperTrail: Learning to Conduct Scientific Inquiry through Evidence-Grounded Tool Use — https://arxiv.org/abs/2612.34765 (score 9)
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
- Neuroforecasting Advertising Liking with Predicted Brain Responses — https://arxiv.org/abs/2612.34332 (score 8)
- Order-Blind, or Just Blind to the Test? Three Patterns of Position Bias in Decision-Model Judges — https://arxiv.org/abs/2612.34397 (score 8)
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
- Causal Pathways of Residual Steering and Its Complementarity with Prompt Defenses Against Indirect Prompt Injection in Mixture-of-Experts Language Models — https://arxiv.org/abs/2612.34443 (score 6)
- Provenance-Grounded Runtime Enforcement for Agentic SOC Assistants under Prompt Injection — https://arxiv.org/abs/2612.34533 (score 6)
- UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation — https://arxiv.org/abs/2612.34636 (score 6)
- CharterQA: Answering Everyday Citizen Questions from Source-Linked Government Service Records — https://arxiv.org/abs/2612.32664 (score 5)
- ViMELD: Vietnamese Multi-view Enhanced Legal Decoupling Framework for Legal Document Retrieval — https://arxiv.org/abs/2612.32971 (score 5)
- Same Explanations, Opposite Effects: How Data Construction Shapes WebPRM Judgment — https://arxiv.org/abs/2612.31173 (score 4)
- Scaling Sequential Recommendation to Large Catalogs via Importance-Resampled Negatives — https://arxiv.org/abs/2612.31943 (score 4)
- Can MLLMs Read What Humans Can? Benchmarking Human-Aligned Chinese Text Recovery in AI-Generated Visual Content — https://arxiv.org/abs/2612.32301 (score 4)
- Beat It, Then Like It: What Online Ratings Tell Users Who Might Fail — https://arxiv.org/abs/2612.33965 (score 4)
- UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders — https://arxiv.org/abs/2612.34300 (score 4)
- Real-Time Adaptive Tour Recommendation with Agentic AI — https://arxiv.org/abs/2612.34647 (score 4)
- Retrieval-Augmented Modular Prompt Tuning for Low-Resource Data-to-Text Generation — https://arxiv.org/abs/2612.30538 (score 2)
- PocketGraph: Just-in-Time Knowledge Graphs for Efficient RAG — https://arxiv.org/abs/2612.31845 (score 2)
- ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation — https://arxiv.org/abs/2612.32148 (score 2)
- Large-scale Unified Integration and Structural Archive of Solid-State Electrolyte Databases Enabled by Retrieval-Augmented Generation (RAG) — https://arxiv.org/abs/2612.33421 (score 2)
- ThreadAtlas: A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented Generation — https://arxiv.org/abs/2612.33760 (score 2)
- Do RAG pipelines benefit from query-biased snippets? — https://arxiv.org/abs/2612.33889 (score 2)
- HyperGNN-RAG: Learning Hypergraph Retrieval via Higher-Order Message Passing — https://arxiv.org/abs/2612.34002 (score 2)
- A Hippocampus-Inspired Node Index for Biomedical RAG: What Helped and What Did Not on a Small, Lexically Strong Benchmark — https://arxiv.org/abs/2612.34231 (score 2)
- NusaStack: An Open Zero-PyTorch Sovereign Indonesian AI Suite and NusaBench 1.0 Zero-Leakage Benchmarks — https://arxiv.org/abs/2612.31735 (score 1)
